# Supplementary Note: Integer Structure of Gear Ratios and Single Calibration (Chapter 4 Supplement)

## 1. Purpose of This Note and Clarification of the Critique

Regarding the dimensionless coupling ratio $\kappa$ introduced in Chapter 4, one might raise the critique that it "merely makes the Schwarzschild radius $r_s = \frac{2GM}{c^2}$ from general relativity dimensionless and renames it (reverse-engineering or post-hoc fitting toward a known conclusion)."

To address this question directly, this model explicitly separates its mathematical structure into the following **two tiers**:

1. **Tier 1: Pure Integer Ratios and Geometric Constants (a structure independent of units or observations)**
2. **Tier 2: Single Calibration (synchronization with the observational scale of the solar system)**

---

## 2. Tier 1: Pure Integer Ratios and Geometric Structure (Gear Ratios)

These are elements determined solely by the interlocking (gear ratios) of discrete rotations (cyclic groups $C_n$) and orthogonal projection ($P_1 + P_2 = 1$), without introducing any metric ($G, M, c$) or continuous time.

* **Reference Clock on the Solar Side (Tooth Count):**
  We set a reference frame count $N_{\text{sun}} = 720$ ($24 \times 30$), constructed from the fundamental lock period $24$ of the PP chain and the Coxeter number ($30$, etc.) of the $E_8$ / $H_4$ systems (see Appendix A for details).
* **Geometric Coefficients of Phase Excess ($3\pi$ and $2$):**
  Due to the structural difference between a "closed orbiting trajectory (planet)" and an "open passing trajectory (light)" below, the excess coefficient per orbit or per passage branches into pure constants.

### Comparison Between Closed and Open Trajectories

| Phenomenon | Nature of Trajectory | Coefficient (Pure Ratio) | Presence of $\pi$ and Reason | Meaning in the Discrete Model (Orthogonal Projection) | Projection Formula into Observational Space |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Perihelion Precession of Planets (e.g., Mercury)** | Closed orbiting trajectory (massive) | **$3\pi$** | **Yes** (because radial oscillation and angular rotation phases accumulate over a periodic $2\pi$ orbit) | Holonomy per orbit ($\frac{3}{2} \times 2\pi$) combining the projection offset onto the spatial plane ($P_1$), clock (frame rate) delay, and radial round-trip | $\Delta \phi = \dfrac{3\pi \kappa}{a(1 - e^2)}$ |
| **Light Deflection Angle** | Open passing trajectory (null trajectory) | **$2$** | **No** (because it is an aperiodic trajectory arriving from afar, passing once, and departing) | Result of light under the null condition picking up the symmetric response ($-\Delta$ and $+\Delta$) of $P_1 + P_2 = 1$ in equal proportion ($1 : 1$) ($1 + 1 = 2$) | $\alpha = \dfrac{2 \kappa}{b}$ |

*Note: Here, $a$ (semi-major axis), $e$ (eccentricity), and $b$ (closest approach distance) are orbital parameters applied when projecting and reading out the metric-free structure into observational space.*

---

## 3. "Light (Open Passing Trajectory)" and Discrete Geodesics via the Projection Gram Matrix $G_{ij}$

In this model, what general relativity calls a "null geodesic traveling through curved spacetime" is not a continuous indentation of space, but is defined via the **projection Gram matrix $G_{ij}$** and the **transition operator $\mathcal{M}_n = P_1 U_n P_1$** as follows:

* **Light (Phase Propagation Without Consuming Proper Frames):**
  Whereas massive planets are captured by the Sun's reference frame and trace periodic radial-angular loops (closed trajectories), light possesses **no residual proper rotation (stationary frames)** in the orthogonal projection $P_1 + P_2 = 1$; it is pure phase propagation that advances the frame transition $U_n$ straight outward at every step.
* **Bias in the Gram Matrix $G_{ij}$ Near the Sun:**
  The Sun's presence is represented not as a "heavy lump," but as a local projection condition (a shift in the inner-product balance of the Gram matrix $G_{ij}$ and the curvature index $K$) formed around it by the solar reference lock ($N_{\text{sun}} = 720$ frames, etc.). Far from the Sun, $G_{ij}$ is isotropic, whereas nearby, biases arise in frame ticking and angle measurement.
* **Why the Coefficient Is $2$ at a $1 : 1$ Ratio (Symmetric Response of $P_1 + P_2 = 1$):**
  The observational space $P_1$ (spatial component) and the complementary space $P_2$ (time / frame-rate component) always obey the conservation relation (orthogonal decomposition) **$P_1 + P_2 = 1$**.
  When a local projection bias ($\Delta = \kappa / r$) occurs near the Sun, to preserve the total sum of $1$, if one side ($P_2$, the frame-rate side) changes by $-\Delta$, the other side ($P_1$, the spatial-projection side) symmetrically exhibits a change of $+\Delta$.
  * Massive, slow-moving bodies consume most of each step on $P_2$ (maintaining their proper frame), so they barely pick up changes on the $P_1$ side and behave close to the Newtonian approximation (coefficient $1$).
  * By contrast, **light under the null condition** consumes no proper frames and passes straight through at every step with an **equal allocation ($1 : 1$) between $P_1$ and $P_2$**. Consequently, it picks up both the $P_2$-side bias ($1$) and the $P_1$-side bias ($1$) in **equal proportion ($1 : 1$)**, yielding the coefficient **$2$** ($\alpha = \dfrac{2\kappa}{b}$).
  * *(Note: Because it is an aperiodic, single pass from far away $\to$ near the Sun $\to$ far away, $\pi$ does not appear.)*

