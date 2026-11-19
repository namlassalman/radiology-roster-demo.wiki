# Demo Test Plan

How the group checks the deployed roster page by hand. Each person signs in as one test user
and follows their steps for the week of **2026-12-07**, using the example data in
[[Example Data]].

**Passwords are never written here or in the repository.** The integration lead hands each
person their password directly, and each person types it at the sign-in page.

## When to run it

1. **Units landed:** the integration lead has landed every Unit that a step needs on `main`. The step headings name the Unit.
2. **Deployed and smoke-tested:** the lead has deployed (`npx cdk deploy --profile deploy`), and `npm run smoke` has passed.
3. **Fresh data:** the lead has run `npm run seed`, so every tester starts from the same data.

A step whose Unit has not landed yet is skipped and marked "not landed".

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

**C1. Sign in** (skeleton)
- [ ] Open the site and sign in as `coord1`. The header shows `coord1 (Coordinator)`.
- [ ] Generate, Publish and the Weeks selector are visible.
- [ ] The side panel has the Gaps and Coverage tabs, plus the Rules tab once the rules Unit has landed.

**C2. Generate** (roster, doctors, duties)
- [ ] Go to the week of 2026-12-07, leave Weeks at 1, and press **Generate**. The status reads DRAFT.
- [ ] The grid shows exactly:
  - 12-07 AM CT: Rao and Ochieng
  - 12-07 CALL XR: Ochieng
  - 12-08 AM MRI: Rao
  - 12-08 AM US: Novak
  - 12-08 AM XR: **[!] UNFILLED**
  - 12-09 PM XR: Ochieng
- [ ] Chen Li is on nothing.
- [ ] The Gaps tab lists 12-08 AM XR with "Dr Ben Ochieng is the only XR-trained doctor free; rest after call (hard) blocks Dr Ben Ochieng", and "suggested: Dr Ben Ochieng".
- [ ] Press Generate again. The grid is identical.

**C3. Coverage** (roster)
- [ ] Open the Coverage tab. It lists the 12-08 AM XR gap with its reason and suggestion.
- [ ] Hours per doctor: Ochieng 24 (AM 5 + CALL 14 + PM 5), Rao 10, Novak 5, Li 0; every maximum is 40.

**C4. Publish** (roster)
- [ ] Press **Publish**. The dialog names 2026-12-07 to 2026-12-13 and the 12-hour lock.
- [ ] Confirm. The status reads PUBLISHED. Tell the group the week is published.

**C5. Rules panel** (rules)
- [ ] Switch "rest after call" off and press "Generate with these rules". Ben now fills 12-08 AM XR.
- [ ] Switch it back on, generate and publish again, so the doctors see the expected week.
- [ ] While you are here, check the panel against the readability #TODO in [[Rules and Roster Generation]].

## ben.ochieng, then asha.rao: Salman

**B1. Sign in** (skeleton)
- [ ] Sign in as `ben.ochieng`. The header shows `ben.ochieng (Doctor)`.
- [ ] There is no Generate, Publish, Weeks selector or Rules, Gaps or Coverage tab.

**B2. Published roster** (roster)
- [ ] Before C4, the week shows "not published yet" and no doctors.
- [ ] After C4, the week shows the published roster, with your places in **bold** marked "(you)": 12-07 AM CT, 12-07 CALL XR, 12-09 PM XR.
- [ ] 12-08 AM XR shows as unfilled, with **no** suggestion, even though you are the suggested doctor.
- [ ] Tick "Only my duties". Only your three places are shown.

**B3. Not allowed** (roster, doctors, duties)
- [ ] Try a coordinator action you can reach, or ask Kelvin to call `/api/roster/generate` with your sign-in. The answer is 403.

**A1. Sign in and roster as `asha.rao`** (skeleton, roster)
- [ ] Sign out, then sign in as `asha.rao`. There are no coordinator controls.
- [ ] After C4, your places 12-07 AM CT and 12-08 AM MRI are bold with "(you)".

**A2. Doctors list** (doctors)
- [ ] The active doctors list shows Rao, Ochieng, Li and Novak.
- [ ] Trying to add or edit a doctor gives 403.

## dana.novak: Kenneth

**D1. Sign in and roster** (skeleton, roster)
- [ ] Sign in as `dana.novak`. There are no coordinator controls.
- [ ] After C4, your place 12-08 AM US is bold with "(you)".

**D2. Request leave** (leave)
- [ ] Request leave for 2026-12-08 to 2026-12-08 with reason "test". It shows as pending, and as yours.

## chen.li: Wei Min

**W1. Sign in and roster** (skeleton, roster)
- [ ] Sign in as `chen.li`. There are no coordinator controls.
- [ ] After C4, you are on no duty all week (approved leave 12-07 to 12-09).

**W2. Leave** (leave)
- [ ] Your approved leave for 2026-12-07 to 2026-12-09 is listed.
- [ ] Request leave for 2026-12-14 to 2026-12-16 with reason "course". It shows as pending.
- [ ] Cancel it. It is gone from the pending list.

## Late leave, together: Kenneth and Kelvin (leave, roster)

**L1. Request.** Kenneth's leave request from D2 is pending.

**L2. Approve.** Kelvin, as `coord1`, approves Novak's leave for 2026-12-08.
- [ ] Approval more than 12 hours before 08:00 on 12-08 (Singapore time), which is the normal case before the demo date: the week is regenerated and republished on its own. Novak is no longer on 12-08 AM US, and the place is either refilled or shown as unfilled.
- [ ] Approval within 12 hours of that duty: the duty keeps Novak, and the Coverage tab shows the clash.

**L3. Check.** Kenneth reloads as `dana.novak` and sees the published week without the 12-08 duty, or with it when it was locked.

## Recording results

Tick the boxes on a copy of this page in your notes, then tell Wafi (the lead) about any step
that fails: the step id (for example C2), what you saw, and a screenshot. Wafi files fixes
against the Unit named in the step heading.
