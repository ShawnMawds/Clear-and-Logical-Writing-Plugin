# Heatmaps and geographic rates

Use these designs when position in a grid or on a map helps the reader find a pattern. Exact lookup without a pattern question usually belongs in a table. The following examples use hypothetical data.

## Heatmap for a concentration across two dimensions

A support team counted tickets in three consecutive staffed hours on Monday, Tuesday, and Wednesday. From 9–10, 10–11, and 11–noon, the counts were 2, 9, and 3 on Monday, 3, 12, and 4 on Tuesday, and 1, unrecorded, and 5 on Wednesday. Use weekdays as rows and the three ordered hours as columns. Apply one light-to-dark scale to all observed counts, print the small integer inside each cell, and label the unrecorded cell “No count.” Use an unambiguous text and visual treatment for that cell outside the numeric scale.

The largest observed count was 12 on Tuesday from 10 to 11. Wednesday's missing hour prevents a claim that this was the busiest hour across the entire period. Separate color scales for each day would also obscure how Tuesday's 12 compares with Monday's 9. If offices had different amounts of staffed time, calculate a comparable rate before using the colors to compare workload intensity.

## Confusion-matrix heatmap for classification errors

A classifier labels texts as true or false. A verified test set contains 100 false texts and 50 true texts. Of the false texts, the classifier labeled 80 false and 20 true. Of the true texts, it labeled 5 false and 45 true. Put verified labels on rows and predicted labels on columns, use the same class order on both axes, and give the axis titles in full. For verified false then verified true, and predicted false then predicted true, the rows of counts are (80, 20) and (5, 45).

For a chart about error frequency within each verified class, color the cells by row percentage while retaining counts in the labels. The corresponding row percentages are (80%, 20%) and (10%, 90%). Thus the classifier missed 20% of the verified false texts. Dividing 20 by all 150 texts would yield 13.3%, which answers how much of the entire test set consists of that one kind of error. Use a legend that identifies the denominator. A question about texts the classifier labeled false uses a different denominator. Of those 85 texts, 80 were verified false. Use a table if the reader only requests the four exact counts.

## Choropleth map for geographic differences in a rate

A city records service complaints by district. South received 140 complaints among 7,000 residents, North received 80 among 2,000, and East received 30 among 3,000. Color the districts by complaints per 1,000 residents. The resulting rates are 20 in South, 40 in North, and 10 in East. Use matching district boundaries for both the counts and populations. Directly label districts where space permits and provide a legend in the same units. A continuous scale works here. If breaks are needed, state which group includes values exactly at a boundary.

South has the largest workload by count, but North has the highest rate. Filling district polygons by raw count alone would mix complaint frequency with district population in a geographic comparison. For workload planning, use a bar chart of counts or a proportional-symbol map when the geographic position itself matters. A zero-population district has no defined rate and needs its own label. Label a genuinely unobserved district separately from a measured zero. District-wide rates describe areas and cannot establish the behavior of an individual resident. [ONS, Choropleth maps](https://service-manual.ons.gov.uk/data-visualisation/chart-types/choropleth-maps)

## Accessible descriptions for colored grids and maps

Start with the measure, coverage, and relationship readers are meant to see. For the support heatmap, a useful description is “The largest recorded hourly count was 12 tickets on Tuesday from 10 to 11 a.m. The Wednesday count for that hour is missing.” For the district map, “North had the highest rate, 40 complaints per 1,000 residents. South had 20 and East had 10.” Provide the underlying table or an equivalent detailed description when users need to retrieve individual values. An exact count, a place name, or a missing-data label must remain recoverable when the user cannot distinguish the colors. [W3C, Complex images](https://www.w3.org/WAI/tutorials/images/complex/)
