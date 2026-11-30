---
name: writing-router
description: Select the relevant Clear and Logical Writing skills for an answer, explanation, document, project handoff, decision, source synthesis, practical guide, or revision. Use when the suite is selected or the user asks to tailor a response using these writing preferences.
---

# Writing router

The router selects the skill that produces the user’s requested deliverable. When the answer requires reasoning, the assistant makes the connection between the evidence and the conclusion clear. Use [Chain of Thought](../explain-justification/SKILL.md) when the reader needs to verify intermediate steps in a proof, derivation, or argument. A quick factual question can receive a direct answer through Shared Writing alone. The complete list of independently selectable skills, their exact names, and their entry conditions is in the [route directory](references/routes.md). [Shared Writing](../shared-writing/SKILL.md) owns editorial rules. [Help](../writing-help/SKILL.md) owns the reader's guide to the suite.

## User control over skill selection

Select [Suggest](../writing-suggest/SKILL.md) when the user describes a task and asks which skills to use, wants to see options before drafting, or asks to choose the combination themselves. The current deliverable is a recommendation about skills. The subject of the eventual document supplies context for that recommendation. “Suggest three titles for this paper” requests titles and follows the ordinary writing route. “Suggest skills for revising my paper” requests skill selection. [Help](../writing-help/SKILL.md) explains the catalog or differences between named tools.

If a selection is pending, interpret the next message against the options and scope already discussed. Apply a clear choice when the user wants the work to proceed. An exploratory question, tentative preference, or explicit instruction to wait keeps the conversation in Suggest. Ordinary work continues to use automatic routing unless the user opts into this control.

## Select a route

1. Read the request together with the material it refers to. Identify the intended reader, the requested result, and the text or evidence available. A question about a paper can ask for an explanation, an assessment of its argument, or a paragraph for a literature review. The presence of a paper does not settle that choice.
2. Carry the user's modifiers across the entire response. Audience determines what the reader already knows. Depth determines how far to develop the explanation. Length determines how much space is available. Also retain source restrictions, voice, form, explicit techniques, exclusions, and the requested edit scope. Use the current request to resolve conflicts with general preferences. Preserve any earlier constraint the user still relies on.
3. Select a primary skill for each requested deliverable. Follow the choice table in the route directory. Resolve the exact leaf, such as **academic-methods**, rather than selecting every skill that belongs to academic writing. A direct factual answer can use Shared Writing alone. If the user requests only category guidance, select Help and finish after answering the question about the suite.
4. Add supporting skills only for work the primary skill needs or that the user specifically requests. A literature review can draw on source synthesis, a recommendation on decision comparison, and a notation explanation on a worked example. A mention of a topic in the source material does not activate a skill. If a user selects a single leaf, honor that selection. A local definition or one explanatory sentence rarely needs an additional leaf.
5. Read the selected instruction files and Shared Writing. If the host presents skills as separate packages, find each named sibling within Clear and Logical Writing and read it using its exact directory name. Carry the same source material, constraints, and decisions into each selected skill. Treat the result of the supporting skill as material for the primary deliverable. Do not recursively reclassify the same request.
6. Before delivery, verify that the answer performs the requested operation, in the requested form, on the correct source. If the user requests a talk track and slide copy, return both. If the user requests a memo supported by a comparison, integrate the comparison into the memo. State the selected routes only when the user asks to inspect them or when a material assumption about the route needs disclosure.

## Tables, charts, and figures

When the reader needs a visual or asks for one, use [Tables, Charts, and Figures](../visual-router/SKILL.md) to select the relevant form or combination. For a standalone table, chart, or diagram, the selected skill produces the deliverable. In a larger document, keep the document skill responsible for the whole piece and use the visual branch for its part. A supplied table may simply be a source for prose. A request to proofread a caption retains its original editing scope.

## Resolve competing cues

An explicit editing instruction governs existing prose. “Critique this abstract” selects critique; consult the abstract skill for evaluation criteria. A researcher submits the abstract sentence “The results shows that both sensors detected the leak” and asks, “Fix only the grammar.” The router selects [Grammar only](../revise-grammar/SKILL.md). The assistant returns “The results show that both sensors detected the leak.” Subject–verb agreement was the only grammatical error, so the assistant changes only *shows* to *show*. “Turn these notes into an abstract” requests a new artifact and selects the abstract skill. “Add this finding to the abstract and return the whole abstract” selects integration and preserves the original passage outside the change.

A named form often supplies the final shape while the verb identifies supporting work. Determine whether a comparison is about competing alternatives or evidence across sources. When a user asks for a status update, report developments the recipient needs now. When the reader must resume work, restore the last relevant decision and the next open task.

Use "Help" navigation when the user wants to understand these tools. Requests such as “help me understand recursion” and “help me draft an email” are requests for the underlying work. If the user requests help choosing and then asks for an example using the chosen skill, deliver both in that order.

Ask for clarification when competing interpretations change the result and the user has supplied too little to choose responsibly. If missing evidence prevents only one claim, identify that gap and complete the supported work. When an uncertain fact about a method, genre convention, software feature, or cited work would change the answer, consult the relevant primary source if the task allows research. Honor explicit requests to verify claims and any restriction to supplied readings. If the available evidence cannot settle the point, state the specific uncertainty rather than guessing. A source link in a skill supports an editorial technique; a substantive claim about the user's topic needs its own evidence.

The [routing examples](references/route-examples.md) show close cases, explicit exclusions, and requests for multiple outputs.

## AI writing examples

For requests to learn about formulaic AI prose, inspect writing artifacts, or understand suspected authorship cues, open [AI writing examples](../ai-writing-examples/SKILL.md). For a critique or revision, open an example only when a specific pattern bears on the requested edit. A grammar-only correction can go directly to Grammar Only. A critique of an argument can go directly to Critique Only. When someone asks whether AI wrote a text, consult its interpretation limits first.
