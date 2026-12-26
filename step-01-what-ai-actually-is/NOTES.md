# Step 01 notes: What AI Actually Is

Route: Core path
Hours: in class 0 hours · at home about 2 hours · total about 2 hours

## My reply to Rosa

Hi Rosa — "90 days" happened because Ben asked an AI with no policy file in its context window, so it predicted a common-sounding number in a confident tone (it also happens to match our old v3.2 rule kept in Appendix A). To stop this happening again, we should always attach or point the AI to the current policy (v4.0), require it to name the section and quote the exact line (in section 4.1, an account goes on hold at more than 60 days overdue or more than 10% over the credit limit), and tell it to say plainly when the files don't cover a question. For counts and totals, we should always make it run code on the CSV instead of guessing from text.

## Check yourself (on my own, without AI)

Overall score: 8/10 (+80 XP). By exam domain shown on my result card:

| Exam domain | My score | Sections I will re-read (any domain under 70 percent) |
| --- | --- | --- |
| 1. Task definition and prompting | Not broken out separately on my result screen | |
| 2. Output evaluation and quality control | Not broken out separately on my result screen | |
| 3. Capability, model and context selection | 2/2 (100%) | |
| 4. Workflow design and integration | Not broken out separately on my result screen | |
| 5. Configuration and knowledge management | Not broken out separately on my result screen | |
| 6. Responsible use, data protection and governance | Not broken out separately on my result screen | |

Nothing under 70% in the shown domain, but the two sections linked for the questions I missed are:
- 0.1.1 The machine
- 0.1.3 From predictor to worker
I'll re-read those two sections to close the gap.

## Reflection

- What I learned: I learned that an AI only answers from two things: its training data (up to its knowledge cutoff) and what is in its context window right now. It predicts the next likely token in a confident tone whether it actually knows or is guessing, which is why Ben got "90 days" when the policy wasn't attached. Putting the exact source file in front of it, asking for the exact section and quote, using code/tools for counts and totals, and testing a cheaper model instead of guessing turned it from a confident guesser into a reliable worker. I also saw firsthand that every new chat is stateless unless the app or I put the context back in.
- What was hard, and how I got past it: Managing multiple separate `/new` sessions in OpenCode while keeping track of which outputs still needed to be logged into `step-01-what-ai-actually-is/work/field-notes.md` was confusing at first — my log file stayed mostly empty until I consolidated all the session results into one clean table. Also, adapting Claude.ai web-app instructions (like incognito chats, attachment buttons, and effort sliders) to OpenCode CLI (where I use `/new`, `@file` references, and `/models` with no effort slider) took some mapping. I got past it by keeping `field-notes.md` as the single source of truth, logging every experiment in order with the exact prompt/setting, and verifying the outputs directly against Copperleaf's files.
- What I will learn next on my own: Next on my own, I'll re-read book sections 0.1.1 (The machine) and 0.1.3 (From predictor to worker) to close the gap from the two questions I missed in Check yourself. Beyond that, I want to practise setting up persistent project rules in AGENTS.md / CLAUDE.md and building repeatable verification workflows (like running code for every CSV calculation and checking every policy claim against exact quoted lines) so I catch mistakes automatically in real client work.
