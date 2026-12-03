# Chapter 7: Galactic Filaments and Voids — Large-Scale Structure via $E_8 \to H_4$ Projection

- **Author:** Moriaki Mizuno
- **License:** CC0 1.0 Universal (Public Domain)
- **Corresponding Figures:** `images/e8_h4_cosmic_web_r092.png`, `images/e8_h4_cosmic_web_r135.png`

---

## 7.1 Introduction: Moving Beyond Temporal Evolution and Gravitational Collapse

Modern standard cosmology (the $\Lambda$CDM model) explains the large-scale structure of the universe (the cosmic web)—woven from galactic filaments and supervoids—as a "product of temporal evolution" driven by billions of years of gravitational collapse of primordial quantum fluctuations and dark matter. In this book, however, observer-defined continuous time, externally imposed metric tensors ($g_{ij}$), and any assumption of "spontaneous symmetry breaking" are completely eliminated.

In their place, we formulate the large-scale structure of the universe as a **"static geometric projection structure"** that emerges inevitably through dimensional descent (orthogonal projection) from the maximally symmetric 8-dimensional lattice $E_8$ to the 4-dimensional non-crystallographic Coxeter group $H_4$, combined with discretization under the cyclic frame rate $C_n$ (apoptosis: the spontaneous elimination of redundant degrees of freedom).

---

## 7.2 Mathematical Framework: Orthogonal Projection Operators ($P_1 + P_2 = 1$) and the Acceptance Window

The $E_8$ lattice defined in 8-dimensional Euclidean space $\mathbb{R}^8$ (an integer and half-integer lattice spanned by $240$ root vectors) is decomposed into a direct sum of two mutually orthogonal 4-dimensional $H_4$-invariant subspaces $V_{\parallel}$ and $V_{\perp}$ via the golden ratio $\phi = \frac{1+\sqrt{5}}{2}$ (the Elser–Sloane construction). Here, the orthogonal projection operators $P_1$ and $P_2$ are defined as follows:

- **$P_1$ (Observation Space / Continuous Skeleton Side):** Projection onto the 4-dimensional principal subspace $V_{\parallel}$ encompassing physical 3-dimensional space $\mathbb{R}^3$.
- **$P_2$ (Internal Degrees of Freedom / Discrete Boundary Side):** Projection onto the unobservable orthogonal complement $V_{\perp}$.

These satisfy the axioms of complete orthogonal decomposition:

$$
P_1 + P_2 = I_8, \qquad P_1 P_2 = 0, \qquad P_1^2 = P_1, \qquad P_2^2 = P_2
$$

Any lattice point $x \in \Lambda_{E_8}$ of $E_8$ decomposes uniquely as

$$
x = P_1 x + P_2 x
$$

However, projecting the component $P_1 x$ unrestrictedly into 3-dimensional space ($\pi_3$) would fill space uniformly. Therefore, we impose an acceptance window $W$ in the orthogonal complement $V_{\perp}$ on the $P_2$ side:

$$
W = \lbrace y \in V_{\perp} \mid r_{\text{void}} \le \|y\| \le r_{\text{wall}} \rbrace
$$

By discretely eliminating (via apoptosis) the degrees of freedom lying outside this acceptance window $W$, the set of nodes $\mathcal{S}$ realized in observation space $\mathbb{R}^3$ is uniquely determined:

$$
\mathcal{S} = \lbrace \pi_3(P_1 x) \mid x \in \Lambda_{E_8}, \; P_2 x \in W \rbrace
$$

---

## 7.3 Verification of Phase Transitions via Numerical Simulation

To verify the geometric validity of this model, we conducted numerical experiments (Python / Google Colab) using the cut-and-project method, extending the search range of the $E_8$ lattice to `bound = 3`, fixing the inner exclusion radius at `r_void = 0.30`, and varying the outer shell thickness `r_wall` of the acceptance window.

### 7.3.1 Formation of Discrete Filament Chains and the Central Void

```{figure} images/e8_h4_cosmic_web_r092.png
:name: e8-h4-cosmic-web-r092
:width: 95%

**Figure 7.1: Orthogonal projection $E_8 \to H_4$ at `bound = 3, r_void = 0.30, r_wall = 0.92, link_radius = 0.52`.** Under a thin acceptance window, even when higher-order long root vectors are included, not a single node penetrates the interior of the central dashed circle (`CENTRAL VOID`), while discrete filament chains and $60^\circ$-symmetric minimal simplex clusters precipitate along the outer perimeter.
