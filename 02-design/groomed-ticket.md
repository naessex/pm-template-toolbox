# A groomed ticket tells anyone who reads it exactly what needs to be done, why, what it needs to start and how we will know it is finished.

Every ticket I write has the same four parts: a user story, acceptance criteria, a definition of ready and a definition of done. I put them in every ticket so anybody who opens it knows exactly what we are talking about, without coming back to ask.

```mermaid
flowchart LR
    US["User story<br/>why we are doing it"] --> CI["Commander's intent<br/>the deepest why"]
    CI --> AC["Acceptance criteria<br/>Given input, When process, Then output"]
    AC --> DR["Definition of ready<br/>everything needed to start"]
    DR --> DD["Definition of done<br/>a binary checklist"]
```

## The four parts

### 1. User story, and commander's intent

The user story goes at the top, so the person doing the work knows my interest, not just my objective. Use either form from the [user story template](../01-discovery/user-story.md):

> As a [user], I want to [means goal] so I can [ends goal], but [problem or obstacle], therefore [solution].
>
> As a stakeholder, I want [objective] so I can [core interest].

Then ask "why?" up to five times. The deepest why is the **commander's intent**. If the person doing the work understands why I want a thing done, they can satisfy the spirit of the ticket even when they cannot follow it to the letter. It is fine to miss one of the top whys if we hit the bottom one, the core reason we are doing this at all.

### 2. Acceptance criteria

Given this situation, when this happens, then this output occurs. It is input, process, output:

> **Given** [input], **When** [process], **Then** [output].

Acceptance criteria are a small hypothesis. Given X, when the process runs, we will get Y. Writing them is defining the experiment.

### 3. Definition of ready

Everything we need before we start, like the checklist at the top of a recipe. Use the seven categories of the requirements checklist:

| Category | What it needs |
|---|---|
| Time window | When the work can happen, and the deadline |
| People | Who must be assigned, present or reachable |
| Documents and facts | Each file, decision or number the work needs |
| Accounts and access | Each login and permission |
| Money | Each cost, and who approved it |
| Tools and place | The tools that must be in place |
| Waiting | Anything that waits on someone else, and how long |

When every item is checked, the ticket is ready.

### 4. Definition of done

A binary checklist. The ticket is done when every item is checked, and not before. Nobody wanders, and nobody wonders whether they finished.

## When the ticket gets stuck

Because all four parts are written down, a blocker has a name. The person doing the work can tell me exactly which part is stuck:

| What is stuck | What we talk about |
|---|---|
| We do not agree on the objective or the interest | The user story and the five whys |
| An item on the definition of ready is missing | How to get the thing they need |
| The acceptance criteria are not working | Something is wrong with the process |
| An item on the definition of done will not close | How to get the last item, or who we are waiting on |

Then name the obstacle. A **roadblock** means the work has stopped. A **bottleneck** means it has slowed. Remove the roadblock. Widen the bottleneck.

## Template

```text
Task: <an action in plain words: verb, then object>

User story: As a <user>, I want to <means goal> so I can <ends goal>, but <obstacle>, therefore <solution>.
Stakeholder story: As a stakeholder, I want <objective> so I can <core interest>.

Commander's intent (five whys):
1. Why? <...>
2. Why? <...>
3. Why? <...>
4. Why? <...>
5. Why? <...>
Intent: <the deepest why, in one sentence>

Acceptance criteria:
- Given <input>, When <process>, Then <output>.
- Given <input>, When <process>, Then <output>.

Definition of ready:
- [ ] Time window: <...>
- [ ] People: <...>
- [ ] Documents and facts: <...>
- [ ] Accounts and access: <...>
- [ ] Money: <...>
- [ ] Tools and place: <...>
- [ ] Waiting: <...>

Definition of done:
- [ ] <...>
- [ ] <...>
```

## Example

Larkspur Outfitters is a fictional outdoor gear retailer. Every name, number and date here is invented.

```text
Task: Send the return label by email within one minute of the request

User story: As a Larkspur customer, I want to start my return online so I can send
the item back the same day, but today I have to email support and wait for an agent,
therefore the portal emails me a label within one minute.
Stakeholder story: As a stakeholder (the VP of Operations), I want the label email
live for 10% of customers by April 27 so I can keep support fast through the summer sale.

Commander's intent (five whys):
1. Why live by April 27? So it runs for five weeks before the summer sale starts June 6.
2. Why five weeks before the sale? So we find and fix problems while return volume is normal.
3. Why fix them before volume rises? Because return emails spike after every sale, and
   each one takes an agent about 12 minutes.
4. Why does agent time matter? Because in the last sale spike, agents fell two days
   behind on order questions.
5. Why does falling behind matter? Because slow answers cost repeat customers, and
   repeat customers make most of Larkspur's sales.
Intent: Keep support fast enough through the summer sale that repeat customers keep buying.

Acceptance criteria:
- Given an online order under $500, When the customer submits the return form,
  Then a label email arrives within one minute.
- Given an order over $500, When the customer submits the form, Then the screen says
  finance will review it within two business days, and no label is sent.
- Given the label vendor does not answer, When the customer submits the form, Then the
  screen says "your label is on its way" and the support lead gets an alert within five minutes.

Definition of ready:
- [x] Time window: build April 4 to April 10, before UAT starts April 18.
- [x] People: web developer assigned. Support lead available to test.
- [x] Documents and facts: decision D1 (buy the label plug-in), the return policy text,
      decision D2 (online orders under $500 only).
- [x] Accounts and access: label vendor test account and store admin access.
- [x] Money: plug-in subscription approved by the VP of Operations on March 9.
- [x] Tools and place: plug-in installed in the test store.
- [x] Waiting: nothing waits on a third party.

Definition of done:
- [ ] All three acceptance criteria pass in the test store, with the test log attached.
- [ ] The support lead has seen a label email arrive.
- [ ] The SITREP lists slice 2 as done, with its evidence.
```

Notice what the intent buys. If the plug-in failed a week before April 27, the developer would know the real goal is fast support through the sale, not the plug-in itself. A label sent by hand for the first week of the 10% launch would still satisfy the intent.

## Hand-back

```text
I finished the ticket: <task> for <project>.
What I produced: <file, link or result>, with the evidence for each definition of done item
Acceptance criteria: <each one, pass or fail>
Blocked on (if anything): <objective or interest | definition of ready item | acceptance criteria | definition of done item | waiting on someone>, a <roadblock or bottleneck>
You are unblocked on: <the next ticket or the UAT review>
Your move: reply with your next action and when you will take it.
```
