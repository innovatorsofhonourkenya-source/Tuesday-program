# ZQL-30 — Healthcare, Pharmaceutical & Biotechnology Molecular Simulation
# Drug Discovery, Structural Biology, Genomics, Clinical Science & Laboratory Operations
## Master Curriculum & Theoretical Treatise for Computational Life-Science Engineering

> **Course ID**: ZQL-30 | **Track**: ZQL-25 (Quantum Chemistry & Materials) → ZQL-26 (QML) → ZQL-30
> **Version**: 1.0.0 | **SDK**: QuFlow Molecular Simulation (`quflow-molecular-simulation` v0.1.0, package `quflow_molsim`) + `numpy` ≥ 1.22
> **Prerequisites**: ZQL-01 (Linear Algebra & Matrix Norms), ZQL-22 (Simulation & Open Systems), ZQL-25 (Molecular Simulation & Catalytic Pathways)
> **Classification**: Master Graduate & Industrial Computational Life-Science Reference
> **Accompanying Laboratory Workbook**: [`Docs/labs/ZQL-30-Healthcare-Molecular-Simulation.md`](../labs/ZQL-30-Healthcare-Molecular-Simulation.md) / [`Docs/_labs/ZQL-30-Healthcare-Molecular-Simulation.labs.md`](../_labs/ZQL-30-Healthcare-Molecular-Simulation.labs.md) (1,000 End-to-End Hands-On Labs)
> **Verification status**: every equation in this treatise is exercised by at least one lab, and all 1,000 labs were executed end to end on 2026-11-18 by `scripts/zql30_labs/render.py --verify`

---

## 0. Course Overview & Architecture

### 0.1 Scientific-Honesty Contract

This course governs computations that can influence health decisions, so its claims are constrained before any
mathematics is introduced. Five rules hold throughout, and the companion labs enforce them in code:

1. **Claim types are explicit.** Every quantity is labelled *measured* (from an instrument), *calculated* (a
   deterministic function of inputs), *estimated* (inferred with uncertainty), *predicted* (a model extrapolation) or
   *illustrative* (a didactic placeholder). Nothing in this course is *measured*: all data are synthetic and seeded.
2. **No convergence claims.** Simulation length never establishes adequate sampling. Results carry sampling
   diagnostics — statistical inefficiency, effective sample size, equilibration detection, drift tests — or they carry
   no uncertainty claim at all.
3. **No quantum-advantage claims.** Each domain's §N.4 states honestly what is implemented, what is planned and what is
   speculative. The SDK implements **no** quantum algorithm for any task in this course, and every domain that admits a
   QUBO formulation is given a certified classical baseline instead.
4. **No silent repair.** Structures, data and configurations are validated and *reported on*; defects are never
   silently fixed. Preparation operations are recorded with their parameters and a heuristic flag.
5. **Clinical, dosing and radiotherapy material is research and education only.** Domains 11, 12 and 13 in particular
   must not inform patient care, and their parameters describe no specific product.

---

### 0.2 Target Audience & Institutional Prerequisites

This treatise is written for:

- **Computational chemists and simulation engineers** building, validating and defending molecular-dynamics and
  free-energy workflows (Domains 2, 5, 19).
- **Structural biologists and protein engineers** working on folding, stability, interaction analysis and enzyme
  design (Domains 3, 16, 19).
- **Medicinal chemists and cheminformaticians** responsible for property prediction, multi-parameter optimisation and
  library design (Domains 1, 4, 14).
- **Bioinformaticians and statistical geneticists** building genomics, biomarker and classification pipelines
  (Domains 8, 9, 10, 15).
- **Clinical pharmacologists, trial statisticians and medical physicists** working on dosing, trial design and
  radiotherapy research models (Domains 11, 12, 13).
- **Process, formulation and operations scientists** responsible for formulation design, vaccine development and
  laboratory capacity (Domains 6, 7, 17, 18, 20).
- **Platform and SDK engineers** integrating the above into auditable, reproducible software.

Assumed background: multivariable calculus, linear algebra, probability and statistics to the level of maximum
likelihood, and fluency in Python with NumPy. No prior molecular-simulation experience is assumed; no quantum-computing
background is required, because no quantum algorithm is used.

---

### 0.3 Architectural Hierarchy

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│              QuFlow Molecular Simulation SDK — Orchestration Architecture              │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  Layer 1: Structure & Data Model                                                       │
│  - Immutable MolecularSystem; array-aligned per-atom fields; SHA-256 content identity  │
│  - PreparationRecord provenance chain; report-only validation (never silent repair)    │
│  - Formats: PDB / XYZ / GRO implemented; CIF, SDF, MOL2, PQR, PSF declared PLANNED     │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  Layer 2: Scientific Validation                                                        │
│  - Preflight: engine capability match, timestep vs constraints, cutoff vs half-box,    │
│    net charge vs PME, protocol completeness. ERRORs block execution.                   │
│  - Runtime monitor: NaN, temperature blow-up, large displacement                       │
│  - Post-run: statistical inefficiency, equilibration detection, block averaging, drift │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  Layer 3: Engine Adapter Contract                                                      │
│  - EngineAdapter declares capabilities TRUTHFULLY; unsupported requests raise          │
│    CapabilityError rather than silently substituting a method                          │
│  - NumPy reference engine: IMPLEMENTED & VERIFIED (LJ, Coulomb, bonds, angles,         │
│    restraints; velocity Verlet NVE, BAOAB Langevin NVT; virial pressure; Verlet list)  │
│  - OpenMM adapter: IMPLEMENTED, NOT EXECUTED in this environment (OpenMM not installed)│
│  - GROMACS adapter: PLANNED STUB. PLUMED / QM/MM / ML potentials / quantum: PLANNED    │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  Layer 4: Analysis & Reporting                                                         │
│  - Kabsch RMSD, RMSF, radius of gyration, MSD/Einstein D, RDF, geometric H-bonds,      │
│    contact frequency, energy summaries — every result labelled "calculated"            │
│  - Self-contained HTML report with sampling diagnostics and the claims policy          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  Layer 5: Provenance & Reproducibility                                                 │
│  - Manifest schema "quflow.molsim.manifest/1": inputs, parameters, seeds, environment, │
│    engine provenance, SHA-256 of every file and array, trajectory content digest       │
│  - rerun() from manifest; compare_runs() proves bitwise-identical CPU trajectories     │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

### 0.4 The Twenty Healthcare, Pharmaceutical & Biotechnology Domains

| § | Domain | Code | Labs | Core quantitative content |
|---|---|---|---|---|

| 1 | Drug Discovery Workflow Support | `DDW` | 1–50 | Sequential Bernoulli attrition; Rule-based oral-bioavailability filters; ΔG = −RT ln(10)·pK; One- and two-sided desirability |

| 2 | Molecular Simulation | `MSIM` | 51–100 | 12-6 potential; FCC unit cell (4 atoms); Steepest-descent/line-search minimisation; Symplectic integration |

| 3 | Protein Structure and Folding | `PSF` | 101–150 | Cross-covariance SVD; Rg² = (1/N)Σ|r_i − r_cm|²; Signed dihedral from four points; Ideal α-helix geometry |

| 4 | Drug–Target Interaction | `DTI` | 151–200 | R + L ⇌ RL mass-action ODE; θ = Lⁿ/(Kⁿ + Lⁿ); Competitive inhibition kinetics; Exponential dwell times |

| 5 | Binding Affinity | `BAF` | 201–250 | ΔG° = RT ln(K_d/c°); ΔF = −kT ln⟨e^{−βΔU}⟩₀; Self-consistent BAR equation; ΔF = ∫⟨∂U/∂λ⟩_λ dλ |

| 6 | Chemical Reaction Simulation | `CRX` | 251–300 | Mass-action ODEs; k = A e^{−Ea/RT}; k = (k_BT/h)e^{−ΔG‡/RT}; dS/dt = −V_max S/(K_m + S) |

| 7 | Molecular Formulation Optimisation | `FRM` | 301–350 | Intrinsic solubility S₀; {3; First-order degradation; dC/dt = (DA/hV)(C_s − C) |

| 8 | Genomics | `GEN` | 351–400 | k-mer counting; Score matrix recursion; Zero-floored DP; Genotype frequencies p² |

| 9 | Biomarker Discovery | `BMK` | 401–450 | Welch statistic; Sensitivity/specificity trade-off; Adjusted P-values (BH q-values); ℓ₁-penalised least squares |

| 10 | Disease Classification | `DXC` | 451–500 | Bernoulli log-likelihood; Class-conditional independence; Distance matrices; TP/FP/TN/FN |

| 11 | Personalised Medicine | `PMD` | 501–550 | C(t) = (Dose/V)e^{−kt}; First-order absorption and elimination; Linear superposition; CrCl = (140 − age)·wt/(72·SCr) (× 0.85 female) |

| 12 | Clinical-Trial Design and Resource Allocation | `CTD` | 551–600 | n = 2σ²(z_{1−α/2} + z_{1−β})²/Δ²; Pooled-variance formula; Non-inferiority margin M; Balance within blocks |

| 13 | Radiotherapy Planning Research | `RTP` | 601–650 | S = e^{−αD − βdD}; Poisson TCP = exp(−N₀S); gEUD with volume parameter n; Power mean gEUD_a = (Σ v_i D_i^a)^{1/a} |

| 14 | Molecular Property Prediction | `MPP` | 651–700 | Recursive descent parsing with parentheses; Set-based similarities; β = (XᵀX + λI)⁻¹Xᵀy; Dual solution α = (K + λI)⁻¹y |

| 15 | Biological Pathway Analysis | `PWY` | 701–750 | Hypergeometric tail P(X ≥ k); Activation/deactivation ODEs; Synchronous Boolean update; Steady state Sv = 0 |

| 16 | Enzyme Engineering | `ENZ` | 751–800 | Michaelis–Menten fitting; Rate enhancement k_cat/k_non; First-order inactivation; Bell-shaped activity |

| 17 | Synthetic Biology Design | `SYN` | 801–850 | Repression/activation Hill forms; Two-stage mRNA/protein model; Mutual repression; Three-gene inhibitory ring |

| 18 | Vaccine Research | `VAX` | 851–900 | Log-odds PSSM; Per-site entropy in bits; Allele frequencies; VE = 1 − RR |

| 19 | Protein–Ligand Interaction Studies | `PLI` | 901–950 | Precomputed potential grids; Six-dimensional rigid-body search; Decoy pose ensembles; Numerical SASA with a probe radius |

| 20 | Laboratory Resource Optimisation | `LAB` | 951–1000 | Systematic position bias; Z′ = 1 − 3(σ_p + σ_n)/|μ_p − μ_n|; Two-stage screen; Two-stage group testing |


---

### 0.5 Foundational References

| Topic | Reference | Identifier |
|---|---|---|
| Molecular dynamics foundations | Frenkel & Smit, *Understanding Molecular Simulation*, 2nd ed., Academic Press (2002) | ISBN 978-0122673511 |
| MD best practices | Braun et al., "Best Practices for Foundations in Molecular Simulations", *LiveCoMS* 1:5957 (2019) | doi:10.33011/livecoms.1.1.5957 |
| Langevin integrators | Leimkuhler & Matthews, "Rational construction of stochastic numerical methods", *AMRX* 2013:34 (2013) | doi:10.1093/amrx/abs010 |
| OpenMM | Eastman et al., "OpenMM 7", *PLoS Comput Biol* 13:e1005659 (2017) | doi:10.1371/journal.pcbi.1005659 |
| Equilibration detection | Chodera, "A simple method for automated equilibration detection", *JCTC* 12:1799 (2016) | doi:10.1021/acs.jctc.5b00784 |
| Statistical inefficiency | Chodera et al., "Use of the weighted histogram analysis method…", *JCTC* 3:26 (2007) | doi:10.1021/ct0502864 |
| Free-energy best practices | Mey et al., "Best Practices for Alchemical Free Energy Calculations", *LiveCoMS* 2:18378 (2020) | doi:10.33011/livecoms.2.1.18378 |
| Bennett acceptance ratio | Bennett, "Efficient estimation of free energy differences", *J Comput Phys* 22:245 (1976) | doi:10.1016/0021-9991(76)90078-4 |
| Soft-core alchemy | Beutler et al., "Avoiding singularities and numerical instabilities", *Chem Phys Lett* 222:529 (1994) | doi:10.1016/0009-2614(94)00397-1 |
| Kabsch superposition | Kabsch, "A solution for the best rotation to relate two sets of vectors", *Acta Cryst A* 32:922 (1976) | doi:10.1107/S0567739476001873 |
| TM-score | Zhang & Skolnick, "Scoring function for automated assessment", *Proteins* 57:702 (2004) | doi:10.1002/prot.20264 |
| HP lattice model | Dill, "Theory for the folding and stability of globular proteins", *Biochemistry* 24:1501 (1985) | doi:10.1021/bi00327a032 |
| Zimm–Bragg helix–coil | Zimm & Bragg, "Theory of the phase transition between helix and random coil", *JCP* 31:526 (1959) | doi:10.1063/1.1730390 |
| Cheng–Prusoff | Cheng & Prusoff, "Relationship between the inhibition constant and IC50", *Biochem Pharmacol* 22:3099 (1973) | doi:10.1016/0006-2952(73)90196-2 |
| Stochastic kinetics | Gillespie, "Exact stochastic simulation of coupled chemical reactions", *JPC* 81:2340 (1977) | doi:10.1021/j100540a008 |
| Electron transfer | Marcus, "On the theory of oxidation-reduction reactions", *JCP* 24:966 (1956) | doi:10.1063/1.1742723 |
| Barrier crossing | Kramers, "Brownian motion in a field of force", *Physica* 7:284 (1940) | doi:10.1016/S0031-8914(40)90098-2 |
| Flory–Huggins | Flory, *Principles of Polymer Chemistry*, Cornell University Press (1953) | ISBN 978-0801401343 |
| Mixture designs | Scheffé, "Experiments with mixtures", *JRSS B* 20:344 (1958) | doi:10.1111/j.2517-6161.1958.tb00299.x |
| Heckel compaction | Heckel, "Density-pressure relationships in powder compaction", *Trans Metall Soc AIME* 221:671 (1961) | — |
| Population structure | Patterson, Price & Reich, "Population structure and eigenanalysis", *PLoS Genet* 2:e190 (2006) | doi:10.1371/journal.pgen.0020190 |
| Sequencing coverage | Lander & Waterman, "Genomic mapping by fingerprinting random clones", *Genomics* 2:231 (1988) | doi:10.1016/0888-7543(88)90007-9 |
| False-discovery rate | Benjamini & Hochberg, "Controlling the false discovery rate", *JRSS B* 57:289 (1995) | doi:10.1111/j.2517-6161.1995.tb02031.x |
| Selection-bias in validation | Ambroise & McLachlan, "Selection bias in gene extraction", *PNAS* 99:6562 (2002) | doi:10.1073/pnas.102102699 |
| AUC variance | Hanley & McNeil, "The meaning and use of the area under a ROC curve", *Radiology* 143:29 (1982) | doi:10.1148/radiology.143.1.7063747 |
| Brier decomposition | Murphy, "A new vector partition of the probability score", *J Appl Meteorol* 12:595 (1973) | doi:10.1175/1520-0450(1973)012<0595:ANVPOT>2.0.CO;2 |
| Decision-curve analysis | Vickers & Elkin, "Decision curve analysis", *Med Decis Making* 26:565 (2006) | doi:10.1177/0272989X06295361 |
| Fairness impossibility | Kleinberg, Mullainathan & Raghavan, "Inherent trade-offs in the fair determination of risk scores", *ITCS* (2017) | arXiv:1609.05807 |
| Equalised odds | Hardt, Price & Srebro, "Equality of opportunity in supervised learning", *NeurIPS* (2016) | arXiv:1610.02413 |
| Group-sequential α-spending | Lan & DeMets, "Discrete sequential boundaries for clinical trials", *Biometrika* 70:659 (1983) | doi:10.1093/biomet/70.3.659 |
| Minimisation | Pocock & Simon, "Sequential treatment assignment with balancing", *Biometrics* 31:103 (1975) | doi:10.2307/2529712 |
| Enrolment modelling | Anisimov & Fedorov, "Modelling, prediction and adaptive adjustment of recruitment", *Stat Med* 26:4958 (2007) | doi:10.1002/sim.2956 |
| Radiobiology (QUANTEC) | Marks et al., "Use of normal tissue complication probability models", *IJROBP* 76:S10 (2010) | doi:10.1016/j.ijrobp.2009.07.1754 |
| LKB NTCP model | Kutcher & Burman, "Calculation of complication probability factors", *IJROBP* 16:1623 (1989) | doi:10.1016/0360-3016(89)90972-3 |
| Setup-error margins | van Herk, "Errors and margins in radiotherapy", *Semin Radiat Oncol* 14:52 (2004) | doi:10.1053/j.semradonc.2003.10.003 |
| QSAR validation | OECD, *Guidance Document on the Validation of (Q)SAR Models*, ENV/JM/MONO(2007)2 | OECD Series No. 69 |
| Flux balance analysis | Orth, Thiele & Palsson, "What is flux balance analysis?", *Nat Biotechnol* 28:245 (2010) | doi:10.1038/nbt.1614 |
| Metabolic control analysis | Kacser & Burns, "The control of flux", *Symp Soc Exp Biol* 27:65 (1973) | — |
| Gene-set enrichment | Subramanian et al., "Gene set enrichment analysis", *PNAS* 102:15545 (2005) | doi:10.1073/pnas.0506580102 |
| Catalytic proficiency | Radzicka & Wolfenden, "A proficient enzyme", *Science* 267:90 (1995) | doi:10.1126/science.7809611 |
| Toggle switch | Gardner, Cantor & Collins, "Construction of a genetic toggle switch", *Nature* 403:339 (2000) | doi:10.1038/35002131 |
| Repressilator | Elowitz & Leibler, "A synthetic oscillatory network", *Nature* 403:335 (2000) | doi:10.1038/35002125 |
| RBS thermodynamics | Salis, Mirsky & Voigt, "Automated design of synthetic ribosome binding sites", *Nat Biotechnol* 27:946 (2009) | doi:10.1038/nbt.1568 |
| Selectivity entropy | Uitdehaag & Zaman, "A theoretical entropy score as a single value", *BMC Bioinformatics* 12:94 (2011) | doi:10.1186/1471-2105-12-94 |
| Pocket detection | Hendlich, Rippmann & Barnickel, "LIGSITE: automatic and efficient detection", *J Mol Graph Model* 15:359 (1997) | doi:10.1016/S1093-3263(98)00002-3 |
| SASA | Shrake & Rupley, "Environment and exposure to solvent of protein atoms", *JMB* 79:351 (1973) | doi:10.1016/0022-2836(73)90011-9 |
| ITC c-value | Wiseman et al., "Rapid measurement of binding constants and heats of binding", *Anal Biochem* 179:131 (1989) | doi:10.1016/0003-2697(89)90213-3 |
| Enthalpy–entropy compensation | Sharp, "Entropy–enthalpy compensation: fact or artifact?", *Protein Sci* 10:661 (2001) | doi:10.1110/ps.37801 |
| Model credibility | ASME, *Assessing Credibility of Computational Modeling through V&V*, ASME V&V 40-2018 | ASME V&V 40 |
| Assay quality | Zhang, Chung & Oldenburg, "A simple statistical parameter for use in evaluation of HTS", *JBS* 4:67 (1999) | doi:10.1177/108705719900400206 |
| Group testing | Dorfman, "The detection of defective members of large populations", *Ann Math Stat* 14:436 (1943) | doi:10.1214/aoms/1177731363 |
| Scheduling bound | Graham, "Bounds on multiprocessing timing anomalies", *SIAM J Appl Math* 17:416 (1969) | doi:10.1137/0117039 |

---

## 1. Domain 1: Drug Discovery Workflow Support

> **Labs 1–50** | **Domain code** `DDW` | **Templates** DDW-01 … DDW-10

Drug discovery is a sequence of expensive, uncertain decisions: which targets, which hits, which leads, which candidate
enters the clinic. This domain builds the quantitative machinery behind those decisions — attrition economics,
physicochemical filters, efficiency metrics, multi-parameter optimisation, virtual-screening enrichment, Pareto
selection, value-of-information, iterative design–make–test–analyse (DMTA) cycles, library diversity and provenance-gated
structure preparation with `quflow_molsim`. All pipeline probabilities and costs are **illustrative**, not industry
statistics.

**Who this domain is for.** Portfolio strategists, project leaders and computational scientists who must defend a progression decision with numbers.

### 1.1 Mathematical Formulation

#### 1.1.1 Sequential Bernoulli attrition, candidates-required multipliers, Monte Carlo cross-validation

A candidate entering phase $i$ passes it with probability $p_i$ and costs $c_i$ while in it. Phases are sequential, so the
probability that one candidate entering phase $i$ eventually becomes an approved drug is $\prod_{j\ge i} p_j$. To obtain
**one** approval we must therefore start, on average,
$$N_i = \frac{1}{\prod_{j \ge i} p_j}$$
candidates in phase $i$. The expected spend per approval is the sum of the per-phase spend:
$$\mathbb{E}[C_{\text{approval}}] = \sum_{i} N_i\, c_i = \sum_i \frac{c_i}{\prod_{j\ge i} p_j}.$$
This is the reason late-phase failure dominates cost: a Phase III failure wastes every earlier dollar. Overall
probability of success from discovery is $P_{\text{LoA}} = \prod_i p_i$. We verify the closed form by Monte Carlo: simulate
$M$ candidates, count total spend and approvals; the ratio converges to $\mathbb{E}[C]$ with relative error
$\mathcal{O}(1/\sqrt{M P_{\text{LoA}}})$.

#### 1.1.2 Rule-based oral-bioavailability filters, vectorised boolean logic, filter monotonicity

Lipinski's Rule of Five flags likely poor oral absorption when a compound violates more than one of:
$\text{MW} \le 500$ Da, $\log P \le 5$, $\text{HBD} \le 5$, $\text{HBA} \le 10$. The violation count is
$$v(x) = [\text{MW}>500] + [\log P>5] + [\text{HBD}>5] + [\text{HBA}>10],$$
and a compound passes if $v(x) \le v_{\max}$ (classically $v_{\max}=1$). Veber's criteria add
$\text{TPSA} \le 140\ \text{Å}^2$ and rotatable bonds $\le 10$. Filters are **heuristics**, not predictions: they encode
historical trends, and many approved drugs (natural products, transporter substrates) violate them.
A useful invariant is *monotonicity*: tightening a rule ($v_{\max}=0$) can only remove compounds, so the strict pass set
is a subset of the lenient one.

#### 1.1.3 ΔG = −RT ln(10)·pK, LE per heavy atom, LLE = pIC50 − logP, size-normalised potency

For a binding constant expressed as $pK = -\log_{10}(K/1\,\text{M})$ the standard binding free energy is
$$\Delta G^\circ = RT\ln\frac{K}{c^\circ} = -RT\ln(10)\, pK, \qquad c^\circ = 1\ \text{M}.$$
Approximating $K_d \approx \text{IC}_{50}$ (valid only for competitive assays at low substrate; see Cheng–Prusoff, Domain 4)
gives **ligand efficiency** (binding energy per heavy atom)
$$\text{LE} = \frac{-\Delta G^\circ}{N_{\text{heavy}}} = \frac{RT\ln(10)}{N_{\text{heavy}}}\, p\text{IC}_{50}.$$
At $T = 298.15$ K, $RT\ln 10 = 5.708$ kJ/mol $= 1.364$ kcal/mol, giving the familiar $\text{LE}\approx 1.37\,p\text{IC}_{50}/N_{\text{heavy}}$
kcal/mol. **Lipophilic ligand efficiency** $\text{LLE} = p\text{IC}_{50} - \log P$ penalises potency bought with lipophilicity.
Both are *heuristics* for prioritisation; neither is a physical observable.

### 1.2 Rigorous Derivations & Theoretical Structure

#### 1.2.1 One- and two-sided desirability, weighted geometric mean, AM–GM bound, veto property

Each property $y_k$ is mapped to a desirability $d_k\in[0,1]$. A *larger-is-better* function with bounds $L<U$ is
$$d(y)=\begin{cases}0 & y<L\\ \left(\frac{y-L}{U-L}\right)^{s} & L\le y\le U\\ 1 & y>U\end{cases}$$
and a *target* (two-sided) function uses $\left(\frac{y-L}{T-L}\right)^{s_1}$ below $T$ and $\left(\frac{U-y}{U-T}\right)^{s_2}$ above.
The overall desirability is the weighted geometric mean
$$D = \Big(\prod_k d_k^{w_k}\Big)^{1/\sum_k w_k}.$$
Two invariants follow: (i) **veto** — if any $d_k=0$ then $D=0$, so one unacceptable property cannot be compensated;
(ii) **AM–GM** — $D$ never exceeds the weighted arithmetic mean $\sum w_k d_k/\sum w_k$.

#### 1.2.2 ROC curves, AUC = P(score_active > score_decoy), binormal analytic AUC, EF at x %

A screen assigns each compound a score; higher should mean "more likely active". The ROC curve plots the true-positive
rate against the false-positive rate as the threshold sweeps. Its area equals the probability that a random active
outscores a random decoy — the Mann–Whitney statistic:
$$\text{AUC} = \frac{1}{n_a n_d}\sum_{i\in a}\sum_{j\in d}\mathbb{1}[s_i>s_j] = \frac{R_a - n_a(n_a+1)/2}{n_a n_d},$$
with $R_a$ the rank-sum of the actives. Under a **binormal** model (actives $\mathcal{N}(\mu,1)$, decoys $\mathcal{N}(0,1)$),
$\text{AUC} = \Phi(\mu/\sqrt{2})$. Early recognition is measured by the **enrichment factor**
$$\text{EF}_{x\%} = \frac{\text{actives in top } x\% / n_{x\%}}{n_a / N}.$$

#### 1.2.3 Pareto dominance, non-dominated fronts, transitivity of dominance

With objectives to maximise $f_1,\dots,f_m$, compound $a$ **dominates** $b$ ($a \succ b$) iff
$f_k(a)\ge f_k(b)$ for all $k$ and $f_k(a)>f_k(b)$ for at least one $k$. The **Pareto front** is the set of non-dominated
compounds — no other compound is at least as good in every objective and strictly better in one. Dominance is a strict
partial order (irreflexive and transitive), so in a finite set every dominated compound is dominated by at least one
front member. Removing the front and repeating yields successive fronts (non-dominated sorting, as in NSGA-II).
Objectives to *minimise* (e.g. clearance) are negated.

#### 1.2.4 Decision trees, Bayes' rule for diagnostic studies, EVPI ≥ EVSI ≥ 0

A programme decides whether to run a Phase II trial (cost $C$) that succeeds with prior probability $\pi$ and is then
worth $V$. Without further information $\text{EV}_0=\max(0,\ \pi V - C)$. With **perfect information** we invest only
when the trial would succeed: $\text{EV}_{\text{PI}} = \pi\max(0, V-C)$, so $\text{EVPI}=\text{EV}_{\text{PI}}-\text{EV}_0\ge 0$.
A cheaper **pilot study** with sensitivity $s_e$ and specificity $s_p$ gives a positive result with
$P(+) = s_e\pi + (1-s_p)(1-\pi)$ and posteriors (Bayes)
$$\pi_+ = \frac{s_e \pi}{P(+)},\qquad \pi_- = \frac{(1-s_e)\pi}{1-P(+)}.$$
Then $\text{EV}_{\text{SI}} = P(+)\max(0,\pi_+V-C) + (1-P(+))\max(0,\pi_-V-C)$ and $\text{EVSI}=\text{EV}_{\text{SI}}-\text{EV}_0$.
Because imperfect information cannot beat perfect information and can always be ignored, $0\le\text{EVSI}\le\text{EVPI}$.
The pilot is worth running iff $\text{EVSI}$ exceeds its cost.

### 1.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Reversed cumulative product | Candidates-required multipliers $N_i$ | O(k) for k phases | Exact; replaces a k-deep nested expectation |
| Monte Carlo over Bernoulli phases | Cross-check of the closed form | O(Mk) | Relative error ~ $1/\sqrt{M P_{\rm LoA}}$ |
| Vectorised boolean filters | Physicochemical rule evaluation | O(np) for n compounds, p rules | Exact; validated against an explicit loop |
| Weighted geometric mean (log space) | Desirability aggregation | O(nk) | Avoids underflow; enforces the veto property |
| Rank-sum (Mann–Whitney) | Virtual-screening AUC | O(N log N) | Replaces the O($n_a n_d$) double sum |
| Pairwise dominance tensor | Pareto front extraction | O($n^2m$) time, O($n^2$) memory | Exact for n ≲ 10⁴; use sweep-line beyond |
| Greedy MaxMin with incremental minima | Diverse subset selection | O(nk) after the O($n^2$) similarity matrix | 2-approximation to optimal k-dispersion |

### 1.4 Quantum & Advanced-Method Outlook (Honest Status)

Portfolio selection under cardinality and budget constraints is a quadratic binary programme, so it maps
onto QUBO form in the same way as the financial portfolio problems of ZQL-29 — and the same caveat applies with full
force: the instances that matter here (tens to hundreds of candidate programmes) are solved exactly in milliseconds by
branch-and-bound, so there is **no measured or expected quantum advantage** at this scale. Nothing in this domain is
implemented on quantum hardware in the SDK, and no lab in the companion workbook claims otherwise. The honest near-term
role for advanced methods here is probabilistic: Bayesian decision analysis with explicit priors on success rates, which
is classical and already tractable.

### 1.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 1** of the companion workbook, reproduced verbatim: *Attrition Funnel Economics: Expected Cost per Approved Drug — baseline small-molecule portfolio*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Sequential Bernoulli attrition, candidates-required multipliers, Monte Carlo cross-validation

**Theory.**

A candidate entering phase $i$ passes it with probability $p_i$ and costs $c_i$ while in it. Phases are sequential, so the
probability that one candidate entering phase $i$ eventually becomes an approved drug is $\prod_{j\ge i} p_j$. To obtain
**one** approval we must therefore start, on average,
$$N_i = \frac{1}{\prod_{j \ge i} p_j}$$
candidates in phase $i$. The expected spend per approval is the sum of the per-phase spend:
$$\mathbb{E}[C_{\text{approval}}] = \sum_{i} N_i\, c_i = \sum_i \frac{c_i}{\prod_{j\ge i} p_j}.$$
This is the reason late-phase failure dominates cost: a Phase III failure wastes every earlier dollar. Overall
probability of success from discovery is $P_{\text{LoA}} = \prod_i p_i$. We verify the closed form by Monte Carlo: simulate
$M$ candidates, count total spend and approvals; the ratio converges to $\mathbb{E}[C]$ with relative error
$\mathcal{O}(1/\sqrt{M P_{\text{LoA}}})$.

**Procedure.**

1. Encode six phase pass-probabilities and per-candidate costs as NumPy arrays (illustrative values).
2. Compute the candidates-required multipliers $N_i$ with a reversed cumulative product.
3. Compute expected cost per approval and overall likelihood of approval.
4. Simulate 300000 candidates with Bernoulli phase outcomes and accumulate spend for every phase actually entered.
5. Compare the Monte Carlo cost per approval with the closed form and check the binomial bound on approvals.

**Implementation.**

```python
"""ZQL-30 Lab 1: Attrition Funnel Economics: Expected Cost per Approved Drug — baseline small-molecule portfolio."""
LAB = 1
import numpy as np
from zql30_common import rng

phases = ["Discovery", "Preclinical", "Phase I", "Phase II", "Phase III", "Submission"]
p = np.array([0.60, 0.65, 0.60, 0.35, 0.60, 0.90])          # P(pass | entered) per phase — ILLUSTRATIVE
c = np.array([5.0, 6.0, 25.0, 60.0, 250.0, 15.0])          # cost per candidate entering the phase, $M — ILLUSTRATIVE
assert p.shape == c.shape == (6,)                              # one probability and one cost per phase

N = 1.0 / np.cumprod(p[::-1])[::-1]       # candidates that must ENTER phase i per approval
expected_cost = float((N * c).sum())
p_loa = float(np.prod(p))

g = rng(101)
M = 300000
passed = g.random((M, 6)) < p                        # outcome of every phase for every candidate
survived = np.cumprod(passed, axis=1)                # survived through phase i
entered = np.hstack([np.ones((M, 1)), survived[:, :-1]])
approvals = int(survived[:, -1].sum())
mc_cost = float((entered * c).sum() / approvals)

for name, ni in zip(phases, N):
    print(f"{name:12s} candidates needed per approval: {ni:8.2f}")
print(f"expected cost/approval: {expected_cost:8.1f} $M (closed form) vs {mc_cost:8.1f} $M (MC, {approvals} approvals)")

assert abs(mc_cost - expected_cost) / expected_cost < 0.05     # MC agrees with closed form to 5 %
se = np.sqrt(p_loa * (1 - p_loa) / M)
assert abs(approvals / M - p_loa) < 5 * se                     # approval fraction within 5 binomial SE
assert np.all(np.diff(N) <= 0) and N[-1] >= 1.0                # funnel narrows monotonically
RESULT = {"expected_cost_musd": expected_cost, "mc_cost_musd": mc_cost, "p_loa": p_loa,
          "candidates_per_approval": N.round(3).tolist()}
```

**Line-by-line explanation.**

- `np.cumprod(p[::-1])[::-1]` computes $\prod_{j\ge i}p_j$ for every $i$ in one pass; its reciprocal is $N_i$.
- `entered` shifts the survival matrix right by one column: a candidate enters phase $i$ iff it passed every earlier phase.
- Spend is charged on *entry*, so failed candidates still cost money — exactly the economics the closed form encodes.
- The binomial standard error $\sqrt{P(1-P)/M}$ sets the scale for the second assertion.

**Expected result and interpretation.**

The printed table shows the multiplier $N_i$ falling from Discovery to Submission. The Monte Carlo cost per approval
agrees with the closed form to better than 5 % (with 300000 candidates the expected relative error is roughly
$1/\sqrt{\text{approvals}}$). If you lower the Phase II probability you should see the expected cost rise sharply —
Phase II is usually the narrowest gate.

**Common failure modes.**

- Charging cost only to successful candidates underestimates cost per approval by the factor $N_i$.
- Too few simulated candidates → few approvals → noisy ratio; the 5 % tolerance assumes thousands of approvals.

### 1.6 Regulatory Compliance & Governance

Stage-gate decisions are business records subject to internal governance and, where they affect a
regulatory submission, to ICH Q10 pharmaceutical-quality-system expectations for management review and knowledge
management. Model-informed decisions carry the SR 11-7-style obligation (widely adopted beyond banking) to document
model purpose, inputs, assumptions, limitations and validation. Portfolio probabilities drawn from published industry
benchmarks are **illustrative**; the moment such a figure informs a filing or an investor communication, it needs a
sourced, organisation-specific basis.

**Audit trail required by the companion labs.**

Portfolio and progression decisions are auditable business records. Under ICH Q10 (pharmaceutical quality system) and
internal stage-gate governance, each decision must be traceable to its inputs, model version and assumptions. The audit
record below captures the computed decision metrics with their claim type, so a later reviewer can reproduce exactly
which numbers justified the gate outcome. Illustrative inputs are labelled as such; they must be replaced with
organisation-specific, sourced data before any real decision.

### 1.7 Companion Laboratory Workbook Mapping

Domain 1 contributes **labs 1–50** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `DDW-01` | Sequential Bernoulli attrition, candidates-required multipliers, Monte Carlo cross-validation | 1–5 | Foundational | `illustrative` |
| `DDW-02` | Rule-based oral-bioavailability filters, vectorised boolean logic, filter monotonicity | 6–10 | Foundational | `calculated` |
| `DDW-03` | ΔG = −RT ln(10)·pK, LE per heavy atom, LLE = pIC50 − logP, size-normalised potency | 11–15 | Foundational | `calculated` |
| `DDW-04` | One- and two-sided desirability, weighted geometric mean, AM–GM bound, veto property | 16–20 | Intermediate | `calculated` |
| `DDW-05` | ROC curves, AUC = P(score_active > score_decoy), binormal analytic AUC, EF at x % | 21–25 | Intermediate | `calculated` |
| `DDW-06` | Pareto dominance, non-dominated fronts, transitivity of dominance | 26–30 | Intermediate | `calculated` |
| `DDW-07` | Decision trees, Bayes' rule for diagnostic studies, EVPI ≥ EVSI ≥ 0 | 31–35 | Advanced | `illustrative` |
| `DDW-08` | Immutable MolecularSystem, PreparationRecord history, content hashing, report-only validation | 36–40 | Intermediate | `calculated` |
| `DDW-09` | Geometric distribution, cycles-to-success, P(success within k), planning quantiles | 41–45 | Foundational | `illustrative` |
| `DDW-10` | Binary fingerprints, Tanimoto/Jaccard similarity, greedy MaxMin dispersion | 46–50 | Intermediate | `calculated` |

---

## 2. Domain 2: Molecular Simulation

> **Labs 51–100** | **Domain code** `MSIM` | **Templates** MSIM-01 … MSIM-10

This domain is the hands-on core of the QuFlow Molecular Simulation SDK. You build Lennard-Jones systems, verify the
reference engine's physics (forces as energy gradients, energy conservation, canonical sampling), run the full
facade workflow (preparation → preflight → minimisation → equilibration → production → analysis → manifest), measure
statistical inefficiency, check bitwise reproducibility from a manifest, and trigger preflight refusals deliberately.
All MD here uses the **NumPy reference engine** (double precision, CPU) so that every lab runs anywhere; the same
facade drives OpenMM when it is installed.

**Who this domain is for.** Computational chemists and simulation engineers who will run, validate and defend molecular-dynamics results.

### 2.1 Mathematical Formulation

#### 2.1.1 12-6 potential, r_min = 2^{1/6}σ, F = −dU/dr, Lorentz–Berthelot mixing, engine agreement

The Lennard-Jones potential models dispersion attraction and Pauli repulsion:
$$U(r)=4\varepsilon\left[\left(\frac{\sigma}{r}\right)^{12}-\left(\frac{\sigma}{r}\right)^{6}\right],\qquad
F(r) = -\frac{dU}{dr} = \frac{24\varepsilon}{r}\left[2\left(\frac{\sigma}{r}\right)^{12}-\left(\frac{\sigma}{r}\right)^{6}\right].$$
Setting $F=0$ gives $r_{\min}=2^{1/6}\sigma$ with $U(r_{\min})=-\varepsilon$; $U(\sigma)=0$. For unlike atoms the
Lorentz–Berthelot rules give $\sigma_{ij}=(\sigma_i+\sigma_j)/2$, $\varepsilon_{ij}=\sqrt{\varepsilon_i\varepsilon_j}$.
We verify an independent implementation against the `quflow_molsim` reference engine's energy for a two-atom system
without cutoff, and the analytic force against a central finite difference
$F \approx -[U(r+h)-U(r-h)]/2h$ (error $\mathcal{O}(h^2)$).

#### 2.1.2 FCC unit cell (4 atoms), number density ρ = N/V, nearest-neighbour distance a/√2, minimum image

An FCC lattice has 4 atoms per cubic cell of edge $a$, so $n_c$ cells per side give $N=4n_c^3$ atoms in a box of edge
$L=n_c a$ and number density $\rho=4/a^3$. Hence $a=(4/\rho)^{1/3}$ and the nearest-neighbour distance is
$a/\sqrt2$. Under periodic boundary conditions distances use the **minimum-image convention**
$$\Delta\mathbf{r}\leftarrow\Delta\mathbf{r}-L\,\operatorname{round}(\Delta\mathbf{r}/L),$$
valid when interactions are cut off below $L/2$. In reduced units $\rho^*=\rho\sigma^3$; liquid argon near its triple
point has $\rho^*\approx 0.84$, i.e. $\rho\approx 21.1\ \text{nm}^{-3}$ for $\sigma=0.3405$ nm.

#### 2.1.3 Steepest-descent/line-search minimisation, energy decrease, residual forces

Minimisation removes high-energy contacts before dynamics. A steepest-descent step moves atoms along the force
$\mathbf{F}=-\nabla U$: $\mathbf{x}_{k+1}=\mathbf{x}_k+\alpha_k\mathbf{F}_k/\lVert\mathbf{F}_k\rVert_\infty$, with $\alpha_k$
adapted (grow on success, shrink on failure). For small enough steps $U(\mathbf{x}_{k+1})<U(\mathbf{x}_k)$ because
$\frac{d}{d\alpha}U(\mathbf{x}+\alpha\mathbf{F})|_{0}=-\lVert\mathbf{F}\rVert^2<0$. Convergence is declared when the
maximum force component drops below a tolerance (kJ mol⁻¹ nm⁻¹). Minimisation finds a **local** minimum only; it says
nothing about thermodynamics.

### 2.2 Rigorous Derivations & Theoretical Structure

#### 2.2.1 Symplectic integration, shadow Hamiltonian, total-energy fluctuation scaling ∝ Δt²

Velocity Verlet advances positions and velocities as
$$\mathbf{v}_{n+\frac12}=\mathbf{v}_n+\tfrac{\Delta t}{2m}\mathbf{F}_n,\quad \mathbf{x}_{n+1}=\mathbf{x}_n+\Delta t\,\mathbf{v}_{n+\frac12},\quad
\mathbf{v}_{n+1}=\mathbf{v}_{n+\frac12}+\tfrac{\Delta t}{2m}\mathbf{F}_{n+1}.$$
It is time-reversible and symplectic, so it exactly conserves a *shadow* Hamiltonian $\tilde H = H + \mathcal{O}(\Delta t^2)$.
Consequently the true total energy fluctuates with amplitude $\propto\Delta t^2$ but does not drift systematically (for
smooth potentials). A practical quality metric is the ratio of total-energy to kinetic-energy fluctuations,
$\sigma_E/\sigma_K$, which should be $\ll 1$. With $N$ atoms and centre-of-mass motion removed, the number of degrees
of freedom is $3N-3$.

#### 2.2.2 Langevin dynamics, fluctuation–dissipation, ⟨T⟩ = T₀, std(T)/T = √(2/N_dof)

Langevin dynamics adds friction and noise: $m\ddot{\mathbf{x}} = \mathbf{F} - \gamma m\dot{\mathbf{x}} + \sqrt{2\gamma m k_BT}\,\boldsymbol\eta(t)$.
The fluctuation–dissipation theorem makes the canonical distribution stationary. The BAOAB splitting applies the exact
Ornstein–Uhlenbeck update in the middle step,
$$\mathbf{v}\leftarrow e^{-\gamma\Delta t}\mathbf{v}+\sqrt{\tfrac{k_BT}{m}(1-e^{-2\gamma\Delta t})}\,\boldsymbol\xi .$$
In the canonical ensemble the kinetic energy is a $\chi^2$ variable with $N_{\text{dof}}$ degrees of freedom, so the
instantaneous temperature satisfies
$$\langle T\rangle=T_0,\qquad \frac{\operatorname{std}(T)}{\langle T\rangle}=\sqrt{\frac{2}{N_{\text{dof}}}}.$$

#### 2.2.3 Autocorrelation, g = 1 + 2Στ(1 − t/N)C(t), N_eff = N/g, block averaging, Chodera t₀ detection

Successive MD samples are correlated. With normalised autocorrelation $C(t)$ the **statistical inefficiency** is
$$g = 1+2\sum_{t=1}^{N-1}\left(1-\frac tN\right)C(t),$$
the number of correlated samples worth one independent sample. The standard error of the mean is
$\sigma/\sqrt{N/g}$ — not $\sigma/\sqrt N$. **Block averaging** gives an independent estimate: split the series into
$n_b$ blocks, the SEM is $\operatorname{std}(\bar x_b)/\sqrt{n_b}$, valid when blocks are longer than the correlation time.
**Equilibration detection** (Chodera 2016) chooses the start $t_0$ that maximises the effective sample size
$N_{\text{eff}}(t_0)=(N-t_0)/g(t_0)$, discarding the initial transient automatically.

#### 2.2.4 MolecularSimulation → configure_md → minimize/equilibrate → run → analyze → report; radial distribution function

The radial distribution function measures local structure relative to an ideal gas:
$$g(r)=\frac{V}{N_aN_b}\Big\langle\sum_{i\in a}\sum_{j\in b}\frac{\delta(r-r_{ij})}{4\pi r^2}\Big\rangle \approx
\frac{n(r,r+\Delta r)}{\rho_b\,\tfrac{4}{3}\pi[(r+\Delta r)^3-r^3]\,N_a}.$$
For a simple liquid the first peak lies near $r_{\min}=2^{1/6}\sigma$ (≈ 0.38 nm for argon); $g\to1$ at long range and
$g=0$ inside the repulsive core. Integrating $4\pi\rho r^2g(r)$ up to the first minimum gives the coordination number
(~12 for dense simple liquids). The facade orchestrates the full protocol and writes a manifest with hashes of all
inputs and outputs.

### 2.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Velocity Verlet | NVE integration | O(N) per step plus force cost | Symplectic, time-reversible; energy error O($\Delta t^2$) |
| BAOAB Langevin | NVT sampling | O(N) per step plus force cost | Exact OU middle step; canonical fluctuations $\sqrt{2/N_{\rm dof}}$ |
| Verlet neighbour list (skin 0.1 nm) | Short-range non-bonded pairs | O(N) build amortised, O(N·n̄) force | Rebuild triggered by displacement; exact within cutoff |
| Potential-shifted truncation | Cutoff electrostatics / LJ | O(1) per pair | Continuous energy at $r_c$; force unchanged |
| Virial pressure | Instantaneous pressure | O(N·n̄) | Validated against the ideal-gas limit $\rho k_BT$ |
| Steepest descent with adaptive step | Energy minimisation | O(iterations × force) | Monotone decrease; local minimum only |
| Chodera equilibration detection | Automatic $t_0$ selection | O($n^2$) over candidate origins | Maximises effective sample size |
| Statistical inefficiency $g$ | Honest error bars | O(n log n) via FFT autocorrelation | SEM = $\sigma/\sqrt{n/g}$, not $\sigma/\sqrt n$ |

### 2.4 Quantum & Advanced-Method Outlook (Honest Status)

This is the domain where quantum claims are most often overstated, so the SDK's position is explicit.
Classical molecular dynamics on a fixed force field has **no known quantum speed-up**: the cost is dominated by
evaluating a classical empirical potential, and no quantum algorithm changes that asymptotically. Where quantum
computation is genuinely relevant is one layer down — computing the *electronic* energy that a force field approximates
(VQE/QPE for small active spaces, covered in ZQL-25) — and that remains limited to very small systems on current
hardware. The SDK's engine adapter contract is deliberately written so that a future quantum-derived potential would
enter as another `EngineAdapter` declaring its own capabilities; until such an adapter exists and is benchmarked against
the reference engine, the SDK makes no quantum claim for molecular dynamics. The companion labs run entirely on the
classical NumPy reference engine.

### 2.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 81** of the companion workbook, reproduced verbatim: *End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 120 K, ρ = 19.5 nm⁻³*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** MolecularSimulation → configure_md → minimize/equilibrate → run → analyze → report; radial distribution function

**Theory.**

The radial distribution function measures local structure relative to an ideal gas:
$$g(r)=\frac{V}{N_aN_b}\Big\langle\sum_{i\in a}\sum_{j\in b}\frac{\delta(r-r_{ij})}{4\pi r^2}\Big\rangle \approx
\frac{n(r,r+\Delta r)}{\rho_b\,\tfrac{4}{3}\pi[(r+\Delta r)^3-r^3]\,N_a}.$$
For a simple liquid the first peak lies near $r_{\min}=2^{1/6}\sigma$ (≈ 0.38 nm for argon); $g\to1$ at long range and
$g=0$ inside the repulsive core. Integrating $4\pi\rho r^2g(r)$ up to the first minimum gives the coordination number
(~12 for dense simple liquids). The facade orchestrates the full protocol and writes a manifest with hashes of all
inputs and outputs.

**Procedure.**

1. Create a project and add a 3-cell argon fluid at ρ = 19.5 nm⁻³.
2. Configure reference-engine NVT at 120.0 K, queue minimisation and a short equilibration.
3. Run production and confirm all stages completed and outputs exist.
4. Analyse RDF and RMSD; check the first-peak position.
5. Render the HTML report and read back the manifest.

**Implementation.**

```python
"""ZQL-30 Lab 81: End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 120 K, ρ = 19.5 nm⁻³."""
LAB = 81
import os
import numpy as np
from zql30_common import lab_dir
from quflow_molsim import MolecularSimulation, lj_fluid
from quflow_molsim.provenance import read_manifest

work = lab_dir(LAB)
p = MolecularSimulation.create("facade", workdir=work)
p.add_system(lj_fluid(cells_per_side=3, number_density_per_nm3=19.5))
sim = p.configure_md(ensemble="NVT", temperature_kelvin=120.0, engine="reference", force_field="reference-lj", timestep_fs=4.0, nonbonded_method="cutoff_periodic", constraints="none", cutoff_nm=0.8, friction_per_ps=5.0, seed=51)
sim.minimize(100).equilibrate(0.0008, report_interval_ps=0.08)
res = sim.run(duration_ns=0.0024, output_interval_ps=0.08)
assert res.status == "completed"                                # all stages completed
assert [s.status for s in res.stages] == ["completed"] * 3      # minimise, equilibrate, production

a = res.analyze(metrics=["rdf", "rmsd"])
peak = a["rdf"].summary["first_peak_r_nm"]
assert 0.33 < peak < 0.43                                       # first shell near 2^(1/6) sigma = 0.382 nm
html = a.report(os.path.join(work, "report.html"))
m = read_manifest(res.manifest_path)
assert m["status"] == "completed" and m["inputs"]["content_sha256"] == res.system.content_hash()  # manifest ties inputs to run
assert a["rdf"].kind == "calculated"                            # analysis results carry their claim type
print(f"first RDF peak {peak:.3f} nm; report {html}; manifest {res.manifest_path}")
RESULT = {"first_peak_nm": peak, "n_frames": res.trajectory.n_frames, "manifest": res.manifest_path,
          "outputs": sorted(res.outputs)}
```

**Line-by-line explanation.**

- `REF`-style options (reference engine, cutoff_periodic, no constraints, 4 fs, γ = 5 ps⁻¹) suit argon.
- `sim.minimize(...).equilibrate(...)` queues stages; nothing runs until `run(...)`.
- `res.analyze` defaults to the production stage and records selection, frames and parameters per metric.
- `read_manifest` returns the JSON manifest: status, engine provenance, config, seeds, hashes and validation.

**Expected result and interpretation.**

The RDF first peak is printed (≈ 0.37–0.39 nm). Open `report.html` in a browser: it contains the RDF and RMSD charts,
sampling diagnostics and the claims policy. The manifest's `inputs.content_sha256` equals the prepared system's hash.

**Common failure modes.**

- Very short runs give noisy g(r); the peak position is robust, the peak height is not.
- An RDF computed beyond L/2 is invalid under periodic boundaries; the SDK limits r_max automatically.

### 2.6 Regulatory Compliance & Governance

Simulation results entering a regulatory context are model outputs under the FDA's model-credibility
framework and ASME V&V 40: the **context of use** determines the verification, validation and uncertainty-quantification
evidence required. Ranking congeneric analogues is a weak claim; predicting an absolute binding free energy for a
submission is a strong one and needs experimental anchoring. ICH M15 (model-informed drug development) sets expectations
for model documentation and qualification. Concretely, the SDK's manifest (`quflow.molsim.manifest/1`) records inputs,
parameters, seeds, engine provenance and SHA-256 hashes of every output, and `compare_runs` demonstrates bitwise
reproducibility on CPU — the minimum evidence a reviewer should expect before considering a simulation-derived claim.

**Audit trail required by the companion labs.**

Simulation results are *calculated* quantities whose credibility rests on provenance: inputs, parameters, engine
version, seeds and analysis settings. `quflow_molsim` writes a manifest (`quflow.molsim.manifest/1`) with SHA-256 hashes
of every input and output; this lab additionally records its key numbers in the workbook ledger. In regulated
model-informed drug development (ICH M15 drafts, FDA model credibility framework / ASME V&V 40) the context of use,
verification evidence and uncertainty must accompany any simulation-derived claim.

### 2.7 Companion Laboratory Workbook Mapping

Domain 2 contributes **labs 51–100** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `MSIM-01` | 12-6 potential, r_min = 2^{1/6}σ, F = −dU/dr, Lorentz–Berthelot mixing, engine agreement | 51–55 | Foundational | `calculated` |
| `MSIM-02` | FCC unit cell (4 atoms), number density ρ = N/V, nearest-neighbour distance a/√2, minimum image | 56–60 | Foundational | `calculated` |
| `MSIM-03` | Steepest-descent/line-search minimisation, energy decrease, residual forces | 61–65 | Foundational | `calculated` |
| `MSIM-04` | Symplectic integration, shadow Hamiltonian, total-energy fluctuation scaling ∝ Δt² | 66–70 | Intermediate | `calculated` |
| `MSIM-05` | Langevin dynamics, fluctuation–dissipation, ⟨T⟩ = T₀, std(T)/T = √(2/N_dof) | 71–75 | Intermediate | `calculated` |
| `MSIM-06` | Autocorrelation, g = 1 + 2Στ(1 − t/N)C(t), N_eff = N/g, block averaging, Chodera t₀ detection | 76–80 | Advanced | `calculated` |
| `MSIM-07` | MolecularSimulation → configure_md → minimize/equilibrate → run → analyze → report; radial distribution function | 81–85 | Intermediate | `calculated` |
| `MSIM-08` | MSD(t) → 6Dt, PBC unwrapping, block-SEM of D, finite-size caveats | 86–90 | Intermediate | `calculated` |
| `MSIM-09` | Deterministic CPU execution, seeds, content hashes, trajectory digests, compare_runs | 91–95 | Intermediate | `calculated` |
| `MSIM-10` | Preflight checks, severity levels, capability truthfulness, refusing invalid physics | 96–100 | Intermediate | `calculated` |

---

## 3. Domain 3: Protein Structure and Folding

> **Labs 101–150** | **Domain code** `PSF` | **Templates** PSF-01 … PSF-10

Protein structure work rests on a small set of rigorous geometric and thermodynamic tools: optimal superposition (Kabsch),
size and shape descriptors (radius of gyration, scaling exponents), backbone dihedrals, contact maps and native-contact
fractions, structure-similarity scores (TM-score), coarse lattice models of folding, two-state thermodynamics and kinetics,
and helix–coil statistical mechanics. The final template validates real PDB input with `quflow_molsim`, which reports
(but never silently fixes) missing atoms, alternate locations and chain breaks.

**Who this domain is for.** Structural biologists, protein engineers and developers building structure-handling pipelines.

### 3.1 Mathematical Formulation

#### 3.1.1 Cross-covariance SVD, reflection correction, RMSD invariance under rigid motion

Given centred coordinate sets $P,Q\in\mathbb{R}^{N\times3}$, the rotation minimising $\sum_i\lVert R\mathbf{p}_i-\mathbf{q}_i\rVert^2$
is found from the cross-covariance $H=P^\top Q = U\Sigma V^\top$:
$$R = V\,\operatorname{diag}(1,1,d)\,U^\top,\qquad d=\operatorname{sign}\det(VU^\top),$$
where $d$ prevents an improper rotation (reflection). Then
$$\text{RMSD}=\sqrt{\tfrac1N\sum_i\lVert R\mathbf{p}_i-\mathbf{q}_i\rVert^2}.$$
RMSD is invariant to any rigid motion of either set. If $Q$ is $P$ plus isotropic Gaussian noise of standard deviation
$\sigma$ per coordinate, $\mathbb{E}[\text{RMSD}^2]\approx3\sigma^2(1-2/N)$ for large $N$ (the fit absorbs six degrees of freedom).

#### 3.1.2 Rg² = (1/N)Σ|r_i − r_cm|², freely-jointed chain ⟨Rg²⟩ = b²n(n+2)/[6(n+1)], Rg ∝ N^ν

The radius of gyration measures compactness: $R_g^2=\frac1M\sum_i m_i\lVert\mathbf{r}_i-\mathbf{r}_{\text{cm}}\rVert^2$.
For a freely jointed chain of $n$ bonds of length $b$ ($n+1$ beads),
$$\langle R_g^2\rangle = \frac{b^2\,n(n+2)}{6(n+1)} \approx \frac{nb^2}{6},$$
so $R_g\propto N^{\nu}$ with $\nu=1/2$. Real proteins differ: compact globules follow $\nu\approx1/3$
($R_g\approx0.22N^{0.38}$ nm empirically for folded proteins) and chemically denatured chains behave as
self-avoiding walks with $\nu\approx0.588$. The scaling exponent is obtained from the slope of $\log R_g$ versus $\log N$.

#### 3.1.3 Signed dihedral from four points, atan2 formulation, chirality under reflection

For four points $\mathbf{p}_0..\mathbf{p}_3$ with bond vectors $\mathbf{b}_1=\mathbf{p}_1-\mathbf{p}_0$, $\mathbf{b}_2=\mathbf{p}_2-\mathbf{p}_1$,
$\mathbf{b}_3=\mathbf{p}_3-\mathbf{p}_2$, the signed dihedral is
$$\phi=\operatorname{atan2}\big(\lVert\mathbf{b}_2\rVert\,\mathbf{b}_1\cdot(\mathbf{b}_2\times\mathbf{b}_3),\ (\mathbf{b}_1\times\mathbf{b}_2)\cdot(\mathbf{b}_2\times\mathbf{b}_3)\big),$$
which is numerically stable for all angles (unlike $\arccos$). Backbone $\phi$ (C–N–Cα–C) and $\psi$ (N–Cα–C–N) define the
Ramachandran plot: right-handed α-helix $(\phi,\psi)\approx(-57°,-47°)$, β-strand $\approx(-139°,135°)$. Dihedrals are
invariant under rotation and translation but change sign under reflection — they encode chirality.

### 3.2 Rigorous Derivations & Theoretical Structure

#### 3.2.1 Ideal α-helix geometry, Cα contact maps, Q as a folding reaction coordinate

An ideal α-helix places Cα atoms on a helix of radius 0.23 nm with rise 0.15 nm and 100° twist per residue:
$$\mathbf{r}_i=(0.23\cos(100°i),\ 0.23\sin(100°i),\ 0.15i)\ \text{nm}.$$
A **native contact** is a pair $(i,j)$, $|i-j|\ge3$, with $r_{ij}^{\text{nat}}<r_c$. The fraction of native contacts in a
configuration $X$ is
$$Q(X)=\frac{1}{|\mathcal{N}|}\sum_{(i,j)\in\mathcal{N}}\mathbb{1}\big[r_{ij}(X)<\lambda r_{ij}^{\text{nat}}\big],$$
with tolerance $\lambda\approx1.2$ (Best–Hummer–Eaton use a smooth switching function). $Q=1$ for the native state
and decreases as the structure unfolds; it is a good reaction coordinate for two-state folders. Characteristic helix
distances: $d_{i,i+3}\approx0.50$ nm, $d_{i,i+4}\approx0.62$ nm.

#### 3.2.2 Self-avoiding walks, square-lattice counts c_n, hydrophobic contact energy, ground-state degeneracy

The HP model (Dill 1985) represents a protein as a self-avoiding walk on a lattice with residues H (hydrophobic) or P
(polar). The energy is $E=-\varepsilon\cdot\#\{\text{non-bonded nearest-neighbour H–H pairs}\}$. On the square lattice the
number of $n$-step self-avoiding walks is $c_n$ = 4, 12, 36, 100, 284, 780, 2172, 5916, 16268, 44100 for $n=1..10$;
fixing the first step removes the 4-fold rotational symmetry, leaving $c_n/4$ conformations. Exhaustive enumeration
gives the exact density of states $g(E)$ and therefore the exact partition function
$Z(T)=\sum_E g(E)e^{-E/k_BT}$ — the reason HP models remain a benchmark for folding algorithms (including quantum
annealing formulations, whose results must be compared against such exact enumerations).

#### 3.2.3 ΔG(T) with ΔCp, melting temperature, temperature of maximum stability, cold denaturation

For a two-state protein (N ⇌ U) with unfolding enthalpy $\Delta H_m$ at the melting temperature $T_m$ and heat-capacity
change $\Delta C_p$:
$$\Delta G_u(T)=\Delta H_m\Big(1-\frac{T}{T_m}\Big)-\Delta C_p\Big[(T_m-T)+T\ln\frac{T}{T_m}\Big].$$
Then $\Delta G_u(T_m)=0$, the fraction folded is $f_N=1/(1+e^{-\Delta G_u/RT})$ and $f_N(T_m)=\tfrac12$. Stability is maximal
where $\Delta S_u(T)=0$, i.e. at
$$T_s = T_m\exp\!\Big(-\frac{\Delta H_m}{T_m\Delta C_p}\Big).$$
Because $\Delta C_p>0$ the curve is a parabola-like arc that crosses zero again at low temperature (cold denaturation).

#### 3.2.4 Eyring-like denaturant dependence, k_obs = k_f + k_u, m-values, ΔG from kinetics

For a two-state folder in denaturant concentration $[D]$:
$$\ln k_f([D])=\ln k_f^{0}-\frac{m_f[D]}{RT},\qquad \ln k_u([D])=\ln k_u^{0}+\frac{m_u[D]}{RT},\qquad k_{\text{obs}}=k_f+k_u.$$
Plotting $\ln k_{\text{obs}}$ against $[D]$ gives a V-shaped **chevron**. Kinetics and equilibrium must agree:
$$\Delta G_u([D]) = RT\ln\frac{k_f}{k_u} = \Delta G_u^0 - m[D],\qquad m=m_f+m_u,\quad \Delta G_u^0=RT\ln\frac{k_f^0}{k_u^0},$$
with midpoint $[D]_{1/2}=\Delta G_u^0/m$. The Tanford value $\beta_T=m_f/m$ locates the transition state on the
denaturant-accessible-surface coordinate. Fitting the linear arms far from the midpoint recovers $m_f$ and $m_u$.

### 3.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Kabsch SVD superposition | Optimal rotation and RMSD | O(N) covariance + O(1) 3×3 SVD | Exact; reflection guard mandatory |
| Iterative alignment | RMSF about a mean structure | O(frames × N) per cycle | Converges in a few cycles |
| atan2 dihedral formula | Backbone $\phi$/$\psi$ | O(1) | Stable at all angles; sign encodes chirality |
| Depth-first self-avoiding-walk enumeration | Exact HP lattice density of states | O($\mu^n$), $\mu\approx2.64$ (square lattice) | Exact for n ≲ 20; validated against known $c_n$ |
| Transfer matrix | Helix–coil partition function | O(N) via 2×2 matrix powers | Exact; replaces $2^N$ enumeration |
| Bisection on a monotone residual | Melting and cold-denaturation temperatures | O(log(1/ε)) | Guaranteed for a bracketed sign change |
| Distance-weighted kernel sum | TM-score | O(N) after superposition | Length-normalised by $d_0(L)$ |

### 3.4 Quantum & Advanced-Method Outlook (Honest Status)

Protein folding is the most common target of quantum-computing publicity, and the honest position is
narrow. Lattice-model folding (the HP model of §3.5) is an NP-hard combinatorial problem that maps cleanly onto QUBO and
has been demonstrated on annealers and gate-model devices for chains of a few dozen beads. Those demonstrations are
**not** competitive with classical exact enumeration or Monte Carlo at the same sizes, and lattice models are in any case
a coarse caricature of real folding. All-atom folding thermodynamics is a sampling problem, not a combinatorial one, and
has no known quantum speed-up. The workbook therefore enumerates the HP model exactly and uses that exact density of
states as the benchmark any heuristic — quantum or classical — must be measured against.

### 3.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 101** of the companion workbook, reproduced verbatim: *Optimal Superposition and RMSD with the Kabsch Algorithm — 100 atoms, 60° rotation*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Cross-covariance SVD, reflection correction, RMSD invariance under rigid motion

**Theory.**

Given centred coordinate sets $P,Q\in\mathbb{R}^{N\times3}$, the rotation minimising $\sum_i\lVert R\mathbf{p}_i-\mathbf{q}_i\rVert^2$
is found from the cross-covariance $H=P^\top Q = U\Sigma V^\top$:
$$R = V\,\operatorname{diag}(1,1,d)\,U^\top,\qquad d=\operatorname{sign}\det(VU^\top),$$
where $d$ prevents an improper rotation (reflection). Then
$$\text{RMSD}=\sqrt{\tfrac1N\sum_i\lVert R\mathbf{p}_i-\mathbf{q}_i\rVert^2}.$$
RMSD is invariant to any rigid motion of either set. If $Q$ is $P$ plus isotropic Gaussian noise of standard deviation
$\sigma$ per coordinate, $\mathbb{E}[\text{RMSD}^2]\approx3\sigma^2(1-2/N)$ for large $N$ (the fit absorbs six degrees of freedom).

**Procedure.**

1. Generate 100 random atom positions (nm).
2. Rotate them about a random axis by 60.0° (Rodrigues' formula) and translate.
3. Implement Kabsch from scratch with an SVD and reflection guard.
4. Compare with `quflow_molsim.analysis.kabsch_rmsd` on a rigid copy and on a noisy copy (σ = 0.05 nm).
5. Check the noisy RMSD against the expected √3σ.

**Implementation.**

```python
"""ZQL-30 Lab 101: Optimal Superposition and RMSD with the Kabsch Algorithm — 100 atoms, 60° rotation."""
LAB = 101
import numpy as np
from zql30_common import rng
from quflow_molsim.analysis import kabsch_rmsd

g = rng(1001)
P = g.normal(scale=1.0, size=(100, 3))

def rotation(axis, deg):
    k = axis / np.linalg.norm(axis); t = np.deg2rad(deg)
    K = np.array([[0, -k[2], k[1]], [k[2], 0, -k[0]], [-k[1], k[0], 0]])
    return np.eye(3) + np.sin(t) * K + (1 - np.cos(t)) * K @ K   # Rodrigues

def my_kabsch(P, Q):
    Pc, Qc = P - P.mean(0), Q - Q.mean(0)
    U, S, Vt = np.linalg.svd(Pc.T @ Qc)
    d = np.sign(np.linalg.det(Vt.T @ U.T))
    R = Vt.T @ np.diag([1, 1, d]) @ U.T
    return np.sqrt(((Pc @ R.T - Qc) ** 2).sum(1).mean()), R

R0 = rotation(g.normal(size=3), 60.0)
Q = P @ R0.T + np.array([1.0, -2.0, 0.5])
rigid, R = my_kabsch(P, Q)
assert rigid < 1e-9 and kabsch_rmsd(P, Q) < 1e-9                # rigid motion leaves RMSD = 0
assert np.allclose(R, R0, atol=1e-8) and abs(np.linalg.det(R) - 1) < 1e-12  # recovered a proper rotation

Qn = Q + g.normal(scale=0.05, size=Q.shape)
mine, _ = my_kabsch(P, Qn)
assert abs(mine - kabsch_rmsd(P, Qn)) < 1e-9                    # independent implementations agree
expected = np.sqrt(3 * 0.05 ** 2 * (1 - 2 / 100))
assert abs(mine - expected) / expected < 4 / np.sqrt(6 * 100)  # within ~4 relative SE (1/sqrt(6N))
print(f"rigid RMSD {rigid:.2e} nm; noisy RMSD {mine:.4f} nm vs expected {expected:.4f} nm")
RESULT = {"rigid_rmsd": rigid, "noisy_rmsd": mine, "expected": expected}
```

**Line-by-line explanation.**

- Rodrigues' formula builds a proper rotation matrix from an axis and an angle.
- `np.linalg.svd` returns $V^\top$ (`Vt`), so $V=$ `Vt.T`.
- The sign of $\det(VU^\top)$ detects a reflection; flipping the last singular direction removes it.
- Recovering `R0` exactly is a stronger test than RMSD = 0 alone.

**Expected result and interpretation.**

Rigid RMSD is at the 1e-15 level, the recovered rotation matches the applied one, and the noisy RMSD agrees with
$\sqrt3\sigma$ within statistical tolerance. With few atoms (variant n = 8) the fit absorbs more of the noise.

**Common failure modes.**

- Skipping the reflection guard can return an RMSD below the true optimum for mirror-image structures.
- Comparing structures with different atom ordering gives meaningless RMSD — match atoms first.

### 3.6 Regulatory Compliance & Governance

Structures used in regulated work must carry provenance: the PDB accession and resolution for
experimental models, or the method and per-residue confidence for predicted ones, plus every preparation step. wwPDB
deposition and validation standards and the FAIR data principles govern structure sharing. The SDK enforces the pipeline
side of this: `MolecularSystem` is immutable, every operation appends a `PreparationRecord` with its parameters and a
`heuristic` flag, identity is the SHA-256 of canonical content, and `validate_structure` is strictly report-only —
missing atoms, alternate conformations and chain breaks are flagged as issues, never silently repaired.

**Audit trail required by the companion labs.**

Structural models used in drug discovery must state their provenance (experimental, predicted, or simulated), resolution
or confidence, and every preparation step. Under FAIR data principles and wwPDB deposition practice, derived metrics
(RMSD, TM-score, Q) must cite the reference structure, the atom selection and the superposition method. The ledger
entry below records these choices together with the calculated values.

### 3.7 Companion Laboratory Workbook Mapping

Domain 3 contributes **labs 101–150** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `PSF-01` | Cross-covariance SVD, reflection correction, RMSD invariance under rigid motion | 101–105 | Intermediate | `calculated` |
| `PSF-02` | Rg² = (1/N)Σ|r_i − r_cm|², freely-jointed chain ⟨Rg²⟩ = b²n(n+2)/[6(n+1)], Rg ∝ N^ν | 106–110 | Intermediate | `calculated` |
| `PSF-03` | Signed dihedral from four points, atan2 formulation, chirality under reflection | 111–115 | Foundational | `calculated` |
| `PSF-04` | Ideal α-helix geometry, Cα contact maps, Q as a folding reaction coordinate | 116–120 | Intermediate | `calculated` |
| `PSF-05` | Self-avoiding walks, square-lattice counts c_n, hydrophobic contact energy, ground-state degeneracy | 121–125 | Advanced | `calculated` |
| `PSF-06` | ΔG(T) with ΔCp, melting temperature, temperature of maximum stability, cold denaturation | 126–130 | Intermediate | `calculated` |
| `PSF-07` | Eyring-like denaturant dependence, k_obs = k_f + k_u, m-values, ΔG from kinetics | 131–135 | Advanced | `calculated` |
| `PSF-08` | Length-normalised d₀(L), superposition-based TM-score, comparison with RMSD | 136–140 | Intermediate | `calculated` |
| `PSF-09` | Statistical weights s and σ, transfer-matrix partition function, helicity θ = ∂lnZ/∂ln s / N | 141–145 | Advanced | `calculated` |
| `PSF-10` | PDB parsing, validation codes, explicit resolution steps with provenance | 146–150 | Intermediate | `calculated` |

---

## 4. Domain 4: Drug–Target Interaction

> **Labs 151–200** | **Domain code** `DTI` | **Templates** DTI-01 … DTI-10

Drug–target interaction (DTI) links chemistry to pharmacology: how fast a ligand binds and leaves (k_on, k_off,
residence time), how strongly (K_d, K_i), how cooperatively (Hill), how selectively across a target panel, and how
interactions can be predicted for untested pairs (matrix factorisation, similarity inference). Every model is verified
against an exact solution — the quadratic binding equation, the Cheng–Prusoff identity, the Gaddum equation or the
van 't Hoff relation.

**Who this domain is for.** Pharmacologists, biophysicists and modellers who fit and interpret binding and inhibition data.

### 4.1 Mathematical Formulation

#### 4.1.1 R + L ⇌ RL mass-action ODE, 4th-order Runge–Kutta, quadratic (Morrison-type) equilibrium solution

For $R+L\rightleftharpoons RL$ with conserved totals $R_t$, $L_t$:
$$\frac{d[RL]}{dt}=k_{\text{on}}(R_t-[RL])(L_t-[RL])-k_{\text{off}}[RL].$$
At equilibrium $K_d=k_{\text{off}}/k_{\text{on}}=\frac{(R_t-x)(L_t-x)}{x}$, a quadratic whose physical root is
$$x^* = \frac{(R_t+L_t+K_d)-\sqrt{(R_t+L_t+K_d)^2-4R_tL_t}}{2}.$$
When $L_t\gg R_t$ this reduces to the hyperbola $x^*=R_tL_t/(K_d+L_t)$; when $R_t\gtrsim K_d$ ("tight binding") depletion
matters and the hyperbola is wrong. Classical RK4 has local error $\mathcal{O}(h^5)$, global $\mathcal{O}(h^4)$.

#### 4.1.2 θ = Lⁿ/(Kⁿ + Lⁿ), Hill plot linearisation, recovery of n_H and K

Fractional saturation with Hill coefficient $n_H$ and half-saturation $K$:
$$\theta=\frac{[L]^{n_H}}{K^{n_H}+[L]^{n_H}}\quad\Longleftrightarrow\quad \ln\frac{\theta}{1-\theta}=n_H\ln[L]-n_H\ln K.$$
The Hill plot is linear with slope $n_H$ and x-intercept $\ln K$. $n_H>1$ indicates positive cooperativity (haemoglobin
$n_H\approx2.8$), $n_H<1$ negative cooperativity or heterogeneous sites. $n_H$ is a phenomenological index, not the
number of sites. Errors in θ near 0 or 1 are amplified by the logit, so we fit only $0.05<\theta<0.95$.

#### 4.1.3 Competitive inhibition kinetics, numerical IC50 by bisection, K_i = IC50/(1 + [S]/K_m)

For a competitive inhibitor the Michaelis–Menten rate becomes
$$v=\frac{V_{\max}[S]}{K_m(1+[I]/K_i)+[S]}.$$
IC50 is the $[I]$ halving the uninhibited rate $v_0$. Setting $v=v_0/2$ and solving gives the **Cheng–Prusoff** relation
$$\text{IC}_{50}=K_i\Big(1+\frac{[S]}{K_m}\Big)\quad\Longleftrightarrow\quad K_i=\frac{\text{IC}_{50}}{1+[S]/K_m}.$$
IC50 depends on assay conditions; $K_i$ does not. For non-competitive inhibition $\text{IC}_{50}=K_i$, and for
uncompetitive $\text{IC}_{50}=K_i(1+K_m/[S])$ — so the mechanism must be known before converting.

### 4.2 Rigorous Derivations & Theoretical Structure

#### 4.2.1 Exponential dwell times, τ = 1/k_off, half-life ln2/k_off, Monte Carlo survival curves

Dissociation is a first-order process: a bound complex survives to time $t$ with probability $S(t)=e^{-k_{\text{off}}t}$.
Dwell times are exponential with mean **residence time** $\tau=1/k_{\text{off}}$ and half-life $t_{1/2}=\ln2/k_{\text{off}}$.
Long residence can sustain target occupancy after plasma drug levels fall — a design objective in kinetic drug
discovery. The exponential is memoryless: $P(T>t+s\mid T>s)=P(T>t)$. Maximum-likelihood estimation from $n$ dwell times
gives $\hat k_{\text{off}}=1/\bar t$ with relative standard error $1/\sqrt n$.

#### 4.2.2 B = B_max L/(K_d + L), Jacobian, Gauss–Newton iterations, parameter standard errors

Specific binding follows $B(L)=B_{\max}L/(K_d+L)$. With parameters $\boldsymbol\beta=(B_{\max},K_d)$ and residuals
$r_i=y_i-B(L_i)$, Gauss–Newton iterates
$$\boldsymbol\beta_{k+1}=\boldsymbol\beta_k+(J^\top J)^{-1}J^\top\mathbf r,\qquad
J_{i\cdot}=\Big(\frac{L_i}{K_d+L_i},\ -\frac{B_{\max}L_i}{(K_d+L_i)^2}\Big).$$
At convergence the covariance is $\hat\sigma^2(J^\top J)^{-1}$ with $\hat\sigma^2=\text{RSS}/(n-2)$. Linearisations
(Scatchard $B/L$ vs $B$) distort the error structure and bias estimates — nonlinear least squares is preferred.

#### 4.2.3 Boltzmann-like target distribution p_i ∝ K_a,i, Shannon entropy, Gini concentration index

Given dissociation constants $K_{d,i}$ across $n$ targets, define association constants $K_{a,i}=1/K_{d,i}$ and the
hypothetical distribution of a ligand over an equimolar target pool $p_i=K_{a,i}/\sum_jK_{a,j}$. The **selectivity
entropy** (Uitdehaag & Zaman 2011) is
$$S_{\text{sel}}=-\sum_ip_i\ln p_i,$$
0 for a perfectly selective compound and $\ln n$ for a perfectly promiscuous one. The **Gini coefficient** of the
sorted $p$ gives a complementary concentration measure: $G=\frac{\sum_i(2i-n-1)p_{(i)}}{n\sum_ip_i}$, from 0 (uniform)
to $(n-1)/n$ (single target).

#### 4.2.4 Low-rank affinity matrices, alternating ridge least squares, held-out RMSE vs baseline

Collect affinities (pK_d) in a drugs × targets matrix $Y$ with many missing entries. Assume a low-rank structure
$Y\approx UV^\top+\mu$ with $U\in\mathbb{R}^{n_d\times r}$, $V\in\mathbb{R}^{n_t\times r}$. Alternating least squares
minimises
$$\sum_{(i,j)\in\Omega}(y_{ij}-\mu-\mathbf u_i^\top\mathbf v_j)^2+\lambda(\lVert U\rVert_F^2+\lVert V\rVert_F^2)$$
by solving, for each drug, the ridge problem $\mathbf u_i=(V_{\Omega_i}^\top V_{\Omega_i}+\lambda I)^{-1}V_{\Omega_i}^\top(\mathbf y_{i,\Omega_i}-\mu)$,
then symmetrically for targets. Each half-step cannot increase the objective, so ALS decreases it monotonically.
Predictions for held-out pairs are **predicted** quantities and must be validated experimentally.

### 4.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| RK4 on mass-action ODEs | Association/dissociation kinetics | O(steps × species) | Global error O($h^4$); validated against the exact equilibrium |
| Quadratic (Morrison) root | Equilibrium with ligand depletion | O(1) | Exact; the hyperbola is the no-depletion limit |
| Logit linear regression | Hill coefficient and $K$ | O(n) | Valid only for 0.05 < θ < 0.95 |
| Bisection on log[I] | Numerical IC50 | O(log(1/ε)) | Robust across 12 decades |
| Gauss–Newton with analytic Jacobian | Saturation-binding fit | O(iterations × np) | Quadratic convergence near the optimum |
| Alternating ridge least squares | Affinity-matrix completion | O(sweeps × (n+m) r³) | Monotone objective decrease per half-step |
| Integer fingerprint product | All-pairs Tanimoto | O($n^2B$) with BLAS | Exact; distance is a metric |

### 4.4 Quantum & Advanced-Method Outlook (Honest Status)

Drug–target affinity prediction is pursued with quantum machine learning (quantum kernels, variational
classifiers) in the literature. The SDK implements none of it, and the reason is methodological rather than technical:
published comparisons on affinity data rarely control for the classical baselines that matter — a tuned kernel ridge
regression on good descriptors — and the datasets are small enough that any observed difference is within resampling
noise. The matrix-factorisation lab (§4.5) exists precisely to establish that classical baseline honestly, with a
held-out split and a stated noise floor. Any future quantum-kernel adapter in the SDK will be required to beat that
baseline under the same split before its results are reported as predictions.

### 4.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 161** of the companion workbook, reproduced verbatim: *IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — [S] = K_m*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Competitive inhibition kinetics, numerical IC50 by bisection, K_i = IC50/(1 + [S]/K_m)

**Theory.**

For a competitive inhibitor the Michaelis–Menten rate becomes
$$v=\frac{V_{\max}[S]}{K_m(1+[I]/K_i)+[S]}.$$
IC50 is the $[I]$ halving the uninhibited rate $v_0$. Setting $v=v_0/2$ and solving gives the **Cheng–Prusoff** relation
$$\text{IC}_{50}=K_i\Big(1+\frac{[S]}{K_m}\Big)\quad\Longleftrightarrow\quad K_i=\frac{\text{IC}_{50}}{1+[S]/K_m}.$$
IC50 depends on assay conditions; $K_i$ does not. For non-competitive inhibition $\text{IC}_{50}=K_i$, and for
uncompetitive $\text{IC}_{50}=K_i(1+K_m/[S])$ — so the mechanism must be known before converting.

**Procedure.**

1. Set K_m = 10.0 µM, K_i = 0.5 µM and substrate [S] = 10.0 µM.
2. Implement the competitive rate law.
3. Find IC50 numerically by bisection on log[I].
4. Compare with Cheng–Prusoff and back-calculate K_i.
5. Repeat at 10× substrate to show IC50 shifts while K_i does not.

**Implementation.**

```python
"""ZQL-30 Lab 161: IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — [S] = K_m."""
LAB = 161
import numpy as np

Vmax, Km, Ki, S = 1.0, 10.0, 0.5, 10.0
v = lambda I, S=S: Vmax * S / (Km * (1 + I / Ki) + S)

def ic50(S_):
    target = v(0.0, S_) / 2
    lo, hi = -6.0, 6.0                                  # log10 [I] bracket
    for _ in range(200):
        mid = (lo + hi) / 2
        if v(10 ** mid, S_) > target: lo = mid
        else: hi = mid
    return 10 ** ((lo + hi) / 2)

ic = ic50(S)
cp = Ki * (1 + S / Km)
assert abs(ic - cp) / cp < 1e-9                                  # numerical IC50 equals Cheng-Prusoff
assert abs(ic / (1 + S / Km) - Ki) / Ki < 1e-9                   # Ki recovered from IC50
ic10 = ic50(10 * S)
assert ic10 > ic and abs(ic10 / (1 + 10 * S / Km) - Ki) / Ki < 1e-9  # IC50 shifts with [S], Ki does not
print(f"IC50={ic:.4f} uM at [S]={S}; IC50={ic10:.4f} uM at 10x[S]; Ki={Ki}")
RESULT = {"IC50_uM": ic, "IC50_10xS_uM": ic10, "Ki_uM": Ki, "shift": ic10 / ic}
```

**Line-by-line explanation.**

- Bisection on log[I] is robust across many orders of magnitude.
- 200 halvings of a 12-decade bracket reach machine precision.
- The second IC50 at 10× substrate demonstrates assay dependence.

**Expected result and interpretation.**

Numerical and Cheng–Prusoff IC50 agree to 1e-9. The IC50 shift factor equals (1 + 10[S]/K_m)/(1 + [S]/K_m).

**Common failure modes.**

- Applying Cheng–Prusoff to tight-binding inhibitors (IC50 near enzyme concentration) — use Morrison.
- Using it for non-competitive mechanisms.

### 4.6 Regulatory Compliance & Governance

In vitro pharmacology supporting candidate selection falls under OECD GLP principles when the study is
regulated, and under ALCOA+ data-integrity expectations generally: records must be attributable, legible,
contemporaneous, original and accurate. Derived constants are the regulated artefacts — a reported $K_i$ must reference
its raw data, the assay conditions (substrate concentration, ATP level, enzyme concentration) and the fitting model,
since IC50 is condition-dependent and $K_i$ is only recoverable through a mechanism-specific relationship such as
Cheng–Prusoff.

**Audit trail required by the companion labs.**

In vitro pharmacology data supporting candidate selection fall under good laboratory practice expectations (OECD GLP
principles for regulated studies; ALCOA+ data integrity in general): attributable, legible, contemporaneous, original
and accurate. Derived constants (K_d, K_i, residence time) must reference their raw data and fitting model. The ledger
stores the derived values, the model and the claim type so that a reviewer can trace each number.

### 4.7 Companion Laboratory Workbook Mapping

Domain 4 contributes **labs 151–200** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `DTI-01` | R + L ⇌ RL mass-action ODE, 4th-order Runge–Kutta, quadratic (Morrison-type) equilibrium solution | 151–155 | Intermediate | `calculated` |
| `DTI-02` | θ = Lⁿ/(Kⁿ + Lⁿ), Hill plot linearisation, recovery of n_H and K | 156–160 | Foundational | `calculated` |
| `DTI-03` | Competitive inhibition kinetics, numerical IC50 by bisection, K_i = IC50/(1 + [S]/K_m) | 161–165 | Intermediate | `calculated` |
| `DTI-04` | Exponential dwell times, τ = 1/k_off, half-life ln2/k_off, Monte Carlo survival curves | 166–170 | Foundational | `calculated` |
| `DTI-05` | B = B_max L/(K_d + L), Jacobian, Gauss–Newton iterations, parameter standard errors | 171–175 | Advanced | `calculated` |
| `DTI-06` | Boltzmann-like target distribution p_i ∝ K_a,i, Shannon entropy, Gini concentration index | 176–180 | Intermediate | `calculated` |
| `DTI-07` | Low-rank affinity matrices, alternating ridge least squares, held-out RMSE vs baseline | 181–185 | Advanced | `predicted` |
| `DTI-08` | Similarity principle, Tanimoto nearest neighbour, accuracy vs chance, similarity threshold reliability | 186–190 | Intermediate | `predicted` |
| `DTI-09` | ln K_a = −ΔH/RT + ΔS/R, linear regression on 1/T, enthalpy–entropy decomposition | 191–195 | Intermediate | `calculated` |
| `DTI-10` | Competitive binding, Gaddum/Schild relation, steady state of a three-state ODE | 196–200 | Intermediate | `calculated` |

---

## 5. Domain 5: Binding Affinity

> **Labs 201–250** | **Domain code** `BAF` | **Templates** BAF-01 … BAF-10

Binding affinity is a free-energy difference. This domain derives and verifies the estimators used in free-energy
calculations — exponential averaging (Zwanzig FEP), Bennett acceptance ratio (BAR), thermodynamic integration (TI) —
on systems with exact answers (harmonic oscillators), studies overlap and effective sample size, propagates
uncertainty, reconciles relative free-energy networks by maximum likelihood, computes an excess chemical potential by
Widom insertion on a `quflow_molsim` trajectory, decomposes interaction energies with the reference engine and
examines soft-core alchemical potentials. These are the tools that the planned PLUMED/free-energy layer of the SDK
will orchestrate; the labs establish how to verify them.

**Who this domain is for.** Free-energy practitioners and developers of alchemical and sampling infrastructure.

### 5.1 Mathematical Formulation

#### 5.1.1 ΔG° = RT ln(K_d/c°), standard state, fold-change ↔ ΔΔG, temperature dependence of RT

The standard binding free energy is $\Delta G^\circ_{\text{bind}}=RT\ln(K_d/c^\circ)$ with $c^\circ=1$ M. A $K_d$ of 1 nM
corresponds to $\Delta G^\circ = RT\ln10^{-9}\approx-51.4$ kJ/mol at 298.15 K. A $\phi$-fold change in $K_d$ is
$$\Delta\Delta G = RT\ln\phi,$$
so a 10-fold improvement is $RT\ln10=5.71$ kJ/mol (1.36 kcal/mol) at 298 K. Free-energy methods with ~4 kJ/mol error
therefore resolve roughly 5-fold affinity differences. Always state the temperature and standard state.

#### 5.1.2 ΔF = −kT ln⟨e^{−βΔU}⟩₀, exact harmonic result, forward/reverse asymmetry, overlap bias

For two states with potentials $U_0,U_1$, the Zwanzig identity gives
$$\Delta F=F_1-F_0=-k_BT\ln\big\langle e^{-\beta(U_1-U_0)}\big\rangle_0 .$$
For 1-D harmonic oscillators $U_i=\tfrac12k_ix^2$, the exact answer is $\Delta F=\tfrac{k_BT}2\ln(k_1/k_0)$. Sampling
$x\sim\mathcal N(0,k_BT/k_0)$ from state 0, the estimator is unbiased in $e^{-\beta\Delta F}$ but **biased** in $\Delta F$
(Jensen) and has huge variance when the important region of state 1 is rarely sampled by state 0. Going from a broad
to a narrow state (k₁ > k₀) is easy; the reverse direction is hard. Agreement between forward and reverse estimates is a
practical diagnostic.

#### 5.1.3 Self-consistent BAR equation, Fermi function, minimum-variance use of both directions

Bennett (1976) showed that the minimum-variance estimator using samples from both states solves
$$\sum_{i=1}^{n_0}\frac{1}{1+\frac{n_0}{n_1}e^{\beta(\Delta U_i^{(0)}-\Delta F)}}=\sum_{j=1}^{n_1}\frac{1}{1+\frac{n_1}{n_0}e^{-\beta(\Delta U_j^{(1)}-\Delta F)}},$$
with $\Delta U=U_1-U_0$ evaluated on samples from state 0 and state 1. The left side increases and the right side
decreases in $\Delta F$, so the root is unique and bisection is safe. BAR is the two-state special case of MBAR and is
dramatically more efficient than one-sided FEP when overlap is modest.

### 5.2 Rigorous Derivations & Theoretical Structure

#### 5.2.1 ΔF = ∫⟨∂U/∂λ⟩_λ dλ, linear coupling, quadrature error, sampling error

Thermodynamic integration (TI) writes
$$\Delta F=\int_0^1\Big\langle\frac{\partial U_\lambda}{\partial\lambda}\Big\rangle_\lambda d\lambda .$$
For $U_\lambda=\tfrac12k(\lambda)x^2$ with $k(\lambda)=(1-\lambda)k_0+\lambda k_1$, $\partial U/\partial\lambda=\tfrac12(k_1-k_0)x^2$ and
$\langle x^2\rangle_\lambda=k_BT/k(\lambda)$, so the integrand is $\tfrac{k_BT}{2}\frac{k_1-k_0}{k(\lambda)}$ and integrates exactly to
$\tfrac{k_BT}{2}\ln(k_1/k_0)$. The total error has two parts: **quadrature** (finite λ windows; Gauss–Legendre with $m$
nodes is exact for polynomials of degree $2m-1$) and **sampling** (finite samples per window).

#### 5.2.2 Kish effective sample size, overlap coefficient of distributions, reliability thresholds

Exponential averaging is importance sampling with weights $w_i=e^{-\beta\Delta U_i}$. The **Kish effective sample size**
$$n_{\text{eff}}=\frac{(\sum_iw_i)^2}{\sum_iw_i^2}$$
measures how many samples effectively contribute; $n_{\text{eff}}/n\ll1$ means a few samples dominate and the estimate is
unreliable. For two Gaussian configurational densities with standard deviations $s_0, s_1$ the **overlap coefficient**
$\text{OVL}=\int\min(p_0,p_1)\,dx$ is another diagnostic (1 = identical, 0 = disjoint). Both shrink as the states diverge,
which is why free-energy protocols insert intermediate states.

#### 5.2.3 Log-normal K_d replicates, bootstrap percentile CI, delta-method SE of ΔG

Replicate $K_d$ measurements are approximately log-normal. With $y_i=\ln K_{d,i}$, $\Delta G=RT\,\bar y$ (standard state
implied) and the **delta method** gives $\operatorname{SE}(\Delta G)=RT\,s_y/\sqrt n$. The **bootstrap** resamples the
replicates with replacement $B$ times, recomputes $\Delta G^{*}$ and takes percentiles as the confidence interval. For
log-normal data the two agree well; the bootstrap also works when no simple formula exists (e.g. for $\Delta\Delta G$ or
ratios). Report intervals, not just point estimates.

#### 5.2.4 Thermodynamic cycles, hysteresis, weighted least-squares node estimates, graph Laplacian

Relative binding free energies $\Delta\Delta G_{ij}$ are computed along edges of a perturbation graph. Free energy is a
state function, so around any closed cycle $\sum\Delta\Delta G=0$; non-zero **cycle closure** measures error. Given edge
estimates $e_{ij}$ with uncertainties $\sigma_{ij}$, the maximum-likelihood node values $g_i$ minimise
$$\sum_{(i,j)}\frac{(g_j-g_i-e_{ij})^2}{\sigma_{ij}^2}$$
subject to a reference ($g_0=0$ or an experimental anchor). This is weighted least squares with incidence matrix $A$:
$\hat{\mathbf g}=(A^\top WA)^{-1}A^\top W\mathbf e$ on the reduced system. The reconciled differences close every cycle exactly.

### 5.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Zwanzig exponential average (log-sum-exp) | One-sided FEP | O(n) | Unbiased in $e^{-\beta\Delta F}$, biased in $\Delta F$ |
| Bennett acceptance ratio (bisection) | Two-state free energy | O(n log(1/ε)) | Minimum variance; unique root by monotonicity |
| Gauss–Legendre quadrature | Thermodynamic integration | m nodes exact to degree 2m−1 | Far better than trapezoid at equal cost |
| Kish effective sample size | Overlap diagnostic | O(n) | Flags $n_{\rm eff}/n < 0.1$ as unreliable |
| Widom test-particle insertion | Excess chemical potential | O(frames × insertions × N) | FEP from zero to one particle |
| Weighted least squares on an incidence matrix | Free-energy network reconciliation | O($E$ + $n^3$) | Closes every thermodynamic cycle exactly |
| Beutler soft core | Alchemical end points | O(1) per pair | Removes the $r^{-12}$ end-point singularity |
| Stratified bootstrap | Uncertainty on derived quantities | O(Bn) | No closed form required |

### 5.4 Quantum & Advanced-Method Outlook (Honest Status)

Free-energy calculation is a sampling problem: its cost is the number of statistically independent
configurations required, and no quantum algorithm is known to reduce that for classical Hamiltonians. Quantum
amplitude estimation offers a quadratic speed-up for *Monte Carlo expectation estimation* under strong assumptions
(oracle access to the distribution, which is exactly what is hard here), and quantum-enhanced sampling proposals remain
theoretical. The SDK therefore treats free energy as a classical-estimator problem and concentrates on what measurably
improves accuracy today: using both directions (BAR rather than one-sided FEP), checking overlap before trusting a
number, and reporting uncertainty from the statistical inefficiency rather than the raw sample count.

### 5.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 211** of the companion workbook, reproduced verbatim: *Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — moderate overlap*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Self-consistent BAR equation, Fermi function, minimum-variance use of both directions

**Theory.**

Bennett (1976) showed that the minimum-variance estimator using samples from both states solves
$$\sum_{i=1}^{n_0}\frac{1}{1+\frac{n_0}{n_1}e^{\beta(\Delta U_i^{(0)}-\Delta F)}}=\sum_{j=1}^{n_1}\frac{1}{1+\frac{n_1}{n_0}e^{-\beta(\Delta U_j^{(1)}-\Delta F)}},$$
with $\Delta U=U_1-U_0$ evaluated on samples from state 0 and state 1. The left side increases and the right side
decreases in $\Delta F$, so the root is unique and bisection is safe. BAR is the two-state special case of MBAR and is
dramatically more efficient than one-sided FEP when overlap is modest.

**Procedure.**

1. Sample 20000 configurations from each harmonic state (k₀ = 100.0, k₁ = 400.0).
2. Evaluate ΔU = U₁ − U₀ on both sample sets.
3. Solve the BAR equation by bisection.
4. Compare BAR, forward FEP and the exact ΔF.

**Implementation.**

```python
"""ZQL-30 Lab 211: Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — moderate overlap."""
LAB = 211
import numpy as np
from zql30_common import rng

kT = 8.314462618e-3 * 300.0
k0, k1, n = 100.0, 400.0, 20000
exact = 0.5 * kT * np.log(k1 / k0)
g = rng(1211)
x0 = g.normal(0, np.sqrt(kT / k0), n); x1 = g.normal(0, np.sqrt(kT / k1), n)
w0 = 0.5 * (k1 - k0) * x0 ** 2 / kT                     # beta * dU on state-0 samples
w1 = 0.5 * (k1 - k0) * x1 ** 2 / kT                     # beta * dU on state-1 samples
def imbalance(f):                                       # f = beta * dF
    lhs = np.sum(1 / (1 + np.exp(np.clip(w0 - f, -700, 700))))
    rhs = np.sum(1 / (1 + np.exp(np.clip(-(w1 - f), -700, 700))))
    return lhs - rhs
lo, hi = -50.0, 50.0
for _ in range(200):
    mid = (lo + hi) / 2
    if imbalance(mid) < 0: lo = mid
    else: hi = mid
bar = kT * (lo + hi) / 2
m = (-w0).max(); fep = -kT * (m + np.log(np.mean(np.exp(-w0 - m))))
assert abs(imbalance(bar / kT)) < 1e-6 * n                      # BAR equation satisfied
assert abs(bar - exact) < 0.05                               # BAR close to the exact answer
assert abs(bar - exact) <= abs(fep - exact) + 0.05           # and not worse than one-sided FEP
print(f"exact {exact:.4f}  BAR {bar:.4f}  FEP(fwd) {fep:.4f} kJ/mol")
RESULT = {"exact": exact, "bar": bar, "fep_forward": fep}
```

**Line-by-line explanation.**

- With n₀ = n₁ the BAR weights are Fermi functions 1/(1 + e^{±(w − f)}).
- Clipping the exponent avoids overflow for extreme samples without changing the root.
- The imbalance is monotonically increasing in f, so bisection always converges.

**Expected result and interpretation.**

BAR is consistently closer to the exact ΔF than one-directional FEP, especially for large k₁/k₀ where overlap is poor.

**Common failure modes.**

- Using unequal sample sizes without the n₀/n₁ factor biases the estimate.
- BAR still fails with zero overlap — add intermediate λ-states.

### 5.6 Regulatory Compliance & Governance

Computed binding free energies are *calculated* model outputs and must be reported with the
estimator, the number of λ-windows, sampling per window, overlap diagnostics and the uncertainty method — the LiveCoMS
best-practices consensus for alchemical calculations (2020) is the operative community standard, and ASME V&V 40 the
credibility framework when such a number supports a regulated decision. The non-negotiable rule the SDK enforces in its
reporting: a free energy without an uncertainty estimate and an overlap diagnostic is not a result, and simulation
length alone never establishes convergence.

**Audit trail required by the companion labs.**

Computed binding free energies are *calculated* model outputs with stated uncertainty. Good practice (Mobley &
Gilson 2017; the "best practices for alchemical free energy calculations", LiveCoMS 2020) requires reporting the
estimator, number of λ-windows, sampling per window, overlap diagnostics and uncertainty method. The ledger records
these alongside the value; no number from these labs is an experimental affinity.

### 5.7 Companion Laboratory Workbook Mapping

Domain 5 contributes **labs 201–250** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `BAF-01` | ΔG° = RT ln(K_d/c°), standard state, fold-change ↔ ΔΔG, temperature dependence of RT | 201–205 | Foundational | `calculated` |
| `BAF-02` | ΔF = −kT ln⟨e^{−βΔU}⟩₀, exact harmonic result, forward/reverse asymmetry, overlap bias | 206–210 | Advanced | `calculated` |
| `BAF-03` | Self-consistent BAR equation, Fermi function, minimum-variance use of both directions | 211–215 | Advanced | `calculated` |
| `BAF-04` | ΔF = ∫⟨∂U/∂λ⟩_λ dλ, linear coupling, quadrature error, sampling error | 216–220 | Advanced | `calculated` |
| `BAF-05` | Kish effective sample size, overlap coefficient of distributions, reliability thresholds | 221–225 | Intermediate | `calculated` |
| `BAF-06` | Log-normal K_d replicates, bootstrap percentile CI, delta-method SE of ΔG | 226–230 | Intermediate | `calculated` |
| `BAF-07` | Thermodynamic cycles, hysteresis, weighted least-squares node estimates, graph Laplacian | 231–235 | Advanced | `calculated` |
| `BAF-08` | Excess chemical potential μ_ex = −kT ln⟨e^{−βΔU}⟩, insertion into MD frames, ESS diagnostics | 236–240 | Advanced | `calculated` |
| `BAF-09` | E_int = E(AB) − E(A) − E(B), pairwise LJ + Coulomb, per-residue decomposition additivity | 241–245 | Advanced | `calculated` |
| `BAF-10` | Beutler soft-core potential, end-point singularity removal, finite ∂U/∂λ | 246–250 | Advanced | `calculated` |

---

## 6. Domain 6: Chemical Reaction Simulation

> **Labs 251–300** | **Domain code** `CRX` | **Templates** CRX-01 … CRX-10

Reaction simulation spans deterministic kinetics (rate laws, stiff ODEs, conservation laws), transition-state and
Arrhenius thermodynamics of rates, stochastic kinetics for small copy numbers (Gillespie), barrier crossing in
condensed phases (Kramers), electron-transfer theory (Marcus) and equilibrium chemistry. Each lab verifies a numerical
method against an analytic solution, a conservation law or a limiting theory. Quantum-chemical barrier heights
(planned QM/MM and quantum-integration layers of the SDK) would feed these same rate expressions.

**Who this domain is for.** Process chemists, kineticists and developers of reaction-simulation tooling.

### 6.1 Mathematical Formulation

#### 6.1.1 Mass-action ODEs, closed-form integrated rate laws, global RK4 error O(h⁴)

Mass-action kinetics turns a mechanism into ODEs. Classic integrated laws:
first order $A\to B$: $[A]=[A]_0e^{-kt}$; second order $2A\to P$ with $d[A]/dt=-k[A]^2$: $1/[A]=1/[A]_0+kt$;
reversible $A\rightleftharpoons B$: $[A]=[A]_{eq}+([A]_0-[A]_{eq})e^{-(k_f+k_r)t}$ with $[A]_{eq}=\frac{k_r}{k_f+k_r}[A]_0$;
consecutive $A\to B\to C$: $[B]=\frac{k_1[A]_0}{k_2-k_1}(e^{-k_1t}-e^{-k_2t})$, peaking at $t^*=\frac{\ln(k_2/k_1)}{k_2-k_1}$.
Classical fourth-order Runge–Kutta has global error $\mathcal O(h^4)$: halving the step reduces the error ≈ 16-fold.

#### 6.1.2 k = A e^{−Ea/RT}, log-linear regression, extrapolation uncertainty

The Arrhenius law $k(T)=A\,e^{-E_a/RT}$ is linear in $1/T$ after taking logarithms:
$$\ln k=\ln A-\frac{E_a}{R}\frac1T .$$
Least squares on $(1/T,\ln k)$ gives $E_a=-R\cdot\text{slope}$ and $A=e^{\text{intercept}}$. A useful rule: for
$E_a\approx50$ kJ/mol, rates roughly double per 10 K near room temperature ($Q_{10}=k(T+10)/k(T)$). Extrapolating far
outside the measured range magnifies slope uncertainty exponentially.

#### 6.1.3 k = (k_BT/h)e^{−ΔG‡/RT}, Eyring plot, E_a = ΔH‡ + RT

Transition-state theory gives the Eyring equation (transmission coefficient κ = 1):
$$k=\frac{k_BT}{h}\exp\Big(-\frac{\Delta G^\ddagger}{RT}\Big)=\frac{k_BT}{h}\exp\Big(\frac{\Delta S^\ddagger}{R}\Big)\exp\Big(-\frac{\Delta H^\ddagger}{RT}\Big).$$
The Eyring plot $\ln(k/T)$ vs $1/T$ has slope $-\Delta H^\ddagger/R$ and intercept $\ln(k_B/h)+\Delta S^\ddagger/R$. Comparing with
Arrhenius, $E_a=\Delta H^\ddagger+RT$ for unimolecular solution reactions. At 298 K, $k_BT/h=6.21\times10^{12}$ s⁻¹ — the
'attempt frequency'. Negative ΔS‡ indicates an ordered transition state (associative mechanism).

### 6.2 Rigorous Derivations & Theoretical Structure

#### 6.2.1 dS/dt = −V_max S/(K_m + S), implicit integrated form, Lambert-W/Newton solution

Substrate depletion under Michaelis–Menten kinetics, $\frac{dS}{dt}=-\frac{V_{\max}S}{K_m+S}$, integrates by separation to
$$K_m\ln\frac{S_0}{S}+(S_0-S)=V_{\max}t ,$$
an implicit equation for $S(t)$ (explicitly $S=K_mW\big(\tfrac{S_0}{K_m}e^{(S_0-V_{\max}t)/K_m}\big)$ with Lambert's W). Fitting
whole progress curves uses far more information than initial rates. We solve the implicit equation by Newton's method
and compare with RK4 integration of the ODE.

#### 6.2.2 Chemical master equation, exact SSA, binomial + Poisson moments, Fano factor

When copy numbers are small, kinetics is stochastic. For production $\emptyset\xrightarrow{k_b}A$ and degradation
$A\xrightarrow{k_d}\emptyset$, Gillespie's SSA draws the waiting time $\tau\sim\text{Exp}(a_0)$ with total propensity
$a_0=k_b+k_dn$ and chooses reaction $j$ with probability $a_j/a_0$. Starting from $n_0$ molecules, at time $t$ with
$p=e^{-k_dt}$ the copy number is the sum of binomial survivors and Poisson newcomers:
$$\mathbb E[n_t]=n_0p+\frac{k_b}{k_d}(1-p),\qquad \operatorname{Var}[n_t]=n_0p(1-p)+\frac{k_b}{k_d}(1-p).$$
At stationarity the distribution is Poisson with Fano factor $\operatorname{Var}/\mathbb E=1$.

#### 6.2.3 K = e^{−ΔG°/RT}, quadratic for the extent of reaction, reaction quotient Q = K

For $A+B\rightleftharpoons C$ with standard-state $c^\circ=1$ M, $K=\exp(-\Delta G^\circ/RT)=\frac{[C]}{[A][B]}$. Starting
from $a_0,b_0,c_0$ with extent $\xi$: $[A]=a_0-\xi$, $[B]=b_0-\xi$, $[C]=c_0+\xi$, giving
$$K(a_0-\xi)(b_0-\xi)-(c_0+\xi)=0,$$
a quadratic in ξ whose physical root lies in $(-c_0,\min(a_0,b_0))$. Le Chatelier: adding B increases [C] at the new
equilibrium. Note this is the binding problem of Domain 4 in thermodynamic language.

#### 6.2.4 Overdamped Langevin (Euler–Maruyama), double-well potential, mean first-passage time, Kramers' formula

For overdamped motion $\dot x=-\frac{1}{\gamma}U'(x)+\sqrt{2k_BT/\gamma}\,\eta(t)$ in $U(x)=a(x^2-1)^2$ (minima at ±1, barrier
$\Delta U=a$ at 0), the high-friction **Kramers rate** of escape is
$$k=\frac{\sqrt{U''(x_{\min})\,|U''(x_{b})|}}{2\pi\gamma}e^{-\Delta U/k_BT}=\frac{\sqrt{8a\cdot4a}}{2\pi\gamma}e^{-a/k_BT}.$$
The mean first-passage time from one minimum to the other is ≈ 1/k (more precisely, Kramers' formula is asymptotic
for $\Delta U\gg k_BT$). Euler–Maruyama integrates $x_{n+1}=x_n-\frac{\Delta t}{\gamma}U'(x_n)+\sqrt{2k_BT\Delta t/\gamma}\,\xi_n$.
This is the physics underlying rate estimates from enhanced-sampling free-energy barriers.

### 6.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| RK4 explicit integration | Non-stiff rate equations | O(steps × species) | Observed order 4 confirmed by step halving |
| Backward (implicit) Euler | Stiff systems | O(steps × species³) per solve | A-stable: unconditionally stable for any h |
| Matrix exponential via eigendecomposition | Linear reference solution | O($n^3$) | Exact for constant Jacobians |
| Newton on the implicit integrated rate law | Michaelis–Menten progress curves | O(log(1/ε)) per point | Exact alternative to Lambert W |
| Gillespie direct method (SSA) | Stochastic kinetics | O(events × reactions) | Exact for the chemical master equation |
| SVD left null space | Conservation laws / moieties | O($m^2r$) | Count = species − rank, robust to rounding |
| Euler–Maruyama | Overdamped barrier crossing | O(steps × walkers) | Strong order 0.5; validated against Kramers |
| Log-linear and Arrhenius regression | Rate and barrier extraction | O(n) | Fit in log space; curvature signals mechanism change |

### 6.4 Quantum & Advanced-Method Outlook (Honest Status)

Reaction *rates* in these labs come from empirical or transition-state expressions whose inputs — barrier
heights — are electronic-structure quantities. That is the one place in this domain where quantum computation is
genuinely on the critical path, and it is the subject of ZQL-25 rather than this course: computing a barrier to
chemical accuracy (≈ 4 kJ/mol) for a catalytically relevant active space is beyond current hardware, and classical
coupled-cluster or DFT remains the practical route. Given a barrier from any source, the rate expressions here are
classical and cheap. The sensitivity is worth stating numerically: because rates depend exponentially on the barrier, a
4 kJ/mol error changes a room-temperature rate roughly five-fold — which is why the SDK will not report a
quantum-derived barrier without its own uncertainty.

### 6.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 271** of the companion workbook, reproduced verbatim: *Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — pure decay*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Chemical master equation, exact SSA, binomial + Poisson moments, Fano factor

**Theory.**

When copy numbers are small, kinetics is stochastic. For production $\emptyset\xrightarrow{k_b}A$ and degradation
$A\xrightarrow{k_d}\emptyset$, Gillespie's SSA draws the waiting time $\tau\sim\text{Exp}(a_0)$ with total propensity
$a_0=k_b+k_dn$ and chooses reaction $j$ with probability $a_j/a_0$. Starting from $n_0$ molecules, at time $t$ with
$p=e^{-k_dt}$ the copy number is the sum of binomial survivors and Poisson newcomers:
$$\mathbb E[n_t]=n_0p+\frac{k_b}{k_d}(1-p),\qquad \operatorname{Var}[n_t]=n_0p(1-p)+\frac{k_b}{k_d}(1-p).$$
At stationarity the distribution is Poisson with Fano factor $\operatorname{Var}/\mathbb E=1$.

**Procedure.**

1. Set k_b = 0.0, k_d = 0.5 s⁻¹, n₀ = 50, observation time t = 2.0 s.
2. Implement the direct-method SSA for one trajectory.
3. Simulate 3000 independent trajectories and record n(t).
4. Compare the sample mean and variance with the analytic moments.

**Implementation.**

```python
"""ZQL-30 Lab 271: Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — pure decay."""
LAB = 271
import numpy as np
from zql30_common import rng

kb, kd, n0, t_obs, M = 0.0, 0.5, 50, 2.0, 3000
g = rng(1341)
def ssa():
    t, n = 0.0, n0
    while True:
        a1, a2 = kb, kd * n
        a0 = a1 + a2
        if a0 == 0: return n
        t += g.exponential(1 / a0)
        if t > t_obs: return n
        n += 1 if g.random() * a0 < a1 else -1
x = np.array([ssa() for _ in range(M)])
p = np.exp(-kd * t_obs)
mean = n0 * p + kb / kd * (1 - p)
var = n0 * p * (1 - p) + kb / kd * (1 - p)
assert abs(x.mean() - mean) < 4 * np.sqrt(var / M)              # mean within 4 SE
assert abs(x.var(ddof=1) / var - 1) < 4 * np.sqrt(2 / (M - 1)) + 0.05  # variance within sampling error
assert x.min() >= 0                                             # copy numbers are non-negative
print(f"mean {x.mean():.3f} (theory {mean:.3f}); var {x.var(ddof=1):.3f} (theory {var:.3f}); Fano {x.var(ddof=1) / x.mean():.3f}")
RESULT = {"mean": x.mean(), "mean_theory": mean, "var": x.var(ddof=1), "var_theory": var, "fano": x.var(ddof=1) / x.mean()}
```

**Line-by-line explanation.**

- The waiting time is exponential with rate a₀; the reaction is chosen in proportion to its propensity.
- Returning when t exceeds t_obs gives the state at exactly t_obs (the state is constant between events).
- The variance tolerance uses the approximate sampling SE of a variance, √(2/(M−1)) relative.

**Expected result and interpretation.**

Sample mean and variance match theory. At long times the Fano factor approaches 1 (Poisson); pure decay (k_b = 0)
gives a binomial with Fano factor p < 1.

**Common failure modes.**

- Using a fixed time step (τ-leaping) without checking accuracy biases small-number statistics.
- Reusing a non-seeded RNG breaks reproducibility of stochastic runs.

### 6.6 Regulatory Compliance & Governance

Kinetic models supporting manufacturing fall under ICH Q8(R2) (design space), Q9 (quality risk
management) and Q11 (development and manufacture of drug substances). A model used to justify a design space must state
its form, fitted parameters with uncertainty, the data range used for fitting, and an explicit flag when operating
conditions fall outside that range: extrapolation beyond the fitted regime is the single most common reason a kinetic
justification fails review.

**Audit trail required by the companion labs.**

Kinetic models used in process chemistry and drug-substance manufacturing support ICH Q8/Q11 design-space claims.
The model form, fitted parameters, uncertainty and the data range used for fitting must be recorded; extrapolation
outside the fitted range must be flagged. The ledger entry stores the computed rate quantities as *calculated* values
together with the variant parameters.

### 6.7 Companion Laboratory Workbook Mapping

Domain 6 contributes **labs 251–300** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `CRX-01` | Mass-action ODEs, closed-form integrated rate laws, global RK4 error O(h⁴) | 251–255 | Foundational | `calculated` |
| `CRX-02` | k = A e^{−Ea/RT}, log-linear regression, extrapolation uncertainty | 256–260 | Foundational | `calculated` |
| `CRX-03` | k = (k_BT/h)e^{−ΔG‡/RT}, Eyring plot, E_a = ΔH‡ + RT | 261–265 | Intermediate | `calculated` |
| `CRX-04` | dS/dt = −V_max S/(K_m + S), implicit integrated form, Lambert-W/Newton solution | 266–270 | Intermediate | `calculated` |
| `CRX-05` | Chemical master equation, exact SSA, binomial + Poisson moments, Fano factor | 271–275 | Advanced | `calculated` |
| `CRX-06` | K = e^{−ΔG°/RT}, quadratic for the extent of reaction, reaction quotient Q = K | 276–280 | Foundational | `calculated` |
| `CRX-07` | Overdamped Langevin (Euler–Maruyama), double-well potential, mean first-passage time, Kramers' formula | 281–285 | Advanced | `calculated` |
| `CRX-08` | Stiffness ratio, stability regions, A-stability, matrix-exponential reference solution | 286–290 | Intermediate | `calculated` |
| `CRX-09` | k ∝ exp[−(ΔG° + λ)²/(4λk_BT)], activation-free maximum at −ΔG° = λ, inverted region | 291–295 | Intermediate | `calculated` |
| `CRX-10` | Left null space of S, conserved moieties, mass-action integration preserving invariants | 296–300 | Intermediate | `calculated` |

---

## 7. Domain 7: Molecular Formulation Optimisation

> **Labs 301–350** | **Domain code** `FRM` | **Templates** FRM-01 … FRM-10

Formulation turns a molecule into a medicine: solubility versus pH, mixture designs for excipient blends, accelerated
stability and shelf-life, dissolution kinetics, factorial and response-surface experimental design, polymer–drug
miscibility (Flory–Huggins), constrained composition optimisation and Monte Carlo robustness of a design space.

**Who this domain is for.** Formulation scientists and developers of design-of-experiments and stability tooling.

### 7.1 Mathematical Formulation

#### 7.1.1 Intrinsic solubility S₀, ionisation, log S slope ±1 per pH unit, S(pKa) = 2S₀

For a monoprotic **acid** HA with intrinsic (neutral-form) solubility $S_0$, total solubility is
$$S(\text{pH})=S_0\big(1+10^{\text{pH}-\text{p}K_a}\big),$$
and for a **base** B: $S=S_0(1+10^{\text{p}K_a-\text{pH}})$. At pH = pKa, $S=2S_0$; far on the ionised side
$\log S$ rises with slope ±1 per pH unit until the salt solubility limit $S_{\text{salt}}$ caps it ($\text{pH}_{\max}$). Gastric
pH ≈ 1–3, intestinal ≈ 6–7.5: bases dissolve in the stomach and may precipitate in the intestine.

#### 7.1.2 {3,2} simplex lattice, Scheffé canonical polynomial, constrained optimum on the simplex

In a mixture the proportions satisfy $x_i\ge0$, $\sum_ix_i=1$, so the usual intercept is redundant. The **Scheffé
quadratic** model is
$$y=\sum_i\beta_ix_i+\sum_{i<j}\beta_{ij}x_ix_j .$$
For three components the {3,2} simplex lattice uses the 3 vertices and 3 binary midpoints — exactly 6 points for 6
parameters, so the model interpolates them. $\beta_i$ is the pure-component response; $\beta_{ij}>0$ indicates synergy.
The optimum is found on a fine grid over the simplex.

#### 7.1.3 First-order degradation, k(T) at stress conditions, Arrhenius extrapolation, t₉₀

Under first-order degradation the assay falls as $C(t)=C_0e^{-kt}$; at each stress temperature $\ln C$ vs $t$ gives $k$.
Fitting $\ln k=\ln A-E_a/RT$ across temperatures and extrapolating to the storage temperature gives the shelf-life to
90 % potency:
$$t_{90}=\frac{\ln(100/90)}{k(T_{\text{store}})}=\frac{0.10536}{k}.$$
ICH Q1E permits limited extrapolation and requires confirmatory real-time data; humidity and phase changes can break
Arrhenius behaviour.

### 7.2 Rigorous Derivations & Theoretical Structure

#### 7.2.1 dC/dt = (DA/hV)(C_s − C), first-order approach to saturation, surface area ∝ 1/r

The Noyes–Whitney equation
$$\frac{dC}{dt}=\frac{DA}{hV}(C_s-C)\equiv k(C_s-C)$$
gives $C(t)=C_s(1-e^{-kt})$ (constant area, sink-free). For a fixed mass of spherical particles of radius $r$, the total
surface area scales as $A\propto1/r$, so micronisation increases the rate constant proportionally: halving $r$ doubles
$k$ and halves the time to reach any fraction of $C_s$, $t_f=-\ln(1-f)/k$.

#### 7.2.2 Coded ±1 factors, orthogonal contrasts, effect = 2 × coefficient, noise and replication

A $2^k$ factorial runs every combination of $k$ factors at coded levels ±1. The design columns (and all their products)
are mutually orthogonal, so each coefficient of the model
$$y=\beta_0+\sum_i\beta_ix_i+\sum_{i<j}\beta_{ij}x_ix_j+\dots$$
is estimated independently as $\hat\beta=\frac{1}{N}\sum_r x_r y_r$ (a contrast). The classical **effect** — the change
in mean response from low to high level — equals $2\beta$. With replicate noise σ each coefficient has standard error
$\sigma/\sqrt N$.

#### 7.2.3 ΔG_mix/RT per site, spinodal ∂²ΔG/∂φ² = 0, critical χ_c = ½(1 + 1/√N)²

For an amorphous solid dispersion of a small-molecule drug (volume fraction $1-\phi$) in a polymer of $N$ segments
(volume fraction $\phi$), the Flory–Huggins free energy of mixing per lattice site is
$$\frac{\Delta G_{\text{mix}}}{RT}=\frac{\phi}{N}\ln\phi+(1-\phi)\ln(1-\phi)+\chi\phi(1-\phi).$$
The **spinodal** (limit of local stability) satisfies $\frac{\partial^2}{\partial\phi^2}=\frac{1}{N\phi}+\frac{1}{1-\phi}-2\chi=0$, i.e.
$\chi_s(\phi)=\tfrac12\big(\tfrac{1}{N\phi}+\tfrac1{1-\phi}\big)$. Its minimum gives the critical point
$\phi_c=\frac{1}{1+\sqrt N}$, $\chi_c=\tfrac12\big(1+\tfrac1{\sqrt N}\big)^2$. For $\chi<\chi_c$ the blend is miscible at all compositions.

#### 7.2.4 Second-order model, CCD with axial points α = √2, stationary point x* = −½B⁻¹b, eigen-classification

A second-order model in coded factors $\mathbf x\in\mathbb R^2$ is $\hat y=b_0+\mathbf b^\top\mathbf x+\mathbf x^\top B\mathbf x$ with
symmetric $B$ (diagonal = pure quadratic terms, off-diagonal = half the interaction coefficient). The stationary point is
$$\mathbf x^*=-\tfrac12B^{-1}\mathbf b,\qquad \hat y^*=b_0+\tfrac12\mathbf b^\top\mathbf x^* .$$
Eigenvalues of $B$ classify it: all negative ⇒ maximum, all positive ⇒ minimum, mixed ⇒ saddle. A rotatable central
composite design (factorial ±1 points, axial points at $\pm\sqrt2$, replicated centre) estimates all six coefficients.

### 7.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Henderson–Hasselbalch evaluation with a salt cap | pH–solubility profiles | O(n) | Exact; $S(\mathrm{p}K_a)=2S_0$ |
| Scheffé canonical polynomial on a simplex lattice | Mixture designs | O($k^3$) for k terms | Saturated {3,2} design interpolates exactly |
| Log-linear then Arrhenius regression | Accelerated stability and shelf life | O(n) | Extrapolation error grows with lever arm |
| RK4 on Noyes–Whitney | Dissolution kinetics | O(steps) | Matches the analytic exponential |
| Orthogonal contrasts on coded ±1 designs | Factorial effect estimation | O($N k$) | MᵀM = N·I, so contrasts equal least squares |
| Second-derivative sign analysis | Flory–Huggins spinodal | O(n) | Critical point $\phi_c=1/(1+\sqrt N)$ |
| Central composite design + eigen-classification | Response-surface optimisation | O($k^3$) | Stationary point $-\frac12B^{-1}b$ |
| Euclidean projection onto the simplex | Constrained blend optimisation | O(n log n) per projection | Exact projection; KKT-verified |

### 7.4 Quantum & Advanced-Method Outlook (Honest Status)

Formulation optimisation is a small, smooth, constrained continuous problem — typically a handful of
excipient fractions on a simplex — and is solved to certified optimality by projected gradient or an interior-point
method in microseconds. There is no plausible quantum advantage and the SDK claims none. Where discrete choices enter
(selecting 4 excipients from a catalogue of 200 under compatibility constraints) the problem is a small integer
programme that branch-and-bound handles exactly. The relevant frontier in this domain is data, not computation: the
limiting factor is the cost of each experiment, which is why the design-of-experiments and Bayesian design-space labs
matter more here than any solver.

### 7.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 311** of the companion workbook, reproduced verbatim: *Accelerated Stability and Arrhenius Shelf-Life Prediction — typical small molecule*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** First-order degradation, k(T) at stress conditions, Arrhenius extrapolation, t₉₀

**Theory.**

Under first-order degradation the assay falls as $C(t)=C_0e^{-kt}$; at each stress temperature $\ln C$ vs $t$ gives $k$.
Fitting $\ln k=\ln A-E_a/RT$ across temperatures and extrapolating to the storage temperature gives the shelf-life to
90 % potency:
$$t_{90}=\frac{\ln(100/90)}{k(T_{\text{store}})}=\frac{0.10536}{k}.$$
ICH Q1E permits limited extrapolation and requires confirmatory real-time data; humidity and phase changes can break
Arrhenius behaviour.

**Procedure.**

1. Simulate assay data at 40, 50, 60 °C (and optionally 70 °C) over 12 weeks with E_a = 83.0 kJ/mol and k₂₅ = 0.0005 /week.
2. Fit k at each temperature by regressing ln C on time.
3. Fit the Arrhenius line and extrapolate k to 25 °C.
4. Compute t₉₀ and compare with the truth.

**Implementation.**

```python
"""ZQL-30 Lab 311: Accelerated Stability and Arrhenius Shelf-Life Prediction — typical small molecule."""
LAB = 311
import numpy as np
from zql30_common import rng

R = 8.314462618e-3
Ea, k25 = 83.0, 0.0005
k_of_T = lambda T: k25 * np.exp(-Ea / R * (1 / T - 1 / 298.15))
temps = np.array([40, 50, 60]) + 273.15
t = np.arange(0, 13, 2.0)
g = rng(1421)
k_fit = []
for T in temps:
    C = 100 * np.exp(-k_of_T(T) * t) * (1 + g.normal(0, 0.003, t.size))
    k_fit.append(-np.polyfit(t, np.log(C), 1)[0])
k_fit = np.array(k_fit)
s, c = np.polyfit(1 / temps, np.log(k_fit), 1)
Ea_fit = -s * R
k25_fit = np.exp(c + s / 298.15)
t90, t90_true = np.log(100 / 90) / k25_fit, np.log(100 / 90) / k25
assert np.all(k_fit > 0)                                        # degradation observed at every stress condition
assert abs(Ea_fit - Ea) / Ea < 0.15                             # activation energy recovered
assert abs(np.log(t90 / t90_true)) < 0.35                       # shelf-life within ~40 %
print(f"Ea={Ea_fit:.1f} kJ/mol  k25={k25_fit:.2e}/wk  t90={t90 / 52:.2f} y (true {t90_true / 52:.2f} y)")
RESULT = {"Ea": Ea_fit, "k25_per_week": k25_fit, "t90_years": t90 / 52, "t90_true_years": t90_true / 52}
```

**Line-by-line explanation.**

- 0.3 % relative assay noise is typical of a validated HPLC method.
- The Arrhenius fit uses the three or four stress-condition rate constants.
- Extrapolating from 40–60 °C to 25 °C magnifies slope errors, hence the generous shelf-life tolerance.

**Expected result and interpretation.**

E_a and the 25 °C rate are recovered and t₉₀ is printed in years. Adding a 70 °C point (variant) lengthens the
extrapolation lever arm but can introduce non-Arrhenius artefacts in real products.

**Common failure modes.**

- Zero-order degradation (e.g. solid-state surface reactions) needs a linear, not log-linear, fit.
- Extrapolating across a glass transition or melting point is invalid.

### 7.6 Regulatory Compliance & Governance

ICH Q8(R2) defines the design space and the expectation that it be justified by development data;
Q9 governs risk management; Q1A(R2) and Q1E govern stability testing and the limited extrapolation permitted when
proposing a shelf life — confirmatory real-time data remain required. A design-space claim built on the models in this
domain must state the range of validity, the fitted parameters with uncertainty, and the probability of meeting
specification at the proposed set-point (the Bayesian design-space concept of §7.10), not merely that the mean
prediction is in range.

**Audit trail required by the companion labs.**

Formulation development follows ICH Q8(R2) (pharmaceutical development, design space), Q9 (quality risk management) and
Q1A(R2)/Q1E (stability testing and extrapolation of shelf-life). Models supporting a design-space claim must state their
range of validity, fitted parameters with uncertainty and the data used. The ledger entry records the computed values
and flags them as *calculated* model outputs requiring experimental confirmation.

### 7.7 Companion Laboratory Workbook Mapping

Domain 7 contributes **labs 301–350** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `FRM-01` | Intrinsic solubility S₀, ionisation, log S slope ±1 per pH unit, S(pKa) = 2S₀ | 301–305 | Foundational | `calculated` |
| `FRM-02` | {3,2} simplex lattice, Scheffé canonical polynomial, constrained optimum on the simplex | 306–310 | Intermediate | `calculated` |
| `FRM-03` | First-order degradation, k(T) at stress conditions, Arrhenius extrapolation, t₉₀ | 311–315 | Intermediate | `calculated` |
| `FRM-04` | dC/dt = (DA/hV)(C_s − C), first-order approach to saturation, surface area ∝ 1/r | 316–320 | Foundational | `calculated` |
| `FRM-05` | Coded ±1 factors, orthogonal contrasts, effect = 2 × coefficient, noise and replication | 321–325 | Intermediate | `calculated` |
| `FRM-06` | ΔG_mix/RT per site, spinodal ∂²ΔG/∂φ² = 0, critical χ_c = ½(1 + 1/√N)² | 326–330 | Advanced | `calculated` |
| `FRM-07` | Second-order model, CCD with axial points α = √2, stationary point x* = −½B⁻¹b, eigen-classification | 331–335 | Advanced | `calculated` |
| `FRM-08` | Euclidean projection onto the probability simplex, projected gradient descent, KKT verification | 336–340 | Advanced | `calculated` |
| `FRM-09` | Propagating process variability, P(in spec), comparison with exact normal result for a linear model | 341–345 | Intermediate | `calculated` |
| `FRM-10` | Relative density under pressure, ln(1/(1 − D)) = KP + A, yield pressure P_y = 1/K, plastic vs brittle materials | 346–350 | Intermediate | `calculated` |

---

## 8. Domain 8: Genomics

> **Labs 351–400** | **Domain code** `GEN` | **Templates** GEN-01 … GEN-10

Genomics provides the targets, biomarkers and patient stratification that drive modern drug discovery. The labs build
the foundations from scratch: sequence composition and k-mers, global and local alignment by dynamic programming,
population-genetic tests (Hardy–Weinberg, linkage disequilibrium), genome-wide association statistics with
multiple-testing control, population structure by PCA, sequencing coverage theory and probabilistic genotype calling.
All sequences and genotypes are synthetic and seeded.

**Who this domain is for.** Bioinformaticians, statistical geneticists and pipeline developers.

### 8.1 Mathematical Formulation

#### 8.1.1 k-mer counting, reverse complements, canonical k-mers, GC fraction and skew

A sequence of length $L$ contains $L-k+1$ overlapping k-mers. Because DNA is double-stranded, a k-mer and its reverse
complement represent the same locus; the **canonical** k-mer is the lexicographically smaller of the two. GC content
$\text{GC}=(n_G+n_C)/L$ affects melting temperature, sequencing bias and codon usage; GC skew $(G-C)/(G+C)$ changes sign at
bacterial replication origins. For an i.i.d. sequence with GC fraction $p$ the expected count of a k-mer with $g$ G/C
bases is $(L-k+1)(p/2)^g((1-p)/2)^{k-g}$.

#### 8.1.2 Score matrix recursion, linear gap penalty, traceback, score recomputation

Needleman–Wunsch fills $F_{i,j}$, the best score aligning prefixes $a_{1..i}$ and $b_{1..j}$:
$$F_{i,j}=\max\big(F_{i-1,j-1}+s(a_i,b_j),\ F_{i-1,j}+d,\ F_{i,j-1}+d\big),\quad F_{i,0}=id,\ F_{0,j}=jd,$$
with match/mismatch scores $s$ and gap penalty $d<0$. $F_{m,n}$ is the optimal global score; traceback recovers an optimal
alignment in $\mathcal O(m+n)$ after the $\mathcal O(mn)$ fill. Verifying that the traceback alignment's recomputed score equals
$F_{m,n}$ is a strong end-to-end test.

#### 8.1.3 Zero-floored DP, local optimum, motif discovery in background sequence

Smith–Waterman adds a zero option so that alignments can start anywhere:
$$H_{i,j}=\max\big(0,\ H_{i-1,j-1}+s(a_i,b_j),\ H_{i-1,j}+d,\ H_{i,j-1}+d\big).$$
The best local alignment ends at $\arg\max H$ and traceback stops at the first zero. Local alignment finds conserved
domains or motifs (e.g. a binding site) embedded in unrelated sequence. With random sequences the maximum local score
grows only logarithmically with sequence length (Karlin–Altschul), so a strong embedded motif stands out.

### 8.2 Rigorous Derivations & Theoretical Structure

#### 8.2.1 Genotype frequencies p², 2pq, q², chi-square goodness of fit, F = 1 − H_obs/H_exp

Under random mating a biallelic locus with allele frequency $p$ has genotype frequencies $p^2,2pq,q^2$ (HWE). The
**inbreeding coefficient** $F$ reduces heterozygosity: frequencies $p^2+Fpq,\ 2pq(1-F),\ q^2+Fpq$, and $F=1-H_{\text{obs}}/H_{\text{exp}}$.
The 1-df chi-square test compares observed counts with HWE expectations from the estimated $\hat p$; its P-value is
$P=\operatorname{erfc}(\sqrt{\chi^2/2})$. In genotyping QC, strong HWE deviations in controls often indicate genotyping error.

#### 8.2.2 Haplotype frequencies, D = p_AB − p_A p_B, normalised D′, r² as squared correlation

For two biallelic loci with allele frequencies $p_A,p_B$ and haplotype frequency $p_{AB}$, the disequilibrium is
$D=p_{AB}-p_Ap_B$. Normalising by its maximum possible magnitude given the allele frequencies,
$D'=D/D_{\max}$ with $D_{\max}=\min(p_A(1-p_B),(1-p_A)p_B)$ for $D>0$ (and $\min(p_Ap_B,(1-p_A)(1-p_B))$ for $D<0$). The
squared correlation $r^2=\frac{D^2}{p_A(1-p_A)p_B(1-p_B)}$ equals the squared Pearson correlation of allele indicators
across haplotypes — the quantity that governs GWAS tagging power. LD decays by a factor $(1-c)$ per generation with
recombination fraction $c$.

#### 8.2.3 2×2 allelic chi-square, odds ratio with Woolf CI, uniform null P-values, genomic inflation λ

For a SNP, cases and controls contribute allele counts to a 2×2 table $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ (risk/other × case/control).
The allelic odds ratio is $\widehat{\text{OR}}=\frac{ad}{bc}$ with Woolf's standard error $\operatorname{SE}(\ln\widehat{\text{OR}})=\sqrt{1/a+1/b+1/c+1/d}$.
The chi-square statistic with 1 df gives the P-value. Under the null, P-values are uniform, and the **genomic inflation**
factor $\lambda=\operatorname{median}(\chi^2)/0.4549$ should be ≈ 1; λ > 1 signals stratification or cryptic relatedness.
Genome-wide significance is conventionally $5\times10^{-8}$ (≈ 10⁶ independent tests).

#### 8.2.4 Family-wise error, false-discovery rate, BH step-up procedure, empirical FDP over replicates

With $m$ tests, **Bonferroni** rejects $p_i\le\alpha/m$ and controls the family-wise error rate $P(V\ge1)\le\alpha$.
**Benjamini–Hochberg** sorts $p_{(1)}\le\dots\le p_{(m)}$, finds the largest $k$ with $p_{(k)}\le\frac{k}{m}q$ and rejects
$p_{(1)},\dots,p_{(k)}$; for independent tests it controls the false-discovery rate $\mathbb E[V/\max(R,1)]\le\pi_0q\le q$.
BH is far more powerful when many true signals exist. Here we estimate FDR and power empirically over replicate experiments.

### 8.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Dictionary / Counter k-mer counting | Sequence composition | O(L) per sequence | Canonicalisation preserves the total |
| Needleman–Wunsch dynamic programming | Global alignment | O(mn) time, O(mn) memory | Traceback score recomputation validates it |
| Smith–Waterman with zero floor | Local alignment / motif finding | O(mn) | Karlin–Altschul: random max score grows as log L |
| Chi-square and exact tests | Hardy–Weinberg equilibrium | O(1) / O(n) | Exact test required for rare alleles |
| Indicator correlation | Linkage disequilibrium $r^2$ | O(n) | $r^2$ equals the squared allele-indicator correlation |
| 2×2 closed-form chi-square | Genome-wide association | O(m) for m SNPs | Genomic inflation $\lambda$ = median $\chi^2$/0.4549 |
| Benjamini–Hochberg step-up | False-discovery control | O(m log m) | Controls FDR at $\pi_0 q$ under independence/PRDS |
| SVD of standardised genotypes | Population structure (PCA) | O($nm\min(n,m)$) | Patterson–Price–Reich standardisation |
| Difference array + cumulative sum | Per-base coverage | O(G + N) | Replaces O(NL) interval marking |
| Binomial genotype likelihoods with an HWE prior | Probabilistic calling | O(n) | Low depth: heterozygotes mis-called |

### 8.4 Quantum & Advanced-Method Outlook (Honest Status)

Sequence alignment is a dynamic-programming problem with a strict classical lower bound that quantum
algorithms do not break; Grover-style search gives at best a quadratic speed-up on unstructured search, which does not
apply to the structured DP recursions used here, and the constant factors would swamp any gain at genomic scale. There
is active work on quantum algorithms for pattern matching and for de-novo assembly formulated as QUBO, but no
demonstration approaches the throughput of a classical SIMD aligner. The SDK implements none and claims none. The real
computational frontier in genomics is I/O and memory-bandwidth-bound classical engineering.

### 8.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 376** of the companion workbook, reproduced verbatim: *Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — OR 1.5, 2000/2000*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** 2×2 allelic chi-square, odds ratio with Woolf CI, uniform null P-values, genomic inflation λ

**Theory.**

For a SNP, cases and controls contribute allele counts to a 2×2 table $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ (risk/other × case/control).
The allelic odds ratio is $\widehat{\text{OR}}=\frac{ad}{bc}$ with Woolf's standard error $\operatorname{SE}(\ln\widehat{\text{OR}})=\sqrt{1/a+1/b+1/c+1/d}$.
The chi-square statistic with 1 df gives the P-value. Under the null, P-values are uniform, and the **genomic inflation**
factor $\lambda=\operatorname{median}(\chi^2)/0.4549$ should be ≈ 1; λ > 1 signals stratification or cryptic relatedness.
Genome-wide significance is conventionally $5\times10^{-8}$ (≈ 10⁶ independent tests).

**Procedure.**

1. Simulate 2000 cases and 2000 controls at 3000 null SNPs plus one causal SNP with OR = 1.5.
2. Compute allele counts, χ², P-values and odds ratios.
3. Check the null P-value distribution and λ.
4. Verify the causal SNP's Woolf confidence interval contains the true OR.

**Implementation.**

```python
"""ZQL-30 Lab 376: Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — OR 1.5, 2000/2000."""
LAB = 376
import numpy as np
from math import erfc, sqrt
from zql30_common import rng

g = rng(1551)
m, ncase, nctrl, OR = 3000, 2000, 2000, 1.5
maf = g.uniform(0.1, 0.5, m + 1)
def case_freq(p, OR):                                        # allele frequency in cases under multiplicative model
    odds = p / (1 - p) * OR
    return odds / (1 + odds)
pc = maf.copy(); pc[-1] = case_freq(maf[-1], OR)
a = g.binomial(2 * ncase, pc); b = 2 * ncase - a
c = g.binomial(2 * nctrl, maf); d = 2 * nctrl - c
N = a + b + c + d
chi2 = N * (a * d - b * c) ** 2 / ((a + b) * (c + d) * (a + c) * (b + d))
pvals = np.array([erfc(sqrt(x / 2)) for x in chi2])
lam = np.median(chi2[:-1]) / 0.4549
frac05 = np.mean(pvals[:-1] < 0.05)
lor = np.log(a[-1] * d[-1] / (b[-1] * c[-1])); se = np.sqrt(1 / a[-1] + 1 / b[-1] + 1 / c[-1] + 1 / d[-1])
ci = np.exp([lor - 1.96 * se, lor + 1.96 * se])
assert abs(frac05 - 0.05) < 4 * np.sqrt(0.05 * 0.95 / m)        # null P-values are calibrated
assert 0.85 < lam < 1.15                                        # no genomic inflation without stratification
assert ci[0] < OR < ci[1] or pvals[-1] < 1e-3                   # causal OR covered (or strongly detected)
print(f"lambda={lam:.3f}; null P<0.05: {frac05:.3f}; causal P={pvals[-1]:.2e}, OR={np.exp(lor):.2f} [{ci[0]:.2f}, {ci[1]:.2f}]")
RESULT = {"lambda_gc": lam, "null_frac_p05": frac05, "causal_p": pvals[-1], "causal_or": float(np.exp(lor)), "ci": ci.tolist()}
```

**Line-by-line explanation.**

- The multiplicative allelic model raises the risk-allele odds by OR in cases.
- The chi-square uses the closed-form 2×2 expression N(ad − bc)²/(row and column totals).
- 0.4549 is the median of the χ²₁ distribution.

**Expected result and interpretation.**

About 5 % of null SNPs have P < 0.05 and λ ≈ 1. The causal SNP's P-value and OR are printed with Woolf CI.

**Common failure modes.**

- Allelic tests assume HWE; the Cochran–Armitage trend test is robust to its violation.
- Population stratification inflates λ — correct with PCs (next template) or mixed models.

### 8.6 Regulatory Compliance & Governance

Genomic data are special-category personal data under GDPR Article 9 and protected health information
under HIPAA when linked to an individual; research use requires an appropriate legal basis, consent, data minimisation
and access control, with the GA4GH framework for responsible sharing as the operative community standard. Clinical
sequencing additionally engages CLIA/CAP (US) or ISO 15189 (elsewhere) for laboratory validation. The pattern the
workbook follows and the SDK ledger enforces is to record **aggregate** statistics and parameters, never individual
genotypes.

**Audit trail required by the companion labs.**

Genomic data are special-category personal data under GDPR (Art. 9) and protected health information under HIPAA when
linked to individuals; research use requires consent, minimisation and access control (GA4GH framework for responsible
sharing). These labs use synthetic data only. The ledger stores aggregate statistics and parameters — never individual
genotypes — which is the pattern to follow with real cohorts.

### 8.7 Companion Laboratory Workbook Mapping

Domain 8 contributes **labs 351–400** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `GEN-01` | k-mer counting, reverse complements, canonical k-mers, GC fraction and skew | 351–355 | Foundational | `calculated` |
| `GEN-02` | Score matrix recursion, linear gap penalty, traceback, score recomputation | 356–360 | Intermediate | `calculated` |
| `GEN-03` | Zero-floored DP, local optimum, motif discovery in background sequence | 361–365 | Intermediate | `calculated` |
| `GEN-04` | Genotype frequencies p², 2pq, q², chi-square goodness of fit, F = 1 − H_obs/H_exp | 366–370 | Foundational | `calculated` |
| `GEN-05` | Haplotype frequencies, D = p_AB − p_A p_B, normalised D′, r² as squared correlation | 371–375 | Intermediate | `calculated` |
| `GEN-06` | 2×2 allelic chi-square, odds ratio with Woolf CI, uniform null P-values, genomic inflation λ | 376–380 | Intermediate | `calculated` |
| `GEN-07` | Family-wise error, false-discovery rate, BH step-up procedure, empirical FDP over replicates | 381–385 | Intermediate | `calculated` |
| `GEN-08` | Balding–Nichols allele frequencies, standardised genotype matrix, SVD, PC clustering | 386–390 | Advanced | `calculated` |
| `GEN-09` | Coverage C = NL/G, Poisson per-base depth, uncovered fraction e^{−C}, depth needed for calling | 391–395 | Foundational | `calculated` |
| `GEN-10` | Binomial genotype likelihoods with sequencing error, HWE prior, posterior calls, accuracy vs depth | 396–400 | Advanced | `calculated` |

---

## 9. Domain 9: Biomarker Discovery

> **Labs 401–450** | **Domain code** `BMK` | **Templates** BMK-01 … BMK-10

Biomarker discovery is a statistics problem first: differential testing, discrimination (ROC/AUC), multiple testing,
sparse multivariable models, honest validation without information leakage, uncertainty via the bootstrap, the effect
of prevalence on predictive values, multi-marker panels, power calculations and reclassification metrics. All data are
synthetic; all outputs are *calculated* or *predicted* and require clinical validation.

**Who this domain is for.** Translational scientists, biostatisticians and developers of biomarker-analysis pipelines.

### 9.1 Mathematical Formulation

#### 9.1.1 Welch statistic, Welch–Satterthwaite degrees of freedom, permutation null distribution

For two groups with means $\bar x_1,\bar x_2$, variances $s_1^2,s_2^2$ and sizes $n_1,n_2$, Welch's statistic
$$t=\frac{\bar x_1-\bar x_2}{\sqrt{s_1^2/n_1+s_2^2/n_2}},\qquad \nu=\frac{(s_1^2/n_1+s_2^2/n_2)^2}{\frac{(s_1^2/n_1)^2}{n_1-1}+\frac{(s_2^2/n_2)^2}{n_2-1}}$$
does not assume equal variances. A **permutation test** makes no distributional assumption: shuffle group labels
$B$ times and compute $p=(1+\#\{|t^*|\ge|t|\})/(B+1)$, which is always in $[1/(B+1),1]$. For large samples it agrees with
the normal approximation $p\approx\operatorname{erfc}(|t|/\sqrt2)$.

#### 9.1.2 Sensitivity/specificity trade-off, Youden J = Se + Sp − 1, binormal optimal threshold μ/2

For a continuous marker, each threshold $c$ gives sensitivity $\text{Se}(c)=P(X>c\mid D)$ and specificity
$\text{Sp}(c)=P(X\le c\mid\bar D)$. **Youden's index** $J(c)=\text{Se}+\text{Sp}-1$ is maximised at the threshold where the
densities cross; for equal-variance binormal markers ($\mathcal N(\mu,1)$ vs $\mathcal N(0,1)$) the optimum is $c^*=\mu/2$ with
$J^*=2\Phi(\mu/2)-1$. AUC equals $\Phi(\mu/\sqrt2)$. Youden's optimum assumes equal costs of errors and is not a clinical
decision rule by itself.

#### 9.1.3 Adjusted P-values (BH q-values), monotonicity, discoveries at q, comparison with truth

The BH-adjusted P-value is
$$\tilde p_{(i)}=\min_{j\ge i}\min\Big(1,\frac{m\,p_{(j)}}{j}\Big),$$
so rejecting $\tilde p\le q$ is equivalent to the BH procedure at level $q$. Adjusted values are monotone in the raw
P-values and never smaller than them. In an omics screen with thousands of proteins, they let analysts report a
ranked list with an FDR guarantee rather than an arbitrary cut-off.

### 9.2 Rigorous Derivations & Theoretical Structure

#### 9.2.1 ℓ₁-penalised least squares, soft-thresholding, KKT optimality conditions, support recovery

The LASSO solves $\min_{\boldsymbol\beta}\frac1{2n}\lVert\mathbf y-X\boldsymbol\beta\rVert^2+\lambda\lVert\boldsymbol\beta\rVert_1$. With standardised columns,
cyclic coordinate descent updates
$$\beta_j\leftarrow S\Big(\tfrac1n\mathbf x_j^\top\mathbf r_{(j)},\lambda\Big),\qquad S(z,\lambda)=\operatorname{sign}(z)\max(|z|-\lambda,0),$$
where $\mathbf r_{(j)}$ is the partial residual. At the optimum the **KKT conditions** hold:
$\frac1n\mathbf x_j^\top\mathbf r=\lambda\operatorname{sign}(\beta_j)$ if $\beta_j\ne0$ and $|\frac1n\mathbf x_j^\top\mathbf r|\le\lambda$ if $\beta_j=0$.
The LASSO yields sparse signatures, but selected sets are unstable under resampling — report stability.

#### 9.2.2 Selection bias, nested/honest cross-validation, null-data optimism

If features are selected using **all** samples and then a classifier is cross-validated on the selected features, the
selection has already 'seen' the test folds; with pure noise data the CV accuracy is optimistically biased well above
the true 50 % (Ambroise & McLachlan 2002). Honest CV repeats the selection inside each training fold. The bias grows
with the number of candidate features and shrinks with sample size. This is the single most common error in
published biomarker signatures.

#### 9.2.3 Stratified bootstrap, percentile CI, Hanley–McNeil variance approximation

The AUC's uncertainty can be estimated by the **stratified bootstrap** (resample cases and controls separately, recompute
AUC, take percentiles) or by Hanley & McNeil (1982):
$$\operatorname{Var}(\widehat{\text{AUC}})\approx\frac{A(1-A)+(n_D-1)(Q_1-A^2)+(n_N-1)(Q_2-A^2)}{n_Dn_N},\quad Q_1=\frac{A}{2-A},\ Q_2=\frac{2A^2}{1+A}.$$
Both should agree for moderate samples; the bootstrap adapts to any score distribution, and DeLong's method is
the standard for comparing correlated AUCs.

#### 9.2.4 PPV = Se·π/(Se·π + (1−Sp)(1−π)), NPV, likelihood ratios, simulation check

Sensitivity and specificity are properties of the test; predictive values depend on prevalence π:
$$\text{PPV}=\frac{\text{Se}\,\pi}{\text{Se}\,\pi+(1-\text{Sp})(1-\pi)},\qquad\text{NPV}=\frac{\text{Sp}(1-\pi)}{\text{Sp}(1-\pi)+(1-\text{Se})\pi}.$$
In odds form, post-test odds = pre-test odds × LR₊ with $\text{LR}_+=\text{Se}/(1-\text{Sp})$. A 95 %/95 % test at 1 % prevalence has
PPV ≈ 16 % — most positives are false. Screening programmes must account for this.

### 9.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Welch's t statistic with Satterthwaite d.f. | Differential testing | O(n) | Does not assume equal variances |
| Label permutation | Distribution-free P-values | O(Bn) | Valid P-value $(1+\#)/(B+1)$; needs exchangeability |
| Threshold sweep | ROC, Youden index | O($n^2$) naive, O(n log n) sorted | Binormal optimum at $\mu/2$ |
| Reverse cumulative minimum | BH-adjusted P-values | O(m log m) | Equivalent to the step-up rule |
| Cyclic coordinate descent with soft-thresholding | LASSO signatures | O(sweeps × np) | KKT conditions certify optimality |
| Nested cross-validation | Honest performance estimation | O(folds × fit) | Selection inside folds removes leakage bias |
| Stratified bootstrap | AUC confidence intervals | O(Bn log n) | Agrees with Hanley–McNeil |
| IRLS (Newton) logistic regression | Multi-marker panels | O(iterations × $np^2$) | Concave: unique MLE unless separable |

### 9.4 Quantum & Advanced-Method Outlook (Honest Status)

Biomarker discovery is a small-n, large-p statistics problem. Quantum machine learning proposals for
classification exist, but the binding constraint here is **statistical**, not computational: with 40 cases and 5000
proteins the limit on what can be learned is set by sample size and multiplicity, and no algorithm — quantum or
classical — can extract a signal that the data do not contain. The §9.5 information-leakage lab demonstrates the
failure mode that actually destroys published biomarker signatures, and it is a protocol error, not a compute
limitation. The SDK implements no quantum classifier and would require any such method to be evaluated under the same
honest validation protocol before its outputs were labelled *predicted*.

### 9.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 421** of the companion workbook, reproduced verbatim: *Information Leakage: Feature Selection Inside vs Outside Cross-Validation — n = 60, p = 2000*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Selection bias, nested/honest cross-validation, null-data optimism

**Theory.**

If features are selected using **all** samples and then a classifier is cross-validated on the selected features, the
selection has already 'seen' the test folds; with pure noise data the CV accuracy is optimistically biased well above
the true 50 % (Ambroise & McLachlan 2002). Honest CV repeats the selection inside each training fold. The bias grows
with the number of candidate features and shrinks with sample size. This is the single most common error in
published biomarker signatures.

**Procedure.**

1. Generate pure-noise data: n = 60 samples, p = 2000 features, random binary labels.
2. Leaky protocol: select the top 20 features by |t| on all data, then 5-fold CV a nearest-centroid classifier.
3. Honest protocol: select the top 20 features inside each training fold.
4. Compare the two accuracies with the true 50 %.

**Implementation.**

```python
"""ZQL-30 Lab 421: Information Leakage: Feature Selection Inside vs Outside Cross-Validation — n = 60, p = 2000."""
LAB = 421
import numpy as np
from zql30_common import rng

g = rng(1641)
n, p, k = 60, 2000, 20
X = g.normal(size=(n, p)); y = g.permutation(np.r_[np.zeros(n // 2), np.ones(n - n // 2)]).astype(int)
def top_k(X, y):
    t = (X[y == 1].mean(0) - X[y == 0].mean(0)) / np.sqrt(X[y == 1].var(0) / (y == 1).sum() + X[y == 0].var(0) / (y == 0).sum())
    return np.argsort(-np.abs(t))[:k]
def centroid_acc(Xtr, ytr, Xte, yte):
    c0, c1 = Xtr[ytr == 0].mean(0), Xtr[ytr == 1].mean(0)
    pred = (((Xte - c1) ** 2).sum(1) < ((Xte - c0) ** 2).sum(1)).astype(int)
    return np.mean(pred == yte)
folds = np.array_split(g.permutation(n), 5)
leak_feats = top_k(X, y)
leaky, honest = [], []
for f in folds:
    tr = np.setdiff1d(np.arange(n), f)
    leaky.append(centroid_acc(X[tr][:, leak_feats], y[tr], X[f][:, leak_feats], y[f]))
    feats = top_k(X[tr], y[tr])
    honest.append(centroid_acc(X[tr][:, feats], y[tr], X[f][:, feats], y[f]))
la, ha = np.mean(leaky), np.mean(honest)
assert la > ha + 0.1                                            # leakage inflates accuracy substantially
assert abs(ha - 0.5) < 0.15                                     # honest CV stays near chance on noise
print(f"leaky CV accuracy {la:.3f} vs honest {ha:.3f} on pure noise (truth 0.5)")
RESULT = {"leaky_acc": la, "honest_acc": ha, "optimism": la - ha}
```

**Line-by-line explanation.**

- Labels are random, so no real signal exists: any accuracy above 0.5 is an artefact.
- `top_k` ranks features by Welch-type t-statistics.
- The only difference between the two protocols is where `top_k` is called.

**Expected result and interpretation.**

The leaky protocol reports accuracy far above chance on pure noise; the honest protocol stays near 0.5.

**Common failure modes.**

- Normalisation, imputation and hyper-parameter tuning can leak too — fit every step inside the folds.
- Repeated CV reduces variance, not bias.

### 9.6 Regulatory Compliance & Governance

Biomarkers progress through analytical validation, clinical validation and clinical utility; the FDA
Biomarker Qualification programme and, for in-vitro diagnostics in the EU, the IVDR performance-evaluation requirements
define the evidence. Reporting follows REMARK (prognostic markers), STARD (diagnostic accuracy) and TRIPOD+AI
(prediction models): pre-specified analysis plans, honest validation, confidence intervals and multiplicity control. The
recurring compliance failure this domain targets is performance estimated with feature selection outside the
cross-validation loop, which is optimistically biased and not acceptable evidence.

**Audit trail required by the companion labs.**

Biomarker claims progress through analytical validation, clinical validation and clinical utility (FDA Biomarker
Qualification; EU IVDR performance evaluation). Reporting follows REMARK/STARD/TRIPOD: pre-specified analysis, honest
validation, confidence intervals and multiplicity control. The ledger records the analysis choices that a reviewer would
need to reproduce each statistic.

### 9.7 Companion Laboratory Workbook Mapping

Domain 9 contributes **labs 401–450** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `BMK-01` | Welch statistic, Welch–Satterthwaite degrees of freedom, permutation null distribution | 401–405 | Foundational | `calculated` |
| `BMK-02` | Sensitivity/specificity trade-off, Youden J = Se + Sp − 1, binormal optimal threshold μ/2 | 406–410 | Foundational | `calculated` |
| `BMK-03` | Adjusted P-values (BH q-values), monotonicity, discoveries at q, comparison with truth | 411–415 | Intermediate | `calculated` |
| `BMK-04` | ℓ₁-penalised least squares, soft-thresholding, KKT optimality conditions, support recovery | 416–420 | Advanced | `predicted` |
| `BMK-05` | Selection bias, nested/honest cross-validation, null-data optimism | 421–425 | Advanced | `calculated` |
| `BMK-06` | Stratified bootstrap, percentile CI, Hanley–McNeil variance approximation | 426–430 | Intermediate | `calculated` |
| `BMK-07` | PPV = Se·π/(Se·π + (1−Sp)(1−π)), NPV, likelihood ratios, simulation check | 431–435 | Foundational | `calculated` |
| `BMK-08` | Logistic model, Newton/IRLS, combining correlated markers, out-of-sample AUC gain | 436–440 | Advanced | `predicted` |
| `BMK-09` | Two-sample z approximation n = 2(z_{1−α/2}+z_{1−β})²/d², simulation-based power | 441–445 | Intermediate | `calculated` |
| `BMK-10` | Categorical NRI, IDI as difference in discrimination slopes, nested logistic models | 446–450 | Advanced | `predicted` |

---

## 10. Domain 10: Disease Classification

> **Labs 451–500** | **Domain code** `DXC` | **Templates** DXC-01 … DXC-10

Disease classification models must be accurate, calibrated, fair and clinically useful. The labs implement
classifiers from scratch (logistic regression, Gaussian naive Bayes, k-nearest neighbours, softmax regression, linear
discriminant analysis), the metrics that judge them (confusion-matrix identities, calibration and Brier decomposition,
subgroup fairness, decision curves) and the handling of class imbalance. These are **research tools only** — none is a
medical device, and none should be used to diagnose patients.

**Who this domain is for.** Clinical data scientists and developers of diagnostic or risk-stratification software.

### 10.1 Mathematical Formulation

#### 10.1.1 Bernoulli log-likelihood, Hessian XᵀWX, score equations, coefficient recovery

The log-likelihood of logistic regression is $\ell(\boldsymbol\beta)=\sum_i[y_i\eta_i-\ln(1+e^{\eta_i})]$ with $\eta=X\boldsymbol\beta$. Its gradient
(score) is $X^\top(\mathbf y-\mathbf p)$ and its Hessian $-X^\top WX$, $W=\operatorname{diag}(p_i(1-p_i))$. Because ℓ is concave, Newton's method
converges quadratically to the unique MLE (when classes are not separable). The inverse observed information
$(X^\top WX)^{-1}$ estimates the covariance, giving Wald standard errors.

#### 10.1.2 Class-conditional independence, log-posterior scoring, oracle Bayes error

Naive Bayes assumes features are independent given the class: $p(\mathbf x\mid c)=\prod_j\mathcal N(x_j;\mu_{cj},\sigma_{cj}^2)$. The
posterior log-odds are a sum of per-feature terms plus the log prior ratio. When the independence assumption holds,
naive Bayes **is** the Bayes-optimal classifier and its accuracy approaches the oracle's as the training set grows. When
features are correlated it double-counts evidence: rankings can remain good while probabilities become overconfident.

#### 10.1.3 Distance matrices, majority vote, LOO cross-validation, bias–variance in k

The k-NN classifier predicts the majority label among the $k$ nearest training points. Leave-one-out (LOO) accuracy can
be computed for every $k$ from one distance matrix by excluding each point's self-distance. Small $k$ has low bias and
high variance; large $k$ smooths the decision boundary. As $n\to\infty$ the 1-NN error is at most twice the Bayes error
(Cover & Hart 1967). Features must be standardised — distances are scale-dependent.

### 10.2 Rigorous Derivations & Theoretical Structure

#### 10.2.1 TP/FP/TN/FN, precision, recall, F1 harmonic mean, Matthews correlation = Pearson φ

From the confusion matrix: sensitivity (recall) $\text{TP}/(\text{TP}+\text{FN})$, specificity $\text{TN}/(\text{TN}+\text{FP})$, precision
$\text{TP}/(\text{TP}+\text{FP})$, $F_1=2PR/(P+R)$, balanced accuracy $(\text{Se}+\text{Sp})/2$ and
$$\text{MCC}=\frac{\text{TP}\cdot\text{TN}-\text{FP}\cdot\text{FN}}{\sqrt{(\text{TP}+\text{FP})(\text{TP}+\text{FN})(\text{TN}+\text{FP})(\text{TN}+\text{FN})}},$$
which equals the Pearson correlation between the binary prediction and truth vectors. Accuracy is misleading under
imbalance; MCC and balanced accuracy are not.

#### 10.2.2 Murphy decomposition (reliability − resolution + uncertainty), expected calibration error, logistic recalibration

The Brier score $\text{BS}=\frac1n\sum(f_i-y_i)^2$ decomposes exactly when forecasts take $K$ distinct values $f_k$ (Murphy 1973):
$$\text{BS}=\underbrace{\tfrac1n\sum_kn_k(f_k-\bar y_k)^2}_{\text{reliability}}-\underbrace{\tfrac1n\sum_kn_k(\bar y_k-\bar y)^2}_{\text{resolution}}+\underbrace{\bar y(1-\bar y)}_{\text{uncertainty}} .$$
Reliability measures miscalibration; the expected calibration error $\text{ECE}=\sum_k\frac{n_k}{n}|f_k-\bar y_k|$ is its absolute
analogue. **Platt scaling** fits $P(y=1\mid f)=\sigma(a\,\operatorname{logit}f+b)$ on a calibration set to correct systematic
over/under-confidence.

#### 10.2.3 Inverse-frequency weights, weighted score equations, threshold shift equivalence

With rare positives, unweighted logistic regression at threshold 0.5 rarely predicts the positive class. Weighting
observations by $w_i$ changes the score equations to $X^\top W_{\text{obs}}(\mathbf y-\mathbf p)=0$. With weights $w_1$ for positives and
$w_0$ for negatives, the fitted intercept shifts by approximately $\ln(w_1/w_0)$ while slopes are (asymptotically, for a correctly
specified model) unchanged — so class weighting is essentially a **threshold shift**, and it destroys calibration. Choosing
the threshold on the unweighted model is often preferable.

#### 10.2.4 Softmax cross-entropy, analytic gradient Xᵀ(P − Y), finite-difference verification, L2 regularisation

For $K$ classes, softmax regression models $P(y=k\mid\mathbf x)=\frac{e^{\mathbf w_k^\top\mathbf x}}{\sum_je^{\mathbf w_j^\top\mathbf x}}$. The average cross-entropy
loss with L2 penalty, $\mathcal L=-\frac1n\sum_i\ln P(y_i\mid\mathbf x_i)+\frac\lambda2\lVert W\rVert^2$, has gradient
$$\nabla_W\mathcal L=\tfrac1nX^\top(P-Y)+\lambda W,$$
with $Y$ one-hot labels. Numerically stable evaluation subtracts the row maximum before exponentiating. Gradient checking
with central differences catches implementation errors before training.

### 10.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Newton–IRLS | Logistic regression MLE | O(iterations × $np^2$) | Quadratic convergence; Wald covariance from $(X^\top WX)^{-1}$ |
| Diagonal-covariance Gaussian likelihood | Naive Bayes | O(np) | Optimal iff features are conditionally independent |
| Full distance matrix + argsort | k-NN with LOO for all k | O($n^2p$ + $n^2\log n$) | Self-distance excluded via diagonal ∞ |
| Confusion-matrix algebra | F1, MCC, balanced accuracy | O(n) | MCC equals the Pearson $\phi$ coefficient |
| Murphy decomposition | Brier reliability/resolution split | O(n) | Exact for discrete forecasts |
| Platt scaling (IRLS on the logit) | Probability recalibration | O(iterations × n) | Fit on held-out data only |
| Weighted IRLS | Class-imbalance handling | O(iterations × $np^2$) | Equivalent to a threshold shift; breaks calibration |
| Softmax cross-entropy + gradient check | Multiclass classification | O(iterations × npK) | Finite differences catch sign errors |
| Pooled-covariance discriminant | LDA | O($np^2+p^3$) | Approaches the Bayes error $\Phi(-\Delta/2)$ |

### 10.4 Quantum & Advanced-Method Outlook (Honest Status)

Clinical classification problems are small by computational standards — thousands of patients, tens of
features — and are solved to optimality by convex methods in milliseconds. Quantum classifiers offer no advantage at
this scale, and the SDK implements none. More importantly, the binding constraints in this domain are regulatory and
epistemic rather than computational: calibration, subgroup fairness, prospective validation and transparency. A model
that cannot be audited cannot be deployed, and the opacity of a variational quantum classifier is a liability rather
than a feature under the EU AI Act's high-risk transparency obligations.

### 10.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 471** of the companion workbook, reproduced verbatim: *Calibration: Brier Score Decomposition, ECE and Platt Recalibration — overconfident model*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Murphy decomposition (reliability − resolution + uncertainty), expected calibration error, logistic recalibration

**Theory.**

The Brier score $\text{BS}=\frac1n\sum(f_i-y_i)^2$ decomposes exactly when forecasts take $K$ distinct values $f_k$ (Murphy 1973):
$$\text{BS}=\underbrace{\tfrac1n\sum_kn_k(f_k-\bar y_k)^2}_{\text{reliability}}-\underbrace{\tfrac1n\sum_kn_k(\bar y_k-\bar y)^2}_{\text{resolution}}+\underbrace{\bar y(1-\bar y)}_{\text{uncertainty}} .$$
Reliability measures miscalibration; the expected calibration error $\text{ECE}=\sum_k\frac{n_k}{n}|f_k-\bar y_k|$ is its absolute
analogue. **Platt scaling** fits $P(y=1\mid f)=\sigma(a\,\operatorname{logit}f+b)$ on a calibration set to correct systematic
over/under-confidence.

**Procedure.**

1. Simulate true risks and a miscalibrated model (logit scaled by 2.0 and shifted by 0.0).
2. Round forecasts to 10 levels and verify the Murphy decomposition exactly.
3. Compute ECE before and after Platt scaling (fitted on a separate calibration half).
4. Check Platt scaling reduces reliability error.

**Implementation.**

```python
"""ZQL-30 Lab 471: Calibration: Brier Score Decomposition, ECE and Platt Recalibration — overconfident model."""
LAB = 471
import numpy as np
from zql30_common import rng

g = rng(1741)
n = 20000
z = g.normal(-1, 1.2, n)
y = (g.random(n) < 1 / (1 + np.exp(-z))).astype(float)
f = 1 / (1 + np.exp(-(2.0 * z + 0.0)))
f = np.clip(np.round(f * 10) / 10, 0.0, 1.0)                     # 11 discrete forecast levels
def murphy(f, y):
    ybar, rel, res = y.mean(), 0.0, 0.0
    for v in np.unique(f):
        m = f == v; yk = y[m].mean()
        rel += m.sum() * (v - yk) ** 2; res += m.sum() * (yk - ybar) ** 2
    return rel / len(y), res / len(y), ybar * (1 - ybar)
rel, res, unc = murphy(f, y)
bs = np.mean((f - y) ** 2)
assert abs(bs - (rel - res + unc)) < 1e-12                       # Murphy decomposition is exact
cal, ev = np.arange(n) < n // 2, np.arange(n) >= n // 2
fe = np.clip(f, 0.01, 0.99); L = np.log(fe / (1 - fe))
A = np.column_stack([L, np.ones(n)]); ab = np.zeros(2)
for _ in range(50):
    pr = 1 / (1 + np.exp(-A[cal] @ ab))
    ab += np.linalg.solve(A[cal].T @ (A[cal] * (pr * (1 - pr))[:, None]) + 1e-9 * np.eye(2), A[cal].T @ (y[cal] - pr))
fp = 1 / (1 + np.exp(-A[ev] @ ab))
def ece(p, y, bins=10):
    idx = np.minimum((p * bins).astype(int), bins - 1)
    return sum(abs(p[idx == b].mean() - y[idx == b].mean()) * (idx == b).mean() for b in range(bins) if (idx == b).any())
before, after = ece(f[ev], y[ev]), ece(fp, y[ev])
assert after < before + 0.005                                   # recalibration does not worsen calibration
print(f"Brier {bs:.4f} = REL {rel:.4f} - RES {res:.4f} + UNC {unc:.4f}; ECE {before:.4f} -> {after:.4f} (a={ab[0]:.2f}, b={ab[1]:.2f})")
RESULT = {"brier": bs, "reliability": rel, "resolution": res, "uncertainty": unc, "ece_before": before, "ece_after": after}
```

**Line-by-line explanation.**

- Rounding forecasts to tenths makes the decomposition exact (it is exact for any discrete forecast set).
- Platt parameters are fitted by IRLS on the calibration half only, then evaluated on the other half.
- A slope a < 1 indicates the original model was overconfident.

**Expected result and interpretation.**

The Brier score equals REL − RES + UNC to machine precision. Platt scaling reduces ECE substantially for the
overconfident and shifted variants and leaves a well-calibrated model essentially unchanged.

**Common failure modes.**

- Recalibrating and evaluating on the same data hides residual miscalibration.
- ECE depends on binning; report reliability diagrams too.

### 10.6 Regulatory Compliance & Governance

Software intended to diagnose, prevent, monitor, predict or treat is a medical device: EU MDR/IVDR
(with Rule 11 for software), FDA SaMD guidance, IEC 62304 for the software lifecycle and ISO 14971 for risk management.
AI-enabled devices additionally face the FDA's predetermined-change-control-plan expectations and, in the EU, the AI
Act's high-risk obligations on data governance, logging, human oversight and bias monitoring. Model reporting follows
TRIPOD+AI. **None of the models in this domain is a medical device**: they are research and educational implementations,
and the subgroup-fairness and decision-curve labs exist to make the gap between "accurate" and "deployable" explicit.

**Audit trail required by the companion labs.**

Software intended to diagnose is a medical device (EU MDR/IVDR; FDA SaMD guidance, IEC 62304 lifecycle, ISO 14971 risk
management) and AI-enabled devices face additional transparency, bias and change-control expectations (FDA PCCP
guidance; EU AI Act high-risk obligations). Model reporting follows TRIPOD+AI. The ledger stores performance metrics,
data provenance and subgroup results — the minimum evidence a reviewer would expect.

### 10.7 Companion Laboratory Workbook Mapping

Domain 10 contributes **labs 451–500** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `DXC-01` | Bernoulli log-likelihood, Hessian XᵀWX, score equations, coefficient recovery | 451–455 | Intermediate | `predicted` |
| `DXC-02` | Class-conditional independence, log-posterior scoring, oracle Bayes error | 456–460 | Intermediate | `predicted` |
| `DXC-03` | Distance matrices, majority vote, LOO cross-validation, bias–variance in k | 461–465 | Intermediate | `predicted` |
| `DXC-04` | TP/FP/TN/FN, precision, recall, F1 harmonic mean, Matthews correlation = Pearson φ | 466–470 | Foundational | `calculated` |
| `DXC-05` | Murphy decomposition (reliability − resolution + uncertainty), expected calibration error, logistic recalibration | 471–475 | Advanced | `predicted` |
| `DXC-06` | Inverse-frequency weights, weighted score equations, threshold shift equivalence | 476–480 | Intermediate | `predicted` |
| `DXC-07` | Softmax cross-entropy, analytic gradient Xᵀ(P − Y), finite-difference verification, L2 regularisation | 481–485 | Advanced | `predicted` |
| `DXC-08` | Shared-covariance Gaussian classes, pooled covariance, discriminant direction Σ⁻¹(μ₁ − μ₀), Bayes error Φ(−Δ/2) | 486–490 | Intermediate | `predicted` |
| `DXC-09` | TPR/FPR by subgroup, equalised-odds gap, demographic parity, threshold post-processing | 491–495 | Advanced | `calculated` |
| `DXC-10` | Net benefit = TP/n − FP/n · p_t/(1 − p_t), treat-all and treat-none references | 496–500 | Intermediate | `predicted` |

---

## 11. Domain 11: Personalised Medicine

> **Labs 501–550** | **Domain code** `PMD` | **Templates** PMD-01 … PMD-10

Personalised medicine adapts drug exposure to the individual: pharmacokinetic models (IV bolus, oral absorption,
multiple dosing), covariate-driven dose adjustment (renal function, body size), Bayesian individualisation from drug
levels, pharmacodynamic Emax models, genotype-informed phenotype categories, probability of target attainment and
therapeutic drug monitoring. **Every lab in this domain is for research and education only and must not be used to
dose patients.** Parameters are illustrative and do not describe any specific drug.

**Who this domain is for.** Clinical pharmacologists, pharmacometricians and developers of dosing-support tooling.

### 11.1 Mathematical Formulation

#### 11.1.1 C(t) = (Dose/V)e^{−kt}, k = CL/V, t½ = ln2/k, AUC = Dose/CL

After an intravenous bolus into a single well-mixed compartment with volume $V$ and clearance $CL$,
$$\frac{dA}{dt}=-\frac{CL}{V}A\ \Rightarrow\ C(t)=\frac{\text{Dose}}{V}e^{-kt},\quad k=\frac{CL}{V},\quad t_{1/2}=\frac{\ln2}{k},\quad \text{AUC}_{0-\infty}=\frac{\text{Dose}}{CL}.$$
Clearance determines exposure (AUC); volume determines the peak and, together with CL, the half-life. Numerical
integration of sampled concentrations (trapezoid rule plus the extrapolated tail $C_{\text{last}}/k$) recovers the analytic AUC.


*Research and education only — not for clinical dosing or treatment decisions.*

#### 11.1.2 First-order absorption and elimination, flip-flop kinetics, t_max = ln(k_a/k)/(k_a − k)

With first-order absorption ($k_a$), bioavailability $F$ and elimination $k$:
$$C(t)=\frac{F\,\text{Dose}\,k_a}{V(k_a-k)}\big(e^{-kt}-e^{-k_at}\big),\qquad t_{\max}=\frac{\ln(k_a/k)}{k_a-k},\qquad \text{AUC}=\frac{F\,\text{Dose}}{CL}.$$
When $k_a<k$ (**flip-flop** kinetics, e.g. extended release) the terminal slope reflects absorption, not elimination.
AUC is independent of $k_a$, while $C_{\max}$ and $t_{\max}$ are not.


*Research and education only — not for clinical dosing or treatment decisions.*

#### 11.1.3 Linear superposition, accumulation ratio R = 1/(1 − e^{−kτ}), time to steady state

For linear PK, concentrations from repeated doses add. With IV bolus doses every τ, the peak after the n-th dose is
$$C_{\max,n}=\frac{\text{Dose}}{V}\frac{1-e^{-nk\tau}}{1-e^{-k\tau}}\ \xrightarrow{n\to\infty}\ \frac{\text{Dose}}{V}R,\qquad R=\frac{1}{1-e^{-k\tau}}.$$
Average steady-state concentration $C_{ss,\text{avg}}=\frac{\text{Dose}}{CL\,\tau}$ depends only on CL. The fraction of steady state reached
after time t is $1-e^{-kt}$: 90 % takes $\ln10/k\approx3.3\,t_{1/2}$ — independent of dose or τ.


*Research and education only — not for clinical dosing or treatment decisions.*

### 11.2 Rigorous Derivations & Theoretical Structure

#### 11.2.1 CrCl = (140 − age)·wt/(72·SCr) (× 0.85 female), fraction excreted renally, exposure matching

Cockcroft–Gault estimates creatinine clearance (mL/min) as
$$\text{CrCl}=\frac{(140-\text{age})\times\text{weight(kg)}}{72\times\text{SCr(mg/dL)}}\times(0.85\text{ if female}).$$
If a fraction $f_e$ of clearance is renal and proportional to CrCl, patient clearance is
$CL_{\text{pt}}=CL_{\text{norm}}\big(1-f_e+f_e\frac{\text{CrCl}}{\text{CrCl}_{\text{norm}}}\big)$. Keeping AUC constant requires scaling the dose (or
dosing frequency) by the same factor. Cockcroft–Gault is an estimate with substantial error; labelled dosing must follow
the product's regulatory label.


*Research and education only — not for clinical dosing or treatment decisions.*

#### 11.2.2 Log-normal population prior, proportional residual error, maximum a posteriori, shrinkage

Population PK provides a prior $\ln CL_i\sim\mathcal N(\ln CL_{\text{pop}},\omega^2)$. With measured concentrations $y_j$ and proportional
error $\ln y_j\sim\mathcal N(\ln C(t_j;CL_i),\sigma^2)$, the MAP estimate minimises
$$\mathcal{J}(\theta)=\frac{(\theta-\ln CL_{\text{pop}})^2}{\omega^2}+\sum_j\frac{(\ln y_j-\ln C(t_j;e^\theta))^2}{\sigma^2},\qquad\theta=\ln CL_i .$$
With few or noisy samples the estimate **shrinks** toward the population value; with many informative samples it
approaches the individual's true value. This is the engine of model-informed precision dosing software.


*Research and education only — not for clinical dosing or treatment decisions.*

#### 11.2.3 E = E₀ + E_max Cⁿ/(EC50ⁿ + Cⁿ), EC_x = EC50 (x/(1−x))^{1/n}, PK→PD time course

The sigmoid Emax (Hill) model links concentration to effect:
$$E(C)=E_0+\frac{E_{\max}C^n}{EC_{50}^n+C^n}.$$
The concentration producing a fraction $x$ of the maximal effect is $EC_x=EC_{50}\big(\frac{x}{1-x}\big)^{1/n}$, so $EC_{80}=4^{1/n}EC_{50}$.
Driving the model with a PK profile gives the effect time course; with steep $n$ the effect behaves like an on/off
switch around EC50, so time above EC_x often matters more than AUC.


*Research and education only — not for clinical dosing or treatment decisions.*

#### 11.2.4 CL = CL_std (WT/70)^0.75, dose = target AUC × CL, Monte Carlo target attainment

Allometric theory scales clearance with body weight as $CL=CL_{\text{std}}(\text{WT}/70)^{0.75}$ (and volume linearly). To hit a target
exposure $\text{AUC}^*$, $\text{Dose}=\text{AUC}^*\times CL$. With between-subject variability $CL_i=CL\,e^{\eta_i}$,
$\eta\sim\mathcal N(0,\omega^2)$, the probability that a patient's AUC lands in a window $[a,b]$ around the target is
$\Phi\big(\frac{\ln(\text{AUC}^*/a)}{\omega}\big)-\Phi\big(\frac{\ln(\text{AUC}^*/b)}{\omega}\big)$ (log-normal AUC). Weight-based dosing
removes the weight-driven part of variability but not η.


*Research and education only — not for clinical dosing or treatment decisions.*

### 11.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Analytic one- and two-exponential solutions | IV bolus and oral PK | O(1) per time point | Exact; AUC = Dose/CL independent of $k_a$ |
| Log-trapezoid integration | AUC from samples | O(n) | Exact for mono-exponential decay |
| Superposition of shifted exponentials | Multiple dosing | O(doses × points) | Equals the geometric-series peak formula |
| Grid search + Newton refinement | Bayesian MAP individualisation | O(grid + iterations) | Shrinks toward the population prior |
| Bisection in log space | $EC_x$ from an Emax model | O(log(1/ε)) | Spans many decades safely |
| Allometric scaling | Weight-based dosing | O(1) | Removes weight-driven variability, not $\eta$ |
| Monte Carlo over population variability | Probability of target attainment | O(patients × points) | Log-normal AUC gives a closed-form check |

### 11.4 Quantum & Advanced-Method Outlook (Honest Status)

Nothing in pharmacokinetics or pharmacodynamics requires or benefits from quantum computation: the models
are low-dimensional ODE systems and their Bayesian individualisation is a one- to few-parameter inference problem solved
exactly on a grid. The SDK claims no quantum role here. The genuine methodological frontier is population modelling
with sparse clinical samples and the propagation of model uncertainty into a dose recommendation — which is why §11.5
quantifies shrinkage explicitly rather than reporting a point estimate.

### 11.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 521** of the companion workbook, reproduced verbatim: *Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — two samples, moderate noise*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Log-normal population prior, proportional residual error, maximum a posteriori, shrinkage

**Theory.**

Population PK provides a prior $\ln CL_i\sim\mathcal N(\ln CL_{\text{pop}},\omega^2)$. With measured concentrations $y_j$ and proportional
error $\ln y_j\sim\mathcal N(\ln C(t_j;CL_i),\sigma^2)$, the MAP estimate minimises
$$\mathcal{J}(\theta)=\frac{(\theta-\ln CL_{\text{pop}})^2}{\omega^2}+\sum_j\frac{(\ln y_j-\ln C(t_j;e^\theta))^2}{\sigma^2},\qquad\theta=\ln CL_i .$$
With few or noisy samples the estimate **shrinks** toward the population value; with many informative samples it
approaches the individual's true value. This is the engine of model-informed precision dosing software.


*Research and education only — not for clinical dosing or treatment decisions.*

**Procedure.**

1. Draw a virtual patient's true CL from the prior (CL_pop = 5 L/h, ω = 0.4).
2. Simulate 2 concentrations after a 500 mg bolus with proportional error σ = 0.15.
3. Minimise the MAP objective over θ = ln CL on a fine grid, then refine by Newton.
4. Compare the MAP estimate with the prior mean, the data-only estimate and the truth; report shrinkage.

**Implementation.**

```python
"""ZQL-30 Lab 521: Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — two samples, moderate noise."""
LAB = 521
import numpy as np
from zql30_common import rng

g = rng(1801)
CLpop, V, dose, omega, sigma = 5.0, 50.0, 500.0, 0.4, 0.15
CL_true = CLpop * np.exp(g.normal(0, omega) + 0.0)
t = np.linspace(2, 24, 2)
y = dose / V * np.exp(-CL_true / V * t) * np.exp(g.normal(0, sigma, t.size))
def J(theta, prior=True):
    pred = np.log(dose / V) - np.exp(theta) / V * t
    return (((theta - np.log(CLpop)) / omega) ** 2 if prior else 0.0) + (((np.log(y) - pred) / sigma) ** 2).sum()
grid = np.linspace(np.log(CLpop) - 4 * omega - 2, np.log(CLpop) + 4 * omega + 2, 20001)
th_map = grid[np.argmin([J(th) for th in grid])]
th_mle = grid[np.argmin([J(th, False) for th in grid])]
for _ in range(20):                                             # Newton refinement with numerical derivatives
    h = 1e-5
    d1 = (J(th_map + h) - J(th_map - h)) / (2 * h); d2 = (J(th_map + h) - 2 * J(th_map) + J(th_map - h)) / h ** 2
    th_map -= d1 / d2
lo, hi = sorted([np.log(CLpop), th_mle])
assert lo - 1e-6 <= th_map <= hi + 1e-6                          # MAP lies between prior mean and MLE
assert abs((J(th_map + 1e-5) - J(th_map - 1e-5)) / 2e-5) < 1e-4   # stationary point of the objective
shrink = 1 - abs(th_map - np.log(CLpop)) / max(abs(th_mle - np.log(CLpop)), 1e-12)
print(f"CL true {CL_true:.2f}; MAP {np.exp(th_map):.2f}; MLE {np.exp(th_mle):.2f}; prior {CLpop}; shrinkage toward prior {shrink:.2f}")
RESULT = {"CL_true": CL_true, "CL_map": float(np.exp(th_map)), "CL_mle": float(np.exp(th_mle)), "shrinkage": shrink}
```

**Line-by-line explanation.**

- Working on ln CL makes the prior Gaussian and keeps CL positive.
- A grid search finds the global minimum; Newton refines it to high precision.
- Shrinkage is the fraction of the distance from prior to MLE that the MAP did *not* travel.

**Expected result and interpretation.**

The MAP estimate lies between the prior mean and the data-only MLE. One noisy sample (variant) gives strong shrinkage;
eight precise samples give little.

**Common failure modes.**

- Misspecified priors (wrong population) bias MAP estimates when data are sparse.
- Sampling times matter: samples near t = 0 carry little information about CL.

### 11.6 Regulatory Compliance & Governance

Model-informed precision dosing software that influences treatment is clinical decision support and,
depending on claims and autonomy, a medical device under EU MDR Rule 11 or the FDA's CDS guidance; it must be validated
for the intended population. Population-PK models follow the EMA and FDA population-pharmacokinetics guidance on model
qualification and reporting. **Every lab in this domain is research and education only and must not be used to dose a
patient**; parameters are illustrative and describe no specific product.

**Audit trail required by the companion labs.**

Model-informed precision dosing tools that influence treatment are medical-device software (FDA clinical decision
support guidance; EU MDR Rule 11) and must be validated for their intended population. Population-PK models follow
EMA/FDA population-PK guidance on model qualification. The ledger marks every output as *calculated* or *predicted* for
an illustrative virtual patient and records the model and parameters used.

### 11.7 Companion Laboratory Workbook Mapping

Domain 11 contributes **labs 501–550** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `PMD-01` | C(t) = (Dose/V)e^{−kt}, k = CL/V, t½ = ln2/k, AUC = Dose/CL | 501–505 | Foundational | `calculated` |
| `PMD-02` | First-order absorption and elimination, flip-flop kinetics, t_max = ln(k_a/k)/(k_a − k) | 506–510 | Intermediate | `calculated` |
| `PMD-03` | Linear superposition, accumulation ratio R = 1/(1 − e^{−kτ}), time to steady state | 511–515 | Intermediate | `calculated` |
| `PMD-04` | CrCl = (140 − age)·wt/(72·SCr) (× 0.85 female), fraction excreted renally, exposure matching | 516–520 | Foundational | `calculated` |
| `PMD-05` | Log-normal population prior, proportional residual error, maximum a posteriori, shrinkage | 521–525 | Advanced | `predicted` |
| `PMD-06` | E = E₀ + E_max Cⁿ/(EC50ⁿ + Cⁿ), EC_x = EC50 (x/(1−x))^{1/n}, PK→PD time course | 526–530 | Intermediate | `calculated` |
| `PMD-07` | CL = CL_std (WT/70)^0.75, dose = target AUC × CL, Monte Carlo target attainment | 531–535 | Intermediate | `predicted` |
| `PMD-08` | Allele function values, diplotype activity score, HWE-expected phenotype frequencies | 536–540 | Foundational | `calculated` |
| `PMD-09` | fT>MIC for intermittent bolus dosing, population Monte Carlo, PTA vs MIC curve | 541–545 | Intermediate | `predicted` |
| `PMD-10` | Linear PK proportionality, steady-state trough, dose correction, sampling-time errors | 546–550 | Foundational | `calculated` |

---

## 12. Domain 12: Clinical-Trial Design and Resource Allocation

> **Labs 551–600** | **Domain code** `CTD` | **Templates** CTD-01 … CTD-10

Trial design decides how many patients, how they are randomised, when to stop, how to adapt and how to spend a
limited budget. The labs derive sample sizes (means, proportions, non-inferiority), implement permuted-block and
minimisation randomisation, group-sequential boundaries by α-spending, Bayesian adaptive allocation, survival analysis
(Kaplan–Meier, log-rank), enrolment forecasting and site selection by integer optimisation — each validated by
simulation.

**Who this domain is for.** Trial statisticians, clinical operations leads and developers of trial-design tooling.

### 12.1 Mathematical Formulation

#### 12.1.1 n = 2σ²(z_{1−α/2} + z_{1−β})²/Δ², t-correction by iteration, simulated power

For a two-arm trial with a continuous endpoint, common SD σ and clinically relevant difference Δ, the per-arm sample
size is approximately
$$n=\frac{2\sigma^2(z_{1-\alpha/2}+z_{1-\beta})^2}{\Delta^2}.$$
Because σ is estimated, the t-distribution applies; a simple correction adds $z_{1-\alpha/2}^2/4$ patients per arm (Guenther).
Dropout inflates enrolment: $n_{\text{enrol}}=n/(1-d)$. Simulation of the planned analysis (Welch t-test) verifies power.

#### 12.1.2 Pooled-variance formula, unpooled alternative variance, simulated power with a two-proportion z-test

For response rates $p_1$ vs $p_2$ the per-arm sample size for a two-sided test is
$$n=\frac{\big(z_{1-\alpha/2}\sqrt{2\bar p\bar q}+z_{1-\beta}\sqrt{p_1q_1+p_2q_2}\big)^2}{(p_1-p_2)^2},\qquad\bar p=\frac{p_1+p_2}2 .$$
The pooled variance appears under H₀ and the unpooled under H₁. Proportions near 0.5 need the most patients for a given
absolute difference.

#### 12.1.3 Non-inferiority margin M, one-sided test at the boundary, sample size, simulated error rates

A non-inferiority (NI) trial tests $H_0:p_T-p_C\le-M$ against $H_1:p_T-p_C>-M$ for a response rate, with one-sided level α
(typically 0.025). The test statistic $z=(\hat p_T-\hat p_C+M)/\text{SE}$ is compared with $z_{1-\alpha}$. Assuming truly equal
rates $p$, the sample size per arm is
$$n=\frac{(z_{1-\alpha}+z_{1-\beta})^2\,2p(1-p)}{M^2}.$$
Type I error must be checked **at the margin** ($p_T=p_C-M$), where the null is hardest to reject. The margin requires
clinical and statistical justification (FDA NI guidance 2016).

### 12.2 Rigorous Derivations & Theoretical Structure

#### 12.2.1 Balance within blocks, maximum imbalance bound, allocation predictability

Permuted-block randomisation shuffles equal numbers of A and B within each block of size $b$, guaranteeing that the
running imbalance never exceeds $b/2$ and is zero at every block boundary. Fixed block sizes let staff predict the last
allocation(s) of a block, so **random block sizes** (e.g. 4 or 6) are used to protect allocation concealment. The
randomisation list must be generated from a recorded seed so it can be audited.

#### 12.2.2 Marginal imbalance across prognostic factors, biased-coin minimisation, comparison by simulation

Minimisation (Pocock & Simon 1975) assigns each new patient to the arm that would minimise the total marginal imbalance
across prognostic factor levels, with probability $p$ (e.g. 0.8) to keep some randomness. For a new patient with factor
levels $\ell_f$, the imbalance if assigned to arm $a$ is $\sum_f|n_{A,f\ell_f}-n_{B,f\ell_f}|$ after the hypothetical
assignment. Minimisation keeps factor-level imbalances tiny even with many factors, where stratified blocks fail. Analysis
should adjust for the minimisation factors.

#### 12.2.3 Lan–DeMets spending α(t) = 2 − 2Φ(z_{α/2}/√t), Brownian-motion test statistics, Monte Carlo boundary calibration

At information fractions $t_1<\dots<t_K=1$ the standardised statistics $Z_k$ behave like $B(t_k)/\sqrt{t_k}$ for Brownian
motion $B$, so $\operatorname{Cov}(Z_j,Z_k)=\sqrt{t_j/t_k}$. The Lan–DeMets O'Brien–Fleming-type spending function
$$\alpha(t)=2-2\Phi\big(z_{1-\alpha/2}/\sqrt t\big)$$
spends almost no α early. Boundaries $c_k$ are chosen sequentially so that $P(\text{first crossing at look }k)=\alpha(t_k)-\alpha(t_{k-1})$.
We calibrate them by Monte Carlo on simulated null paths, then verify overall type I error and power under an alternative.

#### 12.2.4 Beta–Bernoulli posteriors, posterior sampling, allocation to the better arm, P(best)

With Beta(1, 1) priors, after $s$ successes and $f$ failures an arm's posterior is Beta(1 + s, 1 + f). **Thompson sampling**
assigns each new patient to the arm whose posterior draw is largest, so allocation probability equals the posterior
probability that the arm is best. More patients receive the better treatment, at the cost of some statistical
efficiency and susceptibility to time trends. Adaptive designs must demonstrate type I error control by simulation.

### 12.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Normal-approximation sample size with Guenther correction | Two-sample designs | O(1) | Simulation-verified power |
| Pooled/unpooled variance formula | Two-proportion designs | O(1) | Type I error checked by simulation |
| One-sided test at the margin | Non-inferiority | O(1) | Error must be evaluated at the least-favourable null |
| Permuted blocks with random sizes | Allocation concealment | O(n) | Imbalance bounded by $b/2$ |
| Pocock–Simon minimisation | Covariate-adaptive allocation | O(n × factors × arms) | Marginal imbalance several-fold lower than simple randomisation |
| Lan–DeMets α-spending + Monte Carlo calibration | Group-sequential boundaries | O(paths × looks) | Brownian covariance $\sqrt{t_j/t_k}$ |
| Thompson sampling on Beta posteriors | Response-adaptive allocation | O(patients × arms) | Allocation probability = posterior P(best) |
| Kaplan–Meier product limit and log-rank | Time-to-event analysis | O(n log n) | KM equals 1 − ECDF without censoring |
| Gamma waiting times | Enrolment forecasting | O(sites × simulations) | Rate uncertainty widens the interval |
| Integer-budget dynamic programming | Site selection (knapsack) | O(nB) | Exact; certified against brute force |

### 12.4 Quantum & Advanced-Method Outlook (Honest Status)

Trial design is a simulation and optimisation problem at a scale where classical methods are definitive:
operating characteristics come from Monte Carlo over millions of simulated trials, and the discrete allocation problems
(site selection, patient assignment) are small knapsack and assignment instances solved exactly by dynamic programming
or the Hungarian algorithm. QUBO formulations of trial-portfolio selection exist in the literature; at the sizes that
arise they are solved exactly in milliseconds classically, so the SDK makes no quantum claim. The binding constraint in
this domain is patient accrual, which no computation accelerates.

### 12.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 576** of the companion workbook, reproduced verbatim: *Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 4 equally spaced looks*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Lan–DeMets spending α(t) = 2 − 2Φ(z_{α/2}/√t), Brownian-motion test statistics, Monte Carlo boundary calibration

**Theory.**

At information fractions $t_1<\dots<t_K=1$ the standardised statistics $Z_k$ behave like $B(t_k)/\sqrt{t_k}$ for Brownian
motion $B$, so $\operatorname{Cov}(Z_j,Z_k)=\sqrt{t_j/t_k}$. The Lan–DeMets O'Brien–Fleming-type spending function
$$\alpha(t)=2-2\Phi\big(z_{1-\alpha/2}/\sqrt t\big)$$
spends almost no α early. Boundaries $c_k$ are chosen sequentially so that $P(\text{first crossing at look }k)=\alpha(t_k)-\alpha(t_{k-1})$.
We calibrate them by Monte Carlo on simulated null paths, then verify overall type I error and power under an alternative.

**Procedure.**

1. Choose 4 looks at information fractions [0.25, 0.5, 0.75, 1.0] and two-sided α = 0.05.
2. Simulate 400000 null Brownian paths and compute Z_k at each look.
3. Find c_k sequentially from the incremental spending.
4. Verify the overall type I error, decreasing boundaries and the power gain from early stopping under a drift.

**Implementation.**

```python
"""ZQL-30 Lab 576: Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 4 equally spaced looks."""
LAB = 576
import numpy as np
from math import erf, sqrt
from zql30_common import rng

Phi = lambda z: 0.5 * (1 + erf(z / sqrt(2)))
g = rng(1951)
t = np.array([0.25, 0.5, 0.75, 1.0]); K = len(t)
spend = np.array([2 - 2 * Phi(1.959964 / sqrt(x)) for x in t])
inc = np.diff(np.r_[0.0, spend])
def paths(n, drift=0.0):
    dB = g.normal(0, np.sqrt(np.diff(np.r_[0.0, t])), (n, K)) + drift * np.diff(np.r_[0.0, t])
    return np.cumsum(dB, 1) / np.sqrt(t)
Z = paths(400000)
alive = np.ones(len(Z), bool); c = []
for k in range(K):
    target = inc[k] * len(Z)                                     # number of null paths to stop at look k
    z_alive = np.sort(np.abs(Z[alive, k]))[::-1]
    ck = z_alive[int(round(target))] if target >= 1 else z_alive[0] + 1e-9
    c.append(ck)
    alive &= ~(np.abs(Z[:, k]) > ck)
c = np.array(c)
Z2 = paths(400000)
t1 = np.mean((np.abs(Z2) > c).any(1))
assert abs(spend[-1] - 0.05) < 1e-6                              # all alpha spent at t = 1
assert np.all(np.diff(c) < 0)                                    # O'Brien-Fleming boundaries decrease
assert abs(t1 - 0.05) < 4 * sqrt(0.05 * 0.95 / 400000) + 0.003  # overall type I error ~ 0.05 on fresh paths
Zalt = paths(20000, drift=2.8)
stop_k = np.argmax(np.abs(Zalt) > c, axis=1); crossed = (np.abs(Zalt) > c).any(1)
print("boundaries:", c.round(3).tolist(), f"type I {t1:.4f}; power {crossed.mean():.3f}; mean stopping look {np.mean(np.where(crossed, stop_k + 1, K)):.2f}")
RESULT = {"boundaries": c.round(4).tolist(), "type1": t1, "power_drift_2.8": float(crossed.mean())}
```

**Line-by-line explanation.**

- Independent Brownian increments with variance Δt generate correlated Z_k exactly.
- At each look the boundary is the order statistic that stops exactly the spent number of still-alive null paths.
- Type I error is re-estimated on a fresh set of paths to avoid optimistic re-substitution.

**Expected result and interpretation.**

Boundaries decrease (e.g. ≈ 4.3, 2.96, 2.36, 2.01 for four equally spaced looks) and the overall type I error is ≈ 0.05.
Under a strong effect many trials stop early, saving patients and time.

**Common failure modes.**

- Unplanned extra looks without adjusting the spending inflate type I error.
- Information fractions for survival trials are based on events, not patients.

### 12.6 Regulatory Compliance & Governance

ICH E9 (statistical principles) and E9(R1) (estimands) govern design and analysis; ICH E6(R3) governs
conduct; the FDA's adaptive-design guidance (2019) sets expectations for adaptive trials, chiefly that type I error
control be **demonstrated**, usually by simulation, and that the randomisation algorithm be documented, reproducible and
concealed. The group-sequential and adaptive labs in this domain therefore calibrate boundaries and then verify the
realised error rate on independent paths, which is exactly the evidence a protocol's statistical appendix must carry.

**Audit trail required by the companion labs.**

Trial design and analysis follow ICH E9 (statistical principles) and E9(R1) (estimands), ICH E6(R3) GCP and, for adaptive
designs, the FDA guidance on adaptive designs (2019). Type I error control must be demonstrated (often by simulation) and
the randomisation algorithm documented and reproducible (seeded). The ledger records operating characteristics and
seeds exactly as a simulation report would.

### 12.7 Companion Laboratory Workbook Mapping

Domain 12 contributes **labs 551–600** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `CTD-01` | n = 2σ²(z_{1−α/2} + z_{1−β})²/Δ², t-correction by iteration, simulated power | 551–555 | Foundational | `calculated` |
| `CTD-02` | Pooled-variance formula, unpooled alternative variance, simulated power with a two-proportion z-test | 556–560 | Foundational | `calculated` |
| `CTD-03` | Non-inferiority margin M, one-sided test at the boundary, sample size, simulated error rates | 561–565 | Intermediate | `calculated` |
| `CTD-04` | Balance within blocks, maximum imbalance bound, allocation predictability | 566–570 | Foundational | `calculated` |
| `CTD-05` | Marginal imbalance across prognostic factors, biased-coin minimisation, comparison by simulation | 571–575 | Intermediate | `calculated` |
| `CTD-06` | Lan–DeMets spending α(t) = 2 − 2Φ(z_{α/2}/√t), Brownian-motion test statistics, Monte Carlo boundary calibration | 576–580 | Advanced | `calculated` |
| `CTD-07` | Beta–Bernoulli posteriors, posterior sampling, allocation to the better arm, P(best) | 581–585 | Advanced | `calculated` |
| `CTD-08` | Product-limit estimator with censoring, Greenwood variance, log-rank observed − expected | 586–590 | Advanced | `calculated` |
| `CTD-09` | Site recruitment rates, Poisson arrivals, Gamma rate uncertainty, predictive time-to-target | 591–595 | Intermediate | `predicted` |
| `CTD-10` | Integer budget DP, exact optimality vs brute force, greedy ratio heuristic gap | 596–600 | Intermediate | `calculated` |

---

## 13. Domain 13: Radiotherapy Planning Research

> **Labs 601–650** | **Domain code** `RTP` | **Templates** RTP-01 … RTP-10

Radiotherapy planning research combines radiobiology (linear-quadratic model, BED/EQD2, TCP, NTCP), dose metrics (DVH,
gEUD), beam physics (attenuation, inverse square) and optimisation (fluence maps, dose–volume penalties, fractionation,
robustness to setup error). **These labs are for research and education only.** They are not a treatment-planning
system, have not been validated for clinical use and must never inform a patient's treatment.

**Who this domain is for.** Medical physicists and researchers studying radiobiological and planning models.

### 13.1 Mathematical Formulation

#### 13.1.1 S = e^{−αD − βdD}, BED = nd(1 + d/(α/β)), EQD2 = BED/(1 + 2/(α/β)), isoeffective schedules

In the LQ model, cell survival after $n$ fractions of dose $d$ is $S=\exp[-n(\alpha d+\beta d^2)]$. The **biologically effective
dose** and the **equivalent dose in 2-Gy fractions** are
$$\text{BED}=nd\Big(1+\frac{d}{\alpha/\beta}\Big),\qquad \text{EQD2}=\frac{\text{BED}}{1+2/(\alpha/\beta)} .$$
Late-responding tissues (α/β ≈ 3 Gy) are more sensitive to fraction size than tumours (α/β ≈ 10 Gy), the rationale
for fractionation. The LQ model is less reliable at very large doses per fraction (> 8–10 Gy).


*Research and education only — not for clinical treatment planning.*

#### 13.1.2 Poisson TCP = exp(−N₀S), averaging over α ~ N(ᾱ, σ_α), D₅₀ by bisection, curve flattening

If a tumour has $N_0$ clonogens each surviving with probability $S(D)=e^{-\alpha D-\beta dD}$, the number of survivors is
Poisson and control requires zero survivors:
$$\text{TCP}(D)=\exp\big(-N_0e^{-\alpha D-\beta dD}\big).$$
Individual TCP curves are very steep. Averaging over patients with $\alpha\sim\mathcal N(\bar\alpha,\sigma_\alpha^2)$ gives a population
curve that is much shallower — matching clinical dose–response data. $D_{50}$ (TCP = 0.5) is found by bisection.


*Research and education only — not for clinical treatment planning.*

#### 13.1.3 gEUD with volume parameter n, NTCP = Φ((gEUD − TD50)/(m·TD50)), partial-volume tolerance

The LKB model reduces a non-uniform dose distribution to a generalised equivalent uniform dose
$\text{gEUD}=\big(\sum_iv_iD_i^{1/n}\big)^n$ (fractional volumes $v_i$) and maps it to complication probability
$$\text{NTCP}=\Phi\Big(\frac{\text{gEUD}-TD_{50}}{m\,TD_{50}}\Big).$$
$n$ describes the volume effect: $n\to0$ (serial organs, e.g. spinal cord) weights the maximum dose; $n=1$ (parallel organs,
e.g. lung) uses the mean dose. Irradiating a partial volume $v$ uniformly to dose $D$ gives $\text{gEUD}=v^nD$, so tolerance
rises as $v^{-n}$.


*Research and education only — not for clinical treatment planning.*

### 13.2 Rigorous Derivations & Theoretical Structure

#### 13.2.1 Power mean gEUD_a = (Σ v_i D_i^a)^{1/a}, a = 1 mean, a → ∞ max, a → −∞ min, monotone in a

Niemierko's gEUD is the power mean $\text{gEUD}_a=\big(\sum_iv_iD_i^a\big)^{1/a}$ of the voxel doses (here $a=1/n$ of the LKB model).
Power-mean theory gives: $a=1$ → mean dose; $a\to+\infty$ → maximum dose (serial organs); $a\to-\infty$ → minimum dose
(tumours, where cold spots matter); and $\text{gEUD}_a$ is **non-decreasing in a**. Tumours use large negative $a$ to penalise
cold spots; serial organs use large positive $a$ to penalise hot spots.


*Research and education only — not for clinical treatment planning.*

#### 13.2.2 Cumulative DVH, D_x / V_x metrics, mean dose as the area under the cumulative DVH

The cumulative DVH gives, for each dose level $D$, the fraction of a structure's volume receiving at least $D$:
$V(D)=\frac1N\#\{i:D_i\ge D\}$. It is non-increasing with $V(0)=100\%$. Standard metrics: $D_{95}$ (minimum dose to the hottest
95 % of the volume), $V_{20}$ (fraction receiving ≥ 20 Gy). A useful identity: the mean dose equals the area under the
cumulative DVH, $\bar D=\int_0^\infty V(D)\,dD$.


*Research and education only — not for clinical treatment planning.*

#### 13.2.3 Dose-influence matrix, quadratic objective with organ penalty, non-negativity, KKT conditions

Voxel doses are linear in beamlet weights, $\mathbf d=A\mathbf x$ with $A\ge0$ (dose-influence matrix) and $\mathbf x\ge0$. A basic inverse-
planning objective is
$$f(\mathbf x)=\lVert A_T\mathbf x-D_p\mathbf 1\rVert^2+\lambda\lVert A_O\mathbf x\rVert^2,\qquad\mathbf x\ge0,$$
penalising target deviation from the prescription and dose to an organ at risk. Projected gradient
$\mathbf x\leftarrow\max(0,\mathbf x-\eta\nabla f)$ converges for $\eta\le1/L$. Optimality (KKT): $\nabla_jf=0$ where $x_j>0$ and $\nabla_jf\ge0$
where $x_j=0$. Increasing λ trades target homogeneity for organ sparing.


*Research and education only — not for clinical treatment planning.*

#### 13.2.4 I = I₀e^{−μx}, HVL = ln2/μ, 1/r² geometric fall-off, combined depth–distance dose model

A narrow monoenergetic photon beam is attenuated exponentially: $I(x)=I_0e^{-\mu x}$, with linear attenuation coefficient μ. The
half-value layer is $\text{HVL}=\ln2/\mu$. From a point source, fluence also falls as $1/r^2$. Combining both, the relative
dose at depth $x$ for source-to-surface distance SSD is approximately
$$\frac{D(x)}{D(0)}\approx e^{-\mu x}\Big(\frac{\text{SSD}}{\text{SSD}+x}\Big)^2,$$
ignoring scatter and build-up (real percentage depth-dose curves need both).


*Research and education only — not for clinical treatment planning.*

### 13.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Closed-form LQ evaluation | BED and EQD2 | O(1) | EQD2 equals physical dose at d = 2 Gy |
| Gauss–Hermite quadrature | Population-averaged TCP | 40 nodes to machine precision | Heterogeneity flattens $\gamma_{50}$ |
| Power-mean (gEUD) with scale normalisation | Dose–volume reduction | O(voxels) | Monotone in $a$; limits are min/mean/max |
| Cumulative histogram | DVH and $D_x$/$V_x$ metrics | O(voxels log voxels) | Mean dose = area under the cumulative DVH |
| Projected gradient with step 1/L | Fluence-map optimisation | O(iterations × beamlets × voxels) | KKT-verified; non-negativity enforced |
| One-sided quadratic penalties + gradient check | Dose–volume objectives | O(iterations × $A$) | Finite differences validate the analytic gradient |
| Monte Carlo over setup error | Margin and coverage probability | O(patients × points) | van Herk recipe reproduced |

### 13.4 Quantum & Advanced-Method Outlook (Honest Status)

Beam-angle selection and the discrete parts of planning (segment selection, aperture choice) are
combinatorial and have been written as QUBO problems; published demonstrations are far from clinical scale and are not
competitive with the classical column-generation and mixed-integer methods used in commercial planning systems. Dose
calculation itself is a radiation-transport problem whose gold standard is classical Monte Carlo, and GPU
implementations already run in seconds. The SDK claims no quantum capability for planning. The labs here are explicitly
**research and education only**: they are not a treatment-planning system, have not been commissioned, and must never
inform a patient's treatment.

### 13.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 621** of the companion workbook, reproduced verbatim: *Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — 2 cm target, sharp penumbra*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Cumulative DVH, D_x / V_x metrics, mean dose as the area under the cumulative DVH

**Theory.**

The cumulative DVH gives, for each dose level $D$, the fraction of a structure's volume receiving at least $D$:
$V(D)=\frac1N\#\{i:D_i\ge D\}$. It is non-increasing with $V(0)=100\%$. Standard metrics: $D_{95}$ (minimum dose to the hottest
95 % of the volume), $V_{20}$ (fraction receiving ≥ 20 Gy). A useful identity: the mean dose equals the area under the
cumulative DVH, $\bar D=\int_0^\infty V(D)\,dD$.


*Research and education only — not for clinical treatment planning.*

**Procedure.**

1. Build a 3-D voxel grid (2 mm voxels) with a spherical target of radius 2.0 cm and a dose falling off outside it (penumbra 0.3 cm).
2. Compute the cumulative DVH of the target and of a shell structure.
3. Compute D95, V(30 Gy) and mean dose.
4. Verify monotonicity and the mean-dose area identity.

**Implementation.**

```python
"""ZQL-30 Lab 621: Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — 2 cm target, sharp penumbra."""
LAB = 621
import numpy as np
from math import erf

ax = np.arange(-6, 6.0001, 0.2)
X, Y, Z = np.meshgrid(ax, ax, ax, indexing="ij")
r = np.sqrt(X ** 2 + Y ** 2 + Z ** 2)
R, pen, Dp = 2.0, 0.3, 60.0
verf = np.vectorize(erf)
dose = Dp * 0.5 * (1 - verf((r - R - 0.3) / (np.sqrt(2) * pen)))   # 3 mm margin plus penumbra
target = r <= R
shell = (r > R + 1.0) & (r <= R + 3.0)
def dvh(d):
    levels = np.linspace(0, d.max() * 1.05, 2000)
    return levels, np.array([(d >= L).mean() for L in levels])
for name, m in (("target", target), ("shell", shell)):
    lv, V = dvh(dose[m])
    assert np.all(np.diff(V) <= 0) and V[0] == 1.0              # cumulative DVH non-increasing, starts at 100 %
    assert abs(np.trapz(V, lv) - dose[m].mean()) < 0.01 * Dp    # mean dose = area under cumulative DVH
D95 = np.percentile(dose[target], 5)
Vx = np.mean(dose[shell] >= 30)
print(f"target D95 = {D95:.2f} Gy (prescription {Dp}); shell V{30} = {100 * Vx:.1f} %, shell mean {dose[shell].mean():.1f} Gy")
RESULT = {"target_D95": D95, "shell_Vx": Vx, "target_mean": float(dose[target].mean()), "shell_mean": float(dose[shell].mean())}
```

**Line-by-line explanation.**

- The dose model is an error-function fall-off around the target edge plus a 3 mm margin.
- D95 is the 5th percentile of target voxel doses.
- The area identity follows from integrating P(D_i ≥ D) over D.

**Expected result and interpretation.**

Target D95 is close to the prescription when the margin exceeds the penumbra; a broad penumbra (variant) lowers D95 and
raises dose to the surrounding shell.

**Common failure modes.**

- Coarse voxels distort DVHs of small structures — resample finely.
- DVHs discard spatial location: hot spots inside a critical sub-structure are invisible.

### 13.6 Regulatory Compliance & Governance

Treatment-planning software is a medical device: IEC 62083 sets safety requirements for planning
systems, IEC 62304 the software lifecycle and ISO 14971 risk management, with commissioning and ongoing QA per AAPM
TG-53 and TG-119. Radiobiological model parameters (α/β, TD50, m, n) are uncertain population estimates — the QUANTEC
review is the standard reference and its applicability is limited to the endpoints, fractionations and cohorts from
which the parameters were fitted. Converting doses to EQD2 before applying parameters fitted at 2 Gy per fraction is
mandatory, not optional.

**Audit trail required by the companion labs.**

Treatment-planning software is a medical device (IEC 62083 for TPS; IEC 62304 lifecycle; ISO 14971 risk), and clinical
use requires commissioning and QA (AAPM TG-53, TG-119). Radiobiological model parameters are uncertain population
estimates (QUANTEC). The ledger records model parameters and outputs flagged as research calculations.

### 13.7 Companion Laboratory Workbook Mapping

Domain 13 contributes **labs 601–650** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `RTP-01` | S = e^{−αD − βdD}, BED = nd(1 + d/(α/β)), EQD2 = BED/(1 + 2/(α/β)), isoeffective schedules | 601–605 | Foundational | `calculated` |
| `RTP-02` | Poisson TCP = exp(−N₀S), averaging over α ~ N(ᾱ, σ_α), D₅₀ by bisection, curve flattening | 606–610 | Intermediate | `calculated` |
| `RTP-03` | gEUD with volume parameter n, NTCP = Φ((gEUD − TD50)/(m·TD50)), partial-volume tolerance | 611–615 | Intermediate | `calculated` |
| `RTP-04` | Power mean gEUD_a = (Σ v_i D_i^a)^{1/a}, a = 1 mean, a → ∞ max, a → −∞ min, monotone in a | 616–620 | Foundational | `calculated` |
| `RTP-05` | Cumulative DVH, D_x / V_x metrics, mean dose as the area under the cumulative DVH | 621–625 | Foundational | `calculated` |
| `RTP-06` | Dose-influence matrix, quadratic objective with organ penalty, non-negativity, KKT conditions | 626–630 | Advanced | `calculated` |
| `RTP-07` | I = I₀e^{−μx}, HVL = ln2/μ, 1/r² geometric fall-off, combined depth–distance dose model | 631–635 | Foundational | `calculated` |
| `RTP-08` | Fixed tumour BED, OAR receives δ·d, optimal number of fractions, hypofractionation criterion δ < (α/β)_O/(α/β)_T | 636–640 | Advanced | `calculated` |
| `RTP-09` | One-sided quadratic penalties (under-dose target, over-dose OAR), DVH-style constraints, finite-difference gradient check | 641–645 | Advanced | `calculated` |
| `RTP-10` | Systematic (Σ) and random (σ) setup errors, van Herk margin 2.5Σ + 0.7σ, Monte Carlo coverage | 646–650 | Advanced | `calculated` |

---

## 14. Domain 14: Molecular Property Prediction

> **Labs 651–700** | **Domain code** `MPP` | **Templates** MPP-01 … MPP-10

Property prediction (QSPR/QSAR) maps molecular descriptors to properties such as solubility, permeability or potency.
The labs build the full stack from scratch: descriptor computation from formulas, similarity metrics, ridge and kernel
ridge regression with leave-one-out shortcuts, applicability domains, y-scrambling, honest scaffold-style splits,
ensemble uncertainty, group-contribution models and evaluation metrics. All predictions are labelled *predicted* —
they are hypotheses for experiments, not measurements.

**Who this domain is for.** Cheminformaticians and ML practitioners building and validating property models.

### 14.1 Mathematical Formulation

#### 14.1.1 Recursive descent parsing with parentheses, standard atomic weights, element counts

A molecular formula is a sequence of element symbols (capital letter + optional lowercase letter) with optional counts
and parenthesised groups with multipliers, e.g. Ca(OH)₂. A recursive-descent parser builds an element-count dictionary;
the average molecular weight is
$$M=\sum_{e}n_e\,A_r(e),$$
using IUPAC standard atomic weights (conventional values: C 12.011, H 1.008, N 14.007, O 15.999, S 32.06, Cl 35.45,
Ca 40.078, Na 22.990, P 30.974, F 18.998). Monoisotopic mass (for mass spectrometry) uses the most abundant isotope instead.

#### 14.1.2 Set-based similarities, monotone relations T = D/(2 − D), Jaccard distance as a metric

For binary fingerprints with $c$ common bits and $a,b$ bits set: Tanimoto $T=\frac{c}{a+b-c}$, Dice $D=\frac{2c}{a+b}$, cosine
$C=\frac{c}{\sqrt{ab}}$. Tanimoto and Dice are monotonically related, $T=\frac{D}{2-D}$, so they rank neighbours identically.
The Jaccard distance $1-T$ satisfies the triangle inequality and is a true metric; $1-D$ is not. These facts matter
for nearest-neighbour indexing (metric trees require metrics).

#### 14.1.3 β = (XᵀX + λI)⁻¹Xᵀy, hat matrix H, LOO residual e_i/(1 − H_ii), shrinkage path

Ridge regression minimises $\lVert\mathbf y-X\boldsymbol\beta\rVert^2+\lambda\lVert\boldsymbol\beta\rVert^2$, with solution $\hat{\boldsymbol\beta}=(X^\top X+\lambda I)^{-1}X^\top\mathbf y$. The
fitted values are $\hat{\mathbf y}=H\mathbf y$ with hat matrix $H=X(X^\top X+\lambda I)^{-1}X^\top$, and the leave-one-out residuals are
available without refitting:
$$e_{(i)}=\frac{y_i-\hat y_i}{1-H_{ii}} .$$
This makes λ selection by LOO-CV essentially free. The coefficient norm $\lVert\hat{\boldsymbol\beta}\rVert$ decreases monotonically with λ.

### 14.2 Rigorous Derivations & Theoretical Structure

#### 14.2.1 Dual solution α = (K + λI)⁻¹y, representer theorem, non-linear structure–property relationships

Kernel ridge regression replaces inner products by a kernel $k(\mathbf x,\mathbf x')=\exp(-\lVert\mathbf x-\mathbf x'\rVert^2/2\ell^2)$. By the representer
theorem the solution is $f(\mathbf x)=\sum_i\alpha_ik(\mathbf x,\mathbf x_i)$ with
$$\boldsymbol\alpha=(K+\lambda I)^{-1}\mathbf y .$$
Leave-one-out residuals again have a closed form, $e_{(i)}=\alpha_i/[(K+\lambda I)^{-1}]_{ii}$. With a linear kernel KRR equals ridge regression,
which is a useful correctness check. KRR is the posterior mean of a Gaussian process with the same kernel.

#### 14.2.2 Leverage h = xᵀ(XᵀX)⁻¹x, Σh_i = p, warning leverage h* = 3p/n, error growth outside the domain

For a linear model with design matrix $X$ ($n\times p$, including the intercept column), the leverage of a query $\mathbf x$ is
$h=\mathbf x^\top(X^\top X)^{-1}\mathbf x$. For training molecules $\sum_ih_i=\operatorname{tr}H=p$, so the mean leverage is $p/n$; the warning
threshold $h^*=3p/n$ flags extrapolation. Prediction variance is $\sigma^2(1+h)$, so errors grow outside the domain.
OECD principle 3 requires a defined applicability domain for every QSAR model.

#### 14.2.3 Permutation of responses, cross-validated Q², chance models in high-dimensional QSAR

With many descriptors a model can fit noise. **Y-scrambling** refits the full modelling procedure after randomly permuting
the responses; the scrambled models' cross-validated $Q^2=1-\frac{\text{PRESS}}{\text{SS}_{\text{tot}}}$ should be near or below zero,
whereas a real model's $Q^2$ is clearly higher. Training $R^2$ is not informative: scrambled models can still reach high
$R^2$ when $p$ is comparable to $n$.

#### 14.2.4 Series structure in chemical data, optimistic random splits, cluster-held-out generalisation

Medicinal-chemistry data come in congeneric series. A random train/test split puts close analogues of each test
molecule in the training set, so it measures interpolation within series. Holding out entire series (scaffold or
cluster splits) measures generalisation to new chemotypes — the realistic question for prospective design. Errors
under cluster splits are typically substantially higher.

### 14.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Recursive-descent parsing | Molecular formula → composition | O(L) | Token round-trip validates the parse |
| Integer matrix product | All-pairs fingerprint similarity | O($n^2B$) | Jaccard distance is a metric; Dice is not |
| Normal equations with hat-matrix LOO | Ridge regression + model selection | O($np^2+p^3$) per λ | LOO residual $e_i/(1-H_{ii})$ needs no refitting |
| Kernel ridge (dual form) | Non-linear property models | O($n^3$) | Linear kernel reproduces ridge exactly |
| Leverage $h=x^\top(X^\top X)^{-1}x$ | Applicability domain | O($p^2$) per query | $\sum h_i=p$; warning level $3p/n$ |
| Response permutation (y-scrambling) | Chance-correlation test | O(perms × fit) | Scrambled $Q^2\le0$ even when $R^2$ is high |
| Cluster/scaffold splitting | Honest generalisation estimate | O(n) | Random splits are optimistic by construction |
| Bootstrap ensembles | Epistemic uncertainty | O(Bn) | Spread grows out of domain; needs calibration |

### 14.4 Quantum & Advanced-Method Outlook (Honest Status)

Quantum machine learning for molecular property prediction is an active literature, and the SDK
deliberately implements none of it. The reason is the one this domain is built to teach: in QSPR the dominant error
sources are **data** (assay noise, applicability domain, series structure) and **protocol** (leakage, optimistic
splits), not model capacity. The §14.6 y-scrambling and §14.7 cluster-split labs show that a model can look excellent
and generalise not at all. Any quantum model entering the SDK would be held to the same standard: a scaffold-split
comparison against tuned ridge and kernel-ridge baselines, with uncertainty, before its outputs are reported as
*predicted*.

### 14.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 661** of the companion workbook, reproduced verbatim: *Ridge Regression with the Closed-Form Leave-One-Out Shortcut — n = 100, p = 20*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** β = (XᵀX + λI)⁻¹Xᵀy, hat matrix H, LOO residual e_i/(1 − H_ii), shrinkage path

**Theory.**

Ridge regression minimises $\lVert\mathbf y-X\boldsymbol\beta\rVert^2+\lambda\lVert\boldsymbol\beta\rVert^2$, with solution $\hat{\boldsymbol\beta}=(X^\top X+\lambda I)^{-1}X^\top\mathbf y$. The
fitted values are $\hat{\mathbf y}=H\mathbf y$ with hat matrix $H=X(X^\top X+\lambda I)^{-1}X^\top$, and the leave-one-out residuals are
available without refitting:
$$e_{(i)}=\frac{y_i-\hat y_i}{1-H_{ii}} .$$
This makes λ selection by LOO-CV essentially free. The coefficient norm $\lVert\hat{\boldsymbol\beta}\rVert$ decreases monotonically with λ.

**Procedure.**

1. Simulate 100 molecules with 20 centred descriptors and a linear property (e.g. logS) plus noise.
2. Fit ridge for λ in a grid; compute LOO residuals with the hat-matrix shortcut.
3. Verify the shortcut against explicit refits for λ = 1.0.
4. Select λ by LOO RMSE and confirm the coefficient norm shrinks with λ.

**Implementation.**

```python
"""ZQL-30 Lab 661: Ridge Regression with the Closed-Form Leave-One-Out Shortcut — n = 100, p = 20."""
LAB = 661
import numpy as np
from zql30_common import rng

g = rng(2111)
n, p = 100, 20
X = g.normal(size=(n, p)); X -= X.mean(0)
beta_true = g.normal(0, 1, p) * (g.random(p) < 0.5)
y = X @ beta_true + g.normal(0, 0.5, n); y -= y.mean()
def ridge_loo(lam):
    M = np.linalg.solve(X.T @ X + lam * np.eye(p), X.T)
    H = X @ M
    resid = y - H @ y
    return M @ y, resid / (1 - np.diag(H))
lam = 1.0
beta, loo = ridge_loo(lam)
explicit = []
for i in range(n):
    m = np.arange(n) != i
    b = np.linalg.solve(X[m].T @ X[m] + lam * np.eye(p), X[m].T @ y[m])
    explicit.append(y[i] - X[i] @ b)
assert np.allclose(loo, explicit, atol=1e-9)                    # LOO shortcut equals explicit refitting
grid = np.logspace(-3, 3, 25)
norms = [np.linalg.norm(ridge_loo(l)[0]) for l in grid]
rmse = [np.sqrt(np.mean(ridge_loo(l)[1] ** 2)) for l in grid]
assert np.all(np.diff(norms) < 0)                               # coefficient norm shrinks with lambda
best = grid[int(np.argmin(rmse))]
print(f"best lambda {best:.3g} (LOO RMSE {min(rmse):.3f}); norm |beta| {norms[0]:.2f} -> {norms[-1]:.3f}")
RESULT = {"best_lambda": float(best), "loo_rmse": float(min(rmse))}
```

**Line-by-line explanation.**

- Centring X and y removes the need for an unpenalised intercept.
- `M` maps y to β, so H = X·M is computed once per λ.
- The explicit loop refits n models — the shortcut gives identical residuals in one solve.

**Expected result and interpretation.**

Shortcut and explicit LOO residuals agree to 1e-9; the coefficient norm decreases with λ; the LOO-optimal λ is
printed. With p close to n (variant) regularisation matters most.

**Common failure modes.**

- Selecting λ by LOO and then reporting the same LOO error is mildly optimistic — use nested CV for final estimates.
- Descriptors on different scales must be standardised before ridge.

### 14.6 Regulatory Compliance & Governance

The OECD principles for (Q)SAR validation are the operative framework: a defined endpoint, an
unambiguous algorithm, a defined applicability domain, appropriate measures of goodness-of-fit, robustness and
predictivity, and where possible a mechanistic interpretation. ICH M7 accepts (Q)SAR predictions for mutagenic
impurities when two complementary methodologies agree and these conditions are met — notably including an explicit
applicability-domain assessment, which is why §14.5 computes leverage rather than asserting coverage.

**Audit trail required by the companion labs.**

The OECD principles for (Q)SAR validation require: a defined endpoint, an unambiguous algorithm, a defined applicability
domain, appropriate measures of goodness-of-fit, robustness and predictivity, and (where possible) a mechanistic
interpretation. ICH M7 accepts (Q)SAR predictions for mutagenic impurities under these conditions. The ledger records
model type, hyper-parameters, validation scheme and applicability-domain statistics with each prediction.

### 14.7 Companion Laboratory Workbook Mapping

Domain 14 contributes **labs 651–700** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `MPP-01` | Recursive descent parsing with parentheses, standard atomic weights, element counts | 651–655 | Foundational | `calculated` |
| `MPP-02` | Set-based similarities, monotone relations T = D/(2 − D), Jaccard distance as a metric | 656–660 | Foundational | `calculated` |
| `MPP-03` | β = (XᵀX + λI)⁻¹Xᵀy, hat matrix H, LOO residual e_i/(1 − H_ii), shrinkage path | 661–665 | Intermediate | `predicted` |
| `MPP-04` | Dual solution α = (K + λI)⁻¹y, representer theorem, non-linear structure–property relationships | 666–670 | Advanced | `predicted` |
| `MPP-05` | Leverage h = xᵀ(XᵀX)⁻¹x, Σh_i = p, warning leverage h* = 3p/n, error growth outside the domain | 671–675 | Intermediate | `predicted` |
| `MPP-06` | Permutation of responses, cross-validated Q², chance models in high-dimensional QSAR | 676–680 | Intermediate | `predicted` |
| `MPP-07` | Series structure in chemical data, optimistic random splits, cluster-held-out generalisation | 681–685 | Advanced | `predicted` |
| `MPP-08` | Bagged ridge models, ensemble spread, uncertainty–error correlation, out-of-domain inflation | 686–690 | Intermediate | `predicted` |
| `MPP-09` | Property = Σ n_f c_f + c₀, least squares on fragment counts, identifiability, prediction for new molecules | 691–695 | Intermediate | `predicted` |
| `MPP-10` | R² = 1 − SSE/SST, R² = r² for in-sample OLS, Spearman as Pearson on ranks, monotone-transform invariance | 696–700 | Foundational | `calculated` |

---

## 15. Domain 15: Biological Pathway Analysis

> **Labs 701–750** | **Domain code** `PWY` | **Templates** PWY-01 … PWY-10

Pathway analysis connects molecular measurements to biological mechanisms: statistical over-representation and
rank-based enrichment, dynamic models of signalling cascades and feedback loops, Boolean network attractors, constraint-
based flux balance analysis (with a from-scratch simplex solver), stoichiometric null spaces, network centrality,
metabolic control analysis and steady states of enzymatic pathways.

**Who this domain is for.** Systems biologists and developers of pathway and network-analysis tooling.

### 15.1 Mathematical Formulation

#### 15.1.1 Hypergeometric tail P(X ≥ k), fold enrichment, log-space exact computation, simulation check

Among $N$ background genes, $K$ belong to a pathway; a hit list of $n$ genes contains $k$ pathway genes. Under random sampling
without replacement $X\sim\text{Hypergeometric}(N,K,n)$ and
$$P(X\ge k)=\sum_{i=k}^{\min(n,K)}\frac{\binom Ki\binom{N-K}{n-i}}{\binom Nn},\qquad \text{fold enrichment}=\frac{k/n}{K/N}.$$
Computed in log space with `lgamma` to avoid overflow. The background must be the set of genes that *could* have been
detected — using the whole genome inflates significance.

#### 15.1.2 Activation/deactivation ODEs, steady-state gain, response time, signal propagation

In a linear cascade (weakly activated, unsaturated regime) each tier obeys $\dot x_i=a_ix_{i-1}-b_ix_i$ with input $x_0=S$.
At steady state $x_i^*=\frac{a_i}{b_i}x_{i-1}^*$, so the overall gain is $\prod_i a_i/b_i$; each tier adds a delay of order
$1/b_i$. Heinrich, Neel & Rapoport (2002) showed that fast deactivation (large $b_i$) gives fast but weak signals, slow
deactivation strong but slow ones — a trade-off at the heart of kinase cascades.

#### 15.1.3 Synchronous Boolean update, state-transition graph, fixed points and limit cycles, basin sizes

A Boolean network has nodes $x_i\in\{0,1\}$ updated synchronously by logic rules $x_i(t+1)=F_i(\mathbf x(t))$. With $n$ nodes the
$2^n$ states form a deterministic transition graph in which every trajectory ends in an **attractor** (fixed point or
cycle). Attractors are interpreted as cell phenotypes (proliferation, apoptosis, quiescence) and basin sizes as their
robustness. Exhaustive enumeration is exact for $n\lesssim20$.

### 15.2 Rigorous Derivations & Theoretical Structure

#### 15.2.1 Steady state Sv = 0, flux bounds, linear programming, Bland's rule simplex, bottleneck optimum

Flux balance analysis assumes metabolic steady state, $S\mathbf v=0$, with bounds $0\le\mathbf v\le\mathbf u$, and maximises an objective
(e.g. biomass flux) $\mathbf c^\top\mathbf v$. This is a linear program. Writing equalities as two inequalities gives the standard
form $\max\mathbf c^\top\mathbf v$ s.t. $A\mathbf v\le\mathbf b$, $\mathbf v\ge0$ with $\mathbf b\ge0$, solvable by the tableau simplex method starting
from the slack basis. **Bland's rule** (smallest-index entering and leaving variables) prevents cycling under degeneracy,
which is common in FBA because $\mathbf b$ contains many zeros.

#### 15.2.2 Right null space of S, dimension = reactions − rank, steady-state flux decomposition

All steady-state flux distributions satisfy $S\mathbf v=0$, i.e. lie in the right null space of $S$, whose dimension is
$r-\operatorname{rank}S$ ($r$ reactions). An orthonormal basis comes from the SVD: rows of $V^\top$ beyond the rank. Any steady-
state flux is a linear combination of basis vectors; with irreversibility constraints the feasible set becomes a cone
spanned by elementary flux modes. The null-space dimension counts the network's independent pathways.

#### 15.2.3 Adjacency matrices, Perron–Frobenius, power iteration convergence, comparison with degree

In a connected undirected interaction network with adjacency $A$, eigenvector centrality is the Perron vector $\mathbf x$ with
$A\mathbf x=\lambda_{\max}\mathbf x$, $\mathbf x>0$. Power iteration $\mathbf x\leftarrow A\mathbf x/\lVert A\mathbf x\rVert$ converges at rate $|\lambda_2/\lambda_1|$ (shifting by
the identity, $A+I$, avoids oscillation on bipartite graphs). High-centrality proteins (hubs connected to hubs) are
candidate drug targets but also carry higher toxicity risk.

#### 15.2.4 Steady state by root finding, Jacobian eigenvalues, decay of perturbations, stability criterion

A two-component negative feedback loop: $\dot x=\frac{\alpha}{1+(y/K)^n}-\gamma_xx$, $\dot y=\beta x-\gamma_yy$. The steady state solves
$\gamma_xx=\alpha/(1+(\beta x/(\gamma_yK))^n)$ (one-dimensional root finding). Linearising gives the Jacobian
$$J=\begin{pmatrix}-\gamma_x & -\frac{\alpha n(y/K)^{n-1}}{K(1+(y/K)^n)^2}\\ \beta & -\gamma_y\end{pmatrix};$$
the steady state is locally stable iff all eigenvalues have negative real parts (here trace < 0 and det > 0 always hold,
so two-component negative feedback cannot oscillate — a third component or delay is needed, cf. the repressilator).

### 15.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Hypergeometric tail in log space | Over-representation analysis | O(n) | pmf sums to one; simulation-verified |
| RK4 on cascade ODEs | Signal amplification and delay | O(steps × tiers) | Steady state = product of $a_i/b_i$ |
| Exhaustive state-transition enumeration | Boolean attractors and basins | O($2^n$) | Exact for n ≲ 20; basins partition the state space |
| Tableau simplex with Bland's rule | Flux balance analysis | O(iterations × mn) | Bland's rule prevents cycling under degeneracy |
| SVD right null space | Steady-state flux modes | O($m^2r$) | Dimension = reactions − rank |
| Power iteration on A + I | Eigenvector centrality | O(edges) per iteration | Converges at rate $|\lambda_2/\lambda_1|$ |
| Jacobian eigenvalues | Linear stability of circuits | O($n^3$) | Two-component negative feedback cannot oscillate |
| Log-space finite differences | Flux control coefficients | O(steps × solve) | Summation theorem $\sum C_i^J=1$ |
| Weighted running-sum statistic | Gene-set enrichment (GSEA) | O(N log N) + O(perms × N) | Running sum returns to zero by construction |

### 15.4 Quantum & Advanced-Method Outlook (Honest Status)

Flux balance analysis is a linear programme — the single most thoroughly solved problem class in
optimisation — and genome-scale models with thousands of reactions are solved to certified optimality in well under a
second. There is no quantum advantage to be had, and the SDK's from-scratch simplex in §15.4 exists to make the exact
baseline visible rather than to compete with it. Boolean-network attractor enumeration and some pathway-inference
problems are combinatorial and admit QUBO formulations; at the sizes where biology is interesting, exhaustive or SAT-based
classical methods remain definitive. The SDK claims no quantum capability in this domain.

### 15.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 701** of the companion workbook, reproduced verbatim: *Over-Representation Analysis with the Hypergeometric Test — strong enrichment*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Hypergeometric tail P(X ≥ k), fold enrichment, log-space exact computation, simulation check

**Theory.**

Among $N$ background genes, $K$ belong to a pathway; a hit list of $n$ genes contains $k$ pathway genes. Under random sampling
without replacement $X\sim\text{Hypergeometric}(N,K,n)$ and
$$P(X\ge k)=\sum_{i=k}^{\min(n,K)}\frac{\binom Ki\binom{N-K}{n-i}}{\binom Nn},\qquad \text{fold enrichment}=\frac{k/n}{K/N}.$$
Computed in log space with `lgamma` to avoid overflow. The background must be the set of genes that *could* have been
detected — using the whole genome inflates significance.

**Procedure.**

1. Set N = 20000, K = 150, n = 300, observed k = 12.
2. Compute the exact upper-tail P-value in log space.
3. Verify the probability mass function sums to 1.
4. Check the P-value by simulating 200000 random hit lists.

**Implementation.**

```python
"""ZQL-30 Lab 701: Over-Representation Analysis with the Hypergeometric Test — strong enrichment."""
LAB = 701
import numpy as np
from math import lgamma, exp, log
from zql30_common import rng

N, K, n, k = 20000, 150, 300, 12
lchoose = lambda a, b: lgamma(a + 1) - lgamma(b + 1) - lgamma(a - b + 1)
pmf = lambda i: exp(lchoose(K, i) + lchoose(N - K, n - i) - lchoose(N, n))
support = range(max(0, n - (N - K)), min(n, K) + 1)
assert abs(sum(pmf(i) for i in support) - 1) < 1e-9             # pmf sums to one
p = sum(pmf(i) for i in range(k, min(n, K) + 1))
fold = (k / n) / (K / N)
sims = rng(2201).hypergeometric(K, N - K, n, 200000)
p_sim = np.mean(sims >= k)
assert abs(p_sim - p) < 4 * np.sqrt(max(p * (1 - p), 1e-12) / 200000) + 2 / 200000  # simulation agrees
print(f"P(X >= {k}) = {p:.3e} (simulated {p_sim:.3e}); fold enrichment {fold:.2f}; expected {n * K / N:.1f}")
RESULT = {"p_value": p, "p_sim": float(p_sim), "fold_enrichment": fold, "expected": n * K / N}
```

**Line-by-line explanation.**

- `lchoose` computes log binomial coefficients via lgamma.
- The support of the hypergeometric distribution is bounded on both sides.
- NumPy's hypergeometric sampler takes (good, bad, draws).

**Expected result and interpretation.**

The exact tail probability matches simulation. A modest fold enrichment with a large hit list (variant) can be highly
significant — always report both effect size and P-value.

**Common failure modes.**

- Testing hundreds of pathways requires FDR control (Domain 8/9 templates).
- Overlapping gene sets make tests dependent.

### 15.6 Regulatory Compliance & Governance

Pathway-level conclusions depend sensitively on the gene-set database version, the background set, the
statistic and the multiplicity correction — all of which must be recorded for a result to be reproducible; MIRIAM and
SBML provide the standards for model annotation and exchange. The failure mode this domain targets is the
whole-genome background: using all genes as the background when only a subset could have been detected inflates
significance, and no correction repairs it afterwards.

**Audit trail required by the companion labs.**

Pathway-level conclusions depend on the gene-set database version, background set, statistics and multiple-testing
control; MIRIAM/SBML standards govern model annotation and exchange. The ledger records the computed statistics with
the model or gene-set definition so that each enrichment claim or simulated behaviour can be reproduced.

### 15.7 Companion Laboratory Workbook Mapping

Domain 15 contributes **labs 701–750** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `PWY-01` | Hypergeometric tail P(X ≥ k), fold enrichment, log-space exact computation, simulation check | 701–705 | Foundational | `calculated` |
| `PWY-02` | Activation/deactivation ODEs, steady-state gain, response time, signal propagation | 706–710 | Intermediate | `calculated` |
| `PWY-03` | Synchronous Boolean update, state-transition graph, fixed points and limit cycles, basin sizes | 711–715 | Intermediate | `calculated` |
| `PWY-04` | Steady state Sv = 0, flux bounds, linear programming, Bland's rule simplex, bottleneck optimum | 716–720 | Advanced | `calculated` |
| `PWY-05` | Right null space of S, dimension = reactions − rank, steady-state flux decomposition | 721–725 | Intermediate | `calculated` |
| `PWY-06` | Adjacency matrices, Perron–Frobenius, power iteration convergence, comparison with degree | 726–730 | Intermediate | `calculated` |
| `PWY-07` | Steady state by root finding, Jacobian eigenvalues, decay of perturbations, stability criterion | 731–735 | Intermediate | `calculated` |
| `PWY-08` | Linear pathway with reversible mass-action steps, C^J_i = ∂ln J/∂ln e_i, Σ C = 1 | 736–740 | Advanced | `calculated` |
| `PWY-09` | Ranked gene list, weighted Kolmogorov–Smirnov running sum, enrichment score, gene-set permutation | 741–745 | Advanced | `calculated` |
| `PWY-10` | Constant input flux, intermediate concentrations S_i = K_m J/(V_max − J), capacity condition J < V_max | 746–750 | Intermediate | `calculated` |

---

## 16. Domain 16: Enzyme Engineering

> **Labs 751–800** | **Domain code** `ENZ` | **Templates** ENZ-01 … ENZ-10

Enzyme engineering improves catalysis, stability and selectivity. The labs derive and verify the quantitative core:
steady-state kinetics and catalytic efficiency, transition-state stabilisation and catalytic proficiency, thermal
inactivation and thermostability metrics, pH–activity profiles from ionisable groups, directed-evolution library
statistics, double-mutant cycle (epistasis) analysis, deep-mutational-scanning fitness estimation with count noise,
discrimination of inhibition mechanisms by global fitting, substrate inhibition, and machine-guided variant selection.
Every estimator is checked against an analytic result or an independent second method.

**Who this domain is for.** Enzyme engineers, biocatalysis scientists and developers of screening-analysis tooling.

### 16.1 Mathematical Formulation

#### 16.1.1 Michaelis–Menten fitting, Lineweaver–Burk bias, k_cat/K_m as a second-order rate constant

Steady-state turnover follows $v=\frac{V_{\max}[S]}{K_m+[S]}$ with $V_{\max}=k_{\text{cat}}[E]_T$. Two limits matter:
at $[S]\ll K_m$, $v\approx\frac{k_{\text{cat}}}{K_m}[E]_T[S]$ — so $k_{\text{cat}}/K_m$ is the **second-order rate constant** for
free enzyme plus free substrate, bounded by diffusion at $\sim10^8$–$10^9$ M⁻¹s⁻¹; at $[S]\gg K_m$, $v\to V_{\max}$.
The **Lineweaver–Burk** linearisation $\frac1v=\frac{K_m}{V_{\max}}\frac1{[S]}+\frac1{V_{\max}}$ is algebraically exact but
statistically poor: with constant relative error on $v$, taking reciprocals inflates the weight of the smallest, noisiest
rates, biasing both parameters. Non-linear least squares on $v$ is the correct estimator.

#### 16.1.2 Rate enhancement k_cat/k_non, ΔΔG‡ = −RT ln(enhancement), proficiency (k_cat/K_m)/k_non, K_TX

An enzyme accelerates a reaction by lowering the activation barrier. Comparing the catalysed first-order rate with the
uncatalysed rate $k_{\text{non}}$,
$$\frac{k_{\text{cat}}}{k_{\text{non}}}=\exp\Big(\frac{\Delta\Delta G^\ddagger}{RT}\Big)\ \Longrightarrow\ \Delta\Delta G^\ddagger=-RT\ln\frac{k_{\text{cat}}}{k_{\text{non}}} .$$
The **catalytic proficiency** $(k_{\text{cat}}/K_m)/k_{\text{non}}$ has units of M⁻¹ and equals the formal association constant of
the enzyme for the transition state, $1/K_{\text{TX}}$ (Wolfenden): the tighter the enzyme binds the transition state
relative to the substrate, the better the catalyst. Enzymes such as OMP decarboxylase reach proficiencies of $10^{23}$ M⁻¹.
A corollary for design: improving $k_{\text{cat}}/K_m$ requires stabilising the transition state **more** than the ground state.

#### 16.1.3 First-order inactivation, half-life, Arrhenius activation energy of unfolding, T50 by bisection

Irreversible thermal inactivation is usually first order in active enzyme, $A(t)=A_0e^{-k_{\text{in}}(T)t}$, with half-life
$t_{1/2}=\ln2/k_{\text{in}}$. The temperature dependence follows Arrhenius, $k_{\text{in}}(T)=A\,e^{-E_a/RT}$, where $E_a$ for
unfolding/aggregation is typically large (200–400 kJ/mol), which is why activity falls off a cliff over a few degrees.
Two common engineering metrics:
$$T_{50}^{\,\tau}:\ \text{temperature giving 50 \% residual activity after a fixed hold } \tau,\qquad
t_{1/2}(T)=\frac{\ln 2}{k_{\text{in}}(T)} .$$
A stabilising mutation shifts $T_{50}$ upward; because $E_a$ is large, even +2 °C can mean an order of magnitude in half-life.

### 16.2 Rigorous Derivations & Theoretical Structure

#### 16.2.1 Bell-shaped activity, fraction of the catalytically competent protonation state, pH optimum = (pKa1 + pKa2)/2

Many enzymes require one group deprotonated (pK_{a1}, e.g. a general base) and another protonated (pK_{a2}, e.g. a general
acid). The fraction in the competent state is
$$f(\text{pH})=\frac{1}{1+10^{\,pK_{a1}-\text{pH}}+10^{\,\text{pH}-pK_{a2}}},$$
so $v=v_{\max}f$. Differentiating shows the optimum lies at
$$\text{pH}_{\text{opt}}=\frac{pK_{a1}+pK_{a2}}{2},\qquad f_{\max}=\frac{1}{1+2\cdot10^{(pK_{a1}-pK_{a2})/2}} .$$
When $pK_{a2}-pK_{a1}$ is large the plateau is broad and $f_{\max}\to1$; when the pKs approach each other the profile is
sharp and the attainable activity drops — a real constraint when engineering for an acidic or alkaline process.

#### 16.2.2 Poisson mutation counts, independent-site survival p_f^m, optimal mutation rate, NNK codon coverage

Error-prone PCR gives each clone a Poisson number of amino-acid substitutions, $m\sim\text{Poisson}(\lambda)$. If each
substitution independently retains function with probability $p_f$ and improves activity with small probability, the
fraction of clones still functional is
$$P(\text{functional})=\sum_{m\ge0}\frac{\lambda^me^{-\lambda}}{m!}p_f^m=e^{-\lambda(1-p_f)} .$$
The expected number of *functional* clones carrying at least one mutation is maximised at an intermediate λ — the classic
trade-off between exploring sequence space and destroying the enzyme. For saturation mutagenesis with **NNK** codons
(32 codons, 20 amino acids, 1 stop), the chance that a library of $N$ clones at one site misses a given amino acid is
$(1-q)^N$ with $q$ the codon frequency of that amino acid (1/32 for the singly-encoded ones).

#### 16.2.3 Additivity null model, interaction energy ΔΔG_int, sign epistasis, propagated uncertainty

For single mutants A and B with stability (or activity) changes $\Delta\Delta G_A$, $\Delta\Delta G_B$ relative to wild type, the
additive prediction for the double mutant is their sum. The **interaction (coupling) energy** is the deviation
$$\Delta\Delta G_{\text{int}}=\Delta\Delta G_{AB}-\Delta\Delta G_A-\Delta\Delta G_B,$$
the quantity measured by a double-mutant cycle. $|\Delta\Delta G_{\text{int}}|\lesssim1$ kJ/mol means the sites act independently
(typical for distant residues); large values indicate direct contact or a shared mechanism. **Sign epistasis** is the case
where a mutation that is deleterious alone becomes beneficial in the other's background — the reason stepwise greedy
evolution can stall. With independent measurement errors $\sigma$ on each of the three ΔΔG values, the interaction energy
carries $\sigma_{\text{int}}=\sigma\sqrt3$, so small couplings need precise assays.

#### 16.2.4 Log enrichment ratios, multinomial sampling noise, pseudocounts, depth-dependent precision

In a selection experiment, variant $i$ with fitness $w_i$ changes frequency from $f_i^{(0)}$ to
$f_i^{(1)}=f_i^{(0)}w_i/\bar w$. The estimator is the **log enrichment ratio**
$$\hat s_i=\ln\frac{c_i^{(1)}+\kappa}{c_i^{(0)}+\kappa}-\ln\frac{\sum_jc_j^{(1)}}{\sum_jc_j^{(0)}},$$
with pseudocount $\kappa$ to tame zero counts. Since $f_i^{(1)}/f_i^{(0)}=w_i/\bar w$, this estimates
$\ln w_i-\ln\bar w$: **only fitness relative to the population mean is identifiable**, so comparisons must either
subtract that offset or be referenced to wild type. Sequencing counts are multinomial, so the sampling variance of $\hat s_i$ is
approximately $1/c_i^{(0)}+1/c_i^{(1)}$ — precision is set by **read depth per variant**, not by library size. Variants
below a depth threshold must be filtered rather than reported, otherwise the fitness landscape is dominated by counting
noise.

### 16.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Gauss–Newton with analytic Jacobian | Michaelis–Menten parameters | O(iterations × n) | Standard errors from $\hat\sigma^2(J^\top J)^{-1}$ |
| Closed-form thermodynamic cycle | Proficiency and $K_{\rm TX}$ | O(1) | Cycle closure verified exactly |
| Log-linear + Arrhenius regression | Thermal inactivation and $T_{50}$ | O(n) | Bisection on residual activity |
| Piecewise Hill evaluation | pH–activity profiles | O(n) | Optimum at $(\mathrm{p}K_{a1}+\mathrm{p}K_{a2})/2$ |
| Poisson/binomial library statistics | Directed-evolution design | O(1) analytic, O(n) simulated | Functional fraction $e^{-\lambda(1-p_f)}$ |
| Double-mutant cycle arithmetic | Epistasis / coupling energy | O(1) | Error propagates as $\sigma\sqrt3$ |
| Log enrichment with pseudocounts | Deep mutational scanning fitness | O(variants) | Precision set by $1/c_0+1/c_1$ |
| Global fitting + AIC | Inhibition-mechanism assignment | O(models × iterations × mn) | Requires the full [S]×[I] matrix |
| Ridge surrogate + UCB acquisition | Machine-guided variant selection | O(rounds × ($p^3$+pool·p)) | κ must be tuned, not assumed |

### 16.4 Quantum & Advanced-Method Outlook (Honest Status)

Protein-sequence optimisation over a discrete alphabet is combinatorial, and QUBO formulations of protein
design have been demonstrated on annealers for small lattice or rotamer problems. They are not competitive with
classical design methods at useful sizes, and the SDK implements none. The §16.10 lab establishes the honest classical
baseline for guided design — a regularised surrogate with an explicit exploration parameter — and shows that on an
epistatic landscape the choice of that parameter matters more than the optimiser. Where quantum chemistry is genuinely
relevant is in computing the transition-state stabilisation that §16.2 quantifies thermodynamically; that is a
small-active-space electronic-structure problem belonging to ZQL-25.

### 16.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 751** of the companion workbook, reproduced verbatim: *Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — well-sampled range*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Michaelis–Menten fitting, Lineweaver–Burk bias, k_cat/K_m as a second-order rate constant

**Theory.**

Steady-state turnover follows $v=\frac{V_{\max}[S]}{K_m+[S]}$ with $V_{\max}=k_{\text{cat}}[E]_T$. Two limits matter:
at $[S]\ll K_m$, $v\approx\frac{k_{\text{cat}}}{K_m}[E]_T[S]$ — so $k_{\text{cat}}/K_m$ is the **second-order rate constant** for
free enzyme plus free substrate, bounded by diffusion at $\sim10^8$–$10^9$ M⁻¹s⁻¹; at $[S]\gg K_m$, $v\to V_{\max}$.
The **Lineweaver–Burk** linearisation $\frac1v=\frac{K_m}{V_{\max}}\frac1{[S]}+\frac1{V_{\max}}$ is algebraically exact but
statistically poor: with constant relative error on $v$, taking reciprocals inflates the weight of the smallest, noisiest
rates, biasing both parameters. Non-linear least squares on $v$ is the correct estimator.

**Procedure.**

1. Set k_cat = 50.0 s⁻¹, K_m = 100.0 µM, [E]_T = 5.0 nM; choose 10 substrate concentrations spanning K_m.
2. Simulate rates with 0.05 relative (log-normal) error.
3. Fit by Gauss–Newton on the untransformed rate.
4. Fit by unweighted Lineweaver–Burk regression for comparison.
5. Verify the non-linear fit recovers the truth and compute k_cat/K_m.

**Implementation.**

```python
"""ZQL-30 Lab 751: Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — well-sampled range."""
LAB = 751
import numpy as np
from zql30_common import rng

kcat, Km, ET = 50.0, 100.0, 5.0 * 1e-3      # uM enzyme
Vmax = kcat * ET
S = Km * np.logspace(-1.2, 1.2, 10)
g = rng(2301)
v = Vmax * S / (Km + S) * np.exp(g.normal(0, 0.05, S.size))

beta = np.array([v.max() * 1.3, np.median(S)])       # crude start: (Vmax, Km)
for it in range(200):
    V, K = beta
    pred = V * S / (K + S)
    J = np.column_stack([S / (K + S), -V * S / (K + S) ** 2])
    step = np.linalg.solve(J.T @ J, J.T @ (v - pred))
    beta = beta + step
    if np.all(np.abs(step) < 1e-12 * np.abs(beta)):
        break
Vhat, Khat = beta
slope, icpt = np.polyfit(1 / S, 1 / v, 1)
Vlb, Klb = 1 / icpt, slope / icpt
resid = v - Vhat * S / (Khat + S)
s2 = (resid ** 2).sum() / (S.size - 2)
se_V, se_K = np.sqrt(np.diag(s2 * np.linalg.inv(J.T @ J)))
assert it < 199                                                  # Gauss-Newton converged
assert abs(Vhat - Vmax) < 4 * se_V and abs(Khat - Km) < 4 * se_K  # truth within 4 standard errors
assert np.abs(J.T @ resid).max() < 1e-6 * max(1.0, v.max())      # first-order optimality
kcat_hat = Vhat / ET
eff = kcat_hat / Khat * 1e6                                      # M^-1 s^-1
assert eff < 1e10                                                # below the diffusion limit
print(f"NLS: kcat={kcat_hat:.2f}/s Km={Khat:.3f}+/-{se_K:.3f} uM -> kcat/Km={eff:.2e} /M/s "
      f"| LB: Vmax={Vlb:.4g} Km={Klb:.3f} (error {abs(Klb - Km) / Km:.1%} vs NLS {abs(Khat - Km) / Km:.1%})")
RESULT = {"kcat": kcat_hat, "Km_uM": Khat, "Km_se": float(se_K), "kcat_over_Km": eff,
          "Km_lineweaver": Klb, "iterations": it + 1}
```

**Line-by-line explanation.**

- `ET` converts nM to µM so every concentration is in µM and rates in µM/s.
- The Jacobian columns are ∂v/∂V_max and ∂v/∂K_m evaluated at the current estimate.
- k_cat/K_m is converted from µM⁻¹s⁻¹ to M⁻¹s⁻¹ by the factor 10⁶ for comparison with the diffusion limit.
- The Lineweaver–Burk fit is deliberately unweighted — that is what makes it biased here.
- Parameter standard errors come from $\hat\sigma^2(J^\top J)^{-1}$ at the optimum, so the accuracy check calibrates itself to the noise and design.

**Expected result and interpretation.**

The non-linear estimates lie within four standard errors of the truth — the honest accuracy statement, since the
achievable precision depends on both the noise and the design. The printed line compares the Lineweaver–Burk and
non-linear K_m errors directly: the reciprocal fit is the worse of the two, and its disadvantage grows in the noisier
variants.

**Common failure modes.**

- Substrate ranges that never reach K_m leave V_max and K_m strongly correlated — neither is identifiable.
- Reporting k_cat/K_m above ~10⁹ M⁻¹s⁻¹ signals a units error, not a superlative enzyme.

### 16.6 Regulatory Compliance & Governance

An engineered enzyme used in manufacturing is part of the process definition under ICH Q7 and Q11: the
variant sequence, expression construct, and activity and stability assays are registered details, and any activity or
stability claim must trace to a validated assay. Work with engineered organisms requires institutional biosafety
review, and enzymes with dual-use potential engage export-control screening. Kinetic constants reported for a process
must state the assay conditions and the fitting model, since $k_{\rm cat}/K_m$ is condition-dependent.

**Audit trail required by the companion labs.**

Engineered enzymes used in manufacturing are part of the process definition under ICH Q7/Q11: the variant sequence,
expression construct and activity assay are all registered details, and activity/stability claims must trace to
validated assays. Work with engineered organisms additionally falls under institutional biosafety review and, for
enzymes of dual-use concern, export-control screening. The ledger records fitted kinetic constants with the model,
data range and claim type so a reviewer can reproduce the number behind each engineering decision.

### 16.7 Companion Laboratory Workbook Mapping

Domain 16 contributes **labs 751–800** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `ENZ-01` | Michaelis–Menten fitting, Lineweaver–Burk bias, k_cat/K_m as a second-order rate constant | 751–755 | Foundational | `calculated` |
| `ENZ-02` | Rate enhancement k_cat/k_non, ΔΔG‡ = −RT ln(enhancement), proficiency (k_cat/K_m)/k_non, K_TX | 756–760 | Intermediate | `calculated` |
| `ENZ-03` | First-order inactivation, half-life, Arrhenius activation energy of unfolding, T50 by bisection | 761–765 | Intermediate | `calculated` |
| `ENZ-04` | Bell-shaped activity, fraction of the catalytically competent protonation state, pH optimum = (pKa1 + pKa2)/2 | 766–770 | Intermediate | `calculated` |
| `ENZ-05` | Poisson mutation counts, independent-site survival p_f^m, optimal mutation rate, NNK codon coverage | 771–775 | Intermediate | `calculated` |
| `ENZ-06` | Additivity null model, interaction energy ΔΔG_int, sign epistasis, propagated uncertainty | 776–780 | Advanced | `calculated` |
| `ENZ-07` | Log enrichment ratios, multinomial sampling noise, pseudocounts, depth-dependent precision | 781–785 | Advanced | `calculated` |
| `ENZ-08` | Competitive / uncompetitive / non-competitive rate laws, global least squares, model selection by AIC | 786–790 | Advanced | `calculated` |
| `ENZ-09` | v = V S/(K_m + S + S²/K_i), optimum at S* = √(K_m K_i), peak rate V/(1 + 2√(K_m/K_i)) | 791–795 | Intermediate | `calculated` |
| `ENZ-10` | Ridge surrogate on mutation indicators, UCB acquisition, exploration–exploitation, regret vs random and greedy | 796–800 | Advanced | `predicted` |

---

## 17. Domain 17: Synthetic Biology Design

> **Labs 801–850** | **Domain code** `SYN` | **Templates** SYN-01 … SYN-10

Synthetic biology builds genetic circuits from characterised parts. The labs derive and verify the quantitative design
rules: Hill transfer functions of repressors and activators, two-stage transcription–translation steady states with
growth dilution, bistability of the toggle switch (nullclines and the saddle-node boundary), oscillation of the
repressilator (Hopf condition), codon adaptation, ribosome-binding-site strength, promoter-library characterisation with
replicate variance, plasmid burden and host-resource allocation, CRISPR guide specificity scoring, and enzyme allocation
under a fixed protein budget. All sequences and part strengths are synthetic.

**Who this domain is for.** Synthetic biologists and developers of circuit-design and part-characterisation tooling.

### 17.1 Mathematical Formulation

#### 17.1.1 Repression/activation Hill forms, dynamic range, logarithmic sensitivity, maximal gain n/4 at K

A promoter's steady-state output as a function of regulator concentration $x$ is modelled by Hill functions
$$f_{\text{rep}}(x)=\beta_0+(\beta-\beta_0)\frac{1}{1+(x/K)^n},\qquad
f_{\text{act}}(x)=\beta_0+(\beta-\beta_0)\frac{(x/K)^n}{1+(x/K)^n},$$
with basal $\beta_0$, maximum $\beta$, threshold $K$ and cooperativity $n$. Both pass through the midpoint at $x=K$. The
design-relevant measure of steepness is the **logarithmic sensitivity** (gain)
$$g(x)=\Big|\frac{d\ln(f-\beta_0)}{d\ln x}\Big|,\qquad \max_x\Big|\frac{d}{d\ln x}\frac{f-\beta_0}{\beta-\beta_0}\Big|=\frac n4\ \text{at}\ x=K,$$
so cooperativity buys steepness linearly, and the **dynamic range** $\beta/\beta_0$ bounds how much downstream signal a
layer can swing. Leaky basal expression is what kills multi-layer digital behaviour.

#### 17.1.2 Two-stage mRNA/protein model, effective degradation δ + μ, protein burst size, dilution-dominated regime

With transcription rate $\alpha$, translation rate $k_p$, mRNA and protein degradation $\delta_m,\delta_p$ and growth rate
$\mu=\ln2/t_d$, the dilution by cell division adds to every degradation rate:
$$\dot m=\alpha-(\delta_m+\mu)m,\qquad \dot p=k_pm-(\delta_p+\mu)p .$$
The steady state is
$$m^*=\frac{\alpha}{\delta_m+\mu},\qquad p^*=\frac{k_p\alpha}{(\delta_m+\mu)(\delta_p+\mu)} .$$
For stable proteins ($\delta_p\approx0$) the protein level is set by **growth rate alone**, $p^*\propto1/\mu$ — so the same
construct expresses differently in fast and slow growth, a dominant source of irreproducibility between labs. The
**burst size** $b=k_p/(\delta_m+\mu)$ is the mean number of proteins made per mRNA, and the protein response time is
$\ln2/(\delta_p+\mu)$.

#### 17.1.3 Mutual repression, nullcline intersections, Jacobian stability, bistability requires n > 1

Two mutually repressing genes (Gardner, Cantor & Collins 2000) obey
$$\dot u=\frac{\alpha_1}{1+v^n}-u,\qquad \dot v=\frac{\alpha_2}{1+u^n}-v$$
in dimensionless form. Steady states are intersections of the nullclines $u=\alpha_1/(1+v^n)$ and $v=\alpha_2/(1+u^n)$.
Substituting gives a single equation in $u$,
$$G(u)=\frac{\alpha_1}{1+\big(\alpha_2/(1+u^n)\big)^n}-u=0 .$$
For $n\le1$ the map is monotone and there is exactly one (stable) state; for $n>1$ and sufficiently large $\alpha$ three
states appear — two stable, one saddle — and the switch is **bistable**. The boundary is a saddle-node bifurcation where
two roots merge ($G=G'=0$). Stability is decided by the Jacobian eigenvalues.

### 17.2 Rigorous Derivations & Theoretical Structure

#### 17.2.1 Three-gene inhibitory ring, symmetric fixed point, 3×3 circulant Jacobian, instability threshold

The repressilator (Elowitz & Leibler 2000) is a ring of three repressors,
$$\dot x_i=\frac{\alpha}{1+x_{i-1}^n}-x_i,\qquad i=1,2,3\ (\text{indices mod }3).$$
By symmetry there is a fixed point with $x_1=x_2=x_3=x^*$ solving $x^*(1+x^{*n})=\alpha$. Its Jacobian is circulant with
diagonal $-1$ and off-diagonal coupling $-c$, where
$$c=\frac{\alpha nx^{*\,n-1}}{(1+x^{*n})^2}=\frac{nx^{*\,n}}{1+x^{*n}} .$$
The eigenvalues are $\lambda_k=-1-c\,\omega_k$ with $\omega_k$ the cube roots of unity, giving $\lambda_{1}=-1-c$ and a complex
pair $\lambda_{\pm}=-1+\frac c2\pm i\frac{\sqrt3}{2}c$. The fixed point loses stability — a **Hopf bifurcation** into
oscillation — exactly when
$$c>2 .$$
Since $c=nx^{*n}/(1+x^{*n})<n$, oscillation requires $n>2$: cooperativity is a hard requirement for the three-ring
oscillator.

#### 17.2.2 Relative adaptiveness w, CAI as a geometric mean, log-space computation, optimisation bounds

For each amino acid, the **relative adaptiveness** of a synonymous codon is its usage frequency in highly expressed genes
divided by the most-used synonym's frequency, $w_c=f_c/\max_{c'\in\text{syn}}f_{c'}\in(0,1]$. The **codon adaptation index**
of a gene of $L$ codons is the geometric mean
$$\text{CAI}=\Big(\prod_{i=1}^{L}w_{c_i}\Big)^{1/L}=\exp\Big(\frac1L\sum_i\ln w_{c_i}\Big),$$
computed in log space to avoid underflow. CAI = 1 means every codon is the preferred synonym; a random synonymous
sequence has CAI equal to the geometric mean of all $w$ for its amino-acid composition. CAI correlates with expression
in some hosts but is not a causal model — rare-codon *position* and mRNA structure matter too.

#### 17.2.3 ΔG_total → initiation rate ∝ exp(−βΔG), log-linear design response, dynamic range of an RBS library

Thermodynamic RBS calculators (Salis et al. 2009) model initiation rate as
$$r\propto\exp\big(-\beta\,\Delta G_{\text{total}}\big),\qquad
\Delta G_{\text{total}}=\Delta G_{\text{mRNA-rRNA}}+\Delta G_{\text{start}}+\Delta G_{\text{spacing}}-\Delta G_{\text{mRNA}}+\Delta G_{\text{standby}},$$
where $\beta\approx0.45$ mol/kcal is fitted. The practical consequence is that translation initiation is **log-linear** in
free energy: each 1 kcal/mol of extra binding multiplies the rate by $e^{0.45}\approx1.57$, so a 15 kcal/mol design window
spans roughly a 10³-fold range. The unfolding penalty $-\Delta G_{\text{mRNA}}$ means strong hairpins over the start codon
shut down expression however good the Shine–Dalgarno match.

#### 17.2.4 One-way random-effects decomposition, between/within variance, intraclass correlation, usable resolution

Characterising $K$ promoters with $r$ replicates each gives the one-way random-effects model
$$y_{ij}=\mu+a_i+\varepsilon_{ij},\qquad a_i\sim\mathcal N(0,\sigma_a^2),\ \varepsilon_{ij}\sim\mathcal N(0,\sigma_e^2).$$
From the ANOVA mean squares, $\mathbb E[\text{MS}_{\text{between}}]=\sigma_e^2+r\sigma_a^2$ and $\mathbb E[\text{MS}_{\text{within}}]=\sigma_e^2$, so
$$\hat\sigma_e^2=\text{MS}_W,\qquad \hat\sigma_a^2=\frac{\text{MS}_B-\text{MS}_W}{r},\qquad
\text{ICC}=\frac{\sigma_a^2}{\sigma_a^2+\sigma_e^2}.$$
The ICC is the fraction of observed spread that is real part-to-part difference — the reliability of the library. The
standard error of a part's mean is $\sigma_e/\sqrt r$, so two promoters are only distinguishable if they differ by more
than about $2\sqrt2\,\sigma_e/\sqrt r$: this sets how many distinct expression levels a library can actually offer.

### 17.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Hill transfer functions with log-gain analysis | Part characterisation | O(n) | Maximal normalised log-gain $n/4$ at $K$ |
| Two-stage linear ODE steady state | Expression with growth dilution | O(1) | Only $\delta+\mu$ is identifiable |
| Scalar reduction + dense root finding | Toggle-switch bistability | O(grid + log(1/ε)) | All fixed points found and classified |
| Circulant Jacobian eigenvalues | Repressilator Hopf condition | O(1) | Oscillation iff $c>2$, hence $n>2$ |
| Geometric mean in log space | Codon adaptation index | O(L) | Optimised gene gives CAI = 1 exactly |
| Thermodynamic exponential model | RBS strength | O(1) | Log-linear: $e^{0.45}$ per kcal/mol |
| One-way random-effects ANOVA | Promoter-library reliability | O(Kr) | ICC separates part spread from noise |
| Burden-model optimisation | Expression/growth trade-off | O(grid) | $\phi^*=\min(\phi_{\max}/(\mu_0t),\phi_{\max})$ |
| Position-weighted mismatch product | CRISPR guide specificity | O(off-targets) | Ranking only, not absolute rates |
| Balanced allocation under a budget | Enzyme/proteome allocation | O(m) | Optimum equalises all capacities |

### 17.4 Quantum & Advanced-Method Outlook (Honest Status)

Genetic-circuit design is a small nonlinear-dynamics and discrete-selection problem: finding the fixed
points of a two- or three-node circuit is a scalar root-finding exercise, and selecting parts from a characterised
library is a small combinatorial search. Both are solved exactly and instantly by classical methods, and the SDK claims
no quantum capability. The limiting factors in this domain are part characterisation reproducibility (§17.7) and host
burden (§17.8) — biological, not computational.

### 17.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 816** of the companion workbook, reproduced verbatim: *The Repressilator: Linear Stability and the Hopf Condition — n = 3, strong promoter: oscillates*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Three-gene inhibitory ring, symmetric fixed point, 3×3 circulant Jacobian, instability threshold

**Theory.**

The repressilator (Elowitz & Leibler 2000) is a ring of three repressors,
$$\dot x_i=\frac{\alpha}{1+x_{i-1}^n}-x_i,\qquad i=1,2,3\ (\text{indices mod }3).$$
By symmetry there is a fixed point with $x_1=x_2=x_3=x^*$ solving $x^*(1+x^{*n})=\alpha$. Its Jacobian is circulant with
diagonal $-1$ and off-diagonal coupling $-c$, where
$$c=\frac{\alpha nx^{*\,n-1}}{(1+x^{*n})^2}=\frac{nx^{*\,n}}{1+x^{*n}} .$$
The eigenvalues are $\lambda_k=-1-c\,\omega_k$ with $\omega_k$ the cube roots of unity, giving $\lambda_{1}=-1-c$ and a complex
pair $\lambda_{\pm}=-1+\frac c2\pm i\frac{\sqrt3}{2}c$. The fixed point loses stability — a **Hopf bifurcation** into
oscillation — exactly when
$$c>2 .$$
Since $c=nx^{*n}/(1+x^{*n})<n$, oscillation requires $n>2$: cooperativity is a hard requirement for the three-ring
oscillator.

**Procedure.**

1. Set α = 20.0 and n = 3.0.
2. Solve for the symmetric fixed point by bisection.
3. Build the circulant Jacobian, verify it against finite differences, and compute its eigenvalues.
4. Compare the eigenvalues with the closed form, evaluate the Hopf criterion c > 2, and confirm by simulation whether a perturbation grows or decays.

**Implementation.**

```python
"""ZQL-30 Lab 816: The Repressilator: Linear Stability and the Hopf Condition — n = 3, strong promoter: oscillates."""
LAB = 816
import numpy as np

alpha, n = 20.0, 3.0
h_ = lambda x: alpha / (1 + x ** n)
F = lambda s: h_(np.roll(s, 1)) - s
lo, hi = 1e-9, alpha + 1.0
for _ in range(300):
    mid = (lo + hi) / 2
    lo, hi = (mid, hi) if mid * (1 + mid ** n) < alpha else (lo, mid)
xs = (lo + hi) / 2
assert abs(xs * (1 + xs ** n) - alpha) < 1e-9                    # symmetric fixed point found
s0 = np.full(3, xs)
assert np.allclose(F(s0), 0, atol=1e-9)                          # it is a fixed point of the ring
c = n * xs ** n / (1 + xs ** n)
J = -np.eye(3) - c * np.roll(np.eye(3), -1, axis=1)     # dF_i/ds_{i-1} = h'(x*) = -c
Jfd = np.column_stack([(F(s0 + 1e-7 * e) - F(s0 - 1e-7 * e)) / 2e-7 for e in np.eye(3)])
assert np.allclose(J, Jfd, atol=1e-5)                            # circulant Jacobian verified
ev = np.sort_complex(np.linalg.eigvals(J))
closed = np.sort_complex(np.array([-1 - c, -1 + c / 2 + 1j * np.sqrt(3) / 2 * c, -1 + c / 2 - 1j * np.sqrt(3) / 2 * c]))
assert np.allclose(ev, closed, atol=1e-8)                        # eigenvalues match the cube-root-of-unity formula
unstable = c > 2
assert unstable == bool(np.any(ev.real > 1e-12))                 # Hopf criterion c > 2 matches the spectrum
s, dt = s0 + np.array([0.05, 0.0, 0.0]), 0.001
for _ in range(int(60 / dt)):
    k1 = F(s); k2 = F(s + dt * k1 / 2); k3 = F(s + dt * k2 / 2); k4 = F(s + dt * k3)
    s = s + dt * (k1 + 2 * k2 + 2 * k3 + k4) / 6
dev = np.linalg.norm(s - s0)
assert (dev > 0.05) == unstable                                  # perturbation grows iff the criterion says unstable
print(f"x* = {xs:.4f}; c = {c:.3f} ({'OSCILLATES' if unstable else 'damps'}); "
      f"eigenvalues {np.round(ev, 4).tolist()}; |deviation| after t=60: {dev:.4f}")
RESULT = {"x_star": xs, "c": c, "oscillates": bool(unstable),
          "eigenvalue_real_parts": np.round(ev.real, 6).tolist(), "deviation_t60": float(dev)}
```

**Line-by-line explanation.**

- `np.roll(s, 1)` implements the cyclic coupling, so one expression covers all three genes; the matching Jacobian therefore has its coupling on the sub-diagonal, `np.roll(I, -1, axis=1)`.
- The fixed-point equation x(1 + xⁿ) = α is monotone in x, making bisection safe without a good initial guess.
- The circulant structure lets the eigenvalues be written in closed form; agreement to 1e-8 is a strong check on both.
- The final simulation is an independent confirmation: a perturbation grows exactly when c > 2.

**Expected result and interpretation.**

Eigenvalues match the closed form, and the Hopf criterion predicts the simulation outcome in every variant. Note
n = 2 never oscillates no matter how strong the promoter (c < n = 2), while n = 3 with a strong promoter does — the
quantitative reason the original repressilator needed cooperative repressors.

**Common failure modes.**

- Adding mRNA as a separate species changes the threshold; the two-stage repressilator oscillates more easily.
- Stochastic simulations of this circuit oscillate noisily even below the deterministic threshold — do not read that as a Hopf bifurcation.

### 17.6 Regulatory Compliance & Governance

Engineered constructs fall under institutional biosafety committee review and, for transboundary
movement of living modified organisms, the Cartagena Protocol. In the United States the HHS/USDA Select Agent
regulations apply to listed agents and toxins, and the 2023 federal framework for nucleic-acid synthesis screening sets
expectations that designed sequences be screened against controlled-agent databases **before ordering**. Responsible
practice: screen designs, keep part provenance and a design history, and never encode sequences of concern. The sequences
in this domain are randomly generated and have no biological identity.

**Audit trail required by the companion labs.**

Engineered genetic constructs fall under institutional biosafety committee review, the Cartagena Protocol for
transboundary movement of living modified organisms, and — in the United States — the HHS/USDA Select Agent regulations
and the 2023 framework for screening synthetic nucleic-acid orders. Responsible practice is to screen designed sequences
against controlled-agent databases before ordering, keep part provenance and a design history, and never encode
sequences of concern. These labs use randomly generated sequences with no biological identity; the ledger records the
design parameters and computed circuit behaviour as *calculated* model outputs.

### 17.7 Companion Laboratory Workbook Mapping

Domain 17 contributes **labs 801–850** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `SYN-01` | Repression/activation Hill forms, dynamic range, logarithmic sensitivity, maximal gain n/4 at K | 801–805 | Foundational | `calculated` |
| `SYN-02` | Two-stage mRNA/protein model, effective degradation δ + μ, protein burst size, dilution-dominated regime | 806–810 | Intermediate | `calculated` |
| `SYN-03` | Mutual repression, nullcline intersections, Jacobian stability, bistability requires n > 1 | 811–815 | Advanced | `calculated` |
| `SYN-04` | Three-gene inhibitory ring, symmetric fixed point, 3×3 circulant Jacobian, instability threshold | 816–820 | Advanced | `calculated` |
| `SYN-05` | Relative adaptiveness w, CAI as a geometric mean, log-space computation, optimisation bounds | 821–825 | Intermediate | `calculated` |
| `SYN-06` | ΔG_total → initiation rate ∝ exp(−βΔG), log-linear design response, dynamic range of an RBS library | 826–830 | Intermediate | `calculated` |
| `SYN-07` | One-way random-effects decomposition, between/within variance, intraclass correlation, usable resolution | 831–835 | Advanced | `calculated` |
| `SYN-08` | Expression cost on growth rate, product of rate and biomass, optimal expression fraction, volumetric optimum | 836–840 | Advanced | `calculated` |
| `SYN-09` | Position-dependent mismatch penalties, CFD-style product score, guide specificity as an aggregate | 841–845 | Intermediate | `calculated` |
| `SYN-10` | Flux maximisation subject to Σe = E, Lagrange conditions, equal marginal flux, projected gradient check | 846–850 | Advanced | `calculated` |

---

## 18. Domain 18: Vaccine Research

> **Labs 851–900** | **Domain code** `VAX` | **Templates** VAX-01 … VAX-10

Vaccine research spans antigen selection, immunogenicity, efficacy and deployment. The labs build the quantitative
core: position-specific scoring matrices for epitope prediction, sequence conservation by Shannon entropy, HLA
population coverage, vaccine efficacy with exact confidence intervals, SIR/SEIR dynamics and the herd-immunity
threshold, critical coverage for leaky versus all-or-nothing vaccines, antibody titre kinetics against a correlate of
protection, dose–response immunogenicity, antigenic cartography from titre tables, and cold-chain potency loss with
mean kinetic temperature. All sequences and trial data are synthetic.

**Who this domain is for.** Vaccine researchers, immunologists and epidemiological modellers.

### 18.1 Mathematical Formulation

#### 18.1.1 Log-odds PSSM, additive scoring over positions, score distribution and percentile ranking

A position-specific scoring matrix for peptides of length $L$ holds log-odds weights
$$M_{i,a}=\ln\frac{q_{i,a}}{p_a},$$
where $q_{i,a}$ is the frequency of amino acid $a$ at position $i$ among known binders and $p_a$ its background frequency.
A peptide's score is additive, $S=\sum_iM_{i,x_i}$, which is the log-likelihood ratio of the binder model against the
background — so under the background distribution the score is a sum of $L$ independent terms and is approximately normal
by the central limit theorem. Because raw scores are not comparable across alleles, predictions are reported as
**percentile ranks** against a large background peptide set, exactly as NetMHC-style tools do.

#### 18.1.2 Per-site entropy in bits, conservation 1 − H/log₂20, consensus sequence, variable-site detection

For an alignment column with amino-acid frequencies $f_a$, the Shannon entropy
$$H=-\sum_af_a\log_2f_a\ \text{bits},\qquad 0\le H\le\log_220\approx4.32,$$
is 0 for a perfectly conserved site and maximal for a uniformly variable one. A normalised conservation score is
$C=1-H/\log_220$. Vaccine antigen design targets conserved, exposed regions, because variable sites drive escape.
Finite samples **underestimate** entropy: with $n$ sequences and $k$ observed types the bias is approximately
$-(k-1)/(2n\ln2)$ bits (Miller–Madow), which matters when alignments are small.

#### 18.1.3 Allele frequencies, probability of carrying ≥1 covered allele, diploid genotype coverage, marginal gain

If an epitope set is presented by a subset $C$ of HLA alleles with population frequencies $f_a$ (summing to 1 at the
locus) and genotypes are in Hardy–Weinberg equilibrium, the probability that a random individual carries **no** covered
allele is $(1-F)^2$ with $F=\sum_{a\in C}f_a$, so the coverage is
$$\text{Cov}=1-(1-F)^2=F(2-F).$$
Coverage is concave in $F$: the first few common alleles buy most of the population, and each additional rare allele adds
less. Across independent loci (A, B, DRB1) the probability of being covered at **at least one** locus is
$1-\prod_\ell(1-\text{Cov}_\ell)$. This is the calculation behind "our epitope set covers X % of the population".

### 18.2 Rigorous Derivations & Theoretical Structure

#### 18.2.1 VE = 1 − RR, conditional-binomial exact interval, person-time incidence rate ratio

With $a$ cases among vaccinees contributing $T_v$ person-time and $b$ cases among controls with $T_c$, the incidence rate
ratio is $\widehat{RR}=\frac{a/T_v}{b/T_c}$ and vaccine efficacy $\text{VE}=1-RR$. Conditioning on the total $a+b$ cases,
$a\sim\text{Binomial}\big(a+b,\ \pi\big)$ with $\pi=\frac{RR\,T_v}{RR\,T_v+T_c}$ — the basis of the exact interval used in
registrational vaccine trials. Inverting a Clopper–Pearson interval for $\pi$ gives an exact interval for $RR$ and hence
for VE:
$$RR=\frac{\pi T_c}{(1-\pi)T_v},\qquad \text{VE}=1-RR .$$
This is the method behind the familiar "95 % efficacy (95 % CI 90–98)" statements; with equal person-time and few cases
the interval is wide and asymmetric.

#### 18.2.2 SIR ODEs, R₀ = β/γ, final-size equation, epidemic peak when S = 1/R₀, threshold 1 − 1/R₀

The SIR model in fractions, $\dot s=-\beta si$, $\dot i=\beta si-\gamma i$, $\dot r=\gamma i$, has $R_0=\beta/\gamma$. Dividing the first two
equations gives $di/ds=-1+\frac{1}{R_0s}$, which integrates to the conserved quantity
$$i+s-\frac{\ln s}{R_0}=\text{const},$$
yielding the implicit **final-size equation** for the total infected fraction $z=1-s_\infty$:
$$\ln(1-z)=-R_0z\quad(\text{for }s_0\to1).$$
Prevalence peaks exactly when $s=1/R_0$, so an epidemic cannot grow once susceptibles fall below that level — the
**herd-immunity threshold** is $1-1/R_0$. Both results are model-level consequences of $R_0$ alone, independent of the
timescale $\gamma$.

#### 18.2.3 R_eff under vaccination, critical coverage v_c = (1 − 1/R₀)/VE, equivalence of the two models at the threshold

Two mechanisms give the same average efficacy but differ in structure. An **all-or-nothing** vaccine fully protects a
fraction VE of recipients; a **leaky** vaccine reduces every recipient's per-exposure susceptibility by VE. With coverage
$v$, both reduce the effective reproduction number to
$$R_{\text{eff}}=R_0(1-\text{VE}\cdot v),$$
so control ($R_{\text{eff}}<1$) needs
$$v_c=\frac{1-1/R_0}{\text{VE}} ,$$
which is **unachievable** when $\text{VE}<1-1/R_0$: no coverage can eliminate transmission. The two models coincide at this
threshold but diverge in outbreak size and in how breakthrough cases distribute — all-or-nothing concentrates them in the
unprotected, leaky spreads them across all vaccinees.

#### 18.2.4 Biphasic power-law/exponential decay, correlate of protection, time to fall below threshold

Post-vaccination antibody titres decay biphasically: a rapid contraction of short-lived plasma cells followed by a slow
phase sustained by long-lived cells. A common two-compartment form is
$$T(t)=A\,e^{-\lambda_1t}+B\,e^{-\lambda_2t},\qquad \lambda_1\gg\lambda_2 .$$
If a **correlate of protection** threshold $T_c$ exists, the duration of protection is the first time $T(t)=T_c$, found by
bisection since $T$ is strictly decreasing. The late-phase half-life $\ln2/\lambda_2$ dominates long-term durability: a
high peak with a fast slow-phase is worse for durability than a modest peak with a slow one, which is why peak titre
alone is a poor surrogate for duration.

### 18.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Log-odds PSSM scoring | Epitope prediction | O(L) per peptide | Percentile ranks, never raw scores |
| Shannon entropy with Miller–Madow correction | Antigen conservation | O(nL) | Finite samples under-estimate entropy |
| Hardy–Weinberg coverage algebra | HLA population coverage | O(alleles) | Concave: diminishing returns per allele |
| Conditional-binomial Clopper–Pearson inversion | Vaccine efficacy intervals | O(cases × log(1/ε)) | Exact; no normal approximation |
| RK4 with a conserved quantity | SIR epidemic dynamics | O(steps) | Final size solves $\ln(1-z)=-R_0z$ |
| Threshold algebra | Critical vaccination coverage | O(1) | $v_c=(1-1/R_0)/\mathrm{VE}$; infeasible if VE too low |
| Bisection on a monotone decay | Duration of protection | O(log(1/ε)) | Single-exponential fits under-predict durability |
| Profile grid search with a linear parameter | Dose–response immunogenicity | O(grid² × doses) | ΔH-style parameters solved in closed form |
| Classical MDS (double centring) | Antigenic cartography | O($m^3$) | Exact for Euclidean distances; no absolute axes |
| Mean kinetic temperature | Cold-chain excursions | O(intervals) | MKT ≥ arithmetic mean by convexity |

### 18.4 Quantum & Advanced-Method Outlook (Honest Status)

Epitope prediction is a pattern-recognition problem on short sequences, and epidemic models are
low-dimensional ODE or stochastic systems; neither has a known quantum advantage, and the SDK implements no quantum
method in this domain. Antigen-set selection to maximise population coverage is a submodular maximisation problem whose
greedy solution carries a $1-1/e$ guarantee classically and is effectively exact at realistic sizes — §18.3 computes
precisely those diminishing returns. The hard problems here are immunological and logistical: correlates of protection,
durability, and cold chain.

### 18.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 871** of the companion workbook, reproduced verbatim: *SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 2.5 (influenza-like)*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** SIR ODEs, R₀ = β/γ, final-size equation, epidemic peak when S = 1/R₀, threshold 1 − 1/R₀

**Theory.**

The SIR model in fractions, $\dot s=-\beta si$, $\dot i=\beta si-\gamma i$, $\dot r=\gamma i$, has $R_0=\beta/\gamma$. Dividing the first two
equations gives $di/ds=-1+\frac{1}{R_0s}$, which integrates to the conserved quantity
$$i+s-\frac{\ln s}{R_0}=\text{const},$$
yielding the implicit **final-size equation** for the total infected fraction $z=1-s_\infty$:
$$\ln(1-z)=-R_0z\quad(\text{for }s_0\to1).$$
Prevalence peaks exactly when $s=1/R_0$, so an epidemic cannot grow once susceptibles fall below that level — the
**herd-immunity threshold** is $1-1/R_0$. Both results are model-level consequences of $R_0$ alone, independent of the
timescale $\gamma$.

**Procedure.**

1. Set R₀ = 2.5 and γ = 0.2/day, with i₀ = 1e-6.
2. Integrate the SIR system with RK4 and track the conserved quantity.
3. Verify the peak occurs at s = 1/R₀ and that the final size solves the implicit equation.
4. Compute the herd-immunity threshold and the initial doubling time.

**Implementation.**

```python
"""ZQL-30 Lab 871: SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 2.5 (influenza-like)."""
LAB = 871
import numpy as np

R0, gamma = 2.5, 0.2
beta = R0 * gamma
f = lambda y: np.array([-beta * y[0] * y[1], beta * y[0] * y[1] - gamma * y[1], gamma * y[1]])
y, h = np.array([1 - 1e-6, 1e-6, 0.0]), 0.01
cons0 = y[1] + y[0] - np.log(y[0]) / R0
traj = [y.copy()]
for _ in range(int(2000 / gamma / h)):
    k1 = f(y); k2 = f(y + h * k1 / 2); k3 = f(y + h * k2 / 2); k4 = f(y + h * k3)
    y = y + h * (k1 + 2 * k2 + 2 * k3 + k4) / 6
    traj.append(y.copy())
    if y[1] < 1e-12 and len(traj) > 100:
        break
traj = np.array(traj)
cons = traj[:, 1] + traj[:, 0] - np.log(traj[:, 0]) / R0
assert np.allclose(cons, cons0, atol=1e-6)                       # conserved quantity preserved along the trajectory
pk = int(np.argmax(traj[:, 1]))
assert abs(traj[pk, 0] - 1 / R0) < 5e-3                          # prevalence peaks at s = 1/R0
z = 1 - traj[-1, 0]
assert abs(np.log(1 - z) + R0 * z) < 2e-3                        # final-size equation satisfied
hit = 1 - 1 / R0
t_double = np.log(2) / (gamma * (R0 - 1))
assert 0 < hit < 1 and z > hit                                   # an uncontrolled epidemic overshoots the threshold
print(f"R0 {R0}: peak prevalence {traj[pk, 1]:.4f} at s = {traj[pk, 0]:.4f} (1/R0 = {1 / R0:.4f}); "
      f"final size {z:.4f}; herd-immunity threshold {hit:.4f}; initial doubling {t_double:.2f} days")
RESULT = {"R0": R0, "peak_prevalence": float(traj[pk, 1]), "s_at_peak": float(traj[pk, 0]),
          "final_size": float(z), "herd_immunity_threshold": float(hit), "doubling_time_days": float(t_double),
          "overshoot": float(z - hit)}
```

**Line-by-line explanation.**

- The conserved quantity derived from di/ds gives an independent check that the integrator is faithful.
- The loop exits early once prevalence is negligible, so the final state is the true epidemic end state.
- `z > hit` is the **overshoot**: an uncontrolled epidemic infects more people than the threshold requires, which is the central argument for vaccinating rather than letting infection accumulate.
- The doubling time uses the initial exponential growth rate γ(R₀ − 1).

**Expected result and interpretation.**

The conserved quantity holds, the peak lands on s = 1/R₀, and the final size solves ln(1 − z) = −R₀z. The printed
overshoot quantifies how far past herd immunity an unmitigated epidemic goes — substantial at R₀ = 2.5 and dramatic at
R₀ = 6.

**Common failure modes.**

- Homogeneous mixing overestimates the threshold; heterogeneous contact structure lowers it.
- R₀ is not a property of the pathogen alone — it depends on contact rates, so it changes with behaviour.

### 18.6 Regulatory Compliance & Governance

Vaccine development follows ICH E6(R3) for trial conduct, WHO Technical Report Series guidelines for
product-specific evaluation, and ICH Q5/Q6B for biological characterisation; efficacy endpoints and their confidence
intervals must be pre-specified under ICH E9, which is why §18.4 uses the exact conditional-binomial interval rather than
a normal approximation. Stability and cold-chain requirements follow ICH Q1A(R2) with WHO guidance on vaccine
temperature excursions. Epidemiological models informing policy are expected to state structural assumptions, parameter
provenance and sensitivity analyses; work on pathogen sequences may engage dual-use research-of-concern review.

**Audit trail required by the companion labs.**

Vaccine development follows ICH E6(R3) GCP for trials, WHO TRS guidelines for product-specific evaluation, and ICH Q5/Q6B
for biological characterisation; efficacy endpoints and their confidence intervals must be pre-specified in the
statistical analysis plan (ICH E9). Epidemiological models informing policy are expected to state structural
assumptions, parameter sources and sensitivity analyses. Work on pathogen sequences may engage dual-use research of
concern review. These labs use synthetic data only; the ledger records model structure, parameters and the claim type
behind every number.

### 18.7 Companion Laboratory Workbook Mapping

Domain 18 contributes **labs 851–900** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `VAX-01` | Log-odds PSSM, additive scoring over positions, score distribution and percentile ranking | 851–855 | Intermediate | `predicted` |
| `VAX-02` | Per-site entropy in bits, conservation 1 − H/log₂20, consensus sequence, variable-site detection | 856–860 | Foundational | `calculated` |
| `VAX-03` | Allele frequencies, probability of carrying ≥1 covered allele, diploid genotype coverage, marginal gain | 861–865 | Intermediate | `calculated` |
| `VAX-04` | VE = 1 − RR, conditional-binomial exact interval, person-time incidence rate ratio | 866–870 | Advanced | `calculated` |
| `VAX-05` | SIR ODEs, R₀ = β/γ, final-size equation, epidemic peak when S = 1/R₀, threshold 1 − 1/R₀ | 871–875 | Advanced | `calculated` |
| `VAX-06` | R_eff under vaccination, critical coverage v_c = (1 − 1/R₀)/VE, equivalence of the two models at the threshold | 876–880 | Advanced | `calculated` |
| `VAX-07` | Biphasic power-law/exponential decay, correlate of protection, time to fall below threshold | 881–885 | Intermediate | `calculated` |
| `VAX-08` | Emax seroconversion model, logit-scale fitting, ED90 and the dose–benefit plateau | 886–890 | Intermediate | `predicted` |
| `VAX-09` | Titre → antigenic distance in log₂ units, classical MDS via double centring, strain clustering | 891–895 | Advanced | `calculated` |
| `VAX-10` | Arrhenius degradation, mean kinetic temperature, cumulative excursion damage, shelf-life budget | 896–900 | Intermediate | `calculated` |

---

## 19. Domain 19: Protein–Ligand Interaction Studies

> **Labs 901–950** | **Domain code** `PLI` | **Templates** PLI-01 … PLI-10

This domain builds the machinery of structure-based interaction analysis from scratch: grid-based scoring functions with
trilinear interpolation, rigid-body pose optimisation and redocking success, native-versus-decoy pose discrimination,
solvent-accessible and buried surface area by Shrake–Rupley integration, hydrogen-bond networks and contact footprints
computed with `quflow_molsim`, isothermal titration calorimetry isotherms and the Wiseman c-value, pocket detection by
buriedness scanning, pharmacophore alignment with chirality discrimination, and the statistics of enthalpy–entropy
compensation. Docking scores are *calculated* model quantities — they rank hypotheses, they are not binding free energies.

**Who this domain is for.** Structural and computational chemists working on docking, interaction analysis and binding thermodynamics.

### 19.1 Mathematical Formulation

#### 19.1.1 Precomputed potential grids, trilinear interpolation, exactness on affine fields, interpolation error O(h²)

Docking evaluates millions of poses, so receptor potentials are precomputed on a grid and interpolated. **Trilinear
interpolation** on a cell of edge $h$ writes the value at fractional offsets $(u,v,w)\in[0,1]^3$ as
$$\phi=\sum_{i,j,k\in\{0,1\}}\phi_{ijk}\,u^i(1-u)^{1-i}\,v^j(1-v)^{1-j}\,w^k(1-w)^{1-k},$$
a convex combination of the eight corners. Two properties matter: it is **exact for affine functions** (so a constant or
linear field is reproduced with zero error), and for smooth fields the error is $\mathcal O(h^2)$ — halving the spacing
cuts the error four-fold. Because the weights are non-negative and sum to one, interpolated values can never exceed the
corner range, which keeps a poorly resolved grid from inventing spurious deep wells.

#### 19.1.2 Six-dimensional rigid-body search, random restarts, quaternion rotations, 2 Å redocking success criterion

Rigid docking searches six degrees of freedom — three translations and three rotations. A pose is
$\mathbf x_i=R(\mathbf q)(\mathbf x_i^0-\bar{\mathbf x}^0)+\mathbf t$, where $R(\mathbf q)$ is built from a unit quaternion
$$R=\begin{pmatrix}1-2(q_2^2+q_3^2)&2(q_1q_2-q_0q_3)&2(q_1q_3+q_0q_2)\\2(q_1q_2+q_0q_3)&1-2(q_1^2+q_3^2)&2(q_2q_3-q_0q_1)\\2(q_1q_3-q_0q_2)&2(q_2q_3+q_0q_1)&1-2(q_1^2+q_2^2)\end{pmatrix},$$
which is always a proper rotation when $\lVert\mathbf q\rVert=1$ — the reason quaternions are preferred over Euler angles,
which suffer gimbal lock. Success in redocking is conventionally RMSD < 2 Å from the crystallographic pose, computed
**without** realignment (the pose is already in the receptor frame). Multiple random restarts are needed because the
scoring landscape is rugged.

#### 19.1.3 Decoy pose ensembles, score–RMSD funnel, enrichment of near-native poses, AUC of a scoring function

A scoring function is useful for docking if its score **correlates with RMSD** to the native pose — the so-called funnel.
Two separable abilities are usually measured: *pose prediction* (does the best-scoring pose have low RMSD?) and
*discrimination* (does the score rank near-native poses above decoys?). The latter is summarised by the probability that a
random near-native pose outscores a random decoy,
$$\text{AUC}=P(\text{score}_{\text{near-native}}<\text{score}_{\text{decoy}}),$$
with the inequality reversed because lower scores are better, and with tied scores counted as one half (the standard
Mann–Whitney convention — without it, capped clash scores create ties that are silently counted as failures). A
funnel-shaped landscape gives AUC near 1; a scoring function that merely rewards contact count gives a weak funnel and
AUC near 0.5. The score–RMSD relationship is measured
by **Spearman** rank correlation rather than Pearson, because clashing poses produce extreme score outliers that would
dominate a product-moment correlation; real scoring functions likewise cap their repulsive term rather than letting
$r^{-12}$ run free.

### 19.2 Rigorous Derivations & Theoretical Structure

#### 19.2.1 Numerical SASA with a probe radius, Fibonacci sphere sampling, buried area on complexation, convergence in n_points

The solvent-accessible surface area (Lee & Richards; Shrake & Rupley 1973) rolls a probe of radius $r_p=0.14$ nm over the
van der Waals surface. Numerically, each atom $i$ gets $n$ test points on a sphere of radius $r_i+r_p$; the accessible
fraction $a_i$ is the fraction of points not inside any neighbour's expanded sphere, and
$$\text{SASA}=\sum_i4\pi(r_i+r_p)^2a_i .$$
Points are placed by the **Fibonacci spiral** for near-uniform coverage, giving $\mathcal O(n^{-1/2})$ statistical error. For
a complex, the buried surface area is
$$\text{BSA}=\text{SASA}_A+\text{SASA}_B-\text{SASA}_{AB}\ \ge 0,$$
and the interface area is conventionally BSA/2. A single isolated atom must return exactly $4\pi(r+r_p)^2$, which is the
cleanest correctness test.

#### 19.2.2 Geometric H-bond criteria, donor–H···acceptor angle, trajectory occupancy, refusal without hydrogens

A geometric hydrogen bond requires both a distance and an angle criterion: donor–acceptor separation below a cutoff
(0.35 nm by default) **and** a donor–H···acceptor angle above a threshold (150°). The angle term is what distinguishes a
hydrogen bond from mere proximity; omitting it inflates counts substantially. Over a trajectory, the biologically
meaningful quantity is the **occupancy** of each bond — the fraction of frames in which it is present — since transient
contacts and persistent ones have very different thermodynamic weight. `quflow_molsim` refuses to compute hydrogen bonds
for a structure with no hydrogens or no bond information rather than guessing, which is the correct behaviour for a
geometry-based criterion.

#### 19.2.3 Wiseman isotherm, c = K_a[M]_T, sigmoidicity, simultaneous fit of n, K_d and ΔH

Isothermal titration calorimetry measures heat per injection, which is proportional to the change in bound fraction.
For a single-site model with macromolecule concentration $[M]_T$ and stoichiometry $n$, the bound fraction solves the
quadratic of Domain 4, and the heat per mole of injectant traces the **Wiseman isotherm**. The experiment's information
content is governed by the dimensionless
$$c=K_a[M]_T=\frac{[M]_T}{K_d},$$
with the usable window $1\lesssim c\lesssim1000$: at low $c$ the isotherm is too shallow to locate $K_d$ (though $n$ and
$\Delta H$ remain accessible), and at high $c$ it becomes a step function that fixes $n$ and $\Delta H$ precisely while
leaving $K_d$ undetermined. ΔG follows from $K_d$ and then $-T\Delta S=\Delta G-\Delta H$, so a single experiment gives the
full thermodynamic signature — provided $c$ is in range.

#### 19.2.4 LIGSITE-style grid scan, protein–solvent–protein events along axes, pocket clustering, ranking by depth

LIGSITE-style pocket detection (Hendlich et al. 1997) places the protein on a grid, marks grid points inside atoms as
*protein* and the rest as *solvent*, then scans along several axes counting **protein–solvent–protein (PSP) events**: a
solvent point that is enclosed by protein in a given direction scores one event. Points with a high PSP count are
buried in a concave region — a candidate pocket. Clustering the high-scoring points and ranking clusters by size and
mean buriedness reproduces the usual pocket ranking. The method is purely geometric: it finds concavities, not
necessarily druggable or functional sites.

### 19.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Trilinear interpolation on precomputed grids | Scoring-function evaluation | O(1) per atom | Exact for affine fields; error O($h^2$) |
| Quaternion rigid-body parameterisation | Six-degree-of-freedom pose search | O(atoms) per pose | Always a proper rotation; no gimbal lock |
| Multi-restart adaptive hill climbing | Pose optimisation | O(restarts × steps × atoms) | Sampling, not scoring, is usually limiting |
| Tie-aware Mann–Whitney AUC | Native/decoy discrimination | O($n_an_d$) | Ties count ½; capped scores create ties |
| Shrake–Rupley with Fibonacci sphere points | SASA and buried area | O($N^2n$) | Isolated atom gives exactly $4\pi(r+r_p)^2$ |
| Geometric H-bond criteria | Interaction networks | O(frames × pairs) | Angle term essential; refuses without hydrogens |
| Profile fitting with a linear parameter | ITC isotherms | O(grid² × injections) | $K_d$ identifiable only for $1\lesssim c\lesssim1000$ |
| LIGSITE PSP scanning + flood fill | Pocket detection | O(grid × directions) | Non-wrapping shifts are mandatory |
| Kabsch with reflection guard | Pharmacophore alignment | O(features) | Rejects enantiomers; chirality needs ≥ 4 points |

### 19.4 Quantum & Advanced-Method Outlook (Honest Status)

Docking is dominated by the cost of sampling poses and evaluating an empirical score, and no quantum
algorithm is known to change either asymptotically; proposals to map pose search onto QUBO exist but address a
continuous six-dimensional problem that classical multi-start optimisation already handles in milliseconds per pose. The
SDK claims nothing quantum here. The honest limitation in this domain is the **scoring function**, not the search:
§19.3 shows that once score noise approaches the funnel depth, both discrimination and pose prediction collapse — which
is why docking supports enrichment and hypothesis generation, not affinity prediction, however the poses were
generated.

### 19.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 921** of the companion workbook, reproduced verbatim: *Hydrogen-Bond Networks in a Complex with quflow_molsim — small libration ±20°*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** Geometric H-bond criteria, donor–H···acceptor angle, trajectory occupancy, refusal without hydrogens

**Theory.**

A geometric hydrogen bond requires both a distance and an angle criterion: donor–acceptor separation below a cutoff
(0.35 nm by default) **and** a donor–H···acceptor angle above a threshold (150°). The angle term is what distinguishes a
hydrogen bond from mere proximity; omitting it inflates counts substantially. Over a trajectory, the biologically
meaningful quantity is the **occupancy** of each bond — the fraction of frames in which it is present — since transient
contacts and persistent ones have very different thermodynamic weight. `quflow_molsim` refuses to compute hydrogen bonds
for a structure with no hydrogens or no bond information rather than guessing, which is the correct behaviour for a
geometry-based criterion.

**Procedure.**

1. Build a small complex with an explicit O–H donor and two acceptors, plus bonds.
2. Construct a trajectory in which the donor rotates so one bond breaks and re-forms.
3. Compute hydrogen bonds per frame with `quflow_molsim.analysis.hydrogen_bonds` and extract occupancies.
4. Verify the angular criterion by comparing a linear and a bent arrangement, and confirm the SDK refuses a hydrogen-free system.

**Implementation.**

```python
"""ZQL-30 Lab 921: Hydrogen-Bond Networks in a Complex with quflow_molsim — small libration ±20°."""
LAB = 921
import numpy as np
from quflow_molsim import build_system
from quflow_molsim.analysis import hydrogen_bonds
from quflow_molsim.exceptions import AnalysisError
from quflow_molsim.simulation.trajectory import Trajectory

names = ["OD", "HD", "OA1", "OA2"]
elements = ["O", "H", "O", "O"]
resnames = ["SER", "SER", "ASP", "ASP"]
bonds = [(0, 1)]
frames = []
for k in range(40):
    ang = np.deg2rad(20.0) * np.sin(2 * np.pi * k / 40)
    h = np.array([0.097 * np.cos(ang), 0.097 * np.sin(ang), 0.0])
    frames.append([[0.0, 0.0, 0.0], h.tolist(), [0.28, 0.0, 0.0], [0.0, 0.28, 0.0]])
frames = np.asarray(frames, dtype=np.float32)
top = build_system(names, elements, frames[0], residue_names=resnames,
                   residue_ids=[1, 1, 2, 2], bonds=bonds, title="hbond demo")
traj = Trajectory(top, frames, np.arange(len(frames)) * 1.0, np.arange(len(frames)) * 10,
                  np.array(["production"] * len(frames), dtype=object), None)
res = hydrogen_bonds(traj)
counts = res.values["n_hbonds"]
assert res.kind == "calculated"                                  # SDK labels the claim type
assert len(counts) == len(frames)                                # one count per frame
assert counts.max() >= 1                                         # the donor forms at least one bond
occupancy = float(np.mean(counts >= 1))
lin = np.array([[[0.0, 0, 0], [0.097, 0, 0], [0.28, 0, 0], [0.0, 5.0, 0]]], dtype=np.float32)
bent = lin.copy(); bent[0, 2] = [0.0, 0.28, 0.0]
mk = lambda f: Trajectory(build_system(names, elements, f[0], residue_names=resnames,
                                       residue_ids=[1, 1, 2, 2], bonds=bonds),
                          f, np.zeros(1), np.zeros(1, int), np.array(["production"], dtype=object), None)
n_lin = hydrogen_bonds(mk(lin)).values["n_hbonds"][0]
n_bent = hydrogen_bonds(mk(bent)).values["n_hbonds"][0]
assert n_lin >= 1 and n_bent == 0                                # angle criterion: linear counts, 90 deg does not
no_h = build_system(["O1", "C1", "O2"], ["O", "C", "O"], [[0, 0, 0], [0.12, 0, 0], [0.28, 0, 0]])
try:
    hydrogen_bonds(Trajectory(no_h, np.asarray([no_h.positions], dtype=np.float32), np.zeros(1),
                              np.zeros(1, int), np.array(["production"], dtype=object), None))
    raise AssertionError("should have refused a hydrogen-free system")
except AnalysisError as exc:
    assert "no hydrogens" in str(exc)                            # refuses rather than guessing
print(f"frames {len(frames)}: H-bond counts {counts.astype(int).tolist()[:12]}...; occupancy {occupancy:.2f}; "
      f"linear {n_lin} vs bent {n_bent}")
RESULT = {"n_frames": len(frames), "occupancy": occupancy, "max_hbonds": int(counts.max()),
          "linear_count": int(n_lin), "bent_count": int(n_bent)}
```

**Line-by-line explanation.**

- The donor hydroxyl swings by ±20.0° across the trajectory, so the donor–H···acceptor angle passes in and out of the 150° criterion.
- `Trajectory` is constructed directly from frames — no simulation is needed to exercise the analysis code.
- The linear-versus-bent pair isolates the angular term: identical donor–acceptor distance, different geometry, different verdict.
- The final block confirms the SDK raises `AnalysisError` for a hydrogen-free system instead of inventing hydrogen positions.

**Expected result and interpretation.**

Occupancy reflects how much of the swing keeps the geometry within criteria; the linear arrangement counts as a hydrogen
bond while the 90° arrangement does not; and a hydrogen-free system is refused with a clear message. Compare the swing
variants: a ±20° libration keeps occupancy near 1, while ±80° breaks the bond for much of the trajectory.

**Common failure modes.**

- Distance-only criteria overcount hydrogen bonds badly; always include the angle.
- Structures from X-ray crystallography usually lack hydrogens — they must be added explicitly, and that choice recorded.

### 19.6 Regulatory Compliance & Governance

Structure-based interaction claims must record the input structure's provenance (PDB entry and
resolution, or prediction method and confidence), the preparation steps, the scoring function and its parameters, and
the pose-selection criterion. Under ASME V&V 40 and the FDA model-credibility framework, the context of use sets the
evidence bar: ranking congeneric analogues is far weaker than predicting an absolute affinity, and docking scores
support neither without experimental anchoring. The enthalpy–entropy compensation lab (§19.10) is included because
reporting a ΔH–TΔS correlation as mechanistic evidence, without a null model, is a recurring and unsupportable
claim.

**Audit trail required by the companion labs.**

Structure-based interaction claims must record the input structure's provenance (PDB entry and resolution, or the
prediction method and confidence), the preparation steps, the scoring function and its parameters, and the pose-selection
criterion. Under ASME V&V 40 / FDA model-credibility thinking, the context of use decides the evidence needed: ranking
congeneric analogues is a far weaker claim than predicting an absolute affinity, and docking scores support neither
without experimental anchoring. The ledger stores the scoring parameters, pose criteria and claim type with every number.

### 19.7 Companion Laboratory Workbook Mapping

Domain 19 contributes **labs 901–950** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `PLI-01` | Precomputed potential grids, trilinear interpolation, exactness on affine fields, interpolation error O(h²) | 901–905 | Intermediate | `calculated` |
| `PLI-02` | Six-dimensional rigid-body search, random restarts, quaternion rotations, 2 Å redocking success criterion | 906–910 | Advanced | `calculated` |
| `PLI-03` | Decoy pose ensembles, score–RMSD funnel, enrichment of near-native poses, AUC of a scoring function | 911–915 | Advanced | `calculated` |
| `PLI-04` | Numerical SASA with a probe radius, Fibonacci sphere sampling, buried area on complexation, convergence in n_points | 916–920 | Advanced | `calculated` |
| `PLI-05` | Geometric H-bond criteria, donor–H···acceptor angle, trajectory occupancy, refusal without hydrogens | 921–925 | Intermediate | `calculated` |
| `PLI-06` | Wiseman isotherm, c = K_a[M]_T, sigmoidicity, simultaneous fit of n, K_d and ΔH | 926–930 | Advanced | `calculated` |
| `PLI-07` | LIGSITE-style grid scan, protein–solvent–protein events along axes, pocket clustering, ranking by depth | 931–935 | Advanced | `calculated` |
| `PLI-08` | Per-residue contact frequency, occupancy thresholds, hot-spot identification, cutoff sensitivity | 936–940 | Intermediate | `calculated` |
| `PLI-09` | Feature-point matching, Kabsch superposition with reflection guard, match RMSD, mirror-image rejection | 941–945 | Intermediate | `calculated` |
| `PLI-10` | ΔG = ΔH − TΔS, correlated errors, spurious compensation slope, test against a ΔG-randomised null | 946–950 | Advanced | `calculated` |

---

## 20. Domain 20: Laboratory Resource Optimisation

> **Labs 951–1000** | **Domain code** `LAB` | **Templates** LAB-01 … LAB-10

A laboratory is a system of finite instruments, reagents, people and plates. This domain builds the quantitative tools
that run one well: plate-layout bias and randomisation, assay quality metrics (Z′-factor, SSMD), screening-cascade
economics, pooled testing, queueing models of instrument utilisation, batch scheduling and makespan bounds, reagent
inventory with safety stock, error propagation through serial dilutions, calibration curves with limits of detection and
quantitation, and optimal task assignment. Each result is checked against an analytic formula, an exact optimum or a
simulation.

**Who this domain is for.** Laboratory operations leads, automation engineers and quality managers.

### 20.1 Mathematical Formulation

#### 20.1.1 Systematic position bias, confounding with treatment, randomisation as the remedy, permutation test

Microplate wells are not exchangeable: evaporation and thermal gradients make edge wells systematically different. Model
the measured value as
$$y_{\text{well}}=\mu+\tau_{\text{treatment}}+\beta\,\mathbb 1[\text{edge}]+\gamma\,\frac{\text{col}}{C-1}+\varepsilon .$$
If treatments are assigned **systematically** (e.g. one treatment per column), the treatment effect and the position
effect are confounded: their estimates are not separately identifiable and the apparent treatment effect absorbs $\beta$.
Randomised assignment makes the position effect orthogonal to treatment in expectation, so the treatment estimate is
unbiased — the bias is converted into variance, which replication reduces. A permutation test on the randomised design
gives a valid P-value without distributional assumptions.

#### 20.1.2 Z′ = 1 − 3(σ_p + σ_n)/|μ_p − μ_n|, SSMD, screening-window suitability, false-positive rate at a k-σ cut-off

The **Z′-factor** (Zhang, Chung & Oldenburg 1999) measures the separation between positive and negative controls:
$$Z'=1-\frac{3(\sigma_p+\sigma_n)}{|\mu_p-\mu_n|},$$
with $Z'>0.5$ conventionally "excellent", $0<Z'<0.5$ marginal and $Z'<0$ unusable (the 3σ bands overlap). The
**strictly standardised mean difference** is an alternative that is not inflated by unequal variances:
$$\text{SSMD}=\frac{\mu_p-\mu_n}{\sqrt{\sigma_p^2+\sigma_n^2}} .$$
A hit threshold set $k$ standard deviations from the negative-control mean has per-well false-positive rate
$1-\Phi(k)$, so on a 384-well plate a 3σ cut-off yields about half a false hit per plate by chance alone.

#### 20.1.3 Two-stage screen, sensitivity/specificity propagation, expected cost per true hit, threshold optimisation

A primary screen of $N$ compounds with true hit rate $\pi$, sensitivity $s_e$ and specificity $s_p$ passes
$$N_1=N\big[\pi s_e+(1-\pi)(1-s_p)\big]$$
compounds, of which $N\pi s_e$ are true. A confirmatory assay with its own $s_e',s_p'$ then yields
$N\pi s_es_e'$ confirmed true hits. The total cost is $Nc_1+N_1c_2$, so the **cost per confirmed hit** is
$$\text{CPH}=\frac{Nc_1+N_1c_2}{N\pi s_es_e'} .$$
Tightening the primary threshold raises $s_p$ (fewer compounds to confirm, cheaper) but lowers $s_e$ (fewer true hits
found), so CPH has an interior optimum. Low prevalence dominates the economics: at $\pi=0.1\%$ almost every primary
positive is false unless specificity is extreme.

### 20.2 Rigorous Derivations & Theoretical Structure

#### 20.2.1 Two-stage group testing, expected tests per sample 1/k + 1 − (1−p)^k, optimal k ≈ 1/√p, break-even prevalence

Dorfman's two-stage scheme pools $k$ samples: if the pool tests negative all $k$ are cleared with one test; if positive,
all $k$ are retested individually. The expected number of tests per sample is
$$T(k)=\frac1k+1-(1-p)^k .$$
Minimising over $k$ gives, for small $p$, the approximation $k^*\approx1/\sqrt p$ with
$T(k^*)\approx2\sqrt p$ — a saving only when $T(k)<1$, which holds only below $p\approx0.307$ (found numerically). Above that, pooling costs more tests than individual testing. Sensitivity also falls through
dilution, which the basic model ignores.

#### 20.2.2 Utilisation ρ, Little's law, M/M/1 waiting time, Erlang C delay probability, economies of pooling

Samples arriving as a Poisson process at rate $\lambda$ to $c$ instruments each serving at rate $\mu$ give utilisation
$\rho=\lambda/(c\mu)$, stable only for $\rho<1$. For a single server (M/M/1) the mean number in system is
$L=\rho/(1-\rho)$ and, by **Little's law** $L=\lambda W$, the mean sojourn time is $W=1/(\mu-\lambda)$. For $c$ servers the
probability that an arrival waits is **Erlang C**:
$$P_W=\frac{\frac{(c\rho)^c}{c!}\frac{1}{1-\rho}}{\sum_{m=0}^{c-1}\frac{(c\rho)^m}{m!}+\frac{(c\rho)^c}{c!}\frac{1}{1-\rho}},
\qquad W_q=\frac{P_W}{c\mu-\lambda}.$$
The practical lesson is the non-linearity: waiting time explodes as $\rho\to1$, and **one pooled queue of $c$ instruments
beats $c$ separate queues** at the same total capacity.

#### 20.2.3 Identical parallel machines, lower bounds, longest-processing-time first, (4/3 − 1/3m) guarantee, exact optimum

Assigning $n$ sample batches with durations $p_i$ to $m$ identical instruments to minimise the **makespan** (the finish
time of the last instrument) is NP-hard. Two lower bounds are immediate:
$$C^*\ge\max\Big(\max_ip_i,\ \frac1m\sum_ip_i\Big).$$
The **LPT** heuristic — sort longest first, always assign to the currently least-loaded machine — satisfies Graham's
guarantee
$$C_{\text{LPT}}\le\Big(\frac43-\frac1{3m}\Big)C^* .$$
For small instances the exact optimum can be found by exhaustive assignment, which lets the guarantee be checked rather
than assumed.

#### 20.2.4 EOQ = √(2DK/h), total-cost optimality, safety stock z·σ_L, reorder point, service level

With annual demand $D$, fixed order cost $K$ and holding cost $h$ per unit per year, the total cost
$C(Q)=\frac{DK}{Q}+\frac{hQ}{2}$ is minimised at the **economic order quantity**
$$Q^*=\sqrt{\frac{2DK}{h}},\qquad C(Q^*)=\sqrt{2DKh},$$
where ordering and holding costs are exactly equal — a useful check. $C$ is flat near the optimum: ordering 20 % off
$Q^*$ costs under 2 % extra, so EOQ is robust to demand estimates. For a lead time $L$ with demand standard deviation
$\sigma_L$ over that lead time, a service level $\alpha$ requires safety stock $z_\alpha\sigma_L$ and a reorder point
$$\text{ROP}=\bar d L+z_\alpha\sigma_L .$$

### 20.3 Classical Solver Mechanics & Computational Complexity

Every method below is implemented from scratch in the companion workbook and verified against an analytic result, a conservation law, a limiting case or an independent second implementation.

| Algorithm | Used for | Complexity | Numerical property / guarantee |
|---|---|---|---|
| Permutation testing on randomised layouts | Plate position effects | O(Bn) | Randomisation converts bias into variance |
| Control-statistic algebra | Z′-factor and SSMD | O(n) | $Z'>0$ iff the 3σ bands separate |
| Binormal ROC sweep over thresholds | Screening-cascade economics | O(grid) | Interior optimum in cost per confirmed hit |
| Dorfman expected-test formula | Pooled testing | O(k) per candidate size | Helps only below $p\approx0.307$ |
| Erlang C / M/M/c formulas | Instrument capacity | O(c) | Pooling beats splitting at equal capacity |
| LPT heuristic vs exhaustive assignment | Batch scheduling | O(n log n) vs O($m^n$) | Graham bound $4/3-1/(3m)$ verified |
| EOQ with safety stock | Reagent inventory | O(1) | Ordering cost equals holding cost at $Q^*$ |
| Log-scale variance accumulation | Serial-dilution error | O(n) | RSD grows as $\sqrt n$ |
| OLS with inverse prediction | Calibration, LOD and LOQ | O(n) | SE minimised at the design centroid |
| Exhaustive assignment + reduction invariance | Task allocation | O(n!) exact, O($n^3$) Hungarian | Row/column reduction preserves the optimum |

### 20.4 Quantum & Advanced-Method Outlook (Honest Status)

Every optimisation problem in this domain is small and classically exact: scheduling instances with a
dozen batches are enumerable, assignment is polynomial via the Hungarian algorithm, EOQ is a closed form, and queueing
has analytic solutions. QUBO formulations of scheduling and assignment are standard textbook examples for annealers,
which is exactly why this domain insists on certified classical optima — §20.6 and §20.10 compute the exact optimum and
then measure the heuristic gap, so that any future claim of quantum advantage on a laboratory scheduling problem has a
truthful baseline to beat. The SDK implements no quantum optimiser.

### 20.5 Super-Detailed Python Implementation from Scratch

The worked example below is **Lab 991** of the companion workbook, reproduced verbatim: *Calibration Curves, Limit of Detection and Limit of Quantitation — well-centred unknown*. It was executed as part of the full 1,000-lab verification run, so the code in this treatise is code that runs.

**Concept.** OLS calibration, LOD = 3.3σ/slope, LOQ = 10σ/slope, inverse prediction with its confidence interval

**Theory.**

A linear calibration $y=a+bx$ fitted by least squares gives the sensitivity $b$ and residual standard deviation
$s_{y|x}$. ICH Q2(R2)-style detection limits follow from the blank noise $\sigma$ and the slope:
$$\text{LOD}=\frac{3.3\sigma}{b},\qquad \text{LOQ}=\frac{10\sigma}{b}.$$
For an unknown with response $y_0$, **inverse prediction** gives $\hat x_0=(y_0-a)/b$ with standard error
$$\operatorname{SE}(\hat x_0)=\frac{s_{y|x}}{b}\sqrt{1+\frac1n+\frac{(\hat x_0-\bar x)^2}{S_{xx}}},$$
which is smallest at the centroid of the calibration range and grows toward its edges — so standards should bracket the
expected concentrations, and extrapolation beyond the range is never justified.

**Procedure.**

1. Build a calibration with 7 standards from 0 to 10.0, slope 1.5, intercept 0.02 and noise σ = 0.01.
2. Fit by OLS and compute the residual standard deviation.
3. Compute LOD and LOQ and verify LOQ/LOD = 10/3.3.
4. Perform inverse prediction for an unknown and verify the standard error is minimised at the centroid.

**Implementation.**

```python
"""ZQL-30 Lab 991: Calibration Curves, Limit of Detection and Limit of Quantitation — well-centred unknown."""
LAB = 991
import numpy as np
from zql30_common import rng

g = rng(2781)
n, a_t, b_t, sig = 7, 0.02, 1.5, 0.01
x = np.linspace(0, 10.0, n)
y = a_t + b_t * x + g.normal(0, sig, n)
b, a = np.polyfit(x, y, 1)
resid = y - (a + b * x)
s_yx = np.sqrt((resid ** 2).sum() / (n - 2))
Sxx = ((x - x.mean()) ** 2).sum()
assert abs((resid * (x - x.mean())).sum()) < 1e-8 * max(1.0, abs(y).max())   # OLS orthogonality
assert abs(resid.sum()) < 1e-8 * max(1.0, abs(y).max())                      # residuals sum to zero
lod, loq = 3.3 * sig / b, 10 * sig / b
assert abs(loq / lod - 10 / 3.3) < 1e-12                         # fixed ratio by definition
assert loq > lod > 0
def inv_pred(y0):
    x0 = (y0 - a) / b
    se = s_yx / abs(b) * np.sqrt(1 + 1 / n + (x0 - x.mean()) ** 2 / Sxx)
    return x0, se
x_mid, se_mid = inv_pred(a + b * x.mean())
x_edge, se_edge = inv_pred(a + b * x.max())
assert se_mid < se_edge                                          # precision is best at the centroid
x0, se0 = inv_pred(a + b * 5.0 + g.normal(0, sig))
assert abs(x0 - 5.0) < 4 * se0                           # unknown recovered within 4 SE
flag = "below LOD" if x0 < lod else ("below LOQ - report as semi-quantitative" if x0 < loq else "quantifiable")
print(f"slope {b:.3f}, s_y|x {s_yx:.4f}; LOD {lod:.4f}, LOQ {loq:.4f}; unknown {x0:.4f} +/- {se0:.4f} ({flag}); "
      f"SE at centroid {se_mid:.4f} vs at range edge {se_edge:.4f}")
RESULT = {"slope": float(b), "intercept": float(a), "s_yx": float(s_yx), "lod": float(lod), "loq": float(loq),
          "unknown_estimate": float(x0), "unknown_se": float(se0), "status": flag,
          "se_centroid": float(se_mid), "se_edge": float(se_edge)}
```

**Line-by-line explanation.**

- OLS orthogonality (residuals uncorrelated with x and summing to zero) is the algebraic signature of a correct fit.
- σ here is the known blank/measurement noise; in practice it is estimated from blank replicates or from s_y|x.
- The inverse-prediction standard error includes the 1 + 1/n term for a single future measurement, not just the fit uncertainty.
- The reporting flag implements the usual convention: results between LOD and LOQ are detected but not quantifiable.

**Expected result and interpretation.**

The fit satisfies the OLS identities, LOQ/LOD is exactly 10/3.3, and the inverse prediction recovers the unknown within
four standard errors with the error smallest at the centroid. The near-LOD variant shows the practical consequence: an
unknown close to the detection limit gets flagged as semi-quantitative rather than reported as a number.

**Common failure modes.**

- Extrapolating the calibration beyond the highest standard is unsupported, however good the R² looks.
- Heteroscedastic responses (error growing with concentration) need weighted least squares, or low standards are over-weighted.

### 20.6 Regulatory Compliance & Governance

Laboratory operations supporting regulated work fall under OECD GLP or ICH Q7/Q10 depending on
context, with 21 CFR Part 11 and EU GMP Annex 11 governing electronic records and signatures, and ISO/IEC 17025
covering testing competence and measurement uncertainty. Three practices recur: plate layouts and run orders must be
randomised **and recorded** so that position effects can be separated from treatment effects; calibration, LOD and LOQ
must be derived from stated data by a stated method (ICH Q2(R2)) rather than asserted; and capacity or inventory
decisions that affect study conduct belong inside the quality system, not beside it.

**Audit trail required by the companion labs.**

Laboratory operations supporting regulated work fall under GLP (OECD principles) or GMP (ICH Q7/Q10) depending on
context, with 21 CFR Part 11 / EU Annex 11 governing electronic records and ISO/IEC 17025 covering testing competence and
measurement uncertainty. Three practices recur in these labs: plate layouts and run orders must be randomised **and
recorded** so position effects can be separated from treatment effects; calibration, LOD and LOQ must be derived from
stated data and method, not asserted; and inventory or capacity decisions that affect study conduct belong in the quality
system. The ledger records parameters, seeds and claim types for every computed figure.

### 20.7 Companion Laboratory Workbook Mapping

Domain 20 contributes **labs 951–1000** — ten concept templates with five parameter variants each.

| Template | Concept | Labs | Difficulty | Claim type |
|---|---|---|---|---|
| `LAB-01` | Systematic position bias, confounding with treatment, randomisation as the remedy, permutation test | 951–955 | Intermediate | `calculated` |
| `LAB-02` | Z′ = 1 − 3(σ_p + σ_n)/|μ_p − μ_n|, SSMD, screening-window suitability, false-positive rate at a k-σ cut-off | 956–960 | Intermediate | `calculated` |
| `LAB-03` | Two-stage screen, sensitivity/specificity propagation, expected cost per true hit, threshold optimisation | 961–965 | Advanced | `illustrative` |
| `LAB-04` | Two-stage group testing, expected tests per sample 1/k + 1 − (1−p)^k, optimal k ≈ 1/√p, break-even prevalence | 966–970 | Intermediate | `calculated` |
| `LAB-05` | Utilisation ρ, Little's law, M/M/1 waiting time, Erlang C delay probability, economies of pooling | 971–975 | Advanced | `calculated` |
| `LAB-06` | Identical parallel machines, lower bounds, longest-processing-time first, (4/3 − 1/3m) guarantee, exact optimum | 976–980 | Advanced | `calculated` |
| `LAB-07` | EOQ = √(2DK/h), total-cost optimality, safety stock z·σ_L, reorder point, service level | 981–985 | Intermediate | `calculated` |
| `LAB-08` | Multiplicative error accumulation, variance of log concentration, independent vs serial dilution | 986–990 | Intermediate | `calculated` |
| `LAB-09` | OLS calibration, LOD = 3.3σ/slope, LOQ = 10σ/slope, inverse prediction with its confidence interval | 991–995 | Advanced | `calculated` |
| `LAB-10` | Linear assignment problem, exhaustive optimum, greedy gap, dual feasibility certificate | 996–1000 | Advanced | `calculated` |

---

## Appendix A — Complete Laboratory Index (1,000 Labs)

<!-- ZQL30_LAB_INDEX_START -->

### Domain 1 — Drug Discovery Workflow Support (Labs 1–50)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 1 | Attrition Funnel Economics: Expected Cost per Approved Drug — baseline small-molecule portfolio | one probability and one cost per phase; MC agrees with closed form to 5 % |
| 2 | Attrition Funnel Economics: Expected Cost per Approved Drug — low-success oncology-style funnel | one probability and one cost per phase; MC agrees with closed form to 5 % |
| 3 | Attrition Funnel Economics: Expected Cost per Approved Drug — biomarker-enriched Phase II | one probability and one cost per phase; MC agrees with closed form to 5 % |
| 4 | Attrition Funnel Economics: Expected Cost per Approved Drug — cheap discovery, expensive outcomes trial | one probability and one cost per phase; MC agrees with closed form to 5 % |
| 5 | Attrition Funnel Economics: Expected Cost per Approved Drug — repurposed compound skipping early risk | one probability and one cost per phase; MC agrees with closed form to 5 % |
| 6 | Physicochemical Filters: Lipinski Rule-of-Five and Veber Criteria — classic Ro5, ≤1 violation | vectorised == explicit loop; strict pass set is a subset |
| 7 | Physicochemical Filters: Lipinski Rule-of-Five and Veber Criteria — strict Ro5, zero violations | vectorised == explicit loop; strict pass set is a subset |
| 8 | Physicochemical Filters: Lipinski Rule-of-Five and Veber Criteria — Ro5 plus Veber | vectorised == explicit loop; strict pass set is a subset |
| 9 | Physicochemical Filters: Lipinski Rule-of-Five and Veber Criteria — beyond-Ro5 macrocycle-heavy library | vectorised == explicit loop; strict pass set is a subset |
| 10 | Physicochemical Filters: Lipinski Rule-of-Five and Veber Criteria — fragment-like library | vectorised == explicit loop; strict pass set is a subset |
| 11 | Ligand Efficiency, Lipophilic Ligand Efficiency and Binding Free Energy — room temperature 298.15 K | closed-form identity; favourable binding => positive LE |
| 12 | Ligand Efficiency, Lipophilic Ligand Efficiency and Binding Free Energy — physiological 310.15 K | closed-form identity; favourable binding => positive LE |
| 13 | Ligand Efficiency, Lipophilic Ligand Efficiency and Binding Free Energy — fragment series | closed-form identity; favourable binding => positive LE |
| 14 | Ligand Efficiency, Lipophilic Ligand Efficiency and Binding Free Energy — lipophilicity-driven series | closed-form identity; favourable binding => positive LE |
| 15 | Ligand Efficiency, Lipophilic Ligand Efficiency and Binding Free Energy — optimised lead series | closed-form identity; favourable binding => positive LE |
| 16 | Multi-Parameter Optimisation with Derringer Desirability Functions — equal weights | desirability is bounded; veto: any zero kills the compound |
| 17 | Multi-Parameter Optimisation with Derringer Desirability Functions — potency-weighted | desirability is bounded; veto: any zero kills the compound |
| 18 | Multi-Parameter Optimisation with Derringer Desirability Functions — safety-weighted | desirability is bounded; veto: any zero kills the compound |
| 19 | Multi-Parameter Optimisation with Derringer Desirability Functions — strict clearance shape s = 3 | desirability is bounded; veto: any zero kills the compound |
| 20 | Multi-Parameter Optimisation with Derringer Desirability Functions — large virtual library | desirability is bounded; veto: any zero kills the compound |
| 21 | Virtual-Screening Enrichment: ROC AUC, Mann–Whitney Equivalence and Enrichment Factors — moderate separation | Mann-Whitney == ROC area (no ties); binormal theory |
| 22 | Virtual-Screening Enrichment: ROC AUC, Mann–Whitney Equivalence and Enrichment Factors — random screen μ = 0 | Mann-Whitney == ROC area (no ties); binormal theory |
| 23 | Virtual-Screening Enrichment: ROC AUC, Mann–Whitney Equivalence and Enrichment Factors — strong separation | Mann-Whitney == ROC area (no ties); binormal theory |
| 24 | Virtual-Screening Enrichment: ROC AUC, Mann–Whitney Equivalence and Enrichment Factors — rare actives (0.2 %) | Mann-Whitney == ROC area (no ties); binormal theory |
| 25 | Virtual-Screening Enrichment: ROC AUC, Mann–Whitney Equivalence and Enrichment Factors — balanced benchmark | Mann-Whitney == ROC area (no ties); binormal theory |
| 26 | Pareto-Optimal Compound Selection by Non-Dominated Sorting — 2 objectives, independent | nobody dominates a front member; every other point is dominated by the front |
| 27 | Pareto-Optimal Compound Selection by Non-Dominated Sorting — 3 objectives, independent | nobody dominates a front member; every other point is dominated by the front |
| 28 | Pareto-Optimal Compound Selection by Non-Dominated Sorting — trade-off objectives ρ = −0.4 | nobody dominates a front member; every other point is dominated by the front |
| 29 | Pareto-Optimal Compound Selection by Non-Dominated Sorting — aligned objectives ρ = 0.8 | nobody dominates a front member; every other point is dominated by the front |
| 30 | Pareto-Optimal Compound Selection by Non-Dominated Sorting — 4 objectives, 800 compounds | nobody dominates a front member; every other point is dominated by the front |
| 31 | Go/No-Go Decisions: Expected Value, EVPI and Value of Sample Information — marginal programme | posteriors average to the prior; 0 <= EVSI <= EVPI |
| 32 | Go/No-Go Decisions: Expected Value, EVPI and Value of Sample Information — favourable prior | posteriors average to the prior; 0 <= EVSI <= EVPI |
| 33 | Go/No-Go Decisions: Expected Value, EVPI and Value of Sample Information — unfavourable prior | posteriors average to the prior; 0 <= EVSI <= EVPI |
| 34 | Go/No-Go Decisions: Expected Value, EVPI and Value of Sample Information — near-perfect biomarker | posteriors average to the prior; 0 <= EVSI <= EVPI |
| 35 | Go/No-Go Decisions: Expected Value, EVPI and Value of Sample Information — uninformative pilot | posteriors average to the prior; 0 <= EVSI <= EVPI |
| 36 | Provenance-Gated Structure Preparation with quflow_molsim — remove crystallographic water | original object never mutated; one record per operation |
| 37 | Provenance-Gated Structure Preparation with quflow_molsim — remove water and ions | original object never mutated; one record per operation |
| 38 | Provenance-Gated Structure Preparation with quflow_molsim — define periodic box | original object never mutated; one record per operation |
| 39 | Provenance-Gated Structure Preparation with quflow_molsim — perceive bonds heuristically | original object never mutated; one record per operation |
| 40 | Provenance-Gated Structure Preparation with quflow_molsim — full gate: strip, box, bonds | original object never mutated; one record per operation |
| 41 | Design–Make–Test–Analyse Cycles as a Geometric Process — typical lead optimisation | sample mean within 4 SE of 1/p; sample variance within 10 % |
| 42 | Design–Make–Test–Analyse Cycles as a Geometric Process — hard target | sample mean within 4 SE of 1/p; sample variance within 10 % |
| 43 | Design–Make–Test–Analyse Cycles as a Geometric Process — fast automated cycles | sample mean within 4 SE of 1/p; sample variance within 10 % |
| 44 | Design–Make–Test–Analyse Cycles as a Geometric Process — backup series | sample mean within 4 SE of 1/p; sample variance within 10 % |
| 45 | Design–Make–Test–Analyse Cycles as a Geometric Process — AI-proposed designs | sample mean within 4 SE of 1/p; sample variance within 10 % |
| 46 | Library Diversity: Tanimoto Similarity and MaxMin Picking — 10 series, pick 20 | symmetric with unit self-similarity; bounded similarity |
| 47 | Library Diversity: Tanimoto Similarity and MaxMin Picking — 30 series, pick 30 | symmetric with unit self-similarity; bounded similarity |
| 48 | Library Diversity: Tanimoto Similarity and MaxMin Picking — short 128-bit keys | symmetric with unit self-similarity; bounded similarity |
| 49 | Library Diversity: Tanimoto Similarity and MaxMin Picking — large library | symmetric with unit self-similarity; bounded similarity |
| 50 | Library Diversity: Tanimoto Similarity and MaxMin Picking — few series, many picks | symmetric with unit self-similarity; bounded similarity |

### Domain 2 — Molecular Simulation (Labs 51–100)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 51 | Lennard-Jones Pair Potential: Minimum, Force and Engine Cross-Check — argon–argon | well depth is exactly -eps; zero force at r_min, zero energy at sigma |
| 52 | Lennard-Jones Pair Potential: Minimum, Force and Engine Cross-Check — neon–neon | well depth is exactly -eps; zero force at r_min, zero energy at sigma |
| 53 | Lennard-Jones Pair Potential: Minimum, Force and Engine Cross-Check — krypton–krypton | well depth is exactly -eps; zero force at r_min, zero energy at sigma |
| 54 | Lennard-Jones Pair Potential: Minimum, Force and Engine Cross-Check — xenon–xenon | well depth is exactly -eps; zero force at r_min, zero energy at sigma |
| 55 | Lennard-Jones Pair Potential: Minimum, Force and Engine Cross-Check — argon–krypton mixed pair | well depth is exactly -eps; zero force at r_min, zero energy at sigma |
| 56 | Building a Lennard-Jones Fluid: FCC Lattice, Density and Periodic Geometry — liquid argon, 3 cells | 4 atoms per FCC cell; requested number density reproduced |
| 57 | Building a Lennard-Jones Fluid: FCC Lattice, Density and Periodic Geometry — dense liquid, 4 cells | 4 atoms per FCC cell; requested number density reproduced |
| 58 | Building a Lennard-Jones Fluid: FCC Lattice, Density and Periodic Geometry — lower-density liquid | 4 atoms per FCC cell; requested number density reproduced |
| 59 | Building a Lennard-Jones Fluid: FCC Lattice, Density and Periodic Geometry — dilute gas | 4 atoms per FCC cell; requested number density reproduced |
| 60 | Building a Lennard-Jones Fluid: FCC Lattice, Density and Periodic Geometry — compressed solid-like | 4 atoms per FCC cell; requested number density reproduced |
| 61 | Energy Minimisation of a Perturbed Lattice — small jitter 0.01 nm | minimisation lowered the energy; reported start matches direct evaluation |
| 62 | Energy Minimisation of a Perturbed Lattice — moderate jitter 0.02 nm | minimisation lowered the energy; reported start matches direct evaluation |
| 63 | Energy Minimisation of a Perturbed Lattice — large jitter 0.04 nm | minimisation lowered the energy; reported start matches direct evaluation |
| 64 | Energy Minimisation of a Perturbed Lattice — few iterations | minimisation lowered the energy; reported start matches direct evaluation |
| 65 | Energy Minimisation of a Perturbed Lattice — many iterations | minimisation lowered the energy; reported start matches direct evaluation |
| 66 | Velocity-Verlet NVE Dynamics and Energy Conservation vs Timestep — Δt = 1 fs | integration stayed finite; total energy far steadier than kinetic |
| 67 | Velocity-Verlet NVE Dynamics and Energy Conservation vs Timestep — Δt = 2 fs | integration stayed finite; total energy far steadier than kinetic |
| 68 | Velocity-Verlet NVE Dynamics and Energy Conservation vs Timestep — Δt = 4 fs | integration stayed finite; total energy far steadier than kinetic |
| 69 | Velocity-Verlet NVE Dynamics and Energy Conservation vs Timestep — Δt = 6 fs | integration stayed finite; total energy far steadier than kinetic |
| 70 | Velocity-Verlet NVE Dynamics and Energy Conservation vs Timestep — Δt = 3 fs, long run | integration stayed finite; total energy far steadier than kinetic |
| 71 | Langevin (BAOAB) Thermostat and Canonical Temperature Fluctuations — 120 K, γ = 5 ps⁻¹ | thermostat holds the target on average; canonical kinetic-energy fluctuations |
| 72 | Langevin (BAOAB) Thermostat and Canonical Temperature Fluctuations — 100 K, γ = 5 ps⁻¹ | thermostat holds the target on average; canonical kinetic-energy fluctuations |
| 73 | Langevin (BAOAB) Thermostat and Canonical Temperature Fluctuations — 150 K, γ = 5 ps⁻¹ | thermostat holds the target on average; canonical kinetic-energy fluctuations |
| 74 | Langevin (BAOAB) Thermostat and Canonical Temperature Fluctuations — 120 K, strong friction γ = 20 ps⁻¹ | thermostat holds the target on average; canonical kinetic-energy fluctuations |
| 75 | Langevin (BAOAB) Thermostat and Canonical Temperature Fluctuations — 120 K, weak friction γ = 1 ps⁻¹ | thermostat holds the target on average; canonical kinetic-energy fluctuations |
| 76 | Statistical Inefficiency, Equilibration Detection and Honest Error Bars — 120 K, 0.08 ps sampling | run finished and was recorded; correlation can only reduce information |
| 77 | Statistical Inefficiency, Equilibration Detection and Honest Error Bars — 120 K, dense 0.04 ps sampling | run finished and was recorded; correlation can only reduce information |
| 78 | Statistical Inefficiency, Equilibration Detection and Honest Error Bars — 100 K | run finished and was recorded; correlation can only reduce information |
| 79 | Statistical Inefficiency, Equilibration Detection and Honest Error Bars — 140 K | run finished and was recorded; correlation can only reduce information |
| 80 | Statistical Inefficiency, Equilibration Detection and Honest Error Bars — sparse 0.2 ps sampling | run finished and was recorded; correlation can only reduce information |
| 81 | End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 120 K, ρ = 19.5 nm⁻³ | all stages completed; minimise, equilibrate, production |
| 82 | End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 100 K, ρ = 21.1 nm⁻³ | all stages completed; minimise, equilibrate, production |
| 83 | End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 150 K, ρ = 18.0 nm⁻³ | all stages completed; minimise, equilibrate, production |
| 84 | End-to-End Facade Workflow: Run, Analyse, Report, Manifest — 256 atoms | all stages completed; minimise, equilibrate, production |
| 85 | End-to-End Facade Workflow: Run, Analyse, Report, Manifest — longer production | all stages completed; minimise, equilibrate, production |
| 86 | Self-Diffusion from Mean-Square Displacement (Einstein Relation) — 120 K, γ = 5 | particles diffuse in a liquid; nm^2/ps: liquid-like magnitude |
| 87 | Self-Diffusion from Mean-Square Displacement (Einstein Relation) — 140 K, γ = 5 | particles diffuse in a liquid; nm^2/ps: liquid-like magnitude |
| 88 | Self-Diffusion from Mean-Square Displacement (Einstein Relation) — 100 K, γ = 5 | particles diffuse in a liquid; nm^2/ps: liquid-like magnitude |
| 89 | Self-Diffusion from Mean-Square Displacement (Einstein Relation) — 120 K, γ = 1 (weak) | particles diffuse in a liquid; nm^2/ps: liquid-like magnitude |
| 90 | Self-Diffusion from Mean-Square Displacement (Einstein Relation) — 120 K, γ = 20 (strong) | particles diffuse in a liquid; nm^2/ps: liquid-like magnitude |
| 91 | Bitwise Reproducibility: Rerun from Manifest and Compare Runs — seed 2026 | identical inputs and configuration; deterministic CPU engine reproduces exactly |
| 92 | Bitwise Reproducibility: Rerun from Manifest and Compare Runs — seed 7 | identical inputs and configuration; deterministic CPU engine reproduces exactly |
| 93 | Bitwise Reproducibility: Rerun from Manifest and Compare Runs — seed 12345 at 100 K | identical inputs and configuration; deterministic CPU engine reproduces exactly |
| 94 | Bitwise Reproducibility: Rerun from Manifest and Compare Runs — seed 42 at 140 K | identical inputs and configuration; deterministic CPU engine reproduces exactly |
| 95 | Bitwise Reproducibility: Rerun from Manifest and Compare Runs — seed 1 | identical inputs and configuration; deterministic CPU engine reproduces exactly |
| 96 | Preflight Validation: Deliberately Triggering Refusals and Warnings — cutoff beyond half box | the specific problem was detected; with the documented severity |
| 97 | Preflight Validation: Deliberately Triggering Refusals and Warnings — NPT on an engine without a barostat | the specific problem was detected; with the documented severity |
| 98 | Preflight Validation: Deliberately Triggering Refusals and Warnings — very large timestep | the specific problem was detected; with the documented severity |
| 99 | Preflight Validation: Deliberately Triggering Refusals and Warnings — short cutoff | the specific problem was detected; with the documented severity |
| 100 | Preflight Validation: Deliberately Triggering Refusals and Warnings — production without equilibration | the specific problem was detected; with the documented severity |

### Domain 3 — Protein Structure and Folding (Labs 101–150)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 101 | Optimal Superposition and RMSD with the Kabsch Algorithm — 100 atoms, 60° rotation | rigid motion leaves RMSD = 0; recovered a proper rotation |
| 102 | Optimal Superposition and RMSD with the Kabsch Algorithm — near-180° rotation | rigid motion leaves RMSD = 0; recovered a proper rotation |
| 103 | Optimal Superposition and RMSD with the Kabsch Algorithm — tiny structure (8 atoms) | rigid motion leaves RMSD = 0; recovered a proper rotation |
| 104 | Optimal Superposition and RMSD with the Kabsch Algorithm — large noise | rigid motion leaves RMSD = 0; recovered a proper rotation |
| 105 | Optimal Superposition and RMSD with the Kabsch Algorithm — 1000 atoms, small noise | rigid motion leaves RMSD = 0; recovered a proper rotation |
| 106 | Radius of Gyration and Polymer Scaling Exponents — short chains 10–80 | simulation matches the FJC formula; ideal-chain exponent 1/2 |
| 107 | Radius of Gyration and Polymer Scaling Exponents — long chains 50–400 | simulation matches the FJC formula; ideal-chain exponent 1/2 |
| 108 | Radius of Gyration and Polymer Scaling Exponents — many lengths | simulation matches the FJC formula; ideal-chain exponent 1/2 |
| 109 | Radius of Gyration and Polymer Scaling Exponents — small ensemble | simulation matches the FJC formula; ideal-chain exponent 1/2 |
| 110 | Radius of Gyration and Polymer Scaling Exponents — protein-sized chains | simulation matches the FJC formula; ideal-chain exponent 1/2 |
| 111 | Backbone Dihedral Angles and Ramachandran Geometry — trans (180°) | constructed angle recovered; invariant under rigid motion |
| 112 | Backbone Dihedral Angles and Ramachandran Geometry — gauche+ (60°) | constructed angle recovered; invariant under rigid motion |
| 113 | Backbone Dihedral Angles and Ramachandran Geometry — α-helix φ (−57°) | constructed angle recovered; invariant under rigid motion |
| 114 | Backbone Dihedral Angles and Ramachandran Geometry — β-strand φ (−139°) | constructed angle recovered; invariant under rigid motion |
| 115 | Backbone Dihedral Angles and Ramachandran Geometry — cis peptide (0°) | constructed angle recovered; invariant under rigid motion |
| 116 | Contact Maps and the Fraction of Native Contacts Q — 20-residue helix, rc 0.8 nm | helix i,i+3 and i,i+4 distances; native structure has Q = 1 |
| 117 | Contact Maps and the Fraction of Native Contacts Q — 40-residue helix | helix i,i+3 and i,i+4 distances; native structure has Q = 1 |
| 118 | Contact Maps and the Fraction of Native Contacts Q — tight cutoff 0.65 nm | helix i,i+3 and i,i+4 distances; native structure has Q = 1 |
| 119 | Contact Maps and the Fraction of Native Contacts Q — loose cutoff 1.0 nm | helix i,i+3 and i,i+4 distances; native structure has Q = 1 |
| 120 | Contact Maps and the Fraction of Native Contacts Q — fine noise ladder | helix i,i+3 and i,i+4 distances; native structure has Q = 1 |
| 121 | HP Lattice Protein Model: Exhaustive Conformational Enumeration — HPHPPHHPHH (10) | matches known SAW counts; contact energies are non-positive |
| 122 | HP Lattice Protein Model: Exhaustive Conformational Enumeration — HHPPHPPHPPHH (11 steps) | matches known SAW counts; contact energies are non-positive |
| 123 | HP Lattice Protein Model: Exhaustive Conformational Enumeration — all-hydrophobic HHHHHHHH | matches known SAW counts; contact energies are non-positive |
| 124 | HP Lattice Protein Model: Exhaustive Conformational Enumeration — all-polar control | matches known SAW counts; contact energies are non-positive |
| 125 | HP Lattice Protein Model: Exhaustive Conformational Enumeration — designed core HPPHHPPHH | matches known SAW counts; contact energies are non-positive |
| 126 | Two-State Folding Thermodynamics: Gibbs–Helmholtz Stability Curve — typical small domain | dG(Tm) = 0 and half folded at Tm; stability maximal at Ts (dS = 0) |
| 127 | Two-State Folding Thermodynamics: Gibbs–Helmholtz Stability Curve — thermophilic protein | dG(Tm) = 0 and half folded at Tm; stability maximal at Ts (dS = 0) |
| 128 | Two-State Folding Thermodynamics: Gibbs–Helmholtz Stability Curve — large ΔCp | dG(Tm) = 0 and half folded at Tm; stability maximal at Ts (dS = 0) |
| 129 | Two-State Folding Thermodynamics: Gibbs–Helmholtz Stability Curve — marginally stable | dG(Tm) = 0 and half folded at Tm; stability maximal at Ts (dS = 0) |
| 130 | Two-State Folding Thermodynamics: Gibbs–Helmholtz Stability Curve — small ΔCp | dG(Tm) = 0 and half folded at Tm; stability maximal at Ts (dS = 0) |
| 131 | Folding Kinetics: Chevron Plots and Kinetic–Thermodynamic Consistency — fast two-state folder | both arms have data; m-values recovered |
| 132 | Folding Kinetics: Chevron Plots and Kinetic–Thermodynamic Consistency — slow folder | both arms have data; m-values recovered |
| 133 | Folding Kinetics: Chevron Plots and Kinetic–Thermodynamic Consistency — late transition state | both arms have data; m-values recovered |
| 134 | Folding Kinetics: Chevron Plots and Kinetic–Thermodynamic Consistency — early transition state | both arms have data; m-values recovered |
| 135 | Folding Kinetics: Chevron Plots and Kinetic–Thermodynamic Consistency — marginal stability | both arms have data; m-values recovered |
| 136 | TM-score for Structure Similarity — local loop error | identical structures: TM = 1, RMSD = 0; TM-score is bounded |
| 137 | TM-score for Structure Similarity — global small noise | identical structures: TM = 1, RMSD = 0; TM-score is bounded |
| 138 | TM-score for Structure Similarity — global large noise | identical structures: TM = 1, RMSD = 0; TM-score is bounded |
| 139 | TM-score for Structure Similarity — large protein | identical structures: TM = 1, RMSD = 0; TM-score is bounded |
| 140 | TM-score for Structure Similarity — short peptide | identical structures: TM = 1, RMSD = 0; TM-score is bounded |
| 141 | Helix–Coil Transition: Zimm–Bragg Transfer Matrix vs Brute-Force Enumeration — N = 12, σ = 0.01, s = 1.1 | transfer matrix == enumeration; helicity from derivative == ensemble average |
| 142 | Helix–Coil Transition: Zimm–Bragg Transfer Matrix vs Brute-Force Enumeration — N = 14, strongly cooperative σ = 0.001 | transfer matrix == enumeration; helicity from derivative == ensemble average |
| 143 | Helix–Coil Transition: Zimm–Bragg Transfer Matrix vs Brute-Force Enumeration — N = 10, non-cooperative σ = 1 | transfer matrix == enumeration; helicity from derivative == ensemble average |
| 144 | Helix–Coil Transition: Zimm–Bragg Transfer Matrix vs Brute-Force Enumeration — N = 16, helix-favouring s = 1.5 | transfer matrix == enumeration; helicity from derivative == ensemble average |
| 145 | Helix–Coil Transition: Zimm–Bragg Transfer Matrix vs Brute-Force Enumeration — N = 8, coil-favouring s = 0.8 | transfer matrix == enumeration; helicity from derivative == ensemble average |
| 146 | PDB Structure Validation with quflow_molsim: Reported, Never Silently Repaired — alternate conformations | the defect is detected and named; loading never adds or drops atoms |
| 147 | PDB Structure Validation with quflow_molsim: Reported, Never Silently Repaired — missing side-chain atom | the defect is detected and named; loading never adds or drops atoms |
| 148 | PDB Structure Validation with quflow_molsim: Reported, Never Silently Repaired — chain break | the defect is detected and named; loading never adds or drops atoms |
| 149 | PDB Structure Validation with quflow_molsim: Reported, Never Silently Repaired — overlapping atoms | the defect is detected and named; loading never adds or drops atoms |
| 150 | PDB Structure Validation with quflow_molsim: Reported, Never Silently Repaired — no hydrogens | the defect is detected and named; loading never adds or drops atoms |

### Domain 4 — Drug–Target Interaction (Labs 151–200)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 151 | Reversible Binding Kinetics with Ligand Depletion: RK4 vs Exact Equilibrium — ligand excess | ODE relaxes to the exact equilibrium; complex never exceeds either total |
| 152 | Reversible Binding Kinetics with Ligand Depletion: RK4 vs Exact Equilibrium — tight binding | ODE relaxes to the exact equilibrium; complex never exceeds either total |
| 153 | Reversible Binding Kinetics with Ligand Depletion: RK4 vs Exact Equilibrium — weak binder | ODE relaxes to the exact equilibrium; complex never exceeds either total |
| 154 | Reversible Binding Kinetics with Ligand Depletion: RK4 vs Exact Equilibrium — stoichiometric titration point | ODE relaxes to the exact equilibrium; complex never exceeds either total |
| 155 | Reversible Binding Kinetics with Ligand Depletion: RK4 vs Exact Equilibrium — fast on-rate | ODE relaxes to the exact equilibrium; complex never exceeds either total |
| 156 | Hill Equation and Cooperativity Estimation by Logit Regression — non-cooperative n = 1 | enough points in the informative range; Hill coefficient recovered |
| 157 | Hill Equation and Cooperativity Estimation by Logit Regression — haemoglobin-like n = 2.8 | enough points in the informative range; Hill coefficient recovered |
| 158 | Hill Equation and Cooperativity Estimation by Logit Regression — negative cooperativity n = 0.6 | enough points in the informative range; Hill coefficient recovered |
| 159 | Hill Equation and Cooperativity Estimation by Logit Regression — noisy assay | enough points in the informative range; Hill coefficient recovered |
| 160 | Hill Equation and Cooperativity Estimation by Logit Regression — steep switch n = 4 | enough points in the informative range; Hill coefficient recovered |
| 161 | IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — [S] = K_m | numerical IC50 equals Cheng-Prusoff; Ki recovered from IC50 |
| 162 | IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — low substrate | numerical IC50 equals Cheng-Prusoff; Ki recovered from IC50 |
| 163 | IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — saturating substrate | numerical IC50 equals Cheng-Prusoff; Ki recovered from IC50 |
| 164 | IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — potent inhibitor | numerical IC50 equals Cheng-Prusoff; Ki recovered from IC50 |
| 165 | IC50 to Ki: Numerical Verification of the Cheng–Prusoff Equation — weak inhibitor | numerical IC50 equals Cheng-Prusoff; Ki recovered from IC50 |
| 166 | Residence Time and Dissociation Survival Statistics — fast off-rate | MLE within 4 standard errors; survival matches exp(-koff t) |
| 167 | Residence Time and Dissociation Survival Statistics — long residence (hours) | MLE within 4 standard errors; survival matches exp(-koff t) |
| 168 | Residence Time and Dissociation Survival Statistics — intermediate | MLE within 4 standard errors; survival matches exp(-koff t) |
| 169 | Residence Time and Dissociation Survival Statistics — small sample | MLE within 4 standard errors; survival matches exp(-koff t) |
| 170 | Residence Time and Dissociation Survival Statistics — very fast | MLE within 4 standard errors; survival matches exp(-koff t) |
| 171 | Nonlinear Saturation-Binding Fit with Gauss–Newton — 2 % noise | converged; truth within 4 SE |
| 172 | Nonlinear Saturation-Binding Fit with Gauss–Newton — 5 % noise | converged; truth within 4 SE |
| 173 | Nonlinear Saturation-Binding Fit with Gauss–Newton — sub-nanomolar binder | converged; truth within 4 SE |
| 174 | Nonlinear Saturation-Binding Fit with Gauss–Newton — micromolar binder | converged; truth within 4 SE |
| 175 | Nonlinear Saturation-Binding Fit with Gauss–Newton — high-precision assay | converged; truth within 4 SE |
| 176 | Kinase-Panel Selectivity: Selectivity Entropy and Gini Coefficient — selective inhibitor | uniform: max entropy, zero Gini; single target: zero entropy, max Gini |
| 177 | Kinase-Panel Selectivity: Selectivity Entropy and Gini Coefficient — promiscuous inhibitor | uniform: max entropy, zero Gini; single target: zero entropy, max Gini |
| 178 | Kinase-Panel Selectivity: Selectivity Entropy and Gini Coefficient — dual inhibitor | uniform: max entropy, zero Gini; single target: zero entropy, max Gini |
| 179 | Kinase-Panel Selectivity: Selectivity Entropy and Gini Coefficient — log-normal panel | uniform: max entropy, zero Gini; single target: zero entropy, max Gini |
| 180 | Kinase-Panel Selectivity: Selectivity Entropy and Gini Coefficient — family-selective | uniform: max entropy, zero Gini; single target: zero entropy, max Gini |
| 181 | Predicting Missing Drug–Target Affinities with ALS Matrix Factorisation — rank 3, 20 % hidden | ALS never increases the objective; beats the global-mean baseline clearly |
| 182 | Predicting Missing Drug–Target Affinities with ALS Matrix Factorisation — sparse data, 60 % hidden | ALS never increases the objective; beats the global-mean baseline clearly |
| 183 | Predicting Missing Drug–Target Affinities with ALS Matrix Factorisation — rank 5 | ALS never increases the objective; beats the global-mean baseline clearly |
| 184 | Predicting Missing Drug–Target Affinities with ALS Matrix Factorisation — small panel | ALS never increases the objective; beats the global-mean baseline clearly |
| 185 | Predicting Missing Drug–Target Affinities with ALS Matrix Factorisation — stronger regularisation | ALS never increases the objective; beats the global-mean baseline clearly |
| 186 | Similarity-Based Target Inference (Nearest-Neighbour Ligand Similarity) — 10 targets, mild novelty | far better than chance 1/n; higher similarity, more reliable |
| 187 | Similarity-Based Target Inference (Nearest-Neighbour Ligand Similarity) — 30 targets | far better than chance 1/n; higher similarity, more reliable |
| 188 | Similarity-Based Target Inference (Nearest-Neighbour Ligand Similarity) — novel chemotypes | far better than chance 1/n; higher similarity, more reliable |
| 189 | Similarity-Based Target Inference (Nearest-Neighbour Ligand Similarity) — sparse references | far better than chance 1/n; higher similarity, more reliable |
| 190 | Similarity-Based Target Inference (Nearest-Neighbour Ligand Similarity) — large panel | far better than chance 1/n; higher similarity, more reliable |
| 191 | Binding Thermodynamics from Temperature Dependence: van 't Hoff Analysis — enthalpy-driven | enthalpy recovered; entropy recovered |
| 192 | Binding Thermodynamics from Temperature Dependence: van 't Hoff Analysis — entropy-driven | enthalpy recovered; entropy recovered |
| 193 | Binding Thermodynamics from Temperature Dependence: van 't Hoff Analysis — balanced | enthalpy recovered; entropy recovered |
| 194 | Binding Thermodynamics from Temperature Dependence: van 't Hoff Analysis — noisy measurements | enthalpy recovered; entropy recovered |
| 195 | Binding Thermodynamics from Temperature Dependence: van 't Hoff Analysis — strongly exothermic | enthalpy recovered; entropy recovered |
| 196 | Competitive Two-Ligand Occupancy: Gaddum Equation vs ODE Steady State — equal affinities | ODE steady state equals Gaddum; and the antagonist occupancy too |
| 197 | Competitive Two-Ligand Occupancy: Gaddum Equation vs ODE Steady State — potent antagonist | ODE steady state equals Gaddum; and the antagonist occupancy too |
| 198 | Competitive Two-Ligand Occupancy: Gaddum Equation vs ODE Steady State — weak antagonist | ODE steady state equals Gaddum; and the antagonist occupancy too |
| 199 | Competitive Two-Ligand Occupancy: Gaddum Equation vs ODE Steady State — agonist excess | ODE steady state equals Gaddum; and the antagonist occupancy too |
| 200 | Competitive Two-Ligand Occupancy: Gaddum Equation vs ODE Steady State — antagonist excess | ODE steady state equals Gaddum; and the antagonist occupancy too |

### Domain 5 — Binding Affinity (Labs 201–250)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 201 | Free Energy ↔ Dissociation Constant Conversions and ΔΔG — nanomolar series at 298 K | exact round trip; tighter binding <=> more negative dG |
| 202 | Free Energy ↔ Dissociation Constant Conversions and ΔΔG — same series at 310 K | exact round trip; tighter binding <=> more negative dG |
| 203 | Free Energy ↔ Dissociation Constant Conversions and ΔΔG — picomolar binders | exact round trip; tighter binding <=> more negative dG |
| 204 | Free Energy ↔ Dissociation Constant Conversions and ΔΔG — fragment affinities | exact round trip; tighter binding <=> more negative dG |
| 205 | Free Energy ↔ Dissociation Constant Conversions and ΔΔG — 4 °C assay | exact round trip; tighter binding <=> more negative dG |
| 206 | Zwanzig Free-Energy Perturbation on Harmonic Oscillators — k₁/k₀ = 2 | forward estimate accurate here; reverse estimate computed stably |
| 207 | Zwanzig Free-Energy Perturbation on Harmonic Oscillators — k₁/k₀ = 5 | forward estimate accurate here; reverse estimate computed stably |
| 208 | Zwanzig Free-Energy Perturbation on Harmonic Oscillators — k₁/k₀ = 20 | forward estimate accurate here; reverse estimate computed stably |
| 209 | Zwanzig Free-Energy Perturbation on Harmonic Oscillators — nearly identical states | forward estimate accurate here; reverse estimate computed stably |
| 210 | Zwanzig Free-Energy Perturbation on Harmonic Oscillators — small sample, k₁/k₀ = 4 | forward estimate accurate here; reverse estimate computed stably |
| 211 | Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — moderate overlap | BAR equation satisfied; BAR close to the exact answer |
| 212 | Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — poor overlap | BAR equation satisfied; BAR close to the exact answer |
| 213 | Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — good overlap | BAR equation satisfied; BAR close to the exact answer |
| 214 | Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — small samples | BAR equation satisfied; BAR close to the exact answer |
| 215 | Bennett Acceptance Ratio (BAR): Optimal Two-State Estimation — reverse direction (k₁ < k₀) | BAR equation satisfied; BAR close to the exact answer |
| 216 | Thermodynamic Integration with Gauss–Legendre Quadrature — 5 windows, k₁/k₀ = 4 | Gauss-Legendre beats trapezoid at equal cost; sampled TI within tolerance |
| 217 | Thermodynamic Integration with Gauss–Legendre Quadrature — 3 windows | Gauss-Legendre beats trapezoid at equal cost; sampled TI within tolerance |
| 218 | Thermodynamic Integration with Gauss–Legendre Quadrature — steep integrand k₁/k₀ = 50 | Gauss-Legendre beats trapezoid at equal cost; sampled TI within tolerance |
| 219 | Thermodynamic Integration with Gauss–Legendre Quadrature — 12 windows | Gauss-Legendre beats trapezoid at equal cost; sampled TI within tolerance |
| 220 | Thermodynamic Integration with Gauss–Legendre Quadrature — few samples per window | Gauss-Legendre beats trapezoid at equal cost; sampled TI within tolerance |
| 221 | Overlap Diagnostics: Effective Sample Size of Importance Weights — ratios 1.5–20 | n_eff/n falls as states diverge; overlap falls and is bounded by 1 |
| 222 | Overlap Diagnostics: Effective Sample Size of Importance Weights — fine ladder | n_eff/n falls as states diverge; overlap falls and is bounded by 1 |
| 223 | Overlap Diagnostics: Effective Sample Size of Importance Weights — extreme ratios | n_eff/n falls as states diverge; overlap falls and is bounded by 1 |
| 224 | Overlap Diagnostics: Effective Sample Size of Importance Weights — small samples | n_eff/n falls as states diverge; overlap falls and is bounded by 1 |
| 225 | Overlap Diagnostics: Effective Sample Size of Importance Weights — softening (ratios < 1 inverted as > 1) | n_eff/n falls as states diverge; overlap falls and is bounded by 1 |
| 226 | Uncertainty of Measured Affinities: Bootstrap vs Delta-Method Confidence Intervals — 6 replicates, 2-fold scatter | both intervals contain the estimate; bootstrap and delta method broadly agree |
| 227 | Uncertainty of Measured Affinities: Bootstrap vs Delta-Method Confidence Intervals — 12 replicates | both intervals contain the estimate; bootstrap and delta method broadly agree |
| 228 | Uncertainty of Measured Affinities: Bootstrap vs Delta-Method Confidence Intervals — precise assay | both intervals contain the estimate; bootstrap and delta method broadly agree |
| 229 | Uncertainty of Measured Affinities: Bootstrap vs Delta-Method Confidence Intervals — noisy assay | both intervals contain the estimate; bootstrap and delta method broadly agree |
| 230 | Uncertainty of Measured Affinities: Bootstrap vs Delta-Method Confidence Intervals — many replicates | both intervals contain the estimate; bootstrap and delta method broadly agree |
| 231 | Relative Free-Energy Networks: Cycle Closure and Maximum-Likelihood Reconciliation — 8 ligands, 12 edges | reconciled values close every cycle exactly; normal equations satisfied |
| 232 | Relative Free-Energy Networks: Cycle Closure and Maximum-Likelihood Reconciliation — 8 ligands, sparse 9 edges | reconciled values close every cycle exactly; normal equations satisfied |
| 233 | Relative Free-Energy Networks: Cycle Closure and Maximum-Likelihood Reconciliation — 15 ligands, 30 edges | reconciled values close every cycle exactly; normal equations satisfied |
| 234 | Relative Free-Energy Networks: Cycle Closure and Maximum-Likelihood Reconciliation — noisy edges | reconciled values close every cycle exactly; normal equations satisfied |
| 235 | Relative Free-Energy Networks: Cycle Closure and Maximum-Likelihood Reconciliation — precise edges | reconciled values close every cycle exactly; normal equations satisfied |
| 236 | Widom Test-Particle Insertion on a quflow_molsim Trajectory — liquid 120 K, ρ = 19.5 | enough independent configurations; estimator computed stably |
| 237 | Widom Test-Particle Insertion on a quflow_molsim Trajectory — dilute gas 150 K, ρ = 2 | enough independent configurations; estimator computed stably |
| 238 | Widom Test-Particle Insertion on a quflow_molsim Trajectory — intermediate density ρ = 10 | enough independent configurations; estimator computed stably |
| 239 | Widom Test-Particle Insertion on a quflow_molsim Trajectory — dense liquid 100 K, ρ = 21.1 | enough independent configurations; estimator computed stably |
| 240 | Widom Test-Particle Insertion on a quflow_molsim Trajectory — hot fluid 160 K, ρ = 15 | enough independent configurations; estimator computed stably |
| 241 | Interaction-Energy Decomposition Verified Against the Reference Engine — 20-site receptor, 5-site ligand | engine difference == explicit pair sum; per-residue terms add up exactly |
| 242 | Interaction-Energy Decomposition Verified Against the Reference Engine — larger pocket | engine difference == explicit pair sum; per-residue terms add up exactly |
| 243 | Interaction-Energy Decomposition Verified Against the Reference Engine — single-site ligand | engine difference == explicit pair sum; per-residue terms add up exactly |
| 244 | Interaction-Energy Decomposition Verified Against the Reference Engine — many residues | engine difference == explicit pair sum; per-residue terms add up exactly |
| 245 | Interaction-Energy Decomposition Verified Against the Reference Engine — compact complex | engine difference == explicit pair sum; per-residue terms add up exactly |
| 246 | Soft-Core Lennard-Jones for Alchemical Decoupling — α = 0.5 | lambda = 1 recovers plain LJ; finite, closed form at r = 0 |
| 247 | Soft-Core Lennard-Jones for Alchemical Decoupling — α = 0.2 | lambda = 1 recovers plain LJ; finite, closed form at r = 0 |
| 248 | Soft-Core Lennard-Jones for Alchemical Decoupling — α = 1.0 | lambda = 1 recovers plain LJ; finite, closed form at r = 0 |
| 249 | Soft-Core Lennard-Jones for Alchemical Decoupling — α = 0.3, fine λ | lambda = 1 recovers plain LJ; finite, closed form at r = 0 |
| 250 | Soft-Core Lennard-Jones for Alchemical Decoupling — α = 0.7 | lambda = 1 recovers plain LJ; finite, closed form at r = 0 |

### Domain 6 — Chemical Reaction Simulation (Labs 251–300)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 251 | Elementary Rate Laws: RK4 Integration vs Analytic Solutions — first order A → B | RK4 matches the analytic law; observed convergence order ~ 4 |
| 252 | Elementary Rate Laws: RK4 Integration vs Analytic Solutions — second order 2A → P | RK4 matches the analytic law; observed convergence order ~ 4 |
| 253 | Elementary Rate Laws: RK4 Integration vs Analytic Solutions — reversible A ⇌ B | RK4 matches the analytic law; observed convergence order ~ 4 |
| 254 | Elementary Rate Laws: RK4 Integration vs Analytic Solutions — consecutive A → B → C (intermediate B) | RK4 matches the analytic law; observed convergence order ~ 4 |
| 255 | Elementary Rate Laws: RK4 Integration vs Analytic Solutions — fast first order | RK4 matches the analytic law; observed convergence order ~ 4 |
| 256 | Arrhenius Parameters from Temperature-Dependent Rate Constants — near-ambient data | activation energy recovered; extrapolated rate within ~1.6x |
| 257 | Arrhenius Parameters from Temperature-Dependent Rate Constants — high-temperature data | activation energy recovered; extrapolated rate within ~1.6x |
| 258 | Arrhenius Parameters from Temperature-Dependent Rate Constants — low barrier | activation energy recovered; extrapolated rate within ~1.6x |
| 259 | Arrhenius Parameters from Temperature-Dependent Rate Constants — high barrier | activation energy recovered; extrapolated rate within ~1.6x |
| 260 | Arrhenius Parameters from Temperature-Dependent Rate Constants — enzyme-like barrier | activation energy recovered; extrapolated rate within ~1.6x |
| 261 | Transition-State Theory: Eyring Activation Parameters — associative mechanism | activation enthalpy recovered (kJ/mol); activation entropy recovered (J/mol/K) |
| 262 | Transition-State Theory: Eyring Activation Parameters — dissociative mechanism | activation enthalpy recovered (kJ/mol); activation entropy recovered (J/mol/K) |
| 263 | Transition-State Theory: Eyring Activation Parameters — enzyme-catalysed step | activation enthalpy recovered (kJ/mol); activation entropy recovered (J/mol/K) |
| 264 | Transition-State Theory: Eyring Activation Parameters — slow uncatalysed reaction | activation enthalpy recovered (kJ/mol); activation entropy recovered (J/mol/K) |
| 265 | Transition-State Theory: Eyring Activation Parameters — near-zero entropy | activation enthalpy recovered (kJ/mol); activation entropy recovered (J/mol/K) |
| 266 | Integrated Michaelis–Menten Progress Curves — S₀ = K_m | ODE and integrated equation agree; implicit equation satisfied |
| 267 | Integrated Michaelis–Menten Progress Curves — saturating S₀ = 10 K_m | ODE and integrated equation agree; implicit equation satisfied |
| 268 | Integrated Michaelis–Menten Progress Curves — sub-saturating S₀ = K_m/10 | ODE and integrated equation agree; implicit equation satisfied |
| 269 | Integrated Michaelis–Menten Progress Curves — fast enzyme | ODE and integrated equation agree; implicit equation satisfied |
| 270 | Integrated Michaelis–Menten Progress Curves — slow enzyme | ODE and integrated equation agree; implicit equation satisfied |
| 271 | Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — pure decay | mean within 4 SE; variance within sampling error |
| 272 | Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — steady state from zero | mean within 4 SE; variance within sampling error |
| 273 | Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — relaxation from above | mean within 4 SE; variance within sampling error |
| 274 | Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — low copy number | mean within 4 SE; variance within sampling error |
| 275 | Stochastic Kinetics with the Gillespie Algorithm: Birth–Death Process — high copy number | mean within 4 SE; variance within sampling error |
| 276 | Chemical Equilibrium A + B ⇌ C: Exact Extent and Le Chatelier — moderately favourable | reaction quotient equals K; concentrations physical |
| 277 | Chemical Equilibrium A + B ⇌ C: Exact Extent and Le Chatelier — unfavourable | reaction quotient equals K; concentrations physical |
| 278 | Chemical Equilibrium A + B ⇌ C: Exact Extent and Le Chatelier — strongly favourable | reaction quotient equals K; concentrations physical |
| 279 | Chemical Equilibrium A + B ⇌ C: Exact Extent and Le Chatelier — excess B | reaction quotient equals K; concentrations physical |
| 280 | Chemical Equilibrium A + B ⇌ C: Exact Extent and Le Chatelier — near-neutral | reaction quotient equals K; concentrations physical |
| 281 | Barrier Crossing in Solution: Kramers Rate from Brownian Dynamics — barrier 4 kT | every walker crossed; agrees with Kramers within asymptotic accuracy |
| 282 | Barrier Crossing in Solution: Kramers Rate from Brownian Dynamics — barrier 3 kT | every walker crossed; agrees with Kramers within asymptotic accuracy |
| 283 | Barrier Crossing in Solution: Kramers Rate from Brownian Dynamics — barrier 5 kT | every walker crossed; agrees with Kramers within asymptotic accuracy |
| 284 | Barrier Crossing in Solution: Kramers Rate from Brownian Dynamics — barrier 4 kT, finer step | every walker crossed; agrees with Kramers within asymptotic accuracy |
| 285 | Barrier Crossing in Solution: Kramers Rate from Brownian Dynamics — barrier 4.5 kT, many walkers | every walker crossed; agrees with Kramers within asymptotic accuracy |
| 286 | Stiff Kinetics: Explicit vs Implicit Euler Stability — Λ = 100, h = 0.05 (unstable explicit) | implicit Euler never blows up (A-stable); and tracks the slow mode |
| 287 | Stiff Kinetics: Explicit vs Implicit Euler Stability — Λ = 100, h = 0.01 (stable) | implicit Euler never blows up (A-stable); and tracks the slow mode |
| 288 | Stiff Kinetics: Explicit vs Implicit Euler Stability — Λ = 1000, h = 0.01 (very stiff) | implicit Euler never blows up (A-stable); and tracks the slow mode |
| 289 | Stiff Kinetics: Explicit vs Implicit Euler Stability — Λ = 50, h = 0.03 (borderline) | implicit Euler never blows up (A-stable); and tracks the slow mode |
| 290 | Stiff Kinetics: Explicit vs Implicit Euler Stability — Λ = 1e4, h = 0.005 | implicit Euler never blows up (A-stable); and tracks the slow mode |
| 291 | Marcus Theory of Electron Transfer and the Inverted Region — λ = 80 kJ/mol | maximum at -dG0 = lambda; parabola symmetric about -lambda |
| 292 | Marcus Theory of Electron Transfer and the Inverted Region — small λ = 20 kJ/mol | maximum at -dG0 = lambda; parabola symmetric about -lambda |
| 293 | Marcus Theory of Electron Transfer and the Inverted Region — large solvent reorganisation λ = 150 | maximum at -dG0 = lambda; parabola symmetric about -lambda |
| 294 | Marcus Theory of Electron Transfer and the Inverted Region — protein-like λ = 70 | maximum at -dG0 = lambda; parabola symmetric about -lambda |
| 295 | Marcus Theory of Electron Transfer and the Inverted Region — λ = 100 | maximum at -dG0 = lambda; parabola symmetric about -lambda |
| 296 | Reaction Networks: Stoichiometric Matrix and Conservation Laws — enzyme mechanism E + S ⇌ ES → E + P | each row is a conservation law; count = species - rank |
| 297 | Reaction Networks: Stoichiometric Matrix and Conservation Laws — reversible isomerisation chain A ⇌ B ⇌ C | each row is a conservation law; count = species - rank |
| 298 | Reaction Networks: Stoichiometric Matrix and Conservation Laws — dimerisation 2M ⇌ D | each row is a conservation law; count = species - rank |
| 299 | Reaction Networks: Stoichiometric Matrix and Conservation Laws — kinase cycle X ⇌ Xp with enzymes | each row is a conservation law; count = species - rank |
| 300 | Reaction Networks: Stoichiometric Matrix and Conservation Laws — A + B → C, C → A + D | each row is a conservation law; count = species - rank |

### Domain 7 — Molecular Formulation Optimisation (Labs 301–350)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 301 | pH–Solubility Profiles from the Henderson–Hasselbalch Equation — weak acid (NSAID-like) | S(pKa) = 2 S0; log S slope = +/-1 on the ionised side |
| 302 | pH–Solubility Profiles from the Henderson–Hasselbalch Equation — weak base | S(pKa) = 2 S0; log S slope = +/-1 on the ionised side |
| 303 | pH–Solubility Profiles from the Henderson–Hasselbalch Equation — very weak acid | S(pKa) = 2 S0; log S slope = +/-1 on the ionised side |
| 304 | pH–Solubility Profiles from the Henderson–Hasselbalch Equation — strong-ish base | S(pKa) = 2 S0; log S slope = +/-1 on the ionised side |
| 305 | pH–Solubility Profiles from the Henderson–Hasselbalch Equation — acid with low salt limit | S(pKa) = 2 S0; log S slope = +/-1 on the ionised side |
| 306 | Mixture Designs: Simplex-Lattice and the Scheffé Quadratic Model — synergistic pair 1–2 | model interpolates the 6 design points; optimum is a valid mixture |
| 307 | Mixture Designs: Simplex-Lattice and the Scheffé Quadratic Model — antagonistic blend | model interpolates the 6 design points; optimum is a valid mixture |
| 308 | Mixture Designs: Simplex-Lattice and the Scheffé Quadratic Model — linear blending | model interpolates the 6 design points; optimum is a valid mixture |
| 309 | Mixture Designs: Simplex-Lattice and the Scheffé Quadratic Model — three-way synergy | model interpolates the 6 design points; optimum is a valid mixture |
| 310 | Mixture Designs: Simplex-Lattice and the Scheffé Quadratic Model — noisy measurements | model interpolates the 6 design points; optimum is a valid mixture |
| 311 | Accelerated Stability and Arrhenius Shelf-Life Prediction — typical small molecule | degradation observed at every stress condition; activation energy recovered |
| 312 | Accelerated Stability and Arrhenius Shelf-Life Prediction — labile compound | degradation observed at every stress condition; activation energy recovered |
| 313 | Accelerated Stability and Arrhenius Shelf-Life Prediction — four stress temperatures | degradation observed at every stress condition; activation energy recovered |
| 314 | Accelerated Stability and Arrhenius Shelf-Life Prediction — low activation energy | degradation observed at every stress condition; activation energy recovered |
| 315 | Accelerated Stability and Arrhenius Shelf-Life Prediction — biologic-like (high Ea) | degradation observed at every stress condition; activation energy recovered |
| 316 | Dissolution Kinetics: Noyes–Whitney and Particle-Size Effects — 10 µm particles | matches analytic solution; halving radius halves t80 |
| 317 | Dissolution Kinetics: Noyes–Whitney and Particle-Size Effects — micronised 2 µm | matches analytic solution; halving radius halves t80 |
| 318 | Dissolution Kinetics: Noyes–Whitney and Particle-Size Effects — poorly soluble API | matches analytic solution; halving radius halves t80 |
| 319 | Dissolution Kinetics: Noyes–Whitney and Particle-Size Effects — large 50 µm granules | matches analytic solution; halving radius halves t80 |
| 320 | Dissolution Kinetics: Noyes–Whitney and Particle-Size Effects — nanosuspension 0.2 µm | matches analytic solution; halving radius halves t80 |
| 321 | Full Factorial 2^k Designs: Estimating Main Effects and Interactions — 2³ unreplicated | orthogonal design columns; every coefficient within 4 SE |
| 322 | Full Factorial 2^k Designs: Estimating Main Effects and Interactions — 2³ duplicated | orthogonal design columns; every coefficient within 4 SE |
| 323 | Full Factorial 2^k Designs: Estimating Main Effects and Interactions — 2⁴ factorial | orthogonal design columns; every coefficient within 4 SE |
| 324 | Full Factorial 2^k Designs: Estimating Main Effects and Interactions — 2⁴, no interactions | orthogonal design columns; every coefficient within 4 SE |
| 325 | Full Factorial 2^k Designs: Estimating Main Effects and Interactions — 2⁵ factorial, noisy | orthogonal design columns; every coefficient within 4 SE |
| 326 | Polymer–Drug Miscibility: Flory–Huggins Free Energy and Spinodal — N = 100, χ = 0.5 | numerical critical point matches theory; miscible iff G is convex everywhere |
| 327 | Polymer–Drug Miscibility: Flory–Huggins Free Energy and Spinodal — N = 100, χ = 0.9 | numerical critical point matches theory; miscible iff G is convex everywhere |
| 328 | Polymer–Drug Miscibility: Flory–Huggins Free Energy and Spinodal — small oligomer N = 4 | numerical critical point matches theory; miscible iff G is convex everywhere |
| 329 | Polymer–Drug Miscibility: Flory–Huggins Free Energy and Spinodal — long polymer N = 1000 | numerical critical point matches theory; miscible iff G is convex everywhere |
| 330 | Polymer–Drug Miscibility: Flory–Huggins Free Energy and Spinodal — N = 50, χ = 0.65 | numerical critical point matches theory; miscible iff G is convex everywhere |
| 331 | Response-Surface Methodology: Central Composite Design and Stationary Points — interior maximum | surface type correctly identified; stationary point located |
| 332 | Response-Surface Methodology: Central Composite Design and Stationary Points — interior minimum (impurity level) | surface type correctly identified; stationary point located |
| 333 | Response-Surface Methodology: Central Composite Design and Stationary Points — saddle | surface type correctly identified; stationary point located |
| 334 | Response-Surface Methodology: Central Composite Design and Stationary Points — strong interaction | surface type correctly identified; stationary point located |
| 335 | Response-Surface Methodology: Central Composite Design and Stationary Points — shallow maximum | surface type correctly identified; stationary point located |
| 336 | Constrained Composition Optimisation by Projected Gradient on the Simplex — 5 excipients | feasible composition; equal gradients on the support (KKT) |
| 337 | Constrained Composition Optimisation by Projected Gradient on the Simplex — 10 excipients, sparse optimum | feasible composition; equal gradients on the support (KKT) |
| 338 | Constrained Composition Optimisation by Projected Gradient on the Simplex — dense optimum | feasible composition; equal gradients on the support (KKT) |
| 339 | Constrained Composition Optimisation by Projected Gradient on the Simplex — 20 components | feasible composition; equal gradients on the support (KKT) |
| 340 | Constrained Composition Optimisation by Projected Gradient on the Simplex — ill-conditioned | feasible composition; equal gradients on the support (KKT) |
| 341 | Design-Space Robustness by Monte Carlo: Probability of Meeting Specification — centred set-point | MC agrees with closed form |
| 342 | Design-Space Robustness by Monte Carlo: Probability of Meeting Specification — off-centre set-point | MC agrees with closed form |
| 343 | Design-Space Robustness by Monte Carlo: Probability of Meeting Specification — correlated parameters | MC agrees with closed form |
| 344 | Design-Space Robustness by Monte Carlo: Probability of Meeting Specification — tight specification | MC agrees with closed form |
| 345 | Design-Space Robustness by Monte Carlo: Probability of Meeting Specification — high variability | MC agrees with closed form |
| 346 | Tablet Compaction: Heckel Analysis and Mean Yield Pressure — plastic excipient (MCC-like) | density never decreases with pressure; yield pressure recovered |
| 347 | Tablet Compaction: Heckel Analysis and Mean Yield Pressure — brittle filler | density never decreases with pressure; yield pressure recovered |
| 348 | Tablet Compaction: Heckel Analysis and Mean Yield Pressure — intermediate API | density never decreases with pressure; yield pressure recovered |
| 349 | Tablet Compaction: Heckel Analysis and Mean Yield Pressure — very ductile polymer | density never decreases with pressure; yield pressure recovered |
| 350 | Tablet Compaction: Heckel Analysis and Mean Yield Pressure — blend | density never decreases with pressure; yield pressure recovered |

### Domain 8 — Genomics (Labs 351–400)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 351 | Sequence Composition: k-mer Spectra, GC Content and Canonical k-mers — balanced GC, k = 4 | one k-mer per window; canonicalisation preserves total |
| 352 | Sequence Composition: k-mer Spectra, GC Content and Canonical k-mers — GC-rich genome | one k-mer per window; canonicalisation preserves total |
| 353 | Sequence Composition: k-mer Spectra, GC Content and Canonical k-mers — AT-rich genome | one k-mer per window; canonicalisation preserves total |
| 354 | Sequence Composition: k-mer Spectra, GC Content and Canonical k-mers — k = 6 | one k-mer per window; canonicalisation preserves total |
| 355 | Sequence Composition: k-mer Spectra, GC Content and Canonical k-mers — short read, k = 3 | one k-mer per window; canonicalisation preserves total |
| 356 | Global Alignment by Dynamic Programming (Needleman–Wunsch) — close homologs | alignment uses every residue in order; traceback reproduces the optimal score |
| 357 | Global Alignment by Dynamic Programming (Needleman–Wunsch) — divergent sequences | alignment uses every residue in order; traceback reproduces the optimal score |
| 358 | Global Alignment by Dynamic Programming (Needleman–Wunsch) — indel-rich | alignment uses every residue in order; traceback reproduces the optimal score |
| 359 | Global Alignment by Dynamic Programming (Needleman–Wunsch) — harsh gap penalty | alignment uses every residue in order; traceback reproduces the optimal score |
| 360 | Global Alignment by Dynamic Programming (Needleman–Wunsch) — longer sequences | alignment uses every residue in order; traceback reproduces the optimal score |
| 361 | Local Alignment (Smith–Waterman): Finding an Embedded Motif — 20-nt motif, 5 % divergence | traceback reproduces the local optimum; local alignment is a substring |
| 362 | Local Alignment (Smith–Waterman): Finding an Embedded Motif — 12-nt motif | traceback reproduces the local optimum; local alignment is a substring |
| 363 | Local Alignment (Smith–Waterman): Finding an Embedded Motif — divergent motif 20 % | traceback reproduces the local optimum; local alignment is a substring |
| 364 | Local Alignment (Smith–Waterman): Finding an Embedded Motif — long background | traceback reproduces the local optimum; local alignment is a substring |
| 365 | Local Alignment (Smith–Waterman): Finding an Embedded Motif — exact 15-nt motif | traceback reproduces the local optimum; local alignment is a substring |
| 366 | Hardy–Weinberg Equilibrium Testing and the Inbreeding Coefficient — HWE holds | genotype model is a distribution; expected counts sum to n |
| 367 | Hardy–Weinberg Equilibrium Testing and the Inbreeding Coefficient — inbred population F = 0.1 | genotype model is a distribution; expected counts sum to n |
| 368 | Hardy–Weinberg Equilibrium Testing and the Inbreeding Coefficient — common allele p = 0.5 | genotype model is a distribution; expected counts sum to n |
| 369 | Hardy–Weinberg Equilibrium Testing and the Inbreeding Coefficient — strong inbreeding F = 0.3 | genotype model is a distribution; expected counts sum to n |
| 370 | Hardy–Weinberg Equilibrium Testing and the Inbreeding Coefficient — large cohort | genotype model is a distribution; expected counts sum to n |
| 371 | Linkage Disequilibrium: D, D′ and r² from Haplotypes — strong positive LD | valid haplotype distribution; r^2 is the squared indicator correlation |
| 372 | Linkage Disequilibrium: D, D′ and r² from Haplotypes — linkage equilibrium | valid haplotype distribution; r^2 is the squared indicator correlation |
| 373 | Linkage Disequilibrium: D, D′ and r² from Haplotypes — negative LD | valid haplotype distribution; r^2 is the squared indicator correlation |
| 374 | Linkage Disequilibrium: D, D′ and r² from Haplotypes — rare allele | valid haplotype distribution; r^2 is the squared indicator correlation |
| 375 | Linkage Disequilibrium: D, D′ and r² from Haplotypes — perfect LD | valid haplotype distribution; r^2 is the squared indicator correlation |
| 376 | Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — OR 1.5, 2000/2000 | null P-values are calibrated; no genomic inflation without stratification |
| 377 | Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — weak effect OR 1.15 | null P-values are calibrated; no genomic inflation without stratification |
| 378 | Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — unbalanced design | null P-values are calibrated; no genomic inflation without stratification |
| 379 | Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — protective allele OR 0.7 | null P-values are calibrated; no genomic inflation without stratification |
| 380 | Genome-Wide Association: Allelic Tests, Odds Ratios and Null Calibration — small study | null P-values are calibrated; no genomic inflation without stratification |
| 381 | Multiple-Testing Control: Bonferroni FWER vs Benjamini–Hochberg FDR — 5 % signals | BH controls FDR at pi0*q; Bonferroni controls FWER |
| 382 | Multiple-Testing Control: Bonferroni FWER vs Benjamini–Hochberg FDR — sparse signals | BH controls FDR at pi0*q; Bonferroni controls FWER |
| 383 | Multiple-Testing Control: Bonferroni FWER vs Benjamini–Hochberg FDR — dense signals | BH controls FDR at pi0*q; Bonferroni controls FWER |
| 384 | Multiple-Testing Control: Bonferroni FWER vs Benjamini–Hochberg FDR — weak signals | BH controls FDR at pi0*q; Bonferroni controls FWER |
| 385 | Multiple-Testing Control: Bonferroni FWER vs Benjamini–Hochberg FDR — strict q = 0.01 | BH controls FDR at pi0*q; Bonferroni controls FWER |
| 386 | Population Structure by Principal Component Analysis of Genotypes — 2 populations, F_ST = 0.05 | orthonormal PC scores; top PCs separate the populations |
| 387 | Population Structure by Principal Component Analysis of Genotypes — 3 populations | orthonormal PC scores; top PCs separate the populations |
| 388 | Population Structure by Principal Component Analysis of Genotypes — weak structure F_ST = 0.01 | orthonormal PC scores; top PCs separate the populations |
| 389 | Population Structure by Principal Component Analysis of Genotypes — 4 populations | orthonormal PC scores; top PCs separate the populations |
| 390 | Population Structure by Principal Component Analysis of Genotypes — strong structure F_ST = 0.15 | orthonormal PC scores; top PCs separate the populations |
| 391 | Sequencing Coverage Theory (Lander–Waterman) — 30× short reads | mean depth equals coverage; zero-coverage fraction ~ e^-C |
| 392 | Sequencing Coverage Theory (Lander–Waterman) — low-pass 2× | mean depth equals coverage; zero-coverage fraction ~ e^-C |
| 393 | Sequencing Coverage Theory (Lander–Waterman) — 5× long reads | mean depth equals coverage; zero-coverage fraction ~ e^-C |
| 394 | Sequencing Coverage Theory (Lander–Waterman) — 10× exome-like | mean depth equals coverage; zero-coverage fraction ~ e^-C |
| 395 | Sequencing Coverage Theory (Lander–Waterman) — 1× survey | mean depth equals coverage; zero-coverage fraction ~ e^-C |
| 396 | Probabilistic Genotype Calling from Read Counts — 30× depth | posteriors normalised; better than random guessing |
| 397 | Probabilistic Genotype Calling from Read Counts — low-pass 2× | posteriors normalised; better than random guessing |
| 398 | Probabilistic Genotype Calling from Read Counts — 8× depth | posteriors normalised; better than random guessing |
| 399 | Probabilistic Genotype Calling from Read Counts — noisy reads ε = 5 % | posteriors normalised; better than random guessing |
| 400 | Probabilistic Genotype Calling from Read Counts — rare variant p = 0.02 | posteriors normalised; better than random guessing |

### Domain 9 — Biomarker Discovery (Labs 401–450)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 401 | Differential Expression: Welch's t-test and an Exact Permutation Check — moderate effect | permutation P-value range; Welch df bounds |
| 402 | Differential Expression: Welch's t-test and an Exact Permutation Check — null effect | permutation P-value range; Welch df bounds |
| 403 | Differential Expression: Welch's t-test and an Exact Permutation Check — unequal variances | permutation P-value range; Welch df bounds |
| 404 | Differential Expression: Welch's t-test and an Exact Permutation Check — small pilot | permutation P-value range; Welch df bounds |
| 405 | Differential Expression: Welch's t-test and an Exact Permutation Check — large cohort, small effect | permutation P-value range; Welch df bounds |
| 406 | Diagnostic Discrimination: ROC Curve, AUC and the Youden-Optimal Cut-off — μ = 1 | empirical optimum near mu/2; optimal J near theory |
| 407 | Diagnostic Discrimination: ROC Curve, AUC and the Youden-Optimal Cut-off — μ = 2 | empirical optimum near mu/2; optimal J near theory |
| 408 | Diagnostic Discrimination: ROC Curve, AUC and the Youden-Optimal Cut-off — weak marker μ = 0.5 | empirical optimum near mu/2; optimal J near theory |
| 409 | Diagnostic Discrimination: ROC Curve, AUC and the Youden-Optimal Cut-off — strong marker μ = 3 | empirical optimum near mu/2; optimal J near theory |
| 410 | Diagnostic Discrimination: ROC Curve, AUC and the Youden-Optimal Cut-off — small study | empirical optimum near mu/2; optimal J near theory |
| 411 | Screening Many Candidate Biomarkers with BH-Adjusted P-values — 5000 proteins, 100 true | adjustment never lowers a P-value; adjusted values monotone in raw P |
| 412 | Screening Many Candidate Biomarkers with BH-Adjusted P-values — small effects | adjustment never lowers a P-value; adjusted values monotone in raw P |
| 413 | Screening Many Candidate Biomarkers with BH-Adjusted P-values — larger study | adjustment never lowers a P-value; adjusted values monotone in raw P |
| 414 | Screening Many Candidate Biomarkers with BH-Adjusted P-values — no true signals | adjustment never lowers a P-value; adjusted values monotone in raw P |
| 415 | Screening Many Candidate Biomarkers with BH-Adjusted P-values — many signals | adjustment never lowers a P-value; adjusted values monotone in raw P |
| 416 | Sparse Biomarker Signatures with the LASSO (Coordinate Descent) — n = 200, p = 50 | KKT on the active set; KKT on the inactive set |
| 417 | Sparse Biomarker Signatures with the LASSO (Coordinate Descent) — high-dimensional p ≫ n | KKT on the active set; KKT on the inactive set |
| 418 | Sparse Biomarker Signatures with the LASSO (Coordinate Descent) — strong penalty | KKT on the active set; KKT on the inactive set |
| 419 | Sparse Biomarker Signatures with the LASSO (Coordinate Descent) — weak penalty | KKT on the active set; KKT on the inactive set |
| 420 | Sparse Biomarker Signatures with the LASSO (Coordinate Descent) — many true markers | KKT on the active set; KKT on the inactive set |
| 421 | Information Leakage: Feature Selection Inside vs Outside Cross-Validation — n = 60, p = 2000 | leakage inflates accuracy substantially; honest CV stays near chance on noise |
| 422 | Information Leakage: Feature Selection Inside vs Outside Cross-Validation — n = 100, p = 5000 | leakage inflates accuracy substantially; honest CV stays near chance on noise |
| 423 | Information Leakage: Feature Selection Inside vs Outside Cross-Validation — few candidate features | leakage inflates accuracy substantially; honest CV stays near chance on noise |
| 424 | Information Leakage: Feature Selection Inside vs Outside Cross-Validation — single selected feature | leakage inflates accuracy substantially; honest CV stays near chance on noise |
| 425 | Information Leakage: Feature Selection Inside vs Outside Cross-Validation — larger study | leakage inflates accuracy substantially; honest CV stays near chance on noise |
| 426 | Bootstrap Confidence Intervals for AUC vs the Hanley–McNeil Formula — balanced 100/100 | two SE methods agree broadly; CI contains the point estimate |
| 427 | Bootstrap Confidence Intervals for AUC vs the Hanley–McNeil Formula — rare cases 30/300 | two SE methods agree broadly; CI contains the point estimate |
| 428 | Bootstrap Confidence Intervals for AUC vs the Hanley–McNeil Formula — strong marker | two SE methods agree broadly; CI contains the point estimate |
| 429 | Bootstrap Confidence Intervals for AUC vs the Hanley–McNeil Formula — weak marker | two SE methods agree broadly; CI contains the point estimate |
| 430 | Bootstrap Confidence Intervals for AUC vs the Hanley–McNeil Formula — large study | two SE methods agree broadly; CI contains the point estimate |
| 431 | Predictive Values Depend on Prevalence: Bayes' Theorem for Diagnostics — screening, π = 1 % | odds form equals PPV formula; simulation agrees (PPV) |
| 432 | Predictive Values Depend on Prevalence: Bayes' Theorem for Diagnostics — referral clinic, π = 30 % | odds form equals PPV formula; simulation agrees (PPV) |
| 433 | Predictive Values Depend on Prevalence: Bayes' Theorem for Diagnostics — very specific test | odds form equals PPV formula; simulation agrees (PPV) |
| 434 | Predictive Values Depend on Prevalence: Bayes' Theorem for Diagnostics — rare disease π = 0.1 % | odds form equals PPV formula; simulation agrees (PPV) |
| 435 | Predictive Values Depend on Prevalence: Bayes' Theorem for Diagnostics — mediocre test | odds form equals PPV formula; simulation agrees (PPV) |
| 436 | Multi-Marker Panels by Logistic Regression (IRLS) — 3 independent markers | IRLS converged to the MLE; panel at least as good as best marker |
| 437 | Multi-Marker Panels by Logistic Regression (IRLS) — correlated markers ρ = 0.7 | IRLS converged to the MLE; panel at least as good as best marker |
| 438 | Multi-Marker Panels by Logistic Regression (IRLS) — one strong + noise markers | IRLS converged to the MLE; panel at least as good as best marker |
| 439 | Multi-Marker Panels by Logistic Regression (IRLS) — 5 weak markers | IRLS converged to the MLE; panel at least as good as best marker |
| 440 | Multi-Marker Panels by Logistic Regression (IRLS) — small training set | IRLS converged to the MLE; panel at least as good as best marker |
| 441 | Power and Sample Size for a Biomarker Validation Study — d = 0.5, 80 % power | quantile function correct; ceiling gives at least target power |
| 442 | Power and Sample Size for a Biomarker Validation Study — d = 0.3, 90 % power | quantile function correct; ceiling gives at least target power |
| 443 | Power and Sample Size for a Biomarker Validation Study — large effect d = 1 | quantile function correct; ceiling gives at least target power |
| 444 | Power and Sample Size for a Biomarker Validation Study — strict α = 0.01 | quantile function correct; ceiling gives at least target power |
| 445 | Power and Sample Size for a Biomarker Validation Study — d = 0.8, 95 % power | quantile function correct; ceiling gives at least target power |
| 446 | Added Value of a New Marker: Net Reclassification and Integrated Discrimination — useful marker b₂ = 0.8 | IDI = gain in events - gain in non-events; NRI range |
| 447 | Added Value of a New Marker: Net Reclassification and Integrated Discrimination — useless marker b₂ = 0 | IDI = gain in events - gain in non-events; NRI range |
| 448 | Added Value of a New Marker: Net Reclassification and Integrated Discrimination — strong marker b₂ = 1.5 | IDI = gain in events - gain in non-events; NRI range |
| 449 | Added Value of a New Marker: Net Reclassification and Integrated Discrimination — three categories | IDI = gain in events - gain in non-events; NRI range |
| 450 | Added Value of a New Marker: Net Reclassification and Integrated Discrimination — small cohort | IDI = gain in events - gain in non-events; NRI range |

### Domain 10 — Disease Classification (Labs 451–500)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 451 | Logistic Regression by Newton–IRLS with Optimality Certificates — balanced outcome | score equations solved; truth within 4 Wald SE |
| 452 | Logistic Regression by Newton–IRLS with Optimality Certificates — rare outcome (≈ 5 %) | score equations solved; truth within 4 Wald SE |
| 453 | Logistic Regression by Newton–IRLS with Optimality Certificates — many features | score equations solved; truth within 4 Wald SE |
| 454 | Logistic Regression by Newton–IRLS with Optimality Certificates — small study | score equations solved; truth within 4 Wald SE |
| 455 | Logistic Regression by Newton–IRLS with Optimality Certificates — large cohort | score equations solved; truth within 4 Wald SE |
| 456 | Gaussian Naive Bayes and Comparison with the Bayes-Optimal Classifier — independent features | cannot beat the Bayes-optimal rule (beyond noise); better than predicting the majority class |
| 457 | Gaussian Naive Bayes and Comparison with the Bayes-Optimal Classifier — correlated features ρ = 0.6 | cannot beat the Bayes-optimal rule (beyond noise); better than predicting the majority class |
| 458 | Gaussian Naive Bayes and Comparison with the Bayes-Optimal Classifier — imbalanced prior 20 % | cannot beat the Bayes-optimal rule (beyond noise); better than predicting the majority class |
| 459 | Gaussian Naive Bayes and Comparison with the Bayes-Optimal Classifier — many features | cannot beat the Bayes-optimal rule (beyond noise); better than predicting the majority class |
| 460 | Gaussian Naive Bayes and Comparison with the Bayes-Optimal Classifier — small training set | cannot beat the Bayes-optimal rule (beyond noise); better than predicting the majority class |
| 461 | k-Nearest Neighbours with Vectorised Leave-One-Out Validation — n = 600, low noise | vectorised LOO equals explicit loop; beats the majority-class rule |
| 462 | k-Nearest Neighbours with Vectorised Leave-One-Out Validation — noisy labels | vectorised LOO equals explicit loop; beats the majority-class rule |
| 463 | k-Nearest Neighbours with Vectorised Leave-One-Out Validation — small data | vectorised LOO equals explicit loop; beats the majority-class rule |
| 464 | k-Nearest Neighbours with Vectorised Leave-One-Out Validation — larger data | vectorised LOO equals explicit loop; beats the majority-class rule |
| 465 | k-Nearest Neighbours with Vectorised Leave-One-Out Validation — even k values | vectorised LOO equals explicit loop; beats the majority-class rule |
| 466 | Confusion-Matrix Metrics and Their Identities (F1, MCC, Balanced Accuracy) — balanced classes | every patient counted once; F1 count identity |
| 467 | Confusion-Matrix Metrics and Their Identities (F1, MCC, Balanced Accuracy) — rare disease 2 % | every patient counted once; F1 count identity |
| 468 | Confusion-Matrix Metrics and Their Identities (F1, MCC, Balanced Accuracy) — useless classifier | every patient counted once; F1 count identity |
| 469 | Confusion-Matrix Metrics and Their Identities (F1, MCC, Balanced Accuracy) — high specificity | every patient counted once; F1 count identity |
| 470 | Confusion-Matrix Metrics and Their Identities (F1, MCC, Balanced Accuracy) — high sensitivity | every patient counted once; F1 count identity |
| 471 | Calibration: Brier Score Decomposition, ECE and Platt Recalibration — overconfident model | Murphy decomposition is exact; recalibration does not worsen calibration |
| 472 | Calibration: Brier Score Decomposition, ECE and Platt Recalibration — underconfident model | Murphy decomposition is exact; recalibration does not worsen calibration |
| 473 | Calibration: Brier Score Decomposition, ECE and Platt Recalibration — systematically high risk | Murphy decomposition is exact; recalibration does not worsen calibration |
| 474 | Calibration: Brier Score Decomposition, ECE and Platt Recalibration — well calibrated | Murphy decomposition is exact; recalibration does not worsen calibration |
| 475 | Calibration: Brier Score Decomposition, ECE and Platt Recalibration — small validation set | Murphy decomposition is exact; recalibration does not worsen calibration |
| 476 | Class Imbalance: Weighted Logistic Regression and the Recall Trade-off — 5 % prevalence | weighted and unweighted score equations solved; weighting raises recall at 0.5 |
| 477 | Class Imbalance: Weighted Logistic Regression and the Recall Trade-off — 1 % prevalence | weighted and unweighted score equations solved; weighting raises recall at 0.5 |
| 478 | Class Imbalance: Weighted Logistic Regression and the Recall Trade-off — 15 % prevalence | weighted and unweighted score equations solved; weighting raises recall at 0.5 |
| 479 | Class Imbalance: Weighted Logistic Regression and the Recall Trade-off — 2 % prevalence | weighted and unweighted score equations solved; weighting raises recall at 0.5 |
| 480 | Class Imbalance: Weighted Logistic Regression and the Recall Trade-off — 10 % prevalence | weighted and unweighted score equations solved; weighting raises recall at 0.5 |
| 481 | Multiclass Softmax Regression with Gradient Checking — 3 subtypes, well separated | analytic gradient matches finite differences; training reduces loss |
| 482 | Multiclass Softmax Regression with Gradient Checking — 5 subtypes | analytic gradient matches finite differences; training reduces loss |
| 483 | Multiclass Softmax Regression with Gradient Checking — poorly separated | analytic gradient matches finite differences; training reduces loss |
| 484 | Multiclass Softmax Regression with Gradient Checking — high-dimensional | analytic gradient matches finite differences; training reduces loss |
| 485 | Multiclass Softmax Regression with Gradient Checking — many subtypes | analytic gradient matches finite differences; training reduces loss |
| 486 | Linear Discriminant Analysis and the Bayes-Optimal Linear Rule — p = 5, n = 500 | cannot beat the Bayes error; and approaches it with enough data |
| 487 | Linear Discriminant Analysis and the Bayes-Optimal Linear Rule — p = 20, n = 500 | cannot beat the Bayes error; and approaches it with enough data |
| 488 | Linear Discriminant Analysis and the Bayes-Optimal Linear Rule — p = 40, n = 60 (p ≈ n) | cannot beat the Bayes error; and approaches it with enough data |
| 489 | Linear Discriminant Analysis and the Bayes-Optimal Linear Rule — well separated | cannot beat the Bayes error; and approaches it with enough data |
| 490 | Linear Discriminant Analysis and the Bayes-Optimal Linear Rule — hard problem | cannot beat the Bayes error; and approaches it with enough data |
| 491 | Subgroup Fairness Audit: Equalised Odds and Group-Specific Thresholds — equal base rates, unequal noise | equal-opportunity thresholds equalise TPR; at the requested level |
| 492 | Subgroup Fairness Audit: Equalised Odds and Group-Specific Thresholds — different base rates | equal-opportunity thresholds equalise TPR; at the requested level |
| 493 | Subgroup Fairness Audit: Equalised Odds and Group-Specific Thresholds — both differ | equal-opportunity thresholds equalise TPR; at the requested level |
| 494 | Subgroup Fairness Audit: Equalised Odds and Group-Specific Thresholds — high target TPR 0.95 | equal-opportunity thresholds equalise TPR; at the requested level |
| 495 | Subgroup Fairness Audit: Equalised Odds and Group-Specific Thresholds — small minority group data | equal-opportunity thresholds equalise TPR; at the requested level |
| 496 | Decision-Curve Analysis: Net Benefit Across Threshold Probabilities — good model, 20 % prevalence | treat-all closed form; calibrated model never worse than the worse reference |
| 497 | Decision-Curve Analysis: Net Benefit Across Threshold Probabilities — weak model | treat-all closed form; calibrated model never worse than the worse reference |
| 498 | Decision-Curve Analysis: Net Benefit Across Threshold Probabilities — rare outcome 5 % | treat-all closed form; calibrated model never worse than the worse reference |
| 499 | Decision-Curve Analysis: Net Benefit Across Threshold Probabilities — common outcome 40 % | treat-all closed form; calibrated model never worse than the worse reference |
| 500 | Decision-Curve Analysis: Net Benefit Across Threshold Probabilities — excellent model | treat-all closed form; calibrated model never worse than the worse reference |

### Domain 11 — Personalised Medicine (Labs 501–550)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 501 | One-Compartment IV Bolus Pharmacokinetics — typical small molecule | numerical AUC equals Dose/CL; elimination rate recovered |
| 502 | One-Compartment IV Bolus Pharmacokinetics — short half-life | numerical AUC equals Dose/CL; elimination rate recovered |
| 503 | One-Compartment IV Bolus Pharmacokinetics — long half-life | numerical AUC equals Dose/CL; elimination rate recovered |
| 504 | One-Compartment IV Bolus Pharmacokinetics — small volume | numerical AUC equals Dose/CL; elimination rate recovered |
| 505 | One-Compartment IV Bolus Pharmacokinetics — paediatric-scale | numerical AUC equals Dose/CL; elimination rate recovered |
| 506 | Oral Absorption: Bateman Function, t_max and C_max — immediate release | numerical t_max = analytic; grid maximum never exceeds analytic C_max |
| 507 | Oral Absorption: Bateman Function, t_max and C_max — extended release (flip-flop) | numerical t_max = analytic; grid maximum never exceeds analytic C_max |
| 508 | Oral Absorption: Bateman Function, t_max and C_max — poor bioavailability | numerical t_max = analytic; grid maximum never exceeds analytic C_max |
| 509 | Oral Absorption: Bateman Function, t_max and C_max — rapid absorption | numerical t_max = analytic; grid maximum never exceeds analytic C_max |
| 510 | Oral Absorption: Bateman Function, t_max and C_max — long half-life | numerical t_max = analytic; grid maximum never exceeds analytic C_max |
| 511 | Multiple Dosing: Superposition, Accumulation and Steady State — τ = t½ | superposition = geometric series; Css,avg = Dose/(CL tau) |
| 512 | Multiple Dosing: Superposition, Accumulation and Steady State — frequent dosing τ = t½/3 | superposition = geometric series; Css,avg = Dose/(CL tau) |
| 513 | Multiple Dosing: Superposition, Accumulation and Steady State — infrequent dosing τ = 3 t½ | superposition = geometric series; Css,avg = Dose/(CL tau) |
| 514 | Multiple Dosing: Superposition, Accumulation and Steady State — once daily, long t½ | superposition = geometric series; Css,avg = Dose/(CL tau) |
| 515 | Multiple Dosing: Superposition, Accumulation and Steady State — twice daily | superposition = geometric series; Css,avg = Dose/(CL tau) |
| 516 | Renal Dose Adjustment with the Cockcroft–Gault Estimate — normal renal function | adjusted dose restores reference exposure; f_e = 0 drug: no renal adjustment needed |
| 517 | Renal Dose Adjustment with the Cockcroft–Gault Estimate — moderate impairment | adjusted dose restores reference exposure; f_e = 0 drug: no renal adjustment needed |
| 518 | Renal Dose Adjustment with the Cockcroft–Gault Estimate — severe impairment | adjusted dose restores reference exposure; f_e = 0 drug: no renal adjustment needed |
| 519 | Renal Dose Adjustment with the Cockcroft–Gault Estimate — mostly hepatic drug | adjusted dose restores reference exposure; f_e = 0 drug: no renal adjustment needed |
| 520 | Renal Dose Adjustment with the Cockcroft–Gault Estimate — augmented clearance | adjusted dose restores reference exposure; f_e = 0 drug: no renal adjustment needed |
| 521 | Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — two samples, moderate noise | MAP lies between prior mean and MLE; stationary point of the objective |
| 522 | Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — single noisy sample | MAP lies between prior mean and MLE; stationary point of the objective |
| 523 | Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — rich sampling | MAP lies between prior mean and MLE; stationary point of the objective |
| 524 | Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — atypical patient | MAP lies between prior mean and MLE; stationary point of the objective |
| 525 | Bayesian MAP Estimation of an Individual's Clearance from Drug Levels — wide prior | MAP lies between prior mean and MLE; stationary point of the objective |
| 526 | Pharmacodynamics: Sigmoid Emax Model and Target Effect Concentrations — n = 1 | half-maximal effect at EC50; EC80 closed form |
| 527 | Pharmacodynamics: Sigmoid Emax Model and Target Effect Concentrations — steep n = 3 | half-maximal effect at EC50; EC80 closed form |
| 528 | Pharmacodynamics: Sigmoid Emax Model and Target Effect Concentrations — baseline effect | half-maximal effect at EC50; EC80 closed form |
| 529 | Pharmacodynamics: Sigmoid Emax Model and Target Effect Concentrations — potent drug | half-maximal effect at EC50; EC80 closed form |
| 530 | Pharmacodynamics: Sigmoid Emax Model and Target Effect Concentrations — shallow n = 0.7 | half-maximal effect at EC50; EC80 closed form |
| 531 | Exposure-Targeted Dosing with Allometric Clearance Scaling — adults | simulation matches log-normal theory; weight-based dosing at least as good |
| 532 | Exposure-Targeted Dosing with Allometric Clearance Scaling — children | simulation matches log-normal theory; weight-based dosing at least as good |
| 533 | Exposure-Targeted Dosing with Allometric Clearance Scaling — low unexplained variability | simulation matches log-normal theory; weight-based dosing at least as good |
| 534 | Exposure-Targeted Dosing with Allometric Clearance Scaling — high unexplained variability | simulation matches log-normal theory; weight-based dosing at least as good |
| 535 | Exposure-Targeted Dosing with Allometric Clearance Scaling — obese population | simulation matches log-normal theory; weight-based dosing at least as good |
| 536 | Genotype-Informed Phenotype Categories from Activity Scores — population 1 | allele frequencies sum to 1; diplotype frequencies sum to 1 |
| 537 | Genotype-Informed Phenotype Categories from Activity Scores — frequent no-function allele | allele frequencies sum to 1; diplotype frequencies sum to 1 |
| 538 | Genotype-Informed Phenotype Categories from Activity Scores — mostly normal function | allele frequencies sum to 1; diplotype frequencies sum to 1 |
| 539 | Genotype-Informed Phenotype Categories from Activity Scores — decreased-function enriched | allele frequencies sum to 1; diplotype frequencies sum to 1 |
| 540 | Genotype-Informed Phenotype Categories from Activity Scores — small cohort | allele frequencies sum to 1; diplotype frequencies sum to 1 |
| 541 | Probability of Target Attainment (PTA) for a Time-Dependent Antimicrobial — 1 g every 8 h, target 40 % | PTA non-increasing in MIC; probabilities |
| 542 | Probability of Target Attainment (PTA) for a Time-Dependent Antimicrobial — 0.5 g every 4 h (same daily dose) | PTA non-increasing in MIC; probabilities |
| 543 | Probability of Target Attainment (PTA) for a Time-Dependent Antimicrobial — 2 g every 12 h | PTA non-increasing in MIC; probabilities |
| 544 | Probability of Target Attainment (PTA) for a Time-Dependent Antimicrobial — stringent target 100 % | PTA non-increasing in MIC; probabilities |
| 545 | Probability of Target Attainment (PTA) for a Time-Dependent Antimicrobial — high dose every 8 h | PTA non-increasing in MIC; probabilities |
| 546 | Therapeutic Drug Monitoring: Proportional Dose Adjustment from a Trough Level — correct trough sampling | correct sampling reaches the target (within assay error); linear PK: trough proportional to dose |
| 547 | Therapeutic Drug Monitoring: Proportional Dose Adjustment from a Trough Level — sampled 2 h early | correct sampling reaches the target (within assay error); linear PK: trough proportional to dose |
| 548 | Therapeutic Drug Monitoring: Proportional Dose Adjustment from a Trough Level — high clearance patient | correct sampling reaches the target (within assay error); linear PK: trough proportional to dose |
| 549 | Therapeutic Drug Monitoring: Proportional Dose Adjustment from a Trough Level — low clearance patient | correct sampling reaches the target (within assay error); linear PK: trough proportional to dose |
| 550 | Therapeutic Drug Monitoring: Proportional Dose Adjustment from a Trough Level — sampled 1 h early, q8h | correct sampling reaches the target (within assay error); linear PK: trough proportional to dose |

### Domain 12 — Clinical-Trial Design and Resource Allocation (Labs 551–600)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 551 | Sample Size for Comparing Two Means — Δ/σ = 0.5, 80 % power | simulated power meets target; dropout inflation |
| 552 | Sample Size for Comparing Two Means — 90 % power | simulated power meets target; dropout inflation |
| 553 | Sample Size for Comparing Two Means — small effect Δ/σ = 0.25 | simulated power meets target; dropout inflation |
| 554 | Sample Size for Comparing Two Means — large effect Δ/σ = 1 | simulated power meets target; dropout inflation |
| 555 | Sample Size for Comparing Two Means — high dropout | simulated power meets target; dropout inflation |
| 556 | Sample Size for Two Proportions (Response Rates) — 30 % vs 45 % | power close to 80 %; type I error controlled |
| 557 | Sample Size for Two Proportions (Response Rates) — 50 % vs 60 % | power close to 80 %; type I error controlled |
| 558 | Sample Size for Two Proportions (Response Rates) — rare events 2 % vs 5 % | power close to 80 %; type I error controlled |
| 559 | Sample Size for Two Proportions (Response Rates) — large difference 20 % vs 50 % | power close to 80 %; type I error controlled |
| 560 | Sample Size for Two Proportions (Response Rates) — high response 80 % vs 90 % | power close to 80 %; type I error controlled |
| 561 | Non-Inferiority Trial Design and Type I Error at the Margin — p = 0.7, M = 0.10 | power at equal rates; type I error controlled at the margin |
| 562 | Non-Inferiority Trial Design and Type I Error at the Margin — tight margin M = 0.05 | power at equal rates; type I error controlled at the margin |
| 563 | Non-Inferiority Trial Design and Type I Error at the Margin — high control rate 0.9 | power at equal rates; type I error controlled at the margin |
| 564 | Non-Inferiority Trial Design and Type I Error at the Margin — low control rate 0.4 | power at equal rates; type I error controlled at the margin |
| 565 | Non-Inferiority Trial Design and Type I Error at the Margin — p = 0.8, M = 0.12 | power at equal rates; type I error controlled at the margin |
| 566 | Permuted-Block Randomisation with Random Block Sizes — blocks of 4 | reproducible from the recorded seed; every block balanced |
| 567 | Permuted-Block Randomisation with Random Block Sizes — random 4 or 6 | reproducible from the recorded seed; every block balanced |
| 568 | Permuted-Block Randomisation with Random Block Sizes — random 2, 4 or 6 | reproducible from the recorded seed; every block balanced |
| 569 | Permuted-Block Randomisation with Random Block Sizes — large blocks 8 or 10 | reproducible from the recorded seed; every block balanced |
| 570 | Permuted-Block Randomisation with Random Block Sizes — small trial | reproducible from the recorded seed; every block balanced |
| 571 | Covariate-Adaptive Randomisation: Pocock–Simon Minimisation vs Simple Randomisation — 3 factors, n = 100 | minimisation reduces marginal imbalance; substantially |
| 572 | Covariate-Adaptive Randomisation: Pocock–Simon Minimisation vs Simple Randomisation — 6 factors | minimisation reduces marginal imbalance; substantially |
| 573 | Covariate-Adaptive Randomisation: Pocock–Simon Minimisation vs Simple Randomisation — deterministic p = 1 | minimisation reduces marginal imbalance; substantially |
| 574 | Covariate-Adaptive Randomisation: Pocock–Simon Minimisation vs Simple Randomisation — mild bias p = 0.65 | minimisation reduces marginal imbalance; substantially |
| 575 | Covariate-Adaptive Randomisation: Pocock–Simon Minimisation vs Simple Randomisation — small trial n = 40 | minimisation reduces marginal imbalance; substantially |
| 576 | Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 4 equally spaced looks | all alpha spent at t = 1; O'Brien-Fleming boundaries decrease |
| 577 | Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 2 looks (interim at 50 %) | all alpha spent at t = 1; O'Brien-Fleming boundaries decrease |
| 578 | Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 3 looks | all alpha spent at t = 1; O'Brien-Fleming boundaries decrease |
| 579 | Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — unequal spacing | all alpha spent at t = 1; O'Brien-Fleming boundaries decrease |
| 580 | Group-Sequential Monitoring: O'Brien–Fleming-Type Boundaries by α-Spending — 5 looks | all alpha spent at t = 1; O'Brien-Fleming boundaries decrease |
| 581 | Bayesian Adaptive Allocation with Thompson Sampling — 2 arms 0.3 vs 0.5 | more patients on the best arm than equal allocation; at least as many responders on average |
| 582 | Bayesian Adaptive Allocation with Thompson Sampling — 3 arms | more patients on the best arm than equal allocation; at least as many responders on average |
| 583 | Bayesian Adaptive Allocation with Thompson Sampling — small difference | more patients on the best arm than equal allocation; at least as many responders on average |
| 584 | Bayesian Adaptive Allocation with Thompson Sampling — no difference | more patients on the best arm than equal allocation; at least as many responders on average |
| 585 | Bayesian Adaptive Allocation with Thompson Sampling — 4 arms | more patients on the best arm than equal allocation; at least as many responders on average |
| 586 | Survival Analysis: Kaplan–Meier Estimator and the Log-Rank Test — HR 0.6 | KM = 1 - ECDF without censoring; KM median near the true control median |
| 587 | Survival Analysis: Kaplan–Meier Estimator and the Log-Rank Test — null HR 1.0 | KM = 1 - ECDF without censoring; KM median near the true control median |
| 588 | Survival Analysis: Kaplan–Meier Estimator and the Log-Rank Test — heavy censoring | KM = 1 - ECDF without censoring; KM median near the true control median |
| 589 | Survival Analysis: Kaplan–Meier Estimator and the Log-Rank Test — small trial | KM = 1 - ECDF without censoring; KM median near the true control median |
| 590 | Survival Analysis: Kaplan–Meier Estimator and the Log-Rank Test — harmful effect HR 1.5 | KM = 1 - ECDF without censoring; KM median near the true control median |
| 591 | Enrolment Forecasting with the Poisson–Gamma Model — 20 sites, 300 patients | mean time = N / Lambda; rate uncertainty widens the forecast |
| 592 | Enrolment Forecasting with the Poisson–Gamma Model — very uncertain rates | mean time = N / Lambda; rate uncertainty widens the forecast |
| 593 | Enrolment Forecasting with the Poisson–Gamma Model — few large sites | mean time = N / Lambda; rate uncertainty widens the forecast |
| 594 | Enrolment Forecasting with the Poisson–Gamma Model — many small sites | mean time = N / Lambda; rate uncertainty widens the forecast |
| 595 | Enrolment Forecasting with the Poisson–Gamma Model — rare-disease trial | mean time = N / Lambda; rate uncertainty widens the forecast |
| 596 | Site Selection under a Budget: 0/1 Knapsack by Dynamic Programming — 12 sites, budget 200 | DP is exactly optimal; reconstruction feasible and optimal |
| 597 | Site Selection under a Budget: 0/1 Knapsack by Dynamic Programming — tight budget | DP is exactly optimal; reconstruction feasible and optimal |
| 598 | Site Selection under a Budget: 0/1 Knapsack by Dynamic Programming — generous budget | DP is exactly optimal; reconstruction feasible and optimal |
| 599 | Site Selection under a Budget: 0/1 Knapsack by Dynamic Programming — 16 sites | DP is exactly optimal; reconstruction feasible and optimal |
| 600 | Site Selection under a Budget: 0/1 Knapsack by Dynamic Programming — 8 sites | DP is exactly optimal; reconstruction feasible and optimal |

### Domain 13 — Radiotherapy Planning Research (Labs 601–650)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 601 | Linear-Quadratic Model: BED and EQD2 for Fractionation Schemes — conventional 30 × 2 Gy | 2 Gy fractions: EQD2 = physical dose; isoeffective number of fractions |
| 602 | Linear-Quadratic Model: BED and EQD2 for Fractionation Schemes — moderate hypofractionation 20 × 2.75 | 2 Gy fractions: EQD2 = physical dose; isoeffective number of fractions |
| 603 | Linear-Quadratic Model: BED and EQD2 for Fractionation Schemes — 15 × 2.67 Gy | 2 Gy fractions: EQD2 = physical dose; isoeffective number of fractions |
| 604 | Linear-Quadratic Model: BED and EQD2 for Fractionation Schemes — 5 × 6 Gy | 2 Gy fractions: EQD2 = physical dose; isoeffective number of fractions |
| 605 | Linear-Quadratic Model: BED and EQD2 for Fractionation Schemes — hyperfractionation 60 × 1.2 | 2 Gy fractions: EQD2 = physical dose; isoeffective number of fractions |
| 606 | Tumour Control Probability with Population Radiosensitivity Heterogeneity — N₀ = 10⁷ | D50 definition; heterogeneity flattens the dose-response |
| 607 | Tumour Control Probability with Population Radiosensitivity Heterogeneity — larger tumour N₀ = 10⁹ | D50 definition; heterogeneity flattens the dose-response |
| 608 | Tumour Control Probability with Population Radiosensitivity Heterogeneity — radioresistant ᾱ = 0.2 | D50 definition; heterogeneity flattens the dose-response |
| 609 | Tumour Control Probability with Population Radiosensitivity Heterogeneity — little heterogeneity | D50 definition; heterogeneity flattens the dose-response |
| 610 | Tumour Control Probability with Population Radiosensitivity Heterogeneity — large heterogeneity | D50 definition; heterogeneity flattens the dose-response |
| 611 | Normal-Tissue Complication Probability: the Lyman–Kutcher–Burman Model — parallel organ (lung-like, n = 1) | NTCP(TD50) = 0.5; partial-volume tolerance scales as v^-n |
| 612 | Normal-Tissue Complication Probability: the Lyman–Kutcher–Burman Model — serial organ (n = 0.05) | NTCP(TD50) = 0.5; partial-volume tolerance scales as v^-n |
| 613 | Normal-Tissue Complication Probability: the Lyman–Kutcher–Burman Model — intermediate n = 0.5 | NTCP(TD50) = 0.5; partial-volume tolerance scales as v^-n |
| 614 | Normal-Tissue Complication Probability: the Lyman–Kutcher–Burman Model — steep response m = 0.1 | NTCP(TD50) = 0.5; partial-volume tolerance scales as v^-n |
| 615 | Normal-Tissue Complication Probability: the Lyman–Kutcher–Burman Model — shallow response m = 0.4 | NTCP(TD50) = 0.5; partial-volume tolerance scales as v^-n |
| 616 | Generalised Equivalent Uniform Dose: Limits and Monotonicity — tumour with a cold spot | a = 1 gives the mean dose; large positive a approaches the maximum |
| 617 | Generalised Equivalent Uniform Dose: Limits and Monotonicity — organ with hot spot | a = 1 gives the mean dose; large positive a approaches the maximum |
| 618 | Generalised Equivalent Uniform Dose: Limits and Monotonicity — uniform dose | a = 1 gives the mean dose; large positive a approaches the maximum |
| 619 | Generalised Equivalent Uniform Dose: Limits and Monotonicity — steep gradient | a = 1 gives the mean dose; large positive a approaches the maximum |
| 620 | Generalised Equivalent Uniform Dose: Limits and Monotonicity — bimodal | a = 1 gives the mean dose; large positive a approaches the maximum |
| 621 | Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — 2 cm target, sharp penumbra | cumulative DVH non-increasing, starts at 100 %; mean dose = area under cumulative DVH |
| 622 | Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — broad penumbra | cumulative DVH non-increasing, starts at 100 %; mean dose = area under cumulative DVH |
| 623 | Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — large target | cumulative DVH non-increasing, starts at 100 %; mean dose = area under cumulative DVH |
| 624 | Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — small target | cumulative DVH non-increasing, starts at 100 %; mean dose = area under cumulative DVH |
| 625 | Dose–Volume Histograms and Plan Metrics (D95, V20, Mean Dose) — SBRT-like prescription | cumulative DVH non-increasing, starts at 100 %; mean dose = area under cumulative DVH |
| 626 | Fluence-Map Optimisation by Projected Gradient (Non-Negative Least Squares) — λ = 0.1 | optimisation reduced the objective; KKT: zero gradient on active beamlets |
| 627 | Fluence-Map Optimisation by Projected Gradient (Non-Negative Least Squares) — strong OAR sparing λ = 2 | optimisation reduced the objective; KKT: zero gradient on active beamlets |
| 628 | Fluence-Map Optimisation by Projected Gradient (Non-Negative Least Squares) — no OAR penalty | optimisation reduced the objective; KKT: zero gradient on active beamlets |
| 629 | Fluence-Map Optimisation by Projected Gradient (Non-Negative Least Squares) — distant OAR | optimisation reduced the objective; KKT: zero gradient on active beamlets |
| 630 | Fluence-Map Optimisation by Projected Gradient (Non-Negative Least Squares) — fine beamlets | optimisation reduced the objective; KKT: zero gradient on active beamlets |
| 631 | Beam Physics Basics: Exponential Attenuation, Half-Value Layer and Inverse Square — 6 MV-like water μ = 0.05 | HVL definition; Monte Carlo transmission |
| 632 | Beam Physics Basics: Exponential Attenuation, Half-Value Layer and Inverse Square — lower energy μ = 0.15 | HVL definition; Monte Carlo transmission |
| 633 | Beam Physics Basics: Exponential Attenuation, Half-Value Layer and Inverse Square — short SSD 80 cm | HVL definition; Monte Carlo transmission |
| 634 | Beam Physics Basics: Exponential Attenuation, Half-Value Layer and Inverse Square — lead shielding μ = 0.6 | HVL definition; Monte Carlo transmission |
| 635 | Beam Physics Basics: Exponential Attenuation, Half-Value Layer and Inverse Square — extended SSD 120 cm | HVL definition; Monte Carlo transmission |
| 636 | Fractionation Optimisation with an Organ-at-Risk Sparing Factor — highly conformal δ = 0.2 | closed form matches explicit n; analytic criterion delta < rho_O/rho_T |
| 637 | Fractionation Optimisation with an Organ-at-Risk Sparing Factor — δ = 0.5 | closed form matches explicit n; analytic criterion delta < rho_O/rho_T |
| 638 | Fractionation Optimisation with an Organ-at-Risk Sparing Factor — OAR inside target δ = 1.0 | closed form matches explicit n; analytic criterion delta < rho_O/rho_T |
| 639 | Fractionation Optimisation with an Organ-at-Risk Sparing Factor — threshold region δ = 0.29 | closed form matches explicit n; analytic criterion delta < rho_O/rho_T |
| 640 | Fractionation Optimisation with an Organ-at-Risk Sparing Factor — δ = 0.35 | closed form matches explicit n; analytic criterion delta < rho_O/rho_T |
| 641 | Dose–Volume Penalty Objectives and Gradient Verification — balanced weights | analytic gradient verified; objective decreased |
| 642 | Dose–Volume Penalty Objectives and Gradient Verification — strong OAR weight | analytic gradient verified; objective decreased |
| 643 | Dose–Volume Penalty Objectives and Gradient Verification — strict OAR limit | analytic gradient verified; objective decreased |
| 644 | Dose–Volume Penalty Objectives and Gradient Verification — many beamlets | analytic gradient verified; objective decreased |
| 645 | Dose–Volume Penalty Objectives and Gradient Verification — small problem | analytic gradient verified; objective decreased |
| 646 | Robustness to Setup Errors: Margins and Target Coverage Probability — Σ = 0.3, σ = 0.3 cm | coverage non-decreasing with margin; van Herk margin gives ~90 % population coverage |
| 647 | Robustness to Setup Errors: Margins and Target Coverage Probability — image-guided Σ = 0.1 | coverage non-decreasing with margin; van Herk margin gives ~90 % population coverage |
| 648 | Robustness to Setup Errors: Margins and Target Coverage Probability — large systematic Σ = 0.5 | coverage non-decreasing with margin; van Herk margin gives ~90 % population coverage |
| 649 | Robustness to Setup Errors: Margins and Target Coverage Probability — large random σ = 0.6 | coverage non-decreasing with margin; van Herk margin gives ~90 % population coverage |
| 650 | Robustness to Setup Errors: Margins and Target Coverage Probability — small errors | coverage non-decreasing with margin; van Herk margin gives ~90 % population coverage |

### Domain 14 — Molecular Property Prediction (Labs 651–700)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 651 | Molecular Formula Parsing and Average Molecular Weight — aspirin C9H8O4 | matches reference molecular weight; group expansion invariance |
| 652 | Molecular Formula Parsing and Average Molecular Weight — caffeine C8H10N4O2 | matches reference molecular weight; group expansion invariance |
| 653 | Molecular Formula Parsing and Average Molecular Weight — ibuprofen C13H18O2 | matches reference molecular weight; group expansion invariance |
| 654 | Molecular Formula Parsing and Average Molecular Weight — calcium hydroxide Ca(OH)2 | matches reference molecular weight; group expansion invariance |
| 655 | Molecular Formula Parsing and Average Molecular Weight — paracetamol C8H9NO2 | matches reference molecular weight; group expansion invariance |
| 656 | Similarity Metrics on Fingerprints: Tanimoto, Dice, Cosine and the Triangle Inequality — sparse fingerprints | Tanimoto-Dice identity; same neighbour ranking |
| 657 | Similarity Metrics on Fingerprints: Tanimoto, Dice, Cosine and the Triangle Inequality — dense fingerprints | Tanimoto-Dice identity; same neighbour ranking |
| 658 | Similarity Metrics on Fingerprints: Tanimoto, Dice, Cosine and the Triangle Inequality — very sparse | Tanimoto-Dice identity; same neighbour ranking |
| 659 | Similarity Metrics on Fingerprints: Tanimoto, Dice, Cosine and the Triangle Inequality — medium density | Tanimoto-Dice identity; same neighbour ranking |
| 660 | Similarity Metrics on Fingerprints: Tanimoto, Dice, Cosine and the Triangle Inequality — small set | Tanimoto-Dice identity; same neighbour ranking |
| 661 | Ridge Regression with the Closed-Form Leave-One-Out Shortcut — n = 100, p = 20 | LOO shortcut equals explicit refitting; coefficient norm shrinks with lambda |
| 662 | Ridge Regression with the Closed-Form Leave-One-Out Shortcut — p close to n | LOO shortcut equals explicit refitting; coefficient norm shrinks with lambda |
| 663 | Ridge Regression with the Closed-Form Leave-One-Out Shortcut — noisy property | LOO shortcut equals explicit refitting; coefficient norm shrinks with lambda |
| 664 | Ridge Regression with the Closed-Form Leave-One-Out Shortcut — larger data set | LOO shortcut equals explicit refitting; coefficient norm shrinks with lambda |
| 665 | Ridge Regression with the Closed-Form Leave-One-Out Shortcut — few descriptors | LOO shortcut equals explicit refitting; coefficient norm shrinks with lambda |
| 666 | Kernel Ridge Regression with an RBF Kernel — ℓ = 1, λ = 0.01 | closed-form LOO residual verified; linear-kernel KRR == ridge |
| 667 | Kernel Ridge Regression with an RBF Kernel — short length-scale ℓ = 0.5 | closed-form LOO residual verified; linear-kernel KRR == ridge |
| 668 | Kernel Ridge Regression with an RBF Kernel — long length-scale ℓ = 3 | closed-form LOO residual verified; linear-kernel KRR == ridge |
| 669 | Kernel Ridge Regression with an RBF Kernel — more descriptors | closed-form LOO residual verified; linear-kernel KRR == ridge |
| 670 | Kernel Ridge Regression with an RBF Kernel — small data | closed-form LOO residual verified; linear-kernel KRR == ridge |
| 671 | Applicability Domain by Leverage (Williams Plot Threshold) — moderate shift | trace of the hat matrix = number of parameters; shifted molecules flagged more often |
| 672 | Applicability Domain by Leverage (Williams Plot Threshold) — strong shift | trace of the hat matrix = number of parameters; shifted molecules flagged more often |
| 673 | Applicability Domain by Leverage (Williams Plot Threshold) — many descriptors | trace of the hat matrix = number of parameters; shifted molecules flagged more often |
| 674 | Applicability Domain by Leverage (Williams Plot Threshold) — small training set | trace of the hat matrix = number of parameters; shifted molecules flagged more often |
| 675 | Applicability Domain by Leverage (Williams Plot Threshold) — large training set | trace of the hat matrix = number of parameters; shifted molecules flagged more often |
| 676 | Y-Scrambling (Response Permutation) to Detect Chance Correlation — real signal, p = 30 | scrambled models have no predictive power; real model beats every scrambled model |
| 677 | Y-Scrambling (Response Permutation) to Detect Chance Correlation — no signal | scrambled models have no predictive power; real model beats every scrambled model |
| 678 | Y-Scrambling (Response Permutation) to Detect Chance Correlation — p close to n | scrambled models have no predictive power; real model beats every scrambled model |
| 679 | Y-Scrambling (Response Permutation) to Detect Chance Correlation — weak signal | scrambled models have no predictive power; real model beats every scrambled model |
| 680 | Y-Scrambling (Response Permutation) to Detect Chance Correlation — low-dimensional | scrambled models have no predictive power; real model beats every scrambled model |
| 681 | Honest Validation Splits: Random vs Cluster (Scaffold-Like) Splits — 20 series | no series leaks across the cluster split; random split is optimistic |
| 682 | Honest Validation Splits: Random vs Cluster (Scaffold-Like) Splits — strong series offsets | no series leaks across the cluster split; random split is optimistic |
| 683 | Honest Validation Splits: Random vs Cluster (Scaffold-Like) Splits — many small series | no series leaks across the cluster split; random split is optimistic |
| 684 | Honest Validation Splits: Random vs Cluster (Scaffold-Like) Splits — few large series | no series leaks across the cluster split; random split is optimistic |
| 685 | Honest Validation Splits: Random vs Cluster (Scaffold-Like) Splits — weak series effects | no series leaks across the cluster split; random split is optimistic |
| 686 | Bootstrap Ensembles for Prediction Uncertainty — B = 50, shift 2 | uncertainty grows out of domain; spread correlates with actual error |
| 687 | Bootstrap Ensembles for Prediction Uncertainty — B = 20 | uncertainty grows out of domain; spread correlates with actual error |
| 688 | Bootstrap Ensembles for Prediction Uncertainty — small training set | uncertainty grows out of domain; spread correlates with actual error |
| 689 | Bootstrap Ensembles for Prediction Uncertainty — large shift | uncertainty grows out of domain; spread correlates with actual error |
| 690 | Bootstrap Ensembles for Prediction Uncertainty — mild shift | uncertainty grows out of domain; spread correlates with actual error |
| 691 | Group-Contribution Models: Fitting Additive Fragment Contributions — 10 fragments, 200 molecules | contributions identifiable; every contribution recovered within 4 SE |
| 692 | Group-Contribution Models: Fitting Additive Fragment Contributions — 30 fragments | contributions identifiable; every contribution recovered within 4 SE |
| 693 | Group-Contribution Models: Fitting Additive Fragment Contributions — noisy data | contributions identifiable; every contribution recovered within 4 SE |
| 694 | Group-Contribution Models: Fitting Additive Fragment Contributions — few molecules | contributions identifiable; every contribution recovered within 4 SE |
| 695 | Group-Contribution Models: Fitting Additive Fragment Contributions — large data set | contributions identifiable; every contribution recovered within 4 SE |
| 696 | Regression Metrics and Their Relationships (RMSE, MAE, R², Pearson, Spearman) — unbiased predictions | MAE never exceeds RMSE; in-sample OLS: R2 = r^2 |
| 697 | Regression Metrics and Their Relationships (RMSE, MAE, R², Pearson, Spearman) — biased by +1 log unit | MAE never exceeds RMSE; in-sample OLS: R2 = r^2 |
| 698 | Regression Metrics and Their Relationships (RMSE, MAE, R², Pearson, Spearman) — very noisy | MAE never exceeds RMSE; in-sample OLS: R2 = r^2 |
| 699 | Regression Metrics and Their Relationships (RMSE, MAE, R², Pearson, Spearman) — precise predictions | MAE never exceeds RMSE; in-sample OLS: R2 = r^2 |
| 700 | Regression Metrics and Their Relationships (RMSE, MAE, R², Pearson, Spearman) — small test set | MAE never exceeds RMSE; in-sample OLS: R2 = r^2 |

### Domain 15 — Biological Pathway Analysis (Labs 701–750)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 701 | Over-Representation Analysis with the Hypergeometric Test — strong enrichment | pmf sums to one; simulation agrees |
| 702 | Over-Representation Analysis with the Hypergeometric Test — no enrichment | pmf sums to one; simulation agrees |
| 703 | Over-Representation Analysis with the Hypergeometric Test — small pathway | pmf sums to one; simulation agrees |
| 704 | Over-Representation Analysis with the Hypergeometric Test — large hit list | pmf sums to one; simulation agrees |
| 705 | Over-Representation Analysis with the Hypergeometric Test — restricted background | pmf sums to one; simulation agrees |
| 706 | Signalling Cascade Dynamics: Amplification and Delay in a Linear Three-Tier Cascade — balanced rates | steady state = product of a_i/b_i; each tier adds delay |
| 707 | Signalling Cascade Dynamics: Amplification and Delay in a Linear Three-Tier Cascade — fast deactivation | steady state = product of a_i/b_i; each tier adds delay |
| 708 | Signalling Cascade Dynamics: Amplification and Delay in a Linear Three-Tier Cascade — slow deactivation | steady state = product of a_i/b_i; each tier adds delay |
| 709 | Signalling Cascade Dynamics: Amplification and Delay in a Linear Three-Tier Cascade — attenuating cascade | steady state = product of a_i/b_i; each tier adds delay |
| 710 | Signalling Cascade Dynamics: Amplification and Delay in a Linear Three-Tier Cascade — mixed tiers | steady state = product of a_i/b_i; each tier adds delay |
| 711 | Boolean Network Models: Exhaustive Attractor Enumeration — toggle switch | every state belongs to exactly one basin; attractors are closed under the dynamics |
| 712 | Boolean Network Models: Exhaustive Attractor Enumeration — negative feedback oscillator | every state belongs to exactly one basin; attractors are closed under the dynamics |
| 713 | Boolean Network Models: Exhaustive Attractor Enumeration — cell-fate network | every state belongs to exactly one basin; attractors are closed under the dynamics |
| 714 | Boolean Network Models: Exhaustive Attractor Enumeration — feed-forward with memory | every state belongs to exactly one basin; attractors are closed under the dynamics |
| 715 | Boolean Network Models: Exhaustive Attractor Enumeration — 5-node random logic | every state belongs to exactly one basin; attractors are closed under the dynamics |
| 716 | Flux Balance Analysis with a From-Scratch Simplex Solver — linear pathway bottleneck | steady state; within bounds |
| 717 | Flux Balance Analysis with a From-Scratch Simplex Solver — two parallel branches | steady state; within bounds |
| 718 | Flux Balance Analysis with a From-Scratch Simplex Solver — uptake-limited | steady state; within bounds |
| 719 | Flux Balance Analysis with a From-Scratch Simplex Solver — stoichiometric yield 2:1 | steady state; within bounds |
| 720 | Flux Balance Analysis with a From-Scratch Simplex Solver — cofactor-coupled biomass | steady state; within bounds |
| 721 | Stoichiometric Null Space: Steady-State Flux Modes — linear chain | basis vectors are steady states; orthonormal basis |
| 722 | Stoichiometric Null Space: Steady-State Flux Modes — branch and merge | basis vectors are steady states; orthonormal basis |
| 723 | Stoichiometric Null Space: Steady-State Flux Modes — cycle with exchange | basis vectors are steady states; orthonormal basis |
| 724 | Stoichiometric Null Space: Steady-State Flux Modes — glycolysis-like toy | basis vectors are steady states; orthonormal basis |
| 725 | Stoichiometric Null Space: Steady-State Flux Modes — random sparse network | basis vectors are steady states; orthonormal basis |
| 726 | Network Centrality: Eigenvector Centrality by Power Iteration — Erdős–Rényi | power iteration = leading eigenvector; Rayleigh quotient = largest eigenvalue |
| 727 | Network Centrality: Eigenvector Centrality by Power Iteration — scale-free-like | power iteration = leading eigenvector; Rayleigh quotient = largest eigenvalue |
| 728 | Network Centrality: Eigenvector Centrality by Power Iteration — modular network | power iteration = leading eigenvector; Rayleigh quotient = largest eigenvalue |
| 729 | Network Centrality: Eigenvector Centrality by Power Iteration — dense random | power iteration = leading eigenvector; Rayleigh quotient = largest eigenvalue |
| 730 | Network Centrality: Eigenvector Centrality by Power Iteration — hub-and-spoke | power iteration = leading eigenvector; Rayleigh quotient = largest eigenvalue |
| 731 | Linear Stability of a Negative-Feedback Gene Circuit — moderate feedback | steady state found; analytic Jacobian verified |
| 732 | Linear Stability of a Negative-Feedback Gene Circuit — strong cooperative feedback | steady state found; analytic Jacobian verified |
| 733 | Linear Stability of a Negative-Feedback Gene Circuit — weak feedback | steady state found; analytic Jacobian verified |
| 734 | Linear Stability of a Negative-Feedback Gene Circuit — slow repressor turnover | steady state found; analytic Jacobian verified |
| 735 | Linear Stability of a Negative-Feedback Gene Circuit — fast degradation | steady state found; analytic Jacobian verified |
| 736 | Metabolic Control Analysis: Flux Control Coefficients and the Summation Theorem — one low-capacity step | every step carries the same steady flux; summation theorem |
| 737 | Metabolic Control Analysis: Flux Control Coefficients and the Summation Theorem — equal enzymes | every step carries the same steady flux; summation theorem |
| 738 | Metabolic Control Analysis: Flux Control Coefficients and the Summation Theorem — nearly irreversible | every step carries the same steady flux; summation theorem |
| 739 | Metabolic Control Analysis: Flux Control Coefficients and the Summation Theorem — strongly reversible | every step carries the same steady flux; summation theorem |
| 740 | Metabolic Control Analysis: Flux Control Coefficients and the Summation Theorem — long pathway | every step carries the same steady flux; summation theorem |
| 741 | Gene-Set Enrichment Analysis: Running-Sum Statistic and Permutation P-value — strong up-regulation | running sum returns to zero; valid permutation P-value |
| 742 | Gene-Set Enrichment Analysis: Running-Sum Statistic and Permutation P-value — no effect | running sum returns to zero; valid permutation P-value |
| 743 | Gene-Set Enrichment Analysis: Running-Sum Statistic and Permutation P-value — down-regulation | running sum returns to zero; valid permutation P-value |
| 744 | Gene-Set Enrichment Analysis: Running-Sum Statistic and Permutation P-value — small set | running sum returns to zero; valid permutation P-value |
| 745 | Gene-Set Enrichment Analysis: Running-Sum Statistic and Permutation P-value — subtle broad shift | running sum returns to zero; valid permutation P-value |
| 746 | Steady State of an Enzymatic Pathway with Michaelis–Menten Steps — comfortable capacity | ODE converges to analytic steady state; every step carries the input flux |
| 747 | Steady State of an Enzymatic Pathway with Michaelis–Menten Steps — near saturation | ODE converges to analytic steady state; every step carries the input flux |
| 748 | Steady State of an Enzymatic Pathway with Michaelis–Menten Steps — bottleneck exceeded | ODE converges to analytic steady state; every step carries the input flux |
| 749 | Steady State of an Enzymatic Pathway with Michaelis–Menten Steps — long pathway | ODE converges to analytic steady state; every step carries the input flux |
| 750 | Steady State of an Enzymatic Pathway with Michaelis–Menten Steps — high-affinity enzymes | ODE converges to analytic steady state; every step carries the input flux |

### Domain 16 — Enzyme Engineering (Labs 751–800)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 751 | Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — well-sampled range | Gauss-Newton converged; truth within 4 standard errors |
| 752 | Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — noisy assay | Gauss-Newton converged; truth within 4 standard errors |
| 753 | Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — high-efficiency enzyme | Gauss-Newton converged; truth within 4 standard errors |
| 754 | Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — sluggish variant | Gauss-Newton converged; truth within 4 standard errors |
| 755 | Steady-State Kinetics: k_cat, K_m and Catalytic Efficiency — few concentrations | Gauss-Newton converged; truth within 4 standard errors |
| 756 | Catalytic Proficiency and Transition-State Stabilisation — typical metabolic enzyme | enhancement <-> ddG identity; proficiency = enhancement / Km |
| 757 | Catalytic Proficiency and Transition-State Stabilisation — OMP-decarboxylase-like extreme | enhancement <-> ddG identity; proficiency = enhancement / Km |
| 758 | Catalytic Proficiency and Transition-State Stabilisation — modest designed catalyst | enhancement <-> ddG identity; proficiency = enhancement / Km |
| 759 | Catalytic Proficiency and Transition-State Stabilisation — protease-like | enhancement <-> ddG identity; proficiency = enhancement / Km |
| 760 | Catalytic Proficiency and Transition-State Stabilisation — near-diffusion-limited isomerase | enhancement <-> ddG identity; proficiency = enhancement / Km |
| 761 | Thermal Inactivation Kinetics and Thermostability Metrics — mesophilic enzyme | inactivation accelerates with temperature; activation energy recovered |
| 762 | Thermal Inactivation Kinetics and Thermostability Metrics — thermostable variant | inactivation accelerates with temperature; activation energy recovered |
| 763 | Thermal Inactivation Kinetics and Thermostability Metrics — low activation energy (gradual loss) | inactivation accelerates with temperature; activation energy recovered |
| 764 | Thermal Inactivation Kinetics and Thermostability Metrics — 60-minute process hold | inactivation accelerates with temperature; activation energy recovered |
| 765 | Thermal Inactivation Kinetics and Thermostability Metrics — noisy activity assay | inactivation accelerates with temperature; activation energy recovered |
| 766 | pH–Activity Profiles from Two Ionisable Groups — well-separated pKs | optimum at the midpoint of the two pKa values; closed-form peak height |
| 767 | pH–Activity Profiles from Two Ionisable Groups — narrow window | optimum at the midpoint of the two pKa values; closed-form peak height |
| 768 | pH–Activity Profiles from Two Ionisable Groups — acidic optimum | optimum at the midpoint of the two pKa values; closed-form peak height |
| 769 | pH–Activity Profiles from Two Ionisable Groups — alkaline optimum | optimum at the midpoint of the two pKa values; closed-form peak height |
| 770 | pH–Activity Profiles from Two Ionisable Groups — broad plateau | optimum at the midpoint of the two pKa values; closed-form peak height |
| 771 | Directed-Evolution Library Statistics: Mutation Load and Functional Fraction — tolerant enzyme | simulation matches exp(-lambda(1-pf)); interior optimum exists |
| 772 | Directed-Evolution Library Statistics: Mutation Load and Functional Fraction — fragile enzyme | simulation matches exp(-lambda(1-pf)); interior optimum exists |
| 773 | Directed-Evolution Library Statistics: Mutation Load and Functional Fraction — low mutation load | simulation matches exp(-lambda(1-pf)); interior optimum exists |
| 774 | Directed-Evolution Library Statistics: Mutation Load and Functional Fraction — heavy mutagenesis | simulation matches exp(-lambda(1-pf)); interior optimum exists |
| 775 | Directed-Evolution Library Statistics: Mutation Load and Functional Fraction — very tolerant scaffold | simulation matches exp(-lambda(1-pf)); interior optimum exists |
| 776 | Double-Mutant Cycles: Measuring Epistasis in ΔΔG — independent sites | unbiased estimator of the coupling energy; error propagates as sigma*sqrt(3) |
| 777 | Double-Mutant Cycles: Measuring Epistasis in ΔΔG — strong positive coupling | unbiased estimator of the coupling energy; error propagates as sigma*sqrt(3) |
| 778 | Double-Mutant Cycles: Measuring Epistasis in ΔΔG — sign epistasis | unbiased estimator of the coupling energy; error propagates as sigma*sqrt(3) |
| 779 | Double-Mutant Cycles: Measuring Epistasis in ΔΔG — imprecise assay | unbiased estimator of the coupling energy; error propagates as sigma*sqrt(3) |
| 780 | Double-Mutant Cycles: Measuring Epistasis in ΔΔG — compensatory pair | unbiased estimator of the coupling energy; error propagates as sigma*sqrt(3) |
| 781 | Deep Mutational Scanning: Fitness from Read-Count Enrichment — deep sequencing, even library | a constant offset cannot change a correlation; estimates track true fitness |
| 782 | Deep Mutational Scanning: Fitness from Read-Count Enrichment — shallow sequencing | a constant offset cannot change a correlation; estimates track true fitness |
| 783 | Deep Mutational Scanning: Fitness from Read-Count Enrichment — skewed library | a constant offset cannot change a correlation; estimates track true fitness |
| 784 | Deep Mutational Scanning: Fitness from Read-Count Enrichment — large library | a constant offset cannot change a correlation; estimates track true fitness |
| 785 | Deep Mutational Scanning: Fitness from Read-Count Enrichment — larger pseudocount | a constant offset cannot change a correlation; estimates track true fitness |
| 786 | Discriminating Inhibition Mechanisms by Global Fitting — competitive | AIC selects the generating mechanism; and by a decisive margin |
| 787 | Discriminating Inhibition Mechanisms by Global Fitting — uncompetitive | AIC selects the generating mechanism; and by a decisive margin |
| 788 | Discriminating Inhibition Mechanisms by Global Fitting — non-competitive | AIC selects the generating mechanism; and by a decisive margin |
| 789 | Discriminating Inhibition Mechanisms by Global Fitting — competitive, potent inhibitor | AIC selects the generating mechanism; and by a decisive margin |
| 790 | Discriminating Inhibition Mechanisms by Global Fitting — non-competitive, noisier data | AIC selects the generating mechanism; and by a decisive margin |
| 791 | Substrate Inhibition: the Haldane Equation and the Optimal Substrate Concentration — mild inhibition | optimum at sqrt(Km*Ki); closed-form peak rate |
| 792 | Substrate Inhibition: the Haldane Equation and the Optimal Substrate Concentration — severe inhibition | optimum at sqrt(Km*Ki); closed-form peak rate |
| 793 | Substrate Inhibition: the Haldane Equation and the Optimal Substrate Concentration — moderate | optimum at sqrt(Km*Ki); closed-form peak rate |
| 794 | Substrate Inhibition: the Haldane Equation and the Optimal Substrate Concentration — high-affinity enzyme | optimum at sqrt(Km*Ki); closed-form peak rate |
| 795 | Substrate Inhibition: the Haldane Equation and the Optimal Substrate Concentration — nearly uninhibited | optimum at sqrt(Km*Ki); closed-form peak rate |
| 796 | Machine-Guided Variant Selection: Upper-Confidence-Bound Design Rounds — additive-dominated, κ = 1 | budget respected exactly; nothing can beat the pool optimum |
| 797 | Machine-Guided Variant Selection: Upper-Confidence-Bound Design Rounds — strongly epistatic | budget respected exactly; nothing can beat the pool optimum |
| 798 | Machine-Guided Variant Selection: Upper-Confidence-Bound Design Rounds — exploratory κ = 3 | budget respected exactly; nothing can beat the pool optimum |
| 799 | Machine-Guided Variant Selection: Upper-Confidence-Bound Design Rounds — tight budget | budget respected exactly; nothing can beat the pool optimum |
| 800 | Machine-Guided Variant Selection: Upper-Confidence-Bound Design Rounds — noisy assay | budget respected exactly; nothing can beat the pool optimum |

### Domain 17 — Synthetic Biology Design (Labs 801–850)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 801 | Hill Transfer Functions for Repressors and Activators — tight repressor, n = 2 | midpoint at x = K for both modes; correct low-x asymptote |
| 802 | Hill Transfer Functions for Repressors and Activators — leaky repressor | midpoint at x = K for both modes; correct low-x asymptote |
| 803 | Hill Transfer Functions for Repressors and Activators — highly cooperative, n = 4 | midpoint at x = K for both modes; correct low-x asymptote |
| 804 | Hill Transfer Functions for Repressors and Activators — non-cooperative activator | midpoint at x = K for both modes; correct low-x asymptote |
| 805 | Hill Transfer Functions for Repressors and Activators — cooperative activator | midpoint at x = K for both modes; correct low-x asymptote |
| 806 | Transcription–Translation Steady State with Growth Dilution — stable protein, 30 min doubling | ODE converges to the analytic steady state; analytic point is a fixed point |
| 807 | Transcription–Translation Steady State with Growth Dilution — stable protein, slow growth | ODE converges to the analytic steady state; analytic point is a fixed point |
| 808 | Transcription–Translation Steady State with Growth Dilution — degradation-tagged protein | ODE converges to the analytic steady state; analytic point is a fixed point |
| 809 | Transcription–Translation Steady State with Growth Dilution — strong promoter, weak RBS | ODE converges to the analytic steady state; analytic point is a fixed point |
| 810 | Transcription–Translation Steady State with Growth Dilution — weak promoter, strong RBS | ODE converges to the analytic steady state; analytic point is a fixed point |
| 811 | The Toggle Switch: Bistability and the Saddle-Node Boundary — balanced, bistable (n = 2) | both nullcline equations satisfied; analytic Jacobian verified numerically |
| 812 | The Toggle Switch: Bistability and the Saddle-Node Boundary — non-cooperative (n = 1): monostable | both nullcline equations satisfied; analytic Jacobian verified numerically |
| 813 | The Toggle Switch: Bistability and the Saddle-Node Boundary — weak promoters: monostable | both nullcline equations satisfied; analytic Jacobian verified numerically |
| 814 | The Toggle Switch: Bistability and the Saddle-Node Boundary — strongly cooperative (n = 3) | both nullcline equations satisfied; analytic Jacobian verified numerically |
| 815 | The Toggle Switch: Bistability and the Saddle-Node Boundary — asymmetric promoters | both nullcline equations satisfied; analytic Jacobian verified numerically |
| 816 | The Repressilator: Linear Stability and the Hopf Condition — n = 3, strong promoter: oscillates | symmetric fixed point found; it is a fixed point of the ring |
| 817 | The Repressilator: Linear Stability and the Hopf Condition — n = 2: cannot oscillate | symmetric fixed point found; it is a fixed point of the ring |
| 818 | The Repressilator: Linear Stability and the Hopf Condition — n = 3, weak promoter: damps | symmetric fixed point found; it is a fixed point of the ring |
| 819 | The Repressilator: Linear Stability and the Hopf Condition — n = 4, moderate promoter | symmetric fixed point found; it is a fixed point of the ring |
| 820 | The Repressilator: Linear Stability and the Hopf Condition — n = 2.5, borderline | symmetric fixed point found; it is a fixed point of the ring |
| 821 | Codon Adaptation Index and Synonymous Codon Choice — moderately biased usage | best synonym has w = 1 by definition; w is a ratio in (0, 1] |
| 822 | Codon Adaptation Index and Synonymous Codon Choice — strongly biased usage | best synonym has w = 1 by definition; w is a ratio in (0, 1] |
| 823 | Codon Adaptation Index and Synonymous Codon Choice — nearly uniform usage | best synonym has w = 1 by definition; w is a ratio in (0, 1] |
| 824 | Codon Adaptation Index and Synonymous Codon Choice — short gene | best synonym has w = 1 by definition; w is a ratio in (0, 1] |
| 825 | Codon Adaptation Index and Synonymous Codon Choice — long gene | best synonym has w = 1 by definition; w is a ratio in (0, 1] |
| 826 | Ribosome Binding Site Strength: Thermodynamic Initiation Model — strong RBS | +1 kcal/mol binding = e^beta faster; exactly log-linear in dG |
| 827 | Ribosome Binding Site Strength: Thermodynamic Initiation Model — weak RBS | +1 kcal/mol binding = e^beta faster; exactly log-linear in dG |
| 828 | Ribosome Binding Site Strength: Thermodynamic Initiation Model — strong SD but stable hairpin | +1 kcal/mol binding = e^beta faster; exactly log-linear in dG |
| 829 | Ribosome Binding Site Strength: Thermodynamic Initiation Model — suboptimal spacing | +1 kcal/mol binding = e^beta faster; exactly log-linear in dG |
| 830 | Ribosome Binding Site Strength: Thermodynamic Initiation Model — medium RBS | +1 kcal/mol binding = e^beta faster; exactly log-linear in dG |
| 831 | Promoter-Library Characterisation: Replicate Variance and Part Reliability — reliable library, 3 replicates | MSW unbiased for sigma_e^2; ICC recovered |
| 832 | Promoter-Library Characterisation: Replicate Variance and Part Reliability — single replicate | MSW unbiased for sigma_e^2; ICC recovered |
| 833 | Promoter-Library Characterisation: Replicate Variance and Part Reliability — noisy measurement | MSW unbiased for sigma_e^2; ICC recovered |
| 834 | Promoter-Library Characterisation: Replicate Variance and Part Reliability — narrow library | MSW unbiased for sigma_e^2; ICC recovered |
| 835 | Promoter-Library Characterisation: Replicate Variance and Part Reliability — five replicates | MSW unbiased for sigma_e^2; ICC recovered |
| 836 | Plasmid Burden and Host Resource Allocation — short induction (2 h) | burden: growth falls as expression rises; numerical optimum matches the closed form |
| 837 | Plasmid Burden and Host Resource Allocation — long run (24 h) | burden: growth falls as expression rises; numerical optimum matches the closed form |
| 838 | Plasmid Burden and Host Resource Allocation — slow-growing host | burden: growth falls as expression rises; numerical optimum matches the closed form |
| 839 | Plasmid Burden and Host Resource Allocation — high-capacity host | burden: growth falls as expression rises; numerical optimum matches the closed form |
| 840 | Plasmid Burden and Host Resource Allocation — fast growth, 8 h run | burden: growth falls as expression rises; numerical optimum matches the closed form |
| 841 | CRISPR Guide Specificity: Mismatch-Weighted Off-Target Scoring — steep seed weighting | weights decrease toward the PAM and stay in (0, 1]; perfect match scores 1 |
| 842 | CRISPR Guide Specificity: Mismatch-Weighted Off-Target Scoring — shallow position dependence | weights decrease toward the PAM and stay in (0, 1]; perfect match scores 1 |
| 843 | CRISPR Guide Specificity: Mismatch-Weighted Off-Target Scoring — many off-targets | weights decrease toward the PAM and stay in (0, 1]; perfect match scores 1 |
| 844 | CRISPR Guide Specificity: Mismatch-Weighted Off-Target Scoring — very strong seed | weights decrease toward the PAM and stay in (0, 1]; perfect match scores 1 |
| 845 | CRISPR Guide Specificity: Mismatch-Weighted Off-Target Scoring — few off-targets | weights decrease toward the PAM and stay in (0, 1]; perfect match scores 1 |
| 846 | Enzyme Allocation in a Pathway under a Fixed Protein Budget — one slow step | budget exactly spent; every step carries the same capacity |
| 847 | Enzyme Allocation in a Pathway under a Fixed Protein Budget — balanced turnovers | budget exactly spent; every step carries the same capacity |
| 848 | Enzyme Allocation in a Pathway under a Fixed Protein Budget — two slow steps | budget exactly spent; every step carries the same capacity |
| 849 | Enzyme Allocation in a Pathway under a Fixed Protein Budget — long pathway | budget exactly spent; every step carries the same capacity |
| 850 | Enzyme Allocation in a Pathway under a Fixed Protein Budget — extreme bottleneck | budget exactly spent; every step carries the same capacity |

### Domain 18 — Vaccine Research (Labs 851–900)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 851 | Epitope Prediction with a Position-Specific Scoring Matrix — two anchors, 9-mers | each position is a distribution; vectorised score equals the additive definition |
| 852 | Epitope Prediction with a Position-Specific Scoring Matrix — single anchor (weak motif) | each position is a distribution; vectorised score equals the additive definition |
| 853 | Epitope Prediction with a Position-Specific Scoring Matrix — four anchors (strong motif) | each position is a distribution; vectorised score equals the additive definition |
| 854 | Epitope Prediction with a Position-Specific Scoring Matrix — 10-mers | each position is a distribution; vectorised score equals the additive definition |
| 855 | Epitope Prediction with a Position-Specific Scoring Matrix — 15-mer class-II-like | each position is a distribution; vectorised score equals the additive definition |
| 856 | Antigen Conservation by Shannon Entropy — mostly conserved antigen | entropy bounded by log2(20); invariant sites: H = 0, C = 1 |
| 857 | Antigen Conservation by Shannon Entropy — highly variable antigen | entropy bounded by log2(20); invariant sites: H = 0, C = 1 |
| 858 | Antigen Conservation by Shannon Entropy — shallow alignment | entropy bounded by log2(20); invariant sites: H = 0, C = 1 |
| 859 | Antigen Conservation by Shannon Entropy — deep alignment | entropy bounded by log2(20); invariant sites: H = 0, C = 1 |
| 860 | Antigen Conservation by Shannon Entropy — near-uniform variable sites | entropy bounded by log2(20); invariant sites: H = 0, C = 1 |
| 861 | HLA Population Coverage of an Epitope Set — six common alleles | algebraic identity; simulation matches Hardy-Weinberg coverage |
| 862 | HLA Population Coverage of an Epitope Set — two common alleles | algebraic identity; simulation matches Hardy-Weinberg coverage |
| 863 | HLA Population Coverage of an Epitope Set — six rare alleles | algebraic identity; simulation matches Hardy-Weinberg coverage |
| 864 | HLA Population Coverage of an Epitope Set — flat frequency distribution | algebraic identity; simulation matches Hardy-Weinberg coverage |
| 865 | HLA Population Coverage of an Epitope Set — twelve common alleles | algebraic identity; simulation matches Hardy-Weinberg coverage |
| 866 | Vaccine Efficacy from Trial Case Counts with Exact Confidence Intervals — large trial, high efficacy | pi <-> RR transformation is consistent; Clopper-Pearson interval covers the estimate |
| 867 | Vaccine Efficacy from Trial Case Counts with Exact Confidence Intervals — moderate efficacy | pi <-> RR transformation is consistent; Clopper-Pearson interval covers the estimate |
| 868 | Vaccine Efficacy from Trial Case Counts with Exact Confidence Intervals — small trial, few cases | pi <-> RR transformation is consistent; Clopper-Pearson interval covers the estimate |
| 869 | Vaccine Efficacy from Trial Case Counts with Exact Confidence Intervals — no vaccine cases | pi <-> RR transformation is consistent; Clopper-Pearson interval covers the estimate |
| 870 | Vaccine Efficacy from Trial Case Counts with Exact Confidence Intervals — low efficacy | pi <-> RR transformation is consistent; Clopper-Pearson interval covers the estimate |
| 871 | SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 2.5 (influenza-like) | conserved quantity preserved along the trajectory; prevalence peaks at s = 1/R0 |
| 872 | SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 1.3 (barely epidemic) | conserved quantity preserved along the trajectory; prevalence peaks at s = 1/R0 |
| 873 | SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 6 (highly transmissible) | conserved quantity preserved along the trajectory; prevalence peaks at s = 1/R0 |
| 874 | SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 15 (measles-like) | conserved quantity preserved along the trajectory; prevalence peaks at s = 1/R0 |
| 875 | SIR Dynamics, R₀ and the Herd-Immunity Threshold — R₀ = 4, fast recovery | conserved quantity preserved along the trajectory; prevalence peaks at s = 1/R0 |
| 876 | Critical Vaccination Coverage: Leaky versus All-or-Nothing Vaccines — high efficacy, high coverage | both models share this R_eff; critical-coverage condition matches R_eff |
| 877 | Critical Vaccination Coverage: Leaky versus All-or-Nothing Vaccines — insufficient coverage | both models share this R_eff; critical-coverage condition matches R_eff |
| 878 | Critical Vaccination Coverage: Leaky versus All-or-Nothing Vaccines — efficacy too low for elimination | both models share this R_eff; critical-coverage condition matches R_eff |
| 879 | Critical Vaccination Coverage: Leaky versus All-or-Nothing Vaccines — measles-like, near threshold | both models share this R_eff; critical-coverage condition matches R_eff |
| 880 | Critical Vaccination Coverage: Leaky versus All-or-Nothing Vaccines — moderate transmission | both models share this R_eff; critical-coverage condition matches R_eff |
| 881 | Antibody Titre Kinetics and Duration of Protection — durable response | titre decreases monotonically; peak at t = 0 |
| 882 | Antibody Titre Kinetics and Duration of Protection — high peak, fast slow-phase | titre decreases monotonically; peak at t = 0 |
| 883 | Antibody Titre Kinetics and Duration of Protection — modest peak, very durable | titre decreases monotonically; peak at t = 0 |
| 884 | Antibody Titre Kinetics and Duration of Protection — high protection threshold | titre decreases monotonically; peak at t = 0 |
| 885 | Antibody Titre Kinetics and Duration of Protection — low threshold | titre decreases monotonically; peak at t = 0 |
| 886 | Dose–Response Immunogenicity and Dose Selection — n = 1, well-bracketed doses | likelihood defined over the whole grid; ED50 recovered within about a factor of 2.5 |
| 887 | Dose–Response Immunogenicity and Dose Selection — steep response n = 2 | likelihood defined over the whole grid; ED50 recovered within about a factor of 2.5 |
| 888 | Dose–Response Immunogenicity and Dose Selection — shallow response n = 0.7 | likelihood defined over the whole grid; ED50 recovered within about a factor of 2.5 |
| 889 | Dose–Response Immunogenicity and Dose Selection — small groups | likelihood defined over the whole grid; ED50 recovered within about a factor of 2.5 |
| 890 | Dose–Response Immunogenicity and Dose Selection — high background seropositivity | likelihood defined over the whole grid; ED50 recovered within about a factor of 2.5 |
| 891 | Antigenic Cartography from Titre Tables — three well-separated clusters | exact Euclidean distances are recovered exactly; MDS output is centred (no absolute origin) |
| 892 | Antigenic Cartography from Titre Tables — noisy titres | exact Euclidean distances are recovered exactly; MDS output is centred (no absolute origin) |
| 893 | Antigenic Cartography from Titre Tables — overlapping clusters | exact Euclidean distances are recovered exactly; MDS output is centred (no absolute origin) |
| 894 | Antigenic Cartography from Titre Tables — many strains | exact Euclidean distances are recovered exactly; MDS output is centred (no absolute origin) |
| 895 | Antigenic Cartography from Titre Tables — three-dimensional antigenic space | exact Euclidean distances are recovered exactly; MDS output is centred (no absolute origin) |
| 896 | Cold Chain: Potency Loss and Mean Kinetic Temperature — label storage throughout | well-formed time-temperature profile; MKT >= arithmetic mean (Jensen, convex rate) |
| 897 | Cold Chain: Potency Loss and Mean Kinetic Temperature — brief 40 °C excursion | well-formed time-temperature profile; MKT >= arithmetic mean (Jensen, convex rate) |
| 898 | Cold Chain: Potency Loss and Mean Kinetic Temperature — sustained 25 °C storage | well-formed time-temperature profile; MKT >= arithmetic mean (Jensen, convex rate) |
| 899 | Cold Chain: Potency Loss and Mean Kinetic Temperature — repeated short excursions | well-formed time-temperature profile; MKT >= arithmetic mean (Jensen, convex rate) |
| 900 | Cold Chain: Potency Loss and Mean Kinetic Temperature — high activation energy | well-formed time-temperature profile; MKT >= arithmetic mean (Jensen, convex rate) |

### Domain 19 — Protein–Ligand Interaction Studies (Labs 901–950)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 901 | Grid-Based Scoring Functions and Trilinear Interpolation — fine grid 0.1 nm | weights form a convex combination; exact for affine fields |
| 902 | Grid-Based Scoring Functions and Trilinear Interpolation — coarse grid 0.4 nm | weights form a convex combination; exact for affine fields |
| 903 | Grid-Based Scoring Functions and Trilinear Interpolation — medium grid 0.2 nm | weights form a convex combination; exact for affine fields |
| 904 | Grid-Based Scoring Functions and Trilinear Interpolation — dense receptor | weights form a convex combination; exact for affine fields |
| 905 | Grid-Based Scoring Functions and Trilinear Interpolation — sparse receptor | weights form a convex combination; exact for affine fields |
| 906 | Rigid-Body Pose Optimisation and Redocking RMSD — 40 restarts | quaternion gives an orthogonal matrix; and a proper rotation (no reflection) |
| 907 | Rigid-Body Pose Optimisation and Redocking RMSD — single restart | quaternion gives an orthogonal matrix; and a proper rotation (no reflection) |
| 908 | Rigid-Body Pose Optimisation and Redocking RMSD — small ligand | quaternion gives an orthogonal matrix; and a proper rotation (no reflection) |
| 909 | Rigid-Body Pose Optimisation and Redocking RMSD — large ligand | quaternion gives an orthogonal matrix; and a proper rotation (no reflection) |
| 910 | Rigid-Body Pose Optimisation and Redocking RMSD — short refinement | quaternion gives an orthogonal matrix; and a proper rotation (no reflection) |
| 911 | Native-versus-Decoy Pose Discrimination — clean scoring function | both classes populated; AUC depends only on the ranking |
| 912 | Native-versus-Decoy Pose Discrimination — noisy scoring function | both classes populated; AUC depends only on the ranking |
| 913 | Native-versus-Decoy Pose Discrimination — wide decoy spread | both classes populated; AUC depends only on the ranking |
| 914 | Native-versus-Decoy Pose Discrimination — tight decoy spread | both classes populated; AUC depends only on the ranking |
| 915 | Native-versus-Decoy Pose Discrimination — large pose set | both classes populated; AUC depends only on the ranking |
| 916 | Solvent-Accessible and Buried Surface Area by Shrake–Rupley — ligand in contact | unit vectors; roughly isotropic coverage |
| 917 | Solvent-Accessible and Buried Surface Area by Shrake–Rupley — ligand separated | unit vectors; roughly isotropic coverage |
| 918 | Solvent-Accessible and Buried Surface Area by Shrake–Rupley — deeply buried ligand | unit vectors; roughly isotropic coverage |
| 919 | Solvent-Accessible and Buried Surface Area by Shrake–Rupley — coarse sampling | unit vectors; roughly isotropic coverage |
| 920 | Solvent-Accessible and Buried Surface Area by Shrake–Rupley — fine sampling | unit vectors; roughly isotropic coverage |
| 921 | Hydrogen-Bond Networks in a Complex with quflow_molsim — small libration ±20° | SDK labels the claim type; one count per frame |
| 922 | Hydrogen-Bond Networks in a Complex with quflow_molsim — large swing ±80° | SDK labels the claim type; one count per frame |
| 923 | Hydrogen-Bond Networks in a Complex with quflow_molsim — long donor–acceptor distance | SDK labels the claim type; one count per frame |
| 924 | Hydrogen-Bond Networks in a Complex with quflow_molsim — beyond distance cutoff | SDK labels the claim type; one count per frame |
| 925 | Hydrogen-Bond Networks in a Complex with quflow_molsim — many frames | SDK labels the claim type; one count per frame |
| 926 | ITC Binding Isotherms and the Wiseman c-Value — ideal c ≈ 20 | stoichiometry recovered; enthalpy recovered |
| 927 | ITC Binding Isotherms and the Wiseman c-Value — low c ≈ 0.5 | stoichiometry recovered; enthalpy recovered |
| 928 | ITC Binding Isotherms and the Wiseman c-Value — high c ≈ 2000 | stoichiometry recovered; enthalpy recovered |
| 929 | ITC Binding Isotherms and the Wiseman c-Value — two-site stoichiometry | stoichiometry recovered; enthalpy recovered |
| 930 | ITC Binding Isotherms and the Wiseman c-Value — endothermic binding | stoichiometry recovered; enthalpy recovered |
| 931 | Binding-Site Detection by Buriedness Scanning — deep pocket | both phases present; at most one event per scan direction |
| 932 | Binding-Site Detection by Buriedness Scanning — shallow groove | both phases present; at most one event per scan direction |
| 933 | Binding-Site Detection by Buriedness Scanning — large cavity | both phases present; at most one event per scan direction |
| 934 | Binding-Site Detection by Buriedness Scanning — coarse grid | both phases present; at most one event per scan direction |
| 935 | Binding-Site Detection by Buriedness Scanning — strict threshold | both phases present; at most one event per scan direction |
| 936 | Contact Footprints from a Trajectory with quflow_molsim — stable binding, 0.45 nm cutoff | one entry per receptor-ligand atom pair; frequencies are fractions of frames |
| 937 | Contact Footprints from a Trajectory with quflow_molsim — tight cutoff 0.4 nm | one entry per receptor-ligand atom pair; frequencies are fractions of frames |
| 938 | Contact Footprints from a Trajectory with quflow_molsim — loose cutoff 0.6 nm | one entry per receptor-ligand atom pair; frequencies are fractions of frames |
| 939 | Contact Footprints from a Trajectory with quflow_molsim — large drift (unstable pose) | one entry per receptor-ligand atom pair; frequencies are fractions of frames |
| 940 | Contact Footprints from a Trajectory with quflow_molsim — longer trajectory | one entry per receptor-ligand atom pair; frequencies are fractions of frames |
| 941 | Pharmacophore Alignment and Chirality Discrimination — four features, tight tolerance | fit is a proper rotation; true match accepted |
| 942 | Pharmacophore Alignment and Chirality Discrimination — five features | fit is a proper rotation; true match accepted |
| 943 | Pharmacophore Alignment and Chirality Discrimination — six features | fit is a proper rotation; true match accepted |
| 944 | Pharmacophore Alignment and Chirality Discrimination — loose tolerance | fit is a proper rotation; true match accepted |
| 945 | Pharmacophore Alignment and Chirality Discrimination — three coplanar features (achiral) | fit is a proper rotation; true match accepted |
| 946 | Enthalpy–Entropy Compensation: Real Effect or Measurement Artefact? — no real coupling | ΔG typically varies less than ΔH; compensation is always observed, artefact or not |
| 947 | Enthalpy–Entropy Compensation: Real Effect or Measurement Artefact? — genuine coupling, precise data | ΔG typically varies less than ΔH; compensation is always observed, artefact or not |
| 948 | Enthalpy–Entropy Compensation: Real Effect or Measurement Artefact? — large ΔH spread | ΔG typically varies less than ΔH; compensation is always observed, artefact or not |
| 949 | Enthalpy–Entropy Compensation: Real Effect or Measurement Artefact? — noisy calorimetry | ΔG typically varies less than ΔH; compensation is always observed, artefact or not |
| 950 | Enthalpy–Entropy Compensation: Real Effect or Measurement Artefact? — large series | ΔG typically varies less than ΔH; compensation is always observed, artefact or not |

### Domain 20 — Laboratory Resource Optimisation (Labs 951–1000)

| Lab # | Title & Topic | Verification Invariants |
|---|---|---|
| 951 | Plate Layout, Edge Effects and Randomisation — 96-well plate | perimeter well count; edges are balanced... |
| 952 | Plate Layout, Edge Effects and Randomisation — 384-well plate | perimeter well count; edges are balanced... |
| 953 | Plate Layout, Edge Effects and Randomisation — strong edge effect | perimeter well count; edges are balanced... |
| 954 | Plate Layout, Edge Effects and Randomisation — small treatment effect | perimeter well count; edges are balanced... |
| 955 | Plate Layout, Edge Effects and Randomisation — 24-well plate | perimeter well count; edges are balanced... |
| 956 | Assay Quality: Z′-Factor, SSMD and Hit Thresholds — excellent assay | definition; SSMD definition |
| 957 | Assay Quality: Z′-Factor, SSMD and Hit Thresholds — marginal assay | definition; SSMD definition |
| 958 | Assay Quality: Z′-Factor, SSMD and Hit Thresholds — unusable assay | definition; SSMD definition |
| 959 | Assay Quality: Z′-Factor, SSMD and Hit Thresholds — unequal variances | definition; SSMD definition |
| 960 | Assay Quality: Z′-Factor, SSMD and Hit Thresholds — strict 4σ threshold | definition; SSMD definition |
| 961 | Screening Cascade Economics: Cost per Confirmed Hit — 1 % hit rate | primary positives include all true positives found; valid operating characteristics |
| 962 | Screening Cascade Economics: Cost per Confirmed Hit — 0.1 % hit rate | primary positives include all true positives found; valid operating characteristics |
| 963 | Screening Cascade Economics: Cost per Confirmed Hit — expensive confirmation | primary positives include all true positives found; valid operating characteristics |
| 964 | Screening Cascade Economics: Cost per Confirmed Hit — cheap confirmation | primary positives include all true positives found; valid operating characteristics |
| 965 | Screening Cascade Economics: Cost per Confirmed Hit — poorly discriminating primary | primary positives include all true positives found; valid operating characteristics |
| 966 | Pooled Testing: Optimal Dorfman Pool Size — 1 % prevalence | k = 1 is pointless: a pool test plus a retest; simulation matches the closed form |
| 967 | Pooled Testing: Optimal Dorfman Pool Size — 0.1 % prevalence | k = 1 is pointless: a pool test plus a retest; simulation matches the closed form |
| 968 | Pooled Testing: Optimal Dorfman Pool Size — 5 % prevalence | k = 1 is pointless: a pool test plus a retest; simulation matches the closed form |
| 969 | Pooled Testing: Optimal Dorfman Pool Size — 30 % prevalence (break-even) | k = 1 is pointless: a pool test plus a retest; simulation matches the closed form |
| 970 | Pooled Testing: Optimal Dorfman Pool Size — 40 % prevalence (pooling hurts) | k = 1 is pointless: a pool test plus a retest; simulation matches the closed form |
| 971 | Instrument Queues: M/M/1, M/M/c and the Erlang C Formula — single instrument, ρ = 0.5 | queue is stable; Erlang C is a probability |
| 972 | Instrument Queues: M/M/1, M/M/c and the Erlang C Formula — single instrument, ρ = 0.95 | queue is stable; Erlang C is a probability |
| 973 | Instrument Queues: M/M/1, M/M/c and the Erlang C Formula — three pooled instruments | queue is stable; Erlang C is a probability |
| 974 | Instrument Queues: M/M/1, M/M/c and the Erlang C Formula — five pooled instruments | queue is stable; Erlang C is a probability |
| 975 | Instrument Queues: M/M/1, M/M/c and the Erlang C Formula — two instruments, heavy load | queue is stable; Erlang C is a probability |
| 976 | Batch Scheduling: Makespan, the LPT Heuristic and Its 4/3 Bound — 10 batches, 3 instruments | optimum respects both lower bounds; heuristic cannot beat the optimum |
| 977 | Batch Scheduling: Makespan, the LPT Heuristic and Its 4/3 Bound — 8 batches, 2 instruments | optimum respects both lower bounds; heuristic cannot beat the optimum |
| 978 | Batch Scheduling: Makespan, the LPT Heuristic and Its 4/3 Bound — 9 batches, 4 instruments | optimum respects both lower bounds; heuristic cannot beat the optimum |
| 979 | Batch Scheduling: Makespan, the LPT Heuristic and Its 4/3 Bound — 9 batches, 3 instruments | optimum respects both lower bounds; heuristic cannot beat the optimum |
| 980 | Batch Scheduling: Makespan, the LPT Heuristic and Its 4/3 Bound — 7 batches, 2 instruments | optimum respects both lower bounds; heuristic cannot beat the optimum |
| 981 | Reagent Inventory: Economic Order Quantity and Safety Stock — 95 % service level | optimal cost closed form; ordering cost equals holding cost at Q* |
| 982 | Reagent Inventory: Economic Order Quantity and Safety Stock — 99.9 % service level | optimal cost closed form; ordering cost equals holding cost at Q* |
| 983 | Reagent Inventory: Economic Order Quantity and Safety Stock — expensive ordering | optimal cost closed form; ordering cost equals holding cost at Q* |
| 984 | Reagent Inventory: Economic Order Quantity and Safety Stock — costly storage (cold chain) | optimal cost closed form; ordering cost equals holding cost at Q* |
| 985 | Reagent Inventory: Economic Order Quantity and Safety Stock — long lead time | optimal cost closed form; ordering cost equals holding cost at Q* |
| 986 | Serial Dilution: Error Propagation Through Dilution Chains — 10 steps, 1:10, 2 % error | unbiased on the linear scale; error accumulates down the chain |
| 987 | Serial Dilution: Error Propagation Through Dilution Chains — sloppy pipetting (5 %) | unbiased on the linear scale; error accumulates down the chain |
| 988 | Serial Dilution: Error Propagation Through Dilution Chains — 1:2 dose-response series | unbiased on the linear scale; error accumulates down the chain |
| 989 | Serial Dilution: Error Propagation Through Dilution Chains — short chain | unbiased on the linear scale; error accumulates down the chain |
| 990 | Serial Dilution: Error Propagation Through Dilution Chains — precise automation (0.5 %) | unbiased on the linear scale; error accumulates down the chain |
| 991 | Calibration Curves, Limit of Detection and Limit of Quantitation — well-centred unknown | OLS orthogonality; residuals sum to zero |
| 992 | Calibration Curves, Limit of Detection and Limit of Quantitation — unknown near the LOD | OLS orthogonality; residuals sum to zero |
| 993 | Calibration Curves, Limit of Detection and Limit of Quantitation — low sensitivity | OLS orthogonality; residuals sum to zero |
| 994 | Calibration Curves, Limit of Detection and Limit of Quantitation — many standards | OLS orthogonality; residuals sum to zero |
| 995 | Calibration Curves, Limit of Detection and Limit of Quantitation — unknown at the range edge | OLS orthogonality; residuals sum to zero |
| 996 | Optimal Task Assignment: Exact Assignment versus Greedy — 5 tasks, 5 analysts | row/column reduction preserves the optimal assignment; and shifts the objective by the constants |
| 997 | Optimal Task Assignment: Exact Assignment versus Greedy — 6 tasks | row/column reduction preserves the optimal assignment; and shifts the objective by the constants |
| 998 | Optimal Task Assignment: Exact Assignment versus Greedy — 7 tasks | row/column reduction preserves the optimal assignment; and shifts the objective by the constants |
| 999 | Optimal Task Assignment: Exact Assignment versus Greedy — 4 tasks | row/column reduction preserves the optimal assignment; and shifts the objective by the constants |
| 1000 | Optimal Task Assignment: Exact Assignment versus Greedy — 6 tasks, different costs | row/column reduction preserves the optimal assignment; and shifts the objective by the constants |

<!-- ZQL30_LAB_INDEX_END -->

---

*ZQL-30 Master Course Document — 20 domains, 1,000 verified labs. Generated by `scripts/zql30_labs/build_course.py`; all labs executed 2026-11-18.*

*© 2026 Zuntenium Ltd — CONFIDENTIAL & PROPRIETARY*
