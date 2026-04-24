# Bikesharing Coverage & Equity — Implementation Plan

**Date:** 2026-04-12
**Spec:** `docs/superpowers/specs/2026-04-12-station-plot-design.md` (paper pipeline section)

---

## File Structure to Create

```
notebooks/
  01_city_selection.ipynb
  02_data_collection.ipynb
  03_coverage_metric.ipynb
  04_equity_metric.ipynb
  05_regression.ipynb
  06_figures.ipynb
src/
  gbfs.py
  spatial.py
  equity.py
  regression.py
data/
  cities.csv            (output of notebook 01)
  gbfs/<city_slug>/
  worldpop/<city_slug>.tif
  gadm/<city_slug>.gpkg
  ghsl/<city_slug>.tif
  census/<city_slug>.gpkg
output/
  figures/
  tables/
```

---

## Phase 1 — City Selection (`01_city_selection.ipynb`)

**Goal:** Filter Mobility Database catalog → `data/cities.csv` (25–35 curated cities).

### Steps
1. Download `sources.csv` from Mobility Database (cached to `data/sources.csv`)
2. Filter: `data_type == 'gbfs'`, `status == 'active'`, docked/station-based only
3. Apply selection criteria:
   - System age ≥ 2 years (use launch date from metadata or system website)
   - WorldPop 100m raster known to exist (spot-check via `worldpop.org` REST API)
   - At least one sociodemographic source flagged as available
4. Geographic stratification: ensure ≥4 regions (North America, Europe, Latin America, Asia/Pacific/Africa)
5. Manual curation step: display candidate list as a sortable table; user marks final 25–35
6. Export `data/cities.csv` with columns: `city_slug`, `system_name`, `provider`, `municipality`, `country`, `region`, `operator_type`, `launch_year`, `auto_discovery_url`

**Output:** `data/cities.csv`

---

## Phase 2 — Data Collection (`02_data_collection.ipynb` + `src/gbfs.py`)

**Goal:** Archive all spatial/statistical data for each city in `cities.csv`.

### 2a — GBFS Archive (`src/gbfs.py`)
- `fetch_station_information(auto_discovery_url) -> list[dict]`
  - Multi-language handling: try `en`, fall back to first key
  - Returns list with `lat`, `lon`, `capacity` per station
- `archive_gbfs(city_slug, stations) -> Path`
  - Saves raw JSON to `data/gbfs/<city_slug>/station_information.json`
  - Adds timestamp metadata for reproducibility

### 2b — WorldPop Rasters
- Use WorldPop REST API to download 100m population rasters per country
- Clip to city GADM boundary + 1km buffer
- Save to `data/worldpop/<city_slug>.tif`

### 2c — GADM Boundaries
- Download GADM level-2 GeoPackage per country
- Extract municipality polygon(s) for each city (handle multi-polygon cities, e.g., Greater London)
- Save to `data/gadm/<city_slug>.gpkg`

### 2d — GHSL Built-up Extent
- Download GHSL `GHS_BUILT_S` tiles covering each city
- Clip and binarise (threshold: `> 0` = built-up)
- Save to `data/ghsl/<city_slug>.tif`

### 2e — Census / Sociodemographic Data
- Per-city manual or semi-automated download (varies by country)
- Fallback: HDI (country-level) + WorldPop density grid
- Save spatial data to `data/census/<city_slug>.gpkg` with column `deprivation_score`
- Flag approach in `cities.csv` column `deprivation_source`

### 2f — City-level Predictors
- Append to `cities.csv`: `gdp_per_capita`, `gini_coeff`, `city_population`, `urban_density`, `system_age`
- Sources: World Bank API, OECD, Mobility Database metadata

**Output:** Populated `data/` directories; enriched `cities.csv`

---

## Phase 3 — Coverage Metric (`03_coverage_metric.ipynb` + `src/spatial.py`)

**Goal:** Compute per-city coverage score (% urban population within 300m of a station).

### `src/spatial.py` functions
- `load_stations_gdf(city_slug) -> GeoDataFrame` — reads archived GBFS JSON, returns point GDF in WGS84
- `buffer_stations(stations_gdf, radius_m) -> GeoDataFrame` — projects to UTM, buffers, dissolves overlaps, reprojects to WGS84
- `clip_to_built_up(boundary_gpkg, ghsl_tif) -> GeoDataFrame` — masks city boundary to GHSL built-up extent
- `intersect_population(buffer_geom, worldpop_tif) -> float` — sums pixel values inside buffer polygon
- `compute_coverage_score(city_slug, radius_m=300) -> dict` — orchestrates all above; returns `{covered_pop, total_pop, coverage_pct}`

### Notebook cell sequence
1. Load `cities.csv`
2. For each city: run `compute_coverage_score(city_slug, 300)` and `compute_coverage_score(city_slug, 500)` (sensitivity)
3. Append `coverage_300`, `coverage_500` columns to `cities.csv`
4. Display distribution table + histogram

**Output:** Updated `cities.csv` with coverage columns

---

## Phase 4 — Equity Metric (`04_equity_metric.ipynb` + `src/equity.py`)

