# ZQL-37 — Agriculture, Food Systems & Agritech: Decision Intelligence, Optimisation and Research Infrastructure
## Master Course and Product–Technical Blueprint for the QUFlow Category I Portfolio (I.1–I.5)

> **Module:** ZQL-37 | **Level:** Advanced (after ZQL-27 Industrial Optimization and ZQL-29 Financial Optimization)
> **Products:** I.1 Quantum Agriculture Optimization SDK · I.2 Farm Resource Planning SDK · I.3 Agricultural Supply-Chain SDK · I.4 Food Systems Logistics SDK · I.5 Agritech ML Research SDK
> **Code:** `quflow-optimization-core` (`quflow_optcore`), `quflow-agrifood` (`quflow_agrifood`). Pure Python + numpy, 0 external solvers required
> **Built:** 2026-11-19 | **Executed examples in this document:** 62 (every `python` block was run when the course was built, and its real output is shown below it)
> **Companion workbook:** [`Docs/labs/ZQL-37-Agriculture-Food-Systems-Agritech.md`](../labs/ZQL-37-Agriculture-Food-Systems-Agritech.md): 1,000 executed labs (20 use cases × 5 templates × 10 data variants)

---

## How to read this course

The course has two parts.

- **Part A: Product and technical blueprint.** What the five Category I products are, who they serve, how they
  divide responsibilities, the ontology, architecture, APIs, governance, MVP, roadmap, acceptance criteria and risks.
  Read it as the engineering specification of what is built in `quflow-agrifood`.
- **Part B: The 20 use cases.** One chapter per agricultural use case, from crop-mix planning to farm input
  allocation. Each chapter states the decision problem, derives the mathematics from first principles, shows
  executed examples on the real SDK, explains how to interpret the numbers, and lists the professional guardrails.
  Chapter *n* corresponds to labs (n−1)·50+1 … n·50 in the workbook.

Conventions used throughout:

| Symbol / term | Meaning |
|---|---|
| $x_{fc}$ | hectares of crop $c$ on field $f$ (decision variable) |
| $A_f,\ W,\ B,\ L$ | field area (ha), irrigation water (m³), operating budget (KSh), labour (person-days) |
| $ET_0,\ ET_c,\ ET_a$ | reference, crop and actual evapotranspiration (mm/day) |
| $TAW,\ RAW,\ D_r,\ K_s$ | total/readily available water, root-zone depletion (mm), water-stress coefficient |
| $K_y$ | FAO-33 yield-response factor |
| dual / shadow price $y_i$ | $\partial z^*/\partial b_i$: value of one more unit of resource $i$ |
| **Evidence labels** | MEASURED, OBSERVED, DECLARED, VERIFIED, CALCULATED, ESTIMATED, FORECAST, PREDICTED, SIMULATED, OPTIMIZED, APPROVED, EXECUTED, SYNTHETIC |

All crop, soil, price and weather values shipped with the SDK are **illustrative** (label ESTIMATED or SYNTHETIC).
They make the mathematics executable and must be replaced with locally validated data before any real decision.

### Learning outcomes

After this course you can:

1. Formulate agricultural resource-allocation problems (crop mix, land, water, fertilizer, feed, machinery, harvest,
   storage, distribution) as LP/MILP models, inspect them, solve them, and read binding constraints and shadow prices.
2. Compute crop-water requirements from first principles (FAO-56 Penman–Monteith, Kc, soil-water balance) and keep
   crop water demand, irrigation demand and delivered water apart.
3. Plan under uncertainty with scenarios, two-stage stochastic programming (VSS, EVPI) and mean–CVaR models.
4. Diagnose infeasibility honestly with irreducible infeasible subsets instead of relaxing hard constraints.
5. Build supply-chain controls: status-disciplined supply, explainable matching, procurement, aggregation and
   batch lineage with mass balance.
6. Model perishability and cold chains (Arrhenius/Q10 shelf life, excursions, FEFO, energy-aware precooling).
7. Validate agricultural ML properly (group, spatial and temporal splits, calibration, conformal intervals) and
   govern datasets (licences, consent, label provenance).
8. Formulate discrete subproblems as QUBOs, decode and verify samples, and benchmark them honestly against exact
   classical baselines.

### Contents

- Part A: Product and technical blueprint (A1–A14)
- Part B: Use cases
  1. Crop allocation and crop-mix planning
  2. Land-use optimization
  3. Fertilizer allocation
  4. Irrigation scheduling
  5. Water-resource optimization
  6. Agricultural supply-chain optimization
  7. Crop disease classification research
  8. Soil analysis and classification
  9. Weather-informed planning
  10. Livestock feed optimization
  11. Livestock breeding research
  12. Agricultural machinery scheduling
  13. Harvest planning
  14. Food-processing optimization
  15. Food distribution planning
  16. Food storage optimization
  17. Agricultural cold-chain planning
  18. Commodity portfolio analysis
  19. Yield forecasting research
  20. Farm input and resource allocation
- Closing: capstone, assessment and references

---

# PART A: PRODUCT AND TECHNICAL BLUEPRINT

## A1. Executive product definition

The Category I portfolio is **agricultural decision infrastructure**, not a farm-records app, a weather dashboard
or a collection of quantum algorithms. It converts agricultural data (fields, soils, crops, weather, prices,
supply, inventory, sensor and image data), operational constraints and economic objectives into explainable,
feasible and measurable decisions, with an honest record of the assumptions behind every number.

Four engines sit underneath five products:

| Engine | What it does | Main code |
|---|---|---|
| **Agricultural intelligence** | the facts: farms, fields, soils, crops, weather, units, provenance | `quflow_agrifood.domain`, `water`, `quflow_optcore.governance` |
| **Optimisation** | the decisions: LP/MILP formulation, solving, duals, infeasibility diagnosis, multi-objective | `quflow_optcore.lp`, `quflow_agrifood.optimization` |
| **Scenario and resilience** | the uncertainty: scenarios, two-stage stochastic programmes, CVaR, stress tests | `quflow_agrifood.optimization`, `water` |
| **Hybrid quantum–classical research** | QUBO/Ising formulations of discrete subproblems, benchmarked against exact methods | `quflow_optcore.qubo`, `quflow_agrifood.quantum` |

| Product | Primary responsibility | Package module | It does **not** own |
|---|---|---|---|
| **I.1 Quantum Agriculture Optimization** | the shared agricultural optimisation foundation: crop mix, land, rotation, irrigation and water allocation, fertilizer, feed, stochastic and risk-aware planning | `optimization`, `water`, `quantum` | farm operations records, logistics execution |
| **I.2 Farm Resource Planning** | farm-level resources and operations: ledgers, scheduling, machinery capacity, harvest plans, budgets and scenarios | `farm_planning` | generic solvers (it uses I.1 / core) |
| **I.3 Agricultural Supply-Chain** | sourcing, supply status, matching, procurement, aggregation, batch lineage, supplier evidence, commodity portfolios | `supply_chain` | warehouse and cold-chain execution (I.4) |
| **I.4 Food Systems Logistics** | perishability, cold chain, storage allocation, FEFO, processing, distribution, routing, refrigeration energy, food-loss accounting | `food_logistics` | sourcing contracts (I.3) |
| **I.5 Agritech ML Research** | dataset governance, data quality, agricultural features, honest validation, research genetics, model evidence | `ml_research`, `quflow_optcore.ml` | operational optimisation (consumes, never duplicates) |

The value proposition must hold **even if every computation is classical**. Quantum methods are an optional research
pathway for discrete subproblems and must earn their place with reproducible, end-to-end benchmarks.

## A2. Agricultural market problems

Agricultural decisions are interconnected decisions under uncertainty. The recurring structure is: *limited land,
water, capital, labour, machinery and storage; heterogeneous soils and fields; uncertain weather, yields and prices;
competing objectives (profit, food security, water, environment, risk)*. Concretely:

| Problem | Why it is hard | What the platform adds |
|---|---|---|
| Choosing a crop mix that the farm can actually execute | margins, water, budget and labour interact; best crop per hectare ≠ best crop per m³ | joint LP/MILP with field suitability, binding constraints and shadow prices |
| Allocating scarce water across fields, zones and seasons | crop water demand ≠ irrigation demand; capacity binds in time | FAO-56 balance + allocation LPs with value-of-water duals |
| Fertilizer under tight budgets | demand depends on soil supply; products bundle nutrients | nutrient balance that refuses to guess + least-cost blends + response-based allocation |
| Planning under drought and price risk | averages hide bad years | scenarios, VSS/EVPI, CVaR frontiers |
| Smallholder and cooperative coordination | fragmented holdings, shared inputs and transport | cooperative-level allocation with fairness floors, aggregation location models |
| Post-harvest loss | perishability, broken cold chains, poor matching of supply to demand | shelf-life models, excursion assessment, FEFO, storage and route optimisation, loss accounting |
| Trustworthy agricultural ML | leakage, domain shift, licensing, unverified labels | validation designs, calibration, conformal intervals, dataset governance |

## A3. Customer segments and jobs to be done

| Segment | Job to be done | First capabilities | Commercial model to test |
|---|---|---|---|
| Commercial farms | plan the season within water, budget and labour | crop allocation, irrigation scheduling, budgets | per-farm or per-hectare subscription |
| Smallholder cooperatives | share inputs, water and transport fairly; aggregate supply for buyers | cooperative allocation, aggregation, procurement | cooperative or group subscription, programme-funded |
| Irrigation schemes / water authorities | allocate water across zones and seasons; drought planning | allocation LPs, reservoir operation, drought stress tests | institutional licence |
| Agribusinesses and processors | source reliably; plan processing and storage | procurement, aggregation, processing mix, storage | enterprise licence + usage |
| Food distributors, cold-chain operators | reduce loss; keep the cold chain | shelf life, excursions, FEFO, routing, precooling | per-facility subscription |
| Agricultural consultants | serve many clients with reproducible analyses | SDK, scenario reports | professional tier |
| Research institutions | reproducible experiments, honest validation, QUBO benchmarking | ML research toolkit, benchmark harness | academic tier |
| Governments and development programmes | regional planning, resilience, transparent allocation rules | water and food-distribution allocation with equity floors | programme contracts |
| Agritech developers | embed optimisation in their apps | Python SDK, REST API, CLI | developer tier + API usage |

## A4. Competitive landscape and differentiation

The market is not empty. The classification below separates capability **categories**. Any statement about a named
vendor must be verified against its current public documentation before external use, and nothing here claims a
competitor lacks a feature.

| Category | Typical examples (publicly documented) | Typical strength | Where QUFlow differs |
|---|---|---|---|
| Farm-management and records platforms | Agworld, AGRIVI, FarmERP, Cropin, John Deere Operations Center, Climate FieldView | records, field operations, agronomic workflows, machinery data | formal optimisation with inspectable models, duals and IIS; developer-first |
| Irrigation decision support | CropManage (UC ANR), sensor/irrigation vendors' platforms | scheduling from sensors and ET | scheme-level allocation optimisation and scenario planning |
| Crop and water science models | FAO AquaCrop and AquaCrop-OSPy, DSSAT, APSIM, CROPWAT, pyfao56, WOFOST | validated biophysics | QUFlow **integrates** them through adapters and does not rebuild them |
| Agricultural supply-chain / traceability | SourceTrace, eProd, Farmforce, KOLTIVA, iProcure (Kenya) | onboarding, traceability, procurement workflows | optimisation of sourcing and aggregation, explicit supply status, lineage with mass balance |
| Cold-chain infrastructure (East Africa) | SokoFresh, BigCold Africa (operators) | physical storage capacity | software coordination layer that physical operators can embed |
| Agricultural ML / Earth observation | EOS Data Analytics, OneSoil, PlantVillage research, NASA Harvest | imagery, analytics | research infrastructure focused on validation discipline and governance |
| Mathematical solvers | HiGHS, CBC, SCIP, OR-Tools, Gurobi, CPLEX | solving at scale | QUFlow's `Model` is solver-independent, so these plug in as adapters |

**Defensible advantages to build:** (1) an agricultural optimisation ontology with explicit evidence labels and
units; (2) inspectable formulations with binding-constraint and shadow-price explanations; (3) honest infeasibility
handling; (4) scenario/risk planning tuned to smallholder and cooperative realities; (5) validation-first agricultural
ML infrastructure; (6) one shared core across five products; (7) a rigorous, benchmark-first quantum research pathway.

## A5. Product boundaries and integration contracts

```text
            I.5 Agritech ML Research ── validated predictions (yield, maturity, disease risk, quality) ──┐
                                                                                                          ▼
 data (fields, soils, weather, prices)──► I.1 Agriculture Optimization ──► optimised plans (OPTIMIZED) ──► I.2 Farm Resource Planning
                                                   ▲                                                         │ executes, records actuals
                                                   │ shared core: quflow_optcore (LP/MILP, QUBO, governance, ML)
                                                   ▼                                                         ▼
                                       I.3 Agricultural Supply-Chain ◄── expected harvest (status: EXPECTED) ─┘
                                                   │ shipment & storage requests (shared batch / order IDs)
                                                   ▼
                                       I.4 Food Systems Logistics ──► delivered, lost, rejected quantities
```

Integration rules:

- Predictions arrive with model ID, version, timestamp and uncertainty and keep the PREDICTED label in every
  downstream product.
- Expected harvest enters I.3 as `EXPECTED` supply, never as inventory.
- I.3 and I.4 share batch, order, location and product identifiers. Lineage is never overwritten.
- Only I.1/core build optimisation engines. I.2–I.5 call them.

## A6. Agricultural ontology and data model

| Group | Entities (selection) | Key rules |
|---|---|---|
| Organisation | Organisation, User, Project, Cooperative, Member | tenant boundary; role-based access |
| Land | Farm, Field, Plot, Management zone, Irrigation zone | area > 0, CRS explicit, boundary provenance |
| Soil | SoilProfile, SoilSample, SoilMeasurement | θWP < θFC, units, method, date, label MEASURED vs ESTIMATED |
| Crop | Crop, Variety, CropCalendar, GrowthStage, RotationRule | parameters versioned, region-specific, label ESTIMATED |
| Weather | Station, Observation, Forecast, ClimateScenario | forecast horizon and issue time; never treated as observation |
| Water | WaterSource, Allocation, Reservoir, Canal capacity | m³ ↔ mm·ha conversions explicit |
| Inputs | Fertilizer product, Feed ingredient, Price | composition fractions; dated, sourced prices |
| Resources | Machinery, Labour, ResourceLedger entries | total = available + reserved + allocated + unavailable |
| Supply chain | SupplyRecord (status), Demand, Match, PurchaseOrder, Batch, LineageEvent | status discipline, mass balance |
| Logistics | Facility, StorageZone, Lot, ShelfLifeModel, TemperatureReading, Excursion, Route | hard temperature compatibility, gaps reported |
| ML | DatasetCard, Sample, Label, Split, Model, Evaluation | licence, consent, label source, validation design |
| Decisions | Model (formulation), Run, Result, Recommendation, Approval, AuditEvent | fingerprint, status, binding constraints, hash-chained audit |

The following example shows the ontology in code: a synthetic farm with fields, soils and suitability, every value labelled.

```python
import sys
sys.path[:0] = ["quflow-optimization-core", "quflow-agrifood", "quflow-retail"]
import numpy as np
from quflow_agrifood import demo_farm, crop_library, soil_library
d = demo_farm(1, 4)
farm, crops = d["farm"], d["crops"]
print("data label:", d["label"], "| farm:", farm.name, "| total area", round(farm.area_ha, 1), "ha")
for f in farm.fields:
    print(f"  {f.id}: {f.area_ha} ha {f.soil.texture:10s} TAW={f.soil.taw_mm:6.1f} mm irrigable={f.irrigable} "
          f"soil label={f.soil.label}")
print("crops (ESTIMATED):", {c: (cr.yield_t_ha, cr.price_per_t, cr.cost_per_ha) for c, cr in crops.items()})
```

*Verified output (executed at build, 1.17s):*

```text
data label: SYNTHETIC | farm: Demonstration farm 1 (SYNTHETIC) | total area 36.5 ha
  F1: 10.3 ha loam       TAW= 135.0 mm irrigable=True soil label=ESTIMATED
  F2: 4.0 ha clay_loam  TAW= 126.0 mm irrigable=True soil label=ESTIMATED
  F3: 11.7 ha sandy_loam TAW=  80.0 mm irrigable=True soil label=ESTIMATED
  F4: 10.5 ha clay_loam  TAW= 126.0 mm irrigable=True soil label=ESTIMATED
crops (ESTIMATED): {'maize': (4.5, 30000, 55000), 'beans': (1.4, 90000, 45000), 'potato': (18.0, 15000, 160000), 'sorghum': (3.0, 32000, 38000)}
```

## A7. System architecture

