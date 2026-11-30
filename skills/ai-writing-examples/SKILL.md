---
name: ai-writing-examples
description: "Use when routing requests for examples of weak AI writing, passage reviews, and questions about how to interpret suspected authorship cues."
---

# AI writing examples

Select the subskill by the problem the reader encounters. Use the examples to teach an editing choice or diagnose a passage. The source is a Wikipedia community advice page. Its observations include article prose, markup errors, discussion behavior, historical tendencies, and counterexamples. The user's requested genre and editing scope govern which observations are pertinent.

- [Claims and sourcing](../ai-examples-claims/SKILL.md). Use when the passage loses a material fact in revision or claims importance, influence, consensus, or public standing beyond the evidence.
- [Word choice and sentence patterns](../ai-examples-sentences/SKILL.md). Use when the wording sounds repetitive, artificially emphatic, or more complicated than its claim.
- [Formatting and markup](../ai-examples-format/SKILL.md). Use for excessive formatting, broken wiki syntax, pasted interface tokens, or layout that obscures the document.
- [Reader, prompt residue, and placeholders](../ai-examples-reader/SKILL.md). Use when the text addresses its editor, comments on its own creation, speculates about unavailable sources, or contains unfinished template fields.
- [Citation and link verification](../ai-examples-citations/SKILL.md). Use for doubtful references, footnotes, identifiers, tracking links or claims with an uncertain source.
- [Wikipedia comments, summaries, and drafts](../ai-examples-wiki/SKILL.md). Use for Wikipedia talk pages, edit summaries, draft submissions, user pages and other project-specific contexts. Select for another venue only when an analogous editorial issue is relevant.
- [False positives and historical indicators](../ai-examples-limits/SKILL.md). Use when asked whether AI wrote a text, when a cue has innocent explanations, or when assessing an older example.

## Use the selected example

For a request to learn, show a short weak passage, explain what a reader cannot infer or verify from it, and give a revision tied to the supplied facts. For a review, quote only the relevant words in the user's passage. Explain the effect and whether the defect can be fixed with the available information. For an authorized rewrite, make the smallest change that resolves it. If the evidence is missing, narrow the claim or identify what must be verified. Keep source text, quoted material, and attribution intact.

An audit-only or critique-only request authorizes observations without rewriting the user's passage. Grammar-only editing leaves grammatical style choices alone. Preserve real technical distinctions, deliberate templates, and legitimate limitations. When the same passage has several problems, address the one that affects meaning or source support first. Provide more examples when requested. Don't run an authorship score or assign misconduct on the basis of these observations.

Examples of routing: “Why does this conclusion sound inflated?” uses Claims and sourcing. “Does a dead DOI prove AI use?” uses False positives together with Citation and link verification. “Review the markup on this wiki article” uses Formatting and markup. “Give me alternatives to a three-part slogan” uses Word choice and sentence patterns. Read only the relevant leaves for a focused request.

Apply [Shared Writing](../shared-writing/SKILL.md) to the finished answer. See the [source coverage and attribution](references/source-map.md) for section numbers, historical context, original examples, and the companion guides.
