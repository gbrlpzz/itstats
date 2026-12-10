# Claims

Three claims, declared on 10 December 2026, after the forecast was issued (2026-12-09T20:41:58Z) and before any outcome exists. Each
stays `hypothesis` until ISTAT publishes the population at 1 January 2027 and the scoring is added to `../evidence/results/`; it then
becomes `supported` or `refuted` by the criterion written here, which will not be changed. Every claim is scored on all units named
in its conditions, whatever the result.

Common terms are in `concepts.md`. "Outcome" means ISTAT's resident population at 1 January 2027 of each municipality in force on the
date of issue, summed over the members of a group, in its **first published form** (the end-of-December 2026 population of the
monthly demographic balance). The same scores on the **final form** are reported beside and do not decide. The province bootstrap
draws the 110 provinces (and equivalent bodies) of the table with replacement, 500 times, a province carrying all its units; an interval is the 2.5th to 97.5th percentile.

## P1: Counting the months already published beats carrying the last count forward and continuing the recent trend

- **Statement**: At a one-year horizon, a forecast that adds to the last count the net change of the months already published and
  estimates only the months still to come comes closer to the official count than the last count carried forward or a continuation of
  each municipality's recent trend.
- **Conditions**: All 7,872 units. The forecast as issued (`../evidence/tables/forecast_2027-01-01.csv`, column
  `forecast_2027_01_01`), not scaled to a national total. The references are computed after the outcome from the public data as
  they stood on the date of issue (population at 1 January of each year to 2026 and the monthly balance), not scaled: (i)
  carry-forward, the population at 1 January 2026; (ii) LIN/EXP over 1 January 2016 to 1 January 2026; (iii) the damped trend with
  k and φ chosen by the lowest MedAPE on one-year forecasts from every start from 1 January 2012 to 1 January 2025. Against the first
  published form the forecast is scored mostly on September-December, because that form is the earlier count plus the same
  provisional months; this is the easier comparison for the forecast, and the final form, which adds the census adjustment, is
  reported beside. Untested: horizons beyond one year; years with a break in the monthly flows.
- **Sources**:
  - `0.397% against 0.597% on the outcomes of 1 January 2024 and 2025 (past performance of the method) ← evidence/tables/past_evaluation.md:13-14 «| 1 | Counted-months rule, outcomes of 1 January 2024 and 2025 (final, census-adjusted) | 0.397% | |» «| 2 | Best rule standing at 1 January (damped trend), same outcomes | 0.597% | |» [result]`
  - `difference -0.200 points (-0.220 to -0.180) ← evidence/tables/past_evaluation.md:15 «| 3 | Difference, row 1 minus row 2 | -0.200 points | -0.220 to -0.180 |» [result]`
  - `0.349% against the provisional outcome of 1 January 2026, unscaled ← evidence/tables/past_evaluation.md:28 «| 16 | Counted-months rule scored on the provisional outcome of 1 January 2026, unscaled; months model | 0.349%; 0.319% | |» [result]`
- **Status**: hypothesis
- **Verdict**: untested
- **Pre-stated**: in this file, 10 December 2026, before the outcome; the rule itself was named before the past evaluation's outcomes
  were opened.
- **Checked by**: the past evaluation was rebuilt by a second analyst from the source tables (`../evidence/tables/past_evaluation.md`,
  last paragraph); the claim itself has not been scored.
- **Falsification criteria**: Refuted if, on the first published form, the forecast's MedAPE is not below the MedAPE of each of the
  three references (i)-(iii), or if for any of the three the province-bootstrap 95% interval of the difference (forecast minus
  reference) does not lie entirely below zero. Supported otherwise. Outcome expected between mid-February and mid-April 2027 (the
  December 2026 monthly balance; observed lags of 49-105 days after the month); final form about December 2027.
- **Does not claim**: anything about horizons beyond one year, about the months model, or that any single municipality's forecast is
  within a given distance of its outcome.
- **Proof**: [E01, E02]
- **Evidence basis**: the past evaluation (`../evidence/tables/past_evaluation.md`, rows 1-9, 15-16) scored the same rule on outcomes
  the method had not seen; the forecast to be scored is `../evidence/tables/forecast_2027-01-01.csv`.
- **Dependencies**: none
- **Tags**: nowcast, municipal population, monthly demographic balance, small-area forecasting

