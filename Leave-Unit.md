# Leave Unit (`u4-leave`)

Owner: Kenneth (SecOps). Claim branch: `claim/e52f7496/u4-leave`, code commit `cb5f59e`.

Doctors request leave and cancel their own pending requests; the coordinator approves or
rejects. Approving publishes the in-process `leave.approved` event, which roster uses to
regenerate a published roster. The Unit writes only the leave table and reads the doctors table
to check the requester is an active doctor.

## Status

| Step | Status |
|---|---|
| Design and code | Done in Kenneth's clone |
| Published | Yes, waiting for Wafi to pin, review and land it |
| On `main` | Not yet |

## Routes (contract C7)

| Route | Who | Success | Refusals |
|---|---|---|---|
| `GET /api/leave?from&to&status` | any | 200; a doctor sees all approved leave plus their own, the coordinator sees everything | 400 |
| `POST /api/leave` | doctor (for themselves) | 201, a `pending` request | 400, 403 (coordinator, or no active doctor record), 409 (overlaps own pending or approved leave) |
| `POST /api/leave/{id}/approve` | coordinator | 200 `{leave, followUps}`, then `leave.approved` | 403, 404, 409 (not pending) |
| `POST /api/leave/{id}/reject` | coordinator | 200 | 403, 404, 409 |
| `POST /api/leave/{id}/cancel` | the doctor who made it | 200 (kept, marked `cancelled`) | 403 (not the owner), 404, 409 (not pending) |

A subscriber that fails after an approval never undoes it; its result comes back in `followUps`.

## Code

| Layer | File |
|---|---|
| API | `src/features/leave/router.ts` (zod schemas live here too) |
| Service | `src/features/leave/service.ts` (takes `now` as a parameter, so tests are repeatable) |
| Repository | `src/features/leave/repository.ts` |
| Tests | `test/leave/router.test.ts` (10, plus table cases), `service.test.ts` (15), `repository.test.ts` (6) |

## Code review (2026-11-19)

Reviewed by Salman's session against the [[Team Practices]] page, alongside doctors and duties.

| Check | Result |
|---|---|
| Tests | 35 pass, 3 files; every acceptance criterion of US1.6 and US2.3-US2.5, plus the event published once with the saved request, a throwing subscriber, and nothing published when the save fails |
| Type check, ESLint, Prettier | Clean |
| Merged with doctors and duties | No code conflicts; whole suite 257 tests pass |
| Team rules | Follows every rule: own folders only, table helpers only, per-route role checks plus service checks, strict schemas, 404 for a bad path id |
| Works with doctors | Yes: it reads the doctor's `id` and `active` from the doctors table, which matches what doctors stores. Doctors must be seeded before anyone can request leave |

**Done well and worth copying:** `now` injected into the service; the approval saved before the
event is published; ownership checked before status on cancel, so a doctor cannot learn the
status of someone else's request.

### Recommended changes

The Unit is published as it is. These are for after landing, or for the shared files Wafi adds
(see [[Team Practices]], "Conventions across feature Units").

| Priority | Change | Why |
|---|---|---|
| **High** | None | No bug or rule break found |
| **Medium** | Log every change as `leave.requested`, `leave.approved`, `leave.rejected`, `leave.cancelled` with `{leaveId, by}` (keep `followUps` counts on approve) | Today only approvals are logged, as `"leave approved"`; requests, rejections and cancels leave no audit trail, and the name does not match the other Units |
| **Medium** | Check error bodies in the tests with the shared `expectError()` (lead adds it, based on duties' helper) | The router tests check only status codes, so a wrong error body would pass |
| **Medium** | Replace the hand-written `isRealDate()` regex with the shared date schema on `z.iso.date()` | One date rule across Units; duties already uses `z.iso.date()` |
| **Low** | Tighten the path id from "any 1-128 characters" to the format leave ids actually have (UUIDs and the seeded `leave-<doctor>-<date>`), through the shared path-id helper | One "bad id means 404" rule across Units |
| **Low** | For the list, query by date range instead of reading every approved (or every) request and filtering in memory | Fine at workshop size; the approved set only grows over time |
| **Low** | Move the zod schemas from `router.ts` to `schemas.ts` | Same layout as doctors (Team Practices conventions) |
| **Low** | Note that two overlapping requests sent at the same moment can both pass the overlap check | Read-then-write, the same accepted workshop risk as doctors' concurrent edits |
