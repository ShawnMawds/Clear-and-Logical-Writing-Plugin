---
name: explain-justification
description: Use when the reader needs a verifiable rationale, mathematical derivation, proof, or argument from stated premises to the requested conclusion.
---

# Chain of thought

Use this skill when the reader wants to understand why a conclusion follows, verify a proof, or inspect a multistep argument. Give the reader the justification they can check directly. First identify the claim, the information the user permits as evidence, and the strength of conclusion those premises can support.

1. State the exact claim, including any condition that changes its truth. Introduce unfamiliar definitions and symbols before the first deduction that uses them.
2. Develop the argument in dependency order. For each non-obvious transition, name the property, relation, or item of evidence that licenses it. A reader should be able to point to what supports the transition.
3. Match the conclusion to the argument. A proof of a universal claim must cover every admissible case. One valid counterexample refutes the claim. For empirical evidence, distinguish the observed pattern from the proposed explanation. Identify a missing premise when it prevents a conclusion.
4. Check calculations, directions of implications, units, and quantifiers where relevant. Stop once the stated claim has been established to the requested standard. Provide a concise rationale if the user asks to skip a formal proof.

For example, to establish that every multiple of six is even, let n be a multiple of six. By definition, n = 6k for an integer k. Since 6k = 2(3k) and 3k is an integer, n has the form required by the definition of an even integer. One numerical example could illustrate the proof, while the arbitrary integer k makes the argument general.

Apply [Shared Writing](../shared-writing/SKILL.md). Add [Formal notation](../explain-notation/SKILL.md) or a [Worked example](../explain-example/SKILL.md) at the user's requested depth.

### Passing several tests can be mistaken for proof that a claim holds for every input.

A developer claims that sorting a list always changes its order. Sorting `[3, 1]` produces `[1, 3]`, but sorting `[1, 2]` leaves it unchanged.

The second input is a valid list, so its unchanged order is enough to refute *always*.

For writing a proof the reader can verify, see the [Stanford CS103 Proofwriting Checklist](https://web.stanford.edu/class/cs103/proofwriting_checklist). For the relation between grounds, assumptions, and claims in an argument, see [Purdue OWL on Toulmin argument](https://owl.purdue.edu/owl/general_writing/academic_writing/historical_perspectives_on_argumentation/toulmin_argument.html). [Wei et al.](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html) evaluated prompting and model benchmark performance. Their study did not measure readers’ understanding of a proof.
