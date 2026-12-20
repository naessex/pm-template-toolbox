# Every template in this toolbox runs one loop: I believe something, I test it, I decide, I act, and I read the result.

These are the templates I use to run projects and products. They are not a generic open, plan, run and close kit. They follow my own system: everything is an experiment, a decision or an action, and every project moves through four Ds. Each template has a blank to copy, a short filled example and a hand-back box at the end. All examples use Larkspur Outfitters, a fictional outdoor gear retailer. Every name, number and date in an example is invented.

## The spine: experiment, decision, action

My BIDAR chain is beliefs, interpretations, decisions, actions and results. A belief is a hypothesis: *I believe that if I do X, then Y should happen.* I test it against reality, interpret the result, decide, act, and let the results correct the belief. More in [00-system/bidar-chain.md](00-system/bidar-chain.md).

```mermaid
flowchart LR
    B["Beliefs"] --> I["Interpretations"] --> D["Decisions"] --> A["Actions"] --> R["Results"]
    R -->|"confirms or corrects"| B
```

## The four Ds

Discovery, design, development and deployment. A software factory runs inside them: requirements, building, validation, launch and monitoring. Development and deployment loop into each other, which is CI/CD. More in [00-system/four-ds.md](00-system/four-ds.md).

```mermaid
flowchart LR
    DI["Discovery<br/>research to requirements"] -->|"PRD"| DE["Design<br/>specs to artifacts"]
    DE --> DV["Development<br/>build and validate"]
    DV -->|"works"| DP["Deployment<br/>launch to monitoring"]
    DP -->|"CI/CD"| DV
    DP -->|"hypothesis was wrong"| DI
```

## The business bow-tie

I run a production cycle as a bow-tie. The left wing is the idea space, where we test the product against our requirements. The right wing is the marketplace, where we test it against real customers. The product is the knot. More in [00-system/business-bow-tie.md](00-system/business-bow-tie.md).

## The templates

| Stage | Template | Use it to | Fillable HTML |
|---|---|---|---|
| Every stage | [SITREP](00-every-stage/sitrep.md) | Report done, remaining, decisions needed and whose move it is | |
| Every stage | [Decision guide](00-every-stage/decision-guide.md) | Put one choice in front of the person who makes it, scored, with a recommendation | [html](html/decision-guide.html) |
| Every stage | [Decision log](00-every-stage/decision-log.md) | Record every decision the day it is made | |
| Every stage | [Walkthrough](00-every-stage/walkthrough.md) | Give one person a recipe for one task: ingredients, steps, hand-back | [html](html/walkthrough.html) |
| 1. Discovery | [Experiment card](01-discovery/experiment-card.md) | Write the hypothesis and its test before the test runs | [html](html/experiment-card.html) |
| 1. Discovery | [User story](01-discovery/user-story.md) | Say the problem and the solution in one sentence | |
| 1. Discovery | [Discovery guide](01-discovery/discovery-guide.md) | Go broad to specific, then decisions, then a backbrief, then build | [html](html/discovery-guide.html) |
| 1. Discovery | [PRD](01-discovery/prd.md) | Set the outcome, user story, problem, solution, impact and metrics | |
| 1. Discovery | [Feature prioritization](01-discovery/feature-prioritization.md) | Rank features with MoSCoW and Kano | [html](html/feature-prioritization.html) |
| 2. Design | [Groomed ticket](02-design/groomed-ticket.md) | Write the user story, acceptance criteria, definition of ready and definition of done | |
| 2. Design | [RACI](02-design/raci.md) | Name one owner for every deliverable | |
| 2. Design | [Risk register](02-design/risk-register.md) | Track what could go wrong and what we will do | [html](html/risk-assessment.html) |
| 3. Development | [UAT review](03-development/uat-review.md) | Check the work part by part before it counts as done | [html](html/uat-review.html) |
| 4. Deployment | [Change request](04-deployment/change-request.md) | Change scope, dates or budget on purpose, never by drift | |
| After | [After-action review](05-after-action/after-action-review.md) | Ask the four questions, then Start, Stop, Continue, Increase, Decrease | [html](html/after-action-review.html) |
| After | [RCA](05-after-action/rca.md) | Find the root cause when something breaks | |

## Why every template ends with a hand-back box

When I finish something, someone is waiting on it, a person or an AI agent. The hand-back box is the block at the end of every template that says: I finished this, here is what I produced, you are unblocked, now tell me your next action. It cuts the number of touches it takes to clear a blocker, which shortens the first response time and the time to resolution. More in [00-system/hand-back-box.md](00-system/hand-back-box.md).

```text
I finished: <the template and the project>
What I produced: <file or link>
Decisions or answers: <each one, or "none">
You are unblocked on: <what the next person can now do>
Your move: reply with your next action and when you will take it.
```

## How to use it

1. Find the stage you are in.
2. Copy the blank part of the template into your project.
3. Read the Larkspur example when a field is unclear.
4. When you finish, fill in the hand-back box and send it to whoever is waiting.

Want the working version? The [html](html/README.md) folder holds fillable pages that run in any browser.

## File structure

```text
pm-template-toolbox/
├── README.md
├── 00-system/                # how the system fits together
│   ├── bidar-chain.md
│   ├── four-ds.md
│   ├── business-bow-tie.md
│   └── hand-back-box.md
├── 00-every-stage/           # used at every stage
│   ├── sitrep.md
│   ├── decision-guide.md
│   ├── decision-log.md
│   └── walkthrough.md
├── 01-discovery/
│   ├── experiment-card.md
│   ├── user-story.md
│   ├── discovery-guide.md
│   ├── prd.md
│   └── feature-prioritization.md
├── 02-design/
│   ├── groomed-ticket.md
│   ├── raci.md
│   ├── raci.csv
│   ├── raci-example.csv
│   ├── risk-register.md
│   └── risk-register.csv
├── 03-development/
│   └── uat-review.md
├── 04-deployment/
│   └── change-request.md
├── 05-after-action/
│   ├── after-action-review.md
│   └── rca.md
├── html/                     # fillable pages that run in any browser
│   ├── README.md
│   ├── after-action-review.html
│   ├── decision-guide.html
│   ├── discovery-guide.html
│   ├── experiment-card.html
│   ├── feature-prioritization.html
│   ├── risk-assessment.html
│   ├── uat-review.html
│   └── walkthrough.html
└── LICENSE
```

## License

MIT. Copy, change and share them.

## Change log

| Date | Change |
|---|---|
| 2026-12-18 | Created. |
| 2026-12-20 | Rebuilt around the BIDAR chain, the four Ds and the business bow-tie, with a hand-back box on every template and fillable HTML versions. |
