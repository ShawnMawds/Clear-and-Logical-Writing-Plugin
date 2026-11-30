# Research and evidence tables

These four layouts serve different purposes. The first illustrates a request to compare research questions. The remaining studies and results are invented for practice.

## Research question and method crosswalk

A researcher wants the questions from two drafts side by side with the method used for each. Suppose the researcher describes RQ1 and RQ2 as manuscript questions about factuality and RQ3 as a proposed revision about authorship. Only the descriptions are available for this example.

| Question | Focus, paraphrased | Classifier involved | Wording status |
|---|---|---|---|
| RQ1 | Identify the false texts the model misses. | Factuality | Manuscript question |
| RQ2 | Examine which language and editing characteristics are associated with those errors. | Factuality | Manuscript question |
| RQ3 | Assess how reliably the model distinguishes human-written from machine-generated text. | Authorship | Proposed revision |

If the assignment calls for the exact research questions, retrieve them from the supplied documents and put the quotations in the question column. Preserve the identifier separately. Credit the introduction for manuscript wording and identify the user's revision where it appears. If the revision's exact wording is unavailable, report that limitation or use an expressly labeled paraphrase when the request permits one. The reader can see the classifier and the purpose together, so an opening paragraph that describes the same three rows can be removed.

## Study characteristics and evidence extraction

Suppose a literature review examines what developers contribute during specification writing. Two reports collect different kinds of evidence.

| Study | Participants or material | Collection method | Finding the study can support |
|---|---|---|---|
| Study A | 12 developers | Researchers interviewed participants after a release. | Eight interviewees recalled clarifying at least one requirement. |
| Study B | 20 repositories | Researchers inspected dated specification edits. | Nine repositories contained an edit that added an acceptance criterion. |

Retain the unit of observation with the sample size and the finding. Eight interviewees and nine repositories are different units, and recollections and dated edits measure different events. Summing the two counts would create a total whose meaning the reader could not recover. If several papers report the same study, assign a stable study identifier before counting independent studies. When reporting a synthesis by outcome, show which studies contribute to each result. Cochrane's publication-specific guidance illustrates how population, comparison and outcome shape the interpretation of a findings table. [Cochrane Handbook, reporting a review](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-iii)

## Claim-to-source or evidence matrix

A researcher asks which sources can establish whether a team adopted a review checkpoint. The available records are an approved procedure and a sample of completed reviews.

| Claim under review | Available evidence | What the evidence establishes |
|---|---|---|
| The team required review before release. | Approved procedure, §4, in force during April. | The procedure required a review. |
| The team used the checkpoint in April. | Review logs from 6 of 10 April releases. | Reviewers signed off on six releases. Records for the other four were unavailable. |

Use a source locator precise enough for someone to check the claim. Separate the source's content from the interpretation the writer draws. Treat absent evidence as an open point when the records are incomplete. A requirement states what the team was expected to do, and the logs establish which actions the sample documents.

## Estimates and uncertainty

Suppose a trial compares two review procedures on two tasks. The study reports estimated differences in completion time and their 95% confidence intervals. It defines each difference as the mean time with the new procedure minus the mean time with the old one.

| Review task | Estimated difference (minutes) | 95% confidence interval (minutes) |
|---|---:|---|
| Find missing steps | −3 | −5 to −1 |
| Check terminology | −1 | −4 to +2 |

A negative difference means the new procedure was faster. The second interval spans both faster and slower performance, so a claim that the new procedure improved terminology checking would exceed the reported evidence. Keep each interval beside its estimate and name the interval type and level. When authors report several models, identify the outcome, comparator and adjustments that differ. If the study supplies no interval, the writer can identify that omission when it affects interpretation. An interval from another outcome cannot fill the gap. [Cochrane Handbook, summary-of-findings tables](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-14)
