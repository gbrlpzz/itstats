---
title: "Resident population of every Italian municipality at 1 January 2027: a forecast issued on 9 December 2026"
authors: ["Gabriele Pizzi"]
year: 2026
venue: "itstats working result"
doi: "none"
ara_version: "1.0"
domain: "small-area population forecasting; official statistics of Italy"
keywords: [population forecast, nowcast, municipalities, Italy, monthly demographic balance, ISTAT, small-area forecasting, prediction intervals]
claims_summary:
  - "P1: Against ISTAT's first published population at 1 January 2027, the forecast's median absolute percentage error across municipalities will be below that of the 1 January 2026 population carried forward and below that of each municipality's recent trend continued (LIN/EXP and a damped trend)."
  - "P2: Between 75% and 85% of municipalities' published figures will fall inside the stated 80% interval."
  - "P3: For the 2,354 units where ISTAT publishes a projection for every member, the forecast's median error will be below that of ISTAT's base-2025 projection rebased to the 1 January 2026 population."
abstract: "The resident population of every Italian municipality at 1 January 2027 is forecast from ISTAT's provisional population at 1 January 2026, the net change of January-August 2026 published in ISTAT's monthly demographic balance, and, for September-December, the mean change of the same months in 2024 and 2025. The forecast was issued at 2026-12-09T20:41:58Z for 7,872 units covering the 7,894 municipalities in force, with an 80% interval from the rule's past errors and, for 2,354 units, ISTAT's base-2025 projection beside it. On outcomes held back until the method was fixed, the same rule had a median error of 0.397% on 1 January 2024 and 2025 against 0.597% for the best rule standing at 1 January; those scores used monthly figures revised after the issue dates. The release states in advance how it will be scored against ISTAT's figure, first as published and then in final form; its three claims remain hypotheses until then."
---

# Resident population of every Italian municipality at 1 January 2027: a forecast issued on 9 December 2026

## Overview

**What is forecast.** The resident population of each Italian municipality at 1 January 2027, as ISTAT will publish it. Municipalities
that exchanged territory with each other are forecast together, as one unit, and listed with their member codes.

**From what information.** Figures public on 9 December 2026: ISTAT's provisional population at 1 January 2026, the births, deaths
and changes of residence of January-August 2026 from ISTAT's monthly demographic balance, and the same flows for September-December
2024 and 2025. The forecast adds the eight published months to the population at 1 January 2026 and fills the four missing months
with the mean of the same months in the two previous years. An 80% interval is given for each unit from the rule's errors in earlier
years. A gradient-boosted model on the same months is published beside it as a secondary output. Where ISTAT publishes its own
projection for 1 January 2027 (base 1 January 2025; provincial capitals and municipalities above 5,000 residents), it is given in the
same row, as published and rebased to the population at 1 January 2026.

**Issued when.** 2026-12-09T20:41:58Z, before ISTAT publishes any population for 1 January 2027.

**How it will be scored.** Against ISTAT's population at 1 January 2027 by municipality, first in the form ISTAT publishes first
(expected between February and April 2027), then in final form with the census adjustment (expected about December 2027). The error
is the median absolute percentage error across municipalities. The forecast is compared with the population at 1 January 2026
carried forward, two continuations of each municipality's recent trend, and ISTAT's projection; the share of published figures inside
the 80% intervals is counted. The criteria are in `logic/claims.md` and the plan in `logic/experiments.md`; the scoring will be added
to `evidence/results/` whatever its result.

**Past performance of the method.** On the outcomes of 1 January 2024 and 2025, held back until the method was fixed and rebuilt by a
second analyst, the same rule's median error was 0.397% against 0.597% for the best rule standing at 1 January. Those scores used
monthly figures revised after each issue date, so they describe the method, not this forecast. Models that forecast from 1 January
alone did not beat a damped trend by the margin set in advance (`trace/exploration_tree.yaml`).

## Layer Index

### Cognitive Layer (`/logic`)
| File | Description |
|------|-------------|
| [problem.md](logic/problem.md) | The question, the official projection it is set against, observations O1-O4, gap, assumptions |
| [claims.md](logic/claims.md) | 3 falsifiable claims (P1-P3), each `hypothesis` until ISTAT publishes, with its refutation criterion and the date the outcome is expected |
| [concepts.md](logic/concepts.md) | 14 terms: the two forms of the outcome, the rule, the references, the error measures |
| [experiments.md](logic/experiments.md) | 3 experiments: the declared scoring (E01), the past evaluation (E02), ISTAT's projection placed beside (E03) |
| [solution/constraints.md](logic/solution/constraints.md) | Boundary conditions and limits, including the 19 units of exchanged territory |
| [related_work.md](logic/related_work.md) | ISTAT's projections and the small-area forecasting literature |

### Data (`/data`)
| File | Description |
|------|-------------|
| [dataset.md](data/dataset.md) | The public sources by name, address and date of release |

### Exploration Graph (`/trace`)
| File | Description |
|------|-------------|
| [exploration_tree.yaml](trace/exploration_tree.yaml) | 10-node record: 1 question, 3 experiments, 4 decisions, 2 dead ends |

### Evidence (`/evidence`)
| File | Description |
|------|-------------|
| [README.md](evidence/README.md) | Index of 5 tables mapped to the claims; `results/` to be added at scoring |
