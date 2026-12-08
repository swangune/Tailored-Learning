# 2. HOG — from pixels to features

A feature is a numerical representation relevant to the problem. Wine data have measured variables; image intensities can be used directly, but HOG describes local intensity changes, orientations and spatial structure. HOG is handcrafted, not trained. It is not a guarantee of dimensionality reduction or information preservation.

## Gradient (original teaching examples)
For grayscale intensity I(r,c), using the unscaled central differences employed in HOG-style gradient calculations:

$$G_c=I(r,c+1)-I(r,c-1),\quad G_r=I(r+1,c)-I(r-1,c)$$
$$M=\sqrt{G_c^2+G_r^2},\quad \theta=\operatorname{atan2}(G_r,G_c)$$

A central finite-difference derivative would divide by 2 times the pixel spacing; the unscaled differences are used here. Row coordinates increase downwards. Gradient points in the direction of increasing intensity, perpendicular to a straight edge. Magnitude describes strength. For zero magnitude direction is undefined (atan2 may return zero by convention).

Example:
```text
10 20 30
40 50 60
70 80 90
```
At centre 50: horizontal 60−40=20; vertical 80−20=60; magnitude sqrt(400+3600)=sqrt(4000)=63.2456; orientation atan2(60,20)=71.565 degrees. Uniform 100 everywhere -> both components and magnitude zero. Another example with all rows [20,50,80] gives Gc=60, Gr=0, magnitude 60, angle 0.

For colour images the scikit-image HOG implementation uses the channel with the largest gradient magnitude at each pixel rather than concatenating three separate HOG vectors. Consult the installed-version documentation/source before reporting exact implementation details.

## Orientation histogram
An ordinary histogram counts values in bins. HOG instead accumulates gradient magnitudes by unsigned orientation. Nine bins cover [0,180) in 20-degree intervals; 180 wraps to zero. Opposite gradient directions are equivalent under unsigned orientation. The simplified teaching calculation assigns each vote to its bin; actual implementations may differ in interpolation/aggregation conventions.

Four pixels: (angle,magnitude) = (10,20), (30,40), (15,60), (50,30). The magnitude-sum vector is [80,40,30,0,0,0,0,0,0]. This is a simplified histogram, not a claim about exact library scaling. Strong gradients contribute more; zero gradients contribute nothing.

A single global histogram loses spatial arrangement. Divide the image into cells to preserve coarse position. Each cell contains neighbouring pixels and contributes K orientation values.

## Hierarchy and feature dimensions
- Pixel: one location with RGB intensities.
- Cell: P_r × P_c pixels, K histogram values.
- Block: B_r × B_c cells, B_r B_c K values.
- Blocks overlap with stride one cell, and are normalised separately.

For R × C spatial pixels, complete cells:
$$N_r=\lfloor R/P_r\rfloor,\quad N_c=\lfloor C/P_c\rfloor.$$

For a block start index i along an axis, last occupied index i+B−1 must not exceed N−1. Therefore i≤N−B. The valid indices 0 through N−B inclusive give N−B+1 positions (assuming at least one block fits). This counts the initial position, not just the movements.

$$N_b=(N_r-B_r+1)(N_c-B_c+1)$$
$$F=N_b B_r B_c K.$$

Coursework example: 61×61 RGB, P=(8,8), B=(2,2), K=9. Floor(61/8)=7 -> 49 complete cells; 441 raw histogram values. Five remaining pixels per dimension do not form complete cells (boundary gradients can still depend on adjacent pixels). Each block has 4 cells, 256 pixels, 36 features. There are (7−2+1)²=36 overlapping positions, hence 36×36=1,296 features. Overlap duplicates cell membership, not identical normalised values in general. RGB channel count is not multiplied into this descriptor length.

| Teaching example | Result |
|---|---|
| 32×32, P=8×8, B=2×2, K=9 | 4×4 cells; 3×3 blocks; 36 per block; F=324 |
| 64×64, same settings | 8×8 cells; 7×7 blocks; 36 per block; F=1764 |
| P=8×8, B=3×3 | 9 cells, 576 pixels, 81 features at K=9 |
| P=4×4, B=2×3 | 6 cells, 16 pixels/cell, 96 pixels/block, 54 features |
| 8 cells along axis, block width 3 | 6 positions, 5 movements |
| 10 cells along axis, block width 4 | 7 positions |

For 64×64 RGB: 4096 pixels and 12288 intensity values. For 61×61 RGB, 1296 vs 11163 values is about 88.39% fewer numerical elements, not necessarily 88.39% less information or storage.

## Verification
RunMe.ipynb saved output gives 1296. Independently on 2026-12-08, scikit-image 0.26.0 on actual sample index 102 produced shape (1296,) with all finite values, using P=(8,8), B=(2,2), K=9, L2-Hys, channel_axis=-1. This is a single-sample smoke test, not a trained classifier.

## Learner evidence
Initially confused cells/blocks, channel count and position/movement count. After isolated exercises correctly answered 6 cells, 16 pixels/cell, 96 pixels/block, 54 features/block, seven positions for 10 cells with width four, 7×7=49 blocks, 49×36=1764 features. Transfer without scaffolding is still required.
