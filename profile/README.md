# Cognitive Atlas — Independent Research Lab

**Principal Investigator:** Fabien Déchery ([ORCID 0009-0004-3609-4683](https://orcid.org/0009-0004-3609-4683)) · France · `fabien.dechery@cognitive-atlas.com`

Open-science archive for the **Foundation (`E1`, 6 articles)** and **Emergence (`E2`, 15 core articles)** research programmes: deriving quantum/relativistic syntax from bounded physical access and microscopic hadronic, nuclear, atomic, gauge, and 4D flavor physics from self-trapped nonlinear fields and the Dirac heat kernel—backed end-to-end by **HAL** archival deposits (`21/21` permanent IDs) and machine-checked **Lean 4** verification (`190` modules, `601` `#print axioms`, `0 sorry`).

> **Start here:** Read the self-contained architectural guide [**`Programme_Overview_E1_E2.pdf`**](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/Programme_Overview_E1_E2.pdf) or browse all `21` articles and Supplementary Materials in [**`tetralogy-papers`**](https://github.com/Cognitive-Atlas/tetralogy-papers).

---

## Repositories (`Release v1.0`, `2027-01-01`)

| Repository | Purpose | Scale & Verification | License |
|:---|:---|:---|:---:|
| [**`tetralogy-papers`**](https://github.com/Cognitive-Atlas/tetralogy-papers) | Complete PDF + SM archive (`E1-I..VI`, `E2-0..XIV`), overview PDF, `llms.txt`, `programme_index.json` | `21` core articles (`37` PDFs + overview), all linked to generic HAL URLs | `CC BY-NC-ND 4.0` |
| [**`tetralogy-lean4`**](https://github.com/Cognitive-Atlas/tetralogy-lean4) | Standalone **zero-Mathlib** Lean 4 (`v4.36.0-rc2`) verification suite + typed inter-article bridges | `20/21` articles, `129` files, `14,200` non-blank lines, `459` `#print axioms`, **`0` custom axioms, `0 sorry`** | `MIT` |
| [**`yang-mills-mass-gap-lean4`**](https://github.com/Cognitive-Atlas/yang-mills-mass-gap-lean4) | Isolated **Mathlib** Lean 4 formalization of the conditional mass-gap architecture (`E2-VI-A`) | `61` active modules, `11,689` non-blank lines, `232` declarations, `142` `#print axioms`, `11` explicitly isolated custom axioms, **`0 sorry`** | `MIT` |
| [**`nuclear-soliton-chart`**](https://github.com/Cognitive-Atlas/nuclear-soliton-chart) | Open nuclear dataset & clean-room Python solvers (`E2-IX..XII`, locked zero-fit `BTIR_280 v4`) | `706` even–even + `116` odd-A + `24` odd–odd nuclei, causal TOV EOS, SHA-256 verification suite | `MIT` |

---

## Logical Architecture (`E1 -> E2`, Strictly Acyclic)

```mermaid
flowchart LR
  subgraph E1["Programme I — Foundation (E1: 6 articles)"]
    direction TB
    A1["Act I: Objectivity Triad & RAGE/SSR<br/>(E1-I, E1-II)"] --> A2["Act II: Probe Axioms & Spectral Screening<br/>(E1-III, E1-IV)"]
    A2 --> A3["Act III: QG Category Error & Double Solution<br/>(E1-V, E1-VI)"]
  end
  subgraph E2["Programme II — Emergence (E2: 15 core articles)"]
    direction TB
    B1["Acts I–II: Stabilization, Moduli & B=1 Soliton<br/>(E2-0..IV)"] --> B2["Act III: Emergent Action A_F & Conditional Mass Gap<br/>(E2-V, E2-VI-A)"]
    B2 --> B3["Act IV: Proton Stability, CPT & Truncation Anatomy<br/>(E2-VII, E2-VIII)"]
    B3 --> B4["Act V: YM Gradient Flow, Few-Body & 706-ee Nuclei<br/>(E2-IX..XI)"]
    B4 --> B5["Act VI: Solitonic Atoms, Gauge Matching & 4D Flavor<br/>(E2-XII..XIV)"]
  end
  E1 --> E2
```

### Programme I — Foundation (`E1-I..VI`)

<p align="center">
  <img src="figures/Figure_1_Foundation_Programme.png" alt="Foundation Programme E1 Architecture" width="720">
</p>

| ID | Canonical Title | PDF / SM | HAL Archive | Lean 4 (`#ax`) | Explicit Open Frontier |
|:---|:---|:---:|:---:|:---:|:---|
| **E1-I** | *The Objectivity Triad — A Structural Replacement for the Classical Template* | [PDF (31p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-I/E1-I_Objectivity_Triad.pdf) | [hal-05854378](https://hal.science/hal-05854378) | [26 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_I_ObjectivityTriad) | Dynamical mechanism for localization deferred to E1-II; operational QFT axioms to E1-III. |
| **E1-II** | *From Robustness to Stabilization: Why the Physical World Requires Nonlinear Dynamics* | [PDF (25p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-II/E1-II_Structural_Stability.pdf) | [hal-05854377](https://hal.science/hal-05854377) | [27 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_II_StructuralStability) | Explicit 23-family classification deferred to E2-0; smooth 3+1D Double Solution to E1-VI. |
| **E1-III** | *Ontological Constraints on Epistemic Syntax: How Bounded Physical Access Shapes Quantum and Relativistic Axioms* | [PDF (40p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-III/E1-III_Wightman_From_Axioms.pdf) | [hal-05854375](https://hal.science/hal-05854375) | [31 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_III_ProbeAxioms) | Explicitly separates operational syntax closure from dynamical postulates (curvature, Yang-Mills gap). |
| **E1-IV** | *Screening as Syntactic Limitation: Nine Puzzles of Quantum Mechanics from a Single Hilbert-Space Constraint* | [PDF (31p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-IV/E1-IV_Screening_Nine_Phenomena.pdf) | [hal-05855760](https://hal.science/hal-05855760) | [24 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_IV_Screening) | Quantitative proper-time truncation anatomy developed in E2-VIII. |
| **E1-V** | *The Incompatibility of Quantum and Gravitational Formalisms: Why Quantum Gravity is a Category Error* | [PDF (33p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-V/E1-V_QG_Category_Error.pdf) | [hal-05857958](https://hal.science/hal-05857958) | [18 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_V_QGCategoryError) | Consistent with perturbative fixed-background O(hbar G) EFT; macroscopic gravity dynamics lie outside E1. |
| **E1-VI** | *A Solitonic Architecture for de Broglie's Double Solution: The Self-Consistent Soliton as Physical u-Wave* | [PDF (39p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E1/E1-VI/E1-VI_Double_Solution.pdf) | [hal-05858028](https://hal.science/hal-05858028) | [21 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E1_Foundations/articles/E1_VI_DoubleSolution) | (3+1)D Born equilibration and nonlocal Bell violation (S > 2) remain open. |

### Programme II — Emergence (`E2-0..XIV`)

<p align="center">
  <img src="figures/Figure_2_Emergence_E1_E2.png" alt="Emergence Programme E2 Architecture" width="720">
</p>

| ID | Canonical Title | PDF / SM | HAL Archive | Lean 4 (`#ax`) | Explicit Open Frontier |
|:---|:---|:---:|:---:|:---:|:---|
| **E2-0** | *Structural Stabilization and Spectral Truncation in Nonlinear Wave Models* | [PDF (25p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-0/E2-0_Structural_Stabilization.pdf) · [SM (19p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-0/E2-0_SM.pdf) | [hal-05787457](https://hal.science/hal-05787457) | [14 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_0_StructuralStabilization) | Extension from (1+1)D proof-of-concept to (3+1)D baryons handled in E2-I..IV. |
| **E2-I** | *Spectral Emergence from Topological Solitons: A Unified Equivariant Quantization Framework for Flavor and Isospin Multiplets* | [PDF (25p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-I/E2-I_Spectral_Emergence.pdf) · [SM (19p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-I/E2-I_SM.pdf) | [hal-05751208](https://hal.science/hal-05751208) | [14 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_I_SpectralEmergence) | Moduli topology filters global multiplets; local gauge dynamics derived in E2-V. |
| **E2-II** | *Emergent Chirality from Radiative Pseudoscalar Generation in Nonlinear Spinor Solitons* | [PDF (20p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-II/E2-II_Emergent_Chirality.pdf) · [SM (15p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-II/E2-II_SM.pdf) | [hal-05751216](https://hal.science/hal-05751216) | [12 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_II_EmergentChirality) | 3+1D chiral soliton observables computed in E2-III. |
| **E2-III** | *Baryon Observables as Projections of a Single Heat Kernel* | [PDF (25p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-III/E2-III_Baryon_Observables.pdf) · [SM (30p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-III/E2-III_SM.pdf) | [hal-05751221](https://hal.science/hal-05751221) | [11 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_III_BaryonObservables) | Exposes ordered UV-to-IR deficit hierarchy analyzed further in E2-VIII. |
| **E2-IV** | *Self-Consistency of the Chiral Soliton: The Heat Kernel Constrains the Lagrangian* | [PDF (22p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-IV/E2-IV_Self_Consistency.pdf) · [SM (13p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-IV/E2-IV_SM.pdf) | [hal-05787614](https://hal.science/hal-05787614) | [10 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_IV_SelfConsistency) | Physical-m_pi vector-meson stabilization remains an open multi-body frontier. |
| **E2-V** | *From Spectrum to Action: How the Heat Kernel Generates the Standard Model* | [PDF (28p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-V/E2-V_Emergent_Lagrangian.pdf) · [SM (36p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-V/E2-V_SM.pdf) | [hal-05793301](https://hal.science/hal-05793301) | [13 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_V_EmergentLagrangian) | Three-stage Higgs mass audit is conditional on singlet portal lambda_Hsigma*. |
| **E2-VI-A** | *Spectral Mass Gap in Self-Consistent Soliton Backgrounds: Emergence, Classification and Spectral Truncation* | [PDF (51p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VI-A/E2-VI_Mass_Gap.pdf) · [SM1 (40p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VI-A/E2-VI_SM.pdf) · [SM2 (38p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VI-A/E2-VI_SM2_Lean.pdf) | [hal-05793310](https://hal.science/hal-05793310) | [142 `#ax` (Mathlib)](https://github.com/Cognitive-Atlas/yang-mills-mass-gap-lean4) | Unconditional continuum Yang-Mills closure of (H_cont, H_vec, H_ps) remains explicitly open. |
| **E2-VII** | *Nucleon and Antinucleon Identity and Asymmetry from Emergent Isorotation: CPT Spectral Anatomy of the Chiral Soliton* | [PDF (25p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VII/E2-VII_Nucleon_Identity.pdf) · [SM (28p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VII/E2-VII_SM.pdf) | [hal-05793312](https://hal.science/hal-05793312) | [11 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_VII_NucleonIdentity) | Cottingham electromagnetic shift uses external central input (-0.76 MeV). |
| **E2-VIII** | *Spectral Truncation Anatomy of the Heat Kernel: From One-Body Projections to Multi-Body Spectral Content* | [PDF (34p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VIII/E2-VIII_Spectral_Truncation_Anatomy.pdf) · [SM (54p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-VIII/E2-VIII_SM.pdf) | [hal-05841411](https://hal.science/hal-05841411) | [10 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_VIII_ScreeningAnatomy) | Multi-body Class C/D mesonic corrections deferred to Act V. |
| **E2-IX** | *From Yang--Mills Gradient Flow to Chiral Solitons: Koopman Linearization and Multi-Scale Spectral Emergence* | [PDF (26p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-IX/E2-IX_YM_Unification.pdf) · [SM (27p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-IX/E2-IX_SM.pdf) | [hal-05900992](https://hal.science/hal-05900992) | [20 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_IX_YMUnification) | Full non-perturbative multi-instanton liquid beyond Q = 2 remains open. |
| **E2-X** | *Multi-Baryon Solitons: Atiyah--Hitchin Moduli, Nucleon--Nucleon Dynamics, and Dense Nuclear Matter* | [PDF (43p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-X/E2-X_Multi_Baryon.pdf) · [SM (53p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-X/E2-X_SM.pdf) | [hal-05900993](https://hal.science/hal-05900993) | [39 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_X_MultiBaryon) | Residual B=1 truncation on E_d/a_s and explicit 3N SRG for 3H/4He. |
| **E2-XI** | *Global Nuclear Structure from a Single-Scale Chiral-Soliton Interaction* | [PDF (44p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XI/E2-XI_Nuclear_Structure.pdf) · [SM (79p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XI/E2-XI_SM.pdf) | [hal-05900994](https://hal.science/hal-05900994) | [47 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XI_NuclearStructure) | Light nuclei (12 <= A < 60), 56/78Ni softness, and 26O drip line. |
| **E2-XII** | *Point-Like Leptons and Solitonic Atomic Spectra from Four-Dimensional Yang--Mills Topology* | [PDF (31p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XII/E2-XII_Unified_Atom.pdf) · [SM (15p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XII/E2-XII_SM.pdf) | [hal-05897175](https://hal.science/hal-05897175) | [22 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XII_UnifiedAtom) | Vector-meson dressing of r_E^p (0.890 vs 0.841 fm). |
| **E2-XIII** | *Peter--Weyl Gauge Matching, Proton Stability, and Flavor Bounds from Nonlinear SU(2) Yang--Mills* | [PDF (35p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XIII/E2-XIII_SM_Closure.pdf) · [SM (16p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XIII/E2-XIII_SM.pdf) | [hal-05897174](https://hal.science/hal-05897174) | [30 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XIII_SMClosure) | T^2 surrogate and quark fine-tuning directly addressed in E2-XIV. |
| **E2-XIV** | *Flavor and CP Violation in Strictly Four Dimensions: Modular No-Go Theorems and Collective Hopf-Sphere Unification* | [PDF (37p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XIV/E2-XIV_FourD_Flavor_Hopf.pdf) · [SM (11p)](https://github.com/Cognitive-Atlas/tetralogy-papers/blob/main/papers/E2/E2-XIV/E2-XIV_SM.pdf) | [hal-05928423](https://hal.science/hal-05928423) | [37 `#ax`](https://github.com/Cognitive-Atlas/tetralogy-lean4/tree/main/E2_Emergence/articles/E2_XIV_FlavorHopfUnification) | Branch III Strong CP (bar_theta = -2.07 rad, axion req.), 6-edge Yukawa origin, N_g = 3 input. |

---

## Reproducibility & Epistemic Transparency

- **One-Command Verification:** Every Lean 4 package compiles from scratch in clean-room mode (`python3 verify_all.py` in `tetralogy-lean4`; `lake exe cache get && lake build` in `yang-mills-mass-gap-lean4`), and `nuclear-soliton-chart` runs an automated SHA-256 + solver verification suite (`python3 scripts/verify_dataset.py`).
- **Explicit Open Frontiers:** No theorem is overclaimed. Every conditional hypothesis (`E2-VI-A` Theorem 2 under `(H_cont, H_vec, H_ps)` and its 11 isolated axioms), negative control (`CheckNegative.lean`), and unresolved open boundary (`OpenFrontiers.lean`) is documented verbatim.
- **Forthcoming Releases:** Subsequent companion works (constructive Yang–Mills mass-gap companions and downstream macroscopic programmes) will be published upon archival deposit.
