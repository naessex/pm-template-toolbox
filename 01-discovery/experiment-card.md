# An experiment card writes the hypothesis down before the test, so the result can prove it right or wrong.

The experiment card carries the first link of the [BIDAR chain](../00-system/bidar-chain.md): the belief. Write steps 1 to 3 before you start. Fill step 4 after the test runs. A threshold written after the results are in proves nothing.

## Template

### 1. Hypothesis (before the test)

> I believe that if I **[X, the action I take]**, then **[Y, the event I can see]** should happen.

Before the test, I am ____% sure this is true.

Make it specific. "I lack confidence" is too vague to test. Name an action you can take and count, and an event you can see. After each try, can you tell whether Y happened? If not, narrow X or Y.

### 2. Experiment (before the test)

To test this, I will do X ____ times over ____ (how long the test runs).

Each time, I will count Y as happening when ____.

### 3. Conclusion (before the test)

| Score | Y happened in | My belief is |
|---|---|---|
| 4 | 76% to 100% of tries | Very likely true |
| 3 | 51% to 75% | Likely true |
| 2 | 26% to 50% | Likely false |
| 1 | 0% to 25% | Very likely false |

If I score 1 or 2, I will next try ____.

### 4. Result (after the test)

Y happened ____ times out of ____. Score: ____.

What I will do next: ____.

## Glossary

| Term | What it means here |
|---|---|
| X | The action you take. You must be able to do it and count it. |
| Y | The event you expect after each action. Each time, it either happens or it does not. |
| Score | A number from 1 to 4 that says how likely your belief is true. It has no neutral middle. |

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

1. **Hypothesis:** I believe that if customers can start a return on a web form, then return emails to support should drop by half within four weeks of launch. Before the test, I am 70% sure.
2. **Experiment:** Launch the form to 10% of customers on April 27 and to everyone on May 4. Count return emails every week for four weeks. Y counts as happening in a week when return emails are 200 or fewer, half of the usual 400.
3. **Conclusion:** If Y happens in 3 or 4 of the 4 weeks, my belief scores 3 or 4. If I score 1 or 2, I will next test a clearer link to the form in the order confirmation email.
4. **Result:** Y happened in 3 of 4 weeks. Return emails fell to about 150 a week by week 4. Score: 3. Next: keep the portal and test store returns after the summer sale.

## Hand-back

```text
I finished the experiment card: <title> for <project>.
What I produced: the hypothesis, the test and the threshold, written on <date> before the test
Result (after the test): Y happened <n> of <N> times. Score <1 to 4>.
What I believe now: <the belief, confirmed or corrected>
You are unblocked on: <the decision this result feeds>
Your move: reply with your next action and when you will take it.
```

A fillable HTML version is in [html/experiment-card.html](../html/experiment-card.html). It is adapted from the Strategyzer Test Card (Bland and Osterwalder, *Testing Business Ideas*).
