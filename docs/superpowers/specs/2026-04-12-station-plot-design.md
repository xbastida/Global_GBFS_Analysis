# Station Map Plot — Design Spec

**Date:** 2026-04-12
**Status:** Approved

## Goal

A Jupyter notebook that downloads the Mobility Database catalog, filters to active docked bikesharing systems, lets the user pick one interactively, fetches its GBFS station data, and saves a matplotlib map image where dot size represents station capacity.

## Architecture

Single notebook: `notebooks/station_map.ipynb`

Linear cell sequence — each cell has one clear responsibility. No modules, no classes. Simple enough that the whole thing can be understood top to bottom.

## Cell Structure

### Cell 1 — Imports
Standard imports: `pandas`, `requests`, `matplotlib.pyplot`, `ipywidgets`, `pathlib`, `json`.

### Cell 2 — Catalog download (cached)
- Download `https://storage.googleapis.com/mdb-latest/sources.csv` on first run
- Cache to `data/sources.csv` (relative to repo root)
- If file already exists, skip download and load from disk
- Print whether it was freshly downloaded or loaded from cache

### Cell 3 — Filter and select
- Filter CSV to rows where `data_type == 'gbfs'` and `status == 'active'`
- For docked filtering: use the strict column available in the CSV (inspect at runtime; expected to be `entity_type` or a `features` field containing `'station_based'`). If the column is absent, raise a clear error rather than silently showing all systems.
- Display filtered systems as a numbered `ipywidgets.Select` widget showing provider name + municipality + country
- User picks from the widget; selection stored in a variable for the next cell

### Cell 4 — Fetch station data
- Read the auto-discovery URL from the selected row (`urls.auto_discovery` column)
- GET auto-discovery JSON → iterate `data.<lang>.feeds` to find `station_information`
- Handle multi-language feeds: try `en` first, fall back to first available language key
- GET `station_information` URL → extract list of stations
- Each station needs: `lat`, `lon`, `capacity` (default to 10 if missing)
- Print station count as a sanity check

### Cell 5 — Plot and save
- Scatter plot: x=lon, y=lat
- Dot size: `capacity * 5` (empirically readable at typical city scale)
- Dot colour: capacity mapped through `viridis` colormap
- Colorbar labelled "Station Capacity"
- Title: `<provider> — <municipality>, <country>`
- Axes labelled Longitude / Latitude
- Save to `output/<provider>_<municipality>_stations.png` (spaces replaced with underscores, lowercased)
- `plt.close()` after saving (no interactive window)
- Print the saved path

## Data Layout

```
data/
  sources.csv           # cached Mobility Database catalog
output/
  <system>_stations.png # saved plot images
notebooks/
  station_map.ipynb
pyproject.toml
```

Both `data/` and `output/` are created by the notebook if they don't exist.

## Dependencies

Managed via `pyproject.toml` + uv:

- `pandas` — CSV loading and filtering
- `requests` — HTTP fetching
- `matplotlib` — plotting
- `jupyterlab` — notebook environment
- `ipywidgets` — interactive system selector

## Error Handling

- Missing docked-filter column → raise with a message listing available columns so the user can investigate the CSV
- HTTP errors on GBFS fetch → raise with the URL and status code
- No `station_information` feed found in auto-discovery → raise with the system name
- Zero stations returned → raise before attempting to plot

## Out of Scope

- Station status / availability data
- Basemap or tile background (matplotlib axes only)
- Multi-system comparison
- Any metrics beyond station location and capacity

