# Ready-made data files

With `RUN_REQUESTS = False` the tutorials read ready-made copies of the data from `PREPARED_DATA_URL`.
Each file has the same content and structure as the result of the EWDS requests in the notebook, so the rest of the notebook
runs unchanged in both modes.

## Hosting

- The files are in the folder `tutorials_glofas/` of the ICAR2026 ecBox site
  (`https://sites.ecmwf.int/ecbox/ICAR2026/`), together with `SHA256SUMS`.
  The ecBox site itself is private.
- The notebooks read them through a **session URL** created by the site owner for that folder:
  `https://sites.ecmwf.int/ecbox/ICAR2026/s/session/<session id>/tutorials_glofas/`. It is read-only
  (uploads are refused) and limited to `tutorials_glofas/` (the rest of the site is refused), and it
  works without a login, so it can be used in public notebooks.
- The session URL is valid until **December 2027**. Before it expires, ask the site owner for a new
  session URL and replace `PREPARED_DATA_URL` in all six notebooks. The link also stops working if the
  site or the folder is deleted, if the site passes its retention date, or if the site's master token is
  rotated.
- ecBox is meant for ad-hoc file sharing, not as a permanent archive: move the files to a long-term
  location when one is available.
- The maintainers keep a master copy of the files. To replace a file, upload it to the same name in
  `tutorials_glofas/`, update `SHA256SUMS`, and check all files (with `PREPARED_DATA_URL` set in the shell to the value in the notebooks, ending with `/`):

  ```bash
  curl -s -O "${PREPARED_DATA_URL}SHA256SUMS"
  for f in $(awk '{print $2}' SHA256SUMS); do curl -s -f -O "${PREPARED_DATA_URL}$f"; done
  sha256sum -c SHA256SUMS
  ```

The files were produced from EWDS downloads or, where noted, from the data prepared for the ICAR 2026
training ("ECBox copy" in the table).

| File | Tutorial | Size | Content | Source | Status |
|---|---|---|---|---|---|
| `glofas-forecast_control_2025-03-19_australia.grib` | Accessing GloFAS data | 27 MB | control forecast issued 2025-03-19, Australia (GRIB2) | EWDS `cems-glofas-forecast` | final |
| `glofas-historical_station-6954_1990-2003.nc` | Evaluation | 0.7 MB | GloFAS v5 historical simulation around station 6954, 1990-2003 | EWDS `cems-glofas-historical` (`version_5_0`) | final |
| `glofas-v4-thresholds_station-6954.nc` | Evaluation | 20 kB | GloFAS v4 flood thresholds (1.5, 2, 5, 10, 20, 50, 100, 200 and 500 years) around station 6954 | Confluence (GloFAS v4 auxiliary data) | final until v5 thresholds |
| `glofas-historical_morocco_daily.nc` | Historical | 207 MB | GloFAS v5 daily historical simulation, Morocco, 1980-01-02 to 2026-09-01 (valid_time = end of window) | EWDS `cems-glofas-historical` (`version_5_0`) | final; could be cropped to the Sebou basin to reduce size |
| `glofas-forecast-control_loukkos_2026-01-01_2026-04-30.nc` | Medium-range | 2.5 MB | control forecasts, one per day, 30 lead days | ECBox copy (identical to EWDS) | final |
| `glofas-historical-v4_loukkos_1991-2020_2026.nc` | Medium-range | 5.5 MB | v4 historical simulation, 1991-2020 and 2026 | ECBox copy (1991-2020), EWDS (2026) | final |
| `glofas-forecast-ensemble_loukkos_2026-01-10_2026-02-10.nc` | Ensemble | 38 MB | control + 50 perturbed members, 30 lead days | ECBox copy | final |
| `glofas-v4-thresholds_loukkos.nc` | Ensemble | 24 kB | GloFAS v4 flood thresholds (2, 5, 20 years) | Confluence | final until v5 thresholds |
| `glofas-seasonal_2026-01_sebou-loukkos_dis24.grib` | Seasonal | 63 MB | seasonal forecast issued 2026-01-01, 51 members, 123 lead days | EWDS `cems-glofas-seasonal` | final |
| `glofas-seasonal_2026-01_sebou-loukkos_swi.grib` | Seasonal | 63 MB | soil wetness index of the same forecast | EWDS `cems-glofas-seasonal` | final |
| `glofas-historical-v4-monthly_sebou-loukkos_1991-2020.nc` | Seasonal | 3 MB | monthly means of the v4 historical simulation, 1991-2020 | ECBox copy | final |
| `glofas-historical-v4_sebou-loukkos_2026-01_2026-05.nc` | Seasonal | 0.6 MB | daily v4 historical simulation, 2026-01-02 to 2026-06-01 | EWDS `cems-glofas-historical` | final |

The ECBox files are EWDS downloads in NetCDF format, which keeps longitudes from 0 to 360 (GRIB files are
decoded by earthkit with longitudes from -180 to 180). The ready-made files derived from them were converted
with the same `standard_grid()` function as in the notebooks (longitudes from -180 to 180, coordinates
rounded to 0.001 degrees). Their times are as delivered by the EWDS: `valid_time` is the end of the
24-hour window.

The evaluation tutorial now derives its EWDS request area from the station (5 x 5 cells, longitudes
-5.525 to -5.325). The two ready-made files of that tutorial were cut with the earlier, larger box (5 x 6 cells,
down to -5.575): they contain the same values on the common cells, and the selected cell is the same, so the
results are identical. Regenerate them with the new box only if the files must match the request exactly.

The observations of station 6954 used in the evaluation tutorial are stored in the repository
(`data/`), not with the ready-made files.

Before publishing, check that every file is reachable at `PREPARED_DATA_URL` (last checked on
8 December 2026: all 12 files download without a login and match `SHA256SUMS`), and run all notebooks
with `RUN_REQUESTS = False`.
