# itstats

Statistical outputs for Italy and its municipalities: forecasts and estimates released as working results, each set beside the official figure.

## Scope

This repository releases selected outputs of a research programme on the long-run trajectories of Italy's municipalities. The programme maintains an integrated dataset of public sources joined on the municipality and the year (census counts from 1861, the yearly and monthly demographic balance, public accounts and staff, elections, land use), and models estimated on it. The dataset and the models are held internally and may be published at a later date. What is released here is their output.

Every output is presented against the corresponding official statistic or projection, chiefly those of the Italian National Institute of Statistics (ISTAT): the same quantity, the same reference date, both figures in one table. Where an official forecast exists, its past vintages are also compared with what was later observed.

## Status of the results

The outputs are working results. Each has passed the programme's internal checks before release: estimation on earlier periods and evaluation on later ones, comparison with simple reference methods, and an independent rebuild of the main figures by an analyst who did not produce them. They have not been peer reviewed, and the underlying models are revised as the work proceeds. They are research output, and official statistics remain the reference for administrative use.

## Release protocol

1. **Deposit before the outcome.** A forecast is committed to this repository before the official figure it refers to is published. The commit timestamp is the record of issue.
2. **No revision in place.** A released file is not edited. A correction or a later version is added as a new file, and the earlier one remains.
3. **Stated evaluation.** Each output states in advance the official figure it will be compared with, the error measure, and the reference methods it is compared against.
4. **Scoring in the open.** When the official figure is published, the comparison is added to the same folder, whatever its result.

## Structure

Outputs are filed by theme, then by territorial scale, then by release:

```
<theme>/<scale>/<release>/
```

**Themes.** A theme is a field of measurement. The vocabulary is fixed here so that paths stay stable as outputs are added; a theme's folder is created with its first release.

| Theme | Covers |
| --- | --- |
| `population` | Resident population, births, deaths, migration, age structure, households |
| `economy` | Income, firms, employment |
| `housing` | House prices, transactions, the building stock and its use |
| `public-finance` | Municipal accounts, transfers, public investment, financial distress |
| `institutions` | Municipal staff, local government, elections |
| `land` | Land use and its change, land consumption, abandonment |

**Scales.** `national`, `regional`, `provincial`, `municipal`. Units carry ISTAT's territorial codes in force at the date of issue; a release that uses another vintage of codes says so. Material that spans scales, such as the record of official projections, sits beside the scale folders of its theme.

**Releases.** A release is named by its reference date and its kind: `2027-01-01_nowcast`, `2050_projection`. Kinds are `nowcast` (the reference period has begun or ended and the official figure is not yet published), `forecast` and `projection` (future periods; a projection states its assumptions as scenarios), `estimate` (a quantity with no official figure) and `record` (official forecasts against outcomes). A release folder holds:

- `README.md`: target, information used, evaluation fixed in advance, status;
- the data file, in CSV, one row per territorial unit and reference date, with the official comparator in the same row where one exists;
- `evaluation/`, added when the official figure is published.

**Index.** [`index.csv`](index.csv) lists every release in one table: theme, scale, release, kind, reference date, date of issue, official comparator and status. It is the machine-readable entry point to the repository.

Every data file states its reference date, its date of issue, the units of each column and the source of every official figure it contains.

## Outputs

| Path | Output | Compared with | Status |
| --- | --- | --- | --- |
| [`population/municipal/`](population/municipal/) | Resident population of every municipality at 1 January 2027 | ISTAT's demographic balance; ISTAT's municipal projections where published | In preparation; first release December 2026 |
| [`population/national/`](population/national/) | Population of Italy to 2050: births, deaths, migration and total, with intervals | ISTAT's national projection, median scenario | In preparation |
| [`population/regional/`](population/regional/) | The same by region | ISTAT's regional projections, median scenario | In preparation |
| [`population/official-projections/`](population/official-projections/) | Past official projections for Italy against observed births, fertility and population | ISTAT, Eurostat and United Nations vintages | In preparation |

## Sources

The outputs rest on public data, chiefly from ISTAT: the resident population at 1 January, the yearly and monthly demographic balance by municipality, the population censuses, and ISTAT's own population projections. Each output lists the sources it uses. The transformation of those sources and the models applied to them are not part of this repository.

## Citation

Cite an output by its folder, file name and commit date, for example:

> Pizzi, G. (2026). *itstats: statistical outputs for Italy and its municipalities*, `population/municipal/2027-01-01_nowcast`, release of [date]. https://github.com/gbrlpzz/itstats

## Rights

© 2026 Gabriele Pizzi. All rights reserved. The material may be read and cited. Reproduction, redistribution and reuse of the files, in whole or in part, require prior written permission. See [`LICENSE`](LICENSE).

## Contact

Gabriele Pizzi — gabriele@liminalfutures.com

