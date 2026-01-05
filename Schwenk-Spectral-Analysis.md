# Schwenk Skew-Symmetric Spectral Analysis

This page documents the mathematical foundations and implementation of closed-form eigenvalue formulas for skew-symmetric adjacency matrices, based on A.J. Schwenk's 1974 results.

## Overview

The Zeid-Rosenberg Explorer implements **Schwenk's structural theorems** adapted for skew-symmetric matrices. This enables exact eigenvalue computation for many graph families without numerical methods.

### Key Mathematical Insight

For a **bipartite graph** with canonical orientation (all edges directed P→Q), the relationship between symmetric and skew-symmetric spectra is:

$$\text{Sp}(S) = i \cdot \text{Sp}(A)$$

where:
- $S$ = Skew-symmetric adjacency matrix
- $A$ = Symmetric adjacency matrix
- $i$ = Imaginary unit

**This relationship holds if and only if:**
1. The graph is bipartite
2. The orientation is switching-equivalent to canonical

---

## Bipartiteness and the Spectrum Relationship

### The "Iff" Condition

| Graph Type | Bipartite? | Sp(S) = i·Sp(A)? |
|------------|------------|-------------------|
| Path Pₙ | ✅ Always | ✅ Yes |
| Cycle Cₙ (n even) | ✅ Yes | ✅ Yes |
| Cycle Cₙ (n odd) | ❌ No | ❌ No |
| Star Sₙ | ✅ Always | ✅ Yes |
| Complete Bipartite Kₘ,ₙ | ✅ Always | ✅ Yes |
| Complete Kₙ (n > 2) | ❌ Never | ❌ No |
| Wheel Wₙ | ❌ Never | ❌ No |
| Grid Pₘ□Pₙ | ✅ Always | ✅ Yes |
| Hypercube Qₙ | ✅ Always | ✅ Yes |

### Why Non-Bipartite Graphs Break the Relationship

Non-bipartite graphs contain **odd cycles**. In an odd cycle, it's impossible to orient all edges consistently from one partition to another (since there's no valid 2-coloring). The presence of odd cycles introduces asymmetric spectral contributions that cannot be expressed as a simple rotation by $i$.

---

## Closed-Form Eigenvalue Formulas

### Path Graph Pₙ

**Schwenk eq. (71) adapted:**

$$\lambda_j = \pm 2i \sin\left(\frac{j\pi}{n+1}\right), \quad j = 1, 2, \ldots, \lfloor n/2 \rfloor$$

Plus $\lambda = 0$ if $n$ is odd.

**Canonical orientation:** Edges directed 0→1→2→...→(n-1)

### Cycle Graph Cₙ

**Schwenk eq. (68) adapted:**

$$\lambda_j = 2i \sin\left(\frac{2\pi j}{n}\right), \quad j = 0, 1, \ldots, n-1$$

Note: Eigenvalues come in ±pairs except for $j=0$ and $j=n/2$ (when $n$ even).

**Canonical orientation:** Consistent rotation (all clockwise or all counter-clockwise)

### Star Graph Sₙ

**Direct computation:**

$$\lambda = \pm i\sqrt{n-1}, \quad 0^{(n-2)}$$

where $0^{(n-2)}$ indicates eigenvalue 0 with multiplicity $n-2$.

**Canonical orientation:** All edges outward from center, or all edges inward

### Complete Bipartite Graph Kₘ,ₖ

**Schwenk eq. (60) adapted:**

$$\lambda = \pm i\sqrt{mk}, \quad 0^{(m+k-2)}$$

**Canonical orientation:** All edges directed from partition P (m vertices) to partition Q (k vertices)

### Ladder Graph Lₙ (2 × n grid)

**Schwenk eq. (72) via Theorem 6:**

$$\lambda_j = \pm i\sqrt{1 + 4\sin^2\left(\frac{j\pi}{n+1}\right)}, \quad j = 1, \ldots, n$$

**Canonical orientation:** Horizontal edges right, vertical edges down (or equivalent)

### Grid Graph Pₘ □ Pₙ (Cartesian Product)

**Theorem 6 (Cartesian product of paths):**

$$\lambda_{i,j} = \pm 2i\sqrt{\sin^2\left(\frac{i\pi}{m+1}\right) + \sin^2\left(\frac{j\pi}{n+1}\right)}$$

for $i = 1, \ldots, m$ and $j = 1, \ldots, n$.

**Canonical orientation:** All horizontal edges point right, all vertical edges point down

### Torus Graph Cₘ □ Cₙ (Cartesian Product of Cycles)

**Theorem 6 (Cartesian product of cycles):**

$$\lambda_{i,j} = \pm 2i\sqrt{\sin^2\left(\frac{2i\pi}{m}\right) + \sin^2\left(\frac{2j\pi}{n}\right)}$$

**Note:** Bipartite only if both $m$ and $n$ are even.

### Prism Graph Cₙ □ K₂

**Theorem 6 (Cycle × edge):**

$$\lambda_j = \pm i\sqrt{1 + 4\sin^2\left(\frac{2\pi j}{n}\right)}, \quad j = 0, 1, \ldots, n-1$$

---

## Transitive Tournament (Complete Graph with Orientation)

For **complete graphs Kₙ** with transitive tournament orientation ($i \to j$ for all $i < j$), we have a closed-form that does NOT follow the $i \cdot \lambda$ pattern:

