# A UAT review is where the person who asked for the work checks it, part by part, before it counts as done.

User acceptance testing (UAT) is the validate half of the development loop. We made a thing. Did it work? The reviewer checks the work against the hand-off brief and the acceptance criteria, gives every part a verdict, and then gives one overall verdict. Development goes around this loop until the overall verdict is Ship.

```mermaid
flowchart LR
    B["Build"] --> R["UAT review"]
    R -->|"Revise: fix only the parts marked Fix or Reject"| B
    R -->|"Rework: rewrite the brief first"| H["Hand-off brief"]
    H --> B
    R -->|"Ship"| D["Deployment"]
```

## Template

### 1. The hand-off

The brief the work was built against. The reviewer checks the work against these rows, not against a brief that lives only in a chat.

| Row | Fill in |
|---|---|
| What to build | The deliverable, its format and its size |
| Who uses it | The user, in one sentence |
| What it must do | The one outcome for the user |
| Acceptance criteria | Given, When, Then, copied from the ticket |
| Done when | The finish line |
| Decide by | The date. After it, the work misses its slot. |

### 2. The review, one part at a time

| # | Part | This part must | Pass it if | Fix it if | Verdict | Comment or your own wording |
|---|---|---|---|---|---|---|
| 1 | | | | | Pass, Fix or Reject | |
| 2 | | | | | Pass, Fix or Reject | |

- **Pass** keeps it.
- **Fix** changes it as the comment says. A Fix needs a comment or the reviewer's own wording, and the builder uses that wording word for word.
- **Reject** cuts it or starts it again, with a comment.

### 3. The overall verdict

Should this ship as it stands?

| Verdict | What happens next |
|---|---|
| Ship | The work moves to deployment, and its ticket is marked done. |
| Revise | The builder changes only the parts marked Fix or Reject. Passed parts stay as they are. Round 2 opens on the first changed part. |
| Rework | The builder rewrites the hand-off with the reviewer first, then builds again from round 1. |

**Round limit:** after round ____, nobody starts another round. The open question goes to a [decision guide](../00-every-stage/decision-guide.md) instead.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

**Hand-off:** the returns portal, online orders under $500. **Used by:** Larkspur customers. **Must:** let a customer start a return and get a label without emailing support. **Done when:** Dana Ruiz, the sponsor, signs off. **Decide by:** April 21.

| # | Part | This part must | Verdict | Comment |
|---|---|---|---|---|
| 1 | Return form | Show the items on the order | Pass | |
| 2 | Label email | Arrive within one minute | Fix (round 1), Pass (round 2) | Round 1: the label took 4 minutes on a test order. Fixed April 20. |
| 3 | Over $500 message | Say finance will review it, and send no label | Pass | |
| 4 | Status emails | Read clearly, with the legal text | Pass | |

**Overall verdict:** Ship, signed off by Dana Ruiz on April 21.

## Hand-back

```text
I finished the UAT review of <deliverable>, round <n>.
Part verdicts: 1 <Pass | Fix | Reject: comment>, 2 <...>, 3 <...>
Overall verdict: <Ship | Revise | Rework>
What I produced: the signed-off review, dated <date>
You are unblocked on: <deployment | the fixes in round n+1 | a new hand-off brief>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version that compiles the verdicts is in [html/uat-review.html](../html/uat-review.html). It is built for written work, and the same structure works for any deliverable.
