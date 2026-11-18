# Example Data

Made-up data, loaded into the deployed tables by `npm run seed`, so the roster page has
something to show. The roster generated from it is the main acceptance test (AC1.11.1).

## Doctors

| Id (username) | Name | Grade | Modalities |
|---|---|---|---|
| `asha.rao` | Dr Asha Rao | consultant | CT, MRI |
| `ben.ochieng` | Dr Ben Ochieng | resident | CT, XR |
| `chen.li` | Dr Chen Li | resident | US, XR |
| `dana.novak` | Dr Dana Novak | consultant | MRI, US |

The coordinator signs in as `coord1`.

## Duties, week of 2026-12-07

| Date | Type | Modality | Needs | Consultant needed |
|---|---|---|---|---|
| 2026-12-07 | AM | CT | 2 | yes |
| 2026-12-07 | CALL | XR | 1 | no |
| 2026-12-08 | AM | MRI | 1 | yes |
| 2026-12-08 | AM | US | 1 | no |
| 2026-12-08 | AM | XR | 1 | no |
| 2026-12-09 | PM | XR | 1 | no |

## Leave and rules

- Leave: Dr Chen Li, 2026-12-07 to 2026-12-09, approved.
- Rest after call, **hard**: no AM duty the morning after a CALL.
- Modality assignment, **soft**: prefer residents on XR.
- Duty limit, **hard**: at most 1 CALL per doctor per week.

## Expected roster

| Duty | Doctors |
|---|---|
| 2026-12-07 AM CT | Dr Asha Rao, Dr Ben Ochieng |
| 2026-12-07 CALL XR | Dr Ben Ochieng (the only XR-trained doctor free) |
| 2026-12-08 AM MRI | Dr Asha Rao |
| 2026-12-08 AM US | Dr Dana Novak (the only US-trained doctor free) |
| 2026-12-08 AM XR | **Gap**: Dr Ben Ochieng is the only XR-trained doctor free, and "rest after call" (hard) blocks him. He is the suggested doctor |
| 2026-12-09 PM XR | Dr Ben Ochieng (soft rule: residents on XR) |

Dr Chen Li is on nothing that week (leave). Filling the hardest place first matters here: a
generator that put Dr Novak on MRI first would leave US empty.

With "rest after call" switched off, Dr Ben Ochieng fills 2026-12-08 AM XR.
