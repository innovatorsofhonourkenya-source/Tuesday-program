# ZQL-39 — Chemicals, Materials and Advanced Sciences
## Quantum–Classical Chemistry, Materials Discovery, Molecular Simulation, Battery Materials and Scientific Workflows

> **Module:** ZQL-39 | **Level:** Advanced (prerequisites: ZQL-01 mathematics, ZQL-05 VQE/QAOA, ZQL-25 quantum chemistry & materials)
> **Built:** 2026-11-25 | **Executed examples in this document:** 72 (every output below is real and was produced when the course was built)
> **SDKs:** `quflow_chemistry` · `quflow_materials_discovery` · `quflow_molsim` · `quflow_battery` · `quflow_workflows` (NumPy only)
> **Companion workbook:** [`Docs/labs/ZQL-39-Chemicals-Materials-Advanced-Sciences.md`](../labs/ZQL-39-Chemicals-Materials-Advanced-Sciences.md) — 1,000 executed labs

---

## How to read this course

Each chapter follows the same pattern: **(1)** the scientific problem, **(2)** the theory with every formula needed to
implement it, **(3)** worked examples executed against the SDKs with their real output, **(4)** the failure modes and
guardrails, and **(5)** a pointer to the labs that build the same thing from scratch. Read with a terminal open:
every example is runnable from the repository root after

```bash
pip install numpy
python - <<'EOF'
import sys
sys.path[:0] = ["quflow-quantum-chemistry", "quflow-materials-discovery", "quflow-battery-materials",
                "quflow-molecular-simulation", "quflow-scientific-workflow"]
EOF
```

### Contents

| Part | Chapter | SDK | Labs (use cases) |
|---|---|---|---|
| 0 | Market, product boundaries, architecture, guardrails | all | — |
| 1 | Quantum chemistry: from molecules to qubits and back | `quflow_chemistry` | 1, 3, 14, 18 |
| 2 | Quantum algorithms, measurement and resources | `quflow_chemistry` | 1, 3, 6, 14, 19 |
| 3 | Materials discovery: data, stability, prediction, ranking, active learning | `quflow_materials_discovery` | 2, 4, 7–12, 16, 17, 20 |
| 4 | Molecular simulation: dynamics, statistics, reproducibility | `quflow_molsim` | 13 |
| 5 | Battery and energy materials | `quflow_battery` | 5 |
| 6 | Scientific workflows, provenance and reproducibility | `quflow_workflows` | 15, 20 |
| 7 | The 20 use cases, capstone, commercial packaging and roadmap | all | 1–20 |
| 8 | Battery and energy materials in depth: ontology, chemistries, electrodes, electrolytes, interfaces, transport, degradation, discovery, engines, SPMe, ML governance, quantum | `quflow_battery` | 5 (labs 211–230, 241–250), 16 (labs 781–790) |
| 9 | The molecular simulation platform: free energies, execution, storage, governance, validation, Studio | `quflow_molsim` | 13 |
| 10 | The scientific workflow control plane in depth: task types, composition, standards, experiments, scheduling, HPC, hybrid loops, observability, builder, AI assistant, collaboration, security | `quflow_workflows` | 15 (labs 741–750), 19 (labs 941–950), 20 (labs 991–1000) |

---

## 0.1 The market and the problem

Chemicals, materials and advanced-science R&D depends on computation that is **fragmented**: a researcher prepares a
geometry in one tool, runs an electronic-structure code in another, writes custom scripts to build Hamiltonians, uses a
quantum framework with different conventions, runs molecular dynamics elsewhere, fits machine-learning models in
notebooks and keeps provenance by hand. Each hand-off is a chance to mix units, conventions or versions, and each
result is hard to reproduce.

The established tools are strong and QuFlow does **not** try to replace them. Microsoft QDK/Chemistry, Qiskit Nature
and OpenFermion provide chemistry-to-qubit tooling; PySCF, Psi4, ORCA and others provide classical electronic
structure; OpenMM, GROMACS, LAMMPS and CP2K provide simulation engines; Materials Project, OQMD, AFLOW, NOMAD and
JARVIS provide data; PyBaMM provides battery cell models; Nextflow, CWL, Snakemake, Airflow and Dagster provide workflow
execution; RO-Crate provides research packaging. (Check each project's current documentation and licence before
integrating: capabilities and terms change.)

QuFlow's differentiation is therefore **workflow architecture, interoperability, reproducibility, scientific
validation and developer experience**, together with integration into the wider Zuntenium ecosystem. It is not a claim
to have invented these capabilities.

## 0.2 Five products, one ecosystem

| Product | Owns | Does **not** own |
|---|---|---|
| **1 Quantum Chemistry SDK** (`quflow_chemistry`) | molecules, integrals, SCF/MP2/FCI, active spaces, Hamiltonians, fermion→qubit mappings, VQE/ADAPT/QSE/QPE, measurement, resource estimation, chemistry benchmarking | materials ranking, MD, battery cells, generic orchestration |
| **2 Materials Discovery SDK** (`quflow_materials_discovery`) | compositions/structures, candidate generation, screening, hull stability, property prediction with uncertainty, ranking, active learning, experiment planning | electronic-structure engines, MD execution, battery-specific workflows |
| **3 Molecular Simulation SDK** (`quflow_molsim`) | MD orchestration, preparation, force-field compatibility, engine adapters, trajectory analysis, statistics, MD reproducibility | electronic structure, materials ranking |
| **4 Battery & Energy Materials SDK** (`quflow_battery`) | battery capacities/voltages, ion transport, interfaces, cell scenarios, cycling/EIS data, degradation | generic discovery engine, generic MD |
| **5 Scientific Workflow SDK** (`quflow_workflows`) | workflow specification, execution, artifacts, provenance, experiments, replay, packaging, cross-SDK adapters | the science inside any task |

The boundary is enforced in code: the workflow SDK calls the others through adapters; the battery SDK reuses the
discovery SDK's ranking; the materials SDK reaches quantum methods only through the chemistry SDK.

```python
import quflow_chemistry, quflow_materials_discovery, quflow_battery, quflow_molsim, quflow_workflows
for m in (quflow_chemistry, quflow_materials_discovery, quflow_molsim, quflow_battery, quflow_workflows):
    print(f"{m.__name__:28s} v{m.__version__}  — {m.__doc__.strip().splitlines()[0]}")
```

*Verified output (executed at build, 1.21s):*

```text
quflow_chemistry             v0.1.0  — QuFlow Quantum Chemistry SDK (``quflow_chemistry``) — Zuntenium Ltd | QuFlow.
quflow_materials_discovery   v0.1.0  — QuFlow Materials Discovery SDK (``quflow_materials_discovery``) — Zuntenium Ltd | QuFlow.
quflow_molsim                v0.1.0  — QuFlow Molecular Simulation SDK (``quflow_molsim``).
quflow_battery               v0.1.0  — QuFlow Battery and Energy Materials SDK (``quflow_battery``) — Zuntenium Ltd | QuFlow.
quflow_workflows             v0.1.0  — QuFlow Scientific Workflow SDK (``quflow_workflows``) — Zuntenium Ltd | QuFlow.
```

## 0.3 Architecture

```
            Studio (planned) · Python SDKs · CLI · REST (planned per product)
 ┌───────────────────────────────────────────────────────────────────────────────┐
 │ quflow_workflows: spec · validation · executor · artifacts · PROV · replay     │
 └───────────┬───────────────┬────────────────┬────────────────┬─────────────────┘
             │ adapters      │                │                │
   quflow_chemistry   quflow_materials_discovery  quflow_molsim   quflow_battery
   (integrals→SCF→H→  (ontology→screen→hull→     (prep→engine→    (capacity→transport→
    qubits→algorithms) ML→rank→BO→experiments)    analysis)        cell→data)
             │                │                    │                │
     local statevector   synthetic / user data  reference engine  illustrative SPM
     (Qiskit, PySCF…:    (MP/OQMD… planned,      (OpenMM adapter;  (PyBaMM planned)
      planned adapters)   licence-gated)          GROMACS planned)
```

Design rules shared by all five SDKs:

1. **NumPy-only core.** Optional engines are detected, never required, never claimed when absent.
2. **Explicit units and conventions** (hartree/bohr internally in chemistry; canonical units with originals preserved
   in materials).
3. **Validation before execution** (molecules, Hamiltonians, workflow graphs, simulation configs).
4. **Evidence labels on every number** (CALCULATED, EXACT-within-model, VARIATIONAL ESTIMATE, SAMPLED, PREDICTED,
   SIMULATED, ESTIMATE, SYNTHETIC, EXPERIMENTAL).
5. **Provenance by construction** (fingerprints, hashes, seeds, versions).

## 0.4 Non-negotiable scientific guardrails

| # | Guardrail | Where it is enforced |
|---|---|---|
| 1 | No quantum-advantage claims without reproducible comparative evidence | every quantum result is reported next to the exact classical answer |
| 2 | VQE ≠ exact ground state | `VQEResult.evidence_label` |
| 3 | Never hide active-space truncation | `ActiveSpace.to_dict()`, benchmark reports |
| 4 | Never silently change geometry, basis, units | `Molecule.validate()` reports only; `PropertyValue` keeps originals |
| 5 | Converged optimiser ≠ global optimum | `OptimizeResult.converged` semantics, multistart labs |
| 6 | Resource projections ≠ measured performance | `ResourceEstimate.label` |
| 7 | Thermodynamic stability ≠ synthesizability | `FeasibilityProfile` keeps them separate |
| 8 | Theoretical capacity ≠ measured capacity | `theoretical_capacity(...)["label"]` |
| 9 | Never discard failed experiments or calculations | `DiscoveryProject.failed()`, run records |
| 10 | Workflow completion ≠ scientific validation | validation gates in `Executor` |

```python
from quflow_chemistry import benchmark_molecule, rhf, MolecularHamiltonian, VQE
r = VQE().solve(MolecularHamiltonian.from_scf(rhf(benchmark_molecule("h2"))))
print("VQE label :", r.evidence_label)
print("exact ref :", round(r.exact_energy, 10), "| VQE:", round(r.energy, 10))
from quflow_battery import theoretical_capacity
print("capacity  :", theoretical_capacity("LiFePO4", 1)["label"])
from quflow_materials_discovery import feasibility, Composition
print("stability :", feasibility(Composition.parse("LiFePO4"), 0.0).synthesizability)
```

*Verified output (executed at build, 0.31s):*

```text
VQE label : VARIATIONAL ESTIMATE (exact statevector; upper bound to the exact energy of this Hamiltonian)
exact ref : -1.1372701748 | VQE: -1.1372701748
capacity  : THEORETICAL (complete utilisation of the stated reaction)
stability : unknown (requires experimental evidence or a validated synthesizability model)
```

## 0.5 Shared scientific data model

| Entity | Chemistry | Materials | Simulation | Battery | Workflow |
|---|---|---|---|---|---|
| System | `Molecule` (bohr, charge, multiplicity, source) | `Composition`, `Structure`, `Material` | `MolecularSystem` | `ElectrodeMaterial` | artifact |
| Method/config | `SCFResult.thresholds`, `ActiveSpace` | `PredictionService.model_card()` | `MDConfig` | `CellParams` | `TaskSpec` |
| Result | `SCFResult`, `VQEResult`, `ExactResult` | `PropertyValue`, `RankingResult` | `SimulationResult` | `DischargeResult`, `DiffusionResult` | `TaskRun` |
| Provenance | `ProvenanceRecord` | audit chain | manifest | labels | PROV graph, RO-Crate |

---
## Part 1 — Quantum Chemistry: From Molecules to Qubits and Back

### 1.1 The electronic-structure problem

Within the **Born–Oppenheimer approximation** the nuclei are fixed and the electrons obey

$$\hat H_{el}=-\sum_i\tfrac12\nabla_i^2-\sum_{i,A}\frac{Z_A}{r_{iA}}+\sum_{i<j}\frac1{r_{ij}},\qquad
E_{tot}(\mathbf R)=E_{el}(\mathbf R)+V_{nn}(\mathbf R),\quad V_{nn}=\sum_{A<B}\frac{Z_AZ_B}{R_{AB}}$$

in atomic units (energies in hartree $E_h$, lengths in bohr $a_0$). The approximation fails when electronic states
cross or nuclear motion couples strongly to electrons (conical intersections, light-atom tunnelling); the SDK documents
that every workflow is Born–Oppenheimer and does not hide it.

**Units used throughout:** 1 $a_0$ = 0.529177210903 Å; 1 $E_h$ = 27.211386 eV = 627.5095 kcal/mol = 2625.4996 kJ/mol =
219474.63 cm⁻¹. Chemical accuracy ≈ 1 kcal/mol ≈ 1.6 m$E_h$.

### 1.2 Molecular systems and validation

A `Molecule` stores symbols, coordinates **in bohr**, charge, multiplicity and the geometry source. Electron count
$N=\sum Z_A-q$; with $N_\alpha=(N+2S)/2$, $N_\beta=(N-2S)/2$, a multiplicity $2S+1$ is possible only if $N-2S$ is even
and $2S\le N$. Validation reports errors (duplicates, unphysical distances, impossible spin) and warnings (short contacts,
fragments, illustrative geometries). It never moves an atom.

```python
from quflow_chemistry import Molecule, benchmark_molecule, convert_energy
m = benchmark_molecule("h2o")
print(m.summary())
print(m.to_xyz().strip())
print("O–H =", round(m.distance(0, 1), 4), "Å; H–O–H =", round(m.angle(1, 0, 2), 2), "deg")
bad = Molecule.from_atoms([("H", (0, 0, 0)), ("H", (0, 0, 0.2))], "angstrom", multiplicity=2)
print(bad.validate(raise_on_error=False))
print("V_nn(H2O) =", round(m.nuclear_repulsion(), 6), "Eh =", round(convert_energy(m.nuclear_repulsion(), "hartree", "eV"), 3), "eV")
```

*Verified output (executed at build, 0.00s):*

```text
{'formula': 'H2O', 'n_atoms': 3, 'charge': 0, 'multiplicity': 1, 'n_electrons': 10, 'n_alpha': 5, 'n_beta': 5, 'nuclear_repulsion_hartree': 9.1949648542, 'geometry_source': 'literature_reference', 'fingerprint': '4b24df34a7179160'}
3
H2O
O      0.00000000     0.00000000     0.00000000
H      0.75695033     0.00000000     0.58588228
H     -0.75695033     0.00000000     0.58588228
O–H = 0.9572 Å; H–O–H = 104.52 deg
{'errors': ['multiplicity 2 impossible with 2 electrons (parity mismatch)', 'atoms 0-1 only 0.200 Å apart (unphysical)'], 'warnings': []}
V_nn(H2O) = 9.194965 Eh = 250.208 eV
```

The doublet H₂ above is rejected twice over: the atoms are 0.2 Å apart and two electrons cannot form a doublet.

### 1.3 Gaussian basis sets

Molecular orbitals are expanded in atom-centred **contracted Cartesian Gaussians**

$$\chi_\mu(\mathbf r)=\sum_k c_k\,N_k\,x_A^{l}y_A^{m}z_A^{n}e^{-\alpha_k r_A^2},\qquad
N=\left(\frac{2\alpha}{\pi}\right)^{3/4}\frac{(4\alpha)^{L/2}}{\sqrt{(2l-1)!!(2m-1)!!(2n-1)!!}}.$$

STO-3G fits each Slater orbital with three Gaussians whose exponents are a universal set scaled by $\zeta^2$
(e.g. O: $\zeta_{1s}=7.66$, $\zeta_{2sp}=2.25$). Gaussians are used because of the **Gaussian product theorem**:
$e^{-\alpha r_A^2}e^{-\beta r_B^2}=e^{-\mu R_{AB}^2}e^{-p r_P^2}$ with $p=\alpha+\beta$, $\mu=\alpha\beta/p$,
$\mathbf P=(\alpha\mathbf A+\beta\mathbf B)/p$. Every integral becomes an integral over one Gaussian.

```python
from quflow_chemistry import compute_integrals
ints = compute_integrals(benchmark_molecule("h2o"))
print("basis functions:", ints.basis.labels)
for sh in ints.basis.shells[:3]:
    print(f"{sh.label:10s} l={sh.l} exponents={[round(e, 5) for e in sh.exps]} coefficients={[round(c, 5) for c in sh.coefs]}")
```

*Verified output (executed at build, 1.22s):*

```text
basis functions: ['O0:1s', 'O0:2s', 'O0:2px', 'O0:2py', 'O0:2pz', 'H1:1s', 'H2:1s']
O0:1s      l=0 exponents=[np.float64(130.70932), np.float64(23.80887), np.float64(6.44361)] coefficients=[np.float64(0.15433), np.float64(0.53533), np.float64(0.44463)]
O0:2s      l=0 exponents=[np.float64(5.03315), np.float64(1.1696), np.float64(0.38039)] coefficients=[np.float64(-0.09997), np.float64(0.39951), np.float64(0.70012)]
O0:2p      l=1 exponents=[np.float64(5.03315), np.float64(1.1696), np.float64(0.38039)] coefficients=[np.float64(0.15592), np.float64(0.60768), np.float64(0.39196)]
```

### 1.4 Molecular integrals (McMurchie–Davidson)

The SDK computes all integrals from scratch with the **McMurchie–Davidson** scheme. A product of two 1-D Cartesian
Gaussians is expanded in Hermite Gaussians $\Lambda_t$ with coefficients from the recursion

$$E_0^{00}=e^{-\mu X_{AB}^2},\quad E_t^{i+1,j}=\frac1{2p}E_{t-1}^{ij}+X_{PA}E_t^{ij}+(t+1)E_{t+1}^{ij},\quad
E_t^{i,j+1}=\frac1{2p}E_{t-1}^{ij}+X_{PB}E_t^{ij}+(t+1)E_{t+1}^{ij}.$$

- **Overlap:** $S_{ab}=E_0^{ij}E_0^{kl}E_0^{mn}(\pi/p)^{3/2}$.
- **Kinetic:** $T_{ab}=\beta(2L_b+3)S_{ab}-2\beta^2\sum_dS_{a,b+2_d}-\tfrac12\sum_dl_d(l_d-1)S_{a,b-2_d}$.
- **Nuclear attraction:** $V_{ab}=-\sum_CZ_C\frac{2\pi}{p}\sum_{tuv}E_tE_uE_vR_{tuv}(p,\mathbf R_{PC})$.
- **Electron repulsion:** $(ab|cd)=\frac{2\pi^{5/2}}{pq\sqrt{p+q}}\sum_{tuv}E^{ab}_{tuv}\sum_{\tau\nu\phi}(-1)^{\tau+\nu+\phi}E^{cd}_{\tau\nu\phi}R_{t+\tau,u+\nu,v+\phi}(\alpha,\mathbf R_{PQ})$, $\alpha=pq/(p+q)$.

The Hermite Coulomb integrals come from the **Boys function** $F_n(T)=\int_0^1t^{2n}e^{-Tt^2}dt$ through
$R^n_{000}=(-2p)^nF_n(pR^2)$, $R^n_{t+1,u,v}=tR^{n+1}_{t-1,u,v}+X R^{n+1}_{tuv}$ (and likewise for $u,v$).

The integrals obey exact symmetries that the SDK checks: $S,T,V$ symmetric, $S$ positive definite with unit diagonal,
and 8-fold ERI symmetry $(ab|cd)=(ba|cd)=(ab|dc)=(cd|ab)=\dots$.

```python
import numpy as np
from quflow_chemistry import REFERENCE_VALUES
cw = compute_integrals(benchmark_molecule("h2o_crawford"))
print("checks:", cw.check())
print("S[0,1] =", round(cw.S[0, 1], 10), " T[0,0] =", round(cw.T[0, 0], 8), " (00|00) =", round(cw.eri[0, 0, 0, 0], 8))
print("V_nn =", round(cw.e_nuc, 12), "reference", REFERENCE_VALUES["h2o_crawford/nuclear_repulsion"][0])
from quflow_chemistry.integrals import boys
import math
print("Boys F0(2.0) =", boys(0, 2.0)[0], "closed form", 0.5 * math.sqrt(math.pi / 2.0) * math.erf(math.sqrt(2.0)))
```

*Verified output (executed at build, 1.33s):*

```text
checks: {'S_symmetric': True, 'S_positive_definite': True, 'S_unit_diagonal': True, 'T_symmetric': True, 'V_symmetric': True, 'ERI_8fold': True}
S[0,1] = 0.2367039666  T[0,0] = 29.00320407  (00|00) = 4.78506575
V_nn = 8.002367061811 reference 8.00236706181045
Boys F0(2.0) = 0.5981440066613039 closed form 0.5981440066613041
```

### 1.5 Hartree–Fock theory

Restricting the wavefunction to one Slater determinant and minimising the energy gives the **Roothaan–Hall** equations
$\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ with

$$F_{\mu\nu}=H^{core}_{\mu\nu}+\sum_{\lambda\sigma}D_{\lambda\sigma}\left[(\mu\nu|\lambda\sigma)-\tfrac12(\mu\lambda|\nu\sigma)\right],\quad
D=2C_{occ}C_{occ}^T,\quad E_{el}=\tfrac12\sum_{\mu\nu}D_{\mu\nu}(H^{core}_{\mu\nu}+F_{\mu\nu}).$$

**Algorithm (RHF):** (1) orthogonalise $X=S^{-1/2}$, refusing near-singular $S$; (2) core-Hamiltonian guess; (3) build
$F$; (4) **DIIS** extrapolation using the error vector $e=FDS-SDF$ (zero at convergence), solving
$\min\|\sum c_ie_i\|$ subject to $\sum c_i=1$; (5) diagonalise $X^TFX$; (6) repeat until $|\Delta E|<10^{-10}$,
$\mathrm{rms}(\Delta D)<10^{-8}$ **and** $\max|FDS-SDF|<10^{-7}$. `converged=True` means all three tests passed.

**UHF** uses separate α/β densities, $F^\alpha=H+J[D^\alpha+D^\beta]-K[D^\alpha]$, and reports spin contamination
$\langle S^2\rangle=S_z(S_z+1)+N_\beta-\sum_{ij}|\langle i^\alpha|j^\beta\rangle|^2$.

```python
from quflow_chemistry import rhf, uhf, mp2
s = rhf(benchmark_molecule("h2o_crawford"))
print(s.summary())
print("deviation from published RHF:", f"{s.energy - REFERENCE_VALUES['h2o_crawford/sto-3g/rhf_total'][0]:.2e}", "Eh")
print("HOMO/LUMO:", {k: round(v, 5) for k, v in s.homo_lumo().items()})
print("dipole:", s.dipole())
print("Mulliken charges:", np.round(s.mulliken_charges(), 4))
for h in s.history[:4]:
    print({k: (round(v, 10) if isinstance(v, float) else v) for k, v in h.items()})
```

*Verified output (executed at build, 0.01s):*

