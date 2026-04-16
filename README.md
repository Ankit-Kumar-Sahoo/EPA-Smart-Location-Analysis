# IE6600 Project 3 — EPA Smart Location Database Analysis

**Course:** IE6600 · Spring 2026  
**Dataset:** EPA Smart Location Database V3 (January 2021)  
**Coverage:** 220,740 US Census Block Groups × 117 columns

---

## Overview

Geospatial analysis of the EPA Smart Location Database to explore walkability, employment density, transit access, land-use mix, and destination accessibility across the United States. Analysis is structured across three Jupyter notebooks, producing 16 interactive Plotly HTML visualizations.

---

## Project Structure

```
project3/
├── README.md
├── 01_data_acquisition_and_cleaning.ipynb
├── 02_visualization_and_reporting.ipynb
├── 03_advanced_analysis.ipynb
├── epa_sld_cleaned.csv                    # Exported by Notebook 1
└── outputs/
    ├── viz_01_walkability_county.html
    ├── viz_02_walkability_state.html
    ├── viz_03_employment_density.html
    ├── viz_04_transit_access.html
    ├── viz_05_top20_walkable_metros.html
    ├── viz_06_walkability_vs_zerocars.html
    ├── viz_07_walkability_histogram.html
    ├── viz_08_population_walkability_bubble.html
    ├── viz_09_correlation_heatmap.html
    ├── adv_01a_elbow_curve.html
    ├── adv_01b_cluster_map.html
    ├── adv_02a_urban_gradient_walkability.html
    ├── adv_02b_gradient_metrics.html
    ├── adv_03_auto_transit_gap.html
    ├── adv_03b_access_scatter.html
    ├── adv_04_transit_equity_gap.html
    ├── adv_04b_equity_scatter.html
    └── adv_05_cluster_radar.html
```

---

## Notebooks

### Notebook 1: Data Acquisition and Cleaning
**File:** `01_data_acquisition_and_cleaning.ipynb`

Loads and prepares the raw EPA CSV for analysis.

- Inspects 117 columns across geography, demographics, employment, and D1–D5 smart location indices
- Analyzes missing values and flags sentinel values (e.g., -99999 NoData)
- Detects and reports duplicate GEOIDs
- Fixes GEOID10 from scientific-notation float to zero-padded 12-digit string
- Creates `FIPS` column (2-digit state + 3-digit county) for choropleth mapping
- Exports `epa_sld_cleaned.csv`

### Notebook 2: Visualization and Reporting
**File:** `02_visualization_and_reporting.ipynb`

Nine interactive Plotly visualizations, each saved as a standalone HTML file.

| # | Visualization | Key Insight |
|---|---------------|-------------|
| 1 | US County Walkability Choropleth | Northeast corridor and West Coast lead; rural interior lowest |
| 2 | State-Level Walkability Choropleth | DC, MA, NY, NJ top states; Mountain/Plains lowest |
| 3 | Employment Density by County (log) | Jobs clustered tightly in urban cores |
| 4 | Transit Access by County (D3B) | Grid-pattern cities outperform Sun Belt sprawl |
| 5 | Top 20 Walkable Metro Areas (Bar) | Northeast legacy cities dominate rankings |
| 6 | Walkability vs Zero-Car HH (Scatter) | Strong positive correlation; transit frequency amplifies effect |
| 7 | NatWalkInd Distribution (Histogram) | Right-skewed; most block groups score below 10 |
| 8 | Population & Walkability Bubble Map | Large coastal metros: populous and walkable |
| 9 | Smart Location Index Correlation Heatmap | D3B (intersections) strongest single driver of walkability |

### Notebook 3: Advanced Analysis
**File:** `03_advanced_analysis.ipynb`

Five advanced geospatial analyses.

| # | Analysis | Method |
|---|----------|--------|
| 1 | K-Means Place Typology Clustering | StandardScaler + KMeans (k=5) on D1–D5 + NatWalkInd |
| 2 | Urban–Suburban–Rural Gradient | D1A quartile segmentation, box plots, grouped bar charts |
| 3 | Auto vs Transit Accessibility Gap | D5AR − D5BR bivariate choropleth + scatter |
| 4 | Transit Equity Gap | High zero-car HH% + low D4A block groups mapped by county |
| 5 | Cluster Profile Radar Chart | Normalized 8-axis radar per place typology |

---

## Key Variables

| Variable | Description |
|----------|-------------|
| `NatWalkInd` | National Walkability Index (1–20) |
| `D1A` | Gross residential density (HU/acre) |
| `D1C` | Gross employment density (jobs/acre) |
| `D2B_E5MIX` | Employment entropy (5-type land-use mix) |
| `D3B` | Street intersection density (pedestrian-scale) |
| `D4A` | Transit stop frequency |
| `D5AR` | Regional job accessibility by automobile |
| `D5BR` | Regional job accessibility by transit |
| `Pct_AO0` | Share of households with zero vehicles |
| `FIPS` | 5-digit county FIPS code (state + county) |

---

## Requirements

```
pandas
numpy
matplotlib
plotly
scikit-learn
```

Install with:
```bash
pip install pandas numpy matplotlib plotly scikit-learn
```

---

## How to Run

Run notebooks in order from the `project3/` directory:

```
1. 01_data_acquisition_and_cleaning.ipynb   → generates epa_sld_cleaned.csv
2. 02_visualization_and_reporting.ipynb     → requires epa_sld_cleaned.csv
3. 03_advanced_analysis.ipynb               → requires epa_sld_cleaned.csv + outputs/counties_fips.json
```

All HTML outputs are written to `outputs/`. Open any `.html` file in a browser to explore interactive maps and charts.

---

## Data Source

EPA Smart Location Database V3  
U.S. Environmental Protection Agency — January 2021  
Block-group level built environment and smart location metrics for all 50 states + DC + Puerto Rico.