```text
 Layer 1  Experience      Agriculture Studio · Python SDK · REST API · CLI · partner integrations
 Layer 2  Application     projects · organisations · workspaces · approvals · reporting
 Layer 3  Domain          farm & field registry · crop & soil · weather · resources · supply · logistics
 Layer 4  Science         FAO-56 water · shelf life · crop-model adapters (AquaCrop, DSSAT, APSIM) · ML evaluation
 Layer 5  Optimisation    Model builder · LP/MILP engine · duals & IIS · ε-constraint · scenarios · CVaR
 Layer 6  Quantum/hybrid  QUBO/Ising builders · SA baseline · backend adapters (Qiskit, D-Wave, Braket) · benchmarks
 Layer 7  Execution       job queue · workers · solver adapters (HiGHS, CBC, OR-Tools, commercial) · HPC
 Layer 8  Governance      identity · tenancy · evidence labels · units · provenance · hash-chained audit
```

The **control plane** (projects, users, permissions, job submission, audit) is separated from the **execution
plane** (solving, simulation, model training). A failing or slow optimisation job never blocks the control plane.
Long jobs run asynchronously and report status, and the `Result` object is returned with its fingerprint so it can be
reproduced.

The optimisation core is solver-independent. The bundled numpy simplex and branch-and-bound are exact for teaching,
pilot and test sizes (they reproduce dual values verified against finite differences in the test suite). Larger
models are handed through the same `Model` to HiGHS/CBC/SCIP/commercial solvers via adapters. The engine is honest
about its own limit: when the node limit is reached it reports `FEASIBLE` with a gap, never `OPTIMAL`.

```python
from quflow_optcore import Model
m = Model("wyndor", "max")
m.add_var("x"); m.add_var("y")
m.add_constraint({"x": 1}, "<=", 4, "plant1")
m.add_constraint({"y": 2}, "<=", 12, "plant2")
m.add_constraint({"x": 3, "y": 2}, "<=", 18, "plant3")
m.set_objective({"x": 3, "y": 5})
print(m.to_text())
r = m.solve()
print(r.summary())
print("values:", r.values, "| duals:", r.duals, "| fingerprint:", r.fingerprint[:16])
```

*Verified output (executed at build, 0.00s):*

```text
max +3·x +5·y
subject to:
  [plant1] +1·x <= 4
  [plant2] +2·y <= 12
  [plant3] +3·x +2·y <= 18
bounds: 2 variables, 0 integer
status=OPTIMAL objective=36 nodes=0 binding=['plant2', 'plant3']
values: {'x': 2.0, 'y': 6.0} | duals: {'plant1': 0.0, 'plant2': 1.5, 'plant3': 1.0} | fingerprint: 6d14c182f0ee94d8
```

## A8. Python SDK, REST API and CLI

**SDK namespaces (implemented):**

```python
from quflow_optcore import Model, explain, diagnose_infeasibility, epsilon_constraint, QUBO, AuditLog, Recommendation
from quflow_agrifood import demo_farm, crop_library, soil_library
from quflow_agrifood import optimization, water, farm_planning, supply_chain, food_logistics, ml_research, quantum
```

**REST API (versioned design, `/api/v1`):**

| Resource | Methods | Notes |
|---|---|---|
| `/projects`, `/farms`, `/fields` | CRUD | tenant-scoped; field area validated; boundaries as GeoJSON with CRS |
| `/soils`, `/crops`, `/weather` | CRUD + import | evidence label, source, date mandatory |
| `/optimizations` | POST (create problem), GET | returns the formulation (`to_text`) and fingerprint |
| `/optimizations/{id}/runs` | POST (async), GET status | 202 Accepted + job ID; webhook on completion |
| `/runs/{id}/result` | GET | status, objective, binding constraints, duals, conflict set if infeasible |
| `/scenarios` | CRUD, POST compare | scenarios preserve their assumptions |
| `/recommendations/{id}/transitions` | POST | OPTIMIZED → APPROVED/REJECTED/MODIFIED → EXECUTED with actor and reason |
| `/supply`, `/matches`, `/procurement`, `/batches` | CRUD + optimise | status and lineage rules enforced server-side |
| `/facilities`, `/lots`, `/telemetry`, `/excursions` | CRUD + ingest | gaps reported; excursions require assessment |
| `/datasets`, `/experiments`, `/models` | CRUD | licence check before training; validation design recorded |
| `/audit` | GET | hash-chain verification endpoint |

Errors use one schema: `code`, `message`, `stage`, `component`, `details`, `suggested_action`, `retryable`,
`expert_required` (see `QuflowError.to_dict()`).

**CLI (implemented subset):**

```bash
python -m quflow_agrifood.cli crops
python -m quflow_agrifood.cli crop-plan --seed 2 --fields 4 --show-model --json
python -m quflow_agrifood.cli et0 --tmax 21.5 --tmin 12.3 --rhmax 84 --rhmin 63 --u2 2.078 --rs 22.07 --lat 50.8 --doy 187 --z 100
```

```python
import io, contextlib
from quflow_agrifood import cli
buf = io.StringIO()
with contextlib.redirect_stdout(buf):
    cli.main(["et0", "--tmax", "21.5", "--tmin", "12.3", "--rhmax", "84", "--rhmin", "63", "--u2", "2.078",
              "--rs", "22.07", "--lat", "50.8", "--doy", "187", "--z", "100"])
print(buf.getvalue())
```

*Verified output (executed at build, 0.02s):*

```text
{
  "et0": 3.8801,
  "es": 1.9975,
  "ea": 1.4086,
  "vpd": 0.5889,
  "delta": 0.1221,
  "gamma": 0.0666,
  "ra": 41.0884,
  "rso": 30.8985,
  "rn": 13.2821,
  "rnl": 3.7118
}
```

The CLI reproduces FAO-56 Example 18 (Brussels, 6 July): the published reference value is ET₀ ≈ 3.9 mm/day.

## A9. Agriculture Optimization Studio (information architecture)

Navigation: Overview · Projects · Farms · Fields & Plots · Soil Intelligence · Crop Registry · Weather & Climate ·
Datasets · Crop Allocation · Land Optimization · Irrigation · Fertilizer · Resource Planning · Livestock Feed ·
Scenarios · Optimization Workbench · Quantum Research · Experiments · Results · Reports · SDK & APIs · Integrations ·
Governance.

The **optimisation builder** is a guided flow: select problem → planning area → crops/resources → import data (with
evidence labels) → resources → objectives → hard constraints → soft constraints (with penalties shown) → uncertainty
scenarios → backend → **validate the formulation** (data checks, units, an inspectable model) → run → results
(allocation, utilisation, binding constraints, shadow prices, scenario comparison) → approve, modify or reject with a
reason.

The **results workspace** always shows: recommended decision, main objective, binding constraints, available and
used resources, expected outcome (labelled MODEL ESTIMATE), costs, risks, assumptions, missing information and
alternatives. An accessible mode presents the same content in plain language for farmers and cooperative officers,
with offline capture and low-bandwidth sync.

## A10. Security, privacy and governance

- Tenancy at organisation level, with farm- and project-level roles (owner, manager, agronomist, field officer,
  researcher, developer, consultant) and attribute rules where needed (e.g. cooperative officers see member
  aggregates, not individual financials).
- Farm boundaries, production, soil, financial and contract data are private by default. Data sharing is explicit
  and revocable.
- Provenance on every value (source, date, method, unit, label, transformation). The audit log is append-only and
  hash-chained.
- Recommendations are never executed automatically. Water, fertilizer, feed and other safety- or environment-sensitive
  outputs require qualified review. No regulatory or agronomic certification is claimed without evidence.

```python
from quflow_optcore import Recommendation, AuditLog, QuflowError
log = AuditLog()
rec = Recommendation("plan-001", {"maize_ha": 6.0}, log, approvers=["agronomist"])
for actor, state, kw in [("farm_manager", "MODIFIED", {"reason": "field F2 waterlogged", "changes": {"maize_ha": 4.5}}),
                         ("agronomist", "APPROVED", {}), ("farm_manager", "EXECUTED", {})]:
    rec.transition(state, actor, **kw)
print([(e.actor, e.action) for e in log.events], "| audit valid:", log.verify())
try:
    Recommendation("plan-002", {}, log, approvers=["agronomist"]).transition("APPROVED", "intern")
except QuflowError as e:
    print(e.to_dict()["code"], "| expert required:", e.expert_required)
```

*Verified output (executed at build, 0.00s):*

```text
[('system', 'created'), ('farm_manager', 'modified'), ('agronomist', 'approved'), ('farm_manager', 'executed')] | audit valid: True
NOT_AUTHORISED | expert required: True
```

## A11. Build versus integrate

| Capability | Decision | Reason |
|---|---|---|
| Agricultural ontology, evidence labels, units, provenance | **Build** | core IP; cross-product consistency |
| Formulation layer, explanations (duals, IIS), scenarios, CVaR | **Build** | differentiation; small, well-understood maths |
| LP/MILP solving at scale | **Integrate** (HiGHS, CBC, SCIP, OR-Tools; Gurobi/CPLEX via licence) | mature, fast; the bundled engine stays the reference and test oracle |
| Crop growth and water models | **Integrate** (AquaCrop-OSPy, DSSAT, APSIM, pyfao56) | validated science; adapter must map units, calendars, soil layers |
| FAO-56 ET₀ and soil-water balance | **Build** (small, standard, verified against FAO examples) | needed everywhere, cheap to own |
| Weather and Earth observation data | **Integrate** (national met services such as KMD, Open-Meteo, NASA POWER, ERA5, Sentinel/Landsat) | licences, coverage, freshness differ, so they are recorded |
| GIS | **Integrate** (GeoPandas, Rasterio, GDAL, PostGIS) | mature |
| Quantum hardware and SDKs | **Integrate** (Qiskit, D-Wave Ocean, Braket, PennyLane) | optional; benchmarked |
| Farm records, payments, fleet telematics, WMS | **Integrate / out of scope** | owned by specialist systems |

## A12. African market applicability

Design decisions made for Kenyan and wider African conditions, without hard-coding them into the global core:

- **Smallholder and cooperative first.** Cooperative-level allocation (chapter 20) and aggregation (chapter 6) are
  first-class, because a cooperative coordinates many small farms with different land, soils and priorities.
- **Rain-fed reality.** Rain-fed fields cannot host irrigated crops in the model. Effective rain, onset uncertainty
  (chapter 9) and drought stress tests (chapter 4) are central.
- **Local units.** Bags, debes and crates must be declared per commodity and context (`PackagingRule`). There is no
  universal "bag = 90 kg".
- **Limited data.** Every input carries its evidence label. Soil-map estimates are distinguished from laboratory
  tests, and the SDK refuses fertilizer recommendations without soil data.
- **Connectivity.** Offline capture with later synchronisation. Heavy computation runs server-side, and results are
  compact and explainable.
- **Model transferability.** Parameters from other regions are never assumed valid. Validation designs that hold out
  regions (chapter 19) are the default.

## A13. MVP, roadmap and acceptance criteria

**MVP: Agricultural Resource and Crop Allocation Optimizer.** Farm/field/crop/soil/weather registries, resource
registry, crop-mix and land allocation with water, budget and labour constraints, classical optimisation with
binding-constraint explanations, scenario comparison, Python SDK, REST API, CLI and an initial Studio. Demonstration
workflows: (1) multi-field crop planning, (2) irrigation allocation under normal vs drought, (3) a classical-versus-
QUBO benchmark on a discrete crop-to-field problem.

| Phase | Deliverables | Acceptance gate |
|---|---|---|
| 0 Validation | interviews, data availability, priority use cases, geography | signed-off problem list with data sources |
| 1 Data foundation | registries, schemas, units, labels, validation | AC 1–13 pass |
| 2 Optimisation core | Model, solver, duals, IIS, explanations | random-LP dual tests and knapsack enumeration tests pass |
| 3 Crop & land | crop mix, suitability, rotation, multi-objective | demo workflow 1 reproducible |
| 4 Water & fertilizer | FAO-56, balance, allocation, blends | FAO-56 examples reproduced; workflow 2 |
| 5 SDK & Studio | SDK, REST, CLI, builder, results workspace | AC 34–36 |
| 6 Advanced planning | stochastic, CVaR, sensitivity | VSS ≥ 0, EVPI ≥ 0 in tests |
| 7 Quantum research | QUBO builders, benchmarks | decoded feasibility reported; classical baseline always present |
| 8 Ecosystem | I.2–I.5 integrations | shared IDs and labels preserved end-to-end |
| 9 Enterprise | private deployment, security hardening | security review, tenancy tests |

Acceptance criteria (selection; each has a test in `quflow-*/tests` or a lab):

| # | Criterion | Test method | Evidence | Pass/fail |
|---|---|---|---|---|
| 4 | Field areas validated | create field with area ≤ 0 | `QuflowError INVALID_FIELD_AREA` | error raised |
| 7 | Soil measurements keep units and provenance | `Quantity` without unit; illegal promotion | error raised | both rejected |
| 18–19 | Constraint violations and infeasibility detected | `model.check`, `diagnose_infeasibility` | conflict set | IIS contains the conflicting rows |
| 21 | Solver status correctly reported | node limit on hard MILP | status FEASIBLE + gap | never OPTIMAL without proof |
| 26 | Binding constraints inspectable | `explain()` | list with shadow prices | duals match finite differences |
| 32 | Unit conversion validated | `convert` across dimensions | `INCOMPATIBLE_UNITS` | rejected |
| 33 | Results reproducible | fingerprint + seeds | identical outputs | equal |
| 39 | Human review supported | `Recommendation` transitions | audit log | unauthorised approval rejected |
| 41–42 | Quantum formulations validated, with classical baselines | `quantum.compare` | MILP vs QUBO vs SA | decoded feasibility reported |
| 44 | Works without quantum hardware | full test suite with numpy only | 100% pass | pass |
| 45 | No unsupported claims | review of outputs | labels on every number | no yield/water/profit/advantage claims |

## A14. Risk register (summary)

| Risk | Likelihood | Impact | Early warning | Mitigation | Residual |
|---|---|---|---|---|---|
| Poor agricultural data | High | High | many ESTIMATED labels, failed quality checks | evidence labels, quality reports, refuse-to-guess | Medium |
| Over-simplified models | Medium | High | plans agronomists reject | expert review, crop-model adapters, explicit assumptions | Medium |
| Infeasible or fragile recommendations | Medium | Medium | infeasible runs, large sensitivity | IIS diagnosis, scenarios, CVaR | Low |
| Unit errors | Medium | High | magnitudes off by 10/1000 | explicit conversion functions, dimension checks | Low |
| Weather and price uncertainty | High | High | forecast errors | scenarios, stress tests, labels | Medium |
| Regional model transferability | High | High | region-holdout error ≫ random-split error | region holdouts, local validation | Medium |
| Quantum overpromising | Medium | High | claims without baselines | benchmark policy, decoded checks | Low |
| Solver licensing cost | Medium | Medium | commercial solver dependence | solver-independent `Model`, open-source defaults | Low |
| Farmer adoption, connectivity | High | High | low usage | accessible mode, offline sync, cooperative channel | Medium |
| Duplication across Category I | Medium | Medium | second solver/registry appears | shared core, architecture review | Low |
| Privacy of farm and commercial data | Medium | High | access anomalies | tenancy, RBAC/ABAC, audit | Low |
| Confusing simulated with observed results | Medium | High | reports without labels | labels enforced in outputs | Low |

---

# PART B: THE 20 USE CASES

## A15. Methods primer: proofs and checks behind Part B

### A15.1 Why VSS ≥ 0 and EVPI ≥ 0
Let $f(x,\xi)$ be profit, with first-stage $x$ and scenario $\xi$. **RP** $=\max_xE[f(x,\xi)]$. **EEV** $=E[f(\bar x,\xi)]$
where $\bar x$ is optimal for the mean scenario. Since $\bar x$ is one feasible choice in the RP maximisation,
$RP\ge EEV$, so $VSS=RP-EEV\ge0$. **WS** $=E[\max_xf(x,\xi)]$. For every $x$, $\max_{x'}f(x',\xi)\ge f(x,\xi)$, so taking
expectations and then the max over $x$ gives $WS\ge RP$, i.e. $EVPI\ge0$. Large VSS means planning on averages is
expensive. Large EVPI means better forecasts are valuable. VSS can be exactly 0 when the mean-value plan happens to be
optimal for the stochastic problem too (seed 3 below).

