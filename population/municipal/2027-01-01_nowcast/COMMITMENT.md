# Resident population of every municipality at 1 January 2027: nowcast

Issued 2026-12-09T20:41:58Z. Working result, not peer reviewed. Produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person.

## Files

| File | Rows | SHA-256 |
| --- | --- | --- |
| [`evidence/tables/forecast_2027-01-01.csv`](evidence/tables/forecast_2027-01-01.csv): the forecast for each of 7,872 municipal units, with 80% bounds and ISTAT's projection where published | 7,872 | `bf8222de007a83c088a6d0fade5a3df267d45147022d11590cd860fe056dbc20` |
| [`evidence/tables/forecast_2027-01-01_months_model.csv`](evidence/tables/forecast_2027-01-01_months_model.csv): a second forecast, reported beside; it decides nothing | 7,872 | `1b70af265dd960a704d527a46840c3d9b0000cdeabce9c36e20f5d3478d11ec5` |

Columns: ISTAT code or codes, number of municipalities in the row, name, province, population at 1 January 2026 (ISTAT, provisional), forecast for 1 January 2027, lower and upper 80% bounds, ISTAT's projection for the same date as published and applied to the same starting count.

## Past performance

On the outcomes of 1 January 2024 and 2025, the same rule had a median absolute error of 0.397% of a municipality's population, against 0.597% for the best trend rule (difference -0.200 points, 95% interval -0.220 to -0.180), rebuilt independently.

## What will be tested

Outcome: ISTAT's resident population at 1 January 2027 of each municipality, in its first published form (expected between mid-February and mid-April 2027). The final form is reported beside.

1. **Against simple references.** Refuted if the forecast's median absolute percentage error is not below that of each of three references (last count carried forward; ten-year trend continued; damped trend), or if for any of them the 95% interval of the difference, resampling provinces, does not lie entirely below zero.
2. **Intervals.** Refuted if the share of the 7,872 units whose outcome lies within the 80% bounds is below 75% or above 85%.
3. **Against ISTAT.** On the 2,354 units for which ISTAT publishes a base-2025 projection, ISTAT's projected change applied to the same starting count. Refuted if the forecast's median error is not below ISTAT's, or if the 95% interval of the difference does not lie entirely below zero.

The scoring is added here when ISTAT publishes, whatever its result.
