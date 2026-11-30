---
name: practical-reference
description: Use when organizing verified definitions, parameters, values, or options for quick lookup using the names and categories the reader has available.
---

# Reference

Use this skill when the reader needs to look up details repeatedly, compare available options on common attributes, or consult a compact description of an interface. Identify the source that defines the entries, the applicable version or scope, and the terms the reader is likely to search for. If a purported default or allowed value lacks support, distinguish the missing information from a defined empty value.

1. Choose an organizing key that matches the lookup task, such as parameter name, field, command, or condition. Keep the source's spelling, identifiers, units, and distinctions. For a product manual, match the grouping and labels of the interface or API where that helps the reader find an entry.
2. For each entry, explain its effect and the conditions that govern it. Use common columns for attributes the entries share. A short lookup request may need only a sentence; a large table should earn its columns.
3. Confirm that the values and examples agree with the source. Distinguish required, optional, and conditionally required fields when those differences affect use. Give a short usage example when it helps the reader recognize a value, boundary, or convention.

For example, suppose a supplied catalog specification says a book's title is required, while an edition number is optional and begins at one. A reference lists each field by name, gives its meaning, and records those constraints. If the specification says nothing about a default edition, identify the default as unspecified. An empty edition field need not mean a first edition.

### A reference guide can give two controls similar names and send readers to the wrong setting.

Suppose a product has two export settings. The guide would list `Export → CSV → Include headers` for adding column names to the first row of a CSV file. It would list `Export → PDF → Repeat headers` for repeating those names at the top of each PDF page.

The exact paths let readers find the control that produces the result they want.

Apply [Shared Writing](../shared-writing/SKILL.md). Use [Procedure](../practical-procedure/SKILL.md) to complete a task or [Concept and prerequisites](../explain-concept/SKILL.md) to develop an unfamiliar idea.

Guide: [Diátaxis, Reference](https://diataxis.fr/reference/).
