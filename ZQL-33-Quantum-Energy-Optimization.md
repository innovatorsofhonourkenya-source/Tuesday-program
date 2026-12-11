# ZQL-33 — Quantum Energy Optimization: Energy, Utilities, Oil & Gas
# Classical-First Energy Systems Engineering, Mathematical Optimisation & Disciplined Hybrid Quantum Research
## Master Curriculum, Engineering Treatise & Product Blueprint for the Zuntenium | QuFlow Energy Ecosystem

> **Course ID**: ZQL-33 | **Track**: ZQL-05 (VQE & QAOA) → ZQL-08 (QUBO) → ZQL-27 (Industrial Optimization & Energy) → ZQL-29 (Financial Optimization) → **ZQL-33**  
> **Version**: 1.0.0 | **SDK**: `quflow-energy-optimization` v0.1.0 (Python package `quflow_energy`) — [`quflow-energy-optimization/`](../../quflow-energy-optimization/)  
> **Products covered**: QuFlow Quantum Energy Optimization SDK (foundation) · Grid & Microgrid Planning SDK · Energy Storage & EV Charging SDK · Oil & Gas Operations SDK · Energy Markets & Trading SDK  
> **Prerequisites**: ZQL-01 (linear algebra), ZQL-05 (QAOA), ZQL-08 (QUBO formulations); first-year calculus; basic Python/NumPy. Electrical, petroleum or finance background helpful but not assumed — every equation is derived from first principles.  
> **Accompanying Laboratory Workbook**: [`Docs/labs/ZQL-33-Quantum-Energy-Optimization.md`](../labs/ZQL-33-Quantum-Energy-Optimization.md) / [`Docs/_labs/ZQL-33-Quantum-Energy-Optimization.labs.md`](../_labs/ZQL-33-Quantum-Energy-Optimization.labs.md) — **1,000 end-to-end, executed, build-from-scratch labs** (20 domains × 50).  
> **Verification policy**: every Python block in this course is extracted and executed by `scripts/zql33_labs/check_course.py`; every lab is executed by `scripts/zql33_labs/render.py` and its captured output is embedded in the workbook.

---

## Table of Contents

- **Part 0 — Orientation**: 0.1 audience · 0.2 the central principle · 0.3 ecosystem architecture · 0.4 the twenty domains · 0.5 non-negotiable principles · 0.6 references
- **Part I — The Foundation SDK (QuFlow Quantum Energy Optimization SDK)**: 1 ontology & provenance · 2 data quality · 3 the modelling layer · 4 solver orchestration (simplex, branch-and-bound, HiGHS) · 5 multi-objective optimisation · 6 scenarios & risk · 7 quantum/hybrid layer · 8 governance, audit & the safety boundary · 9 developer surfaces (Python, REST, CLI)
- **Part II — The Twenty Energy Domains (E.1–E.20)**: each with problem, users, formulation, derivations, worked example, classical method, quantum assessment, implementation, validation, limitations, commercial value, lab map
- **Part III — Product Blueprints**: Grid & Microgrid Planning SDK · Energy Storage & EV Charging SDK · Oil & Gas Operations SDK · Energy Markets & Trading SDK
- **Part IV — Market, Build-vs-Integrate, Architecture, Security, Commercialisation, Roadmap, African Markets, MVPs**
- **Part V — Deep Dives**: one fully hand-worked problem per domain (every intermediate number), pitfalls, exercises with worked answers — all verified against the SDK
- **Part VI — Engineering Specifications**: personas & JTBD, JSON data contracts, REST API, CLI, SQL schema, job execution, integration contracts, test strategy, datasets, per-SDK roadmap
- **Appendices**: notation, unit tables, acceptance-criteria matrix, glossary

---

# Part 0 — Orientation

## 0.1 Who This Course Is For

| Audience | What you will be able to do after ZQL-33 |
|---|---|
| **Power-systems & distribution engineers** | Build Ybus by hand, solve AC power flow with Newton–Raphson, run DC-OPF with LMPs, screen N-1 contingencies with PTDF/LODF, compute hosting capacity *with stated criteria*, enumerate radial reconfigurations, and know exactly where steady-state analysis stops. |
| **Microgrid, storage & e-mobility engineers** | Size PV–battery–diesel microgrids, separate energy feasibility from islanding capability, write degradation-aware BESS dispatch, count cycles with rainflow, schedule depot charging under site limits with charging-curve taper and V2G capability flags. |
| **Petroleum, pipeline & refinery engineers** | Fit Arps decline curves, estimate OGIP from p/z, allocate production against facility bottlenecks, schedule rigs, solve gas networks with Weymouth and Newton, plan crude slates and blends with honest non-linearity disclosure. |
| **Energy traders, quants & risk managers** | Build leakage-free calendars and backtests, CVaR portfolios, VaR backtesting with Kupiec, spark spreads with correct units, PPA settlement with shape and basis risk, Black-76 options. |
| **Optimisation developers** | Use a solver-neutral modelling layer, understand the simplex and branch-and-bound internals, diagnose infeasibility by elastic relaxation, trace Pareto frontiers with the ε-constraint method. |
| **Quantum computing researchers** | Decide *whether* a problem deserves a quantum experiment, extract the binary sub-problem, build QUBO/Ising models with provably adequate penalties, emulate QAOA honestly, and benchmark against strong classical baselines — reporting negative results. |
| **Product, commercial and executive teams** | Understand the five-product ecosystem, what to build versus integrate, how to package and price, which African market opportunities are realistic first pilots, and which claims the company must never make. |

## 0.2 The Central Principle

> **Classical-first. Quantum-enhanced only where experimentally justified. Safety-critical systems remain deterministic, independently validated and under authorised human or operational control.**

Three consequences run through every chapter:

1. **Physics before algorithms.** A schedule that violates energy conservation, a power flow that ignores voltage, or a pipeline plan that ignores hydraulics is not "approximately right" — it is wrong. QuFlow therefore validates every optimisation result against the physical model, and every quantum candidate against the *original* model.
2. **Honest status words.** `optimal` means *proven* optimal. `feasible` means a solution exists but optimality is unproven, and the remaining gap is reported. `infeasible`, `unbounded` and `time_limit` are reported, never hidden. Unserved energy carries an explicit value of lost load (VoLL) so a model can never "save money" by silently dropping customers.
3. **Recommendations, not commands.** QuFlow emits inert, reviewable `Recommendation` objects. It never operates breakers or relays, never changes BMS or inverter protection, never touches well control or safety instrumented systems, and never submits live market orders. These actions raise `SafetyBoundaryError` in code (§8).

## 0.3 Ecosystem Architecture

The five packages share one computational foundation instead of becoming five isolated optimisation engines.

```
┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                     QuFlow Quantum Energy Optimization SDK  (foundation)                    │
│  core: units · provenance · validated time series · hash-chained audit · safety boundary    │
│  optimization: solver-neutral LP/MILP modelling · native simplex + B&B · HiGHS adapter       │
│                multi-objective (weighted, lexicographic, ε-constraint, Pareto)               │
│  quantum: QUBO/Ising · exhaustive · simulated annealing · statevector QAOA · eligibility ·    │
│           repair · fair benchmark      scenarios: VaR/CVaR · regret · sensitivity · tornado  │
│  energy: ontology · dispatch · unit commitment · renewables · wind · solar · H2 · CCS · crew │
├──────────────────────┬───────────────────────┬────────────────────────┬────────────────────┤
│ Grid & Microgrid     │ Energy Storage &      │ Oil & Gas Operations   │ Energy Markets &   │
│ Planning SDK  (grid) │ EV Charging SDK       │ SDK (oilgas)           │ Trading SDK        │
│ network ontology,    │ (storage, ev)         │ decline, material      │ (markets)          │
│ AC/DC power flow,    │ chemistry ontology,   │ balance, waterflood,   │ DST-safe calendar, │
│ DC-OPF + LMP, PTDF/  │ SoC/EKF, rainflow,    │ exploration EMV/VOI,   │ forecasting, back- │
│ LODF, N-1, hosting   │ tariffs, BESS LP/MILP,│ production allocation, │ testing, bidding,  │
│ capacity, reconfig,  │ sizing, fleet         │ drilling MILP, liquid/ │ CVaR, VaR/Kupiec,  │
│ reliability, TEP,    │ charging, taper, V2G, │ gas hydraulics, min-   │ spreads, PPAs,     │
│ microgrid sizing,    │ Erlang-C, station     │ cost flow, refinery    │ Black-76, hedging  │
│ resilience           │ location              │ slate & blending       │                    │
├──────────────────────┴───────────────────────┴────────────────────────┴────────────────────┤
│ Integration layer (adapters, never re-implementations of mature engines):                   │
│ pandapower · OpenDSS · PyPSA · PowerModels · PSS/E · PowerFactory · PyBaMM · SAM · REopt ·   │
│ OCPP/OCPI/ISO 15118 CPMS · OPM Flow · MRST · OLGA/PIPESIM · HYSYS/PIMS · ETRM · market data  │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│ Surfaces: Python SDK · service layer (REST v1, FastAPI optional) · CLI · Studio (blueprint) │
│ Governance: RBAC/ABAC · tenancy · maker-checker approvals · audit ledger · provenance        │
└────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Ownership boundaries** (so nothing is built twice):

| Capability | Owner | Consumers |
|---|---|---|
| Optimisation modelling, solver orchestration, QUBO tooling, scenarios, benchmarking, audit | Foundation SDK | all |
| Electrical network ontology, power flow, OPF, hosting capacity, reliability, microgrid architecture | Grid & Microgrid Planning | Storage/EV (grid feasibility), Markets (network constraints) |
| Battery physics, degradation, BESS dispatch, EV/charger ontology, fleet charging, V2G | Storage & EV Charging | Grid (storage/charging assets), Markets (flexibility bidding) |
| Petroleum data, reservoir/drilling/production/pipeline/refinery models | Oil & Gas Operations | Markets (commodity supply constraints) |
| Market ontology, calendars, forecasting, backtesting, portfolio & risk, bidding | Markets & Trading | Storage/EV and Grid (price inputs) |
| Vehicle routing & fleet dispatch | QuFlow Fleet & Routing SDK | EV (arrival/departure inputs only) |
| Generic rostering/scheduling engines | QuFlow Industrial Scheduling SDK | Workforce, refinery, drilling |
| Digital-twin lifecycle and simulation orchestration | QuFlow Industrial Simulation & Digital-Twin SDK | all |

## 0.4 The Twenty Energy Domains

| ID | Use case | Core formulation | Class | Classical engine | Quantum role (research only) | Labs |
|---|---|---|---|---|---|---|
| **E.1** | Power-grid optimisation | $S=V\overline{YV}$; DC-OPF $\min c^\top P$ s.t. $P-D=B'\theta$, $\lvert f\rvert\le F$ | NLP / LP | Newton–Raphson, simplex | none for continuous physics | 1–50 |
| **E.2** | Renewable allocation | $\max\sum v_{kt}a_{kt}$, $\sum_k a_{kt}+c_t=r_t$ | LP | simplex | none | 51–100 |
| **E.3** | Demand forecasting | ridge $\hat\beta=(Z^\top Z+\lambda P)^{-1}Z^\top y$ | statistics | normal equations | none | 101–150 |
| **E.4** | Distribution optimisation | backward/forward sweep; radial spanning trees | NLP / combinatorial | sweep, enumeration | switch configuration | 151–200 |
| **E.5** | Storage scheduling | $E_t=E_{t-1}+\eta c_t-d_t/\eta$ | LP / MILP | simplex, B&B | none (continuous) | 201–250 |
| **E.6** | EV charging coordination | fleet LP with taper & site limit; Erlang-C | LP / MILP / queueing | simplex, B&B | charger assignment | 251–300 |
| **E.7** | Microgrid optimisation | capacity-expansion LP with cyclic SoC | LP | simplex | resource selection | 301–350 |
| **E.8** | Power-plant scheduling | 3-binary unit commitment | MILP | B&B | commitment sub-problem | 351–400 |
| **E.9** | Wind-farm layout | Jensen wake; pairwise-wake binary layout | MILP / QUBO | B&B | native QUBO | 401–450 |
| **E.10** | Solar-farm planning | solar geometry; POA; knapsack siting | analytic / MILP | closed form, B&B | site selection | 451–500 |
| **E.11** | Exploration research | EMV knapsack; Monte Carlo volumetrics; VOI | MILP / stochastic | B&B, MC | prospect QUBO | 501–550 |
| **E.12** | Reservoir optimisation | Arps; $p/z$ material balance; waterflood LP | regression / LP | least squares, simplex | none | 551–600 |
| **E.13** | Drilling schedules | time-indexed MILP | MILP | B&B | permutation QUBO | 601–650 |
| **E.14** | Pipeline networks | Darcy–Weisbach; Weymouth; min-cost flow | NLE / LP | Newton, simplex | configuration | 651–700 |
| **E.15** | Refinery scheduling | linear-yield planning LP; blending indices | LP | simplex | none | 701–750 |
| **E.16** | Carbon capture research | $W_{min}$; compression; capacity MILP | analytic / MILP | closed form, B&B | build selection | 751–800 |
| **E.17** | Hydrogen production & storage | electrolyser MILP; LCOH | MILP | B&B | none | 801–850 |
| **E.18** | Resilience & restoration | outage BFS; pickup knapsack; COPT | graph / MILP | BFS, B&B | pickup selection | 851–900 |
| **E.19** | Workforce scheduling | eligibility-filtered assignment MILP | MILP | B&B | assignment QUBO | 901–950 |
| **E.20** | Trading & portfolio optimisation | Rockafellar–Uryasev CVaR LP; VaR; Black-76 | LP / statistics | simplex | discrete selection | 951–1000 |

## 0.5 Non-Negotiable Design Principles

1. Classical-first, quantum-ready, quantum-optional.
2. Physical consistency before algorithmic sophistication.
3. Real energy engineering before quantum marketing.
4. Transparent assumptions; reproducible results; preserved provenance.
5. Mature solver and simulator integration instead of reinvention.
6. Human approval for consequential operational and investment decisions (maker-checker).
7. Clear separation of planning, simulation, decision support and real-time control.
8. Explicit uncertainty; no forecast presented as a certainty.
9. Evidence-based benchmarking; negative results are published, not buried.
10. No unsupported quantum-advantage claims; no guaranteed savings, reliability or emissions claims.
11. No autonomous modification of safety-critical infrastructure.
12. A mathematically feasible solution is not automatically physically safe or operationally deployable.
13. No artificial quantum formulation where classical methods are more appropriate.
14. No duplication of other QuFlow SDK capabilities.
15. Steady-state ≠ dynamic stability; energy balance ≠ islanding capability; DC power flow ≠ AC power flow; simulated recovery ≠ reserves; estimated savings ≠ verified savings; captured CO₂ ≠ avoided CO₂.

## 0.6 Foundational References

| Key | Reference | Topics |
|---|---|---|
| [GLOVER] | J. D. Glover, T. Overbye, M. Sarma — *Power System Analysis and Design* (Cengage) | per-unit, Ybus, power flow, economic dispatch |
| [WOOD] | A. J. Wood, B. F. Wollenberg, G. B. Sheblé — *Power Generation, Operation, and Control* (Wiley) | economic dispatch, unit commitment, OPF, contingency analysis |
| [KERSTING] | W. H. Kersting — *Distribution System Modeling and Analysis* (CRC) | radial feeders, sweep methods, unbalance |
| [MATPOWER] | R. D. Zimmerman, C. E. Murillo-Sánchez, R. J. Thomas — *MATPOWER: Steady-State Operations, Planning and Analysis Tools* (IEEE Trans. Power Syst. 26(1), 2011), doi:10.1109/TPWRS.2010.2051168 | complex-derivative Jacobian, OPF |
| [BARAN-WU] | M. E. Baran, F. F. Wu — *Network reconfiguration in distribution systems for loss reduction and load balancing* (IEEE Trans. Power Delivery 4(2), 1989) | reconfiguration |
| [BILLINTON] | R. Billinton, R. N. Allan — *Reliability Evaluation of Power Systems* (Springer) | COPT, LOLP, LOLE, EENS, series/parallel indices |
| [IEEE-1366] | IEEE Std 1366 — *Guide for Electric Power Distribution Reliability Indices* | SAIFI, SAIDI, CAIDI, MAIFI |
| [JENSEN] | N. O. Jensen — *A Note on Wind Generator Interaction* (Risø-M-2411, 1983); I. Katić et al. (EWEC 1986) | top-hat wake, RSS superposition |
| [DUFFIE] | J. A. Duffie, W. A. Beckman — *Solar Engineering of Thermal Processes* (Wiley) | solar geometry, POA |
| [ASTM-E1049] | ASTM E1049 — *Standard Practices for Cycle Counting in Fatigue Analysis* | rainflow counting |
| [ARPS] | J. J. Arps — *Analysis of Decline Curves* (Trans. AIME 160, 1945) | decline analysis |
| [CRAFT] | B. C. Craft, M. Hawkins — *Applied Petroleum Reservoir Engineering* | material balance |
| [MENON] | E. S. Menon — *Gas Pipeline Hydraulics* (CRC) | Weymouth, compression |
| [SWAMEE-JAIN] | P. K. Swamee, A. K. Jain — *Explicit equations for pipe-flow problems* (J. Hydraulics Div. ASCE 102(5), 1976) | friction factor |
| [RU2000] | R. T. Rockafellar, S. Uryasev — *Optimization of Conditional Value-at-Risk* (J. Risk 2(3), 2000), doi:10.21314/JOR.2000.038 | CVaR LP |
| [KUPIEC] | P. Kupiec — *Techniques for verifying the accuracy of risk measurement models* (J. Derivatives 3(2), 1995) | VaR backtesting |
| [BLACK76] | F. Black — *The pricing of commodity contracts* (J. Financial Economics 3, 1976) | options on forwards |
| [SMITH56] | W. E. Smith — *Various optimizers for single-stage production* (Naval Res. Logistics Q. 3, 1956) | WSPT rule |
| [LUCAS] | A. Lucas — *Ising formulations of many NP problems* (Front. Phys. 2, 2014), doi:10.3389/fphy.2014.00005 | QUBO penalties |
| [FARHI] | E. Farhi, J. Goldstone, S. Gutmann — *A Quantum Approximate Optimization Algorithm* (arXiv:1411.4028, 2014) | QAOA |
| [BERTSIMAS] | D. Bertsimas, J. N. Tsitsiklis — *Introduction to Linear Optimization* (Athena) | simplex, duality |

> Citation discipline: where this course mentions a specific recent study from the product brief (e.g. hybrid quantum-classical AC-OPF experiments), it is presented as *a finding to verify against the primary source*, never as an established fact.

---

# Part I — The Foundation SDK

## 1. Energy-Domain Ontology and Provenance

### 1.1 Assets are described independently of formulations

An asset is a physical object with attributes; a formulation is a mathematical question asked *about* assets. Mixing them is the root of most energy-software bugs (for example, letting a dispatch model mutate a generator's capacity). In `quflow_energy.energy.system`:

| Class | Key attributes | Validation rules |
|---|---|---|
| `Generator` | capacity, marginal cost, min stable generation, ramp, start-up cost, no-load cost, min up/down, emissions factor, availability profile, technology | $0\le P_{min}\le P_{max}$; availability ∈ [0,1] with the right length |
| `Storage` | energy, charge/discharge power, one-way efficiencies, SoC window, terminal SoC, degradation cost | $0<\eta\le1$; $SoC_{min}\le SoC_0\le SoC_{max}$ |
| `Demand` | profile, VoLL, critical fraction, provenance (default **forecast**) | profile length = horizon |
| `GridConnection` | import/export limits and prices, emissions factor | — |

Grid, storage, EV, oil-and-gas and market packages define richer, typed domain models (e.g. `grid.network.Branch` with $r,x,b$, tap and rating) rather than one universal "asset" class with irrelevant fields.

### 1.2 Provenance: measured, estimated, forecast, simulated, synthetic

Every input can carry a `Provenance(kind, source, unit, confidence, model_version, lineage)`. Results inherit the **weakest** evidence class of their inputs:

$$\text{rank}:\; \text{measured}(0) < \text{estimated}(1) < \text{simulated}(2) < \text{forecast}(3) < \text{synthetic}(4),\qquad \text{kind(result)} = \arg\max_{i}\text{rank(kind}_i).$$

```python
from quflow_energy.core import DataKind, Provenance, weakest, TimeSeries, fill_missing
import numpy as np

print(weakest([DataKind.MEASURED, DataKind.FORECAST, DataKind.ESTIMATED]).value)   # forecast
meter = TimeSeries([5.1, 5.3, np.nan, 5.6], provenance=Provenance(DataKind.MEASURED, source="AMI-meter-17"))
filled = fill_missing(meter)
print(filled.values, filled.provenance.kind.value, "|", filled.provenance.notes)
# interpolated points are no longer measurements -> 'estimated'
```

### 1.3 Units

The SDK stores each dimension in one canonical unit (MW, MWh, Mvar, kV, km, per MWh, m³, bar) and converts at the boundary. Converting across dimensions (MW → MWh) raises `UnitError` — power and energy differ by a time integral, which must be explicit.

```python
from quflow_energy.core import convert, UnitError
print(convert(1500, "kW", "MW"), round(convert(1, "MWh", "GJ"), 3), round(convert(1, "bbl", "m3"), 6))
try:
    convert(1, "MW", "MWh")
except UnitError as e:
    print("refused:", e)
```

## 2. Data Quality Before Optimisation

`core.timeseries.quality_report` implements the pre-optimisation checks: missing values, robust outliers, impossible negatives, duplicate or irregular timestamps, and flat-lined sensors.

**Robust z-score.** With median $m$ and median absolute deviation $MAD = \text{median}|x_i-m|$, $z_i = 0.6745\,(x_i-m)/MAD$. The constant makes $z$ comparable to a standard normal score for Gaussian data, while one extreme value cannot inflate the scale (unlike the standard deviation).

```python
from quflow_energy.core import TimeSeries, quality_report
import numpy as np
ts = TimeSeries([10, 11, 10.5, 10.8, 95, 10.9, 10.9, 10.9, 10.9, 10.9, 10.9, 11.0],
                timestamps=[0, 1, 2, 3, 4, 5, 6, 7, 8, 8, 10, 11])
rep = quality_report(ts, z_threshold=6)
print(rep["ok"], rep["issues"])
```

Interpretation: the 95 MW spike is an outlier (perhaps a units error — kW logged as MW?), there is a duplicated timestamp and an irregular gap, and the six identical readings suggest a stuck sensor. None of these may be "fixed" silently; fixes downgrade provenance and are recorded.

## 3. The Modelling Layer

### 3.1 Canonical form

Every model compiles to

$$\min_x\; c^\top x + c_0\quad\text{s.t.}\quad A_{ub}x\le b_{ub},\;\; A_{eq}x=b_{eq},\;\; \ell\le x\le u,\;\; x_j\in\mathbb Z\;(j\in I).$$

Maximisation is handled by negating $c$ internally and restoring the sign in the result. `LinExpr` supports `+ - *` with numbers and the relations `<=`, `>=`, `==`; multiplying two decision variables raises `TypeError` (that is a quadratic model — use the QUBO layer for binary quadratics).

```python
from quflow_energy.optimization import Model, quicksum
m = Model("toy_dispatch")
coal = m.var("coal_mw", 0, 100)
gas = m.var("gas_mw", 0, 80)
m.add(coal + gas == 150, "demand")
m.add(0.9 * coal + 0.4 * gas <= 110, "emissions_t")
m.minimize(30 * coal + 60 * gas)
r = m.solve()
print(r.status, r.objective, r.value(coal), r.value(gas), r.solver, "max violation", r.max_violation)
```

Worked check by hand: without the emissions constraint coal runs at 100 MW and gas at 50 (cost 6,000). Emissions would be $90+20=110$ t — exactly the cap, so the constraint is just binding and the cost stays 6,000. Tighten the cap to 100 t and the solver must shift $\Delta$ MW from coal to gas with $0.9(100-\Delta)+0.4(50+\Delta)=100 \Rightarrow \Delta=20$, cost $=30\cdot80+60\cdot70=6{,}600$.

### 3.2 Model checking

`Model.max_violation(x)` evaluates every constraint, bound and integrality condition at any point $x$. It is how quantum candidates, heuristic answers and imported schedules are checked against the *original* model.

## 4. Solver Orchestration

### 4.1 Backends and selection

| Backend | When | Status semantics |
|---|---|---|
| `highs` (SciPy `linprog`/`milp`) | SciPy installed (`pip install scipy`) — default for production | maps HiGHS status codes; MIP gap from HiGHS |
| `native` | always available (NumPy only) — tests, labs, air-gapped environments, teaching | simplex optimality for LP; tree exhaustion or gap ≤ tolerance for MILP |
| commercial (Gurobi/CPLEX/Xpress) | integration contract (same `SolveResult`) | vendor status mapped to the same vocabulary |

`select_solver("auto")` prefers HiGHS when present. The native engine was cross-validated against HiGHS on randomised LP/MILP instances (identical status and objective) during SDK development; the SDK test-suite runs under both.

### 4.2 The two-phase simplex (native)

1. **Standardise bounds.** Each $x_j$ with finite $\ell_j$ becomes $y_j = x_j-\ell_j\ge0$ (with an extra row $y_j\le u_j-\ell_j$ if $u_j$ is finite); an upper-bounded-only variable becomes $y=u-x\ge0$; a free variable is split $x=y^+-y^-$.
2. **Slacks and artificials.** Inequalities get slacks; rows with negative right-hand side are negated; equalities and negated rows get artificial variables.
3. **Phase I.** Minimise the sum of artificials. A positive optimum proves infeasibility.
4. **Phase II.** Restore the true objective and pivot to optimality. An entering column with no positive entry proves unboundedness.
5. **Anti-cycling.** Dantzig's most-negative reduced cost, switching to Bland's smallest-index rule after a run of degenerate pivots (guaranteed termination [BERTSIMAS]).

### 4.3 Branch-and-bound (native)

Best-first search on LP bounds; branch on the most fractional integer; prune nodes whose bound cannot beat the incumbent; root rounding heuristics (round/ceil/floor then re-solve) produce an early incumbent. At termination:

$$\text{gap} = \frac{|z_{inc}-z_{bound}|}{|z_{inc}|},\qquad \text{status} = \begin{cases}\texttt{optimal} & \text{tree exhausted or gap}\le 10^{-9}\\ \texttt{feasible} & \text{incumbent, gap} > 0 \text{ (reported)}\\ \texttt{time\_limit} & \text{no incumbent}\end{cases}$$

```python
from quflow_energy.optimization import Model, quicksum
import itertools
v, w = [10, 13, 7, 8, 12, 6], [5, 6, 3, 4, 6, 2]
m = Model("knapsack")
z = m.vars("z", 6, binary=True)
m.add(quicksum(w[i] * z[i] for i in range(6)) <= 12)
m.maximize(quicksum(v[i] * z[i] for i in range(6)))
r = m.solve()
brute = max(sum(v[i] * s[i] for i in range(6)) for s in itertools.product([0, 1], repeat=6)
            if sum(w[i] * s[i] for i in range(6)) <= 12)
print(r.status, r.objective, brute, "nodes:", r.nodes, "gap:", r.mip_gap)
```

> **Scale guidance.** The native engine is dense and pedagogical. It proves optimality on the small and medium instances used in the labs. Production day-ahead unit commitment, transmission expansion or refinery planning belong on HiGHS or a commercial MIP solver through the same contract. The SDK reports `feasible`/`time_limit` honestly when a solve is cut short.

### 4.4 Infeasibility diagnosis by elastic relaxation

For every constraint $g_k(x)\le0$ add $s_k\ge0$ and solve $\min\sum s_k$ s.t. $g_k(x)-s_k\le0$ (equalities get $s_k^+ - s_k^-$). Non-zero $s_k$ name the constraints that must be relaxed and by how much.

```python
from quflow_energy.optimization import Model, diagnose_infeasibility
m = Model("site")
p = m.var("charging_kw", 0, 100)
m.add(p >= 140, "fleet_needs_140kW")
m.add(p <= 120, "transformer_limit")
print(m.solve().status, diagnose_infeasibility(m))
```

## 5. Multi-Objective Optimisation

| Method | Statement | Strength | Weakness |
|---|---|---|---|
| Weighted sum | $\min\sum_k w_kf_k$ | simple | misses non-convex frontier points; weights hide trade-offs |
| Lexicographic | optimise $f_1$, constrain $f_1\le(1+\epsilon)f_1^*$, then $f_2$… | encodes strict priorities | sensitive to tolerances |
| ε-constraint | $\min f_1$ s.t. $f_2\le\varepsilon$ swept | traces full frontier incl. non-convex | many solves |
| Pareto filter | keep non-dominated points | post-processing | — |

```python
from quflow_energy.optimization import Model, epsilon_constraint
m = Model("mix")
coal, gas = m.var("coal", 0, 10), m.var("gas", 0, 10)
m.add(coal + gas == 10)
cost, emis = 20 * coal + 50 * gas, 1.0 * coal + 0.4 * gas
for p in epsilon_constraint(m, cost, emis, [10, 8, 6, 4]):
    print(p)
```

Each step of $-2$ t of emissions costs $(50-20)/(1.0-0.4)\cdot 2=100$: the **marginal abatement cost** is 50 per tonne, constant here because the model is linear with one substitution.

## 6. Scenarios, Risk and Robustness

For decisions $d$ evaluated over scenarios $s$ with probabilities $p_s$:

* **Expected value** $E[f]=\sum_s p_sf_s$.
* **Value-at-Risk** $\text{VaR}_\alpha(L)=\min\{\ell: P(L\le\ell)\ge\alpha\}$.
* **Conditional VaR** (Rockafellar–Uryasev) $\text{CVaR}_\alpha(L)=\min_\zeta\;\zeta+\frac{1}{1-\alpha}E[(L-\zeta)^+]$ — coherent, convex, LP-representable.
* **Regret** $R_{ds}=\max_{d'}V_{d's}-V_{ds}$; minimax regret chooses $\arg\min_d\max_sR_{ds}$.
* **Tornado** one-at-a-time swings, ranked by output range.

```python
from quflow_energy.scenarios import Scenario, ScenarioSet, regret_table
import numpy as np
ss = ScenarioSet([Scenario("low", 0.3), Scenario("mid", 0.5), Scenario("high", 0.2)])
loss = [10.0, 25.0, 80.0]
print("E", ss.expected(loss), "VaR90", ss.var(loss, 0.9), "CVaR90", ss.cvar(loss, 0.9))
print(regret_table(np.array([[100, 60, 20], [80, 70, 40]]))["minimax_regret_decision"])
```

## 7. The Quantum and Hybrid Layer

### 7.1 When is a problem eligible?

`assess_eligibility(model)` classifies variables. Only all-binary (sub)problems map to a QUBO. Continuous physics — power flow, battery electrochemistry, reservoir flow, hydraulics — **stays classical**. A typical hybrid decomposition:

```
binary layer (which units/switches/sites/wells)  →  QUBO samplers (research)  ┐
                                                                              ├→ classical evaluation on the ORIGINAL model
