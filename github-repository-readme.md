# Endpoint Sensitivity, Soil Moisture, and the Pre-Monsoon "LST Paradox" in Assam (2014–2025)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Data, Google Earth Engine (GEE) scripts, analysis notebook, and figures accompanying the manuscript:

> **Deka, K.** *Endpoint sensitivity, soil moisture and the pre-monsoon "LST paradox": urban thermal trends across 21 secondary towns of Assam, Northeast India (2014–2025).* Gauhati University, Guwahati, Assam, India.

---

## Summary

Pre-monsoon land surface temperature (LST) trends in humid monsoonal climates are sensitive to comparison dates, compositing choices, and antecedent surface moisture. This repository archives the scene-wise panel (**400 Landsat 8/9 Collection 2 Level-2 scenes**, `valid_pct ≥ 0.70`, 15 March–15 April, 2014–2025) across **21 secondary towns in Assam** used to evaluate:

* **Endpoint sensitivity:** In Mangaldai (reference town), the paradox pattern (`LST↓, SUHII↑`) and its exact reverse (`LST↑, SUHII↓`) each occurred in **31.8%** of forward year-pairs (`n = 66`; annual LST–SUHII *r* = −0.255, *p* = 0.423). Across all 21 towns, the paradox share ranged from **13.6%** (Barpeta) to **52.8%** (Dibrugarh).
* **Hydro-thermal mediation:** Standardised ERA5-Land volumetric soil moisture (`0–7 cm`) cooled urban LST (**−1.390 °C SD⁻¹**, *p* < 0.001) and rural LST (**−1.650 °C SD⁻¹**, *p* < 0.001) while increasing SUHII (**+0.213 °C SD⁻¹**, *p* < 0.001). Three-day CHIRPS rainfall showed weaker cooling without soil moisture and no detectable effect once soil moisture was controlled.
* **Urban vs. rural trends:** Controlling for soil moisture and day of year (DOY), rural reference rings cooled faster (**−0.182 °C yr⁻¹**, *p* < 0.001) than urban cores (**−0.119 °C yr⁻¹**, *p* < 0.001), producing a rising SUHII trend (**+0.064 °C yr⁻¹**, *p* < 0.001). Seasonal median compositing attenuated the urban LST trend to insignificance (**−0.084 °C yr⁻¹**, *p* = 0.066), whereas SUHII remained consistent across scene-wise (**+0.067 °C yr⁻¹**) and composite (**+0.059 °C yr⁻¹**) estimates.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| `data/Assam_21Towns_SceneWise_LST_2014_2025.csv` | Scene-wise urban (2 km) and rural (3–8 km) LST, NDVI, and clear-pixel fraction (`valid_pct`) extracted from GEE. |
| `data/Assam_21Towns_CHIRPS_Daily_MarApr_2014_2025.csv` | Daily CHIRPS precipitation for all 21 towns (March–April, 2014–2025). |
| `data/Assam_21Towns_ERA5_Daily_MarApr_2014_2025.csv` | Daily ERA5-Land volumetric soil water, layer 1 (`0–7 cm`). |
| `gee/extract_assam_21towns_lst_chirps_era5.js` | Google Earth Engine JavaScript code for spatial buffering, rural masking, and time-series export. |
| `code/assam_lst_paradox_analysis_and_figures.ipynb` | Python notebook for data merging, quality filtering, linear mixed-effects models, endpoint matrices, and Figures 1–6. |
| `figures/` | Publication-ready PNG figures (300 DPI): `Fig1_Study_Area_Assam_Final.png` through `Fig6_Time_Series_4Towns.png`. |

---

## Data Sources

All primary datasets are publicly accessible through Google Earth Engine:

* **Landsat 8/9 Collection 2 Level-2 (Tier 1):** `LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2` (30 m; `ST_B10`, `QA_PIXEL`)
* **CHIRPS Daily:** `UCSB-CHG/CHIRPS/DAILY` (\~5.5 km)
* **ERA5-Land Daily Aggregated:** `ECMWF/ERA5_LAND/DAILY_AGGR` (\~11.1 km; `volumetric_soil_water_layer_1`)
* **ESA WorldCover v200 (2021):** `ESA/WorldCover/v200` (10 m; static mask removing built-up class `50` and water class `80` from rural rings)

---

## Reproducibility

```bash
git clone https://github.com/<your-username>/assam-lst-paradox-endpoint-sensitivity.git
cd assam-lst-paradox-endpoint-sensitivity
pip install pandas numpy scipy statsmodels matplotlib seaborn geopandas contextily
```

Run `code/assam_lst_paradox_analysis_and_figures.ipynb` in Jupyter or Google Colab. The notebook pivots the long-format LST export (`zone` = `urban`/`rural`), merges CHIRPS and ERA5-Land records on town and overpass date, applies the `valid_pct ≥ 0.70` and outlier filters (`n = 400`), fits the REML mixed-effects models, and writes Figures 1–6 to `figures/`.

---

## Citation

If you use these data or scripts, please cite the accompanying manuscript:

```bibtex
@article{deka2026assam_lst_paradox,
  author  = {Deka, Krishnananda},
  title   = {Endpoint sensitivity, soil moisture and the pre-monsoon ``LST paradox'': urban thermal trends across 21 secondary towns of Assam, Northeast India (2014--2025)},
  year    = {2026},
  note    = {Gauhati University, Guwahati, Assam, India}
}
```
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25480358.svg)](https://doi.org/10.5281/zenodo.25480358)


## License & Contact

Code is released under the [MIT License](LICENSE).\
Questions or requests: **Krishnananda Deka** — `senpairishi@gmail.com`
