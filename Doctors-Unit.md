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
| NFR Design | Waiting for approval |
| Infrastructure Design | Not started |
| Code Generation | Not started |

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
