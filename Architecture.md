# Architecture

## On AWS

One CDK stack, `RosterApp`, in the integration lead's workshop account (Region `us-west-2` or
`us-east-1`, from the `deploy` profile).

```mermaid
graph LR
  Browser -->|HTTPS| CloudFront
  CloudFront -->|static files| S3[(Private S3 bucket)]
  CloudFront -->|/api/*, not cached| APIGW[API Gateway HTTP API]
  APIGW -->|JWT authorizer| Cognito[Cognito user pool]
  APIGW --> Lambda[One Lambda: Express 5 via serverless-http]
  Lambda --> DDB[(DynamoDB: doctors, duties, leave, rules, rosters)]
  Browser -->|managed login, PKCE| Cognito
```

| Part | Service | Notes |
|---|---|---|
| Roster page | S3 + CloudFront | Private bucket, read through Origin Access Control. HTTPS only |
| API address | CloudFront `/api/*` to API Gateway HTTP API | One address for page and API, so no CORS |
| Sign-in | Cognito user pool, managed login, groups `coordinator` and `doctor` | No self sign-up. Authorization code flow with PKCE |
| Backend | One Lambda (Node.js 22) running the whole Express app | Every route in one function, so Units never touch infrastructure |
| Data | DynamoDB, on-demand, one table per feature | Created by the skeleton; Units cannot add tables or indexes |

Stack outputs: `SiteUrl`, `UserPoolId` and one table name per table. The deploy writes
`config.json` to the bucket, so the page has no hard-coded IDs.

## Security basics

- Every `/api/*` route is behind the Cognito JWT authorizer. There is no Lambda function URL and the bucket is never public.
- `src/shared/auth.ts` builds `req.user` (`id`, `role`) from the access token's `username` and `cognito:groups`. The groups claim arrives as one string such as `"[coordinator doctor]"`. Coordinator wins when both groups are present.
- Tests and the local server sign in with `X-User-Id` and `X-User-Role` headers, accepted only when `AUTH_TEST_BYPASS=1`. The Lambda refuses to start with that flag set.
- The local server listens on `127.0.0.1` only.
- Every request body and query string is validated with `zod` (400 on failure).

## Shared components (the walking skeleton)

| Component | File | Purpose |
|---|---|---|
| AuthGuard | `src/shared/auth.ts` | Caller and role, `requireRole("coordinator")` |
| Errors | `src/shared/errors.ts` | One error body `{error, message, details}` and the status mapping |
| TableAccess | `src/shared/db.ts`, `src/shared/tables.ts` | The only database code: `getItem`, `putItem`, `deleteItem`, `query`, in DynamoDB and in-memory versions |
| DutyCalendar | `src/shared/time.ts` | Duty intervals in `ROSTER_TIME_ZONE`, weeks, months, the 12-hour lock |
| PlacementChecker | `src/shared/rules.ts` | `checkPlacement` and the six rule schemas |
| DomainEvents | `src/shared/events.ts` | In-process `leave.approved` event |
| WebShell | `web/index.html`, `web/app.js` | Sign-in, API client, layout; loads `web/features/roster.js` and, for coordinators, `web/features/rules.js` |

## Feature components

| Component | Folder | Owns |
|---|---|---|
| Doctors | `src/features/doctors/` | Doctor, doctors table |
| Duties | `src/features/duties/` | Duty, duties table |
| Leave | `src/features/leave/` | LeaveRequest, leave table; publishes `leave.approved` |
| Rules | `src/features/rules/`, `web/features/rules.js` | Rule, rules table; the rules panel |
| Roster | `src/features/roster/`, `web/features/roster.js` | Roster, rosters table; the roster page; subscribes to `leave.approved` |

Each feature has `router.ts` (validation, role checks), `service.ts` (logic) and
`repository.ts` (table helpers only). Features never import each other. They read other
features' tables through the table helpers, using the keys fixed in Contract Design.

## Key decisions

| ADR | Decision |
|---|---|
| ADR-001 | Split by feature, with shared skeleton components |
| ADR-002 | Features read each other's data through the table helpers, never through each other's code |
| ADR-003 | Approving leave triggers roster regeneration through an in-process event hook |
| ADR-004 | One configured time zone and a shared DutyCalendar; a CALL belongs to its start date |
| ADR-005 | `checkPlacement` is a pure shared function that also owns the rule schemas |
| ADR-006 | A roster is stored per week and version (`draft` or `published`) |

Full records: `inception/domain-design/decisions.md`.

## Tables (contract C1)

| Table | Key | Indexes |
|---|---|---|
| doctors | `pk: "DOCTOR"`, `sk: <id>` | none |
| duties | `pk: "DUTY"`, `sk: <id>` | `byDate`: `<date>#<start hour>#<id>` |
| leave | `pk: "LEAVE"`, `sk: <id>` | `byDoctor`, `byStatus` |
| rules | `pk: "RULE"`, `sk: <id>` | none |
| rosters | `pk: draft\|published`, `sk: <Monday of the week>` | none |
