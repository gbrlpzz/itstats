# Resident population of every municipality, 1 January 2027 to 1 January 2036: projection

Issued 2026-12-10T11:41:54Z. Working result, not peer reviewed. Produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person.

A projection by age and sex for each municipality, issued from the population of 1 January 2026 for each 1 January from 2027 to 2036, with 80% and 95% ranges; totals by age group (0-14, 15-64, 65+) for 2031 and 2036. An earlier issue of the same day (2026-12-10T08:05:47Z) was not released: its ranges were too narrow.

## Files

The full tables are held privately; their digests are published so that the files disclosed at scoring can be verified to be the ones issued. A fixed sample and summary figures are public.

| File | Rows | SHA-256 |
| --- | --- | --- |
| Full projection for each of 7,872 municipal units, 2027-2036, with 80% and 95% ranges (held privately) | 78,720 | `9988499ba8a4640e0bf0e9f40691f4ff3b74ce5720ec481ee15f9a200f23b4b4` |
| Age groups 0-14, 15-64, 65+ for each unit, 2031 and 2036, with ranges (held privately) | 47,232 | `f86b3cfc242c5a864f6a78ac1a181cf0de47234bdc154ddfee7d3bb6ad891887` |
| The two reference forecasts of test 1, computed now from the same starting year (held privately) | 78,720 | `25d2151a7e71269c949e8a78cccf1a8e4205f50529af50200d8a662a440052c6` |
| The units of test 3 (held privately) | 2,353 | `6aecd4eca34d21d74673309869c85d0e547cf6b6768a711ba34fdb7cd4665f69` |
| [`evidence/tables/projection_sample.csv`](evidence/tables/projection_sample.csv): 200 units of the full projection, all years | 2,000 | `1544b9a95d8966b9949f3a6fcfb61d3eb68439a48bfdd7383c1b5ab28a5f0499` |
| [`evidence/tables/summary.csv`](evidence/tables/summary.csv): national totals, shares, medians by size class | 42 | `4cbf8cbdea756838637d09edf11e66963371a37d173d3ccb94fb865e425ce86b` |

The sample: four size classes by population at 1 January 2026 (under 1,000; 1,000-4,999; 5,000-9,999; 10,000 and over); `numpy.random.default_rng(20261210)`; for each class in that order, `choice(n, 50, replace=False)` over the class's units in the full file's row order.

Headline: the municipal projections sum to 58,435,045 residents at 1 January 2031 and 57,643,350 at 1 January 2036; 77.6% of municipal units are smaller in 2036 than in 2026.

## Past performance

Forecasts made in the past by the same model, scored against ISTAT's counts at 1 January 2024-2026 (three starting years per horizon). Error: absolute percentage error of a municipality's population, after scaling the forecasts to the actual national total.

Ten years ahead (forecasts from 2014, 2015 and 2016: one decade window):

| Size | Units x starts | Median | 90th percentile | Missed by more than 10% | Damped trend: median | 90th | >10% |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <1k | 5,610 | 4.8% | 13.0% | 18.4% | 7.0% | 19.8% | 35.0% |
| 1k-5k | 10,766 | 2.9% | 7.7% | 4.3% | 3.9% | 10.3% | 10.8% |
| 5k-10k | 3,566 | 2.3% | 5.7% | 1.1% | 2.7% | 6.7% | 2.2% |
| 10k+ | 3,674 | 2.0% | 5.2% | 1.0% | 2.2% | 5.7% | 1.2% |
| all | 23,616 | 2.9% | 8.5% | 6.6% | 3.7% | 11.8% | 13.7% |

Five years ahead (forecasts from 2019, 2020 and 2021):

| Size | Units x starts | Median | 90th percentile | Missed by more than 10% | Damped trend: median | 90th | >10% |
| --- | --- | --- | --- | --- | --- | --- | --- |
| <1k | 5,888 | 3.2% | 9.1% | 7.4% | 3.5% | 9.6% | 8.7% |
| 1k-5k | 10,592 | 1.9% | 5.1% | 0.8% | 2.0% | 5.1% | 0.8% |
| 5k-10k | 3,535 | 1.4% | 3.6% | 0.3% | 1.4% | 3.7% | 0.3% |
| 10k+ | 3,601 | 1.2% | 3.2% | 0.2% | 1.2% | 3.2% | 0.1% |
| all | 23,616 | 1.9% | 5.7% | 2.3% | 2.0% | 5.9% | 2.6% |

Median error at one, two and three years: 0.58%, 0.92%, 1.25% (damped trend 0.59%, 0.96%, 1.28%).

On ten-year windows ending 2017-2022 the gain over the references that could be fitted was 2-11%, smaller than on the window above. At one to three years the projection was level with ISTAT's municipal projections started from the true count, on the municipalities ISTAT publishes; there is no ten-year comparison with ISTAT.

Age groups, median error (each group scaled to its national total), five years: 0-14: 4.66% (age shares held 5.74%, the group's own damped trend 5.66%) | 15-64: 2.25% (age shares held 2.73%, the group's own damped trend 2.81%) | 65+: 1.95% (age shares held 3.46%, the group's own damped trend 2.98%). Ten years: 0-14: 7.50% (age shares held 8.82%, the group's own damped trend 9.77%) | 15-64: 3.43% (age shares held 4.75%, the group's own damped trend 5.23%) | 65+: 2.49% (age shares held 6.65%, the group's own damped trend 5.87%).

Ranges: share of past outcomes inside the 80% range, each starting year left out in turn from the ranges' own construction (averaged over the starting years): 1 year 80%, 2 years 80%, 3 years 79%, 5 years 78%, 10 years 79%; by size class at ten years <1k 80%, 1k-5k 79%, 5k-10k 79%, 10k+ 79%. For the 95% range: 95%, 95%, 95%, 94%, 95%. A single starting year can fall well outside these averages: the lowest share for one starting year was 63%.

## What will be tested

Outcome: ISTAT's resident population of each municipal unit at 1 January of each year 2027-2036, in its first published form; the final form is reported beside. The decisive years are **1 January 2031** (five years) and **1 January 2036** (ten years); every intermediate year is scored by the same rules and reported, whatever its result.

1. **Against simple references.** References: the damped trend and the ten-year trend (the change of 2016-2026 continued), both computed from 1 January 2026 and sealed above. Error: median absolute percentage error over all units, each forecast scaled to the actual national total. Refuted for a year if the projection's median error is not below each reference's, or if for either of them the 95% interval of the difference, resampling provinces, does not lie entirely below zero.
2. **Ranges.** Refuted for a year if the share of units whose outcome lies within the 80% range is below 70% or above 90%. The share inside the 95% range is reported beside.
3. **Against ISTAT.** On the 2,353 municipal units covered by the 2,374 comuni for which ISTAT publishes its projection with base 1 January 2025 (units whose ISTAT count for 2026 is within 3% of the actual count), compared two ways: ISTAT's projection as published, and ISTAT's projected change from 2026 applied to the actual count of 1 January 2026. Error: median absolute percentage error, unscaled. Refuted for a year if the projection's median error is not below ISTAT's, or if the 95% interval of the difference, resampling provinces, does not lie entirely below zero. ISTAT produces projections for all municipalities but publishes only those over 5,000 residents; the others are reserved to bodies of the national statistical system, so this test covers the published comuni only. ISTAT's projection was made one year earlier than this one.

The scoring is added here when ISTAT publishes, whatever its result.

## Sources

Elaborazione su dati Istat, non avallata da Istat: population, births, deaths and rates by age from ISTAT, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Classification of inner areas: Dipartimento per le politiche di coesione, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/it/).
