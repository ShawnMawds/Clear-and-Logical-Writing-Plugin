# Time, change, and panels

The numerical examples below are hypothetical except for the published redesign in the last section. Establish what a value represents at a date or during an interval before connecting marks.

## Columns for counts accumulated during a period

A records office received 24 applications in January, 18 in February, and 30 in March. Give each calendar month one column, plot counts on a zero-based axis, and retain chronological order. The March column represents everything received during March. Sorting the months by count would erase the sequence the reader asked to inspect.

If the office instead asks about workload per staffed day, obtain the number of staffed days for each month. For 20, 18, and 20 staffed days, the corresponding rates are 1.2, 1.0, and 1.5 applications per staffed day. The change of denominator changes the interpretation of the vertical scale. [ONS, Choosing a chart type](https://service-manual.ons.gov.uk/data-visualisation/chart-types/choosing-a-chart-type)

## Line chart for a series of measurements

An office counted open cases at noon on the first business day of January, February, March, April, and May. The counts were 48, 52, unavailable, 58, and 55. Place the five dates at their calendar positions, show the known observations as points, connect January to February and April to May, and leave a break in March. A brief note can identify a missed count if the source confirms the reason. The line does not establish whether the backlog rose steadily between February and April.

Use a restricted count axis when the reader needs to see small movements and the displayed limits are clear. A bar chart that starts at 45 would exaggerate the difference in lengths. If the collection method changes on 1 April, mark that break even when April's observation is available. A method change can affect whether adjacent values are comparable. [ONS, Line chart](https://service-manual.ons.gov.uk/data-visualisation/chart-types/line-chart)

## Step chart for a value that holds until a known change

A service plan's listed fee was $12 per month from 1 January, $15 from 1 April, and $14 from 1 July. The billing record confirms that the price stayed at each level until the next effective date. For January through September, draw horizontal segments at 12, 15, and 14 and vertical steps at 1 April and 1 July. Label the unit as dollars per month and state the year supplied by the user.

A sloping line would imply that a customer subscribing in March faced an intermediate price. The step corresponds to the pricing rule. If the source supplied three isolated price observations without effective dates or confirmation of intervening prices, show the observations as points until the change dates are known. [ONS, Line chart](https://service-manual.ons.gov.uk/data-visualisation/chart-types/line-chart)

## Paired-dot or slope chart for matched endpoints

Three branches recorded median waiting time in January and June. North went from 14 to 10 minutes, East from 8 to 11, and South from 11 to 11. To compare changes, put one branch on each row and show its two dots on a shared minutes scale. Label the endpoints by month, connect points within each branch, and label South's coincident dates. The changes are −4, +3, and 0 minutes. A slope chart is useful when the reader also needs the ordering at each date. Put January and June on the horizontal axis and connect each branch's two measurements on the same vertical scale.

The branches are matched across the two months, while individual customers in the two samples may differ. The connecting lines describe changes in branch medians. Two endpoint observations do not show the monthly path between them, or establish that individual customers' waits changed by the same amount. Use a time series when intermediate movements matter and observations exist.

## Small multiples for several comparable trends

A team tracks the percentage of cases reopened in January, February, and March at three offices. North reported 12%, 10%, and 8%, East reported 4%, 6%, and 8%, and South reported 8% in all three months. Give each office a titled panel with identical dates and a shared vertical range such as 0%–15%. Readers can see the three offices converge in March. Keeping the panels on a common scale allows an 8% value to occupy the same height everywhere.

An automatically fitted scale could make East's four-point rise look much larger than North's four-point fall. Separately scaled panels can be useful for large differences in level when the task is to see changes within each series. Identify the scales visibly and avoid comparing slopes or heights across those panels. A page can contain several panels without requiring another skill. [ONS, Small multiple charts](https://service-manual.ons.gov.uk/data-visualisation/chart-types/small-multiple-charts)

## Published redesign of a dual-axis line chart

The UK Government Analysis Function's line-chart lesson shows UK employment and unemployment rates for people aged 16–64. Figure 15 gives the two series separate vertical scales on one plot. Their lines cross, which could lead a reader to conclude incorrectly that unemployment overtook employment. Figure 17 separates the rates into two panels and identifies the employment panel's nonzero baseline. The reader can see employment fall and unemployment rise at the start of the pandemic without interpreting an intersection between unlike scales.

If two measures have incompatible units, first establish whether their movements or their magnitudes matter. Two labeled panels with the same dates often suffice for movements. A meaningful common baseline or a documented index transformation can support a different question about relative changes. Do not pick a second scale merely to align peaks. [UK Government Analysis Function, Line charts, figures 15–17](https://analysisfunction.civilservice.gov.uk/support/communicating-analysis/introduction-to-data-visualisation-e-learning/module-8-line-charts/)
