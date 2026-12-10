# Claims

## C1. Observed fertility was below the projected value in 33 of 37 published vintage-years
- Scope: total fertility rate, Italy; median, central or baseline scenario; years from one year after the base year to 2025; ISTAT 19 of 21, Eurostat 10 of 12, United Nations 4 of 4.
- Evidence: `evidence/tables/vintage_years.csv`, rows with `variable = tfr`.
- Refuted if: a recount of the published values in the producers' documents gives a different count.

## C2. Where ISTAT published a 90% interval for fertility, the observed value fell below it in 11 of 13 vintage-years
- Scope: ISTAT base years 2016, 2017, 2018 and 2021.
- Evidence: rows with `interval_kind = 90% interval`.
- Refuted if: the interval bounds in ISTAT's files differ from those in the table.

## C3. Observed births were below the projected value in 33 of 35 published vintage-years
- Scope: ISTAT 20 of 22, Eurostat 9 of 9, United Nations 4 of 4.
- Evidence: rows with `variable = births`.

## C4. Deaths and net migration show no such one-sided error
- Deaths: observed below projected in 17 of 35. Net migration with abroad: observed below projected in 15 of 40.

## Not claimed
- Nothing on why the projections ran high.
- Nothing on the quality of a producer's method: a count of signs is not a score of accuracy.
- The population comparison is descriptive: older projections started from counts that were later revised.
