# Step 03: Behind the Screen: notes

## What the scheduled run remembered and what it didn't

The run, `copperleaf-reminder-list-run-1`, ran once on my computer on 10 December 2026, from 8:08 to 8:09 am. It started as a fresh session, with no memory of my chat with Claude.

**What it had:**
- Only the task's own instructions, saved in its task file, and the files it read in my folder: `figures.csv`, policy version 4.0 and `customers.csv`.
- That was enough to get every stage, amount and total right. I rechecked all 15 overdue invoices.

**What it didn't have:**
- **Anything from my chat:** the lock test, the desk sheet, or the Harbourline due dates I looked up. The instructions had to say everything, which is why the step makes them self-contained.
- **The payments file and the customer emails.** The instructions didn't ask for them, and nothing in the list suggests the run read them. So:
  - It didn't spot that Riverside Deli's unreferenced payment PAY-9037 (495.46) may have paid INV-4220.
  - It didn't mention Harbourline's 29 October email about paying by the end of November.
- **Whether earlier reminders were actually sent.** It assumed they were, and said so in the list.

**What lasted after it ended:**
- Only the file it saved, `work/reminder-list-run-1.md`. It ran on my computer, not on a borrowed cloud desk, so the file stayed in my folder.
- The task switched itself off after the run.

**What I noticed about timing:** it was due at 3:00 am but ran at 8:08 am, about five hours late. A task on my computer runs only while the Claude desktop app is open and the computer is awake.

**Why the run was late:** Unknown. I could not confirm why the scheduled run started later than its scheduled time.

**What I would change next time:** Next time, I will add `copperleaf/payments-week-44.csv` and the `copperleaf/emails/` folder to the task's instructions, so the run can flag possible payments such as PAY-9037 and customer messages such as Harbourline's.

## Optional: ChatGPT comparison

_(Not done. Or, if you did it: where each run happened, what each could reach, and whether each one kept to "draft only".)_

## Time

**Time spent:** Approximately 5 hours (my estimate; I did not track the exact time).

## Check yourself

I did the book's [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/behind-the-screen/check-yourself/) round on my own, without AI help.

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task Definition and Prompting | | |
| 2. Output Evaluation and Quality Control | | |
| 3. Capability, Model, and Context Selection | | |
| 4. Workflow Design and Integration | | |
| 5. Configuration and Knowledge Management | | |
| 6. Responsible Use, Data Protection, and Governance | | |

_(Leave out any domain the round doesn't test.)_

## Reflection

- **What I learned:** I learned how a scheduled AI run works with instructions and files, and why its results must be checked before trusting them.
- **What was hard and how I got past it:** Calculating overdue days correctly was difficult at first. I corrected my mistake by counting from the day after the due date and checking each invoice separately.
- **What I will learn next on my own:** I will learn more about writing clear instructions for scheduled AI tasks and checking their results and permissions safely.
