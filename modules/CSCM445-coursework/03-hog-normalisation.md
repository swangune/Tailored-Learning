# 3. Block normalisation — active lesson

Two regions may contain the same edge but have different contrast: intensities 40→80 versus 80→160, gradient magnitudes 40 and 80. We want classification to depend less on uniform contrast scaling and more on the relative pattern.

If I'=aI+b, with a>0 and no clipping/nonlinearity, additive offset cancels in central differences:
$$G'_c=aG_c,\quad G'_r=aG_r.$$
$$M'=\sqrt{a^2G_c^2+a^2G_r^2}=aM.$$
Direction is preserved. Histogram votes scale by a. L2 normalisation removes this uniform scaling in exact arithmetic for nonzero vectors.

## Worked example
v_A=[3,4], v_B=[6,8]=2v_A.
Norm A=sqrt(9+16)=5; norm B=sqrt(36+64)=10.
A/5=[0.6,0.8]; B/10=[0.6,0.8].
Norm of either normalised vector=sqrt(0.36+0.64)=1.

General:
$$\|v\|_2=\sqrt{\sum_i v_i^2},\quad \hat v=v/\|v\|_2.$$
For a block of 36 components with numerical stabilisation:
$$u_i=\frac{v_i}{\sqrt{\sum_j v_j^2+\epsilon^2}}.$$
Epsilon prevents division by zero; the stabilised norm is not exactly one in general. A zero block stays zero.

## Next lesson (not yet mastered)
scikit-image defaults to L2-Hys: L2 normalise, clip each component at 0.2, then L2 normalise again. This limits dominance of a few large gradient bins. It does not guarantee invariance to shadows, saturation, rotations or arbitrary illumination changes. Overlapping blocks provide multiple local contrast contexts. See Dalal & Triggs and the scikit-image API in the bibliography.

**Resume question:** v=[6,8,0]. Calculate its Euclidean norm, its normalised components, then the norm of the normalised vector. Ignore epsilon for this nonzero example. Next reconstruct the complete HOG process on an unseen rectangular image without prompts, explain a limitation, and implement/verify the library call.

No learner answer to the current normalisation question has been recorded yet.
