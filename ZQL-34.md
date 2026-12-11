# ZQL-34 — Telecommunications, Digital Infrastructure & Quantum-Era Security
# Networks, Radio, Cloud, Resilience, Communications Research and Post-Quantum Cryptography on One Verified Platform
## Master Curriculum & Theoretical Treatise

> **Course ID**: ZQL-34 | **Track**: ZQL-08 (QUBO) → ZQL-27 (Industrial Optimisation) → ZQL-28 (Quantum Networking) → ZQL-34
> **Version**: 1.0.0 | **Built**: 2026-11-19 | **Executed examples in this document**: 23 (every output below is real)
> **SDKs**: `quflow_infra` (Category F: F.1 Network Optimization, F.2 Telecom Resource Allocation, F.3 Cloud & Data-Centre Scheduling, F.4 Network Resilience, F.5 Communications Research) · `quflow_qsec` (Category G: G.1 Quantum Security Research, G.3 PQC Migration & Crypto-Agility, G.4 Quantum Threat Modelling & Education, G.5 Quantum-Safe Integration Testing)
> **Prerequisites**: linear algebra, probability, basic graph theory, Python; ZQL-08 (QUBO) recommended
> **Accompanying Laboratory Workbook**: [`Docs/labs/ZQL-34.md`](../labs/ZQL-34.md) (1,000 executed, end-to-end labs: 20 parts × 50)

---

## 0. Course Overview and Architecture

### 0.1 Who this course is for

- **Network and telecom engineers**: routing, traffic engineering, capacity planning, topology design, spectrum,
  scheduling, optical and satellite planning.
- **Cloud, data-centre and HPC engineers**: GPU placement, scheduling policies, energy and carbon-aware operation,
  edge placement.
- **Reliability and resilience engineers**: failure analysis, shared-risk groups, reliability mathematics, redundancy
  investment, restoration.
- **Communications researchers**: modulation, channels, coding, OFDM, MIMO, information theory, reproducible Monte Carlo.
- **Security architects, cryptographers and CISOs**: quantum threats (Shor, Grover), resource estimation, cryptanalysis
  fundamentals, PQC (ML-KEM, ML-DSA, SLH-DSA), cryptographic inventory and CBOM, migration and crypto-agility, threat
  modelling, hybrid deployment and integration testing.
- **Quantum software engineers**: QUBO/Ising formulation, penalty design, suitability screening, honest benchmarking.

### 0.2 The two non-negotiable truths of this course

1. **Classical first, quantum optional.** Every optimisation in Category F is solved by an exact or strong classical
   method first. QUBO and annealing experiments exist, but they are always benchmarked on the *same instance* against
   that baseline, and the suitability engine is allowed to say `reject`.
2. **Post-quantum cryptography runs on classical computers.** Category G uses a quantum *simulator* only to teach and
   research the threat. ML-KEM, ML-DSA and SLH-DSA are classical algorithms. Migration, inventory and integration testing
   are classical engineering.

### 0.3 Platform architecture

```
┌────────────────────────────────────────────────────────────────────────────────────────────┐
│                    QuFlow Category F (quflow_infra)  —  one shared core                    │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│ core: Network/Node/Link ontology (multigraph, multi-layer underlay, SRLGs) · SolveStatus +  │
│       FeasibilityReport + ModelCard · LinearProgram (HiGHS | built-in simplex) · QUBO/Ising  │
│       + exact/annealing samplers + suitability · RunRecord/BenchmarkReport · ChangeRequest   │
├──────────────┬──────────────┬──────────────┬──────────────┬────────────────────────────────┤
│ F.1 network  │ F.2 telecom  │ F.3 cloud    │ F.4 resilien.│ F.5 comms                      │
│ routing, MCF │ channels,    │ GPU place &  │ failures,    │ modulation, channels, Viterbi, │
│ scenarios,   │ PRB sched,   │ schedule,    │ SRLG, reliab.│ OFDM, MIMO, capacity,          │
│ topology,    │ carrier aggr.│ energy, edge │ redundancy,  │ reproducible Monte Carlo       │
│ optical, sat,│              │              │ restoration  │                                │
│ anomaly      │              │              │ (reuses F.1) │                                │
├──────────────┴──────────────┴──────────────┴──────────────┴────────────────────────────────┤
│                    QuFlow Category G (quflow_qsec)  —  one shared core                     │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│ core: algorithm & standards registry (sizes, status, verify flags) · state-vector simulator │
│       · hash-chained evidence ledger · secret redaction                                     │
├──────────────────┬───────────────────────┬──────────────────────┬──────────────────────────┤
│ G.1 research     │ G.3 migration         │ G.4 education        │ G.5 integration testing  │
│ Shor/Grover toy, │ discovery, X.509, TLS │ threat models, HNDL, │ test engine, KEM/sig     │
│ resources, toy   │ (authorised), CBOM,   │ demos, pathways,     │ suites, hybrid TLS,      │
│ crypto, SP800-22 │ risk+HNDL, impact,    │ assessments,         │ downgrade policy, matrix │
│ /90B, timing     │ plan, policy, workflow│ maturity             │ evidence, JUnit          │
└──────────────────┴───────────────────────┴──────────────────────┴──────────────────────────┘
```

### 0.4 The 35 use cases and where they live

| Ch. | Part | Use cases | SDK modules |
|---|---|---|---|
| 1 | Network foundations | routing foundations, hybrid planning | `core.network` |
| 2 | Routing & MCF | network traffic routing, 5G/6G transport optimisation | `network.routing` |
| 3 | Congestion & capacity | congestion management, network capacity planning | `network.scenarios` |
| 4 | Topology & sites | network topology design, base-station placement | `network.topology` |
| 5 | Spectrum | spectrum allocation, communication-channel optimisation | `telecom.spectrum` |
| 6 | Radio & CA | 5G/6G network optimisation | `telecom.scheduling`, `telecom.carrier_aggregation` |
| 7 | Optical | optical network routing | `network.optical` |
| 8 | Satellite | satellite communication scheduling | `network.satellite` |
| 9 | Cloud/GPU | data-centre workload scheduling, cloud workload placement | `cloud.scheduling` |
| 10 | Energy/edge | data-centre energy & cooling, edge allocation | `cloud.energy` |
| 11 | Resilience | network resilience planning, fault diagnosis | `resilience.*` |
| 12 | Anomaly/fraud | network anomaly detection, telecom fraud detection | `network.anomaly` |
| 13 | Comms lab | channel optimisation, physical-layer research | `comms.*` |
| 14 | Hybrid planning | hybrid network planning and simulation | `core.qubo`, `network.scenarios` |
| 15 | Quantum foundations | attack-surface education, security education, circuit security | `core.simulator`, `education` |
| 16 | Shor & Grover | cryptanalysis research tooling, attack simulation | `research.quantum_attacks` |
| 17 | Cryptanalysis | cryptanalysis education environments | `research.toy_crypto` |
| 18 | PQC, benchmarks, randomness | PQC benchmarking, crypto benchmarking, QRNG research, hardware-security research | `core.registry`, `research.*` |
| 19 | Inventory & migration | cryptographic asset inventory, PQC migration testing | `migration.*` |
| 20 | Threats & integration | threat modelling, hybrid deployment testing, protocol testing, security architecture | `education`, `integration` |

### 0.5 Product boundaries (why there is one core and many products)

| Product | Owns | Must not duplicate |
|---|---|---|
| F.1 Network Optimization | graph model, routing, MCF, topology, capacity, optical/satellite routing | radio resource models (F.2) |
| F.2 Telecom Resource Allocation | spectrum, channels, PRB scheduling, CA, beams, slices | routing (F.1), compute scheduling (F.3) |
| F.3 Cloud & DC Scheduling | CPU/GPU/memory placement, scheduling, energy, cooling-aware placement | network routing (F.1), resilience engine (F.4) |
| F.4 Network Resilience | failure modelling, SRLG, reliability, redundancy, restoration | routing engine (reuses F.1) |
| F.5 Communications Research | PHY research, channel models, coding, experiments | production radio allocation (F.2) |
| G.1 Quantum Security Research | threat research, toy cryptanalysis, randomness research | benchmarking engine (G.2), migration (G.3) |
| G.3 PQC Migration | discovery, CBOM, risk, planning, workflow | interop testing (G.5), benchmarking (G.2) |
| G.4 Threat Modelling & Education | threat models, curriculum, assessment | research engine (G.1), migration (G.3) |
| G.5 Integration Testing | test engine, interop matrix, evidence | benchmarking (G.2), migration planning (G.3) |

### 0.6 Evidence vocabulary used everywhere

| Label | Meaning | Example |
|---|---|---|
| **measured** | observed on real equipment/software, with environment | hash timing on this laptop |
| **simulated** | produced by a model or simulator | Monte Carlo BER, toy Shor counts |
| **analytical** | closed-form result | $Q(\sqrt{2E_b/N_0})$ |
| **estimated** | model-based estimate with named assumptions | surface-code physical qubits |
| **published_estimate** | quoted verbatim from a cited source | Gidney–Ekerå (2021) |
| **assumed / user_supplied** | an input the organisation owns | CRQC timeline $z$, reach tables, prices |
| **synthetic** | generated test data | `synthetic_instance(...)` |
| **recommended** | optimisation output not yet approved or deployed | routing plan |

### 0.7 Verified quick tour

```python
import sys
sys.path[:0] = ["quflow-digital-infrastructure", "quflow-quantum-security"]
import quflow_infra, quflow_qsec
from quflow_infra.core import scipy_available
from quflow_qsec.core import ALGORITHMS, standards_to_verify
print("quflow_infra", quflow_infra.__version__, "| quflow_qsec", quflow_qsec.__version__)
print("LP backend:", "HiGHS (SciPy)" if scipy_available() else "built-in two-phase simplex (NumPy)")
print("registry algorithms:", len(ALGORITHMS), "| facts flagged for primary-source verification:", len(standards_to_verify()))
```

*Verified output (executed at build, 0.88s):*

```text
quflow_infra 0.1.0 | quflow_qsec 0.1.0
LP backend: built-in two-phase simplex (NumPy)
registry algorithms: 27 | facts flagged for primary-source verification: 9
```

---
## 1. Network Graph Foundations, Paths and Multi-Layer Risk

### 1.1 The problem
Every Category F product reasons about a network: an IP backbone, a fronthaul ring, an optical mesh, a constellation,
a data-centre fabric. If each product invented its own graph model, results could not be combined. A routing plan from
F.1 could not be stress-tested by F.4. QuFlow therefore has **one ontology** (`quflow_infra.core.network`).

### 1.2 Formal model
A network is a directed multigraph $G=(V,L)$ where each link $\ell\in L$ has its own identity, endpoints
$(u_\ell,v_\ell)$, capacity $c_\ell$, latency $\tau_\ell$, cost $\kappa_\ell$, status, a set of shared-risk link groups
$\mathcal S_\ell$ and an *underlay* $U_\ell\subseteq L$ (the lower-layer links it rides on).

- **Full duplex.** An undirected link becomes two arcs $(\ell,u\to v)$ and $(\ell,v\to u)$, each with capacity $c_\ell$.
  Utilisation is $u_\ell=\max(\text{load}^{\to},\text{load}^{\leftarrow})/c_\ell$.
- **Parallel links.** Because links are first-class, two 10G links between the same routers are distinct. Path search
  runs on a *subdivided* graph $u\to\langle\ell\rangle\to v$ so that parallel links yield distinct paths.
- **Multi-layer risk.** $\text{risk}(\ell)=\{\text{srlg}:s\mid s\in\mathcal S_\ell\}\cup\bigcup_{m\in U_\ell}\text{risk}(m)$, and a
  link with an empty underlay contributes itself. Two paths are physically diverse iff their risk unions are disjoint.

### 1.3 Shortest paths and Yen's algorithm
Dijkstra solves single-source shortest paths with non-negative weights in $O((|V|+|E|)\log|V|)$. Yen's algorithm
enumerates the $k$ shortest *loopless* paths by repeatedly computing spur paths that deviate from previous paths at each
node. Paths come out in non-decreasing length, a property every lab asserts.

