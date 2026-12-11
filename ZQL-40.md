# ZQL-40 — Mining Optimization
## Mining Intelligence, Simulation and Optimisation: from Drillholes to Recovered Metal

> **Module:** ZQL-40 | **Level:** Advanced (prerequisites: ZQL-01 mathematics, ZQL-04 optimisation and QUBO, ZQL-06 linear programming and graphs)
> **Built:** 2026-11-26 | **Executed examples in this document:** 80 (every output below is real and was produced when the course was built)
> **SDK:** `quflow_mining` (`quflow-mining-optimization/`, NumPy only; SciPy/HiGHS optional)
> **Companion workbook:** [`Docs/labs/ZQL-40.md`](../labs/ZQL-40.md) — 1,000 executed labs

---

## How to read this course

Every chapter follows the same pattern: **(1)** the mining problem in plain terms, **(2)** the theory with every
formula you need to implement it yourself, **(3)** worked examples executed against the SDK with their real output,
**(4)** failure modes and guardrails, and **(5)** a pointer to the labs that build the same component from scratch.
Run the examples from the repository root:

```bash
pip install numpy
python - <<'EOF'
import sys
sys.path[:0] = ["quflow-mining-optimization"]
import quflow_mining; print(quflow_mining.__version__)
EOF
```

All data in this course is **SYNTHETIC teaching data**: prices, costs, emissions factors and tariffs are scenario
inputs, never forecasts, and no number here describes a real mine.

### Contents

| Part | Chapter | Prompt sections | Labs (use cases) |
|---|---|---|---|
| 0 | Market, product boundary, architecture, guardrails | §1–4, §26, §33 | — |
| 1 | Mining data foundation: units, CRS, evidence, ontology, data quality | §5 | 1 |
| 2 | Exploration and geostatistics: drillholes, variography, kriging, simulation, prospectivity, drill targeting | §6 | 2–5 |
| 3 | Resource models: block models, sub-blocks, solids, import/export, uncertainty, resource vs reserve | §7 | 6 |
| 4 | Mine planning and scheduling: pits, schedules, horizons, stockpiles, stochastic, Lane, underground, economics | §8, §9, §17 | 7–10 |
| 5 | Equipment and haulage: assignment, health, routing, energy, queues, congestion, dispatch | §10, §11 | 11–13 |
| 6 | Mineral processing and blending | §12, §13 | 14–16 |
| 7 | Energy and the environment | §14, §18 | 17 |
| 8 | Simulation, digital twin and integrated mine-to-plant optimisation | §15, §16 | 18, 19 |
| 9 | Machine learning and the quantum research path | §19, §20 | 20 |
| 10 | The platform: SDK, REST, CLI, Studio, integrations, security, reference projects, packaging, roadmap | §21–35 | 20 |

---

## 0.1 The market and the problem

A mine is a chain of coupled decisions. Geologists turn drillholes into a model of where the metal is and how sure we
are; planners choose which blocks to mine and when; dispatchers send trucks between shovels, crushers and dumps;
metallurgists decide how hard to push the plant; energy managers decide when to run pumps and charge batteries;
finance turns all of it into cash flow. Each of these has mature specialist software — mine-planning suites,
fleet-management systems, geological modellers, plant historians — and **QuFlow does not try to replace them**.

What is missing is the layer between them. A schedule that ignores haulage capacity, a blend that treats an estimated
stockpile grade as exact, a plant throughput target that silently costs recovery, or an energy saving that quietly cuts
production: each looks optimal in its own tool and loses value at the interface. QuFlow Mining is a **programmable
decision layer** that:

* represents mining data consistently (ontology, units, CRS, evidence labels),
* solves the core optimisation problems with honest status (exact where exact, bounds and gaps otherwise),
* connects them in a hierarchical mine-to-plant chain where every layer reports its own feasibility,
* simulates operations to test plans before they meet reality,
* and keeps provenance for every result.

## 0.2 Product boundary

| QuFlow builds | QuFlow integrates | QuFlow never does |
|---|---|---|
| ontology, validation, optimisation engines, scenario engine, simulation, SDK/API/CLI/Studio | geological modelling, mine design CAD, fleet management, process control, historians, OEM telemetry | command machinery, classify reserves, claim regulatory compliance, claim quantum advantage |

```python
import sys
sys.path[:0] = ["quflow-mining-optimization"]
import quflow_mining as qm
from quflow_mining.integrated.engine import DECISION_CHAIN
print("SDK version", qm.__version__)
print("The integrated decision chain (Section 16.1):")
for i, (step, module) in enumerate(DECISION_CHAIN, 1):
    print(f"{i:>2}. {step:<30} -> {module}")
```

*Verified output (executed at build, 0.28s):*

```text
SDK version 0.2.0
The integrated decision chain (Section 16.1):
 1. geological model               -> geology (kriging, simulation)
 2. resource and reserve inputs    -> resources (block models, statements)
 3. extraction schedule            -> planning.scheduling / planning.advanced
 4. mining equipment assignment    -> equipment / equipment.operations
 5. haulage allocation             -> haulage (allocate_trucks_lp, truck_dump_allocation)
 6. ore routing                    -> haulage.advanced (routes), planning.horizons (dumps)
 7. stockpile management           -> planning.advanced.stockpile_lp, blending.advanced
 8. processing feed                -> blending
 9. processing performance         -> processing, processing.unit_ops
10. energy consumption             -> energy, energy.systems
11. recovered product              -> processing (mass balance, recovery)
12. economic value                 -> planning.economics, planning.finance
```

## 0.3 Architecture in one picture

```
Studio (/studio)   CLI (quflow mining …)   Python SDK / notebooks   client (sync + async)
       └───────── REST /api/v1/mining: auth · RBAC · tenancy · schemas · pagination · async jobs ─────────┘
                                         │
        integrated engine: decision chain · NSGA-II · ε-constraint · coordination · rolling horizon
                                         │
geology · resources · planning · equipment · haulage · processing · blending · energy · simulation · environment
                                         │
optimisation: LP/MILP (built-in, HiGHS, OR-Tools, plug-ins) · graphs · multi-objective · QUBO research
                                         │
core: units · CRS · ontology · evidence · data quality · provenance/audit · schemas · identifiers
                                         │
integrations: block-model text · GeoJSON · FMS cycles · historian · telemetry · schedule export
```

The core needs only NumPy. Optional engines are discovered at run time:

```python
from quflow_mining.optimisation import available_solvers
from quflow_mining.planning.advanced import solver_table
print("installed:", available_solvers())
for row in solver_table():
    print(f"  {row['solver']:<26} licence={row['licence']:<16} installed={row['installed']}")
```

*Verified output (executed at build, 0.88s):*

```text
installed: {'builtin': True, 'highs': True, 'ortools': False}
  HiGHS                      licence=MIT              installed=True
  OR-Tools (CP-SAT, GLOP)    licence=Apache-2.0       installed=False
  SCIP                       licence=Apache-2.0 (v8+) installed=None
  Pyomo                      licence=BSD-3            installed=None
  CVXPY                      licence=Apache-2.0       installed=None
  Gurobi                     licence=commercial       installed=None
  IBM CPLEX                  licence=commercial       installed=None
  builtin                    licence=this SDK         installed=True
```

## 0.4 Honest status words

Optimisation results in this SDK carry one of these statuses, and the difference matters:

| Status | Meaning | Who may produce it |
|---|---|---|
| `OPTIMAL` | proven optimal (gap 0) | exact methods only: min-cut pit, finished branch-and-bound, simplex |
| `FEASIBLE` | feasible with a valid bound; gap reported | B&B stopped early |
| `HEURISTIC` | feasible, no optimality claim | greedy, annealing, NSGA-II, bench–phase |
| `NO_SOLUTION_FOUND` | the heuristic failed — **not** proof of infeasibility | heuristics |
| `INFEASIBLE` | proven infeasible | exact methods only |

Feasibility itself has five dimensions — **mathematical, engineering, operational, geotechnical, commercial** — and
anything the model cannot judge is reported `NOT_ASSESSED`, never `PASS`.

## 0.5 Evidence labels

```python
from quflow_mining.core import Evidence
for e in Evidence:
    print(f"{e.name:<22} {e.value}")
```

*Verified output (executed at build, 0.00s):*

```text
OBSERVED               observed: measured directly (assay, survey, telemetry, weighbridge)
INTERPOLATED           interpolated: estimated from observations by a stated method (kriging, IDW)
SIMULATED_REALISATION  simulated realisation: one equally-probable conditional simulation
PREDICTED              predicted: machine-learning output with a stated applicability domain
INTERPRETED            interpreted: a qualified professional's interpretation
CALCULATED             calculated: deterministic engineering calculation from stated inputs
SIMULATED              simulated: output of an operational simulation model, not production
OPTIMISED              optimised: solver output; a candidate until reviewed and approved
SYNTHETIC              synthetic: generated teaching/test data, never real mine data
```

A kriged grade is INTERPOLATED, not OBSERVED; one SGS realisation is SIMULATED_REALISATION, not an estimate; a schedule
is OPTIMISED (a candidate) until reviewed; a simulated tonnage is SIMULATED, not production.

## 0.6 The 28 guardrails are enforced in code

Each §33 guardrail maps to the code that enforces it and a test that demonstrates it; the mapping is itself tested.

```python
from quflow_mining.guardrails import GUARDRAILS, check_index
print("index problems:", check_index())
for n, text, sym, test in GUARDRAILS[:8]:
    print(f"{n:>2}. {text[:58]:<58} {sym.split(':')[1]}")
print("   …", len(GUARDRAILS), "guardrails in total")
```

*Verified output (executed at build, 0.13s):*

```text
index problems: []
 1. Optimisation does not produce a safe or executable plan by feasibility_report
 2. Do not replace qualified geological interpretation         classify_domains
 3. Predicted mineralisation is not a resource or reserve      promote_from_optimiser
 4. Do not ignore geological uncertainty                       grade_tonnage_uncertainty
 5. Do not ignore mining precedence                            verify_schedule
 6. Do not ignore geotechnical constraints (reported NOT_ASSES feasibility_report
 7. Mining methods have different constraints                  METHOD_RULES
 8. Haulage respects road capacity and restrictions            road_capacity_check
   … 28 guardrails in total
```

---

# Part 1 — The mining data foundation (§5)

Mining data is heterogeneous (assays, surveys, block models, telemetry, tariffs), spatial (every point lives in some
coordinate reference system), temporal (shifts, periods, maintenance windows) and uncertain. Before any optimisation
the platform must represent it without losing meaning. This part builds that foundation.

## 1.1 Units and dimensional analysis

A grade of 1 % is 10 000 g/t. Mixing them silently produces an answer wrong by four orders of magnitude, so every
quantity crossing a module boundary carries a unit, and conversion is table-driven and dimension-checked:

convert(v, u₁ → u₂) = v · f(u₁) / f(u₂),  allowed only if dim(u₁) = dim(u₂).

Contained metal in troy ounces from tonnes T and grade g (g/t): grams = T · g, so M_oz = T · g / 31.1034768. The SDK
does the conversion through the unit table, so the same call works for %, ppm or oz/t:

```python
from quflow_mining.core import convert, contained_metal, Quantity
from quflow_mining.exceptions import UnitError
print("1 % in g/t      =", convert(1.0, "%", "g/t"))
print("1 Mt @ 1.2 g/t  =", round(contained_metal(1e6, 1.2, "g/t", "oz")), "oz Au")
print("1 kt + 500 t    =", (Quantity(1, "kt") + Quantity(500, "t")))
try:
    convert(1.0, "g/t", "t")
except UnitError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
1 % in g/t      = 10000.0
1 Mt @ 1.2 g/t  = 38581 oz Au
1 kt + 500 t    = 1.5 kt
refused: incompatible dimensions: 'g/t' is grade, 't' is mass
```

## 1.2 Coordinate reference systems

Never assume two datasets share a CRS. Mine grids are usually local systems related to a projected CRS by a rotation,
scale and translation (an affine transform). The SDK refuses spatial joins across CRSs until a transform is registered:

```python
import numpy as np
from quflow_mining.core import CRS, CRSRegistry, AffineGridTransform
from quflow_mining.exceptions import CRSMismatchError
mine, utm = CRS("LOCAL:MINEGRID-A"), CRS("EPSG:32735")
reg = CRSRegistry()
try:
    reg.transform(np.array([[100.0, 200.0, 50.0]]), mine, utm)
except CRSMismatchError as e:
    print("refused:", e)
reg.register(AffineGridTransform(mine, utm, 30.0, 1.0002, 500000, 7000000, 1000))
p = reg.transform(np.array([[100.0, 200.0, 50.0]]), mine, utm)
back = reg.transform(p, utm, mine)
print("projected:", np.round(p, 3), "round trip error:", float(np.abs(back - [[100, 200, 50]]).max()))
```

*Verified output (executed at build, 0.00s):*

```text
refused: no registered transform LOCAL:MINEGRID-A -> EPSG:32735; refusing to guess
projected: [[4.99986600e+05 7.00022325e+06 1.05000000e+03]] round trip error: 0.0
```

## 1.3 The ontology

§5.1 lists about 100 entities across geology, mine planning, equipment, haulage, processing, energy and optimisation.
Each has a typed schema: required fields with their *dimension*, references to other entities, the default evidence
kind, and metadata columns that preserve the source system's own semantics (`source_system`, `source_id`,
`source_attributes`) — so mapping data into the platform never discards what it meant at the source.

```python
from quflow_mining.core.ontology import all_schemas, Entity, EntityStore
sch = all_schemas()
print(len(sch), "entities; e.g. Assay:", sch["Assay"]["required"], "default evidence", sch["Reserve"]["default_evidence"], "for Reserve")
st = EntityStore()
dh = st.add(Entity("Drillhole", {"name": "DH001", "x": 1000.0, "y": 2000.0, "z": 450.0, "total_depth": 220.0,
                                 "crs": "LOCAL:MINEGRID-A"}, {"x": "m", "y": "m", "z": "m", "total_depth": "m"},
                   source_system="acQuire export", source_attributes={"HOLE_TYPE": "DD", "RIG": "R12"}))
bad = Entity("DrillholeInterval", {"name": "i1", "drillhole": dh.id, "depth_from": 12.0, "depth_to": 10.0},
             {"depth_from": "m", "depth_to": "g/t"})
print("validation:", st.validate(bad).counts())
r = Entity("Reserve", {"name": "R", "tonnes": 1e6, "grade": 0.8, "category": "probable", "competent_person": "?"},
           {"tonnes": "t", "grade": "%"}, evidence="PREDICTED")
print("reserve from ML prediction:", st.validate(r).counts())
```

*Verified output (executed at build, 0.01s):*

```text
102 entities; e.g. Assay: {'name': 'str', 'sample': 'ref:Sample', 'analyte': 'str', 'value': 'grade'} default evidence INTERPRETED for Reserve
validation: {'INCONSISTENT_UNIT': 1, 'INVALID_INTERVAL': 1}
reserve from ML prediction: {'RESERVE_FROM_PREDICTION': 1}
```

The schema also generates the database: one PostGIS table per entity with a unit column beside every quantity and a
GiST index on geometry (`docs/ddl.sql`, 112 tables).

## 1.4 Data quality (§5.3)

The checks fall into families. Drillhole checks (missing assays, overlapping or impossible intervals, duplicate samples,
coordinates) live with the drillhole database; operational checks live in `core.data_quality`:

* **telemetry**: unparseable or zone-less timestamps, future timestamps, duplicates, gaps longer than k × the expected
  reporting interval, silent units, readings outside the shift calendar;
* **units**: unknown units, wrong dimension, implausible magnitudes (a "%" column containing 250 is probably ppm);
* **material classification**: ore above cut-off sent to waste, waste sent to the plant (dilution);
* **production reconciliation**: truck-count tonnes vs weightometer vs plant feed;
* **resource-model completeness**.

Production reconciliation deserves the formula. Independent measurements m_k with relative uncertainty u_k combine by
inverse-variance weighting:

m̂ = Σ m_k / σ_k² ÷ Σ 1/σ_k²,  σ̂ = (Σ 1/σ_k²)^−½,  χ² = Σ ((m_k − m̂)/σ_k)² with k − 1 degrees of freedom.

A χ² far above its degrees of freedom says the systems disagree by more than their stated precision — a calibration
problem, not noise.

```python
from datetime import datetime, timedelta, timezone
from quflow_mining.core.data_quality import (validate_telemetry, reconcile_production, validate_material_classes,
                                             validate_units, ShiftCalendar)
t0 = datetime(2026, 3, 2, 6, tzinfo=timezone.utc)
recs = [{"unit": "T01", "ts": (t0 + timedelta(seconds=30 * i)).isoformat(), "speed": 22} for i in range(20)]
recs += [{"unit": "T01", "ts": (t0 + timedelta(minutes=45)).isoformat(), "speed": 3},   # 35-minute gap
         {"unit": "T01", "ts": "2026-03-02 07:00"},                                     # no time zone
         recs[3]]                                                                       # duplicate
rep = validate_telemetry(recs, ["T01", "T02"], 30, now=t0 + timedelta(hours=2), calendar=ShiftCalendar())
print(rep.summary())
rec = reconcile_production({"truck_count": 104_800, "weightometer": 100_200, "plant_feed": 99_600},
                           tolerance=0.03, reference="weightometer",
                           uncertainty={"truck_count": 0.08, "weightometer": 0.01, "plant_feed": 0.015})
print({k: round(v, 4) for k, v in rec["relative_difference"].items()}, "best", round(rec["best_estimate"]),
      "±", round(rec["best_estimate_sigma"]), "chi2", round(rec["chi2"], 2), "dof", rec["dof"])
print(validate_material_classes([1.2, 0.15, 0.48, 0.52], ["dump_N", "crusher", "crusher", "crusher"], 0.5, tolerance=0.03).counts())
print(validate_units({"Cu": ("%", [0.4, 0.6, 2400.0]), "depth": ("g/t", [12.0])}, {"Cu": "grade", "depth": "length"}).counts())
```

*Verified output (executed at build, 0.01s):*

```text
equipment_telemetry: 23 records, 2 errors, 2 warnings {'DUPLICATE_RECORD': 1, 'INVALID_TIMESTAMP': 1, 'MISSING_TELEMETRY': 1, 'TELEMETRY_GAP': 1}
{'truck_count': 0.0459, 'weightometer': 0.0, 'plant_feed': -0.006} best 100061 ± 828 chi2 0.43 dof 2
{'ORE_TO_WASTE': 1, 'WASTE_TO_ORE': 1}
{'IMPLAUSIBLE_MAGNITUDE': 1, 'INCONSISTENT_UNIT': 1}
```

Note what the code does *not* do: it never fills a gap, never re-labels a unit, never "fixes" a misrouted load. It
reports. Repair is a decision for a person who knows the site.

## 1.5 Time: shift calendars, availability windows, time series

Plans live on calendars. Physical availability over a window is

PA = 1 − (planned maintenance + breakdown) / calendar hours,

and overlapping windows for one machine are a data error, not something to average.

```python
from quflow_mining.core.data_quality import AvailabilityWindow, availability, validate_availability, TimeSeries
cal = ShiftCalendar(non_working_dates=("2026-03-04",))
print([p["shift"] + "@" + p["start"][11:16] for p in cal.periods(t0, 3)])
w = [AvailabilityWindow("EX1", t0, t0 + timedelta(hours=9)),
     AvailabilityWindow("EX1", t0 + timedelta(hours=9), t0 + timedelta(hours=12), "planned_maintenance")]
print({k: round(v, 3) for k, v in availability(w, "EX1", t0, t0 + timedelta(hours=12)).items()})
ts = TimeSeries("crusher_feed", "t")
for h in (0, 1, 2, 5):
    ts.append(t0 + timedelta(hours=h), 1800 + 10 * h)
print([(b[0].strftime("%H:%M"), b[1], b[2]) for b in ts.resample_mean(timedelta(hours=1), t0)])
```

*Verified output (executed at build, 0.00s):*

```text
['day@06:00', 'night@18:00', 'day@06:00', 'night@18:00']
{'available': 9.0, 'planned_maintenance': 3.0, 'unaccounted': 0.0, 'physical_availability': 0.75}
[('06:00', 1800.0, 1), ('07:00', 1810.0, 1), ('08:00', 1820.0, 1), ('09:00', nan, 0), ('10:00', nan, 0), ('11:00', 1850.0, 1)]
```

Empty buckets come back as NaN with a count of zero — the series never interpolates over missing data.

**Labs:** use case 1 (labs 1–50) builds unit conversion, fingerprints, interval validation and the audit chain from
first principles.

---

# Part 2 — Exploration analytics and geostatistics (§6)

The product provides computational intelligence for exploration data **without pretending to replace specialist
geological interpretation**. Every output in this part carries an evidence label, and §6.7's boundary is printed with
every target ranking: *a predicted exploration target is not a mineral discovery, resource or reserve*.

## 2.1 Drillholes: validation, desurvey, compositing

A drillhole database has collars (x, y, z, total depth), downhole surveys (depth, azimuth, dip) and sample intervals
(from, to, assays). The classic errors are overlapping intervals, intervals past total depth, duplicate sample ids,
negative assays (detection-limit codes such as −1 entered as values) and missing surveys.

Compositing to a fixed length L uses **length weighting**, and refuses composites with too little sampled length:

ĝ = Σ_i ℓ_i g_i / Σ_i ℓ_i,  accepted only if Σ_i ℓ_i ≥ c_min · L.

A composite is never padded with zero grade — an unsampled gap is unknown, not barren.

```python
import numpy as np
from quflow_mining.geology import (synthetic_deposit, DrillholeDatabase, Interval, composite_table, describe,
                                   experimental_variogram, fit_variogram, ordinary_kriging, simple_kriging,
                                   inverse_distance, cross_validate, VariogramModel)
d = synthetic_deposit(25, seed=0)
db = DrillholeDatabase(d["collars"], d["surveys"], d["intervals"])
print(db.validate(["grade"]).summary())
bad = DrillholeDatabase(d["collars"][:1], d["surveys"][:1],
                        [Interval("DH001", 0, 2, {"grade": 0.4}, sample_id="a"),
                         Interval("DH001", 1.5, 3, {"grade": -1.0}, sample_id="a"),
                         Interval("DH001", 118, 125, {"grade": 0.2}, sample_id="b")])
print(bad.validate(["grade"]).counts())
comp = db.composite("grade", 10.0)
tab = composite_table(db, comp, "grade")
xyz, g = tab[:, :3], tab[:, 3]
print(len(d["intervals"]), "samples ->", len(comp), "10 m composites;", {k: round(v, 3) for k, v in describe(g).items()
                                                                          if k in ("mean", "std", "cv", "skewness")})
```

*Verified output (executed at build, 0.43s):*

```text
drillholes: 1500 records, 0 errors, 0 warnings {}
{'BEYOND_TOTAL_DEPTH': 1, 'DUPLICATE_SAMPLE': 1, 'GAP': 1, 'NEGATIVE_ASSAY': 1, 'OVERLAPPING_INTERVAL': 1}
1500 samples -> 300 10 m composites; {'mean': 0.626, 'std': 0.261, 'cv': 0.416, 'skewness': 0.152}
```

## 2.2 Significant intercepts and grade distributions

An exploration "intercept" is a downhole run above a cut-off, allowing a bounded length of internal dilution, reported
with its length-weighted grade. Missing assays **break** a run rather than counting as ore or waste.

Grade populations are usually right-skewed. Log-normal moments: if ln g ~ N(μ, σ²) then E[g] = exp(μ + σ²/2). The
coefficient of variation CV = σ/μ above ~2 signals mixed populations or a need for domaining; top-cutting (capping) is a
Competent Person's judgement, so the SDK reports its *sensitivity* (metal removed) instead of choosing a cap.

```python
from quflow_mining.geology.analysis import significant_intercepts, grade_distribution
ints = significant_intercepts(db, "grade", 0.8, min_length=6, max_dilution=2)
print(len(ints), "intercepts; best:", max(ints, key=lambda r: r["length"] * r["grade"]))
gd = grade_distribution(g, top_cuts=[np.percentile(g, 99), np.percentile(g, 95)])
print("lognormal fit mean", round(gd["lognormal"]["mean_from_fit"], 3), "vs sample mean", round(gd["mean"], 3))
for t in gd["top_cut_sensitivity"]:
    print(f"  cap {t['cap']:.3f}: metal removed {t['metal_removed_pct']:.2f}% ({t['n_capped']} composites)")
```

*Verified output (executed at build, 0.00s):*

```text
32 intercepts; best: {'hole': 'DH019', 'from': 0.0, 'to': 120.0, 'length': 120.0, 'grade': 1.05182, 'n_samples': 60, 'evidence': 'OBSERVED'}
lognormal fit mean 0.633 vs sample mean 0.626
  cap 1.168: metal removed 0.07% (3 composites)
  cap 1.051: metal removed 0.60% (15 composites)
```

## 2.3 Variography

The semivariogram measures how dissimilar values are as a function of separation h:

γ(h) = 1/(2N(h)) Σ_{pairs at h} (z(x) − z(x + h))².

An experimental variogram is fitted by a positive-definite model; the spherical model with nugget c₀, sill c and range a
is γ(h) = c₀ + c (1.5 h/a − 0.5 (h/a)³) for h ≤ a, and c₀ + c beyond. Directional variograms (azimuth ± tolerance)
reveal anisotropy. The fit here is pair-weighted least squares over a grid of ranges and nugget fractions.

```python
exp = experimental_variogram(xyz, g, 20.0, 14)
m, wsse = fit_variogram(exp, "spherical")
m40, _ = fit_variogram(experimental_variogram(xyz, g, 40.0, 10), "spherical")
print("lags  ", np.round(exp["lag"], 0).tolist())
print("gamma ", np.round(exp["gamma"], 4).tolist())
print("pairs ", exp["pairs"].tolist())
print(f"fitted spherical: nugget {m.nugget:.4f}, sill {m.sill:.4f}, range {m.range:.1f} m (WSSE {wsse:.3g})")
for az in (0, 90):
    e = experimental_variogram(xyz, g, 40.0, 6, azimuth=az)
    print(f"azimuth {az:>3}: gamma", np.round(e["gamma"], 4).tolist())
```

*Verified output (executed at build, 0.11s):*

