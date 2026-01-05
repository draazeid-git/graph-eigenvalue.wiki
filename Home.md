# Zeid-Rosenberg Eigenvalue Explorer - Documentation

Welcome to the scientific documentation for the **Zeid-Rosenberg Eigenvalue Explorer**.

## Overview

This tool explores the relationship between **graph topology** and **eigenspectra** for physical network analogs with uniform parameters (±1). The same mathematical framework applies to:

- **Mass-spring systems** (mechanical)
- **LC circuits** (electrical)
- **Rotational inertia-torsional spring systems** (mechanical)

## Documentation Index

### Theoretical Background

| Page | Description |
|------|-------------|
| [[Port-Hamiltonian-Systems]] | Mathematical framework for energy-conserving systems on graphs |
| [[Spectral-Graph-Theory]] | Eigenvalues, eigenvectors, and their physical interpretation |
| [[Schwenk-Spectral-Analysis]] | **NEW:** Closed-form skew-symmetric eigenvalue formulas |
| [[Uniform-Parameter-Assumption]] | Why we use ±1 parameters and what this reveals |

### Algorithms & Methods

| Page | Description |
|------|-------------|
| [[SFF-Algorithm]] | Souriau-Frame-Faddeev algorithm for exact polynomial computation |
| [[Numerical-Integrators]] | Rodrigues, Cayley, and Trapezoidal integration methods |
| [[Analytic-Eigenspectra]] | Finding graphs with closed-form eigenvalue formulas |

### Graph Operations

| Page | Description |
|------|-------------|
| [[Graph-Products]] | Cartesian, Tensor, and Realizable products |
| [[Realizability-Analysis]] | Determining if a graph represents a valid physical network |
| [[Graph-Families]] | Catalog of built-in graph templates and their spectra |

### Visualization

| Page | Description |
|------|-------------|
| [[Graph-Universe]] | 3D spectral space visualization |
| [[Eigenmode-Animation]] | Visualizing eigenvector oscillation patterns |

---

## What's New

### v7.26 - Schwenk Skew-Symmetric Spectral Analysis

This release implements **closed-form eigenvalue formulas** for skew-symmetric adjacency matrices:

- **10+ graph families** with exact formulas (paths, cycles, stars, grids, tournaments, etc.)
- **Bipartiteness detection** with Sp(S)=i·Sp(A) relationship indicator
- **Canonical orientation checking** before applying closed-form solutions
- **Transitive tournament formula**: λₖ = i·cot(π(2k-1)/2n)

See [[Schwenk-Spectral-Analysis]] for full details.

---

## Quick Links

- 🔗 [Live Demo](https://draazeid-git.github.io/graph-eigenvalue/)
- 📂 [GitHub Repository](https://github.com/draazeid-git/graph-eigenvalue)
- 📖 [README](https://github.com/draazeid-git/graph-eigenvalue#readme)

---

## Citation

If you use this tool in academic work, please cite:

```bibtex
@software{zeid_rosenberg_explorer,
  title = {Zeid-Rosenberg Eigenvalue Explorer},
  author = {Zeid, Ashraf},
  year = {2025},
  version = {7.26},
  url = {https://github.com/draazeid-git/graph-eigenvalue}
}
```

### Key References

- **Schwenk, A.J.** (1974). *Computing the Characteristic Polynomial of a Graph*. Lecture Notes in Mathematics, vol 406.
- **van der Schaft, A. & Maschke, B.** (2014). *Port-Hamiltonian Systems on Graphs*. SIAM J. Control Optim.
- **Brouwer, A.E. & Haemers, W.H.** (2012). *Spectra of Graphs*. Springer.

---

**Built with ❤️ for the spectral graph theory community**
