# Constraints, assumptions and limits

## Boundary conditions

- **Horizon.** One year: the population at 1 January 2027, issued on 9 December 2026. Nothing here applies to longer horizons.
- **Information.** Public ISTAT figures as published on 9 December 2026 (`../../data/dataset.md`). The months January-August 2026 and
  the twelve months of 2025 are provisional; the months of 2024 are final.
- **Territory.** ISTAT's municipal codes in force on 9 December 2026 (7,894 municipalities, including the Sardinian codes in force from
  1 January 2026).

## Limits

- **Provisional months.** The eight counted months of 2026 and the months of 2025 used for September-December are ISTAT's provisional
  figures; ISTAT revises them at each monthly update until the final release. The forecast is not updated for later revisions; the
  scoring states how much the months were revised by the time of the outcome.
- **Two forms of the outcome.** ISTAT first publishes the population at 1 January 2027 as the population at 1 January 2026 plus the
  twelve provisional months, without the census adjustment; the final form adds the adjustment. In 2024 and 2025 the adjustment was
  nonzero in about 6,500 units with a median of 0.12% of population (`../../evidence/tables/past_evaluation.md`, row 8). Against the
  first form the forecast is scored mostly on its estimate of September-December; claims are decided on the first form and the final
  form is reported beside.
- **Past performance is of the method, under limits.** The past evaluation used months revised after each issue date and scaled
  every method to the observed national total; carry-forward itself was not scored (`../experiments.md`, E02).
- **Intervals calibrated in sample.** The 80% intervals come from the rule's errors for 1 January 2023-2026, the same years used to
  judge the method; their coverage out of sample is unknown, and it may run high against the first form (`../claims.md`, P2).
- **Units that exchanged territory are forecast as one unit.** 19 units, 41 municipalities, each released with its member codes and no
  figure for each member, because the rule is applied to the series of the whole group:
  Borgaro Torinese + Caselle Torinese + Leini + Mappano (001028; 001063; 001130; 001316);
  Prascorsano + Valperga (001206; 001287);
  Arquata Scrivia + Gavi (006009; 006081);
  Baranzate + Bollate (015027; 015250);
  Bergamo + Orio al Serio (016024; 016150);
  Bressanone/Brixen + Varna/Vahrn (021011; 021111);
  Cavallino-Treporti + Venezia (027042; 027044);
  Fano + Mondolfo (041013; 041029);
  Casola in Lunigiana + Fivizzano (045004; 045007);
  Fonte Nuova + Guidonia Montecelio + Mentana (058047; 058059; 058122);
  Fiumicino + Roma (058091; 058120);
  Castelforte + Santi Cosma e Damiano (059004; 059026);
  Pagani + Sant'Egidio del Monte Albino (065088; 065130);
  Statte + Taranto (073027; 073029);
  Misiliscemi + Trapani (081021; 081025);
  Termini Imerese + Trabia (082070; 082073);
  Agrigento + Favara (084001; 084017);
  Buddusò + Padru (113008; 113019);
  Cagliari + Monserrato (118006; 118028).
- **ISTAT's projection covers 2,374 municipalities.** It is placed beside 2,354 units; 4 groups with only some members published carry
  no ISTAT figure. ISTAT's projection was made from information to 2025 for horizons to 2050; P3 scores it at one year, a use it was
  not designed for.
- **Not scaled.** The forecasts are not constrained to any national total; their sum is a by-product, not a forecast of Italy's
  population.

## Assumptions

- September-December 2026 resemble the mean of the same months of 2024 and 2025 in each unit.
- ISTAT publishes the population at 1 January 2027 for every municipality in force on the date of issue (or for its successors).
