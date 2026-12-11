# ZQL-32 — Quantum Logistics, Transport, Aviation & Maritime Optimisation
# Vehicle Routing, Fleets, Cargo, Aviation, Ports, Warehouses, Supply-Chain Networks, Disruption Recovery & Hybrid Quantum Solvers
## Master Curriculum & Theoretical Treatise for Logistics Optimisation Engineering

> **Course ID**: ZQL-32 | **Track**: ZQL-08 (QUBO) → ZQL-27 (Industrial Optimisation) → ZQL-29 (Financial Optimisation) → **ZQL-32**
> **Version**: 1.0.0 | **SDKs**: QuFlow Logistics family — `quflow_logistics` (shared core), `quflow_fleet_routing`, `quflow_aviation`, `quflow_maritime`, `quflow_supply_chain` (package directory `quflow-logistics-optimization/`)
> **Prerequisites**: linear algebra; probability; Python; ZQL-08 (QUBO formulations) recommended
> **Accompanying laboratory workbook**: [`Docs/labs/ZQL-32.md`](../labs/ZQL-32.md) (1,000 end-to-end labs; every code block is executed in CI)
> **Engineering blueprints**: `quflow-logistics-optimization/docs/*.md`

---

## 0. Course overview

### 0.1 Who this course is for

* Optimisation and software engineers who will **build** the QuFlow logistics SDKs, or build on them.
* Operations researchers who want a verified, reproducible Python toolchain.
* Logistics, aviation, port and supply-chain analysts who must understand what a solver result does and does not mean.
* Quantum-computing engineers who need to judge honestly where QUBO/Ising methods fit in logistics.

### 0.2 What you will be able to do

1. Formulate the twenty logistics decision problems (routing, fleets, cargo, aircraft, crews, maintenance, ground operations, shipping, ports, warehouses, last mile, network design, rail, traffic, transit, containers, cold chain, fuel, freight consolidation, disruption recovery) as mathematical models with explicit hard and soft constraints.
2. Solve them with exact methods (dynamic programming, simplex, branch-and-bound), constructive heuristics (nearest neighbour, Clarke–Wright savings, sweep) and metaheuristics (adaptive large neighbourhood search with simulated annealing).
3. Verify every plan independently and classify it truthfully (`proven_optimal` … `infeasible`).
4. Encode selected sub-problems as QUBO/Ising models, compute penalty bounds, sample them, decode, repair and benchmark them fairly against classical baselines.
5. Simulate plans under uncertainty, re-optimise them after disruptions with minimum change, and route every change through approval and audit.
6. Expose all of this through Python, a REST API with asynchronous jobs, and a CLI.

### 0.3 Installing the SDK used throughout

```bash
cd quflow-logistics-optimization
pip install -e .            # runtime dependency: numpy
python -m pytest -q         # the whole test-suite should pass
export PYTHONPATH=$PWD      # or keep the editable install
```

### 0.4 The design hierarchy (memorise this)

```
            Safety & legal feasibility  (hard, locked constraints)
                       ▲
            Operational feasibility     (hard constraints, verified)
                       ▲
            Service quality             (objectives / soft penalties, explicit)
                       ▲
            Cost, utilisation, emissions (objectives)
```

No objective may buy its way past a hard constraint. In code this is literal: a locked `ConstraintSpec` raises `ConstraintLockedError` if anyone tries to soften it.

### 0.5 The twenty domains and the SDK modules

| # | Domain | Primary module(s) | Problem classes |
|---|---|---|---|
| 1 | Vehicle routing | `quflow_logistics.routing` | TSP, CVRP, VRPTW, PDPTW, MDVRP, HFVRP, OVRP, TDVRP |
| 2 | Fleet allocation & scheduling | `quflow_fleet_routing` | joint VRP + assignment, fleet sizing |
| 3 | Cargo loading & packing | `quflow_logistics.packing` | bin/vector packing, knapsack, 3-D loading |
| 4 | Aircraft scheduling | `quflow_aviation.rotation`, `.planning` | tail assignment, fleet assignment, slots |
| 5 | Crew scheduling | `quflow_aviation.crew` | pairing (set partitioning), rostering |
| 6 | Aircraft maintenance | `quflow_aviation.planning` | maintenance slotting |
| 7 | Airport ground operations | `quflow_aviation.airport` | stand assignment, turnaround RCPSP |
| 8 | Shipping routes | `quflow_maritime.terminal.jit_arrival` | speed optimisation |
| 9 | Ports & berths | `quflow_maritime` | continuous BAP + QCAP, QCSP |
| 10 | Warehouses | `quflow_logistics.domains.warehouse` | picker TSP, slotting, batching |
| 11 | Last mile | routing + dispatch | dynamic VRPTW |
| 12 | Supply-chain network design | `quflow_supply_chain` | CFLP, MCF, p-median, multi-period |
| 13 | Rail | `domains.transport` | headway sequencing, platforms |
| 14 | Traffic | `domains.transport` | Webster timing, user equilibrium |
| 15 | Public transport | `domains.transport` | frequencies, vehicle scheduling |
| 16 | Containers | `domains.freight`, `quflow_maritime` | repositioning LP, street-turns, yard |
| 17 | Cold chain | routing temperature + `domains.freight` | temperature-compatible VRP |
| 18 | Fuel & energy | routing fuel model, EV, `domains.freight` | fuel-weighted paths, speed, charging |
| 19 | Freight consolidation | `domains.freight` | LTL/FTL packing, cross-dock |
| 20 | Disruption recovery | `routing.replan`, dispatch, aviation/maritime recovery | stability-weighted re-optimisation |

### 0.6 Notation used throughout

| Symbol | Meaning |
|---|---|
| $V$ / $K$ | set of locations / vehicles |
| $d_{ij}, t_{ij}$ | distance / travel time from $i$ to $j$ |
| $q_i$, $Q_k$ | demand of request $i$, capacity of vehicle $k$ (vectors when multi-dimensional) |
| $[a_i, b_i]$ | time window of stop $i$ |
| $s_i$, $\tau_i$ | service start, service duration |
| $x$, $y$, $z$ | binary decision variables (arc use, assignment, opening) |
| $f$ | continuous flow |
| $A$ | QUBO penalty weight |
| $\mathcal{K}(m)$ | objective key of metrics $m$ |

---

# PART I — FOUNDATIONS

## 1. Optimisation modelling fundamentals

### 1.1 Anatomy of a model

Every decision problem in this course has five parts:

1. **Decision variables** — what we choose (which vehicle visits which customer, when a flight departs, whether a warehouse opens).
2. **Parameters** — data we take as given (distances, demands, capacities, costs). Parameters carry **provenance**: where they came from, when, and whether they are approximate.
3. **Constraints** — conditions every acceptable decision must satisfy. They are *hard* (never violated) or *soft* (violation allowed at an explicit, audited penalty).
4. **Objective(s)** — what we minimise or maximise. There are usually several, so they must be exposed, never hidden in one unexplained number.
5. **Verification** — an independent re-check of a candidate decision against the original constraints.

### 1.2 Linear programming (LP)

$$\min_{x} c^\top x \quad\text{s.t.}\quad A x \le b,\; x \ge 0.$$

**Geometry.** The feasible set is a convex polyhedron. If an optimum exists, one is attained at a vertex (basic feasible solution). The **simplex method** walks from vertex to adjacent vertex along improving edges.