```text
lags   [67.0, 79.0, 99.0, 123.0, 139.0, 162.0, 182.0, 202.0, 221.0, 240.0, 260.0, 281.0]
gamma  [0.0082, 0.023, 0.0447, 0.0478, 0.0666, 0.0614, 0.0483, 0.0675, 0.1008, 0.0711, 0.088, 0.0842]
pairs  [432, 1152, 1872, 3168, 2016, 1728, 1296, 2880, 3888, 2448, 1728, 2016]
fitted spherical: nugget 0.0000, sill 0.1008, range 371.9 m (WSSE 3.6)
azimuth   0: gamma [0.0282, 0.0546, 0.063, 0.0959, 0.0867]
azimuth  90: gamma [0.0238, 0.0457, 0.0541, 0.0869, 0.0578]
```

## 2.4 Kriging

Ordinary kriging (OK) estimates z*(x₀) = Σ λ_i z(x_i) with Σ λ_i = 1, minimising the estimation variance. With
covariance C(h) = C(0) − γ(h) the system is

[C  1; 1ᵀ 0] [λ; μ] = [c₀; 1],  σ²_OK = C(0) − λᵀc₀ − μ.

Simple kriging (SK) assumes a known mean m and drops the constraint: z* = m + Σ λ_i (z_i − m), C λ = c₀. Properties to
check: kriging is an **exact interpolator** at data points (variance 0 without nugget), weights sum to one (OK), and in
leave-one-out cross-validation the standardised errors z_i = e_i/σ_i should have mean ≈ 0 and variance ≈ 1 when the
variogram is right.

```python
T = np.array([[250.0, 250.0, -60.0], [50.0, 450.0, -30.0]])
ok = ordinary_kriging(xyz, g, T, m, 16)
sk = simple_kriging(xyz, g, T, m, mean=float(g.mean()), max_neighbours=16)
idw = inverse_distance(xyz, g, T, 2.0, 16)
truth = [d["truth"](*p) for p in T]
for i in range(2):
    print(f"target {i}: truth {truth[i]:.3f} | OK {ok.values[i]:.3f} ± {np.sqrt(ok.variance[i]):.3f} | "
          f"SK {sk.values[i]:.3f} | IDW {idw.values[i]:.3f}")
print("exact at a datum:", round(float(ordinary_kriging(xyz, g, xyz[:1], VariogramModel('spherical', 0, m.sill + m.nugget, m.range)).values[0]), 6), "=", round(float(g[0]), 6))
cv_ok = cross_validate(xyz, g, ordinary_kriging, model=m, max_neighbours=16)
cv_idw = cross_validate(xyz, g, inverse_distance, power=2.0, max_neighbours=16)
cv_40 = cross_validate(xyz, g, ordinary_kriging, model=m40, max_neighbours=16)
print("LOO OK :", {k: round(v, 4) for k, v in cv_ok.items()})
print("LOO OK (variogram fitted with 40 m lags):", {k: round(v, 4) for k, v in cv_40.items()})
print("LOO IDW:", {k: round(v, 4) for k, v in cv_idw.items()})
```

*Verified output (executed at build, 0.39s):*

```text
target 0: truth 0.508 | OK 0.489 ± 0.053 | SK 0.490 | IDW 0.493
target 1: truth 0.741 | OK 0.708 ± 0.100 | SK 0.708 | IDW 0.746
exact at a datum: 0.43602 = 0.43602
LOO OK : {'mean_error': 0.002, 'rmse': 0.0587, 'corr': 0.9744, 'mean_z': 0.0101, 'var_z': 0.7682}
LOO OK (variogram fitted with 40 m lags): {'mean_error': -0.0003, 'rmse': 0.0635, 'corr': 0.9701, 'mean_z': -0.0039, 'var_z': 0.0949}
LOO IDW: {'mean_error': 0.0038, 'rmse': 0.0575, 'corr': 0.9754}
```

Read the cross-validation as a check on the *variogram*, not only on the estimate. With 20 m lags the standardised
errors have variance near 1 (the kriging variance is roughly honest); fitted on coarse 40 m lags the model inflates the
nugget, the errors look the same (similar RMSE) but var_z collapses far below 1 — the reported kriging variance would
overstate uncertainty several-fold. IDW has a similar RMSE here but gives no variance at all, which is why it cannot
drive the uncertainty-based tools that follow.

## 2.5 Indicator kriging and order relations

Indicator kriging estimates the local cumulative distribution F(z_k | data) at cut-offs z₁ < … < z_K by kriging the
indicators i(x; z_k) = 1[z(x) ≤ z_k]. Kriged indicators can violate the order relations (F must be non-decreasing in
z_k and lie in [0, 1]); the standard correction clips to [0, 1] and averages an upward and a downward monotone pass. The
SDK reports how many targets needed correction — a large count says the indicator variograms are inconsistent.

```python
from quflow_mining.geology.exploration import indicator_kriging, sequential_indicator_simulation, collocated_cokriging
cuts = [float(np.quantile(g, q)) for q in (0.25, 0.5, 0.75)]
mods = [VariogramModel("spherical", 0.02, 0.17, m.range)] * 3
ik = indicator_kriging(xyz, g, T, cuts, mods)
print("cut-offs", np.round(cuts, 3).tolist(), "| corrections", ik["order_relation_corrections"])
for i in range(2):
    print(f"target {i}: P(z > cutoff) =", np.round(ik["p_above"][i], 3).tolist())
```

*Verified output (executed at build, 0.01s):*

```text
cut-offs [0.436, 0.62, 0.82] | corrections 1
target 0: P(z > cutoff) = [0.966, 0.0, 0.0]
target 1: P(z > cutoff) = [1.0, 0.95, 0.081]
```

## 2.6 Conditional simulation: SGS and SIS

Kriging is smooth: it reproduces neither the histogram nor the variogram, so it understates the spread of tonnage
above a cut-off. **Sequential Gaussian simulation** transforms data to normal scores, visits targets on a random path,
draws each value from N(SK estimate, SK variance), adds it to the conditioning set, and back-transforms. Each
realisation is one equally probable outcome; the ensemble carries the uncertainty. **Sequential indicator simulation**
does the same for categories (e.g. mineralised / not), drawing from the kriged probability.

```python
from quflow_mining.geology import NormalScore, sequential_gaussian_simulation, probability_above
ns = NormalScore.fit(g)
grid = np.array([[x, y, -60.0] for x in np.linspace(20, 480, 8) for y in np.linspace(20, 480, 8)])
sims, meta = sequential_gaussian_simulation(xyz, g, grid, VariogramModel("spherical", 0.05, 0.95, m.range), 20, seed=1)
p = probability_above(sims, 1.0)
print("realisations", sims.shape, "| mean of realisation means", round(float(sims.mean()), 3), "vs data", round(float(g.mean()), 3))
print("P(grade > 1.0) over the grid: min", round(float(p.min()), 2), "max", round(float(p.max()), 2),
      "| cells with P > 0.8:", int((p > 0.8).sum()))
cat = (g > np.median(g)).astype(int)
sis, info = sequential_indicator_simulation(xyz, cat, grid, VariogramModel("spherical", 0.02, 0.23, m.range), 5, seed=2)
print("SIS proportions per realisation", np.round(info["realised_proportions"], 2).tolist(), "global", info["global_proportion"])
```

*Verified output (executed at build, 1.02s):*

```text
realisations (20, 64) | mean of realisation means 0.648 vs data 0.626
P(grade > 1.0) over the grid: min 0.0 max 0.9 | cells with P > 0.8: 1
SIS proportions per realisation [0.55, 0.47, 0.53, 0.48, 0.5] global 0.5
```

## 2.7 Co-kriging with a dense secondary variable

When a cheap secondary variable (a geophysical or geochemical survey) is known everywhere but assays are sparse,
collocated co-kriging under **Markov model 1** uses only the secondary value at the target:
C₁₂(h) = ρ C₁₁(h)/C₁₁(0) (standardised). The extra equation adds the correlation ρ; the gain is large when ρ is high
and assays are sparse — exactly the early-exploration situation.

```python
rng = np.random.default_rng(0)
sec = lambda P: np.array([d["truth"](*p) for p in P]) + rng.normal(0, 0.15, len(P))
few = np.arange(0, len(g), 6)
ck = collocated_cokriging(xyz[few], g[few], grid, sec(grid), sec(xyz[few]), m)
ok_few = ordinary_kriging(xyz[few], g[few], grid, m)
truth_grid = np.array([d["truth"](*p) for p in grid])
rmse = lambda e: float(np.sqrt(np.mean((e - truth_grid) ** 2)))
print(f"{len(few)} assays, rho = {ck['rho']:.2f}: RMSE co-kriging {rmse(ck['values']):.3f} vs OK {rmse(ok_few.values):.3f}")
```

*Verified output (executed at build, 0.09s):*

```text
50 assays, rho = 0.86: RMSE co-kriging 0.080 vs OK 0.093
```

## 2.8 Geophysics, geochemistry and alteration

Gridded survey layers (magnetics, gravity, radiometrics, geochemistry, DEM from LiDAR, remote-sensing ratios) carry
their own CRS and are sampled at sample locations by bilinear interpolation — refused if the CRS differs. Alteration
indices from major oxides (wt %):

AI = 100 (MgO + K₂O)/(MgO + K₂O + Na₂O + CaO),  CCPI = 100 (MgO + FeO)/(MgO + FeO + Na₂O + K₂O).

```python
from quflow_mining.core import CRS
from quflow_mining.geology.analysis import SurveyLayer, ishikawa_ai, ccpi, alteration_box, pca, classify_domains
crs = CRS("LOCAL:SYNTHETIC")
gx, gy = np.meshgrid(np.arange(0, 520, 20.0), np.arange(0, 520, 20.0))
mag = SurveyLayer("TMI", "magnetics", crs, (0.0, 0.0), 20.0, np.sin(gx / 120) + np.cos(gy / 90))
vals = mag.sample(xyz[:, :2], crs)
print("magnetics sampled at composites: corr with grade", round(float(np.corrcoef(vals, g)[0, 1]), 3))
ai, cc = ishikawa_ai([6.1, 0.8], [3.0, 0.4], [0.4, 3.9], [0.6, 7.5]), ccpi([6.1, 0.8], [9.0, 2.0], [0.4, 3.9], [3.0, 0.4])
print("AI", np.round(ai, 1).tolist(), "CCPI", np.round(cc, 1).tolist(), alteration_box(ai, cc))
X = np.c_[g, vals, xyz[:, 2]]
print("PCA explained variance", np.round(pca(X, 2)["explained_variance_ratio"], 3).tolist())
dom = classify_domains(xyz, np.c_[g, vals], 2, smooth_neighbours=4)
print("domain sizes", np.bincount(dom["labels"]).tolist(), "-", dom["status"])
```

*Verified output (executed at build, 0.02s):*

```text
magnetics sampled at composites: corr with grade -0.523
AI [90.1, 9.5] CCPI [81.6, 39.4] ['chlorite-pyrite-sericite (hydrothermal, proximal)', 'outside box (check data)']
PCA explained variance [0.51, 0.333]
domain sizes [186, 114] - statistical domains — require geological review before use in estimation
```

## 2.9 Machine learning without spatial leakage

Nearby samples are correlated. If a random split puts a sample in the test set and its neighbour 10 m away in the
training set, the model "predicts" it by memorising the neighbour, and the score is optimistic. **Spatial-block
cross-validation** holds out whole blocks of space. The SDK reports both scores and their gap; the spatial one is the
reported one.

```python
from quflow_mining.geology.exploration import prospectivity_model
from quflow_mining.machine_learning import Ridge
from quflow_mining.machine_learning.trees import RandomForestRegressor
y = (g > np.quantile(g, 0.7)).astype(float)
F = np.c_[vals, xyz[:, 2], xyz[:, :2] / 500]
for name, fac in (("ridge", lambda: Ridge(1.0)), ("random forest", lambda: RandomForestRegressor(40, 5, seed=0))):
    pm = prospectivity_model(xyz[:, :2], F, y, fac, 150.0, 5, 0)
    print(f"{name:<14} spatial-CV acc {pm['spatial_cv']['accuracy']:.3f} | random-CV acc {pm['random_cv']['accuracy']:.3f} "
          f"| optimism {pm['optimism_accuracy']:+.3f}")
```

*Verified output (executed at build, 3.17s):*

```text
ridge          spatial-CV acc 0.827 | random-CV acc 0.817 | optimism -0.010
random forest  spatial-CV acc 0.710 | random-CV acc 0.903 | optimism +0.193
```

## 2.10 Drill-target decision support

Targets are compared on several criteria (§6.6), each min–max normalised, weighted, and divided by cost:

* **expected information gain**: reduction of the OK variance around the target if it were drilled (geometry only);
* **P(z > cut-off)**: from a Gaussian approximation N(OK estimate, OK variance);
* **expected resource uplift**: P · tonnes · E[z | z > c], with E[z | z > c] = μ + σ φ(α)/(1 − Φ(α)), α = (c − μ)/σ;
* **spatial coverage**: distance to the nearest existing hole;
* **access**: inaccessible targets are excluded, with the reason, before scoring.

A drilling campaign is then designed greedily: add the accessible target with the largest reduction of mean kriging
variance over the area per unit cost until the budget is spent. Kriging variance depends only on geometry, so the
campaign can be planned before new assays exist — which is also its limitation: it measures coverage, not the
probability of finding ore.

```python
from quflow_mining.geology.exploration import DrillTarget, TargetWeights, rank_drill_targets, optimise_campaign, BOUNDARY
rng = np.random.default_rng(4)
cands = [DrillTarget(f"T{i:02d}", (float(a), float(b), -60.0), cost=float(c), access_ok=i not in (3, 8),
                     access_note="" if i not in (3, 8) else "inside heritage exclusion")
         for i, (a, b, c) in enumerate(zip(rng.uniform(-100, 600, 12), rng.uniform(-100, 600, 12),
                                           rng.uniform(80, 160, 12)))]
r = rank_drill_targets(xyz, g, cands, m, float(np.quantile(g, 0.7)), 2e5, TargetWeights(information=1, p_above=1, uplift=1, coverage=0.5), 80)
for row in r["ranked"][:4]:
    print(f"{row['target']}: P(z>c) {row['p_above_cutoff']:.2f} | info {row['information_gain']:.4f} | "
          f"coverage {row['coverage_m']:.0f} m | cost {row['cost']:.0f} | score/cost {row['score_per_cost']:.4f}")
print("excluded:", r["excluded"])
camp = optimise_campaign(xyz, cands, m, 350, np.array([[x, y, -60.0] for x in np.linspace(-100, 600, 8) for y in np.linspace(-100, 600, 8)]))
print("campaign", camp["selected"], f"spent {camp['spent']:.0f};",
      f"mean kriging variance {camp['mean_variance_before']:.4f} -> {camp['mean_variance_after']:.4f}")
print("boundary:", BOUNDARY[:96], "…")
```

*Verified output (executed at build, 1.17s):*

```text
T02: P(z>c) 0.40 | info 0.0953 | coverage 183 m | cost 120 | score/cost 0.0192
T10: P(z>c) 0.67 | info 0.0254 | coverage 74 m | cost 101 | score/cost 0.0169
T07: P(z>c) 0.98 | info 0.0063 | coverage 35 m | cost 131 | score/cost 0.0157
T04: P(z>c) 0.28 | info 0.0464 | coverage 113 m | cost 108 | score/cost 0.0119
excluded: [{'target': 'T03', 'reason': 'inside heritage exclusion'}, {'target': 'T08', 'reason': 'inside heritage exclusion'}]
campaign ['T02', 'T05', 'T00'] spent 338; mean kriging variance 0.0612 -> 0.0536
boundary: A predicted or ranked exploration target is not a mineral discovery, a mineral resource or a min …
```

The campaign is evaluated over an area larger than the drilled footprint: targets outside the drilled area reduce
kriging variance the most, which is the point of step-out drilling — and also why access exclusions must be applied
first.

**Failure modes.** Fitting a variogram to too few pairs; kriging across a geological boundary without domaining;
treating a single SGS realisation as "the" model; reporting random-split ML accuracy; ranking targets as if they were
discoveries.

**Labs:** use cases 2–5 (labs 51–250): drillhole validation and compositing, variography and kriging from scratch,
conditional simulation, exploration ML and targeting.

---

# Part 3 — Resource models (§7)

QuFlow does **not** rebuild a geological resource-estimation suite. It consumes block models built elsewhere, keeps
their meaning intact, measures their uncertainty and connects them to planning — while guarding the distinction
between exploration results, resources, reserves and operational estimates.

## 3.1 The block model

A regular block model stores, per block, indices (i, j, k), density ρ and grade, plus attributes (rock type, domain,
classification, recovery, costs). With block dimensions dx, dy, dz:

tonnes_b = ρ_b · dx · dy · dz,  metal_b = tonnes_b · g_b (grade as a mass fraction).

The **grade–tonnage curve** T(c) = Σ_{g_b ≥ c} tonnes_b, Ḡ(c) = Σ_{g_b ≥ c} tonnes_b g_b / T(c) is the basic summary of a
deposit's response to cut-off.

```python
from quflow_mining.resources import synthetic_block_model
bm = synthetic_block_model(12, 1, 6, seed=3, n_realisations=25)
print(bm.n, "blocks of", bm.dx, "x", bm.dy, "x", bm.dz, "m; grade unit", bm.grade_unit, "| evidence", bm.evidence.name)
for row in bm.grade_tonnage([0.0, 0.2, 0.4, 0.6]):
    print(f"  cut-off {row['cutoff']:.1f}%: {row['tonnes'] / 1e3:8.1f} kt @ {row['grade']:.3f}%")
print(bm.validate().summary())
```

*Verified output (executed at build, 0.00s):*

```text
72 blocks of 20.0 x 20.0 x 15.0 m; grade unit % | evidence SYNTHETIC
  cut-off 0.0%:   1179.7 kt @ 0.215%
  cut-off 0.2%:    538.2 kt @ 0.386%
  cut-off 0.4%:    202.6 kt @ 0.533%
  cut-off 0.6%:     50.9 kt @ 0.725%
block_model[synthetic(seed=3)]: 72 records, 0 errors, 0 warnings {}
```

## 3.2 Sub-blocks, solids and surfaces

Sub-blocked models resolve contacts with smaller cells. Regularising them to parent cells must conserve tonnes and
metal: parent tonnes = Σ sub-block tonnes, parent grade = tonnage-weighted mean, and the filled fraction of the parent
is kept so a half-filled cell at a contact is not mistaken for a full one.

Wireframe solids (closed triangulated surfaces) flag blocks inside a domain by **ray casting**: a point is inside iff a
ray from it crosses the surface an odd number of times (Möller–Trumbore triangle intersection). An open mesh has no
inside, so the test is refused. Elevation surfaces (topography, pit shells) flag blocks below them by bilinear
interpolation.

```python
import numpy as np
from quflow_mining.resources.integration import regularise_subblocks, box_solid, GridSurface, flag_blocks
xs = np.array([[2.5, 2.5, 2.5], [7.5, 2.5, 2.5], [2.5, 7.5, 2.5], [7.5, 7.5, 2.5], [12.5, 2.5, 2.5]])
sb = regularise_subblocks(xs[:, 0], xs[:, 1], xs[:, 2], [5] * 5, [5] * 5, [5] * 5, [2.7, 2.7, 2.8, 2.8, 3.0],
                          [0.5, 0.7, 0.9, 1.1, 2.0], (10, 10, 10))
print("parent grades", np.round(sb.grade, 4).tolist(), "fill", sb.attributes["fill_fraction"].tolist())
ore = box_solid("ore_domain", (60, 0, 0), (180, 20, 60))
print("closed:", ore.is_closed(), "| volume", ore.volume(), "m3 | blocks inside:", int(flag_blocks(bm, solid=ore, attribute="in_ore").sum()))
topo = GridSurface("topography", (0.0, 0.0), 120.0, np.array([[80.0, 70.0, 60.0], [80.0, 70.0, 60.0]]))
print("blocks below topography:", int(flag_blocks(bm, surface=topo, attribute="below_topo").sum()), "of", bm.n)
```

*Verified output (executed at build, 0.03s):*

```text
parent grades [0.8036, 2.0] fill [0.5, 0.125]
closed: True | volume 144000.0 m3 | blocks inside: 24
blocks below topography: 55 of 72
```

## 3.3 Import and export without losing meaning

Mining applications export block models as text with their own column names (centroid `XC/YC/ZC`, `DENSITY`, a
category code `RESCAT`, an id `IJK`, …). The adapter maps them through a **column dictionary** the user can override,
keeps every unmapped column as an attribute with its definition, maps classification codes explicitly (an unknown code
stops the import instead of becoming "unclassified"), and records source version and fingerprint. Proprietary binary
formats are refused with the reason. Export writes a metadata header so a round trip is verifiable.

```python
from quflow_mining.resources.integration import import_block_csv, export_block_csv, read_export_meta
from quflow_mining.exceptions import IntegrationNotImplemented
csv_text = "XC,YC,ZC,DENSITY,CU,RESCAT,IJK,AU,ROCK\n5,5,5,2.7,0.52,1,100,0.10,PORPH\n15,5,5,2.6,0.31,2,101,0.21,PORPH\n25,5,5,2.65,0.12,3,102,0.05,SKARN\n"
bm2, rec = import_block_csv(csv_text, "datamine_csv", (10, 10, 10), "CU", "%", source_version="RM-2026.2",
                            attribute_definitions={"AU": {"unit": "g/t", "description": "gold assay average"}})
print("ids", list(bm2.ids), "classes", list(bm2.classification), "mapping", rec.class_mapping)
print("kept attributes", rec.unmapped_columns, "| AU unit", rec.attribute_definitions["AU"]["unit"])
meta = read_export_meta(export_block_csv(bm2, rec))
print("export fingerprint matches:", meta["fingerprint"] == bm2.fingerprint(), "| version", meta["version"])
try:
    import_block_csv("model.dm", "datamine_csv", (10, 10, 10), "CU", "%")
except IntegrationNotImplemented as e:
    print("refused:", str(e)[:80], "…")
```

*Verified output (executed at build, 0.00s):*

```text
ids ['100', '101', '102'] classes ['MEASURED', 'INDICATED', 'INFERRED'] mapping {'3': 'INFERRED', '2': 'INDICATED', '1': 'MEASURED'}
kept attributes ['AU', 'ROCK'] | AU unit g/t
export fingerprint matches: True | version RM-2026.2
refused: Datamine binary (.dm) is a proprietary binary format; export to CSV from the sou …
```

## 3.4 Uncertainty (§7.4)

One estimated block model hides uncertainty. Conditional simulations (Part 2) give equally probable realisations;
evaluating the grade–tonnage curve on each gives a distribution of tonnes, grade and metal above each cut-off. Density
uncertainty multiplies tonnes; recovery uncertainty multiplies metal. Alternative geological interpretations (different
domain wireframes of the same data) are a separate source of uncertainty and are compared side by side.

```python
from quflow_mining.resources.integration import grade_tonnage_uncertainty, recovery_uncertainty, compare_interpretations
for row in grade_tonnage_uncertainty(bm, [0.2, 0.4], density_cv=0.03, n_density=8):
    t = [round(x / 1e3, 1) for x in row["tonnes_p10_p50_p90"]]
    mt = [round(x, 1) for x in row["metal_p10_p50_p90"]]
    print(f"cut-off {row['cutoff']}%: tonnes P10/P50/P90 {t} kt | metal {mt} t | {row['n_outcomes']} outcomes")
print(recovery_uncertainty(1500.0, 0.86, 0.04))
c = bm.centroids()
interp = {"narrow": np.where((c[:, 0] > 70) & (c[:, 0] < 170), "ore", "waste"),
          "wide": np.where((c[:, 0] > 40) & (c[:, 0] < 200), "ore", "waste")}
for r in compare_interpretations(bm, interp, ["ore"]):
    print(f"  {r['interpretation']:<7} ore {r['ore_tonnes'] / 1e3:.0f} kt @ {r['grade']:.3f}% metal {r['metal']:.1f} t ({r['metal_vs_first']:+.1%})")
```

*Verified output (executed at build, 0.03s):*

```text
cut-off 0.2%: tonnes P10/P50/P90 [489.1, 529.2, 568.6] kt | metal [2050.1, 2229.0, 2471.7] t | 200 outcomes
cut-off 0.4%: tonnes P10/P50/P90 [186.2, 224.8, 268.5] kt | metal [1132.2, 1306.1, 1655.2] t | 200 outcomes
{'recovered_p10': 1213.0854187303535, 'recovered_p50': 1287.9882238128016, 'recovered_p90': 1366.068375495373, 'assumption': 'recovery ~ truncated normal, independent of grade'}
  narrow  ore 404 kt @ 0.396% metal 1598.0 t (+0.0%)
  wide    ore 800 kt @ 0.295% metal 2359.8 t (+47.7%)
```

## 3.5 Resources, reserves and operational estimates (§7.3)

| Category | Who decides | What the SDK does |
|---|---|---|
| Exploration result | geologist | reports intercepts and statistics |
| Mineral resource (Measured / Indicated / Inferred) | Competent/Qualified Person | carries the classification from the source model |
| Mineral reserve (Proved / Probable) | CP/QP after modifying-factor studies | only via `set_classification` with a QP record, and only from Measured/Indicated |
| Operational estimate | planner | what an optimiser produces: scheduled tonnes by *source* classification |

Inferred material is always reported separately and never added to Measured + Indicated.

```python
from quflow_mining.resources.integration import resource_statement, operational_estimate, promote_from_optimiser
from quflow_mining.resources.block_models import QPRecord
from quflow_mining.core.evidence import ResourceClass
from quflow_mining.exceptions import ClassificationGuardError
st = resource_statement(bm, 0.2)
for r in st["resources"]:
    print(f"  {r['category']:<10} {r['tonnes'] / 1e3:8.1f} kt @ {r['grade']:.3f}%")
print("M+I", round(st["measured_plus_indicated_tonnes"] / 1e3, 1), "kt | status:", st["status"][:60], "…")
oe = operational_estimate(bm, bm.grade >= 0.2, "LOM schedule v3")
print("operational estimate:", {k: round(v["tonnes"] / 1e3, 1) for k, v in oe["by_class"].items()}, "|", oe["warning"])
for attempt in (lambda: promote_from_optimiser(oe),
                lambda: bm.set_classification(bm.classification == "INFERRED", ResourceClass.PROBABLE,
                                              QPRecord("A. Geologist", "MAusIMM 000", "JORC 2012", "2026-11-01", "review"))):
    try:
        attempt()
    except ClassificationGuardError as e:
        print("refused:", str(e)[:90])
```

