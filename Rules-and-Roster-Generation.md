# Rules and Roster Generation

## Duty times

| Type | Time | Hours |
|---|---|---|
| `AM` | 08:00-13:00 | 5 |
| `PM` | 13:00-18:00 | 5 |
| `CALL` | 18:00 to 08:00 the next day | 14 |

Times are in one configured time zone (`ROSTER_TIME_ZONE`). Intervals include the start and
exclude the end, so a CALL ending at 08:00 does not overlap an AM duty starting at 08:00. A
CALL counts against the date it **starts**, for leave, weeks (Monday to Sunday) and months.

## Always-on checks

These apply to every placement and cannot be switched off. A doctor is never placed on a duty
when:

1. they are not trained for the duty's modality;
2. they have approved leave on the duty's date (a CALL's start date);
3. they already have a duty that overlaps it in time;
4. the duty needs a consultant, they are a resident, and no consultant is already on it;
5. they already have another daytime duty (AM or PM) that day;
6. they are already on this duty.

## Rule types

Each rule has a type, settings, a strength (`hard` = never broken, `soft` = followed when
possible) and an on/off switch.

| Type | Settings | Broken when |
|---|---|---|
| Modality assignment | `who` (doctors or a grade), `modalities`, `mode: only\|preferOn` | `only`: a doctor in `who` is on a modality not listed. `preferOn`: a listed modality gets a doctor not in `who` |
| Duty limit | `dutyType`, `max`, `per: week\|month` | the doctor's count of that duty type exceeds `max` |
| Rest after call | none | an AM duty the morning after the doctor's CALL |
| Weekly hours | none | the doctor's hours that week exceed their maximum |
| Consultant cover | `modalities` | the last open place of such a duty goes to a resident with no consultant on it |
| Fair share | `dutyType` | the doctor's count exceeds the lowest count among trained active doctors + 1 |

A rule is refused (400) when its settings are invalid, for example a modality the named doctor
is not trained for. Two enabled hard "only" modality rules for the same doctor with no common
modality contradict each other (409).

## `checkPlacement`

One pure function in `src/shared/rules.ts`, used by both the rules Unit ("can this doctor take
this duty?") and the roster Unit (generation), so they always agree. It takes the doctor, the
duty, the doctor's approved leave and other duties, the doctors already on the duty, the
enabled rules and the period's duty counts, and returns:

- `allowed`: false if any always-on check or enabled hard rule is broken;
- `broken[]`: every broken check and rule, with its strength and reason.

## Generation

Generation is deterministic: the same doctors, duties, leave, rules and lock time give the
same roster.

1. After every placement, recount the allowed doctors for each open place.
2. Fill the place with the fewest allowed doctors first. Ties: duty start date and time, then duty id.
3. For that place pick the doctor with the fewest broken soft rules, then the fewest duties that calendar month, then the lowest id.
4. When no open place has an allowed doctor left, every remaining place becomes a **gap**, with its reason and a **suggested doctor**: one who passes every always-on check and breaks the fewest hard rules. A suggestion is shown to the coordinator only and never counts as a placement.

A gap's reason names the doctor rather than using a pronoun, for example: "Dr Ben Ochieng is
the only XR-trained doctor free; rest after call (hard) blocks Dr Ben Ochieng". When no
trained doctor passes the always-on checks: "No XR-trained doctor is free on 2026-12-08 AM"
(or "No consultant trained in MRI is free on ..." when the duty needs a consultant).

It must finish in under 5 seconds for 20 doctors and 100 duties, and in under 10 seconds for
an 8-week run (20 doctors, about 200 duties). A run that reaches 15 seconds is stopped: nothing
is written, and the coordinator is asked to generate fewer weeks.

> **#TODO (dev lead):** raise the Lambda timeout in `infra/roster-stack.ts` from 15 s to 20 s,
> so a run that hits the 15-second soft cut-off can still answer cleanly. **This is a
> condition for landing u6-roster.** Also add the cut-off response to contract C9 for
> `POST /roster/generate` (and for the late-leave follow-up): 409 `conflict`, "Generation took
> longer than 15 seconds; generate fewer weeks". Then look at
> supporting longer runs (more weeks, or regeneration after late leave over a long published
> run), possibly asynchronously, instead of inside one API request (API Gateway's HTTP API
> stops any request at about 30 seconds).

## Publishing and the 12-hour lock

Publishing replaces what everyone sees for those weeks and removes their drafts. Duties
starting within 12 hours of "now" are **locked**: their published doctors never change through
generating, publishing or automatic regeneration. An empty place on a locked duty may still be
filled if a doctor is allowed.

The roster page's Generate and Publish act on the shown week by default; a Weeks selector
(1-8) beside the buttons covers more.

When leave is approved for a doctor in a published period, the whole published run those weeks
came from is regenerated and republished automatically. If the doctor is on a locked duty, the
place stays as published and shows on the coverage report as a clash.
