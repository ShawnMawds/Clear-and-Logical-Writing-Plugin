---
name: explain-example
description: Use when carrying one concrete case through a concept, calculation, or procedure and connecting each material step to the rule being illustrated.
---

# Worked example

Use this skill when the user wants to see a rule applied, requests a walkthrough, or gives values that make an abstraction easier to understand. Follow a supplied example wherever it fits the question. If you construct an example, introduce it as an illustration and choose values that expose the decision the learner needs to see.

1. Identify the learning target. Name the starting conditions and distinguish supplied values from illustrative choices. Include units if two quantities would otherwise be confused.
2. Apply the same rule to the same case throughout. Show the intermediate value or state at each point where the next step depends on it. Pair the action with a brief explanation of why the rule permits it.
3. Interpret the outcome in terms of the original question. Explain which feature of the case mattered. If the user asks whether the result generalizes, give the applicable conditions or call on [Chain of thought](../explain-justification/SKILL.md).
4. Recompute the result and check that the example still works under the definitions you introduced. Keep optional branches out of the way unless the user wants a comparison.

For example, suppose a sorted list contains 2, 5, 8, 12, 16, 23, and 38. To search for 16, compare it with the middle value, 12. All entries through 12 are too small, leaving 16, 23, and 38. Their middle value, 23, is too large, leaving 16. The final comparison finds the target. Each reduction relied on the ordering of the remaining list.

Apply [Shared Writing](../shared-writing/SKILL.md). Select [Tutorial](../practical-tutorial/SKILL.md) when the learner should perform an exercise and inspect the results themselves.

Guide: [Institute of Education Sciences, Organizing Instruction and Study to Improve Student Learning](https://ies.ed.gov/ncee/wwc/Docs/PracticeGuide/20072004.pdf).
