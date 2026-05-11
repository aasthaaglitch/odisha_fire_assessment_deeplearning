# odisha_fire_assessment_deeplearning
Spatio Temporal DL Framework for Forest fire Risk Forecasting and Post Fire assessment in Odisha
# Spatio-Temporal Deep Learning Framework for Forest Fire Risk Forecasting & Post-Fire Assessment in Odisha

A deep learning and geospatial analytics framework for forecasting forest fire risk and assessing post-fire burn severity in Odisha, India using multi-temporal satellite imagery, GIS analysis, and spatio-temporal neural networks.

## Overview

Forest fires in Odisha represent a major ecological and socio-economic challenge due to the region’s dry deciduous forests, extreme pre-monsoon climatic conditions, and anthropogenic ignition sources. Traditional fire monitoring approaches are largely reactive and spatially limited, making them inadequate for long-term predictive analysis.

This project develops an end-to-end **Spatio-Temporal Deep Learning Framework** integrating:

- Landsat satellite imagery
- Remote sensing spectral indices
- GIS-based spatial analysis
- Statistical correlation analysis
- Deep learning architectures (LSTM & ConvLSTM)

to forecast forest fire risk and perform post-fire burn severity assessment across Odisha.

The framework combines temporal climate-driven modeling with spatial neighborhood learning to generate operationally meaningful fire risk maps.

## Research Objectives

- Develop a multi-year satellite-based fire risk dataset for Odisha (2007–2022)
- Generate spectral indices including NDVI, NBR, dNBR, NDMI, and LST
- Analyze vegetation-fire relationships statistically and spatially
- Compare Standard LSTM and ConvLSTM architectures
- Forecast fire-prone zones for 2023
- Improve prediction quality using adaptive thresholding and Gaussian smoothing
- Design a conceptual Early Warning System (EWS) framework for forest management

## Study Area

The study focuses on the state of Odisha, India, particularly the Eastern Ghats forest belt, including fire-prone districts such as:

- Kandhamal
- Rayagada
- Koraput
- Sundargarh
- Angul
- Kalahandi

These regions experience recurring seasonal forest fires driven by:

- Dry deciduous vegetation
- High pre-monsoon temperatures
- Low humidity
- Anthropogenic ignition sources
- Fuel accumulation

## Datasets Used

### Satellite Data
- Landsat Collection 2 Surface Reflectance
- Landsat 5 TM
- Landsat 7 ETM+
- Landsat 8 OLI

### Fire Data
- NASA FIRMS (MODIS & VIIRS)

### Ancillary Data
- IMD Rainfall Dataset
- SRTM DEM
- Elevation & Slope
- Fire Density Layers

## Spectral Indices Used

| Index | Purpose |
|---|---|
| NDVI | Vegetation health & fuel load |
| NBR | Burned area identification |
| dNBR | Burn severity assessment |
| NDMI | Vegetation moisture estimation |
| LST | Surface thermal stress |

## Methodology

### 1. Satellite Data Processing
- Atmospheric correction
- Cloud masking
- Resampling to 500m resolution
- Temporal compositing
- Multi-band feature stacking

### 2. Statistical & Spatial Analysis
- Pearson correlation analysis
- NDVI–NBR and NDVI–dNBR relationship analysis
- QGIS-based hotspot visualization
- Fire density interpolation

### 3. Deep Learning Framework

#### Standard LSTM
- Temporal sequence modeling
- Pixel-level feature learning
- Climate trend analysis

#### ConvLSTM
- Spatial + temporal feature extraction
- Convolutional recurrent learning
- Spatially coherent fire-risk mapping

### 4. Post-Processing
- Dynamic percentile thresholding
- Gaussian smoothing
- Grid artifact removal
- Spatial calibration

## Deep Learning Architecture

### LSTM Baseline
- Two stacked LSTM layers
- Temporal sequence modeling
- Flattened spatial representation

### ConvLSTM Framework
- 3 stacked ConvLSTM layers
- 3×3 convolution kernels
- Spatio-temporal tensor learning
- Pixel-level fire risk prediction

## Model Performance

| Metric | LSTM | ConvLSTM |
|---|---|---|
| Overall Accuracy | 82.72% | 68.23% |
| Precision | 26.43% | 35.69% |
| Recall | 63.63% | 12.35% |
| F1 Score | 37.35% | 18.35% |
| AUC-ROC | 0.724 | 0.893 |

### Key Findings
- LSTM captured temporal climate patterns effectively
- ConvLSTM produced superior spatial coherence
- ConvLSTM reduced fragmented false-positive predictions
- Advanced thresholding improved operational usability

## Key Contributions

- First long-term spatio-temporal deep learning wildfire framework for Odisha
- Integration of GIS + Remote Sensing + Deep Learning
- ConvLSTM-based forest fire forecasting in Indian tropical forests
- Dynamic thresholding strategy for handling spatial class imbalance
- Operational Early Warning System (EWS) conceptualization

## Technologies Used

### Programming & ML
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn

### Geospatial Tools
- Google Earth Engine (GEE)
- QGIS
- Rasterio
- GeoPandas

### Visualization
- Matplotlib
- Seaborn
- QGIS Layout Manage

## Repository Structure

```bash
├── code/
│   ├── LSTMmodel.ipynb
│   ├── ConvLSTM1.ipynb
│   ├── ConvLSTM2.ipynb
│
├── final thesis/
│   ├── thesis.pdf
│   └── thesis.docx
│
├── presentation/
│   └── presentation.pptx
│
├── sample dataset/
│   ├── fire_density.csv
│   └── sample_outputs.csv
│
├── references/
│   └── research_papers/
│
└── README.md
