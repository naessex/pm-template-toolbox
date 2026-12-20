# I run a production cycle as a business bow-tie: the idea space on one wing, the marketplace on the other, and the product in the knot.

The bow-tie is how I think about every production cycle. On the left wing, the product lives in the idea space. We test it against our own requirements. On the right wing, the product lives in the marketplace. We test it against real customers. The knot in the middle is the product itself, the functional deliverable that crosses from one side to the other.

```mermaid
flowchart LR
    subgraph IDEA["Idea space: tested against our requirements"]
        direction LR
        DI["Discovery<br/>research to requirements"] --> DE["Design<br/>specs to artifacts"]
        DE --> DV["Development<br/>build and validate (UAT)"]
    end
    K(("Product"))
    subgraph MARKET["Marketplace: tested against real customers"]
        direction LR
        LA["Launch<br/>packaging, fulfillment, delivery"] --> MO["Monitoring<br/>the hypothesis, tested live"]
    end
    DV --> K
    K --> LA
    MO -->|"CI/CD: back to the build"| DV
    MO -->|"a new belief: back to discovery"| DI
```

## How to read it

| Part | What happens there | The test |
|---|---|---|
| Left wing, the idea space | Discovery, design and development | Does the thing do what the requirements say? That is UAT. |
| The knot | The product, the one functional deliverable | It works as it is supposed to. |
| Right wing, the marketplace | Launch and monitoring | Does the thing produce the result the hypothesis predicted, with real customers and real money? |

Validation on the left and monitoring on the right are the same kind of test. That is why the two wings loop back into each other. When monitoring finds a defect, the work goes back to development and gets redeployed, which is the CI/CD loop. When monitoring shows the hypothesis was wrong, the work goes all the way back to discovery with a better belief.

## Why I run projects this way

A plan that ends at launch stops one wing short. The bow-tie keeps the original hypothesis in view until the marketplace answers it, and it shows the team which test a problem failed: the one against our requirements, or the one against real customers.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| Part | Larkspur returns portal |
|---|---|
| Idea space | Discovery found that 70% of returns are online orders under $500. Design drew the return flow and the three status emails. Development built four slices, and UAT passed four checks. |
| The knot | A returns portal that emails a label within one minute. |
| Marketplace | Live to 10% of customers on April 27 and to everyone on May 4. Monitoring counts return emails each week against the hypothesis that they drop by half. |

## Hand-back

```text
I finished: mapping <project> onto the bow-tie
What I produced: <file or link>
Where the work is now: <idea space, the knot, or the marketplace>
What the last test said: <UAT result, or the monitoring result>
You are unblocked on: <what the next person can now do>
Your move: reply with your next action and when you will take it.
```