```python
import sys
sys.path[:0] = ["quflow-optimization-core", "quflow-agrifood", "quflow-retail"]
import numpy as np
from quflow_agrifood import crop_library
from quflow_agrifood.optimization import scenario_yields, stochastic_value_metrics
lib = crop_library(); c3 = {k: lib[k] for k in ["maize", "beans", "sorghum"]}
for seed in (1, 2, 3):
    mlt, pr = scenario_yields(c3, 12, seed=seed, drought_prob=0.3)
    s = stochastic_value_metrics(c3, 10, 450000, mlt, pr, contract_t={"maize": 12}, shortfall_penalty=1.6)
    vss, evpi = max(s["VSS"], 0.0), max(s["EVPI"], 0.0)       # clamp −0.0 rounding noise for display
    print(f"seed {seed}: EEV {s['EEV']:>10,.0f} ≤ RP {s['RP']:>10,.0f} ≤ WS {s['WS']:>10,.0f} | VSS {vss:>8,.0f} EVPI {evpi:>8,.0f}")
```

*Verified output (executed at build, 0.63s):*

```text
seed 1: EEV    516,970 ≤ RP    527,558 ≤ WS    592,042 | VSS   10,588 EVPI   64,483
seed 2: EEV    718,212 ≤ RP    718,400 ≤ WS    834,316 | VSS      188 EVPI  115,916
seed 3: EEV    546,621 ≤ RP    546,621 ≤ WS    626,359 | VSS        0 EVPI   79,738
```

### A15.2 CVaR as a linear programme
For losses $L$ with CDF $F$, $\text{CVaR}_\alpha=\min_\eta\{\eta+\frac{1}{1-\alpha}E[(L-\eta)^+]\}$, and the minimising η is
$\text{VaR}_\alpha$ (Rockafellar & Uryasev 2000). The proof: the derivative in η is $1-\frac{P(L>\eta)}{1-\alpha}$, which
vanishes where $P(L>\eta)=1-\alpha$, and the function is convex in η. With scenarios, $(L_s-\eta)^+$ becomes $u_s\ge
L_s-\eta,\ u_s\ge0$, which is linear, so mean–CVaR planning stays an LP.

```python
from quflow_optcore import ml
L = np.random.default_rng(4).standard_t(4, 20000) * 100
var, cvar = ml.var_cvar(L, 0.9)
etas = np.linspace(np.quantile(L, .5), np.quantile(L, .99), 400)
obj = [e + np.mean(np.maximum(L - e, 0)) / 0.1 for e in etas]
print(f"VaR90 {var:.2f} | CVaR90 {cvar:.2f} | min over η of RU objective {min(obj):.2f} at η={etas[int(np.argmin(obj))]:.2f}")
```

*Verified output (executed at build, 0.11s):*

```text
VaR90 153.63 | CVaR90 248.84 | min over η of RU objective 248.84 at η=153.84
```

### A15.3 Split-conformal coverage
With calibration residuals $R_1..R_n$ and a new residual $R_{n+1}$ exchangeable with them, the rank of $R_{n+1}$ is
uniform on $\{1,\dots,n+1\}$. So $P(R_{n+1}\le R_{(k)})=\frac{k}{n+1}$. Choosing $k=\lceil(n+1)(1-\alpha)\rceil$ gives
coverage $\ge1-\alpha$, with no distributional assumption. The guarantee is **marginal** (on average over cases) and
needs exchangeability, which is why splits by farm matter.

```python
rng = np.random.default_rng(9)
hits = []
for rep in range(4000):
    r = np.abs(rng.standard_t(3, 51))
    q = ml.conformal_interval(r[:50], alpha=0.1)
    hits.append(r[50] <= q)
print(f"empirical coverage over 4000 repetitions: {np.mean(hits):.3f} (exact value 46/51 = {46 / 51:.3f}; Monte Carlo sd ≈ 0.005)")
```

*Verified output (executed at build, 0.62s):*

```text
empirical coverage over 4000 repetitions: 0.902 (exact value 46/51 = 0.902; Monte Carlo sd ≈ 0.005)
```

### A15.4 Arrhenius kinetics and accumulated temperature effects
Deterioration rate $k(T)=A\exp(-E_a/RT)$, so $\ln k$ is linear in $1/T$. Over a temperature history, first-order quality
loss integrates rates: $\ln\frac{Q_0}{Q_t}=\int k(T(s))ds$. That is why the shelf-life consumed is the sum of rate factors
× time. Two lots with the same age can differ greatly in remaining life.

```python
from quflow_agrifood.food_logistics import ShelfLifeModel
m_ = ShelfLifeModel("demo", 200, 5, 70, 0, 30)
T = np.array([2, 5, 10, 15, 20, 25.])
lnk = np.log([m_.rate_factor(t) for t in T])
slope = np.polyfit(1 / (T + 273.15), lnk, 1)[0]
print(f"fitted slope of ln k vs 1/T = {slope:.1f}  (theory −Ea/R = {-70000 / 8.314:.1f})")
```

*Verified output (executed at build, 0.00s):*

```text
fitted slope of ln k vs 1/T = -8419.5  (theory −Ea/R = -8419.5)
```

### A15.5 Simplex correctness checks used in the test suite
The bundled engine is validated three ways. (1) Dual values match finite differences on random LPs. (2) MILP optima
match exhaustive enumeration on random knapsacks. (3) Known textbook problems reproduce published optima. Its pivoting
uses Dantzig's rule for speed and switches to Bland's rule after repeated degenerate pivots, which guarantees
termination (no cycling).

```python
from quflow_optcore import Model
bad, checked = 0, 0
rng = np.random.default_rng(11)
for t in range(40):
    m = Model("r", "max")
    for j in range(4):
        m.add_var(f"x{j}")
    for i in range(3):
        m.add_constraint({f"x{j}": float(rng.integers(1, 6)) for j in range(4)}, "<=", float(rng.integers(5, 20)), f"c{i}")
    m.set_objective({f"x{j}": float(rng.integers(1, 9)) for j in range(4)})
    r = m.solve()
    for c in m.constraints:
        up = m.copy(); next(x for x in up.constraints if x.name == c.name).rhs += 1e-4
        dn = m.copy(); next(x for x in dn.constraints if x.name == c.name).rhs -= 1e-4
        lo, hi = sorted([(up.solve().objective - r.objective) / 1e-4, (r.objective - dn.solve().objective) / 1e-4])
        checked += 1; bad += not (lo - 1e-3 <= r.duals[c.name] <= hi + 1e-3)
print(f"dual checks: {checked - bad}/{checked} within finite-difference bounds")
```

*Verified output (executed at build, 1.70s):*

```text
dual checks: 120/120 within finite-difference bounds
```

## Chapter 1: Crop Allocation and Crop-Mix Planning
*Product I.1 · Module `quflow_agrifood.optimization` · Labs 1–50*

### 1.1 The decision
Which crops should be grown, on which fields, and on how many hectares, given limited land, irrigation water, money
and labour, so that the farm meets its economic objective? This is the entry decision for the whole platform:
fertilizer, irrigation, machinery, harvest and procurement plans all follow from it. The users are farm managers,
cooperative planners, agronomists and consultants.

### 1.2 From first principles: the linear programme
Let $x_{fc}\ge0$ be hectares of crop $c$ on field $f$. For each feasible pair, the **gross margin** per hectare is

$$m_{fc}=s_{fc}\,Y_c\,P_c-K_c,$$

with suitability multiplier $s_{fc}$ (1 = typical, 0 = unsuitable), expected yield $Y_c$ (t/ha), farm-gate price
$P_c$ (KSh/t) and variable cost $K_c$ (KSh/ha). Seasonal irrigation water per hectare is
$w_c=10\cdot\max(0,ET_{c}-P_e)/\eta$ m³/ha, where the factor 10 converts mm over 1 ha into m³ and $\eta$ is application
efficiency. The model is

$$\max\ \sum_{f,c}m_{fc}x_{fc}\quad\text{s.t.}\quad
\begin{cases}
\sum_c x_{fc}\le A_f & \forall f\ \text{(land)}\\
\sum_{f\in\text{irrigable}}\sum_c w_c x_{fc}\le W & \text{(water)}\\
\sum_{f,c}K_c x_{fc}\le B & \text{(budget)}\\
\sum_{f,c}l_c x_{fc}\le L & \text{(labour)}\\
x_{fc}\ge 0,\ x_{fc}=0 \text{ if } s_{fc}=0.
\end{cases}$$

**Why the optimum sits at a vertex.** The feasible set $\{x: Ax\le b,\ x\ge0\}$ is a convex polyhedron. A linear
objective attains its maximum over a polytope at an extreme point. The simplex method walks from vertex to vertex,
improving the objective at every pivot. At the optimum, the set of tight (binding) constraints identifies the
**limiting resources**.

**Duality and shadow prices.** Every LP has a dual $\min b^\top y$ s.t. $A^\top y\ge c$, $y\ge0$. At optimality
$c^\top x^*=b^\top y^*$ (strong duality) and $y_i^*(b_i-a_i^\top x^*)=0$ (complementary slackness). $y_i^*$ is the
**shadow price**: the increase in optimal margin from one more unit of resource $i$, valid while the optimal basis is
unchanged. A non-binding resource has a shadow price of zero.

### 1.3 Worked example by hand
One field of 6 ha, maize and beans:

| | maize | beans |
|---|---|---|
| margin (KSh/ha) | 4.5·30,000 − 55,000 = 80,000 | 1.4·90,000 − 45,000 = 81,000 |
| water (m³/ha) | 5,000 | 3,500 |

With 21,000 m³ of water: the land line $x_m+x_b=6$ and the water line $5000x_m+3500x_b=21000$ intersect at
$x_m=0,\ x_b=6$ (water used 21,000). Beans dominate here because they earn more per hectare *and* per m³. If maize
earned 100,000/ha instead, the comparison would hinge on margin per m³ (20 vs 23.1). The code below checks the vertex logic and reads the duals.
Note the **degenerate** vertex: land and water are both tight, so the dual split between them is not unique. The
solver reports one valid split: water carries the whole value, KSh 81,000 / 3,500 = 23.14 per m³.

```python
from quflow_optcore import Model, explain
from quflow_agrifood import crop_library
lib = crop_library()
mz, bn = lib["maize"], lib["beans"]
m = Model("two-crop", "max")
m.add_var("maize", unit="ha"); m.add_var("beans", unit="ha")
m.add_constraint({"maize": 1, "beans": 1}, "<=", 6, "land", "field area (ha)")
m.add_constraint({"maize": mz.water_mm * 10, "beans": bn.water_mm * 10}, "<=", 21000, "water", "m3")
m.add_constraint({"maize": mz.cost_per_ha, "beans": bn.cost_per_ha}, "<=", 400000, "budget", "KSh")
m.set_objective({"maize": mz.gross_margin_ha, "beans": bn.gross_margin_ha})
r = m.solve()
print(m.to_text())
print(r.summary())
print("plan:", {k: round(v, 3) for k, v in r.values.items()})
print("explanation:", explain(m, r)["binding_constraints"])
```

*Verified output (executed at build, 0.00s):*

```text
max +80000·maize +81000·beans
subject to:
  [land] +1·maize +1·beans <= 6
  [water] +5000·maize +3500·beans <= 21000
  [budget] +55000·maize +45000·beans <= 400000
bounds: 2 variables, 0 integer
status=OPTIMAL objective=486000 nodes=0 binding=['land', 'water']
plan: {'maize': 0.0, 'beans': 6.0}
explanation: [{'name': 'land', 'shadow_price': 0.0, 'description': 'field area (ha)'}, {'name': 'water', 'shadow_price': 23.142857, 'description': 'm3'}]
```

### 1.4 The multi-field model in the SDK
`build_crop_allocation` builds the full model (suitability, rain-fed restrictions, optional minimum blocks, market caps,
minimum/maximum crop areas), and `solve_crop_allocation` solves and summarises it. Raises a structured error with the
conflict set if infeasible.

```python
from quflow_agrifood import demo_farm
from quflow_agrifood.optimization import solve_crop_allocation, crop_totals
d = demo_farm(1, 4)
plan = solve_crop_allocation(d["farm"], d["crops"])
print("plan (ha):", plan.table())
print("by crop:", crop_totals(plan))
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in plan.totals.items()})
ex = plan.explanation()
for b in ex["binding_constraints"]:
    print(f"  binding {b['name']:10s} shadow price {b['shadow_price']:>12,.3f}  ({b['description']})")
print("independent check (violations):", plan.model.check(plan.result.values))
```

*Verified output (executed at build, 0.01s):*

```text
plan (ha): [('F1', 'maize', 10.3), ('F3', 'beans', 11.7), ('F4', 'maize', 5.59)]
by crop: {'maize': 15.89, 'beans': 11.7}
{'area_ha': 27.59, 'objective': 2678386.0, 'water_used': 120400.0, 'water_utilisation': 1.0, 'budget_used': 1400450.0, 'budget_utilisation': 0.343, 'labour_used': 1417.05, 'labour_utilisation': 0.793}
  binding land[F1]   shadow price    2,700.000  (area of field F1 (ha))
  binding land[F3]   shadow price   17,440.000  (area of field F3 (ha))
  binding water      shadow price       20.320  (seasonal irrigation water available (m³))
independent check (violations): []
```

Read the shadow prices. In this demonstration, water is worth about KSh 20 per m³ at the margin. If an extra m³ of
water can be bought or pumped for less, the farm gains. Land on some fields has a positive value because it is the
better-suited land.

### 1.5 Integer extensions: minimum viable blocks and contracts
Real plans avoid slivers. A minimum block $b$ makes $x_{fc}$ **semi-continuous**: $x_{fc}=0$ or $b\le x_{fc}\le A_f$,
modelled with a binary $y_{fc}$: $b\,y_{fc}\le x_{fc}\le A_fy_{fc}$. Branch-and-bound solves the resulting MILP by
solving LP relaxations, branching on fractional binaries and pruning with bounds. `OPTIMAL` is reported only when
the tree is exhausted.

```python
p = solve_crop_allocation(d["farm"], d["crops"], min_block_ha=6.0)
print(p.result.status, f"objective {p.result.objective:,.0f}", "nodes", p.result.nodes, "gap", p.result.gap)
print("block plan:", p.table())
assert all(a >= 6.0 - 1e-6 for a in p.areas.values() if a > 1e-6)
print(f"margin cost of the 6 ha block rule: {plan.result.objective - p.result.objective:,.0f} KSh")
```

*Verified output (executed at build, 0.11s):*

```text
OPTIMAL objective 2,677,279 nodes 3 gap 0.0
block plan: [('F1', 'maize', 9.89), ('F3', 'beans', 11.7), ('F4', 'maize', 6.0)]
margin cost of the 6 ha block rule: 1,107 KSh
```

### 1.6 Risk: from expected margin to mean–CVaR
Expected-margin plans can concentrate on one crop. With yield scenarios $s$ (probability $p_s$) the loss
$L_s=-\pi_s(x)$ is linear in $x$, and CVaR at level $\alpha$ has the Rockafellar–Uryasev LP representation

$$\text{CVaR}_\alpha(L)=\min_{\eta}\ \eta+\frac{1}{1-\alpha}\sum_sp_s(L_s-\eta)^+ .$$

The mean–CVaR crop plan maximises $(1-\lambda)E[\pi]-\lambda\,\text{CVaR}_\alpha$. Sweeping $\lambda$ traces a
frontier. Every point gives up expected margin to reduce tail loss.

```python
from quflow_agrifood.optimization import scenario_yields, cvar_plan
crops3 = {k: lib[k] for k in ["maize", "beans", "sorghum"]}
mult, prob = scenario_yields(crops3, 40, seed=7, drought_prob=0.3)
for lam in (0.0, 0.3, 0.6):
    _, r, s = cvar_plan(crops3, 10, 450000, mult, prob, alpha=0.9, risk_weight=lam)
    print(f"lambda={lam:.1f} E[profit]={s['expected_profit']:>10,.0f} CVaR90 loss={s['CVaR_loss']:>10,.0f} "
          f"worst={s['worst']:>10,.0f} areas={ {k: round(v, 2) for k, v in s['areas'].items()} }")
```

*Verified output (executed at build, 0.17s):*

```text
lambda=0.0 E[profit]=   516,621 CVaR90 loss=  -100,883 worst=     3,895 areas={'maize': 0.0, 'beans': 10.0, 'sorghum': 0.0}
lambda=0.3 E[profit]=   510,371 CVaR90 loss=  -147,162 worst=   135,903 areas={'maize': 1.75, 'beans': 5.75, 'sorghum': 2.5}
lambda=0.6 E[profit]=   474,291 CVaR90 loss=  -182,053 worst=   142,002 areas={'maize': 0.12, 'beans': 1.95, 'sorghum': 7.93}
```

### 1.7 Data requirements, limitations, validation
- **Data:** field areas and boundaries, suitability (from soil, slope and climate evidence), crop yields, prices and
  costs (dated, sourced, local), water availability, labour, budget.
- **Limitations:** linear yield response (no diminishing returns per field), static prices, no explicit timing within
  the season. Chapters 3, 4, 9 and 13 relax these.
