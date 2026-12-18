# Slope

This directory contains the slope data derived from the Digital Elevation Model (DEM) for the flood mapping study areas.

## Data Source
- **Source:** Copernicus DEM GLO-30
- **Native Spatial Resolution:** Approximately 30 m

## Processing
- Slope was calculated using the `ee.Terrain.slope()` function in Google Earth Engine.
- The calculation was performed on the native DEM grid before resampling.
- The resulting slope data were resampled to a 10 m output grid using bilinear interpolation.
- The output was clipped to the corresponding study area.
- The exported data were stored in GeoTIFF format.
- NoData pixels were assigned a value of `-9999`.

## Coordinate Reference Systems
- **Golestan:** EPSG:32640
- **Khuzestan (Dezful):** EPSG:32639

## Important Note
Although the output grid has a 10 m pixel spacing, the slope data are derived from a DEM with an approximately 30 m native spatial resolution. Resampling does not introduce additional terrain information or increase the actual spatial resolution.

## Study Areas
Slope data are available for both study areas:
- Golestan 
- Khuzestan 

The GeoTIFF files are stored separately and are not included directly in this repository due to their file size.

