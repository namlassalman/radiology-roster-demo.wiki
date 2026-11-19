# Duties Unit (`u3-duties`)

Owner: Wei Min (Quality). Claim branch: `claim/e52f7496/u3-duties`, code commit `c22087e`.

The coordinator creates the duties that need cover, lists them by date range and cancels them.
Everyone can list duties. The Unit writes only the duties table; roster reads it through the
table helpers.

## Status

| Step | Status |
|---|---|
| Design and code | Done in Wei Min's clone |
| Published | Yes, waiting for Wafi to pin, review and land it |
| On `main` | Not yet |

## Routes (contract C6)

| Route | Who | Success | Refusals |
|---|---|---|---|
| `POST /api/duties` | coordinator | 201, the new duty with a generated id | 400, 403 |
| `GET /api/duties?from&to[&includeCancelled]` | any | 200, duties ordered by date, start time, then id | 400 |
| `POST /api/duties/{id}/cancel` | coordinator | 200, the cancelled duty | 403, 404, 409 (already cancelled) |

Cancelled duties are left out of the list unless a coordinator asks with `includeCancelled=true`;
a doctor's `includeCancelled` is ignored.

## Code

| Layer | File |
|---|---|
| API | `src/features/duties/router.ts` (zod schemas live here too) |
| Service | `src/features/duties/service.ts` |
| Repository | `src/features/duties/repository.ts` |
| Tests | `test/duties/duties.api.test.ts` (42), `duties.service.test.ts` (10), `duties.repository.test.ts` (9), shared `test/duties/helpers.ts` |

## Code review (2026-11-19)

Reviewed by Salman's session against the [[Team Practices]] page, alongside doctors and leave.

| Check | Result |
|---|---|
| Tests | 61 pass, 3 files; every acceptance criterion of US1.4 and US1.5, plus 401, 403, 404, 409 and 413 cases |
| Type check, ESLint, Prettier | Clean |
| Merged with doctors and leave | No code conflicts; whole suite 257 tests pass |
| Team rules | Follows every rule: own folders only, table helpers only, per-route role checks, strict schemas, 404 for a malformed path id |

**Done well and worth copying:** `test/duties/helpers.ts` with shared sign-in headers and
`expectError()`, which checks the whole error body; `z.iso.date()` for real-date checks; the
example week seeded in reverse so the order test proves sorting.

### Recommended changes

The Unit is published as it is. These are for after landing, or for the shared files Wafi adds
(see [[Team Practices]], "Conventions across feature Units").

| Priority | Change | Why |
|---|---|---|
| **High** | None | No bug or rule break found |
| **Medium** | Log every change: `duty.created` and `duty.cancelled` with `{dutyId, by}` | The Unit logs nothing today, so there is no audit trail of who created or cancelled a duty in CloudWatch, unlike doctors |
| **Medium** | Cap the list range, for example `to` at most 8 weeks after `from` (400 otherwise) | An unbounded range (say 2000 to 2100) reads and returns every duty in one call; roster never needs more than 8 weeks |
| **Medium** | Move `helpers.ts` up to the shared `test/helpers.ts` (lead), so leave, doctors, rules and roster use the same `expectError()` | Makes error-body checks the same in every Unit |
| **Low** | Move the zod schemas from `router.ts` to `schemas.ts` | Same layout as doctors (Team Practices conventions) |
| **Low** | Rename `duties.api.test.ts` to `router.test.ts` (and drop the `duties.` prefix on the others) | Same test file names in every Unit |
| **Low** | Use the shared path-id helper once Wafi adds it, in place of `DutyIdSchema` + `safeParse` | One rule for "bad id means 404" across Units |
