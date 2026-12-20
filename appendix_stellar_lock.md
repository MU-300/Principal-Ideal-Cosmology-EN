# Appendix A: Discrete Phase-Lock Numbers and Hierarchical Branching in Stellar Nuclear Fusion Cycles

- **Author:** Moriaki Mizuno
- **License:** CC0 1.0 Universal (Public Domain)
- **Related Chapters:** Chapter 3 (`03_standard_model.md`), Chapter 9 (`09_solar_plasma.md`)

---

## A.1 Introduction: Classifying Stellar Evolution by "Phase-Lock Numbers" Rather Than "Mass and Temperature"

Conventional astrophysics classifies internal stellar structures and the progression of nuclear fusion using observer-defined continuous metrics such as "multiples of solar mass $M_\odot$" or "core temperatures in tens of millions of kelvins." Within the axiomatic system of this book ($P_1 + P_2 = 1, \; P_1 P_2 = 0$, and the cyclic frame rate $C_n$), however, no external rulers or thermometers exist whatsoever.

The essence of every nuclear-fusing star is uniquely governed by the **reference step count of the cyclic group $C_n$ (the discrete phase-lock number $N_{\text{lock}}$)** required to phase-lock hydrogen (open residual modes) into helium (a closed-shell stable mode) on the discrete lattice spanned by a principal-ideal generator.

---

## A.2 The Minimal Common Base Lock Unit Across All Stars: $N_{\text{base}} = 24$

For nuclear fusion reactions (the proton–proton chain reaction, or PP chain, and the CNO cycle) to proceed, the phase rotations of four protons (uncompensated residual modes in $P_1$ space) must synchronize and fold into a closed-shell structure (${}^4\text{He}$ nucleus) in which internal degrees of freedom cancel out completely.

As derived in Chapter 3, the unit group of the 4-dimensional Hurwitz quaternion ring—the **regular 24-cell (core of $F_4$, order $24$)**—is the minimal algebraic structure that simultaneously closes 3-dimensional spatial rotations and the double cover of internal spin phases ($2T \cong SL(2, \mathbb{F}_3)$). Consequently, regardless of stellar tier, the **minimal common base unit required to complete a single closed-shell lock is invariably $N_{\text{base}} = 24$**:

$$
N_{\text{base}} \;=\; |2T| \;=\; |\text{Vertices}(F_4\text{ 24-cell})| \;=\; 24
$$

---

## A.3 Purely Algebraic Derivation of the Solar Reference Frame Count $N_{\odot} = 720$

In the internal circulation of a solar-type star (an intermediate-scale phase-locked system corresponding to a G-type main-sequence star), multiplying the minimal base unit $24$ by symmetry factors of high-dimensional lattices establishes the **reference frame count $N_{\odot} = 720$** as its stationary lock period.

This integer $720$ is uniquely determined as the intersection (least-common-multiple synchronization point) of two independent algebraic pathways:

1. **Product with the Non-Crystallographic Coxeter Number $h(H_4) = 30$ ($24 \times 30 = 720$):**
   Phase coupling between the base lock $24$ (regular 24-cell) and the fundamental cyclic period (Coxeter number $h = 30$) of the 4-dimensional regular 600-cell $H_4$ forms a closed holonomy cycle of $720$ total steps.
2. **Orthogonal Projective Holonomy and $E_8 / A_4$ Coxeter Factors ($24 \times 3 \times 10 = 720$):**
   The action of the $3$ axial degrees of freedom of $D_4$ triality ($d = 3$) and the Coxeter number $h = 10$ of $A_4$ (or $H_3$) upon the base unit $24$—equivalently matching the order $|S_6| = 6! = 720$ of the symmetric group on $6$ elements—converges to the exact same integer.

$$
N_{\odot} \;=\; N_{\text{base}} \times h(H_4) \;=\; 24 \times 30 \;=\; 720
$$

---

## A.4 Hierarchical Branching Table of Nuclear-Fusing Stars ($24 \to 120 \to 720 \to 1440 \to 2160$)

While all nuclear-fusing stars share the common base lock $N_{\text{base}} = 24$, they branch into the following **five discrete phase-lock tiers** according to their core phase-lock density ($n_{\text{core}}$) and dominant cycle architecture (single-layer PP chain, composite PP + CNO cycles, or multi-shell structures):

| Stellar Tier (Discrete Phase Mode) | Reference Phase-Lock Count $N_{\text{lock}}$ | Algebraic Factorization & Symmetry Origin | Fusion Channels & Phase-Circulation Architecture |
| :--- | :--- | :--- | :--- |
| **Tier 1: Minimal Ignition Mode**<br>(Very low-mass, fully convective) | **$24$** | $24 \times 1$<br>(Minimal unit group $\lvert 2T \rvert$ of the regular 24-cell $F_4$) | Minimal single-layer PP1 chain lock. Internal convection synchronizes the entire interior uniformly at a single $24$-step period. |
| **Tier 2: Icosahedral Lock Mode**<br>(Low-mass, stable main sequence) | **$120$** | $24 \times 5$<br>(Vertices of the regular 600-cell $H_4$ / $\lvert 2I \rvert = 120$) | $H_4$ ($120$-unit) lock woven from $5$ regular 24-cells. PP1 and PP2 couplings close, sustaining an exceptionally long-lived stationary phase circulation. |
| **Tier 3: Standard Solar Frame**<br>(Solar-type main-sequence star) | **$720$** | $24 \times 30$<br>($F_4 \times h(H_4)$ / $\lvert S_6 \rvert = 6!$) | Dual-zone radiative and convective architecture. Standard balance dominated by the PP chain with minor CNO-cycle engagement ($720$-frame period). |
| **Tier 4: Double-Cover Macro-Circulation Mode**<br>(Intermediate- to high-mass main sequence) | **$1,440$** | $720 \times 2 = 24 \times 60$<br>(Double-wound architecture of the $H_4$ parent gear) | High-torque regime dominated by the CNO cycle. Convective core and radiative envelope counter-synchronize across a doubled $720$-phase loop. |
| **Tier 5: Triple-Triality Multi-Shell Mode**<br>(Supermassive, multi-shell burning) | **$2,160$** | $720 \times 3 = 24 \times 90$<br>(Full 3-phase unfolding of $D_4$ triality) | Extreme phase lock in which all three representations of $D_4$ ($8_v, 8_s, 8_c$) are driven simultaneously as independent concentric burning shells (H, He, C/O, etc.). |

---

## A.5 Conclusion: Scale-Invariant Integer Harmony from Stars to Life

The discrete hierarchy of phase-lock numbers $24 \to 120 \to 720 \to 1440 \to 2160$ presented in this appendix is not a continuous metric spectrum of stellar size or weight, but rather the **discrete eigenvalues (standing-wave nodes) permitted by orthogonal projection of a principal ideal**.

Remarkably, the solar reference frame $720$ (along with its integer multiples $1440$ and $2160$) resonates directly with the observer's spatial perception explored in Chapter 10 (the $720^\circ$ double-cover spin rotation of a full $360^\circ$ cycle) as well as integer partitions of Fibonacci rotation angles in flowering plants—demonstrating that a single integer harmony (a Principal Ideal) runs seamlessly from atomic nuclei to stars and to the perception of the observer.
