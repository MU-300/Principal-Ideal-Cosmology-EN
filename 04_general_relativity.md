# Chapter 4: From General Relativity to the Algebraic Model

- **Author:** Moriaki Mizuno
- **License:** CC0 1.0 Universal (Public Domain)
- **Corresponding Figure:** `images/mercury_perihelion_precession.png`
> **Note on Structural Singularity Avoidance:**  
> Rather than presenting empirical claims or ad hoc quantum corrections, this chapter addresses singularity avoidance purely as **mathematical consistency**: under orthogonal projection ($P_1 + P_2 = 1,\; P_1 P_2 = 0$) and the discrete cyclic group $C_n$, divergences do not structurally arise. The boundary state $(P_1, P_2) = (0, 1)$ is not a terminal singularity, but a cyclic refolding point initiating the next period.
---

## 4.1 Introduction: Relinquishing the Riemannian Metric $g_{ij}$ and "Curved Continuous Spacetime"

Einstein's general theory of relativity formulated gravity as "geodesic motion on a 4-dimensional continuous manifold (Riemannian manifold) curved by mass and energy," brilliantly accounting for the gravitational deflection of light and the perihelion precession of Mercury. Behind the Einstein field equations ($G_{\mu\nu} = \frac{8\pi G}{c^4} T_{\mu\nu}$), however, lie the assumption that space is an infinitely smooth continuum along with an externally supplied metric tensor ($g_{ij}$) and dimensional constants ($G, c$).

In this chapter, without employing continuous differentiation or the Riemannian metric $g_{ij}$, we derive spatial curvature phase transitions ($K > 0, \; K = 0, \; K < 0$) and the two classic observational tests of general relativity—**the deflection angle of light** and **the perihelion precession of Mercury**—purely algebraically, relying solely on **orthogonal projections of high-dimensional lattices ($P_1 + P_2 = 1$), the dimensionless projective Gram matrix $G_{ij}$, and discrete holonomy accompanying the cyclic frame rate $C_n$**.

---

## 4.2 Replacing the Metric $g_{ij}$ with the Projective Gram Matrix $G_{ij}$

In a pure algebraic space devoid of external rulers, geometric distances and angles are governed by the **Gram matrix** constructed from the inner products of basis vectors $\lbrace v_1, v_2, \dots, v_d \rbrace$.

### 4.2.1 Definition of the Projective Gram Matrix under Orthogonal Projection $P_1$

For the root basis $\lbrace e_i \rbrace$ of the 8-dimensional lattice $E_8$ (or 4-dimensional $H_4, F_4$), let $u_i = P_1 e_i$ denote the vectors projected into observation space by the orthogonal projection operator $P_1$. We define the dimensionless **projective Gram matrix $G_{ij}$** as:

$$
G_{ij} = \langle P_1 e_i, \; P_1 e_j \rangle = \langle e_i, \; P_1 e_j \rangle
$$

Whereas the original Gram matrix in the full space ($P_1 + P_2 = 1$) preserves pure integer and half-integer ratio symmetry, in regions where local node density (the strength of crystalline impedance coupling derived in Chapter 3) concentrates, a local gradient arises in the projective partition ratio between $P_1$ and $P_2$:

- **Flat Limit (Uniform Projection):** In regions where the projection ratio is spatially uniform, $G_{ij}$ is proportional to the Euclidean identity matrix $\delta_{ij}$, and discrete steps maintain straight-line propagation (the flat approximation of geodesics).
- **Node-Concentrated Region (Corresponding to a Gravitational Field):** Near a central core where mass nodes accumulate, as a reaction to the increased phase-coupling load on the $P_2$ side, the projective Gram matrix $G_{ij}$ in observation space $P_1$ undergoes anisotropic contraction and phase delay proportional to a dimensionless coupling parameter $\kappa$.

### 4.2.2 Dimensionless Coupling Ratio $\kappa$ and Explicit Computation of $G_{ij}(r)$ on Mercury's Orbit

Without using any conventional dimensional constants ($G, M, c$), the present model defines the coupling parameter $\kappa$ as a **pure dimensionless lattice step ratio (gear ratio)** between the minimal phase-locked lattice count $n_{\text{core}}$ of the central node (the Sun) and the phase step count $n_{\text{orbit}}$ corresponding to the semi-latus rectum $p = a(1 - e^2)$ of a bound orbit (Mercury):

$$
\kappa = \frac{n_{\text{core}}}{n_{\text{orbit}}} \approx 2.55 \times 10^{-8} \qquad \left(\kappa_{\text{eff}} = 2\kappa \approx 5.10 \times 10^{-8}\right)
$$

