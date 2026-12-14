# Why projects fail when everyone is working: validating requirements

*ATW Vault Lab companion guide · Project and delivery management · Last checked: 11 December 2026*

Projects often go wrong while everyone is busy doing good work. Requirements were collected, but nobody checked that the team and the stakeholders pictured the same thing, so the gap shows up at the demo. After reading this, you can tell collecting requirements apart from validating them, and run simple checks before the build starts.

## The problem

Requirements usually arrive as meeting notes, emails or a one-line ticket. Each reader fills the gaps from their own experience: the developer imagines one screen, the tester another, the business owner something else. Everyone works hard on their own version, and the result is still wrong.

George Sioutzos puts the warning plainly in "7 Steps to Better Validation of Requirements", an article published by the International Institute of Business Analysis (IIBA): "Try not to creatively fill gaps in understanding and information." Quietly filled gaps are how a team ends up building its own picture.

## The idea, explained

**Elicitation is not validation.** Elicitation is drawing information out of stakeholders. Validation is checking that what you captured is what the business actually needs. In between, IIBA describes a step called Confirm Elicitation Results, which "involves ensuring that stakeholders have a shared understanding of the outcomes" and checking the notes for "errors, omissions, conflicts, or ambiguity."

**Verification and validation are different checks.** IIBA's BABOK Guide (A Guide to the Business Analysis Body of Knowledge) treats them as separate tasks. Verification "ensures that the requirements and designs have been defined correctly" and are "ready for validation." Validation asks a bigger question; its purpose is "to ensure that all requirements and designs align with the business requirements and support the delivery of needed value." Business requirements are what the organisation needs to achieve; validation checks that the stakeholder, solution and transition requirements line up with them. Put simply: verification asks "Is it written properly?"; validation asks "Is it the right thing?"

**Acceptance criteria make a requirement testable.** Atlassian defines them as "the conditions that a product, user story, or increment of work must satisfy to be complete," and advises defining them "before development begins."

**The Definition of Done sets the quality bar for all work.** The 2020 Scrum Guide calls it "a formal description of the state of the Increment (the usable work completed in a Sprint) when it meets the quality measures required for the product," and says it "creates transparency by providing everyone a shared understanding" of what was completed. Acceptance criteria are specific to one item; the Definition of Done applies to every item.

Concrete examples are a practical validation tool. In his note on specification by example, Martin Fowler says examples "are usually much easier to come up with" than general specifications, especially for the non-technical people software is built for. The Given-When-Then format, which Fowler credits to Daniel Terhorst-North and Chris Matts as part of Behavior-Driven Development, is a common way to write them.

## How to apply it

1. **Play it back.** After each requirements conversation, send a short summary in your own words and ask, "Is this what you meant?" Look for errors, omissions, conflicts and ambiguity.
2. **List your assumptions.** Write down anything you guessed. Share the list with stakeholders instead of quietly deciding.
3. **Write acceptance criteria with examples.** For each item, write two or three concrete examples, such as "Given a customer with an expired card, when they pay, then they see a clear error and can retry."
4. **Agree the Definition of Done separately.** Testing, review, documentation and deployment checks belong here, not in each story.
5. **Show, don't describe.** Use a sketch, wireframe, clickable mock-up or sample report. People react to what they can see more accurately than to a paragraph.
6. **Check against the goal.** For each requirement, ask which business objective it serves. If no one can answer, question it.
7. **Get sign-off before build.** Ask the decision-maker to confirm the acceptance criteria and examples in writing, even a short email reply. Record who agreed and when.

## A worked example

*This is a hypothetical scenario.*

Imagine a team in Kochi building a leave-approval feature for an HR system. The requirement says: "Managers should be able to approve leave." The developers build an approve button. At the demo, the HR head asks, "Where is the option to approve half-days, and why can a manager approve their own leave?" Neither was written down, but both were obvious to HR.

Now replay it with validation. Before the build, the analyst writes examples: "Given an employee requests a half-day, when the manager opens it, then they can approve or reject it." "Given a manager applies for leave, when they open their own request, then the approve button is not shown." The HR head reads these in ten minutes, adds one more about public holidays, and replies "Approved." The demo becomes a confirmation, not a surprise.

## Common mistakes

- Treating a signed requirements document as proof of shared understanding. A signature on 40 pages nobody read validates nothing.
- Writing acceptance criteria after development, to match what was built.
- Mixing acceptance criteria and the Definition of Done, so quality checks are repeated in some stories and forgotten in others.
- Validating with the wrong person. The person who will use or own the outcome must see the examples.

## Where AI helps, and where it doesn't

AI assistants are useful for turning rough meeting notes into a draft summary, suggesting Given-When-Then examples, spotting vague words such as "fast" or "user-friendly," and listing questions you forgot to ask. They cannot tell you what your stakeholder actually meant, and they may confidently add details nobody asked for. Treat every AI draft as a set of assumptions that a human stakeholder must confirm. Also check your organisation's policy before pasting client or internal information into any tool.

## Checklist

- [ ] I sent a written playback of each requirements conversation and got a reply.
- [ ] My assumptions are listed and shared, not hidden.
- [ ] Every item has acceptance criteria with at least two concrete examples.
- [ ] The team has an agreed, written Definition of Done.
- [ ] Stakeholders have seen a sketch, mock-up or sample, not only text.
- [ ] Each requirement is linked to a business objective.
- [ ] The decision-maker confirmed the criteria in writing before the build started.

## Related guides

- [User stories](09-user-stories.md)
- [Problem vs solution](03-problem-vs-solution.md)
- [Scope creep](10-scope-creep.md)
- [Sprint planning capacity](05-sprint-planning-capacity.md)

## Go deeper

- [Validate Requirements task card](https://www.iiba.org/contentassets/1d7affc4454b40a59035423fbb522422/task-card-validate-req-and-designs.pdf): IIBA, the purpose and description of validation from the BABOK Guide.
- [Verify Requirements task card](https://www.iiba.org/contentassets/f488c7f5c5254ab2a14bd78177425012/task-card-verify-req-and-designs.pdf): IIBA, how verification differs and prepares requirements for validation.
- [Confirm Elicitation Results task card](https://www.iiba.org/contentassets/896b1ffd93a74ed4b7c7428e9b681060/task-card-confirm-elicitation-results.pdf): IIBA, checking elicited information for shared understanding.
- [7 Steps to Better Validation of Requirements](https://www.iiba.org/contentassets/4fb4eb498a3448a4b75a9b88981bf633/7-steps-to-better-validation-of-requirements.pdf): IIBA, practical steps on assumptions, evaluation criteria and reviews.
- [The 2020 Scrum Guide](https://www.scrumguides.org/scrum-guide.html): Ken Schwaber and Jeff Sutherland, the official text on the Definition of Done.
- [What is Acceptance Criteria?](https://www.atlassian.com/work-management/project-management/acceptance-criteria): Atlassian, definition, timing and who writes them.
- [Given When Then](https://martinfowler.com/bliki/GivenWhenThen.html): Martin Fowler, the format for writing requirements as examples.
- [Specification By Example](https://martinfowler.com/bliki/SpecificationByExample.html): Martin Fowler, why concrete examples are easier for non-technical people to give.

---
*Part of the ATW Vault Lab reel series. Tools and guidance change, so check the sources before you apply this.*
