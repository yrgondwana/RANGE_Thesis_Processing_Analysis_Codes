# Thermal Infrared Detection of Night-Time Livestock Enclosures: Processing and Analysis Code

Code accompanying the MSc thesis **"Thermal Infrared Detection of Night-Time Livestock Enclosures from Space: A Feasibility Study"** 

MSc Spatial Engineering, Faculty of Geo-Information Science and Earth Observation (ITC), University of Twente (2026)

Thesis (University of Twente repository): <https://purl.utwente.nl/essays/110811>

---

## What this repository does

The study asks whether night-time thermal infrared (TIR) imagery from satellites could detect livestock enclosures (bomas). Satellite-scale TIR imagery over bomas does not yet exist at the needed resolution, so the study uses UAV thermal imagery as a proxy. Native 0.10 m UAV mosaics are degraded to satellite-like resolutions, and the loss of detectability is measured.

- **Site:** ILRI Kapiti Research Station, Kenya (6 bomas in three size classes: Small, Medium, Large).
- **Data:** 18 UAV thermal missions over 4 nights (24-28 September 2025), DJI Mavic 3T, LWIR, 0.10 m native GSD.
- **Simulation:** each mosaic is degraded to 12 coarser resolutions (1 to 100 m), with 1,000 random sub-pixel grid offsets per resolution, giving **216,000 downsampled rasters**.
- **Database:** thermal contrast metrics for all rasters and bomas are compiled into one analysis-ready table (**1,296,108 records**).

### Research questions

| RQ  | Question                                                                                 | Script                            |
|---  |---                                                                                       |---                                |
| RQ1 | What is the optimal night-time acquisition window for detecting livestock enclosures?    | `2_DA_Step_2_Temporal_RQ_1_.py`   |
| RQ2 | What minimum spatial resolution is needed to detect occupied enclosures reliably?        | `3_DA_Step_3_Resolution_RQ_2_.py` |
| RQ3 | To what extent can satellite-scale thermal contrast quantify livestock density or count? | `4_DA_Step_4_Resolution_RQ_3_.py` |

`5_DA_Step5_Synthesis.py` combines the three answers and assesses current and planned thermal satellites against them.

### Headline findings (see the thesis for full results and caveats)

- Detection is based on the thermal contrast between a boma and its surrounding background (`dT_median = T_median_boma - T_background_median`), with a Youden-optimal threshold of about 0.31 °C (ROC AUC about 0.93, 49 m ring background).
- A 2.5 m ground sampling distance (GSD) is the minimum viable resolution for Small and Medium bomas.
- Detection needs two conditions: **pixel adequacy** (at least 9 pixels over the boma, so `d_min = GSD x 3.39`) **and** **sufficient animal density** (at least about 0.35 animals/m²).
- Occupancy (occupied vs. empty) can be detected. Precise animal counts cannot be estimated.

---
## Repository structure
```
.
├── 1_Data_Pre_Processing_Codes/
│   ├── 1_DP_Step1_Outlier_Removal_.ipynb
│   ├── 2_DP_Step2_Background_Metrics_Extraction_.ipynb
│   ├── 3_DP_Step3_Downsampling_.py
│   └── 4_DP_Step_4_Database_Compilation_.py
├── 2_Data_Analysis_Codes/
│   ├── 1_DA_Step_1_EDA_.py
│   ├── 2_DA_Step_2_Temporal_RQ_1_.py
│   ├── 3_DA_Step_3_Resolution_RQ_2_.py
│   ├── 4_DA_Step_4_Resolution_RQ_3_.py
│   └── 5_DA_Step5_Synthesis.py
└── README.md
```

The files are numbered in the order they must be run. Every step reads the output of earlier steps.
---

## Pipeline overview

```mermaid
flowchart TD
    A["Georeferenced thermal orthomosaics (18 missions, 0.10 m)<br/>+ boma / ring shapefiles + master table"] --> B["DP Step 1<br/>Background outlier removal (3-sigma)"]
    B --> C["DP Step 2<br/>Background temperature metrics<br/>(global, 49 m ring, 98 m ring)"]
    B --> D["DP Step 3<br/>Downsampling: 12 resolutions x 1,000 offsets<br/>= 216,000 rasters"]
    C --> E["DP Step 4<br/>Thermal contrast database<br/>(1,296,108 records)"]
    D --> E
    E --> F["DA Step 1<br/>Exploratory data analysis"]
    F --> G["DA Step 2: RQ1<br/>Temporal analysis + ROC threshold"]
    G --> H["DA Step 3: RQ2<br/>Spatial resolution assessment"]
    H --> I["DA Step 4: RQ3<br/>Quantification of density / count"]
    I --> J["DA Step 5<br/>Synthesis + satellite capability assessment"]
```

