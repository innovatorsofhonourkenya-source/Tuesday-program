# ZQL-41 — Construction & Infrastructure Intelligence and Optimisation
## Scheduling, Resources, Materials, Sites and Infrastructure Networks as One Engineering Decision System

> **Module:** ZQL-41 | **Level:** Advanced (prerequisites: ZQL-01 mathematics, ZQL-04 optimisation and QUBO, ZQL-06 linear programming and graphs)
> **Built:** 2026-11-27 | **Executed examples in this document:** 104. Every output below is real and was produced when the course was built.
> **SDK:** `quflow_construction` 0.2.0 (`quflow-construction/`: NumPy, SciPy/HiGHS, NetworkX)
> **Companion workbook:** [`Docs/labs/ZQL-41.md`](../labs/ZQL-41.md), with 1,000 executed labs
> **Specification:** [`quflow-construction/docs/SPECIFICATION.md`](../../quflow-construction/docs/SPECIFICATION.md), the 37-part product and engineering package

---

## How to read this course

Every chapter follows the same five steps:

1. **The construction or infrastructure problem in plain terms.**
2. **The theory.** Every formula and formulation you need to implement the method yourself, with its assumptions
   and its limits.
3. **Worked examples.** These are executed against the SDK, with their real output.
4. **Failure modes and guardrails.** What goes wrong in practice, and how the SDK refuses to hide it.
5. **The labs.** A pointer to the use case in the workbook that rebuilds the component from scratch.

Run the examples from the repository root:

```bash
pip install numpy scipy networkx
python - <<'EOF'
import sys
sys.path[:0] = ["quflow-construction"]
import quflow_construction; print(quflow_construction.__version__)
EOF
```

All data in this course is **synthetic teaching data**. Durations, prices, emission factors, loads and demands are
scenario inputs, not measurements of a real project. Each output carries its evidence kind: ESTIMATED, PREDICTED,
SIMULATED, OPTIMISED and so on. None of them is APPROVED until an accountable person approves it.

### Contents

| Part | Chapter | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Market, product boundary, architecture and guardrails | §1–4, §23–25, §31 | — |
| 1 | 1 Data foundation: units, CRS, evidence, provenance, ontology · 2 Optimisation foundation: LP/MILP, status, IIS, relaxation, duals, multi-objective | §5, §12 | 1, 2 |
| 2 | 3 Critical path scheduling · 4 Schedule risk | §6.1–6.2 | 3, 4 |
| 3 | 5 Resource-constrained scheduling · 6 Schedule control: crashing, EVM, delay, sequencing, simulation | §6.3–6.7 | 5, 6 |
| 4 | 7 Workforce, crews and shifts · 8 Equipment, lifting and fleet deployment | §7 | 7, 8 |
| 5 | 9 Material demand and procurement · 10 Inventory, site logistics and carbon | §8, §22 | 9, 10 |
| 6 | 11 Concrete science: strength, maturity, durability · 12 Mix optimisation, DOE, Bayesian optimisation and materials ML | §9 | 11, 12 |
| 7 | 13 Site intelligence: layout, BIM/4D, progress and the digital twin | §10 | 13 |
| 8 | 14 Roads and rail · 15 Water, gas and heat hydraulics · 16 Electricity networks · 17 Telecoms and infrastructure investment | §11 | 14–17 |
| 9 | 18 Machine learning with governance and the quantum research path | §12.6–12.7 | 18 |
| 10 | 19 Safety, validation and sustainability governance · 20 The platform: SDK, REST, CLI, connectors, Studio, reference projects | §13–22, §26–30 | 19, 20 |

---

## 0.1 The market and the problem

A construction project is a set of coupled decisions:
- Planners sequence thousands of activities.
- Resource managers assign crews and machines across sites.
- Procurement buys materials with uncertain lead times.
- Site managers fit laydown areas, cranes, offices and fuel stores into a constrained footprint.
- Materials engineers choose mixes.
- Infrastructure owners decide which pipes, feeders and fibre routes to build so the new asset can actually be
  commissioned.

Each of these has mature specialist software: Primavera and MS Project, Trimble/Procore resource tools, BIM authoring
and 4D tools, EPANET and power-flow packages, ERP. **QUFlow does not try to replace them.**

What is missing is the layer *between* them. Consider four cases:
- A schedule that looks fine in CPM but needs four crews when three exist.
- An equipment plan that sends an excavator whose inspection expired last week.
- A delivery plan that floods the only unloading bay.
- A network extension that is cheap but cannot hold pressure at the far end.

Each is "correct" in its own tool and wrong at the interface. QUFlow Construction is a **programmable engineering
decision layer** that:

* represents construction data consistently (an ontology, units, CRS and evidence kinds);
* solves the core optimisation problems with **honest status**:
  - OPTIMAL only with a proof;
  - INFEASIBLE only with a certificate;
  - FEASIBLE with a gap when optimality is not proven;
* connects decisions across domains. A material release becomes an activity start, a crew pool shapes a sequence,
  and commissioning hydraulics gate handover;
* simulates before reality does: schedule risk, equipment breakdowns, hydraulics, power flow;
* explains infeasibility, binding constraints and trade-offs, and keeps provenance for every answer.

## 0.2 Product boundary

| QUFlow builds | QUFlow integrates | QUFlow never does |
|---|---|---|
| ontology, validation, provenance, audit | P6, MS Project (XER, MSPDI) | certify structural designs |
| CPM, RCPSP, risk, crashing, EVM, delay analysis | IFC, BCF, GeoJSON/WKT | control plant, SCADA, grids or signalling |
| crew, equipment, materials, logistics optimisation | EPANET/SWMM, OpenDSS/pandapower/MATPOWER | operate equipment autonomously |
| site layout with hard safety separations | FE solvers (Abaqus, ANSYS, OpenSees, CalculiX) | relabel predictions as measurements |
| concrete mix research workflows | ERP, CMMS, LIMS, historians (specified adapters) | trade a safety constraint for cost |
| network screening solvers + investment optimisation | QUFlow Materials Discovery, Scientific Workflow | claim quantum advantage without evidence |

```python
import sys
sys.path[:0] = ["quflow-construction"]
import quflow_construction as qc
from quflow_construction.ecosystem import owner_of
print("SDK version", qc.__version__)
for cap in ["construction activity sequencing", "railway signalling", "material candidate discovery",
            "structural design certification", "infrastructure network planning integrations"]:
    print(f"  {cap:<46} -> {owner_of(cap)}")
```

*Verified output (executed at build, 2.53s):*

```text
SDK version 0.2.0
  construction activity sequencing               -> quflow-construction
  railway signalling                             -> external
  material candidate discovery                   -> QUFlow Materials Discovery SDK
  structural design certification                -> external (licensed engineers)
  infrastructure network planning integrations   -> quflow-construction
```

## 0.3 Architecture in one picture

The SDK is a **modular monolith**:
- Domain packages sit on a shared core: units, CRS, evidence, provenance, `RunResult` and the ontology.
- A shared optimisation layer serves every domain: HiGHS LP/MILP, IIS, relaxation and multi-objective.
- A platform layer exposes everything through a Python client, a REST API, a CLI, webhooks and a generated Studio.

The architecture registry checks itself against the code:

```python
from quflow_construction.architecture import LAYERS, check
rows = check()
for layer, mods in LAYERS:
    ok = all(r["present"] for r in rows if r["layer"] == layer)
    print(f"  {layer:<36} {'OK ' if ok else 'MISSING'} {', '.join(m.split('.')[-1] for m in mods)}")
print("all claimed modules importable:", all(r["present"] for r in rows))
```

*Verified output (executed at build, 0.00s):*

```text
  User experience                      OK  studio
  API gateway                          OK  api
  Authentication and authorisation     OK  security
  Construction domain services         OK  scheduling, workforce, equipment, materials, site
  Engineering integration adapters     OK  connectors, networks
  Optimisation service                 OK  optimisation
  Simulation orchestration             OK  simulation, ecosystem
  ML and analytics services            OK  ml
  Data ingestion and validation        OK  connectors, ontology, validation
  Spatial and time-series services     OK  geo, site
  Job execution and compute workers    OK  services
  Provenance and governance            OK  provenance, safety
  Reporting and export                 OK  cli, studio
all claimed modules importable: True
```

## 0.4 The ten guardrails used in every chapter

1. **Decision support, not control.** Optimised plans are recommendations. `safety.guard_action` refuses plant
   control, autonomous equipment direction, bypassing inspections or LOTO, and editing approved designs.
2. **Honest status.** `RunResult` will not construct `OPTIMAL` or `INFEASIBLE` without a proof string.
3. **Evidence kinds** (MEASURED, SURVEYED, DESIGNED, INTERPRETED, ESTIMATED, PREDICTED, SIMULATED, OPTIMISED, APPROVED,
   ACTUAL) are never upgraded silently. A prediction cannot become a measurement.
4. **Hard constraints are hard.** Safety, physical and hard-engineering constraints are never relaxed by an elastic
   model. Relaxation suggestions touch only contract, capacity and soft constraints, and engineering constraints cost
   ten times more to relax.
5. **Explain infeasibility.** An irreducible infeasible subset (IIS) names the conflicting rules.
6. **Independent verification.** Every optimiser's answer is re-checked by code that shares nothing with the solver.
7. **Units and CRS are checked.** Adding metres to kilograms, or mixing EPSG:4326 with UTM, raises an error.
8. **Never silently repair engineering data.** Transformations are recorded in lineage, and fixes are human decisions.
9. **Reproducibility.** Every result carries a fingerprint of its inputs, method, parameters and SDK version.
10. **Classical first.** Quantum methods are research experiments compared against exact classical baselines.

```python
from quflow_construction import RunResult, Status
try:
    RunResult("demo", Status.OPTIMAL, objective=1.0)
except Exception as e:
    print("refused:", e)
r = RunResult("demo", Status.FEASIBLE, objective=105.0, bound=100.0)
print(r.summary())
```

*Verified output (executed at build, 0.00s):*

```text
refused: status OPTIMAL requires a proof; use FEASIBLE or NO_SOLUTION_FOUND for unproven outcomes
demo: FEASIBLE | objective=105 | bound=100 | gap=4.76% (optimality not proven)
```

That refusal is the first guardrail in action. A heuristic that cannot prove optimality reports FEASIBLE, and the gap
(here 5%) tells the user how far from proven-best the answer might be.

---

# Part 1 — The data foundation and the optimisation foundation (§5, §12)

## Chapter 1 — Construction data: units, coordinates, evidence, provenance and the ontology

### 1.1 Why the data layer comes first

Most construction optimisation failures are data failures in disguise:
- a duration in hours read as days;
- a site plan in UTM metres overlaid on WGS84 degrees;
- a predicted strength treated as a test result;
- a schedule nobody can reproduce because the inputs changed.

The foundation makes these errors impossible, or at least loud.

### 1.2 Unit-aware quantities

A quantity is a pair (value, unit). Every unit maps to a **dimension** and a factor to its base SI unit:
value_SI = value × factor. Converting between units of one dimension is

  x_dst = x_src × factor_src / factor_dst,

and arithmetic between different dimensions is undefined, so it raises `UnitError`.

```python
from quflow_construction.core.units import Q, convert
from quflow_construction.core.errors import UnitError
span = Q(12.5, "m") + Q(350, "mm")
print("span:", span, "=", span.to("mm"))
print("28-day strength 40 MPa in psi:", round(convert(40, "MPa", "psi"), 1))
print("pump 45 L/s in m3/h:", round(convert(45, "L/s", "m3/h"), 2))
try:
    Q(5, "m") + Q(3, "kg")
except UnitError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
span: 12.85 m = 12850 mm
28-day strength 40 MPa in psi: 5801.5
pump 45 L/s in m3/h: 162.0
refused: cannot convert 'kg' (mass) to 'm' (length)
```

### 1.3 Coordinate reference systems

A geographic CRS (EPSG:4326) stores degrees. A projected CRS (UTM, EPSG:326xx/327xx) stores metres. The SDK computes:
- distance in degrees with the haversine formula,
  d = 2R asin √(sin²(Δφ/2) + cos φ₁ cos φ₂ sin²(Δλ/2)) with R = 6,371,008.8 m;
- distance in a projected CRS by Euclid;
- areas with the shoelace formula, which is valid only in a projected CRS.

Mixing systems is refused.

```python
from quflow_construction.core.geo import haversine_m, lonlat_to_utm, planar_distance, require_same_crs, polygon_area
from quflow_construction.core.errors import CRSError
a, b = (36.8219, -1.2921), (36.8300, -1.2800)               # two points near Nairobi (illustrative)
print("haversine:", round(haversine_m(*a, *b), 1), "m")
ea, na, crs = lonlat_to_utm(*a)
eb, nb, _ = lonlat_to_utm(*b, crs)
print("UTM", crs, "planar:", round(planar_distance((ea, na), (eb, nb), crs), 1), "m")
print("site polygon area:", round(polygon_area([(0, 0), (120, 0), (120, 80), (0, 80)], crs)), "m2")
try:
    require_same_crs("EPSG:4326", crs)
except CRSError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
haversine: 1619.0 m
UTM EPSG:32737 planar: 1613.8 m
site polygon area: 9600 m2
refused: CRS mismatch: ['EPSG:32737', 'EPSG:4326']; reproject explicitly before combining layers
```

The two distances agree to well under a metre, as expected inside one UTM zone.

### 1.4 Evidence kinds and records

How a number came to exist matters as much as its value. A `Record` carries:
- the quantity and its evidence kind;
- source, owner, version and uncertainty;
- CRS, assumptions and approval status;
- a lineage of every transformation.

Two rules are enforced:
- **No upgrade to observation.** A PREDICTED, ESTIMATED, SIMULATED or OPTIMISED value can never be relabelled
  MEASURED, SURVEYED or ACTUAL.
- **No back-door approval.** APPROVED can only come from a governance process.

```python
from quflow_construction.core.evidence import Evidence, Record
from quflow_construction.core.errors import EvidenceError
fc = Record(Q(41.2, "MPa"), Evidence.PREDICTED, source="Bolomey model v3", uncertainty=2.4,
            assumptions=("OPC + 25 % fly ash", "standard curing"))
print(fc.describe())
cube = fc.transform(Q(41.2 * 0.8, "MPa"), "cylinder-to-cube conversion 0.8")
print("lineage:", cube.lineage, "| still", cube.evidence.value)
try:
    fc.relabel(Evidence.MEASURED, "looks right")
except EvidenceError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
41.2 ± 2.4 MPa [PREDICTED; Bolomey model v3]
lineage: ('cylinder-to-cube conversion 0.8',) | still predicted
refused: cannot relabel predicted as measured: observation needs a measurement, survey or field record, not a relabel
```

### 1.5 Fingerprints, provenance and the audit log

**Fingerprint.** A fingerprint is SHA-256 over a *canonical* JSON form: sorted keys, floats rounded to 12 digits, sets
sorted. Equal inputs always give equal fingerprints, and any change to any datum changes it.

**Provenance.** A `Provenance` record stores:
- the problem fingerprint;
- the method and its parameters;
- the SDK and Python versions;
- the input fingerprints and assumptions.

Its `reproducibility_key()` deliberately excludes the timestamp.

**Audit log.** The log is hash-chained: event k stores h_{k−1}, and h_k = SHA-256(fields of k ‖ h_{k−1}). Editing,
deleting or reordering any event breaks every later hash.

```python
from quflow_construction.core.provenance import AuditLog, Provenance, fingerprint
acts = {"A": 3, "B": 4}
print("fingerprint:", fingerprint(acts)[:16], "== reordered:", fingerprint({"B": 4, "A": 3})[:16])
print("changed one day:", fingerprint({"A": 3, "B": 5})[:16])
p1 = Provenance(fingerprint(acts), "CPM", {"calendar": "5-day"})
p2 = Provenance(fingerprint(acts), "CPM", {"calendar": "5-day"})
print("reproducibility keys equal:", p1.reproducibility_key() == p2.reproducibility_key())
log = AuditLog()
for i, action in enumerate(["schedule.created", "run.submitted", "approval.granted"]):
    log.append("planner", action, "project-7", {"step": i})
print("chain:", log.verify())
log._events[1].payload["step"] = 99                     # tamper with history
print("after tampering:", log.verify()["valid"])
```

*Verified output (executed at build, 0.00s):*

```text
fingerprint: 5f2d5c7ad10525e4 == reordered: 5f2d5c7ad10525e4
changed one day: 5f6f93ebd100c838
reproducibility keys equal: True
chain: {'valid': True, 'events': 3, 'head': 'e40f8cfd3593da95d7af55305ee70010939258d336468e5bdb7e84281117c56d'}
after tampering: False
```

### 1.6 The construction ontology

The ontology is a typed property graph: 143 entity kinds in seven domains, plus a relation schema. These are the rules
an engineer would otherwise check by hand:
- spatial entities with coordinates must declare a CRS;
- `approved` requires APPROVED evidence;
- precedence must be acyclic;
- relations must respect the schema;
- every update appends to the entity's lineage.

```python
from quflow_construction.ontology import Ontology, KIND_DOMAIN
from quflow_construction.core.errors import ValidationError
print("entity kinds:", len(KIND_DOMAIN), "| domains:", sorted(set(KIND_DOMAIN.values())))
o = Ontology()
o.add("Project", "P1", "Ring road phase 2")
o.add("Activity", "EW", "Earthworks", duration=8)
o.add("Activity", "SB", "Sub-base", duration=5)
o.relate("EW", "precedes", "SB")
try:
    o.add("Site", "S1", "Laydown", x=10.0, y=20.0)
except ValidationError as e:
    print("refused:", e)
o.add("Site", "S1", "Laydown", meta={"crs": "EPSG:32737"}, x=10.0, y=20.0)
o.relate("SB", "precedes", "EW")                       # creates a cycle
print("validation issues:", o.validate())
e = o.update("EW", "re-estimated after survey", duration=9)
print("EW lineage:", e.lineage)
```

*Verified output (executed at build, 0.00s):*

```text
entity kinds: 143 | domains: ['computation', 'engineering', 'materials', 'network', 'project', 'resources', 'site']
refused: Site S1 has coordinates but no CRS
validation issues: ["precedence cycle: ['EW', 'SB']", 'Activity EW is not part of any WorkPackage', 'Activity SB is not part of any WorkPackage']
EW lineage: ('re-estimated after survey',)
```

### 1.7 Failure modes and guardrails

| Failure | What the SDK does |
|---|---|
| hours vs days, mm vs m | `Q` arithmetic refuses mismatched dimensions; conversions are explicit |
| mixed CRS layers | `CRSError` before any distance is computed |
| prediction used as test result | `EvidenceError` on relabel; downstream `require()` checks evidence |
| irreproducible result | fingerprints and provenance on every `RunResult` |
| edited history | hash chain fails `verify()` |

**Labs:** use case 1 (labs 1–50) rebuilds units, haversine/UTM, canonical fingerprints, the hash chain and ontology
checks from scratch.

---

## Chapter 2 — The optimisation foundation: models, honest status, infeasibility and trade-offs

### 2.1 Linear and mixed-integer programmes

Almost every construction decision in this SDK is written as

  min (or max)  cᵀx   subject to   A x {≤, =, ≥} b,   l ≤ x ≤ u,   x_j ∈ ℤ for j ∈ I.

`LinearModel` keeps each constraint by **name** with a **kind** (safety, physical, engineering_hard, engineering,
contract, capacity, soft, budget …). The name and kind are what later let the SDK explain infeasibility and decide
what may be relaxed. `solve()` calls HiGHS (through `scipy.optimize.milp`) and maps its status to honest semantics:
- **OPTIMAL** only with a proof: an LP certificate, or branch-and-bound that closed the gap.
- **INFEASIBLE** only with HiGHS's infeasibility certificate.
- **FEASIBLE** when the gap is open.

Every solution is re-checked by `model.violations()` independently of the solver.

**Worked example: paving crews.**
- Decision variables: x_A (days of crew A) and x_B (days of crew B), with A producing 120 m²/day at 900 per day and B
  producing 80 m²/day at 500 per day.
- Requirement: 2,000 m², using at most 20 crew-days in total.
- Limits: crew A is available for at most 12 days, and at least 4 days of A are needed for a specialist edge detail.

  min 900 x_A + 500 x_B  s.t.  120 x_A + 80 x_B ≥ 2000,  x_A + x_B ≤ 20,  x_A ≥ 4,  0 ≤ x_A ≤ 12,  x_B ≥ 0.

**Solve it by hand first.**
1. Crew B is cheaper per square metre (500/80 = 6.25 against 900/120 = 7.5), so use as much B as the crew-day limit
   allows.
2. With x_B = 20 − x_A, the area constraint becomes 1600 + 40 x_A ≥ 2000, so x_A ≥ 10.
3. The optimum is x_A = 10, x_B = 10, at cost 14,000.
4. The binding constraints are *area* and *duration*. The edge-detail rule (x_A ≥ 4) and A's availability (≤ 12) are
   slack.

```python
from quflow_construction.optimisation import LinearModel, solve
m = LinearModel("paving_crews", "min")
m.var("xA", 0, 12)
m.var("xB", 0)
m.add("area", {"xA": 120, "xB": 80}, ">=", 2000, "contract", "pave 2,000 m2")
m.add("duration", {"xA": 1, "xB": 1}, "<=", 20, "contract", "within 20 crew-days total")
m.add("edge_detail", {"xA": 1}, ">=", 4, "engineering", "specialist edge detail")
m.set_objective({"xA": 900, "xB": 500})
r = solve(m)
print(r.summary())
print({k: round(v, 3) for k, v in r.solution.items()}, "| independent check:", m.violations(r.solution))
```

*Verified output (executed at build, 0.01s):*

```text
paving_crews: OPTIMAL | objective=1.4e+04 | bound=1.4e+04 | proof=LP optimality certificate (HiGHS simplex)
{'xA': 10.0, 'xB': 10.0} | independent check: []
```

The solver reproduces the hand result and attaches its LP optimality certificate. `violations()` re-evaluates every
bound and constraint without using any solver code. It is the habit to keep: *never trust a solution you have not
re-checked*.

### 2.2 Integer decisions and big-M

A yes/no decision (build a haul road, rent a crane) is a binary y ∈ {0,1}. A fixed cost F that applies only if
capacity is used is modelled as x ≤ M·y with cost F·y. M must be a valid upper bound on x; too large an M weakens the
LP relaxation. HiGHS solves MILPs by branch-and-bound, and the reported `bound` is the best dual bound, so

  gap = |objective − bound| / |objective|.

```python
m = LinearModel("crane_rental", "min")
for c in ("small", "large"):
    m.binary(f"rent_{c}")
m.var("lifts_small", 0, 60)
m.var("lifts_large", 0, 200)
m.add("all_lifts", {"lifts_small": 1, "lifts_large": 1}, ">=", 140, "contract")
m.add("use_small", {"lifts_small": 1, "rent_small": -60}, "<=", 0, "capacity", "x ≤ M·y (M = 60)")
m.add("use_large", {"lifts_large": 1, "rent_large": -200}, "<=", 0, "capacity", "x ≤ M·y (M = 200)")
m.set_objective({"rent_small": 3000, "rent_large": 7000, "lifts_small": 40, "lifts_large": 25})
r = solve(m)
print(r.summary())
print({k: round(v) for k, v in r.solution.items()})
```

*Verified output (executed at build, 0.00s):*

```text
crane_rental: OPTIMAL | objective=1.05e+04 | bound=1.05e+04 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
{'rent_small': 0, 'rent_large': 1, 'lifts_small': 0, 'lifts_large': 140}
```

Check the result by enumeration:
- Small crane only: impossible, since it caps out at 60 of the 140 lifts.
- Large only: 7,000 + 140 × 25 = 10,500.
- Both: 10,000 + 60 × 40 + 80 × 25 = 14,400.

Renting only the large crane is optimal. The solver proves this by closing the branch-and-bound gap to zero.

### 2.3 Why is it infeasible? Irreducible infeasible subsets

An infeasible model is only useful if you can say *which rules conflict*. The **deletion filter** (Chinneck 2008)
works as follows:
1. Start with all constraints.
2. Drop each constraint in turn. If the rest is *still* infeasible, the dropped constraint is unnecessary, so leave it
   out.
3. The survivors form an **IIS**. Removing any single survivor restores feasibility.

The SDK then proposes the **cheapest relaxation** with an elastic programme: add slack s_c ≥ 0 to every *relaxable*
constraint and minimise Σ w_c s_c. Safety, physical and hard-engineering constraints get no slack at all. Engineering
constraints cost 10× more to relax than contract or capacity constraints, so the suggestion is always "move the
deadline before touching the engineering".

```python
from quflow_construction.optimisation import irreducible_infeasible_subset, relaxation_suggestions
m = LinearModel("pour_sequence", "min")
for a in ("form", "pour", "cure"):
    m.var(a, 0)
m.add("pour_after_form", {"pour": 1, "form": -1}, ">=", 3, "engineering", "formwork takes 3 days")
m.add("cure_after_pour", {"cure": 1, "pour": -1}, ">=", 7, "engineering_hard", "minimum curing 7 days")
m.add("handover", {"cure": 1}, "<=", 8, "contract", "handover by day 8")
m.add("exclusion", {"form": 1}, ">=", 0, "safety", "no work before permit")
m.set_objective({"cure": 1})
r = solve(m)
print(r.status.value, "|", r.proof)
iis = irreducible_infeasible_subset(m)
print("IIS:", [(c["constraint"], c["kind"]) for c in iis["iis"]])
print("hard constraints in the conflict:", iis["safety_constraints_involved"])
sug = relaxation_suggestions(m)
for s in sug["suggestions"]:
    print(f"  relax {s['constraint']} ({s['kind']}) by {s['relax_by']:.1f} -> {s['review']}")
```

*Verified output (executed at build, 0.02s):*

```text
INFEASIBLE | HiGHS proved the constraint system infeasible (primal infeasibility certificate)
IIS: [('pour_after_form', 'engineering'), ('cure_after_pour', 'engineering_hard'), ('handover', 'contract')]
hard constraints in the conflict: ['cure_after_pour']
  relax handover (contract) by 2.0 -> commercial/planning review
```

The answer reads like an engineer's note. Handover by day 8 conflicts with 3 days of formwork plus 7 days of curing,
and the cheapest fix is to move handover by 2 days. The curing rule is never offered for relaxation.

### 2.4 Shadow prices and sensitivity

For an LP, the dual value y_c of a constraint is the rate of change of the optimal objective per unit of its
right-hand side: y_c = ∂z*/∂b_c, valid while the basis is unchanged. A non-zero dual means the constraint is
**binding**, and its dual is what one more unit of that resource is worth. MILPs have no meaningful duals, so the SDK
re-solves with shifted right-hand sides instead (`sensitivity`).

```python
from quflow_construction.optimisation import lp_duals, sensitivity
m = LinearModel("aggregate_blend", "min")
for s, cost in (("quarryA", 18), ("quarryB", 14), ("recycled", 9)):
    m.var(s, 0)
m.add("demand", {"quarryA": 1, "quarryB": 1, "recycled": 1}, ">=", 1000, "contract")
m.add("recycled_cap", {"recycled": 1}, "<=", 250, "engineering", "≤ 25 % recycled in base course")
m.add("quarryB_capacity", {"quarryB": 1}, "<=", 500, "capacity")
m.set_objective({"quarryA": 18, "quarryB": 14, "recycled": 9})
r = solve(m)
print(r.summary(), {k: round(v) for k, v in r.solution.items()})
print("duals:", {k: round(v, 3) for k, v in lp_duals(m).items()})
print("re-solve with the recycled cap moved:", [(s["delta"], s["objective"]) for s in sensitivity(m, "recycled_cap", [-100, 0, 100])])
```

*Verified output (executed at build, 0.02s):*

```text
aggregate_blend: OPTIMAL | objective=1.375e+04 | bound=1.375e+04 | proof=LP optimality certificate (HiGHS simplex) {'quarryA': 250, 'quarryB': 500, 'recycled': 250}
duals: {'demand': 18.0, 'recycled_cap': -9.0, 'quarryB_capacity': -4.0}
re-solve with the recycled cap moved: [(-100, 14650.0), (0, 13750.0), (100, 12850.0)]
```

The quarry-B capacity dual of −4 says one more tonne of B capacity saves 4 (it replaces an 18-cost A tonne with a
14-cost B tonne). The recycled-content dual of −9 means each extra tonne of recycled allowance saves 9 (18 − 9): it displaces the
marginal quarry-A tonne. The demand dual of 18 is the marginal cost of aggregate. Whether to allow more recycled
content is an *engineering* decision. The dual only says what that decision is worth.

### 2.5 Multi-objective decisions

Cost, duration, carbon and disruption usually conflict. The SDK never folds them silently into one score:
- **Pareto filter.** A point a dominates b if it is no worse in every objective and better in one.
- **ε-constraint.** Minimise f₁ subject to f₂ ≤ ε for a sweep of ε. Unlike weighted sums, this reaches non-convex
  parts of the front.
