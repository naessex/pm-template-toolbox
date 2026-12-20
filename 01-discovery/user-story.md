# A user story explains a whole problem and its solution in one sentence anyone can repeat.

The user story is the starting point, and in many cases the ending point. It is the ending point because when I can say the thing I want to produce in a single sentence, I have understood it clearly enough to build it. The format is a fill-in-the-blank, so anyone can use it to evaluate a problem in simple language.

## The two forms

**For a user:**

> As a **[user]**, I want to **[means goal]** so I can **[ends goal]**, but **[problem or obstacle]**, therefore **[solution]**.

**For a stakeholder:**

> As a stakeholder, I want **[objective]** so I can **[core interest]**.

| Clause | What it gives you |
|---|---|
| As a | Who the user is |
| I want to | The means goal: what they are trying to do |
| So I can | The ends goal: why they want it |
| But | The problem or obstacle in the way |
| Therefore | The solution |

A story can carry more than one obstacle. Then it carries more than one solution: but problem one and problem two, therefore solution one and solution two.

## Objective versus interest

The stakeholder form separates two things. The **objective** is what the person is asking for. The **interest** is why they are asking for it. If you know why someone is asking, you might find a better alternative than the objective they named, because it truly satisfies the interest. That is why the user story goes at the top of every ticket. It tells the person doing the work my ultimate interest, not just my objective.

## From story to statements

One user story becomes the opening of a PRD.

```mermaid
flowchart LR
    US["User story"] --> P["Problem statement<br/>the 'but' clause"]
    P --> S["Solution statement<br/>the 'therefore' clause"]
    S --> I["Impact<br/>what the company gets"]
```

## Template

| Part | Fill in |
|---|---|
| User story | As a ____, I want to ____ so I can ____, but ____, therefore ____. |
| Stakeholder story | As a stakeholder, I want ____ so I can ____. |
| Problem statement | ____ |
| Solution statement | ____ |

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| Part | Larkspur returns portal |
|---|---|
| User story | As a Larkspur customer, I want to start my return online so I can send the item back the same day, but today I have to email support and wait for an agent to reply, therefore the returns portal emails me a label within one minute. |
| Stakeholder story | As a stakeholder (the VP of Operations), I want a self-serve returns portal live before the summer sale so I can keep support fast through the return spike. |
| Problem statement | Every return starts as an email that takes an agent about 12 minutes, and return emails spike after every sale. |
| Solution statement | A web form lets customers start a return and emails the label, so no agent touches a routine return. |

## Hand-back

```text
I finished the user story for <project>.
What I produced: <the one-sentence story, the stakeholder story, the problem and solution statements>
Open question: <any clause I could not fill, or "none">
You are unblocked on: the PRD
Your move: reply with your next action and when you will take it.
```
