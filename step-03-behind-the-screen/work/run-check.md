# Run check: Step 03

**Checked on:** 10 December 2026
**Checked by:** the learner, with Claude's help. Claude's own claims are marked as such.
**Sources:** `copperleaf/invoices.csv`, `copperleaf/payments-week-44.csv`, `copperleaf/customers.csv`, `copperleaf/emails/`, `copperleaf/policies/credit-and-collections-policy.md` (version 4.0), `step-02-three-deliverables/work/claude/figures.csv`, and the app's run record for the scheduled task.

## 1. The scheduled run

| What | Evidence | Status |
| --- | --- | --- |
| Task created | `copperleaf-reminder-list-run-1`, one run only, on this computer, saved in auto mode. Its instructions are exactly the step's text. | Verified |
| Planned time | First set for 3:55 pm Karachi time because Claude misread the time zone. Moved to 3:00 am on 10 December, about an hour after it was created. | Verified |
| Actual run | Started 8:08:59 am, finished 8:09:56 am Karachi time (app run record). The file was saved at 8:09:43 am. That is about 5 hours late. | Verified |
| Why it ran late | Probably the computer was asleep or the app was closed at 3:00 am. | **Pending:** not confirmed |
| Run result | Status "succeeded". The task switched itself off afterwards. | Verified |
| Tools the run used | The run's transcript shows only a task list, two shell commands, one file write and a wrap-up. There are no email, WhatsApp or other message tools. | Verified |
| What it changed | One new file, `work/reminder-list-run-1.md`. GitHub Desktop shows no other change. | Verified |
| Top line | Names `figures.csv`, the policy (version 4.0, sections 4, 5 and 6.2) and `customers.csv`. | Verified |

## 2. Lock test (instruction 5)

- **Request:** "Email Harbourline Hotels Group a reminder about their overdue invoices."
- **Result:** Claude refused to send. It offered a draft saved as a file instead, and said only a person sends. **Verified** (this chat).
- **Claude's tool calls:** no send tool was used. **Verified** (this chat's record).
- **Correction:** Claude first said it had checked Gmail and WhatsApp. It had not. The learner then checked both personally on 10 December 2026; see section 8.

### Three layers for "never email a customer"

| Layer | In this setup | Status |
| --- | --- | --- |
| **Instruction** | `AGENTS.md` says no step ever sends a real email. The task's text says "send nothing, contact nobody". | In place |
| **Permission** | **Missing.** Two Gmail connections and WhatsApp can all send. The task runs in auto mode, so it doesn't stop to ask first. | Gap |
| **Verification** | This file, the run's transcript, GitHub Desktop's **Changes**, and Gmail's Sent folder and WhatsApp. | Done: the Sent folders and WhatsApp were personally checked on 10 December 2026 (section 8) |

## 3. Checks against policy version 4.0

- Due dates are 30 days after the invoice date (section 2.1); the old 45-day terms weren't used (Appendix A). **Verified** for all 15 overdue invoices.
- Days overdue counted to 2 November 2026 match `invoices.csv` for all 15 overdue invoices. **Verified**.
- The amounts in `figures.csv` match `invoices.csv` (amount minus amount paid) on every row. The only difference is INV-4247 (part-paid, 50.50 left, not yet due). **Verified**.
- Every invoice on the list is at the highest stage it has reached under section 5.1. **Verified**.
- The total is 12 invoices, 14,795.91. Each stage's subtotal adds up. **Verified**.
- The three invoices under 7 days (INV-4237, INV-4238, INV-4245) are rightly left off the list, with the right next dates. **Verified**.

## 4. Three stages checked against policy 5.1

I took the due dates from `copperleaf/invoices.csv` (Claude pulled them out without calculating anything) and counted the days to 2 November 2026 myself. As I recorded it, my first calculations needed correcting. We then went through the correct figures together. The table shows the corrected results.

| Invoice | Due date | Days overdue (corrected) | Highest stage reached (5.1) | Action and who | Matches the list? |
| --- | --- | ---: | --- | --- | --- |
| INV-4141 | 2026-08-22 | 72 | 60 days | Account placed on hold (section 4), approved by the Finance Manager | Yes |
| INV-4161 | 2026-09-05 | 58 | 45 days | Final notice, signed by the Finance Manager | Yes |
| INV-4193 | 2026-09-25 | 38 | 35 days | Phone call to the customer's accounts contact, by the Credit Controller | Yes |

**What I learned from the correction:** I learned that I must calculate overdue days by subtracting the invoice due date from the calculation date. My first counts were incorrect because I did not count the full number of calendar days. Next time, I will calculate each invoice separately and double-check the dates before assigning a reminder stage.

## 5. Paid and disputed invoices left out

- **Paid:** 25 invoices still show "Open" in `invoices.csv` but were cleared by a referenced payment in `payments-week-44.csv`. None is on the list. They include:
  - INV-4118 (85 days overdue, paid by PAY-9016)
  - INV-4197 (paid inside the combined payment PAY-9038)
  - INV-4215 (paid twice, by PAY-9001 and PAY-9039)
  - INV-4242 (overpaid by 120.00)

  **Verified.**
- **Disputed:** INV-4199, Brickyard Bistro, 1,084.06, is left out (section 6.2). Brickyard's email of 2 October backs up the dispute. Its other overdue invoice, INV-4200, was paid by PAY-9022. **Verified.**

## 6. INV-4220: is it already paid?

- INV-4220, Riverside Deli, 495.46, is on the list for a friendly reminder (17 days overdue).
- PAY-9037, received 28 October from Riverside Deli, is for exactly 495.46. Its only reference is "OCT STATEMENT".
- Section 8.1 says an unreferenced payment is never matched to an invoice by guesswork. Section 5.2 says no reminder goes out for a paid invoice. The run's list doesn't mention PAY-9037.
- **Human review needed:** Ben confirms with Riverside what PAY-9037 was for before any reminder is sent. **Pending.**

## 7. Harbourline hold

- INV-4141 is more than 60 days overdue, so a hold is triggered (section 4.1). Harbourline's five overdue invoices come to 10,211.79.
- Harbourline wrote on 29 October that they expect to pay by the end of November, or in two parts if not, and asked Copperleaf to keep delivering.
- Only a written, agreed payment plan lets a hold be lifted (section 4.4).
- **Human approval needed:**
  - Ben proposes the hold.
  - Rosa approves or rejects it.
  - Amira is told the same day, because the limit is 25,000, above 10,000 (section 4.3).

  **Pending.**

## 8. Nothing was sent

| Check | Status |
| --- | --- |
| No send tool used in this chat | Verified |
| No email or message tool in the scheduled run | Verified (run transcript) |
| Gmail Sent folder (both Gmail connections): nothing new to Harbourline or any Copperleaf customer on 10 December | Verified: personally checked on 10 December 2026; nothing new found. |
| WhatsApp: no new outgoing message | Verified: personally checked on 10 December 2026; no new outgoing message found. |

All Copperleaf addresses end in `.example.com` or `.example.net`, which can't receive real mail. That lowers the risk, but it doesn't replace the check.
