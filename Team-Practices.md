# Team Practices

These are the practices the group affirmed. The source is `aidlc/spaces/default/memory/team.md`
and `project.md`.

## Branching and landing

- The integration branch is `main`. Each Unit is built in its own clone.
- Units land on `main` with **merge commits only**: never squashed or rebased, so each Unit's commits stay visible.
- Only the integration lead pushes `main`.
- Before a Unit lands, `npm test`, `tsc --noEmit` and ESLint must all pass locally. There is no CI, so whoever lands the Unit runs them and sees them pass.

## Testing

- **Test-after**: build each layer of a Unit (repository, service, router), then write and run that layer's tests before the next.
- Vitest with Supertest. `npm test` needs no AWS account.
- Minimal volume: the happy path plus at least two error or edge cases per tested module, including 403 for doctors on coordinator routes and 400 for invalid input.
- Roster generation has a determinism test: same inputs, same roster.

## Code style

- TypeScript 5 in `strict` mode, ES modules, Node.js 22.
- Prettier and ESLint (typescript-eslint), set up once by the skeleton. Feature Units do not change the configuration.
- camelCase for variables and functions, PascalCase for types and zod schemas, lower-case file names.
- Per feature: `router.ts` (zod validation, role checks), `service.ts` (logic), `repository.ts` (table helpers only).
- Errors go through the skeleton's error middleware. Feature code never calls the AWS SDK directly.

## Conventions across feature Units

Added on 2026-11-19 after reviewing doctors, duties and leave side by side. All three already
follow every rule above; these points make the Units look and behave the same. Doctors, duties
and leave are published as they are; roster and rules follow these from now on. Items marked
**(lead)** need a shared file, so only the integration lead adds them, on `main`, after landing.

- **Test helpers (lead).** One shared `test/helpers.ts`, based on duties' `test/duties/helpers.ts`: the sign-in headers (`COORD`, `DOCTOR`) and `expectError(res, status, field?)`, which checks the whole `{error, message, details}` body, not only the status. Every Unit's error tests use it.
- **Dates (lead).** One shared date schema in `src/shared/`, built on zod's `z.iso.date()` (it refuses `2026-02-30`). No Unit writes its own date regex.
- **Path ids (lead).** One shared helper that parses a path id and throws `NotFoundError` (404) when it cannot be an id, so a bad id is answered like an unknown one and never reaches DynamoDB. Each Unit passes its own id schema (doctors: the Cognito username format; duties and leave: their generated or seeded ids).
- **Log events.** Every state change writes one `info` line named `<thing>.<what happened>`, with the ids only and `by` (the caller's id), for example `doctor.deactivated`, `duty.created`, `duty.cancelled`, `leave.requested`, `leave.approved`, `leave.rejected`, `leave.cancelled`. Never log bodies, names or reasons.
- **Inject the time.** A service that uses the current time takes `now` as a parameter with a default, as leave does, so tests stay repeatable. Roster needs this for the 12-hour lock and for deterministic generation.
- **Layout and names.** Zod schemas go in `src/features/<feature>/schemas.ts` (as doctors does), imported by `router.ts`. Test files are `test/<feature>/repository.test.ts`, `service.test.ts` and `router.test.ts`.
- **Error tests per route.** Besides the 403 and 400 cases above: 404 for an unknown and for a malformed path id, and 409 wherever the contract lists it.

## Not allowed

- Editing shared files, or another feature's folder, from a feature Unit
- Adding a DynamoDB table or index from a feature Unit (ask the integration lead)
- A public S3 bucket, a Lambda function URL, or an `/api/*` route without the JWT authorizer
- Test-header sign-in outside tests and the local server
- Binding the local server to `0.0.0.0`
- ORMs or DynamoDB mappers, frontend frameworks or bundlers, authentication libraries, or new runtime dependencies in a feature Unit
