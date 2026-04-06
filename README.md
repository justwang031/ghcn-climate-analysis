# GHCN-Daily Climate Data Analysis with PySpark

> Processing and analysing 3.16 billion daily weather observations from NOAA's
> Global Historical Climatology Network using PySpark on Azure, with visualisations
> of New Zealand temperature trends and global precipitation patterns.

## Overview

The [GHCN-Daily dataset](https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily), maintained by NOAA's National Centers for Environmental Information (NCEI), is one of the most comprehensive land-surface climate archives in the world. It spans 250+ years of daily observations from 100,000+ stations across 180+ countries.

This project processes and analyses GHCN-Daily at scale using PySpark on Azure HDInsight:

- Parses and enriches 3.16 billion raw daily observations with station and country metadata
- Analyses global station coverage, network membership, and observation completeness
- Computes pairwise geographical distances between stations using a custom Spark UDF
- Produces visualisations of long-term temperature trends in New Zealand and global precipitation patterns

**Tech stack:** Python, PySpark, Azure (HDInsight), Pandas, Matplotlib, Plotly

## Pipeline

### 1. Processing ([`notebooks/01_processing.ipynb`](notebooks/01_processing.ipynb))

- Parses the daily observations schema and loads the full 3.16 billion-row dataset
- Joins station metadata with country and state lookup tables to build an enriched stations table
- Validates data completeness by cross-checking stations present in metadata but absent from daily observations

### 2. Analysis ([`notebooks/02_analysis.ipynb`](notebooks/02_analysis.ipynb))

- Counts total, active, and network-specific (GSN/HCN/CRN) stations; breaks down coverage by hemisphere and US territories
- Implements a Haversine UDF in PySpark to compute pairwise spherical distances, identifying the closest station pair in New Zealand
- Analyses observation counts across the five core elements (PRCP, SNOW, SNWD, TMAX, TMIN) and quantifies TMAX–TMIN mismatches

### 3. Visualisation ([`notebooks/03_visualisation.ipynb`](notebooks/03_visualisation.ipynb))

- Filters New Zealand TMIN/TMAX records, applies smoothing, and plots per-station and national-average temperature trends over time
- Aggregates daily precipitation by country and year, then renders a 2024 global rainfall choropleth using Plotly

## Key Results

- **Dataset scale:** 3.16 billion observations spanning 276 years (1750–2025) across 124,935 stations
- **Station coverage:** 26,966 currently active stations; includes GSN, HCN, and CRN sub-networks
- **NZ temperature trends:** Long-term TMIN and TMAX series reconstructed from stations with records dating back to the mid-1800s

![NZ Temperature Trends](figures/nz_station_temperature_trends.png)

- **Global precipitation:** 2024 choropleth mapping average daily rainfall by country

![Global Rainfall Choropleth](figures/global_rainfall_choropleth_2024.png)

## Data

Raw data is sourced from NOAA NCEI:
**GHCN-Daily:** https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily

The raw dataset (~13 GB compressed) is not included in this repository. The file [`data/FIPS_to_ISO3.csv`](data/FIPS_to_ISO3.csv) is included for mapping FIPS country codes to ISO 3166-1 alpha-3 codes used in the choropleth.

## Environment

This analysis was originally run on Azure HDInsight with a Spark cluster (4 executor instances, 2 cores and 4 GB each). To adapt it to another environment, replace the `SparkSession` configuration in the first code cell of each notebook.

Key dependencies:

- `pyspark`
- `pandas`
- `matplotlib`
- `plotly`
- `numpy`
- `scipy`

## Author

**Justin Wang** — [linkedin.com/in/justinwang031](https://www.linkedin.com/in/justinwang031)