**Standard form.** Add slack $s \ge 0$ so that $Ax + s = b$. Variables with bounds $l \le x \le u$ are shifted ($x = l + x'$), and the upper bound becomes a row $x' \le u - l$. A free variable is split as $x = x^+ - x^-$. The built-in solver (`quflow_logistics.core.milp`) does exactly this.

**Two-phase simplex.**
* *Phase 1* adds an artificial variable per row and minimises their sum. A positive optimum proves **infeasibility**.
* *Phase 2* optimises the true objective from the feasible basis found.

**Pricing and ratio test.** With reduced costs $\bar c_j = c_j - c_B^\top B^{-1}A_j$:
* the entering variable has $\bar c_j < 0$ (Dantzig's rule picks the most negative);
* the leaving row minimises $\bar b_i / \bar a_{ij}$ over $\bar a_{ij} > 0$;
* if no row qualifies, the LP is **unbounded**.

Degenerate cycling is prevented by switching to **Bland's rule** (smallest index) after repeated degenerate pivots.

**Duality** (why bounds exist). For the primal $\min\{c^\top x: Ax\ge b, x\ge 0\}$ the dual is $\max\{b^\top y: A^\top y \le c, y\ge 0\}$. Weak duality gives $b^\top y \le c^\top x$ for any feasible pair. Every dual-feasible $y$ is therefore a **lower bound**, which is how solvers *prove* optimality.

**Worked example** (the classic two-variable LP; run it):

```python
from quflow_logistics.core.milp import MILP
m = MILP("example")
x = m.add_var("x"); y = m.add_var("y")
m.add_constraint({x: 1}, "<=", 4)
m.add_constraint({y: 2}, "<=", 12)
m.add_constraint({x: 3, y: 2}, "<=", 18)
m.set_objective({x: 3, y: 5}, "max")
r = m.solve(backend="builtin")
print(r.status, r.objective, r.values)      # proven_optimal 36.0 {'x': 2.0, 'y': 6.0}
assert abs(r.objective - 36) < 1e-9 and r.check["feasible"]
```

The optimum $(2, 6)$ is the vertex where $2y = 12$ and $3x + 2y = 18$ meet. `r.check` is an **independent** feasibility check of the returned point against the model rows; it shares no code with the simplex.

### 1.3 Mixed-integer linear programming (MILP) and branch-and-bound

Integer variables make the problem NP-hard in general. **Branch-and-bound** works as follows:

1. Solve the LP relaxation; its value is a **lower bound** $L$ (for minimisation).
2. If the solution is integral, it is a feasible **incumbent** with value $U$.
3. Otherwise pick a fractional $x_j = v$ and branch into $x_j \le \lfloor v\rfloor$ and $x_j \ge \lceil v\rceil$.
4. Prune nodes whose bound is $\ge U$ (they cannot improve).
5. Best-first search keeps the smallest open bound as the global $L$.

**Optimality gap.** $\text{gap} = (U - L)/\max(1,|U|)$. The SDK reports:

| Situation | Status |
|---|---|
| tree exhausted | `proven_optimal` |
| gap ≤ tolerance | `optimal_within_tolerance` |
| stopped with an incumbent | `feasible` (gap reported) |
| no incumbent | `no_solution_within_time_limit` |
| relaxation infeasible | `infeasible` |

**Worked example — 0/1 knapsack checked against brute force:**

```python
import itertools, random
from quflow_logistics.core.milp import MILP
rng = random.Random(1)
w = [rng.randint(1, 15) for _ in range(8)]; v = [rng.randint(1, 20) for _ in range(8)]
m = MILP("knapsack")
xs = [m.add_binary(f"x{i}") for i in range(8)]
m.add_constraint({xs[i]: w[i] for i in range(8)}, "<=", 30)
m.set_objective({xs[i]: v[i] for i in range(8)}, "max")
r = m.solve(backend="builtin")
bf = max(sum(v[i] for i in range(8) if b[i]) for b in itertools.product((0, 1), repeat=8)
         if sum(w[i] for i in range(8) if b[i]) <= 30)
print(r.status, r.objective, bf, "nodes:", r.nodes)
assert abs(r.objective - bf) < 1e-9
```

**Engineering notes.**
* The built-in solver is for small and medium models. When SciPy is installed, `solve(backend="auto")` uses HiGHS.
* Commercial solvers (Gurobi, CPLEX) are adapters that run on the customer's licence, always with a fallback.
* *Big-M* constraints ($f \le M z$) are necessary for facility opening, but a large $M$ weakens the LP bound. Use the tightest valid $M$ (capacity, total demand).

### 1.4 Complexity and why heuristics exist

TSP, CVRP, bin packing, set partitioning and facility location are NP-hard. Exact methods scale exponentially in the worst case. The course therefore uses:

* **Exact** methods where instances are small: DP over subsets in `routing.exact` (≤ 8 requests), MILPs, exact DPs such as quay-crane partitioning.
* **Heuristics** with *no optimality claim* elsewhere, but with **verified feasibility** and benchmark evidence.

### 1.5 Truthful result classification

| Status | Meaning | Who may emit it |
|---|---|---|
| `proven_optimal` | exhaustive / gap closed | exact DP, MILP with exhausted tree, exact DP partitions |
| `optimal_within_tolerance` | gap ≤ tolerance | MILP |
| `feasible` | verified feasible, MILP stopped early | MILP |
| `best_known` | equals a published best known value | benchmark runs with BKS |
| `heuristic_candidate` | verified feasible heuristic result | ALNS, savings, sweep, NN, greedy |
| `approximate` | inputs approximate (straight-line distances) | anything using `HaversineProvider` |
| `infeasible` | a hard constraint fails or mandatory work is unserved | verifiers |
| `no_solution_within_time_limit` | nothing produced | solvers |

**Rule:** approximate inputs dominate. A plan that is exact for straight-line distances is still `approximate`, because the inputs are not road distances.

---

## 2. Constraints, objectives and multi-objective optimisation

### 2.1 Hard, soft and locked constraints

A **hard** constraint defines feasibility. A **soft** constraint can be violated at a declared penalty rate $\rho$ per unit of violation, so the objective gains $\rho\cdot\text{violation}$. A **locked** constraint is hard and *may not be softened* because it encodes physics, safety or law: overloading, driver hours, temperature limits, dangerous-goods segregation, energy reserves.

```python
from quflow_logistics.routing.model import default_routing_policy
from quflow_logistics.exceptions import ConstraintLockedError
pol = default_routing_policy()
try:
    pol.soften("max_driving_time", 100.0)
except ConstraintLockedError as e:
    print("refused:", e.message)
pol.soften("time_windows", 120.0, reason="customer accepts late delivery at a fee", actor="planner-17")
print(pol.is_hard("time_windows"), pol.penalty("time_windows"), pol.audit[-1]["actor"])
```

Every softening is recorded (`pol.audit`) and copied into solution provenance. Policies are never changed silently.

### 2.2 Objective modes

Let metrics be $m_1,\dots,m_r$ with senses $s_i\in\{+1,-1\}$ and the soft-penalty total be $P$.

* **Weighted:** $\mathcal{K} = \big(P + \sum_i w_i s_i m_i\big)$. Simple, but the weights encode exchange rates (e.g. 1 hour late = £120) that **must be explicit**.
* **Lexicographic:** $\mathcal{K} = (P, s_1m_1, s_2m_2, \dots)$, compared level by level with tolerances. For example, minimise vehicles first, then distance.
* **Goal programming:** $\mathcal{K} = \big(P + \sum_i w_i \max(0, s_i m_i - s_i g_i)\big)$, which penalises deviation beyond each target $g_i$.

```python
from quflow_logistics.core import ObjectiveSet
lex = ObjectiveSet.lexicographic("vehicles_used", "distance")
a = lex.key({"vehicles_used": 2, "distance": 900}); b = lex.key({"vehicles_used": 3, "distance": 400})
print(a, b, lex.better(a, b))            # fewer vehicles wins despite longer distance
w = ObjectiveSet.weighted(cost=1.0, co2_kg=0.08)
print(w.breakdown({"cost": 500, "co2_kg": 300, "penalty": 20}))
```

### 2.3 Pareto optimality

Solution $A$ **dominates** $B$ if it is no worse in every objective and strictly better in at least one. The **Pareto front** is the set of non-dominated solutions. Two generators:

* **Weighted-sum sweep.** Finds only *supported* points, those on the convex hull. Gaps can hide non-convex trade-offs.
* **ε-constraint.** $\min f_1$ s.t. $f_2 \le \varepsilon$ for a grid of $\varepsilon$. It finds unsupported points too. In the supply-chain SDK, `pareto_cost_emissions` does this with a **relaxation-first** rule: if the unconstrained optimum already satisfies the budget, it is provably optimal for the constrained problem as well (feasible for a smaller set, optimal for a larger one).

```python
from quflow_logistics.core import non_dominated
pts = [{"cost": 10, "co2": 9}, {"cost": 12, "co2": 5}, {"cost": 15, "co2": 6}, {"cost": 20, "co2": 2}]
print(non_dominated(pts, ["cost", "co2"]))     # [0, 1, 3]; point 2 is dominated by point 1
```

---

## 3. Independent verification — the most important habit

A solver can have bugs. A plan reported "feasible" by the code that produced it proves nothing. QuFlow therefore keeps **two implementations** of every timing and load rule:

* `routing/evaluate.py` — fast, used inside the search.
* `routing/verify.py` — independent, built from the raw problem objects. It is used for every reported plan, manual edit or external plan.

The orchestrator also **cross-checks** solver metrics against verifier metrics (`solver_report["verifier_cross_check"]`). Any difference is a defect signal.

```python
from quflow_logistics.benchmark import random_instance
from quflow_logistics.routing import solve, verify
p = random_instance(12, 3, "vrptw", seed=3)
s = solve(p, time_limit=None, max_iterations=80, seed=1)
print(s.status, s.solver_report["verifier_cross_check"])
broken = {k: list(v) for k, v in s.routes.items()}
k = next(k for k, v in broken.items() if v); broken[k] = broken[k][::-1]   # reverse one route
v = verify(p, broken)
print("reversed route feasible?", v["feasible"], [h["constraint"] for h in v["hard_violations"]][:3])
```

---

## 4. Travel data and geospatial foundations

### 4.1 Why straight-line distance is not road distance

The great-circle (haversine) distance:

$$d = 2R\arcsin\sqrt{\sin^2\tfrac{\Delta\phi}{2} + \cos\phi_1\cos\phi_2\sin^2\tfrac{\Delta\lambda}{2}},\qquad R \approx 6371\,\text{km}.$$

Road distance is typically longer because of the network topology, one-way streets, restrictions and water bodies. A **detour factor** (for example 1.3) is a crude correction. `HaversineProvider` is therefore marked `approximate`, and solutions built on it receive status `approximate`.

### 4.2 Providers

The solver asks a `TravelProvider` for $(d, t)$ matrices per vehicle **profile**:

| Provider | Data source | Approximate |
|---|---|---|
| `EuclideanProvider` | benchmark geometry (TSPLIB `nint` rounding available) | — |
| `MatrixProvider` | customer matrices (asymmetric allowed) | — |
| `OSRMProvider` / `GraphHopperProvider` / `ValhallaProvider` | road networks | — |
| `ClosureAwareProvider` | road closures and congestion factors | — |
| `CachedProvider` | memoisation | — |

Road providers are never used for sea or air navigation.

### 4.3 Time-dependent travel

$t_{ij}(\theta) = t_{ij}\,f(\theta)$, with $f$ piecewise constant by **leg departure time** $\theta$ (e.g. peak $\times 1.4$). Piecewise-constant factors can violate the FIFO property (leaving later never means arriving earlier). This is documented, and the evaluator and verifier implement the same rule.

```python
from quflow_logistics.routing import Location, Job, Vehicle, RoutingProblem, solve
p = RoutingProblem("td", [Location("D", 0, 0), Location("a", 100, 0)], [Vehicle("v", "D")],
                   [Job("j", "a", time_windows=[(0, 150)])])
print(solve(p).feasible)                    # free flow: arrives at 100
p.travel_time_profile = [(0, 50, 2.0)]      # departing in [0, 50) doubles travel time
print(solve(p).feasible)                    # arrival 200 > 150: infeasible (hard window)
```

---

## 5. Heuristics and metaheuristics

### 5.1 Constructive heuristics

* **Nearest neighbour.** Repeatedly append the nearest feasible request. Fast and myopic.
* **Clarke–Wright savings (1964).** Start with one route per customer. Merging the route ending at $i$ with the route starting at $j$ saves $s_{ij} = d_{i0} + d_{0j} - d_{ij}$. Merge in decreasing order of savings while feasible.
* **Sweep (Gillett & Miller 1974).** Sort customers by polar angle around the depot and cut routes when capacity or time is exhausted.

### 5.2 Insertion and regret

The cost of inserting request $r$ at position $p$ of route $k$ is $\Delta_{rkp} = \mathcal{K}(\text{route}') - \mathcal{K}(\text{route})$. With best insertion $\Delta^{(1)}_r$ and second best $\Delta^{(2)}_r$ (on other vehicles), **regret-2** inserts the request with the largest $\Delta^{(2)}_r - \Delta^{(1)}_r$ first: the one we would regret postponing. Pickup–delivery requests are inserted as **pairs** (pickup position $i \le$ delivery position $j$).

### 5.3 Adaptive Large Neighbourhood Search (Ropke & Pisinger 2006)

Loop:
1. **Destroy** — remove $q$ requests using random, worst (largest removal saving), related/Shaw (close in space and time) or route removal.
2. **Repair** — greedy or regret insertion.
3. **Accept** with simulated annealing: always if better, otherwise with probability $e^{-\Delta/T}$, where $T$ decays geometrically, $T = T_0\cdot 0.002^{\text{progress}}$, and $T_0 = 0.05\cdot\text{cost}/\ln 2/\sqrt{n}$ makes a 5 % worse move initially acceptable about half the time.
4. **Adapt** operator weights by success: $w \leftarrow 0.8w + 0.2\cdot\text{score}$.
5. **Polish** improvements with intra-route 2-opt and or-opt.

**Reproducibility:** with `time_limit=None` and `max_iterations=N`, results are identical for a given seed.

```python
from quflow_logistics.benchmark import random_instance
from quflow_logistics.routing import compare
p = random_instance(25, 5, "cvrp", seed=2)
res = compare(p, ["nearest_neighbour", "savings", "sweep", "alns"], time_limit=None, max_iterations=150)
for r in res["rows"]:
    print(r["solver"], r["status"], round(r["distance"], 1))
```

### 5.4 Exact DP for tiny routing instances

For ≤ 8 requests the exact solver computes, for each vehicle $k$ and subset $S$, the best feasible route by enumerating permutations (pickup before delivery). It then enumerates request→vehicle assignments, allowing "unserved" with a large penalty. It is exhaustive, so its status is `proven_optimal`. If any mandatory request remains unserved in the optimum, no complete plan exists, so the status is `infeasible` and the best partial plan is shown for diagnosis.

---

## 6. QUBO and Ising theory for logistics

### 6.1 Definitions

A QUBO minimises $E(x) = \sum_i h_i x_i + \sum_{i<j} J_{ij}x_ix_j + c$ over $x\in\{0,1\}^n$. Substituting $x_i = (1-s_i)/2$ gives an **Ising** model over spins $s_i\in\{-1,+1\}$:

$$E(s) = \sum_i h'_i s_i + \sum_{i<j} J'_{ij}s_is_j + c',\quad J'_{ij} = \tfrac{J_{ij}}{4},\; h'_i = -\tfrac{h_i}{2} - \sum_{j} \tfrac{J_{ij}}{4},\; c' = c + \sum_i \tfrac{h_i}{2} + \sum_{i<j}\tfrac{J_{ij}}{4}.$$

`QUBO.to_ising()` implements this, and the tests check that energies agree on every assignment.

### 6.2 Constraint penalties

* **Exactly one** of a set: $A(1-\sum_k x_k)^2 = A\big(1 - \sum_k x_k + 2\sum_{k<l} x_kx_l\big)$ (using $x^2 = x$). It is zero iff exactly one variable is 1.
* **At most one:** $A\sum_{k<l}x_kx_l$.
* **Implication** $y \Rightarrow z$: $A\,y(1-z)$.

**Choosing $A$.** The penalty must exceed the largest objective gain obtainable by breaking the constraint. For TSP, removing a city from the tour saves at most $2\max d$ while breaking a row and a column constraint, so $A = 2\max d$ suffices. For assignments, $A = 2\max|c| + 1$. Too large an $A$ flattens the energy landscape and hurts annealers. Every penalty and its rule is recorded in `Formulation.report()`.

### 6.3 TSP position encoding (Lucas 2014)

$x_{i,p}=1$ iff stop $i$ is visited at position $p$:

$$E = A\sum_i\Big(1-\sum_p x_{ip}\Big)^2 + A\sum_p\Big(1-\sum_i x_{ip}\Big)^2 + \sum_{p}\sum_{i\neq j} d_{ij}\,x_{ip}x_{j,p+1} + \sum_i d_{0i}x_{i,1} + \sum_i d_{i0}x_{i,n}.$$

$n$ stops need $n^2$ binaries, so 8 stops already need 64 densely coupled variables. Time windows and capacities are *not* encoded, so decoded tours must be re-verified classically.

```python
import math, itertools
from quflow_logistics.quantum import tsp_formulation, ExactSampler, estimate_resources
pts = [(0, 0), (1, 0), (1, 1), (0, 1)]
d = [[math.dist(a, b) for b in pts] for a in pts]
f = tsp_formulation(d, [1, 2, 3], 0, 0)
x, e = ExactSampler().sample(f.qubo).best
print(f.decoder(x), "energy =", round(e, 6))      # valid tour, energy 4.0 = optimal tour length
print(f.report()["penalties"], estimate_resources(f)["qaoa"]["rzz_gates"])
```

### 6.4 Samplers and honesty

* `ExactSampler` — enumeration (≤ 22 variables): ground truth.
* `SimulatedAnnealingSampler` — single-flip Metropolis with a geometric $\beta$ schedule from $\ln 2/\max|\Delta|$ to $\ln 100/\min|c|$. It is labelled **quantum-inspired classical, not quantum hardware**.
* `DimodSampler` / `QAOASampler` — optional adapters (D-Wave Ocean, Qiskit).

QAOA prepares $|\gamma,\beta\rangle = \prod_{l} e^{-i\beta_l H_M}e^{-i\gamma_l H_C}|+\rangle^{\otimes n}$ with cost Hamiltonian $H_C$ from the Ising model and mixer $H_M=\sum X_i$. Per layer it needs one $R_{ZZ}$ per coupler (`estimate_resources` counts them *before* transpilation).

### 6.5 Fair benchmarking rules

1. Compare the **same** formulation, constraints and quality requirement.
2. Report encode, queue, execute, decode, repair and verify times, plus the classical end-to-end time.
3. Report the feasibility rate (valid-sample fraction) and the spread across runs.
4. One favourable instance proves nothing; never claim quantum advantage.

`quantum.run_experiment` returns all of these fields.

---

## 7. Hybrid orchestration

`HybridOptimizer.solve` executes and logs 15 steps: receive → validate → classify → analyse → identify constraints → candidate algorithms → classical baseline → quantum suitability → decompose → execute → decode → repair → verify → compare → return.

The classical result is always computed first. The quantum path runs only if a backend is configured **and** a sub-problem fits the size budget; otherwise the log records why it was skipped.

```python
from quflow_logistics.orchestration import HybridOptimizer
from quflow_logistics.benchmark import random_instance
p = random_instance(10, 2, "cvrp", seed=4)
r = HybridOptimizer(classical_baseline="auto", quantum_backend="optional").solve(p, max_iterations=60)
for s in r.solver_report["workflow"]:
    print(s["step"], s["name"], s["detail"] if s["name"] in ("quantum_suitability", "verify") else "")
```

Large instances are **decomposed** (cluster-first, route-second with k-means) and then globally polished.

---

## 8. Simulation and uncertainty

Optimisation decides, simulation evaluates. Outputs are always labelled `SIMULATED`.

* **Lognormal travel noise** with mean 1 and coefficient of variation $c$: $\sigma^2 = \ln(1+c^2)$, $\mu = -\sigma^2/2$.
* **Monte Carlo** estimates $P(\text{all on time})$, expected lateness and the p95 end time.
* **Candidate selection** (`evaluate_candidates`): optimise several plans, verify them, simulate them, then recommend by reliability. The optimisation figures and the simulated figures stay side by side and are never merged.
* **Discrete-event simulation** (ports) uses Poisson arrivals and FCFS servers. A model is only a "digital twin" when synchronised with validated live data, so the flag `synchronised_with_live_data` is `False`.

```python
from quflow_logistics.benchmark import random_instance
from quflow_logistics.routing import solve, simulate
p = random_instance(10, 3, "vrptw", seed=2)
s = solve(p, time_limit=None, max_iterations=60)
for cv in (0.05, 0.3, 0.6):
    print(cv, simulate(p, s.routes, s.departures, runs=200, travel_cv=cv)["p_all_on_time"])
```

---

## 9. Governance, APIs and the decision lifecycle

1. **Recommendation, not execution.** Replans are `pending_approval`; approvals are role-based; infeasible plans cannot be approved.
2. **Audit.** Records form a SHA-256 hash chain ($h_k = H(\text{record}_k \,\|\, h_{k-1})$), so tampering breaks verification.
3. **Tenancy and RBAC.** Every store is keyed by organisation. Roles run viewer < planner < dispatcher < manager < admin.
4. **API keys** are stored as salted hashes and can be rotated.
5. **Data minimisation.** Before any external (e.g. quantum cloud) call, only anonymous indices and coefficients leave the tenant.
6. **Provenance** on every result: model fingerprint (SHA-256 of the canonical JSON), solver, parameters, data sources, versions and timestamp.

```python
from quflow_logistics.governance import KeyStore, Principal, Audit
ks = KeyStore(); key = ks.create(Principal("acme", "ana", "planner"))
print(ks.authenticate(key).role)
a = Audit(); a.log(None, "plan_approved", {"v": 2}); a.log(None, "rollback", {"v": 1})
print(a.verify()); a.records[0]["detail"]["v"] = 99; print(a.verify())    # True, then False
```

---

# PART II — THE TWENTY LOGISTICS DOMAINS

> **Lab map.** Labs 1–50 cover Part I foundations and labs 51–100 cover QUBO/hybrid. Domain *k* (1–20) owns labs $101 + 40(k-1)$ to $140 + 40(k-1)$. Labs 901–1000 cover the four specialised SDKs, the platform and the capstones.

## 10. Domain 1 — Vehicle routing and route optimisation (Labs 101–140)

### 10.1 Decisions

Which vehicle serves which request, in which order, starting when, so that capacity, time windows, compatibility, driver rules and energy hold, while cost, distance, lateness or emissions are minimised.

### 10.2 Formal model (CVRPTW, three-index flow form)

Variables $x_{ijk}\in\{0,1\}$ (vehicle $k$ travels $i\to j$), $s_{ik}\ge 0$ (service start), $L_{ik}$ (load).

$$\min \sum_k\sum_{i,j} c_{ij}x_{ijk}$$

subject to:

* **Visit once:** $\sum_k\sum_j x_{ijk} = 1$ for every customer $i$.
* **Flow conservation:** $\sum_i x_{ihk} = \sum_j x_{hjk}$ for every $h$ and $k$.
* **Leave the depot at most once:** $\sum_j x_{0jk} \le 1$.
* **Timing:** $s_{jk} \ge s_{ik} + \tau_i + t_{ij} - M(1-x_{ijk})$, with $a_i \le s_{ik} \le b_i$.
* **Load:** $L_{jk} \ge L_{ik} + q_j - Q_k(1-x_{ijk})$, with $0\le L_{ik}\le Q_k$.

The big-M timing constraints also eliminate subtours (Miller–Tucker–Zemlin style).

**Variants supported:**

| Variant | Model change |
|---|---|
| Multi-dimensional capacity | vector $q$ |
| Multiple windows per stop | chosen window per stop |
| Pickups | load rises at the stop |
| Shipments (PDP) | precedence $s_p<s_d$, same vehicle, ride time |
| Open routes | no return arc |
| Multi-depot | different starts |
| Heterogeneous fleet | per-vehicle capacity and costs |
| Driver rules | break insertion |
| Energy | SoC never below its minimum |
| Temperature | intersection of required ranges must overlap the vehicle body |
| Segregation | incompatible cargo classes never share a vehicle |
| Zones | geofences |
| Time dependence | factor by departure time |

### 10.3 Timing semantics (exact rule used by both evaluator and verifier)

1. Arrival is departure plus travel (and any inserted breaks).
2. Service starts at $\max(\text{arrival}, a)$ of the first window whose end ≥ arrival. If none exists, the plan is infeasible (hard) or late by arrival − last end (soft).
3. Without driving rules, the departure is postponed by the **forward time slack** (Savelsbergh 1992). Let $W_i$ be the waiting accumulated at stops up to $i$ and $b_i - s_i$ the window slack. Then $F = \min_i (W_i + b_i - s_i)$, and departing $\min(F, W_{\text{total}})$ later removes avoidable waiting without delaying the end.

### 10.4 Worked example: heterogeneous fleet, windows, skills, explanation

```python
from quflow_logistics.routing import Location, Job, Vehicle, RoutingProblem, solve, classify
from quflow_logistics.geo import EuclideanProvider
locs = [Location("D", 0, 0, kind="depot")] + [Location(f"c{i}", 10 * i, (i % 3) * 8) for i in range(1, 9)]
jobs = [Job(f"j{i}", f"c{i}", demand={"weight": 20 + 5 * i}, service_time=5,
            time_windows=[(0, 120)] if i % 2 else [(30, 200)]) for i in range(1, 9)]
jobs[0].required_skills = ["tail_lift"]
fleet = [Vehicle("small", "D", capacity={"weight": 120}, cost_per_km=0.6, skills=["tail_lift"]),
         Vehicle("large", "D", capacity={"weight": 300}, cost_per_km=1.1, fixed_cost=0.05)]
p = RoutingProblem("hf-vrptw", locs, fleet, jobs, travel=EuclideanProvider(speed=1.0))
print(classify(p)["primary"], classify(p)["variants"])
s = solve(p, time_limit=None, max_iterations=150, seed=2)
print(s.status, s.routes)
for r in s.explanation["routes"]:
    print(r["vehicle"], r["capacity_utilisation"], r["binding_constraints"])
```

### 10.5 Pitfalls and guardrails

* **Straight-line distance.** Routes built on it are `approximate` and not for dispatch.
* **Over-constrained instances.** When jobs are unserved, read `explanation["unassigned"]`. It states whether a job is impossible even on an empty route (data error) or only jointly infeasible (fleet or time shortage).
* **Softening a window** is a commercial decision with a price; locked constraints cannot be softened.

## 11. Domain 2 — Fleet allocation and scheduling (Labs 141–180)

### 11.1 Integrated allocation

Vehicle allocation cannot be optimised apart from routes, drivers and maintenance. The SDK solves:

$$\min_{\text{routes}, \text{driver map}} \text{cost}(\text{routes})\quad\text{s.t.}\quad \text{routes feasible},\; \text{vehicle eligible},\; \text{driver}(k)\text{ eligible and covers route } k.$$

It works in three steps:
1. **Eligibility** — status, reserve, maintenance windows, availability and drivers, each with reasons.
2. **Joint routing** — decides vehicle–job allocation and sequencing together.
3. **Driver staffing** — a **minimum-cost bipartite assignment** (Hungarian algorithm, $O(n^2m)$). Driver $d$ can staff route $k$ only if licence, depot, qualification and shift coverage hold. Unstaffed vehicles are excluded and the plan is re-optimised.

### 11.2 Hungarian algorithm (why it is exact)

The assignment LP $\min\sum c_{ij}y_{ij}$, with each row and column assigned once, has a totally unimodular constraint matrix. Its LP optimum is therefore integral. The Hungarian method maintains dual potentials $u_i + v_j \le c_{ij}$ and augments along zero-reduced-cost paths until all rows are matched; complementary slackness then proves optimality.

### 11.3 Fleet sizing with reserve

Use the lexicographic objective (vehicles, cost) to get $n^*$ required vehicles. The recommended fleet is $\lceil n^*/(1-\rho)\rceil$ for reserve fraction $\rho$. Maximum utilisation is **not** the only goal; spare vehicles absorb breakdowns.

```python
from quflow_fleet_routing import Fleet, FleetVehicle, Driver, Depot, FleetJob, allocate, fleet_sizing
from quflow_logistics.routing import Location
from quflow_logistics.geo import EuclideanProvider
locs = [Location("D", 0, 0)] + [Location(f"c{i}", 1000 * i, 300 * (i % 4)) for i in range(1, 9)]
fleet = Fleet([FleetVehicle("van1", "van", "dep", {"weight": 500}),
               FleetVehicle("van2", "van", "dep", {"weight": 500}, status="under_maintenance"),
               FleetVehicle("reefer", "refrigerated_truck", "dep", {"weight": 2000}, equipment=["refrigerated"],
                            temperature_range=(-20, 8), required_licence="C")],
              [Driver("d1", "dep", ["B"], (0, 86400)), Driver("d2", "dep", ["B", "C"], (0, 86400))], [Depot("dep", "D")])
jobs = [FleetJob(f"j{i}", f"c{i}", {"weight": 90}) for i in range(1, 8)] + \
       [FleetJob("cold", "c8", {"weight": 100}, equipment=["refrigerated"], temperature_range=(2, 6))]
r = allocate(fleet, jobs, locs, EuclideanProvider(speed=10), time_limit=None, max_iterations=80)
print(r["feasible"], r["drivers"]["assignment"], r["eligibility"]["van2"]["reasons"])
print(fleet_sizing(fleet, jobs, locs, EuclideanProvider(speed=10), reserve_fraction=0.2,
                   time_limit=None, max_iterations=60)["recommended_fleet_with_reserve"])
```

## 12. Domain 3 — Cargo loading and packing (Labs 181–220)

### 12.1 Vector bin packing

Items $i$ have sizes $w_{id}$ in dimensions $d$ (weight, volume, pallets…); bins $b$ have capacities $W_{bd}$.

**Lower bound:** $LB = \max_d\lceil\sum_i w_{id}/W_d\rceil$. A packing that reaches $LB$ is **proven optimal**.

**Heuristics:**
* **FFD** — sort by normalised size and place in the first bin that fits.
* **BFD** — place in the bin with the least slack after placing.

**Exact assignment MILP:** $\min\sum_b c_bu_b$ subject to $\sum_b x_{ib}=1$, $\sum_i w_{id}x_{ib}\le W_{bd}u_b$, and symmetry breaking $u_b \le u_{b-1}$. Segregation and temperature incompatibilities become pair cuts $x_{ib}+x_{jb}\le 1$.

**Knapsack DP:** $V[c] = \max(V[c], V[c-w_i]+v_i)$, iterating $c$ downwards. It is exact on integer sizes.

### 12.2 Three-dimensional loading with load safety

**Extreme-point heuristic** (Crainic, Perboli & Tadei 2008): candidate positions are generated from the corners of placed boxes. Boxes are loaded in reverse delivery order (last stop deepest), largest first. The independent verifier re-checks:

* bounds and overlaps
* allowed orientations
* support area $\ge \alpha$ of the base
* fragility — nothing on top
* stacking — the top load, propagated downwards in proportion to contact area, must not exceed `max_top_load`
* payload
* longitudinal and lateral centre-of-gravity window
* **axle loads** — two-axle beam: $R_r = W(x_g - x_f)/(x_r - x_f)$, $R_f = W - R_r$
* unloading access (LIFO) and segregation

**Boundary:** this is a road/container planning aid. Aircraft weight-and-balance/ULD planning and vessel stowage/stability require certified systems.

```python
from quflow_logistics.packing import Item, BinType, PackingProblem, pack, pack_exact, Box, Container, plan_load
items = [Item(f"i{k}", {"weight": w, "volume": v}) for k, (w, v) in enumerate([(40, 9), (35, 8), (30, 12), (25, 5), (20, 7), (15, 3)])]
p = PackingProblem(items, [BinType("truck", {"weight": 80, "volume": 25})])
print(pack(p)["bins_used"], pack(p)["lower_bound"], pack_exact(p)["status"])
c = Container("van", 4.0, 2.0, 2.0, 1500, cog_x_range=(0.2, 0.8), front_axle_x=0.3, rear_axle_x=3.6,
              front_axle_limit=900, rear_axle_limit=900)
boxes = [Box(f"b{k}", 1.0, 1.0, 1.0, 150, stop=1 + k % 3, max_top_load=400) for k in range(8)]
r = plan_load(boxes, c)
print(r["status"], r["verification"]["axle_payload_shares"], r["verification"]["violations"][:2])
```

## 13. Domain 4 — Aircraft scheduling (Labs 221–260)

### 13.1 Three planning levels (do not confuse them)

1. **Timetable / slot assignment** (strategic). Departure times under airport hourly capacities and connection windows.
2. **Fleet assignment** (type level). Cyclic time–space network (Hane et al. 1995):
   * flight arcs $x_{fk}$ and ground arcs $y$;
   * node balance $\sum \text{in} = \sum \text{out}$;
   * aircraft needed = ground arcs wrapping midnight + flights spanning the wrap, $\le N_k$;
   * cost $\sum c_{fk}x_{fk}$.
3. **Tail assignment** (registration level). Connection network: source → flight → flight → sink per aircraft.
   * a connection $f\to g$ exists iff $\text{dest}_f = \text{orig}_g$ and $\text{dep}_g \ge \text{arr}_f + \text{turn}$;
   * maintenance windows are forbidden overlaps;
   * the objective is aircraft used first, then idle time.

Day-of-operation **recovery** is distinct (Domain 20).

### 13.2 Feasibility rules verified independently

Type compatibility, range, seats, airport compatibility, curfews (local time via the UTC offset), location continuity, minimum turnaround (airport override, otherwise type), maintenance window overlap and location, and committed assignments. Airworthiness and release to service are **not** decided by the SDK.

```python
from quflow_aviation import Airport, AircraftType, Aircraft, Flight, MaintenanceSlot, Schedule, assign_aircraft, verify_rotations
aps = [Airport("NBO", 180), Airport("MBA", 180), Airport("KIS", 180)]
types = [AircraftType("E190", "E-Jet", 100, min_turnaround=35)]
acs = [Aircraft("5Y-A", "E190", 0, "NBO"), Aircraft("5Y-B", "E190", 0, "NBO")]
fl = [Flight("F1", "NBO", "MBA", 360, 420, ["E190"]), Flight("F2", "MBA", "NBO", 460, 520, ["E190"]),
      Flight("F3", "NBO", "KIS", 600, 655, ["E190"]), Flight("F4", "KIS", "NBO", 700, 755, ["E190"])]
s = Schedule(aps, types, acs, fl, [MaintenanceSlot("A-check", "5Y-B", "NBO", 300, 900)])
r = assign_aircraft(s)
print(r["status"], r["method"], r["rotations"])
bad = verify_rotations(s, {"F1": "5Y-B", "F2": "5Y-B", "F3": "5Y-A", "F4": "5Y-A"})
print([v["constraint"] for v in bad["hard_violations"]])
```

## 14. Domain 5 — Crew scheduling and rostering (Labs 261–300)

### 14.1 Four distinct problems

* **Pairing** — sequences of duties from a base back to the base.
* **Rostering** — pairings assigned to named crew.
* **Crew-to-flight assignment** — derived from the roster.
* **Crew recovery** — after disruption, with reserves.

### 14.2 Rule engine (configurable, versioned, jurisdiction-scoped)

A `RuleSet` holds:
* an id, version, jurisdiction, effective dates and source references;
* an FDP table (local report time × sectors → limit);
* minimum rest (home and away);
* rolling cumulative flight-time limits;
* consecutive duties, MCT and sector limits.

Operator overlays may only be **stricter**; `with_overlay` raises otherwise. The shipped `ILLUSTRATIVE_RULESET` is placeholder data, *not a regulation*.

**FDP check:** $\text{FDP} = \text{release} - \text{post-flight} - \text{report} \le \text{table}(\text{local report}, \text{sectors})$.
**Rest:** $\text{report}_{k+1} - \text{release}_k \ge \text{min rest}$.
**Cumulative:** $\sum_{\text{duties in window}} \text{flight minutes} \le \text{limit}$.

### 14.3 Pairing by set partitioning

Generate legal duties by DFS over connections, then pairings (base return, rest), and solve

$$\min\sum_p c_p y_p\quad\text{s.t.}\quad\sum_{p\ni f} y_p + u_f = 1\;\forall f,\quad y\in\{0,1\},$$

where $u_f$ is the uncovered slack with a large penalty. At scale the column pool is generated by **column generation** (the pricing problem is a resource-constrained shortest path) — specified for the roadmap.

```python
from quflow_aviation import ILLUSTRATIVE_RULESET, CrewMember, solve_pairing, roster, Airport, AircraftType, Aircraft, Flight, Schedule
s = Schedule([Airport("NBO", 180), Airport("MBA", 180)], [AircraftType("E190", "E-Jet", 100)],
             [Aircraft("5Y-A", "E190", 0, "NBO")],
             [Flight("F1", "NBO", "MBA", 360, 420, ["E190"]), Flight("F2", "MBA", "NBO", 460, 520, ["E190"]),
              Flight("F3", "NBO", "MBA", 560, 620, ["E190"]), Flight("F4", "MBA", "NBO", 660, 720, ["E190"])])
p = solve_pairing(s, ILLUSTRATIVE_RULESET, ["NBO"])
print(p["status"], [x.flights for x in p["pairings"]], p["illustrative_rules"])
crew = [CrewMember("cpt1", "CPT", "NBO", ["E190"]), CrewMember("fo1", "FO", "NBO", ["E190"])]
print(roster(s, ILLUSTRATIVE_RULESET, p["pairings"], crew)["roster"])
strict = ILLUSTRATIVE_RULESET.with_overlay("operator-A", min_rest_min=720)
print(strict.ref(), strict.min_rest_min)
```

## 15. Domain 6 — Aircraft maintenance scheduling (Labs 301–340)

### 15.1 Model

Each task has an aircraft, a duration, a window $[e, \ell]$, a station, a technician need and a parts-ready time. The resources are hangars per station and a technician pool per station. A task can only be placed inside a **ground gap** of the aircraft's rotation at that station.

Placement uses earliest feasible start inside a gap: $s\ge\max(e, \text{gap start}, \text{parts ready})$ and $s+\text{dur}\le\min(\text{gap end},\ell)$, with hangar and technician usage within capacity at every 30-minute step.

Unplaceable tasks are **escalated** with a reason. They are never silently deferred. The maintenance–flight interaction is two-way:
* rotations forbid flights during maintenance windows and require the aircraft at the station;
* recovery never moves required maintenance.

### 15.2 Authority boundary

Airworthiness determination and release to service remain with authorised personnel and approved maintenance systems. The SDK plans slots; it does not certify anything.

```python
from quflow_aviation import (Airport, AircraftType, Aircraft, Flight, Schedule, assign_aircraft, ground_gaps,
                             MaintenanceTask, schedule_maintenance)
s = Schedule([Airport("NBO", 180), Airport("MBA", 180)], [AircraftType("E190", "E-Jet", 100)],
             [Aircraft("5Y-A", "E190", 0, "NBO"), Aircraft("5Y-B", "E190", 0, "NBO")],
             [Flight("F1", "NBO", "MBA", 360, 420, ["E190"]), Flight("F2", "MBA", "NBO", 460, 520, ["E190"])])
rot = assign_aircraft(s)["rotations"]
gaps = ground_gaps(s, rot)
tasks = [MaintenanceTask("weekly", "5Y-B", 240, 0, 1440, "NBO", 3),
         MaintenanceTask("engine", "5Y-A", 600, 0, 700, "NBO", 6, parts_ready_at=200)]
r = schedule_maintenance(tasks, gaps, {"NBO": 1}, {"NBO": 8})
print(r["plan"], r["unplaced"], r["authority_note"])
```

## 16. Domain 7 — Airport ground operations (Labs 341–380)

### 16.1 Stand allocation (interval assignment with compatibility)

$y_{ts}=1$ if turn $t$ uses stand $s$. The model requires:
* one stand per turn (or unassigned at high penalty);
* compatibility: size class ≤ stand maximum, international/domestic, closures;
* no two overlapping turns (with buffer) on one stand: $y_{as}+y_{bs}\le 1$;
* objective: remote and non-preferred penalties.

For identical stands, interval scheduling by start time is optimal. With compatibility, MILP is used when small and greedy best-fit otherwise. Stand allocation is **not** runway or ATC clearance.

### 16.2 Turnaround as an RCPSP

Tasks (deboarding, unloading, cleaning, catering, fuelling, loading, boarding, door close) have durations, precedence, resources (teams and GSE) and *no-overlap* pairs, such as fuelling vs boarding where procedures forbid it.

**Serial schedule generation:** take tasks in order of longest remaining path; each starts at the earliest time that respects predecessors, capacities and no-overlap. The **critical path** is the chain whose delay delays readiness.

### 16.3 A-CDM-style milestones

* Best in-block estimate: actual > estimated > scheduled.
* $\text{TOBT}=\max(\text{SOBT}, \text{in-block}+\text{MTT})$; $\text{TSAT}=\max(\text{TOBT}, \text{CTOT}-\text{taxi})$.
* Alerts fire for stale or missing updates and CTOT conflicts.
* QuFlow supports A-CDM processes but is not an official implementation.

```python
from quflow_aviation import GroundTask, schedule_turnaround, Stand, Turn, allocate_stands, MilestoneTimeline
tasks = [GroundTask("deboard", 10), GroundTask("unload", 15, ["deboard"], "loaders"),
         GroundTask("clean", 15, ["deboard"], "cleaners"), GroundTask("cater", 12, ["deboard"]),
         GroundTask("fuel", 15, ["deboard"], no_overlap_with=["board"]), GroundTask("load", 15, ["unload"], "loaders"),
         GroundTask("board", 20, ["clean", "cater"]), GroundTask("close", 3, ["board", "load", "fuel"])]
t = schedule_turnaround(tasks, {"loaders": 1, "cleaners": 1}, in_block=0, target_off_block=45)
print(t["turnaround_min"], t["critical_path"], t["delay_vs_target_min"])
r = allocate_stands([Turn("T1", "C", 0, 60), Turn("T2", "C", 30, 80), Turn("T3", "E", 40, 120)],
                    [Stand("A1", "C"), Stand("A2", "E"), Stand("R9", "E", contact=False)])
print(r["assignment"], r["remote_turns"])
m = MilestoneTimeline("KQ100", sibt=600, sobt=650, mtt=40, ctot=700)
m.update("eibt", 640, 590)
print(m.compute(now=630))
```

## 17. Domain 8 — Shipping-route and speed optimisation (Labs 381–420)

### 17.1 Speed–fuel physics (estimate)

Hourly consumption follows approximately the **cube law** $F_h(v) = F_{ref}(v/v_{ref})^3$. Fuel per distance therefore scales with $v^2$: slowing from 18 kn to 12 kn cuts per-mile fuel by about $(12/18)^2 \approx 0.44$.

**Just-in-time arrival:** if the berth is ready at time $T$, then
$$v^\* = \text{clip}\Big(\frac{D}{T - t_0},\,v_{min},\,v_{max}\Big).$$
Compare against full speed plus anchorage waiting at burn rate $F_{anch}$. The saving is an **estimate**. It is a recommendation for the shipping line or master, **not a navigational instruction**, and weather routing needs authoritative met-ocean data.

```python
from quflow_maritime import jit_arrival
r = jit_arrival(distance_nm=240, now_h=0, berth_ready_h=24, v_min_kn=10, v_max_kn=18,
                fuel_t_per_day_at_vref=60, v_ref_kn=16, anchorage_t_per_day=3)
print(round(r["recommended_speed_kn"], 2), round(r["estimated_fuel_saving_t"], 2), r["kind"])
```

Multi-port sequencing uses the routing engine with a sea-distance `MatrixProvider` (port-call windows as time windows).

## 18. Domain 9 — Port operations and berth allocation (Labs 421–460)

### 18.1 Integrated continuous berth + quay-crane allocation

For each vessel choose position $x_v$, start $s_v$ and cranes $c_v$:

* **quay and depth:** $0\le x_v\le Q-L_v$ and $\min\text{depth}[x_v, x_v+L_v]\ge \text{draft}_v+\text{UKC}$;
* **arrival:** $s_v\ge\text{ETA}_v$, within tidal windows;
* **handling time:** $h_v(c)=\lceil M_v/(c\,\rho)\rceil$;
* **no overlap:** space–time rectangles separated by gap $g$;
* **crane pool:** $\sum_{v\text{ active at }t} c_v\le C$;
* **objective:** $\min\sum_v w_v(s_v+h_v-\text{ETA}_v)$.

**Why integrate?** A berth plan made with a nominal crane count may be infeasible or slow once the crane pool binds. The SDK's integrated planner searches positions, crane counts (including a cap search) and orders, and the tests require it to be no worse than the sequential baseline.

### 18.2 Quay-crane scheduling (non-crossing)

Cranes share one rail, so each crane works a **contiguous** block of bays. Minimising the makespan is a linear partition problem solved exactly by DP:
$$B[c][i]=\min_{j<i}\max\big(B[c-1][j],\ \textstyle\sum_{b=j}^{i-1} m_b\big).$$

### 18.3 Marine services

Each movement needs a pilot qualified for its LOA and tugs whose count and total bollard pull meet the port's table (the defaults are illustrative). Repositioning buffers are added between jobs. Conflicts delay movements, and the delays are reported back to the berth plan.

```python
from quflow_maritime import Quay, Vessel, improve_berth_plan, plan_sequential, quay_crane_schedule
q = Quay(800, [(0, 400, 14.5), (400, 800, 11.0)], cranes=6, crane_rate_mph=25)
vs = [Vessel("MSC-A", 300, 13.0, 0, 2400, max_cranes=4, priority=2), Vessel("CMA-B", 220, 10.0, 60, 1500, max_cranes=3),
      Vessel("FEEDER", 150, 8.0, 90, 600, max_cranes=2), Vessel("VLCS", 350, 15.8, 0, 3000)]
a = improve_berth_plan(vs, q, iterations=40); b = plan_sequential(vs, q)
print(a["metrics"]["weighted_wait_min"], b["metrics"]["weighted_wait_min"], a["unplanned"], a["unplanned_diagnosis"])
print(quay_crane_schedule([40, 10, 60, 30, 50, 20], cranes=3)["crane_ranges"])
```

## 19. Domain 10 — Warehouse picking and storage (Labs 461–500)

### 19.1 Picker routing in a parallel-aisle warehouse

Distance between pick slots in different aisles goes through the front or back cross-aisle:
$$d(p,q)=|x_p-x_q|+\min(y_p+y_q,\;(L-y_p)+(L-y_q)).$$

**Policies:**
* **S-shape (traversal):** traverse every aisle with picks.
* **Optimised:** an exact or ALNS TSP on the aisle-distance matrix via the shared routing engine.

### 19.2 Slotting and batching

* **COI slotting** (cube-per-order index): the highest picks per slot used go to the slots nearest the depot.
* **Seed batching:** start with the largest order, then add orders that share the most aisles, within a line-capacity limit.
* **Dock doors:** interval assignment by door type.
* **Labour:** balanced allocation by trained zones. This is a workload planning aid, not an individual performance measure.

```python
from quflow_logistics.domains.warehouse import Layout, compare_picking_policies, slotting, batch_orders
lay = Layout(aisles=8, depth=20)
picks = [(0, 18), (2, 3), (2, 15), (5, 7), (7, 1), (6, 19)]
c = compare_picking_policies(lay, picks)
print(c["s_shape"]["length"], c["optimised"]["length"], round(c["saving_fraction"], 3))
print(slotting(lay, {"A": 120, "B": 40, "C": 5})["assignment"])
```

## 20. Domain 11 — Last-mile delivery (Labs 501–540)

### 20.1 Dynamic VRP

Requests and disruptions arrive over time. Each event triggers:
1. build the **residual problem** at time $t$ — completed stops removed, vehicles start from their current positions, shipments already on board pinned to their vehicle as deliveries, unavailable vehicles removed, new jobs added, cancellations dropped, travel factors and closures applied;
2. solve it warm-started from the current plan, adding a **stability** term to the objective: $\lambda\cdot\#\{\text{requests whose vehicle changed}\}$;
3. verify;
4. diff against the original plan;
5. hand over for approval.

**Rolling horizon:** every $\Delta$ minutes, optimise the jobs whose windows open within the horizon, keeping earlier assignments as the stability baseline.

```python
from quflow_logistics.benchmark import random_instance
from quflow_logistics.routing import solve, replan, Disruption, Job
p = random_instance(14, 4, "cvrp", seed=7, capacity=200)
plan = solve(p, time_limit=None, max_iterations=80)
used = [k for k, v in plan.routes.items() if v]
d = Disruption(now=0, unavailable_vehicles=[used[0]], new_jobs=[Job("rush", "c3", demand={"load": 2}, priority=10)],
               description="van breakdown + urgent order")
rec = replan(p, plan, d, stability_weight=5.0, max_iterations=60)
print(rec["approval_state"], rec["changes"], rec["impact"]["status"])
```

## 21. Domain 12 — Supply-chain network design (Labs 541–580)

### 21.1 Multi-commodity capacitated network design

$$\min \sum_n F_nz_n + \sum_{l,p}\big(c_l + \tau_l v_p + h_{o(l)} + \pi_{o(l)}^p + \kappa\,e_l\big)f_{lp} + \sum \text{pen}\cdot u$$

subject to:
* source capacity;
* flow conservation at transshipment nodes;
* demand satisfaction (with explicit unmet slack only when a penalty is declared);
* throughput $\le K_nz_n$;
* lane capacity and activation;
* no flow through unopened facilities;
* optional single sourcing, supplier-share limits, minimum sourcing, `max_open`/`min_open` and an emission budget.

**Cost-to-serve.** Trace landed unit cost forward: the cost at node $n$ is the flow-weighted average over inbound lanes of (origin cost + lane cost + tariff + handling).

**Inventory pooling.** Centralising $N$ independent regions reduces safety stock from $\sum_i z\sigma_i\sqrt{L}$ to $z\sqrt{L\sum_i\sigma_i^2}$ (square-root law). It is a trade-off against transport time and cost.

```python
from quflow_supply_chain import Node, Network, Product, Demand, euclid_lanes, solve_network, pareto_cost_emissions, stress_test
nodes = [Node("S1", "supplier", 0, 0, supply_capacity={"P": 800}, unit_price={"P": 10}),
         Node("S2", "supplier", 100, 0, supply_capacity={"P": 800}, unit_price={"P": 12}),
         Node("DC1", "dc", 30, 40, status="candidate", fixed_cost=2000, throughput_capacity=700),
         Node("DC2", "dc", 70, 40, status="candidate", fixed_cost=2500, throughput_capacity=900)]
cust = [Node(f"C{i}", "customer", x, 90) for i, x in enumerate((10, 40, 60, 90))]
net = Network("east-africa-demo", nodes + cust, [], [Product("P", unit_value=20)], [Demand(c.id, "P", 150) for c in cust])
net.lanes = euclid_lanes(net, [(s, d) for s in ("S1", "S2") for d in ("DC1", "DC2")] + [(d, c.id) for d in ("DC1", "DC2") for c in cust], 0.05)
for l in net.lanes: l.emissions_per_unit = l.cost_per_unit * 0.5
r = solve_network(net)
print(r["status"], r["open_facilities"], round(r["cost_breakdown"]["total"], 1))
print(pareto_cost_emissions(net, [1e9, r["verification"]["emissions_estimate"] * 0.9]))
print(stress_test(net, {"close_nodes": ["S1"]}, baseline=r)["cost_increase"])
```

## 22. Domain 13 — Rail scheduling (Labs 581–620)

### 22.1 Headway-feasible sequencing

A train occupies segment $e$ during $[\text{enter}_e, \text{exit}_e)$. Two trains on the same segment must be separated by headway $h$:
$$\text{enter}_b \ge \text{exit}_a + h\ \ \lor\ \ \text{enter}_a\ge\text{exit}_b+h.$$

The disjunction is the source of NP-hardness (job-shop structure). The SDK sequences trains by priority with the earliest feasible departure shift. **Possessions** (maintenance or blockages) are immovable occupations, and the independent verifier checks headway, run times and dwell.

Platform allocation is interval assignment; best-fit is optimal for identical platforms. Rolling-stock circulation uses the same chaining logic as bus vehicle scheduling.

**Safety boundary:** these are planning timetables. Separation is enforced by certified signalling, interlocking and train protection, which QuFlow never replaces.

```python
from quflow_logistics.domains.transport import Train, timetable, retimetable_with_possession, allocate_platforms
trains = [Train("IC-1", ["A-B", "B-C"], [12, 10], 0, {"A-B": 2}, priority=3), Train("RE-7", ["A-B"], [15], 0),
          Train("FR-2", ["A-B", "B-C"], [20, 18], 5)]
print(timetable(trains, headway=3)["departure_delay_min"])
print(retimetable_with_possession(trains, {"B-C": (10, 60)})["departure_delay_min"])
print(allocate_platforms([("IC-1", 0, 10), ("RE-7", 5, 20), ("FR-2", 12, 30)], ["P1", "P2"]))
```

## 23. Domain 14 — Traffic-flow optimisation (Labs 621–660)

### 23.1 Signal timing — Webster (1958)

With flow ratios $y_i=q_i/s_i$, $Y=\sum y_i$ and lost time $L$:
$$C_0=\frac{1.5L+5}{1-Y},\qquad g_i=(C_0-L)\frac{y_i}{Y}.$$
If $Y\to 1$ demand reaches capacity, and retiming cannot fix it.

### 23.2 Traffic assignment — user equilibrium

BPR link cost: $t(v)=t_0\big(1+0.15(v/c)^4\big)$.

**Wardrop equilibrium:** all used paths between an OD pair have equal and minimal cost. MSA iterates
$$v^{k+1}=v^k+\tfrac1k(y^k-v^k),$$
where $y^k$ is the all-or-nothing loading on current shortest paths. Convergence is tracked by the relative gap $(\text{TSTT}-\text{SPTT})/\text{TSTT}$.

Further tools: corridor **green-wave offsets** $o_i = (\sum_{j<i} d_j/v)\bmod C$, incident scenarios (a capacity cut on a link), and advisory emergency pre-emption windows. All require evaluation in simulation and deployment only through certified controllers.

```python
from quflow_logistics.domains.transport import webster, user_equilibrium, green_wave_offsets, incident_scenario
print(webster([600, 450], [1800, 1700]))
links = {("a", "b"): (10, 1000), ("b", "d"): (10, 1000), ("a", "c"): (15, 2000), ("c", "d"): (15, 2000)}
ue = user_equilibrium(["a", "b", "c", "d"], links, {("a", "d"): 2500}, iterations=150)
print({k: round(v) for k, v in ue["flows"].items()}, round(ue["relative_gap"], 4))
print(green_wave_offsets([400, 650, 300], speed_kmh=45, cycle_s=90))
```

## 24. Domain 15 — Public-transport scheduling (Labs 661–700)

### 24.1 Frequency setting — square-root rule

To minimise passenger waiting ($\approx 1/(2f)$ per boarding) plus operating cost under a fleet-hour budget $\sum_r f_rT_r\le B$, the Lagrangian gives
$$f_r\propto\sqrt{D_r/T_r}.$$

### 24.2 Vehicle scheduling

Chain timetabled trips into vehicle blocks; trip $b$ can follow trip $a$ if $\text{arr}_a+\text{turn}+\text{deadhead}\le\text{dep}_b$. With a single depot, greedy chaining by earliest availability gives the minimum fleet under the stated conditions. In general it is a minimum path cover, solvable as bipartite matching.

**Transfer synchronisation:** choose the timetable offset of one line to minimise transfer waiting. Demand forecasting (an input) is separate from timetable optimisation. GTFS import is in `quflow_logistics.data.import_gtfs`.

```python
from quflow_logistics.domains.transport import frequencies, min_fleet_vehicle_schedule, synchronise_transfers
print(frequencies({"trunk": 1200, "feeder": 300}, fleet_hours=24, cycle_time_h={"trunk": 1.6, "feeder": 0.9}))
trips = [("t1", 0, 40, "A", "B"), ("t2", 50, 90, "B", "A"), ("t3", 20, 60, "A", "B"), ("t4", 100, 140, "A", "B")]
print(min_fleet_vehicle_schedule(trips, {}))
print(synchronise_transfers({"L1": [0, 30, 60]}, {"L2": [4, 34, 64]}, [("L1", "L2", 6)], movable="L2"))
```

## 25. Domain 16 — Container allocation (Labs 701–740)

### 25.1 Empty-container repositioning (transportation problem)

$$\min\sum_{ij}c_{ij}x_{ij}+\sum_j \pi u_j\quad\text{s.t.}\quad\sum_jx_{ij}\le S_i,\ \ \sum_ix_{ij}+u_j=D_j,\ x\in\mathbb Z_{\ge0}.$$

The constraint matrix is totally unimodular, so the LP optimum is integral.

**Street-turns:** match an import empty at $i$ directly to an export load at $j$ when
$$\text{saving}=d_{i,\text{depot}}+d_{\text{depot},j}-d_{ij}>0$$
and the container sizes match.

**Yard placement:** place an arriving container on a stack whose top leaves *later* to avoid future rehandles, respecting reefer plugs, hazmat permissions and adjacency segregation.

```python
from quflow_logistics.domains.freight import reposition_empties, street_turns
print(reposition_empties({"MBA": 30, "NBO": 10}, {"KSM": 15, "ELD": 20},
                         {("MBA", "KSM"): 5, ("MBA", "ELD"): 4, ("NBO", "KSM"): 2, ("NBO", "ELD"): 1.5}))
print(street_turns({"imp1": ("A", 40)}, {"exp1": ("B", 40)}, {("A", "D"): 30, ("D", "B"): 25, ("A", "B"): 12}, "D"))
```

## 26. Domain 17 — Cold-chain logistics (Labs 741–780)

### 26.1 Temperature as a hard constraint

A route is temperature-feasible iff $\bigcap_{r\in\text{route}}[\theta^{lo}_r,\theta^{hi}_r]\neq\emptyset$ **and** that interval overlaps the vehicle body's range. Chilled and frozen goods therefore cannot share a single-compartment body. These checks are locked and cannot be softened.

* **Exposure budget:** door-open minutes accumulate over service times; exceeding the budget is a planning alarm.
* **Refrigeration energy estimate:** $E \approx \frac{UA(\theta_{amb}-\theta_{set})}{\text{COP}}\,t + n_{open}e_{open}$.
* **Cold storage:** best-fit allocation of lots to rooms whose *held* range lies within the lot's required range.
* **Traceability:** telemetry temperature excursions are recorded with sources.

**Disclaimer:** an optimisation result never proves product safety or quality; the recorded temperature history is the evidence.

```python
from quflow_logistics.routing import Location, Job, Vehicle, RoutingProblem, solve
from quflow_logistics.domains.freight import cold_chain_exposure, refrigeration_energy_kwh, allocate_cold_storage
locs = [Location("D", 0, 0), Location("a", 10, 0), Location("b", 20, 0)]
p = RoutingProblem("cold", locs, [Vehicle("reefer", "D", skills=["refrigerated"], temperature_range=(-25, 8))],
                   [Job("chilled", "a", service_time=6, required_skills=["refrigerated"], temperature_range=(2, 6)),
                    Job("frozen", "b", service_time=6, required_skills=["refrigerated"], temperature_range=(-22, -18))])
s = solve(p); print(s.feasible, s.unassigned)          # cannot co-load chilled + frozen in one compartment
print(refrigeration_energy_kwh(6, 30, 4, door_openings=12))
print(allocate_cold_storage([("vaccines", 10, (2, 8)), ("fish", 5, (-25, -18))],
                            [("chill", 20, (3, 5)), ("freeze", 10, (-22, -20))]))
```

## 27. Domain 18 — Fuel and energy optimisation (Labs 781–820)

### 27.1 Load- and speed-dependent consumption (estimates)

* **Routing model:** $F=\ell\,(e_0+(e_1-e_0)\lambda)/100$ per leg, with load fraction $\lambda$; $\text{CO}_2 = F\cdot\text{EF}$ (2.68 kg/l is a configurable diesel factor).
* **Speed curve** (illustrative U-shape): $F(v)\propto av^2+bv+c$. The minimum-fuel path can differ from the shortest one (hills, congestion), and a common cruise speed can be chosen to meet a deadline at minimum fuel.
* **EV:** energy per leg is load-dependent; the charging time follows the curve, $t=\int_{E_0}^{E_1}\frac{dE}{\min(P_{charger}, P(\text{SoC}))}$. Partial charging takes only what the rest of the route needs plus a reserve.
* **Depot charging:** limited by ports and site kW, priced by time-of-use tariff, with departure deadlines.

Measured consumption (telematics) and estimated consumption are always reported separately.

```python
from quflow_logistics.domains.freight import compare_paths, optimise_speeds
from quflow_fleet_routing import charge_time, DepotChargingRequest, schedule_depot_charging
g = {"s": [("a", 10, 90, 1.0), ("b", 9, 40, 1.6)], "a": [("t", 10, 90, 1.0)], "b": [("t", 9, 40, 1.6)]}
print(compare_paths(g, "s", "t", load_frac=0.7))
print(optimise_speeds([120, 80], deadline_h=3.0, v_min=50, v_max=100))
print(round(charge_time(10, 36, 40, 50) / 60, 1), "minutes")
print(schedule_depot_charging([DepotChargingRequest("ev1", 0, 28800, 30, 22), DepotChargingRequest("ev2", 0, 14400, 40, 22)],
                              ports=2, site_kw=30, tariff=[(0, 7200, 0.30), (7200, 30000, 0.10)])["cost"])
```

## 28. Domain 19 — Freight consolidation (Labs 821–860)

### 28.1 LTL versus FTL

For each lane, pack shipments into truck loads (vector packing by weight and volume, compatibility and temperature). Then price each load:
$$\text{cost}=\min(\text{FTL}_{lane},\ \text{rate}_{LTL}\cdot w).$$

Compare against shipping everything LTL. Cross-docking consolidates inbound pallets by destination into outbound loads. Pickup–delivery coordination uses PDP routing (Domain 1). Cargo segregation is hard.

```python
from quflow_logistics.domains.freight import FreightShipment, consolidate, cross_dock_plan
from quflow_logistics.packing import BinType
sh = [FreightShipment(f"s{i}", ("NBO", "MBA"), w, v) for i, (w, v) in enumerate([(3000, 10), (8000, 25), (2500, 6), (9000, 30), (4000, 12)])]
r = consolidate(sh, BinType("truck", {"weight": 24000, "volume": 80}), {("NBO", "MBA"): 900}, {("NBO", "MBA"): 0.08})
print(r["total_cost"], r["lanes"]["NBO->MBA"]["all_ltl_cost"])
print(cross_dock_plan({"in1": [("X", 10), ("Y", 4)], "in2": [("X", 20)]}, outbound_capacity=26))
```

## 29. Domain 20 — Disruption recovery and resilient routing (Labs 861–900)

### 29.1 Minimum-disruption re-optimisation

$$\min\ \mathcal{K}(\text{plan}') + \lambda\sum_r \mathbb{1}[\text{veh}'(r)\ne\text{veh}(r)]\quad\text{s.t. all original hard constraints in the residual problem.}$$

**Exposed outputs:** original plan, disruption, affected resources, revised plan, changes, unresolved constraints, impact and approval state. Committed (completed or on-board) work is preserved, and the original plan object is never modified.

| Domain | Recovery tool |
|---|---|
| Aviation | `recover` (delay/swap/cancel, maintenance-aware), `crew_recovery` (legal reserves) |
| Ports | `replan_berths` (keeps started calls, prefers previous positions; crane loss, ETA changes) |
| Supply chain | `stress_test`, `criticality`, `robust_choice` |
| Fleets | `DispatchSession` (events, approvals, rollback, hash-chained audit) |

```python
from quflow_fleet_routing import DispatchSession, FleetEvent, ApprovalPolicy
from quflow_logistics.benchmark import random_instance
from quflow_logistics.routing import solve
p = random_instance(10, 3, "cvrp", seed=6, capacity=1000)
plan = solve(p, time_limit=None, max_iterations=60)
sess = DispatchSession(p, plan, ApprovalPolicy(manager_threshold_reassignments=2))
v = [k for k, r in plan.routes.items() if r][0]
rec = sess.process(FleetEvent("vehicle_breakdown", 120.0, "telematics", {"vehicle": v}), now=120.0, max_iterations=40)
print(rec["approval_state"], rec["required_approval_role"], rec["changes"]["reassigned_requests"])
sess.approve(rec["recommendation_id"], approver="ops-manager", role="manager")
print(len(sess.versions), sess.audit.verify_chain())
```

---

# PART III — THE SPECIALISED SDKs AS PRODUCTS

## 30. QuFlow Fleet and Routing SDK (Labs 901–920)

**Workflow:** connect fleet data → model vehicles and jobs → validate → allocate → optimise routes → verify → dispatch approved plans → monitor (telemetry freshness) → re-optimise.

**Key engineering decisions:**
* a single routing engine (compile, never fork);
* capability matching with reasons;
* drivers staffed by exact assignment;
* EV range mode vs charging mode;
* a status state machine;
* stream adapters with dead-letter queues;
* telemetry freshness states, so the plan never shows stale data as live.

Blueprint: `quflow-logistics-optimization/docs/FLEET_ROUTING_SDK_BLUEPRINT.md`.

## 31. QuFlow Aviation Scheduling SDK (Labs 921–940)

**Workflow:** connect data → model flights, aircraft, crew and resources → define versioned rules → validate → optimise → verify → compare scenarios → approval → export → monitor milestones → recovery.

Key decisions: three planning levels; legality by construction plus re-checking; stricter-only overlays; maintenance treated as an immovable constraint; scheduled, estimated, actual and simulated times kept apart. Blueprint: `AVIATION_SDK_BLUEPRINT.md`.

## 32. QuFlow Port and Maritime Operations SDK (Labs 941–960)

**Workflow:** connect port data → model vessels, berths, cargo and resources → rules → validate → optimise port calls and terminal operations → verify → simulate → approval → integrate → monitor → recovery.

Key decisions: integrated berth + crane + marine services; typed port-call timestamps; staged digital maturity; stowage *checks only*; mandatory maintenance never deferred. Blueprint: `PORT_MARITIME_SDK_BLUEPRINT.md`.

## 33. QuFlow Supply-Chain Network Design SDK (Labs 961–980)

**Workflow:** fragmented data → unified network model (validated, versioned, lineage) → MILP → alternative configurations → stress tests and simulation → explainable decisions → continuous improvement.

Key decisions: hard demand by default; explicit lost-sales penalties; relaxation-first epsilon constraints; min–max regret robustness; templates as configuration. Blueprint: `SUPPLY_CHAIN_SDK_BLUEPRINT.md`.

## 34. Platform — API, CLI, governance (Labs 981–1000)

* `quflow` CLI (every specified command) and `quflow-supply`.
* REST: async jobs, `/v1/optimizations` for any domain command, collections with versioning, RBAC, tenancy, idempotency, rate limiting and audit.
* Reports: Markdown/HTML with a planned-route SVG.
* Assistant: `draft_routing_problem` never invents data and blocks approval until the required facts exist.

```python
import json
from quflow_logistics.api import App
from quflow_logistics.governance import Principal
from quflow_logistics.assist import draft_routing_problem
app = App(); key = app.keys.create(Principal("acme", "ana", "planner"))
print(app.handle("GET", "/v1/solvers", {"X-API-Key": key})[0])
d = draft_routing_problem("Assign today's deliveries to our vans, keep refrigerated goods in suitable vehicles and minimise cost.")
print(d["missing"], d["objectives"], d["ready_for_validation"])
```

---

# PART IV — CAPSTONE AND ASSESSMENT

## 35. Capstone project

Build an **East-African regional distribution and port-hinterland plan** that combines all of the pieces:

1. A supply-chain network (port of entry, inland DCs, customers) solved with `solve_network`, with an epsilon frontier on emissions and a stress test on a corridor closure.
2. Fleet allocation for the chosen DCs (heterogeneous vans and reefers, drivers, EVs in charging mode).
3. Berth and crane planning for the inbound vessels, compared against the sequential baseline.
4. A disruption (vehicle breakdown plus vessel delay) handled with approval-gated replans.
5. A report covering: statuses, verifier outputs, objective breakdowns, simulated reliability (labelled), provenance and an honest QUBO experiment on one sub-problem with full timing disclosure.

## 36. Assessment rubric

| Criterion | Excellent | Failing |
|---|---|---|
| Correctness | every reported plan passes the independent verifier | infeasible plans reported as feasible |
| Honesty | correct status vocabulary; estimates labelled | "optimal" heuristics; unlabelled estimates |
| Safety | locked constraints untouched; authority notes kept | softened legal or safety rules |
| Transparency | objective breakdowns, binding constraints | single opaque score |
| Reproducibility | seeds, provenance, versioned inputs | unrepeatable runs |
| Quantum rigour | fair end-to-end comparison, feasibility rates | QPU time vs full classical workflow |

---

# PART V — DEEP DIVES: DERIVATIONS, HAND-WORKED EXAMPLES, PITFALLS AND SOLVED EXERCISES

Each deep dive follows the same pattern:
1. a numerical example small enough to do **by hand**;
2. the derivation or proof behind the method;
3. the same example **in code**, with the hand result asserted;
4. common mistakes;
5. exercises with worked solutions.

## 37. Deep dive — Vehicle routing (Domain 1)

### 37.1 Hand-worked savings example

Depot $0$ at the origin; customers $1=(4,0)$, $2=(4,3)$, $3=(0,5)$. Euclidean distances:

$$d_{01}=4,\ d_{02}=5,\ d_{03}=5,\ d_{12}=3,\ d_{13}=\sqrt{41}\approx6.403,\ d_{23}=\sqrt{20}\approx4.472.$$

Savings $s_{ij}=d_{0i}+d_{0j}-d_{ij}$:

$$s_{12}=4+5-3=6,\quad s_{23}=5+5-4.472=5.528,\quad s_{13}=4+5-6.403=2.597.$$

With unlimited capacity, Clarke–Wright first merges $1$–$2$ (largest saving), then $2$–$3$. The resulting route is $0\to1\to2\to3\to0$ with length $4+3+4.472+5=16.472$. Compare it with the three out-and-back routes: $2(4+5+5)=28$. The total saved is $6+5.528=11.528$, and $28-11.528=16.472$ ✓.

```python
import math
from quflow_logistics.routing import Location, Job, Vehicle, RoutingProblem, solve
from quflow_logistics.geo import EuclideanProvider
locs = [Location("0", 0, 0), Location("1", 4, 0), Location("2", 4, 3), Location("3", 0, 5)]
p = RoutingProblem("savings-hand", locs, [Vehicle("v", "0")], [Job(f"j{i}", str(i)) for i in (1, 2, 3)],
                   travel=EuclideanProvider())
s = solve(p, solver="savings")
print(s.routes, round(s.metrics["distance"], 3))
assert abs(s.metrics["distance"] - (4 + 3 + math.sqrt(20) + 5)) < 1e-9
e = solve(p)   # exact proves this is also optimal for this instance
assert e.status == "proven_optimal" and abs(e.metrics["distance"] - s.metrics["distance"]) < 1e-9
```

### 37.2 Why regret insertion beats greedy

Greedy inserts the request with the cheapest insertion first. A request with *one* good option and many bad ones should be inserted early, before its good option disappears. Regret-$k$ captures this: $\text{regret}_r=\sum_{h=2}^{k}(\Delta_r^{(h)}-\Delta_r^{(1)})$.

Two-request illustration: request A can go on route 1 (+2) or route 2 (+3); request B on route 1 (+2.5) or route 2 (+20). Route 1 has room for one request only.

| Rule | Order | Total |
|---|---|---|
| Greedy | A first (2) on route 1, then B forced to route 2 | 2 + 20 = 22 |
| Regret-2 | B first (regret 17.5 vs 1) on route 1, then A on route 2 | 2.5 + 3 = 5.5 |

### 37.3 Forward time slack (proof sketch)

For a fixed sequence with earliest service starts $s_i$, waiting $w_i$ and window ends $b_i$:

1. Delaying the departure by $D$ shifts arrival at stop $i$ by $\max(0, D-\sum_{h\le i}w_h)$.
2. Feasibility at stop $i$ needs $s_i+\max(0,D-W_i)\le b_i$, i.e. $D\le W_i+b_i-s_i$.
3. The end time is unchanged iff $D\le W_{\text{total}}$.

Hence $D^\*=\min(\min_i(W_i+b_i-s_i), W_{\text{total}})$ removes $D^\*$ of waiting without delaying the end. This is what `evaluate.py` applies when no driving rules are present.

### 37.4 Common mistakes

1. Comparing solvers on different instances or with different time limits.
2. Reporting an ALNS result as optimal.
3. Building routes on straight-line distances and dispatching them.
4. Softening time windows silently; use `policy.soften(...)` so the change is audited.
5. Forgetting service times when checking windows by hand.
6. Using wall-clock limits in tests; use `max_iterations` plus a seed for reproducibility.

### 37.5 Exercises with solutions

**E1.** Add a capacity of 2 jobs per vehicle to the hand example and two vehicles. Which merges are allowed?
*Solution.* Only one merge per route, so $\{1,2\}$ (saving 6) plus $\{3\}$ alone gives total $(4+3+5)+(5+5)=22$. Verify with `solve(p, solver="savings")` after setting `capacity={"w": 2}` and `demand={"w": 1}`.

**E2.** Why does the exact solver refuse 9 requests?
*Solution.* $(V+1)^R$ assignments and $|S|!$ permutations per subset grow too fast. The guard returns `SolverUnavailableError` and `auto` falls back to ALNS with its reason logged.

**E3.** A route has waits 0, 30, 0 at stops 1–3, window slacks 50, 10, 40. What departure delay is allowed?
*Solution.* $W=(0,30,30)$, $\min(0+50,\,30+10,\,30+40)=40$, $W_{\text{total}}=30$, so $D^\*=30$.

## 38. Deep dive — Fleet allocation (Domain 2)

### 38.1 Hand-worked Hungarian example

Costs (rows = routes, columns = drivers):

$$C=\begin{pmatrix}4&1&3\\2&0&5\\3&2&2\end{pmatrix}$$

1. Row reduction (subtract row minima 1, 0, 2):
$$\begin{pmatrix}3&0&2\\2&0&5\\1&0&0\end{pmatrix}$$
2. Column reduction (subtract column minima 1, 0, 0):
$$\begin{pmatrix}2&0&2\\1&0&5\\0&0&0\end{pmatrix}$$
3. Independent zeros cannot yet cover all rows, because rows 1 and 2 both have their only zero in column 2. Adjusting by the minimum uncovered element 1 yields the assignment (route1→driver2, route2→driver1, route3→driver3) with cost $1+2+2=5$.

```python
import itertools
from quflow_fleet_routing import hungarian
C = [[4, 1, 3], [2, 0, 5], [3, 2, 2]]
a = hungarian(C)
print(a, sum(C[i][j] for i, j in enumerate(a)))
assert sum(C[i][j] for i, j in enumerate(a)) == 5 == min(sum(C[i][p[i]] for i in range(3)) for p in itertools.permutations(range(3)))
```

### 38.2 Why integrate allocation with routing and staffing

Sequential pipelines (assign vehicles to jobs, then route, then find drivers) can each look optimal locally and still fail jointly. The cheapest vehicle may have no licensed driver, or be in maintenance at the time its route needs it. The SDK's loop handles this:
1. Eligibility.
2. Joint routing.
3. Exact staffing.
4. Exclude unstaffed vehicles and repeat.

Each round is verified. Remaining infeasibility is explicit.

### 38.3 Exercises

**E1.** A driver's shift is $[0, 3000]$ but a route ends at 3500. What does `assign_drivers` report?
*Solution.* That route stays unstaffed. The reason lists "shift ... does not cover route", the vehicle is excluded and the plan is re-optimised.

**E2.** The fleet needs $n^\*=7$ vehicles; reserve $\rho=0.15$. Recommended size?
*Solution.* $\lceil 7/0.85\rceil=\lceil 8.24\rceil=9$.

## 39. Deep dive — Cargo loading (Domain 3)

### 39.1 Lower bounds by hand

Items with weights $6,6,5,4,4,3,2$ (sum 30) go into bins of capacity 10, giving $LB=\lceil 30/10\rceil=3$. FFD: $[6,4]$, $[6,4]$, $[5,3,2]$, so 3 bins = LB, **proven optimal**.

The stronger bound $L_2$ (Martello–Toth) counts items larger than $C/2$, each needing its own bin. Here there are none ($6 > 5$ needs a bin of its own only if no other item fits, and $6+4\le10$), so $L_2=L_1$.

### 39.2 Axle-load derivation

Take a beam on supports at $x_f$ (front) and $x_r$ (rear) with payload $W$ at the centre of gravity $x_g$. Moments about $x_f$ give $R_r(x_r-x_f)=W(x_g-x_f)$, so
$$R_r=W\frac{x_g-x_f}{x_r-x_f},\quad R_f=W-R_r.$$

If $x_g<x_f$ then $R_r<0$: the CoG lies outside the axle span and the plan is rejected. In the hand example $W=2000$, $x_f=0.5$, $x_r=5$, $x_g=2.75$ gives $R_r=1000$ and $R_f=1000$.

```python
from quflow_logistics.packing import Box, Container, verify_load_plan
c = Container("t", 6, 2.4, 2.4, 10000, front_axle_x=0.5, rear_axle_x=5.0, front_axle_limit=1200, rear_axle_limit=1200)
v = verify_load_plan([Box("b", 1, 1, 1, 2000)], c, [{"box": "b", "x": 2.25, "y": 0.7, "z": 0, "l": 1, "w": 1, "h": 1}])
print(v["axle_payload_shares"])
assert abs(v["axle_payload_shares"]["rear"] - 1000) < 1e-9 and v["feasible"]
```

### 39.3 Pitfalls

* A 2-D floor-area bound ignores stacking rules.
* Rotating "this side up" goods is not allowed.
* Never apply road-vehicle checks to aircraft ULDs or vessel bays. They need certified W&B/stability systems.

## 40. Deep dive — Aircraft scheduling (Domain 4)

### 40.1 Connection network by hand

Flights:

| Flight | Route | Dep | Arr |
|---|---|---|---|
| F1 | NBO→MBA | 360 | 420 |
| F2 | MBA→NBO | 470 | 530 |
| F3 | NBO→MBA | 600 | 660 |

With a 35-minute turn, the connections are F1→F2 ($470\ge420+35$ ✓) and F2→F3 ($600\ge565$ ✓); F1→F3 has the wrong station. One aircraft can fly the chain F1→F2→F3, so the minimum aircraft count is 1. Without the F2→F3 connection, two would be needed.

### 40.2 Minimum aircraft as a path cover (theory)

On the acyclic connection graph, the minimum number of aircraft (ignoring maintenance and types) equals the minimum path cover, which is $n$ minus a maximum bipartite matching between "flight as predecessor" and "flight as successor" (Dilworth / König). The MILP generalises this with types, maintenance and costs.

```python
from quflow_aviation import Airport, AircraftType, Aircraft, Flight, Schedule, assign_aircraft
s = Schedule([Airport("NBO", 0), Airport("MBA", 0)], [AircraftType("E190", "E", 100, min_turnaround=35)],
             [Aircraft("A", "E190", 0, "NBO"), Aircraft("B", "E190", 0, "NBO")],
             [Flight("F1", "NBO", "MBA", 360, 420, ["E190"]), Flight("F2", "MBA", "NBO", 470, 530, ["E190"]),
              Flight("F3", "NBO", "MBA", 600, 660, ["E190"])])
r = assign_aircraft(s, method="milp")
print(r["rotations"], r["metrics"]["aircraft_used"])
assert r["metrics"]["aircraft_used"] == 1
```

### 40.3 Exercise

Move F3 to depart at 550. How many aircraft are needed, and why?
*Solution.* F2 arrives at 530 and the minimum turn is 35, so it is ready at 565 > 550. The connection breaks, F3 needs a second aircraft, and the answer is 2.

## 41. Deep dive — Crew (Domain 5)

### 41.1 FDP arithmetic

Report at 06:00 local, first departure 07:00, last arrival 15:40, post-flight duty 30 min:
$$\text{FDP} = (15{:}40+0{:}30)-06{:}00 = 10{:}10 = 610\text{ min}.$$

Under the illustrative table (06:00–13:30 report, ≤ 6 sectors, 660 min) it is legal; with 3 sectors in the evening band (600 min) it would not be.

**Rest:** a duty ending 20:00 followed by a report at 05:00 gives 9 h = 540 min, which is below the illustrative 600-min minimum, so it is illegal.

### 41.2 Why set partitioning (and not greedy)

Greedy cover picks the cheapest-per-flight pairing repeatedly and can leave flights coverable only by expensive or duplicate pairings. Set partitioning with exact cover and uncovered penalties is solved exactly by MILP for small pools and by column generation at airline scale.

### 41.3 Exercise

Write an operator overlay that raises minimum rest to 720 and reduces max sectors to 4. Show that a 5-sector duty becomes illegal.
*Solution.* Use `ILLUSTRATIVE_RULESET.with_overlay("op", min_rest_min=720, max_sectors=4)`, then call `check_duty` on a 5-sector `Duty`. It reports `max_sectors` citing `...+op`.

## 42. Deep dive — Ports (Domain 9)

### 42.1 Hand example: crane counts change the berth plan

Two vessels on a quay that fits only one at a time, with 4 cranes at 25 moves/h:

| | V1 | V2 |
|---|---|---|
| Arrival | 0 | 0 |
| Moves | 1000 | 500 |

* **All cranes to V1 first:** $h_1=\lceil 1000/(4\cdot25)\cdot60\rceil=600$ min, then V2 waits 600 and takes $h_2=300$. Total completion $600+900=1500$.
* **V2 first:** $300$, then V1 waits 300 and takes 600. Total completion $300+900=1200$ (shortest-processing-time order).

If the quay fits both, splitting 2+2 cranes gives $h_1=1200$ and $h_2=600$, total $1800$. The plain greedy (`plan_berths`, arrival order) finds 1500; the integrated search (`improve_berth_plan`, orders × crane caps) finds the SPT optimum 1200 — exactly why the SDK ships the search, and why sequential planning, which fixes crane counts first, can be worse.

```python
from quflow_maritime import Quay, Vessel, plan_berths, improve_berth_plan
q = Quay(300, [(0, 300, 15)], cranes=4, gap_m=0)
vs = [Vessel("V1", 250, 10, 0, 1000, max_cranes=4), Vessel("V2", 250, 10, 0, 500, max_cranes=4)]
greedy = plan_berths(vs, q)                       # arrival order (tie -> V1 first): myopic
best = improve_berth_plan(vs, q, iterations=20)   # searches orders and crane caps
total = lambda r: sum(p["end"] for p in r["plan"].values())
print(total(greedy), total(best), best["plan"])
assert total(greedy) == 1500 and total(best) == 1200 and best["verification"]["feasible"]
```

### 42.2 Exercise

Add a third vessel V3 (moves 200) arriving at 0. Predict the SPT order and the total completion time.
*Solution.* Order V3 (120), V2 (300 → ends 420), V1 (600 → ends 1020). Total $120+420+1020=1560$.

## 43. Deep dive — Supply-chain design (Domain 12)

### 43.1 Hand example: open one of two DCs

Demand 100 at C; per-unit costs via DC1 = 3 and via DC2 = 2. Fixed costs are $F_1=50$ and $F_2=200$.

| Open | Cost |
|---|---|
| DC1 | $50+300=350$ |
| DC2 | $200+200=400$ |

DC1 wins. The break-even fixed cost of DC2 is $F_2 = 350-200=150$.

```python
from quflow_supply_chain import Node, Network, Product, Demand, Lane, solve_network
nodes = [Node("S", "supplier", supply_capacity={"P": 1000}), Node("DC1", "dc", status="candidate", fixed_cost=50),
         Node("DC2", "dc", status="candidate", fixed_cost=200), Node("C", "customer")]
lanes = [Lane("a", "S", "DC1", cost_per_unit=1), Lane("b", "DC1", "C", cost_per_unit=2),
         Lane("c", "S", "DC2", cost_per_unit=1), Lane("d", "DC2", "C", cost_per_unit=1)]
net = Network("hand", nodes, lanes, [Product("P")], [Demand("C", "P", 100)])
r = solve_network(net)
print(r["open_facilities"], r["objective"])
assert abs(r["objective"] - 350) < 1e-6 and "DC1" in r["open_facilities"]
```

### 43.2 Big-M tightness

The opening link $f\le M z$ with $M=$ total demand is valid. $M=10^9$ is also valid but gives a useless LP bound (fractional $z\approx f/M$). The SDK uses throughput capacity or total demand: the tightest valid values available.

### 43.3 Exercise

Lower $F_2$ to 140. Which DC opens?
*Solution.* DC2 costs $140+200=340$, which is below 350, so DC2 opens.

## 44. Deep dive — QUBO penalties (Part I §6)

### 44.1 Hand derivation for a 2×2 assignment

Items $a,b$, slots $1,2$, with costs $c_{a1}=1,c_{a2}=4,c_{b1}=3,c_{b2}=1$ and capacity 1 per slot.

* Feasible optima: $\{a1,b2\}$ with cost 2.
* An infeasible state, $\{a1,b1\}$ (both in slot 1), costs $4$ plus a conflict penalty $A$.
* The empty state costs $0$ but violates both one-hot constraints, adding $2A$.

So the penalty must satisfy $2A > 2$, i.e. $A > 1$. The SDK's rule $A=2\max|c|+1=9$ is safely above.

```python
from quflow_logistics.quantum import assignment_formulation, ExactSampler
f = assignment_formulation([[1, 4], [3, 1]], capacity=[1, 1])
x, e = ExactSampler().sample(f.qubo).best
d = f.decoder(x)
print(d, e)
assert d["assignment"] == {0: 0, 1: 1} and abs(e - 2) < 1e-9
```

## 44A. Deep dive — Maintenance scheduling (Domain 6)

### Hand example

Aircraft A is on the ground at NBO from 520 to 1440 (after its last flight). A 240-minute check needs 3 technicians; the pool is 4 and there is 1 hangar.

* Earliest start is 520 (gap start), so the plan is [520, 760], with 3 ≤ 4 technicians ✓.
* A second aircraft's 300-minute check in the same gap must wait for the hangar until 760 → [760, 1060] ✓.
* Slotting is earliest-deadline-first: if B's deadline were 900, B would simply be placed first ([520, 820]) and A after it.
* If **both** must finish by 1000, A takes [520, 760]. B alone would fit ([520, 820]), but the single hangar is busy until 760 and [760, 1060] misses the deadline. B is escalated with the reason "hangar or technician capacity exhausted", **not** dropped.
* If B had to finish by 800, the reason would instead be that the gap is too short for the task window: it cannot fit even on its own.

```python
from quflow_aviation import MaintenanceTask, schedule_maintenance
gaps = {"A": [("NBO", 520, 1440)], "B": [("NBO", 520, 1440)]}
r = schedule_maintenance([MaintenanceTask("a", "A", 240, 0, 1440, "NBO", 3), MaintenanceTask("b", "B", 300, 0, 1440, "NBO", 3)],
                         gaps, {"NBO": 1}, {"NBO": 4})
print(r["plan"])
assert r["plan"]["a"]["start"] == 520 and r["plan"]["b"]["start"] == 760
r2 = schedule_maintenance([MaintenanceTask("a", "A", 240, 0, 1000, "NBO", 3), MaintenanceTask("b", "B", 300, 0, 1000, "NBO", 3)],
                          gaps, {"NBO": 1}, {"NBO": 4})
print(r2["plan"], r2["unplaced"])
assert r2["plan"]["a"]["start"] == 520 and r2["unplaced"][0]["task"] == "b" and "capacity" in r2["unplaced"][0]["reason"]
r3 = schedule_maintenance([MaintenanceTask("b", "B", 300, 0, 800, "NBO", 3)], gaps, {"NBO": 1}, {"NBO": 4})
assert "too short" in r3["unplaced"][0]["reason"]
```

**Exercise.** With 2 hangars but still 4 technicians, can both checks run in parallel?
*Solution.* No: $3+3>4$ technicians. Technicians bind, not hangars, so the second check still starts at 760.

## 44B. Deep dive — Ground operations (Domain 7)

### Critical path by hand

Tasks:

| Task | Duration | Predecessors |
|---|---|---|
| deboard | 10 | — |
| unload | 15 | deboard |
| clean | 15 | deboard |
| board | 20 | clean |
| load | 15 | unload |
| close | 3 | board, load |

Path lengths: deboard→clean→board→close $=10+15+20+3=48$; deboard→unload→load→close $=10+15+15+3=43$. The critical path is the cleaning chain (48 min).

With one loader team, unload and load are sequential anyway (precedence), so the turnaround stays 48. If the cleaning team were also the loader team, cleaning and unloading would compete and the turnaround grows to $10+15+15+20+3=63$ in the worst order.

```python
from quflow_aviation import GroundTask, schedule_turnaround
t = [GroundTask("deboard", 10), GroundTask("unload", 15, ["deboard"], "loaders"), GroundTask("clean", 15, ["deboard"], "cleaners"),
     GroundTask("board", 20, ["clean"]), GroundTask("load", 15, ["unload"], "loaders"), GroundTask("close", 3, ["board", "load"])]
r = schedule_turnaround(t, {"loaders": 1, "cleaners": 1})
print(r["turnaround_min"], r["critical_path"])
assert r["turnaround_min"] == 48 and r["critical_path"] == ["deboard", "clean", "board", "close"]
```

## 44C. Deep dive — Shipping speed (Domain 8)

### Derivation of the $v^2$ law per distance

* Hourly fuel: $F_h=k v^3$.
* Time for distance $D$: $D/v$.
* Fuel for the passage: $F=k v^3\cdot D/v = kDv^2$.

Slowing from 16 to 12 knots therefore saves $1-(12/16)^2=43.75\%$ of passage fuel, before counting anchorage burn. The JIT model adds the anchorage burn avoided.

```python
from quflow_maritime import jit_arrival
r = jit_arrival(distance_nm=192, now_h=0, berth_ready_h=16, v_min_kn=8, v_max_kn=16,
                fuel_t_per_day_at_vref=48, v_ref_kn=16, anchorage_t_per_day=0)
fast_passage = 48 * (16 / 16) ** 3 * (192 / 16) / 24
jit_passage = 48 * (12 / 16) ** 3 * (192 / 12) / 24
print(r["recommended_speed_kn"], round(r["fuel_t_estimate"], 3), round(jit_passage, 3))
assert r["recommended_speed_kn"] == 12 and abs(r["fuel_t_estimate"] - jit_passage) < 1e-9
assert abs(1 - jit_passage / fast_passage - 0.4375) < 1e-9
```

## 44D. Deep dive — Warehouse routing (Domain 10)

### S-shape by hand

The layout has aisles 3 m apart and depth 10 slots of 1 m. Picks are at (0,9), (2,1), (3,5).

* S-shape goes up aisle 0, then down aisle 2, then up aisle 3. Its route length follows from the aisle-distance metric; the optimised TSP can reorder (for example visiting aisle 2 via the front first).
* Whenever the exact TSP runs, the optimised length is never longer than S-shape.

```python
from quflow_logistics.domains.warehouse import Layout, s_shape, optimal_pick_route, route_length
lay = Layout(4, 10)
picks = [(0, 9), (2, 1), (3, 5)]
s, o = s_shape(lay, picks), optimal_pick_route(lay, picks)
print(s["sequence"], s["length"], o["sequence"], o["length"], o["status"])
assert o["status"] == "proven_optimal" and o["length"] <= s["length"] + 1e-9
assert abs(route_length(lay, s["sequence"]) - s["length"]) < 1e-12
```

**Exercise.** Why is S-shape still popular despite being suboptimal?
*Solution.* It is easy for pickers to follow, it avoids congestion through one-way aisles, and it needs no device guidance. Optimised routes must be explainable and congestion-aware to beat it in practice.

## 44E. Deep dive — Last mile (Domain 11)

### The stability weight as a price of change

Re-optimisation minimises $\text{cost}+\lambda\cdot\#\text{moved}$. A move worth less than $\lambda$ in cost savings is not made. Small $\lambda$ gives volatile plans that confuse drivers; large $\lambda$ gives rigid plans.

$\lambda$ should be set from operations: the cost of re-briefing a driver and customer-communication changes.

**Exercise.** If moving a stop saves 3 cost units and $\lambda=5$, is it moved?
*Solution.* No. The net effect is $-3+5=+2$, which is worse than staying.

## 44F. Deep dive — Rail (Domain 13)

### Capacity by hand

A single block of run time 6 min with headway 2 min gives each train an occupation of $6+2=8$ minutes, so capacity is $60/8=7.5$ trains/h. Three trains wanting departure 0 depart at 0, 8 and 16.

```python
from quflow_logistics.domains.transport import Train, timetable
r = timetable([Train(f"T{i}", ["S"], [6], 0) for i in range(3)], headway=2)
print(sorted(r["departure_delay_min"].values()))
assert sorted(r["departure_delay_min"].values()) == [0, 8, 16]
```

## 44G. Deep dive — Traffic (Domain 14)

### Webster by hand

* Flows: 600 and 450 veh/h; saturation 1800 and 1700. So $y_1=0.333$, $y_2=0.265$, $Y=0.598$, and $L=8$ s.
* $C_0=(1.5\cdot8+5)/(1-0.598)=17/0.402=42.3$ s.
* Effective green $34.3$ s, split $0.557/0.443$, gives $g_1\approx19.1$ s and $g_2\approx15.2$ s.

```python
from quflow_logistics.domains.transport import webster
r = webster([600, 450], [1800, 1700])
print(r)
Y = 600 / 1800 + 450 / 1700
assert abs(r["cycle_s"] - 17 / (1 - Y)) < 1e-9 and abs(sum(r["greens_s"]) - (r["cycle_s"] - 8)) < 1e-9
```

### Wardrop by hand (two routes, linear costs)

Route costs are $t_1=10+0.01v_1$ and $t_2=15+0.005v_2$ with $v_1+v_2=1000$. Equilibrium needs $t_1=t_2$: $10+0.01v_1=15+0.005(1000-v_1)$, so $0.015v_1=10$, giving $v_1=666.7$, $v_2=333.3$ and $t=16.67$ on both routes.

## 44H. Deep dive — Public transport (Domain 15)

### Square-root rule derivation

Minimise $\sum_r \frac{D_r}{2f_r}\theta$ (waiting, $\theta$ = value of time) subject to $\sum_r f_rT_r=B$. The Lagrangian stationarity condition gives $-\frac{D_r\theta}{2f_r^2}+\mu T_r=0$, so $f_r=\sqrt{\frac{D_r\theta}{2\mu T_r}}\propto\sqrt{D_r/T_r}$.

```python
import math
from quflow_logistics.domains.transport import frequencies
r = frequencies({"a": 900, "b": 100}, 20, {"a": 1.0, "b": 1.0})
f = r["frequency_per_h"]
print(f)
assert abs(f["a"] / f["b"] - math.sqrt(9)) < 1e-9 and abs(f["a"] + f["b"] - 20) < 1e-9
```

## 44I. Deep dive — Containers (Domain 16)

### Repositioning by hand

Surplus is MBA 30 and NBO 10; deficit is KSM 15 and ELD 20.

| From \ to | KSM | ELD |
|---|---|---|
| MBA | 5 | 4 |
| NBO | 2 | 1.5 |

NBO is cheaper to both destinations but has only 10 boxes. Exchange argument: give NBO's 10 to where it saves most relative to MBA. Savings are $5-2=3$ (KSM) vs $4-1.5=2.5$ (ELD), so NBO → KSM 10 and MBA supplies KSM 5 and ELD 20. Cost $=10\cdot2+5\cdot5+20\cdot4=125$.

```python
from quflow_logistics.domains.freight import reposition_empties
r = reposition_empties({"MBA": 30, "NBO": 10}, {"KSM": 15, "ELD": 20},
                       {("MBA", "KSM"): 5, ("MBA", "ELD"): 4, ("NBO", "KSM"): 2, ("NBO", "ELD"): 1.5})
print(r)
assert abs(r["cost"] - 125) < 1e-9 and r["moves"]["NBO->KSM"] == 10
```

## 44J. Deep dive — Cold chain (Domain 17)

### Interval intersection by hand

| Job | Required range |
|---|---|
| Vaccines | [2, 8] |
| Dairy | [1, 5] |
| Ice cream | [−25, −18] |

* Vaccines ∩ dairy = [2, 5], which is non-empty, so they can share a body whose range overlaps [2, 5].
* Adding ice cream empties the intersection, so the route is infeasible and a separate compartment or vehicle is required.

## 44K. Deep dive — Fuel and energy (Domain 18)

### EV partial charge by hand

* Battery 40 kWh; arriving at the station with 4.84 kWh; remaining need 14.41 kWh; minimum 4 kWh.
* Partial target: $4+14.41=18.41$ kWh, so charge $13.57$ kWh.
* At 50 kW (below the 150 kW curve cap, no taper below 80 %): $13.57/50\cdot60=16.3$ min.
* Charging to 80 % (32 kWh) would take $(32-4.84)/50\cdot60=32.6$ min: twice the dwell for energy the route does not need.

```python
from quflow_fleet_routing import charge_time
t_partial, t_80 = charge_time(4.84, 18.41, 40, 50), charge_time(4.84, 32.0, 40, 50)
print(round(t_partial / 60, 2), round(t_80 / 60, 2))
assert abs(t_partial / 60 - (18.41 - 4.84) / 50 * 60) < 0.05 and t_80 > 1.9 * t_partial
```

## 44L. Deep dive — Freight consolidation (Domain 19)

### FTL vs LTL break-even

FTL costs 900; the LTL rate is 0.08 per kg, so break-even is $900/0.08=11{,}250$ kg. Two shipments of 6,000 kg each:
* separately LTL: $2\cdot480=960$;
* consolidated into one truck (12,000 kg): $\min(900, 960)=900$ via FTL. Saving 60.

```python
from quflow_logistics.domains.freight import FreightShipment, consolidate
from quflow_logistics.packing import BinType
r = consolidate([FreightShipment("a", ("X", "Y"), 6000, 10), FreightShipment("b", ("X", "Y"), 6000, 10)],
                BinType("truck", {"weight": 24000, "volume": 80}), {("X", "Y"): 900}, {("X", "Y"): 0.08})
print(r["total_cost"], r["lanes"]["X->Y"]["all_ltl_cost"])
assert r["total_cost"] == 900 and r["lanes"]["X->Y"]["all_ltl_cost"] == 960
```

## 44M. Deep dive — Disruption recovery (Domain 20)

### Recovery as a constrained choice

For an AOG aircraft, the options form a small decision table:

| Option | Delay minutes | Swaps | Cancellations | Feasible? |
|---|---|---|---|---|
| Wait for repair | large | 0 | 0 | if within max delay |
| Swap to spare | small | 1 | 0 | if the spare is compatible, positioned and not in maintenance |
| Cancel round trip | 0 | 0 | 2 | always (at a commercial cost) |

With explicit prices (delay per minute, swap cost, cancellation cost) the choice becomes a weighted objective. Without them it is a Pareto choice for humans. Either way every option is verified, and the selected plan is `pending_approval`.

The same pattern applies to fleets (`DispatchSession`), ports (`replan_berths`) and supply chains (`stress_test` + `robust_choice`).


---

# PART VI — BUILDING THE SDK FROM SCRATCH (ENGINEERING WALKTHROUGH)

This part explains how the reference implementation is organised so a team can rebuild or extend it. Read each file next to the explanation.

## 45. Repository layout and dependency rules

```
quflow-logistics-optimization/
  quflow_logistics/          shared core (no dependency on the four SDKs)
    core/        constraints.py objectives.py milp.py result.py catalogue.py
    geo/         providers.py spatial.py
    routing/     model.py compiled.py evaluate.py verify.py search.py construct.py exact.py
                 hybrid.py solve.py explain.py simulate.py replan.py variants.py classify.py
    quantum/     qubo.py samplers.py hybrid.py
    packing/     bins.py loading3d.py
    domains/     warehouse.py transport.py freight.py
    orchestration.py data.py reporting.py benchmark.py governance.py assist.py api.py cli.py quflow_cli.py
  quflow_fleet_routing/      depends on quflow_logistics only
  quflow_aviation/           depends on quflow_logistics only
  quflow_maritime/           depends on quflow_logistics only
  quflow_supply_chain/       depends on quflow_logistics only
  tests/                     one suite per package + CLI/API
  docs/                      blueprints
```

**Rule 1.** Specialised SDKs may import the core; the core never imports them. The only exceptions are the CLI and API facades, which import them lazily to expose every command.

**Rule 2.** Every solver has a separate verifier, with no shared feasibility code.

**Rule 3.** Every result carries status, metrics, an objective breakdown, verification and provenance.

## 46. Step-by-step build order (what to implement first)

1. **Exceptions with codes** (`exceptions.py`). The API and CLI translate them into structured errors.
2. **Constraint policy** with locked categories and audit.
3. **Objective set**: weighted, lexicographic and goal modes with tolerances; Pareto helpers.
4. **Result vocabulary and provenance**: status classification with approximate-input dominance; SHA-256 fingerprints.
5. **MILP layer**: model, two-phase simplex (numpy pivots), best-first B&B, gap, an independent `check`, and the HiGHS adapter.
6. **Travel providers** plus approximation flags; adapters behind one interface.
7. **Routing model and validation**: one place that rejects bad data with *all* issues listed.
8. **Compiled form**: index arrays plus compatibility *with reasons*.
9. **Evaluator**: exact timing, load, energy, temperature and segregation, with fast failure reasons.
10. **Verifier**: rebuilt from the raw model, producing timelines and metrics.
11. **Search**: insertion (proxy-sorted positions, bounded full evaluations), regret repair, destroy operators, SA acceptance, polishing.
12. **Constructive and exact solvers** for baselines and proofs.
13. **Orchestration**: `solve` with selection reasons, cross-checks and explanations; `compare`; Pareto.
14. **Simulation, replan, variants.**
15. **QUBO engine, samplers, hybrid runner.**
16. **Domain modules** (packing, warehouse, transport, freight).
17. **The four SDK packages**, each compiling into the core.
18. **Interfaces**: Python facade, REST App, CLI; reports; governance.
19. **Tests and the lab validator** — a lab or a feature only "exists" when it runs.

## 47. Key implementation techniques explained

### 47.1 Bounded insertion evaluation

Full route evaluation is $O(n)$. Trying all $n+1$ positions for every request and route costs $O(n^2)$ per request–route pair.

The search first sorts positions by a cheap **distance-delta proxy** $d(p,x)+d(x,q)-d(p,q)$. It then fully evaluates positions in that order until it has $k$ feasible ones or hits a cap.

For pure delivery problems, a capacity failure is *position-independent*, so the first failure ends that route's evaluation.

### 47.2 Caching

Route evaluations are cached by `(vehicle, tuple(route))`. ALNS revisits many identical routes after destroy/repair, so the cache is a large constant-factor win.

### 47.3 Lexicographic keys in a metaheuristic

Simulated-annealing acceptance needs a scalar difference. `ObjectiveSet.gap(a, b)` returns the difference at the **first level that differs beyond tolerance**, so lexicographic priorities are preserved inside the search.

### 47.4 Mandatory requests during search

Unserved mandatory requests receive a large *search-guidance* penalty (`BIG_PENALTY`) so the search tries hard to insert them. They are **never** reported as feasible: the verifier marks completeness violations, and the status becomes `infeasible`.

### 47.5 Numerically safe simplex

* Pivots are vectorised with numpy outer products.
* Dantzig pricing switches to Bland's rule after 50 degenerate pivots.
* The phase-1 infeasibility test is scaled by the right-hand-side magnitude.
* A rigorous **relaxation-first** rule avoids adding non-binding constraints with huge right-hand sides; this was found by the supply-chain epsilon tests.

## 48. Testing strategy

| Layer | What is tested | Example |
|---|---|---|
| Mathematical | identities and brute-force agreement | QUBO energy = tour length; MILP = enumeration; exact routing = permutations |
| Domain | each hard rule | breaks, windows, temperature, segregation, axle loads, depth + UKC, rest |
| Solver | statuses, reproducibility, fallback | seeds and iterations give identical routes; unknown solver raises |
| Dynamic | replans preserve originals, pending approval | breakdown, crane loss, AOG with maintenance |
| Interfaces | every specified CLI command exists; API isolation | `test_quflow_cli.py` |
| Labs | 1,000 executable labs | `scripts/zql32/validate_md.py --labs` |

**Defects found by labs and tests during construction** (kept as regression tests):
* asymmetric no-overlap turnaround rules;
* crane loss during an in-progress berth call;
* EV charging insertion when the breach is on the leg to a station;
* oversized cross-dock consignments;
* multi-trip vehicles whose shift had already ended;
* maintenance-blind aircraft swaps in recovery;
* the exact solver hiding partial plans;
* straight-line results labelled optimal.

Each defect was caught by an independent check, not by the code that produced the plan. This is the strongest argument for the verifier-first design.

---

# PART VII — PRODUCT, MARKET AND COMMERCIAL ENGINEERING

## 49. The product family and its boundaries

| Product | Owns | Does not own |
|---|---|---|
| Quantum Logistics Optimization SDK | shared modelling, constraints, objectives, MILP, QUBO, verification, orchestration, cross-domain modules | specialised operational engines |
| Fleet and Routing SDK | vehicles, drivers, depots, allocation, dispatch, EV, telemetry state, fleet analytics | GPS devices, telematics platforms, TMS |
| Aviation Scheduling SDK | timetable, fleet/tail assignment, crew, maintenance slotting, stands, turnarounds, recovery | ATC, airworthiness, release to service, crew-duty authorisations |
| Port and Maritime Operations SDK | port calls, berth + crane, marine services, yard, gate, cargo-type modules, twin, recovery | navigation, pilotage instructions, stowage approval, equipment control |
| Supply-Chain Network Design SDK | strategic network structure, sourcing, inventory positioning, resilience | daily routing, packing, production scheduling |

## 50. Market and customer discovery (method, not invented numbers)

For each segment, interview for: decisions, current tools, data availability, procurement path, buying authority, success metrics and adoption barriers. Then run a pilot with a **measured baseline**: current plans re-verified with the QuFlow verifier, then QuFlow plans, compared on the same data.

Never claim savings without such a baseline. The blueprints list segments, problems and competitors **to verify** against current official documentation.

**Entry-point hypotheses to test:**
* regional and charter aviation;
* port-call and berth planning at mid-size ports with staged digital maturity;
* mid-market distribution fleets (CVRPTW, multi-depot);
* supply-chain network studies for manufacturers and agri-processors.

## 51. Africa-relevant engineering

The data model supports conditions common in many African markets without hard-coding them:
* **Mixed fleets**: heterogeneous vehicles, capabilities with reasons.
* **Incomplete addresses**: coordinates validated, geocoding by authorised providers only, rows rejected *with reasons*.
* **Variable road quality and uncertainty**: customer matrices, congestion factors, Monte Carlo reliability.
* **Cross-border trade**: lanes with tariffs, transit ranges, currencies (the `cross_border_africa` template).
* **Limited charging infrastructure**: range mode vs charging mode, station availability, unmet-energy reporting.
* **Intermittent connectivity**: CSV/JSON import, offline workspace CLI, stale-telemetry labels.

Examples in the labs use Nairobi, Mombasa, Kampala, Lagos and Cape Town coordinates purely as geography.

## 52. Commercial packaging principles

* Package by customer problem: Routing, Fleet, Dispatch, EV, Cargo & Freight, Aviation, Maritime, Warehouse, Supply-Chain, and Quantum Research.
* Price by tested levers: jobs, API volume, vehicles, depots, modules, deployment, support. Never invent prices; run pricing experiments.
* Never charge for quantum execution that was not used. Classical solvers are the default everywhere.

## 53. Roadmap discipline

Phases are defined by **acceptance criteria**, not dates:
* tests green;
* the verifier independently confirms results;
* honest statuses;
* the CLI and API expose the feature;
* labs execute.

Effort estimates come before dates.

## Appendix A — Key references (classic literature)

* G. Clarke, J. W. Wright (1964). *Scheduling of vehicles from a central depot to a number of delivery points.* Operations Research.
* B. E. Gillett, L. R. Miller (1974). *A heuristic algorithm for the vehicle-dispatch problem.* Operations Research.
* M. M. Solomon (1987). *Algorithms for the vehicle routing and scheduling problems with time window constraints.* Operations Research.
* M. W. P. Savelsbergh (1992). *The vehicle routing problem with time windows: minimizing route duration.* ORSA Journal on Computing.
* S. Ropke, D. Pisinger (2006). *An adaptive large neighborhood search heuristic for the pickup and delivery problem with time windows.* Transportation Science.
* T. G. Crainic, G. Perboli, R. Tadei (2008). *Extreme point-based heuristics for three-dimensional bin packing.* INFORMS Journal on Computing.
* C. A. Hane et al. (1995). *The fleet assignment problem: solving a large-scale integer program.* Mathematical Programming.
* C. Bierwirth, F. Meisel (2010, 2015). Surveys of berth allocation and quay crane scheduling problems. European Journal of Operational Research.
* F. V. Webster (1958). *Traffic signal settings.* Road Research Technical Paper 39.
* E. Weiszfeld (1937). On the point for which the sum of distances to n given points is minimum. Tôhoku Mathematical Journal.
* M. B. Teitz, P. Bart (1968). *Heuristic methods for estimating the generalized vertex median of a weighted graph.* Operations Research.
* A. Lucas (2014). *Ising formulations of many NP problems.* Frontiers in Physics.
* E. Farhi, J. Goldstone, S. Gutmann (2014). *A quantum approximate optimization algorithm.* arXiv:1411.4028.

Standards and industry references (consult the current official versions): IATA AIDX, EUROCONTROL A-CDM, EASA flight-time limitation material, DCSA Port Call / Just-in-Time standards, IMO/IAPH Port Call Optimization guidance, GTFS.

## Appendix B — Glossary

| Term | Meaning |
|---|---|
| ALNS | adaptive large neighbourhood search |
| BAP / QCAP / QCSP | berth allocation / quay crane assignment / quay crane scheduling problem |
| BKS | best known solution |
| CFLP | capacitated facility location problem |
| COI | cube-per-order index |
| CTOT | calculated take-off time |
| FDP | flight duty period |
| FTL / LTL | full / less-than-truckload |
| MCT | minimum connection time |
| MSA | method of successive averages |
| OVRP / MDVRP / HFVRP / TDVRP / PDPTW | open / multi-depot / heterogeneous-fleet / time-dependent VRP / pickup-and-delivery with time windows |
| QUBO / Ising | quadratic unconstrained binary optimisation / spin-glass form |
| RCPSP | resource-constrained project scheduling problem |
| SoC | state of charge |
| TOBT / TSAT | target off-block / target start-up approval time |
| UE | user equilibrium |
| UKC | under-keel clearance |
