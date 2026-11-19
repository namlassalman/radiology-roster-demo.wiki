# Demo Test Plan

How the group checks the deployed roster page by hand. Each person signs in as one test user
and follows their steps for the week of **2026-12-07**, using the example data in
[[Example Data]].

**Passwords are never written here or in the repository.** The integration lead hands each
person their password directly, and each person types it at the sign-in page.

## Where the steps come from

Each step names the acceptance criteria it checks, in brackets, for example *[AC1.11.1]*. They
come from the user stories (`inception/user-stories/stories.md`), which were written from the
requirements (`requirements.md`), which in turn came from `vision.md`.

The expected names, grid, gap and hours come from the example data (`scripts/example-data.ts`).
The page behaviour comes from the refined mockups' interaction spec. The hour totals in C3 are
worked out from the example duties (AM 5 h, PM 5 h, CALL 14 h).

## Two kinds of step

- **Page steps:** click and read on the roster page. The page has two feature parts: the
  roster grid for everyone, and the Rules tab for the coordinator.
- **Console steps:** doctors, duties and leave have **no screens** of their own; by design, their
  effect shows on the roster. Test them from the browser console with the page's own signed-in
  API client:
  1. Sign in on the page.
  2. Press **F12** and open the **Console** tab.
  3. Paste the command shown and press Enter.

  `await RosterApp.api(...)` prints the API's answer. A refusal shows as an error with its
  status, for example `403`.

## When to run it

1. **Units landed:** the integration lead has landed every Unit that a step needs on `main`. All six were on `main` as of 2026-11-19.
2. **Deployed and smoke-tested:** the lead has deployed (`npx cdk deploy --profile deploy`), and `npm run smoke` has passed.
3. **Fresh data:** the lead has run `npm run seed`, so every tester starts from the same data.

## Who signs in as whom

Wafi, the integration lead, deploys and seeds but does not run the page tests.

| Person | Test user | Role | Why this user |
|---|---|---|---|
| Kelvin (rules) | `coord1` | coordinator | Runs Generate and Publish, the coordinator checks and the rules panel, and approves the leave in the late-leave test |
| Salman (doctors, roster) | `ben.ochieng`, then `asha.rao` | doctor | Ben is the doctor with the most duties and the suggested doctor for the gap; then Asha, the consultant on the two consultant-needed duties |
| Kenneth (leave) | `dana.novak` | doctor | Requests the late leave that triggers regeneration |
| Wei Min (duties) | `chen.li` | doctor | Already on approved leave for the whole week |

Salman signs out of `ben.ochieng` before signing in as `asha.rao`, or uses a private browser
window for the second user.

## Order

The coordinator goes first (steps C1-C4), because doctors only see a roster once it is
published. Everyone then does their doctor steps. Last, Kenneth and Kelvin do the late-leave
test together (L1-L3).

## coord1: Kelvin

**C1. Sign in** (skeleton) *[AC1.1.1]*
- [ ] Open the site and sign in as `coord1`. The header shows `coord1 (Coordinator)`.
- [ ] Generate, Publish and the Weeks selector are visible, and the side panel has the Gaps, Coverage and Rules tabs.

**C2. Generate** (roster, doctors, duties) *[AC1.11.1, AC1.11.2, AC1.12.1, AC1.16.1]*
- [ ] Go to the week of 2026-12-07 (or open the site with `?week=2026-12-07`), set Weeks to 1, and press **Generate**. The status reads DRAFT.
- [ ] The grid shows exactly:
  - 12-07 AM CT: Rao and Ochieng
  - 12-07 CALL XR: Ochieng
  - 12-08 AM MRI: Rao
  - 12-08 AM US: Novak
  - 12-08 AM XR: **[!] UNFILLED**
  - 12-09 PM XR: Ochieng
- [ ] Chen Li is on nothing.
- [ ] The Gaps tab lists 12-08 AM XR with "Dr Ben Ochieng is the only XR-trained doctor free; rest after call (hard) blocks Dr Ben Ochieng", and "suggested: Dr Ben Ochieng". The gap is expected: Li is on leave, and Ochieng is resting after his CALL.
- [ ] Press Generate again. The grid is identical.
- [ ] Any other week shows an empty grid, because the example data only has duties for 2026-12-07.

**C3. Coverage** (roster) *[AC1.15.1, AC1.15.2]*
- [ ] Open the Coverage tab. It lists the 12-08 AM XR gap with its reason and suggestion.
- [ ] Hours per doctor: Ochieng 24 (AM 5 + CALL 14 + PM 5), Rao 10, Novak 5, Li 0; every maximum is 40.

**C4. Publish** (roster) *[AC1.13.1, AC1.16.2]*
- [ ] Press **Publish**. The dialog names 2026-12-07 to 2026-12-13 and the 12-hour lock.
- [ ] Confirm. The status reads PUBLISHED. Tell the group the week is published.

**C5. Rules panel** (rules) *[AC1.8.1, AC1.10.1, AC1.10.2]*
- [ ] The Rules tab lists the three rules, each with a switch.
- [ ] Switch "rest after call" off and press "Generate with these rules". Ben now fills 12-08 AM XR.
- [ ] Switch it back on, generate and publish again, so the doctors see the expected week.
- [ ] While you are here, check the panel against the readability #TODO in [[Rules and Roster Generation]].