continuous layer (MW, voltages, flows, SoC)      →  LP/NLP/power flow          ┘     → feasibility repair → benchmark → audit
```

### 7.2 QUBO and Ising algebra

QUBO: $E(x)=x^\top Qx+c$, $x\in\{0,1\}^n$, $Q$ upper-triangular (symmetric parts folded: $U_{ij}=Q_{ij}+Q_{ji}$ for $i<j$).
Substituting $x_i=(1-s_i)/2$, $s_i\in\{-1,+1\}$:

$$J_{ij}=\frac{Q_{ij}}{4},\qquad h_i=-\Big(\frac{Q_{ii}}{2}+\sum_{j\ne i}\frac{Q_{ij}}{4}\Big),\qquad \text{const}=c+\sum_i\frac{Q_{ii}}2+\sum_{i<j}\frac{Q_{ij}}{4}.$$

**Derivation of $h_i$.** $Q_{ii}x_i = Q_{ii}(1-s_i)/2$ contributes $-Q_{ii}/2$ to $h_i$. For $i<j$, $Q_{ij}x_ix_j=\frac{Q_{ij}}4(1-s_i-s_j+s_is_j)$ contributes $-Q_{ij}/4$ to both $h_i$ and $h_j$, $Q_{ij}/4$ to $J_{ij}$ and $Q_{ij}/4$ to the constant.

### 7.3 Constraints as penalties

* Equality $a^\top x=b$: add $P(a^\top x-b)^2 = P\left[\sum_i a_i^2x_i + 2\sum_{i<j}a_ia_jx_ix_j - 2b\,a^\top x + b^2\right]$ (using $x_i^2=x_i$).
* Inequality $a^\top x\le b$ with integer data: introduce slack $s=\sum_k w_ky_k\in[0, b-\min a^\top x]$ encoded in $\lceil\log_2(s_{max}+1)\rceil$ bits (last weight capped so the range is exact), then penalise $(a^\top x+s-b)^2$.
* **Penalty bound.** For a linear objective, any infeasible assignment violates at least one integer constraint by ≥1, so its penalty is ≥P. Choosing $P > \sum_j|c_j|$ (the objective's full range on the cube) guarantees no infeasible point beats every feasible one.

```python
from quflow_energy.optimization import Model, quicksum
from quflow_energy.quantum import from_binary_model, exhaustive, ising_energy, penalty_bound
v, w = [10, 13, 7, 8], [5, 6, 3, 4]
m = Model("ks")
x = m.vars("x", 4, binary=True)
m.add(quicksum(w[i] * x[i] for i in range(4)) <= 9)
m.maximize(quicksum(v[i] * x[i] for i in range(4)))
q = from_binary_model(m)
print("qubits", q.n, "(4 decisions + slack)", "penalty", penalty_bound(m))
best = exhaustive(q).best
J, h, c = q.to_ising()
print(best[:4], q.energy(best), ising_energy(J, h, c, 1 - 2 * best))
```

### 7.4 Samplers — and what they are not

| Sampler | Nature | Honest label |
|---|---|---|
| `exhaustive` | enumerates $2^n$ states (n ≤ 22) | exact reference |
| `simulated_annealing` | Metropolis single-flip with geometric β schedule | *quantum-inspired classical heuristic* |
| `qaoa` | depth-p QAOA on an exact NumPy statevector (n ≤ 16), parameters by grid + hill-climb | **noiseless emulation, not hardware** |

QAOA state: $|\psi(\gamma,\beta)\rangle=\prod_{l=1}^p e^{-i\beta_lB}e^{-i\gamma_lC}|+\rangle^{\otimes n}$, $B=\sum_iX_i$, $C=\mathrm{diag}(E(x))$. The SDK reports the expected energy, ground-state probability and approximation ratio.

### 7.5 Fair benchmarking

`quantum.benchmark(model)` runs the classical MILP (reference), then each sampler; **every candidate is decoded, repaired if needed, and re-evaluated on the original model**. The verdict comes from a fixed vocabulary:

* "QUBO samplers matched the classical optimum on this instance; no runtime or quality advantage is implied"
* "classical baseline outperformed at least one QUBO sampler on this instance"
* "no feasible quantum/QUBO candidate — negative result recorded"

Minimum benchmark protocol for any claim beyond this vocabulary: equal instances; strong baselines (HiGHS/CP-SAT/tuned heuristics) with equal wall-clock budgets; end-to-end time including compilation, queueing and post-processing; repeated runs with confidence intervals; scaling series; published negative results.

## 8. Governance, Audit and the Safety Boundary

### 8.1 Hash-chained audit ledger

Record $k$ stores $h_k=\text{SHA256}(\text{record}_k\,\|\,h_{k-1})$. Changing any historical field changes its hash and breaks every later link.

```python
from quflow_energy.core import AuditLedger
led = AuditLedger()
led.record("dispatch_run", {"objective": 6000, "solver": "native"})
led.record("approval", {"by": "control-room-lead"})
print(len(led), led.verify())
led.entries[0]["payload"]["objective"] = 5000          # tamper
print("after tamper:", led.verify())
```

### 8.2 The executable safety boundary

```python
from quflow_energy.core import guard_action, SafetyBoundaryError, Recommendation, ApprovalWorkflow
for action in ("operate_breaker", "override_bms_limit", "operate_bop", "submit_live_order"):
    try:
        guard_action(action)
    except SafetyBoundaryError as e:
        print("blocked:", action)
rec = Recommendation("Evening BESS schedule", {"mwh": 12}, "optimal", prepared_by="analyst_a")
wf = ApprovalWorkflow(["analyst_a", "engineer_b"])
try:
    wf.approve(rec, "analyst_a", validated=True)
except SafetyBoundaryError as e:
    print("maker-checker:", e)
print(wf.approve(rec, "engineer_b", validated=True).approved)
```

Any future operational integration requires: explicit customer authorisation; validated interfaces; independent engineering verification; approved procedures; independent interlocks; human authorisation; complete auditability. Quantum- and AI-generated recommendations pass exactly the same gates.

## 9. Developer Surfaces

### 9.1 Python

```python
import quflow_energy as qe
from quflow_energy.energy import EnergySystem, dispatch
print(qe.info()["solvers"])
s = EnergySystem("regional", periods=4)
s.add_generator(name="solar", capacity_mw=100, marginal_cost=0, technology="solar", availability=[0, 0.6, 0.9, 0.2])
s.add_generator(name="gas", capacity_mw=120, marginal_cost=70, emissions_t_per_mwh=0.4)
s.add_storage(name="bess", energy_mwh=80, charge_mw=40, discharge_mw=40)
s.add_demand("load", [70, 90, 110, 120])
r = dispatch(s)
print(r.status, round(r.objective, 1), {k: v.round(1).tolist() for k, v in r.generation.items()})
print(r.to_recommendation("4-period dispatch").limitations)
```

### 9.2 REST (v1) and CLI

| Route | Body | Returns |
|---|---|---|
| `GET /v1/info` | — | version, solvers, packages |
| `POST /v1/dispatch` | `{periods, demand_mw[], generators[], storage[]?, emissions_cap_t?}` | status, schedule, cost breakdown, audit hash |
| `POST /v1/grid/powerflow` | `{buses[], lines[], transformers[]?, loads[], generators[], method}` | voltages, flows, losses, violations, assumptions, audit hash |
| `POST /v1/qubo/benchmark` | `{values[], weights[], capacity, methods?}` | benchmark records and verdict |

The handlers live in `quflow_energy.service` (transport-independent); `create_app()` wraps them in FastAPI when installed. The CLI calls the same handlers:

```bash
quflow-energy info
quflow-energy feeder-demo --sections 8
quflow-energy powerflow request.json
```

```python
from quflow_energy import service
out = service.handle_powerflow({
    "buses": [{"name": "A", "voltage_kv": 11, "bus_type": "slack"}, {"name": "B", "voltage_kv": 11}],
    "lines": [{"name": "L", "from_bus": "A", "to_bus": "B", "r_pu": 0.01, "x_pu": 0.05}],
    "loads": [{"name": "l", "bus": "B", "p_mw": 1.0}], "generators": [{"name": "s", "bus": "A"}]})
print(out["converged"], round(out["vm"]["B"], 5), out["assumptions"][0], len(out["audit"]))
```

---

# Part II — The Twenty Energy Domains

Every domain chapter follows the same twelve-part pattern: **(1)** real-world problem and users · **(2)** required data · **(3)** formulation · **(4)** derivations and worked example · **(5)** classical computational approach · **(6)** quantum/hybrid assessment · **(7)** implementation with QuFlow · **(8)** validation and acceptance criteria · **(9)** limitations and safety boundary · **(10)** integrations · **(11)** commercial value · **(12)** companion labs.

---

## E.1 Power-Grid Optimization (Labs 1–50)

### E.1.1 Problem and users
Transmission planners, system operators' study engineers and IPP grid-connection teams must answer: *Is this operating point within voltage and thermal limits? Which generators should run to serve load at least cost without overloading lines? What happens if a line trips?* The same physics underlies dispatch, market clearing and planning.

### E.1.2 Data
Bus list with nominal kV and type; branch $r,x,b$ (or ohms/km + length), transformer impedance on own base and taps; loads $P,Q$; generator $P$, voltage set-point, $Q$ limits, costs; branch ratings (MVA). Provenance matters: impedances from asset databases are often estimated.

### E.1.3 Formulations

**AC power flow** (bus $i$, $Y=G+jB$):
$$P_i=\sum_k|V_i||V_k|(G_{ik}\cos\theta_{ik}+B_{ik}\sin\theta_{ik}),\qquad Q_i=\sum_k|V_i||V_k|(G_{ik}\sin\theta_{ik}-B_{ik}\cos\theta_{ik}).$$

**DC power flow**: $P=B'\theta$, $f_{ij}=(\theta_i-\theta_j)/x_{ij}$.

**DC optimal power flow**:
$$\min\sum_g c_gP_g\quad\text{s.t.}\quad \sum_{g\in i}P_g-D_i=\sum_{l\in\delta^+(i)}f_l-\sum_{l\in\delta^-(i)}f_l,\;\; f_l=\tfrac{S_b}{x_l}(\theta_{fr(l)}-\theta_{to(l)}),\;\;|f_l|\le F_l,\;\;\underline P_g\le P_g\le\overline P_g .$$

**Economic dispatch with quadratic costs**: $\min\sum_g(a_g+b_gP_g+c_gP_g^2)$ s.t. $\sum P_g=D$.

### E.1.4 Derivations and worked examples

**Per-unit.** With $S_b=100$ MVA and $V_b=132$ kV, $Z_b=V_b^2/S_b=174.24\,\Omega$. A 40 km line with $0.08+j0.4\,\Omega$/km has $z=(3.2+j16)/174.24=0.0184+j0.0918$ pu.

**Newton–Raphson.** Stack unknowns $x=[\theta_{pv\cup pq},|V|_{pq}]$ and mismatches $F(x)=[\Delta P_{pv\cup pq},\Delta Q_{pq}]$. Then $x\leftarrow x-J^{-1}F$ with $J=\partial F/\partial x$. Using $S=V\odot\overline{I}$, $I=YV$:
$$\frac{\partial S}{\partial|V|}=\mathrm{diag}(V)\,\overline{Y\mathrm{diag}(V/|V|)}+\overline{\mathrm{diag}(I)}\,\mathrm{diag}(V/|V|),\qquad
\frac{\partial S}{\partial\theta}=j\,\mathrm{diag}(V)\,\overline{\big(\mathrm{diag}(I)-Y\mathrm{diag}(V)\big)}.$$
Convergence is quadratic near the solution: mismatch typically drops $10^{-1}\to10^{-3}\to10^{-7}\to10^{-14}$.

**Losses.** $P_{loss}=\sum_iP_i$ (sum of all injections). For a single line, $P_{loss}=|I|^2r$ — the SDK test-suite checks both.

**Why DC power flow works (and when it fails).** For $r\ll x$, $G_{ik}\approx0$ and $B_{ik}\approx-1/x_{ik}$; with $|V|\approx1$ and small angles, $P_i\approx\sum_k(\theta_i-\theta_k)/x_{ik}$. The neglected terms scale with $r/x$, so on distribution feeders (R/X ≈ 0.5–2) DC errors become large and losses — ignored entirely — become material (Labs 11–20 measure this).

**LMP worked example (3-bus triangle, equal reactances).** Generator 1 (cost $c_1$) at bus 1, generator 2 ($c_2>c_1$) at bus 2, load $D$ at bus 3, line 1–3 limited to $F$. PTDFs to bus 3: injection at bus 1 → ⅔ on 1–3, ⅓ on 1–2–3; injection at bus 2 → ⅓ on 1–3 (path 2–1–3), ⅔ on 2–3. If $\tfrac23D>F$ the limit binds:
$$\tfrac23P_1+\tfrac13P_2=F,\quad P_1+P_2=D\;\Rightarrow\;P_2=2D-3F,\qquad \text{LMP}_3=\frac{\partial\text{cost}}{\partial D}=-c_1+2c_2 .$$
With $c_1=20$, $c_2=50$, $D=200$, $F=120$: $P_2=40$ MW, $\text{LMP}_3=80$ — **above both generator costs**, the classic counter-intuitive congestion result.

```python
from quflow_energy.grid import GridModel, dc_opf, validate_with_ac
g = GridModel("tri", 100)
for n in "123":
    g.add_bus(n, 230, "slack" if n == "1" else "pq")
g.add_generator("G1", "1", cost=20, p_max=1000); g.add_generator("G2", "2", cost=50, p_max=1000)
for a, b, cap in [("1", "2", 1000), ("1", "3", 120), ("2", "3", 1000)]:
    g.add_line(a + b, a, b, r_pu=0.01, x_pu=0.1, rating_mva=cap)
g.add_load("D3", "3", 200)
o = dc_opf(g)
print(o["dispatch_mw"], o["congested"], {k: round(v, 3) for k, v in o["lmp"].items()}, round(o["congestion_rent"], 1))
ac = validate_with_ac(g, o["dispatch_mw"])
print("AC check of the DC dispatch:", ac.converged, "losses", round(ac.losses_mw, 2), "MW, max loading",
      round(max(ac.loading_pct.values()), 1), "%")
```

The AC check shows the DC-optimal dispatch overloads line 1–3 slightly once losses and reactive flows appear — exactly why DC-OPF outputs are never operational instructions without AC validation.

**Economic dispatch (λ-iteration).** KKT: $b_g+2c_gP_g=\lambda$ for units strictly inside their limits; $P_g(\lambda)=\mathrm{clip}((\lambda-b_g)/2c_g)$; bisection on $\lambda$ until $\sum P_g(\lambda)=D$. $\lambda$ is the system incremental cost.

**N-1 via LODF.** $f_l^{post}=f_l+\text{LODF}_{lk}f_k$, $\text{LODF}_{lk}=\frac{(H_{l,m}-H_{l,n})}{1-(H_{k,m}-H_{k,n})}$ for outage of $k=(m,n)$. A denominator of zero identifies a bridge (islanding outage).

```python
from quflow_energy.grid import GridModel, ptdf, lodf, n_minus_1
import numpy as np
g = GridModel("mesh", 100)
for n, t in [("1", "slack"), ("2", "pq"), ("3", "pq"), ("4", "pq")]:
    g.add_bus(n, 132, t)
g.add_generator("G1", "1")
for a, b, x in [("1", "2", 0.05), ("1", "3", 0.08), ("2", "4", 0.06), ("3", "4", 0.05), ("2", "3", 0.1)]:
    g.add_line(a + b, a, b, r_pu=0.0, x_pu=x, rating_mva=100)
for b, p in [("2", 50), ("3", 60), ("4", 75)]:
    g.add_load("L" + b, b, p)
