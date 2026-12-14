# ECO346 Assignment 2 — FA24-BED-036

## Question 1
Changing the indicators (I1 → I3) shifted our countries’ ranks much more than changing the formula (I1 → I2), with an average rank move of 6.00 spots versus 2.17 spots. Most of the development indicators move closely together, while female labor force participation (`lfp_female`) has almost no link to the others (mean absolute correlation = 0.044). Bringing it into I3 shakes up the rankings: New Zealand jumps 12 spots (28th to 16th) because its score is 0.66, while Pakistan falls 12 spots (116th to 128th) because its low score of 0.24 pulls it down. Interestingly, the Dominican Republic goes the other way, moving 5 spots from the formula change and 3 spots from the indicator change. One ranking table should never be read as a final or complete verdict on a country’s progress.

- **Focus country (DOM) world ranks:** I1 = 72, I2 = 67, I3 = 69

## Question 2
Female labor force participation (`lfp_female`) is least correlated with the rest (mean absolute correlation = 0.044), so adding it brings fresh information rather than repeating what the other indicators already show. Tanzania (TZA) breaks the usual pattern in the heatmap: where child survival and tertiary education normally move together (under-5 mortality and tertiary enrollment have a -0.79 correlation, negative because lower mortality is better), Tanzania has a high child survival score (0.82) alongside a tiny tertiary score (0.04). Using small multiples puts every country on the same 0-to-1 scale without crowding one chart, making it easy to compare a country against Pakistan’s tick marks, though comparing exact bar heights across separate panels takes a little more effort.

## Question 3
The log graph (b) gives a truer view of growth because equal steps up the axis mean equal percentage growth, whereas the linear graph (a) makes recent dollar jumps look huge and hides earlier growth. Picking 1950 as the base year (index = 100) gives a clean starting point right at the beginning of the dataset. Changing the base year would not stretch or squeeze the curve’s shape; it would only change the index numbers and the year everything is measured against. From 2018 to 2022, the 5-year centered moving average stops at 2020 (`NaN` for 2021 and 2022) because it needs future years to center on, while the HP trend continues to 2022. However, because the HP trend is a two-sided filter with no future data past 2022, its end values are less settled and can shift when new years are added.

- **Base year:** 1950
- **Average annual growth rate (1950–2022):** 3.31%

## Question 4
Overall, the six countries converged between 1950 and 2022: dispersion (measured by the standard deviation of log GDP per capita) dropped from 1.24 to 1.09, falling sharply after around 2000. Across all 141 countries, by contrast, dispersion rose from 0.94 to 1.27, meaning the world became more spread out. Figure 4b lines countries up by their doubling year ($t = 0$) as an index, showing how each country grew after doubling—such as Tanzania surging after 2003, or the Dominican Republic growing fairly slowly for its first 15 years after 1974—which Figure 4a can hide when lines are stacked on a calendar timeline. Because we only have six countries, the main catch is small-sample sensitivity: one country’s big move can shift the whole group’s dispersion and doesn't represent the full world.

- **Focus country (DOM) doubling year:** 1974
- **Standard deviation of log GDP per capita (six countries):** 1950 = 1.24, 2022 = 1.09