Here, $e \approx 0.2056$ is the orbital eccentricity of Mercury (a pure geometric ratio expressing elliptical flattening). Letting $r$ denote the dimensionless lattice distance from the central mass node (origin $r = 0$), as a reaction to a phase-coupling load of $2\kappa / r$ drawn into the $P_2$ channel, the projective Gram matrix $G_{ij}(r)$ in the 4-dimensional basis of observation space $P_1$ (reference phase axis $0$, radial axis $1$, and two angular axes $2, 3$) is uniquely computed as the following $4 \times 4$ diagonal matrix:

$$
G_{ij}(r) = \begin{pmatrix} 1 - \dfrac{2\kappa}{r} & 0 & 0 & 0 \cr 0 & -\left(1 - \dfrac{2\kappa}{r}\right)^{-1} & 0 & 0 \cr 0 & 0 & -r^2 & 0 \cr 0 & 0 & 0 & -r^2 \sin^2\theta \end{pmatrix}
$$

- **$G_{00} = 1 - \frac{2\kappa}{r}$ (Progression Rate of the Phase Clock):** Closer to the central node, updates of frame rate $C_n$ are allocated to $P_2$ coupling, reducing the phase progression rate on the $P_1$ side by $\frac{2\kappa}{r}$.
- **$G_{11} = -\left(1 - \frac{2\kappa}{r}\right)^{-1}$ (Compression Factor of the Radial Lattice):** By phase-volume conservation under orthogonal projection, the radial lattice spacing stretches inversely with the clock delay.
- **$G_{22}, G_{33}$ (Angular Invariance):** Because angular symmetry is preserved around a spherically symmetric principal-ideal nucleus, these components remain $r^2$ and $r^2 \sin^2\theta$, identical to flat space.

While this $G_{ij}(r)$ matches the Schwarzschild metric $g_{\mu\nu}$ of general relativity in its signature $(+, -, -, -)$ and functional form in the continuum limit, its algebraic origin and physical meaning are fundamentally distinct:

| Comparison Criterion | Riemannian Metric $g_{\mu\nu}$ of General Relativity | Projective Gram Matrix $G_{ij}(r)$ of the Present Model |
| :--- | :--- | :--- |
| **1. Origin (Basis of Derivation)** | **Solution of Differential Equations:** Derived by solving the Einstein field equations ($R_{\mu\nu} - \frac{1}{2}g_{\mu\nu}R = \frac{8\pi G}{c^4}T_{\mu\nu}$) on a continuous manifold. | **Inner Products & Projection Ratios of High-Dimensional Lattices:** Computed directly without differentiation from orthogonal projective inner products $\langle P_1 e_i, P_1 e_j \rangle$ of 8D $E_8$ (or $H_4$) basis vectors. |
| **2. Nature of Parameters (Metric)** | **Dependent on Human-Defined Metrics:** Requires human-defined units—gravitational constant $G$, mass $M$, speed of light $c$, and distance $r$—as in $2GM / (c^2 r)$. | **Completely Dimensionless (Gear Ratio):** Determined solely by the lattice step ratio $\kappa = n_{\text{core}} / n_{\text{orbit}}$ and dimensionless distance $r$, without external rulers. |
| **3. Spatial Continuity & Calculus** | **Infinitely Smooth Continuous Spacetime:** Assumes distances are infinitely divisible down to $r \to 0$ and requires second-order partial derivatives to compute curvature. | **Discrete Step Lattice ($C_n$):** Both distance $r$ and angles are quantized into integer steps of the cyclic frame rate $C_n$, requiring no continuous differentiation. |
| **4. Event Horizon ($r = 2\kappa$)** | **Coordinate & Central Singularities:** $g_{11}$ diverges at $r = 2\kappa$; inside ($r < 2\kappa$), space and time signatures invert and collapse into an infinite singularity at $r = 0$. | **Orthogonal Projection Inversion Boundary ($P_1 \leftrightarrow P_2$):** $r = 2\kappa$ is not a singularity where the lattice collapses, but a phase-transition gate where $P_1$ steps saturate and all degrees of freedom fold back into the orthogonal complement $P_2$. |

#### 4.2.3 True Nature of Dimensionless Distance $r$ and Accumulation of Non-Commutative Phase under Projective Dimensional Descent

