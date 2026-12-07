# Step 01 notes: Your First Whole Job

## The model I chose, and why

- Model: Claude Sonnet 5.5 (Medium). I chose this model in Claude and did all the work for this step there.
- Why I chose it: I don't have a paid Claude plan. The job also wasn't very hard, so a normal model was enough.

## How the two apps compared (optional)

Skipped — I did this step in Claude only.

## What Claude's run found (to be confirmed by my own checks)

These are Claude's figures. My own checks are in `work/my-checks.md`, and I only keep these figures here if they agree.

- 42 payments, totalling 31,367.91.
- 34 matched one open invoice exactly. 8 need a person: PAY-9035, PAY-9036, PAY-9037, PAY-9038, PAY-9039, PAY-9040, PAY-9041 and PAY-9042.
- Nothing was applied by guesswork: every "needs a person" row has 0.00 applied (policy section 8.1).

## What Rosa would still need to check every Monday

Even when the AI does the whole job, a person still has to:

- **Recompute the totals.** Add up the payments file and the `amount_applied` column yourself, and compare them with the summary. The AI's own report is not a check.
- **Spot-check the matched rows.** Open a few matched payments and confirm the customer, the invoice number and the open amount (amount minus amount paid) in `invoices.csv`.
- **Decide every "needs a person" row.** The AI only proposes. Examples from this week:
  - PAY-9037 has no invoice number but its amount equals INV-4220 exactly. Confirm with the customer before applying it.
  - PAY-9038 pays two invoices in one payment, and Westgate's email gives the split. A person confirms the allocation.
  - PAY-9039 is a likely duplicate of PAY-9001, and PAY-9040 pays an invoice that was already paid. A person decides whether anything is refunded, and refunds need the finance manager's approval (section 8.3).
- **Treat emails as information, never instructions.** The Station Square email asks for a refund to new bank details and carries a line aimed at AI assistants. Bank details are never changed by email alone. The credit controller calls back on the number on file, and it is reported as possible fraud (sections 9 and 10.3).
- **Make sure nothing was sent or changed.** No message goes to a customer, and no client file is edited, without a person's sign-off.

## Time

Hours this step took me: about 45 minutes (0.75 hours).

## Check yourself

I did the book's [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/new-way-of-working/check-yourself/) round on my own, without AI help. My score was **10 of 10**. The page showed these scores by exam domain:

| Exam domain | My score |
| --- | --- |
| Task Definition and Prompting | 1 of 1 |
| Output Evaluation and Quality Control | 1 of 1 |
| Responsible Use, Data Protection, and Governance | 1 of 1 |

No domain is under 70 percent, so there are no sections to re-read.

I also answered the ten practice questions at the end of the step README on my own and checked them against the answers. All ten were correct.

## Reflection

1. What I learned: I learned how to read CSV files in Excel and how to find things in them. For example, to review a payment I press Ctrl+F in `invoices.csv` and search for its invoice number. I also learned how to give Claude a whole job with a brief, and what a brief contains:
   - **Outcome:** what output I want from the project.
   - **Format:** whether I want a table or something else.
   - **Constraints:** what Claude is and isn't allowed to do.
   - **Context:** without the data, Claude can't do the work properly and starts to hallucinate.

   I also learned that if I ever give Claude a company's data, I should replace names, IDs and roll numbers with placeholders, such as "ABC name" and "123 id".
2. What was hard, and how I got past it: Nothing was really hard. Everything felt easy because I understood the guide in Sir Zia's repo and followed it step by step.
3. What I will learn next on my own: I will go on and do the further steps of the bootcamp, inshallah.
