# Distributions, relationships, and intervals

Each case in this guide uses hypothetical data. An observation is one measured unit, such as one review's duration. A summary such as the mean describes several observations. An interval around an estimate communicates a third kind of information. Identify which of these the reader needs before choosing marks.

## Histogram for the shape of a distribution

Ten reviews took 1, 2, 3, 4, 5, 5, 7, 8, 9, and 12 minutes. Use equal-width bins of four minutes. For bins beginning at 0, 4, 8, and 12, include the lower boundary and exclude the upper boundary. The respective counts are 3, 4, 2, and 1. Label the axes “Review duration (minutes)” and “Number of reviews.” Draw the bins beside each other in numerical order and retain 12 minutes in the last bin.

The interval from 4 up to 8 minutes contains the most observations with these boundaries. A different bin width can shift or obscure the peak, especially with ten observations. If the reader needs every value, show a strip plot. When comparing datasets, use the same bins. For unequal-width bins, use frequency density if rectangle area is intended to represent frequency, or return to equal-width bins. [NIST, Histogram](https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm)

## Strip plot for a small set of individual observations

Five reviewers using method A took 3, 3, 5, 7, and 8 minutes. Five different reviewers using method B took 4, 5, 5, 6, and 10 minutes. Put the methods on separate horizontal rows with minutes on a shared horizontal axis. Show one point per reviewer. Stack the two points at 3 minutes vertically within A's row and do the same for the two points at 5 within B's row. The sideways position continues to show the measured duration.

Both groups contain a 5-minute review, and only group B contains a 10-minute one. A bar displaying a mean would hide those observations. Connecting each A point to a B point would imply that the same reviewer tried both methods. The source describes independent groups, so those pairings do not exist.

## Box plot for the center and spread of several groups

Two teams recorded the following review times in minutes. Team A observed 2, 4, 6, 8, 10, 12, 14, and 30. Team B observed 6, 7, 8, 9, 10, 11, 12, and 13. For this example, use the median of each half of the sorted sample for the quartiles. Team A has quartiles 5 and 13 and a median of 9. Team B has quartiles 7.5 and 11.5 and a median of 9.5. Use the same quartile convention for both groups.

Draw each box between its quartiles and mark its median. With whiskers extending to the most extreme observations within 1.5 interquartile ranges of the box, Team A's whiskers end at 2 and 14 and its 30-minute observation appears as a separate point. Team B's whiskers end at 6 and 13. The middle half of Team A's times spans a wider range even though the medians are close. A point beyond a whisker identifies an unusual observation under the stated rule. Retain it unless the source establishes a reason to exclude it. Under a different software quartile convention, the box limits may differ. [NIST, Box plot](https://www.itl.nist.gov/div898/handbook/eda/section3/boxplot.htm)

## Scatterplot for an association between paired measurements

Five submitted reports varied in length and review time. Their paired measurements in pages and minutes were (2, 8), (4, 14), (4, 24), (6, 18), and (8, 32). Place one dot per report. The two 4-page reports occupy the same horizontal position but take different heights. Label the axes with their units. Readers can see a broad upward pattern and the substantial difference between two reports of the same length.

Connecting the dots would introduce an ordering between separate reports. A claim that adding pages causes longer review times would require more than these observations. If points coincide, use transparency or indicate their frequency. A fitted line, when requested and justified, should be distinguishable from observations and should not be extrapolated as if measured. [NIST, Scatter plot](https://www.itl.nist.gov/div898/handbook/eda/section3/scatterp.htm)

## Dot-and-interval plot for estimates with uncertainty

A study estimates time saved per review compared with its usual procedure. Method A saves an estimated 2 minutes with a reported 95% confidence interval from −4 to +8 minutes. Method B saves an estimated 5 minutes with a reported interval from +1 to +9 minutes. Give each method one row. On a shared scale, place a dot at 2 or 5 and draw a horizontal line between its own endpoints. Add a reference line at zero and explain that negative values mean slower reviews. Keep the endpoints from the source even when an interval is asymmetric.

Method A's interval includes both slower and faster performance. Method B's interval lies entirely on the faster side of zero. If the reader asks whether B saves more time than A, obtain an estimate and interval for the B–A difference from an appropriate analysis. The interval around either individual estimate does not give the uncertainty in that difference. Label whether intervals describe confidence in a mean or expected variation for an individual review. [ONS, Showing uncertainty in charts](https://service-manual.ons.gov.uk/data-visualisation/guidance/showing-uncertainty-in-charts)

## Time series with an uncertainty band for estimates over time

A survey estimated the share of respondents reporting delays each month. The estimates were 20% in January (95% confidence interval 16%–24%), 23% in February (18%–28%), and 27% in March (21%–33%). Plot the estimates on a percentage axis and shade between the reported lower and upper bounds at each month. Keep the observations, dates, and interval limits available to readers who need exact values. A stroke or direct label should keep the estimate distinguishable from the band in grayscale.

The reported estimate rises seven percentage points from January to March. The figure can show that observed increase and the precision of each monthly estimate. It cannot establish the uncertainty of the change from those three pairs of bounds alone. The needed analysis depends in part on whether respondents were surveyed repeatedly. If intervals are unavailable for a month, leave that part of the band unfilled and identify what is missing. [ONS, Showing uncertainty in charts](https://service-manual.ons.gov.uk/data-visualisation/guidance/showing-uncertainty-in-charts)
