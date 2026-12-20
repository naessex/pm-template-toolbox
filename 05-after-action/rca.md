# When something breaks, I write a root cause analysis that opens with the cause in one sentence, shows what happened, digs to the root and names the fix.

An after-action review looks back on a whole piece of work. A root cause analysis (RCA) looks at one failure. It runs the same day the failure is found, while the evidence is fresh.

```mermaid
flowchart LR
    W["What happened<br/>the report and the evidence"] --> R["Root cause<br/>five whys"]
    R --> F["Fix<br/>what changed, and where"]
    F --> N["Not changed<br/>what still stands"]
```

## Template

```markdown
# RCA: <what broke, in plain words> (<date>)

<One sentence: what broke and why. This is the headline.>

## What happened

<Who reported it, when, and what they said, quoted.>
<What the evidence shows: logs, counts, screenshots.>

| What we found | Count |
|---|---|
| | |

## Root cause (five whys)

1. **Why did <the failure> happen?** <...>
2. **Why <...>?** <...>
3. **Why <...>?** <...>
4. **Why <...>?** <...>
5. **Why <...>?** <the cause we can change: usually a process, not a person>

## Fix

| Fix | Where |
|---|---|
| <what changed> | <the file, tool, template or process> |

## Not changed

- <What still stands, and anything left for a separate decision.>
```

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

```markdown
# RCA: 40 customers got no return label for three hours (May 11)

The label vendor answered with an error the portal did not treat as a failure, so no
alert fired while 40 label emails failed.

## What happened

The support lead, May 11: "Customers are writing in to say the label never came."
The portal log shows 40 return requests between 9:05 and 12:10 with no label sent.

| What we found | Count |
|---|---|
| Requests with no label | 40 |
| Alerts sent to the support lead | 0 |

## Root cause (five whys)

1. **Why did no label go out?** The vendor's access key expired at 9:00.
2. **Why did nobody know?** The alert fires only when the vendor does not answer.
   This time it answered, with an error.
3. **Why did an error count as an answer?** The acceptance criterion said "does not
   answer," so that is the case the build tested.
4. **Why did the criterion stop there?** Nobody asked how else a label could fail.
5. **Why did nobody ask?** Our ticket template had no prompt for failure cases.

## Fix

| Fix | Where |
|---|---|
| Any vendor error now counts as a failure and alerts within five minutes | Portal label step |
| The 40 customers got their labels by 12:40, with an apology | Support inbox |
| The key expiry date is on the operations calendar, 30 days ahead | Operations calendar |
| Every ticket now asks "how else can this fail?" under acceptance criteria | Ticket template |

## Not changed

- The vendor stays. Replacing it is a separate decision.
```

## Hand-back

```text
I finished the RCA for <what broke> on <date>.
Root cause: <one sentence>
What I produced: the RCA, and <n> fixes, each with where it lives
Not changed: <what still stands, and any open decision>
You are unblocked on: <the work the failure was holding>
Your move: reply with your next action and when you will take it.
```
