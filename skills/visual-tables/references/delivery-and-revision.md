# Delivering and revising a table

Read the section for the requested medium. A student submitting a manuscript, an analyst sorting a workbook, and a reader looking up a value on a phone need different layouts, even when they use the same source data.

## Chat and Markdown

Give each column a single, meaningful header. GitHub-flavored Markdown uses one header row followed by a delimiter row. Leave a blank line before the table. Use right alignment for comparable figures when the renderer supports it. Escape a literal pipe inside a cell so it cannot open a new column. A nearby heading can identify the table when the enclosing section or the user's question does not already give it a name. [GitHub Docs on Markdown tables](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables)

On a narrow screen, preserve the shared attributes that readers need side by side. A long list of caveats can sit underneath the table with row labels. If the same measurement appears under many periods, moving the periods into rows can save width. When two distinct tasks make a single table very wide, split at the task boundary and retain the row identifiers in both parts. A reader comparing two specific columns should still be able to see them together.

### A grouped heading loses its meaning when copied into chat.

Suppose two teams recorded how long document reviews took. The source spreadsheet puts the names April and May in merged cells above two pairs of columns. Copying only the lower header produces this partial table.

| Team | Reviews | Median time (min) | Reviews | Median time (min) |
| --- | ---: | ---: | ---: | ---: |
| North | 10 | 18 | 12 | 15 |
| South | 8 | 20 | 11 | 17 |

If the reader wants to look up a team's results by month on a phone, give each team-month a row.

| Team | Month | Reviews | Median time (min) |
| --- | --- | ---: | ---: |
| North | April | 10 | 18 |
| North | May | 12 | 15 |
| South | April | 8 | 20 |
| South | May | 11 | 17 |

If the reader asked only to compare median times across months, keep one row per team and put April and May medians in adjacent columns. Obtain permission before removing the review counts from a revision that must preserve all data. In the lookup version, every value retains its team, month, measure, and applicable unit even when a row is copied.

## Manuscripts, reports, and source attribution

Follow the target publication's requirements for table numbers, titles, references, borders, and notes. APA, for example, places the table number and title above the body, uses notes below when needed, and refers to tables in the text. An ordinary chat lookup can begin with the table. In a manuscript, the shortest useful reference may identify the comparison a table supports. A paragraph that walks through every row adds little when the reader can make the same lookup directly. [APA Style on table setup](https://apastyle.apa.org/style-grammar-guidelines/tables-figures/tables) · [Australian Government Style Manual on tables](https://www.stylemanual.gov.au/structuring-content/tables)

Match the scope of each citation to the claim it supports. One note can cover a table compiled from one source. If the author revised a row or combined material from several sources, identify each contribution where it applies. Attribute reproduced, adapted, and newly calculated material as the venue requires. Preserve qualifications, quoted wording, and the distinction between definitions and results.

### A citation in a deleted introduction may cover only part of the table.

Suppose a student asks for the three research questions side by side. The first two descriptions summarize a manuscript, and the third summarizes the student's revision. The draft table already identifies which classifier each question uses. A paragraph before it repeats all three assignments and ends with a manuscript link.

| Research question | Classifier | What the analysis examines | Basis for the description |
| --- | --- | --- | --- |
| RQ1 | Factuality classifier | Which false texts the classifier misses | Manuscript introduction |
| RQ2 | Factuality classifier | Which language and editing features occur with those errors | Manuscript introduction |
| RQ3 | Authorship classifier | How well the classifier distinguishes human and machine writing | Student's revised question |

In an answer based on these sources, attach the supplied manuscript link to the source label or to one note expressly covering RQ1 and RQ2. If the table has no other need for a source column, a single note can distinguish the manuscript questions from the student's revision. The descriptions above are illustrative paraphrases. If the user asks for exact questions, reproduce the verified wording and label the revision. The manuscript attribution survives deletion of the repeated paragraph, and the reader can tell who supplied RQ3.

## Editable spreadsheets

Use a single header row with unique field names. Give each record a stable identifier when users will sort, join, or refer to individual records. Repeat a group label in each row when that label must remain attached after sorting. Keep column types consistent. Dates should sort as dates, numbers should support arithmetic, and identifiers with meaningful leading zeros should survive a round trip as text. Use number formatting to display units and precision while retaining the underlying measurements. Separate a missing-data reason from a numeric value when people need to calculate with the column.