## ben.ochieng, then asha.rao: Salman

**B1. Sign in** (skeleton) *[AC2.1.1]*
- [ ] Sign in as `ben.ochieng`. The header shows `ben.ochieng (Doctor)`.
- [ ] There is no Generate, Publish, Weeks selector or Rules, Gaps or Coverage tab.

**B2. Published roster** (roster) *[AC2.6.1, AC2.6.2, AC1.12.3]*
- [ ] Before C4, the week shows "not published yet" and no doctors.
- [ ] After C4, the week shows the published roster, with your places in **bold** marked "(you)": 12-07 AM CT, 12-07 CALL XR, 12-09 PM XR.
- [ ] 12-08 AM XR shows as unfilled, with **no** suggestion, even though you are the suggested doctor.
- [ ] Tick "Only my duties". Only your three places are shown.

**B3. My duties and not allowed** (console) *[AC2.7.1, AC1.11.4]*
- [ ] `await RosterApp.api('/roster/mine?from=2026-12-07&to=2026-12-13')` lists exactly your three duties, and not 12-08 AM XR.
- [ ] `await RosterApp.api('/roster/generate', {method:'POST', body:{weekStart:'2026-12-07', weeks:1}})` fails with 403.

**A1. Roster as `asha.rao`** (skeleton, roster) *[AC2.1.1, AC2.6.1]*
- [ ] Sign out, then sign in as `asha.rao`. There are no coordinator controls.
- [ ] After C4, your places 12-07 AM CT and 12-08 AM MRI are bold with "(you)".

**A2. Doctors** (console) *[AC2.2.1, AC2.2.2]*
- [ ] `await RosterApp.api('/doctors')` lists four active doctors: Rao, Ochieng, Li, Novak.
- [ ] `await RosterApp.api('/doctors', {method:'POST', body:{id:'x', name:'X', grade:'resident', modalities:['CT'], maxHoursPerWeek:40}})` fails with 403.

## dana.novak: Kenneth

**D1. Sign in and roster** (skeleton, roster) *[AC2.1.1, AC2.6.1]*
- [ ] Sign in as `dana.novak`. There are no coordinator controls.
- [ ] After C4, your place 12-08 AM US is bold with "(you)".

**D2. Request leave** (console) *[AC2.3.1]*
- [ ] `await RosterApp.api('/leave', {method:'POST', body:{startDate:'2026-12-08', endDate:'2026-12-08', reason:'test'}})` answers with the request, `status: "pending"`, and your id as `doctorId`. Note its `id` and give it to Kelvin for L2.

## chen.li: Wei Min

**W1. Sign in and roster** (skeleton, roster) *[AC2.1.1, AC1.6.1]*
- [ ] Sign in as `chen.li`. There are no coordinator controls.
- [ ] After C4, you are on no duty all week, because of your approved leave from 12-07 to 12-09.

**W2. Leave** (console) *[AC2.5.1, AC2.3.1, AC2.4.1, AC2.3.2]*
- [ ] `await RosterApp.api('/leave')` includes your approved leave for 2026-12-07 to 2026-12-09.
- [ ] `await RosterApp.api('/leave', {method:'POST', body:{startDate:'2026-12-14', endDate:'2026-12-16', reason:'course'}})` answers `status: "pending"`. Note its `id`.
- [ ] `await RosterApp.api('/leave/<that id>/cancel', {method:'POST'})` succeeds, and the request no longer shows as pending in `await RosterApp.api('/leave')`.
- [ ] `await RosterApp.api('/leave', {method:'POST', body:{startDate:'2026-12-16', endDate:'2026-12-14'}})` fails with 400 (start after end).

## Late leave, together: Kenneth and Kelvin (leave, roster) *[AC1.14.1, AC1.14.2]*

**L1. Request.** Kenneth's leave request from D2 is pending, and Kenneth has its `id`.

**L2. Approve.** Kelvin, as `coord1`, runs
`await RosterApp.api('/leave/<id from D2>/approve', {method:'POST'})`.
- [ ] The answer has the leave as `approved`, and `followUps` shows the roster subscriber with `ok: true`.
- [ ] Approval more than 12 hours before 08:00 on 12-08 (Singapore time), which is the normal case before the demo date: reload the week of 2026-12-07. Novak is no longer on 12-08 AM US, and the place is either refilled or shown as unfilled, with no Publish needed.
- [ ] Approval within 12 hours of that duty: the duty keeps Novak, and the Coverage tab shows the clash.

**L3. Check.** Kenneth reloads as `dana.novak` and sees the published week without the 12-08 duty, or with it when it was locked.

After the late-leave test the data has changed. Before anyone tests again, Wafi resets it.
`npm run seed` rewrites the example items, but it does not remove the new leave requests,
which have their own ids.

## Recording results

Tick the boxes on a copy of this page in your notes, then tell Wafi (the lead) about any step
that fails: the step id (for example C2), what you saw, and a screenshot. Wafi files fixes
against the Unit named in the step heading.
