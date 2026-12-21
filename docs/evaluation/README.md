# Model Evaluation

## 1. Evaluation Overview

This directory documents the evaluation procedure and test results of the deep learning models developed for flood mapping.

Five models were evaluated:

1. U-Net
2. DeepLabV3+
3. SegFormer (MiT-B2)
4. TerraMind-Frozen
5. TerraMind-Full

The evaluation was conducted using five-fold spatial cross-validation. Each fold has a separate test subset containing 119 patches.

Two complementary evaluation approaches were used:

- **Pixel-based evaluation:** Metrics are calculated after aggregating the confusion-matrix counts across all valid pixels in the test patches.
- **Patch-based evaluation:** Metrics are calculated independently for each patch and then averaged across patches.

These approaches evaluate the same model predictions and test patches, but their aggregation strategies are different. Therefore, their results should be interpreted separately.

## 2. Evaluation Data and Preprocessing

The evaluation uses the prepared flood-mapping dataset containing 13 input channels and a corresponding reference label for each 256 × 256 patch.

The reference labels use the following encoding:

| Label | Meaning |
|---|---|
| 0 | Non-Flood |
| 1 | Flood |
| 255 | Ignore / Invalid |

Before calculating the evaluation metrics, invalid pixels are excluded from the evaluation.

The validity mask accounts for the following conditions:

- Non-finite input values.
- NoData values below -9000.
- Pixels where all six Sentinel-2 bands are zero.
- Pixels where Sentinel-2 B8 is less than or equal to zero.
- Pixels where any Sentinel-2 band is below -0.05.
- Reference pixels labeled as 255.

The model outputs are converted into flood probabilities using the sigmoid function. A probability threshold is then applied to generate binary flood predictions.

## 3. Evaluation Metrics

Five evaluation metrics are used to assess model performance.

Let TP, FP, FN, and TN represent True Positive, False Positive, False Negative, and True Negative, respectively.

| Metric | Formula | Description |
|---|---|---|
| IoU | TP / (TP + FP + FN) | Intersection over Union |
| Dice | 2TP / (2TP + FP + FN) | Dice similarity coefficient |
| Precision | TP / (TP + FP) | Proportion of predicted flood pixels that are actually flood |
| Recall | TP / (TP + FN) | Proportion of reference flood pixels correctly detected |
| OA | (TP + TN) / (TP + FP + FN + TN) | Overall Accuracy |

IoU and Dice measure the spatial agreement between predicted and reference flood areas. Precision and Recall provide additional information about false flood detections and missed flood pixels.

## 4. Pixel-Based Evaluation

In Pixel-based evaluation, the confusion-matrix counts are first aggregated across all valid pixels from the test patches of each fold.

The metrics are then calculated using these aggregated counts.

This approach gives each valid pixel an equal contribution to the overall evaluation, regardless of the patch to which it belongs.

The reported values are the mean and standard deviation across the five folds.

### 4.1 Pixel-Based Test Results

| Model | IoU | Dice | Precision | Recall | OA |
|---|---:|---:|---:|---:|---:|
| U-Net | 0.6876 ± 0.0555 | 0.8139 ± 0.0391 | 0.7394 ± 0.0690 | 0.9092 ± 0.0106 | 0.9496 ± 0.0133 |
| SegFormer | 0.6314 ± 0.1242 | 0.7678 ± 0.1032 | 0.6777 ± 0.1413 | 0.9058 ± 0.0186 | 0.9294 ± 0.0462 |
| DeepLabV3+ | 0.6851 ± 0.0708 | 0.8114 ± 0.0511 | 0.7633 ± 0.1116 | 0.8788 ± 0.0362 | 0.9498 ± 0.0188 |
| TerraMind-Frozen | 0.6992 ± 0.0202 | 0.8228 ± 0.0140 | 0.7570 ± 0.0352 | 0.9031 ± 0.0207 | 0.9533 ± 0.0054 |
| TerraMind-Full | **0.7367 ± 0.0205** | **0.8482 ± 0.0137** | **0.8221 ± 0.0295** | 0.8768 ± 0.0105 | **0.9624 ± 0.0042** |

## 5. Patch-Based Evaluation

In Patch-based evaluation, the metrics are calculated separately for each test patch.

The resulting patch-level metrics are then averaged to obtain the fold-level scores.

