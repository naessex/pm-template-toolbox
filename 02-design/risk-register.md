# A risk register tracks what could go wrong, how likely and how bad it is, and what we will do about it.

Score each risk as likelihood times impact, each from 1 to 5. Pick one of four responses: avoid it (do not do the risky thing), reduce it, transfer it (hand it off, for example to insurance or a vendor) or accept it (live with it, on purpose). Every open risk has an owner and a review date.

## Template

| ID | Risk | Likelihood (1 to 5) | Impact (1 to 5) | Score | Response | Action | Owner | Review date | Status |
|---|---|---|---|---|---|---|---|---|---|
| R1 | | | | | Avoid, reduce, transfer or accept | | | | Open or closed |

A blank copy for a spreadsheet is in [risk-register.csv](risk-register.csv). For one big risk that needs a full page, use [html/risk-assessment.html](../html/risk-assessment.html).

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| ID | Risk | Likelihood | Impact | Score | Response | Action | Owner | Review date | Status |
|---|---|---|---|---|---|---|---|---|---|
| R1 | The label vendor changes its API during the build | 2 | 4 | 8 | Reduce | Pin the API version and test against the vendor test account each week | Web developer | April 6 | Open |
| R2 | Agents keep answering return emails the old way | 4 | 3 | 12 | Reduce | An auto-reply that points to the portal, and two weeks of coaching | Support lead | May 4 | Open |
| R3 | Refunds post before the item arrives | 2 | 5 | 10 | Avoid | Refund only on the warehouse scan | Finance team | April 20 | Closed |
| R4 | Launch slips past the summer sale | 3 | 3 | 9 | Accept | Launch a smaller form first and add the rest after the sale | Sam Patel | May 18 | Open |

## Hand-back

```text
I finished the risk register review for <project> on <date>.
What I produced: <file or link>
Risks that changed: <ID, new score or status, or "none">
Highest-scoring risks: <each one and its action>
You are unblocked on: <the work these risks were holding>
Your move: reply with your next action and when you will take it.
```
