# I run every project and every product through four Ds: discovery, design, development and deployment.

Four Ds is the overarching frame. Inside it runs a software factory: requirements, building, validation, launch and monitoring. I take this product engineering mindset and apply it to everything I make, whether it is software, a piece of content, a plugin or a course.

```mermaid
flowchart LR
    subgraph DISC["1. Discovery"]
        R1["Research"] --> R2["Requirements"]
    end
    subgraph DES["2. Design"]
        S1["Specs"] --> S2["Artifacts"]
    end
    subgraph DEV["3. Development"]
        B1["Build"] --> B2["Validate (UAT)"]
        B2 -->|"did it work? not yet"| B1
    end
    subgraph DEP["4. Deployment"]
        L1["Launch"] --> L2["Monitor"]
    end
    DISC -->|"PRD"| DES
    DES -->|"specs and artifacts"| DEV
    DEV -->|"a deliverable that works"| DEP
    DEP -->|"CI/CD: fix, rebuild, redeploy"| DEV
    L2 -->|"hypothesis was wrong"| DISC
```

## The four stages

| Stage | It moves from | Its output | The software factory step inside it |
|---|---|---|---|
| Discovery | Research to requirements | A product requirements document (PRD), or a game design document, depending on what you make | Requirements |
| Design | Specs to artifacts | Technical specs and design artifacts: diagrams, flowcharts, samples, logos, brand guidelines | The bridge from requirements to building |
| Development | Building to validation | Something that works as it is supposed to | Building and validation |
| Deployment | Launch to monitoring | The product packaged, fulfilled and delivered, and watched in the real marketplace | Launch and monitoring |

### Discovery: research to requirements

Discovery has two halves. First we research the market. Then we validate, to see if the research actually makes sense. The output is a PRD: the outcome, the user story, the problem, the solution and the impact. Those are the qualitative requirements the technical work has to meet.

### Design: specs to artifacts

Design takes the requirements and builds technical specs. Then it makes the artifacts that show what we mean: diagrams, flowcharts, samples, logos and brand guidelines.

### Development: build and validate, in a loop

We made a thing. Did it work? We made a thing. Did it work? Development goes back and forth between building and validating until the product is satisfactory. We iterate as many times as we have resources for, as many times as we have time for, or until we get it right, or as right as it needs to be. Validation here is user acceptance testing (UAT). The output is a functional deliverable.

### Deployment: launch to monitoring

Launch is packaging, fulfillment and delivery. How will we publish this thing, make it live and package it? How does it connect to the cash register, or whatever method of payment the delivery uses? Monitoring is UAT again, except now we test the thing we built against our original hypothesis in the actual marketplace.

## The CI/CD loop

Validation and monitoring are the same kind of test, run in a loop. We launch, monitor and update. We build, validate, build and validate in development, and then we redeploy. Moving back and forth between development and deployment is continuous integration and continuous deployment (CI/CD). We rebuild and fix the thing any time it needs to go live again.

## Templates for each stage

| Stage | Templates |
|---|---|
| Discovery | [Experiment card](../01-discovery/experiment-card.md), [user story](../01-discovery/user-story.md), [discovery guide](../01-discovery/discovery-guide.md), [PRD](../01-discovery/prd.md), [feature prioritization](../01-discovery/feature-prioritization.md) |
| Design | [Groomed ticket](../02-design/groomed-ticket.md), [RACI](../02-design/raci.md), [risk register](../02-design/risk-register.md) |
| Development | [UAT review](../03-development/uat-review.md) |
| Deployment | [Change request](../04-deployment/change-request.md), with monitoring read back against the [experiment card](../01-discovery/experiment-card.md) |
| Every stage | [SITREP](../00-every-stage/sitrep.md), [decision guide](../00-every-stage/decision-guide.md), [decision log](../00-every-stage/decision-log.md), [walkthrough](../00-every-stage/walkthrough.md) |
| After it ships, or when it breaks | [After-action review](../05-after-action/after-action-review.md), [RCA](../05-after-action/rca.md) |

## Credit

The software factory steps come from my reading in software architecture and system design.
