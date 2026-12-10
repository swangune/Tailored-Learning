# 5. Scientific investigation and journal-style report

Provisional title: Comparative Evaluation of Handcrafted and Deep Learning Feature Representations for Aerial Land-Use Scene Classification.

Research question: How do handcrafted, unsupervised learned and supervised learned feature representations influence aerial scene classification under limited training data?

## Required tasks and proposed controlled comparison
- HOG and CAE: same seven classes, same data splits, same SVM classifier family, comparable tuning budget. CAE trained only on appropriate training images for a controlled comparison. Test once after freezing choices.
- CNN: all 21 classes as required. Direct accuracy comparison to seven-class tasks is confounded; optional separate seven-class CNN on matched splits if resources permit.
- Optional PCA/LDA variants for HOG and CAE; retain only if useful. K-means/GMM are possible unsupervised alternatives but labels favour supervised classifiers; full covariance GMM is poorly conditioned when feature dimension exceeds available sample count.
- Baseline vs optimised CNN: vary a limited number of factors, use validation performance and documented selection criteria. Resolution comparison is optional, not required.

| Experiment | Features | Reduction | Predictor |
|---|---|---|---|
| 1A | HOG | None | SVM |
| 1B/C | HOG | PCA/LDA | SVM |
| 2A | CAE | None | SVM |
| 2B/C | CAE | PCA/LDA | SVM |
| 3A/B | CNN baseline/optimised | Integrated | Softmax |

These are proposals, not completed experiments. Seven class identities, hyperparameters, final architectures, hardware and software environment remain open.

## Classifier selection decision (2026-12-09)

See [evidence-based SVM selection](08-svm-selection.md). SVM is the selected common classifier family, not a proven optimum. The earlier exhaustive comparison of classifier alternatives is deferred; kernel and regularisation choices remain open, and a limited alternative baseline may be justified by poor or unstable validation performance. Other experiment rows remain proposals.

## Evaluation and risks
Report accuracy = correct predictions / total, per-class precision/recall/F1, macro F1 and confusion matrix with clear label ordering. Report feature dimensions, training/extraction/inference cost as relevant, CNN/CAE train-validation learning curves and reconstruction loss. Uniform random baselines: 1/7≈14.29%, 1/21≈4.76%. One prediction on the 70-image test set changes accuracy by 1/70≈1.43 percentage points; do not overinterpret small differences. Consider paired comparisons or uncertainty estimates if justified; never tune on test performance. Check spatial correlation, geographic leakage, class selection bias, low resolution and limited sample size. Published scores may use different splits, resolutions, external pretraining or augmentation; no direct leaderboard claims without comparable conditions.

## Academic report
Use IMRaD structure (adapt to assessment instructions): abstract; introduction and related work; mathematical and experimental methods; results; discussion; conclusion; references. Explain feature definitions, equations, implementation choices, reproducibility and limitations. Use relevant academic publications rather than citing tutor explanations. No claim of new algorithm or final performance. Read and verify original papers before making claims. Keep university-specific submission materials outside public repo.

## Research log expectations
Record dataset provenance, class mapping, exact split indices, preprocessing fit scope, model architecture and configuration, random seeds, software versions, metrics, computational conditions and experiment results as they become available. Maintain separate baseline and optimised models. The only measured descriptor result currently is the single-sample HOG shape/finite check.

## 2026-12-10 — Learner-approved optimisation and evaluation scope

See [fixed-HOG SVM optimisation framework](09-hog-svm-optimisation.md). The HOG descriptor is frozen. Prioritise PCA, whitened PCA and LDA before SVM; other alternatives deferred. The learner has explicitly restricted evaluation to recognition percentages, training curves (training and validation accuracy vs epochs for CNN), and row-normalised test confusion matrices. This supersedes the earlier proposals above to evaluate reconstruction loss or additional metrics. Training loss remains required for network optimisation but is not separately evaluated or reported. CNN baseline results pending; no new optimisation run.

## 2026-12-10 — Three-candidate optimisation ceiling

The learner limited the optimisation scope due to time constraints. Use HOG PCA, whitened PCA and LDA (H1–H3), and CAE PCA, spatial pyramid pooling and Bag of Convolutional Features (C1–C3). Existing baselines are controls, not additional candidates. Both extractors remain fixed for these experiments; no CAE retraining. This supersedes earlier optional CAE LDA/whitening and additional HOG variants. See [CAE framework](10-cae-svm-optimisation.md) for evaluation and conditional-CV limitations.

## 2026-12-10 — Complete three-model optimisation scope

CNN candidates: global average pooling, dropout and training-only right-angle rotation augmentation (N1–N3). See [CNN optimisation framework](11-cnn-optimisation.md) for parameter calculations, baseline convergence control, matched training budget/augmentation compute caveat, literature reading candidates and validation-based selection. Nine new candidates total across HOG, CAE and CNN; no combinations or additional families without explicit approval. Baseline CNN results still pending. No additional evaluation metrics.
