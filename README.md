# DS 594 Project City of Cambridge Open Data Program Spring 2025

**Live Site:** [cambridge-space-time-data-explorer.vercel.app](https://cambridge-space-time-data-explorer.vercel.app/)

## Project Overview

The Space-Time Data Explorer aims to be an interactive data visualization tool designed to improve how users explore and interpret time-based and geospatial datasets published through the City of Cambridge Open Data Portal.

Many datasets in the portal contain rich temporal and spatial dimensions, but are difficult to analyze using existing static tables or isolated visualizations. This project proposes a general-purpose, web-based exploration tool that allows users to visually examine how events, trends, or conditions change over time and across geographic space.



### A. Team:

List each team member, along with each individual at the client that will be participating.

| Name | Role | Email Address |
| ----------- | ----------- | ----------- |
| Joshua Leeds| Student | jleeds@bu.edu |
| Thomas Yousef | Student | pharaoh@bu.edu |
| Ameelya Yeung | Student | Ameelya@bu.edu |


### B. User Stories:

*As a non-technical Cambridge resident who is interested in the city's publicly available data, I would like a simple way to explore datasets with time and space dimensions so that I can understand how events, trends, or conditions in my city change over time and across geographic locations without needing advanced technical skills.*

#### Main Stakeholders

Our project has a very wide potential audience but focuses on two main groups:

- **Curious residents and data enthusiasts** - People who want to play with and understand more about Cambridge's public data, explore patterns across the city, and draw their own insights without needing a data background.
- **Non-technical users** - People who would not be able to build or configure this kind of tool themselves and rely on featured projects that the Open Data Portal makes available, such as this one, to interact with the data in a meaningful way.



### C. Proposed Solutions:

The solution is a general-purpose, web-based exploration tool that allows users to visually examine how events, trends, or conditions change over time and across geographic space in the Cambridge area. Many datasets in the Open Data Portal contain rich temporal and spatial dimensions that are difficult to analyze using existing static tables or isolated visualizations. The tool emphasizes intuitive interaction, enabling users to explore datasets through linked maps and timelines rather than requiring advanced technical skills.

#### C1. Project Description

The Cambridge Open Data Explorer is a browser-based, single-page application with the following features:

- **Dataset Selection** — Users can select up to 5 public datasets from the Cambridge Open Data Portal simultaneously. Each slot has a searchable dropdown allowing users to filter all 71 supported datasets by name.
- **Multi-Dataset Map View** — Selected datasets are plotted as colored dots on an interactive Leaflet map centered on Cambridge. Each dataset is assigned a distinct color to keep datasets visually separate.
- **Animated Time-Lapse** — The map animates over time, showing where and when data points appear across Cambridge. Users can play, pause, step back, and reset the animation using playback controls.
- **Adjustable Playback Speed** — Animation speed (frames per second) is controlled via a slider and can also be typed in directly for precision.
- **Map Popups** — Clicking any dot on the map reveals a popup with dataset-specific record details.
- **Map Legend** — A legend overlaid on the map shows each loaded dataset by color and total record count.
- **Multi-Series Line Chart** — A panel alongside the map shows a time-series line chart of records per month for all loaded datasets together, with a live playhead that tracks the map animation.
- **Per-Dataset Modal Chart** — Each dataset row has a Chart button that opens a full individual line chart for that dataset in a modal overlay.
- **Dark / Light Mode** — A theme toggle switches the entire interface — map tiles, charts, and UI — between dark and light mode.
- **Collapsible Header** — The dataset selection panel can be collapsed to maximize the map and chart viewing area.
- **Status Bar** — A status bar at the bottom of the header provides live feedback on loading state, record counts, and errors.


### D. Tools:

**Data Acquisition**
- Socrata API
- Python

**Data Cleaning**
- Pandas
- Python

**Website**
- HTML
- CSS
- JavaScript

### E. Data Sources:
 List all the data sources that you plan to use for this project.  Indicate the format of these data sources (csv, json, database).  Add a link to the data source if possible.


| Source | Type | Description |
| ----------- | ----------- | ----------- |
| [City of Cambridge Open Data Portal (Socrata API)](https://data.cambridgema.gov/) | JSON | Socrata is an open data platform used by governments and public agencies to publish datasets. Data is accessed programmatically via the Socrata Open Data API (SODA). This project uses the Cambridge domain (`data.cambridgema.gov`) to retrieve publicly available city datasets. |

### F. Data Preparation:

Data preparation was handled in two main stages:

**1a. Dataset Discovery** ([datapipelines/dataset_pipeline.ipynb](datapipelines/dataset_pipeline.ipynb))

The Cambridge Open Data Portal contains 445 total assets. Using Python and Pandas with the Socrata API via `sodapy`, all datasets were scanned and filtered to keep only those containing latitude, longitude, and date/time columns. This process is fully repeatable — re-running the notebook against the live API will automatically pick up any new datasets added to the portal. It produced an initial list of 73 qualifying datasets saved to [datapipelines/matching_datasets_name_id.csv](datapipelines/matching_datasets_name_id.csv).

**1b. Dataset Quality Check** ([datapipelines/error_datasets.ipynb](datapipelines/error_datasets.ipynb))

The field-detection and row-filtering logic from the visualization was replicated in Python and Pandas to identify which datasets would fail at runtime. Of the 73 candidates, 11 were flagged as potential issues — either because field names could not be auto-detected or because rows lacked valid coordinates. Upon deeper inspection, 2 datasets were found to have zero mappable rows due to having too many null values, and were removed. The other 9 issues stemmed from non-standard column names that the auto-detection logic could not match. To resolve this, column name mappings were standardized in the application configuration, allowing all 9 of those datasets to be supported, leaving 71 supported datasets in the final version of the application. The list of all candidate datasets is preserved in [datapipelines/matching_datasets_name_id.csv](datapipelines/matching_datasets_name_id.csv); the runtime list of 71 supported datasets is configured directly inside [main.html](main.html).

**2. Runtime Data Fetching, Cleaning, and Summarization** ([main.html](main.html))

Our second stage involves fetching data live from the Socrata API when a user loads a dataset in the browser. The user has the option to select a dataset from our list of 71 pre-processed and cleaned supported datasets, and the application auto-detects lat, lng, and date field names across all rows (since Socrata omits null fields per row). Rows missing a valid timestamp or non-numeric coordinates are dropped before rendering on the map. Records are also aggregated and summarized by month using JavaScript to power the timeline charts displayed alongside the map.

![Data Pipeline](README_photos/Data-Pipeline.png)
*End-to-end data pipeline from the Socrata API fetch through filtering, slot assignment, and into the map and chart views.*


### G. Color Palette:

The visualization uses a qualitative palette of exactly five colors — one per dataset slot — applied consistently across map dots and chart lines so color encodes identity, not magnitude, and never mixes intent between views. Both palettes were chosen with color-blind awareness, using high-contrast hues that remain distinguishable under common color vision deficiencies. We also provide a dark mode and light mode version of the palette to ensure good visibility and aesthetics in different viewing conditions. The colors were selected to be vibrant and easily distinguishable from each other, enhancing the user's ability to differentiate between datasets at a glance.

**Dark Mode**

| Slot | Color | Hex |
| ---- | ----- | --- |
| 1 | Cyan | `#42d9f5` |
| 2 | Orange | `#f5a442` |
| 3 | Lime | `#c8f542` |
| 4 | Purple | `#c542f5` |
| 5 | Red | `#f54260` |

**Light Mode**

| Slot | Color | Hex |
| ---- | ----- | --- |
| 1 | Dark Teal | `#007fa8` |
| 2 | Dark Amber | `#b85e00` |
| 3 | Dark Olive | `#4e7c00` |
| 4 | Deep Purple | `#8800cc` |
| 5 | Deep Crimson | `#bb0a2f` |

### H. Final Deliverable:

The final deliverable is a fully functional, browser-based interactive visualization tool — [main.html](main.html) — that requires no installation or server to run. It connects live to the Cambridge Open Data Portal and allows any user to select, animate, and compare up to five geospatial datasets simultaneously across time. The tool is self-contained in a single HTML file with all logic, styling, and configuration included.

Final deliverable can be viewed live at [cambridge-space-time-data-explorer.vercel.app](https://cambridge-space-time-data-explorer.vercel.app/) or by opening `main.html` directly in a web browser.

## Video Demo:

[▶ Watch the demo on Google Drive](https://drive.google.com/file/d/1o39rzzkenvCqftniDLoGqeWenSLe6lwj/view?usp=drive_link)

## Design Decisions:

**Chart Types**

The tool uses three complementary views, each suited to a different mode of exploration:

- **Animated Map** — A Leaflet-based geospatial view where each record is plotted as a colored dot at its lat/lng coordinates. The map animates week-by-week, making spatial clustering and geographic patterns immediately visible. This is the primary view and the most intuitive for non-technical users.
- **Multi-Series Line Chart (Side Panel)** — A line chart showing records per month for all loaded datasets on one shared axis. This view is always visible alongside the map and includes a live playhead that moves in sync with the map animation, linking the temporal and spatial views together.
- **Per-Dataset Modal Chart** — An individual line chart for a single dataset, opened by clicking the Chart button on any dataset row. This gives a focused, uncluttered view of one dataset's trend over its full time range, with hover tooltips showing exact monthly counts.

**Pre-attentive Attributes**

Color is the primary pre-attentive attribute — each dataset is assigned one of five distinct colors applied consistently to both map dots and chart lines, allowing users to instantly associate a dot on the map with a line in the chart without reading a label. Size is used sparingly: the bold **Syne** typeface font is reserved for titles and buttons to create a clear weight hierarchy against the monospaced **DM Mono** font used for data and UI text. The animated playback itself is a pre-attentive motion cue — dots appearing and disappearing on the map draw the eye to spatial patterns without requiring the user to interpret axes.

**Labels**

The map title "Cambridge City Data Over Time: Selected Datasets" sits centered at the top of the map as a high-visibility anchor. Axis labels ("Time" and "Counts") are present on both charts to remove ambiguity. Tooltips appear on hover over chart lines, showing exact record counts per month for each dataset. Map popups show record-level detail on dot click. Font sizes are set in relative units to ensure readability across screen sizes. All text is horizontal — no rotated labels outside of the standard 45° tick rotation on time axes.

**Interaction and Layout**

The interface follows a Z-shape reading pattern: the logo and dataset selectors sit in the top-left, the action buttons (Load, Clear, theme toggle) are in the top-right, the map fills the left two-thirds of the viewport, and the chart panel anchors the right side. Adequate padding and gaps are used throughout to prevent crowding. The collapsible header frees up vertical space on smaller screens, and the layout uses constraints to adapt to different viewport heights without overflow. While the visualization is designed to be responsive, it is optimized for desktop/laptop screens where the map and charts can be viewed side by side, not mobile devices.

## Photos of Project:

**Full Site — Dark Mode**
![Full Site Dark Mode](README_photos/Full-Site-DarkMode.png)
The complete interface in dark mode with a dataset loaded, showing the map, time controls, and chart panel side by side.

**Full Site — Light Mode**
![Full Site Light Mode](README_photos/Full-Site-LightMode.png)
The same view in light mode, demonstrating the full theme switch across map tiles, charts, and UI elements.

**Dataset Selection**
![Dataset Selection](README_photos/Data-Selection.png)
The searchable dropdown open, allowing users to filter and select from the 71 supported Cambridge datasets.

**Map View**
![Map View](README_photos/Map-View.png)
Colored data points plotted on the animated Leaflet map with the time controls visible in the bottom-right corner.

**Line Chart View**
![Line Chart View](README_photos/LineChart-View.png)
The per-dataset modal chart showing records per month for a single selected dataset.

**Multi-Series View**
![Multi-Series View](README_photos/Multi-Series-View.png)
Multiple datasets loaded simultaneously, each in a distinct color on both the map and the side-panel line chart.

### I. User Guide:

**Getting Started**

1. Clone the repository:
   ```bash
   git clone https://github.com/BU-Spark/data-viz-camb-space-time.git
   cd data-viz-camb-space-time
   ```

2. Open `main.html` directly in your browser — no server or installation required:
   ```bash
   open main.html
   ```
   Or simply double-click `main.html` in your file explorer. Alternatively, serve it with a local server to avoid browser `file://` restrictions — e.g. VS Code's Live Server extension, or `python3 -m http.server` then navigate to `localhost:8000/main.html`.

3. Access the live version of the site at [cambridge-space-time-data-explorer.vercel.app](https://cambridge-space-time-data-explorer.vercel.app/).

**Rerunning the data pipeline notebooks (optional)**

The app runs entirely in the browser and does not require Python. To rerun the notebooks in `datapipelines/` or `eda/`:

```bash
pip install sodapy pandas folium branca matplotlib requests python-dotenv
```

**Environment Variables**

The browser app (`main.html`) requires no environment variables — it queries the public Socrata API directly. The Python notebooks optionally read a single variable from a local `.env` file:

| Variable | Required? | Purpose |
| --- | --- | --- |
| `SOCRATA_API_KEY` | Optional | Socrata app token. Without it the API still works but is rate-limited. Create one at [data.cambridgema.gov](https://data.cambridgema.gov/) → Profile → Developer Settings. |

`.env` is gitignored. Create your own at the repo root if running the notebooks:

```
SOCRATA_API_KEY=your_token_here
```

No other API keys, logins, or service credentials are used by this project.

### K. Future Work / Handoff Notes

This section is for the team picking up the project next semester.

**What's in this repo**
- `main.html` — the entire web app, self-contained (HTML + JS + CSS, no build step)
- `datapipelines/` — Python notebooks that scan the Cambridge Open Data Portal and identify which datasets have lat/lng/date columns; produced the supported-dataset list
- `eda/` — exploratory notebooks and prototype visualizations
- `dataset-documentation/` — Spark dataset documentation
- `docs/index.html` — GitHub Pages mirror of the live app
- `README_photos/` — screenshots used in this README

**Where to start**
1. Open `main.html` directly in a browser to run the app — no setup needed.
2. The supported-dataset list is configured at the top of `main.html` (search for the dataset config block). To add or remove datasets, edit that list.
3. To re-discover datasets from the Cambridge portal, run `datapipelines/dataset_pipeline.ipynb` followed by `datapipelines/error_datasets.ipynb`.

**Suggested next tasks**
- **Multi-city support.** The app is currently hard-coded to `data.cambridgema.gov`. The original project description calls for the tool to be platform-agnostic across any Socrata-backed city. Generalize the API host into a configurable parameter and add a city selector.
- **Non-point geometries.** The renderer only plots lat/lng points. Many Socrata datasets contain lines (streets, routes) and polygons (districts, parcels) that are currently skipped. Add support for line and polygon rendering on the Leaflet map.
- **Filter UI.** Add per-dataset attribute filters (status, type, category) and a global filter to narrow records by department or topic.
- **Heatmap / density layer.** Provide an alternative to dot rendering for high-volume datasets (e.g. 311 service requests).
- **Variable temporal aggregation.** The chart currently buckets monthly only. Support daily / weekly / yearly bucketing tied to zoom level.
- **URL state persistence.** Encode selected datasets, time range, and map position in URL params so users can share configured views.
- **Export.** Allow users to download the current view as PNG and the filtered records as CSV.
- **Mobile layout.** The current layout is desktop-optimized; add a responsive mobile view.
- **Pipeline automation.** `dataset_pipeline.ipynb` is rerun-able but manual. Schedule it with GitHub Actions so the supported-dataset list stays current as Cambridge publishes new data.
- **Dataset metadata in UI.** Surface Socrata-provided descriptions, last-updated timestamps, and row counts when a dataset is selected.
- **Accessibility audit.** WCAG color-contrast review (especially Light Mode), keyboard navigation for time controls and dataset rows, and screen-reader labels for the map and charts.

**Tips for getting started efficiently**
- The entire frontend lives in one file (`main.html`). It's long but fully readable top-to-bottom — search for section comments before reaching for grep.
- Test changes by simply reopening `main.html` in a browser; for `fetch()` to work without CORS issues, serve via `python3 -m http.server` rather than opening from `file://`.
- Cambridge's Socrata endpoints are public; you do not need credentials to develop or test.
- Before adding a new dataset to the supported list, run it through `datapipelines/error_datasets.ipynb` to catch coordinate-validity issues early.

**Using the Explorer**

1. In the header, use the **Dataset** dropdown to search for and select a Cambridge dataset. Type to filter by name.
2. Click **+ Add additional dataset** to add up to 4 more datasets (5 total), each shown in a different color.
3. Click **Load Map** to fetch and plot the selected datasets on the map.
4. Use the **time controls** in the bottom-right of the map to play, pause, or step through the animation. Adjust the speed using the FPS slider or click the number to type a value directly.
5. Click any **dot on the map** to see a popup with details for that record.
6. The **chart panel** on the right shows records per month for all loaded datasets. The vertical line tracks the current map time.
7. Click the **⬡ Chart** button next to any dataset row to open a full individual chart for that dataset.
8. Use the **☀ / ☾ toggle** in the top-right to switch between dark and light mode.
9. Click **▲ Collapse** to hide the header and maximize the map view.
10. Click **Clear** to reset the map and start over.

**Example Usage: Electrical Permits vs. Gas Permits**

1. In the first dataset dropdown, search for and select **"Electrical Permits"**.
2. Click **+ Add additional dataset** and select **"Gas Permits"** from the second dropdown.
3. Click **Load Map** — both datasets will appear as dots on the map in two different colors.
4. Press **Play** on the time controls to watch permits accumulate across Cambridge over the years.
5. Observe the side panel chart to compare how the volume of electrical vs. gas permits has changed month by month.
6. Click **⬡ Chart** next to either dataset to open a full-screen view of that permit type's trend over time.
7. Click **☀ / ☾** to switch to light mode and see how the colors adapt for visibility.



### J. AI Usage:

- We used AI to generate code for this project.
- We used AI to help with README documentation.
- All slides were made by hand with AI used for ideas.
