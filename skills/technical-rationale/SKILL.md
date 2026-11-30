---
name: technical-rationale
description: "Use when an engineering reader needs to recover why a design decision was proposed or adopted, the conditions that shaped it, and its consequences."
---

# Design rationale

Use [Shared Writing](../shared-writing/SKILL.md). Identify the decision and its recorded status. If the material describes only a proposal, label it accordingly. Preserve names, dates, or references when they establish the history. Attribute a reason to the team only when the source records that reason.

1. Describe the conditions that made a choice necessary. State the existing behavior or constraint whose effect the reader needs to understand.
2. Name the chosen approach and explain how it meets the deciding constraint. If the record contains competing options, explain the relevant tradeoff. When the user wants a new choice among options, use [Recommendation](../decision-recommend/SKILL.md) as supporting guidance.
3. State the consequences, including added work, limitations, or circumstances under which the decision might need review. If reconstructing the record leaves a gap, distinguish a plausible interpretation from a recorded motive. If a later decision replaced the original, retain the original rationale, mark the decision superseded, and point to the replacement. Name the decision that governs current work.

For example, suppose meeting notes record that an application adopted an embedded database because staff must submit forms while offline. Explain how local storage enables submission and what synchronizing after reconnection requires. If the minutes do not discuss licensing, leave licensing out of the historical explanation even if it might also favor the design.

Read the rationale as an engineer returning six months later. Check that the reader can identify the chosen approach, recover the reason from the record, and understand which change in operating conditions could make reconsideration appropriate.

### A design record can make an obsolete decision look like current policy.

Suppose Decision 04 scheduled weekly exports because Accounting reconciled transactions every Friday. When Accounting moved to daily reconciliation, Decision 09 introduced nightly exports. Add this wording to the old record: “Decision 09 superseded Decision 04 when Accounting began reconciling daily. Nightly exports are now required.”

An operator can tell which schedule applies tonight, and a maintainer can still recover why the team originally chose weekly exports.

Editorial reference: [Michael Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

