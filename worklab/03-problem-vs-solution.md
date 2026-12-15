# Build what customers need, not just what they ask for

*ATW Vault Lab companion guide · Product management · Last checked: 11 December 2026*

Customers rarely bring you a problem. They bring a solution they have already imagined, such as "add an export button", and teams often build it exactly as asked, only to see nobody use it. This guide shows you how to treat a request as a clue, find the real need behind it, and check your answer against what people actually do.

## The problem

A feature request sounds clear, so it is tempting to put it straight into the backlog. But a request is the customer's guess at a fix. It tells you what they think will help, not what they are trying to get done.

When a team builds the request without asking about the need, the feature solves the wrong problem, usage stays low, the customer returns with another request, and the team's time is gone with nothing learned.

## The idea, explained

**Requests are solutions. Discovery (learning what customers need before deciding what to build) finds the problem.** Your job is to move from "what they asked for" to "what they are trying to achieve, and what gets in the way".

**Ask why, more than once.** Toyota Europe's quality page says: "We use the 'ask why five times' technique to get to the root cause of every problem." The Lean Enterprise Institute describes 5 Whys as "the practice of asking why repeatedly whenever a problem is encountered", and notes that five is not a fixed number. The Institute for Healthcare Improvement attributes the technique to Taiichi Ohno, "father of the Toyota Production System", and warns that a problem can have more than one root cause.

**Think in jobs to be done.** In "Know Your Customers' 'Jobs to Be Done'" (Harvard Business Review, September 2016), Clayton M. Christensen, Taddy Hall, Karen Dillon and David S. Duncan write: "When we buy a product, we essentially 'hire' it to help us do a job." Jobs are "never simply about function; they have powerful social and emotional dimensions", and the circumstances matter more than buyer characteristics. So ask: what job was the export button hired for?

**Study past behaviour, not predictions.** Jakob Nielsen of Nielsen Norman Group: "Watch what people actually do." "Do not believe what people say they do." "Definitely don't believe what people predict they may do in the future." Teresa Torres advises: "Keep the interview grounded in specific instances of past behavior."

**Use usage data as a second witness.** Interviews tell you why. Product data tells you what happens, how often, and for how many people.

## How to apply it

1. **Write the request as a hypothesis.** "The customer believes an export button will help with something we don't yet know."
2. **Ask why until you reach a goal.** "What do you do with the file?" "Who is it for?" Stop at an outcome that matters to them.
3. **Ask for the last real instance.** "Walk me through the last time you needed this." Note tools, people, workarounds and deadlines.
4. **Name the job in one sentence,** for example with this common template: "When [situation], I want to [progress], so I can [outcome]."
5. **Check the data.** How many users have this need? How often? Or was it one loud voice?
6. **Generate more than one solution.** The requested feature is now one option among several.
7. **Decide what usage will prove success, then ship the smallest useful version.**
8. **Close the loop.** Show the requester how the solution serves their goal.

## A worked example

*This example is hypothetical.*

Imagine a Bengaluru software-as-a-service (SaaS) team selling a leave-management tool. A client's HR executive asks for "an Excel export of all leave records". The team ships it. Three months later, analytics show one person uses it once a month, and only as the start of a long manual clean-up.

A product manager calls and asks about the last time the executive needed the data. On the first working day of every month, the executive downloads records, spends half a day cleaning them, and emails a leave summary by team to the HR head. The real job: "give my manager a reliable monthly leave summary without losing half a day".

The team builds a scheduled monthly summary report, emailed to named recipients, with the columns the executive used to build by hand. Now both the executive and the HR head open it every month.

## Common mistakes

- **Treating the request as the spec.** You become an order-taker, not a problem-solver.
- **Asking "Would you use this?"** You get polite yeses, not evidence.
- **Turning five whys into an interrogation.** Ask with curiosity and explain why you're asking.
- **Stopping at the first cause.** It may be another symptom.
- **Listening to one loud customer.** Check how many share the job.
- **Ignoring the emotional side.** "Looking prepared in front of my boss" can be the real job.

## Where AI helps, and where it doesn't

**Helps:** drafting interview guides with past-behaviour questions; summarising transcripts into recurring needs; grouping hundreds of tickets or requests into themes; suggesting alternative solutions; drafting job statements to refine.

**Doesn't:** AI can't talk to your customer, sense hesitation on a call, or know your client's internal politics. It can invent plausible needs or merge distinct themes, so check summaries against raw notes and data. Keep client-confidential information out of tools your company hasn't approved.

## Checklist

- [ ] I rewrote the request as a hypothesis about an unknown need.
- [ ] I asked "why" until I reached a real outcome.
- [ ] I asked about the last real time this happened.
- [ ] I wrote a one-sentence job statement in the customer's words.
- [ ] I checked usage data to see how common the need is.
- [ ] I compared at least two solutions against the job.
- [ ] I defined what usage will show that we solved it.

## Related guides

- [MVP](07-mvp.md)
- [Output vs outcome](13-output-vs-outcome.md)
- [Validating requirements](02-requirements-validation.md)
- [User stories](09-user-stories.md)

## Go deeper

- [Know Your Customers' "Jobs to Be Done"](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done): Harvard Business Review, the 2016 article introducing jobs to be done for managers.
- [5 Whys](https://www.lean.org/lexicon/5-whys): Lean Enterprise Institute, definition and Taiichi Ohno's machine-breakdown example.
- [Producing quality](https://www.toyota-europe.com/world-of-toyota/feel/quality/producing-quality): Toyota Europe, Toyota's "ask why five times" practice.
- [5 Whys: Finding the Root Cause](https://www.ihi.org/library/tools/5-whys-finding-root-cause): Institute for Healthcare Improvement, a practical tool with its limits.
- [First Rule of Usability? Don't Listen to Users](https://www.nngroup.com/articles/first-rule-of-usability-dont-listen-to-users/): Nielsen Norman Group, why behaviour beats opinion.
- [Story-Based Customer Interviews Uncover Much-Needed Context](https://www.producttalk.org/story-based-customer-interviews/): Product Talk, asking about specific past instances.

---
*Part of the ATW Vault Lab reel series. Tools and guidance change, so check the sources before you apply this.*