### Cotangent Formula

$$\lambda_k = i \cdot \cot\left(\frac{\pi(2k-1)}{2n}\right), \quad k = 1, 2, \ldots, n$$

**Properties:**
- All eigenvalues are purely imaginary
- Eigenvalues are distributed symmetrically around 0
- No eigenvalue is exactly 0 (unless $n$ is even, in which case $\lambda_{n/2} = 0$)

**Note:** This formula only applies to the **transitive** tournament orientation. Other tournament orientations require numerical computation.

---

## Canonical Orientation

### Definition

A **canonical orientation** of a bipartite graph is one where all edges are directed from one partition (P) to the other (Q). This is equivalent to:

1. Find a 2-coloring of the graph (bipartite partition)
2. Orient all edges from "color 0" vertices to "color 1" vertices

### Vertex Switching

Any bipartite orientation can be transformed to canonical form via **vertex switching**. Switching vertex $v$ reverses the direction of all edges incident to $v$:

$$S'_{uv} = -S_{uv}, \quad S'_{vu} = -S_{vu}$$

for all neighbors $u$ of $v$.

**Key theorem:** Vertex switching preserves the spectrum (up to sign).

### Implementation

The explorer automatically:
1. Detects if the graph is bipartite (BFS 2-coloring)
2. Checks if current orientation is canonical
3. Uses closed-form if canonical, otherwise falls back to numerical

---

## UI Indicators

### Graph Info Panel

The **Schwenk** row in Graph Info shows:

| Value | Meaning |
|-------|---------|
| <span style="color:green">Sp(S)=i·Sp(A)</span> | Bipartite graph — relationship holds with canonical orientation |
| <span style="color:red">Sp(S)≠i·Sp(A)</span> | Non-bipartite — no simple relationship |

### Formula Display

Skew-symmetric eigenvalue formulas show their source:
- `[Schwenk eq. (71)]` — From Schwenk's 1974 paper
- `[Theorem 6]` — Cartesian product theorem
- `[detected]` — Pattern detected numerically
- `[Tournament cotangent]` — Transitive tournament formula

---

## Console Logging

When computing spectra, the console shows:

```
[Schwenk] Path with canonical orientation detected: Chain orientation: consistent forward
[Spectrum] Using Schwenk closed-form: λⱼ = ±2i·sin(jπ/6), j=1..2; plus 0
[Spectrum] Reference: Adapted from eq. (71)
```

Or for non-canonical orientations:
```
[Schwenk] Bipartite orientation not canonical: Edge (2,5) has wrong direction for P→Q
[Spectrum] Using numerical - Edge (2,5) has wrong direction for P→Q
```

---

## Mathematical Derivation

### From Symmetric to Skew-Symmetric

For a bipartite graph $G$ with vertex partition $V = P \cup Q$, the symmetric adjacency matrix has block form:

$$A = \begin{pmatrix} 0 & B \\ B^T & 0 \end{pmatrix}$$

where $B$ is the $|P| \times |Q|$ biadjacency matrix.

The skew-symmetric matrix with canonical P→Q orientation is:

$$S = \begin{pmatrix} 0 & B \\ -B^T & 0 \end{pmatrix}$$

**Key observation:** $S = iJA$ where $J = \text{diag}(I_P, -I_Q)$ is the signature matrix.

Since $J$ is a diagonal matrix of ±1's, it preserves eigenvalue magnitudes but introduces the factor of $i$ in the relationship.

### Schwenk's Theorem 6 (Cartesian Products)

For graphs $G$ and $H$ with eigenvalues $\{\lambda_i\}$ and $\{\mu_j\}$:

$$\text{Spec}(G \square H) = \{\lambda_i + \mu_j : \lambda_i \in \text{Spec}(G), \mu_j \in \text{Spec}(H)\}$$

For skew-symmetric matrices with canonical orientation, this becomes:

$$\omega_{ij}^2 = \omega_i^2(G) + \omega_j^2(H)$$

where $\lambda = i\omega$ (Pythagorean combination of imaginary parts).

---

## References

1. **Schwenk, A.J.** (1974). *Computing the Characteristic Polynomial of a Graph*. In: Graphs and Combinatorics, Lecture Notes in Mathematics, vol 406. Springer, Berlin, Heidelberg. [https://doi.org/10.1007/BFb0066438](https://doi.org/10.1007/BFb0066438)

2. **Brouwer, A.E. & Haemers, W.H.** (2012). *Spectra of Graphs*. Springer. [https://doi.org/10.1007/978-1-4614-1939-6](https://doi.org/10.1007/978-1-4614-1939-6)

3. **Cvetković, D., Rowlinson, P., & Simić, S.** (2010). *An Introduction to the Theory of Graph Spectra*. Cambridge University Press.

4. **Godsil, C. & Royle, G.** (2001). *Algebraic Graph Theory*. Springer Graduate Texts in Mathematics.

---

## See Also

- [[Spectral-Graph-Theory]] — General eigenvalue theory for graphs
- [[Analytic-Eigenspectra]] — Pattern detection for closed-form eigenvalues
- [[Graph-Products]] — Cartesian, tensor, and realizable products
- [[Port-Hamiltonian-Systems]] — Physical interpretation of skew-symmetric dynamics