---

## Step-by-step guide

### Part 1: Data pre-processing (`1_Data_Pre_Processing_Codes/`)

| Step | Script | What it does | Main output |
|---|---|---|---|
| DP 1 | `1_DP_Step1_Outlier_Removal_.ipynb` | Removes outlier pixels from each thermal orthomosaic using a 3-sigma rule computed on background pixels only (boma pixels are never altered). Writes a QC summary. | `*_OP_GEOREF_clean.tif`, `step1_outlier_removal_summary.csv` |
| DP 2 | `2_DP_Step2_Background_Metrics_Extraction_.ipynb` | Extracts background temperature statistics for every boma and mosaic from three references: the whole-scene background (all bomas excluded), a local 49 m ring and a local 98 m ring. | `background_metrics_per_boma_ALL.csv` (18 missions x 6 bomas = 108 rows) plus per-mosaic CSVs |
| DP 3 | `3_DP_Step3_Downsampling_.py` | Simulates satellite sampling: Gaussian pre-filter, then block averaging at 12 target resolutions (1, 2.5, 5, 10, 15, 20, 25, 30, 50, 60, 75, 100 m), each with 1,000 random sub-pixel grid offsets. Runs in parallel across mosaics and skips files that already exist, so it can be resumed. | 216,000 downsampled GeoTIFFs (one folder per mission and resolution) |
| DP 4 | `4_DP_Step_4_Database_Compilation_.py` | Extracts boma and background temperature statistics from all 216,018 rasters (216,000 downsampled + 18 native), computes thermal contrast metrics (ΔT, SNR, contrast ratio), and joins the ground-truth animal counts and weather metadata. Flags the rain-affected missions. | `ThermalContrastDatabase_Complete_v2.csv` |


### Part 2: Data analysis (`2_Data_Analysis_Codes/`)

| Step | Script | Purpose | Key outputs |
|---|---|---|---|
| DA 1 | `1_DA_Step_1_EDA_.py` | Data validation and exploratory analysis at native 0.10 m. Defines the median-based contrast metric used throughout, compares the three backgrounds, and runs Spearman correlations. | EDA figures, tables and text reports |
| DA 2 | `2_DA_Step_2_Temporal_RQ_1_.py` | **RQ1.** Temporal model comparison (M0 to M4), estimated marginal means by time of night, ROC analysis and the Youden detection threshold, and detection probability by time slot. | Temporal figures and tables, `S2_youden_threshold.json` |
| DA 3 | `3_DA_Step_3_Resolution_RQ_2_.py` | **RQ2.** Derives a threshold for each background type (plus per-size thresholds for the global background), computes detection probability against resolution, runs unsupervised anomaly detection, fits degradation curves and builds the pixel-adequacy / density feasibility figure. | Detection and degradation figures and tables, `S3_three_thresholds.json` |
| DA 4 | `4_DA_Step_4_Resolution_RQ_3_.py` | **RQ3.** Regression, Spearman correlations, density versus count as predictor, per-boma slopes, density-category classification (ordinal logistic regression and random forest with leave-one-boma-out cross-validation) and random-forest count regression. | Quantification figures and tables |
| DA 5 | `5_DA_Step5_Synthesis.py` | Combines the RQ1-RQ3 results, builds the satellite capability matrix (pixels per boma and feasibility for each sensor), the two-condition framework figure, bootstrap confidence intervals and a sensitivity analysis. | Synthesis figures and tables, `S5_synthesis_report.txt` |


Each analysis script writes `figures/main`, `figures/appendix`, `tables/main`, `tables/appendix` and `reports/` folders, split by what appears in the thesis body versus the appendix.

---

## Required inputs

The scripts start from data that this repository does **not** generate:

1. **Georeferenced thermal orthomosaics** (one single-band temperature GeoTIFF per mission, named `*_OP_GEOREF.tif`). These were produced upstream from the DJI radiometric JPEGs using the DJI Thermal SDK and Pix4Dmapper (Reflectance Map output, which keeps temperature values in floating point), then aligned to the daytime RGB mosaics and a satellite basemap.
2. **Vector files:** boma polygons (with a 1 m buffer) and the 49 m and 98 m local-background ring polygons (shapefiles with a `boma_id` field).
3. **`Boma_master_18missions.csv`:** per-mission animal counts for each boma plus weather metadata, keyed by the `flight` column that matches the orthomosaic file names.

