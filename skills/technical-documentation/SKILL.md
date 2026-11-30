---
name: technical-documentation
description: "Use when the user wants documentation for a system, interface, or workflow and the document must be organized around the reader's task."
---

# Technical documentation

Use [Shared Writing](../shared-writing/SKILL.md). Establish the audience, the system or version covered, and what the reader should be able to do after consulting the document. Honor a stated documentation convention or existing page structure. If a release or interface changed, confirm the behavior from the supplied source or authoritative documentation before giving commands or describing defaults.

1. Choose the form from the reader's goal. For completing a known task, use [Procedure](../practical-procedure/SKILL.md). For guided learning, use [Tutorial](../practical-tutorial/SKILL.md). For looking up fields, parameters, and return values, use [Reference](../practical-reference/SKILL.md). For a definition, use [Concept and prerequisites](../explain-concept/SKILL.md). For how a system produces an outcome, use [Mechanism](../explain-mechanism/SKILL.md). For why a team selected a design, use [Design rationale](../technical-rationale/SKILL.md).
2. State the scope and any prerequisites that affect the instructions. Place commands at the point where they are needed and give an observable outcome when the reader must verify progress. Keep names, paths, argument spelling, and example values consistent with the evidence. Describe the supported version as the reader encounters it. If the current importer accepts CSV and JSON, name both formats. In release notes or a migration guide, identify when JSON support was added if that change matters.
3. When the user asks for a multi-purpose guide, separate its sections by reader task and link the related explanations at the relevant point. A narrow question needs only its matching form.

For example, a request for an export guide can mean instructions for saving a report or a reference listing valid formats. “I need to export last month's results” calls for the procedure. “Which export options support timestamps?” calls for a reference.

Check that each command is supported, each prerequisite appears before use, and readers can find the requested information without reading unrelated sections.

### A manual can explain why a feature exists when the reader needs to know what it does.

Suppose version 2 of an upload service retries a failed upload up to twice. A user asks how many attempts the service makes. The reference should answer, “Version 2 makes up to three attempts per upload, including the initial attempt.” If the user instead asks why the team added retries, the writer should consult the design record.

The manual establishes the behavior, while the design record supplies the team’s reason for choosing it.

Editorial reference: [Daniele Procida, Diátaxis](https://www.diataxis.fr/).