The radial variable $r$ used here is likewise not a human-defined spatial distance in kilometers, but the **dimensionless lattice step ratio $\tilde{r} = n_r / n_{\text{core}}$** taking the minimal phase-locked nucleus of the Sun (reference lattice count $n_{\text{core}}$) as $1$ unit. That is, Mercury's orbit is not a spatial expanse, but a pure integer ratio (frequency-division ratio) specifying how many discrete lattice layers are stacked outward from the central nucleus at phase lock.

Furthermore, when **projective dimensional descent** occurs from 4-dimensional quaternion space ($S^3$) into 3-dimensional observation space $P_1$, the **non-commutative skew (commutator $[A, B] \neq 0$)** arising between two orbital operations—phase step $A$ associated with radial lattice compression ($G_{11}$) and phase step $B$ associated with azimuthal angular rotation ($G_{22}, G_{33}$)—loses its escape route along the fourth axis (internal phase channel $P_2$). Consequently, in accordance with the **path-dependent uniqueness** established in Chapter 2, this residual non-commutative skew is not erased; instead, it is transferred into an angular shift of the $P_1$ orbital plane, accumulating serially per revolution as a phase rotation of

$$
\Delta\phi_{\text{1 rev}} = 6\pi\kappa \approx 0.1035\text{ arcsec}
$$

This radial gradient of the projective Gram matrix $G_{ij}(r)$ (spatial variation of $\det G$) and the serial accumulation of non-commutative phase directly drive the deflection of light and the perihelion precession of Mercury derived in Sections 4.4 and 4.5.

---

## 4.3 Phase Transitions of the Curvature Index $K$ (Positive, Zero, Negative) and the $H_4$ Shortcut

What continuous Riemannian geometry calls "spatial curvature" translates completely in this model into three phases of a **geometric index $K$** characterizing the closure mode of the phase space spanned by discrete lattices and Coxeter groups:

| Curvature Index $K$ | Corresponding Coxeter Group & Lattice Structure | Geometric & Physical Properties and Cosmological Role |
| :--- | :--- | :--- |
| **$K > 0$ (Positive Curvature Phase)** | Finite Coxeter groups ($F_4, H_4, E_8$)<br>Closed polytopes on the hypersphere $S^3$ | Bounded structures closing completely in finitely many vertices. Forms local matter condensation, gravitationally bound orbits, and Hopf-bundle winding regions. |
| **$K = 0$ (Zero Curvature Phase)** | Affine Coxeter groups ($\tilde{E}_8, \tilde{F}_4$)<br>Space-filling Euclidean crystal lattices | Flat critical gate where positive and negative curvatures cancel ($P_1 = 0, P_2 = 1$ reflection boundary). Platform for the Higgs crystal field and the critical medium ($\text{H}_2\text{O}$). |
| **$K < 0$ (Negative Curvature Phase)** | Compact hyperbolic Coxeter groups (e.g., $[5,3,3,3]$)<br>Non-crystallographic tilings of hyperbolic space $\mathbb{H}^4$ | Regions expanding space outward while suppressing infinite divergence via irrational interference of the golden ratio $\phi$. Carries cosmic expansion effects (geometric background of redshift). |

### 4.3.1 Direct Shortcut from $K < 0$ to $K > 0$ via Non-Crystallographic $H_4$

Whereas crystallographic root systems ($E_8 \to \tilde{E}_8$) must always pass through a flat crystallographic wall of $K = 0$ between $K < 0$ and $K > 0$, the **non-crystallographic Coxeter group $H_4$ ($[5,3,3]$)**, which embeds the golden ratio $\phi = \frac{1+\sqrt{5}}{2}$, **possesses no affine crystal lattice ($K = 0$)**.

As a result, the negative-curvature domain ($K < 0$) of the compact hyperbolic group ($[5,3,3,3]$, formed by adding one node to finite $H_4$) and the positive-curvature regular 600-cell ($H_4 \subset S^3$, $K > 0$) form a **geometric shortcut that leaps directly over the critical gate ($K = 0$)**, folding phases back across the fulcrum of orthogonal projection $P_1 + P_2 = 1$. This orthogonal bypass mechanism provides the algebraic foundation allowing positive-curvature matter condensation nuclei (galaxies and stellar systems) to dot discretely within a vast negative-curvature background (large-scale cosmic voids).
> **Supplementary Note Reference:** For the two-tier structure defining the dimensionless coupling ratio $\kappa$ (Tier 1: pure integer ratios and phase-excess coefficients $3\pi$ and $2$ independent of units or metrics; Tier 2: projection into 4D observational space and single calibration) and the structural correspondence table with differential geometry (general relativity), see [Supplementary Note: Integer Structure of Gear Ratios and Single Calibration](./ch04_gear_ratio_note.md).
---

