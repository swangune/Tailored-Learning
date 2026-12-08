# 4. Notebook reuse and implementation plan

Source inspection (2026-12-08): RunMe.ipynb (12 cells), Notebook.ipynb (17), Notebook 2.ipynb (28), Notebook 4 (53). These are supplied local lab materials; no source notebook or embedded outputs are redistributed.

| Source | Relevant method |
|---|---|
| RunMe | HOG descriptor and visualisation, raw RGB plotting |
| Lab 2 | Euclidean distance, K-means, Gaussian mixtures, EM |
| Lab 3 | Linear regression, PCA, LDA, SVD, explained variance |
| Lab 4 | SVC, scaling, stratified CV/pipelines, dense networks, CNNs, convolutional autoencoders, early stopping/checkpoints |

RunMe uses an image at index 102, cells 8×8, blocks 2×2, channel axis 2 and visualisation. It has an undefined label_fine reference in the plot title (use the loaded label variable instead), and its per-class plotting loop assumes contiguous class order; confirmed true only for current original labels, not after shuffling. Close figures when plotting many. A HOG visualisation is for interpretation, not the classifier input.

Minimal adapted example (one sample smoke-tested, full batch not executed):
```python
from skimage.feature import hog
from skimage import __version__ as skimage_version
import numpy as np
X = np.load("DS_Xdata.npy", mmap_mode="r")
Y = np.load("Ydata.npy").ravel()
params = dict(orientations=9, pixels_per_cell=(8,8),
              cells_per_block=(2,2), block_norm="L2-Hys",
              channel_axis=-1)
feature = hog(X[102], **params)
assert feature.shape == (1296,)
assert np.isfinite(feature).all()
# For visualisation only:
feature, visualisation = hog(X[102], visualize=True, **params)
```

Extract features for each partition; expected feature matrices for seven classes (560,1296), (70,1296), (70,1296). For all 2100 images (2100,1296), if needed. Store parameters, version, label mapping and split indices with any cached features.

## SVM adaptation
Reuse Lab 4: train/test splitting, StandardScaler, SVC, Pipeline, StratifiedKFold and GridSearchCV. The Wine exercise loads full data, splits, fits scaler on training only, transforms both sets, fits multiclass SVC, scores test labels and compares ground truth/prediction scatter plots. Do not confuse a 2D visualisation with all input features.

Proposed starting pipeline (not trained):
```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
model = make_pipeline(StandardScaler(), SVC(kernel="rbf"))
# model.fit(F_train, y_train)
# use validation for selection; test only after freezing the configuration.
```
Evaluate whether standardising already block-normalised HOG helps, rather than assuming it is necessary. Fit scaler and dimensionality reduction inside CV pipelines to prevent leakage. For seven classes LDA can yield at most six discriminant components (subject to rank). PCA is unsupervised variance preservation; LDA is supervised class separation. Optional reduction, not a requirement.

## CAE adaptation
Lab 4 uses grayscale Fashion-MNIST denoising autoencoders (noisy input, clean target) and BCE/MSE comparisons. Start with ordinary reconstruction of RGB images. Scale intensities consistently, e.g. float32 /255 for neural networks. Encoder z=f_theta(X); decoder X_hat=g_phi(z); minimise mean squared pixel error over training images. Extract latent features with a separate encoder model and flatten as appropriate for SVM. Reconstruction quality does not imply discriminative quality.

For same-padded pooling with stride two, 28→14→7→14→28 works in the lab; 61→31→16→32→64 does not match the target. Explicitly choose and test crop/padding or a different architecture. Three output channels required. Validate reconstruction shape and feature shape before training. Fit on training only; validation loss guides early stopping; don't use test images as validation. No architecture selected yet.

## CNN adaptation
Reuse Lab 4 convolution/pooling, dense classifier, loss, optimisation and early stopping patterns. 61×61×3 input, 21 output probabilities, integer labels with sparse categorical cross-entropy (or one-hot with categorical cross-entropy). Compare controlled configurations on validation data rather than the lab's test-score-driven selection. Keep test independent. Record seeds, versions, model parameter counts, runtime and hardware.

## Implementation status
Dataset metadata and one HOG descriptor verified. Full split accumulation, all feature extraction, classifier fitting, PCA/LDA, CAE/CNN architecture and training, result plots and evaluation are pending. Do not present laboratory results as coursework results.
