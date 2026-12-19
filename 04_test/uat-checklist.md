# User acceptance checklist

User acceptance testing answers one question: does the work do what the user asked? Write each check as Given, When, Then, so anyone can run it and get the same answer.

## Template

| # | Given | When | Then | Pass or fail | Tested by and date | Evidence |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

**Sign-off:** the sponsor's name and date, or the failed checks and their fix dates.

## Example

| # | Given | When | Then | Pass or fail | Tested by and date | Evidence |
|---|---|---|---|---|---|---|
| 1 | A customer with an order from the last 30 days | They enter the order number and email | The form shows the items on that order | Pass | Support lead, April 18 | Screenshot 1 |
| 2 | An order older than 30 days | They enter it | The form explains the return window and offers a contact link | Pass | Support lead, April 18 | Screenshot 2 |
| 3 | A completed return request | They submit it | A prepaid label arrives by email within one minute | Fail | Support lead, April 18 | Label arrived in 4 minutes. Fix due April 20. |
| 4 | The fix for check 3 | They submit a new request | The label arrives within one minute | Pass | Support lead, April 20 | Screenshot 4 |

**Sign-off:** Dana Ruiz, April 21.
