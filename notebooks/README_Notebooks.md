---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 5480d5b254a487a11b77a101419fe1ce_e53b416aebbd11f1961f525400f8a581
    ReservedCode1: GgbdYew4ZqQvbPauaBd5hGGEawcNJrjn72l9RYe0yb9mpq7P1vswhW8yMeKoqp6wWJ23/3y8l6LCIRDlRrixp1GQSSKXCoWHpHGdMvWN5IyeUCKJRU42Oj9xvl7mmbzxMAAYUpqYNhH+7SU3VnQrph8Aout7HGtlw9oLTIfS9m4YHrXuqKRqE04uo6Y=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 5480d5b254a487a11b77a101419fe1ce_e53b416aebbd11f1961f525400f8a581
    ReservedCode2: GgbdYew4ZqQvbPauaBd5hGGEawcNJrjn72l9RYe0yb9mpq7P1vswhW8yMeKoqp6wWJ23/3y8l6LCIRDlRrixp1GQSSKXCoWHpHGdMvWN5IyeUCKJRU42Oj9xvl7mmbzxMAAYUpqYNhH+7SU3VnQrph8Aout7HGtlw9oLTIfS9m4YHrXuqKRqE04uo6Y=
---

# Notebooks — Usage Guide

This file documents the two Jupyter notebooks that produce every figure and every table of the
project *Visualizing the Relationship Between Visitor Arrivals, Hotel Occupancy, and Bus Ridership
in Macao* (CISC7204 Class E / Team 01).

It is named `README_Notebooks.md` because the repository already carries a project-level
`README.md` at the root, and that file was not overwritten. Read `README.md` for the full
reproduction chain (data-cleaning scripts, dashboard sync, report export); read this file when you
only need to run the notebooks.

---

## 1. The two notebooks at a glance


|                  | `notebooks/cisc7204_pipeline_M3.ipynb`                                                                                                                       | `notebooks/CISC7204_ClassE_Team01_Visualization.ipynb`                        |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Short name below | **M3 pipeline**                                                                                                                                                   | **Visualisation notebook**                                                    |
| Cells            | 83 (40 code)                                                                                                                                                      | 38 (21 code)                                                                  |
| Role             | Data cleaning, integration, matching layers, period tables, 24-district map                                                                                       | Statistical testing and the visual analysis of the 36-month window            |
| Reads            | raw downloads in `data/`, `dataset/`, `Monthly_Bus_Database/`                                                                                                     | the cleaned panels in `data_processed/` written by the M3 pipeline            |
| Writes           | every CSV in `data_processed/`, `macau_visitor_transport.sqlite`, `output_manifest.csv`, `figures/fig1`–`fig14` (14 PNG), `reports/district_map_interactive.html` | 10 PNG in `figures/`, all prefixed `viz_`                                     |
| Hypotheses H1–H3 | not tested here (a markdown note says where they live)                                                                                                            | tested here                                                                   |
| Answers          | what the data is, how it is cleaned, where demand and supply mismatch                                                                                             | do the three series move together, and does the seasonal pattern hold in 2026 |


**Cell counts, as of 2026-11-29.** The visualisation notebook holds **38 cells (21 code)**. That is
the original 35 cells (21 code) plus **three documentation markdown cells** — `1.1 Dependencies and
versions`, `1.2 How to run`, `1.3 Data prerequisites` — added inside Section 1 so that the notebook
carries its own run instructions. Those three cells are the **same material as §3 and §5 of this
file**; this file stays the authoritative copy for the repository, the notebook copy exists so that a
reader who opens only the `.ipynb` still sees dependencies, versions and prerequisites. No code cell
was added, removed or edited by that migration, and the top-level sections of the notebook are still
**1–12**, plus subsection **7b** inside Section 7.


Rule of thumb: **M3 builds the data; the visualisation notebook proves the claims about it.**
The M3 pipeline deliberately does not repeat the hypothesis tests, and the visualisation notebook
deliberately does not re-clean the raw files.

---



## 2. Order of execution and data dependency