- **Validation:** independent constraint check, dual verification by finite differences (labs 3x), comparison with
  historical farm records and agronomist review. Simulated improvements are not observed improvements.

### 1.8 Guardrails
Recommendations are `OPTIMIZED` and need approval. Hard constraints are never relaxed silently. Crop parameters are
regional and labelled. Shadow prices are local.

## Chapter 2: Land-Use Optimization
*Product I.1 · Labs 51–100*

### 2.1 The decision
How should land be used across fields and seasons, given suitability, slope and conservation rules, rotation
requirements and multiple objectives (margin, water, soil protection)? Users include land-use planners, estates and
county programmes.

### 2.2 Separability and coupling
Without shared resources, land use separates by field: each field takes $\arg\max_c m_{fc}$. A shared constraint
couples the fields, and the decision rule becomes "rank by margin per unit of the scarce resource", which the LP
handles exactly. Unsuitable land uses are removed by setting $s_{fc}=0$, and their **opportunity cost** is
$z^*_{\text{free}}-z^*_{\text{restricted}}\ge0$.

```python
import copy
d = demo_farm(55, 5)
farm, crops = d["farm"], d["crops"]
free = solve_crop_allocation(farm, crops)
restricted = copy.deepcopy(farm)
for f in restricted.fields:
    if f.slope_pct > 6:
        for c, cr in crops.items():
            if cr.family in ("tuber", "solanaceae"):
                f.suitability[c] = 0.0
cons = solve_crop_allocation(restricted, crops)
print("free:", crop_totals(free), round(free.result.objective))
print("conservation:", crop_totals(cons), round(cons.result.objective))
print("opportunity cost of conservation:", round(free.result.objective - cons.result.objective))
```

*Verified output (executed at build, 0.02s):*

```text
free: {'beans': 2.6, 'potato': 9.9} 1428390
conservation: {'beans': 7.4, 'potato': 5.1} 1219206
opportunity cost of conservation: 209184
```

### 2.3 Rotation as a binary multi-season model
Variables $z_{fct}\in\{0,1\}$:

$$\sum_c z_{fct}=1,\qquad z_{f,c,t}+z_{f,c',t+1}\le1\ \ (c,c'\text{ same restricted family}),\qquad
\sum_{t\in\mathcal W}\sum_{c\in\text{legume}}z_{fct}\ge1 .$$

The first season respects the field's history. Each rule encodes agronomic knowledge (disease breaks, nitrogen
fixation) as an auditable constraint.

```python
from quflow_agrifood.optimization import build_rotation, rotation_table
crops4 = {c: lib[c] for c in ["maize", "beans", "potato", "cabbage"]}
rot = build_rotation({"A": 4.0, "B": 2.5}, crops4, 4, {"A": "maize", "B": "potato"}, legume_every=3)
rr = rot.solve()
print(rot.stats(), rr.status, f"{rr.objective:,.0f}")
print(rotation_table(rr))
free_rot = build_rotation({"A": 4.0, "B": 2.5}, crops4, 4, {"A": "maize", "B": "potato"},
                          no_repeat_families=()).solve()
print("cost of rotation rules:", round(free_rot.objective - rr.objective))
```

*Verified output (executed at build, 0.11s):*

```text
{'variables': 32, 'integer_variables': 32, 'constraints': 32, 'nonzeros': 82} OPTIMAL 3,061,500
{'A': ['potato', 'cabbage', 'beans', 'cabbage'], 'B': ['cabbage', 'potato', 'beans', 'cabbage']}
cost of rotation rules: 578500
```

### 2.4 Multi-objective land use: the ε-constraint method
Objectives conflict (margin vs water). A plan is Pareto-optimal if no plan is at least as good in all objectives and
better in one. The ε-constraint method solves $\max f_1$ s.t. $f_2\le\varepsilon$ for a grid of ε. Unlike weighted sums
it finds unsupported points on non-convex fronts, and it shows trade-off rates directly.

```python
import numpy as np
from quflow_optcore import epsilon_constraint
from quflow_agrifood.optimization import build_crop_allocation
d = demo_farm(70, 4)
m = build_crop_allocation(d["farm"], d["crops"], water_m3=1e9)
margin = dict(m.objective)
water = next(c.coeffs for c in m.constraints if c.name == "water")
pts = epsilon_constraint(m, margin, "max", water, "min", np.linspace(0.2, 1.0, 5) * d["farm"].water_m3)
for p in pts:
    print(f"water ≤ {p['epsilon']:>9,.0f} m3 -> margin {p['primary']:>11,.0f}")
rates = [(b['primary'] - a['primary']) / (b['secondary'] - a['secondary']) for a, b in zip(pts, pts[1:])]
print("KSh of margin per extra m3 along the front:", [round(x, 2) for x in rates])
```

*Verified output (executed at build, 0.08s):*

```text
water ≤    14,460 m3 -> margin     433,552
water ≤    28,920 m3 -> margin     858,827
water ≤    43,380 m3 -> margin   1,275,800
water ≤    57,840 m3 -> margin   1,639,403
water ≤    72,300 m3 -> margin   1,806,266
KSh of margin per extra m3 along the front: [29.41, 28.84, 25.15, 24.91]
```

### 2.5 Discrete land use as a QUBO (research)
Whole-field choices are binary and suit QUBO research. Encoding: $-\sum m_{fc}x_{fc}+P\sum_f(\sum_cx_{fc}-1)^2$. An
inequality (water) needs slack bits or an approximate penalty. Dropping it returns infeasible plans, which is why every
sample is decoded and checked against the original constraints.

```python
from quflow_agrifood import quantum
mg = np.array([[5, 3, 4], [2, 6, 3], [4, 4, 7.]]); w = np.array([[3, 1, 2], [2, 3, 1], [3, 2, 3.]])
out = quantum.compare(mg, w, 7, sweeps=200)
print("MILP:", out["milp"]); print("QUBO (no water term):", out.get("qubo_exact"))
print("SA runs:", [(s["objective"], s["feasible"]) for s in out["sa"]])
```

*Verified output (executed at build, 0.50s):*

```text
MILP: {'objective': 16.0, 'status': 'OPTIMAL', 'seconds': 0.006}
QUBO (no water term): {'objective': 18.0, 'onehot': True, 'water_used': 9.0, 'water_ok': False, 'feasible': False}
SA runs: [(18.0, False), (18.0, False), (18.0, False)]
```

The QUBO's "better" answer violates the water limit. The MILP is exact and instant at this size. That is the honest
baseline every quantum experiment must beat.

## Chapter 3: Fertilizer Allocation
*Product I.1 · Labs 101–150*

### 3.1 The decision
How much of which fertilizer products should each field receive, given crop nutrient demand, soil supply, product
composition, prices, budgets and environmental limits? Users are agronomists, input dealers and cooperatives.

### 3.2 Nutrient balance (refuse to guess)
Requirement per nutrient: $R_n=\max\big(0,\frac{D_n-S_n}{\eta_n}\big)$, with crop demand $D_n$, soil supply $S_n$ from a
soil test, and recovery efficiency $\eta_n$. Without $S_n$ there is no defensible recommendation, so the SDK raises
`MISSING_SOIL_DATA` with `expert_required=True`.

```python
from quflow_optcore import QuflowError
from quflow_agrifood import soil_library
from quflow_agrifood.optimization import fertilizer_requirement, fertilizer_blend
soil = soil_library()["loam"]
req = fertilizer_requirement(lib["maize"], soil.n_supply_kg_ha, soil.p_supply_kg_ha, soil.k_supply_kg_ha)
print("maize on loam (kg/ha):", {k: round(v, 1) for k, v in req.items()})
try:
    fertilizer_requirement(lib["maize"], None, 10, 10)
except QuflowError as e:
    print("refused:", e.code, "| expert required:", e.expert_required)
```

*Verified output (executed at build, 0.00s):*

```text
maize on loam (kg/ha): {'N': 120.0, 'P2O5': 160.0, 'K2O': 0.0}
refused: MISSING_SOIL_DATA | expert required: True
```

### 3.3 Least-cost blending LP
$$\min\sum_{p,f}c_pa_{pf}\ \text{s.t.}\ \sum_pg_{pn}a_{pf}\ge R_{fn}A_f,\quad \sum_pg_{pN}a_{pf}\le\kappa R_{fN}A_f,\quad
\sum_fa_{pf}\le\text{stock}_p,\quad \sum c_pa_{pf}\le B.$$

Because products bundle nutrients (DAP = 18-46-0), meeting P with DAP adds N. The N ceiling (environmental) can make
the problem infeasible unless a straight P source (TSP) exists. The duals price each nutrient.

```python
prods = {"DAP": {"N": .18, "P2O5": .46, "price": 95}, "TSP": {"P2O5": .46, "price": 115},
         "CAN": {"N": .26, "price": 60}, "MOP": {"K2O": .6, "price": 70}}
req_f = {"F1": req, "F2": fertilizer_requirement(lib["potato"], 40, 15, 60)}
mb, rb = fertilizer_blend(req_f, {"F1": 2.0, "F2": 1.5}, prods)
print(rb.summary())
print({k: round(v, 1) for k, v in rb.nonzero().items()})
print("nutrient prices (KSh/kg of nutrient):", {k: round(v, 2) for k, v in rb.duals.items() if v > 1e-9})
no_tsp = {k: v for k, v in prods.items() if k != "TSP"}
mb2, rb2 = fertilizer_blend({"F": {"N": 20, "P2O5": 90, "K2O": 0}}, {"F": 1.0}, no_tsp)
from quflow_optcore import diagnose_infeasibility
print("without TSP, low-N/high-P field:", rb2.status, diagnose_infeasibility(mb2))
```

*Verified output (executed at build, 0.04s):*

```text
status=OPTIMAL objective=249055 nodes=0 binding=['need[N,F1]', 'need[P2O5,F1]', 'need[N,F2]', 'need[P2O5,F2]', 'need[K2O,F2]']
{'a[DAP,F1]': 695.7, 'a[CAN,F1]': 441.5, 'a[DAP,F2]': 847.8, 'a[CAN,F2]': 682.3, 'a[MOP,F2]': 500.0}
nutrient prices (KSh/kg of nutrient): {'need[N,F1]': 230.77, 'need[P2O5,F1]': 116.22, 'need[N,F2]': 230.77, 'need[P2O5,F2]': 116.22, 'need[K2O,F2]': 116.67}
without TSP, low-N/high-P field: INFEASIBLE ['need[P2O5,F]', 'Ncap[F]']
```

### 3.4 Allocating scarce fertilizer by yield response
With a concave response $Y_f(N)=Y_{\max}(1-e^{-c(N+b)})$, the optimum of $\max\sum A_fpY_f(N_f)$ s.t.
$\sum A_fN_f\le T$ satisfies the **equi-marginal condition** $Y_f'(N_f)=\mu$ for all fields receiving N (Lagrange
multiplier $\mu$). Allocating increments greedily to the highest marginal response is optimal for separable concave
functions. Uniform allocation is not.

```python
Ymax, c, b, A = np.array([6., 4.5, 5.]), np.array([.02, .012, .03]), np.array([30., 20., 45.]), np.array([2., 3., 1.5])
Y = lambda f, n: Ymax[f] * (1 - np.exp(-c[f] * (n + b[f])))
N = np.zeros(3); left = 300.0
while True:
    g = [(Y(f, N[f] + 1) - Y(f, N[f])) if A[f] <= left else -1 for f in range(3)]
    f = int(np.argmax(g))
    if g[f] <= 0: break
    N[f] += 1; left -= A[f]
print("N (kg/ha):", N, "| marginal responses:", [round(float(Ymax[f] * c[f] * np.exp(-c[f] * (N[f] + b[f]))), 4) for f in range(3)])
print("production greedy:", round(sum(A * [Y(f, N[f]) for f in range(3)]), 3),
      "uniform:", round(sum(A * [Y(f, 300 / A.sum()) for f in range(3)]), 3))
```

*Verified output (executed at build, 0.02s):*

```text
N (kg/ha): [54. 54. 20.] | marginal responses: [0.0224, 0.0222, 0.0213]
production greedy: 24.142 uniform: 23.793
```

### 3.5 Guardrails
No fertilizer quantity from a crop name alone. Every requirement shows its soil data and its label. Budget conflicts
are reported as infeasible with the conflicting rows, never as silent under-dosing. No pesticide instructions are
generated. Response curves must be locally calibrated.

## Chapter 4: Irrigation Scheduling
*Products I.1/I.2 · Module `quflow_agrifood.water` · Labs 151–200*

### 4.1 The decision
When, and how much, to irrigate each field so the crop avoids harmful stress with the least water and energy. This
also means separating what the crop needs from what irrigation must supply.

### 4.2 Reference evapotranspiration (FAO-56)
Penman–Monteith (FAO-56 eq. 6):

$$ET_0=\frac{0.408\Delta(R_n-G)+\gamma\frac{900}{T+273}u_2(e_s-e_a)}{\Delta+\gamma(1+0.34u_2)}$$

- saturation vapour pressure $e^\circ(T)=0.6108\exp\!\big(\frac{17.27T}{T+237.3}\big)$ kPa, $e_s$ is its mean at
  $T_{max},T_{min}$, and actual vapour pressure $e_a$ comes from relative humidity;
- slope $\Delta=4098e^\circ(T)/(T+237.3)^2$, psychrometric constant $\gamma=0.000665P$, with
  $P=101.3\big(\frac{293-0.0065z}{293}\big)^{5.26}$;
- extraterrestrial radiation $R_a=\frac{24\cdot60}{\pi}G_{sc}d_r[\omega_s\sin\varphi\sin\delta+\cos\varphi\cos\delta\sin\omega_s]$;
- net radiation $R_n=(1-0.23)R_s-R_{nl}$ with
  $R_{nl}=\sigma\frac{T_{max,K}^4+T_{min,K}^4}{2}(0.34-0.14\sqrt{e_a})(1.35R_s/R_{so}-0.35)$.

```python
from quflow_agrifood import water
r = water.et0_penman_monteith(21.5, 12.3, 84, 63, 2.078, 22.07, 50.8, 187, 100)
print({k: round(v, 3) for k, v in r.items()})
print("FAO-56 Example 18 publishes ET0 = 3.9 mm/day; Ra (Example 8, lat -20, 3 Sep):",
      round(water.extraterrestrial_radiation(-20, 246), 2), "MJ/m2/day (published 32.2)")
print("Hargreaves fallback (temperature only):", round(water.et0_hargreaves(21.5, 12.3, 50.8, 187), 3))
```

*Verified output (executed at build, 0.00s):*

```text
{'et0': 3.88, 'es': 1.997, 'ea': 1.409, 'vpd': 0.589, 'delta': 0.122, 'gamma': 0.067, 'ra': 41.088, 'rso': 30.898, 'rn': 13.282, 'rnl': 3.712}
FAO-56 Example 18 publishes ET0 = 3.9 mm/day; Ra (Example 8, lat -20, 3 Sep): 32.19 MJ/m2/day (published 32.2)
Hargreaves fallback (temperature only): 4.058
```

### 4.3 Crop coefficients and crop water demand
$ET_c=K_cET_0$, with $K_c$ flat at $K_{c,ini}$, rising linearly through development, flat at $K_{c,mid}$, then
falling to $K_{c,end}$. Crop water demand ($\sum ET_c$) is **not** irrigation demand: effective rain and soil storage
supply part of it.

### 4.4 Root-zone water balance and stress
$$D_{r,i}=D_{r,i-1}-P_{e,i}-I_i+ET_{a,i}+DP_i,\qquad 0\le D_r\le TAW=1000(\theta_{FC}-\theta_{WP})Z_r$$

$$K_s=\begin{cases}1& D_r\le RAW=p\cdot TAW\\ \frac{TAW-D_r}{(1-p)TAW}& D_r>RAW\end{cases},\qquad ET_a=K_sK_cET_0 .$$

A RAW-triggered schedule irrigates when $D_r$ reaches RAW and refills the root zone. Gross irrigation is net divided by
efficiency. Relative yield follows FAO-33: $1-Y_a/Y_m=K_y(1-ET_a/ET_c)$.

