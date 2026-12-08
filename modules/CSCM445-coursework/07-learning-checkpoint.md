# 7. Learning checkpoint — 2026-12-08

Retrospective consolidation of the visible coursework conversation. Exact boundaries/dates of earlier teaching turns are not all recoverable; dated records distinguish known dates from consolidated earlier material. This is learner-directed assessment work; no official syllabus reorder or timetable change.

| Topic | Evidence | Status |
|---|---|---|
| Image arrays and indexing | Corrected pixels vs channels, slice vs index, np.where tuple | practice |
| Stratified partition | Correct per-class slicing; accumulation and validation outstanding | practice |
| Gradient | M=0 for uniform region; angle undefined correction; nonzero example worked | practice |
| Histograms | Correct magnitude-weighted [80,40,30,0,0,0,0,0,0] | practice |
| Cells and blocks | Initially confused 64 cells with cells/block; corrected isolated exercises | practice |
| Overlap and dimensions | Correct 7 positions, 49 blocks, 1764 features with scaffolding | practice |
| L2 and L2-Hys | Worked examples presented, learner answer pending | active |
| HOG implementation | Tutor verified one descriptor; learner has not implemented full pipeline | not-started |
| SVM/PCA/LDA/CAE/CNN | Coursework plan and lab mappings; mastery not established | not-started |
| Academic report | Research questions, methods, reading list drafted | practice |

Teaching sequence: concrete problem -> numerical example -> explicit operations -> symbol mapping -> derivation -> library implementation -> verification -> limitations -> independent transfer. Reuse established laboratory code where appropriate. Do not reinvent libraries for assessed implementation, and do not skip the mathematics.

## Open mastery gate
Explain HOG and its limitations independently; derive gradients, binning, cell/block counts and normalisation; solve a new rectangular example without scaffolding; implement and verify the full feature extraction and stratified split. No gate passed yet. Next mode: theory/review for normalisation, then programming after the diagnostic is secure. Preserve official K-means implementation/review obligation separately.

## Verification performed by tutor, not learner
2026-12-08: inspected four notebook sources and available low-resolution data; checked labels, counts, range and order; ran single-image HOG with scikit-image 0.26.0, 1296 finite components. No full notebook execution, training, or test results. No raw data or supplied materials copied into public repository.
