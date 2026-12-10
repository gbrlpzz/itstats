# Population by municipality

## Target

The resident population of each Italian municipality at 1 January 2027, as it will be published by ISTAT in its demographic balance (*bilancio demografico*).

## What the release will contain

For every municipality in force at the date of issue: a point forecast of the resident population at 1 January 2027 and an interval around it, with the municipality's ISTAT code and name, and the population at 1 January 2026 from which the forecast starts. Where ISTAT publishes its own projection for the municipality (provincial capitals and municipalities above 5,000 residents), that figure is given in the same row.

## Information used

Public figures from ISTAT available on the day of issue: the resident population at 1 January 2026 and the monthly demographic balance of 2026 by municipality (births, deaths, changes of residence within Italy and from abroad), which ISTAT publishes about ten weeks after each month. The forecast therefore uses the months of 2026 already published and estimates the remainder of the year. The estimation method was developed and tested on earlier years and is internal.

## Evaluation, fixed in advance

- **Official figure:** ISTAT's resident population at 1 January 2027 by municipality, in its first published form and again in its final form.
- **Error measure:** the absolute percentage error of the forecast for each municipality; reported as the median across municipalities, overall and by population size class, with the share of municipalities whose published figure falls inside the stated interval.
- **Reference methods:** the population at 1 January 2026 carried forward unchanged; the continuation of each municipality's change over the preceding years; and ISTAT's municipal projection where one is published.

The comparison will be added to this folder when ISTAT publishes the figure.

## Releases

| Release | Issued | Status |
| --- | --- | --- |
| [`2027-01-01_nowcast/`](2027-01-01_nowcast/) | 2026-12-09T20:41:58Z | Released. Claims are `hypothesis` until ISTAT publishes the population at 1 January 2027 (first form expected February to April 2027; final form about December 2027) |

The release is an Agent-Native Research Artifact: start from its [`PAPER.md`](2027-01-01_nowcast/PAPER.md). The forecast table is [`evidence/tables/forecast_2027-01-01.csv`](2027-01-01_nowcast/evidence/tables/forecast_2027-01-01.csv).
