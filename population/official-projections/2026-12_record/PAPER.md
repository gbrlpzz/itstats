# Official population projections for Italy against outcomes: a record

Release of 10 December 2026. Working result, not peer reviewed. Produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person.

## What this is

A table of what official projections for Italy stated for a given year, beside what was later observed for that year. It covers the projections of ISTAT (base years 2001 to 2025), Eurostat (EUROPOP) and the United Nations (World Population Prospects) that could be recovered, for the total fertility rate, births, deaths, net migration with abroad and the population at 1 January.

Only values the producers published are compared. A year for which a projection gives no figure is not filled in. The scenario is each producer's median, central or baseline one.

## Results

| Quantity | Vintage-years compared | Observed below projected |
| --- | --- | --- |
| Total fertility rate | 37 (15 projections) | 33 |
| Births | 35 (6 projections) | 33 |
| Deaths | 35 (6 projections) | 17 |
| Net migration with abroad | 40 (9 projections) | 15 |
| Population at 1 January | 79 (11 projections) | 47 |

For the total fertility rate the count by producer is ISTAT 19 of 21, Eurostat 10 of 12, United Nations 4 of 4. Where ISTAT published a 90% interval for fertility (13 vintage-years, four projections), the observed value fell below the interval in 11.

Fertility and births were projected too high in nearly every case. Deaths show no direction. Net migration was more often projected too low. The population comparison uses today's revised counts, which differ from the counts the older projections started from.

![Fertility: each ISTAT projection and the observed values](evidence/figures/fertility_projected_and_observed.png)

In the figure, a projection for which only some years were published is drawn with straight lines between those years. Such segments are not in the table and not in the counts.

## Files

- `evidence/tables/vintage_years.csv`: one row per projection, quantity and year, with the projected value, the interval or scenario bounds where published, the observed value and its source revision.
- `evidence/tables/counts.csv`: the counts above, by producer.
- `logic/claims.md`: the claims and what would refute them.

## Limits

Observed values for 2025 are provisional. Yearly series of several older projections are no longer available online; for those, only the years stated in the release documents are compared. In ISTAT's base-2007 attachment, two rows for one area appear to carry exchanged scenario labels; those cells are not used here.

## Sources

ISTAT, population projections (release documents and data files by base year) and demographic balance, licence CC BY 3.0 IT. Eurostat, EUROPOP. United Nations, World Population Prospects 2019, 2022 and 2024, licence CC BY 3.0 IGO.
