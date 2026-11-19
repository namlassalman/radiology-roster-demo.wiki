# Roster Unit (`u6-roster`)

Owner: SalmanJafferCFA. Claim branch: `claim/e52f7496/u6-roster`.

The coordinator generates a draft roster for one or more weeks, sees the gaps and the coverage
report, and publishes it; doctors see the published roster and their own duties. Approving late
leave regenerates and republishes the published run automatically. The Unit writes only the
rosters table and reads doctors, duties, approved leave and rules through the table helpers.

## Progress

| Stage | Status |
|---|---|
| Functional Design | Approved |
| NFR Requirements | Approved |
| NFR Design | Approved |
| Infrastructure Design | Approved |
| Code Generation | Approved (83 tests pass) |
| Unit landing checks | Passed: 83 roster tests (~3 s), full suite 206 (~9 s), `tsc`, ESLint, Prettier |
| Commit and publish | Done: commit `56fdc02`, published as candidate `ce6c7d4` (generation 1) on `claim/e52f7496/u6-roster` |
| Pin, gate and land | Done: landed on `main` (merge `1e79abc`) |
| Build and Test (whole project) | Next, on `main` |

## Landing conditions (need the integration lead)

1. **Lambda timeout 15 s -> 20 s** in `infra/roster-stack.ts`, so a run stopped at the 15-second
   soft cut-off still answers cleanly. The roster Unit does not land until this is on `main`.
2. **Contract C9:** add 409 `conflict`, "Generation took longer than 15 seconds; generate fewer
   weeks", to `POST /roster/generate` (and to the late-leave follow-up), and add the optional
   `now` field (tests only) and the 400 response to `POST /roster/publish`.

⚠️ **The Unit landed before these were done.** Checked on GitHub on 2026-11-19: neither is on `main`
yet, and the timeout is still 15 s, the same as the soft cut-off. The example week generates in
about 0.1 s, so the demo is not affected. A very slow run, though, would be stopped by Lambda
and get a gateway error instead of the "generate fewer weeks" message. Wafi: please raise the
timeout and update C9 before or with the next deploy.

See the #TODO in [[Rules and Roster Generation]].

## Infrastructure

The roster Unit adds **no infrastructure**. It runs on the skeleton's Lambda (Node.js 22,
arm64, 1024 MB; timeout 15 s today, 20 s once the lead changes it), writes the existing
`rosters` table (on-demand, no index), reads the doctors, duties, leave and rules tables, and
logs to `ApiLogs` (1 week). When it lands, `cdk diff` should show only the Lambda code changing
(plus the timeout, if the lead ships it together).

Monitoring is CloudWatch Logs Insights on `ApiLogs`: `roster run` lines (duration per trigger and
weeks), cut-off warnings, and `roster regenerated after leave` lines with any skipped runs. No
alarms or dashboards in the workshop.

## Landing and deploy steps

1. Build each layer, then its tests: repository, generator, publish/regenerate, coverage, router, `roster.js`.
2. Landing checks: `npm test`, `npx tsc --noEmit`, `npx eslint .`.
3. Scope check: only `src/features/roster/`, `test/roster/` and `web/features/roster.js` changed.
4. Commit and `aidlc unit publish u6-roster`.
5. The integration lead pins and reviews it. **Before approving the merge gate**, the lead checks both landing conditions on `main` (`timeout: Duration.seconds(20)` in `infra/roster-stack.ts`, and the 409 in C9), and rejects the gate if either is missing; `aidlc unit land` does not check them. Then it lands with a merge commit, and the lead runs `npm test`, `npx tsc --noEmit` and `npx eslint .` on `main`.
6. The lead deploys with `npx cdk deploy --profile deploy`.
7. Verify: `npm run smoke`; signed in as `coord1`, generate and publish the week of 2026-12-07 and see the expected grid with the one gap; time one 8-week Generate (under 10 s).

Rollback: redeploy the previous `main` commit, then generate and publish again.

## Routes

| Route | Who | Success | Refusals |
|---|---|---|---|
| `POST /api/roster/generate` | coordinator | 200, the draft weeks | 400, 403, 409 (15 s cut-off) |
| `POST /api/roster/publish` | coordinator | 200, the published weeks | 400, 403, 409 (a week has no draft) |
| `GET /api/roster/weeks/{weekStart}` | any (`version=draft` coordinator only) | 200 | 400, 403, 404 |
| `GET /api/roster/mine?from&to` | any | 200, the caller's published duties (may be empty) | 400 |
| `GET /api/roster/weeks/{weekStart}/coverage` | coordinator | 200 | 400, 403, 404 |