```python
crop, soil = lib["maize"], soil_library()["loam"]
kc = water.kc_curve(crop.season_days, crop.kc, crop.stages)
w = water.synthetic_weather(crop.season_days, seed=3)
full = water.soil_water_balance(w["et0"], w["rain"], kc, soil.taw_mm, p=0.5, efficiency=0.7)
dry = water.soil_water_balance(w["et0"], w["rain"], kc, soil.taw_mm, p=0.5, irrigate=False)
late = water.soil_water_balance(w["et0"], w["rain"], kc, soil.taw_mm, p=0.5, efficiency=0.7, trigger_fraction=0.7)
for name, rr in (("RAW-triggered", full), ("deficit (70% TAW)", late), ("rain-fed", dry)):
    print(f"{name:18s} ETc={rr['etc_mm']:.0f} ETa={rr['eta_mm']:.0f} rain={rr['rain_mm']:.0f} eff.rain={rr['eff_rain_mm']:.0f} "
          f"net={rr['net_irrigation_mm']:.0f} gross={rr['gross_irrigation_mm']:.0f} events={rr['events']} "
          f"stress days={rr['stress_days']} rel.yield={water.yield_response(rr['eta_mm'], rr['etc_mm'], crop.ky):.3f}")
```

*Verified output (executed at build, 0.03s):*

```text
RAW-triggered      ETc=446 ETa=446 rain=225 eff.rain=161 net=279 gross=399 events=4 stress days=0 rel.yield=1.000
deficit (70% TAW)  ETc=446 ETa=421 rain=225 eff.rain=161 net=286 gross=408 events=3 stress days=25 rel.yield=0.931
rain-fed           ETc=446 ETa=249 rain=225 eff.rain=161 net=0 gross=0 events=0 stress days=62 rel.yield=0.448
```

### 4.5 Drought planning
Weather is uncertain. Running the balance over seeded scenarios gives a distribution of irrigation needs. Storage,
pump hours and water rights should be sized on a stated quantile (e.g. P90 of dry years), not on the average.

### 4.6 Guardrails
Label the ET₀ method and data source. A schedule is a recommendation: actual applied water is recorded separately.
Pumps and valves are never driven directly without an authorised control integration with safety interlocks.

## Chapter 5: Water-Resource Optimization
*Product I.1 · Labs 201–250*

### 5.1 The decision
How should a scheme, cooperative or estate allocate a limited seasonal water budget across zones, periods and
users, given conveyance capacity, protected minimums and storage?

### 5.2 The linear value of water
Under FAO-33, zone revenue $V_z(q)=R_z\big(1-K_{y,z}(1-q/D_z)\big)$ for $0\le q\le D_z$, with a constant marginal
value $R_zK_{y,z}/D_z$. Hence

$$\max\sum_z\frac{R_zK_{y,z}}{D_z}q_z+\sum_zR_z(1-K_{y,z})\quad\text{s.t.}\quad\sum_zq_z\le W,\ 0\le q_z\le D_z,\ q_z\ge m_zD_z .$$

Without minimums, the optimum fills zones in decreasing marginal value, and the dual of $W$ equals the marginal value
of the partially served zone.

```python
from quflow_agrifood.optimization import irrigation_allocation
zones = {"Z1": {"demand_m3": 5000, "revenue": 400000, "ky": 1.25},
         "Z2": {"demand_m3": 4000, "revenue": 300000, "ky": 0.9},
         "Z3": {"demand_m3": 6000, "revenue": 350000, "ky": 1.1}}
print("marginal values:", {z: round(d["revenue"] * d["ky"] / d["demand_m3"], 2) for z, d in zones.items()})
m5, r5 = irrigation_allocation(zones, 11000)
print(r5.summary(), {k: round(v) for k, v in r5.nonzero().items()}, "water dual:", round(r5.duals["water"], 3))
zones_eq = {z: {**d, "min_frac": 0.3} for z, d in zones.items()}
m6, r6 = irrigation_allocation(zones_eq, 11000)
print("with 30% guarantees:", {k: round(v) for k, v in r6.nonzero().items()},
      "| cost of fairness:", round(r5.objective - r6.objective))
```

*Verified output (executed at build, 0.00s):*

```text
marginal values: {'Z1': 100.0, 'Z2': 67.5, 'Z3': 64.17}
status=OPTIMAL objective=793333 nodes=0 binding=['water'] {'q[Z1,0]': 5000, 'q[Z2,0]': 4000, 'q[Z3,0]': 2000} water dual: 64.167
with 30% guarantees: {'q[Z1,0]': 5000, 'q[Z2,0]': 4000, 'q[Z3,0]': 2000} | cost of fairness: 0
```

### 5.3 Time: conveyance capacity and storage
With periods, $q_{zt}\le D_z/T$ and $\sum_zq_{zt}\le K_t$. Positive capacity duals with a zero water dual mean the
bottleneck is infrastructure, not supply. A reservoir adds the balance
$S_t=(1-e)S_{t-1}+\text{inflow}_t-\text{release}_t-\text{spill}_t$, $0\le S_t\le S_{\max}$, so water is carried from
wet to dry seasons at the cost of evaporation.

```python
m7, r7 = irrigation_allocation(zones, 13000, periods=3, period_cap=[3000, 5000, 3500])
print(r7.summary())
print("water dual:", round(r7.duals["water"], 3), "| capacity duals:",
      {k: round(v, 3) for k, v in r7.duals.items() if k.startswith("cap") and v > 1e-9})
from quflow_optcore import convert, water_depth_to_volume
print("400 mm over 25 ha =", water_depth_to_volume(400, 25), "m3 =", convert(water_depth_to_volume(400, 25), "m3", "ML"), "ML")
```

*Verified output (executed at build, 0.00s):*

```text
status=OPTIMAL objective=825417 nodes=0 binding=['cap[0]', 'cap[1]', 'cap[2]']
water dual: 0.0 | capacity duals: {'cap[0]': 67.5, 'cap[1]': 64.167, 'cap[2]': 64.167}
400 mm over 25 ha = 100000.0 m3 = 100.0 ML
```

### 5.4 Guardrails
Ky values and revenues are assumptions to state. Equity rules are policy and the model prices them. Water quantities
always carry units, converted with explicit functions. Allocation proposals go to the scheme committee and are never
applied to gates automatically.


## Chapter 6: Agricultural Supply-Chain Optimization
*Product I.3 · Module `quflow_agrifood.supply_chain` · Labs 251–300*

### 6.1 The decision
What to source, from whom, in what quantity, at what quality, by when, through which collection centres, and how to
trace every kilogram afterwards. Users: cooperatives, aggregators, processors, exporters and development programmes.

### 6.2 Supply status discipline
Supply records carry evidence states. **Confirmed**: MEASURED (weighed) or INSPECTED. **Unconfirmed**: DECLARED,
EXPECTED and PREDICTED. **Committed**: CONTRACTED, RESERVED and COMMITTED. Procurable supply is

$$\text{procurable}=\max\big(0,\ \text{confirmed}-\text{committed}\big),$$

and expected harvest is never inventory.

```python
from quflow_agrifood.supply_chain import SupplyRecord, supply_position, match
recs = [SupplyRecord("coopA", "maize", 120, "INSPECTED", "G1"), SupplyRecord("coopB", "maize", 80, "DECLARED", "G2"),
        SupplyRecord("trader", "maize", 60, "MEASURED", "UNGRADED"), SupplyRecord("estate", "maize", 50, "EXPECTED", "G1", 9),
        SupplyRecord("coopA", "maize", 30, "CONTRACTED", "G1")]
print({k: v for k, v in supply_position(recs, "maize").items() if v})
res = match(recs, "maize", 150, "G2", 5)
for row in res["rows"]:
    print(f"  {row['supplier']:7s} {row['qty']:5.0f} t eligible={row['eligible']!s:5s} {row['reasons']}")
print("eligible:", res["eligible_t"], "t | shortfall:", res["shortfall_t"], "t")
```

*Verified output (executed at build, 0.00s):*

```text
{'MEASURED': 60.0, 'INSPECTED': 120.0, 'DECLARED': 80.0, 'EXPECTED': 50.0, 'CONTRACTED': 30.0, 'confirmed_uncommitted': 150.0, 'unconfirmed': 130.0}
  coopA     120 t eligible=True  []
  coopB      80 t eligible=False ['status DECLARED']
  trader     60 t eligible=False ['grade UNGRADED<G2']
  estate     50 t eligible=False ['timing', 'status EXPECTED']
  coopA      30 t eligible=False ['status CONTRACTED', 'already committed']
eligible: 120.0 t | shortfall: 30.0 t
```

Ungraded maize does not satisfy a G2 requirement until it is assessed. Matching on the commodity name alone would
promise quality nobody has checked.

### 6.3 Procurement optimisation
$$\min\sum_s(p_s+\tau_s)q_s\ \text{s.t.}\ \sum_s\rho_sq_s\ge D,\ q_s\le u_s,\ q_s\le\sigma D,\ m\,y_s\le q_s\le u_sy_s,\ \sum y_s\le k .$$

With $\rho_s=1$ quantities are ordered quantities. With $\rho_s$ = reliability, the plan covers *expected delivered*
demand. The share cap σ buys resilience, and its cost (versus cost-only) is the **price of resilience**.

```python
from quflow_agrifood.supply_chain import procurement_plan
sup = {"A": {"capacity": 200, "price": 30000, "transport": 800, "reliability": .95},
       "B": {"capacity": 150, "price": 29500, "transport": 1500, "reliability": .80},
       "C": {"capacity": 100, "price": 31000, "transport": 300, "reliability": .99}}
for name, kw in [("cost only", {}), ("max 50% per supplier", {"max_share": 0.5}),
                 ("+ reliability haircut", {"max_share": 0.5, "reliability_haircut": True})]:
    _, r = procurement_plan(sup, 300, **kw)
    print(f"{name:22s} {r.status} cost={r.objective:>12,.0f} plan={ {k[2:-1]: round(v, 1) for k, v in r.nonzero().items() if k.startswith('q[')} }")
```

*Verified output (executed at build, 0.01s):*

```text
cost only              OPTIMAL cost=   9,260,000 plan={'A': 200.0, 'B': 100.0}
max 50% per supplier   OPTIMAL cost=   9,270,000 plan={'A': 150.0, 'B': 150.0}
+ reliability haircut  OPTIMAL cost=  10,016,875 plan={'A': 150.0, 'B': 73.1, 'C': 100.0}
```

### 6.4 Aggregation: capacitated facility location
$$\min\sum_cF_cy_c+\sum_{p,c}(\kappa d_{pc}+h_c)s_pa_{pc}\ \ \text{s.t.}\ \sum_ca_{pc}=1,\ \sum_ps_pa_{pc}\le K_cy_c,\ a_{pc}\le y_c .$$

The tighter linking $a_{pc}\le y_c$ strengthens the LP relaxation, which speeds up branch-and-bound. Recommended sites
are optimal **among candidates**. Whether land can actually be acquired and accessed is checked separately.

```python
import numpy as np
from quflow_agrifood.supply_chain import aggregation_plan
rng = np.random.default_rng(4)
prod = {f"p{i}": {"x": float(x), "y": float(y), "supply_t": float(s)} for i, (x, y, s) in enumerate(rng.uniform([0, 0, 5], [20, 20, 25], (9, 3)))}
cen = {"north": {"x": 5, "y": 15, "capacity_t": 90, "fixed_cost": 3000, "handling": 5},
       "south": {"x": 15, "y": 4, "capacity_t": 90, "fixed_cost": 3000, "handling": 5},
       "hub": {"x": 10, "y": 10, "capacity_t": 140, "fixed_cost": 5500, "handling": 4}}
m, r = aggregation_plan(prod, cen, cost_per_t_km=3)
print(r.status, round(r.objective, 1), "nodes", r.nodes, "| open:", [c for c in cen if r.values[f"open[{c}]"] > .5])
```

*Verified output (executed at build, 1.26s):*

```text
OPTIMAL 9630.6 nodes 23 | open: ['north', 'south']
```

### 6.5 Batch lineage with mass balance
Merges and splits conserve mass, and losses are recorded events. Origin shares propagate proportionally:
$\pi_C=\sum_P\frac{k_{PC}}{\sum_Pk_{PC}}\pi_P$. A recall needs the forward closure of the suspect batch.

```python
from quflow_agrifood.supply_chain import LineageRegistry
G = LineageRegistry()
for i, kg in enumerate([100, 250, 400]):
    G.create(f"farmer{i}", "maize", kg, f"F{i}")
G.merge("AGG-1", {"farmer0": 100, "farmer1": 250, "farmer2": 400}, loss_kg=7.5)
G.split("AGG-1", {"TRUCK-A": 450, "TRUCK-B": 250})
print("TRUCK-A origins:", {k: round(v, 3) for k, v in G.origins("TRUCK-A").items()})
print("recall farmer1 ->", G.descendants("farmer1"), "| AGG-1 left in store:", G.batches["AGG-1"].quantity_kg, "kg")
```

*Verified output (executed at build, 0.01s):*

```text
TRUCK-A origins: {'F0': 0.133, 'F1': 0.333, 'F2': 0.533}
recall farmer1 -> ['AGG-1', 'TRUCK-A', 'TRUCK-B'] | AGG-1 left in store: 42.5 kg
```

### 6.6 Supplier evidence and fairness
A Beta–Binomial posterior $(a+k)/(a+b+n)$ estimates delivery reliability. Suppliers with few records are labelled
`INSUFFICIENT_EVIDENCE`, so small farmers are not penalised for a short digital history.

```python
from quflow_agrifood.supply_chain import supplier_reliability
print(supplier_reliability(3, 3)); print(supplier_reliability(45, 50))
```

*Verified output (executed at build, 0.00s):*

```text
{'posterior_mean': 0.7142857142857143, 'posterior_sd': 0.15971914124998499, 'status': 'INSUFFICIENT_EVIDENCE', 'evidence': '3/3 on time'}
{'posterior_mean': 0.8703703703703703, 'posterior_sd': 0.04529214034801075, 'status': 'VERIFIED_PERFORMANCE', 'evidence': '45/50 on time'}
```

## Chapter 7: Crop Disease Classification Research
*Product I.5 · Module `quflow_agrifood.ml_research` · Labs 301–350*

### 7.1 The research question
Can images (or derived features) of leaves identify disease symptoms reliably enough to trigger scouting? This
chapter is about **how to know**: baselines, per-class metrics, domain shift, calibration and data governance.
A visual-symptom classification is not a confirmed plant-pathology diagnosis.

### 7.2 A transparent baseline
Standardise with training statistics $z=(x-\mu_{tr})/\sigma_{tr}$, compute class centroids $c_k$ and predict
$\arg\min_k\lVert z-c_k\rVert^2$. Every deep model must beat this on the **same** split and data before its
complexity is justified.

```python
from quflow_optcore import ml
from quflow_agrifood.ml_research import synthetic_leaf_features
d7 = synthetic_leaf_features(800, seed=1)
tr, te = ml.random_split(800, 0.3, seed=1)
clf = ml.NearestCentroid().fit(d7["X"][tr], d7["y"][tr])
pred = clf.predict(d7["X"][te])
classes, M = ml.confusion(d7["y"][te], pred)
print(classes); print(M)
print("accuracy", round(ml.accuracy(d7["y"][te], pred), 3), "| F1", {k: round(v, 3) for k, v in ml.f1_scores(d7["y"][te], pred).items()})
```

*Verified output (executed at build, 0.01s):*

```text
['blight', 'healthy', 'rust', 'streak']
[[48  0  5  1]
 [ 0 64  0  1]
 [10  0 54  1]
 [ 2  3  3 48]]
accuracy 0.892 | F1 {'blight': np.float64(0.842), 'healthy': np.float64(0.97), 'rust': np.float64(0.85), 'streak': np.float64(0.897), 'macro': 0.89}
```

### 7.3 Metrics that respect imbalance
Precision $TP/(TP+FP)$, recall $TP/(TP+FN)$, $F_1=2PR/(P+R)$, and macro-F1 averaging classes equally. With a rare
disease, accuracy is dominated by the majority class. Always publish the confusion matrix and per-class counts.

### 7.4 Domain shift and external validation
A new phone camera or lighting changes the feature distribution. Accuracy measured in-domain does not transfer.
External validation on deployment-domain data is the only reliable evidence, and a small labelled sample from the
new domain often recovers much of the loss.

```python
src = synthetic_leaf_features(600, seed=2, device=0)
tgt = synthetic_leaf_features(400, seed=3, shift=1.0, device=1)
clf = ml.NearestCentroid().fit(src["X"], src["y"])
print("in-domain (resubstitution):", round(ml.accuracy(src["y"], clf.predict(src["X"])), 3),
      "| new device:", round(ml.accuracy(tgt["y"], clf.predict(tgt["X"])), 3))
clf2 = ml.NearestCentroid().fit(tgt["X"][:40], tgt["y"][:40])
print("after 40 labelled new-device samples:", round(ml.accuracy(tgt["y"][40:], clf2.predict(tgt["X"][40:])), 3))
```

*Verified output (executed at build, 0.00s):*

```text
in-domain (resubstitution): 0.925 | new device: 0.802
after 40 labelled new-device samples: 0.903
```

