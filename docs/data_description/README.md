# Data Description

## 1. Dataset Overview

This project utilizes a multi-source geospatial dataset for flood extent mapping across two study areas in Iran: Golestan and Khuzestan.

The dataset integrates Synthetic Aperture Radar (SAR) imagery, optical satellite imagery, and topographic information to provide complementary observations of surface conditions and terrain characteristics.

The combined dataset is designed to support binary semantic segmentation of flooded and non-flooded areas using deep learning models.

## 2. Data Sources

Five main data components are used in this project.

### 2.1 Sentinel-1 SAR Imagery

Sentinel-1 Ground Range Detected (GRD) imagery is used to capture surface backscatter information before and after flood events.

Two polarization channels are included:

- **VV:** Vertical transmit, vertical receive.
- **VH:** Vertical transmit, horizontal receive.

Pre-flood and post-flood observations are integrated to capture changes in radar backscatter associated with flooding.

### 2.2 Sentinel-2 Optical Imagery

Sentinel-2 surface reflectance imagery provides complementary spectral information about land surface characteristics.

Six spectral bands are included:

| Band | Description | Spatial Resolution |
|---|---|---|
| B2 | Blue | 10 m |
| B3 | Green | 10 m |
| B4 | Red | 10 m |
| B8 | Near-Infrared (NIR) | 10 m |
| B11 | Short-Wave Infrared (SWIR 1) | 20 m native |
| B12 | Short-Wave Infrared (SWIR 2) | 20 m native |

The optical data complement SAR observations by providing spectral information useful for distinguishing water and other land-cover features.

### 2.3 Digital Elevation Model (DEM)

Elevation information is obtained from Copernicus DEM GLO-30.

The DEM provides topographic information that can help characterize terrain conditions and the spatial distribution of floodwater.

- **Data Source:** Copernicus DEM GLO-30
- **Native Spatial Resolution:** Approximately 30 m
- **Output Grid Spacing:** 10 m

### 2.4 Slope

Slope is derived from the Digital Elevation Model and represents the steepness of the terrain.

It provides additional topographic information that may help characterize areas susceptible to water accumulation and flood propagation.

### 2.5 Permanent Water

Historical surface water information is obtained from the JRC Global Surface Water dataset.

Permanent water information is incorporated as an additional input feature to help distinguish historically water-covered areas from newly inundated regions.

## 3. Input Data Structure

All five data components are integrated into a 13-channel input tensor.

The channel configuration is as follows:

| Channel | Input Feature |
|---:|---|
| 1 | Sentinel-1 After VV |
| 2 | Sentinel-1 After VH |
| 3 | Sentinel-1 Before VV |
| 4 | Sentinel-1 Before VH |
| 5 | Digital Elevation Model (DEM) |
| 6 | Slope |
| 7 | Permanent Water |
| 8 | Sentinel-2 B2 |
| 9 | Sentinel-2 B3 |
| 10 | Sentinel-2 B4 |
| 11 | Sentinel-2 B8 |
| 12 | Sentinel-2 B11 |
| 13 | Sentinel-2 B12 |

The same 13-channel input configuration is used across the selected deep learning architectures to ensure consistency in model comparison.

## 4. Spatial Characteristics

The input datasets are prepared on a common spatial grid for integration and model development.

| Parameter | Value |
|---|---|
| Number of Input Channels | 13 |
| Output Grid Spacing | 10 m |
| Patch Dimensions | 256 × 256 pixels |
| Patch Ground Coverage | 2.56 × 2.56 km |
| Golestan CRS | EPSG:32640 |
| Khuzestan CRS | EPSG:32639 |

**Note:** A 10 m output grid spacing does not necessarily indicate that all source datasets have a native spatial resolution of 10 m. In particular, Copernicus DEM GLO-30 and Sentinel-2 SWIR bands have coarser native resolutions.

## 5. Target Labels

The flood mapping task is formulated as a binary semantic segmentation problem.

The target masks contain the following classes:

| Label | Class |
|---:|---|
| 0 | Non-Flood |
| 1 | Flood |
| 255 | Ignore / Invalid |

The value `255` is reserved for pixels excluded from model supervision and evaluation. It does not represent an additional land-cover class.

## 6. Data Organization

The project datasets are organized according to their source and processing stage within the repository.

The main data categories include:

- Sentinel-1 SAR imagery
- Sentinel-2 optical imagery
- Digital Elevation Model
- Slope
- Permanent Water
- Study area boundaries
- Processed baseline results

Large raster datasets are maintained separately from the GitHub repository due to their storage requirements. The repository provides the corresponding documentation and data organization structure.
