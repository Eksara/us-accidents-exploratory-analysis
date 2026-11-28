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
![PhiK Correlation]<img width="1500" height="1200" alt="03_phik_correlation" src="https://github.com/user-attachments/assets/d3c14ae3-2b6c-4f9d-a0f0-3848fd71b316" />


### Road Infrastructure Co-Occurrence (UpSet Plot)
![Road Features UpSet]<img width="1070" height="949" alt="04_road_features_upset" src="https://github.com/user-attachments/assets/8bfd8832-0843-449d-88db-723e27eb4d01" />


### Weather Sensor Missingness Structure
| Nullity Matrix | Nullity Correlation |
| :---: | :---: |
| <img width="3046" height="1422" alt="01_missing_matrix" src="https://github.com/user-attachments/assets/2bb0f34e-8a9e-4f2b-8433-50ec1b0463e2" />
) | <img width="2366" height="1638" alt="02_missing_heatmap" src="https://github.com/user-attachments/assets/e05e7ae2-dd49-4d2d-b177-07468b4ca1a1" />
 |

## Quickstart

```bash
git clone [https://github.com/YOUR_USERNAME/us-accidents-eda.git](https://github.com/YOUR_USERNAME/us-accidents-eda.git)
cd us-accidents-eda
pip install -r requirements.txt
python src/analyze.py
