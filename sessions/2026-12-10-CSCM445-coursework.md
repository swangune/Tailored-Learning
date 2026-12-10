# CSCM445 coursework — 2026-12-10

- Module: CSCM445 Machine Learning (Thursday governed allocation; learner-directed coursework).
- Session mode: mixed/review.
- Official syllabus order: unchanged; assessment track only.
- Covered: CNN architecture, softmax and categorical cross-entropy; baseline Keras implementation/evaluation code; fixed-HOG downstream optimisation discussion.
- Evidence: learner-reported HOG and CAE baseline results (80% and 60% test recognition respectively); tutor did not rerun models. CNN accuracy and figures not yet supplied. Learner is away from computer.
- Correction: loss is the neural-network training objective, not a requested performance evaluation measure. Preserve recognition-only evaluation and test-only confusion matrices. HOG must not be changed.
- Mastery gate: no independent gate recorded; no official progress advancement.
- Next session mode: programming/verification. Obtain CNN results, then follow the [approved fixed-HOG plan](../modules/CSCM445-coursework/09-hog-svm-optimisation.md). No new optimisation performed.

## Subsequent same-day decision
Selected three downstream optimisation candidates per representation (baseline excluded) due to the learner's time constraint: HOG PCA/whitened PCA/LDA; CAE PCA/spatial pyramid pooling/BoCF. Preserve both feature extractors. Reviewed the difference between conditional downstream CV and independent full-pipeline CV. See [CAE framework](../modules/CSCM445-coursework/10-cae-svm-optimisation.md). No implementation, additional model results or mastery gate evidence.

## CNN optimisation decision
Selected GAP, dropout and training-only right-angle rotation augmentation as the three CNN candidates. Discussed parameter concentration in the dense layers and the need to verify baseline recognition curves before attributing generalisation weaknesses. Nine new candidates across all three families, excluding controls. See [CNN framework](../modules/CSCM445-coursework/11-cnn-optimisation.md). No implementation, new results or mastery gate evidence; next action remains baseline CNN evaluation followed by the approved experiments.
