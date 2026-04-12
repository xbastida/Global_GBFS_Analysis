# Station Map Plot — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Jupyter notebook that downloads the Mobility Database catalog, lets the user pick a docked bikesharing system from a widget, fetches its GBFS station data, and saves a matplotlib scatter plot sized by station capacity.

**Architecture:** Single notebook `notebooks/station_map.ipynb` with five sequential cells — imports, catalog download (cached), filter + selection widget, GBFS fetch, plot + save. Each cell has one responsibility and shares state through the notebook kernel.

**Tech Stack:** Python 3.11+, uv, pandas, requests, matplotlib, jupyterlab, ipywidgets

---

### Task 1: Project setup

**Files:**
- Create: `pyproject.toml`
- Create: `.gitignore`

- [ ] **Step 1: Create `pyproject.toml`**

```toml
[project]
name = "gbfs-comparation"
version = "0.1.0"
description = "Worldwide docked bikesharing analysis"
requires-python = ">=3.11"
dependencies = [
    "pandas>=2.0",
    "requests>=2.31",
    "matplotlib>=3.8",
    "jupyterlab>=4.0",
    "ipywidgets>=8.0",
]
```

- [ ] **Step 2: Create `.gitignore`**

```
data/
output/
.venv/
__pycache__/
*.pyc
.ipynb_checkpoints/
```

- [ ] **Step 3: Install dependencies**

```bash
uv sync
```

Expected: `.venv/` created, all packages installed, no errors.

- [ ] **Step 4: Verify JupyterLab launches**

```bash
uv run jupyter lab --no-browser
```

Expected: prints a URL like `http://127.0.0.1:8888/lab?token=...`. Open it in a browser and confirm JupyterLab loads. Ctrl+C to stop.

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml .gitignore
git commit -m "feat: project setup with uv and jupyterlab"
```

---

### Task 2: Notebook skeleton + catalog download cell

**Files:**
- Create: `notebooks/station_map.ipynb` (via JupyterLab UI)

- [ ] **Step 1: Create the notebook**

In JupyterLab, create the `notebooks/` folder if it doesn't exist. Click `+` → `Python 3 (ipykernel)`. Save as `station_map.ipynb` inside `notebooks/`.

- [ ] **Step 2: Add Cell 1 — Imports**

Paste into the first cell and run (Shift+Enter):

```python
import requests
import pandas as pd
import matplotlib.pyplot as plt
import ipywidgets as widgets
from pathlib import Path
from IPython.display import display
```

Expected: no output, no errors.

- [ ] **Step 3: Add Cell 2 — Catalog download (cached)**

Add a new cell and paste:

```python
DATA_DIR = Path("../data")
OUTPUT_DIR = Path("../output")
DATA_DIR.mkdir(exist_ok=True)
OUTPUT_DIR.mkdir(exist_ok=True)

CATALOG_PATH = DATA_DIR / "sources.csv"
CATALOG_URL = "https://storage.googleapis.com/mdb-latest/sources.csv"

if CATALOG_PATH.exists():
    print(f"Using cached catalog: {CATALOG_PATH}")
else:
    print("Downloading Mobility Database catalog...")
    response = requests.get(CATALOG_URL, timeout=60)
    response.raise_for_status()
    CATALOG_PATH.write_bytes(response.content)
    print(f"Downloaded and cached to {CATALOG_PATH}")

df = pd.read_csv(CATALOG_PATH, low_memory=False)
print(f"Loaded {len(df):,} records")
print(f"Columns: {list(df.columns)}")
```

Run the cell. Expected output:

```
Downloading Mobility Database catalog...
Downloaded and cached to ../data/sources.csv
Loaded X,XXX records
Columns: ['mdb_source_id', 'data_type', 'status', ...]
```

- [ ] **Step 4: Identify the docked filter column**

From the printed column list, find a column that identifies docked/station-based systems. Common candidates: `entity_type`, `features`, `vehicle_types`. Print the unique values of any promising column:

```python
# run this in a scratch cell — delete after
print(df[df["data_type"] == "gbfs"]["<candidate_column>"].unique())
```

Write down the column name and the value that corresponds to docked systems — you will need them in Task 3.

- [ ] **Step 5: Commit**

```bash
git add notebooks/station_map.ipynb
git commit -m "feat: notebook with catalog download cell"
```

---

### Task 3: Filter to docked systems and show selection widget

**Files:**
- Modify: `notebooks/station_map.ipynb`

- [ ] **Step 1: Add Cell 3 — Filter and widget**

Add a new cell. Fill in `DOCKED_COLUMN` and `DOCKED_VALUE` with the values discovered in Task 2 Step 4:

```python
# Update these two constants based on what you found in the CSV
DOCKED_COLUMN = "entity_type"    # column that marks docked systems
DOCKED_VALUE = "gbfs_feed"       # value in that column for docked systems

gbfs_active = df[(df["data_type"] == "gbfs") & (df["status"] == "active")].copy()

if DOCKED_COLUMN not in gbfs_active.columns:
    raise ValueError(
        f"Column '{DOCKED_COLUMN}' not found.\n"
        f"Available columns: {list(gbfs_active.columns)}\n"
        "Update DOCKED_COLUMN and DOCKED_VALUE above."
    )

docked = gbfs_active[gbfs_active[DOCKED_COLUMN] == DOCKED_VALUE].copy()
print(f"Found {len(docked)} active docked bikesharing systems")


def make_label(row):
    provider = str(row.get("provider", "Unknown"))
    municipality = str(row.get("location.municipality", ""))
    country = str(row.get("location.country_code", ""))
    parts = [p for p in [provider, municipality, country] if p and p != "nan"]
    return " — ".join(parts)