```text
{'method': 'RHF', 'basis': 'sto-3g', 'energy_hartree': np.float64(-74.9420796902), 'e_electronic': np.float64(-82.944446752), 'e_nuclear': 8.0023670618, 'converged': True, 'iterations': 9, 's_squared': None, 'n_basis': 7, 'warnings': []}
deviation from published RHF: 2.38e-07 Eh
HOMO/LUMO: {'homo_index': 4, 'homo_hartree': -0.38759, 'lumo_hartree': 0.47762, 'gap_eV': 23.54344}
dipole: {'vector_au': [0.0, 0.6035208514, 0.0], 'total_au': 0.6035208514197181, 'total_debye': 1.5339969954780255, 'origin_independent': True, 'method': 'RHF', 'basis': 'sto-3g'}
Mulliken charges: [-0.2531  0.1266  0.1266]
{'iteration': 1, 'energy': np.float64(-73.2857958909), 'delta_e': np.float64(-81.2881629527), 'rms_d': 0.5219065963, 'max_commutator': 0.4558220523}
{'iteration': 2, 'energy': np.float64(-74.8281250376), 'delta_e': np.float64(-1.5423291467), 'rms_d': 0.1151874199, 'max_commutator': 0.2055628911}
{'iteration': 3, 'energy': np.float64(-74.9387211041), 'delta_e': np.float64(-0.1105960665), 'rms_d': 0.0266113379, 'max_commutator': 0.0311862887}
{'iteration': 4, 'energy': np.float64(-74.9418504627), 'delta_e': np.float64(-0.0031293586), 'rms_d': 0.0055002219, 'max_commutator': 0.0080332837}
```