### 7.5 Calibrated risk and decision thresholds
For alerts, use calibrated probabilities. Brier score $=\frac1n\sum(p-y)^2$. With misclassification costs, the optimal
threshold for calibrated $p$ is $t^*=c_{FP}/(c_{FP}+c_{FN})$, which is low when misses are expensive.

```python
y = (d7["y"] != "healthy").astype(int)
lr = ml.LogisticRegression().fit(d7["X"][tr], y[tr])
p = lr.predict_proba(d7["X"][te])
print("AUC", round(ml.roc_auc(y[te], p), 3), "Brier", round(ml.brier(y[te], p), 4))
print("calibration (pred, observed, n):", ml.calibration_table(y[te], p))
print("t* for c_FN = 5·c_FP:", round(1 / (1 + 5), 3))
```

*Verified output (executed at build, 0.75s):*

```text
AUC 0.998 Brier 0.0131
calibration (pred, observed, n): [(0.022, 0.017, 60), (0.272, 0.0, 3), (0.474, 0.5, 4), (0.739, 1.0, 3), (0.989, 0.994, 170)]
t* for c_FN = 5·c_FP: 0.167
```

### 7.6 Dataset governance
Before training, check the licence (commercial vs research-only), consent for farmer-contributed images, and label
provenance (crowd vs agronomist-verified). Unknown licences stop the pipeline (`UNKNOWN_LICENCE`). The model's
permitted uses inherit its datasets' licences.

## Chapter 8: Soil Analysis and Classification
*Product I.5 / I.1 · Labs 351–400*

### 8.1 Texture classes
USDA texture classes follow from sand/silt/clay percentages (e.g. loam: $7\le$ clay $<27$, $28\le$ silt $<50$, sand
$\le52$). Inconsistent fractions (not summing to 100%) are rejected, never rescaled.

```python
from quflow_agrifood.ml_research import soil_texture_class
for s, si, c in [(40, 40, 20), (65, 25, 10), (20, 20, 60), (10, 70, 20), (30, 35, 35), (85, 10, 5)]:
    print(f"sand {s:2d} silt {si:2d} clay {c:2d} -> {soil_texture_class(s, si, c)}")
```

*Verified output (executed at build, 0.00s):*

```text
sand 40 silt 40 clay 20 -> loam
sand 65 silt 25 clay 10 -> sandy loam
sand 20 silt 20 clay 60 -> clay
sand 10 silt 70 clay 20 -> silt loam
sand 30 silt 35 clay 35 -> clay loam
sand 85 silt 10 clay  5 -> loamy sand
```

### 8.2 Hydraulic properties and available water
$TAW=1000(\theta_{FC}-\theta_{WP})Z_r$ and $RAW=p\cdot TAW$. Without rain, the stress-free irrigation interval is
$RAW/ET_c$ days. Sandy soils need frequent small irrigations, and clays fewer, larger ones.

```python
from quflow_agrifood import soil_library
for name, s in soil_library().items():
    print(f"{name:11s} TAW(0.9 m)={s.taw_mm:6.1f} mm  RAW(p=0.5)={0.5 * s.taw_mm:5.1f} mm  interval at 5 mm/d = {0.5 * s.taw_mm / 5:4.1f} d")
```

*Verified output (executed at build, 0.00s):*

```text
sandy_loam  TAW(0.9 m)=  80.0 mm  RAW(p=0.5)= 40.0 mm  interval at 5 mm/d =  8.0 d
loam        TAW(0.9 m)= 135.0 mm  RAW(p=0.5)= 67.5 mm  interval at 5 mm/d = 13.5 d
clay_loam   TAW(0.9 m)= 126.0 mm  RAW(p=0.5)= 63.0 mm  interval at 5 mm/d = 12.6 d
clay        TAW(0.9 m)= 120.0 mm  RAW(p=0.5)= 60.0 mm  interval at 5 mm/d = 12.0 d
```

### 8.3 Data quality and evidence
Report each check separately: missing values, out-of-range values (pH 3–10, SOC ≥ 0), duplicates and invalid
coordinates. Keep MEASURED (laboratory), ESTIMATED (soil map) and PREDICTED (model) apart. A prediction cannot be
promoted to a measurement.

```python
from quflow_agrifood.ml_research import quality_report
X = np.array([[6.5, 1.2, 20], [14.0, 1.1, 25], [6.8, np.nan, 30], [6.8, np.nan, 30], [5.9, -0.2, 18.]])
print(quality_report(X, ["pH", "SOC_pct", "clay_pct"], {"pH": (3, 10), "SOC_pct": (0, 15), "clay_pct": (0, 100)},
                     np.array([[0.5, 37], [-1.2, 36.8], [95, 37], [0.1, 36.9], [0.2, 37.1]])))
```

*Verified output (executed at build, 0.00s):*

```text
{'rows': 5, 'missing': {'pH': 0, 'SOC_pct': 2, 'clay_pct': 0}, 'out_of_range': {'pH': 1, 'SOC_pct': 1, 'clay_pct': 0}, 'duplicate_rows': 0, 'invalid_coords': 1, 'passed': False}
```

### 8.4 Spatial prediction needs spatial validation
Soil properties are spatially autocorrelated. Random validation lets near-neighbours of test points into training and
overstates mapping accuracy. Spatial block cross-validation holds out whole areas and is the honest estimate for
unsampled locations.

```python
rng = np.random.default_rng(8)
x, yy = rng.uniform(0, 20, 400), rng.uniform(0, 20, 400)
soc = 1.5 + 0.5 * np.sin(x / 3) + 0.4 * np.cos(yy / 4) + 0.3 * np.sin((x + yy) / 1.5) + rng.normal(0, 0.1, 400)
XY = np.column_stack([x, yy])
for name, (a, b) in {"random": ml.random_split(400, .25, 1), "spatial blocks (4 km)": ml.spatial_block_split(x, yy, 4, .25, 1)}.items():
    print(f"{name:22s} RMSE {ml.rmse(soc[b], ml.knn_predict(XY[a], soc[a], XY[b], 5)):.4f}")
```

*Verified output (executed at build, 0.04s):*

```text
random                 RMSE 0.1676
spatial blocks (4 km)  RMSE 0.2966
```

## Chapter 9: Weather-Informed Planning
*Products I.1/I.5 · Labs 401–450*

### 9.1 Thermal time and phenology
$GDD=\max\big(0,\frac{\min(T_{max},T_{cap})+\max(T_{min},T_b)}{2}-T_b\big)$. Maturity is reached when cumulative GDD
meets the variety's requirement. The predicted date is a FORECAST that is updated as temperatures are observed.

```python
from quflow_agrifood.ml_research import gdd, drought_index
rng = np.random.default_rng(9)
tmax = 25 + 3 * np.sin(np.arange(180) / 30) + rng.normal(0, 2, 180); tmin = tmax - 10
cum = np.cumsum(gdd(tmax, tmin, 10))
print("days to 1,300 GDD:", int(np.argmax(cum >= 1300)), "| with +1.5 °C:", int(np.argmax(np.cumsum(gdd(tmax + 1.5, tmin + 1.5, 10)) >= 1300)))
z = drought_index(rng.gamma(8, 60, 30))
print("years with z ≤ −1 (dry):", np.nonzero(z <= -1)[0].tolist())
```

*Verified output (executed at build, 0.00s):*

```text
days to 1,300 GDD: 112 | with +1.5 °C: 98
years with z ≤ −1 (dry): [0, 5, 24]
```

### 9.2 Planning across weather scenarios
A plan optimised for average conditions has a distribution of outcomes. Evaluate it across scenarios (mean, P10,
P(loss), CVaR) before committing.

### 9.3 Two-stage stochastic programming
First-stage decisions (areas) are made before the weather. Second-stage recourse (sales, purchases to honour
contracts) adapts to the scenario:

$$\max\ -c^\top x+\sum_sp_sQ(x,\xi_s),\qquad Q(x,\xi_s)=\max\{q_s^\top y_s: W y_s\le h_s-T_sx\}.$$

- **RP**: optimal value of the stochastic programme.
- **EEV**: value of the mean-value plan evaluated under uncertainty. VSS $=RP-EEV\ge0$.
- **WS**: wait-and-see value with perfect information. EVPI $=WS-RP\ge0$.

```python
from quflow_agrifood.optimization import stochastic_value_metrics, scenario_yields
crops3 = {k: lib[k] for k in ["maize", "beans", "sorghum"]}
mult, prob = scenario_yields(crops3, 16, seed=11, drought_prob=0.35)
sv = stochastic_value_metrics(crops3, 10, 450000, mult, prob, contract_t={"maize": 15}, shortfall_penalty=1.6)
print({k: round(sv[k]) for k in ("RP", "EEV", "VSS", "WS", "EVPI")})
print("stochastic plan:", {k: round(v, 2) for k, v in sv["rp_areas"].items()}, "| mean-value plan:", {k: round(v, 2) for k, v in sv["ev_areas"].items()})
```

*Verified output (executed at build, 0.25s):*

```text
{'RP': 616790, 'EEV': 616483, 'VSS': 307, 'WS': 677623, 'EVPI': 60833}
stochastic plan: {'maize': 3.89, 'beans': 5.24, 'sorghum': 0.0} | mean-value plan: {'maize': 3.81, 'beans': 5.34, 'sorghum': 0.0}
```

### 9.4 Planting under onset uncertainty
Expected relative yield $E[Y(d)]$ over sampled onset dates trades establishment failure (planting too early) against
a shortened season (planting late). When failure is costly, the optimum is after the median onset.

### 9.5 Guardrails
Weather forecasts are uncertain inputs. Climate projections are not seasonal forecasts. Every weather input records
source, issue time, horizon and resolution (e.g. Kenya Meteorological Department, NASA POWER, ERA5-Land, Open-Meteo).

## Chapter 10: Livestock Feed Optimization
*Product I.1 · Labs 451–500*

### 10.1 Least-cost ration formulation
$$\min\sum_ic_ix_i\ \text{s.t.}\ \sum_ix_i=1,\ \ lo_n\le\sum_ia_{in}x_i\le hi_n,\ \ 0\le x_i\le u_i .$$

The Pearson square is the two-ingredient special case: the fraction of the richer ingredient is $(t-a)/(b-a)$.

```python
from quflow_agrifood.optimization import feed_formulation
FEED = {"maize": {"CP": .09, "ME": 13.0, "NDF": .10, "Ca": .0003, "price": 38},
        "soybean_meal": {"CP": .46, "ME": 12.5, "NDF": .12, "Ca": .003, "price": 85},
        "wheat_bran": {"CP": .16, "ME": 10.0, "NDF": .42, "Ca": .001, "price": 22},
        "sunflower_cake": {"CP": .30, "ME": 9.0, "NDF": .35, "Ca": .004, "price": 40},
        "limestone": {"CP": 0, "ME": 0, "NDF": 0, "Ca": .38, "price": 15}}
print("Pearson 16% CP from maize + SBM:", round((0.16 - 0.09) / (0.46 - 0.09), 4))
spec = {"CP": (0.17, float("inf")), "ME": (11.0, float("inf")), "NDF": (0, 0.25), "Ca": (0.008, 0.012)}
mf, rf = feed_formulation(FEED, spec)
print(rf.summary())
print({k: f"{100 * v:.2f}%" for k, v in sorted(rf.nonzero().items(), key=lambda kv: -kv[1])})
print("cost of +1 percentage point of CP (dual/100):", round(rf.duals["min[CP]"] / 100, 4), "KSh/kg")
```

*Verified output (executed at build, 0.00s):*

```text
Pearson 16% CP from maize + SBM: 0.1892
status=OPTIMAL objective=35.1651 nodes=0 binding=['mass_balance', 'min[CP]', 'min[ME]', 'max[NDF]', 'min[Ca]']
{'x[maize]': '42.09%', 'x[wheat_bran]': '31.24%', 'x[sunflower_cake]': '20.35%', 'x[soybean_meal]': '4.59%', 'x[limestone]': '1.74%'}
cost of +1 percentage point of CP (dual/100): 1.3399 KSh/kg
```

### 10.2 Infeasible specifications
If no blend meets the specification, report the conflict (e.g. CP minimum vs NDF maximum without high-protein
meals) and let the nutritionist decide what to relax.

```python
from quflow_optcore import diagnose_infeasibility
low = {k: v for k, v in FEED.items() if k != "soybean_meal"}
mi, ri = feed_formulation(low, {"CP": (0.26, float("inf")), "NDF": (0, 0.25), "Ca": (0.008, 0.012)})
print(ri.status, diagnose_infeasibility(mi))
```

*Verified output (executed at build, 0.04s):*

```text
INFEASIBLE ['min[CP]', 'max[NDF]']
```

### 10.3 Price uncertainty and regret
Evaluate rations across price scenarios: mean cost, worst cost and regret (cost minus the scenario's best possible
cost). A ration chosen on pessimistic prices often lowers worst-case regret for a small mean premium. Min–max regret
can be written as one LP with an epigraph variable.

### 10.4 Guardrails
A least-cost ration is mathematically feasible, not nutritionally certified. Specifications come from validated animal
nutrition references for the animal category and production stage. Feed-safety limits (e.g. urea, aflatoxin) are hard
constraints. Livestock breeding is research scope (chapter 11), separate from feed.


## Chapter 11: Livestock Breeding Research
*Product I.5 (research workflow) · Labs 501–550*

### 11.1 Scope
Breeding research is **research scope**: estimating genetic gain, managing inbreeding and designing selection
programmes. It is not an operational recommendation engine. The tools below are standard quantitative genetics
that a research workflow needs, and they are validated against textbook values.

### 11.2 Response to selection
Breeder's equation $R=h^2S$, with $S=i\sigma_P$ and truncation intensity $i=\phi(z_p)/p$ where $P(Z>z_p)=p$.
Annual gain $\Delta G=R/L$ (generation interval $L$).

```python
from quflow_agrifood.ml_research import response_to_selection, selection_intensity, inbreeding_coefficients, selection_index
for p in (0.05, 0.1, 0.2, 0.5):
    i = selection_intensity(p)
    r = response_to_selection(0.3, 800, i, 5)
    print(f"top {p:4.0%}: i={i:.3f}  R={r['response']:6.1f} kg/generation  ΔG={r['annual_gain']:5.1f} kg/year")
```

*Verified output (executed at build, 0.00s):*

```text
top   5%: i=2.063  R= 495.1 kg/generation  ΔG= 99.0 kg/year
top  10%: i=1.755  R= 421.2 kg/generation  ΔG= 84.2 kg/year
top  20%: i=1.400  R= 336.0 kg/generation  ΔG= 67.2 kg/year
top  50%: i=0.798  R= 191.5 kg/generation  ΔG= 38.3 kg/year
```

### 11.3 Relationships and inbreeding
Tabular method: $A_{ij}=\tfrac12(A_{j,s_i}+A_{j,d_i})$, $A_{ii}=1+\tfrac12A_{s_id_i}$, $F_i=A_{ii}-1$. Known values are
0.25 for full-sib and parent × offspring matings and 0.125 for half-sibs.

```python
ped = {"S": (None, None), "D1": (None, None), "D2": (None, None), "A": ("S", "D1"), "B": ("S", "D1"), "C": ("S", "D2"),
       "fullsib": ("A", "B"), "halfsib": ("A", "C"), "parent_off": ("S", "A")}
print({k: v for k, v in inbreeding_coefficients(ped).items() if v > 0})
```

*Verified output (executed at build, 0.00s):*

```text
{'fullsib': 0.25, 'halfsib': 0.125, 'parent_off': 0.25}
```

### 11.4 Multi-trait selection index
$b=P^{-1}Ga$ maximises the correlation between index $I=b^\top x$ and aggregate genotype $H=a^\top g$. An
unfavourable genetic correlation between milk and fertility makes single-trait selection erode fertility. The index
counters it.

```python
sd = np.array([800., 20.]); h2 = np.array([.3, .05]); rg, rp = .35, -.1
P = np.array([[sd[0] ** 2, rp * sd[0] * sd[1]], [rp * sd[0] * sd[1], sd[1] ** 2]])
sg = np.sqrt(h2) * sd; G = np.array([[sg[0] ** 2, rg * sg[0] * sg[1]], [rg * sg[0] * sg[1], sg[1] ** 2]])
a = np.array([30., -200.])
b = selection_index(P, G, a)
print("index weights:", b.round(4), "| accuracy:", round(float(np.sqrt(b @ P @ b) / np.sqrt(a @ G @ a)), 3))
```

*Verified output (executed at build, 0.00s):*

```text
index weights: [ 8.9791 77.3555] | accuracy: 0.56
```

### 11.5 Mate allocation
Maximise expected offspring merit $\tfrac12(\text{EBV}_s+\text{EBV}_d)$ minus $\lambda\cdot\tfrac12A_{sd}$, with each
dam mated once and sire capacities. The transportation structure gives integral LP solutions, and the λ trade-off is
explicit (labs 541–550).

