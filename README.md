
# Tavna_Project5_GeoAI-Flood-Mapping

# Multi-Source Deep Learning and Classical Approaches for Flood Mapping in Iran

## 1. Project Overview

This project focuses on developing and evaluating a multi-source flood mapping framework using satellite remote sensing data and deep learning techniques.

The framework integrates Sentinel-1 SAR, Sentinel-2 multispectral imagery, Digital Elevation Model (DEM), slope, and permanent water information to generate flood extent maps.

The study investigates five deep learning configurations and a classical threshold-based approach across flood-affected regions in Iran.

## 2. Research Objectives

- Develop a multi-source flood mapping framework using satellite and terrain data.
- Evaluate different semantic segmentation architectures.
- Investigate the contribution of pre-trained geospatial foundation models to flood mapping.
- Implement and evaluate Otsu-based thresholding as a classical baseline.
- Compare pixel-based and patch-based evaluation strategies.
- Analyze flood detection errors and spatial prediction patterns.
- Assess model generalization using five-fold spatial cross-validation.

## 3. Study Areas

The study focuses on two flood-affected regions in Iran:

- **Golestan Province**
- **Khuzestan Province**

The experiments are based on the 2019 flood events in these regions.

## 4. Data Sources and Input Features

The framework uses multiple remote sensing and auxiliary datasets:

- **Sentinel-1 SAR:** Pre-event and post-event VV and VH polarization bands.
- **Sentinel-2:** Six multispectral bands (B2, B3, B4, B8, B11, B12).
- **DEM:** Digital Elevation Model.
- **Slope:** Terrain slope derived from elevation data.
- **Permanent Water:** Permanent water information used as an auxiliary feature.

The integrated dataset contains **13 input channels** and is divided into **256 × 256 pixel patches**.

Reference flood labels are used for model training and evaluation, with separate handling of ignored pixels.

## 5. Implemented Methods

### 5.1 Deep Learning Models

Five deep learning configurations are implemented:

- **U-Net:** Convolutional neural network for semantic segmentation.
- **DeepLabV3+:** Encoder-decoder segmentation architecture with atrous spatial pyramid pooling.
- **SegFormer:** Transformer-based semantic segmentation architecture.
- **TerraMind-Frozen:** A geospatial foundation model configuration with a frozen pre-trained encoder.
- **TerraMind-Full:** A TerraMind configuration with full fine-tuning.

### 5.2 Classical Approach

- **Otsu Thresholding:** A threshold-based flood detection method using SAR backscatter information, with parameter optimization based on validation data.

## 6. Methodology and Workflow

The project workflow consists of the following stages:

1. Flood event and study area selection.
2. Multi-source satellite and auxiliary data acquisition.
3. Data preprocessing and spatial alignment.
4. Reference flood label preparation.
5. Multi-source data integration and 13-channel dataset construction.
6. Patch generation (256 × 256 pixels).
7. Five-fold spatial cross-validation.
8. Deep learning model development and training.
9. Otsu thresholding implementation and parameter optimization.
10. Model evaluation using pixel-based and patch-based strategies.
11. Flood probability and binary map generation.
12. Spatial error analysis and comparative evaluation.

## 7. Evaluation Metrics

Model performance is assessed using the following metrics:

- **Intersection over Union (IoU)**
- **Dice Score**
- **Precision**
- **Recall**
- **Overall Accuracy (OA)**

Two evaluation strategies are considered:

- **Pixel-Based Evaluation:** Metrics are calculated using aggregated pixel-level confusion matrix counts.
- **Patch-Based Evaluation:** Metrics are calculated for individual patches and then averaged.

The five-fold results are summarized using mean and standard deviation.

## 8. Repository Structure

```text
Tavna_Project5_GeoAI-Flood-Mapping/
├── configs/
├── docs/          # Project documentation
├── data/
│   ├── raw/       # Original datasets
│   └── processed/ # Processed datasets
├── metadata/      # Data sources and metadata
├── src/           # Source code and implementations
├── results/       # Experimental outputs and evaluation results
├── figures/       # Research figures, maps, and visualizations
└── README.md
```

## 9. Results

The project includes:

- Flood probability maps for each implemented method.
- Binary flood extent maps.
- Spatial error maps (TP, TN, FP, FN).
- Comparative visualizations across different methods.
- Pixel-based and patch-based evaluation tables.
- Five-fold cross-validation statistical summaries.
- Reference flood maps for the study areas.

Detailed result descriptions and organization are available in the [results](results/) directory.

Research figures and comparative visualizations are available in the [figures](figures/) directory.

## 10. Data Availability

Due to their size, large raw datasets, processed HDF5 datasets, and model checkpoints are not necessarily included in this GitHub repository.

Data sources, dataset characteristics, preprocessing procedures, and relevant metadata are documented separately.

## 11. Project Status

**Implementation and experimental evaluation completed.**

The project includes multi-source dataset preparation, five deep learning configurations, an Otsu-based classical approach, five-fold spatial cross-validation, quantitative evaluation, and flood map generation.

## 12. Limitations

Potential limitations include:

- Differences in spatial and temporal characteristics of multi-source satellite data.
- Uncertainties in reference flood labels.
- Class imbalance between flooded and non-flooded pixels.
- Generalization limitations across different flood events and geographical regions.
- Differences between pixel-based and patch-based evaluation results.

These limitations should be considered when interpreting the experimental findings.
