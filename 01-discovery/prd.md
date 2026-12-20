# A PRD is the output of discovery: the outcome, the user story, the problem, the solution, the impact and the metrics that prove it.

I do PRDs, not project charters. A product requirements document says what the thing must do and how we will know it worked. Depending on what you make, it might be a game design document instead. The parts are the same.

## The two results a PRD names

| Term | Who gets it | Example |
|---|---|---|
| **Outcome** | The customer | The customer gets a return label in a minute. |
| **Impact** | The company | The company spends fewer agent hours on returns. |

Impact is defined in metrics. In the end, every impact is an increase or decrease in something like revenue, cost, productivity, efficiency or reputation: whatever the North Star metric is that we are trying to improve. Build the metrics out until you can tell whether the hypothesis came true. If the hypothesis is wrong, great. Run another round of discovery and validation.

## Template

### 1. Outcome

What the customer gets, in one sentence, in their terms.

### 2. User story

As a ____, I want to ____ so I can ____, but ____, therefore ____. See the [user story template](user-story.md).

### 3. Problem

The obstacle, or what is wrong today. One sentence, one defect.

### 4. Solution

How we will solve it for the customer. One or two sentences.

### 5. Impact

What the company gets. One hypothesis per line: what number moves, by how much, by when. Mark each figure as data or a guess.

- IF ____ (we ship this, or reach this many customers), THEN ____ (metric) increases or decreases by ____ BY ____ (date). (data or guess)
- IF ____ (that metric moves), THEN ____ (the next metric) increases or decreases by ____ BY ____. (data or guess)

**Net effect:** revenue up, cost down, assets up or liabilities down, by ____ BY ____. If it is not about money, say what changes and how you will measure it.

### 6. Metrics

| Metric | Definition (what counts) | Today | Target | Source |
|---|---|---|---|---|
| North Star: | | | | |
| | | | | |

### 7. Requirements

The features, ranked in a [feature prioritization](feature-prioritization.md).

### 8. Out of scope

What this PRD deliberately does not cover. These are the Won't features, so nobody argues them again.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

| Part | Larkspur returns portal |
|---|---|
| Outcome | A customer starts a return online and gets a label by email within one minute. |
| User story | As a Larkspur customer, I want to start my return online so I can send the item back the same day, but today I have to email support and wait, therefore the portal emails me a label within one minute. |
| Problem | Every return starts as an email that takes an agent about 12 minutes, and return emails spike after every sale. |
| Solution | A web form for online orders under $500 that emails the label and sends three status emails. |
| Impact | IF the portal is live for everyone by May 4, THEN return emails decrease from about 400 to 200 a week BY June 1. (guess) IF return emails halve, THEN agent hours on returns decrease by about 40 a week BY June 1. (guess, from 12 minutes an email) |
| Net effect | Cost down by about 40 agent hours a week, before the summer sale starts June 6. |
| Out of scope | Store returns (decision D3) and returns over $500 (decision D2). |

| Metric | Definition | Today | Target | Source |
|---|---|---|---|---|
| North Star: agent hours on returns | Return emails times 12 minutes, per week | About 80 | About 40 | Support inbox report |
| Return emails per week | Emails tagged "return" in the support inbox | About 400 | 200 or fewer | Support inbox report |
| Label time | Seconds from form submit to label email | No form yet | 60 or fewer | Portal log |

## Hand-back

```text
I finished the PRD for <project>.
What I produced: <file or link>
The hypothesis it tests: IF <...> THEN <...> BY <date>
Open questions: <each one, sent as a decision guide, or "none">
You are unblocked on: design, starting with <the first spec or artifact>
Your move: reply with your next action and when you will take it.
```