## Chapter 12: Agricultural Machinery Scheduling
*Product I.2 · Module `quflow_agrifood.farm_planning` · Labs 551–600*

### 12.1 Capacity
Effective field capacity $C_e=S\cdot W\cdot E_f/10$ ha/h (speed km/h, width m, field efficiency). Planning with theoretical
capacity ($E_f=1$) underestimates time, often by 20–35%.

```python
from quflow_agrifood.farm_planning import field_capacity_ha_h, machine_hours, Activity, schedule_activities, verify_schedule
print("theoretical", field_capacity_ha_h(7, 3, 1.0), "ha/h | effective", field_capacity_ha_h(7, 3, 0.75), "ha/h | 40 ha:",
      round(machine_hours(40, 7, 3, 0.75, travel_h=2), 2), "h")
```

*Verified output (executed at build, 0.00s):*

```text
theoretical 2.1 ha/h | effective 1.575 ha/h | 40 ha: 27.4 h
```

### 12.2 Scheduling with shared resources
Operations have durations, resource needs, predecessors, windows and workable days. The serial schedule-generation
scheme places each at the earliest feasible start. The independent verifier re-checks precedence, durations and
capacities. Lateness is reported with its cause (resource or weather). When demand within a window exceeds capacity ×
window length, lateness is **structural**: only capacity or wider windows can fix it.

```python
acts = []
for i in range(3):
    acts += [Activity(f"plough{i}", 2, {"tractor": 1, "labour": 1}, latest_finish=8, priority=3 - i),
             Activity(f"plant{i}", 1, {"tractor": 1, "labour": 2}, predecessors=[f"plough{i}"], latest_finish=9, priority=3 - i)]
cap = {"tractor": 1, "labour": 3}
sch = schedule_activities(acts, cap, 30)
print({k: v for k, v in sorted(sch["schedule"].items(), key=lambda kv: kv[1])})
print("makespan", sch["makespan"], "| late", sch["late"], "| causes", sch["delay_cause"], "| verified:", verify_schedule(acts, cap, sch["schedule"]) == [])
```

*Verified output (executed at build, 0.00s):*

```text
{'plough0': (0, 2), 'plant0': (2, 3), 'plough1': (3, 5), 'plant1': (5, 6), 'plough2': (6, 8), 'plant2': (8, 9)}
makespan 9 | late {} | causes {'plough1': 'tractor', 'plough2': 'tractor'} | verified: True
```

### 12.3 Assignment and quantum benchmarking
Tractor-to-field assignment is a linear assignment problem: the LP relaxation is integral (total unimodularity), so it
is solvable exactly in polynomial time. As a QUBO it needs $n^2$ binaries and one-hot penalties. It is a clean
**benchmark** precisely because the exact optimum is cheap to verify.

```python
from quflow_optcore import assignment_qubo, brute_force, simulated_annealing
C = np.array([[9, 2, 7], [6, 4, 3], [5, 8, 1.]])
q = assignment_qubo(C, capacity=[1, 1, 1])
x, e = brute_force(q)
print("QUBO stats", q.stats(), "| exact energy", e, "| SA energy", simulated_annealing(q, sweeps=200, seed=0)[1])
```

*Verified output (executed at build, 0.15s):*

```text
QUBO stats {'variables': 9, 'interactions': 18, 'density': 0.5, 'max_abs_coeff': 92.0} | exact energy 9.0 | SA energy 9.0
```

## Chapter 13: Harvest Planning
*Product I.2 · Labs 601–650*

### 13.1 The time-indexed harvest LP
Tonnes $h_{fd}$ harvested from field $f$ on day $d$ (only within its maturity window and on workable days):

$$\min\sum_{f,d}r_f|d-d_f^*|h_{fd}\ \ \text{s.t.}\ \ \sum_dh_{fd}=T_f,\quad\sum_fh_{fd}\le K,\quad
s_d=s_{d-1}+\sum_fh_{fd}-\text{dispatch}_d,\ 0\le s_d\le S .$$

Capacity duals mark congested days, and storage couples the harvest to post-harvest logistics (I.3/I.4).

```python
from quflow_agrifood.farm_planning import harvest_plan
fields = {"A": {"tonnes": 40, "open": 3, "close": 10, "optimum": 6, "loss_per_day": 0.02},
          "B": {"tonnes": 30, "open": 4, "close": 11, "optimum": 6, "loss_per_day": 0.01},
          "C": {"tonnes": 25, "open": 6, "close": 13, "optimum": 9, "loss_per_day": 0.03}}
mh, rh = harvest_plan(fields, 16, 18, rain_days=[7])
print(rh.summary())
for f in fields:
    print(f, {int(k.split(",")[1][:-1]): round(v, 1) for k, v in rh.values.items() if k.startswith(f"h[{f},") and v > 1e-6})
print("congested days:", {k: round(v, 4) for k, v in rh.duals.items() if k.startswith("cap") and abs(v) > 1e-9})
```

*Verified output (executed at build, 0.01s):*

```text
status=OPTIMAL objective=1.33 nodes=0 binding=['all[A]', 'all[B]', 'all[C]', 'cap[5]', 'cap[6]', 'cap[8]', 'cap[9]']
A {4: 4.0, 5: 18.0, 6: 18.0}
B {4: 12.0, 8: 18.0}
C {9: 18.0, 10: 7.0}
congested days: {'cap[5]': -0.02, 'cap[6]': -0.04, 'cap[9]': -0.03}
```

### 13.2 Uncertain maturity
Maturity dates are predictions. The value of updated maturity information is the loss of the original plan evaluated
at true dates minus the loss of the re-optimised plan. This is a direct argument for scouting and remote-sensing
monitoring. When rain removes too many days, the plan becomes infeasible and the IIS names the field whose harvest
commitment fails.

## Chapter 14: Food-Processing Optimization
*Product I.4 · Module `quflow_agrifood.food_logistics` · Labs 651–700*

### 14.1 Product mix with yields
$$\max\sum_p(\text{price}_p-\text{cost}_p)\,\text{out}_p\ \ \text{s.t.}\ \ \sum_{p\in r}\frac{\text{out}_p}{y_p}\le\text{raw}_r,\quad\sum_ph_p\,\text{out}_p\le H,\quad \text{out}_p\le\text{demand}_p .$$

The dual of each raw material is the most the plant can pay for one more tonne at the margin, which is useful for
contract farming negotiations (I.3).

```python
from quflow_agrifood.food_logistics import processing_mix
prods = {"paste": {"raw": "tomato", "yield": 0.18, "price": 300000, "cost": 80000, "hours_per_t": 4},
         "sauce": {"raw": "tomato", "yield": 0.5, "price": 140000, "cost": 40000, "hours_per_t": 2},
         "pulp": {"raw": "mango", "yield": 0.6, "price": 160000, "cost": 50000, "hours_per_t": 2},
         "dried": {"raw": "mango", "yield": 0.12, "price": 900000, "cost": 150000, "hours_per_t": 9}}
mp, rp_ = processing_mix({"tomato": 120, "mango": 80}, prods, 160, demand_max={"paste": 10, "dried": 4})
print(rp_.summary()); print({k: round(v, 2) for k, v in rp_.nonzero().items()})
print("raw-material values (KSh/t):", {k: round(v) for k, v in rp_.duals.items() if k.startswith("raw")})
```

*Verified output (executed at build, 0.00s):*

```text
status=OPTIMAL objective=9.68e+06 nodes=0 binding=['raw[mango]', 'line_hours']
{'out[paste]': 10.0, 'out[sauce]': 14.0, 'out[pulp]': 28.0, 'out[dried]': 4.0}
raw-material values (KSh/t): {'raw[tomato]': 0, 'raw[mango]': 6000}
```

### 14.2 Sequencing and throughput
Batch sequencing with sequence-dependent cleaning times is a TSP-type problem: enumerate exactly for small daily plans
and use heuristics with reported gaps beyond that. Food-safety cleaning rules (allergen order) are hard constraints.
Raw-material arrival variability is studied by discrete-time simulation of buffer stock: $s_t=\min(B,\,s_{t-1}+a_t-
\text{processed}_t)$, with overflow recorded as loss. The mass balance must close exactly.

## Chapter 15: Food Distribution Planning
*Product I.4 · Labs 701–750*

### 15.1 Transportation and unmet demand
$\min\sum c_{ij}x_{ij}$ s.t. $\sum_jx_{ij}\le s_i$ and $\sum_ix_{ij}+u_j=d_j$ with a penalty on $u_j$. Shortages are explicit,
never hidden by inflating supply. Equity floors $\sum_ix_{ij}\ge\phi d_j$ change where shortages fall, at a cost made
visible.

```python
from quflow_agrifood.food_logistics import distribution_plan
sup = {"Nakuru": 60, "Eldoret": 40}
dem = {"Nairobi": 50, "Kisumu": 30, "Mombasa": 35}
cost = {("Nakuru", "Nairobi"): 4, ("Nakuru", "Kisumu"): 5, ("Nakuru", "Mombasa"): 12,
        ("Eldoret", "Nairobi"): 7, ("Eldoret", "Kisumu"): 3, ("Eldoret", "Mombasa"): 15}
md, rd = distribution_plan(sup, dem, cost, shortage_penalty=40)
print(rd.summary())
print({k: v for k, v in rd.nonzero().items()})
print("demand duals (marginal delivered cost):", {k: round(v, 2) for k, v in rd.duals.items() if k.startswith("demand")})
```

*Verified output (executed at build, 0.00s):*

```text
status=OPTIMAL objective=1160 nodes=0 binding=['supply[Nakuru]', 'supply[Eldoret]', 'demand[Nairobi]', 'demand[Kisumu]', 'demand[Mombasa]']
{'x[Nakuru,Nairobi]': 40.0, 'x[Nakuru,Mombasa]': 20.0, 'x[Eldoret,Nairobi]': 10.0, 'x[Eldoret,Kisumu]': 30.0, 'unmet[Mombasa]': 15.0}
demand duals (marginal delivered cost): {'demand[Nairobi]': 32.0, 'demand[Kisumu]': 28.0, 'demand[Mombasa]': 40.0}
```

The illustrative town names show the network structure only. Costs are synthetic.

### 15.2 Routing
Clarke–Wright savings $s_{ij}=d_{0i}+d_{0j}-d_{ij}$ merge routes in decreasing order under capacity (and optional duration)
limits. 2-opt then removes crossings. The result is HEURISTIC and is verified for coverage, depot and capacity.

```python
from quflow_agrifood.food_logistics import savings_routes, distance_matrix, route_length, verify_routes
rng = np.random.default_rng(15)
xy = rng.uniform(0, 40, (11, 2)); xy[0] = [20, 20]
D = distance_matrix(xy); dem = [0] + rng.integers(2, 7, 10).tolist()
routes = savings_routes(D, dem, 16)
print([(r, sum(dem[i] for i in r[1:-1]), round(route_length(r, D), 1)) for r in routes])
print("total km", round(sum(route_length(r, D) for r in routes), 1), "vs out-and-back", round(sum(2 * D[0, i] for i in range(1, 11)), 1),
      "| violations:", verify_routes(routes, dem, 16))
```

*Verified output (executed at build, 0.00s):*

```text
[([0, 8, 1, 2, 3, 0], 15, 49.9), ([0, 6, 9, 4, 0], 16, 41.1), ([0, 7, 10, 5, 0], 13, 73.3)]
total km 164.2 vs out-and-back 342.0 | violations: []
```


## Chapter 16: Food Storage Optimization
*Product I.4 · Labs 751–800*

### 16.1 Shelf life is temperature-dependent
Arrhenius: $k(T)=k_{ref}\exp\!\big(-\frac{E_a}{R}(\frac1T-\frac1{T_{ref}})\big)$. Consumed life
$=\sum_ik(T_i)\Delta t_i/(k_{ref}L_{ref})$, so the remaining life at storage temperature $T_f$ is
$(1-\text{consumed})L_{ref}/\text{rate}(T_f)$. Equivalent $Q_{10}=k(T+10)/k(T)$. Models are product-specific and valid
only in their calibrated range (the SDK raises `OUT_OF_VALIDITY` outside it).

```python
from quflow_agrifood.food_logistics import ShelfLifeModel, storage_allocation, fefo_allocate, loss_report
greens = ShelfLifeModel("leafy greens", 240, 4, 60, 0, 30)
print("Q10 ≈", round(greens.q10(), 2), "| life at 4/10/20 °C:", [round(240 / greens.rate_factor(t), 1) for t in (4, 10, 20)], "h")
print("remaining at 4 °C after 8 h at 4 °C + 6 h at 18 °C:", round(greens.remaining_hours_at([4] * 8 + [18] * 6, 4), 1), "h")
```

*Verified output (executed at build, 0.00s):*

```text
Q10 ≈ 2.48 | life at 4/10/20 °C: [240.0, 138.2, 57.9] h
remaining at 4 °C after 8 h at 4 °C + 6 h at 18 °C: 211.0 h
```

### 16.2 Storage allocation with hard compatibility
$\min\sum(\text{cost}_f\cdot\text{days}_l+\kappa\,\text{km}_{lf})q_{lf}$ s.t. each lot fully stored and capacity respected.
Incompatible lot–facility pairs have **no variable**. If no compatible capacity exists, the SDK refuses
(`NO_COMPATIBLE_STORAGE`) instead of storing out of zone.

```python
lots = {"tomatoes": {"t": 20, "zone": "chill", "days": 5, "dist": {"A": 10, "B": 40}},
        "fish": {"t": 12, "zone": "frozen", "days": 10, "dist": {"A": 10, "B": 25}},
        "maize": {"t": 50, "zone": "ambient", "days": 60, "dist": {"A": 5, "B": 30}}}
fac = {"A": {"capacity_t": 60, "zones": ["chill", "ambient"], "cost_t_day": 3, "km_cost": 2},
       "B": {"capacity_t": 80, "zones": ["chill", "frozen", "ambient"], "cost_t_day": 6, "km_cost": 2}}
ms, rs = storage_allocation(lots, fac)
print(rs.summary(), {k: v for k, v in rs.nonzero().items()})
```

*Verified output (executed at build, 0.00s):*

```text
status=OPTIMAL objective=12270 nodes=0 binding=['store[tomatoes]', 'store[fish]', 'store[maize]', 'cap[A]'] {'q[tomatoes,A]': 10.0, 'q[tomatoes,B]': 10.0, 'q[fish,B]': 12.0, 'q[maize,A]': 50.0}
```

### 16.3 FEFO and remaining-life requirements
Ship first-expired-first-out, subject to the customer's minimum remaining life at delivery. Stock too old for strict
customers is flagged for redirection (markdown, processing, donation) before it expires.

```python
lots_f = [{"id": "L1", "qty": 40, "expiry_h": 30}, {"id": "L2", "qty": 60, "expiry_h": 90}, {"id": "L3", "qty": 50, "expiry_h": 160}]
orders = [{"id": "supermarket", "qty": 70, "lead_h": 12, "min_life_h": 48}, {"id": "market", "qty": 40, "lead_h": 4}]
print(fefo_allocate(lots_f, orders))
print(loss_report({"harvest": (1000, 965), "collection": (965, 940), "storage": (940, 905), "transport": (905, 880)}, 45))
```

*Verified output (executed at build, 0.00s):*

```text
{'plan': [('supermarket', 'L2', 60, 78.0), ('supermarket', 'L3', 10, 148.0), ('market', 'L1', 40, 26.0)], 'shortages': {}, 'left': {'L1': 0, 'L2': 0, 'L3': 40}, 'expiring_48h': []}
{'rows': [{'stage': 'harvest', 'loss_kg': 35, 'loss_pct': 3.5, 'value_lost': 1575}, {'stage': 'collection', 'loss_kg': 25, 'loss_pct': 2.5906735751295336, 'value_lost': 1125}, {'stage': 'storage', 'loss_kg': 35, 'loss_pct': 3.723404255319149, 'value_lost': 1575}, {'stage': 'transport', 'loss_kg': 25, 'loss_pct': 2.7624309392265194, 'value_lost': 1125}], 'cumulative_loss_pct': 12.0, 'hotspot': 'harvest'}
```

## Chapter 17: Agricultural Cold-Chain Planning
*Product I.4 · Labs 801–850*

### 17.1 Excursions are triggers for assessment
An excursion is a contiguous period outside the band. Report its duration, extreme, total hours above or below, and
degree-hours $\int\max(0,T-hi)dt$. Telemetry **gaps** are reported separately, because missing data is not evidence of
compliance. The status is `ASSESSMENT_REQUIRED`: authorised QA decides with product-specific limits.