options = [(make_label(row), idx) for idx, row in docked.iterrows()]

system_selector = widgets.Select(
    options=options,
    description="System:",
    layout=widgets.Layout(width="700px", height="300px"),
    style={"description_width": "initial"},
)

display(system_selector)
```

- [ ] **Step 2: Run Cell 3**

Expected: prints the count of docked systems, then displays a scrollable list widget. If you get a `ValueError`, update `DOCKED_COLUMN` / `DOCKED_VALUE` and re-run.

- [ ] **Step 3: Commit**

```bash
git add notebooks/station_map.ipynb
git commit -m "feat: filter and system selection widget cell"
```

---

### Task 4: Fetch station data from selected GBFS feed

**Files:**
- Modify: `notebooks/station_map.ipynb`

- [ ] **Step 1: Add Cell 4 — Fetch station data**

Add a new cell:

```python
selected_row = docked.loc[system_selector.value]
system_label = make_label(selected_row)
print(f"Selected: {system_label}")

auto_discovery_url = selected_row.get("urls.auto_discovery")
if not auto_discovery_url or str(auto_discovery_url) == "nan":
    raise ValueError(f"No auto-discovery URL for '{system_label}'")

print(f"Fetching auto-discovery: {auto_discovery_url}")
resp = requests.get(str(auto_discovery_url), timeout=15)
resp.raise_for_status()
discovery = resp.json()

# Resolve station_information URL — handles GBFS v1/v2 (language-keyed)
# and GBFS v3 (flat feeds list)
data_section = discovery.get("data", {})
station_info_url = None

if "feeds" in data_section:
    # GBFS v3 structure: data.feeds is a direct list
    for feed in data_section["feeds"]:
        if feed.get("name") == "station_information":
            station_info_url = feed["url"]
            break
else:
    # GBFS v1/v2 structure: data.<lang>.feeds
    for lang_key in ["en"] + [k for k in data_section if k != "en"]:
        feeds = data_section.get(lang_key, {}).get("feeds", [])
        for feed in feeds:
            if feed.get("name") == "station_information":
                station_info_url = feed["url"]
                break
        if station_info_url:
            break

if not station_info_url:
    raise ValueError(f"No station_information feed in auto-discovery for '{system_label}'")

print(f"Fetching station information: {station_info_url}")
resp = requests.get(station_info_url, timeout=15)
resp.raise_for_status()
station_data = resp.json()

stations = station_data["data"]["stations"]
if not stations:
    raise ValueError(f"No stations returned for '{system_label}'")

print(f"Loaded {len(stations)} stations")
print(f"Sample keys: {list(stations[0].keys())}")
```

- [ ] **Step 2: Select a system in the widget (Cell 3) and run Cell 4**

Pick any system from the widget. Expected output:

```
Selected: Bicing — Barcelona, ES
Fetching auto-discovery: https://...
Fetching station information: https://...
Loaded 519 stations
Sample keys: ['station_id', 'name', 'lat', 'lon', 'capacity', ...]
```

If a fetch fails with a timeout or HTTP error, pick a different system and re-run.

- [ ] **Step 3: Commit**

```bash
git add notebooks/station_map.ipynb
git commit -m "feat: GBFS station data fetch cell"
```

---

### Task 5: Plot stations and save PNG

**Files:**
- Modify: `notebooks/station_map.ipynb`

- [ ] **Step 1: Add Cell 5 — Plot and save**

Add a new cell:

```python
lats = [s["lat"] for s in stations]
lons = [s["lon"] for s in stations]
capacities = [s.get("capacity") or 10 for s in stations]

fig, ax = plt.subplots(figsize=(10, 8))

scatter = ax.scatter(
    lons, lats,
    s=[c * 5 for c in capacities],
    c=capacities,
    cmap="viridis",
    alpha=0.7,
    edgecolors="black",
    linewidths=0.4,
)

plt.colorbar(scatter, ax=ax, label="Station Capacity (docks)")

provider = str(selected_row.get("provider", "unknown"))
municipality = str(selected_row.get("location.municipality", ""))
country = str(selected_row.get("location.country_code", ""))
title_parts = [p for p in [provider, municipality, country] if p and p != "nan"]
ax.set_title(" — ".join(title_parts), fontsize=14, pad=12)
ax.set_xlabel("Longitude")
ax.set_ylabel("Latitude")

slug = f"{provider}_{municipality}".lower().replace(" ", "_").replace("/", "_")
output_path = OUTPUT_DIR / f"{slug}_stations.png"

plt.tight_layout()
plt.savefig(output_path, dpi=150, bbox_inches="tight")
plt.close()

print(f"Saved to {output_path}")
```

- [ ] **Step 2: Run Cell 5**

Expected output:

```
Saved to ../output/bicing_barcelona_stations.png
```

Open the PNG file and verify: stations are plotted as dots over a lat/lon grid, dot sizes vary with capacity, a colorbar is present, and the title matches the selected system.

- [ ] **Step 3: Commit**

```bash
git add notebooks/station_map.ipynb
git commit -m "feat: plot and save cell — notebook complete"
```

---

### Task 6: End-to-end verification

- [ ] **Step 1: Restart kernel and run all cells**

In JupyterLab: Kernel → Restart Kernel and Run All Cells.

Expected: all five cells run without errors, PNG saved to `output/`.

- [ ] **Step 2: Verify cache is used on second run**

Restart kernel and run all cells again.

Expected: Cell 2 prints `"Using cached catalog: ../data/sources.csv"` (not "Downloading").

- [ ] **Step 3: Final commit**

```bash
git add notebooks/station_map.ipynb
git commit -m "chore: verified end-to-end, notebook complete"
```