*Verified output (executed at build, 0.00s):*

```text
  MEASURED        0.0 kt @ 0.000%
  INDICATED     335.9 kt @ 0.335%
  INFERRED      202.2 kt @ 0.471%
M+I 335.9 kt | status: draft — public disclosure requires Competent/Qualified Perso …
operational estimate: {'INDICATED': 335.9, 'INFERRED': 202.2} | schedule includes Inferred material, which cannot be converted to a reserve
refused: an optimisation result cannot classify material as a reserve; use BlockModel.set_classific
refused: only Measured/Indicated resources can be converted to reserves (found ['INFERRED'])
```

**Labs:** use case 6 (labs 251–300): block-model import, validation, grade–tonnage, realisations and the
classification guard.

---

# Part 4 — Mine planning, extraction sequencing and scheduling (§8, §9, §17)

The core question: **what should be extracted, where, when, in what order and subject to which constraints?**
This part goes from block values to the ultimate pit, to pushbacks, to period schedules (exact, heuristic, stochastic),
to tactical horizons, stockpiles, cut-off policy, underground methods and finally cash flow.

## 4.1 Block economic value

For each block the destination is chosen by value. With net smelter return per tonne NSR(g) = g · y · payable ·
(price − selling cost) · (1 − royalty) (grade converted to price units):

v_process = T (NSR − c_proc − c_mine − c_depth),  v_waste = −T (c_waste + c_depth),  v = max(v_process, v_waste).

The **marginal cut-off** is the grade where processing just pays for itself: g_m = c_proc / (NSR per unit grade).

```python
from quflow_mining.core import EconomicAssumptions, commodity
from quflow_mining.resources import synthetic_block_model
cu = commodity("copper", price=4.0)       # USD/lb — a scenario input, not a forecast
econ = EconomicAssumptions(mining_cost=3.0, processing_cost=15.0, discount_rate=0.10)
print("NSR per t at 1 % Cu:", round(cu.net_value_per_tonne_ore(1.0), 2), "USD | marginal cut-off",
      round(cu.breakeven_grade(econ.processing_cost), 4), "%")
bm = synthetic_block_model(12, 1, 6, seed=1)
bv = bm.block_values(cu, econ)
print("blocks", bm.n, "| ore", int(bv["is_ore"].sum()), "| positive value", int((bv["value"] > 0).sum()),
      "| total value if all mined", round(float(bv["value"].sum()) / 1e6, 2), "MUSD")
```

*Verified output (executed at build, 0.00s):*

```text
NSR per t at 1 % Cu: 64.02 USD | marginal cut-off 0.2343 %
blocks 72 | ore 27 | positive value 25 | total value if all mined 0.98 MUSD
```

## 4.2 The ultimate pit: maximum closure

Slope stability is encoded as **precedence**: block b can be mined only if the blocks above it inside the slope cone
are mined. For bench height dz and slope angle α, the horizontal reach per bench is r = dz / tan α, and b depends on each
block of the bench above within distance r (transitivity builds the cone).

The ultimate pit maximises Σ v_b x_b subject to x_b ≤ x_a for every arc — a **maximum closure** problem. Picard (1976)
showed it is a minimum cut: source → b with capacity v_b (v_b > 0), b → sink with −v_b (v_b < 0), infinite capacity on
precedence arcs; the source side of the min cut is the optimal pit. This is exact, so the status is OPTIMAL.
Parametrising price by a revenue factor gives **nested pits**, and the differences between consecutive shells are
candidate **pushbacks**.

```python
import itertools
from quflow_mining.planning import ultimate_pit, nested_pits, pushbacks_from_shells, slope_precedence, closure_violations
pit = ultimate_pit(bm, cu, econ, slope_deg=45)
print(pit.summary())
arcs = slope_precedence(bm, 45)
print("precedence arcs", len(arcs), "| violations in optimal pit:", len(closure_violations(list(pit.selected.nonzero()[0]), arcs)))
small = synthetic_block_model(5, 1, 3, seed=2)
v = small.block_values(cu, econ)["value"]
a = slope_precedence(small)
best = max(sum(v[i] for i in range(small.n) if bits[i]) for bits in itertools.product((0, 1), repeat=small.n)
           if not closure_violations([i for i in range(small.n) if bits[i]], a))
print("brute force over", 2 ** small.n, "subsets:", round(best, 1), "== min cut:", round(ultimate_pit(small, cu, econ).value, 1))
shells = nested_pits(bm, cu, econ, [0.6, 0.8, 1.0, 1.2])
print("nested shells (blocks):", [int(s.selected.sum()) for s in shells],
      "| pushback sizes:", [int(p.sum()) for p in pushbacks_from_shells(shells)])
```

*Verified output (executed at build, 0.29s):*

```text
pit: 30 blocks value=2,873,554 ore=436,122 t waste=67,482 t SR=0.15 [OPTIMAL]
precedence arcs 60 | violations in optimal pit: 0
brute force over 32768 subsets: 340858.5 == min cut: 340858.5
nested shells (blocks): [0, 21, 30, 30] | pushback sizes: [0, 21, 9, 0]
```

## 4.3 Scheduling: the "by" MILP

With y_{b,t} = 1 if block b is mined **by** period t (y_{b,t−1} ≤ y_{b,t}) the discounted value is
Σ_b Σ_t v_b (d_t − d_{t+1}) y_{b,t}, d_t = (1 + r)^−t, which equals Σ_t (V_t − C_t)/(1 + r)^t of §9.3. Constraints:

* precedence y_{b,t} ≤ y_{a,t};
* mining capacity Σ_b T_b (y_{b,t} − y_{b,t−1}) ≤ C^mine_t;
* plant capacity Σ_{b∈ore} T_b (y_{b,t} − y_{b,t−1}) ≤ C^plant_t;
* feed-grade window, linearised: Σ_{ore} T_b (g_b − g_min)(y_{b,t} − y_{b,t−1}) ≥ 0.

Small instances are solved exactly by branch-and-bound; larger ones by a floating-cone greedy heuristic whose quality is
measured against the LP relaxation (a valid upper bound), so the **gap** is always reported. Every schedule passes an
independent verifier that shares no code with the solvers.

```python
from quflow_mining.planning import ScheduleProblem, schedule, schedule_heuristic, lp_upper_bound, verify_schedule, feasibility_report
sub = bm.subset(pit.selected)
sbv = sub.block_values(cu, econ)
p = ScheduleProblem(sub.tonnes, sbv["value"], sbv["is_ore"], sub.grade, slope_precedence(sub), 3,
                    sub.tonnes.sum() / 2.4, max(sub.tonnes[sbv["is_ore"]].sum() / 2.4, 1.0), 0.10)
exact = schedule(p, "milp")
greedy = schedule_heuristic(p)
ub = lp_upper_bound(p)
print(f"MILP    {exact.status.value:<9} NPV {exact.npv / 1e6:.4f} M | gap {exact.gap}")
print(f"greedy  {greedy.status.value:<9} NPV {greedy.npv / 1e6:.4f} M | LP bound {ub / 1e6:.4f} M -> gap {(ub - greedy.npv) / ub:.2%}")
for row in exact.period_table():
    print(f"  period {row['period']}: ore {row['ore_t'] / 1e3:6.1f} kt waste {row['waste_t'] / 1e3:6.1f} kt "
          f"feed grade {row['feed_grade']:.3f}% discounted {row['discounted'] / 1e6:.4f} M")
print("verifier:", verify_schedule(p, exact.period_of)["violations"])
print("MILP stopped at its node limit:", exact.status.value, "with bound", round(exact.bound / 1e6, 4), "M — a proven gap, not an optimality claim")
print("feasibility:", {k: v["status"].value for k, v in feasibility_report(exact).items()})
```

*Verified output (executed at build, 29.36s):*

```text
MILP    OPTIMAL   NPV 2.4655 M | gap 0.0
greedy  HEURISTIC NPV 2.4655 M | LP bound 2.4951 M -> gap 1.19%
  period 1: ore  167.7 kt waste    0.0 kt feed grade 0.406% discounted 1.2178 M
  period 2: ore  167.5 kt waste   17.1 kt feed grade 0.404% discounted 1.0467 M
  period 3: ore  100.8 kt waste   50.4 kt feed grade 0.346% discounted 0.2009 M
verifier: {'precedence': 0, 'mine_capacity': 0, 'plant_capacity': 0, 'min_feed': 0, 'grade': 0}
MILP stopped at its node limit: OPTIMAL with bound 2.4655 M — a proven gap, not an optimality claim
feasibility: {'mathematical': 'PASS', 'engineering': 'NOT_ASSESSED', 'operational': 'NOT_ASSESSED', 'geotechnical': 'NOT_ASSESSED', 'commercial': 'PASS'}
```

Read the statuses carefully. Branch-and-bound hit its node limit, so it returns `FEASIBLE` with a proven gap of about
0.1 % — it does not claim `OPTIMAL`. The greedy schedule happens to reach the same NPV here; its gap is measured against
the LP relaxation, which is a weaker bound than the branch-and-bound bound. Both are verified independently.

The feasibility report is the §9.7 guardrail in action: mathematically feasible and commercially attractive, but
engineering, operational and geotechnical feasibility are `NOT_ASSESSED` until widths, ramps, fleet and a geotechnical
review are supplied. *An economically attractive schedule is not automatically executable.*

## 4.4 Planning horizons and design checks (§8)

Strategic (yearly) schedules are **disaggregated** into tactical sub-periods in a precedence-respecting topological
order with sub-period capacities; anything that does not fit is reported as overflow (the yearly plan was not
achievable at that granularity). Bench–phase sequencing works on (pushback, bench) units with vertical precedence, a
lag to the previous phase and a sinking-rate limit. Solvers rarely model **minimum mining width** or **ramp access**,
so these are separate checks.

```python
import numpy as np
from quflow_mining.planning.horizons import (disaggregate, bench_phase_units, schedule_bench_phase,
                                             min_width_violations, bench_access, equipment_compatibility,
                                             LoadingUnit, compare_plans)
dq = disaggregate(p, exact.period_of, 4)
print("quarterly disaggregation:", dq["status"], "| overflow blocks", len(dq["overflow"]),
      "| precedence violations", len(dq["precedence_violations"]))
print("  Q-table (kt mined):", [round(r["mined_t"] / 1e3, 1) for r in dq["table"]])
print("  overflow means the yearly plan is not achievable quarter by quarter with lumpy blocks — revise it, do not hide it")
c = bm.centroids()
phases = [pit.selected & (c[:, 0] < 120), pit.selected & (c[:, 0] >= 120)]
units = bench_phase_units(bm, phases, bv["value"], bv["is_ore"])
bp = schedule_bench_phase(units, 4, bm.tonnes[pit.selected].sum() / 3, bm.tonnes[pit.selected & bv["is_ore"]].sum() / 3, 0.1,
                          phase_lag=1, max_benches_per_period=2)
print("bench-phase:", bp["completed_units"], "/", bp["n_units"], "units; NPV", round(bp["npv"] / 1e6, 4), "M —", bp["method"])
print("min-width (3 blocks) violations:", len(min_width_violations(bm, pit.selected, 3)))
print(equipment_compatibility(LoadingUnit("PC4000 shovel", 14.0, 30.0), 15.0, 25.0, "ore"))
```

*Verified output (executed at build, 0.01s):*

```text
quarterly disaggregation: FAIL | overflow blocks 5 | precedence violations 0
  Q-table (kt mined): [34.0, 33.5, 33.2, 34.2, 33.5, 33.8, 33.6, 50.3, 50.3, 50.3, 33.6, 0.0]
  overflow means the yearly plan is not achievable quarter by quarter with lumpy blocks — revise it, do not hide it
bench-phase: 11 / 11 units; NPV 2.1474 M — greedy bench–phase sequencing (HEURISTIC)
min-width (3 blocks) violations: 0
{'unit': 'PC4000 shovel', 'status': 'FAIL', 'issues': ['bench 15.0 m exceeds dig height 14.0 m', 'working width 25.0 m below minimum 30.0 m']}
```

## 4.5 Stockpiles as an LP

Mined ore is split by grade band h into direct feed d, stockpile s, reclaim c and reject w, with inventory
I_{t,h} = I_{t−1,h} + s − c ≤ Cap_h, plant capacity Σ(d + c) ≤ P and a feed-grade floor. Reclaiming costs a rehandle
charge and is worth less because it is later (discounting). Grade bands keep the model linear; a single mixed pile
whose grade changes with additions is a bilinear "pooling" problem.

```python
from quflow_mining.planning.advanced import GradeBand, stockpile_lp
bands = [GradeBand("high", 1.0, 62.0), GradeBand("medium", 0.6, 36.0, 4000, 1.5), GradeBand("low", 0.35, 20.0, 6000, 2.0)]
mined = [{"high": 6000, "medium": 3000, "low": 5000}, {"high": 2500, "medium": 4000, "low": 1000},
         {"high": 1000, "medium": 1000, "low": 0}]
r = stockpile_lp(mined, bands, 9000, 15.0, 0.1, grade_min=0.55)
print(r["status"], "verified", r["verified"], "objective", round(r["objective"]))
for row in r["routing"]:
    if row["stockpiled"] > 1 or row["reclaimed"] > 1 or row["rejected"] > 1:
        print(f"  t{row['period']} {row['band']:<6} direct {row['direct']:7.0f} stock {row['stockpiled']:7.0f} "
              f"reclaim {row['reclaimed']:7.0f} reject {row['rejected']:6.0f} inventory {row['inventory']:7.0f}")
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL verified True objective 545276
  t1 medium direct    2200 stock     800 reclaim       0 reject      0 inventory     800
  t1 low    direct     800 stock    4200 reclaim       0 reject      0 inventory    4200
  t2 low    direct    1000 stock       0 reclaim    1500 reject      0 inventory    2700
  t3 medium direct    1000 stock       0 reclaim     800 reject      0 inventory       0
  t3 low    direct      -0 stock       0 reclaim    2700 reject      0 inventory       0
```

## 4.6 Metaheuristics, uncertainty and robustness

For large instances the SDK anneals **block priorities** and decodes them with a serial list scheduler that respects
precedence by construction; every candidate passes the verifier. The same search can optimise the **expected** NPV
over geological realisations (stochastic) or the **CVaR** of the worst α fraction (robust). The value of the stochastic
solution VSS = E[NPV(stochastic schedule)] − E[NPV(deterministic schedule on E-type values)] is reported — and with a
linear objective and fixed destinations it is close to zero, which the SDK says explicitly rather than overselling
stochastic planning.

```python
from quflow_mining.planning.advanced import anneal_schedule, stochastic_comparison
sa = anneal_schedule(p, iterations=800, seed=0)
print(f"annealing: {sa['status']} NPV {sa['expected_npv'] / 1e6:.4f} M vs MILP {exact.npv / 1e6:.4f} M ({sa['expected_npv'] / exact.npv:.1%})")
rng = np.random.default_rng(0)
V = p.values[None, :] * rng.lognormal(0, 0.35, (16, p.n))
sc = stochastic_comparison(p, V, iterations=400)
for k in ("deterministic", "stochastic", "robust_cvar"):
    print(f"  {k:<14} E[NPV] {sc[k]['expected'] / 1e6:.4f} M  P10 {sc[k]['p10'] / 1e6:.4f} M")
print("  VSS", round(sc["vss"] / 1e6, 5), "M —", sc["note"][:80], "…")
```

*Verified output (executed at build, 2.76s):*

```text
annealing: HEURISTIC NPV 2.4286 M vs MILP 2.4655 M (98.5%)
  deterministic  E[NPV] 2.6630 M  P10 2.0702 M
  stochastic     E[NPV] 2.6630 M  P10 2.0702 M
  robust_cvar    E[NPV] 2.6782 M  P10 2.0883 M
  VSS 0.0 M — with a linear objective and fixed destinations E[NPV] of a schedule equals its N …
```

All three are annealing runs, so none is proven optimal; small differences between them (the CVaR run can even show a
slightly higher mean) are search noise. Compare schedules on the same scenarios, with the same seeds, and report the
spread — never one number.

## 4.7 Cut-off grade policy (Lane)

Lane's theory chooses the cut-off for each **fixed quantity of material** Q. Mining Q at cut-off g sends Q_c(g) to the
mill and yields product Q_r(g); the time it takes is set by the binding capacity, T(g) = max(Q/M, Q_c/C, Q_r/R). The
value of that increment is

v(g) = (p − r) y Q_r − c Q_c − m Q − (f + **F**) T(g),  F = δ V,

where V is the NPV of the remaining reserve. **F is the opportunity cost of time**: spending mill time on marginal ore
delays the value still in the ground. Because V depends on the policy, the policy and V are iterated to a fixed point.
The classical result: the cut-off starts well above break-even and falls towards it as the reserve — and V — shrinks.
A good check of any implementation is that the dynamic policy is at least as good as the best *constant* cut-off.

```python
from quflow_mining.planning.advanced import LaneInputs, lane_cutoff, constant_cutoff_npv
tg = {round(x / 100, 4): 1.0e6 for x in np.arange(0.1, 1.6, 0.1)}       # 15 grade bins x 1 Mt (grade as fraction Cu)
inp = LaneInputs(tg, price=5000, recovery=0.9, mine_cost=2.0, process_cost=12.0, refine_cost=0.0, fixed_cost=5e6,
                 mine_cap=5e6, mill_cap=2e6, discount_rate=0.12)
lc = lane_cutoff(inp)
print(f"break-even cut-off {lc['breakeven_cutoff'] * 100:.3f}% | Lane NPV {lc['npv'] / 1e6:.2f} M | life {lc['life_years']:.1f} years")
for row in lc["schedule"]:
    print(f"  year {row['year']}: mean cut-off {row['cutoff'] * 100:.2f}% ore {row['ore_t'] / 1e6:.2f} Mt "
          f"profit {row['profit'] / 1e6:6.1f} M  opportunity cost F {row['opportunity_cost_start'] / 1e6:5.1f} M/yr")
consts = sorted(((constant_cutoff_npv(inp, g), g) for g in tg), reverse=True)[:3]
print("best constant cut-offs:", [(f"{g * 100:.1f}%", round(float(v) / 1e6, 2)) for v, g in consts])
```

*Verified output (executed at build, 0.05s):*

```text
break-even cut-off 0.267% | Lane NPV 227.47 M | life 5.3 years
  year 1: mean cut-off 0.65% ore 2.05 Mt profit   63.0 M  opportunity cost F  27.3 M/yr
  year 2: mean cut-off 0.60% ore 2.00 Mt profit   59.5 M  opportunity cost F  22.7 M/yr
  year 3: mean cut-off 0.54% ore 2.12 Mt profit   60.4 M  opportunity cost F  17.9 M/yr
  year 4: mean cut-off 0.50% ore 1.83 Mt profit   50.9 M  opportunity cost F  12.5 M/yr
  year 5: mean cut-off 0.41% ore 2.18 Mt profit   56.6 M  opportunity cost F   7.4 M/yr
  year 6: mean cut-off 0.40% ore 0.40 Mt profit   10.3 M  opportunity cost F   1.2 M/yr
best constant cut-offs: [('0.5%', 226.16), ('0.6%', 226.04), ('0.4%', 222.93)]
```

The policy beats the best fixed cut-off, and the cut-off declines through the life. (Grade mixing is assumed uniform;
with real spatial sequencing the schedule and the cut-off must be optimised together.)

## 4.8 Underground methods have different constraints (§9.2)

Underground scheduling is development-led: a stope needs its access development first. The rules depend on the
**method**: sublevel open stoping forbids mining adjacent stopes until fill has cured; cut-and-fill mines lifts bottom
up; sublevel caving goes strictly top down; longwall runs one panel at a time; block caving limits draw rate. Further
checks: ore-pass throughput per level, production drilling lead time and rig metres, and backfill plant capacity.

```python
from quflow_mining.planning import Development, Stope, UGCapacities, schedule_underground, verify_underground, METHOD_RULES
from quflow_mining.planning.advanced import UGExtras, check_underground_extras
devs = [Development("decline", 400), Development("L1", 200, ["decline"]), Development("L2", 200, ["decline"])]
stopes = [Stope("S1a", 40000, 2.1, 1, ["L1"], ["S1b"], 20, value=3.2e6), Stope("S1b", 45000, 2.6, 1, ["L1"], ["S1a"], 20, value=4.5e6),
          Stope("S2a", 38000, 1.9, 2, ["L2"], [], 20, value=2.6e6)]
cap = UGCapacities(dev_metres=250, production_t=70000, airflow=50)
for method in ("sublevel_stoping", "sublevel_caving"):
    s_ = schedule_underground(devs, stopes, method, cap, 12)
    v_ = verify_underground(devs, stopes, s_, cap)
    ex = check_underground_extras(stopes, s_, UGExtras({1: 60000, 2: 60000}, 0.3, 20000, 1, 0.37, 30000))
    print(f"{method:<17} stopes {dict((k, (s_.stope_start[k], s_.stope_end[k])) for k in s_.stope_start)} "
          f"verified {v_['feasible']} extra-check violations {sum(len(x) for x in ex['violations'].values())}")
print("rules:", {k: v.notes for k, v in list(METHOD_RULES.items())[:3]})
```

*Verified output (executed at build, 0.00s):*

```text
sublevel_stoping  stopes {'S1b': (4, 4), 'S1a': (6, 6), 'S2a': (5, 5)} verified True extra-check violations 0
sublevel_caving   stopes {'S1b': (4, 4), 'S1a': (5, 5), 'S2a': (6, 6)} verified True extra-check violations 0
rules: {'sublevel_stoping': 'open stopes; paste fill cure before neighbours', 'cut_and_fill': 'horizontal lifts mined upward, filled between lifts', 'room_and_pillar': 'flat-lying; pillars left in place for support'}
```

## 4.9 Economics, scenarios and risk (§17)

Cash flow per period: revenue (payable product × price) − selling (transport, TC/RC) − royalty − operating costs
(mining, processing, fuel, power, labour, converted from local currency at the exchange rate) − capital − tax (on
revenue less costs less straight-line depreciation). NPV = Σ CF_t/(1 + r)^t. A single deterministic NPV is **one
scenario**; the SDK labels it so and provides scenario tables, spider sensitivity and Monte Carlo with correlated
price/FX, recovery, availability, energy price and geological realisations.

```python
from quflow_mining.planning.finance import FinancialAssumptions, PeriodPlan, evaluate, scenarios, spider, monte_carlo
A = FinancialAssumptions(price_usd=9000, fx_local_per_usd=18, mining_cost_local=45, processing_cost_local=180,
                         transport_cost_usd_per_t_product=80, fuel_price_local_per_l=25, diesel_l_per_t_moved=0.4,
                         power_price_local_per_kwh=2.0, kwh_per_t_processed=20, labour_local_per_period=4e8,
                         royalty=0.03, payable=0.96, tc_rc_usd_per_t_product=150, recovery=0.88, discount_rate=0.08,
                         tax_rate=0.28, depreciation_periods=5, capex_usd=[7.5e8])
plan = [PeriodPlan(3e7, 1e7, 0.006)] * 8
r = evaluate(plan, A)
row = r["rows"][1]
print(f"NPV {r['npv'] / 1e6:.0f} MUSD | IRR {r['irr']:.1%} | year-2 cost/t processed {row['cost_per_t_processed']:.2f} USD | "
      f"cost per payable t {row['cost_per_payable_unit']:.0f} USD — {r['label'][:40]}…")
for s in scenarios(plan, A, {"price -15%": {"price_usd": 7650}, "weaker local currency": {"fx_local_per_usd": 21},
                             "recovery 84%": {"recovery": 0.84}}):
    print(f"  {s['scenario']:<22} NPV {s['npv'] / 1e6:7.0f} MUSD")
sp = spider(plan, A, ["price_usd", "processing_cost_local", "recovery"], (0.9, 1.0, 1.1))
print("spider (NPV at 0.9 / 1.0 / 1.1x):", {k: [round(x / 1e6) for x in v] for k, v in sp.items()})
mc = monte_carlo(plan, A, 400, 0, price_vol=0.2, fx_vol=0.1, recovery_sd=0.03, availability_sd=0.05)
print(f"Monte Carlo: P10 {mc['P10'] / 1e6:.0f} | P50 {mc['P50'] / 1e6:.0f} | P90 {mc['P90'] / 1e6:.0f} MUSD | "
      f"P(NPV<0) {mc['prob_npv_negative']:.1%} | deterministic sits at percentile {mc['deterministic_percentile']:.0f}")
```

*Verified output (executed at build, 0.73s):*

```text
NPV 278 MUSD | IRR 23.1% | year-2 cost/t processed 23.61 USD | cost per payable t 5161 USD — ONE SCENARIO under the stated assumption…
  base                   NPV     278 MUSD
  price -15%             NPV     -20 MUSD
  weaker local currency  NPV     418 MUSD
  recovery 84%           NPV     197 MUSD
spider (NPV at 0.9 / 1.0 / 1.1x): {'price_usd': [95, 278, 462], 'processing_cost_local': [320, 278, 237], 'recovery': [100, 278, 457]}
Monte Carlo: P10 -246 | P50 172 | P90 666 MUSD | P(NPV<0) 30.2% | deterministic sits at percentile 61
```

**Labs:** use cases 7–10 (labs 301–500): max closure from scratch, the scheduling MILP, underground methods and
economics.

---

# Part 5 — Equipment and haulage (§10, §11)

Haulage is often the largest single operating cost and the largest diesel consumer in an open pit. Equipment
decisions decide whether a plan is achievable at all. Everything in this part is **decision support**: dispatch
recommendations need a dispatcher's approval, and nothing commands a machine.

## 5.1 Assignment with real rules

Assigning machines to tasks is min Σ c_ij x_ij with each task covered once and each machine used at most once — solved
exactly by the Hungarian algorithm in O(n³). The engineering is in the cost matrix: a pair is **forbidden** (cost ∞) if
the machine is the wrong type, not available, has a maintenance window overlapping the task, or no qualified operator
with enough shift hours remains. Relocation travel adds both time and cost. A second Hungarian stage assigns operators.

