# Changelog

## Unreleased

- Generalised the ICAR 2026 workshop material into GloFAS tutorials for all users.
- Restructured the repository following the ECMWF Jupyter Book submodule template
  (notebooks at the root with descriptive names, `img/`, `intro.md`, `requirements.txt`,
  Notebook QA workflow and `Makefile`).
- Rewrote all six tutorials with earthkit (data, transforms, hydro, plots), one settings cell per
  notebook, the real EWDS requests, and a ready-made copy of the data for slow requests
  (`RUN_REQUESTS = False`).
- Added a section on the time stamps of GloFAS data to the introduction: values are labelled with the
  end of their averaging window, and aggregations use `time_shift` in earthkit-transforms.
- Evaluation tutorial: station mapping by upstream area, KGE and its components, Joint Divergence
  Kling-Gupta Efficiency (JDKGE, used for GloFAS v5), NSE, return levels
  compared with the GloFAS flood thresholds, and a check of the time stamps of the observations.
- Historical tutorial: GloFAS v5 historical simulation, monthly climatology, percentiles, anomalies and
  annual maxima, catchment of the Sebou with earthkit-hydro.
- Medium-range, ensemble and seasonal forecast tutorials: daily reference percentiles, forecast
  consistency diagrams, probabilities of exceeding the GloFAS flood thresholds, monthly seasonal
  outlooks and the soil wetness index.
- Maintainer notes in `developer/` (GloFAS versions used, ready-made data files).
- Review of all tutorials (text, code and science): earthkit cache switched on in every notebook,
  downloads cached under names that include the settings (station, area, version, issue date),
  checks that the selected grid cell is the intended one, symmetric colour scales, statements in the
  text checked against the outputs, dataset citations completed (access date, attribution).
- Ready-made data hosted on ECMWF ecBox (`tutorials_glofas/`), read through a read-only session URL
  valid until December 2027.

## 2026

- Initial material prepared for the hands-on training at the 5th International Conference on
  African Rivers (ICAR 2026), Rabat, Morocco.