## Structural Comparison with Differential Geometry (General Relativity)

To clarify how this model "obtains the same geometric consequences as gravitational phenomena without using a metric or continuous time," the correspondence with concepts in general relativity (differential geometry) is summarized below.
Note that this table does not claim to replace or negate general relativity; rather, it is a "structural correspondence table" showing how a metric-free, discrete structure performs the same geometric roles.

| Role / Function | General Relativity (Differential Geometry) | This Model (Metric-Free / Discrete Structure) |
| :--- | :--- | :--- |
| **Fundamental Framework** | Continuous spacetime (4D manifold) and metric tensor $g_{\mu\nu}$ | Orthogonal projection decomposition $P_1 + P_2 = 1$ ($P_1 P_2 = 0$) and cyclic group $C_n$ |
| **Treatment of "Time"** | Continuous parameter $t$ (proper time $\tau$) | Discrete steps (frame rate / cyclic rotation $C_n$) |
| **Reference Inner Product / Angle** | Metric tensor $g_{ij}$ | Projection Gram matrix $G_{ij}$ |
| **Single-Step Connection Rule** | Christoffel connection coefficients $\Gamma^\lambda_{\mu\nu}$ | Transition operator $\mathcal{M}_n = P_1 U_n P_1$ (linking rule under changing $G_{ij}$) |
| **Irreducible True Distortion** | Riemann curvature tensor $R^\rho_{\sigma\mu\nu}$ | Curvature index $K$ (non-commutativity / bias of $G_{ij}$) |
| **Representation of Central Body (Sun)** | Mass $M$ and gravitational constant $G$ ($r_s = \frac{2GM}{c^2}$) | Local bias of $G_{ij}$ formed by the reference lock ($N_{\text{sun}} = 720$ frames) |
| **Light (Null Trajectory)** | Geodesic traveling at proper time $ds^2 = 0$ | Phase propagation passing through $P_1, P_2$ at $1:1$ without consuming proper frames |
| **Single-Orbit Shift (Holonomy)** | Excess angle from integrating connection $\Gamma$ over a closed loop ($3\pi\kappa/[a(1-e^2)]$ in weak field) | Uncanceled excess phase remaining in $P_1$ after completing a closed loop (coefficient $3\pi$ in weak field) |
| **Perspective on Gravity and Electromagnetism** | Described separately as spacetime curvature (gravity) and gauge fields (electromagnetism) | Hermitian decomposition of transition operator $\mathcal{M}_n$ (symmetric part $G_{ij}$ and antisymmetric part $F_{ij}$) |

*Note: The coefficients $3\pi$ (perihelion precession) and $2$ (light deflection) in the table are representative examples in the weak-field regime ($\kappa/r \ll 1$) near a spherically symmetric center. Under different symmetries or strong-bias regimes, they take different values corresponding to the respective group structure and $G_{ij}$.*

---

## 4. Tier 2: Single Calibration (Synchronization with the Observational Scale)

Only a **single point**—the dimensionless ratio $\kappa$ representing the absolute reference scale—is synchronized (calibrated) to the observational framework of the specific star known as the Sun.

Rather than forcing the claim that "every numerical value was derived solely from dividing huge integers from first principles," this is explicitly positioned as a **reference alignment that simplifies the model's structure and allows direct comparison with observed values (43 arcseconds/century and the light deflection angle).**

---

## 5. Conclusion: Why This Is Not "Post-Hoc Fitting (Reverse-Engineering)"

Adjusting one parameter to fit one observed phenomenon is merely "fitting (post-hoc tuning)."

However, in this model, using **only the single $\kappa$ fixed by calibration** and **without making any additional parameter adjustments**,

1. Mercury's perihelion precession, with the **closed-trajectory excess coefficient $3\pi$**,
2. Light deflection, with the **open-trajectory excess coefficient $2$** (a discrete null geodesic picking up the symmetric response of $P_1 + P_2 = 1$ equally), and
3. Orbital ratios with other planets (Venus, Earth, etc.)

—multiple phenomena with distinct geometric properties—**agree simultaneously**. Because the ratio between the coefficients $3\pi$ and $2$ is a pure constant determined by the structure of closed versus open trajectories independently of calibration, this simultaneous consistency under a single $\kappa$ demonstrates unified structural coherence rather than mere numerical matching.

---

*License: CC0 1.0 Universal (No Warranty)*
