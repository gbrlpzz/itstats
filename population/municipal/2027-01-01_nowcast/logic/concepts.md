# Concepts

## Resident population
- **Notation**: P(u, t), persons
- **Definition**: The population registered as resident in municipality u on date t (*popolazione residente*), as published by ISTAT.
- **Boundary conditions**: ISTAT publishes it in two forms (see the next two terms). All dates here are 1 January.
- **Related concepts**: First published form, Final form, Census adjustment

## First published form
- **Notation**: P_first(u, 1 January 2027)
- **Definition**: ISTAT's provisional resident population of a municipality at a date, first published as the end-of-December
  population of the monthly demographic balance: the population at 1 January of the previous year plus the twelve provisional
  months of births, deaths and changes of residence, before the census adjustment.
- **Boundary conditions**: Revised later; it differs from the final form by the census adjustment and by revisions of the months.
- **Related concepts**: Final form, Census adjustment, Monthly demographic balance

## Final form
- **Notation**: P_final(u, 1 January 2027)
- **Definition**: ISTAT's resident population at the same date after the census adjustment for the previous year, published with
  the final demographic balance of that year.
- **Boundary conditions**: ISTAT's final monthly files carrying the final form for 1 January 2025 are dated 18 December 2025; a
  similar date is expected for 1 January 2027 (about December 2027), not known.
- **Related concepts**: First published form, Census adjustment

## Census adjustment
- **Notation**: —
- **Definition**: The yearly correction ISTAT applies to the municipal population from the permanent census (*aggiustamento
  statistico*), separate from births, deaths and changes of residence.
- **Boundary conditions**: In 2024 and 2025 it was nonzero in about 6,500 units, with a median size of 0.12% of population
  (`evidence/tables/past_evaluation.md`, row 8).
- **Related concepts**: Final form

## Monthly demographic balance
- **Notation**: —
- **Definition**: ISTAT's monthly table, by municipality, of the population at the start and end of the month, births, deaths,
  registrations and cancellations from and to other municipalities and abroad (*Bilancio demografico mensile*, dataset D7B).
- **Boundary conditions**: Published about ten weeks after the month (observed lags 49-105 days, median 73); provisional until the
  final release for the year. On 9 December 2026 the latest month published was August 2026.
- **Related concepts**: Counted-months rule

## Unit
- **Notation**: u
- **Definition**: A municipality in force on the date of issue, or a group of municipalities that exchanged territory with each other,
  forecast as one so that the past series of the unit has a constant territory. 7,872 units cover the 7,894 municipalities in force; 19 units are groups of 2-4 municipalities.
- **Boundary conditions**: A group's population is the sum of its members'. The forecast is given for the group, not for each member.
- **Related concepts**: Resident population

## Counted-months rule (the released forecast)
- **Notation**: F(u) = P(u, 1 Jan 2026) + N(u, Jan-Aug 2026) + ½ [N(u, Sep-Dec 2024) + N(u, Sep-Dec 2025)]
- **Definition**: The population at the last count plus the net change of the months already published in the forecast year plus,
  for the months not yet published, the mean net change of the same months in the two previous years. N = births − deaths +
  registrations from other municipalities and from abroad − cancellations to other municipalities and abroad.
- **Boundary conditions**: Registrations and cancellations "for other reasons" are not in N. Not scaled to any national total.
- **Related concepts**: Monthly demographic balance, Months model

## Months model
- **Notation**: —
- **Definition**: A gradient-boosted regression model (LightGBM) that predicts the year's change of a unit from its counted months
  and its recent history, trained on the forecasts of earlier years whose outcomes are known.
- **Boundary conditions**: Released as a secondary output, not as the forecast.
- **Related concepts**: Counted-months rule

## Damped trend
- **Notation**: ŷ = φ · h · g_k
- **Definition**: The forecast log change over h years as φ times h times g_k, the unit's mean yearly log change over the previous k
  years; k ∈ {1, 2, 3, 5, 10} and φ ∈ {0, 0.05, ..., 1.2} chosen by the lowest MedAPE on one-year forecasts whose outcomes are known.
- **Boundary conditions**: A common extrapolation; no published source fixes these parameter sets.
- **Related concepts**: LIN/EXP, Carry-forward

## LIN/EXP
- **Notation**: —
- **Definition**: Extrapolation of the unit's change over the previous ten years: linear if the population grew over the ten years,
  exponential if it shrank (Wilson, Grossman and Temple; Grossman et al. 2022).
- **Boundary conditions**: Ten-year base, or the longest base of at least five years.
- **Related concepts**: Damped trend

## Carry-forward
- **Notation**: F(u) = P(u, 1 Jan 2026)
- **Definition**: The population at the last count taken unchanged as the forecast.
- **Boundary conditions**: —
- **Related concepts**: Damped trend

## ISTAT projection rebased
- **Notation**: P_ISTAT,reb(u, 2027) = P(u, 1 Jan 2026) × P_ISTAT(u, 2027) / P_ISTAT(u, 2026)
- **Definition**: ISTAT's projected change from 1 January 2026 to 1 January 2027 (median scenario, base 1 January 2025) applied to
  ISTAT's provisional count at 1 January 2026. It removes the part of ISTAT's error that comes from its projected starting point.
- **Boundary conditions**: Defined where ISTAT publishes the municipality (for a group, every member, summed).
- **Related concepts**: Resident population

## MedAPE
- **Notation**: median over u of |F(u) − P(u)| / P(u) × 100
- **Definition**: Median absolute percentage error across units, in percent of the unit's population.
- **Boundary conditions**: Every unit counts once, whatever its size.
- **Related concepts**: Coverage of an interval

## Coverage of an interval
- **Notation**: —
- **Definition**: The share of units whose published population falls between the lower and upper bound of the stated 80% interval,
  bounds included.
- **Boundary conditions**: —
- **Related concepts**: MedAPE
