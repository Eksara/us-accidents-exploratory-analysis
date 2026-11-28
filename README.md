# US Traffic Accidents: Multi-Dimensional Exploratory Analysis (2016–2023)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/us-accidents-eda/blob/main/notebooks/us_accidents_colab.ipynb)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![Dataset](https://img.shields.io/badge/Kaggle-US%20Accidents-20BEFF)

An exploratory data analysis and statistical profiling pipeline examining **7.7+ million US traffic incidents** from the [Kaggle US Accidents dataset](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) using specialized, non-mainstream visualization and correlation libraries.

## Specialized Libraries Used

| Library | Purpose in Pipeline |
| :--- | :--- |
| **`skimpy`** | Terminal statistical summaries with Unicode distribution sparklines |
| **`missingno`** | Sensor nullity matrices and missing-data co-occurrence heatmaps |
| **`phik` ($\phi_K$)** | Non-linear correlation across mixed categorical, ordinal, and continuous variables |
| **`upsetplot`** | Multi-set intersection sizing for 8 road infrastructure flags |
| **`plotly-calplot`** | Interactive multi-year daily calendar heatmaps |
| **`lets-plot`** | Grammar-of-Graphics (`ggplot2`) faceted diurnal curves and Cleveland lollipop plots |

## Key Analytical Findings

* **Bimodal Commuter Peaks vs. Nighttime Severity:** Overall incident volume peaks sharply during morning (`07:00–08:00`) and evening (`16:00–17:00`) rush hours, whereas high-severity highway disruptions (`Severity 4`) flatten across overnight hours.
* **Weekend Volume Drop:** Daily accident frequency drops significantly on weekends compared to weekday commuter baselines.
* **Infrastructure Co-Occurrence:** Standalone `Traffic_Signal` intersections and `Crossing + Traffic_Signal` combinations dominate urban crash sites, while `Junction` incidents occur predominantly without traffic signals.
* **Systematic Weather Sensor Missingness:** `Precipitation(in)` and `Wind_Speed(mph)` fail together in historical records due to airport weather station hardware limitations rather than random dropout.

## Visual Gallery

### Mixed-Type Non-Linear Correlation ($\phi_K$)
![PhiK Correlation](outputs/03_phik_correlation.png)

### Road Infrastructure Co-Occurrence (UpSet Plot)
![Road Features UpSet](outputs/04_road_features_upset.png)

### Weather Sensor Missingness Structure
| Nullity Matrix | Nullity Correlation |
| :---: | :---: |
| ![Missing Matrix](outputs/01_missing_matrix.png) | ![Missing Heatmap](outputs/02_missing_heatmap.png) |

## Quickstart

```bash
git clone [https://github.com/YOUR_USERNAME/us-accidents-eda.git](https://github.com/YOUR_USERNAME/us-accidents-eda.git)
cd us-accidents-eda
pip install -r requirements.txt
python src/analyze.py
