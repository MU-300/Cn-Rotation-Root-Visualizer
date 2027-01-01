# 4D Polytope & Root System Visualizer: Verification of Discrete $C_n$ Rotations and Root System Symmetries in the 600-Cell ($H_4$)

* **Author:** Moriaki Mizuno (`MU-300`)
* **Framework:** Principal Ideal Cosmology
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
* **Disclaimer (No Warranty):**
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.

This repository covers the **[Axis ($D_4$) and Observation Point ($G_2$: origin via octonionic automorphism)]** within the overall structure of this framework shown in the tree below. Specifically, it presents an interactive visualizer ([`600cell_cn_rotation_g2.html`](https://mu-300.github.io/Cn-Rotation-Root-Visualizer/600cell_cn_rotation_g2.html)) and its verification process, scanning polytopes—beginning with the 4D 600-cell ($H_4$: 120 vertices, 720 edges)—and 3D root systems ($D_3$ cuboctahedron and Stella octangula) using discrete rotational steps (frame rates) governed by the cyclic group $C_n$ rather than continuous time, to automatically detect and glow-highlight embedded root-system symmetries ($G_2, A_2, A_4 / H_3, BC_4, D_4, F_4$).

[Global Skeletal Structure]
```text
Octonionic Integer System: 0-integers (Octavians / E₈ Gosset Lattice, 240 vertices)
│
├── Orthogonal Projection & Decomposition (P₁ + P₂ = 1, P₁P₂ = 0)
│
├── [P₁ Side] 600-cell H₄ (120 vertices / Base scale × 1)
│   └── 24-cell [F₄ / D₄] × 5 sets
│
└── [P₂ Side] 600-cell H₄ (120 vertices / Golden ratio scale × φ)
    └── 24-cell [F₄ / D₄] × 5 sets

        │
        ▼ [Axis] Common hinge unifying both sides (P₁ / P₂)
        D₄ (Triality: symmetry axis folding three directions equally)
        │
        ▼ [Observation Point] Metric-free cutout window (Cn-Rotation-Root-Visualizer)
        G₂ (30°-offset double hexagon: minimal window where phase difference appears purely via angle / origin via octonionic automorphism Aut(𝕆))
        │
        ▼ [Phenomenological Side] Projection descent & discrete Cₙ convergence (Cn-Slit-Scattering-Visualizer, etc.)
        ├── P₁ Only (1-Node / Spatial Side)
        │   └── Single-slit diffraction (convergence to sinc²), classical / 1-node bound |S| ≤ 2
        │
        ├── P₁ & P₂ Interference (2-Node / Correlation Side)
        │   └── Projection descent of interference; CHSH violation via phase coherence (2 < |S| ≤ 2√2)
        │
        └── F₄ → A₄ (Structure Side)
            └── Landing in phenomenal structure (5-fold symmetry, matter / molecular structure, etc.)
```
---

### Scope & Boundaries
* This tool assumes no physical units or metrics (length or continuous time); it visualizes only discrete angular steps from the cyclic group $C_n$ and dimensionless symmetries (angle ratios and structural configurations) of root systems.
* **Items Verifiable with This Tool (Feature Overview):**
  * **Auto-Glow Root System Detection & Cutouts:** Detects symmetric cross-sections of $G_2, A_2, A_4/H_3, BC_4, D_4,$ and $F_4$ appearing on the 2D projection in real time, separating them into illuminated elements (the $P_1$ window) and dimmed background (the $P_2$ apoptosis).
  * **Simultaneous $D_4 \to G_2$ Hierarchy Highlighting (Dual Glow):** In `D₄+G₂` mode, simultaneously displays the containment relation between $D_4$ (source of triality) and $G_2$ (its folded 12-phase double-hexagon shadow).
  * **12 Clifford Parallel Fibers (Discrete Hopf Fibration Decomposition):** Completely decomposes and color-codes the 120 vertices of the 600-cell ($H_4$) into 12 mutually disjoint closed great circles (10 vertices × 12 rings) via order-10 quaternionic rotation.
  * **Textbook Hopf Structure (Hopf View):** Strictly aligns one fiber to the north pole of stereographic projection and the vertical screen axis (Y-axis), allowing observation under `3D Y-Axis` rotation of "one central straight axis surrounded by 11 rings orbiting as true circular tori."
  * **Projection Mode Switching (`Stereographic` / `Orthographic`):** Instantly compares stereographic projection $S^3 \to \mathbb{R}^3$ (for inspecting linked great circles and the Hopf fibration) with orthographic projection (for inspecting distortion-free symmetric cross-sections).
  * **4D Rotation Planes & Modes:** Scans via 4D double rotation, left/right isoclinic rotations ($q\cdot x$ / $x\cdot q$), and 3D Y-axis rotation, supplemented by manual sliders (`XW` / `YW` / `ZW` planes) to track phase transitions involving the W-axis.
  * **Comparison with 3D Reference Models:** Compares not only the 600-cell (`H₄`), but also the cuboctahedron (`D₃`) and stella octangula (`Stella`) under the same discrete $C_n$ steps.
* For full axioms and definitions of the theoretical framework, refer to the parent repository (Principal Ideal Cosmology).

### Interactive Visualizer

* **Launch Link:** [Launch Visualizer (600cell_cn_rotation_g2.html)](https://mu-300.github.io/Cn-Rotation-Root-Visualizer/600cell_cn_rotation_g2.html) (runs directly in the browser)

*Note: For detailed descriptions of each control, see the "Visualizer Controls" section below.*

## Design Philosophy: Using Discrete $C_n$ Steps Instead of Continuous Time

### 1. Conventional Approach (Continuous Time & Visual Smoothness Priority)
* Typical visualizers (WebGL, Three.js, conventional polytope viewers, etc.) assume a continuous angle variable $\theta(t) = \omega t$.
* Because rotation is processed as a smooth visual effect at a display frame rate (e.g., 60 FPS), states along the trajectory that align with specific symmetry groups ($C_5, C_6, C_{12}$, etc.) are treated merely as transient events passed through during continuous motion.

### 2. Discrete $C_n$ Step Approach (Discrete & Algebraic Structure Priority)
* By replacing continuous time with the generator of the cyclic group $C_n$ (discrete frame rate) as the progression parameter, the target symmetry lattice can be specified solely by the integer $n$.
* Clear separation of symmetries by the choice of $n$ is confirmed in this verification:
  * $n = 60$ ($\Delta\theta = 6^\circ$): Includes multiples of 5, superimposing projections of 5-fold symmetry components originating from $H_4 / H_3$.
  * $n = 12$ ($\Delta\theta = 30^\circ$) or $n = 6$ ($\Delta\theta = 60^\circ$): Excludes 5-fold symmetry components, discretely extracting and locking the $D_4 \to G_2$ (double hexagon) symmetry cross-section.

### 3. Geometric Intuition Gained Through Visualization
* **Dimensional Projection & 4D Rotation:** Experience how 4D "shadows" are formed and the difference between ordinary 3D rotation and 4D rotation involving the W-axis.
* **Non-Euclidean Geometry:** Directly observe the Clifford parallelism on the 3-sphere $S^3$, where great circles link together without intersecting.
* **Understanding Fiber Bundles:** Intuitively grasp how the 120-vertex, 720-edge 600-cell decomposes into a bundle of "12 rings × 10 vertices."
* **Group Theory & Nested Structures:** Observe the cyclic group $C_n$ action and how the 24-cell (Hurwitz units) and icosahedral symmetry are nested inside the 600-cell.
* **Observer Dependence of Projection Rules:** Compare orthographic projection (lattice web) with stereographic projection (central axis and toroidal rings) to see how the observation rule alters the apparent form.

### 4. The $D_4 \to G_2$ Hierarchy and Observational Rounding
* The purest manifestation of these projection rules and discrete steps ($C_n$) is the **folding from $D_4$ (source of triality) to $G_2$ (the 12-phase double-hexagon limit)**. Details are provided in the "Auto-Glow Root System" table and the explanatory section below.

## Auto-Glow Root System

*Note: For detailed descriptions of each button, see the "Visualizer Controls" section below.*

| Button | Target / Structure | Glowing Feature in 2D Projection | Preview |
| :--- | :--- | :--- | :---: |
| **`G₂`** | $1:\sqrt{3}$ ratio, $30^\circ$-offset double regular hexagon (12 directions) | Gold + Cyan double hexagon | ![G2](images/g2_3.png) |
| **`A₂`** | Single hexagon (6 directions, $60^\circ$ steps, equal length) | Single regular hexagon (either outer or inner ring of $G_2$) | ![A2](images/600cell_A2_n8_step0.png) |
| **`BC₄` (8-cell)** | 4D hypercube / tesseract (16 vertices, 32 edges) | Double octagon / square-based symmetric projection | ![BC4](images/600cell_BC4_n8_step0.png) |
| **`D₄` (16-cell / 24-cell)** | 4D cross-polytope (8 vertices) and 24-cell (24 vertices) | Regular octagon + diagonals / double-square cross symmetry | ![D4](images/600cell_D4_n8_step4.png) |
| **`A₄` / `H₃`** | Regular pentagon / pentagram (5 directions, $72^\circ$ steps) | Violet pentagon and decagon rings (golden ratio $\phi$) | ![A4](images/H4_A4_n5_step0_1.png) |
| **`F₄`** | Regular dodecagon (12 directions, $30^\circ$ steps) | Aqua-blue 12-gon ring and radial lines | ![F4](images/H4_F4_n12_step0.png) |

## Explanation: Why Are the $D_4$ and $G_2$ Glow Cutouts Special?

In the **Auto-Glow Root System selector** of `Cn-Rotation-Root-Visualizer`, isolating and glowing $D_4$ and $G_2$ is not just another variation alongside the other root systems ($A_2, BC_4, F_4, H_3$, etc.). $D_4$ and $G_2$ form a unique, directly linked parent–child hierarchy that demonstrates the three core principles of **Principal Ideal Cosmology** in their purest form right in the browser:

* Non-metric projection ($P^2 = P$)
* Apoptosis of redundant degrees of freedom ($P_2$)
* Rounding into the minimal ordered shadow ($P_1$)

### 1. The Only "Three-Fold Folding": Triality ($D_4 \to G_2$)

Most root system foldings occur via reflective "two-fold" identifications. Among simple Lie algebras, $D_4$ is the sole exception, possessing a three-fold symmetry (**triality**) in which the three outer legs of its Dynkin diagram can be permuted completely symmetrically.

* When these three legs are folded onto one another into a single leg, redundant degrees of freedom recede into $P_2$ via apoptosis, and what emerges as the invariant core in the $P_1$ window is $G_2$.
* Geometrically, $D_4$ and $G_2$ are not separate figures; **$G_2$ is the rounded shadow of $D_4$'s three-fold symmetry**. Switching the glow from $D_4$ to $G_2$ in the visualizer directly performs the purest algebraic "rounding."

### 2. From the "4D Scaffold ($D_4$)" to the "Minimal 2D Limit ($G_2$)"

* **Role of $D_4$ (Core of the 24-Cell / Source of the 3-Cycle):** $D_4$ is the symmetry forming the core of the 4D regular 24-cell (a Lie algebra of dimension 28). Within the framework, it functions as the primary branching plane (reference plane) where higher-dimensional symmetry begins contracting into discrete particle-level units (such as the 3-cycle generation structure). Even under discrete $C_n$ rotation, $D_4$ retains a balanced 4D "thickness."
* **Role of $G_2$ (Automorphism of Octonions / Minimal Exceptional Type):** $G_2$ is the automorphism group of the non-associative octonions, yet its root system is the smallest exceptional type that fits completely within a 2D plane. Two regular hexagons offset by $30^\circ$ (6 short roots + 6 long roots = 12 vertices total) represent the "minimal shadow" remaining after all reducible degrees of freedom ($P_2$) have receded into the background.

### 3. Visual Implementation of Axiom 0.5 and the Transition Operator $\mathcal{M}_n = P_1 U_n P_1$

The glow cutout directly implements the framework's core axiom on screen:

* **Illuminated part ($P_1$ window):** The glowing root system ($D_4$ or $G_2$) is the ordered image rounded into the $P_1$ side at the current cross-section.
* **Dimmed background ($P_2$ apoptosis):** The remaining darkened vertices and edges of the 600-cell ($H_4$) are not destroyed; they are redundant degrees of freedom ($P_2$) that have receded outside the current cut plane.
* **Discrete $C_n$ rotation (Transition Operator):** Stepping through discrete orders ($n = 60, 12, 8, 5, \dots$) while keeping $D_4$ or $G_2$ illuminated corresponds directly to executing the transition operator $\mathcal{M}_n = P_1 U_n P_1$. Without assuming any "position label" in space, choosing which glow to activate selects the hierarchical level of observation: whether to view from the source of triality ($D_4$) or rounded down to the 12-phase double-hexagon limit ($G_2$).

| Root System | Algebraic & Geometric Role | Appearance When Glowing ($P_1$ Window) | Meaning in Principal Ideal Cosmology |
| :--- | :--- | :--- | :--- |
| **`D₄`** | Unique 3-fold symmetry (triality) / 4D core of the 24-cell | A 3D/4D triality scaffold emerges inside $H_4$ | Source cross-section just prior to planar rounding (branching plane of 3-cycles / particle level) |
| **`G₂`** | Folding of $D_4$ triality / Automorphism group of octonions | Quietly converges into two regular hexagons offset by $30^\circ$ (12 vertices) | Minimal 2D exceptional shadow remaining after extreme $P_2$ apoptosis (12-phase limit) |

| **`D₄`** | **`G₂`** |
| :--- | :--- |
| ![D4 Glow](images/H4_D4_ortho_n5.png) | ![G2 Glow](images/H4_D4_G2_ortho_n5.png) |
| **Source cut plane ($P_1$ window):** 4-fold scaffold inside $H_4$ (orange square with diagonals) | **Minimal 2D exceptional shadow:** Folded triality forming two regular hexagons offset by $30^\circ$ (12 vertices) |

### Implication: Observation Points in a Non-Metric Holographic Projection

In a metric-free framework, an "observation point" cannot be defined as a coordinate point $(x, y, z, t)$ in space. Instead, the **non-metric holographic projection rule itself** ($P_1 + P_2 = 1,\; P_1P_2 = 0,\; P_1^2 = P_1$)—selecting which symmetry cross-section of the higher-dimensional whole ($H_4$) to illuminate as the $P_1$ window while receding redundant degrees of freedom into $P_2$ (apoptosis)—serves as the observation point.

Here, "holographic" does not assume boundary area or distance metrics; it strictly denotes the **projection relation in which the algebraic structure of a higher-dimensional whole is imaged as a shadow onto a lower-dimensional symmetry cross-section ($P_1$ window)**.

* **$D_4$ (Source observation point):** The cross-section preserving the 4D scaffold (core of the 24-cell) and the triality branch.
* **$G_2$ (Minimal-limit observation point):** The cross-section where $D_4$ triality folds into a minimal 2D shadow—a 12-phase double hexagon.

Accordingly, selecting an Auto-Glow cutout in this visualizer is not merely highlighting a shape; it is **selecting which non-metric, holographic observation point (window) one occupies** under the discrete frame rate $C_n$ (transition operator $\mathcal{M}_n = P_1 U_n P_1$).

<details>
<summary><strong>Visualizer Controls (Control Panel) — Click to Expand</strong></summary>

Click the **`Controls`** button in the upper-right corner to toggle the control panel. On the canvas, you can **drag to rotate freely in 360° (Yaw / Pitch)** and **scroll the mouse wheel to zoom**.

### 1. Playback & Export (Top Buttons)
* **`Play` / `Pause`**: Toggle rotation animation playback.
* **`Step +1`**: While paused, advance by exactly one discrete step $\Delta\theta = 360^\circ / n$.
* **`Reset View`**: Reset rotation angles, camera view (Yaw / Pitch), and zoom level to default.
* **`Save PNG`**: Save the current canvas locally as a PNG file, automatically named `<model>_<root_system>_n<order>_step<number>.png`.

### 2. Model (Polytope / Root)
Switch the rendered polytope or 3D root system.
* **`H₄ (600-Cell)`**: 4D regular 600-cell (120 vertices, 720 edges), containing 24 Hurwitz units (24-cell) and 96 icosians (golden-ratio vertices).
* **`D₃ (Cubo)`**: Cuboctahedron (12 vertices, 24 edges), corresponding to the $\Phi(D_3)$ root system and the 3D equatorial section of the 24-cell.
* **`Stella`**: Stella octangula (8 vertices, 12 edges), a compound of two dual regular tetrahedra ($xyz = +1$ and $xyz = -1$).

### 3. Auto-Glow Root System (Real-Time Symmetry Detection)

Detects specific regular polygon rings and symmetric structures appearing on the 2D projection plane in real time and highlights them in dedicated colors.

* **`OFF`**: Disable auto-detection and glow.
* **`G₂`**: Detects $1:\sqrt{3}$ ratio, $30^\circ$-offset double regular hexagons (12 directions) and highlights in gold + cyan.
* **`A₂`**: Highlights 6-fold single regular hexagons ($60^\circ$ steps, equal length) in emerald green.
* **`A₄` (`H₃`)**: Highlights 5-fold regular pentagon rings ($72^\circ$ steps, including pentagram diagonals) in violet.
* **`BC₄`**: Highlights 8-fold regular octagon rings (including diagonals) in pink.
* **`D₄`**: Highlights 4-fold square/rhombus cross symmetry (including diagonals) in orange.
* **`F₄`**: Highlights 12-fold regular dodecagon rings ($30^\circ$ steps, including diagonals) in aqua blue.

### 4. Rotation Mode
* **`4D Double Rotation`**: 4D double rotation rotating the $(x, w)$ and $(y, z)$ planes simultaneously.
* **`Left Isoclinic: q(t)·x`**: Left isoclinic rotation acting by unit quaternion $q(t)$ from the left.
* **`Right Isoclinic: x·q(t)`**: Right isoclinic rotation acting by unit quaternion $q(t)$ from the right.
* **`3D Y-Axis`**: Ordinary 3D Y-axis rotation leaving the $w$-coordinate unchanged; ideal for inspecting `D₃ (Cubo)` and `Stella` without distortion.

### 5. Playback Mode
* **`Discrete Cₙ Step`**: Advances in discrete steps $\Delta\theta = 360^\circ / n$ generated by the cyclic group $C_n$.
* **`Continuous`**: Rotates smoothly with continuous angular change.

### 6. Cyclic Order (n) & Step Rate
* **`Cyclic Order (n)`**: Set the cyclic group order $n$ via the slider or preset buttons (`5` / `8` / `12` / `24` / `30` / `60`).
  * `n = 8` ($\Delta\theta = 45.0^\circ$): Well-suited for scanning 4-fold / 8-fold cross-sections ($D_4 / BC_4$).
  * `n = 12` ($\Delta\theta = 30.0^\circ$): Excludes 5-fold symmetry components; ideal for extracting 6-fold / 12-fold cross-sections ($G_2 / A_2$).
  * `n = 24` ($\Delta\theta = 15.0^\circ$): Scans both $30^\circ$ ($G_2 / A_2$) and $45^\circ$ ($D_4 / BC_4$) symmetries using their common divisor.
* **`Step Rate (FPS / Speed)`**: Adjusts steps per second (FPS) in `Discrete Cₙ Step` mode, or rotation speed in `Continuous` mode.

### 7. Display Options (Checkboxes)
* **Upper Checkbox** (label updates automatically based on selected model):
  * For `H₄`: **`Highlight 24 Hurwitz Units (24-Cell)`** — Distinguishes the 24 Hurwitz units in gold and the 96 icosians in cyan.
  * For `D₃`: **`Gold Highlight (All 12 D₃ Roots)`** — Highlights all 12 $D_3$ root vertices in gold.
  * For `Stella`: **`Split Dual Tetrahedra (Gold / Cyan)`** — Colors the two dual regular tetrahedra in gold and cyan.
* **`Circular Mask (MU-300 Icon Style)`**: Applies a circular mask to the rendering canvas for icons or comparison figures.

> **Note:** The 3D models (`D₃ (Cubo)` and `Stella`) have fewer vertices (12 and 8) than the 4D `H₄`, and are included as references for comparing discrete $C_n$ rotation behavior and dual structures.

</details>

## License & Contact
* **License:** CC0 1.0 Universal (Public Domain)
* **Contact:** For technical questions or feedback, please use **GitHub Issues**.

🇺🇸 English (Current) | [🇯🇵 日本語 README](README_ja.md)
