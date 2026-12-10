# Related work

## RW01: ISTAT, *Previsioni comunali della popolazione*, base 1/1/2025
- **DOI**: none; https://demo.istat.it/app/?i=PPC (retrieved 9 December 2026); methodological note
  https://www.istat.it/wp-content/uploads/2026/08/Nota-metodologica-previsioni-demografiche-comunali.pdf
- **Type**: baseline (the official projection placed beside the forecast; P3)
- **Delta**:
  - What changed: a one-year forecast for every municipality, issued in December from the months already counted, set beside ISTAT's
    projection for the 2,374 municipalities it publishes.
  - Why: ISTAT's projection is the official reference, but it is released about nineteen months after its base and is published for
    provincial capitals and municipalities above 5,000 residents only.
- **Claims affected**: P3
- **Adopted elements**: the median scenario, total population at 1 January 2026 and 2027; ISTAT's codes.

## RW02: ISTAT, earlier vintages of the municipal projections (bases 2020-2024)
- **DOI**: none; ISTAT, *Previsioni comunali della popolazione 2020-2030*, methodological note (2021); archived copies of the
  vintages' pages and files
- **Type**: background
- **Delta**:
  - What changed: nothing is scored here; the vintages establish the production lags (19 to 23 months after the base) and the
    thresholds of publication (30,000 residents for base 2020, 20,000 for base 2021, 5,000 from base 2022).
  - Why: they fix what a user of official municipal forecasts has at hand on a given date.
- **Claims affected**: P3 (context)
- **Adopted elements**: the cohort-component, top-down design (municipal inputs distributed from the regional projections), median
  only.

## RW03: Wilson, Grossman and Temple, *International Journal of Forecasting* (accepted manuscript)
- **DOI**: not recorded
- **Type**: baseline
- **Delta**:
  - What changed: their benchmark LIN/EXP (linear extrapolation if the population grew over the base period, exponential if it
    shrank) and their error measures applied to Italian municipalities at one year.
  - Why: the reference a small-area forecast must beat to be believed.
- **Claims affected**: P1
- **Adopted elements**: LIN/EXP; MedAPE, MAPE, MALPE.

## RW04: Grossman, Bandara, Wilson and Kirley, 2022, *Computers, Environment and Urban Systems*
- **DOI**: not recorded (accepted version read in full)
- **Type**: baseline
- **Delta**:
  - What changed: the published LIN/EXP and a global gradient-boosted model, as in their study of Australian small areas, used here
    beside a rule that adds the counted months; in their study LIN/EXP beat the global model at five years (MedAPE 3.30 against 3.84,
    Table 7).
  - Why: a learned model must be shown against the simple rule using the same information.
- **Claims affected**: P1; the months model (secondary output)
- **Adopted elements**: MedAPE as headline; one model across all series.

## RW05: Wilson, Grossman, Alexander, Rees and Temple, 2022, *Population Research and Policy Review* 41:865-898
- **DOI**: 10.1007/s11113-021-09671-6
- **Type**: bounds
- **Delta**:
  - What changed: a forecast that adds current information (the counted months) rather than covariates to extrapolation.
  - Why: the review reports that covariate regressions did not beat extrapolation for sub-county populations (pp. 19-20) and warns
    against machine learning without simple benchmarks (p. 29).
- **Claims affected**: P1
- **Adopted elements**: simple benchmarks in every comparison; errors by size class.

## RW06: Weber, 2020, *Comparative Population Studies* 45:143-178
- **DOI**: not recorded
- **Type**: bounds
- **Delta**:
  - What changed: a time hold-out of the same municipalities in place of a random split.
  - Why: migration, the component that decides small places, was only partly forecastable in German municipalities, with shifts of
    regime (p. 164).
- **Claims affected**: P1 (why the months already counted matter most)
- **Adopted elements**: the expectation that the error is mostly migration.

## Further citations without a technical delta
- Chi 2009 (*Demography* 46(2):405-427, 10.1353/dem.0.0059) and Chi and Voss 2011: covariate models of sub-county population, read
  through RW05.
- Makridakis, Spiliotis and Assimakopoulos 2018, 2022 (M4 and M5 competitions): combinations and global gradient-boosted models in
  many-series forecasting.
- Rees and Wilson 2023 (10.1007/s11113-023-09839-2); Baker, Swanson and Tayman 2021: cohort-component and Hamilton-Perry methods for
  small areas.
- United States Census Bureau, subcounty population estimates; Office for National Statistics, dynamic population model: statistical
  offices that carry administrative flows up to the date of release, the nearest practice to the counted-months rule.

## Not searched
A systematic search for published forecasts of municipal population from monthly registers has not been made; the claims make no
statement of priority.
