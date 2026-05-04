# NYC Rodent Inspection Dashboard

A data pipeline and interactive web dashboard that processes 16 years of NYC rodent inspection records and visualises patterns across boroughs, neighbourhoods, and seasons.

**Data:** [DOHMH Rodent Inspection Dataset](https://data.cityofnewyork.us/Health/Rodent-Inspection/p937-wjvj) — NYC Open Data  
**Coverage:** 2009 – 2025 · ~2.72 million records · 25 columns · ~1 GB CSV

---

## How it works

The project has two phases. First, raw CSV data is processed by a PySpark ETL and written to Parquet. Second, a pandas script reads that Parquet and produces a set of pre-aggregated JSON files. The web dashboard is fully static — it loads those JSON files directly in the browser and renders everything client-side. No backend is running at serve time.

```
Raw CSV (~1 GB)
     │
     ▼  pipeline/etl/process_rodent_data.py   (PySpark)
Partitioned Parquet
     │
     ▼  pipeline/generate_web_data.py          (pandas + pyarrow)
web/data/*.json  (~24 files)
     │
     ▼  web/index.html                         (static, browser only)
Dashboard
```

---

## Repository structure

```
├── pipeline/
│   ├── etl/
│   │   └── process_rodent_data.py   # Step 1 — PySpark ETL
│   ├── generate_web_data.py         # Step 2 — aggregation + JSON export
│   └── notebooks/
│       └── full_analysis.ipynb      # Exploratory analysis
│
├── web/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── data/                        # Output of Step 2 — loaded by the browser
│
├── data/
│   └── processed/
│       └── rodent_inspections.parquet/   # Output of Step 1
│
├── requirements.txt
└── .gitignore
```

---

## Step 1 — ETL (`pipeline/etl/process_rodent_data.py`)

Takes the raw CSV and produces a clean, partitioned Parquet dataset. Runs on PySpark 4.0 locally.

### Spark session configuration

The session is configured for local execution on a laptop:

| Config | Value |
|---|---|
| `spark.driver.memory` | 4 g |
| `spark.executor.memory` | 4 g |
| `spark.sql.shuffle.partitions` | 8 |
| `spark.local.dir` | `/Users/akashweb/spark-temp` |

`spark.local.dir` is where Spark spills temporary data during shuffles. Change this to a path on your machine before running.

### Schema enforcement

Rather than letting Spark infer the schema from the CSV (which is slow and unreliable on a 1 GB file), a fixed 25-field `StructType` is declared upfront:

| Field | Declared type |
|---|---|
| INSPECTION_TYPE | String |
| JOB_TICKET_OR_WORK_ORDER_ID | String |
| JOB_ID | String |
| JOB_PROGRESS | Integer |
| BBL | String |
| BORO_CODE | Integer |
| BLOCK | Integer |
| LOT | Integer |
| HOUSE_NUMBER | String |
| STREET_NAME | String |
| ZIP_CODE | Integer |
| X_COORD | Double |
| Y_COORD | Double |
| LATITUDE | Double |
| LONGITUDE | Double |
| BOROUGH | String |
| INSPECTION_DATE | String |
| RESULT | String |
| APPROVED_DATE | String |
| LOCATION | String |
| COMMUNITY BOARD | Integer |
| COUNCIL DISTRICT | Integer |
| CENSUS TRACT | String |
| BIN | Integer |
| NTA | String |

Before applying this schema, the ETL reads the file once with schema inference and compares the result against the declared schema. If they differ, a warning is logged but processing continues using the declared schema. This guards against upstream column changes in the NYC Open Data export without hard-failing the pipeline.

### Date parsing

`INSPECTION_DATE` and `APPROVED_DATE` are raw strings in the CSV. The ETL tries to parse them as timestamps using the format `MM/dd/yyyy hh:mm:ss a` (e.g. `06/15/2018 12:00:00 AM`).

After parsing, it counts what fraction of `inspection_ts` values came out null. If more than 80% are null, the data is using the shorter historical format `MM/dd/yyyy` (no time component), so it drops the initial timestamp columns and re-parses using that format instead. This fallback handles the format variation that exists between older and newer records in the DOHMH dataset.

### Cleaning and deduplication

After date parsing the ETL applies three operations in sequence:

1. **Drop unparseable dates** — rows where `inspection_ts` is still null after both format attempts are removed. These records have no usable timestamp and cannot be placed on a timeline.

2. **Deduplicate** — rows with the same `(JOB_TICKET_OR_WORK_ORDER_ID, inspection_ts)` pair are collapsed to one. The same job ticket can appear multiple times in the raw export.

3. **Add time columns** — `year` and `month` integer columns are extracted from `inspection_ts` and added to the output. These are used as partition keys and as filter columns downstream.

### Output

The cleaned DataFrame is written as Parquet partitioned by `year` and then `BOROUGH`:

```
data/processed/rodent_inspections.parquet/
  year=2009/
    BOROUGH=Bronx/
    BOROUGH=Brooklyn/
    ...
  year=2010/
    ...
```

This partition layout means that when `generate_web_data.py` reads the data, pyarrow can skip entire year or borough partitions during loading if only a subset is needed.

### Logging

Every run creates a timestamped log file at `logs/etl_YYYY-MM-DD_HH-MM-SS.log`. The same output goes to stdout. Logged events include schema comparison result, sample date parse output, row count after cleaning, distinct years found, and distinct boroughs found.

---

## Step 2 — Web data generation (`pipeline/generate_web_data.py`)

Reads the Parquet produced by Step 1 and runs 7 aggregation passes, writing each result as a JSON file into `web/data/`. No Spark — uses pandas and pyarrow.

### Loading and initial filtering

The full Parquet is loaded into a pandas DataFrame via pyarrow. Then:

- `year` and `month` columns have any remaining NaN values filled with `0` and cast to int.
- Rows outside 2009–2025 are dropped.
- Rows where `NTA` (Neighbourhood Tabulation Area) is null are filled with the string `"Unknown"` so they still appear in neighbourhood groupings rather than being silently excluded.

### Rat-positive classification

Four binary flag columns are added to every row:

| Column | Condition |
|---|---|
| `rat_positive` | `RESULT` is `"Rat Activity"` or `"Bait applied"` |
| `rat_activity` | `RESULT` is exactly `"Rat Activity"` |
| `bait_applied` | `RESULT` is exactly `"Bait applied"` |
| `passed` | `RESULT` is exactly `"Passed"` |

`rat_positive` is the primary indicator used across all charts. A `"Bait applied"` result is included as rat-positive because bait is only applied when active infestation is confirmed — it reflects the same underlying condition as a direct sighting.

### Aggregations

**`summary.json`** — single object with global totals across all years and boroughs: total inspection count, total rat-positive count, overall rat-positive rate %, rat activity count, bait applied count, passed count, and sorted lists of available years and boroughs. Used to populate KPI cards on first load.

**`by_year_borough.json`** — one record per (year, borough) pair containing total inspection count, rat-positive count, rat activity count, bait applied count, passed count, and rat-positive rate %. Powers the borough comparison chart and year-over-year KPI deltas.

**`by_year_month.json`** — one record per (year, month) pair, all boroughs combined, with total count, rat-positive count, rat activity count, and rat-positive rate %. Powers the historical trend chart and the seasonal pattern chart when no borough filter is active.

**`by_year_month_borough.json`** — one record per (year, month, borough) triple with total count, rat-positive count, and rat-positive rate %. Powers the seasonal pattern chart when a specific borough is selected, and the monthly activity matrix.

**`by_inspection_type.json`** — one record per `INSPECTION_TYPE` value sorted by total volume descending, with the same count breakdown and rat-positive rate. Powers the inspection type breakdown chart. The DOHMH runs five inspection types: Initial, Compliance, Baiting, Clean Up, and Stoppage — each has a different baseline rat-positive rate because they are triggered under different conditions.

**`neighborhoods.json`** — one record per (NTA, borough) pair, aggregated across all years, containing total count, rat-positive count, rat activity count, and rat-positive rate %. The top 60 by rat-positive count are kept. Powers the top neighbourhoods leaderboard.

**`heatmap_<year>.json`** — one file per year (2009–2025). Only rat-positive records with non-null latitude and longitude are included. Coordinates are binned into a `0.004°` grid (roughly 400 m cells at NYC latitudes). For each grid cell, the count of rat-positive inspections is summed. Intensity is then normalised to the range `[0.15, 1.0]` using the formula `(count / max_count) * 0.85 + 0.15`, clipped to `[0, 1]`. The minimum of `0.15` ensures that even a single hit in a cell is still visible on the map. Each file is a JSON array of `[lat, lon, intensity]` triples consumed directly by the Leaflet heatmap plugin.

---

## Web dashboard (`web/`)

A single-page static application. No framework. Loads all data from `web/data/` on startup.

**Runtime dependencies (loaded from CDN):**
- Leaflet 1.9.4 — interactive map
- leaflet.heat 0.2.0 — heatmap layer
- Chart.js 4.4.0 — all charts

### Filters

The filter bar at the top of the page controls all visualisations simultaneously:

- **Year slider** — scrubs from 2009 to 2025. All charts, the heatmap, and the KPI cards update instantly on change.
- **Play / Pause button** — animates year progression automatically. Keyboard `Space` toggles playback. `←` and `→` arrow keys step one year at a time.
- **Borough pills** — `All`, `Manhattan`, `Brooklyn`, `Bronx`, `Queens`, `Staten Island`. Selecting a specific borough filters every metric to that borough only.

### KPI cards

Four cards at the top: **Total Inspections**, **Rat Positive Rate**, **Active Rat Signs**, **Bait Applied**. Each card shows the value for the currently selected year and borough, a year-over-year delta (arrow + percentage change vs the previous year), and a sparkline showing the full 2009–2025 history for that metric.

### Charts and panels

| Panel | What it shows |
|---|---|
| Historical Trend | Rat-positive rate % per year 2009–2025 as a line chart, with a dashed linear projection line extending beyond 2025 |
| Rat Activity Heatmap | Leaflet map using the pre-gridded `heatmap_<year>.json` for the selected year. Borough centroid markers are clickable to apply the borough filter |
| Borough Comparison | Horizontal bar chart of rat-positive rate % per borough for the selected year. Clicking a bar applies the borough filter |
| Monthly Activity Matrix | Calendar-style grid with years on the y-axis and months on the x-axis. Each cell is coloured by rat-positive rate for that year/month. Clicking a cell jumps the year slider to that year |
| Seasonal Pattern | Line chart of monthly rat-positive % for the selected year and borough combination |
| Top Neighbourhoods | Ranked list of the top 15 NTA neighbourhoods by cumulative rat-positive count across all years |
| Inspection Type Breakdown | Bar chart of rat-positive rate % per inspection type (Initial, Compliance, Baiting, Clean Up, Stoppage) |
| Inspection Result Distribution | Stacked bar chart showing annual counts of all inspection outcomes side by side |

### Theme

A light/dark theme toggle is in the nav bar. The preference is saved to `localStorage` and restored on next visit. All charts, the map tile layer, and the heatmap gradient switch with the theme.

---

## Prerequisites

- **Python 3.13**
- **Java 11 or later** — required by PySpark. The ETL sets `JAVA_HOME` to `/opt/homebrew/opt/java/libexec/openjdk.jdk/Contents/Home` (macOS Homebrew). Update this path at the top of `pipeline/etl/process_rodent_data.py` if your Java is installed elsewhere.
- A modern web browser to open the dashboard.

---

## Setup

```bash
# Clone and enter the project
git clone https://github.com/akashchauhanweb/NYC-Rat-Infestation.git
cd NYC-Rat-Infestation

# Create a virtual environment using Python 3.13
python3.13 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install setuptools first — pkg_resources is not bundled in Python 3.12+ venvs
pip install setuptools==70.3.0

# Install all dependencies
pip install -r requirements.txt
```

---

## Running

### Step 1 — ETL

Download the CSV from [NYC Open Data](https://data.cityofnewyork.us/Health/Rodent-Inspection/p937-wjvj) (Export → CSV) and place it at `data/raw/Rodent_Inspection.csv`, then run from the project root:

```bash
python pipeline/etl/process_rodent_data.py \
  --input  data/raw/Rodent_Inspection.csv \
  --output data/processed/rodent_inspections.parquet
```

This will take several minutes on a local machine. Progress is printed to stdout and logged to `logs/etl_<timestamp>.log`. The output is a directory of Parquet part files at `data/processed/rodent_inspections.parquet/`.

If you need to tune memory for your machine, edit these values near the top of `process()` in `process_rodent_data.py`:

```python
.config("spark.driver.memory", "4g")      # increase if you have RAM to spare
.config("spark.executor.memory", "4g")
.config("spark.sql.shuffle.partitions", "8")
.config("spark.local.dir", "/your/path/spark-temp")  # must exist and have space
```

### Step 2 — Generate web data

```bash
python pipeline/generate_web_data.py
```

Reads `data/processed/rodent_inspections.parquet`, runs all 7 aggregations, and writes the results to `web/data/`. Takes around 30–60 seconds. You should see output like:

```
Reading parquet...
Loaded 2,650,000 rows
✓ summary.json
✓ by_year_borough.json
✓ by_year_month.json
✓ by_year_month_borough.json
✓ by_inspection_type.json
✓ neighborhoods.json
Generating heatmap grids...
  ✓ heatmap_2009.json  (1842 cells)
  ...
  ✓ heatmap_2025.json  (2103 cells)

All data files written to web/data/
```

Re-run this step whenever new data is downloaded and Step 1 is re-run.

### Serving the dashboard

The simplest option — open `web/index.html` directly in your browser:

```bash
open web/index.html        # macOS
start web/index.html       # Windows
```

If your browser blocks local JSON fetches (some do), serve it over HTTP instead:

```bash
cd web && python -m http.server 8000
# open http://localhost:8000
```

To deploy publicly, upload the entire `web/` directory to any static host (GitHub Pages, Netlify, Vercel, S3). No server-side runtime is needed.
