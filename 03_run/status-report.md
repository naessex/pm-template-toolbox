# Status report

A status report answers three questions: what is done, what remains and what is blocked. Put the headline first, so a reader who stops after one line still knows where things stand.

## Template

**Headline:** one sentence on where the project stands and what gates it now.

**Progress:** X of Y steps done (P%).

### Done
- [x] Item, with the date and the evidence (a link, a file or a test result)

### Remaining
- [ ] Item, with its owner and its date

### Blocking
- [ ] What is blocked, and who it waits on (or "nothing")

### Decisions needed
- Question, the options, my recommendation and the date it is needed by (or "none")

## Example

**Headline:** The returns form works end to end in testing, and launch waits on the agent guide sign-off.

**Progress:** 6 of 8 steps done (75%).

### Done
- [x] Returns form built and tested, April 14 (test log in the project folder)
- [x] Label integration passing 50 of 50 sandbox tests, April 16
- [x] Status email templates approved by legal, April 17

### Remaining
- [ ] Agent guide approved, support lead, April 22
- [ ] Launch to 10% of customers, Sam Patel, April 27

### Blocking
- [ ] The agent guide waits on the support lead's review.

### Decisions needed
- Should the first launch include store returns? Options: yes, or after the sale. Recommendation: after the sale, because it doubles the test plan. Needed by April 21.