Run M3 first, then the visualisation notebook. The dependency is one-way and hard: the
visualisation notebook loads 12 CSVs from `data_processed/` plus 2 market-composition CSVs from
`dataset/`, and every one of the `data_processed/` files below is written **only** by the M3
pipeline.


| File in `data_processed/`                                                 | Written by (M3 section) | Read by (visualisation section)    |
| ------------------------------------------------------------------------- | ----------------------- | ---------------------------------- |
| `monthly_panel_2023_01_2026_09.csv`                                       | §6 integration          | §2 audit gate, §6–§7 RQ1, §9 H1–H3 |
| `monthly_detail_2023_01_2026_09.csv`                                      | §14 period analysis     | §4 distribution table              |
| `quarterly_panel_2023Q1_2026Q3.csv`, `quarterly_detail_2023Q1_2026Q3.csv` | §6, §14                 | §6, §7                             |
| `monthly_seasonality_index.csv`                                           | §14.2                   | §10 RQ2                            |
| `analysis_dataset_master.csv`                                             | §13 export              | §14a, §14b heatmap                 |
| `demand_district_hour_2026.csv`                                           | §3.2                    | §12–§14                            |
| `match_zone_supply_demand.csv`, `match_hourly_profile.csv`                | §7, §8                  | §12, §13                           |
| `district_map_metrics.csv`                                                | §15                     | §12 district figures               |
| `qa_report.csv`                                                           | §6.1                    | §2 audit gate                      |
| `demand_monthly_arrivals.csv`                                             | §2                      | §2 audit gate                      |


If the visualisation notebook is opened first on a clean clone, it stops at the audit gate with a
`FileNotFoundError` — that is the intended failure, not a bug.

---



## 3. Dependencies and versions

The versions of the delivered run. Part of the table is **printed by the visualisation notebook**
(code cell 2 prints pandas, numpy, matplotlib and seaborn), part was **measured** on the machine that
executed both notebooks (Python, scipy, Pillow); the *Where it comes from* column says which is which
for every row, so no row should be read as coming from the notebook code when it does not.


| Component  | Version             | Where it comes from                                                  |
| ---------- | ------------------- | -------------------------------------------------------------------- |
| Python     | 3.14.6              | measured with `python -V`; the notebook prints library versions only |
| matplotlib | 3.11.0              | printed by the notebook                                              |
| pandas     | 3.0.3               | printed by the notebook                                              |
| numpy      | 2.4.6               | printed by the notebook                                              |
| seaborn    | 0.13.2              | printed by the notebook                                              |
| scipy      | 1.18.0              | measured; used by the §9 distribution diagnostics and the 7b Williams test |
| Pillow     | 12.3.0              | measured; the §11 quality gate reopens every PNG with `PIL.Image` to read its width and height |
| openpyxl   | required by M3 §3.2 | reads the 45 MGTO `.xlsx` workbooks                                  |


The root `requirements.txt` states its versions as **lower bounds** rather than pins, and records as
a comment the versions of the delivered run (Python 3.11.8, pandas 3.1.1, numpy 2.4.6, scipy
1.17.1, matplotlib 3.11.2, plotly 7.2.0, dash 4.5.1, openpyxl 3.1.5, python-docx 1.2.0) — see
section 10.2 *Environment* of the final report. The code avoids anything newer than pandas 2.2 /
numpy 1.26, so any Python 3.11+ interpreter with the packages installed will run both notebooks;
the versions printed by the notebook are the authority for what actually ran.

Packages needed: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, `openpyxl`, `Pillow`, plus
`nbformat`, `nbconvert`, `ipykernel` for headless execution.

---



## 4. Where the data files must sit

Both notebooks locate the repository root by themselves and store no machine-specific path, so the
directory layout matters, not the absolute location of the clone.

**M3 pipeline — root detection.** It looks for a directory that holds **both** `data_processed/` and
`scripts/`. If `data_processed/` is absent the lookup fails with `repository root not found`, so
create the folder once on a fresh clone:

