# Permanent Water

This directory contains the permanent water layers used as an input feature in the flood mapping project.

## Data Source
- **Dataset:** JRC Global Surface Water v1.4
- **Image Collection:** `JRC/GSW1_4/YearlyHistory`
- **Reference Year:** 2018
- **Band:** `waterClass`

## Processing
- The 2018 annual water classification layer was selected.
- Only pixels classified as permanent water (class 3) were extracted.
- A binary permanent water mask was generated:
  - `1`: Permanent Water
  - `0`: Non-Permanent Water
- The resulting layer was clipped to the corresponding study area.
- The output was exported in GeoTIFF format at a 10 m grid spacing.

## Coordinate Reference Systems
- **Golestan:** EPSG:32640
- **Khuzestan (Dezful):** EPSG:32639

## Important Note
Only the permanent water class from the 2018 annual classification was used. Seasonal water and other water classification categories were not included.

## Study Areas
Permanent water data are available for both study areas:
- Golestan 
- Khuzestan 

The GeoTIFF files are stored separately and are not included directly in this repository due to their file size.

