# Tavna_Project5_GeoAI-Flood-Mapping
Deep Learning-Based Flood Mapping in Iran Using Sentinel-1 SAR

# Deep Learning-Based Flood Mapping in Iran Using Sentinel-1 SAR

## 1. Project Overview

This project aims to develop a deep learning pipeline for flood extent mapping in Iran using Sentinel-1 SAR imagery.

Three semantic segmentation models will be evaluated:
- U-Net
- DeepLabV3+
- SegFormer

## 2. Research Objectives

- Extract flood extent from Sentinel-1 SAR imagery.
- Compare the performance of three deep learning models.
- Investigate the effects of VV, VH, and auxiliary terrain features.
- Evaluate model performance and analyze mapping errors.

## 3. Study Area

The study area and flood event will be selected based on data availability and the quality of reference flood labels.

## 4. Workflow

1. Flood event selection and Satellite data acquisition and creating GitHub
2. SAR preprocessing and quality control
3.Reference flood mask & Auxiliary Features preparation 
4.Dataset preparation and spatial splitting 
5. Model Development & Baseline
6. Model training
7. Model evaluation and error analysis
8. Flood map generation

## 5. Repository Structure

- `docs/` — Project documentation
- `data/raw/` — Original, unmodified datasets.
- `data/processed/` — Final datasets ready for analysis and model training.
- `metadata/` — Data sources and metadata
- `notebooks/` — Exploratory analysis
- `src/` — Main Python code
- `results/` — Model outputs and evaluation results
- `figures/` — Maps and figures

## 6. Data Availability

Large raw datasets will not be stored directly in this repository.
Data sources, acquisition details, preprocessing steps, and reproduction instructions will be documented.

## 7. Project Status

Planning and data preparation.

## 8. Limitations

Limitations and uncertainties will be documented as the project progresses.
