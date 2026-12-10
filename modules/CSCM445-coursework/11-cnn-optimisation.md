# 11. CNN optimisation framework

Date: 2026-12-10. Status: selected for later investigation; not implemented or evaluated. Authorisation: learner requested research and then explicitly requested a commit. Three new candidates only, excluding the baseline. This is a coursework decision, not an official syllabus or mastery change.

## Baseline and research objective

Use all 21 classes and existing stratified partition: 1,680 training, 210 validation, 210 testing images, RGB 61 x 61 x 3, pixel values divided by 255. Baseline: Conv2D(32, 3x3, ReLU, valid), MaxPooling2D(2x2), Conv2D(64, 3x3, ReLU, valid), MaxPooling2D(2x2), Flatten, Dense(64, ReLU), Dense(21, softmax). Adam, sparse categorical cross-entropy, 10 epochs, batch size 64, seed 42. Confirm actual notebook configuration and saved baseline history on resumption. Architectural principles follow James et al. (2023), section 10.3.3, Figure 10.8, pp. 410–411.

Analytical parameter count: convolutional layers 896 + 18,496 = 19,392; dense layers 692,288 + 1,365 = 693,653; total 713,045. Approximately 97.28% of trainable parameters are in the dense layers. This motivates investigating generalisation and parameter efficiency, but is not evidence of overfitting. Baseline recognition results and curves are still pending.

## Selected candidates

| ID | Modification relative to N0 | Hypothesis | Trainable parameters |
|---|---|---|---:|
| N0 | Existing baseline CNN | Control | 713,045 |
| N1 | Replace Flatten with GlobalAveragePooling2D; retain Dense(64) and Dense(21) | Reduce parameter count and sensitivity to feature position | 24,917 |
| N2 | Add Dropout(0.3) after Dense(64), before softmax | Regularise learned representation without reducing inference capacity | 713,045 |
| N3 | Right-angle rotations of training images only | Improve orientation robustness through increased training diversity | 713,045 |

N1: average each of the 64 feature maps of size 13 x 13 over its 169 spatial locations. Output length 64, dense hidden parameters 64*64+64=4,160, output 64*21+21=1,365; total 19,392+4,160+1,365=24,917 (96.51% reduction). No convolution changes. GAP discards explicit spatial arrangement and may be overly restrictive for shallow feature maps. Parameter reduction is analytical, not measured recognition improvement.

N2: dropout probability p=0.3 is a proposed fixed starting choice. For activation h_j, use independently sampled mask m_j ~ Bernoulli(1-p) during training, with scaled activation m_j*h_j/(1-p); dropout disabled during inference. This may harm an underfitting model. Do not add a rate grid or combine with N1 within the three-candidate budget.

N3: retain original images and rotate by 90, 180 and 270 degrees using exact array rotations (no interpolation). Verify label-preserving assumptions and correct image axes. Preserve labels, shuffle training only. This gives 6,720 transformed observations, not independent images. Keep the 210 validation and 210 test images unchanged. Apply augmentation after partitioning to avoid leakage.

## Training control, selection and stopping

- Complete baseline evaluation first: training/validation/test recognition, training and validation accuracy versus epochs, row-normalised test confusion matrix. Do not infer overfitting from parameter count alone.
- Retain identical original split, normalisation, class order, optimizer, loss, batch size and reproducible initialization policy across candidates; train each variant independently from scratch, one intervention at a time. If the original 10-epoch baseline is still improving, establish a sufficiently trained control using training and validation accuracy before comparing variants. Specify a limited common training budget and selection rule in advance, not based on test results.
- Augmented training changes updates per epoch (at batch 64: approximately 27 vs 105 for full original versus expanded data). Equal epochs do not imply equal optimisation effort. Record epochs, updates and compute; prefer comparable optimizer-step budgets when isolating augmentation, or explicitly acknowledge unequal compute. Compare final training recognition on the original unaugmented training set. The in-training accuracy for N3 is on augmented observations; label this in plots, and do not mistake it for original-image recognition.
- Use validation recognition for model selection (fixed final epoch or a prespecified accuracy-based checkpoint rule consistently applied). No test-based hyperparameter selection. Freeze configuration before final test evaluation; qualify interpretation because baseline test exposure is already part of the project protocol. Keep baseline if improvements are unconvincing.
- Report only requested recognition percentages, training/validation accuracy curves and percentage-normalised test confusion matrix. Loss remains a training objective, not a separate evaluation metric. Feature dimensions and parameter count are methodological facts, not additional performance metrics.
- Keep the four-page report and 20-hour core coursework budget. No additional CNN candidate families, extensive hyperparameter searches, deeper models, transfer learning, attention or combinations unless explicitly authorised. No model retraining performed for this plan.

## Academic reading candidates

These references were identified in the discussion as supporting the mechanisms, not superiority of these specific architectures. Exact publication details, full-text evidence and numerical table values must be rechecked before formal report citation. Follow the contemporary (2020 onwards) peer-reviewed research policy; retain textbook references for theory.

- *A Lightweight Convolutional Neural Network Based on Hierarchical-Wise Convolution Fusion for Remote-Sensing Scene Image Classification* (2022), Remote Sensing 14(13), 3184, [DOI](https://doi.org/10.3390/rs14133184): GAP and lightweight classification head. Different convolutional architecture.
- Zhang et al. (2020), *Training Convolutional Neural Networks with Multi-Size Images and Triplet Loss for Remote Sensing Scene Classification*, Sensors 20(4), 1188, [DOI](https://doi.org/10.3390/s20041188): dropout ablation, candidate locator Table 5; ResNet18-based experiment, not our baseline. Verify table and bibliographic attribution.
- Petrovska et al. (2020), *Deep Learning for Feature Extraction in Remote Sensing: A Case-Study of Aerial Scene Classification*, Sensors 20(14), 3906, [DOI](https://doi.org/10.3390/s20143906): candidate augmentation evidence; verify transformations and experimental setting.
- *Improving remote sensing scene classification using quality-based data augmentation* (2023), International Journal of Remote Sensing, [DOI](https://doi.org/10.1080/01431161.2023.2184213): augmentation evidence candidate; not an exact reproduction of their method.
- James et al. (2023), *An Introduction to Statistical Learning with Applications in Python*, sections 10.3.3–10.3.4 and 10.7.3: architectural principles, augmentation and dropout theory.

## Complete scope and resume point

| Candidate | HOG (fixed extractor) | CAE (fixed encoder) | CNN (retrain) |
|---|---|---|---|
| 1 | PCA | PCA | GAP |
| 2 | Whitened PCA | Spatial pyramid pooling | Dropout |
| 3 | LDA | Bag of Convolutional Features | Rotation augmentation |

Nine new candidates total, excluding controls. HOG and CAE use matched seven-class observations; CNN uses 21 classes, so accuracy comparisons are not directly matched. First obtain CNN baseline results, then implement the approved candidates within budget, compare validation-based selections and report frozen final results. No new empirical or mastery claims.
