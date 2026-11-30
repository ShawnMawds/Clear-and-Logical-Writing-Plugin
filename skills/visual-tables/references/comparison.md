# Comparison and reference tables

The four examples use hypothetical records. Use the actual source's wording, version and units in a user's table.

## Side-by-side comparison

Suppose a team needs storage for files it will keep throughout the year. Its two fixed-price plans have different capacities and billing periods. The team requests a comparison at the quoted prices.

| Storage plan | Capacity (GB) | Quoted price (USD) | Cost for 12 months (USD) |
|---|---:|---|---:|
| Archive | 500 | 48 per year | 48 |
| Working | 1,000 | 6 per month | 72 |

Put directly comparable measures in the same column. “48” and “6” under a single *Price* heading would suggest that the second plan costs less. Twelve monthly payments of $6 total $72. The annual figure allows a direct comparison, and the quoted price tells the reader when payment is due. A preference between the plans requires a capacity requirement or another decision criterion. When readers compare only a few products across many attributes, put attributes in rows if that makes adjacent values easier to scan.

## Dictionary or schema reference

An export format defines three fields, including an optional score. A developer needs to read the exported values correctly.

| Field in export | Type and range | Meaning |
|---|---|---|
| `document_id` | Text | Identifies a single document across exports. |
| `review_score` | Integer from 0 to 4, or null | A reviewer assigned 0–4 points. Null means no score was recorded. |
| `reviewed_on` | Date, or null | Records the calendar date of review when available. |

Use exact field names so a reader can search the source. Define the value's meaning and conditions of use. An invented default of zero would merge unscored documents with documents that received the lowest possible score. A glossary follows the same lookup pattern, usually replacing the type column with the context in which a term has its stated meaning.

## Ranked list or rubric

A support lead wants to rank three queues by median wait. Lower wait earns the better rank. The supplied records cover completed tickets in the same week using the same time definition.

| Rank by median wait | Queue | Completed tickets | Median wait (minutes) |
|---:|---|---:|---:|
| 1 | Returns | 40 | 8 |
| 2 (tie) | Accounts | 30 | 12 |
| 2 (tie) | Orders | 70 | 12 |

State the metric, its direction and the period. Show tied ranks when the underlying data support a tie. If values are displayed at reduced precision, check whether the underlying figures differ before announcing a tie. For tiers such as *good* or *excellent*, name who set the thresholds and how boundary values are assigned. When a user supplies the bands, use those bands. If color signifies a tier, include a text label or other accessible indicator.

## Version or change comparison

An editor holds two approved versions of a contributor guide. A reviewer asks which meeting commitments changed between them.

| Commitment | Guide v1.0 | Guide v1.1 |
|---|---|---|
| Draft due date | Friday at noon | Thursday at noon |
| Response deadline | Within 3 working days | Within 3 working days |
| Invitation owner | No owner named | Project coordinator |

If the reader asks only for changes, omit the unchanged response deadline. If they ask for a complete comparison, keeping it shows that the editor checked it. Preserve exact identifiers and attach the corresponding document link to each version heading when available. “No owner named” says what the earlier document contains; it does not establish who performed the job. For many versions, use dated change records with one row per change instead of adding a column for every revision.

The Australian Government's guide covers ordering, attribution and distinguishing information in headings, cells, and notes. [Australian Government Style Manual on tables](https://www.stylemanual.gov.au/structuring-content/tables)