## P2: The stated 80% intervals contain the official figure for between 75% and 85% of municipalities

- **Statement**: Intervals built from the forecasting rule's own past errors, by size of municipality, carry their stated probability
  one year ahead.
- **Conditions**: All 7,872 units; the bounds `lower_80` and `upper_80` as issued, bounds included. The intervals were calibrated on
  the rule's errors for 1 January 2023-2026, three of them against final (census-adjusted) outcomes and one against a provisional
  outcome; against the first published form, which carries no census adjustment, coverage may run above 85%. No out-of-sample
  coverage of these intervals exists.
- **Sources**:
  - `[pending: no coverage of these intervals on years outside their calibration has been measured]`
- **Status**: hypothesis
- **Verdict**: untested
- **Pre-stated**: in this file, 10 December 2026, before the outcome; the interval construction was fixed at issue.
- **Checked by**: not checked.
- **Falsification criteria**: Refuted if, on the first published form, the share of the 7,872 units whose outcome lies within
  [`lower_80`, `upper_80`] is below 75.0% or above 85.0%. Supported otherwise. Outcome expected between mid-February and mid-April
  2027; the share on the final form (about December 2027) is reported beside.
- **Does not claim**: that the intervals hold within each size class or region (these shares are reported, not decided).
- **Proof**: [E01]
- **Evidence basis**: `../evidence/tables/forecast_2027-01-01.md` (construction of the intervals).
- **Dependencies**: P1
- **Tags**: prediction intervals, calibration, coverage

## P3: Where ISTAT publishes a projection, counting the published months beats ISTAT's projected change from the same starting count

- **Statement**: For a one-year horizon, the months of the year already counted carry more information about a municipality's
  population than a cohort-component projection's change for that year, when both start from the same count.
- **Conditions**: The 2,354 units for which ISTAT publishes a base-2025 projection for every member municipality (provincial capitals
  and municipalities above 5,000 residents at 1 January 2025). ISTAT is taken rebased (`concepts.md`, "ISTAT projection rebased"):
  its projected change from 1 January 2026 to 1 January 2027 applied to ISTAT's provisional count at 1 January 2026, so that both
  forecasts start from the same count and the comparison is of the year's change only. ISTAT's projection as published is scored
  beside and does not decide. ISTAT made this projection from information to 2025 and did not design it as a one-year forecast;
  the comparison scores it on a use it was not made for. Untested: municipalities below 5,000 residents.
- **Sources**:
  - `5,000 residents at 1 January 2025, ISTAT's threshold of direct publication (with provincial capitals) ← logic/problem.md:22 «che superino i 5mila abitanti» [document https://demo.istat.it/app/?i=PPC p.1]`
  - `2,354 units with ISTAT's projection beside the forecast ← evidence/tables/istat_comparison.md:9 «| 1 | Rows with ISTAT's projection for every member municipality | 2,354 of 7,872 (13 of them groups) |» [result]`
  - `forecast minus ISTAT rebased: median +0.079%, median absolute 0.274% (difference between forecasts, not an error) ← evidence/tables/istat_comparison.md:13 «| 5 | Forecast minus ISTAT rebased, in % of ISTAT rebased: median; median absolute; quartiles | +0.079; 0.274; -0.190 and +0.343 |» [result]`
- **Status**: hypothesis
- **Verdict**: untested
- **Pre-stated**: in this file, 10 December 2026, before the outcome.
- **Checked by**: not checked.
- **Falsification criteria**: Refuted if, on the first published form and over the 2,354 units, the forecast's MedAPE is not below
  that of ISTAT rebased, or if the province-bootstrap 95% interval of the difference (forecast minus ISTAT rebased) does not lie
  entirely below zero. Supported otherwise. Outcome expected between mid-February and mid-April 2027; final form about December 2027,
  reported beside, with ISTAT as published.
- **Does not claim**: anything about ISTAT's projection at longer horizons, for which it was made, or about municipalities ISTAT does
  not publish.
- **Proof**: [E01, E03]
- **Evidence basis**: `../evidence/tables/istat_comparison.md`; columns `istat_projection_2027_01_01` and
  `istat_projection_2027_01_01_rebased` of `../evidence/tables/forecast_2027-01-01.csv`.
- **Dependencies**: P1
- **Tags**: official projections, ISTAT, cohort-component, benchmark
