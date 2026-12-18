# DEM (Digital Elevation Model)

This directory contains the Digital Elevation Model (DEM) data used in the flood mapping project.

## Data Source
- **Dataset:** Copernicus DEM GLO-30
- **Native Spatial Resolution:** Approximately 30 m

## Processing
- DEM tiles were mosaicked to cover each study area.
- The DEM was resampled to a 10 m output grid using bilinear interpolation.
- The output was clipped to the corresponding study area.
- The exported data were stored in GeoTIFF format.
- NoData pixels were assigned a value of `-9999`.

## Coordinate Reference Systems
- **Golestan:** EPSG:32640
- **Khuzestan (Dezful):** EPSG:32639

## Important Note
Although the output grid has a 10 m pixel spacing, the native spatial resolution of Copernicus DEM GLO-30 is approximately 30 m. Resampling does not add new elevation information or increase the actual spatial resolution.

## Study Areas
DEM data are available for both study areas:
- Golestan 
- Khuzestan 

The GeoTIFF files are stored separately and are not included directly in this repository due to their file size.

