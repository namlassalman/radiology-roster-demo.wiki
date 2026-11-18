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

## Not allowed

- Editing shared files, or another feature's folder, from a feature Unit
- Adding a DynamoDB table or index from a feature Unit (ask the integration lead)
- A public S3 bucket, a Lambda function URL, or an `/api/*` route without the JWT authorizer
- Test-header sign-in outside tests and the local server
- Binding the local server to `0.0.0.0`
- ORMs or DynamoDB mappers, frontend frameworks or bundlers, authentication libraries, or new runtime dependencies in a feature Unit