```powershell
cd C:\Users\user\Documents\cisc7204\Project\Github\CISC7204-ClassE-Team01-2026GitHub
New-Item -ItemType Directory -Force data_processed | Out-Null
```

Its input tree:

```
data/dsec_timeseries/            3 DSEC key-indicator JSON snapshots
data/mgtodataplus/               45 MGTO district-by-hour workbooks (year-to-date .xlsx)
data/github_macau-bus-data/macau-bus-data-master/   stops.json, routes.json
data/gov_mo_datasets/            timetable exports
data/mopubbus/                   running-time exports (event layer)
data/data.gov.mo_bus_route_shp/  route / stop shapefile export
data/geo/stats_zones/            24 district polygons (downloaded only if missing)
dataset/                         Hotel_occ_total.csv,
                                 DSEC_hotel_guests_rooms_2023_01_2026_09.csv,
                                 DSEC_arrivals_2026_09_supplement.csv
Monthly_Bus_Database/            bus_monthly_2020_2026.csv, source_index.csv
```

**Visualisation notebook — root detection.** It walks up from the notebook file / kernel working
directory until it finds a folder containing `data_processed/`, then reads `data_processed/` and
`dataset/`:

```
data_processed/                  the 14 panels listed in section 2 (54 files in total)
dataset/                         visitors_2023_2026_summary.csv,
                                 visitors_2023_2026_by_market_summary.csv
figures/                         created if absent
```

Everything is committed, so the notebooks run offline. Network access is needed only if
`data/geo/stats_zones/` is deleted, in which case M3 §15 re-downloads the district polygons.

---



## 5. How to run

Select the kernel of the interpreter that has the packages above (on this machine
`C:\Users\user\anaconda3\python.exe`), then run top to bottom. Headless, from the repository root:

```powershell
$py = "C:\Users\user\anaconda3\python.exe"
$nb = "--to", "notebook", "--execute", "--inplace", "--ExecutePreprocessor.timeout=3000"

# Step 1 - cleaning pipeline, panels, figures fig1-fig14, interactive map (the long one)
& $py -m jupyter nbconvert @nb "notebooks\cisc7204_pipeline_M3.ipynb"

# Step 2 - statistical tests and the 10 viz_ figures; only after Step 1 has finished
& $py -m jupyter nbconvert @nb "notebooks\CISC7204_ClassE_Team01_Visualization.ipynb"
```

Optional: rebuild the input series from the raw downloads before Step 1, exactly as the root
`README.md` prescribes:

```powershell
& $py "scripts\data_cleaning\run_all.py"
```

In JupyterLab the order is the same: open the M3 pipeline, `Run All`, wait for the last cell, then
open the visualisation notebook and `Run All`. The M3 pipeline takes several minutes (45 workbooks,
25,920-row panel, 14 static figures plus the interactive map); the visualisation notebook is fast
once the panels exist.

---



## 6. What each run writes


| Path                                                                                                                                                                                                                                                                                                                                                                       | Produced by            | Notes                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------- |
| `data_processed/*.csv`                                                                                                                                                                                                                                                                                                                                                     | M3                     | 54 files after a complete run: panels, matching layers, period tables, `output_manifest.csv` |
| `data_processed/macau_visitor_transport.sqlite`                                                                                                                                                                                                                                                                                                                            | M3 §13                 | one file, one table per frame, read by the dashboard prototype                               |
| `reports/district_map_interactive.html`                                                                                                                                                                                                                                                                                                                                    | M3 §15                 | standalone Bokeh map (Figure 15), opens in any browser                                       |
| `figures/fig1_general_trend.png` … `figures/fig14_district_choropleth.png`                                                                                                                                                                                                                                                                                                 | M3                     | 14 PNG at 200 dpi                                                                            |
| `figures/viz_fig02a_rq1_coupling.png`, `viz_fig_h1_correlation_matrix.png`, `viz_fig_h2_scatter_matrix.png`, `viz_fig06_quarter_profile.png`, `viz_fig07_2026_level_vs_base.png`, `viz_fig08_distribution_diagnostics.png`, `viz_fig09_market_waffle.png`, `viz_fig10_lag_crosscorrelation.png`, `viz_fig11_regression_diagnostics.png`, `viz_fig12_dashboard_preview.png` | visualisation notebook | 10 PNG at 200 dpi, written by its own `save_fig` helper                                      |


