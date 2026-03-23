# CLAUDE.md — ParcelAnalysis Project Guide

This file provides AI assistants with the essential context needed to work effectively in this repository.

---

## Project Overview

**ParcelAnalysis** is an academic/research GIS project that builds a parcel-level technology suitability framework for replacing Hawaii's cesspools with compliant onsite wastewater systems. The core deliverable is the **Master Parcel Attribute Table (MPAT)** — a ~88,000-row spatial dataset covering all cesspool-containing parcels across the four Hawaii counties, enriched with ~60–65 attributes used to power **The Matrix** (a technology decision framework).

**Regulatory basis**: [HAR 11-62](reference/) (Hawaii Administrative Rules on wastewater systems)
**Primary GIS platform**: ArcGIS Pro with ArcPy
**Coordinate system**: EPSG:26904 (UTM Zone 4N, NAD83 HARN) — used consistently across all spatial data

---

## Repository Layout

```
ParcelAnalysis/
├── scripts/                        # All Python scripts and notebooks
│   ├── 00_setup/                   # Project folder initialization
│   ├── 01_Data_Preparation/        # Standardization & field validation
│   ├── 02_Geospatial_Analysis/     # Soil/HAR classification
│   ├── 03_Data_Validation/         # QA/QC procedures
│   ├── 04_Data_Assembly_Processing/# MPAT assembly
│   ├── 05_Results_Refinement/      # Output polishing
│   ├── 06_Documentation/           # Doc generation
│   ├── 99_Utilities/               # Shared helper modules
│   ├── arcpy_utilities/            # ArcGIS-specific helpers
│   ├── cesspool_analysis/          # Cesspool-scoped analysis
│   ├── configs/                    # Path resolution (paths_config.py)
│   ├── data_processing/            # Parsing & cleaning
│   ├── data_standardization/       # Reprojection utilities
│   ├── exploration/                # Exploratory notebooks
│   ├── mpat_development/           # MPAT dev workflow
│   └── utilities/                  # General-purpose helpers
├── Matrix/                         # Technology decision matrix docs
├── data/                           # Data (mostly .gitignored — see below)
├── Academic_Paper/                 # Research paper drafts
├── notes_readme/                   # Strategy docs and workflow notes
├── validation/                     # QA/QC documentation
├── reference/                      # HAR 11-62 regulatory text
├── configs/                        # Path config templates
├── GpMessages/                     # ArcGIS GP tool logs
├── RasterFunctionTemplates/        # ArcGIS raster analysis templates
├── ImportLog/                      # Data import records
├── .backups/                       # Automated backup storage
├── Master_Parcel_Attribute_Table.ipynb  # Main orchestration notebook
├── TestToolbox.pyt                 # ArcGIS Python toolbox
├── ParcelAnalysis.atbx             # ArcGIS toolbox
├── README.md                       # Project overview
├── ROADMAP.md                      # 8-phase implementation timeline
├── IMPLEMENTATION_SUMMARY.md       # Current status snapshot
└── COMPREHENSIVE_PROJECT_SURVEY.md # Detailed project state
```

### What is NOT in git (protected by .gitignore)

- All data files: `data/00_raw/`, `data/01_interim/`, `data/02_processed/`
- Output files: `outputs/`
- Geodatabases: `ParcelAnalysis.gdb/`
- ArcGIS project: `ParcelAnalysis.aprx`
- Personal config: `configs/paths.yaml` (use `configs/paths.example.yaml` as template)

---

## Key Source Files

### Utility Modules (always relevant)

| File | Purpose |
|------|---------|
| `scripts/99_Utilities/99a_Common_Functions.py` | Layer validation, field management, backup utilities, CSV export |
| `scripts/99_Utilities/99b_HAR_11_62_Standards.py` | HAR regulatory constants and all compliance/classification functions |
| `scripts/configs/paths_config.py` | Loads `configs/paths.yaml` and resolves all project paths |

### Core Analysis Scripts

| File | Purpose |
|------|---------|
| `scripts/01_Data_Preparation/` | Standardize raw data, reproject, validate fields |
| `scripts/02_Geospatial_Analysis/` | Soil HAR classification (slope/percolation/drainage) |
| `scripts/data_standardization/reproject_all_data.py` | Reproject all layers to EPSG:26904 |
| `scripts/01_Data_Preparation/01b_Wells_Distance_Join.py` | Join well setback distances to TMK foundation |
| `scripts/cesspool_analysis/hawaii_cesspool_analysis.py` | Full cesspool analysis workflow |
| `scripts/00_setup/create_folder_structure.py` | Initialize project folder tree |

