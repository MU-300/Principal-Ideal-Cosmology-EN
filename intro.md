![Principal Ideal Cosmology](images/principal_ideal_cosmology_cover.jpg)

# Principal Ideal Cosmology

**— Discrete Algebraic Architecture via Orthogonal Projections, Coxeter Groups, and Hopf Bundles —**

* **Japanese Edition**: [日本語版（単項イデアルによる数理モデル宇宙論）](https://mu-300.github.io/Principal-Ideal-Cosmology/)
* **Author**: Moriaki Mizuno
> **研究手法と検証体制について / Note on Methodology & AI-Assisted Verification:**
> 本理論の核心的着想・公理系・宇宙論的枠組み（単項イデアルによる直交射影  $P_1 + P_2 = 1$ 、離散周期  $C_{10}$  に基づく位相折り畳みと再展開サイクル等）はすべて著者（Moriaki Mizuno）の独創によるものです。その上で、各命題の代数的整合性の点検、Pythonによる離散座標・群論シミュレーションの実装、図式化、および日英バイリンガル文書化のプロセスにおいて、AI（Gemini）による考察サポートおよび数値検証を活用しています。
>
> All core theoretical concepts, axioms, and the overarching cosmological framework presented in this work—including orthogonal projection via principal ideals ($P_1 + P_2 = 1$) and the bidirectional Phase Folding/Unfolding cycle governed by discrete period $C_{10}$—are the original work of the author (Moriaki Mizuno). Throughout the development process, AI (Gemini) was utilized as a collaborative analytical and verification assistant for checking algebraic consistency, implementing Python numerical/group-theoretic simulations, generating diagrams, and standardizing bilingual documentation.


* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。


---

## Introduction: In Response to Einstein and Bohr

This book, *Principal Ideal Cosmology*, is a response from pure algebra to the debate between Albert Einstein and Niels Bohr—a debate that divided 20th-century physics and remains unresolved among contemporary specialists.

At the time, the Einstein camp—which valued determinism and the geometry of continuous spacetime (Riemannian geometry)—and the Bohr camp—which advocated probabilistic interpretation and wave equations (the Copenhagen interpretation)—stood in sharp opposition across a deep divide separating microscopic quantum phenomena from macroscopic gravitational phenomena. Subsequent physics has maintained consistency with observation by layering countless free parameters, continuous components, conventional metrics ($g_{ij}$), as well as ad hoc assumptions such as "spontaneous symmetry breaking" and "singularities."

What prompted the author to intervene in this long-standing debate was neither mainstream wave equations nor Riemannian geometry, but an encounter with non-commutative, non-associative pure algebraic structures: **Quaternions** and **Octonions**. In particular, captivated by the beauty of the patterns formed when the [600-cell](https://mu-300.github.io/MU-300/600cell_c_n_rotation.html) is projected into three-dimensional space and rotated (see `600cell_c_n_rotation.html`), the author has published the various themes born in the process of unraveling this structure in the repository ([MU-300 top repository](https://github.com/MU-300)).Furthermore, through collaborative theoretical verification and numerical simulations (Python / Google Colab) conducted alongside modern AI agents, this work demonstrates that both the double-slit interference phenomenon and the perihelion precession of Mercury can be derived and verified within a single, unified algebraic system—without invoking human-defined metrics or continuous spacetime.

---

## Structure of This Book

### Part I: Axiomatic Foundations of Algebra and Geometry
* **Chapter 1 (`01_overview.md`): Overview of the Mathematical Model — Why "Principal Ideals"?**
  * Eliminates human-defined metrics and formulates the algebraic foundation based on orthogonal projections ($P_1 + P_2 = 1,\ P_1 P_2 = 0$) and dimensionless cyclic frame rates ($C_n$).
* **Chapter 2 (`02_frame_coxeter_hopf.md`): Cyclic Frame Rates $C_n$, Coxeter Groups, and Hopf Bundles**
  * Explores the algebraic hierarchy of quaternions, octonions, Coxeter group projections ($E_8 \to H_4$), and Hopf fibrations.

### Part II: Reconstruction of Modern Physics
* **Chapter 3 (`03_standard_model.md`): From the Standard Model to the Algebraic Model**
  * Reconstructs elementary particle classifications and interaction symmetries from discrete algebraic structures and $D_4$ triality.
* **Chapter 4 (`04_general_relativity.md`): From General Relativity to the Algebraic Model**
  * Derives gravitational phenomena and the perihelion precession of Mercury purely from discrete holonomy and projection geometry without continuous metric tensors.

### Part III: Genesis and Circulation of the Cosmos
* **Chapter 5 (`05_self_loop_cosmology.md`): Self-Loops and the Cyclic Architecture of the Universe**
  * Formulates cosmic evolution as a closed, self-consistent algebraic circulation rather than a linear timeline.
* **Chapter 6 (`06_cmb_reinterpretation.md`): Reinterpreting the Cosmic Microwave Background (CMB)**
  * Derives the CMB anisotropies as projection residues of discrete angular structures.
* **Chapter 7 (`07_cosmic_web_h4.md`): Galactic Filaments and Voids — Large-Scale Structure via $E_8 \to H_4$ Projection**
  * Explains the cosmic web architecture through quasi-periodic icosahedral symmetry ($H_4$) projected from the $E_8$ lattice.
* **Chapter 8 (`08_big_bang_reinterpretation.md`): Reinterpreting Phenomena Attributed to the Big Bang**
  * Redefines Hubble redshift and light-element abundance ratios through discrete phase geometry without an initial singularity.

### Part IV: The Solar System, Life, and Spatial Perception
* **Chapter 9 (`09_solar_plasma.md`): Solar System Hierarchy and Topological Fluid Plasma**
  * Describes dimensionless gear-ratio structures from the Sun–Jupiter barycenter to the outer boundary (Uranus's axial tilt) and $H_3 / H_4$ plasma topology.
* **Chapter 10 (`10_observer_conclusion.md`): The Observer's Standpoint and Conclusion**
  * Examines 4D quaternion spatial modulation, discrete growth algorithms manifested in flowering plants and butterflies, and the nature of algebraic observation.

### Appendices and References
* **Appendix A (`appendix_stellar_lock.md`): Discrete Phase-Lock Numbers and Hierarchical Branching in Stellar Nuclear Fusion Cycles**
  * Purely algebraic derivation of the minimal common base lock unit (24), the solar reference frame (720), and hierarchical phase-lock counts across all nuclear-fusing stars.
* **References (`references.md`)**
  * Foundational mathematical literature (including John H. Conway & Derek A. Smith, *On Quaternions and Octonions*) and records of collaborative verification with AI agents.

---

## Reader Questions and Discussions

Questions regarding the content of this book, feedback on mathematical verification, and reports of typographical errors are welcomed through the following channels:

- **Theoretical Questions & Discussions**: [GitHub Discussions](https://github.com/MU-300/Principal-Ideal-Cosmology-EN/discussions)
- **Errata & Notation Feedback**: [GitHub Issues](https://github.com/MU-300/Principal-Ideal-Cosmology-EN/issues) (You can also submit directly via the GitHub icon at the top right of each page.)
