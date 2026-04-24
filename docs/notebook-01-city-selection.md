# Notebook 01 — City Selection: Detailed Walkthrough

This document explains every design decision, data assumption, and line of logic in
`notebooks/01_city_selection.ipynb`. It is intended for collaborators who want to
understand or modify the notebook, and for the authors themselves as a reference
during peer review.

---

## Purpose

The notebook answers the question: *which cities should be in our study?*

It downloads the Mobility Database catalog, filters it down to systems that meet the
study's inclusion criteria, presents the shortlist interactively so the researcher can
make the final selection, and exports the result to `data/cities.csv`. Every subsequent
notebook in the pipeline reads that file as its starting point.

---

## Run Order and Pre-conditions

Run the notebook **from the repo root directory** — all file paths are relative to
`Path.cwd()`. In JupyterLab, open a terminal, `cd` to the repo root, then launch
`jupyter lab`.

Cells must be executed **top-to-bottom in sequence**. Cell 6 (export) depends on the
`city_selector` widget defined in Cell 5, which in turn depends on the `candidates`
DataFrame built in Cell 4. Running cells out of order will produce `NameError`.

The only interactive step is Cell 5: you must make your selection in the widget before
running Cell 6.

---

## Cell-by-Cell Explanation

### Cell 1 — Imports and helper functions

```python
import json, re
from pathlib import Path
import requests
import pandas as pd
import ipywidgets as widgets
from IPython.display import display
```

Standard library and third-party imports. `re` is needed for slug sanitisation later.
`ipywidgets` provides the interactive multi-select widget in Cell 5.
`json` is imported for possible downstream use (Phase 2 GBFS parsing).

Two small helper functions are defined here so they are available to all subsequent
cells without creating a hidden dependency on any specific cell:

#### `_pick_col(df, *candidates)`

```python
def _pick_col(df, *candidates):
    for c in candidates:
        if c in df.columns:
            return c
    return None
```

The Mobility Database CSV schema is not guaranteed to be stable across versions. Column
names like `location.municipality` vs `municipality` vs `city` all appear in different
catalog exports. `_pick_col` tries a prioritised list of candidates and returns the
first one that actually exists in the DataFrame, or `None` if none do. This lets the
notebook adapt to schema drift without crashing.

#### `_get(row, col, default="?")`

```python
def _get(row, col, default="?"):
    if col is None:
        return default
    val = row.get(col) if hasattr(row, 'get') else row[col]
    return str(val) if pd.notna(val) else default
```

A safe row accessor. It handles two failure modes: `col` is `None` (no matching column
was found by `_pick_col`) and the value itself is NaN (missing data). In both cases it
returns a visible placeholder `"?"` rather than crashing or silently producing `nan` in
the widget labels or the output CSV.

---

### Cell 2 — Catalog download (cached)

```python
catalog_url = "https://storage.googleapis.com/mdb-latest/sources.csv"
repo_root = Path.cwd()
data_dir = repo_root / "data"
cache_path = data_dir / "sources.csv"
```

`repo_root` is anchored to the current working directory at kernel startup. All
subsequent cells that need to write files reference `data_dir` (defined here) rather
than constructing `Path("data")` independently. This ensures every cell uses the same
anchor, even if the kernel's working directory changes mid-session.

#### Caching logic

```python
if cache_path.exists():
    sources = pd.read_csv(cache_path)
    print("Loaded from cache: data/sources.csv")
else:
    data_dir.mkdir(parents=True, exist_ok=True)
    response = requests.get(catalog_url, timeout=30)
    ...
```

On first run the catalog is downloaded and saved to disk. On subsequent runs it is
loaded from the local copy. This has two benefits:

1. The pipeline can be re-run without internet access once the catalog is cached.
2. It ensures the same catalog snapshot is used throughout a research session, even
   if the remote file is updated mid-day.

To force a fresh download, delete `data/sources.csv` before running.

#### Safety checks on the download

