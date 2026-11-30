---
name: practical-procedure
description: Use when giving directions for completing a specific task in the user's environment, including prerequisites, decisions that change the steps, and an observable completion check.
---

# Procedure

Use this skill when the reader already has a target outcome and needs directions to reach it. Identify the starting state, destination, available materials, and any environment detail that changes the instructions. When version-specific behavior matters, check the documentation for the named version. A request for written directions authorizes an answer in chat; it does not itself authorize operating the user's computer.

1. State the goal in terms the reader can verify. Put essential prerequisites immediately before the action that needs them. Respect any constraints the user has already given.
2. Present actions in executable order and name the object of each action. Include a decision point when it changes the path. When an operation could overwrite existing work, make its effect clear in the step where the reader would choose it.
3. Describe an observable success condition. Add a targeted recovery step when a common mistaken result would look plausible. If a consequential detail is unknown, use conditional wording or ask for that detail before directing the action.

For example, to sort a spreadsheet of transactions from earliest to latest, select the entire transaction table so each amount stays with its date. Mark the first row as headers if it contains column names. Sort by the transaction-date column in ascending order. Confirm that the earliest date is at the top and that a known transaction still shows its original amount. If dates appear in alphabetical order, inspect whether the cells contain text before sorting again.

Apply [Shared Writing](../shared-writing/SKILL.md). Use [Tutorial](../practical-tutorial/SKILL.md) if the main goal is learning a transferable technique.

Guide: [Diátaxis, How-to guides](https://diataxis.fr/how-to-guides/).
