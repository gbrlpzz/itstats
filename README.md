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

## Outputs

| Folder | Output | Compared with | Status |
| --- | --- | --- | --- |
| [`population/`](population/) | Resident population of every municipality at 1 January 2027 | ISTAT's demographic balance; ISTAT's municipal projections where published | In preparation; first release December 2026 |
| `national/` | Population of Italy and its regions to 2050: births, deaths, migration and total, with intervals | ISTAT's national and regional projections, median scenario | In preparation |
| `projection-record/` | Past official projections for Italy against observed births, fertility and population | ISTAT, Eurostat and United Nations vintages | In preparation |

## Sources

The outputs rest on public data, chiefly from ISTAT: the resident population at 1 January, the yearly and monthly demographic balance by municipality, the population censuses, and ISTAT's own population projections. Each output lists the sources it uses. The transformation of those sources and the models applied to them are not part of this repository.

## Citation

Cite an output by its folder, file name and commit date, for example:

> Pizzi, G. (2026). *itstats: statistical outputs for Italy and its municipalities*, `population/`, release of [date]. https://github.com/gbrlpzz/itstats

## Rights

© 2026 Gabriele Pizzi. All rights reserved. The material may be read and cited. Reproduction, redistribution and reuse of the files, in whole or in part, require prior written permission. See [`LICENSE`](LICENSE).

## Contact

Gabriele Pizzi — gabriele (at) liminalfutures.com