The agreement with the published STO-3G reference (T. D. Crawford's programming projects) to ~10⁻⁷ $E_h$, plus the
matching dipole, validates the whole integral + SCF chain.

```python
far = benchmark_molecule("h2", r=2.5)
r, u = rhf(far), uhf(far, break_symmetry=True)
print(f"H2 at 2.5 Å: RHF={r.energy:.6f}  UHF={u.energy:.6f}  <S^2>={u.s_squared:.4f}")
print("UHF warnings:", u.warnings)
```

*Verified output (executed at build, 0.16s):*

```text
H2 at 2.5 Å: RHF=-0.702944  UHF=-0.933867  <S^2>=0.9908
UHF warnings: ['spin contamination: <S^2>=0.9908 vs exact 0.0000']
```

### 1.6 Electron correlation: MP2 and full CI

Correlation energy $E_c=E_{exact}-E_{HF}$ (within a basis). **MP2** (closed shell):

$$E^{(2)}=\sum_{ijab}\frac{(ia|jb)\left[2(ia|jb)-(ib|ja)\right]}{\varepsilon_i+\varepsilon_j-\varepsilon_a-\varepsilon_b}.$$

**Full CI** diagonalises $\hat H$ in all determinants with the right $(N_\alpha,N_\beta)$: exact in the basis, with
dimension $\binom{n}{N_\alpha}\binom{n}{N_\beta}$. Dynamic correlation (short-range) is captured well by MP2/CC; static
correlation (near-degenerate configurations, stretched bonds, many transition-metal systems) needs multireference
methods, active spaces or FCI.

```python
from quflow_chemistry import MolecularHamiltonian, fci
m2 = mp2(s)
print(m2.summary(), "reference corr:", REFERENCE_VALUES["h2o_crawford/sto-3g/mp2_correlation"][0])
H_full = MolecularHamiltonian.from_scf(s)
ex = fci(H_full, 3)
print(f"FCI E0 = {ex.ground_energy:.8f} Eh  (E_c = {ex.ground_energy - s.energy:.6f}); MP2 recovers {100 * m2.e_corr / (ex.ground_energy - s.energy):.1f}% of it")
print("sector dimension:", len(ex.basis_states))
```

*Verified output (executed at build, 1.17s):*

```text
{'method': 'RHF-MP2', 'reference_hartree': np.float64(-74.9420796902), 'correlation_hartree': -0.0491496417, 'total_hartree': np.float64(-74.9912293319), 'frozen_core_orbitals': 0} reference corr: -0.04914963612
FCI E0 = -75.01297997 Eh  (E_c = -0.070900); MP2 recovers 69.3% of it
sector dimension: 441
```

### 1.7 Second quantisation and the molecular Hamiltonian

$$\hat H=E_{core}+\sum_{pq,\sigma}h_{pq}a^\dagger_{p\sigma}a_{q\sigma}+\tfrac12\sum_{pqrs,\sigma\tau}(pq|rs)\,a^\dagger_{p\sigma}a^\dagger_{r\tau}a_{s\tau}a_{q\sigma}$$

with MO integrals $h_{pq}=\sum C_{\mu p}H_{\mu\nu}C_{\nu q}$, $(pq|rs)=\sum C_{\mu p}C_{\nu q}(\mu\nu|\lambda\sigma)C_{\lambda r}C_{\sigma s}$
(an $O(n^5)$ transformation). **Conventions:** chemists' notation; spin-orbital index of spatial orbital $p$ is $p$ (α)
and $p+n$ (β) — *blocked ordering*. Operators obey $\{a_p,a_q^\dagger\}=\delta_{pq}$, $\{a_p,a_q\}=0$.

```python
from quflow_chemistry import FermionOperator
from quflow_chemistry.operators import anticommutator
a1, a1d, a2d = FermionOperator.ladder(1, False), FermionOperator.ladder(1, True), FermionOperator.ladder(2, True)
print("{a1, a1†} =", anticommutator(a1, a1d), "| {a1, a2†} =", anticommutator(a1, a2d).terms)
print("normal order of a1 a1† :", (a1 * a1d).normal_ordered())
H2 = MolecularHamiltonian.from_scf(rhf(benchmark_molecule("h2")))
f = H2.fermion_operator()
print("H2 terms:", len(f), "| Hermitian:", f.is_hermitian(), "| number conserving:", f.conserves_particle_number())
print("validation:", H2.validate())
```

*Verified output (executed at build, 0.02s):*

```text
{a1, a1†} = +1 [] | {a1, a2†} = {}
normal order of a1 a1† : -1 [1^ 1] +1 []
H2 terms: 29 | Hermitian: True | number conserving: True
validation: {'h1_symmetric': True, 'h2_8fold_symmetric': True, 'electron_count_valid': True, 'finite': True, 'reference_energy_reproduced': True, 'reference_energy_deviation_hartree': 4.440892098500626e-16, 'valid': True}
```

`validate()` re-computes $\langle HF|\hat H|HF\rangle$ from the integrals and requires it to equal the SCF energy: a
strong end-to-end check of conventions.

### 1.8 Active spaces

Freezing doubly occupied core orbitals $c$ and keeping an active set gives

$$E_{core}=V_{nn}+\sum_c\left(2h_{cc}+\sum_{c'}[2(cc|c'c')-(cc'|c'c)]\right),\qquad
h^{eff}_{pq}=h_{pq}+\sum_c\left[2(pq|cc)-(pc|cq)\right].$$

CAS(n,m) costs $2m$ qubits. The choice must be recorded with its rationale and compared with alternatives, because an
inappropriate active space can silently remove the correlation that matters.

```python
from quflow_chemistry import select_active_space
sl = rhf(benchmark_molecule("lih"))
full_e = fci(MolecularHamiltonian.from_scf(sl), 1).ground_energy
for ne, no in ((2, 2), (2, 3), (2, 4), (2, 5)):
    A = select_active_space(sl, ne, no)
    e = fci(MolecularHamiltonian.from_scf(sl, A), 1).ground_energy
    print(f"{A.label():12s} frozen={A.frozen} qubits={2 * no:2d}  E={e:.6f}  truncation error={1000 * (e - full_e):6.3f} mEh")
print(A.to_dict()["rationale"])
```

*Verified output (executed at build, 1.50s):*

```text
CAS(2e,2o)   frozen=[0] qubits= 4  E=-7.862289  truncation error=20.115 mEh
CAS(2e,3o)   frozen=[0] qubits= 6  E=-7.863081  truncation error=19.323 mEh
CAS(2e,4o)   frozen=[0] qubits= 8  E=-7.863845  truncation error=18.559 mEh
CAS(2e,5o)   frozen=[0] qubits=10  E=-7.882176  truncation error= 0.227 mEh
CAS(2,5) centred on the Fermi level (HOMO/LUMO region)
```

### 1.9 Fermion-to-qubit mappings

A linear binary encoding stores $q=\beta n\pmod 2$. Then

$$a_j^\dagger=X_{U(j)}\,Z_{P(j)}\,\tfrac12\left(1+Z_{F(j)}\right),$$

where $U(j)$ = column $j$ of $\beta$ (qubits flipped when $n_j$ flips), $P(j)$ the qubits encoding $\sum_{i<j}n_i$
(rows of $\beta^{-1}$) and $F(j)$ those encoding $n_j$. **Jordan–Wigner** $\beta=I$ (weight-$O(n)$ strings);
**parity** $\beta$ = lower-triangular ones; **Bravyi–Kitaev** $\beta$ = Fenwick tree ($O(\log n)$ weight). Pauli
strings are stored symplectically, $O(x,z)=\prod X^{x}Z^{z}$, with
$O(x_1,z_1)O(x_2,z_2)=(-1)^{|z_1\wedge x_2|}O(x_1\oplus x_2,z_1\oplus z_2)$.

**Tapering.** A qubit acted on only by $I/Z$ in every term carries a conserved parity; fix it to its eigenvalue in
the reference sector and delete it. With the parity mapping in blocked ordering this removes the $N_\alpha$ and total
parity qubits (the standard two-qubit reduction).

```python
from quflow_chemistry import compare_mappings, Encoding, taper_diagonal_qubits
for row in compare_mappings(H2):
    print(row)
Hp = H2.qubit_operator("parity")
t = taper_diagonal_qubits(Hp, Encoding("parity", 4).encode_occupation(H2.reference_occupation()))
print(t.summary())
for lab, c in t.operator.pauli_terms():
    print(f"  {c.real:+.8f}  {lab}")
```

*Verified output (executed at build, 0.03s):*

```text
{'mapping': 'jordan_wigner', 'n_qubits': 4, 'n_terms': 15, 'max_weight': 4, 'mean_weight': 2.133, 'one_norm': 1.88505048, 'largest_coeff': 0.22278593, 'hermitian': True, 'ground_energy': -1.1372701748, 'agrees_with_first': True, 'tapered_qubits': 4, 'tapered_terms': 15, 'removed': []}
{'mapping': 'parity', 'n_qubits': 4, 'n_terms': 15, 'max_weight': 4, 'mean_weight': 2.267, 'one_norm': 1.88505048, 'largest_coeff': 0.22278593, 'hermitian': True, 'ground_energy': -1.1372701748, 'agrees_with_first': True, 'tapered_qubits': 2, 'tapered_terms': 5, 'removed': [1, 3]}
{'mapping': 'bravyi_kitaev', 'n_qubits': 4, 'n_terms': 15, 'max_weight': 4, 'mean_weight': 2.267, 'one_norm': 1.88505048, 'largest_coeff': 0.22278593, 'hermitian': True, 'ground_energy': -1.1372701748, 'agrees_with_first': True, 'tapered_qubits': 2, 'tapered_terms': 5, 'removed': [1, 3]}
{'original_qubits': 4, 'tapered_qubits': 2, 'removed': [1, 3], 'sector_eigenvalues': {1: -1, 3: 1}, 'method': 'single-qubit Z2 symmetries (qubits acted on only by I/Z)', 'n_terms': 5}
  +0.39398368  Z0
  -0.39398368  Z1
  -0.33995362  I
  +0.18128881  X0 X1
  -0.01123659  Z0 Z1
```

The tapered H₂ Hamiltonian is a 2-qubit operator whose lowest eigenvalue is the FCI energy (lab 14.2 verifies this
for many molecules).

### 1.10 Cheminformatics essentials

For drug-like screening the SDK parses the SMILES organic subset into a molecular graph (implicit hydrogens from
normal valences; aromatic B/C contribute one π bond, pyrrole-type N none), computes Lipinski descriptors
(MW ≤ 500, HBD = ΣOH+NH ≤ 5, HBA = ΣN+O ≤ 10, logP ≤ 5 — logP is **not** computed and must be supplied) and hashed
path fingerprints with the Tanimoto coefficient $T=|A\cap B|/|A\cup B|$.

```python
from quflow_chemistry import molecular_descriptors
from quflow_chemistry.research import fingerprint, tanimoto
for smi in ("CC(=O)Oc1ccccc1C(=O)O", "Cn1cnc2c1c(=O)n(C)c(=O)n2C", "CC(C)Cc1ccc(cc1)C(C)C(=O)O"):
    d = molecular_descriptors(smi)
    print(d["formula"], d["molecular_weight"], "HBD", d["hbd"], "HBA", d["hba"], "rot", d["rotatable_bonds"], "Ro5", d["rule_of_five_pass"], "| logP:", d["logP_source"])
print("T(aspirin, salicylic acid) =", round(tanimoto(fingerprint("CC(=O)Oc1ccccc1C(=O)O"), fingerprint("O=C(O)c1ccccc1O")), 3))
```

*Verified output (executed at build, 0.01s):*

```text
C9H8O4 180.159 HBD 1 HBA 4 rot 3 Ro5 True | logP: not computed
C8H10N4O2 194.194 HBD 0 HBA 6 rot 0 Ro5 True | logP: not computed
C13H18O2 206.285 HBD 1 HBA 2 rot 4 Ro5 True | logP: not computed
T(aspirin, salicylic acid) = 0.432
```

---
## Part 2 — Quantum Algorithms, Measurement and Resources

### 2.1 Variational quantum eigensolver (VQE)

The variational principle guarantees $E(\boldsymbol\theta)=\langle\psi(\boldsymbol\theta)|\hat H|\psi(\boldsymbol\theta)\rangle\ge E_0$
for any normalised state of the right symmetry. VQE prepares $|\psi(\boldsymbol\theta)\rangle$ on a quantum device,
estimates $E(\boldsymbol\theta)$ by measurement and updates $\boldsymbol\theta$ classically.

**UCCSD.** $|\psi\rangle=e^{\hat T-\hat T^\dagger}|HF\rangle$ with $\hat T=\sum_{ia}t_i^aa_a^\dagger a_i+\sum_{ijab}t_{ij}^{ab}a_a^\dagger a_b^\dagger a_ja_i$.
On hardware it is Trotterised: $\prod_k e^{\theta_k(\tau_k-\tau_k^\dagger)}$. Each mapped generator is a sum of
mutually commuting Pauli strings $iG=\sum_k ig_kP_k$, so $e^{i\theta g P}=\cos(\theta g)+i\sin(\theta g)P$ is exact.
A Pauli rotation of weight $w$ costs $2(w-1)$ CNOTs with a CNOT ladder.

**Hardware-efficient ansatz (HEA).** Layers of $R_y$ rotations and CNOT ladders. Shallow, but it does not conserve
particle number and can suffer barren plateaus; the parameter-shift rule $\partial_\theta E=\frac12[E(\theta+\frac\pi2)-E(\theta-\frac\pi2)]$
is exact for its gates.

```python
from quflow_chemistry import VQE
lih = rhf(benchmark_molecule("lih"))
H = MolecularHamiltonian.from_scf(lih, select_active_space(lih, 2, 3))
for ans, opt in (("UCCSD", "bfgs"), ("UCCSD", "spsa"), ("HEA", "bfgs")):
    r = VQE(ans, opt, max_iter=150, seed=5).solve(H)
    print(f"{ans:6s} {opt:6s} E={r.energy:.8f} exact={r.exact_energy:.8f} error={r.energy - r.exact_energy:.2e} "
          f"evals={r.n_evaluations} converged={r.optimizer_converged}")
print(r.resources)
print(r.validation)
```

*Verified output (executed at build, 6.26s):*

```text
UCCSD  bfgs   E=-7.86308085 exact=-7.86308085 error=1.31e-13 evals=119 converged=True
UCCSD  spsa   E=-7.86305808 exact=-7.86308085 error=2.28e-05 evals=451 converged=False
HEA    bfgs   E=-7.86202696 exact=-7.86308085 error=1.05e-03 evals=55 converged=True
{'n_qubits': 6, 'n_parameters': 18, 'pauli_rotations': 18, 'cnot_estimate': 10, 'depth_upper_bound': 13, 'hamiltonian_terms': 62, 'qwc_groups': 21, 'shots_upper_bound_for_1mEh': 3722944, 'energy_evaluations': 55}
{'variational_bound_respected': True, 'within_chemical_accuracy': True, 'converged_is_not_global_optimum_proof': True, 'below_reference': np.False_}
```

Every VQE result carries the exact energy of the same Hamiltonian when it is tractable, the evaluation count and an
explicit label; `optimizer_converged` means a stopping test passed, never that the global minimum was found.

### 2.2 ADAPT-VQE

ADAPT grows the ansatz one operator at a time from a pool $\{A_k\}$ (anti-Hermitian), choosing the largest energy
gradient at $\theta=0$: $\frac{\partial E}{\partial\theta_k}\big|_0=\langle\psi|[\hat H,A_k]|\psi\rangle=2\,\mathrm{Re}\langle\hat H\psi|A_k\psi\rangle$,
then re-optimising all parameters. It stops when the largest gradient falls below a threshold, which typically
produces much shorter circuits than full UCCSD.

```python
from quflow_chemistry import adapt_vqe
a = adapt_vqe(H, gradient_tol=1e-4)
print("operators chosen:", a.operators)
print("gradients:", [round(g, 5) for g in a.gradient_history])
print(f"E={a.energy:.10f} exact={a.exact_energy:.10f} converged={a.converged}")
```

*Verified output (executed at build, 0.39s):*

```text
operators chosen: ['(0, 3)->(2, 5)', '(0, 3)->(1, 4)', '(3,)->(4,)', '(0,)->(1,)']
gradients: [0.0469, 0.02309, 0.00326, 0.00297, 0.0]
E=-7.8630808474 exact=-7.8630808474 converged=True
```

### 2.3 Measurement: grouping and shot budgets

$\hat H=\sum_kc_kP_k$. Terms that **qubit-wise commute** (same Pauli or identity on every qubit) can be measured from
one circuit after single-qubit basis rotations ($H$ for X, $S^\dagger H$ for Y). For a group $g$ with $N_g$ shots the
estimator variance is $\mathrm{Var}_g/N_g$, so $\sigma_{\hat E}^2=\sum_g\mathrm{Var}_g/N_g$. A worst-case bound with
optimal per-term allocation is $N_{total}\le(\sum_k|c_k|/\epsilon)^2$. General commuting groups are fewer but need
entangling diagonalisation circuits.

```python
from quflow_chemistry import qwc_groups, estimate_energy_with_shots
from quflow_chemistry.algorithms import commuting_groups
Hq = H.qubit_operator()
v = VQE().solve(H)
print("terms:", len(Hq), "QWC groups:", len(qwc_groups(Hq)), "general commuting groups:", len(commuting_groups(Hq)))
for shots in (1000, 10000, 100000):
    e = estimate_energy_with_shots(Hq, v.state, shots, seed=1)
    print(f"{shots:6d} shots: E={e.energy:.5f} ± {e.standard_error:.5f}  (exact <H> {v.energy:.5f})")
print("shots for 1.6 mEh (worst-case bound):", f"{(Hq.one_norm() / 1.6e-3) ** 2:.3e}")
print(e.label)
```

*Verified output (executed at build, 0.57s):*

```text
terms: 62 QWC groups: 21 general commuting groups: 7
  1000 shots: E=-7.85951 ± 0.01014  (exact <H> -7.86308)
 10000 shots: E=-7.86037 ± 0.00407  (exact <H> -7.86308)
100000 shots: E=-7.86356 ± 0.00127  (exact <H> -7.86308)
shots for 1.6 mEh (worst-case bound): 1.454e+06
SAMPLED ESTIMATE (finite shots; statistical uncertainty only, no hardware noise)
```

The standard error falls as $1/\sqrt N$, which is why measurement cost dominates VQE on hardware.

### 2.4 Quantum subspace expansion (QSE) and excited states

Given a reference $|\psi\rangle$ and excitation operators $E_k$ (identity plus number-conserving singles), solve the
generalised eigenproblem in span$\{E_k|\psi\rangle\}$:
$H_{kl}=\langle\psi|E_k^\dagger\hat HE_l|\psi\rangle$, $S_{kl}=\langle\psi|E_k^\dagger E_l|\psi\rangle$,
$\mathbf H\mathbf c=E\mathbf S\mathbf c$, using canonical orthogonalisation (drop eigenvalues of $S$ below a threshold)
to handle linear dependence. Only extra measurements are needed — no deeper circuits.

```python
from quflow_chemistry import quantum_subspace_expansion
H2h = MolecularHamiltonian.from_scf(rhf(benchmark_molecule("h2")))
v2 = VQE().solve(H2h)
q = quantum_subspace_expansion(H2h, v2.state)
print("QSE energies:", np.round(q.energies, 8))
print("exact sector:", np.round(q.exact_energies[:len(q.energies)], 8))
print("operators:", q.n_operators, "retained dimension:", q.retained_dimension)
```

*Verified output (executed at build, 0.06s):*

```text
QSE energies: [-1.13727017 -0.53247901 -0.1699014 ]
exact sector: [-1.13727017 -0.53247901 -0.1699014 ]
operators: 5 retained dimension: 3
```

### 2.5 Quantum phase estimation (QPE)

With $U=e^{-i\hat Ht}$ and eigenstates $\hat H|\psi_k\rangle=E_k|\psi_k\rangle$, textbook QPE with $m$ ancillas
returns outcome $y$ with probability

$$P(y)=\sum_k|\langle\phi|\psi_k\rangle|^2\left|\frac1{2^m}\sum_{x=0}^{2^m-1}e^{2\pi ix(\theta_k-y/2^m)}\right|^2,\qquad\theta_k=-\frac{E_kt}{2\pi}\bmod1.$$

The SDK computes this distribution from the exact spectrum and samples it: an **ideal algorithmic simulation**. Success
depends on the initial-state overlap $|\langle\phi|\psi_0\rangle|^2$, which collapses for strongly correlated states.
Choosing $t=\pi/\lambda$ ($\lambda$ = Pauli one-norm) keeps all phases in $(-\tfrac12,\tfrac12]$.

```python
from quflow_chemistry import phase_estimation
for r_ in (0.74, 2.0):
    Hr = MolecularHamiltonian.from_scf(rhf(benchmark_molecule("h2", r=r_)))
    p = phase_estimation(Hr, n_ancilla=9, shots=2000, seed=0)
    print(f"r={r_} Å: estimate {p.estimated_energy:.5f} (exact {p.exact_ground_energy:.5f}, resolution {p.resolution_hartree:.4f}) "
          f"overlap {p.ground_state_overlap:.3f} P(best bin) {p.probability_of_best:.3f}")
print(p.label)
```

*Verified output (executed at build, 0.12s):*

```text
r=0.74 Å: estimate -1.13935 (exact -1.13728, resolution 0.0078) overlap 0.987 P(best bin) 0.777
r=2.0 Å: estimate -0.95123 (exact -0.94864, resolution 0.0062) overlap 0.712 P(best bin) 0.388
IDEAL ALGORITHMIC SIMULATION (exact e^{-iHt}, noiseless) — not noisy simulation, not hardware, and not a fault-tolerant resource estimate
```

### 2.6 Fault-tolerant resource estimation

For qubitisation-based QPE on a Pauli LCU, the number of walk steps is $\approx\pi\lambda/(2\epsilon)$. The SDK assumes
≈ $4L$ T gates per SELECT (unary iteration over $L$ terms) plus $4b\log_2L$ for PREPARE with $b$-bit coefficients, and
chooses the smallest odd surface-code distance $d$ with
$N_{log}\cdot(T\cdot d)\cdot0.1\,(p/p_{th})^{(d+1)/2}\le\epsilon_{budget}$; physical qubits ≈ $2d^2$ per logical qubit
plus magic-state factories. **All of these are planning estimates under stated assumptions.**

```python
from quflow_chemistry import ResourceEstimator
est = ResourceEstimator(physical_error=1e-3, cycle_time_s=1e-6).estimate(H, "qpe", precision=1.6e-3)
import json
print(json.dumps(est.to_dict(), indent=1, default=str)[:1500])
vq = ResourceEstimator().estimate(H, "vqe")
print("VQE:", vq.gate_estimates, vq.measurement)
```

*Verified output (executed at build, 0.03s):*

```text
{
 "algorithm": "QPE (qubitization, Pauli LCU)",
 "logical_qubits": 23,
 "gate_estimates": {
  "walk_steps": 1895,
  "t_per_step": 484,
  "t_count_total": 917180.0
 },
 "measurement": {
  "repetitions_for_success": "O(1/overlap^2) with the initial state"
 },
 "fault_tolerance": {
  "feasible": true,
  "code_distance": 19,
  "physical_qubits_data": 16606,
  "physical_qubits_factories": 7942,
  "physical_qubits_total": 24548,
  "logical_error_per_cycle": 1.0000000000000006e-11,
  "runtime_seconds": 17.42642,
  "runtime_human": "17.4 s"
 },
 "assumptions": {
  "molecule": "HLi",
  "basis": "sto-3g",
  "active_space": "CAS(2e,3o)",
  "encoding": "jordan_wigner",
  "pauli_terms_L": 61,
  "one_norm_lambda_hartree": 1.929493,
  "target_precision_hartree": 0.0016,
  "coefficient_bits": 10,
  "physical_error_rate": 0.001,
  "cycle_time_s": 1e-06,
  "error_budget": 0.01,
  "t_cost_model": "\u22484L T gates per SELECT (unary iteration) + 4\u00b7b\u00b7log2 L for PREPARE; order-of-magnitude",
  "state_preparation": "Hartree\u2013Fock state assumed; overlap must be checked",
  "data_loading": "Hamiltonian coefficients loaded by PREPARE (included)"
 },
 "methodology": "Walk steps \u2248 \u03c0 \u03bb / (2 \u03b5) (Babbush et al., PRX 8, 041015, 2018); surface-code distance from p_L \u2248 0.1 (p/p_th)^((d+1)/2)",
 "label": "ESTIMATE \u2014 resource projection from stated assumptions, not measured hardware performance"
}
VQE: {'pauli_rotations': 40, 'cnot_estimate': 280, 'depth_upper_bound': 480, 'n_parameters': 8} {'qwc_groups': 21, 'shots_per_energy_upper_bound': 1454275, 'energy_evaluations': 1700, 'total_shots_upper_bound': 2472267500.0}
```

### 2.7 Choosing an algorithm

```python
from quflow_chemistry import recommend_algorithm
for rec in recommend_algorithm(H, device_qubits=20, max_two_qubit_depth=40):
    print(rec)
```

*Verified output (executed at build, 0.00s):*

```text
{'method': 'exact diagonalisation (classical)', 'why': '6 qubits — classically exact reference is tractable; always compute it first', 'priority': 1}
{'method': 'ADAPT-VQE', 'why': 'UCCSD needs ≈280 CNOTs > depth budget 40; ADAPT builds a shorter problem-tailored circuit', 'fits_device': True, 'priority': 2}
{'method': 'HEA-VQE', 'why': 'shallow, hardware-native; does not conserve particle number and can hit barren plateaus — use only with symmetry checks', 'priority': 3}
```

The advisor always lists classical exact diagonalisation first when it is tractable: if a classical method solves the
problem exactly, a quantum algorithm can only be a research or benchmarking exercise there.

### 2.8 Backends

```python
from quflow_chemistry import backend_registry, QuantumBackend
for b in backend_registry():
    print(f"{b.name:20s} {b.provider:18s} {b.status:16s} verified={b.verified}")
job = QuantumBackend(device="local.shot_sampler").estimate_energy(Hq, v.state, shots=4000, seed=2)
print({k: job[k] for k in ("backend", "status", "energy", "standard_error", "shots", "noise_model")})
```

*Verified output (executed at build, 0.02s):*

```text
local.statevector    quflow             implemented      verified=True
local.shot_sampler   quflow             implemented      verified=True
local.ideal_qpe      quflow             implemented      verified=True
qiskit_aer           IBM Qiskit Aer     not_installed    verified=False
pennylane            Xanadu PennyLane   not_installed    verified=False
cirq                 Google Cirq        not_installed    verified=False
qsharp               Microsoft QDK      not_installed    verified=False
cudaq                NVIDIA CUDA-Q      not_installed    verified=False
braket               Amazon Braket      not_installed    verified=False
{'backend': 'local.shot_sampler', 'status': 'COMPLETED', 'energy': -7.857329685822502, 'standard_error': 0.006504726719094553, 'shots': 3987, 'noise_model': 'none (finite-shot statistics only)'}
```

Third-party providers appear as `not_installed` or `adapter_planned` and refuse execution: capabilities are verified
against an installed, tested adapter or not claimed at all.

### 2.9 The end-to-end benchmark report

```python
from quflow_chemistry import molecular_energy_workflow
rep = molecular_energy_workflow(benchmark_molecule("lih"), active_space=(2, 3), shots=8000, seed=4)
print(rep.to_markdown())
```

*Verified output (executed at build, 0.58s):*

```text
# Benchmark report — HLi / sto-3g

| Field | Value |
|---|---|
| basis | sto-3g |
| reference_method | RHF |
| mapping | jordan_wigner |
| algorithm | VQE-UCCSD |
| optimizer | bfgs |
| backend | local.shot_sampler |
| shots | 8000 |
| noise_model | none |
| active space | CAS(2e,3o) |

| Quantity | Value (hartree) |
|---|---|
| rhf_total | -7.8620269668 |
| mp2_total | -7.8748908199 |
| vqe_total | -7.8630808474 |
| exact_in_active_space | -7.8630808474 |
| vqe_sampled | -7.8679321317 |

| Error | Value (hartree) |
|---|---|
| vqe_minus_exact | 1.306e-13 |
| rhf_minus_exact | 1.054e-03 |
| sampled_standard_error | 4.605e-03 |

**Limitations**

- VQE energy is a variational estimate, not the exact ground-state energy
- exact reference is exact only within CAS(2e,3o) and the sto-3g basis
- no hardware noise modelled; ideal statevector plus 8000 shots
- small-molecule results do not demonstrate scalability to large molecules
- no claim of quantum advantage: the classical exact solution was computed here
```

---
## Part 3 — Materials Discovery: Data, Stability, Prediction, Ranking and Active Learning

### 3.1 The discovery lifecycle

Research objective → material requirements → candidate space → data retrieval → generation → screening (F0 rules)
→ prediction with uncertainty (F2) → stability and feasibility → multi-objective ranking → active learning → simulation
and experiment planning → validated evidence → model update. The SDK provides each step as an inspectable function
and records the evidence class of every number:

| Evidence class | Meaning |
|---|---|
| `EXPERIMENTAL` | a measurement with method and uncertainty |
| `FIRST_PRINCIPLES` | e.g. DFT, with functional and settings |
| `CLASSICAL_SIMULATION` | MD/MC output |
| `ML_PREDICTION` | model output with version, uncertainty and applicability-domain flag |
| `QUANTUM_COMPUTED` | result from a quantum algorithm with backend metadata |
| `DERIVED` · `USER_ESTIMATE` · `SYNTHETIC` | derived values, user guesses, teaching data |

> Package-name note: this product ships as `quflow_materials_discovery` because `quflow_materials` already exists in
> the repository (the earlier materials/battery package).

### 3.2 Compositions, oxidation states and units

A composition $\mathbf x=(x_1,\dots,x_n)$ satisfies $x_i\ge0$, $\sum x_i=1$. Charge neutrality with common oxidation
states $o_i$ requires $\sum_in_io_i=0$; a heuristic electronegativity check requires cations to be less
electronegative than anions. Units are canonicalised at creation and the original value and unit are kept.

```python
from quflow_materials_discovery import Composition, PropertyValue, Evidence, element
for f in ("LiFePO4", "Ca3(PO4)2", "Li0.5CoO2", "CsPbI3", "NaO3"):
    c = Composition.parse(f)
    print(f"{f:10s} reduced={c.reduced_formula:10s} M={c.weight:8.3f} system={c.chemical_system:10s} "
          f"balanced={c.is_charge_balanced()} solutions={c.oxidation_state_solutions(2)}")
p = PropertyValue("formation_energy", -215.0, "meV/atom", Evidence.FIRST_PRINCIPLES, "PBE (illustrative)", 25.0)
print(p.label(), "| original:", p.original_value, p.original_unit)
print("Fe:", element("Fe"))
```

*Verified output (executed at build, 0.00s):*

```text
LiFePO4    reduced=LiFePO4    M= 157.755 system=Fe-Li-O-P  balanced=True solutions=[{'Li': 1, 'Fe': 2, 'P': 5, 'O': -2}]
Ca3(PO4)2  reduced=Ca3P2O8    M= 310.174 system=Ca-O-P     balanced=True solutions=[{'Ca': 2, 'P': 5, 'O': -2}]
Li0.5CoO2  reduced=LiCo2O4    M=  94.401 system=Co-Li-O    balanced=False solutions=[]
CsPbI3     reduced=CsPbI3     M= 720.810 system=Cs-I-Pb    balanced=True solutions=[{'Cs': 1, 'Pb': 2, 'I': -1}]
NaO3       reduced=NaO3       M=  70.987 system=Na-O       balanced=False solutions=[]
formation_energy = -0.215 ± 0.025 eV/atom [FIRST_PRINCIPLES, PBE (illustrative)] | original: -215.0 meV/atom
Fe: Element(symbol='Fe', Z=26, mass=55.845, electronegativity=1.83, oxidation_states=(2, 3), metallic_radius=1.26, melting_point=1811, valence_electrons=8, crust_abundance_ppm=56300)
```

### 3.3 Structures

Lattice rows $\mathbf a,\mathbf b,\mathbf c$ (Å), species, fractional coordinates; density
$\rho=\frac{M}{N_AV}$ (g/cm³ with V in Å³ × 10⁻²⁴). Generated structures (substitutions, supercells) are flagged as
unrelaxed and unvalidated.

```python
from quflow_materials_discovery import rocksalt, perovskite, goldschmidt_tolerance
mgo = rocksalt(4.212, "Mg", "O")
print(mgo.composition.formula, "V =", round(mgo.volume, 3), "Å^3  density =", round(mgo.density, 4), "g/cm3", mgo.validate())
sto = perovskite(3.905, "Sr", "Ti", "O")
print(sto.composition.reduced_formula, "density", round(sto.density, 3), "| t(SrTiO3) =", round(goldschmidt_tolerance(1.44, 0.605, 1.40), 3), "(Shannon radii, illustrative)")
print(mgo.substitute("Mg", "Ni", 1).validate())
```

*Verified output (executed at build, 0.01s):*

```text
Mg4O4 V = 74.725 Å^3  density = 3.5825 g/cm3 {'errors': [], 'warnings': []}
SrTiO3 density 5.117 | t(SrTiO3) = 1.002 (Shannon radii, illustrative)
{'errors': [], 'warnings': ['generated structure: not synthesised, not relaxed, stability unknown']}
```

### 3.4 Candidate generation and rule screening

```python
from quflow_materials_discovery import CandidateSpace, enumerate_compositions, screen, substitutions
space = CandidateSpace(elements_allowed=["Li", "Na", "Fe", "Mn", "P", "O"], elements_required=["O", "P"], max_elements=3,
                       max_atoms_per_formula=8)
cands = enumerate_compositions(space)
print(len(cands), "charge-balanced candidates, e.g.", [c.formula for c in cands[:8]])
for r in screen([Composition.parse("PbTiO3"), Composition.parse("LiFePO4"), Composition.parse("NaO2")]):
    print(r.candidate, r.passed, r.reasons)
print([c.formula for c in substitutions(Composition.parse("LiFePO4"), "Fe", ["Mn", "Co"], (0.25, 0.5))])
```

*Verified output (executed at build, 0.07s):*

```text
29 charge-balanced candidates, e.g. ['P2O3', 'P2O5', 'FePO3', 'FePO4', 'FeP2O4', 'Fe3PO3', 'Fe4P2O', 'LiPO2']
TiPbO3 True ["contains regulated element(s) ['Pb'] (flag, not exclusion)"]
LiFePO4 True []
NaO2 False ['no charge-neutral common-oxidation-state assignment', 'cation more electronegative than anion in every assignment']
['LiMn0.25Fe0.75PO4', 'LiMn0.5Fe0.5PO4', 'LiFe0.75Co0.25PO4', 'LiFe0.5Co0.5PO4']
```

### 3.5 Phase stability and the convex hull

Formation energy $\Delta E_f=[E_{tot}-\sum_in_i\mu_i]/N$ (same method and reference convention for every phase). The
**lower convex hull** of $\Delta E_f(\mathbf x)$ defines the stable phases at 0 K; the energy above hull
$E_{hull}=\Delta E_f-E_{hull}(\mathbf x)$ and decomposition products follow from the simplex that contains $\mathbf x$.
The SDK enumerates simplices and solves $A\mathbf w=\mathbf x$, $\mathbf w\ge0$, minimising $\mathbf w\cdot\mathbf E$.

```python
from quflow_materials_discovery import Phase, PhaseDiagram, feasibility
phases = [Phase("Li2O", Composition.parse("Li2O"), -2.07), Phase("Li2O2", Composition.parse("Li2O2"), -1.65),
          Phase("LiO2", Composition.parse("LiO2"), -0.95), Phase("Li3O", Composition.parse("Li3O"), -1.2)]
pd = PhaseDiagram(phases, reference="ILLUSTRATIVE energies")
for row in pd.stability_table():
    print(row)
print(feasibility(Composition.parse("Li3O"), [r for r in pd.stability_table() if r["phase"] == "Li3O"][0]["e_above_hull_eV_atom"]))
```

*Verified output (executed at build, 0.04s):*

```text
{'phase': 'Li2O', 'formula': 'Li2O', 'formation_energy_eV_atom': -2.07, 'e_above_hull_eV_atom': 0.0, 'on_hull': True, 'decomposes_to': []}
{'phase': 'Li2O2', 'formula': 'LiO', 'formation_energy_eV_atom': -1.65, 'e_above_hull_eV_atom': 0.0, 'on_hull': True, 'decomposes_to': []}
{'phase': 'LiO2', 'formula': 'LiO2', 'formation_energy_eV_atom': -0.95, 'e_above_hull_eV_atom': 0.15, 'on_hull': False, 'decomposes_to': [('Li2O2', 0.6666666666666666), ('O', 0.3333333333333335)]}
{'phase': 'Li3O', 'formula': 'Li3O', 'formation_energy_eV_atom': -1.2, 'e_above_hull_eV_atom': 0.3525, 'on_hull': False, 'decomposes_to': [('Li2O', 0.75), ('Li', 0.24999999999999983)]}
{'phase': 'Li', 'formula': 'Li', 'formation_energy_eV_atom': 0.0, 'e_above_hull_eV_atom': 0.0, 'on_hull': True, 'decomposes_to': []}
{'phase': 'O', 'formula': 'O', 'formation_energy_eV_atom': 0.0, 'e_above_hull_eV_atom': 0.0, 'on_hull': True, 'decomposes_to': []}
FeasibilityProfile(candidate='Li3O', e_above_hull_eV_atom=0.3525, thermodynamic_class='above hull by 0.352 eV/atom (thermodynamically unfavourable at 0 K)', synthesizability='unknown (requires experimental evidence or a validated synthesizability model)', regulated_elements=[], scarce_elements=[], cost_usd_per_kg=None, notes=[])
```

Energy above hull is a 0 K thermodynamic statement relative to the phases you supplied. A metastable phase may be
synthesisable and a stable one may be kinetically inaccessible, so feasibility keeps these dimensions apart.

### 3.6 Property prediction and honest validation

Composition features (fraction-weighted mean, mean absolute deviation, min, max of elemental properties) feed four
model families: ridge ($\hat w=(X^TX+\alpha I')^{-1}X^Ty$), kNN, Gaussian process (RBF kernel, hyperparameters by log
marginal likelihood $-\tfrac12y^TK^{-1}y-\tfrac12\log|K|-\tfrac n2\log2\pi$) and random forest (bootstrap trees).

**Leakage.** Random splits put related compositions on both sides; *group* splits by chemical system measure
generalisation to new chemistry. **Calibration.** Coverage of $\mu\pm1.96\sigma$ should be ≈0.95; ensemble spread is
disagreement, not probability. **Applicability domain.** kNN distance to the training set with a quantile threshold.

```python
import numpy as np
from quflow_materials_discovery import (synthetic_dataset, featurize, random_split, group_split, metrics, coverage,
                                        GaussianProcess, RandomForest, RidgeRegression, ApplicabilityDomain,
                                        PredictionService)
d = synthetic_dataset(["Li", "Na", "K", "Mg", "Ca", "Al", "O", "S", "F", "Cl", "Fe", "Zn"], 160, seed=11)
X = np.array([featurize(c) for c in d["compositions"]]); y = d["y"]; g = np.array(d["groups"])
print(d["note"])
tr, te = random_split(len(y), 0.25, seed=11)
tr2, te2 = group_split(g, sorted(set(g))[::4])
for M in (RidgeRegression, GaussianProcess, RandomForest):
    m1, m2 = M().fit(X[tr], y[tr]), M().fit(X[tr2], y[tr2])
    mu, sd = m1.predict(X[te], return_std=True)
    print(f"{M.name:17s} random MAE={metrics(y[te], mu)['mae']:.4f}  group MAE={metrics(y[te2], m2.predict(X[te2]))['mae']:.4f}  coverage95={coverage(y[te], mu, sd):.2f}")
ad = ApplicabilityDomain(X[tr])
svc = PredictionService(GaussianProcess().fit(X[tr], y[tr]), "formation_energy", "eV/atom", "synthetic seed 11",
                        {"split": "random 75/25"}, ad)
for pv in svc.predict([Composition.parse("LiF"), Composition.parse("WO3")]):
    print(pv.label(), "in_domain =", pv.in_domain)
```

*Verified output (executed at build, 7.36s):*

```text
SYNTHETIC teaching data generated from a documented formula; not physical measurements
ridge             random MAE=0.0633  group MAE=0.0553  coverage95=0.93
gaussian_process  random MAE=0.0442  group MAE=0.0483  coverage95=0.93
random_forest     random MAE=0.1104  group MAE=0.1099  coverage95=1.00
formation_energy = -1.93 ± 0.0358 eV/atom [ML_PREDICTION, gaussian_process v0.1.0] in_domain = True
formation_energy = -0.9451 ± 0.501 eV/atom [ML_PREDICTION, gaussian_process v0.1.0] in_domain = False
```

### 3.7 Multi-objective ranking

Utilities $u_j$ are normalised to [0,1]; the weighted score is $s=\sum_jw_j\tilde u_j-\kappa\sum_jw_j\tilde\sigma_j$
(risk aversion κ). Lexicographic and Pareto (non-dominated sorting) modes are available; hard-constraint violators
rank after all feasible candidates but stay visible. The configuration hash makes each ranking reproducible.

```python
from quflow_materials_discovery import rank_candidates, Objective, Constraint, hypervolume_2d, pareto_mask
rows = [{"id": "A", "gap": 1.35, "gap_std": 0.05, "cost": 12, "stable": 0.00},
        {"id": "B", "gap": 1.50, "gap_std": 0.30, "cost": 4, "stable": 0.02},
        {"id": "C", "gap": 1.10, "gap_std": 0.05, "cost": 2, "stable": 0.15},
        {"id": "D", "gap": 1.40, "gap_std": 0.10, "cost": 30, "stable": 0.01}]
objs = [Objective("gap", "target", 1.34, 2.0), Objective("cost", "minimize")]
for kappa in (0.0, 2.0):
    r = rank_candidates(rows, objs, [Constraint("stable", upper=0.1)], risk_aversion=kappa)
    print(f"kappa={kappa}:", [(t["id"], t["score"], t["feasible"]) for t in r.table], r.configuration_sha256[:10])
print(r.table[0]["explanation"], r.table[0]["score_contributions"])
U = np.array([[-abs(x["gap"] - 1.34), -x["cost"]] for x in rows])
print("Pareto mask:", pareto_mask(U), "hypervolume:", round(hypervolume_2d(U, U.min(0) - 1), 3))
```

*Verified output (executed at build, 0.01s):*

```text
kappa=0.0: [('A', 0.881, True), ('B', 0.5414, True), ('D', 0.5217, True), ('C', 0.3333, False)] c6f532a001
kappa=2.0: [('A', 0.5911, True), ('D', -0.058, True), ('B', -1.1977, True), ('C', 0.0435, False)] 663b4d827d
strongest on gap (normalised 1.00); weakest on cost (0.64) {'gap': 0.6667, 'cost': 0.2143}
Pareto mask: [ True  True  True False] hypervolume: 34.01
```

### 3.8 Active learning and Bayesian optimisation

With a GP posterior $(\mu,\sigma)$: expected improvement $EI=(\mu-f^*)\Phi(z)+\sigma\phi(z)$,
probability of improvement $\Phi(z)$, UCB $\mu+\beta\sigma$, Thompson sampling (a posterior draw), uncertainty
sampling ($\sigma$), cost-aware $EI/c$ and constrained $EI\cdot P(\text{feasible})$. Batches use the kriging-believer
heuristic plus a diversity radius. Proposals are recommendations awaiting approval.

```python
from quflow_materials_discovery import bayesian_optimize, random_search, recommend_next, synthetic_property
pool = enumerate_compositions(CandidateSpace(elements_allowed=["Li", "Na", "Mg", "Al", "Zn", "O", "S", "F"],
                                             max_atoms_per_formula=7))
Xp = np.array([featurize(c) for c in pool])
f = lambda x: -abs(synthetic_property(pool[int(np.argmin(np.abs(Xp - x).sum(1)))], "band_gap") - 2.0)
bo = bayesian_optimize(f, Xp, n_initial=5, n_iter=12, seed=2)
rs = random_search(f, Xp, 17, seed=2)
print(f"{len(pool)} candidates | BO best {bo.best_so_far[-1]:.4f} | random best {rs[-1]:.4f} | true best {max(f(x) for x in Xp):.4f}")
recs = recommend_next(Xp, Xp[:6], np.array([f(x) for x in Xp[:6]]), "ei", batch_size=3, diversity_distance=1.0,
                      candidates=[c.reduced_formula for c in pool])
for r in recs:
    print(r.candidate, round(r.mean, 3), "±", round(r.std, 3), "|", r.reason, "|", r.status)
```

*Verified output (executed at build, 0.92s):*

```text
121 candidates | BO best -0.1833 | random best -0.2620 | true best -0.1833
MgS -0.862 ± 0.7 | largest expected improvement | PROPOSED — requires user approval
Al2S2O -1.153 ± 0.92 | largest expected improvement | PROPOSED — requires user approval
SO2 -0.844 ± 0.758 | largest expected improvement | PROPOSED — requires user approval
```

### 3.9 Multi-fidelity planning and experiments

```python
from quflow_materials_discovery import fidelity_plan, DiscoveryProject
for row in fidelity_plan(2000, budget=3000):
    print(row)
proj = DiscoveryProject("PV absorbers", "Eg 1.2–1.5 eV, no regulated elements")
e = proj.plan_experiment("NaSbS2 (hypothetical)", "synthesis + UV-vis")
proj.approve(e.experiment_id, "PI")
e.set_status("failed_synthesis", "secondary phase")
print(proj.summary())
```

*Verified output (executed at build, 0.00s):*

```text
{'level': 'F0', 'method': 'rules and empirical filters', 'candidates': 2000, 'relative_cost': 2.0, 'cumulative_cost': 2.0, 'within_budget': True}
{'level': 'F1', 'method': 'existing database evidence', 'candidates': 1000, 'relative_cost': 10.0, 'cumulative_cost': 12.0, 'within_budget': True}
{'level': 'F2', 'method': 'ML prediction', 'candidates': 400, 'relative_cost': 4.0, 'cumulative_cost': 16.0, 'within_budget': True}
{'level': 'F3', 'method': 'classical approximate simulation', 'candidates': 200, 'relative_cost': 200.0, 'cumulative_cost': 216.0, 'within_budget': True}
{'level': 'F4', 'method': 'DFT / first principles', 'candidates': 100, 'relative_cost': 10000.0, 'cumulative_cost': 10216.0, 'within_budget': False}
{'level': 'F5', 'method': 'specialist calculations or experiments', 'candidates': 40, 'relative_cost': 40000.0, 'cumulative_cost': 50216.0, 'within_budget': False}
{'project': 'PV absorbers', 'objective': 'Eg 1.2–1.5 eV, no regulated elements', 'experiments_by_status': {'failed_synthesis': 1}, 'rankings': 0, 'audit_events': 2, 'audit_chain_valid': True}
```

### 3.10 Domain models used across the use cases

Each relation is implemented from its published form; material-specific inputs are parameters you supply.

| Use case | Relation | Function |
|---|---|---|
| Alloys | $\Delta S_{mix}=-R\sum x\ln x$, $\delta$, VEC, $\Omega=T_m\Delta S/|\Delta H|$ | `hea_descriptors` |
| Defects | $E_f=E_{def}-E_{bulk}-\sum n\mu+q(E_{VBM}+E_F)+E_{corr}$ | `defect_formation_energy`, `transition_levels`, `self_consistent_fermi_level` |
| Surfaces | $\gamma=(E_{slab}-NE_b)/2A$; Langmuir; BEP volcano | `surface_energy`, `langmuir_coverage`, `volcano_rate` |
| Nanomaterials | Brus $E(R)$; surface fraction; Gibbs–Thomson | `brus_band_gap`, `surface_atom_fraction`, `size_dependent_melting` |
| Photovoltaics | detailed balance (Shockley–Queisser) | `shockley_queisser`, `sq_optimum` |
| Carbon capture | Langmuir/dual-site, IAST, working capacity, $Q_{st}$ | `Isotherm`, `iast_binary`, `working_capacity` |
| Hydrogen storage | wt%, van 't Hoff | `gravimetric_capacity`, `vant_hoff` |
| Superconductors | McMillan, Allen–Dynes, BCS, isotope; Hubbard model | `mcmillan_tc`, `bcs_gap`, `hubbard_ground_state` |
| Polymers | FJC/WLC, $M_n,M_w$, Fox, Flory–Huggins | `freely_jointed_chain`, `fox_tg`, `flory_huggins`, `critical_chi` |

```python
from quflow_materials_discovery import domains as D
print("Cantor alloy:", {k: (round(v, 3) if isinstance(v, float) else v) for k, v in D.hea_descriptors({e: 1 for e in ["Co", "Cr", "Fe", "Mn", "Ni"]}).items() if k != "caveat"})
print("SQ optimum (blackbody):", D.sq_optimum())
print("CdSe R=2 nm (Brus):", {k: round(v, 3) for k, v in D.brus_band_gap(2.0, 1.74, 0.13, 0.45, 10.6).items()})
print("MgH2:", D.gravimetric_capacity("Mg", 1), D.vant_hoff(75, 135, 573))
print("McMillan Tc(theta=400 K, lambda=0.8):", round(D.mcmillan_tc(400, 0.8), 2), "K; BCS gap:", D.bcs_gap(9.2))
print("Flory–Huggins critical point N=1000/1000:", D.critical_chi(1000, 1000))
from quflow_materials_discovery.experiments import hubbard_ground_state
print("Hubbard dimer U/t=4:", round(hubbard_ground_state(2, 1.0, 4.0, 1, 1)["ground_energy"], 8), "(exact 2-√8 =", round(2 - 8 ** 0.5, 8), ")")
```

*Verified output (executed at build, 0.04s):*

```text
Cantor alloy: {'dS_mix_J_molK': 13.382, 'delta_percent': 1.122, 'VEC': 8.0, 'Tm_K': 1801.2, 'electronegativity_difference': 0.138, 'n_components': 5, 'configurational_entropy_in_R': 1.609, 'structure_heuristic': 'FCC favoured'}
SQ optimum (blackbody): {'optimal_gap_eV': 1.25, 'max_efficiency': 0.3050349895086405}
CdSe R=2 nm (Brus): {'gap_eV': 2.551, 'confinement_eV': 0.932, 'coulomb_eV': 0.121, 'wavelength_nm': 486.073}
MgH2: {'host': 'Mg', 'wt_percent': 7.65928346187455, 'M_host': 24.305} {'plateau_pressure_bar': 1.6393717386532, 'T_1bar_K': 555.5555555555555}
McMillan Tc(theta=400 K, lambda=0.8): 15.51 K; BCS gap: {'gap_meV': 1.398489780423456, 'two_gap_over_kTc': 3.528}
Flory–Huggins critical point N=1000/1000: {'chi_c': 0.0019999999999999996, 'phi_c': 0.5}
Hubbard dimer U/t=4: -0.82842712 (exact 2-√8 = -0.82842712 )
```

### 3.11 Data sources and licensing

```python
from quflow_materials_discovery import DATA_SOURCES, check_source_use, LicensingError
for k, p in DATA_SOURCES.items():
    print(f"{k:18s} access={p.access:9s} connector={p.connector_status:11s} {p.license_note}")
try:
    check_source_use("materials_project")
except LicensingError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
materials_project  access=api_key   connector=planned     verify current terms of use and attribution requirements before use
oqmd               access=public    connector=planned     verify licence before redistribution
aflow              access=public    connector=planned     verify licence before redistribution
nomad              access=public    connector=planned     per-entry licences; check each dataset
jarvis             access=public    connector=planned     verify licence before redistribution
user_upload        access=user      connector=implemented owned/provided by the user
synthetic          access=public    connector=implemented generated by quflow_materials_discovery.datasets; not physical data
refused: Materials Project: connector planned — import an exported file as 'user_upload' and record its licence
```

Connectors to external databases are *planned* and refuse use until implemented with a recorded licence policy:
publicly accessible data is not automatically redistributable or commercially usable.

---
## Part 4 — Molecular Simulation: Dynamics, Statistics and Reproducibility

### 4.1 Equations of motion and integrators

$m_i\ddot{\mathbf r}_i=\mathbf F_i=-\nabla_iV(\mathbf r_1,\dots,\mathbf r_N)$. Velocity Verlet,

$$\mathbf r(t+\Delta t)=\mathbf r+\mathbf v\Delta t+\tfrac{\mathbf F}{2m}\Delta t^2,\qquad
\mathbf v(t+\Delta t)=\mathbf v+\tfrac{\mathbf F(t)+\mathbf F(t+\Delta t)}{2m}\Delta t,$$

is time-reversible and symplectic: the energy error stays bounded if Δt resolves the fastest motion. Langevin dynamics
adds friction γ and noise with variance $2\gamma mk_BT\Delta t$ to sample the canonical (NVT) ensemble; barostats add
volume moves for NPT.

**Lennard-Jones:** $V(r)=4\varepsilon[(\sigma/r)^{12}-(\sigma/r)^6]$, minimum at $2^{1/6}\sigma$; argon
ε ≈ 0.996 kJ/mol, σ ≈ 0.3405 nm.

### 4.2 A governed simulation

`quflow_molsim` wraps engines behind an adapter contract (reference NumPy engine implemented; OpenMM implemented when
installed; GROMACS planned). A run is a protocol of stages (minimise → equilibrate → produce), each recorded with
status, warnings and output hashes, plus a manifest that captures inputs, configuration, seeds, engine and environment.

```python
import tempfile
from quflow_molsim import MolecularSimulation, lj_fluid, list_engines
from quflow_molsim.provenance import read_manifest
print("engines:", list_engines())
proj = MolecularSimulation.create("course-argon", workdir=tempfile.mkdtemp(prefix="zql39_course_"))
proj.add_system(lj_fluid(cells_per_side=3, number_density_per_nm3=19.5))
sim = proj.configure_md(ensemble="NVT", engine="reference", force_field="reference-lj", temperature_kelvin=110.0,
                        timestep_fs=4.0, nonbonded_method="cutoff_periodic", constraints="none", cutoff_nm=0.8,
                        friction_per_ps=5.0)
sim.minimize(100).equilibrate(0.0008, report_interval_ps=0.08)
res = sim.run(duration_ns=0.0016, output_interval_ps=0.08)
print("status:", res.status, [(s.name, s.status) for s in res.stages])
man = read_manifest(res.manifest_path)
print("manifest keys:", sorted(man)[:12])
```

*Verified output (executed at build, 1.36s):*

```text
engines: [EngineCapabilities(name='reference', version='0.1.0', available=True, status='implemented', ensembles=('NVE', 'NVT'), integrators=('velocity_verlet', 'langevin'), nonbonded_methods=('cutoff_periodic', 'cutoff_nonperiodic', 'no_cutoff'), constraints=('none',), preparation=(), forcefields=('reference-lj',), input_formats=('pdb', 'xyz', 'gro'), trajectory_formats=('npz',), platforms=('numpy-cpu',), position_restraints=True, checkpointing=True, pressure_reporting=True, max_recommended_atoms=2000, license='Proprietary (Zuntenium)', limitations=('validation/teaching engine — not for biomolecular production', 'no PME, constraints or barostat', 'O(N^2)-class neighbour search; small systems only'), unavailable_reason=''), EngineCapabilities(name='openmm', version=None, available=False, status='implemented', ensembles=('NVE', 'NVT', 'NPT'), integrators=('velocity_verlet', 'langevin', 'brownian'), nonbonded_methods=('pme', 'cutoff_periodic', 'cutoff_nonperiodic', 'no_cutoff'), constraints=('none', 'hbonds', 'allbonds', 'hangles'), preparation=('add_hydrogens', 'explicit_solvation', 'ion_placement'), forcefields=('amber14', 'charmm36'), input_formats=('pdb', 'gro', 'xyz'), trajectory_formats=('npz',), platforms=(), position_restraints=True, checkpointing=True, pressure_reporting=False, max_recommended_atoms=None, license='MIT / LGPL (OpenMM; verify per component)', limitations=('orthorhombic boxes only in QuFlow Phase 1 (cube solvation)', 'ligands need user-supplied OpenMM XML templates until OpenFF/GAFF support', 'instantaneous pressure not reported (MonteCarloBarostat has no virial)'), unavailable_reason='OpenMM not installed; install with `conda install -c conda-forge openmm` or `pip install openmm`'), EngineCapabilities(name='gromacs', version=None, available=False, status='planned', ensembles=(), integrators=(), nonbonded_methods=(), constraints=(), preparation=(), forcefields=(), input_formats=(), trajectory_formats=(), platforms=(), position_restraints=False, checkpointing=False, pressure_reporting=False, max_recommended_atoms=None, license='LGPL-2.1 (GROMACS)', limitations=('adapter not implemented — planned for Phase 2',), unavailable_reason='adapter not implemented; gmx not found')]
status: completed [('minimize', 'completed'), ('equilibrate', 'completed'), ('production', 'completed')]
manifest keys: ['claims_policy', 'config', 'config_fingerprint', 'created_utc', 'engine', 'environment', 'failure', 'forcefield', 'inputs', 'outputs', 'preparation', 'protocol']
```

### 4.3 Analysis and statistics

$g(r)=\frac{\langle n(r)\rangle}{4\pi r^2\Delta r\rho}$; $D=\lim\frac{\mathrm{MSD}(t)}{6t}$ fitted on a window that excludes
the ballistic regime. Trajectory frames are correlated: with normalised autocorrelation $C(t)$ the statistical
inefficiency is $g=1+2\sum_{t\ge1}(1-t/N)C(t)$, the effective sample size $N/g$ and the standard error
$\sigma/\sqrt{N/g}$. Equilibration detection chooses the start $t_0$ that maximises $N_{eff}$.

```python
a = res.analyze(metrics=["rdf", "msd", "rmsd"])
print("RDF:", {k: round(v, 4) for k, v in a["rdf"].summary.items()})
print("MSD:", a["msd"].summary)
from quflow_molsim.validation.statistics import statistical_inefficiency, block_average, detect_equilibration
T = res.energies.array("temperature", "production")
print("temperature:", round(T.mean(), 2), "K  g =", round(statistical_inefficiency(T), 2), " block:", block_average(T, 4),
      " equilibration:", detect_equilibration(T).to_dict())
```

*Verified output (executed at build, 0.11s):*

```text
RDF: {'first_peak_r_nm': 0.3937, 'first_peak_g': 2.4119}
MSD: {'diffusion_nm2_per_ps': 0.0016275367542084133, 'diffusion_cm2_per_s': 1.6275367542084135e-05, 'diffusion_sem_cm2_per_s': 1.6414282606691468e-06, 'n_blocks': 4}
temperature: 115.85 K  g = 3.64  block: {'mean': 115.85434696266898, 'sem': 5.576463831000785, 'n_blocks': 4}  equilibration: {'t0': 0, 'g': 3.637447821272731, 'n_effective': 5.498360659095878, 'n_total': 20}
```

### 4.4 Reproducibility

```python
import os
from quflow_molsim.provenance import rerun, compare_runs
again = rerun(res.manifest_path, os.path.join(proj.workdir, "rerun"))
print(compare_runs(res.manifest_path, again.manifest_path))
```

*Verified output (executed at build, 1.71s):*

```text
{'same_inputs': True, 'same_config': True, 'same_engine_build': True, 'bitwise_identical_trajectory': True, 'verdict': 'bitwise-identical trajectory'}
```

Bitwise identity holds on the deterministic double-precision reference engine. GPU engines and parallel reductions
generally do not reproduce bitwise, and the manifest records that limit rather than promising otherwise.

---

## Part 5 — Battery and Energy Materials

### 5.1 Capacity, voltage and energy

Theoretical capacity $Q=\frac{nF}{3.6M}$ mAh/g (basis stated). Cell voltage from reaction free energy
$E=-\Delta G/nF$; intercalation voltage between $x_1<x_2$ from total energies

$$\bar V=-\frac{E(\mathrm{Li}_{x_2}H)-E(\mathrm{Li}_{x_1}H)-(x_2-x_1)E(\mathrm{Li})}{(x_2-x_1)e},$$

with plateaus defined by the convex hull of $E(x)$. Specific energy (material) = $Q\cdot V$; a cell estimate needs N/P
balancing and an inactive-mass fraction you must supply.

```python
from quflow_battery import compare_electrodes, voltage_profile, cell_specific_energy, nernst
for r in compare_electrodes(["LFP", "LCO", "NMC811", "Graphite", "Si", "LTO", "S"], {"LFP": 3.4, "LCO": 3.9, "NMC811": 3.7}):
    print(r)
xs = np.linspace(0, 1, 5); E = -20 + xs * (-1.9 - 3.6) + 0.6 * xs * (1 - xs)
print(voltage_profile(xs, E, -1.9))
print(cell_specific_energy(170, 372, 3.3, 0.45))
print("Nernst E(Q=10, n=1):", round(nernst(1.0, 1, 10.0), 5), "V")
```

*Verified output (executed at build, 0.00s):*

```text
{'material': 'LFP', 'role': 'cathode', 'family': 'olivine', 'capacity_mAh_g': 169.89, 'basis': 'LiFePO4', 'voltage_V': 3.4, 'specific_energy_Wh_kg': 577.6, 'critical_elements': [], 'voltage_note': '≈3.4 V vs Li/Li+ (literature, measured)'}
{'material': 'LCO', 'role': 'cathode', 'family': 'layered', 'capacity_mAh_g': 273.84, 'basis': 'LiCoO2', 'voltage_V': 3.9, 'specific_energy_Wh_kg': 1068.0, 'critical_elements': ['Co'], 'voltage_note': '≈3.9 V vs Li/Li+; practical use limited to partial delithiation'}
{'material': 'NMC811', 'role': 'cathode', 'family': 'layered', 'capacity_mAh_g': 275.51, 'basis': 'LiNi0.8Mn0.1Co0.1O2', 'voltage_V': 3.7, 'specific_energy_Wh_kg': 1019.4, 'critical_elements': ['Co', 'Ni'], 'voltage_note': '≈3.7 V vs Li/Li+'}
{'material': 'Graphite', 'role': 'anode', 'family': 'intercalation', 'capacity_mAh_g': 371.9, 'basis': 'C6', 'voltage_V': None, 'specific_energy_Wh_kg': None, 'critical_elements': [], 'voltage_note': '≈0.1 V vs Li/Li+'}
{'material': 'Si', 'role': 'anode', 'family': 'alloying', 'capacity_mAh_g': 3578.62, 'basis': 'Si4', 'voltage_V': None, 'specific_energy_Wh_kg': None, 'critical_elements': [], 'voltage_note': '≈0.4 V vs Li/Li+; ~300 % volume change'}
{'material': 'LTO', 'role': 'anode', 'family': 'spinel', 'capacity_mAh_g': 175.14, 'basis': 'Li4Ti5O12', 'voltage_V': None, 'specific_energy_Wh_kg': None, 'critical_elements': [], 'voltage_note': '≈1.55 V vs Li/Li+'}
{'material': 'S', 'role': 'cathode', 'family': 'conversion', 'capacity_mAh_g': 1671.96, 'basis': 'S', 'voltage_V': None, 'specific_energy_Wh_kg': None, 'critical_elements': [], 'voltage_note': '≈2.1 V vs Li/Li+ (two plateaus)'}
[{'x_from': 0.0, 'x_to': 1.0, 'voltage_V': np.float64(3.6)}]
{'active_couple_Wh_kg': 373.3309481216458, 'cell_Wh_kg_estimate': 205.33202146690522, 'assumptions': 'N/P=1.1, inactive fraction=0.45 (user-supplied)'}
Nernst E(Q=10, n=1): 0.94084 V
```

### 5.2 Ion transport

NEB finds minimum-energy paths: $F_i=-\nabla E^\perp+F^{spring}_\parallel$; the climbing image converges to the saddle,
giving $E_a=E_{saddle}-E_{initial}$. Lattice hopping with $\Gamma=\nu e^{-E_a/k_BT}$ gives $D=\Gamma a^2$ per direction;
MSD analysis recovers it; Arrhenius $\ln D=\ln D_0-E_a/k_BT$; Nernst–Einstein $\sigma=\frac{nq^2D}{k_BTH_R}$ with Haven
ratio $H_R$ (1 only for uncorrelated hops).

```python
from quflow_battery import (nudged_elastic_band, muller_brown, kmc_lattice_diffusion, diffusion_coefficient,
                            analytic_lattice_D, arrhenius_fit, nernst_einstein_conductivity, electrolyte_conductivity)
ci = nudged_elastic_band(muller_brown, [-0.558, 1.442], [0.623, 0.028], n_images=13, step=1e-4, ftol=0.5, max_iter=20000)
print("Müller–Brown saddle:", np.round(ci.images[ci.saddle_index], 3), round(ci.energies.max(), 3), "(reference ≈ -40.665)")
Ts, Ds, Es = [500, 650, 800], [], []
for T_ in Ts:
    dres = diffusion_coefficient(kmc_lattice_diffusion(150, 0.28, T_, seed=T_))
    Ds.append(dres.D_cm2_s); Es.append(dres.D_stderr)
    print(f"T={T_}: D={dres.D_cm2_s:.3e} ± {dres.D_stderr:.1e} (analytic {analytic_lattice_D(0.28, T_):.3e})")
print(arrhenius_fit(Ts, Ds, Es))
print(nernst_einstein_conductivity(Ds[0], 1e22, 500))
print(electrolyte_conductivity(3e-6, 4e-6, 1.0))
```

*Verified output (executed at build, 1.31s):*

```text
Müller–Brown saddle: [-0.821  0.625] -40.665 (reference ≈ -40.665)
T=500: D=1.495e-05 ± 1.2e-06 (analytic 1.355e-05)
T=650: D=6.339e-05 ± 6.4e-06 (analytic 6.071e-05)
T=800: D=1.348e-04 ± 1.3e-05 (analytic 1.550e-04)
{'Ea_eV': 0.25494520103217777, 'Ea_stderr_eV': 0.014096590947716344, 'D0_cm2_s': 0.0056377401876341994, 'extrapolation_warning': 'Arrhenius extrapolation outside the fitted temperature range is an assumption'}
{'sigma_S_cm': np.float64(0.5559092760480028), 'haven_ratio': 1.0, 'caveat': 'Nernst–Einstein estimate; ion correlations, grain boundaries and interfaces not included'}
{'sigma_S_cm': 0.026287642111759536, 'sigma_mS_cm': 26.287642111759535, 't_plus_ideal': 0.4285714285714286, 'molar_conductivity_S_cm2_mol': 26.287642111759535}
```

### 5.3 Cell-level scenarios (single-particle model)

Spherical diffusion $\partial_tc=r^{-2}\partial_r(r^2D\partial_rc)$ with surface flux $j=\pm I/(Fa_sLA)$,
$a_s=3\varepsilon/R_p$; Butler–Volmer $\eta=\frac{2RT}F\sinh^{-1}\frac{j}{2i_0}$, $i_0=Fk\sqrt{c_ec_s(c_{max}-c_s)}$;
$V=U_p(\theta_p)-U_n(\theta_n)+\eta_p-\eta_n-IR$. The illustrative parameter set has analytic OCPs chosen for shape only.

```python
from quflow_battery import illustrative_cell, rate_capability, parameter_sensitivity, TheveninModel
cell = illustrative_cell()
print(cell.label, "design capacity", round(cell.nominal_capacity_Ah(), 3), "Ah")
for row in rate_capability(cell, (0.2, 1.0, 3.0)):
    print(row)
print(parameter_sensitivity(cell, 3.0, "particle_radius", (0.5, 1.0, 2.0)))
ecm = TheveninModel(3.0, 0.02, 0.015, 2000.0, lambda soc: 3.3 + 0.8 * soc)
out = ecm.simulate(np.r_[np.full(60, 6.0), np.zeros(60)], 1.0)
print("ECM: V under load", round(out["voltage_V"][59], 4), "→ after 60 s rest", round(out["voltage_V"][-1], 4))
```

*Verified output (executed at build, 1.61s):*

```text
ILLUSTRATIVE parameter set (order of magnitude; not a validated cell) design capacity 2.979 Ah
{'c_rate': 0.2, 'delivered_Ah': 2.873465020318979, 'fraction_of_nominal': 0.9644444444444445, 'mean_voltage_V': 3.664780523084836, 'stopped_by': 'voltage cutoff'}
{'c_rate': 1.0, 'delivered_Ah': 2.6933768900132553, 'fraction_of_nominal': 0.903999999999994, 'mean_voltage_V': 3.580721314515569, 'stopped_by': 'voltage cutoff'}
{'c_rate': 3.0, 'delivered_Ah': 2.2643434031084895, 'fraction_of_nominal': 0.7599999999999951, 'mean_voltage_V': 3.444484703711698, 'stopped_by': 'voltage cutoff'}
[{'factor': 0.5, 'delivered_Ah': 2.574200921428599, 'stopped_by': 'voltage cutoff'}, {'factor': 1.0, 'delivered_Ah': 2.2643434031084895, 'stopped_by': 'voltage cutoff'}, {'factor': 2.0, 'delivered_Ah': 1.3168944528604665, 'stopped_by': 'voltage cutoff'}]
ECM: V under load 3.8764 → after 60 s rest 4.0624
```

### 5.4 Experimental data and degradation

```python
from quflow_battery import synthetic_cycling, fit_fade_models, detect_knee, synthetic_eis, fit_randles, MECHANISMS
cyc, lab = synthetic_cycling(700, knee_cycle=450, seed=3)
print(lab, "| QA:", cyc.quality_report())
for fm in fit_fade_models(cyc):
    print(fm["model"], round(fm["delta_aic"], 1))
print("knee:", detect_knee(cyc), "| cycles to 80 %:", cyc.cycles_to(0.8))
fr = np.logspace(-2, 5, 50)
Z, _ = synthetic_eis(fr, {"R0": 0.015, "Rct": 0.04, "Cdl": 0.8, "sigma_w": 0.008}, seed=5)
fit = fit_randles(fr, Z, {"R0": 0.01, "Rct": 0.1, "Cdl": 0.1, "sigma_w": 0.02})
print("EIS fit:", {k: f"{v:.4g} ± {fit.stderr[k]:.1g}" for k, v in fit.params.items()}, "converged", fit.converged)
print([ (m.name, m.status) for m in MECHANISMS])
```

*Verified output (executed at build, 0.15s):*

```text
SYNTHETIC teaching data (generated; not a measurement) | QA: {'n_cycles': 700, 'mean_CE': 0.9997995641287398, 'issues': []}
sqrt+linear 0.0
linear 382.3
sqrt 813.4
knee: 452 | cycles to 80 %: 309
EIS fit: {'R0': '0.01496 ± 1e-05', 'Rct': '0.04001 ± 8e-05', 'Cdl': '0.7985 ± 0.002', 'sigma_w': '0.007967 ± 4e-05'} converged True
[('SEI growth (anode)', 'established'), ('lithium plating', 'established'), ('transition-metal dissolution', 'established'), ('particle cracking', 'established'), ('cation mixing (Li/Ni)', 'supported'), ('polysulfide shuttle', 'established')]
```

Fade-model selection by AIC tells you which curve describes the data, not which mechanism caused it; mechanism claims
need diagnostics (dQ/dV, EIS evolution, post-mortem).

---
## Part 6 — Scientific Workflows, Provenance and Reproducibility

### 6.1 The canonical workflow specification

A workflow is a versioned DAG $G=(V,E)$ of tasks. Each task declares its adapter, inputs (`param:` / `task:x.out` /
`const:`), outputs, resources, retry policy, idempotency, determinism class, approval requirement, condition, fan-out
and validation rules. `validate()` rejects cycles (Kahn's algorithm), unknown dependencies, unbound inputs,
unregistered adapters and budget overruns *before* anything runs; `levels()` gives stages that can run in parallel.

Task states and the allowed transitions are enforced: a task cannot be `succeeded` until its outputs were captured and
its validation rules passed; retries happen only for idempotent tasks and declared transient errors; a timed-out remote
task is not reported as stopped unless confirmed.

```python
import tempfile, json
from quflow_workflows import (Workflow, AdapterRegistry, Executor, TaskState, RetryPolicy, Resources, Budget,
                              ApprovalStore, TransientError, compare_runs, reproducibility_report, to_mermaid)
reg = AdapterRegistry()
reg.function("chem.scf")(lambda r, **_: {"result": rhf(benchmark_molecule("h2", r=r)).energy})
reg.function("chem.fci")(lambda r, **_: {"result": fci(MolecularHamiltonian.from_scf(rhf(benchmark_molecule("h2", r=r))), 1).ground_energy})
reg.function("diff")(lambda a, b, **_: {"result": a - b})
w = Workflow("h2-correlation-scan", parameters={"rs": [0.6, 0.74, 1.0, 1.5]})
w.task("scf", "chem.scf", inputs={"r": "param:rs"}, map_over="r", validation=[{"rule": "finite"}])
w.task("fci", "chem.fci", inputs={"r": "param:rs"}, map_over="r")
print(w.validate(reg), w.levels())
print(to_mermaid(w))
ex = Executor(reg, tempfile.mkdtemp(prefix="zql39_wf_"))
run = ex.run(w)
print(run.summary())
print("correlation energies:", [round(f - s, 6) for f, s in zip(run.output("fci"), run.output("scf"))])
```

*Verified output (executed at build, 1.27s):*

```text
{'errors': [], 'warnings': ["disconnected tasks: ['scf', 'fci']"]} [['fci', 'scf']]
flowchart TD
  fci["fci<br/><small>chem.fci</small>"]
  scf["scf<br/><small>chem.scf</small>"]
{'run_id': 'run-0001-a3928839', 'workflow': 'h2-correlation-scan@1.0.0', 'status': 'succeeded', 'task_states': {'succeeded': 10}, 'parent_run': None}
correlation energies: [np.float64(-0.015158), np.float64(-0.020525), np.float64(-0.035042), np.float64(-0.087276)]
```

### 6.2 Artifacts and provenance

Every output becomes a content-addressed artifact (SHA-256 of canonical content; identity never comes from file names or
timestamps). The provenance graph follows W3C PROV concepts: entities (artifacts, inputs), activities (task executions)
and agents, with `used`, `wasGeneratedBy`, `wasDerivedFrom`, `wasAssociatedWith`, `wasInformedBy`. Scientific
provenance is kept separate from operational logs.

```python
art = run.tasks["scf[0]"].artifacts["result"]
node = "sha256:" + ex.artifacts.index[art].sha256
print("artifact:", ex.artifacts.index[art].name, node[:20], "integrity:", all(ex.artifacts.verify().values()))
print("upstream:", ex.prov.upstream(node))
prov = ex.prov.to_prov_json()
print({k: len(v) for k, v in prov.items() if isinstance(v, dict)}, "|", prov["note"])
```

*Verified output (executed at build, 0.00s):*

```text
artifact: scf[0].result sha256:2badc13cc2a87 integrity: True
upstream: ['run-0001-a3928839/scf[0]', 'sha256:b4af4e0d40391d3a00179d935c63b7e15ba8cd3dfa29f218dedc270bd3eb3e79']
{'prefix': 1, 'entity': 12, 'activity': 9, 'agent': 1, 'wasAssociatedWith': 8, 'used': 8, 'wasGeneratedBy': 8, 'wasDerivedFrom': 8} | PROV-JSON-style export; not formally validated against the W3C PROV-JSON schema
```

### 6.3 Replay, failure recovery and reproducibility levels

Level 1 configuration · Level 2 environment · Level 3 computational (rerun within tolerance) · Level 4 research
(complete context). A replay is a **new** run linked to the original; failed-task reruns reuse successful upstream
outputs as recorded constants.

```python
again = ex.replay(run.run_id)
print(compare_runs(run, again)["all_bitwise"], reproducibility_report(run, again))
calls = {"n": 0}
def flaky(x, **_):
    calls["n"] += 1
    if calls["n"] < 2:
        raise TransientError("queue timeout")
    return {"result": x * 2}
reg.function("flaky")(flaky)
reg.function("explode")(lambda x, **_: 1 / 0)
w2 = Workflow("recovery", parameters={"x": 3})
w2.task("ok", "flaky", inputs={"x": "param:x"}, retry=RetryPolicy(max_attempts=3))
w2.task("bad", "explode", inputs={"x": "task:ok.result"})
w2.task("after", "diff", inputs={"a": "task:bad.result", "b": "task:ok.result"})
r2 = ex.run(w2)
print({n: (t.state.value, t.attempts, t.error) for n, t in r2.tasks.items()})
```

*Verified output (executed at build, 0.05s):*

```text
True {'level1_configuration': True, 'level2_environment_recorded': True, 'level3_computational': True, 'nondeterministic_tasks': [], 'note': 'bitwise identity is not promised for nondeterministic / hardware-dependent tasks'}
{'ok': ('succeeded', 2, None), 'bad': ('failed', 1, 'ZeroDivisionError: division by zero'), 'after': ('skipped', 0, "upstream task(s) ['bad'] did not produce outputs")}
```

### 6.4 Governance: approvals, budgets, experiments and packages

```python
from quflow_workflows import ExperimentRegistry, export_ro_crate, validate_package, scientific_adapters, template, slurm_script, to_cwl
sreg = scientific_adapters()
print([a["name"] for a in sreg.table()])
ex2 = Executor(sreg, tempfile.mkdtemp(prefix="zql39_x_"), budget=Budget(100.0))
qc = ex2.run(template("quantum_chemistry_pipeline", molecule="h2"))
print(qc.summary(), "| VQE error:", qc.output("vqe", "error"))
er = ExperimentRegistry()
e1 = er.create("Does UCCSD-VQE reach chemical accuracy for H2 (STO-3G)?", "yes", qc.workflow)
er.advance(e1.experiment_id, "running"); er.advance(e1.experiment_id, "completed"); er.advance(e1.experiment_id, "validated", "error < 1.6 mEh")
pkg = export_ro_crate(qc, ex2, tempfile.mkdtemp(prefix="zql39_crate_"), ["QuFlow course"], "CC-BY-4.0")
print(pkg, validate_package(pkg["directory"]))
print(slurm_script("scan", "python scan.py", Resources(cpu=8, memory_gb=16, wall_time_s=7200), array=10))
print(json.dumps(to_cwl(template("materials_screening"), {"enumerate": ["python", "enumerate.py"]})["untranslated_tasks"]))
```

*Verified output (executed at build, 0.42s):*

```text
['python.identity', 'scientific.compare', 'chemistry.molecule.validate', 'chemistry.scf', 'chemistry.vqe', 'materials.candidates.enumerate', 'materials.predict.synthetic', 'materials.rank', 'battery.capacity', 'battery.spm', 'molsim.build.lj_fluid']
{'run_id': 'run-0001-a44c10b5', 'workflow': 'quantum-chemistry-pipeline@1.0.0', 'status': 'succeeded', 'task_states': {'succeeded': 4}, 'parent_run': None} | VQE error: 4.440892098500626e-16
{'directory': '/var/folders/fx/6wb235f55mq29m97t8l62b7m0000gn/T/zql39_crate_rht855f5', 'files': 21, 'note': 'RO-Crate-style; not conformance-tested'} {'valid': True, 'problems': []}
#!/bin/bash
#SBATCH --job-name=scan
#SBATCH --partition=compute
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --array=0-9
set -euo pipefail
python scan.py

["predict", "rank"]
```

### 6.5 REST APIs and the unified CLI

All five products expose versioned REST APIs (`/api/v1/chemistry`, `/materials`, `/simulation`, `/battery`,
`/workflows`) built once on the shared service kit `quflow_workflows.service`:

| Concern | Behaviour |
|---|---|
| Authentication / roles | `Authorization: Bearer <key>`; roles viewer < researcher < admin; 401 / 403 |
| Tenancy | every stored resource is scoped to the caller's organisation; other tenants' ids are 404 |
| Idempotency | a repeated POST with the same `Idempotency-Key` returns the original response |
| Pagination | `limit`, `offset`, `next_offset` |
| Jobs | long calculations return a job record (status, result or error, provenance) |
| Honesty | endpoints without a validated implementation return 501; licence-gated connectors are refused |
| Specification | `Service.openapi()` (also written to `<package>/docs/openapi.json`); `Service.wsgi_app` serves HTTP |

```python
from quflow_workflows.service import Client
from quflow_chemistry.rest import build_service as chem_api
from quflow_materials_discovery.rest import build_service as mat_api
api = chem_api(); api.add_key("lab-key", "lab-A", ("researcher",)); api.add_key("guest", "lab-B", ("viewer",))
c = Client(api, "lab-key")
st, mol = c.post("/molecules", {"benchmark": "lih"}); print(st, mol["formula"], mol["validation"])
st, job = c.post("/electronic-structure", {"molecule_id": mol["molecule_id"]}); print(st, job["status"], job["execution"])
rid = job["result"]["result_id"]
_, cas = c.post("/active-spaces", {"result_id": rid, "n_electrons": 2, "n_orbitals": 2})
_, ham = c.post("/hamiltonians", {"result_id": rid, "active_space_id": cas["active_space_id"]})
_, v = c.post("/algorithms/vqe", {"hamiltonian_id": ham["hamiltonian_id"]})
print("VQE:", v["result"]["energy_hartree"], "error vs exact:", v["result"]["error_vs_exact_hartree"])
print("viewer write →", Client(api, "guest").post("/molecules", {"benchmark": "h2"})[0],
      "| other tenant read →", Client(api, "guest").get("/molecules/" + mol["molecule_id"])[0])
m = Client(mat_api(), "k"); m.service.add_key("k", "lab-A", ("researcher",))
print("Materials Project connector →", m.post("/data-sources/connect", {"source": "materials_project"}))
print("OpenAPI operations (chemistry):", sum(len(p) for p in api.openapi()["paths"].values()))
```

*Verified output (executed at build, 0.08s):*

```text
201 HLi {'errors': [], 'warnings': []}
202 succeeded in-process (synchronous)
VQE: -7.8622885929 error vs exact: 0.0
viewer write → 403 | other tenant read → 404
Materials Project connector → (501, {'error': {'status': 501, 'code': 'connector_unavailable', 'message': "Materials Project: connector planned — import an exported file as 'user_upload' and record its licence"}})
OpenAPI operations (chemistry): 53
```

The unified command line exposes the commands listed in each product prompt and calls the same services in-process,
persisting session state between invocations:

```bash
quflow chemistry molecule import --molecule lih
quflow chemistry electronic-structure run
quflow chemistry active-space configure --active 2 2 && quflow chemistry hamiltonian build --active 2 2
quflow chemistry mapping compare && quflow chemistry vqe run && quflow chemistry qpe estimate
quflow materials data import --n 100 && quflow materials prediction run --formulas LiF NaCl
quflow battery cell create && quflow battery cell simulate --c-rates 0.5 1 2
quflow simulation demo argon --workdir runs/argon
quflow workflow create --template-id battery_rate_study && quflow workflow run && quflow workflow replay
```

The complete product blueprint (PRDs, competitive analysis, registers, Studio specification, roadmap) is in
`Docs/04-business-strategy/QUFLOW-CHEMICALS-MATERIALS-ADVANCED-SCIENCES-BLUEPRINT.md`.

---

## Part 7 — The 20 Use Cases, Capstone, Packaging and Roadmap

### 7.1 Use-case map

| # | Use case | Core methods | SDKs | Labs |
|---|---|---|---|---|
| 1 | Molecular energy estimation | RHF/MP2/FCI, VQE, shots, benchmark report | chemistry | 1–50 |
| 2 | Catalyst discovery research | Langmuir + BEP volcano, scaling relations, uncertainty, BO | materials (+chemistry) | 51–100 |
| 3 | Chemical reaction pathway analysis | profiles, Morse, Eyring/Arrhenius, NEB, QPE overlap | chemistry, battery (NEB) | 101–150 |
| 4 | Material-property prediction | features, 4 model families, leakage, calibration, AD | materials | 151–200 |
| 5 | Battery materials discovery | capacity, voltage hull, KMC/MSD, cycling, SPM | battery | 201–250 |
| 6 | Superconductor research | McMillan/BCS, Hubbard ED, penalty VQE, resources | materials + chemistry | 251–300 |
| 7 | Polymer design | FJC/WLC, MWD, Fox, Flory–Huggins, Pareto + BO | materials | 301–350 |
| 8 | Alloy design | HEA descriptors, grids, Ω, Pareto robustness, constrained BO | materials | 351–400 |
| 9 | Nanomaterial research | Brus, inverse design, surface fraction, uncertainty, H-chains | materials + chemistry | 401–450 |
| 10 | Photovoltaic material research | Shockley–Queisser, screening, temperature, bowing + BO | materials | 451–500 |
| 11 | Carbon-capture materials | Langmuir, IAST, PSA/TSA, Q_st, 3-objective Pareto | materials | 501–550 |
| 12 | Hydrogen-storage materials | wt%, van 't Hoff, design windows, screening, H₂ D_e | materials + chemistry | 551–600 |
| 13 | Molecular dynamics research | Verlet, governed runs, RDF/MSD, statistics, reruns | molsim | 601–650 |
| 14 | Electronic-structure calculations | integrals, mappings, active spaces, CAR checks, resources | chemistry | 651–700 |
| 15 | Chemical process optimisation | series kinetics, T–τ optimisation, DOE, BO, workflow sweeps | chemistry, materials, workflows | 701–750 |
| 16 | Material defect analysis | formation energies, levels, Fermi level, μ limits, supercells | materials | 751–800 |
| 17 | Surface chemistry research | γ, E_ads, Langmuir, LH kinetics, BEP fitting, LiH binding | materials + chemistry | 801–850 |
| 18 | Drug-like molecule screening | SMILES, Lipinski, fingerprints, robustness, diverse selection | chemistry (+materials ranking) | 851–900 |
| 19 | Scientific parameter optimisation | descent, fitting + bootstrap, VQE optimisers, multistart, BO | chemistry + materials | 901–950 |
| 20 | Laboratory experiment planning | LHS, project audit, batch AL, z-scores, RO-Crate packages | materials + workflows + battery | 951–1000 |

### 7.2 Capstone: a cross-SDK research project

```python
from quflow_materials_discovery import enumerate_compositions, CandidateSpace, synthetic_property, rank_candidates, Objective
from quflow_battery import REGISTRY
caps = {k: REGISTRY[k].capacity()["capacity_mAh_g"] for k in ("LFP", "LMO", "NMC811", "LCO")}
rows = [{"id": k, "capacity": v, "critical": float(bool(REGISTRY[k].critical_elements)), "evidence": "THEORETICAL"} for k, v in caps.items()]
rk = rank_candidates(rows, [Objective("capacity"), Objective("critical", "minimize")])
print("1) battery shortlist:", [(t["id"], round(t["objectives"]["capacity"], 1)) for t in rk.table])
cands = enumerate_compositions(CandidateSpace(elements_allowed=["Li", "Fe", "Mn", "P", "O"], elements_required=["Li", "O"], max_atoms_per_formula=7))
print("2) generated Li–O candidates:", len(cands), "→ synthetic stability top:", sorted(((round(synthetic_property(c), 3), c.reduced_formula) for c in cands))[:3])
lr = molecular_energy_workflow(benchmark_molecule("lih"), active_space=(2, 2))
print("3) LiH (molecular fragment) VQE error vs exact:", f"{lr.errors['vqe_minus_exact']:.1e}", "Eh")
md = res.analyze(metrics=["msd"])["msd"].summary
print("4) argon reference MD diffusion:", f"{md['diffusion_cm2_per_s']:.2e} cm2/s")
print("5) all numbers above carry labels: THEORETICAL, SYNTHETIC, VARIATIONAL ESTIMATE, SIMULATED; none is a discovery claim")
```

*Verified output (executed at build, 0.09s):*

```text
1) battery shortlist: [('LFP', 169.9), ('LMO', 148.2), ('NMC811', 275.5), ('LCO', 273.8)]
2) generated Li–O candidates: 15 → synthetic stability top: [(-1.585, 'Li2O'), (-1.276, 'Li5PO'), (-1.253, 'LiMnO4')]
3) LiH (molecular fragment) VQE error vs exact: 8.5e-14 Eh
4) argon reference MD diffusion: 1.63e-05 cm2/s
5) all numbers above carry labels: THEORETICAL, SYNTHETIC, VARIATIONAL ESTIMATE, SIMULATED; none is a discovery claim
```

### 7.3 Commercial packaging (per product)

| Package | Contents | Notes |
|---|---|---|
| Community / Developer Core | Python SDKs, local simulators, reference engines, examples | NumPy-only install |
| Research | advanced algorithms (ADAPT, QSE, QPE resources), benchmarking, active learning, collaboration | academic licences |
| Professional | private data, model training, experiment planning, engine adapters | |
| Enterprise | private deployment, governance, HPC, audit, tenant isolation | platform fee separate from compute |
| Hardware integration | provider adapters once validated | QPU/HPC/third-party licences billed separately |

Prices are deliberately not stated: they must come from customer research and validated cost models, with software
fees separated from compute, hardware and data-licensing costs.

### 7.4 Roadmap (implemented → next)

| Phase | Quantum Chemistry | Materials Discovery | Molecular Simulation | Battery | Workflow |
|---|---|---|---|---|---|
| Done (v0.1) | integrals, SCF, MP2, FCI, mappings, VQE/ADAPT/QSE/QPE, resources | ontology, hull, ML, ranking, BO, domains | reference engine, OpenMM adapter, analysis, manifests | capacity, transport, SPM, data | spec, executor, PROV, replay, RO-Crate |
| Next | PySCF adapter, larger bases, Clifford tapering, Qiskit/PennyLane adapters | MP/OQMD connectors, structure models | GROMACS/LAMMPS, PLUMED, free energy | PyBaMM adapter, interfaces | Nextflow/CWL execution, SLURM submission, Studio |
| Later | hardware execution, error mitigation | lab automation, foundation models | QM/MM, ML potentials | degradation models | multi-tenant control plane |

### 7.5 Assessment checklist

- [ ] Derive RHF energy expression and implement the SCF loop (labs 11–20).
- [ ] Explain why VQE energies are upper bounds and when they are not useful evidence.
- [ ] Map a Hamiltonian with three encodings, taper it and prove spectral equivalence.
- [ ] Produce a resource estimate and list every assumption it depends on.
- [ ] Build a leakage-free validation of a property model and test its calibration.
- [ ] Rank candidates with uncertainty and hard constraints, then justify the ranking in writing.
- [ ] Run, analyse and reproduce an MD simulation with correct statistical errors.
- [ ] Connect a material property to a cell-level scenario and state what does *not* transfer.
- [ ] Package a workflow run as a validated research package.

*End of ZQL-39 master course. Continue with the 1,000-lab workbook.*
## Part 8 — Battery and Energy Materials in Depth

Part 5 introduced capacities, voltages, transport and cell scenarios. This part follows the full Product 4
specification:

- an evidence-labelled ontology
- chemistry domains
- electrode, electrolyte and interface research
- correlated transport
- degradation mechanisms
- battery-specific discovery and optimisation
- engine and data integration
- the SPMe cell model and its traceable material-to-cell mapping
- experimental data
- ML governance
- quantum integration

Every block below was executed when this course was built; the outputs are real.

### 8.1 Evidence, units and the battery ontology

A number without its provenance cannot be compared. Every value is a `Quantity` with a unit and an evidence kind:

| Evidence kind | Required with it |
|---|---|
| CALCULATED | a `MethodRecord` |
| PREDICTED | a `MethodRecord` |
| MEASURED | a source |
| LITERATURE | a source |
| ASSUMED | nothing extra; it is labelled as an assumption |

Materials are versioned: changing a composition or structure creates a new record linked to its parent, with a
reason. Nothing is altered silently.

```python
import sys
from quflow_battery.ontology import (Composition, Material, Quantity, MethodRecord, Conditions, HalfReaction,
                                     OntologyError, ENTITY_CATALOGUE)
lfp = Material("LFP", Composition.parse("LiFePO4"), role="cathode", chemistry="li_ion")
lfp.add_property(Quantity("specific_capacity", 169.9, "mAh/g", "CALCULATED", method=MethodRecord("analytic", "nF/3.6M")))
lfp.add_property(Quantity("specific_capacity", 160.0, "mAh/g", "MEASURED", source="coin cell, C/10, 25 °C (example)"))
for q in lfp.properties:
    print(q.label())
doped = lfp.revise(by="researcher", reason="10 % Mn substitution", composition=Composition.parse("LiFe0.9Mn0.1PO4"))
print("revision:", doped.formula, "parent:", doped.parent_id == lfp.material_id, "original unchanged:", lfp.formula)
try:
    Quantity("average_voltage", 3.4, "V", "CALCULATED")
except OntologyError as e:
    print("refused:", e)
print("half-reaction FePO4 + Li+ + e- -> LiFePO4:", HalfReaction({"FePO4": 1, "Li+": 1}, {"LiFePO4": 1}, 1).validate() or "balanced")
print("conditions comparable?", Conditions(temperature_K=298, c_rate=0.1).compatible_with(Conditions(temperature_K=318, c_rate=1.0)))
print("ontology groups:", list(ENTITY_CATALOGUE))
```

*Verified output (executed at build, 0.09s):*

```text
specific_capacity = 169.9 mAh/g [CALCULATED]
specific_capacity = 160 mAh/g [MEASURED]
revision: LiMn0.1Fe0.9PO4 parent: True original unchanged: LiFePO4
refused: average_voltage: a CALCULATED value needs a MethodRecord (guardrail 7)
half-reaction FePO4 + Li+ + e- -> LiFePO4: balanced
conditions comparable? ['temperature differs (298 K vs 318 K)', 'C-rate differs (0.1 vs 1.0)']
ontology groups: ['§6.1 core material', '§6.2 electrochemical', '§6.3 research']
```

### 8.2 Chemistry domains: no mechanism carries over by default

Li-ion, Na-ion, solid-state, Li–S, metal–air, flow and the multivalent chemistries each have their own:

- working ion
- material families
- storage mechanisms
- degradation keys
- workflow maturity

A model built for one chemistry needs explicit evidence before it is used for another.

```python
from quflow_battery.chemistries import coverage_matrix, check_transfer, describe
for row in coverage_matrix():
    print(f"{row['chemistry']:42s} {row['working_ion']:12s} maturity={row['maturity']:16s} interfaces={row['interfaces']}")
print(check_transfer("li_ion", "na_ion", "graphite anode model")["note"])
print("Na-ion caveats:", describe("na_ion")["caveats"])
```

*Verified output (executed at build, 0.01s):*

```text
Lithium-ion                                Li+          maturity=supported        interfaces=partial
Sodium-ion                                 Na+          maturity=supported        interfaces=partial
Solid-state                                Li+ (or Na+) maturity=partial          interfaces=partial
Lithium–sulfur                             Li+          maturity=partial          interfaces=partial
Metal–air (Li–O2, Zn–air)                  Li+ / Zn2+   maturity=research_preview interfaces=catalogued
Redox-flow (vanadium, organic, aqueous)    H+ / redox species maturity=partial          interfaces=catalogued
Na–S, Zn, Mg, Ca, multivalent, supercapacitor materials various      maturity=catalogued       interfaces=catalogued
graphite anode model was established for Lithium-ion; Sodium-ion has a different working ion (Na+) and mechanisms ['intercalation', 'adsorption + pore filling (hard carbon)']. Provide validation evidence before use.
Na-ion caveats: ('graphite does not intercalate Na appreciably in carbonate electrolytes — use hard carbon', 'hard-carbon capacity depends on microstructure and is not a formula property')
```

### 8.3 Electrodes: capacity, reaction voltages and honest comparison

**Theoretical capacity.** $Q=\frac{nF}{3.6M}$ (mAh/g) for $n$ electrons per formula unit of the stated reaction.

**Voltage.** For a balanced cell reaction with $n$ electrons, $V=-\Delta G/(nF)$. With 0 K total energies,
$\Delta G\approx\Delta E$.

**References.** A voltage is only meaningful against a reference electrode. Li/Li⁺ is −3.04 V vs SHE.

**Charge neutrality and mixed valence.** Checking charge neutrality with one integer oxidation state per element
wrongly rejects compounds such as LiMn₂O₄, where Mn is 3.5+ on average. The battery layer therefore lets transition
metals take an average oxidation state between their common states. Main-group elements stay discrete, so LiAlPO₄
is still rejected.

**No universal score.** There is no universal "best electrode". A comparison needs a stated application, its
weights and its constraints.

```python
from quflow_battery.electrochem import REGISTRY
from quflow_battery.electrodes import (capacity_analysis, ComparisonSpec, compare_electrodes, registry_rows,
                                       convert_potential, ElectrodeError)
from quflow_battery.discovery import _validity
from quflow_materials_discovery.optimization import Objective, Constraint
r = capacity_analysis("LiFePO4", 1, reaction="FePO4 + Li+ + e- -> LiFePO4", utilisation=0.95,
                      measured_mAh_g=160, measured_source="example cell")
print(r["theoretical"], "|", r["label"]); print("measured/theoretical:", round(r["measured_over_theoretical"], 3))
for f in ("LiMn2O4", "LiNi0.333Mn0.333Co0.333O2", "LiAlPO4"):
    v = _validity(Composition.parse(f)); print(f"{f:28s} balanced={v['charge_balanced']}  basis={v['basis']}")
print("3.4 V vs Li/Li+ =", round(convert_potential(3.4, "Li/Li+", "SHE"), 2), "V vs SHE")
rows = registry_rows(["LFP", "NMC811", "LMO", "LCO"], average_voltage={"LFP": 3.4, "NMC811": 3.7, "LMO": 4.0, "LCO": 3.9})
for x in rows: x["average_voltage_evidence"] = "LITERATURE"
spec = ComparisonSpec("long-life stationary storage", [Objective("specific_capacity", weight=1), Objective("average_voltage", weight=0.5)],
                      [Constraint("average_voltage", upper=3.8)])
for x in compare_electrodes(rows, spec)["ranking"]:
    print(x["rank"], x["id"], "feasible" if x["feasible"] else "violates constraint", x["evidence"])
try:
    ComparisonSpec("any", [])
except ElectrodeError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.02s):*

```text
specific_capacity = 169.893 mAh/g [CALCULATED] | THEORETICAL — not a measured capacity (guardrail 1)
measured/theoretical: 0.942
LiMn2O4                      balanced=True  basis=mixed valence (transition-metal average)
LiNi0.333Mn0.333Co0.333O2    balanced=True  basis=mixed valence (transition-metal average)
LiAlPO4                      balanced=False  basis=no neutral assignment
3.4 V vs Li/Li+ = 0.36 V vs SHE
1 NMC811 feasible {'specific_capacity': 'CALCULATED', 'average_voltage': 'LITERATURE'}
2 LFP feasible {'specific_capacity': 'CALCULATED', 'average_voltage': 'LITERATURE'}
3 LCO violates constraint {'specific_capacity': 'CALCULATED', 'average_voltage': 'LITERATURE'}
4 LMO violates constraint {'specific_capacity': 'CALCULATED', 'average_voltage': 'LITERATURE'}
refused: no objectives given — there is no universal material score
```

### 8.4 Electrolytes: composition, solvation and correlated conductivity

**Composition.**

- Molarity and molality differ by the solution density, which must be measured.
- An electrolyte is "high-concentration" when few free solvent molecules remain (solvent:salt ≲ 3).
- Localised high-concentration electrolytes dilute such clusters with a non-solvating diluent.

**Solvation and ion pairing.** The first-shell coordination number is the integral of g(r) up to its first minimum.
Ion pairs are classed by how many anions sit in the cation's first shell:

| Class | Anions in the first shell |
|---|---|
| SSIP (solvent-separated ion pair) | 0 |
| CIP (contact ion pair) | 1 |
| AGG (aggregate) | ≥ 2 |

**Conductivity.** The collective Einstein–Helfand conductivity includes the ion–ion correlations that
Nernst–Einstein ignores:

$$\sigma=\lim_{t\to\infty}\frac{\langle|\sum_iq_i\Delta\mathbf r_i(t)|^2\rangle}{6Vk_BT\,t},\qquad H=\sigma_{NE}/\sigma.$$

**Haven ratio.** A Haven ratio H > 1 means the correlations reduce conductivity, for example through ion pairing.

```python
import numpy as np
from quflow_battery.electrolytes import (composition_summary, ideal_mixture_estimate, einstein_helfand_conductivity,
                                         haven_ratio, redox_indicators, arrhenius_conductivity, SOLVENTS)
from quflow_battery.ontology import ElectrolyteSpec
lp30 = ElectrolyteSpec("1 M LiPF6 EC:DMC 1:1", "liquid", {"EC": 0.5, "DMC": 0.5}, salts={"LiPF6": 1.0})
c = composition_summary(lp30)
print("regime:", c["regime"]["regime"], "| solvent:salt =", round(c["solvent_to_salt_molar_ratio"], 1), "| molality:", c["molality_mol_kg"])
print(ideal_mixture_estimate(lp30)["viscosity_mPa_s"], "| source:", SOLVENTS["EC"].source[:22], "…")
rng = np.random.default_rng(0); n = 48
X = np.cumsum(rng.normal(0, 1, (3000, 2 * n, 3)) * np.sqrt(2 * 0.1), axis=0)
eh = einstein_helfand_conductivity(X, np.r_[np.ones(n), -np.ones(n)], 30.0 ** 3, 300.0, 1.0, fit=(0.05, 0.5))
sigma_ne = (2 * n / (30e-10) ** 3) * (1.602176634e-19) ** 2 * (0.1e-20 / 1e-12) / (1.380649e-23 * 300)
print(f"collective σ = {eh['sigma_S_cm']:.3e} S/cm | NE σ = {sigma_ne / 100:.3e} S/cm | Haven = {haven_ratio(sigma_ne, eh['sigma_S_m'])['haven_ratio']:.2f} (≈1 for uncorrelated walkers, within the statistical error of the collective estimator)")
print(redox_indicators(10.4, 0.6, method="example adiabatic IE/EA")["label"][:80], "…")
T = np.array([260, 290, 320, 350.0]); fit = arrhenius_conductivity(T, 5e2 * np.exp(-0.35 / (8.617e-5 * T)) / T)
print("solid electrolyte Ea =", round(fit["Ea_eV"], 3), "eV")
```

*Verified output (executed at build, 0.34s):*

```text
regime: conventional | solvent:salt = 13.4 | molality: needs measured solution density
viscosity = 1.13533 mPa s [PREDICTED] | source: K. Xu, Chem. Rev. 104  …
collective σ = 1.845e-01 S/cm | NE σ = 2.204e-01 S/cm | Haven = 1.19 (≈1 for uncorrelated walkers, within the statistical error of the collective estimator)
molecular indicator — not the electrolyte's electrochemical window; HOMO/LUMO en …
solid electrolyte Ea = 0.35 eV
```

### 8.5 Interfaces: matching, reactions and electrochemical windows

**Lattice matching.** Coincidence supercells match two surfaces with minimal strain.

**Chemical compatibility.** This uses the pseudo-binary method (Richards et al. 2016). For a mixture
$xA+(1-x)B$:

$$\Delta E(x)=E_\mathrm{hull}(x)-[xE_A+(1-x)E_B].$$

A negative minimum means a driving force for an interfacial reaction.

**Electrochemical stability.** This uses the grand potential with respect to a Li reservoir (Zhu, He & Mo 2015).
At potential $V$ vs Li/Li⁺:

- the Li chemical potential is $\mu_\mathrm{Li}=\mu^\circ_\mathrm{Li}-eV$;
- phases compete through $\Phi=E-\mu_\mathrm{Li}N_\mathrm{Li}$.

**Caveat.** Both are thermodynamic statements: kinetic passivation can widen practical windows, and phases missing
from the set can hide reactions.

```python
from quflow_materials_discovery.screening import Phase
from quflow_battery.interfaces import (Lattice2D, lattice_match, electrochemical_window, pseudo_binary_reaction,
                                       interphase_components, recommend_methods, debye_length)
m = lattice_match(Lattice2D(2.82, 2.82, 120), Lattice2D(3.9, 3.9, 120), 8, 0.05)[0]
print("best coincidence cell:", m["multiplicity_A"], "×A /", m["multiplicity_B"], "×B, strain", round(m["max_abs_strain"], 4))
ph = [Phase("LiCl", Composition.parse("LiCl"), -1.0, "ILLUSTRATIVE"), Phase("Li3Cl", Composition({"Li": 3, "Cl": 1}), -0.8, "ILLUSTRATIVE")]
w = electrochemical_window(ph, Phase("LiCl2", Composition({"Li": 1, "Cl": 2}), -0.7, "ILLUSTRATIVE"), "Li", (0, 5), 501, source="ILLUSTRATIVE")
print("window:", w["window_V"], "| reduced to:", w["reduction_products_below"]["products"], "| oxidised to:", w["oxidation_products_above"]["products"])
A, B = Phase("Li2O", Composition.parse("Li2O"), -2.07, "ILLUSTRATIVE"), Phase("P2O5", Composition.parse("P2O5"), -2.3, "ILLUSTRATIVE")
rx = pseudo_binary_reaction([Phase("Li3PO4", Composition.parse("Li3PO4"), -2.6, "ILLUSTRATIVE")], A, B, 21, "ILLUSTRATIVE")
print("Li2O|P2O5 reaction:", round(rx["min_reaction_energy_eV_atom"], 3), "eV/atom →", rx["products_at_min"])
print("established Li-ion SEI components:", [c["formula"] for c in interphase_components("li_ion", "SEI", "established")])
print("methods for SEI questions:", [x["method"] for x in recommend_methods("SEI formation")][:3])
print("Debye length, 1 mM 1:1 in εr=10:", round(debye_length({1: 1.0, -1: 1.0}, 10)["debye_length_nm"], 2), "nm")
```

*Verified output (executed at build, 0.77s):*

```text
best coincidence cell: 7 ×A / 4 ×B, strain 0.0435
window: (1.9000000000000001, 2.1) | reduced to: [('LiCl', 1.0)] | oxidised to: [('Cl (element)', 1.0)]
Li2O|P2O5 reaction: -0.42 eV/atom → [('Li3PO4', 0.9777777777777782), ('P2O5', 0.022222222222222105)]
established Li-ion SEI components: ['LiF', 'Li2CO3', 'Li2O', 'C4H4Li2O6', 'ROCO2Li', 'LixPOyFz', 'LiOH']
methods for SEI questions: ['AIMD', 'reactive MD (ReaxFF)', 'ML interatomic potentials']
Debye length, 1 mM 1:1 in εr=10: 3.43 nm
```

### 8.6 Transport in depth: saddles, tensors and correlation

**Barrier.** The climbing-image NEB converges exactly to the saddle point, so
$E_m=E_\mathrm{saddle}-E_\mathrm{initial}$. The record exposes all three configurations.

**Dimer method.** It finds a saddle without knowing the final state.

**Anisotropy.** Layered and one-dimensional conductors need the full tensor
$D_{ab}=\tfrac12\,\mathrm{d}\langle\Delta r_a\Delta r_b\rangle/\mathrm{d}t$. The estimate here averages over many time
origins.

**Correlation.** Vacancy-mediated tracer diffusion is correlated, which the correlation factor $f$ captures.

```python
from quflow_battery.transport import (nudged_elastic_band, migration_barrier, dimer_saddle, muller_brown,
                                     periodic_landscape, Trajectory, diffusion_tensor, kmc_vacancy_diffusion)
mb = migration_barrier(nudged_elastic_band(muller_brown, [-0.558, 1.442], [-0.050, 0.467], n_images=11, step=1e-4, ftol=0.5, max_iter=8000))
print(f"Müller–Brown A→B: E_m = {mb.E_migration_eV:.3f} (published 106.035), TS {mb.transition_state.round(3).tolist()}, {mb.method}")
d = dimer_saddle(muller_brown, [0.15, 0.35], [1, -1], step=0.005, ftol=0.01)
print("dimer saddle:", [round(x, 3) for x in d["saddle"]], round(d["energy"], 3), "(published −72.249)")
rng = np.random.default_rng(1); D = np.array([1.0, 0.25, 0.05])
tr = Trajectory(np.arange(3000) * 1e-12, np.cumsum(rng.normal(0, 1, (3000, 200, 3)) * np.sqrt(2 * D), axis=0), 300, "synthetic")
t = diffusion_tensor(tr)
print("diagonal D (cm²/s):", [f"{x:.2e}" for x in np.diag(t["D_tensor_cm2_s"])], "| anisotropy", round(t["anisotropy_max_over_min"], 1))
print("vacancy correlation factor f =", round(kmc_vacancy_diffusion(10, 1, 0.3, 600, 60000, seed=3)["correlation_factor_f"], 3), "(simple cubic 0.653)")
```

*Verified output (executed at build, 31.68s):*

```text
Müller–Brown A→B: E_m = 106.035 (published 106.035), TS [-0.821, 0.625], CI-NEB
dimer saddle: [0.212, 0.293] -72.249 (published −72.249)
diagonal D (cm²/s): ['9.36e-05', '2.66e-05', '5.21e-06'] | anisotropy 18.0
vacancy correlation factor f = 0.661 (simple cubic 0.653)
```

### 8.7 Degradation: mechanisms, mechanics and evidence

The library records 27 mechanisms. Each has:

- its category, chemistry and material classes;
- experimental and computational evidence;
- the conditions where it applies;
- observable signatures;
- limitations and references;
- whether it is *established*, *supported* or only *proposed*.

**Mechanical indicators** come from the elastic tensor:

- Voigt–Reuss–Hill moduli;
- the Pugh ratio B/G (above about 1.75 suggests ductile-like behaviour);
- the universal anisotropy index $A^U=5G_V/G_R+B_V/B_R-6$;
- Born stability.

**Signatures in data** are matched only as "consistent with". A matched pathway is not proof that it dominates a
real cell.

```python
from quflow_battery.degradation import (mechanisms, elastic_moduli, observed_signatures, consistent_mechanisms,
                                        defect_formation_energy, defect_concentration)
print("Li-ion mechanisms by status:", {s: len(mechanisms("li_ion", status=s)) for s in ("established", "supported", "proposed")})
C = np.zeros((6, 6)); C[:3, :3] = 61.0; np.fill_diagonal(C[:3, :3], 107.0); C[3, 3] = C[4, 4] = C[5, 5] = 28.0
em = elastic_moduli(C)
print(f"Al-like tensor: B={em['B_VRH_GPa']:.1f} GPa G={em['G_VRH_GPa']:.1f} GPa ν={em['poisson']:.3f} → {em['ductility_indicator']}")
cyc = np.arange(1, 501); sig = observed_signatures(cyc, 3 - 0.02 * np.sqrt(cyc), ce=np.full(500, 0.998))
hits = consistent_mechanisms(sig["flags"], "li_ion", "graphite")
print("signatures:", {k: v for k, v in sig["flags"].items() if v}, "→", [h["mechanism"] for h in hits])
print(hits[0]["statement"])
ef = defect_formation_energy(-96.0, -103.0, {"O": -1}, {"O": -4.9}, method="example PBE+U supercell (ILLUSTRATIVE energies)")
print("O-vacancy E_f =", round(ef["E_formation_eV"], 2), "eV; site fraction at 1000 K:", f"{defect_concentration(ef['E_formation_eV'], 1000, 1e22)['site_fraction']:.2e}")
print("negative E_f is not given a concentration:", defect_concentration(-0.4, 1000, 1e22)["warning"][:60], "…")
```

*Verified output (executed at build, 0.01s):*

```text
Li-ion mechanisms by status: {'established': 8, 'supported': 2, 'proposed': 0}
Al-like tensor: B=76.3 GPa G=25.9 GPa ν=0.348 → ductile-like (B/G > 1.75)
signatures: {'sqrt_time_fade': True, 'ce_below_99_9': True} → ['sei_growth']
observations are CONSISTENT WITH this mechanism; this does not establish that it dominates real-cell degradation (guardrail 14)
O-vacancy E_f = 2.1 eV; site fraction at 1000 K: 2.61e-11
negative E_f is not given a concentration: E_f ≤ 0: the host is unstable against this defect at the sta …
```

### 8.8 Battery discovery, prioritisation and optimisation

**Candidates.** Generated substitutions keep invalid compositions and mark them rather than dropping them. When a
substitution introduces a redox-inactive element, the capacity is flagged as an upper bound.

**Prioritising experiments.** Candidates are scored on:

- the expected information gain, $\tfrac12\ln(1+\sigma^2/\sigma_n^2)$;
- the probability of meeting the target;
- novelty, availability and feasibility;

all divided by cost, with a knapsack over the budget.

**Optimisation.** The battery optimisers state their variables, objectives and constraints. Every recommendation
comes with an explanation of why it was selected, what it addresses and what remains uncertain.

```python
from quflow_battery.discovery import generate_candidates, rank, prioritise_experiments, PrioritisationWeights, element_availability
from quflow_battery.optimisation import Problem, Variable, PropertyModel, Goal, Limit, solve
cs = generate_candidates("LiFePO4", substitutions_spec={"Fe": ["Mn", "Co", "Al"]}, fractions=(0.5, 1.0), electrons=1)
for c, v in zip(cs, [3.4, 3.7, 4.1, 4.8, 3.8, 3.0, 3.5]):
    c.add(Quantity("average_voltage", v, "V", "PREDICTED", uncertainty=0.1, method=MethodRecord("ML", "example model")))
rk = rank(cs, [Objective("specific_capacity"), Objective("average_voltage")])
print("ranked:", [x["formula"] for x in rk["ranking"]], "| excluded invalid:", [x["formula"] for x in rk["excluded_invalid"]])
print("Al limitation:", next(c.limitations for c in cs if c.formula == "LiAlPO4")[0][:70], "…")
p = prioritise_experiments([{"id": "A", "mean": 3.6, "std": 0.3, "cost": 2}, {"id": "B", "mean": 3.9, "std": 0.05, "cost": 1},
                            {"id": "C", "mean": 3.2, "std": 0.6, "cost": 1}], 3.7, True, 0.05, PrioritisationWeights(), budget=2)
print("test next:", p["batch_within_budget"]["selected"], "|", p["statement"])
print("availability (not supply risk):", element_availability("LiNi0.8Mn0.1Co0.1O2", ["Co"])["scarcest_element"])
cost = PropertyModel("cost", lambda x: 5 * x[0] + 3 * x[1], "ASSUMED", "example price index", linear=([5, 3], 0))
eps = PropertyModel("eps", lambda x: 89.8 * x[0] + 3.1 * x[1], "ASSUMED", "linear mixing", linear=([89.8, 3.1], 0))
prob = Problem([Variable("EC", "electrolyte_composition", 0, 1), Variable("DMC", "electrolyte_composition", 0, 1)],
               {"cost": cost, "eps": eps}, [Goal("cost", "material_cost", "min")], [Limit("eps", lower=30)], equality=[([1, 1], 1)])
sol = solve(prob, "linear")
print("cost-minimal blend:", {k: round(v, 3) for k, v in sol["x"].items()}, "| binding:", sol["explanation"]["constraints"][0]["binding"])
print(sol["explanation"]["statement"])
```

*Verified output (executed at build, 1.34s):*

```text
ranked: ['LiMnPO4', 'LiFe0.5Co0.5PO4', 'LiMn0.5Fe0.5PO4', 'LiFePO4', 'LiCoPO4'] | excluded invalid: ['LiAl0.5Fe0.5PO4', 'LiAlPO4']
Al limitation: capacity assumes n=1 e⁻/f.u.; ['Al'] is redox-inactive here, so the tr …
test next: ['B', 'C'] | a recommendation to test, not a prediction of success; nothing here is validated
availability (not supply risk): Li
cost-minimal blend: {'EC': 0.31, 'DMC': 0.69} | binding: True
a recommendation for testing — not a guaranteed superior material (guardrail 22)
```

### 8.9 Engines and external data

**Engine registry.** Each engine records its licence, capabilities, integration boundary and *detected* installation.

**Quantum ESPRESSO.** Inputs are generated and outputs parsed, but pseudopotentials must be chosen explicitly.

**VASP.** Inputs are generated, but POTCAR files are never produced, because they are licensed.

**Materials Project and OPTIMADE.** These connectors:

- require the user's API key;
- respect rate limits;
- keep the source identifier, retrieval date, licence and attribution;
- append snapshots without ever overwriting them.

```python
from quflow_battery.engines import engine_matrix, qe_input, QESettings, CrystalInput, parse_qe_output, MaterialsProjectConnector, EngineError
print("installed engines here:", [e["key"] for e in engine_matrix() if e["installed"]] or "none of the external ones")
cell = CrystalInput(np.eye(3) * 4.03, ["Li", "F"], [[0, 0, 0], [0.5, 0.5, 0.5]], "LiF example")
print(qe_input(cell, QESettings("relax", pseudopotentials={"Li": "li.upf", "F": "f.upf"})).splitlines()[1])
print(parse_qe_output("!    total energy  =  -50.1 Ry\n convergence has been achieved\n JOB DONE.")["status"])
try:
    MaterialsProjectConnector(api_key=None).summary("LiFePO4") if not __import__("os").environ.get("MP_API_KEY") else None
except EngineError as e:
    print("no request made:", str(e)[:60])
```

*Verified output (executed at build, 0.02s):*

```text
installed engines here: none of the external ones
  calculation = 'relax'
succeeded
no request made: no Materials Project API key (set MP_API_KEY) — no request w
```

### 8.10 Cells: SPMe and the material-to-cell map

**SPMe.** This adds electrolyte diffusion across the negative electrode, separator and positive electrode to the
single-particle model:

$$\varepsilon\partial_tc_e=\partial_x(D_e\varepsilon^{b}\partial_xc_e)+(1-t_+)j/F,$$

plus a concentration overpotential $\frac{2RT}{F}(1-t_+)\ln\frac{c_{e,p}}{c_{e,n}}$ and an electrolyte ohmic drop. It
is solved implicitly, so lithium is conserved to machine precision.

**Material-to-cell map.** This table states which material property may set which model parameter:

| Kind | Example | Treatment |
|---|---|---|
| Direct | particle d50 → particle radius | applied automatically |
| Derived | capacity + density → $c_\max$ | applied automatically |
| Indirect | migration barrier → solid diffusivity (order of magnitude only) | applied only on explicit request |

```python
from quflow_battery.cell import illustrative_cell, spm_discharge
from quflow_battery.cell_integration import ElectrolyteParams, spme_discharge, sensitivity_to_material, mapping_table, model_families
cell = illustrative_cell()
for cr in (0.5, 2.0):
    a, b = spm_discharge(cell, cr), spme_discharge(cell, ElectrolyteParams(), cr)
    print(f"{cr} C: SPM {a.delivered_Ah:.4f} Ah | SPMe {b.capacity_Ah[-1]:.4f} Ah | η_conc {b.overpotentials['concentration_V'][-1]:+.4f} V | η_ohm {b.overpotentials['ohmic_V'][-1]:+.4f} V")
s = sensitivity_to_material(cell, "positive", "diffusivity_m2_s", (2.0,), 2.0)
print("elasticity of delivered capacity to cathode diffusivity:", round(s["rows"][0]["elasticity"], 3))
print("mapping kinds:", sorted({m["kind"] for m in mapping_table()}), "| DFN:", model_families()[3]["status"])
```

*Verified output (executed at build, 2.14s):*

```text
0.5 C: SPM 2.8056 Ah | SPMe 2.7973 Ah | η_conc -0.0040 V | η_ohm -0.0208 V
2.0 C: SPM 2.4789 Ah | SPMe 2.4252 Ah | η_conc -0.0165 V | η_ohm -0.0831 V
elasticity of delivered capacity to cathode diffusivity: 0.052
mapping kinds: ['derived', 'direct', 'indirect'] | DFN: requires PyBaMM (not installed)
```

### 8.11 Experimental data and ML governance

**Experimental data.**

- **Ingestion** uses explicit instrument column profiles with unit conversion. A metadata schema rejects datasets
  missing required fields.
- **Cyclic voltammetry** uses Randles–Ševčík: $i_p=0.4463\,nFAC\sqrt{nFvD/RT}$.
- **GITT** uses Weppner–Huggins: $D=\frac{4}{\pi\tau}(\frac{mV_M}{MS})^2(\frac{\Delta E_s}{\Delta E_t})^2$.
- **Calibration** is checked by interval coverage, with replicates tested by Grubbs.

**ML governance.**

- A model can only be registered with a complete model card.
- Validation must go beyond random splits: grouped by composition, structure or time.
- Predictions outside the applicability domain, or for another chemistry, are refused unless explicitly allowed.
- Confidential training data needs authorisation.

```python
from quflow_battery.experiments import ingest_csv, randles_sevcik_diffusion, replicate_statistics
from quflow_battery.battery_ml import composition_features, leakage_report, KNNRegression
md = {"cell_chemistry": "LFP/graphite", "cell_format": "coin", "temperature_K": 298.15, "data_source": "example", "measurement_type": "cycling"}
ds = ingest_csv("time/s,Ewe/V,I/mA\n0,3.4,100\n10,3.3,100\n", md, profile="biologic_like")
print("canonical columns:", sorted(ds.columns), "| current:", ds.columns["current_A"].tolist(), ds.units["current_A"])
k = 0.4463 * 96485.33 * 1e-6 * np.sqrt(96485.33 / (8.314 * 298.15)); v = np.array([0.001, 0.005, 0.01])
print("Randles–Ševčík D =", f"{randles_sevcik_diffusion(k * np.sqrt(v * 1e-8), v, 1, 1.0, 1e-6)['D_cm2_s']:.2e}", "cm²/s (input 1e-8)")
print("Grubbs outlier index:", replicate_statistics([1.0, 1.02, 0.98, 1.01, 1.5])["outlier_index"])
fams = {"Li-Fe-P-O": ["LiFePO4", "LiFe0.9PO4", "Li0.9FePO4", "LiFe0.95PO4"], "Li-Mn-O": ["LiMn2O4", "LiMn1.9O4", "Li1.1Mn2O4", "LiMn1.95O4"],
        "Li-Co-O": ["LiCoO2", "Li0.9CoO2", "LiCo0.95O2", "LiCoO1.95"], "Li-Ni-O": ["LiNiO2", "Li0.9NiO2", "LiNi0.95O2", "LiNiO1.98"],
        "Na-Fe-P-O": ["NaFePO4", "Na0.9FePO4", "NaFe0.95PO4", "NaFePO3.9"], "Li-Ti-O": ["Li4Ti5O12", "Li4.1Ti5O12", "Li3.9Ti5O12", "Li4Ti4.9O12"]}
rng = np.random.default_rng(0); off = {k_: rng.normal(0, 1) for k_ in fams}
F = [f for v_ in fams.values() for f in v_]; y = np.array([off[k_] + 0.05 * rng.normal() for k_, v_ in fams.items() for f in v_])
rep = leakage_report(lambda: KNNRegression(), composition_features(F)[0], y, F, k=3)
print(f"random-CV MAE {rep['random_cv_mae']:.3f} vs grouped-CV MAE {rep['grouped_cv_mae']:.3f} → {rep['verdict']}")
```

*Verified output (executed at build, 1.69s):*

```text
canonical columns: ['current_A', 'time_s', 'voltage_V'] | current: [0.1, 0.1] A
Randles–Ševčík D = 1.00e-08 cm²/s (input 1e-8)
Grubbs outlier index: 4
random-CV MAE 0.253 vs grouped-CV MAE 0.432 → random-split error understates out-of-family error — report grouped CV
```

### 8.12 Quantum integration and the guardrails

The quantum pathway is optional.

**What it computes:**

- ΔSCF ionisation energies, as molecular indicators that are not redox potentials;
- VQE energies, always shown next to FCI in the same active space;
- Hubbard-chain references, from exact diagonalisation;
- resource estimates, as projections from stated assumptions.

**Benefit claims.** A quantum benefit can be stated only when:

- a classical benchmark of the same metric exists;
- the quantum result is better beyond 2σ;
- the quantum runs were reproduced.

```python
from quflow_battery.quantum import molecule, vqe_vs_classical, hubbard_chain, assess_quantum_benefit, SAFEGUARDS
h2 = molecule(["H", "H"], [[0, 0, 0], [0, 0, 0.7414]])
v = vqe_vs_classical(h2)
print(f"H2: RHF {v['results_Ha']['rhf_total']:.5f}  VQE {v['results_Ha']['vqe_total']:.5f}  FCI {v['results_Ha']['exact_in_active_space']:.5f} Ha")
print("two-site Hubbard U=4t:", round(hubbard_chain(2, 1.0, 4.0)["ground_energy"], 5), "(exact (U−√(U²+16t²))/2 = −0.82843)")
print(assess_quantum_benefit("energy error", {"value": 1e-3}, None))
print(len(SAFEGUARDS), "safeguards, e.g.:", SAFEGUARDS[1])
```

*Verified output (executed at build, 0.06s):*

```text
H2: RHF -1.11668  VQE -1.13727  FCI -1.13727 Ha
two-site Hubbard U=4t: -0.82843 (exact (U−√(U²+16t²))/2 = −0.82843)
{'benefit_claimed': False, 'reason': 'no classical benchmark supplied (guardrail 20)'}
6 safeguards, e.g.: a quantum energy estimate does not establish practical battery performance
```

### 8.13 What this part does not claim

- **No real-material predictions.** No performance figure in this part describes a real material. Energies labelled
  ILLUSTRATIVE and data labelled SYNTHETIC exercise the methods.
- **Engines not installed here:**
  - PyBaMM (DFN/P2D models);
  - DFT and AIMD engines (Quantum ESPRESSO, VASP, CP2K);
  - MLIP libraries.

  The SDK's adapters for them refuse rather than substitute.
- **Supporting artefacts:**
  - the validation suite (`quflow_battery.validation.run_validation`, 25 checks);
  - the nine reference projects (`quflow_battery.reference_projects`);
  - the deliverables (`quflow-battery-materials/docs/DELIVERABLES.md`).
## Part 9 — The Molecular Simulation Platform: Free Energies, Execution, Storage, Governance and Validation

Part 4 ran a governed simulation. This part covers what turns the simulation SDK into an enterprise platform
(Product 3, §8 and §17–§30):

- free energies behind a reliability gate;
- a background execution service with cost estimates and approvals;
- chunked, verifiable trajectory storage;
- tamper-evident manifests;
- organisation-aware access control and keys;
- encryption at rest;
- the validation benchmarks;
- the Studio.

### 9.1 Free energies are estimates with a reliability gate

The estimators are FEP, BAR, MBAR, TI and WHAM.

- **FEP (Zwanzig):** $\Delta F=-k_BT\ln\langle e^{-\Delta U/k_BT}\rangle_0$.
- **BAR:** the maximum-likelihood combination of forward and reverse work.
- **MBAR:** generalises BAR to $K$ states through self-consistent equations for the free energies $f_k$.

**Reliability gate.** Every estimate is checked for:

- uncertainty (computed with the statistical inefficiency);
- phase-space overlap;
- forward/reverse agreement;
- effective sample size.

An unconverged result is returned with `reliable = False` and its reasons. It is never reported as a reliable
number.

```python
import numpy as np
from quflow_molsim.methods.free_energy import fep, bar
rng = np.random.default_rng(7)
# Two harmonic states with exact ΔF = ½ kT ln(k1/k0) (k0 = 1, k1 = 4) → 0.6931 kT
x0 = rng.normal(0, 1, 4000); x1 = rng.normal(0, 0.5, 4000)
wF = 0.5 * (4 - 1) * x0 ** 2            # U1 − U0 on samples of state 0
wR = -0.5 * (4 - 1) * x1 ** 2           # U0 − U1 on samples of state 1
est = bar(wF, wR)
print(f"BAR ΔF = {est.value:.4f} ± {est.uncertainty:.4f} kT (exact 0.6931) | reliable: {est.reliable}")
poor = fep(wF[:30])
print(f"FEP on 30 samples: {poor.value:.3f} ± {poor.uncertainty:.3f} kT | reliable: {poor.reliable} | reasons: {poor.reasons}")
assert abs(est.value - 0.5 * np.log(4)) < 0.05
```

*Verified output (executed at build, 0.02s):*

```text
BAR ΔF = 0.6835 ± 0.0096 kT (exact 0.6931) | reliable: True
FEP on 30 samples: 0.514 ± 0.116 kT | reliable: False | reasons: ['only 29 effective samples in some state']
```

### 9.2 Execution never happens inside a request

The execution service runs every job on background workers, in this order:

1. **Validate** the job.
2. **Estimate** its cost from a short measured probe.
3. **Approve:** jobs above the approval threshold wait in `awaiting_approval` until someone approves them.
4. **Queue** the job.
5. **Allocate** CPU/GPU slots and run it, recording progress, checkpoints and artefacts.
6. **Capture** failures with their causes.

REST returns 202 with a queued job; the CLI waits explicitly because the CLI process is the execution host.

**HPC.** Slurm, PBS and Kubernetes specifications are generated. Actual submission requires the scheduler client and
is refused without it.

```python
import tempfile, time
from quflow_molsim.execution import ExecutionService, detect_targets, slurm_script
svc = ExecutionService(tempfile.mkdtemp(prefix="zql39_exec_"), cpu_slots=2)
job = svc.submit_callable("demo.sum", lambda j: sum(range(1_000_000)))
done = svc.wait(job.id, timeout=30)
print("job:", done.status, done.result, "| log:", done.logs[:3])
print("slot usage:", svc.usage())
print("execution targets detected:", [t.get("target", t) for t in detect_targets()][:4])
print(slurm_script("md-argon", "python run.py", cpus_per_task=8, walltime="02:00:00").splitlines()[:6])
```

*Verified output (executed at build, 0.07s):*

```text
job: succeeded 499999500000 | log: ['23:48:09 queued', '23:48:09 running', '23:48:09 succeeded']
slot usage: {'slots': {'cpu': 2, 'gpu': 0}, 'in_use': {'cpu': 0, 'gpu': 0}, 'jobs': {'queued': 0, 'running': 0, 'succeeded': 1, 'failed': 0, 'cancelled': 0, 'awaiting_approval': 0}}
execution targets detected: ['local_workstation', 'local_gpu', 'cloud_cpu', 'cloud_gpu']
['#!/bin/bash', '#SBATCH --job-name=md-argon', '#SBATCH --partition=compute', '#SBATCH --nodes=1', '#SBATCH --ntasks=1', '#SBATCH --cpus-per-task=8']
```

### 9.3 Trajectories, checkpoints and immutable manifests

- **Trajectory store.** Frames are written in compressed, indexed chunks. A selection of frames and atoms is read
  without loading everything, and every chunk is hash-verified. Retention can thin old frames, and every thinning is
  recorded.
- **Checkpoints.** These are rotated.
- **Manifests.** These are write-once, with each one recording the SHA-256 of its predecessor. Changing any earlier
  manifest breaks the chain.

```python
import os, json
from quflow_molsim.storage import TrajectoryStore, ImmutableManifest
root = tempfile.mkdtemp(prefix="zql39_traj_")
ts = TrajectoryStore.create(os.path.join(root, "traj"), n_atoms=50, chunk_frames=20)
rng = np.random.default_rng(0)
for k in range(100):
    ts.append(rng.normal(size=(50, 3)), time_ps=0.1 * k)
sel = ts.read([0, 37, 99], atoms=[0, 1, 2], verify=True)
print("selected block:", sel.shape, "| verify:", ts.verify()["ok"] if "ok" in ts.verify() else ts.verify())
man = ImmutableManifest(os.path.join(root, "manifests"))
for i in range(3):
    man.write({"run": i, "engine": "reference", "seed": i})
print("chain:", man.verify_chain())
first = sorted(f for f in os.listdir(man.dir) if f.startswith("manifest_"))[0]
p = os.path.join(man.dir, first); os.chmod(p, 0o644)
d = json.load(open(p)); d["manifest"]["seed"] = 99; d["note"] = "injected"; json.dump(d, open(p, "w"))
print("after editing the body and injecting a field:", man.verify_chain())
```

*Verified output (executed at build, 0.05s):*

```text
selected block: (3, 3, 3) | verify: True
chain: {'ok': True, 'n': 3, 'problems': []}
after editing the body and injecting a field: {'ok': False, 'n': 3, 'problems': ["manifest_00000.json: unexpected fields outside the hashed body ['note']", 'manifest_00000.json: content hash mismatch']}
```

### 9.4 Governance: organisations, roles, clearance and keys

**Access decisions** combine:

- RBAC: viewer < researcher < approver < admin;
- ABAC: a user's clearance must be at least the data's classification (public < internal < confidential <
  restricted_research < proprietary);
- organisation boundaries: cross-organisation access is always denied.

**API keys.** Keys are stored only as salted hashes, rotate with a grace period, and can be revoked immediately.

**Encryption at rest.** AES-256-CTR with an HMAC (encrypt-then-MAC), using the system's OpenSSL. If no vetted
implementation exists, the call is refused rather than using a home-made cipher.

```python
from quflow_molsim.security import Governance, User, Project, KeyStore, encryption_backend, encrypt_bytes, decrypt_bytes
g = Governance()
g.users["ana"] = User("ana", "org-a", "researcher", clearance="confidential")
g.users["ben"] = User("ben", "org-b", "admin", clearance="proprietary")
g.projects["p1"] = Project("p1", "org-a", "confidential", members={"ana": "researcher", "ben": "admin"})
for u, act in (("ana", "read"), ("ana", "approve"), ("ben", "read")):
    dcs = g.check(u, act, "p1")
    print(f"{u} {act}: allowed={dcs.allowed} — {dcs.reason}")
ks = KeyStore(); tok = ks.issue("ana", ttl_s=60)
print("key verifies as:", ks.verify(tok), "| stored as hash only:", tok not in json.dumps(ks.__dict__, default=str))
print("encryption backend:", encryption_backend())
if encryption_backend() != "none":
    k = os.urandom(32); blob = encrypt_bytes(b"unpublished trajectory", k)
    print("round trip:", decrypt_bytes(blob, k), "| ciphertext hides plaintext:", b"unpublished" not in blob)
```

*Verified output (executed at build, 0.07s):*

```text
ana read: allowed=True — role researcher, clearance confidential ≥ confidential
ana approve: allowed=False — role 'researcher' < required 'approver' (RBAC)
ben read: allowed=False — cross-organisation access is never permitted
key verifies as: ana | stored as hash only: True
encryption backend: openssl-cli
round trip: b'unpublished trajectory' | ciphertext hides plaintext: True
```

### 9.5 Validation benchmarks and reference projects

**Benchmarks (§23.7).** Each benchmark states its reference, tolerance, method and scope ("not validated beyond …").
On this build:

- **Pass (9):** water, a simple organic molecule, the small-solvated-molecule free energy, a lipid membrane,
  polymer chains, crystals, diffusion, QM/MM and restart consistency.
- **Not run (2):** the two protein benchmarks, which need OpenMM.

The solvation free-energy benchmark needs 30,000 steps per λ window to pass its own reliability gate. It is measured,
not assumed:

| Steps per window | Effective samples in the worst window |
|---|---|
| 5,000 | 19 |
| 15,000 | 37 |
| 30,000 | above the required 50 |

The fast benchmarks run here:

```python
from quflow_molsim.validation.benchmarks import run_benchmarks
b = run_benchmarks(["8_crystalline_materials", "restart_consistency", "2_simple_organic"])
for k, v in b["results"].items():
    print(f"{k:24s} {v['status']:5s} | reference: {str(v['reference'])[:50]} | scope: {str(v['scope'])[:50]}")
print(b["statement"])
```

*Verified output (executed at build, 5.75s):*

```text
8_crystalline_materials  pass  | reference: {'Si': -4.3366, 'Cu_a': 3.61} | scope: validates potential implementations at equilibrium
restart_consistency      pass  | reference: bitwise-equivalent on the same host | scope: same hardware/library only — see storage.REPRODUCI
2_simple_organic         pass  | reference: {'C-C': 0.153, 'C-O': 0.143} | scope: validates topology perception, bonded forces and i
Passing these benchmarks does not validate other molecular systems, force fields or properties.
```

**Reference projects.** Eight projects exercise the platform end to end:

| Outcome | Projects |
|---|---|
| Completed | polymer dynamics, material diffusion, enhanced sampling, QM/MM, MLIP simulation |
| Completed with an honest warning | solvated MD ("equilibration inconclusive" over picoseconds) |
| Stopped at the stages that need OpenMM | protein dynamics, protein–ligand |

### 9.6 The Studio and the data model

- **Studio.** 18 sections, every panel fed from API responses. Host CPU, GPU and storage utilisation are shown as
  "not measured" because they are not instrumented, rather than as invented figures.
- **Data model.** 38 persisted entities, emitted as PostgreSQL DDL.

```python
from quflow_molsim.studio import SECTIONS
from quflow_molsim.datamodel import ENTITIES, postgres_ddl
print(len(SECTIONS), "Studio sections:", ", ".join(SECTIONS[:6]), "…")
print(len(ENTITIES), "entities; DDL tables:", postgres_ddl().lower().count("create table"))
```

*Verified output (executed at build, 0.02s):*

```text
18 Studio sections: Overview, Research Projects, Molecular Systems, Structure Preparation, Force Fields, Simulation Builder …
38 entities; DDL tables: 38
```
## Part 10 — The Scientific Workflow Control Plane in Depth

Part 6 introduced the canonical specification, artefacts, provenance and replay. This part covers the rest of
Product 5. The guiding decision is that QuFlow is a **control plane, not a monolithic execution engine**. It defines,
validates, orchestrates and records; heavy science runs in the specialist SDKs, external engines, HPC and quantum
backends.

### 10.1 Task types, isolation and the adapter lifecycle

**Adapter lifecycle.** Every adapter implements this contract in order:

1. `discover`
2. `validate_config`
3. `validate_inputs`
4. `prepare`
5. `submit`
6. `status`
7. `collect`
8. `validate_outputs`
9. `reconcile`

A task is reported successful only after the backend's final state has been reconciled and its outputs have
validated.

**Isolation for shell, R, container and plugin tasks.** Each runs in a subprocess with:

- a temporary working directory;
- an explicit environment (an allow-list plus named secrets);
- a timeout and CPU limits;
- hashing of its declared output files.

**Network policy.** It is enforced only in container mode, and process mode says so.

```python
import sys, tempfile, json
from quflow_workflows.core import Workflow, TaskState
from quflow_workflows.runtime import AdapterRegistry, Executor, FunctionAdapter
from quflow_workflows.tasks import standard_task_adapters
reg10 = AdapterRegistry()
for a in standard_task_adapters():
    reg10.register(a)
ex10 = Executor(reg10, tempfile.mkdtemp(prefix="zql39_wf_"))
wf = Workflow("isolation-demo")
wf.task("sh", "shell", outputs=["result", "files", "stdout", "returncode", "stderr_tail"],
        config={"argv": [sys.executable, "-c", "import json,os;open('o.txt','w').write('42');print(json.dumps({'env_has_HOME': 'HOME' in os.environ}))"],
                "parse_json_stdout": True, "output_files": ["o.txt"]})
wf.task("gate", "validate", inputs={"v": "task:sh.result"}, config={"rules": [{"input": "v", "rule": "schema", "required": ["env_has_HOME"]}]})
r = ex10.run(wf)
t = r.tasks["sh"]
print(t.state.value, t.outputs["result"], "| o.txt sha256:", t.outputs["files"]["o.txt"]["sha256"][:16], "…")
print("isolation:", {k: v for k, v in t.usage["isolation"].items() if k in ("mode", "network", "env")})
print("gate:", r.tasks["gate"].state.value)
```

*Verified output (executed at build, 0.75s):*

```text
succeeded {'env_has_HOME': False} | o.txt sha256: 73475cb40a568e8d …
isolation: {'mode': 'process', 'network': 'deny requested — not enforceable in process mode (use container mode)', 'env': ['PATH', 'LANG', 'LC_ALL', 'TZ']}
gate: succeeded
```

### 10.2 Composition: loops with termination, sub-workflows and dynamic tasks

- **Loops** must declare an iteration cap and an `until` condition, which is evaluated without `eval`. Reaching the
  cap without meeting the condition is a failure.
- **Sub-workflows** become child runs linked to their parent in the provenance graph.
- **Dynamic tasks** generate task specifications at run time. The generated graph is validated before it runs and
  is kept as an output.

```python
from quflow_workflows.composition import LoopTask, SubWorkflowTask, DynamicTask, dump_spec, load_spec
reg10.register(FunctionAdapter("halve", lambda x: {"result": {"x": x / 2}}))
body = Workflow("halve-once"); body.task("h", "halve", inputs={"x": "param:x"})
reg10.register(LoopTask("loop", body)); reg10.register(SubWorkflowTask("sub", body))
reg10.register(DynamicTask("dyn", lambda inp, cfg: [{"name": f"h{i}", "adapter": "halve", "inputs": {"x": f"const:{v}"}} for i, v in enumerate(inp["values"])]))
wf = Workflow("composition", parameters={"x0": 100.0, "vals": [8, 4, 2]})
wf.task("loop", "loop", inputs={"x": "param:x0"}, outputs=["result", "iterations", "terminated_by", "history"],
        config={"max_iterations": 20, "until": "h.result.x < 1", "carry": {"x": "h.result.x"}})
wf.task("sub", "sub", inputs={"x": "param:x0"}, outputs=["result", "child_run"])
wf.task("dyn", "dyn", inputs={"values": "param:vals"}, outputs=["result", "generated_spec", "child_run"])
r = ex10.run(wf)
print("loop:", r.tasks["loop"].outputs["iterations"], "iterations,", r.tasks["loop"].outputs["terminated_by"])
print("sub-workflow child run:", r.tasks["sub"].outputs["child_run"], "→ parent", ex10.runs[r.tasks["sub"].outputs["child_run"]].parent_run == r.run_id)
print("dynamic results:", {k: v["result"]["x"] for k, v in r.tasks["dyn"].outputs["result"].items()})
print("spec round trip keeps the fingerprint:", load_spec(dump_spec(wf)).fingerprint() == wf.fingerprint())
```

*Verified output (executed at build, 0.04s):*

```text
loop: 7 iterations, until: h.result.x < 1
sub-workflow child run: run-0005-19abded3 → parent True
dynamic results: {'h0': 4.0, 'h1': 2.0, 'h2': 1.0}
spec round trip keeps the fingerprint: True
```

### 10.3 Standards: import, export and code generation

QuFlow translates its specification to other formats only at the edges. Nothing claims conformance that hasn't been
tested.

- **CWL:** CommandLineTools and Workflows are imported. Unsupported features (expressions, `scatter`, external `run`
  references) are listed, never dropped.
- **Airflow, Prefect and Dagster:** source code is generated and syntax-checked.
- **W3C PROV:** provenance exports as PROV-JSON and PROV-N.
- **Nextflow and Snakemake:** these are orchestrated, not rebuilt; their adapters refuse when the tool is absent.

```python
from quflow_workflows.standards import import_cwl, to_airflow, to_prefect, to_prov_n
tool = {"cwlVersion": "v1.2", "class": "CommandLineTool", "baseCommand": [sys.executable, "-c"],
        "arguments": ["import sys,json;print(json.dumps({'args': sys.argv[1:]}))"],
        "inputs": {"msg": {"type": "string", "inputBinding": {"position": 1}}}, "outputs": {"out": {"type": "stdout"}}}
imp = import_cwl(tool); w = imp["workflow"]; w.tasks["tool"].config["parse_json_stdout"] = True
print(imp["status"], "| run:", ex10.run(w, {"msg": "hello"}).tasks["tool"].outputs["result"])
g = Workflow("g"); g.task("a", "halve", inputs={"x": "const:1"}); g.task("b", "halve", inputs={"x": "task:a.result"})
print([l for l in to_airflow(g).splitlines() if ">>" in l], "|", [l.strip() for l in to_prefect(g).splitlines() if "submit" in l])
print(to_prov_n(ex10.prov.to_prov_json()).splitlines()[:3])
```

*Verified output (executed at build, 0.16s):*

```text
imported (subset) — not CWL-conformance-tested | run: {'args': ['hello']}
['    a >> b'] | ["a = quflow_task.submit('a')", "b = quflow_task.submit('b', a)"]
['document', '  prefix quflow <https://zuntenium.com/ns/quflow#>', '  prefix sha256 <urn:sha256:>']
```

### 10.4 Experiments, validation gates and reproducibility levels

**Experiment lifecycle.** An experiment moves through 11 states, with explicit allowed transitions. It cannot be
marked `validated` without passing validation records, and derived experiments keep their parent and a record of
what changed.

**Validation records.** Each one contains:

- the rule and its version;
- the inputs inspected;
- the expected and actual conditions;
- pass, fail or warning;
- evidence;
- remediation.

Warnings are carried with the results, never resolved silently.

**Reproducibility levels:**

| Level | Meaning |
|---|---|
| 1. Configuration | The workflow definition and parameters can be retrieved |
| 2. Environment | The software and execution environment can be reconstructed |
| 3. Computational | A rerun reproduces the results within stated tolerances |
| 4. Research | The complete research package can be inspected and reused |

Bitwise identity is never promised for nondeterministic, hardware-dependent, approximate or experimental tasks.

```python
from quflow_workflows.research import (ExperimentRegistryV2, Gate, gate_summary, assess_reproducibility, SeedPolicy,
                                       capture_environment)
from quflow_workflows.runtime import export_ro_crate
from quflow_workflows.core import WorkflowError
reg10.register(FunctionAdapter("sq", lambda x: {"result": x * x}))
pipe = Workflow("pipe", parameters={"x": 3.0}); pipe.task("a", "sq", inputs={"x": "param:x"})
run = ex10.run(pipe); rep = ex10.replay(run.run_id)
pkg = tempfile.mkdtemp(); export_ro_crate(run, ex10, pkg, authors=["course"], licence="CC-BY-4.0")
levels = assess_reproducibility(run, rep, pkg)
print({k: v["achieved"] for k, v in levels.items() if isinstance(v, dict) and "achieved" in v})
R = ExperimentRegistryV2()
e = R.create(project="ZQL-39", question="q", hypothesis="h", workflow="pipe", workflow_version="1.0.0", researcher="me", parameters={"x": 3.0, "seed": 1})
for s in ("designed", "configured", "approved", "running", "completed", "under_validation"):
    R.transition(e.experiment_id, s, "me")
try:
    R.transition(e.experiment_id, "validated", "pi")
except WorkflowError as err:
    print("refused:", err)
g = Gate(); recs = [g.units("E", "eV", "kJ/mol"), g.convergence("scf", False, 1e-3, 1e-8), g.uncertainty("E", None, 0.1)]
s = gate_summary(recs); print("gate blocked:", s["blocked"], "| warnings carried:", len(s["warnings"]))
child = R.derive(e.experiment_id, "me", "larger x", parameters={"x": 5.0})
print("derived changes:", child.derivation["parameters"])
print("seed for task 'a' from master 42:", SeedPolicy(42).task_seed("a"), "| env keys:", sorted(capture_environment())[:6])
```

*Verified output (executed at build, 0.28s):*

```text
{'level1_configuration': True, 'level2_environment': True, 'level3_computational': True, 'level4_research': True}
refused: cannot mark validated without validation records
gate blocked: True | warnings carried: 1
derived changes: {'x': {'from': 3.0, 'to': 5.0}}
seed for task 'a' from master 42: 1567536065 | env keys: ['captured_utc', 'compilers', 'conda_env', 'cpu', 'gpu', 'implementation']
```

### 10.5 Scheduling, fair share, HPC and honest cancellation

- **Scheduling.** Triggers can be immediate, one-off, cron, event, dependency, batch, recurring or conditional. Cron
  is parsed with the standard day-of-month/day-of-week rule.
- **Queueing.** Priority classes come first, then weighted fair share between tenants, with per-project concurrency
  caps, so no tenant can exhaust shared capacity.
- **Planning.** Estimates are labelled ESTIMATE. Runtimes come only from recorded history and costs only from sourced
  price tables.
- **HPC.** Slurm, PBS and LSF scripts are generated, and their output is parsed for reconciliation.
- **Cancellation.** A cancellation is *confirmed* only after the provider says so; otherwise it is recorded as
  *unresolved*.

```python
from datetime import datetime
from quflow_workflows.orchestration import Cron, FairShareQueue, HPCJob, render_script, parse_status, CancellationRecord, plan, Pool
from quflow_workflows.core import Resources
print("next weekday business-hours slot after Sat 10:00:", Cron("*/15 9-17 * * 1-5").next_after(datetime(2026, 11, 28, 10, 0)))
q = FairShareQueue({"cpu": 2}, project_cap={"p1": 1})
for i in range(3): q.submit(f"a{i}", "tenantA", "p1")
for i in range(2): q.submit(f"b{i}", "tenantB", "p2")
q.submit("urgent", "tenantA", "p3", "interactive")
print("dispatched:", [i.job_id for i in q.dispatch()], "| still queued:", q.pending())
print(render_script(HPCJob("vqe", "python run.py", Resources(cpu=8, memory_gb=16, gpu=1, gpu_type="a100", wall_time_s=5400)), "slurm").splitlines()[1:8])
print("sacct:", parse_status("slurm", "123|CANCELLED by 1001|0:15", "123"))
print("cancel with no provider answer:", CancellationRecord("job-7", "job", "me").reconcile(None).state)
p = plan(pipe, [Pool("cpu", 8, 32)], {"sq": [1.0, 2.0, 4.0]})
print("plan:", p["tasks"][0]["runtime_estimate_s"], "s,", p["tasks"][0]["cost_estimate"]["kind"], "cost |", p["label"])
```

*Verified output (executed at build, 0.07s):*

```text
next weekday business-hours slot after Sat 10:00: 2026-11-30 09:00:00
dispatched: ['urgent', 'b0'] | still queued: 4
['#SBATCH --job-name=vqe', '#SBATCH --partition=compute', '#SBATCH --cpus-per-task=8', '#SBATCH --mem=16G', '#SBATCH --time=01:30:00', '#SBATCH --output=%x-%j.out', '#SBATCH --gres=gpu:a100:1']
sacct: {'state': 'cancelled', 'raw': 'CANCELLED by 1001', 'exit_code': '0:15'}
cancel with no provider answer: unresolved
plan: 2.0 s, unavailable cost | ESTIMATE — resource availability and runtimes are not guaranteed
```

### 10.6 Quantum–classical loops under budgets

A hybrid loop alternates between two sides:

- **Classical:** parameter updates. SPSA is robust to shot noise:
  $\hat g_k=\frac{f(\theta+c_k\Delta)-f(\theta-c_k\Delta)}{2c_k}\Delta$.
- **Quantum:** evaluations, here on the Quantum Chemistry SDK's shot sampler.

**Controls:**

- **Budgets.** Shot and job budgets are hard limits. Budgets above an approval threshold need human approval.
- **Final measurement.** One evaluation is always reserved so the final measurement happens.
- **Baseline.** The result is reported next to FCI, with no advantage claim.

```python
from quflow_workflows.hybrid import ChemistryShotEvaluator, HybridLoop, QuantumBudget, provider_registry
ev = ChemistryShotEvaluator(["H", "H"], [[0, 0, 0], [0, 0, 0.7414]])
b = QuantumBudget(max_shots=300_000, max_jobs=400, approval_threshold_shots=100_000)
print("before approval:", b.check(4000)); b.approved = True
out = HybridLoop(ev, b, shots_per_eval=4000, max_iterations=150, seed=3).run()
print(f"{out['stop_reason'][:45]} | shots {out['shots_used']} | final {out['final']['value']:.4f} ± {out['final']['std']:.4f} Ha | FCI {out['classical_reference']['fci_active_space']:.4f}")
print("advantage claimed:", out["advantage_claimed"], "| providers production-ready:", [p["provider"] for p in provider_registry() if p["status"].startswith("implemented")])
```

*Verified output (executed at build, 0.25s):*

```text
before approval: shot budget 300000 exceeds approval threshold 100000 — approval required
shot budget exhausted (296000/300000) | shots 300000 | final -1.1368 ± 0.0095 Ha | FCI -1.1373
advantage claimed: False | providers production-ready: ['quflow.local']
```

### 10.7 Observability and cost governance

**Telemetry.**

- Metrics are exposed in Prometheus format.
- Traces follow the run → task structure.
- The event log is durable, with idempotent consumers, and webhooks retry before dead-lettering.
- Scientific signals (convergence, residuals, uncertainty) come from the adapters, not from the platform.

**Costs.** These are typed as *estimated*, *quoted*, *billed* or *unavailable*. The types are never summed together,
and an amount without a source is refused, so prices are never invented.

```python
from quflow_workflows.observability import Metrics, instrument, Tracer, UsageLedger, CostEntry, BudgetPolicy, Limit, workflow_view
m = Metrics(); instrument(ex10, m)
r = ex10.run(pipe)
print([l for l in m.prometheus().splitlines() if l.startswith("quflow_events_total")][:3])
print("trace spans:", len(Tracer().trace_run(r)), "| view:", workflow_view(r)["counts"])
L = UsageLedger(); scope = {"tenant": "lab", "project": "p"}
L.record(scope, "quantum_shots", 900_000)
L.cost(CostEntry(scope, "cluster", "billed", 12.0, "USD", "invoice 2026-11"))
L.cost(CostEntry(scope, "qpu", "unavailable", None, None, ""))
print(L.totals({"project": "p"})["costs"], "| unavailable:", L.totals()["cost_unavailable_for"])
B = BudgetPolicy(L); B.add(Limit({"project": "p"}, "quantum_shots", 1_000_000))
print("another 200k shots allowed?", B.check(scope, "quantum_shots", 200_000)["allowed"])
try:
    CostEntry(scope, "x", "estimated", 3.0, "USD", "")
except ValueError as err:
    print("refused:", str(err)[:60], "…")
```

*Verified output (executed at build, 0.01s):*

```text
['quflow_events_total{type="task.completed"} 1.0', 'quflow_events_total{type="task.started"} 1.0', 'quflow_events_total{type="workflow.started"} 1.0']
trace spans: 2 | view: {'succeeded': 1}
{'estimated': {}, 'quoted': {}, 'billed': {'USD': 12.0}} | unavailable: ['qpu']
another 200k shots allowed? False
refused: a cost amount needs its source (price table, quote or invoic …
```

### 10.8 Builder parity, AI drafting under control, collaboration and publication

**Builder.** The visual builder maps graphs to specifications losslessly. Node layout does not change the
fingerprint. A visual edit that would change a code-defined workflow is refused unless explicitly saved as a new
version.

**AI drafting.** The assistant drafts only from registered adapters and templates:

- Unknown engines are reported, never invented.
- Drafts need human approval of their exact fingerprint before they run.

**Collaboration.** Confidential data can be shared as metadata only.

**Publication.** Packages require approval, and confidential inputs appear only as hashes.

```python
from quflow_workflows.builder import to_graph, from_graph, validate_graph
from quflow_workflows.assistant import WorkflowAssistant
from quflow_workflows.sdk_adapters import register_sdk_adapters
from quflow_workflows.integrations import scientific_adapters
from quflow_workflows.collaboration import Collaboration, AccessDenied
full = register_sdk_adapters(scientific_adapters())
for a in standard_task_adapters():
    if a.caps.name not in full: full.register(a)
from quflow_workflows.templates import LIB
md = LIB["molsim.lj_md"].instantiate()
gdoc = json.loads(json.dumps(to_graph(md))); gdoc["layout"] = {"build": {"x": 0, "y": 0}}
print("graph round trip changed?", from_graph(gdoc, original=md)["changed"], "| valid:", validate_graph(gdoc, full)["valid"])
A = WorkflowAssistant(full)
d = A.draft("import a crystal structure, validate it and run a geometry optimisation with provenance")
print("draft:", d.matched_template, "| unavailable engines:", d.unavailable_steps, "| inputs needed:", d.inputs_needed)
C = Collaboration(); prj = C.create_project("Electrolyte study", "org", "owner", classification="confidential")
C.add_member(prj, "owner", "ext", "external_collaborator"); C.add_member(prj, "owner", "pi", "principal_investigator")
C.add_object(prj, "owner", "dataset", "ds1", {"rows": 120}, "SECRET FORMULATION", confidential=True)
try:
    C.share(prj, "pi", "dataset", "ds1", "ext", "read")
except AccessDenied as err:
    print("refused:", err)
C.share(prj, "pi", "dataset", "ds1", "ext", "metadata_only")
print("external collaborator sees:", C.view(prj, "ext", "ds1")["content"], C.view(prj, "ext", "ds1")["meta"])
```

*Verified output (executed at build, 0.02s):*

```text
graph round trip changed? False | valid: True
draft: materials.geometry_optimisation | unavailable engines: ['dft.relax'] | inputs needed: ['structure']
refused: confidential content in a restricted project can only be shared as metadata
external collaborator sees: withheld (metadata-only access) {'rows': 120}
```

### 10.9 Security: tokens, secrets, audit and supply chain

- **Tokens** are scoped, short-lived and HMAC-signed. On every use they are checked for scope, tenant and expiry, and
  they can be revoked.
- **Credentials** in workflow definitions are refused: secrets are referenced by name and injected at run time.
- **Audit** entries are hash-chained, so tampering is evident.
- **Supply chain:** a CycloneDX SBOM, a dependency-pinning check and digest verification support release gates.

```python
from quflow_workflows.security import TokenIssuer, SecurityError, assert_no_secrets, AuditTrail, sbom, check_pinning
T = TokenIssuer(max_ttl_s=900); tok = T.issue("ci-bot", "lab", ["runs:submit"], 300, "service")
print("verified subject:", T.verify(tok, "runs:submit", "lab")["sub"])
for scope, tenant in (("admin", "lab"), ("runs:submit", "other-lab")):
    try:
        T.verify(tok, scope, tenant)
    except SecurityError as err:
        print("refused:", err)
try:
    assert_no_secrets({"tasks": [{"config": {"password": "hunter2hunter2"}}]})
except SecurityError as err:
    print("refused definition:", str(err)[:70], "…")
au = AuditTrail(); au.record("lab", "me", "workflow.create", "wf1"); au.record("lab", "me", "run.submit", "r1")
au.entries[0]["target"] = "tampered"; print("audit chain:", au.verify())
print("SBOM components:", len(sbom()["components"]), "| unpinned:", check_pinning("numpy==2.4\nscipy>=1.9")["unpinned"])
```

*Verified output (executed at build, 0.30s):*

```text
verified subject: ci-bot
refused: scope 'admin' not granted
refused: token belongs to another tenant
refused definition: workflow definition embeds credentials (generic_password) — reference  …
audit chain: {'intact': False, 'broken_at': 1}
SBOM components: 43 | unpinned: ['scipy>=1.9']
```

### 10.10 The ecosystem demonstration

Reference project 9 runs one workflow across the SDKs:

1. Screen candidates with the Materials Discovery SDK.
2. Compute a VQE energy with the Quantum Chemistry SDK.
3. Simulate with the Molecular Simulation SDK.
4. Compare electrodes with the Battery SDK.
5. Aggregate and validate the results.
6. Publish a research package.

Each SDK keeps scientific ownership of its domain; the workflow only orchestrates them.

```python
from quflow_workflows.reference_projects import PROJECTS
p9 = PROJECTS["9_cross_sdk"]()
print(p9["status"])
for s in p9["stages"]:
    print(" -", s["stage"][:60], "|", {k: (round(v, 5) if isinstance(v, float) else v) for k, v in s.items() if k not in ("stage", "status")})
```

*Verified output (executed at build, 1.29s):*

```text
completed
 - create research project | {'project_id': 'prj-55b6b4a2'}
 - import material data + screen candidates (Materials Discover | {'n': 9}
 - molecular calculation (Quantum Chemistry SDK) | {'vqe_energy_Ha': -1.13727}
 - simulation (Molecular Simulation SDK) | {'mean_T_K': 111.35036}
 - battery-specific analysis (Battery SDK) | {'ranking': ['NMC811', 'LMO', 'LFP']}
 - aggregate results + run validation | {'validated': 'succeeded', 'all_succeeded': True}
 - generate reproducible research package | {'valid': True}
```