## 4.4 Discrete Holonomy of Cyclic Group $C_n$ and Derivation of the Deflection Angle of Light

When state vectors step across the discrete lattice according to the cyclic frame rate $C_n$, the presence of a gradient in the projective Gram matrix $G_{ij}$ causes a minute phase-angle shift (**discrete holonomy deficit angle**) to accumulate along an open path.

### 4.4.1 Gradient of the Projective Gram Matrix and Refraction of Discrete Phase Steps

Consider light (a minimal-step phase mode propagating along the $P_2$ phase channel) passing near a mass node (coupling strength $\kappa$) with distance of closest approach (impact parameter) $b$.

Letting $s$ denote the dimensionless discrete step coordinate, $x$ the position along the trajectory measured from the point of closest approach, and $r = \sqrt{b^2 + x^2}$ the distance from the node center, the local phase-step gradient of frame rate $C_n$ induced by the projective Gram matrix $G_{ij}$ is given by:

$$
\frac{\partial \ln \sqrt{\det G}}{\partial b} \;\simeq\; \frac{\kappa b}{(b^2 + x^2)^{3/2}}
$$

Because light carries equal projective weight on both the spatial axes of $P_1$ and the phase axes of $P_2$ (orthogonal symmetry $1 + 1 = 2$), the total discrete holonomy rotation received from both channels is doubled.

### 4.4.2 Derivation of the Light Deflection Angle $\Delta\varphi = \frac{2\kappa_{\text{eff}}}{b}$

Summing this discrete holonomy rotation across all phase steps from infinity, past closest approach $b$, and back out to infinity ($x: -\infty \to +\infty$, evaluated via integral in the continuum limit) yields the total deflection angle $\Delta\varphi$:

$$
\Delta\varphi = 2 \int_{-\infty}^{+\infty} \frac{\kappa b}{(b^2 + x^2)^{3/2}} \, dx = 2\kappa b \left[ \frac{x}{b^2 \sqrt{b^2 + x^2}} \right]_{-\infty}^{+\infty} = \frac{4\kappa}{b}
$$

Normalizing the coupling parameter as $\kappa_{\text{eff}} = 2\kappa$ yields the deflection angle

$$
\Delta\varphi = \frac{2\kappa_{\text{eff}}}{b}
$$

in exact agreement with the classical prediction of general relativity. This arises not because "a rubber sheet of space is indented," but because **the non-uniformity of the projective Gram matrix $G_{ij}$ locally densifies the phase lattice of frame rate $C_n$, rotating the holonomy angle of discrete steps**.

---

## 4.5 Derivation of Mercury's Perihelion Precession via Accumulation of Non-Commutative Phase Skew

Next, consider a bound orbit (Mercury) circulating around a central mass node (the Sun). Let $a$ denote the semi-major axis and $e$ the eccentricity of the elliptical orbit (both defined as dimensionless lattice step ratios).

### 4.5.1 Second-Order Phase Residual of Quaternion Holonomy per Orbital Revolution

Setting $u = 1/r$ as the reciprocal of the distance from the central node and $\theta$ as the orbital phase angle, the discrete orbital equation in the Newtonian first-order approximation (a simple closed two-body phase lock) is

$$
\frac{d^2 u}{d\theta^2} + u = \frac{\kappa}{h^2}
$$

where $h$ is the dimensionless conserved quantity corresponding to orbital angular momentum, satisfying $p = a(1 - e^2) = \frac{h^2}{\kappa}$.

In actuality, however, phase updates occur under **non-commutative rotations** in 4-dimensional quaternion space (the meta-commutation skew introduced in Chapter 2) subject to the orthogonal constraint of the projective Gram matrix $G_{ij}$. Consequently, non-commutativity between rotational steps and radial steps inevitably generates a second-order phase correction term $3\kappa u^2$:

$$
\frac{d^2 u}{d\theta^2} + u = \frac{\kappa}{h^2} + 3\kappa u^2
$$

The coefficient $3$ originates from the **sum of the three spatial degrees of freedom (dimension $d = 3$)** as each of the three orthogonal spatial axes (pure imaginary quaternions $i, j, k$) settles its phase rotation while maintaining orthogonal projection $P_1 P_2 = 0$ with the radial direction (scalar axis $1$).

