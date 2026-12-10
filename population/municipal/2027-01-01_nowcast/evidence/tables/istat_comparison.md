# The released forecast beside ISTAT's projection for 1 January 2027 (derived table, descriptive)

Computed on the date of release from `forecast_2027-01-01.csv`. These are differences between two forecasts of the same quantity,
made before the outcome; they say nothing about which will be closer. Claim P3 (`../../logic/claims.md`) states the comparison
that will decide.

| Row | Quantity | Value |
| --- | --- | --- |
| 1 | Rows with ISTAT's projection for every member municipality | 2,354 of 7,872 (13 of them groups) |
| 2 | Their population at 1 January 2026 | 49,152,805 persons (83.4% of the total) |
| 3 | ISTAT comuni with a base-2025 projection | 2,374 |
| 4 | Forecast minus ISTAT as published, in % of ISTAT: median; median absolute; quartiles | +0.078; 0.497; -0.397 and +0.583 |
| 5 | Forecast minus ISTAT rebased, in % of ISTAT rebased: median; median absolute; quartiles | +0.079; 0.274; -0.190 and +0.343 |
| 6 | ISTAT's provisional count at 1 January 2026 minus ISTAT's projection for that date, in % of the projection: median; median absolute | +0.006; 0.302 |
| 7 | Share of rows where ISTAT rebased falls inside the forecast's 80% interval | 65.8% |

Base of every ISTAT figure: read from ISTAT's files themselves, each titled "Popolazione per sesso e classi quinquennali di età al
1° gennaio, anni 2025/2050, scenario mediano" with first year 2025 (20 regional files), and from ISTAT's page, which states "Base
1/1/2025".
