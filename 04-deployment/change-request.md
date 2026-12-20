# A change request changes scope, dates or budget on purpose, with a name on it, so nothing changes by drift.

Deployment is not the end of the work. Monitoring finds things, and the CI/CD loop sends them back to development. Each change to what we promised goes through a change request first, so the plan stays clean and everyone can see what changed, what did not and why.

## Template

| Field | Answer |
|---|---|
| Change ID | |
| Requested by and date | |
| What changes | |
| Why | |
| What does not change | |
| Impact on scope | |
| Impact on date | |
| Impact on budget | |
| Impact on risk | |
| Options | |
| Recommendation | |
| Decision (approve, reject or defer), by whom and date | |

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| Field | Answer |
|---|---|
| Change ID | CR2 |
| Requested by and date | Support lead, April 10 |
| What changes | Add a "reason for return" field to the form |
| Why | The support team wants to spot product problems early |
| What does not change | The launch dates, the label flow and the $500 limit |
| Impact on scope | One field and one report column |
| Impact on date | Two days, inside the current buffer |
| Impact on budget | None |
| Impact on risk | Low. The field is optional. |
| Options | Add it now, add it after launch, or skip it |
| Recommendation | Add it now, because the cost is small and the data starts on day one |
| Decision (approve, reject or defer), by whom and date | Approved, Dana Ruiz, April 11 |

## Hand-back

```text
I finished change request <ID> for <project>.
Decision: <approve | reject | defer>, by <name> on <date>
What I produced: the change request, and a row in the decision log
What does not change: <the parts of the plan that still stand>
You are unblocked on: <the tickets this change adds, edits or drops>
Your move: reply with your next action and when you will take it.
```
