# 1. Data representation and preparation

## Concrete problem
Each observation is an RGB aerial scene with one class label. Predict its land-use category: supervised multiclass image classification, not object detection (no bounding boxes). Training minimises a learning objective; validation selects configurations; held-out testing estimates generalisation. Overfitting is learning training-specific patterns that do not transfer.

## Dataset
The coursework describes 2,100 scenes, 21 classes, 100 per class, paired high-resolution (2100,242,242,3) and low-resolution (2100,61,61,3) arrays. Original resolution stated as one foot per pixel; the physical footprint after resizing is not established. On 2026-12-08, direct inspection of the available low-resolution files confirmed:

- DS_Xdata.npy: shape (2100,61,61,3), int32, minimum 0, maximum 255.
- Ydata.npy: shape (2100,1), int32, labels 0–20, exactly 100 of each; labels currently ordered in contiguous groups of 100.
- High-resolution data not available for independent inspection.

Use notation $X_{s,r,c,k}$: position in sequence, row, column, colour channel. RGB channels k=0,1,2. A pixel is a spatial location with three intensities, not three pixels. Per low-resolution scene: 61×61=3,721 pixels; 3,721×3=11,163 intensity values. Entire array: 7,814,100 pixels, 23,442,300 intensities. Shape describes axis lengths; index selects an element, slice retains a dimension.

```python
import numpy as np
X = np.load("DS_Xdata.npy")
Y = np.load("Ydata.npy")
image = X[102, :, :, :]  # one scene, (61,61,3)
pixel = X[102, 0, 0, :]  # three intensities
labels, counts = np.unique(Y, return_counts=True)
category_indices = np.where(Y == 5)[0]
```

For a 2D label array np.where returns a tuple of row and column index arrays; [0] selects row indices, not class 0 or the first observation. Flatten labels for sklearn with Y.ravel().

## Shuffling and partitions
Shuffling must preserve correspondence between image and label (and paired resolutions). Use a common permutation of sample indices, not separate random permutations of each array. A pseudorandom generator evolves internal state from a seed; the seed makes a sequence reproducible, not the sample count. Simple random shuffling followed by slicing does not guarantee balanced classes.

Worked approach:
```python
rng = np.random.default_rng(42)
indices = rng.permutation(X.shape[0])
X_shuffled, Y_shuffled = X[indices], Y[indices]
train_end = int(.8 * len(indices))
val_end = train_end + int(.1 * len(indices))
# X_shuffled[:train_end], X_shuffled[train_end:val_end], X_shuffled[val_end:]
# Apply the same slices to Y_shuffled.
```

Prefer stratification: 100 samples per class -> 80 train, 10 validation, 10 test. Seven classes give 560/70/70; all 21 give 1680/210/210. Select seven classes from one master partition so samples are consistent across experiments.

The following is a teaching scaffold, not a verified complete pipeline:
```python
rng = np.random.default_rng(42)
for label in np.unique(Y):
    category_indices = np.where(Y == label)[0]
    shuffled_indices = rng.permutation(category_indices)
    train_indices = shuffled_indices[:80]
    val_indices = shuffled_indices[80:90]
    test_indices = shuffled_indices[90:]
    # TODO: accumulate across categories; shuffle each combined subset.
```

Do not overwrite each class's indices without accumulation. Verify disjointness, exhaustive coverage, expected counts, matching image-label indices and reproducibility. Save split indices and class mapping. If geographic overlap or correlated locations exist, investigate grouped splitting before relying on random splits. Fit all learned preprocessing (scaler/PCA/LDA/encoder) on training data only, using validation for selection. Fixed HOG itself is deterministic; choose hyperparameters without test leakage.

## Evidence and open questions
Learner correctly used np.unique and classwise slicing after correction; index-versus-slice and tuple semantics were repaired. Full independent partition implementation and verification are outstanding. Seven classes not yet selected. No class names or provenance asserted without confirmation.
