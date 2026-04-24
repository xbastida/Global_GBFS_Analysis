# Bikesharing Coverage & Equity — Project Overview

**Date:** 2026-04-12  
**Target venues:** *Cities*, *Journal of Transport and Land Use*

---

## What This Project Is

A cross-national scientific paper comparing docked bikesharing systems across **25–35 cities worldwide** on two dimensions:

- **Coverage** — what share of the urban population lives within walking distance of a station
- **Equity** — how evenly that coverage is distributed across sociodemographic groups

Cities are classified into four archetypes on a 2×2 matrix, and a regression identifies city-level predictors of each dimension.

---

## Research Questions

| # | Question |
|---|---|
| RQ1 | What share of the urban population lives within walking distance of a docked bikesharing station, and how does this vary across cities? |
| RQ2 | How is coverage distributed across sociodemographic groups? Does it concentrate in advantaged or disadvantaged areas? |
| RQ3 | Can cities be classified into meaningful archetypes on the coverage–equity matrix? |
| RQ4 | What city-level factors (operator model, system age, urban form, national income) predict more equitable and broader coverage? |

---

## Study Sample

### Inclusion criteria

- Active docked system in the Mobility Database
- System age ≥ 2 years
- WorldPop 100m population raster available
- At least one sociodemographic source available
- Geographic stratification: ≥ 4 world regions (North America, Europe, Latin America, Asia/Pacific/Africa)

### Target: 25–35 cities

Large enough for regression analysis; small enough for careful per-city data curation.

### Reference date

All GBFS feeds archived in a single calendar month for temporal comparability. Raw responses archived for reproducibility.

---

## Data Sources

| Data | Source | Granularity |
|---|---|---|
| Station locations & capacity | GBFS `station_information` feeds (Mobility Database) | Per station |
| Population | WorldPop 100m gridded raster | 100m grid |
| City boundaries | GADM level-2 | Municipal polygon |
| Built-up extent | Global Human Settlement Layer (GHSL) | 100m grid |
| Deprivation (primary) | National census (varies by country) | Census tract |
| Deprivation (fallback) | HDI + WorldPop density | Country / grid |
| City-level predictors | World Bank, Mobility Database metadata, system websites | City |

---

## Methods Summary

### 1. Coverage Score

- Buffer each station by **300m** walking radius (sensitivity check at 500m)
- Intersect buffers with WorldPop population grid
- Coverage = % of city population inside at least one buffer
- City boundary = GADM level-2 polygon, clipped to GHSL built-up extent

### 2. Equity Index (EI)

Spatial units (two scales):
- **Scale A** — 500m × 500m regular grid (globally consistent)
- **Scale B** — local census tracts where available

Per unit: assign coverage (binary), deprivation score (census or proxy), and population (WorldPop sum).

Rank units from most deprived to least deprived → plot cumulative population vs. cumulative coverage = **Coverage Concentration Curve**.

**EI = 1 − Gini-equivalent of the curve**
- EI = 1 → coverage proportional to population regardless of deprivation
- EI < 1 → coverage skews toward less-deprived (advantaged) areas
- EI > 1 → coverage skews toward more-deprived areas (pro-poor)

### 3. Coverage–Equity Matrix (2×2)

Median splits on both axes define four quadrant archetypes:

|  | High Coverage | Low Coverage |
|---|---|---|
| **High EI** | Broad & Fair | Limited & Fair |
| **Low EI** | Broad & Unequal | Limited & Unequal |

Cities plotted as labelled scatter points on the continuous axes.

### 4. Explanatory Regression

Two OLS models with robust HC3 standard errors:

| Model | Dependent | Predictors |
|---|---|---|
| M1 | Coverage score | Operator type, system age, city population, urban density, GDP per capita |
| M2 | Equity Index | Operator type, system age, national Gini, urban density, GDP per capita |

- VIF check (drop if > 5)
- ≤ 5 predictors per model
- Report adjusted R², standardised coefficients

---

## Paper Structure

| Section | Content | Target |
|---|---|---|
| Abstract | RQs, sample, key finding, policy punchline | 250w |
| 1. Introduction | The equity gap, why cross-national comparison is missing, contribution | 800w |
| 2. Literature Review | Equity in urban transport, prior single-city studies, the gap | 1,200w |
| 3. Data & Methods | City selection, GBFS pipeline, coverage metric, EI, regression | 2,000w |
| 4. Results — Coverage | RQ1: distribution of coverage scores across cities | 650w |
| 5. Results — Equity | RQ2: Concentration Curves panel, distribution of EI | 700w |
| 6. Results — Matrix & Predictors | RQ3: scatter + archetypes; RQ4: regression tables | 900w |
| 7. Discussion | Archetype drivers, policy levers, limitations | 1,000w |
| 8. Conclusion | Summary, open data, future work | 400w |

**Total target: ~7,850 words**

### Key Figures

1. World map of study cities, coloured by archetype
2. Panel of Coverage Concentration Curves (8–12 representative cities)
3. 2×2 coverage–equity scatter (signature figure)
4. Forest plot of regression coefficients (M1 and M2 side by side)

---

## Analysis Pipeline

```
notebooks/
  01_city_selection.ipynb     → data/cities.csv
  02_data_collection.ipynb    → data/gbfs/, worldpop/, gadm/, ghsl/, census/
  03_coverage_metric.ipynb    → cities.csv + coverage_300, coverage_500 columns
  04_equity_metric.ipynb      → cities.csv + ei_grid, ei_census columns
  05_regression.ipynb         → output/tables/
  06_figures.ipynb            → output/figures/

src/
  gbfs.py        — GBFS feed fetching and archiving
  spatial.py     — buffers, population intersection, coverage score
  equity.py      — spatial units, concentration curve, EI
  regression.py  — VIF check, OLS fitting, table export
```

Each phase depends on the previous. Within Phase 2, per-city data collection can be parallelised.

### Current status

| Phase | Notebook | Status |
|---|---|---|
| 1 — City selection | `01_city_selection.ipynb` | Notebook built; **awaiting manual city selection** |
| 2 — Data collection | `02_data_collection.ipynb` | Not started |
| 3 — Coverage metric | `03_coverage_metric.ipynb` | Not started |
| 4 — Equity metric | `04_equity_metric.ipynb` | Not started |
| 5 — Regression | `05_regression.ipynb` | Not started |
| 6 — Figures | `06_figures.ipynb` | Not started |

**Immediate next step:** run `01_city_selection.ipynb`, select 25–35 cities in the widget, export `data/cities.csv`, and fill in `operator_type` manually.

---

## Out of Scope

- Station availability / real-time occupancy
- Longitudinal tracking across multiple years (noted as future work)
- Dockless or hybrid systems
- Modal integration or trip data
- Individual-level travel behaviour