- **Knee.** The point farthest from the line joining the extremes.
- **Hypervolume.** The area dominated relative to a reference point.
- **Weighted choice.** Only with explicitly stated weights that sum to 1.

```python
from quflow_construction.optimisation import pareto, knee, hypervolume_2d, weighted_choice
alts = [{"name": n, "cost": c, "co2": e} for n, c, e in
        [("OPC", 100, 320), ("25% FA", 103, 255), ("50% slag", 108, 190), ("LC3", 112, 170), ("bad", 115, 300)]]
S = {"cost": "min", "co2": "min"}
idx = pareto(alts, S)
print("Pareto set:", [alts[i]["name"] for i in idx])
front = [alts[i] for i in idx]
print("knee:", front[knee(front, ("cost", "co2"), S)]["name"])
print("hypervolume vs (120, 330):", hypervolume_2d(front, ("cost", "co2"), S, (120, 330)))
w = weighted_choice(front, S, {"cost": 0.7, "co2": 0.3})
print("weighted (0.7 cost, 0.3 carbon):", front[w["choice"]]["name"], "| scores", [round(x, 3) for x in w["scores"]])
```

*Verified output (executed at build, 0.00s):*

```text
Pareto set: ['OPC', '25% FA', '50% slag', 'LC3']
knee: 50% slag
hypervolume vs (120, 330): 2245.0
weighted (0.7 cost, 0.3 carbon): OPC | scores [0.7, 0.655, 0.493, 0.3]
```

### 2.6 Classic combinatorial engines

Several construction problems have exact polynomial algorithms that beat a general MILP:
- **Assignment** (crews to work fronts): Hungarian / linear assignment. The SDK maximises coverage first and then
  minimises cost. It also explains *why* a task is uncovered: forbidden pairs, or too few crews.
- **Minimum-cost flow** (earthworks cut→fill haulage): network simplex. Conservation Σ in − Σ out = demand. If demand
  cannot be carried, the result is INFEASIBLE.
- **k-shortest paths** for alternative access routes, and 2-opt / Clarke–Wright for deliveries (a heuristic, so it
  reports FEASIBLE).

```python
import numpy as np
from quflow_construction.optimisation import assignment, min_cost_flow
cost = np.array([[4, 2, 8], [4, 3, 7], [3, 1, 6]], float)
forb = np.array([[False, False, True], [False, False, False], [False, True, False]])
r = assignment(cost, ["crew1", "crew2", "crew3"], ["front A", "front B", "front C"], forbidden=forb)
print(r.summary(), r.solution)
# earthworks: cuts supply (+), fills demand (−) in m3; arcs (from, to, capacity, cost per m3 haul)
supplies = {"cut1": 600, "cut2": 400, "fill1": -500, "fill2": -500}
arcs = [("cut1", "fill1", 1000, 2.0), ("cut1", "fill2", 1000, 5.0), ("cut2", "fill1", 1000, 4.0), ("cut2", "fill2", 1000, 1.5)]
f = min_cost_flow(supplies, arcs)
print(f.summary(), {k: v for k, v in f.solution.items() if v})
```

*Verified output (executed at build, 0.00s):*

```text
assignment: OPTIMAL | objective=12 | proof=Hungarian algorithm with prohibitive costs on impossible pairs: exact for the lexicographic objective (maximise tasks covered, then minimise cost) [('crew1', 'front B', 2.0), ('crew2', 'front A', 4.0), ('crew3', 'front C', 6.0)]
min_cost_flow: OPTIMAL | objective=2,100 | proof=network simplex (exact; costs scaled to integer milli-units) {('cut1', 'fill1'): 500, ('cut1', 'fill2'): 100, ('cut2', 'fill2'): 400}
```

### 2.7 Solver strategy

HiGHS is the production solver. Other engines are registered with their licences and availability, so a deployment
can switch to OR-Tools CP-SAT, Gurobi or CPLEX where licensed, without changing the model code.

```python
from quflow_construction.optimisation import solvers
for s in solvers.table():
    print(f"  {s['solver']:<34} {', '.join(s['classes']):<30} licence: {s['licence']:<14} installed: {s['installed']}")
```

*Verified output (executed at build, 0.00s):*

```text
  HiGHS (via SciPy)                  LP, MILP, QP                   licence: MIT            installed: True
  SciPy optimize                     NLP, least squares, assignment licence: BSD-3          installed: True
  NetworkX                           min-cost flow, shortest paths, matching licence: BSD-3          installed: True
  Google OR-Tools (CP-SAT, routing)  CP, MILP, VRP                  licence: Apache-2.0     installed: False
  CVXPY                              convex                         licence: Apache-2.0     installed: False
  PuLP                               LP, MILP modelling             licence: BSD            installed: False
  SCIP                               MILP, MINLP                    licence: Apache-2.0 (v8+) installed: False
  IBM CPLEX                          LP, MILP, MIQP                 licence: commercial     installed: False
  BoTorch                            Bayesian optimisation          licence: MIT            installed: False
  DEAP                               evolutionary                   licence: LGPL-3.0       installed: False
```

**Labs:** use case 2 (labs 51–100) builds a model by hand, verifies solver output, extracts an IIS, computes duals,
sweeps ε-fronts and compares heuristics with exact methods.

---

# Part 2 — Scheduling and schedule risk (§6.1–6.2)

## Chapter 3 — The critical path method, from first principles

### 3.1 The network

A project is a directed acyclic graph (DAG):
- nodes are activities i with durations dᵢ ≥ 0 (a milestone has d = 0);
- arcs are relations i → j of four types, each with a lag L (a negative lag is a lead).

| Type | Meaning | Constraint | Bound on the successor start S_j |
|---|---|---|---|
| FS | finish-to-start | S_j ≥ F_i + L | S_j ≥ ES_i + d_i + L |
| SS | start-to-start | S_j ≥ S_i + L | S_j ≥ ES_i + L |
| FF | finish-to-finish | F_j ≥ F_i + L | S_j ≥ ES_i + d_i + L − d_j |
| SF | start-to-finish | F_j ≥ S_i + L | S_j ≥ ES_i + L − d_j |

### 3.2 Forward pass, backward pass and float

Process activities in **topological order** (Kahn's algorithm; a cycle is detected when no zero-in-degree node
remains):
- Forward pass: ES_j = max(project start, SNET_j, max over predecessors of the bound above), and EF_j = ES_j + d_j.
- The project finish is T = max EF, or the imposed deadline.
- Backward pass in reverse order: LF_i = min(T, FNLT_i, successor-derived late bounds), and LS_i = LF_i − d_i.
- Total float TF_i = LS_i − ES_i is how far i can slip without delaying the project.
- Free float FF_i is how far i can slip without delaying *any successor's early start*.
- The critical path is the chain with TF = 0 that drives the finish.
- **Negative float** means the deadline cannot be met even with unlimited resources. It is a planning fact, never
  rounded away.

**Hand example.**

| Activity | Duration | Relations |
|---|---|---|
| A excavate | 3 | |
| B formwork | 4 | SS+1 after A |
| C rebar | 2 | after A |
| D pour | 1 | after B and C |
| E cure | 7 | after D |
| F strip | 1 | after E |

The forward pass gives:
- ES_B = 0 + 1 = 1, so EF_B = 5.
- ES_C = 3, so EF_C = 5.
- ES_D = max(5, 5) = 5, so EF_D = 6.
- ES_E = 6, so EF_E = 13.
- ES_F = 13, so the finish is T = 14.

```python
from quflow_construction.scheduling import Activity, Dependency, Network, cpm
acts = [Activity("A", 3, "Excavate"), Activity("B", 4, "Formwork"), Activity("C", 2, "Rebar"),
        Activity("D", 1, "Pour"), Activity("E", 7, "Cure"), Activity("F", 1, "Strip")]
deps = [Dependency("A", "B", "SS", 1), Dependency("A", "C"), Dependency("B", "D"), Dependency("C", "D"),
        Dependency("D", "E"), Dependency("E", "F")]
net = Network(acts, deps)
r = cpm(net)
print(r.table())
print("finish:", r.project_finish, "| critical path:", " → ".join(r.critical_path))
```

*Verified output (executed at build, 0.00s):*

```text
id            ES     EF     LS     LF     TF     FF  crit
A                0      3      0      3      0      0  *
B                1      5      1      5      0      0  *
C                3      5      3      5      0      0  *
D                5      6      5      6      0      0  *
E                6     13      6     13      0      0  *
F               13     14     13     14      0      0  *
finish: 14.0 | critical path: A → B → D → E → F
```

B and C both finish on day 5, so both are critical. B is driven by A's start (SS+1) and C by A's finish. A useful
exercise: move B's lag to SS+0 and predict which activities lose criticality before running it.

### 3.3 Deadlines, constraints and negative float

Impose a contractual finish of day 12. Separately, add an FNLT ("finish no later than") of day 5 on the pour, whose
early finish is day 6:

```python
r12 = cpm(net, deadline=12)
print("negative float activities:", r12.negative_float)
print({k: r12.times[k].tf for k in "ABCDEF"})
acts2 = [Activity(a.id, a.duration, a.name, fnlt=(5 if a.id == "D" else None)) for a in acts]
r_f = cpm(Network(acts2, deps))
print("with FNLT(D)=5: TF of D =", r_f.times["D"].tf, "| negative:", r_f.negative_float)
```

*Verified output (executed at build, 0.00s):*

```text
negative float activities: ['A', 'B', 'C', 'D', 'E', 'F']
{'A': -2.0, 'B': -2.0, 'C': -2.0, 'D': -2.0, 'E': -2.0, 'F': -2.0}
with FNLT(D)=5: TF of D = -1.0 | negative: ['A', 'B', 'C', 'D']
```

With the day-12 deadline, every activity shows −2: the chain needs 14 days. With FNLT(D) = 5, the pour has
TF = −1, and so does everything that must precede it (A, B, C). E and F keep their float against the 14-day finish.
That is the honest message: no amount of resource
re-allocation fixes it. Durations must change (crash, Chapter 6), logic must change (fast-track) or the deadline must
move.

### 3.4 Lags, leads and the relation types

Here are the four relation types on one pair, each with lag 2, for i (d = 5) and j (d = 3):

```python
for t in ("FS", "SS", "FF", "SF"):
    rr = cpm(Network([Activity("i", 5), Activity("j", 3)], [Dependency("i", "j", t, 2)]))
    print(f"{t}: ES_j = {rr.times['j'].es:g}, EF_j = {rr.times['j'].ef:g}, finish = {rr.project_finish:g}")
```

*Verified output (executed at build, 0.00s):*

```text
FS: ES_j = 7, EF_j = 10, finish = 10
SS: ES_j = 2, EF_j = 5, finish = 5
FF: ES_j = 4, EF_j = 7, finish = 7
SF: ES_j = 0, EF_j = 3, finish = 5
```

The four types give FS: S_j ≥ 5 + 2 = 7; SS: S_j ≥ 0 + 2 = 2; FF: F_j ≥ 7, so S_j ≥ 4; SF: F_j ≥ 2, so S_j ≥ −1. In
the SF case the project start bound keeps S_j at 0.

### 3.5 Working calendars

Periods are working days. `WorkCalendar` maps them to dates using the working weekdays and holidays. EF is
exclusive: an activity with ES = 0, d = 5 occupies periods 0–4 and finishes on the date of period 4.

```python
import datetime as dt
from quflow_construction.scheduling import WorkCalendar
cal = WorkCalendar(dt.date(2026, 3, 2), holidays=[dt.date(2026, 3, 6)])     # Monday start, Friday holiday
for k in ("A", "E", "F"):
    t = r.times[k]
    print(f"{k}: starts {cal.date_of(int(t.es))} finishes {cal.finish_date(int(t.ef))}")
print("working days 2–16 March:", cal.working_days_between(dt.date(2026, 3, 2), dt.date(2026, 3, 16)))
```

*Verified output (executed at build, 0.00s):*

```text
A: starts 2026-03-02 finishes 2026-03-04
E: starts 2026-03-11 finishes 2026-03-19
F: starts 2026-03-20 finishes 2026-03-20
working days 2–16 March: 9
```

### 3.6 Sequencing templates for infrastructure types

Typical logic is a starting point, not a plan. The SDK ships templates for:
- roads and water distribution;
- sewers and power distribution;
- solar and building frames;
- bridges and telecom fibre;
- water treatment and industrial facilities.

It also ships *sequencing rules* that check common errors, such as surfacing before the base course or backfilling
before pressure testing.

```python
from quflow_construction.scheduling import TEMPLATES, template, check_sequence
print("templates:", sorted(TEMPLATES))
road = template("road_construction", scale=1.5)
rr = cpm(road)
print("road template:", len(road.activities), "activities, finish", rr.project_finish, "| critical:", rr.critical_path)
bad = Network([Activity("base", 5, "Base course"), Activity("surf", 4, "Asphalt surfacing"),
               Activity("backfill", 2, "Trench backfill"), Activity("pipe", 6, "Lay pipe")],
              [Dependency("pipe", "backfill"), Dependency("base", "surf")])
print("sequence check:", check_sequence(bad))
```

*Verified output (executed at build, 0.00s):*

```text
templates: ['bridge', 'building_frame', 'industrial_facility', 'power_distribution', 'renewable_solar', 'road_construction', 'sewer', 'telecom_fibre', 'water_distribution', 'water_treatment']
road template: 11 activities, finish 114.0 | critical: ['mob', 'clear', 'earth', 'subbase', 'base', 'prime', 'asphalt', 'marking', 'handover']
sequence check: [{'activity': 'surf', 'missing': 'cure', 'rule': 'deck must cure before surfacing'}, {'activity': 'surf', 'missing': 'prime', 'rule': 'prime coat must cure before surfacing'}, {'activity': 'backfill', 'missing': 'test', 'rule': 'pipes/services must be tested before backfill conceals them'}]
```

### 3.7 Failure modes

| Failure | Guardrail |
|---|---|
| cycle in the logic | `CycleError` with the cycle listed, before any calculation |
| dangling reference | `ValidationError` naming the unknown activity |
| deadline infeasible | negative float reported per activity |
| resource limits ignored | CPM is *resource-free*; Chapter 5 adds resources |

```python
from quflow_construction.core.errors import CycleError, ValidationError
try:
    Network([Activity("X", 1), Activity("Y", 1)], [Dependency("X", "Y"), Dependency("Y", "X")])
except CycleError as e:
    print("refused:", e)
try:
    Network([Activity("X", 1)], [Dependency("X", "Z")])
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: dependency cycle: X -> Y -> X
refused: 1 schedule validation issue(s)
```

**Labs:** use case 3 (labs 101–150) implements the forward and backward passes by hand, all four relation types, free
float, calendars and templates, and verifies them against the SDK.

---

## Chapter 4 — Schedule risk: PERT and Monte Carlo

### 4.1 Three-point estimates

An activity's duration is uncertain. With optimistic a, most-likely m and pessimistic b:

| Distribution | Mean | Standard deviation |
|---|---|---|
| beta-PERT | (a + 4m + b)/6 | (b − a)/6 |
| triangular | (a + m + b)/3 | √((a² + m² + b² − am − ab − mb)/18) |
| uniform | (a + b)/2 | (b − a)/√12 |

Lognormal is useful for right-skewed activities, such as earthworks in wet ground.

```python
from quflow_construction.scheduling import ThreePoint
for dist in ("pert", "triangular", "uniform"):
    t = ThreePoint(6, 8, 14, dist)
    print(f"{dist:<10} mean {t.mean:.3f}  sd {t.sd:.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
pert       mean 8.667  sd 1.333
triangular mean 9.333  sd 1.700
uniform    mean 10.000  sd 2.309
```

### 4.2 Classical PERT and its bias

PERT sums means and variances along the deterministic critical path and assumes normality:
T ~ N(Σ μᵢ, Σ σᵢ²), so P(T ≤ D) = Φ((D − μ_T)/σ_T).

It is known to be **optimistic** because it ignores near-critical paths. The maximum of several uncertain paths is
larger in expectation than any single path. This is the *merge-event bias*.

### 4.3 Monte Carlo

Monte Carlo replaces the approximation with simulation:
1. Sample every duration.
2. Add the risk drivers:
   - weather stoppages: each working period is lost with probability p, giving negative-binomial extra days;
   - material delivery delays;
   - equipment downtime: a breakdown with probability p, then a sampled repair;
   - rework: with probability p, a fraction of the work is repeated;
   - correlated groups: a shared lognormal factor, for example common ground conditions.
3. Run CPM.
4. Repeat n times.

The outputs:
- percentiles P10–P90 of the finish;
- P(meet deadline);
- the **criticality index**, the share of iterations in which an activity is critical;
- **Spearman sensitivity** of the finish to each duration, which gives a tornado ranking.

The standard error of a probability estimate p̂ from n runs is √(p̂(1 − p̂)/n). With n = 2,000 and p̂ = 0.5 it is
1.1 percentage points.

```python
from quflow_construction.scheduling import RiskModel, monte_carlo, pert
two_paths = Network([Activity("S", 0), Activity("P1", 10), Activity("P2", 10), Activity("E", 0)],
                    [Dependency("S", "P1"), Dependency("S", "P2"), Dependency("P1", "E"), Dependency("P2", "E")])
est = {"P1": ThreePoint(8, 10, 14), "P2": ThreePoint(8, 10, 14)}
p = pert(two_paths, est, deadline=11)
mc = monte_carlo(two_paths, RiskModel(est), 4000, seed=3, deadline=11)
print(f"PERT: mean {p['expected_finish']:.2f}, P(≤11) = {p['p_meet_deadline']:.2f}  | limitations: {p['limitations'][0]}")
print(f"MC  : mean {mc['mean']:.2f}, P(≤11) = {mc['p_meet_deadline']:.2f}, P80 {mc['P80']:.2f}")
print("criticality index:", {k: round(v, 2) for k, v in mc["criticality_index"].items() if k.startswith("P")})
```

*Verified output (executed at build, 2.32s):*

```text
PERT: mean 10.33, P(≤11) = 0.75  | limitations: ignores near-critical paths (merge-event bias: optimistic)
MC  : mean 10.98, P(≤11) = 0.51, P80 11.87
criticality index: {'P1': 0.5, 'P2': 0.5}
```

Two identical parallel paths make the bias visible. PERT looks at one path and is too optimistic. Monte Carlo takes
the maximum of both, and each path is critical about half the time.

### 4.4 A realistic risk model

Back to the slab network of Chapter 3:
- earthworks are lognormal;
- the pour is weather-sensitive;
- the rebar supplier is late with a triangular delay;
- the pump may break down;
- 10% of formwork may need rework.

```python
model = RiskModel(
    estimates={"A": ThreePoint(2.5, 3, 5, "lognormal"), "B": ThreePoint(3, 4, 6), "E": ThreePoint(7, 7, 9)},
    weather_sensitive={"A": 0.15, "D": 0.3},
    delivery_delay={"C": ThreePoint(0, 1, 4, "triangular")},
    downtime={"D": (0.1, ThreePoint(0.5, 1, 2))},
    rework={"B": (0.1, 0.5)})
mc = monte_carlo(net, model, 3000, seed=7, deadline=16)
print(f"deterministic {mc['deterministic_finish']}, mean {mc['mean']:.2f}, P10 {mc['P10']:.1f} P50 {mc['P50']:.1f} "
      f"P80 {mc['P80']:.1f} P90 {mc['P90']:.1f}")
print(f"P(meet deterministic) = {mc['p_deterministic_met']:.2f} | P(≤16) = {mc['p_meet_deadline']:.2f}")
print("tornado (Spearman):", {k: round(v, 2) for k, v in list(mc["sensitivity_spearman"].items())[:4]})
print(mc["evidence"], "—", mc["disclaimer"])
```

*Verified output (executed at build, 3.98s):*

```text
deterministic 14.0, mean 17.46, P10 15.6 P50 17.3 P80 18.7 P90 19.6
P(meet deterministic) = 0.00 | P(≤16) = 0.17
tornado (Spearman): {'A': 0.56, 'C': 0.54, 'D': 0.39, 'E': 0.17}
simulated — A probabilistic schedule forecast; it is not a contractual determination of delay, entitlement or responsibility.
```

Read the tornado before acting:
- Earthworks (A: lognormal, weather-sensitive) and the late rebar delivery (C) dominate.
- The one-day pour (D) still ranks third because of its weather and breakdown exposure.
- Formwork (B), the activity a planner might instinctively "speed up", is not even in the top four.

The effective mitigations are an earlier rebar order or expediting, and a dry-season window for earthworks. Neither
is a faster formwork crew. Note too that P(meet the deterministic 14 days) is essentially zero. The deterministic
finish is not a plan to promise.

### 4.5 Guardrails

- A forecast is SIMULATED evidence. It is not a contractual delay determination, so the disclaimer travels with the
  result.
- Every input distribution is an assumption to review. The seed and n make the run reproducible.
- Never report P50 alone. Contingency belongs at P80/P90, as the client's risk appetite dictates.

**Labs:** use case 4 (labs 151–200) samples distributions by hand, demonstrates the merge bias, builds tornado
rankings, and checks the Monte Carlo standard error.

---

# Part 3 — Resource-constrained scheduling and schedule control (§6.2–6.7)

## Chapter 5 — Resource-constrained project scheduling (RCPSP)

### 5.1 Why CPM is not a plan

CPM assumes unlimited crews and machines. Real sites have three steel-fixing gangs, one tower crane and one concrete
pump. The **RCPSP** adds renewable resources r with capacity C_r(t) (time-varying for shift patterns or a crane
dismantle) and per-period use u_{jr}. On top of that come:

* **release dates.** An activity cannot start before its material arrives;
* **blocked periods.** Site-access windows, road-closure permits, school-hours restrictions;
* **deadlines.** Contractual milestones;
* **a per-period budget.** Cash as a resource.

A capacity-1 resource is how a *safety rule* is expressed, for example "only one lift at a time in zone B".

### 5.2 The time-indexed MILP

Let x_{j,t} ∈ {0,1} mean "activity j starts at period t". Then:

  Σ_t x_{j,t} = 1                                    (every activity starts once)
  S_j = Σ_t t·x_{j,t}                                (start time)
  S_j ≥ S_i + d_i + L_ij   for every FS link          (precedence; SS/FF/SF converted through CPM bounds)
  Σ_j Σ_{τ=t−d_j+1}^{t} u_{jr} x_{j,τ} ≤ C_r(t)  ∀ r, t   (resource use in period t)
  x_{j,t} = 0 for t < release_j or if [t, t+d_j) meets a blocked period
  C_max ≥ S_j + d_j,   minimise C_max.

The model is exact: HiGHS proves OPTIMAL or INFEASIBLE. It grows with the horizon H, so for large projects the SDK
uses heuristics and reports the gap to a **lower bound**:

  LB = max( CPM length,  max_r ⌈ Σ_j d_j u_{jr} / C_r ⌉ ).

### 5.3 The serial schedule-generation scheme

Serial SGS:
1. Take activities in priority order, choosing only from those whose predecessors are scheduled.
2. Place each at the earliest time where precedence, release and resource capacity all hold for its whole duration.

The result is always feasible. Priority rules:
- LFT (latest finish);
- MINSLK (minimum total float);
- LST (latest start);
- GRPW (greatest rank positional weight);
- SPT (shortest processing time);
- MTS (most total successors).

`multi_pass` tries all of them and adds regret-biased random sampling.

```python
from quflow_construction.scheduling import Activity, Dependency, Network, cpm
from quflow_construction.scheduling.rcpsp import (RCPSP, ResourceProfile, serial_sgs, multi_pass, exact_time_indexed,
                                                  makespan, resource_histogram, RULES)
acts = [Activity("A", 3, resources={"crew": 2}), Activity("B", 4, resources={"crew": 2}),
        Activity("C", 2, resources={"crew": 1, "crane": 1}), Activity("D", 3, resources={"crew": 2, "crane": 1}),
        Activity("E", 2, resources={"crew": 1}), Activity("F", 4, resources={"crew": 2})]
deps = [Dependency("A", "C"), Dependency("B", "D"), Dependency("C", "E"), Dependency("D", "E"), Dependency("A", "F")]
net = Network(acts, deps)
P = RCPSP(net, {"crew": ResourceProfile("crew", 3), "crane": ResourceProfile("crane", 1)})
print("CPM (unlimited):", cpm(net).project_finish, "| lower bounds:", P.lower_bounds())
for rule in RULES:
    s = serial_sgs(P, rule)
    print(f"  SGS {rule:<6} makespan {makespan(P, s)}  violations {P.verify(s)}")
mp = multi_pass(P)
ex = exact_time_indexed(P)
print("multi-pass:", mp.summary())
print("exact     :", ex.summary())
print("crew use per period:", resource_histogram(P, ex.solution, "crew"))
```

*Verified output (executed at build, 0.16s):*

```text
CPM (unlimited): 9.0 | lower bounds: {'critical_path': 9.0, 'resource': 11, 'best': 11}
  SGS LFT    makespan 16  violations []
  SGS MINSLK makespan 14  violations []
  SGS LST    makespan 14  violations []
  SGS GRPW   makespan 14  violations []
  SGS SPT    makespan 14  violations []
  SGS MTS    makespan 14  violations []
multi-pass: rcpsp: FEASIBLE | objective=14 | bound=11 | gap=21.43% (optimality not proven)
exact     : rcpsp_time_indexed: OPTIMAL | objective=14 | bound=14 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
crew use per period: [2, 2, 2, 2, 3, 3, 2, 2, 2, 2, 3, 3, 2, 2]
```

Read this carefully. There are two lower bounds:
- CPM gives 9 days.
- The crew-work bound is ⌈(3·2 + 4·2 + 2·1 + 3·2 + 2·1 + 4·2)/3⌉ = ⌈32/3⌉ = 11.

So no schedule can finish before day 11. Now compare the methods:
- The LFT rule gives 16 and the other rules give 14.
- `multi_pass` keeps 14 but can only say FEASIBLE with a 21% gap to the bound of 11.
- The exact MILP closes the question: **14 is optimal**. The bound of 11 is not achievable because the crane forces C
  and D apart and the crew pairs do not pack perfectly.

So the heuristic's 14 was in fact optimal. Only the exact model could prove it. `verify()` re-checks every schedule
independently, and all violation lists are empty.

### 5.4 Materials, access windows and deadlines

The model also takes:
- a late material delivery for D;
- a road-closure permit that blocks F in periods 5–7;
- a contractual milestone of E finishing by day 13.

```python
P2 = RCPSP(net, {"crew": ResourceProfile("crew", 3), "crane": ResourceProfile("crane", 1)},
           release={"D": 6}, blocked={"F": {5, 6, 7}}, deadlines={"E": 13})
r2 = exact_time_indexed(P2)
print(r2.summary())
if r2.solution:
    print("starts:", r2.solution, "| verify:", P2.verify(r2.solution))
P3 = RCPSP(net, {"crew": ResourceProfile("crew", 3), "crane": ResourceProfile("crane", 1)},
           release={"D": 9}, deadlines={"E": 13})
r3 = exact_time_indexed(P3)
print("material at day 9:", r3.status.value, "|", r3.proof)
```

*Verified output (executed at build, 0.06s):*

```text
rcpsp_time_indexed: OPTIMAL | objective=14 | bound=14 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
starts: {'A': 0, 'B': 3, 'C': 5, 'D': 7, 'E': 11, 'F': 10} | verify: []
material at day 9: INFEASIBLE | HiGHS proved the constraint system infeasible (primal infeasibility certificate)
```

With the material at day 9, D finishes at 12 at the earliest and E at 14, which breaks the day-13 milestone. The
solver proves INFEASIBLE rather than returning a plan that silently misses the milestone. The recovery options are
the same as for negative float: expedite the delivery, change the logic, or renegotiate the milestone.

### 5.5 Time-varying capacity and levelling

Capacity can change per period. Below, the crane is out for maintenance in periods 2–5, and the exact model
re-sequences around the gap. **Resource levelling** answers a different question: *given a makespan limit, what is
the smallest peak use of one resource?* A flatter histogram means fewer hire/demobilise cycles and a smaller site
compound. Levelling trades time for smoothness, so it only helps when the deadline has slack.

```python
from quflow_construction.scheduling.rcpsp import level_resources
P4 = RCPSP(net, {"crew": ResourceProfile("crew", 4), "crane": ResourceProfile("crane", 1)})
e4 = exact_time_indexed(P4)
P5 = RCPSP(net, {"crew": ResourceProfile("crew", 4), "crane": ResourceProfile("crane", 1, {t: 0 for t in range(2, 6)})})
e5 = exact_time_indexed(P5)
print("4 crews:", e4.objective, "days | crane out in periods 2–5:", e5.objective, "days")
print("crew histogram (fastest):", resource_histogram(P4, e4.solution, "crew"))
for limit in (10, 13, 14):
    lv = level_resources(P4, "crew", limit)
    print(f"levelled within {limit} days: peak {lv.objective:g} crews -> {resource_histogram(P4, lv.solution, 'crew')}")
```

