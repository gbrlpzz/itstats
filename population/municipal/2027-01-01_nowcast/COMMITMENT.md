# Resident population of every municipality at 1 January 2027: nowcast

Issued 2026-12-09T20:41:58Z. Working result, not peer reviewed. Produced by a research dark factory, an automated laboratory of AI agents that is steered and supervised only loosely by a person.

## Sealed files

The forecast is held privately. Its SHA-256 digests are published here, so that the files disclosed at scoring can be verified to be the ones issued.

| File | Rows | SHA-256 |
| --- | --- | --- |
| Forecast for each of 7,872 municipal units, with 80% bounds and ISTAT's projection where published | 7,872 | `bf8222de007a83c088a6d0fade5a3df267d45147022d11590cd860fe056dbc20` |
| Second forecast (months model), reported beside, decides nothing | 7,872 | `1b70af265dd960a704d527a46840c3d9b0000cdeabce9c36e20f5d3478d11ec5` |
| Full statement of the claims below, as written on 10 December 2026 | | `3bdb7e74e07f7eb871c34fe57b1af5bd4fbedce00c01f4841665c4a7adb49e2f` |
| Past evaluation of the rule | | `a6664efbab4c93e32025470acef538b394e36de40a711cda668f07d522a8e0ff` |

## What will be tested

Outcome: ISTAT's resident population at 1 January 2027 of each municipality, in its first published form (expected between mid-February and mid-April 2027). The final form is reported beside.

1. **Against simple references.** Refuted if the forecast's median absolute percentage error is not below that of each of three references (last count carried forward; ten-year trend continued; damped trend), or if for any of them the 95% interval of the difference, resampling provinces, does not lie entirely below zero.
2. **Intervals.** Refuted if the share of the 7,872 units whose outcome lies within the 80% bounds is below 75% or above 85%.
3. **Against ISTAT.** On the 2,354 units for which ISTAT publishes a base-2025 projection, ISTAT's projected change applied to the same starting count. Refuted if the forecast's median error is not below ISTAT's, or if the 95% interval of the difference does not lie entirely below zero.

The scoring is added here when ISTAT publishes, whatever its result, together with the sealed files.