Doctors never see drafts, suggested doctors or broken soft rules.

## Decisions made in design

| Question | Decision |
|---|---|
| Gap reason wording | Names the doctor, no pronoun: "Dr Ben Ochieng is the only XR-trained doctor free; rest after call (hard) blocks Dr Ben Ochieng" |
| What late-leave regeneration covers | The whole published run the leave touches, not only the touched weeks |
| Weeks per Generate/Publish on the page | A Weeks selector (1-8), default 1 (the shown week) |
| Empty place on a locked duty | May still be filled; locked doctors never change |
| Speed | 4 weeks under 5 s, 8 weeks under 10 s, soft cut-off at 15 s (nothing written, 409) |
| Cut-off while the Lambda timeout is 15 s | Wait: the 20 s timeout is a landing condition |
| After Publish | The published weeks' drafts are removed |

## Rules in short

- Fill order: the place with the fewest allowed doctors first; then the doctor with the fewest
  broken soft rules, the fewest duties that month, the lowest id. Gaps are decided last.
- Every placement is checked with the shared `checkPlacement`; same inputs give the same roster.
- Late leave that hits the cut-off keeps the runs already republished and names the rest in the
  approval's warning.
- Logs: one `roster run` line per run, a warning at the cut-off, one line after late-leave
  regeneration; no names or reasons in logs.

## Code

| File | What it does |
|---|---|
| `src/features/roster/schemas.ts` | request and event schemas, `RunTooLongError` (409) |
| `src/features/roster/repository.ts` | roster weeks and read-only loaders, table helpers only |
| `src/features/roster/deadline.ts` | the 15 s soft cut-off |
| `src/features/roster/generator.ts` | pure, deterministic generator: fill order, gaps, suggestions, locked duties |
| `src/features/roster/service.ts` | generate, publish (lock merge + re-check), late-leave regeneration, reads, coverage, logs |
| `src/features/roster/router.ts` | the five routes and the `leave.approved` subscription |
| `web/features/roster.js` | the roster page part, including the Gaps and Coverage tabs it adds itself |

Tests: `npx vitest run test/roster`, with 83 tests in 8 files, all passing. The whole suite
(`npm test`, 206 tests), `tsc --noEmit` and ESLint also pass. The example week comes out exactly
as expected. Local speed: about 0.1 s for 4 weeks and 8 weeks (targets 5 s and 10 s).

## Review points closed in the build

- Publishing re-checks every place taken from the draft; one that fails becomes a gap
  ("Changed by the 12-hour lock; generate again").
- A published week records the run it was published with, so late leave never publishes
  weeks the coordinator did not publish.
- The `leave.approved` payload check ignores unknown fields; `/roster/mine` is limited to 8 weeks.

## Follow-ups

- **Built and approved: bugfix work `261119-roster-page-fixes`** (Salman). 4 regression tests; 26 pass in the fix's tests, 411 in the whole suite. Pull request #6 (branch `roster-page-fixes`) is waiting for Wafi to review, merge and deploy; he also adds `name` to the C9 coverage hours row. Two UAT findings:
  1. the Coverage tab shows `chen.li` instead of "Dr Chen Li" for a doctor on no duty that week;
  2. an empty week shows an empty grid. It will say "No duties for this week." and link to the example week, 2026-12-07.

  The fix changes only the roster's own files.
- **Done on `main`:** the Lambda timeout is 20 s and C9 has the roster's 409 entries (`2fb4164`, issue #3). The grid layout is covered by Wei Min's restyle.
- **Rule wording (after the rules panel rewording is agreed, issue #5):** use the same plain rule sentences
  in gap reasons and the Coverage tab, for example "no morning duty after a night on call"
  instead of "rest after call (hard)". The example-week test's expected gap reason changes with
  it. See the #TODO in [[Rules and Roster Generation]].
- **Gap reasons for doctors** (code review R-01): the API still returns gap reasons to doctors,
  who don't see them on the page. Decide whether to blank them for doctors.

Design documents: `aidlc/spaces/default/intents/261118-radiology-roster/construction/u6-roster/`.
