# Units and Delivery

The work is split into six Units: a walking skeleton first, then five feature Units built at
the same time, one person each, in their own clone.

| Unit | Size | Stories | Delivers |
|---|---|---|---|
| `u1-skeleton` | L | US1.1, US1.17, US2.1 | Every shared file, the whole CDK stack, the page shell, seed and smoke scripts |
| `u2-doctors` | S | US1.2, US1.3, US2.2 | `src/features/doctors/`, `test/doctors/` |
| `u3-duties` | S | US1.4, US1.5 | `src/features/duties/`, `test/duties/` |
| `u4-leave` | M | US1.6, US2.3-US2.5, half of US1.14 | `src/features/leave/`, `test/leave/` |
| `u5-rules` | M | US1.7-US1.10 | `src/features/rules/`, `test/rules/`, `web/features/rules.js` |
| `u6-roster` | XL | US1.11-US1.13, US1.15, US1.16, US2.6, US2.7, half of US1.14 | `src/features/roster/`, `test/roster/`, `web/features/roster.js` |

Every feature Unit depends only on the skeleton.

## Status

| Unit | Status |
|---|---|
| `u1-skeleton` | Done: built, checked and approved |
| `u2-doctors` (Salman) | Landed on `main` (merge `6208d62`) (see [[Doctors Unit]]) |
| `u3-duties` (Wei Min) | Landed on `main` (merge `837ce9b`) (see [[Duties Unit]]) |
| `u5-rules` (Kelvin) | Landed on `main` (merge `291e173`) |
| `u4-leave` (Kenneth) | Published; waiting for the integration lead to land (see [[Leave Unit]]) |
| `u6-roster` (Salman) | Published (`ce6c7d4`); waiting for the lead to pin and land. Lands only after the 20 s Lambda timeout and the C9 roster entries are on `main` (see [[Roster Unit]]) |

## Order (the Bolt plan)

1. **Bolt 1, walking skeleton.** Built, landed and deployed by the integration lead before any feature Unit is claimed. Done.
2. **Bolts 2-6, the feature Units, in parallel.** Claim order: roster first (largest), then rules, leave, doctors, duties. They may land on `main` in any order.

After every landing the lead deploys, runs `npm run smoke` and signs in. Once roster and
leave have both landed, the lead also checks automatic regeneration after late leave
(AC1.14.1) on the deployed app.

## Demo per Bolt

| Bolt | Demo |
|---|---|
| Roster | Generate the week of 2026-12-07, see the expected grid and the one gap, then Publish |
| Rules | Switch "rest after call" off and regenerate: Dr Ochieng fills 2026-12-08 AM XR |
| Leave | Approve Dr Novak's leave for 2026-12-08 on a published week: the roster republishes without her |
| Doctors | Deactivate Dr Novak, regenerate: she is on no duty |
| Duties | Cancel 2026-12-09 PM XR, regenerate: it is gone from the grid |

## Claiming a Unit

Each person works in their own clone. One clone can hold one Unit claim.

1. Clone the repo and run `npm install`.
2. In Claude Code, run `/aidlc intent radiology-roster`, then `/aidlc --claim <unit> --team "<your name>"`.
3. Run `/aidlc` to work through Functional Design, NFR Requirements, NFR Design, Infrastructure Design and Code Generation for that Unit, with an approval after each stage.
4. When it is done, the integration lead pins, reviews and lands it on `main` with a merge commit.

## Rules for feature Units

- Add files only in `src/features/<feature>/` and `test/<feature>/`. The roster Unit also edits `web/features/roster.js`, and the rules Unit `web/features/rules.js`.
- Never edit shared files (`package.json`, `cdk.json`, `infra/*`, `src/app.ts`, `src/server.ts`, `src/lambda.ts`, `src/shared/*`, `web/index.html`, `web/app.js`, `scripts/*`, test setup).
- Never add a table, an index or a dependency. Ask the integration lead.
- Never import another feature's code.
- Check a doctor against a duty only with `checkPlacement` (rules and roster Units).
