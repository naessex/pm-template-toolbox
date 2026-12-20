# A discovery guide goes from broad questions to specific ones, then to decisions, then to a backbrief, and only then to the build.

Discovery is how I reach shared understanding before anyone builds. If I am thinking of a circle and you are thinking of a square, and we both say we understand, we are both wrong. So we ask in rounds, narrow down, decide what is still open, and then point to one artifact we both agree is the thing we mean.

```mermaid
flowchart LR
    BR["Broad questions"] --> SP["Specific questions"]
    SP -->|"still unclear"| SP
    SP --> DE["Decisions<br/>one decision guide"]
    DE --> BB["Backbrief<br/>approve or reject"]
    BB -->|"rejected"| SP
    BB -->|"approved"| BU["Build"]
```

## How it runs

1. **Broad questions first.** Each round asks three to five open questions. The answers decide the next round. A detailed answer lets you skip a round.
2. **Then specific questions.** Each round is narrower than the one before.
3. **Then decisions.** Any question still open goes to the decision maker in one [decision guide](../00-every-stage/decision-guide.md), with a recommendation.
4. **Then the backbrief.** The person doing the work briefs their understanding back, in the asker's own words where possible. It has no open questions, only Approve or Reject.
5. **Then build.** Nothing gets built until the backbrief is approved.

## Template: one round

**The task:** ____ (the deliverable that comes out once we agree)

**Paused at:** ____ (the step the work stopped at, and why)

**The problem**

| Part | Fill in |
|---|---|
| Situation | What exists today, stated as fact |
| Problem | The gap: what cannot be worked out alone |
| Consequence | What a guess would cost: rework, a wrong build |
| Options | How many rounds this probably takes, ending in a decision guide and a backbrief |

**What I already know** (correct anything that is wrong)

| ID | Fact | Source |
|---|---|---|
| K1 | | Confirmed by ____, or inferred from ____ |

**Questions**

| # | Question | Why I am asking | My guess |
|---|---|---|---|
| Q1 | | | |
| Q2 | | | |
| Q3 | | | |

Every question can be answered in the person's own words, or with one of three short answers: **Use your guess**, **Do not know yet** (it becomes research, an experiment or a later question) or **Not relevant** (the reason for asking does not hold).

**What did I not ask?** ____ (anything I should know that no question covered, and anything that must stay out of the result)

**What should happen next?** Ask me more questions, or show me the backbrief.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

**The task:** the PRD for the returns portal. **Round 2 of 2.**

| ID | Fact | Source |
|---|---|---|
| K1 | Each return email takes an agent about 12 minutes. | Confirmed by the support lead, March 3 |
| K2 | 70% of returns are online orders under $500. | Inferred from the last 6 months of orders |

| # | Question | Why I am asking | Answer |
|---|---|---|---|
| Q1 | Can the label vendor issue labels by API? | If not, the portal cannot send labels on its own | Yes. Asked the vendor March 3. |
| Q2 | Do returns over $500 need finance review? | It decides what the first launch covers | Yes. Became decision D2. |
| Q3 | Who approves the customer emails? | It decides who is on the RACI | The legal reviewer. |

Open question sent as a decision guide: build or buy the label integration. Ruled "buy" on March 9 (D1). Backbrief approved March 9. Next: the PRD.

## Hand-back

```text
I finished discovery round <n> for <project>.
What I produced: <answers to Q1 to Qn, facts corrected, anything I did not ask>
Decisions or answers: <each answer, or "Use your guess", "Do not know yet", "Not relevant">
What should happen next: <ask me more questions | show me the backbrief>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version that compiles the answers is in [html/discovery-guide.html](../html/discovery-guide.html).
