# A walkthrough is a recipe for one task only one person can do: the ingredients first, then the steps, then the hand-back.

When the work is blocked on something only a person can do, such as a login, a signature, an approval or a value read off a screen, that person gets a walkthrough. It reads like a recipe. First, what are the ingredients? Then, what are the steps and the subtasks? Then, how do I tell everyone it is done?

```mermaid
flowchart LR
    I["Ingredients<br/>before you start"] --> S["Steps<br/>one action each, in order"]
    S --> H["Hand-back<br/>what I did and what I produced"]
```

## Part 1: The ingredients (before you start)

Tick every item before step 1. If an item is not true yet, stop and come back when it is. Keep all seven categories. Write "None needed" rather than leave one empty.

| Category | What to list |
|---|---|
| Time window | When this can be done, in your own time zone: office hours, deadlines, cutoffs |
| People | Who must be present or reachable, or "None needed" |
| Documents and facts | Each number, file or document the steps ask for, and where to find it |
| Accounts and access | Each login, two-factor device or admin right, or "None needed" |
| Money | Each fee and the payment method it takes, or "No fees" |
| Tools and place | A phone, a printer, a quiet room, or "Only this computer" |
| Waiting | Each step that waits on someone else, and how long, or "Nothing waits on a third party" |

## Part 2: The steps

Every step has the same five parts.

| Part | What it says |
|---|---|
| Step title | An imperative verb, then the object. "Approve the agent guide," never "Agent guide approval." Add the minutes it takes. |
| What this step does | Plain English. Define any jargon in one sentence first. |
| Do this | One physical action per line, in order. Only text the person must paste exactly gets a copy box. |
| What you should see | The exact expected result. If success looks like nothing, say so. |
| How to know it worked | Done = the result. Stuck = what went wrong and what to send back. |

Add the minutes for every step, and put the total at the top.

## Part 3: The hand-back

The last thing on the page is the box the person copies and sends back.

## The rules

- One walkthrough, one task. Two unrelated jobs get two walkthroughs.
- Every step says what the person should see, so they know it worked.
- A walkthrough is for doing. A choice between options goes in a [decision guide](decision-guide.md) instead.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

**Task:** Approve the agent guide. **For:** the support lead. **Total time:** 15 minutes. **Unblocks:** slice 4 and the launch huddle.

**Ingredients**

| Category | Larkspur |
|---|---|
| Time window | Any time before April 22. |
| People | None needed. |
| Documents and facts | The agent guide, linked in the April 18 SITREP. |
| Accounts and access | Access to the shared project folder. |
| Money | No fees. |
| Tools and place | Only this computer. |
| Waiting | Nothing waits on a third party. |

**Steps**

1. **Open the agent guide** (1 minute). Do this: open the link in the April 18 SITREP. You should see a four-page document. Done = the guide is open.
2. **Read each section and mark anything unclear** (10 minutes). Do this: add a comment on any line an agent could misread. You should see your comments in the margin. Done = every section is read.
3. **Send your call** (4 minutes). Do this: fill in the hand-back box below and post it in the project channel. Done = your reply is in the channel.

## Hand-back

```text
I finished the walkthrough: <task> for <project>.
What I produced: <the value, file or result the steps asked for>
Steps marked Stuck: <step number and what happened, or "none">
You are unblocked on: <what the waiting person or agent can now do>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version, with the checklist that unlocks step 1, is in [html/walkthrough.html](../html/walkthrough.html).
