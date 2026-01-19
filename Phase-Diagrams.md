# Phase Diagrams

Phase diagrams provide a powerful way to visualize the dynamical behavior of the system ẋ = Ax by plotting trajectories in state space. They reveal oscillation patterns, energy relationships, and the geometric structure of the dynamics.

## Overview

A phase diagram plots one quantity against another as the system evolves in time, tracing out a trajectory. For conservative (skew-symmetric) systems, these trajectories form closed curves - typically ellipses.

## Accessing Phase Diagrams

In the **Simulate** tab:
1. Select nodes i and j using the dropdown selectors
2. Choose a plot mode
3. Click **Enhanced View** for a larger, more detailed visualization

## Plot Modes

### 1. Displacement: xᵢ vs xⱼ

Plots the state of node i against the state of node j.

**What it reveals:**
- **Circular trajectory**: Nodes are 90° out of phase (one leads, one lags)
- **Elliptical trajectory**: Partial phase difference
- **Linear trajectory**: Nodes are in-phase (0°) or anti-phase (180°)
- **Ellipse orientation**: Shows correlation between nodes

**Physical interpretation:**
For coupled oscillators, this shows how the motion of one oscillator relates to another. A circle indicates quadrature relationship (like sine vs cosine).

### 2. Velocity: xᵢ vs ẋᵢ

Plots a node's state against its time derivative (velocity).

**What it reveals:**
- **Ellipse shape**: Energy level and oscillation characteristics
- **Ellipse area**: Proportional to energy in that mode
- **Circle**: Equal kinetic and potential contribution from this node

**Physical interpretation:**
This is the classic phase portrait for a single degree of freedom. For a simple harmonic oscillator, you get perfect circles. Ellipses indicate different scaling between position and velocity.

### 3. Node Power: xᵢ vs xᵢẋᵢ

Plots a node's state against its instantaneous power (rate of energy change).

**What it reveals:**
- **Figure-8 pattern**: Typical for oscillatory systems
- **Crossings at origin**: Zero power when x = 0 or ẋ = 0
- **Maximum extent**: Peak power delivery/absorption

**Physical interpretation:**
Power Pᵢ = xᵢẋᵢ is positive when the node is gaining energy (xᵢ and ẋᵢ same sign) and negative when losing energy (opposite signs). The figure-8 shows energy flowing in and out over each cycle.

### 4. Power vs Power

Compares the power at two different nodes.

**What it reveals:**
- **Anti-correlation**: When one gains, the other loses (conservation)
- **Correlation patterns**: Energy exchange pathways
- **Symmetry**: Equal participation in energy transfer

**Physical interpretation:**
For adjacent nodes connected by an edge, you often see anti-correlated power - energy leaving one enters the other. This visualizes the conservation law Pᵢⱼ = -Pⱼᵢ.

### 5. Edge Power

Plots the power flow along a specific edge: Pᵢⱼ = Aᵢⱼ · xᵢ · xⱼ

**What it reveals:**
- **Oscillation of edge power**: Energy sloshes back and forth
- **Peak transfer rates**: Maximum power flow magnitude
- **Zero crossings**: Moments of no transfer

**Physical interpretation:**
Shows how energy transfers along a specific connection over time. Useful for understanding which edges are "active" in the dynamics.

---

## Trajectory Shapes and Their Meaning

| Shape | Meaning |
|-------|---------|
| **Circle** | Perfect quadrature (90° phase), equal scaling |
| **Ellipse (horizontal)** | x-axis variable dominates |
| **Ellipse (vertical)** | y-axis variable dominates |
| **Ellipse (tilted)** | Correlation between variables |
| **Line (diagonal)** | In-phase or anti-phase relationship |
| **Figure-8** | Typical for power plots |
| **Complex pattern** | Multiple frequencies (beating) |

---

## Mathematical Background

### Why Closed Curves?

For ẋ = Ax with skew-symmetric A, energy is conserved:

$$H = \frac{1}{2} \|x\|^2 = \text{constant}$$

This means trajectories lie on the surface of a hypersphere in n-dimensional state space. When projected onto any 2D plane (like xᵢ vs xⱼ), you get closed curves.

### Ellipses from Eigenmode Superposition

If the system oscillates in a single eigenmode with eigenvalue λ = iω:

$$x_k(t) = a_k \cos(\omega t) + b_k \sin(\omega t)$$

Plotting xᵢ vs xⱼ gives:
- Circle if |aᵢ| = |aⱼ| and |bᵢ| = |bⱼ| with 90° phase
- Ellipse in general
- Line if nodes are in-phase or anti-phase

### Multiple Frequencies

When multiple eigenmodes are excited simultaneously, trajectories become more complex:
- **Commensurate frequencies**: Closed Lissajous-like patterns
- **Incommensurate frequencies**: Quasi-periodic, eventually filling a region

---

## Enhanced View Features

The **Enhanced View** popup provides:

| Feature | Description |
|---------|-------------|
| **Larger canvas** | Better resolution for detailed trajectories |
| **Axis selection** | Full control over what to plot |
| **Node selectors** | Easy switching between node pairs |
| **Clear Trail** | Reset the trajectory to start fresh |
| **Auto-scaling** | Axes adjust to fit the trajectory |

---

## Practical Tips

### Choosing Nodes

- **Adjacent nodes**: See direct energy exchange
- **Distant nodes**: See wave propagation delays
- **Same partition** (p-p or q-q): Should show similar behavior for realizable graphs
- **Opposite partition** (p-q): Shows the fundamental T↔V oscillation

### Interpreting Shapes

1. **Start with xᵢ vs xⱼ** to understand phase relationships
2. **Use xᵢ vs ẋᵢ** to see individual node dynamics
3. **Use Power plots** to understand energy flow

### Troubleshooting

- **Trajectory not closed**: Wait longer - multi-frequency systems take time
- **Very thin ellipse**: Nodes are nearly in-phase or anti-phase
- **Chaotic-looking**: Multiple incommensurate frequencies (normal for larger graphs)

---

## Connection to Other Modes

| Visualization | What Phase Diagram Shows |
|---------------|-------------------------|
| **Displacement mode** | xᵢ vs xⱼ shows the same color oscillations as 2D projection |
| **Power mode** | Edge Power plot shows the quantity driving the arrows |
| **Energy mode** | Σxₚ² vs Σxᵧ² would show T vs V (not directly available) |

---

## Examples

### Cycle Graph C₄ (Square)

With nodes 0,1,2,3 arranged as a square:
- **x₀ vs x₂** (opposite corners): Anti-phase → diagonal line
- **x₀ vs x₁** (adjacent): Quadrature → circle/ellipse
- **Power₀ vs Power₂**: Anti-correlated

### Path Graph P₄

- **x₀ vs x₃** (endpoints): Complex pattern from multiple modes
- **x₁ vs x₂** (middle nodes): Tighter coupling, cleaner ellipse

### Complete Bipartite K₃,₃

- **Any p vs any q**: Shows the fundamental T↔V oscillation
- **p vs p**: More synchronized behavior within partition
