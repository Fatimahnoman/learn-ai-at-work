# Model choices

Dated 22 December 2026.

## Models and settings in my app today

- App: OpenCode CLI, where I pick models with `/models`.
- Models: SubQ Savant 1.4 Free (via the OpenCode API), plus any other models configured under my providers (for example OpenRouter).
- Effort: there is no separate Low / Medium / High effort slider in this menu; model selection is the main setting.

## My choices

| Job | Model and effort | Why (in my words) |
| --- | --- | --- |
| Matching payments | SubQ Savant 1.4 Free (no effort setting) | Matching payments in a CSV is a structured, checkable task that should be done by running code (PowerShell/Python) rather than guessing in text, so a fast free model with code execution tools is enough as long as I verify the totals. |
| Month-end report | Strongest available model (e.g., Opus / Sonnet-class via OpenRouter, no effort setting — or SubQ Savant 1.4 Free with code execution if staying on the free tier) | The month-end report combines exact CSV calculations (which must run in code) with clear written synthesis and risk flagging for Rosa, so a stronger reasoning model reduces the risk of missing edge cases like overdue thresholds or accounts under review. |
| Drafting a reminder | SubQ Savant 1.4 Free (no effort setting) | Drafting a short, polite payment reminder from a clear template and verified overdue figures is a straightforward writing task that a fast free model handles well once I check the invoice numbers and dates. |
| Summarising a customer email | SubQ Savant 1.4 Free (no effort setting) | Summarising a short customer email into bullet points is a low-risk, easily checkable task straight from the attached text, so a fast free model is plenty. |
| Decision note for Amira | Strongest available model (e.g., Opus / Sonnet-class via OpenRouter, no effort setting — or SubQ Savant 1.4 Free with careful manual verification against the policy) | A decision note for Amira requires applying the current policy (v4.0) accurately, weighing risks and exceptions, and citing exact sections without inventing anything, so it is worth using the strongest model available. |
