# 9. Fixed-HOG SVM optimisation framework

Date: 2026-12-10. Status: approved for later investigation; not implemented or tested. Authorisation: learner instructed that HOG must not be changed and requested this framework be committed. This is an assessment-specific decision, not an official syllabus or mastery change.

## Governing constraint and starting point

Retain the existing HOG extraction exactly: RGB 61 x 61 x 3, 9 unsigned orientation bins, 8 x 8 pixels per cell, 2 x 2 cells per block, L2-Hys, no square-root intensity transform, channel_axis=-1, 1,296 features. Do not alter image inputs, descriptor settings or replace HOG with PHOG, multiresolution or rotation-invariant variants. Optimise downstream feature processing and SVC only.

Use the existing seven class IDs [1, 7, 8, 11, 12, 17, 20] and master split (560 training, 70 validation, 70 testing). Confirm saved arrays and labels on resumption.

User-reported historical results (not independently rerun by tutor):

| Configuration | Training (%) | Test (%) |
|---|---:|---:|
| Standardised HOG–RBF SVM baseline | 99.46 | 80.00 |
| Previously tuned HOG–SVM | 100.00 | 81.43 |

Previous tuning selected C=10, gamma=0.001, RBF, with reported training CV accuracy 83.21%. Test improvement is one of 70 observations; do not select subsequent variants using these historical test scores.

## Prioritised experiments

| ID | Pipeline | Hypothesis and limitation |
|---|---|---|
| H0 | Fixed HOG -> StandardScaler -> SVC | Existing control; include tuned control on identical CV folds. |
| H1 | Fixed HOG -> StandardScaler -> PCA -> SVC | Remove redundant dimensions; high variance need not be discriminative. |
| H2 | Fixed HOG -> StandardScaler -> PCA(whiten=True) -> SVC | Decorrelation plus unit component variance may improve distance geometry; small eigenvalues can amplify noise. |
| H3 | Fixed HOG -> StandardScaler -> LDA (SVD) -> SVC | Supervised discriminant projection; at most six components for seven classes; may discard useful nonlinear structure. |

Primary comparison: H0–H3. Candidate PCA dimensions 25, 50, 100, 200 (proposed, not adopted hyperparameters); adjust only within training-fold rank. Compare whitened and unwhitened at matching dimensions. Retune C and gamma on each representation with a comparable, prespecified budget; gamma='scale' changes with representation. SVD LDA is the initial choice for p>N; any alternative shrinkage-based projection must support transform and be justified separately.

Deferred outside the three-candidate time budget unless the learner explicitly authorises expansion: linear SVM-RFE (aggregate multiclass coefficients appropriately), exponential chi-squared or histogram-intersection SVM using original nonnegative HOG without StandardScaler. These are distinct downstream experiments, not mandatory or automatically combined. No claims of algorithmic novelty.

## Evaluation and stopping rule

- Reuse existing stratified 5-fold training CV (shuffle, seed 42), identical folds across candidates. Fit StandardScaler, PCA, whitening, LDA and feature selection inside each fold using a Pipeline. No fitting on validation or test.
- Select using mean CV recognition accuracy and fold variability, not test accuracy. A separate validation set may be used for a predeclared confirmation; do not repeatedly optimise against it. Retain the simpler control if gains are small or unstable. Freeze the selection and retain the original train-only fit for matched comparisons.
- Report percentage correct recognition and row-normalised test confusion matrix (diagonal = class recall); record feature dimension, configuration and training recognition. Plot training recognition curves only for HOG/CAE under the coursework protocol. No loss, reconstruction metrics or extra evaluation metrics unless explicitly required later. Existing training-only sample-size curves do not establish generalisation behaviour.
- The test set has already been inspected for baseline and previous tuning results. Do not treat it as a pristine never-seen holdout or use it for model selection. Evaluate the frozen candidate once and qualify final interpretation accordingly; independent new test data would be needed for a fresh unbiased assessment after repeated test exposure.
- Complete CNN baseline evaluation when learner returns to the computer before running new optimisation experiments. Keep the four-page report and 20-hour core coursework scope. CAE uses its own three-candidate [approved framework](10-cae-svm-optimisation.md), with PCA as the shared comparison.

## Reading candidates and evidence limitations

The following historical sources motivate the proposals; they are not contemporary benchmarks and are not evidence of improvement on our data. Full text, exact locators and publication metadata require verification before report citation. Retain the repository's 2020-onwards contemporary evidence policy; seek contemporary aerial-scene evidence if needed.

- Hariharan, Malik and Ramanan (2012), *Discriminative Decorrelation for Clustering and Classification*, [DOI](https://doi.org/10.1007/978-3-642-33765-9_33). HOG correlation/whitening motivation; PCA whitening is a simplified adaptation, not a reproduction of the paper.
- [HOG dimensionality reduction study candidate](https://doi.org/10.4108/eai.12-2-2019.156590): HOG with PCA/LDA and SVM; confirm metadata and actual experiments before citation. Handwritten digit evidence is indirect.
- Guyon et al. (2002), *Gene Selection for Cancer Classification Using Support Vector Machines*, [DOI](https://doi.org/10.1023/A:1012487302797). Foundational SVM-RFE; different application domain.
- Maji, Berg and Malik (2013), *Efficient Classification for Additive Kernel SVMs*, [publication record](https://pubmed.ncbi.nlm.nih.gov/22392703/). Histogram-specific similarity motivation; verify exact kernel formulation and applicability.

Next: retrieve CNN baseline training/validation/test recognition, training and validation accuracy curves and test-only confusion matrix, then investigate H1–H3 with the fixed HOG features. No experiment or mastery gate is claimed completed by this planning record.
