---
name: technical-specification
description: "Use when the deliverable must define observable required behavior, its scope, and the conditions a reviewer can use to assess it."
---

# Technical specification

Use [Shared Writing](../shared-writing/SKILL.md). Identify the system or component, authorized requirements, applicable terms, interfaces, and known acceptance conditions. Honor the project's existing identifiers and wording conventions. Keep unresolved decisions visible so an example or editorial improvement cannot silently become a requirement.

1. Identify the responsible component and the obligation established by the source. For event-driven behavior, give the event, relevant starting state, and inputs. For a standing constraint, give the property, scope, limit, and unit when applicable.
2. Write one independently assessable obligation per statement where practical. Use the project's language for mandatory behavior, preference, or permission. State the condition and expected observable result. Preserve material exceptions, failure cases, and units. Keep identifiers stable when changing an existing document.
3. Separate the behavior from its rationale, suggested implementation, and test illustration. If a threshold or engineering choice is missing, identify the open decision or offer clearly identified candidate wording if the user asked for proposals.

Suppose the brief requires cancellation requests to remove queued jobs. A corresponding requirement is “When the queue service receives a cancellation request for a job that is still queued, it shall remove that job from the queue.” A service that rejects every request and leaves the job queued violates the requirement. The brief supplies no obligation for running jobs or removal deadline. A separate requirement that limits a module’s mass to 2 kg can be checked by weighing the module.

Trace each obligation and exception to the parent need or source passage.

Compare what the brief requires with what the draft requires in the same situation. Remove any condition the draft introduces that would let the system skip a required action or require it to act beyond the agreed scope. If the brief leaves a case undecided and the answer affects implementation, identify the decision that remains open. For a limit that always applies, state how a reviewer can verify it.

Try to identify an implementation that could satisfy the wording while defeating the stated purpose. If one exists, repair the wording or identify the unresolved decision. Preserve the user's requested schema when writing a structured specification.

Editorial reference: [NASA Systems Engineering Handbook, Appendix C, How to Write a Good Requirement](https://www.nasa.gov/reference/system-engineering-handbook-appendix/).

