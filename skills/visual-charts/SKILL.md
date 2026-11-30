---
name: visual-charts
description: "Use when a reader needs to see a numerical trend, difference, distribution, association, geographic pattern, or uncertainty, or when the user asks to build, interpret, critique, or revise a quantitative chart."
---

# Charts

Start with the comparison the reader needs to make. In a study of a classifier, “how many false texts did the classifier miss?” can call for a count. “Which collection was harder for the classifier?” usually calls for the share it missed among the known false texts in each collection. Those charts may order the same collections differently. Establish the meaning of a plotted value before designing the axes.

## Choose a chart family

| Reader's task | Guide to open |
|---|---|
| Compare categories, signed differences, totals, or shares of a whole. | [Bars, groups, and composition](references/comparisons-and-composition.md) |
| Follow observations through time, compare two dates, or see trends in separate panels. | [Time, change, and panels](references/time-and-change.md) |
| Inspect individual observations, distributions, relationships, or the uncertainty in an estimate. | [Distributions, relationships, and intervals](references/distributions-and-estimates.md) |
| Find concentrations across a grid or compare rates across geographic areas. | [Heatmaps and geographic rates](references/matrices-and-maps.md) |

Open the guide that fits the requested comparison. Select additional guides if a second chart or a mixed design requires them. A number in a process diagram labels a step. A quantitative chart uses position, length, area, or color to represent a numerical variable. Keep the user's requested scope when revising a caption or an existing chart. Apply [Shared Writing](../shared-writing/SKILL.md) once.

## Establish what the data support

Identify the source and its version or period, the unit of observation, and the quantity to plot. Record which observations count toward each rate, whether totals overlap, and whether a point is an observation, an estimate, or a forecast. For repeated measurements, retain the identifier needed to pair observations. Aggregate at the level the question asks about. For example, the overall proportion of false texts missed is total misses divided by total known false texts across eligible groups. Giving each group's rate equal weight answers a different question about the average group.

Preserve measured zero, missing, and suppressed values as distinct states. If the user supplies only rates, recover counts only when denominators and sufficient precision are available. If an estimate has no reported uncertainty, label it an estimate and leave its precision unspecified. If the needed data are absent, name the missing input and provide any supported part. Identify hypothetical data wherever they appear. Source notes in the guides document the choice of chart form. The guides use invented data to demonstrate construction.

## Construct and deliver the chart

1. Choose the visual mark, scale, and order together. A bar measures distance from its baseline and ordinarily needs to start at zero. A point or line encodes position and can show a restricted range when the axis labels make that range clear. Preserve differences in elapsed time on a time axis. Comparable panels should use the same scales when readers will compare levels or magnitudes across them.
2. Give the quantity and unit clear labels. Identify the population, coverage, and measure in the title, subtitle, axis, or caption wherever that information reads most naturally. Use consistent category order and series names. Pair color with direct labels, symbols, line styles, or text when readers need to identify series. Test labels and marks at the size readers will actually see.
3. Attribute the data and document a transformation or exclusion that changes the meaning. If the chart supplies all the requested information, omit a paragraph that repeats it. When a caption is requested, write the caption to the venue's convention. Preserve an accessible text equivalent that communicates the important comparison and any limitation a reader needs. A detailed data table can serve exact lookup when requested or when the publication needs an accessible equivalent. [W3C, Complex images](https://www.w3.org/WAI/tutorials/images/complex/)
4. Respect the output format. A requested chart should be rendered with a plotting tool when the host supports the requested medium. A design brief should give the chart type, input fields, encodings, labels, and treatment of missing data. If rendering is unavailable, describe the limitation and provide a specification the user can use. For a caption-only edit, inspect the chart and return the requested text. Preserve the plotted data and scope. 
5. Verify the finished output against the source. Recalculate at least the quantities needed to support the claim, including totals or rates. Check series labels, axis breaks, directions, interval endpoints, and observation dates. Read the conclusion as though unfamiliar with the dataset. Revise wording that turns an association into causation, a sample estimate into a population fact, or a missing observation into a zero.

The Office for National Statistics gives examples organized by the relationship a chart needs to show. [ONS chart types](https://service-manual.ons.gov.uk/data-visualisation/chart-types)
