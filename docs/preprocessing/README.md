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


## 6. Data Augmentation

### 6.1 Overview

An adaptive patch-level augmentation strategy was implemented to address the imbalance among flood-related patch groups.

The augmentation procedure consists of two main stages:

1. **Adaptive Oversampling:** Increasing the number of patches in underrepresented flood groups.
2. **D4 Geometric Transformations:** Applying spatial transformations to the selected patches and their corresponding segmentation masks.

The augmentation process is performed independently for each fold and study region.

### 6.2 Adaptive Oversampling

Training patches are categorized into four flood groups:

- Very Low
- Low
- Medium
- High

The group assignments are obtained from the patch-level analysis file.

The median number of patches across non-empty flood groups is used as the reference count. 

For underrepresented flood groups, the target sample count is calculated using the geometric mean of the group's original sample count and the median sample count across non-empty flood groups.

The target count is then rounded up to the nearest integer and limited to a maximum increase of 50% relative to the original group size.

This strategy provides a larger relative increase for smaller groups while preventing excessive oversampling.

The resulting target is limited to a maximum increase of 50% relative to the original group size.

Groups that are not underrepresented retain their original sample counts.

Additional patches are selected through random sampling with replacement. All original patches are preserved, and no original non-flood patches are removed.

### 6.3 D4 Geometric Transformations

Seven non-identity geometric transformations are used, based on the D4 symmetry group of a square:

- Rotations by 90°, 180°, and 270°.
- Horizontal flipping.
- Horizontal flipping combined with rotations of 90°, 180°, and 270°.

The same spatial transformation is applied to both the input image and its corresponding segmentation mask to preserve pixel-level alignment.

No radiometric or spectral transformations are applied.

### 6.4 Fold and Split Integrity

Augmentation is performed exclusively on the training split.

The following rules are enforced:

- All original training patches are retained.
- Additional samples are generated only from training patches.
- Validation and test samples remain unchanged.
- No augmented samples are introduced into validation or test sets.
- Original patch identifiers are preserved through the `source_patch_id` field.

### 6.5 Reproducibility

A fixed random seed of 42 is used.

Deterministic seed generation based on the fold, region, group, and source patch identifiers ensures reproducible sampling and transformation selection across repeated executions.

### 6.6 Output Structure

For each fold, the augmentation procedure generates:

| File | Description |
|---|---|
| `fold_{k}_augmented.h5` | Original and augmented patches |
| `fold_{k}_augmented_manifest.csv` | Metadata for all output samples |
| `fold_{k}_training_manifest.csv` | Training samples and their output indices |

The augmented HDF5 file preserves the original data arrays and includes additional metadata:

- `source_patch_id`
- `is_augmented`
- `split`
- `transform`
- `flood_group`

These fields support sample tracking, split verification, and reproducibility.

---

**Note:** Augmentation is applied after the original spatial cross-validation split has been established. Therefore, the validation and test sets are kept free from augmented training samples.


## 7. HDF5 Dataset Generation

### 7.1 Dataset Structure

The extracted patches are stored in HDF5 format to provide efficient storage and access during model training.

The original HDF5 dataset contains the following arrays:

| Dataset | Description | Shape |
|---|---|---|
| `X` | Input feature patches | `(N, 13, 256, 256)` |
| `Y` | Corresponding segmentation masks | `(N, 256, 256)` |
| `coords` | Spatial coordinates of patches | `(N, 4)` |
| `region` | Study region identifier | `(N,)` |

Where `N` represents the total number of extracted patches.

### 7.2 Data Types

- `X`: Float32
- `Y`: UInt8
- `coords`: Stores the spatial coordinates and dimensions of each patch.
- `region`: Stores the corresponding study region code.

### 7.3 Label Encoding

The segmentation masks use the following encoding:

| Value | Class |
|---|---|
| `0` | Non-Flood |
| `1` | Flood |
| `255` | Ignore / Invalid Pixel |

Pixels labeled as 255 are excluded from the valid segmentation target during model training and evaluation.

### 7.4 Metadata

Additional metadata is stored as HDF5 attributes, including:

- Input band names and source information.
- Coordinate Reference System (CRS).
- Raster transformation information.
- Reference raster dimensions.
- Patch size and stride.
- NoData value.
- Ignore label value.
- Input validity requirements.

### 7.5 Augmented Dataset Storage

Augmented datasets are stored separately for each fold under the `Augmented_Folds` directory.

Each fold contains both original and augmented samples, together with metadata that identifies the source patch, augmentation status, applied transformation, and dataset split.

This organization supports efficient data loading, sample tracking, and reproducible model training.

## 8. Data Normalization

### 8.1 Normalization Method

Z-score normalization is applied independently to each of the 13 input channels.

Normalization formula:

**Normalized Value = (Original Value − Mean) / Standard Deviation**

Where:
- **Original Value:** The initial pixel value.
- **Mean:** The mean of the corresponding input channel.
- **Standard Deviation:** The standard deviation of the corresponding input channel.

### 8.2 Fold-Specific Statistics

Normalization statistics are calculated independently for each cross-validation fold.

For each fold, the mean and standard deviation are computed using only valid pixels from the original training patches.

The calculation excludes:
- Augmented training patches.
- Invalid input pixels.
- Pixels labeled as Ignore (255).

This prevents validation and test data from influencing the normalization statistics.

### 8.3 Invalid Pixel Handling

Invalid input pixels are identified using a shared validity mask based on NoData values, non-finite values, and additional Sentinel-2 quality conditions.

After normalization, invalid input pixels are assigned a value of zero.

A corresponding validity mask is used to exclude invalid pixels from loss computation and evaluation metrics.

### 8.4 Statistics Storage and Reproducibility

The normalization statistics are saved separately for each fold in JSON format:

`norm_stats_per_fold/fold_{k}.json`

These files contain:
- Mean and standard deviation for each input channel.
- Number of valid pixels.
- Number of original training patches used.
- Flood and non-flood pixel counts.
- Source information.

The same fold-specific normalization statistics are shared across the corresponding model experiments to maintain consistent input preprocessing.

## 9. Dataset Organization

The preprocessed datasets are organized by study area and processing stage.

The patch datasets are stored in HDF5 format, while the original and aligned raster layers are maintained separately.

The extracted patch coordinates and associated metadata are preserved to support spatial visualization, quality assessment, and reproducibility.

## 10. Notes and Limitations

- The 10-meter output grid does not imply that all source datasets have a native spatial resolution of 10 meters.
- Bilinear resampling changes the sampling grid but does not create new spatial information.
- Nearest-neighbor interpolation is used for categorical layers to preserve their original class values.
- Invalid input pixels are excluded from supervised evaluation through the ignore label (`255`).
- The minimum input validity threshold is 90%, while the reference-mask validity requirement is 100%.
- The exact temporal definition of the permanent-water input should be interpreted according to the source raster used in the final dataset.
- Patch statistics should be reported separately for each study area rather than generalized from a single dataset.
