# Study Areas

## 1. Overview

This project investigates flood mapping using multi-source remote sensing data and deep learning across two flood-affected regions in Iran: Golestan Province in northeastern Iran and Khuzestan Province in southwestern Iran.

The selected study areas include multiple geographical locations with different environmental and topographic characteristics, providing an opportunity to evaluate flood mapping methods across diverse landscapes.

## 2. Golestan Study Area

**Location:** Golestan Province, northeastern Iran.

The Golestan study area covers three main geographical regions:

- **Gomishan**
- **Aq Qala**
- **Bandar Torkaman**

These areas experienced significant flooding during the 2019 flood events. Their low-lying terrain and floodplain characteristics make them relevant for investigating flood extent mapping using satellite imagery.

- **Province:** Golestan
- **Flood Event:** 2019
- **Coordinate Reference System:** WGS 84 / UTM Zone 40N (EPSG:32640)

## 3. Khuzestan Study Area

**Location:** Khuzestan Province, southwestern Iran.

The Khuzestan study area covers the following geographical regions:

- **Southern Dezful**
- **Northern Ahvaz**

This region provides a second geographical case study for evaluating the performance of flood mapping approaches under different environmental and topographic conditions.

- **Province:** Khuzestan
- **Flood Event:** 2019
- **Coordinate Reference System:** WGS 84 / UTM Zone 39N (EPSG:32639)

## 4. Study Area Boundaries

The geographical boundaries of the study areas are provided as GeoJSON files.

| Study Area | Covered Regions | Boundary File | CRS |
|---|---|---|---|
| Golestan | Gomishan, Aq Qala, Bandar Torkaman | `golestan.geojson` | EPSG:4326 |
| Khuzestan | Southern Dezful, Northern Ahvaz | `dezful.geojson` | EPSG:4326 |

These boundary files define the Areas of Interest (AOIs) used for satellite data acquisition and geospatial data preparation.

## 5. Role in the Experimental Framework

Both study areas are used to evaluate the performance of the flood mapping framework across different geographical settings.

They provide the spatial basis for:

- Satellite data acquisition and preparation.
- Multi-source geospatial data integration.
- Flood and non-flood patch preparation.
- Deep learning model training and evaluation.
- Comparison of traditional and deep learning-based flood mapping methods.

## 6. Data Organization

The study area boundary files are available in the repository under:

`data/raw/study_areas/`

Large satellite imagery and raster datasets are maintained separately due to their storage requirements.
