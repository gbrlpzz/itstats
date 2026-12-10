# Problem Specification

**The question.** What will ISTAT publish as the resident population of each Italian municipality at 1 January 2027, and can a
forecast issued in December 2026, from the information public on that day, come closer to it than the reference methods available,
including ISTAT's own municipal projection?

**The decision it bears on.** Planning that rests on municipal headcounts before the count is out: school places, health and social
services, transfers that depend on population, and outside users who plan by municipality.

**The official figure to set it against.** ISTAT's municipal population projection, median scenario, base 1 January 2025
(*Previsioni comunali della popolazione*), published for provincial capitals and municipalities above 5,000 residents.

## Observations

### O1: ISTAT's municipal projections cover the larger municipalities and appear well after their base date
- **Statement**: ISTAT projects all 7,896 municipalities in force at 1 January 2025 but makes the figures directly downloadable only for
  provinces, provincial capitals and municipalities above 5,000 residents at 1 January 2025 (2,374 municipalities); the others are
  released on request. The base-2025 files are dated 24 July 2026, about nineteen months after the base date; earlier vintages were
  produced 19 to 23 months after theirs. Only the median scenario is published.
- **Evidence**: ISTAT, *Previsioni comunali della popolazione*, page https://demo.istat.it/app/?i=PPC (retrieved 9 December 2026): "I
  Comuni considerati nello studio sono 7.896, ossia quelli esistenti al 1° gennaio 2025. I dati sono direttamente scaricabili dal sito
  per tutte le Province, per i Comuni capoluoghi di Provincia e per tutti i Comuni, pur non capoluoghi, che superino i 5mila abitanti al
  1° gennaio 2025"; the dates ISTAT wrote inside the files of each vintage (base 2020: 19 November 2021; 2022: 27 September 2023; 2023:
  26 July 2024; 2024: 8 July 2025; 2025: 24 July 2026); ISTAT, *Nota metodologica, previsioni demografiche comunali* (2026),
  https://www.istat.it/wp-content/uploads/2026/08/Nota-metodologica-previsioni-demografiche-comunali.pdf.
- **Implication**: About 5,500 municipalities have no public official forecast, and the published ones start from a base nearly two
  years old.

### O2: ISTAT publishes the components of change by municipality every month
- **Statement**: The monthly demographic balance gives, for every municipality, births, deaths and changes of residence about ten weeks
  after the month. On 9 December 2026 the months January-August 2026 were public (August released 19 November 2026).
- **Evidence**: ISTAT, *Bilancio demografico mensile e popolazione residente per sesso* (D7B), https://demo.istat.it/app/?i=D7B, and
  IstatData dataflow 22_315_DF_DCIS_POPORESBIL1_24; observed lags in `../data/dataset.md`.
- **Implication**: A forecast issued in December knows two thirds of the year's flows; no published municipal forecast uses them.

### O3: The first published population at a date is the earlier count plus the provisional months
- **Statement**: ISTAT's provisional population at 1 January is, municipality by municipality, the population a year earlier plus the
  twelve provisional months, with the census adjustment added only in the final form.
- **Evidence**: `../evidence/tables/past_evaluation.md`, note on 1 January 2026, and row 8 (median census adjustment 0.12% of
  population in 2024-2025).
- **Implication**: Against the first published form, a forecast that counts eight of the twelve months is scored mostly on its
  estimate of September-December; against the final form it also carries the census adjustment. Both are scored here.

### O4: Simple extrapolation is hard to beat for small areas
- **Statement**: For small-area population, simple extrapolations such as LIN/EXP and a damped trend are the references that more
  elaborate models have repeatedly failed to beat by much.
- **Evidence**: `related_work.md` (Wilson et al. 2022; Grossman et al. 2022).
- **Implication**: The forecast is compared with carry-forward, LIN/EXP and a damped trend as well as with ISTAT.

## Gaps

### G1: No forecast of every municipality's population issued before the count, with a stated evaluation
- **Statement**: There is no public forecast of the population of every Italian municipality at 1 January 2027, issued before ISTAT's
  count and with its evaluation stated in advance.
- **Caused by**: O1, O2
- **Existing attempts**: ISTAT's municipal projections (O1).
- **Why they fail**: they cover 2,374 municipalities, start from 1 January 2025 and do not use the months of 2026.

## Key Insight
- **Insight**: At a horizon of one year the information that matters most is the months already counted; the forecast adds them to
  the last count and estimates only the months not yet published.
- **Derived from**: O2, O3
- **Enables**: a forecast of every municipality, issued in December, whose error on past years was about a third below that of the
  best rule standing at 1 January (`../evidence/tables/past_evaluation.md`, rows 1-3).

## Assumptions
- A1: September-December 2026 resemble the mean of September-December 2024 and 2025 in each unit.
- A2: The months January-August 2026 as published on 9 December 2026 will not be revised much before ISTAT's count of 1 January 2027.
- A3: ISTAT publishes the population at 1 January 2027 for every municipality in force on the date of issue, so that every unit can be
  scored by summing its members.
