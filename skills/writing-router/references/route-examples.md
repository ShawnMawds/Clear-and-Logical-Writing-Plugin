# Expected routes

These examples define how to resolve nearby intents. The descriptions apply when the source and user constraints support the requested work. Shared Writing applies to every result, including Help.

| Request | Primary skill | Support and delivery |
|---|---|---|
| “Help me choose between a tutorial and a reference.” | writing-help | Open Practical Instructions help, explain how learning by doing differs from lookup, and let the user choose. |
| “Help me write a lookup guide for the command options.” | practical-reference | Provide the supplied options, meanings, values, and examples by common fields. A help verb in the request does not make this a suite tour. |
| “Explain why binary search can discard half the list. Use a single example and skip the proof.” | explain-mechanism | Add explain-example. Establish sorted order, show how the middle value bounds one half, and use one concrete search. A formal proof was expressly excluded. |
| “Use chain of thought to show why every multiple of six is even.” | explain-justification | Give a checkable short derivation with definitions. An arbitrary multiple has the form 6k for integer k. Since 6k = 2(3k) and 3k is an integer, the number is even. |
| “Explain what this formula means. I know the algebra.” | explain-notation | Name the quantity, define its symbols and terms, and explain what it says. Skip elementary algebra unless one step is necessary to interpret the expression. |
| “Compare the findings of these papers for related work.” | academic-literature-review | Add synthesize-sources. If sources conflict, consult analyze-disagreement on that passage. The result is scholarly prose organized by the comparison. |
| “Which of these evidence collection methods should we adopt?” | decision-recommend | Apply the stated criteria and the constraints of the user's study. Weigh uncertainty before recommending a method. |
| “Only fix grammar in this abstract.” | revise-grammar | Work from the original and preserve claims, figures, and vocabulary. The abstract's genre cannot authorize structural edits. |
| “Critique the argument in this abstract. I want to rewrite it myself.” | revise-critique | Consult academic-abstract for genre criteria. Locate the inferential gap, explain its effect, and return critique only. |
| “Update the complete card with the definition above.” | revise-integrate | Identify the target and insertion point. Return the whole updated card. Preserve unrelated sections and formatting. |
| “What did we decide, and what should I pick up first?” | handoff-resume | Anchor the answer to the last supported decision and name the first open action. Distinguish a proposed decision from an agreement. |
| “Give my advisor a 100-word handoff on the study.” | handoff-recipient | Apply the advisor audience and word count. A handoff brief can stand on its own. Write an email only if requested. |
| “Give me slide text and speaker notes for these findings.” | presentation-slides and presentation-notes | Produce two linked outputs. Keep the claim and visible evidence on the slide; use the notes for interpretation and transitions. |
| “Use only this rubric and the excerpt to review my case analysis.” | revise-critique | Evaluate the existing case against the provided criteria. Do not import substantive requirements from a general genre guide. |
| “Define latency in one sentence.” | shared-writing | Answer directly at the requested length. A clear definition needs no tour of the technical explanation skills. |

## AI examples

“Show me a sentence that exaggerates a study’s impact.” Use AI writing examples → Claims and sourcing with an original example. “Critique this paragraph; leave the wording to me.” Use Critique only and consult a pattern leaf if it helps explain the defect. “Does the dash prove AI use?” Use AI writing examples → False positives and historical indicators. A punctuation choice alone does not establish authorship.

## Requests for control over selection

| User request | Expected behavior |
|---|---|
| “Show me all the explanation techniques.” | Open Help at Technical Explanation. |
| “I need to explain a formula to a beginner. Which skills would fit?” | Use Suggest. Recommend the relevant explanation skills and give the user the choice before explaining the formula. |
| “Suggest a clearer heading for this paragraph.” | Produce a heading using ordinary writing or revision routing. |
| “Would a worked example help?” during selection | Explain what the example would contribute in this task. Leave the choice open. |
| “Use Formal notation only, and keep it to one paragraph.” | Apply the selected skill to the pending task with the user's length limit. |
| “I prefer the first option, but wait until I send my notes.” | Retain the choice, wait for the notes, and honor the timing request. |
| “Pick the skills and write the email now.” | Select the pertinent skills and draft in the same response. |
