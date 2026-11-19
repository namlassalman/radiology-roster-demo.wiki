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

## #TODO (Kelvin): make the rules panel easier to read

Reviewed on 2026-11-19 against `main` (merge `291e173`). With the example data, the Rules tab
shows each rule as a checkbox and three unstyled pieces of text with nothing between them:

```text
[x] Rest after callHARDNo AM duty the morning after a CALL
[x] Modality assignmentSOFTPrefer residents on XR
[x] Duty limitHARDAt most 1 CALL per doctor per week
```

**Problems**

1. **The text runs together.** The type name, the strength and the description are separate `<span>`s with no space or separator, and `web/styles.css` has no `rules-*` styles.
2. **HARD and SOFT are not explained.** A coordinator has to know that hard means "never broken" and soft means "followed when possible".
3. **Shorthand and system names.** AM, CALL and XR are codes, and "Modality assignment" and "Duty limit" are internal rule-type names. Each row says the same thing twice, in jargon.
4. **The switch has no "On"/"Off" word** next to it.
5. **Rules that name doctors would show usernames** ("asha.rao reports CT only"), not names, and "reports" is radiology shorthand.

**Suggested wording**: one plain sentence per rule, with the strength in words:

| Rule | Now | Suggested |
|---|---|---|
| `rest_after_call` | Rest after call · HARD · No AM duty the morning after a CALL | **No morning duty after a night on call.** *Always applied.* |
| `modality_assignment`, `preferOn` | Modality assignment · SOFT · Prefer residents on XR | **Give X-ray (XR) duties to residents where possible.** *Followed when possible.* |
| `duty_limit` | Duty limit · HARD · At most 1 CALL per doctor per week | **No more than 1 on-call night per doctor each week.** *Always applied.* |
| `modality_assignment`, `only` | Dr X reports CT only | **Dr Asha Rao only works CT duties.** (doctor's name, not id) |
| `weekly_hours` | Stay within each doctor's maximum hours per week | **Keep each doctor within their weekly hours.** |
| `consultant_cover` | Every CT duty has at least one consultant | **Every CT duty has a consultant on it.** |
| `fair_share` | Spread CALL duties evenly across doctors | **Share on-call nights evenly between doctors.** |

Modality names for the sentences: CT, MRI, ultrasound (US), X-ray (XR). Duty names: morning
(AM), afternoon (PM), on-call night (CALL).

**Where the changes go** (the rules Unit's own files, no shared file):

- `describeRule` in `src/features/rules/service.ts`: the new sentences, with doctors' names looked up from the doctors table.
- `web/features/rules.js`:
  - show the sentence as the main text and the strength as "Always applied" or "Followed when possible";
  - add an "On"/"Off" label to the switch;
  - show the type as a small tag, or drop it;
  - put spacing or separators between the parts, for example with inline styles or a `<small>` tag, so `web/styles.css` does not need changing.
- `test/rules/`: update the description and panel tests to the new text.

**Follow-up in the roster Unit (Salman):** the roster's gap reasons and Coverage tab use the
same rule-type labels ("rest after call (hard)"). Once the wording above is agreed, the roster
switches to it so both screens say the same thing. Because the roster's example-week test
checks the exact gap reason, that test changes with it.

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
