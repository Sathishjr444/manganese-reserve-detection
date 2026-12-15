# manganese-reserve-detection
An AI/ML and satellite remote sensing-based platform for identifying potential manganese-rich regions using geospatial analysis, mineral prospectivity mapping, and reserve estimation to support mineral exploration and production planning.
Using AI/ML and Space Technology to Identify Manganese Reserves and Overcome Production Shortfalls
Python License: MIT

Overview
This project combines multispectral satellite imagery, digital elevation data, and machine learning to map manganese mineral prospectivity across the Keonjhar–Sundergarh belt in Odisha, India (~50 × 50 km). Using Google Earth Engine (Sentinel-2, Landsat, ASTER, and SRTM), spectral alteration indices and terrain derivatives are extracted around known deposit locations to train Random Forest and XGBoost classifiers, producing a spatial prospectivity heatmap (high/medium/low potential). Alongside geospatial modeling, the project includes an India-level manganese production-versus-demand shortfall analysis, with all outputs brought together in an interactive Streamlit dashboard.

Problem Statement
Manganese is an essential raw material in steelmaking and battery supply chains, yet India faces a persistent gap between domestic manganese ore production and growing industrial demand, resulting in significant import dependence. Traditional mineral exploration relies heavily on extensive ground surveys, geological mapping, and exploratory drilling, which are slow, expensive, and difficult to scale across large or forested terrains. Leveraging freely available spaceborne remote sensing data and machine learning offers a faster, lower-cost first-pass screening approach to prioritize high-potential exploration zones.

Objectives
Acquire and preprocess multispectral satellite imagery and terrain data for the Keonjhar–Sundergarh belt (~50 × 50 km) via Google Earth Engine.
Engineer geologically meaningful spectral indices (iron oxides, clay/hydroxyl alteration, vegetation cover) and terrain features (elevation, slope).
Compile verified known manganese deposit coordinates and generate spatially separated non-deposit samples for supervised learning.
Train and evaluate Random Forest and XGBoost models using spatial cross-validation to minimize spatial autocorrelation bias.
Generate a classified manganese prospectivity heatmap (high, medium, low potential) for the study area.
Analyze India's historical manganese production, consumption, and import shortfall trends using official mineral statistics.
Present the prospectivity map and shortfall analytics in an interactive Streamlit dashboard.
Planned Pipeline
Data Collection (GEE & Mineral Databases)
  -> Preprocessing (Cloud Masking, Mosaicking, Reprojection)
  -> Feature Extraction (Spectral Band Ratios, NDVI, Elevation, Slope)
  -> Labeling (Known Deposits + Spatially Buffered Non-Deposits)
  -> Model Training & Spatial Cross-Validation (Random Forest, XGBoost)
  -> Prospectivity Map Generation (High / Medium / Low Potential)
  -> Production-vs-Demand Shortfall Analysis
  -> Interactive Streamlit Dashboard
Data Sources
Sentinel-2 (ESA / Google Earth Engine): High-resolution multispectral optical and SWIR bands for surface reflectance and vegetation masking.
Landsat (USGS / NASA / Google Earth Engine): Multispectral optical and SWIR imagery for regional spectral continuity.
ASTER (NASA / METI / Google Earth Engine): SWIR and TIR bands suited for clay, hydroxyl, and iron-oxide mineral alteration mapping.
SRTM (NASA / USGS / Google Earth Engine): Digital elevation model for deriving elevation and terrain slope.
GSI Bhukosh (Geological Survey of India): Spatial records of known manganese occurrences and geological maps in India.
Indian Bureau of Mines (IBM): Official Indian Minerals Yearbook data on manganese production, reserves, consumption, and imports.
USGS Mineral Resources Data System (MRDS): Supplementary global/regional mineral deposit coordinates.
Tech Stack
Geospatial & Remote Sensing: Google Earth Engine (earthengine-api), geemap, rasterio, geopandas
Data & Machine Learning: pandas, numpy, scikit-learn, xgboost
Visualization & Dashboard: matplotlib, folium, streamlit, streamlit-folium
Exploration & Prototyping: jupyter
Folder Structure
manganese-reserve-detection-ai/
├── data/
│   ├── raw/            # Raw downloaded imagery and tabular datasets (git-ignored)
│   ├── processed/      # Cleaned features, labels, and rasters (git-ignored)
│   └── README.md       # Data sources and labels.csv specification
├── notebooks/          # Exploratory Jupyter notebooks
├── src/
│   ├── __init__.py
│   ├── config.py               # Study area bounds, band names, and project constants
│   ├── data_collection.py      # GEE imagery acquisition and export helpers
│   ├── feature_extraction.py   # Spectral indices and terrain feature computation
│   ├── train_model.py          # Spatial CV training for Random Forest and XGBoost
│   ├── predict_map.py          # Prospectivity raster prediction and classification
│   └── shortfall_analysis.py   # India manganese production vs. demand analysis
├── app/
│   └── app.py          # Streamlit dashboard
├── results/            # Generated maps, metrics, and figures
├── docs/
│   ├── project_overview.md
│   ├── methodology.md
│   └── roadmap.md
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
Setup Instructions
Clone the repository

git clone https://github.com/Sabari-200610/manganese-reserve-detection-ai.git
cd manganese-reserve-detection-ai
Create and activate a virtual environment

python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
Install dependencies

pip install -r requirements.txt
Authenticate Google Earth Engine (required later when running data collection)

earthengine authenticate
Launch the Streamlit app

streamlit run app/app.py
Project Status
Project Status: Initial stage - setup complete, implementation in progress

Repository structure, documentation, configuration placeholders, and module stubs are in place. Data acquisition, feature engineering, model training, and dashboard integration will follow in subsequent stages.

Limitations
Prospectivity, not confirmed reserves: ML-derived prospectivity maps indicate surface/geomorphological similarity to known deposits and do not confirm subsurface ore grade, tonnage, or economic viability without field validation and drilling.
Surface-only sensing: Optical and SWIR satellite sensors only observe the top few micrometers of the surface; dense vegetation cover, soil overburden, or cloud cover can obscure underlying mineralization.
Limited labeled deposits: A relatively small number of verified manganese deposit coordinates in the study belt constrains training sample size and increases sensitivity to spatial sampling choices.