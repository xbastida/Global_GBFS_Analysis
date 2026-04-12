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
