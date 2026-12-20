# Everything in a project is an experiment, a decision or an action, and the BIDAR chain is how the three connect.

BIDAR stands for beliefs, interpretations, decisions, actions and results. Your beliefs are your hypotheses. They shape how you interpret the results of an experiment. Your interpretation lets you make decisions. You take action on those decisions, and the actions decide your results. Then the results feed back into what you believe.

```mermaid
flowchart LR
    B["Beliefs<br/>the hypothesis"] --> I["Interpretations<br/>what the test showed"]
    I --> D["Decisions<br/>what we choose"]
    D --> A["Actions<br/>what we do"]
    A --> R["Results<br/>what happened"]
    R -->|"confirms or corrects"| B
```

## The three kinds of work

| Kind of work | Where it sits in the chain | The template that carries it |
|---|---|---|
| Experiment | Beliefs and interpretations: test the hypothesis against reality | [Experiment card](../01-discovery/experiment-card.md) |
| Decision | Decisions: choose with the evidence in front of you | [Decision guide](../00-every-stage/decision-guide.md), [decision log](../00-every-stage/decision-log.md) |
| Action | Actions and results: do the work and check it | [Groomed ticket](../02-design/groomed-ticket.md), [walkthrough](../00-every-stage/walkthrough.md), [UAT review](../03-development/uat-review.md) |

## The hypothesis in its simplest form

> I believe that if I do X, then Y should happen.

Start from that sentence and test it against reality. If Y happens, the belief holds for now. If Y does not happen, that is good news too, because now you know. Run another round of discovery and validation, and write a better belief.

## Why it is the spine of the toolbox

Every template here serves one link of the chain. The experiment card writes the belief down before the test, so nobody edits it after the results come in. The PRD turns the belief into an outcome, an impact and the metrics that prove them. The acceptance criteria on a ticket are a small hypothesis of their own: given this input, when this process runs, then this output should appear. Monitoring after launch is the same test, run in the real marketplace.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| Link | Larkspur returns portal |
|---|---|
| Belief | I believe that if customers can start a return on a web form, then return emails to support should drop by half within four weeks. |
| Interpretation | Four weeks after launch, return emails fell from about 400 a week to about 150. |
| Decision | Keep the portal and add store returns after the summer sale. |
| Action | The team builds store returns in the next cycle. |
| Result | Agents spend about 50 fewer hours a week on returns. The belief holds, and the next belief is about store returns. |

## Hand-back

Every template in this toolbox ends with a box like this one. Fill it in and send it to whoever is waiting on you.

```text
I finished: <the template and the project>
What I produced: <file or link>
What I believe now: <the hypothesis, as it stands after this work>
You are unblocked on: <what the next person can now do>
Your move: reply with your next action and when you will take it.
```

