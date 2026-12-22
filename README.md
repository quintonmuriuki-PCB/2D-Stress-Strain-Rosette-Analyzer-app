# 2D Stress & Strain Rosette Analyzer

An interactive, single-file web application (`rosette-analyzer.html`) for two-dimensional plane stress transformation and three-gauge strain rosette analysis. It provides real-time analytical calculations, a draggable/hoverable Mohr’s circle, and a synchronized rotated stress/strain element diagram.

---

## Features

- **Mode 1: 2D Stress Analysis** — Accepts $\sigma_x$, $\sigma_y$, $\tau_{xy}$, and an arbitrary plane angle $\theta$. Computes principal stresses ($\sigma_1, \sigma_2$), principal orientations ($\theta_{p1}, \theta_{p2}$), maximum in-plane shear stress ($\tau_{\max}$), and transformed stresses ($\sigma_{x'}, \sigma_{y'}, \tau_{x'y'}$).
- **Mode 2: Strain Rosette Analysis** — Supports **Rectangular** ($0^\circ, 45^\circ, 90^\circ$) and **Delta** ($0^\circ, 60^\circ, 120^\circ$) rosettes (plus custom 3-gauge angles). Computes Cartesian strain components ($\varepsilon_x, \varepsilon_y, \gamma_{xy}$), principal strains and directions, and plane-stress principal stresses using Young’s modulus ($E$) and Poisson’s ratio ($\nu$).
- **Interactive Visualization** — HiDPI Mohr’s circle (with Stress/Strain toggle and hover readout) synchronized with a rotated stress element showing normal and shear arrows on all four faces.
- **Utilities** — Material presets (Steel, Aluminum 6061, Titanium), unit selectors (`MPa`, `kPa`, `psi`, `ksi` / `με`, `ε`), `Snap to θp` button, light/dark theme toggle, and CSV export.

---

## Usage

Open `rosette-analyzer.html` directly in any modern web browser—no build step, server, or external dependencies required.

1. Select either **2D Stress Analysis** or **Strain Rosette Analysis**.
2. Enter your stress or strain values, select units and material properties, and choose a rosette geometry if applicable.
3. Drag the rotation slider (or interact directly with Mohr’s circle) to inspect stresses/strains on any plane $\theta$.
4. Use **Export CSV** to save the current state and calculated results.

---

## Sign Conventions

Consistent sign conventions are used across all inputs, equations, and plots:

| Quantity | Positive (`+`) | Negative (`−`) |
| :--- | :--- | :--- |
| **Normal stress** ($\sigma_x, \sigma_y$) | Tension (outward from face) | Compression (inward to face) |
| **Normal strain** ($\varepsilon_x, \varepsilon_y$) | Elongation (tensile) | Shortening (compressive) |
| **Shear stress** ($\tau_{xy}$) | On the $+x$ face pointing in the $+y$ direction (and on the $+y$ face pointing in $+x$) | Opposite to positive |
| **Engineering shear strain** ($\gamma_{xy}$) | Decrease in the right angle between the $+x$ and $+y$ axes | Increase in the right angle between the $+x$ and $+y$ axes |
| **Angle** ($\theta$) | Counterclockwise (CCW) from the $+x$ axis | Clockwise (CW) from the $+x$ axis |
| **Mohr’s Circle axes** | $\sigma$ (or $\varepsilon$) positive to the right; $\tau$ (or $\gamma/2$) plotted downward for CCW shear or upward per the on-screen legend | — |

> **Note:** On Mohr’s circle, a physical rotation of angle $\theta$ corresponds to an angular rotation of **$2\theta$** in the same sense.

---

## Assumptions

The solver is built on classical mechanics of materials under the following assumptions:

1. **Plane Stress ($\sigma_z = \tau_{xz} = \tau_{yz} = 0$):** Applicable to thin plates and free, unloaded surfaces where strain gauges are mounted. Note that out-of-plane normal strain $\varepsilon_z = -\frac{\nu}{E}(\sigma_x + \sigma_y)$ is generally **non-zero**.
2. **Linear Elasticity:** Stresses and strains obey generalized Hooke’s law ($\sigma = E\varepsilon$ in uniaxial loading); plastic deformation is not modeled.
3. **Isotropy & Homogeneity:** Material properties ($E$ and $\nu$) are uniform throughout the element and independent of direction.
4. **Small Deformations:** Strains and rotations are sufficiently small that geometric nonlinearities are negligible.
5. **Perfect Gauge Bonding:** In rosette mode, measured gauge strains represent the exact surface normal strain along each gauge’s axis with zero transverse sensitivity error.

---

## Governing Equations

### 1. 2D Stress Transformation

For a plane rotated counterclockwise by angle $\theta$ from the $+x$ axis:

