# GloFAS versions used in the tutorials

The tutorials are written for the period after the release of GloFAS v5 (10 December 2026). Where an
example still depends on GloFAS v4 data, the code is marked with a `GLOFAS-V5-UPDATE` comment. Search
for this marker when updating the tutorials.

| Tutorial | Data | Version used | Why | What to update |
|---|---|---|---|---|
| Accessing GloFAS data | forecast example (Australia, 2025-03-19) | v4 | forecast issued before v5 | replace with a v5 forecast example when available |
| Evaluating GloFAS against observations | historical simulation | v5 (`version_5_0`) | – | – |
| Evaluating GloFAS against observations | river network (earthkit-hydro) | v4 (identical to the v5 river network and LDD) | v5 network not yet in earthkit-hydro | `ekh.river_network.load("glofas", "5")` when available |
| Evaluating GloFAS against observations | flood thresholds (Confluence) | v4 | v5 thresholds not yet published | URL and file names of the v5 thresholds |
| Historical discharge and climatology | historical simulation | v5 (`version_5_0`) | – | – |
| Historical discharge and climatology | river network (earthkit-hydro) | v4 | as above | as above |
| Medium-range forecasts | forecasts Jan–Apr 2026, historical reference | v4 (`version_4_0`) | forecasts of 2026 produced by GloFAS v4; reference must be the same version | new example with v5 forecasts and `HISTORICAL_VERSION = "version_5_0"` |
| Ensemble forecasts | forecasts Jan–Feb 2026, historical reference, flood thresholds | v4 | as above | as above, plus v5 thresholds |
| Seasonal forecasts | seasonal forecast issued 2026-01, historical reference | v4 | as above | as above |

Notes

- On the EWDS, forecasts are only available as `system_version: operational`: the version is the one
  that was operational on the issue date.
- The EWDS announced that the download forms of the GloFAS datasets change with the v5 release
  (10 December 2026) and that "API requests written for the current form may stop working". All the
  requests in the notebooks must be checked against the new forms after that date.
- GloFAS v5 and v4 historical simulations differ considerably in Morocco (mean 1990-1998, v5/v4): Oum
  Er-Rbia 0.1-0.25 along the main stem and 0.07 at the outlet, Sebou 0.2-0.45, Bou Regreg ~0.35,
  Loukkos 0.5-0.9, Moulouya 0.5-1.0. v5 includes transmission losses, which can be overestimated where
  the parameters are regionalised: on the lower Oum Er-Rbia the v5 discharge decreases steadily
  downstream (17.6 m3/s above Al Massira to 5.5 m3/s at the outlet). The Historical tutorial therefore
  uses the Sebou (v5 gains downstream as expected) instead of the Oum Er-Rbia. At station 6954 (the only
  observations available) v5 underestimates more than v4 (bias ratio 0.72 vs 0.84, KGE 0.63 vs 0.72,
  1990-1998).
- The GloFAS v5 historical simulation starts in 1980 (v4: 1979), as offered by the EWDS for
  `version_5_0`. The tutorials use 1980 as the first year of v5.
- EWDS data gap (checked 2026-12-07): the GloFAS v4 consolidated historical simulation on the EWDS has no
  field for the day starting 2024-12-31 (window ending 2025-01-01); the same day of 2023 is present. A
  request spanning that date (e.g. the seasonal tutorial with a forecast crossing New Year 2024/25) returns
  one day less; the notebooks handle this (missing dates show as gaps).
