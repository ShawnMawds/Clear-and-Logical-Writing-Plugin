---
name: explain-concept
description: Use when defining a technical concept and supplying the prerequisite knowledge a particular reader needs to understand and use the definition.
---

# Concept and prerequisites

Use this skill when the reader is new to a concept, has gaps in their prior study, or needs a term defined before applying it. Start from the user's stated background, the passage they are reading, and the purpose of the explanation. An experienced programmer can know arrays well and still be unfamiliar with a mathematical term. Infer familiarity from the present task and the reader's own statements.

1. Name the concept and the problem it helps the reader describe or solve. Introduce it in ordinary language before abbreviating it.
2. Identify the smallest prerequisite on which the next sentence depends. Explain it where the dependency arises. When the source gives a specialized definition, identify that source's use and preserve its scope.
3. Connect the definition to an observation or decision the reader could recognize. Use the same name throughout. If two established meanings would change the answer, state which meaning the surrounding passage supports or ask for that passage.
4. End when the user can interpret the term in the original situation. Read the answer in order and repair any definition that quietly relies on a second undefined term.

For example, a learner asking about a queue needs to understand arrival order. A queue stores items in the order they arrive and removes the earliest waiting item first. If jobs A and B arrive in that order, removing one job returns A. This behavior explains why queues are useful when requests should be served in arrival order. An explanation of memory allocation can wait for a question about implementation.

Apply [Shared Writing](../shared-writing/SKILL.md). Use [Mechanism](../explain-mechanism/SKILL.md) if the user asks how an implementation produces the behavior.

Guide: [Google Technical Writing, Audience](https://developers.google.com/tech-writing/one/audience).