### 4.5.2 Exact Derivation and Numerical Verification of the Perihelion Precession Angle $\Delta\varpi = \frac{3\pi\kappa_{\text{eff}}}{a(1 - e^2)}$

Substituting the first-order solution $u_0(\theta) = \frac{1}{p}(1 + e \cos\theta)$ into the second-order non-commutative term $3\kappa u^2$ and extracting the secularly accumulating resonant term (the phase-drift component proportional to $\cos\theta$) over one orbital cycle ($\theta: 0 \to 2\pi$) gives:

$$
3\kappa u_0^2 = \frac{3\kappa}{p^2} \left( 1 + 2e\cos\theta + e^2\cos^2\theta \right) \;\longrightarrow\; \text{Resonant term: } \frac{6\kappa e}{p^2} \cos\theta
$$

Driven by this resonant term, the **dimensionless phase-angle advance per revolution of Mercury (one closed loop of frame rate $C_n$), i.e., the perihelion precession angle $\Delta\varpi$**, is uniquely determined as:

$$
\Delta\varpi = 2\pi \cdot \frac{3\kappa}{p} = \frac{6\pi\kappa}{a(1 - e^2)}
$$

Normalizing the coupling parameter via $\kappa_{\text{eff}} = 2\kappa$ yields

$$
\Delta\varpi = \frac{3\pi\kappa_{\text{eff}}}{a(1 - e^2)} \;\approx\; 5.02 \times 10^{-7}\text{ radians} \quad \left(\approx 0.1035\text{ arcsec per revolution}\right)
$$

What conventional astronomy expresses as "approximately $43$ arcseconds per century" is likewise not a measurement taken by a human clock, but simply the **cumulative result of this phase skew over $100$ cycles of the dimensionless orbital period ratio (gear ratio $T_{\text{Earth}} / T_{\text{Mercury}} \approx 4.152$, or roughly $415.2$ orbital loops): $0.1035\text{ arcsec} \times 415.2 \approx 43.0\text{ arcsec}$**.

```{figure} images/mercury_perihelion_precession.png
:name: fig-mercury-perihelion-precession
:width: 95%

**Figure 4.1: Perihelion precession of Mercury driven by the gradient of the projective Gram matrix $G_{ij}$ and non-commutative $C_n$ holonomy.** (Left) Precession of the elliptical semi-major axis accompanying discrete phase-step updates (coupling coefficient $\kappa$ exaggerated for visualization). (Right) Linear scaling of the cumulative perihelion precession angle versus Mercury's revolution count $N$, reproducing $43.0\text{ arcsec}$ at the Earth–Mercury orbital period ratio (gear ratio $4.152 \times 100 \approx 415.2$ cycles).
```

> **Note (Verification via Pure Discrete Simulation):**  
> In the left panel of this figure, the precessing elliptical orbit is rendered as a continuous line for intuitive comprehension of the phase geometry. For the verification simulation and figure (`mercury_pure_c10_precession.png`) demonstrating that perihelion precession emerges strictly from pure discrete $C_{10}$ cyclic steps—without continuous interpolation or external holonomy shifts—please refer to the dedicated repositories (`Solar-System-Orthogonal-Projection-Architecture` / `Solar-System-A4-Zero-Residue-Root-Diagram`) and their Zenodo archive (`v1.1.0`).

---

## 4.6 Discussion: Complete Unification of Quantum and Gravitational Phenomena

The **double-slit interference phenomenon** derived in Chapter 2 (Figure 2.1), along with the **light deflection angle and Mercury's perihelion precession** derived in this chapter, have traditionally been divided in modern physics into two mutually contradictory theoretical frameworks: "quantum mechanics (probability and wavefunctions)" and "general relativity (continuous spacetime and Riemannian metrics)."

In the mathematical model of this book, however, both are simply **different cross-sections of discrete holonomy governed by the cyclic frame rate $C_n$ and orthogonal projection ($P_1 + P_2 = 1$) on a high-dimensional lattice spanned by the generators of a principal ideal**.

- **Micro Limit (Slit Boundary):** The $C_n$ phase difference between two discrete phase paths is averaged on the $P_1$ screen, forming interference fringes.
- **Macro Limit (Massive Node):** The non-commutative skew of $C_n$ holonomy along the gradient of the projective Gram matrix $G_{ij}$ accumulates, producing light deflection and the perihelion precession of elliptical orbits.

In other words, there is no need to tack on ad hoc hypotheses such as "quantization of gravitons" or "compactification of extra dimensions" to unify quantum mechanics and gravity; **both coexist within a single discrete algebraic system from the very beginning**.