This approach gives each evaluated patch an equal contribution to the final average, rather than weighting patches according to their number of valid pixels.

Patches without any reference flood pixels are excluded from the Patch-based averaging procedure (`EMPTY_RULE = "exclude"`).

The reported values represent the mean and standard deviation across the five folds.

### 5.1 Patch-Based Test Results

| Model | IoU | Dice | Precision | Recall | OA |
|---|---:|---:|---:|---:|---:|
| U-Net | **0.5746 ± 0.0160** | **0.6581 ± 0.0156** | **0.6733 ± 0.0358** | 0.7307 ± 0.0307 | 0.9146 ± 0.0127 |
| SegFormer | 0.5591 ± 0.0120 | 0.6348 ± 0.0165 | 0.6306 ± 0.0394 | 0.7229 ± 0.0479 | 0.9028 ± 0.0249 |
| DeepLabV3+ | 0.5470 ± 0.0104 | 0.6221 ± 0.0224 | 0.6564 ± 0.0338 | 0.6732 ± 0.0514 | 0.9083 ± 0.0092 |
| TerraMind-Frozen | **0.5755 ± 0.0093** | **0.6644 ± 0.0094** | **0.6910 ± 0.0259** | **0.7313 ± 0.0356** | 0.9021 ± 0.0158 |
| TerraMind-Full | 0.5719 ± 0.0075 | 0.6486 ± 0.0093 | 0.6831 ± 0.0181 | 0.6888 ± 0.0319 | **0.9188 ± 0.0115** |

## 6. Comparison of Pixel-Based and Patch-Based Evaluation

Pixel-based and Patch-based evaluation provide two different perspectives on model performance.

In Pixel-based evaluation, all valid pixels are considered together. Consequently, patches containing more valid pixels have a greater influence on the final metrics.

In Patch-based evaluation, each eligible patch contributes equally to the average. This makes the evaluation more sensitive to differences in performance between individual patches.

Therefore, the two approaches can produce different model rankings and metric values.

For this project, both approaches are reported to provide a more comprehensive assessment of flood-mapping performance.

## 7. Thresholding

The model outputs are converted into binary predictions by applying a threshold to the sigmoid probabilities.

The evaluation implementation includes the following candidate thresholds:

- 0.5
- 0.6
- 0.7
- 0.8
- 0.9

The threshold-selection configuration uses Dice as the selection metric (`SELECT_BY = "Dice"`).

The results reported in this document correspond to the threshold 0.5 outputs supplied for the five models. They should not be interpreted as results obtained using a separately optimized threshold for each model.

## 8. Interpretation of Results

The evaluation results reveal differences between the models depending on the aggregation approach.

### Pixel-Based Findings

TerraMind-Full achieves the highest mean IoU (0.7367), Dice (0.8482), Precision (0.8221), and Overall Accuracy (0.9624) among the five evaluated models.

U-Net and DeepLabV3+ also achieve competitive results, with mean Dice scores of 0.8139 and 0.8114, respectively.

### Patch-Based Findings

TerraMind-Frozen achieves the highest mean IoU (0.5755), Dice (0.6644), Precision (0.6910), and Recall (0.7313).

U-Net achieves comparable performance, with a mean IoU of 0.5746 and Dice of 0.6581.

TerraMind-Full achieves the highest Overall Accuracy (0.9188) in Patch-based evaluation.

### Overall Interpretation

The difference between Pixel-based and Patch-based results demonstrates the importance of considering both pixel-level aggregation and patch-level consistency.

TerraMind-Full performs particularly well in the Pixel-based evaluation, whereas TerraMind-Frozen and U-Net show competitive results in the Patch-based evaluation.

Consequently, model performance should not be judged using a single metric or evaluation approach alone.

---

## 9. Notes and Reproducibility

- All reported results are based on five folds.
- Each fold contains 119 test patches.
- The reported tables contain mean and standard deviation across the five folds.
- The Patch-based evaluation excludes patches without reference flood pixels.
- The reported test results use a probability threshold of 0.5.
- Invalid pixels and ignored reference labels are excluded from metric calculations.

**Implementation verification note:** Before publishing the repository, verify that the final evaluation script selects `split == "test"` when generating the reported test metrics. One of the supplied code versions contained a `split == "validation"` filter, whereas the supplied execution results identify the evaluated subset as Test.
