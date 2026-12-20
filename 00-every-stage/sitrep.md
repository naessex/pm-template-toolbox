# A SITREP is a situation report that says what is done, what remains, what needs a decision and whose move it is, every time the state changes.

I call it a SITREP, not a status update. A SITREP is built to be scanned. The blockers sit at the top, not buried in a paragraph. An action item is only something a person still has to do. Anything already finished shows up as done, with its evidence, and is never handed back as a to-do.

## The shape

The headers stay the same every time. If a section is empty, it says "none" rather than disappearing.

```text
🛰️ SITREP: <one line: the phase or item, what just happened, what gates the work now>

📊 PROGRESS: <phase name>
[▰▰▰▰▱▱▱▱▱▱] NN%  ·  <X of Y steps done>  ·  <one-line horizon>

✅ DONE THIS ROUND (finished and verified, with evidence)
- <thing>: <evidence: file, link, test log, screenshot>

⏭️ REMAINING (every step to the outcome, numbered, done ones included)
- [x] 1. <step>: <evidence>
- [ ] 2. <step>: owner <person, agent or system>

📁 WHERE TO GO (every file made or changed this round, open-first on top)
| Open this | Path |
|---|---|
| 🔀 **Decisions (start here)** | <path> |
| 📋 **Walkthrough** | <path> |

🔀 DECISIONS NEEDED (or "none")
- D1. <question: one sentence, 12 words or fewer, ends with "?">
      <problem: situation, what is wrong, what it costs, the options>
      <cell on the 2x2: R/C, I/C, R/I or I/I>: recommendation <pick>, guide <path>

🎯 ACTION ITEMS
  🤖 Agent: <done with evidence, or "on your go">
  🧑 Person: <only what a person alone can do, why it blocks, what it needs, done when>

⛳ YOUR MOVE: <the single next step that unblocks the most>
```

## The rules

| Section | Rule |
|---|---|
| Progress | The bar has 10 cells. The numbers come from the remaining list: X is the checked steps, Y is all the steps. No list means no percentage. Never estimate it. |
| Done | Finished and verified this round, with the evidence inline. Never "should be done." |
| Remaining | Every step from start to outcome, as a numbered checklist. Each open step names its owner. |
| Where to go | One row per file made or changed. Exactly one row says "start here." Paths are complete. |
| Decisions | Each one is a real question plus a problem statement, a cell on the 2x2 and a recommendation, with its own [decision guide](decision-guide.md). |
| Action items | Split into what the agent or team already did and what only a person can do. Each person item says why it blocks, what it needs and when it is done. |
| Your move | The fewest steps that unblock the most. |

Post a new SITREP each time the state changes. Never edit an old one. When the work closes, the last SITREP shows nothing remaining and nothing blocking.

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

```text
🛰️ SITREP: Returns portal, development. The label email works, and the status emails wait on legal review.

📊 PROGRESS: Development
[▰▰▰▰▰▱▱▱▱▱] 50%  ·  2 of 4 slices done  ·  UAT starts April 18

✅ DONE THIS ROUND
- Slice 1, the form shows the items on an order: test log, April 3
- Slice 2, label by email: label arrived in 40 seconds, test log, April 10

⏭️ REMAINING
- [x] 1. Form shows the items on an order: test log, April 3
- [x] 2. Label by email within one minute: test log, April 10
- [ ] 3. Three status emails: owner content writer
- [ ] 4. Agent guide: owner support lead

📁 WHERE TO GO
| Open this | Path |
|---|---|
| 📋 **Walkthrough (start here)** | walkthroughs/approve-status-emails.md |
| 🛰️ This SITREP | sitreps/2026-04-10-returns-portal.md |

🔀 DECISIONS NEEDED: none

🎯 ACTION ITEMS
  🤖 Team: slices 1 and 2 built and tested.
  🧑 Legal reviewer: approve the three status emails. Blocks slice 3. Done when the reply says "approved."

⛳ YOUR MOVE: Legal reviewer approves the status emails by April 14.
```

## Hand-back

```text
I finished: reading the SITREP for <project> on <date>
What I produced: <my answer to each decision, or the item I cleared>
Decisions or answers: <each one, or "none">
You are unblocked on: <the step that can now move>
Your move: reply with your next action and when you will take it.
```