*Verified output (executed at build, 0.24s):*

```text
4 crews: 10 days | crane out in periods 2–5: 13 days
crew histogram (fastest): [4, 4, 4, 3, 1, 4, 4, 4, 3, 1]
levelled within 10 days: peak 4 crews -> [4, 4, 4, 3, 3, 4, 4, 4, 1, 1]
levelled within 13 days: peak 4 crews -> [4, 4, 4, 2, 1, 1, 2, 2, 2, 2, 2, 3, 3]
levelled within 14 days: peak 3 crews -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3]
```

The fastest schedule (10 days) needs a peak of 4 crews. Allowing 13 days does not help: the peak stays at 4. At 14
days the peak drops to 3, so one fewer gang on site for the whole job. Whether four extra days are worth one gang is
a commercial decision. The model shows the exact price of each option.

### 5.6 Multi-project portfolios

Projects that share a crane fleet or specialist gangs delay each other. `portfolio` does three things:
- merges the project networks, prefixing ids as `project:activity`;
- adds cross-project links, for example "tower B's piling rig comes from tower A";
- reports each project's delay relative to its stand-alone CPM.

```python
from quflow_construction.scheduling import ProjectSpec, portfolio
pA = Network([Activity("pile", 6, resources={"rig": 1}), Activity("frame", 8, resources={"crew": 2})],
             [Dependency("pile", "frame")])
pB = Network([Activity("pile", 5, resources={"rig": 1}), Activity("frame", 6, resources={"crew": 2})],
             [Dependency("pile", "frame")])
pf = portfolio([ProjectSpec("towerA", pA, 2.0), ProjectSpec("towerB", pB, 1.0)],
               {"rig": ResourceProfile("rig", 1), "crew": ResourceProfile("crew", 3)})
print("portfolio:", pf["status"], "finish", pf["portfolio_finish"], "| LB", pf["lower_bound"])
for p in pf["projects"]:
    print(f"  {p['project']}: finish {p['finish']} (alone {p['standalone_cpm_finish']}) delay {p['delay_from_sharing']}")
```

*Verified output (executed at build, 0.02s):*

```text
portfolio: FEASIBLE finish 19 | LB 14.0
  towerA: finish 19 (alone 14.0) delay 5.0
  towerB: finish 11 (alone 11.0) delay 0.0
```

**Labs:** use case 5 (labs 201–250) implements serial SGS by hand, compares priority rules, builds the time-indexed
model, adds releases and access windows, proves infeasibility and levels resources.

---

## Chapter 6 — Schedule control: crashing, fast-tracking, progress, earned value, delay and linear works

### 6.1 Crashing: the time–cost trade-off

Each activity j can be shortened by y_j ∈ [0, d_j − d_j^min] at a cost c_j per period, which reflects overtime, more
crews or faster plant. The **crashing LP** is:

  min Σ c_j y_j   s.t. precedence with durations d_j − y_j,   S_j + d_j − y_j ≤ deadline,   0 ≤ y_j ≤ d_j − d_j^min.

Solving it for a sweep of deadlines traces the project **time–cost curve**. The curve is piecewise linear, convex and
non-increasing in the deadline. The economically sensible deadline balances direct crash cost against indirect cost
per day.

```python
from quflow_construction.scheduling import CrashOption, crash, time_cost_curve, recovery_options
net6 = Network([Activity("A", 5), Activity("B", 8), Activity("C", 6), Activity("D", 4)],
               [Dependency("A", "B"), Dependency("A", "C"), Dependency("B", "D"), Dependency("C", "D")])
opts = {"A": CrashOption(3, 400), "B": CrashOption(5, 250), "C": CrashOption(4, 300), "D": CrashOption(3, 600)}
print("normal finish:", cpm(net6).project_finish)
for row in time_cost_curve(net6, opts, [17, 16, 15, 14, 13, 12, 11]):
    print(f"  deadline {row['deadline']:>2}: {row['status']:<10} crash cost {row['crash_cost']}  {row['crashed']}")
print("recover to 10:", recovery_options(net6, opts, 10))
```

*Verified output (executed at build, 0.03s):*

```text
normal finish: 17.0
  deadline 17: OPTIMAL    crash cost 0.0  {}
  deadline 16: OPTIMAL    crash cost 250.0  {'B': 1.0}
  deadline 15: OPTIMAL    crash cost 500.0  {'B': 2.0}
  deadline 14: OPTIMAL    crash cost 900.0  {'A': 1.0, 'B': 2.0}
  deadline 13: OPTIMAL    crash cost 1300.0  {'A': 2.0, 'B': 2.0}
  deadline 12: OPTIMAL    crash cost 1850.0  {'A': 2.0, 'B': 3.0, 'C': 1.0}
  deadline 11: OPTIMAL    crash cost 2450.0  {'A': 2.0, 'B': 3.0, 'C': 1.0, 'D': 1.0}
recover to 10: {'feasible': False, 'fully_crashed_finish': 11.0, 'message': 'target 10 unreachable by crashing alone; best possible 11.0'}
```

Follow the curve step by step:
- **17 → 16 → 15:** crash B at 250 per day. B is on the only critical path, A–B–D (5 + 8 + 4 = 17).
- **At 15:** A–C–D (5 + 6 + 4 = 15) becomes critical too. Every further day must shorten *both* paths. The options
  are A or D, which lie on both paths (400 and 600), or B and C together (250 + 300 = 550).
- **15 → 14 → 13:** crash A, the cheapest option at 400.
- **13 → 12:** A has reached its minimum (5 → 3), so B and C go together at 550. The cost rises from 1,300 to 1,850.
- **12 → 11:** B has reached its minimum (8 → 5), so the next cheapest is D at 600.
- **Below 11:** impossible. `recovery_options` reports the fully crashed floor of 11 days instead of a fake plan.

The curve is convex: each extra day costs at least as much as the previous one. That convexity is why the cost-optimal
deadline is where the marginal crash cost first exceeds the indirect cost saved per day.

### 6.2 Fast-tracking

Fast-tracking converts FS links into SS links with an overlap. The SDK reports the time saved *together with* the
rework exposure, because overlapping design and construction is a risk decision, not a free gain.

```python
from quflow_construction.scheduling import fast_track
ft = fast_track(net6, [("A", "B")], 0.4)
print({k: v for k, v in ft.items() if k != "network"})
```

*Verified output (executed at build, 0.00s):*

```text
{'before': 17.0, 'after': 15.32, 'assumption': 'successor durations +10% × overlap for rework', 'note': 'fast-tracking moves risk into rework and coordination; review with the design team'}
```

### 6.3 Progress updates and baseline comparison

At a **data date** the schedule is re-forecast:
- completed activities are fixed at their actuals;
- in-progress activities keep their actual start, and their remaining duration starts at the data date;
- not-started activities cannot start before the data date.

Inconsistent progress data (actual start after the data date, "finished" at 60%) is reported, not corrected.

```python
from quflow_construction.scheduling import Progress, update, compare, earned_value
prog = {"A": Progress(actual_start=0, actual_finish=6, percent_complete=1.0, actual_cost=5200),
        "B": Progress(actual_start=6, remaining=5, percent_complete=0.4, actual_cost=3900),
        "C": Progress(actual_start=7, remaining=4, percent_complete=0.3, actual_cost=2100)}
up = update(net6, prog, data_date=9)
print("forecast finish:", up["forecast_finish"], "| critical:", up["critical_path"], "| data issues:", up["data_quality_issues"])
cmp = compare(net6, up["network"])
print("finish variance:", cmp["finish_variance"], "| critical path changed:", cmp["critical_path_changed"])
```

*Verified output (executed at build, 0.00s):*

```text
forecast finish: 18.0 | critical: ['A', 'B', 'D'] | data issues: []
finish variance: 1.0 | critical path changed: False
```

### 6.4 Earned value and earned schedule

**Earned value** uses three measures:
- PV, the budgeted cost of work scheduled by the data date;
- EV, the budgeted cost of work performed;
- AC, the actual cost.

These give SV = EV − PV and CV = EV − AC, with SPI = EV/PV and CPI = EV/AC. The forecasts are:
- EAC = BAC/CPI if past cost performance continues;
- EAC = AC + (BAC − EV) if the remaining work goes to budget;
- TCPI = (BAC − EV)/(BAC − AC), the efficiency needed to finish on budget.

SPI is known to converge to 1 at completion even for late projects. **Earned schedule** fixes this: ES is the time at
which PV(t) = EV, and SPI(t) = ES/AT stays meaningful to the end.

```python
ev = earned_value(net6, prog, 9, {"A": 5000, "B": 8000, "C": 6000, "D": 4000})
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in ev.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'BAC': 23000, 'PV': 13000.0, 'EV': 10000.0, 'AC': 11200, 'SV': -3000.0, 'CV': -1200.0, 'SPI': 0.769, 'CPI': 0.893, 'EAC_cpi': 25760.0, 'EAC_budget_rate': 24200.0, 'TCPI': 1.102, 'ES': 7.5, 'SPI_t': 0.833, 'forecast_duration_es': 20.4}
```

**Interpretation at day 9:**
- **Schedule:** 13,000 of work was planned and 10,000 earned, so SPI = 0.77 and the job is behind.
- **Cost:** that 10,000 of work cost 11,200, so CPI = 0.89 and the job is over cost.
- **Earned schedule:** the work done was planned to be done by day 7.5, so SPI(t) = 7.5/9 = 0.83. The 17-day plan
  projects to about 20.4 days.
- **To recover the budget:** the remaining work must run at TCPI = 1.10, i.e. 10% better than plan. That is a warning
  sign, not a target to assume.

### 6.5 Delay impact (time impact analysis)

Insert a **fragnet** (the new work or event) linked into the schedule at the time it occurred, then compare
completion. This is a *forecast*. Entitlement and responsibility are contractual matters, so the disclaimer travels
with the result.

```python
from quflow_construction.scheduling import delay_impact
frag = [Activity("utility_strike", 3, "Repair struck water main")]
di = delay_impact(net6, frag, [Dependency("utility_strike", "C")], "utility strike under C", event_time=6)
print({k: v for k, v in di.items() if k in ("event", "event_time", "finish_before", "finish_after", "impact")})
print(di.get("disclaimer"))
```

*Verified output (executed at build, 0.00s):*

```text
{'event': 'utility strike under C', 'event_time': 6, 'finish_before': 17.0, 'finish_after': 19.0, 'impact': 2.0}
A probabilistic schedule forecast; it is not a contractual determination of delay, entitlement or responsibility.
```

### 6.6 Linear works: line of balance

Roads, pipelines and rail are *linear*: each crew moves along the chainage at a production rate. Activity i reaches
chainage x at time t_i(x) = start_i + x / rate_i. The follower must stay at least a buffer behind its predecessor at
*every* x. Because both lines are straight, it is enough to check the two ends x = 0 and x = L. A faster follower
starting too early catches up at the far end, so the SDK computes the minimum compliant start.

```python
from quflow_construction.scheduling import LinearActivity, line_of_balance
lob = line_of_balance(6000, [LinearActivity("earthworks", 300, 0), LinearActivity("subbase", 500, 3, 2),
                             LinearActivity("base", 400, 6, 2), LinearActivity("asphalt", 1200, 9, 1)])
for row in lob["schedule"]:
    print(f"  {row['activity']:<10} start {row['start']:6.2f} finish {row['finish']:6.2f} (rate {row['rate']} m/d)")
print("conflicts:", [(c["activity"], round(c["gap_at_end"], 2)) for c in lob["conflicts"]])
print("adjustments:", lob["adjustments"])
```

*Verified output (executed at build, 0.00s):*

```text
  earthworks start   0.00 finish  20.00 (rate 300 m/d)
  subbase    start  10.00 finish  22.00 (rate 500 m/d)
  base       start  12.00 finish  27.00 (rate 400 m/d)
  asphalt    start  23.00 finish  28.00 (rate 1200 m/d)
conflicts: [('subbase', -5.0), ('base', -1.0), ('asphalt', -13.0)]
adjustments: [{'activity': 'subbase', 'shift_start_by': 7.0}, {'activity': 'base', 'shift_start_by': 6.0}, {'activity': 'asphalt', 'shift_start_by': 14.0}]
```

### 6.7 Discrete-event simulation with breakdowns

When resources break down and activities queue for them, durations alone are not enough.
`simulate_network` executes the schedule event by event:
- each activity grabs its resource units when its predecessors are done;
- resource pools fail with exponential MTBF and recover after MTTR.

The output is the distribution of the finish and the mean wait per activity.

```python
from quflow_construction.scheduling import SimResource, simulate_network, ThreePoint
simnet = Network([Activity("A", 3, resources={"crew": 2}), Activity("B", 4, resources={"crew": 2}),
                  Activity("C", 2, resources={"crew": 1, "pump": 1}), Activity("D", 3, resources={"crew": 2, "pump": 1})],
                 [Dependency("A", "C"), Dependency("B", "D")])
for mtbf in (None, 10.0, 4.0):
    s = simulate_network(simnet, {"crew": SimResource("crew", 3), "pump": SimResource("pump", 1, mtbf, 1.5)},
                         {"A": ThreePoint(2, 3, 5), "B": ThreePoint(3, 4, 6)}, n=300, seed=1)
    print(f"pump MTBF {mtbf}: CPM {s['cpm_finish']}, mean {s['mean']:.2f}, P90 {s['P90']:.2f}, "
          f"wait(D) {s['mean_wait']['D']:.2f}")
```

*Verified output (executed at build, 0.17s):*

```text
pump MTBF None: CPM 7.0, mean 12.27, P90 13.27, wait(D) 3.16
pump MTBF 10.0: CPM 7.0, mean 13.82, P90 16.57, wait(D) 3.17
pump MTBF 4.0: CPM 7.0, mean 15.08, P90 18.34, wait(D) 3.22
```

Even with reliable pumps the mean finish (12.3) is far above the CPM figure of 7. A and B each need two of the three
crews, so they cannot overlap. This is the resource effect from Chapter 5, now with random durations. As the pump's
MTBF falls from ∞ to 4 working days, the P90 climbs from 13.3 to 18.3. Here the case for a standby pump is visible as
a number.

**Labs:** use case 6 (labs 251–300) builds the crashing LP, traces time–cost curves, computes EVM and earned schedule
by hand, runs time impact analysis and line-of-balance checks, and simulates breakdowns.

---

# Part 4 — Workforce, crews, equipment and lifting (§7)

## Chapter 7 — Workforce: qualifications, crew allocation, crew composition and shifts

### 7.1 The rules come first

A crew that is cheap but unqualified is not a cheaper option. It is an *impossible* one. Before any optimisation, the
SDK computes `qualification_issues(crew, task, date)`. The checks are:
- every required skill is present in the required number;
- every required certificate is held by someone *and valid on that date*, with expired holders named;
- everyone is inducted for the site;
- the crew can operate the required equipment type;
- the task fits within the daily-hours limit at the crew's productivity.

Pairs with issues never enter the optimisation. They are listed in `rejected_pairs`, so "why wasn't crew C used?"
always has an answer.

### 7.2 The crew allocation MILP

Variables: x_{c,t} ∈ {0,1} (crew c does task t) and u_t ∈ [0,1] (task t unserved).

  min Σ cost_{c,t} x_{c,t} + Σ M·priority_t·u_t
  s.t. Σ_c x_{c,t} + u_t = 1 for every task,     Σ_{t in period p} x_{c,t} ≤ 1 for every crew and period.

The cost of a pair is:
- normal hours at crew rates;
- overtime hours beyond the normal day, at the overtime multiplier;
- travel and mobilisation between locations;
- a disruption penalty when re-planning would move a task away from its previous crew.

M = 10⁶ makes coverage lexicographically first. The *reported* objective excludes the penalty, the bound is adjusted
to match, and unserved tasks get a reason.

```python
import datetime as dt
from quflow_construction.workforce import (Certification, Worker, Crew, Task, qualification_issues, allocate_crews,
                                           build_crew, ShiftRules, plan_shifts)
D = dt.date(2026, 6, 1)
def w(i, skills, certs=(), rate=20.0, inducted=("site1", "site2")):
    return Worker(i, set(skills), [Certification(c, e) for c, e in certs], rate, inductions=set(inducted))
crews = [Crew("C1", [w("ann", ["rigger", "operator"], [("rigging", dt.date(2027, 1, 1))], 28), w("bo", ["labourer"])], "depot"),
         Crew("C2", [w("cy", ["rigger"], [("rigging", dt.date(2026, 3, 1))], 25), w("di", ["labourer"])], "site2"),
         Crew("C3", [w("ed", ["steelfixer"], rate=24), w("fi", ["steelfixer"], rate=24)], "site1")]
tasks = [Task("lift_beams", "site1", 0, 8, {"rigger": 1}, {"rigging"}),
         Task("fix_rebar", "site1", 0, 9, {"steelfixer": 2}),
         Task("clear_area", "site2", 0, 6, {"labourer": 1})]
print("C2 for lift_beams:", qualification_issues(crews[1], tasks[0], D))
travel = lambda a, b: 0 if a == b else 150
r = allocate_crews(crews, tasks, D, travel)
print(r.summary())
for row in r.solution:
    print(f"  {row['task']:<11} ← {row['crew']} cost {row['cost']:.0f} overtime {row['overtime_h']:.0f} h")
print("unassigned:", r.diagnostics["unassigned"])
```

*Verified output (executed at build, 0.01s):*

```text
C2 for lift_beams: ["no valid rigging certificate (expired: ['cy'])"]
crew_allocation: OPTIMAL | objective=1,260 | bound=1,260 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
  lift_beams  ← C1 cost 534 overtime 0 h
  fix_rebar   ← C3 cost 456 overtime 1 h
  clear_area  ← C2 cost 270 overtime 0 h
unassigned: {}
```

Read the result carefully:
- C2's rigger holds a rigging certificate that expired in March, so C2 can never take the lift, however cheap it is.
- The rebar task takes 9 h, so the steel fixers work one overtime hour each.
- The labouring task goes to whichever crew is cheapest *including travel*.

### 7.3 Building a crew from a worker pool

Composing a crew is a **set multicover** problem:
- choose workers w_i ∈ {0,1}, and let each chosen worker fill at most one skill slot a_{i,s};
- cover each skill's required count;
- require at least one holder of each certificate;
- minimise total hourly cost.

Only workers inducted for the site are eligible. If no eligible worker has a skill, INFEASIBLE comes with the reason.

```python
pool = [w("g1", ["carpenter"], rate=22), w("g2", ["carpenter", "first_aid"], [("first_aid", dt.date(2027, 6, 1))], 24),
        w("g3", ["carpenter"], rate=21, inducted=()), w("g4", ["labourer"], rate=15), w("g5", ["labourer", "carpenter"], rate=19)]
bc = build_crew(pool, {"carpenter": 2, "labourer": 1}, "site1", D, certifications=["first_aid"])
print(bc.summary(), bc.solution)
print(build_crew(pool, {"welder": 1}, "site1", D).proof)
```

*Verified output (executed at build, 0.01s):*

```text
crew_composition: OPTIMAL | objective=58 | bound=58 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 ['g2', 'g4', 'g5']
no inducted worker has skill welder
```

### 7.4 Shift rostering

`plan_shifts` is a roster MILP:
- Variables: y_{w,d,s} ∈ {0,1} for the day and night shifts.
- Demand per (day, shift) is met, or a shortfall s_{d,s} is reported.
- At most one shift per day.
- No day shift straight after a night shift, as a safety rest rule.
- At most K consecutive working days in any K + 1 window.
- A weekly hours cap.
- Night shifts cost 1.25×, and shortfalls are heavily penalised.

All the rest rules are *safety* constraints, never relaxed for cover.

```python
rules = ShiftRules(shift_hours=10, max_consecutive_days=5, max_week_hours=50)
demand = {(d, "day"): 2 for d in range(7)}
demand.update({(d, "night"): 1 for d in range(7)})
sp = plan_shifts(["w1", "w2", "w3", "w4"], 7, demand, rules)
print(sp.summary())
for d in range(7):
    print(f"  day {d}: day {sp.solution['roster'][(d, 'day')]}, night {sp.solution['roster'][(d, 'night')]}")
print("shortfall:", sp.solution["shortfall"])
```

*Verified output (executed at build, 0.03s):*

```text
shift_plan: OPTIMAL | objective=1.002e+04 | bound=1.002e+04 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 | warnings=1
  day 0: day ['w2', 'w3'], night ['w4']
  day 1: day ['w2', 'w3'], night ['w1']
  day 2: day ['w2', 'w4'], night []
  day 3: day ['w1', 'w4'], night ['w2']
  day 4: day ['w1', 'w3'], night ['w2']
  day 5: day ['w1', 'w4'], night ['w3']
  day 6: day ['w1', 'w4'], night ['w3']
shortfall: {(2, 'night'): 1.0}
```

There are 21 shift-slots per week and four workers who can each work at most 5 shifts (50 h ÷ 10 h). That is at most
20 shifts, so one slot must go short. The model says so instead of breaking a rest rule.

**Labs:** use case 7 (labs 301–350) implements qualification checks, the crew MILP with overtime and travel, crew
composition and rest-rule rosters.

---

## Chapter 8 — Equipment: safe assignment, lifting, fleet deployment, rent-or-own and maintenance

### 8.1 Hard safety rules

A machine cannot be assigned if any of these hold:
- its status is not *available* (breakdown, maintenance, standby);
- its inspection expired before the work date;
- the load exceeds its rated capacity.

Crane load charts give rated capacity by radius. Between chart points the SDK takes the **next larger radius's
capacity**, a conservative step. Outside the chart, the lift is refused with `SafetyConstraintError` rather than
extrapolated.

```python
from quflow_construction.equipment import Equipment, LoadChart, check_assignment, plan_lift
chart_50 = LoadChart([3, 6, 10, 14, 18, 22, 26], [50, 36, 22, 15, 11, 8.5, 6.5])
chart_90 = LoadChart([4, 8, 12, 16, 20, 26, 32], [90, 62, 44, 33, 25, 18, 13])
cranes = [Equipment("MC50", "mobile_crane", 50, 1, operating_cost_per_h=180, load_chart=chart_50, inspection_due=dt.date(2026, 12, 1)),
          Equipment("MC90", "mobile_crane", 90, 1, operating_cost_per_h=310, load_chart=chart_90, inspection_due=dt.date(2026, 12, 1)),
          Equipment("MC60", "mobile_crane", 60, 1, operating_cost_per_h=200, load_chart=chart_90, inspection_due=dt.date(2026, 5, 1))]
for r_m in (10, 12, 15):
    print(f"MC50 rated at {r_m} m:", chart_50.capacity(r_m), "t")
print(check_assignment(cranes[0], D, 9.0, 20))
for load, rad in ((8.0, 12), (12.0, 18), (12.0, 40)):
    pl = plan_lift(cranes, load, rad, D)
    print(f"lift {load} t at {rad} m ->", pl["status"], pl.get("crane"), round(pl.get("utilisation", 0), 2), "| rejected:", list(pl["rejected"]))
```

*Verified output (executed at build, 0.01s):*

```text
MC50 rated at 10 m: 22.0 t
MC50 rated at 12 m: 15.0 t
MC50 rated at 15 m: 11.0 t
['MC50 lift 9.0 t at 20 m exceeds rated 8.5 t']
lift 8.0 t at 12 m -> PLANNED MC50 0.53 | rejected: ['MC60']
lift 12.0 t at 18 m -> PLANNED MC90 0.48 | rejected: ['MC50', 'MC60']
lift 12.0 t at 40 m -> REFUSED None 0 | rejected: ['MC50', 'MC90', 'MC60']
```

Work through the cases:
- **8 t at 12 m:** this needs ≥ 8/0.85 = 9.41 t of rated capacity. MC50 is rated at 15 t at 12 m (the next chart
  point is 14 m), so the cheapest crane can do it.
- **12 t at 18 m:** this needs 14.1 t rated. MC50 has only 11 t at 18 m, so MC90 is chosen.
- **MC60 throughout:** never used, because its inspection expired.
- **40 m radius:** outside every chart, so the lift is refused.

### 8.2 Multi-project fleet deployment (MILP)

Variables:
- z_{e,p,t} ∈ {0,1}: unit e works on project p in period t;
- r_{k,p,t} ∈ ℤ⁺: rented units of category k;
- m_{e,p,t} ≥ z_{e,p,t} − z_{e,p,t−1}: a mobilisation, charged at the transport-and-setup cost from the unit's
  previous location.

Constraints:
- demand: Σ_e z + r ≥ units needed for every (category, project, period);
- each unit is in at most one place per period;
- maintenance windows force z = 0;
- units failing `check_assignment` (breakdown, expired inspection) are excluded *before* the model is built, and are
  listed in `excluded_for_safety`.

The objective is mobilisation plus rental plus idle cost.

```python
from quflow_construction.equipment import Demand, deploy
fleet = [Equipment("EX1", "excavator", 1, 1, location="yard"), Equipment("EX2", "excavator", 1, 1, location="yard"),
         Equipment("EX3", "excavator", 1, 1, location="yard", status="breakdown"), Equipment("RL1", "roller", 1, 1, location="yard")]
dem = ([Demand("excavator", "road", t, 1) for t in range(0, 4)] + [Demand("excavator", "water", t, 1) for t in range(2, 6)]
       + [Demand("excavator", "road", t, 1) for t in range(4, 6)] + [Demand("roller", "road", t, 1) for t in range(3, 6)])
mob = {("yard", "S_road"): 300, ("yard", "S_water"): 450, ("S_road", "S_water"): 200, ("S_water", "S_road"): 200}
dp = deploy(fleet, dem, 6, mob, {"road": "S_road", "water": "S_water"}, {"excavator": 900, "roller": 600},
            idle_cost=50, maintenance={"EX2": {1}}, on=D)
print(dp.summary())
print("mobilisations:", dp.solution["mobilisations"])
print("rentals:", dp.solution["rentals"])
print("utilisation:", {k: round(v, 2) for k, v in dp.solution["utilisation"].items()}, "| excluded:", dp.solution["excluded_for_safety"])
```

*Verified output (executed at build, 0.27s):*

```text
equipment_deployment: OPTIMAL | objective=1,300 | bound=1,300 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 | warnings=1
mobilisations: [{'equipment': 'EX1', 'to': 'road', 'period': 0}, {'equipment': 'EX2', 'to': 'water', 'period': 2}, {'equipment': 'RL1', 'to': 'road', 'period': 3}]
rentals: []
utilisation: {'EX1': 1.0, 'EX2': 0.67, 'RL1': 0.5} | excluded: {'EX3': ['EX3 status breakdown']}
```

Check the objective by hand:
- **Mobilisation:** EX1 depot→road (300), EX2 depot→water (450) and RL1 depot→road (300) total 1,050.
- **Idle cost:** EX2 is idle in periods 0–1, partly because of its maintenance window in period 1. RL1 is idle in
  periods 0–2. That is 5 unit-periods × 50 = 250.

The total is 1,300, which is the proven optimum. No rental is needed because EX3 is excluded for breakdown, but EX1
and EX2 cover all excavator demand. Moving EX1 directly from road to water would cost 200 instead of a 450 depot move,
and the model uses such transfers whenever they pay.

### 8.3 Rent or own

The equivalent annual cost of owning is the capital recovery P·CRF(i, n), minus salvage S·SFF(i, n), plus fixed costs:

  CRF = i(1+i)ⁿ / ((1+i)ⁿ − 1),   SFF = i / ((1+i)ⁿ − 1).

Renting costs the rental rate × the periods used. The **break-even utilisation** is the annual cost of owning divided
by the rental rate.

```python
from quflow_construction.equipment import rent_vs_own
for use in (60, 120, 180):
    rv = rent_vs_own(280_000, 8, 60_000, 18_000, 0.08, 650, 220, use)
    print(f"{use:>3} days/yr: own {rv['own_annual']:,.0f} vs rent {rv['rent_annual']:,.0f} -> {rv['cheaper']}"
          f" (break-even {rv['break_even_periods']:.0f} days)")
```

*Verified output (executed at build, 0.00s):*

```text
 60 days/yr: own 61,083 vs rent 39,000 -> rent (break-even 94 days)
120 days/yr: own 61,083 vs rent 78,000 -> own (break-even 94 days)
180 days/yr: own 61,083 vs rent 117,000 -> own (break-even 94 days)
```

### 8.4 Maintenance and reliability

- **Preventive service** falls due when accumulated operating hours reach the interval.
- **Reliability** from records:
  - MTBF = operating hours / failures;
  - MTTR = mean repair time;
  - inherent availability A = MTBF / (MTBF + MTTR).
- **Predictive maintenance.** An ML failure-risk score may inform *scheduling*. It never clears a machine to operate.
  Operation depends on inspection status only, and an unvalidated model's score is withheld entirely.