### Key Notebooks

| Notebook | Purpose |
|----------|---------|
| `Master_Parcel_Attribute_Table.ipynb` | Main MPAT orchestration (~6,246 lines) |
| `scripts/01_Data_Preparation/01a_TMK_Foundation_Setup.ipynb` | TMK foundation creation |
| `scripts/01_Data_Preparation/01b_Wells_Distance_Join.ipynb` | Wells distance integration |
| `scripts/02_Geospatial_Analysis/02a_Soil_HAR_Classification.ipynb` | Soil infiltration classification |
| `scripts/04_Data_Assembly_Processing/04a_Master_Table_Assembly.ipynb` | Final MPAT assembly |
| `scripts/exploration/` | Exploratory data analysis notebooks |

---

## Technology Stack

- **Python 3.x** with ArcPy (must run inside ArcGIS Pro environment)
- **ArcGIS Pro** — primary GIS platform; many scripts use `arcpy.mp.ArcGISProject("CURRENT")`
- **Jupyter Notebooks** — preferred for orchestration and documentation of analysis steps
- **Pandas** — tabular data manipulation
- **YAML** — project path configuration
- **File Geodatabases (.gdb)** — primary spatial storage format
- **Shapefiles / GeoTIFF** — input data formats
- **Git** — version control (code and docs only; data excluded)

---

## Development Workflows

### Initial Setup

```bash
# 1. Copy path config template and fill in local paths
cp configs/paths.example.yaml configs/paths.yaml
# Edit configs/paths.yaml with your local data paths

# 2. Create folder structure
python scripts/00_setup/create_folder_structure.py
```

### Running Analysis Scripts

Scripts must be run from **within ArcGIS Pro's Python environment** (or its conda environment) because they depend on `arcpy`:

```python
# From ArcGIS Pro Python window or Jupyter connected to ArcGIS Pro:
import arcpy
arcpy.env.workspace = "path/to/ParcelAnalysis.gdb"
```

### Processing Phase Order

Follow the numbered phase directories in strict order:

```
00_setup → 01_Data_Preparation → 02_Geospatial_Analysis
→ 03_Data_Validation → 04_Data_Assembly_Processing
→ 05_Results_Refinement → 06_Documentation
```

Within each phase, scripts/notebooks are prefixed (01a, 01b, ...) and must also be run in order.

### Data Flow

```
data/00_raw/          (source data — never modify)
  ↓ standardize & reproject
data/01_interim/      (working data, processing logs)
  ↓ calculate fields, classify
data/01_interim/      (enriched intermediate layers)
  ↓ join & assemble
data/02_processed/MPAT/        (final MPAT feature class)
data/02_processed/matrix_results/  (technology suitability matrix)
  ↓
outputs/              (maps, reports, exports)
```

---

## Code Conventions

### Naming

- **Fields**: UPPER_SNAKE_CASE — e.g., `HAR_SLOPE_CLASS`, `DIST_MUN_WELL`, `TECH_SEPTIC_OK`
- **HAR-derived fields**: Always prefixed with `HAR_`
- **Technology matrix fields**: Always prefixed with `TECH_`
- **Output files**: `[dataset]_[county]_[YYYYMMDD].[ext]`
- **Feature classes**: Descriptive names with county/type identifiers

### Code Patterns

```python
# Always validate layers before operating on them
from scripts.utilities.common_functions import validate_layer_exists, validate_required_fields

# Always use try-except in utility functions
try:
    arcpy.management.CopyFeatures(source, dest)
except arcpy.ExecuteError as e:
    print(f"[ERROR] {e}")

# Logging pattern — always include timestamps
from datetime import datetime
print(f"[{datetime.now().strftime('%H:%M:%S')}] Processing {layer_name}...")

# Configuration loading
from scripts.configs.paths_config import load_config
config = load_config()  # reads configs/paths.yaml
```

### HAR 11-62 Regulatory Constants (never hardcode — import from 99b)

```python
from scripts.utilities.har_standards import (
    MUNICIPAL_WELL_SETBACK,    # 1000 ft (NOT 150 ft — critical correction)
    DOMESTIC_WELL_SETBACK,     # 100 ft
    SHORELINE_SETBACK,         # 50 ft
    MIN_GROUNDWATER_SEPARATION # 3 ft
)
```

> **CRITICAL**: The municipal well setback is **1000 ft** per HAR 11-62. An earlier incorrect value of 150 ft has been corrected. Always import from `99b_HAR_11_62_Standards.py`.