print(np.round(lodf(g), 3))
rep = n_minus_1(g, "dc")
print({k: v["overloads"] for k, v in rep.items()})
```

### E.1.5 Classical approach and complexity
AC power flow: Newton with sparse LU, $O(n^{1.x})$ per iteration in practice; 3–6 iterations. DC-OPF: LP, polynomial (interior point) or simplex. AC-OPF: non-convex NLP (interior-point solvers; convex relaxations — SOCP/SDP — give bounds). N-1: one factorisation + rank-one updates (LODF).

### E.1.6 Quantum/hybrid assessment
| Sub-problem | Eligible? | Reason |
|---|---|---|
| AC power flow / AC-OPF | **No** | continuous, non-linear physics; discretising voltages/angles explodes qubit counts and loses accuracy |
| DC-OPF | No | an LP — polynomial classically |
| Contingency *selection* (which subset to study in depth) | Research | combinatorial screening; must be validated by full contingency analysis |
| Unit commitment / switch status | Research | binary layer of a hybrid decomposition (E.4, E.8) |

### E.1.7 Implementation notes
`grid.GridModel` (typed buses, branches, transformers, shunts, versioning) → `ac_power_flow` (Newton, optional Q-limit PV→PQ switching) · `dc_power_flow` · `ptdf` · `lodf` · `dc_opf` (+ finite-difference LMPs, congestion rent) · `validate_with_ac` · `n_minus_1`.

### E.1.8 Validation and acceptance criteria
* Two-bus analytic loss equals $|I|^2r$ to $10^{-9}$; $\sum P_i$ equals branch-loss sum.
* Newton solution equals an independent Gauss–Seidel solution to $10^{-12}$ on meshed cases.
* DC flows equal PTDF·injections; LODF predictions equal brute-force re-solves to $10^{-6}$ MW.
* DC-OPF LMPs equal analytic values on the 3-bus triangle; uncongested LMPs are uniform.
* For benchmark networks (IEEE test cases via a validated engine such as pandapower/MATPOWER), voltages agree to 1e-6 pu — performed in the integration test-suite once adapters are connected.

### E.1.9 Limitations and boundary
Steady state only; balanced positive sequence; no dynamics, protection, short-circuit or stability. `secure=True` means "no steady-state limit violated at this operating point" and nothing more. QuFlow never claims N-1 compliance without the utility's AC contingency study, and never executes switching.

### E.1.10 Integrations
pandapower (BSD, Python, balanced & some three-phase), MATPOWER (BSD, MATLAB), PowerModels.jl (Julia, OPF formulations incl. relaxations), PSS/E and PowerFactory (commercial, dynamic studies) — via adapters converting `GridModel` to native formats and normalising results.

### E.1.11 Commercial value
Developer-first, auditable study automation (thousands of scenarios), transparent LMP and congestion analytics for IPPs and regulators, and a consistent bridge from planning models to market models.

### E.1.12 Labs
1–10 AC power flow from scratch · 11–20 DC vs AC error vs R/X · 21–30 DC-OPF + LMP · 31–40 N-1 with LODF · 41–50 economic dispatch λ-iteration vs PWL LP.

---

## E.2 Renewable-Energy Allocation (Labs 51–100)

### E.2.1 Problem and users
Renewable developers, hybrid-plant operators and green-hydrogen projects must decide where each MWh goes — export, storage, electrolyser, on-site industry — and how much is curtailed, under grid-connection caps and contracts.

### E.2.2 Data
Hourly (or sub-hourly) generation profiles (forecast or historical, with provenance), sink capacities and values, export limits, contract volumes, storage parameters.

### E.2.3 Formulation
$$\max\sum_{t,k}\Delta t\,v_{kt}a_{kt}-c^{curt}\sum_t c_t+\sum_t\Delta t\,v^{dis}dis_t\quad\text{s.t.}\quad\sum_ka_{kt}+c_t+ch_t=r_t,\;\;0\le a_{kt}\le\bar a_{kt},\;\;\sum_t\Delta t\,a_{kt}\ge E^{min}_k$$
with storage dynamics $SoC_t=SoC_{t-1}+\Delta t(\sqrt\eta\,ch_t-dis_t/\sqrt\eta)$.

### E.2.4 Derivations and worked example
**Separability theorem.** Without storage or contract-volume coupling, the LP decomposes into independent hourly *fractional knapsacks*: fill sinks in decreasing value; the greedy solution is optimal (exchange argument: moving $\epsilon$ MWh from a higher- to a lower-value sink can only reduce the objective). Labs 51–60 prove this numerically.

**Capacity factor.** $CF=\frac{1}{P_r}\int_0^\infty P(v)f(v)\,dv$, Weibull $f(v)=\frac kc(v/c)^{k-1}e^{-(v/c)^k}$, mean $\bar v=c\,\Gamma(1+1/k)$.

**Worked example.** Solar-wind plant, 105 MW midday peak, export cap 40 MW (value 50), electrolyser 20 MW (35), industry 15 MW (60). At noon ($r=105$): industry 15, export 40, electrolyser 20 → 75 MW used, 30 MW curtailed.

```python
import numpy as np
from quflow_energy.energy.renewables import Sink, allocate
r = np.array([0,0,0,0,0,5,20,45,70,90,100,105,110,100,90,70,45,20,5,0,0,0,0,0], float)
T = len(r)
sinks = [Sink("export", [50.0]*T, [40.0]*T), Sink("electrolyser", [35.0]*T, [20.0]*T), Sink("industry", [60.0]*T, [15.0]*T)]
base = allocate(r, sinks)
store = allocate(r, sinks, storage={"energy_mwh": 80, "power_mw": 20, "eta": 0.9, "discharge_value": 80})
print(f"curtailed {base['curtailed_mwh']:.0f} -> {store['curtailed_mwh']:.0f} MWh; value {base['objective']:.0f} -> {store['objective']:.0f}")
```

### E.2.5 Classical approach
LP (simplex/interior point); greedy where separable; ε-constraint for cost-vs-utilisation trade-offs; multi-period with storage.

### E.2.6 Quantum assessment
Not eligible: continuous LP with polynomial algorithms. Discrete *portfolio composition* (which projects to build) can be a binary research problem (see E.10 site selection).

### E.2.7–E.2.8 Implementation, validation
`energy.renewables.allocate` · `energy.wind.capacity_factor` · Acceptance: every MWh accounted for (allocated + curtailed = available); greedy = LP where separable; storage cannot reduce value; SoC recursion holds hour-by-hour.

### E.2.9 Limitations
Perfect foresight inside the horizon; synthetic values; grid-code ramp limits and curtailment rules (pro-rata, compensation) are jurisdiction-specific inputs.

### E.2.10–E.2.12 Integrations, value, labs
Integrate SAM/pvlib-class tools for PV yield and specialist wake/yield tools for wind. Value: transparent curtailment economics for hybrid and Power-to-X projects. Labs: 51–60 allocation · 61–70 storage value · 71–80 Weibull CF · 81–90 portfolio sizing · 91–100 ε-constraint frontier.

---

## E.3 Electricity Demand Forecasting (Labs 101–150)

### E.3.1 Problem and users
Utilities, system operators, retailers and microgrid operators need short-term (hours–days) and medium-term forecasts that feed dispatch, procurement and storage scheduling — with honest uncertainty.

### E.3.2 Data
Historical load (with quality flags), temperature (actuals for training, **forecasts** at prediction time), calendar, holidays, special events, tariff changes. Revised data must be time-stamped by publication.

### E.3.3 Methods
* Baselines: naive $\hat y_{t+h}=y_t$; seasonal naive $\hat y_{t+h}=y_{t+h-s}$.
* Ridge regression $\hat\beta=(Z^\top Z+\lambda P)^{-1}Z^\top y$, intercept unpenalised, features standardised with **training-only** statistics.
* Probabilistic intervals from calibration-window residual quantiles; scored with pinball loss and coverage.

### E.3.4 Derivations
**Ridge.** Minimise $\|y-Z\beta\|^2+\lambda\beta^\top P\beta$; gradient $-2Z^\top(y-Z\beta)+2\lambda P\beta=0\Rightarrow(Z^\top Z+\lambda P)\beta=Z^\top y$. $\lambda>0$ makes the system well-conditioned under collinear features (e.g. sin/cos hour plus peak indicators).

**Pinball loss** $L_\tau(y,q)=\max(\tau(y-q),(\tau-1)(y-q))$ is minimised in expectation by the $\tau$-quantile — the proper scoring rule for quantile forecasts.

**Value of accuracy.** If forecast error forces real-time purchases at $c_p>c_b$, expected cost rises with error; the cost gap vs perfect foresight is the **value of perfect information** for that decision (Labs 141–150).

```python
import numpy as np
from quflow_energy.markets.forecasting import RidgeForecaster, mae, seasonal_naive, rolling_origin
rng = np.random.default_rng(7)
n = 24 * 35; h = np.arange(n) % 24; dow = (np.arange(n) // 24) % 7
temp = 22 + 6 * np.sin((h - 9) / 24 * 2 * np.pi) + rng.normal(0, 1.5, n)
y = 100 + 25 * np.exp(-((h - 19) / 2.5) ** 2) - 8 * (dow >= 5) + 2 * np.maximum(temp - 24, 0) + rng.normal(0, 3, n)
X = np.column_stack([np.sin(2*np.pi*h/24), np.cos(2*np.pi*h/24), dow >= 5, np.maximum(temp-24, 0), np.exp(-((h-19)/2.5)**2)]).astype(float)
model = RidgeForecaster(1.0).fit(X[:-24], y[:-24])
print("ridge MAE", round(mae(y[-24:], model.predict(X[-24:])), 2), "| seasonal-naive MAE", round(mae(y[-24:], seasonal_naive(y[:-24], 24)), 2))
print(rolling_origin(y, lambda hist, H: np.asarray(hist)[-168:].reshape(7, 24).mean(0)[:H], 24 * 14))
```

### E.3.5–E.3.6 Classical approach; quantum assessment
Statistical/ML forecasting is classical. Quantum ML for load forecasting is not recommended for product use: no demonstrated advantage, and model risk governance would be harder. Research only, behind the same baselines.

### E.3.8 Validation
Rolling-origin evaluation with the forecaster only seeing $y_{1:o}$; skill vs seasonal naive; calibration of intervals on held-out data; drift monitoring.

### E.3.9 Limitations
Synthetic data in the labs; production forecasts must use weather forecasts (not actuals) and model regime changes (electrification, EV adoption, tariff reforms).

### E.3.12 Labs
101–110 baselines & metrics · 111–120 ridge normal equations · 121–130 rolling origin & skill · 131–140 intervals & pinball · 141–150 value of accuracy.

---

## E.4 Energy Distribution Optimization (Labs 151–200)

### E.4.1 Problem and users
Distribution utilities and DSOs plan feeders, capacitors, reconfiguration and DER connections; developers need hosting-capacity screening; regulators want loss reduction.

### E.4.2 Data
Feeder topology (GIS-derived, often incomplete), conductor impedances, transformer ratings, load profiles (AMI), DER inventories, switch locations and status.

### E.4.3 Formulations
* **Backward/forward sweep**: $I_k=\sum_{j\in\text{down}(k)}\overline{S_j/V_j}$; $V_k=V_{k-1}-Z_kI_k$.
* **Hosting capacity**: $HC=\max\{P\ge0: V_{min}\le|V_i(P)|\le V_{max},\ \text{loading}_l(P)\le100\%\}$ — *criteria stated explicitly*.
* **Reconfiguration**: choose open switches so the network is a spanning tree minimising $P_{loss}$.
* **Capacitor screening**: rank $(bus,Q_c)$ by $\Delta P_{loss}$.

### E.4.4 Derivations and worked example
**Voltage rise from DG.** Across a line $R+jX$ carrying power from a DG at bus $j$ toward the source, $\Delta V\approx(RP-XQ)/V$. Injecting active power raises the voltage; absorbing reactive power ($Q<0$ from the DG's perspective, pf < 1) offsets it. Hence volt-var settings raise hosting capacity until a thermal limit binds (Labs 171–180).

**Loss sensitivity to capacitors.** $P_{loss}\approx\sum_kR_k(P_k^2+Q_k^2)/V_k^2$; a capacitor at bus $m$ reduces $Q_k$ on all upstream branches by $Q_c$, so losses fall until upstream $Q_k$ changes sign — beyond that, overcompensation raises losses again (U-shaped curve).

```python
from quflow_energy.grid import synthetic_feeder, ac_power_flow, hosting_capacity, capacitor_screening
f = synthetic_feeder(8)
r = ac_power_flow(f)
print("min V", round(min(r.vm.values()), 4), "losses kW", round(r.losses_mw * 1000, 1))
for pf in (1.0, 0.95):
    hc = hosting_capacity(f, "B8", pf=pf)
    print(f"HC at B8, pf {pf}: {hc['hosting_capacity_mw']:.2f} MW, binding = {hc['binding']} ({hc['note']})")
print(capacitor_screening(f)["ranked"][0])
```

**Reconfiguration count.** A network with $n$ buses and $m$ in-service-or-switchable branches needs $m-(n-1)$ open; the candidates are $\binom{s}{m-n+1}$ open-sets of the $s$ switches, filtered by radiality. Growth is combinatorial — the motivation for heuristics (Baran–Wu branch exchange) and QUBO research.

### E.4.5 Classical approach
Sweep or Newton power flow; bisection for hosting capacity (assumes monotone violation — verify on meshed systems); MILP with radiality constraints (single-commodity flow or spanning-tree constraints) for large reconfiguration; time-series hosting capacity with unbalanced engines for interconnection.

### E.4.6 Quantum assessment
Switch configuration is a natural binary research candidate: decision bits per switch, radiality as penalties, loss evaluated by classical power flow (hybrid loop). Must be benchmarked against MILP reconfiguration and Baran–Wu heuristics; every candidate validated by AC power flow.

### E.4.8 Validation
Sweep = Newton to $10^{-8}$; HC bisection = SDK within tolerance; reconfiguration option count = independently counted spanning trees; best option feasible.

### E.4.9 Limitations
Balanced equivalent only; unbalanced three-phase studies (OpenDSS-class) are required for real interconnection decisions; protection coordination and fault levels are outside scope; switching recommendations are never executed by QuFlow.

### E.4.12 Labs
151–160 sweep · 161–170 capacitors · 171–180 hosting capacity · 181–190 reconfiguration · 191–200 transformer balancing.

---

## E.5 Energy Storage Scheduling (Labs 201–250)

### E.5.1 Problem and users
BESS operators, C&I sites, utilities and VPPs schedule charge/discharge for arbitrage, peak shaving, firming and reserve — without destroying battery life.

### E.5.2 Data
Energy and power ratings, efficiencies (RTE and its split), SoC window, warranty throughput, price/tariff series, site load and PV, degradation model parameters (calibrated).

### E.5.3 Formulation
$$\min\sum_t\Delta t[\pi_tm_t-\pi^x_te_t+c_{deg}d_t]+DC\cdot\bar m\;\;\text{s.t.}\;\;L_t-PV_t+c_t-d_t=m_t-e_t,\;\;E_t=E_{t-1}+\Delta t(\eta c_t-d_t/\eta),\;\;m_t\le\bar m,\;\;E_T\ge E_0 .$$
Optional binary $y_t$ prevents simultaneous charge/discharge.

### E.5.4 Derivations and worked example
**Two-price arbitrage.** Prices $\{p_L,p_L,p_H,p_H\}$, 1 MW, start empty, RTE $\eta^2$: charge 2 MWh at $p_L$, store $2\eta$, discharge $2\eta^2$ MWh at $p_H$; value $=2\eta^2p_H-2p_L$. Profitable iff $p_H/p_L>1/\eta^2$ — at RTE 0.88 the spread must exceed 13.6 %.

**Terminal condition.** Without $E_T\ge E_0$ the optimiser sells the initial energy for free; every QuFlow storage model includes it.

**When the LP charges and discharges simultaneously.** With $\pi_t<0$ and capped export, burning energy through losses earns money; LP sets both $c_t,d_t>0$. Fix with a mode binary when the PCS cannot physically do it (Labs 241–250).

**Rainflow and degradation.** Rainflow extracts closed cycles $(d_i,w_i)$; damage $D=\sum w_i/N(d_i)$, $N(d)=N_{ref}(d/d_{ref})^{-k}$. Throughput cost $c_{deg}=C_{repl}/(N\cdot DoD\cdot(1+EoL)/2)$ per MWh.

```python
import numpy as np
from quflow_energy.storage import BatterySystem, optimise_dispatch, degradation
price = np.array([40,35,30,30,32,40,60,85,90,70,55,45,40,42,50,65,90,140,160,130,95,70,55,45], float)
b = BatterySystem("bess", 4, 2, 2, chemistry="LFP", round_trip_efficiency=0.9)
for cdeg in (0, 20, 60):
    r = optimise_dispatch(b, price, degradation_cost_per_mwh=cdeg)
    print(f"c_deg {cdeg:3d}: revenue {r['savings']:7.1f}, throughput {r['throughput_mwh']:.2f} MWh, cycles {r['equivalent_full_cycles']:.2f}")
print("illustrative c_deg:", round(degradation.degradation_cost_per_mwh(250_000, 6000), 1), "per MWh")
```

### E.5.5 Classical approach
LP for dispatch; MILP when exclusivity or minimum power matters; rolling-horizon MPC with forecasts; stochastic programming for price uncertainty.

### E.5.6 Quantum assessment
Not eligible: continuous SoC physics. Discrete *bid-block selection* or multi-site investment choices could be binary sub-problems.

### E.5.8 Validation
SoC recursion exact; analytic toy matches; bill recomputation equals LP objective; rainflow equals ASTM reference; pricing degradation never increases throughput.

### E.5.9 Limitations
Linear efficiency; no thermal model; degradation coefficients illustrative. SoC is an estimate (BMS EKF); QuFlow never overrides BMS limits.

### E.5.12 Labs
201–210 simulation · 211–220 arbitrage · 221–230 peak shaving · 231–240 rainflow & degradation · 241–250 negative prices & binaries.

---

## E.6 EV Charging Coordination (Labs 251–300)

### E.6.1 Problem and users
Fleet depots (buses, vans, motorcycles), charge-point operators and utilities need schedules that guarantee vehicle readiness without breaching site or transformer limits, and need sizing/location for public charging.

### E.6.2 Data
Vehicle battery size, usable SoC, charging curve, arrival/departure (from the Fleet & Routing SDK), required SoC, connector and charger compatibility, bidirectional capability flags, site limit, tariffs, base load.

### E.6.3 Formulation
$$\min\sum_t\Delta t\,\pi_tG_t+DC\,\bar G+\pi^{s}\sum_vs_v+c^{v2g}\sum q\;\;\text{s.t.}\;\;G_t=base_t+\sum_v(p_{vt}-q_{vt})\le\min(G^{max},\bar G),\;\;E_{vt}=E_{v,t-1}+\Delta t(\eta p_{vt}-q_{vt}/\eta),$$
$$p_{vt}\le a_{vt}P^{max}_v\Big(1-0.9\tfrac{E_{v,t-1}/E^{cap}_v-s_0}{1-s_0}\Big),\;\;E_{v,dep}+s_v\ge SoC^{req}_vE^{cap}_v,\;\;q_{vt}=0\text{ unless capable}.$$

### E.6.4 Derivations
**Feasibility check per vehicle**: $(SoC^{req}-SoC^{arr})E^{cap}\le(t_{dep}-t_{arr})\Delta t\,P^{max}\eta$ — before any optimisation, impossible requirements are flagged.
**Erlang-C** for public sites (offered load $a=\lambda/\mu$, $\rho=a/c$): $P_W=\dfrac{\frac{a^c}{c!}\frac1{1-\rho}}{\sum_{k<c}\frac{a^k}{k!}+\frac{a^c}{c!}\frac1{1-\rho}}$, $W_q=\dfrac{P_W}{c\mu-\lambda}$.

```python
import numpy as np
from quflow_energy.ev import Vehicle, optimise_fleet_charging, uncontrolled_charging, min_chargers_for_wait
rng = np.random.default_rng(3)
fleet = [Vehicle(f"van{i}", 60, 22, int(rng.integers(0, 3)), 16, float(rng.uniform(0.15, 0.35)), 0.85) for i in range(10)]
price = np.array([0.12]*6 + [0.08]*6 + [0.25]*4)
r = optimise_fleet_charging(fleet, price, site_limit_kw=110, step_hours=0.5)
print("uncontrolled peak", uncontrolled_charging(fleet, 16).max(), "kW | coordinated peak", round(r["peak_kw"], 1),
      "kW | ready", sum(r["ready"].values()), "/", len(fleet))
c, q = min_chargers_for_wait(8, 0.5, 5 / 60)
print("public site: chargers", c, "mean wait (min)", round(q["mean_wait_h"] * 60, 2))
```

### E.6.6 Quantum assessment
Charger *assignment* (vehicle→charger→slot binaries) and station *location* are combinatorial research candidates; power allocation stays continuous and classical.

### E.6.9 Limitations and boundary
OCPP/ISO 15118 profiles and vendor behaviour must be validated before any set-point is sent through a CPMS; V2G requires vehicle, charger, protocol, utility and regulatory approval. `execute_unapproved_v2g_dispatch` is forbidden.

### E.6.12 Labs
251–260 coordinated vs uncontrolled · 261–270 TOU & demand charges · 271–280 taper · 281–290 V2G · 291–300 Erlang-C & location.

---

## E.7 Microgrid Optimization (Labs 301–350)

### E.7.1 Problem and users
Mini-grid developers, rural electrification programmes, mines, campuses, hospitals and island utilities choose technology mixes and capacities and must understand reliability, cost and what "islanding" really requires.

### E.7.2 Data
Load profiles (critical vs non-critical), resource profiles (PV/wind capacity factors), costs (capex, lifetime, O&M), fuel price and logistics, tariff and export rules, VoLL, financing rate.

### E.7.3 Formulation (sizing + dispatch LP)
Decision capacities $C_{pv},C_w,E_b,P_b,C_{dg}$; for each representative hour $t$ (weight $W$ h/yr):
$$\min\sum_kC_k\,capex_k(CRF_k+om_k)+W\sum_t\big(c_fg_t+\pi_tm_t-\pi^x_te_t+VoLL\,u_t\big)$$
$$pv_t\le cf_tC_{pv},\ g_t\le C_{dg},\ c_t,d_t\le P_b,\ SoC_t\le E_b,\ E_b\le h^{max}P_b,\ \text{balance},\ u_t\le(1-\phi)L_t,\ SoC\text{ cyclic per day}.$$

### E.7.4 Derivations and worked example
$CRF(i,n)=\frac{i(1+i)^n}{(1+i)^n-1}$ — e.g. $CRF(8\%,25)=0.0937$: a 700,000/MW PV plant costs ≈65,600/MW-yr plus O&M. LCOE = annual cost / served MWh. The **renewable-fraction frontier** shows the cost of the last 10 % of renewable share rising steeply as storage must carry the night.

```python
import numpy as np
from quflow_energy.grid import Microgrid, size_microgrid, islanding_assessment
hh = np.arange(24)
load = 0.35 + 0.25*np.exp(-((hh-8)/2.5)**2) + 0.45*np.exp(-((hh-20)/2.5)**2)
pv = np.clip(np.sin((hh-6)/12*np.pi), 0, None)
mg = Microgrid("clinic_village", load, pv_cf=pv, critical_fraction=0.4, fuel_cost_per_mwh=110)   # cheap-fuel case
for rho in (None, 0.5, 0.8, 0.95):
    s = size_microgrid(mg, mode="islanded", renewable_fraction_min=rho)
    print({k: round(v, 2) for k, v in s["capacities"].items()}, "LCOE", round(s["lcoe_per_mwh"], 1), "RE", round(s["renewable_fraction"], 2))
print("islanding demonstrated:", islanding_assessment(s, mg)["islanding_capability_demonstrated"])
```

### E.7.9 Boundary
An energy-feasible islanded design does **not** demonstrate islanding capability: grid-forming sources, protection in low-fault-current conditions, PCC switching, frequency/voltage control and commissioning tests are required — listed explicitly by `islanding_assessment`.

### E.7.12 Labs
301–310 economics from scratch · 311–320 grid-connected sizing · 321–330 islanded & critical load · 331–340 RE-fraction frontier · 341–350 tornado sensitivity.

---

## E.8 Power-Plant Scheduling (Labs 351–400)

### E.8.1 Problem and users
Utilities, IPPs and system operators decide which units to commit, at what output, with start-up costs, minimum up/down times, ramps and reserves.

### E.8.3 Formulation (three-binary UC)
$$\min\sum_{g,t}\big(c_gp_{gt}+NL_gu_{gt}+SU_gv_{gt}\big)+VoLL\sum_tus_t$$
$$P^{min}_gu_{gt}\le p_{gt}\le\overline P_gu_{gt},\;\;u_{gt}-u_{g,t-1}=v_{gt}-w_{gt},\;\;\sum_{\tau=t-UT_g+1}^tv_{g\tau}\le u_{gt},\;\;\sum_{\tau=t-DT_g+1}^tw_{g\tau}\le1-u_{gt},\;\;\sum_g\overline P_gu_{gt}\ge D_t+R_t .$$

### E.8.4 Worked example and QUBO extraction
Merit order sets the system marginal price for linear costs; UC adds start-up economics. The **binary commitment layer** of a single hour — choose units covering demand at least fixed cost — is a covering knapsack and a clean QUBO research instance:

```python
import numpy as np
from quflow_energy.optimization import Model, quicksum
from quflow_energy.quantum import assess_eligibility, benchmark
cap, fixed, D = [5, 5, 4, 8], [10, 14, 11, 19], 12
m = Model("cover")
u = m.vars("u", 4, binary=True)
m.add(quicksum(cap[i] * u[i] for i in range(4)) >= D)
m.minimize(quicksum(fixed[i] * u[i] for i in range(4)))
print(assess_eligibility(m).estimated_qubits, "qubits")
b = benchmark(m, methods=("classical", "exhaustive", "qaoa"))
print([(r["method"], r["objective"]) for r in b["records"]], "|", b["verdict"])
```

### E.8.5 Classical approach
MILP with tight formulations (three-binary, ramp-up/down with start-up allowances), Lagrangian relaxation historically; commercial solvers handle day-ahead UC for large systems. The native engine solves the lab-sized windows (4–6 h) to proven optimality.

### E.8.9 Boundary
Plant start-up sequences, boiler/turbine protection and governor control are plant systems; UC is a schedule recommendation.

### E.8.12 Labs
351–360 merit order · 361–370 ramps & emissions cap · 371–380 UC MILP · 381–390 commitment QUBO · 391–400 reserves.

---

## E.9 Wind-Farm Layout Optimization (Labs 401–450)

### E.9.3 Formulation
Jensen deficit $\delta=(1-\sqrt{1-C_T})(r_0/(r_0+kx))^2$ inside the wake; RSS superposition; AEP $=8760\sum p_{d,s}P_{farm}(d,s)$. Binary layout:
$$\max\sum_i\bar Px_i-\sum_{i<j}w_{ij}z_{ij},\quad z_{ij}\ge x_i+x_j-1,\ z\in[0,1],\ x_i+x_j\le1\ (\text{too close}),\ \sum x_i=k .$$
Because $w_{ij}\ge0$ and $z$ is minimised in cost, McCormick's single inequality is exact for binaries.

### E.9.4 Worked example
A 3 MW, 100 m-rotor turbine 5D downstream ($x=500$ m, $k=0.075$): $r_w=50+37.5=87.5$ m, $\delta=(1-\sqrt{0.2})(50/87.5)^2=0.181$ — the downstream turbine sees 81.9 % of the wind and, below rated speed, about 53 % of the power ((7.37³−27)/(9³−27) ≈ 0.53).

```python
from quflow_energy.energy.wind import Turbine, farm_power, wind_rose_aep
t = Turbine()
p, v = farm_power([(0, 0), (500, 0)], 9.0, 270, t)
print("speeds", v.round(3), "farm MW", round(p, 3), "vs", round(2 * float(t.power(9.0)), 3))
grid = [(i * 600, j * 600) for i in range(3) for j in range(3)]
print({k: round(x, 3) for k, x in wind_rose_aep(grid, [(270, 9, .4), (90, 8, .2), (180, 7, .2), (0, 7.5, .2)], t).items()})
```

### E.9.6 Quantum assessment
Wake interaction is genuinely pairwise ⇒ layout is a *native* QUBO ($-\bar P\sum x_i+\sum w_{ij}x_ix_j+\lambda(\sum x-k)^2$). It is among the more natural energy QUBOs — still requiring benchmark evidence, and the pairwise approximation must be validated with a full wake model.

### E.9.9 Limitation
Screening only: no terrain, stability, partial overlap, blockage; not a bankable energy-yield assessment.

### E.9.12 Labs
401–410 curves & shear · 411–420 Jensen · 421–430 AEP · 431–440 MILP layout · 441–450 QUBO layout.

---

## E.10 Solar-Farm Planning (Labs 451–500)

### E.10.3 Formulations
Declination $\delta=23.45^\circ\sin(360^\circ(284+n)/365)$, hour angle $\omega=15^\circ(t_s-12)$, $\cos\theta_z=\sin\phi\sin\delta+\cos\phi\cos\delta\cos\omega$; tilted incidence (Duffie & Beckman); isotropic POA; PV power with temperature derate; row pitch $L\cos\beta+L\sin\beta/\tan\alpha$; site knapsack.

### E.10.4 Worked example (Nairobi, φ = −1.3°)
At the June solstice ($\delta=+23.45^\circ$) noon elevation is $90-|{-1.3}-23.45|=65.2^\circ$; at the December solstice $90-|-1.3+23.45|\approx 67.9^\circ$. Near the equator the annual-optimal fixed tilt is small; a few degrees of tilt mainly aid self-cleaning.

```python
from quflow_energy.energy import solar
for lat in (-1.3, -26.2, 30.0):
    best, y, _ = solar.optimal_tilt(lat, 1.0, tilts=range(0, 41, 5))
    print(f"lat {lat:6.1f}: best tilt {best:2d} deg, clear-sky screening yield {y:6.0f} MWh/MWp/yr")
print("row pitch (2.3 m table, 20 deg tilt, 35 deg sun):", round(solar.row_pitch_m(2.3, 20, 35), 2), "m")
```

### E.10.9 Limitations
Clear-sky screening (no horizon shading, soiling seasonality, spectral or bifacial effects). Bankable yield needs measured/TMY data and specialist PV models (pvlib/SAM-class), integrated via adapters.

### E.10.12 Labs
451–460 geometry · 461–470 tilt · 471–480 pitch/GCR · 481–490 PV+BESS · 491–500 site knapsack.

---

## E.11 Oil and Gas Exploration Research (Labs 501–550)

### E.11.1 Problem and users
NOCs, IOCs, independents and investors allocate scarce exploration capital across risky prospects and decide whether to buy information (seismic, appraisal) first.

### E.11.2 Data
Geological chance of success $P_g$ (expert estimate from risk elements: source, reservoir, trap, seal, timing), volumetric input distributions, success-case NPV, dry-hole cost, rig availability, budget. All are **estimates** with provenance.

### E.11.3 Formulations
$$EMV_i=P_{g,i}NPV_i-(1-P_{g,i})C^{dry}_i;\qquad \max\sum_iEMV_ix_i\ \text{s.t.}\ \sum c_ix_i\le B,\ \sum x_i\le W .$$
Volumetrics: $STOIIP=GRV\cdot NTG\cdot\phi\cdot(1-S_w)/B_o$; P90 = 10th percentile (exceedance convention).
Value of information: $VOI=\sum_{signal}P(signal)\max(0,EMV\mid signal)-\max(0,EMV_{prior})\ge0$.

### E.11.4 Worked example (Bayes)
$P_g=0.2$, $V=300$, $C=40$, survey reliability $r=0.8$: $P(\text{good})=0.8\cdot0.2+0.2\cdot0.8=0.32$; $P(S\mid G)=0.16/0.32=0.5$, $P(S\mid B)=0.04/0.68=0.0588$. EMV|good $=150-20=130$, EMV|bad $<0$. $EV_{info}=0.32\cdot130=41.6$; prior EMV $=60-32=28$; **VOI = 13.6** — buy the survey if it costs less.

```python
import numpy as np
from quflow_energy.oilgas import exploration_portfolio
rng = np.random.default_rng(4)
pros = [{"name": f"P{i}", "pg": float(rng.uniform(.05, .4)), "npv_success": float(rng.uniform(80, 600)),
         "dry_hole_cost": float(rng.uniform(15, 60)), "cost": float(rng.uniform(15, 60))} for i in range(7)]
out = exploration_portfolio(pros, budget=100, max_wells=3)
print(out["selected"], round(out["portfolio_emv"], 1), "P(all dry) =", round(out["p_all_dry"], 3))
N = 20000
stoiip = (rng.triangular(30, 50, 80, N) * 1e6 * rng.triangular(.5, .7, .85, N) * np.clip(rng.normal(.22, .03, N), .05, .35)
          * (1 - np.clip(rng.normal(.3, .05, N), .1, .6)) / rng.uniform(1.15, 1.35, N) * 6.2898 / 1e6)
print("STOIIP MMbbl P90/P50/P10:", np.round(np.percentile(stoiip, [10, 50, 90]), 1))
```

### E.11.6 Quantum assessment
Prospect selection with budget is a knapsack QUBO (slack bits for the budget); Labs 531–540 measure the qubit overhead and benchmark honestly. Seismic imaging, interpretation and reservoir physics stay classical.

### E.11.9 Boundary
Optimisation never establishes the existence of commercially recoverable reserves. In-place volumes ≠ resources ≠ reserves (SPE-PRMS classification is a separate, qualified-person process). AI-assisted interpretation is reviewable by geoscientists.

### E.11.12 Labs
501–510 EMV · 511–520 portfolio · 521–530 volumetrics · 531–540 QUBO · 541–550 VOI.

---

## E.12 Reservoir Optimization (Labs 551–600)

### E.12.3 Formulations
Arps $q(t)=q_i(1+bD_it)^{-1/b}$ with cumulative $N_p=\frac{q_i^b}{(1-b)D_i}(q_i^{1-b}-q^{1-b})$ ($0<b<1$), $N_p=(q_i-q)/D_i$ (b=0), $N_p=(q_i/D_i)\ln(q_i/q)$ (b=1). Gas material balance $p/z=(p_i/z_i)(1-G_p/G)$. Waterflood LP $\max\sum_i(p_o\sum_kf_{ik}g_k-c_w)w_i$ s.t. $\sum w_i\le W$, $w_i\le\bar w_i$.

### E.12.4 Derivations
**Hyperbolic cumulative.** $N_p=\int_0^tq\,d\tau$; substituting $u=1+bD_i\tau$ gives $N_p=\frac{q_i}{D_i(1-b)}[1-(1+bD_it)^{(b-1)/b}]$, and since $q/q_i=(1+bD_it)^{-1/b}$, $(1+bD_it)^{(b-1)/b}=(q/q_i)^{1-b}$, yielding the formula above.
**Linearised fit.** For fixed $b>0$: $q^{-b}=q_i^{-b}+bD_iq_i^{-b}t$ is linear in $t$ — ordinary least squares, then a 1-D grid over $b$.
**Economic limit.** First period where operating cash flow $<0$; EUR to that point.

```python
import numpy as np
from quflow_energy.oilgas import arps_rate, fit_arps, eur, gas_material_balance
t = np.arange(1, 49)
q = arps_rate(t, 1000, 0.08, 0.5) * (1 + np.random.default_rng(1).normal(0, 0.02, 48))
f = fit_arps(t, q); e = eur(f["qi"], f["di"], f["b"], q_limit=50)
print({k: round(v, 4) for k, v in f.items()}, "EUR (rate-months):", round(e["eur"], 0), e["kind"])
Gp = np.linspace(5, 50, 8); pz = 5000 * (1 - Gp / 100)
print(gas_material_balance(pz, Gp))
```

### E.12.6 Quantum assessment
Not eligible for the physics (reservoir simulation, history matching are continuous PDE/inverse problems). Discrete development *choices* (well slots, phasing) can be binary research sub-problems — always evaluated with the classical reservoir model.

### E.12.9 Boundary
Simulated recovery ≠ certified reserves. Decline fits fail with changing operating conditions; aquifer support invalidates volumetric material balance. Integrate OPM Flow (open source), MRST (SINTEF), and commercial simulators via adapters rather than building a simulator.

### E.12.12 Labs
551–560 Arps · 561–570 material balance · 571–580 waterflood · 581–590 development NPV · 591–600 decisions under uncertainty (E[NPV], CVaR, regret).

---

## E.13 Drilling Schedule Optimization (Labs 601–650)

### E.13.3 Formulation (time-indexed)
$x_{w,r,t}=1$ if well $w$ starts on rig $r$ at day $t$ (only admissible $t$ respecting release, deadline and rig compatibility):
$$\max\sum V_w(1-\rho)^{t+d_w}x_{w,r,t}\ \text{s.t.}\ \sum_{r,t}x_{w,r,t}\le1,\ \sum_w\sum_{t\le\tau<t+d_w}x_{w,r,t}\le1\ \forall r,\tau .$$

### E.13.4 Derivations
**Smith's rule (WSPT).** For $\min\sum w_jC_j$ on one machine, ordering by $w_j/p_j$ descending is optimal: swapping adjacent $j,k$ changes cost by $w_kp_j-w_jp_k$, non-negative iff $w_j/p_j\ge w_k/p_k$. With exponential discounting WSPT becomes a heuristic; Labs 611–620 measure its gap.
**Permutation QUBO cost.** One-hot $x_{w,p}$ requires $n^2$ qubits and $2n$ penalty groups — 9 qubits for 3 wells, 100 for 10; exact discounting needs higher-order terms, so a linearised position cost is used (and its gap reported).

```python
import itertools, numpy as np
from quflow_energy.oilgas import schedule_drilling
wells = [{"name": "W1", "duration": 3, "value": 20}, {"name": "W2", "duration": 5, "value": 28}, {"name": "W3", "duration": 2, "value": 9}]
out = schedule_drilling(wells, [{"name": "rig", "type": "land"}], 10, discount_per_day=0.02)
def val(seq):
    t = v = 0.0
    for w in seq:
        t += w["duration"]; v += w["value"] * 0.98 ** t
    return v
print(out["status"], [e["well"] for e in out["schedule"]], round(out["value"], 4), "| brute force", round(max(map(val, itertools.permutations(wells))), 4))
```

### E.13.9 Boundary
Drilling optimisation ≠ well control. BOP operation, kill procedures, pressure-control and safety systems are never controlled by QuFlow (`operate_bop`, `control_well_kill` are forbidden actions). Anomaly detection outputs are indicators for qualified crews, not verified hazard detections.

### E.13.12 Labs
601–610 single-rig MILP · 611–620 WSPT · 621–630 rig compatibility · 631–640 windows · 641–650 permutation QUBO.

---

## E.14 Pipeline Network Optimization (Labs 651–700)

### E.14.3 Formulations
Liquid: $\Delta p=f\frac LD\frac{\rho v^2}2+\rho g\Delta z$, Swamee–Jain $f=0.25/[\log_{10}(\varepsilon/3.7D+5.74/Re^{0.9})]^2$, pump $P=Q\Delta p/\eta$.
Gas (Weymouth): $p_1^2-p_2^2=KQ^2$; network nodal balance solved by Newton on $\pi=p^2$; adiabatic compressor work $W=\frac{zRT_1k}{k-1}[(p_2/p_1)^{(k-1)/k}-1]/\eta$.
Transport: min-cost flow LP with capacities and tariffs.

### E.14.4 Worked examples
**Diameter sensitivity.** At fixed $Q$, $v\propto D^{-2}$ so $\Delta p_f\propto fD^{-5}$: a 33 % larger diameter cuts friction loss by ≈ 75 % (×0.24) — the core pipeline-economics trade-off between capex and pumping energy.

```python
from quflow_energy.oilgas import liquid_pressure_drop, pump_power_kw, weymouth_k, gas_network, network_flow_allocation
for D in (0.3, 0.4):
    s = liquid_pressure_drop(0.1, D, 20_000)
    print(f"D={D} m: v={s['velocity_m_s']:.2f} m/s Re={s['reynolds']:,.0f} f={s['friction_factor']:.4f} dp={s['dp_bar']:.1f} bar pump={pump_power_kw(0.1, s['dp_total_pa']):,.0f} kW")
pipes = [("S", "A", weymouth_k(40, .6)), ("S", "B", weymouth_k(60, .5)), ("A", "B", weymouth_k(20, .4)), ("A", "C", weymouth_k(30, .5)), ("B", "C", weymouth_k(35, .4))]
net = gas_network(["S", "A", "B", "C"], pipes, {"A": -3, "B": -3, "C": -3}, {"S": 70})
print({k: round(v, 2) for k, v in net["pressure_bar"].items()})
```

### E.14.6 Quantum assessment
Hydraulics are continuous non-linear equations — classical Newton. Discrete *configuration* (which compressors/valves/loops to operate, expansion choices) can be binary research sub-problems with hydraulic validation of every candidate.

### E.14.9 Boundary
A network-flow model is not a hydraulic simulation; steady-state hydraulics are not transient/surge or multiphase flow-assurance analyses (OLGA/PIPESIM-class). Leak detection and integrity management are certified systems; QuFlow never overrides pipeline safety systems.

### E.14.12 Labs
651–660 Darcy–Weisbach · 661–670 Weymouth · 671–680 looped networks · 681–690 min-cost flow · 691–700 compression trade-off.

---

## E.15 Refinery Scheduling (Labs 701–750)

### E.15.3 Formulations
Planning LP: $\max\sum_p\pi_py_p-\sum_cc_cx_c$, $y_p=\sum_cY_{cp}x_c$, $\sum_cU_{cu}x_c\le Cap_u$, demand bounds; sulphur pool $\sum_c(S_c-S^{max})x_c\le0$.
Blending: volume-linear for some properties; RVP via index $RVPI=RVP^{1.25}$ (linear), mass-weighted sulphur; octane volume-linear **as a disclosed approximation**.
Inventory: $I_t=I_{t-1}+A_t-x_t$ with tank limits.

### E.15.4 Derivations
**Shadow prices.** For an LP $z^*(b)=\max\{c^\top x:Ax\le b\}$, $z^*$ is concave and piecewise linear in $b$, with slope equal to the dual price on each piece. Hence the finite-difference shadow price is an *upper* estimate of the gain from a large capacity increase (Labs 721–730 assert this).
**Ratio constraints.** $\frac{\sum S_cx_c}{\sum x_c}\le S^{max}$ is linearised by multiplying through by the (positive) total.

```python
from quflow_energy.oilgas import crude_selection, blend
crudes = [{"name": "light", "cost": 85, "available": 120, "sulphur": 0.3,
           "yields": {"lpg": .04, "gasoline": .38, "jet": .12, "diesel": .30, "fuel_oil": .13}, "util": {"cdu": 1, "fcc": .25}},
          {"name": "heavy", "cost": 70, "available": 120, "sulphur": 2.8,
           "yields": {"lpg": .02, "gasoline": .22, "jet": .08, "diesel": .30, "fuel_oil": .35}, "util": {"cdu": 1, "fcc": .35}}]
prods = {"lpg": {"price": 60}, "gasoline": {"price": 95}, "jet": {"price": 100}, "diesel": {"price": 98},
         "fuel_oil": {"price": 55, "demand_max": 40}}
# yields sum to 0.97 (light) and 0.97 (heavy): the remaining 3 % is refinery fuel and loss — never > 1 (asserted by the SDK)
for smax in (None, 1.0):
    o = crude_selection(crudes, prods, {"cdu": 200, "fcc": 60}, sulphur_max=smax)
    print("S limit", smax, {k: round(v, 1) for k, v in o["crude_slate"].items()}, "margin", round(o["margin"], 1), "binding", o["binding_units"])
```

### E.15.9 Boundary
Strategic planning ≠ tactical scheduling ≠ process control. Recipes are certified in the lab; unit operation stays with the DCS/APC and operators (`bypass_process_interlock` forbidden). Integrate PIMS/HYSYS-class planning and process simulators for rigorous yields.

### E.15.12 Labs
701–710 crude slate · 711–720 blending · 721–730 shadow prices · 731–740 tankage · 741–750 sulphur pool.

---

## E.16 Carbon-Capture Process Research (Labs 751–800)

### E.16.3 Formulations
Minimum separation work (ideal gases) per kg captured: $W_{min}=\frac{RT}{c\,y\,M}\big[G(\text{CO}_2\text{ product})+G(\text{residue})-G(\text{feed})\big]$, $G=\sum n_k\ln x_k$.
Compression (N intercooled stages, ratio $r=(p_{out}/p_{in})^{1/N}$): $W=N\frac{k}{k-1}RT[r^{(k-1)/k}-1]/\eta$.
Energy penalty: lost MW $=$ steam × heat-to-power + compression; net intensity $=P\,EF(1-c)/P_{net}$.

### E.16.4 Worked example
Coal flue gas ($y\approx0.12$, 90 % capture, 313 K): $W_{min}\approx0.17$ GJ/t — but practical amine reboiler duties are ~2.5–3.5 GJ/t of *heat*. Direct air capture ($y=0.0004$) has several times higher $W_{min}$ per tonne. **Captured ≠ avoided**: the penalty burns more fuel per net MWh, so avoided CO₂ per net MWh is always smaller than captured.

```python
from quflow_energy.energy import ccs
for y in (0.0004, 0.04, 0.12, 0.3):
    print(f"y={y}: W_min = {ccs.min_separation_work_kj_per_kg(y, 0.9):.0f} kJ/kg")
r = ccs.energy_penalty(500, 0.85, 0.9, 3.5, 0.22, 100)
print({k: round(v, 3) for k, v in r.items()})
print("compression to 110 bar, 4 stages:", round(ccs.compression_work_mj_per_t(1, 110, stages=4) / 3.6), "kWh/t")
```

### E.16.9 Boundary
No verified removal or reduction is reported without a declared lifecycle boundary, measurement methodology and independent MRV. Process design requires rigorous simulation (Aspen-class) and real-gas equations of state.

### E.16.12 Labs
751–760 $W_{min}$ · 761–770 compression · 771–780 energy penalty · 781–790 capacity MILP · 791–800 accounting boundaries.

---

## E.17 Hydrogen Production and Storage Research (Labs 801–850)

### E.17.3 Formulations
$m_{H_2}=P\Delta t\cdot1000/SEC$; $\eta_{HHV}=39.4/SEC$; scheduling MILP with min load, start-up and storage balance $L_t=L_{t-1}+kP_t-d_t+s_t$, $L_T\ge L_0$; LCOH $=\frac{capex(CRF+om)+E\,p_e}{m}$.

### E.17.4 Worked example
SEC 52 kWh/kg ⇒ 19.2 kg/MWh, $\eta_{HHV}=75.8\%$, $\eta_{LHV}=64.0\%$. At 40/MWh electricity the energy component alone is ≈2.08 per kg — electricity price and capacity factor dominate LCOH, which is why renewable coupling and storage sizing are the central design questions.

```python
import numpy as np
from quflow_energy.energy import hydrogen as h2
price = np.array([40,35,30,30,32,40,60,85,90,70,55,45,40,42,50,65,90,140,160,130,95,70,55,45], float)
o = h2.schedule_electrolyser(price, np.full(24, 90.0), p_max_mw=10, p_min_frac=0.2, storage_kg=2000, storage_init_kg=1000)
print(o["status"], "energy cost/kg", round(o["energy_cost_per_kg"], 3), "on-hours", int(o["on"].sum()))
print("LCOH example:", round(h2.lcoh(1000, 10, 20, 0.08, 0.03, 10 * 8760 * 0.5 * 1000 / 52, 10 * 8760 * 0.5 * 40), 2), "per kg")
```

### E.17.9 Boundary
Do not assume natural-gas infrastructure is hydrogen-ready (embrittlement, compression, leakage). Green labels follow jurisdictional rules; modelled renewable share is not a certificate.

### E.17.12 Labs
801–810 conversion · 811–820 scheduling · 821–830 renewable coupling · 831–840 LCOH · 841–850 storage sweep.

---

## E.18 Grid Resilience and Restoration Planning (Labs 851–900)

### E.18.3 Formulations
Energisation by BFS from sources; pickup knapsack $\max\sum w_ip_ix_i$ s.t. $\sum_{i\in k}p_ix_i\le G_k$; restoration ENS $=\sum_{steps}(\text{remaining})\Delta t$; IEEE 1366 indices; COPT by convolution $P'(X)=P(X)(1-q)+P(X-C)q$, LOLP, LOLE, EENS.

### E.18.4 Worked example
Two 50 MW units (FOR 0.05) and one 100 MW unit (FOR 0.08), load 150 MW. Available capacity is *below* 150 MW only if the 100 MW unit is out (≤ 100 MW left) or, with it running, both 50 MW units are out: $LOLP=0.08+0.92\cdot0.05^2=0.0823$. (Losing one 50 MW unit leaves exactly 150 MW — not a loss-of-load state under the strict-inequality definition.) A capacity-only, two-state, independent-outage estimate.

```python
from quflow_energy.grid import synthetic_feeder
from quflow_energy.grid.resilience import outage_impact, restoration_pickup
from quflow_energy.grid.reliability import lolp, distribution_indices
print(round(lolp([(50, .05), (50, .05), (100, .08)], 150), 4))
g = synthetic_feeder(10); g.add_generator("dg", "B7", p_mw=0.5); g.loads["LD9"].critical = True
print(outage_impact(g, ["L5"]))
loads = [{"name": f"LD{i}", "p_mw": 0.3, "island": "A", "critical": i == 9, "priority": 1.0} for i in range(5, 11)]
print(restoration_pickup(loads, {"A": 1.0})["picked"])
print(distribution_indices([{"customers": 300, "duration_min": 95}, {"customers": 120, "duration_min": 3}], 5000))
```

### E.18.9 Boundary
Planning only. Black-start sequences, switching, cold-load pickup and protection settings are executed under authorised procedures (`execute_grid_restoration` forbidden). Disaster scenarios are modelled, not predicted.

### E.18.12 Labs
851–860 outage impact · 861–870 pickup · 871–880 sequencing · 881–890 indices · 891–900 COPT.

---

## E.19 Utility Workforce Scheduling (Labs 901–950)

### E.19.3 Formulation
Eligibility $e_{jw}=\mathbb 1[S_j\subseteq S_w\wedge cert_w]$; assignment MILP $\min\sum2c_{km}d_{jw}x_{jw}+c_{ot}\sum o_w+\sum\pi_jP_j(1-\sum_wx_{jw})$ s.t. $\sum_jdur_jx_{jw}\le H_w+o_w$, emergencies $\sum_wx_{jw}=1$.

### E.19.4 Derivations
Hard emergency coverage can make the model infeasible; elastic relaxation (§4.4) names the conflicting constraints (capacity of eligible technicians). Overtime-cost sweeps produce a monotone service curve — the evidence base for overtime policy.

```python
from quflow_energy.energy.workforce import Job, Technician, assign
jobs = [Job("fault_hv", 3, {"hv"}, emergency=True, location=(5, 5)), Job("meter_swap", 2, {"meter"}, location=(1, 2)),
        Job("scada_rtu", 4, {"scada"}, priority=2, location=(9, 1)), Job("line_patrol", 6, {"line"}, location=(3, 8))]
techs = [Technician("amina", {"hv", "line"}, base=(0, 0)), Technician("brian", {"meter", "scada"}, base=(8, 0)),
         Technician("chen", {"meter", "hv"}, base=(4, 4), certified=False)]
out = assign(jobs, techs)
print(out["status"], out["assignment"], "unassigned:", out["unassigned"])
```

### E.19.9 Boundary
Assignment only. Routing → Fleet & Routing SDK; rostering rules → Industrial Scheduling SDK. Expired certifications block assignment for safety.

### E.19.12 Labs
901–910 eligibility · 911–920 assignment · 921–930 emergencies & diagnosis · 931–940 overtime policy · 941–950 assignment QUBO.

---

## E.20 Energy Trading and Portfolio Optimization (Labs 951–1000)

### E.20.3 Formulations
Calendars (23/24/25-h local days; publication-time filtering); DA/RT backtest $PnL_t=x_t(rt_t-da_t)-|x_t|(fee+slip)$ with $x_t=f(\text{data}_{<t})$; CVaR LP; historical VaR, ES, Kupiec LR; clean spark spread $P-HR\,G-HR\,EF\,C$; PPA settlement; Black-76 $c=e^{-rT}[FN(d_1)-KN(d_2)]$, $d_{1,2}=\frac{\ln(F/K)\pm\sigma^2T/2}{\sigma\sqrt T}$; newsvendor bid quantile $\tau=c_u/(c_u+c_o)$.

### E.20.4 Derivations
**Newsvendor bid.** Expected imbalance cost $c_oE[(b-X)^+]+c_uE[(X-b)^+]$; derivative $c_oF(b)-c_u(1-F(b))=0\Rightarrow F(b^*)=c_u/(c_u+c_o)$.
**Put–call parity (forwards).** $c-p=e^{-rT}(F-K)$ — a model-free identity used as a correctness check.
**CVaR LP.** At the optimum, $\zeta^*$ equals VaR$_\alpha$ and the objective equals CVaR$_\alpha$ (Rockafellar–Uryasev theorem).

```python
import math, numpy as np
from datetime import date
from quflow_energy.markets import calendar, cvar_portfolio, black76, renewable_bid, kupiec_pof, spark_spread
print([calendar.intervals_in_day(d, "Europe/Paris") for d in (date(2026, 3, 29), date(2026, 6, 1), date(2026, 10, 25))],
      calendar.intervals_in_day(date(2026, 3, 29), "Africa/Nairobi"))
R = np.random.default_rng(0).multivariate_normal([.05, .07, .03], np.diag([.01, .03, .002]), 300)
print(np.round(cvar_portfolio(R, .95)["weights"], 3))
c, p = black76(60, 55, .5, .45, .05), black76(60, 55, .5, .45, .05, call=False)
print(round(c["price"] - p["price"], 9), round(math.exp(-.025) * 5, 9))
print(renewable_bid(np.random.default_rng(1).normal(40, 8, 5000), penalty_short=30, penalty_long=10))
print(kupiec_pof(14, 750, .99), spark_spread(90, 30, 1.9, carbon_price=80))
```

### E.20.9 Boundary
Not an exchange, broker, clearing house or adviser. Results of backtests are labelled **simulated**; profitability is never guaranteed; execution is disabled by default and `submit_order` raises `SafetyBoundaryError`. Market data licences must permit the intended use. Applicable regimes (e.g. REMIT, MiFID II, EMIR, Dodd-Frank, local market codes) are mapped per jurisdiction and customer type — never assumed universally.

### E.20.12 Labs
951–960 calendars · 961–970 backtesting · 971–980 CVaR · 981–990 VaR & Kupiec · 991–1000 instruments.

---

# Part III — Product Blueprints

The four specialised SDKs consume the foundation (§0.3). Each blueprint states identity, scope, ownership, data model, workflows, implemented capabilities (in `quflow_energy` v0.1.0), integration contracts, roadmap and acceptance criteria. **"Implemented"** below means code plus tests in this repository; **"Planned"** means specified, not built.

## III.1 Grid and Microgrid Planning SDK (`quflow_energy.grid`)

**Positioning.** An engineering and optimisation development platform for planning, analysing and improving interconnected grids, distribution networks and grid-connected or islanded microgrids. It understands *electrical physics*, not just geography: two assets being close on a map says nothing about whether they can be connected.

**Core workflow.** Model network → import data → validate topology & parameters → power-flow and engineering analyses → formulate planning problems → classical (and eligible quantum/hybrid research) solution → simulate scenarios and validate → explainable recommendation for authorised review.

| Capability | Status | Module / function |
|---|---|---|
| Typed bus-branch ontology (buses, lines, cables, transformers with taps, switches, shunts, loads, generators); per-unit conversion from ohms/km; versioning | Implemented | `network.GridModel` |
| Topology: islands, connectivity, radiality, energised buses, feeder paths | Implemented | `topology` |
| AC power flow (Newton–Raphson, Q-limit PV→PQ switching); DC power flow; PTDF; LODF | Implemented | `powerflow` |
| DC-OPF with LMPs and congestion rent; AC validation of DC dispatch | Implemented | `opf` |
| N-1 (AC or DC), hosting capacity with explicit criteria, capacitor screening, voltage sensitivity, exhaustive radial reconfiguration | Implemented | `analysis` |
| Reliability: SAIFI/SAIDI/CAIDI/ASAI/MAIFI, COPT, LOLP, LOLE, EENS, series/parallel | Implemented | `reliability` |
| Transmission expansion MILP (disjunctive DC), staged investment MILP | Implemented | `planning` |
| Microgrid sizing (grid-connected/islanded, critical load, RE-fraction target), islanding assessment | Implemented | `microgrid` |
| Outage impact, restoration pickup MILP, restoration sequencing | Implemented | `resilience` |
| Unbalanced three-phase power flow | Planned (integrate OpenDSS/PowerModelsDistribution) | adapter |
| Short-circuit, protection coordination, dynamic/EMT studies | Planned (integrate PowerFactory/PSS/E/PSCAD-class tools; import/export only) | adapter |
| AC-OPF & convex relaxations | Planned (integrate PowerModels/pandapower OPF) | adapter |
| GIS ingestion (GeoJSON/GeoPackage/CIM), PostGIS storage | Planned | data layer |

**Acceptance criteria (Phases 1–3).** Users can create/import/validate a representative network (validation report with hard errors vs warnings); execute and report a power-flow study whose results match a validated external engine to 1e-6 pu; evaluate and compare alternative planning decisions with cost, losses, violations and stated criteria.

**Absolute boundaries.** No breaker operation, relay-setting changes, protection control, live switching, interlock overrides, inverter-protection changes or restoration execution. Planning recommendations are separate from operational commands.

## III.2 Energy Storage and EV Charging SDK (`quflow_energy.storage`, `quflow_energy.ev`)

**Positioning.** The optimisation and engineering intelligence layer connecting battery physics, storage economics, chargers, fleets and grid constraints — not another charge-point management system or battery monitor.

| Capability | Status | Module |
|---|---|---|
| Chemistry ontology (LFP, NMC, NCA, LMO, LTO, lead-acid, sodium-ion, vanadium flow, solid-state with maturity flags; values illustrative) | Implemented | `storage.battery` |
| Bounded reservoir simulation with clipping reports; OCV curve; Rint terminal voltage; Coulomb counting; EKF SoC estimator | Implemented | `storage.battery` |
| Rainflow (ASTM E1049), DoD cycle-life law, calendar fade, SoH estimate, degradation cost | Implemented | `storage.degradation` |
| Tariffs (TOU, demand charges, window demand charges, export, tax, PF penalty) and bills | Implemented | `storage.tariff` |
| BESS dispatch LP/MILP (arbitrage, peak shaving, PV, reserve, exclusivity, site limits) and size sweep | Implemented | `storage.dispatch` |
| Vehicle/charger ontology with V2G capability flags and connector compatibility | Implemented | `ev` |
| Fleet charging LP/MILP (site limit, demand charge, taper, V2G, BESS, charger assignment), uncontrolled baseline | Implemented | `ev` |
| Erlang-C sizing; grid-aware maximal-covering station location | Implemented | `ev` |
| PyBaMM physics-based cell models; thermal models | Planned (adapter) | — |
| OCPP 1.6/2.0.1, OCPI, ISO 15118 integrations | Planned (protocol adapters validated per vendor profile; no universal-interoperability claims) | — |

**Recommended MVP.** *Degradation-aware BESS optimisation + fleet depot charging coordination*: e.g. a depot with 80 vans, 20 chargers, a 1.5 MW connection, rooftop PV and a stationary battery — overnight schedule meeting 06:00 readiness at minimum cost without exceeding the connection, respecting charging curves and battery limits.

**Boundaries.** Never override BMS limits, battery protection, thermal protection, charger safety, vehicle limits, grid connection constraints; never execute unapproved V2G.

## III.3 Oil and Gas Operations SDK (`quflow_energy.oilgas`)

**Positioning.** A connected computational environment across upstream, midstream and downstream with distinct domain engines on shared infrastructure, integrating — not rebuilding — mature simulators.

| Capability | Status | Module |
|---|---|---|
| Arps decline (rates, cumulatives, fit, EUR); gas material balance; waterflood LP; exploration EMV portfolio | Implemented | `reservoir` |
| Production allocation LP with facility bottlenecks; time-indexed multi-rig drilling MILP with windows and compatibility | Implemented | `production` |
| Liquid hydraulics (Darcy–Weisbach, Swamee–Jain), pump power; Weymouth resistance; looped gas network Newton; compressor power; min-cost flow allocation | Implemented | `pipeline` |
| Crude slate LP with unit capacities, demand bounds, sulphur pool; gasoline blending with RVP index | Implemented | `refinery` |
| Seismic/well-log ingestion (SEG-Y, LAS, DLIS, RESQML, WITSML, OSDU) | Planned (readers + provenance) | — |
| Reservoir simulation (OPM Flow, MRST, commercial) | Planned (adapters/orchestration) | — |
| Multiphase flow assurance, transient pipeline, process simulation | Planned (adapters to OLGA/PIPESIM/HYSYS/UniSim-class) | — |

**Recommended MVP.** *Production optimisation + pipeline network optimisation*: coordinate multi-well production against separator, water and gas-compression limits and allocate flows across a pipeline network with hydraulic checks; then the long-term differentiator — one reproducible workflow linking reservoir output → production allocation → pipeline capacity → refinery economics.

**Boundaries.** No BOP or well-kill control, no ESD logic changes, no SIS changes, no pipeline safety overrides, no process interlock bypass. Simulated recovery is never presented as certified reserves; compliance is never implied by use of the software.

## III.4 Energy Markets and Trading SDK (`quflow_energy.markets`)

**Positioning.** Energy-market intelligence, quantitative research and optimisation infrastructure complementing (not replacing) ETRM/CTRM, exchanges and brokers.

| Capability | Status | Module |
|---|---|---|
| DST-aware delivery intervals, gate closure, publication-time filtering (look-ahead prevention) | Implemented | `markets.calendar` |
| Baselines, ridge forecaster, intervals, metrics (MAE/RMSE/MAPE/sMAPE/pinball/coverage), rolling-origin skill, newsvendor quantile | Implemented | `markets.forecasting` |
| Event-driven DA/RT backtester with fees/slippage, metrics, SIMULATED label | Implemented | `markets.trading` |
| Offer curves, uniform-price clearing, renewable bid, perfect-foresight storage arbitrage bound | Implemented | `markets.trading` |
| CVaR LP; historical/parametric VaR; ES; Kupiec; min-variance hedge ratio | Implemented | `markets.trading` |
| Spark/dark/clean spreads; 3-2-1 crack; PPA settlement (capture, shape, basis); Black-76 & Greeks | Implemented | `markets.trading` |
| Market data adapters (operators, licensed vendors), instrument registry, settlement & reconciliation, paper trading, approved execution adapters | Planned | — |

**Boundaries.** Execution disabled by default; any execution adapter requires verified venue integration, customer authorisation, limits, segregation of duties and audit. No guaranteed returns; licensed data usage respected; regulatory regimes mapped per jurisdiction.

---

# Part IV — Market, Build-vs-Integrate, Architecture, Security, Commercialisation, Roadmap

## IV.1 Competitive and Technology Landscape (categories, not substitutes)

> Descriptions summarise well-known public positioning to orient the team. **Verify current capabilities, licences and pricing from primary sources before any commercial use**; no partnership, adoption or performance claim is made here.

| Category | Representative technologies | What they do well | Where QuFlow fits |
|---|---|---|---|
| Commercial power-system engineering | DIgSILENT PowerFactory, Siemens PSS/E, ETAP, PowerWorld, CYME, PSCAD/EMTP | validated steady-state, short-circuit, protection, dynamic/EMT studies | orchestration, scenario automation, optimisation layer, developer APIs; integrate rather than replace |
| Open-source power systems | pandapower, OpenDSS, MATPOWER, PyPSA, PowerModels(.jl / Distribution), GridLAB-D | transparent engines, research ecosystems | adapters; solver-neutral optimisation; governance and provenance |
| Energy-system/market planning | PLEXOS, Aurora-type modelling, PyPSA-Eur, OSeMOSYS, Calliope, oemof, EnergyPLAN | long-term capacity expansion and market simulation | developer-first workflows, scenario governance, hybrid experimentation |
| Microgrid/DER design | HOMER Pro/Grid, NREL REopt, Sandia Microgrid Design Toolkit, DER-CAM, MicroGridsPy | techno-economic sizing | API-first sizing + engineering validation linkage (Grid SDK) + enterprise governance |
| Battery modelling | PyBaMM, COMSOL, Simscape Battery, GT-AutoLion | electrochemical/thermal physics | degradation-aware *economics* and dispatch; integrate physics engines |
| BESS optimisation & bidding | vendor EMS/bidding platforms | operational trading of storage fleets | transparent research/decision-support layer; no black-box execution |
| Charging management | ChargePoint, Driivz, AMPECO, EV Connect, Monta, Virta, GreenFlux, OEM platforms | CPMS, sessions, billing, OCPP | optimisation intelligence above CPMS via standard protocols |
| Subsurface & reservoir | Petrel/Delfi, DecisionSpace, tNavigator, CMG, Eclipse/INTERSECT, OPM Flow, MRST, ResInsight, OpendTect | interpretation and simulation | cross-domain optimisation and orchestration |
| Flow assurance & process | OLGA, PIPESIM, HYSYS, Aspen Plus, UniSim, AFT tools, Multiflash, PIMS | rigorous multiphase/process/planning | workflow linking, scenario intelligence, optimisation |
| ETRM/CTRM & analytics | Endur, Allegro, RightAngle, Eka, Brady, Molecule; analytics vendors | trade capture, risk, settlement | quantitative research, optimisation and risk analytics that complement ETRM |
| Mathematical solvers | Gurobi, CPLEX, Xpress, HiGHS, SCIP, OR-Tools, Pyomo, CVXPY, JuMP, CasADi | solving | QuFlow never rebuilds solvers; it compiles, selects, validates, normalises and benchmarks |
| Quantum platforms | Qiskit/IBM, D-Wave Ocean, Amazon Braket, Azure Quantum | execution and SDKs | provider-neutral orchestration *with* evidence discipline |

**Defensibility assessment.** *Table stakes*: power flow, sizing, dispatch, basic analytics. *Hard to reproduce*: an integrated, provenance-preserving, cross-domain optimisation layer with honest status semantics and research-to-enterprise continuity. *Long-term research*: any quantum advantage on energy sub-problems — not assumed.

## IV.2 Build-versus-Integrate Matrix

| Component | Decision | Rationale | Integration approach |
|---|---|---|---|
| Energy/electrical/battery/petroleum/market ontologies | **Build** | core IP; consistency across products | typed Python models + JSON schemas |
| Modelling layer, solver orchestration, status normalisation, infeasibility diagnosis | **Build** | differentiator; solver neutrality | `Model` → backends |
| LP/MILP solving | **Integrate** HiGHS (open), Gurobi/CPLEX/Xpress (licensed) | mature, fast | SciPy/HiGHS adapter; vendor adapters with licence checks |
| Power flow (balanced) | **Build (reference) + integrate** | teaching/validation reference; production via validated engines | pandapower/MATPOWER adapters, cross-checks |
| Unbalanced, short-circuit, dynamics, EMT | **Integrate** | specialist validated engines | OpenDSS, PowerModelsDistribution, PowerFactory/PSS/E/PSCAD file/API exchange |
| Battery electrochemistry | **Integrate** | PyBaMM etc. | parameter sets, simulation calls |
| Charging protocols | **Integrate** | standards (OCPP/OCPI/ISO 15118) | CPMS adapters; profile validation per vendor |
| Reservoir, multiphase, process simulators | **Integrate** | decades of validated physics | file/API adapters, orchestration |
| Scenario engine, experiment provenance, benchmarking, audit | **Build** | reproducibility and trust | ledger + model registry |
| Quantum execution | **Integrate** providers | provider SDKs | provider-neutral job model, preserving provider specifics |
| Identity, secrets, monitoring | **Integrate** | enterprise standards | OIDC/SAML IdP, vaults, OpenTelemetry |

For each integration the team documents: technology, problem addressed, licence, commercial restrictions, API availability, deployment requirements, integration complexity, performance implications, vendor dependence, recommended approach.

## IV.3 Architecture

**Start as a modular monolith** (single deployable, strict package boundaries, as in this repository) and split services only where scale, isolation or deployment boundaries justify it (e.g. solver workers, quantum job brokers).

| Plane | Contents |
|---|---|
| Control plane | projects, tenancy, RBAC/ABAC, approvals, audit ledger, model registry, scenario catalogue |
| Data plane | ingestion, validation, provenance, versioned datasets (PostgreSQL metadata, PostGIS for geometry, TimescaleDB/Parquet for time series, object storage for artefacts) |
| Execution plane | job queue (Celery/Temporal-class), solver workers (CPU/HPC), simulation adapters, quantum job broker |
| External interfaces | SCADA/EMS/DMS/ADMS/DERMS/historians (read-only by default), CPMS, market data, simulators, quantum providers |

**Canonical job lifecycle.** `submitted → validated → compiled → queued → running → (optimal | feasible | infeasible | unbounded | time_limit | error) → validated_against_physics → recommendation → approved/rejected → archived`, each transition audit-logged with input hashes, model version, solver version and configuration.

**Repository structure (this release).**

```
quflow-energy-optimization/
  pyproject.toml            # numpy-only core; extras: highs (scipy), api (fastapi), test
  quflow_energy/
    core/                   # units, provenance, timeseries, audit, safety, errors
    optimization/           # model, solvers (native simplex/B&B, HiGHS), multiobjective
    quantum/                # qubo, samplers (exhaustive, SA, statevector QAOA), workflow (eligibility, repair, benchmark)
    energy/                 # system, dispatch & UC, renewables, wind, solar, hydrogen, ccs, workforce
    grid/                   # network, topology, powerflow, opf, analysis, reliability, planning, microgrid, resilience
    storage/                # battery, degradation, tariff, dispatch
    ev/                     # vehicles, chargers, fleet charging, queueing, station location
    oilgas/                 # reservoir, production, pipeline, refinery
    markets/                # calendar, forecasting, trading (backtest, bidding, portfolio, risk, instruments)
    scenarios.py economics.py service.py cli.py
  tests/                    # foundation and domain tests (analytic checks, brute-force cross-checks)
scripts/zql33_labs/         # executed lab generator (render.py, d01_04 ... d17_20) and course checker
```

## IV.4 Studio Information Architecture (blueprint)

Role-separated workspaces: **Dashboard** (systems, runs, scenarios, data-quality alerts) · **System/Network modeller** (topology, asset registry, geographic layer clearly separate from electrical connectivity) · **Data integration** (sources, mapping, quality, provenance) · **Optimisation modeller** (variables, constraints, objective, solver choice, validation) · **Scenario builder** · **Execution centre** (status words exactly as §4.3, gaps, logs) · **Quantum research** (eligibility, QUBO inspection, qubit/slack overhead, provider, classical comparison, verdict) · **Results & intelligence** · **Executive decisions** (assumptions, risks, approvals) · **Administration & governance**. UI rule: no badge may suggest a validation that was not performed (e.g. never show "N-1 secure" from a DC screen).

## IV.5 Security, Governance and Critical-Infrastructure Safety

Implement RBAC (+ABAC where justified), tenant isolation, encryption in transit/at rest, secrets management, SSO (OIDC/SAML), API authentication, audit logging (hash-chained), data access and retention policies, model execution permissions, environment separation, secure SDLC, vulnerability management, backup/DR, customer-managed and on-premises deployment options. Assess (never claim without evidence) IEC 62443, IEC 62351 where applicable, NIST CSF, NIST SP 800-82, ISO/IEC 27001 and applicable national critical-infrastructure rules. Operational integrations are **read-only by default**; any write path requires the seven conditions of §8.2.

## IV.6 Customer Segments and First Use Cases

| Segment | Decision-makers / users | Pain points | Realistic first use case |
|---|---|---|---|
| Distribution utilities / DSOs | planning manager; distribution engineers | DER growth, losses, incomplete data | hosting-capacity screening + loss reduction studies |
| Transmission operators | planning head; study engineers | congestion, renewable integration | DC-OPF/LMP and N-1 screening automation feeding validated tools |
| IPPs & renewable developers | CFO/BD; grid engineers | curtailment, connection risk | hybrid allocation + storage value studies |
| Mini-grid developers / rural electrification | CEO/CTO; design engineers | cost, reliability, fuel | microgrid sizing with critical-load protection |
| C&I sites, campuses, hospitals, data centres | facility/energy managers | demand charges, outages | PV+BESS peak shaving and backup sizing |
| Fleet operators (buses, delivery, motorcycles) | fleet/ops managers | site capacity, readiness | depot charging coordination |
| Oil & gas operators | asset/production engineers | facility bottlenecks, energy cost | production allocation + pipeline flow optimisation |
| Traders, retailers, aggregators | trading head; quants; risk | volatility, imbalance, PPAs | PPA analytics, CVaR procurement, storage bidding research |
| Universities & labs | researchers | reproducibility | executed labs, benchmark datasets, quantum research workflows |

## IV.7 African Market Considerations (configurable, not universal)

Treat country conditions as **inputs**: grid reliability, data completeness, currency exposure, financing, tariffs, grid codes, voltage levels, utility structure, market structure. Examples to investigate with primary sources before commercial entry:

* **Kenya / East Africa** — geothermal-, hydro-, wind- and solar-rich generation; single-buyer utility structure with regional interconnection through the Eastern Africa Power Pool; strong mini-grid and electric-motorcycle ecosystems; industrial reliability needs. Practical first products: renewable and demand forecasting, PPA and procurement analytics, mini-grid and C&I PV+BESS sizing, e-motorcycle/bus depot charging, distribution loss and hosting-capacity studies. Petroleum opportunities require verifying the *current* status of upstream projects and regulation before any proposition.
* **Southern Africa** — Southern African Power Pool trading context; C&I backup and solar-plus-storage driven by supply constraints; mining microgrids.
* **West Africa** — West African Power Pool; distributed generation and diesel displacement; oil and gas operations (Nigeria, Ghana, Senegal, Côte d'Ivoire) where production and midstream optimisation are relevant.
* **North Africa** — gas, LNG and large renewable/hydrogen projects.

Distinguish operational regional power pools from liquid, continuously accessible wholesale exchanges; never assume open exchange-based trading. A Kenyan network model is not transferable to another country without re-parameterisation (grid codes, voltage levels, tariffs).

## IV.8 Commercial Packaging and Pricing Options

Packages: **Energy Optimization Core** (ontology, modelling, solver orchestration, SDK/API, scenarios) · **Grid Planning** (power flow orchestration, hosting capacity, expansion, resilience) · **Renewable & Storage** (allocation, BESS, microgrids) · **EV & Fleet Charging** · **Oil & Gas Optimization** (production, pipelines, refinery, drilling) · **Energy Markets Intelligence** (forecasting, backtesting, risk, PPAs) · **Quantum Energy Research** (QUBO workflows, provider connectors, benchmarking).
Models to evaluate: developer subscriptions; enterprise annual licences; per-project/per-study; solver/compute credits; quantum experiment credits (opt-in only — the classical product must stand alone); private/on-prem licences; academic licences; professional services and integrations. Third-party solver licences, market data, exchange and quantum provider fees are passed through transparently, never bundled into claims of savings.

## IV.9 Roadmap (dependency-ordered; no fixed dates without capacity estimates)

| Phase | Scope | Status in this release | Acceptance criteria |
|---|---|---|---|
| 1 Core foundations | ontology, units, provenance, data quality, modelling layer, solver orchestration, audit, safety boundary, SDK | **Delivered (v0.1.0)** | models compile; native = HiGHS on randomised LP/MILP; audit tamper detected; forbidden actions blocked |
| 2 First workflows | dispatch, storage, renewable allocation, microgrids, scenarios | **Delivered** | conservation checks pass; analytic toys match; labs 51–100, 201–250, 301–350 executed |
| 3 Advanced planning | power flow, OPF/LMP, N-1, hosting capacity, reconfiguration, expansion | **Delivered (balanced)** | Newton = Gauss–Seidel; LODF = brute force; LMP analytic match |
| 4 Enterprise intelligence | uncertainty, resilience, portfolio & risk, governance | **Partially delivered** (risk, resilience, scenarios); enterprise integrations planned | CVaR LP = direct CVaR; Kupiec implemented; approvals enforced |
| 5 Industrial & transition | hydrogen, CCS, oil & gas | **Delivered (screening level)** | material/energy balances; brute-force MILP checks |
| 6 Quantum & hybrid research | eligibility, QUBO/Ising, SA, statevector QAOA, benchmark, repair | **Delivered (emulation)**; hardware provider connectors planned | QUBO ground state = MILP optimum on all toy labs; verdict vocabulary enforced |
| 7 Integrations | pandapower/OpenDSS/PyBaMM/OCPP/OPM/market data adapters, REST service hardening, Studio | Planned | adapter results match native/reference engines within stated tolerances |
| 8 Enterprise scale & commercial | private deployment, HPC, partner ecosystem, pilots | Planned | governed end-to-end pilot against a documented customer baseline |

## IV.10 Recommended MVPs and Pilot Design

1. **Renewable + storage + microgrid** (foundation MVP): energy balance, allocation, storage scheduling, cost optimisation and uncertainty — demonstrable today with the delivered code.
2. **Distribution planning + hosting capacity + microgrid design** (Grid MVP): import feeder → validate → power flow → add solar/storage/demand scenarios → identify voltage/thermal constraints → optimise reinforcement/placement → design an associated microgrid → compare grid-connected vs islanded → engineering & investment report.
3. **Degradation-aware BESS + depot charging** (Storage/EV MVP).
4. **Production + pipeline optimisation** (Oil & Gas MVP).
5. **PPA/procurement analytics + forecasting** (Markets MVP).

**Pilot protocol.** Agree a documented customer baseline; freeze data snapshots with provenance; run QuFlow recommendations in *shadow mode*; compare against the baseline with pre-registered metrics; engineering review of every recommendation; report estimated (not verified) benefits until measured; publish negative findings to the customer.

---


# Part V — Deep Dives: Worked Problems, Derivations, Pitfalls and Exercises

This part slows down. Each section works one realistic problem **entirely by hand** (every intermediate number shown), then reproduces it with the SDK so you can see the two agree; lists the mistakes practitioners actually make; and ends with exercises and worked answers. Use it alongside the matching lab families.

---

## V.1 Power Grids — Newton–Raphson by Hand on a Two-Bus System

### V.1.1 Problem
Bus 1 is the slack ($V_1=1.0\angle0$). Bus 2 is a PQ load of $P_D=0.5$ pu, $Q_D=0.2$ pu (50 MW, 20 Mvar on 100 MVA). The line has $z=0.02+j0.06$ pu, no charging.

### V.1.2 Step 1 — admittances
$y=1/z=\frac{0.02-j0.06}{0.02^2+0.06^2}=\frac{0.02-j0.06}{0.004}=5-j15$ pu.
$Y_{11}=Y_{22}=5-j15$, $Y_{12}=Y_{21}=-5+j15$. So $G_{22}=5$, $B_{22}=-15$, $G_{21}=-5$, $B_{21}=15$.

### V.1.3 Step 2 — mismatch at flat start ($|V_2|=1,\theta_2=0$)
$P_2=|V_2|^2G_{22}+|V_2||V_1|(G_{21}\cos\theta_{21}+B_{21}\sin\theta_{21})=5-5=0$; $Q_2=-|V_2|^2B_{22}+|V_2||V_1|(G_{21}\sin\theta_{21}-B_{21}\cos\theta_{21})=15-15=0$.
Scheduled $P_2^{sch}=-0.5$, $Q_2^{sch}=-0.2$ ⇒ mismatch $F=[P_2-P^{sch}_2,\;Q_2-Q^{sch}_2]=[0.5,\;0.2]$.

### V.1.4 Step 3 — Jacobian at flat start
For bus 2 with $\theta_{21}=\theta_2$:
$\partial P_2/\partial\theta_2=|V_2||V_1|(-G_{21}\sin\theta_{21}+B_{21}\cos\theta_{21})=15$;
$\partial P_2/\partial|V_2|=2|V_2|G_{22}+|V_1|(G_{21}\cos\theta_{21}+B_{21}\sin\theta_{21})=10-5=5$;
$\partial Q_2/\partial\theta_2=|V_2||V_1|(G_{21}\cos\theta_{21}+B_{21}\sin\theta_{21})=-5$;
$\partial Q_2/\partial|V_2|=-2|V_2|B_{22}+|V_1|(G_{21}\sin\theta_{21}-B_{21}\cos\theta_{21})=30-15=15$.

$$J=\begin{bmatrix}15&5\\-5&15\end{bmatrix},\qquad \Delta x=-J^{-1}F=-\frac{1}{250}\begin{bmatrix}15&-5\\5&15\end{bmatrix}\begin{bmatrix}0.5\\0.2\end{bmatrix}=-\begin{bmatrix}0.026\\0.022\end{bmatrix}.$$

After one iteration: $\theta_2=-0.026$ rad ($-1.49^\circ$), $|V_2|=0.978$. Two more iterations converge to $|V_2|=0.97713$, $\theta_2=-1.525^\circ$; the mismatch falls $5\times10^{-1}\to1.3\times10^{-2}\to1.3\times10^{-5}\to1.4\times10^{-11}$ — textbook quadratic convergence (run the code to see every iterate).

### V.1.5 Step 4 — losses check
$I=(V_1-V_2)y$; $P_{loss}=|I|^2r$. With the converged voltage, $|I|=0.5511$ pu ⇒ $P_{loss}=0.5511^2\times0.02\times100=0.6075$ MW, and the slack supplies $50.6075$ MW.

```python
import numpy as np
from quflow_energy.grid import GridModel, ac_power_flow
Y = np.array([[5 - 15j, -5 + 15j], [-5 + 15j, 5 - 15j]])
V = np.array([1.0 + 0j, 1.0 + 0j]); Ssch = -(0.5 + 0.2j)
for k in range(1, 6):
    S2 = V[1] * np.conj(Y[1] @ V)
    F = np.array([S2.real - Ssch.real, S2.imag - Ssch.imag])
    print(f"iter {k}: |V2|={abs(V[1]):.6f}, th2={np.degrees(np.angle(V[1])):.4f} deg, max|F|={abs(F).max():.2e}")
    if abs(F).max() < 1e-12:
        break
    th, vm = np.angle(V[1]), abs(V[1])
    G21, B21, G22, B22 = -5, 15, 5, -15
    J = np.array([[vm * (-G21 * np.sin(th) + B21 * np.cos(th)), 2 * vm * G22 + (G21 * np.cos(th) + B21 * np.sin(th))],
                  [vm * (G21 * np.cos(th) + B21 * np.sin(th)), -2 * vm * B22 + (G21 * np.sin(th) - B21 * np.cos(th))]])
    dth, dvm = np.linalg.solve(J, -F)
    V[1] = (vm + dvm) * np.exp(1j * (th + dth))
g = GridModel("2bus"); g.add_bus("1", 132, "slack"); g.add_bus("2", 132)
g.add_generator("s", "1"); g.add_line("L", "1", "2", r_pu=0.02, x_pu=0.06); g.add_load("d", "2", 50, 20)
r = ac_power_flow(g)
print("SDK:", round(r.vm["2"], 6), round(r.va_deg["2"], 4), "losses", round(r.losses_mw, 4), "slack", round(r.slack_p_mw, 4))
```

### V.1.6 Pitfalls
1. **Mixing bases.** Transformer impedance given on its own MVA rating must be converted: $z_{sys}=z_{own}\,S_{b,sys}/S_{rated}$. `add_transformer` does this; hand data imports often do not.
2. **Sign conventions.** QuFlow injections are generation-positive; loads are negative injections. A sign slip shows up as power flowing *into* the slack under heavy load — check $\sum P_i=P_{loss}\ge0$.
3. **PV buses without Q limits.** A PV bus may need impossible reactive power; enable `enforce_q_limits` and inspect PV→PQ switches.
4. **Reading `secure=True` as "safe".** It covers steady-state limits at one operating point only.
5. **DC power flow for distribution.** Labs 11–20 quantify the error growth with R/X.

### V.1.7 Exercises
1. Repeat V.1.4 with $Q_D=0$. *Answer:* $F=[0.5,0]$, $\Delta x=-\frac1{250}[7.5, 2.5]=[-0.03,-0.01]$, so $|V_2|$ drops less (≈0.99) — reactive load is what depresses voltage on inductive lines.
2. For the 3-bus LMP case, show that when $\tfrac23D\le F$ every LMP equals $c_1$. *Answer:* the cheapest unit is marginal everywhere and no constraint binds; a marginal MW at any bus is served by G1 at $c_1$.
3. Derive LODF for a two-line parallel corridor with equal reactances. *Answer:* each carries half; outage of one transfers 100 % to the other ⇒ LODF $=1$ (denominator $1-\tfrac12=\tfrac12$, numerator $\tfrac12$).

---

## V.2 Renewables — Weibull Integration and Curtailment Economics by Hand

### V.2.1 Weibull moments
For $k=2$ (Rayleigh), $\Gamma(1.5)=0.8862$ so $\bar v=0.886c$. With $c=8$ m/s, $\bar v=7.09$ m/s. Probability wind exceeds rated 12 m/s: $P(v>12)=e^{-(12/8)^2}=e^{-2.25}=0.105$; probability below cut-in 3 m/s: $1-e^{-(3/8)^2}=0.131$. A 3 MW turbine is therefore at full output ≈10.5 % of hours and idle ≈13 % — the capacity factor (0.30 for this curve) sits between.

```python
import math
from quflow_energy.energy.wind import Turbine, capacity_factor
k, c = 2.0, 8.0
print("mean speed", round(c * math.gamma(1 + 1 / k), 3), "P(v>12)", round(math.exp(-(12 / c) ** k), 4),
      "P(v<3)", round(1 - math.exp(-(3 / c) ** k), 4), "CF", round(capacity_factor(Turbine(), k, c), 4))
```

### V.2.2 Curtailment marginal value
At an hour with $r_t=105$ MW and sink capacities summing to 75 MW, the marginal value of one more MW of electrolyser capacity is the electrolyser value (35) — because the extra MW would otherwise be curtailed (value 0). At an hour with $r_t=50$ MW, it is 0: the sink is not the bottleneck. **Investment value of a sink = Σ over hours where it binds of its value** — the shadow-price logic of §E.15 applied to renewables.

### V.2.3 Pitfalls
* Counting curtailed energy as "lost revenue" at the export price even in hours when export was capped — the counterfactual must be feasible.
* Using capacity factors from one year as if certain — inter-annual variability for wind is often ±10 %.
* Forgetting that storage charged from curtailed energy still pays round-trip losses.

### V.2.4 Exercises
1. With $k=2.5$, $c=8$: compute mean speed. *Answer:* $\Gamma(1.4)=0.8873$ ⇒ 7.10 m/s — nearly the same mean, but a narrower distribution and *higher* CF for this power curve (fewer idle hours).
2. In the allocation LP, prove the curtailment variable is zero whenever any sink has spare capacity and positive value. *Answer:* moving $\epsilon$ from curtailment to that sink raises the objective by $\epsilon v>0$, contradicting optimality.

---

## V.3 Forecasting — Ridge Regression on Three Points by Hand

### V.3.1 Problem
Data $(x,y)$: $(0,1),(1,3),(2,4)$. One feature, standardised: $\mu=1$, $\sigma=\sqrt{2/3}=0.8165$ ⇒ $z=[-1.2247,0,1.2247]$. Design $Z=[\mathbf1,z]$.

$Z^\top Z=\begin{bmatrix}3&0\\0&3\end{bmatrix}$, $Z^\top y=\begin{bmatrix}8\\3.6742\end{bmatrix}$.
With $\lambda=1$ (intercept unpenalised): $\beta_0=8/3=2.667$, $\beta_1=3.6742/(3+1)=0.9186$.
OLS ($\lambda=0$) would give $\beta_1=1.2247$: ridge **shrinks** the slope toward zero by the factor $3/(3+\lambda)$ in this orthogonal case.

```python
import numpy as np
from quflow_energy.markets.forecasting import RidgeForecaster
X = np.array([[0.0], [1.0], [2.0]]); y = np.array([1.0, 3.0, 4.0])
for lam in (0.0, 1.0, 10.0):
    print(lam, np.round(RidgeForecaster(lam).fit(X, y).beta, 4))
```

### V.3.2 Why the seasonal-naive baseline is hard to beat
Electricity load is dominated by daily and weekly cycles; seasonal naive copies them exactly, with error equal to day-to-day change. Models win only when they explain *changes* (temperature, holidays, events) — which is why features matter more than model complexity.

### V.3.3 Pitfalls
* Standardising with full-sample statistics (leakage).
* Using observed temperature at forecast time (you only have a temperature forecast).
* Reporting MAPE when load can approach zero (feeder level, solar-netted load).
* Choosing hyper-parameters on the test set.

### V.3.4 Exercises
1. Show the pinball loss at $\tau=0.5$ equals half the absolute error. *Answer:* $\max(0.5e,-0.5e)=0.5|e|$.
2. Why can a 90 % interval cover 97 % of test points and still be bad? *Answer:* it is over-wide (low sharpness); calibration and sharpness must both be assessed.

---

## V.4 Distribution — Voltage Rise and Hosting Capacity by Hand

### V.4.1 Problem
An 11 kV feeder section (to the PV bus) of $R=2.4\,\Omega$, $X=2.8\,\Omega$ (8 km of $0.3+j0.35$). $Z_b=11^2/10=12.1\,\Omega$ ⇒ $r=0.198$, $x=0.231$ pu on 10 MVA.
Voltage rise from injecting $P$ (pu) with reactive $Q$ (pu, positive = injection): $\Delta V\approx rP+xQ$.
* Unity pf, $P=0.3$ pu (3 MW): $\Delta V\approx0.0595$ pu — from 1.0 pu this already exceeds 1.05.
* Absorbing at pf 0.95 ($Q=-0.329P$): $\Delta V\approx P(0.198-0.076)=0.122P$ ⇒ the 1.05 limit allows $P\approx0.41$ pu (4.1 MW) before considering load and thermal limits.

The SDK numbers differ (load on the feeder offsets rise, and the linearisation is approximate), but the *mechanism* — reactive absorption trades voltage rise for current, pushing the binding constraint toward thermal — is exactly what Labs 171–180 show.

### V.4.2 Loss-minimising capacitor size (single lumped load)
For a load $P+jQ$ at the end of a line of resistance $R$, losses $\propto P^2+(Q-Q_c)^2$ are minimised at $Q_c=Q$ (full compensation); for distributed loads, the optimum single capacitor of size ≈ ⅔ of total feeder Q placed ≈ ⅔ of the way along is the classic "two-thirds rule" for uniformly distributed loads — a useful sanity check against the screening output.

### V.4.3 Pitfalls
* Computing hosting capacity at peak load (the overvoltage worst case is at **minimum** load and maximum PV).
* Ignoring that bisection assumes monotonicity (meshed networks may violate it).
* Treating a spanning tree as acceptable without checking protection reach and switching limits.

### V.4.4 Exercises
1. With $r=0.2$, $x=0.2$, at what pf does $\Delta V=0$ for any $P$? *Answer:* $Q=-P\,r/x=-P$ ⇒ pf $=1/\sqrt2=0.707$ absorbing — usually beyond inverter capability; real limits are ≈0.9.
2. Count spanning trees of a 4-node ring. *Answer:* 4 (remove any one of four branches).

---

## V.5 Storage — Arbitrage Break-even and Degradation Cost by Hand

### V.5.1 Break-even spread
Buying 1 MWh at $p_L$ delivers $\eta_c\eta_d=RTE$ MWh. Profit per MWh bought: $RTE\cdot p_H-p_L-c_{deg}RTE$. Break-even: $p_H/p_L=1/RTE+c_{deg}/p_L$. With RTE 0.88, $p_L=40$, $c_{deg}=20$: $p_H\ge45.45+20=65.45$.

### V.5.2 Degradation cost from economics
Replacement cost 250,000 per MWh of capacity; cycle life 6,000 at 80 % DoD; end-of-life 80 % capacity. Lifetime discharge per MWh capacity $\approx6000\times0.8\times(1+0.8)/2=4320$ MWh ⇒ $c_{deg}=250000/4320=57.9$ per MWh — the number the SDK prints in §E.5.

### V.5.3 Rainflow by hand
SoC trace $[0.5,0.9,0.3,0.7,0.2,0.6]$. Turning points: all. Stack processing (three-point rule):
push 0.5, 0.9, 0.3 → X=|0.3−0.9|=0.6 ≥ Y=|0.9−0.5|=0.4 and the stack has 3 points ⇒ half cycle of range 0.4; drop 0.5. Stack [0.9,0.3]; push 0.7 → X=0.4 < Y=0.6, continue; push 0.2 → X=0.5 < 0.4? no: X=|0.2−0.7|=0.5 ≥ Y=|0.7−0.3|=0.4 ⇒ full cycle of range 0.4 (0.3↔0.7); remove 0.3, 0.7 ⇒ stack [0.9,0.2]; push 0.6 → X=0.4 < Y=0.7; end. Residue half cycles 0.7 (0.9→0.2) and 0.4 (0.2→0.6).

```python
from quflow_energy.storage import degradation
for rng_, mean, cnt in degradation.rainflow([0.5, 0.9, 0.3, 0.7, 0.2, 0.6]):
    print(f"range {rng_:.2f}, mean {mean:.2f}, count {cnt}")
print("cost per MWh:", round(degradation.degradation_cost_per_mwh(250_000, 6000), 1))
```

### V.5.4 Pitfalls
* Missing terminal SoC (free energy).
* Applying one RTE to all power levels (efficiency varies with C-rate and temperature).
* Pricing degradation per cycle while dispatching per MWh — inconsistent units.
* Treating BMS-reported SoC as a measurement (it is an estimate with error).

### V.5.5 Exercises
1. With RTE 0.81 and $p_L=30$, minimum $p_H$ without degradation? *Answer:* $30/0.81=37.04$.
2. Why can the LP with negative prices cycle energy wastefully? *Answer:* losses become a paid "sink"; adding the exclusivity binary removes the artefact where the hardware cannot do it.

---

## V.6 EV Charging — Feasibility, Taper and Queueing by Hand

### V.6.1 Departure feasibility
Van: 60 kWh battery, arrives 25 %, needs 85 %, 22 kW charger, η 0.95, dwell 8 h. Needed energy $0.6\times60=36$ kWh; deliverable $8\times22\times0.95=167$ kWh ⇒ feasible with large slack, so the optimiser can **shift** charging into cheap hours. A 50 kW car with 3 h dwell needing 0.3→0.9 of 60 kWh (36 kWh) can deliver at most 142.5 kWh nominal — but with taper from 80 %, the last 6 kWh above 80 % charge at ≤10–55 % of nameplate, which is why Labs 271–280 sometimes show shortfall.

### V.6.2 Erlang-C by hand
$\lambda=8$/h, $1/\mu=0.5$ h ⇒ $a=4$ Erlangs. With $c=5$: $\rho=0.8$; $\sum_{k=0}^4a^k/k!=1+4+8+10.667+10.667=34.33$; top $=4^5/5!/(1-0.8)=8.533/0.2=42.67$; $P_W=42.67/77.0=0.554$; $W_q=0.554/(5\cdot2-8)=0.277$ h ≈ 16.6 min. With $c=6$: $W_q\approx4.3$ min — matching the SDK's choice of 6 chargers for a 5-min target in §E.6.

```python
from quflow_energy.ev import erlang_c_wait
for c in (5, 6, 7):
    q = erlang_c_wait(8, 0.5, c)
    print(c, round(q["p_wait"], 4), round(q["mean_wait_h"] * 60, 2), "min")
```

### V.6.3 Pitfalls
* Assuming all EVs are V2G-capable; assuming OCPP support means interoperability.
* Optimising fleet charging without the depot's non-EV base load.
* Using nameplate charger power without the vehicle's acceptance curve.

### V.6.4 Exercises
1. At what arrival rate does a 6-charger site become unstable? *Answer:* $\rho=1$ ⇒ $\lambda=c\mu=12$/h.
2. If the site limit is 110 kW and 10 vans need 36 kWh each over 8 h, what is the minimum feasible average power? *Answer:* $360/(8\times0.95)=47.4$ kW — well under 110 kW, so a coordinated schedule exists; uncoordinated arrival bunching still breaches it.

---

## V.7 Microgrids — Annualised Cost and LCOE by Hand

### V.7.1 Problem
Island village: 1.2 MW PV (700,000/MW, 25 y, 2 % O&M), 4 MWh / 1 MW battery (250,000/MWh + 120,000/MW, 12 y, 2 %), 0.4 MW diesel (400,000/MW, 15 y, 4 %), 8 % discount rate. Annual served energy 3,900 MWh, diesel output 600 MWh at 250/MWh.

$CRF(8\%,25)=0.0937$, $CRF(8\%,12)=0.1327$, $CRF(8\%,15)=0.1168$.
* PV: $1.2\times700{,}000\times(0.0937+0.02)=95{,}490$
* Battery energy: $4\times250{,}000\times(0.1327+0.02)=152{,}700$
* Battery power: $1\times120{,}000\times0.1527=18{,}324$
* Diesel: $0.4\times400{,}000\times(0.1168+0.04)=25{,}088$
* Fuel: $600\times250=150{,}000$
Total ≈ 441,600 per year ⇒ **LCOE ≈ 113 per MWh**.

```python
from quflow_energy.economics import crf
parts = {"pv": 1.2 * 700_000 * (crf(.08, 25) + .02), "bat_e": 4 * 250_000 * (crf(.08, 12) + .02),
         "bat_p": 1 * 120_000 * (crf(.08, 12) + .02), "diesel": 0.4 * 400_000 * (crf(.08, 15) + .04), "fuel": 600 * 250}
print({k: round(v) for k, v in parts.items()}, "LCOE", round(sum(parts.values()) / 3900, 1))
```

### V.7.2 Pitfalls
* Excluding unserved energy from LCOE (a design that sheds load looks cheap).
* Representative-day models that hide multi-day cloudy periods — add stress days.
* Ignoring battery replacement within project life (12 y battery in a 25 y project).

### V.7.3 Exercises
1. Raise the discount rate to 12 %: which component's annual cost rises most in relative terms? *Answer:* PV (longest life ⇒ CRF most sensitive: 0.0937→0.1275, +36 %).
2. Why does the RE-fraction frontier steepen near 100 %? *Answer:* the last diesel hours are long night/cloudy periods; replacing them needs storage energy that is used rarely, so cost per avoided MWh rises sharply.

---

## V.8 Unit Commitment — A Three-Hour Problem by Hand

### V.8.1 Problem
Units: A (100 MW, 20/MWh, min 40 MW, start-up 500, must stay on ≥2 h once started), B (60 MW, 60/MWh, min 10 MW, start-up 100). Demand: 80, 140, 70 MW. Both off at $t=0$.

Enumerate commitment patterns:
* A on all hours: A covers 80 and 70 alone; hour 2 needs 40 more ⇒ B on in hour 2 only. Cost: start A 500 + start B 100 + energy $20(80+100+70)+60\times40=5000+2400$ ⇒ **8,000**.
* A on hours 1–2 only: hour 3 needs B for 70 > 60 ⇒ infeasible (unserved).
* B alone: cannot serve 80 MW.
Optimal: A on all hours, B in hour 2 (B at 40 MW within [10,60]).

```python
from quflow_energy.energy import Generator, unit_commitment
gens = [Generator("A", 100, 20, min_mw=40, startup_cost=500, min_up_h=2), Generator("B", 60, 60, min_mw=10, startup_cost=100)]
r = unit_commitment(gens, [80, 140, 70])
print(r.status, r.objective, r.commitment, {k: v.round(1).tolist() for k, v in r.generation.items()})
```

### V.8.2 Pitfalls
* Forgetting minimum stable generation (a unit "on" at 2 MW).
* Modelling start-up costs without the $v_t$ logic (cost charged every hour on).
* Claiming optimality when the MIP gap is non-zero.

### V.8.3 Exercises
1. If B's start-up cost were 3,000, what changes? *Answer:* nothing feasible avoids B in hour 2 (A max 100 < 140); cost rises to 10,900 — or the model sheds 40 MW at VoLL if VoLL×40 < 3,000+2,400.
2. Write the min-up constraint for A at $t=2$ with $UT=2$. *Answer:* $v_{A,1}+v_{A,2}\le u_{A,2}$.

---

## V.9 Wind Layout — Wake Loss for Three Aligned Turbines by Hand

Turbines at 0, 5D and 10D in a line, wind along the line at 9 m/s, $C_T=0.8$, $k=0.075$, $D=100$ m.
* T2 (5D): $\delta_{12}=0.553\times(50/87.5)^2=0.1806$.
* T3: from T1 at 10D: $r_w=125$, $\delta_{13}=0.553\times0.16=0.0885$; from T2 at 5D: $0.1806$. RSS: $\sqrt{0.0885^2+0.1806^2}=0.2011$.
Speeds: 9, 7.375, 7.191 m/s. Powers (cubic curve): 1.238, 0.660, 0.608 MW ⇒ farm 2.51 MW vs 3.71 free-stream: **32.5 % wake loss** for a single direction — the reason real layouts stagger rows and exploit wind-rose diversity.

```python
from quflow_energy.energy.wind import Turbine, farm_power
p, v = farm_power([(0, 0), (500, 0), (1000, 0)], 9.0, 270, Turbine())
print(v.round(3), round(p, 3), "loss", round(1 - p / (3 * float(Turbine().power(9.0))), 3))
```

**Pitfalls.** Linear superposition double-counts deficits (RSS is the common screening choice); ignoring that above rated speed wake deficits cost less power; optimising on one direction.
**Exercise.** Stagger T2 laterally by 100 m: is it still waked? *Answer:* $r_w=87.5$ m < 100 m ⇒ outside the top-hat wake (a real Gaussian wake would still show partial deficit).

---

## V.10 Solar — Noon Elevation and Tilt by Hand

Johannesburg ($\phi=-26.2^\circ$), June solstice ($\delta=+23.45^\circ$): noon elevation $=90-|\phi-\delta|=90-49.65=40.35^\circ$; December: $90-|-26.2+23.45|=87.25^\circ$. A north-facing tilt near the latitude (≈20–26°) balances the year; the clear-sky screening sweep in §E.10 returned 20°.

Row pitch for a 2.3 m table at 25° tilt with a 40° winter-noon sun: $2.3\cos25^\circ+2.3\sin25^\circ/\tan40^\circ=2.085+1.158=3.24$ m, GCR 0.71.

```python
from quflow_energy.energy import solar
print(round(float(solar.declination_deg(172)), 2), round(solar.row_pitch_m(2.3, 25, 40), 3))
```

**Pitfalls.** Clock time ≠ solar time; using GHI as POA; ignoring temperature derate (≈ −0.4 %/°C).
**Exercise.** Day length in Nairobi at the June solstice? *Answer:* $\omega_s=\arccos(-\tan(-1.3^\circ)\tan23.45^\circ)=\arccos(0.0098)=89.44^\circ$ ⇒ 11.93 h — nearly constant year-round at the equator.

---

## V.11 Exploration — A Three-Prospect Portfolio by Hand

| Prospect | $P_g$ | NPV if success | Dry cost | Well cost | EMV |
|---|---|---|---|---|---|
| A | 0.30 | 200 | 30 | 30 | $0.3\cdot200-0.7\cdot30=39$ |
| B | 0.10 | 500 | 40 | 40 | $50-36=14$ |
| C | 0.45 | 90 | 20 | 20 | $40.5-11=29.5$ |

Budget 60: feasible sets {A,C} (cost 50, EMV 68.5), {A} 39, {B} 14, {C} 29.5, {B,C} (60, 43.5). **Optimal {A,C}**, $P(\text{both dry})=0.7\times0.55=0.385$ — more than a one-in-three chance the whole programme finds nothing, which a risk-averse company may not accept even with positive EMV.

```python
from quflow_energy.oilgas import exploration_portfolio
pros = [{"name": "A", "pg": .30, "npv_success": 200, "dry_hole_cost": 30, "cost": 30},
        {"name": "B", "pg": .10, "npv_success": 500, "dry_hole_cost": 40, "cost": 40},
        {"name": "C", "pg": .45, "npv_success": 90, "dry_hole_cost": 20, "cost": 20}]
out = exploration_portfolio(pros, budget=60)
print(out["emv"], out["selected"], round(out["portfolio_emv"], 2), round(out["p_all_dry"], 3))
```

**Pitfalls.** Treating $P_g$ as objective truth; assuming independent outcomes in one play (shared charge risk correlates failures); using P50 in-place volume as recoverable volume.
**Exercises.** (1) Give A and C a shared-source dependency: $P(\text{both dry})$ rises — why? *Answer:* if the source fails both fail together; the joint failure probability exceeds the independent product. (2) What VOI does a perfectly reliable survey on B have? *Answer:* with perfect information you drill only on success: $EV=0.1\times500=50$; prior EMV 14 ⇒ VOI = 36.

---

## V.12 Reservoir — Decline and Material Balance by Hand

**Hyperbolic decline.** $q_i=1000$ bbl/d, $D_i=0.08$/month, $b=0.5$. After 12 months: $q=1000(1+0.5\cdot0.08\cdot12)^{-2}=1000/1.48^2=456.5$ bbl/d. Cumulative (rate×months): $N_p=\frac{1000^{0.5}}{0.5\cdot0.08}(1000^{0.5}-456.5^{0.5})=\frac{31.62}{0.04}(31.62-21.37)=8{,}108$ bbl/d-months ≈ 246,000 bbl (×30.4 d).

**Material balance.** $p_i/z_i=5000$; after producing 20 and 40 bcf, $p/z=4000$ and $3000$ ⇒ slope $-50$/bcf ⇒ $G=5000/50=100$ bcf.

```python
from quflow_energy.oilgas import arps_rate, arps_cumulative, gas_material_balance
print(round(float(arps_rate(12, 1000, .08, .5)), 1), round(float(arps_cumulative(12, 1000, .08, .5)), 0))
print(round(gas_material_balance([5000, 4000, 3000], [0, 20, 40])["ogip"], 3))
```

**Pitfalls.** Fitting decline through a choke change; extrapolating $b>1$ to infinity (infinite EUR); ignoring aquifer support in p/z.
**Exercises.** (1) Exponential decline at 10 %/yr from 1000 bbl/d to an economic limit of 100 bbl/d: time? *Answer:* $\ln10/0.1=23$ years. (2) With water drive, does p/z bend up or down vs Gp? *Answer:* up (pressure support), so a naive line *over*-estimates OGIP.

---

## V.13 Drilling — The Exchange Argument Step by Step

Two wells, one rig, linear delay cost $w_jC_j$: $j$ ($p=4$, $w=8$) and $k$ ($p=2$, $w=6$).
Order $j\to k$: $8\cdot4+6\cdot6=68$. Order $k\to j$: $6\cdot2+8\cdot6=60$. Ratios $w/p$: $j=2$, $k=3$ ⇒ WSPT puts $k$ first — cost 60, optimal. In general the swap changes cost by $w_kp_j-w_jp_k$, so the higher ratio goes first.

```python
import itertools
jobs = {"j": (4, 8), "k": (2, 6)}
for order in itertools.permutations(jobs):
    t = cost = 0
    for n in order:
        t += jobs[n][0]; cost += jobs[n][1] * t
    print(order, cost)
```

**Pitfalls.** Forgetting rig moves (sequence-dependent setup breaks WSPT); horizons too short (wells silently "disappear" — the SDK reports them as unscheduled); confusing drilling schedule optimisation with well-control decisions.
**Exercise.** With sequence-dependent move times, is WSPT still optimal? *Answer:* no — the problem becomes TSP-like; use the MILP or metaheuristics.

---

## V.14 Pipelines — Hydraulics by Hand

**Liquid.** $Q=0.1$ m³/s in $D=0.3$ m: $A=0.0707$ m², $v=1.415$ m/s; $Re=850\times1.415\times0.3/0.01=36{,}075$ (turbulent). Swamee–Jain with $\varepsilon/D=1.5\times10^{-4}$: $f=0.25/[\log_{10}(4.05\times10^{-5}+5.74/12{,}624)]^2=0.25/[\log_{10}(4.95\times10^{-4})]^2=0.25/(-3.305)^2=0.0229$. Over 20 km: $\Delta p=0.0229\times(20000/0.3)\times850\times1.415^2/2=1.30\times10^6$ Pa = 13.0 bar; pump at 75 %: $0.1\times1.30\times10^6/0.75=173$ kW.

**Gas.** With $K$ from Weymouth, $p_2=\sqrt{p_1^2-KQ^2}$: for $p_1=70$ bar, $KQ^2=900$ bar² ⇒ $p_2=\sqrt{4900-900}=63.2$ bar. Doubling $Q$ quadruples $KQ^2$ (3600) ⇒ $p_2=36.1$ bar — pressure falls fast near capacity, which is why compression is added well before the limit.

```python
from quflow_energy.oilgas import liquid_pressure_drop
s = liquid_pressure_drop(0.1, 0.3, 20_000)
print({k: (round(v, 5) if isinstance(v, float) else v) for k, v in s.items()})
```

**Pitfalls.** Using the laminar factor in turbulent flow; confusing gauge and absolute pressure in gas equations (Weymouth uses absolute); ignoring elevation for liquids.
**Exercise.** At what $Q$ does $p_2$ reach zero in the gas example? *Answer:* $KQ^2=4900$ ⇒ $Q=Q_0\sqrt{4900/900}=2.33\,Q_0$ — physically, choked/sonic limits and minimum delivery pressures apply long before.

---

## V.15 Refinery — A Two-Crude LP Solved Graphically

Crudes L (margin 12/bbl after product value, uses 0.25 FCC per bbl) and H (margin 15/bbl, uses 0.35 FCC). CDU ≤ 200, FCC ≤ 60, H ≤ 120.
Vertices: H=120 ⇒ FCC uses 42, leaving 18/0.25=72 of L ⇒ L+H=192 ≤ 200 ✓, margin $12\cdot72+15\cdot120=2664$. CDU binding with FCC binding: $L+H=200$, $0.25L+0.35H=60$ ⇒ $H=100$, $L=100$: margin $2700$. Check H=100 ≤ 120 ✓. **Optimum L=100, H=100, margin 2,700**; both CDU and FCC bind; shadow prices solve $\lambda_{cdu}+0.25\lambda_{fcc}=12$, $\lambda_{cdu}+0.35\lambda_{fcc}=15$ ⇒ $\lambda_{fcc}=30$, $\lambda_{cdu}=4.5$.

```python
from quflow_energy.optimization import Model
m = Model("two_crude")
L, H = m.var("L", 0), m.var("H", 0, 120)
m.add(L + H <= 200, "cdu"); m.add(0.25 * L + 0.35 * H <= 60, "fcc")
m.maximize(12 * L + 15 * H)
r = m.solve()
print(r.value(L), r.value(H), r.objective)
for cap, name in ((200.5, "cdu"), (60.5, "fcc")):
    m2 = Model("p"); L2, H2 = m2.var("L", 0), m2.var("H", 0, 120)
    m2.add(L2 + H2 <= (cap if name == "cdu" else 200)); m2.add(0.25 * L2 + 0.35 * H2 <= (cap if name == "fcc" else 60))
    m2.maximize(12 * L2 + 15 * H2)
    print(name, "shadow price ~", round((m2.solve().objective - r.objective) / 0.5, 3))
```

**Pitfalls.** Yields that sum to more than 1; linear octane blending treated as exact; using shadow prices far outside the current basis.
**Exercise.** Raise H's availability cap to 200: new optimum? *Answer:* unchanged (H=100 is set by the CDU/FCC intersection, not by availability).

---

## V.16 Carbon Capture — Captured vs Avoided by Hand

500 MW gross coal unit, 0.85 t/MWh, 90 % capture ⇒ 382.5 t/h captured. Reboiler 3.5 GJ/t ⇒ 1,338.75 GJ/h = 371.9 MW_th; at 0.22 MW_e lost per MW_th ⇒ 81.8 MW; compression 100 kWh/t ⇒ 38.25 MW. Net 380 MW.
Net intensity: $500\cdot0.85\cdot0.1/380=0.112$ t/MWh. **Avoided** per net MWh $=0.85-0.112=0.738$; **captured** per net MWh $=382.5/380=1.007$. The difference (0.27 t/MWh) is the extra fuel burned to run the capture plant.

**Pitfalls.** Reporting captured as avoided; omitting upstream methane of extra fuel; claiming permanence without storage MRV.
**Exercise.** What reboiler duty makes avoided = 0.8 t/MWh? *Answer:* solve $0.85-42.5/P_{net}=0.8$ ⇒ $P_{net}=850$ — impossible (> gross), so 0.8 is unreachable at 90 % capture for this unit: higher capture fraction is needed.

---

## V.17 Hydrogen — LCOH by Hand

10 MW electrolyser, 1,000/kW capex, 20 years, 8 %, 3 % O&M, CF 50 %, SEC 52, electricity 40/MWh.
Energy $=10\times8760\times0.5=43{,}800$ MWh; hydrogen $=43{,}800\times1000/52=842{,}308$ kg.
Annualised capex $=10^7\times(0.1019+0.03)=1{,}318{,}520$; electricity $=1{,}752{,}000$. LCOH $=3{,}070{,}520/842{,}308=3.65$ per kg (energy share 57 %).
Doubling CF to 100 % at the same price halves the capex share: LCOH $=(1.3185\times10^6+3.504\times10^6)/1.6846\times10^6=2.86$ — but in practice electricity price rises with CF (buying expensive hours), so the true optimum is interior (Labs 831–840).

**Pitfalls.** Ignoring stack replacement; mixing HHV and LHV; assuming free curtailed power at high CF.
**Exercise.** Electricity price at which energy is 70 % of LCOH (CF 50 %)? *Answer:* $E p/(E p+1.3185\times10^6)=0.7$ ⇒ $p=0.7\cdot1.3185\times10^6/(0.3\cdot43{,}800)=70.2$/MWh.

---

## V.18 Resilience — COPT by Hand

Units 50 MW (q=0.05) ×2 and 100 MW (q=0.08). Convolution:

| Capacity out | Probability |
|---|---|
| 0 | $0.95^2\cdot0.92=0.8303$ |
| 50 | $2\cdot0.95\cdot0.05\cdot0.92=0.0874$ |
| 100 | $0.05^2\cdot0.92+0.95^2\cdot0.08=0.0023+0.0722=0.0745$ |
| 150 | $2\cdot0.95\cdot0.05\cdot0.08=0.0076$ |
| 200 | $0.05^2\cdot0.08=0.0002$ |

LOLP at 150 MW load (available < 150 ⇔ outage > 50): $0.0745+0.0076+0.0002=0.0823$ ✓ (§E.18).

```python
from quflow_energy.grid.reliability import copt
levels, p = copt([(50, .05), (50, .05), (100, .08)], step=50)
print([(int(l), round(float(x), 4)) for l, x in zip(levels, p)])
```

**Pitfalls.** Ignoring correlated outages (common-mode failures, droughts for hydro); comparing SAIDI across utilities with different exclusion rules.
**Exercise.** LOLE over a day with load 150 MW for 4 h and 90 MW for 20 h? *Answer:* at 150 MW, loss occurs when available < 150 ⇔ outage > 50 MW: $P=0.0823$. At 90 MW, loss occurs only when available < 90 ⇔ outage > 110 MW ⇔ outage ∈ {150, 200}: $P=0.0076+0.0002=0.0078$ (an outage of exactly 100 MW leaves 100 MW ≥ 90). LOLE $=4\times0.0823+20\times0.0078=0.329+0.156=0.485$ h/day. Check with `adequacy([(50,.05),(50,.05),(100,.08)], [150]*4+[90]*20)`.
---

## V.19 Workforce — A 2×2 Assignment by Hand

Jobs J1 (3 h, skill hv, emergency), J2 (6 h, skill meter). Technicians A {hv, meter}, B {meter}, 8 h shifts. Eligibility: J1→A only; J2→A or B. A takes J1 (forced). J2 to A would need 9 h (1 h overtime); to B fits in 6 h. With travel equal, assignment {J1→A, J2→B}, no overtime. If B is uncertified, J2→A with 1 h overtime vs deferral: the solver compares overtime cost (e.g. 50) with unserved penalty (500×priority) ⇒ overtime.

```python
from quflow_energy.energy.workforce import Job, Technician, assign
jobs = [Job("J1", 3, {"hv"}, emergency=True), Job("J2", 6, {"meter"})]
for certified in (True, False):
    techs = [Technician("A", {"hv", "meter"}), Technician("B", {"meter"}, certified=certified)]
    out = assign(jobs, techs)
    print("B certified" if certified else "B uncertified", out["assignment"], {k: round(v, 2) for k, v in out["overtime_h"].items()})
```

**Pitfalls.** Soft-constraining emergencies; letting expired certificates through; ignoring fatigue/rest rules.
**Exercise.** Two emergencies each needing hv, 5 h each, one hv technician with 8 h + 2 h overtime: feasible? *Answer:* 10 h ≤ 10 h ⇒ feasible only with full overtime; with 1.5 h overtime it is infeasible and `diagnose_infeasibility` reports a 0.5 h relaxation on that technician's capacity.

---

## V.20 Trading — CVaR, Newsvendor and Parity by Hand

**CVaR on five equally likely losses** $\{1,2,3,4,10\}$ at $\alpha=0.8$: VaR$_{0.8}=4$ (cumulative probability reaches 0.8 at 4); CVaR $=4+\frac{0.2\cdot(10-4)}{0.2}=10$ — the mean of the worst 20 %.
**Newsvendor.** Short penalty 30, long penalty 10 ⇒ $\tau=10/40=0.25$: bid the 25th percentile of production — under-bidding is cheaper than over-bidding here.
**Black-76 parity.** $F=60$, $K=55$, $r=5\%$, $T=0.5$: $c-p=e^{-0.025}\times5=4.877$ regardless of volatility.
**Kupiec.** 14 exceptions in 750 days at 99 % (expected 7.5): $\hat p=0.01867$; $LR=-2[\ln((0.99)^{736}(0.01)^{14})-\ln((0.98133)^{736}(0.01867)^{14})]=4.53>3.841$ ⇒ reject: the model under-states risk.

```python
import math
from quflow_energy.markets import kupiec_pof
from quflow_energy.scenarios import weighted_cvar, weighted_var
print(weighted_var([1, 2, 3, 4, 10], [.2] * 5, .8), weighted_cvar([1, 2, 3, 4, 10], [.2] * 5, .8))
print(round(math.exp(-0.025) * 5, 4), kupiec_pof(14, 750, .99))
```

**Pitfalls.** Backtests using revised data or end-of-day prices before they were published; ignoring transaction costs; comparing spark spreads in mixed units ($/MMBtu vs €/MWh); treating correlation as causation; presenting simulated P&L as performance.
**Exercises.** (1) Clean spark spread with P=90, gas 30/MWh_th, heat rate 1.9, carbon 80, EF 0.202: *Answer:* $90-57-1.9\times0.202\times80=2.30$/MWh. (2) Why does put–call parity hold for any σ? *Answer:* the portfolio long call/short put replicates a forward, which has no volatility exposure.

---

# Part VI — Engineering Specifications

## VI.1 Personas and Jobs-to-be-Done

| Persona | Context | Job to be done | What "done" looks like | QuFlow surfaces |
|---|---|---|---|---|
| **Wanjiru, distribution planning engineer (utility)** | 400 feeders, incomplete GIS, rooftop-PV applications rising | "When a 2 MW PV application arrives, screen it in minutes and know which constraint binds." | hosting-capacity number + binding criterion + reinforcement shortlist + assumptions, flagged *preliminary* | `grid.hosting_capacity`, `capacitor_screening`, REST `/v1/grid/powerflow` |
| **Tunde, mini-grid design lead** | 30 village sites, diesel displacement targets | "Choose PV/battery/diesel sizes per site that protect critical loads at lowest lifecycle cost." | sized design, LCOE, unserved energy, RE fraction, open islanding items | `grid.size_microgrid`, `islanding_assessment`, `scenarios.tornado` |
| **Aisha, fleet energy manager** | 80 e-vans, 1.5 MW depot connection | "Have every van ready by 06:00 without new grid capacity." | schedule within limit, readiness per vehicle, cost, peak | `ev.optimise_fleet_charging` |
| **Sipho, BESS asset manager** | 20 MWh merchant/peak-shaving battery | "Earn value without burning warranty throughput." | dispatch with degradation cost, cycles/day, warranty headroom | `storage.optimise_dispatch`, `degradation` |
| **Mohammed, production engineer** | 25 wells, separator & compression bottlenecks | "Allocate rates to maximise value while respecting facilities." | allocation, binding constraints, deferred oil | `oilgas.allocate_production` |
| **Lena, quant analyst (trading)** | PPA book, merchant renewables | "Quantify downside risk of the renewable book and test hedges honestly." | CVaR, VaR backtest, PPA shape/basis, simulated labels | `markets.*` |
| **Dr. Ochieng, quantum researcher** | university lab | "Find which energy sub-problems deserve a quantum experiment and publish fair results." | eligibility, qubits, benchmark with verdict incl. negative results | `quantum.*` |
| **Grace, utility executive** | investment committee | "Choose between plans with visible assumptions and risks." | scenario comparison, regret/CVaR, approvals with maker-checker | `scenarios`, `Recommendation`, `ApprovalWorkflow` |

## VI.2 Data Contracts (JSON)

All contracts carry `id`, `version`, `provenance` and units in field names or a `unit` field. Examples:

**Bus / branch / load (grid)**
```json
{"bus": {"id": "B12", "name": "Kitengela-11kV-07", "voltage_kv": 11.0, "bus_type": "pq", "vmin": 0.95, "vmax": 1.05,
         "coords": [36.95, -1.47], "provenance": {"kind": "estimated", "source": "GIS-2026-09", "confidence": 0.8}},
 "branch": {"id": "L12", "from_bus": "B11", "to_bus": "B12", "kind": "line", "length_km": 1.8, "r_ohm_per_km": 0.31,
            "x_ohm_per_km": 0.36, "c_nf_per_km": 9.5, "rating_mva": 7.5, "in_service": true, "switchable": false},
 "load": {"id": "LD12", "bus": "B12", "p_mw": 0.42, "q_mvar": 0.14, "critical": false, "customers": 310,
          "provenance": {"kind": "measured", "source": "AMI-agg", "model_version": null}}}
```

**Battery / vehicle (storage & EV)**
```json
{"battery": {"id": "BESS-1", "chemistry": "LFP", "capacity_mwh": 20, "max_charge_mw": 10, "max_discharge_mw": 10,
             "round_trip_efficiency": 0.88, "soc_min": 0.1, "soc_max": 0.9, "warranty_throughput_mwh": 72000,
             "state_of_health": {"value": 0.97, "kind": "estimated", "method": "EKF+capacity test"}},
 "vehicle": {"id": "VAN-017", "battery_kwh": 60, "max_charge_kw": 22, "connector": "CCS2", "v2g_capable": false,
             "arrival_slot": 2, "departure_slot": 16, "soc_arrival": 0.28, "soc_required": 0.85}}
```

**Well / pipeline / crude (oil & gas)**
```json
{"well": {"id": "W-07", "potential_bopd": 1200, "water_cut": 0.42, "gor_scf_bbl": 650, "lift": "ESP",
          "decline": {"qi": 1500, "di_per_month": 0.06, "b": 0.6, "kind": "estimated"}},
 "pipe": {"id": "P-3", "from": "GS-1", "to": "TERM", "length_km": 42, "diameter_m": 0.406, "roughness_m": 4.5e-5,
          "maop_bar": 92, "fluid": "crude"},
 "crude": {"id": "MURBAN-like", "cost": 82, "available_kbd": 120, "sulphur_wt": 0.8,
           "yields": {"lpg": 0.03, "gasoline": 0.33, "jet": 0.12, "diesel": 0.31, "fuel_oil": 0.18}}}
```

**Market instrument / observation (markets)**
```json
{"instrument": {"id": "DA-ZONE1-H", "market": "example_zone", "product": "day_ahead", "interval_minutes": 60,
                "tz": "Africa/Nairobi", "currency": "USD", "unit": "per_MWh"},
 "observation": {"instrument": "DA-ZONE1-H", "delivery_start": "2026-06-01T17:00:00Z", "value": 142.5,
                 "published": "2026-05-31T10:15:00Z", "kind": "observed", "revision": 0}}
```

## VI.3 REST API (v1) — request/response examples

```http
POST /v1/dispatch
Content-Type: application/json

{"periods": 3, "demand_mw": [80, 140, 70],
 "generators": [{"name": "geo", "capacity_mw": 100, "marginal_cost": 8},
                {"name": "gas", "capacity_mw": 80, "marginal_cost": 70, "emissions_t_per_mwh": 0.4}]}
```
```json
{"status": "optimal", "objective": 4800.0, "generation": {"geo": [80, 100, 70], "gas": [0, 40, 0]},
 "unserved": [0, 0, 0], "emissions_t": 16.0, "solver": "native",
 "cost_breakdown": {"generation": 4800.0, "unserved_energy_penalty": 0.0}, "audit": "3f9c…(sha256)"}
```

| Resource | Methods | Notes |
|---|---|---|
| `/v1/projects` | GET, POST | tenancy-scoped |
| `/v1/networks` `/v1/networks/{id}/validate` | GET, POST | returns hard errors vs warnings |
| `/v1/studies/powerflow` `/v1/studies/opf` `/v1/studies/hosting-capacity` `/v1/studies/n-1` | POST (async) | returns job id |
| `/v1/microgrids/size` `/v1/storage/dispatch` `/v1/ev/fleet-charging` | POST (async) | |
| `/v1/oilgas/production-allocation` `/v1/oilgas/pipeline/flow` `/v1/oilgas/refinery/slate` | POST (async) | |
| `/v1/markets/forecast` `/v1/markets/backtest` `/v1/markets/portfolio/cvar` | POST (async) | backtests labelled simulated |
| `/v1/quantum/eligibility` `/v1/quantum/benchmark` | POST | verdict vocabulary enforced |
| `/v1/jobs/{id}` | GET | status words of §4.3 |
| `/v1/recommendations/{id}/approve` | POST | maker-checker; requires validation flag |
| `/v1/audit` | GET | hash-chain verification endpoint |

Versioning: URI major version; additive changes only within a version; deprecations announced one minor release ahead. Idempotency keys on POST.

## VI.4 CLI Specification

```text
quflow-energy info
quflow-energy dispatch     <request.json | ->        # POST /v1/dispatch equivalent
quflow-energy powerflow    <request.json | ->        # POST /v1/grid/powerflow equivalent
quflow-energy qubo         <request.json | ->        # knapsack QUBO benchmark
quflow-energy feeder-demo  [--sections N]            # synthetic feeder power flow + hosting capacity
# planned: project init | data import/validate | study run | report export
```

## VI.5 Database Design (PostgreSQL + PostGIS + time series)

```sql
CREATE TABLE tenant (id uuid PRIMARY KEY, name text NOT NULL);
CREATE TABLE project (id uuid PRIMARY KEY, tenant_id uuid REFERENCES tenant, name text, created_at timestamptz DEFAULT now());
CREATE TABLE dataset (id uuid PRIMARY KEY, project_id uuid REFERENCES project, kind text CHECK (kind IN
  ('measured','estimated','forecast','simulated','synthetic')), source text, sha256 char(64) NOT NULL,
  uri text NOT NULL, unit text, created_at timestamptz DEFAULT now());
CREATE TABLE model_version (id uuid PRIMARY KEY, project_id uuid REFERENCES project, kind text, schema_version text,
  sha256 char(64) NOT NULL, parent_id uuid REFERENCES model_version, created_at timestamptz DEFAULT now());
CREATE TABLE network_bus (model_id uuid REFERENCES model_version, bus_id text, voltage_kv numeric, bus_type text,
  geom geometry(Point, 4326), PRIMARY KEY (model_id, bus_id));
CREATE TABLE job (id uuid PRIMARY KEY, project_id uuid REFERENCES project, kind text, model_id uuid REFERENCES model_version,
  input_sha256 char(64), solver text, solver_version text, status text CHECK (status IN ('submitted','validated','compiled',
  'queued','running','optimal','feasible','infeasible','unbounded','time_limit','error')), mip_gap numeric,
  objective numeric, started_at timestamptz, finished_at timestamptz);
CREATE TABLE recommendation (id uuid PRIMARY KEY, job_id uuid REFERENCES job, title text, payload jsonb,
  evidence_kind text, prepared_by text, approved_by text, approved_at timestamptz,
  CHECK (approved_by IS NULL OR approved_by <> prepared_by));
CREATE TABLE audit_entry (seq bigserial PRIMARY KEY, tenant_id uuid, event text, payload jsonb,
  prev_sha256 char(64) NOT NULL, sha256 char(64) NOT NULL UNIQUE, ts timestamptz DEFAULT now());
CREATE TABLE timeseries_point (dataset_id uuid REFERENCES dataset, t timestamptz, value double precision,
  published timestamptz, quality smallint, PRIMARY KEY (dataset_id, t, published));
```

The `CHECK` on `recommendation` encodes maker-checker in the database itself; `timeseries_point.published` enables look-ahead-safe queries (`WHERE published <= :decision_time`).

## VI.6 Job Execution Architecture

1. API validates schema and permissions → writes `job(status='submitted')` + audit entry.
2. Validator checks units, topology, provenance → `validated` (or rejects with a report).
3. Compiler builds the canonical model (§3.1) → `compiled`; hashes the matrices.
4. Scheduler queues on the right worker pool (CPU solver, HPC, simulator adapter, quantum broker) → `queued` / `running`.
5. Worker solves → terminal status + gap + solver version.
6. Physics validator re-evaluates (AC power flow, SoC recursion, mass balance, hydraulic check) → `validated_against_physics` flag.
7. Recommendation created; approval workflow; everything appended to the ledger.

Time limits, retries (idempotent), and provider outages degrade gracefully: a quantum provider outage never blocks the classical result.

## VI.7 External Integration Contracts

| Integration | Direction | Interface | Default mode | Validation |
|---|---|---|---|---|
| SCADA/EMS/ADMS/historians | inbound | OPC UA, IEC 60870-5-104, CIM exports, historian APIs | **read-only** | timestamp/units/quality flags |
| GIS | inbound | GeoJSON, GeoPackage, CIM | read-only | geometry vs electrical topology separation |
| pandapower / OpenDSS / PowerModels | bidirectional (study files) | Python APIs / DSS scripts / JSON | offline studies | cross-check vs native reference |
| PowerFactory / PSS/E | bidirectional (study files) | vendor APIs/files (licensed) | offline studies | dynamic studies stay in vendor tool |
| PyBaMM | outbound calls | Python API | offline | parameter provenance |
| CPMS (OCPP 1.6/2.0.1, OCPI) | bidirectional | WebSocket/REST | recommendations only until authorised | per-vendor profile tests |
| Reservoir/process simulators | bidirectional | files/APIs (licensed) | offline | engineering sign-off |
| Market data vendors | inbound | REST/files | licensed use only | revision/publication tracking |
| Quantum providers | outbound jobs | provider SDKs | research projects only | benchmark protocol (§7.5) |

## VI.8 Test Strategy and Performance Acceptance

| Layer | Tests | Pass criteria |
|---|---|---|
| Units & provenance | conversions, cross-dimension refusal, weakest-kind propagation | exact |
| Solvers | brute-force MILP, randomised LP vs HiGHS, infeasible/unbounded detection, elastic diagnosis | status & objective equal (1e-6 rel) |
| Power flow | analytic 2-bus, conservation, Newton vs Gauss–Seidel, sweep vs Newton, DC = PTDF·P, LODF vs re-solve | 1e-8 pu / 1e-6 MW |
| Storage/EV | SoC recursion, terminal SoC, analytic arbitrage, bill = objective, readiness, site limit | exact to 1e-6 |
| Oil & gas | Arps fit recovers truth (noise-free), p/z OGIP, mass balance in slate, hydraulics vs hand calc | 1e-6 rel |
| Markets | DST interval counts, no look-ahead, CVaR LP = direct CVaR, put–call parity | exact / 1e-9 |
| Quantum | QUBO = Ising energies, exhaustive ground state = MILP optimum, verdict vocabulary | exact |
| Labs | all 1,000 executed per release | zero failures |
| Course | all code blocks executed | zero failures |
| Scale (planned, HiGHS) | 10k-bus DC-OPF, 1k-vehicle charging, 100-unit 48 h UC | target runtimes set per workload; reported, not promised |

## VI.9 Benchmark Datasets

Teaching datasets in this release are **synthetic** and labelled so. Planned public validation sets: IEEE/PGLib transmission cases and IEEE distribution test feeders (via validated engines), public renewable profiles, public battery ageing datasets, public reservoir benchmark models (e.g. SPE comparative solution projects through OPM/MRST), and market data where licences permit. Synthetic benchmarks are never presented as customer performance.

## VI.10 Per-SDK Roadmap Deliverables

| SDK | Next deliverables | Acceptance |
|---|---|---|
| Foundation | HiGHS default in CI; Gurobi/CPLEX adapters; async job runner; model registry persistence; FastAPI service hardening | adapters pass solver test-suite; API contract tests |
| Grid & Microgrid | pandapower and OpenDSS adapters; time-series hosting capacity; CIM import; AC-OPF via PowerModels; GIS layer | adapter results = native reference on shared cases; unbalanced studies only via OpenDSS |
| Storage & EV | PyBaMM parameter bridge; OCPP 2.0.1 smart-charging profile export (recommendation mode); multi-site aggregation; stochastic arrival scenarios | profile conformance tests per vendor; readiness under uncertainty reported as probability |
| Oil & Gas | LAS/WITSML/RESQML readers; OPM Flow orchestration; production-to-pipeline-to-refinery linked workflow; artificial-lift models | reproducible cross-domain scenario with provenance |
| Markets | instrument registry; vendor data adapters; paper trading; settlement reconciliation; ensemble forecasts | leakage tests; reconciliation exactness; simulated labels everywhere |
| Quantum research | provider connectors (Qiskit, Ocean, Braket); embedding/qubit resource estimator; experiment registry | equal-budget benchmark reports incl. negative results |

---
# Appendices

## A. Notation

| Symbol | Meaning |
|---|---|
| $S_b, V_b, Z_b$ | base power, voltage, impedance |
| $Y=G+jB$ | bus admittance matrix |
| $P_i,Q_i,V_i,\theta_i$ | bus active/reactive injection, voltage magnitude, angle |
| $f_l, F_l$ | branch flow, rating |
| $H$, LODF | PTDF matrix, line outage distribution factors |
| $E_t, c_t, d_t, \eta$ | stored energy, charge, discharge, one-way efficiency |
| $u,v,w$ | commitment, start-up, shut-down binaries |
| $\lambda$ | system incremental cost / Lagrange multiplier |
| $P_g$ (exploration) | geological chance of success |
| $q_i, D_i, b$ | Arps initial rate, decline, exponent |
| $K$ | Weymouth resistance, $p_1^2-p_2^2=KQ^2$ |
| $\alpha$ | VaR/CVaR confidence level |
| $Q$, $J$, $h$ | QUBO matrix; Ising couplings and fields |

## B. Unit Conversions Used

1 MWh = 3.6 GJ · 1 MMBtu = 0.29307 MWh · 1 bbl = 0.158987 m³ = 42 US gal · 1 bar = 100 kPa = 14.5038 psi · 1 MW = 1,000 kW · HHV of H₂ = 39.4 kWh/kg, LHV = 33.3 kWh/kg.

## C. Acceptance-Criteria Matrix (verification evidence in this release)

| Claim | Evidence |
|---|---|
| Native solver correct | randomised cross-validation vs HiGHS; brute-force MILP tests; infeasible/unbounded detection tests |
| Power flow correct | two-bus analytic losses; conservation; Newton = Gauss–Seidel; sweep = Newton (labs 151–160) |
| Contingency factors correct | LODF predictions = DC re-solves (labs 31–40) |
| Storage physics respected | SoC recursion asserted; terminal SoC; analytic arbitrage toy; bills = LP objectives |
| QUBO construction correct | Ising = QUBO energies; exhaustive ground state = MILP optimum (labs 381–390, 441–450, 531–540, 941–950) |
| No look-ahead | backtester signal receives strictly past data (test + labs 951–970) |
| Safety boundary | forbidden actions raise; maker-checker enforced; execution stubs raise |

## D. Glossary

**AC/DC power flow** — non-linear vs linearised steady-state network equations. **CVaR** — expected loss beyond VaR. **EMV** — risk-weighted expected value. **EUR** — estimated ultimate recovery. **Hosting capacity** — max DER connectable under *stated* criteria. **LMP** — marginal cost of serving one more MWh at a bus. **LODF/PTDF** — linear sensitivities of flows to outages/injections. **OGIP/STOIIP** — gas/oil initially in place (estimates). **QAOA** — Quantum Approximate Optimization Algorithm (emulated here). **QUBO** — Quadratic Unconstrained Binary Optimisation. **SoC/SoH** — state of charge/health (estimates). **VoLL** — value of lost load. **WSPT** — weighted shortest processing time.

## E. Complete Lab Index (all 1,000 executed labs)

| Lab | Title | Domain |
|---|---|---|
| 1 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 60 MW) | E.1 |
| 2 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 80 MW) | E.1 |
| 3 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 100 MW) | E.1 |
| 4 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 120 MW) | E.1 |
| 5 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 90 MW) | E.1 |
| 6 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 140 MW) | E.1 |
| 7 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 110 MW) | E.1 |
| 8 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 70 MW) | E.1 |
| 9 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 130 MW) | E.1 |
| 10 | AC Power Flow From Scratch: Ybus Assembly & Newton–Raphson (load 75 MW) | E.1 |
| 11 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.05) | E.1 |
| 12 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.1) | E.1 |
| 13 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.15) | E.1 |
| 14 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.2) | E.1 |
| 15 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.3) | E.1 |
| 16 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.4) | E.1 |
| 17 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.5) | E.1 |
| 18 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 0.7) | E.1 |
| 19 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 1.0) | E.1 |
| 20 | DC Power Flow From Scratch and Quantifying Its Error vs AC (R/X = 1.5) | E.1 |
| 21 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 120 MW) | E.1 |
| 22 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 120 MW) | E.1 |
| 23 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 120 MW) | E.1 |
| 24 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 130 MW) | E.1 |
| 25 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 90 MW) | E.1 |
| 26 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 140 MW) | E.1 |
| 27 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 100 MW) | E.1 |
| 28 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 170 MW) | E.1 |
| 29 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 110 MW) | E.1 |
| 30 | DC Optimal Power Flow with Congestion and Locational Marginal Prices (limit 125 MW) | E.1 |
| 31 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x0.6) | E.1 |
| 32 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x0.8) | E.1 |
| 33 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.0) | E.1 |
| 34 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.1) | E.1 |
| 35 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.2) | E.1 |
| 36 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.3) | E.1 |
| 37 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.4) | E.1 |
| 38 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.5) | E.1 |
| 39 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x1.7) | E.1 |
| 40 | N-1 Contingency Screening with Line Outage Distribution Factors (loading x2.0) | E.1 |
| 41 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=300 MW) | E.1 |
| 42 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=300 MW) | E.1 |
| 43 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=300 MW) | E.1 |
| 44 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=450 MW) | E.1 |
| 45 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=450 MW) | E.1 |
| 46 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=550 MW) | E.1 |
| 47 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=600 MW) | E.1 |
| 48 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=200 MW) | E.1 |
| 49 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=380 MW) | E.1 |
| 50 | Economic Dispatch with Quadratic Costs: Lambda Iteration vs Piecewise-Linear LP (D=500 MW) | E.1 |
| 51 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 40 MW) | E.2 |
| 52 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 60 MW) | E.2 |
| 53 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 40 MW) | E.2 |
| 54 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 30 MW) | E.2 |
| 55 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 50 MW) | E.2 |
| 56 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 20 MW) | E.2 |
| 57 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 70 MW) | E.2 |
| 58 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 45 MW) | E.2 |
| 59 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 55 MW) | E.2 |
| 60 | Allocating Renewable Output Across Grid, Electrolyser and Industry (export cap 35 MW) | E.2 |
| 61 | Value of Storage in Reducing Renewable Curtailment (20 MWh battery) | E.2 |
| 62 | Value of Storage in Reducing Renewable Curtailment (40 MWh battery) | E.2 |
| 63 | Value of Storage in Reducing Renewable Curtailment (40 MWh battery) | E.2 |
| 64 | Value of Storage in Reducing Renewable Curtailment (80 MWh battery) | E.2 |
| 65 | Value of Storage in Reducing Renewable Curtailment (80 MWh battery) | E.2 |
| 66 | Value of Storage in Reducing Renewable Curtailment (120 MWh battery) | E.2 |
| 67 | Value of Storage in Reducing Renewable Curtailment (60 MWh battery) | E.2 |
| 68 | Value of Storage in Reducing Renewable Curtailment (60 MWh battery) | E.2 |
| 69 | Value of Storage in Reducing Renewable Curtailment (100 MWh battery) | E.2 |
| 70 | Value of Storage in Reducing Renewable Curtailment (200 MWh battery) | E.2 |
| 71 | Capacity Factor From First Principles: Weibull Wind (k=1.5, c=6 m/s) | E.2 |
| 72 | Capacity Factor From First Principles: Weibull Wind (k=2.0, c=6 m/s) | E.2 |
| 73 | Capacity Factor From First Principles: Weibull Wind (k=2.0, c=7 m/s) | E.2 |
| 74 | Capacity Factor From First Principles: Weibull Wind (k=2.0, c=8 m/s) | E.2 |
| 75 | Capacity Factor From First Principles: Weibull Wind (k=2.2, c=9 m/s) | E.2 |
| 76 | Capacity Factor From First Principles: Weibull Wind (k=2.5, c=8 m/s) | E.2 |
| 77 | Capacity Factor From First Principles: Weibull Wind (k=1.8, c=10 m/s) | E.2 |
| 78 | Capacity Factor From First Principles: Weibull Wind (k=3.0, c=7 m/s) | E.2 |
| 79 | Capacity Factor From First Principles: Weibull Wind (k=2.0, c=5 m/s) | E.2 |
| 80 | Capacity Factor From First Principles: Weibull Wind (k=2.4, c=11 m/s) | E.2 |
| 81 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.3 RE share) | E.2 |
| 82 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.5 RE share) | E.2 |
| 83 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.7 RE share) | E.2 |
| 84 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.8 RE share) | E.2 |
| 85 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.5 RE share) | E.2 |
| 86 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.5 RE share) | E.2 |
| 87 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.7 RE share) | E.2 |
| 88 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.6 RE share) | E.2 |
| 89 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.4 RE share) | E.2 |
| 90 | Solar–Wind Portfolio Sizing to Match a Load Shape (target 0.9 RE share) | E.2 |
| 91 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (5 points) | E.2 |
| 92 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (6 points) | E.2 |
| 93 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (6 points) | E.2 |
| 94 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (7 points) | E.2 |
| 95 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (5 points) | E.2 |
| 96 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (8 points) | E.2 |
| 97 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (6 points) | E.2 |
| 98 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (5 points) | E.2 |
| 99 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (7 points) | E.2 |
| 100 | Cost vs Renewable Utilisation Trade-off by the ε-Constraint Method (6 points) | E.2 |
| 101 | Forecast Baselines and Error Metrics From Scratch (noise σ=2 MW) | E.3 |
| 102 | Forecast Baselines and Error Metrics From Scratch (noise σ=5 MW) | E.3 |
| 103 | Forecast Baselines and Error Metrics From Scratch (noise σ=3 MW) | E.3 |
| 104 | Forecast Baselines and Error Metrics From Scratch (noise σ=1 MW) | E.3 |
| 105 | Forecast Baselines and Error Metrics From Scratch (noise σ=6 MW) | E.3 |
| 106 | Forecast Baselines and Error Metrics From Scratch (noise σ=4 MW) | E.3 |
| 107 | Forecast Baselines and Error Metrics From Scratch (noise σ=2 MW) | E.3 |
| 108 | Forecast Baselines and Error Metrics From Scratch (noise σ=8 MW) | E.3 |
| 109 | Forecast Baselines and Error Metrics From Scratch (noise σ=3 MW) | E.3 |
| 110 | Forecast Baselines and Error Metrics From Scratch (noise σ=2 MW) | E.3 |
| 111 | Ridge Regression Load Model via the Normal Equations (λ=0.01) | E.3 |
| 112 | Ridge Regression Load Model via the Normal Equations (λ=0.1) | E.3 |
| 113 | Ridge Regression Load Model via the Normal Equations (λ=1.0) | E.3 |
| 114 | Ridge Regression Load Model via the Normal Equations (λ=10.0) | E.3 |
| 115 | Ridge Regression Load Model via the Normal Equations (λ=0.5) | E.3 |
| 116 | Ridge Regression Load Model via the Normal Equations (λ=5.0) | E.3 |
| 117 | Ridge Regression Load Model via the Normal Equations (λ=0.05) | E.3 |
| 118 | Ridge Regression Load Model via the Normal Equations (λ=2.0) | E.3 |
| 119 | Ridge Regression Load Model via the Normal Equations (λ=20.0) | E.3 |
| 120 | Ridge Regression Load Model via the Normal Equations (λ=100.0) | E.3 |
| 121 | Rolling-Origin Evaluation and Skill Score (window 48 h) | E.3 |
| 122 | Rolling-Origin Evaluation and Skill Score (window 72 h) | E.3 |
| 123 | Rolling-Origin Evaluation and Skill Score (window 96 h) | E.3 |
| 124 | Rolling-Origin Evaluation and Skill Score (window 168 h) | E.3 |
| 125 | Rolling-Origin Evaluation and Skill Score (window 24 h) | E.3 |
| 126 | Rolling-Origin Evaluation and Skill Score (window 72 h) | E.3 |
| 127 | Rolling-Origin Evaluation and Skill Score (window 48 h) | E.3 |
| 128 | Rolling-Origin Evaluation and Skill Score (window 120 h) | E.3 |
| 129 | Rolling-Origin Evaluation and Skill Score (window 144 h) | E.3 |
| 130 | Rolling-Origin Evaluation and Skill Score (window 96 h) | E.3 |
| 131 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.5 interval) | E.3 |
| 132 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.8 interval) | E.3 |
| 133 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.9 interval) | E.3 |
| 134 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.95 interval) | E.3 |
| 135 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.8 interval) | E.3 |
| 136 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.9 interval) | E.3 |
| 137 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.9 interval) | E.3 |
| 138 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.9 interval) | E.3 |
| 139 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.8 interval) | E.3 |
| 140 | Probabilistic Forecasts: Quantiles, Pinball Loss and Coverage (0.95 interval) | E.3 |
| 141 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=1 MW) | E.3 |
| 142 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=3 MW) | E.3 |
| 143 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=5 MW) | E.3 |
| 144 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=8 MW) | E.3 |
| 145 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=10 MW) | E.3 |
| 146 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=12 MW) | E.3 |
| 147 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=15 MW) | E.3 |
| 148 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=20 MW) | E.3 |
| 149 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=25 MW) | E.3 |
| 150 | Value of Forecast Accuracy: Dispatch Cost Under Forecast Error (σ=30 MW) | E.3 |
| 151 | Backward/Forward Sweep Power Flow for a Radial Feeder (4 sections, 0.3 MW each) | E.4 |
| 152 | Backward/Forward Sweep Power Flow for a Radial Feeder (6 sections, 0.3 MW each) | E.4 |
| 153 | Backward/Forward Sweep Power Flow for a Radial Feeder (8 sections, 0.3 MW each) | E.4 |
| 154 | Backward/Forward Sweep Power Flow for a Radial Feeder (10 sections, 0.25 MW each) | E.4 |
| 155 | Backward/Forward Sweep Power Flow for a Radial Feeder (12 sections, 0.2 MW each) | E.4 |
| 156 | Backward/Forward Sweep Power Flow for a Radial Feeder (8 sections, 0.4 MW each) | E.4 |
| 157 | Backward/Forward Sweep Power Flow for a Radial Feeder (6 sections, 0.5 MW each) | E.4 |
| 158 | Backward/Forward Sweep Power Flow for a Radial Feeder (5 sections, 0.6 MW each) | E.4 |
| 159 | Backward/Forward Sweep Power Flow for a Radial Feeder (15 sections, 0.12 MW each) | E.4 |
| 160 | Backward/Forward Sweep Power Flow for a Radial Feeder (20 sections, 0.08 MW each) | E.4 |
| 161 | Loss Reduction by Shunt Capacitor Screening (6-section feeder, pf 0.95) | E.4 |
| 162 | Loss Reduction by Shunt Capacitor Screening (8-section feeder, pf 0.95) | E.4 |
| 163 | Loss Reduction by Shunt Capacitor Screening (8-section feeder, pf 0.9) | E.4 |
| 164 | Loss Reduction by Shunt Capacitor Screening (8-section feeder, pf 0.85) | E.4 |
| 165 | Loss Reduction by Shunt Capacitor Screening (10-section feeder, pf 0.9) | E.4 |
| 166 | Loss Reduction by Shunt Capacitor Screening (12-section feeder, pf 0.88) | E.4 |
| 167 | Loss Reduction by Shunt Capacitor Screening (6-section feeder, pf 0.8) | E.4 |
| 168 | Loss Reduction by Shunt Capacitor Screening (10-section feeder, pf 0.95) | E.4 |
| 169 | Loss Reduction by Shunt Capacitor Screening (14-section feeder, pf 0.92) | E.4 |
| 170 | Loss Reduction by Shunt Capacitor Screening (8-section feeder, pf 0.8) | E.4 |
| 171 | Hosting Capacity With Explicit Criteria at Bus B8 (pf 1.0) | E.4 |
| 172 | Hosting Capacity With Explicit Criteria at Bus B8 (pf 0.95) | E.4 |
| 173 | Hosting Capacity With Explicit Criteria at Bus B8 (pf 0.9) | E.4 |
| 174 | Hosting Capacity With Explicit Criteria at Bus B4 (pf 1.0) | E.4 |
| 175 | Hosting Capacity With Explicit Criteria at Bus B4 (pf 0.95) | E.4 |
| 176 | Hosting Capacity With Explicit Criteria at Bus B2 (pf 1.0) | E.4 |
| 177 | Hosting Capacity With Explicit Criteria at Bus B6 (pf 0.98) | E.4 |
| 178 | Hosting Capacity With Explicit Criteria at Bus B8 (pf 1.0) | E.4 |
| 179 | Hosting Capacity With Explicit Criteria at Bus B8 (pf 0.95) | E.4 |
| 180 | Hosting Capacity With Explicit Criteria at Bus B6 (pf 0.9) | E.4 |
| 181 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (4 buses) | E.4 |
| 182 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (5 buses) | E.4 |
| 183 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (6 buses) | E.4 |
| 184 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (7 buses) | E.4 |
| 185 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (8 buses) | E.4 |
| 186 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (6 buses) | E.4 |
| 187 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (8 buses) | E.4 |
| 188 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (10 buses) | E.4 |
| 189 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (9 buses) | E.4 |
| 190 | Minimum-Loss Radial Reconfiguration by Exhaustive Enumeration (12 buses) | E.4 |
| 191 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (18/8 MW) | E.4 |
| 192 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (18/8 MW) | E.4 |
| 193 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (25/10 MW) | E.4 |
| 194 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (12/15 MW) | E.4 |
| 195 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (28/6 MW) | E.4 |
| 196 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (10/10 MW) | E.4 |
| 197 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (19/19 MW) | E.4 |
| 198 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (30/5 MW) | E.4 |
| 199 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (15/20 MW) | E.4 |
| 200 | Load Transfer Between Two Feeders to Balance Transformer Utilisation (22/12 MW) | E.4 |
| 201 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.9) | E.5 |
| 202 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.9) | E.5 |
| 203 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.85) | E.5 |
| 204 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.92) | E.5 |
| 205 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.8) | E.5 |
| 206 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.72) | E.5 |
| 207 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.95) | E.5 |
| 208 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.88) | E.5 |
| 209 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.9) | E.5 |
| 210 | Battery as a Bounded Energy Reservoir: Simulation From Scratch (RTE 0.93) | E.5 |
| 211 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (1 MWh / 0.25 MW) | E.5 |
| 212 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (2 MWh / 0.5 MW) | E.5 |
| 213 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (2 MWh / 1 MW) | E.5 |
| 214 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (4 MWh / 1 MW) | E.5 |
| 215 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (4 MWh / 2 MW) | E.5 |
| 216 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (8 MWh / 2 MW) | E.5 |
| 217 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (1 MWh / 1 MW) | E.5 |
| 218 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (6 MWh / 1 MW) | E.5 |
| 219 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (10 MWh / 5 MW) | E.5 |
| 220 | Price Arbitrage LP From Scratch vs the SDK Dispatcher (3 MWh / 0.5 MW) | E.5 |
| 221 | Peak Shaving Against a Demand Charge of 0 per MW | E.5 |
| 222 | Peak Shaving Against a Demand Charge of 500 per MW | E.5 |
| 223 | Peak Shaving Against a Demand Charge of 2000 per MW | E.5 |
| 224 | Peak Shaving Against a Demand Charge of 5000 per MW | E.5 |
| 225 | Peak Shaving Against a Demand Charge of 2000 per MW | E.5 |
| 226 | Peak Shaving Against a Demand Charge of 2000 per MW | E.5 |
| 227 | Peak Shaving Against a Demand Charge of 8000 per MW | E.5 |
| 228 | Peak Shaving Against a Demand Charge of 10000 per MW | E.5 |
| 229 | Peak Shaving Against a Demand Charge of 3000 per MW | E.5 |
| 230 | Peak Shaving Against a Demand Charge of 1000 per MW | E.5 |
| 231 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (0 per MWh) | E.5 |
| 232 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (5 per MWh) | E.5 |
| 233 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (10 per MWh) | E.5 |
| 234 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (15 per MWh) | E.5 |
| 235 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (20 per MWh) | E.5 |
| 236 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (30 per MWh) | E.5 |
| 237 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (40 per MWh) | E.5 |
| 238 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (60 per MWh) | E.5 |
| 239 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (80 per MWh) | E.5 |
| 240 | Degradation-Aware Dispatch: Rainflow Counting and Throughput Cost (120 per MWh) | E.5 |
| 241 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-5 /MWh) | E.5 |
| 242 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-10 /MWh) | E.5 |
| 243 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-20 /MWh) | E.5 |
| 244 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-30 /MWh) | E.5 |
| 245 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-50 /MWh) | E.5 |
| 246 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-80 /MWh) | E.5 |
| 247 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-100 /MWh) | E.5 |
| 248 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-150 /MWh) | E.5 |
| 249 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-200 /MWh) | E.5 |
| 250 | Negative Prices and Simultaneous Charge/Discharge: When the LP Needs a Binary (-400 /MWh) | E.5 |
| 251 | Uncontrolled vs Coordinated Depot Charging (6 vans, 80 kW site) | E.6 |
| 252 | Uncontrolled vs Coordinated Depot Charging (8 vans, 80 kW site) | E.6 |
| 253 | Uncontrolled vs Coordinated Depot Charging (8 vans, 100 kW site) | E.6 |
| 254 | Uncontrolled vs Coordinated Depot Charging (10 vans, 110 kW site) | E.6 |
| 255 | Uncontrolled vs Coordinated Depot Charging (10 vans, 90 kW site) | E.6 |
| 256 | Uncontrolled vs Coordinated Depot Charging (12 vans, 100 kW site) | E.6 |
| 257 | Uncontrolled vs Coordinated Depot Charging (6 vans, 60 kW site) | E.6 |
| 258 | Uncontrolled vs Coordinated Depot Charging (14 vans, 130 kW site) | E.6 |
| 259 | Uncontrolled vs Coordinated Depot Charging (9 vans, 95 kW site) | E.6 |
| 260 | Uncontrolled vs Coordinated Depot Charging (12 vans, 150 kW site) | E.6 |
| 261 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 0.1 per kW) | E.6 |
| 262 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 0.5 per kW) | E.6 |
| 263 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 1 per kW) | E.6 |
| 264 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 2 per kW) | E.6 |
| 265 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 5 per kW) | E.6 |
| 266 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 0.2 per kW) | E.6 |
| 267 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 1 per kW) | E.6 |
| 268 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 3 per kW) | E.6 |
| 269 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 8 per kW) | E.6 |
| 270 | Time-of-Use Shifting and Demand Charges in Fleet Charging (DC 0.05 per kW) | E.6 |
| 271 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.9) | E.6 |
| 272 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.8) | E.6 |
| 273 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.7) | E.6 |
| 274 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.6) | E.6 |
| 275 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.8) | E.6 |
| 276 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.8) | E.6 |
| 277 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.5) | E.6 |
| 278 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.85) | E.6 |
| 279 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.75) | E.6 |
| 280 | Charging-Curve Taper and Readiness: Why Nameplate kW Lies Near Full (taper from 0.65) | E.6 |
| 281 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.0 per kWh) | E.6 |
| 282 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.02 per kWh) | E.6 |
| 283 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.05 per kWh) | E.6 |
| 284 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.1 per kWh) | E.6 |
| 285 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.15 per kWh) | E.6 |
| 286 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.05 per kWh) | E.6 |
| 287 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.02 per kWh) | E.6 |
| 288 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.08 per kWh) | E.6 |
| 289 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.2 per kWh) | E.6 |
| 290 | Vehicle-to-Grid With Mobility Reserve and Degradation Cost (0.5 per kWh) | E.6 |
| 291 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=2/h) | E.6 |
| 292 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=4/h) | E.6 |
| 293 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=6/h) | E.6 |
| 294 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=8/h) | E.6 |
| 295 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=10/h) | E.6 |
| 296 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=12/h) | E.6 |
| 297 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=3/h) | E.6 |
| 298 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=15/h) | E.6 |
| 299 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=5/h) | E.6 |
| 300 | Public Charging Site Sizing With Erlang-C and Grid-Aware Station Location (λ=20/h) | E.6 |
| 301 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 302 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 303 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 304 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 305 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 306 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 307 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 308 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 309 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 310 | Microgrid Economics From Scratch: CRF, Annualised Cost and LCOE for a Fixed Design | E.7 |
| 311 | Optimal Grid-Connected Microgrid Sizing (import price 100) | E.7 |
| 312 | Optimal Grid-Connected Microgrid Sizing (import price 150) | E.7 |
| 313 | Optimal Grid-Connected Microgrid Sizing (import price 100) | E.7 |
| 314 | Optimal Grid-Connected Microgrid Sizing (import price 200) | E.7 |
| 315 | Optimal Grid-Connected Microgrid Sizing (import price 120) | E.7 |
| 316 | Optimal Grid-Connected Microgrid Sizing (import price 180) | E.7 |
| 317 | Optimal Grid-Connected Microgrid Sizing (import price 90) | E.7 |
| 318 | Optimal Grid-Connected Microgrid Sizing (import price 250) | E.7 |
| 319 | Optimal Grid-Connected Microgrid Sizing (import price 130) | E.7 |
| 320 | Optimal Grid-Connected Microgrid Sizing (import price 160) | E.7 |
| 321 | Islanded Microgrid With Critical Load Protection (critical share 0.2) | E.7 |
| 322 | Islanded Microgrid With Critical Load Protection (critical share 0.4) | E.7 |
| 323 | Islanded Microgrid With Critical Load Protection (critical share 0.6) | E.7 |
| 324 | Islanded Microgrid With Critical Load Protection (critical share 0.3) | E.7 |
| 325 | Islanded Microgrid With Critical Load Protection (critical share 0.3) | E.7 |
| 326 | Islanded Microgrid With Critical Load Protection (critical share 0.3) | E.7 |
| 327 | Islanded Microgrid With Critical Load Protection (critical share 0.5) | E.7 |
| 328 | Islanded Microgrid With Critical Load Protection (critical share 0.8) | E.7 |
| 329 | Islanded Microgrid With Critical Load Protection (critical share 0.4) | E.7 |
| 330 | Islanded Microgrid With Critical Load Protection (critical share 0.25) | E.7 |
| 331 | Cost vs Renewable-Fraction Frontier for an Island Grid (5 targets) | E.7 |
| 332 | Cost vs Renewable-Fraction Frontier for an Island Grid (5 targets) | E.7 |
| 333 | Cost vs Renewable-Fraction Frontier for an Island Grid (6 targets) | E.7 |
| 334 | Cost vs Renewable-Fraction Frontier for an Island Grid (5 targets) | E.7 |
| 335 | Cost vs Renewable-Fraction Frontier for an Island Grid (5 targets) | E.7 |
| 336 | Cost vs Renewable-Fraction Frontier for an Island Grid (6 targets) | E.7 |
| 337 | Cost vs Renewable-Fraction Frontier for an Island Grid (4 targets) | E.7 |
| 338 | Cost vs Renewable-Fraction Frontier for an Island Grid (4 targets) | E.7 |
| 339 | Cost vs Renewable-Fraction Frontier for an Island Grid (6 targets) | E.7 |
| 340 | Cost vs Renewable-Fraction Frontier for an Island Grid (5 targets) | E.7 |
| 341 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.2) | E.7 |
| 342 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.3) | E.7 |
| 343 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.2) | E.7 |
| 344 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.2) | E.7 |
| 345 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.2) | E.7 |
| 346 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.25) | E.7 |
| 347 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.1) | E.7 |
| 348 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.2) | E.7 |
| 349 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.3) | E.7 |
| 350 | Tornado Sensitivity of Microgrid Cost to Uncertain Inputs (±0.15) | E.7 |
| 351 | Merit Order and System Marginal Price From Scratch (demand 100 MW) | E.8 |
| 352 | Merit Order and System Marginal Price From Scratch (demand 200 MW) | E.8 |
| 353 | Merit Order and System Marginal Price From Scratch (demand 270 MW) | E.8 |
| 354 | Merit Order and System Marginal Price From Scratch (demand 300 MW) | E.8 |
| 355 | Merit Order and System Marginal Price From Scratch (demand 400 MW) | E.8 |
| 356 | Merit Order and System Marginal Price From Scratch (demand 450 MW) | E.8 |
| 357 | Merit Order and System Marginal Price From Scratch (demand 550 MW) | E.8 |
| 358 | Merit Order and System Marginal Price From Scratch (demand 600 MW) | E.8 |
| 359 | Merit Order and System Marginal Price From Scratch (demand 630 MW) | E.8 |
| 360 | Merit Order and System Marginal Price From Scratch (demand 700 MW) | E.8 |
| 361 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 1.0× baseline) | E.8 |
| 362 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.9× baseline) | E.8 |
| 363 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.8× baseline) | E.8 |
| 364 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.7× baseline) | E.8 |
| 365 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.6× baseline) | E.8 |
| 366 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.85× baseline) | E.8 |
| 367 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.75× baseline) | E.8 |
| 368 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.9× baseline) | E.8 |
| 369 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.8× baseline) | E.8 |
| 370 | Multi-Period Dispatch With Ramp Limits and an Emissions Cap (cap 0.65× baseline) | E.8 |
| 371 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (4 h) | E.8 |
| 372 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (4 h) | E.8 |
| 373 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (5 h) | E.8 |
| 374 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (6 h) | E.8 |
| 375 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (6 h) | E.8 |
| 376 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (6 h) | E.8 |
| 377 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (6 h) | E.8 |
| 378 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (5 h) | E.8 |
| 379 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (6 h) | E.8 |
| 380 | Unit Commitment MILP With Start-Up Costs and Minimum Up/Down Times (5 h) | E.8 |
| 381 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (3 units) | E.8 |
| 382 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (3 units) | E.8 |
| 383 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (4 units) | E.8 |
| 384 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (4 units) | E.8 |
| 385 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (4 units) | E.8 |
| 386 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (5 units) | E.8 |
| 387 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (5 units) | E.8 |
| 388 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (5 units) | E.8 |
| 389 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (4 units) | E.8 |
| 390 | Single-Hour Commitment as a QUBO: Exhaustive, Annealing and QAOA vs MILP (3 units) | E.8 |
| 391 | Spinning Reserve Requirement and Its Cost (reserve 0 MW) | E.8 |
| 392 | Spinning Reserve Requirement and Its Cost (reserve 20 MW) | E.8 |
| 393 | Spinning Reserve Requirement and Its Cost (reserve 50 MW) | E.8 |
| 394 | Spinning Reserve Requirement and Its Cost (reserve 80 MW) | E.8 |
| 395 | Spinning Reserve Requirement and Its Cost (reserve 120 MW) | E.8 |
| 396 | Spinning Reserve Requirement and Its Cost (reserve 150 MW) | E.8 |
| 397 | Spinning Reserve Requirement and Its Cost (reserve 60 MW) | E.8 |
| 398 | Spinning Reserve Requirement and Its Cost (reserve 100 MW) | E.8 |
| 399 | Spinning Reserve Requirement and Its Cost (reserve 150 MW) | E.8 |
| 400 | Spinning Reserve Requirement and Its Cost (reserve 40 MW) | E.8 |
| 401 | Turbine Power Curve and Hub-Height Shear From Scratch (6 m/s at 50 m) | E.9 |
| 402 | Turbine Power Curve and Hub-Height Shear From Scratch (7 m/s at 50 m) | E.9 |
| 403 | Turbine Power Curve and Hub-Height Shear From Scratch (8 m/s at 50 m) | E.9 |
| 404 | Turbine Power Curve and Hub-Height Shear From Scratch (6 m/s at 10 m) | E.9 |
| 405 | Turbine Power Curve and Hub-Height Shear From Scratch (5 m/s at 10 m) | E.9 |
| 406 | Turbine Power Curve and Hub-Height Shear From Scratch (7 m/s at 60 m) | E.9 |
| 407 | Turbine Power Curve and Hub-Height Shear From Scratch (6.5 m/s at 40 m) | E.9 |
| 408 | Turbine Power Curve and Hub-Height Shear From Scratch (8.5 m/s at 80 m) | E.9 |
| 409 | Turbine Power Curve and Hub-Height Shear From Scratch (5.5 m/s at 30 m) | E.9 |
| 410 | Turbine Power Curve and Hub-Height Shear From Scratch (7.5 m/s at 100 m) | E.9 |
| 411 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 3D, offset 0 m) | E.9 |
| 412 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 5D, offset 0 m) | E.9 |
| 413 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 7D, offset 0 m) | E.9 |
| 414 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 10D, offset 0 m) | E.9 |
| 415 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 5D, offset 40 m) | E.9 |
| 416 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 5D, offset 120 m) | E.9 |
| 417 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 4D, offset 0 m) | E.9 |
| 418 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 6D, offset 0 m) | E.9 |
| 419 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 8D, offset 30 m) | E.9 |
| 420 | Jensen Wake Deficit for Two Turbines From Scratch (spacing 12D, offset 0 m) | E.9 |
| 421 | Wind-Rose AEP and Wake Loss for Grid Layouts (2x2 at 3D) | E.9 |
| 422 | Wind-Rose AEP and Wake Loss for Grid Layouts (2x2 at 5D) | E.9 |
| 423 | Wind-Rose AEP and Wake Loss for Grid Layouts (2x2 at 7D) | E.9 |
| 424 | Wind-Rose AEP and Wake Loss for Grid Layouts (3x3 at 4D) | E.9 |
| 425 | Wind-Rose AEP and Wake Loss for Grid Layouts (3x3 at 6D) | E.9 |
| 426 | Wind-Rose AEP and Wake Loss for Grid Layouts (2x4 at 5D) | E.9 |
| 427 | Wind-Rose AEP and Wake Loss for Grid Layouts (4x2 at 5D) | E.9 |
| 428 | Wind-Rose AEP and Wake Loss for Grid Layouts (3x2 at 8D) | E.9 |
| 429 | Wind-Rose AEP and Wake Loss for Grid Layouts (1x5 at 4D) | E.9 |
| 430 | Wind-Rose AEP and Wake Loss for Grid Layouts (3x3 at 9D) | E.9 |
| 431 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 2 of 6) | E.9 |
| 432 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 3 of 6) | E.9 |
| 433 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 3 of 7) | E.9 |
| 434 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 3 of 8) | E.9 |
| 435 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 4 of 8) | E.9 |
| 436 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 2 of 7) | E.9 |
| 437 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 3 of 9) | E.9 |
| 438 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 2 of 8) | E.9 |
| 439 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 4 of 6) | E.9 |
| 440 | Layout Selection MILP on a Candidate Grid vs Exhaustive Search (choose 4 of 9) | E.9 |
| 441 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (5 cells) | E.9 |
| 442 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (5 cells) | E.9 |
| 443 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (6 cells) | E.9 |
| 444 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (6 cells) | E.9 |
| 445 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (7 cells) | E.9 |
| 446 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (7 cells) | E.9 |
| 447 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (8 cells) | E.9 |
| 448 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (8 cells) | E.9 |
| 449 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (6 cells) | E.9 |
| 450 | Wind Layout as a QUBO: Penalised Cardinality and Sampler Benchmark (5 cells) | E.9 |
| 451 | Solar Geometry From Scratch at Latitude -1.3° (day 80) | E.10 |
| 452 | Solar Geometry From Scratch at Latitude -1.3° (day 172) | E.10 |
| 453 | Solar Geometry From Scratch at Latitude -1.3° (day 355) | E.10 |
| 454 | Solar Geometry From Scratch at Latitude 9.0° (day 172) | E.10 |
| 455 | Solar Geometry From Scratch at Latitude -26.2° (day 172) | E.10 |
| 456 | Solar Geometry From Scratch at Latitude -26.2° (day 355) | E.10 |
| 457 | Solar Geometry From Scratch at Latitude 6.5° (day 80) | E.10 |
| 458 | Solar Geometry From Scratch at Latitude 30.0° (day 172) | E.10 |
| 459 | Solar Geometry From Scratch at Latitude -33.9° (day 172) | E.10 |
| 460 | Solar Geometry From Scratch at Latitude 0.3° (day 266) | E.10 |
| 461 | Plane-of-Array Irradiance and Optimal Fixed Tilt at -1.3° | E.10 |
| 462 | Plane-of-Array Irradiance and Optimal Fixed Tilt at 0.3° | E.10 |
| 463 | Plane-of-Array Irradiance and Optimal Fixed Tilt at 9.0° | E.10 |
| 464 | Plane-of-Array Irradiance and Optimal Fixed Tilt at -6.8° | E.10 |
| 465 | Plane-of-Array Irradiance and Optimal Fixed Tilt at -26.2° | E.10 |
| 466 | Plane-of-Array Irradiance and Optimal Fixed Tilt at -33.9° | E.10 |
| 467 | Plane-of-Array Irradiance and Optimal Fixed Tilt at 6.5° | E.10 |
| 468 | Plane-of-Array Irradiance and Optimal Fixed Tilt at 14.7° | E.10 |
| 469 | Plane-of-Array Irradiance and Optimal Fixed Tilt at 30.0° | E.10 |
| 470 | Plane-of-Array Irradiance and Optimal Fixed Tilt at -18.9° | E.10 |
| 471 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 10°, sun 45°) | E.10 |
| 472 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 15°, sun 40°) | E.10 |
| 473 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 20°, sun 35°) | E.10 |
| 474 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 25°, sun 30°) | E.10 |
| 475 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 10°, sun 45°) | E.10 |
| 476 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 20°, sun 35°) | E.10 |
| 477 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 5°, sun 60°) | E.10 |
| 478 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 30°, sun 25°) | E.10 |
| 479 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 30°, sun 30°) | E.10 |
| 480 | Row Pitch, Ground Coverage Ratio and Land Use (tilt 15°, sun 50°) | E.10 |
| 481 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.0) | E.10 |
| 482 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.0) | E.10 |
| 483 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 0.8) | E.10 |
| 484 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.2) | E.10 |
| 485 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.0) | E.10 |
| 486 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.0) | E.10 |
| 487 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 0.9) | E.10 |
| 488 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.1) | E.10 |
| 489 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 0.7) | E.10 |
| 490 | PV-Plus-Battery Sizing for a Commercial Load (sunshine factor 1.0) | E.10 |
| 491 | Solar Site Selection Knapsack Under a Capex Budget (budget 30 M) | E.10 |
| 492 | Solar Site Selection Knapsack Under a Capex Budget (budget 40 M) | E.10 |
| 493 | Solar Site Selection Knapsack Under a Capex Budget (budget 25 M) | E.10 |
| 494 | Solar Site Selection Knapsack Under a Capex Budget (budget 60 M) | E.10 |
| 495 | Solar Site Selection Knapsack Under a Capex Budget (budget 20 M) | E.10 |
| 496 | Solar Site Selection Knapsack Under a Capex Budget (budget 50 M) | E.10 |
| 497 | Solar Site Selection Knapsack Under a Capex Budget (budget 35 M) | E.10 |
| 498 | Solar Site Selection Knapsack Under a Capex Budget (budget 45 M) | E.10 |
| 499 | Solar Site Selection Knapsack Under a Capex Budget (budget 80 M) | E.10 |
| 500 | Solar Site Selection Knapsack Under a Capex Budget (budget 15 M) | E.10 |
| 501 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.1) | E.11 |
| 502 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.2) | E.11 |
| 503 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.3) | E.11 |
| 504 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.05) | E.11 |
| 505 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.15) | E.11 |
| 506 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.25) | E.11 |
| 507 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.4) | E.11 |
| 508 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.08) | E.11 |
| 509 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.12) | E.11 |
| 510 | Expected Monetary Value and Chance of Success From Scratch (Pg 0.5) | E.11 |
| 511 | Exploration Portfolio Selection Under Budget (6 prospects, budget 100) | E.11 |
| 512 | Exploration Portfolio Selection Under Budget (6 prospects, budget 80) | E.11 |
| 513 | Exploration Portfolio Selection Under Budget (7 prospects, budget 120) | E.11 |
| 514 | Exploration Portfolio Selection Under Budget (8 prospects, budget 150) | E.11 |
| 515 | Exploration Portfolio Selection Under Budget (8 prospects, budget 90) | E.11 |
| 516 | Exploration Portfolio Selection Under Budget (7 prospects, budget 60) | E.11 |
| 517 | Exploration Portfolio Selection Under Budget (9 prospects, budget 200) | E.11 |
| 518 | Exploration Portfolio Selection Under Budget (8 prospects, budget 110) | E.11 |
| 519 | Exploration Portfolio Selection Under Budget (6 prospects, budget 140) | E.11 |
| 520 | Exploration Portfolio Selection Under Budget (9 prospects, budget 130) | E.11 |
| 521 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (2000 trials) | E.11 |
| 522 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (5000 trials) | E.11 |
| 523 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (10000 trials) | E.11 |
| 524 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (10000 trials) | E.11 |
| 525 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (20000 trials) | E.11 |
| 526 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (5000 trials) | E.11 |
| 527 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (50000 trials) | E.11 |
| 528 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (1000 trials) | E.11 |
| 529 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (8000 trials) | E.11 |
| 530 | Monte Carlo Volumetrics: STOIIP P90/P50/P10 (15000 trials) | E.11 |
| 531 | Prospect Selection as a QUBO With Budget Slack Bits (4 prospects) | E.11 |
| 532 | Prospect Selection as a QUBO With Budget Slack Bits (4 prospects) | E.11 |
| 533 | Prospect Selection as a QUBO With Budget Slack Bits (5 prospects) | E.11 |
| 534 | Prospect Selection as a QUBO With Budget Slack Bits (5 prospects) | E.11 |
| 535 | Prospect Selection as a QUBO With Budget Slack Bits (5 prospects) | E.11 |
| 536 | Prospect Selection as a QUBO With Budget Slack Bits (6 prospects) | E.11 |
| 537 | Prospect Selection as a QUBO With Budget Slack Bits (6 prospects) | E.11 |
| 538 | Prospect Selection as a QUBO With Budget Slack Bits (4 prospects) | E.11 |
| 539 | Prospect Selection as a QUBO With Budget Slack Bits (6 prospects) | E.11 |
| 540 | Prospect Selection as a QUBO With Budget Slack Bits (5 prospects) | E.11 |
| 541 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.7) | E.11 |
| 542 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.8) | E.11 |
| 543 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.9) | E.11 |
| 544 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.8) | E.11 |
| 545 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.75) | E.11 |
| 546 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.85) | E.11 |
| 547 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.8) | E.11 |
| 548 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.9) | E.11 |
| 549 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.6) | E.11 |
| 550 | Value of Information: Should We Shoot a Seismic Survey? (reliability 0.95) | E.11 |
| 551 | Arps Decline Curves and Fitting From Scratch (b=0.0) | E.12 |
| 552 | Arps Decline Curves and Fitting From Scratch (b=0.5) | E.12 |
| 553 | Arps Decline Curves and Fitting From Scratch (b=1.0) | E.12 |
| 554 | Arps Decline Curves and Fitting From Scratch (b=0.3) | E.12 |
| 555 | Arps Decline Curves and Fitting From Scratch (b=0.7) | E.12 |
| 556 | Arps Decline Curves and Fitting From Scratch (b=0.2) | E.12 |
| 557 | Arps Decline Curves and Fitting From Scratch (b=0.9) | E.12 |
| 558 | Arps Decline Curves and Fitting From Scratch (b=0.4) | E.12 |
| 559 | Arps Decline Curves and Fitting From Scratch (b=0.6) | E.12 |
| 560 | Arps Decline Curves and Fitting From Scratch (b=0.1) | E.12 |
| 561 | Gas Material Balance: OGIP From p/z Data (OGIP 100 bcf) | E.12 |
| 562 | Gas Material Balance: OGIP From p/z Data (OGIP 100 bcf) | E.12 |
| 563 | Gas Material Balance: OGIP From p/z Data (OGIP 100 bcf) | E.12 |
| 564 | Gas Material Balance: OGIP From p/z Data (OGIP 500 bcf) | E.12 |
| 565 | Gas Material Balance: OGIP From p/z Data (OGIP 50 bcf) | E.12 |
| 566 | Gas Material Balance: OGIP From p/z Data (OGIP 250 bcf) | E.12 |
| 567 | Gas Material Balance: OGIP From p/z Data (OGIP 800 bcf) | E.12 |
| 568 | Gas Material Balance: OGIP From p/z Data (OGIP 150 bcf) | E.12 |
| 569 | Gas Material Balance: OGIP From p/z Data (OGIP 300 bcf) | E.12 |
| 570 | Gas Material Balance: OGIP From p/z Data (OGIP 75 bcf) | E.12 |
| 571 | Waterflood Injection Allocation LP (3 injectors, water 2000 bbl/d) | E.12 |
| 572 | Waterflood Injection Allocation LP (3 injectors, water 5000 bbl/d) | E.12 |
| 573 | Waterflood Injection Allocation LP (4 injectors, water 3000 bbl/d) | E.12 |
| 574 | Waterflood Injection Allocation LP (4 injectors, water 8000 bbl/d) | E.12 |
| 575 | Waterflood Injection Allocation LP (5 injectors, water 4000 bbl/d) | E.12 |
| 576 | Waterflood Injection Allocation LP (5 injectors, water 10000 bbl/d) | E.12 |
| 577 | Waterflood Injection Allocation LP (6 injectors, water 6000 bbl/d) | E.12 |
| 578 | Waterflood Injection Allocation LP (3 injectors, water 1000 bbl/d) | E.12 |
| 579 | Waterflood Injection Allocation LP (6 injectors, water 15000 bbl/d) | E.12 |
| 580 | Waterflood Injection Allocation LP (4 injectors, water 500 bbl/d) | E.12 |
| 581 | Development Concept NPV and Economic Limit (5 wells, price 70) | E.12 |
| 582 | Development Concept NPV and Economic Limit (10 wells, price 70) | E.12 |
| 583 | Development Concept NPV and Economic Limit (5 wells, price 50) | E.12 |
| 584 | Development Concept NPV and Economic Limit (5 wells, price 90) | E.12 |
| 585 | Development Concept NPV and Economic Limit (8 wells, price 65) | E.12 |
| 586 | Development Concept NPV and Economic Limit (12 wells, price 75) | E.12 |
| 587 | Development Concept NPV and Economic Limit (3 wells, price 60) | E.12 |
| 588 | Development Concept NPV and Economic Limit (6 wells, price 40) | E.12 |
| 589 | Development Concept NPV and Economic Limit (15 wells, price 80) | E.12 |
| 590 | Development Concept NPV and Economic Limit (4 wells, price 100) | E.12 |
| 591 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 592 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 593 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 594 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.75) | E.12 |
| 595 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.75) | E.12 |
| 596 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 597 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.8) | E.12 |
| 598 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 599 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.67) | E.12 |
| 600 | Choosing a Development Plan Under Price Uncertainty: Expected NPV vs CVaR (α=0.8) | E.12 |
| 601 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (3 wells) | E.13 |
| 602 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (3 wells) | E.13 |
| 603 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (4 wells) | E.13 |
| 604 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (4 wells) | E.13 |
| 605 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (4 wells) | E.13 |
| 606 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (5 wells) | E.13 |
| 607 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (3 wells) | E.13 |
| 608 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (4 wells) | E.13 |
| 609 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (5 wells) | E.13 |
| 610 | Single-Rig Well Sequencing: Time-Indexed MILP vs Brute-Force Permutations (3 wells) | E.13 |
| 611 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.001) | E.13 |
| 612 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.01) | E.13 |
| 613 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.01) | E.13 |
| 614 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.05) | E.13 |
| 615 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.01) | E.13 |
| 616 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.1) | E.13 |
| 617 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.2) | E.13 |
| 618 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.003) | E.13 |
| 619 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.03) | E.13 |
| 620 | Ordering Rules: When Does Value-per-Day (WSPT) Ordering Become Optimal? (discount 0.15) | E.13 |
| 621 | Multi-Rig Scheduling With Rig-Type Compatibility (4 wells, 2 rigs) | E.13 |
| 622 | Multi-Rig Scheduling With Rig-Type Compatibility (4 wells, 2 rigs) | E.13 |
| 623 | Multi-Rig Scheduling With Rig-Type Compatibility (5 wells, 2 rigs) | E.13 |
| 624 | Multi-Rig Scheduling With Rig-Type Compatibility (5 wells, 2 rigs) | E.13 |
| 625 | Multi-Rig Scheduling With Rig-Type Compatibility (6 wells, 2 rigs) | E.13 |
| 626 | Multi-Rig Scheduling With Rig-Type Compatibility (4 wells, 2 rigs) | E.13 |
| 627 | Multi-Rig Scheduling With Rig-Type Compatibility (5 wells, 2 rigs) | E.13 |
| 628 | Multi-Rig Scheduling With Rig-Type Compatibility (6 wells, 2 rigs) | E.13 |
| 629 | Multi-Rig Scheduling With Rig-Type Compatibility (5 wells, 2 rigs) | E.13 |
| 630 | Multi-Rig Scheduling With Rig-Type Compatibility (4 wells, 2 rigs) | E.13 |
| 631 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.0) | E.13 |
| 632 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.5) | E.13 |
| 633 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.2) | E.13 |
| 634 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 2.0) | E.13 |
| 635 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 3.0) | E.13 |
| 636 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.0) | E.13 |
| 637 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.3) | E.13 |
| 638 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.8) | E.13 |
| 639 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 2.5) | E.13 |
| 640 | Release Dates and Deadlines in Drilling Campaigns (deadline factor 1.1) | E.13 |
| 641 | Well Ordering as a Permutation QUBO (n=3, penalty 40) | E.13 |
| 642 | Well Ordering as a Permutation QUBO (n=3, penalty 40) | E.13 |
| 643 | Well Ordering as a Permutation QUBO (n=3, penalty 60) | E.13 |
| 644 | Well Ordering as a Permutation QUBO (n=3, penalty 60) | E.13 |
| 645 | Well Ordering as a Permutation QUBO (n=3, penalty 80) | E.13 |
| 646 | Well Ordering as a Permutation QUBO (n=3, penalty 80) | E.13 |
| 647 | Well Ordering as a Permutation QUBO (n=3, penalty 100) | E.13 |
| 648 | Well Ordering as a Permutation QUBO (n=3, penalty 50) | E.13 |
| 649 | Well Ordering as a Permutation QUBO (n=3, penalty 70) | E.13 |
| 650 | Well Ordering as a Permutation QUBO (n=3, penalty 90) | E.13 |
| 651 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.05 m³/s, D=0.3 m) | E.14 |
| 652 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.1 m³/s, D=0.3 m) | E.14 |
| 653 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.1 m³/s, D=0.4 m) | E.14 |
| 654 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.2 m³/s, D=0.5 m) | E.14 |
| 655 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.05 m³/s, D=0.25 m) | E.14 |
| 656 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.3 m³/s, D=0.6 m) | E.14 |
| 657 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.02 m³/s, D=0.2 m) | E.14 |
| 658 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.15 m³/s, D=0.4 m) | E.14 |
| 659 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.4 m³/s, D=0.75 m) | E.14 |
| 660 | Liquid Pipeline Pressure Drop: Darcy–Weisbach and Swamee–Jain From Scratch (Q=0.08 m³/s, D=0.3 m) | E.14 |
| 661 | Gas Pipeline Flow by the Weymouth Equation (L=50 km, D=0.5 m) | E.14 |
| 662 | Gas Pipeline Flow by the Weymouth Equation (L=100 km, D=0.5 m) | E.14 |
| 663 | Gas Pipeline Flow by the Weymouth Equation (L=50 km, D=0.6 m) | E.14 |
| 664 | Gas Pipeline Flow by the Weymouth Equation (L=150 km, D=0.76 m) | E.14 |
| 665 | Gas Pipeline Flow by the Weymouth Equation (L=30 km, D=0.3 m) | E.14 |
| 666 | Gas Pipeline Flow by the Weymouth Equation (L=200 km, D=0.9 m) | E.14 |
| 667 | Gas Pipeline Flow by the Weymouth Equation (L=80 km, D=0.4 m) | E.14 |
| 668 | Gas Pipeline Flow by the Weymouth Equation (L=120 km, D=0.6 m) | E.14 |
| 669 | Gas Pipeline Flow by the Weymouth Equation (L=60 km, D=0.5 m) | E.14 |
| 670 | Gas Pipeline Flow by the Weymouth Equation (L=250 km, D=1.0 m) | E.14 |
| 671 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 2) | E.14 |
| 672 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 3) | E.14 |
| 673 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 4) | E.14 |
| 674 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 5) | E.14 |
| 675 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 4) | E.14 |
| 676 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 2) | E.14 |
| 677 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 6) | E.14 |
| 678 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 3) | E.14 |
| 679 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 1) | E.14 |
| 680 | Looped Gas Network: Nodal Newton Solution and Pressure Checks (offtake 5) | E.14 |
| 681 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.0) | E.14 |
| 682 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x0.8) | E.14 |
| 683 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.2) | E.14 |
| 684 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.0) | E.14 |
| 685 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x0.6) | E.14 |
| 686 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.5) | E.14 |
| 687 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.0) | E.14 |
| 688 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x0.9) | E.14 |
| 689 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x1.1) | E.14 |
| 690 | Minimum-Cost Flow Allocation and Bottleneck Identification (capacity x0.7) | E.14 |
| 691 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 8) | E.14 |
| 692 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 10) | E.14 |
| 693 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 8) | E.14 |
| 694 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 12) | E.14 |
| 695 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 6) | E.14 |
| 696 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 8) | E.14 |
| 697 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 9) | E.14 |
| 698 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 14) | E.14 |
| 699 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 7) | E.14 |
| 700 | Compressor Power vs Pressure Ratio: Energy Trade-off on a Gas Line (flow 5) | E.14 |
| 701 | Crude Slate Selection LP With Unit Capacities (CDU 200 kbbl/d) | E.15 |
| 702 | Crude Slate Selection LP With Unit Capacities (CDU 200 kbbl/d) | E.15 |
| 703 | Crude Slate Selection LP With Unit Capacities (CDU 250 kbbl/d) | E.15 |
| 704 | Crude Slate Selection LP With Unit Capacities (CDU 180 kbbl/d) | E.15 |
| 705 | Crude Slate Selection LP With Unit Capacities (CDU 220 kbbl/d) | E.15 |
| 706 | Crude Slate Selection LP With Unit Capacities (CDU 150 kbbl/d) | E.15 |
| 707 | Crude Slate Selection LP With Unit Capacities (CDU 300 kbbl/d) | E.15 |
| 708 | Crude Slate Selection LP With Unit Capacities (CDU 200 kbbl/d) | E.15 |
| 709 | Crude Slate Selection LP With Unit Capacities (CDU 260 kbbl/d) | E.15 |
| 710 | Crude Slate Selection LP With Unit Capacities (CDU 230 kbbl/d) | E.15 |
| 711 | Gasoline Blending With the RVP Blending Index (RON ≥ 91, RVP ≤ 9.0) | E.15 |
| 712 | Gasoline Blending With the RVP Blending Index (RON ≥ 92, RVP ≤ 9.0) | E.15 |
| 713 | Gasoline Blending With the RVP Blending Index (RON ≥ 93, RVP ≤ 9.0) | E.15 |
| 714 | Gasoline Blending With the RVP Blending Index (RON ≥ 95, RVP ≤ 9.0) | E.15 |
| 715 | Gasoline Blending With the RVP Blending Index (RON ≥ 92, RVP ≤ 7.5) | E.15 |
| 716 | Gasoline Blending With the RVP Blending Index (RON ≥ 92, RVP ≤ 10.5) | E.15 |
| 717 | Gasoline Blending With the RVP Blending Index (RON ≥ 94, RVP ≤ 8.0) | E.15 |
| 718 | Gasoline Blending With the RVP Blending Index (RON ≥ 91, RVP ≤ 7.0) | E.15 |
| 719 | Gasoline Blending With the RVP Blending Index (RON ≥ 93, RVP ≤ 11.0) | E.15 |
| 720 | Gasoline Blending With the RVP Blending Index (RON ≥ 95, RVP ≤ 8.5) | E.15 |
| 721 | Shadow Price of FCC Capacity by Perturbation (FCC 40) | E.15 |
| 722 | Shadow Price of FCC Capacity by Perturbation (FCC 50) | E.15 |
| 723 | Shadow Price of FCC Capacity by Perturbation (FCC 60) | E.15 |
| 724 | Shadow Price of FCC Capacity by Perturbation (FCC 70) | E.15 |
| 725 | Shadow Price of FCC Capacity by Perturbation (FCC 50) | E.15 |
| 726 | Shadow Price of FCC Capacity by Perturbation (FCC 55) | E.15 |
| 727 | Shadow Price of FCC Capacity by Perturbation (FCC 45) | E.15 |
| 728 | Shadow Price of FCC Capacity by Perturbation (FCC 65) | E.15 |
| 729 | Shadow Price of FCC Capacity by Perturbation (FCC 35) | E.15 |
| 730 | Shadow Price of FCC Capacity by Perturbation (FCC 58) | E.15 |
| 731 | Multi-Period Crude Receipt and Tank Inventory Planning (8 periods) | E.15 |
| 732 | Multi-Period Crude Receipt and Tank Inventory Planning (8 periods) | E.15 |
| 733 | Multi-Period Crude Receipt and Tank Inventory Planning (10 periods) | E.15 |
| 734 | Multi-Period Crude Receipt and Tank Inventory Planning (12 periods) | E.15 |
| 735 | Multi-Period Crude Receipt and Tank Inventory Planning (8 periods) | E.15 |
| 736 | Multi-Period Crude Receipt and Tank Inventory Planning (10 periods) | E.15 |
| 737 | Multi-Period Crude Receipt and Tank Inventory Planning (12 periods) | E.15 |
| 738 | Multi-Period Crude Receipt and Tank Inventory Planning (9 periods) | E.15 |
| 739 | Multi-Period Crude Receipt and Tank Inventory Planning (10 periods) | E.15 |
| 740 | Multi-Period Crude Receipt and Tank Inventory Planning (12 periods) | E.15 |
| 741 | Sulphur Pool Constraint and Crude Switching (max 2.0 wt%) | E.15 |
| 742 | Sulphur Pool Constraint and Crude Switching (max 1.5 wt%) | E.15 |
| 743 | Sulphur Pool Constraint and Crude Switching (max 1.0 wt%) | E.15 |
| 744 | Sulphur Pool Constraint and Crude Switching (max 0.6 wt%) | E.15 |
| 745 | Sulphur Pool Constraint and Crude Switching (max 1.2 wt%) | E.15 |
| 746 | Sulphur Pool Constraint and Crude Switching (max 1.4 wt%) | E.15 |
| 747 | Sulphur Pool Constraint and Crude Switching (max 0.8 wt%) | E.15 |
| 748 | Sulphur Pool Constraint and Crude Switching (max 1.6 wt%) | E.15 |
| 749 | Sulphur Pool Constraint and Crude Switching (max 2.5 wt%) | E.15 |
| 750 | Sulphur Pool Constraint and Crude Switching (max 0.9 wt%) | E.15 |
| 751 | Thermodynamic Minimum Work of CO₂ Separation (y=0.12, capture 0.9) | E.16 |
| 752 | Thermodynamic Minimum Work of CO₂ Separation (y=0.04, capture 0.9) | E.16 |
| 753 | Thermodynamic Minimum Work of CO₂ Separation (y=0.3, capture 0.9) | E.16 |
| 754 | Thermodynamic Minimum Work of CO₂ Separation (y=0.0004, capture 0.75) | E.16 |
| 755 | Thermodynamic Minimum Work of CO₂ Separation (y=0.12, capture 0.95) | E.16 |
| 756 | Thermodynamic Minimum Work of CO₂ Separation (y=0.08, capture 0.9) | E.16 |
| 757 | Thermodynamic Minimum Work of CO₂ Separation (y=0.2, capture 0.85) | E.16 |
| 758 | Thermodynamic Minimum Work of CO₂ Separation (y=0.15, capture 0.99) | E.16 |
| 759 | Thermodynamic Minimum Work of CO₂ Separation (y=0.01, capture 0.9) | E.16 |
| 760 | Thermodynamic Minimum Work of CO₂ Separation (y=0.5, capture 0.9) | E.16 |
| 761 | CO₂ Compression to Pipeline Pressure: Stages and Work (1 stages) | E.16 |
| 762 | CO₂ Compression to Pipeline Pressure: Stages and Work (2 stages) | E.16 |
| 763 | CO₂ Compression to Pipeline Pressure: Stages and Work (3 stages) | E.16 |
| 764 | CO₂ Compression to Pipeline Pressure: Stages and Work (4 stages) | E.16 |
| 765 | CO₂ Compression to Pipeline Pressure: Stages and Work (6 stages) | E.16 |
| 766 | CO₂ Compression to Pipeline Pressure: Stages and Work (8 stages) | E.16 |
| 767 | CO₂ Compression to Pipeline Pressure: Stages and Work (4 stages) | E.16 |
| 768 | CO₂ Compression to Pipeline Pressure: Stages and Work (4 stages) | E.16 |
| 769 | CO₂ Compression to Pipeline Pressure: Stages and Work (5 stages) | E.16 |
| 770 | CO₂ Compression to Pipeline Pressure: Stages and Work (3 stages) | E.16 |
| 771 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.5 GJ/t) | E.16 |
| 772 | Capture Energy Penalty and Net Emission Intensity (reboiler 2.6 GJ/t) | E.16 |
| 773 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.5 GJ/t) | E.16 |
| 774 | Capture Energy Penalty and Net Emission Intensity (reboiler 2.8 GJ/t) | E.16 |
| 775 | Capture Energy Penalty and Net Emission Intensity (reboiler 4.0 GJ/t) | E.16 |
| 776 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.0 GJ/t) | E.16 |
| 777 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.2 GJ/t) | E.16 |
| 778 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.5 GJ/t) | E.16 |
| 779 | Capture Energy Penalty and Net Emission Intensity (reboiler 2.4 GJ/t) | E.16 |
| 780 | Capture Energy Penalty and Net Emission Intensity (reboiler 3.3 GJ/t) | E.16 |
| 781 | Capture Capacity Planning MILP vs Carbon Price (40 per t) | E.16 |
| 782 | Capture Capacity Planning MILP vs Carbon Price (60 per t) | E.16 |
| 783 | Capture Capacity Planning MILP vs Carbon Price (70 per t) | E.16 |
| 784 | Capture Capacity Planning MILP vs Carbon Price (80 per t) | E.16 |
| 785 | Capture Capacity Planning MILP vs Carbon Price (90 per t) | E.16 |
| 786 | Capture Capacity Planning MILP vs Carbon Price (100 per t) | E.16 |
| 787 | Capture Capacity Planning MILP vs Carbon Price (120 per t) | E.16 |
| 788 | Capture Capacity Planning MILP vs Carbon Price (150 per t) | E.16 |
| 789 | Capture Capacity Planning MILP vs Carbon Price (50 per t) | E.16 |
| 790 | Capture Capacity Planning MILP vs Carbon Price (200 per t) | E.16 |
| 791 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.1%) | E.16 |
| 792 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.1%) | E.16 |
| 793 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.1%) | E.16 |
| 794 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.1%) | E.16 |
| 795 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.5%) | E.16 |
| 796 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.0%) | E.16 |
| 797 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 1.0%) | E.16 |
| 798 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 0.2%) | E.16 |
| 799 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 2.0%) | E.16 |
| 800 | Emissions Accounting Boundaries: Scope 1 vs Lifecycle View (leakage 1.0%) | E.16 |
| 801 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 50 kWh/kg) | E.17 |
| 802 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 52 kWh/kg) | E.17 |
| 803 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 55 kWh/kg) | E.17 |
| 804 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 48 kWh/kg) | E.17 |
| 805 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 58 kWh/kg) | E.17 |
| 806 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 53 kWh/kg) | E.17 |
| 807 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 60 kWh/kg) | E.17 |
| 808 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 51 kWh/kg) | E.17 |
| 809 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 54 kWh/kg) | E.17 |
| 810 | Electrolyser Conversion, Efficiency and Energy Balance (SEC 49 kWh/kg) | E.17 |
| 811 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.1) | E.17 |
| 812 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.2) | E.17 |
| 813 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.3) | E.17 |
| 814 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.2) | E.17 |
| 815 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.4) | E.17 |
| 816 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.1) | E.17 |
| 817 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.2) | E.17 |
| 818 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.3) | E.17 |
| 819 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.15) | E.17 |
| 820 | Electrolyser Scheduling Against Hourly Prices With Storage (min load 0.25) | E.17 |
| 821 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 10 MW) | E.17 |
| 822 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 15 MW) | E.17 |
| 823 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 20 MW) | E.17 |
| 824 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 30 MW) | E.17 |
| 825 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 10 MW) | E.17 |
| 826 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 20 MW) | E.17 |
| 827 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 40 MW) | E.17 |
| 828 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 25 MW) | E.17 |
| 829 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 5 MW) | E.17 |
| 830 | Renewable-Coupled Electrolyser: Grid Top-Up vs Pure Renewable (PV 50 MW) | E.17 |
| 831 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1000 per kW) | E.17 |
| 832 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1500 per kW) | E.17 |
| 833 | Levelised Cost of Hydrogen and Its Sensitivities (capex 700 per kW) | E.17 |
| 834 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1000 per kW) | E.17 |
| 835 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1000 per kW) | E.17 |
| 836 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1200 per kW) | E.17 |
| 837 | Levelised Cost of Hydrogen and Its Sensitivities (capex 800 per kW) | E.17 |
| 838 | Levelised Cost of Hydrogen and Its Sensitivities (capex 2000 per kW) | E.17 |
| 839 | Levelised Cost of Hydrogen and Its Sensitivities (capex 600 per kW) | E.17 |
| 840 | Levelised Cost of Hydrogen and Its Sensitivities (capex 1000 per kW) | E.17 |
| 841 | Hydrogen Storage Sizing Sweep (storage 3000 kg max) | E.17 |
| 842 | Hydrogen Storage Sizing Sweep (storage 5000 kg max) | E.17 |
| 843 | Hydrogen Storage Sizing Sweep (storage 3000 kg max) | E.17 |
| 844 | Hydrogen Storage Sizing Sweep (storage 3000 kg max) | E.17 |
| 845 | Hydrogen Storage Sizing Sweep (storage 6000 kg max) | E.17 |
| 846 | Hydrogen Storage Sizing Sweep (storage 2000 kg max) | E.17 |
| 847 | Hydrogen Storage Sizing Sweep (storage 4000 kg max) | E.17 |
| 848 | Hydrogen Storage Sizing Sweep (storage 8000 kg max) | E.17 |
| 849 | Hydrogen Storage Sizing Sweep (storage 3500 kg max) | E.17 |
| 850 | Hydrogen Storage Sizing Sweep (storage 5000 kg max) | E.17 |
| 851 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L1") | E.18 |
| 852 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L3") | E.18 |
| 853 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L5") | E.18 |
| 854 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L8") | E.18 |
| 855 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L10") | E.18 |
| 856 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L2", "L7") | E.18 |
| 857 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L4", "L9") | E.18 |
| 858 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L6") | E.18 |
| 859 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L1", "L8") | E.18 |
| 860 | Outage Impact Analysis: Islands and Lost Load From Scratch (fail "L3", "L6") | E.18 |
| 861 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 1.0 MW) | E.18 |
| 862 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 1.5 MW) | E.18 |
| 863 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 0.8 MW) | E.18 |
| 864 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 2.0 MW) | E.18 |
| 865 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 1.2 MW) | E.18 |
| 866 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 0.6 MW) | E.18 |
| 867 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 2.5 MW) | E.18 |
| 868 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 1.8 MW) | E.18 |
| 869 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 1.1 MW) | E.18 |
| 870 | Critical-Load Pickup From Limited Local Generation (MILP vs brute force, cap 3.0 MW) | E.18 |
| 871 | Restoration Sequencing and Energy Not Served (pickup limit 1.5 MW/step) | E.18 |
| 872 | Restoration Sequencing and Energy Not Served (pickup limit 2.0 MW/step) | E.18 |
| 873 | Restoration Sequencing and Energy Not Served (pickup limit 1.0 MW/step) | E.18 |
| 874 | Restoration Sequencing and Energy Not Served (pickup limit 3.0 MW/step) | E.18 |
| 875 | Restoration Sequencing and Energy Not Served (pickup limit 2.5 MW/step) | E.18 |
| 876 | Restoration Sequencing and Energy Not Served (pickup limit 1.2 MW/step) | E.18 |
| 877 | Restoration Sequencing and Energy Not Served (pickup limit 4.0 MW/step) | E.18 |
| 878 | Restoration Sequencing and Energy Not Served (pickup limit 1.8 MW/step) | E.18 |
| 879 | Restoration Sequencing and Energy Not Served (pickup limit 2.2 MW/step) | E.18 |
| 880 | Restoration Sequencing and Energy Not Served (pickup limit 0.9 MW/step) | E.18 |
| 881 | Distribution Reliability Indices From Interruption Records (10 events) | E.18 |
| 882 | Distribution Reliability Indices From Interruption Records (20 events) | E.18 |
| 883 | Distribution Reliability Indices From Interruption Records (40 events) | E.18 |
| 884 | Distribution Reliability Indices From Interruption Records (15 events) | E.18 |
| 885 | Distribution Reliability Indices From Interruption Records (60 events) | E.18 |
| 886 | Distribution Reliability Indices From Interruption Records (8 events) | E.18 |
| 887 | Distribution Reliability Indices From Interruption Records (30 events) | E.18 |
| 888 | Distribution Reliability Indices From Interruption Records (25 events) | E.18 |
| 889 | Distribution Reliability Indices From Interruption Records (50 events) | E.18 |
| 890 | Distribution Reliability Indices From Interruption Records (12 events) | E.18 |
| 891 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.02) | E.18 |
| 892 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.05) | E.18 |
| 893 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.1) | E.18 |
| 894 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.05) | E.18 |
| 895 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.08) | E.18 |
| 896 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.03) | E.18 |
| 897 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.06) | E.18 |
| 898 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.12) | E.18 |
| 899 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.04) | E.18 |
| 900 | Generation Adequacy: COPT, LOLP, LOLE and EENS From Scratch (FOR 0.07) | E.18 |
| 901 | Skills and Certification Eligibility Matrix (6 jobs × 3 technicians) | E.19 |
| 902 | Skills and Certification Eligibility Matrix (8 jobs × 4 technicians) | E.19 |
| 903 | Skills and Certification Eligibility Matrix (8 jobs × 3 technicians) | E.19 |
| 904 | Skills and Certification Eligibility Matrix (10 jobs × 5 technicians) | E.19 |
| 905 | Skills and Certification Eligibility Matrix (6 jobs × 2 technicians) | E.19 |
| 906 | Skills and Certification Eligibility Matrix (12 jobs × 5 technicians) | E.19 |
| 907 | Skills and Certification Eligibility Matrix (9 jobs × 4 technicians) | E.19 |
| 908 | Skills and Certification Eligibility Matrix (7 jobs × 3 technicians) | E.19 |
| 909 | Skills and Certification Eligibility Matrix (10 jobs × 4 technicians) | E.19 |
| 910 | Skills and Certification Eligibility Matrix (5 jobs × 3 technicians) | E.19 |
| 911 | Technician Assignment MILP With Travel and Overtime (overtime cost 50) | E.19 |
| 912 | Technician Assignment MILP With Travel and Overtime (overtime cost 20) | E.19 |
| 913 | Technician Assignment MILP With Travel and Overtime (overtime cost 100) | E.19 |
| 914 | Technician Assignment MILP With Travel and Overtime (overtime cost 50) | E.19 |
| 915 | Technician Assignment MILP With Travel and Overtime (overtime cost 10) | E.19 |
| 916 | Technician Assignment MILP With Travel and Overtime (overtime cost 200) | E.19 |
| 917 | Technician Assignment MILP With Travel and Overtime (overtime cost 50) | E.19 |
| 918 | Technician Assignment MILP With Travel and Overtime (overtime cost 80) | E.19 |
| 919 | Technician Assignment MILP With Travel and Overtime (overtime cost 30) | E.19 |
| 920 | Technician Assignment MILP With Travel and Overtime (overtime cost 150) | E.19 |
| 921 | Emergency Coverage as a Hard Constraint (1 emergencies) | E.19 |
| 922 | Emergency Coverage as a Hard Constraint (2 emergencies) | E.19 |
| 923 | Emergency Coverage as a Hard Constraint (3 emergencies) | E.19 |
| 924 | Emergency Coverage as a Hard Constraint (3 emergencies) | E.19 |
| 925 | Emergency Coverage as a Hard Constraint (4 emergencies) | E.19 |
| 926 | Emergency Coverage as a Hard Constraint (2 emergencies) | E.19 |
| 927 | Emergency Coverage as a Hard Constraint (2 emergencies) | E.19 |
| 928 | Emergency Coverage as a Hard Constraint (2 emergencies) | E.19 |
| 929 | Emergency Coverage as a Hard Constraint (3 emergencies) | E.19 |
| 930 | Emergency Coverage as a Hard Constraint (4 emergencies) | E.19 |
| 931 | Overtime vs Deferral Trade-off Curve (10 jobs) | E.19 |
| 932 | Overtime vs Deferral Trade-off Curve (12 jobs) | E.19 |
| 933 | Overtime vs Deferral Trade-off Curve (14 jobs) | E.19 |
| 934 | Overtime vs Deferral Trade-off Curve (10 jobs) | E.19 |
| 935 | Overtime vs Deferral Trade-off Curve (16 jobs) | E.19 |
| 936 | Overtime vs Deferral Trade-off Curve (12 jobs) | E.19 |
| 937 | Overtime vs Deferral Trade-off Curve (11 jobs) | E.19 |
| 938 | Overtime vs Deferral Trade-off Curve (15 jobs) | E.19 |
| 939 | Overtime vs Deferral Trade-off Curve (13 jobs) | E.19 |
| 940 | Overtime vs Deferral Trade-off Curve (9 jobs) | E.19 |
| 941 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (2 jobs × 2 techs) | E.19 |
| 942 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 943 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 944 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 945 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (2 jobs × 2 techs) | E.19 |
| 946 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 947 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (2 jobs × 2 techs) | E.19 |
| 948 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 949 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (3 jobs × 2 techs) | E.19 |
| 950 | Small Assignment as a QUBO: One-Hot Penalties and Benchmark (2 jobs × 2 techs) | E.19 |
| 951 | Market Calendars, DST and Look-Ahead-Safe Data Access (Europe/Paris) | E.20 |
| 952 | Market Calendars, DST and Look-Ahead-Safe Data Access (Europe/Paris) | E.20 |
| 953 | Market Calendars, DST and Look-Ahead-Safe Data Access (Europe/London) | E.20 |
| 954 | Market Calendars, DST and Look-Ahead-Safe Data Access (America/New_York) | E.20 |
| 955 | Market Calendars, DST and Look-Ahead-Safe Data Access (Australia/Sydney) | E.20 |
| 956 | Market Calendars, DST and Look-Ahead-Safe Data Access (Africa/Nairobi) | E.20 |
| 957 | Market Calendars, DST and Look-Ahead-Safe Data Access (Africa/Johannesburg) | E.20 |
| 958 | Market Calendars, DST and Look-Ahead-Safe Data Access (Africa/Lagos) | E.20 |
| 959 | Market Calendars, DST and Look-Ahead-Safe Data Access (America/Chicago) | E.20 |
| 960 | Market Calendars, DST and Look-Ahead-Safe Data Access (Asia/Singapore) | E.20 |
| 961 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.1) | E.20 |
| 962 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 1.0) | E.20 |
| 963 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.1) | E.20 |
| 964 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 2.0) | E.20 |
| 965 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.1) | E.20 |
| 966 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.1) | E.20 |
| 967 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.5) | E.20 |
| 968 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 3.0) | E.20 |
| 969 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 0.5) | E.20 |
| 970 | DA/RT Spread Strategy Backtest With Costs and Metrics From Scratch (fee 1.5) | E.20 |
| 971 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.9) | E.20 |
| 972 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.95) | E.20 |
| 973 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.95) | E.20 |
| 974 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.99) | E.20 |
| 975 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.9) | E.20 |
| 976 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.95) | E.20 |
| 977 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.975) | E.20 |
| 978 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.8) | E.20 |
| 979 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.95) | E.20 |
| 980 | CVaR-Optimal Energy Portfolio (Rockafellar–Uryasev LP, α=0.9) | E.20 |
| 981 | VaR, Expected Shortfall and Kupiec Backtesting (0.95 confidence) | E.20 |
| 982 | VaR, Expected Shortfall and Kupiec Backtesting (0.99 confidence) | E.20 |
| 983 | VaR, Expected Shortfall and Kupiec Backtesting (0.95 confidence) | E.20 |
| 984 | VaR, Expected Shortfall and Kupiec Backtesting (0.99 confidence) | E.20 |
| 985 | VaR, Expected Shortfall and Kupiec Backtesting (0.95 confidence) | E.20 |
| 986 | VaR, Expected Shortfall and Kupiec Backtesting (0.99 confidence) | E.20 |
| 987 | VaR, Expected Shortfall and Kupiec Backtesting (0.975 confidence) | E.20 |
| 988 | VaR, Expected Shortfall and Kupiec Backtesting (0.99 confidence) | E.20 |
| 989 | VaR, Expected Shortfall and Kupiec Backtesting (0.95 confidence) | E.20 |
| 990 | VaR, Expected Shortfall and Kupiec Backtesting (0.975 confidence) | E.20 |
| 991 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 55) | E.20 |
| 992 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 55) | E.20 |
| 993 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 50) | E.20 |
| 994 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 65) | E.20 |
| 995 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 45) | E.20 |
| 996 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 80) | E.20 |
| 997 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 50) | E.20 |
| 998 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 60) | E.20 |
| 999 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 40) | E.20 |
| 1000 | Spreads, PPAs and Black-76: Pricing the Building Blocks of an Energy Book (strike 70) | E.20 |

---

*ZUNTENIUM | QuFlow — Intelligent, classical-first optimisation for the evolving energy ecosystem.*
