# A decision guide puts one choice in front of the person who makes it, with the problem, the options, a scored recommendation and a place to answer.

A choice someone else has to make never goes to them as an open question in a chat. It goes as a decision guide. The guide says how hard to think, lays out the problem, scores the options and ends with a box that sends the answer back in one piece.

## Step 1: Place it on the 2x2

Every decision is classed on reversibility and consequence first. The cell says how hard to think.

| | Reversible (cheap to roll back) | Irreversible (hard or costly to undo) |
|---|---|---|
| **High stakes** | **R/C:** you pick, and the team ships fast. Rollback is cheap. | **I/C:** hard stop. No default. Sleep on it. |
| **Low stakes** | **R/I:** the team picks the recommendation. You rubber-stamp it. | **I/I:** coin flip. Pick fast and move on. |

## Step 2: Fill in the decision

| Part | What goes in it |
|---|---|
| The question | One interrogative sentence of 12 words or fewer. It starts with How, Which, What, Should, When, Who or Where, and it ends with a question mark. |
| Decide by | The date. |
| User story | As [user], I want to [task], so I can [outcome], but I cannot [obstacle]. |
| The obstacle | Is it a **roadblock** (it stops progress) or a **bottleneck** (it slows progress)? |
| Situation | What exists today, stated as fact. |
| Problem | What is wrong with the situation. One defect. |
| Consequence | What it costs: time, money, quality or risk. |
| Options | What has been proposed, named the same way as in the options table. |
| If this lapses undecided | What happens on its own, and what that costs. "Nothing happens" is rarely true. |
| Assumptions | Each one, and what breaks if it is false. |

## Step 3: Score the options

| Option | Pros | Cons |
|---|---|---|
| A. | | |
| B. | | |
| C. | | |

For an R/C or I/C decision, add a decision matrix. Keep three to six criteria. Start from the user story and ask what must be true for the "so I can" outcome. Drop any criterion that every option ties on, because it decides nothing.

| Criterion | Weight | A | B | C |
|---|---|---|---|---|
| | % | 1 to 5 | 1 to 5 | 1 to 5 |
| **Weighted total (out of 5.00)** | 100% | | | |

- A 5 is always the best outcome. A cost or a risk is scored in reverse, so the cheapest or safest option scores 5.
- The weights add up to 100%. The top criterion gets at least 30%.
- Every score has a basis. A score with no basis is flagged as a guess.
- Totals within 0.25 of each other are a tie. The top-weighted criterion breaks it.
- The matrix supports the recommendation. It does not replace judgment. On an I/C decision it is advice only.

**Recommendation:** <pick>, because <the reason, tied to the top-weighted criterion>.

## The rules

- Never ask a question that was already answered. Cite the earlier decision instead.
- Log the answer in the [decision log](decision-log.md) the same day.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

**Question:** Should store returns be in the first launch? **Decide by:** April 21. **Cell:** R/C.

**User story:** As the VP of Operations, I want to launch the returns portal before the summer sale, so I can keep support fast through the return spike, but I cannot fit store returns into the test plan in time. **Obstacle:** bottleneck. It slows the launch, it does not stop it.

| Part | Answer |
|---|---|
| Situation | The online return form passes its tests. Store returns need a second scanner flow. |
| Problem | The scanner flow doubles the test plan. |
| Consequence | Adding it now pushes launch past the June 6 summer sale. |
| Options | A, include store returns now. B, add them after the summer sale. |
| If this lapses undecided | The team keeps building both, and the launch slips by default. |
| Assumptions | Most returns after the sale are online. If store returns spike instead, B costs more. |

| Criterion | Weight | A. Now | B. After the sale |
|---|---|---|---|
| Launch before the sale | 50% | 1 | 5 |
| Share of returns covered | 30% | 5 | 4 |
| Build and test hours (fewer is better) | 20% | 2 | 5 |
| **Weighted total** | 100% | **2.40** | **4.70** |

**Recommendation:** B, because launching before the sale is the top-weighted criterion and B is the only option that meets it.

## Hand-back

```text
I finished: the decision guide "<title>" for <project>.
Decisions or answers: D1 = <Accept the recommendation | another option | Other: ... | Need more info | Defer>
What I produced: <the ruling, logged in the decision log on <date>>
You are unblocked on: <what could not move until this was decided>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version with the matrix built in is in [html/decision-guide.html](../html/decision-guide.html).