**Menger's theorem.** The maximum number of edge-disjoint $s$–$t$ paths equals the size of a minimum $s$–$t$ edge cut.
Max-flow min-cut gives both sides at once, so a disjoint-path set is *certified* by an equal-sized cut.

```python
from quflow_infra.core import Network, Node, Link, k_shortest_paths, edge_disjoint_paths
import networkx as nx
net = Network("course-ring")
for i in range(6):
    net.add_node(Node(f"R{i}", node_type="router"))
for i in range(6):
    net.add_link(Link(f"R{i}", f"R{(i + 1) % 6}", 10_000, latency_ms=1 + i % 3, id=f"ring{i}", srlgs={f"duct{i % 2}"}))
net.add_link(Link("R0", "R3", 4_000, latency_ms=4, id="chord"))
net.add_link(Link("R0", "R3", 4_000, latency_ms=6, id="chord_parallel"))      # parallel link, distinct path
net.validate()
for p in k_shortest_paths(net, "R0", "R3", k=4):
    print(f"{p.latency(net):4.1f} ms  links={p.link_ids}")
paths = edge_disjoint_paths(net, "R0", "R3")
print("link-disjoint paths:", len(paths), [p.link_ids for p in paths])
print("risk of each disjoint path:", [sorted(set().union(*[net.physical_risks(l) for l in p.link_ids])) for p in paths])
```

*Verified output (executed at build, 0.00s):*

```text
 4.0 ms  links=['chord']
 6.0 ms  links=['chord_parallel']
 6.0 ms  links=['ring0', 'ring1', 'ring2']
 6.0 ms  links=['ring5', 'ring4', 'ring3']
link-disjoint paths: 4 [['ring0', 'ring1', 'ring2'], ['ring5', 'ring4', 'ring3'], ['chord'], ['chord_parallel']]
risk of each disjoint path: [['link:ring0', 'link:ring1', 'link:ring2', 'srlg:duct0', 'srlg:duct1'], ['link:ring3', 'link:ring4', 'link:ring5', 'srlg:duct0', 'srlg:duct1'], ['link:chord'], ['link:chord_parallel']]
```

The two parallel chords are distinct paths. The ring halves are logically disjoint, but both include `duct0` and
`duct1` links, so they share physical risk. Chapter 11 turns this observation into a quantitative resilience analysis.

### 1.4 Reproducibility and governance primitives
- `Network.fingerprint()` is SHA-256 over canonical JSON. Any change to any datum changes it.
- `RunRecord` stores the input hash, configuration, solver, seed, environment and output hash.
- `ChangeRequest` has seven gates: permission, policy, constraint validation, simulation/pre-test, approval by someone
  *other than* the requester, rollback plan, and monitoring plan. It also requires a `CONFIGURATION_CAPABLE` integration.
  The audit log is a hash chain $h_i=H(e_i\|h_{i-1})$, so editing any entry invalidates every later hash.

### 1.5 Limitations and exercises
The ontology stores what you give it: wrong underlay data produces wrong diversity conclusions. *Exercises:* (1) prove
that a ring of $n$ nodes has edge connectivity 2; (2) show with Menger that adding one chord to a ring can raise
connectivity between its endpoints to 3; (3) explain why a fingerprint must hash *canonical* JSON.

---

## 2. Traffic Routing and Multi-Commodity Flow

### 2.1 The problem
Given demands $d=(s_d,t_d,b_d)$, decide how traffic flows so links are not overloaded, latency SLAs hold and a business
objective is optimised. This is the **multi-commodity flow** (MCF) problem: the computational heart of traffic
engineering (MPLS-TE, SR policies, SD-WAN path selection).

### 2.2 Node–arc formulation (exact, splittable)
Variables $x^d_a\ge0$ (Mb/s of demand $d$ on arc $a$) and $U$:
$$\min U\quad\text{s.t.}\quad\sum_{a\in\delta^+(v)}x^d_a-\sum_{a\in\delta^-(v)}x^d_a=\begin{cases}b_d&v=s_d\\-b_d&v=t_d\\0&\text{else}\end{cases},\qquad\sum_dx^d_a\le c_aU.$$
It is an LP, so polynomial and exact. Its weakness: per-path constraints (latency, hop limits) are not expressible.

### 2.3 Path formulation (restricted, SLA-capable)
Candidate paths $P_d$ (Yen, filtered by $\sum_{\ell\in p}\tau_\ell\le\Lambda_d$ and hop limits). Variables $f_{d,p}\ge0$:
$$\min U\ \text{ s.t. }\ \sum_{p\in P_d}f_{d,p}=b_d,\quad\sum_{d}\sum_{p\ni a}f_{d,p}\le c_aU.$$
This is a **restriction** of the arc LP, so $U^*_{\text{path}}\ge U^*_{\text{arc}}$, with equality once $P_d$ contains an
optimal support. Column generation would price new paths using the LP duals; QuFlow exposes $k$ and states the scope in
the model card.

**Lexicographic tie-break.** Many flows achieve $U^*$. A second LP minimises total latency
$\sum f_{d,p}\lambda_p$ subject to $\text{load}_a\le c_aU^*(1+10^{-9})$, so the returned routing is sensible, not arbitrary.

### 2.4 Other objectives
| Objective | LP | Interpretation |
|---|---|---|
| `minimize_congestion` | $\min U$ | headroom maximisation |
| `minimize_cost` | $\min\sum\kappa_pf_p$, load $\le u_{\max}c$ | cheapest feasible routing; *relaxed* to min-congestion if infeasible, with the relaxation recorded |
| `minimize_latency` | $\min\sum\lambda_pf_p$ | delay-optimal |
| `maximize_throughput` | $\max\sum w_d\,\text{acc}_d$, acc $\le b_d$ | admission control; rejected traffic is reported |

### 2.5 Worked example: closed form, then LP
For two parallel links with capacities $c_1,c_2$ and one demand $b$: $U^*=b/(c_1+c_2)$ and $f_i^*=c_iU^*$. If one link had
lower utilisation, shifting flow onto it would reduce the maximum. That is a contradiction, so both links are equally
loaded at the optimum.

```python
from quflow_infra.network import RoutingOptimizer, TrafficDemand
two = Network("par"); two.add_nodes(["A", "B"])
two.add_link(Link("A", "B", 100, 1, id="L1")); two.add_link(Link("A", "B", 50, 2, id="L2"))
r = RoutingOptimizer("minimize_congestion").optimize(two, [TrafficDemand("A", "B", 90)])
print("U* =", round(r.max_utilization, 6), "closed form =", 90 / 150, "| split:",
      [(p.link_ids[0], round(f, 2)) for p, f in r.routes["A->B"]], "| scope:", r.model_card.scope)
d = [TrafficDemand("R0", "R3", 12_000), TrafficDemand("R1", "R4", 6_000)]
arc = RoutingOptimizer().optimize(net, d, formulation="arc")
path = RoutingOptimizer(k_paths=2).optimize(net, d)
print(f"ring: arc LP U*={arc.max_utilization:.4f}  path LP(k=2) U*={path.max_utilization:.4f}  (restriction gap {path.max_utilization - arc.max_utilization:.4f})")
strict = RoutingOptimizer().optimize(net, d, {"maximum_link_utilization": 0.5})
print("with u_max=0.5:", strict.status.value, [(v.constraint, v.subject, round(v.amount, 3)) for v in strict.feasibility.hard_violations][:2])
```

*Verified output (executed at build, 0.08s):*

```text
U* = 0.6 closed form = 0.6 | split: [('L1', 60.0), ('L2', 30.0)] | scope: optimal over candidate path set (k=6, weight=latency)
ring: arc LP U*=0.6429  path LP(k=2) U*=1.5000  (restriction gap 0.8571)
with u_max=0.5: infeasible [('maximum_link_utilization', 'network', 0.143)]
```

The last line is the course's first major principle: **infeasibility is reported, never hidden**. The best achievable
utilisation exceeds 0.5, so the status is `infeasible` and the violated limit is quantified.

### 2.6 Unsplittable routing and QUBO
Single-path routing (one LSP per demand) is NP-hard. QuFlow solves it exactly by enumeration when the candidate product
is small, and by greedy plus first-improvement local search otherwise. The splittable LP gives a lower bound, so
$U^*_{\text{LP}}\le U^*_{\text{unsplit}}$. As a QUBO: $x_{d,p}\in\{0,1\}$,
$E=\sum_ac_a^{-2}(\sum_{d,p\ni a}b_dx_{d,p})^2+A\sum_d(\sum_px_{d,p}-1)^2$. The quadratic load term is a congestion
*proxy*, so decoded samples are re-scored on true max utilisation. The penalty $A=\max_i(|a_i|+\sum_j|b_{ij}|)+\text{margin}$
bounds any single-flip gain, so violating one-hot never pays.

### 2.7 Validation, limitations, exercises
Validation: closed forms, path ≥ arc, LP bound ≤ unsplit, independent re-check of capacity and latency. Limitations:
flow-level (no queueing, TCP dynamics or protocol convergence). *Exercises:* derive the LP dual of min-congestion MCF and
interpret the dual variables as link prices; show the path LP is exact when $k$ equals the number of simple paths.

---

## 3. Congestion Management and Capacity Planning

### 3.1 Utilisation, bottlenecks and scale invariance
For splittable min-congestion routing, scaling all demands by $s$ scales every feasible flow, and the constraints
$f\le cU$ are homogeneous, so $U^*(sb)=sU^*(b)$. The *saturation factor* is $1/U^*$: uniform growth the network absorbs
before some link reaches 100%. This shortcut is exact only for this LP. It fails for unsplittable routing or when latency
filters change the candidate set.

### 3.2 Scenario analysis
A scenario modifies the network (failed links/nodes/SRLGs, capacity changes, added links) and the demands (scale). Each is
re-optimised. Two subtle facts, both demonstrated in the labs:

1. **Connected ≠ usable.** After a failure the graph may stay connected while $U^*_\sigma>1$.
2. **Path-restricted LPs are not monotone under failures.** Removing a link changes the k-shortest candidate set, which can
   expose new path combinations. Only the exact arc LP guarantees $U^*(G\setminus\sigma)\ge U^*(G)$, which is why
   `run_scenarios(..., formulation="arc")` exists.

```python
from quflow_infra.network import Scenario, run_scenarios, scale_demands
out = run_scenarios(net, d, [Scenario("cut ring0", failed_links=["ring0"]), Scenario("duct0 cut", failed_srlgs=["duct0"]),
                             Scenario("surge x1.4", demand_scale=1.4)], formulation="arc")
for o in out:
    print(f"{o.scenario:12s} U*={o.max_utilization:.3f} overloaded={o.overloaded_links} unserved={o.unserved_mbps}")
u1 = RoutingOptimizer().optimize(net, d, formulation="arc").max_utilization
print("saturation factor 1/U* =", round(1 / u1, 3))
```

*Verified output (executed at build, 0.03s):*

```text
baseline     U*=0.643 overloaded=[] unserved=0
cut ring0    U*=0.667 overloaded=[] unserved=0
duct0 cut    U*=0.000 overloaded=[] unserved=18000.0
surge x1.4   U*=0.900 overloaded=[] unserved=0
saturation factor 1/U* = 1.556
```

### 3.3 Capacity planning
Uniform scaling by $\alpha=U^*/u_{\text{target}}$ meets any target: an exact *upper bound* on investment. Targeted
upgrades (bottlenecks only, iterate) must beat it to justify complexity. Planning against a *scenario set* (N-1 + SRLG +
surge) is robust optimisation: $\min\text{cost}$ s.t. $\max_\sigma U^*_\sigma\le u_{\text{target}}$.

### 3.4 Latency SLAs
A latency budget $\Lambda$ shrinks the candidate set monotonically, so $U^*(\Lambda)$ is non-increasing in $\Lambda$.
Below the shortest-path latency the demand has no admissible path: status `no_path`, never a fake route.

---

## 4. Network Topology Design and Base-Station Placement

