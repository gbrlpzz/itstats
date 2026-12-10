# Past evaluation of the method (derived table)

Derived from the evaluation run on 9 December 2026 and from its independent rebuild by a second analyst; it is not a table published
by ISTAT. The method was fixed before the outcomes for 1 January 2024, 2025 and 2026 were opened, and those outcomes were opened once.
Error: median absolute percentage error (MedAPE) across 7,872 municipal units, in percent of the unit's population.

Limits of these figures: the months used for 2023-2024 are ISTAT's final monthly figures and those for 2025 the provisional figures
as of 9 December 2026, not the figures available on each 31 December; scores were taken after scaling every method's forecasts to the
observed national total (without the scaling the counted-months rule scores 0.381% instead of 0.382% pooled).

| Row | Quantity | Value | 95% interval (bootstrap over provinces) |
| --- | --- | --- | --- |
| 1 | Counted-months rule, outcomes of 1 January 2024 and 2025 (final, census-adjusted) | 0.397% | |
| 2 | Best rule standing at 1 January (damped trend), same outcomes | 0.597% | |
| 3 | Difference, row 1 minus row 2 | -0.200 points | -0.220 to -0.180 |
| 4 | Difference, 1 January 2024 alone | -0.217 points | -0.242 to -0.192 |
| 5 | Difference, 1 January 2025 alone | -0.184 points | -0.209 to -0.161 |
| 6 | Counted-months rule by outcome date, 2024 / 2025 / 2026 | 0.401% / 0.394% / 0.349% | |
| 7 | Counted-months rule against outcomes without the census adjustment, 2024 / 2025 | 0.356% / 0.349% | |
| 8 | Census adjustment in 2024-2025: units with a nonzero adjustment; median size | about 6,500 units; 0.12% of population | |
| 9 | Pooled over 2024, 2025, 2026 (2026 outcome provisional, see note): counted-months rule against damped trend | 0.382% against 0.594% | difference -0.213, -0.234 to -0.195 |
| 10 | Months model minus counted-months rule, 2024-2025 | -0.032 points | -0.044 to -0.020 |
| 11 | Months model minus counted-months rule, units over 10,000 residents (pooled) | +0.007 points | -0.002 to +0.014 |
| 12 | Months model minus counted-months rule, Sicily and Sardinia, 2024-2025 | +0.056 points | +0.013 to +0.090 |
| 13 | Start-of-year model: skill over the damped trend at 1, 2, 3, 5 years (pooled) | +1.4%, +2.6%, +1.9%, +3.3% | |
| 14 | Start-of-year model: margin fixed in advance | 10% at 1, 3 and 5 years, in every size class and macro-area | not met at any of the three |
| 15 | Best rule standing at 1 January by outcome date, 2024 / 2025 / 2026: damped trend; LIN/EXP | 0.618% / 0.577% / 0.590%; 0.617% / 0.591% / 0.585% | |
| 16 | Counted-months rule scored on the provisional outcome of 1 January 2026, unscaled; months model | 0.349%; 0.319% | |
| 17 | Age-structure model alone: skill over the damped trend at 1, 2, 3, 5 years (pooled; not rebuilt by the second analyst) | -10.6%, -13.3%, -15.7%, -16.7% | |
| 18 | Nine months counted instead of eight, rule with the two-year mean, 2024 / 2025 / 2026; months model with eight months | 0.353% / 0.346% / 0.298%; 0.380% / 0.351% / 0.308% | |

Note on 1 January 2026: ISTAT's provisional population at that date is, for every unit, the population at 1 January 2025 plus the
twelve provisional months of 2025, without the census adjustment. A rule that adds counted months to the stock is therefore scored on
that date mostly on its estimate of September-December; the 2026 figure is not comparable with 2024 and 2025 and is reported apart.

The independent rebuild reproduced rows 1-6 and 9 from the source tables with its own code (every one of 23,616 unit-year forecasts of
the counted-months rule equal to the first computation), found the reading of 2026 above, and confirmed that the margin of row 14 is
not met. Rows 10-13 were recomputed by the second analyst from the first analyst's saved forecasts. The months model and the
start-of-year model were not refitted by the second analyst.
