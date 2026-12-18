# Sentinel-2 Optical Imagery

This directory contains Sentinel-2 optical imagery used as input data for the flood mapping project.

## Study Areas and Acquisition Dates

| Case Study | Study Area | Acquisition Date | Description |
|---|---|---|---|
| Golestan | Gomishan, Aq Qala, and Bandar Torkaman | 2019-03-06 | Single image |
| Khuzestan | Southern Dezful and Northern Ahvaz | 2019-02-20 and 2019-03-07 | Mosaicked image |

## Spectral Bands

Six Sentinel-2 bands were used:

| Band | Description | Original Resolution |
|---|---|---|
| B2 | Blue | 10 m |
| B3 | Green | 10 m |
| B4 | Red | 10 m |
| B8 | Near Infrared (NIR) | 10 m |
| B11 | Short-Wave Infrared (SWIR) | 20 m |
| B12 | Short-Wave Infrared (SWIR) | 20 m |

B11 and B12 were resampled to 10 m during preprocessing.

## Data Characteristics
- Satellite: Sentinel-2
- Product: Level-2A Surface Reflectance
- Format: GeoTIFF (.tif)
- Number of Bands: 6
- Final Spatial Resolution: 10 m
- CRS: (Golestan: EPSG:32640, Khuzestan:EPSG:32639)

**Note:** Original imagery files are hosted externally due to their large file sizes.
