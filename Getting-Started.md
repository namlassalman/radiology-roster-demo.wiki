# Getting Started

## Prerequisites

- Node.js 22 and npm
- Git
- No AWS account is needed to run or test locally

## Set up

```bash
git clone https://github.com/capmerah/aidlc-ws-group-7.git
cd aidlc-ws-group-7
npm install
```

## Commands

| Command | What it does |
|---|---|
| `npm start` | Local server on `127.0.0.1:3000` (set `PORT` to change), in-memory tables, test sign-in headers |
| `npm test` | Every test, with Vitest and Supertest, on the in-memory tables. No AWS needed |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |
| `npm run seed` | Loads the example data into the deployed tables (integration lead) |
| `npm run smoke` | Checks the deployed page loads and `/api/*` without a token gets 401 (integration lead) |

## Calling the local API

Locally there is no Cognito. Identify yourself with headers:

```bash
curl -H 'X-User-Id: coord1' -H 'X-User-Role: coordinator' http://127.0.0.1:3000/api/doctors
```

These headers work only when `AUTH_TEST_BYPASS=1` (set by `npm start` and the test setup),
never on the deployed Lambda.

## Writing tests

Tests live in `test/<feature>/`. `test/setup.ts` sets `DB_MODE=memory` and
`AUTH_TEST_BYPASS=1`, so seed the in-memory tables and call the app with Supertest:

```ts
import request from "supertest";
import { buildApp } from "../../src/app.js";

const res = await request(buildApp())
  .post("/api/duties")
  .set("X-User-Id", "ben.ochieng").set("X-User-Role", "doctor")
  .send({ date: "2026-12-07", type: "AM", modality: "CT", doctorsNeeded: 2, needsConsultant: true });
// expect 403
```

Each tested module covers the happy path and at least two error or edge cases, including the
403 for doctors on coordinator routes and the 400 for invalid input.
