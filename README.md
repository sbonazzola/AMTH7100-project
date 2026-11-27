**Adaptive frequency sets for Hartley-domain kernel density estimation**

Course project for *Harmonic Analysis on Graphs and Applications to Empirical Modeling* (Yale, Fall 2026, Prof. Ronald R. Coifman).

> **Status:** in progress.

---

## The idea

To compute **local density** at every point of a point cloud, where $\chi$ is a kernel that tappers off the contribution of further away points.

$$
\rho_i = \sum_j w_j\, \chi(\mathbf x_i - \mathbf x_j).
$$

However, this method of pairwise point differences is expensive for dense datasets.

The sum is a convolution, so it can be computed in the frequency domain instead:
1. Transform the point cloud (here with the real-valued Hartley transform).
2. Multiply by the kernel's spectrum.
3. Transform back.

The cost becomes $O(NM)$, where $M$ is the number of frequencies. In matrix form, this replaces the $N \times N$ kernel matrix with a rank-$M$ factorization.

The usual choice of frequencies is a large uniform grid, fixed in advance. **This project asks how many frequencies a density actually needs, which ones, and where they should live.** It uses tools from adapted time–frequency analysis (Coifman–Meyer–Wickerhauser):
- entropy as an effective number of coefficients
- keeping the largest coefficients
- the statistical best basis
- best-basis search over adaptive partitions

## Scope

**Setting:** 2D point clouds (the benchmark datasets distributed with [CLUEstering](https://github.com/cms-patatrack/CLUEstering)); Gaussian and flat kernels; Python/NumPy prototype. Cost is reported as operation counts. Runtime is checked by plugging the chosen frequencies into the existing C++ CLUEstering code.

**Core questions**

1. **How many frequencies?** Measure the information in the density (energy maps, entropy), and separate the two things that set the count:
   - *the kernel:* a smooth kernel's spectrum decays fast, so it needs few frequencies; a hard edge decays slowly and rings when cut off (Gibbs)
   - *the data:* how the point cloud's energy spreads across frequencies
2. **Which frequencies?** Compare ways of choosing one global frequency set, by density error vs. number of frequencies:

   | Method | Frequency set |
   |---|---|
   | Uniform grid | the baseline's fixed grid |
   | Tuned grid | spacing from the no-aliasing condition, cutoff from the kernel's spectral decay |
   | Per-dataset top energy | each dataset's largest coefficients (an oracle: the best possible selection) |
   | Ensemble top energy | chosen once on training datasets, reused on new ones (statistical best basis) |
   | Random | sampled from the kernel's spectrum (Bochner; Gaussian kernel only) |


## References

- R. R. Coifman, Y. Meyer, M. V. Wickerhauser, "Wavelet analysis and signal processing," in *Wavelets and Their Applications*, Jones and Bartlett, 1992.
- R. R. Coifman, M. V. Wickerhauser, "Entropy-based algorithms for best basis selection," *IEEE Trans. Inf. Theory* 38(2), 1992.
- M. Rovere et al., "CLUE: A fast parallel clustering algorithm for high granularity calorimeters in high-energy physics," *Frontiers in Big Data* 3, 2020.
- L. Greengard, J. Strain, "The fast Gauss transform," *SIAM J. Sci. Stat. Comput.* 12(1), 1991.
- A. Rahimi, B. Recht, "Random features for large-scale kernel machines," *NeurIPS*, 2007.
