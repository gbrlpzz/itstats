# Experiments

Declared plans. Results are in `../evidence/`; the scoring of E01 will be added to `../evidence/results/` when ISTAT publishes.

## E01: Scoring the issued forecast against ISTAT's population at 1 January 2027 (declared in advance)

- **Verifies**: P1, P2, P3
- **Evidence**: pending (`../evidence/results/`, to be added after ISTAT publishes); the forecast scored is
  `../evidence/tables/forecast_2027-01-01.csv`
- **Run**: the forecast was produced by the counted-months rule on 9 December 2026 and issued at 2026-12-09T20:41:58Z; the scoring will
  be run once on each form of the outcome
- **Setup**:
  - Model: the counted-months rule (released); the months model (secondary, reported beside)
  - Hardware: a laptop, single thread
  - Dataset: 7,872 units covering the 7,894 municipalities in force on 9 December 2026; outcome ISTAT's resident population at
    1 January 2027 (first published form, then final form)
  - System: none (arithmetic on published figures)
- **Procedure**:
  1. When ISTAT publishes the December 2026 monthly balance, take the end-of-December population of every municipality in force on
     the date of issue; sum the members of each group. A municipality merged or recoded after the date of issue is mapped back to the
     codes of the release through ISTAT's list of territorial changes.
  2. Compute the references of P1 from the public data as they stood on 9 December 2026 (carry-forward; LIN/EXP over 2016-2026;
     damped trend with k and φ chosen on one-year forecasts from starts 2012-2025), and ISTAT rebased and as published for P3.
  3. Score P1, P2 and P3 by the criteria in `claims.md`; report each also by size class (under 1,000; 1,000-5,000; 5,000-10,000;
     10,000 and over) and by macro-area (North-West, North-East, Centre, South, Islands), without changing the deciding figures.
  4. Repeat on the final form when ISTAT publishes it; report beside.
- **Metrics**: MedAPE (% of population); differences in percentage points with province-bootstrap 95% intervals; coverage of the 80%
  intervals (% of units); signed median error (bias)
- **Expected outcome**:
  - The forecast's MedAPE is below that of carry-forward, LIN/EXP, the damped trend and ISTAT rebased
  - The 80% intervals cover the outcome for between 75% and 85% of units
- **Baselines**: carry-forward; LIN/EXP; damped trend; ISTAT's base-2025 projection, rebased and as published; the months model
- **Dependencies**: none

## E02: Past evaluation of the method on outcomes held back (1 January 2024, 2025, 2026)

- **Verifies**: P1
- **Evidence**: `../evidence/tables/past_evaluation.md`
- **Run**: the evaluation of 9 December 2026, run once after the method was fixed; rebuilt by a second analyst from the source tables
  with independent code
- **Setup**:
  - Model: the counted-months rule; the months model; rules standing at 1 January (carry-forward was not among them: the past
    references were the damped trend, LIN/EXP, the previous year's change continued, and a model of age structure); start-of-year
    models
  - Hardware: a laptop, single thread
  - Dataset: 7,872 units; forecasts of 1 January 2024, 2025 and 2026 issued as on 31 December of the previous year with January-August
    counted
  - System: references and models refitted at each origin on data ending by it
- **Procedure**:
  1. Fix the rule, the references and the decision rule in advance; keep the outcomes of 2024-2026 closed.
  2. Open the outcomes once and score.
  3. Rebuild the main figures independently; report 2026 apart because its provisional outcome is built from the same months.
- **Metrics**: MedAPE (%); differences in points with province-bootstrap 95% intervals
- **Expected outcome**:
  - The counted-months rule is below the best rule standing at 1 January in each year
- **Baselines**: damped trend; LIN/EXP; previous year's change; age-structure model
- **Limits**: past performance of the method, not of this forecast: the months used were ISTAT's final figures for 2023-2024 and the
  provisional figures of 9 December 2026 for 2025, not those available on each 31 December; scores were taken after scaling every
  method to the observed national total, which is not known on 31 December (the released forecast is not scaled); carry-forward
  itself was not scored.
- **Dependencies**: none

## E03: Placing ISTAT's projection beside the forecast

- **Verifies**: P3
- **Evidence**: `../evidence/tables/istat_comparison.md`; columns `istat_*` of `../evidence/tables/forecast_2027-01-01.csv`
- **Run**: on 10 December 2026, from ISTAT's base-2025 files as downloaded on 9 December 2026
- **Setup**:
  - Model: none
  - Hardware: a laptop
  - Dataset: ISTAT's projection for 2,374 municipalities, years 2026 and 2027, all ages
  - System: base read from each file's title and first year; codes of 1 January 2025 put on the codes in force through ISTAT's table
    of the Sardinian recoding
- **Procedure**:
  1. Read the all-ages population for 1 January 2026 and 2027 from each regional file.
  2. Place it beside each unit whose members are all published; sum for groups; leave partial groups blank.
  3. Rebase as defined in `concepts.md`.
- **Metrics**: number of units; differences between the two forecasts (descriptive only)
- **Expected outcome**:
  - Every unit with all members published carries ISTAT's figure; no ISTAT figure is of another base
- **Baselines**: none
- **Dependencies**: none