```python
from quflow_construction.equipment import MaintenancePlan, preventive_windows, reliability, predictive_indicator
print("service due in periods:", preventive_windows(MaintenancePlan("EX1", 250, 1, 180), [40, 50, 60, 60, 50, 60, 70, 40]))
print(reliability([310, 760, 1300], 1500, [6, 10, 8]))
print(predictive_indicator(0.82, model_validated=False, inspection_ok=True))
print(predictive_indicator(0.15, model_validated=True, inspection_ok=False))
```

*Verified output (executed at build, 0.00s):*

```text
service due in periods: [1, 6]
{'failures': 3, 'MTBF_h': 500.0, 'MTTR_h': 8.0, 'inherent_availability': 0.984251968503937, 'note': 'descriptive indicators from records; not a safety certification'}
{'risk_score': None, 'status': 'NOT_AVAILABLE (model not validated)', 'may_operate': True, 'rule': 'operation depends on inspection status only; an ML prediction is never proof of safety'}
{'risk_score': 0.15, 'status': 'VALIDATED_INDICATOR', 'may_operate': False, 'rule': 'operation depends on inspection status only; an ML prediction is never proof of safety'}
```

**Labs:** use case 8 (labs 351–400) builds conservative load-chart lookup, lift selection, the deployment MILP with
maintenance windows, EAC rent-or-own analysis and reliability indicators.

---

# Part 5 — Materials, procurement, inventory, site logistics and carbon (§8, §22)

## Chapter 9 — From bill of quantities to a procurement plan

### 9.1 Exploding the bill of quantities

A BoQ item is in contract units: m³ of RC slab, m² of blockwork, metres of DN300 pipe. Procurement needs *materials*.
The SDK explodes items through **explicit conversion factors**, which may be nested: an RC slab becomes C30 concrete
plus rebar, and the concrete becomes cement, sand, aggregate and water. It then applies a **waste allowance** per
material:

  q_material = Σ_items q_item × Π(conversion factors along the path) × (1 + waste_material).

The factors are illustrative defaults. On a real job they come from the mix design and the reinforcement schedule,
and are recorded as assumptions.

```python
from quflow_construction.materials import BoQItem, CONVERSIONS, WASTE, explode, time_phase, reforecast
print("rc_slab_m3 →", CONVERSIONS["rc_slab_m3"], "| concrete_C30_m3 →", CONVERSIONS["concrete_C30_m3"])
items = [BoQItem("rc_slab_m3", 120, "slab_L1"), BoQItem("rc_slab_m3", 120, "slab_L2", "front_loaded"),
         BoQItem("blockwork_m2", 800, "walls")]
req = explode(items)
for (act, mat), q in sorted(req.items()):
    print(f"  {act:<8} {mat:<13} {q:12.2f}")
print("check cement for slab_L1:", 120 * 350 * (1 + WASTE["cement_kg"]))
```

*Verified output (executed at build, 0.01s):*

```text
rc_slab_m3 → {'concrete_C30_m3': 1.0, 'rebar_t': 0.12} | concrete_C30_m3 → {'cement_kg': 350.0, 'sand_t': 0.75, 'aggregate_t': 1.1, 'water_m3': 0.175}
  slab_L1  aggregate_t         138.60
  slab_L1  cement_kg         43260.00
  slab_L1  rebar_t              14.98
  slab_L1  sand_t               94.50
  slab_L1  water_m3             21.00
  slab_L2  aggregate_t         138.60
  slab_L2  cement_kg         43260.00
  slab_L2  rebar_t              14.98
  slab_L2  sand_t               94.50
  slab_L2  water_m3             21.00
  walls    blocks_each       10500.00
  walls    mortar_m3            13.20
check cement for slab_L1: 43260.0
```

### 9.2 Time-phasing over the schedule

Each activity's requirement is spread over its scheduled window [start, finish): uniformly, or *front-loaded* (more
early, as with formwork or first lifts). This turns a BoQ into a **demand profile by period**, the input to
procurement.

```python
windows = {"slab_L1": (6, 8), "slab_L2": (10, 12), "walls": (12, 16)}
demand = time_phase(req, windows, {"slab_L2": "front_loaded"})
for (mat, t), q in sorted(demand.items()):
    if mat in ("cement_kg", "rebar_t"):
        print(f"  {mat:<10} period {t:>2}: {q:10.1f}")
print("progress reforecast:", reforecast(planned_total=57.6, installed_qty=60, consumed=16.1, remaining_qty=180))
```

*Verified output (executed at build, 0.00s):*

```text
  cement_kg  period  6:    21630.0
  cement_kg  period  7:    21630.0
  cement_kg  period 10:    34608.0
  cement_kg  period 11:     8652.0
  rebar_t    period  6:        7.5
  rebar_t    period  7:        7.5
  rebar_t    period 10:       12.0
  rebar_t    period 11:        3.0
progress reforecast: {'actual_rate': 0.26833333333333337, 'forecast_total': 64.4, 'variance_vs_plan': 6.800000000000004, 'evidence': 'estimated'}
```

The reforecast applies the *actual* consumption rate per installed unit to the remaining scope. At 0.268 t of rebar
per m³ against a planned 0.24, the 240 m³ job will need about 64.4 t, not 57.6 t (+6.8 t). That is a signal to investigate, either
waste or a design change, before it becomes a stock-out.

### 9.3 Reliable lead times

A supplier's lead time is uncertain: mean μ_L, standard deviation σ_L. For a required on-time probability p, the
**reliable lead time** is the p-quantile, under a normal approximation rounded up to whole periods:

  L_p = ⌈μ_L + z_p σ_L⌉.

A cheap supplier whose reliable lead time misses the need date is not cheap. It is unusable.

```python
from quflow_construction.materials import Supplier, compare_suppliers, plan_procurement, wagner_whitin
sups = [Supplier("CemA", {"cement_kg": 0.14}, 2, 0.5, capacity_per_period=30000, order_cost=200),
        Supplier("CemB", {"cement_kg": 0.12}, 4, 1.5, capacity_per_period=20000, order_cost=150, on_time_probability_required=0.9),
        Supplier("CemC", {"cement_kg": 0.11}, 6, 2.5, order_cost=100)]
for s in sups:
    print(f"  {s.id}: mean {s.lead_time_mean}, sd {s.lead_time_sd} -> reliable lead time {s.reliable_lead_time()}")
for row in compare_suppliers(sups, "cement_kg", need_in=6, qty=20000):
    print("  ", row)
```

*Verified output (executed at build, 0.00s):*

```text
  CemA: mean 2, sd 0.5 -> reliable lead time 3
  CemB: mean 4, sd 1.5 -> reliable lead time 6
  CemC: mean 6, sd 2.5 -> reliable lead time 10
   {'supplier': 'CemB', 'unit_price': 0.12, 'reliable_lead_time': 6, 'meets_date': True, 'capacity_ok': True, 'total_cost': 2550.0}
   {'supplier': 'CemA', 'unit_price': 0.14, 'reliable_lead_time': 3, 'meets_date': True, 'capacity_ok': True, 'total_cost': 3000.0000000000005}
   {'supplier': 'CemC', 'unit_price': 0.11, 'reliable_lead_time': 10, 'meets_date': False, 'capacity_ok': True, 'total_cost': 2300.0}
```

### 9.4 The procurement MILP

Variables:
- order quantities q_{s,m,t}, for supplier s, material m and order period t;
- binary order flags o_{s,t} with fixed ordering cost.

Arrival is at t + L_p(s). Constraints:
- cumulative arrivals cover cumulative demand by every period;
- supplier capacity per period;
- storage capacity, so stock never exceeds the space on site;
- q ≤ M·o.

The objective is price + ordering cost + holding cost. If no supplier's reliable lead time can meet a demand date,
the model returns INFEASIBLE with the reason, rather than quietly planning a late delivery.

```python
dem = {k: v for k, v in demand.items() if k[0] == "cement_kg"}
pp = plan_procurement(dem, sups, 16, holding_cost=0.001, storage_capacity={"cement_kg": 60000})
print(pp.summary())
for o in pp.solution:
    print(f"  order {o['supplier']} in period {o['order_period']:>2} -> arrives {o['arrival_period']:>2}: {o['quantity']:9.0f} kg @ {o['unit_price']}")
late = {("cement_kg", 2): 10000.0}
print(plan_procurement(late, sups, 6).proof if plan_procurement(late, sups, 6).proof else "")
```

*Verified output (executed at build, 0.27s):*

```text
procurement: OPTIMAL | objective=1.129e+04 | bound=1.129e+04 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
  order CemB in period  0 -> arrives  6:     20000 kg @ 0.12
  order CemC in period  0 -> arrives 10:     43260 kg @ 0.11
  order CemB in period  1 -> arrives  7:     20000 kg @ 0.12
  order CemA in period  3 -> arrives  6:      3260 kg @ 0.14
cement_kg: demand at period 2 cannot be met — no supplier's reliable lead time delivers in time
```

### 9.5 Exact lot sizing: Wagner–Whitin

For a single supplier with ordering cost K and holding cost h per unit per period, dynamic programming finds the
optimal order periods. F(t) is the minimum cost of covering periods 1..t:

  F(t) = min_{1≤j≤t} [ F(j−1) + K + h Σ_{k=j}^{t} (k − j) d_k ].

```python
ww = wagner_whitin([20, 50, 10, 50, 50, 10, 20, 40], order_cost=100, holding_cost=1)
print(ww.summary(), "| lots (period, quantity):", ww.solution)
```

*Verified output (executed at build, 0.00s):*

```text
lot_sizing: OPTIMAL | objective=480 | proof=Wagner–Whitin dynamic programming (exact for uncapacitated lot sizing) | lots (period, quantity): [{'order_period': 0, 'quantity': 80, 'covers': (0, 2)}, {'order_period': 3, 'quantity': 110, 'covers': (3, 5)}, {'order_period': 6, 'quantity': 60, 'covers': (6, 7)}]
```

**Labs:** use case 9 (labs 401–450) explodes BoQs by hand, time-phases demand, computes reliable lead times, builds
the procurement MILP, proves infeasible need dates and verifies Wagner–Whitin against enumeration.

---

## Chapter 10 — Inventory, site logistics, just-in-time and embodied carbon

### 10.1 EOQ, safety stock and the reorder point

The economic order quantity is EOQ = √(2DK/h). Safety stock covers variability in both demand (σ_d per day) and lead
time (σ_L days):

  SS = z_p √(L σ_d² + d̄² σ_L²),   reorder point ROP = d̄ L + SS.

```python
from quflow_construction.materials import eoq, safety_stock, simulate_policy
print({k: round(v, 1) for k, v in eoq(400_000, 250, 0.05).items()})
ss = safety_stock(daily_mean=2500, daily_sd=900, lead_mean=4, lead_sd=1, service=0.95)
print({k: round(v, 3) for k, v in ss.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'eoq': 63245.6, 'orders_per_year': 6.3, 'annual_cost': 3162.3}
{'z': 1.645, 'safety_stock': 5067.11, 'reorder_point': 15067.11, 'service_level': 0.95}
```

### 10.2 Simulating an (s, S) policy

The formulas assume normality and no storage or shelf-life limits. A Monte Carlo of the actual policy tests the plan
day by day:
- order up to S whenever stock falls below s;
- sample demand and lead times;
- cap stock at site storage;
- expire stock past its shelf life (FIFO).

The outputs are P(stockout), fill rate, peak stock and expired quantity.

```python
for s_, S_ in ((8000, 30000), (ss["reorder_point"], 30000), (ss["reorder_point"], 60000)):
    sim = simulate_policy(s_, S_, 2500, 900, (2, 6), 90, 45000, shelf_life_days=60, n=300, seed=4)
    print(f"s={s_:7.0f} S={S_:6.0f}: P(stockout) {sim['p_stockout']:.2f} fill {sim['fill_rate']:.3f} "
          f"peak {sim['peak_stock']:.0f} exceeds storage {sim['exceeds_storage']} expired {sim['expired_qty_mean']:.0f}")
```

*Verified output (executed at build, 0.83s):*

```text
s=   8000 S= 30000: P(stockout) 1.00 fill 0.922 peak 29741 exceeds storage False expired 0
s=  15067 S= 30000: P(stockout) 0.58 fill 0.995 peak 29915 exceeds storage False expired 0
s=  15067 S= 60000: P(stockout) 0.28 fill 0.998 peak 60000 exceeds storage True expired 0
```

Notice that even the formula-based reorder point (the second row) has a 58% chance of *at least one* stockout day in
90 days. A 95% service level is a per-replenishment-cycle probability. Over dozens of cycles, an occasional short day
becomes likely, and the simulation also uses a wider lead-time range (2–6 days) than the formula's 4 ± 1. Read
`fill_rate` (99.5% of demand met) alongside P(stockout).

The third policy shows the trap. Raising S to 60 t "solves" stock-outs on paper but the peak exceeds the 45 t silo.
Storage is a physical constraint, not a preference.

### 10.3 Batch-traceable inventory

Construction materials need traceability: which cement batch went into which pour.
- A batch without a mill or test certificate is received into **quarantine**. It is not available until a named
  person releases it.
- Reservations issue FIFO by receipt date and can never exceed free stock.
- `trace(work_package)` returns the batches and certificates behind any element.

```python
from quflow_construction.materials import Inventory
from quflow_construction.core.errors import ValidationError
inv = Inventory()
inv.receive("B-101", "rebar_t", 12.0, "MILL-7731", received=1)
inv.receive("B-102", "rebar_t", 10.0, None, received=2)          # certificate missing
print("available:", inv.available("rebar_t", 3))
try:
    inv.reserve("rebar_t", 15.0, "slab_L1", 3)
except ValidationError as e:
    print("refused:", e)
inv.release_quarantine("B-102", "MILL-7790", approver="QA engineer")
inv.reserve("rebar_t", 15.0, "slab_L1", 3)
print("trace slab_L1:", inv.trace("slab_L1"))
```

*Verified output (executed at build, 0.00s):*

```text
available: 12.0
refused: cannot reserve 15.0 rebar_t: only 12 free
trace slab_L1: [{'batch': 'B-101', 'qty': 12.0, 'certificate': 'MILL-7731'}, {'batch': 'B-102', 'qty': 3.0, 'certificate': 'MILL-7790'}]
```

### 10.4 Delivery slots at the gate

Trucks unloading at the same time compete for a few bays. Overfilling them is a **safety** problem: reversing
vehicles, blocked fire routes. The slot MILP:
- chooses a start slot per delivery within its window;
- ensures it finishes unloading before its need slot;
- keeps the trucks unloading in any slot ≤ bays;
- keeps heavy vehicles out of banned slots (school hours, road permits);
- minimises lateness behind the earliest slot.

```python
from quflow_construction.materials import DeliveryRequest, allocate_slots, jit_assessment
reqs = [DeliveryRequest("rebar", "rebar_t", 0, 6, 2, heavy=True, need_by_slot=8),
        DeliveryRequest("ready_mix_1", "concrete", 2, 3, 1, need_by_slot=4),
        DeliveryRequest("ready_mix_2", "concrete", 3, 4, 1, need_by_slot=5),
        DeliveryRequest("blocks", "blocks", 0, 8, 2),
        DeliveryRequest("formwork", "ply", 0, 2, 1, need_by_slot=3)]
sl = allocate_slots(reqs, 10, bays=1, heavy_banned_slots=[0, 1, 2])
print(sl.summary(), sl.solution)
print(allocate_slots(reqs[:3], 5, bays=1, heavy_banned_slots=[0, 1, 2, 3, 4, 5]).status.value, "when heavy vehicles are banned all morning")
```

*Verified output (executed at build, 0.03s):*

```text
delivery_slots: OPTIMAL | objective=8 | bound=8 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 {'rebar': 5, 'ready_mix_1': 3, 'ready_mix_2': 4, 'blocks': 1, 'formwork': 0}
INFEASIBLE when heavy vehicles are banned all morning
```

### 10.5 Should this material be delivered just-in-time?

JIT reduces site storage and double handling, but it moves risk onto the road and the supplier. The SDK applies
explicit rules, with thresholds as stated assumptions:
- lead-time variability: CV ≤ 0.30;
- road reliability: ≥ 90%;
- weather exposure: ≤ 20% of days;
- no single source for a critical-path material.

```python
print(jit_assessment(0.15, 0.97, 0.05, 1, critical=False, supplier_count=3))
print(jit_assessment(0.45, 0.80, 0.25, 0, critical=True, supplier_count=1))
```

*Verified output (executed at build, 0.00s):*

```text
{'jit_suitable': True, 'reasons': [], 'recommendation': 'just-in-time', 'assumptions': 'thresholds CV 0.30, road 90 %, weather 20 % — configure per project'}
{'jit_suitable': False, 'reasons': ['lead-time variability high (CV 0.45 > 0.30)', 'road access unreliable (80% < 90 %)', 'weather disruption likely (25% of days)', 'single source for a critical-path material'], 'recommendation': 'hold a buffer of ≥ 5 days', 'assumptions': 'thresholds CV 0.30, road 90 %, weather 20 % — configure per project'}
```

### 10.6 Embodied carbon with declared boundaries

Carbon accounting follows the EN 15978 life-cycle modules:
- A1–A3, product (cradle to gate);
- A4, transport to site;
- A5, construction;
- B1–B7, use stage (B6 operational energy);
- C1–C4, end of life;
- D, benefits beyond the boundary, which are **reported separately and never netted off**.

The rules:
- Each line is quantity × factor. The factor's unit must match the activity's unit, and the factor must cite a source
  with a year.
- Uncertainty combines as u = √Σ(uᵢ Eᵢ)².
- *Verified* emissions need MEASURED or ACTUAL activity data and a named verifier. They are totalled separately from
  estimates.
- An indicator is never a compliance claim.

```python
from quflow_construction.sustainability import Factor, FactorRegistry, Ledger, Activity as CActivity, optimise_sourcing, SupplyOption
from quflow_construction.core.evidence import Evidence
reg = FactorRegistry(2026)
reg.add(Factor("c30", "concrete C30/37", 300.0, "m3", "gwp_kgco2e", "A1-A3", "ICE v3.0 (illustrative)", 2019, uncertainty=0.15))
reg.add(Factor("rebar", "reinforcing steel", 1990.0, "t", "gwp_kgco2e", "A1-A3", "EPD (illustrative)", 2023, uncertainty=0.1))
reg.add(Factor("hgv", "HGV transport", 0.1, "t.km", "gwp_kgco2e", "A4", "DEFRA (illustrative)", 2024, uncertainty=0.1))
reg.add(Factor("diesel", "site diesel", 2.7, "l", "gwp_kgco2e", "A5", "DEFRA (illustrative)", 2024, uncertainty=0.05))
reg.add(Factor("steel_credit", "steel recycling", -1200.0, "t", "gwp_kgco2e", "D", "worldsteel (illustrative)", 2021))
L = Ledger("slab project", reg)
L.add(CActivity("slabs", "c30", 240, "m3"))
L.add(CActivity("rebar", "rebar", 28.8, "t"))
L.transport("deliveries", 600, 35, "hgv")
L.add(CActivity("plant", "diesel", 1800, "l", Evidence.MEASURED, verified_by="site auditor"))
L.add(CActivity("eol_credit", "steel_credit", 28.8, "t"))
t = L.totals()
print({k: (round(v) if isinstance(v, float) else v) for k, v in t["by_module"].items()})
print(f"estimated {t['estimated']:,.0f} | verified {t['verified']:,.0f} | total {t['total']:,.0f} ± {t['sd']:,.0f} kgCO2e")
print("module D (separate):", t["module_D_reported_separately"], "|", t["statement"][:90] + "…")
```

*Verified output (executed at build, 0.01s):*

```text
{'A1-A3': 129312, 'A4': 2100, 'A5': 4860}
estimated 131,412 | verified 4,860 | total 136,272 ± 12,231 kgCO2e
module D (separate): -34560.0 | Indicators are calculated for decision support. They do not demonstrate compliance with an…
```

### 10.7 Carbon-aware sourcing

Choosing suppliers by cost alone ignores distance and product carbon. The sourcing MILP:
- minimises cost + carbon price × (A1–A3 + A4 transport);
- alternatively caps total carbon (ε-constraint);
- respects supply limits.

Sweeping the carbon price shows the price at which the low-carbon, more distant supplier wins.

```python
opts = [SupplyOption("cement", "local_OPC", 120, 900, 20, 1.0), SupplyOption("cement", "blended_far", 126, 620, 380, 1.0),
        SupplyOption("aggregate", "quarry", 15, 5, 30, 1.0)]
need = {"cement": 100, "aggregate": 500}
for price in (0.0, 0.02, 0.05):
    r = optimise_sourcing(opts, need, carbon_price=price)
    print(f"carbon price {price}: {r.solution} carbon {r.diagnostics['carbon_kg']:,.0f} kg cost {r.diagnostics['cost']:,.0f}")
cap = optimise_sourcing(opts, need, carbon_cap=85000)
print("cap 85 t:", cap.status.value, cap.solution)
```

*Verified output (executed at build, 0.02s):*

```text
carbon price 0.0: {('cement', 'local_OPC'): 100.0, ('aggregate', 'quarry'): 500.0} carbon 94,200 kg cost 19,500
carbon price 0.02: {('cement', 'local_OPC'): 100.0, ('aggregate', 'quarry'): 500.0} carbon 94,200 kg cost 19,500
carbon price 0.05: {('cement', 'blended_far'): 100.0, ('aggregate', 'quarry'): 500.0} carbon 69,800 kg cost 20,100
cap 85 t: OPTIMAL {('cement', 'local_OPC'): 62.295081967213115, ('cement', 'blended_far'): 37.704918032786885, ('aggregate', 'quarry'): 500.0}
```

The carbon per unit is:
- local: 900 + 1 t × 20 km × 0.1 = 902 kg;
- blended: 620 + 1 t × 380 km × 0.1 = 658 kg.

The break-even carbon price is the extra cost divided by the carbon saved: (126 − 120)/(902 − 658) = 6/244 ≈ 0.0246
per kg, roughly 25 per tonne. Below it the local supplier wins on cost; above it the blended cement wins. The cap formulation says the same thing in tonnes instead of prices. With an 85 t cap, the model buys just enough
blended cement (37.7 units) to meet the cap at minimum cost.

**Labs:** use case 10 (labs 451–500) derives EOQ and safety stock, simulates (s,S) policies under storage limits,
traces batches, schedules gate slots, applies JIT rules and builds carbon ledgers.

---

# Part 6 — Structural and construction materials research (§9)

> **Scope.** These are research and decision-support workflows. The models are established empirical or textbook
> relationships with stated applicability ranges. They do not replace trial batches, laboratory testing, design codes
> or a structural engineer, and every output is labelled PREDICTED or ESTIMATED.

## Chapter 11 — Concrete science: proportioning, strength, maturity, durability and heat

### 11.1 Absolute-volume proportioning

One cubic metre of concrete is the sum of the absolute volumes of its constituents plus entrapped air:

  Σᵢ mᵢ / ρᵢ + air = 1 m³,

with mᵢ in kg/m³ and ρᵢ the particle densities: cement 3,150, fly ash 2,300, slag 2,900, water 1,000, sand 2,650,
coarse aggregate 2,700 kg/m³.

The **water/binder ratio** is w/b = water / Σ binders. The **effective binder** weights each supplementary
cementitious material (SCM) by its cementing efficiency, its k-value: B_eff = Σ kᵢ bᵢ. Here k = 1 for cement, 0.4 for
fly ash, 0.9 for slag and 2.0 for silica fume, all illustrative and family-specific.

Exposure classes set limits. Illustratively:
- XC4 allows w/b ≤ 0.50 and requires a binder content ≥ 300 kg/m³;
- XD3 allows w/b ≤ 0.45 and requires a binder content ≥ 320 kg/m³.

```python
from quflow_construction.material_research import Mix, DENSITY, K_VALUE, EXPOSURE
m = Mix({"cement": 300, "fly_ash": 80, "water": 170, "fine": 760, "coarse": 1060})
print(f"volume {m.volume():.4f} m3 | binder {m.binder()} | effective binder {m.effective_binder():.0f} | w/b {m.w_b():.3f}")
print("checks XC4:", m.check("XC4"), "| XD3:", m.check("XD3"))
print("carbon (illustrative factors):", round(m.carbon()), "kgCO2e/m3")
```

*Verified output (executed at build, 0.01s):*

```text
volume 0.9994 m3 | binder 380.0 | effective binder 332 | w/b 0.447
checks XC4: [] | XD3: []
carbon (illustrative factors): 282 kgCO2e/m3
```

The proportions close to within 0.1% of one cubic metre. The w/b of 0.447 passes XD3's limit of 0.45, and the 380 kg/m³
of binder passes the 320 minimum, so both check lists are empty. Change the water to 180 kg and re-run: the checks
then name exactly which rule fails and by how much. Note also that w/b counts fly ash fully, while the effective binder
discounts it to k = 0.4. That difference is why fly-ash mixes need a lower w/b for the same strength.

### 11.2 Strength models

| Model | Form | Notes |
|---|---|---|
| Abrams (1918) | f_c = A / B^(w/b) | linearised as ln f_c = ln A − (w/b) ln B |
| Bolomey | f_c = K (B_eff/w − 0.5) | **linear in binder/water**, so strength limits become linear constraints for the LP in Chapter 12 |
| Powers (gel–space ratio) | x = 0.68α / (0.32α + w/c), f_c = A x³ | α = degree of hydration |
| ACI 209 ageing | f(t) = f₂₈ · t / (a + b t) | moist-cured Type I: a = 4, b = 0.85 |

Powers' constant A ≈ 234 MPa is the *intrinsic* strength of cement gel. Real concretes are much weaker because of
aggregate interfaces, air and defects, so use Powers for relative comparisons (the effect of hydration α or w/c), not
absolute design strengths.

Fitting the first two by least squares on laboratory data recovers the parameters, and the fit reports its range.
Using a model outside its fitted w/b or b/w range is **extrapolation**, and the SDK flags it. A model fitted to one
family (OPC, OPC + fly ash, geopolymer, recycled-aggregate concrete) is refused for another.

```python
import numpy as np
from quflow_construction.material_research import (abrams, fit_abrams, bolomey, fit_bolomey, powers, strength_at_age,
                                                   FamilyModel)
rng = np.random.default_rng(2)
wb = np.linspace(0.35, 0.65, 10)
fc = np.array([abrams(x, 100, 8) for x in wb]) * rng.normal(1, 0.03, 10)
fa = fit_abrams(wb, fc)
print(f"Abrams fit: A {fa['A']:.1f}, B {fa['B']:.2f}, rmse {fa['rmse']:.2f} MPa, fitted w/b range {fa['range_wb']}")
B = rng.uniform(300, 450, 20); W = rng.uniform(150, 190, 20)
fb = fit_bolomey(B, W, 24 * (B / W - 0.5) + rng.normal(0, 2, 20))
print(f"Bolomey fit: K {fb['K']:.2f}, residual sd {fb['residual_sd']:.2f}, range b/w {tuple(round(x, 2) for x in fb['range_b_over_w'])}")
print("Powers at w/c 0.40, α 0.7 / 0.9:", round(powers(0.40, 0.7), 1), round(powers(0.40, 0.9), 1), "MPa")
print("age gain of a 40 MPa concrete:", {t: round(strength_at_age(40, t), 1) for t in (3, 7, 14, 28, 56)})
fm = FamilyModel("OPC+FA", "bolomey", {"K": fb["K"], "residual_sd": fb["residual_sd"]},
                 {"b_over_w": fb["range_b_over_w"]}, 20)
print(fm.predict(Mix({"cement": 420, "fly_ash": 60, "water": 150}), "OPC+FA"))
```

*Verified output (executed at build, 0.00s):*

```text
Abrams fit: A 97.0, B 7.54, rmse 1.21 MPa, fitted w/b range (0.35, 0.65)
Bolomey fit: K 24.05, residual sd 2.23, range b/w (1.74, 2.68)
Powers at w/c 0.40, α 0.7 / 0.9: 103.9 164.7 MPa
age gain of a 40 MPa concrete: {3: 18.3, 7: 28.1, 14: 35.2, 28: 40.3, 56: 43.4}
{'fc_mpa': 59.17354022817124, 'sd': 2.2338443102775423, 'evidence': 'predicted', 'warnings': ['b/w 2.96 outside fitted range [1.74, 2.68] — extrapolation'], 'validation': 'unvalidated'}
```

### 11.3 Maturity: strength from temperature history

Hydration speeds up with temperature. Two standard indices (ASTM C1074) are:
- **Nurse–Saul** maturity: M = Σ (T − T₀) Δt, with datum T₀ ≈ −10 °C.
- **Arrhenius equivalent age**: t_e = Σ exp(−E_a/R · (1/T − 1/T_r)) Δt, with E_a ≈ 40 kJ/mol and T_r = 20 °C.

