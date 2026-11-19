# Doctors Unit (`u2-doctors`)

Owner: SalmanJafferCFA. Claim branch: `claim/e52f7496/u2-doctors`.

The coordinator keeps the list of doctors current; everyone can see who is active. The Unit
writes only the doctors table, and the roster and rules Units read that table through the
table helpers.

## Progress

| Stage | Status |
|---|---|
| Functional Design | Approved |
| NFR Requirements | Approved |
| NFR Design | Approved |
| Infrastructure Design | Approved |
| Code Generation | Approved and published |
| Landed | On `main` (merge `6208d62`, candidate `6606690` with the temp-converter log reverted to main's copy) |

## Code

Built in test-after order (each layer, then its tests). New files only, in
`src/features/doctors/` and `test/doctors/`; no shared file changed.

| Layer | File | Tests |
|---|---|---|
| Data model | `src/features/doctors/schemas.ts` (zod schemas, the `DoctorId` format) | through the router tests |
| Repository | `src/features/doctors/repository.ts` | `test/doctors/repository.test.ts` (5) |
| Service | `src/features/doctors/service.ts` | `test/doctors/service.test.ts` (13, including the log line) |
| Router | `src/features/doctors/router.ts` (replaces the placeholder) | `test/doctors/router.test.ts` (20, Supertest) |

Results: `npx vitest run test/doctors` 38 passed; whole suite `npm test` 161 passed;
`tsc --noEmit`, ESLint and Prettier clean. The path id is checked in the router (404 on a bad
id), and unknown query keys on the list get 400.

Before landing, the integration lead needs to add the activate route and the `GET /doctors`
400 and 403 responses to contract C5.

## Infrastructure

The doctors Unit adds **no infrastructure**. It runs on the skeleton's Lambda (Node.js 22,
arm64, 1024 MB, 15 s), the existing doctors table (on-demand, no index) and the `ApiLogs` log
group (1 week). When it lands, `cdk diff` should show only the Lambda code changing.

Monitoring is by CloudWatch Logs Insights on `ApiLogs`: doctors 5xx errors, call times, and an
audit trail of `doctor.added`, `doctor.deactivated` and `doctor.activated` lines. There are no
alarms or dashboards in the workshop.

## Landing and deploy steps

1. Build each layer, then its tests (repository, service, router).
2. Landing checks: `npm test`, `npx tsc --noEmit`, `npx eslint .`.
3. Scope check: only `src/features/doctors/` and `test/doctors/` changed.
4. Commit and `aidlc unit publish u2-doctors`.
5. The integration lead pins, reviews and lands it on `main` with a merge commit.
6. The lead deploys with `npx cdk deploy --profile deploy`.
7. Verify: `npm run smoke`, then signed in as `coord1`, `GET /api/doctors` lists the example doctors.

Rollback: redeploy the previous `main` commit, or revert the merge commit and deploy. A wrong
deactivation is undone with the activate route.

Design documents: `aidlc/spaces/default/intents/261118-radiology-roster/construction/u2-doctors/`.

## Routes

| Route | Who | Success | Refusals |
|---|---|---|---|
| `GET /api/doctors` | any | 200, active doctors by id | 400 (bad `all`), 403 (doctor with `all=true`) |
| `GET /api/doctors?all=true` | coordinator | 200, every doctor by id | |
| `POST /api/doctors` | coordinator | 201, the new doctor | 400, 403, 409 |
| `PUT /api/doctors/{id}` | coordinator | 200, the updated doctor | 400, 403, 404 |
| `POST /api/doctors/{id}/deactivate` | coordinator | 200 | 403, 404 |
| `POST /api/doctors/{id}/activate` | coordinator | 200 | 403, 404 |

`activate` and the 403 for `all=true` from a doctor are additions to contract C5. The
integration lead still needs to record them in the shared contract.

## Decisions made in design

| Question | Decision |
|---|---|
| Can a deactivated doctor come back? | Yes, through `POST /doctors/{id}/activate` |
| How strict is validation? | id 1-64 characters of `a-z 0-9 . _ -`; name 1-100 characters, trimmed; grade `consultant` or `resident`; modalities non-empty from CT, MRI, US, XR with no repeats; max hours 1-168; unknown keys refused |
| How does edit behave? | Send any of name, grade, modalities, max hours (at least one). The id and `active` never change through edit |
| What if a doctor passes `?all=true`? | 403 |
| Concurrent edits? | Last write wins, accepted for the workshop (the table helpers have no conditional update) |

## Rules in short

- Add stores the doctor as active, only if the id has never been used (409 otherwise, naming the id).
- Deactivate and activate can be repeated safely; a doctor is never deleted.
- A path id that does not match the id format is answered with 404 before any table read.
- Role checks sit on each route, never on the whole router, because all feature routers share `/api`.
- Responses carry the six doctor fields only, never the table keys.
- Changes apply to the roster from the next generation.

## Tests planned

Repository, service and router tests, each with the happy path and at least two error cases,
covering every acceptance criterion of US1.2, US1.3 and US2.2, the 403s for doctors, the 400s
for bad input, and one test that checks the lifecycle log lines.