Keep merged headers, blank separator rows, and handwritten totals outside a data range that users need to filter. If the reader needs a printable summary as well, derive the summary from the same records. Check that any proposed second view serves the request. A screenshot cannot stand in for an editable table when the user needs to sort or recalculate. [Microsoft's guidance on accessible Excel tables](https://support.microsoft.com/en-us/accessibility/excel/accessibility-best-practices-with-excel-spreadsheets)

### A rounded display can conceal the difference between an observation and an unrun test.

Suppose a lab records two transfer times, 0.84 and 0.92 seconds, and cancels a third trial. The presentation sheet displays whole seconds and uses red fill to mark the cancelled row's placeholder zero. A reader who copies the values sees 1, 1, and 0. An analyst who includes the zero in a mean reports a duration for a trial the lab never ran.

| Trial ID | Transfer time (s) | Trial status |
| --- | ---: | --- |
| 001 | 0.84 | Completed |
| 002 | 0.92 | Completed |
| 003 |  | Cancelled before measurement |

In the editable data, trial 003 has an empty numeric field and a status explaining why. In the reader-facing table, write “Not measured” if needed to make an empty field understandable in the output format. Compute the mean from the two observed durations, giving 0.88 seconds. Apply a different display precision only when the comparison or venue calls for it. The separate status field preserves the reason for the missing value after sorting, filtering, printing in grayscale, or calculating the mean.

## HTML and small screens

Use a native data table for a grid whose row and column relationships carry meaning. A caption identifies the table. Mark up header cells and data cells so a reader navigating cell by cell can recover what each value describes. Simple tables can use column and row headers with the appropriate scope. Group headers can use row or column groups. When a cell requires several headers that cannot be associated reliably by position, give those headers unique identifiers and associate each data cell with the relevant identifiers. Consider simplifying the layout before building a multilevel header. [W3C table tutorial](https://www.w3.org/WAI/tutorials/tables/) · [W3C examples of multilevel headers](https://www.w3.org/WAI/tutorials/tables/multi-level/)

Check the table at narrow widths and with enlarged text. Allow individual text cells to wrap. If readers must see both dimensions and the table still needs horizontal scrolling, contain the scrolling within the table region so the rest of the page reflows. If an alternative small-screen view turns rows into cards, retain each field label and verify that the intended comparison remains practical. Color can reinforce a written status or value. It cannot carry the only indication that a cell is overdue, missing, or exceptional. [W3C guidance on reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow) · [Australian Government Style Manual on tables](https://www.stylemanual.gov.au/structuring-content/tables)

## Word and PDF

Build an editable Word table when the recipient will revise cells, add rows, or update captions. Use the document's table and caption features. Set header rows to repeat when a table flows across pages. An automatic page break allows Word to repeat the designated headers. A manual page break inside the table interrupts that behavior. Inspect the second page of a long table at its intended page size. Readers should see the column labels and units again, and each row label should remain next to the values it describes. [Microsoft Support on repeating Word table headers](https://support.microsoft.com/en-us/word/repeat-table-header-on-subsequent-pages)

For a PDF deliverable, export the authored document with structural tags enabled when supported. Inspect the exported pages for clipped columns, broken links, missing notes, or a title stranded on the previous page. Also inspect the table tags, header associations, and reading order when tooling permits. An image of the table may look correct while losing navigation by row or column. Report which checks were possible if the user requests accessibility verification. [Microsoft Support on tagged PDF export](https://support.microsoft.com/en-us/accessibility/office-accessibility/create-accessible-pdfs) · [Adobe on verifying PDF accessibility](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html)

## Scope of a revision

For a prose-only edit, compare the sentences on either side of the table with its title, headers, cells, notes, and accessible description. Remove a sentence if deleting it costs the reader no needed context or interpretation. If it provides a unique qualification or source, retain that information within the permitted edit. If the prose conflicts with a cell, flag the discrepancy and identify the conflicting values. A request to correct prose alone leaves the choice of the authoritative value with the user.

For a formatting-only edit, compare labels, numbers, signs, units, order where meaningful, source notes, missing-value meanings, and links before and after. Moving a unit from every cell to its column header can preserve meaning. Changing minutes to seconds, rounding a reported result, or regrouping source categories changes what is reported and needs support from the request and source. Preview the result in the requested medium when possible.