Six further `viz_fig*` files on disk (`viz_fig01_arrivals_longrun`, `viz_fig02b_zone_mismatch`,
`viz_fig03_hourly_mismatch`, `viz_fig04_intensity_decline`, `viz_fig05_seasonality_2026`,
`viz_fig05b_district_hour_heatmap`) are **not** re-drawn here. Their drawing cells were **deleted
outright**, so the notebook no longer contains any pointer, placeholder or comment cell standing in
for them, and nothing in it reads or regenerates these files: the same six objects are drawn by the
M3 pipeline as `fig1`, `fig2`, `fig3`, `fig4`, `fig8` and `fig5`. The old PNGs stay on disk only
because the final report embeds them; the §11 quality gate counts only the 10 PNG this notebook
writes and explicitly excludes these six (they are the "legacy" files in its not-counted line).

---



## 7. Pitfalls worth knowing

1. **Kernel.** Use the interpreter that has `openpyxl` and `seaborn` installed. Without `openpyxl`
  M3 §3.2 fails when the MGTO workbooks are opened; without `seaborn` the visualisation notebook
   fails at import.
2. **Working directory does not matter, the repository layout does.** M3 changes the working
  directory to the detected root itself; both notebooks keep every path absolute or
   root-relative. Do not move the notebooks out of `notebooks/` — the root lookup starts from the
   notebook file.
3. `data_processed/` **must exist before M3 runs**, even when empty: it is part of the root
  signature (`data_processed/` + `scripts/`). An empty folder is enough; the notebook fills it.
4. **Order is not optional.** Running the visualisation notebook before M3 fails at the audit gate
  by design (missing `monthly_panel_*.csv` and friends).
5. `--inplace` **keeps the outputs.** Without it `nbconvert --execute` writes a new file and leaves
  the committed notebook untouched, so the PNGs are re-drawn but the notebook's stored outputs go
   stale. Both notebooks as committed already carry their execution outputs.
6. **Figures are overwritten, never versioned.** Both notebooks write into `figures/` with fixed
  names, so a re-run replaces the PNGs the report cites. Keep a copy first if you need to compare
   styling before and after.
7. **2026 is a partial year** (9 months at monthly grain, 3 quarters, January–July at the hour
  layer). It is used as an out-of-sample check and labelled as partial everywhere; never read a
   2026 figure against a full-year total.
8. **Notebook names differ from the root** `README.md`**.** That file still refers to
  `notebooks/CISC7204_ClassE_Team01_Visualization_updated.ipynb`; the notebook in the tree is
   `notebooks/CISC7204_ClassE_Team01_Visualization.ipynb`. Only one visualisation notebook exists —
   use the name given in section 1 of this file.
9. **Raise the execution timeout.** `--ExecutePreprocessor.timeout=3000` is enough for the M3
  pipeline; the default 30 s kills it during the 45-workbook parse.

---



## 8. How to tell a run succeeded


| Check                                     | Expected                                                         |
| ----------------------------------------- | ---------------------------------------------------------------- |
| M3 closing section (§17 Reproduction)     | prints its reproduction block and ends without a traceback       |
| `data_processed/` file count              | 54 files                                                         |
| `figures/`                                | `fig1`–`fig14` PNG present, modification time updated by the run |
| M3 §15 assertions                         | the 24 polygons cover 100.0000% of panel headcount               |
| Visualisation notebook §2 audit gate      | structural checks pass, `qa_report.csv` loaded                   |
| Visualisation notebook §11 quality gate   | its checks print without an assertion error                      |
| Visualisation notebook code cell 2 output | `versions    : pandas 3.0.3 | numpy 2.4.6 | matplotlib 3.11.0 | seaborn 0.13.2` |


