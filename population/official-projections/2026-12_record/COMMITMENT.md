# Official population projections for Italy against outcomes: a record

Release of 10 December 2026. Working result, not peer reviewed. Produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person.

Published projected values of ISTAT (base years 2001 to 2025), Eurostat (EUROPOP) and the United Nations (World Population Prospects), median, central or baseline scenario, set against the values later observed, for years from one year after the base year to 2025.

| Quantity | Vintage-years compared | Observed below projected |
| --- | --- | --- |
| Total fertility rate | 37 (15 projections) | 33 (ISTAT 19 of 21, Eurostat 10 of 12, United Nations 4 of 4) |
| Births | 35 (6 projections) | 33 (ISTAT 20 of 22) |
| Deaths | 35 (6 projections) | 17 |
| Net migration with abroad | 40 (9 projections) | 15 |
| Population at 1 January | 79 (11 projections) | 47 |

Where ISTAT published a 90% interval for fertility (13 vintage-years, four projections), the observed value fell below the interval in 11.

Not claimed: why the projections ran high; anything on the quality of a producer's method.

![Fertility: each ISTAT projection and the observed values](evidence/figures/fertility_projected_and_observed.png)

In the figure, a projection for which only some years were published is drawn with straight lines between those years; such segments are not in the table or the counts.

## Files

| File | Rows | SHA-256 |
| --- | --- | --- |
| [`evidence/tables/vintage_years.csv`](evidence/tables/vintage_years.csv): each projection, quantity and year, with the projected value, bounds where published, and the observed value | 226 | `2dd410ee273f40a2ebc7e4ba5790384eefe2a57221c6918a987be36244fc7e63` |
| [`evidence/tables/counts.csv`](evidence/tables/counts.csv): the counts above, by producer | | |

Sources: ISTAT, population projections and demographic balance; Eurostat, EUROPOP; United Nations, World Population Prospects 2019, 2022, 2024.