---                                        
                                                             
  # Bikesharing Coverage & Equity Paper — Design Spec
                                         
  **Date:** 2026-04-12                                                                                                                                                                                                                        
  **Status:** Approved                                                             
  **Target venues:** *Cities*, *Journal of Transport and Land Use*                                                                                                                                                                            
                                                             
  ---                                                                                                                                                                                                                                         
                                                                                
  ## Goal                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                              
  A scientific paper comparing docked bikesharing systems across 25–35 cities worldwide on two orthogonal dimensions — coverage (how much of the city is served) and equity (how evenly that coverage is distributed across sociodemographic  
  groups). Cities are classified into four archetypes on a 2×2 matrix, and a second-stage regression identifies city-level predictors of each dimension.                                                                                      
                                                                                
  ---                                                                                                                                                                                                                                         
                                         
  ## Research Questions                                                                                                                                                                                                                       
                                                                                
  **RQ1 — Coverage:** What share of the urban population lives within walking distance of a docked bikesharing station, and how does this vary across cities?
                                                                                                                                                                                                                                              
  **RQ2 — Equity:** How is coverage distributed across sociodemographic groups (income, deprivation, population density)? Does coverage concentrate in advantaged or disadvantaged areas?
                                                                                                                                                                                                                                              
  **RQ3 — Typology:** Can cities be classified into meaningful archetypes based on their position on the coverage–equity matrix?
                                                          
  **RQ4 — Predictors:** What city-level factors (operator model, system age, urban form, national income) are associated with more equitable and broader coverage?
                                                          
  ---                                                                                                                                                                                                                                         
                                                          
  ## Study Design & Sample                                                                                                                                                                                                                    
                                                                                
  ### City Selection Criteria                                                                                                                                                                                                                 
                                                                                
  - Present in the Mobility Database as an active docked system                                                                                                                                                                               
  - System operational for ≥2 years (excludes immature rollouts)                
  - WorldPop population raster available at ≤100m resolution                                                                                                                                                                                  
  - At least one sociodemographic variable available (national census or global proxy)
  - Geographically stratified: ≥4 world regions represented (North America, Europe, Latin America, Asia/Pacific/Africa)
                                                          
  ### Target Sample                                                                                                                                                                                                                           
                                                          
  25–35 cities — large enough for regression analysis, small enough for careful per-city data curation.                                                                                                                                       
                                                                                
  ### Reference Date                                                                                                                                                                                                                          
                                                                                                                                                                                                                                              
  Single snapshot month: the GBFS feeds for all cities are fetched and archived in the same calendar month to ensure temporal comparability. Raw GBFS responses are archived alongside the paper for reproducibility.                         
                                                                                                                                                                                                                                              
  ### Operator Classification                                                                                                                                                                                                                 
                                                                                                                                                                                                                                              
  Each system coded as one of three types: public agency, public-private partnership, or private operator. Source: Mobility Database metadata + system websites.                                                                              
                                                                                
  ---                                                                                                                                                                                                                                         
                                                                                
  ## Methodology                                                                                                                                                                                                                              
                           
  ### Step 1 — Coverage Metric                                                                                                                                                                                                                
                                                                                
  - Station service area: 300m walking buffer (primary analysis), 500m (sensitivity check)                                                                                                                                                    
  - Intersect station buffers with WorldPop 100m population grid                
  - Coverage score = % of city population within at least one station buffer                                                                                                                                                                  
  - City boundary: GADM level-2 (urban municipality polygon), clipped to built-up extent (Global Human Settlement Layer) to exclude uninhabited fringe
                                          
  ### Step 2 — Equity Metric                              
                                                                                                                                                                                                                                              
  **Spatial units (two-scale approach):**                 
  - Scale A: 500m × 500m regular grid (globally consistent)                                                                                                                                                                                   
  - Scale B: local census tracts or neighbourhoods (aligned with sociodemographic data)
                                                                                                                                                                                                                                              
  **Sociodemographic scoring per unit:**                                                                                                                                                                                                      
  - Where national census data available: composite deprivation index (income + education + employment, z-score normalised)                                                                                                                   
  - Where only global proxies available: HDI + WorldPop density as a two-variable proxy                                                                                                                                                       
  - Approach flagged clearly per city in supplementary material                                                                                                                                                                               
                                                                                                                                                                                                                                              
  **Equity Index (EI) construction:**                     
  1. Rank spatial units from most deprived to least deprived                                                                                                                                                                                  
  2. Plot cumulative population vs. cumulative bikesharing coverage — the Coverage Concentration Curve                                                                                                                                        
  3. EI = 1 − Gini-equivalent of the curve                                                                                                                                                                                                    
     - EI = 1: coverage perfectly proportional to population regardless of deprivation                                                                                                                                                        
     - EI < 1: coverage skews toward less-deprived (more advantaged) areas                                                                                                                                                                    
     - EI > 1: coverage skews toward more-deprived areas (pro-poor distribution)                                                                                                                                                              
                                                                                                                                                                                                                                              
  ### Step 3 — Coverage–Equity Matrix (2×2)                                                                                                                                                                                                   
                                                                                                                                                                                                                                              
  - X-axis: Coverage score (continuous, 0–100%)                                                                                                                                                                                               
  - Y-axis: Equity Index (continuous)                                                                                                                                                                                                         
  - Median splits define four quadrant boundaries (shown as reference lines, not hard categories)                                                                                                                                             
  - Four archetypes:                                                                                                                                                                                                                          
    - **Broad & Fair** (high coverage, high EI)                                                                                                                                                                                               
    - **Broad & Unequal** (high coverage, low EI)                                                                                                                                                                                             
    - **Limited & Fair** (low coverage, high EI)                                                                                                                                                                                              
    - **Limited & Unequal** (low coverage, low EI)                                                                                                                                                                                            
  - Cities plotted as labelled scatter points on the continuous axes                                                                                                                                                                          
                                          
  ### Step 4 — Explanatory Regression                                                                                                                                                                                                         
                                                                                                                                                                                                                                              
  Two separate OLS models (one per dependent variable):                                                                                                                                                                                       
                                                                                                                                                                                                                                              
  | Model | Dependent variable | Predictors |                                   
  |---|---|---|                                                                                                                                                                                                                               
  | M1 | Coverage score | Operator type (categorical), system age, city population, urban density, GDP per capita |
  | M2 | Equity Index | Operator type (categorical), system age, national Gini coefficient, urban density, GDP per capita |                                                                                                                   
                                                                                
  - Robust standard errors (HC3)                                                                                                                                                                                                              
  - VIF check for multicollinearity (drop predictors if VIF > 5)                                                                                                                                                                              
  - Report adjusted R², standardised coefficients         
  - Sample size constraint: ≤5 predictors per model to avoid overfitting                                                                                                                                                                      
                                                                                
  ---                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                              
  ## Paper Structure                                                                                                                                                                                                                          
                                                                                                                                                                                                                                              
  | Section | Content | Target length |                                                                                                                                                                                                       
  |---|---|---|                                                                                                                                                                                                                               
  | Abstract | RQs, sample summary, key matrix finding, policy punchline | 250w |                                                                                                                                                             
  | 1. Introduction | Bikesharing equity gap, why cross-national comparison is missing, paper contribution | 800w |                                                                                                                           
  | 2. Literature Review | Equity in urban transport, prior single-city bikesharing equity studies, the gap this paper fills | 1,200w |                                                                                                       
  | 3. Data & Methods | City selection, GBFS pipeline, WorldPop + census hybrid, coverage metric, EI construction, matrix, regression | 2,000w |                                                                                              
  | 5. Results — Equity | RQ2: Coverage Concentration Curves panel, distribution of EI scores | 700w |
  | 6. Results — Matrix & Predictors | RQ3: 2×2 scatter plot + archetype narrative; RQ4: regression tables | 900w |
  | 7. Discussion | Archetype drivers, policy levers per quadrant, data limitations, generalisability | 1,000w |                                                                                                                              
  | 8. Conclusion | Summary, open dataset invitation, future longitudinal follow-up | 400w |                    
                                                                                                                                                                                                                                              
  **Total target: ~7,850 words** (within *Cities* ~8,000w and *JTLU* ~9,000w limits)                                                                                                                                                          
                                                                                                                                                                                                                                              
  ### Key Figures                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              
  1. World map of study cities, coloured by archetype quadrant                                                                                                                                                                                
  2. Panel of Coverage Concentration Curves (8–12 representative cities)                                                                                                                                                                      
  3. 2×2 coverage–equity scatter matrix (signature figure)                                                                                                                                                                                    
  4. Forest plot of regression coefficients (M1 and M2 side by side)                                                                                                                                                                          
                                                                                                                                                                                                                                              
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
                                                          
  ## Out of Scope                                                                                                                                                                                                                             
                                                                                                                                                                                                                                              
  - Station availability / real-time occupancy (station_status feeds)                                                                                                                                                                         
  - Longitudinal tracking across multiple years (noted as future work)                                                                                                                                                                        
  - Dockless or hybrid systems                                                                                                                                                                                                                
  - Modal integration or trip data                                                                                                                                                                                                            
  - Individual-level travel behaviour                                                                                                                                                                                                         
                                                                                                                                                                                                                                              
  ---                                                                                                                                                                                                                                         
                                                                                
  ## Open Questions (to resolve during data collection)   
                                                                                                                                                                                                                                              
  1. Which specific national census datasets are accessible for the shortlisted cities?
  2. What threshold defines "built-up area" in GHSL for city boundary clipping?                                                                                                                                                               
  3. How to handle cities that span multiple GADM level-2 polygons (e.g., Greater London)?       