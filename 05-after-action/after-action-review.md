# An after-action review asks four questions about what was supposed to happen and what did, then turns the answers into what we start, stop, continue, increase and decrease.

I do not call it a retrospective. I call it an after-action review, or AAR. It works after a project, a phase, a week, a one-off event or a conversation that went wrong.

```mermaid
flowchart LR
    Q1["1. What was supposed<br/>to happen?"] --> Q2["2. What actually<br/>happened?"]
    Q2 --> Q3["3. Why was there<br/>a gap?"]
    Q3 --> Q4["4. What can we do<br/>better next time?"]
    Q4 --> SSC["Start, Stop, Continue,<br/>Increase, Decrease"]
```

## The rule

This is about the system, not the person. "The step was ambiguous" is a finding. "I was careless" is not, because nothing follows from it. If a finding cannot become a change to a process, a template or a schedule, keep asking why.

## Template

**What it covers:** ____ (the event, the week or the project, with dates)

**Who was involved:** ____ (roles, not names)

### 1. What was supposed to happen?

Take it from the original plan, not from memory. Memory edits the plan to match the outcome.

| | |
|---|---|
| The intent, as written at the time | |
| Source | |
| Success looked like | |
| Expected by | |

### 2. What actually happened?

What a camera would have recorded. Facts with dates. No verdicts yet.

| When | What happened | Evidence |
|---|---|---|
| | | |

### 3. Why was there a gap?

Keep asking why until you reach something you can change. Four or five whys is normal.

| The gap | Why? | And why? | Root cause we can change |
|---|---|---|---|
| | | | |

### 4. What can we do better next time?

| | What | Owner | By when |
|---|---|---|---|
| **Start** | | | |
| **Stop** | | | |
| **Continue** | | | |
| **Increase** | | | |
| **Decrease** | | | |

A change with no owner and no date is a wish. Put each lesson where the next project will find it: a template, a playbook page or the decision log.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

**What it covers:** the returns portal, March 2 to July 7. **Who was involved:** the sponsor, the project manager, the web developer, the support lead, the content writer.

| Question | Answer |
|---|---|
| 1. What was supposed to happen? | The portal goes live before the June 6 summer sale, and return emails drop by half. |
| 2. What actually happened? | Live to 10% on April 27 and to everyone on May 4. Return emails fell from about 400 to about 150 a week. The agent guide reached agents only one day before launch. |
| 3. Why was there a gap? | The agent guide was planned as a launch task, not a build task. Why? The slice list covered only what customers see. Root cause: the slice list had no row for the people who support the product. |
| 4. What can we do better next time? | See below. |

| | What | Owner | By when |
|---|---|---|---|
| **Start** | Add a "support guide" row to every slice list | Sam Patel | July 14 |
| **Stop** | Treating the user guide as a launch task | Sam Patel | July 14 |
| **Continue** | Sending every choice as a decision guide | Sam Patel | Ongoing |
| **Increase** | Agent previews of new customer emails | Support lead | August 1 |
| **Decrease** | Status meetings. The SITREP already answers them. | Dana Ruiz | July 14 |

## Hand-back

```text
I finished the after-action review of <event> on <date>.
The one lesson: <one sentence>
What I produced: the AAR, and <n> Start, Stop, Continue, Increase, Decrease rows with owners and dates
Updated first: <the template, playbook page or log that changes>
You are unblocked on: <the next project, phase or week>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version is in [html/after-action-review.html](../html/after-action-review.html).
