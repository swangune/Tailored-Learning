# 10. Fixed-CAE SVM optimisation framework

Date: 2026-12-10. Status: selected for later investigation; not implemented or tested. Authorisation: learner imposed a maximum of three optimisation candidates due to time constraints and instructed that the recommended selection be committed. Baseline controls do not count towards the three new candidates.

## Fixed representation and research objective

Reuse the existing trained CAE encoder without changing its architecture, weights or reconstruction training objective. Its latent tensor is 16 x 16 x 16 (4,096 activations). Use the same seven classes [1, 7, 8, 11, 12, 17, 20] and 560/70/70 training/validation/test images as HOG. Confirm encoder checkpoint and label alignment before experiments.

Learner-reported baseline: 92.68% training and 60.00% testing recognition, a 32.68 percentage-point gap. These results have not been independently reproduced. Redundancy, sensitivity to spatial arrangement and reconstruction/classification objective mismatch are hypotheses, not established causes.

## Selected candidates (exactly three)

| ID | Pipeline | Purpose |
|---|---|---|
| C0 | Fixed CAE -> flatten -> StandardScaler -> SVC | Existing baseline/control; 4,096 features. |
| C1 | Fixed CAE -> flatten -> StandardScaler -> PCA -> SVC | Statistical dimensionality reduction; common experiment with HOG. |
| C2 | Fixed CAE -> spatial pyramid pooling -> flatten pooled regions -> StandardScaler -> SVC | Aggregate spatial activations while retaining coarse location information. |
| C3 | Fixed CAE -> local descriptors -> K-means vocabulary -> normalised visual-word histogram -> StandardScaler -> SVC | Represent the distribution of learned visual patterns; apply clustering and histogram generation. |

C1: candidate PCA dimensions 25, 50, 100, 200 (proposed search values, not selected hyperparameters); respect training-fold rank. Use the same scaling-before-PCA convention as the HOG comparison. High variance need not imply discriminative value.

C2: use a fixed three-level spatial pyramid with 1 x 1, 2 x 2 and 4 x 4 spatial regions. Pool each channel independently within each region and concatenate in a fixed order. Average pooling is a proposed simple implementation choice, not a reproduction of a max-pooling paper. Dimension = 16(1+4+16) = 336; 91.80% fewer features than flattening. Coarse aggregation can discard useful fine spatial details. Specify pooling operator before fitting; do not add competing pooling variants to the candidate list.

C3: reshape each latent tensor into 256 local descriptors of length 16, maintaining channel alignment. K-means learns a shared vocabulary from training descriptors only (143,360 descriptors over 560 images before CV). Candidate vocabulary sizes 32, 64, 128, with fixed reproducible seed and training-only fit. Assign each local descriptor to its nearest centroid, count assignments per image, divide histogram by 256, then fit the SVM pipeline. Histogram standardisation is for conventional linear/RBF SVC, not histogram-specific kernels. BoCF discards explicit spatial arrangement and its vocabulary may capture nondiscriminative patterns. Record clustering settings and convergence. No supervised labels enter vocabulary fitting.

No additional CAE candidates: whitening, LDA, denoising, sparsity regularisation, new architectures, global pooling variants and more elaborate visual-word encodings are deferred. No retraining for the chosen experiments.

## Evaluation and time budget

- Complete CNN baseline evaluation first; then conduct the three approved HOG and three approved CAE candidates, excluding existing controls. No additional optimisation families without explicit learner approval. Preserve the four-page report and 20-hour core coursework ceiling.
- Use fixed class selection and matched observations, consistent CV folds and comparable limited SVC tuning budgets. Fit all downstream trainable transformations (scalers, PCA, K-means vocabulary) within training folds only. For BoCF fit vocabulary on local descriptors belonging to fold-training images, never on held-out images. Use the separate validation set for predeclared confirmation of selection.
- The encoder was trained on all 560 training images. Downstream CV on its fixed features is conditional on the encoder and is not an independent full-pipeline generalisation estimate. Retraining encoder per fold would be required for full-pipeline CV and is outside this selected budget. Clearly distinguish CV diagnostics from held-out validation performance.
- Select by training CV recognition and stability with validation confirmation; do not use already-inspected test scores to tune. Freeze choices before final test evaluation; acknowledge previous test exposure. Retain baseline if improvements are not convincing.
- Report recognition percentages and training recognition curves for CAE–SVM, row-normalised test confusion matrix only, and feature dimension/configuration as methodological information. No loss/reconstruction metrics. Training-only learning curves cannot establish generalisation. Compare HOG and CAE on matched seven-class task; CNN uses 21 classes and is not directly comparable.

## Academic reading candidates

Contemporary references support the general mechanisms, not the superiority of these exact pipelines. Earlier conversation identified these sources; exact full-text passages and bibliographic details still require verification before report citation. Preserve the repository's 2020-onwards contemporary research policy, with older foundational algorithms identified separately.

- Petrovska et al. (2020), *Deep Learning for Feature Extraction in Remote Sensing: A Case-Study of Aerial Scene Classification*, Sensors 20(14), 3906, [DOI](https://doi.org/10.3390/s20143906): candidate evidence for convolutional feature reduction/aggregation and SVM; pretrained CNN rather than CAE.
- *Multi-scale stacking attention pooling for remote sensing scene classification* (2021), [publisher record](https://www.sciencedirect.com/science/article/pii/S092523122100059X): contemporary candidate for spatial aggregation; not the proposed simple fixed average pyramid.
- He et al. (2015), *Spatial Pyramid Pooling in Deep Convolutional Networks for Visual Recognition*: foundational SPP reference, not contemporary benchmark.
- *Transferring Deep Convolutional Neural Networks for the Scene Classification of High-Resolution Remote Sensing Imagery* (2015), [DOI](https://doi.org/10.3390/rs71114680): historical candidate for convolutional feature encoding; verify exact BoCF procedure before attribution.
- *Remote Sensing Image Scene Classification: Advances and Open Challenges* (2023), [publisher record](https://www.mdpi.com/2673-7418/3/1/7): contemporary review candidate for visual dictionaries and feature encoding; verify exact discussion before citation.

## Resume point

Obtain CNN baseline results, then implement HOG H1–H3 and CAE C1–C3 under the approved scope. No new results, mastery completion or syllabus changes are claimed.
