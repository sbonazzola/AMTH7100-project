# Feature maps for local density estimation

Course project for *Harmonic Analysis on Graphs and Applications to Empirical Modeling* (Math 7100, Yale, Fall 2026, Prof. Ronald R. Coifman). Sofia Bonazzola.

The project is built around the paper *Random features for large-scale kernel machines* by A. Rahimi and B. Recht (NeurIPS 2007). The report and its appendix are separate from this repository. The section, table and figure numbers in the code comments refer to them.

## The idea

To cluster a point cloud, CLUE computes a **local density** at every point, where the kernel $k$ tapers off the contribution of points further away:

$$
\rho_i = \sum_j w_j k(\mathbf x_i - \mathbf x_j), \qquad \text{i.e.} \quad \boldsymbol\rho = K\mathbf w .
$$

This sum is expensive for dense data. A feature map $z:\mathbb R^d\to\mathbb R^D$ with $k(\mathbf x-\mathbf y)\approx z(\mathbf x)^\top z(\mathbf y)$ replaces the $N\times N$ kernel matrix by a product of two thin matrices:

$$
\boldsymbol\rho \approx Z (Z^\top\mathbf w), \qquad \text{cost } O(ND).
$$

The question is how small $D$ can be before CLUE finds the wrong clusters. I compare four maps:

| Feature map | How it is built |
|---|---|
| Full square grid | waves at a square grid of frequencies (the method of my earlier work) |
| Trimmed grid | the same lattice, keeping the frequencies where the kernel's spectrum is largest |
| Random Fourier features | waves at random frequencies drawn from the kernel's spectrum (Rahimi and Recht, Algorithm 1) |
| Random binning | random grids, where two points match if they share a cell (Rahimi and Recht, Algorithm 2) |

## Results

- With $2^{10}$ random binning features CLUE finds the 20 clusters on every file, from 4,096 to 1,048,576 points. It only works for some kernels, and I use the $L^1$-Laplacian.
- Both grids find the 20 clusters on every file with $2^{14}$ features, for the Gaussian too.
- With random Fourier features CLUE finds between 396 and 746 clusters on the main file. Their error depends on the energy of the whole dataset, so compared to the density it is worst at the low-density points. Even the best way of drawing the frequencies only makes it 1.4 to 1.5 times smaller.

## How to run

Needs Python 3.12 or later.

```bash
make install   # install the pinned packages
make all       # download the data, run the tests and every experiment, draw the figures (~45 min on 12 cores)
```

Each experiment can also be run by itself, for example `make exp-c`. Experiment D and the figures need Experiment A first. The numbers go to `results/` and the figures to `figures/`. The seeds are fixed, so reruns give the same results (except the running times).

## Files

- `featuremaps/` the kernels, the grids, the four maps, the predicted errors, CLUE and the figures
- `experiments/` one script per experiment
- `tests/` checks, e.g. both variance formulas against 3,000 simulated runs
- `results/` and `figures/` the numbers and plots used in the report

## Data

`make data` downloads the 2D benchmark files from [CLUEstering](https://github.com/cms-patatrack/CLUEstering) (commit `da64b90`). The main file is `data_32768.csv`, the one CLUEstering uses in its own tests. CLUE is written again in `featuremaps/clue.py`, because CLUEstering cannot take a density from outside.
