**Sources used:** `step-02-three-deliverables/work/claude/figures.csv` (open invoices and days overdue) and `copperleaf/policies/credit-and-collections-policy.md`, **version 4.0** (effective 1 March 2026), sections 4, 5 and 6.2. Credit limit for the hold note from `copperleaf/customers.csv`.

# Draft reminder list, run 1: as of Monday 2 November 2026

**Status:** DRAFT for the Credit Controller (Ben) and Finance Manager (Rosa) to check. Nothing has been sent and nobody has been contacted (policy 5.3: a person reads and sends every customer message).

**Prepared by:** Claude, in an automated scheduled run. Not yet checked by a person.

## How the stage was chosen

For each overdue invoice, the stage is the **highest** point on the section 5.1 schedule (7, 21, 35, 45 or 60 days overdue) that its days overdue have reached. Days overdue were taken from `figures.csv` and spot-checked against the due dates (counted to 2 November 2026; all 15 overdue rows agree).

## Reminders and actions due

| Invoice | Customer | Due date | Open amount | Days overdue | Stage reached | Action (policy 5.1) | Who |
| --- | --- | --- | ---: | ---: | ---: | --- | --- |
| INV-4141 | Harbourline Hotels Group (C001) | 2026-08-22 | 1,414.76 | 72 | 60 | Account placed on hold (section 4) | Finance Manager (Credit Controller proposes, Finance Manager approves; Owner told the same day, because the limit is 25,000, above 10,000) |
| INV-4161 | Harbourline Hotels Group (C001) | 2026-09-05 | 1,115.12 | 58 | 45 | Final notice, signed by the Finance Manager | Finance Manager (Credit Controller drafts) |
| INV-4193 | Harbourline Hotels Group (C001) | 2026-09-25 | 2,583.78 | 38 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| INV-4196 | Pocket Espresso Bar (C009) | 2026-09-26 | 210.07 | 37 | 35 | Phone call to the customer's accounts contact | Credit Controller |
| INV-4206 | Pocket Espresso Bar (C009) | 2026-10-04 | 129.15 | 29 | 21 | Second reminder, with a statement of the account | Credit Controller |
| INV-4207 | Harbourline Hotels Group (C001) | 2026-10-04 | 2,852.39 | 29 | 21 | Second reminder, with a statement of the account | Credit Controller |
| INV-4217 | Seven Bridges Hostel (C030) | 2026-10-14 | 341.14 | 19 | 7 | Friendly reminder email | Credit Controller |
| INV-4220 | Riverside Deli (C010) | 2026-10-16 | 495.46 | 17 | 7 | Friendly reminder email | Credit Controller |
| INV-4221 | Maple Court Care Home (C024) | 2026-10-17 | 1,487.44 | 16 | 7 | Friendly reminder email | Credit Controller |
| INV-4224 | Westgate College Catering (C019) | 2026-10-18 | 3,037.99 | 15 | 7 | Friendly reminder email | Credit Controller |
| INV-4231 | Westgate College Catering (C019) | 2026-10-24 | 941.00 | 9 | 7 | Friendly reminder email | Credit Controller |
| INV-4234 | Fig & Honey Patisserie (C025) | 2026-10-25 | 187.61 | 8 | 7 | Friendly reminder email | Credit Controller |

**12 invoices, 14,795.91 in total**: 1 hold (1,414.76), 1 final notice (1,115.12), 2 phone calls (2,793.85), 2 second reminders (2,981.54), 6 friendly reminders (6,490.64).

## Overdue but no stage reached yet (under 7 days)

| Invoice | Customer | Open amount | Days overdue | Next stage |
| --- | --- | ---: | ---: | --- |
| INV-4237 | Morning Tide Coffee (C005) | 202.72 | 5 | Friendly reminder at 7 days (4 November) |
| INV-4238 | Harbourline Hotels Group (C001) | 2,245.74 | 5 | Friendly reminder at 7 days (4 November) |
| INV-4245 | Fig & Honey Patisserie (C025) | 521.27 | 2 | Friendly reminder at 7 days (7 November) |

## Left out

- **INV-4199, Brickyard Bistro (C004), 1,084.06, 33 days overdue: disputed.** Reminders stop until the dispute is settled (policy 6.2). Brickyard's other open invoice, INV-4283, is not yet due, so nothing else on that account is chased.
- The 24 invoices marked "not yet due" in `figures.csv`.

## Points for the person checking

1. **Check against the ledger first (policy 5.2).** This list uses the step 2 `figures.csv` as the open-items source. Before anything is sent, confirm each invoice is still unpaid, not credited and not disputed, including any payments received since that file was made.
2. **Harbourline's hold covers the whole account.** INV-4141 is more than 60 days overdue, which meets the first hold trigger in section 4.1. While on hold, no new orders go out on credit (4.2). The hold is a proposal for Rosa to approve, and Amira must be told the same day (4.3). Harbourline has five open overdue invoices in all (10,211.79).
3. **Earlier stages are assumed.** The list shows the highest stage reached, not whether the earlier reminders were actually sent. If, say, Harbourline never had its 35-day call on INV-4141, Ben may want to make it along with the hold.
4. **Old rules not used.** The superseded 45-day terms, 90-day hold trigger and the archive credit-limit sheet (Appendix A) were not applied.