$$\sigma_{x'} = \frac{\sigma_x + \sigma_y}{2} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)$$

$$\sigma_{y'} = \frac{\sigma_x + \sigma_y}{2} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)$$

$$\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)$$

**Mohr’s Circle Parameters:**

$$\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \tau_{\max} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

**Principal Stresses & Orientations:**

$$\sigma_1 = \sigma_{\text{avg}} + R, \qquad \sigma_2 = \sigma_{\text{avg}} - R$$

$$\theta_{p1} = \frac{1}{2}\operatorname{atan2}\!\left(2\tau_{xy},\ \sigma_x - \sigma_y\right), \qquad \theta_{p2} = \theta_{p1} + 90^\circ$$

$$\theta_s = \theta_{p1} \pm 45^\circ$$

---

### 2. Strain Rosette Transformation

For a strain gauge oriented at angle $\theta_i$ CCW from the $+x$ axis:

$$\varepsilon(\theta_i) = \varepsilon_x \cos^2\theta_i + \varepsilon_y \sin^2\theta_i + \gamma_{xy} \sin\theta_i \cos\theta_i$$

#### Rectangular Rosette ($0^\circ, 45^\circ, 90^\circ$)
Given gauge readings $\varepsilon_a (0^\circ)$, $\varepsilon_b (45^\circ)$, and $\varepsilon_c (90^\circ)$:

$$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)$$

#### Delta Rosette ($0^\circ, 60^\circ, 120^\circ$)
Given gauge readings $\varepsilon_a (0^\circ)$, $\varepsilon_b (60^\circ)$, and $\varepsilon_c (120^\circ)$:

$$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2\varepsilon_b + 2\varepsilon_c - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)$$

#### Custom 3-Gauge Rosette
For arbitrary distinct angles $(\theta_a, \theta_b, \theta_c)$, the $3 \times 3$ linear system $\mathbf{A}[\varepsilon_x, \varepsilon_y, \gamma_{xy}]^T = [\varepsilon_a, \varepsilon_b, \varepsilon_c]^T$ is solved numerically via Gaussian elimination with partial pivoting.

---

### 3. Principal Strains & Plane-Stress Hooke’s Law

$$\varepsilon_{\text{avg}} = \frac{\varepsilon_x + \varepsilon_y}{2}, \qquad R_\varepsilon = \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}$$

$$\varepsilon_1 = \varepsilon_{\text{avg}} + R_\varepsilon, \qquad \varepsilon_2 = \varepsilon_{\text{avg}} - R_\varepsilon$$

$$\theta_{p1} = \frac{1}{2}\operatorname{atan2}\!\left(\gamma_{xy},\ \varepsilon_x - \varepsilon_y\right)$$

Assuming isotropic linear elasticity under plane stress:

$$\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1)$$

---

## Validation Test Cases

Use the following analytically verified test cases to confirm the application’s outputs:

| Test Case | Inputs | Expected Outputs |
| :--- | :--- | :--- |
| **1A: General Biaxial Stress** | $\sigma_x = 80$, $\sigma_y = -40$, $\tau_{xy} = 50\text{ MPa}$, $\theta = 30^\circ$ | $\sigma_1 = 98.10\text{ MPa}$, $\sigma_2 = -58.10\text{ MPa}$, $\tau_{\max} = 78.10\text{ MPa}$, $\theta_{p1} = 19.90^\circ$; on $30^\circ$ plane: $\sigma_{x'} = 93.30$, $\sigma_{y'} = -53.30$, $\tau_{x'y'} = -26.96\text{ MPa}$ |
| **1B: Pure Shear** | $\sigma_x = 0$, $\sigma_y = 0$, $\tau_{xy} = -60\text{ MPa}$, $\theta = 45^\circ$ | $\sigma_1 = 60.00\text{ MPa}$, $\sigma_2 = -60.00\text{ MPa}$, $\theta_{p1} = -45.00^\circ$; on $45^\circ$ plane: $\sigma_{x'} = -60.00$, $\sigma_{y'} = 60.00$, $\tau_{x'y'} = 0.00\text{ MPa}$ |
| **2A: Rectangular Rosette** (Al 6061: $E=69\text{ GPa}$, $\nu=0.33$) | $\varepsilon_a = 400$, $\varepsilon_b = 250$, $\varepsilon_c = -100\ \mu\varepsilon$ | $\varepsilon_x = 400$, $\varepsilon_y = -100$, $\gamma_{xy} = 200\ \mu\varepsilon$; $\varepsilon_1 = 419.26$, $\varepsilon_2 = -119.26\ \mu\varepsilon$, $\theta_{p1} = 10.90^\circ$; $\sigma_1 = 29.42$, $\sigma_2 = 1.48\text{ MPa}$ |
| **2B: Delta Rosette** (Steel: $E=200\text{ GPa}$, $\nu=0.30$) | $\varepsilon_a = 300$, $\varepsilon_b = 100$, $\varepsilon_c = -200\ \mu\varepsilon$ | $\varepsilon_x = 300$, $\varepsilon_y = -166.67$, $\gamma_{xy} = 346.41\ \mu\varepsilon$; $\varepsilon_1 = 357.26$, $\varepsilon_2 = -223.93\ \mu\varepsilon$, $\theta_{p1} = 18.29^\circ$; $\sigma_1 = 63.75$, $\sigma_2 = -25.66\text{ MPa}$ |

### What to Verify Visually
- **Stress Invariants:** Across all plane angles $\theta$, $\sigma_{x'} + \sigma_{y'} = \sigma_x + \sigma_y$ and Mohr’s circle radius $R$ remains constant.
- **Principal Plane Check:** Setting $\theta = \theta_{p1}$ zeroes out $\tau_{x'y'}$ and removes all shear arrows from the rotated stress element.
- **Origin Symmetry:** Test Case 1B centers Mohr’s circle directly on $(0, 0)$.

---

## License

Provided for educational and engineering verification use.
