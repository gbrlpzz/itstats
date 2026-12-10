# itstats

Statistical outputs for Italy and its municipalities: forecasts and estimates produced by an automated research laboratory and released as working results, each set beside the official figure.

## Scope

This repository releases selected outputs of a research programme on the long-run trajectories of Italy's municipalities. The programme maintains an integrated dataset of public sources joined on the municipality and the year (census counts from 1861, the yearly and monthly demographic balance, public accounts and staff, elections, land use), and models estimated on it. The dataset and the models are held internally and may be published at a later date. What is released here is their output, in the form of research artifacts: each release states its claims, the evaluation fixed in advance, the evidence, and the record of what was tried, in place of a narrative paper.

Every output is presented against the corresponding official statistic or projection, chiefly those of the Italian National Institute of Statistics (ISTAT): the same quantity, the same reference date, both figures in one table. Where an official forecast exists, its past vintages are also compared with what was later observed.

## How the outputs are produced

The outputs are produced by a research dark factory: an automated laboratory in which AI agents fetch and curate the data, write and run the analyses, check one another's work, and compile and publish the releases. A person sets its direction and supervises it, loosely: he chooses the questions, sets the rules the system works under, and reads its reports. He does not write the code or the text, and he does not review each release before it is published.

Within the system the work is divided so that no agent certifies its own result. An agent that builds a dataset does not review it; an agent that produces a result does not check it. Before a release, the main figures are rebuilt from the data by a second agent that has not seen the first one's code, the evaluation is fixed in writing before the outcome is read, and the release is scanned for consistency with the file that was issued. These are the system's own controls. They are described here so that a reader can weigh the outputs accordingly; they are not a substitute for external review.

## Status of the results

The outputs are working results. They have passed the internal controls above and have not been peer reviewed. Releases are published automatically once those controls pass. The models and the data behind them are revised as the work proceeds, and a release may contain errors that the controls did not catch; corrections are published as new files beside the old ones. Official statistics remain the reference for administrative use. Reports of errors are welcome at the address below.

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

**Releases.** A release is named by its reference date and its kind: `2027-01-01_nowcast`, `2050_projection`. Kinds are `nowcast` (the reference period has begun or ended and the official figure is not yet published), `forecast` and `projection` (future periods; a projection states its assumptions as scenarios), `estimate` (a quantity with no official figure) and `record` (official forecasts against outcomes).

Each release is published as an Agent-Native Research Artifact (ARA, schema 1.0; [specification](https://github.com/ARA-Labs/Agent-Native-Research-Artifact), [arXiv:2604.24658](https://arxiv.org/abs/2604.24658)): a structured directory in place of a narrative paper, readable by a person from its first file and by a program throughout.

```
<release>/
  PAPER.md                      entry point: what the release is, its claims in one line each, an index of the files
  logic/
    problem.md                  the question, and the official figure or method it is set against
    claims.md                   falsifiable claims, each with its conditions, its status and what would refute it
    concepts.md                 definitions of the terms used
    experiments.md              the evaluation as declared in advance
    solution/constraints.md     assumptions and limits
    related_work.md             the official and published work the release depends on or is compared with
  data/dataset.md               the public sources used, with their dates of publication
  trace/exploration_tree.yaml   what was tried, what was abandoned, what was decided, in order
  evidence/
    README.md                   which file supports which claim
    tables/  figures/           the released figures, with the official comparator in the same row
    results/                    added when the official figure is published: the scoring
```

A claim's status is `hypothesis` until the official figure is published and the scoring is added; it then becomes `supported` or `refuted`. The release's data files are in `evidence/`. The code and the internal dataset are not part of a release; `data/dataset.md` names the public sources from which the figures derive.

**Index.** [`index.csv`](index.csv) lists every release in one table: theme, scale, release, kind, reference date, date of issue, official comparator and status. It is the machine-readable entry point to the repository.

Every data file states its reference date, its date of issue, the units of each column and the source of every official figure it contains.

## Outputs

| Path | Output | Compared with | Status |
| --- | --- | --- | --- |
| [`population/municipal/2027-01-01_nowcast/`](population/municipal/2027-01-01_nowcast/) | Resident population of every municipality at 1 January 2027 | ISTAT's demographic balance; ISTAT's municipal projections (base 2025) where published | Released; issued 9 December 2026; awaiting ISTAT's figure |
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

