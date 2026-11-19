# API Reference

Every route sits under `/api`, behind CloudFront, API Gateway and the Cognito JWT authorizer.
Bodies and query strings are JSON, validated with `zod`. **coord** means coordinator only (403
for doctors); **any** means any signed-in role. Source: contract C5-C9 in
`inception/contract-design/contract-summary.md`.

## Errors

Every non-2xx response has the body `{error, message, details}`:

| `error` | Status |
|---|---|
| `validation` | 400 (`details` holds the zod issues) |
| `unauthorized` | 401 |
| `forbidden` | 403 |
| `not_found` | 404 |
| `conflict` | 409 |
| `internal` | 500 (generic message, no stack trace) |

## Doctors (`u2-doctors`)

| Method and path | Who | Notes |
|---|---|---|
| `GET /doctors` | any | Active doctors, by id. A coordinator may pass `?all=true` |
| `POST /doctors` | coord | Add. The id is the doctor's Cognito username. 409 if it exists |
| `PUT /doctors/{id}` | coord | Edit name, grade, modalities, maxHoursPerWeek. 404 if unknown |
| `POST /doctors/{id}/deactivate` | coord | Sets `active=false`. 404 if unknown |
| `POST /doctors/{id}/activate` | coord | Sets `active=true`. 404 if unknown. Added by the doctors design |

The approved doctors design also refuses `?all=true` from a doctor (403) and a bad `all`
value (400). See [[Doctors Unit]]. The integration lead still needs to add these to contract C5.

## Duties (`u3-duties`)

| Method and path | Who | Notes |
|---|---|---|
| `GET /duties?from&to` | any | Ordered by start, then id. `from` must not be after `to`. A coordinator may pass `includeCancelled=true` |
| `POST /duties` | coord | `{date, type: AM\|PM\|CALL, modality: CT\|MRI\|US\|XR, doctorsNeeded: 1-3, needsConsultant}` |
| `POST /duties/{id}/cancel` | coord | 409 if already cancelled |

## Leave (`u4-leave`)

| Method and path | Who | Notes |
|---|---|---|
| `GET /leave?from&to&status` | any | Doctors get all approved leave plus their own requests; the coordinator gets everything |
| `POST /leave` | doctor | `{startDate, endDate, reason?}`, starts `pending` |
| `POST /leave/{id}/approve` | coord | Pending to approved, then publishes `leave.approved`. Returns `{leave, followUps}` |
| `POST /leave/{id}/reject` | coord | Pending to rejected |
| `POST /leave/{id}/cancel` | owner doctor | Pending to cancelled. 403 if not the owner, 409 if not pending |

## Rules (`u5-rules`)

| Method and path | Who | Notes |
|---|---|---|
| `GET /rules` | any | Enabled rules; the coordinator gets all with their `enabled` flag |
| `POST /rules` | coord | `{type, strength, enabled?, settings}`. 400 invalid settings, 409 contradiction |
| `PUT /rules/{id}` | coord | Edit strength or settings |
| `DELETE /rules/{id}` | coord | 204 |
| `POST /rules/{id}/enable` | coord | Switch on (contradiction checked) |
| `POST /rules/{id}/disable` | coord | Switch off |
| `GET /rules/check?doctorId&dutyId` | coord | `{allowed, broken[]}`: "can this doctor take this duty?" |

## Roster (`u6-roster`)

| Method and path | Who | Notes |
|---|---|---|
| `POST /roster/generate` | coord | `{weekStart (Monday), weeks: 1-8 (default 4), now? (tests only)}` returns draft weeks. The roster page sends the value of its Weeks selector (1-8, default 1) |
| `POST /roster/publish` | coord | `{weekStart, weeks}`. Locked duties keep their published doctors; an empty place on a locked duty may take the draft's doctor. Removes those weeks' drafts. 409 if any week has no draft |
| `GET /roster/weeks/{weekStart}` | any | `?version=published` (default) or `draft` (coord only) |
| `GET /roster/mine?from&to` | any | The caller's published placements |
| `GET /roster/weeks/{weekStart}/coverage` | coord | Gaps with reasons and suggestions, broken soft rules, locked-duty clashes, hours per doctor |

Doctors never see drafts or suggested doctors.

## In-process event

`leave.approved` `{leaveId, doctorId, startDate, endDate, approvedBy, at}`: published by leave
after an approval, consumed by roster to regenerate and republish the whole published run (every week it was
published with) that the leave dates touch.
A failing subscriber never fails the approval; the result comes back in `followUps`.
