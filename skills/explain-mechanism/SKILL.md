---
name: explain-mechanism
description: Use when tracing how a process works by connecting its starting state, actions, state changes, and observable outcome.
---

# Mechanism

Use this skill for a reader who wants to understand how a process produces an outcome. Identify the process, the starting conditions, and the level of detail the reader requested. When explaining a particular implementation, use the supplied code or specification to establish its behavior. If the implementation is unknown, describe the general mechanism and identify which details depend on the implementation.

1. Establish the smallest useful picture of the initial state. Introduce each component by the job it performs in this process.
2. Follow the event that starts the process. At each important transition, name the component that acts, what it reads or changes, and how the change makes the next event possible. If the operations can overlap or occur in either order, specify the dependency they do share.
3. Carry the same input or object through the account. Explain a branch by naming the condition that chooses it. Close the explanation with the state or output the reader would observe.
4. Re-read every causal verb. Attribute an effect to a mechanism only when the stated facts explain how it happens.

For example, consider a print queue with one printer. Ava submits a job while the printer is busy. The spooler stores the job and records its position among the waiting jobs. Once the printer becomes available and Ava's job reaches the front, the spooler sends it to the printer. The sequence identifies which component can accept the job while the printer is occupied.

Apply [Shared Writing](../shared-writing/SKILL.md). Select [Procedure](../practical-procedure/SKILL.md) for directions the user should perform, or [Chain of thought](../explain-justification/SKILL.md) for a justification of a claim.

Guide: [Diátaxis, Explanation](https://diataxis.fr/explanation/).
