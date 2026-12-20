# Feature prioritization ranks every feature with two economic lenses, MoSCoW and Kano, so basics get built before anything else.

MoSCoW sorts features into Must, Should, Could and Won't. Kano sorts them by how the customer feels: basic, performance and delighter features. The two lenses line up, and together they answer one question: given the resources we have, what do we build first?

## How the two lenses line up

| Kano class | How the customer feels | MoSCoW rank | What it does for us |
|---|---|---|---|
| Basic | Nobody praises it, and everybody notices when it is missing | **Must** | The things we do if we cannot hit anything else. They keep us afloat. |
| Performance | More is better | **Should** | They give us some leeway. |
| Delighter | Nobody misses it, and it pleases when it is there | **Could** | They make us feel great while we do the work. |
| Indifferent | The customer does not care either way | **Won't** | Left out on purpose, so nobody argues it again. |

## Scarcity means optimize, abundance means prioritize

```mermaid
flowchart TD
    Q{"How much do we have:<br/>time, money, people?"}
    Q -->|"Scarcity"| O["Optimize<br/>Build the Musts only.<br/>Basic features before anything else."]
    Q -->|"Abundance"| P["Prioritize<br/>Basics first, then as many<br/>performance features, then delighters."]
```

When resources are scarce, we optimize. We aim for basic features before we touch anything else. When resources are abundant, we prioritize. We can spend a little more freely on performance features and add delighters, but we still build in order: basics, then performance, then delighters. Otherwise we spend everything on delighters, run out before the basics are done, and find out our eyes were bigger than our stomach.

## Template

**Product:** ____ **Customer:** ____ **Resources right now:** scarce or abundant

| ID | Feature | Kano class | MoSCoW rank | Why | Status |
|---|---|---|---|---|---|
| F1 | | Basic, Performance, Delighter or Indifferent | Must, Should, Could or Won't | | Not started, built or tested |

If a feature's rank differs from what its Kano class suggests, keep it only with a stated reason.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented. Resources: scarce, because the launch has to beat the June 6 summer sale.

| ID | Feature | Kano class | MoSCoW rank | Why |
|---|---|---|---|---|
| F1 | The form shows the items on the order | Basic | Must | A return cannot start without it |
| F2 | A label by email within one minute | Basic | Must | It is the whole point of the portal |
| F3 | Three status emails (received, refunded, closed) | Performance | Should | Fewer "where is my refund?" emails |
| F4 | A "reason for return" field | Performance | Should | Spots product problems early |
| F5 | A printable packing slip with the outfitter logo | Delighter | Could | Nice, and nobody will miss it in the first launch |
| F6 | Store returns | Performance | Won't (this launch) | Doubles the test plan. Decision D3. |

## Hand-back

```text
I finished the feature prioritization for <project>.
What I produced: <file or link>, <n> features ranked
Resources: <scarce or abundant>, so we <optimize: Musts only | prioritize: basics, then performance, then delighters>
Features I ranked against their Kano class: <each one with its reason, or "none">
You are unblocked on: design for the Musts
Your move: reply with your next action and when you will take it.
```

A fillable HTML version, with Kano charts and a feature register, is in [html/feature-prioritization.html](../html/feature-prioritization.html).