```python
response.raise_for_status()

content_type = response.headers.get('Content-Type', '')
if 'text' not in content_type:
    raise ValueError(f"Expected text content, got {content_type}. ...")
```

`raise_for_status()` catches HTTP errors (4xx, 5xx). The content-type check catches the
case where the URL returns an HTML error page (e.g., a Google Cloud Storage permission
error) rather than the CSV. Without this check, the notebook would silently cache the
HTML and all subsequent `pd.read_csv` calls would produce garbage.

The `requests.RequestException` wrapper re-raises network failures with the URL
included, so error messages identify which resource failed rather than showing a bare
socket error.

`timeout=30` prevents the cell from hanging indefinitely if the remote server is slow
or unreachable.

---

### Cell 3 — Filter to active docked GBFS systems

#### Step 1: Active GBFS filter

```python
active_gbfs = sources[
    (sources["data_type"] == "gbfs") & (sources["status"] == "active")
].copy()
```

The Mobility Database catalog contains many feed types (GTFS, GBFS, NeTEx, etc.) and
many statuses (active, inactive, deprecated). We need only active GBFS feeds.

`.copy()` is called immediately to avoid pandas' `SettingWithCopyWarning` on all
subsequent mutations. This is a good-practice pattern throughout the notebook.

#### Step 2: Print available columns

```python
print("Available columns:")
print(list(active_gbfs.columns))
```

Printed at runtime so the researcher can see what columns are actually present. The
Mobility Database schema evolves; this output is the ground truth for a given catalog
version.

#### Step 3: Dynamic detection of the docked-system column

```python
if "entity_type" in active_gbfs.columns:
    col = "entity_type"
    mask = active_gbfs[col].astype(str).str.contains("station|docked", case=False, na=False)
elif "features" in active_gbfs.columns:
    col = "features"
    mask = active_gbfs[col].astype(str).str.contains("station_based", case=False, na=False)
else:
    raise ValueError(
        f"Cannot filter to docked systems: no known column found. "
        f"Available columns: {list(active_gbfs.columns)}"
    )
```

The study needs only **docked** (station-based) systems — dockless systems (e.g., free-
floating bikes and scooters) do not have `station_information` feeds and cannot be
analysed with this method.

The Mobility Database has used at least two different ways to encode this:
- `entity_type` column with values like `"mds_provider"`, `"gbfs_station_based"`, etc.
- `features` column as a JSON list or free-text field containing `"station_based"`

The code tries `entity_type` first, then `features`. The search pattern `"station|docked"`
(case-insensitive) is intentionally broad — it catches both `"station"` and `"docked"` in
case the catalog uses either term. If neither column exists, it raises with a clear error
and prints all available columns so the researcher knows exactly what to look for.

A debug print shows the actual values found in the detected column:

```python
print(f"Sample '{col}' values: {active_gbfs[col].dropna().unique()[:10]}")
```

This is essential for validating that the filter is picking up the right rows. If the
column exists but contains unexpected values, the researcher will see it here before
the count misleads them.

---

### Cell 4 — Apply selection criteria and assign region

#### Step 1: Derive `launch_year`

```python
DATE_CANDIDATES = ["launch_date", "created_at", "updated_at"]
date_col = next((c for c in DATE_CANDIDATES if c in docked.columns), None)
```

System age is a selection criterion (≥ 2 years old), so we need a launch year. The
catalog may provide this under different column names depending on the version. The code
tries a priority list. If none of the candidates exist, `date_col` is `None` and all
systems get `launch_year = None` with a printed warning.

```python
CURRENT_YEAR = pd.Timestamp.now().year
MIN_YEARS_OLD = 2
MAX_LAUNCH_YEAR = CURRENT_YEAR - MIN_YEARS_OLD
```

The age threshold is computed **dynamically** from today's date rather than a hardcoded
year. This means the notebook remains correct if run in 2027 or 2028 without
modification. `MAX_LAUNCH_YEAR` is printed so the researcher always knows what cutoff
is being applied.

