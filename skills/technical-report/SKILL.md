---
name: technical-report
description: "Use when a technical audience needs a documented investigation that connects a question, method, evidence, limitations, and findings to a practical purpose."
---

# Technical report

Use [Shared Writing](../shared-writing/SKILL.md). Establish the intended reader, the question investigated, the evidence available, and any required report structure. Distinguish observations from the team's explanations. Use the requested reporting standard or template where provided.

1. Open with the principal finding and its practical consequence when the evidence supports one. For incomplete work, report the current state of the investigation and the information still needed. For a full report, draft a standalone summary once the findings are settled. Include the question, decisive finding, and any qualification or recommendation that changes what the reader should do.
2. Describe the scope, setup, and method in enough detail for the intended reader to assess the findings. State test conditions or assumptions that make a comparison meaningful. Group results by the question they answer and identify the reference case for any comparison. Label figures and tables, refer to each where it supports the findings, and credit borrowed figures and data.
3. Interpret results within the tested conditions. Connect each implication or recommendation to the evidence and mark unresolved alternatives. Put supporting traces, procedures, or raw observations in the most useful location for the requested length.

For example, a performance report might find that the revised parser completed one supplied input faster than the prior version. Identify the versions, input, measurement, and test conditions when known. A single input supports a statement about that run. A broader performance claim would require data from a workload relevant to the intended use.

Check that a returning reader can locate the main finding, identify its source, and determine where it applies. Preserve a missing measurement as a gap instead of fabricating a value to complete a table.

### A report summary can call a test successful without giving readers enough evidence to act.

In this hypothetical report summary, the operations team writes, “The operations team tested whether two parsers could import a 100,000-row file within the 45-second nightly limit. On the same machine and file, parser v1 took 62 seconds and v2 took 38 seconds. Each ran once. The team recommends testing additional nightly files before switching to v2.”

A manager reading only the summary can see which parser met the limit and why one run leaves the production decision open.

Editorial reference: [University of Melbourne Academic Skills, Technical reports](https://students.unimelb.edu.au/academic-skills/reading-writing-and-referencing/reports/technical-report-writing).

