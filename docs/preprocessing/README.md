# Data Preprocessing

This directory documents the preprocessing workflow used to prepare multi-source remote sensing data for flood mapping.

The preprocessing pipeline consists of raster alignment, data validation, feature stacking, patch extraction, invalid-pixel handling, and dataset generation in HDF5 format.

## 1. Overview

The objective of preprocessing is to transform heterogeneous geospatial datasets into spatially aligned, consistent, and model-ready inputs.

The main preprocessing steps are:

1. Raster alignment and reprojection.
2. Resampling to a common spatial grid.
3. Construction of a 13-band feature stack.
4. Validation of input data and reference labels.
5. Extraction of fixed-size image patches.
6. Handling of invalid pixels and NoData values.
7. Export of the final dataset in HDF5 format.

## 2. Raster Alignment and Resampling

All input rasters are aligned to a common reference grid defined by the post-event Sentinel-1 VV image (`S1_post_VV`).

The target spatial reference systems are:

- Golestan: EPSG:32640
- Khuzestan: EPSG:32639

The target output grid has a spatial resolution of 10 meters.

Continuous raster variables are resampled using **bilinear interpolation**, while categorical data are resampled using **nearest-neighbor interpolation**.

| Data type | Resampling method |
|---|---|
| Sentinel-1 backscatter (VV, VH) | Bilinear |
| Sentinel-2 spectral bands | Bilinear |
| DEM | Bilinear |
| Slope | Bilinear |
| Reference flood mask | Nearest neighbor |
| Permanent water mask | Nearest neighbor |

All input layers are aligned to the reference raster's coordinate system, pixel size, dimensions, and spatial transform.

## 3. Feature Stack Construction

After spatial alignment, the input layers are combined into a 13-channel feature stack.

The input feature order is:

| Channel | Feature |
|---:|---|
| 1 | Sentinel-1 Post-event VV |
| 2 | Sentinel-1 Post-event VH |
| 3 | Sentinel-1 Pre-event VV |
| 4 | Sentinel-1 Pre-event VH |
| 5 | Digital Elevation Model (DEM) |
| 6 | Slope |
| 7 | Permanent Water |
| 8 | Sentinel-2 B2 (Blue) |
| 9 | Sentinel-2 B3 (Green) |
| 10 | Sentinel-2 B4 (Red) |
| 11 | Sentinel-2 B8 (NIR) |
| 12 | Sentinel-2 B11 (SWIR 1) |
| 13 | Sentinel-2 B12 (SWIR 2) |

The resulting input tensor has the following structure:

`(13, Height, Width)`

The reference flood mask is stored separately as the target label.

## 4. NoData and Invalid-Pixel Handling

Invalid data are handled during raster reading and patch construction to prevent unreliable input values from being used for model training.

The primary NoData value used in the raster datasets is:

`-9999`

The preprocessing code identifies invalid values using raster masks, non-finite values, and the configured NoData value.

A pixel is considered valid only when all 13 input features are valid at that location.

In addition, the reference flood mask must contain valid labels throughout the entire extracted patch.

### Target Label Encoding

The reference flood mask uses the following label encoding:

| Value | Meaning |
|---:|---|
| 0 | Non-Flood |
| 1 | Flood |
| 255 | Ignore / Invalid |

Patches containing invalid reference-mask pixels are rejected.

For input-invalid pixels within otherwise accepted patches, the corresponding target pixels are assigned the ignore label (`255`).

This ensures that invalid input locations are excluded from the supervised learning process.

## 5. Patch Extraction

The spatially aligned rasters are divided into fixed-size patches.

The extraction configuration is:

| Parameter | Value |
|---|---:|
| Patch size | 256 × 256 pixels |
| Stride | 256 pixels |
| Minimum valid input fraction | 90% |
| Number of input channels | 13 |
| Input data type | Float32 |
| Target data type | UInt8 |

Each patch covers a ground area of approximately:

`2.56 km × 2.56 km`

Since the stride equals the patch size, the extraction grid produces non-overlapping patches.

### Patch Acceptance Criteria

A candidate patch is accepted only when:

1. The reference flood mask is valid across the entire patch.
2. The reference mask contains only the valid classes (0 and 1).
3. At least 90% of the patch pixels have valid values across all 13 input channels.

The minimum valid input fraction is configured as:

`MIN_VALID = 0.90`

Patches that do not satisfy these conditions are excluded.

### Edge Handling

When a patch extends beyond the raster boundaries, the missing input areas are padded with the NoData value (`-9999`), while the corresponding target areas are assigned the ignore label (`255`).

## 6. HDF5 Dataset Generation

Accepted patches are stored in HDF5 format to facilitate efficient loading during deep learning experiments.

The generated dataset contains two main arrays:

| Dataset | Description | Shape |
|---|---|---|
| X | Multi-source input features | (N, 13, 256, 256) |
| Y | Reference flood labels | (N, 256, 256) |

Where `N` represents the number of accepted patches.

Additional metadata are stored in the HDF5 file, including:

- Input band names and their order.
- Source raster information.
- Study area identifier.
- Coordinate reference system.
- Spatial transform.
- Raster dimensions.
- Patch size and stride.
- NoData and ignore-label values.
- Input validity requirements.

The extraction process also records the spatial coordinates of each patch, allowing the original geographic location of the samples to be reconstructed.

## 7. Patch Quality Assessment

After patch extraction, the generated dataset is inspected to evaluate its quality and label distribution.

The quality assessment includes:

- Number of accepted patches.
- Distribution of Non-Flood-only, Flood-only, and Mixed patches.
- Flood and Non-Flood pixel proportions.
- Number of ignored pixels.
- Reference-mask validity percentage.
- Input-data validity percentage.
- Per-band validity statistics.

These checks help identify potential data-quality issues before model training.

## 8. Dataset Organization

The preprocessed datasets are organized by study area and processing stage.

The patch datasets are stored in HDF5 format, while the original and aligned raster layers are maintained separately.

The extracted patch coordinates and associated metadata are preserved to support spatial visualization, quality assessment, and reproducibility.

## 9. Notes and Limitations

- The 10-meter output grid does not imply that all source datasets have a native spatial resolution of 10 meters.
- Bilinear resampling changes the sampling grid but does not create new spatial information.
- Nearest-neighbor interpolation is used for categorical layers to preserve their original class values.
- Invalid input pixels are excluded from supervised evaluation through the ignore label (`255`).
- The minimum input validity threshold is 90%, while the reference-mask validity requirement is 100%.
- The exact temporal definition of the permanent-water input should be interpreted according to the source raster used in the final dataset.
- Patch statistics should be reported separately for each study area rather than generalized from a single dataset.