A strength–maturity curve S = a + b ln M, calibrated on cylinders cured with loggers, then estimates in-place
strength. This is what decides when to strip formwork or stress tendons. The result is ESTIMATED, so confirm it with
field-cured cylinders or another accepted method.

```python
from quflow_construction.material_research import maturity, equivalent_age, fit_strength_maturity
cold, warm = [8] * 72, [25] * 72                        # 3 days of hourly temperatures (°C)
print("Nurse–Saul (°C·h): cold", maturity(cold, 1), "warm", maturity(warm, 1))
print("equivalent age at 20 °C (h): cold", round(equivalent_age(cold, 1), 1), "warm", round(equivalent_age(warm, 1), 1))
cal = fit_strength_maturity([500, 1000, 2000, 4000, 8000], [6.1, 11.8, 17.5, 23.6, 29.0])
print(f"calibration S = {cal['a']:.2f} + {cal['b']:.2f} ln M | cold slab after 3 days ≈ {cal['predict'](maturity(cold, 1)):.1f} MPa,"
      f" warm ≈ {cal['predict'](maturity(warm, 1)):.1f} MPa")
```

*Verified output (executed at build, 0.00s):*

```text
Nurse–Saul (°C·h): cold 1296.0 warm 2520.0
equivalent age at 20 °C (h): cold 35.7 warm 94.8
calibration S = -45.56 + 8.31 ln M | cold slab after 3 days ≈ 14.0 MPa, warm ≈ 19.5 MPa
```

### 11.4 Durability: chlorides and carbonation

**Chloride ingress** follows Fick's second law, ∂C/∂t = D ∂²C/∂x². With constant surface content C_s, the
error-function solution is

  C(x, t) = C_i + (C_s − C_i) [1 − erf( x / (2√(D(t)·t)) )],

and the diffusion coefficient falls with age: D(t) = D₂₈ (28 d / t)^m. The ageing exponent m ≈ 0.2–0.6 is higher for
fly ash and slag.

**Corrosion initiation** is the time at which C at the reinforcement depth (the cover) reaches the critical content
C_crit. It is found by bisection, because C(cover, t) increases monotonically in t.

**Carbonation** depth is x = K √t.

```python
from quflow_construction.material_research import chloride_profile, corrosion_initiation, carbonation_depth
print("profile after 25 y (% binder):", {x: round(chloride_profile(x, 25, 0.6, 8e-12), 3) for x in (0, 10, 25, 40, 60)})
for cover, m_ in ((40, 0.4), (50, 0.4), (50, 0.6)):
    r = corrosion_initiation(cover, 0.6, 0.05, 8e-12, m_)
    print(f"cover {cover} mm, m {m_}: initiation {r['years'] if isinstance(r['years'], str) else round(r['years'], 1)} years")
print("carbonation K=4 mm/√y after 50 y:", carbonation_depth(4, 50), "mm")
```

*Verified output (executed at build, 0.00s):*

```text
profile after 25 y (% binder): {0: 0.6, 10: 0.466, 25: 0.287, 40: 0.154, 60: 0.054}
cover 40 mm, m 0.4: initiation 6.1 years
cover 50 mm, m 0.4: initiation 12.8 years
cover 50 mm, m 0.6: initiation 165.1 years
carbonation K=4 mm/√y after 50 y: 28.284271247461902 mm
```

Increasing the cover from 40 to 50 mm, and using a binder with stronger ageing (m 0.4 → 0.6), both lengthen the time
to initiation. The second effect is the bigger one here. This is the quantitative argument for blended cements in
marine (XS) exposure.

### 11.5 Early-age heat

The adiabatic temperature rise is ΔT = (cement content × heat of hydration Q) / (ρ c). Mass pours (rafts, pile caps)
with large ΔT risk thermal cracking from the core-to-surface differential. Replacing cement with slag or fly ash cuts
the rise roughly in proportion.

```python
from quflow_construction.material_research import adiabatic_rise
for c in (420, 300, 210):
    print(f"cement {c} kg/m3: adiabatic rise ≈ {adiabatic_rise(c):.1f} °C")
```

*Verified output (executed at build, 0.00s):*

```text
cement 420 kg/m3: adiabatic rise ≈ 70.0 °C
cement 300 kg/m3: adiabatic rise ≈ 50.0 °C
cement 210 kg/m3: adiabatic rise ≈ 35.0 °C
```

**Labs:** use case 11 (labs 501–550) computes absolute volumes, fits Abrams and Bolomey models, calibrates maturity,
solves the chloride equation and estimates heat rise.

---

## Chapter 12 — Mix optimisation, design of experiments, Bayesian optimisation and materials ML

### 12.1 The mix LP

Bolomey makes the strength requirement *linear*. Mixes are specified by characteristic strength f_ck. The target mean
must be f_req = f_ck + k σ, with k = 1.645 for a 5% defective rate. Since f = K(B_eff/w − 0.5) ≥ f_req, we get

  K Σ kᵢ bᵢ − (f_req + 0.5 K) w ≥ 0,

which is linear in the masses. All the other rules are linear too:
- absolute volume = 1 − air;
- w/b ≤ limit, written as w − limit·Σb ≤ 0;
- binder ≥ minimum;
- SCM fraction caps, written as b_scm − frac·Σb ≤ 0;
- the fine/total aggregate fraction lies within a band.

The objective is cost or carbon. The result is a **candidate** with a validation test plan. It is never an approved
mix.

```python
from quflow_construction.material_research import MixProblem, optimise_mix, cost_carbon_front, validation_plan
prices = {"cement": 0.16, "slag": 0.18, "fly_ash": 0.06, "water": 0.002, "fine": 0.02, "coarse": 0.025}
P = MixProblem(["cement", "slag", "water", "fine", "coarse"], prices, K_bolomey=24.0, target_mpa=35, sd_mpa=4.0,
               exposure="XD3", max_replacement={"slag": 0.5}, bounds={"water": (150, 185)})
print("required mean strength:", P.required_mean, "MPa")
for obj in ("cost", "carbon"):
    r = optimise_mix(P, obj)
    d = r.diagnostics
    print(f"min {obj:<6}: {r.status.value} {{{', '.join(f'{k}: {v:.0f}' for k, v in r.solution.masses.items())}}}")
    print(f"            cost {d['cost']:.2f}/m3, carbon {d['carbon']:.0f} kg/m3, w/b {d['w_b']:.3f}, "
          f"predicted mean {d['predicted_mean_mpa']:.1f} MPa, checks {d['checks']}")
front = cost_carbon_front(P, 5)
print("ε-front (carbon cap → min cost):", [(round(x["epsilon"]), round(x["primary"], 2)) for x in front if x["primary"]])
print("validation plan:", [(t["test"].split(" (")[0], t["age_days"]) for t in validation_plan(r.solution)])
bad = optimise_mix(MixProblem(["cement", "slag", "water", "fine", "coarse"], prices, 24.0, 120, 4.0, exposure="XD3",
                              max_replacement={"slag": 0.3}, bounds={"water": (150, 185), "cement": (0, 450)}), "cost")
print("C120, cement ≤ 450, slag ≤ 30 %:", bad.status.value, "—", bad.proof)
loose = optimise_mix(MixProblem(["cement", "slag", "water", "fine", "coarse"], prices, 24.0, 120, 4.0, exposure="XD3",
                                bounds={"water": (150, 185), "cement": (0, 550)}), "cost")
print("C120 with unlimited slag:", loose.status.value, {k: round(v) for k, v in loose.solution.masses.items()})
fam = FamilyModel("OPC+slag", "bolomey", {"K": 24.0, "residual_sd": 4.0}, {"b_over_w": (1.7, 2.8)}, 30)
print("  family-model check:", fam.predict(loose.solution, "OPC+slag")["warnings"])
```

*Verified output (executed at build, 0.04s):*

```text
required mean strength: 41.58 MPa
min cost  : OPTIMAL {cement: 335, slag: 0, water: 150, fine: 872, coarse: 1066}
            cost 97.96/m3, carbon 313 kg/m3, w/b 0.448, predicted mean 41.6 MPa, checks []
min carbon: OPTIMAL {cement: 176, slag: 176, water: 150, fine: 859, coarse: 1050}
            cost 103.67/m3, carbon 183 kg/m3, w/b 0.426, predicted mean 41.6 MPa, checks []
ε-front (carbon cap → min cost): [(183, 103.67), (215, 102.24), (248, 100.81), (281, 99.39), (313, 97.96)]
validation plan: [('compressive strength', 7), ('compressive strength', 28), ('compressive strength', 56), ('slump / flow', 0), ('chloride migration', 28)]
C120, cement ≤ 450, slag ≤ 30 %: INFEASIBLE — HiGHS proved the constraint system infeasible (primal infeasibility certificate)
C120 with unlimited slag: OPTIMAL {'cement': 550, 'slag': 351, 'water': 150, 'fine': 644, 'coarse': 787}
  family-model check: ['b/w 5.77 outside fitted range [1.70, 2.80] — extrapolation']
```

The two optima differ because slag here is dearer than cement but has a fraction of the carbon. Each 33 kg/m³ of
carbon saved along the front costs about 1.43 per m³, which works out to roughly 43 per tonne of CO₂e avoided. That
is a number a client can compare with a carbon price. Choosing a point on the front is a project decision.

Both mixes sit exactly at the required mean strength of 41.6 MPa: the strength constraint binds, as an LP optimum
should.

The last two lines carry an important lesson:
- With realistic limits (cement ≤ 450 kg/m³, slag ≤ 30%), a C120 is **provably impossible** with this model.
- Remove the slag cap and the LP happily returns a "C120" recipe with about 900 kg/m³ of binder. Bolomey is linear
  and simply extrapolates. The family-model check catches it: b/w ≈ 5.8 is far outside the fitted range of 1.7–2.8.

An optimiser is only as valid as its model's applicability range. That is why the SDK attaches range checks to every
fitted model.

### 12.2 Design of experiments

You can fit a model only to data you have. DOE chooses *which* batches to cast:

| Design | Runs | Use |
|---|---|---|
| full factorial | ∏ levels | small factor sets |
| 2^(k−p) fractional factorial | 2^(k−p), generators define aliasing | screening many factors |
| central composite (CCD) | 2^k + 2k axial at α = (2^k)^¼ (rotatable) + centre points | fitting quadratic surfaces |
| Box–Behnken | edge midpoints + centres; no extreme corners | quadratic surfaces avoiding extreme mixes |
| simplex lattice {q, m} | proportions in steps of 1/m summing to 1 | **mixture** experiments (blend fractions) |

A quadratic response surface y = β₀ + Σβᵢxᵢ + Σβᵢⱼxᵢxⱼ is fitted by least squares. Its stationary point is
x* = −½B⁻¹b. The eigenvalues of B classify it: all negative gives a maximum, all positive a minimum, mixed signs a
saddle.

```python
from quflow_construction.material_research import (full_factorial, fractional_factorial, central_composite, box_behnken,
                                                   simplex_lattice, fit_quadratic)
print("full factorial w/b × FA%:", len(full_factorial({"wb": [0.4, 0.45, 0.5], "fa": [0, 15, 30]})), "runs")
X = fractional_factorial(4, {3: (0, 1, 2)})
print("2^(4-1) with D = ABC:", X.shape, "orthogonal:", bool(np.allclose(X.T @ X, 8 * np.eye(4))))
print("CCD k=2:", central_composite(2).shape, "| Box–Behnken k=3:", box_behnken(3).shape, "| simplex {3,2}:", simplex_lattice(3, 2).tolist())
Xc = central_composite(2)
true = lambda a, b: 52 - 6 * (a - 0.2) ** 2 - 4 * (b + 0.3) ** 2 + 1.5 * a * b
y = [true(a, b) + rng.normal(0, 0.3) for a, b in Xc]
q = fit_quadratic(Xc, y)
print(f"RSM R² {q['r2']:.3f}, stationary point {np.round(q['stationary_point'], 3)} ({q['stationary_kind']})")
```

*Verified output (executed at build, 0.00s):*

```text
full factorial w/b × FA%: 9 runs
2^(4-1) with D = ABC: (8, 4) orthogonal: True
CCD k=2: (12, 2) | Box–Behnken k=3: (15, 3) | simplex {3,2}: [[0.0, 0.0, 1.0], [0.0, 0.5, 0.5], [0.0, 1.0, 0.0], [0.5, 0.0, 0.5], [0.5, 0.5, 0.0], [1.0, 0.0, 0.0]]
RSM R² 0.999, stationary point [ 0.151 -0.258] (maximum)
```

### 12.3 Bayesian optimisation: fewer batches to a target

When every experiment is a 28-day test, sample efficiency matters. Bayesian optimisation works as follows:
1. Fit a **Gaussian process** to all results so far: an RBF kernel k(x, x′) = σ² exp(−‖x − x′‖²/(2ℓ²)), with the
   length scale ℓ chosen by maximum marginal likelihood.
2. Run the next batch where **expected improvement** is largest:

   EI(x) = (μ − f* − ξ) Φ(z) + σ φ(z),   z = (μ − f* − ξ)/σ.

EI balances exploiting high predicted means against exploring high uncertainty. Below, the "experiment" is a
simulator, so its outputs are SIMULATED; with real batches they would be MEASURED.

```python
from quflow_construction.material_research import bayes_opt
def trial(x):           # stand-in for a lab test: strength-to-cost response with an interior optimum
    wb, scm = x
    return -(wb - 0.42) ** 2 * 400 - (scm - 0.35) ** 2 * 60 + 50
bo = bayes_opt(trial, [(0.30, 0.60), (0.0, 0.6)], n_init=5, n_iter=12, seed=3)
print("best after", bo["n_experiments"], "experiments:", np.round(bo["x_best"], 3), "value", round(bo["y_best"], 3))
print("best-so-far by iteration:", [round(float(v), 2) for v in bo["history"]])
grid = [trial((a, b)) for a in np.linspace(0.3, 0.6, 31) for b in np.linspace(0, 0.6, 31)]
print("a 31×31 grid would need", len(grid), "tests to reach", round(max(grid), 3))
```

*Verified output (executed at build, 0.06s):*

```text
best after 17 experiments: [0.421 0.335] value 49.986
best-so-far by iteration: [46.46, 46.46, 47.97, 48.56, 49.5, 49.51, 49.97, 49.97, 49.97, 49.97, 49.99, 49.99]
a 31×31 grid would need 961 tests to reach 49.994
```

### 12.4 Sensitivity and uncertainty propagation

**Sobol indices** decompose output variance:
- the first-order index Sᵢ = Var(E[Y|Xᵢ]) / Var(Y) is the share from Xᵢ alone;
- the total index S_Ti also includes all of Xᵢ's interactions.

They are estimated with the Saltelli (first-order) and Jansen (total) estimators from N(k + 2) model runs. A large gap
between S_Ti and Sᵢ means interactions matter.

**Propagation** samples the input distributions through a model and reports percentiles, for example corrosion
initiation under uncertain cover, D₂₈ and C_s.

```python
from quflow_construction.material_research import sobol, propagate
f = lambda Z: np.array([corrosion_initiation(c, cs, 0.05, d * 1e-12)["years"] if not isinstance(
    corrosion_initiation(c, cs, 0.05, d * 1e-12)["years"], str) else 200.0 for c, cs, d in Z])
S = sobol(f, [(35, 60), (0.3, 0.9), (4, 12)], n=512, seed=1)
print("Sobol S1 (cover, Cs, D28):", np.round(S["S1"], 2), "| ST:", np.round(S["ST"], 2))
pr = propagate(lambda p: corrosion_initiation(p["cover"], 0.6, 0.05, p["D"] * 1e-12)["years"],
               {"cover": lambda g: g.normal(50, 5), "D": lambda g: g.lognormal(np.log(8), 0.25)}, n=400, seed=2)
print({k: round(v, 1) for k, v in pr.items()})
```

*Verified output (executed at build, 1.04s):*

```text
Sobol S1 (cover, Cs, D28): [0.32 0.14 0.49] | ST: [0.47 0.22 0.52]
{'mean': 15.0, 'sd': 8.3, 'P5': 5.5, 'P50': 13.4, 'P95': 29.4}
```

### 12.5 Materials data and machine learning done honestly

Four rules apply.

1. **Original results are immutable.** A `TestResult` is a frozen record (standard, specimen, lab, batch, date). A
   correction is a new record that `supersedes` the old one.
2. **Replicate consistency.** Group by batch, property and date, and flag groups whose coefficient of variation
   exceeds the limit. Never silently average inconsistent cubes.
3. **Group-aware validation.** Specimens from one batch are near-duplicates. A random split leaks them across train
   and test and makes the error look far too good. Hold out *whole batches, laboratories or campaigns*.
4. **Applicability domain.** The Mahalanobis distance d² = (x − μ)ᵀ Σ⁻¹ (x − μ) to the training data flags
   out-of-distribution inputs, whose predictions must not be trusted.

```python
from quflow_construction.material_research import (TestResult, replicate_check, group_kfold, cv_rmse, ridge_fit_predict,
                                                   knn_fit_predict, applicability)
res = [TestResult(f"t{i}", "C35", "fc", v, "MPa", "EN 12390-3", f"cube{i}", "d28", "lab1", b)
       for i, (b, v) in enumerate([("B1", 41.0), ("B1", 42.2), ("B1", 40.6), ("B2", 44.0), ("B2", 31.5), ("B2", 47.9)])]
print([(g["group"][0], round(g["cv"], 3), g["flag"]) for g in replicate_check(res)])
# 40 batches × 4 specimens: batch effect + mix effect
nb = 40
batch_eff = rng.normal(0, 3, nb)
Xm = rng.uniform([0.35, 0], [0.6, 0.4], (nb, 2))
X = np.repeat(Xm, 4, axis=0)
groups = [f"b{i}" for i in range(nb) for _ in range(4)]
yv = 80 - 70 * X[:, 0] + 8 * X[:, 1] + np.repeat(batch_eff, 4) + rng.normal(0, 0.8, len(X))
naive = [np.arange(len(X))[i::5] for i in range(5)]                    # random-like split, batches leak
print("kNN CV rmse — leaky split:", round(cv_rmse(knn_fit_predict(1), X, yv, naive), 2),
      "| group split:", round(cv_rmse(knn_fit_predict(1), X, yv, group_kfold(groups, 5)), 2))
print("ridge, group split:", round(cv_rmse(ridge_fit_predict(), X, yv, group_kfold(groups, 5)), 2))
ad = applicability(Xm, np.array([[0.45, 0.2], [0.30, 0.9]]))
print("out of distribution:", ad["out_of_distribution"], "(threshold d² =", round(ad["threshold"], 2), ")")
```

*Verified output (executed at build, 0.01s):*

```text
[('B1', 0.02, False), ('B2', 0.208, True)]
kNN CV rmse — leaky split: 1.21 | group split: 3.89
ridge, group split: 3.16
out of distribution: [False, True] (threshold d² = 6.34 )
```

The leaky split makes 1-nearest-neighbour look excellent, because the nearest neighbour of a test cube is its own
batch-mate. The group split reveals the true error, which is dominated by the batch effect. That is the honest number
to report.

**Labs:** use case 12 (labs 551–600) formulates the mix LP, sweeps cost–carbon fronts, builds DOE designs, fits
response surfaces, runs Bayesian optimisation, computes Sobol indices and validates ML with group splits.

---

# Part 7 — Site intelligence: layout, BIM/4D, progress and the digital twin (§10)

## Chapter 13 — Planning the site and keeping track of what is really built

### 13.1 The site layout problem

A construction site must hold the following, plus their access routes:
- offices and welfare;
- the fuel store and gas cylinders;
- welding bays;
- rebar and formwork yards;
- laydown areas;
- batching.

Two forces pull in opposite directions:
- **Efficiency.** Material handling is proportional to flow × distance. Rebar should be near the crane, and the
  office near the gate.
- **Safety.** Incompatible facilities need minimum separations: fuel away from hot works, explosives far from
  occupied buildings. Excavations, overhead lines and crane-collapse zones exclude whole areas.

**The model.**
- **Placement:** discrete candidate slots s with centre coordinates and area. Facility f goes in slot s when
  x_{f,s} = 1.
- **Each facility placed once:** Σ_s x_{f,s} = 1 for every facility.
- **One facility per slot:** Σ_f x_{f,s} ≤ 1, and area_s ≥ area_f (pairs that fail the area check are not
  generated).
- **Exclusion zones and crane reach** remove slots before the model is built.
- **Hard separation:** for every incompatible pair (f, g) with minimum distance d, and every slot pair (s, t) closer
  than d,

    x_{f,s} + x_{g,t} ≤ 1   (kind "safety").

- **Objective:** minimise Σ_{f,s} x_{f,s} (setup_s + Σ_p flow_{f,p} · dist(s, p)) over fixed points p: the gate,
  work fronts and the crane.

Because separations are *pairwise hard constraints*, the optimiser cannot trade a safety distance for a shorter haul.
If no layout is safe, it returns INFEASIBLE with an IIS that names the conflicting rules.

```python
import itertools, math
from quflow_construction.site import Facility, Slot, SEPARATION, optimise_layout, check_layout, haul_cost
print("separations (m):", SEPARATION)
pts = {"gate": (0, 0), "core": (60, 40), "crane": (55, 35)}
slots = [Slot(f"S{i}", xy, 600, excluded=(xy == (50, 20)), reason="open excavation" if xy == (50, 20) else "")
         for i, xy in enumerate([(10, 10), (10, 50), (30, 15), (35, 60), (50, 20), (70, 10), (80, 55), (25, 35)])]
fac = [Facility("fuel", 80, {"gate": 3}, hazard={"fuel"}),
       Facility("welding", 120, {"core": 8}, hazard={"hot_works"}),
       Facility("office", 200, {"gate": 25, "core": 10}, hazard={"office"}),
       Facility("rebar_yard", 400, {"core": 30, "gate": 5}, crane_reach=("crane", 40)),
       Facility("laydown", 500, {"core": 20, "gate": 8}, crane_reach=("crane", 45))]
lay = optimise_layout(fac, slots, pts)
print(lay.summary())
print("placement:", lay.solution, "| separation constraints generated:", lay.diagnostics["separation_constraints"])
print("independent check:", check_layout(lay.solution, fac, slots), "| movement:", round(haul_cost(lay.solution, fac, slots, pts)))
```

*Verified output (executed at build, 0.04s):*

```text
separations (m): {('fuel', 'hot_works'): 15.0, ('fuel', 'office'): 10.0, ('explosive', 'office'): 50.0, ('explosive', 'hot_works'): 50.0, ('gas_cylinders', 'hot_works'): 10.0}
site_layout: OPTIMAL | objective=3,577 | bound=3,577 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00
placement: {'fuel': 'S2', 'welding': 'S5', 'office': 'S0', 'rebar_yard': 'S6', 'laydown': 'S7'} | separation constraints generated: 0
independent check: [] | movement: 3577
```

With the default 15 m fuel–hot-works separation, every admissible slot pair on this site is already far enough
apart, so no separation constraint needs generating (0). The rule is still enforced, and `check_layout` confirms it.
The stricter case below generates hundreds of them.

### 13.2 Verify by enumeration, then break it on purpose

For a small instance we can enumerate every assignment of facilities to admissible slots. The MILP must equal the
best *safe* enumeration.

```python
S = {s.id: s for s in slots}
best = math.inf
for perm in itertools.permutations([s for s in slots if not s.excluded], len(fac)):
    place = {f.id: s.id for f, s in zip(fac, perm)}
    if any(math.hypot(S[place[f.id]].xy[0] - pts[f.crane_reach[0]][0], S[place[f.id]].xy[1] - pts[f.crane_reach[0]][1]) > f.crane_reach[1]
           for f in fac if f.crane_reach) or check_layout(place, fac, slots):
        continue
    best = min(best, haul_cost(place, fac, slots, pts))
print("enumeration best:", round(best, 3), "| MILP:", round(lay.objective, 3))
strict = optimise_layout(fac, slots, pts, separation={("fuel", "hot_works"): 120.0, ("fuel", "office"): 10.0})
print("fuel–hot works ≥ 120 m:", strict.status.value)
iis = strict.diagnostics["iis"]["iis"]
print("IIS size:", len(iis), "| safety rules in it:", len([c for c in iis if c["kind"] == "safety"]),
      "e.g.", [c["description"] for c in iis if c["kind"] == "safety"][:2])
```

*Verified output (executed at build, 0.29s):*

```text
enumeration best: 3576.866 | MILP: 3576.866
fuel–hot works ≥ 120 m: INFEASIBLE
IIS size: 51 | safety rules in it: 42 e.g. ['fuel–welding ≥ 120.0 m', 'fuel–welding ≥ 120.0 m']
```

No pair of admissible slots on this site is 120 m apart, so the stricter separation cannot be met. The answer is
INFEASIBLE, not "the least unsafe layout". The recovery path is a design decision for a person: a different fuel
supply arrangement, removing hot works from site (prefabrication), or a larger footprint.

### 13.3 BIM and 4D: linking the model to the schedule

A 4D model links each BIM element (IFC GlobalId) to the activity that builds it. The links go stale constantly:
models are re-issued and schedules re-baselined. `validate_4d` reports every inconsistency:
- links to activities that do not exist;
- links to GUIDs that are not in the current model (`invalid_element_reference`);
- elements that no activity builds;
- activities that build nothing;
- quantity mismatches between the schedule's quantity and the sum of linked element quantities, beyond a tolerance.

`element_state` shows the planned state of each element on any date (not started, in progress or complete). That is
the "planned" side of planned-versus-actual.

```python
from quflow_construction.site import BIMElement, validate_4d, element_state
els = [BIMElement(f"2O2Fr$t4X7Zf8NOew3FL{i:02d}", cls, st, q, "m3") for i, (cls, st, q) in
       enumerate([("IfcFooting", "L0", 18.0), ("IfcColumn", "L1", 2.4), ("IfcColumn", "L1", 2.4), ("IfcSlab", "L1", 36.0),
                  ("IfcWall", "L2", 9.5)])]
g = [e.guid for e in els]
links = {"FOUND": [g[0]], "COLS_L1": [g[1], g[2]], "SLAB_L1": [g[3], "2O2Fr$t4X7Zf8NOew3FL99"], "ROOF": []}
v = validate_4d(els, links, {"FOUND", "COLS_L1", "SLAB_L1", "ROOF", "MEP"}, {"SLAB_L1": 40.0, "COLS_L1": 4.8})
for k, val in v.items():
    print(f"  {k:<28} {val}")
sched = {"FOUND": (0, 5), "COLS_L1": (5, 8), "SLAB_L1": (8, 14)}
print("planned states on day 9:", element_state(els, links, sched, 9))
```

*Verified output (executed at build, 0.00s):*

```text
  unknown_activity             []
  invalid_element_reference    [('SLAB_L1', '2O2Fr$t4X7Zf8NOew3FL99')]
  elements_without_activity    ['2O2Fr$t4X7Zf8NOew3FL04']
  activities_without_elements  ['MEP', 'ROOF']
  quantity_mismatch            [('SLAB_L1', 40.0, 36.0)]
planned states on day 9: {'2O2Fr$t4X7Zf8NOew3FL00': 'complete', '2O2Fr$t4X7Zf8NOew3FL01': 'complete', '2O2Fr$t4X7Zf8NOew3FL02': 'complete', '2O2Fr$t4X7Zf8NOew3FL03': 'in_progress', '2O2Fr$t4X7Zf8NOew3FL04': 'unscheduled'}
```

### 13.4 Progress from people, drones and cameras

Progress can arrive manually, from a survey, or from computer vision (drone photogrammetry, fixed cameras, LiDAR).
The rules:
- CV estimates are **ESTIMATED**. The SDK refuses to record them as MEASURED.
- They enter as `pending_review`. Until a person accepts them, possibly correcting the percentage, they never reach
  earned value.
- An accepted review becomes MEASURED, because a competent person verified it against the evidence presented.
- A rejected estimate stays in the record, but out of the progress figures.

```python
from quflow_construction.site import Observation, ingest, review, progress_for_ev
from quflow_construction.core.evidence import Evidence
from quflow_construction.core.errors import ValidationError
obs = [ingest(Observation("SLAB_L1", 35, 10, "manual", Evidence.MEASURED)),
       ingest(Observation("SLAB_L1", 52, 11, "drone_cv", Evidence.ESTIMATED, confidence=0.71)),
       ingest(Observation("COLS_L1", 100, 11, "camera_cv", Evidence.ESTIMATED, confidence=0.93))]
try:
    ingest(Observation("SLAB_L1", 60, 12, "drone_cv", Evidence.MEASURED))
except ValidationError as e:
    print("refused:", e)
print("statuses:", [(o.activity, o.source, o.status) for o in obs])
print("progress used for EV before review:", progress_for_ev(obs))
review(obs[1], "site engineer", accept=True, corrected=48)
review(obs[2], "site engineer", accept=False)
print("after review:", progress_for_ev(obs), "| drone record now", obs[1].evidence.value, "by", obs[1].reviewer)
```