```python
docked["launch_year"] = pd.to_datetime(docked[date_col], errors="coerce").dt.year
unparseable = docked["launch_year"].isna().sum()
if unparseable > 0:
    print(f"WARNING: {unparseable} rows had unparseable dates ...")
```

`errors="coerce"` converts unparseable values to NaT (Not a Time) rather than crashing.
The warning count tells the researcher how many systems have unusable date data, so they
can decide whether to investigate or accept the gap.

#### Step 2: `age_ok` flag

```python
docked["age_ok"] = docked["launch_year"].apply(
    lambda y: True if pd.isna(y) else (y <= MAX_LAUNCH_YEAR)
)
```

Systems with a missing launch year are given `age_ok = True` (pass-through) rather
than being excluded. The reasoning: we don't know when they launched, so it would be
wrong to exclude them for missing data. The researcher should verify age manually for
these rows during Phase 2 data collection.

#### Steps 3–4: WorldPop and sociodemographic placeholder flags

```python
docked["worldpop_available"] = True   # TODO: verify per city during Phase 2
docked["geodemo_available"] = True    # TODO: verify per city during Phase 2
```

These are the other two selection criteria (WorldPop 100m raster available; at least
one sociodemographic source available). Both require actually checking per-city data
availability, which cannot be automated in this notebook. They are set to `True` for
all rows so the filter in the next step passes everyone through at this stage. The
TODO comments signal clearly that these must be updated during Phase 2.

The filter `docked[docked["age_ok"] & docked["worldpop_available"] & docked["geodemo_available"]]`
is structured this way so that switching a flag to `False` for specific rows in Phase 2
automatically excludes those rows from the candidate list.

#### Step 5: Region assignment

```python
NORTH_AMERICA = {"US", "CA"}        # MX assigned to Latin America
EUROPE = { "GB", "FR", ... }
LATIN_AMERICA = { "BR", "AR", ..., "MX" }
# everything else → "Asia/Pacific/Africa"
```

