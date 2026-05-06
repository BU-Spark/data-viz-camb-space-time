# Data & API Documentation

**Project:** Cambridge Space-Time Data Visualizer
**Client:** Cambridge Open Data Program
**Audience:** Non-technical stakeholders and program staff

---

## What This Project Does

This tool pulls public datasets from the City of Cambridge's open data portal and displays them on an interactive map. Each data point is tied to a **location** (latitude/longitude) and a **date**, so the map can animate events over time — letting you see how things like service requests, building permits, or crime reports shift across the city month by month or year by year.

---

## Primary Data Source: Cambridge Open Data Portal

**Website:** [data.cambridgema.gov](https://data.cambridgema.gov)

Cambridge publishes hundreds of city datasets through a platform called **Socrata** — the same software used by many U.S. cities and federal agencies for open data. Think of it as a public database that anyone can query through the internet.

### How We Access It

Instead of downloading files manually, the project uses the **Socrata Open Data API (SODA)**. An API is a way for software to automatically request data from a website, the same way a browser requests a webpage. This means the map can fetch the most current available data each time it loads, without anyone having to upload a new file.

Each request looks roughly like this:

```
https://data.cambridgema.gov/resource/[DATASET-ID].json?$limit=50000&$$app_token=[TOKEN]
```

- **DATASET-ID** — a short code that identifies a specific dataset (e.g., `2z9k-mv9g` is the Commonwealth Connect / 311 service requests dataset).
- **$limit=50000** — we ask for up to 50,000 records at a time to keep load times reasonable.
- **app_token** — a credential that identifies our application to the portal. This prevents rate limiting (being blocked for making too many requests too quickly). It is stored securely in an environment variable rather than hard-coded in public files.

---

## Datasets Used

The project initially identified **73 Cambridge Open Data datasets** that contain both location data (latitude/longitude) and date information — the two ingredients needed for a space-time map. After quality checks, 2 were removed due to unmappable data, leaving **71 supported datasets**. They span a wide range of city services and records.

### Key Datasets

| Dataset | What It Contains |
|---|---|
| **Commonwealth Connect Service Requests** (`2z9k-mv9g`) | Citizen-reported issues (potholes, graffiti, etc.) submitted via the city's 311 system. This is the primary dataset configured with custom field mappings. |
| **Crime Reports** (`xuad-73uj`) | Incidents reported to the Cambridge Police Department. |
| **Cambridge Property Database** (FY2022–FY2026) | Annual property assessment records for all parcels in the city. |
| **Building Permits — Additions/Alterations** (`qu2z-8suj`) | Permits issued for renovations and additions to existing structures. |
| **Building Permits — New Construction** (`9qm7-wbdc`) | Permits for brand-new buildings. |
| **Police Crash Data** (`ybny-g9cv`) | Vehicle and pedestrian crash incidents. |
| **Short-Term Rentals** (`wxgv-w968`) | Registered Airbnb-style rental units. |
| **Solar Installations** (`5a85-fb2s`) | Locations of solar panel systems installed in Cambridge. |
| **EV Charging Stations** (`9yq8-2u4k`, `99xk-ybak`) | ChargePoint electric vehicle charging locations and usage. |

A complete list of all 73 datasets, with their IDs and names, is in [datapipelines/matching_datasets_name_id.csv](datapipelines/matching_datasets_name_id.csv).

### Datasets with Known Issues

During development, **11 datasets** were found to have data quality problems. Of those, 9 had non-standard column names that were resolved by adding custom field mappings in the application — those datasets are fully supported. The remaining 2 had zero mappable rows due to missing or invalid coordinates across all records and were permanently excluded. All 11 are documented in [datapipelines/dataset_error_report.csv](datapipelines/dataset_error_report.csv).

---

## How the Data Pipeline Works

The diagram below shows the journey from raw city data to the finished map:

```
Cambridge Open Data Portal (data.cambridgema.gov)
        |
        |  Socrata API (SODA) — automatic HTTP requests
        v
  Python Data Pipelines  (datapipelines/ folder)
  - Scan all 73 candidate datasets
  - Check each one has both location and date fields
  - Flag datasets with errors
        |
        v
  Interactive Map  (main.html)
  - Loads up to 5 datasets at once
  - Each dataset gets its own color
  - Dots animate across the map over time
  - Clicking a dot shows record details
```

The data pipelines in the `datapipelines/` folder are Jupyter notebooks — documents that mix written explanations with runnable code, used for exploration and validation work. They are not something staff need to run day-to-day; they were used during development to vet the datasets.

---

## The Map (main.html)

The main deliverable is a single HTML file — [main.html](main.html) — that can be opened in any modern web browser without installing any software.

### What Users Can Do

- **Select datasets** from a dropdown list of all 71 supported Cambridge datasets.
- **Layer up to 5 datasets** simultaneously, each shown in a different color.
- **Play, pause, and scrub** a time slider to watch events accumulate or move over time.
- **Switch between dark and light map backgrounds.**
- **Click any dot** on the map to see the raw record details for that data point.

### How the Map Gets Its Data

When a user selects a dataset, the map makes a live request to the Cambridge Open Data API and fetches up to 50,000 records. No data is stored locally on a server — everything comes directly from the city's portal in real time. This means the map always reflects the most recent data published by the city.

---

## Supporting Technology (Plain Language)

| Tool | What It Does | Why We Use It |
|---|---|---|
| **Leaflet.js** | Renders the interactive map with tiles and click events | Industry-standard, open-source mapping library |
| **CartoDB Tiles** | Provides the visual background map (streets, labels, etc.) | Free, clean basemaps in both dark and light styles |
| **Leaflet TimeDimension** | Powers the time-animation slider on the map | Extends Leaflet to handle time-series data |
| **Chart.js** | Draws time-series charts in the side panel | Lightweight charting library |
| **Socrata / SODA** | Serves all Cambridge city datasets via API | The platform Cambridge already uses for open data |

---

## Access & Credentials

### Socrata API Token

The Cambridge Open Data portal allows anonymous (unauthenticated) requests, but they are rate-limited. To ensure the map works reliably under load, we use a registered **app token**. This token is:

- Registered by **Thomas Yousef** (project developer) under a personal account on data.cambridgema.gov.
- Stored in an environment variable called `SOCRATA_API_KEY` (not in the code itself, for security).
- Visible in the main.html file as a client-side token — this is acceptable because Socrata app tokens are low-sensitivity identifiers, not passwords.

The token being registered under a personal account is not a concern — Socrata app tokens are not tied to any private data or permissions. They simply tell the portal which application is making a request, and anyone can register one for free. If needed, the Cambridge Open Data Program can register its own token at [data.cambridgema.gov](https://data.cambridgema.gov) under **Developer → API Keys** and swap it in as a one-line change.

### No User Data Collected

This tool only reads public data. It does not collect, store, or transmit any information about the people who use the map.

---

## Data Freshness

The map reflects whatever is currently published on data.cambridgema.gov. Dataset update schedules vary by source:

- **Commonwealth Connect (311 requests):** Updated daily.
- **Crime Reports:** Updated periodically by the police department.
- **Building Permits:** Updated as permits are issued.
- **Property Database:** Updated annually (by fiscal year).

The map does not cache data — every load fetches fresh records from the portal. If a dataset on the portal has not been updated recently, that will be reflected in the map automatically.

---

## File Reference

```
data-viz-camb-space-time/
├── main.html                          ← The interactive map (open in any browser)
├── datapipelines/
│   ├── dataset_pipeline.ipynb         ← Scans the portal for valid datasets
│   ├── dataset_tests.ipynb            ← Validates dataset structure
│   ├── error_datasets.ipynb           ← Documents datasets with issues
│   ├── matching_datasets_name_id.csv  ← List of all 73 usable datasets
│   └── dataset_error_report.csv       ← List of 11 datasets with errors
├── eda/
│   ├── open311.ipynb                  ← Exploratory analysis of 311 data
│   └── multi_dataset_mapping.ipynb    ← Multi-dataset map prototyping
└── utils/
    └── requirements.txt               ← Python library dependencies
```