### 4.1 Candidate link selection
$\min\sum_\ell c_\ell y_\ell$ s.t. the selected graph is $k$-edge-connected, $\sum c_\ell y_\ell\le B$. For $k=1$ an optimal
design is a spanning tree, so the optimum is the MST weight (Kruskal: sort edges and add those that do not create a cycle).
For $k=2$ (survivable design) the problem is NP-hard. QuFlow solves it exactly by enumerating subsets in increasing cost
(≤ 18 candidates) and heuristically by MST plus greedy bridge covering (cheapest cost per bridge removed) plus
reverse-delete pruning.

```python
import itertools, random
from quflow_infra.network import TopologyOptimizer
rng = random.Random(4)
sites = ["A", "B", "C", "D", "E"]
cands = [Link(a, b, 100, id=f"{a}{b}", install_cost=rng.randint(1, 20)) for a, b in itertools.combinations(sites, 2)]
for k in (1, 2):
    ex = TopologyOptimizer().optimize(sites, cands, constraints={"minimum_connectivity": k})
    he = TopologyOptimizer().optimize(sites, cands, constraints={"minimum_connectivity": k}, method="heuristic")
    print(f"k={k}: exact cost {ex.total_cost} {sorted(ex.new_links)} | heuristic cost {he.total_cost} | connectivity {ex.edge_connectivity}")
tight = TopologyOptimizer().optimize(sites, cands, budget=ex.total_cost - 1, constraints={"minimum_connectivity": 2})
print("budget one below optimum ->", tight.status.value, [(v.constraint, v.amount) for v in tight.feasibility.hard_violations])
```

*Verified output (executed at build, 0.53s):*

```text
k=1: exact cost 11.0 ['AD', 'BE', 'CD', 'CE'] | heuristic cost 11.0 | connectivity 1
k=2: exact cost 19.0 ['AB', 'AD', 'BE', 'CD', 'CE'] | heuristic cost 19.0 | connectivity 2
budget one below optimum -> infeasible [('budget', 1.0)]
```

### 4.2 Capacity awareness
Connectivity-optimal designs concentrate traffic. QuFlow checks the chosen design with min-congestion routing and flags
$U^*>u_{\max}$. Joint capacitated design (link sizes as integer variables) is the next roadmap step.

### 4.3 Base-station placement
**Maximum coverage:** choose $p$ sites maximising covered demand. Coverage uses a propagation model. The labs use the
log-distance law $PL(d)=PL_0+10n\log_{10}(d/d_0)$ with *illustrative* parameters, and real planning must use calibrated,
terrain-aware tools. The covered-demand function is monotone submodular, so greedy achieves
$f(S_g)\ge(1-1/e)f(S^*)$ (Nemhauser–Wolsey–Fisher 1978). Distance alone is never a complete coverage model.

---

## 5. Spectrum Allocation and Channel Optimisation

