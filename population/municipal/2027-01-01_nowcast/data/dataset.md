# Data

Every figure in this release derives from the public sources below, all published by the Italian National Institute of Statistics
(ISTAT) under the licence Creative Commons Attribution 4.0 (https://www.istat.it/note-legali/). The sources were reshaped and joined
on the municipality and the date; the reshaped data and the code are not part of the release. ISTAT does not endorse this work.

## Sources used for the forecast

| Source | What was used | Release | Retrieved | Status on the date of issue |
| --- | --- | --- | --- | --- |
| ISTAT, *Bilancio demografico mensile e popolazione residente per sesso* (D7B), IstatData dataflow `22_315_DF_DCIS_POPORESBIL1_24`, https://esploradati.istat.it/ | Resident population at 1 January 2026 (the end-of-December 2025 population) and the twelve months of 2025, by municipality | latest update 19 November 2026 | 9 December 2026 | provisional |
| ISTAT, *Bilancio demografico mensile e popolazione residente per sesso* (D7B), https://demo.istat.it/app/?i=D7B | Months January-August 2026 by municipality: births, deaths, registrations and cancellations from and to other municipalities and abroad | August 2026 released 19 November 2026 | 9 December 2026 | provisional ("dati provvisori") |
| ISTAT, D7B yearly files `D7B2019.csv.zip` ... `D7B2024.csv.zip`, https://demo.istat.it/data/d7b/ | Months of 2019-2024 by municipality (for September-December 2024, and for the past evaluation and the intervals) | files dated 18 December 2025 | 19 November 2026 | final |
| ISTAT, demo.istat.it: *Ricostruzione del bilancio demografico 2001-2018*, *Ricostruzione della popolazione per età 2002-2019*, *Popolazione residente per età e sesso al 1° gennaio* (POSAS), *Bilancio demografico 2025* (P2), https://demo.istat.it/ | Past populations and yearly balances by municipality, for the past evaluation, the intervals and the reference methods | as published by 19 November 2026 | 19 November 2026 | final to 1 January 2025; 1 January 2026 provisional |
| ISTAT, *Codici dei comuni, delle province e delle regioni*, https://www.istat.it/classificazione/codici-dei-comuni-delle-province-e-delle-regioni/: *Elenco dei comuni italiani* (21 February 2026), *Variazioni amministrative e territoriali dei comuni dal 1991* (8 January 2025), *Codici statistici e denominazioni delle unità amministrative della Sardegna* (in force from 1 January 2026), *Novità per l'anno 2026* | Codes and names in force; groups of municipalities that exchanged territory; recoding of Sardinia | as dated | 19 November 2026 | — |

The two routes for the months of 2026 (the application and the IstatData dataflow) were compared for July-August 2026 and agree in
every cell. Registrations and cancellations "for other reasons" are published only from 2025 and are not used.

## Source placed beside the forecast

| Source | What was used | Release | Retrieved |
| --- | --- | --- | --- |
| ISTAT, *Previsioni comunali della popolazione*, base 1/1/2025, median scenario, https://demo.istat.it/app/?i=PPC (files `Previsioni_comunali_popolazione_per_eta-Comuni_<region>.csv.zip`, 20 regions); also IstatData dataflows `165_1245_DF_DCIS_PREVCOM_1` to `_4` | Population, all ages, at 1 January 2026 and 2027, for the 2,374 municipalities published | files dated by ISTAT 24 July 2026 | 9 December 2026 |

The base was read from each file: every file is titled "Popolazione per sesso e classi quinquennali di età al 1° gennaio, anni
2025/2050, scenario mediano" and its first year is 2025; the page states "Base 1/1/2025". The application files and the IstatData
dataflow agree in every common cell. ISTAT's files use the codes in force at 1 January 2025; 59 Sardinian municipalities were placed on
their codes in force from 1 January 2026 with ISTAT's table of old and new codes, one to one.

## Sources of the outcome (not yet published)

ISTAT's resident population at 1 January 2027 by municipality: first as the end-of-December 2026 population of the monthly balance
(expected between mid-February and mid-April 2027, by the lags observed for earlier months: 49 to 105 days after the month, median
73), then in final form with the census adjustment (expected about December 2027).

## Citation of the sources

Istat, *Bilancio demografico mensile e popolazione residente per sesso* (demo.istat.it, D7B) and IstatData, dataflow
22_315_DF_DCIS_POPORESBIL1_24; Istat, *Previsioni comunali della popolazione*, base 1/1/2025 (demo.istat.it, PPC) and IstatData,
dataflows 165_1245_DF_DCIS_PREVCOM_1-4; Istat, *Codici dei comuni, delle province e delle regioni*; licence CC BY 4.0. Reshaped by the
author; not endorsed by Istat.
