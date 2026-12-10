# Aerial land-use scene classification — CSCM445 coursework

Retrospective learning checkpoint, 2026-12-08. This is a dedicated assessment track, not a replacement for the official syllabus or the governed timetable. Follow [AGENTS.md](../../AGENTS.md), [TEACHING_STANDARD.md](../../TEACHING_STANDARD.md) and [MASTERY.md](../../MASTERY.md).

## Purpose
Compare handcrafted and learned feature representations for aerial scene classification. Reuse established lab/library methods, but understand the concrete problem, mathematics, algorithm, implementation, verification and limitations before progressing.

| Model | Representation | Classification task |
|---|---|---|
| 1 | Histogram of Oriented Gradients (HOG) | Seven selected classes; selected SVM |
| 2 | Convolutional autoencoder (CAE) latent features | Same seven classes; selected SVM |
| 3 | End-to-end convolutional neural network (CNN) | All 21 classes |

The seven-class requirement and CNN requirement are supplied coursework requirements; the numbering of HOG versus CAE and shared SVM are our experimental choices. PCA/LDA are optional. No independently verified full-model results are claimed.

## Index
- [Data representation and preparation](01-data-preparation.md)
- [HOG: mathematical foundations and exercises](02-hog-mathematics.md)
- [Block normalisation and next lesson](03-hog-normalisation.md)
- [Notebook adaptation and implementation plan](04-implementation.md)
- [Scientific experiments and academic report](05-experimental-design.md)
- [Contemporary research bibliography and foundational textbook references](06-literature.md)
- [Learning checkpoint and mastery evidence](07-learning-checkpoint.md)
- [Evidence-based SVM classifier selection decision](08-svm-selection.md)
- [Fixed-HOG SVM optimisation framework](09-hog-svm-optimisation.md)
- [Fixed-CAE SVM optimisation framework](10-cae-svm-optimisation.md)
- [CNN optimisation framework](11-cnn-optimisation.md)

## Resume here

**2026-12-10 update:** HOG–SVM and CAE–SVM baseline results have been reported by the learner; CNN baseline evaluation code is prepared but results are pending. Complete CNN evaluation first, then follow the [fixed-HOG](09-hog-svm-optimisation.md), [fixed-CAE](10-cae-svm-optimisation.md) and [CNN](11-cnn-optimisation.md) frameworks: three new candidates per model, nine total (baselines excluded). The earlier checkpoints below are historical, not the current coursework resume target. No new official mastery evidence.

The 2026-12-09 [SVM selection decision](08-svm-selection.md) supersedes the older next-topic recommendation below for this learner-directed coursework track: proceed with SVM theory and implementation after confirming seven-class feature arrays. The older checkpoint is retained as historical evidence, not a current mastery claim.

Calculate the norm of [6, 8, 0], normalise the vector, verify its unit norm, then learn L2-Hys and undertake an unseen integrated HOG exercise. Next complete the stratified partition and feature extraction with the supplied notebook as implementation reference. Do not mark mastery complete yet.

## Source and distribution
Original learning notes and small original teaching snippets only. The supplied coursework brief, university notebooks, datasets and textbook PDFs are intentionally not copied into this public repository; obtain them from the original authorised source. Dataset identity is not yet confirmed. Full-model results reported by the learner are not independently reproduced by the tutor.

## Literature policy
The learner has specified peer-reviewed contemporary research from 2020 onwards, prioritising recent relevant evidence. Older original algorithm papers and textbooks are retained for theory/attribution; historical studies are not contemporary benchmarks. Independent journal reading and critical appraisal are outside the 20-hour core coursework ceiling. See [literature](06-literature.md) for candidate references, selection criteria and appraisal requirements.