*Verified output (executed at build, 0.00s):*

```text
refused: a computer-vision estimate cannot be recorded as measured
statuses: [('SLAB_L1', 'manual', 'accepted'), ('SLAB_L1', 'drone_cv', 'pending_review'), ('COLS_L1', 'camera_cv', 'pending_review')]
progress used for EV before review: {'SLAB_L1': 35}
after review: {'SLAB_L1': 48} | drone record now measured by site engineer
```

### 13.5 A time-aware digital twin

A 3D model is not a digital twin. A twin here is an **append-only event store** of element states, where each event
carries a time, source, evidence kind and confidence. Nothing is overwritten.

| Operation | What it does |
|---|---|
| `as_of(t)` | reconstructs what was known at time t. The latest event wins; ties go to the stronger evidence (ACTUAL > MEASURED > … > PREDICTED), then higher confidence |
| `history(element, attribute)` | every value ever recorded |
| `conflicts()` | events from different sources that disagree within a time window, e.g. the foreman says "poured" and the camera says "formed" |
| `stale(now, max_age)` | values older than the allowed age for their source, e.g. IoT readings older than an hour. They stay visible but are flagged |

```python
from quflow_construction.site import DigitalTwin, TwinEvent
tw = DigitalTwin("Block C")
tw.record(TwinEvent(8.0, "slab_L1", "status", "formed", "foreman", Evidence.MEASURED))
tw.record(TwinEvent(10.0, "slab_L1", "status", "poured", "foreman", Evidence.MEASURED))
tw.record(TwinEvent(10.0, "slab_L1", "status", "formed", "camera", Evidence.ESTIMATED, 0.6))
tw.record(TwinEvent(9.0, "slab_L1", "core_temp_C", 41.5, "iot", Evidence.MEASURED))       # late-arriving sensor data
tw.record(TwinEvent(10.5, "pump_1", "status", "running", "manual", Evidence.MEASURED))
print("as of day 9 :", {k: v["value"] for k, v in tw.as_of(9.0).items()})
print("as of day 11:", {k: v["value"] for k, v in tw.as_of(11.0).items()})
print("conflicts:", [(c["element"], c["a"], c["b"]) for c in tw.conflicts()])
print("stale at day 11 (iot max 1 day):", [(s["element"], s["attribute"], s["age"]) for s in tw.stale(11.0, {"iot": 1.0})])
```

*Verified output (executed at build, 0.00s):*

```text
as of day 9 : {('slab_L1', 'status'): 'formed', ('slab_L1', 'core_temp_C'): 41.5}
as of day 11: {('slab_L1', 'status'): 'poured', ('slab_L1', 'core_temp_C'): 41.5, ('pump_1', 'status'): 'running'}
conflicts: [('slab_L1', ('foreman', 'poured'), ('camera', 'formed'))]
stale at day 11 (iot max 1 day): [('slab_L1', 'core_temp_C', 2.0)]
```

The twin keeps both the foreman's "poured" and the camera's "formed", resolves the current view by evidence strength,
and surfaces the disagreement for a person. The concrete temperature from day 9 is still shown on day 11, but it is
flagged as stale. It must not drive a stripping decision, which needs maturity from *current* logger data (Chapter 11).

**Labs:** use case 13 (labs 601–650) builds the layout MILP with hard separations, verifies it by enumeration,
extracts IIS explanations, validates 4D links, runs the progress-review workflow and implements twin queries.

---

# Part 8 — Infrastructure networks (§11)

Roads, railways, water, power and fibre are all "networks", but they are **not the same network**:
- Traffic distributes by user equilibrium.
- Water by energy conservation around loops.
- Power by Kirchhoff's laws in complex arithmetic.
- Fibre by topology and cost.

Each chapter therefore uses its own engineering model. The built-in solvers are screening and teaching engines with
convergence checks. Design-grade studies are reproduced in validated engines (EPANET, SWMM, OpenDSS, pandapower,
MATPOWER), which the SDK lists and checks for availability.

```python
from quflow_construction.networks import engines
for e in engines():
    print(f"  {e['engine']:<26} {e['use']:<52} installed: {e['available']}")
```

*Verified output (executed at build, 0.02s):*

```text
  EPANET (WNTR)              water distribution hydraulics and quality            installed: False
  EPANET (epanet-python)     water distribution hydraulics                        installed: False
  SWMM (pyswmm)              sewer and storm-water free-surface flow              installed: False
  pandapower                 balanced power flow, OPF, short circuit              installed: False
  OpenDSS (opendssdirect)    unbalanced distribution, time series, hosting capacity installed: False
  MATPOWER (oct2py)          power flow and OPF via Octave                        installed: False
```

## Chapter 14 — Roads and rail

### 14.1 Link performance and user equilibrium

Travel time on a road link rises with flow. The BPR function gives

  t(x) = t₀ [1 + α (x/c)^β],   α = 0.15, β = 4,

where t₀ is the free-flow time and c the capacity.

