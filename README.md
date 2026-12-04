# Visitor Arrivals, Hotel Occupancy and Bus Ridership in Macao

### CISC7204 Data Science Portfolio — project repository

Portfolio: **KONG KIN MENG**, CISC7204 Data Science, University of Macau.
Team: **CISC7204 Class E Team 01** (six members, named in [§10](#10-team-declaration-and-my-individual-contribution)).

This repository is the project repository linked from my portfolio website. It holds the data, the
code, the figures and the written report of one question asked three ways: **does the visitor flow
into Macao actually match the bus service provided for it?**

Everything the report claims can be traced to a file in this tree: the cleaning scripts rebuild the
input series, the pipeline notebook rebuilds the panels and the figures, the dashboard reads the same
panels, and the report quotes only those numbers.


|                      |                                                                                                                                                                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project status**   | Analysis and report delivered (November 2026). Reproducible from the committed data; two exploratory matching layers are committed as results rather than as scripts (see [§6](#6-limitations)).                                                          |
| **Unit of analysis** | Calendar month (2023-01 … 2026-09), with a district × hour layer and a stop-level supply layer underneath.                                                                                                                                                |
| **Headline result**  | Arrivals, occupancy and bus ridership move together strongly (r = 0.759 monthly, r = 0.913 for occupancy), but the supply is spatially and temporally misaligned: Taipa & Cotai carries 56.1% of visitor headcount against 28.7% of scheduled departures. |
| **Deliverables**     | `reports/cisc7204-Class_E-Team_01-FinalReport.docx` / `.pdf`, `Dashboard/CISC7204_ClassE_Team01_Dashboard.html` (self-contained), `figures/`                                                                                                              |


---



## 1. Research question

**RQ1 (co-movement).** Do monthly visitor arrivals, hotel occupancy and bus ridership move together in
Macao, once the series are put on a common monthly grain?

**RQ2 (season and shift).** How does the intra-year pattern differ across the seasons, and does 2026
follow the same shape?

Three hypotheses operationalise RQ1 on a fixed 36-month window (2023-01 to 2025-12, the post-pandemic
recovery and the only stretch in which all three series are published on a comparable basis):


|        | Hypothesis                                                                                                                      |
| ------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **H1** | Monthly visitor arrivals and bus ridership are positively associated.                                                           |
| **H2** | Monthly visitor arrivals and hotel occupancy are positively associated, more strongly for overnight than for same-day visitors. |
| **H3** | Hotel occupancy and bus ridership remain associated after controlling for arrivals.                                             |


RQ2 is answered twice: once on the seasonal index (2023-2025 base) and once by comparing the nine
published months of 2026 against the same calendar months of that base.

---



## 2. Data: sources, coverage and usage permissions

All inputs are **official statistics published by Macao SAR government agencies** (plus one open
timetable repository and one open boundary repository). Downloads were taken on **4 November 2026**;
the derived panels extend to **September 2026** on the same day.


| Source                                                                                                                                | What is used                                                                             | Coverage                                                                          | Link                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **MGTO — Macao Tourism Data Plus**                                                                                                    | Visitor headcount by statistical district × hour (year-to-date workbooks)                | 2023-01 … 2026-09, 24 districts × 24 hours                                        | [https://dataplus.macaotourism.gov.mo/](https://dataplus.macaotourism.gov.mo/) |
| **DSEC (Statistics and Census Service)**                                                                                              | Visitor arrivals; hotel occupancy rate; hotel guests and room supply                     | Arrivals 2008-01 … 2026-09 (225 months); hotel series 2023-01 … 2026-09           | [https://www.dsec.gov.mo/en-US/](https://www.dsec.gov.mo/en-US/)               |
| **DSAT (Transport Bureau)**                                                                                                           | Public-bus passenger trips and buses in service, monthly / quarterly releases            | 2020 … 2026, per-row provenance in `Monthly_Bus_Database/source_index.csv`        | [https://www.dsat.gov.mo/](https://www.dsat.gov.mo/)                           |
| **data.gov.mo**                                                                                                                       | Public bus passenger trips (cumulative), bus route / stop shapefile                      | used for the stop inventory and cross-checks                                      | [https://data.gov.mo/](https://data.gov.mo/)                                   |
| **macau-bus-data** (open GitHub repository)                                                                                           | Stop list and published timetables, used to derive scheduled weekday departures per stop | snapshot used for the 586-stop supply layer                                       | open repository, cited in the report                                           |
| **Macao Online Map statistical-district polygons**, redistributed as GeoJSON by `ioloas/macau-map-data` and `ngsiolei/macau-map-data` | The 24 DSEC statistical-district boundaries (WGS84)                                      | downloaded 6 Nov 2026; merged layer in `data_processed/macau_stats_zones.geojson` | open repositories, cited in the report                                         |


**Usage permissions and responsible sharing.**

- MGTO, DSEC and DSAT publish these series as **public official statistics** for reuse with
attribution; the data.gov.mo entries are published on the Macao SAR **open-government-data** terms.
This repository redistributes them **for academic, non-commercial coursework**, with the publisher,
the release and the access date recorded in the `Note.` line of the report's reference list and in
`Monthly_Bus_Database/source_index.csv`. Anyone reusing the data must cite the original publishers,
not this repository.
- The two GitHub repositories used for boundaries and timetables are public open-data mirrors of
Macao SAR sources; only their redistributed data files are used here.
- **No personal or restricted material is included.** Team photographs, group photos, the
introduction video, the photo-bearing slide deck, course work plans, meeting minutes, peer-review
sheets and internal audit notes are **not** in this repository. Student IDs are replaced by
`[Student ID removed]` throughout; member names are kept, because the team's authorship is declared
openly (see [§10](#10-team-declaration-and-my-individual-contribution)). No credentials, API keys or
private endpoints exist in the code.
- Two consequences of the sources that the analysis respects rather than hides: **bus ridership counts
residents as well as visitors**, and the district × hour head-count is a **sample of visitor presence**
(it reproduces 99.9% of arrivals in 2025), not a count of arrivals. The two systems are never combined
arithmetically — only as shares, ratios and correlations.

---



## 3. Repository structure

```
.
├── data/                     raw downloads, exactly as published (never overwritten)
│   ├── mgtodataplus/         MGTO district × hour year-to-date workbooks (202312, 202412, 202512, 202609)
│   ├── dsec_timeseries/      DSEC key-indicator JSON snapshots behind the arrivals series
│   ├── data.gov.mo_bus_route_shp/   bus route / stop shapefile export
│   ├── gov_mo_datasets/      other data.gov.mo exports (arrival point, star-level hotel tables, golden-week series)
│   ├── github_macau-bus-data/  stop list and published timetables (open mirror), snapshot used for the supply layer
│   ├── geo/stats_zones/      statistical-district polygons (GeoJSON, WGS84), one file per district
│   └── mopubbus/             public-bus running-time exports (exploratory, not used in the report)
├── data_processed/           integrated panels and matching layers (what the notebook and the report read)
├── dataset/                  small DSEC / MGTO CSV exports (occupancy, guests, rooms, arrivals by day type, 2026-09 supplement)
├── Monthly_Bus_Database/     DSAT monthly / quarterly releases + per-row source index
├── scripts/                  cleaning and build scripts (see §8)
├── notebooks/
│   ├── cisc7204_pipeline_M3.ipynb                     main pipeline: cleaning, panels, figures 1-14, district map
│   ├── CISC7204_ClassE_Team01_Visualization.ipynb     hypothesis tests, diagnostic and supplementary visuals
│   ├── README_Notebooks.md                            what each notebook/cell does, run order and outputs
│   └── Cross_check_and_pending_revisions.md           cell-by-cell cross-check of figures against the report
├── Dashboard/                Plotly Dash app, build script, self-contained HTML export, data copy, previews
│   ├── README_Dashboard.md   how to run the app and how the HTML export is produced
│   ├── assets/               stylesheets injected into the Dash app
│   └── preview/              rendered screenshots + html_structure.md/json of the exported page
├── figures/                  the 26 figures delivered with the report (16 pipeline + 10 visualisation exports)
└── reports/                  final report (docx + pdf), data dictionary, data coverage audit, interactive district map
```

The `dataset/` folder is committed in **lower case**, and every path in code and documentation points to
`dataset/` so that the tree resolves on case-sensitive systems as well as on Windows.

Key data files (`data_processed/`):


| File                                                       | Shape         | Content                                                                                                                         |
| ---------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `monthly_panel_2023_01_2026_09.csv`                        | 45 rows       | the master monthly panel: arrivals, occupancy, guests, rooms, bus trips, buses in service, district headcount, hits per arrival |
| `quarterly_panel_2023Q1_2026Q3.csv`                        | 15 rows       | the same at quarterly grain, including bus trips per arrival                                                                    |
| `demand_district_hour_panel_2023_2026.csv`                 | 25,920 rows   | 24 districts × 24 hours × 45 months of visitor headcount, with the zone mapping                                                 |
| `match_zone_supply_demand.csv`                             | 3 rows        | zone shares of demand, departures and stops, with the demand-per-departure and supply-to-demand ratios (2026-01 … 2026-07)      |
| `match_hourly_profile.csv`                                 | 24 rows       | hour-of-day demand share against weekday / weekend departure shares                                                             |
| `demand_monthly_arrivals.csv`                              | 225 rows      | long-run monthly arrivals, 2008-01 … 2026-09                                                                                    |
| `district_map_metrics.csv`, `stop_district_assignment.csv` | 24 / 586 rows | district indicators and the point-in-polygon assignment of every bus stop                                                       |


Field-by-field definitions, units and caveats: `[reports/data_dictionary.md](reports/data_dictionary.md)`.

---



## 4. Methods

1. **Cleaning to a common month key.** The three modules are cleaned independently and reduced to the
  **45 complete months 2023-01 … 2026-09** (the arrivals series is kept back to 2008 for context).
   MGTO files are published year-to-date, so only the last file of each year is parsed — otherwise
   months would be counted two to four times. Cleaning decisions are recorded in the data dictionary.
2. **Panel construction.** The three integrated panels are rebuilt from the raw and intermediate files
  by `scripts/build_panels.py`, which snapshots and hashes the previous versions before overwriting and
   refuses to write unless the district × hour result is exactly 45 months × 576 rows.
3. **Matching layers.** Demand (district × hour headcount) and supply (scheduled departures per stop,
  per zone, per hour) are put on the same keys to produce the two ratio tables: three-zone shares of
   demand / departures / stops, and the hour-of-day demand share against weekday and weekend departure
   shares, with the gap in percentage points.
4. **Association tests.** Pearson correlation at monthly (n = 36) and quarterly (n = 12) grain for H1 and
  H2; H3 is a **partial correlation** of occupancy and ridership given arrivals, with a bootstrap
   percentile interval, because both are driven by the same demand scale.
5. **Seasonality and the 2026 check.** A seasonal index on the 2023-2025 monthly mean, plus a
  month-by-month comparison of the nine published months of 2026 against the same calendar months of
   that base (Spearman rank correlation for shape, index values for level).
6. **Geography.** The same panel on the **24 DSEC statistical districts**: headcount stock over the 45
  months, density per km², weekday scheduled departures per district (586 stops assigned by
   point-in-polygon; 19 stops outside every polygon are **excluded, not snapped**), and a supply
   elasticity across districts.
7. **Presentation.** A Plotly Dash dashboard and a self-contained HTML export of the same views, so the
  interactive version can be opened without a server.

**Chart design is treated as part of the method**: the report assesses every figure that carries an
argument on four qualities (truthful, functional, beautiful, insightful) and records the weak points
that survive into the limitations.

---



## 5. Findings

**H1 — arrivals and bus ridership move together: supported.** r = **0.759** monthly (n = 36,
p = 8.2 × 10⁻⁸) and r = **0.917** quarterly (n = 12, p = 2.7 × 10⁻⁵).

**H2 — arrivals and hotel occupancy move together, more strongly than ridership: supported.**
r = **0.913** monthly (p = 7.8 × 10⁻¹⁵) and r = **0.970** quarterly (p = 1.9 × 10⁻⁷). The
overnight / same-day split moves in the expected direction, but the intervals overlap, so it is reported
as a direction only.

**H3 — occupancy and ridership stay associated after controlling for arrivals: not supported.**
The raw correlation is r = 0.741, but the **partial r = 0.179 (p = 0.303)**. The occupancy–ridership
link is largely the demand scale speaking, which is why the report describes H1 and H2 as
**co-movement during a recovery**, not as a steady-state relationship.

![Monthly visitor arrivals 2015-2026](figures/fig1_general_trend.png)
*Figure 1 — Monthly visitor arrivals, 2015 to 2026. 39.41 million in 2019, collapse in 2020-2022, back
to 40.07 million in 2025 (+1.7% over 2019); the first nine months of 2026 add 32.18 million. The
pandemic years are marked as a band and left out of the estimation window.*

**The supply does not follow the demand across space.** Taipa & Cotai absorbs **56.1%** of visitor
headcount but only **28.7%** of scheduled departures (ratio 0.51, i.e. **203 departures per visitor**),
while the Peninsula has **42.2%** of headcount against **66.4%** of departures (ratio 1.57, **66
departures per visitor**). Coloane is oversupplied by the same measure (ratio 2.94, 1.7% of headcount).

![Zone-level demand and supply shares](figures/fig2_zone_mismatch.png)
*Figure 2 — Three shares per zone (demand, departures, stops), January-July 2026.*

**The supply does not follow the demand across the day either.** Visitor headcount peaks at **5.4%** in
the 16:00 hour, but **20.2%** of headcount falls between 00:00 and 05:59, when only **3.6%** of weekday
departures run.

![Hour-of-day demand against supply](figures/fig3_hourly_profile.png)
*Figure 3 — Hour-of-day demand share against weekday and weekend departure shares; undersupplied hours shaded.*

**Ridership intensity falls while arrivals grow.** Bus trips per visitor go from **9.96** in 2023Q1 to
**5.56** in 2025Q3 (**5.83** in 2025Q4), a decline of **41-44%**; quarterly arrivals against quarterly
passenger trips still correlate at r = 0.917, so the two grow together but at different rates.

![Correlation panels](figures/fig4_correlation.png)
*Figure 4 — (a) monthly scatter with r printed, n = 36; (b) bus trips per arrival by quarter, n = 12.*

**Seasonality is stable, the level is not.** The 2026 monthly shape repeats the 2023-2025 shape
(Spearman rho = **0.80**, p = 0.010, nine paired months) while sitting above the base in every one of
the nine months (index 109.8 in June to 155.8 in February). The seasonal index peaks in **August at
128.97** and bottoms in September.

![Seasonality](figures/fig8_seasonality.png)
*Figure 8 — Seasonal shape (2023-2025 base) against the nine published months of 2026.*

**Inside the city, demand is concentrated.** On the 24 districts the Herfindahl index is **2,229** (the
equivalent of 4.49 equal districts) and the top three districts hold **62.43%** of headcount; Cotai alone
is 43.7% of the 2023-2025 base (44.0% of the 45-month total). The cross-district supply elasticity is
**0.348** — a district with ten times the visitor load carries only about 2.2 times the scheduled
departures.

![District choropleth](figures/fig14_district_choropleth.png)
*Figure 14 — The 24-district layer: level, 2026 shift and density.*

Supporting views — quarterly evolution, annual alignment, monthly zone share, the district × hour
heatmap — are in `figures/` and `figures/fig9_quarterly_evolution.png`,
`figures/fig10_annual_alignment.png`, `figures/fig11_zone_month_share.png`,
`figures/fig5_district_hour_heatmap.png`.

The remaining delivered figures carry the process and the robustness checks rather than the headline
claims, and are referenced from the report's Appendix A: `figures/fig6_workplan.png` (work plan),
`figures/fig7_monthly_dashboard.png` (dashboard preview), `figures/fig12_optional_blocks.png`,
`figures/fig12a_optional_event_gateway.png`, `figures/fig12b_optional_shuttle_goldenweek.png`
(exploratory blocks), `figures/fig13_2026_shift.png` (2026 shift), plus the ten visualisation exports
`figures/viz_fig02a_rq1_coupling.png`, `figures/viz_fig06_quarter_profile.png`,
`figures/viz_fig07_2026_level_vs_base.png`, `figures/viz_fig08_distribution_diagnostics.png`,
`figures/viz_fig09_market_waffle.png`, `figures/viz_fig10_lag_crosscorrelation.png`,
`figures/viz_fig11_regression_diagnostics.png`, `figures/viz_fig12_dashboard_preview.png`,
`figures/viz_fig_h1_correlation_matrix.png` and `figures/viz_fig_h2_scatter_matrix.png`.
`figures/` therefore holds **26 PNGs**, the same 26 that Appendix A of the report declares.

![Quarterly ridership profile](figures/viz_fig06_quarter_profile.png)
![2026 level against the 2023-2025 base](figures/viz_fig07_2026_level_vs_base.png)
![Distribution and lag structure diagnostics](figures/viz_fig10_lag_crosscorrelation.png)
![Regression diagnostics](figures/viz_fig11_regression_diagnostics.png)

**Scope of the claim.** The findings describe Macao in the 2023-2025 recovery window at monthly,
quarterly, zone, hour and district grain. They do not establish causality, and they do not transfer
to a steady-state year: the window *is* the recovery, which is a property of the data, not of the
method.

---



## 6. Limitations

- **Measurement systems are not interchangeable.** Bus ridership counts boardings by residents and
visitors; the district × hour figure is a sample of visitor presence (99.9% of arrivals in 2025), not
a count of arrivals; occupancy is a room-based rate from a hotel survey. The three are compared as
shares, ratios and correlations only, never added or subtracted.
- **Window.** H1-H3 use the 36 months 2023-01 … 2025-12. The panels carry 45 months and 15 quarters so
that the window and the pandemic exclusion can be audited from the data; the longer span is used for
context and seasonality only.
- **2026 is a snapshot.** Nine months, and the MGTO files are released year-to-date, so the 2026 figures
come from a single year-to-date file; the hour layer stops at July 2026.
- **Supply is inferred, not observed.** Weekday departures are read from published timetables at the
midpoint of each headway range; weekend and weekday supply are averaged over one timetable snapshot
rather than tracked across 45 months.
- **Occupancy is a simple mean** across hotel establishments, not a room-night weighted rate.
- **Coverage gaps in the source.** Buses in service are not published from 2026-04 onward; the September
2026 same-day / overnight split is not published, so that share is blank rather than interpolated.
- **Correlation assumptions.** Arrivals are strongly seasonal and autocorrelated, so the Pearson p-values
are indicative; the report leans on effect sizes and on the partial correlation instead of on
significance alone, and a nine-point seasonal base can be moved by one unusual year.
- **Two steps are results, not scripts.** `match_zone_supply_demand.csv` and `match_hourly_profile.csv`
were produced by exploratory steps that were not saved as scripts; they are committed so the notebook
runs end to end, but rebuilding them from `data/` means redoing two joins by hand. Everything else in
the chain is scripted and re-runnable (see [§8](#8-how-to-reproduce)).

---



## 7. Dependencies and environment

Declared in `[requirements.txt](requirements.txt)` (lower bounds, not pins):

```
pandas>=2.2   numpy>=1.26   scipy>=1.13   openpyxl>=3.1
matplotlib>=3.8   seaborn>=0.13   plotly>=5.22   dash>=2.17   bokeh>=3.3
nbformat>=5.9   nbconvert>=7.10   ipykernel>=6.28   python-docx>=1.1
```

The delivered run used **Python 3.11.8** with pandas 3.1.1, numpy 2.4.6, scipy 1.17.1, openpyxl 3.1.5,
matplotlib 3.11.2, plotly 7.2.0, dash 4.5.1 and python-docx 1.2.0. The code avoids anything newer than
pandas 2.2 / numpy 1.26, so Python 3.11 or newer works.

```bash
python -m venv .venv
.venv\Scripts\activate           # Windows;  source .venv/bin/activate on macOS / Linux
pip install -r requirements.txt
```

---



## 8. How to reproduce

Run from the repository root. Steps 3, 5, 6, 7 and 8 run **offline from the committed files**:

```bash
# 1  gate: every raw source is present and the delivered panels still have their row counts
python scripts/data_cleaning/01_ingest.py

# 2  clean the three module series to 45 complete months (2023-01 .. 2026-09)
python scripts/data_cleaning/02_clean_series.py

# 3  rebuild the arrivals series (225 months) and the three hotel tables from the DSEC extracts
python scripts/build_arrivals.py
python scripts/build_hotel_tables.py

# 4  rebuild the three integrated panels (previous versions are snapshotted and hashed first)
python scripts/build_panels.py

# 5  re-derive the monthly panel and compare it series by series with the delivered panel
python scripts/data_cleaning/03_panel_build.py

# 6  monthly / quarterly / annual tables (legacy helper; the notebook derives and rewrites the same CSVs)
python scripts/build_period_analysis.py

# 7  copy the panels the dashboard reads (MD5 compared; --check verifies only)
python scripts/sync_dashboard_data.py --check

# 8  rebuild every figure, the tables and the interactive district map
jupyter nbconvert --to notebook --execute --inplace notebooks/cisc7204_pipeline_M3.ipynb
```

`python scripts/data_cleaning/run_all.py` runs steps 1, 2, 3, 5 and 7 as one gated sequence and stops at
the first failure. Step 4 is deliberately outside that sequence because it overwrites the integrated
panels. Step 5 fails on any series that differs by more than 0.5%, on an undefined relative difference,
and on a non-zero value where the delivered panel has a zero baseline.

**The pipeline notebook is self-contained.** `notebooks/cisc7204_pipeline_M3.ipynb` builds the panels,
the matching layers, the period tables, the 24-district geometry and all the figures inside its own cells
and displays each figure as it goes; nothing has to be executed beforehand. Its Section 15 downloads the
district polygons only if the committed ones in `data/geo/stats_zones/` are missing — with them present,
the whole notebook runs offline.

Check against the delivered numbers without writing anything:

```bash
python scripts/build_arrivals.py --check
python scripts/build_hotel_tables.py --check
python scripts/sync_dashboard_data.py --check
```



### Dashboard

```bash
python Dashboard/app.py                 # serves the interactive dashboard locally
```

or open `Dashboard/CISC7204_ClassE_Team01_Dashboard.html` directly — it is a self-contained export
(Plotly embedded) and needs no server. Screenshots of the rendered views are in `Dashboard/preview/`.

---



## 9. What I would improve next

1. Turn the two hand-made matching layers into scripts, so that the whole chain — not eight of nine
  steps — runs from `data/` with no manual joins.
2. Replace the timetable-midpoint supply estimate with observed vehicle movements (or at least with
  several timetable snapshots), which is the weakest link in the zone and hour gap claims.
3. Weight occupancy by room-nights instead of taking a simple mean, and add the 2026 same-day split as
  soon as DSEC publishes it.
4. Move from correlation to an explicit counterfactual: given the district × hour demand, what would a
  supply allocation with elasticity 1.0 look like, and what would it cost?

---



## 10. Team declaration and my individual contribution

This is a **team project**, submitted in CISC7204 Class E Team 01 by six members, and the report is
authored jointly:


| Member            | Module duty recorded in the report                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| SONG ZHUOXI       | coordinator and project tracker; delivery plan and source-market composition                                                                                             |
| **KONG KIN MENG** | **arrivals module lead (including the same-day / overnight split); owner of the master dataset; merges the monthly and quarterly panels and runs the validation checks** |
| FONG HIO LAM      | scribe                                                                                                                                                                   |
| KUAN CHI KIT      | quality reviewer                                                                                                                                                         |
| FONG CHIN WAI     | team reporter; quality review support                                                                                                                                    |
| XIAN QILAN        | liaison                                                                                                                                                                  |


**My own contribution (KONG KIN MENG).** I led the visitor-arrivals module, including the same-day /
overnight split, and I own the master dataset: I merged the monthly and quarterly panels, ran the
validation checks that must pass before any figure is redrawn (row counts, month keys, the 0.5% series
tolerance in step 5), and I authored the three visuals of §8.2 of the report — the long-run arrivals
series (Figure 1 above), the seasonal shape against 2026, and the month-by-month 2026 comparison.

**Declaration.** This repository publishes the team's data, code and report with the members' names
kept and all student IDs removed, so that individual contribution is visible without exposing personal
identifiers. All photographs, the group video, the photo-bearing slide deck, work plans, minutes,
peer-review sheets and internal audit notes were deliberately left out. Figures and text remain the
joint work of the team and are cited as such; any reuse should credit the team and the original data
publishers.

---



## 11. Files, references and licence

- Report: `[reports/cisc7204-Class_E-Team_01-FinalReport.pdf](reports/cisc7204-Class_E-Team_01-FinalReport.pdf)`
(`[.docx](reports/cisc7204-Class_E-Team_01-FinalReport.docx)`) — research questions, data audit,
methods, results, discussion, limitations, division of work. This is the final submission version; the
only change made here is that the six student IDs on the authorship page are replaced by
`[Student ID removed]`.
- Data documentation: `[reports/data_dictionary.md](reports/data_dictionary.md)` — every panel, column,
unit, source file and cleaning decision.
- Data coverage audit: `[reports/data_coverage_audit_2026-11-04.md](reports/data_coverage_audit_2026-11-04.md)`
— what each source publishes, what is missing, and how the gaps were handled.
- Interactive district map: `[reports/district_map_interactive.html](reports/district_map_interactive.html)`
— the 24-district layer, exported from the pipeline notebook and readable without a server.
- Notebook guide: `[notebooks/README_Notebooks.md](notebooks/README_Notebooks.md)` — run order, cell map
and the output file each cell writes; `[notebooks/Cross_check_and_pending_revisions.md](notebooks/Cross_check_and_pending_revisions.md)`
records the cell-by-cell cross-check between figures and report.
- Dashboard guide: `[Dashboard/README_Dashboard.md](Dashboard/README_Dashboard.md)` — how the app and the
self-contained HTML export are produced; page geometry in `Dashboard/preview/html_structure.md`.
- Output register: `data_processed/output_manifest.csv` lists every processed table and every figure with
its script, notebook cell and row count, so a delivered number can be traced back to the cell that made it.
- Figure register: filenames carry the report figure number, and each figure is produced by exactly one
notebook cell, so a chart can be matched to its caption without opening a register.
- Data citation: MGTO *Macao Tourism Data Plus*; DSEC visitor arrivals, hotel occupancy, guests and
rooms; DSAT monthly / quarterly ridership releases; data.gov.mo; accessed 4 November 2026.
- Code in this repository is released for academic reuse with attribution to CISC7204 Class E Team 01.
**Data files are redistributed, not re-licensed**: they remain the property of their publishers and *are subject to each publisher's terms.*