Mexico (`MX`) is assigned to Latin America rather than North America. This is a deliberate
choice for this study: the bikesharing systems in Mexico (primarily Mexico City's Ecobici)
are more comparable in policy context to Latin American systems than to US/Canadian ones.
Having `MX` only in one set prevents ambiguity.

The catch-all for all unrecognised country codes is "Asia/Pacific/Africa". This is a
coarse lumping, but the study does not have enough representation in those regions to
justify finer splits in the stratification check.

#### Step 7: Stratification warning

```python
ALL_REGIONS = {"North America", "Europe", "Latin America", "Asia/Pacific/Africa"}
missing_regions = ALL_REGIONS - represented
if missing_regions:
    print(f"WARNING: The following regions have 0 candidates: {sorted(missing_regions)}")
```

The study design requires ≥4 world regions. If the filter leaves any region empty, this
warning fires. It does not stop execution — the researcher decides whether to relax a
criterion or accept the gap.

---

### Cell 5 — Interactive curation widget

```python
provider_col = _pick_col(candidates, "provider", "operator", "name")
municipality_col = _pick_col(candidates, "location.municipality", "municipality", "city")
country_col = _pick_col(candidates, "location.country_code", "country_code", "country")
```

Column names for the display labels are resolved dynamically using `_pick_col`. The
print statement below confirms which columns were actually found:

```python
print(f"Using columns — provider: {provider_col!r}, municipality: {municipality_col!r}, country: {country_col!r}")
```

Each candidate is rendered as `"{row_index}: {provider} — {municipality}, {country}"`.
The **row index is the integer pandas index of the row in `candidates`**, not a
sequential counter. This is critical: Cell 6 parses the row index back out of the label
string to recover which rows were selected.

```python
city_selector = widgets.SelectMultiple(
    options=labels,
    rows=min(30, len(candidates)),
    description="Cities:",
    layout=widgets.Layout(width="80%", height="400px"),
)
```

`SelectMultiple` allows holding Ctrl (Windows/Linux) or Cmd (macOS) to select multiple
non-contiguous entries. The `rows` parameter caps at 30 visible rows to avoid an
oversized widget; the widget is still scrollable for longer lists.

**Important:** the `city_selector` variable must remain live when Cell 6 runs.
Re-running Cell 5 resets the selection. Do not re-run Cell 5 after making your
selection unless you intend to start over.

---

### Cell 6 — Export `data/cities.csv`

#### Empty selection guard

```python
if not city_selector.value:
    print("WARNING: No cities selected. ...")
```

`city_selector.value` is an empty tuple if no selection has been made. The guard
prevents an empty or corrupt CSV from being written accidentally.

#### Row index parsing

```python
selected_indices = [int(label.split(":", 1)[0]) for label in city_selector.value]
final_cities = candidates.loc[selected_indices].copy()
```

`split(":", 1)` splits on the first colon only. The `1` is important: without it,
`"42: Vélo'v — Lyon, FR".split(":")` would produce `["42", " Vélo'v — Lyon, FR"]`
when there are no extra colons, but a provider name containing a colon (e.g.,
`"Citi: Bike"`) would produce `["42", " Citi", " Bike — ..."]`, and `[0]` would still
give `"42"`. With `split(":", 1)`, only the first colon is a separator regardless of
what follows.

#### Selection count warning

```python
if not (25 <= selected_count <= 35):
    print(f"WARNING: You selected {selected_count} cities. Target range for the paper is 25–35.")
```

The study design calls for 25–35 cities — enough for regression analysis but small
enough for careful per-city data curation. This warning reminds the researcher of the
target without hard-blocking them (they may have a valid reason to deviate).

#### Slug generation

```python
def _make_slug(row):
    prov = _get(row, provider_col).lower().replace(" ", "_")
    muni = _get(row, municipality_col).lower().replace(" ", "_")
    slug = f"{prov}_{muni}"
    slug = re.sub(r'[^a-z0-9_]', '_', slug)
    return slug
```

`city_slug` is used as a unique identifier for each city throughout the pipeline — it
becomes the name of subdirectories under `data/gbfs/`, `data/worldpop/`, etc. and
appears in figure labels. The slug must be:

- **Lowercase** — avoid case-sensitivity issues on case-insensitive filesystems (macOS).
- **ASCII-safe** — accented characters (é, ö, ü) and special characters (apostrophes,
  hyphens, parentheses) in provider or city names would create inconsistent identifiers.
  `re.sub(r'[^a-z0-9_]', '_', slug)` replaces everything that isn't a letter, digit,
  or underscore with `_`. For example, `"vélo'v_lyon"` becomes `"v_lo_v_lyon"` and
  `"citi_bike_(nyc)"` becomes `"citi_bike__nyc_"`. These are not pretty but they are
  safe and consistent.

For the final paper the researcher should review the slugs and manually rename any
that look unclear.

#### Output columns

| Column | Source | Notes |
|---|---|---|
| `city_slug` | Generated | Lowercase ASCII identifier; review before Phase 2 |
| `system_name` | Catalog provider column | Same as `provider` |
| `provider` | Catalog provider column | Same as `system_name` |
| `municipality` | Catalog municipality column | As-is from catalog |
| `country` | Catalog country column | ISO code or name depending on catalog version |
| `region` | Computed in Cell 4 | North America / Europe / Latin America / Asia-Pacific-Africa |
| `operator_type` | `'unknown'` | **Must be filled manually** before Phase 2 |
| `launch_year` | Parsed from catalog date column | May be `NaN` for some rows |
| `auto_discovery_url` | Catalog auto-discovery column | Used by Phase 2 to fetch GBFS feeds |

#### `operator_type` — manual step required

```python
"operator_type": "unknown",
# TODO: Fill in manually from system websites before running Phase 2
#       (values: 'public_agency', 'public_private', 'private')
```

Operator type (public agency / public-private partnership / private operator) is a
predictor variable in Regression Model M2. It cannot be derived automatically from the
catalog — it requires checking each system's website and/or academic literature. After
exporting `data/cities.csv`, open it in a spreadsheet editor and fill in
`operator_type` for each city before running `02_data_collection.ipynb`.

#### Auto-discovery URL column detection

```python
autodiscovery_col = _pick_col(
    final_cities,
    "urls.auto_discovery", "urls.autodiscovery", "auto_discovery_url", "feed_url",
)
```

The Mobility Database uses `urls.auto_discovery` (with underscore) in recent exports.
Older exports may use `urls.autodiscovery` (no underscore) or `auto_discovery_url`.
The priority list tries the correct spelling first, then falls back to alternatives.
This URL is the entry point for all GBFS data fetching in Phase 2.

#### Path anchor

```python
data_dir.mkdir(exist_ok=True)
out_path = data_dir / "cities.csv"
output.to_csv(out_path, index=False)
```

`data_dir` was defined in Cell 2 as `repo_root / "data"`. Using it here (rather than
constructing a new `Path("data")`) ensures both cells reference the same absolute path,
even if the kernel working directory changes between cells.

---

## Output File: `data/cities.csv`

The file is gitignored (`data/` is in `.gitignore`). To share the city list with
collaborators, export it separately or commit it explicitly.

**Before running Phase 2**, the researcher must:

1. Open `data/cities.csv` in a spreadsheet editor.
2. Fill in `operator_type` for each city (`'public_agency'`, `'public_private'`,
   or `'private'`).
3. Review `city_slug` values and rename any that are unclear.
4. Check for any rows where `launch_year` is blank and fill them in if possible.
5. Set `worldpop_available` and `geodemo_available` to `False` for any city where
   those data sources are known to be unavailable (leaving `True` means Phase 2
   will attempt to download data for that city).

---

## Data Source: Mobility Database Catalog

- **URL:** `https://storage.googleapis.com/mdb-latest/sources.csv`
- **Maintainer:** MobilityData (mobilitydata.org)
- **Update frequency:** Approximately weekly
- **License:** CC BY 4.0

The catalog lists all transit and mobility data feeds known to MobilityData, including
GBFS feeds for bikesharing systems worldwide. Relevant columns for this pipeline:

| Column | Description |
|---|---|
| `data_type` | Feed type: `gbfs`, `gtfs`, `gtfs_rt`, etc. |
| `status` | `active`, `inactive`, `deprecated` |
| `entity_type` or `features` | Indicates station-based vs dockless (schema-dependent) |
| `urls.auto_discovery` | GBFS auto-discovery URL — the entry point for fetching feed data |
| `location.municipality` | City name |
| `location.country_code` | ISO 3166-1 alpha-2 country code |
| `provider` | Operator / system name |
| `created_at` | Approximate system launch date (used as proxy for system age) |

---

## Troubleshooting

**`ValueError: Cannot filter to docked systems`**  
The catalog schema has changed and neither `entity_type` nor `features` exists. Run
Cell 3 up to the column-print line and inspect the output to find the new column name,
then update the detection logic.

**Widget shows no options**  
The `candidates` DataFrame is empty after filtering. Check the Cell 3 and Cell 4
output — either no docked systems are active, or the age filter is too strict. The
Cell 4 count print will show where the funnel narrows.

**Cell 6 gives `NameError: city_selector`**  
Cell 5 was not run in the current kernel session. Run all cells from Cell 1 downward.

**`auto_discovery_url` column is all `None` in the output CSV**  
None of the candidate column names (`urls.auto_discovery`, etc.) matched the catalog.
Print `list(final_cities.columns)` and find the correct column name, then add it as the
first candidate in the `_pick_col` call in Cell 6.

**Slugs contain many underscores (e.g., `v_lo_v_lyon`)**  
This is expected for provider names with accented characters. Edit `data/cities.csv`
manually after export to give each city a clean slug before running Phase 2.