### 5.1 Model
Cells $I$, channels $C$ ordered by frequency, authorised sets $A_i\subseteq C$ (licence, band, regulatory power), demands
$k_i$, interference weights $w_{ij}\ge0$ from a propagation tool or measurements, hard threshold $\theta$, and
adjacent-channel factor $\alpha$:
$$\min_{S}\sum_{i<j}w_{ij}\left(|S_i\cap S_j|+\alpha\,\#\{(c,c')\in S_i\times S_j:\text{adj}(c,c')\}\right)$$
$$\text{s.t. }|S_i|=k_i,\ S_i\subseteq A_i,\ S_i\cap S_j=\emptyset\text{ if }w_{ij}\ge\theta,\ \text{no adjacent channels within a cell.}$$
With $k_i=1$, $\alpha=0$ and only hard pairs, this is **graph colouring**: the minimum number of channels for zero
co-channel interference is the chromatic number $\chi(G)$, sandwiched by $\omega(G)\le\chi(G)\le\text{DSATUR}(G)$.

### 5.2 Algorithms
- **DSATUR-style greedy**: most-constrained cell first (saturation, then demand, then total coupling).
- **Tabu search**: single-channel swaps with tenure 7 and aspiration (a tabu move is allowed if it beats the best).
- **Branch-and-bound**: DFS over cells, options sorted by incremental cost, pruning when partial $\ge$ incumbent. All
  terms are non-negative, so the partial cost is a valid bound. Node and time limits give `timed_out`, never a false `optimal`.
- **QUBO**: $x_{i,c}$, k-hot equality penalties, hard-pair and co-site penalties with the single-flip bound.

```python
from quflow_infra.telecom import SpectrumOptimizer, synthetic_instance
tn, g = synthetic_instance(8, 4, seed=1)
for m in ("greedy", "tabu", "exact", "qubo"):
    kw = {"num_reads": 6, "sweeps": 200} if m == "qubo" else {}
    r = SpectrumOptimizer(method=m, tabu_iterations=300, **kw).optimize(tn, g)
    print(f"{m:6s} {r.status.value:11s} residual interference={r.objective:.4f} feasible={r.feasibility.feasible} channels_used={r.metrics['channels_used']}")
print("note on every result:", r.feasibility.notes[0][:90], "...")
print("data label:", r.feasibility.notes[1])
```

*Verified output (executed at build, 0.30s):*

```text
greedy approximate residual interference=0.5204 feasible=True channels_used=4
tabu   approximate residual interference=0.5204 feasible=True channels_used=4
exact  optimal     residual interference=0.4456 feasible=True channels_used=4
qubo   approximate residual interference=0.7011 feasible=True channels_used=4
note on every result: A computationally valid assignment is not a regulatory authorisation: confirm licence term ...
data label: interference weights are SYNTHETIC test data, not propagation results
```

### 5.3 Regulation and honesty
A computationally valid assignment is **not** a licence. Authorised sets must come from licences and coordination
agreements, and every result carries that note. When constraints cannot be met the status is `infeasible` with the named
violation, not the "least bad" overlap passed off as acceptable.

---
## 6. 5G/6G Radio Scheduling and Carrier-Aggregation Configuration

### 6.1 Resource grid and capacity
In 5G NR a physical resource block (PRB) is 12 subcarriers; with numerology $\mu$ the subcarrier spacing is
$15\cdot2^\mu$ kHz and a slot (14 OFDM symbols) lasts $1/2^\mu$ ms. With spectral efficiency $\eta(\text{CQI})$ from
TS 38.214 Table 5.2.2.1-2 and overhead OH:
$$\text{bits/PRB/slot}=\eta\cdot12\cdot14\cdot(1-\text{OH}),\qquad R=N_{\text{PRB}}\cdot\frac{\text{bits/PRB/slot}}{T_{\text{slot}}}.$$
This is an upper-bound model (no MIMO layers, HARQ, BLER targets or control region) and is labelled as such.

### 6.2 Scheduling policies
- **Round robin:** equal turns, ignores channel quality.
- **Max-throughput:** $u^*(t,n)=\arg\max_ur_{u,n}(t)$. It maximises sum rate and starves the cell edge.
- **Proportional fair:** $u^*=\arg\max_u r_{u,n}(t)/\bar R_u(t)$ with $\bar R_u(t+1)=(1-\frac1{t_c})\bar R_u+\frac1{t_c}r_u(t)$.
  It asymptotically maximises $\sum_u\log\bar R_u$, balancing efficiency and fairness.

**Jain's index** $J=(\sum x)^2/(n\sum x^2)\in[1/n,1]$ is scale-invariant and measures *equality*, not adequacy, so pair it
with a cell-edge (5th percentile) throughput.

```python
import sys
sys.path[:0] = ["quflow-digital-infrastructure", "quflow-quantum-security"]
from quflow_infra.telecom import compare_policies, synthetic_cqi
users = [f"U{i}" for i in range(6)]
for r in compare_policies(users, 25, synthetic_cqi(6, 300, 25, seed=3)):
    print(f"{r.policy:18s} total={r.total_throughput_mbps:7.2f} Mb/s  Jain={r.fairness_index:.3f}  edge={r.cell_edge_mbps:.3f} [{r.value_kind}]")
```

*Verified output (executed at build, 0.55s):*

```text
round_robin        total=  14.10 Mb/s  Jain=0.643  edge=0.403 [simulated]
max_throughput     total=  30.21 Mb/s  Jain=0.259  edge=0.001 [simulated]
proportional_fair  total=  20.39 Mb/s  Jain=0.704  edge=0.834 [simulated]
```

### 6.3 Carrier-aggregation link configuration (research benchmark)
**Industry reference.** SoftBank (29 July 2025) described a proof of concept that formulated the selection of CA
relationships between 5G base stations as a combinatorial problem solved with an *Ising machine*, and reported
context-specific gains in a Tokyo trial. Ising machines can be classical, quantum-inspired or quantum. QuFlow does not
attribute the result to gate-based quantum computing, does not reuse its figures, and lists the programme details to
verify from primary sources.

**Model.** Candidate links $\ell=(a,b)$ with gain $g_\ell$ (coverage opportunity, an input), per-site limits $m_b$, a
compatibility mask and conflict pairs:
$$\max\sum_\ell g_\ell y_\ell\ \text{ s.t. }\sum_{\ell\ni b}y_\ell\le m_b,\ \ y_a+y_b\le1\ \forall(a,b)\in\mathcal C,\ y\in\{0,1\}.$$
With $m_b=1$ and no conflicts this is maximum-weight matching (polynomial). General $m_b$ gives b-matching, and side
conflicts make it NP-hard. Branch-and-bound uses the bound $\text{val}+\sum_{\text{remaining}}g^+$. In the QUBO, degree
limits become $(\sum y+\sum_s2^sz_s-m)^2$ with $\lceil\log_2(m+1)\rceil$ slack bits per site.

```python
from quflow_infra.telecom import carrier_aggregation as ca
p = ca.synthetic_ca_problem(14, seed=2)
print(ca.benchmark(p, runs=2, num_reads=5, sweeps=200).table())
print("suitability:", ca.suitability(p).verdict)
```

*Verified output (executed at build, 0.43s):*

```text
method                       kind                    objective  feasible      gap    time_s
branch_and_bound             exact                     55.4640      1.00   0.000%    0.0639
greedy                       classical_heuristic       53.2720      1.00   3.952%    0.0001
local_search                 classical_heuristic       53.2720      1.00   3.952%    0.0013
qubo:simulator               classical_heuristic       42.8790      1.00  22.690%    0.1809
suitability: research_only
```

The annealed QUBO is a *classical heuristic* here, and the table shows its gap to the proven optimum. That is the honest
form of a quantum-optimisation research benchmark.

---

## 7. Optical Network Routing and Spectrum Assignment (RMSA)

### 7.1 Elastic optical networks
Each fibre carries $S$ frequency slots (e.g. 12.5 GHz). A lightpath of rate $R$ over a path of length $L$ uses the most
efficient modulation $f$ whose reach $\ge L$, needing $n=\lceil R/C_f\rceil+g$ slots (with guard $g$). Constraints:
**continuity** (the same slot indices on every link), **contiguity** (adjacent slots) and **non-overlap**:
$$\text{feasible starts}=\{s:\ \forall\ell\in p,\ \text{slots }s..s+n-1\text{ free on }\ell\}.$$
Two half-empty fibres can still block a request when their free slots do not align. Optical channels are not divisible IP
bandwidth.

### 7.2 Heuristics and metrics
KSP-first-fit tries $k$ shortest paths and takes the lowest feasible start. Most-used packs onto slots already busy
elsewhere. Metrics: blocking ratio, utilisation, and external fragmentation $F_\ell=1-\frac{\text{largest free block}}{\text{free slots}}$.
Online processing gives a non-decreasing blocked count over request prefixes.

```python
from quflow_infra.network.optical import LightpathRequest, rmsa, verify_rmsa, choose_format
print("format for 400G at 300/900/2000 km:", [choose_format(L, 400) for L in (300, 900, 2000)])
opt = Network("opt")
for i in range(5):
    opt.add_node(Node(f"O{i}", node_type="optical_node"))
for i in range(5):
    opt.add_link(Link(f"O{i}", f"O{(i + 1) % 5}", 1e5, distance_km=300 + 80 * i))
reqs = [LightpathRequest(f"R{i}", f"O{i % 5}", f"O{(i + 2) % 5}", [100, 200, 400][i % 3]) for i in range(14)]
for pol in ("first_fit", "most_used"):
    res = rmsa(opt, reqs, slots=32, policy=pol)
    frag = res.fragmentation()
    print(f"{pol:10s} blocking={res.blocking_ratio:.3f} util={res.utilisation():.3f} mean frag={sum(frag.values()) / len(frag):.3f} verify={verify_rmsa(res, 32)}")
```

*Verified output (executed at build, 0.03s):*

```text
format for 400G at 300/900/2000 km: [('16QAM', 9), ('8QAM', 12), ('QPSK', 17)]
first_fit  blocking=0.357 util=0.725 mean frag=0.182 verify=[]
most_used  blocking=0.357 util=0.725 mean frag=0.182 verify=[]
```

The reach table is an *assumption*; real designs need GSNR/OSNR validation (e.g. GNPy).

---

## 8. Satellite Communication Scheduling

### 8.1 Time-varying graphs
A contact $c=(a,b,[t_s,t_e),r,\delta)$ exists only inside its window. Earliest-arrival routing (the core of Contact Graph
Routing) runs Dijkstra on arrival time. From node $u$ at time $t$ over contact $c$:
$$t_{\text{tx}}=\max(t,t_s),\qquad \text{feasible iff }t_{\text{tx}}+B/r\le t_e\ \text{and residual volume}\ge B,\qquad t_{\text{arr}}=t_{\text{tx}}+B/r+\delta.$$
Contact plans are FIFO: departing later never arrives earlier. Windows come from orbit propagation (Skyfield, Orekit, STK)
as inputs. Satellite links are never assumed continuous.

### 8.2 Downlink scheduling
Each request needs $V/r$ seconds inside a (satellite, ground-station) window. An antenna serves one satellite at a time.
Greedy list scheduling by priority and earliest window, plus exhaustive search over orders for small sets, gives an
optimum *among list schedules*, explicitly not a full MILP proof.

```python
from quflow_infra.network.satellite import Contact, DownlinkRequest, earliest_arrival, schedule_contacts
cs = [Contact("c1", "SAT1", "GS1", 0, 600, 10), Contact("isl", "SAT1", "SAT2", 100, 700, 50, 0.01),
      Contact("c3", "SAT2", "GS2", 300, 900, 20)]
for t0 in (0, 400, 950):
    r = earliest_arrival(cs, "SAT1", "GS2", t0, size_mb=500)
    print(f"bundle 500 MB from t0={t0}: ", (r.hops, round(r.arrival_s, 2)) if r else "no route (windows closed)")
print(schedule_contacts([DownlinkRequest("d1", "SAT1", 3000, 2), DownlinkRequest("d2", "SAT2", 5000, 3)], cs, {"GS1", "GS2"}))
```

*Verified output (executed at build, 0.00s):*

```text
bundle 500 MB from t0=0:  (['isl', 'c3'], 325.0)
bundle 500 MB from t0=400:  (['isl', 'c3'], 435.01)
bundle 500 MB from t0=950:  no route (windows closed)
ContactSchedule(assignments={'d2': ('c3', 300, 550.0), 'd1': ('c1', 0, 300.0)}, unscheduled=[], value=5.0, method='exhaustive_over_orders', proven_optimal=False)
```

---

## 9. Data-Centre and Cloud Workload Scheduling

### 9.1 Heterogeneity
Job $j$ is compatible with node $n$ iff the GPU model is allowed, per-GPU memory $\ge$ need, GPU count $\le$ node GPUs,
interconnect fits (tensor-parallel jobs need NVLink), and CPU/RAM fit. Durations scale by an operator-supplied
`relative_speed`: estimates, never invented speed-ups.

### 9.2 Snapshot placement (multi-dimensional GAP)
$$\max\sum_jw_j\sum_ny_{jn}-\epsilon\sum_{j,n}\text{rank}(n)y_{jn}\ \text{ s.t. }\sum_ny_{jn}\le1,\ \sum_jg_jy_{jn}\le G_n\ (\text{and CPU, RAM}).$$
The $\epsilon$ tie-break keeps scarce fast GPUs free. Exact branch-and-bound uses the bound $\sum$ best remaining values.
A QUBO variant exists with at-most-one and slack-encoded capacity penalties.

### 9.3 Time-based policies
Event-driven simulation: FIFO first-fit (the baseline proxy for a simple existing scheduler, with head-of-line blocking),
priority and EDF with completion-time-aware best fit, and EASY backfilling (later jobs may jump ahead if they finish
before the head's reservation, or use nodes the head cannot). Metrics: makespan, mean job completion time, deadline
misses, GPU utilisation, mean stranded GPUs, and estimated energy.

```python
from quflow_infra.cloud import compare_policies, mvp_reference_cluster, WorkloadOptimizer
c = mvp_reference_cluster()
print(c.summary())
for pol, m in compare_policies(c)["results"].items():
    print(f"{pol:18s} JCT={m['mean_jct_s']:7.0f}s ({m['mean_jct_s_vs_baseline']:+.1%}) misses={m['deadline_misses']} "
          f"util={m['gpu_utilisation']:.3f} stranded={m['mean_stranded_gpus']:.2f} [simulated]")
snap = WorkloadOptimizer(method="greedy").optimize(c)
print("snapshot placement:", snap.status.value, snap.metrics)
```

*Verified output (executed at build, 0.02s):*

```text
{'nodes': 12, 'gpus': 32, 'gpu_models': {'GPU-80G-NVL': 16, 'GPU-48G': 8, 'GPU-24G': 8}, 'jobs': 20, 'unplaceable_jobs': []}
fifo_first_fit     JCT=   4348s (+0.0%) misses=1 util=0.261 stranded=0.07 [simulated]
priority_best_fit  JCT=   3211s (-26.1%) misses=0 util=0.444 stranded=3.46 [simulated]
edf_best_fit       JCT=   3392s (-22.0%) misses=0 util=0.296 stranded=2.17 [simulated]
easy_backfill      JCT=   3392s (-22.0%) misses=0 util=0.296 stranded=2.17 [simulated]
snapshot placement: approximate {'placed': 18, 'unplaced': 2, 'weighted_placed': 43.0, 'gpu_allocated': 32, 'gpu_total': 32, 'gpu_allocation_ratio': 1.0, 'stranded_gpus': 0}
```

A design lesson from building this SDK: "least-capable fit" is right for *snapshot* placement (keep fast GPUs free) but
wrong for *time-based* scheduling, where it lengthens completion times. The scheduler therefore uses completion-time-aware
best fit, and the lab results show why.

---

## 10. Data-Centre Energy, Cooling and Edge Allocation

### 10.1 Price/carbon-aware time shifting (LP)
$$\min\sum_{j,h}(p_h+\lambda c_h)e_{jh}\ \text{ s.t. }\sum_{h\in[r_j,d_j)}e_{jh}=E_j,\ 0\le e_{jh}\le P_j,\ \sum_je_{jh}\le\text{cap}_h-\text{base}_h.$$
Sweeping $\lambda$ traces the cost–carbon Pareto frontier: carbon is non-increasing and cost non-decreasing in $\lambda$.
Prices and carbon intensities are inputs with provenance.

### 10.2 Power and cooling
Rack load $=\text{idle}+\sum\text{draw}\le$ the PDU limit is a hard electrical-safety constraint, never traded for cost.
Thermal screening uses $T_{\text{inlet}}\approx T_{\text{supply}}+\kappa\cdot\text{load}$ with an operator-calibrated
$\kappa$. That is a proxy, not CFD. Accurate cooling optimisation needs facility telemetry and validated thermal tools.

### 10.3 Edge versus cloud
$\min\sum_s c_{x(s)}d_s+M\cdot\#\{\ell(u_s,x(s))>L_s\}$ s.t. site capacities. Latency-critical services claim scarce edge
capacity first. Portability between runtimes must be verified, not assumed.

```python
from quflow_infra.cloud.energy import BatchJob, shift_batch_jobs, rack_power_check, thermal_headroom
price = [0.30, 0.28, 0.12, 0.10, 0.22, 0.40, 0.06, 0.05]
carbon = [450, 430, 300, 280, 350, 500, 150, 120]
for lam in (0.0, 0.002):
    r = shift_batch_jobs([BatchJob("train", 40, 10, 0, 8), BatchJob("etl", 20, 10, 1, 6)], price, 15, carbon=carbon, carbon_weight=lam)
    co2 = sum(c * sum(r["plan_kwh"][j][h] for j in r["plan_kwh"]) for h, c in enumerate(carbon))
    print(f"lambda={lam}: cost={r['energy_cost']:.2f} (ASAP {r['asap_energy_cost']:.2f}) carbon={co2:.0f} g peak={r['peak_kw']} kW")
rp = rack_power_check({"a": "n1", "b": "n2"}, {"a": 4.0, "b": 4.5}, {"n1": "R1", "n2": "R1"}, {"R1": 8.0}, {"R1": 0.8})
print("rack check:", rp, "| headroom:", thermal_headroom(rp["rack_load_kw"], 18, {"R1": 0.8}))
```

*Verified output (executed at build, 0.01s):*

```text
lambda=0.0: cost=6.60 (ASAP 12.00) carbon=14900 g peak=15.0 kW
lambda=0.002: cost=36.40 (ASAP 12.00) carbon=14900 g peak=15.0 kW
rack check: {'rack_load_kw': {'R1': 9.3}, 'violations_kw': {'R1': 1.3}, 'safe': False} | headroom: {'R1': 1.56}
```

---
## 11. Network Resilience Planning and Fault Diagnosis

### 11.1 Reliability, availability and resilience are different
- **Reliability** $R(t)$: probability of no failure during $[0,t]$.
- **Availability** $A$: long-run fraction of time in service; for an alternating renewal process, $A=\frac{\text{MTBF}}{\text{MTBF}+\text{MTTR}}$.
- **Resilience**: the ability to keep essential services and recover, which covers capacity after failure, cascades,
  common-mode events and restoration.

### 11.2 Mathematics
Independent components: $R_s=\prod R_i$, $R_p=1-\prod(1-R_i)$, and k-of-n by the DP
$P_{m}^{(i)}=P_m^{(i-1)}(1-r_i)+P_{m-1}^{(i-1)}r_i$. Lifetimes: exponential $R(t)=e^{-t/\text{MTBF}}$ (constant hazard)
or Weibull $R(t)=e^{-(t/\eta)^\beta}$ ($\beta<1$ infant mortality, $\beta>1$ wear-out). Two-terminal reliability of a
general graph is #P-hard: exact state enumeration for small graphs, Monte Carlo with a Wilson interval otherwise.
**Independence is an assumption.** SRLGs model common-mode events and break it.

```python
from quflow_infra.resilience import (series, parallel, k_out_of_n, availability, downtime_minutes_per_year,
                                     two_terminal_reliability_exact, two_terminal_reliability_mc)
for nines in (0.99, 0.999, 0.9999, 0.99999):
    print(f"A={nines}: {downtime_minutes_per_year(nines):8.1f} min/yr")
for l in net.links.values():
    l.availability = 0.999
ex = two_terminal_reliability_exact(net, "R0", "R3")
mc = two_terminal_reliability_mc(net, "R0", "R3", samples=20000, seed=1)
mc_srlg = two_terminal_reliability_mc(net, "R0", "R3", samples=20000, seed=1, srlg_failure={"duct0": 0.001, "duct1": 0.001})
print(f"exact (independent)={ex:.8f}  MC={mc.estimate:.6f} [{mc.ci_low:.6f},{mc.ci_high:.6f}]  MC with duct events={mc_srlg.estimate:.6f}")
```

*Verified output (executed at build, 2.11s):*

```text
A=0.99:   5259.6 min/yr
A=0.999:    526.0 min/yr
A=0.9999:     52.6 min/yr
A=0.99999:      5.3 min/yr
exact (independent)=1.00000000  MC=1.000000 [0.999808,1.000000]  MC with duct events=1.000000
```

### 11.3 Structural analysis
Bridges and articulation points come from Tarjan's DFS in $O(|V|+|E|)$; parallel links are never bridges. Minimum cuts
come from max-flow. *Service diversity* compares logical disjoint paths with physically diverse ones (risk-set
disjointness). Centrality is context, not a probability.

### 11.4 Failure simulation and cascades
Each scenario is evaluated for connectivity *and* capacity (re-optimised routing via the shared F.1 engine). The optional
overload-trip cascade removes links above a trip utilisation and repeats until stable. That is a simplified model,
explicitly not a protocol or physical cascade model.

### 11.5 Redundancy and restoration
**Redundancy:** $\min_z\sum_{\sigma\in\Sigma}\sum_sw_s\,\text{disruption}_s(\sigma,z)$ s.t. budget, with $\Sigma$ = all single
links plus all SRLGs. A backup in the same duct scores near zero against the duct scenario, which is how the optimiser
avoids the classic "redundant but not diverse" trap without any special rule.
**Restoration:** minimise $\sum_sw_sT_s$ with crews, repair durations and precedence (power before routers). Small cases use
exhaustive orders; larger ones use a look-ahead rule (weighted services unlocked per repair hour).

### 11.6 Fault diagnosis
Under a single-failure hypothesis $h$, predicted symptoms are $D(h)$. All $h$ with $D(h)=$ observed are *consistent*, and
there may be several (a link and the router behind it). Correlation is not causation, so diagnosis returns ranked
hypotheses for engineers to validate with telemetry.

```python
from quflow_infra.resilience import ResilienceModel, Service, FailureScenario, RedundancyOptimizer, service_diversity
m = ResilienceModel(net, [Service("core", "R0", "R3", 8000, "critical"), Service("biz", "R1", "R4", 3000, "medium")])
print("diversity(core):", {k: v for k, v in service_diversity(m)["core"].items() if k != "paths"})
print("duct0 cut:", m.simulate(FailureScenario("duct0", failed_srlgs=["duct0"])).to_dict()["impacted_services"])
cands = [Link("R1", "R4", 10000, 3, id="same_duct", install_cost=10, srlgs={"duct1"}),
         Link("R1", "R4", 10000, 4, id="new_corridor", install_cost=25, srlgs={"corridorX"})]
rr = RedundancyOptimizer().optimize(m, cands, budget=25)
print("redundancy:", rr.status.value, rr.recommended_redundancy, f"{rr.baseline_objective:.1f} -> {rr.objective_value:.1f}",
      "| per-candidate benefit:", {k: round(v, 1) for k, v in rr.per_candidate_benefit.items()})
```

*Verified output (executed at build, 0.05s):*

```text
diversity(core): {'logical_disjoint_paths': 4, 'physically_diverse_paths': 4, 'shared_risks': ['srlg:duct0', 'srlg:duct1'], 'min_node_cut': None}
duct0 cut: ['biz']
redundancy: optimal ['new_corridor'] 6.0 -> 0.0 | per-candidate benefit: {'same_duct': 3.0, 'new_corridor': 6.0}
```

---

## 12. Network Anomaly Detection and Telecom Fraud Indicators

### 12.1 Detectors
- **Robust z (Iglewicz–Hoaglin):** $M_i=0.6745(x_i-\tilde x)/\text{MAD}$, flag $|M_i|>3.5$. The median and MAD have a 50%
  breakdown point, so outliers cannot mask each other the way they inflate a standard deviation.
- **EWMA:** $z_t=\lambda x_t+(1-\lambda)z_{t-1}$ with limits $\mu\pm L\sigma\sqrt{\frac{\lambda}{2-\lambda}(1-(1-\lambda)^{2t})}$. It
  is sensitive to small persistent drifts.
- **CUSUM:** $S^+_t=\max(0,S^+_{t-1}+z_t-k)$, alarm at $S^+_t>h$ with a restart after each alarm. For a shift $\delta$ and
  $k=\delta/2$ the delay is approximately $h/(\delta-k)$.
- **Self-baselined usage surge (fraud indicator):** flag if today's events $\ge r\times$ the subscriber's own 7-day mean and
  above a floor. SIM-box-like surges stand out without penalising legitimately heavy users.

### 12.2 Evaluation and governance
Precision $TP/(TP+FP)$ and recall $TP/(TP+FN)$ trade off through the threshold. Every alert is an `unconfirmed` lead, never
a confirmed root cause or fraud verdict. Fraud decisions belong to investigation and fraud-analytics owners.

```python
import numpy as np
from quflow_infra.network.anomaly import robust_z, cusum, ewma, usage_surge, detection_metrics
rng = np.random.default_rng(7)
x = rng.normal(100, 5, 300); x[200:] += 15; x[[60, 120]] += 60
print("robust z:", [a.index for a in robust_z(x)], "| CUSUM:", [a.index for a in cusum(x)][:4], "| EWMA first:", ewma(x)[0].index)
print("metrics vs truth [60,120,200]:", detection_metrics(robust_z(x) + cusum(x)[:3], [60, 120, 200], tolerance=5))
recs = [{"subscriber": s, "day": d, "events": (400 if (s == "simbox" and d == 7) else 20)} for s in ("alice", "simbox", "bob") for d in range(8)]
print("fraud indicators:", [(a.series, a.score, a.status) for a in usage_surge(recs)])
```

*Verified output (executed at build, 0.02s):*

```text
robust z: [60, 120] | CUSUM: [60, 120, 199, 201] | EWMA first: 60
metrics vs truth [60,120,200]: {'tp': 3, 'fp': 2, 'fn': 0, 'precision': 0.6, 'recall': 1.0, 'f1': 0.7499999999999999}
fraud indicators: [('simbox', 20.0, 'unconfirmed')]
```

---

## 13. Communications Research Lab

### 13.1 Modulation
Gray-coded BPSK, QPSK, M-PSK and square M-QAM, normalised to $E_s=1$. Gray labelling ensures nearest neighbours differ
in one bit, so $P_b\approx P_s/\log_2M$ at high SNR.

### 13.2 Error-rate theory (AWGN unless stated)
$$P_b^{\text{BPSK/QPSK}}=Q\!\left(\sqrt{2E_b/N_0}\right),\quad P_b^{M\text{-QAM}}\approx\tfrac{4}{k}\left(1-\tfrac1{\sqrt M}\right)Q\!\left(\sqrt{\tfrac{3kE_b/N_0}{M-1}}\right),$$
$$P_b^{M\text{-PSK}}\approx\tfrac2kQ\!\left(\sqrt{2kE_b/N_0}\sin\tfrac\pi M\right),\qquad P_b^{\text{BPSK, Rayleigh}}=\tfrac12\left(1-\sqrt{\tfrac{\bar\gamma}{1+\bar\gamma}}\right)\approx\tfrac1{4\bar\gamma}.$$
Fading turns exponential decay into $1/\text{SNR}$ decay. That is why diversity, coding and adaptation matter more than
raw power.

### 13.3 Coding, OFDM, MIMO, capacity
- **Convolutional code** (171,133)₈, K=7, R=1/2, $d_{\text{free}}=10$, decoded with the hard-decision Viterbi algorithm
  (add-compare-select over 64 states). Energy per coded bit is $E_c=RE_b$.
- **OFDM:** with the cyclic prefix $\ge$ the channel delay spread, $Y_k=H_kX_k+N_k$ per subcarrier, so a multipath channel
  becomes flat Rayleigh subchannels and BER matches the flat Rayleigh formula.
- **MIMO** $y=Hx+n$. ZF: $\hat x=H^+y$ (noise enhancement). MMSE: $(H^HH+N_0I)^{-1}H^Hy$. ML: exhaustive, optimal,
  exponential in $N_t$.
- **Capacity:** $C=\log_2(1+\text{SNR})$, and Rayleigh ergodic capacity $\mathbb E[\log_2(1+\text{SNR}|h|^2)]<\log_2(1+\text{SNR})$ by
  Jensen. Also $C_{\text{BSC}}=1-H_2(p)$ and $C_{\text{BEC}}=1-\epsilon$.

### 13.4 Research integrity
Every Monte Carlo result carries error and bit counts, a Wilson 95% CI, its seed, the stopping rule and a run record. The
results are `simulated`, never `measured`.

```python
from quflow_infra.comms import (AWGN, BPSK, QPSK, QAM, OFDM, RayleighFading, CommunicationLink, Experiment,
                                ConvolutionalCode, awgn_capacity, rayleigh_ergodic_capacity)
for mod, ch in ((BPSK(), AWGN(6)), (QAM(16), AWGN(10)), (BPSK(), RayleighFading(10))):
    m = Experiment("x", CommunicationLink(mod, ch), seed=5, target_errors=300).run().metrics
    print(f"{mod.name:6s} {ch.name:8s} {ch.snr_db:4.1f} dB: sim={m['ber']:.3e} CI={m['ber_ci95'][0]:.2e}..{m['ber_ci95'][1]:.2e} theory={m['analytical_ber']:.3e}")
m = Experiment("ofdm", CommunicationLink(QPSK(), RayleighFading(10), ofdm=OFDM()), seed=5, target_errors=300).run().metrics
print(f"QPSK-OFDM multipath 10 dB: sim={m['ber']:.3e} flat-Rayleigh theory={m['analytical_ber']:.3e}")
cod = Experiment("cc", CommunicationLink(BPSK(), AWGN(4), coding=ConvolutionalCode()), seed=5, max_bits=20000, block_bits=5000).run().metrics
unc = Experiment("u", CommunicationLink(BPSK(), AWGN(4)), seed=5, max_bits=40000).run().metrics
print(f"Eb/N0 4 dB: uncoded={unc['ber']:.2e} coded={cod['ber']:.2e}")
print(f"capacity at 10 dB: AWGN={float(awgn_capacity(10)):.3f} b/s/Hz, Rayleigh ergodic={rayleigh_ergodic_capacity(10):.3f}")
```

*Verified output (executed at build, 3.66s):*

```text
BPSK   AWGN      6.0 dB: sim=2.171e-03 CI=1.94e-03..2.43e-03 theory=2.388e-03
16-QAM AWGN     10.0 dB: sim=1.650e-03 CI=1.48e-03..1.84e-03 theory=1.754e-03
BPSK   Rayleigh 10.0 dB: sim=2.215e-02 CI=2.02e-02..2.43e-02 theory=2.327e-02
QPSK-OFDM multipath 10 dB: sim=2.625e-02 flat-Rayleigh theory=2.327e-02
Eb/N0 4 dB: uncoded=1.26e-02 coded=5.60e-03
capacity at 10 dB: AWGN=3.459 b/s/Hz, Rayleigh ergodic=2.907
```

---

## 14. Hybrid Network Planning, Simulation and Quantum Suitability

### 14.1 QUBO and Ising
$E(x)=x^\top Qx+c$ over $x\in\{0,1\}^n$, and $x_i=(1-s_i)/2$ gives
$E(s)=\sum h_is_i+\sum_{i<j}J_{ij}s_is_j+c'$ with $J_{ij}=Q_{ij}/4$, $h_i=-Q_{ii}/2-\sum_jQ_{ij}/4$.

### 14.2 Constraints as penalties
Equality: $A(\sum a_ix_i-b)^2$. At most one: $A\sum_{i<j}x_ix_j$. At most $k$: slack bits
$(\sum x+\sum_s2^sz_s-k)^2$. Choosing $A$: with $A>\max_i(|a_i|+\sum_j|b_{ij}|)$, no single-flip move into infeasibility
lowers energy. Too small an $A$ produces infeasible ground states; too large an $A$ flattens the objective landscape for
annealers. **Always re-check decoded samples on the original constraints.**

### 14.3 The suitability screen
Reject if the core is continuous (power control, LP-native flows), if no QUBO exists, or if the estimated embedding exceeds
the hardware budget (a clique screen of $\approx n^2/4$ physical qubits for dense problems). Downgrade to `research_only` if
a classical method already proves optimality. The screen never predicts advantage; it can only rule experiments out.

### 14.4 Honest benchmarking
Use the same instance, constraints and termination for every method. Report solver kind (`exact`, `classical_heuristic`,
`quantum_hardware`, `quantum_simulator`), reference kind (`proven_optimum`, `best_known`), gap, repeated-run statistics and
time. Stochastic solvers are compared by success rate and time-to-solution
$\text{TTS}_{99}=t\,\frac{\ln0.01}{\ln(1-p)}$, never by one lucky run.

```python
from quflow_infra.core import QUBO, ExactSolver, SimulatedAnnealingSampler
from quflow_infra.core.qubo import one_hot_penalty_bound, assess_suitability
q = QUBO()
for i, c in enumerate([-4.0, -5.5, -3.0, -5.0]):
    q.add_linear(i, c)
A = one_hot_penalty_bound(q)
weak = QUBO()
for i, c in enumerate([-4.0, -5.5, -3.0, -5.0]):
    weak.add_linear(i, c)
weak.add_one_hot(range(4), 0.5)
q.add_one_hot(range(4), A)
print("A=0.5 ground state:", list(ExactSolver().sample(weak).best[0]), "| A=%.2f ground state:" % A, list(ExactSolver().sample(q).best[0]))
sa = SimulatedAnnealingSampler(num_reads=10, sweeps=200, seed=0).sample(q)
print("annealer:", sa.solver_kind, "best", list(sa.best[0]), "| success rate", sum(abs(e - ExactSolver().sample(q).best[1]) < 1e-9 for _, e in sa.samples) / 10)
print("suitability:", assess_suitability("toy_one_hot", q, "binary", "penalty", "exhaustive", "optimal").verdict)
```

*Verified output (executed at build, 0.06s):*

```text
A=0.5 ground state: [np.int64(1), np.int64(1), np.int64(1), np.int64(1)] | A=11.00 ground state: [np.int64(0), np.int64(1), np.int64(0), np.int64(0)]
annealer: classical_heuristic best [np.int64(0), np.int64(1), np.int64(0), np.int64(0)] | success rate 0.3
suitability: research_only
```

---
## 15. Quantum Computing Foundations and Quantum Circuit Security

### 15.1 The computational model, accurately
A qubit state is $|\psi\rangle=\alpha|0\rangle+\beta|1\rangle$ with $|\alpha|^2+|\beta|^2=1$. An $n$-qubit state is a unit vector
in $\mathbb C^{2^n}$, evolved by unitary gates and read out by measurement, which returns a classical outcome $x$ with
probability $|\langle x|\psi\rangle|^2$ (the Born rule). Quantum computers are **not universally faster**. Advantage
comes from interference in specific problem structures (period finding, amplitude amplification, simulation), and
measurement destroys superposition.

Key gates: $H=\frac1{\sqrt2}\begin{psmallmatrix}1&1\\1&-1\end{psmallmatrix}$, $X$, $Z$, $S$, $T$, $R_y(\theta)$, $R_z(\phi)$,
CNOT and controlled phase. $R_y(\theta)|0\rangle$ gives $P(0)=\cos^2\frac\theta2$, and its Bloch vector is
$(\sin\theta\cos\phi,\sin\theta\sin\phi,\cos\theta)$. Entangled states such as $\frac1{\sqrt2}(|00\rangle+|11\rangle)$ cannot be
written as products.

### 15.2 Algorithms that teach security intuition
- **Deutsch–Jozsa:** one query decides constant versus balanced, against $2^{n-1}+1$ deterministic classical queries for a
  promise problem.
- **Bernstein–Vazirani:** recovers $s$ from $f(x)=s\cdot x$ in one query.
- **QFT:** $|x\rangle\mapsto\frac1{\sqrt N}\sum_ke^{2\pi ixk/N}|k\rangle$ in $O(n^2)$ gates; the engine of period finding.
- **Teleportation:** moves a state with a Bell pair and two classical bits. It neither copies (no-cloning) nor signals
  faster than light.

### 15.3 Quantum circuit security
Quantum programs are software artefacts. Integrity is checked with a SHA-256 fingerprint of the canonical op list and
with equivalence testing on random inputs. Gate-count and depth audits catch inflated circuits. A circuit that runs
correctly on a simulator is not thereby secure, and every simulator output is labelled `simulated`, never a hardware
measurement.

```python
import sys
sys.path[:0] = ["quflow-digital-infrastructure", "quflow-quantum-security"]
import math, hashlib
from quflow_qsec.core import Circuit, bloch_vector
from quflow_qsec.education import deutsch_jozsa, bernstein_vazirani, qft_demo, teleport
c = Circuit(1).ry(0, 1.2).rz(0, 0.7)
print("P(0)=%.6f (cos^2(0.6)=%.6f)  Bloch=%s" % (c.probabilities()["0"], math.cos(0.6) ** 2,
      tuple(round(x, 4) for x in bloch_vector(c.statevector()))))
ghz = Circuit(4).h(0).cx(0, 1).cx(1, 2).cx(2, 3)
print("GHZ-4 sampled:", ghz.sample(1000, seed=1), "| depth", ghz.depth())
print("DJ:", deutsch_jozsa(4, "balanced_parity")["verdict"], "| BV:", bernstein_vazirani("110101")["recovered"])
print("QFT vs DFT error:", qft_demo(5, 13)["max_abs_error_vs_DFT"], "| teleport fidelity:", round(teleport(0.9, 0.3)["fidelity"], 12))
fp = lambda circ: hashlib.sha256(repr([(o.name, o.targets, o.controls) for o in circ.ops]).encode()).hexdigest()[:16]
tampered = Circuit(4).h(0).cx(0, 1).cx(1, 2).cx(2, 3).z(2)
print("fingerprints:", fp(ghz), "vs tampered", fp(tampered))
```

*Verified output (executed at build, 0.02s):*

```text
P(0)=0.681179 (cos^2(0.6)=0.681179)  Bloch=(0.7129, 0.6004, 0.3624)
GHZ-4 sampled: {'0000': 507, '1111': 493} | depth 4
DJ: balanced | BV: 110101
QFT vs DFT error: 1.8749399797033564e-15 | teleport fidelity: 1.0
fingerprints: 13b6249c34961768 vs tampered 18349e8c90e1e0a1
```

---

## 16. Shor, Grover and Quantum Resource Estimation

### 16.1 Shor's algorithm
**Reduction.** For $\gcd(a,N)=1$ let $r$ be the order of $a$ modulo $N$. If $r$ is even and $a^{r/2}\not\equiv-1$, then
$\gcd(a^{r/2}\pm1,N)$ are non-trivial factors. For random $a$ this succeeds with probability $\ge1/2$.
**Quantum step.** QPE on $U|y\rangle=|ay\bmod N\rangle$ with a $t\approx2\log_2N$-qubit counting register. Measured $y$
satisfies $y/2^t\approx s/r$, and continued fractions recover $r$. Discrete logarithms (DH, ECC) fall to the same
hidden-subgroup technique. **Implication:** RSA, finite-field DH, ECDH, ECDSA and EdDSA all depend on assumptions that a
large, fault-tolerant quantum computer would break.

**Toy versus real.** Simulating Shor needs about $2^{3\lceil\log_2N\rceil}$ amplitudes. That is fine for $N<64$ and
astronomically infeasible for RSA-2048. Toy runs teach the mechanism and never demonstrate a practical attack.

### 16.2 Grover's algorithm
With $\sin\theta=\sqrt{M/N}$, after $k$ iterations $P=\sin^2((2k+1)\theta)$, which is optimal at $k^*\approx\frac\pi4\sqrt{N/M}$.
More iterations over-rotate. For key search the *sequential* cost is $\approx2^{k/2}$ iterations, but under a maximum
depth $2^D$ the search splits across $2^{k-2D}$ machines with total work $2^{k-D}$, so Grover parallelises badly. "AES-128
becomes 64-bit" is a slogan, not a cost model; AES-256 is comfortable either way.

### 16.3 Resource estimation, with assumptions
Surface code: logical error $p_L\approx A(p/p_{\text{th}})^{(d+1)/2}$ and about $2d^2$ physical qubits per logical qubit.
Choose the smallest odd $d$ with $p_L\le\varepsilon/\#\text{ops}$. The QuFlow teaching model (Beauregard $2n+3$ logical
qubits, $\approx0.3n^3$ Toffoli-equivalents, sequential) is *not* a forecast. Optimised published estimates differ by
orders of magnitude because of better arithmetic, magic-state cultivation and yoked codes. Quote them with sources.
**No QuFlow output is a Q-day date.**

```python
from quflow_qsec.research.quantum_attacks import (shor_toy, run_grover, estimate_shor_rsa, SurfaceCodeAssumptions,
                                                  PUBLISHED_ESTIMATES, grover_key_search_cost)
r = shor_toy(21, 2, seed=3)
print("toy Shor N=21: factors", r.factors, "order", r.order, "qubits", r.qubits, "| first steps:", r.explanation[1:3])
g = run_grover(6, [42])
print("Grover n=6:", g["iterations"], "iterations, P(sim)=%.4f P(theory)=%.4f, classical expected queries %.1f" %
      (g["p_marked_simulated"], g["p_marked_theory"], g["classical_expected_queries"]))
for p in (1e-3, 1e-4):
    e = estimate_shor_rsa(2048, SurfaceCodeAssumptions(physical_error_rate=p))
    print(f"teaching model RSA-2048 @p={p}: logical={e['logical_qubits']} d={e['code_distance']} physical≈{e['physical_qubits']:,} [{e['value_kind']}]")
for pe in PUBLISHED_ESTIMATES:
    print("published:", f"{pe['physical_qubits']:,}", pe["runtime"], "|", pe["source"][:58], "...")
print("AES-128 under MAXDEPTH 2^40:", grover_key_search_cost(128, 40))
```

*Verified output (executed at build, 0.18s):*

```text
toy Shor N=21: factors (7, 3) order 6 qubits 15 | first steps: ['measured y=512: y/2^t ≈ 1/2 → candidate r=2', 'measured y=171: y/2^t ≈ 1/6 → candidate r=6']
Grover n=6: 6 iterations, P(sim)=0.9966 P(theory)=0.9966, classical expected queries 32.5
teaching model RSA-2048 @p=0.001: logical=4099 d=27 physical≈5,976,342 [estimated]
teaching model RSA-2048 @p=0.0001: logical=4099 d=13 physical≈1,385,462 [estimated]
published: 20,000,000 ~8 hours | Gidney & Ekerå, 'How to factor 2048 bit RSA integers in 8  ...
published: 1,000,000 less than a week | Gidney, 'How to factor 2048 bit RSA integers with less tha ...
AES-128 under MAXDEPTH 2^40: {'key_bits': 128, 'sequential_iterations_log2': 63.65, 'value_kind': 'analytical', 'max_depth_log2': 40, 'parallel_machines_log2': 48, 'total_iterations_log2': 88}
```

---

## 17. Cryptanalysis Education with Toy Cryptosystems

### 17.1 Why toy systems
Cryptanalysis is taught on deliberately weak systems inside a controlled environment: no real keys, no external systems,
no unauthorised targets. Each toy shows one structural idea.

| Toy | Attack | Lesson |
|---|---|---|
| Caesar | $\chi^2$ against English frequencies | statistics leak through weak ciphers |
| Vigenère | index of coincidence → key length, then per-column Caesar | periodicity is fatal |
| Toy RSA | Pollard ρ ($\tilde O(N^{1/4})$) recovers $p,q$, hence $d$ | security = hardness of factoring |
| Discrete log | baby-step giant-step $O(\sqrt p)$ | generic attacks set key sizes |
| Toy LWE KEM | (structure only) | $B=AS+E$, decryption error $<q/4$, FO transform, implicit rejection |
| Lamport OTS | two signatures reveal both preimages | why hash-based schemes need trees (SLH-DSA) |

### 17.2 LWE in one page
Given $A\in\mathbb Z_q^{m\times n}$ and $B=AS+E$ with small $S,E$, recovering $S$ is the Learning With Errors problem,
believed hard for classical and quantum computers at suitable parameters. Encrypt $\mu\in\{0,1\}^k$ with a random binary
$r$: $u=A^\top r$, $v=B^\top r+\mu\lfloor q/2\rfloor$. Decrypt: $v-S^\top u=E^\top r+\mu\lfloor q/2\rfloor$, rounded. ML-KEM uses
*module* lattices, compression and an FO transform: decapsulation re-encrypts and, on mismatch, returns $H(z\|c)$
(implicit rejection), so attackers learn nothing from malformed ciphertexts.

```python
from quflow_qsec.research.toy_crypto import (caesar, break_caesar, ToyRSA, pollard_rho, toy_discrete_log,
                                             ToyLWEKEM, ToyLamportSignature)
print("Caesar:", break_caesar(caesar("meet me at the old bridge after the network maintenance window closes", 9))[:2])
rsa = ToyRSA(1009, 1013); c = rsa.encrypt(777); f = pollard_rho(rsa.n)
print(f"toy RSA n={rsa.n}: Pollard rho -> {f} x {rsa.n // f}; recovered m={pow(c, pow(rsa.e, -1, (f - 1) * (rsa.n // f - 1)), rsa.n)}")
print("BSGS: 2^x = 2^1234 mod 65537 ->", toy_discrete_log(2, pow(2, 1234, 65537), 65537))
k = ToyLWEKEM(seed=9); pk, sk = k.keygen(); ct, ss = k.encapsulate(pk)
bad = bytearray(ct); bad[5] ^= 1
print("toy LWE KEM: correct", k.decapsulate(sk, ct) == ss, "| tampered -> different secret", k.decapsulate(sk, bytes(bad)) != ss,
      "| pk bytes", len(pk), "(compare ML-KEM-768: 1184)")
L = ToyLamportSignature(1); vk, s = L.keygen(); sig = L.sign(s, b"firmware v1")
print("Lamport: verify", L.verify(vk, b"firmware v1", sig), "| forged msg", L.verify(vk, b"firmware v2", sig), "| sig bytes", len(sig))
```

*Verified output (executed at build, 0.01s):*

```text
Caesar: (9, 'meet me at the old bridge after the network maintenance window closes')
toy RSA n=1022117: Pollard rho -> 1013 x 1009; recovered m=777
BSGS: 2^x = 2^1234 mod 65537 -> 242
toy LWE KEM: correct True | tampered -> different secret True | pk bytes 8224 (compare ML-KEM-768: 1184)
Lamport: verify True | forged msg False | sig bytes 8192
```

---

## 18. PQC Algorithms, Benchmarking, Randomness and Hardware Leakage

### 18.1 The NIST standards
| Standard | Algorithm | Function | Parameter sets (public key / ciphertext or signature, bytes) | Assumption |
|---|---|---|---|---|
| FIPS 203 (Aug 2024) | ML-KEM | KEM | 512: 800/768 · 768: 1184/1088 · 1024: 1568/1568 | Module-LWE |
| FIPS 204 (Aug 2024) | ML-DSA | signature | 44: 1312/2420 · 65: 1952/3309 · 87: 2592/4627 | Module-LWE/SIS |
| FIPS 205 (Aug 2024) | SLH-DSA | signature | 128s: 32/7856 · 128f: 32/17088 · 192s: 48/16224 · 256s: 64/29792 | hash security |
| FIPS 206 (in development) | FN-DSA | signature | Falcon-512 ≈ 897/666 *(verify)* | NTRU lattices |
| selected Mar 2025 | HQC | KEM | *(verify final parameters)* | codes |

These run on **classical** computers. Compare like with like: KEM versus key agreement, signature versus signature. The
registry refuses other comparisons, and `operations` enforces that a KEM cannot sign.

### 18.2 Benchmarking methodology (G.2 contract)
Use warm-up runs, many repetitions, the median, tail percentiles, a bootstrap CI and environment capture (CPU, OS, Python,
library versions, flags). Results are `measured`, are local, and are never invented. Real PQC timings come from liboqs or
OpenSSL adapters; the adapters raise an error rather than substitute a toy.

### 18.3 Randomness research
SP 800-22 tests (monobit $p=\text{erfc}(|S_n|/\sqrt{2n})$, block frequency, runs, cumulative sums, approximate entropy)
detect specific patterns. Passing proves neither unpredictability nor quantum origin: a deterministic PRNG passes.
SP 800-90B health tests run continuously. Repetition count uses cutoff $C=1+\lceil20/H\rceil$, adaptive proportion uses a
binomial cutoff over a 1024-sample window, and MCV gives the entropy estimate. A failing source must stop output.

### 18.4 Hardware leakage research
A dudect-style test compares fixed versus random input classes with Welch's
$t=(\bar a-\bar b)/\sqrt{s_a^2/n_a+s_b^2/n_b}$; $|t|>4.5$ indicates leakage. Pre-generate all inputs, or allocation will bias
one class (a pitfall found and fixed while building this SDK). Passing is not proof of constant time.

```python
from quflow_qsec.core import compare_sizes
from quflow_qsec.research.randomness import run_suite, repetition_count_test, most_common_value_entropy
from quflow_qsec.research.benchmark import measure, welch_leakage_test, leaky_compare, constant_time_compare
import numpy as np, os
for row in compare_sizes(["ML-KEM-768", "X25519"]) + compare_sizes(["ML-DSA-65", "SLH-DSA-SHA2-128s", "ECDSA-P256"]):
    print({k: row[k] for k in ("algorithm", "status", "public_key", "ciphertext", "signature", "quantum_vulnerable")})
m = measure(lambda: __import__("hashlib").sha3_256(b"x" * 1024).digest(), repetitions=200)
print("SHA3-256 1 KiB median %.0f ns, CI %s [%s]" % (m["median_ns"], tuple(round(x) for x in m["median_ci95_ns"]), m["value_kind"]))
rng = np.random.default_rng(1)
print("PRNG passes SP800-22 subset:", run_suite(rng.integers(0, 2, 20000))["all_passed"],
      "| biased p=0.56:", run_suite((rng.random(20000) < 0.56).astype(int))["all_passed"])
src = rng.integers(0, 256, 4096).tolist(); H = most_common_value_entropy(src)
print("MCV entropy %.2f bits/sample; stuck source RCT:" % H, repetition_count_test(src[:100] + [7] * 50, H)["passed"])
s = os.urandom(16)
print("leaky compare t=%.1f | hmac.compare_digest t=%.1f" % (welch_leakage_test(leaky_compare(s), s, 16, 3000)["t_statistic"],
      welch_leakage_test(constant_time_compare(s), s, 16, 3000)["t_statistic"]))
```

*Verified output (executed at build, 0.10s):*

```text
{'algorithm': 'ML-KEM-768', 'status': 'final_standard', 'public_key': 1184, 'ciphertext': 1088, 'signature': None, 'quantum_vulnerable': 'not_known'}
{'algorithm': 'X25519', 'status': 'legacy', 'public_key': 32, 'ciphertext': None, 'signature': None, 'quantum_vulnerable': 'shor'}
{'algorithm': 'ML-DSA-65', 'status': 'final_standard', 'public_key': 1952, 'ciphertext': None, 'signature': 3309, 'quantum_vulnerable': 'not_known'}
{'algorithm': 'SLH-DSA-SHA2-128s', 'status': 'final_standard', 'public_key': 32, 'ciphertext': None, 'signature': 7856, 'quantum_vulnerable': 'not_known'}
{'algorithm': 'ECDSA-P256', 'status': 'legacy', 'public_key': 65, 'ciphertext': None, 'signature': 64, 'quantum_vulnerable': 'shor'}
SHA3-256 1 KiB median 5710 ns, CI (5704, 5718) [measured]
PRNG passes SP800-22 subset: True | biased p=0.56: False
MCV entropy 6.58 bits/sample; stuck source RCT: False
leaky compare t=839.9 | hmac.compare_digest t=8.3
```

---

## 19. Cryptographic Asset Inventory, CBOM and PQC Migration

### 19.1 The migration lifecycle
Discover → Inventory → Classify → Assess → Prioritise → Plan → Test → Migrate → Validate → Govern → Monitor. Discovery is
the foundation, not the dashboard.

### 19.2 Discovery with evidence
Multi-language rules (Python, Java, Go, JavaScript, C/OpenSSL, nginx/sshd configuration, cloud KMS hints) produce findings
with location, evidence and **confidence**: `confirmed_call`, `config`, `import_only` (presence ≠ usage) and `reference`.
Certificates are parsed from DER (SPKI algorithm, key size, curve, signature algorithm, validity). TLS endpoint inventory
runs only against an explicit allowlist. Private keys are never collected; a committed key is a *critical* finding with
its body redacted. Coverage is never complete, and the report lists what was not inspected.

### 19.3 CBOM
CycloneDX 1.6 `cryptographic-asset` components (assetType: algorithm, certificate, protocol, related-crypto-material) with
evidence occurrences. Use the standard rather than inventing a format, and validate against the official schema in CI.

### 19.4 Risk and HNDL
Transparent weighted score over quantum exposure, data sensitivity, confidentiality lifetime, external exposure,
criticality and migration complexity, with configurable weights summing to 1 and a breakdown on every item. **Mosca's
inequality:** at risk iff $x+y>z$ (data shelf-life + migration time > time to a CRQC). Here $z$ is the organisation's
scenario assumption: QuFlow never predicts it. Only confidentiality protected by quantum-vulnerable key establishment is
harvest-now exposed; signatures are a future authentication risk. Classical problems (MD5, a committed key) are
prioritised first, independent of quantum timelines.

### 19.5 Impact, planning, agility and workflow
- **Impact** = transitive dependants in the dependency graph (process → app → TLS → certificate → CA → HSM).
- **Plan:** phases 1–6 (discovery, architecture, pilot, controlled production, enterprise-wide, continuous agility).
  Migration directions are options, not one-to-one replacements: key agreement → hybrid X25519MLKEM768 or ML-KEM;
  signatures → ML-DSA (general) or SLH-DSA (conservative, large).
- **Crypto-agility score** (a QuFlow model, not a certification): provider abstraction, central configuration,
  negotiation, certificate automation, test automation, rollback and inventory freshness, minus hard-coded call sites.
- **Workflow:** a state machine where `testing_passed` requires every mandatory G.5 test to be PASS, approval needs
  security, business-owner and change-board sign-off from different people, and everything is hash-chained.

```python
import os, shutil
from quflow_qsec.migration import (scan_repository, to_cyclonedx, validate_cbom, assess, AssetContext, plan_migration,
                                   DependencyGraph, CryptoPolicy, check_policy)
root = "lab_outputs/zql34/course_repo"; shutil.rmtree(root, ignore_errors=True); os.makedirs(root)
open(f"{root}/pay.py", "w").write("from cryptography.hazmat.primitives.asymmetric import ec\nshared = ec.ECDH()\n"
                                  "import hashlib\nlegacy = hashlib.md5(b'x')\n")
open(f"{root}/Sign.java", "w").write('class S { void f() throws Exception { java.security.Signature.getInstance("SHA256withECDSA"); } }\n')
open(f"{root}/nginx.conf", "w").write("ssl_ecdh_curve X25519:secp256r1\n")
rep = scan_repository(root, asset="payments")
bom = to_cyclonedx(rep.findings, "payments")
print("findings:", [(f.algorithm, f.confidence) for f in rep.findings], "| CBOM components:", len(bom["components"]), "issues:", validate_cbom(bom))
ctx = {"payments": AssetContext("payments", 4, 10, True, 4, 3, 3, owner="team-pay")}
for z in (8, 20):
    ra = assess(rep.findings, ctx, crqc_years_assumption=z)
    print(f"z={z} (assumption):", [(r.algorithm, r.priority, r.hndl["at_risk"]) for r in ra])
plan = plan_migration(assess(rep.findings, ctx, 12), ctx)
print("phase 3 tasks:", [(t.algorithm, t.required_tests) for t in plan["tasks"] if t.phase == 3])
print("policy violations:", check_policy(rep.findings, CryptoPolicy("prod")))
g = DependencyGraph()
for a, b in [("process:payments", "app:pay"), ("app:pay", "cert:pay"), ("app:mobile", "cert:pay"), ("cert:pay", "ca:issuing")]:
    g.depends(a, b)
print("replace ca:issuing ->", g.impact_of_replacing("ca:issuing")["affected"])
```

*Verified output (executed at build, 0.05s):*

```text
findings: [('SHA256withECDSA', 'confirmed_call'), ('ECDH', 'confirmed_call'), ('HASH:md5', 'confirmed_call'), ('LIB:cryptography', 'import_only'), ('TLS-GROUPS:X25519:secp256r1', 'config')] | CBOM components: 4 issues: []
z=8 (assumption): [('HASH:md5', 'immediate', False), ('ECDH', 'early_migration_planning', True), ('TLS-GROUPS:X25519:secp256r1', 'early_migration_planning', True), ('SHA256withECDSA', 'planned_migration', False), ('LIB:cryptography', 'planned_migration', False)]
z=20 (assumption): [('HASH:md5', 'immediate', False), ('SHA256withECDSA', 'planned_migration', False), ('ECDH', 'planned_migration', False), ('TLS-GROUPS:X25519:secp256r1', 'planned_migration', False), ('LIB:cryptography', 'planned_migration', False)]
phase 3 tasks: [('ECDH', ['G5:hybrid_tls_handshake', 'G5:downgrade_policy']), ('TLS-GROUPS:X25519:secp256r1', ['G5:hybrid_tls_handshake', 'G5:downgrade_policy'])]
policy violations: [{'asset': 'payments', 'location': 'pay.py:4', 'rule': 'disallowed_algorithm', 'detail': 'HASH:md5'}]
replace ca:issuing -> {'unknown': ['app:mobile', 'app:pay', 'cert:pay', 'process:payments']}
```

---

## 20. Threat Modelling, Hybrid Deployment and Quantum-Safe Integration Testing

### 20.1 Quantum threat modelling (G.4)
A domain-specific model, not a generic attack-tree canvas, made of assets (with confidentiality lifetime and
sensitivity), data flows and trust boundaries, cryptographic dependencies with purpose, actors whose capabilities are
*stated scenario assumptions*, mechanisms (Shor → HNDL for key establishment, Shor → future forgery for signatures, Grover
for symmetric), consequences with C/I/A kept separate, controls, mitigations and an assumption register labelled
observed / user_supplied / modelled / hypothetical. STRIDE, PASTA, attack trees, ATT&CK and D3FEND are complementary
lenses; none of them contains a complete quantum threat model by itself.

### 20.2 Hybrid key establishment
$k=\text{KDF}(\text{ss}_{PQ}\|\text{ss}_{C},\ \text{context}\|H(\text{transcript}))$. Security comes from the combiner, the binding
and the specification (for X25519MLKEM768 in TLS 1.3, the ML-KEM share comes first), not from "two algorithms are
present". Sizes: the X25519MLKEM768 key share is 1216 B (client) and 1120 B (server), and PQC certificate chains push the
server flight across many TCP segments. Those are middlebox and MTU risks that must be *measured*.

### 20.3 Integration testing (G.5)
One engine, one taxonomy: PASS, FAIL, PARTIAL, UNSUPPORTED, NOT_TESTED, INCONCLUSIVE, ENVIRONMENT_ERROR. Benchmark ≠
integration test ≠ interoperability test ≠ conformance test ≠ security evaluation. KEM suite: round trip, standard sizes,
implicit rejection, truncated-input rejection, randomised encapsulation. Signature suite: verify, modified message,
modified signature, wrong key, truncation. Capability is **detected** (OpenSSL/LibreSSL version, TLS 1.3, groups, liboqs).
Without PQC support, hybrid tests are UNSUPPORTED. Negotiation policy distinguishes a *policy-approved fallback* from an
*unexpected downgrade* (both peers support a permitted hybrid group, yet X25519 is chosen). In the interoperability matrix,
untested pairs are NOT_TESTED, never "compatible". Evidence is hashed and exported as JUnit XML for CI.

```python
from quflow_qsec.education import from_template, maturity_level, grade
from quflow_qsec.research.hybrid import handshake_size_estimate
from quflow_qsec.integration import (detect_environment, hybrid_tls_suite, kem_suite, KexPolicy, TLSProfile, model_matrix)
from quflow_qsec.research.toy_crypto import ToyLWEKEM
tm = from_template("mobile_money"); tm.add_actor("nation_state", "scenario: bulk interception retained for later")
print("threats:", [(t["asset"], t["mechanism"]) for t in tm.threats()])
print("HNDL z=10:", [(e["asset"], e["exposed"]) for e in tm.evaluate_hndl(10, 4)])
for g_, s_ in (("X25519", "ECDSA-P256"), ("X25519MLKEM768", "ML-DSA-65"), ("X25519MLKEM768", "SLH-DSA-SHA2-128s")):
    e = handshake_size_estimate(g_, s_)
    print(f"{g_:15s}+{s_:18s} server flight≈{e['server_flight_bytes']:6d} B -> {e['tcp_segments_at_mss_1460']} segments [{e['value_kind']}]")
print("toy KEM suite:", kem_suite(ToyLWEKEM(seed=1)).run().counts())
env = detect_environment()
print("this machine:", {k: env[k] for k in ("python_ssl", "tls13", "pqc_tls_groups_available", "liboqs_python")})
print("hybrid TLS suite:", [(r.test_id, r.status) for r in hybrid_tls_suite(env).run().results])
P = [TLSProfile("pq", "3.5", ["X25519MLKEM768", "X25519"]), TLSProfile("legacy", "1.1", ["X25519"]),
     TLSProfile("misconf", "2.0", ["X25519", "X25519MLKEM768"])]
m = model_matrix(P, KexPolicy(approved_fallbacks=("X25519",)))
for row in m.table([f"{p.implementation}-{p.version}" for p in P], [f"{p.implementation}-{p.version}" for p in P], "kex-policy"):
    print(row)
print("maturity:", maturity_level(0.7, True, True, True, False))
```

*Verified output (executed at build, 0.19s):*

```text
threats: [('USSD/App channel', 'hndl'), ('Transaction ledger', 'grover'), ('Agent PKI', 'signature_forgery_future')]
HNDL z=10: [('USSD/App channel', False)]
X25519         +ECDSA-P256         server flight≈  1554 B -> 2 segments [estimated]
X25519MLKEM768 +ML-DSA-65          server flight≈ 16151 B -> 12 segments [estimated]
X25519MLKEM768 +SLH-DSA-SHA2-128s  server flight≈ 25952 B -> 18 segments [estimated]
toy KEM suite: {'PASS': 4, 'FAIL': 0, 'PARTIAL': 0, 'UNSUPPORTED': 0, 'NOT_TESTED': 1, 'INCONCLUSIVE': 0, 'ENVIRONMENT_ERROR': 0}
this machine: {'python_ssl': 'LibreSSL 2.8.3', 'tls13': False, 'pqc_tls_groups_available': [], 'liboqs_python': False}
hybrid TLS suite: [('TLS-H-X25519MLKEM768', 'UNSUPPORTED'), ('TLS-H-SecP256r1MLKEM768', 'UNSUPPORTED'), ('TLS-H-SecP384r1MLKEM1024', 'UNSUPPORTED'), ('TLS-C-001', 'PASS')]
['client \\ server', 'pq-3.5', 'legacy-1.1', 'misconf-2.0']
['pq-3.5', 'PASS', 'PASS', 'FAIL']
['legacy-1.1', 'PASS', 'PASS', 'PASS']
['misconf-2.0', 'PASS', 'PASS', 'FAIL']
maturity: {'level': 4, 'name': 'Prepared', 'scope': 'educational & governance awareness only - not evidence of cryptographic readiness'}
```

On the machine that built this document the hybrid tests are **UNSUPPORTED**: LibreSSL without TLS 1.3 and no liboqs. The
platform says so instead of guessing. Install OpenSSL ≥ 3.5 and `liboqs-python` to run the real PQC paths.

---

## Appendix A. Formula Sheet

| Topic | Formula |
|---|---|
| Min-congestion MCF | $\min U$, $\sum_pf_{d,p}=b_d$, $\sum_{p\ni a}f\le c_aU$ |
| Scale invariance | $U^*(sb)=sU^*(b)$ (splittable, unconstrained candidates) |
| Menger | max edge-disjoint $s$–$t$ paths = min $s$–$t$ edge cut |
| Max coverage | greedy $\ge(1-1/e)\,$OPT |
| Channel assignment | $\sum w_{ij}(\lvert S_i\cap S_j\rvert+\alpha\,\text{adj})$; $\omega\le\chi\le$ DSATUR |
| PRB capacity | $\eta\cdot12\cdot14\cdot(1-\text{OH})/T_{\text{slot}}$, $T_{\text{slot}}=2^{-\mu}$ ms |
| Jain | $(\sum x)^2/(n\sum x^2)$ |
| RMSA slots | $n=\lceil R/C_f\rceil+g$; fragmentation $1-\text{maxblock}/\text{free}$ |
| Contact | $t_{\text{arr}}=\max(t,t_s)+B/r+\delta\le t_e+\delta$ |
| Reliability | $R_s=\prod R_i$, $R_p=1-\prod(1-R_i)$, $A=\frac{\text{MTBF}}{\text{MTBF}+\text{MTTR}}$ |
| Robust z | $0.6745(x-\tilde x)/\text{MAD}$ |
| CUSUM | $S^+_t=\max(0,S^+_{t-1}+z_t-k)$ |
| BER | $Q(\sqrt{2E_b/N_0})$; Rayleigh $\frac12(1-\sqrt{\bar\gamma/(1+\bar\gamma)})$ |
| Capacity | $\log_2(1+\text{SNR})$; $1-H_2(p)$ |
| QUBO→Ising | $x=(1-s)/2$, $J_{ij}=Q_{ij}/4$ |
| Penalty bound | $A>\max_i(\lvert a_i\rvert+\sum_j\lvert b_{ij}\rvert)$ |
| Shor reduction | $\gcd(a^{r/2}\pm1,N)$ |
| Grover | $P=\sin^2((2k+1)\theta)$, $k^*=\lfloor\frac\pi4\sqrt{N/M}\rfloor$; depth-limited work $2^{k-D}$ |
| Surface code | $p_L\approx A(p/p_{\text{th}})^{(d+1)/2}$, $\approx2d^2$ physical/logical |
| Mosca | at risk iff $x+y>z$ ($z$ = assumption) |
| Welch t | $(\bar a-\bar b)/\sqrt{s_a^2/n_a+s_b^2/n_b}$, leak if $\lvert t\rvert>4.5$ |
| SP 800-90B RCT | $C=1+\lceil20/H\rceil$ |

## Appendix B. Build Versus Integrate

| Build natively (QuFlow) | Integrate (adapters, roadmap) |
|---|---|
| ontology, constraint/feasibility model, LP/QUBO layers, routing/MCF, topology, spectrum, CA, GPU placement and policies, energy LP, resilience, reliability, comms reference models, simulator, registries, discovery rules, CBOM, risk/HNDL, planning, workflow, threat modelling, test engine, evidence, CLI/SDK | HiGHS/Gurobi/OR-Tools, ns-3/OMNeT++/Simu5G, GNPy, Skyfield/Orekit, Sionna/MATLAB/GNU Radio, Kubernetes/Slurm/Run:ai, NETCONF/gNMI/O-RAN RIC, Qiskit/D-Wave, liboqs/OpenSSL/oqs-provider, Semgrep/CodeQL/Syft, cloud KMS APIs, TLS-Attacker/Wireshark |

## Appendix C. Verification Register (facts to confirm against primary sources before publication)

FIPS 206 / FN-DSA status and sizes; HQC final parameters; NIST IR 8545; NIST IR 8547 (final, October 2026, per product
brief); SP 800-227; CSWP 39; RFC 9954 and RFC 10024 (per product brief); TLS hybrid group code points 0x11EB/0x11EC/0x11ED;
SoftBank July 2025 PoC programme details. `quflow-qsec registry verify` lists the recorded subset.

## Appendix D. Roadmap

1. **Now (this release):** all Category F MVPs and G.1/G.3/G.4/G.5 MVPs; 1,000 executed labs.
2. **Next:** HiGHS default; column generation for MCF; capacitated topology design; multi-node GPU jobs and MIG; ns-3
   flow and packet adapters; GNPy reach; orbit propagation for contact plans.
3. **Then:** liboqs and OpenSSL 3.5 adapters in CI; live hybrid TLS interoperability across independent stacks; CycloneDX
   schema validation; cloud KMS and Semgrep/CodeQL connectors; REST API service layer; Studio UIs.
4. **Research:** QAOA and annealer hardware runs on the QUBO suite, only with the suitability screen passed and strong
   classical baselines in the same report.

*End of the ZQL-34 master course. Continue with the 1,000-lab workbook: [`Docs/labs/ZQL-34.md`](../labs/ZQL-34.md).*
