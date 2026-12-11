# ZQL-47 — Maritime & Fisheries Intelligence and Optimisation
## Vessel Routing, Port Operations, Fleet Logistics, Sustainable Fisheries, Seafood Cold Chain and Marine Resources on One Classical-First, Hybrid-Ready, Quantum-Optional Foundation

> **Module:** ZQL-47 | **Level:** Advanced. Prerequisites: ZQL-04 (optimisation) and ZQL-06 (linear programming and
> graphs). ZQL-44 (Government), ZQL-45 (Environment & Climate) and the logistics module are strongly recommended: this
> SDK reuses their engines.
> **Built:** 2026-12-03 | **Executed examples in this document:** 96. Every output below is real and was
> produced when the course was built.
> **SDK:** `quflow_marine` 0.1.0 (`quflow-maritime-fisheries/`), which reuses `quflow_government`, `quflow_environment`
> and `quflow_maritime`.
> **Companion workbook:** [`Docs/labs/ZQL-47.md`](../labs/ZQL-47.md), with 1,000 executed labs.
> **Specification:** [`quflow-maritime-fisheries/docs/SPECIFICATION.md`](../../quflow-maritime-fisheries/docs/SPECIFICATION.md) ·
> **Domain specifications A–M:** [`quflow-maritime-fisheries/docs/DOMAIN_SPECS.md`](../../quflow-maritime-fisheries/docs/DOMAIN_SPECS.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The maritime problem in plain terms:** who has it, what it costs, and who has authority over it.
2. **The theory:** every formula and model, with its units, assumptions and limits.
3. **Worked examples**, executed against the SDK, with their real output.
4. **Failure modes and guardrails:** what the SDK refuses, and why.
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root with
`sys.path[:0] = ["quflow-maritime-fisheries", "quflow-government", "quflow-environment"]`.
`quflow_marine` adds the logistics SDK itself.

**All data is synthetic.** The "Pwani" coast uses the public coordinates of Mombasa, Lamu, Malindi, Kilifi, Shimoni,
Dar es Salaam and Zanzibar, and five open-sea waypoints. Everything else is invented and must never be used
operationally:

- fleets, berths and depths;
- protected and closed zones, emission control areas and speed-restricted areas;
- catches, quotas, stock assessments, prices, temperatures and customers.

Zones carry the authority name "Pwani Synthetic Marine Authority (demo)", so nobody mistakes them for real legal
boundaries.

### The demonstration coast

```
                         W5 (-2.80, 41.20) ── LAMU (-2.27, 40.90)
                        /                     |  14 m
           MPA-A ░░    /                      W2 (-3.00, 40.60)
           (no fishing)                       |  40 m
  MALINDI ── 9 m ── W1 (-3.70, 40.20) ────────┘
     │ 8 m        /    \ 50 m
  KILIFI ─ 8 m ─ MBA    W3 (-4.60, 40.00) ── 60 m ── W5
                  │ \    │ 40 m      CLOSE-B ▒▒ (fishing closed Nov–Mar)
            10 m  │  └───┘           ECA-X (sulphur 0.10 %) near MBA
              SHIMONI ── 30 m ── W4 (-5.60, 39.80) ── 15 m ── DAR
                                       └── 12 m ── ZNZ ── 12 m ── DAR
```

Lane labels are charted minimum depths in metres. The fleet:

- PW-BOX1 and PW-BOX2: container ships with 11.5 m and 10.2 m draught;
- PW-BULK: a bulk carrier, 12.4 m;
- PW-GEN: a general cargo ship, 7.5 m;
- PW-REEF: a reefer, 7.8 m.

The Mombasa berths are MB1 to MB4. Four fishing vessels (FV1 to FV4) work five grounds (FA1 to FA5). The snapper
stock has a synthetic assessment: r = 0.35 and K = 9,000 t, with current biomass of 3,600 t.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, reuse, principles | §1–2, §9, §13 | — |
| 1 | 1 Geography, vessels and problem schemas · 2 Constraints, formulation and orchestration · 3 Tracking, simulation and prediction | §5 | 1–3 |
| 2 | 4 Sea networks and routes · 5 Speed, weather and emissions · 6 Channel slots and re-routing | §3.1 | 4–6 |
| 3 | 7 Berth allocation and JIT · 8 Cranes, yard and port resources | §3.2 | 7–8 |
| 4 | 9 Fleet allocation · 10 Liner services, repositioning and network design | §3.3 | 9–10 |
| 5 | 11 Stock, scenarios and harvest control · 12 Effort, species, bycatch, aquaculture and IUU indicators | §3.4 | 11–12 |
| 6 | 13 Shelf life, excursions and cold routes · 14 Inventory, storage, failure response and traceability | §3.5 | 13–14 |
| 7 | 15 Marine protected areas and reserve design · 16 Monitoring, response, spills and infrastructure | §3.6 | 15–16 |
| 8 | 17 Quantum suitability, QUBO studies and validation · 18 Integrations, AIS and integrated workflows | §4, §6, §8, §12 | 17–18 |
| 9 | 19 Safety, governance and approval · 20 Platform, Kenya, reference projects and the failure catalogue | §7, §9–10, §14 | 19–20 |

---

## 0.1 Why maritime planning needs one foundation

The blue economy runs on decisions taken by different people with different authority:

- A **voyage planner** chooses a route and speed. The **master** decides how the ship is actually navigated, under
  SOLAS and COLREG.
- A **port planner** allocates berths, cranes and yard space. The **harbour master** and **VTS** control movements in
  port waters.
- A **fleet manager** matches vessels to contracts and sets liner frequencies.
- A **fisheries manager** plans effort and landings. The **fisheries authority** sets quotas, closures and licences on
  the advice of a **scientific body**.
- A **cold-chain operator** keeps fish cold and traceable from catch to customer, under its HACCP plan.
- A **marine authority** designates protected areas, commands spill response and enforces the law.

Their problems are linked:

- An arrival time is a berth request.
- A berth delay is lost shelf life for the reefer cargo.
- A fishing plan is a landing schedule for the cold store.
- A protected area is both a constraint on every route and fishing plan, and the outcome of a reserve-design problem.

A planning tool that treats each problem in isolation optimises the parts and loses the whole.

## 0.2 What the SDK is, and what it is not

**It is** one computational foundation shared by six domains:

- one geography;
- one vessel model;
- one constraint engine, where every rule names its authority;
- one problem engine (MILP, graph and convex), with honest statuses;
- one audit trail;
- one approval workflow;
- one research harness that benchmarks quantum and quantum-inspired samplers against exact classical baselines.

**It is not:**

| It does not | Because | In code |
|---|---|---|
| steer, avoid collisions, control autonomous vessels or order emergency manoeuvres | the master, certified bridge systems (ECDIS, ARPA, autopilot) and VTS hold navigation authority | `NavigationAuthorityRefused`, for every role including admin |
| set quotas, issue licences, designate MPAs, close fisheries or impose penalties | fisheries and marine authorities and the courts hold regulatory authority | `RegulatoryAuthorityRefused` |
| assess fish stocks or predict ecosystem responses from nothing | stock assessment is a scientific product with named authors | `ScientificBasisRequired` |
| accuse vessels of illegal fishing | IUU outputs are indicators for human investigation | the IUU module's wording and scoring |
| claim quantum advantage | none has been demonstrated on these problems | every benchmark verdict says so |

```python
import sys
sys.path[:0] = ["quflow-maritime-fisheries", "quflow-government", "quflow-environment"]
import quflow_marine
from quflow_marine import MODULES
from quflow_marine.guardrails import NAVIGATION_ACTIONS, REGULATORY_ACTIONS, CHECKLIST
print("quflow_marine", quflow_marine.__version__)
for k, v in MODULES.items():
    print(f"  {k:<20} {v}")
print("refused navigation actions:", sorted(NAVIGATION_ACTIONS))
print("refused regulatory actions:", sorted(REGULATORY_ACTIONS))
print("implementation checklist:", list(CHECKLIST))
```

*Verified output (executed at build, 4.74s):*

```text
quflow_marine 0.1.0
  core                 §5.1–5.9 shared foundation
  routing              §3.1
  port                 §3.2
  fleet                §3.3
  fisheries            §3.4
  coldchain            §3.5
  marine               §3.6
  quantum              §4, §5.3
  validation           §8
  integrations         §6
  guardrails           §9
  kenya                §10
  specs                §11
  workflows            §12
  architecture         §5, §12, §13
  client               §5.10, §7
  platform             REST API
  cli                  CLI
  demo                 synthetic Pwani coast
  reference_projects   end-to-end projects
  failure_tests        failure catalogue
refused navigation actions: ['autonomous_control', 'collision_avoidance', 'emergency_manoeuvre', 'navigation_safety_system', 'override_autopilot', 'override_ecdis', 'set_course', 'set_speed_order', 'steer']
refused regulatory actions: ['close_fishery', 'designate_mpa', 'determine_tac', 'enforce_conservation', 'grant_fishing_permission', 'impose_penalty', 'issue_fishing_licence', 'set_quota']
implementation checklist: ['navigational safety reviewed by the master or a qualified officer', 'maritime regulations checked', 'environmental requirements checked', 'operational constraints checked']
```

## 0.3 Reuse, not duplication

The SDK does not build a second optimiser. It imports the engines that earlier modules built and tested.

```python
from quflow_marine._reuse import REUSED
for k, v in REUSED.items():
    print(f"{k}\n    {v}")
```

*Verified output (executed at build, 0.00s):*

```text
quflow_government.optimisation.milp
    Model, explain_infeasible, solve_lexicographic
quflow_government.optimisation.algorithms
    hungarian, knapsack_01, held_karp, two_opt, weighted_interval_scheduling
quflow_government.optimisation.routing
    vrptw, vrptw_insertion, check_routes, orienteering_tw, haversine_km
quflow_government.optimisation.location
    p_median, max_coverage, min_facilities_cover
quflow_government.optimisation.network
    min_cost_flow, max_flow
quflow_government.optimisation.scheduling
    Activity, cpm
quflow_government.optimisation.decision
    pareto_front, epsilon_constraint, robust_choice
quflow_government.core.provenance / audit / platform
    fingerprint, utc_now, AuditLedger, Store, JobQueue, EventBus, KeyStore, TokenBucket, totp, verify_totp, authorise
quflow_environment.quantum
    energy, brute_force, anneal, qaoa_p1, study, NO_ADVANTAGE
quflow_maritime.berth (logistics)
    plan_berths, Vessel, Quay (continuous-quay berth + crane greedy)
```

The practical consequence is that one bug fix helps every SDK. ZQL-47 found one in the shared key store: revoking a key
by its full token silently left it valid. The fix went into the Government, Environment, Hospitality and Smart City
SDKs, each with a regression test. Chapter 20 shows the test.

## 0.4 The principles

```python
from quflow_marine.architecture import PRINCIPLES, ENGINES
for name, where in PRINCIPLES.items():
    print(f"{name:<34} → {where}")
print()
for e in ENGINES:
    print("engine", e)
```

*Verified output (executed at build, 0.01s):*

```text
1 industry-first engineering       → every module starts from a named §3 solution (SOLUTIONS maps in each domain package)
2 scientific integrity             → SUITABILITY rates quantum per structure; auto mode runs classical; fisheries need StockAssessment (ScientificBasisRequired)
3 hybrid by design                 → HybridOrchestrator modes classical/quantum/hybrid share one model and one checker
4 modular architecture             → six domain packages importable independently; they share only core/
5 developer accessibility          → QuFlowMaritime client hides QUBO details; qubo_study exposes them on request
6 operational relevance            → each solution names its user and authority note in its output
7 environmental responsibility     → zones, quotas, seasons, bycatch caps are hard constraints; emissions are first-class objectives
8 explainability                   → excluded lanes, closure reasons, IIS explanations, binding resources and evidence tiers are returned
9 reproducibility                  → ExecutionRecord (data and model fingerprints, seed, environment) and Tracker.reproduce
10 hardware independence           → orchestrator backends are plain callables (Q, seed) → bits; no vendor SDK is imported
11 scalability                     → exact methods are size-guarded and fall back to labelled heuristics (insertion, 2-opt, greedy, continuous-quay)
12 honest performance claims       → OPTIMAL only with a proof; samples FEASIBLE; NO_ADVANTAGE unless evidence is supplied

engine 5.1 maritime problem modelling engine
engine 5.2 optimisation formulation engine
engine 5.3 quantum algorithm engine
engine 5.4 classical optimisation engine
engine 5.5 hybrid orchestration engine
engine 5.6 maritime simulation engine
engine 5.7 environmental and regulatory constraint engine
engine 5.8 AI and predictive intelligence integration
engine 5.9 benchmarking and evaluation engine
engine 5.10 developer interface
```

Four of them shape every chapter:

1. **Honest status.**
   - OPTIMAL is reported only with a proof: Dijkstra on non-negative weights, a closed branch-and-bound gap, or a
     convexity argument.
   - Heuristics and samplers report FEASIBLE.
   - Unmet demand reports PARTIAL.
   - A plan that cannot exist is reported INFEASIBLE, with a proof: which lane, which deadline, which quota.
2. **Constraints are records, not code.** A protected area, quota, draught limit or speed limit carries the authority
   that issued it and its reference. A rule that cannot be evaluated because data is missing is UNKNOWN, never PASS.
3. **Conclusions are computed.** No sentence in a report, a reference project or this course states a number that the
   code did not compute.
4. **Classical first.** The quantum path runs only when requested, is benchmarked against HiGHS, falls back to it on any
   failure, and never claims optimality for a sample.


---

# Part 1 — The shared foundation (§5)

## Chapter 1 — Geography, vessels and problem schemas

### 1.1 Distances on the sphere

Maritime distances are measured in nautical miles. One nautical mile is one minute of arc of latitude, so a degree of
latitude is about 60 nm.

Over the distances used for coastal and regional planning, the great-circle (haversine) distance on a sphere of radius
R = 3,440.065 nm is accurate to a fraction of a percent:

  d = 2R · asin √( sin²(Δφ/2) + cos φ₁ cos φ₂ sin²(Δλ/2) )

The planning network stores the haversine length of each lane. A real lane can be longer, for example when it follows a
traffic separation scheme. Pass the charted length with `add_lane(..., nm=...)` when you have it.

```python
from quflow_marine import demo
from quflow_marine.core.geo import haversine_nm, bearing_deg, point_in_polygon, leg_crosses, polygon_area_nm2
net = demo.network()
for a, b in [("MBA", "LAMU"), ("MBA", "DAR"), ("MBA", "MALINDI"), ("DAR", "ZNZ")]:
    print(f"{a:>7} → {b:<7} {haversine_nm(net.nodes[a], net.nodes[b]):7.1f} nm, initial bearing {bearing_deg(net.nodes[a], net.nodes[b]):5.1f}°")
print(f"one degree of latitude at the equator: {haversine_nm((0, 0), (1, 0)):.2f} nm")
mpa = demo.zones()[0]
print(f"{mpa.id} area ≈ {polygon_area_nm2(mpa.polygon):.0f} nm²; FA1 at (-3.30, 40.50) inside: {point_in_polygon((-3.30, 40.50), mpa.polygon)}")
print("lane W1→W2 crosses MPA-A:", leg_crosses(net.nodes['W1'], net.nodes['W2'], mpa.polygon))
```

*Verified output (executed at build, 0.03s):*

```text
    MBA → LAMU      130.3 nm, initial bearing  34.5°
    MBA → DAR       167.3 nm, initial bearing 187.8°
    MBA → MALINDI    57.2 nm, initial bearing  28.1°
    DAR → ZNZ        40.1 nm, initial bearing 351.4°
one degree of latitude at the equator: 60.04 nm
MPA-A area ≈ 629 nm²; FA1 at (-3.30, 40.50) inside: True
lane W1→W2 crosses MPA-A: True
```

`leg_crosses` samples points along the leg (40 by default). Sampling is deliberate:

- It handles concave polygons and polygons that a straight leg enters and leaves.
- It is conservative enough for planning.

The cost is that a leg which clips a tiny corner of a zone between two sample points can be missed. For
navigation-grade work, a certified ECDIS performs the check; QUFlow is a planning tool.

### 1.2 The vessel model

Fuel consumption is modelled with the **propeller law**. Required power, and hence fuel per day, grows roughly with the
cube of speed:

  F(v) = F_d · (v / v_d)ⁿ · ((ls + λ·DWT) / (ls + DWT))^(2/3) · w

where:

- F_d is the fuel per day at design speed v_d, laden, in calm water;
- n ≈ 3 is the speed exponent;
- ls is the lightship weight and λ ∈ [0, 1] is the load factor;
- the 2/3 power is the admiralty-coefficient displacement correction;
- w ≥ 1 is the weather (added-resistance) factor.

Fuel per **voyage** is F(v) · d / (24v), which scales with v^(n−1) = v². Halving speed therefore cuts voyage fuel to a
quarter but doubles the time at sea.

```python
F = {v.id: v for v in demo.fleet()}
box = F["PW-BOX1"]
print(f"{box.id}: design {box.design_speed_kn} kn, {box.fuel_tpd} t/day, draught {box.draught_m} m, fuel {box.fuel_type}")
for v in (10, 12, 14, 16, 18):
    print(f"  {v:>2} kn: {box.fuel_tpd_at(v):6.2f} t/day | 1,000 nm: {1000 / v:6.1f} h, {box.fuel_for(1000, v):6.1f} t fuel, {box.co2_t(box.fuel_for(1000, v)):6.1f} t CO2")
print(f"ballast (λ = 0) at design speed: {box.fuel_tpd_at(18, load=0.0):.2f} t/day; laden in Hs-driven weather w = 1.18: {box.fuel_tpd_at(18, weather=1.18):.2f} t/day")
from quflow_marine.core.model import FUEL_CO2
print("CO2 factors (t CO2 / t fuel):", FUEL_CO2)
```

*Verified output (executed at build, 0.00s):*

```text
PW-BOX1: design 18 kn, 55 t/day, draught 11.5 m, fuel VLSFO
  10 kn:   9.43 t/day | 1,000 nm:  100.0 h,   39.3 t fuel,  123.8 t CO2
  12 kn:  16.30 t/day | 1,000 nm:   83.3 h,   56.6 t fuel,  178.3 t CO2
  14 kn:  25.88 t/day | 1,000 nm:   71.4 h,   77.0 t fuel,  242.7 t CO2
  16 kn:  38.63 t/day | 1,000 nm:   62.5 h,  100.6 t fuel,  317.0 t CO2
  18 kn:  55.00 t/day | 1,000 nm:   55.6 h,  127.3 t fuel,  401.2 t CO2
ballast (λ = 0) at design speed: 20.69 t/day; laden in Hs-driven weather w = 1.18: 64.90 t/day
CO2 factors (t CO2 / t fuel): {'HFO': 3.114, 'VLSFO': 3.151, 'MGO': 3.206, 'LNG': 2.75, 'methanol': 1.375}
```

The CO₂ factors are the IMO carbon factors C_F for each fuel. Changing the fuel type changes emissions without changing
the hull model.

### 1.3 Entities that carry their own rules

Berths, ports, cargo lots, zones, fishing areas, stock assessments, cold stores and products are data classes that
validate themselves. A `Berth` knows whether a vessel fits it and, if not, explains why:

```python
fits = loa ≤ length  and  draught + UKC ≤ depth  and  vessel class ∈ berth cargo types
```

```python
B = {b.id: b for b in demo.berths()}
for v in demo.fleet():
    ok = [b for b in B.values() if b.fits(v)]
    print(f"{v.id:<8} fits {[b.id for b in ok]}")
print("why PW-BULK cannot use MB4:", B["MB4"].why_not(F["PW-BULK"]))
```

*Verified output (executed at build, 0.00s):*

```text
PW-BOX1  fits ['MB1']
PW-BOX2  fits ['MB1', 'MB2']
PW-BULK  fits ['MB3']
PW-GEN   fits ['MB2', 'MB3', 'MB4']
PW-REEF  fits ['MB4']
why PW-BULK cannot use MB4: ['LOA 200 m > berth length 150 m', 'draught 12.4 m + UKC 1.0 m > depth 9.5 m', "berth handles ['general', 'reefer'], not bulk"]
```

Zones carry an authority and a reference, and may be active only in certain months, with a wrap-around: (11, 3) means
November to March.

```python
for z in demo.zones():
    print(f"{z.id:<8} {z.kind:<19} applies to {z.applies_to}, active {z.active or 'all year'}, speed limit {z.max_speed_kn}, authority: {z.authority} ({z.reference})")
close_b = demo.zones()[1]
print("CLOSE-B active in Dec, Mar, Apr, Oct:", [close_b.active_in(m) for m in (12, 3, 4, 10)])
```

*Verified output (executed at build, 0.00s):*

```text
MPA-A    protected           applies to ('fishing',), active all year, speed limit None, authority: Pwani Synthetic Marine Authority (demo) (Demo Notice 1/2026)
CLOSE-B  closed              applies to ('fishing',), active (11, 3), speed limit None, authority: Pwani Synthetic Marine Authority (demo) (Demo Notice 2/2026)
ECA-X    eca                 applies to ('all',), active all year, speed limit None, authority: Pwani Synthetic Marine Authority (demo) (Demo Notice 3/2026)
WHALE-S  traffic_separation  applies to ('all',), active all year, speed limit 10, authority: Pwani Synthetic Marine Authority (demo) (Demo Notice 4/2026)
CLOSE-B active in Dec, Mar, Apr, Oct: [True, True, False, False]
```

### 1.4 Problem schemas

The SDK has 14 named problem schemas. Each states:

- its domain and mathematical class;
- the entities and fields it needs;
- its objectives and hard and soft constraints;
- the solvers it supports;
- an honest note on quantum relevance.

`validate_problem` reports **every** missing item at once. One complete error message is better than fourteen
round trips.

```python
from quflow_marine.core.model import SCHEMAS, validate_problem
from quflow_marine.exceptions import ValidationError
for s in SCHEMAS.values():
    print(f"{s.name:<20} {s.domain:<10} {s.math_class:<52} quantum: {s.quantum}")
try:
    validate_problem("berth_allocation", {"vessels": []})
except ValidationError as e:
    print("\nincomplete definition →", e)
```

*Verified output (executed at build, 0.00s):*

```text
vessel_route         routing    constrained shortest path + convex speed optimisation quantum: none: polynomial classical algorithms are exact
multi_stop_voyage    routing    TSP with fixed ends                                  quantum: QUBO (n² binaries) for research only
channel_slots        routing    assignment with conflicts                            quantum: QUBO candidate (selected)
berth_allocation     port       discrete berth allocation MILP                       quantum: time-indexed QUBO candidate (selected)
crane_allocation     port       integer resource allocation                          quantum: possible, not selected
yard_allocation      port       stacking assignment                                  quantum: possible, not selected
fleet_assignment     fleet      generalised assignment                               quantum: QUBO candidate
repositioning        fleet      min-cost flow                                        quantum: none: totally unimodular, solved exactly in polynomial time
effort_allocation    fisheries  MILP within supplied quotas                          quantum: QUBO for ground selection only
cold_chain_route     coldchain  VRPTW with quality deadlines                         quantum: research only
cold_storage         coldchain  assignment with compatibility                        quantum: possible, not selected
reserve_selection    marine     set cover with budget                                quantum: QUBO candidate (selected)
sensor_placement     marine     maximal covering                                     quantum: QUBO candidate
spill_response       marine     assignment with deadlines                            quantum: possible, not selected

incomplete definition → berth_allocation: definition is missing ['berths', 'eta', 'handling_h']
```

Notice which schemas say "none". Shortest paths, min-cost flow and convex speed optimisation are solved **exactly in
polynomial time**. Presenting a quantum method for them would be dishonest, however fashionable it is.

## Chapter 2 — Constraints, formulation and orchestration

### 2.1 The constraint engine

Every regulated limit becomes a `Rule` with these fields:

- id;
- kind: hard or soft;
- authority and reference;
- description;
- a check that returns findings: status (PASS, FAIL or UNKNOWN), item, observed value and limit.

`ConstraintEngine.validate` runs every applicable rule and returns a traceable report.

The rule factories cover:

- zones: protected, closed or restricted;
- draught plus under-keel clearance;
- quotas, effort caps and closed seasons;
- zone speed limits;
- the 0.10 % sulphur limit in emission control areas (MARPOL Annex VI, regulation 14);
- wave-height limits.

```python
from quflow_marine.core.constraints import ConstraintEngine, zone_rule, draught_rule, quota_rule, speed_rule, eca_fuel_rule, hs_rule
Z = {z.id: z for z in demo.zones()}
E = ConstraintEngine()
for r in (zone_rule(Z["MPA-A"]), zone_rule(Z["CLOSE-B"]), speed_rule(Z["WHALE-S"]), eca_fuel_rule(Z["ECA-X"]), draught_rule(), hs_rule(4.0),
          quota_rule({"tuna": 12, "snapper": 5}, demo.AUTH, "Demo Quota Notice 2026")):
    E.add(r)
route = net.route("MBA", "LAMU", box, 14)
legs = [{**l, "speed_kn": 14, "fuel_sulphur_pct": 0.5, "hs_m": 2.5} for l in route["legs"]]
rep = E.validate({"legs": legs, "draught_m": box.draught_m, "month": 12, "activity": "transit"})
print("verdict:", rep["verdict"], "| checked:", rep["checked"])
for f in rep["hard_violations"]:
    print(f"  FAIL {f['rule']:<14} {f['item']:<16} observed {f['observed']} vs limit {f['limit']}  [{f['authority']}; {f['reference']}]")
legs_ok = [{**l, "speed_kn": 10, "fuel_sulphur_pct": 0.08, "hs_m": 2.5} for l in route["legs"]]
print("at 10 kn on 0.08 % S fuel:", E.validate({"legs": legs_ok, "draught_m": box.draught_m, "month": 12})["verdict"])
legs_nohs = [{k: v for k, v in l.items() if k != "hs_m"} for l in legs_ok]
print("without a wave forecast:", E.validate({"legs": legs_nohs, "draught_m": box.draught_m, "month": 12})["verdict"])
```

*Verified output (executed at build, 0.02s):*

```text
verdict: FAIL | checked: 8
  FAIL speed:WHALE-S  leg MBA→W1       observed 14 vs limit 10  [Pwani Synthetic Marine Authority (demo); Demo Notice 4/2026]
  FAIL eca:ECA-X      leg MBA→W1       observed 0.5 vs limit 0.1  [Pwani Synthetic Marine Authority (demo); Demo Notice 3/2026]
at 10 kn on 0.08 % S fuel: PASS
without a wave forecast: UNKNOWN: missing data for some rules
```

The last line matters most. When the forecast is missing, the wave-limit rule cannot be evaluated. The engine says
UNKNOWN, and the plan is **not compliant**. Treating missing data as a pass is how unsafe plans get approved.

### 2.2 From MILP to QUBO

A quantum annealer or QAOA circuit accepts a **QUBO**: minimise xᵀQx over binary x. `milp_to_qubo` converts a
pure-binary MILP as follows:

1. Each equality row aᵀx = b becomes the penalty P(aᵀx − b)².
2. Each inequality aᵀx ≤ b gets an integer slack s ∈ [0, b − min aᵀx]. The slack is encoded in bounded binary bits
   (1, 2, 4, …, plus a remainder so it cannot exceed its range), and the row becomes P(aᵀx + s − b)².
3. The penalty is P = 1 + Σ|c|. That exceeds any objective difference, so violating a row never pays.
4. For a maximisation problem, the objective's sign is flipped.

`decode` maps a sample back to the original variables and **re-checks every row**. A sample that breaks a constraint is
reported as infeasible, whatever its energy.

```python
import itertools
import numpy as np
from quflow_marine.quantum import ground_selection_model
from quflow_marine.core.formulation import milp_to_qubo, qubo_size_report
m = ground_selection_model({"FA2": 5, "FA4": 4, "FA5": 3, "FA3": 6}, {"FA2": 2, "FA4": 2, "FA5": 1, "FA3": 3}, 4)
conv = milp_to_qubo(m)
print(qubo_size_report(conv))
Q = conv["Q"]
n = Q.shape[0]
best = min((float(np.array(x) @ Q @ np.array(x)), x) for x in itertools.product([0, 1], repeat=n))
dec = conv["decode"](np.array(best[1]))
print("exhaustive QUBO minimum decodes to", {k: v for k, v in dec.items() if k != "solution"})
print("HiGHS on the MILP:", m.solve().objective_value)
```

*Verified output (executed at build, 0.06s):*

```text
{'binaries': 7, 'decision': 4, 'slack': 3, 'quadratic_terms': 21, 'density': 1.0, 'clique_embedding_estimate_qubits': 21}
exhaustive QUBO minimum decodes to {'feasible': True, 'violations': [], 'objective': 9.0}
HiGHS on the MILP: 9.0
```

The QUBO is larger than the MILP: four decision bits became seven binaries. The extra three are slack bits for the
vessel-day budget. That growth is the first cost of a quantum formulation, and the suitability matrix (Chapter 17)
accounts for it.

### 2.3 The hybrid orchestrator

`HybridOrchestrator.solve(name, model, mode, backend)` is the single entry point for running a model:

| mode | what runs | status reported |
|---|---|---|
| `auto` | the classical exact solver (production path) | OPTIMAL with gap 0, or INFEASIBLE with the irreducible infeasible set |
| `classical` | the same | same |
| `quantum` | QUBO → backend (simulated annealing, QAOA p=1, exhaustive or a callable) → decode and re-check | FEASIBLE (a sample is never proven optimal) |
| `hybrid` | quantum samples fix part of the decision; HiGHS solves the rest | FEASIBLE |

When the backend raises an error, times out or returns no feasible sample, the orchestrator falls back to the classical
answer and records why.

```python
from quflow_marine.core.orchestration import HybridOrchestrator
H = HybridOrchestrator()
for mode in ("auto", "quantum", "hybrid"):
    r = H.solve("grounds", m, mode=mode, seed=0)
    print(f"{mode:<8} status {r['status']:<9} objective {r['objective']}  fallback {r['record'].fallback}")
def broken(Q, seed):
    raise RuntimeError("QPU queue unavailable")
r = H.solve("grounds", m, mode="quantum", backend=broken)
print("broken backend →", r["status"], r["objective"], "| fallback:", r["record"].fallback)
```

*Verified output (executed at build, 1.15s):*

```text
auto     status OPTIMAL   objective 9.0  fallback None
quantum  status FEASIBLE  objective 9.0  fallback None
hybrid   status FEASIBLE  objective 9.0  fallback None
broken backend → OPTIMAL 9.0 | fallback: backend error: RuntimeError: QPU queue unavailable
```

## Chapter 3 — Tracking, simulation and prediction

### 3.1 Reproducibility records

Every orchestrated run produces an `ExecutionRecord`. It holds:

- a data fingerprint and a model fingerprint (SHA-256 of a canonical JSON);
- the solver and its configuration, and the seed;
- the environment: Python, numpy, scipy, networkx and the platform. "quantum_hardware: none (classical simulation)"
  says so explicitly when no hardware was used;
- the timing, status, objective, any fallback, and a log.

`Tracker.reproduce` re-runs a record and checks that the data, the model and the objective all match.

```python
rec = H.solve("grounds", m)["record"]
print({k: v for k, v in rec.to_dict().items() if k in ("problem", "solver", "seed", "status", "objective", "fallback")})
print("data fingerprint:", rec.data_fingerprint[:16], "… | environment:", rec.environment["python"], rec.environment["quantum_hardware"])
```

*Verified output (executed at build, 0.07s):*

```text
{'problem': 'grounds', 'solver': 'classical/HiGHS (auto requested)', 'seed': 0, 'status': 'OPTIMAL', 'objective': 9.0, 'fallback': None}
data fingerprint: f7bb621928aa4c3a … | environment: 3.11.9 none (classical simulation)
```

### 3.2 Port and voyage simulation

**Queueing theory.** A port with c berths, Poisson arrivals at rate λ and exponential handling at rate μ is an M/M/c
queue. Its mean wait has the closed form of the **Erlang C** formula. The simulator reproduces that formula, which is
how we know the simulator is right before we use it on schedules the formula cannot handle.

```python
from quflow_marine.core.simulation import erlang_c, simulate_port, simulate_voyage
lam, mu = 0.12, 1 / 20          # a vessel every 8.3 h; 20 h mean handling
for c in (3, 4, 5):
    ex = erlang_c(lam, mu, c)
    sim = simulate_port(c, lam=lam, mu=mu, n=20000, seed=1, warmup=1000)
    print(f"c = {c}: ρ = {ex['rho']:.2f}  Erlang C W_q = {ex['wq_h']:6.2f} h | simulated {sim['mean_wait_h']:6.2f} h (P90 {sim['p90_wait_h']:.1f} h)")
```

*Verified output (executed at build, 0.25s):*

```text
c = 3: ρ = 0.80  Erlang C W_q =  21.57 h | simulated  21.36 h (P90 61.5 h)
c = 4: ρ = 0.60  Erlang C W_q =   3.59 h | simulated   3.62 h (P90 13.3 h)
c = 5: ρ = 0.48  Erlang C W_q =   0.87 h | simulated   0.92 h (P90 1.3 h)
```

The simulated waits match the formula to within sampling error, which validates the simulator. Moving from three to
four berths cuts the mean wait about sixfold, and the fifth berth cuts it again about fourfold. Queues are very
sensitive to utilisation as ρ approaches 1, and at ρ = 1 exactly the queue has no steady state. That non-linearity is
why "just a little more cargo" can collapse a port's service level.

```python
print(erlang_c(0.15, 1 / 20, 3))     # ρ = 1: unstable, the wait grows without bound
```

*Verified output (executed at build, 0.00s):*

```text
{'stable': False, 'rho': 1.0, 'p_wait': 1.0, 'wq_h': inf}
```

At ρ = 1 the queue is unstable. Floating-point arithmetic computes ρ = 0.15 / (3 × 0.05) as 0.9999999999999999. Before
ZQL-47 fixed the check, `erlang_c` reported that queue as "stable", with a wait of 3.6 × 10¹⁶ hours. A regression test
now pins the behaviour.

**Voyage risk.** `simulate_voyage` treats each leg's weather factor as uncertain. It draws a log-normal around the
forecast and assumes constant engine power, so speed falls as w^(−1/3). From the runs it reports distributions of
arrival time and fuel.

```python
legs = [{"nm": l["nm"], "weather": w} for l, w in zip(net.route("MBA", "DAR", box)["legs"], (1.05, 1.20, 1.10))]
sv = simulate_voyage(box, legs, 14, n=4000, seed=2, deadline_h=13.5)
print({k: round(v, 3) if isinstance(v, float) else v for k, v in sv.items() if not isinstance(v, (list, dict))})
```

*Verified output (executed at build, 0.00s):*

```text
{'mean_h': 13.33, 'p90_h': 13.756, 'mean_fuel_t': 14.373, 'p90_fuel_t': 14.832, 'calm_h': 12.751, 'runs': 4000, 'seed': 2, 'p_on_time': 0.72}
```

In calm water the voyage takes `calm_h`. The forecast weather adds about half an hour on average, and the uncertainty
around the forecast spreads arrivals so that a 13.5 h berth slot is met only with probability `p_on_time`. That
probability, not the mean, is what a berth planner needs.

### 3.3 Predictions are labelled and governed

A prediction is a different kind of object from a decision.

- A `Prediction` has a kind (weather, eta, demand, condition, congestion or catch_rate), a target, a value, an
  interval, a source, a model id and an issue time.
- A model must be **registered with validation evidence**, such as a backtest error, before its predictions can be
  used.
- An expired prediction raises `StaleDataError`.
- `label_decision` attaches the list of predictions a decision depended on.

```python
from quflow_marine.core.predictive import Prediction, PredictionRegistry, eta_from_track, backtest, seasonal_naive, ewma, label_decision
from quflow_marine.exceptions import StaleDataError, NotFound
track = [{"t_h": t, "lat": -4.06 + 0.06 * t, "lon": 39.67 + 0.04 * t, "sog_kn": s} for t, s in zip(range(6), (13.5, 14.2, 13.9, 14.1, 13.8, 14.0))]
eta = eta_from_track(track, net.nodes["MALINDI"])
print("ETA:", {k: round(v, 2) if isinstance(v, float) else v for k, v in eta.items()})
R = PredictionRegistry()
p = Prediction("eta", "PW-GEN", eta["eta_h"], "AIS", "eta-gc-v1", "2026-03-01T06:00:00", (eta["eta_h"] - 0.5, eta["eta_h"] + 0.8))
try:
    R.use(p, "2026-03-01T07:00:00")
except NotFound as e:
    print("unregistered model →", e)
R.register("eta-gc-v1", "eta", "port planning", lambda: p, {"mae_h": 0.42, "n": 380}, max_age_h=3)
print("registered and fresh →", R.use(p, "2026-03-01T07:00:00").output_type)
try:
    R.use(p, "2026-03-01T12:00:00")
except StaleDataError as e:
    print("6 h later →", e)
weekly = [40, 52, 47, 61, 44, 55, 49, 63, 46, 58]
print("seasonal-naive forecast (season 2):", seasonal_naive(weekly, 2, 4), "| EWMA:", round(ewma(weekly), 2))
print("backtest of the naive forecast:", {k: round(v, 3) for k, v in backtest(seasonal_naive(weekly[:6], 2, 4), weekly[6:]).items()})
print(label_decision({"berth": "MB2", "start_h": 12.0}, [p])["depends_on_predictions"])
```

*Verified output (executed at build, 0.00s):*

```text
ETA: {'eta_h': 7.57, 'remaining_nm': 35.72, 'mean_sog_kn': 13.92, 'method': 'great-circle distance ÷ recent mean SOG'}
unregistered model → prediction from unregistered model 'eta-gc-v1': register it with validation evidence first
registered and fresh → PREDICTION
6 h later → eta forecast for PW-GEN is 6.0 h old (limit 3 h)
seasonal-naive forecast (season 2): [46, 58, 46, 58] | EWMA: 53.37
backtest of the naive forecast: {'mae': 4.5, 'rmse': 5.05, 'bias': -4.5, 'mape': 0.081, 'n': 4}
[{'kind': 'eta', 'target': 'PW-GEN', 'model_id': 'eta-gc-v1', 'issued_at': '2026-03-01T06:00:00'}]
```

**Labs:** use cases 1–3 rebuild the haversine formula, the propeller law, the berth fit test, the constraint engine's
UNKNOWN rule, the slack encoding of the QUBO, the Erlang C check and the prediction registry by hand.


---

# Part 2 — Vessel routing and voyage optimisation (§3.1)

## Chapter 4 — Sea networks and routes

### 4.1 The network and the feasibility filter

The planning network has three parts:

- **nodes:** ports and open-sea waypoints;
- **lanes:** undirected edges, each with a length (nm), a charted minimum depth (m), a fee and a kind;
- **closures:** lanes a notice to mariners has closed.

Before any search, `usable(vessel, zones, month, activity)` removes every lane the vessel may not use, and records why:

- the lane is **closed** by notice;
- **draught** plus under-keel clearance exceeds the lane's charted depth;
- the lane **enters a protected, closed, restricted or hazard zone** that is active in the month and applies to the
  activity: "transit" for merchant ships, "fishing" for fishing vessels.

The order matters: filter first, then optimise. The shortest path on the filtered graph is the shortest *permitted*
path. The alternative is to optimise first and then check, which produces a short route that has to be thrown away.

```python
from quflow_marine import demo
from quflow_marine.routing import SeaNetwork
net = demo.network()
F = {v.id: v for v in demo.fleet()}
Z = demo.zones()
for vid in ("PW-GEN", "PW-BOX2", "PW-BULK"):
    G, excluded = net.usable(F[vid])
    print(f"{vid} (draught {F[vid].draught_m} m): {G.number_of_edges()} of {len(net.lanes)} lanes usable")
    for e in excluded:
        print(f"    excluded {e['lane']:<16} {'; '.join(e['reasons'])}")
```

*Verified output (executed at build, 0.01s):*

```text
PW-GEN (draught 7.5 m): 14 of 16 lanes usable
    excluded MBA–KILIFI       draught 7.5 + UKC 1.0 > depth 8 m
    excluded KILIFI–MALINDI   draught 7.5 + UKC 1.0 > depth 8 m
PW-BOX2 (draught 10.2 m): 12 of 16 lanes usable
    excluded W1–MALINDI       draught 10.2 + UKC 1.0 > depth 9 m
    excluded MBA–KILIFI       draught 10.2 + UKC 1.0 > depth 8 m
    excluded KILIFI–MALINDI   draught 10.2 + UKC 1.0 > depth 8 m
    excluded MBA–SHIMONI      draught 10.2 + UKC 1.0 > depth 10 m
PW-BULK (draught 12.4 m): 10 of 16 lanes usable
    excluded W1–MALINDI       draught 12.4 + UKC 1.0 > depth 9 m
    excluded MBA–KILIFI       draught 12.4 + UKC 1.0 > depth 8 m
    excluded KILIFI–MALINDI   draught 12.4 + UKC 1.0 > depth 8 m
    excluded W4–ZNZ           draught 12.4 + UKC 1.0 > depth 12 m
    excluded MBA–SHIMONI      draught 12.4 + UKC 1.0 > depth 10 m
    excluded ZNZ–DAR          draught 12.4 + UKC 1.0 > depth 12 m
```

### 4.2 Shortest routes by distance, time and cost

`route(origin, dest, vessel, speed, objective)` runs **Dijkstra** on the filtered graph. Every lane weight is
non-negative, so Dijkstra is exact: the status is OPTIMAL and the proof says so.

| objective | lane weight |
|---|---|
| distance | nm |
| time | nm / speed |
| cost | fuel(nm, speed) × fuel price + fee + day rate × hours / 24 |

```python
for vid in ("PW-GEN", "PW-BOX1", "PW-BULK"):
    r = net.route("MBA", "LAMU", F[vid], 13)
    print(f"{vid:<8} {' → '.join(r['path']):<32} {r['distance_nm']:6.1f} nm  {r['hours']:5.1f} h  {r['fuel_t']:5.1f} t fuel  [{r['status']}: {r['proof']}]")
for vid in ("PW-GEN", "PW-BOX1", "PW-BULK"):
    r = net.route("MBA", "MALINDI", F[vid], 13)
    print(f"to Malindi, {vid:<8}", r["status"], "—", " → ".join(r["path"]) if r["path"] else r["proof"])
```

*Verified output (executed at build, 0.00s):*

```text
PW-GEN   MBA → W1 → W2 → LAMU              134.2 nm   10.3 h    6.0 t fuel  [OPTIMAL: Dijkstra on non-negative lane weights (exact)]
PW-BOX1  MBA → W1 → W2 → LAMU              134.2 nm   10.3 h    8.9 t fuel  [OPTIMAL: Dijkstra on non-negative lane weights (exact)]
PW-BULK  MBA → W1 → W2 → LAMU              134.2 nm   10.3 h   10.3 t fuel  [OPTIMAL: Dijkstra on non-negative lane weights (exact)]
to Malindi, PW-GEN   OPTIMAL — MBA → W1 → MALINDI
to Malindi, PW-BOX1  INFEASIBLE — no usable lane sequence connects MBA and MALINDI after removing 6 lanes
to Malindi, PW-BULK  INFEASIBLE — no usable lane sequence connects MBA and MALINDI after removing 6 lanes
```

To Lamu, all three ships take the same route, because the deep offshore lanes are also the shortest. Same fuel price,
different hulls: the fuel differs because each ship has its own consumption curve. Malindi separates them:

- PW-GEN (7.5 m) reaches Malindi over the 9 m lane from W1.
- For PW-BOX1 and PW-BULK, Malindi is unreachable. The answer is INFEASIBLE with the reason.

The SDK does not offer a "nearly feasible" route through shallow water.

Adding the zones for a **fishing** trip in December shows the zone filter working on the activity and the month:

```python
fv = F["PW-GEN"]
for month, activity in ((12, "transit"), (12, "fishing"), (6, "fishing")):
    G, ex = net.usable(fv, Z, month, activity)
    print(f"month {month:>2} {activity:<8}: zone exclusions {[e['lane'] for e in ex if any('zone' in w for w in e['reasons'])]}")
```

*Verified output (executed at build, 0.02s):*

```text
month 12 transit : zone exclusions []
month 12 fishing : zone exclusions ['W1–W2', 'MBA–W3', 'W3–W4', 'W3–W5', 'W1–W3']
month  6 fishing : zone exclusions ['W1–W2']
```

The protected area MPA-A is closed to fishing all year. The seasonal closure CLOSE-B applies only from November to
March. Transit is unaffected by either, because both apply only to fishing.

### 4.3 Alternatives and multi-stop voyages

`alternatives` returns the k shortest simple paths (Yen's algorithm). A planner needs alternatives because the
shortest route may be closed tomorrow, or exposed to tomorrow's weather.

`multi_stop` sequences a voyage through several ports. Kilifi's lanes are charted at 8 m, which PW-GEN's 7.5 m draught
plus 1 m under-keel clearance cannot use, so a loop that includes Kilifi is INFEASIBLE and names the unreachable port.
Otherwise the method is: 

- **Held–Karp** dynamic programming for up to 12 names, O(n²2ⁿ), which is exact;
- nearest-neighbour + 2-opt beyond that, reported as FEASIBLE.

```python
for i, a in enumerate(net.alternatives("MBA", "DAR", k=3)):
    print(f"alternative {i + 1}: {' → '.join(a['path']):<28} {a['distance_nm']:6.1f} nm")
print("\nwith Kilifi:", net.multi_stop("MBA", ["LAMU", "DAR", "ZNZ", "MALINDI", "KILIFI"], vessel=F["PW-GEN"]))
ms = net.multi_stop("MBA", ["LAMU", "DAR", "ZNZ", "MALINDI", "SHIMONI"], vessel=F["PW-GEN"])
print("PW-GEN loop:", ms["status"], ms["method"], "|", " → ".join(ms["order"]), f"| {ms['distance_nm']:.1f} nm")
import itertools
names = ["MBA", "LAMU", "DAR", "ZNZ", "MALINDI", "SHIMONI"]
D = net.distance_matrix(names, F["PW-GEN"])
best = min(sum(D[a, b] for a, b in zip((0,) + p, p + (0,))) for p in itertools.permutations(range(1, 6)))
print(f"brute force over all 120 orders: {best:.1f} nm")
```

*Verified output (executed at build, 0.01s):*

```text
alternative 1: MBA → W3 → W4 → DAR           178.5 nm
alternative 2: MBA → SHIMONI → W4 → DAR      181.1 nm
alternative 3: MBA → W3 → W4 → ZNZ → DAR     188.8 nm

with Kilifi: {'status': 'INFEASIBLE', 'unreachable': ['KILIFI'], 'proof': "no usable lane sequence reaches ['KILIFI'] from MBA for this vessel (see usable() for the excluded lanes)"}
PW-GEN loop: OPTIMAL Held–Karp dynamic programme (exact) | MBA → SHIMONI → ZNZ → DAR → MALINDI → LAMU → MBA | 675.7 nm
brute force over all 120 orders: 675.7 nm
```

## Chapter 5 — Speed, weather and emissions

### 5.1 The optimal speed

At constant speed v over distance d, the voyage cost is

  C(v) = p · F(v) · d / (24v) + h · d / (24v),   with F(v) = F_d (v/v_d)ⁿ

where p is the fuel price (per t) and h is the daily cost of the ship (charter or capital, crew and insurance). The
first term grows as vⁿ⁻¹ and the second shrinks as 1/v, so C is convex for n > 1. Setting C′(v) = 0 gives the
**Ronen speed**:

  v* = v_d · ( h / (p · F_d · (n − 1)) )^(1/n)

The speed is then clamped to the vessel's limits and to any deadline (v ≥ d / T). Notice that the distance cancels: the
optimal speed depends only on the ratio of time cost to fuel cost.

```python
from quflow_marine.routing import ronen_speed, slowest_feasible, optimise_speeds, voyage_cost, co_optimise
box = F["PW-BOX1"]
for price, day in ((400, 18000), (600, 18000), (900, 18000), (600, 40000)):
    r = ronen_speed(box, 1000, price, day)
    print(f"fuel {price}/t, ship {day}/day → v* = {r['speed_kn']:.2f} kn (unclamped {r['unconstrained_kn']:.2f}; binding: {r['binding']}); cost {r['cost']:,.0f}")
print("with a 60 h deadline:", {k: (round(v, 2) if isinstance(v, float) else v) for k, v in ronen_speed(box, 1000, 600, 18000, deadline_h=60).items() if k != "proof"})
print("deadline-only (no time cost):", slowest_feasible(box, 1000, 70)["speed_kn"], "kn —", slowest_feasible(box, 1000, 70)["proof"])
```

*Verified output (executed at build, 0.00s):*

```text
fuel 400/t, ship 18000/day → v* = 13.36 kn (unclamped 13.36; binding: none); cost 84,193
fuel 600/t, ship 18000/day → v* = 11.67 kn (unclamped 11.67; binding: none); cost 96,376
fuel 900/t, ship 18000/day → v* = 10.20 kn (unclamped 10.20; binding: none); cost 110,323
fuel 600/t, ship 40000/day → v* = 15.23 kn (unclamped 15.23; binding: none); cost 164,120
with a 60 h deadline: {'status': 'OPTIMAL', 'speed_kn': 16.67, 'unconstrained_kn': 11.67, 'binding': 'deadline/min speed', 'hours': 60.0, 'fuel_t': 109.15, 'cost': 110491.16}
deadline-only (no time cost): 14.285714285714286 kn — fuel per voyage increases with speed (n > 1), so the slowest feasible speed is optimal
```

When fuel is expensive, ships slow down ("slow steaming"). When the ship's time is expensive, they speed up. A deadline
can override both.

### 5.2 Several legs with berth windows

A voyage with intermediate ports has a berth window [eᵢ, lᵢ] at the end of each leg, and port time after it. Choose leg
times tᵢ (speed = dᵢ/tᵢ) and waits wᵢ ≥ 0 so that each arrival falls inside its window. The fuel term
Σ p F_d dᵢⁿ tᵢ^(1−n) / (24 v_dⁿ) is convex in tᵢ, and the window constraints are linear, so `optimise_speeds` solves a
smooth convex programme (SLSQP). Arriving early and waiting is allowed but costs anchorage time.

The optimiser would like to sail at the Ronen speed. The windows prevent it:

- the first berth must be taken by 12 h;
- the last arrival is pushed to the latest moment the window allows (42 h).

Between those bounds it sails as slowly as possible. If the windows cannot all be met at maximum speed, the result is
INFEASIBLE with the arithmetic that proves it.

```python
legs = [{"nm": 130}, {"nm": 167}, {"nm": 40}]
res = optimise_speeds(F["PW-GEN"], legs, 600, 6000, windows=[(10, 12), None, (36, 42)], stays_h=[6, 4, 0])
print(res["status"], "| speeds", [round(s, 2) for s in res["speeds_kn"]], "| berthing", [round(a, 2) for a in res["berth_h"]], "| waits", [round(w, 2) for w in res["wait_h"]])
print(f"fuel {res['fuel_t']:.2f} t, cost {res['cost']:,.0f}; violations {res['violations']}; proof: {res['proof']}")
check = voyage_cost(F["PW-GEN"], legs, res["speeds_kn"], 600, 6000)["cost"] + 6000 * (6 + 4) / 24
print(f"independent check: sailing cost at those speeds + port-stay time cost = {check:,.0f}")
print("unconstrained Ronen speed for PW-GEN:", round(ronen_speed(F["PW-GEN"], 337, 600, 6000)["unconstrained_kn"], 2), "kn; minimum speed", F["PW-GEN"].min_speed_kn, "kn")
bad = optimise_speeds(F["PW-GEN"], legs, 600, 6000, windows=[(0, 8), None, None])
print(bad["status"], "—", bad["proof"])
```

*Verified output (executed at build, 0.25s):*

```text
OPTIMAL | speeds [10.83, 10.35, 10.35] | berthing [12.0, 34.14, 42.0] | waits [0.0, 0.0, 0.0]
fuel 9.94 t, cost 16,463; violations []; proof: convex objective with linear constraints: the SLSQP KKT point is the global optimum
independent check: sailing cost at those speeds + port-stay time cost = 16,463
unconstrained Ronen speed for PW-GEN: 9.22 kn; minimum speed 8 kn
INFEASIBLE — even at 14 kn the vessel berths at leg 0 end at 9.3 h > latest 8 h
```

`co_optimise` chooses the route and the speed together. A longer route can win when it avoids fees, or when its extra
distance costs less than the speed a shorter route would force under a deadline.

```python
cands = net.alternatives("MBA", "DAR", k=3, vessel=box)
co = co_optimise(box, cands, 600, 18000, deadline_h=12)
for row in co["candidates"]:
    print({k: (round(float(v), 2) if isinstance(v, float) else v) for k, v in row.items()})
print(co["status"], "→", " → ".join(co["best"]["path"]), f"at {co['best']['speed_kn']:.2f} kn")
```

*Verified output (executed at build, 0.00s):*

```text
{'path': ['MBA', 'W3', 'W4', 'DAR'], 'status': 'OK', 'distance_nm': 178.51, 'speed_kn': 14.88, 'hours': 12.0, 'fuel_t': 15.52, 'cost': 18313.44}
{'path': ['MBA', 'W1', 'W3', 'W4', 'DAR'], 'status': 'OK', 'distance_nm': 234.3, 'speed_kn': 19.52, 'hours': 12.0, 'fuel_t': 35.1, 'cost': 30058.62}
{'path': ['MBA', 'W1', 'W2', 'LAMU', 'W5', 'W3', 'W4', 'DAR'], 'status': 'INFEASIBLE'}
OPTIMAL among candidates → MBA → W3 → W4 → DAR at 14.88 kn
```

### 5.3 Weather routing

Weather affects a ship in two ways:

- **Waves** add resistance. The SDK uses w = 1 + k·Hs², with k = 0.02 as an assumption to calibrate against noon
  reports. At constant engine power, speed through the water falls to v·w^(−1/3).
- **Currents** add to or subtract from speed over the ground.

A lane is **blocked** while the forecast Hs exceeds the vessel's wave limit.

`weather_route` runs a **time-dependent Dijkstra**. Each lane's traversal is integrated through the forecast's time
slices, so a departure later in the day meets later weather. Integrating through slices preserves the FIFO property
(leaving later never arrives earlier), which keeps Dijkstra exact. Blocked lanes break FIFO, because waiting can help.
When blocking occurred on a small network, the result is confirmed by evaluating every simple path.

```python
from quflow_marine.routing import WeatherField, weather_route, ensemble_evaluate, added_resistance
print("added resistance w(Hs):", {hs: round(added_resistance(hs), 3) for hs in (0, 1, 2, 3, 4)})
wf = WeatherField(source="synthetic forecast", issued_at="2026-06-10T00:00")
wf.set("MBA", "W1", [(0, 48, 1.0, 0.0)])
wf.set("W1", "W2", [(0, 4, 2.0, 0.0), (4, 30, 7.0, 0.0)])       # a storm over W1–W2 from 04:00 to 30:00, Hs 7 m > PW-GEN's 6 m limit
gen = F["PW-GEN"]
calm = net.route("MBA", "LAMU", gen, 12)
print(f"calm-water shortest: {' → '.join(calm['path'])}, {calm['hours']:.1f} h")
for dep in (0, 30):
    w = weather_route(net, "MBA", "LAMU", gen, dep, 12, wf)
    print(f"depart {dep:>2} h: {' → '.join(w['path']):<26} arrives {w['arrival_h']:6.2f} h | blocked lanes seen: {w['blocked_lanes_seen']} | {w['proof']}")
heavy = WeatherField()
heavy.set("MBA", "W1", [(0, 48, 4.0, -1.5)])
heavy.set("W1", "W2", [(0, 48, 5.0, -2.0)])
h = weather_route(net, "MBA", "LAMU", gen, 0, 12, heavy)
print(f"rough but passable (Hs 4–5 m, head current): {' → '.join(h['path'])} arrives {h['arrival_h']:.2f} h, weather delay {h['weather_delay_h']:.2f} h")
```

*Verified output (executed at build, 0.00s):*

```text
added resistance w(Hs): {0: 1.0, 1: 1.02, 2: 1.08, 3: 1.18, 4: 1.32}
calm-water shortest: MBA → W1 → W2 → LAMU, 11.2 h
depart  0 h: MBA → W3 → W5 → LAMU       arrives  17.03 h | blocked lanes seen: True | time-dependent Dijkstra (FIFO holds by slice integration); blocked lanes seen, confirmed exhaustively
depart 30 h: MBA → W1 → W2 → LAMU       arrives  41.20 h | blocked lanes seen: False | time-dependent Dijkstra (FIFO holds by slice integration)
rough but passable (Hs 4–5 m, head current): MBA → W1 → W2 → LAMU arrives 13.72 h, weather delay 2.54 h
```

What the three runs show:

- **Leaving at 00:00:** the ship would be on W1–W2 when the storm arrives. The weather route takes the longer offshore
  lanes instead and arrives at about 17 h. Waiting in Mombasa until the storm passes would arrive at about 41 h, as the
  second run shows.
- **Leaving at 30:00:** the storm is over and the inshore route is used again.
- **Rough but passable seas:** the ship keeps the short route and accepts the weather delay, because the detour costs
  more than the slowdown.

The best route depends on the departure time. That is why the forecast's issue time is part of the result.

**Forecast uncertainty.** A deterministic forecast is a single guess. `ensemble_evaluate` scores candidate routes over
an ensemble of forecast members and reports:

- the mean voyage time;
- CVaR₉₀, the mean of the worst 10 % of outcomes;
- the probability that a lane is blocked.

A risk-averse planner prefers the route with the better tail even when its mean is slightly worse. The master decides.

```python
import numpy as np
rng = np.random.default_rng(7)
members = []
for _ in range(30):
    m = WeatherField()
    m.set("MBA", "W1", [(0, 48, float(rng.gamma(4, 0.6)), 0.0)])
    m.set("W1", "W2", [(0, 48, float(rng.gamma(4, 0.7)), 0.0)])
    m.set("W3", "W5", [(0, 48, float(rng.gamma(4, 0.45)), 0.0)])
    members.append(m)
ens = ensemble_evaluate(net, [["MBA", "W1", "W2", "LAMU"], ["MBA", "W3", "W5", "LAMU"]], gen, 0, 12, members)
for r in ens["routes"]:
    print({k: (round(v, 2) if isinstance(v, float) else v) for k, v in r.items()})
print("risk-neutral choice:", ens["risk_neutral"], "| risk-averse choice:", ens["risk_averse"])
```

*Verified output (executed at build, 0.00s):*

```text
{'path': ['MBA', 'W1', 'W2', 'LAMU'], 'p_exceed_limit': 0.0, 'mean_h': 11.44, 'cvar_h': 11.71, 'mean_fuel_t': 5.25}
{'path': ['MBA', 'W3', 'W5', 'LAMU'], 'p_exceed_limit': 0.0, 'mean_h': 17.3, 'cvar_h': 18.06, 'mean_fuel_t': 7.94}
risk-neutral choice: ['MBA', 'W1', 'W2', 'LAMU'] | risk-averse choice: ['MBA', 'W1', 'W2', 'LAMU']
```

In this ensemble the inshore route is better on both the mean and the tail, so the two choices coincide. The labs build
ensembles in which they differ.

### 5.4 Emissions: the cost–CO₂ front

CO₂ is fuel times the carbon factor, so the emissions decision is a speed and route decision. `voyage_options` builds a
grid of route × speed options. From it:

- `voyage_front` extracts the Pareto-efficient options;
- `min_cost_with_cap` finds the cheapest option under a CO₂ cap;
- `epsilon_sweep` traces the trade-off over several caps.

Two policy rules apply:

- **Weights are a policy choice.** `weighted_choice` refuses to run without a named approver and a basis.
- An impossible cap returns `None`. It never returns a "closest" option that breaks the cap.

```python
from quflow_marine.routing import voyage_options, voyage_front, min_cost_with_cap, epsilon_sweep, weighted_choice, attained_intensity
opts = voyage_options(box, [net.route("MBA", "DAR", box)], 600, 18000)
front = voyage_front(opts)
print(f"{len(opts)} options, {len(front)} on the cost–CO2 front")
cheapest = min(opts, key=lambda o: o["cost"])
print(f"cheapest: {cheapest['speed_kn']} kn, cost {cheapest['cost']:,.0f}, CO2 {cheapest['co2_t']:.1f} t")
for row in epsilon_sweep(opts, [cheapest["co2_t"] * f for f in (1.0, 0.85, 0.7, 0.5)]):
    c = row.get("choice")
    print(f"  cap {row['cap_t']:6.1f} t → " + (f"{c['speed_kn']} kn, cost {c['cost']:,.0f} (+{c['cost'] - cheapest['cost']:,.0f}), CO2 {c['co2_t']:.1f} t" if c else "no option meets the cap"))
wc = weighted_choice(opts, {"cost": 0.5, "co2_t": 0.5}, approved_by="fleet sustainability committee", basis="2026 decarbonisation policy")
print("weighted (approved) choice:", wc["choice"]["speed_kn"], "kn")
print(f"attained intensity at the cheapest speed: {attained_intensity(cheapest['co2_t'], box.dwt_t, cheapest['distance_nm']):.2f} g CO2 / (t·nm)")
```

*Verified output (executed at build, 0.00s):*

```text
12 options, 12 on the cost–CO2 front
cheapest: 11.82 kn, cost 17,207, CO2 30.9 t
  cap   30.9 t → 11.82 kn, cost 17,207 (+0), CO2 30.9 t
  cap   26.2 t → 10.0 kn, cost 17,597 (+390), CO2 22.1 t
  cap   21.6 t → no option meets the cap
  cap   15.4 t → no option meets the cap
weighted (approved) choice: 10.0 kn
attained intensity at the cheapest speed: 4.12 g CO2 / (t·nm)
```

## Chapter 6 — Channel slots and re-routing

### 6.1 Channel and lock slots

A narrow channel or a lock passes a limited number of vessels per slot. Some pairs, for example two deep-draught ships
or a tanker and a passenger ship, may not share a slot. The assignment model is:

- **variables:** x_{v,s} ∈ {0,1}, defined only for slots at or after the vessel's ETA;
- **constraints:** Σ_s x_{v,s} = 1 for each vessel; Σ_v x_{v,s} ≤ capacity_s for each slot; x_{a,s} + x_{b,s} ≤ 1 for
  each conflicting pair;
- **objective:** minimise Σ w_v · (slot time − ETA_v).

The first-come-first-served baseline takes vessels in ETA order and gives each the earliest slot with room. The exact
model is never worse, and it is often better when a conflict forces a choice.

```python
from quflow_marine.routing import assign_slots, fcfs_slots, slot_model, reoptimise_route
eta = {"PW-BOX1": 0.0, "PW-BULK": 0.2, "PW-BOX2": 0.4, "PW-GEN": 0.5, "PW-REEF": 0.9}
slots = {"S0": 0.0, "S1": 1.0, "S2": 2.0, "S3": 3.0}
cap = {"S0": 2, "S1": 2, "S2": 2, "S3": 2}
conf = [("PW-BOX1", "PW-BULK"), ("PW-BULK", "PW-BOX2"), ("PW-BOX1", "PW-BOX2")]     # deep-draught ships one per slot
w = {"PW-REEF": 3.0, "PW-BOX1": 2.0, "PW-BOX2": 2.0, "PW-BULK": 1.0, "PW-GEN": 1.0}
ex = assign_slots(eta, slots, cap, w, conflicts=conf)
fc = fcfs_slots(eta, slots, cap, conflicts=conf, weight=w)
print("exact:", ex["status"], ex["assignment"], f"weighted delay {ex['total_weighted_delay_h']:.2f} h")
print("FCFS: ", fc["assignment"], f"weighted delay {fc['total_weighted_delay_h']:.2f} h")
print("authority:", ex["authority"])
```

*Verified output (executed at build, 0.01s):*

```text
exact: OPTIMAL {'PW-BOX1': 'S0', 'PW-BULK': 'S2', 'PW-BOX2': 'S1', 'PW-GEN': 'S2', 'PW-REEF': 'S1'} weighted delay 4.80 h
FCFS:  {'PW-BOX1': 'S0', 'PW-BULK': 'S1', 'PW-BOX2': 'S2', 'PW-GEN': 'S1', 'PW-REEF': 'S2'} weighted delay 7.80 h
authority: proposed order only; the VTS / harbour master allocates passage slots
```

### 6.2 Re-routing when conditions change

A voyage plan is re-checked whenever a lane closes or a zone becomes active. `reoptimise_route` takes the original path
and the vessel's current node, then:

- checks whether the rest of the plan is still usable;
- if not, finds the shortest permitted continuation;
- reports the extra distance.

```python
plan = net.route("MBA", "LAMU", F["PW-BULK"])["path"]
print("original:", " → ".join(plan))
net.close("W1", "W2")
rr = reoptimise_route(net, plan, "W1", "LAMU", F["PW-BULK"])
print({k: v for k, v in rr.items() if k != "excluded_lanes"})
net.reopen("W1", "W2")
```

*Verified output (executed at build, 0.01s):*

```text
original: MBA → W1 → W2 → LAMU
{'decision': 'CHANGE (original remainder no longer usable)', 'original_remainder': ['W1', 'W2', 'LAMU'], 'original_nm': None, 'revised': ['W1', 'W3', 'W5', 'LAMU'], 'revised_nm': 221.70705834436365, 'saving_nm': None, 'original_still_usable': False}
```

**Labs:** use cases 4–6 derive the Ronen speed by hand and check it against a fine grid. They build the cost–CO₂ front
from first principles, verify the multi-stop order by brute force, and show when the exact slot model beats FCFS.


---

# Part 3 — Port operations and terminal optimisation (§3.2)

## Chapter 7 — Berth allocation and just-in-time arrival

### 7.1 The discrete berth allocation problem

A port has berths, and each berth suits some vessels. A berth suits a vessel when the vessel's length fits, its draught
plus under-keel clearance fits the depth, and its cargo type matches. Handling time depends on the berth through its
cranes and equipment.

Vessels arrive at their ETAs. The berth allocation problem (BAP) assigns each vessel a berth and a start time so that no
two vessels occupy the same berth at the same time. Its objective is to minimise the weighted time in port,
Σ w_v (end_v − ETA_v).

The MILP:

- **variables:** x_{v,b} ∈ {0,1} (vessel v at berth b); start s_v ≥ ETA_v; ordering binaries y_{u,v,b} for each pair
  that could share berth b;
- **assignment:** Σ_b x_{v,b} = 1, over compatible berths only;
- **no overlap, big-M form:** s_v ≥ s_u + h_{u,b} − M(3 − x_{u,b} − x_{v,b} − y_{u,v,b}), together with the mirrored row
  for 1 − y;
- **objective:** min Σ w_v (s_v + Σ_b h_{v,b} x_{v,b} − ETA_v).

M is computed from the data (the latest possible end), never a guessed 10⁶. An oversized M weakens the LP relaxation
and invites numerical trouble.

The baseline is **first come, first served** (FCFS). Vessels are taken in ETA order, and each goes to the compatible
berth where it can start and finish earliest.

```python
from quflow_marine import demo
from quflow_marine.port import allocate_berths, fcfs, check_berth_plan, metrics, jit_arrival, time_indexed_model, continuous_quay_plan
pc = demo.port_calls(0)
print("ETA (h):", pc["eta"])
print("handling (h) on each compatible berth:", pc["handling"])
ex = allocate_berths(pc["vessels"], pc["berths"], pc["eta"], pc["handling"])
fc = fcfs(pc["vessels"], pc["berths"], pc["eta"], pc["handling"])
for name, r in (("exact MILP", ex), ("FCFS", fc)):
    print(f"\n{name}: {r['status']}, weighted port time {r['objective']:.1f} h, total wait {r['metrics']['total_wait_h']:.1f} h, independent check {r['check'] or 'passed'}")
    for v, p in sorted(r["plan"].items(), key=lambda kv: kv[1]["start"]):
        print(f"   {v:<8} {p['berth']}  {p['start']:5.1f} → {p['end']:5.1f} h  (wait {p['wait']:.1f} h)")
print("\n" + ex["authority"])
```

*Verified output (executed at build, 0.07s):*

```text
ETA (h): {'PW-BOX1': 7.6, 'PW-BOX2': 3.2, 'PW-BULK': 0.5, 'PW-GEN': 0.2, 'PW-REEF': 9.8}
handling (h) on each compatible berth: {'PW-BOX1': {'MB1': 20.0}, 'PW-BOX2': {'MB1': 14.0, 'MB2': 19.6}, 'PW-BULK': {'MB3': 36.0}, 'PW-GEN': {'MB2': 14.0, 'MB3': 12.0, 'MB4': 11.0}, 'PW-REEF': {'MB4': 8.8}}

exact MILP: OPTIMAL, weighted port time 96.8 h, total wait 1.4 h, independent check passed
   PW-GEN   MB4    0.2 →  11.2 h  (wait 0.0 h)
   PW-BULK  MB3    0.5 →  36.5 h  (wait 0.0 h)
   PW-BOX2  MB2    3.2 →  22.8 h  (wait 0.0 h)
   PW-BOX1  MB1    7.6 →  27.6 h  (wait 0.0 h)
   PW-REEF  MB4   11.2 →  20.0 h  (wait 1.4 h)

FCFS: FEASIBLE, weighted port time 100.8 h, total wait 11.0 h, independent check passed
   PW-GEN   MB4    0.2 →  11.2 h  (wait 0.0 h)
   PW-BULK  MB3    0.5 →  36.5 h  (wait 0.0 h)
   PW-BOX2  MB1    3.2 →  17.2 h  (wait 0.0 h)
   PW-REEF  MB4   11.2 →  20.0 h  (wait 1.4 h)
   PW-BOX1  MB1   17.2 →  37.2 h  (wait 9.6 h)

berth plan is a recommendation; the harbour master and terminal operator allocate berths
```

FCFS gives PW-BOX2 the large container berth MB1, because MB1 handles it fastest (14 h against 19.6 h at MB2). PW-BOX1
then arrives and can use only MB1, so it waits 9.6 h. The exact plan sees the whole picture. It sends PW-BOX2 to the
slower MB2 and keeps MB1 free for the ship that has no alternative. One slower vessel saves far more waiting than it
costs.

`check_berth_plan` is an **independent checker**. It re-verifies compatibility, start ≥ ETA, durations and the absence
of overlaps directly from the data, without trusting the solver. Edited plans are re-checked in the same way.

```python
import copy
edited = copy.deepcopy(ex["plan"])
edited["PW-REEF"]["start"] = edited["PW-GEN"]["start"] + 2      # a planner squeezes the reefer in early
edited["PW-REEF"]["end"] = edited["PW-REEF"]["start"] + pc["handling"]["PW-REEF"]["MB4"]
for err in check_berth_plan(edited, pc["vessels"], pc["berths"], pc["eta"], pc["handling"]):
    print("REJECTED:", err)
```

*Verified output (executed at build, 0.00s):*

```text
REJECTED: PW-REEF: berths before arrival
REJECTED: berth MB4: PW-GEN and PW-REEF overlap
```

**Across seeds.** One instance proves nothing, so the comparison is repeated over ten seeded arrival patterns:

```python
rows = []
for seed in range(10):
    p = demo.port_calls(seed)
    e = allocate_berths(p["vessels"], p["berths"], p["eta"], p["handling"])
    f = fcfs(p["vessels"], p["berths"], p["eta"], p["handling"])
    rows.append((seed, e["objective"], f["objective"]))
for s, e, f in rows:
    print(f"seed {s}: exact {e:6.1f} h | FCFS {f:6.1f} h | saving {f - e:5.1f} h ({(f - e) / f:5.1%})")
tol = 1e-6                                     # HiGHS's MIP feasibility tolerance; "−0.0 h" above is rounding noise
print(f"exact never worse (within {tol}): {all(e <= f + tol for _, e, f in rows)}; FCFS already optimal in {sum(abs(e - f) < tol for _, e, f in rows)} of 10")
```

*Verified output (executed at build, 0.75s):*

```text
seed 0: exact   96.8 h | FCFS  100.8 h | saving   4.0 h ( 4.0%)
seed 1: exact   96.5 h | FCFS   96.5 h | saving   0.0 h ( 0.0%)
seed 2: exact   99.7 h | FCFS  100.3 h | saving   0.6 h ( 0.6%)
seed 3: exact   98.3 h | FCFS  105.8 h | saving   7.5 h ( 7.1%)
seed 4: exact   97.7 h | FCFS  103.3 h | saving   5.6 h ( 5.4%)
seed 5: exact  101.4 h | FCFS  105.6 h | saving   4.2 h ( 4.0%)
seed 6: exact   99.1 h | FCFS  105.1 h | saving   6.0 h ( 5.7%)
seed 7: exact  101.8 h | FCFS  105.5 h | saving   3.7 h ( 3.5%)
seed 8: exact  104.9 h | FCFS  105.5 h | saving   0.6 h ( 0.6%)
seed 9: exact   99.8 h | FCFS   99.8 h | saving  -0.0 h (-0.0%)
exact never worse (within 1e-06): True; FCFS already optimal in 2 of 10
```

Optimisation does not help every day. When arrivals are well spread out, FCFS is already optimal, and an honest tool
says so.

### 7.2 The time-indexed model (the QUBO candidate)

The big-M model has continuous start times, so it has no QUBO form. The **time-indexed** formulation discretises time
into periods. Its variables are z_{v,b,t} = 1 if vessel v starts at berth b in period t, and its "no overlap" constraint
becomes a capacity row for every berth and period.

The model is pure binary, so it converts to a QUBO. It also grows with the horizon, which is the reason berth allocation
is rated a *candidate*, not a recommendation, for quantum hardware (Chapter 17).

```python
from quflow_marine.core.formulation import milp_to_qubo, qubo_size_report
small = [v for v in pc["vessels"] if v.id in ("PW-GEN", "PW-REEF", "PW-BOX2")]
eta_i = {v.id: int(round(pc["eta"][v.id] / 4)) for v in small}
hand_i = {v.id: {b: max(1, int(round(h / 4))) for b, h in pc["handling"][v.id].items()} for v in small}
for horizon in (6, 8, 10):
    tm = time_indexed_model(small, pc["berths"], eta_i, hand_i, horizon)
    sol = tm.solve()
    print(f"horizon {horizon} periods of 4 h: {len(tm.vars)} binaries, {len(tm.rows)} rows, objective {sol.objective_value} | QUBO {qubo_size_report(milp_to_qubo(tm))}")
```

*Verified output (executed at build, 0.05s):*

```text
horizon 6 periods of 4 h: 17 binaries, 20 rows, objective 9.0 | QUBO {'binaries': 34, 'decision': 17, 'slack': 17, 'quadratic_terms': 122, 'density': 0.21746880570409982, 'clique_embedding_estimate_qubits': 340}
horizon 8 periods of 4 h: 29 binaries, 28 rows, objective 9.0 | QUBO {'binaries': 54, 'decision': 29, 'slack': 25, 'quadratic_terms': 290, 'density': 0.2026554856743536, 'clique_embedding_estimate_qubits': 810}
horizon 10 periods of 4 h: 41 binaries, 36 rows, objective 9.0 | QUBO {'binaries': 74, 'decision': 41, 'slack': 33, 'quadratic_terms': 518, 'density': 0.1917808219178082, 'clique_embedding_estimate_qubits': 1480}
```

### 7.3 Just-in-time arrival

A vessel that races to anchor and wait burns fuel twice: once at the higher speed, and again while idling at anchor. If
the port tells the ship its berth time, the ship can slow down and arrive just in time.

`jit_arrival(vessel, distance, now, berth_time)` compares two options:

- **Service speed:** sail at service speed, then anchor until the berth is free.
- **JIT:** sail at max(min speed, distance / time available), then anchor for any remainder.

It reports the fuel and CO₂ saved, and states the authority: the arrival time is agreed between the operator and the
port, and the speed order remains the master's.

```python
from quflow_marine.routing import optimise_speeds
F = {v.id: v for v in demo.fleet()}
reef = F["PW-REEF"]
for dist, berth_h in ((120, 9), (120, 14), (120, 24), (200, 10)):
    j = jit_arrival(reef, dist, 0, berth_h)
    if j["status"] == "OK":
        print(f"{dist} nm, berth at {berth_h:>2} h: service {j['service']['speed_kn']} kn ({j['service']['fuel_t']:.2f} t, anchor {j['service']['anchorage_h']:.1f} h) → JIT {j['jit']['speed_kn']:.2f} kn ({j['jit']['fuel_t']:.2f} t, anchor {j['jit']['anchorage_h']:.1f} h): saves {j['fuel_saved_t']:.2f} t fuel, {j['co2_saved_t']:.1f} t CO2")
    else:
        print(f"{dist} nm, berth at {berth_h:>2} h: {j['status']} — would need {j['required_kn']:.1f} kn")
print(j.get("authority") or jit_arrival(reef, 120, 0, 14)["authority"])
```

*Verified output (executed at build, 0.00s):*

```text
120 nm, berth at  9 h: service 16 kn (7.00 t, anchor 1.5 h) → JIT 13.33 kn (4.77 t, anchor 0.0 h): saves 2.23 t fuel, 7.0 t CO2
120 nm, berth at 14 h: service 16 kn (7.42 t, anchor 6.5 h) → JIT 10.00 kn (2.85 t, anchor 2.0 h): saves 4.56 t fuel, 14.4 t CO2
120 nm, berth at 24 h: service 16 kn (8.25 t, anchor 16.5 h) → JIT 10.00 kn (3.69 t, anchor 12.0 h): saves 4.56 t fuel, 14.4 t CO2
200 nm, berth at 10 h: LATE_AT_SERVICE_SPEED — would need 20.0 kn
a recommended arrival time for the operator to agree with the port; speed orders remain the master's
```

Three observations:

- **A tight slot** (120 nm in 9 h) leaves little room to slow down. The JIT speed is 13.3 kn, and the saving is about
  half of what a later slot allows.
- **A later slot** (14 h or 24 h) lets the JIT speed fall to the reefer's 10 kn minimum. Beyond that point the saving
  stops growing: it is 4.56 t in both cases, and the extra time is spent at anchor in either option.
- **An unreachable slot** (200 nm in 10 h) is reported as LATE, with the speed it would need. The SDK never reports a
  fake saving.

### 7.4 The continuous quay

Real container quays are not cut into fixed berths. A vessel can moor anywhere along the quay, subject to:

- the depth at its position;
- its length plus a safety gap;
- the cranes, which serve the vessels within reach.

For this problem the SDK reuses the logistics SDK's integrated berth-and-crane planner. It is a greedy method and makes
no optimality claim, so the status is FEASIBLE.

```python
q = continuous_quay_plan([{"id": "PW-BOX1", "loa_m": 230, "draught_m": 11.5, "eta_min": 0, "moves": 1400},
                          {"id": "PW-BOX2", "loa_m": 190, "draught_m": 10.2, "eta_min": 120, "moves": 900},
                          {"id": "PW-GEN", "loa_m": 120, "draught_m": 7.5, "eta_min": 60, "moves": 300}], 600, 14.0, 6)
print(q["status"], "|", q["solver"])
for v, p in q["plan"].items():
    print("  ", v, {k: p[k] for k in list(p)[:6]})
print("metrics:", q["metrics"])
```

*Verified output (executed at build, 0.03s):*

```text
FEASIBLE | quflow_maritime.plan_berths (integrated greedy, no optimality proof)
   PW-BOX1 {'pos_m': 0.0, 'loa_m': 230, 'cranes': 4, 'start': 0, 'end': 840, 'wait_min': 0}
   PW-GEN {'pos_m': 245.0, 'loa_m': 120, 'cranes': 2, 'start': 60, 'end': 420, 'wait_min': 0}
   PW-BOX2 {'pos_m': 0.0, 'loa_m': 190, 'cranes': 4, 'start': 840, 'end': 1380, 'wait_min': 720}
metrics: {'total_wait_min': 720, 'weighted_wait_min': 720.0, 'max_wait_min': 720, 'total_port_stay_min': 2460, 'makespan': 1380}
```

The quay has room for PW-BOX2 alongside the other two ships, but the cranes are the constraint:

- PW-BOX1 and PW-GEN hold all six cranes at first.
- The greedy rule waits until four cranes are free, at 840 min, when PW-BOX1 finishes.
- It does not start PW-BOX2 at 420 min with the two cranes that PW-GEN releases.

Whether that is better depends on the objective. That is why the reused planner reports FEASIBLE and makes no
optimality claim, and why the exact crane model in Chapter 8 exists.

## Chapter 8 — Cranes, yard and port resources

### 8.1 Quay-crane allocation

Each vessel needs moves_v container moves. A crane makes `rate` moves per period, and at most C_v cranes can work a
vessel at once, because of crane spacing and hatch layout. The quay has K_t cranes in each period.

The MILP chooses q_{v,t} ∈ {0, …, C_v} cranes per vessel and period:

- Σ_v q_{v,t} ≤ K_t;
- Σ_t rate·q_{v,t} ≥ moves_v;
- a completion indicator f_{v,t} switches on once the work is done.

The objective is the weighted completion period, with a small ε tie-break that prefers using fewer crane-periods.

The baseline splits cranes in proportion to the remaining work in each period.

```python
from quflow_marine.port import allocate_cranes, proportional_cranes, crane_ids, integrated_schedule, turnaround, Activity
moves = {"PW-BOX1": 900, "PW-BOX2": 500, "PW-GEN": 200}
start = {"PW-BOX1": 0, "PW-BOX2": 1, "PW-GEN": 0}
maxc = {"PW-BOX1": 4, "PW-BOX2": 3, "PW-GEN": 2}
pool = [6] * 12
ex = allocate_cranes(moves, start, maxc, pool, 25.0)
pr = proportional_cranes(moves, start, maxc, pool, 25.0)
print("exact:", ex["status"], "completion periods", ex["completion_period"], "weighted", ex["weighted_completion"], "| check:", ex["check"] or "passed")
print("proportional:", pr["status"], "completion periods", pr["completion_period"], "weighted", pr["weighted_completion"])
for v, q in ex["cranes"].items():
    print(f"   {v:<8} cranes per period {q}")
ids = crane_ids(ex["cranes"], ["PW-GEN", "PW-BOX1", "PW-BOX2"])
print("crane numbers along the quay, periods 0–2:", ids[:3])
```

*Verified output (executed at build, 0.12s):*

```text
exact: OPTIMAL completion periods {'PW-BOX1': 11, 'PW-BOX2': 7, 'PW-GEN': 3} weighted 21.0 | check: passed
proportional: FEASIBLE completion periods {'PW-BOX1': 10, 'PW-BOX2': 10, 'PW-GEN': 10} weighted 30
   PW-BOX1  cranes per period [4, 1, 2, 1, 3, 3, 3, 3, 4, 4, 4, 4]
   PW-BOX2  cranes per period [0, 3, 2, 3, 3, 3, 3, 3, 0, 0, 0, 0]
   PW-GEN   cranes per period [2, 2, 2, 2, 0, 0, 0, 0, 0, 0, 0, 0]
crane numbers along the quay, periods 0–2: [{'PW-GEN': [0, 1], 'PW-BOX1': [2, 3, 4, 5], 'PW-BOX2': []}, {'PW-GEN': [0, 1], 'PW-BOX1': [2], 'PW-BOX2': [3, 4, 5]}, {'PW-GEN': [0, 1], 'PW-BOX1': [2, 3], 'PW-BOX2': [4, 5]}]
```

The exact plan finishes the small vessel first (period 3), then PW-BOX2 (period 7), and PW-BOX1 last (period 11). The
sum of completion periods is 21, against 30 under proportional sharing. Proportional sharing finishes PW-BOX1 one period
*sooner*. The objective decides which vessel is favoured, so it must be agreed with the terminal operator.

The exact plan finishes the small vessel first, then concentrates cranes. This is the same insight as
shortest-processing-time scheduling. Proportional sharing keeps every vessel busy and delays every completion.

`crane_ids` turns crane counts into crane **numbers** that respect the quay order. Cranes run on shared rails and cannot
pass each other, so each vessel must receive a contiguous block.

### 8.2 The binding resource

Cranes are useless without trucks to feed them and gangs to work them. `integrated_schedule` finds the **effective**
crane count:

  min(cranes, ⌊trucks / trucks per crane⌋, gangs)

It names the binding resource and schedules with it. Adding cranes when trucks are the limit buys nothing.

```python
for cr, tr, gangs in ((6, 18, 6), (6, 8, 6), (6, 18, 3), (8, 18, 6)):
    r = integrated_schedule(moves, start, maxc, 12, cr, tr, 3, gangs, 25.0)
    print(f"cranes {cr}, trucks {tr}, gangs {gangs} → effective {r['effective_cranes']}, binding {r['binding']}, status {r['status']}, "
          f"completion {r.get('completion_period')}")
```

*Verified output (executed at build, 0.20s):*

```text
cranes 6, trucks 18, gangs 6 → effective 6, binding ['labour gangs', 'quay cranes', 'trucks'], status OPTIMAL, completion {'PW-BOX1': 11, 'PW-BOX2': 7, 'PW-GEN': 3}
cranes 6, trucks 8, gangs 6 → effective 2, binding ['trucks'], status INFEASIBLE, completion None
cranes 6, trucks 18, gangs 3 → effective 3, binding ['labour gangs'], status INFEASIBLE, completion None
cranes 8, trucks 18, gangs 6 → effective 6, binding ['labour gangs', 'trucks'], status OPTIMAL, completion {'PW-BOX1': 11, 'PW-BOX2': 7, 'PW-GEN': 3}
```

### 8.3 Turnaround and its critical path

A port call has components: waiting, pilotage, berthing, handling and departure. `turnaround` totals them for each
vessel and for the fleet, and names the bottleneck component. Given activities with dependencies, it also runs the
critical path method (CPM).

```python
calls = {"PW-BOX1": {"wait": 2.0, "pilotage": 1.5, "berthing": 1.0, "handling": 20.0, "departure": 1.0},
         "PW-BOX2": {"wait": 9.6, "pilotage": 1.5, "berthing": 1.0, "handling": 14.0, "departure": 1.0},
         "PW-GEN": {"wait": 0.0, "pilotage": 1.0, "berthing": 0.5, "handling": 11.0, "departure": 0.5}}
acts = [Activity("pilot", 1.5), Activity("berth", 1.0, ["pilot"]), Activity("lash_off", 2.0, ["berth"]), Activity("discharge", 9.0, ["lash_off"]),
        Activity("load", 8.0, ["discharge"]), Activity("bunker", 6.0, ["berth"]), Activity("stores", 3.0, ["berth"]), Activity("unberth", 1.0, ["load", "bunker", "stores"])]
t = turnaround(calls, acts)
print("per vessel:", t["vessels"])
print("fleet hours:", t["fleet_hours"], "| bottleneck:", t["bottleneck"])
cp = t["critical_path"]
print("critical path:", cp.get("critical_path") or cp.get("critical"), "| duration", cp.get("duration") or cp.get("makespan"))
```

*Verified output (executed at build, 0.00s):*

```text
per vessel: {'PW-BOX1': {'total_h': 25.5, 'largest': 'handling', 'share': 0.7843137254901961}, 'PW-BOX2': {'total_h': 27.1, 'largest': 'handling', 'share': 0.5166051660516605}, 'PW-GEN': {'total_h': 13.0, 'largest': 'handling', 'share': 0.8461538461538461}}
fleet hours: {'wait': 11.6, 'pilotage': 4.0, 'berthing': 2.5, 'handling': 45.0, 'departure': 2.5} | bottleneck: handling
critical path: ['pilot', 'berth', 'lash_off', 'discharge', 'load', 'unberth'] | duration 22.5
```

Bunkering and stores run in parallel with the cargo work, and they have float. Cutting bunkering time does not shorten
the call. Only work on the critical path does.

### 8.4 The yard: stacking without rehandles

Import containers wait in stacks until their trucks arrive. A container buried under one that leaves **later** must be
dug out: a rehandle or reshuffle. That is unproductive crane work.

`blocking_count` counts, for every container, whether some container above it leaves later. Three stacking methods are
available:

- `stack_greedy` places each arrival on a stack whose top leaves no earlier, or else on an empty stack, or else on the
  stack where the damage is least.
- `stack_sequential` is a simpler baseline.
- `stack_exact` is a MILP over positions that minimises the blocked containers. It respects tier heights, reefer plugs,
  dangerous-goods segregation and, optionally, weight classes.

```python
from quflow_marine.port import Box, Stack, blocking_count, stack_greedy, stack_sequential, stack_exact, assign_equipment, congestion_outlook, evaluate_strategies, fit_wait_model
import numpy as np
rng = np.random.default_rng(3)
arrivals = [Box(f"C{i:02d}", float(rng.integers(1, 48)), int(rng.integers(1, 4)), reefer=(i % 7 == 0)) for i in range(12)]
stacks = [Stack("S1", 4), Stack("S2", 4), Stack("S3", 4, powered=True), Stack("S4", 4)]
for name, fn in (("sequential", stack_sequential), ("greedy", stack_greedy), ("exact MILP", stack_exact)):
    r = fn(arrivals, stacks)
    print(f"{name:<11} {r['status']:<9} blocked containers {r['count']:>2} | layout {r['layout']}")
```

*Verified output (executed at build, 0.06s):*

```text
sequential  FEASIBLE  blocked containers  5 | layout {'S1': ['C01', 'C02', 'C03', 'C04'], 'S2': ['C05', 'C06', 'C08', 'C09'], 'S3': ['C00', 'C07', 'C10', 'C11'], 'S4': []}
greedy      FEASIBLE  blocked containers  2 | layout {'S1': ['C01', 'C02', 'C04', 'C09'], 'S2': ['C03', 'C05'], 'S3': ['C00', 'C07'], 'S4': ['C06', 'C08', 'C10', 'C11']}
exact MILP  OPTIMAL   blocked containers  1 | layout {'S1': ['C01', 'C02', 'C04', 'C09'], 'S2': ['C06', 'C10', 'C11'], 'S3': ['C00', 'C05', 'C07'], 'S4': ['C03', 'C08']}
```

The sequential baseline leaves five containers blocked, the greedy two, and the exact MILP one, which it proves to be
the minimum. Container C00 is a reefer and sits on the powered stack S3.

Before ZQL-47 the greedy rule failed on this very instance. It filled S3, the only powered stack, with ordinary
containers, then had nowhere to put the reefer C07 and reported "INFEASIBLE" with a "proof". Two fixes followed:

1. The greedy rule now keeps powered and dangerous-goods stacks for the containers that need them.
2. A greedy dead end is reported as NO SOLUTION FOUND unless a counting argument proves infeasibility, for example more
   reefers than powered slots. A heuristic's failure is not a proof.

### 8.5 Equipment, congestion and strategies

`assign_equipment` matches straddle carriers or reach stackers to jobs at minimum total travel, using the Hungarian
algorithm (exact, O(n³)). `congestion_outlook` gives the Erlang C picture of the anchorage. `evaluate_strategies`
simulates operating strategies with common random numbers.

```python
cost = [[4, 9, 7, 3], [8, 2, 6, 5], [3, 7, 2, 8], [6, 4, 9, 1]]
a = assign_equipment(cost, ["SC1", "SC2", "SC3", "SC4"], ["J1", "J2", "J3", "J4"])
print("equipment:", a)
for berths in (3, 4, 5):
    print(f"{berths} berths:", congestion_outlook(4, 20, berths)["interpretation"])
st = evaluate_strategies({"berths": 4, "lam": 4 / 24, "mu": 1 / 20}, {"fifth berth": {"berths": 5}, "faster cranes (−15 %)": {"mu": 1 / 17},
                                                                       "arrival appointments": {"scheduled": True}})
for k, v in st["table"].items():
    print(f"  {k:<24} mean wait {v['mean_wait_h']:6.2f} h | P90 {v['p90_wait_h']:6.2f} h | utilisation {v['utilisation']:.2f}")
print("lowest mean wait:", st["lowest_mean_wait"])
```

*Verified output (executed at build, 0.02s):*

```text
equipment: {'status': 'OPTIMAL', 'assignment': {'SC1': 'J1', 'SC2': 'J2', 'SC3': 'J3', 'SC4': 'J4'}, 'total': 9.0, 'unassigned_jobs': [], 'idle_equipment': [], 'proof': 'Hungarian algorithm (exact)'}
3 berths: unstable: the queue grows without bound
4 berths: a vessel waits with probability 0.66; mean wait 19.7 h
5 berths: a vessel waits with probability 0.33; mean wait 3.9 h
  baseline                 mean wait  20.00 h | P90  56.53 h | utilisation 0.85
  fifth berth              mean wait   3.88 h | P90  14.62 h | utilisation 0.68
  faster cranes (−15 %)    mean wait   6.28 h | P90  21.84 h | utilisation 0.73
  arrival appointments     mean wait   8.65 h | P90  29.98 h | utilisation 0.84
lowest mean wait: fifth berth
```

The fifth berth cuts the mean wait the most, from 20.0 h to about 3.9 h. Arrival appointments keep the same berths and
the same traffic but remove the randomness of arrivals, and that alone cuts the mean wait to under half. A berth is an
expensive asset; an appointment system is not. The simulation makes this trade-off visible before anyone pours
concrete.

`fit_wait_model` learns waiting time from historical occupancy and arrivals with ordinary least squares. The result is a
PREDICTION, labelled as such and accompanied by its error.

```python
hist = [{"occupancy": o, "arrivals": a, "wait_h": 1.5 + 14 * o + 0.8 * a + e} for o, a, e in
        zip(rng.uniform(0.3, 0.95, 40), rng.integers(1, 8, 40), rng.normal(0, 1.2, 40))]
fm = fit_wait_model(hist)
print({k: v for k, v in fm.items() if k != "predict"})
print("predicted wait at 85 % occupancy and 5 arrivals:", round(fm["predict"](0.85, 5), 2), "h")
```

*Verified output (executed at build, 0.00s):*

```text
{'coefficients': {'intercept': 1.1627164275366673, 'occupancy': 14.164337815333486, 'arrivals': 0.8540049353282537}, 'mae_h': 0.8589282876085237, 'r2': 0.8873597715826376, 'output_type': 'PREDICTION'}
predicted wait at 85 % occupancy and 5 arrivals: 17.47 h
```

**Labs:** use cases 7–8 hand-check berth plans, build the big-M rows, measure JIT savings, compare crane strategies,
count blocking pairs by hand, and verify Erlang C against simulation.


---

# Part 4 — Fleet logistics and shipping networks (§3.3)

## Chapter 9 — Fleet allocation

### 9.1 Which vessel takes which contract

A fleet manager has vessels in various positions and a book of contracts. Each contract has a quantity, load and
discharge ports, a laycan (the latest arrival at the load port), a revenue, and a spot penalty: the cost of handing the
cargo to the spot market.

A pair (vessel, contract) is **eligible** only if all of these hold:

- the vessel's class can carry the cargo: reefer cargo can go in containers, bulk only in bulk carriers;
- the capacity covers the quantity;
- neither port is closed;
- the vessel can reach the load port within the laycan.

Ineligible pairs carry their reasons. The cost of an eligible pair is ballast fuel (load factor 0) plus laden fuel,
times the fuel price, plus the day rate times the voyage days, plus port dues.

The MILP:

  max Σ (revenue_k − cost_vk) x_vk − Σ penalty_k u_k
  s.t. Σ_v x_vk + u_k = 1 for every contract (carried once, or spot),  Σ_k x_vk ≤ 1 for every vessel

```python
from quflow_marine import demo
from quflow_marine.fleet import Contract, evaluate_pairs, allocate_fleet, assign_vessels, cargo_to_vessels, reallocate, allocation_front
vs, ks = demo.fleet(), demo.contracts()
net = demo.network()
names = ["MBA", "LAMU", "DAR", "ZNZ"]
D = net.distance_matrix(names)
dist = {(a, b): float(D[i, j]) for i, a in enumerate(names) for j, b in enumerate(names)}
pos = {v.id: v.home_port for v in vs}
spd = {v.id: v.design_speed_kn for v in vs}
pairs = evaluate_pairs(vs, ks, dist, pos, spd, 600, port_dues=8000)
for k in ks:
    print(f"{k.id:<7} {k.cargo:<9} {k.quantity:>6} {k.load_port}→{k.discharge_port} laycan {k.laycan_h} h revenue {k.revenue:,} spot penalty {k.spot_penalty:,}")
    for v in vs:
        p = pairs[v.id, k.id]
        print(f"     {v.id:<8} " + (f"margin {p['margin']:>10,.0f}  CO2 {p['co2_t']:5.1f} t" if p["eligible"] else "ineligible: " + "; ".join(p["reasons"])))
```

*Verified output (executed at build, 0.00s):*

```text
K-CEM   bulk       50000 MBA→DAR laycan 72 h revenue 1,150,000 spot penalty 200,000
     PW-BOX1  ineligible: class container cannot carry bulk; capacity 3200 < 50000
     PW-BOX2  ineligible: class container cannot carry bulk; capacity 2100 < 50000
     PW-BULK  margin  1,117,450  CO2  47.9 t
     PW-GEN   ineligible: class general cannot carry bulk; capacity 9000 < 50000
     PW-REEF  ineligible: class reefer cannot carry bulk; capacity 7000 < 50000
K-BOX   container   2500 MBA→LAMU laycan 48 h revenue 620,000 spot penalty 90,000
     PW-BOX1  margin    589,345  CO2  47.6 t
     PW-BOX2  ineligible: capacity 2100 < 2500
     PW-BULK  ineligible: class bulk cannot carry container
     PW-GEN   ineligible: class general cannot carry container
     PW-REEF  ineligible: class reefer cannot carry container
K-GEN   general     8000 LAMU→ZNZ laycan 96 h revenue 300,000 spot penalty 40,000
     PW-BOX1  ineligible: capacity 3200 < 8000
     PW-BOX2  ineligible: capacity 2100 < 8000
     PW-BULK  ineligible: class bulk cannot carry general
     PW-GEN   margin    272,320  CO2  34.9 t
     PW-REEF  ineligible: class reefer cannot carry general; capacity 7000 < 8000
K-FISH  reefer      5000 MBA→ZNZ laycan 60 h revenue 410,000 spot penalty 120,000
     PW-BOX1  ineligible: capacity 3200 < 5000
     PW-BOX2  ineligible: capacity 2100 < 5000
     PW-BULK  ineligible: class bulk cannot carry reefer
     PW-GEN   ineligible: class general cannot carry reefer
     PW-REEF  margin    386,179  CO2  22.8 t
```

```python
a = allocate_fleet(vs, ks, pairs)
h = assign_vessels(vs, ks, pairs)
print("MILP:     ", a["status"], a["assignment"], f"margin {a['margin']:,.0f}, CO2 {a['co2_t']:.1f} t, spot {a['spot']}")
print("Hungarian:", h["assignment"], f"margin {h['margin']:,.0f}")
print("agree:", abs(a["margin"] - h["margin"]) < 1e-6)
```

*Verified output (executed at build, 0.00s):*

```text
MILP:      OPTIMAL {'PW-BOX1': 'K-BOX', 'PW-BULK': 'K-CEM', 'PW-GEN': 'K-GEN', 'PW-REEF': 'K-FISH'} margin 2,365,294, CO2 153.1 t, spot []
Hungarian: {'PW-BOX1': 'K-BOX', 'PW-BULK': 'K-CEM', 'PW-GEN': 'K-GEN', 'PW-REEF': 'K-FISH'} margin 2,365,294
agree: True
```

With one contract per vessel and no extra constraints, the problem is an assignment problem. The Hungarian algorithm
solves it exactly in O(n³), so it serves as an independent cross-check on the MILP. Two different exact algorithms that
agree give strong evidence that the model is right.

### 9.2 Too few vessels: PARTIAL, not "optimal"

```python
small = allocate_fleet(vs[:2], ks, evaluate_pairs(vs[:2], ks, dist, pos, spd, 600, port_dues=8000))
print(small["status"], "| solver:", small["solver_status"], "| carried:", small["assignment"], "| spot:", small["spot"], "|", small["note"])
```

*Verified output (executed at build, 0.00s):*

```text
PARTIAL | solver: OPTIMAL | carried: {'PW-BOX1': 'K-BOX'} | spot: ['K-CEM', 'K-GEN', 'K-FISH'] | PARTIAL: some contracts go to the spot market
```

The solver proved the allocation optimal, so `solver_status` is OPTIMAL. The **plan**, however, leaves contracts to the
spot market, so its status is PARTIAL. Reporting "OPTIMAL" would invite the reader to assume every contract is covered.

### 9.3 Emissions and disruption

**Emissions.** An ε-constraint caps the fleet's CO₂. The cap trades margin for emissions, and at some point contracts
move to the spot market.

```python
base_co2 = a["co2_t"]
for row in allocation_front(vs, ks, pairs, [base_co2 * f for f in (1.0, 0.8, 0.6, 0.4, 0.2)]):
    print(f"CO2 cap {row['co2_cap_t']:6.1f} t → {row['status']:<8} margin {row['margin']:>12,.0f}  CO2 {row['co2_t']:6.1f} t  spot {row['spot']}")
```

*Verified output (executed at build, 0.04s):*

```text
CO2 cap  153.1 t → OPTIMAL  margin    2,365,294  CO2  153.1 t  spot []
CO2 cap  122.5 t → PARTIAL  margin    2,052,975  CO2  118.2 t  spot ['K-GEN']
CO2 cap   91.9 t → PARTIAL  margin    1,373,630  CO2   70.6 t  spot ['K-BOX', 'K-GEN']
CO2 cap   61.2 t → PARTIAL  margin      867,450  CO2   47.9 t  spot ['K-BOX', 'K-GEN', 'K-FISH']
CO2 cap   30.6 t → PARTIAL  margin       56,179  CO2   22.8 t  spot ['K-CEM', 'K-BOX', 'K-GEN']
```

**Disruption.** Suppose Dar es Salaam closes. `reallocate` re-solves with a stability penalty on every change from the
current plan, so vessels move only when moving pays.

```python
after = evaluate_pairs(vs, ks, dist, pos, spd, 600, port_dues=8000, closed_ports={"DAR"})
for pen in (0, 200_000):
    r = reallocate(vs, ks, after, a["assignment"], pen)
    print(f"change penalty {pen:>7,}: {r['status']:<8} {r['assignment']} kept {r['kept']} changes {r['changes']} spot {r['spot']}")
```

*Verified output (executed at build, 0.01s):*

```text
change penalty       0: PARTIAL  {'PW-BOX1': 'K-BOX', 'PW-GEN': 'K-GEN', 'PW-REEF': 'K-FISH'} kept ['PW-BOX1', 'PW-GEN', 'PW-REEF'] changes [] spot ['K-CEM']
change penalty 200,000: PARTIAL  {'PW-BOX1': 'K-BOX', 'PW-GEN': 'K-GEN', 'PW-REEF': 'K-FISH'} kept ['PW-BOX1', 'PW-GEN', 'PW-REEF'] changes [] spot ['K-CEM']
```

In this fleet each contract has exactly one eligible vessel. The closure therefore simply sends K-CEM (Mombasa → Dar es
Salaam) to the spot market, and the stability penalty has nothing to protect. The penalty matters when vessels have
alternatives. Add two more container contracts, then let the freight rate on one of them rise after the plan has been
issued:

```python
ks2 = ks + [Contract("K-BOX2", 1800, "MBA", "ZNZ", 60, 380_000, "container", 60_000),
            Contract("K-BOX3", 2000, "MBA", "LAMU", 48, 560_000, "container", 50_000)]
plan2 = allocate_fleet(vs, ks2, evaluate_pairs(vs, ks2, dist, pos, spd, 600, port_dues=8000))
print("issued plan:", plan2["assignment"], "spot", plan2["spot"])
ks3 = [Contract("K-BOX2", 1800, "MBA", "ZNZ", 60, 650_000, "container", 60_000) if k.id == "K-BOX2" else k for k in ks2]   # rate rises
p3 = evaluate_pairs(vs, ks3, dist, pos, spd, 600, port_dues=8000)
gain = allocate_fleet(vs, ks3, p3)["margin"] - allocate_fleet(vs, ks3, p3, current=plan2["assignment"], change_penalty=1e9)["margin"]
print(f"margin gained by re-planning without any penalty: {gain:,.0f}")
for pen in (0, 50_000, 150_000):
    r = reallocate(vs, ks3, p3, plan2["assignment"], pen)
    print(f"change penalty {pen:>7,}: PW-BOX2 → {r['assignment']['PW-BOX2']}, changes {r['changes']}, spot {r['spot']}, margin {r['margin']:,.0f}")
```

*Verified output (executed at build, 0.30s):*

```text
issued plan: {'PW-BOX1': 'K-BOX', 'PW-BOX2': 'K-BOX3', 'PW-BULK': 'K-CEM', 'PW-GEN': 'K-GEN', 'PW-REEF': 'K-FISH'} spot ['K-BOX2']
margin gained by re-planning without any penalty: 99,156
change penalty       0: PW-BOX2 → K-BOX2, changes ['PW-BOX2'], spot ['K-BOX3'], margin 2,927,421
change penalty  50,000: PW-BOX2 → K-BOX2, changes ['PW-BOX2'], spot ['K-BOX3'], margin 2,927,421
change penalty 150,000: PW-BOX2 → K-BOX3, changes [], spot ['K-BOX2'], margin 2,828,265
```

Moving PW-BOX2 to the dearer contract gains the printed margin. The penalty decides whether that gain justifies the
change:

- **A penalty below the gain** (here 0 or 50,000) moves the ship.
- **A penalty above it** (150,000) keeps the issued plan.

The penalty stands for the real costs of changing a plan: re-documentation, customer notice and crew changes. Its size
is a management decision, recorded with the plan.

### 9.4 Cargo to vessels

Cargo allocation is a multiple-knapsack problem with compatibility constraints:

- a lot can go only on a vessel that calls at its destination;
- reefer lots need plugs;
- TEU and deadweight limits apply on every vessel;
- lots whose IMDG classes must be separated may not share a vessel (a supplied segregation table).

```python
from quflow_marine.core.model import CargoLot
lots = [CargoLot("L1", "MBA", "LAMU", 800, "general", revenue=90_000), CargoLot("L2", "MBA", "LAMU", 400, "reefer", revenue=120_000),
        CargoLot("L3", "MBA", "DAR", 600, "dangerous", imdg_class="3", revenue=80_000), CargoLot("L4", "MBA", "DAR", 500, "dangerous", imdg_class="5.1", revenue=75_000),
        CargoLot("L5", "MBA", "DAR", 900, "general", revenue=60_000)]
teu = {"L1": 60, "L2": 40, "L3": 45, "L4": 40, "L5": 70}
calls = {"PW-BOX1": ["LAMU", "DAR"], "PW-BOX2": ["DAR"]}
c = cargo_to_vessels(lots, [vs[0], vs[1]], calls, teu, segregate=[("3", "5.1")])
print(c)
```

*Verified output (executed at build, 0.09s):*

```text
{'status': 'OPTIMAL', 'assignment': {'L1': 'PW-BOX1', 'L2': 'PW-BOX1', 'L3': 'PW-BOX2', 'L4': 'PW-BOX1', 'L5': 'PW-BOX1'}, 'revenue': 425000.0, 'left_behind': [], 'teu_used': {'PW-BOX1': 210, 'PW-BOX2': 45}}
```

Classes 3 (flammable liquids) and 5.1 (oxidisers) must be separated, so L3 and L4 travel on different vessels.

## Chapter 10 — Liner services, repositioning and network design

### 10.1 How many ships for a weekly service

A liner loop of D nm (here 12,000 nm, a long-haul loop) with P hours in port (96 h), served every H hours (weekly, 168 h), needs N ships with N·H = D/v + P, so v = D/(N·H − P).

- Each extra ship lets every ship sail slower.
- Daily fuel falls roughly with v³, so the fleet's fuel falls quickly.
- Each extra ship also adds a day rate.

The cheapest N is found by enumerating every feasible N, which is exact because the set is small.

```python
from quflow_marine.fleet import liner_service, reposition, network_design, maintenance_plan
box = vs[0]
for price in (400, 600, 900):
    ls = liner_service(box, 12000, 96, 168, price)
    b = ls["best"]
    print(f"fuel {price}/t: best N = {b['vessels']} at {b['speed_kn']:.2f} kn, weekly cost {b['weekly_cost']:,.0f}, weekly CO2 {b['weekly_co2_t']:.0f} t")
    for o in ls["options"]:
        print(f"      N = {o['vessels']}: {o['speed_kn']:5.2f} kn, weekly cost {o['weekly_cost']:>10,.0f}")
```

*Verified output (executed at build, 0.00s):*

```text
fuel 400/t: best N = 6 at 13.16 kn, weekly cost 1,082,549, weekly CO2 2572 t
      N = 5: 16.13 kn, weekly cost  1,120,673
      N = 6: 13.16 kn, weekly cost  1,082,549
      N = 7: 11.11 kn, weekly cost  1,114,857
fuel 600/t: best N = 7 at 11.11 kn, weekly cost 1,231,286, weekly CO2 1834 t
      N = 5: 16.13 kn, weekly cost  1,366,009
      N = 6: 13.16 kn, weekly cost  1,245,823
      N = 7: 11.11 kn, weekly cost  1,231,286
fuel 900/t: best N = 7 at 11.11 kn, weekly cost 1,405,929, weekly CO2 1834 t
      N = 5: 16.13 kn, weekly cost  1,734,013
      N = 6: 13.16 kn, weekly cost  1,490,735
      N = 7: 11.11 kn, weekly cost  1,405,929
```

Only fleet sizes whose speed lies within the vessel's 10–20 kn range are feasible: N = 5, 6 and 7. Six or seven ships
let every ship slow down, which saves fuel but adds day rates. The printed table shows where the balance falls at each
fuel price. As fuel becomes more expensive, a larger fleet sailing slower becomes relatively more attractive. This is
slow steaming viewed from the network side.

### 10.2 Repositioning empty containers

Trade imbalances leave empty containers piling up in some ports while others run short. Repositioning is a
**min-cost flow** problem. Its constraint matrix is totally unimodular, so network simplex returns integral flows that
are exactly optimal, and the problem never needs a MILP or a quantum formulation.

- Surplus that is not needed stays where it is.
- Unmet deficit is reported when a penalty is supplied.

```python
surplus = {"MBA": 300, "LAMU": 80}
deficit = {"DAR": 220, "ZNZ": 120}
r = reposition(surplus, deficit, dist, 0.8)
print(r["status"], "| moves", r["moves"], "| stays", r["stay"], f"| cost {r['cost']:,.0f} |", r["proof"])
short = reposition({"MBA": 100}, deficit, dist, 0.8, unmet_penalty=500)
print("short supply:", short["status"], short["moves"], "unmet", short["unmet"])
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL | moves {'MBA→DAR': 180.0, 'MBA→ZNZ': 120.0, 'LAMU→DAR': 40.0} | stays {'LAMU': 40.0} | cost 49,320 | network simplex (exact)
short supply: PARTIAL {'MBA→ZNZ': 100.0} unmet {'DAR': 220.0, 'ZNZ': 20.0}
```

### 10.3 Direct services or a hub

Is it cheaper to serve every port pair directly, or to concentrate cargo through a hub and pay transshipment handling?
The network-design MILP answers this with fixed costs for opening links, per-unit costs, link capacities and handling
costs at the hub.

```python
demand = {("LAMU", "DAR"): 40, ("LAMU", "ZNZ"): 30, ("MALINDI", "DAR"): 30, ("MALINDI", "ZNZ"): 20}
links = [{"a": o, "b": d, "cap": 100, "cost": 3.0, "fixed": 900} for o, d in demand] + \
        [{"a": o, "b": "MBA", "cap": 200, "cost": 1.5, "fixed": 400} for o in ("LAMU", "MALINDI")] + \
        [{"a": "MBA", "b": d, "cap": 200, "cost": 1.5, "fixed": 400} for d in ("DAR", "ZNZ")]
for handle in (0.5, 10.0, 16.0, 18.0, 25.0):
    nd = network_design(demand, links, {"MBA": handle})
    print(f"hub handling {handle:>4}/unit: {nd['status']} cost {nd['cost']:>6,.0f} | open {nd['open_links']} | transshipped {nd['transshipped']}")
hub_fixed = 4 * 400 + 120 * (1.5 + 1.5)
direct = 4 * 900 + 120 * 3.0
print(f"hand calculation: hub = {hub_fixed:,.0f} + 120 × handling; direct = {direct:,.0f}; crossover at handling = {(direct - hub_fixed) / 120:.2f}/unit")
```

*Verified output (executed at build, 0.64s):*

```text
hub handling  0.5/unit: OPTIMAL cost  2,020 | open ['LAMU→MBA', 'MALINDI→MBA', 'MBA→DAR', 'MBA→ZNZ'] | transshipped {'MBA': 120.0}
hub handling 10.0/unit: OPTIMAL cost  3,160 | open ['LAMU→MBA', 'MALINDI→MBA', 'MBA→DAR', 'MBA→ZNZ'] | transshipped {'MBA': 120.0}
hub handling 16.0/unit: OPTIMAL cost  3,880 | open ['LAMU→MBA', 'MALINDI→MBA', 'MBA→DAR', 'MBA→ZNZ'] | transshipped {'MBA': 120.0}
hub handling 18.0/unit: OPTIMAL cost  3,960 | open ['LAMU→DAR', 'LAMU→ZNZ', 'MALINDI→DAR', 'MALINDI→ZNZ'] | transshipped {}
hub handling 25.0/unit: OPTIMAL cost  3,960 | open ['LAMU→DAR', 'LAMU→ZNZ', 'MALINDI→DAR', 'MALINDI→ZNZ'] | transshipped {}
hand calculation: hub = 1,960 + 120 × handling; direct = 3,960; crossover at handling = 16.67/unit
```

When hub handling is cheap, consolidation wins: four hub links replace four direct services, and fewer fixed costs are
paid. When handling is expensive, direct services win. By hand:

- the hub costs 1,960 + 120 × handling;
- direct services cost 3,960;
- so the crossover is at 16.67 per unit.

The MILP switches between 16 and 18, exactly as the arithmetic says. A model whose turning point you can derive by hand
is a model you can trust on instances where you cannot.

### 10.4 Dry-docking

Every vessel must dry-dock within its class-survey window. The yard takes a limited number of ships at once, and the
operator needs a minimum number of ships in service each period. A risk cost that grows with deferral can come from a
predictive-maintenance model.

```python
mv = {"PW-BOX1": {"earliest": 0, "latest": 4, "duration": 2, "risk": [0, 0, 5, 20, 60, 90, 90, 90, 90, 90]},
      "PW-BOX2": {"earliest": 1, "latest": 6, "duration": 2},
      "PW-BULK": {"earliest": 2, "latest": 7, "duration": 3},
      "PW-GEN": {"earliest": 0, "latest": 8, "duration": 1}}
for need in (3, 4):
    mp = maintenance_plan(mv, 10, 1, [need] * 10, 100)
    print(f"need {need} in service: {mp['status']} starts {mp['start']} in service {mp['in_service']} shortfall {mp['total_shortfall']} risk {mp['risk_cost']}")
```

*Verified output (executed at build, 0.08s):*

```text
need 3 in service: OPTIMAL starts {'PW-BOX1': 1, 'PW-BOX2': 4, 'PW-BULK': 7, 'PW-GEN': 0} in service [3, 3, 3, 4, 3, 3, 4, 3, 3, 3] shortfall 0 risk 0.0
need 4 in service: OPTIMAL starts {'PW-BOX1': 0, 'PW-BOX2': 6, 'PW-BULK': 2, 'PW-GEN': 5} in service [3, 3, 3, 3, 3, 3, 3, 3, 4, 4] shortfall 8 risk 0.0
```

When three of the four ships must stay in service, the plan staggers the dockings and loses no service. It docks
PW-BOX1 in period 1, before its deferral risk starts rising. When all four must stay in service, every docking period is
a shortfall: 2 + 2 + 3 + 1 = 8 vessel-periods. The model reports that shortfall rather than hiding it, because a class
survey cannot be skipped.

**Labs:** use cases 9–10 verify eligibility by hand, cross-check the MILP with the Hungarian algorithm, trace CO₂
fronts, derive the liner fleet size, check flow conservation, and find the hub-versus-direct crossover.


---

# Part 5 — Sustainable fisheries (§3.4)

## Chapter 11 — Stock, scenarios and harvest control

### 11.1 The scientific boundary

The prompt's critical requirement for fisheries is that QUFlow must not pretend to be a fisheries scientist. Stock
assessment means estimating how many fish there are and how fast they can be harvested. It is a scientific product with
named authors, peer review and stated uncertainty.

QUFlow therefore:

- **refuses** to run any stock calculation without a `StockAssessment`. The assessment must name the scientific body
  that produced it (`ScientificBasisRequired`).
- **never sets** quotas or total allowable catches. They come from the fisheries authority, and requesting them raises
  `RegulatoryAuthorityRefused`.
- **evaluates** harvest scenarios against the assessment and the authority's reference points, and **plans effort
  within** the quotas it is given.

```python
from quflow_marine import demo
from quflow_marine.core.model import StockAssessment
from quflow_marine.fisheries import reference_points, project, hcr_catch, evaluate_scenarios
from quflow_marine.exceptions import ScientificBasisRequired, ValidationError, RegulatoryAuthorityRefused
from quflow_marine.guardrails import refuse_if_authority
f = demo.fishing()
A = f["assessment"]
print(f"assessment: {A.stock} by {A.assessed_by} ({A.year}), method {A.method}, r = {A.r}, K = {A.K_t} t, B = {A.B_t} t, CV {A.cv}, authority points {A.reference_points}")
for call in (lambda: reference_points(None), lambda: StockAssessment("snapper", "", 2025, 0.3, 9000, 3600), lambda: refuse_if_authority("set_quota")):
    try:
        call()
    except (ScientificBasisRequired, ValidationError, RegulatoryAuthorityRefused) as e:
        print(f"refused ({type(e).__name__}): {e}")
```

*Verified output (executed at build, 0.00s):*

```text
assessment: snapper by Demo Fisheries Research Body (synthetic) (2025), method surplus production (Schaefer), r = 0.35, K = 9000 t, B = 3600 t, CV 0.25, authority points {'B_lim': 1800, 'B_trigger': 3600}
refused (ScientificBasisRequired): no stock assessment supplied: QUFlow does not estimate stock size or sustainable catch; obtain an assessment from the competent scientific body (§3.4)
refused (ValidationError): a stock assessment must name the scientific body that produced it
refused (RegulatoryAuthorityRefused): 'set_quota' is a regulatory act: fisheries and marine authorities decide (§9); QUFlow plans within the limits they supply
```

### 11.2 Surplus production

The Schaefer surplus-production model is the simplest assessment model, and the one used here:

  B_{t+1} = B_t + r B_t (1 − B_t/K) − C_t

where B is biomass, r the intrinsic growth rate, K the carrying capacity and C the catch.

- Surplus production r B (1 − B/K) is largest at B_MSY = K/2.
- At that biomass it equals the maximum sustainable yield, MSY = rK/4.
- The corresponding harvest rate is F_MSY = r/2.

These are properties of the *model*. The authority's own reference points (B_lim, B_trigger) take precedence.

```python
rp = reference_points(A)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in rp.items()})
for catch in (300, 600, 787.5, 900):
    p = project(A, [catch] * 15)
    print(f"constant catch {catch:>6} t/yr for 15 years: biomass {p['biomass_t'][0]:.0f} → {p['final_t']:.0f} t (B/B_MSY = {p['final_t'] / rp['B_MSY_t']:.2f})")
```

*Verified output (executed at build, 0.00s):*

```text
{'MSY_t': 787.5, 'B_MSY_t': 4500.0, 'F_MSY': 0.175, 'B_over_BMSY': 0.8, 'source': 'Demo Fisheries Research Body (synthetic)', 'year': 2025, 'method': 'surplus production (Schaefer)', 'authority_B_lim': 1800, 'authority_B_trigger': 3600}
constant catch    300 t/yr for 15 years: biomass 3600 → 7909 t (B/B_MSY = 1.76)
constant catch    600 t/yr for 15 years: biomass 3600 → 6035 t (B/B_MSY = 1.34)
constant catch  787.5 t/yr for 15 years: biomass 3600 → 2696 t (B/B_MSY = 0.60)
constant catch    900 t/yr for 15 years: biomass 3600 → 8 t (B/B_MSY = 0.00)
```

The stock is at B/B_MSY = 0.8, below the level that supports MSY. Taking MSY every year from a depleted stock drives it
down further, because MSY is sustainable only *at* B_MSY. A catch below MSY lets the stock rebuild.

### 11.3 Uncertainty and risk

A single projection hides the fact that r, K and the current biomass are all estimated. `evaluate_scenarios`:

1. draws r, K and B₀ log-normally with the assessment's CV;
2. projects each scenario on the same draws (common random numbers);
3. reports the median final biomass, the probability of falling below B_lim in any year, and the mean catch achieved;
4. ranks the scenarios **by risk first** and only then by catch.

Maximum extraction is never the objective.

```python
sc = evaluate_scenarios(A, {"200 t": 200, "500 t": 500, "700 t": 700, "900 t": 900, "authority HCR": {"hcr": (0.15, 3600, 1800)}}, runs=2000)
for name in sc["ranking"]:
    s = sc["scenarios"][name]
    print(f"{name:<14} P(B < B_lim) = {s['p_below_Blim']:.3f}  precautionary: {str(s['precautionary']):<5}  median final {s['median_final_t']:7.0f} t  mean catch {s['mean_annual_catch_t']:6.1f} t/yr")
print(sc["statement"])
```

*Verified output (executed at build, 0.02s):*

```text
authority HCR  P(B < B_lim) = 0.000  precautionary: True   median final    4503 t  mean catch  620.2 t/yr
500 t          P(B < B_lim) = 0.056  precautionary: True   median final    5391 t  mean catch  499.3 t/yr
200 t          P(B < B_lim) = 0.000  precautionary: True   median final    7261 t  mean catch  200.0 t/yr
700 t          P(B < B_lim) = 0.323  precautionary: False  median final    3364 t  mean catch  674.1 t/yr
900 t          P(B < B_lim) = 0.661  precautionary: False  median final     152 t  mean catch  755.4 t/yr
scenario evaluation against an external assessment; QUFlow does not set the total allowable catch
```

Three scenarios are precautionary: the authority's HCR, 200 t and 500 t. The HCR heads the list. It has no runs below
B_lim, and its mean catch is higher than the 500 t constant catch, because it takes more when the stock is high and
less when it is low. The 700 t and 900 t scenarios breach the 10 % threshold. They are listed last, however much they
would land.

### 11.4 Harvest control rules

A **hockey-stick harvest control rule (HCR)**, chosen by the authority, sets the harvest rate:

- F = F_target above a trigger biomass;
- falling linearly to zero at B_lim;
- zero below B_lim.

Because the catch adapts to the stock, an HCR usually carries less risk than a constant catch with the same average.
QUFlow evaluates such rules. It does not adopt one.

```python
for B in (4500, 3600, 2700, 2000, 1800, 1000):
    print(f"B = {B:>5} t → HCR catch {hcr_catch(B, 0.15, 3600, 1800):7.1f} t")
```

*Verified output (executed at build, 0.00s):*

```text
B =  4500 t → HCR catch   675.0 t
B =  3600 t → HCR catch   540.0 t
B =  2700 t → HCR catch   202.5 t
B =  2000 t → HCR catch    33.3 t
B =  1800 t → HCR catch     0.0 t
B =  1000 t → HCR catch     0.0 t
```

## Chapter 12 — Effort, species, bycatch, aquaculture and IUU indicators

### 12.1 Ground scoring and closures

For each area, month and gear, the value of a fishing day is Σ_s price_s · q_{gear,s} · density_{area,s}:

- the density index comes from authorised CPUE data (logbooks, observers, surveys);
- q is the gear's relative catchability.

The score is an index for **ranking**. It is not a prediction of how many fish are there. Closed areas score nothing,
and their reasons are listed.

```python
from quflow_marine.fisheries import ground_scores, allocate_effort, coordinate, closure_reasons, steaming_days
for month in (12, 6):
    gs = ground_scores(f["areas"], month, "longline", f["price"], f["catchability"], f["zones"])
    print(f"month {month}: ranking {[(r['area'], round(r['value_per_day'])) for r in gs['ranking']]}")
    for a, why in gs["closed"].items():
        print(f"    closed {a}: {why}")
```

*Verified output (executed at build, 0.00s):*

```text
month 12: ranking [('FA2', 1476), ('FA4', 702), ('FA5', 144)]
    closed FA1: ['inside protected zone MPA-A (Pwani Synthetic Marine Authority (demo), Demo Notice 1/2026)']
    closed FA3: ['inside closed zone CLOSE-B (Pwani Synthetic Marine Authority (demo), Demo Notice 2/2026)']
month 6: ranking [('FA2', 1476), ('FA4', 702), ('FA3', 432), ('FA5', 144)]
    closed FA1: ['inside protected zone MPA-A (Pwani Synthetic Marine Authority (demo), Demo Notice 1/2026)']
```

### 12.2 Effort allocation within quotas

The effort MILP decides fishing days e_{v,a} and trip binaries y_{v,a}, subject to:

- days at sea, including steaming both ways, within each vessel's availability;
- species catch (linear CPUE) within the quota **supplied** by the authority;
- area effort caps;
- no effort in closed areas;
- an optional protected-species bycatch cap.

The objective is the value of the catch minus effort and steaming costs. Before the plan is returned, the constraint
engine re-checks it against the quota and effort rules.

```python
eff = allocate_effort(f["vessels"], f["areas"], 12, f["price"], f["catchability"], f["quotas"], f["quota_authority"], f["quota_reference"], zones=f["zones"])
print(eff["status"], f"net value {eff['net_value']:,.0f} | compliance {eff['compliance']['verdict']}")
for (v, a), d in sorted(eff["effort_days"].items()):
    print(f"   {v} fishes {a} for {d:.2f} days")
print("catch (t):", {s: round(c, 2) for s, c in eff["catch_t"].items()})
print("quota use:", {s: f"{u:.0%}" for s, u in eff["quota_use"].items()})
print("closed this month:", eff["closed"])
print("assumption:", eff["assumption"])
```

*Verified output (executed at build, 0.04s):*

```text
OPTIMAL net value 51,067 | compliance PASS
   FV1 fishes FA2 for 19.72 days
   FV2 fishes FA2 for 9.91 days
   FV2 fishes FA4 for 7.19 days
   FV3 fishes FA5 for 13.16 days
   FV4 fishes FA2 for 6.22 days
   FV4 fishes FA5 for 6.84 days
catch (t): {'kingfish': 1.94, 'octopus': 7.0, 'snapper': 5.0, 'tuna': 12.0}
quota use: {'tuna': '100%', 'kingfish': '32%', 'snapper': '100%', 'octopus': '100%'}
closed this month: {'FA1': ['inside protected zone MPA-A (Pwani Synthetic Marine Authority (demo), Demo Notice 1/2026)'], 'FA3': ['inside closed zone CLOSE-B (Pwani Synthetic Marine Authority (demo), Demo Notice 2/2026)']}
assumption: constant CPUE over the plan (no local depletion); catchability indices from authorised data
```

Several quotas bind at 100 %. The plan stops fishing a species exactly when its quota is reached, so the binding quota,
not the fleet's capacity, limits the catch. Equally important is what the plan does **not** do: no effort goes into
MPA-A or CLOSE-B, and nothing exceeds a quota. Both properties are proven by the constraint engine's PASS, not merely
assumed.

### 12.3 Species rules, seasons and bycatch

A `SpeciesRule` records open months, permitted gears, the minimum landing size and the authority that set them. The
seasonal LP spreads effort across months, keeping spawning closures as hard zeros. The bycatch LP minimises
sensitivity-weighted bycatch while still reaching a target catch.

```python
from quflow_marine.fisheries import SpeciesRule, species_plan, seasonal_plan, bycatch_plan, bycatch_front, tgc_weight, harvest_schedule
rule = SpeciesRule("octopus", (6, 7, 8, 9, 10, 11), ("trap",), 0.0, demo.AUTH, "Demo Octopus Closure Notice 2026")
for month, gear in ((7, "trap"), (2, "trap"), (7, "longline")):
    sp = species_plan(rule, f["areas"], month, gear)
    print(f"octopus, month {month}, {gear}: allowed {sp['allowed']} {sp['reasons'] or [a for a in sp['areas']]}")
cpue = {(m, a): c for m in range(1, 13) for a, c in (("FA2", 0.08 + 0.02 * (m in (5, 6, 7))), ("FA4", 0.10 + 0.03 * (m in (1, 2, 3))))}
closed = [(m, "FA4") for m in (4, 5)]
sp = seasonal_plan(cpue, closed, quota_t=12, monthly_capacity_days={m: 20 for m in range(1, 13)}, price_per_t=3000, cost_per_day=150)
print(f"seasonal plan: {sp['status']}, catch {sp['catch_t']:.2f} t (quota use {sp['quota_use']:.0%}), closed cells kept at zero {sp['closed_cells']}")
print("   effort by month:", {f"{m}-{a}": round(d, 1) for (m, a), d in sorted(sp["effort"].items())})
```

*Verified output (executed at build, 0.01s):*

```text
octopus, month 7, trap: allowed True ['FA3', 'FA4', 'FA5']
octopus, month 2, trap: allowed False ['octopus is closed in month 2 (Pwani Synthetic Marine Authority (demo), Demo Octopus Closure Notice 2026)']
octopus, month 7, longline: allowed False ["gear 'longline' not permitted for octopus (permitted: ['trap'])"]
seasonal plan: OPTIMAL, catch 12.00 t (quota use 100%), closed cells kept at zero [(4, 'FA4'), (5, 'FA4')]
   effort by month: {'1-FA4': 20.0, '2-FA4': 20.0, '3-FA4': 20.0, '5-FA2': 2.0, '6-FA2': 20.0, '7-FA2': 20.0}
```

The bycatch options are gear × area combinations, each with a target CPUE and protected-species interaction rates:

```python
opts = {"longline FA2": {"cpue": 0.45, "bycatch": {"turtle": 0.08, "shark": 0.20}, "max_days": 30},
        "longline FA4": {"cpue": 0.35, "bycatch": {"turtle": 0.02, "shark": 0.05}, "max_days": 30},
        "circle hooks FA2": {"cpue": 0.40, "bycatch": {"turtle": 0.02, "shark": 0.12}, "max_days": 30},
        "trap FA5": {"cpue": 0.25, "bycatch": {"turtle": 0.0, "shark": 0.01}, "max_days": 40}}
sens = {"turtle": 10.0, "shark": 2.0}
for row in bycatch_front(opts, [10, 20, 30, 40], sens):
    print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in row.items() if k != "effort"})
print(bycatch_plan(opts, 60, sens))
```

*Verified output (executed at build, 0.06s):*

```text
{'target_t': 10, 'status': 'OPTIMAL', 'weighted_bycatch': 0.8}
{'target_t': 20, 'status': 'OPTIMAL', 'weighted_bycatch': 9.371}
{'target_t': 30, 'status': 'OPTIMAL', 'weighted_bycatch': 20.25}
{'target_t': 40, 'status': 'OPTIMAL', 'weighted_bycatch': 43.0}
{'status': 'INFEASIBLE', 'proof': 'the options can land at most 46 t < target 60 t'}
```

The front shows the price of each additional tonne in protected-species interactions. The last line shows the honest
failure: no combination of the options can land 60 t, and the proof gives the maximum that can be landed.

### 12.4 Aquaculture

Fish growth in cages follows the **thermal-growth coefficient** model:

  W_t^(1/3) = W_0^(1/3) + (TGC / 1000) · Σ_days T

Warmer water means faster growth. Feed equals the feed conversion ratio times the biomass gain. `harvest_schedule`
chooses one harvest week per cage once the cage reaches its target weight, subject to:

- processing capacity per week;
- the stocking-density limit, which keeps a cage from growing too long.

The objective is revenue minus feed.

```python
temps = [27.0] * 7 * 20
w = tgc_weight(80, 2.2, temps)
print(f"from 80 g at 27 °C, TGC 2.2: week 4 {w[28]:.0f} g, week 8 {w[56]:.0f} g, week 12 {w[84]:.0f} g, week 20 {w[-1]:.0f} g")
cages = {c: {"fish": n, "w0_g": w0, "tgc": 2.2, "weekly_temp": [27.0] * 20, "fcr": 1.6, "target_g": 400, "volume_m3": 900,
             "max_density_kg_m3": 25, "survival_weekly": 0.995} for c, n, w0 in (("C1", 40000, 120), ("C2", 45000, 90), ("C3", 30000, 150))}
hs = harvest_schedule(cages, 20, [5.2] * 10 + [5.6] * 10, [20.0] * 20, 1.1)
print(hs["status"], "| harvest week per cage:", hs["harvest_week"], "| tonnes:", {c: round(t, 2) for c, t in hs["harvest_t"].items()}, "| value:", round(hs["value"], 1))
```

*Verified output (executed at build, 0.01s):*

```text
from 80 g at 27 °C, TGC 2.2: week 4 213 g, week 8 445 g, week 12 804 g, week 20 2012 g
OPTIMAL | harvest week per cage: {'C1': 6, 'C2': 7, 'C3': 8} | tonnes: {'C1': 15.9, 'C2': 17.55, 'C3': 18.59} | value: 202.5
```

### 12.5 IUU risk indicators

Illegal, unreported and unregulated (IUU) fishing is a serious problem, and AIS data can reveal patterns worth
investigating. An indicator is **not** a finding: AIS can fail, and some areas recommend switching it off for piracy
risk. Each indicator therefore carries its evidence (times, positions and thresholds) so that a human investigator can
check it.

The indicators are:

- **AIS gaps** longer than 6 h;
- **fishing-like speeds** (1.5–5 kn) inside a closed or protected zone;
- **encounters:** two slow vessels within 0.5 nm of each other for 2 h, a possible transshipment;
- **fishing outside the licensed area.**

```python
from quflow_marine.fisheries import indicators, evaluate
def leg(t0, t1, lat0, lon0, lat1, lon1, sog, step=1.0):
    n = int((t1 - t0) / step)
    return [{"t_h": t0 + k * step, "lat": lat0 + (lat1 - lat0) * k / n, "lon": lon0 + (lon1 - lon0) * k / n, "sog_kn": sog} for k in range(n + 1)]
tracks = {"FV1": leg(0, 10, -4.06, 39.67, -3.80, 40.10, 8.5),                                   # transit, then fishes open FA2
          "FV9": leg(0, 4, -3.0, 40.9, -3.3, 40.5, 9.0) + leg(5, 9, -3.30, 40.45, -3.32, 40.55, 3.0),  # fishing speeds inside MPA-A
          "FV7": leg(0, 3, -2.6, 41.0, -2.7, 41.0, 8.0) + leg(12, 16, -2.9, 41.1, -2.9, 41.1, 0.8),     # 9 h AIS gap, then drifting
          "RF2": leg(12, 16, -2.9, 41.1, -2.9, 41.1, 0.9)}                                         # alongside FV7 while slow
ind = indicators(tracks, f["zones"], month=12)
for v in sorted(tracks):
    print(f"{v}: score {ind['risk_score'][v]} {[i['indicator'] for i in ind['indicators'][v]]}")
print("flagged for review:", ind["flagged"])
print(ind["statement"])
print("against labels:", evaluate(ind["flagged"], ["FV9", "FV7"], list(tracks)))
```

*Verified output (executed at build, 0.00s):*

```text
FV1: score 0 []
FV7: score 3 ['ais_gap', 'encounter']
FV9: score 3 ['fishing_in_zone']
RF2: score 2 ['encounter']
flagged for review: ['FV7', 'FV9', 'RF2']
risk indicators for human investigation by the competent authority; not a determination of illegal fishing
against labels: {'precision': 0.6666666666666666, 'recall': 1.0, 'tp': 2, 'fp': 1, 'fn': 0, 'tn': 1}
```

The flagged vessels are a **work list for investigators**. They are not a list of offenders. The labelled evaluation
(precision and recall) is how thresholds are tuned. Changing a threshold to catch more vessels also produces more false
alarms, and that trade-off belongs to the authority.

**Labs:** use cases 11–12 project the Schaefer model by hand, compare constant catch with an HCR under uncertainty,
check effort plans against quotas and closures, trace bycatch fronts, compute TGC growth, and tune IUU thresholds
against labelled tracks.


---

# Part 6 — Seafood cold chain (§3.5)

## Chapter 13 — Shelf life, excursions and cold routes

### 13.1 How temperature consumes shelf life

Fresh fish spoils because bacteria grow. Their growth rate follows the **square-root (Ratkowsky) model**,
√k = b (T − T_min). Relative to the 0 °C reference, the **relative rate of spoilage** is

  RRS(T) = ((T − T_min) / (0 − T_min))²,   with T_min ≈ −10 °C for many species

A day at 5 °C uses 2.25 days of 0 °C shelf life, and a day at 10 °C uses 4 days. Remaining shelf life after a
temperature history is

  SL = SL₀ − Σ RRS(Tᵢ) · Δtᵢ

T_min differs between species, tropical species in particular. The model is an approximation, not a food-safety
determination. Critical limits come from the operator's HACCP plan.

```python
from quflow_marine import demo
from quflow_marine.coldchain import rrs, remaining_shelf_life, hours_until_limit, excursions, classify, warm_up_time, temperature_at, failure_response
for T in (-2, 0, 2, 4, 5, 8, 10, 15):
    print(f"{T:>3} °C: RRS {rrs(T):5.2f} — 1 day here uses {rrs(T):.2f} days of 0 °C shelf life")
hist = [(0, 6), (2, 30), (8, 3), (1, 24)]          # (°C, hours): boat ice, landing delay in the sun, chiller, truck
sl = remaining_shelf_life(12, hist)
print("history", hist, "→", {k: round(v, 3) if isinstance(v, float) else v for k, v in sl.items()})
print(f"at 2 °C a lot with {sl['remaining_days_0c']:.2f} days left can travel {hours_until_limit(sl['remaining_days_0c'], 2, 3):.1f} h before falling below the 3-day minimum an export buyer requires")
```

*Verified output (executed at build, 0.00s):*

```text
 -2 °C: RRS  0.64 — 1 day here uses 0.64 days of 0 °C shelf life
  0 °C: RRS  1.00 — 1 day here uses 1.00 days of 0 °C shelf life
  2 °C: RRS  1.44 — 1 day here uses 1.44 days of 0 °C shelf life
  4 °C: RRS  1.96 — 1 day here uses 1.96 days of 0 °C shelf life
  5 °C: RRS  2.25 — 1 day here uses 2.25 days of 0 °C shelf life
  8 °C: RRS  3.24 — 1 day here uses 3.24 days of 0 °C shelf life
 10 °C: RRS  4.00 — 1 day here uses 4.00 days of 0 °C shelf life
 15 °C: RRS  6.25 — 1 day here uses 6.25 days of 0 °C shelf life
history [(0, 6), (2, 30), (8, 3), (1, 24)] → {'remaining_days_0c': 8.335, 'consumed_days_0c': 3.665, 'expired': False}
at 2 °C a lot with 8.34 days left can travel 88.9 h before falling below the 3-day minimum an export buyer requires
```

The three hours at 8 °C on the landing site used RRS(8) × 3 h = 3.24 × 3 = 9.7 hours, or 0.41 days, of 0 °C shelf life.
That is more than the first six hours on ice and the last day in the truck together, which used 0.25 + 0.42 days. Ice
on the beach is cheaper than shelf life.

### 13.2 Temperature excursions

`excursions` reads a logger series (time, °C) and finds every period above a critical limit. For each period it reports
the start, the end, the duration, the peak and the **degree-hours** ∫ max(0, T − limit) dt.

Between two readings the temperature is linearly interpolated. The degree-hours are computed exactly for that
interpolation, including the partial triangles where the series crosses the limit, so a short spike is neither ignored
nor exaggerated.

```python
from quflow_marine.integrations import parse_logger
csv_text = "t_h,temp_c\n0,1.8\n1,2.1\n2,3.6\n3,6.2\n4,7.0\n5,4.8\n6,3.1\n7,2.2\n8,abc\n9,2.0\n10,55\n11,1.9\n"
p = parse_logger(csv_text)
print("rejected rows:", p["rejected"])
ex = excursions(p["series"], 4.0)
for e in ex["events"]:
    print({k: round(v, 3) if isinstance(v, float) else v for k, v in e.items()})
print(f"total {ex['degree_hours']:.3f} degree-hours, {ex['hours_above']:.2f} h above 4 °C | {ex['note']}")
print("by hand: 3.6→6.2 crosses 4 at t = 2 + 0.4/2.6 h; 7.0→4.8 crosses at t = 5 − 0.8/2.2 h …")
for sl_rem, hrs in ((5.0, 0.0), (1.5, 0.0), (5.0, 4.0)):
    print(f"   remaining {sl_rem} d, excursion {hrs} h → {classify(sl_rem, 3.0, hrs, 2.0)}")
```

*Verified output (executed at build, 0.00s):*

```text
rejected rows: [{'row': 10, 'reason': 'unparseable'}, {'row': 12, 'reason': 'temperature 55.0 outside plausible range'}]
{'from_h': 2.154, 'peak_c': 7.0, 'degree_hours': 5.619, 'to_h': 5.471, 'hours': 3.317}
total 5.619 degree-hours, 3.32 h above 4 °C | critical limits come from the operator's HACCP plan
by hand: 3.6→6.2 crosses 4 at t = 2 + 0.4/2.6 h; 7.0→4.8 crosses at t = 5 − 0.8/2.2 h …
   remaining 5.0 d, excursion 0.0 h → ACCEPT
   remaining 1.5 d, excursion 0.0 h → DIVERT to a shorter channel (local market / processing)
   remaining 5.0 d, excursion 4.0 h → REJECT/HOLD for inspection
```

The logger parser rejects the unreadable row ("abc") and the implausible 55 °C reading. It **lists** them for a human
to check and does not interpolate over them silently.

### 13.3 Cold routes: VRPTW with quality deadlines

Deliveries to fish buyers form a vehicle routing problem with time windows (VRPTW). The cold chain adds one twist: each
customer requires a minimum remaining shelf life on arrival. At truck temperature T, shelf life falls at RRS(T) per day,
so the customer's **latest** feasible arrival becomes

  l′ᵢ = min(lᵢ, 24 · (SL₀ − min_remᵢ) / RRS(T_truck))

The quality requirement thus becomes an ordinary time window, which the VRPTW handles exactly.

`cold_routes` proves infeasibility first in two cases, without calling the solver:

- the quality window closes before the customer's own window opens;
- the customer cannot be reached even directly from the depot in time.

Otherwise it solves the VRPTW MILP for up to 7 customers, or uses an insertion heuristic beyond that (FEASIBLE). It
then simulates the routes to report the earliest-start arrivals and the shelf life at each delivery.

```python
import numpy as np
from quflow_marine.coldchain import cold_routes, quality_windows
c = demo.cold_chain()["customers"]
print("travel times (h):\n", c["T"])
print("demand (t):", c["demand"], "| windows:", c["windows"], "| minimum remaining shelf life (days):", c["min_rem_days"])
for sl0, temp in ((10, 2.0), (6, 2.0), (6, 8.0), (3.5, 8.0), (3.0, 8.0)):
    W = quality_windows(c["windows"], sl0, c["min_rem_days"], temp)
    r = cold_routes(c["T"], c["demand"], c["windows"], c["service"], c["vehicles"], c["capacity"], sl0, c["min_rem_days"], temp)
    print(f"\nshelf life {sl0} d at {temp} °C: quality windows {[(e, round(l, 1)) for e, l in W]}")
    if r["status"] in ("OPTIMAL", "FEASIBLE"):
        for rt in r["routes"]:
            print(f"   vehicle {rt['vehicle']}: {rt['route']} load {rt['load']} t, arrivals { {k: round(v, 2) for k, v in rt['arrival'].items()} }")
        print(f"   {r['status']} ({r['method']}), cost {float(r['total_cost']):.1f}, shelf life at delivery { {k: round(v, 2) for k, v in r['shelf_life_at_delivery_days'].items()} }, check {r['check'] or 'passed'}")
    else:
        print("  ", r["status"], "—", r.get("proof"))
```

*Verified output (executed at build, 0.96s):*

```text
travel times (h):
 [[0.  2.  3.  4.5 2.5]
 [2.  0.  1.5 3.  2.5]
 [3.  1.5 0.  2.  3. ]
 [4.5 3.  2.  0.  2.5]
 [2.5 2.5 3.  2.5 0. ]]
demand (t): [0, 3, 4, 2, 3] | windows: [(0, 30), (0, 30), (2, 30), (0, 30), (0, 30)] | minimum remaining shelf life (days): [0, 3.0, 3.0, 3.0, 2.0]

shelf life 10 d at 2.0 °C: quality windows [(0, 30), (0, 30), (2, 30), (0, 30), (0, 30)]
   vehicle 0: [0, 1, 2, 0] load 7 t, arrivals {1: 2.0, 2: 4.0}
   vehicle 1: [0, 4, 3, 0] load 5 t, arrivals {4: 2.5, 3: 5.5}
   OPTIMAL (exact VRPTW MILP), cost 16.0, shelf life at delivery {1: 9.88, 2: 9.76, 4: 9.85, 3: 9.67}, check passed

shelf life 6 d at 2.0 °C: quality windows [(0, 30), (0, 30), (2, 30), (0, 30), (0, 30)]
   vehicle 0: [0, 1, 2, 0] load 7 t, arrivals {1: 2.0, 2: 4.0}
   vehicle 1: [0, 4, 3, 0] load 5 t, arrivals {4: 2.5, 3: 5.5}
   OPTIMAL (exact VRPTW MILP), cost 16.0, shelf life at delivery {1: 5.88, 2: 5.76, 4: 5.85, 3: 5.67}, check passed

shelf life 6 d at 8.0 °C: quality windows [(0, 30), (0, 22.2), (2, 22.2), (0, 22.2), (0, 29.6)]
   vehicle 0: [0, 2, 0] load 4 t, arrivals {2: 3.0}
   vehicle 1: [0, 1, 3, 4, 0] load 8 t, arrivals {1: 2.0, 3: 5.5, 4: 8.5}
   OPTIMAL (exact VRPTW MILP), cost 16.0, shelf life at delivery {2: 5.59, 1: 5.73, 3: 5.26, 4: 4.85}, check passed

shelf life 3.5 d at 8.0 °C: quality windows [(0, 30), (0, 3.7), (2, 3.7), (0, 3.7), (0, 11.1)]
   INFEASIBLE — customers [3] cannot be reached even directly from the depot before their quality deadline (direct times [4.5] h > deadlines [3.704] h)

shelf life 3.0 d at 8.0 °C: quality windows [(0, 30), (0, 0.0), (2, 0.0), (0, 0.0), (0, 7.4)]
   INFEASIBLE — customers [2]: shelf life runs out before their window opens; customers [1, 3] cannot be reached even directly from the depot before their quality deadline (direct times [2.0, 4.5] h > deadlines [0.0, 0.0] h)
```

Fresh fish (10 or 6 days of shelf life) can be delivered in every case, though at 8 °C every customer receives less
life. Older fish in a warm truck cannot be delivered at all, and the SDK proves it without calling the solver:

- **3.5 days of shelf life at 8 °C:** the three customers who need 3 days left must be reached within
  24 × 0.5 / 3.24 = 3.7 h. Customer 3 is 4.5 h away even on a direct trip.
- **3.0 days of shelf life at 8 °C:** shelf life runs out before customer 2's window even opens, and customers 1 and 3
  have a deadline of 0 h, which no truck can meet.

The proofs name the customers who would receive fish below their minimum. That is the cold chain's real cost of a broken
refrigeration unit, or of buying fish that is already old.

Before ZQL-47, each route's `arrival` field showed the MILP's time variables. Those values are only *feasible*: a
customer actually reached at 4.0 h could be shown as 8.0 h. The routes now report earliest-start arrivals from the
simulation, the same timing the independent checker uses.

## Chapter 14 — Inventory, storage, failure response and traceability

### 14.1 First-expired-first-out allocation

A cold store holds lots with different remaining shelf lives. Orders have minimum shelf-life requirements: an export
buyer may need 7 days, a local market only 2. The **FEFO LP** ships lots so that:

- each lot reaches a customer with enough life left on arrival: SL − transit · RRS ≥ min_rem;
- old stock goes where it is still acceptable;
- stock that expires within the horizon and is not shipped counts as waste;
- unmet demand is penalised and reported.

```python
from quflow_marine.coldchain import allocate_inventory, allocate_storage, replenishment, mode_front
lots = {"OLD": {"store": "MBA-CS", "tonnes": 6, "sl_days": 4}, "NEW": {"store": "MBA-CS", "tonnes": 8, "sl_days": 11}}
orders = {"LOCAL": {"tonnes": 5, "min_rem_days": 2}, "EXPORT": {"tonnes": 7, "min_rem_days": 7}}
transit = {("MBA-CS", "LOCAL"): 0.2, ("MBA-CS", "EXPORT"): 1.5}
cost = {("MBA-CS", "LOCAL"): 30, ("MBA-CS", "EXPORT"): 120}
inv = allocate_inventory(lots, orders, transit, cost, 7, 800, 5000)
print({k: v for k, v in inv.items() if k not in ("model",)})
```

*Verified output (executed at build, 0.01s):*

```text
{'status': 'OPTIMAL', 'shipments_t': {'OLD→LOCAL': 5.0, 'NEW→EXPORT': 7.0}, 'unmet_t': {}, 'waste_t': {'OLD': 1.0}, 'cost': 1790.0, 'ineligible_pairs': ['OLD→EXPORT']}
```

The old lot cannot reach the export buyer with 7 days left, so it goes to the local market. The new lot covers the
export order. One tonne of the old lot has no buyer within its life, and the LP reports it as waste rather than
pretending it will sell.

### 14.2 Storage by temperature class

Frozen, superchilled, chilled and live products need rooms of their class. Some products may not share a room: raw and
ready-to-eat, or strong odours. The storage MILP minimises cost subject to:

- room capacity;
- temperature class;
- the incompatible pairs.

```python
prods = {"tuna loins": {"tonnes": 6, "temp_class": "frozen"}, "octopus": {"tonnes": 4, "temp_class": "frozen"},
         "snapper fresh": {"tonnes": 3, "temp_class": "chilled"}, "smoked kingfish": {"tonnes": 2, "temp_class": "chilled"}}
rooms = {"F1": {"temp_class": "frozen", "capacity_t": 8, "cost_per_t": 3}, "F2": {"temp_class": "frozen", "capacity_t": 8, "cost_per_t": 4},
         "C1": {"temp_class": "chilled", "capacity_t": 6, "cost_per_t": 5}, "C2": {"temp_class": "chilled", "capacity_t": 4, "cost_per_t": 6}}
st = allocate_storage(prods, rooms, incompatible=[("snapper fresh", "smoked kingfish")])
print(st)
```

*Verified output (executed at build, 0.00s):*

```text
{'status': 'OPTIMAL', 'assignment': {'tuna loins': 'F1', 'octopus': 'F2', 'snapper fresh': 'C1', 'smoked kingfish': 'C2'}, 'cost': 61.0, 'room_load_t': {'F1': 6, 'F2': 4, 'C1': 3, 'C2': 2}}
```

### 14.3 Replenishment with ageing stock

The replenishment LP is age-structured. It tracks stock by age, so fish bought today is age 0, and anything that
reaches the end of its shelf life is wasted. Landings limit what can be bought in each period. Profit is sales minus
purchases, holding and waste.

```python
landings = [10, 2, 0, 12, 1, 0, 9]
demand = [4, 5, 5, 4, 6, 5, 4]
for shelf in (2, 3, 4):
    rp = replenishment(landings, demand, shelf, price=2500, buy_cost=1200, hold_cost=40, waste_cost=300)
    print(f"shelf life {shelf} periods: fill rate {rp['fill_rate']:.0%}, waste {sum(rp['waste']):.1f} t, profit {rp['profit']:,.0f} | buys {[round(b, 1) for b in rp['buy']]}")
```

*Verified output (executed at build, 0.03s):*

```text
shelf life 2 periods: fill rate 79%, waste 0.0 t, profit 33,240 | buys [9.0, 2.0, 0.0, 10.0, 1.0, 0.0, 4.0]
shelf life 3 periods: fill rate 88%, waste 0.0 t, profit 36,900 | buys [10.0, 2.0, 0.0, 12.0, 1.0, 0.0, 4.0]
shelf life 4 periods: fill rate 88%, waste 0.0 t, profit 36,900 | buys [10.0, 2.0, 0.0, 12.0, 1.0, 0.0, 4.0]
```

Going from two to three periods of shelf life raises the fill rate from 79 % to 88 %, because more of the large landings
on days 1 and 4 can be held until they sell. A fourth period adds nothing here: the landings themselves are now the
limit. Extending shelf life, for example by superchilling or better packaging, pays exactly up to that point. This is a
quantified business case for cold-chain investment, and a warning against over-investing.

### 14.4 Transport modes

There is rarely a single best way to move fish. Air is fast but costly and energy-hungry; a reefer truck is the
opposite. `mode_front` keeps every Pareto-efficient mode and lists the dominated ones. Choosing among the efficient modes
is a business decision.

```python
modes = {"air (NBO)": {"hours": 10, "cost": 9.5, "energy_kwh": 950, "spoilage_t": 0.05},
         "reefer truck": {"hours": 30, "cost": 2.2, "energy_kwh": 160, "spoilage_t": 0.30},
         "reefer container by sea": {"hours": 240, "cost": 1.1, "energy_kwh": 210, "spoilage_t": 0.60},
         "uninsulated truck + ice": {"hours": 32, "cost": 2.4, "energy_kwh": 170, "spoilage_t": 0.90}}
print(mode_front(modes))
```

*Verified output (executed at build, 0.00s):*

```text
{'pareto': ['air (NBO)', 'reefer truck', 'reefer container by sea'], 'dominated': ['uninsulated truck + ice'], 'note': "every Pareto option is a defensible choice; the trade-off is the business's decision"}
```

### 14.5 When the refrigeration fails

An unrefrigerated load warms according to **Newton's law of cooling**:

  T(t) = T_a + (T₀ − T_a) e^(−t/τ)

where T_a is the ambient temperature and τ is the load's thermal time constant (mass, packaging, insulation). The time
until the critical temperature is

  t* = −τ ln((T_crit − T_a)/(T₀ − T_a))

`failure_response` keeps only the alternatives that can be reached before t* and have room, and recommends the cheapest
of them. If none qualifies, it says so and lists the fallback measures.

```python
for tau in (4, 9, 20):
    print(f"τ = {tau:>2} h: reaches 4 °C after {warm_up_time(0, 31, 4, tau):.2f} h; temperature after 2 h {temperature_at(2, 0, 31, tau):.2f} °C")
opts = [{"id": "MBA-CS", "travel_h": 0.8, "free_t": 20, "cost_per_t": 40}, {"id": "KILIFI-CS", "travel_h": 2.5, "free_t": 10, "cost_per_t": 25},
        {"id": "reefer truck swap", "travel_h": 1.5, "free_t": 4, "cost_per_t": 15}]
fr = failure_response(0.0, 31.0, 4.0, 9.0, 6, opts)
print(f"time to critical {fr['time_to_critical_h']:.2f} h → recommended {fr['recommended']}")
for o in fr["options"]:
    print(f"   {o['id']:<18} feasible {o['feasible']!s:<5} arrival temp {o['arrival_temp_c']:.2f} °C {o['reasons']}")
print("no store in reach:", failure_response(0.0, 31.0, 4.0, 2.0, 6, opts)["fallback"])
```

*Verified output (executed at build, 0.00s):*

```text
τ =  4 h: reaches 4 °C after 0.55 h; temperature after 2 h 12.20 °C
τ =  9 h: reaches 4 °C after 1.24 h; temperature after 2 h 6.18 °C
τ = 20 h: reaches 4 °C after 2.76 h; temperature after 2 h 2.95 °C
time to critical 1.24 h → recommended MBA-CS
   MBA-CS             feasible True  arrival temp 2.64 °C []
   KILIFI-CS          feasible False arrival temp 7.52 °C ['arrives after 1.2 h']
   reefer truck swap  feasible False arrival temp 4.76 °C ['arrives after 1.2 h', 'only 4 t free']
no store in reach: no option reaches safety in time: split the load, use ice/dry-ice, or hold for inspection
```

### 14.6 Traceability

Traceability regulations and market rules require proof of origin and handling. One example is the US Food Safety
Modernization Act's food traceability rule, with its Critical Tracking Events and Key Data Elements. Another is catch
documentation against IUU fishing.

`TraceLedger` records events in a SHA-256 hash chain and enforces four rules:

- every **catch** event names the vessel and the authorised catch area;
- **processing** must list its input lots, and cannot output more than input × yield (mass balance);
- **shipping** cannot ship more than the lot holds;
- any edit to a recorded event breaks the chain, and `verify` finds it.

```python
from quflow_marine.coldchain import TraceEvent, TraceLedger
from quflow_marine.exceptions import ValidationError
L = TraceLedger()
L.record(TraceEvent("catch", "C-FV1-0612", "snapper", 1200, "FA2", "2026-06-12T05:40", "FV1", kde={"vessel": "FV1", "catch_area": "FA2", "gear": "longline"}))
L.record(TraceEvent("catch", "C-FV4-0612", "snapper", 800, "FA5", "2026-06-12T06:10", "FV4", kde={"vessel": "FV4", "catch_area": "FA5", "gear": "trap"}))
L.record(TraceEvent("landing", "C-FV1-0612", "snapper", 1200, "MBA", "2026-06-12T11:00", "FV1"))
L.record(TraceEvent("processing", "FIL-0612", "snapper", 900, "MBA plant", "2026-06-12T15:00", "Pwani Fillets (demo)", ["C-FV1-0612", "C-FV4-0612"]), max_yield=0.5)
L.record(TraceEvent("shipping", "FIL-0612", "snapper", 600, "MBA-CS", "2026-06-13T02:00", "Pwani Fillets (demo)"))
L.record(TraceEvent("receiving", "FIL-0612", "snapper", 600, "NBO", "2026-06-13T10:00", "Nairobi Retailer (demo)"))
print("trace back:", L.trace_back("FIL-0612"))
print("trace forward from FV4's catch:", L.trace_forward("C-FV4-0612"))
print("verify:", L.verify())
try:
    L.record(TraceEvent("processing", "FIL-0613", "snapper", 2500, "MBA plant", "2026-06-13T15:00", "Pwani Fillets (demo)", ["C-FV1-0612"]), max_yield=0.5)
except ValidationError as e:
    print("refused:", e)
L.events[0].quantity_kg = 2000      # someone edits the catch weight
print("after an edit:", L.verify())
```

*Verified output (executed at build, 0.00s):*

```text
trace back: {'lots': ['C-FV1-0612', 'C-FV4-0612', 'FIL-0612'], 'origins': [{'lot': 'C-FV4-0612', 'vessel': 'FV4', 'catch_area': 'FA5', 'time': '2026-06-12T06:10'}, {'lot': 'C-FV1-0612', 'vessel': 'FV1', 'catch_area': 'FA2', 'time': '2026-06-12T05:40'}]}
trace forward from FV4's catch: {'lots': ['C-FV4-0612', 'FIL-0612'], 'receivers': ['Nairobi Retailer (demo)']}
verify: {'intact': True, 'first_bad': None, 'events': 6}
refused: mass balance: 2500 kg out of 1200 kg in × yield 0.5
after an edit: {'intact': False, 'first_bad': 0}
```

**Labs:** use cases 13–14 compute RRS and shelf life by hand, integrate degree-hours exactly, derive quality windows,
verify route arrivals by simulation, follow FEFO decisions, compute warm-up times, and break and verify the hash chain.


---

# Part 7 — Marine resources and the ocean environment (§3.6)

## Chapter 15 — Marine protected areas and reserve design

### 15.1 Reserve selection

Designating a marine protected area (MPA) is a legal act by the marine authority, after consultation. QUFlow's role is
narrower and still valuable: it proposes **candidate configurations** that meet conservation targets at least cost, so
the consultation starts from efficient options instead of arbitrary lines on a map.

The problem is set out in planning units (grid cells). Each unit has a cost (usually fishing income forgone), a
perimeter, and amounts of conservation features such as coral area, seagrass and turtle nesting records. The MILP, in
Marxan style:

  min Σ cᵢ xᵢ + BLM · (Σ pᵢ xᵢ − 2 Σ ℓᵢⱼ zᵢⱼ)
  s.t. Σᵢ aᵢf xᵢ ≥ T_f for every feature f;  zᵢⱼ ≤ xᵢ, zᵢⱼ ≤ xⱼ;  locked-in units xᵢ = 1;  locked-out units xᵢ = 0

where zᵢⱼ = 1 when both neighbours are protected. Their shared edge is then inside the reserve, not on its boundary, and
is subtracted twice because it appears in both units' perimeters. The **boundary length modifier** (BLM) prices
fragmentation:

- BLM = 0 gives the cheapest set of units, wherever they lie;
- a larger BLM gives a more compact reserve, which is easier to enforce, better for connectivity, and costs more.

```python
from quflow_marine import demo
from quflow_marine.marine import reserve_model, select_reserve, reserve_greedy, conservation_front, spillover_scenarios
import numpy as np
rng = np.random.default_rng(36)
grid = [(r, c) for r in range(3) for c in range(4)]
units = {f"U{r}{c}": {"cost": int(rng.integers(2, 9)), "perimeter": 4,
                      "features": {"coral": int(rng.integers(0, 4)), "seagrass": int(rng.integers(0, 3)), "turtle": int(rng.random() < 0.3)}}
         for r, c in grid}
boundary = {}
for r, c in grid:
    if c < 3: boundary[(f"U{r}{c}", f"U{r}{c + 1}")] = 1
    if r < 2: boundary[(f"U{r}{c}", f"U{r + 1}{c}")] = 1
targets = {"coral": 10, "seagrass": 6, "turtle": 2}
print("units (cost | coral, seagrass, turtle):")
for r in range(3):
    print("   " + "  ".join(f"U{r}{c}: {units[f'U{r}{c}']['cost']} | {units[f'U{r}{c}']['features']['coral']},{units[f'U{r}{c}']['features']['seagrass']},{units[f'U{r}{c}']['features']['turtle']}" for c in range(4)))
for blm in (0.0, 0.5, 1.5, 4.0):
    s = select_reserve(units, targets, boundary, blm=blm)
    print(f"BLM {blm:>3}: {s['status']} cost {s['cost']:>3} perimeter {s['perimeter']:>4.0f} selected {s['selected']}")
g = reserve_greedy(units, targets)
print(f"greedy (cost-effectiveness): {g['status']} cost {g['cost']} selected {g['selected']}")
print(select_reserve(units, targets)["authority"])
```

*Verified output (executed at build, 0.18s):*

```text
units (cost | coral, seagrass, turtle):
   U00: 4 | 0,1,0  U01: 4 | 3,1,0  U02: 5 | 2,2,0  U03: 5 | 0,0,1
   U10: 7 | 1,0,0  U11: 4 | 3,2,1  U12: 4 | 1,0,0  U13: 3 | 2,0,0
   U20: 7 | 3,2,1  U21: 6 | 1,1,0  U22: 6 | 1,1,0  U23: 4 | 0,0,1
BLM 0.0: OPTIMAL cost  19 perimeter   16 selected ['U02', 'U11', 'U13', 'U20']
BLM 0.5: OPTIMAL cost  20 perimeter   12 selected ['U01', 'U02', 'U11', 'U20']
BLM 1.5: OPTIMAL cost  21 perimeter   10 selected ['U01', 'U11', 'U20', 'U21']
BLM 4.0: OPTIMAL cost  21 perimeter   10 selected ['U01', 'U11', 'U20', 'U21']
greedy (cost-effectiveness): FEASIBLE cost 20 selected ['U01', 'U02', 'U11', 'U20']
candidate configuration for the marine authority's consultation; designation is a legal act outside QUFlow
```

Read the rows as a menu for consultation:

- **BLM 0:** the cheapest reserve costs 19. It is four isolated cells (U02, U11, U13, U20), so no edges are shared and the
  perimeter is 4 × 4 = 16, which is hard to patrol.
- **BLM 0.5:** for one more unit of cost, the perimeter drops to 12.
- **BLM 1.5:** for two more units of cost (21), the perimeter drops to 10, a connected block U01–U11–U21–U20 with three
  shared edges (16 − 2·3 = 10).
- **BLM 4:** the reserve is unchanged, because the block is already as compact as these targets allow.

The cost-effectiveness greedy reaches cost 20. That is feasible but 1 above the proven optimum, which is money or habitat
lost for no reason. HiGHS gives the proof.

Existing MPAs can be **locked in**, and ports or shipping lanes **locked out**. If the locks make the targets
unreachable, the answer is INFEASIBLE with the reason. It never silently selects a locked-out unit.

Below, locking in U00 (an existing MPA with little feature value) and locking out U12 and U13 (a port approach) raises
the cost from 20 to 24 at the same BLM. That difference is the **price of the locks**, a number worth putting in front of
the consultation. The second call shows a target larger than all the coral there is: INFEASIBLE, with the arithmetic.

```python
print(select_reserve(units, targets, boundary, blm=0.5, locked_in=["U00"], locked_out=["U12", "U13"]))
print(select_reserve(units, {"coral": 99}))
```

*Verified output (executed at build, 0.04s):*

```text
{'status': 'OPTIMAL', 'selected': ['U00', 'U01', 'U02', 'U11', 'U20'], 'cost': 24, 'perimeter': 14, 'objective': 31.0, 'features_protected': {'coral': 11, 'seagrass': 8, 'turtle': 2}, 'targets_met': True, 'authority': "candidate configuration for the marine authority's consultation; designation is a legal act outside QUFlow"}
{'status': 'INFEASIBLE', 'proof': 'target for coral (99) exceeds the total available (17)'}
```

### 15.2 Conservation versus economic use

How much conservation value can be protected for a given amount of income forgone? `conservation_front` maximises
protected value subject to income forgone ≤ ε, and sweeps ε to trace the efficient frontier. Every point on it is
efficient: more protection costs more income. Choosing a point is a political decision.

The front is concave: the first 4 units of income forgone buy 13 units of conservation value (U11 holds coral, seagrass
and turtles), but the last 30 units buy only 15. The best-value cells are protected first.

```python
cv = {u: {"conservation": d["features"]["coral"] * 2 + d["features"]["seagrass"] + 5 * d["features"]["turtle"], "forgone": d["cost"]} for u, d in units.items()}
for row in conservation_front(cv, [5, 10, 15, 20, 30, 60]):
    print(f"income forgone ≤ {row['eps']:>2}: conservation value {row['conservation']:>5.0f} (forgone {row['forgone']:>2}) {row['selected']}")
```

*Verified output (executed at build, 0.25s):*

```text
income forgone ≤  5: conservation value    13 (forgone  4) ['U11']
income forgone ≤ 10: conservation value    20 (forgone  8) ['U01', 'U11']
income forgone ≤ 15: conservation value    33 (forgone 15) ['U01', 'U11', 'U20']
income forgone ≤ 20: conservation value    39 (forgone 20) ['U01', 'U02', 'U11', 'U20']
income forgone ≤ 30: conservation value    49 (forgone 29) ['U01', 'U02', 'U03', 'U11', 'U20', 'U23']
income forgone ≤ 60: conservation value    64 (forgone 59) ['U00', 'U01', 'U02', 'U03', 'U10', 'U11', 'U12', 'U13', 'U20', 'U21', 'U22', 'U23']
```

### 15.3 Spillover: a what-if model, not a prediction

Do reserves help fisheries? Fish that grow inside a reserve can "spill over" into fished waters. A two-patch logistic
model, driven by an external assessment, compares strategies:

- the share of the stock's habitat protected;
- the fishing rate outside;
- the rate at which fish move between the patches.

It is a **what-if** model and needs a stock assessment. Real spillover depends on species mobility, habitat and
compliance. QUFlow says so in its output.

```python
A = demo.fishing()["assessment"]
for F in (0.15, 0.30):
    sp = spillover_scenarios(A, [0.0, 0.1, 0.2, 0.3, 0.4], F, m=0.1, years=25)
    print(f"fishing rate F = {F}:")
    for rho, row in sp["scenarios"].items():
        print(f"   reserve share {rho:.0%}: final depletion {row['final_depletion']:.2f}, mean catch {row['mean_catch_t']:6.1f} t/yr, last-5-year catch {row['last5_catch_t']:6.1f} t/yr")
print(sp["statement"], "| basis:", sp["basis"])
```

*Verified output (executed at build, 0.00s):*

```text
fishing rate F = 0.15:
   reserve share 0%: final depletion 0.57, mean catch  715.7 t/yr, last-5-year catch  768.6 t/yr
   reserve share 10%: final depletion 0.62, mean catch  658.6 t/yr, last-5-year catch  712.5 t/yr
   reserve share 20%: final depletion 0.67, mean catch  599.9 t/yr, last-5-year catch  653.4 t/yr
   reserve share 30%: final depletion 0.71, mean catch  539.3 t/yr, last-5-year catch  591.2 t/yr
   reserve share 40%: final depletion 0.76, mean catch  476.5 t/yr, last-5-year catch  525.4 t/yr
fishing rate F = 0.3:
   reserve share 0%: final depletion 0.17, mean catch  639.6 t/yr, last-5-year catch  482.1 t/yr
   reserve share 10%: final depletion 0.29, mean catch  645.9 t/yr, last-5-year catch  559.8 t/yr
   reserve share 20%: final depletion 0.39, mean catch  638.7 t/yr, last-5-year catch  603.7 t/yr
   reserve share 30%: final depletion 0.48, mean catch  618.6 t/yr, last-5-year catch  618.9 t/yr
   reserve share 40%: final depletion 0.56, mean catch  585.8 t/yr, last-5-year catch  609.3 t/yr
what-if comparison of strategies; not a prediction of the ecosystem | basis: Demo Fisheries Research Body (synthetic) 2025
```

The model's answer depends on how hard the area outside is fished:

- **Moderate fishing:** a reserve mostly costs catch.
- **Heavy fishing:** a reserve protects the stock, and the long-run catch can be higher with a reserve than without.

Spillover is a real but conditional effect, and the model makes its conditions explicit.

## Chapter 16 — Monitoring, response, spills and infrastructure

### 16.1 Where to put sensors

An ocean monitoring network has a budget of k buoys or stations. Each covers the demand points within a radius, weighted
by monitoring priority such as reef health, outfalls and fishing grounds. This is the **maximal covering** problem.
HiGHS solves it exactly.

The greedy algorithm repeatedly adds the site with the largest marginal coverage. Coverage is submodular, which
guarantees the greedy at least 1 − 1/e ≈ 63 % of the optimum. In practice it does far better, but not always optimally.

```python
from quflow_marine.marine import place_sensors, greedy_cover, allocate_patrols, assign_response, spill_track, spill_arrivals, deploy_booms, plan_infrastructure, plan_expedition, recommendation
rng = np.random.default_rng(16)
points = [(-4.6 + 2.4 * rng.random(), 39.3 + 1.7 * rng.random()) for _ in range(40)]
weights = [float(w) for w in rng.integers(1, 6, 40)]
sites = [(-4.5 + 0.4 * i, 39.5 + 0.35 * j) for i in range(6) for j in range(4)]
for k in (2, 3, 4, 6):
    ex = place_sensors(points, weights, sites, 20, k)
    gr = greedy_cover(points, weights, sites, 20, k)
    print(f"k = {k}: exact covers {ex['covered_weight']:.0f} ({ex['coverage_share']:.0%}) | greedy {gr['covered_weight']:.0f} ({gr['coverage_share']:.0%}) → greedy/exact = {gr['covered_weight'] / ex['covered_weight']:.3f}")
```

*Verified output (executed at build, 0.31s):*

```text
k = 2: exact covers 39 (35%) | greedy 39 (35%) → greedy/exact = 1.000
k = 3: exact covers 56 (50%) | greedy 51 (45%) → greedy/exact = 0.911
k = 4: exact covers 68 (60%) | greedy 63 (56%) → greedy/exact = 0.926
k = 6: exact covers 84 (74%) | greedy 84 (74%) → greedy/exact = 1.000
```

Here the greedy matches the optimum at k = 2 and k = 6, but at k = 3 it reaches 91 % and at k = 4 it reaches 93 %. Locally
best choices do not add up to the best set. That is well above the 63 % guarantee, and still 5 units of
priority-weighted coverage short of what an exact solver finds for free at this size.

### 16.2 Patrols and incident response

Patrol vessels have limited endurance. Their transit to a zone eats into their time on station, and each zone needs only
so many patrol hours. The MILP maximises risk-weighted coverage.

```python
vessels = {"PV-1": 72, "PV-2": 48}
zones = {"MPA-A": {"risk": 5, "need_h": 40}, "CLOSE-B": {"risk": 3, "need_h": 30}, "offshore": {"risk": 2, "need_h": 60}}
transit = {("PV-1", "MPA-A"): 4, ("PV-1", "CLOSE-B"): 2, ("PV-1", "offshore"): 8, ("PV-2", "MPA-A"): 3, ("PV-2", "CLOSE-B"): 5, ("PV-2", "offshore"): 6}
pa = allocate_patrols(vessels, zones, transit)
print(pa["status"], {k: round(v, 1) for k, v in pa["hours"].items()}, "| coverage", {z: f"{c:.0%}" for z, c in pa["coverage"].items()}, f"| risk covered {pa['risk_covered']:.0f} of {pa['max_risk']:.0f}")
inc = {"oil sheen": {"pos": (-4.10, 39.75), "severity": 3, "needs": "skimmer"}, "drifting net": {"pos": (-3.40, 40.30), "severity": 2, "needs": "tow"},
       "fire": {"pos": (-4.00, 39.70), "severity": 5, "needs": "firefighting"}}
assets = {"KPA tug (demo)": {"pos": (-4.06, 39.67), "speed_kn": 12, "capabilities": ["tow", "firefighting"]},
          "skimmer vessel (demo)": {"pos": (-4.65, 39.38), "speed_kn": 9, "capabilities": ["skimmer", "tow"]}}
ar = assign_response(inc, assets)
print(ar["status"], ar["assignment"], "| unserved", ar["unserved"], "|", ar["authority"])
```

*Verified output (executed at build, 0.25s):*

```text
OPTIMAL {('PV-1', 'CLOSE-B'): 30.0, ('PV-1', 'offshore'): 22.0, ('PV-2', 'MPA-A'): 40.0} | coverage {'MPA-A': '100%', 'CLOSE-B': '100%', 'offshore': '37%'} | risk covered 334 of 410
PARTIAL {'KPA tug (demo)': 'fire', 'skimmer vessel (demo)': 'oil sheen'} | unserved ['drifting net'] | the national maritime authority commands the response under its oil spill contingency plan
```

The patrols are proven optimal:

- PV-2, nearest to the highest-risk zone, covers MPA-A fully (40 h).
- PV-1 covers CLOSE-B fully (30 h) and spends its remaining 22 h offshore.
- Transit is charged as a round trip. PV-1 uses all 72 h (30 + 22 on station plus 2·2 + 2·8 in transit). PV-2 uses
  40 + 2·3 = 46 of its 48 h, and the 2 h left would not even cover its 12 h round trip offshore.
- The offshore zone is only 37 % covered. That is a **capacity** finding (92 h on station against 130 h needed), not a
  solver failure.

The response problem has three incidents and two assets. Only the tug can fight fires, and the fire has the highest
severity, so the tug goes to the fire and the skimmer to the oil sheen. The drifting net is reported as **unserved**,
with status PARTIAL, not quietly dropped.

### 16.3 Oil spills: where will the oil go, and can the booms get there first?

**Trajectory.** Surface oil drifts with the current plus about 3 % of the wind speed, the conventional wind drift
factor. The slick also shrinks as oil evaporates and disperses. `spill_arrivals` runs several wind scenarios and reports,
for each sensitive site, the first hour oil comes within its radius. The **earliest** arrival over the scenarios is the
planning value: plan for the worst plausible case.

**Booms.** Each boom kit has a base, a speed, a deployment time and a length. A site is protected only by boom that
**arrives before the oil**. The MILP maximises protected sensitivity. HiGHS proves the optimum, and unprotected sites
are listed.

```python
start = (-4.30, 39.95)
sites_s = {"coral garden": {"pos": (-4.45, 39.75), "radius_nm": 3, "boom_m": 800, "sensitivity": 5},
           "mangrove creek": {"pos": (-4.55, 39.55), "radius_nm": 2, "boom_m": 600, "sensitivity": 4},
           "tourist beach": {"pos": (-4.20, 39.65), "radius_nm": 2, "boom_m": 500, "sensitivity": 2}}
arr = spill_arrivals(start, 72, (-0.3, -0.25), {"calm": (0, 0), "SE trade": (-8, 6), "NE monsoon": (-6, -8)}, sites_s)
for sc, row in arr["by_scenario"].items():
    print(f"wind {sc:<11} first arrival (h): {row}")
print("planning value (earliest):", arr["earliest_h"], "|", arr["note"])
kits = {"K-MBA-1": {"length_m": 400, "pos": (-4.06, 39.67), "speed_kn": 10, "deploy_h": 2},
        "K-MBA-2": {"length_m": 400, "pos": (-4.06, 39.67), "speed_kn": 10, "deploy_h": 2},
        "K-SHIM": {"length_m": 500, "pos": (-4.65, 39.38), "speed_kn": 8, "deploy_h": 3}}
plan = deploy_booms(kits, sites_s, arr["earliest_h"])
print(plan)
```

*Verified output (executed at build, 0.01s):*

```text
wind calm        first arrival (h): {'coral garden': 31, 'mangrove creek': None, 'tourist beach': None}
wind SE trade    first arrival (h): {'coral garden': None, 'mangrove creek': None, 'tourist beach': None}
wind NE monsoon  first arrival (h): {'coral garden': 19, 'mangrove creek': None, 'tourist beach': None}
planning value (earliest): {'coral garden': 19, 'mangrove creek': None, 'tourist beach': None} | drift model: current + 3 % wind; a screening tool, not an operational spill model (use the authority's model)
{'status': 'OPTIMAL', 'assignment': {'K-MBA-1': 'coral garden', 'K-MBA-2': 'coral garden', 'K-SHIM': 'coral garden'}, 'protection': {'coral garden': 1.0}, 'fully_protected': ['coral garden'], 'unprotected': [], 'protected_sensitivity': 5.0, 'not_threatened': ['mangrove creek', 'tourist beach']}
```

The scenarios disagree. Under the SE trade wind nothing is reached within 72 h. With a calm sea the coral garden is
reached at hour 31, and under the NE monsoon at hour 19. The plan therefore uses **19 h**, the worst case.

Only the coral garden is threatened, so all three kits (1,300 m) go there to cover its 800 m of boom. All three arrive
before hour 19. The Mombasa kits are 23.9 nm away at 10 kn plus 2 h to deploy, about 4.4 h. The Shimoni kit is 25.2 nm
away at 8 kn plus 3 h, about 6.1 h. The mangrove creek and the beach are
listed as **not threatened** under these scenarios, which is a statement about the scenarios and not a guarantee.

### 16.4 Infrastructure and expeditions

**Infrastructure.** Coastal projects such as jetties, aquaculture parks, cable landings and breakwaters compete for a
budget. Projects inside protected or restricted zones are **excluded unless a permit is recorded**, and some pairs are
mutually exclusive. The problem is a knapsack MILP.

```python
projects = {"fish landing jetty": {"pos": (-3.20, 40.10), "cost": 4.0, "benefit": 9},
            "seaweed park": {"pos": (-4.60, 39.40), "cost": 2.0, "benefit": 5},
            "eco-lodge pier": {"pos": (-3.30, 40.50), "cost": 1.5, "benefit": 6},        # inside MPA-A
            "breakwater": {"pos": (-4.05, 39.70), "cost": 5.0, "benefit": 8},
            "cable landing": {"pos": (-4.10, 39.75), "cost": 3.0, "benefit": 7}}
for permits in ((), ("eco-lodge pier",)):
    ip = plan_infrastructure(projects, 9.0, demo.zones(), permits=permits, exclusive=[("breakwater", "cable landing")])
    print(f"permits {list(permits)}: {ip['status']} selected {ip['selected']} benefit {ip['benefit']} cost {ip['cost']} excluded {ip['excluded']}")
```

*Verified output (executed at build, 0.09s):*

```text
permits []: OPTIMAL selected ['cable landing', 'fish landing jetty', 'seaweed park'] benefit 21.0 cost 9.0 excluded {'eco-lodge pier': "inside ['MPA-A'] without a recorded permit"}
permits ['eco-lodge pier']: OPTIMAL selected ['cable landing', 'eco-lodge pier', 'fish landing jetty'] benefit 22.0 cost 8.5 excluded {}
```

Without a permit, the eco-lodge pier inside MPA-A is excluded and the reason is named. Recording the permit makes it
eligible, and it displaces the seaweed park: benefit 22 against 21, at a lower cost. The breakwater and the cable landing
are mutually exclusive, so the cable landing (better benefit per cost) wins in both cases.

**Expeditions.** A research vessel has a few days at sea and room for only k equipment kits (CTD, grabs, ROV). Each
station has a science score, a sampling time, a time window and a required kit. `plan_expedition` loops over every kit
combination and, for each, finds the best station route with the reused exact orienteering DP. The best combination
wins. The search is exhaustive over a small set, so the result is exact.

```python
stations = {"S1 reef": {"pos": (-4.40, 39.80), "score": 8, "hours": 4, "window": (0, 72), "kit": "ROV"},
            "S2 canyon": {"pos": (-4.80, 40.20), "score": 10, "hours": 6, "window": (12, 48), "kit": "CTD"},
            "S3 seagrass": {"pos": (-4.60, 39.50), "score": 5, "hours": 3, "window": (0, 72), "kit": "grab"},
            "S4 upwelling": {"pos": (-3.90, 40.40), "score": 7, "hours": 5, "window": (0, 72), "kit": "CTD"},
            "S5 wreck": {"pos": (-4.20, 39.90), "score": 6, "hours": 4, "window": (24, 60), "kit": "ROV"}}
for kits_k in (1, 2, 3):
    ep = plan_expedition((-4.06, 39.67), stations, 10, 2.0, kits_k)
    print(f"{kits_k} kit(s): {ep['kits']} route {ep['route']} score {ep['score']} | {ep['combinations_tried']} combinations | {ep['proof']}")
```

*Verified output (executed at build, 0.01s):*

```text
1 kit(s): ['CTD'] route ['S4 upwelling', 'S2 canyon'] score 17.0 | 3 combinations | exhaustive over kit combinations × exact orienteering DP
2 kit(s): ['CTD', 'ROV'] route ['S4 upwelling', 'S2 canyon', 'S1 reef', 'S5 wreck'] score 31.0 | 6 combinations | exhaustive over kit combinations × exact orienteering DP
3 kit(s): ['CTD', 'ROV', 'grab'] route ['S1 reef', 'S3 seagrass', 'S2 canyon', 'S4 upwelling', 'S5 wreck'] score 36.0 | 7 combinations | exhaustive over kit combinations × exact orienteering DP
```

Each extra kit is worth something:

- **One kit:** CTD only, giving the two CTD stations (score 17).
- **Two kits:** CTD and ROV, which adds the reef and the wreck (score 31).
- **Three kits:** score 36. The route is re-ordered completely, which a "just append a station" heuristic would never
  do. Every station now fits within its time window.

The number of combinations tried (3, then 6, then 7) is exactly the count of non-empty kit subsets of size ≤ k, which
shows the search was exhaustive.

### 16.5 Decision support with evidence tiers

A marine recommendation mixes three kinds of statement:

- **observations:** a survey found 40 % coral cover;
- **models:** a validated drift model, or an unvalidated ecosystem model;
- **optimisation results:** this reserve configuration meets the targets at the least cost.

`recommendation` requires every statement to carry its evidence tier and source, and it groups the statements by tier.
It **refuses** to let an unvalidated ecosystem model be the basis for a decision.

```python
from quflow_marine.exceptions import ScientificBasisRequired
rec = recommendation("Which candidate MPA configuration should go to consultation?", [
    {"text": "coral cover 38–44 % in U00–U02 (2025 transects)", "evidence": "OBSERVED", "source": "demo reef survey"},
    {"text": "configuration BLM 1.5 meets all targets at the lowest cost for its compactness", "evidence": "OPTIMISED", "source": "quflow_marine.select_reserve"},
    {"text": "spillover may raise catches under heavy fishing", "evidence": "MODELLED (unvalidated)", "source": "two-patch what-if"}])
for tier, items in rec["by_evidence"].items():
    print(f"{tier:<24} {items}")
print(rec["output_type"], "|", rec["caveat"])
try:
    recommendation("Close U12?", [{"text": "closing U12 will double snapper", "evidence": "MODELLED (unvalidated)", "source": "ecosystem model X", "basis_for_decision": True}])
except ScientificBasisRequired as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
OBSERVED                 ['coral cover 38–44 % in U00–U02 (2025 transects)']
MODELLED (validated)     []
MODELLED (unvalidated)   ['spillover may raise catches under heavy fishing']
OPTIMISED                ['configuration BLM 1.5 meets all targets at the lowest cost for its compactness']
DECISION SUPPORT | optimisation results show the best deployment under the stated data and assumptions; they do not predict ecosystem responses. The marine authority decides.
refused: 'closing U12 will double snapper' rests on an unvalidated ecosystem model and cannot be a basis for the decision; validate the model against observations first
```

**Labs:** use cases 15–16 compute reserve perimeters by hand, compare BLM settings, trace the conservation front, check
the greedy coverage bound, integrate spill drift by hand, and verify boom arrival times.


---

# Part 8 — Quantum studies, validation, integrations and workflows (§4, §6, §8, §12)

## Chapter 17 — Quantum suitability, QUBO studies and validation

### 17.1 The suitability matrix: where quantum methods could even apply

The prompt asks for quantum annealing, gate-based algorithms, variational methods, QAOA, quantum-assisted, hybrid,
quantum simulation and quantum machine learning to be considered. Each is assessed against the 15 problem classes that
appear in maritime and fisheries work. Each cell in `quantum.SUITABILITY` is one of:

- **production:** use it in operations;
- **baseline:** a comparison reference;
- **research:** worth studying at small scale against an exact classical baseline;
- **not suitable:** a known polynomial or exact method makes quantum pointless.

In this release no cell is "production" for a quantum paradigm. That is the honest state of the field, not modesty.

```python
from quflow_marine.quantum import SUITABILITY, PARADIGMS, SELECTED_STUDIES, qubo_study, ground_selection_model
from collections import Counter
for cls in ("graph-based optimisation", "network flow optimisation", "scheduling and sequencing", "QUBO", "simulation and Monte Carlo", "robust optimisation"):
    row = SUITABILITY[cls]
    research = [p for p in PARADIGMS[1:] if row[p] == "research"]
    print(f"{cls:<27} classical: {row['classical']:<45} quantum research: {research or 'none'}\n{'':<27} why: {row['note']}")
counts = Counter(row[p] for row in SUITABILITY.values() for p in PARADIGMS[1:])
print("all cells:", dict(counts))
print("selected studies:", SELECTED_STUDIES)
```

*Verified output (executed at build, 0.00s):*

```text
graph-based optimisation    classical: Dijkstra, flows (production)                  quantum research: none
                            why: polynomial exact algorithms: no case for quantum
network flow optimisation   classical: network simplex (production)                  quantum research: none
                            why: totally unimodular LPs are solved exactly in polynomial time
scheduling and sequencing   classical: MILP, CP, dispatch rules                      quantum research: ['quantum annealing', 'gate-based', 'variational', 'QAOA', 'quantum-assisted', 'hybrid']
                            why: time-indexed binaries grow with the horizon
QUBO                        classical: exhaustive / MILP linearisation               quantum research: ['quantum annealing', 'gate-based', 'variational', 'QAOA', 'quantum-assisted', 'hybrid']
                            why: native form for annealers and QAOA
simulation and Monte Carlo  classical: Monte Carlo / DES (production)                quantum research: ['gate-based', 'quantum simulation']
                            why: quantum Monte Carlo speed-ups need fault tolerance
robust optimisation         classical: robust counterpart MILP                       quantum research: none
                            why: no quantum formulation with demonstrated value
all cells: {'research': 57, 'not suitable': 63}
selected studies: {'channel slot assignment': 'routing.slot_model', 'time-indexed berth allocation': 'port.time_indexed_model', 'reserve selection': 'marine.reserve_model', 'fishing-ground selection': 'ground_selection_model'}
```

The pattern is principled:

- **Shortest paths and network flows** have polynomial exact algorithms (Dijkstra, network simplex). Their LPs are totally
  unimodular, so the LP optimum is already integral. A quantum method has nothing to add.
- **Robust optimisation** has no quantum formulation with demonstrated value.
- **Combinatorial cores** are binary decisions with small integer coefficients, such as channel slots, time-indexed
  berths, reserve selection and ground selection. They map naturally to QUBO and are worth studying, at small scale,
  against a proven optimum.
- **Simulation** is quantum-relevant only through amplitude estimation, which needs fault-tolerant hardware. It is
  marked research for gate-based methods and quantum simulation, and not suitable elsewhere.

### 17.2 A QUBO study, end to end

`qubo_study(name, model)` takes any QUFlow binary MILP and does five things:

1. It converts the model to a QUBO with `milp_to_qubo`. Equality rows are squared, ≤ rows get binary slack, and the
   penalty P is computed to be **exact**, so the QUBO minimum equals the MILP optimum.
2. It solves the MILP exactly with HiGHS.
3. It solves the QUBO exhaustively when it is small (≤ 22 binaries), with simulated annealing, and with depth-1 QAOA on a
   statevector simulator (≤ 14 binaries).
4. It **decodes** every QUBO answer back to the MILP and **re-checks feasibility independently**.
5. It reports the gap to the proven optimum, the time taken, and a statement. That statement claims an advantage only
   when evidence is supplied, and the default is "no advantage claimed".

```python
values = {"G0": 10, "G1": 3, "G2": 4, "G3": 5, "G4": 4, "G5": 10}      # value of one trip's catch (integer units)
days = {"G0": 4, "G1": 3, "G2": 1, "G3": 1, "G4": 2, "G5": 2}
st = qubo_study("ground selection (6 grounds, 7 vessel-days)", ground_selection_model(values, days, 7), seed=0)
print(st["encoding"], "|", st["size"])
for r in st["results"]:
    extra = f" | feasible samples {r['feasible_sample_share']:.0%}, P(optimum) {r['p_optimal']:.4f}" if "p_optimal" in r else ""
    print(f"{r['method']:<40} objective {r['objective']:>5} feasible {r['feasible']} gap {r['gap']:.3f}{extra}")
print("hardware:", st["hardware_note"], "| advantage claimed:", st["advantage_claimed"])
print(st["statement"])
```

*Verified output (executed at build, 0.55s):*

```text
6 decision + 3 slack binaries; exact penalty P = 37 | {'binaries': 9, 'decision': 6, 'slack': 3, 'quadratic_terms': 36, 'density': 1.0, 'clique_embedding_estimate_qubits': 36}
HiGHS exact (production)                 objective  25.0 feasible True gap 0.000
exhaustive QUBO                          objective  25.0 feasible True gap 0.000
simulated annealing (quantum-inspired)   objective  25.0 feasible True gap 0.000
QAOA p=1 (statevector simulation)        objective  25.0 feasible True gap 0.000 | feasible samples 60%, P(optimum) 0.0018
hardware: classical simulation only; no QPU was used | advantage claimed: False
No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remains the production method.
```

What the study shows:

- **Encoding.** Six grounds need six decision binaries. The budget row "Σ days ≤ 7" needs 3 slack bits to represent
  0–7, so the QUBO has 9 binaries. Every pair interacts (density 1.0), so on hardware with sparse connectivity it would
  need a clique embedding of about 36 physical qubits. The size report states this explicitly, because the qubit count
  that hardware actually needs is usually far above the logical binary count.
- **Optimum.** The proven optimum is 25: G0 + G3 + G5 use exactly 7 days and give 10 + 5 + 10. Check it by hand; no
  other combination does better.
- **Simulated annealing** finds 25.
- **QAOA at depth 1** finds 25 as its best sample, but look at the diagnostics:
  - only about 60 % of its samples are feasible;
  - the probability of sampling the optimum is under 0.2 %.

  It "found" the optimum because 512 shots of a 9-qubit distribution are enough to stumble on it. That is not the same as
  QAOA solving the problem, and the course will not pretend it is.

### 17.3 Scientific validation (§8): the 14 items, with the outcome items computed

For each quantum-enabled application, `validation.VALIDATION` records the items §8 requires:

- the problem, its mathematical representation and its decision variables;
- the objective, and the hard and soft constraints;
- the classical baseline and the quantum formulation;
- why studying quantum is appropriate, and the expected limitations;
- the evaluation criteria, the reproducible dataset and the comparison method.

The last two items, **performance differences** and **where quantum gave no benefit**, are not written in advance.
`validation.run` computes them from a `Benchmark` over seeded instances.

```python
from quflow_marine import validation
rec = validation.VALIDATION["ground_selection"]
for k in ("formulation", "classical_baseline", "quantum_formulation", "why_quantum", "limitations"):
    print(f"{k:<20} {rec[k]}")
v = validation.run("ground_selection", sizes=(4, 6), seeds=(0, 1, 2))
print(f"\n{v['instances']} instances × seeds; outcome items computed from the benchmark:")
for m, d in v["record"]["differences"].items():
    print(f"   {m:<24} feasible {d['feasibility_rate']:.0%}  optimal {d['optimal_rate']:.0%}  mean gap {d['mean_gap']:.3f}  median {d['median_seconds'] * 1000:7.1f} ms  errors {d['errors']}")
for m, verdict in v["record"]["no_benefit"].items():
    print(f"   no_benefit[{m}]: {verdict}")
```

*Verified output (executed at build, 9.95s):*

```text
formulation          0/1 knapsack
classical_baseline   HiGHS (exact) and value-density greedy
quantum_formulation  QUBO with binary slack for the budget
why_quantum          the canonical constrained-selection QUBO, used widely in benchmarks
limitations          penalty tuning; slack bits grow with log(budget)

6 instances × seeds; outcome items computed from the benchmark:
   HiGHS exact              feasible 100%  optimal 100%  mean gap 0.000  median     5.7 ms  errors 0
   classical heuristic      feasible 100%  optimal 83%  mean gap 0.037  median     0.0 ms  errors 0
   simulated annealing      feasible 100%  optimal 100%  mean gap 0.000  median    82.2 ms  errors 0
   QAOA p=1 (simulated)     feasible 100%  optimal 83%  mean gap 0.030  median   220.0 ms  errors 0
   hybrid sample-and-fix    feasible 100%  optimal 100%  mean gap 0.000  median   191.2 ms  errors 0
   no_benefit[simulated annealing]: no demonstrated benefit over the classical exact baseline on these instances
   no_benefit[QAOA p=1 (simulated)]: no demonstrated benefit over the classical exact baseline on these instances
   no_benefit[hybrid sample-and-fix]: no demonstrated benefit over the classical exact baseline on these instances
```

The rows in this table are measured, not asserted:

- **HiGHS** is optimal on every instance.
- **The value-density greedy** is fastest by three orders of magnitude, and misses the optimum on about one instance in
  six.
- **Simulated annealing and the hybrid** match HiGHS on these tiny instances.
- **QAOA** at depth 1 misses the optimum on about one instance in six.
- **No quantum-style method beats the exact baseline**, and the verdicts say so. If a future instance family or hardware
  run changed that, the same code would report it, because the verdict is computed rather than written.

## Chapter 18 — Integrations, AIS and end-to-end workflows

### 18.1 The data-source register (§12)

Every data source the prompt lists is recorded with these items:

- its class: public, licensed, user-provided, simulated or unavailable;
- its source and ownership;
- how it is accessed and in what format;
- how often it is updated;
- how it is validated, and its quality risks;
- its security handling;
- the integration method.

Classification must be honest. A source with no connector in this release is **unavailable**. Calling `connect` on it
raises `IntegrationNotAvailable` with the reason. It never returns an empty or fake feed.

```python
from quflow_marine import integrations
from quflow_marine.exceptions import IntegrationNotAvailable
for cls, names in integrations.readiness().items():
    print(f"{cls:<14} {names}")
print(integrations.connect("cold-chain IoT sensors")["validation"])
for name in ("electronic navigation charts", "fishing vessel monitoring systems"):
    try:
        integrations.connect(name)
    except IntegrationNotAvailable as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
public         ['bathymetric datasets', 'marine environmental monitoring networks', 'maritime geographical datasets', 'wind, wave and current datasets']
licensed       ['AIS vessel tracking']
user-provided  ['cold-chain IoT sensors', 'fisheries stock assessments', 'fishing quotas and regulatory datasets', 'seafood traceability systems', 'vessel operational and engine data', 'weather and oceanographic information']
simulated      ['QUFlow synthetic datasets']
unavailable    ['electronic navigation charts', 'fishing vessel monitoring systems', 'port management information systems', 'terminal operating systems', 'transportation management systems', 'warehouse management systems']
monotonic time, plausible ranges, calibration date
refused: electronic navigation charts: no connector in this release (not implemented: lane depths are user-provided until a licensed ENC adapter exists)
refused: fishing vessel monitoring systems: no connector in this release (parse_positions() for data the authority releases; no live link)
```

Two refusals matter for Kenya in particular:

- **Electronic navigation charts are licensed and encrypted.** QUFlow therefore uses user-supplied lane depths and says
  so. This is why the routing chapter treats depth as data with a source.
- **Fishing VMS data is enforcement data** that only the fisheries authority can release. QUFlow can parse what the
  authority releases, but it does not pretend to have a live link.

### 18.2 AIS: decoding position reports, honestly

AIS class A position reports (message types 1–3) are 168-bit payloads, armoured into 6-bit ASCII inside NMEA
`!AIVDM` sentences with an XOR checksum. The decoder:

- verifies the checksum;
- refuses multi-fragment and non-position messages explicitly;
- maps the "not available" sentinels to `None`. Those sentinels are SOG 1023, longitude 181°, latitude 91°, COG 3600
  and heading 511.

A missing speed is a missing speed, never a zero.

```python
s = integrations.encode_ais(636012345, -4.07, 39.68, 12.3, cog_deg=211.5, heading=210)
print(s)
print(integrations.decode_ais(s))
print(integrations.decode_ais(integrations.encode_ais(636012345, -4.07, 39.68, None)))   # SOG not available
from quflow_marine.exceptions import ValidationError
body2 = s[1:s.index("*")].replace("AIVDM,1,1,", "AIVDM,2,1,")            # fragment 1 of 2, with a correct checksum
for bad in (s[:-2] + "00", "!" + body2 + "*" + integrations._checksum(body2)):
    try:
        integrations.decode_ais(bad)
    except ValidationError as e:
        print("rejected:", e)
```

*Verified output (executed at build, 0.00s):*

```text
!AIVDM,1,1,,A,19NS7>@P1s2ma01ubtt8@nT00000,0*32
{'type': 1, 'mmsi': 636012345, 'nav_status': 0, 'sog_kn': 12.3, 'lon': 39.68, 'lat': -4.07, 'cog_deg': 211.5, 'heading_deg': 210, 'second': 0, 'channel': 'A'}
{'type': 1, 'mmsi': 636012345, 'nav_status': 0, 'sog_kn': None, 'lon': 39.68, 'lat': -4.07, 'cog_deg': 0.0, 'heading_deg': None, 'second': 0, 'channel': 'A'}
rejected: checksum mismatch: computed 32, sentence has 00
rejected: multi-fragment messages are not supported by this decoder (position reports are single-fragment)
```

**VMS and AIS exports as CSV.** `parse_positions` validates each row and **reports** rejected rows with a reason. It
checks for:

- positions out of range;
- speeds out of range;
- time that does not increase;
- implausible jumps, where the speed implied by the distance from the previous accepted fix exceeds the maximum. This is
  the classic signature of a spoofed or corrupted fix.

It never drops a row silently. A missing column is an error for the whole file.

```python
csv_text = """vessel,t_h,lat,lon,sog_kn
FV1,0.0,-4.06,39.67,8
FV1,1.0,-4.00,39.75,9
FV1,2.0,-1.50,42.00,9
FV1,1.5,-3.95,39.80,9
FV1,3.0,-3.90,39.85,55
FV1,4.0,-3.85,39.90,8
FV2,0.0,-3.22,abc,6"""
pp = integrations.parse_positions(csv_text)
print("accepted", pp["accepted"])
for r in pp["rejected"]:
    print("   row", r["row"], "→", r["reason"])
try:
    integrations.parse_positions("vessel,t_h,lat\nFV1,0,-4")
except ValidationError as e:
    print("file rejected:", e)
lg = integrations.parse_logger("t_h,temp_c\n0,1.5\n1,1.8\n1,2.0\n2,85\n3,2.2")
print("logger:", lg)
```

*Verified output (executed at build, 0.00s):*

```text
accepted 4
   row 4 → implausible jump: implied 202 kn from the previous fix
   row 6 → speed out of range
   row 8 → unparseable: could not convert string to float: 'abc'
file rejected: position file is missing columns ['lon', 'sog_kn']
logger: {'series': [(0.0, 1.5), (1.0, 1.8), (3.0, 2.2)], 'rejected': [{'row': 4, 'reason': 'time not increasing'}, {'row': 5, 'reason': 'temperature 85.0 outside plausible range'}]}
```

Read the rejections:

- **Row 4** implies 202 kn from the previous fix: the boat "jumped" about 200 nm in an hour. This is the classic
  signature of a spoofed or corrupted fix.
- **Row 6** reports 55 kn.
- **Row 8** has an unparseable longitude.

Look carefully at row 5 (t = 1.5 h). It is **accepted**, even though its time is earlier than row 4's. Row 4 was
rejected, so the ordering and jump checks compare against the last **accepted** fix (row 3, t = 1.0 h). Against that
fix, row 5 is later in time and implies about 8.5 kn, which is plausible.

Had the parser compared against the previous raw row, one corrupt fix would have caused a second, valid fix to be
rejected as well. Errors would cascade. Row 7 is accepted for the same reason. The file yields 4 accepted fixes and 3
reported rejections. The logger parser applies the same discipline: a
repeated timestamp and an 85 °C reading are reported, not averaged in.

### 18.3 Workflow 1: route → berth → cold chain, integrated

§6 asks for integrated workflows, not isolated tools. `shipping_workflow` chains the steps for one reefer vessel:

1. **Routing** gives the distance and ETA.
2. **Berth allocation** schedules it with the other vessels.
3. **JIT** gives the arrival speed for the allocated slot.
4. **The berth end** becomes the cargo release time.
5. **Remaining shelf life** is computed at release.
6. **Cold-route planning** plans delivery to customers whose minimum-remaining-shelf-life rule now binds.

The workflow also runs the **isolated baseline**, the plan a cold-chain planner would make by assuming the ship berths on
arrival. The comparison shows what integration buys.

```python
from quflow_marine import workflows
D = demo.build(); fl = {v.id: v for v in D["fleet"]}
cc = D["cold_chain"]["customers"]
proofs = {}
for sl0 in (4.0, 4.4, 5.0):
    wf = workflows.shipping_workflow(D["network"], fl["PW-REEF"], "DAR", "MBA", 0.0, D["berths"], [fl["PW-GEN"]], {"PW-GEN": 2.0},
                                     {"PW-REEF": {"MB4": 8.8}, "PW-GEN": {"MB4": 20.0}}, {"sl0_days": sl0, "temp_c": 0.0}, cc)
    print(f"shelf life at loading {sl0} d: ETA {wf['eta_h']:.2f} h, berth {wf['berth']['berth']} {wf['berth']['start']:.1f}–{wf['berth']['end']:.1f} h "
          f"(wait {wf['berth_wait_h']:.2f} h), JIT fuel saved {wf['jit']['fuel_saved_t']:.2f} t")
    print(f"   integrated: shelf life at release {wf['integrated']['shelf_life_at_release_days']:.3f} d → cold chain {wf['integrated']['cold_chain_status']}"
          f" | isolated plan assumed {wf['isolated_baseline']['shelf_life_assumed_days']:.3f} d → {wf['isolated_baseline']['cold_chain_status']}")
    proofs[sl0] = wf["integrated"]["cold_chain"].get("proof")
print("integrated proof at 4.4 d:", proofs[4.4])
for a, what, b in wf["dataflow"]:
    print(f"   {a} --[{what}]--> {b}")
```

*Verified output (executed at build, 1.30s):*

```text
shelf life at loading 4.0 d: ETA 11.16 h, berth MB4 22.0–30.8 h (wait 10.84 h), JIT fuel saved 6.79 t
   integrated: shelf life at release 2.717 d → cold chain INFEASIBLE | isolated plan assumed 3.168 d → INFEASIBLE
shelf life at loading 4.4 d: ETA 11.16 h, berth MB4 22.0–30.8 h (wait 10.84 h), JIT fuel saved 6.79 t
   integrated: shelf life at release 3.117 d → cold chain INFEASIBLE | isolated plan assumed 3.568 d → OPTIMAL
shelf life at loading 5.0 d: ETA 11.16 h, berth MB4 22.0–30.8 h (wait 10.84 h), JIT fuel saved 6.79 t
   integrated: shelf life at release 3.717 d → cold chain OPTIMAL | isolated plan assumed 4.168 d → OPTIMAL
integrated proof at 4.4 d: customers [2]: shelf life runs out before their window opens; customers [1, 3] cannot be reached even directly from the depot before their quality deadline (direct times [2.0, 4.5] h > deadlines [1.944, 1.944] h)
   routing.route --[distance_nm]--> ETA
   ETA --[eta_h]--> port.allocate_berths
   port.allocate_berths --[berth start]--> port.jit_arrival
   port.allocate_berths --[berth end = cargo release]--> coldchain.remaining_shelf_life
   coldchain.remaining_shelf_life --[SL at release]--> coldchain.cold_routes
```

This is the whole argument for integration:

- **PW-GEN** arrives at hour 2 and occupies the only suitable berth (MB4) for 20 h.
- **The reefer** arrives at 11.16 h and waits 10.84 h. Two consequences follow:
  - JIT says to slow down and save 6.79 t of fuel, because waiting at anchor is waste;
  - the cargo is released at 30.8 h, not 19.96 h, so it has 10.84 h ≈ 0.45 days less shelf life.
- **With 4.4 days at loading:**
  - the isolated planner believes 3.57 days remain and plans a feasible delivery;
  - the integrated plan knows only 3.12 days remain. The trucks run at 2 °C, which uses up shelf life faster than 0 °C,
    so the 0.117-day margin above the customers' 3-day minimum is only 1.94 h on the road.
  - The proof names the failures:
    - customer 2's window does not open until hour 2;
    - customers 1 and 3 are 2.0 h and 4.5 h from the depot even on a direct trip.
  - The integrated plan is therefore **INFEASIBLE**, with arithmetic anyone can check.
- **With 4.0 days**, both plans fail.
- **With 5.0 days**, both succeed.

The integrated workflow catches the failure **before the ship arrives**, while there is still time to act: re-sequence
the berth, pre-book a faster truck, or divert the lot to a customer with a looser shelf-life rule.

### 18.4 Workflow 2: grounds → effort → compliance → cold store → sustainability

`fisheries_workflow` chains:

1. ground scores (closed areas removed, with reasons);
2. effort allocation within the authority's quotas;
3. a quota compliance check by the constraint engine;
4. landed lots into the cold-store inventory model;
5. the annualised catch of the assessed species into the stock-scenario model.

If no stock assessment is supplied, sustainability is reported as "NOT EVALUATED", never as fine.

```python
F = D["fishing"]
orders = {"NBO-HOTEL": {"tonnes": 4, "due_day": 3, "min_rem_days": 4}, "MBA-MKT": {"tonnes": 6, "due_day": 2, "min_rem_days": 2}}
fw = workflows.fisheries_workflow(F["vessels"], F["areas"], 12, F["price"], F["catchability"], F["quotas"], F["quota_authority"], F["quota_reference"],
                                  F["assessment"], "snapper", 20, D["cold_chain"]["stores"], orders,
                                  {("MBA-CS", "NBO-HOTEL"): 1, ("MBA-CS", "MBA-MKT"): 0}, {("MBA-CS", "NBO-HOTEL"): 80, ("MBA-CS", "MBA-MKT"): 10}, zones=F["zones"])
print("open grounds (best first):", [(g["area"], g["value_per_day"]) for g in fw["grounds"]])
print("closed:", fw["closed"])
print("catch per trip (t):", {k: round(v, 2) for k, v in fw["effort"]["catch_t"].items()}, "| quotas", F["quotas"], "| compliance", fw["compliance"])
print("cold store:", fw["cold_chain"]["status"], fw["cold_chain"]["shipments_t"], "unmet", fw["cold_chain"]["unmet_t"])
sus = fw["sustainability"]
print(f"annualised snapper {fw['annualised_catch_t']:.0f} t/yr →", sus["scenarios"]["planned"], "| B_lim", sus["B_lim_t"], "t |", sus["statement"])
nos = workflows.fisheries_workflow(F["vessels"], F["areas"], 12, F["price"], F["catchability"], F["quotas"], F["quota_authority"], F["quota_reference"],
                                   None, "snapper", 20, D["cold_chain"]["stores"], orders,
                                   {("MBA-CS", "NBO-HOTEL"): 1, ("MBA-CS", "MBA-MKT"): 0}, {("MBA-CS", "NBO-HOTEL"): 80, ("MBA-CS", "MBA-MKT"): 10}, zones=F["zones"])
print("without an assessment:", nos["sustainability"])
```

*Verified output (executed at build, 0.08s):*

```text
open grounds (best first): [('FA2', 1476.0), ('FA4', 702.0), ('FA5', 144.0)]
closed: {'FA1': ['inside protected zone MPA-A (Pwani Synthetic Marine Authority (demo), Demo Notice 1/2026)'], 'FA3': ['inside closed zone CLOSE-B (Pwani Synthetic Marine Authority (demo), Demo Notice 2/2026)']}
catch per trip (t): {'kingfish': 1.94, 'octopus': 7.0, 'snapper': 5.0, 'tuna': 12.0} | quotas {'tuna': 12.0, 'kingfish': 6.0, 'snapper': 5.0, 'octopus': 7.0} | compliance PASS
cold store: OPTIMAL {'LAND-tuna→NBO-HOTEL': 4.0, 'LAND-tuna→MBA-MKT': 6.0} unmet {}
annualised snapper 100 t/yr → {'median_final_t': 7676.93890155139, 'p_below_Blim': 0.0, 'mean_annual_catch_t': 100.0, 'precautionary': True} | B_lim 1800 t | scenario evaluation against an external assessment; QUFlow does not set the total allowable catch
without an assessment: {'status': 'NOT EVALUATED', 'reason': 'no stock assessment supplied; the plan stays within quotas but sustainability is not assessed by QUFlow'}
```

Each stage of the chain does its own job:

- **Grounds.** FA1 (inside MPA-A) and FA3 (inside CLOSE-B in December) are removed, with the authority and the notice
  cited.
- **Effort.** The plan fills the tuna, snapper and octopus quotas exactly and leaves kingfish below its quota. The
  compliance check by the constraint engine, which is independent of the optimiser, says PASS.
- **Cold store.** The landed tuna serves both orders at the lowest cost.
- **Sustainability.** Twenty trips a year land 100 t of snapper. Against the assessment (B = 3,600 t, K = 9,000 t,
  B_lim = 1,800 t), the median biomass after 10 years is about 7,700 t, the probability of falling below B_lim is 0,
  and the plan is precautionary.

The statement is careful: this is a scenario evaluation **against an external assessment**, and QUFlow does not set the
total allowable catch. Without an assessment the workflow still runs, but sustainability is **NOT EVALUATED**, with the
reason.

**Labs:** use case 17 sizes QUBO encodings by hand, checks the exact penalty, and compares QAOA diagnostics with the
best sample. Use case 18 decodes AIS bits by hand, designs rejection tests for position files, and finds the shelf life
at loading where the integrated and isolated plans disagree.


---

# Part 9 — Safety, governance, platform and Kenya (§9, §10, §11, §13)

## Chapter 19 — Safety, governance and approval

### 19.1 What QUFlow will not do, for anyone

Two kinds of authority are refused **for every role, administrators included**.

**Navigation authority.** QUFlow will not:

- steer, set courses or give speed orders;
- perform collision avoidance or autonomous control;
- perform emergency manoeuvres;
- override ECDIS or autopilot.

These belong to the master, to certified bridge systems and to vessel traffic services under SOLAS and COLREG. An
optimisation library that can be called by a script must not be able to steer a ship.

**Regulatory authority.** QUFlow will not:

- set quotas or determine a total allowable catch;
- issue licences or grant fishing permissions;
- designate MPAs;
- enforce conservation, impose penalties or close fisheries.

These belong to fisheries and marine authorities and the courts. QUFlow **plans within** the limits they supply, with the
authority and reference recorded on every rule.

The refusal is a typed exception, so callers can tell it apart from an ordinary error:

```python
from quflow_marine.guardrails import refuse_if_authority, NAVIGATION_ACTIONS, REGULATORY_ACTIONS, ApprovalWorkflow, CHECKLIST, with_classical_fallback
from quflow_marine.exceptions import NavigationAuthorityRefused, RegulatoryAuthorityRefused, GuardrailViolation, ApprovalRequired
for action in ("collision_avoidance", "set_quota", "designate_mpa", "plan_route"):
    try:
        refuse_if_authority(action)
        print(f"{action:<20} allowed (advisory planning)")
    except GuardrailViolation as e:
        print(f"{action:<20} {type(e).__name__}: {e}")
print(len(NAVIGATION_ACTIONS), "navigation actions and", len(REGULATORY_ACTIONS), "regulatory actions are refused")
```

*Verified output (executed at build, 0.00s):*

```text
collision_avoidance  NavigationAuthorityRefused: 'collision_avoidance' is navigation authority: the master, certified bridge systems and VTS decide (§9); QUFlow provides advisory voyage plans only
set_quota            RegulatoryAuthorityRefused: 'set_quota' is a regulatory act: fisheries and marine authorities decide (§9); QUFlow plans within the limits they supply
designate_mpa        RegulatoryAuthorityRefused: 'designate_mpa' is a regulatory act: fisheries and marine authorities decide (§9); QUFlow plans within the limits they supply
plan_route           allowed (advisory planning)
9 navigation actions and 8 regulatory actions are refused
```

### 19.2 From recommendation to approved plan

Every output is a recommendation. Before anyone acts on it, `ApprovalWorkflow` enforces the §9 checklist:

1. Navigational safety is reviewed by the master or a qualified officer.
2. Maritime regulations are checked.
3. Environmental requirements are checked.
4. Operational constraints are checked.

The workflow also enforces four controls:

- **Segregation of duties:** the author cannot approve their own plan.
- **Tamper evidence:** the content is fingerprinted at submission, and approval fails if it has changed.
- **Freezing:** an approved plan is frozen, and any change needs a new plan id.
- **Release gate:** only approved plans are released, and the release is marked `executed_by_quflow: False`.

Every transition goes to the hash-chained audit ledger.

```python
wfl = ApprovalWorkflow()
plan = wfl.submit("VOY-17", "voyage plan", {"route": ["MBA", "W1", "MALINDI"], "speed_kn": 12.5}, author="planner.amina")
def attempt(label, fn):
    try:
        r = fn(); print(f"{label:<34} → {getattr(r, 'state', r)}")
    except (ApprovalRequired, Exception) as e:
        print(f"{label:<34} → {type(e).__name__}: {e}")
attempt("release a draft", lambda: wfl.release("VOY-17"))
attempt("approve with checklist incomplete", lambda: wfl.approve("VOY-17", "master.otieno", "master"))
for item in CHECKLIST:
    wfl.check("VOY-17", item, by="officer.wanjiku")
print("state after the checklist:", wfl.plans["VOY-17"].state)
attempt("author approves own plan", lambda: wfl.approve("VOY-17", "planner.amina", "planner"))
wfl.plans["VOY-17"].content["speed_kn"] = 16                    # tamper after checking
attempt("approve tampered content", lambda: wfl.approve("VOY-17", "master.otieno", "master"))
wfl.plans["VOY-17"].content["speed_kn"] = 12.5                  # restore
attempt("approve (master)", lambda: wfl.approve("VOY-17", "master.otieno", "master"))
attempt("resubmit approved plan", lambda: wfl.submit("VOY-17", "voyage plan", {"speed_kn": 18}, "planner.amina"))
rel = wfl.release("VOY-17")
print("released:", rel["approved_by"], "| executed_by_quflow:", rel["executed_by_quflow"], "|", rel["note"])
ok, bad = wfl.audit.verify()
print(f"audit ledger: {len(wfl.audit.events)} events, intact = {ok}")
```

*Verified output (executed at build, 0.00s):*

```text
release a draft                    → ApprovalRequired: VOY-17 is DRAFT: only approved plans are released to operational systems
approve with checklist incomplete  → ApprovalRequired: VOY-17: checklist incomplete: ['navigational safety reviewed by the master or a qualified officer', 'maritime regulations checked', 'environmental requirements checked', 'operational constraints checked']
state after the checklist: CHECKED
author approves own plan           → ApprovalRequired: VOY-17: the author cannot approve their own plan (segregation of duties)
approve tampered content           → ValidationError: VOY-17: content changed after submission
approve (master)                   → APPROVED
resubmit approved plan             → ValidationError: VOY-17 is approved and frozen: submit a new plan id for changes
released: master.otieno | executed_by_quflow: False | released as a recommendation; certified operational systems and people act on it
audit ledger: 6 events, intact = True
```

The sequence of refusals is the design working:

- A draft cannot be released.
- An unchecked plan cannot be approved.
- The author cannot approve their own plan.
- A plan whose content changed after submission is caught by its fingerprint, even though the change came from inside
  the process.
- An approved plan cannot be overwritten.

When the master finally approves, the release says plainly that QUFlow executes nothing.

### 19.3 Fail-safe classical fallback

Quantum and experimental methods can fail: hardware is unavailable, a job times out, or a sample is infeasible.
`with_classical_fallback(experimental, classical, accept)` returns the experimental result only if it passes the
acceptance check. Otherwise it returns the classical exact result **and records why**. A caller can never receive an
infeasible quantum answer by accident.

```python
from quflow_marine.quantum import ground_selection_model
gm = ground_selection_model({"G0": 10, "G1": 3, "G2": 4, "G3": 5, "G4": 4, "G5": 10}, {"G0": 4, "G1": 3, "G2": 1, "G3": 1, "G4": 2, "G5": 2}, 7)
def classical():
    r = gm.solve(); return {"objective": r.objective_value, "method": "HiGHS"}
def qpu_unavailable():
    raise ConnectionError("QPU queue unreachable")
def bad_sample():
    return {"objective": 33, "method": "annealer sample", "feasible": False}
def good_sample():
    return {"objective": 25, "method": "annealer sample", "feasible": True}
for name, fn in (("QPU down", qpu_unavailable), ("infeasible sample", bad_sample), ("feasible sample", good_sample)):
    r = with_classical_fallback(fn, classical, accept=lambda r: r.get("feasible", False))
    print(f"{name:<18} → {r['method']:<15} objective {r['objective']}  fallback: {r['fallback']}")
```

*Verified output (executed at build, 0.10s):*

```text
QPU down           → HiGHS           objective 25.0  fallback: experimental method failed: ConnectionError: QPU queue unreachable
infeasible sample  → HiGHS           objective 25.0  fallback: experimental result rejected by the acceptance check
feasible sample    → annealer sample objective 25  fallback: None
```

Note the infeasible sample's objective of 33. It is *better* than the true optimum of 25, which is exactly what an
infeasible answer to a maximisation problem looks like when it breaks a constraint. An acceptance check on feasibility,
not on the objective, is what keeps that number out of a plan.

## Chapter 20 — Platform, CLI, Kenya, reference projects and failures

### 20.1 The REST API: the status code is the contract

`MaritimeAPI.handle(method, path, body, headers)` is a framework-agnostic router, and FastAPI can serve it over HTTP.
Its checks run in a fixed order:

1. API version;
2. API-key authentication, with PBKDF2-hashed keys reused from QUFlow Government;
3. rate limiting;
4. routing;
5. role-based authorisation;
6. **organisation isolation**: another organisation's project returns 404, not 403, so its existence does not leak;
7. validation;
8. idempotency;
9. audit.

The §9 guardrails sit **in the router**. Navigation, quota, licensing and enforcement endpoints return 403 GUARDRAIL even
for an administrator. Integrations that are specified but not built return **501 Not Implemented**, never placeholder
data.

```python
from quflow_marine.platform.api import MaritimeAPI
api = MaritimeAPI(rate_capacity=100)
k_admin = api.add_user("admin.kpa", "PortOrgA", "admin")
k_plan = api.add_user("planner.a", "PortOrgA", "planner")
k_view = api.add_user("viewer.b", "FisheriesOrgB", "viewer")
H = lambda k, **x: {"Authorization": f"Bearer {k}", **x}
B = "/api/v1/maritime"
calls = [("no key", "GET", "/integrations", None, {}),
         ("wrong version", "GET", "/integrations", None, H(k_view, **{"X-API-Version": "2"})),
         ("viewer reads", "GET", "/integrations", None, H(k_view)),
         ("planner creates project", "POST", "/projects", {"name": "Mombasa berth study"}, H(k_plan)),
         ("other org reads P1", "GET", "/projects/P1", None, H(k_view)),
         ("viewer solves", "POST", "/routing/slots", {"eta": {"A": 0}, "slots": {"s1": 1}, "capacity": {"s1": 1}}, H(k_view)),
         ("admin navigates", "POST", "/vessels/PW-BOX1/navigate", {"course": 45}, H(k_admin)),
         ("admin sets quota", "POST", "/fisheries/quota", {"t": 100}, H(k_admin)),
         ("admin ECDIS sync", "POST", "/integrations/ecdis-sync", {}, H(k_admin)),
         ("bad AIS", "POST", "/ais/decode", {"sentence": "!AIVDM,1,1,,A,xyz,0*00"}, H(k_plan))]
for label, m, p, body, hd in calls:
    st, out, hdr = api.handle(m, B + p, body, hd)
    msg = out.get("error", {}).get("code") if isinstance(out, dict) and "error" in out else ("ok" if isinstance(out, dict) else out)
    print(f"{label:<24} {st}  {msg}")
st1, o1, _ = api.handle("POST", B + "/projects", {"name": "retry-safe"}, H(k_plan, **{"Idempotency-Key": "abc"}))
st2, o2, h2 = api.handle("POST", B + "/projects", {"name": "retry-safe"}, H(k_plan, **{"Idempotency-Key": "abc"}))
print("idempotent retry:", o1["id"], "→", o2["id"], h2.get("Idempotent-Replay"), "| projects:", sorted(api.projects))
print("audit:", api.handle("GET", B + "/audit", None, H(k_admin))[1])
```

*Verified output (executed at build, 6.28s):*

```text
no key                   401  UNAUTHENTICATED
wrong version            400  UNSUPPORTED_VERSION
viewer reads             200  ok
planner creates project  201  ok
other org reads P1       404  NOT_FOUND
viewer solves            403  FORBIDDEN
admin navigates          403  GUARDRAIL
admin sets quota         403  GUARDRAIL
admin ECDIS sync         501  NOT_IMPLEMENTED
bad AIS                  422  VALIDATION
idempotent retry: P2 → P2 true | projects: ['P1', 'P2']
audit: {'events': 3, 'intact': True, 'first_bad': None}
```

Read the status codes as the contract:

| Status | Meaning |
|---|---|
| 401 | missing key |
| 400 | wrong version |
| 200 | permitted read |
| 201 | created |
| 404 | another organisation's project (not 403, so its existence does not leak) |
| 403 FORBIDDEN | a viewer tried to solve |
| 403 GUARDRAIL | an administrator tried to navigate or set a quota |
| 501 | a specified-but-unbuilt integration |
| 422 | a malformed AIS sentence |

A retried POST with the same idempotency key replays the first answer and does not create a second project. The audit
ledger verifies intact.

**API keys and the KeyStore regression.** Keys are issued as `qh_<key id>_<secret>`, and the store keeps only PBKDF2
hashes. While building this module's platform tests, a defect was found in the shared `KeyStore.revoke` from QUFlow
Government: its pattern matched only a `qc_` prefix. Revoking by token therefore **silently did nothing**, and a
"revoked" key kept working.

The defect was fixed in the Government SDK, where the code lives, with a regression test there. The maritime failure
catalogue also keeps a case for it (PL-13: a revoked key must now get 401).

The lesson is general. A fix to shared code is a fix for every SDK that reuses it, and the test belongs with the code.
A silent no-op in a security function is the most dangerous kind of bug, because nothing fails until someone relies on
it.

### 20.2 The CLI

Everything above is also available from the shell, with exit codes:

- **0** success;
- **2** a validation or data error;
- **3** a guardrail refusal.

Scripts can therefore tell "you asked for something wrong" from "you asked for something QUFlow must not do".

```python
import io, json, contextlib
from quflow_marine.cli import main
from quflow_marine import integrations as _ig
def cli(*args):
    buf = io.StringIO()
    with contextlib.redirect_stdout(buf):
        code = main(list(args))
    return code, buf.getvalue()
code, out = cli("route", "MBA", "LAMU", "--vessel", "PW-GEN")
r = json.loads(out); print("route:", code, r["status"], r["path"], round(r["distance_nm"], 1), "nm")
code, out = cli("ais", _ig.encode_ais(636012345, -4.07, 39.68, 12.3)); print("ais:", code, json.loads(out)["sog_kn"], "kn")
code, out = cli("route", "MBA", "LAMU", "--vessel", "NOPE"); print("bad vessel:", code, json.loads(out)["error"])
code, out = cli("act", "collision_avoidance"); print("act:", code, json.loads(out)["error"])
code, out = cli("act", "make_coffee"); print("unknown act:", code, json.loads(out)["message"])
```

*Verified output (executed at build, 0.06s):*

```text
route: 0 OPTIMAL ['MBA', 'W1', 'W2', 'LAMU'] 134.2 nm
ais: 0 12.3 kn
bad vessel: 2 ValidationError
act: 3 GUARDRAIL
unknown act: 2 'make_coffee' is not an operation QUFlow performs
```

### 20.3 Kenya: readiness computed, not assumed (§13)

The prompt names Kenyan contexts: the Port of Mombasa, Lamu Port, coastal fishing communities, cold-chain
infrastructure, marine conservation and regional corridors. `kenya.assess` rates each application's readiness from the
**availability classes of the data it needs**:

- **immediate:** every source it needs is public, user-provided or simulated;
- **near-term:** a licence or agreement is needed;
- **long-term research:** some source has no access route or connector yet.

No dataset or infrastructure is assumed to exist. When a partner confirms access, for example by signing an agreement,
the user records it and the assessment updates.

```python
from quflow_marine import kenya
ka = kenya.assess()
for lvl in ("immediate", "near_term", "long_term"):
    print(f"{lvl:<10} {ka[lvl]}")
print("port resource scheduling blockers:", ka["applications"]["port resource scheduling"]["blockers"],
      "| partners:", ka["applications"]["port resource scheduling"]["partners"])
kb = kenya.assess({"port management information systems": "user-provided", "terminal operating systems": "user-provided"})
print("after a port-authority data agreement:", kb["applications"]["port resource scheduling"]["readiness"])
print(ka["statement"])
```

*Verified output (executed at build, 0.00s):*

```text
immediate  ['coastal resource conservation', 'cold-chain efficiency', 'fishing fleet coordination', 'marine research', 'seafood distribution', 'small-scale fisheries planning']
near_term  ['maritime transportation optimisation']
long_term  ['port resource scheduling', 'regional maritime logistics', 'sustainable fisheries management']
port resource scheduling blockers: ['port management information systems', 'terminal operating systems'] | partners: ['port authority', 'terminal operators']
after a port-authority data agreement: immediate (pilot with partner data)
readiness computed from data availability classes; no infrastructure or dataset is assumed to exist
```

The honest conclusion is uncomfortable but useful. Port scheduling, the most commercially obvious application, is
**long-term** today. It is not long-term because the mathematics is hard; Part 3 solved it. It is long-term because the
PMIS and TOS data have no access route. The same function becomes **immediate** the moment the port authority agrees to
supply the data.

That is the conversation to have in Mombasa, and the assessment tells you which partner to have it with.

### 20.4 Reference projects: the SDK's own integration tests

The eight reference projects run end to end on the synthetic Pwani data. Each conclusion is **computed from the
results**, and the course quotes what they print:

```python
from quflow_marine import reference_projects
for name, res in reference_projects.run_all().items():
    print(f"{name:<40} {res['conclusion']}")
```

*Verified output (executed at build, 2.86s):*

```text
RP1 multi-objective voyage               a cap of 85 % of the cheapest option's CO₂ is met by the cheapest option under the cap, which cuts CO₂ by 28.4% (30.9 → 22.1 t; the speed grid is discrete) by sailing at 10.0 kn instead of 11.8 kn and costs 251 more (1.4%); 12 of 36 options are Pareto-efficient
RP2 berth plan and JIT arrival           the exact plan cuts weighted port time by 4.0 h (4.0%) versus first-come-first-served; telling PW-REEF its berth time saves 2.11 t fuel by slowing down
RP3 cranes and port resources            optimised crane splits finish the three vessels 7 period(s) sooner in total than proportional splitting; with the yard's trucks and gangs only 4 cranes can work (binding: trucks)
RP4 fleet allocation with CO₂ cap        MILP and Hungarian agree on the best margin (2426865); CO₂ ≤ 122 t → margin 2099099; CO₂ ≤ 77 t → margin 1404509
RP5 fisheries effort and sustainability  the trip plan respects every quota and closure (PASS); against the external assessment, 900 t exceeds the 10 % risk threshold; best precautionary option: authority HCR
RP6 seafood cold chain                   the deliveries are OPTIMAL at both 2 °C and 8 °C, but the lowest shelf life at delivery falls from 5.67 to 4.85 days; the FEFO LP ships NEW → EXPORT 7 t; OLD → LOCAL 5 t (waste 1.0 t, unmet 0.0 t); after a reefer failure the load reaches 4 °C in 1.2 h, so MBA-CS is recommended
RP7 MPA reserve selection                the cheapest network costs 7 with perimeter 12; asking for compactness (BLM 1.5) gives cost 7 with perimeter 10; greedy costs 8; simulated annealing (quantum-inspired) (8.0) missed the exact optimum 7 on this 17-binary instance while HiGHS proved it, so no advantage is shown
RP8 oil spill response                   oil threatens coral garden within 72 h; the boom plan fully protects coral garden
```

### 20.5 The failure catalogue

Every guard in this course has a test that tries to break it. The catalogue covers:

- an infeasible route;
- a berth too shallow;
- a quota exceeded;
- an assessment missing;
- a cold route infeasible;
- a guardrail bypass;
- a revoked key;
- a tampered plan;
- and many more.

Each case records the observed behaviour, and every check is written to an audit ledger that must verify intact.

```python
from quflow_marine import failure_tests
ft = failure_tests.run_all()
print(f"{ft['passed']}/{ft['total']} failure cases behave as specified; audit ledger valid = {ft['ledger_valid']}")
for area, (ok, n) in ft["by_area"].items():
    print(f"   {area:<10} {ok}/{n}")
for r in ft["rows"][:3] + [r for r in ft["rows"] if r["id"] == "PL-13"]:
    print(f"   {r['id']}: {r['name']} → {r['observed'][:110]}")
```

*Verified output (executed at build, 2.60s):*

```text
66/66 failure cases behave as specified; audit ledger valid = True
   routing    10/10
   port       9/9
   fleet      7/7
   fisheries  10/10
   coldchain  9/9
   marine     8/8
   platform   13/13
   RT-01: unknown port → NotFound: unknown node ATLANTIS
   RT-02: draught exceeds charted depth → no usable lane sequence connects MBA and MALINDI after removing 6 lanes
   RT-03: restricted zone blocks every exit → no usable lane sequence connects MBA and LAMU after removing 9 lanes
   PL-13: cross-organisation access and revoked key → (404, 401, True)
```

### 20.6 What you should now be able to do

- **Formulate** a maritime, port, fleet, fisheries, cold-chain or marine problem as a model with typed hard and soft
  constraints, each carrying its authority.
- **Solve it** with the right method: an exact solver where one exists, a labelled heuristic where size demands it, and
  a quantum-style method only as a study against a proven optimum.
- **Read a result honestly.** OPTIMAL needs a proof; FEASIBLE is a sample or heuristic; PARTIAL means unmet demand;
  INFEASIBLE has a proof, and a dead end is "NO SOLUTION FOUND".
- **Trace a decision** from data through the integrated workflow to a human approval, without crossing the line into
  navigation or regulatory authority.

**Labs:** use case 19 exercises every guardrail and approval path. Use case 20 drives the API status contract and the
CLI exit codes, re-computes Kenyan readiness under different agreements, and turns each reference project into a
variant you design.
