# Roster Unit (`u6-roster`)

Owner: SalmanJafferCFA. Claim branch: `claim/e52f7496/u6-roster`.

The coordinator generates a draft roster for one or more weeks, sees the gaps and the coverage
report, and publishes it; doctors see the published roster and their own duties. Approving late
leave regenerates and republishes the published run automatically. The Unit writes only the
rosters table and reads doctors, duties, approved leave and rules through the table helpers.

## Progress

| Stage | Status |
|---|---|
| Functional Design | Approved |
| NFR Requirements | Approved |
| NFR Design | Waiting for approval |
| Infrastructure Design | Not started |
| Code Generation | Not started |

## Landing conditions (need the integration lead)

1. **Lambda timeout 15 s -> 20 s** in `infra/roster-stack.ts`, so a run stopped at the 15-second
   soft cut-off still answers cleanly. The roster Unit does not land until this is on `main`.
2. **Contract C9:** add 409 `conflict`, "Generation took longer than 15 seconds; generate fewer
   weeks", to `POST /roster/generate` (and to the late-leave follow-up).

See the #TODO in [[Rules and Roster Generation]].

## Routes

| Route | Who | Success | Refusals |
|---|---|---|---|
| `POST /api/roster/generate` | coordinator | 200, the draft weeks | 400, 403, 409 (15 s cut-off) |
| `POST /api/roster/publish` | coordinator | 200, the published weeks | 400, 403, 409 (a week has no draft) |
| `GET /api/roster/weeks/{weekStart}` | any (`version=draft` coordinator only) | 200 | 400, 403, 404 |
| `GET /api/roster/mine?from&to` | any | 200, the caller's published duties (may be empty) | 400 |
| `GET /api/roster/weeks/{weekStart}/coverage` | coordinator | 200 | 400, 403, 404 |

Doctors never see drafts, suggested doctors or broken soft rules.

## Decisions made in design

| Question | Decision |
|---|---|
| Gap reason wording | Names the doctor, no pronoun: "Dr Ben Ochieng is the only XR-trained doctor free; rest after call (hard) blocks Dr Ben Ochieng" |
| What late-leave regeneration covers | The whole published run the leave touches, not only the touched weeks |
| Weeks per Generate/Publish on the page | A Weeks selector (1-8), default 1 (the shown week) |
| Empty place on a locked duty | May still be filled; locked doctors never change |
| Speed | 4 weeks under 5 s, 8 weeks under 10 s, soft cut-off at 15 s (nothing written, 409) |
| Cut-off while the Lambda timeout is 15 s | Wait: the 20 s timeout is a landing condition |
| After Publish | The published weeks' drafts are removed |

## Rules in short

- Fill order: the place with the fewest allowed doctors first; then the doctor with the fewest
  broken soft rules, the fewest duties that month, the lowest id. Gaps are decided last.
- Every placement is checked with the shared `checkPlacement`; same inputs give the same roster.
- Late leave that hits the cut-off keeps the runs already republished and names the rest in the
  approval's warning.
- Logs: one `roster run` line per run, a warning at the cut-off, one line after late-leave
  regeneration; no names or reasons in logs.

## Known open review points

- Publishing merges published and draft doctors without re-checking them (Functional Design
  review R-02), and which run a published week records is not yet stated (R-01).
- The `leave.approved` payload check should ignore unknown fields (NFR Design review R-01).

Design documents: `aidlc/spaces/default/intents/261118-radiology-roster/construction/u6-roster/`.
