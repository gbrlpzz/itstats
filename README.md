# itstats

A repository that timestamps statistical results for Italy and its municipalities: each forecast or estimate is committed here before the official figure it refers to is published, and is later scored against that figure.

The outputs are produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person. They are working results, not peer reviewed and not official statistics.

## Outputs

| Path | Output | Compared with | Status |
| --- | --- | --- | --- |
| [`population/municipal/2027-01-01_nowcast/`](population/municipal/2027-01-01_nowcast/) | Resident population of every municipality at 1 January 2027 | ISTAT's demographic balance; ISTAT's municipal projections (base 2025) where published | Released; issued 9 December 2026; awaiting ISTAT's figure |
| [`population/municipal/2027-01-01_nowcast_2/`](population/municipal/2027-01-01_nowcast_2/) | The same, second issue | ISTAT's demographic balance; the first issue | Released; issued 10 December 2026; awaiting ISTAT's figure |
| [`population/municipal/2026-01-01_projection_2036/`](population/municipal/2026-01-01_projection_2036/) | Resident population of every municipality at each 1 January 2027-2036, with ranges | ISTAT's demographic balance; ISTAT's municipal projections (base 2025) where published | Released; issued 10 December 2026; scored each year |
| [`population/national/`](population/national/) | Population of Italy to 2050: births, deaths, migration and total, with intervals | ISTAT's national projection, median scenario | In preparation |
| [`population/regional/`](population/regional/) | The same by region | ISTAT's regional projections, median scenario | In preparation |
| [`population/official-projections/2026-12_record/`](population/official-projections/2026-12_record/) | Past official projections for Italy against observed fertility, births, deaths, migration and population: counts | ISTAT, Eurostat and United Nations vintages | Released 10 December 2026 |

[`index.csv`](index.csv) lists every release in machine-readable form.

## Rules of release

1. A forecast is committed before its outcome is published. The commit timestamp is the record of issue.
2. A released file is not edited. A correction is a new file beside the old one.
3. Each release states in advance the official figure it will be compared with and what would refute it.
4. The scoring is added when the official figure is published, whatever its result.

## Layout

```
<theme>/<scale>/<release>/
```

Themes: `population`, `economy`, `housing`, `public-finance`, `institutions`, `land`. Scales: `national`, `regional`, `provincial`, `municipal`, with ISTAT's territorial codes in force at the date of issue. A release is named by its reference date and kind (`2027-01-01_nowcast`, `2050_projection`).

Each release has a `COMMITMENT.md`: what was issued and when, the test it will be put to, past performance, and the SHA-256 digests of the files issued. Full forecast tables are held privately and verified against their digests at scoring; a fixed sample and the summary results are public under `evidence/`.

## Sources

Public data, chiefly from ISTAT. The models, the methods, the code and the internal dataset are not part of this repository.

## Citation

> Pizzi, G. (2026). *itstats: statistical outputs for Italy and its municipalities*, `population/municipal/2027-01-01_nowcast`, release of [date]. https://github.com/gbrlpzz/itstats

## Rights

© 2026 Gabriele Pizzi. All rights reserved. The material may be read and cited; any other reuse requires prior written permission. See [`LICENSE`](LICENSE).

## Contact

Gabriele Pizzi — gabriele@liminalfutures.com
