# Exact Verify Lab

A hands-on experiment testing Expo's `exact verify` (Exact 0.1.0,
`expo/exact@5a2cfa6117aa3366c746448d118704d585731c24`, web + hostless scope
only) on a small two-screen app, from a React Native engineering perspective.

The app is **Field Dispatch**: a job list (`/`, status filter in the URL
query, loading/error/empty/list states, pull via `GET /jobs`, retry) and a
job detail (`/jobs/:id`, `GET /jobs/:id`, note input, `POST /jobs/:id/report`
with submitting/success/error feedback). Everything is declared in
`app.contract` against `https://api.example.com` — there is no server in
this repo; hostless verification withholds HTTP and injects its own.

## Commit progression

Inspect the diffs; each step is one commit.

| Commit | State | `exact verify` verdict |
| --- | --- | --- |
| `efdd94e` | Hello baseline (`app.json`, `app.contract`) | `verified (hostless): 7 held` — a vacuous pass: 1 state, 0 controls, 0 HTTP releases |
| `70a0273` | Field Dispatch V1 (`outlet` + `inject` screens) | `incomplete (hostless): 5 held, 0 false, 2 unknown` — `termination` and `requests` open |
| `8b5fc76` | Field Dispatch V2 (single component, bounded list, root failure banner) | `verified (hostless): 7 held, 0 false, 0 unknown` in 31 ms |

## The real bug `exact verify` caught

First V2 draft failed `requests` (43 ms run). The jobs-list error banner
only rendered inside the list branch, but the `jobs` resource is owned by
the root component and also fetches on a cold open of `/jobs/1`. Injecting
a Network failure for `GET /jobs` on that route settled with no failure
presentation, and verify replayed it in a fresh session:

```contract
test "the failed request is presented"
  before data
  fail fetch "https://api.example.com/jobs" times 1
  at "/jobs/1"
  expect tree has "jobs-error"
```

Counterexample: `open /jobs/1; deliver 1 failed Network "fetch failed (driver fault): https://api.example.com/jobs" -> checkpoint 2.d54c47f244a1bb4d, replayed by a fresh session`.

## What had to change to reach `7 held`

- **Bounded the list work (`termination`).** Filter over a slice:
  `jobs.slice(0, 100).filter(…)` — at most 100 render instances and 200
  list steps per evaluation, both constants the compiler can establish.
- **Replaced `outlet` + `inject` with single-component rendering.**
  `outlet` renders every retained navigation visit, so render-loop
  instances grow with history and cannot be bounded. Rendering only
  `top(nav)` per evaluation (one visit at a time) removes that factor.
- **Lifted the `jobs` failure banner to the root.** A root-lived resource
  can fail on any route, so its presentation must exist on every route —
  the same reason `apps/notes` renders its list-error component on the
  detail and not-found screens. Guards are bare `if failed(jobs):` /
  `if failed(job):` / `if failed(report):` in the component that owns the
  resource, with the `testId` directly under the guard.

## Honest limitations and blind spots in 0.1.0

- **Failure forks originate at the request's release state.** Gating the
  jobs error banner behind `status == ""` (hidden whenever a filter is
  active) was *not* caught — the run stayed `7 held` — because pressing a
  filter does not re-release the same-arguments `jobs` request, so no
  failure fork ever settles in the filtered state.
- **`single-results` cannot return `false` in 0.1.0.** Landed
  late/duplicate/newer-first violations downgrade to `unknown`: there is
  no Contract test step that can replay delivering a held reply twice.
- **The witness rule has a UX cost.** `requests` needs a named failure
  view under a bare `failed(…)` guard in the owning component. Our submit
  error therefore uses `if failed(report):` directly, so after a failed
  submit the error text can linger when opening a different job.
- **Hostless ≠ visual or device testing.** Verification runs at 390×844
  with a monospace text measurer, no host, no pixels. It checks state
  reachability, URL round-trips, control names, request-failure
  presentation, and reply ordering — not layout, occlusion, or real
  network behaviour.
- **Setup friction.** A full clone of `expo/exact` (~566 MB) failed twice
  in `index-pack` after ~10 minutes each; `git clone --depth 1` took ~10 s.
  `cargo install --locked --path cli` took ~7m17s. There is no
  `npx`/prebuilt `exact` distribution; the clone must stay on disk because
  the installed binary references its sources at build time.

## Run it

Install the toolchain per <https://exact.expo.dev/docs/start.md>
(rustup with the pinned toolchain, Bun pinned in `expo/exact`'s
`package.json`, then from the clone: `bun install --frozen-lockfile`,
`cargo install --locked --path cli`, `exact setup`). Then, in this repo:

```sh
exact check         # app.contract: ok
exact verify        # verified (hostless): 7 held, 0 false, 0 unknown
exact dev web --once
```

### Browser preview with a local mock API

`exact dev web` serves the app, but `api.example.com` has no such API, so
the list settles in its error state. For a realistic screenshot, run a
throwaway Bun mock and point the three source URLs at it temporarily:

```sh
cat > /tmp/field-dispatch-mock.ts <<'EOF'
const jobs = [
  { id: "1", title: "Inspect rooftop AC unit", site: "Warehouse B — Roof", status: "open" },
  { id: "2", title: "Replace dock door motor", site: "Pier 4 — Loading dock", status: "open" },
  { id: "3", title: "Calibrate conveyor sensors", site: "Plant 2 — Line 3", status: "done" },
];
const cors = { "Access-Control-Allow-Origin": "*", "Access-Control-Allow-Methods": "GET,POST,OPTIONS", "Access-Control-Allow-Headers": "content-type" };
Bun.serve({ port: 8799, fetch(req) {
  const u = new URL(req.url);
  if (req.method === "OPTIONS") return new Response(null, { headers: cors });
  const j = (b: unknown, s = 200) => Response.json(b, { status: s, headers: cors });
  if (u.pathname === "/jobs") return j(jobs);
  const m = u.pathname.match(/^\/jobs\/([^/]+)(\/report)?$/);
  if (!m) return j({ reason: "not found" }, 404);
  const job = jobs.find(x => x.id === m[1]);
  if (!job) return j({ reason: "unknown job" }, 404);
  return m[2] ? j({ id: job.id, status: "done" }) : j(job);
} });
EOF
bun /tmp/field-dispatch-mock.ts &
sed -i '' 's|https://api.example.com|http://127.0.0.1:8799|g' app.contract
exact dev web   # open the printed loopback URL at a 390x844 viewport
# afterwards: stop the mock (kill %1) and restore the committed contract
git checkout -- app.contract
```
