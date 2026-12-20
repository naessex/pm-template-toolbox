# These are the fillable HTML versions of the templates, the same pages I run my own projects on.

The Markdown pages in this repo are the readable layer. These HTML pages are the working layer. Each one runs in any web browser with no install and no internet connection. Six of them are interactive: you type into the page, it saves your typing in your browser as you go, and at the end it compiles your answers into one hand-back block you copy and send. The after-action review and the risk assessment are plain pages you fill in by editing the file.

## How to use one

1. Download the file. On GitHub, open it and select **Download raw file**.
2. Open it in a web browser.
3. Replace the `{{PLACEHOLDERS}}` in a text editor first if you want the page to carry your project's name and details.
4. Fill it in, then copy the hand-back block at the end.

## The pages

| Page | What it is | The Markdown version |
|---|---|---|
| [experiment-card.html](experiment-card.html) | A hypothesis, the test, the threshold and the result, written before the test runs | [experiment-card.md](../01-discovery/experiment-card.md) |
| [discovery-guide.html](discovery-guide.html) | Rounds of questions, broad to specific, ending in a decision guide and a backbrief | [discovery-guide.md](../01-discovery/discovery-guide.md) |
| [feature-prioritization.html](feature-prioritization.html) | A feature register with MoSCoW ranks, Kano charts and a quality medal for each feature | [feature-prioritization.md](../01-discovery/feature-prioritization.md) |
| [decision-guide.html](decision-guide.html) | One or more decisions, each placed on the 2x2 and scored in a decision matrix | [decision-guide.md](../00-every-stage/decision-guide.md) |
| [walkthrough.html](walkthrough.html) | A recipe for one task: the before-you-start checklist, then steps that unlock one at a time | [walkthrough.md](../00-every-stage/walkthrough.md) |
| [uat-review.html](uat-review.html) | A part-by-part review with Pass, Fix and Reject, and one overall verdict | [uat-review.md](../03-development/uat-review.md) |
| [risk-assessment.html](risk-assessment.html) | One risk on a full page: severity times probability, a CARVER score and a recommendation | [risk-register.md](../02-design/risk-register.md) |
| [after-action-review.html](after-action-review.html) | What was supposed to happen, what happened, why the gap, and what changes | [after-action-review.md](../05-after-action/after-action-review.md) |

The experiment card is adapted from the Strategyzer Test Card (Bland and Osterwalder, *Testing Business Ideas*).

These pages were first written for a person working with an AI agent, so some of them say "the agent" or "the operator." Read those as whoever does the work and whoever decides.
