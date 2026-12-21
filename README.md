# Assam-lst-paradox-endpoint-sensitivity
Code, GEE scripts, and scene-wise dataset (400 Landsat 8/9 scenes, 2014–2025) for analysing endpoint sensitivity, soil moisture mediation, and pre-monsoon SUHII trends across 21 secondary towns of Assam, Northeast India.
This repository contains the processed scene-wise datasets, Google Earth Engine (GEE) extraction scripts, Python analysis notebooks, and publication-ready figures supporting the manuscript:

Deka, K. (2026). Endpoint sensitivity, soil moisture and the pre-monsoon "LST paradox": urban thermal trends across 21 secondary towns of Assam, Northeast India (2014–2025). Gauhati University, Guwahati, Assam, India.
Overview

An earlier single-town assessment of Mangaldai (Assam) reported a −2.82 °C drop in absolute Land Surface Temperature (LST) alongside a 17.5-fold surge in extreme thermal stress (UTFVI) between 2013 and 2023—termed the pre-monsoon "LST Paradox".

Using 400 quality-filtered Landsat 8/9 Collection 2 Level-2 scenes (valid_pct ≥ 0.70) across 21 secondary towns of Assam (15 March–15 April, 2014–2025), this repository provides the code and data demonstrating that:

Endpoint Sensitivity: Two-date comparisons are highly unstable; in Mangaldai, both the paradox (LST↓, SUHII↑) and its exact reverse (LST↑, SUHII↓) occur in 31.8% of forward year-pairs (n = 66), while across all 21 towns the paradox share ranges from 13.6% (Barpeta) to 52.8% (Dibrugarh).

Soil Moisture Mediation: Persistent ERA5-Land soil moisture (0–7 cm)—rather than 3-day rainfall—drives opposite-signed thermal responses, cooling urban LST (−1.390 °C SD⁻¹, p < 0.001) and rural LST (−1.650 °C SD⁻¹, p < 0.001) while amplifying SUHII (+0.213 °C SD⁻¹, p < 0.001).

Differential Cooling & SUHII Robustness: After controlling for day-of-year (DOY) and soil moisture, rural reference rings cooled faster (−0.182 °C yr⁻¹) than urban cores (−0.119 °C yr⁻¹), driving a rising SUHII trend (+0.064 °C yr⁻¹, p < 0.001). Seasonal median compositing attenuated the urban LST trend to insignificance (−0.084 °C yr⁻¹, p = 0.066), whereas SUHII remained robust across both scene-wise (+0.067 °C yr⁻¹) and composite (+0.059 °C yr⁻¹) specifications.

Repository Structure

assam-lst-paradox-endpoint-sensitivity/
├── data/
│   ├── Assam_21Towns_SceneWise_LST_2014_2025.csv      # Raw GEE scene-wise LST, NDVI & valid_pct (urban/rural)
│   ├── Assam_21Towns_CHIRPS_Daily_MarApr_2014_2025.csv # Daily CHIRPS precipitation for 21 towns
│   └── Assam_21Towns_ERA5_Daily_MarApr_2014_2025.csv   # Daily ERA5-Land volumetric soil moisture (layer 1)
├── gee/
│   └── extract_assam_21towns_lst_chirps_era5.js        # Google Earth Engine extraction scripts
├── code/
│   └── assam_lst_paradox_analysis_and_figures.ipynb    # LMMs, endpoint sensitivity, & Figs. 1–6
├── figures/
│   ├── Fig1_Study_Area_Assam_Final.png                 # Study area map (21 towns + India inset)
│   ├── Fig2_Fixed_Effects_CI.png                       # LMM fixed-effect estimates with 95% CIs
│   ├── Fig3_SM_vs_Temperature.png                      # Soil moisture vs. Urban LST, Rural LST & SUHII
│   ├── Fig4_Mangaldai_Endpoint_Matrix.png              # Mangaldai 12×12 endpoint-sensitivity matrix
│   ├── Fig5_Town_Slopes_Clean.png                      # 21-town OLS slopes ranked by rural cooling
│   └── Fig6_Time_Series_4Towns.png                     # Dual-axis time series for 4 selected towns
├── LICENSE
└── README.md

Data Sources

All primary Earth observation and reanalysis datasets are publicly available via Google Earth Engine:

Landsat 8/9 Collection 2 Level-2 (Tier 1): LANDSAT/LC08/C02/T1_L2, LANDSAT/LC09/C02/T1_L2 (30 m; ST_B10 and QA_PIXEL)

CHIRPS Daily Precipitation: UCSB-CHG/CHIRPS/DAILY (~5.5 km)

ERA5-Land Daily Aggregated: ECMWF/ERA5_LAND/DAILY_AGGR (~11.1 km; volumetric_soil_water_layer_1)

ESA WorldCover v200 (2021): ESA/WorldCover/v200 (10 m; static mask excluding built-up class 50 and water class 80 from rural rings)