**Goal:** Compute per-city Equity Index (EI) from Coverage Concentration Curve.

### `src/equity.py` functions
- `build_spatial_units(city_slug, scale='grid') -> GeoDataFrame`
  - `scale='grid'`: 500m × 500m regular grid clipped to built-up city extent
  - `scale='census'`: load `data/census/<city_slug>.gpkg`
- `assign_coverage(units_gdf, buffer_geom) -> GeoDataFrame` — binary or proportional coverage per unit
- `assign_deprivation(units_gdf, city_slug) -> GeoDataFrame` — joins deprivation score; z-score normalises
- `assign_population(units_gdf, worldpop_tif) -> GeoDataFrame` — sums WorldPop pixels per unit
- `compute_concentration_curve(units_gdf) -> tuple[ndarray, ndarray]`
  - Sorts units from most deprived to least deprived
  - Returns (cumulative_population_share, cumulative_coverage_share)
- `compute_equity_index(curve) -> float`
  - EI = 1 − 2 × area between curve and diagonal (Gini-equivalent)
  - EI = 1: proportional; < 1: pro-rich; > 1: pro-poor

### Notebook cell sequence
1. Load `cities.csv`
2. For each city (grid scale): build units → assign coverage, deprivation, population → compute curve → compute EI
3. Repeat for census scale where available
4. Append `ei_grid`, `ei_census` columns to `cities.csv`
5. Save per-city curve arrays to `data/equity_curves/<city_slug>.npz` (for figure notebook)

**Output:** Updated `cities.csv` with EI columns; curve arrays saved

---

## Phase 5 — Regression (`05_regression.ipynb` + `src/regression.py`)

**Goal:** Fit OLS models M1 (coverage) and M2 (equity) with HC3 SEs and VIF check.

### `src/regression.py` functions
- `vif_check(X: DataFrame) -> DataFrame` — returns VIF per predictor; warns if any > 5
- `fit_ols(y, X, model_name) -> RegressionResultsWrapper`
  - Uses `statsmodels.OLS` with `cov_type='HC3'`
  - Prints adjusted R², standardised coefficients
- `export_table(results, path) -> None` — saves CSV + LaTeX to `output/tables/`

### Model specs

```
M1: coverage_300 ~ operator_type + system_age + log(city_population) + urban_density + log(gdp_per_capita)
M2: ei_grid      ~ operator_type + system_age + gini_coeff + urban_density + log(gdp_per_capita)
```

- `operator_type` dummified (reference: public agency)
- Drop predictors with VIF > 5 (document in paper)
- Max 5 predictors per model (per spec)

### Notebook cell sequence
1. Load `cities.csv`; drop cities with missing values on any model variable (report N)
2. VIF check → prune if needed
3. Fit M1, M2 → print summaries
4. Export tables to `output/tables/`

**Output:** `output/tables/m1_coverage.csv`, `output/tables/m2_equity.csv`, `.tex` versions

---

## Phase 6 — Figures (`06_figures.ipynb`)

**Goal:** Produce all four paper figures as PNG + SVG.

### Figure 1 — World Map of Study Cities
- `geopandas` world basemap
- Cities as scatter points, coloured by quadrant archetype (2×2 classification)
- Legend: four archetype labels
- Save: `output/figures/fig1_world_map.{png,svg}`

### Figure 2 — Coverage Concentration Curves Panel
- 8–12 representative cities (one per archetype + geographic spread)
- Each subplot: x = cumulative population %, y = cumulative coverage %
- Reference diagonal (45°) in grey
- Curves coloured by EI quartile
- Save: `output/figures/fig2_concentration_curves.{png,svg}`

### Figure 3 — 2×2 Coverage–Equity Scatter (signature figure)
- x = coverage_300, y = ei_grid
- Median reference lines (dashed)
- Cities as labelled scatter points (city name labels, offset to avoid overlap)
- Quadrant annotations (archetype names)
- Save: `output/figures/fig3_coverage_equity_matrix.{png,svg}`

### Figure 4 — Forest Plot of Regression Coefficients
- Standardised coefficients with 95% CI from HC3 SEs
- M1 and M2 side by side (two panels)
- Reference line at 0
- Save: `output/figures/fig4_regression_forest.{png,svg}`

---

## Dependencies (`pyproject.toml` additions)

```
pandas, geopandas, shapely, rasterio, pyproj
requests
matplotlib, seaborn
statsmodels
ipywidgets
jupyterlab
contextily
```

---

## Open Questions (from spec, to resolve in Phase 2)

1. Which national census datasets are accessible for shortlisted cities? — resolve city-by-city during Phase 2
2. GHSL built-up threshold — use `GHS_BUILT_S > 0` (any built-up fraction); document in Methods
3. Multi-polygon cities (e.g., Greater London) — union of GADM level-2 polygons; document boundary decisions per city in supplementary

---

## Sequencing

```
Phase 1 (city selection) → Phase 2 (data collection) → Phase 3 (coverage) → Phase 4 (equity) → Phase 5 (regression) → Phase 6 (figures)
```

Each phase is a hard dependency on the previous. Within Phase 2, sub-tasks 2a–2f can be parallelised per city.