Drivers choose routes selfishly. At **user equilibrium** (Wardrop's first principle), no driver can shorten their trip
by switching route, so all used routes between an origin and destination have equal time. Beckmann showed this
equilibrium minimises

  Z(x) = Σ_a ∫₀^{x_a} t_a(s) ds,   subject to flow conservation.

**Frank–Wolfe** solves it by repeating three steps:
1. All-or-nothing loading on current shortest paths gives a direction y.
2. A line search finds λ* = argmin Z(x + λ(y − x)) by bisection on the derivative Σ (y − x)·t(x + λ(y − x)).
3. Update x ← x + λ*(y − x).

The **relative gap** (Σ t·x − Σ demand × shortest-path time) / Σ t·x measures distance from equilibrium. CONVERGED
means it fell below tolerance.

**Pigou's example.** Two routes from o to d:
- route 1 takes a fixed 20 minutes;
- route 2 takes 10(1 + x/1000) minutes.

With 3,000 vehicles, equilibrium sets route 2's time to 20, which gives x = 1,000.

```python
from quflow_construction.networks.transport import Link, assign_traffic, work_zone_impact, detour, criticality
pig = [Link("o", "d", 20.0, 1e9, 0.0), Link("o", "m", 10.0, 1000.0, 1.0, 1.0), Link("m", "d", 1e-9, 1e9, 0.0)]
r = assign_traffic(pig, {("o", "d"): 3000.0}, gap_tol=1e-8)
print(r.status.value, "route-2 flow", round(r.solution[("o", "m")], 2), "time", round(pig[1].time(r.solution[("o", "m")]), 4),
      "| gap", f"{r.diagnostics['relative_gap']:.1e}")
```

*Verified output (executed at build, 0.00s):*

```text
CONVERGED route-2 flow 1000.0 time 20.0 | gap 3.6e-16
```

### 14.2 Work zones, detours and critical links

A lane closure halves a link's capacity. Re-assigning traffic gives the change in **total system travel time** in
vehicle-hours, which is the input to a traffic management plan and to timing night works. Bridge weight and height
limits remove links for heavy vehicles, and the detour is the shortest admissible path. **Criticality** removes each
link in turn: the links whose loss adds most delay, or disconnects demand, are the ones to protect.

```python
net = [Link("A", "B", 6, 1800, length_km=5), Link("A", "C", 8, 2200, length_km=7), Link("B", "D", 7, 1800, length_km=6),
       Link("C", "D", 5, 2200, length_km=5), Link("B", "C", 1, 1200, length_km=1.5, weight_limit_t=18)]
od = {("A", "D"): 3200.0}
wz = work_zone_impact(net, od, {("A", "C"): 0.5})
print(f"base {wz['base_vehh']:.0f} veh·h → work zone {wz['work_zone_vehh']:.0f} veh·h (Δ {wz['delta_vehh']:+.0f})")
print("diverted flows:", {k: round(v) for k, v in wz["diverted"].items()})
light, heavy = detour(net, "A", "D", vehicle_weight_t=10), detour(net, "A", "D", vehicle_weight_t=44)
print("10 t truck A→D:", light["path"], f"{light['time_min']} min | 44 t crane transporter:", heavy["path"],
      f"{heavy['time_min']} min, excluded {heavy['excluded']}")
print("criticality:", [(c["link"], round(c["delta_vehh"], 1)) for c in criticality(net, od)[:3]])
```

*Verified output (executed at build, 0.02s):*

```text
base 754 veh·h → work zone 794 veh·h (Δ +41)
diverted flows: {('A', 'B'): 266, ('A', 'C'): -266, ('B', 'D'): 50, ('C', 'D'): -50, ('B', 'C'): 217}
10 t truck A→D: ['A', 'B', 'C', 'D'] 12 min | 44 t crane transporter: ['A', 'B', 'D'] 13 min, excluded [(('B', 'C'), 'weight limit 18 t')]
criticality: [(('C', 'D'), 978.6), (('A', 'C'), 435.5), (('A', 'B'), 405.3)]
```

### 14.3 Time-dependent routing and signal timing

Travel times change by time of day. With **FIFO** travel-time profiles (leaving later never gets you there earlier),
time-dependent Dijkstra is exact: it labels arrival times instead of distances. **Webster's method** for a fixed-time
signal works as follows:
- flow ratios yᵢ = qᵢ/sᵢ for each approach, and Y = Σ yᵢ over critical approaches;
- optimum cycle C₀ = (1.5L + 5)/(1 − Y), where L is the lost time;
- green split ∝ yᵢ;
- delay per approach from Webster's two-term formula.

When Y ≥ 1, no cycle can serve the junction. It needs more capacity, not better timing.

**FIFO check.** A profile is FIFO only if the travel time never falls faster than one minute per minute of departure
time. Otherwise, leaving later could mean arriving earlier, and Dijkstra's labels break. `fifo_ok` checks it before
routing.

```python
from quflow_construction.networks.transport import piecewise, td_dijkstra, fifo_ok, webster
peak = piecewise([(0, 12), (30, 40), (70, 12)])
edges = {("site", "ring"): peak, ("ring", "plant"): lambda t: 6, ("site", "old_road"): lambda t: 28, ("old_road", "plant"): lambda t: 6}
print("FIFO profile:", fifo_ok(peak, (0, 120)))
for dep in (0, 20, 50):
    tr = td_dijkstra(edges, "site", "plant", dep)
    print(f"  depart {dep:>2} min: arrive {tr['arrival']:.1f} via {tr['path']}")
wb = webster([650, 420, 300], [1800, 1700, 1600], 12)
print(f"Webster: Y {wb['Y']:.3f}, cycle {wb['cycle_s']:.1f} s, greens {[round(a['green_s'], 1) for a in wb['approaches']]}, "
      f"delays {[round(a['delay_s'], 1) for a in wb['approaches']]} s")
```

*Verified output (executed at build, 0.00s):*

```text
FIFO profile: True
  depart  0 min: arrive 18.0 via ['site', 'ring', 'plant']
  depart 20 min: arrive 54.0 via ['site', 'old_road', 'plant']
  depart 50 min: arrive 82.0 via ['site', 'ring', 'plant']
Webster: Y 0.796, cycle 112.6 s, greens [45.6, 31.2, 23.7], delays [51.2, 70.1, 86.7] s
```

### 14.4 Rail: capacity and possessions

Rail is planned here only for **capacity and possessions**. Signalling, interlocking and train control are never
provided or implied.

**Occupancy (UIC 406 idea).** Compress the timetable on a section and measure the share of the period it occupies:
occupancy = Σ minimum headways / period. Above about 75% at peak for mixed traffic, the section has no recovery
margin.

**Possession planning (MILP).** Maintenance and construction possessions close a section for a duration. A train
path through a possessed section, in an overlapping slot, must be cancelled or diverted at a cost. Possessions share
limited crews. Minimise the weighted disruption.

```python
from quflow_construction.networks.transport import Section, occupancy, TrainPath, Possession, plan_possessions, bottleneck, RAIL_DISCLAIMER
import networkx as nx
print(occupancy([Section("S1", 4), Section("S2", 3, 2), Section("S3", 5)], {"S1": 12, "S2": 20, "S3": 8}))
paths = [TrainPath("IC1", [("S1", 2), ("S2", 3)], 420), TrainPath("FR7", [("S1", 5), ("S3", 6)], 150),
         TrainPath("RE3", [("S2", 1)], 90), TrainPath("RE5", [("S3", 2)], 80)]
poss = [Possession("rail_grind", "S1", 2, 0, 6), Possession("bridge_works", "S3", 3, 0, 5), Possession("tamping", "S2", 2, 0, 6)]
pp = plan_possessions(poss, paths, 9, crews_available=1)
print(pp.summary(), pp.solution)
G = nx.DiGraph([("yard", "J1", {"capacity": 12}), ("J1", "port", {"capacity": 5}), ("J1", "J2", {"capacity": 6}),
                ("J2", "port", {"capacity": 4})])
print("freight bottleneck:", bottleneck(G, "yard", "port"))
print(RAIL_DISCLAIMER)
```

*Verified output (executed at build, 0.03s):*

```text
[{'section': 'S1', 'occupancy': 0.8, 'over_limit': True, 'spare_paths': 0}, {'section': 'S3', 'occupancy': 0.6666666666666666, 'over_limit': False, 'spare_paths': 1}, {'section': 'S2', 'occupancy': 0.5, 'over_limit': False, 'spare_paths': 10}]
possessions: OPTIMAL | objective=0 | bound=0 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 | warnings=1 {'starts': {'rail_grind': 0, 'bridge_works': 3, 'tamping': 6}, 'affected_paths': []}
freight bottleneck: {'max_flow': 9, 'cut': [('J1', 'port'), ('J2', 'port')]}
capacity and possession planning only — not railway signalling, interlocking or train control; any such function needs separately engineered and certified systems
```

**Labs:** use case 14 (labs 651–700) implements BPR and Frank–Wolfe, checks Wardrop conditions, measures work-zone
impacts, routes over time-dependent links, times signals and plans possessions.

---

## Chapter 15 — Water, gas and district heat: pressurised network hydraulics

### 15.1 The equations

A pressurised network has two kinds of unknowns: flows Q in links and heads H at junctions. Reservoirs and tanks fix
the head. Two physical laws hold.

- **Energy along every link a→b:** H_a − H_b − h_ab(Q) = 0.
- **Continuity at every junction j:** Σ Q_in − Σ Q_out − d_j − e_j(H_j) = 0.

The head-loss laws are:

| Element | Head loss h(Q) |
|---|---|
| Hazen–Williams pipe | 10.67 L Q|Q|^0.852 / (C^1.852 D^4.871) |
| Darcy–Weisbach pipe | f (L/D) Q|Q| / (2gA²); f by Swamee–Jain (turbulent) or 64/Re (laminar) |
| pump | −(h₀ − r Q|Q|), a head *gain* on the pump curve |
| throttle valve | K Q|Q| / (2gA²) |
| leakage emitter | e = C_e · p^γ at pressure p (γ = 0.5 for an orifice) |

The system is nonlinear, so it is solved by **Newton's method** on (Q, H). EPANET's global gradient algorithm
(Todini & Pilati) is the Schur-complement form of the same Newton step. Convergence requires *both* a small flow
correction and small mass/energy residuals, and the residuals are reported so anyone can check them.

### 15.2 Verify against closed forms and an independent method

A single pipe has a closed form: H_J = H_R − h(Q). A looped network can be checked with the classical **Hardy Cross**
loop correction ΔQ = −Σ h / Σ h′. That is an independent algorithm, so agreement is evidence the Newton solver is
right.

```python
from quflow_construction.networks.hydraulics import Network as HNet, Node, Pipe, solve_steady, hardy_cross
one = HNet.build([Node("R", kind="reservoir", head=50), Node("J", 0, 0.05)], [Pipe("P", "R", "J", 1000, 0.25)])
r1 = solve_steady(one)
hl = 10.67 * 1000 * 0.05 ** 1.852 / (120 ** 1.852 * 0.25 ** 4.871)
print(f"single pipe: Newton H_J = {r1.solution['head']['J']:.6f}, closed form {50 - hl:.6f}")
nodes = [Node("R", kind="reservoir", head=100.0), Node("J1", 10, 0.02, min_pressure=20), Node("J2", 12, 0.03, min_pressure=20),
         Node("J3", 8, 0.025, min_pressure=20), Node("J4", 15, 0.015, min_pressure=20)]
links = [Pipe("P1", "R", "J1", 500, 0.3), Pipe("P2", "J1", "J2", 400, 0.2), Pipe("P3", "J2", "J3", 300, 0.15),
         Pipe("P4", "J1", "J4", 450, 0.2), Pipe("P5", "J4", "J3", 350, 0.15)]
loop_net = HNet.build(nodes, links)
rl = solve_steady(loop_net)
print(rl.status.value, "in", rl.diagnostics["iterations"], "iterations | max mass residual", f"{rl.diagnostics['max_mass_residual']:.1e}")
L = loop_net.links
hc = hardy_cross([[(L["P2"], 1), (L["P3"], 1), (L["P5"], -1), (L["P4"], -1)]], {"P1": 0.09, "P2": 0.04, "P3": 0.01, "P4": 0.03, "P5": 0.015})
for k in ("P2", "P3", "P4", "P5"):
    print(f"  {k}: Newton {rl.solution['flow'][k] * 1000:7.3f} L/s | Hardy Cross {hc[k] * 1000:7.3f} L/s")
print("pressures (m):", {k: round(v, 1) for k, v in rl.solution["pressure"].items() if k != "R"})
```

*Verified output (executed at build, 0.01s):*

```text
single pipe: Newton H_J = 44.980651, closed form 44.980651
CONVERGED in 4 iterations | max mass residual 3.5e-18
  P2: Newton  40.022 L/s | Hardy Cross  40.022 L/s
  P3: Newton  10.022 L/s | Hardy Cross  10.022 L/s
  P4: Newton  29.978 L/s | Hardy Cross  29.978 L/s
  P5: Newton  14.978 L/s | Hardy Cross  14.978 L/s
pressures (m): {'J1': 86.9, 'J2': 81.0, 'J3': 84.1, 'J4': 79.3}
```

### 15.3 Pumps, leakage and resilience

```python
from quflow_construction.networks.hydraulics import pump_power_kw, leakage_scenario, redundancy
pn = HNet.build([Node("W", kind="reservoir", head=0.0), Node("M", 0.0), Node("T", 30.0, 0.04)],
                [Pipe("PU", "W", "M", 1, 0.3, law="pump", pump_h0=60, pump_r=5000), Pipe("RM", "M", "T", 800, 0.2, 1e-4, "dw")])
rp = solve_steady(pn)
q = rp.solution["flow"]["PU"]
print(f"duty point: Q {q * 1000:.1f} L/s, pump head {60 - 5000 * q * q:.2f} m (curve) = H_M {rp.solution['head']['M']:.2f} m, "
      f"power {pump_power_kw(pn, rp)['PU']:.1f} kW")
lk = leakage_scenario(loop_net, "J3", 0.002)
print(f"leak at J3: {lk['leak_m3s'] * 1000:.2f} L/s; pressure drop {({k: round(v, 2) for k, v in lk['pressure_drop'].items()})}")
for row in redundancy(loop_net, 60.0)[:3]:
    print(f"  close {row['closed']}: affected {row['affected_nodes']} demand {row['affected_demand'] * 1000:.0f} L/s")
```

*Verified output (executed at build, 0.01s):*

```text
duty point: Q 40.0 L/s, pump head 52.00 m (curve) = H_M 52.00 m, power 27.2 kW
leak at J3: 17.73 L/s; pressure drop {'J1': 1.21, 'J2': 3.15, 'J3': 5.44, 'J4': 2.66}
  close P1: affected ['J1', 'J2', 'J3', 'J4'] demand 90 L/s
  close P2: affected ['J2', 'J3'] demand 55 L/s
  close P4: affected ['J4'] demand 15 L/s
```

A leak is *pressure-dependent*: it draws more where pressure is high, and it lowers pressure everywhere downstream.
The redundancy scan closes each pipe in turn. P1, the only feed from the reservoir, cuts off everyone. Closing a loop
pipe only lowers pressures, and the loop does its job.

### 15.4 Tanks and pump scheduling

**Extended-period simulation (EPS).** At each time step:
1. Solve the steady state with the current tank levels.
2. Integrate tank levels: level += Q_net Δt / area.

**Pump scheduling.** Choose on/off per hour to minimise energy × tariff while keeping each tank between its minimum
and maximum level, ending at least as full as it started. The SDK solves this by dynamic programming over a
*discretised* tank level, so the result is reported as FEASIBLE: approximate because of the grid. It then
**re-verifies** the chosen schedule with a full EPS without discretisation.

```python
from quflow_construction.networks.hydraulics import schedule_pumps, extended_period
tn = HNet.build([Node("R", kind="reservoir", head=0.0), Node("M", 0.0),
                 Node("T", 40.0, kind="tank", tank_area=200, level=3.0, min_level=1.0, max_level=6.0), Node("J", 20.0, 0.01)],
                [Pipe("PU", "R", "M", 1, 0.3, law="pump", pump_h0=70, pump_r=3000), Pipe("PM", "M", "T", 600, 0.25),
                 Pipe("PT", "T", "J", 400, 0.2)])
tariff = [0.06] * 6 + [0.22] * 12 + [0.06] * 6
ps = schedule_pumps(tn, "PU", "T", tariff, bins=31)
print(ps.summary())
print("schedule:", "".join(map(str, ps.solution)))
print("verified levels:", [round(x, 2) for x in ps.diagnostics["verified_levels"][::3]], "| violations:", ps.diagnostics["verified_violations"])
always = extended_period(tn, 24, pump_schedule={"PU": [1] * 24})
print(f"pump always on: {always['energy_kwh']:.0f} kWh, level violations {len(always['level_violations'])}")
```

*Verified output (executed at build, 0.63s):*

```text
pump_schedule: FEASIBLE | objective=9.579 | warnings=1
schedule: 110000000000000000100000
verified levels: [3.0, 5.34, 4.8, 4.26, 3.72, 3.18, 2.64, 3.56, 3.02] | violations: []
pump always on: 1259 kWh, level violations 22
```

### 15.5 Gas and district heating

- **Low-pressure gas.** Use Darcy–Weisbach in pressure units. This is valid only when the relative pressure drop is
  small (< ~10%), and the SDK checks it. Beyond that, gas compressibility matters, so use a gas network engine.
- **District heating.** Supply temperatures fall along each pipe:

    T_out = T_amb + (T_in − T_amb) exp(−U π D L / (ṁ c_p)),

  and nodes mix their incoming streams by mass flow. Heat loss is the sum of ṁ c_p ΔT over the pipes.

```python
from quflow_construction.networks.hydraulics import heat_temperatures, gas_validity
dh = HNet.build([Node("PLANT", kind="reservoir", head=40.0), Node("A", 0, 0.012), Node("B", 0, 0.006)],
                [Pipe("1", "PLANT", "A", 1200, 0.15, 5e-5, "dw"), Pipe("2", "A", "B", 900, 0.1, 5e-5, "dw")])
rd = solve_steady(dh)
ht = heat_temperatures(dh, rd, {"PLANT": 85.0}, {"1": 0.35, "2": 0.35}, ambient=8.0)
print("supply temperatures:", {k: round(v, 2) for k, v in ht["node_temperature"].items()}, "| loss", round(ht["heat_loss_kw"], 1), "kW")
gas = HNet.build([Node("S", kind="reservoir", head=2000.0), Node("C", 0, 0.02)], [Pipe("G", "S", "C", 800, 0.1, 1e-5, "dw", nu=1.4e-5)])
print("gas validity:", gas_validity(solve_steady(gas), abs_supply_pa=103_000))
```

*Verified output (executed at build, 0.00s):*

```text
supply temperatures: {'PLANT': 85.0, 'A': 84.8, 'B': 84.5} | loss 22.8 kW
gas validity: {'max_drop_pa': 553.5915773845329, 'relative_drop': 0.005374675508587698, 'valid': True, 'note': 'use a compressible gas network engine above 10 % relative drop'}
```

**Labs:** use case 15 (labs 701–750) codes Hazen–Williams and Darcy–Weisbach, assembles and solves the Newton system,
cross-checks with Hardy Cross, finds pump duty points, simulates leaks and redundancy, schedules pumps and propagates
district-heat temperatures.

---

## Chapter 16 — Electricity distribution: power flow, limits and hosting capacity

### 16.1 The AC power-flow equations

In per unit, each branch is a π-model:
- series admittance y = 1/(r + jx);
- half the line charging, jb/2, at each end;
- an off-nominal transformer tap t on the from side.

The bus admittance matrix Y assembles them, and the bus injections are

  S = V ∘ conj(Y V).

Bus types:
- the **slack** bus fixes |V| and θ;
- **PV** buses (generators) fix P and |V|;
- **PQ** buses (loads) fix P and Q.

**Newton–Raphson** drives the mismatches ΔP (on PV and PQ buses) and ΔQ (on PQ buses) to zero. It uses the Jacobian
built from the complex derivatives of MATPOWER:

  ∂S/∂|V| = diag(V) conj(Y diag(V/|V|)) + conj(diag(I)) diag(V/|V|),
  ∂S/∂θ  = j diag(V) conj(diag(I) − Y diag(V)).

Convergence is quadratic near the solution. Overloaded networks fail to converge, and that is reported, never hidden.
**DC power flow** linearises: lossless, |V| = 1, small angles, so Bθ = P. It is fine for screening active-power flows
and ignores voltage entirely.

```python
from quflow_construction.networks.power import Bus, Branch, power_flow, dc_power_flow, hosting_capacity, n_minus_1
buses = [Bus("1", "slack", v_set=1.02), Bus("2", "PQ", 0.6, 0.2), Bus("3", "PV", 0.4, 0.0, p_gen=0.3, v_set=1.01),
         Bus("4", "PQ", 0.5, 0.15)]
brs = [Branch("a", "1", "2", 0.02, 0.06, 0.03, rating=1.2), Branch("b", "1", "3", 0.08, 0.24, 0.025),
       Branch("c", "2", "3", 0.06, 0.18, 0.02), Branch("d", "2", "4", 0.06, 0.18, 0.02), Branch("e", "3", "4", 0.01, 0.03, 0.01)]
pf = power_flow(buses, brs)
print(pf.status.value, "in", pf.diagnostics["iterations"], "iterations, max mismatch", f"{pf.diagnostics['max_mismatch']:.1e}")
print("|V| (pu):", {k: round(v, 4) for k, v in pf.solution["vm"].items()}, "| θ (deg):", {k: round(v, 3) for k, v in pf.solution["va_deg"].items()})
load = sum(b.p_load for b in buses) - sum(b.p_gen for b in buses if b.kind != "slack")
print(f"power balance: slack P {pf.solution['slack_injection'].real:.6f} = net load {load:.2f} + losses {pf.diagnostics['losses_pu']:.6f}")
dc = dc_power_flow(buses, brs)
print("DC vs AC flow on line a:", round(dc["flows"]["a"], 4), "vs", round(pf.solution["flows"]["a"][0].real, 4))
```

*Verified output (executed at build, 0.00s):*

```text
CONVERGED in 3 iterations, max mismatch 4.8e-11
|V| (pu): {'1': 1.02, '2': 1.0, '3': 1.01, '4': 1.0007} | θ (deg): {'1': 0.0, '2': -2.991, '3': -4.524, '4': -4.971}
power balance: slack P 1.228891 = net load 1.20 + losses 0.028891
DC vs AC flow on line a: 0.8895 vs 0.9074
```

The power balance is the independent check: the slack bus supplies exactly the net load plus the losses computed from
branch flows. If those two numbers disagreed, the solution would be wrong regardless of what the solver claimed.

### 16.2 Limits, N-1 and hosting capacity for distributed generation

- **Voltage limits.** A typical planning band is 0.94–1.06 pu.
- **Thermal limits.** Branch apparent power must stay within its rating.
- **N-1 screening.** Remove each branch in turn and re-run the AC power flow.
- **Hosting capacity.** The largest DER injection at a bus before any voltage or thermal limit is violated. It is
  found by bisection over full AC power flows, and the result names the binding limit.

```python
print("violations at base case:", pf.diagnostics["voltage_violations"], pf.diagnostics["thermal_violations"])
hc = hosting_capacity(buses, brs, "4", p_max=5)
print("hosting capacity at bus 4:", round(hc["hosting_pu"], 3), "pu | binding:", hc["binding"])
for row in n_minus_1(buses, brs):
    print(f"  outage {row['outage']}: {row['status']:<14} V {row.get('voltage', '')} thermal {row.get('thermal', '')}")
heavy = [Bus(b.id, b.kind, b.p_load * 30, b.q_load * 30, b.p_gen, b.v_set) for b in buses]
print("30× load:", power_flow(heavy, brs).status.value, "— the network cannot transfer it; reported, not hidden")
```

*Verified output (executed at build, 0.03s):*

```text
violations at base case: [] []
hosting capacity at bus 4: 3.102 pu | binding: {'voltage': [], 'thermal': [('a', np.float64(1.0002795674859355))]}
  outage a: CONVERGED      V [] thermal []
  outage b: CONVERGED      V [] thermal [('a', np.float64(1.0369659303951526))]
  outage c: CONVERGED      V [] thermal []
  outage d: CONVERGED      V [] thermal []
  outage e: CONVERGED      V [('4', 0.9179718484320016)] thermal []
30× load: NOT_CONVERGED — the network cannot transfer it; reported, not hidden
```

These are planning studies. They are not real-time control or protection settings. Unbalanced three-phase
distribution analysis belongs in OpenDSS, and design studies are reproduced in pandapower or MATPOWER.

**Labs:** use case 16 (labs 751–800) builds Y-bus matrices, writes Newton–Raphson by hand, checks power balance,
compares DC and AC flows, and computes N-1 and hosting capacity.

---

## Chapter 17 — Telecom fibre and infrastructure investment

### 17.1 Fibre routing as an exact Steiner problem

Connecting premises to a central office (CO) at minimum cost is a **Steiner tree** problem: NP-hard in general, but
small and medium instances solve exactly as a MILP with a single-commodity flow.

Variables:
- b_e ∈ {0,1}: build route e;
- f ≥ 0: flow in each direction.

Model:
- The CO ships N units, one per premise.
- Each premise absorbs one unit.
- Capacity: f_uv + f_vu ≤ N b_e.
- Cost: (trench + cable) × length, where **existing ducts with spare capacity and poles** cost cable only. This is how
  infrastructure sharing enters the model.

The 2-approximate metric-closure Steiner tree is the fallback for huge instances, and it is labelled FEASIBLE.

```python
import itertools
import networkx as nx
from quflow_construction.networks.planning import Route, fibre_route, steiner_approx, disjoint_routes, site_cabinets
R = [Route("CO", "a", 100), Route("a", "b", 120), Route("CO", "c", 150, duct=True), Route("c", "b", 90),
     Route("a", "p1", 50), Route("b", "p2", 60), Route("c", "p3", 40), Route("c", "p2", 200, duct=True),
     Route("b", "p4", 70, pole=True)]
prem = ["p1", "p2", "p3", "p4"]
fr = fibre_route(R, "CO", prem)
print(fr.summary(), fr.solution, fr.diagnostics)
best = min(sum(x.cost() for x in S) for k in range(1, len(R) + 1) for S in itertools.combinations(R, k)
           if (lambda G: all(p in G and "CO" in G and nx.has_path(G, "CO", p) for p in prem))(nx.Graph([(x.u, x.v) for x in S])))
print("exhaustive check:", best, "| 2-approx:", steiner_approx(R, ["CO", *prem]).objective)
```

*Verified output (executed at build, 0.03s):*

```text
fibre_routing: OPTIMAL | objective=2.268e+04 | bound=2.268e+04 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 [('CO', 'a'), ('CO', 'c'), ('a', 'p1'), ('b', 'p2'), ('c', 'p3'), ('c', 'p2'), ('b', 'p4')] {'runtime_s': 0.007370913001068402, 'n_vars': 27, 'n_constraints': 17, 'integer': True, 'highs_status': 0, 'message': 'Optimization terminated successfully. (HiGHS Status 7: Optimal)', 'reused_ducts': 2, 'trench_m': 250, 'total_m': 670}
exhaustive check: 22680.0 | 2-approx: 22680.0
```

### 17.2 Resilience and coverage

- **Two edge-disjoint routes** of minimum total cost come from a min-cost flow of 2 units on unit-capacity edges,
  which is equivalent to Suurballe's algorithm. If fewer than two disjoint routes exist, Menger's theorem gives
  INFEASIBLE with proof.
- **Cabinet siting** is a capacitated maximal-covering MILP. It opens at most K cabinets, serves premises within
  reach, and respects port capacity.

```python
E = [("CO", "a", 1.0), ("a", "hub", 1.2), ("CO", "b", 1.5), ("b", "hub", 1.4), ("a", "b", 0.4)]
dj = disjoint_routes(E, "CO", "hub")
print(dj.summary(), dj.solution)
print(disjoint_routes([("CO", "a", 1), ("a", "hub", 1)], "CO", "hub").proof)
cands = {"K1": (0, 0, 3, 10), "K2": (120, 0, 6, 12), "K3": (60, 60, 6, 8)}
prem2 = {f"h{i}": (x, y, 1) for i, (x, y) in enumerate([(5, 0), (12, 5), (20, 8), (115, 2), (125, 6), (60, 50), (70, 65)])}
cov = site_cabinets(cands, prem2, 2, 30)
print(cov.summary(), cov.solution["opened"], "uncovered:", cov.solution["uncovered"])
```

*Verified output (executed at build, 0.03s):*

```text
disjoint_routes: OPTIMAL | objective=5.1 | proof=min-cost flow (network simplex) on unit-capacity edges [['CO', 'a', 'hub'], ['CO', 'b', 'hub']]
max flow with unit capacities < 2: fewer than 2 edge-disjoint routes exist (Menger's theorem)
cabinet_coverage: OPTIMAL | objective=5 | bound=5 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 ['K1', 'K2'] uncovered: ['h5', 'h6']
```

### 17.3 Capital allocation and phasing

A capital programme chooses *which* projects to fund and *when* to start them. Variables s_{p,y} ∈ {0,1} mean
"project p starts in year y". The model:
- maximises NPV: Σ discounted benefits minus Σ discounted capex;
- respects the annual budget: spend profiles are summed by year;
- enforces precedence: B may start only after A has finished;
- allows at most one alternative from each mutually exclusive group;
- optionally adds an **ε-constraint** on a second objective (resilience score, carbon avoided). Tightening it shows
  the NPV cost of that objective.

Benefits come *from* the engineering simulations of Chapters 14–16. The investment layer consumes them and never
replaces them.

```python
from quflow_construction.networks.planning import Project, allocate_capital, network_design, economic_life
P = [Project("trunk_main", [60, 60], 22, other=2), Project("reservoir_2", [90], 28, requires=["trunk_main"], other=4),
     Project("pump_upgrade_A", [40], 9, exclusive_group="pump", other=0), Project("pump_upgrade_B", [55], 9.5, exclusive_group="pump", other=3),
     Project("smart_meters", [25, 25], 7, other=1)]
base = allocate_capital(P, 6, [100] * 6, 0.07)
print(base.summary(), base.solution, "spend", base.diagnostics["spend"], "resilience", base.diagnostics["other"])
for need in (8, 11):
    r = allocate_capital(P, 6, [100] * 6, 0.07, min_other=need)
    print(f"resilience ≥ {need}: {r.status.value}" + (f" NPV {r.objective:.1f} start years {r.solution} "
          f"(NPV cost {base.objective - r.objective:.1f})" if r.solution else f" — {r.proof}"))
```

*Verified output (executed at build, 0.09s):*

```text
capital_allocation: OPTIMAL | objective=462.4 | bound=462.4 | proof=HiGHS branch-and-bound closed the gap to 1.23e-16 {'trunk_main': 0, 'reservoir_2': 2, 'pump_upgrade_A': 0, 'smart_meters': 3} spend [100, 60, 90, 25, 25, 0] resilience 7
resilience ≥ 8: OPTIMAL NPV 448.1 start years {'trunk_main': 0, 'reservoir_2': 2, 'pump_upgrade_B': 3, 'smart_meters': 0} (NPV cost 14.3)
resilience ≥ 11: INFEASIBLE — HiGHS proved the constraint system infeasible (primal infeasibility certificate)
```

Read the three rows:
- **Unconstrained:** the plan takes pump option A, the better NPV, and scores 7 on resilience.
- **Resilience ≥ 8:** forces the switch to option B, at a stated NPV cost. That cost is the price of resilience, and
  it is what a board can actually weigh.
- **Resilience ≥ 11:** exceeds what any affordable combination provides, so it is proven INFEASIBLE.

### 17.4 Fixed-charge network design and asset replacement

- **Network design.** Which links to build or upgrade so that demand flows within capacity? Each new link has a fixed
  charge F·y and a unit flow cost; existing links are free to use within their capacity.
- **Economic life.** Keep an asset n years and its equivalent annual cost is

    EAC(n) = [C − S_n/(1+i)^n + Σ_{t≤n} O_t/(1+i)^t] · CRF(i, n).

  The minimiser is the replacement age. Rising maintenance eventually outweighs spreading the capital.

```python
arcs = {("s", "a"): (0, 1, 10, True), ("a", "t"): (100, 1, 10, False), ("s", "t"): (30, 4, 10, False),
        ("a", "b"): (0, 1, 5, True), ("b", "t"): (0, 1, 5, True)}
nd = network_design(["s", "a", "b", "t"], arcs, {"s": -8, "t": 8})
print(nd.summary(), nd.solution)
el = economic_life(100_000, [4000, 5000, 7000, 10000, 14000, 19000, 25000], [80000, 66000, 55000, 46000, 38000, 31000, 25000], 0.06)
print("EAC by year:", [round(x) for x in el["eac"]], "-> replace after", el["economic_life"], "years")
```

*Verified output (executed at build, 0.02s):*

```text
network_design: OPTIMAL | objective=57 | bound=57 | proof=HiGHS branch-and-bound closed the gap to 0.00e+00 {'build': [('s', 't')], 'flow': {('s', 'a'): 5.0, ('s', 't'): 3.0, ('a', 'b'): 5.0, ('b', 't'): 5.0}}
EAC by year: [30000, 26990, 25410, 24699, 24710, 25222, 26132] -> replace after 4 years
```

In the design result, demand of 8 first fills the existing route s–a–b–t up to its capacity of 5, at 3 per unit. The
remaining 3 units justify building s–t (fixed 30, then 4 per unit) rather than a–t (fixed 100). The total is
15 + 30 + 12 = 57.

**Labs:** use case 17 (labs 801–850) solves fibre Steiner MILPs against enumeration, plans disjoint routes and
cabinet coverage, phases capital programmes under budgets and ε-constraints, and computes economic lives.

---

# Part 9 — Machine learning with governance, and the quantum research path (§12.6, §12.7)

## Chapter 18 — Forecasting and flagging without overriding engineering; quantum as research

### 18.1 Where ML helps in construction, and where it must not decide

**Good uses:**
- duration and productivity forecasting from past projects;
- material demand forecasting;
- delivery-delay risk;
- equipment failure-risk indicators;
- anomaly detection in progress or sensor data;
- risk prioritisation.

**Never:** an ML prediction cannot relax an engineering requirement, clear a machine to operate, or replace a test.
The SDK wraps every prediction in `engineering_guard`, so `overrides_engineering` is always False.

### 18.2 Data quality before models

`quality_report` counts:
- missing values;
- physical-range violations;
- robust outliers, where |x − median| / (1.4826 · MAD) > k;
- constant columns and duplicates;
- **temporal leakage**: a feature recorded *after* the time of the target it predicts. Leakage makes a model look
  brilliant in testing and fail in use.

```python
import numpy as np
from quflow_construction.ml import quality_report
rng = np.random.default_rng(0)
X = np.c_[rng.normal(120, 20, 200), rng.normal(8, 2, 200), rng.uniform(0, 1, 200)]
X[3, 0] = np.nan; X[10, 1] = 95.0; X[20] = X[21]
ft, tt = np.arange(200.0), np.arange(200.0) + 1; ft[50] = 400
q = quality_report(X, ["crew_hours", "rain_days", "pct_precast"], {"rain_days": (0, 31)}, feature_time=ft, target_time=tt)
print({k: q[k] for k in ("missing", "out_of_range", "outliers", "duplicates", "temporal_leakage", "usable")})
```

*Verified output (executed at build, 0.01s):*

```text
{'missing': {'crew_hours': 1, 'rain_days': 0, 'pct_precast': 0}, 'out_of_range': {'rain_days': 1}, 'outliers': {'crew_hours': 0, 'rain_days': 1, 'pct_precast': 0}, 'duplicates': 1, 'temporal_leakage': 1, 'usable': False}
```

### 18.3 Temporal validation, uncertainty and explanation

**Rolling-origin evaluation.** For time-ordered data, train only on the past (t < origin) and test on the next
window. Random splits leak the future.

**Split-conformal prediction.** Fit a model, compute absolute residuals on a calibration set, and take the
⌈(n+1)(1−α)⌉/n quantile q̂. Then [ŷ − q̂, ŷ + q̂] has **marginal coverage ≥ 1 − α**, assuming only exchangeability,
with no distributional assumption.

**Permutation importance.** Shuffle one feature and measure how much the error grows. A large growth means the model
relies on that feature.

```python
from quflow_construction.ml import Ridge, KNN, rolling_origin, conformal, permutation_importance
n = 600
t = np.arange(n, dtype=float)
F = np.c_[rng.uniform(50, 400, n), rng.integers(0, 10, n), rng.uniform(0, 1, n), rng.normal(0, 1, n)]   # m3, rain days, % precast, noise
dur = 5 + 0.06 * F[:, 0] + 0.8 * F[:, 1] - 6 * F[:, 2] + 0.004 * t + rng.normal(0, 1.5, n)              # days, with drift
ro = rolling_origin(lambda: Ridge(), np.c_[F, t], dur, t, [300, 400, 500])
print("rolling-origin MAE by fold:", [round(f["mae"], 2) for f in ro["folds"]], "| scheme:", ro["scheme"])
m = Ridge().fit(F[:300], dur[:300])
iv = conformal(m, F[300:450], dur[300:450], alpha=0.1)
I = iv(F[450:])
print(f"conformal 90% half-width {iv.q:.2f} days, test coverage {np.mean((dur[450:] >= I[:, 0]) & (dur[450:] <= I[:, 1])):.2f}")
print("permutation importance:", [(nme, round(v, 2)) for nme, v in permutation_importance(m, F[450:], dur[450:],
                                                                                    ["volume", "rain", "precast", "noise"])])
```

*Verified output (executed at build, 0.00s):*

```text
rolling-origin MAE by fold: [1.3, 1.42, 1.14] | scheme: rolling-origin (no future data in training)
conformal 90% half-width 3.31 days, test coverage 0.86
permutation importance: [('volume', 80.62), ('rain', 13.09), ('precast', 5.88), ('noise', 0.01)]
```

The coverage is a little below 90% here, and that is informative. The data has a time trend (+0.004 days per index)
that the calibration window under-represents. Exchangeability is violated by drift, which is exactly what the drift
monitor in 18.5 is for. Refit and recalibrate on recent data.

### 18.4 Probabilities that mean what they say

For delivery-delay risk, a classifier must be **calibrated**: among deliveries predicted at 30% risk, about 30%
should be late. The checks are:
- the Brier score, the mean of (p − y)²;
- a reliability table of mean predicted probability against observed frequency per bin.

The logistic model is fitted by Newton/IRLS with L2 regularisation.

```python
from quflow_construction.ml import Logistic, brier
Xd = np.c_[rng.uniform(0, 300, 3000), rng.integers(0, 2, 3000), rng.uniform(0, 1, 3000)]   # km, rainy season, supplier score
p_true = 1 / (1 + np.exp(-(-2.5 + 0.008 * Xd[:, 0] + 1.1 * Xd[:, 1] - 1.5 * Xd[:, 2])))
yd = (rng.random(3000) < p_true).astype(float)
lg = Logistic().fit(Xd[:2000], yd[:2000])
b = brier(lg.predict_proba(Xd[2000:]), yd[2000:])
print("Brier", round(b["brier"], 4))
for row in b["reliability"]:
    print(f"  predicted {row['mean_p']:.2f} → observed {row['freq']:.2f} (n={row['n']})")
```

*Verified output (executed at build, 0.00s):*

```text
Brier 0.1559
  predicted 0.11 → observed 0.13 (n=594)
  predicted 0.28 → observed 0.32 (n=287)
  predicted 0.47 → observed 0.59 (n=95)
  predicted 0.64 → observed 0.58 (n=24)
```

### 18.5 Drift, anomalies and the model registry

**Drift.** The population stability index is PSI = Σ (aᵢ − eᵢ) ln(aᵢ/eᵢ) over quantile bins of the training data,
read as follows:
- below 0.1, stable;
- 0.1–0.25, moderate;
- 0.25 or more, major: retrain or stop.

The KS statistic is the largest gap between the two empirical CDFs.

**Anomalies.** The robust z-score is computed on residuals from a seasonal median baseline.

**Registry.**
- Every model version is fingerprinted from its data, parameters and SDK version.
- Promotion to production needs metrics within thresholds *and* a named human reviewer. An AI reviewer is refused.

```python
from quflow_construction.ml import drift_report, robust_anomalies, ModelRegistry, ModelVersion, engineering_guard
from quflow_construction.core.provenance import fingerprint
from quflow_construction.core.errors import ApprovalRequired
live = F[450:].copy(); live[:, 0] *= 1.6                                   # projects got bigger
print({k: (round(v["psi"], 2), v["level"]) for k, v in drift_report(F[:300], live, ["volume", "rain", "precast", "noise"]).items()})
series = list(30 + 5 * np.sin(np.arange(84) * 2 * np.pi / 7) + rng.normal(0, 0.8, 84)); series[40] += 14
print("anomalous days:", robust_anomalies(series, season=7))
reg = ModelRegistry()
mv = ModelVersion("activity_duration", "regression", {"lam": 1e-3}, fingerprint(F[:300].round(6).tolist()),
                  {"mae": ro["mae"]}, applicability={"volume": (50, 400)})
v = reg.register(mv)
try:
    reg.promote("activity_duration", v, "assistant-model", reviewer_kind="ai_model")
except ApprovalRequired as e:
    print("refused:", e)
reg.promote("activity_duration", v, "planning lead", thresholds={"mae": 3.0})
print("production:", reg.production("activity_duration").version, "reviewed by", reg.production("activity_duration").reviewer)
print(engineering_guard(5.0, "curing_days", {"curing_days": (7, 28)}, mv, {"volume": 650}))
```

*Verified output (executed at build, 0.01s):*

```text
{'volume': (2.07, 'major'), 'rain': (0.05, 'stable'), 'precast': (0.1, 'stable'), 'noise': (0.07, 'stable')}
anomalous days: [40, 54]
refused: model promotion needs a named human reviewer; an AI model cannot approve
production: 95af95bf4419 reviewed by planning lead
{'value': 5.0, 'evidence': 'predicted', 'usable': False, 'flags': ['curing_days=5 outside engineering limits [7, 28] — engineering value governs', 'input volume=650 outside training range [50, 400]'], 'review': 'required', 'overrides_engineering': False}
```

Day 40 is the injected spike. Day 54 is a false alarm at k = 4 on this noisy series: anomaly thresholds trade
missed events against alarms, and someone has to own that trade-off. Flagged days go to a person, not to an
automatic correction.

The last line is the point of the whole chapter. A model predicting 5 days of curing is outside the engineering
limits (7–28) *and* its input is outside the training range. The guard keeps the value, marks it unusable, and
requires review. The engineering minimum governs.

### 18.6 The quantum research path

QUFlow is a quantum-classical ecosystem, but the construction SDK **does not force quantum methods where they add no
demonstrated value**. Each experiment must answer ten questions (§12.7), and `quantum.study` answers all of them in
one report.

**Encoding: QUBO.** Minimise xᵀQx + c over x ∈ {0,1}ⁿ. Constraints become penalties:
- an equality Σaᵢxᵢ = b becomes P(Σaᵢxᵢ − b)²;
- an inequality Σaᵢxᵢ ≤ b becomes P(Σaᵢxᵢ + Σ_k c_k s_k − b)², with binary slack bits s_k in a bounded log
  encoding.

**Penalty sufficiency.** If P exceeds Σ|objective coefficients|, every infeasible x scores worse than every feasible
one. This bound is loose but safe. Violated samples are counted, never hidden.

```python
import itertools
from quflow_construction.quantum import QUBO, knapsack_qubo, assignment_qubo, maxcut_qubo, brute_force, anneal, qaoa, resources, study
q = QUBO(); q.add_linear("a", 2); q.equality({"a": 1, "b": 1}, 1, 5)
print("energy table vs hand expansion 2a + 5(a+b−1)²:",
      [(a, b, q.energy([a, b]), 2 * a + 5 * (a + b - 1) ** 2) for a, b in itertools.product((0, 1), repeat=2)])
vals, wts, cap = [12, 10, 8, 11, 7], [4, 3, 2, 4, 2], 9                    # capital projects: value, budget units
kq = knapsack_qubo(vals, wts, cap)
print("penalty rule:", kq.penalty_rule(), "| resources:", {k: v for k, v in resources(kq).items() if k in ("logical_qubits", "slack_bits", "quadratic_terms")})
```

*Verified output (executed at build, 0.00s):*

```text
energy table vs hand expansion 2a + 5(a+b−1)²: [(0, 0, 5.0, 5), (0, 1, 0.0, 0), (1, 0, 2.0, 2), (1, 1, 7.0, 7)]
penalty rule: {'sufficient_penalty': 48.0, 'smallest_penalty': 49, 'ok': True} | resources: {'logical_qubits': 9, 'slack_bits': 4, 'quadratic_terms': 36}
```

### 18.7 Exact, annealing and QAOA on the same problem

There are three methods:
- **Brute force** enumerates all 2ⁿ states. It proves the optimum for small n.
- **Simulated annealing** is quantum-inspired. It flips single bits with Metropolis acceptance under a geometric
  temperature schedule.
- **QAOA** alternates p layers of e^{−iγC} (the cost) and e^{−iβΣX} (the mixer) on |+⟩^⊗n. The 2p angles are
  optimised classically (COBYLA from several restarts) and the final state is sampled. Here it is an **exact
  statevector simulation**: no noise and no hardware.

Resource accounting per QAOA layer is one RZZ gate (two CNOTs) per quadratic term, plus n RZ and n RX single-qubit
gates. On hardware with only linear connectivity, dense problems also need SWAP networks.

```python
edges = [(0, 1, 1.0), (1, 2, 1.0), (2, 3, 1.0), (3, 0, 1.0), (0, 2, 1.0), (1, 4, 1.0), (4, 3, 1.0)]   # crew-interaction graph
mc = maxcut_qubo(edges)
ex = brute_force(mc)
sa = anneal(mc, sweeps=400, reads=10, seed=1)
qa = qaoa(mc, p=2, shots=500, seed=1)
print("max-cut exact energy", ex["energy"], "| annealing", sa["energy"], "| QAOA best sample", qa["energy"],
      f"| QAOA P(optimal) {qa['p_optimal']:.2f} vs uniform {sum(1 for x in itertools.product((0,1), repeat=5) if mc.energy(list(x)) == ex['energy']) / 32:.2f}")
print("QAOA resources (p=2):", resources(mc, 2)["qaoa"], "| annealer clique-embedding estimate:", resources(mc)["annealer_embedding_estimate"])
```

*Verified output (executed at build, 4.19s):*

```text
max-cut exact energy -6.0 | annealing -6.0 | QAOA best sample -6.0 | QAOA P(optimal) 0.55 vs uniform 0.06
QAOA resources (p=2): {'layers': 2, 'cnot': 28, 'single_qubit': 20, 'swap_overhead_linear': 14} | annealer clique-embedding estimate: {'chimera_physical': 15, 'pegasus_physical': 10, 'note': 'clique-embedding estimate; compute the real one with minorminer'}
```

### 18.8 A complete study, with no advantage claim

```python
from quflow_construction.optimisation import knapsack_dp
st = study("capital knapsack", kq, lambda: (knapsack_dp(vals, wts, cap).objective, None),
           lambda x: sum(v for v, b in zip(vals, x[:5]) if b), p=1, shots=400)
for row in st["results"]:
    print(f"  {row['method']:<32} objective {row['objective']}  feasible {row['feasible']}  "
          f"feasible-sample share {row.get('feasible_fraction')}  time {row['seconds']:.3f}s")
print("qubits", st["resources"]["logical_qubits"], "| execution cost", st["execution_cost"], "| advantage claimed:",
      st["advantage_claimed"])
print(st["statement"])
```

*Verified output (executed at build, 6.79s):*

```text
  classical production baseline    objective 30.0  feasible True  feasible-sample share None  time 0.000s
  simulated annealing              objective 29  feasible True  feasible-sample share 1.0  time 2.511s
  QAOA p=1 (simulated)             objective 30  feasible True  feasible-sample share 0.91  time 4.277s
  QUBO enumeration                 objective 30  feasible True  feasible-sample share None  time 0.000s
qubits 9 | execution cost 0.0 | advantage claimed: False
No quantum advantage is claimed. Results are from classical simulation and compared with classical baselines; classical optimisation is the production method.
```

Read the table honestly:
- Simulated annealing returned 29, one below the proven optimum of 30. Heuristics miss.
- QAOA's best sample hit 30, but 9% of its samples violated the budget.
- The classical dynamic programme solves the problem exactly in microseconds, and the QUBO
needs extra slack qubits just to express one budget constraint. Research value lies in studying encodings, penalty
tuning and scaling on harder problem families. Production decisions use the classical solvers.

**Labs:** use case 18 (labs 851–900) builds quality reports, rolling-origin evaluations, conformal intervals, drift
monitors and registries with guards, then QUBO encodings, penalty checks, annealing, QAOA simulations and full
studies.

---

# Part 10 — Governance and the platform (§13–22, §26–30)

## Chapter 19 — Safety, engineering validation and failure behaviour

### 19.1 What an optimisation workflow may never do

§20 lists actions that ordinary optimisation workflows must never take:
- change plant or utility control settings;
- direct safety-critical equipment autonomously;
- bypass inspections or lockout/tagout;
- override structural requirements;
- change an approved design without review.

`guard_action` raises `PermissionDenied` for each of them, whoever the caller is.

```python
from quflow_construction.safety import (PROHIBITED, guard_action, SafetyConstraint, SafetyRegister, check_plan,
                                        PlannedWork, SiteContext, Zone, DesignChange, point_in_polygon)
from quflow_construction.core.errors import PermissionDenied, ApprovalRequired
for action in PROHIBITED:
    try:
        guard_action(action)
    except PermissionDenied as e:
        print(f"  {action:<34} refused: {str(e).split(': ', 1)[1]}")
```

*Verified output (executed at build, 0.01s):*

```text
  change_plant_setting               refused: changing plant or utility control settings
  change_utility_control             refused: changing plant or utility control settings
  direct_equipment_autonomously      refused: directing safety-critical equipment autonomously
  bypass_inspection                  refused: bypassing equipment inspections
  bypass_loto                        refused: bypassing lockout/tagout procedures
  modify_approved_design             refused: changing an approved design without review
  override_structural_requirement    refused: overriding structural engineering requirements
```

### 19.2 Safety constraints have owners

A safety constraint goes through three steps:
1. **Supplied** by a named source: the HSE plan, the temporary-works design, the lifting plan.
2. **Verified** by a competent person.
3. **Approved** by a *different* person, under the four-eyes rule.

Optimisers may only consume approved constraints. `active()` refuses anything less.

```python
reg = SafetyRegister()
reg.supply(SafetyConstraint("EZ-3", "exclusion_zone", "no plant within 5 m of the deep excavation", supplied_by="TW design TW-014"))
reg.supply(SafetyConstraint("LIFT-1", "lifting", "max 85 % chart utilisation", 0.85, supplied_by="lifting plan LP-7"))
try:
    reg.active()
except ApprovalRequired as e:
    print("refused:", e)
reg.verify("EZ-3", "temporary works coordinator"); reg.verify("LIFT-1", "appointed person")
try:
    reg.approve("EZ-3", "temporary works coordinator")
except ApprovalRequired as e:
    print("refused:", e)
reg.approve("EZ-3", "construction manager"); reg.approve("LIFT-1", "construction manager")
print([(c.id, c.status) for c in reg.active()], "| log:", reg.log[-2:])
```

*Verified output (executed at build, 0.00s):*

```text
refused: safety constraints not approved: ['EZ-3', 'LIFT-1']
refused: approver must be different from verifier (four-eyes rule)
[('EZ-3', 'approved'), ('LIFT-1', 'approved')] | log: [('approved', 'EZ-3', 'construction manager'), ('approved', 'LIFT-1', 'construction manager')]
```

### 19.3 An independent plan checker

`check_plan` verifies *any* plan, optimised or hand-made, against the site context. The checks are:
- exclusion zones: point-in-polygon by ray casting, active within a time window;
- worker qualifications;
- equipment inspection validity;
- lift capacity: the load must be ≤ 85% of the chart capacity at the next larger radius;
- utility isolation permits;
- lockout/tagout of every energy source;
- traffic-management windows.

A plan with any violation is not releasable. Passing the check does not replace the site's permit-to-work process.

```python
import datetime as dt
ctx = SiteContext(dt.date(2026, 6, 1),
                  zones=[Zone("excavation", [(0, 0), (12, 0), (12, 8), (0, 8)], (0, 200), "deep excavation")],
                  capacity_at={"TC1": {20: 8.0, 30: 5.5, 40: 3.6}}, inspection_expiry={"TC1": dt.date(2026, 9, 1), "EX4": dt.date(2026, 5, 2)},
                  isolation_permits={"HV-11kV-feeder-2"}, loto_applied={"conveyor-A"}, traffic_windows={"A104": [(22, 30)]})
print("ray casting:", point_in_polygon((5, 4), ctx.zones[0].polygon), point_in_polygon((15, 4), ctx.zones[0].polygon))
plan = [PlannedWork("lift_precast", (25, 20), 2, 3, {"ann": {"slinger"}}, {"slinger"}, "TC1", 4.6, 28),
        PlannedWork("lift_tank", (25, 20), 3, 4, {"ann": {"slinger"}}, {"slinger"}, "TC1", 3.2, 36),
        PlannedWork("dig_trench", (6, 3), 5, 7, equipment="EX4"),
        PlannedWork("joint_cable", (40, 5), 4, 6, touches_utility="LV-cable-9", energy_sources={"conveyor-A", "press-2"}),
        PlannedWork("kerb_works", (60, 0), 18, 21, on_road="A104")]
res = check_plan(plan, ctx)
print("releasable:", res["releasable"])
for v in res["violations"]:
    print(f"  {v['work']:<13} {v['rule']:<18} {v['detail']}")
```

*Verified output (executed at build, 0.00s):*

```text
ray casting: True False
releasable: False
  lift_tank     lifting            3.2 t > 85% of 3.6 t at 36 m
  dig_trench    exclusion_zone     inside excavation (deep excavation)
  dig_trench    inspection         EX4 inspection not valid
  joint_cable   utility_isolation  no isolation permit for LV-cable-9
  joint_cable   lockout_tagout     press-2 not locked out
  kerb_works    traffic_management outside permitted window on A104
```

The 4.6 t precast lift at 28 m reads the chart at the next larger radius, 30 m, where 5.5 t is rated. At 85%
utilisation it may carry 4.675 t, so the lift is allowed, just. At 36 m the chart gives 3.6 t (from 40 m), and
3.2 t > 3.06 t, so the tank lift is refused. A planner can now move the crane or split the load. The checker says
exactly which.

### 19.4 Approved designs change only through review

`DesignChange` moves through proposed → reviewed (by someone other than the proposer) → approved (by someone
independent of both). Until then, applying it is the prohibited action "modify_approved_design". The original design
dictionary is never mutated.

```python
design = {"beam_B12": "457x191 UB 67"}
ch = DesignChange("DC-41", "beam_B12", "upsize after load review", proposed_by="optimiser run R-88")
try:
    ch.apply(design, "457x191 UB 74")
except PermissionDenied as e:
    print("refused:", e)
ch.review("structural engineer A", accept=True, comment="checked deflection")
ch.approve("engineer of record")
print(ch.apply(design, "457x191 UB 74"), "| original untouched:", design, "| history:", ch.history)
```

*Verified output (executed at build, 0.00s):*

```text
refused: not permitted from an optimisation workflow: changing an approved design without review
{'beam_B12': '457x191 UB 74'} | original untouched: {'beam_B12': '457x191 UB 67'} | history: [('reviewed', 'structural engineer A'), ('approved', 'engineer of record')]
```

### 19.5 Engineering validation (§21)

**Domain specs.** For each domain, a `DomainSpec` states:
- accepted inputs, with units and ranges;
- assumptions and applicability;
- reference datasets;
- the role that must sign off.

**Validation suites.** A `ValidationSuite` holds analytic, benchmark and reference cases. Each case passes when
|result − reference| ≤ abs_tol + rel_tol·|reference|.

**Sign-off.** Sign-off needs every case passing and a named *human* holding the role. It is bound to a fingerprint of
the results, so any change re-opens review. An AI model cannot sign off engineering validation.

```python
from quflow_construction.validation import builtin_suites, DomainSpec, Case, ValidationSuite, oat_sensitivity
for name, suite in builtin_suites().items():
    r = suite.run()
    print(f"  {name:<20} passed {r['passed']}  " + "; ".join(f"{c['case']} err {c.get('abs_error', float('nan')):.1e}" for c in r["cases"]))
hyd = builtin_suites()["water_hydraulics"]; hyd.run()
for who, role, kind in (("assistant", "chartered engineer", "ai_model"), ("bob", "graduate engineer", "human"),
                        ("alice", "chartered engineer", "human")):
    try:
        print("signed:", hyd.sign_off(who, role, reviewer_kind=kind)["reviewer"])
    except ApprovalRequired as e:
        print("refused:", e)
print("approved:", hyd.is_approved())
print("spec input check:", hyd.spec.check_inputs({"diameter": 4.0, "C": 130}))
print("elasticities of a beam-deflection model δ ∝ w L⁴/(E I):",
      oat_sensitivity(lambda p: p["w"] * p["L"] ** 4 / (p["E"] * p["I"]), {"w": 10.0, "L": 6.0, "E": 210.0, "I": 8.0}))
```

*Verified output (executed at build, 0.01s):*

```text
  water_hydraulics     passed True  series pipe vs closed form err 0.0e+00
  power_flow           passed True  2-bus angle vs direct solution err 2.4e-11
  traffic_assignment   passed True  Pigou two-route equilibrium err 1.0e-07
  scheduling           passed True  CPM textbook network err 0.0e+00
  concrete_models      passed True  Abrams fit recovers A err 2.3e-13; chloride at surface = Cs err 0.0e+00
  optimisation         passed True  knapsack DP err 0.0e+00
refused: engineering validation must be signed off by a competent person, not an AI model
refused: sign-off requires role 'chartered engineer'
signed: alice
approved: True
spec input check: ['diameter=4.0 m outside accepted range [0.025, 3.0]']
elasticities of a beam-deflection model δ ∝ w L⁴/(E I): [('L', 4.040000000000002), ('E', -1.0101010101010104), ('I', -1.0101010101010104), ('w', 0.9999999999999999)]
```

The elasticities read directly as engineering insight: a 1% error in span moves deflection by about 4%, four times
more than the same error in load. That tells a reviewer where input accuracy matters.

### 19.6 Failing well: the failure catalogue

§28 requires testing *failures*, not just success. Each of the 28 cases records six things:
- the initial data;
- the expected behaviour;
- the error or warning;
- the recovery path;
- the audit record;
- an executable check.

`run_all()` executes them and appends one hash-chained audit event per case.

```python
from quflow_construction.failure_tests import CASES, run_all
out = run_all()
print("cases:", len(CASES), "| all passed:", out["passed"], "| audit chain:", out["audit_chain"]["valid"], out["audit_chain"]["events"], "events")
for row in out["cases"][:28:4]:
    print(f"  {row['id']} {row['name']:<36} → {row['observed'][:78]}")
```

*Verified output (executed at build, 0.96s):*

```text
cases: 28 | all passed: True | audit chain: True 28 events
  F01 Circular activity dependencies       → CycleError: dependency cycle: A -> B -> C -> A
  F05 Equipment breakdown                  → excluded {'E1': ['E1 status breakdown']}; rentals 3
  F09 Supplier failure                     → with A: OPTIMAL; A failed: INFEASIBLE — cement_kg: demand at period 3 cannot b
  F13 Invalid BIM reference                → [('A', 'gX')]
  F17 Infeasible network expansion         → INFEASIBLE: HiGHS proved the constraint system infeasible (primal infeasibilit
  F21 Severe weather                       → P80 15.8 → 24.7 days with 30 % weather stoppage risk
  F25 Stale sensor information             → [{'element': 'P1', 'attribute': 'pressure', 'age': 10.0, 'limit': 1.0, 'source
```

The principle behind every row is the same: **engineering-critical data is never silently repaired**. Failures
surface as an exception, an INFEASIBLE or NOT_CONVERGED status with evidence, or a flagged warning, and the fix is a
human decision.

**Labs:** use case 19 (labs 901–950) builds the safety register, plan checks, design-change workflow, validation
suites with sign-off, sensitivity analyses and failure cases.

---

## Chapter 20 — The platform: SDK client, REST API, CLI, connectors, Studio and reference projects

### 20.1 The Python client: the §13.2 workflow

`Client.local()` runs the whole platform in-process: notebooks, tests, offline field laptops.
`Client(api_key, base_url)` talks to a deployed API over HTTPS. Both behave the same way:
- every POST carries an automatic `Idempotency-Key`, so a retry never creates duplicates;
- 429/502/503/504 responses are retried with exponential back-off that honours `Retry-After`;
- lists use cursor pagination;
- objectives and constraints are validated client-side;
- errors arrive as typed `ClientError`s.

```python
import json, os, tempfile
from quflow_construction import Client
d = tempfile.mkdtemp()
json.dump([{"id": "MOB", "duration": 2, "resources": {"crew": 1}}, {"id": "EXC", "duration": 5, "resources": {"crew": 2, "excavator": 1}},
           {"id": "PIPE", "duration": 6, "resources": {"crew": 2, "excavator": 1}}, {"id": "BASE", "duration": 3, "resources": {"crew": 2}},
           {"id": "PUMP", "duration": 4, "resources": {"crew": 1}}, {"id": "TEST", "duration": 2, "resources": {"crew": 1}}],
          open(f"{d}/activities.json", "w"))
json.dump([{"pred": "MOB", "succ": "EXC"}, {"pred": "EXC", "succ": "PIPE", "type": "SS", "lag": 2}, {"pred": "EXC", "succ": "BASE"},
           {"pred": "BASE", "succ": "PUMP"}, {"pred": "PIPE", "succ": "TEST"}, {"pred": "PUMP", "succ": "TEST"}], open(f"{d}/dependencies.json", "w"))
json.dump({"crew": {"kind": "crew", "capacity": 3, "cost_per_unit_period": 400},
           "excavator": {"kind": "equipment", "capacity": 1, "cost_per_unit_period": 900}}, open(f"{d}/resources.json", "w"))
client = Client.local()
project = client.projects.create(name="Infrastructure Development Project", project_type="road_construction",
                                 location={"country": "Kenya"})
schedule = client.scheduling.create(project_id=project.id, activities=f"{d}/activities.json", dependencies=f"{d}/dependencies.json")
resources = client.resources.load(project_id=project.id, source=f"{d}/resources.json")
scenario = client.scenarios.create(project_id=project.id, name="Resource Optimisation Scenario", indirect_cost_per_period=1500)
run = client.optimisation.run(scenario_id=scenario.id, objective="minimise_project_cost",
                              constraints=["activity_precedence", "crew_availability", "equipment_capacity", "material_availability"])
result = run.wait()
print(result.status)
print(result.summary)
print("starts:", result.data["starts"], "| cost:", {k: v for k, v in result.data["cost"].items() if k != "note"})
print("provenance key:", result.provenance["reproducibility_key"][:16], "| logs:", run.logs()[0].strip())
```

*Verified output (executed at build, 3.14s):*

```text
OPTIMAL
OPTIMAL: makespan 18, total cost 51,300 (time-indexed MILP (HiGHS))
starts: {'MOB': 0, 'EXC': 2, 'PIPE': 10, 'BASE': 7, 'PUMP': 10, 'TEST': 16} | cost: {'direct': 0.0, 'resource': 24300.0, 'indirect': 27000.0, 'total': 51300.0}
provenance key: e157ffb2b656eefb | logs: 0.000s RCPSP with 6 activities, resources ['crew', 'excavator'], 0 material releases
```

The proven-optimal plan takes 18 days against a CPM length of 16 (see the API run below). The single excavator must
finish excavation before pipe-laying can use it, and the crew pool of 3 cannot run base slab and pipe-laying at full
strength together. Cost = resource cost 24,300 + indirect 18 × 1,500 = 51,300. Every number traces back to an input
you can inspect.

### 20.2 The REST API

The base path is `/api/v1/construction`. The router is framework-agnostic. `create_fastapi_app()` mounts it when
FastAPI is installed. Each request is processed in this order:
1. version check;
2. authentication (Bearer API key, stored only as a PBKDF2 hash);
3. token-bucket rate limit (429 with `Retry-After`);
4. RBAC + ABAC authorisation: project membership, classification ≤ clearance, critical-infrastructure clearance,
   residency;
5. TOTP MFA for sensitive actions such as approvals;
6. validation, idempotency, execution;
7. a hash-chained audit entry;
8. events and signed webhooks.

Cross-tenant reads return the same 404 as a missing object, so they cannot be used to probe for existence.
Specified-but-unbuilt endpoints return 501, never placeholders.

```python
from quflow_construction.platform.api import ConstructionAPI, BASE
from quflow_construction.platform.security import User, totp
api = ConstructionAPI()
k_admin = api.add_user(User("admin", "acme", {"admin"}, clearance="restricted", totp_secret=b"A" * 20))
k_eng = api.add_user(User("eng", "acme", {"engineer"}, totp_secret=b"E" * 20))
k_other = api.add_user(User("rival", "other-co", {"admin"}))
H = lambda k, **x: {"Authorization": f"Bearer {k}", **x}
st, p, _ = api.handle("POST", BASE + "/projects", {"name": "Bridge 7"}, H(k_admin, **{"Idempotency-Key": "k1"}))
print("create:", st, p["id"], "| replay:", api.handle("POST", BASE + "/projects", {"name": "Bridge 7"}, H(k_admin, **{"Idempotency-Key": "k1"}))[1]["id"])
print("other tenant reads it:", api.handle("GET", BASE + f"/projects/{p['id']}", headers=H(k_other))[0])
print("unauthenticated:", api.handle("GET", BASE + "/projects")[0], "| bad version:", api.handle("GET", BASE + "/projects", headers=H(k_admin, **{"X-API-Version": "9"}))[0])
_, sm, _ = api.handle("POST", BASE + "/structural-models", {"project_id": p["id"], "name": "deck model"}, H(k_admin))
_, ap, _ = api.handle("POST", BASE + "/approvals", {"subject_kind": "structural-models", "subject_id": sm["id"], "summary": "IFC issue"}, H(k_eng))
url = BASE + f"/approvals/{ap['id']}/decide"
print("decide without MFA:", api.handle("POST", url, {"decision": "approved"}, H(k_admin))[1]["error"]["message"])
print("decide own request:", api.handle("POST", url, {"decision": "approved"}, H(k_eng, **{"X-MFA-Code": totp(b"E" * 20)}))[1]["error"]["code"])
st, dec, _ = api.handle("POST", url, {"decision": "approved"}, H(k_admin, **{"X-MFA-Code": totp(b"A" * 20)}))
print("decide with MFA:", st, dec["state"], "| edit approved model:", api.handle("PATCH", BASE + f"/structural-models/{sm['id']}", {"name": "x"}, H(k_admin))[1]["error"]["code"])
spec = {"activities": json.load(open(f"{d}/activities.json")), "dependencies": json.load(open(f"{d}/dependencies.json"))}
st, run_, _ = api.handle("POST", BASE + "/runs", {"kind": "schedule.analyse", "params": spec}, H(k_admin))
api.jobs.drain()
print("run:", st, api.handle("GET", BASE + f"/runs/{run_['id']}/results", headers=H(k_admin))[1]["result"]["summary"])
print("events:", [e["type"] for e in api.handle("GET", BASE + "/events", headers=H(k_admin))[1]["items"]][-6:])
print("audit chain:", api.handle("GET", BASE + "/audit-events", headers=H(k_admin))[1]["chain_valid"])
print("501:", api.handle("POST", BASE + "/structural-models/x/solve", {}, H(k_admin))[0])
```

*Verified output (executed at build, 4.30s):*

```text
create: 201 pro_000001 | replay: pro_000001
other tenant reads it: 404
unauthenticated: 401 | bad version: 400
decide without MFA: approvals:decide requires multi-factor authentication
decide own request: APPROVAL_REQUIRED
decide with MFA: 200 approved | edit approved model: APPROVAL_REQUIRED
run: 202 finish 16; critical path MOB → EXC → BASE → PUMP → TEST
events: ['structural-models.created', 'approvals.requested', 'approvals.approved', 'job.queued', 'job.started', 'job.succeeded']
audit chain: {'valid': True, 'events': 8, 'head': '67bfca7cfd21ac115884735fb21f0b4a03eab07b8c6fcd5edd4ac44906ab792e'}
501: 501
```

### 20.3 Jobs, webhooks and offline field sync

**Jobs.** Jobs run from a priority queue. Each has a timeout, cancellation and retries with exponential back-off for
retryable failures. Every job records its logs, intermediate results, artefacts and CPU seconds, which give a cost.

**Webhooks.** Each payload is signed with HMAC-SHA256 over `timestamp.body`. Receivers verify the signature and
reject old timestamps (replay protection).

**Field sync.** Teams on intermittent connections record changes offline with Lamport clocks. On merge:
- two devices changing the *same field* without having seen each other's change is a **conflict**, reported for a
  person to resolve;
- non-overlapping edits merge cleanly.

```python
from quflow_construction.platform.services import EventBus, verify_signature, FieldLog, merge
sent = []
bus = EventBus(lambda url, h, body: sent.append((h, body)) or 200)
sub = bus.subscribe("acme", "approvals.*", "https://erp.example/hooks/quflow")
bus.publish("acme", "approvals.approved", {"id": "app_1"})
h, body = sent[0]
print("signature valid:", verify_signature(sub.secret, body, h["X-QC-Signature"]), "| tampered:",
      verify_signature(sub.secret, body.replace("app_1", "app_2"), h["X-QC-Signature"]))
server = {}
tab_a, tab_b = FieldLog("tablet-foreman"), FieldLog("tablet-inspector")
tab_a.set("pour_L3", "percent", 60); tab_b.set("pour_L3", "percent", 75); tab_b.set("pour_L3", "defects", "honeycombing bay 4")
print(merge(server, tab_a.pending()))
print(merge(server, tab_b.pending()))
```

*Verified output (executed at build, 0.00s):*

```text
signature valid: True | tampered: False
{'applied': [('pour_L3', 'percent')], 'conflicts': []}
{'applied': [('pour_L3', 'defects')], 'conflicts': [{'record': 'pour_L3', 'field': 'percent', 'server': ('tablet-foreman', 60), 'incoming': ('tablet-inspector', 75)}]}
```

### 20.4 Connectors that prove their mapping

A format counts as *supported* only if its semantic mapping is implemented and passes a round trip. Every import
reports what was preserved, transformed and dropped.

**Implemented connectors:**
- IFC (STEP physical file), including storey containment and base quantities;
- BCF 2.1 topics with component GUIDs;
- GeoJSON with CRS checks, and WKT;
- Primavera P6 XER, including the relation types and lags;
- MS Project MSPDI;
- CSV schedules and laboratory CSV.

The rest of the integration matrix is "adapter specified": no compatibility is claimed.

```python
from quflow_construction.platform import connectors as cx
from quflow_construction.scheduling import Activity, Dependency, Network, cpm
els = [{"guid": cx._guid(500 + i), "ifc_class": c, "name": n, "object_type": None, "storey": s, "quantities": {"NetVolume": (v, "m3")}}
       for i, (c, n, s, v) in enumerate([("IFCFOOTING", "F1", "L0", 6.4), ("IFCCOLUMN", "C1", "L1", 0.9), ("IFCSLAB", "S1", "L1", 28.0)])]
back = cx.parse_ifc(cx.write_ifc_minimal(els))
print("IFC round trip preserved:", all(any(e["guid"] == g["guid"] and e["quantities"] == g["quantities"] and e["storey"] == g["storey"]
                                           for g in back["elements"]) for e in els), "| dropped:", back["mapping"]["dropped"][:2])
acts = [Activity("A", 3, "Excavate"), Activity("B", 4.5, "Formwork"), Activity("C", 2, "Pour")]
deps = [Dependency("A", "B", "SS", 1.0), Dependency("B", "C", "FS", 0.5), Dependency("A", "C", "FF", 0)]
ref = cpm(Network(acts, deps)).project_finish
for name, rd in (("XER", cx.read_xer(cx.write_xer(acts, deps))), ("MSPDI", cx.read_mspdi(cx.write_mspdi(acts, deps)))):
    print(f"{name} round trip finish {cpm(Network(rd['activities'], rd['dependencies'])).project_finish} vs {ref}")
print("matrix:", len(cx.matrix()), "rows;", len(cx.matrix("implemented")), "implemented;", [r["source"] for r in cx.matrix("adapter")][:3], "…")
```

*Verified output (executed at build, 0.00s):*

```text
IFC round trip preserved: True | dropped: ['geometry and placement', 'materials']
XER round trip finish 8.0 vs 8.0
MSPDI round trip finish 8.0 vs 8.0
matrix: 17 rows; 6 implemented; ['Revit / Civil 3D API', 'Bentley iTwin / ProjectWise', 'Speckle'] …
```

### 20.5 The CLI

`quflow-construction` has 20 commands:
- **project:** create, list
- **site:** import, analyse
- **data:** validate
- **schedule:** create, analyse, optimise
- **workforce:** allocate
- **equipment:** schedule
- **materials:** forecast, simulate
- **logistics:** optimise
- **bim:** import
- **network:** create, analyse
- **scenario:** run
- **optimisation:** run
- **results:** export
- **report:** generate

State persists in a workspace directory. Output is JSON (default), table or CSV. Exit codes are 0 ok, 1 internal,
2 validation, 3 infeasible, 4 not found and 5 permission. Errors go to stderr as JSON.

```python
import io
from quflow_construction.cli import main, COMMANDS
ws = tempfile.mkdtemp()
def cli(*a):
    out, err = io.StringIO(), io.StringIO()
    code = main(["--workspace", ws, *a], out, err)
    return code, out.getvalue(), err.getvalue()
code, out, _ = cli("project", "create", "--name", "Ring road", "--type", "road_construction", "--country", "Kenya")
pid = json.loads(out)["id"]
open(f"{ws}/acts.csv", "w").write("id,name,duration,predecessors\nA,clear,3,\nB,base,4,A\nC,surface,2,B SS+1\n")
print("validate:", json.loads(cli("data", "validate", "--file", f"{ws}/acts.csv")[1])["valid"])
sid = json.loads(cli("schedule", "create", "--project", pid, "--activities", f"{ws}/acts.csv")[1])["id"]
print("analyse:", json.loads(cli("schedule", "analyse", "--schedule", sid)[1])["summary"])
print("missing schedule exit code:", cli("schedule", "analyse", "--schedule", "nope")[0])
print("table output:\n" + cli("--format", "table", "project", "list")[1])
print(len(COMMANDS), "commands:", ", ".join(COMMANDS[:6]), "…")
```

*Verified output (executed at build, 0.06s):*

```text
validate: True
analyse: finish 7; critical path A → B
missing schedule exit code: 4
table output:
id            name       type             
pro_9e546a8a  Ring road  road_construction

20 commands: project create, project list, site import, data validate, schedule create, schedule analyse …
```

### 20.6 The Studio

`build_studio(StudioContext)` generates one self-contained HTML workspace with 11 sections that share a single project
context, so it is not a set of disconnected dashboards. The sections are:
- Executive Overview and Project Workspace;
- the Scheduling & Planning Lab, with a real SVG Gantt chart, the critical path, histograms against capacity, and risk;
- the Workforce & Equipment and Materials & Logistics centres;
- the Materials Research Lab;
- Site & Digital Twin and the Infrastructure Network Studio, with topology and flows;
- the Optimisation & Simulation Lab, with a Pareto plot and run history;
- the Developer Console and Governance.

A section with no data says what to run. It is never mocked. Text is HTML-escaped.

```python
from quflow_construction.studio import StudioContext, build_studio, SECTIONS
from quflow_construction.platform.domain import h_schedule_analyse
cp = h_schedule_analyse({"activities": json.load(open(f"{d}/activities.json")), "dependencies": json.load(open(f"{d}/dependencies.json"))})
html = build_studio(StudioContext({"id": project.id, "name": "Pump station & rising main"}, cpm=cp,
                                  histograms={"crew": (result.data["histograms"]["crew"], 3)},
                                  pareto=[(97.96, 313), (99.39, 281), (100.81, 248), (102.24, 215), (103.67, 183)],
                                  runs=[{"id": run.id, "kind": "schedule.optimise", "status": result.status, "summary": result.summary}]))
print(len(SECTIONS), "sections:", [t for _, t in SECTIONS][:4], "…", "| HTML", len(html), "chars | critical bars:", html.count('class="crit"'))
```

*Verified output (executed at build, 0.01s):*

```text
11 sections: ['Executive Overview', 'Project Workspace', 'Scheduling & Planning Lab', 'Workforce & Equipment Centre'] … | HTML 9263 chars | critical bars: 5
```

### 20.7 Reference projects

Eight end-to-end reference implementations (§27) run the real engines on clearly labelled synthetic data. They double
as regression tests.

```python
from quflow_construction.reference_projects import ALL
summ = {}
for name, fn in ALL.items():
    r = fn()
    key = {"1 road schedule": lambda r: f"alternatives {r['alternatives']}",
           "2 multi-project equipment": lambda r: f"{r['status']} cost {r['objective']:.0f}, excluded {list(r['excluded_for_safety'])}",
           "3 concrete mix": lambda r: f"min-cost {r['cost_vs_carbon']['min_cost'][0]:.2f}/m3 vs min-carbon {r['cost_vs_carbon']['min_carbon'][1]:.0f} kg/m3",
           "4 material delivery": lambda r: f"procurement {r['procurement_status']}, routes {r['delivery_routes']}, P(stockout) {r['stockout_risk']:.2f}",
           "5 site layout": lambda r: f"{r['status']} haul {r['movement_distance']:.0f} vs naive {r['naive_layout_distance']:.0f}",
           "6 water expansion": lambda r: f"{r['status']}: {r['recommended']['alternative']} for {r['recommended']['cost']:,}",
           "7 electricity expansion": lambda r: f"{r['status']}: {r['recommended']['alternative']} for {r['recommended']['cost']:,}",
           "8 integrated": lambda r: f"makespan {r['schedule']['makespan']} (CPM {r['schedule']['unconstrained_finish']}), commissioning flow {r['commissioning_check']['duty_flow_m3s'] * 1000:.0f} L/s"}[name]
    print(f"  {name:<26} {key(r)}")
```

*Verified output (executed at build, 2.38s):*

```text
  1 road schedule            alternatives {'3 crews, asphalt slot day 30': 36, '4 crews, asphalt slot day 30': 36, '4 crews, asphalt slot day 25': 31}
  2 multi-project equipment  OPTIMAL cost 3800, excluded ['EX3', 'CR1']
  3 concrete mix             min-cost 97.74/m3 vs min-carbon 177 kg/m3
  4 material delivery        procurement OPTIMAL, routes [[1], [3, 2]], P(stockout) 0.05
  5 site layout              OPTIMAL haul 3577 vs naive 4185
  6 water expansion          OPTIMAL: ['C1 J1–N1 DN200'] for 180,000
  7 electricity expansion    OPTIMAL: ['new feeder SS–C'] for 900,000
  8 integrated               makespan 23 (CPM 20.0), commissioning flow 68 L/s
```

### 20.8 From SDK to product: MVP, roadmap and commercial packaging

The full 37-part specification is in `quflow-construction/docs/SPECIFICATION.md`. In summary:

* **MVP:** the smallest commercially useful product solves one operational problem, *the right crews, machines and
  materials at the right activities at the right time*. That covers Chapters 3–10, plus the platform, P6/MSP
  exchange, approvals and audit.
* **Build vs integrate vs extend vs postpone.**
  - Build: the ontology, optimisation, scheduling, resources, materials and the API.
  - Integrate: P6/MSP authoring, BIM authoring and viewers, EPANET/OpenDSS for design studies, ERP.
  - Extend through the shared QUFlow platform: jobs, provenance and the solver service.
  - Postpone: the hosted 3D Studio, FE orchestration, gas/heat, and production quantum.
* **Roadmap.** Phase 0 discovery, then the foundation, scheduling and resources, materials and logistics,
  BIM/GIS/site, materials research, networks, and finally scale. Each phase has a validation gate before the next
  starts.
* **Commercial packaging.** Developer & Research, Planning & Scheduling, Workforce & Equipment, Materials &
  Logistics, Materials Research, Network Intelligence and Enterprise. Prices are deliberately **not** set: they must
  come from validated procurement cycles, budgets and competitor pricing. `JobQueue.usage/estimate` measures compute
  consumption for usage-based models.
* **Differentiation.** Developer-first access; cross-domain dependencies that are modelled, not just displayed;
  interoperability with the tools customers already own; explainable optimisation; modular adoption; and designs
  for intermittent connectivity and mixed data maturity common on infrastructure programmes across African markets,
  without assuming any two markets are alike.

**Labs:** use case 20 (labs 951–1000) drives the client workflow, the REST API's security behaviours, jobs and
webhooks, connector round trips, every CLI command, the Studio and the reference projects.

---

*End of the ZQL-41 course. Every output above was produced by executing the SDK when this document was built.*
