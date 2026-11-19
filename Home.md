# Radiology Roster

A small web application that replaces the radiology department's spreadsheet duty roster.
The roster coordinator keeps the doctors, the duties that need cover, leave requests and the
rules in one place. The app then **generates** a roster that never breaks an always-on check or
a hard rule, shows every gap with its reason, and lets doctors request leave and see their
duties.

It is built by group 7 of the AI-DLC workshop. Each group member builds one feature, in
parallel, after a shared walking skeleton.

## Team and Unit status

Who builds what comes from `unit_split.md` in the repository. Status as of 2026-11-19.

| Unit | Owner | Role | Covers | Status |
|---|---|---|---|---|
| `u1-skeleton` Walking skeleton | Wafi | Delivery and architecture (integration lead) | Every shared file, the whole AWS stack, the page shell, seed and smoke scripts | ✅ Done, on `main` and deployed |
| `u2-doctors` Doctors | Salman | Product | Add, edit, deactivate and activate doctors; list active doctors | 📦 Built and approved (38 tests pass); published for Wafi to land. See [[Doctors Unit]] |
| `u3-duties` Duties | Wei Min | Quality | AM, PM and CALL duties by date and modality; cancel | 📦 Committed and published to its claim branch (`c22087e`); waiting for Wafi to land. See [[Duties Unit]] |
| `u4-leave` Leave | Kenneth | SecOps | Request, approve, reject and cancel leave | 📦 Committed and published to its claim branch (`cb5f59e`); waiting for Wafi to land. See [[Leave Unit]] |
| `u5-rules` Rules | Kelvin | Design | The six rule types, "can this doctor take this duty?", the rules panel | 🔨 Claimed, in progress in Kelvin's clone |
| `u6-roster` Roster | Salman | Product | Generate, publish and regenerate the roster; gaps, coverage, the roster page | 🔨 Code built (83 tests pass), under review, then waiting for approval. Lands only after the Lambda timeout is raised to 20 s. See [[Roster Unit]] |

Nothing but the skeleton has landed on `main` yet. Status for Units built in other clones is
updated when their owners report it or when they land. Details per Unit: [[Units and Delivery]].

## Who uses it

| Role | Can do |
|---|---|
| **Coordinator** (Cognito group `coordinator`) | Everything: doctors, duties, rules, decide leave, generate and publish the roster, see the coverage report |
| **Doctor** (Cognito group `doctor`) | Request and cancel their own leave, see their own duties, the published roster, the active doctors and approved leave |

A user in neither group gets 403. A call with no sign-in token gets 401.

## Pages in this wiki

- [[Architecture]]: how the app is put together on AWS, and the shared parts
- [[Units and Delivery]]: the six Units, who builds what, and the order
  - [[Doctors Unit]], [[Duties Unit]], [[Leave Unit]] and [[Roster Unit]]: design, code, review and landing details
- [[API Reference]]: every `/api` route and who may call it
- [[Rules and Roster Generation]]: the always-on checks, the six rule types, and how generation fills places
- [[Getting Started]]: running and testing locally
- [[Deployment]]: how the integration lead deploys, seeds and checks the stack
- [[Team Practices]]: branching, landing checks, testing and code style
- [[Example Data]]: the demo week and the roster it must produce

## Where the detail lives

This wiki is a summary. The source documents are in the repository under
`aidlc/spaces/default/intents/261118-radiology-roster/`:

| Topic | File |
|---|---|
| The original brief | `vision.md` (repo root) |
| Requirements | `inception/requirements-analysis/requirements.md` |
| User stories | `inception/user-stories/stories.md` |
| Components and decisions | `inception/domain-design/components.md`, `decisions.md` |
| Units | `inception/units-generation/unit-of-work.md` |
| Contracts (tables, APIs, events) | `inception/contract-design/contract-summary.md` |
| Delivery plan | `inception/delivery-planning/bolt-plan.md` |
| Per-Unit designs | `construction/<unit>/` |
| Technical environment | `aidlc/spaces/default/knowledge/aidlc-shared/technical-environment.md` |