---

## Getting started

### Environment

The code was developed with Python 3.13. Main dependencies:

```
numpy, pandas, scipy, geopandas, rasterio, matplotlib, seaborn, scikit-learn, statsmodels
```

DP Steps 1 and 2 are Jupyter notebooks, so `jupyter` is also needed.

### Configure paths

**All input and output paths are hard-coded Windows paths** at the top of each script (the `CONFIGURATION`, `MAIN INPUTS` or `PATHS` block). Before running anything:

1. Edit those paths to match your own folder layout.
2. Keep the output of each step where the next step looks for it, and make sure all analysis scripts use the same root folder (for example, the same `Data_Analysis` folder name in DA Steps 2 to 5). In particular, DA Steps 3 and 5 read results written by earlier steps (`S2_youden_threshold.json`, `S3_three_thresholds.json`, and CSVs from the Step 3 and Step 4 appendix tables).

### Run order

Run the scripts in numerical order, DP Step 1 to DA Step 5. DP Steps 3 and 4 are the heavy ones (hundreds of thousands of rasters). Set `MAX_PARALLEL_MOSAICS` (DP 3) and `N_WORKERS` (DP 4) for your machine. They were run on a multi-core server.

```bash
# Part 1: pre-processing
# run the two notebooks in Jupyter, then:
python 1_Data_Pre_Processing_Codes/3_DP_Step3_Downsampling_.py
python 1_Data_Pre_Processing_Codes/4_DP_Step_4_Database_Compilation_.py

# Part 2: analysis
python 2_Data_Analysis_Codes/1_DA_Step_1_EDA_.py
python 2_Data_Analysis_Codes/2_DA_Step_2_Temporal_RQ_1_.py
python 2_Data_Analysis_Codes/3_DA_Step_3_Resolution_RQ_2_.py
python 2_Data_Analysis_Codes/4_DA_Step_4_Resolution_RQ_3_.py
python 2_Data_Analysis_Codes/5_DA_Step5_Synthesis.py
```

---
## Methodological notes

- **Thermal contrast metric:** `dT_median = T_median_boma - T_background_median`, derived when the database is loaded. It is computed against three backgrounds: the 49 m ring (local, most sensitive), the 98 m ring (wider) and the global scene median.
- **Ring backgrounds are valid only up to 2.5 m GSD.** At coarser resolution the ring overlaps the boma, so beyond 2.5 m the global background is used.
- **Pixel adequacy:** at least 9 pixels over the boma are required. This is a constraint of the extraction method, not a physical detection floor, and `d_min = GSD x 3.39` follows from it for a circular boma.
- **Missions:** 18 missions were flown. 15 are good quality and 3 are rain-affected. The rain-affected missions are kept in the database and flagged (`data_quality_flag`), and the primary analyses use the good-quality missions only.
- **Models:** the mixed-effects model was singular with only 6 boma groups, so the scripts fall back to OLS with boma fixed intercepts. The ordinal logistic regression is in-sample, and the random-forest results use leave-one-boma-out cross-validation.

## Reproducibility notes

- DP Step 3 seeds the random offsets from `hash((mission_id, resolution))`. Python randomises string hashes per process, so to regenerate the same offsets run with a fixed `PYTHONHASHSEED`.
- DA Step 5 contains **hard-coded fallback values** (taken from the verified runs) that it uses with a logged warning if the Step 2-4 output files cannot be found. Check the Step 5 log to make sure it read the actual outputs.

---

## Citation
If you use this code, please cite the thesis:
> Gondwana, Y. R. (2026). *Thermal Infrared Detection of Night-Time Livestock Enclosures from Space: A Feasibility Study* [Thesis]. University of Twente, Enschede. https://purl.utwente.nl/essays/110811

BibTeX:

```bibtex
@mastersthesis{Gondwana2026,
  author  = {Gondwana, Y. R.},
  title   = {Thermal Infrared Detection of Night-Time Livestock Enclosures from Space: A Feasibility Study},
  school  = {University of Twente},
  address = {Enschede},
  type    = {Thesis},
  month   = {June},
  year    = {2026},
  url     = {https://purl.utwente.nl/essays/110811}
}
```

## Acknowledgements

Supervised by Dr.rer.nat. Florian J. Ellsäßer (Assistant Professor, Faculty ITC, University of Twente) and dr.ir. Anton Vrieling (Associate Professor, Faculty ITC, University of Twente). Fieldwork was carried out at the ILRI Kapiti Research Station, Kenya.

## Contact
Yatharth Ratan Gondwana, Email: yrgondwana@gmail.com
