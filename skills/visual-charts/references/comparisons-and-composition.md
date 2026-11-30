# Bars, groups, and composition

The cases in this guide use hypothetical data. The reader's purpose determines whether to compare counts, rates, changes, or components. A chart specification here is sufficient to reconstruct the example. Use supplied data in an actual response.

## Horizontal bar chart for a category comparison

A review team wants to know which queue produced the most reopened requests last week. The billing queue had 18, setup had 12, and shipping had 6. Draw one horizontal bar for each queue on a zero-based count axis. Order the bars from 18 to 6 and give the chart the title “Reopened requests by queue, week ending 7 June.” Long queue names remain legible on the vertical axis.

Suppose billing handled 300 requests, setup handled 100, and shipping handled 30. The respective reopening rates are 6%, 12%, and 20%. If the user instead asks where requests were most likely to reopen, plot those rates and identify the number of requests handled by each queue. Billing led on workload, while shipping led on reopening frequency per request. The axis and ordering follow the quantity in the user's question.

## Grouped bars for a comparison within categories

A team evaluated two classifiers on 100 known false texts from each of three sources. Classifier A missed 10, 20, and 5 texts in sources X, Y, and Z. Classifier B missed 8, 25, and 5. Plot one pair of bars per source with a common zero-based percentage scale. Retain the A–B order inside each pair and label the measure “Share of known false texts missed (%)”. Sources X, Y, and Z have paired miss rates of 10% and 8%, 20% and 25%, and 5% and 5%.

Stacking A's and B's misses would invite the reader to add two results on the same test texts. The number missed by either classifier also depends on their overlap, which these six totals do not supply. Placing the bars beside each other permits a valid within-source comparison. If the goal changes to measuring agreement on individual texts, request paired predictions. [ONS, Clustered bar chart](https://service-manual.ons.gov.uk/data-visualisation/chart-types/clustered-bar-chart)

## Diverging bars for differences from a reference

A laboratory sets a target turnaround of 48 hours. Three sites report medians of 36, 48, and 60 hours. Subtract the target from each site's median and plot −12, 0, and +12 hours against a shared zero line. Name the axis “Hours above or below the 48-hour target.” Label the zero-value site so its result remains visible.

The two outer sites are equally distant from the target. One delivered 12 hours earlier and the other delivered 12 hours later. Encoding both as unsigned 12-hour differences would conceal the direction. If the reader needs the original turnaround times as well, the data labels can include 36, 48, and 60 hours.

## Stacked bars for an absolute total and its components

An editor wants to plan staffing from February and March's completed reviews. In February, reviewers closed 30 routine cases, 10 escalations, and 10 withdrawals. In March, they closed 30, 30, and 15 respectively. Each case received one final disposition. On a count axis, draw one stack per month and retain the same component order. The totals are 50 and 75.

The outer edge gives the total workload and the segments explain its composition. The first component has a common baseline in both stacks. If the main question concerns escalations, give it the common baseline or use aligned bars for that component. A stack of overlapping case tags would double-count cases and misstate the total. [ONS, Stacked bar charts](https://service-manual.ons.gov.uk/data-visualisation/chart-types/stacked-bar-charts)

## A 100% stacked bar for the composition of groups of different sizes

Using those same counts, February's split was 60% routine, 20% escalations, and 20% withdrawals. March's split was 40%, 40%, and 20%. Give each month a bar of equal total length and mark the totals as 50 and 75 cases. Keep a stable order and attach labels to segments large enough to hold them. The reader can see that escalations grew as a share of all completed reviews.

This representation hides changes in total volume unless the totals are supplied. Withdrawals occupied 20% in both months even though the counts rose from 10 to 15. Carry the absolute counts alongside the shares if the user will make a staffing decision from them. If rounded components sum to 99% or 101%, explain the rounding when it would affect interpretation. Calculate from unrounded counts before drawing.

## Pie or doughnut chart for one simple whole

Of 80 tickets that each received one final disposition, 60 were resolved, 16 were reassigned, and 4 were withdrawn. For a single overview of the dominant outcome, a pie can show sectors of 75%, 20%, and 5%. Put the label and percentage beside each sector, include the 80-ticket total, and use a flat view. A doughnut can display the same proportions if the center label identifies the whole.

Three separate pies for three teams would force the reader to compare angles across circles. Use aligned bars or 100% stacks if comparisons between teams become central. If respondents could select several answers, each answer can have a valid percentage, but those percentages do not partition one circle. [ONS, Chart types and parts of a whole](https://service-manual.ons.gov.uk/data-visualisation/chart-types)