```python
from quflow_agrifood.food_logistics import excursions, precooling_schedule
rng = np.random.default_rng(17)
t = np.arange(0, 24, 0.25); T = 4 + 0.4 * np.sin(t / 4) + rng.normal(0, .15, len(t)); T[30:36] += 6
keep = ~((t >= 15) & (t < 17))
print(excursions(t[keep], T[keep], 1, 8, max_gap_h=0.5))
```

*Verified output (executed at build, 0.00s):*

```text
{'events': [{'start': 7.5, 'end': 9.0, 'type': 'high', 'extreme': 10.633120846724813}], 'hours_above': 1.5, 'hours_below': 0.0, 'degree_hours': 3.5581596523857204, 'gaps': [(14.75, 17.0)], 'status': 'ASSESSMENT_REQUIRED'}
```

### 17.2 Energy-aware precooling
Cold room $T_{h+1}=T_h+a(T_{amb}-T_h)-bP_h$, with a hard band $T_{lo}\le T_h\le T_{hi}$. Minimise $\sum\text{tariff}_hP_h$: the LP
precools before peak tariffs and coasts through them, using the product's thermal mass as storage. Food safety is never
traded for cost, and no equipment is controlled without an authorised interface and interlocks.

```python
tariff = [10] * 4 + [35] * 4 + [10] * 4
mc, rc = precooling_schedule(tariff, [26] * 12, t0=4, t_lo=1, t_hi=6, a=0.1, b=0.6, p_max=10)
print(rc.summary())
print("power:", [round(rc.values[f"P[{h}]"], 2) for h in range(12)])
print("temp :", [round(rc.values[f"T[{h}]"], 2) for h in range(13)])
flat = sum(x * 0.1 * (26 - 6) / 0.6 for x in tariff)
print(f"cost {rc.objective:.1f} vs flat-hold {flat:.1f}")
```

*Verified output (executed at build, 0.09s):*

```text
status=OPTIMAL objective=542.06 nodes=0 binding=['initial', 'thermal[0]', 'thermal[1]', 'thermal[2]', 'thermal[3]', 'thermal[4]', 'thermal[5]', 'thermal[6]', 'thermal[7]', 'thermal[8]', 'thermal[9]', 'thermal[10]', 'thermal[11]']
power: [0.33, 3.33, 5.19, 10.0, 0.0, 0.0, 2.96, 3.33, 3.33, 3.33, 3.33, 3.33]
temp : [4.0, 6.0, 6.0, 4.89, 1.0, 3.5, 5.75, 6.0, 6.0, 6.0, 6.0, 6.0, 6.0]
cost 542.1 vs flat-hold 733.3
```

### 17.3 Shelf-life-limited routing
Maximum route duration (hold time) splits long cold-chain routes. Extra vehicles and kilometres are the price of
product integrity. A shop that cannot be reached within the limit even alone indicates a network design problem
(depot location, vehicle speed), not a routing problem.

## Chapter 18: Commodity Portfolio Analysis
*Product I.3 · Labs 851–900*

### 18.1 Returns, risk and diversification
Log returns $r_t=\ln(P_t/P_{t-1})$, annualised volatility $\sigma\sqrt{52}$ for weekly data, and correlation
$\rho_{ij}$. The global minimum-variance portfolio is $w^*=\Sigma^{-1}1/(1^\top\Sigma^{-1}1)$ with variance
$1/(1^\top\Sigma^{-1}1)$. A long-only frontier adds $w\ge0$ and a return target.

```python
from quflow_agrifood.supply_chain import min_variance_weights, portfolio_stats, mean_variance_long_only, hedge_ratio
rng = np.random.default_rng(18)
cov_true = np.array([[1, .6, .2], [.6, 1, .25], [.2, .25, 1]]) * 0.0009
R = rng.multivariate_normal([0.002, 0.0015, 0.003], cov_true, 260)
cov, mu = np.cov(R.T), R.mean(0)
w = min_variance_weights(cov)
print("min-variance weights (maize, wheat, coffee):", w.round(3), {k: round(v, 5) for k, v in portfolio_stats(w, mu, cov).items()})
wl = mean_variance_long_only(mu, cov, float(np.quantile(mu, 0.7)))
print("long-only for a higher return target:", wl.round(3))
```

*Verified output (executed at build, 0.66s):*

```text
min-variance weights (maize, wheat, coffee): [0.397 0.173 0.43 ] {'return': 0.0041, 'vol': 0.0233, 'sharpe_like': 0.17592}
long-only for a higher return target: [0.331 0.316 0.353]
```

### 18.2 Hedging and basis risk
The minimum-variance hedge $h^*=\text{Cov}(s,f)/\text{Var}(f)$ removes the fraction $\rho^2$ of spot variance. With weak
correlation between a local market and a futures contract (basis risk), hedging helps little.

```python
f = rng.normal(0, 0.03, 150); s = 0.5 * 1.2 * f + np.sqrt(1 - .25) * 0.036 * rng.normal(0, 1, 150)
print({k: round(v, 5) for k, v in hedge_ratio(s, f).items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'h': 0.63227, 'rho': 0.53488, 'effectiveness': 0.28609, 'var_unhedged': 0.00137, 'var_hedged': 0.00098}
```

### 18.3 Tail risk of inventory
Historical-simulation VaR and CVaR of a stock position: $L_t=-V(e^{r_t}-1)$. CVaR ≥ VaR always. Fat tails widen the
gap. These are model estimates, not guarantees, and nothing here is regulated investment advice.

## Chapter 19: Yield Forecasting Research
*Product I.5 · Labs 901–950*

### 19.1 The model is the easy part
Ridge regression $\hat\beta=(X_c^\top X_c+\alpha I)^{-1}X_c^\top y_c$ takes one line. The hard part is answering the
right validation question.

### 19.2 Validation design
- **Unseen farms** → hold out farms (group split).
- **New region** → hold out regions.
- **Next season** → train on past seasons, test on future ones.

Random row splits put other seasons of the same farm into training, and flexible models then recognise the farm.

```python
from quflow_agrifood.ml_research import synthetic_yield_panel, evaluate_splits
dy = synthetic_yield_panel(seed=0)
for name, r in evaluate_splits(dy, model="knn", k=5).items():
    print(f"{name:15s} RMSE {r['rmse']:.3f}  R2 {r['r2']:+.3f}  farm overlap {r['farm_overlap']}")
```

*Verified output (executed at build, 0.14s):*

```text
random_rows     RMSE 0.939  R2 +0.266  farm overlap True
farm_holdout    RMSE 1.401  R2 -0.372  farm overlap False
region_holdout  RMSE 1.380  R2 -0.367  farm overlap False
future_seasons  RMSE 0.970  R2 +0.205  farm overlap True
```

### 19.3 Uncertainty: split-conformal intervals
Take calibration residuals $|y-\hat y|$ and $q=$ the $\lceil(n+1)(1-\alpha)\rceil$-th smallest. Then $\hat y\pm q$ covers
≥ 1−α of new cases **if** they are exchangeable with the calibration data. Splitting by farm keeps that honest for new
farms. Coverage can fail for a new region.

```python
d60 = synthetic_yield_panel(n_farms=150, seed=3); farms = np.random.default_rng(3).permutation(150)
idx = lambda fs: np.isin(d60["farm"], fs)
mdl = ml.Ridge(1.0).fit(d60["X"][idx(farms[:60])], d60["target"][idx(farms[:60])])
q = ml.conformal_interval(d60["target"][idx(farms[60:105])] - mdl.predict(d60["X"][idx(farms[60:105])]), alpha=0.1)
pt = mdl.predict(d60["X"][idx(farms[105:])])
print("q =", round(q, 3), "t/ha | test coverage:", round(ml.coverage(d60["target"][idx(farms[105:])], pt - q, pt + q), 3))
```

*Verified output (executed at build, 0.19s):*

```text
q = 2.148 t/ha | test coverage: 0.878
```

### 19.4 Features and their meaning
NDVI $=(NIR-R)/(NIR+R)$ saturates in dense canopies. EVI and SAVI correct for atmospheric and soil effects. Growing degree
days, rainfall anomalies and soil nitrogen are mechanistic features. Permutation importance measures model reliance,
not causation: a proxy correlated with rain can look "important" without affecting yield.

## Chapter 20: Farm Input and Resource Allocation
*Products I.2/I.1 · Labs 951–1000*

### 20.1 Resource ledgers
Total = available + reserved + allocated + unavailable, for every resource and period. A booking succeeds only within
available capacity, so the same tractor-hour or bag of fertilizer cannot be promised twice.

```python
from quflow_agrifood.farm_planning import ResourceLedger, gross_margin, scenario_budget
Lg = ResourceLedger(); Lg.register("fertilizer_kg", [0], 1000)
Lg.reserve("fertilizer_kg", 0, 600, "member A"); Lg.allocate("fertilizer_kg", 0, 300, "member B")
try:
    Lg.allocate("fertilizer_kg", 0, 200, "member C")
except QuflowError as e:
    print("refused:", e.message)
print("available:", Lg.available("fertilizer_kg", 0), "| invariant holds:", Lg.invariant_holds())
```

*Verified output (executed at build, 0.00s):*

```text
refused: allocate 200 of fertilizer_kg@0 exceeds available 100
available: 100 | invariant holds: True
```

### 20.2 Budgets, break-evens and scenarios
Gross margin $=A(YP-K)$, break-even price $K/Y$ and break-even yield $K/P$. Scenario budgets re-evaluate the plan under
shocks, each scenario with its own preserved assumptions.

```python
area = {"maize": 4, "beans": 2}; yld = {"maize": 4.2, "beans": 1.4}; price = {"maize": 30000, "beans": 90000}
costs = {"maize": {"seed": 8000, "fertilizer": 22000, "labour": 18000}, "beans": {"seed": 12000, "fertilizer": 9000, "labour": 20000}}
gm = gross_margin(area, yld, price, costs)
print({c: {k: round(v) for k, v in r.items()} for c, r in gm.items()})
print(scenario_budget(gm, area, yld, price, costs, {"fert+30%": {"fertilizer": 1.3}, "drought": {"yield": 0.6},
                                                   "both": {"fertilizer": 1.3, "yield": 0.6}}))
```

*Verified output (executed at build, 0.00s):*

```text
{'maize': {'revenue': 504000, 'variable_cost': 192000, 'gross_margin': 312000, 'gm_per_ha': 78000, 'cost_per_t': 11429, 'breakeven_price': 11429, 'breakeven_yield': 2}, 'beans': {'revenue': 252000, 'variable_cost': 82000, 'gross_margin': 170000, 'gm_per_ha': 85000, 'cost_per_t': 29286, 'breakeven_price': 29286, 'breakeven_yield': 0}}
{'base': 482000.0, 'fert+30%': 450200.0, 'drought': 179600.0, 'both': 147800.0}
```

### 20.3 Cooperative allocation with fairness floors
$\max\sum_mv_ma_m$ s.t. $\sum_ma_m\le S$, $\phi\,\text{req}_m\le a_m\le\text{req}_m$. The dual of the stock constraint is
the cooperative's value of one more kg (for bulk-purchase negotiations), and the margin lost relative to no floors is
the price of fairness. If floors exceed stock, the model is infeasible and the governance body must decide.

```python
req = np.array([300., 120, 80, 250, 60]); val = np.array([25., 55, 40, 18, 60])
for floor in (0.0, 0.3):
    m = Model("coop", "max")
    for i in range(5):
        m.add_var(f"a{i}", floor * req[i], req[i])
    m.add_constraint({f"a{i}": 1 for i in range(5)}, "<=", 500, "stock")
    m.set_objective({f"a{i}": val[i] for i in range(5)})
    r = m.solve()
    print(f"floor {floor:.0%}: margin {r.objective:,.0f} | allocation {[round(r.values[f'a{i}']) for i in range(5)]} | value of +1 kg {r.duals['stock']:.1f}")
```

*Verified output (executed at build, 0.00s):*

```text
floor 0%: margin 19,400 | allocation [240, 120, 80, 0, 60] | value of +1 kg 25.0
floor 30%: margin 18,875 | allocation [165, 120, 80, 75, 60] | value of +1 kg 25.0
```

### 20.4 From recommendation to action
Allocations, plans and schedules are OPTIMIZED until an authorised person approves them. Modifications and rejections
need reasons, and the hash-chained audit log makes the decision history verifiable (section A10, labs 991–1000).


---

# Closing: Capstone, Assessment and References

## Capstone project: a cooperative season plan, end to end
Build and defend a complete season plan for a synthetic cooperative of 12 member farms:

1. **Data:** build farms, fields and soils with evidence labels and run quality reports (chapters 1, 8).
2. **Water:** compute ET₀ and Kc for each crop and simulate the soil-water balance for normal and drought seasons
   (chapter 4).
3. **Plan:** solve the cooperative crop allocation with water, budget and labour, read the binding constraints and
   the shadow price of water, and add rotation rules for the next three seasons (chapters 1–2).
4. **Risk:** build yield scenarios, compute VSS and EVPI, and choose a point on the mean–CVaR frontier with the
   cooperative board (chapters 1, 9).
5. **Inputs:** compute fertilizer requirements from soil tests, the least-cost blend, and the allocation of scarce
   stock with fairness floors (chapters 3, 20).
6. **Operations:** schedule machinery under workable days and plan the harvest with storage limits (chapters 12, 13).
7. **Market:** register expected supply, match buyer demand, optimise procurement and aggregation, and trace batches
   (chapter 6).
8. **Post-harvest:** allocate storage by temperature zone, apply FEFO, plan routes and account for losses (chapters 14–17).
9. **Governance:** take the plan through approval, with modifications and reasons, and verify the audit log.
10. **Research annex:** a QUBO benchmark of the whole-field crop choice against the MILP, with decoded feasibility
    and no advantage claims.

Deliverable: a report where every number carries its evidence label, every optimisation shows status and binding
constraints, every risk figure states its scenario set, and every recommendation records who approved it.

## Self-assessment questions
1. Why does an LP optimum lie at a vertex, and what does a zero shadow price tell you?
2. Derive the FAO-56 relation between TAW, RAW and the stress coefficient Ks.
3. Explain why crop water demand differs from irrigation demand in three distinct ways.
4. When is greedy allocation optimal? Give an agricultural example where it fails.
5. Show that VSS ≥ 0 and EVPI ≥ 0. What do large values imply for planning practice?
6. Why must a QUBO solution be decoded and checked against the original constraints?
7. A yield model has R² = 0.8 under random splits and 0.3 under farm holdout. Which do you report, and why?
8. What does `ASSESSMENT_REQUIRED` mean after a temperature excursion, and who decides next?
9. Why can a fertilizer recommendation not be computed from the crop name alone?
10. What is the price of resilience in procurement, and how is it measured?

## References (primary sources for the methods used)
- Allen, R.G., Pereira, L.S., Raes, D., Smith, M. (1998). *Crop Evapotranspiration: Guidelines for Computing Crop Water
  Requirements.* FAO Irrigation and Drainage Paper 56. (ET₀, Kc, soil-water balance; Examples 8 and 18 reproduced here.)
- Doorenbos, J., Kassam, A.H. (1979). *Yield Response to Water.* FAO Irrigation and Drainage Paper 33 (Ky).
- Steduto, P., Hsiao, T.C., Raes, D., Fereres, E. (2009). AquaCrop: the FAO crop model. *Agronomy Journal* 101(3).
  AquaCrop-OSPy: Foster et al. (2017), Kelly & Foster (2021), open-source Python implementation.
- Rockafellar, R.T., Uryasev, S. (2000). Optimization of conditional value-at-risk. *Journal of Risk* 2(3).
- Birge, J.R., Louveaux, F. (2011). *Introduction to Stochastic Programming.* Springer (VSS, EVPI).
- Chvátal, V. (1983). *Linear Programming.* Freeman (simplex, duality, Bland's rule).
- Chinneck, J.W. (2008). *Feasibility and Infeasibility in Optimization.* Springer (IIS, deletion filter).
- Clarke, G., Wright, J.W. (1964). Scheduling of vehicles from a central depot. *Operations Research* 12(4).
- Falconer, D.S., Mackay, T.F.C. (1996). *Introduction to Quantitative Genetics.* (breeder's equation, inbreeding.)
- Hazel, L.N. (1943). The genetic basis for constructing selection indexes. *Genetics* 28.
- Roberts, D.R. et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical or
  phylogenetic structure. *Ecography* 40.
- Vovk, V., Gammerman, A., Shafer, G. (2005). *Algorithmic Learning in a Random World* (conformal prediction).
- Lucas, A. (2014). Ising formulations of many NP problems. *Frontiers in Physics* 2:5 (QUBO encodings).
- Labuza, T.P. (1982). *Shelf-life Dating of Foods.* (Arrhenius and Q10 kinetics.)
- USDA soil texture triangle; USDA-SCS effective rainfall method.

*End of ZQL-37 master course. Continue with the 1,000-lab workbook.*