### Spatial Data Rules

- All spatial operations must use **EPSG:26904** (UTM Zone 4N, NAD83 HARN)
- Always run `check_projections.py` after adding new data layers
- Never modify files in `data/00_raw/` — always copy to `data/01_interim/` first
- Primary key is **TMK** (Tax Map Key) — 9-digit format, unique per parcel

---

## MPAT Field Groups

The MPAT has ~60–65 fields organized into these groups:

| Group | Example Fields |
|-------|---------------|
| Identification | TMK, island, county, lat, lon |
| Physical | lot_size, building_footprints, available_area, slope |
| Soils | infiltration_class, HSG, drainage_class, permeability, percolation_rate |
| Setbacks | DIST_MUN_WELL, DIST_DOM_WELL, DIST_SHORELINE, DIST_SURFACE_WATER |
| Regulatory flags | SMA_FLAG, FLOOD_ZONE, ZONING_CLASS, TSUNAMI_FLAG, HABITAT_FLAG |
| Building | bedrooms, dwelling_units, estimated_GPD |
| Groundwater | MIN_GW_DEPTH, GW_SHALLOW_FLAG |
| Matrix outputs | TECH_SEPTIC_OK, TECH_ATU_OK, TECH_COMPOST_OK, ... (binary 0/1) |

---

## QA/QC Checklist

Run these checks after each processing phase:

```python
from scripts.utilities.common_functions import (
    validate_layer_exists,
    validate_required_fields,
    calculate_completeness_stats
)
from scripts.utilities.har_standards import (
    validate_har_classifications,
    validate_har_compliance
)

# After every layer operation
validate_layer_exists(aprx, layer_name)
validate_required_fields(fc_path, required_fields)
calculate_completeness_stats(fc_path)     # target: >95% complete
validate_har_classifications(fc_path)
```

---

## Documentation Files

Key docs to read when starting work on a specific area:

| File | Read When... |
|------|-------------|
| `README.md` | Getting project overview |
| `ROADMAP.md` | Understanding phase sequence and goals |
| `IMPLEMENTATION_SUMMARY.md` | Checking current project status |
| `COMPREHENSIVE_PROJECT_SURVEY.md` | Deep-diving the current state of data/outputs |
| `notes_readme/Purpose_Goals_Execution.md` | Understanding architectural decisions |
| `notes_readme/DATA_ACQUISITION_CHECKLIST.md` | Working with data sources |
| `reference/` | HAR 11-62 regulatory requirements |
| `Matrix/` | Technology decision matrix logic |
| `validation/` | Scope clarifications and QA documentation |
| `Academic_Paper/` | Research methodology and transferability |

---

## Git Workflow

```bash
# Standard development flow
git checkout -b feature/description
# ... make changes ...
git add scripts/modified_file.py
git commit -m "feat: describe what and why"
git push -u origin feature/description
```

**Branch naming**: `feature/`, `fix/`, `docs/` prefixes
**Commit style**: Imperative mood — "Add slope classification function", "Fix HAR setback constant"
**Never commit**: Data files, geodatabases, ArcGIS project files, `configs/paths.yaml`

---

## Important Constraints & Gotchas

1. **ArcPy dependency**: Most scripts cannot run outside ArcGIS Pro's Python environment. Pure-Python scripts (pandas, yaml, os) can run anywhere.

2. **HAR setback correction**: Municipal well setback = **1000 ft**, not 150 ft. This has been corrected in `99b_HAR_11_62_Standards.py`. Any hardcoded 150 ft values elsewhere are bugs.

3. **Windows paths in docs**: Some older documentation references `C:\GIS_Projects\...` paths — these are legacy. The actual project now runs on Linux at `/home/user/ParcelAnalysis/`. Use `paths_config.py` to resolve all paths dynamically.

4. **Pilot county**: Maui County has the most complete data and is used as the development pilot. Scripts should be generalized for all 4 counties but tested on Maui first.

5. **Data not in git**: If a script references a data file that doesn't appear to exist, it's likely in the `data/` directory which is .gitignored. Check `data/README.md` for provenance and acquisition instructions.

6. **Large notebook**: `Master_Parcel_Attribute_Table.ipynb` is ~6,246 lines. When editing it, target specific cells rather than rewriting the whole file.

7. **ArcGIS project reference**: Scripts using `arcpy.mp.ArcGISProject("CURRENT")` must be run from within an open ArcGIS Pro session. For standalone execution, pass the `.aprx` path explicitly.