```python
from quflow_mining.equipment import Equipment, fleet_size, match_factor, trucks_for_loader
from quflow_mining.equipment.operations import (Task, Operator, AssignmentLog, assign_with_rules, sequence_tasks,
                                                balance_workload, allocate_drill_rigs, DrillPattern, shift_roster,
                                                choose_maintenance_window, time_usage_model)
eq = [Equipment("EX01", "excavator", 32, location="Pit-N", operating_cost_per_h=520),
      Equipment("EX02", "excavator", 32, location="Pit-S", operating_cost_per_h=480, maintenance=[(0, 3)]),
      Equipment("EX03", "excavator", 28, location="Pit-S", operating_cost_per_h=450),
      Equipment("DR01", "drill_rig", 1, location="Pit-N", operating_cost_per_h=260)]
tasks = [Task("dig-bench-1040", "excavator", "Pit-N", 8), Task("dig-bench-1025", "excavator", "Pit-S", 6),
         Task("drill-pattern-77", "drill_rig", "Pit-S", 5)]
ops = [Operator("op-amy", ("excavator",)), Operator("op-ben", ("excavator", "drill_rig"), hours_worked=4),
       Operator("op-cai", ("drill_rig",), hours_worked=9)]
travel = lambda a, b: 0.0 if a == b else 0.75
log = AssignmentLog()
res = assign_with_rules(eq, tasks, ops, travel, relocation_cost_per_h=300, log=log)
for a in res["assignments"]:
    print(f"  {a['task']:<18} <- {a['equipment']} operated by {a['operator']} (relocation {a['relocation_h']} h, cost {a['cost']:.0f})")
print("status", res["status"], "| unstaffed", res["unstaffed_tasks"], "| history EX03:", [h["task"] for h in log.history("EX03")])
```

*Verified output (executed at build, 0.00s):*

```text
  dig-bench-1040     <- EX01 operated by op-amy (relocation 0.0 h, cost 4160)
  dig-bench-1025     <- EX03 operated by op-ben (relocation 0.0 h, cost 2700)
  drill-pattern-77   <- DR01 operated by None (relocation 0.75 h, cost 1720)
status FEASIBLE | unstaffed ['drill-pattern-77'] | history EX03: ['dig-bench-1025']
```

EX02 is skipped because its maintenance window overlaps the task; the drilling task finds no operator with enough shift
hours left, and the SDK says so (`unstaffed`) instead of over-scheduling a person.

## 5.2 Matching, fleet sizing and time usage

**Match factor** MF = (N_trucks · t_load) / (N_loaders · t_cycle): MF < 1 means loaders wait for trucks, MF > 1 means
trucks queue. Trucks needed per loader ≈ t_cycle / t_load. The **time-usage model** splits calendar hours into
scheduled and unscheduled downtime, standby and delays:

PA = (calendar − down)/calendar,  UoA = operating/available,  effective utilisation = (operating − delays)/calendar.

```python
print("trucks per loader", round(trucks_for_loader(30.0, 3.2), 2), "| match factor 8 trucks, 1 loader:",
      round(match_factor(8, 1, 3.2, 30.0), 2))
print("fleet for 3000 t/h:", fleet_size(3000, 220, 30.0, 0.85, 0.80))
print(time_usage_model(720, scheduled_down_h=36, unscheduled_down_h=28, standby_h=55, operating_delay_h=48))
```

*Verified output (executed at build, 0.00s):*

```text
trucks per loader 9.38 | match factor 8 trucks, 1 loader: 0.85
fleet for 3000 t/h: {'trucks': 11, 'tph_per_truck': 299.2, 'fleet_tph': 3291.2, 'spare_capacity': 0.09706666666666663}
{'physical_availability': 0.9111111111111111, 'use_of_availability': 0.9161585365853658, 'effective_utilisation': 0.7680555555555556, 'productive_h': 553}
```

## 5.3 Sequencing, workload, drilling, rosters, maintenance windows

* **Task sequencing**: each task starts when its machine is free and its predecessors are done; tasks that would run past
  the shift are reported.
* **Workload balancing**: the longest-processing-time rule (≤ 4/3 − 1/(3m) of optimal) with the lower bound
  max(Σ loads/m, largest job), so the gap is visible.
* **Drill-rig allocation**: earliest due date first, to the rig that finishes the pattern soonest; lateness reported,
  because blasting waits for drilling.
* **Rosters**: fewest-shifts-first with a rest rule and a consecutive-shift limit; unfilled demand is reported.
* **Maintenance windows**: the start time before the due time that loses the least planned production, using only
  hours with a maintenance crew.

```python
seq = sequence_tasks([Task("drill", "drill_rig", "B1", 4), Task("blast", "support", "B1", 1, ("drill",)),
                      Task("load", "excavator", "B1", 7, ("blast",))], {"drill": "DR01", "blast": "SUP1", "load": "EX01"}, 12)
print("makespan", seq["makespan_h"], "h | overruns", seq["overruns"], "|", [(r["task"], r["start_h"], r["end_h"]) for r in seq["schedule"]])
b = balance_workload({"b1040": 9, "b1025": 7, "b1010": 6, "ramp": 5, "dump": 4, "cleanup": 3}, ["EX01", "EX02", "EX03"])
print("LPT makespan", b["makespan"], "lower bound", round(b["lower_bound"], 2), "gap", f"{b['gap']:.1%}")
d = allocate_drill_rigs([DrillPattern("P77", 420, 12, "1040"), DrillPattern("P78", 600, 8, "1025"),
                         DrillPattern("P79", 300, 18, "1010")], {"DR01": 55, "DR02": 40})
print("drilling late:", d["late"], "max lateness", round(d["max_lateness_h"], 2), "h")
print("roster shortfall:", shift_roster(["a", "b", "c", "d"], ["D1", "N1", "D2", "N2"], {"D1": 2, "N1": 2, "D2": 2, "N2": 2})["shortfall"])
plan_tph = [3200] * 6 + [800] * 4 + [3200] * 14
print("maintenance window:", choose_maintenance_window(4, 20, plan_tph, [True] * 24))
```

*Verified output (executed at build, 0.00s):*

```text
makespan 12.0 h | overruns [] | [('drill', 0.0, 4.0), ('blast', 4.0, 5.0), ('load', 5.0, 12.0)]
LPT makespan 12.0 lower bound 11.33 gap 5.9%
drilling late: ['P78'] max lateness 2.91 h
roster shortfall: {}
maintenance window: {'status': 'RECOMMENDATION', 'start_h': 6, 'end_h': 10, 'lost_t': 3200.0}
```

## 5.4 Equipment health — decision support, never certification

Reliability is modelled with the Weibull distribution R(t) = exp(−(t/η)^β): β < 1 infant mortality, β = 1 random
(exponential), β > 1 wear-out. The conditional probability of failure in the next h hours for a machine of age a is
P = 1 − R(a + h)/R(a); the mean residual life is MRL(a) = ∫_a^∞ R(t) dt / R(a). These are reported with their
validation status — and with the statement that the SDK does not certify that any machine is safe.

```python
from quflow_mining.equipment import weibull_fit, optimal_replacement_interval
from quflow_mining.equipment.operations import ConditionIndicator, condition_status, failure_probability, remaining_useful_life
import numpy as np
rng = np.random.default_rng(1)
fails = 3000 * rng.weibull(2.2, 40)
beta, eta = weibull_fit(fails)
print(f"Weibull fit beta {beta:.2f} eta {eta:.0f} h")
for age in (500, 2500):
    fp = failure_probability(age, 250, beta, eta)
    print(f"  age {age} h: P(fail in next 250 h) {fp['probability']:.3f} — {fp['validation'][:28]}")
print("  MRL at 2500 h:", round(remaining_useful_life(2500, beta, eta)["mean_residual_life_h"]), "h")
print("  replacement interval:", optimal_replacement_interval(beta, eta, 8000, 60000))
cs = condition_status([ConditionIndicator("bearing_vibration_mm_s", 7.6, 4.5, 7.1), ConditionIndicator("oil_Fe_ppm", 38, 50, 90)])
print(cs["overall"], "->", cs["action"], "|", cs["boundary"][:60], "…")
```

*Verified output (executed at build, 0.03s):*

```text
Weibull fit beta 2.07 eta 3310 h
  age 500 h: P(fail in next 250 h) 0.026 — NOT VALIDATED — indicative o
  age 2500 h: P(fail in next 250 h) 0.115 — NOT VALIDATED — indicative o
  MRL at 2500 h: 1435 h
  replacement interval: {'interval_h': 1310.6549631491255, 'cost_rate': 12.078130827495883, 'run_to_failure_rate': 20.465614899214938, 'note': 'PREDICTED from fitted reliability model; validate with maintenance records'}
alarm -> refer to maintenance planner for inspection | Decision support only. This SDK does not certify that any ma …
```

## 5.5 Haul roads as a graph, trucks as physics

A haul network is a directed graph: nodes are loading points, dumps, crushers and intersections; each segment has
length, gradient, rolling resistance, speed limit, direction, closure state, traffic capacity and permitted truck
classes. Truck physics gives each segment its time and energy:

* resisting force F = m g (sin θ + C_rr cos θ), tan θ = grade/100;
* rimpull-limited speed v = P·η_drive / F, capped by the speed limit (P = F·v from §14.5);
* wheel work W = F·d; source energy W/(η_drive·η_engine); diesel = source/10 kWh per litre;
* downhill, W < 0: retarders dissipate it unless the truck regenerates (η_regen).

Routing is then shortest-path on a chosen weight: time, energy, distance, cost, or a weighted combination. A* uses the
admissible heuristic h(n) = |n − goal|/v_max and returns the same optimum as Dijkstra after fewer expansions; the
**exact Pareto set** over (time, energy) shows the real trade-offs; time-dependent routing handles closures by time of
day.

```python
from quflow_mining.haulage import HaulNetwork, Segment, TruckSpec, haul_cycle
from quflow_mining.haulage.advanced import astar, pareto_routes, time_dependent_route
coords = {"Pit": (0, 0, 0), "R1": (900, 0, 100), "R2": (1600, 900, 80), "J": (1800, 0, 100), "Crusher": (2600, 600, 110)}
segs = [Segment("Pit", "R1", 1100, 10.0, 2.0, speed_limit_kmh=40),                   # steep, well-maintained ramp
        Segment("R1", "J", 900, 0.0, 2.0, speed_limit_kmh=20),                        # flat haul past the workshop: 20 km/h
        Segment("J", "Crusher", 1000, 1.0, 2.0, speed_limit_kmh=20),
        Segment("Pit", "R2", 2300, 4.0, 2.5, speed_limit_kmh=60),                     # long gentle ramp, rougher surface
        Segment("R2", "Crusher", 1100, 2.5, 2.5, speed_limit_kmh=60),
        Segment("R1", "R2", 1000, -2.0, closed=True)]                                 # closed for maintenance
net = HaulNetwork(segs)
truck = TruckSpec("T220 (generic)", 160, 220, 1800)
for crit in ("time", "energy", "distance"):
    r = net.route("Pit", "Crusher", truck, True, crit)
    print(f"{crit:<8} {' > '.join(r['path']):<22} {r['time_min']:5.2f} min {r['source_kwh']:6.0f} kWh {r['diesel_l']:5.1f} L — {r['energy_model'][:26]}")
a = astar(net, coords, "Pit", "Crusher", truck, True)
print("A*", a["path"], round(a["time_min"], 2), "min,", a["expanded"], "nodes expanded")
# On power-limited ramps time is proportional to work (t = W / P), so energy and time usually agree; they diverge
# when the low-energy route has low speed limits on flat sections — exactly the trade-off the Pareto set exposes.
print("Pareto (time, energy):", [(" > ".join(f["path"]), round(f["time_min"], 2), round(f["source_kwh"])) for f in pareto_routes(net, "Pit", "Crusher", truck, True)])
closed_early = lambda s, t: 0.0 if s.a == "Pit" and s.b == "R2" and t < 0.5 else 1.0
print("depart 0.0 h with the long ramp closed until 0.5 h:", time_dependent_route(net, "Pit", "Crusher", truck, True, 0.0, closed_early)["path"],
      "| depart 0.6 h:", time_dependent_route(net, "Pit", "Crusher", truck, True, 0.6, closed_early)["path"])
cyc = haul_cycle(net, truck, "Pit", "Crusher", load_min=3.2, dump_min=1.2, queue_load_min=2.0)
print(f"cycle {cyc['cycle_min']:.1f} min -> {cyc['tph']:.0f} t/h per truck, {cyc['l_per_t']:.3f} L/t")
```

*Verified output (executed at build, 0.00s):*

```text
time     Pit > R2 > Crusher      8.30 min    655 kWh  65.5 L — generic engineering approx
energy   Pit > R1 > J > Crusher 11.03 min    575 kWh  57.5 L — generic engineering approx
distance Pit > R1 > J > Crusher 11.03 min    575 kWh  57.5 L — generic engineering approx
A* ['Pit', 'R2', 'Crusher'] 8.3 min, 4 nodes expanded
Pareto (time, energy): [('Pit > R2 > Crusher', 8.3, 655), ('Pit > R1 > J > Crusher', 11.03, 575)]
depart 0.0 h with the long ramp closed until 0.5 h: ['Pit', 'R1', 'J', 'Crusher'] | depart 0.6 h: ['Pit', 'R2', 'Crusher']
cycle 19.1 min -> 691 t/h per truck, 0.298 L/t
```

## 5.6 Queues, congestion and bunching

One loader serving N trucks is the finite-source **machine-interference** queue M/M/1//N: with ρ = λ/μ,
P₀ = [Σ_{n=0}^N N!/(N−n)! ρⁿ]⁻¹, loader utilisation 1 − P₀, throughput μ(1 − P₀). Adding trucks raises output with
diminishing returns as the queue absorbs them. Road congestion follows the BPR function t = t₀(1 + α(v/c)^β); an
unsignalled crossing is an M/D/1 server with W_q = ρs/(2(1 − ρ)); trucks on a single lane cannot overtake, so a slow
truck creates a **platoon**.

```python
from quflow_mining.haulage import finite_source_queue, bpr_travel_time
from quflow_mining.haulage.advanced import single_lane_bunching, intersection_delay
for n in (4, 6, 8, 10, 12):
    q = finite_source_queue(n, 3.2, 26.0)
    print(f"  {n:>2} trucks: loader utilisation {q['loader_utilisation']:.2f} loads/h {q['loads_per_min'] * 60:5.1f} "
          f"queue wait {q['queue_wait_min']:.2f} min")
print("BPR at v/c 0.5, 1.0, 1.3:", [round(bpr_travel_time(10, v, 1.0), 2) for v in (0.5, 1.0, 1.3)])
print("crossing:", intersection_delay(14, 10, 1.0))
bun = single_lane_bunching([0, 2, 4, 6], [18, 12, 12, 12], 0.6)
print("bunching delays (min):", [round(x, 1) for x in bun["delay_min"]], "platooned trucks", bun["platooned_trucks"])
```

*Verified output (executed at build, 0.00s):*

```text
   4 trucks: loader utilisation 0.42 loads/h   7.9 queue wait 1.27 min
   6 trucks: loader utilisation 0.60 loads/h  11.3 queue wait 2.61 min
   8 trucks: loader utilisation 0.76 loads/h  14.2 queue wait 4.59 min
  10 trucks: loader utilisation 0.87 loads/h  16.4 queue wait 7.47 min
  12 trucks: loader utilisation 0.94 loads/h  17.7 queue wait 11.44 min
BPR at v/c 0.5, 1.0, 1.3: [10.09, 11.5, 14.28]
crossing: {'utilisation': 0.4, 'mean_wait_min': 0.33333333333333337, 'status': 'OK'}
bunching delays (min): [0.0, 4.6, 3.2, 1.8] platooned trucks 4
```

## 5.7 Allocation and dispatch

The upper level allocates trucks to shovels with an LP: maximise Σ ρ_s n_s, ρ_s = payload·60/cycle_s, subject to dig
rates, fleet size, plant capacity and a feed-grade window — the duals say what each constraint is worth. A
transportation LP routes each shovel's output to permitted destinations (material rules first). In real time, dispatch
recommends the next shovel for an empty truck by expected time (travel + queue × load time + grade penalty + charging
detour) **after** removing infeasible candidates (exclusion zones, blocked destinations), and explains its choice factor
by factor. Service vehicles (fuel and lube trucks) are routed as a capacitated VRP (Clarke–Wright savings), checked
against the exact optimum on small instances.

```python
from quflow_mining.haulage import allocate_trucks_lp, DispatchCandidate, recommend_dispatch
from quflow_mining.haulage.advanced import truck_dump_allocation, cvrp_savings, cvrp_exact
shovels = {"S1": {"cycle_min": 28, "payload": 220, "dig_tph": 3000, "grade": 0.95, "is_ore": True},
           "S2": {"cycle_min": 34, "payload": 220, "dig_tph": 2800, "grade": 0.45, "is_ore": True},
           "S3": {"cycle_min": 22, "payload": 220, "dig_tph": 3500, "grade": 0.0, "is_ore": False}}
lp, rate = allocate_trucks_lp(shovels, 18, 4200, (0.6, 0.8))
print(lp.status.value, {s: round(lp.values[f"n_{s}"], 2) for s in shovels}, "t/h", round(lp.objective), "| duals",
      {k: round(v, 2) for k, v in lp.duals.items() if abs(v) > 1e-9})
td = truck_dump_allocation({"S1": 2000, "S3": 3000}, {"Crusher": 2500, "DumpN": 2000, "DumpS": 2500},
                           {("S1", "Crusher"): 26, ("S3", "DumpN"): 18, ("S3", "DumpS"): 27, ("S1", "DumpN"): 16},
                           220, allowed={"S1": ["Crusher"], "S3": ["DumpN", "DumpS"]})
print("destinations:", {f"{a}->{b}": round(v) for (a, b), v in td["flows_tph"].items()}, "trucks", round(td["trucks_required"], 2))
rec = recommend_dispatch("T07", [DispatchCandidate("S1", 6.0, 3, 3.2, "ore", 0.95),
                                 DispatchCandidate("S2", 9.0, 0, 3.2, "ore", 0.45),
                                 DispatchCandidate("S4", 4.0, 0, 3.2, "ore", 0.80, exclusion_zone=True)],
                         plant_grade_target=0.7, grade_weight_min_per_unit=10)
print(rec["recommendation"], rec["explanation"]["vs_runner_up"], "| rejected", rec["rejected"], "| approval needed", rec["requires_dispatcher_approval"])
rng = np.random.default_rng(3)
P = rng.uniform(0, 5, (7, 2))
D = np.linalg.norm(P[:, None] - P[None], axis=2)
cv = cvrp_savings(D, [0, 3, 4, 2, 5, 3, 4], 10)
print("fuel-truck routes", cv["routes"], f"distance {cv['distance']:.2f} vs exact {cvrp_exact(D, [0, 3, 4, 2, 5, 3, 4], 10):.2f}")
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL {'S1': 6.24, 'S2': 3.25, 'S3': 5.83} t/h 7700 | duals {'plant': 1.0}
destinations: {'S1->Crusher': 2000, 'S3->DumpN': 2000, 'S3->DumpS': 1000} trucks 8.71
S2 {'shovel': 'S1', 'advantage_by_factor_min': {'travel_min': -3.0, 'expected_wait_min': 9.6, 'grade_penalty_min': 0.0, 'charging_detour_min': 0.0}, 'dominant_factor': 'expected_wait_min'} | rejected [{'shovel': 'S4', 'reason': 'exclusion zone'}] | approval needed True
fuel-truck routes [[2], [1, 4, 3], [5, 6]] distance 16.54 vs exact 16.54
```

## 5.8 Energy-aware haulage

The full drive cycle adds what the steady-state model leaves out: acceleration (½mv² per stop), braking,
auxiliaries, idle time, regeneration, trolley assist and battery state of charge. A trolley line supplies wheel power on
the steepest loaded ramp; a battery truck descending loaded **recharges**; a battery truck that would fall below its
minimum state of charge is flagged for charging. The model states whether it is calibrated.

```python
from quflow_mining.haulage.advanced import drive_cycle, DriveCycleOptions
ramp = [Segment("Pit", "Top", 2000, 9.0, 2.5)]
base = drive_cycle(ramp, truck, True, DriveCycleOptions(idle_min=6))
trol = drive_cycle(ramp, truck, True, DriveCycleOptions(idle_min=6, trolley_segments=(("Pit", "Top"),), trolley_power_kw=4500))
print(f"diesel truck up the ramp: {base['diesel_l']:.1f} L; with trolley assist {trol['diesel_l']:.1f} L "
      f"({trol['trolley_kwh']:.0f} kWh from the line)")
bev = TruckSpec("BEV 220 (generic)", 170, 220, 1800, engine_eff=0.92, regen_eff=0.6, energy_source="battery")
down = drive_cycle([Segment("Top", "Pit", 2000, -9.0, 2.5)], bev, True, DriveCycleOptions(battery_kwh=1400, soc0=0.5))
up = drive_cycle(ramp * 2, bev, True, DriveCycleOptions(battery_kwh=1400, soc0=0.5))
print(f"BEV loaded downhill: SOC 0.50 -> {down['soc_end']:.2f} (regen {down['regen_kwh']:.0f} kWh); "
      f"uphill twice: needs charge = {up['needs_charge']}; model: {up['model']}")
```

*Verified output (executed at build, 0.00s):*

```text
diesel truck up the ramp: 78.3 L; with trolley assist 4.7 L (238 kWh from the line)
BEV loaded downhill: SOC 0.50 -> 0.55 (regen 89 kWh); uphill twice: needs charge = True; model: generic engineering approximation (UNCALIBRATED)
```

