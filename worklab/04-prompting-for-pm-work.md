# Why AI isn't saving you time: prompting for real PM work

*ATW Vault Lab companion guide · AI at work · Last checked: 11 December 2026*

With a one-line prompt, the AI has to guess what you want, and you spend the time you saved fixing a generic answer. This guide turns Anthropic's published prompting advice into habits for PM work, with a reusable meeting-notes prompt that separates decisions, owners and open questions.

## The problem

You paste a meeting transcript and type "summarise this". You get a tidy paragraph that misses the one decision that mattered and lists an action item with no owner. Now you're rereading the transcript anyway.

A one-line prompt leaves out everything the AI can't know: who the summary is for, what counts as important, what format your team uses, and what to do when the notes are unclear.

## The idea, explained

Anthropic's prompting documentation offers a mental model: "Think of Claude as a brilliant but new employee who lacks context on your norms and workflows. The more precisely you explain what you want, the better the result." And a test: "Show your prompt to a colleague with minimal context on the task and ask them to follow it. If they'd be confused, Claude will be too."

From Anthropic's docs, six habits matter most for PM work:

1. **Be clear and direct.** Say exactly what you want, not a vague topic.
2. **Give context and the purpose.** The docs say explaining why "can give Claude more information about your goals and help it deliver more targeted responses."
3. **Use examples.** The docs call examples "one of the most reliable ways to steer Claude's output format, tone, and structure" and suggest wrapping them in `<example>` tags. The docs suggest 3 to 5 for best results; Anthropic's blog suggests starting with one and adding more only if needed.
4. **Structure the request.** The docs recommend tags such as `<instructions>`, `<context>` and `<input>` to separate the parts, because this reduces misinterpretation.
5. **Specify the output format.** Say what you want rather than what to avoid. For example, ask for "smoothly flowing prose paragraphs" instead of "don't use markdown".
6. **Allow "I don't know".** Anthropic's page on reducing hallucinations (confident-sounding statements that are made up or not supported by the source) says to "Explicitly give Claude permission to admit uncertainty", and adds that these techniques reduce made-up answers but "don't eliminate them entirely."

## How to apply it

1. **Write the purpose first.** Who reads the output, and what will they do with it?
2. **Separate the parts.** Context, the material, the instructions and the format, each under its own label.
3. **Name the output.** Headings, table columns, length.
4. **Say what to do with gaps.** "If the owner isn't stated, write Not stated. Don't guess."
5. **Add one good example** of a past output you liked, if you have one.
6. **Save it as a template,** and check the output before you send it.
7. **Test it on two or three past meetings** where you already know the right decisions and owners, and adjust it until it gets them right.

**A reusable meeting-notes prompt:**

```
<context>
I am the project manager for [project]. Below are raw notes from
[meeting type] on [date]. The summary goes to [audience], who were not
in the meeting and need to know what was decided and who owes what.
</context>

<notes>
[paste notes here, after removing anything your organisation
does not allow in this tool]
</notes>

<instructions>
1. Decisions: list each decision that was clearly made. One line each.
2. Action items: a table with columns Action | Owner | Due date |
   Supporting line from the notes. If the owner or due date is not
   stated, write "Not stated". Do not guess.
3. Open risks and issues: what was raised, and by whom.
4. Needs confirmation: anything unclear, contradictory or unresolved.
5. If the notes do not contain enough information for a section,
   say so instead of filling it in.
</instructions>

<format>
Use the four headings above. Plain English, one page at most.
</format>
```

The "Supporting line" column follows another tip from Anthropic's hallucination guidance: have the model cite the source text for each claim so you can check it.

## A worked example

*Hypothetical.* Imagine a delivery manager at a Pune IT services company after a weekly client call. "Summarise this" gives five neat bullets: two action items have no owner, and a scope change the client agreed near the end of the call is missing.

With the template, the scope change appears under Decisions, two owners are marked "Not stated", and "Client said go-live may move; date not confirmed" sits under Needs confirmation. The manager fills in the owners, confirms the date with the client, then sends it. The prompt didn't make the AI smarter; it told it what the audience needs and what to do when the notes run out.

## Common mistakes

- **One-line prompts** for work that needs context.
- **Saying only what not to do.** "No jargon" is weaker than "write for a client sponsor who isn't technical."
- **No rule for missing information,** so the AI fills gaps with plausible guesses.
- **Sending without reading.** A fluent summary can still be wrong.
- **Pasting confidential client data into tools your organisation hasn't approved.** As good practice, check your company's AI policy and the client contract, and remove names, figures or details you aren't cleared to share.

## Where AI helps, and where it doesn't

It helps with first drafts: summaries, status updates, risk lists, user stories. It doesn't know what was said off the record or what your client is sensitive about, and it can attribute an action to the wrong person. Anthropic's own advice is to "Always validate critical information, especially for high-stakes decisions." Before you send, check every name, date and number against the source, and read the "Needs confirmation" list first.

## Checklist

- [ ] The prompt states who the output is for and why
- [ ] Context, material, instructions and format are in separate labelled sections
- [ ] The output format is named (headings, table, length)
- [ ] The prompt says what to do when information is missing
- [ ] An example of a good past output is included where possible
- [ ] Every name, owner, date and number is checked against the source
- [ ] No confidential data went into a tool your organisation hasn't approved
- [ ] The prompt is saved as a reusable template

## Related guides

- [Status updates](08-status-updates.md)
- [Claude Code for PMs](15-claude-code-for-pms.md)
- [Validating requirements](02-requirements-validation.md)

## Go deeper

- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): Anthropic, Claude Platform Docs, the main reference on clarity, context, examples, XML tags and output format.
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations): Anthropic, Claude Platform Docs, allowing "I don't know", direct quotes and citations.
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview): Anthropic, Claude Platform Docs, what to have in place before you tune a prompt.
- [Best practices for prompt engineering](https://claude.com/blog/best-practices-for-prompt-engineering): Anthropic, Claude blog, before-and-after examples of vague and specific prompts.

---
*Part of the ATW Vault Lab reel series. Tools and guidance change, so check the sources before you apply this.*
