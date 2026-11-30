# Numerical tables

All seven examples use hypothetical data. Use the units, period and definitions from the user's sources.

## Frequency distribution

A team measured how long 20 completed file imports took. The reader needs the number and share in each duration band.

| Import duration (seconds) | Imports | Share of 20 imports |
|---|---:|---:|
| Under 10 | 5 | 25% |
| 10 to under 20 | 9 | 45% |
| 20 or more | 6 | 30% |
| Total | 20 | 100% |

Specify which group receives a boundary value. A 20-second import belongs to the last row. Labels “10–20” and “20–30” would both appear to include it. If a survey accepts several answers per person, state that respondents could select several options; category percentages can then exceed 100% in total. A total labeled *respondents* should count distinct people. [CDC, Presenting Surveillance Data](https://stacks.cdc.gov/view/cdc/24781/cdc_24781_DS1.pdf)

## Cross-tabulation or confusion matrix

A team has reference labels for 100 texts and predictions from a factuality classifier. Each text received exactly one reference label and one prediction.

| Reference label | Predicted false | Predicted true | Total texts |
|---|---:|---:|---:|
| False | 24 | 6 | 30 |
| True | 7 | 63 | 70 |
| Total texts | 31 | 69 | 100 |

Name both axes. Six is the number of false texts predicted true. For a question about the share of false texts missed, six belongs over the 30 reference-false texts, giving 20%. For a question about the share of predicted-true texts that were false, the same six belongs over 69, giving about 8.7%. If a table displays percentages, the heading or note should say which direction supplies the denominator. [CDC, Principles and Practice of Public Health Surveillance](https://stacks.cdc.gov/view/cdc/92193/cdc_92193_DS1.pdf)

## Combined counts and rates

Two teams inspected disjoint sets of submissions under the same definition of a defect. The reader requests each team's defect rate and the combined rate.

| Review team | Submissions inspected | Submissions with a defect | Share with a defect |
|---|---:|---:|---:|
| North | 10 | 2 | 20% |
| South | 90 | 9 | 10% |
| Combined | 100 | 11 | 11% |

Compute the combined rate from the totals: 11 of 100 submissions had defects. Averaging 20% and 10% would give the two teams equal weight and yield 15%, even though South inspected nine times as many submissions. Before combining counts, check for duplicate records and overlapping groups. If the source reports a weighted survey estimate or another model-based measure, use its stated weighting method. Round after calculating; a note can explain small discrepancies between displayed values and totals. [Ofqual rounding policy, worked reporting conventions](https://www.gov.uk/government/publications/ofquals-statistics-policies-and-procedures/rounding-policy)

## Event rate and share of units affected

An auditor can record several issues during one audit. A supervisor asks how many issues teams found per 100 completed audits and what percentage of completed audits had at least one issue. During the reporting period each audit belonged to exactly one team.

| Audit team | Completed audits | Issues found | Audits with at least one issue | Issues per 100 audits | Audits with an issue (%) |
|---|---:|---:|---:|---:|---:|
| East | 10 | 15 | 6 | 150 | 60 |
| West | 30 | 5 | 4 | 16.7 | 13.3 |
| South | 0 | 0 | 0 | Undefined | Undefined |
| Combined | 40 | 20 | 10 | 50 | 25 |

East's 15 issues across 10 audits give 150 issues per 100 audits. Six distinct audits had an issue, so the share affected is 6 out of 10, or 60%. The issue rate can exceed 100 per 100 audits because an audit can contribute several issues. Each audit counts at most once toward the percentage affected. South completed no audits, so division by its audit count is undefined for both measures. Pool the teams by adding the counts first: 20 issues across 40 audits give 50 issues per 100 audits, and 10 affected audits out of 40 give 25%. If a source supplies only issue counts and audit counts, the number of distinct affected audits remains unknown. [CDC, Principles of Epidemiology in Public Health Practice, frequency measures](https://stacks.cdc.gov/view/cdc/6914/cdc_6914_DS1.pdf)

## Repeated periods with a missing observation

A service team reports completed requests per calendar month. The February log was lost.

| Month | Completed requests | Coverage |
|---|---:|---|
| January 2025 | 48 | Full month |
| February 2025 | Unknown | Log unavailable |
| March 2025 | 0 | Full month |

March contributes zero to any valid sum because the team observed the full month. February's missing records leave the quarterly total unknown. A two-month subtotal of 48 would need a label naming the observed months. Apply the same principle to survey responses: *declined to answer* records an explicit refusal, *not asked* records a skipped question, and *no response recorded* leaves the reason unresolved. Preserve a source's suppression code and explanation when it withholds a value. [Australian Government Style Manual on table entries](https://www.stylemanual.gov.au/structuring-content/tables)

## Before-and-after or paired comparison

A coordinator timed the same two workflows before and after an interface change. The change column uses the later time minus the earlier time.

| Workflow | Before (minutes) | After (minutes) | Change (minutes) |
|---|---:|---:|---:|
| Import a request | 12 | 9 | −3 |
| Close a request | 6 | 7 | +1 |

Matching row identifiers keep each pair together. If the original and later groups contain different people, do not label a group-level difference as each person's change. For percentage-valued measures, distinguish percentage points from relative change: an error rate moving from 10% to 8% falls by 2 percentage points, or 20% relative to its earlier level. The reader needs the definition of change to interpret the sign and scale.

## Descriptive statistics by group

A coordinator wants typical review time and its spread. The available summary reports medians and the 25th and 75th percentiles.

| Review queue | Completed reviews | Median time (minutes) | 25th–75th percentile (minutes) |
|---|---:|---:|---|
| Routine | 30 | 12 | 8–18 |
| Complex | 10 | 28 | 19–36 |

Keep the statistic, unit, and size of each group visible. An unlabeled “8–18” could be read as the shortest and longest review. A pooled median requires data or distribution information that supports the calculation; the two subgroup medians and their group sizes alone do not determine it. When measures use different units, place each measure on its own row with an explicit unit, or use separate, consistently labeled tables if the reader compares groups across many measures.