**Guardrails.** Routes respect closures, one-way rules, permitted truck classes and road capacity (§33 #8); availability
is computed from maintenance and breakdown data (#9); dispatch never chooses an exclusion zone and never commands a truck
(#21, #27).

**Labs:** use cases 11–13 (labs 501–650): Hungarian assignment, Dijkstra with rimpull physics, the finite-source
queue, dispatch and allocation.

---

# Part 6 — Mineral processing and blending (§12, §13)

The plant turns mined tonnes into saleable product. Its performance depends on what the mine sends it (grade,
hardness, mineralogy, variability) and how hard it is pushed. This part connects the two with process-specific models —
not one generic "recovery" number, and never an unvalidated ML model in place of metallurgy.

## 6.1 Mass balance and recovery

For a two-product separation (concentrate C, tailings T from feed F) with assays f, c, t:

F = C + T,  F f = C c + T t  ⟹  C/F = (f − t)/(c − t),  R = C c /(F f) = c (f − t) / (f (c − t)).

Recovery computed from assays alone is the **two-product formula**; recovery from weighed concentrate is the **actual**
recovery. Metallurgical accounting compares them — a persistent difference is unaccounted metal (sampling bias, losses,
stock changes) and must be investigated, not averaged away. Balances are done on a **dry** basis: dry = wet × (1 −
moisture). Measured flows never close exactly; weighted least squares reconciles them so that A x = 0 holds, and the χ²
statistic says whether the adjustments are consistent with the stated measurement errors.

```python
import numpy as np
from quflow_mining.processing import two_product, check_balance, reconcile
from quflow_mining.processing.unit_ops import Stream, node_balance, metallurgical_accounting
rnd = lambda d, n=4: {k: (round(v, n) if isinstance(v, float) else v) for k, v in d.items()}   # display helper
tp = two_product(0.0095, 0.26, 0.0011)
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in tp.items()})
C = 24000 * tp["mass_yield"]
print("consistent: ", check_balance(24000, C, 24000 - C, 0.0095, 0.26, 0.0011))
print("weighed 812 t of concentrate instead:", check_balance(24000, 812, 23188, 0.0095, 0.26, 0.0011))
nb = node_balance([Stream("feed", 25300, 0.05, 0.0095)], [Stream("concentrate", 900, 0.09, 0.26), Stream("tailings", 23219, 0.0, 0.00066)])
print("dry in/out", round(nb["dry_in"]), round(nb["dry_out"]), "| mass consistent", nb["mass_consistent"], "| metal consistent", nb["metal_consistent"])
acc = metallurgical_accounting(Stream("feed", 24000, 0, 0.0095), Stream("conc", 790, 0, 0.26), Stream("tails", 23210, 0, 0.0011))
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in acc.items()})
A = np.array([[1.0, -1.0, -1.0]])                      # feed = concentrate + tailings
rec = reconcile([24000.0, 830.0, 23400.0], [480.0, 25.0, 470.0], A)
print("reconciled flows", np.round(rec["adjusted"], 1).tolist(), "| adjustments (sigma)", np.round(rec["adjust_sigma"], 2).tolist(),
      "| chi2", round(rec["chi2"], 3), "vs", rec["chi2_crit_95"], "| gross error suspected:", rec["gross_error_suspected"])
```

*Verified output (executed at build, 0.00s):*

```text
{'mass_yield': 0.0324, 'recovery': 0.888, 'enrichment_ratio': 27.3684, 'flags': [], 'evidence': 'CALCULATED'}
consistent:  {'recovery': 0.8879673110934927, 'mass_error': 0.0, 'metal_error': 0.0, 'consistent': True, 'flags': []}
weighed 812 t of concentrate instead: {'recovery': 0.9259649122807018, 'mass_error': 0.0, 'metal_error': 0.03783684210526317, 'consistent': False, 'flags': ['METAL_BALANCE_ERROR']}
dry in/out 24035 24038 | mass consistent True | metal consistent True
{'actual_recovery': 0.9009, 'two_product_recovery': 0.888, 'unaccounted_metal_t': -2.931, 'flags': []}
reconciled flows [24117.3, 829.7, 23287.6] | adjustments (sigma) [0.24, -0.01, -0.24] | chi2 0.117 vs 3.84 | gross error suspected: False
```

## 6.2 Comminution and particle size

Size distributions are summarised by P80 (80 % passing size). Rosin–Rammler: P(d) = 1 − exp(−(d/d₆₃)ⁿ), fitted on
ln(−ln(1 − P)) = n ln d − n ln d₆₃. Bond's law gives the specific energy to grind from F80 to P80 (μm) for work index Wi:

W = 10 Wi (1/√P80 − 1/√F80)  kWh/t,  so throughput at fixed mill power is tph = P_mill / W.

Harder ore (higher Wi) at the same power means less tonnage or a coarser grind — and a coarser grind usually means lower
recovery. That is why "maximise throughput" is not an objective on its own (§33 #12).

```python
from quflow_mining.processing import bond_specific_energy, mill_throughput, p80_for_throughput
from quflow_mining.processing.unit_ops import rosin_rammler, fit_rosin_rammler, p_x, throughput_vs_hardness
d = np.array([20, 45, 75, 106, 150, 212, 300.0])
P = rosin_rammler(d, 130, 1.05) + np.random.default_rng(0).normal(0, 0.004, len(d))
fit = fit_rosin_rammler(d, np.clip(P, 0.001, 0.999))
print(f"Rosin-Rammler fit: d63 {fit['d63']:.1f} um, n {fit['n']:.3f}, P80 {p_x(fit['d63'], fit['n']):.1f} um (rmse {fit['rmse']:.4f})")
print("Bond W (Wi 14, F80 8 mm -> P80 150 um):", round(bond_specific_energy(14, 8000, 150), 2), "kWh/t")
print(mill_throughput(16000, 14, 8000, 150))
print("P80 if pushed to 1300 t/h:", round(p80_for_throughput(16000, 1300, 14, 8000), 1), "um")
for r in throughput_vs_hardness(16000, [11, 14, 17], 8000, 150):
    print(f"  Wi {r['wi_kwh_t']}: {r['specific_energy_kwh_t']:.2f} kWh/t -> {r['tph']:.0f} t/h")
```

*Verified output (executed at build, 0.00s):*

```text
Rosin-Rammler fit: d63 129.2 um, n 1.054, P80 202.9 um (rmse 0.0023)
Bond W (Wi 14, F80 8 mm -> P80 150 um): 9.87 kWh/t
{'specific_energy_kwh_t': 9.865704548738313, 'tph': 1621.7797645324965}
P80 if pushed to 1300 t/h: 101.8 um
  Wi 11: 7.75 kWh/t -> 2064 t/h
  Wi 14: 9.87 kWh/t -> 1622 t/h
  Wi 17: 11.98 kWh/t -> 1336 t/h
```

## 6.3 Classification and separation: partition curves

A classifier (hydrocyclone, screen) sends each size class to the coarse product with probability given by a
**partition curve**. Whiten's form, with corrected cut size d50c, sharpness α and bypass R_f:

E(d) = R_f + (1 − R_f)(e^{αx} − 1)/(e^{αx} + e^α − 2),  x = d/d50c.

Density, magnetic and gravity separators use the **Tromp curve** in the separating property ρ with cut point ρ50 and
Ecart probable Ep = (ρ75 − ρ25)/2; a smaller Ep is a sharper separation and misplaces less material.

```python
from quflow_mining.processing.unit_ops import whiten_partition, classify, tromp_partition, separation, liberation_random
sizes = np.array([20, 45, 75, 106, 150, 212, 300.0])
print("Whiten E(d):", np.round(whiten_partition(sizes, 106, 2.5, 0.25), 3).tolist())
cl = classify([18, 14, 12, 11, 10, 9, 8], sizes, 106, 2.5, 0.25)
print("coarse split", round(cl["coarse_split"], 3), "| circulating-load ratio", round(cl["circulating_load_ratio"], 2), "| balance error", cl["balance_error"])
wash = [{"prop": 2.6, "mass": 40, "grade": 0.004}, {"prop": 2.9, "mass": 25, "grade": 0.02},
        {"prop": 3.3, "mass": 20, "grade": 0.08}, {"prop": 4.0, "mass": 15, "grade": 0.30}]
for ep in (0.03, 0.10, 0.25):
    s = separation(wash, 3.05, ep)
    print(f"  DMS Ep {ep:.2f}: yield {s['yield']:.3f} product grade {s['product_grade']:.4f} recovery {s['recovery']:.3f} misplaced {s['misplaced_mass_fraction']:.3f}")
for ratio in (0.5, 1.0, 1.5, 2.0):
    print(f"  particle/grain size {ratio}: mineral liberation {liberation_random(0.3, ratio)['mineral_liberation']:.3f} (idealised random texture)")
```

*Verified output (executed at build, 0.00s):*

```text
Whiten E(d): [0.288, 0.358, 0.477, 0.625, 0.812, 0.947, 0.993]
coarse split 0.578 | circulating-load ratio 1.37 | balance error 0.0
  DMS Ep 0.03: yield 0.351 product grade 0.1738 recovery 0.903 misplaced 0.001
  DMS Ep 0.10: yield 0.381 product grade 0.1597 recovery 0.900 misplaced 0.055
  DMS Ep 0.25: yield 0.432 product grade 0.1349 recovery 0.861 misplaced 0.186
  particle/grain size 0.5: mineral liberation 1.000 (idealised random texture)
  particle/grain size 1.0: mineral liberation 1.000 (idealised random texture)
  particle/grain size 1.5: mineral liberation 0.057 (idealised random texture)
  particle/grain size 2.0: mineral liberation 0.000 (idealised random texture)
```

## 6.4 Flotation, leaching, SX and EW

First-order flotation in a plug-flow (batch) cell: R(t) = R_max(1 − e^{−kt}); in a bank of n perfectly mixed cells with
total residence τ: R = R_max(1 − (1 + kτ/n)^{−n}). Shrinking-core leaching, reaction control: t/τ = 1 − (1 − X)^{1/3}.
Counter-current solvent extraction with extraction factor E = D·(O/A): fraction unextracted after N stages
φ = (E − 1)/(E^{N+1} − 1) (Kremser). Electrowinning by Faraday's law: m = η I t M/(nF), specific energy = V I t / m.

```python
from quflow_mining.processing import flotation_recovery, flotation_recovery_cstr, fit_first_order, shrinking_core_time, shrinking_core_conversion
from quflow_mining.processing.unit_ops import kremser_stages, electrowinning, coe_clevenger_area, ruth_fit, residence_time_min
tt = np.array([0.5, 1, 2, 4, 8, 16.0])
Rt = np.array([flotation_recovery(x, 0.45, 0.92) for x in tt]) + np.random.default_rng(1).normal(0, 0.004, 6)
print("kinetic fit:", rnd(fit_first_order(tt, Rt), 3))
print("batch 10 min", round(flotation_recovery(10, 0.45, 0.92), 3), "| 6 mixed cells, 10 min total", round(flotation_recovery_cstr(10, 0.45, 0.92, 6), 3),
      "| 1 cell", round(flotation_recovery_cstr(10, 0.45, 0.92, 1), 3))
print("leach to 90 %:", round(shrinking_core_time(0.9, 24.0), 2), "h; conversion after 12 h:", round(shrinking_core_conversion(12, 24.0), 3))
for D in (1.5, 3.0):
    print(f"  SX D={D}, O/A=1, 95 % extraction: {kremser_stages(0.95, D, 1.0)}")
print(" ", kremser_stages(0.95, 0.8, 1.0))
print("EW 32 kA for 24 h:", rnd(electrowinning(32000, 24, 0.92, 2.0), 1))
print("thickener:", {k: round(v, 3) if isinstance(v, float) else v for k, v in coe_clevenger_area(400, 120, 650, 2.2, 3.2).items()})
V = np.array([0.05, 0.10, 0.15, 0.20, 0.25])
rf = ruth_fit(V, 60 * V ** 2 + 12 * V)
print(f"filtration Ruth fit K={rf['K_s_m6']:.1f}, B={rf['B_s_m3']:.1f}; time for 0.4 m3 {rf['time_for'](0.4):.1f} s | "
      f"flotation bank residence {residence_time_min(6 * 160, 1450):.1f} min")
```

*Verified output (executed at build, 0.08s):*

```text
kinetic fit: {'k_per_min': 0.449, 'r_max': 0.921, 'sse': 0.0, 'rmse': 0.003, 'evidence': 'MODEL FIT to measured batch tests'}
batch 10 min 0.91 | 6 mixed cells, 10 min total 0.888 | 1 cell 0.753
leach to 90 %: 12.86 h; conversion after 12 h: 0.875
  SX D=1.5, O/A=1, 95 % extraction: {'stages': 5, 'extraction_factor': 1.5, 'achieved_extraction': 0.9518796992481203}
  SX D=3.0, O/A=1, 95 % extraction: {'stages': 3, 'extraction_factor': 3.0, 'achieved_extraction': 0.975}
  {'stages': inf, 'extraction_factor': 0.8, 'note': 'target unreachable: max extraction with E<1 is E'}
EW 32 kA for 24 h: {'metal_kg': 837.6, 'energy_kwh': 1536.0, 'kwh_per_t': 1833.8}
thickener: {'unit_area_m2_per_tph': 3.964, 'area_m2': 1585.496, 'limiting_conc_kg_m3': 120.0, 'evidence': 'MODEL (uncalibrated unless fitted to plant/lab data)'}
filtration Ruth fit K=60.0, B=12.0; time for 0.4 m3 14.4 s | flotation bank residence 33.8 min
```

## 6.5 The plant as a system

A series plant is limited by its tightest stage (capacity × availability). Simulating it with a **recovery model the
user supplies** (labelled MODEL until calibrated) gives concentrate, tailings, energy and water, and checks the mass
balance. Feed variability (grade and hardness) is propagated by Monte Carlo instead of being averaged away.

```python
from quflow_mining.processing import PlantModel, Stage, throughput_recovery_tradeoff
from quflow_mining.processing.unit_ops import feed_variability
plant = PlantModel([Stage("primary crusher", 2200, 0.92, 1.1), Stage("SAG + ball mill", 1250, 0.93, 15.5, 0.5),
                    Stage("flotation", 1500, 0.95, 2.4, 0.4)],
                   lambda g, tph: max(0.0, min(1.0, 0.91 - 0.00018 * max(0.0, tph - 1000))), 0.26)
print("bottleneck:", plant.bottleneck())
sim = plant.simulate(1250, 0.0095, 24)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in sim.items() if k in
       ("tph", "limited_by", "recovery", "concentrate_t", "tailings_grade", "metal_t", "kwh_per_t", "balance_consistent", "evidence")})
for r in throughput_recovery_tradeoff(plant, 0.0095, [900, 1000, 1100, 1160]):
    print(f"  {r['tph']} t/h: recovery {r['recovery']:.3f} metal {r['metal_t']:.1f} t/day limited by {r['limited_by']}")
fv = feed_variability(plant, 0.0095, 0.0015, 14, 1.8, 16000, 8000, 150, n=500)
print("feed variability: t/h P10/P50/P90", [round(x) for x in fv["tph_p10_p50_p90"]], "| corr(hardness, t/h)", round(fv["corr_hardness_tph"], 2))
```

*Verified output (executed at build, 0.01s):*

```text
bottleneck: ('SAG + ball mill', 1162.5)
{'tph': 1162.5, 'limited_by': 'SAG + ball mill', 'recovery': 0.881, 'concentrate_t': 897.857, 'tailings_grade': 0.001, 'metal_t': 233.443, 'kwh_per_t': 19.0, 'balance_consistent': True, 'evidence': 'SIMULATED (steady-state model)'}
  900 t/h: recovery 0.910 metal 186.7 t/day limited by feed
  1000 t/h: recovery 0.910 metal 207.5 t/day limited by feed
  1100 t/h: recovery 0.892 metal 223.7 t/day limited by feed
  1160 t/h: recovery 0.881 metal 233.1 t/day limited by feed
feed variability: t/h P10/P50/P90 [1407, 1641, 1930] | corr(hardness, t/h) -0.98
```

## 6.6 Blending as a linear programme

Blending chooses tonnes x_i from sources i to maximise value subject to quality specifications. Averages are ratios,
but a constraint on an average is **linear** after multiplying through by the total tonnage:

(Σ q_i x_i)/(Σ x_i) ≤ q_max  ⟺  Σ (q_i − q_max) x_i ≤ 0.

The LP's dual values (shadow prices) say what relaxing each specification by one unit is worth — often the most useful
output for a metallurgist negotiating a contaminant limit.

```python
from quflow_mining.blending import OreSource, BlendSpec, optimise_blend, blend_variability, multi_period_blend
src = [OreSource("PitA_high", 6000, 1.10, {"As_ppm": 140, "SiO2_pct": 9}, 14.0, 80.0),
       OreSource("PitB_med", 9000, 0.70, {"As_ppm": 40, "SiO2_pct": 14}, 12.5, 1.5),
       OreSource("LG_stockpile", 7000, 0.45, {"As_ppm": 25, "SiO2_pct": 18}, 11.0, 0.0)]
spec = BlendSpec(12000, grade_min=0.75, contaminant_max={"As_ppm": 90, "SiO2_pct": 15}, hardness_max=13.5, value_per_grade_unit=120)
r, info = optimise_blend(src, spec)
print(r.status.value, {k: round(v) for k, v in r.values.items()}, "| blend grade", round(info["blend_grade"], 3),
      "| contaminants", {k: round(v, 2) for k, v in info["contaminants"].items()})
print("binding:", info["binding"], "| shadow prices:", {k: round(v, 2) for k, v in r.duals.items() if abs(v) > 1e-9})
fr = np.array([r.values[s.name] for s in src]) / 12000
print("blend grade SD (independent sources):", round(blend_variability(src, fr, [0.08, 0.06, 0.07]), 4),
      "| perfectly correlated:", round(blend_variability(src, fr, [0.08, 0.06, 0.07], np.ones((3, 3))), 4))
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL {'PitA_high': 2077, 'PitB_med': 9000, 'LG_stockpile': 923} | blend grade 0.75 | contaminants {'As_ppm': 56.15, 'SiO2_pct': 13.44}
binding: ['tonnage', 'grade_min'] | shadow prices: {'grade_min': -3.08, 'tonnage': 53.08}
blend grade SD (independent sources): 0.0474 | perfectly correlated: 0.0642
```

## 6.7 Integer decisions, uncertainty and variability

Real blends have **logical** constraints: a fixed set-up cost to open a source, a minimum lot if used, at most K
sources, incompatible pairs. These need binaries (MIP): x_i ≤ A_i u_i, x_i ≥ L_i u_i, Σ u_i ≤ K, u_a + u_b ≤ 1.
Grades are uncertain; a deterministic blend that just meets the grade floor misses it about half the time. A
**robust** blend tightens the constraint by z·σ: Σ (g_i − zσ_i − g_min) x_i ≥ 0 (exact for perfectly correlated errors,
conservative otherwise), at a price. Feed **variability** across periods is minimised with split deviation variables.

```python
from quflow_mining.blending.advanced import mip_blend, robust_blend, off_spec_probability, min_variability_plan
m = mip_blend(src, 12000, 0.75, None, 120, {"PitA_high": 20000, "PitB_med": 5000, "LG_stockpile": 2000},
              {"LG_stockpile": 1500}, max_sources=2, contaminant_max={"As_ppm": 90})
print("MIP:", m["status"], "used", m["used_sources"], {k: round(v) for k, v in m["tonnes"].items()}, "value", round(m["objective"]))
sd = {"PitA_high": 0.08, "PitB_med": 0.06, "LG_stockpile": 0.07}
rob = robust_blend(src, sd, 12000, 0.75, 120, z=1.645)
for name, x, val in (("deterministic", r.values, r.objective), ("robust z=1.645", rob["tonnes"], rob["objective"])):
    o = off_spec_probability(src, x, sd, 0.75)
    print(f"  {name:<15} value {val:9.0f} | P(grade < 0.75) {o['p_off_spec']:.3f} | grade SD {o['blend_grade_sd']:.4f}")
mv = min_variability_plan(src, 4, 4000, 0.80)
print("min-variability plan, period grades:", [round(g, 3) for g in mv["period_grades"]])
```

*Verified output (executed at build, 0.02s):*

```text
MIP: OPTIMAL used ['PitA_high', 'PitB_med'] {'PitA_high': 3000, 'PitB_med': 9000, 'LG_stockpile': 0} value 873500
  deterministic   value    900346 | P(grade < 0.75) 0.502 | grade SD 0.0470
  robust z=1.645  value    841746 | P(grade < 0.75) 0.010 | grade SD 0.0480
min-variability plan, period grades: [0.8, 0.8, 0.8, 0.8]
```

## 6.8 Stockpiles are uncertain inventories

A stockpile's grade is an **estimate**: additions mix (perfect-mixing model), and the grade variance shrinks only as
(w₁²σ₁² + w₂²σ₂²) when independent loads are added. Book tonnes drift from reality; a survey combines with the book by
inverse-variance weighting and a z-score flags a discrepancy. Reclaimed material is reported as ESTIMATED, never as a
measured grade (§13.5).

```python
from quflow_mining.blending.advanced import RegisteredStockpile, PileEvent
pile = RegisteredStockpile("LG-East", (1250.0, 830.0), 80000, "low_grade")
pile.add(PileEvent("add", "2026-03-01T06:00:00+00:00", 20000, {"Cu": 0.42, "As_ppm": 30}, {"Cu": 0.05, "As_ppm": 8}))
pile.add(PileEvent("add", "2026-03-03T06:00:00+00:00", 15000, {"Cu": 0.51, "As_ppm": 22}, {"Cu": 0.06, "As_ppm": 6}))
lo, hi = pile.grade_interval("Cu")
print(f"book {pile.tonnes:.0f} t, Cu {pile.composition['Cu']:.3f}% (95 % interval {lo:.3f}-{hi:.3f}), tonnage rel. SD {pile.tonnes_rel_sd:.3f}")
out = pile.reclaim(PileEvent("reclaim", "2026-03-05T06:00:00+00:00", 12000))
print("reclaimed:", out["tonnes"], "t at", {k: round(v, 3) for k, v in out["composition"].items()}, "—", out["evidence"])
print("survey:", {k: (round(v, 2) if isinstance(v, float) else v) for k, v in pile.survey(21400, 0.02, "2026-03-06T00:00:00+00:00").items()})
```

*Verified output (executed at build, 0.00s):*

```text
book 35000 t, Cu 0.459% (95 % interval 0.383-0.534), tonnage rel. SD 0.021
reclaimed: 12000 t at {'As_ppm': 26.571, 'Cu': 0.459} — ESTIMATED (book grade from perfect-mixing; not a measured grade)
survey: {'book_t': 23000.0, 'survey_t': 21400, 'reconciled_t': 22087.87, 'z_score': -2.45, 'flag': 'INVENTORY_DISCREPANCY'}
```

**Guardrails.** Theoretical and measured recovery stay separate (#10), mass balance is never violated silently (#11),
more throughput is not automatically more value (#12), estimated stockpile grades are not treated as exact (§13.5).

**Labs:** use cases 14–16 (labs 651–800): the two-product formula and reconciliation, comminution and flotation,
the blend LP with shadow prices.

---

# Part 7 — Energy and the environment (§14, §18)

Energy in a mine is spread across haulage (diesel), comminution (the largest electrical load), pumping, ventilation,
conveyors and charging. Optimising it is a whole-operation problem — and it must never quietly trade away production,
equipment safety or process stability (§33 #13). Environmental performance belongs *inside* the optimisation as
constraints and objectives, not in a report written afterwards.

## 7.1 Where the energy goes

Energy intensity per system is E/t, with diesel converted at its lower heating value (≈ 10 kWh/L). Operational
emissions are reported by scope with **configurable** factors: Scope 1 = fuel × factor (plus process sources such as
explosives), Scope 2 = purchased electricity × grid factor × (1 − renewable share). No lifecycle (Scope 3) claim is
made.

```python
from quflow_mining.energy import EnergyRecord, energy_intensity, emissions, ILLUSTRATIVE_FACTORS
from quflow_mining.energy.systems import emissions_by_scope
recs = [EnergyRecord("haulage", diesel_l=95_000, tonnes=1.8e6), EnergyRecord("grinding", electricity_kwh=8.6e6, tonnes=6.2e5),
        EnergyRecord("crushing", electricity_kwh=0.9e6, tonnes=6.2e5), EnergyRecord("pumping", electricity_kwh=1.1e6, tonnes=6.2e5),
        EnergyRecord("ventilation", electricity_kwh=0.7e6, tonnes=6.2e5)]
for r in energy_intensity(recs):
    print(f"  {r['system']:<12} {r['energy_kwh'] / 1e6:6.2f} GWh  {r['kwh_per_t']:6.2f} kWh/t  share {r['share_of_total']:.1%}")
print("illustrative factors (replace with your own):", ILLUSTRATIVE_FACTORS)
e = emissions(recs, 2.68, 0.55, renewable_share=0.2)
print({k: (round(v, 1) if isinstance(v, float) else v) for k, v in e.items() if k != "factors"})
print(emissions_by_scope(95_000, 11.3e6, 180, 2.68, 0.55, 0.17, 0.2))
```

*Verified output (executed at build, 0.00s):*

```text
  grinding       8.60 GWh   13.87 kWh/t  share 70.2%
  pumping        1.10 GWh    1.77 kWh/t  share 9.0%
  haulage        0.95 GWh    0.53 kWh/t  share 7.8%
  crushing       0.90 GWh    1.45 kWh/t  share 7.3%
  ventilation    0.70 GWh    1.13 kWh/t  share 5.7%
illustrative factors (replace with your own): {'diesel_kgco2e_per_l': 2.68, 'grid_kgco2e_per_kwh': 0.5}
{'scope1_tco2e': 254.6, 'scope2_tco2e': 4972.0, 'total_tco2e': 5226.6, 'kgco2e_per_t': 1.2, 'boundary': 'operational Scope 1 + Scope 2 only; not a lifecycle footprint'}
{'scope1_fuel_tco2e': 254.60000000000002, 'scope1_other_tco2e': 30.6, 'scope2_electricity_tco2e': 4972.0, 'total_operational_tco2e': 5257.2, 'boundary': 'operational Scope 1 and 2 only; no lifecycle or Scope 3 claim', 'factors': {'diesel_kg_per_l': 2.68, 'grid_kg_per_kwh': 0.55, 'explosives_t_per_t': 0.17, 'hydrogen_kg_per_kg': 0.0}}
```

## 7.2 Systems: fans, pumps, conveyors, mills

* **Fans** follow the affinity laws: Q ∝ N, pressure ∝ N², power ∝ N³ — running at 70 % airflow needs 34 % of the
  power. Ventilation-on-demand slows fans when headings are idle, never below the minimum airflow set by the ventilation
  engineer or regulator.
* **Pumps**: hydraulic power P = ρ g Q H / η.
* **Conveyors** (simplified resistance model): P = [f L g (2 m_belt + m_load) v + m_load g H v]/η with
  m_load = (t/h)/(3.6 v). A downhill conveyor can **regenerate**.
* **Mills**: Bond energy (Part 6) ties hardness and grind size to kWh/t.

```python
import numpy as np
from quflow_mining.energy.systems import fan_affinity, ventilation_on_demand, pump_power_kw, conveyor_power_kw, grinding_energy_table
print("fan at 70 % speed:", fan_affinity(0.7, 900))
vod = ventilation_on_demand(900, [1.0] * 14 + [0.3] * 10, min_ratio=0.4)
print(f"ventilation on demand: {vod['saving_kwh']:.0f} kWh/day saved ({vod['saving_frac']:.1%}) — {vod['note'][:60]}…")
print("dewatering pump 400 m3/h, 220 m head, eta 0.72:", round(pump_power_kw(400, 220, 0.72)), "kW")
for lift in (60, 0, -120):
    c = conveyor_power_kw(2500, lift, 3000, 4.5, 75)
    print(f"  conveyor 2.5 km, lift {lift:>4} m: {c['power_kw']:7.0f} kW  {c['kwh_per_t']:.3f} kWh/t  regenerating={c['regenerating']}")
for row in grinding_energy_table([12, 16], [106, 150], 8000, 16000):
    print(f"  Wi {row['wi']} P80 {row['p80']}: {row['kwh_t']:.2f} kWh/t -> {row['tph']:.0f} t/h")
```

*Verified output (executed at build, 0.00s):*

```text
fan at 70 % speed: {'flow_ratio': 0.7, 'pressure_ratio': 0.48999999999999994, 'power_kw': 308.69999999999993}
ventilation on demand: 8424 kWh/day saved (39.0%) — minimum airflow is set by the ventilation engineer/regulator…
dewatering pump 400 m3/h, 220 m head, eta 0.72: 333 kW
  conveyor 2.5 km, lift   60 m:    1573 kW  0.524 kWh/t  regenerating=False
  conveyor 2.5 km, lift    0 m:    1028 kW  0.343 kWh/t  regenerating=False
  conveyor 2.5 km, lift -120 m:     -62 kW  -0.021 kWh/t  regenerating=True
  Wi 12 P80 106: 10.31 kWh/t -> 1551 t/h
  Wi 12 P80 150: 8.46 kWh/t -> 1892 t/h
  Wi 16 P80 106: 13.75 kWh/t -> 1163 t/h
  Wi 16 P80 150: 11.28 kWh/t -> 1419 t/h
```

## 7.3 Optimising when energy is used

Many loads are flexible in *time* but not in *amount*: a crusher filling a bin, pumps filling a dam, trucks charging.
The LPs below move the load to cheap hours while the required amount is a **hard equality** — energy is never "saved" by
not producing.

* Load shifting: min Σ p_h e_h + D·P_peak s.t. Σ e_h = E, e_h ≤ P_peak.
* Pumping: sump level s_h = s_{h−1} + inflow_h − u_h kept within [min, max] — flooding is never traded for cost.
* Fleet charging: each truck receives its energy within its parked hours; chargers and the site connection limit power.

```python
from quflow_mining.energy import load_shift_schedule
from quflow_mining.energy.systems import pump_schedule, fleet_charging, demand_bill
tariff = [0.08] * 7 + [0.24] * 11 + [0.14] * 6
ls = load_shift_schedule(3600, 400, tariff, [True] * 24, demand_charge_per_kw=0.5)
print(f"crusher-to-bin load shift: cost {ls['cost']:.0f} vs flat {ls['flat_profile_cost']:.0f} (saving {ls['saving']:.0f}), "
      f"peak {ls['peak_kw']:.0f} kW, marginal energy price {ls['energy_price_duals']}")
ps = pump_schedule([120] * 24, tariff, 320, 180, 0.72, 2500, 1200, 200)
print(f"pumping: cost {ps['cost']:.0f} vs constant rate {ps['constant_rate_cost']:.0f}; sump {min(ps['level_m3']):.0f}-{max(ps['level_m3']):.0f} m3")
print("pumping when inflow exceeds pump capacity:", pump_schedule([400] * 24, tariff, 320, 180, 0.72, 2500, 1200, 200)["status"])
base = [5200 + (800 if 7 <= h < 18 else 0) for h in range(24)]
fc = fleet_charging({"BEV01": 1500, "BEV02": 1500, "BEV03": 700}, {"BEV01": range(0, 7), "BEV02": range(0, 7), "BEV03": range(12, 15)},
                    tariff, 400, 2, 7000, base)
print(f"fleet charging: {fc['status']} cost {fc['cost']:.0f}, peak site load {fc['peak_site_kw']:.0f} kW")
print("one charger instead of two:", fleet_charging({"BEV01": 1500, "BEV02": 1500, "BEV03": 700},
      {"BEV01": range(0, 7), "BEV02": range(0, 7), "BEV03": range(12, 15)}, tariff, 400, 1, 7000, base)["status"])
print(demand_bill(base, tariff, 12.0, shave_to_kw=5500))
```

*Verified output (executed at build, 0.03s):*

```text
crusher-to-bin load shift: cost 526 vs flat 681 (saving 155), peak 277 kW, marginal energy price 0.1461538461538462
pumping: cost 199 vs constant rate 330; sump 200-1520 m3
pumping when inflow exceeds pump capacity: INFEASIBLE
fleet charging: OPTIMAL cost 408, peak site load 6400 kW
one charger instead of two: INFEASIBLE
{'energy_cost': 23120.0, 'peak_kw': 6000.0, 'demand_cost': 72000.0, 'total': 95120.0, 'shaved_energy_kwh': 5500.0, 'demand_saving': 6000.0}
```

## 7.4 Renewables, storage and supply scenarios

A battery is dispatched by LP against the tariff and solar output with state-of-charge dynamics
s_h = s_{h−1} + η c_h − d_h/η. The saving is an **operating** saving only. Whether the investment is worthwhile needs
capital, degradation and availability: supply options are compared on annualised cost with the capital recovery factor
CRF(r, n) = r(1 + r)ⁿ/((1 + r)ⁿ − 1), on energy adequacy, and on **firm capacity** at the peak — renewables are
evaluated, never assumed cheaper (§14.7).

```python
from quflow_mining.energy import battery_dispatch
from quflow_mining.energy.systems import SupplyOption, supply_scenario, crf
solar = [max(0.0, 2500 * np.sin(np.pi * (h - 6) / 12)) if 6 <= h <= 18 else 0.0 for h in range(24)]
bd = battery_dispatch(base, solar, tariff, 6000, 1500)
print(f"microgrid day: with battery {bd['cost']:.0f} vs without {bd['cost_without_battery']:.0f}; spill {bd['spill_kwh']:.0f} kWh — {bd['note'][:58]}…")
print("CRF 8 %, 20 years:", round(crf(0.08, 20), 4))
demand, peak = 9.0e7, 12000
grid_only = supply_scenario([SupplyOption("grid", 0, 25, 0, 9.2e7, 0.11, 0.99)], demand, peak, 14000, 0.08)
hybrid = supply_scenario([SupplyOption("grid", 0, 25, 0, 6.0e7, 0.11, 0.99), SupplyOption("solar PV", 3.2e7, 25, 4e5, 3.4e7, 0.0, 1.0, firm=False),
                          SupplyOption("battery firming", 1.1e7, 12, 3e5, 0.0, 0.0, 1.0)], demand, peak, 14000, 0.08)
for name, s in (("grid only", grid_only), ("grid + solar + battery", hybrid)):
    print(f"  {name:<24} annual cost {s['annual_cost'] / 1e6:6.2f} M  {s['cost_per_kwh_demand']:.4f} /kWh  adequate {s['adequate']} {s['issues']}")
```

*Verified output (executed at build, 0.03s):*

```text
microgrid day: with battery 17955 vs without 18563; spill 0 kWh — operating cost only; battery capex, degradation and availa…
CRF 8 %, 20 years: 0.1019
  grid only                annual cost  10.12 M  0.1124 /kWh  adequate True []
  grid + solar + battery   annual cost  11.76 M  0.1306 /kWh  adequate True []
```

## 7.5 Water (§18.1)

Process water is the water carried by the slurry: W = solids × (1 − C_w)/C_w for solids mass fraction C_w. The
**consumptive** loss is what leaves the circuit: water locked in tailings pores, concentrate moisture, dust suppression,
evaporation and seepage. Sources are allocated by LP within availability, licence limits and quality (potable uses need
potable sources); recycled water is free but limited. A water balance must close: inflows − outflows = Δstorage.

```python
from quflow_mining.environment import water_demand, WaterSource, allocate_water, process_water_balance, storage_simulation
wd = water_demand(1150, 24, 0.33, 0.25, 900, 0.09, dust_m3_per_h=60, camp_m3_per_day=400)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in wd.items()})
srcs = [WaterSource("borefield", 2.0e4, 0.45, ("process", "dust", "potable"), licence_m3=9000),
        WaterSource("river abstraction", 3.0e4, 0.80, ("process", "dust")),
        WaterSource("pit dewatering", 4000, 0.10, ("process", "dust"))]
al = allocate_water(srcs, {"process": 20000, "dust": 1440, "potable": 400}, recycle_m3=14000)
print("allocation:", {f"{a}->{b}": round(v) for (a, b), v in al["flows_m3"].items()}, "| fresh", round(al["fresh_m3"]),
      "| recycle ratio", round(al["recycle_ratio"], 3))
print("balance:", process_water_balance(7900, 14000, 300, 0, 1600, 400, 6300, 90, 0))
st = storage_simulation(60000, 30000, [8000] * 10 + [2000] * 10, [7000] * 20, min_level=5000)
print("dam over 20 days: shortfall", st["shortfall_m3"], "m3, reliability", round(st["reliability"], 3))
```

*Verified output (executed at build, 0.01s):*

```text
{'process_water_m3': 56036.364, 'consumptive_loss_m3': 10829.011, 'm3_per_t_ore': 0.392, 'note': 'water density 1 t/m3; tailings moisture as mass fraction of wet tailings'}
allocation: {'borefield->process': 2000, 'pit dewatering->process': 4000, 'recycle->process': 14000, 'borefield->dust': 1440, 'borefield->potable': 400} | fresh 7840 | recycle ratio 0.641
balance: {'inflow_m3': 22200, 'outflow_m3': 22390, 'closure_error_m3': -190, 'closes': True, 'recycled_share_of_intake': 0.6306306306306306}
dam over 20 days: shortfall 15000.0 m3, reliability 0.893
```

## 7.6 Tailings, waste and rehabilitation (§18.2)

Dry tailings = feed − concentrate; stored volume = dry tonnes / settled dry density; slurry transport needs the slurry
specific gravity SG_m = 1/(C_w/SG_s + 1 − C_w), the volumetric flow and the head loss (Darcy–Weisbach is a first pass —
settling slurries need a dedicated model). Waste is allocated to the nearest dump with capacity; rehabilitation must keep
up with land released, and any area waiting beyond the permitted lag is an obligation breach.

```python
from quflow_mining.environment import tailings_quantity, slurry_transport, waste_minimisation, rehabilitation_schedule
from quflow_mining.planning.horizons import Dump, allocate_waste
tq = tailings_quantity(feed_t=9.4e6, conc_t=3.1e5, settled_dry_density_t_m3=1.45, facility_remaining_m3=5.8e6)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in tq.items() if k != "boundary"}, "|", tq["boundary"][:52], "…")
print({k: round(v, 3) if isinstance(v, float) else v for k, v in slurry_transport(1100, 0.55, 2.75, 0.45, 6500, 35).items()})
print(allocate_waste([2.1e6, 2.6e6, 3.0e6], [Dump("north", 4.0e6, 1800), Dump("south", 3.0e6, 3200)]))
print(waste_minimisation({"base": {"product_t": 3.1e5, "waste_t": 2.2e7, "tailings_t": 9.1e6, "disturbed_ha": 410},
                          "steeper walls": {"product_t": 3.1e5, "waste_t": 1.9e7, "tailings_t": 9.1e6, "disturbed_ha": 385}}))
rh = rehabilitation_schedule([40] * 8, [0, 0, 60, 0, 90, 0, 40, 0], 20, 2)
print("rehabilitation breaches:", rh["obligation_breaches"], "| open disturbance", rh["land_disturbance_indicator_ha"], "ha")
```

*Verified output (executed at build, 0.00s):*

```text
{'tailings_dry_t': 9090000.0, 'stored_volume_m3': 6268965.517, 'capacity_used_fraction': 1.081, 'exceeds_capacity': True} | Decision support only: tailings facility design, geo …
{'slurry_sg': 1.538, 'flow_m3_h': 1300.0, 'velocity_m_s': 2.271, 'friction_head_m': 75.907, 'pump_kw': 863.493, 'model': 'water-equivalent Darcy–Weisbach × SG (first pass)'}
{'allocation': [{'period': 1, 'dump': 'north', 'tonnes': 2100000.0, 'tkm': 3780000.0}, {'period': 2, 'dump': 'north', 'tonnes': 1900000.0, 'tkm': 3420000.0}, {'period': 2, 'dump': 'south', 'tonnes': 700000.0, 'tkm': 2240000.0}, {'period': 3, 'dump': 'south', 'tonnes': 2300000.0, 'tkm': 7360000.0}], 'shortfall': [{'period': 3, 'unplaced_t': 700000.0}], 'remaining_capacity': {'north': 0.0, 'south': 0.0}}
[{'scenario': 'steeper walls', 'waste_t_per_t_product': 61.29032258064516, 'tailings_t_per_t_product': 29.35483870967742, 'disturbed_ha_per_kt_product': 1.2419354838709677}, {'scenario': 'base', 'waste_t_per_t_product': 70.96774193548387, 'tailings_t_per_t_product': 29.35483870967742, 'disturbed_ha_per_kt_product': 1.3225806451612903}]
rehabilitation breaches: [{'period': 7, 'released': 4, 'ha': 30}] | open disturbance 200.0 ha
```

## 7.7 Environmental constraints

Restricted areas, water limits, emission limits, permitted operating windows, rehabilitation lags and approved waste
destinations are configured **per jurisdiction**, each with the person who verified it. A plan is checked against all of
them; unverified constraints are flagged, and nothing here claims regulatory compliance.

```python
from quflow_mining.environment import EnvironmentalConstraint, check_environment
cons = [EnvironmentalConstraint("wetland buffer", "restricted_area", {"polygon": [(0, 0), (300, 0), (300, 200), (0, 200)]},
                                "configured jurisdiction", "environmental officer", "permit condition 14"),
        EnvironmentalConstraint("night blasting", "operating_window", {"start": 6, "end": 20}, "configured jurisdiction"),
        EnvironmentalConstraint("PAF waste", "approved_destination", {"approved": {"PAF": ("lined cell",)}}, "configured jurisdiction", "permit engineer"),
        EnvironmentalConstraint("annual water", "water_availability", {"max_m3": 3.5e6}, "configured jurisdiction", "hydrologist")]
res = check_environment({"locations": [(150, 120), (900, 400)], "hours": [7, 14, 21], "destinations": {"PAF": "dump north"},
                         "water_m3": 2.9e6}, cons)
for r in res["results"]:
    print(f"  {r['constraint']:<15} {'ok ' if r['satisfied'] else 'VIOLATED'} {r['detail']:<40} {r['warning'] or ''}")
```

*Verified output (executed at build, 0.00s):*

```text
  wetland buffer  VIOLATED 1 activity points inside                 
  night blasting  VIOLATED 1 activity hours outside 6-20            NOT VERIFIED by qualified personnel for configured jurisdiction
  PAF waste       VIOLATED unapproved: {'PAF': 'dump north'}        
  annual water    ok  2900000.0 vs 3500000.0 m3
```

**Labs:** use case 17 (labs 801–850): energy intensity and emissions, load shifting, the microgrid LP.

---

# Part 8 — Simulation, the digital twin and integrated mine-to-plant optimisation (§15, §16)

An optimiser assumes average behaviour. Mines are not average: shovels break down, conveyors stop, trucks bunch, the
crusher bin fills and empties. Simulation tests a plan against that variability before it meets reality. The integrated
engine then coordinates extraction, haulage, blending, processing and energy — without pretending the whole mine is one
solvable equation.

## 8.1 Discrete-event and hybrid simulation

A discrete-event simulation (DES) jumps from event to event on a priority queue of time-stamped events. The mine-to-plant
model has **agents** (trucks with their own fuel or battery state and task, shovels with breakdowns, a crusher, a
conveyor, a plant) and **events**: arrive at shovel, end load, arrive at crusher, end dump, shovel fail/repair, conveyor
stop/start, shift change, refuel/charge. Between events a **continuous** state evolves: the surge-bin level follows
dL/dt = in(t) − out(t), integrated exactly for piecewise-constant rates. When the bin is empty the plant **starves**; when
it is full the crusher **blocks** and trucks wait — discrete haulage and continuous processing interact. Mass is conserved
exactly: initial bin + hauled = plant feed + final bin.

```python
from quflow_mining.simulation.mine_to_plant import MineToPlantConfig, simulate_mine_to_plant, compare_scenarios_crn
cfg = MineToPlantConfig(n_trucks=8)
r = simulate_mine_to_plant(cfg, seed=3, record_events=True)
print({k: (round(v, 1) if isinstance(v, float) else v) for k, v in r.items() if k not in ("event_log", "shovel_utilisation")})
print("shovel utilisation", {k: round(v, 2) for k, v in r["shovel_utilisation"].items()})
print("mass check:", cfg.bin_initial_t + r["hauled_t"], "=", round(r["plant_feed_t"] + r["bin_end_t"], 6))
from collections import Counter
print("event counts:", dict(Counter(e[1] for e in r["event_log"])))
print("first events:", r["event_log"][:5])
```

*Verified output (executed at build, 0.01s):*

```text
{'hauled_t': 51260.0, 'plant_feed_t': 52760.0, 'plant_utilisation': 0.6, 'plant_starved_min': 535.5, 'bin_end_t': 0.0, 'crusher_blocked_events': 0, 'refuels_or_charges': 0, 'fuel_or_kwh_used': 13980.0, 'energy_cost': 111744.0, 'metal_t': 422.1, 'events': 965, 'seed': 3, 'evidence': 'SIMULATED'}
shovel utilisation {'S1': 0.41, 'S2': 0.1}
mass check: 52760.0 = 52760.0
event counts: {'ARRIVE_SHOVEL': 241, 'END_LOAD': 238, 'ARRIVE_CRUSHER': 234, 'END_DUMP': 233, 'SHOVEL_FAIL': 7, 'SHOVEL_REPAIR': 7, 'CONVEYOR_STOP': 2, 'CONVEYOR_START': 2, 'SHIFT_CHANGE': 1}
first events: [(10.72, 'ARRIVE_SHOVEL', ('S1', 1)), (11.491, 'ARRIVE_SHOVEL', ('S1', 6)), (13.582, 'ARRIVE_SHOVEL', ('S1', 3)), (13.748, 'ARRIVE_SHOVEL', ('S1', 4)), (14.066, 'ARRIVE_SHOVEL', ('S1', 7))]
```

## 8.2 Scenarios with common random numbers

To compare scenarios, run each with the **same random seeds** (common random numbers) and analyse the paired
differences: Δ_r = Y_scenario,r − Y_base,r with a t-interval Δ̄ ± t_{n−1} s_Δ/√n. Pairing removes the noise the
scenarios share, so smaller differences become detectable. A difference whose interval includes zero is reported as not
significant — not as an improvement.

```python
res = compare_scenarios_crn(MineToPlantConfig(n_trucks=8), {
    "+3 trucks": {"n_trucks": 11}, "bigger bin (+1500 t)": {"bin_capacity_t": 4500.0},
    "road degradation (+25 % travel)": {"travel_multiplier": 1.25}, "storm 6 h": {"weather_stops": ((300.0, 660.0),)},
    "diesel price +30 %": {"fuel_price": 1.56}}, n_rep=6, key="plant_feed_t")
print("base plant feed:", round(res["results"]["base"]["mean"]), "t/day")
for k, v in res["results"].items():
    if k != "base":
        lo, hi = v["diff_ci95"]
        print(f"  {k:<32} diff {v['diff_mean']:+9.0f} t  95% CI [{lo:+.0f}, {hi:+.0f}]  significant={v['significant']}")
```

*Verified output (executed at build, 0.37s):*

```text
base plant feed: 65854 t/day
  +3 trucks                        diff    +13448 t  95% CI [+3453, +23444]  significant=True
  bigger bin (+1500 t)             diff        +0 t  95% CI [+0, +0]  significant=False
  road degradation (+25 % travel)  diff    -11389 t  95% CI [-18862, -3917]  significant=True
  storm 6 h                        diff    -18380 t  95% CI [-24468, -12292]  significant=True
  diesel price +30 %               diff        +0 t  95% CI [+0, +0]  significant=False
```

Two zero differences, two lessons. The diesel-price scenario changes cost but not tonnes, so its tonnage difference is
exactly zero — the same seeds produce the same operation, which is the CRN design working. The **bigger bin** also
changes nothing: in the base case the plant is *starved* (see `plant_starved_min` in 8.1), so the bottleneck is
haulage, and extra surge capacity cannot create ore that never arrives. More trucks help; a bigger bin would only pay
once haulage outruns the plant and the crusher starts to block.

## 8.3 Continuous and hybrid models

* A dewatering sump with a hysteresis controller is **hybrid**: the level is continuous, dh/dt = (Q_in − u Q_p)/A, the
  pump state u ∈ {0, 1} switches at the on/off levels. The cycle period is (h_on − h_off) A (1/Q_in + 1/(Q_p − Q_in)).
* Gas dilution in a heading: V dC/dt = G − Q C, solved by RK4 and checked against the exact C(t) = G/Q + (C₀ − G/Q)e^{−Qt/V}.
* Process dynamics: a first-order lag τ dy/dt = K u − y for, say, recovery responding to a feed change.

```python
from quflow_mining.simulation.mine_to_plant import sump_hysteresis, heading_gas_dilution, first_order_process
sh = sump_hysteresis(120, 320, 60, 1.5, 3.0, 1.0, 72, 0.005)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in sh.items()})
gd = heading_gas_dilution(3000, 12, 0.006, 0.0, 20)
print({k: round(v, 8) for k, v in gd.items()})
y = first_order_process(0.88, 8.0, [(0, 1.0), (30, 0.9)], 60)
print("recovery after the step: t=8 ->", round(float(y[80, 1]), 4), "| t=30 ->", round(float(y[300, 1]), 4), "| t=60 ->", round(float(y[-1, 1]), 4))
```

*Verified output (executed at build, 0.04s):*

```text
{'max_level': 3.01, 'min_level': 0.987, 'pump_starts': 45, 'duty_cycle_theory': 0.375, 'cycle_period_h_theory': 1.6, 'evidence': 'SIMULATED (hybrid continuous/discrete)'}
{'steady_state': 0.0005, 'time_constant_s': 250.0, 'c_end_numeric': 0.00049589, 'c_end_exact': 0.00049589}
recovery after the step: t=8 -> 0.5563 | t=30 -> 0.8591 | t=60 -> 0.7936
```

## 8.4 The digital twin — and when it is *not* one (§15.5)

A digital twin combines eight data categories (telemetry, equipment status, production, haulage, mine plans, processing,
energy, geology). It keeps five kinds of state apart: **planned, observed, estimated, simulated, recommended**. It is
*live* only while every critical source is fresh; otherwise it calls itself an offline model. Estimated states come from
a Kalman filter — predict x⁻ = x + u, P⁻ = P + q; update with K = P⁻/(P⁻ + r), x = x⁻ + K(z − x⁻), P = (1 − K)P⁻ — which
keeps its uncertainty and flags measurements whose innovation is implausible. Recommendations wait for a named approval.

```python
import numpy as np
from quflow_mining.simulation.twin import SynchronisedTwin, DataSource
tw = SynchronisedTwin([DataSource("fms", "haulage", 120), DataSource("historian", "processing", 60),
                       DataSource("lims", "production", 3600, critical=False)])
now = 1_000_000.0
print(tw.health(now)["label"])
tw.set_plan("plant", "feed_t_day", 72000, now)
tw.ingest("fms", "fleet", "trucks_available", 7, now - 40)
tw.ingest("historian", "plant", "feed_t_day", 64500, now - 25)
print(tw.health(now)["label"], "| missing categories:", tw.health(now)["categories_missing"][:3], "…")
print("deviation:", tw.state.deviation("plant", "feed_t_day"))
print("rejected reading:", tw.ingest("historian", "bin", "level_t", -40, now - 10, bounds=(0, 3000)), tw.alerts[-1])
tw.estimator("bin", 1500, 200, 30, 900)
rng = np.random.default_rng(0)
true = 1500.0
for k in range(40):
    true += 15 - 10
    z = true + rng.normal(0, 30) if k != 25 else true + 900          # one gross sensor error
    est = tw.estimate("bin", "bin", "level_t", 5, z, now + k)
print(f"Kalman bin level {est['estimate']:.0f} ± {est['sd']:.0f} t (truth {true:.0f}); alerts: {[a['type'] for a in tw.alerts]}")
print("gated measurement:", {k: (round(v) if isinstance(v, float) else v) for k, v in tw.alerts[-1].items()})
rid = tw.recommend("fleet", "trucks_assigned_S2", 3, now, "S1 queue > 10 min in simulation")
print(tw.pending[rid]["status"], "->", tw.approve(rid, "shift supervisor")["status"])
print("200 s later:", tw.health(now + 200)["label"])
```

*Verified output (executed at build, 0.00s):*

```text
offline model — NOT a live digital twin (stale or missing critical sources)
live digital twin (synchronised) | missing categories: ['telemetry', 'equipment_status', 'production'] …
deviation: {'planned': 72000, 'observed': 64500, 'deviation': -7500, 'deviation_pct': -10.416666666666668}
rejected reading: False {'type': 'OUT_OF_RANGE', 'source': 'historian', 'entity': 'bin', 'value': -40}
Kalman bin level 1701 ± 12 t (truth 1700); alerts: ['OUT_OF_RANGE', 'INNOVATION_OUTLIER']
gated measurement: {'type': 'INNOVATION_OUTLIER', 'entity': 'bin', 'innovation': 894, 'action': 'measurement rejected; estimate kept from the process model'}
PENDING_APPROVAL -> APPROVED
200 s later: offline model — NOT a live digital twin (stale or missing critical sources)
```

## 8.5 The integrated decision chain (§16)

The chain is evaluated **hierarchically**, not as one monolithic model: schedule (ore, waste, grade per period) →
haulage (trucks needed = truck-hours/(hours × availability × utilisation) vs fleet) → plant (throughput vs capacity,
recovery model) → energy (diesel, electricity) → emissions → cash flow → NPV. Each layer reports its own feasibility, so
a plan that is attractive at the schedule layer but infeasible at the haulage layer is visible as such. Scenario
comparison refuses to run if anything other than the declared variables differs (§33 #18).

```python
from dataclasses import replace
from quflow_mining.core import commodity
from quflow_mining.integrated import ChainInputs, evaluate_chain, compare_scenarios
base = ChainInputs(commodity=commodity("copper", price=4.0), periods=[{"ore_t": 6e6, "waste_t": 1.2e7, "feed_grade": 0.6}] * 3,
                   hours_per_period=8000, truck_payload_t=220, cycle_min_ore=30, cycle_min_waste=22, fleet_trucks=12,
                   truck_availability=0.85, truck_utilisation=0.8, l_per_cycle_ore=60, l_per_cycle_waste=45,
                   plant_capacity_tph=900, plant_kwh_per_t=20, recovery_fn=lambda g, tph: 0.92 - 0.0001 * max(0.0, tph - 700),
                   mining_cost_per_t=2.5, processing_cost_per_t=10, diesel_price=1.2, power_price=0.1, diesel_factor=2.68,
                   grid_factor=0.5, discount_rate=0.08)
ev = evaluate_chain(base)
row = ev["rows"][0]
print(f"NPV {ev['npv'] / 1e6:.0f} M | metal {ev['metal_t']:.0f} t | {ev['tco2e']:.0f} tCO2e | layers {ev['layer_feasibility']}")
print(f"period 1: trucks needed {row['trucks_needed']:.1f} of 12, plant {row['plant_tph']:.0f} t/h, unprocessed ore {row['unprocessed_ore_t'] / 1e3:.0f} kt, recovery {row['recovery']:.3f}")
cmp_ = compare_scenarios({"fleet 12": base, "fleet 16": replace(base, fleet_trucks=16), "fleet 9": replace(base, fleet_trucks=9)}, ["fleet_trucks"])
print("Pareto (NPV vs CO2e):", cmp_["pareto"], "| infeasible:", cmp_["infeasible"])
try:
    compare_scenarios({"a": base, "b": replace(base, diesel_price=1.5, fleet_trucks=16)}, ["fleet_trucks"])
except ValueError as e:
    print("refused:", str(e)[:70], "…")
```

*Verified output (executed at build, 0.00s):*

```text
NPV 325 M | metal 98820 t | 212891 tCO2e | layers {'haulage': True, 'plant': True}
period 1: trucks needed 6.2 of 12, plant 750 t/h, unprocessed ore 0 kt, recovery 0.915
Pareto (NPV vs CO2e): ['fleet 12', 'fleet 16', 'fleet 9'] | infeasible: []
refused: scenarios differ in undeclared assumptions: {'a': 'c7dc0f212400560cc66 …
```

## 8.6 Multi-objective optimisation without one opaque score

Mine-wide decisions trade economic return against energy, emissions and reliability. A weighted sum can only reach the
convex part of the trade-off and hides it behind weights. **NSGA-II** instead evolves a population, ranks it by
non-dominated sorting (front 1 = no other solution is better in every objective), keeps diversity with crowding
distance, and breeds with simulated-binary crossover and polynomial mutation. Infeasible designs (here: haulage or plant
layer fails) are dominated by every feasible one (constrained domination). The result is a **Pareto set** for people to
inspect; ε-constraint selection ("best NPV with emissions ≤ X") and the knee point are transparent ways to pick from it.

Here the design variables are fleet size, plant throughput setpoint and a haul-speed factor (slower trucks: longer
cycles, less fuel per cycle).

```python
from quflow_mining.integrated.engine import nsga2, evaluate_design, front_report, epsilon_select
from quflow_mining.optimisation.multi_objective import hypervolume_2d
ev_cache = {}
def evalx(x):
    k = (int(round(x[0])), round(float(x[1]), 1), round(float(x[2]), 3))
    if k not in ev_cache:
        ev_cache[k] = evaluate_design(base, x, truck_capex_per_period=1.5e6)
    return ev_cache[k]
res = nsga2(lambda x: [-evalx(x)["npv"], evalx(x)["tco2e"]], [(6, 20), (600, 900), (0.7, 1.0)], pop=20, generations=15, seed=1,
            constraint=lambda x: 0.0 if evalx(x)["feasible"] else 1.0)
uniq = {}
for x in res["X"]:
    e = evalx(x)
    uniq.setdefault((round(e["npv"]), round(e["tco2e"])), e)                 # identical outcomes shown once
pts = sorted(uniq.values(), key=lambda p: p["npv"])
for p in pts:
    print(f"  fleet {int(round(p['design'][0])):>2}  plant {p['design'][1]:5.0f} t/h  speed x{p['design'][2]:.2f}  NPV {p['npv'] / 1e6:7.1f} M  {p['tco2e']:7.0f} tCO2e")
senses = {"npv": "max", "tco2e": "min"}
rep = front_report(pts, ("npv", "tco2e"), senses, (min(p["npv"] for p in pts) - 1, max(p["tco2e"] for p in pts) + 1))
cap = float(np.median([p["tco2e"] for p in pts]))
i = epsilon_select(pts, "npv", senses, {"tco2e": cap})
print(f"{len(pts)} Pareto designs | knee: NPV {pts[rep['knee']]['npv'] / 1e6:.1f} M at {pts[rep['knee']]['tco2e']:.0f} t | "
      f"best NPV with CO2e <= {cap:.0f}: {pts[i]['npv'] / 1e6:.1f} M")
```

*Verified output (executed at build, 0.91s):*

```text
  fleet 10  plant   754 t/h  speed x0.70  NPV   293.0 M   196117 tCO2e
  fleet  9  plant   762 t/h  speed x0.70  NPV   296.9 M   196238 tCO2e
  fleet  8  plant   758 t/h  speed x0.77  NPV   299.5 M   199332 tCO2e
  fleet  7  plant   814 t/h  speed x0.86  NPV   301.5 M   204300 tCO2e
4 Pareto designs | knee: NPV 296.9 M at 196238 t | best NPV with CO2e <= 197785: 296.9 M
```

## 8.7 Coordination, reliability and rolling horizons

Hard constraints (safety exclusions, environmental limits, access) **filter** candidates before any ranking — they are
never weighed against value. **Schedule reliability** is the probability that a design stays feasible under equipment-
availability uncertainty (Monte Carlo). A **rolling horizon** plans several periods ahead from the *realised* state,
executes only the first, observes, and re-plans — the standard answer to plans that drift from reality.

```python
from quflow_mining.integrated.engine import HardConstraint, coordinate, rolling_horizon
cands = [{"name": "A", "npv": 410, "uses_ramp_7": True, "night_blasts": 0},
         {"name": "B", "npv": 395, "uses_ramp_7": False, "night_blasts": 2},
         {"name": "C", "npv": 360, "uses_ramp_7": False, "night_blasts": 0}]
co = coordinate(cands, [HardConstraint("ramp 7 geotechnical closure", "safety", lambda c: not c["uses_ramp_7"]),
                        HardConstraint("no night blasting", "environmental", lambda c: c["night_blasts"] == 0)])
print("admissible:", [cands[i]["name"] for i in co["admissible"]], "| rejected:", {cands[k]["name"]: v for k, v in co["rejected"].items()})
for fleet in (6, 7, 8):
    rel = evaluate_design(base, [fleet, 900, 1.0], availability_sd=0.10, n_mc=300, seed=0)["schedule_reliability"]
    print(f"  fleet {fleet}: P(haulage stays feasible | availability ~ N(0.85, 0.10)) = {rel:.2f}")
rng = np.random.default_rng(5)
def plan_naive(state, t, h):                           # assumes the *expected* mining rate arrives
    return [{"feed": min(100.0, state["stock"] + 95.0)} for _ in range(h)]
def plan(state, t, h):                                 # plans on the P10 mining rate: feed never exceeds what is certain
    return [{"feed": max(0.0, min(100.0, state["stock"] + 0.85 * 95.0))} for _ in range(h)]
def execute(state, decision, t):                       # realised mining is uncertain
    mined = 95.0 * rng.uniform(0.85, 1.1)
    return {"stock": state["stock"] + mined - decision["feed"], "fed": state.get("fed", 0.0) + decision["feed"]}
naive = rolling_horizon(8, 3, plan_naive, execute, {"stock": 30.0})
print("expected-value plan: stock never negative:", all(x["state"]["stock"] >= -1e-9 for x in naive["log"]),
      "| lowest stock", round(min(x["state"]["stock"] for x in naive["log"]), 1))
rng = np.random.default_rng(5)
rh = rolling_horizon(8, 3, plan, execute, {"stock": 30.0})
print("P10-based plan feeds:", [round(x["decision"]["feed"], 1) for x in rh["log"]], "| stock never negative:",
      all(x["state"]["stock"] >= -1e-9 for x in rh["log"]))
```

*Verified output (executed at build, 0.28s):*

```text
admissible: ['C'] | rejected: {'A': ['ramp 7 geotechnical closure'], 'B': ['no night blasting']}
  fleet 6: P(haulage stays feasible | availability ~ N(0.85, 0.10)) = 0.38
  fleet 7: P(haulage stays feasible | availability ~ N(0.85, 0.10)) = 0.82
  fleet 8: P(haulage stays feasible | availability ~ N(0.85, 0.10)) = 0.97
expected-value plan: stock never negative: False | lowest stock -13.2
P10-based plan feeds: [100.0, 100.0, 100.0, 100.0, 91.1, 82.0, 89.9, 90.5] | stock never negative: True
```

Planning on the expected mining rate overdraws the stockpile as soon as mining under-delivers; planning on the P10
rate and re-planning each period keeps the plan executable at the cost of slightly less feed. That is the rolling
horizon's real job: absorb the gap between plan and reality without promising what may not arrive.

**Guardrails.** Simulated tonnes are SIMULATED, not production (#15); an offline model never calls itself a live twin;
scenarios are only compared on consistent assumptions (#18); recommendations are approved by people (#27).

**Labs:** use cases 18–19 (labs 851–950): a discrete-event simulator from scratch, CRN comparisons, the integrated chain
and Pareto analysis.

---

# Part 9 — Machine learning and the quantum research path (§19, §20)

Machine learning earns its place where it adds genuine value: forecasting, anomaly detection, and residuals on top of
engineering models. It never replaces validated metallurgy or geology, never recommends a physically impossible
decision, and never passes an unvalidated prediction off as a guaranteed value. Quantum optimisation is an **optional
research path**: every experiment documents its formulation, carries a classical baseline, and claims no advantage.

## 9.1 Forecasting without leaking the future

Production and energy series have trend and daily or weekly seasonality. **Additive Holt–Winters** keeps a level ℓ,
trend b and seasonal s:

ℓ_t = α(y_t − s_{t−m}) + (1 − α)(ℓ_{t−1} + b_{t−1}),  b_t = β(ℓ_t − ℓ_{t−1}) + (1 − β)b_{t−1},
s_t = γ(y_t − ℓ_t) + (1 − γ)s_{t−m},  ŷ_{t+h} = ℓ_t + h b_t + s_{t+h−m}.

A time series must be validated by **rolling origin**: train on y[:o], forecast y[o:o+h], move o forward. A random split
lets the model see the future. Always compare with a naive baseline — a model that cannot beat "same as last season"
adds nothing.

```python
import numpy as np
from quflow_mining.machine_learning.intelligence import (holt_winters, seasonal_naive, ar_forecast, rolling_origin,
                                                         robust_z, mahalanobis_anomalies)
rng = np.random.default_rng(0)
h = np.arange(24 * 14)
load = 5200 + 900 * ((h % 24 >= 7) & (h % 24 < 18)) + 0.8 * h + rng.normal(0, 60, len(h))   # hourly site load, kW
for name, f in (("Holt-Winters", lambda tr, k: holt_winters(tr, 24, k)), ("seasonal naive", lambda tr, k: seasonal_naive(tr, 24, k)),
                ("AR(24)", lambda tr, k: ar_forecast(tr, 24, k)), ("last value", lambda tr, k: np.full(k, tr[-1]))):
    bt = rolling_origin(load, f, 24, 24 * 7, 12)
    print(f"  {name:<15} RMSE {bt['rmse']:7.1f} kW  MAE {bt['mae']:7.1f} kW  ({bt['origins']} origins, {bt['validation']})")
```

*Verified output (executed at build, 0.03s):*

```text
  Holt-Winters    RMSE    93.2 kW  MAE    74.0 kW  (13 origins, rolling-origin backtest)
  seasonal naive  RMSE    90.3 kW  MAE    71.8 kW  (13 origins, rolling-origin backtest)
  AR(24)          RMSE    91.4 kW  MAE    71.9 kW  (13 origins, rolling-origin backtest)
  last value      RMSE   662.1 kW  MAE   496.7 kW  (13 origins, rolling-origin backtest)
```

The honest reading: on this series the seasonal-naive baseline is as good as Holt–Winters and AR(24) — the daily pattern
is so regular that repeating yesterday already captures it. The sophisticated model would add complexity without value,
and the rolling-origin backtest is what reveals that. (The "last value" forecast, which ignores seasonality, is far
worse.)

## 9.2 Anomalies

For one telemetry channel the **modified z-score** z = 0.6745 (x − median)/MAD is robust to the outliers it is looking
for (|z| > 3.5 flagged). For several correlated channels the **Mahalanobis distance** d² = (x − μ)ᵀ Σ⁻¹ (x − μ) catches
points that are unremarkable channel by channel but inconsistent jointly — e.g. high engine load with low payload.

```python
payload = np.r_[rng.normal(220, 6, 300), 140.0]
print("payload anomalies (index):", robust_z(payload)["anomalies"], "— the planted 140 t load (index 300) plus one extreme draw from the normal data")
ref = rng.multivariate_normal([0.7, 220], [[0.004, 0.33], [0.33, 36]], 3000)     # engine load fraction vs payload t
m = mahalanobis_anomalies(ref, [[0.72, 221], [0.95, 196]])
print("joint check d2:", np.round(m["d2"], 1).tolist(), "threshold", round(m["threshold"], 1), "-> anomalies", m["anomalies"])
```

*Verified output (executed at build, 0.01s):*

```text
payload anomalies (index): [142, 300] — the planted 140 t load (index 300) plus one extreme draw from the normal data
joint check d2: [0.2, 240.6] threshold 14.1 -> anomalies [1]
```

## 9.3 Failure prediction with calibration

A classifier's probabilities must mean what they say: among cases given 0.2, about 20 % should fail. Logistic regression
(fitted by Newton–Raphson/IRLS with L2 regularisation) is checked with a **reliability table**, the Brier score
(1/n) Σ (p − y)² and the expected calibration error. Per-prediction contributions β_j (x_j − μ_j)/σ_j are exact for a
linear model — and still only describe the model, not the machine.

```python
from quflow_mining.machine_learning.intelligence import LogisticRegression, calibration_table, split_conformal, permutation_importance, partial_dependence, EXPLANATION_NOTE
X = np.c_[rng.normal(4, 1.5, 4000), rng.normal(40, 15, 4000), rng.uniform(0, 8000, 4000)]   # vibration mm/s, oil Fe ppm, hours
logit = -9 + 0.9 * X[:, 0] + 0.04 * X[:, 1] + 0.0003 * X[:, 2]
y = (rng.random(4000) < 1 / (1 + np.exp(-logit))).astype(float)
lr = LogisticRegression(0.5).fit(X[:3000], y[:3000])
p = lr.predict(X[3000:])
cal = calibration_table(p, y[3000:], 5)
print(f"Brier {cal['brier']:.4f}  ECE {cal['ece']:.4f}")
for row in cal["table"]:
    print(f"  bin {row['bin']}: predicted {row['mean_predicted']:.3f} observed {row['observed_rate']:.3f} (n={row['n']})")
print("contributions (log-odds) for one machine:", {k: round(v, 2) for k, v in lr.contributions(X[3001]).items()})
```

*Verified output (executed at build, 0.00s):*

```text
Brier 0.0929  ECE 0.0112
  bin (0.0, 0.2): predicted 0.059 observed 0.067 (n=771)
  bin (0.2, 0.4): predicted 0.289 observed 0.299 (n=137)
  bin (0.4, 0.6): predicted 0.470 observed 0.510 (n=51)
  bin (0.6, 0.8): predicted 0.699 observed 0.688 (n=32)
  bin (0.8, 1.0): predicted 0.875 observed 1.000 (n=9)
contributions (log-odds) for one machine: {0: -1.1, 1: 0.2, 2: -0.49}
```

## 9.4 Uncertainty you can trust: conformal intervals

**Split conformal prediction** turns any point model into intervals with guaranteed coverage: fit on one part,
compute absolute residuals on a calibration part, and use their ⌈(n+1)(1−α)⌉-th smallest value q as the half-width.
For exchangeable data P(y ∈ [ŷ − q, ŷ + q]) ≥ 1 − α — whatever the model. (Under drift the guarantee is lost, and the SDK
says so.) Here: haul-cycle time = physics (route time) + an ML residual.

```python
from quflow_mining.machine_learning import Ridge, hybrid_physics_ml, physics_guard
from quflow_mining.machine_learning.trees import GradientBoosting
dist = rng.uniform(1.5, 6.0, 1500); queue = rng.poisson(2, 1500); rain = rng.random(1500) < 0.2
physics = 2 * dist / 25 * 60 + 4.5                                      # loaded+empty travel at 25 km/h + fixed times (min)
cycle = physics + 2.8 * queue + 3.0 * rain * dist / 4 + rng.normal(0, 0.8, 1500)
F = np.c_[dist, queue, rain.astype(float)]
hy = hybrid_physics_ml(physics, F, cycle)
print(f"residual RMSE: physics only {hy['residual_rmse_before']:.2f} min -> physics + ridge residual {hy['residual_rmse_after']:.2f} min")
cf = split_conformal(lambda: GradientBoosting(120, 0.1, 3), F, cycle - physics, F[:5], alpha=0.1)
print(f"90 % conformal half-width {cf['half_width']:.2f} min; first truck: {physics[0] + cf['prediction'][0]:.1f} min "
      f"[{physics[0] + cf['lower'][0]:.1f}, {physics[0] + cf['upper'][0]:.1f}] — {cf['assumption']}")
print("physics guard on recoveries:", physics_guard(np.array([0.88, 1.04, -0.02, 0.91]), 0.0, 1.0)["values"].tolist())
```

*Verified output (executed at build, 0.84s):*

```text
residual RMSE: physics only 7.43 min -> physics + ridge residual 0.87 min
90 % conformal half-width 1.44 min; first truck: 21.6 min [20.1, 23.0] — exchangeable data (not valid under drift)
physics guard on recoveries: [0.88, nan, nan, 0.91]
```

## 9.5 Explaining a model — and not over-claiming

**Permutation importance** measures how much the error grows when one feature is shuffled; **partial dependence** shows
the average prediction as one feature varies. Both describe the *model*. A haulage recommendation is explained by the
factors that actually entered the decision (travel, waiting, grade penalty, charging detour), and factors that did not
enter are listed as such — never invented.

```python
from quflow_mining.haulage import DispatchCandidate, recommend_dispatch
from quflow_mining.machine_learning.intelligence import explain_haulage
gb = GradientBoosting(120, 0.1, 3).fit(F, cycle - physics)
pi = permutation_importance(gb, F, cycle - physics, lambda a, b: float(np.mean((a - b) ** 2)))
print("permutation importance:", [(["distance", "queue", "rain"][r["feature"]], round(r["importance"], 2)) for r in pi])
print("partial dependence on queue length:", [(q, round(v, 2)) for q, v in partial_dependence(gb, F, 1, [0, 2, 4, 6])])
rec = recommend_dispatch("T12", [DispatchCandidate("S1", 6.0, 3, 3.2, "ore", 0.95), DispatchCandidate("S2", 9.0, 0, 3.2, "ore", 0.55)],
                         plant_grade_target=0.7, grade_weight_min_per_unit=8)
ex = explain_haulage(rec, congestion_min=1.5, available_shovels=2)
print("recommend", ex["recommendation"], "| used", ex["factors_used"], "| not used", ex["factors_not_used"], "| dominant", ex["dominant"])
print(EXPLANATION_NOTE)
```

*Verified output (executed at build, 5.43s):*

```text
permutation importance: [('queue', 28.92), ('rain', 2.72), ('distance', 0.39)]
partial dependence on queue length: [(0.0, 0.58), (2.0, 6.15), (4.0, 11.83), (6.0, 17.2)]
recommend S2 | used {'travel_time': 9.0, 'congestion': 1.5, 'equipment_availability': 2, 'grade_requirement': 1.1999999999999993} | not used ['destination_capacity', 'fuel'] | dominant expected_wait_min
Model explanation: shows which inputs the model's output is associated with. It is not a proven engineering cause; confirm with domain review before acting.
```

## 9.6 Governance: model cards and governed predictions

§19.4 requires recording training data, data versions, feature definitions, model version, validation method,
performance, calibration, uncertainty, applicability domain and deployment history. The governed predictor refuses
inputs outside the applicability domain, rejects outputs outside physical bounds, and logs every call. Spatial models
validated with random splits are refused at registration.

```python
from quflow_mining.machine_learning import ModelCard, ModelRegistry, data_fingerprint
from quflow_mining.machine_learning.intelligence import GovernedModelCard, GovernedPredictor
card = GovernedModelCard("cycle-residual", "1.2.0", "haul cycle time residual over route physics", data_fingerprint(F, cycle),
                         {"fms_cycles": "2026-10", "routes": "net-v7"}, {"distance": "one-way haul km", "queue": "trucks ahead",
                         "rain": "1 if rain flag"}, "grouped by shift, rolling origin", {"rmse_min": round(hy["residual_rmse_after"], 2)},
                         None, "split conformal 90 %", {"distance": (1.5, 6.0), "queue": (0, 9), "rain": (0, 1)}, (-5.0, 30.0))
gp = GovernedPredictor(gb, card, ["distance", "queue", "rain"])
out = gp.predict([[3.0, 2, 0], [9.5, 1, 0], [2.0, 30, 1]])
print("predictions", np.round(out["values"], 2).tolist(), out["reasons"])
card.deploy("dispatch-advisory (shadow mode)", "superintendent J. Doe")
print("deployments:", [d["environment"] for d in card.deployment_history], "| log:", gp.log[-1]["refused"], "refused")
reg = ModelRegistry()
try:
    reg.register(ModelCard("prospectivity", "1", "spatial prospectivity", "abc", ["mag"], "random 5-fold", {"acc": 0.9}, "district"))
except ValueError as e:
    print("registry refused:", e)
```

*Verified output (executed at build, 0.03s):*

```text
predictions [5.52, nan, nan] ['ok', 'out of applicability domain', 'out of applicability domain']
deployments: ['dispatch-advisory (shadow mode)'] | log: 2 refused
registry refused: spatial model validated with random CV: leakage risk, use spatial blocks
```

## 9.7 Quantum formulations: QUBO and Ising

A QUBO minimises xᵀQx over binary x. Constraints become penalties: an equality g(x) = b adds P(g(x) − b)²; an
inequality g(x) ≤ b first becomes an equality with **binary slack** s = Σ 2ᵏ s_k. Substituting x = (1 + σ)/2 gives the
equivalent Ising form Σ h_i σ_i + Σ J_ij σ_i σ_j. The conversion has a cost that must be reported: extra qubits for
slack, the penalty weight P (too small → infeasible ground states; too large → a flat landscape), and density.

```python
import itertools
from quflow_mining.optimisation.quantum import solve_exhaustive
from quflow_mining.optimisation.quantum_research import (dispatch_qubo, decode_dispatch, knapsack_qubo, knapsack_exact,
                                                          blending_qubo, decode_blend, pit_qubo, scaling_study, check_claims, GUARDRAIL)
cost = np.array([[4, 7, 9], [6, 3, 8], [5, 6, 2]], float)
cap = [1, 2, 1]
q = dispatch_qubo(cost, cap)
doc = q.documentation
print({k: doc[k] for k in ("original_problem", "constraint_encoding", "penalty_parameters")}, doc["problem_size"])
x, e, n = solve_exhaustive(q)
a, ok = decode_dispatch(x, 3, 3, cap)
brute = min(sum(cost[i, s] for i, s in enumerate(c)) for c in itertools.product(range(3), repeat=3) if all(c.count(k) <= cap[k] for k in range(3)))
print("QUBO ground state ->", a, "feasible", ok, "cost", sum(cost[i, s] for i, s in enumerate(a)), "| brute force", brute, f"| {n} states enumerated")
h_, J, off = q.to_ising()
print("Ising: |h| max", round(float(np.abs(h_).max()), 2), "couplings", int((np.abs(J) > 0).sum()))
print("knapsack DP", knapsack_exact([10, 7, 4, 9, 6], [5, 4, 2, 6, 3], 10)[0], "| QUBO ground", -solve_exhaustive(knapsack_qubo([10, 7, 4, 9, 6], [5, 4, 2, 6, 3], 10))[1])
bq = blending_qubo([0.8, 0.4], [5.0, 2.0], 3, 100.0, 600.0, 0.6)
print("blend from QUBO:", decode_blend(solve_exhaustive(bq)[0], 2, 3, 100.0), "t —", bq.documentation["warning"])
print("pit QUBO ground state:", solve_exhaustive(pit_qubo([-2, -2, -2, 9], [(3, 0), (3, 1), (3, 2)]))[0])
for row in scaling_study(lambda n: (dispatch_qubo(np.ones((n, 3)), [n] * 3), 3 * n), [2, 4, 8, 16]):
    print(f"  {row['size']:>2} trucks: {row['original_variables']:>3} assignment vars -> {row['qubo_binaries']:>3} qubits (x{row['overhead_ratio']:.2f}), density {row['density']:.2f}")
```

*Verified output (executed at build, 0.07s):*

```text
{'original_problem': 'capacitated truck-to-shovel dispatch', 'constraint_encoding': 'quadratic penalties; capacity via binary slack', 'penalty_parameters': {'P': 15.0}} {'original_variables': 9, 'qubo_binaries': 13, 'overhead_binaries': 4}
QUBO ground state -> [0, 1, 2] feasible True cost 9.0 | brute force 9.0 | 8192 states enumerated
Ising: |h| max 27.0 couplings 31
knapsack DP 20.0 | QUBO ground 20.0
blend from QUBO: [600.0, 0.0] t — continuous LP solves this exactly in milliseconds; the QUBO is coarse
pit QUBO ground state: [1, 1, 1, 1]
   2 trucks:   6 assignment vars ->  12 qubits (x2.00), density 0.36
   4 trucks:  12 assignment vars ->  21 qubits (x1.75), density 0.36
   8 trucks:  24 assignment vars ->  36 qubits (x1.50), density 0.35
  16 trucks:  48 assignment vars ->  63 qubits (x1.31), density 0.35
```

## 9.8 Benchmarking honestly

QAOA prepares |γ, β⟩ = ∏ₚ e^{−iβₚ Σ X} e^{−iγₚ H_C} |+⟩ⁿ and samples bitstrings; the SDK simulates it exactly with a
**statevector** (exponential memory, n ≤ 14), which measures what the algorithm would do — not quantum hardware. Every
solver (annealing, tabu, genetic algorithm, local search, simulated QAOA, exhaustive) is scored on the **original**
constraints against the exact classical reference, over several seeds, with runtime.

```python
from quflow_mining.optimisation.quantum_research import benchmark, qaoa_simulate
def score(x):
    a, ok = decode_dispatch(x, 3, 3, cap)
    return ok, float(sum(cost[i, s] for i, s in enumerate(a))) if ok else float("inf")
small = dispatch_qubo(np.array([[1, 5], [2, 4], [3, 9]], float), [2, 2])
qa = qaoa_simulate(small, p=1, grid=10, shots=500, seed=0, refine=20)
print(f"simulated QAOA p=1 on {small.n} qubits: P(optimal bitstring) {qa['prob_optimal']:.3f}, best sampled energy {qa['energy']:.1f}")
rec = benchmark(q, score, float(brute), "exhaustive classical enumeration", 0.0, seeds=(0, 1, 2), include_qaoa=False, name="dispatch")
for r in rec.results:
    print(f"  {r['solver']:<20} feasible {r['feasible_rate']:.2f}  best gap {r['best_gap']}  mean runtime {r['mean_runtime_s'] * 1e3:7.1f} ms")
print(rec.guardrail)
print("claim check:", check_claims("Quantum advantage demonstrated for haul dispatch"), "|", check_claims(GUARDRAIL))
```

*Verified output (executed at build, 1.13s):*

```text
simulated QAOA p=1 on 10 qubits: P(optimal bitstring) 0.001, best sampled energy 8.0
  simulated_annealing  feasible 1.00  best gap 0.0  mean runtime    35.5 ms
  tabu_search          feasible 1.00  best gap 0.0  mean runtime    25.2 ms
  genetic_algorithm    feasible 1.00  best gap 0.0  mean runtime   207.8 ms
  local_search         feasible 1.00  best gap 0.0  mean runtime     1.1 ms
  exhaustive_qubo      feasible 1.00  best gap 0.0  mean runtime    62.5 ms
No quantum advantage is claimed. Results come from classical solvers and classical simulation of QAOA on small instances; established mine-planning methods remain the reference.
claim check: ['quantum advantage'] | []
```

Simulated QAOA with one layer puts almost no probability on the optimal bitstring of a 10-qubit dispatch problem — the
penalty terms dominate its landscape. On instances this small, the exact classical method answers instantly and every heuristic finds the optimum; that is the
honest finding. The value of the research path is the **infrastructure** — documented formulations, penalties,
overheads and benchmarks — ready for when hardware and problem sizes make a fair comparison meaningful (§20.5).

**Labs:** use case 20 (labs 951–1000): QUBO construction, Ising equivalence, benchmarking against exact baselines.

---

# Part 10 — The platform: SDK, API, CLI, Studio, integrations, security and the road ahead (§21–§35)

The engines of Parts 1–9 become a product only when developers, planners and operators can use them safely. This part
covers the interfaces, the integration framework, security and safety, the 11 reference implementations, commercial
packaging, the roadmap and the acceptance criteria.

## 10.1 The Python SDK (§21)

The package follows the §21.1 layout (`client/`, `core/`, `geology/`, `resources/`, `planning/`, `equipment/`,
`haulage/`, `processing/`, `blending/`, `energy/`, `simulation/`, `optimisation/`, `machine_learning/`, `integrations/`,
`workflows/`, `analytics/`, `governance/`), is typed (`py.typed`), returns structured results, logs through the
`quflow_mining` logger, and renders results in notebooks. The illustrative workflow of §21.3 runs as written — except that
economic assumptions must be stated (there is no hidden default cost model):

```python
import os, tempfile
from quflow_mining import MiningProject
from quflow_mining.core import EconomicAssumptions, commodity
from quflow_mining.optimisation import MineOptimizer
from quflow_mining.planning import ProductionPlan
from quflow_mining.resources import synthetic_block_model
src = synthetic_block_model(10, 1, 5, seed=1)
path = os.path.join(tempfile.mkdtemp(), "resource_model.csv")
with open(path, "w") as fh:
    fh.write("i,j,k,density,grade,dx,dy,dz\n")
    for n in range(src.n):
        fh.write(f"{src.i[n]},{src.j[n]},{src.k[n]},{src.density[n]},{src.grade[n]},20,20,15\n")
project = MiningProject(name="Copper Mine Planning Study", commodity=commodity("copper", price=4.0))
project.import_block_model(path)                         # block size read from the dx/dy/dz columns
plan = ProductionPlan(mining_method="open_pit", planning_horizon=3, period_unit="years")
plan.set_constraints(mining_capacity=project.block_model.tonnes.sum() / 2.5, processing_capacity=project.block_model.tonnes.sum() / 6)
optimizer = MineOptimizer(objective="maximise_economic_value")
try:
    optimizer.solve(project=project, plan=plan)
except ValueError as e:
    print("refused:", e)
project.economics = EconomicAssumptions(mining_cost=3.0, processing_cost=15.0, discount_rate=0.1)
result = optimizer.solve(project=project, plan=plan)
print(result.status.value, round(result.objective_value), {k: v["status"].value for k, v in result.feasibility_report.items()})
print("audit chain intact:", project.audit.verify(), "| entries:", [e["action"] for e in project.audit.entries])
```

*Verified output (executed at build, 0.15s):*

```text
refused: economic assumptions required: pass econ=... or set project.economics
OPTIMAL 1593790 {'mathematical': 'PASS', 'engineering': 'NOT_ASSESSED', 'operational': 'NOT_ASSESSED', 'geotechnical': 'NOT_ASSESSED', 'commercial': 'PASS'}
audit chain intact: True | entries: ['project.create', 'block_model.import', 'schedule.solve']
```

Schemas, identifiers and orchestration support the SDK's guarantees: dataclass schemas produce JSON Schema and field
errors; identifiers are typed (`prj_…`, `sch_…`) or content-addressed; the orchestrator runs dependency levels, retries
transient failures and can run independent steps asynchronously.

```python
import asyncio
from quflow_mining.core.schemas import json_schema, validate, build
from quflow_mining.core.identifiers import new_id, content_id
from quflow_mining.workflows.orchestration import Orchestrator
from quflow_mining.planning.finance import PeriodPlan
print(json_schema(PeriodPlan)["required"], validate(PeriodPlan, {"moved_t": "3e7", "processed_t": 1e7, "colour": "red"}))
print(build(PeriodPlan, {"moved_t": 3e7, "processed_t": 1e7, "head_grade": 0.006}))
print(new_id("schedule")[:4], "| same content -> same id:", content_id("dataset", {"a": 1}) == content_id("dataset", {"a": 1}))
o = (Orchestrator().add("load_model", lambda: 32).add("load_prices", lambda: 4.0)
     .add("value_blocks", lambda n, p: n * p, needs=("load_model", "load_prices")).add("report", lambda v: f"value index {v}", needs=("value_blocks",)))
print(o.order(), "->", asyncio.run(o.run_async())["report"])
```

*Verified output (executed at build, 0.04s):*

```text
['moved_t', 'processed_t', 'head_grade'] ["missing field 'head_grade'", "unknown field 'colour'", "field 'moved_t' has the wrong type"]
PeriodPlan(moved_t=30000000.0, processed_t=10000000.0, head_grade=0.006, availability_factor=1.0)
sch_ | same content -> same id: True
[['load_model', 'load_prices'], ['value_blocks'], ['report']] -> value index 128.0
```

## 10.2 The REST API (§22)

`/api/v1/mining` implements every endpoint of §22 (59 paths, OpenAPI document generated from the live route table).
Every request needs an API key; roles grant permissions; resources are tenant-scoped — another organisation's id returns
404, indistinguishable from a missing one; bodies are validated (422 with field errors); lists paginate; long work
returns 202 with a job to poll. The client works in-process (notebooks, tests) or over HTTP, synchronously or with
asyncio.

```python
from quflow_mining.api import MiningAPI, BASE, SPEC_ENDPOINTS
from quflow_mining.governance import User
from quflow_mining.client import MiningClient, ClientConfig
from quflow_mining.client.api import ClientError
api = MiningAPI()
kp = api.issue_key(User("pat", "planner", "site-a"))
kv = api.issue_key(User("val", "viewer", "site-a"))
kx = api.issue_key(User("xen", "planner", "site-b"))
c = MiningClient(ClientConfig(None, kp), api)
p = c.request("POST", "/projects", {"name": "North pit study", "mining_method": "open_pit"})
print("project", p["id"], "| other tenant sees:", api.handle("GET", BASE + f"/projects/{p['id']}", None, kx)[0],
      "| viewer may create:", api.handle("POST", BASE + "/projects", {"name": "x"}, kv)[0], "| no key:", api.handle("GET", BASE + "/projects")[0])
try:
    c.request("POST", "/geology/geostatistics", {"xyz": [[0, 0, 0]]})
except ClientError as e:
    print("validation:", e.status, e.body["error"]["details"])
job = c.request("POST", "/planning/schedules", {"tonnes": [10, 10, 10], "values": [-5, -5, 30], "is_ore": [0, 0, 1], "grade": [0, 0, 1],
                                                "arcs": [[2, 0], [2, 1]], "periods": 2, "mine_capacity": 30, "plant_capacity": 10,
                                                "discount_rate": 0.1})
print("202 ->", job["job_id"][:4], "| result:", {k: v for k, v in c.wait_job(job["job_id"]).items() if k in ("status", "npv", "period_of")})
print("energy consumption with no data:", c.request("GET", "/energy/consumption"))
doc = c.request("GET", "/openapi.json")
print(len(SPEC_ENDPOINTS), "specified endpoints;", len(doc["paths"]), "paths in the OpenAPI document")
```

*Verified output (executed at build, 0.04s):*

```text
project prj_e9efa9bbdc | other tenant sees: 404 | viewer may create: 403 | no key: 401
validation: 422 ["missing field 'values'", "missing field 'targets'"]
202 -> job_ | result: {'status': 'OPTIMAL', 'npv': 18.18181818181818, 'period_of': [1, 1, 1]}
energy consumption with no data: {'status': 'NO_DATA', 'note': 'no energy records supplied; nothing fabricated'}
53 specified endpoints; 59 paths in the OpenAPI document
```

## 10.3 The CLI (§23)

`quflow mining <group> <action>` implements all 27 commands against a local **workspace** (`quflow-mining.json` plus
`.quflow/`), so runs are recorded with ids and `optimisation status/results` and `report export` work on real results.

```python
import subprocess, sys, json as _json
ws = tempfile.mkdtemp()
def q(*args):
    out = subprocess.run([sys.executable, "-m", "quflow_mining", "mining", "--workspace", ws, *args], capture_output=True, text=True,
                         env={**os.environ, "PYTHONPATH": os.path.abspath("quflow-mining-optimization")})
    return _json.loads(out.stdout) if out.stdout.strip()[:1] in "{[" else out.stdout
subprocess.run([sys.executable, "-m", "quflow_mining", "mining", "init", ws, "--name", "course demo"], capture_output=True,
               env={**os.environ, "PYTHONPATH": os.path.abspath("quflow-mining-optimization")})
csv_path = os.path.join(ws, "bm.csv")
with open(csv_path, "w") as fh:
    fh.write("XC,YC,ZC,DENSITY,CU,RESCAT,IJK\n" + "\n".join(f"{5 + 10 * i},5,{5 + 10 * k},2.7,{0.25 + 0.3 * (2 <= i <= 5) * (k + 1) / 3:.3f},{1 if k >= 2 else 2},{100 * k + i}"
                                                              for k in range(4) for i in range(8)) + "\n")
res = q("resource", "import", csv_path, "--format", "datamine_csv", "--dx", "10", "--dy", "10", "--dz", "10", "--grade-column", "CU")
pl = q("planning", "create", res["resource_id"], "--periods", "2", "--mining-capacity", "40000", "--processing-capacity", "15000")
run = q("planning", "optimise", pl["plan_id"])
print("resource", res["n_blocks"], "blocks | run", run["status"], "NPV", round(run["npv"]), "| feasibility", run["feasibility"])
print("status:", q("optimisation", "status"))
q("report", "export", "--output", os.path.join(ws, "report.md"))
rep_lines = open(os.path.join(ws, "report.md")).read().splitlines()
print([l for l in rep_lines if l.startswith("| run_")][0][:100], "…")
print([l for l in rep_lines if l.startswith(">")][0][:100], "…")
from quflow_mining.cli_mining import COMMANDS
print(len(COMMANDS), "commands:", ", ".join(COMMANDS[:9]), "…")
```

*Verified output (executed at build, 9.33s):*

```text
resource 32 blocks | run OPTIMAL NPV 473757 | feasibility {'mathematical': 'PASS', 'engineering': 'NOT_ASSESSED', 'operational': 'NOT_ASSESSED', 'geotechnical': 'NOT_ASSESSED', 'commercial': 'PASS'}
status: [{'run_id': 'run_8554dd8f', 'kind': 'schedule', 'status': 'SUCCEEDED'}]
| run_8554dd8f | schedule | SUCCEEDED | status=OPTIMAL, npv=473757.2339169572, gap=0.0, method=milp[ …
> Decision support. Optimised plans are candidates until reviewed; resources and reserves require Co …
27 commands: init, project create, dataset import, dataset validate, geology analyse, geology geostatistics, resource import, resource validate, planning create …
```

## 10.4 The Studio (§24)

The Studio is a single-page workspace served beside the API (`studio_wsgi(api)`) with the 24 sections of §24.1. Every
action is an editable JSON request prefilled with a SYNTHETIC example; every result has a raw-data view; purpose-built
views draw Gantt schedules, material flow, the haul network with the recommended path, Pareto fronts, energy bars,
grade–tonnage and forecast curves. The Mining Overview shows **NO DATA** for anything not connected — it never invents
operational values (§24.2).

```python
from quflow_mining.studio import SECTIONS, ACTIONS, studio_html
html = studio_html()
print(len(SECTIONS), "sections;", sum(len(v) for v in ACTIONS.values()), "actions; page", len(html) // 1024, "KB, no external assets")
for s in SECTIONS[:8]:
    print("  ", s, "->", [a[0] for a in ACTIONS.get(s, [])][:3])
from quflow_mining.analytics.dashboards import overview
ov = overview(production=[{"ore_t": 1.9e5, "waste_t": 4.1e5, "grade": 0.61}], plan=[{"ore_t": 2.0e5}])
print("overview KPIs with only production connected:", {k: v for k, v in ov["kpis"].items() if v is not None}, "| NO DATA:", ov["missing"][:4], "…")
```

*Verified output (executed at build, 0.00s):*

```text
24 sections; 53 actions; page 26 KB, no external assets
   Mining Overview -> []
   Projects and Operations -> ['Create project', 'List projects', 'Register dataset']
   Exploration Intelligence -> ['Grade distribution & top-cut', 'Uncertainty (SGS, async)']
   Geological Data -> ['Import drillholes', 'Validate drillholes (inline)', 'Ordinary kriging']
   Resource Models -> ['Import block model (Datamine-style CSV)', 'Validate latest', 'Grade–tonnage & statement']
   Mine Planning -> ['Scenario (assumptions recorded)', 'Pit shells & pushbacks']
   Extraction Sequencing -> ['Pit shells & pushbacks']
   Production Scheduling -> ['Schedule (async MILP)', 'Compare with another schedule']
overview KPIs with only production connected: {'total_production_t': 600000.0, 'planned_vs_actual': {'planned_ore_t': 200000.0, 'actual_ore_t': 190000.0, 'variance_pct': -5.0}, 'ore_t': 190000.0, 'waste_t': 410000.0, 'production_grade': 0.61} | NO DATA: ['equipment_utilisation', 'fleet_availability', 'haulage_tph', 'processing_tph'] …
```

## 10.5 Integrations and the competitive landscape (§25)

The adapter framework declares, for each integration, its category, direction, formats, status, required credentials or
licences, and whether a safety review is needed; registering a write adapter to a fleet/control system without a safety
review is refused. File interchange is implemented (block-model text formats, schedule CSV, GeoJSON, FMS cycle exports,
historian CSV, telemetry CSV); vendor APIs are catalogued, not connected. The landscape matrix classifies products — most
mining software vendors are **complementary platforms or partners**, not competitors.

```python
from quflow_mining.integrations.adapters import default_registry
from quflow_mining.integrations.landscape import LANDSCAPE, classify_counts
from quflow_mining.integrations.gis import network_to_geojson, network_from_geojson
from quflow_mining.haulage import Segment
from quflow_mining.core import CRS
for row in default_registry().table():
    print(f"  {row['name']:<24} {row['category']:<16} {row['direction']:<10} {row['status']}")
print(classify_counts())
print([(r["name"], r["classification"]) for r in LANDSCAPE if "direct competitor" in r["classification"]])
crs = CRS("EPSG:32735")
gj = network_to_geojson([Segment("Pit", "Crusher", 2400, 6.0)], {"Pit": (512300.0, 7012400.0), "Crusher": (514100.0, 7013900.0)}, crs)
net, _ = network_from_geojson(gj, crs)
print("GeoJSON round trip:", [(s.a, s.b, s.length_m, s.grade_pct) for s in net.segments], gj["crs"])
```

*Verified output (executed at build, 0.01s):*

```text
  geojson                  gis              read_write IMPLEMENTED
  block_model_text         mine_planning    read_write IMPLEMENTED
  schedule_csv             mine_planning    read_write IMPLEMENTED
  historian_csv            processing       read       IMPLEMENTED
  telemetry_csv_validated  telemetry        read       IMPLEMENTED
  fms_cycle_csv            fleet_management read       IMPLEMENTED
  fms_vendor_api_write     fleet_management write      NOT_IMPLEMENTED
{'direct competitor': 2, 'complementary platform': 14, 'scientific engine': 9, 'infrastructure provider': 6, 'data provider': 8, 'potential integration partner': 5}
[('GEOVIA Whittle', ['direct competitor', 'complementary platform']), ('Maptek Evolution', ['direct competitor', 'potential integration partner'])]
GeoJSON round trip: [('Pit', 'Crusher', 2400, 6.0)] {'type': 'name', 'properties': {'name': 'EPSG:32735'}}
```

## 10.6 Architecture, observability, security and safety (§26–§27)

The solver abstraction discovers backends, compiles problems, runs them, extracts values/duals/bounds/gaps, re-checks
feasibility independently and tracks runtime — with no dependence on one vendor. Observability emits JSON logs (secrets
redacted), Prometheus metrics and OpenTelemetry-style spans. Security covers keys, RBAC, tenancy, secrets, integrity
signing, retention and audit; safety covers hard constraints, human approval and the control boundary.

```python
import io
from quflow_mining.observability import structured_logger, instrumented_solve, METRICS
from quflow_mining.optimisation.lp import LinearProblem
from quflow_mining.governance import SafetyEnvelope, ControlBoundary, ApprovalWorkflow
from quflow_mining.governance.security import SecretStore, redact, sign, verify_signature, RetentionPolicy, verify_recommendation, route_for_approval, JurisdictionPolicy
from quflow_mining.exceptions import PermissionDenied
buf = io.StringIO()
structured_logger("qm-course", buf).info("dispatch run", extra={"fields": {"api_key": "qfm_" + "0" * 32, "trucks": 14}})
print(buf.getvalue().strip())
lp = LinearProblem("demo", "max"); lp.add_var("x", 0, 5); lp.add_var("y", 0, 5); lp.add_constraint({"x": 1, "y": 2}, "<=", 8, "cap"); lp.set_objective({"x": 3, "y": 2})
r = instrumented_solve(lp, "builtin")
print(r.summary(), "| metrics:", [l for l in METRICS.prometheus().splitlines() if l.startswith("quflow_mining_solves_total{")])
print(redact('{"password": "hunter2", "note": "ok"}'))
s = sign({"schedule": "v3", "npv": 2.47e6}, b"site-key")
s["payload"]["npv"] = 9e9
print("tampered export verifies:", verify_signature(s, b"site-key"))
env = SafetyEnvelope(exclusion_zones={"blast B7": [(0, 0), (60, 0), (60, 60), (0, 60)]}, closed_roads=["R4"], max_grade_pct=10)
print(verify_recommendation({"route": "via R4", "feasible": True}, env, {"waypoints": [(30, 30)], "road_ids": ["R4"], "segment_grades": [12]}))
try:
    ControlBoundary().send("set_truck_speed", {"truck": "T07", "kmh": 25})
except PermissionDenied as e:
    print("control boundary:", str(e)[:80], "…")
print(route_for_approval("dispatch_policy_change", ApprovalWorkflow(), User("pat", "planner", "site-a"), {"policy": "grade-steer v2"}))
print(JurisdictionPolicy("configured jurisdiction", "JORC 2012", {"rehabilitation_bond": True}, ["mining licence conditions"]).status())
```

*Verified output (executed at build, 0.01s):*

```text
{"ts": 1795680174.484, "level": "INFO", "logger": "qm-course", "msg": "dispatch run", "api_key": "***", "trucks": 14}
[builtin-simplex] OPTIMAL obj=18.0000 gap=0.00% nodes=0 verified=yes | metrics: ['quflow_mining_solves_total{solver="builtin-simplex",status="OPTIMAL"} 1.0']
{"password": "[REDACTED]", "note": "ok"}
tampered export verifies: False
{'route': 'via R4', 'feasible': False, 'status': 'REJECTED_SAFETY', 'violations': ['exclusion_zone:blast B7', 'closed_road:R4', 'grade_limit:12']}
control boundary: 'set_truck_speed' is a control action: the optimisation API cannot issue it. Use …
{'action': 'dispatch_policy_change', 'approval': 'PENDING', 'request_id': 'REQ-0001'}
{'jurisdiction': 'configured jurisdiction', 'reporting_code': 'JORC 2012', 'configured_requirements': ['rehabilitation_bond'], 'compliance_claim': 'none — configuration metadata only; legal and technical assessment required', 'reviewed': False, 'reviewed_by': None}
```

## 10.7 The 11 reference implementations (§29)

Each reference project runs end to end on SYNTHETIC data and returns the outputs §29 lists. Building them found and
fixed real defects — an underground scheduler that ignored fill-cure time when a stope was placed before its neighbour,
and a cut-off routine that held time fixed instead of material — which is exactly why reference implementations are
deliverables and not demos.

```python
from quflow_mining.reference_projects import PROJECTS
out = {k: f() for k, f in PROJECTS.items()}
print(" 1 open-pit:", out[1]["economic"]["status"], "verified", out[1]["verified"], "| scenarios", [(s["scenario"], round(s["npv"] / 1e6, 2)) for s in out[1]["scenario_comparison"]])
print(" 2 underground:", {m: (v["verified"], v["status"]) for m, v in out[2]["by_method"].items()})
print(" 3 truck-shovel:", out[3]["lp_status"], {k: round(v, 1) for k, v in out[3]["truck_assignments"].items()}, "simulated t/h", round(out[3]["simulated"]["tph"]))
print(" 4 routes:", {c: (" > ".join(v["path"]), round(v["time_min"], 1)) for c, v in out[4]["by_criterion"].items() if c in ("time", "distance")})
print(" 5 blending: P(off-spec) deterministic", out[5]["economic_comparison"]["p_off_spec_deterministic"], "robust", out[5]["economic_comparison"]["p_off_spec_robust"])
print(" 6 processing: recommended", out[6]["recommended_tph"], "t/h of", [x["tph"] for x in out[6]["candidate_settings"]])
print(" 7 energy:", out[7]["schedules"]["pumping"], "| VOD", round(out[7]["schedules"]["ventilation_on_demand_saving_kwh"]), "kWh/day")
print(" 8 integrated:", len(out[8]["pareto_designs"]), "Pareto designs; fleet scenarios on the front:", out[8]["fleet_scenarios"]["pareto"])
print(" 9 exploration: reported", out[9]["geological_predictions"]["reported"], "| campaign", out[9]["recommended_additional_data"]["campaign"])
print("10 twin:", out[10]["twin_status"], "| bottleneck", out[10]["bottleneck"], "| recommendation", out[10]["operational_recommendation"]["status"])
print("11 quantum:", [(r["solver"], r["best_gap"]) for r in out[11]["benchmark_report"]], "|", out[11]["conclusion"][:44], "…")
```

*Verified output (executed at build, 4.16s):*

```text
 1 open-pit: OPTIMAL verified True | scenarios [('base', 1.56), ('price -20%', 0.56), ('recovery -5%', 1.31), ('mining cost +15%', 1.47)]
 2 underground: {'sublevel_stoping': (True, 'HEURISTIC'), 'sublevel_caving': (True, 'HEURISTIC')}
 3 truck-shovel: OPTIMAL {'S1': 6.4, 'S2': 3.9, 'S3': 5.8} simulated t/h 6618
 4 routes: {'time': ('Pit > R2 > Crusher', 7.6), 'distance': ('Pit > R1 > Crusher', 7.8)}
 5 blending: P(off-spec) deterministic 0.5025 robust 0.01035
 6 processing: recommended 1300 t/h of [1000, 1100, 1200, 1300, 1400]
 7 energy: {'cost': 199.47000000000003, 'constant_rate_cost': 330.27} | VOD 8424 kWh/day
 8 integrated: 7 Pareto designs; fleet scenarios on the front: ['fleet12', 'fleet16', 'fleet8']
 9 exploration: reported spatial_cv | campaign ['T1', 'T3', 'T0']
10 twin: live digital twin (synchronised) | bottleneck haulage (plant starved) | recommendation PENDING_APPROVAL
11 quantum: [('simulated_annealing', np.float64(0.0)), ('tabu_search', np.float64(0.0)), ('genetic_algorithm', np.float64(0.0)), ('local_search', np.float64(0.0)), ('exhaustive_qubo', np.float64(0.0))] | No quantum advantage is claimed. Results com …
```

## 10.8 Commercial packaging, roadmap and acceptance (§31, §32, §30.7)

| Package | For | Core modules |
|---|---|---|
| A. Mining Developer | developers, researchers, start-ups | SDK core, data models, selected optimisers, examples, local execution |
| B. Planning & Optimisation Professional | planning engineers, consultants | scheduling, sequencing, scenarios, resource integration, equipment allocation |
| C. Operations Intelligence | operations teams | haulage, fleet analytics, equipment scheduling, simulation, processing links |
| D. Mineral Processing Intelligence | plants, metallurgists | process models, recovery, blending, stockpiles, energy |
| E. Mining Enterprise | multi-site operators | private deployment, integrations, governance, custom models, HPC/cloud, audit |
| F. Research & Quantum Lab | research institutions | research APIs, quantum-hybrid experiments, benchmarking, provenance |

Prices are deliberately not set: they must follow validated demand, compute economics, integration scope and support
(§31). The roadmap (§32) runs from the data foundation (Phase 1) to advanced intelligence (Phase 7); this build delivers
Phases 1–6 and the uncertainty, ML and quantum-research parts of Phase 7 — multi-site coordination and AI-assisted
scenario creation are not started.

§30.7 says a product is not complete because it shows a dashboard or produces an optimisation result. The acceptance
evidence, all executed above or in the test suite: correct data representation (Part 1), reliable ingestion with
rejection reports, valid engineering constraints, working algorithms checked against brute force and theory, real solver
execution (built-in simplex/branch-and-bound; HiGHS when installed), independent feasibility verification, reproducible
scenarios (seeds, fingerprints, common random numbers), traceable outputs (provenance and the audit chain), integration
through standard file formats and a real optimisation engine, working developer interfaces, security and audit controls,
and documented limitations (`docs/OPERATIONS.md`). No proprietary mining system is connected in this build; that is
stated rather than implied.

## 10.9 Summary: the 28 guardrails in one place

```python
from quflow_mining.guardrails import GUARDRAILS, check_index
assert check_index() == []
for n, text, sym, test in GUARDRAILS:
    print(f"{n:>2}. {text:<62} {sym.split('.')[-1].split(':')[0]}:{sym.split(':')[1]}")
```

*Verified output (executed at build, 0.01s):*

```text
 1. Optimisation does not produce a safe or executable plan by itself scheduling:feasibility_report
 2. Do not replace qualified geological interpretation             analysis:classify_domains
 3. Predicted mineralisation is not a resource or reserve          integration:promote_from_optimiser
 4. Do not ignore geological uncertainty                           integration:grade_tonnage_uncertainty
 5. Do not ignore mining precedence                                scheduling:verify_schedule
 6. Do not ignore geotechnical constraints (reported NOT_ASSESSED unless reviewed) scheduling:feasibility_report
 7. Mining methods have different constraints                      underground:METHOD_RULES
 8. Haulage respects road capacity and restrictions                advanced:road_capacity_check
 9. Equipment availability is not constant                         operations:assign_with_rules
10. Theoretical vs measured recovery kept apart                    unit_ops:metallurgical_accounting
11. Do not violate mass balance                                    unit_ops:node_balance
12. Higher throughput is not always more valuable                  processing:throughput_recovery_tradeoff
13. Energy optimisation preserves production                       systems:pump_schedule
14. Unvalidated ML predictions are not guaranteed values           intelligence:GovernedPredictor
15. Simulation results are not production results                  mine_to_plant:simulate_mine_to_plant
16. No global-optimum claim without proof                          advanced:anneal_schedule
17. Infeasible results are not concealed                           systems:fleet_charging
18. Scenarios compared on consistent assumptions                   integrated:compare_scenarios
19. Do not invent equipment telemetry                              dashboards:overview
20. Do not invent mine resource data                               integration:import_block_csv
21. No machinery commands through the optimisation API             governance:ControlBoundary
22. Do not bypass OEM controls or safety systems                   security:verify_recommendation
23. Do not expose confidential data (tenant isolation, redaction)  security:redact
24. No unsupported quantum-advantage claims                        quantum_research:check_claims
25. Integrate mature mining software instead of recreating it      landscape:LANDSCAPE
26. Do not build every module at once (phased roadmap)             engine:DECISION_CHAIN
27. Decision support, not autonomous control                       twin:SynchronisedTwin
28. Provenance for every important result                          provenance:AuditLog
```

**Next steps.** Work through the companion workbook (`Docs/labs/ZQL-40.md`): 1,000 executed labs across 20 use cases,
each derived from first principles and checked against the SDK.
