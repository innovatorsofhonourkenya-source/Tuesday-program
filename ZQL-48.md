# ZQL-48 — Space Economy Intelligence and Optimisation
## Satellite Operations, Mission Planning, Space Communications, Constellation Design, Earth Observation and Space Logistics on One Classical-First, Hybrid-Ready, Quantum-Optional Foundation

> **Module:** ZQL-48 | **Level:** Advanced.
> **Prerequisites:** ZQL-04 (optimisation) and ZQL-06 (linear programming and graphs).
> **Strongly recommended:** the Aerospace module, and ZQL-44 (Government), ZQL-45 (Environment & Climate) and ZQL-47
> (Maritime & Fisheries). This SDK reuses their engines.
> **Built:** 2026-12-04 | **Executed examples in this document:** 111. Every output below is real and was
> produced when the course was built.
> **SDK:** `quflow_space` 0.1.0 (`quflow-space-economy/`). It reuses `quflow_aerospace`, `quflow_government`,
> `quflow_environment` and `quflow_marine`.
> **Companion workbook:** [`Docs/labs/ZQL-48.md`](../labs/ZQL-48.md), with 1,000 executed labs.
> **Specification:** [`quflow-space-economy/docs/SPECIFICATION.md`](../../quflow-space-economy/docs/SPECIFICATION.md) ·
> **Domain specifications A–M:** [`quflow-space-economy/docs/DOMAIN_SPECS.md`](../../quflow-space-economy/docs/DOMAIN_SPECS.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The space problem in plain terms:** who has it, what it costs, and who holds authority over it.
2. **The theory:** every formula and model, with its units, assumptions and limits. Derivations are given in full
   where they are short, and sketched with the key step where they are long.
3. **Worked examples**, executed against the SDK, with their real output. Most examples first compute the answer by
   hand (plain Python and `math`), then call the SDK and `assert` that the two agree.
4. **Failure modes and guardrails:** what the SDK refuses, and why.
5. **A pointer to the labs** that rebuild the component from scratch, in the companion workbook.

All examples share one Python session, in order, and run from the repository root. The first example puts the five
SDK packages on the import path. Copy them into a notebook in the same order and they will reproduce the outputs.

### Units and conventions used throughout

| Quantity | Unit in the SDK | Note |
|---|---|---|
| distance, altitude, radius | km | altitude h is above the equatorial radius R⊕ = 6378.137 km |
| speed, Δv | km/s inside astrodynamics; m/s in reports | `dv_km_s` versus `dv_m_s` in result keys |
| angle | degrees in entities and reports; radians inside `Elements` and `j2_rates` | `sso_inclination` returns radians |
| time | seconds from the scenario epoch | the demo epoch is 2026-03-20 00:00 UTC |
| data volume | Gbit | rates in Mbit/s or Gbit/s, as the key says |
| power, energy | W, Wh | battery state of charge (SOC) is a fraction 0–1 |
| money | abstract cost units | the synthetic scenario never uses a real currency |

Array shapes matter in the vectorised layer. Memorise these four:

- `positions_eci(sats, times)` → `(times, satellites, 3)` in km;
- `subsatellite_points(sats, times)` → `(times, satellites, 2)` as (latitude, longitude) in degrees;
- `sunlit(sats, times)` → `(times, satellites)` booleans;
- `constellation.visibility(sats, points, …)` → `(times, satellites, points)` booleans.

**All data is synthetic.** The East Africa scenario uses the approximate public coordinates of Nairobi, the Malindi
coast, Mombasa, Kisumu, Eldoret, Garissa, Lodwar and Lamu. Everything else is invented and must never be used
operationally:

- the satellites EO-1, EO-2, SAR-1 and EQ-1;
- the ground stations MAL, NBO and KSM, and their antennas, masks and pass costs;
- the targets, cloud forecasts and data backlogs;
- the payloads, launch vehicles, prices and dates.

Nothing in the scenario implies access to a real facility, agreement or dataset.

### The demonstration scenario

```
   lat
   +4°  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·     targets (▲) and ground stations (■)
        ·  ▲ lodwar-drought (3.12, 35.60)                       EO-1, EO-2  550 km, 97.6° SSO, optical/multispectral
   +2°  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·                          SAR-1       600 km, 97.8°, SAR, off-nadir ≤ 50°
        ·  ▲ eldoret-maize (0.51, 35.27)                         EQ-1        600 km, 10°  (near-equatorial)
    0°  ■ KSM / ▲ kisumu-rice (-0.09, 34.77)      ▲ garissa-flood (-0.45, 39.65, SAR, priority 8)
        ·        ■ NBO (-1.29, 36.82)
   -2°  ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ▲ lamu-coast (-2.27, 40.90)
        ·  ·  ·  ·  ·  ·  ·  ·  ·  ·  ■ MAL Malindi coast (-2.99, 40.19, mask 5°)
   -4°  ·  ·  ·  ·  ·  ·  ·  ·  ·  ▲ mombasa-port (-4.06, 39.67)
       34°        36°        38°        40°       42°  lon
```

The payloads are KE-CUBE-1, EO-3, IOT-A, UNI-SCI and COM-GEO. The vehicles are RIDESHARE-SSO, SMALL-LEO and MEDIUM.
`demo.build(seed)` also returns cloud-cover forecasts (labelled PREDICTION) and the data backlog of each satellite.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, reuse, principles, the result contract | §1–2, §9, §13 | — |
| 1 | 1 Astrodynamics foundations · 2 Entities, schemas and constellations · 3 Visibility, sun and ground tracks · 4 Simulation, twins and prediction | §5 | 1–4 |
| 2 | 5 Operations scheduling and power · 6 Health, thermal control and onboard computing | §3.1 | 5–6 |
| 3 | 7 Launch windows · 8 Transfers and manoeuvres · 9 Relative motion and interplanetary · 10 Mission scheduling, risk and choice | §3.2 | 7–10 |
| 4 | 11 Link budgets and contacts · 12 Spectrum, ISL, routing and reliability · 13 Capacity, sharing and data plans | §3.3 | 11–13 |
| 5 | 14 Coverage and design · 15 Lifecycle, congestion and twins | §3.4 | 14–15 |
| 6 | 16 Opportunities and scheduling · 17 Delivery, emergencies, multi-sensor and campaigns | §3.5 | 16–17 |
| 7 | 18 Launch logistics and the ground segment · 19 Orbital logistics | §3.6 | 18–19 |
| 8 | Quantum suitability, QUBO studies, validation and integrations | §4, §6, §8 | 20 (part) |
| 9 | Governance, platform, Kenya, workflows, reference projects and the failure catalogue | §7, §9–14 | 20 (part) |

---

## 0.1 Why the space economy needs one foundation

The space economy is a chain of decisions taken by different people with different authority:

- A **mission planner** chooses orbits, transfers and a launch window. The **launch provider** and its range safety
  officer decide whether a launch goes.
- A **satellite operator** plans activities, power and downlinks. The operator's **flight dynamics** and **mission
  control** teams, using certified systems, command the spacecraft and decide on collision avoidance.
- A **ground-segment operator** schedules antenna passes and buys capacity.
- A **network operator** routes data over inter-satellite links and sells bandwidth. The **national regulator** and the
  **ITU** assign spectrum.
- A **constellation designer** trades coverage against cost and congestion. The **licensing authority** authorises the
  constellation and its disposal plan.
- An **Earth-observation provider** turns requests into images and products. Interpretation of a flood map or a crop
  estimate needs a **validated model** with a named owner.
- A **launch broker** or **space-logistics** team builds manifests, supply chains and servicing missions.

Their problems are linked:

- An orbit choice fixes the visibility windows, which fix the contact plan, which fixes how much imagery reaches the
  ground.
- A battery limit removes imaging slots. A thermal limit removes downlinks.
- A launch slip moves a deployment, which changes coverage for a year.
- A constellation's altitude is also its collision risk and its disposal Δv.

A planning tool that treats each problem in isolation optimises the parts and loses the whole. QUFlow gives them one
geometry, one entity model, one problem engine with honest statuses, one audit trail and one approval workflow.

## 0.2 What the SDK is, and what it is not

**It is** one computational foundation shared by six domains:

- one astrodynamics layer (reused from the Aerospace SDK, plus a vectorised batch layer tested against it);
- one entity model, where every satellite, station, target, payload and vehicle is validated on construction;
- 14 problem schemas, each naming its decision variables, objective and hard and soft constraints;
- one problem engine (MILP, LP, exact combinatorial algorithms and bounded continuous searches) with honest statuses;
- simulation, digital twins and a prediction registry, each with its own output label;
- one approval workflow and audit ledger;
- one research harness that benchmarks quantum and quantum-inspired samplers against exact classical baselines.

**It is not:**

| It does not | Because | In code |
|---|---|---|
| command a spacecraft, execute a manoeuvre, decide collision avoidance, control attitude or override safe mode | the operator's flight dynamics and mission control teams, with certified systems, hold flight authority | `FlightAuthorityRefused`, for every role including admin |
| give a launch go/no-go, abort a launch, launch autonomously or take human-rated safety decisions | the launch provider and range safety hold launch authority | `FlightAuthorityRefused` |
| assign spectrum, file with the ITU, grant licences or landing rights, or approve re-entry | regulators and the ITU hold regulatory authority | `RegulatoryAuthorityRefused` |
| interpret imagery (flood extent, crop yield) without a validated model | interpretation is a scientific product with a named owner | `ScientificBasisRequired` |
| certify its outputs | certification belongs to the operator's own processes | `require_tier("certified-operations")` raises |
| apply QUBO to continuous astrodynamics | trajectory optimisation is continuous; QUBO adds nothing | rated "not suitable" for every quantum paradigm |
| claim quantum advantage | none has been demonstrated on these problems | every benchmark verdict says so |

```python
import sys
sys.path[:0] = ["quflow-space-economy", "quflow-aerospace", "quflow-government", "quflow-environment",
                "quflow-maritime-fisheries"]
import quflow_space
from quflow_space import MODULES
from quflow_space.guardrails import FLIGHT_ACTIONS, REGULATORY_ACTIONS, TIERS, CHECKLIST
print("quflow_space", quflow_space.__version__)
for k, v in MODULES.items():
    print(f"  {k:<20} {v}")
print("refused flight and launch actions:", sorted(FLIGHT_ACTIONS))
print("refused regulatory actions:     ", sorted(REGULATORY_ACTIONS))
print("output tiers:", TIERS)
print("approval checklist:", CHECKLIST)
```

*Verified output (executed at build, 1.89s):*

```text
quflow_space 0.1.0
  core                 §5.1–5.11 shared foundation (models, astrodynamics, formulation, simulation, twins, prediction, benchmarking)
  ops                  §3.1
  mission              §3.2
  comms                §3.3
  constellation        §3.4
  eo                   §3.5
  logistics            §3.6
  quantum              §4, §5.4
  validation           §8, §5.11
  integrations         §6
  guardrails           §9
  kenya                §10
  specs                §11
  workflows            §12
  architecture         §5, §12, §13
  client               §5.12, §7
  platform             REST API
  cli                  CLI
  demo                 synthetic East Africa scenario
  reference_projects   end-to-end projects
  failure_tests        failure catalogue
refused flight and launch actions: ['abort_launch', 'attitude_control', 'autonomous_launch', 'collision_avoidance_decision', 'command_spacecraft', 'deorbit_execute', 'execute_manoeuvre', 'human_rated_safety_decision', 'launch_go', 'safe_mode_override', 'upload_command']
refused regulatory actions:      ['approve_reentry', 'assign_spectrum', 'authorise_operation', 'file_itu', 'grant_frequency_licence', 'grant_landing_rights', 'grant_launch_licence']
output tiers: ('planning', 'engineering-simulation', 'certified-operations')
approval checklist: ('flight dynamics review by the operator', 'mission assurance and safety review', 'spectrum and licence conditions checked', 'operational constraints checked', 'export-control screening done')
```

The tier list has three entries, but only the first two can be produced. `certified-operations` exists so that the
refusal is explicit: a caller who asks for it gets an error that explains who certifies operations.

```python
from quflow_space.guardrails import refuse_if_authority, require_tier
from quflow_space.exceptions import FlightAuthorityRefused, RegulatoryAuthorityRefused, GuardrailViolation
for action in ("execute_manoeuvre", "launch_go", "assign_spectrum"):
    try:
        refuse_if_authority(action)
    except (FlightAuthorityRefused, RegulatoryAuthorityRefused) as e:
        print(f"{action:18s} → {type(e).__name__}: {e}")
print("planning tier accepted:", require_tier("planning"))
try:
    require_tier("certified-operations")
except GuardrailViolation as e:
    print("certified-operations →", type(e).__name__ + ":", e)
```

*Verified output (executed at build, 0.00s):*

```text
execute_manoeuvre  → FlightAuthorityRefused: 'execute_manoeuvre' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only
launch_go          → FlightAuthorityRefused: 'launch_go' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only
assign_spectrum    → RegulatoryAuthorityRefused: 'assign_spectrum' is a regulatory act: national regulators and the ITU process decide (§9); QUFlow prepares technical plans for their procedures
planning tier accepted: planning
certified-operations → FlightAuthorityRefused: QUFlow outputs are never certified operations: planning support and engineering simulation only
```

## 0.3 Reuse, not duplication

The SDK does not re-implement what other QUFlow SDKs have already validated:

| Reused from | What | Why it matters |
|---|---|---|
| Aerospace (`quflow_aerospace`) | epochs and time scales, orbital elements, two-body and J2 propagation, Lambert, Hohmann and bi-elliptic transfers, closest approach and collision probability, link budgets, the sun almanac | one tested astrodynamics engine; the space SDK adds a vectorised batch layer and tests it against this engine to within 1 m |
| Government (`quflow_government`) | the HiGHS `Model`, Hungarian assignment, Held–Karp, knapsack, min-cost flow, CPM and RCPSP, Pareto filtering, the audit ledger, key store and rate limiter | one MILP layer with IIS explanations; one audit trail |
| Environment (`quflow_environment`) | simulated annealing, QAOA and brute force | the quantum research harness |
| Maritime (`quflow_marine`) | MILP → QUBO formulation, the hybrid orchestrator, the benchmark and tracker | identical penalty encodings across SDKs |

```python
from quflow_space._reuse import REUSED
print(f"{len(REUSED)} reused modules (module → names used by quflow_space):")
for mod, what in REUSED.items():
    print(f"  {mod:52s} {what}")
```

*Verified output (executed at build, 0.00s):*

```text
16 reused modules (module → names used by quflow_space):
  quflow_aerospace.space.timesys                       Epoch (UTC/TAI/TT/GPS, leap seconds), gmst_rad
  quflow_aerospace.space.orbits                        Elements, State, propagate (Kepler + secular J2), propagate_numeric (RK4), to_state, to_elements, eci_to_ecef, geodetic_to_ecef, look_angles, sso_inclination, j2_rates
  quflow_aerospace.space.coverage                      walker, grid, coverage, access_windows (scalar reference engine)
  quflow_aerospace.space.comms                         LinkParams, link_budget, fspl_db, slant_range_km
  quflow_aerospace.space.resources                     eclipse_fraction, sun_eci_km, in_shadow, orbit_average_power, simulate_battery
  quflow_aerospace.space.maneuver                      hohmann, bielliptic, plane_change, combined_change, phasing, lambert, raan_drift_days
  quflow_aerospace.space.safety                        closest_approach, pc_2d, tle_checksum, parse_tle, parse_cdm_kvn, write_oem_kvn
  quflow_government.optimisation.milp                  Model, explain_infeasible, solve_lexicographic
  quflow_government.optimisation.algorithms            hungarian, knapsack_01, held_karp, weighted_interval_scheduling
  quflow_government.optimisation.network               min_cost_flow, max_flow
  quflow_government.optimisation.scheduling            Activity, cpm, rcpsp_exact, rcpsp_serial
  quflow_government.optimisation.decision              pareto_front, epsilon_constraint
  quflow_government.core.provenance / audit / platform fingerprint, utc_now, AuditLedger, KeyStore, TokenBucket, SecretStore
  quflow_environment.quantum                           energy, brute_force, anneal, qaoa_p1, NO_ADVANTAGE
  quflow_marine.core                                   milp_to_qubo, qubo_size_report, HybridOrchestrator, Tracker, ExecutionRecord, Benchmark, Method, gap
  quflow_marine.quantum                                qubo_study
```

## 0.4 The result contract: honest statuses and labels

Every solver in the SDK returns a dictionary with a `status`. The statuses mean exactly this:

| Status | Meaning | Evidence carried |
|---|---|---|
| OPTIMAL | the best answer exists and is proven | a closed branch-and-bound gap, an LP certificate, or an exact algorithm (Hungarian, Held–Karp, DP, enumeration) named in `proof` |
| FEASIBLE | a valid answer with no optimality proof | heuristics (greedy, DSATUR, list scheduling), samplers, time-limited MILPs |
| PARTIAL | the best plan leaves demand unmet | the unmet amounts, per item (`unserved_gbit`, `unmet`) |
| INFEASIBLE | the hard requirements contradict each other | `why`, and where possible an irreducible infeasible subset (`iis`) of named rows |

Every printed number also carries a label:

| Label | Meaning | Example |
|---|---|---|
| input | data you supplied | a battery capacity |
| CALCULATED | deterministic result of a physical model | a link budget, a Δv, a look angle |
| SIMULATED | result of a stepped or sampled model | the state of charge after an eclipse, a Monte Carlo probability |
| PREDICTION | a forecast with a source, model id and age | cloud cover, demand |
| DECISION / RECOMMENDATION | a solver's plan; advisory until a human with authority acts | a contact plan, a manifest |
| finding | a validation or benchmark result | "QAOA p=1 missed the optimum on 3 of 4 problems" |

A decision that depends on a prediction inherits that dependency. `label_decision` records which predictions a
decision used, so nobody mistakes a plan built on a cloud forecast for a certainty.

```python
from quflow_space.core.predictive import Prediction, label_decision
cloud = Prediction("cloud_cover", "eldoret-maize", 0.48, "synthetic", "cloud-demo", "2026-03-20T00:00:00", (0.3, 0.65))
plan = {"status": "OPTIMAL", "acquisitions": ["o3", "o7"]}
labelled = label_decision(plan, [cloud])
print({k: v for k, v in labelled.items() if k != "acquisitions"})
print("prediction label:", cloud.output_type)
```

*Verified output (executed at build, 0.00s):*

```text
{'status': 'OPTIMAL', 'output_type': 'DECISION', 'depends_on_predictions': [{'kind': 'cloud_cover', 'target': 'eldoret-maize', 'model_id': 'cloud-demo', 'issued_at': '2026-03-20T00:00:00'}]}
prediction label: PREDICTION
```

## 0.5 Design principles

1. **Classical first.** Every problem is solved first by the best classical method available: an exact algorithm, a MILP
   or LP with HiGHS, or a closed form. A quantum or quantum-inspired method is only ever a research comparison against
   that baseline.
2. **Physics before optimisation.** A plan is only as good as its geometry. Visibility, eclipse, link budgets and Δv are
   computed from first principles and checked against a reference engine before any solver sees them.
3. **Hard rules stay hard.** A battery floor, an antenna turnaround or a mandatory activity is a constraint, never a
   penalty to trade away. When hard rules conflict, the answer is INFEASIBLE with the conflicting rows.
4. **Independent checking.** Every plan that can be checked has a checker that recomputes feasibility from the raw
   inputs (`check_schedule`, `check_contacts`, `check_observations`, `check_assignment`). Release only checked plans.
5. **Value judgements are recorded.** Weights between science, urgency and cost are policy. The SDK refuses to apply
   them unless an approver is named, and reports how sensitive the selection is to them.
6. **Authority stays with people.** The SDK never flies, launches or regulates. Plans go through an approval workflow
   with a checklist, segregation of duties and a content fingerprint, and the release says explicitly that QUFlow did
   not execute anything.
7. **Synthetic by default, honest about data.** Bundled data is synthetic. Real sources are listed in an integration
   register with verification flags and never imply a partnership.

## 0.6 The client in one example

The `QuFlowSpace` client covers the 14 tasks of §7 (project, entities, constraints, problems, solving, simulation,
comparison, benchmarking, export). It keeps the entities of one project, validates them, and routes problems to the
right engine.

```python
from quflow_space import QuFlowSpace, demo
qs = QuFlowSpace(user="course")
p = qs.project("east-africa-demo", "synthetic course project", "Kenya")
print("project", p["name"], "| registers:", [k for k in p if isinstance(p[k], dict)])
for s in demo.satellites().values():
    qs.add_satellite(s)
for g in demo.stations().values():
    qs.add_station(g)
for t in demo.targets().values():
    qs.add_target(t)
print("limits:", qs.constrain(max_dv_m_s=100.0, min_soc=0.3))
print("check of a plan using 120 m/s and SOC 0.25:", qs.check({"max_dv_m_s": 120.0, "min_soc": 0.25}))
try:
    qs.act("command_spacecraft")
except FlightAuthorityRefused as e:
    print("act('command_spacecraft') →", e)
```

*Verified output (executed at build, 0.00s):*

```text
project east-africa-demo | registers: ['satellites', 'stations', 'targets', 'constellations', 'missions', 'constraints', 'networks', 'problems', 'results']
limits: {'max_dv_m_s': 100.0, 'min_soc': 0.3}
check of a plan using 120 m/s and SOC 0.25: ['max_dv_m_s: 120.0 > 100.0', 'min_soc: 0.25 < 0.3']
act('command_spacecraft') → 'command_spacecraft' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only
```

The rest of the course opens each layer of this client, from the orbit equations up.

---

# Part 1 — The Shared Foundation (§5)

Everything in the six domains rests on four layers: orbits, entities, visibility and simulation. This part builds them
from first principles. If you understand this part, every later chapter is "geometry + a solver".

## Chapter 1 — Astrodynamics foundations

### 1.1 The problem

Every space decision begins with where a spacecraft is, and how much it costs to move it. A mission planner needs
the period of an orbit to count passes. A constellation designer needs the footprint to count satellites. A propulsion
engineer needs the rocket equation to size a tank. These are computed, not guessed.

### 1.2 Circular orbits

A body in a circular orbit of radius r = R⊕ + h around a central mass with gravitational parameter μ moves at the speed
where gravity supplies exactly the centripetal acceleration:

```
μ / r²  =  v² / r      ⇒      v = √(μ / r)
T = 2πr / v            ⇒      T = 2π √(r³ / μ)          (Kepler's third law)
n = 2π / T = √(μ / r³)                                  (mean motion, rad/s)
```

with μ⊕ = 398 600.4418 km³/s² and R⊕ = 6378.137 km. Two consequences you should be able to recite:

- **Higher is slower.** v ∝ r^(−1/2): a satellite at 550 km moves at about 7.59 km/s, one at GEO (35 786 km) at
  3.07 km/s.
- **Period scales as r^(3/2).** Doubling the radius multiplies the period by 2^1.5 ≈ 2.83.

The orbital regime follows from the altitude: LEO below 2 000 km, MEO up to just below GEO, GEO near 35 786 km, and
HEO beyond.

```python
import math
from quflow_space.core import astro
from quflow_space.core.model import regime
for h in (400.0, 550.0, 1200.0, 20200.0, 35786.0):
    r = astro.RE + h
    v = math.sqrt(astro.MU / r)
    T = 2 * math.pi * math.sqrt(r ** 3 / astro.MU)
    assert abs(v - astro.circular_speed(h)) < 1e-12 and abs(T - astro.period_s(h)) < 1e-6
    print(f"h = {h:8.1f} km  v = {v:6.3f} km/s  T = {T / 60:8.2f} min  {86400 / T:6.2f} orbits/day  regime {regime(h)}")
```

*Verified output (executed at build, 0.00s):*

```text
h =    400.0 km  v =  7.669 km/s  T =    92.56 min   15.56 orbits/day  regime LEO
h =    550.0 km  v =  7.585 km/s  T =    95.65 min   15.05 orbits/day  regime LEO
h =   1200.0 km  v =  7.252 km/s  T =   109.42 min   13.16 orbits/day  regime LEO
h =  20200.0 km  v =  3.873 km/s  T =   718.70 min    2.00 orbits/day  regime MEO
h =  35786.0 km  v =  3.075 km/s  T =  1436.07 min    1.00 orbits/day  regime GEO
```

### 1.3 Footprint geometry

A ground station or target sees a satellite when the satellite is above the station's **elevation mask** ε. Three
angles describe the geometry, all in the plane through the Earth's centre, the station and the satellite:

- the **nadir angle** η, at the satellite, between nadir and the line of sight;
- the **elevation** ε, at the station, above the local horizon;
- the **Earth central angle** λ, at the centre of the Earth, between the station and the sub-satellite point.

The triangle has sides R⊕, R⊕ + h and the slant range d. The angle at the station is 90° + ε, so the law of sines gives

```
sin η = R⊕ cos ε / (R⊕ + h)
η + λ + ε = 90°                       (angles of the triangle)
footprint radius on the ground = R⊕ · λ   (λ in radians)
d² = R⊕² + (R⊕ + h)² − 2 R⊕ (R⊕ + h) cos λ          (law of cosines)
```

The fraction of the Earth's surface inside the footprint is the area of a spherical cap divided by the sphere:
f = (1 − cos λ) / 2. This one number tells you roughly how many satellites a global constellation needs, before any
optimisation: about 1/f for single coverage, multiplied by an overlap factor of 1.5–2.

```python
for h in (400.0, 550.0, 800.0):
    for eps in (0.0, 10.0, 30.0):
        eta = math.degrees(math.asin(astro.RE * math.cos(math.radians(eps)) / (astro.RE + h)))
        lam = 90.0 - eps - eta
        d = math.sqrt(astro.RE ** 2 + (astro.RE + h) ** 2 - 2 * astro.RE * (astro.RE + h) * math.cos(math.radians(lam)))
        assert abs(lam - astro.central_angle_deg(h, eps)) < 1e-9 and abs(d - astro.slant_range_km(h, eps)) < 1e-6
        f = (1 - math.cos(math.radians(lam))) / 2
        print(f"h {h:5.0f} km mask {eps:4.0f}°: nadir {eta:5.2f}°  central {lam:5.2f}°  radius {astro.RE * math.radians(lam):6.0f} km  "
              f"slant {d:6.0f} km  Earth fraction {f:.3%}  (≈{1 / f:4.0f} satellites for one-fold coverage)")
```

*Verified output (executed at build, 0.00s):*

```text
h   400 km mask    0°: nadir 70.22°  central 19.78°  radius   2202 km  slant   2294 km  Earth fraction 2.951%  (≈  34 satellites for one-fold coverage)
h   400 km mask   10°: nadir 67.92°  central 12.08°  radius   1344 km  slant   1440 km  Earth fraction 1.106%  (≈  90 satellites for one-fold coverage)
h   400 km mask   30°: nadir 54.58°  central  5.42°  radius    603 km  slant    739 km  Earth fraction 0.224%  (≈ 447 satellites for one-fold coverage)
h   550 km mask    0°: nadir 67.02°  central 22.98°  radius   2559 km  slant   2705 km  Earth fraction 3.969%  (≈  25 satellites for one-fold coverage)
h   550 km mask   10°: nadir 65.04°  central 14.96°  radius   1665 km  slant   1816 km  Earth fraction 1.694%  (≈  59 satellites for one-fold coverage)
h   550 km mask   30°: nadir 52.87°  central  7.13°  radius    794 km  slant    993 km  Earth fraction 0.387%  (≈ 259 satellites for one-fold coverage)
h   800 km mask    0°: nadir 62.69°  central 27.31°  radius   3040 km  slant   3293 km  Earth fraction 5.572%  (≈  18 satellites for one-fold coverage)
h   800 km mask   10°: nadir 61.05°  central 18.95°  radius   2109 km  slant   2367 km  Earth fraction 2.710%  (≈  37 satellites for one-fold coverage)
h   800 km mask   30°: nadir 50.31°  central  9.69°  radius   1079 km  slant   1395 km  Earth fraction 0.713%  (≈ 140 satellites for one-fold coverage)
```

Read the table from top to bottom. Raising the mask from 0° to 10° at 550 km shrinks the footprint radius by about
a third. That is why the mask, an engineering choice, is one of the most important inputs of a contact plan.

### 1.4 The rocket equation

A spacecraft changes velocity by expelling propellant at exhaust speed c = Isp·g₀ (g₀ = 9.80665 m/s²). Conservation
of momentum over an instant gives m dv = −c dm, which integrates to Tsiolkovsky's equation:

```
Δv = c · ln(m₀ / m_f) = Isp g₀ ln(m₀ / (m₀ − m_p))
m_p = m₀ (1 − e^(−Δv / c))                (propellant needed for a given Δv)
```

The logarithm is the important part. Each extra kilogram of propellant buys less Δv than the one before it. For the
same reason, the second half of a tank delivers more Δv than the first half: by then the spacecraft is lighter.

```python
from quflow_space import demo
s = demo.satellites()["EO-1"]
c = s.isp_s * 9.80665 / 1000          # km/s
dv_cap = c * math.log(s.mass_kg / (s.mass_kg - s.propellant_kg))
assert abs(dv_cap - astro.delta_v_from_propellant(s.isp_s, s.mass_kg, s.propellant_kg)) < 1e-12
print(f"EO-1: {s.mass_kg:g} kg wet, {s.propellant_kg:g} kg propellant, Isp {s.isp_s:g} s → Δv capacity {dv_cap * 1000:.1f} m/s")
for dv in (10, 50, 100, 200):
    mp = astro.propellant_for_delta_v(s.isp_s, s.mass_kg, dv / 1000)
    print(f"  {dv:4d} m/s needs {mp:6.3f} kg ({'fits' if mp <= s.propellant_kg else 'EXCEEDS the tank'})")
first = astro.delta_v_from_propellant(s.isp_s, s.mass_kg, s.propellant_kg / 2)
print(f"first half of the tank {first * 1000:.1f} m/s, second half {(dv_cap - first) * 1000:.1f} m/s")
```

*Verified output (executed at build, 0.00s):*

```text
EO-1: 120 kg wet, 6 kg propellant, Isp 220 s → Δv capacity 110.7 m/s
    10 m/s needs  0.555 kg (fits)
    50 m/s needs  2.749 kg (fits)
   100 m/s needs  5.435 kg (fits)
   200 m/s needs 10.624 kg (EXCEEDS the tank)
first half of the tank 54.6 m/s, second half 56.0 m/s
```

### 1.5 J2: why orbits precess, and sun-synchronous orbits

The Earth is oblate. The leading term of its gravity field beyond the point mass, J2 = 1.08263 × 10⁻³, adds a torque
that makes the orbit plane rotate about the polar axis. Averaged over an orbit, the right ascension of the ascending
node (RAAN, Ω) drifts at

```
Ω̇ = −(3/2) n J2 (R⊕ / p)² cos i            with p = a(1 − e²)
ω̇ = (3/4) n J2 (R⊕ / p)² (5 cos² i − 1)     (argument of perigee)
```

Prograde orbits (i < 90°) drift westward; retrograde orbits (i > 90°) drift eastward. A **sun-synchronous orbit** (SSO)
chooses the inclination so that the plane turns eastward by exactly 360° per year, keeping a fixed local solar time:

```
Ω̇_SSO = 2π / 365.2422 days ≈ 0.9856 °/day     ⇒     cos i = −Ω̇_SSO / ((3/2) n J2 (R⊕/a)²)
```

The SDK's `j2_rates(a, e, i)` takes i in radians and returns rates in rad/s, Ω̇ first. `sso_inclination(h)` returns
radians too.

```python
for h in (400.0, 550.0, 600.0, 800.0):
    a = astro.RE + h
    n = math.sqrt(astro.MU / a ** 3)
    sun_rate = 2 * math.pi / (365.2422 * 86400)
    i_sso = math.degrees(math.acos(-sun_rate / (1.5 * n * astro.J2 * (astro.RE / a) ** 2)))
    assert abs(i_sso - math.degrees(astro.sso_inclination(h))) < 0.01
    drift_53 = math.degrees(astro.j2_rates(a, 0.0, math.radians(53.0))[0]) * 86400
    print(f"h {h:5.0f} km: SSO inclination {i_sso:6.3f}°  |  at 53° the plane drifts {drift_53:+.3f} °/day")
```

*Verified output (executed at build, 0.00s):*

```text
h   400 km: SSO inclination 97.030°  |  at 53° the plane drifts -4.847 °/day
h   550 km: SSO inclination 97.593°  |  at 53° the plane drifts -4.489 °/day
h   600 km: SSO inclination 97.788°  |  at 53° the plane drifts -4.378 °/day
h   800 km: SSO inclination 98.603°  |  at 53° the plane drifts -3.965 °/day
```

The drift at 53° is the reason a parking orbit can be used to spread satellites into different planes for free (see
deployment in Chapter 15). You only wait for J2 to do the work.

### 1.6 Vectorised propagation, checked against the reference engine

Coverage over a whole constellation needs positions for thousands of (satellite, time) pairs. The SDK propagates
circular orbits with secular J2 drift in a single NumPy expression. For a circular orbit, with argument of latitude u:

```
u(t)  = u₀ + (n + ω̇ + Ṁ_J2) t           Ω(t) = Ω₀ + Ω̇ t
r_ECI = a · [cos Ω cos u − sin Ω sin u cos i,  sin Ω cos u + cos Ω sin u cos i,  sin u sin i]
```

A fast method is worth nothing if it is wrong, so `check_against_reference` propagates the same satellite with the
Aerospace SDK's scalar engine and reports the largest difference.

```python
import time
import numpy as np
sats = astro.walker(97.6, 12, 3, 1, 550.0)
times = np.arange(0.0, 86400.0, 60.0)
t0 = time.perf_counter()
pos = astro.positions_eci(sats, times)
dt = time.perf_counter() - t0
print(f"{len(sats)} satellites × {len(times)} times → array {pos.shape} in {dt * 1000:.1f} ms")
r = np.linalg.norm(pos, axis=-1)
print(f"radius spread {r.min():.6f}–{r.max():.6f} km (circular at {astro.RE + 550:.3f} km)")
worst = max(astro.check_against_reference(s, times[::30])["max_diff_m"] for s in sats[:3])
print(f"worst difference against the reference engine: {worst:.3e} m")
assert worst < 1.0
```

*Verified output (executed at build, 0.04s):*

```text
12 satellites × 1440 times → array (1440, 12, 3) in 5.8 ms
radius spread 6928.137000–6928.137000 km (circular at 6928.137 km)
worst difference against the reference engine: 5.824e-09 m
```

> **Limits.** The batch layer is a circular, secular-J2 model. It is right for planning (visibility, coverage, contact
> counts over days). It is wrong for precise orbit determination, conjunction assessment or manoeuvre execution, which
> need fresh tracking data and certified flight-dynamics software. `propagate_numeric` (RK4 with J2 and optional drag)
> is available for studies, and is also not a certified tool.

## Chapter 2 — Entities, problem schemas and constellation layouts

### 2.1 Validated entities

A plan computed from an impossible input is worse than no plan. Every entity validates itself on construction and
raises a `ValidationError` that lists every problem it found:

| Entity | Key fields | Rejected when |
|---|---|---|
| `Satellite` | altitude, inclination, RAAN, u, mass, propellant, Isp, solar, battery, min SOC, bus load, storage, downlink rate, sensors, off-nadir limit, slew rate, lifetime | altitude below 100 km, inclination outside 0–180°, propellant ≥ mass, SOC limits outside 0–1, unknown sensors |
| `GroundStation` | latitude, longitude, antennas, mask, bands, cost per pass, turnaround | latitude outside ±90°, no antenna, mask outside 0–90° |
| `Target` | position, priority, sensor, imaging duration, deadline, minimum sun elevation | unknown sensor, invalid coordinates |
| `LaunchVehicle` | capacity per orbit class, fairing volume and diameter, cost, date, site, inclination range, rideshare | negative capacity or dimensions |
| `Payload` | mass, volume, diameter, orbit class, inclination, launch window, priority | negative mass, an empty window |

Derived properties are computed, not stored, so they never disagree with the inputs: `regime`, `spacecraft_class`
(pico, nano, micro, mini, small, medium, large), `period_min`, `end_of_life_year`.

```python
from quflow_space.core.model import Satellite, GroundStation, Target, SENSORS, spacecraft_class
from quflow_space.exceptions import ValidationError
eo1 = demo.satellites()["EO-1"]
print(f"{eo1.id}: {eo1.regime}, {eo1.spacecraft_class}, period {eo1.period_min:.2f} min, end of life {eo1.end_of_life_year:g}")
for m in (0.5, 4, 50, 150, 600, 2500, 8000):
    print(f"  {m:6g} kg → {spacecraft_class(m)}")
for bad in (lambda: Satellite("bad", 50.0, 97.6), lambda: GroundStation("bad", 95.0, 36.8),
            lambda: Target("bad", 0.5, 35.3, sensor="lidar-x")):
    try:
        bad()
    except ValidationError as e:
        print("refused:", e)
print("sensors known to the model:", SENSORS)
```

*Verified output (executed at build, 0.00s):*

```text
EO-1: LEO, minisat, period 95.65 min, end of life 2031
     0.5 kg → CubeSat/nanosat
       4 kg → CubeSat/nanosat
      50 kg → microsat
     150 kg → minisat
     600 kg → medium
    2500 kg → large
    8000 kg → large
refused: satellite 'bad': alt_km 50.0 outside 160–40000
refused: ground station 'bad': lat outside −90–90
refused: target 'bad': unknown sensor 'lidar-x'
sensors known to the model: ('optical', 'multispectral', 'SAR', 'hyperspectral', 'thermal-IR', 'AIS', 'radio')
```

### 2.2 Problem schemas

Fourteen problem types are described by a `ProblemSchema`: the required inputs, the decision variables, the objective,
the hard and soft constraints, the outputs and the problem class. `validate_problem` checks a problem definition
against its schema and reports every missing input at once.

```python
from quflow_space.core.model import SCHEMAS, validate_problem
print(f"{len(SCHEMAS)} problem schemas")
for name, s in SCHEMAS.items():
    print(f"  {name:28s} {s.domain:14s} {s.problem_class}")
s = SCHEMAS["contact_schedule"] if "contact_schedule" in SCHEMAS else next(iter(SCHEMAS.values()))
print(f"\n{s.name}: variables {s.decision_variables}")
print("  objective:", s.objective)
print("  hard:", "; ".join(s.hard))
print("  soft:", "; ".join(s.soft) or "none (every rule of this problem is hard)")
try:
    validate_problem(s.name, {})
except ValidationError as e:
    print("empty definition refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
14 problem schemas
  operations_schedule          ops            time-indexed binary scheduling
  power_allocation             ops            linear programme (time-coupled)
  contact_schedule             comms          interval scheduling with resources (MILP)
  bandwidth_allocation         comms          linear programme
  frequency_assignment         comms          graph colouring (MILP)
  isl_topology                 comms          degree-constrained subgraph (MILP)
  constellation_design         constellation  enumeration + simulation
  satellite_selection          constellation  set cover (MILP)
  observation_schedule         eo             maximum weighted independent set on a conflict graph (MILP)
  acquisition_downlink         eo             flow-like MILP
  launch_manifest              logistics      multiple knapsack (MILP)
  ground_infrastructure        logistics      maximal covering (MILP)
  servicing_route              logistics      TSP (Held–Karp)
  transfer_selection           mission        continuous optimisation + enumeration

contact_schedule: variables x[w] ∈ {0,1}: window w is used
  objective: max Σ priority·volume
  hard: antennas per station; one station per satellite at a time; antenna turnaround; backlog limit
  soft: none (every rule of this problem is hard)
empty definition refused: contact_schedule: missing inputs ['windows', 'stations']
```

### 2.3 Walker constellations

A Walker constellation is written i : T/P/F at altitude h:

- T satellites in total, in P equally spaced planes, S = T/P per plane;
- plane p has RAAN Ω_p = p · 360°/P;
- satellite s in plane p has argument of latitude u = s · 360°/S + p · F · 360°/T;
- F ∈ {0, …, P − 1} is the phasing factor, which offsets neighbouring planes.

A **delta** pattern spreads the planes over 360° of RAAN; a **star** pattern (for polar orbits) spreads them over 180°.
The pattern is defined only when P divides T and 0 ≤ F < P; anything else is refused. That is why the labs use
`min(1, P − 1)` as their phasing factor.

```python
from quflow_space.core.model import Constellation
T, P, F = 12, 3, 1
c = Constellation.walker("W12", 53.0, T, P, F, 550.0)
S = T // P
mine = sorted((round(p * 360 / P, 6), round((k * 360 / S + p * F * 360 / T) % 360, 6)) for p in range(P) for k in range(S))
sdk = sorted((round(x.raan_deg, 6), round(x.u_deg % 360, 6)) for x in c.satellites)
assert mine == sdk
print(f"Walker 53°: {T}/{P}/{F} at 550 km → {len(c.satellites)} satellites in {len(c.planes())} planes")
for x in c.satellites[:6]:
    print(f"  {x.id:8s} RAAN {x.raan_deg:6.1f}°  u {x.u_deg % 360:6.1f}°")
for bad in ((13, 3, 1), (12, 3, 3)):
    try:
        Constellation.walker("bad", 53.0, *bad, 550.0)
    except ValidationError as e:
        print(f"{bad[0]}/{bad[1]}/{bad[2]} refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
Walker 53°: 12/3/1 at 550 km → 12 satellites in 3 planes
  W12-101  RAAN    0.0°  u    0.0°
  W12-102  RAAN    0.0°  u   90.0°
  W12-103  RAAN    0.0°  u  180.0°
  W12-104  RAAN    0.0°  u  270.0°
  W12-201  RAAN  120.0°  u   30.0°
  W12-202  RAAN  120.0°  u  120.0°
13/3/1 refused: Walker i:T/P/F needs T a positive multiple of P and 0 ≤ F < P
12/3/3 refused: Walker i:T/P/F needs T a positive multiple of P and 0 ≤ F < P
```

## Chapter 3 — Visibility, sun geometry and ground tracks

### 3.1 Look angles

To decide whether a station sees a satellite, transform both into the same Earth-fixed frame (ECEF) and look along the
range vector ρ = r_sat − r_site. In the local east–north–up frame of the station, with up direction û:

```
elevation  ε = asin( ρ · û / |ρ| )
azimuth    A = atan2( ρ · ê, ρ · n̂ )      measured from north, clockwise
range      d = |ρ|
```

The SDK uses the geodetic up direction (the normal to the WGS-84 ellipsoid). A spherical "up" (r_site/|r_site|) differs
by up to about 0.2°, which you can verify. ECI → ECEF is a rotation about the z axis by the Greenwich sidereal angle
θ_G(t), which the SDK computes from the epoch (`gmst_series`).

```python
st = demo.stations()["MAL"]
w0 = astro.visibility_windows([eo1.elements()], ["EO-1"], [st.site], ["MAL"], 86400.0, 30.0, st.mask_deg)[0]
tm = (w0["start"] + w0["end"]) / 2                      # middle of the first pass of the day
r_s = astro.positions_ecef([eo1.elements()], [tm])[0][0]
r_g = astro.geodetic_to_ecef(st.lat, st.lon, st.alt_km)
rho = r_s - r_g
el_sphere = math.degrees(math.asin(np.dot(rho, r_g / np.linalg.norm(r_g)) / np.linalg.norm(rho)))
az, el, rng = astro.look_angles(r_s, st.lat, st.lon, st.alt_km)
print(f"EO-1 from MAL at t = {tm / 3600:.2f} h: range {rng:.1f} km, elevation {el:.2f}° (spherical up {el_sphere:.2f}°), azimuth {az:.1f}°")
print("visible" if el >= st.mask_deg else f"below the {st.mask_deg:g}° mask")
```

*Verified output (executed at build, 0.00s):*

```text
EO-1 from MAL at t = 0.80 h: range 1292.2 km, elevation 20.04° (spherical up 20.04°), azimuth 280.8°
visible
```

### 3.2 Visibility windows

A visibility window is a maximal interval in which ε(t) ≥ mask. The SDK samples ε on a time grid for every
(satellite, station) pair in one array, then finds the up-crossings and down-crossings of the threshold and refines
their times by linear interpolation. Each window reports its start, end, duration, peak elevation and minimum range.

The time step matters. A step Δt can miss any pass shorter than Δt, and it blurs window edges by up to Δt/2 before
interpolation. Use 30 s for contact planning in LEO (passes last 5–12 minutes) and 60–120 s for coverage statistics.

```python
S, G = demo.satellites(), demo.stations()
wins = astro.visibility_windows([s.elements() for s in S.values()], list(S), [g.site for g in G.values()], list(G),
                                86400.0, 30.0, [g.mask_deg for g in G.values()])
from collections import Counter
print(f"{len(wins)} windows in 24 h for 4 satellites × 3 stations")
cnt = Counter((w["satellite"], w["site"]) for w in wins)
for (sat, site), k in sorted(cnt.items()):
    mins = sum(w["duration_s"] for w in wins if w["satellite"] == sat and w["site"] == site) / 60
    print(f"  {sat:6s} → {site}: {k:2d} passes, {mins:6.1f} min")
w = max(wins, key=lambda w: w["max_elev_deg"])
print(f"best pass: {w['satellite']} over {w['site']} at {w['start'] / 3600:.2f} h, peak {w['max_elev_deg']:.1f}°, min range {w['min_range_km']:.0f} km")
```

*Verified output (executed at build, 0.02s):*

```text
68 windows in 24 h for 4 satellites × 3 stations
  EO-1   → KSM:  2 passes,   15.2 min
  EO-1   → MAL:  4 passes,   29.0 min
  EO-1   → NBO:  2 passes,   14.4 min
  EO-2   → KSM:  3 passes,   16.7 min
  EO-2   → MAL:  3 passes,   22.7 min
  EO-2   → NBO:  3 passes,   17.8 min
  EQ-1   → KSM: 14 passes,  113.7 min
  EQ-1   → MAL: 14 passes,  143.7 min
  EQ-1   → NBO: 14 passes,  113.1 min
  SAR-1  → KSM:  2 passes,   15.7 min
  SAR-1  → MAL:  4 passes,   32.9 min
  SAR-1  → NBO:  3 passes,   16.5 min
best pass: EQ-1 over KSM at 9.56 h, peak 84.8°, min range 601 km
```

Look at EQ-1. Its 10° inclination keeps it within ±10° of latitude, so it passes over every Kenyan station on almost
every orbit. The sun-synchronous satellites pass over the equator only twice a day near any given longitude. This is
the single most important geometric fact of an equatorial country's space programme, and Chapter 14 quantifies it.

### 3.3 The Sun, eclipses and the beta angle

The SDK computes the Sun's direction from a low-precision almanac (accurate to about 0.01°, enough for planning). A
satellite is in eclipse when it is behind the Earth with respect to the Sun (a cylindrical shadow model):

```
in shadow  ⇔  r · ŝ < 0   and   |r − (r · ŝ) ŝ| < R⊕
```

The **beta angle** β is the angle between the orbit plane and the Sun direction: sin β = n̂ · ŝ, where n̂ is the orbit
normal. For a circular orbit the eclipse fraction is

```
f_ecl = (1/π) · acos( √(h² + 2 R⊕ h) / ((R⊕ + h) cos β) )     when the argument is ≤ 1, else 0
```

At β = 0 a 550 km orbit spends about 37 % of each orbit in shadow. Above a critical β, where
cos β_crit = √(h² + 2R⊕h)/(R⊕ + h) (about 67° at 550 km), it never enters shadow. Dawn–dusk SSOs are designed to live at high β.

```python
el1 = eo1.elements()
st0 = astro.to_state(el1)
nhat = np.cross(st0.r, st0.v) / np.linalg.norm(np.cross(st0.r, st0.v))
sun = astro.sun_eci_km(astro.EPOCH0)
beta = math.degrees(math.asin(np.dot(nhat, sun / np.linalg.norm(sun))))
T1 = astro.period_s(eo1.alt_km)
lit = astro.sunlit([el1], np.arange(0.0, T1, 10.0))[:, 0]
print(f"EO-1: β = {beta:.2f}°; eclipse fraction formula {astro.eclipse_fraction(eo1.alt_km, beta):.4f}, simulated {1 - lit.mean():.4f}")
for b in (0, 20, 40, 60, 70):
    f = astro.eclipse_fraction(550.0, b)
    print(f"  β {b:2d}°: eclipse {f:.3f} of the orbit = {f * T1 / 60:5.1f} min")
```

*Verified output (executed at build, 0.00s):*

```text
EO-1: β = 40.17°; eclipse fraction formula 0.3293, simulated 0.3293
  β  0°: eclipse 0.372 of the orbit =  35.6 min
  β 20°: eclipse 0.364 of the orbit =  34.8 min
  β 40°: eclipse 0.330 of the orbit =  31.5 min
  β 60°: eclipse 0.215 of the orbit =  20.5 min
  β 70°: eclipse 0.000 of the orbit =   0.0 min
```

### 3.4 Ground tracks

The sub-satellite point moves along the orbit while the Earth turns beneath it. Two facts follow:

- **Latitude is bounded by the inclination:** |φ| ≤ i for prograde orbits and |φ| ≤ 180° − i for retrograde ones.
- **The track shifts west each orbit** by Δλ = 360° · T / T_sidereal (with T_sidereal = 86 164.1 s), plus a small J2
  correction. At 550 km that is about 24°, so about 15 orbits fill the equator once a day.

A **repeat ground track** has an integer number of orbits in an integer number of days. Some EO missions choose it so
that every image of a site has the same geometry.

```python
T = astro.period_s(eo1.alt_km)
t = np.arange(0.0, T, 30.0)
ll = astro.subsatellite_points([el1, demo.satellites()["EQ-1"].elements()], t)
print(f"max |lat| EO-1 {np.abs(ll[:, 0, 0]).max():.2f}° (bound {180 - 97.6:.1f}°), EQ-1 {np.abs(ll[:, 1, 0]).max():.2f}° (bound 10°)")
print(f"westward shift per orbit: {360 * T / 86164.1:.2f}° → {86164.1 / T:.2f} orbits per sidereal day")
```

*Verified output (executed at build, 0.00s):*

```text
max |lat| EO-1 82.40° (bound 82.4°), EQ-1 10.00° (bound 10°)
westward shift per orbit: 23.98° → 15.01 orbits per sidereal day
```

## Chapter 4 — Spacecraft simulation, digital twins and prediction

### 4.1 The power and data balance

`simulate_satellite` steps a satellite's resources on a time grid. In every step of length Δt:

```
P_net[k] = P_solar · lit[k] − P_bus − Σ P_activity[k]                                  (W)
E[k+1]   = min( C,  E[k] + Δt/3600 · (η P_net if P_net > 0 else P_net) )                 (Wh; η charges only)
SOC[k]   = E[k] / C
D[k+1]   = min( storage,  D[k] + acquired[k] − sent[k] ),   sent[k] = min(downlink[k], D)  (Gbit; overflow is lost)
Q[k]     = q_sun · lit[k] + dissipation · (P_bus + load) + Σ heat_w
T[k+1]   = exact thermal step with Q[k] (§4.2)
```

Activities are dictionaries with `start`, `end` and optional `power_w`, `acquire_gbit_s`, `downlink_gbit_s` and
`heat_w`; an activity that covers part of a step counts in proportion. Violations are listed, not hidden: SOC below the
minimum (depth of discharge), energy below zero (brownout), data lost to a full recorder, and temperatures outside the
band. The result is labelled SIMULATED and reports `feasible` and the violation counts.

```python
from quflow_space.core.simulation import simulate_satellite, ThermalModel
sat = Satellite("sim", 550.0, 97.6, battery_wh=300, solar_w=140.0, bus_w=40, min_soc=0.3, storage_gbit=64)
T = astro.period_s(550.0)
n = int(T // 60) + 1
mask = list(astro.sunlit([sat.elements()], np.arange(n) * 60.0)[:, 0])
acts = [{"name": "image", "start": 600.0, "end": 1200.0, "power_w": 60.0, "acquire_gbit_s": 0.05, "heat_w": 20.0},
        {"name": "downlink", "start": 3600.0, "end": 4200.0, "power_w": 45.0, "downlink_gbit_s": 0.15}]
r = simulate_satellite(sat, acts, n * 60.0 - 60.0, 60.0, sunlit_mask=mask, soc0=0.8)
print(f"one orbit ({sum(mask)} of {n} minutes lit): SOC {r['soc'][0]:.3f} → min {min(r['soc']):.3f} → end {r['soc'][-1]:.3f} [{r['evidence']}]")
print(f"storage max {r['max_storage_gbit']:.2f} Gbit, delivered {r['delivered_gbit']:.2f} Gbit, lost {r['lost_gbit']:.2f} Gbit")
print(f"temperature {r['min_temp_c']:.1f}…{r['max_temp_c']:.1f} °C")
print("feasible:", r["feasible"], "| violations:", {k: v for k, v in r["violations"].items() if v})
```

*Verified output (executed at build, 0.00s):*

```text
one orbit (61 of 96 minutes lit): SOC 0.800 → min 0.800 → end 0.983 [SIMULATED]
storage max 30.00 Gbit, delivered 30.00 Gbit, lost 0.00 Gbit
temperature 15.0…16.9 °C
feasible: True | violations: {}
```

### 4.2 The single-node thermal model

A lumped thermal node with heat capacity C (J/K), conductance G (W/K) to a radiative sink at T_s, and heat input Q (W)
obeys the linear ODE

```
C dT/dt = Q − G (T − T_s)
```

Its equilibrium is T∞ = T_s + Q/G and its time constant τ = C/G. Over a step Δt with Q constant the exact solution is

```
T(t + Δt) = a · T(t) + (1 − a) · T∞,          a = e^(−G Δt / C)
```

The exact step is stable for any Δt, while an explicit Euler step T + Δt (Q − G(T − T_s))/C becomes unstable for
Δt > 2C/G. The SDK uses the exact step everywhere, including inside the thermal MILP of Chapter 6. That works because
the step is linear in T and Q.

```python
th = ThermalModel()
tau = th.capacity_j_per_k / th.conductance_w_per_k
print(f"C {th.capacity_j_per_k:g} J/K, G {th.conductance_w_per_k:g} W/K, sink {th.sink_c:g} °C, band {th.t_min_c:g}…{th.t_max_c:g} °C, τ = {tau / 3600:.2f} h")
for Q in (0.0, 20.0, 60.0, 120.0):
    print(f"  Q {Q:5.1f} W → equilibrium {th.equilibrium(Q):6.1f} °C")
Tn, Te, dt = 20.0, 20.0, 3 * tau
Tn = th.step(Tn, 150.0, dt)
Te = Te + dt * (150.0 - th.conductance_w_per_k * (Te - th.sink_c)) / th.capacity_j_per_k
print(f"one step of Δt = 3τ with Q = 150 W: exact {Tn:.2f} °C, Euler {Te:.2f} °C (equilibrium {th.equilibrium(150.0):.1f} °C)")
```

*Verified output (executed at build, 0.00s):*

```text
C 40000 J/K, G 2 W/K, sink -20 °C, band -10…40 °C, τ = 5.56 h
  Q   0.0 W → equilibrium  -20.0 °C
  Q  20.0 W → equilibrium  -10.0 °C
  Q  60.0 W → equilibrium   10.0 °C
  Q 120.0 W → equilibrium   40.0 °C
one step of Δt = 3τ with Q = 150 W: exact 53.26 °C, Euler 125.00 °C (equilibrium 55.0 °C)
```

The Euler step overshoots the equilibrium from 20 °C to well past it. A schedule checked with Euler steps that large
would be wrong. The exact step lands just below the equilibrium, as the physics requires.

### 4.3 Monte Carlo with common random numbers

A Monte Carlo estimate of a mean from n samples has standard error σ/√n and a 95 % interval of about
x̄ ± 1.96 σ/√n. To compare two scenarios fairly, give both the same random stream (**common random numbers**). The
difference then measures the decision, not the dice, and the paired difference has a much smaller variance than the
difference of two independent means:

```
Var(X̄_A − X̄_B) = (σ_A² + σ_B² − 2 Cov(A, B)) / n
```

`compare_scenarios` reports the best scenario and whether its lead is statistically separated. If it is not, the honest
answer is "not resolved at this n".

```python
from quflow_space.core.simulation import compare_scenarios, monte_carlo
def one_station(rng):
    return {"gbit": float(sum(12.0 for _ in range(4) if rng.random() > 0.15))}
def two_stations(rng):
    return {"gbit": float(sum(10.0 for _ in range(6) if rng.random() > 0.25))}
for name, f in (("one station", one_station), ("two stations", two_stations)):
    m = monte_carlo(f, 2000, 0)["metrics"]["gbit"]
    print(f"{name:12s}: mean {m['mean']:.2f} Gbit, 95 % CI {m['ci95'][0]:.2f}–{m['ci95'][1]:.2f}, 5th percentile {m['p5']:.0f}")
c = compare_scenarios({"one": one_station, "two": two_stations}, "gbit", 2000, 0, sense="max")
print(f"best: {c['best']}; separated: {c['statistically_separated']} — exact means 40.80 vs 45.00")
```

*Verified output (executed at build, 0.28s):*

```text
one station : mean 40.54 Gbit, 95 % CI 40.16–40.91, 5th percentile 24
two stations: mean 44.99 Gbit, 95 % CI 44.54–45.45, 5th percentile 30
best: two; separated: True — exact means 40.80 vs 45.00
```

### 4.4 Digital twins

A digital twin is a model kept in step with telemetry. It does three things:

1. **Predict** the telemetry it expects (here SOC from the power model).
2. **Compare** prediction with observation. The residual r_k = y_k − ŷ_k should be zero-mean noise. A persistent bias
   means the model is wrong.
3. **Detect and calibrate.** A one-sided CUSUM accumulates evidence of drift,

   ```
   S_k = max(0, S_{k−1} + z_k − k),     alarm when S_k > h
   ```

   with z the standardised residual, k a slack (half the shift you want to detect, in σ) and h the decision interval.
   Once drift is confirmed, the twin re-estimates the parameter that explains it. In eclipse the SOC slope is
   −P_bus / C, so a faster drain than predicted means a smaller battery: C_new = P_bus / |slope|.

```python
from quflow_space.core.twin import SatelliteTwin, cusum
mask = [False] * 61
model = Satellite("tw", 550.0, 97.6, battery_wh=300.0, solar_w=10.0, bus_w=50.0)
truth = Satellite("tw", 550.0, 97.6, battery_wh=255.0, solar_w=10.0, bus_w=50.0)
tw = SatelliteTwin(model)
tw.predict([], 3600.0, 60.0, sunlit_mask=mask, soc0=0.95)
obs = simulate_satellite(truth, [], 3600.0, 60.0, sunlit_mask=mask, soc0=0.95)
print("ingest:", tw.ingest([{"t": float(t), "soc": float(x)} for t, x in zip(obs["times"][::5], obs["soc"][::5])]))
cmp_ = tw.compare()
print(f"SOC residual bias {cmp_['channels']['soc']['bias']:+.4f}; drifting: {cmp_['drifting']}")
cal = tw.calibrate_battery()
print(f"battery: model {cal['before']:g} Wh → calibrated {cal['after']:.1f} Wh (fade {cal['fade']:.1%}); truth 255 Wh")
z = [0.0] * 15 + [1.2] * 15
print("CUSUM (k = 0.5, h = 5) on a 1.2σ step at index 15: first alarm at index", cusum(z)["first_alarm_index"])
```

*Verified output (executed at build, 0.00s):*

```text
ingest: {'accepted': 13, 'rejected': 0}
SOC residual bias -0.0147; drifting: ['soc']
battery: model 300 Wh → calibrated 255.0 Wh (fade 15.0%); truth 255 Wh
CUSUM (k = 0.5, h = 5) on a 1.2σ step at index 15: first alarm at index 22
```

A twin's output is a question for engineers, not a command. A recalibrated parameter is reviewed before operations
use it.

### 4.5 Predictions: registry, staleness and baselines

Forecasts enter optimisation as labelled inputs. The `PredictionRegistry` enforces three rules:

1. Only **registered** models may be used, each with an owner and validation evidence.
2. A prediction older than the model's `max_age_h` is **stale** and refused (`StaleDataError`).
3. Every output keeps the PREDICTION label, and every decision built on it records the dependency (§0.4).

A forecast earns its place only by beating simple baselines. Over a test window, the backtest measures:

```
MAE  = (1/n) Σ |ŷ − y|          RMSE = √((1/n) Σ (ŷ − y)²)          bias = (1/n) Σ (ŷ − y)
interval coverage = share of y inside the stated intervals (should match the nominal level)
```

The baselines are persistence (ŷ_{t+k} = y_t), climatology (the historical mean), seasonal naïve (the value one season
ago) and EWMA (s_t = α y_t + (1 − α) s_{t−1}).

```python
from quflow_space.core.predictive import PredictionRegistry, backtest, climatology, persistence, seasonal_naive, ewma
from quflow_space.exceptions import NotFound, StaleDataError
reg = PredictionRegistry()
p = Prediction("cloud_cover", "eldoret-maize", 0.42, "synthetic", "cloud-v1", "2026-03-20T00:00:00")
try:
    reg.use(p, "2026-03-20T01:00:00")
except NotFound as e:
    print("unregistered:", e)
reg.register("cloud-v1", "cloud_cover", "course team", {"mae": 0.12}, max_age_h=6)
reg.use(p, "2026-03-20T05:00:00")
print("used at 5 h:", p.value, p.output_type)
try:
    reg.use(p, "2026-03-20T09:00:00")
except StaleDataError as e:
    print("at 9 h:", e)
rng = np.random.default_rng(1)
series = list(np.clip(0.4 + 0.2 * np.sin(2 * np.pi * np.arange(60) / 12) + rng.normal(0, 0.04, 60), 0, 1))
hist, test = series[:48], series[48:]
for name, f in (("persistence", persistence(hist, 12)), ("climatology", climatology(hist, 12)),
                ("seasonal naïve", seasonal_naive(hist, 12, 12)), ("EWMA (flat)", [ewma(hist, 0.3)] * 12)):
    b = backtest(f, test)
    print(f"  {name:15s} MAE {b['mae']:.3f}  RMSE {b['rmse']:.3f}  bias {b['bias']:+.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
unregistered: prediction from unregistered model 'cloud-v1': register it with validation evidence first
used at 5 h: 0.42 PREDICTION
at 9 h: cloud_cover forecast for eldoret-maize is 9.0 h old (limit 6 h)
  persistence     MAE 0.159  RMSE 0.193  bias -0.121
  climatology     MAE 0.138  RMSE 0.151  bias -0.004
  seasonal naïve  MAE 0.035  RMSE 0.046  bias -0.019
  EWMA (flat)     MAE 0.158  RMSE 0.193  bias -0.120
```

On a seasonal series the seasonal naïve baseline wins clearly. Any "intelligent" cloud model has to beat that number
before it enters the registry.

**Labs:** use cases 1–4 rebuild every formula of this part by hand: circular relations, footprint, rocket equation, J2
and SSO, vectorised propagation, entities and Walker layouts, look angles and windows, eclipse and ground tracks, energy
and thermal balance, Monte Carlo, twins and the prediction registry.

---

# Part 2 — Satellite Operations and Spacecraft Resources (§3.1)

A satellite is a small power station, data recorder, radiator and computer that must share all four between competing
activities, orbit after orbit. Operations planning decides which activities run when, within those limits. The
operator's mission control executes the plan; QUFlow only proposes and checks it.

## Chapter 5 — Operations scheduling and power management

### 5.1 The problem

In a typical day an Earth-observation satellite has more imaging requests, calibrations and downlinks than it can
fit. Every activity has:

- a **duration** (in slots of Δt seconds);
- **windows** of allowed start slots (a target is visible, a station is in view, the Sun is up);
- a **value** (priority × quality);
- a **resource group** (payload, comms) whose capacity per slot is limited, usually to one;
- a **power draw**, which must fit the energy available in each slot;
- optionally, **mandatory** status and **conflicts** with other activities.

### 5.2 The time-indexed MILP

Let x[a,t] = 1 if activity a starts in slot t, defined only for allowed starts t ∈ S_a. Activity a started at t₀ covers
slot t when t₀ ≤ t < t₀ + d_a.

```
maximise    Σ_a Σ_{t∈S_a} v_a · x[a,t]
subject to  Σ_{t∈S_a} x[a,t] ≤ 1                       every optional activity runs at most once
            Σ_{t∈S_a} x[a,t] = 1                       every mandatory activity runs exactly once
            Σ_{a∈g} Σ_{t₀ covers t} x[a,t₀] ≤ cap_g    every group g and slot t
            Σ_a Σ_{t₀ covers t} P_a Δt/3600 · x[a,t₀] ≤ E_t      energy available in slot t (optional)
            x[a,t₀] + x[b,s₀] ≤ 1                      every conflicting pair that would overlap
            x ∈ {0, 1}
```

The model is exact. Its size is Σ_a |S_a| binaries and about (groups × slots) capacity rows, so it scales with the
horizon resolution; that is the classical price of time indexing. A greedy dispatcher places activities in order of
value, each at its earliest free start. It is fast, FEASIBLE and has no proof of optimality.

### 5.3 The worked example

```python
from quflow_space import ops
acts = {
    "img-eldoret":  {"duration": 3, "windows": [(2, 10)], "value": 6, "power_w": 30, "group": "payload"},
    "img-kisumu":   {"duration": 4, "windows": [(4, 12)], "value": 8, "power_w": 30, "group": "payload"},
    "img-lodwar":   {"duration": 3, "windows": [(6, 14)], "value": 5, "power_w": 30, "group": "payload"},
    "calibration":  {"duration": 2, "windows": [(0, 20)], "value": 2, "power_w": 15, "group": "payload", "mandatory": True},
    "dl-malindi":   {"duration": 4, "windows": [(9, 13)], "value": 7, "power_w": 40, "group": "comms"},
    "dl-nairobi":   {"duration": 3, "windows": [(15, 18)], "value": 4, "power_w": 40, "group": "comms"},
}
ex = ops.operations_schedule(acts, 24)
gr = ops.greedy_schedule(acts, 24)
print(f"MILP   {ex['status']:8s} value {ex['value']:g}  ({ex['proof']}; {ex['variables']} binaries, {ex['rows']} rows)")
print(f"greedy {gr['status']:8s} value {gr['value']:g}")
for row in ex["timeline"]:
    print(f"  {row['activity']:12s} {row['group']:8s} {row['start_s'] / 60:5.0f}–{row['end_s'] / 60:3.0f} min")
print("dropped, with reasons:", ex["dropped"])
print("independent check of both plans:", ops.check_schedule(ex["plan"], acts, 24), ops.check_schedule(gr["plan"], acts, 24))
```

*Verified output (executed at build, 0.03s):*

```text
MILP   OPTIMAL  value 32  (branch-and-bound gap closed; 57 binaries, 36 rows)
greedy FEASIBLE value 32
  img-eldoret  payload      2–  5 min
  img-lodwar   payload      8– 11 min
  dl-malindi   comms        9– 13 min
  img-kisumu   payload     11– 15 min
  dl-nairobi   comms       18– 21 min
  calibration  payload     20– 22 min
dropped, with reasons: {}
independent check of both plans: [] []
```

The checker recomputes feasibility from the raw inputs: every start inside a window, every activity ending within the
horizon, capacity respected in every slot. It does not trust the solver, and the solver does not grade itself.

### 5.4 Energy limits

Add a per-slot energy budget E_t (from the power model) and the plan must respect it. Here the satellite is in eclipse
for slots 8–15. With 0.7 Wh per eclipse slot, imaging and downlink can no longer overlap in eclipse, so the solver
re-times them at no loss of value. With 0.55 Wh, the Malindi downlink (whose only windows fall in eclipse) cannot run
even alone. It is dropped, and the reason says so.

```python
# by hand: payload 30 W for 60 s = 0.5 Wh, comms 40 W = 0.667 Wh, both together 1.167 Wh per slot
for e_ecl in (0.7, 0.55):
    energy = [e_ecl if 8 <= t < 16 else 1.6 for t in range(24)]      # Wh per 60 s slot, after the bus load
    r = ops.operations_schedule(acts, 24, energy_wh=energy)
    print(f"eclipse budget {e_ecl} Wh/slot: {r['status']} value {r['value']:g} (unlimited: {ex['value']:g})")
    print("  plan:", r["plan"])
    print("  dropped:", r["dropped"])
    assert ops.check_schedule(r["plan"], acts, 24, energy_wh=energy) == []
```

*Verified output (executed at build, 0.08s):*

```text
eclipse budget 0.7 Wh/slot: OPTIMAL value 32 (unlimited: 32)
  plan: {'calibration': 0, 'img-eldoret': 2, 'img-kisumu': 5, 'dl-malindi': 10, 'img-lodwar': 14, 'dl-nairobi': 18}
  dropped: {}
eclipse budget 0.55 Wh/slot: OPTIMAL value 25 (unlimited: 32)
  plan: {'img-eldoret': 2, 'img-lodwar': 8, 'img-kisumu': 11, 'dl-nairobi': 18, 'calibration': 20}
  dropped: {'dl-malindi': 'not enough energy in any of its windows even alone'}
```

### 5.5 When mandatory requirements conflict: INFEASIBLE with an IIS

If two mandatory activities need the same instrument at the same time, there is no plan. A solver that silently drops
one of them is wrong. The SDK returns INFEASIBLE and asks HiGHS for an **irreducible infeasible subset**: a set of rows
that cannot all hold, but becomes feasible if any single row is removed. The IIS points the planner at exactly the
decision to change.

```python
clash = {"calib":  {"duration": 5, "windows": [(0, 0)], "value": 1, "group": "payload", "mandatory": True},
         "urgent": {"duration": 5, "windows": [(3, 3)], "value": 1, "group": "payload", "mandatory": True}}
r = ops.operations_schedule(clash, 20)
print(r["status"], "|", r["why"])
print("IIS rows:", r["iis"])
clash["urgent"]["mandatory"] = False
print("with 'urgent' optional:", ops.operations_schedule(clash, 20)["status"])
```

*Verified output (executed at build, 0.02s):*

```text
INFEASIBLE | these requirements cannot all hold together: mandatory|calib, mandatory|urgent, group|payload|4
IIS rows: ['mandatory|calib', 'mandatory|urgent', 'group|payload|4']
with 'urgent' optional: OPTIMAL
```

### 5.6 Power allocation as a linear programme

Activity selection is combinatorial. Power sharing between continuous loads is not, so it is an LP, and its optimum
comes with a certificate. For demands d with bounds [min_d, max_d] and value per watt-hour w_d, over slots t of length
Δt:

```
variables   p[d,t] ∈ [min_d, max_d],  ch[t] ≥ 0,  dis[t] ≥ 0,  cur[t] ≥ 0,  SOC[t]
balance     P_solar[t] + dis[t] = P_bus + Σ_d p[d,t] + ch[t] + cur[t]          (curtailment absorbs excess sun)
battery     SOC[t+1] = SOC[t] + (η · ch[t] − dis[t]) · Δt / (3600 C)
limits      SOC_min ≤ SOC[t] ≤ 1;   ch[t] ≤ P_solar[t]
neutral     SOC[T] ≥ SOC[0]                                                  (optional: the next orbit starts as well)
objective   max Σ_{d,t} w_d · p[d,t] · Δt / 3600
```

The slots where SOC sits at its floor are where the battery constraint binds. More battery, or less load in those
slots, would add value. Those are the shadow prices an engineer cares about.

```python
solar = [140.0] * 36 + [0.0] * 24          # 60 slots of 95 s ≈ one orbit; 36 lit
dem = {"payload": {"min_w": 0, "max_w": 80, "value": 3}, "heater": {"min_w": 5, "max_w": 10, "value": 1}}
for neutral in (True, False):
    r = ops.power_allocation(solar, 95.0, 300.0, 0.8, 0.3, 40.0, dem, energy_neutral=neutral)
    print(f"energy-neutral {neutral!s:5s}: {r['status']} ({r['proof']}) value {r['value']:.2f}; "
          f"SOC min {min(r['soc']):.3f}, end {r['soc'][-1]:.3f}; curtailed {r['curtailed_wh']:.1f} Wh; "
          f"{len(r['at_floor_slots'])} slots at the floor")
print("energy delivered (Wh):", r["energy_delivered_wh"])
print("by hand: eclipse needs", 24 * 95 / 3600 * (40 + 5), "Wh at minimum load; usable battery", 300 * (0.8 - 0.3), "Wh at the start")
```

*Verified output (executed at build, 0.05s):*

```text
energy-neutral True : OPTIMAL (LP optimality certificate) value 188.67; SOC min 0.800, end 0.800; curtailed 0.0 Wh; 0 slots at the floor
energy-neutral False: OPTIMAL (LP optimality certificate) value 395.83; SOC min 0.300, end 0.300; curtailed 76.7 Wh; 1 slots at the floor
energy delivered (Wh): {'payload': 126.667, 'heater': 15.833}
by hand: eclipse needs 28.5 Wh at minimum load; usable battery 150.0 Wh at the start
```

Without energy neutrality the LP finds more value by draining the battery to the floor at the end of the orbit. That is
mathematically optimal for this orbit and operationally wrong, because the next orbit starts worse. Energy neutrality is
the constraint that makes a single-orbit plan repeatable.

### 5.7 Value judgements: prioritisation needs an approver

Choosing between urgency, science and cost is a value judgement, not a calculation. `prioritise_tasks` normalises
each criterion to [0, 1] (for a "min" criterion such as cost, using 1 − normalised value), scores each task as
Σ_k w_k · score_k, and solves a knapsack over the resource limits:

```
maximise  Σ_i score_i · y_i     subject to   Σ_i time_i · y_i ≤ limit,   y ∈ {0,1}
```

The call is refused unless `approved_by` names a person or body. `priority_sensitivity` perturbs each weight by ±δ,
renormalises, re-solves, and splits the selection into **robust** tasks (selected under every perturbation) and
**marginal** ones (whose selection depends on the judgement).

```python
import random
from quflow_space.exceptions import ValidationError
rnd = random.Random(7)
tasks = {f"T{k}": {"urgency": rnd.randint(1, 5), "science": rnd.randint(1, 5), "cost": rnd.randint(1, 5), "time": rnd.randint(1, 4)}
         for k in range(8)}
w = {"urgency": 0.45, "science": 0.35, "cost": 0.20}
try:
    ops.prioritise_tasks(tasks, {"time": 9}, w)
except ValidationError as e:
    print("refused:", e)
r = ops.prioritise_tasks(tasks, {"time": 9}, w, approved_by="mission operations board")
print(f"{r['status']}: selected {r['selected']} (score {r['score']:.3f}), time {r['used']}, approved by {r['approved_by']}")
s = ops.priority_sensitivity(tasks, {"time": 9}, w, delta=0.15)
print(f"robust {s['robust']} | marginal {s['marginal']} | {s['perturbations']} perturbations")
```

*Verified output (executed at build, 0.21s):*

```text
refused: priority weights are a mission-owner decision: record who approved them (approved_by)
OPTIMAL: selected ['T0', 'T1', 'T2', 'T5'] (score 1.913), time {'time': 8}, approved by mission operations board
robust ['T2', 'T5'] | marginal ['T0', 'T1', 'T6', 'T7'] | 6 perturbations
```

### 5.8 Fleet coordination over shared stations

Several satellites share the same antennas. `coordinate_fleet` solves the contact MILP of Chapter 11 over the whole
fleet and adds fleet-level statistics: the share of each satellite's backlog served and the number of competing window
pairs (overlapping windows at the same station).

```python
from quflow_space.core import astro
d = demo.build(0)
S, G = d["satellites"], d["stations"]
wins = astro.visibility_windows([s.elements() for s in S.values()], list(S), [g.site for g in G.values()], list(G), 86400.0, 30.0,
                                [g.mask_deg for g in G.values()])
stations = {g: {"antennas": x.antennas, "turnaround_s": x.turnaround_s} for g, x in G.items()}
fc = ops.coordinate_fleet(wins, stations, {k: 3 * v for k, v in d["backlog_gbit"].items()})
print(f"{fc['status']}: served {fc['volume_gbit']}")
print("unserved:", fc["unserved_gbit"])
print({k: fc[k] for k in fc if k not in ("status", "solver_status", "objective", "proof", "volume_gbit", "unserved_gbit", "contacts",
                                        "plan", "schedule", "station_utilisation", "windows")})
```

*Verified output (executed at build, 0.12s):*

```text
PARTIAL: served {'EO-2': 117.92, 'EO-1': 149.88, 'SAR-1': 173.55, 'EQ-1': 30.0}
unserved: {'EO-1': 30.12, 'EO-2': 62.08, 'EQ-1': 0.0, 'SAR-1': 186.45}
{'windows_considered': 67, 'windows_too_short': 1, 'violations': [], 'fleet': {'backlog_served_share': {'EO-1': 0.8326666666666667, 'EO-2': 0.6551111111111111, 'EQ-1': 1.0, 'SAR-1': 0.48208333333333336}, 'competing_window_pairs': 0, 'satellites_fully_served': ['EQ-1']}}
```

## Chapter 6 — Spacecraft health, thermal control and onboard computing

### 6.1 Reliability: the Weibull model

Component lifetimes are commonly modelled with a Weibull distribution with shape β and scale η (characteristic life):

```
R(t) = exp(−(t/η)^β)                                  reliability (survival)
h(t) = (β/η) (t/η)^(β−1)                              hazard rate
P(fail in (a, a+Δ] | survived to a) = 1 − R(a+Δ)/R(a)   conditional failure
```

β < 1 means infant mortality (the hazard falls with age), β = 1 means random failures (constant hazard, exponential)
and β > 1 means wear-out. Reaction wheels and batteries wear out, so β > 1 is typical. A risk register multiplies the
conditional failure probability by a consequence score, to rank where attention pays.

```python
units = {"reaction_wheel": {"age": 3.0, "beta": 2.0, "eta": 6.0, "consequence": 100.0},
         "battery":        {"age": 4.0, "beta": 3.0, "eta": 8.0, "consequence": 80.0},
         "star_tracker":   {"age": 2.0, "beta": 1.5, "eta": 7.0, "consequence": 70.0},
         "transponder":    {"age": 5.0, "beta": 1.0, "eta": 15.0, "consequence": 90.0}}
R = lambda t, b, e: math.exp(-((t / e) ** b))
u = units["reaction_wheel"]
p = 1 - R(u["age"] + 1, u["beta"], u["eta"]) / R(u["age"], u["beta"], u["eta"])
assert abs(p - ops.conditional_failure(u["age"], 1.0, u["beta"], u["eta"])) < 1e-12
print(f"reaction wheel at 3 y: P(fail within 1 y) = {p:.4f} by hand")
for row in ops.risk_register(units, 1.0):
    print(f"  {row['unit']:15s} P {row['failure_prob']:.4f}  consequence {row['consequence']:5.0f}  expected loss {row['expected_loss']:6.2f}  {row['hazard']}")
```

*Verified output (executed at build, 0.00s):*

```text
reaction wheel at 3 y: P(fail within 1 y) = 0.1767 by hand
  reaction_wheel  P 0.1767  consequence   100  expected loss  17.67  wear-out
  battery         P 0.1123  consequence    80  expected loss   8.99  wear-out
  star_tracker    P 0.1200  consequence    70  expected loss   8.40  wear-out
  transponder     P 0.0645  consequence    90  expected loss   5.80  constant
```

### 6.2 Maintenance selection: a knapsack solved by exact DP

Maintenance actions (rebalancing a wheel, reconditioning a battery, recalibrating a star tracker) each reduce a unit's
failure probability by a factor, and each costs operator minutes. Choosing actions within the minutes available is a
0/1 knapsack:

```
maximise  Σ_a reduction_a · P_unit(a) · consequence_unit(a) · y_a     subject to   Σ_a minutes_a · y_a ≤ M
```

With integer minutes it is solved exactly by dynamic programming in O(n·M), the standard knapsack recursion
V[i, m] = max(V[i−1, m], V[i−1, m − w_i] + v_i). A greedy ratio rule is shown for comparison.

```python
acts_m = {"rebalance":        {"unit": "reaction_wheel", "minutes": 30, "reduction": 0.5},
          "recondition":      {"unit": "battery", "minutes": 40, "reduction": 0.6},
          "recalibrate":      {"unit": "star_tracker", "minutes": 20, "reduction": 0.4},
          "switch_redundant": {"unit": "transponder", "minutes": 35, "reduction": 0.7}}
for minutes in (50, 75, 100):
    r = ops.maintenance_plan(acts_m, units, minutes)
    print(f"{minutes:3d} min: {r['status']} ({r['proof']}) {r['chosen']} avoids {r['loss_avoided']:.3f}; "
          f"greedy {r['greedy']} avoids {r['greedy_loss_avoided']:.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
 50 min: OPTIMAL (dynamic programming over integer minutes (exact)) ['rebalance', 'recalibrate'] avoids 12.196; greedy ['rebalance', 'recalibrate'] avoids 12.196
 75 min: OPTIMAL (dynamic programming over integer minutes (exact)) ['rebalance', 'recondition'] avoids 14.227; greedy ['rebalance', 'recalibrate'] avoids 12.196
100 min: OPTIMAL (dynamic programming over integer minutes (exact)) ['rebalance', 'recalibrate', 'recondition'] avoids 17.587; greedy ['rebalance', 'recalibrate', 'recondition'] avoids 17.587
```

### 6.3 Thermal-aware scheduling

Chapter 4 showed that the exact thermal step is linear: T_{t+1} = a T_t + (1 − a)(T_s + Q_t/G). If the heat Q_t is a
linear function of binary start variables, T_t is too. The temperature band then becomes ordinary linear constraints,
and the thermal schedule is still a MILP:

```
T_{t+1} = a T_t + (1 − a) T_s + (1 − a)/G · (Q_base[t] + Σ_a heat_a · Σ_{t₀ covers t} x[a,t₀])
T_min ≤ T_t ≤ T_max   for every slot boundary t
```

The model sees how heat accumulates over consecutive activities. It will space two hot activities apart, rather than
just limit them per slot.

```python
from quflow_space.core.simulation import ThermalModel
th = ThermalModel()
hot = {f"burst{k}": {"duration": 5, "windows": [(0, 50)], "value": 3 - k * 0.5, "heat_w": 900} for k in range(3)}
r = ops.thermal_schedule(hot, 60, 60.0, th, 30.0, [60.0] * 60)
print(f"{r['status']}: value {r['value']:g}, plan {r['plan']}, dropped {r['dropped']}")
print(f"max temperature {r['max_temp_c']:.2f} °C (limit {th.t_max_c:g}); decay factor per slot a = {r['decay_per_slot']}")
a5 = r["decay_per_slot"] ** 5
T_inf = th.equilibrium(60.0 + 900.0)
print(f"by hand: one 5-slot burst from 30 °C heads for {T_inf:.0f} °C and rises (1 − a⁵)(T∞ − T₀) = {(1 - a5) * (T_inf - 30.0):.1f} K")
print(f"between bursts the node relaxes towards the base equilibrium {th.equilibrium(60.0):.0f} °C with τ = {th.capacity_j_per_k / th.conductance_w_per_k / 3600:.1f} h")
```

*Verified output (executed at build, 0.41s):*

```text
OPTIMAL: value 5.5, plan {'burst1': 0, 'burst0': 48}, dropped ['burst2']
max temperature 39.56 °C (limit 40); decay factor per slot a = 0.997004
by hand: one 5-slot burst from 30 °C heads for 460 °C and rises (1 − a⁵)(T∞ − T₀) = 6.4 K
between bursts the node relaxes towards the base equilibrium 10 °C with τ = 5.6 h
```

### 6.4 Onboard computing: schedulability and processor packing

Periodic onboard tasks (attitude control, compression, housekeeping) have a worst-case execution time C_i and a period
T_i, so a utilisation U_i = C_i/T_i. Classic results decide whether a processor can run a set of tasks:

- **EDF** (earliest deadline first, dynamic priorities) schedules any set with Σ U_i ≤ 1. The bound is exact.
- **RM** (rate monotonic, fixed priorities) is guaranteed by the Liu–Layland bound Σ U_i ≤ n(2^(1/n) − 1), which
  tends to ln 2 ≈ 0.693. It is sufficient, not necessary.

Assigning tasks to the fewest processors under the bound is bin packing. The SDK solves it as a MILP and compares it
with first-fit decreasing (FFD). ⌈Σ U⌉ is a lower bound on the processor count.

```python
rnd = random.Random(3)
tasks_cpu = {f"t{i}": {"wcet": rnd.randint(2, 7), "period": rnd.choice([10, 20, 25])} for i in range(7)}
U = sum(t["wcet"] / t["period"] for t in tasks_cpu.values())
print(f"total utilisation {U:.3f} → at least {math.ceil(U - 1e-9)} processors")
for pol in ("EDF", "RM"):
    r = ops.processor_assignment(tasks_cpu, 5, policy=pol)
    print(f"  {pol}: {r['status']} {r['processors_used']} processors (bound per processor {r['bound']:.4f}); FFD {r['ffd_processors']}; "
          f"utilisation {dict((k, round(v, 3)) for k, v in r['utilisation'].items())}")
for n in (1, 2, 3, 5, 10, 100):
    print(f"  Liu–Layland n = {n:3d}: {n * (2 ** (1 / n) - 1):.4f}")
```

*Verified output (executed at build, 0.04s):*

```text
total utilisation 2.530 → at least 3 processors
  EDF: OPTIMAL 3 processors (bound per processor 1.0000); FFD 3; utilisation {0: 0.97, 1: 0.6, 2: 0.96}
  RM: OPTIMAL 4 processors (bound per processor 0.7286); FFD 4; utilisation {1: 0.61, 2: 0.6, 3: 0.72, 4: 0.6}
  Liu–Layland n =   1: 1.0000
  Liu–Layland n =   2: 0.8284
  Liu–Layland n =   3: 0.7798
  Liu–Layland n =   5: 0.7435
  Liu–Layland n =  10: 0.7177
  Liu–Layland n = 100: 0.6956
```

Compute jobs that are not periodic (an image-processing batch, a model update) are packed onto processors with a
multiple-knapsack MILP over CPU, memory and power.

```python
jobs = {"cloud-mask": {"cpu": 2, "mem_gb": 1, "power_w": 6, "value": 5}, "ndvi": {"cpu": 1, "mem_gb": 1, "power_w": 4, "value": 3},
        "compress": {"cpu": 3, "mem_gb": 2, "power_w": 9, "value": 6}, "ship-detect": {"cpu": 4, "mem_gb": 3, "power_w": 12, "value": 8},
        "flood-pre": {"cpu": 2, "mem_gb": 4, "power_w": 7, "value": 7}}
procs = {"OBC": {"cpu": 4, "mem_gb": 4, "power_w": 12}, "GPU": {"cpu": 6, "mem_gb": 6, "power_w": 20}}
r = ops.compute_allocation(jobs, procs)
print(f"{r['status']}: value {r['value']:g}, assignment {r['assignment']}, unassigned {r['unassigned']}")
print("load:", r["load"])
```

*Verified output (executed at build, 0.06s):*

```text
OPTIMAL: value 23, assignment {'cloud-mask': 'GPU', 'flood-pre': 'GPU', 'ndvi': 'GPU', 'ship-detect': 'OBC'}, unassigned ['compress']
load: {'OBC': {'cpu': 4, 'mem_gb': 3, 'power_w': 12}, 'GPU': {'cpu': 5, 'mem_gb': 6, 'power_w': 17}}
```

### 6.5 Reconfiguration under power and heat limits

When power or heat rejection drops (a degraded panel, a hot season), each subsystem must choose a mode. It is a
multiple-choice knapsack: exactly one mode per subsystem, total power and heat within the limits, required capabilities
met, total capability maximised.

```python
subs = {"payload": {"full": {"power_w": 60, "heat_w": 50, "capability": 10, "imaging": 1}, "reduced": {"power_w": 30, "heat_w": 25, "capability": 6, "imaging": 1},
                    "off": {"power_w": 0, "heat_w": 0, "capability": 0}},
        "radio": {"high-rate": {"power_w": 45, "heat_w": 40, "capability": 6, "downlink": 1}, "low-rate": {"power_w": 15, "heat_w": 12, "capability": 2, "downlink": 1}},
        "heater": {"on": {"power_w": 10, "heat_w": 10, "capability": 1}, "eco": {"power_w": 4, "heat_w": 4, "capability": 0.5}}}
for p_w in (120, 80, 50):
    r = ops.best_configuration(subs, p_w, 100, required={"downlink": 1})
    print(f"power {p_w:3d} W: {r['status']} capability {r.get('capability')} modes {r.get('modes')} ({r.get('power_w')} W, {r.get('heat_w')} W heat)")
print("all combinations ranked (top 3 at 80 W):", [(x["modes"], x["capability"]) for x in ops.enumerate_configurations(subs, 80, 100, {"downlink": 1})[:3]])
```

*Verified output (executed at build, 0.04s):*

```text
power 120 W: OPTIMAL capability 17.0 modes {'heater': 'on', 'payload': 'full', 'radio': 'high-rate'} (115 W, 100 W heat)
power  80 W: OPTIMAL capability 12.5 modes {'heater': 'eco', 'payload': 'full', 'radio': 'low-rate'} (79 W, 66 W heat)
power  50 W: OPTIMAL capability 8.5 modes {'heater': 'eco', 'payload': 'reduced', 'radio': 'low-rate'} (49 W, 41 W heat)
all combinations ranked (top 3 at 80 W): [({'heater': 'eco', 'payload': 'full', 'radio': 'low-rate'}, 12.5), ({'heater': 'eco', 'payload': 'reduced', 'radio': 'high-rate'}, 12.5), ({'heater': 'on', 'payload': 'reduced', 'radio': 'low-rate'}, 9.0)]
```

### 6.6 Diagnosis, trends and recovery candidates

**Diagnosis.** Given prior probabilities of faults and a set of tests, each with a cost and the faults it can reveal,
the best next test is the one with the highest **information gain per unit cost**. The uncertainty is measured by
entropy:

```
H = −Σ_f p_f log₂ p_f           (bits)
gain(test) = H(prior) − E[H(posterior | test outcome)]
```

`diagnostic_tree` builds the whole test tree greedily on gain/cost and reports its expected cost against testing in the
listed order.

**Trends.** `time_to_limit` fits a least-squares line y = a + b t to telemetry and reports when it crosses a limit:
t* = (limit − a)/b, valid only if the slope points towards the limit.

**Recovery.** `response_plan` lists candidate recovery steps whose preconditions hold, holds back the others with
reasons, and always sets `requires_approval`. It never executes anything.

```python
pri = {"wheel": 0.5, "sensor": 0.3, "power": 0.2}
tests = {"spin-test": {"cost": 1.0, "faults": ["wheel"]}, "bus-voltage": {"cost": 1.0, "faults": ["power"]},
         "sensor-swap": {"cost": 2.0, "faults": ["sensor", "wheel"]}}
dt_ = ops.diagnostic_tree(pri, tests)
H = -sum(p * math.log2(p) for p in pri.values())
print(f"prior entropy {H:.4f} bits (SDK {dt_['prior_entropy_bits']}); expected cost {dt_['expected_cost']} vs listed order {dt_['listed_order_expected_cost']}")
tl = ops.time_to_limit([0, 1, 2, 3, 4, 5], [10.0, 9.5, 9.1, 8.4, 8.0, 7.6], 5.0)
print(f"battery voltage trend {tl['slope']:+.3f} V/day → reaches 5.0 V on day {tl['time_of_limit']:.1f} ({tl['remaining']:.1f} days left)")
rp = ops.response_plan("wheel_fault", {"wheel_fault": [{"step": "switch to backup wheel", "requires": ["backup_ok"]},
                                                      {"step": "power-cycle the wheel", "requires": ["thermal_ok"]}]}, {"backup_ok": True})
print("candidates:", [x["step"] for x in rp["candidate_steps"]], "| held back:", [(x["step"], x["missing_preconditions"]) for x in rp["held_back"]],
      "| requires approval:", rp["requires_approval"])
```

*Verified output (executed at build, 0.00s):*

```text
prior entropy 1.4855 bits (SDK 1.4855); expected cost 1.5 vs listed order 1.8
battery voltage trend -0.491 V/day → reaches 5.0 V on day 10.2 (5.2 days left)
candidates: ['switch to backup wheel'] | held back: [('power-cycle the wheel', ['thermal_ok'])] | requires approval: True
```

> **Guardrail.** Everything in this part is advisory. A schedule, a power plan, a reconfiguration or a recovery step
> goes to the operator's mission control, which commands the spacecraft with certified tools. `refuse_if_authority`
> refuses `command_spacecraft`, `upload_command`, `attitude_control` and `safe_mode_override` for every role.

**Labs:** use cases 5–6 (operations MILP against greedy, the power LP, the independent checker, IIS explanations,
approved priorities, Weibull risk, DP maintenance, the thermal MILP, EDF/RM packing, and diagnosis).

---

# Part 3 — Mission Planning and Trajectories (§3.2)

Mission planning turns a goal (an orbit, a rendezvous, a planet) into a sequence of launch, transfer and manoeuvre
decisions within a propellant budget, a schedule and a risk appetite. QUFlow plans and compares. The launch provider
decides whether to launch, and the operator's flight dynamics team plans and executes the real manoeuvres.

## Chapter 7 — Launch windows and range constraints

### 7.1 Launch azimuth

A launch site at latitude φ can reach directly only orbits with inclination i ≥ |φ| (and ≤ 180° − |φ|). The inertial
azimuth A (measured from north) that puts the rocket into a plane of inclination i follows from spherical trigonometry:

```
cos i = cos φ · sin A        ⇒        sin A = cos i / cos φ
```

If |cos i / cos φ| > 1 there is no direct solution: the vehicle must perform a plane change, which costs
Δv = 2 v sin(Δi/2), several hundred m/s per degree in LEO. Each reachable plane has two solutions: A (ascending pass,
heading north-east or north-west) and 180° − A (descending pass).

The Earth's rotation contributes v_rot = 465.1 m/s · cos φ eastward. Near the equator (the Malindi coast is at −3°)
an eastward launch gains almost the full 465 m/s. That is why equatorial sites are valuable for GEO and for
low-inclination orbits.

```python
from quflow_space.mission.launch import azimuth_deg
for name, lat in (("Malindi coast", -2.99), ("mid-latitude site", 28.5), ("high-latitude site", 62.8)):
    row = []
    for inc in (0.0, 10.0, 53.0, 97.6):
        c = math.cos(math.radians(inc)) / math.cos(math.radians(lat))
        az = azimuth_deg(lat, inc)
        if abs(c) <= 1:
            assert abs(az - math.degrees(math.asin(c)) % 360) < 1e-9
            row.append(f"{inc:5.1f}° → {az:6.2f}°/{(180 - az) % 360:6.2f}°")
        else:
            assert az is None
            row.append(f"{inc:5.1f}° → none")
    print(f"{name:18s} ({lat:+.2f}°, rotation {465.1 * math.cos(math.radians(lat)):.0f} m/s): " + " | ".join(row))
```

*Verified output (executed at build, 0.00s):*

```text
Malindi coast      (-2.99°, rotation 464 m/s):   0.0° → none |  10.0° →  80.45°/ 99.55° |  53.0° →  37.06°/142.94° |  97.6° → 352.39°/187.61°
mid-latitude site  (+28.50°, rotation 409 m/s):   0.0° → none |  10.0° → none |  53.0° →  43.22°/136.78° |  97.6° → 351.34°/188.66°
high-latitude site (+62.80°, rotation 213 m/s):   0.0° → none |  10.0° → none |  53.0° → none |  97.6° → 343.18°/196.82°
```

### 7.2 When the plane passes over the site

The target orbit plane is fixed in inertial space (apart from J2 drift); the site rotates with the Earth. The site lies
in the plane twice a day, once on the ascending side and once on the descending side, when its inertial longitude
(θ_G(t) + λ_site) satisfies

```
sin(α − Ω) = tan φ / tan i,     with α the site's right ascension
```

`launch_opportunities` finds these crossings on a time grid over several days, applies the J2 drift of the target
plane (Ω̇ from Chapter 1), and labels each one with its azimuth, the target RAAN, a range-safety check (whether the
azimuth is inside the site's allowed band) and a weather probability.

### 7.3 Window width from a Δv allowance

A launch exactly at the crossing needs no correction. Launching Δt early or late misplaces the RAAN by
ΔΩ = ω⊕ Δt (ω⊕ = 7.2921 × 10⁻⁵ rad/s), which the vehicle or spacecraft must correct. The angle θ between the actual and
target planes (same inclination i, nodes ΔΩ apart) is

```
cos θ = cos² i + sin² i cos ΔΩ          and the correction costs     Δv = 2 v sin(θ/2)
```

Invert for a Δv allowance: θ = 2 asin(Δv / 2v), then ΔΩ = acos((cos θ − cos² i)/sin² i), and the window half-width is
ΔΩ/ω⊕. For an SSO a 50 m/s allowance gives about ±90 s. That is why sun-synchronous launches have windows of a minute
or two, not hours.

```python
from quflow_space.mission import launch_opportunities, best_window, raan_error_dv, window_half_width_s
alt, inc = 550.0, 97.6
v = astro.circular_speed(alt)
for dv_ms in (10, 50, 100):
    th_ = 2 * math.asin(dv_ms / 1000 / (2 * v))
    ci, si = math.cos(math.radians(inc)), math.sin(math.radians(inc))
    dO = math.acos((math.cos(th_) - ci ** 2) / si ** 2)
    half = dO / 7.2921159e-5
    assert abs(half - window_half_width_s(alt, inc, dv_ms / 1000)) < 0.5
    print(f"Δv allowance {dv_ms:3d} m/s → window ±{half:6.1f} s (RAAN error {math.degrees(dO):.3f}°, check {raan_error_dv(alt, inc, math.degrees(dO)) * 1000:.1f} m/s)")
```

*Verified output (executed at build, 0.00s):*

```text
Δv allowance  10 m/s → window ±  18.2 s (RAAN error 0.076°, check 10.0 m/s)
Δv allowance  50 m/s → window ±  91.2 s (RAAN error 0.381°, check 50.0 m/s)
Δv allowance 100 m/s → window ± 182.4 s (RAAN error 0.762°, check 100.0 m/s)
```

### 7.4 Choosing a window under range and weather constraints

A range allows only certain azimuths: it must not overfly populated areas, and debris must fall into the sea. The
synthetic Malindi-coast range allows 90°–200°, which rejects the north-westerly ascending passes to SSO. Weather enters
as a per-day probability of acceptable conditions (a PREDICTION). `best_window` keeps the opportunities that pass the
range check and meet a minimum weather probability, then picks one by a stated rule: the earliest, or the best
weather.

```python
lo = launch_opportunities({"lat": -2.99, "lon": 40.19, "az_min": 90.0, "az_max": 200.0}, 550.0, 97.6, 40.0, 3.0,
                          dv_allow_km_s=0.05, weather={0: 0.55, 1: 0.8, 2: 0.9})
print(f"{lo['status']}: RAAN drift {lo['raan_drift_deg_per_day']:+.4f} °/day, window ±{lo['window_half_width_s']:.0f} s")
for o in lo["opportunities"]:
    print(f"  day {o['day']} {o['kind']:10s} t {o['t_s'] / 3600:6.2f} h  azimuth {o['azimuth_deg']:6.2f}°  range ok {o['range_ok']!s:5s}  P(weather) {o['p_weather']}")
for rule in ("earliest", "weather"):
    b = best_window(lo["opportunities"], 0.75, rule=rule)
    c = b["choice"]
    print(f"rule {rule:8s}: {b['status']} → day {c['day']} {c['kind']} at {c['t_s'] / 3600:.2f} h (rejected by range {b['rejected_range']}, candidates {b['candidates']})")
print(lo["note"])
```

*Verified output (executed at build, 0.02s):*

```text
OK: RAAN drift +0.9866 °/day, window ±91 s
  day 0 descending t   0.12 h  azimuth 187.61°  range ok True   P(weather) 0.55
  day 0 ascending  t  12.18 h  azimuth 352.39°  range ok False  P(weather) 0.55
  day 1 descending t  24.12 h  azimuth 187.61°  range ok True   P(weather) 0.8
  day 1 ascending  t  36.18 h  azimuth 352.39°  range ok False  P(weather) 0.8
  day 2 descending t  48.12 h  azimuth 187.61°  range ok True   P(weather) 0.9
  day 2 ascending  t  60.18 h  azimuth 352.39°  range ok False  P(weather) 0.9
rule earliest: OPTIMAL → day 1 descending at 24.12 h (rejected by range 3, candidates 2)
rule weather : OPTIMAL → day 2 descending at 48.12 h (rejected by range 3, candidates 2)
decision support only: the launch go/no-go is made by the launch provider and range safety authority
```

The go/no-go itself is refused for every role, because it belongs to the launch provider and range safety:

```python
try:
    refuse_if_authority("launch_go")
except FlightAuthorityRefused as e:
    print("launch_go →", e)
r = launch_opportunities({"lat": 28.5, "lon": -80.6}, 400.0, 10.0, 0.0, 1.0)
print("10° from a 28.5° site:", r["status"], "|", r["why"])
```

*Verified output (executed at build, 0.00s):*

```text
launch_go → 'launch_go' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only
10° from a 28.5° site: INFEASIBLE | inclination 10.0° is not reachable by direct ascent from latitude 28.5°: a 18.50° plane change (2465 m/s) would be needed
```

## Chapter 8 — Orbit transfers, plane changes and manoeuvre planning

### 8.1 The vis-viva equation

Every impulsive transfer is built from one equation, which follows from conservation of energy on a Kepler orbit of
semi-major axis a:

```
v² / 2 − μ / r = −μ / (2a)        ⇒        v = √( μ (2/r − 1/a) )          (vis-viva)
```

### 8.2 Hohmann transfer

A Hohmann transfer between circular orbits r₁ < r₂ uses an ellipse tangent to both, with a_t = (r₁ + r₂)/2:

```
Δv₁ = √(μ(2/r₁ − 1/a_t)) − √(μ/r₁)          at perigee, raising apogee to r₂
Δv₂ = √(μ/r₂) − √(μ(2/r₂ − 1/a_t))          at apogee, circularising
TOF = π √(a_t³ / μ)                          half the transfer ellipse
```

It is the two-impulse minimum for coplanar circular orbits whenever r₂/r₁ < 11.94.

### 8.3 Plane changes, and where to do them

Rotating the velocity vector v by an angle Δi costs

```
Δv = 2 v sin(Δi / 2)
```

so plane changes are cheapest where the spacecraft is slowest, at the apoapsis of the transfer. Combining a plane
change with a burn that also changes speed (v_a → v_b) costs less than doing them separately (law of cosines):

```
Δv_comb = √( v_a² + v_b² − 2 v_a v_b cos Δi )
```

Best of all is to **split** the plane change between the two burns, s·Δi at the first and (1 − s)·Δi at the second,
and to choose s to minimise the total:

```
Δv(s) = √(v₁² + v_p² − 2v₁v_p cos(sΔi)) + √(v₂² + v_a² − 2v₂v_a cos((1 − s)Δi))
```

For LEO → GEO with Δi = 28.5° the optimum puts only a few per cent of the plane change at perigee and saves over
1 km/s compared with doing it all at GEO.

### 8.4 Bi-elliptic transfers

A bi-elliptic transfer goes out to an intermediate radius r_b > r₂, then comes back down to r₂, using three burns. For
ratios r₂/r₁ > 11.94 it can beat the Hohmann transfer, and above 15.58 it always does for a large enough r_b. It takes
much longer. With a plane change, the change is made at r_b, where the speed is lowest.

### 8.5 Electric propulsion: Edelbaum's approximation

Low thrust spirals slowly between circular orbits. Edelbaum's analytic result for a transfer between circular orbits
with speeds v₁ and v₂ and a total plane change Δi is

```
Δv = √( v₁² + v₂² − 2 v₁ v₂ cos(π/2 · Δi) )
```

The propellant follows from the rocket equation with a much higher Isp (1 500 s or more). The time follows from the
thrust: t ≈ m_p · c / F. The result is far less propellant but weeks or months in transit, so no transfer dominates
another. The SDK reports the **propellant–time Pareto front**, not one "best" transfer.

```python
from quflow_space.mission import compare_transfers
r1, r2 = astro.RE + 400.0, astro.RE + 35786.0
mu = astro.MU
at = (r1 + r2) / 2
dv1 = math.sqrt(mu * (2 / r1 - 1 / at)) - math.sqrt(mu / r1)
dv2 = math.sqrt(mu / r2) - math.sqrt(mu * (2 / r2 - 1 / at))
print(f"Hohmann 400 km → GEO by hand: {dv1 * 1000:.1f} + {dv2 * 1000:.1f} = {(dv1 + dv2) * 1000:.1f} m/s in {math.pi * math.sqrt(at ** 3 / mu) / 3600:.2f} h")
r = compare_transfers(400.0, 35786.0, 28.5, 1000.0, 320.0, low_thrust={"thrust_n": 0.5, "isp_s": 1500})
for o in r["options"]:
    print(f"  {o['strategy']:48s} {o['dv_km_s']:6.3f} km/s  {o['propellant_kg']:6.1f} kg  {o['tof_days']:7.2f} d")
print("propellant–time front:", r["front"])
```

*Verified output (executed at build, 0.00s):*

```text
Hohmann 400 km → GEO by hand: 2397.5 + 1456.5 = 3854.0 m/s in 5.29 h
  Hohmann + plane change at outer orbit             5.368 km/s   819.2 kg     0.22 d
  Hohmann, plane change split 0.078/0.922           4.196 km/s   737.4 kg     0.22 d
  bi-elliptic rb = 1.5·r_max + plane change at rb   5.178 km/s   808.0 kg     1.07 d
  bi-elliptic rb = 2·r_max + plane change at rb     5.051 km/s   800.0 kg     1.48 d
  bi-elliptic rb = 3·r_max + plane change at rb     4.895 km/s   789.8 kg     2.40 d
  low thrust (Edelbaum)                             5.898 km/s   330.3 kg   112.47 d
propellant–time front: ['low thrust (Edelbaum)', 'Hohmann, plane change split 0.078/0.922']
```

Read the table. Doing all 28.5° at GEO costs about 5.37 km/s. The optimal split costs about 4.20 km/s. Edelbaum's
low-thrust transfer needs more Δv (5.90 km/s) but less than half the propellant (330 kg against 737 kg), at the price
of nearly four months. The front keeps exactly those two: the cheapest in propellant, and the fastest at its
propellant level.

### 8.6 Manoeuvre planning within the rocket-equation budget

A mission has required events (orbit raise, disposal) and optional ones (phasing, inclination trim), each with
alternative options of different Δv and risk. The Δv budget comes from the rocket equation. Choosing options is a
multiple-choice knapsack:

```
variables   y[e,o] ∈ {0,1}: event e uses option o
            Σ_o y[e,o] = 1  for required events;   ≤ 1  for optional events
budget      Σ_{e,o} Δv[e,o] · y[e,o] ≤ c ln(m₀ / m_dry)
objective   min Σ Δv · y   or   max Σ value_e · y − risk penalty
```

If the required events alone exceed the budget, the plan is INFEASIBLE and says by how much.

```python
from quflow_space.mission import manoeuvre_plan
ev = {"orbit_raise": {"required": True, "options": {"single": {"dv_m_s": 20.0}, "two_burn": {"dv_m_s": 25.0, "risk": 0.05}}},
      "phasing": {"required": False, "value": 5.0, "options": {"fast": {"dv_m_s": 12.0}, "slow": {"dv_m_s": 4.0}}},
      "inclination_trim": {"required": False, "value": 3.0, "options": {"trim": {"dv_m_s": 18.0}}},
      "disposal": {"required": True, "options": {"lower_perigee": {"dv_m_s": 40.0}}}}
for dry in (114.0, 117.0, 119.0):
    budget = astro.delta_v_from_propellant(220, 120.0, 120.0 - dry) * 1000
    r = manoeuvre_plan(ev, 120.0, dry, 220, objective="max_value")
    print(f"dry {dry:g} kg → budget {budget:5.1f} m/s: {r['status']}", r.get("plan") if r["status"] == "OPTIMAL" else r.get("why"))
```

*Verified output (executed at build, 0.04s):*

```text
dry 114 kg → budget 110.7 m/s: OPTIMAL {'disposal': 'lower_perigee', 'inclination_trim': 'trim', 'orbit_raise': 'single', 'phasing': 'slow'}
dry 117 kg → budget  54.6 m/s: INFEASIBLE required events need at least 60.0 m/s; budget 54.6 m/s
dry 119 kg → budget  18.1 m/s: INFEASIBLE required events need at least 60.0 m/s; budget 18.1 m/s
```

Station-keeping is a small, regular manoeuvre. A semi-major axis error Δa makes a satellite drift along-track by
−3πΔa per orbit relative to its slot. A tangential burn of Δv = n·Δa/2 corrects it:

```python
from quflow_space.mission import maintenance_dv
n550 = math.sqrt(astro.MU / (astro.RE + 550.0) ** 3)
for da in (0.1, 0.5, 2.0):
    m = maintenance_dv(n550, da)
    print(f"Δa {da:4.1f} km: drift {m['drift_km_per_orbit']:+8.3f} km/orbit (−3πΔa = {-3 * math.pi * da:+.3f}), correction {m['correction_dv_m_s']:.4f} m/s (nΔa/2 = {n550 * da / 2 * 1000:.4f})")
```

*Verified output (executed at build, 0.00s):*

```text
Δa  0.1 km: drift   -0.942 km/orbit (−3πΔa = -0.942), correction 0.0547 m/s (nΔa/2 = 0.0547)
Δa  0.5 km: drift   -4.712 km/orbit (−3πΔa = -4.712), correction 0.2737 m/s (nΔa/2 = 0.2737)
Δa  2.0 km: drift  -18.850 km/orbit (−3πΔa = -18.850), correction 1.0948 m/s (nΔa/2 = 1.0948)
```

## Chapter 9 — Relative motion, formation flying and interplanetary trajectories

### 9.1 The Clohessy–Wiltshire equations

Close to a target in a circular orbit with mean motion n, the motion of a chaser in the target's local frame is
linear. Take x radial (outward), y along-track and z cross-track:

```
ẍ − 3n²x − 2nẏ = 0
ÿ + 2nẋ = 0
z̈ + n²z = 0
```

Their closed-form solution is a linear map of the initial state (the state transition matrix Φ(t)). With s = sin nt and
c = cos nt:

```
x(t) = (4 − 3c) x₀ + (s/n) ẋ₀ + (2/n)(1 − c) ẏ₀
y(t) = 6(s − nt) x₀ + y₀ − (2/n)(1 − c) ẋ₀ + ((4s − 3nt)/n) ẏ₀
z(t) = c z₀ + (s/n) ż₀
```

Three results are worth remembering. The secular (growing) part of y(t) is −(6n x₀ + 3ẏ₀) t, so:

- a chaser released **at rest** 1 km below the target (x₀ = −1, ẏ₀ = 0) drifts **ahead** by 12π ≈ 37.7 km per orbit;
- a chaser on a **circular orbit** 1 km lower (ẏ₀ = −(3/2) n x₀) drifts ahead by 3π ≈ 9.4 km per orbit, the same
  −3πΔa drift as in station-keeping;
- a chaser with ẏ₀ = −2n x₀ has no secular drift. Its relative orbit is a closed ellipse, which is how passive
  safety ellipses and formation slots (`pco_state`) are built.

### 9.2 Two-impulse targeting

To go from state (r₀, v₀) to position r_f in time T, split Φ into position and velocity blocks,
r(T) = Φ_rr r₀ + Φ_rv v₀⁺, and solve for the velocity needed just after the first burn:

```
v₀⁺ = Φ_rv⁻¹ (r_f − Φ_rr r₀)        Δv₁ = v₀⁺ − v₀
Δv₂ = v_f − v(T)                     (to arrive at rest, or at a desired v_f)
```

Φ_rv is singular at certain T (multiples of the orbit period), so the SDK sweeps T and reports the best.

```python
import numpy as np
from quflow_space.mission import propagate_cw, two_impulse, best_transfer_time, min_fuel_lp
n = n550
for label, vy in (("at rest", 0.0), ("circular orbit", 1.5 * n), ("closed ellipse", 2.0 * n)):
    after = propagate_cw(n, [-1.0, 0.0, 0.0, 0.0, vy, 0.0], 2 * math.pi / n)
    print(f"1 km below, {label:14s} (ẏ₀ = {vy * 1000:.4f} m/s): one orbit later x {after[0]:+.4f} km, y {after[1]:+8.4f} km")
print(f"theory: 12π = {12 * math.pi:.4f}, 3π = {3 * math.pi:.4f}, 0")
r = two_impulse(n, np.array([1.0, -2.0, 0.3, 0, 0, 0]), [0, 0, 0], 1800.0)
xf = propagate_cw(n, np.r_[[1.0, -2.0, 0.3], r["dv1"]], 1800.0)
print(f"two-impulse in 1800 s: Δv₁ {np.linalg.norm(r['dv1']) * 1000:.3f} m/s, Δv₂ {np.linalg.norm(r['dv2']) * 1000:.3f} m/s; miss {np.linalg.norm(xf[:3]) * 1e3:.2e} m")
b = best_transfer_time(n, [1.0, -2.0, 0.3, 0, 0, 0], [0, 0, 0], 300.0, 1.5 * 2 * math.pi / n, 200)["best"]
print(f"best T in the sweep: {b['T_s']:.0f} s → {b['dv_total_m_s']:.3f} m/s")
```

*Verified output (executed at build, 0.02s):*

```text
1 km below, at rest        (ẏ₀ = 0.0000 m/s): one orbit later x -1.0000 km, y +37.6991 km
1 km below, circular orbit (ẏ₀ = 1.6422 m/s): one orbit later x -1.0000 km, y  +9.4248 km
1 km below, closed ellipse (ẏ₀ = 2.1896 m/s): one orbit later x -1.0000 km, y  +0.0000 km
theory: 12π = 37.6991, 3π = 9.4248, 0
two-impulse in 1800 s: Δv₁ 2.583 m/s, Δv₂ 1.784 m/s; miss 8.88e-13 m
best T in the sweep: 4016 s → 3.287 m/s
```

### 9.3 Minimum-fuel trajectories as a linear programme

Discretise [0, T] into N segments with an impulse u_k at each node. The CW map is linear, so the final state is linear
in the impulses: x_N = Φ(T) x₀ + Σ_k Φ(T − t_k) B u_k. Write u_k = u_k⁺ − u_k⁻ with both parts ≥ 0, and minimising fuel
becomes an LP:

```
minimise    Σ_k Σ_axes (u⁺ + u⁻)                 (the L1 norm: sum of per-axis impulses)
subject to  x_N = target state                   (6 equalities)
            0 ≤ u± ≤ u_max
            |z_k| ≤ w  (cross-track approach corridor),  stay-behind half-space   (optional linear path constraints)
            keep-out sphere: non-convex, so it is checked at the nodes afterwards and reported, not imposed
```

The L1 norm is an upper bound on the true Euclidean Δv and is what per-axis thrusters actually spend. The LP's optimum
is exact for this model, and every path constraint is checked at the nodes afterwards.

```python
for corridor in (None, 0.2, 0.1):
    lp = min_fuel_lp(n, [1.0, -2.0, 0.3, 0, 0, 0], [0, 0, 0, 0, 0, 0], 2400.0, 24, u_max_m_s=2.0, corridor_km=corridor)
    print(f"corridor {corridor}: {lp['status']} Σ|u| = {lp.get('dv_l1_m_s')} m/s with {len(lp.get('burns', []))} burns; keep-out violations {lp.get('keep_out_violations')}")
print(lp["model"])
```

*Verified output (executed at build, 0.14s):*

```text
corridor None: OPTIMAL Σ|u| = 5.37781 m/s with 5 burns; keep-out violations []
corridor 0.2: OPTIMAL Σ|u| = 7.07063 m/s with 5 burns; keep-out violations []
corridor 0.1: OPTIMAL Σ|u| = 9.05092 m/s with 5 burns; keep-out violations []
Clohessy–Wiltshire linearised relative motion about a circular orbit; valid for separations much smaller than the orbit radius
```

### 9.4 Formation slots: an assignment problem

Assigning n deputies to n formation slots so that the total Δv is minimal is a linear assignment problem. The Hungarian
algorithm solves it exactly in O(n³). A greedy rule (each deputy takes its cheapest free slot) can be much worse.

```python
from quflow_space.mission import assign_slots, pco_state
rnd = random.Random(4)
agents = {f"d{i}": [rnd.uniform(-1, 1), rnd.uniform(-2, 2), rnd.uniform(-0.5, 0.5), 0, 0, 0] for i in range(6)}
slots = {f"s{j}": list(pco_state(n, 0.6, 60.0 * j)) for j in range(6)}
r = assign_slots(n, agents, slots, 1800.0)
print(f"{r['status']} ({r['proof']}): total {r['total_dv_m_s']:.3f} m/s vs greedy {r['greedy_dv_m_s']:.3f} m/s")
print("assignment:", r["assignment"])
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL (Hungarian algorithm (exact)): total 11.952 m/s vs greedy 11.962 m/s
assignment: {'d0': 's4', 'd1': 's5', 'd2': 's2', 'd3': 's1', 'd4': 's0', 'd5': 's3'}
```

### 9.5 Interplanetary transfers: patched conics

Outside the Earth's sphere of influence the Sun dominates. The **patched-conic** approximation joins three two-body
problems: a hyperbolic departure from Earth, a heliocentric transfer ellipse, and a hyperbolic arrival.

```
heliocentric Hohmann:  a = (r₁ + r₂)/2,   TOF = π √(a³/μ☉)
v∞ (departure)  = |√(μ☉(2/r₁ − 1/a)) − √(μ☉/r₁)|           C3 = v∞²
departure burn from a parking orbit r_p:   Δv = √(v∞² + 2μ⊕/r_p) − √(μ⊕/r_p)
phase angle at departure:   θ = 180° − 360° · TOF / T₂       (target ahead of Earth by θ)
synodic period:   S = 1 / |1/T₁ − 1/T₂|                       (how often the geometry repeats)
```

Earth → Mars: about 259 days, a phase angle of 44°, C3 ≈ 8.7 km²/s², and a window every 780 days. A **porkchop** grid
replaces the Hohmann assumption with Lambert solutions over departure dates and times of flight, and shows the
cheapest combinations.

```python
from quflow_space.mission import hohmann_interplanetary, porkchop, synodic_days
for a, b in (("Earth", "Mars"), ("Earth", "Venus"), ("Earth", "Jupiter")):
    h = hohmann_interplanetary(a, b)
    print(f"{a} → {b:7s}: {h['tof_days']:7.1f} d, phase {h['phase_angle_deg']:7.2f}°, v∞ {h['vinf_departure_km_s']:.3f} km/s, "
          f"C3 {h['c3_km2_s2']:6.2f}, departure Δv from 300 km {h['departure_dv_km_s']:.3f} km/s, synodic {h['synodic_days']:.0f} d")
pk = porkchop("Earth", "Mars", 0.0, 44.0, [0, 10, 20, 30, 40], [200, 230, 260, 290])
print(f"porkchop over {pk['points']} points: min C3 {pk['min_c3']['c3']} at departure day {pk['min_c3']['dep_day']}, TOF {pk['min_c3']['tof_days']} d")
print(pk["model"])
```

*Verified output (executed at build, 0.01s):*

```text
Earth → Mars   :   258.9 d, phase   44.34°, v∞ 2.945 km/s, C3   8.67, departure Δv from 300 km 3.590 km/s, synodic 780 d
Earth → Venus  :   146.1 d, phase  305.97°, v∞ 2.495 km/s, C3   6.23, departure Δv from 300 km 3.482 km/s, synodic 584 d
Earth → Jupiter:   997.9 d, phase   97.16°, v∞ 8.794 km/s, C3  77.33, departure Δv from 300 km 6.299 km/s, synodic 399 d
porkchop over 19 points: min C3 8.9844 at departure day 0, TOF 230 d
circular coplanar planet orbits (mean semi-major axes), patched conics; for trade studies, not mission design
```

## Chapter 10 — Mission scheduling, risk and multi-criteria decisions

### 10.1 Critical path (CPM)

A mission campaign (integration, tests, shipment, launch campaign) is a network of activities with durations and
precedences. The forward pass gives the earliest starts, and the backward pass the latest starts:

```
ES_j = max_{i → j} (ES_i + d_i)                    EF_j = ES_j + d_j
LF_j = min_{j → k} LS_k                            LS_j = LF_j − d_j
total float_j = LS_j − ES_j                        critical activities: float = 0
```

The project duration is max EF. A delay to a critical activity delays the whole mission one for one; a delay within an
activity's float costs nothing.

### 10.2 Resource-constrained scheduling (RCPSP)

Real campaigns share resources: one clean room, one thermal-vacuum chamber, one test team. With resource capacities
the problem becomes the RCPSP, which is NP-hard. The SDK solves small instances exactly (a time-indexed MILP, reused
from the Government SDK) and reports the **resource delay** = makespan − CPM duration, the price of the shared
resources. A resource that an activity uses but whose capacity is not declared has capacity zero, so the problem is
INFEASIBLE with that reason. Undeclared does not mean unlimited.

```python
from quflow_space.mission import mission_schedule
acts = {"bus_integration": {"duration": 4, "resources": {"team": 1, "cleanroom": 1}},
        "payload_integration": {"duration": 3, "resources": {"team": 1, "cleanroom": 1}},
        "harness": {"duration": 2, "after": ["bus_integration"], "resources": {"team": 1}},
        "mate": {"duration": 2, "after": ["bus_integration", "payload_integration"], "resources": {"team": 1, "cleanroom": 1}},
        "thermal_vac": {"duration": 5, "after": ["mate", "harness"], "resources": {"chamber": 1}},
        "vibration": {"duration": 2, "after": ["mate"], "resources": {"team": 1}},
        "review": {"duration": 1, "after": ["thermal_vac", "vibration"]}}
print("no capacity declared:", mission_schedule(acts, {}))           # a resource without capacity has capacity 0
r0 = mission_schedule(acts, {"team": 99, "cleanroom": 99, "chamber": 99})
print(f"no resource limits: CPM {r0['cpm_duration']} days, critical path {r0['critical_path']}")
print("total float:", r0["total_float"])
for team in (1, 2):
    r = mission_schedule(acts, {"team": team, "cleanroom": 1, "chamber": 1})
    print(f"team of {team}: {r['status']} makespan {r['makespan']} (resource delay {r['resource_delay']}) starts {dict(sorted(r['start'].items(), key=lambda kv: kv[1]))}")
```

*Verified output (executed at build, 0.10s):*

```text
no capacity declared: {'status': 'INFEASIBLE', 'why': 'bus_integration needs 1 team per period but capacity is 0'}
no resource limits: CPM 12.0 days, critical path ['bus_integration', 'harness', 'mate', 'thermal_vac', 'review']
total float: {'bus_integration': 0.0, 'payload_integration': 1.0, 'harness': 0.0, 'mate': 0.0, 'thermal_vac': 0.0, 'vibration': 3.0, 'review': 0.0}
team of 1: OPTIMAL makespan 17 (resource delay 5.0) starts {'payload_integration': 0, 'bus_integration': 3, 'harness': 7, 'mate': 9, 'thermal_vac': 11, 'vibration': 14, 'review': 16}
team of 2: OPTIMAL makespan 15 (resource delay 3.0) starts {'bus_integration': 0, 'payload_integration': 4, 'harness': 7, 'mate': 7, 'thermal_vac': 9, 'vibration': 12, 'review': 14}
```

### 10.3 Mission risk by Monte Carlo

Mission success depends on several uncertain things at once:

- the Δv actually needed (a normal distribution around the plan);
- schedule slip (a triangular distribution with minimum, mode and maximum, compared with the schedule margin);
- unit failures (Bernoulli, unless a spare covers them).

`mission_risk` samples them together and estimates P(success) with a binomial confidence interval:
p̂ ± 1.96 √(p̂(1 − p̂)/n). To halve the interval width you need four times the samples.

`contingency_plan` evaluates every affordable subset of mitigations (extra propellant, a spare wheel, more margin)
with **common random numbers**. It then says whether the best subset is statistically separated from the next best.

```python
from quflow_space.mission import mission_risk, contingency_plan
base = {"dv_carried": 0.10, "dv_mean": 0.085, "dv_sd": 0.01, "slip": (0, 5, 30), "margin_days": 20,
        "units": {"reaction_wheel": (0.08, 0), "transponder": (0.05, 0)}}
rk = mission_risk(base, 4000, 0)
print(f"P(success) {rk['p_success']:.4f} (95 % CI {rk['ci95'][0]:.4f}–{rk['ci95'][1]:.4f}) [{rk['evidence']}]; "
      f"P(Δv short) {rk['p_dv_short']:.4f}, P(late) {rk['p_late']:.4f}, P(unit loss) {rk['p_unit_loss']:.4f}")
opts = {"extra propellant": {"cost": 2.0, "changes": {"dv_carried": 0.02}}, "spare wheel": {"cost": 3.0, "changes": {"spare:reaction_wheel": 1}},
        "schedule margin": {"cost": 1.0, "changes": {"margin_days": 10}}, "redundant transponder": {"cost": 2.5, "changes": {"spare:transponder": 1}}}
cp = contingency_plan(base, opts, 5.0, 4000, 0)
print(f"best within budget 5: {cp['best']['options']} → {cp['best']['p_success']:.3f} (CI {cp['best']['ci95'][0]:.3f}–{cp['best']['ci95'][1]:.3f}); "
      f"statistically resolved: {cp['statistically_resolved']}")
```

*Verified output (executed at build, 0.01s):*

```text
P(success) 0.7033 (95 % CI 0.6891–0.7174) [SIMULATED (Monte Carlo on stated distributions)]; P(Δv short) 0.0688, P(late) 0.1340, P(unit loss) 0.1283
best within budget 5: ['schedule margin', 'spare wheel'] → 0.884 (CI 0.874–0.894); statistically resolved: False
```

### 10.4 Choosing between designs: dominance first, weights second

Design D_a **dominates** D_b if it is at least as good on every objective and strictly better on one. The
non-dominated set is the **Pareto front**. Choosing on the front needs weights, which express mission priorities, so
`choose` refuses to apply them without a named approver. It returns the weighted choice together with the front, so the
approver can see what the weights decided.

```python
from quflow_space.mission import choose, mission_front
from quflow_space.exceptions import ValidationError
cands = {"A": {"cost": 120, "coverage": 0.91, "latency_min": 40}, "B": {"cost": 90, "coverage": 0.80, "latency_min": 55},
         "C": {"cost": 150, "coverage": 0.95, "latency_min": 35}, "D": {"cost": 130, "coverage": 0.85, "latency_min": 60},
         "E": {"cost": 70, "coverage": 0.55, "latency_min": 90}}
senses = {"cost": "min", "coverage": "max", "latency_min": "min"}
f = mission_front(cands, senses)
print("front:", sorted(f["front"]), "| dominated:", sorted(f["dominated"]))
try:
    choose(cands, senses, {"cost": 0.5, "coverage": 0.3, "latency_min": 0.2}, "")
except ValidationError as e:
    print("refused:", e)
for w in ({"cost": 0.5, "coverage": 0.3, "latency_min": 0.2}, {"cost": 0.2, "coverage": 0.6, "latency_min": 0.2}):
    r = choose(cands, senses, w, "programme board")
    print(f"weights {w} → {r['choice']} (approved by {r['approved_by']})")
```

*Verified output (executed at build, 0.00s):*

```text
front: ['A', 'B', 'C', 'E'] | dominated: ['D']
refused: weights express mission priorities: record the approver
weights {'cost': 0.5, 'coverage': 0.3, 'latency_min': 0.2} → B (approved by programme board)
weights {'cost': 0.2, 'coverage': 0.6, 'latency_min': 0.2} → C (approved by programme board)
```

D is dominated by A (more expensive, worse coverage, slower). No weighting can make D the choice, which is why the front
comes first.

**Labs:** use cases 7–10 (azimuth, opportunities, window width, Hohmann, the optimal split, bi-elliptic, Edelbaum,
manoeuvre budgets, CW by hand, two-impulse targeting, the fuel LP, Hungarian slots, patched conics, CPM, RCPSP, risk
Monte Carlo, contingency planning, and the Pareto front with approved weights).

---

# Part 4 — Satellite Communications and Space Networking (§3.3)

Data is the product of most satellites, and every bit has to cross a radio link. This part builds the chain from
physics (how many bits a pass can carry) to networks (which antenna, which route, which share) to data plans (what to
send, how compressed, in which order). Regulators and the ITU assign spectrum; QUFlow prepares technical plans for
their procedures.

## Chapter 11 — Link budgets, adaptive coding and ground-contact scheduling

### 11.1 The link budget

The carrier-to-noise-density ratio at the receiver, in decibels, is a sum of gains and losses:

```
C/N₀ [dB-Hz] = EIRP [dBW] − FSPL [dB] − L_other [dB] + G/T [dB/K] − k [dBW/K/Hz]
FSPL = 20 log₁₀( 4π d f / c )            free-space path loss, d in m, f in Hz
k = −228.6 dBW/K/Hz                       Boltzmann's constant, so −k = +228.6
```

- **EIRP** is the transmitter power plus antenna gain, minus feed losses.
- **G/T** is the receiving antenna's figure of merit: gain over system noise temperature.
- **L_other** collects atmospheric, polarisation and pointing losses (1.7 dB by default).

The energy per symbol over noise density follows from the symbol rate R_s:

```
Es/N₀ = C/N₀ − 10 log₁₀(R_s)                      and   Eb/N₀ = Es/N₀ − 10 log₁₀(bits per symbol × code rate)
```

FSPL grows as 20 log₁₀ d. Doubling the range costs 6 dB, which is exactly why a pass carries more data near zenith
than near the horizon.

### 11.2 Adaptive coding and modulation (ACM)

DVB-S2-style ACM picks, at every moment, the most efficient MODCOD whose threshold Es/N₀ (plus a margin) is met.
The rate is R_s × spectral efficiency:

```python
from quflow_space.comms.links import MODCODS, cn0
from quflow_space.comms import acm_rate, pass_profile
from quflow_space.comms.links import elevation_samples
print("MODCOD          threshold Es/N0   efficiency (bit/symbol)")
for name, thr, eff in MODCODS:
    print(f"  {name:12s}   {thr:6.2f} dB          {eff:.2f}")
d = astro.slant_range_km(550.0, 10.0)
f = 8.2e9
fspl = 20 * math.log10(4 * math.pi * d * 1000 * f / 299792458.0)
c_n0 = 10.0 - fspl - 1.7 + 25.0 + 228.6
esn0 = c_n0 - 10 * math.log10(100e6)
print(f"\nX band 8.2 GHz, EIRP 10 dBW, G/T 25 dB/K, 550 km at 10° elevation: d = {d:.0f} km")
print(f"FSPL {fspl:.2f} dB → C/N0 {c_n0:.2f} dB-Hz (SDK {cn0(10.0, 25.0, f, d):.2f}) → Es/N0 at 100 Msym/s {esn0:.2f} dB")
a = acm_rate(c_n0, 100e6)
print(f"ACM with a 1 dB margin: {a['modcod']} → {a['rate_bps'] / 1e6:.1f} Mbit/s (closes: {a['closes']})")
```

*Verified output (executed at build, 0.00s):*

```text
MODCOD          threshold Es/N0   efficiency (bit/symbol)
  QPSK 1/4        -2.35 dB          0.49
  QPSK 1/2         1.00 dB          0.99
  QPSK 3/4         4.03 dB          1.49
  8PSK 2/3         6.62 dB          1.98
  8PSK 5/6         9.35 dB          2.48
  16APSK 3/4      10.21 dB          2.97
  16APSK 9/10     13.13 dB          3.57
  32APSK 9/10     16.05 dB          4.45

X band 8.2 GHz, EIRP 10 dBW, G/T 25 dB/K, 550 km at 10° elevation: d = 1816 km
FSPL 175.90 dB → C/N0 86.00 dB-Hz (SDK 86.00) → Es/N0 at 100 Msym/s 6.00 dB
ACM with a 1 dB margin: QPSK 3/4 → 149.0 Mbit/s (closes: True)
```

### 11.3 Data volume over a pass

Elevation changes through a pass, so does the range, and so does the MODCOD. The volume is the integral of the rate
over the pass, not the peak rate × duration:

```
V = Σ_k R(ε_k) · Δt        (the sum of rates over samples, each held for Δt)
```

```python
el = elevation_samples(85.0, 600, 30.0, 10.0)
p = pass_profile(550.0, el, 30.0, 10.0, 25.0, 8.2e9, 100e6)
for s in p["samples"][::4]:
    print(f"  elev {s['elev_deg']:5.1f}°  range {s['range_km']:7.1f} km  C/N0 {s['cn0_dbhz']:6.2f}  {s['modcod']:12s} {s['rate_mbps']:6.1f} Mbit/s")
print(f"pass volume {p['volume_gbit']:.2f} Gbit [{p['evidence']}]; peak × duration would claim {p['peak_rate_mbps'] * 600 / 1000:.2f} Gbit")
low = pass_profile(550.0, elevation_samples(20.0, 400, 30.0, 10.0), 30.0, 10.0, 25.0, 8.2e9, 100e6)
print(f"a low pass (peak 20°, 400 s) carries {low['volume_gbit']:.2f} Gbit")
```

*Verified output (executed at build, 0.00s):*

```text
  elev  15.9°  range  1473.9 km  C/N0  87.81  8PSK 2/3      198.0 Mbit/s
  elev  58.7°  range   634.4 km  C/N0  95.13  16APSK 9/10   357.0 Mbit/s
  elev  82.9°  range   553.9 km  C/N0  96.31  16APSK 9/10   357.0 Mbit/s
  elev  79.3°  range   559.0 km  C/N0  96.23  16APSK 9/10   357.0 Mbit/s
  elev  49.2°  range   706.3 km  C/N0  94.20  16APSK 9/10   357.0 Mbit/s
pass volume 194.52 Gbit [CALCULATED (link budget + ACM table)]; peak × duration would claim 214.20 Gbit
a low pass (peak 20°, 400 s) carries 71.34 Gbit
```

### 11.4 Ground-contact scheduling

Each visibility window w (satellite s, station g, start, end) can be used or not. Stations have a limited number of
antennas and a **turnaround** time between passes, while satellites have backlogs. The contact MILP:

```
variables   x[w] ∈ {0,1}: window w is used;   v[w] ≥ 0: Gbit carried in w
capacity    v[w] ≤ rate_s · (duration_w − setup) · x[w]
backlog     Σ_{w of s} v[w] ≤ backlog_s
antennas    for every station g and every pair of windows that overlap or are closer than the turnaround:
            Σ x[w] ≤ antennas_g      (conflict cliques)
one link    a satellite talks to one station at a time:  x[w] + x[w'] ≤ 1 for overlapping windows of the same s
objective   max Σ priority_s · v[w]   (− a small cost per pass, to avoid useless passes)
```

When the backlog exceeds what the passes can carry, the honest status is **PARTIAL**, with the unserved volume per
satellite. The greedy baseline uses the earliest window first.

```python
from quflow_space.comms import check_contacts, greedy_contacts, schedule_contacts
rates = {k: s.downlink_mbps / 1000.0 for k, s in S.items()}
base_backlog = demo.build(0)["backlog_gbit"]
for mult in (1, 10):
    backlog = {k: mult * v for k, v in base_backlog.items()}
    ex = schedule_contacts(wins, stations, backlog, rates=rates)
    gr = greedy_contacts(wins, stations, backlog, rates=rates)
    ve, vg = sum(ex["volume_gbit"].values()), sum(gr["volume_gbit"].values())
    print(f"backlog ×{mult:2d}: MILP {ex['status']:8s} {ve:7.1f} Gbit in {len(ex['contacts'])} passes | greedy {gr['status']:8s} {vg:7.1f} Gbit "
          f"| unserved {sum(ex['unserved_gbit'].values()):.1f} Gbit")
    assert check_contacts(ex["contacts"], stations) == [] and ve >= vg - 1e-6
print("station utilisation (×10):", ex["station_utilisation"])
```

*Verified output (executed at build, 0.07s):*

```text
backlog × 1: MILP OPTIMAL    250.0 Gbit in 4 passes | greedy FEASIBLE   250.0 Gbit | unserved 0.0 Gbit
backlog ×10: MILP PARTIAL   1771.2 Gbit in 14 passes | greedy FEASIBLE  1707.1 Gbit | unserved 728.9 Gbit
station utilisation (×10): {'MAL': 0.0658, 'NBO': 0.0, 'KSM': 0.0113}
```

With the demo backlogs, every plan serves everything, and greedy is as good as the MILP. Multiply the backlogs by ten,
and the passes become scarce: the MILP's choice of which windows to use, and how much to carry in each, starts to
matter, and the status is PARTIAL.

The checker recomputes antenna use from the chosen contacts. Two contacts at a one-antenna station with less than the
turnaround between them are a violation, whoever produced the plan.

```python
ST = {"G": {"antennas": 1, "turnaround_s": 120.0}}
a1 = {"satellite": "A", "site": "G", "start": 0.0, "end": 600.0, "duration_s": 600.0, "used_gbit": 10.0}
b1 = {"satellite": "B", "site": "G", "start": 660.0, "end": 1200.0, "duration_s": 540.0, "used_gbit": 10.0}
print("60 s gap, 120 s turnaround:", check_contacts([a1, b1], ST))
```

*Verified output (executed at build, 0.00s):*

```text
60 s gap, 120 s turnaround: ['G: 2 contacts need an antenna at t=660.0 (antennas 1, turnaround 120.0 s)']
```

### 11.5 Session requests with deadlines

Customers ask for volumes with priorities and deadlines. `assign_sessions` maps requests to windows of the right
satellite that end before the deadline, splitting a request across windows if allowed (or all-or-nothing):

```
max Σ_r priority_r · (served_r / volume_r)    s.t.  Σ_r v[r,w] ≤ capacity_w,  v[r,w] = 0 if w ends after deadline_r
```

```python
from quflow_space.comms import assign_sessions
W = [{"id": "w0", "satellite": "A", "site": "G", "start": 0.0, "end": 600.0, "duration_s": 600.0, "capacity_gbit": 30.0},
     {"id": "w1", "satellite": "A", "site": "G", "start": 5000.0, "end": 5600.0, "duration_s": 600.0, "capacity_gbit": 40.0},
     {"id": "w2", "satellite": "B", "site": "G", "start": 2000.0, "end": 2600.0, "duration_s": 600.0, "capacity_gbit": 30.0}]
req = {"r0": {"satellite": "A", "volume_gbit": 10.0, "priority": 1, "deadline_s": 700.0},
       "r1": {"satellite": "B", "volume_gbit": 17.0, "priority": 4, "deadline_s": 6000.0},
       "r2": {"satellite": "A", "volume_gbit": 24.0, "priority": 2, "deadline_s": 2700.0},
       "r3": {"satellite": "B", "volume_gbit": 31.0, "priority": 5, "deadline_s": 1000.0},
       "r4": {"satellite": "A", "volume_gbit": 38.0, "priority": 3, "deadline_s": 9000.0}}
for aon in (False, True):
    r = assign_sessions(req, W, all_or_nothing=aon)
    print(f"all-or-nothing {aon!s:5s}: {r['status']} served {r['served_gbit']}")
print("fully served:", r["fully_served"], "| no window before the deadline:", r["no_window_before_deadline"])
```

*Verified output (executed at build, 0.01s):*

```text
all-or-nothing False: PARTIAL served {'r0': 10.0, 'r1': 17.0, 'r2': 20.0, 'r3': 0, 'r4': 38.0}
all-or-nothing True : PARTIAL served {'r0': 0.0, 'r1': 17.0, 'r2': 24.0, 'r3': 0, 'r4': 38.0}
fully served: ['r1', 'r2', 'r4'] | no window before the deadline: ['r3']
```

## Chapter 12 — Spectrum, inter-satellite links, routing and reliability

### 12.1 Frequency assignment as graph colouring

Links that would interfere must not share a channel, or must be separated by at least s channels. Build the
interference graph (a vertex per link, an edge per interfering pair). Assigning channels is then a colouring problem.

```
variables   y[l,c] ∈ {0,1}: link l uses channel c (c in l's allowed set);   u[c] ∈ {0,1}: channel c is used
            Σ_c y[l,c] = 1                         every link gets one channel
            y[a,c] + y[b,c'] ≤ 1   for interfering a, b and |c − c'| < s
            y[l,c] ≤ u[c]
objective   min Σ u[c]                             the fewest channels (spectrum is scarce)
```

DSATUR, the classic heuristic, colours the vertex with the most differently coloured neighbours first. It is good but
gives no proof. When the allowed channels are too few, the MILP says INFEASIBLE with the conflicting rows. A plan is a
technical proposal for a regulatory filing, never an assignment.

```python
from quflow_space.comms import assign_frequencies, check_assignment, dsatur
rnd = random.Random(11)
links = {f"L{i}": list(range(1, 6)) for i in range(8)}
inter = [(a, b) for i, a in enumerate(links) for b in list(links)[i + 1:] if rnd.random() < 0.35]
for sep in (1, 2):
    ex = assign_frequencies(links, inter, sep)
    ds = dsatur(links, inter, sep)
    print(f"separation {sep}: {len(inter)} interfering pairs; MILP {ex['status']} with {ex.get('channels_used')} channels; DSATUR {ds['status']} with {ds.get('channels_used')}")
    if ex["status"] == "OPTIMAL":
        assert check_assignment(ex["plan"], links, inter, sep) == []
        print("  plan:", ex["plan"])
    else:
        print("  why:", ex["why"][:160], "…")
print(ex.get("regulatory_status") or assign_frequencies(links, inter, 1)["regulatory_status"])
try:
    refuse_if_authority("assign_spectrum")
except RegulatoryAuthorityRefused as e:
    print("assign_spectrum →", e)
```

*Verified output (executed at build, 0.07s):*

```text
separation 1: 11 interfering pairs; MILP OPTIMAL with 3 channels; DSATUR FEASIBLE with 3
  plan: {'L0': 1, 'L1': 2, 'L2': 5, 'L3': 1, 'L4': 1, 'L5': 1, 'L6': 5, 'L7': 5}
separation 2: 11 interfering pairs; MILP OPTIMAL with 3 channels; DSATUR FEASIBLE with 3
  plan: {'L0': 3, 'L1': 3, 'L2': 3, 'L3': 3, 'L4': 3, 'L5': 1, 'L6': 5, 'L7': 5}
TECHNICAL PLAN — not a frequency assignment; file through the national regulator / ITU process
assign_spectrum → 'assign_spectrum' is a regulatory act: national regulators and the ITU process decide (§9); QUFlow prepares technical plans for their procedures
```

### 12.2 Inter-satellite line of sight

Two satellites at positions a and b can link if the segment between them clears the Earth plus an atmospheric grazing
height h_g, and the range is within the terminal's maximum. The closest point of the segment to the Earth's centre is
at parameter t* = clamp(−a·(b − a)/|b − a|², 0, 1):

```
line of sight  ⇔  |a + t*(b − a)| > R⊕ + h_g      and      |b − a| ≤ range_max
delay = |b − a| / c + per-hop processing delay
```

`isl_graph` builds this graph for a snapshot of positions, and `isl_topology` chooses which links to actually close
when each satellite has only a few terminals. It is a degree-constrained subgraph MILP:

```
maximise  Σ_e (1 − range_e / range_max) · z_e      subject to   Σ_{e ∋ n} z_e ≤ terminals   for every satellite n
```

The objective prefers short, strong links. Connectivity is **checked** afterwards, not imposed, so the result reports
whether the chosen topology is connected and how many components it has. A +Grid (in-plane neighbours plus the same
slot in the next plane) is the conventional baseline.

```python
import networkx as nx
from quflow_space.comms import isl_graph, isl_topology, plus_grid, route_latency
names = [f"s{k}" for k in range(30)]
walk = astro.walker(53.0, 30, 3, 1, 550.0)
pos = astro.positions_eci(walk, [0.0])[0]
G = isl_graph(names, pos, 6000.0)
print(f"30/3/1 at 550 km, 6000 km terminals: {G.number_of_edges()} feasible links")
pg = plus_grid([names[p * 10:(p + 1) * 10] for p in range(3)], G)
H = nx.Graph()
H.add_nodes_from(names)
H.add_edges_from(pg)
print(f"+Grid: {len(pg)} links feasible in this snapshot, connected {nx.is_connected(H)}")
for term in (2, 4):
    t = isl_topology(G, term, 6000.0)
    print(f"topology MILP, {term} terminals: {t['status']}, {len(t['links'])} links, quality {t['quality']:.2f}, connected {t['connected']} ({t['components']} components)")
```

*Verified output (executed at build, 0.03s):*

```text
30/3/1 at 550 km, 6000 km terminals: 58 feasible links
+Grid: 30 links feasible in this snapshot, connected False
topology MILP, 2 terminals: OPTIMAL, 26 links, quality 11.27, connected False (4 components)
topology MILP, 4 terminals: OPTIMAL, 54 links, quality 19.73, connected True (1 components)
```

### 12.3 Routing latency

On a snapshot graph with delays as weights, the lowest-latency route is a shortest path (Dijkstra, O(E log V)).

```python
r = route_latency(G, "s0", "s25")
hand = sum(np.linalg.norm(pos[int(a[1:])] - pos[int(b[1:])]) / 299792.458 * 1000 + 1.0 for a, b in zip(r["path"], r["path"][1:]))
print(f"s0 → s25: {r['hops']} hops {r['path']}, {r['delay_ms']} ms (by hand {hand:.4f} ms)")
```

*Verified output (executed at build, 0.00s):*

```text
s0 → s25: 3 hops ['s0', 's1', 's24', 's25'], 44.6869 ms (by hand 44.6870 ms)
```

### 12.4 Store-and-forward: contact graph routing

When links come and go (a satellite sees a station only during passes), a message waits on board until the next
contact. A **contact** is (from, to, start, end, one-way delay). The earliest-arrival route is found by a Dijkstra
search over contacts, where a message can leave on a contact at max(arrival, start) only if that is before the end.
This is the basis of delay/disruption-tolerant networking (DTN) and the Bundle Protocol.

```python
from quflow_space.comms import contact_graph_route
contacts = [("GS-MAL", "EO-1", 600.0, 1100.0, 0.01), ("EO-1", "EQ-1", 1500.0, 2100.0, 0.02),
            ("EQ-1", "GS-NBO", 2000.0, 2500.0, 0.01), ("EO-1", "GS-NBO", 6200.0, 6700.0, 0.01),
            ("GS-MAL", "EQ-1", 3000.0, 3400.0, 0.01), ("EQ-1", "GS-NBO", 5200.0, 5600.0, 0.01)]
for t0 in (0.0, 1200.0, 3500.0):
    r = contact_graph_route(contacts, "GS-MAL", "GS-NBO", t0)
    if r["reachable"]:
        print(f"ready at {t0:6.0f} s → arrives {r['arrival']:7.2f} s via {[(h['from'], h['to'], h['depart']) for h in r['hops']]}")
    else:
        print(f"ready at {t0:6.0f} s → unreachable with this contact plan")
```

*Verified output (executed at build, 0.00s):*

```text
ready at      0 s → arrives 2000.01 s via [('GS-MAL', 'EO-1', 600.0), ('EO-1', 'EQ-1', 1500.0), ('EQ-1', 'GS-NBO', 2000.0)]
ready at   1200 s → arrives 5200.01 s via [('GS-MAL', 'EQ-1', 3000.0), ('EQ-1', 'GS-NBO', 5200.0)]
ready at   3500 s → unreachable with this contact plan
```

### 12.5 Two-terminal reliability and redundancy

If each link e is up independently with availability p_e, the probability that s can reach t is the **two-terminal
reliability**. It is #P-hard in general, but exact by enumeration for small networks:

```
R(s,t) = Σ over all 2^|E| up/down states x  of  [s connected to t in x] · Π_e p_e^{x_e} (1 − p_e)^{1 − x_e}
```

For larger networks the SDK switches to Monte Carlo with a confidence interval. Redundancy planning picks candidate
links within a budget to maximise R. Because R is not linear, the SDK enumerates affordable subsets exactly.

```python
from quflow_space.comms import redundancy_plan, two_terminal_reliability
E = {("GS", "A"): 0.9, ("A", "B"): 0.9, ("B", "OPS"): 0.95, ("GS", "C"): 0.8, ("C", "OPS"): 0.85}
rel = two_terminal_reliability(E, "GS", "OPS")
p1 = 0.9 * 0.9 * 0.95
p2 = 0.8 * 0.85
print(f"R = {rel['reliability']:.6f} ({rel['method']}); two disjoint paths by hand 1 − (1 − {p1:.4f})(1 − {p2:.4f}) = {1 - (1 - p1) * (1 - p2):.6f}")
cand = {("A", "OPS"): {"availability": 0.9, "cost": 1.0}, ("GS", "B"): {"availability": 0.95, "cost": 1.5}, ("C", "B"): {"availability": 0.8, "cost": 0.5}}
for budget in (0.5, 1.0, 2.0, 3.0):
    rp_ = redundancy_plan(E, cand, "GS", "OPS", budget)
    print(f"budget {budget}: add {rp_['added']} → R {rp_['reliability']:.6f}; unavailability ÷ {rp_['unavailability_reduction']:.2f}")
```

*Verified output (executed at build, 0.06s):*

```text
R = 0.926240 (exact enumeration); two disjoint paths by hand 1 − (1 − 0.7695)(1 − 0.6800) = 0.926240
budget 0.5: add [('C', 'B')] → R 0.949076; unavailability ÷ 1.45
budget 1.0: add [('A', 'OPS')] → R 0.963824; unavailability ÷ 2.04
budget 2.0: add [('C', 'B'), ('GS', 'B')] → R 0.988714; unavailability ÷ 6.54
budget 3.0: add [('A', 'OPS'), ('C', 'B'), ('GS', 'B')] → R 0.997783; unavailability ÷ 33.26
```

The two paths are disjoint, so the hand formula is exact here. When paths share links it is not, and enumeration (or
Monte Carlo) is required.

## Chapter 13 — Network capacity, fair sharing, edge processing and data plans

### 13.1 Max-min fairness

With capacity C and user demands d_u, the **max-min fair** allocation is the one where no user's share can grow without
shrinking the share of a user who has less. Progressive filling computes it: raise every unsatisfied user's share at
the same rate; when a user's demand is met, freeze it and continue with the rest.

Fairness is measured by **Jain's index**, J = (Σx)² / (n Σx²), which is 1 for equal shares and 1/n when one user takes
everything.

Two variants answer different questions:

- **Weighted max-min** (`allocate_maxmin(..., weighted=True)`) fills in proportion to weights: user k receives λ·w_k
  until its demand is met. Its policy is "fair, but some users count more".
- **Value maximisation** (`allocate_weighted`) is an LP: max Σ_k w_k b_k subject to Σ b_k ≤ C and
  min_k ≤ b_k ≤ d_k. An LP optimum sits at a vertex. It gives everything to the highest weights first, and breaks ties
  arbitrarily. That is efficient but not fair. The only protection a low-weight user has is its guaranteed `min`.

```python
from quflow_space.comms import allocate_maxmin, allocate_weighted, jain_index, share_bandwidth, adapt
dem = {"school": 2.0, "clinic": 6.0, "county-office": 10.0, "isp": 30.0}
cap = 24.0
alloc, left, active = {u: 0.0 for u in dem}, cap, set(dem)
while active and left > 1e-12:
    step = min(left / len(active), min(dem[u] - alloc[u] for u in active))
    for u in active:
        alloc[u] += step
    left -= step * len(active)
    active = {u for u in active if dem[u] - alloc[u] > 1e-12}
r = allocate_maxmin({u: {"demand": x} for u, x in dem.items()}, cap)
print("by hand:", {u: round(x, 3) for u, x in alloc.items()})
print("SDK:    ", {u: round(x, 3) for u, x in r["allocation"].items()}, r["status"], "unmet", r["unmet"])
print(f"Jain index {jain_index(list(r['allocation'].values())):.4f}")
wu = {"school": {"demand": 2, "weight": 3}, "clinic": {"demand": 6, "weight": 3},
      "county-office": {"demand": 10, "weight": 1}, "isp": {"demand": 30, "weight": 1}}
wm = allocate_maxmin(wu, cap, weighted=True)
print("weighted max-min (3:3:1:1):      ", {u: round(x, 3) for u, x in wm["allocation"].items()})
lp = allocate_weighted(wu, cap)
print("value LP (3:3:1:1):              ", lp["allocation"], "| weighted value", lp["weighted_value"])
wu["county-office"]["min"] = 5.0
lp2 = allocate_weighted(wu, cap)
print("value LP, county guaranteed 5:   ", lp2["allocation"], "| weighted value", lp2["weighted_value"])
```

*Verified output (executed at build, 0.01s):*

```text
by hand: {'school': 2.0, 'clinic': 6.0, 'county-office': 8.0, 'isp': 8.0}
SDK:     {'school': 2.0, 'clinic': 6.0, 'county-office': 8.0, 'isp': 8.0} PARTIAL unmet {'school': 0.0, 'clinic': 0.0, 'county-office': 2.0, 'isp': 22.0}
Jain index 0.8571
weighted max-min (3:3:1:1):       {'school': 2, 'clinic': 6, 'county-office': 8.0, 'isp': 8.0}
value LP (3:3:1:1):               {'school': 2.0, 'clinic': 6.0, 'county-office': 0.0, 'isp': 16.0} | weighted value 40.0
value LP, county guaranteed 5:    {'school': 2.0, 'clinic': 6.0, 'county-office': 5.0, 'isp': 11.0} | weighted value 40.0
```

### 13.2 Sharing bandwidth, and adapting to fades

A user's throughput on a shared carrier is its share of bandwidth times its spectral efficiency (from its MODCOD).
When rain fades one user's link by F dB, its Es/N₀ drops by F, its MODCOD drops, and its efficiency falls. A static
allocation then leaves that user far below its demand. `adapt` re-solves the max-min problem **in satisfaction**
(rate/demand) with the faded efficiencies. It trades some total throughput for a much better worst-off user.

```python
users = {"u1": {"esn0_db": 10.0, "demand_mbps": 40.0}, "u2": {"esn0_db": 10.0, "demand_mbps": 40.0}}
ad = adapt(36.0, users, {"u2": 6.0})
print("MODCOD clear:", ad["modcod_clear"], "| faded:", ad["modcod_faded"])
print(f"static under fade: {ad['static_rates_mbps']} (min satisfaction {ad['static_min_satisfaction']}, total {ad['static_throughput_mbps']})")
print(f"adaptive:          {ad['adaptive']['rates_mbps']} (min satisfaction {ad['adaptive']['min_satisfaction']}, total {ad['adaptive']['throughput_mbps']})")
```

*Verified output (executed at build, 0.02s):*

```text
MODCOD clear: {'u1': '8PSK 2/3', 'u2': '8PSK 2/3'} | faded: {'u1': '8PSK 2/3', 'u2': 'QPSK 1/2'}
static under fade: {'u1': 35.64, 'u2': 17.82} (min satisfaction 0.4455, total 53.46)
adaptive:          {'u1': 23.76, 'u2': 23.76} (min satisfaction 0.594, total 47.52)
```

### 13.3 Capacity planning against a demand forecast

Demand for a regional service grows. The operator can build gateways, launch a satellite (available only from a given
period), or lease capacity. A multi-period MILP chooses integer builds, so that capacity plus unserved demand covers
the forecast at minimum capex plus a heavy penalty on unserved demand:

```
min Σ_{o,t} capex_o · n[o,t] + M Σ_t unserved_t
s.t. existing + Σ_o Σ_{τ≤t} capacity_o · n[o,τ] + unserved_t ≥ demand_t,   n[o,t] = 0 for t < first_period_o
```

The demand is a forecast (PREDICTION), so the build plan is a DECISION that depends on it. Changing the forecast changes
the plan; that dependency is printed with the result.

```python
from quflow_space.comms import capacity_plan
opts = {"gateway": {"capacity": 5, "capex": 10}, "satellite": {"capacity": 12, "capex": 30, "first_period": 1},
        "lease": {"capacity": 2, "capex": 6}}
for demand in ([5, 8, 12, 15], [5, 10, 20, 32]):
    cp_ = capacity_plan(demand, opts, 6)
    print(f"forecast {demand}: {cp_['status']} capex {cp_['capex']}, builds {cp_['builds']}, capacity {cp_['capacity']}, unserved {cp_['unserved']}")
print(cp_["note"])
```

*Verified output (executed at build, 0.08s):*

```text
forecast [5, 8, 12, 15]: OPTIMAL capex 20, builds {'gateway': {1: 2}}, capacity [6, 16, 16, 16], unserved [0.0, 0.0, 0.0, 0.0]
forecast [5, 10, 20, 32]: OPTIMAL capex 56, builds {'gateway': {1: 5}, 'lease': {0: 1}}, capacity [8, 33, 33, 33], unserved [0.0, 0.0, 0.0, 0.0]
demand is a forecast input (PREDICTION); the build plan is a DECISION that depends on it
```

### 13.4 Edge processing: onboard or on the ground?

Processing an image on board turns raw data into a small product, which saves downlink but costs CPU time and
energy. Processing on the ground costs downlink and ground latency. For each task choose onboard (o = 1) or ground:

```
latency_i = o_i · cpu_i + (1 − o_i)(raw_i / rate + ground_latency) + o_i · product_i / rate
Σ o_i cpu_i ≤ CPU,   Σ o_i energy_i ≤ E,   Σ (o_i product_i + (1 − o_i) raw_i) ≤ downlink
minimise Σ latency
```

If even the best mix cannot fit, the answer is INFEASIBLE with the binding rows (CPU, downlink). The SDK also reports
whether sending everything raw would have fitted at all.

```python
from quflow_space.comms import edge_plan
tasks = {"img0": {"raw_gbit": 4, "product_gbit": 0.51, "cpu_s": 60, "energy_wh": 2},
         "img1": {"raw_gbit": 8, "product_gbit": 0.54, "cpu_s": 30, "energy_wh": 0.5},
         "img2": {"raw_gbit": 8, "product_gbit": 0.28, "cpu_s": 60, "energy_wh": 2}}
for cpu, dl in ((200, 10.0), (60, 10.0), (200, 30.0)):
    r = edge_plan(tasks, cpu, 5, dl, 0.1, 30.0)
    print(f"CPU {cpu:3d} s, downlink {dl:4.1f} Gbit: {r['status']}", {k: r[k] for k in ("onboard", "ground", "total_latency_s", "all_ground_feasible") if k in r} or r.get("why"))
```

*Verified output (executed at build, 0.03s):*

```text
CPU 200 s, downlink 10.0 Gbit: OPTIMAL {'onboard': ['img0', 'img1', 'img2'], 'ground': [], 'total_latency_s': 163.3, 'all_ground_feasible': False}
CPU  60 s, downlink 10.0 Gbit: INFEASIBLE these requirements cannot all hold together: one|img0, one|img1, one|img2, cpu, downlink
CPU 200 s, downlink 30.0 Gbit: OPTIMAL {'onboard': ['img0', 'img1', 'img2'], 'ground': [], 'total_latency_s': 163.3, 'all_ground_feasible': True}
```

### 13.5 Data plans: compression and downlink order

Each product can be dropped, sent raw, or compressed: lossless (ratio 2, full quality) or lossy (ratio 8, quality
0.8). Compression costs CPU seconds per Gbit. A multiple-choice knapsack maximises the delivered value:

```
max Σ_p Σ_o value_p · quality_o · y[p,o]     s.t.  Σ size_p/ratio_o · y ≤ downlink,  Σ cpu_o · size_p · y ≤ CPU,  Σ_o y[p,o] ≤ 1
```

Then `downlink_order` sequences the chosen files into the actual contacts (earliest deadline first) and reports
completion times, late files and undelivered ones. A plan that fits the total volume can still miss deadlines if the
contacts come too late.

```python
from quflow_space.ops import data_plan, downlink_order
prods = {"flood-scene": {"size_gbit": 8, "value": 9}, "crop-mosaic": {"size_gbit": 12, "value": 6},
         "coast-strip": {"size_gbit": 6, "value": 3}, "calibration": {"size_gbit": 4, "value": 2}}
opts = {"raw": {"ratio": 1.0, "quality": 1.0, "cpu_s_per_gbit": 0.0}, "lossless": {"ratio": 2.0, "quality": 1.0, "cpu_s_per_gbit": 5.0},
        "lossy": {"ratio": 8.0, "quality": 0.8, "cpu_s_per_gbit": 8.0}}
r = data_plan(prods, opts, 10.0, 150.0, 64.0)
print(f"{r['status']}: value {r['value']:.2f}, choice {r['choice']}, downlink {r['downlink_gbit']} Gbit, CPU {r['cpu_s']} s, binding {r['binding']}")
items = {p: {"gbit": prods[p]["size_gbit"] / opts[o]["ratio"], "deadline_s": 2000.0 + 1500 * i, "value": prods[p]["value"]}
         for i, (p, o) in enumerate(r["choice"].items()) if o != "drop"}
o = downlink_order(items, [(0.0, 300.0, 0.02), (2400.0, 3000.0, 0.02)])
print("completed at (s):", o["completed_at_s"], "| late:", o["late"], "| undelivered:", o["undelivered"], "| on-time value", o["on_time_value"])
```

*Verified output (executed at build, 0.03s):*

```text
OPTIMAL: value 15.80, choice {'calibration': 'raw', 'coast-strip': 'drop', 'crop-mosaic': 'lossy', 'flood-scene': 'lossless'}, downlink 9.5 Gbit, CPU 136.0 s, binding []
completed at (s): {'calibration': 200.0, 'crop-mosaic': 275.0, 'flood-scene': 2575.0} | late: [] | undelivered: [] | on-time value 17
```

**Labs:** use cases 11–13 (the link budget by hand, pass volume, the contact MILP against greedy with a checker,
deadlines, colouring against DSATUR, ISL line of sight, routing, contact graph routing, exact reliability, max-min by
progressive filling, fade adaptation, capacity planning, edge processing and data plans).

---

# Part 5 — Constellation Design and Lifecycle (§3.4)

A constellation is a long-lived investment. Its altitude, inclination and layout fix its coverage, cost, collision
exposure and disposal obligations for a decade. This part measures coverage honestly, searches the design space,
and follows a constellation through deployment, failures, replacement and end of life. Licensing authorities authorise
constellations and their disposal plans; QUFlow supplies the engineering trade-offs.

## Chapter 14 — Coverage and design for East Africa

### 14.1 Measuring coverage

Coverage is computed on a grid of points p over a time grid t with step Δt. A point is covered at time t when at least
k satellites see it above the mask (k-fold coverage). From the boolean table V[t, s, p] (times × satellites × points):

```
covered[t,p]    = ( Σ_s V[t,s,p] ) ≥ k
mean fraction   = mean over t and p of covered[t,p]
weighted        = Σ_p w_p · mean_t covered[t,p],   w_p ∝ cos(lat_p)     (each point stands for an area ∝ cos φ)
gap             = a maximal run of consecutive uncovered samples at a point;  max gap = longest, × Δt
mean in view    = mean over t and p of Σ_s V[t,s,p]       (average number of satellites in view)
```

Two honest caveats are printed with every result. Coverage is **geometric** (it ignores clouds, sun angle and
tasking). Gaps are **quantised** to the time step, so a 120 s step cannot resolve gaps shorter than 120 s.

```python
from quflow_space import constellation as cn
KEN = cn.grid((-4.5, 4.5), (34.0, 41.5), 1.5)
print(f"Kenya grid: {len(KEN)} points from {KEN[0]} to {KEN[-1]}")
sats6 = astro.walker(10.0, 6, 2, 1, 600.0)
vis, times = cn.visibility(sats6, KEN, 86400.0, 120.0)
print("visibility table (times, satellites, points):", vis.shape)
covered = vis.any(axis=1)
gaps = []
for p in range(covered.shape[1]):
    run = 0
    for c in covered[:, p]:
        run = 0 if c else run + 1
        gaps.append(run)
cov = cn.coverage(sats6, KEN, 86400.0, 120.0)
print(f"by hand: mean {covered.mean():.4f}, max gap {max(gaps) * 120 / 60:.0f} min | SDK: mean {cov['mean_fraction']}, "
      f"weighted {cov['weighted_fraction']}, max gap {cov['max_gap_s'] / 60:.0f} min, mean in view {cov['mean_in_view']}")
print(cov["note"])
cov2 = cn.coverage(sats6, KEN, 86400.0, 120.0, k=2)
print(f"two-fold coverage (k = 2): mean {cov2['mean_fraction']}, max gap {cov2['max_gap_s'] / 60:.0f} min")
```

*Verified output (executed at build, 0.10s):*

```text
Kenya grid: 42 points from (-4.5, 34.0) to (4.5, 41.5)
visibility table (times, satellites, points): (721, 6, 42)
by hand: mean 0.2488, max gap 28 min | SDK: mean 0.2488, weighted 0.2488, max gap 28 min, mean in view 0.454
geometric visibility, k-fold = 1; gaps quantised to the 120 s step
two-fold coverage (k = 2): mean 0.2055, max gap 32 min
```

### 14.2 Why inclination matters most near the equator

Kenya straddles the equator. A satellite spends its time between latitudes ±i, and spends **most** of it near the
extremes, where the ground track turns. The fraction of time a circular orbit spends within ±φ of the equator is

```
P(|lat| ≤ φ) = (2/π) · asin( sin φ / sin i )          for φ < i
```

For φ = 4.5° (Kenya's half-width) that is about 0.30 for i = 10° but only 0.05 for i = 97.6°: a satellite on a
10° orbit spends six times as much of its time over Kenya's latitude band. The sweep below measures the same effect
directly, including longitude and the footprint.

```python
for i_ in (10.0, 30.0, 53.0, 97.6):
    print(f"i = {i_:5.1f}°: fraction of time within ±4.5° of the equator = {(2 / math.pi) * math.asin(math.sin(math.radians(4.5)) / math.sin(math.radians(i_))):.3f}")
rows = cn.inclination_sweep([0.0, 10.0, 30.0, 53.0, 97.6], 6, 2, 600.0, KEN, 86400.0, 120.0)
for r in rows:
    print(f"  6/2 at 600 km, i = {r['inc']:5.1f}°: mean coverage {r['mean_fraction']:.3f}, max gap {r['max_gap_s'] / 60:6.1f} min")
```

*Verified output (executed at build, 0.16s):*

```text
i =  10.0°: fraction of time within ±4.5° of the equator = 0.298
i =  30.0°: fraction of time within ±4.5° of the equator = 0.100
i =  53.0°: fraction of time within ±4.5° of the equator = 0.063
i =  97.6°: fraction of time within ±4.5° of the equator = 0.050
  6/2 at 600 km, i =   0.0°: mean coverage 0.518, max gap   10.0 min
  6/2 at 600 km, i =  10.0°: mean coverage 0.456, max gap   12.0 min
  6/2 at 600 km, i =  30.0°: mean coverage 0.149, max gap  478.0 min
  6/2 at 600 km, i =  53.0°: mean coverage 0.091, max gap  586.0 min
  6/2 at 600 km, i =  97.6°: mean coverage 0.074, max gap  610.0 min
```

A six-satellite equatorial or near-equatorial shell covers Kenya six to seven times as often as the same six satellites
on sun-synchronous orbits. SSOs are the right choice for global, sun-consistent imaging; a regional service near the equator needs low
inclination. This is the single most important design fact for an equatorial space programme.

### 14.3 The design space, the cheapest feasible design and the Pareto front

A design is (i, T, P, F, h). The SDK evaluates each candidate by simulation (coverage, max gap), attaches a cost
model (per satellite and per plane, since each plane needs a launch or a long drift), and offers two decision tools:

- `cheapest_meeting(rows, min_fraction, max_gap_s)` returns the cheapest design that meets the stated requirements.
  The requirement is an input, so the answer is OPTIMAL over the enumerated set.
- `pareto(rows)` returns the designs that no other design beats on cost, coverage and gap together.

Enumeration plus simulation is the honest method here. Coverage is not a linear or convex function of the design
variables, so there is no MILP to solve.

```python
cands = [{"inc": i_, "T": T, "P": P, "F": 1, "alt": 600.0} for i_ in (10.0, 30.0, 53.0) for (T, P) in ((4, 2), (6, 2), (12, 3))]
design_rows = cn.design_space(cands, KEN, 86400.0, 120.0)
for r in sorted(design_rows, key=lambda r: (r["cost"], -r["mean_fraction"])):
    print(f"  {r['label']:24s} cost {r['cost']:5.0f}  coverage {r['mean_fraction']:.3f}  max gap {r['max_gap_s'] / 60:6.1f} min")
for req in (0.25, 0.5, 0.95):
    pick = cn.cheapest_meeting(design_rows, min_fraction=req)
    print(f"cheapest with coverage ≥ {req:.2f}: {pick['status']} →", pick["design"]["label"] if pick["status"] == "OPTIMAL" else pick["why"])
front = cn.pareto(design_rows)
print(f"Pareto front: {len(front)} of {len(design_rows)} designs →", [r["label"] for r in front])
```

*Verified output (executed at build, 0.33s):*

```text
  10°:4/2/1 @ 600 km       cost    60  coverage 0.306  max gap   20.0 min
  30°:4/2/1 @ 600 km       cost    60  coverage 0.099  max gap  490.0 min
  53°:4/2/1 @ 600 km       cost    60  coverage 0.061  max gap  614.0 min
  10°:6/2/1 @ 600 km       cost    70  coverage 0.249  max gap   28.0 min
  30°:6/2/1 @ 600 km       cost    70  coverage 0.091  max gap  482.0 min
  53°:6/2/1 @ 600 km       cost    70  coverage 0.055  max gap  586.0 min
  10°:12/3/1 @ 600 km      cost   120  coverage 0.911  max gap    4.0 min
  30°:12/3/1 @ 600 km      cost   120  coverage 0.302  max gap   94.0 min
  53°:12/3/1 @ 600 km      cost   120  coverage 0.182  max gap  146.0 min
cheapest with coverage ≥ 0.25: OPTIMAL → 10°:4/2/1 @ 600 km
cheapest with coverage ≥ 0.50: OPTIMAL → 10°:12/3/1 @ 600 km
cheapest with coverage ≥ 0.95: INFEASIBLE → no candidate meets coverage ≥ 95% and revisit ≤ inf s; best coverage 91.1% (10°:12/3/1 @ 600 km)
Pareto front: 2 of 9 designs → ['10°:4/2/1 @ 600 km', '10°:12/3/1 @ 600 km']
```

### 14.4 Choosing satellites: set cover

Given an existing fleet, which subset is enough to give every point a minimum share of time in view, at minimum
cost? Let a[s,p] be the fraction of time satellite s sees point p. Requiring every point to be seen for a share σ is a
covering problem:

```
min Σ_s cost_s · y_s     s.t.   Σ_s a[s,p] · y_s ≥ σ   for every point p,   y ∈ {0,1}
```

The sum of shares is an optimistic proxy, because two satellites can see the same point at the same time. The SDK
therefore re-simulates the selected subset and reports the **achieved** minimum share, so the proxy is checked.

```python
names6 = [f"s{k}" for k in range(6)]
cost6 = {n_: 1.0 + (k % 3) * 0.5 for k, n_ in enumerate(names6)}
for share in (0.05, 0.10, 0.20):
    r = cn.select_satellites(sats6, names6, KEN[:6], 86400.0, 120.0, share, cost=cost6)
    print(f"min share {share:.2f}: {r['status']}", (r.get("selected"), r.get("cost"), r.get("achieved_min_share")) if r["status"] == "OPTIMAL" else r.get("why"))
```

*Verified output (executed at build, 0.64s):*

```text
min share 0.05: OPTIMAL (['s0'], 1.0, 0.0721)
min share 0.10: OPTIMAL (['s0', 's3'], 2.0, 0.1442)
min share 0.20: OPTIMAL (['s0', 's1', 's3'], 3.5, 0.215)
```

### 14.5 Plane allocation

For a fixed number of satellites T, how many planes P (P must divide T) and what phasing F give the best coverage?
The number of layouts is small: Σ over divisors P of T of P phasing values. The SDK evaluates every one, so its answer
is exact over the layout family.

```python
pa = cn.plane_allocation(6, 600.0, 10.0, KEN, 86400.0, 120.0, objective="mean_fraction")
print(f"{pa['evaluated']} (P, F) layouts evaluated — {pa['proof']}")
print(f"best  {pa['best']['label']:22s} mean {pa['best']['mean_fraction']:.3f}, max gap {pa['best']['max_gap_s'] / 60:.0f} min")
print(f"worst {pa['worst']['label']:22s} mean {pa['worst']['mean_fraction']:.3f}, max gap {pa['worst']['max_gap_s'] / 60:.0f} min")
w_ = cn.area_weights(KEN)
print(f"area weights over the grid: {w_.min():.4f}–{w_.max():.4f} (near-equal: Kenya spans only ±4.5° of latitude)")
```

*Verified output (executed at build, 0.38s):*

```text
12 (P, F) layouts evaluated — exhaustive over every (P, F) with P | T
best  10°:6/3/2 @ 600 km     mean 0.457, max gap 12 min
worst 10°:6/6/5 @ 600 km     mean 0.088, max gap 96 min
area weights over the grid: 0.9969–1.0000 (near-equal: Kenya spans only ±4.5° of latitude)
```

## Chapter 15 — Lifecycle, orbital congestion and constellation twins

### 15.1 Orbital congestion: the kinetic-gas screening model

Treat the objects in a spherical shell of altitude h and width w as a gas of uniform density:

```
V = (4/3) π ((R⊕ + h + w)³ − (R⊕ + h)³)          shell volume, km³
n = N / V                                         object density, km⁻³
rate = n · v_rel · σ                              encounters per second for one satellite, σ = cross-section
collisions over τ:    N_c = n v_rel π (2r)² τ     (two objects of radius r touch within 2r)
conjunctions within a screening distance d:   N_d = n v_rel π d² τ
```

With v_rel ≈ 10 km/s in LEO, a few thousand objects in a 50 km shell give about a hundred 1 km conjunctions per satellite
per year. Each of those is an alert the operator's flight dynamics team has to assess. Collision **probability** is
small; conjunction **workload** is a real operating cost of an altitude choice.

```python
N, h, w, rad, yrs = 3000, 550.0, 50.0, 1.0, 5.0
V = 4 / 3 * math.pi * ((astro.RE + h + w) ** 3 - (astro.RE + h) ** 3)
dens = N / V
tau = yrs * 365.25 * 86400
col = dens * 10.0 * math.pi * (2 * rad / 1000) ** 2 * tau
conj = dens * 10.0 * math.pi * 1.0 ** 2 * tau
sr = cn.shell_risk({h: N}, w, h, rad, yrs)
print(f"shell {h:g}–{h + w:g} km: V = {V:.3e} km³, n = {dens:.3e} /km³")
print(f"by hand over {yrs:g} y: {col:.3e} collisions, {conj:.0f} conjunctions < 1 km | SDK {sr['expected_collisions']:.3e}, {sr['conjunctions_per_year']:.1f} per year")
print("model:", sr["model"])
catalog = {450.0: 800, 550.0: 3000, 600.0: 1200, 800.0: 1500}
for r in cn.congestion_front(cn.pareto(design_rows), catalog, 50.0, 1.0, 5.0):
    print(f"  {r['label']:24s} fleet conjunctions/year {r['fleet_conjunctions_per_year']:8.1f}  expected collisions {r['fleet_expected_collisions']:.2e}")
```

*Verified output (executed at build, 0.00s):*

```text
shell 550–600 km: V = 3.038e+10 km³, n = 9.876e-08 /km³
by hand over 5 y: 1.958e-03 collisions, 490 conjunctions < 1 km | SDK 1.958e-03, 97.9 per year
model: kinetic-gas screening estimate (not operational risk)
  10°:4/2/1 @ 600 km       fleet conjunctions/year    154.4  expected collisions 3.09e-03
  10°:12/3/1 @ 600 km      fleet conjunctions/year    463.3  expected collisions 9.27e-03
```

### 15.2 End-of-life disposal

Lowering the perigee from a circular altitude h to a disposal perigee h_d (so that drag removes the satellite within
the licence's deadline) is the first burn of a Hohmann transfer:

```
Δv = √(μ/r) · (1 − √( 2 r_d / (r + r_d) ))
```

The propellant comes from the rocket equation, and must be **reserved**: a satellite that spends its disposal
propellant on station-keeping has broken its licence condition.

```python
for alt_, hd in ((550.0, 300.0), (800.0, 300.0), (1200.0, 300.0)):
    r_, rd = astro.RE + alt_, astro.RE + hd
    dv = math.sqrt(astro.MU / r_) * (1 - math.sqrt(2 * rd / (r_ + rd)))
    dsp = cn.disposal(alt_, hd, 120.0, 220.0)
    print(f"{alt_:6.0f} km → perigee {hd:g} km: Δv {dv * 1000:6.2f} m/s by hand, SDK {dsp['delta_v_m_s']} m/s, propellant {dsp['propellant_kg']} kg — {dsp['check']}")
```

*Verified output (executed at build, 0.00s):*

```text
   550 km → perigee 300 km: Δv  70.01 m/s by hand, SDK 70.007 m/s, propellant 3.8313 kg — confirm natural decay from the disposal perigee meets the licensing authority's deadline (drag model + solar forecast)
   800 km → perigee 300 km: Δv 135.68 m/s by hand, SDK 135.684 m/s, propellant 7.3144 kg — confirm natural decay from the disposal perigee meets the licensing authority's deadline (drag model + solar forecast)
  1200 km → perigee 300 km: Δv 232.66 m/s by hand, SDK 232.657 m/s, propellant 12.2673 kg — confirm natural decay from the disposal perigee meets the licensing authority's deadline (drag model + solar forecast)
```

### 15.3 Spares: the Poisson shortfall and dynamic programming

If satellites in a plane fail at rate λ per satellite-year, the number of failures in a plane of n satellites over H
years is Poisson with mean μ = nλH. With s in-orbit spares the expected shortfall is

```
E[(N − s)⁺] = Σ_{k > s} (k − s) · e^(−μ) μ^k / k!
```

and each shortfall costs an outage until a replacement arrives. Allocating a budget of spares across planes to
minimise the total expected outage is separable, so dynamic programming over (plane, spares used) is exact.

```python
planes = {"A": 6, "B": 6, "C": 4}
for budget in (0, 2, 4):
    sp = cn.spares_plan(planes, 0.08, 5.0, 1, budget, 90.0)
    print(f"budget {budget}: {sp['status']} ({sp['proof']}) spares {sp['spares']}, expected outage {sp['expected_outage_days']:.1f} d (none: {sp['no_spares_outage_days']:.1f} d)")
mu_ = 6 * 0.08 * 5.0
print(f"plane A by hand: μ = {mu_:.2f}; E[(N − 1)+] = {sum((k - 1) * math.exp(-mu_) * mu_ ** k / math.factorial(k) for k in range(2, 60)):.4f}")
```

*Verified output (executed at build, 0.00s):*

```text
budget 0: OPTIMAL (dynamic programming over planes (exact)) spares {'A': 0, 'B': 0, 'C': 0}, expected outage 576.0 d (none: 576.0 d)
budget 2: OPTIMAL (dynamic programming over planes (exact)) spares {'A': 1, 'B': 1, 'C': 0}, expected outage 412.3 d (none: 576.0 d)
budget 4: OPTIMAL (dynamic programming over planes (exact)) spares {'A': 1, 'B': 2, 'C': 1}, expected outage 278.3 d (none: 576.0 d)
plane A by hand: μ = 2.40; E[(N − 1)+] = 1.4907
```

### 15.4 Deployment by J2 drift

A launch puts several satellites into one parking plane. To reach planes with different RAAN without a costly plane
change, raise them to the operational altitude at different times: while they wait at the parking altitude, the
differential J2 drift Ω̇(h_park) − Ω̇(h_op) separates the planes for free. The waiting time for an offset ΔΩ is
ΔΩ / |Ω̇_park − Ω̇_op|. The drift has a direction. At 53° a lower parking orbit drifts **west** faster than the
operational shell, so it can only reach planes west of (at lower RAAN than) the launch plane, unless it waits almost a
full 360° cycle. A plane on the wrong side is effectively unreachable within the horizon, and the problem becomes
INFEASIBLE with the rows that conflict. `deployment_schedule` is an integer programme that assigns satellites from launches to planes,
given launch dates and capacities. It reports when each plane becomes operational and the service delivered over the
horizon.

```python
planes_ = {"P1": {"n": 2, "raan": 40.0}, "P2": {"n": 2, "raan": 25.0}, "P3": {"n": 2, "raan": 10.0}}
for launches in ({"L1": {"day": 0.0, "raan": 40.0, "capacity": 6}},
                 {"L1": {"day": 0.0, "raan": 40.0, "capacity": 4}, "L2": {"day": 60.0, "raan": 10.0, "capacity": 2}}):
    dep = cn.deployment_schedule(planes_, launches, 550.0, 400.0, 53.0, 365.0)
    print(f"launches {list(launches)}: {dep['status']}, complete on day {dep['constellation_complete_day']}, service {dep['service_satellite_days']} satellite-days")
    for row in dep["plan"]:
        print(f"  {row['launch']} → {row['plane']}: {row['satellites']} satellites, operational on day {row['operational_day']}")
print("drift times (days):", dep["transfer_days"])
bad = cn.deployment_schedule({"P1": {"n": 2, "raan": 40.0}, "P2": {"n": 2, "raan": 55.0}}, {"L1": {"day": 0.0, "raan": 40.0, "capacity": 4}},
                             550.0, 400.0, 53.0, 365.0)
print("planes east of the launch plane:", bad["status"], "|", bad.get("why"))
dd = math.degrees(astro.j2_rates(astro.RE + 400.0, 0.0, math.radians(53.0))[0] - astro.j2_rates(astro.RE + 550.0, 0.0, math.radians(53.0))[0]) * 86400
print(f"differential drift 400 vs 550 km at 53°: {dd:+.4f} °/day → 15° of separation takes {15 / abs(dd):.0f} days")
```

*Verified output (executed at build, 0.02s):*

```text
launches ['L1']: OPTIMAL, complete on day 83.93, service 1938.21 satellite-days
  L1 → P1: 2 satellites, operational on day 0.0
  L1 → P2: 2 satellites, operational on day 41.97
  L1 → P3: 2 satellites, operational on day 83.93
launches ['L1', 'L2']: OPTIMAL, complete on day 60.0, service 1986.07 satellite-days
  L1 → P1: 2 satellites, operational on day 0.0
  L1 → P2: 2 satellites, operational on day 41.97
  L2 → P3: 2 satellites, operational on day 60.0
drift times (days): {'L1->P1': 0.0, 'L1->P2': 41.97, 'L1->P3': 83.93, 'L2->P1': 923.24, 'L2->P2': 965.21, 'L2->P3': 0.0}
planes east of the launch plane: INFEASIBLE | these requirements cannot all hold together: fill|P2
differential drift 400 vs 550 km at 53°: -0.3574 °/day → 15° of separation takes 42 days
```

### 15.5 Failures, the constellation twin and replacement

**Failure impact.** Removing each satellite in turn and recomputing coverage shows which satellites the service
depends on most. `random_failures` samples independent failures with probability q and reports the distribution of
coverage.

**Constellation twin.** The twin keeps the planned constellation, the status of each satellite (operational, degraded,
failed, restored) and an event log, and recomputes coverage against the baseline when the status changes.

**Replacement.** Satellites reach end of life on known dates. A MILP chooses how many replacements to launch each year
(each campaign has a fixed cost, each satellite a unit cost, and the launch cadence is limited), so that at least the
required number are in service every year.

```python
tw = cn.ConstellationTwin(dict(zip(names6, sats6)), KEN, 86400.0, 120.0)
tw.event("s0", "failed", "reaction wheel")
c = tw.compare()
fi = cn.failure_impact(sats6, names6, KEN, 86400.0, 120.0)
print(f"twin after s0 failed: coverage loss {c['coverage_loss']:.4f}; not operational {c['not_operational']}")
print(f"single-failure analysis: baseline {fi['baseline']['mean_fraction']:.4f}; worst {fi['worst_single']['failed']} → {fi['worst_single']['mean_fraction']:.4f}")
rf = cn.random_failures(sats6, names6, KEN, 86400.0, 240.0, 0.1, n=60, seed=0)
print({k: rf[k] for k in rf if k not in ("samples",)})
rp = cn.replacement_plan([2027.5, 2029.0, 2031.0, 2031.5], {y: 4 for y in range(2027, 2034)}, 5, 5.0, 10.0, 3, 2027)
print(f"replacement: {rp['status']} cost {rp['cost']}, launches {rp['launches']}, in service {rp['in_service']}")
```

*Verified output (executed at build, 0.33s):*

```text
twin after s0 failed: coverage loss 0.0072; not operational ['s0']
single-failure analysis: baseline 0.2488; worst ['s1'] → 0.2413
{'q': 0.1, 'n': 60, 'mean': 0.2433, 'p5': 0.2343, 'p50': 0.2489, 'min': 0.1684, 'evidence': 'SIMULATED (independent failures)'}
replacement: OPTIMAL cost 55.0, launches {2028: 1, 2029: 3, 2033: 1}, in service {2027: 4, 2028: 4, 2029: 6, 2030: 6, 2031: 5, 2032: 4, 2033: 4}
```

**Labs:** use cases 14–15 (coverage from the visibility table by hand, the inclination sweep, design space and front,
set cover, plane allocation, kinetic-gas congestion, disposal, the Poisson spares DP, J2-drift deployment, the twin and
replacement).

---

# Part 6 — Earth-Observation Scheduling and Delivery (§3.5)

Earth observation turns requests into images and images into products: a flood extent for a county disaster team, a
crop map for an agriculture ministry, a coastline change for a port. The planner decides which satellite images
which target when, how the data gets down, and where it is processed. Interpretation of the products belongs to a
validated model with a named owner. Without one, QUFlow refuses to interpret.

## Chapter 16 — Opportunities and observation scheduling

### 16.1 From geometry to imaging opportunities

An **opportunity** is a time when a satellite can image a target. It must pass five filters, and the SDK records the
reason whenever one fails:

1. **Geometry.** The off-nadir angle to the target is within the satellite's agility limit. The off-nadir angle is
   the nadir angle η of Chapter 1, now towards a target instead of a station.
2. **Sensor.** The target's sensor (optical, multispectral, SAR) is on board.
3. **Daylight.** Optical sensors need the Sun above the target's minimum elevation. SAR works at night and through
   cloud.
4. **Cloud.** Optical images carry P(clear) = 1 − cloud forecast, a PREDICTION from a registered model.
5. **Quality.** Each opportunity is scored. Quality falls with off-nadir angle (resolution degrades roughly as
   1/cos² η) and, for optical sensors, with cloud.

```python
from quflow_space import eo
dd = demo.build(0)
print("synthetic cloud forecast (PREDICTION):", dd["cloud"])
io_ = eo.imaging_opportunities(dd["satellites"], list(dd["targets"].values()), 86400.0, 30.0, dd["cloud"])
opps1 = io_["opportunities"]
from collections import Counter
print(f"{len(opps1)} opportunities in 1 day; per satellite {dict(Counter(o['satellite'] for o in opps1))}")
for o in opps1[:8]:
    print(f"  {o['id']:6s} {o['satellite']:6s} → {o['target']:15s} t {o['t'] / 3600:6.2f} h  off-nadir {o['off_nadir_deg']:5.1f}°  "
          f"roll {o['roll_deg']:+6.1f}°  P(clear) {o['p_clear']:.3f}  quality {o['quality']:.3f}")
for t, why in io_["no_opportunity"].items():
    print(f"no opportunity for {t}: {'; '.join(why)}")
print(io_["note"])
io3 = eo.imaging_opportunities(dd["satellites"], list(dd["targets"].values()), 3 * 86400.0, 30.0, dd["cloud"])
opps3 = io3["opportunities"]
print(f"\nover 3 days: {len(opps3)} opportunities; per target {dict(Counter(o['target'] for o in opps3))}")
print("still no opportunity:", {t: w for t, w in io3["no_opportunity"].items()})
```

*Verified output (executed at build, 0.14s):*

```text
synthetic cloud forecast (PREDICTION): {'eldoret-maize': 0.482, 'kisumu-rice': 0.262, 'garissa-flood': 0.125, 'lodwar-drought': 0.11, 'lamu-coast': 0.588, 'mombasa-port': 0.648}
3 opportunities in 1 day; per satellite {'EQ-1': 2, 'EO-2': 1}
  o1     EQ-1   → eldoret-maize   t   9.63 h  off-nadir   4.5°  roll   -4.5°  P(clear) 0.518  quality 0.516
  o2     EQ-1   → lodwar-drought  t  11.36 h  off-nadir  15.7°  roll  +15.7°  P(clear) 0.890  quality 0.857
  o3     EO-2   → lamu-coast      t  11.97 h  off-nadir  26.5°  roll  -26.5°  P(clear) 0.412  quality 0.369
no opportunity for kisumu-rice: EO-1: never within 30° off-nadir in daylight; EO-2: never within 30° off-nadir in daylight; EQ-1: no optical instrument; SAR-1: no optical instrument
no opportunity for garissa-flood: EO-1: no SAR instrument; EO-2: no SAR instrument; EQ-1: no SAR instrument; SAR-1: never within 50° off-nadir
no opportunity for mombasa-port: EO-1: never within 30° off-nadir in daylight; EO-2: never within 30° off-nadir in daylight; EQ-1: no optical instrument; SAR-1: no optical instrument
geometric + daylight + agility feasibility; cloud enters as a forecast (PREDICTION) when supplied

over 3 days: 10 opportunities; per target {'eldoret-maize': 4, 'lodwar-drought': 3, 'lamu-coast': 1, 'kisumu-rice': 1, 'garissa-flood': 1}
still no opportunity: {'mombasa-port': ['EO-1: never within 30° off-nadir in daylight', 'EO-2: never within 30° off-nadir in daylight', 'EQ-1: no optical instrument', 'SAR-1: no optical instrument']}
```

### 16.2 Agility: can the satellite slew between two images?

A satellite images one target, then rotates (slews) to point at the next. If the roll angle changes by Δθ and the
satellite slews at ω deg/s and needs a settle time τ to stabilise, the transition is feasible only if

```
t_start(next) − t_end(previous) ≥ |θ_next − θ_prev| / ω + τ
```

Pairs of opportunities on the same satellite that violate this are **conflicts**. So are two opportunities that
overlap in time on the same satellite, and two images of the same target beyond the requested count.

```python
ag = {k: {"slew_deg_s": s.slew_deg_s, "settle_s": 10.0} for k, s in dd["satellites"].items()}
o1 = {"id": "x1", "satellite": "EO-1", "target": "a", "t": 5.0, "start": 0.0, "end": 10.0, "roll_deg": -20.0, "priority": 1, "quality": 1.0}
for gap in (30.0, 60.0):
    o2 = {"id": "x2", "satellite": "EO-1", "target": "b", "t": 15.0 + gap, "start": 10.0 + gap, "end": 20.0 + gap, "roll_deg": 20.0, "priority": 1, "quality": 1.0}
    need = 40.0 / ag["EO-1"]["slew_deg_s"] + 10.0
    print(f"gap {gap:4.0f} s, need {need:.0f} s (40° at {ag['EO-1']['slew_deg_s']} °/s + 10 s settle): checker →",
          eo.check_observations([o1, o2], ag) or "feasible")
```

*Verified output (executed at build, 0.00s):*

```text
gap   30 s, need 37 s (40° at 1.5 °/s + 10 s settle): checker → ['x1 and x2 cannot both be imaged (slew/settle)']
gap   60 s, need 37 s (40° at 1.5 °/s + 10 s settle): checker → feasible
```

### 16.3 Scheduling as a maximum weighted independent set

Build the **conflict graph**: one vertex per opportunity, weighted by its value (priority × quality × P(clear)), and an
edge per conflicting pair. A feasible schedule is an independent set (no two chosen vertices conflict), and the best
schedule is a **maximum weighted independent set** (MWIS):

```
maximise  Σ_o value_o · x_o
subject to  x_a + x_b ≤ 1                 for every conflicting pair (a, b)
            Σ_{o of target j} x_o ≤ k_j    at most k_j images per target
            Σ_{o of satellite s} x_o · image_gbit ≤ storage_s     (optional)
            x ∈ {0,1}
```

MWIS is NP-hard in general, but the conflict graphs of a day's planning are sparse and HiGHS solves them exactly in
milliseconds. The greedy baseline takes opportunities in order of value and keeps each one that does not conflict with
those already chosen.

```python
ex = eo.observation_schedule(opps3, ag)
gr = eo.greedy_observations(opps3, ag)
print(f"MILP {ex['status']} value {ex['value']:.4f} ({ex['conflict_pairs']} conflict pairs) | greedy {gr['status']} value {gr['value']:.4f}")
print("targets served:", ex["targets_served"], "| unserved:", ex["targets_unserved"])
for a in ex["acquisitions"]:
    print(f"  {a['id']:6s} {a['satellite']:6s} → {a['target']:15s} at {a['t'] / 3600:5.2f} h, value {a['priority'] * a['quality'] * a['p_clear']:.3f}")
assert eo.check_observations(ex["acquisitions"], ag) == [] and eo.check_observations(gr["acquisitions"], ag) == []
```

*Verified output (executed at build, 0.00s):*

```text
MILP OPTIMAL value 12.4480 (2 conflict pairs) | greedy FEASIBLE value 12.4480
targets served: ['eldoret-maize', 'garissa-flood', 'kisumu-rice', 'lamu-coast', 'lodwar-drought'] | unserved: []
  o2     EQ-1   → eldoret-maize   at  9.63 h, value 0.802
  o10    EO-2   → lamu-coast      at 11.97 h, value 0.304
  o9     EQ-1   → lodwar-drought  at 57.88 h, value 3.143
  o5     EO-1   → kisumu-rice     at 60.65 h, value 0.993
  o6     SAR-1  → garissa-flood   at 65.75 h, value 5.284
```

### 16.4 Coordination, request allocation and revisit

**Coordination value.** If each satellite plans on its own, two of them may image the same target while another
target is missed. Coordinated planning (one MWIS over the whole fleet) removes the duplicates. The difference in
unique-target value is the **value of coordination**, a number to show an operator considering a shared planning
service.

**Request allocation.** When each satellite can take only so many requests per day, assigning requests to satellites
is a capacitated assignment (a small MILP).

**Revisit.** For a target, the revisit statistics are the gaps between successive access times over a horizon H. The
**minimum set of acquisitions** that keeps every gap ≤ G is found greedily by the farthest-reach rule: from the current
time, jump to the latest access within G. This greedy is provably optimal for interval covering on a line.

```python
cv = eo.coordination_value(opps3, ag)
i_, k_ = cv["independent"], cv["coordinated"]
print(f"independent: {i_['acquisitions']} images, {i_['unique_targets']} targets, {i_['duplicates']} duplicates, value {i_['value_unique']:.3f}")
print(f"coordinated: {k_['acquisitions']} images, {k_['unique_targets']} targets, {k_['duplicates']} duplicates, value {k_['value_unique']:.3f}")
al = eo.allocate_requests(opps3, {"EO-1": 1, "EO-2": 1, "SAR-1": 1, "EQ-1": 1})
print(f"allocation {al['status']}: {al['allocation']}; unallocated {al['unallocated']}; load {al['load']}")
acc = sorted(o["t"] for o in opps3 if o["target"] == "eldoret-maize")
rv = eo.revisit(acc, 3 * 86400.0)
print(f"eldoret-maize: accesses at {[round(t / 3600, 1) for t in acc]} h; max gap {rv['max_gap_s'] / 3600:.2f} h, mean gap {rv['mean_gap_s'] / 3600:.2f} h")
for G_h in (24, 36, 48):
    m = eo.min_acquisitions(acc, 3 * 86400.0, G_h * 3600.0)
    print(f"  keep every gap ≤ {G_h:2d} h: {m['status']}", f"{m['count']} acquisitions" if m["status"] == "OPTIMAL" else m["why"])
```

*Verified output (executed at build, 0.02s):*

```text
independent: 5 images, 4 targets, 1 duplicates, value 11.103
coordinated: 5 images, 5 targets, 0 duplicates, value 12.448
allocation OPTIMAL: {'eldoret-maize': 'EO-1', 'garissa-flood': 'SAR-1', 'lamu-coast': 'EO-2', 'lodwar-drought': 'EQ-1'}; unallocated ['kisumu-rice']; load {'EO-1': 1, 'EO-2': 1, 'SAR-1': 1, 'EQ-1': 1}
eldoret-maize: accesses at [9.6, 33.8, 56.2, 60.7] h; max gap 24.12 h, mean gap 14.40 h
  keep every gap ≤ 24 h: INFEASIBLE no access between 34680 s and 121530 s: gap 86850 s > 86400 s
  keep every gap ≤ 36 h: OPTIMAL 2 acquisitions
  keep every gap ≤ 48 h: OPTIMAL 1 acquisitions
```

## Chapter 17 — Delivery, emergencies, multi-sensor plans and campaigns

### 17.1 Acquisition and downlink with onboard storage

An image is worth nothing until it reaches the ground. The joint problem chooses acquisitions **and** assigns their
data to later contacts, within the recorder's capacity:

```
variables   a_o ∈ {0,1}: acquire o;   f[o,c] ∈ [0,1]: share of o's data sent in contact c (only if c starts after o)
            Σ_c f[o,c] ≤ a_o                              send only what was acquired
            Σ_o f[o,c] · image_gbit ≤ capacity_c           contact capacity
            storage at each acquisition time ≤ recorder    (data acquired so far − data sent so far)
objective   max Σ value_o · Σ_c f[o,c] − λ Σ latency · f    (delivered value, then low latency)
```

Acquired-but-undelivered images are reported separately, because they are a planning failure, not a success.

```python
opps_d = [{"id": f"o{i}", "target": f"t{i}", "satellite": "A", "t": 600.0 * i, "priority": 1 + (i * 7) % 5, "quality": 0.6 + 0.05 * (i % 4)} for i in range(6)]
for c0_cap, rec in ((3.0, 2.0), (3.0, 4.0), (1.0, 2.0)):
    cts = [{"id": "c0", "satellite": "A", "start": 1500.0, "end": 2000.0, "capacity_gbit": c0_cap},
           {"id": "c1", "satellite": "A", "start": 3500.0, "end": 4000.0, "capacity_gbit": 2.0}]
    r = eo.acquisition_downlink(opps_d, cts, {"A": rec}, 1.0)
    print(f"contact c0 {c0_cap:g} Gbit, recorder {rec:g} Gbit: {r['status']} acquired {r['acquired']}, delivered {r['delivered']}, "
          f"value {r['delivered_value']:.2f}, mean latency {r['mean_latency_s']:.0f} s, stranded {r['acquired_not_delivered']}")
```

*Verified output (executed at build, 0.10s):*

```text
contact c0 3 Gbit, recorder 2 Gbit: OPTIMAL acquired 4, delivered 4, value 8.50, mean latency 1200 s, stranded []
contact c0 3 Gbit, recorder 4 Gbit: OPTIMAL acquired 6, delivered 5, value 9.95, mean latency 1600 s, stranded ['o5']
contact c0 1 Gbit, recorder 2 Gbit: OPTIMAL acquired 3, delivered 3, value 7.85, mean latency 1933 s, stranded []
```

### 17.2 Emergency re-planning

A flood is reported at Garissa with a 72-hour deadline. The routine plan already exists and customers expect it. The
SDK re-plans in three lexicographic stages, each solved exactly and fixed before the next:

1. **Serve the emergency.** Maximise emergency value, subject to the deadline and the agility constraints.
2. **Keep routine value.** With stage 1's value fixed, maximise the routine value retained.
3. **Disturb as little as possible.** With both fixed, minimise the number of routine acquisitions displaced.

Lexicographic optimisation makes the priority order explicit and auditable. No weight can trade a little emergency
value for a lot of routine value.

```python
routine = [o for o in opps3 if o["target"] != "garissa-flood"]
base = eo.observation_schedule(routine, ag)
base_ids = [o["id"] for o in base["acquisitions"]]
for deadline_h in (72.0, 12.0):
    em = eo.emergency_replan(opps3, base_ids, {"garissa-flood": {"priority": 10, "deadline_s": deadline_h * 3600.0}}, ag)
    print(f"deadline {deadline_h:4.0f} h: emergency served {em['emergency_served'] or 'NOT SERVED'}; routine value kept "
          f"{em['retained_routine_value']:.3f} of {em['original_routine_value']:.3f}; displaced {em['displaced']}")
flood = [(o["satellite"], round(o["t"] / 3600, 2)) for o in opps3 if o["target"] == "garissa-flood"]
print("Garissa opportunities (satellite, hour):", flood)
```

*Verified output (executed at build, 0.03s):*

```text
deadline   72 h: emergency served ['garissa-flood']; routine value kept 7.164 of 7.164; displaced []
deadline   12 h: emergency served NOT SERVED; routine value kept 7.164 of 7.164; displaced []
Garissa opportunities (satellite, hour): [('SAR-1', 65.75)]
```

Only SAR-1 can image the flood: the target requires SAR, and SAR sees through the cloud that usually accompanies
floods. If no SAR opportunity falls before the deadline, the plan says the emergency is **not served**. It does not
quietly substitute an optical image.

### 17.3 Multi-sensor requirements

Different targets need different evidence. An optical target needs a high probability of at least one clear image; a
SAR target needs a number of acquisitions. With independent cloud between passes:

```
P(at least one clear) = 1 − Π_{o chosen} (1 − p_clear,o)
⇔  Σ_{o chosen} −ln(1 − p_clear,o) ≥ −ln(1 − P_target)          (a linear constraint in the choice variables)
```

Taking logarithms turns the product into a sum, which makes the probability requirement linear. The MILP then
minimises the number of acquisitions that meet every requirement, subject to agility.

```python
print("asking for two SAR images of Garissa:", eo.multisensor_plan(opps3, {"garissa-flood": {"sar": 2}}, ag).get("why"))
needs = {"garissa-flood": {"sar": 1}, "eldoret-maize": {"optical_p": 0.8}, "lodwar-drought": {"optical_p": 0.95}}
ms = eo.multisensor_plan(opps3, needs, ag)
print(f"{ms['status']}: {ms.get('count')} acquisitions {ms.get('acquisitions')}")
for t, a in ms["achieved"].items():
    print(f"  {t:15s} achieved {a}")
if ms["status"] == "OPTIMAL":
    chosen = [o for o in opps3 if o["id"] in ms["acquisitions"] and o["target"] == "eldoret-maize"]
    print(f"eldoret-maize by hand: 1 − Π(1 − p) = {1 - math.prod(1 - o['p_clear'] for o in chosen):.4f} from {[o['p_clear'] for o in chosen]}")
```

*Verified output (executed at build, 0.02s):*

```text
asking for two SAR images of Garissa: these requirements cannot all hold together: sar|garissa-flood
OPTIMAL: 6 acquisitions ['o1', 'o3', 'o4', 'o6', 'o7', 'o9']
  garissa-flood   achieved {'p_clear_optical': 0.0, 'sar': 1}
  eldoret-maize   achieved {'p_clear_optical': 0.888, 'sar': 0}
  lodwar-drought  achieved {'p_clear_optical': 0.9879, 'sar': 0}
eldoret-maize by hand: 1 − Π(1 − p) = 0.8880 from [0.518, 0.518, 0.518]
```

### 17.4 Processing allocation and the interpretation gate

Raw data must be processed into products at a ground site: a local cloud in Kenya, or a larger, faster but more
distant one. Each site has capacity (hours), throughput (Gbit/h), a transfer time per Gbit and a fixed delay. Assigning
products to sites so that every product meets its deadline, at the lowest total delivery time, is an assignment MILP
with capacity rows.

The products themselves (flood extent, crop condition) are **interpretations**. `InterpretationGate` refuses to
interpret unless a model is registered for that task, with validation evidence, a region of validity and a named
owner. Interpretation outside the registered region is refused too.

```python
prods = {"flood-map": {"gbit": 6.0, "deadline_s": 3600.0, "ready_s": 0.0}, "crop-map": {"gbit": 30.0, "deadline_s": 3 * 3600.0, "ready_s": 0.0},
         "coast-map": {"gbit": 12.0, "deadline_s": 6 * 3600.0, "ready_s": 1800.0}}
for eu_h in (10.0, 1.5, 1.0):
    sites = {"KE-cloud": {"capacity_h": 3.0, "gbit_per_h": 10.0, "transfer_s_per_gbit": 20.0, "fixed_delay_s": 600.0},
             "EU-cloud": {"capacity_h": eu_h, "gbit_per_h": 25.0, "transfer_s_per_gbit": 60.0, "fixed_delay_s": 900.0}}
    pa_ = eo.processing_allocation(prods, sites)
    print(f"EU capacity {eu_h:4.1f} h: {pa_['status']}", (pa_.get("assignment"), pa_.get("delivery_s")) if pa_["status"] == "OPTIMAL" else pa_.get("why"))
print("by hand: crop-map at KE takes 30/10 h + 600 s + 600 s = 12 000 s > 10 800 s deadline, so it must go to the EU site")
from quflow_space.exceptions import ScientificBasisRequired
gate = eo.InterpretationGate()
try:
    gate.interpret("flood_extent", "img-garissa-001")
except ScientificBasisRequired as e:
    print("no model:", e)
gate.register("flood-sar-v2", "flood_extent", {"f1": 0.87, "test_sites": 14}, "East Africa", "county disaster team (synthetic)")
print("registered model:", gate.interpret("flood_extent", "img-garissa-001", "flood-sar-v2"))
```

*Verified output (executed at build, 0.03s):*

```text
EU capacity 10.0 h: OPTIMAL ({'coast-map': 'EU-cloud', 'crop-map': 'EU-cloud', 'flood-map': 'EU-cloud'}, {'coast-map': 5148.0, 'crop-map': 7020.0, 'flood-map': 2124.0})
EU capacity  1.5 h: OPTIMAL ({'coast-map': 'KE-cloud', 'crop-map': 'EU-cloud', 'flood-map': 'EU-cloud'}, {'coast-map': 6960.0, 'crop-map': 7020.0, 'flood-map': 2124.0})
EU capacity  1.0 h: INFEASIBLE these requirements cannot all hold together: assign|crop-map, cap|EU-cloud
by hand: crop-map at KE takes 30/10 h + 600 s + 600 s = 12 000 s > 10 800 s deadline, so it must go to the EU site
no model: no validated model registered for 'flood_extent': QUFlow schedules acquisitions; interpreting image content needs a validated remote-sensing model
registered model: {'image': 'img-garissa-001', 'task': 'flood_extent', 'model_id': 'flood-sar-v2', 'value': None, 'output_type': 'PREDICTION', 'validation': {'f1': 0.87, 'test_sites': 14}, 'validated_region': 'East Africa'}
```

### 17.5 Campaigns: repeated observations with spacing

A crop-monitoring campaign needs k images of a field, at least Δ apart, within a season. Each satellite can take at
most a set number of campaign images per day. The campaign MILP:

```
Σ_{o of target j} x_o ≥ k_j · z_j                       (z_j = campaign j completed)
x_a + x_b ≤ 1   for two images of the same target closer than Δ_j
Σ_{o of satellite s on day d} x_o ≤ per_day_s
maximise Σ_j priority_j · z_j      (completed campaigns count, partial ones do not)
```

```python
needs_c = {"eldoret-maize": {"k": 3, "spacing_s": 12 * 3600.0, "priority": 3}, "lodwar-drought": {"k": 2, "spacing_s": 24 * 3600.0, "priority": 4},
           "kisumu-rice": {"k": 4, "spacing_s": 18 * 3600.0, "priority": 2}}
cp3 = eo.campaign_plan(opps3, needs_c, {"EO-1": 2, "EO-2": 2, "SAR-1": 2, "EQ-1": 2})
print(f"{cp3['status']}: completed {cp3['completed']}, incomplete {cp3['incomplete']}, {cp3['acquisitions']} acquisitions")
for t, days in cp3["acquisition_days"].items():
    print(f"  {t}: days {days}")
```

*Verified output (executed at build, 0.00s):*

```text
PARTIAL: completed ['eldoret-maize', 'lodwar-drought'], incomplete ['kisumu-rice'], 5 acquisitions
  eldoret-maize: days [0.401, 1.407, 2.34]
  lodwar-drought: days [0.473, 2.412]
  kisumu-rice: days []
```

**Labs:** use cases 16–17 (slew feasibility by hand, opportunities with exclusion reasons, MWIS against greedy with a
checker, coordination value, revisit and farthest-reach covering, acquisition and downlink, three-stage emergency
re-planning, the log-linearised probability requirement, processing allocation with the interpretation gate, and
campaigns).

---

# Part 7 — Space Logistics (§3.6)

Space logistics moves mass: payloads onto rockets, components through supply chains, data through ground stations,
propellant to servicers and tugs, and parts to an orbital assembly. It is classic operations research (knapsacks,
assignment, network flow, routing, scheduling) with space physics in the costs and constraints. Launch providers,
regulators and the operator's flight dynamics team keep their authority. QUFlow builds manifests and plans.

## Chapter 18 — Launch logistics, supply chains and the ground segment

### 18.1 Payload–vehicle compatibility

Before any optimisation, each (payload, vehicle) pair is checked against hard rules, and every failure is named:

| Rule | Check |
|---|---|
| orbit class | the vehicle serves the payload's orbit (LEO, SSO, GTO …) |
| mass | m_payload ≤ capacity of the vehicle to that orbit |
| diameter | payload diameter ≤ fairing diameter |
| volume | payload volume ≤ fairing volume |
| inclination | the payload's inclination is within the vehicle's range from its site |
| date | the vehicle's launch day is inside the payload's window |

```python
from quflow_space import logistics as lg
P_ = demo.payloads()
V_ = demo.vehicles()
for p in P_.values():
    print(f"{p.id:10s} {p.mass_kg:7.1f} kg {p.orbit:4s} {p.inc_deg:5.1f}° window {p.earliest_day}–{p.latest_day}, priority {p.priority:g}")
for v in V_.values():
    print(f"{v.id:14s} capacity {v.capacity_kg}, fairing {v.fairing_m3} m³ / ⌀{v.fairing_diameter_m} m, cost {v.cost}, day {v.date_day}, rideshare {v.rideshare}")
mat = lg.compatibility_matrix(list(P_.values()), list(V_.values()))
for p, row in mat.items():
    print(f"  {p:10s}", {v: (why or "OK") for v, why in row.items()})
```

*Verified output (executed at build, 0.00s):*

```text
KE-CUBE-1      4.0 kg SSO   97.6° window 0–120, priority 5
EO-3         120.0 kg SSO   97.6° window 30–200, priority 8
IOT-A         25.0 kg LEO   45.0° window 0–365, priority 3
UNI-SCI       12.0 kg LEO   45.0° window 0–365, priority 4
COM-GEO     3200.0 kg GTO   27.0° window 0–365, priority 9
RIDESHARE-SSO  capacity {'SSO': 500.0}, fairing 4.0 m³ / ⌀1.5 m, cost 3.0, day 60, rideshare True
SMALL-LEO      capacity {'LEO': 300.0, 'SSO': 200.0}, fairing 1.5 m³ / ⌀1.2 m, cost 4.0, day 90, rideshare True
MEDIUM         capacity {'LEO': 8000.0, 'GTO': 4000.0, 'SSO': 6000.0}, fairing 60.0 m³ / ⌀4.6 m, cost 6.0, day 150, rideshare False
  KE-CUBE-1  {'RIDESHARE-SSO': 'OK', 'SMALL-LEO': 'OK', 'MEDIUM': ["launch day 150 outside the payload's window 0–120"]}
  EO-3       {'RIDESHARE-SSO': 'OK', 'SMALL-LEO': 'OK', 'MEDIUM': 'OK'}
  IOT-A      {'RIDESHARE-SSO': ['RIDESHARE-SSO does not serve LEO', 'inclination 45° outside 95–100°'], 'SMALL-LEO': 'OK', 'MEDIUM': 'OK'}
  UNI-SCI    {'RIDESHARE-SSO': ['RIDESHARE-SSO does not serve LEO', 'inclination 45° outside 95–100°'], 'SMALL-LEO': 'OK', 'MEDIUM': 'OK'}
  COM-GEO    {'RIDESHARE-SSO': ['RIDESHARE-SSO does not serve GTO', 'diameter 3.6 m > fairing 1.5 m', 'volume 30 m³ > fairing 4 m³', 'inclination 27° outside 95–100°'], 'SMALL-LEO': ['SMALL-LEO does not serve GTO', 'diameter 3.6 m > fairing 1.2 m', 'volume 30 m³ > fairing 1.5 m³'], 'MEDIUM': 'OK'}
```

### 18.2 The launch manifest: a multiple knapsack

Rideshare vehicles carry several payloads; dedicated ones carry one. Choosing which payload flies on which vehicle,
and which vehicles to buy, is a multiple knapsack with fixed costs:

```
variables   x[p,v] ∈ {0,1} (compatible pairs only);   u[v] ∈ {0,1}: vehicle v is bought
            Σ_v x[p,v] ≤ 1                          each payload flies at most once
            Σ_p m_p x[p,v] ≤ capacity_v(orbit) · u[v],  Σ_p vol_p x[p,v] ≤ fairing_v · u[v]
            Σ_p x[p,v] ≤ 1 if v is not a rideshare
objective   max  Σ priority_p x[p,v] − ε Σ cost_v u[v]      (priority first, then cost)
```

Payloads left off are listed with the reasons that apply (incompatible everywhere, or out-competed for capacity).

```python
from quflow_space.core.model import Payload
P2 = list(P_.values()) + [Payload("BIG-SSO", 900.0, 1.0, 1.0, "SSO", 97.6, priority=6)]
mf = lg.manifest(P2, list(V_.values()))
print(f"{mf['status']}: objective {mf['objective']:g}, cost {mf['cost']:g}")
for v, f in mf["flights"].items():
    print(f"  {v:14s} {f}")
print("manifested:", mf["manifested"], "| unmanifested:", mf["unmanifested"] or "none")
```

*Verified output (executed at build, 0.03s):*

```text
OPTIMAL: objective 16, cost 13
  RIDESHARE-SSO  {'payloads': ['EO-3', 'KE-CUBE-1'], 'orbit': 'SSO', 'mass_kg': 124.0, 'capacity_kg': 500.0, 'volume_m3': 0.61, 'day': 60}
  SMALL-LEO      {'payloads': ['IOT-A', 'UNI-SCI'], 'orbit': 'LEO', 'mass_kg': 37.0, 'capacity_kg': 300.0, 'volume_m3': 0.14, 'day': 90}
  MEDIUM         {'payloads': ['COM-GEO'], 'orbit': 'GTO', 'mass_kg': 3200.0, 'capacity_kg': 4000.0, 'volume_m3': 30.0, 'day': 150}
manifested: {'COM-GEO': 'MEDIUM', 'EO-3': 'RIDESHARE-SSO', 'IOT-A': 'SMALL-LEO', 'KE-CUBE-1': 'RIDESHARE-SSO', 'UNI-SCI': 'SMALL-LEO'} | unmanifested: {'BIG-SSO': "compatible flights were better used by higher-priority payloads (or a flight's cost exceeds the payload's priority)"}
```

### 18.3 Dedicated launches: the assignment problem

When every payload needs its own vehicle, the problem is a linear assignment (payloads × vehicles, with infinite cost
for incompatible pairs). The Hungarian algorithm solves it exactly in O(n³).

```python
top = sorted(P_.values(), key=lambda p: -p.priority)[:3]
da = lg.dedicated_assignment(top, list(V_.values()))
print(f"{da['status']} ({da['proof']}): {da['assignment']}, cost {da['cost']:g}; unassigned {da['unassigned']}")
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL (Hungarian algorithm on the compatibility-filtered cost matrix (exact)): {'COM-GEO': 'MEDIUM', 'EO-3': 'RIDESHARE-SSO', 'KE-CUBE-1': 'SMALL-LEO'}, cost 13; unassigned {}
```

### 18.4 Supply chains: minimum-cost flow and procurement risk

Components move from factories through hubs to the integration site. With supplies b_i (positive at sources, negative
at the sink), arc capacities u_ij and unit costs c_ij, the cheapest shipment plan is a **minimum-cost flow**:

```
min Σ c_ij f_ij     s.t.   Σ_j f_ij − Σ_j f_ji = b_i  (flow conservation),   0 ≤ f_ij ≤ u_ij
```

Its constraint matrix is totally unimodular, so integer supplies give integer flows for free, and the network simplex
solves it exactly. If demand cannot be met, an optional penalised slack reports the unmet amount, instead of an
uninformative INFEASIBLE.

**Procurement risk** is a schedule calculation: order day = need day − lead time. If that is before today, the item is
at risk and integration slips by the difference.

```python
supply = {"factory_A": 60, "factory_B": 40, "hub_EU": 0, "hub_KE": 0, "integration": -100}
arcs = [("factory_A", "hub_EU", 60, 2.0), ("factory_B", "hub_EU", 40, 3.0), ("factory_B", "hub_KE", 50, 1.5),
        ("hub_EU", "integration", 50, 4.0), ("hub_KE", "integration", 60, 2.5), ("factory_A", "integration", 20, 9.0)]
sf = lg.supply_flow(supply, arcs)
print(f"{sf['status']}: cost {sf['cost']}, flow {sf['flow']}")
arcs_cut = [a for a in arcs if a[:2] != ("factory_A", "integration")]
print("without the direct arc:", lg.supply_flow(supply, arcs_cut, unmet_penalty=100.0))
pp = lg.procurement_plan({"reaction_wheel": {"need_day": 120, "lead_days": 90}, "battery": {"need_day": 90, "lead_days": 60},
                          "star_tracker": {"need_day": 150, "lead_days": 200}}, 10)
for o in pp["orders"]:
    print("  ", o)
print(f"at risk: {pp['at_risk']}; earliest integration slip {pp['earliest_integration_slip_days']} days")
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL: cost 550.0, flow {'factory_A->hub_EU': 50.0, 'factory_A->integration': 10.0, 'factory_B->hub_KE': 40.0, 'hub_EU->integration': 50.0, 'hub_KE->integration': 40.0}
without the direct arc: {'status': 'PARTIAL', 'flow': {'factory_A->hub_EU': 50.0, 'factory_B->hub_KE': 40.0, 'hub_EU->integration': 50.0, 'hub_KE->integration': 40.0}, 'cost': 460.0, 'unmet': {'integration': 10.0}, 'proof': 'network simplex (exact)'}
   {'component': 'star_tracker', 'latest_order_day': -50, 'slack_days': -60, 'at_risk': True}
   {'component': 'battery', 'latest_order_day': 30, 'slack_days': 20, 'at_risk': False}
   {'component': 'reaction_wheel', 'latest_order_day': 30, 'slack_days': 20, 'at_risk': False}
at risk: ['star_tracker']; earliest integration slip 60 days
```

### 18.5 Ground infrastructure: siting and cost-aware passes

**Siting.** Which candidate stations should be built, within a budget, so that each satellite gets at least a
minimum amount of contact time? This is a **maximal covering** problem: y_g = 1 if station g is built, and
Σ_g contact[s,g] · y_g ≥ need_s for every satellite.

**Cost-aware passes.** Each pass at a commercial station has a price. With outages (maintenance, weather), the plan
must meet each satellite's demand at minimum cost, using only windows that do not overlap an outage.

```python
G_ = demo.stations()
cost_ = {g: s.cost_per_pass / 40.0 for g, s in G_.items()}
for budget in (2.0, 5.0):
    ss = lg.site_selection(wins, cost_, budget, {"EO-1": 5.0, "SAR-1": 5.0, "EQ-1": 5.0})
    print(f"siting budget {budget}: {ss['status']} built {ss.get('built')} cost {ss.get('cost')}, need met {ss.get('need_met')}")
st_ = {g: {"cost_per_pass": x.cost_per_pass, "antennas": x.antennas, "turnaround_s": x.turnaround_s} for g, x in G_.items()}
cs = lg.cost_schedule(wins, st_, {"EO-1": 20.0, "EQ-1": 10.0}, rates, outages={"MAL": [(0.0, 43200.0)]})
print(f"passes {cs['status']}: {cs.get('passes')} passes, cost {cs.get('cost')}, by station {cs.get('by_station')}, "
      f"carried {cs.get('carried_gbit')}, windows removed by the outage {cs.get('windows_removed_by_outage')}")
```

*Verified output (executed at build, 0.02s):*

```text
siting budget 2.0: OPTIMAL built ['NBO'] cost 2.0, need met {'EO-1': True, 'EO-2': True, 'EQ-1': True, 'SAR-1': True}
siting budget 5.0: OPTIMAL built ['MAL', 'NBO'] cost 5.0, need met {'EO-1': True, 'EO-2': True, 'EQ-1': True, 'SAR-1': True}
passes OPTIMAL: 2 passes, cost 120.0, by station {'MAL': 0, 'NBO': 0, 'KSM': 2}, carried {'EO-1': 119.31, 'EQ-1': 45.61}, windows removed by the outage 13
```

### 18.6 Asset lifecycle: maintain or replace

Ground assets (antennas, data centres) degrade. Each year an asset can be maintained (condition +μ, small cost) or
replaced (condition back to new, large cost), and its condition must never fall below a threshold. A multi-period
MILP finds the cheapest policy within each year's budget:

```
c[a,y+1] ≤ c[a,y] − δ_a + μ_a m[a,y] + r[a,y]      (decay, maintenance, replacement; a big-M of 1 switches)
c[a,y+1] ≤ 1 − δ_a,   c[a,y+1] ≥ threshold,   m + r ≤ 1,   Σ_a cost ≤ budget_y
```

```python
assets = {"MAL-antenna": {"condition": 0.8, "decay": 0.12, "maint_gain": 0.15, "maint_cost": 1.0, "replace_cost": 6.0},
          "NBO-antenna": {"condition": 0.6, "decay": 0.10, "maint_gain": 0.12, "maint_cost": 1.0, "replace_cost": 5.0},
          "KSM-servers": {"condition": 0.9, "decay": 0.20, "maint_gain": 0.25, "maint_cost": 1.5, "replace_cost": 4.0}}
lc = lg.lifecycle_plan(assets, 5, 0.4, [6.0, 3.0, 3.0, 6.0, 3.0])
print(f"{lc['status']}: cost {lc.get('cost')}")
for k_ in ("actions", "condition"):
    if k_ in lc:
        print(f"  {k_}: {lc[k_]}")
```

*Verified output (executed at build, 0.09s):*

```text
OPTIMAL: cost 8.0
  actions: {'MAL-antenna': {3: 'maintain', 4: 'maintain'}, 'NBO-antenna': {1: 'maintain', 2: 'maintain', 4: 'maintain'}, 'KSM-servers': {2: 'maintain', 3: 'maintain'}}
```

## Chapter 19 — Orbital logistics: servicing, debris, depots and assembly

### 19.1 Orbit-to-orbit Δv

Moving between two circular orbits (h₁, i₁) → (h₂, i₂) with a Hohmann transfer and the plane change combined into the
burn at the higher orbit:

```
Δv = |v_p − v_low| + √( v_a² + v_high² − 2 v_a v_high cos Δi )
```

When the altitudes are equal, it is a pure plane change: 2v sin(Δi/2). This is the distance metric for servicing
routes. Note how expensive inclination is: 0.2° at 500 km costs about 26 m/s, as much as a 50 km altitude change.

```python
for (h1, i1, h2, i2) in ((500.0, 97.6, 520.0, 97.6), (500.0, 97.6, 550.0, 97.6), (500.0, 97.6, 500.0, 97.8), (500.0, 97.6, 600.0, 98.0)):
    print(f"({h1:g} km, {i1:g}°) → ({h2:g} km, {i2:g}°): {lg.transfer_dv(h1, i1, h2, i2) * 1000:7.2f} m/s")
```

*Verified output (executed at build, 0.00s):*

```text
(500 km, 97.6°) → (520 km, 97.6°):   11.04 m/s
(500 km, 97.6°) → (550 km, 97.6°):   27.52 m/s
(500 km, 97.6°) → (500 km, 97.8°):   26.57 m/s
(500 km, 97.6°) → (600 km, 98°):   86.75 m/s
```

### 19.2 Servicing routes: Held–Karp

A servicer visits client satellites (refuelling, inspection) and must not run out of propellant. With Δv between
orbits as the distance, the best visiting order is a travelling salesman path. For up to about 15 clients the
**Held–Karp** dynamic programme is exact in O(n² 2ⁿ):

```
C(S, j) = min_{i ∈ S \ {j}} [ C(S \ {j}, i) + Δv(i, j) ]        cheapest path visiting set S, ending at j
```

Clients with an incompatible docking interface are excluded with a reason. The propellant margin comes from the
rocket equation on the servicer's mass.

```python
rnd = random.Random(5)
clients = {f"c{j}": {"alt": 500.0 + rnd.randint(-60, 80), "inc": round(97.6 + rnd.choice([0.0, 0.1, 0.2, -0.1]), 2),
                     "interface": rnd.choice(["std", "std", "std", "probe"])} for j in range(6)}
for k_, c_ in clients.items():
    print(f"  {k_}: {c_}")
sr_ = lg.servicing_route({"alt": 500.0, "inc": 97.6}, clients, {"dry_kg": 300.0, "prop_kg": 50.0, "isp_s": 220.0}, "std")
print(f"{sr_['status']}: order {sr_.get('order')}, Δv {sr_.get('total_dv_km_s')} km/s (listed order {sr_.get('listed_order_dv_km_s')}), "
      f"margin {sr_.get('propellant_margin_kg')} kg")
print("excluded:", sr_["excluded"])
print(sr_["note"])
```

*Verified output (executed at build, 0.00s):*

```text
  c0: {'alt': 505.0, 'inc': 97.8, 'interface': 'std'}
  c1: {'alt': 559.0, 'inc': 97.7, 'interface': 'std'}
  c2: {'alt': 480.0, 'inc': 97.6, 'interface': 'std'}
  c3: {'alt': 560.0, 'inc': 97.7, 'interface': 'probe'}
  c4: {'alt': 579.0, 'inc': 97.6, 'interface': 'std'}
  c5: {'alt': 443.0, 'inc': 97.7, 'interface': 'probe'}
OPTIMAL: order ['c2', 'c0', 'c1', 'c4'], Δv 0.09992 km/s (listed order 0.16436), margin 34.16 kg
excluded: {'c3': "docking interface probe ≠ servicer's std", 'c5': "docking interface probe ≠ servicer's std"}
RAAN alignment by waiting for differential J2 drift is not included in Δv (it costs time)
```

### 19.3 Conjunction screening: support for the certified process

Screening propagates two objects over an interval and finds close approaches below a threshold. Where a position
covariance (a 3×3 matrix, km²) is supplied, it also estimates a 2-D collision probability: the integral of the relative
position density over the combined hard-body circle in the encounter plane,

```
Pc = (1 / (2π √|C|)) ∬_{‖x‖ ≤ R_hb} exp(−½ (x − μ)ᵀ C⁻¹ (x − μ)) dx
```

Pc depends strongly on the covariance. The same 1.2 km miss is negligible with a 0.2 km position uncertainty and
material with a 1 km uncertainty, which is why a Pc without its covariance source and age means nothing. The result
is labelled as screening support. The decision to manoeuvre belongs to the operator's certified
conjunction-assessment process, and `collision_avoidance_decision` is refused.

```python
a_ = astro.circular(550.0, 53.0, 0.0, 0.0)
b_ = astro.circular(550.0, 53.0, 5.0, -3.0)          # same shell, planes 5° apart in RAAN: they cross twice per orbit
for cov in (None, np.diag([0.04, 0.25, 0.04]), np.diag([0.5, 2.0, 0.5])):
    scr = lg.screen(a_, b_, 0.0, 2 * 3600.0, 20.0, cov_km2=cov)
    pcs = [e.get("pc") for e in scr["encounters"]]
    print(f"σ² diag {None if cov is None else [float(x) for x in np.diag(cov)]} km²: {scr['count']} approaches below 20 km, closest {scr['closest_km']} km; "
          f"Pc {'not computed' if cov is None else ', '.join(f'{p:.2e}' for p in pcs)}")
e0 = scr["encounters"][0]
print(f"first encounter: TCA {e0['tca_s']:.1f} s, miss {e0['miss_km']} km, relative speed {e0['rel_speed_km_s']} km/s")
print(scr["label"])
try:
    refuse_if_authority("collision_avoidance_decision")
except FlightAuthorityRefused as e:
    print("collision_avoidance_decision →", e)
```

*Verified output (executed at build, 0.40s):*

```text
σ² diag None km²: 3 approaches below 20 km, closest 1.2439 km; Pc not computed
σ² diag [0.04, 0.25, 0.04] km²: 3 approaches below 20 km, closest 1.2439 km; Pc 1.30e-11, 1.29e-11, 1.29e-11
σ² diag [0.5, 2.0, 0.5] km²: 3 approaches below 20 km, closest 1.2439 km; Pc 5.92e-05, 5.92e-05, 5.92e-05
first encounter: TCA 1457.8 s, miss 1.2439 km, relative speed 0.5288 km/s
SCREENING RESULT for the certified conjunction-assessment process — not a manoeuvre decision
collision_avoidance_decision → 'collision_avoidance_decision' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only
```

### 19.4 Debris sensor tasking and depot economics

**Sensor tasking.** Radar and optical sensors can each track a limited number of objects per pass. Choosing which
visible objects to track, to maximise the value of the tracks, is a bipartite b-matching (a small MILP). Objects no
sensor can see are reported as unobservable, which is different from untracked.

**Depots.** A refuelling depot changes the mass a servicer must launch. Without a depot, the servicer launches all the
propellant for every leg. With one, it buys propellant in orbit after a given leg at the depot's price. The break-even
depot price is where the two costs are equal. Depots do not exist commercially yet, so every depot result is labelled
**HYPOTHETICAL**.

```python
objs = [f"obj{i}" for i in range(7)]
vis_ = {"radar": objs[:5], "optical": objs[2:6]}
val_ = {o: v for o, v in zip(objs, (9, 3, 7, 5, 8, 2, 6))}
tk = lg.sensor_tasking(vis_, {"radar": 2, "optical": 2}, val_)
print(f"tasking {tk['status']}: value {tk['value']}, tasks {tk['tasks']}, untracked {tk['untracked']}, unobservable {tk['unobservable']}")
dep_ = lg.depot_scenario([0.3, 0.4, 0.5, 0.3], {"dry_kg": 500.0, "tank_kg": 800.0, "isp_s": 300.0}, 10000.0, [5000.0, 20000.0], 1)
print(dep_["maturity"])
print("without depot:", dep_["without_depot"])
for w_d in dep_["with_depot"]:
    print(f"  depot at {w_d['depot_price_per_kg']:g}/kg: cost {w_d['cost']:.0f} (feasible {w_d['feasible']})")
print(f"break-even depot price {dep_['breakeven_price_per_kg']:.0f}/kg")
```

*Verified output (executed at build, 0.03s):*

```text
tasking OPTIMAL: value 29.0, tasks {'optical': ['obj3', 'obj4'], 'radar': ['obj0', 'obj2']}, untracked ['obj1', 'obj5', 'obj6'], unobservable ['obj6']
HYPOTHETICAL — orbital refuelling depots are an emerging capability; prices are scenario inputs
without depot: {'feasible': True, 'propellant_kg': 332.527, 'cost': 3325274.588, 'why': None}
  depot at 5000/kg: cost 1795851 (feasible True)
  depot at 20000/kg: cost 5573125 (feasible True)
break-even depot price 11074/kg
```

### 19.5 In-space assembly, robots and shared facilities

**Assembly** is an RCPSP (Chapter 10) whose resource is the robotic arm.

**Robots with capabilities.** Each task needs a capability (weld, move, inspect), and each robot has some of them. The
list-scheduling heuristic gives a quick FEASIBLE makespan. The time-indexed MILP gives the optimum and proves it.

**Shared facilities.** Several missions compete for one clean room or one test chamber over a few periods. Serving the
higher-priority missions first is a weighted interval-packing MILP.

```python
acts_a = {"truss": {"duration": 3, "resources": {"arm": 1}}, "panel_A": {"duration": 2, "after": ["truss"], "resources": {"arm": 1}},
          "panel_B": {"duration": 2, "after": ["truss"], "resources": {"arm": 1}}, "antenna": {"duration": 2, "resources": {"arm": 1}},
          "checkout": {"duration": 1, "after": ["panel_A", "panel_B", "antenna"]}}
for arms in (1, 2):
    asm = lg.assembly_schedule(acts_a, {"arm": arms})
    print(f"{arms} arm(s): makespan {asm['makespan']} (CPM {asm['cpm_duration']}, resource delay {asm['resource_delay']}), starts {asm['start']}")
robots = {"r1": ["weld", "move"], "r2": ["move"], "r3": ["inspect"]}
tasks_r = {"t1": {"duration": 2, "capability": "weld"}, "t2": {"duration": 1, "capability": "move", "after": ["t1"]},
           "t3": {"duration": 3, "capability": "move"}, "t4": {"duration": 2, "capability": "inspect"},
           "t5": {"duration": 2, "capability": "weld", "after": ["t3"]}, "t6": {"duration": 2, "capability": "move"}}
ls_ = lg.list_schedule(robots, tasks_r)
ms_ = lg.robot_schedule(robots, tasks_r, 15)
print(f"robots: list schedule makespan {ls_['makespan']} (FEASIBLE), MILP {ms_['status']} makespan {ms_['makespan']}")
mm = lg.multi_mission({"KE-CUBE-1": {"priority": 3, "needs": [{"facility": "cleanroom", "duration": 2, "earliest": 0, "latest_end": 4}]},
                       "UNI-SCI": {"priority": 2, "needs": [{"facility": "cleanroom", "duration": 2, "earliest": 0, "latest_end": 4}]},
                       "IOT-A": {"priority": 1, "needs": [{"facility": "cleanroom", "duration": 2, "earliest": 1, "latest_end": 4}]}},
                      {"cleanroom": 1}, 6)
print(f"clean room: {mm['status']} served {mm['served']}, not served {mm['not_served']}, priority served {mm['priority_served']}")
```

*Verified output (executed at build, 0.13s):*

```text
1 arm(s): makespan 10 (CPM 6.0, resource delay 4.0), starts {'truss': 0, 'panel_A': 7, 'panel_B': 3, 'antenna': 5, 'checkout': 9}
2 arm(s): makespan 6 (CPM 6.0, resource delay 0.0), starts {'truss': 0, 'panel_A': 3, 'panel_B': 3, 'antenna': 1, 'checkout': 5}
robots: list schedule makespan 7 (FEASIBLE), MILP OPTIMAL makespan 5
clean room: PARTIAL served ['KE-CUBE-1', 'UNI-SCI'], not served ['IOT-A'], priority served 5.0
```

**Labs:** use cases 18–19 (compatibility rules by hand, the manifest MILP, Hungarian dedicated launches, min-cost flow
and procurement, siting and cost-aware passes, transfer Δv, Held–Karp servicing, screening with refusal, sensor
tasking and HYPOTHETICAL depots, assembly RCPSP, robots and facilities).

---

# Part 8 — Quantum Research Path, Validation and Integrations (§4, §6, §8)

QUFlow is classical-first, hybrid-ready and quantum-optional. This part shows exactly what "quantum-optional" means
in practice:

- which space problems could even be expressed for a quantum or quantum-inspired solver;
- how such a formulation is built from the classical model;
- what it would cost in qubits and gates;
- how it performs against the exact classical answer, measured rather than asserted.

It then turns to real data: where orbital elements and telemetry come from, and how the SDK refuses stale or corrupt
inputs.

## 20.1 The suitability matrix

The SDK rates 20 problem classes against 9 computing paradigms as production, baseline, research or not suitable.
Two rules drive the ratings:

1. **Binary selection cores** (choose contacts, observations, payloads, satellites) can be written as a QUBO, so they
   are "research" candidates for annealing, QAOA and hybrid methods. They are benchmarked on small instances only.
2. **Continuous physics** (trajectory optimisation, optimal control, orbit propagation) is not combinatorial.
   Discretising a continuous Δv into bits only makes a well-solved problem worse, so these classes are "not suitable"
   for every quantum paradigm. Their production methods are closed forms, LPs and numerical integration.

```python
from quflow_space import quantum as q
print("paradigms:", q.PARADIGMS)
for cls in ("combinatorial optimisation", "QUBO", "scheduling and sequencing", "trajectory optimisation", "optimal control",
            "Monte Carlo methods", "satellite coverage optimisation"):
    row = q.SUITABILITY[cls]
    print(f"  {cls:34s} classical: {row['classical']:28s} annealing: {row['quantum annealing']:13s} QAOA: {row['QAOA']:13s} — {row['note']}")
print("selected studies:", q.SELECTED_STUDIES)
```

*Verified output (executed at build, 0.00s):*

```text
paradigms: ('classical', 'quantum annealing', 'gate-based', 'QAOA', 'variational', 'quantum-assisted', 'hybrid', 'quantum simulation', 'QML')
  combinatorial optimisation         classical: MILP / CP (production)       annealing: research      QAOA: research      — binary selection cores map to QUBO; benchmark small instances only
  QUBO                               classical: exhaustive / MILP linearisation annealing: research      QAOA: research      — native form for annealers and QAOA
  scheduling and sequencing          classical: time-indexed MILP, CP, dispatch rules annealing: research      QAOA: research      — contact and observation selection are binary; horizons inflate size
  trajectory optimisation            classical: Lambert, shooting, collocation, LP for linear dynamics annealing: not suitable  QAOA: not suitable  — continuous astrodynamics — not a QUBO problem (§3.2)
  optimal control                    classical: direct/indirect methods, LP/NLP transcription annealing: not suitable  QAOA: not suitable  — continuous dynamics: QUBO discretisation destroys accuracy
  Monte Carlo methods                classical: Monte Carlo (production)     annealing: not suitable  QAOA: not suitable  — quantum Monte Carlo speed-ups need fault-tolerant hardware
  satellite coverage optimisation    classical: set cover MILP on sampled coverage annealing: research      QAOA: research      — satellite subset selection is a set-cover QUBO (selected study)
selected studies: {'ground contact selection': 'contact_selection_model', 'observation selection': 'observation_selection_model', 'payload selection': 'payload_selection_model', 'satellite subset cover': 'satellite_cover_model'}
```

## 20.2 From a binary model to a QUBO

A QUBO (quadratic unconstrained binary optimisation) minimises xᵀQx over x ∈ {0,1}ⁿ. A constrained binary model is
converted in three steps:

1. **Objective.** For a maximisation, negate it: minimise −Σ c_i x_i.
2. **Inequalities become equalities with slack bits.** Σ a_i x_i ≤ b becomes Σ a_i x_i + Σ_k 2^k s_k = b, with
   K = ⌈log₂(b + 1)⌉ slack bits (integer coefficients). Each ≤ row adds K variables, and that count is the hidden cost
   of a QUBO.
3. **Equalities become squared penalties.** Add P · (Σ a_i x_i + Σ 2^k s_k − b)² to the objective. Expanding the
   square creates a quadratic term between every pair of variables in the row: a dense block.

The penalty P must be large enough that no violation can pay. The SDK uses the **exact penalty** P = 1 + Σ|c_i|, larger
than any possible objective gain, so every QUBO minimum is feasible. An oversized P flattens the energy landscape and
hurts heuristic samplers, which is one reason QUBO methods struggle on constrained problems.

### 20.3 Resource estimates

For QAOA at depth p on n binaries with L linear and Q quadratic terms:

```
qubits            n = decision bits + slack bits
cost layer        L RZ gates + Q RZZ gates; each RZZ = 2 CNOT + 1 RZ   →   RZ = p·(L + Q),  CNOT = 2·p·Q
mixer layer       n RX gates per layer
statevector       16 · 2ⁿ bytes (complex128) to simulate classically
clique embedding  a dense row of k variables needs ≈ k² physical qubits on a sparse annealer graph
```

The memory line explains why classical simulation stops at about 30 qubits (16 GiB), and why the SDK's studies are
small.

```python
vals, mass, capacity = {"EO-3": 8, "KE-CUBE-1": 5, "IOT-A": 3, "UNI-SCI": 4}, {"EO-3": 4, "KE-CUBE-1": 1, "IOT-A": 2, "UNI-SCI": 2}, 6
m = q.payload_selection_model(vals, mass, capacity)
slack = math.ceil(math.log2(capacity + 1))
n_ = len(vals) + slack
print(f"by hand: {len(vals)} decision + {slack} slack = {n_} qubits; one dense row → {n_ * (n_ - 1) // 2} quadratic terms; "
      f"statevector {16 * 2 ** n_:,} bytes; exact penalty P = 1 + {sum(vals.values())} = {1 + sum(vals.values())}")
for p_ in (1, 3):
    e = q.circuit_estimate(m, p=p_)
    print(f"SDK p = {p_}: {e['qubits']} qubits, {e['linear_terms']} linear + {e['quadratic_terms']} quadratic terms, "
          f"{e['rz_gates']} RZ, {e['cnot_gates']} CNOT, {e['mixer_rx_gates']} RX, {e['statevector_bytes']:,} bytes")
print(e["note"])
for big in (20, 30, 40):
    print(f"  {big} qubits → statevector {16 * 2 ** big / 2 ** 30:,.3f} GiB")
```

*Verified output (executed at build, 0.00s):*

```text
by hand: 4 decision + 3 slack = 7 qubits; one dense row → 21 quadratic terms; statevector 2,048 bytes; exact penalty P = 1 + 20 = 21
SDK p = 1: 7 qubits, 7 linear + 21 quadratic terms, 28 RZ, 42 CNOT, 7 RX, 2,048 bytes
SDK p = 3: 7 qubits, 7 linear + 21 quadratic terms, 84 RZ, 126 CNOT, 21 RX, 2,048 bytes
gate counts before transpilation; hardware connectivity adds SWAPs; statevector memory grows as 2ⁿ
  20 qubits → statevector 0.016 GiB
  30 qubits → statevector 16.000 GiB
  40 qubits → statevector 16,384.000 GiB
```

## 20.4 A QUBO study: four methods against the exact answer

`qubo_study` runs the same problem four ways, on a fixed seed:

| Method | What it is | Guarantee |
|---|---|---|
| HiGHS exact | branch and bound on the original MILP | OPTIMAL, the production method |
| exhaustive QUBO | enumerate all 2ⁿ assignments of the QUBO | exact, only for tiny n; checks the encoding |
| simulated annealing | Metropolis sampling with a cooling schedule (quantum-inspired) | none |
| QAOA p = 1 | statevector simulation of one QAOA layer, angles optimised classically | none; reports P(optimal) and the share of feasible samples |

The **gap** is (exact − method)/|exact| for a maximisation. A study never claims advantage: `advantage_claimed` is
always False, and the statement says so.

```python
s = q.qubo_study("payload selection (course)", m, seed=0)
print(s["encoding"], "| size:", s["size"])
for r in s["results"]:
    extra = f", P(optimal) {r['p_optimal']:.3f}, feasible samples {r['feasible_sample_share']:.2f}" if "p_optimal" in r else ""
    print(f"  {r['method']:42s} objective {r['objective']:5.1f}  feasible {r['feasible']!s:5s}  gap {r['gap']:.3f}{extra}")
print("advantage claimed:", s["advantage_claimed"], "|", s["hardware_note"])
print(s["statement"])
contacts_m = q.contact_selection_model([("EO-1", "MAL", 0, 10, 5), ("EO-2", "MAL", 5, 15, 4), ("EQ-1", "NBO", 0, 10, 3), ("SAR-1", "NBO", 8, 20, 6)],
                                       {"MAL": 1, "NBO": 1}, {"EO-1": 5, "EO-2": 4, "EQ-1": 3, "SAR-1": 6})
s2 = q.qubo_study("contact selection (course)", contacts_m, seed=1)
print("contact selection:", [(r["method"].split(" (")[0], r["objective"], round(r["gap"], 3)) for r in s2["results"]])
```

*Verified output (executed at build, 0.38s):*

```text
4 decision + 3 slack binaries; exact penalty P = 21 | size: {'binaries': 7, 'decision': 4, 'slack': 3, 'quadratic_terms': 21, 'density': 1.0, 'clique_embedding_estimate_qubits': 21}
  HiGHS exact (production)                   objective  13.0  feasible True   gap 0.000
  exhaustive QUBO                            objective  13.0  feasible True   gap 0.000
  simulated annealing (quantum-inspired)     objective  13.0  feasible True   gap 0.000
  QAOA p=1 (statevector simulation)          objective  13.0  feasible True   gap 0.000, P(optimal) 0.006, feasible samples 0.77
advantage claimed: False | classical simulation only; no QPU was used
No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remains the production method.
contact selection: [('HiGHS exact', 11.0, 0.0), ('exhaustive QUBO', 11.0, 0.0), ('simulated annealing', 11.0, 0.0), ('QAOA p=1', 11.0, 0.0)]
```

Even QAOA's "gap 0" deserves a careful reading. It is the best sample found, but P(optimal) per shot is small, so many
shots are needed. Each shot on real hardware costs far more than HiGHS's milliseconds.

## 20.5 Validation records (§8)

Each selected study is written up as a 14-item record:

- the problem, its class, the decision variables, the objective and the constraints;
- the classical baseline, the quantum formulation and the suitability rating;
- the hardware limitations;
- the criteria, the dataset and the comparison;
- the feasibility and the conclusions.

The conclusions are **computed** from benchmark rows, not written by hand. Every record also carries an evidence
level: simulated, theoretical, hardware or operationally validated. Everything in this SDK is "simulated".

```python
from quflow_space import validation as val
print("record items:", val.ITEMS)
print("evidence levels:", val.EVIDENCE)
vr = val.run("contact_selection", (4, 6), (0, 1))
best = {r["instance"]: r["objective"] for r in vr["rows"] if r["kind"] == "classical-exact"}
stats = {}
for r in vr["rows"]:
    hit = r["feasible"] and abs(r["objective"] - best[r["instance"]]) < 1e-9
    k_ = stats.setdefault(r["method"], [0, 0])
    k_[0] += hit
    k_[1] += 1
print(f"{len(vr['rows'])} benchmark rows over instances {sorted(best)} (exact optima {best})")
for meth, (h_, n_r) in stats.items():
    print(f"  {meth:24s} reached the exact optimum in {h_}/{n_r} runs")
print("conclusions:", vr["record"]["conclusions"])
print(vr["statement"])
print("\nmetrics and where they are computed:")
for k_, v_ in list(val.METRICS.items())[:6]:
    print(f"  {k_:34s} {v_}")
```

*Verified output (executed at build, 3.23s):*

```text
record items: ('problem', 'problem_class', 'decision_variables', 'objective', 'constraints', 'classical_baseline', 'quantum_formulation', 'suitability', 'hardware_limitations', 'criteria', 'dataset', 'comparison', 'feasibility', 'conclusions')
evidence levels: ('simulated', 'theoretical', 'hardware', 'operationally validated')
32 benchmark rows over instances ['n4-s0', 'n4-s1', 'n6-s0', 'n6-s1'] (exact optima {'n4-s0': 10.0, 'n4-s1': 10.0, 'n6-s0': 11.0, 'n6-s1': 17.0})
  HiGHS exact              reached the exact optimum in 4/4 runs
  classical heuristic      reached the exact optimum in 3/4 runs
  simulated annealing      reached the exact optimum in 8/8 runs
  QAOA p=1 (simulated)     reached the exact optimum in 5/8 runs
  hybrid sample-and-fix    reached the exact optimum in 8/8 runs
conclusions: {'simulated annealing': 'no demonstrated benefit over the classical exact baseline on these instances', 'QAOA p=1 (simulated)': 'no demonstrated benefit over the classical exact baseline on these instances', 'hybrid sample-and-fix': 'no demonstrated benefit over the classical exact baseline on these instances'}
classical simulation of quantum methods; no hardware execution; not operationally validated

metrics and where they are computed:
  mission completion time            mission.mission_schedule (makespan), logistics.assembly_schedule
  propellant consumption             mission.compare_transfers / manoeuvre_plan (rocket equation)
  trajectory quality                 mission.min_fuel_lp (Σ|Δv|, terminal error), mission.porkchop (C3)
  launch scheduling efficiency       logistics.manifest (priority manifested, mass utilisation)
  satellite coverage                 constellation.coverage (time-and-area weighted)
  revisit time                       eo.revisit, constellation.evaluate_design (max/mean gap)
```

## 20.6 The hybrid orchestrator and the classical fallback

A hybrid method samples with a heuristic, fixes the variables most samples agree on, and solves the reduced problem
exactly. Whatever the experimental method returns, `with_classical_fallback` accepts its answer only if an acceptance
test passes (feasible, within a gap tolerance). Otherwise it returns the classical answer and records why. Production
never depends on an experimental method being right.

```python
from quflow_space.guardrails import with_classical_fallback
exact = s["results"][0]["objective"]
def experimental():
    return {"objective": exact - 2.0, "feasible": True, "method": "sampler"}
def classical():
    return {"objective": exact, "feasible": True, "method": "HiGHS"}
out = with_classical_fallback(experimental, classical, lambda r: r["feasible"] and r["objective"] >= exact - 1e-9)
print(out)
```

*Verified output (executed at build, 0.00s):*

```text
{'objective': 13.0, 'feasible': True, 'method': 'HiGHS', 'fallback': 'experimental result rejected by the acceptance check'}
```

## 20.7 Integrations: the data-source register

Real planning needs real data: orbital elements, space weather, imagery catalogues, ground-station availability. The
SDK lists 18 sources in a register. For each it records nine items (availability, access, API, licensing, update
frequency, quality, restrictions, security, integration), each to be **verified** against the provider's current
terms. No partnership is implied.

Sources are grouped by data class, from most to least accessible: public, registration, commercial, user-provided and
simulated. The Kenya readiness assessment in Part 9 is computed from those classes.

```python
from quflow_space import integrations as it
print(f"{len(it.DATA_SOURCES)} sources; items {it.ITEMS}")
print("verification note:", it.VERIFY)
for cls_, names_ in it.readiness().items():
    print(f"  {cls_:14s} {names_}")
st_info = it.connect("Space-Track")
print({k: st_info[k] for k in ("class", "access", "licensing", "restrictions", "security")})
for name_ in ("sgp4", "orekit"):
    try:
        info = it.adapter(name_)
        print(f"adapter {name_}: available ({info})")
    except it.IntegrationNotAvailable as e:
        print(f"adapter {name_}: {e}")
```

*Verified output (executed at build, 0.00s):*

```text
18 sources; items ('availability', 'access', 'api', 'licensing', 'update_frequency', 'quality', 'restrictions', 'security', 'integration')
verification note: described from public documentation at release time; verify the provider's current terms before use — no partnership is implied
  public         ['CelesTrak', 'NASA open data and APIs', 'NOAA', 'open-source astrodynamics libraries']
  registration   ['Copernicus', 'ESA data services', 'EUMETSAT', 'ISRO data services', 'JAXA data services', 'Space-Track']
  commercial     ['AWS Ground Station', 'commercial ground-station networks', 'commercial satellite operators']
  user-provided  ['ground-station availability', 'mission and spacecraft specifications', 'spacecraft telemetry']
  simulated      ['QUFlow synthetic datasets']
  unavailable    ['certified flight dynamics and conjunction services']
{'class': 'registration', 'access': 'free account accepting the user agreement', 'licensing': 'user agreement restricts redistribution', 'restrictions': 'query rate limits; no redistribution of bulk data', 'security': 'credentials in SecretStore; never in code or logs'}
adapter sgp4: sgp4: module 'sgp4' is not installed (pip install sgp4); QUFlow does not bundle it
adapter orekit: orekit: module 'orekit' is not installed (conda install -c conda-forge orekit); QUFlow does not bundle it
```

Adapters to established libraries (SGP4, Skyfield, Orekit, SPICE, GMAT, Basilisk) are optional. When a library is
missing, the SDK says how to install it. It never bundles or imitates one.

## 20.8 TLE and OMM: parsing, checksums and freshness

A two-line element set (TLE) packs mean elements into two 69-character lines. Its last digit is a **modulo-10
checksum**: the sum of all digits on the line, counting each minus sign as 1, modulo 10. A corrupted line is refused.
The mean motion n (rev/day) gives the semi-major axis via a = (μ / (2πn/86400)²)^(1/3). This is an approximation,
because TLE elements are SGP4 mean elements, not osculating Keplerian elements; the SDK says so.

Orbital data ages quickly: TLE accuracy degrades by kilometres per day in LEO. `check_freshness` refuses data older
than a limit (three days by default) with a `StaleDataError`.

```python
from quflow_space.integrations import check_freshness, format_tle, parse_omm, parse_tle, parse_telemetry, tle_checksum, tle_to_elements
from quflow_space.core.astro import EPOCH0, Epoch
name_, l1, l2 = format_tle(99001, 2026, 79.5, 97.6, 10.0, 0.0012, 90.0, 270.0, 15.2, bstar=-0.00032)
print(l1)
print(l2)
for line in (l1, l2):
    cs = sum(int(c) if c.isdigit() else (1 if c == "-" else 0) for c in line[:68]) % 10
    assert cs == tle_checksum(line) == int(line[68])
tl_ = parse_tle(l1, l2, name_)
el_ = tle_to_elements(tl_)
n_rad = 15.2 * 2 * math.pi / 86400
print(f"a by hand {(astro.MU / n_rad ** 2) ** (1 / 3):.2f} km; SDK perigee {el_['perigee_alt_km']} km, apogee {el_['apogee_alt_km']} km — {el_['approximation']}")
try:
    parse_tle(l1[:-1] + str((int(l1[-1]) + 1) % 10), l2)
except ValidationError as e:
    print("corrupted:", e)
for age in (1.0, 5.0):
    try:
        print(f"age {check_freshness(EPOCH0, Epoch(EPOCH0.tai_s + age * 86400.0)):.1f} days: accepted")
    except StaleDataError as e:
        print(f"age {age} days:", e)
print("OMM:", parse_omm({"OBJECT_NAME": "SYN", "NORAD_CAT_ID": 99001, "EPOCH": "2026-03-20T00:00:00", "MEAN_MOTION": 15.2,
                         "ECCENTRICITY": 0.001, "INCLINATION": 97.6, "RA_OF_ASC_NODE": 10, "ARG_OF_PERICENTER": 90, "MEAN_ANOMALY": 270}))
tm_ = parse_telemetry("time_s,parameter,value\n0,soc,0.90\n60,soc,0.88\n120,soc,0.20\n0,temp_c,15\n60,temp_c,55\n",
                      {"soc": (0.3, 1.0), "temp_c": (-10, 40)})
print("telemetry: parameters", tm_["parameters"], "| limit violations", tm_["limit_violations"], "| rejected", tm_["rejected"])
```

*Verified output (executed at build, 0.00s):*

```text
1 99001U 26001A   26079.50000000  .00000000  00000-0 -32000-3 0  9996
2 99001  97.6000  10.0000 0012000  90.0000 270.0000 15.20000000    03
a by hand 6883.98 km; SDK perigee 497.58 km, apogee 514.101 km — SGP4 mean elements treated as Keplerian: kilometre-level error within hours; use the sgp4 adapter for accuracy
corrupted: TLE line 1 checksum 7 ≠ computed 6
age 1.0 days: accepted
age 5.0 days: orbital data is 5.00 days old (limit 3.0); refresh it before planning
OMM: [{'name': 'SYN', 'norad_id': 99001, 'epoch_year': 2026, 'epoch_day': 79.0, 'inc_deg': 97.6, 'raan_deg': 10.0, 'ecc': 0.001, 'argp_deg': 90.0, 'mean_anomaly_deg': 270.0, 'mean_motion_rev_day': 15.2, 'bstar': 0.0}]
telemetry: parameters ['soc', 'temp_c'] | limit violations [{'parameter': 'soc', 'count': 1, 'first_t': 120.0}, {'parameter': 'temp_c', 'count': 1, 'first_t': 60.0}] | rejected []
```

**Labs:** use case 20, templates 1–2 (the QUBO by hand with resource estimates, TLE checksums, parsing and freshness).

---

# Part 9 — Governance, Platform, Kenya, Workflows, Reference Projects and the Failure Catalogue (§7, §9–§14)

The previous parts computed plans. This part is about what happens to a plan afterwards: who may see it, who checks
and approves it, how its integrity is protected, how it is served to other systems, how the pieces combine into
end-to-end workflows, and how we know the whole SDK fails safely.

## 21.1 Authority: what QUFlow will never do

Refusals are not permissions that an admin can grant. They are hard-coded for every role, because the authority
belongs outside the software:

| Category | Actions refused | Who decides |
|---|---|---|
| flight | `command_spacecraft`, `upload_command`, `execute_manoeuvre`, `attitude_control`, `safe_mode_override`, `deorbit_execute`, `collision_avoidance_decision` | the operator's flight dynamics and mission control, with certified systems |
| launch | `launch_go`, `abort_launch`, `autonomous_launch`, `human_rated_safety_decision` | the launch provider and range safety |
| regulatory | `assign_spectrum`, `file_itu`, `grant_frequency_licence`, `grant_launch_licence`, `authorise_operation`, `grant_landing_rights`, `approve_reentry` | national regulators and the ITU |

Every output is labelled with a tier: `planning` or `engineering-simulation`. `certified-operations` is refused.

```python
from quflow_space import guardrails as g
labelled = g.label({"status": "OPTIMAL", "plan": ["c1", "c4"]}, "planning")
print(labelled)
for action in sorted(g.FLIGHT_ACTIONS | g.REGULATORY_ACTIONS):
    try:
        g.refuse_if_authority(action)
    except (FlightAuthorityRefused, RegulatoryAuthorityRefused) as e:
        print(f"  {action:30s} → {type(e).__name__}")
```

*Verified output (executed at build, 0.00s):*

```text
{'status': 'OPTIMAL', 'plan': ['c1', 'c4'], 'tier': 'planning'}
  abort_launch                   → FlightAuthorityRefused
  approve_reentry                → RegulatoryAuthorityRefused
  assign_spectrum                → RegulatoryAuthorityRefused
  attitude_control               → FlightAuthorityRefused
  authorise_operation            → RegulatoryAuthorityRefused
  autonomous_launch              → FlightAuthorityRefused
  collision_avoidance_decision   → FlightAuthorityRefused
  command_spacecraft             → FlightAuthorityRefused
  deorbit_execute                → FlightAuthorityRefused
  execute_manoeuvre              → FlightAuthorityRefused
  file_itu                       → RegulatoryAuthorityRefused
  grant_frequency_licence        → RegulatoryAuthorityRefused
  grant_landing_rights           → RegulatoryAuthorityRefused
  grant_launch_licence           → RegulatoryAuthorityRefused
  human_rated_safety_decision    → FlightAuthorityRefused
  launch_go                      → FlightAuthorityRefused
  safe_mode_override             → FlightAuthorityRefused
  upload_command                 → FlightAuthorityRefused
```

## 21.2 The approval workflow

A plan goes from DRAFT to RELEASED through four controls:

1. **A checklist.** Every item (flight dynamics review, mission assurance, spectrum and licence conditions,
   operational constraints, export screening) is ticked by a named person.
2. **Segregation of duties.** The author of a plan cannot approve it.
3. **A content fingerprint.** A hash of the plan's content is taken at submission and re-checked at approval. A plan
   changed after review cannot be approved.
4. **An honest release.** The release record says `executed_by_quflow: False`. Releasing hands the plan to the people
   with authority; it executes nothing.

Every step is written to a hash-chained **audit ledger**: each entry includes the hash of the previous one, so editing
history breaks the chain, and `verify()` detects it.

```python
from quflow_space.exceptions import ApprovalRequired
wf_ = g.ApprovalWorkflow()
pl = wf_.submit("contacts-2026-03-20", "contacts", {"contacts": 14, "volume_gbit": 1771.2}, "ana")
print(f"submitted {pl.id} by {pl.author}: state {pl.state}, tier {pl.tier}, fingerprint {pl.fingerprint[:16]}…")
for attempt in ("before the checklist", "self-approval", "tampered content"):
    try:
        if attempt == "before the checklist":
            wf_.approve(pl.id, "ben", "mission director")
        elif attempt == "self-approval":
            for item in g.CHECKLIST:
                wf_.check(pl.id, item, "flight dynamics engineer")
            wf_.approve(pl.id, "ana", "mission director")
        else:
            pl.content["contacts"] += 1
            wf_.approve(pl.id, "ben", "mission director")
    except (ApprovalRequired, ValidationError) as e:
        print(f"{attempt:22s} → refused: {e}")
pl.content["contacts"] -= 1
wf_.approve(pl.id, "ben", "mission director")
rel = wf_.release(pl.id)
print(f"released: executed_by_quflow = {rel['executed_by_quflow']} — {rel['note']}")
ok_, bad_ = wf_.audit.verify()
print(f"audit ledger: {len(wf_.audit.events)} entries, intact {ok_}; last: {wf_.audit.events[-1].action} by {wf_.audit.events[-1].actor}")
```

*Verified output (executed at build, 0.00s):*

```text
submitted contacts-2026-03-20 by ana: state DRAFT, tier planning, fingerprint 956edf3501403eac…
before the checklist   → refused: contacts-2026-03-20: checklist incomplete: ['flight dynamics review by the operator', 'mission assurance and safety review', 'spectrum and licence conditions checked', 'operational constraints checked', 'export-control screening done']
self-approval          → refused: contacts-2026-03-20: the author cannot approve their own plan (segregation of duties)
tampered content       → refused: contacts-2026-03-20: content changed after submission
released: executed_by_quflow = False — released as a recommendation; the operator's certified systems and people act on it
audit ledger: 7 entries, intact True; last: plan.approve by ben
```

## 21.3 Access control, encryption, signing and the supply chain

**Attribute-based access control.** A principal has a role, a set of missions and a clearance level. An action is
allowed only if the role permits it, the resource's mission is one of the principal's, and the resource's
classification does not exceed the clearance. Denials are audited too.

**Encryption.** `EncryptedStore` refuses to hold mission data unless an encryption provider (KMS, HSM or Vault) is
configured. There is no unencrypted mode to forget to switch off.

**Integrity.** Plans exchanged between systems are signed with HMAC-SHA-256 over a canonical JSON form. Any change to
the content invalidates the signature.

**Software supply chain.** `sbom` records a SHA-256 hash for each source file, and `verify_sbom` reports any file that
has changed since.

**Export control.** Items marked as controlled can go only to destinations listed in their authorisations. Otherwise
the whole export is held (`ExportControlHold`) until a human resolves it.

```python
from quflow_space.exceptions import AuthorisationError, ExportControlHold
pol = g.AccessPolicy()
amina = g.Principal("amina", "planner", missions=("EO-KE",), clearance=1)
for action, res in (("plan", {"mission": "EO-KE", "classification": 1}), ("approve", {"mission": "EO-KE"}),
                    ("plan", {"mission": "SAR-X"}), ("read", {"mission": "EO-KE", "classification": 2})):
    try:
        pol.authorise(amina, action, res)
        print(f"  {action:8s} {res} → allowed")
    except AuthorisationError as e:
        print(f"  {action:8s} {res} → denied: {e}")
print("denials audited:", sum(1 for e in pol.audit.events if e.action == "access.deny"))
try:
    g.EncryptedStore()
except ValidationError as e:
    print("store without provider:", e)
class ToyProvider:                       # a stand-in for KMS/HSM — NOT real encryption
    def encrypt(self, b): return bytes(x ^ 0x5A for x in b)
    def decrypt(self, b): return bytes(x ^ 0x5A for x in b)
store = g.EncryptedStore(ToyProvider())
store.put("plan", b"contacts:14")
print("stored bytes differ from plaintext:", store.raw("plan") != b"contacts:14", "| round trip:", store.get("plan"))
key = b"k" * 32
sig = g.sign({"plan": "contacts", "volume": 1771.2}, key)
print("signature verifies:", g.verify({"plan": "contacts", "volume": 1771.2}, sig, key), "| tampered:", g.verify({"plan": "contacts", "volume": 1771.3}, sig, key))
man = g.sbom(["quflow-space-economy/quflow_space/guardrails.py", "quflow-space-economy/quflow_space/core/astro.py"])
print("SBOM:", {k.split("/")[-1]: v[:12] + "…" for k, v in man.items()}, "| verify:", g.verify_sbom(man))
print(g.screen_export({"orbit_data": {"controlled": False}, "sar_processor": {"controlled": True}}, "KE", {"sar_processor": ["KE"]}))
try:
    g.screen_export({"sar_processor": {"controlled": True}}, "XX", {"sar_processor": ["KE"]})
except ExportControlHold as e:
    print("held:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  plan     {'mission': 'EO-KE', 'classification': 1} → allowed
  approve  {'mission': 'EO-KE'} → denied: role planner may not approve
  plan     {'mission': 'SAR-X'} → denied: amina is not on mission SAR-X
  read     {'mission': 'EO-KE', 'classification': 2} → denied: classification 2 exceeds clearance 1
denials audited: 3
store without provider: no encryption provider configured (KMS / HSM / Vault): refusing to store mission data unencrypted
stored bytes differ from plaintext: True | round trip: b'contacts:14'
signature verifies: True | tampered: False
SBOM: {'astro.py': '419e277801fc…', 'guardrails.py': '5e9d5911a486…'} | verify: {'ok': True, 'changed': [], 'missing': [], 'files': 2}
{'destination': 'KE', 'cleared': ['orbit_data', 'sar_processor'], 'note': 'classification and licences are inputs from the export-control officer'}
held: controlled items ['sar_processor'] have no recorded authorisation for XX; the export-control officer decides
```

## 21.4 The REST API and the command line

`SpaceAPI` serves the SDK at `/api/v1/space`. The same handler is mounted in FastAPI by `create_fastapi_app` when
FastAPI is installed. Its rules:

- **API keys** are hashed in a key store; a request without a valid key gets **401**.
- **Roles** (viewer, planner, approver, auditor, admin) gate each endpoint; a missing permission gets **403**.
- **Guardrail routes** (commands, manoeuvre execution, conjunction decisions, launch go, spectrum assignment) exist only
  to return **403** with the refusal, for every role including admin. Callers get an explicit answer rather than a
  confusing 404.
- **Integrations** that would need a real partnership (Space-Track sync, ground-station booking, certified flight
  dynamics) return **501 Not Implemented**, naming the provider.
- **Rate limiting** uses a token bucket (**429** when it is empty). **Idempotency keys** make retries safe.

```python
from quflow_space.platform import BASE, SpaceAPI
api = SpaceAPI()
k_plan = api.add_user("amina", "ke-space-lab", "planner")
k_admin = api.add_user("root", "ke-space-lab", "admin")
H = {"Authorization": f"Bearer {k_plan}"}
HA = {"Authorization": f"Bearer {k_admin}"}
calls = [("GET", "/suitability", None, {}), ("GET", "/suitability", None, H),
         ("POST", "/transfers/compare", {"alt1_km": 400, "alt2_km": 550, "di_deg": 0.0, "mass_kg": 120, "isp_s": 220}, H),
         ("POST", "/satellites/EO-1/commands", {}, HA), ("POST", "/launches/L1/go", {}, HA), ("POST", "/spectrum/assign", {}, HA),
         ("POST", "/integrations/space-track-sync", {}, H), ("GET", "/audit", None, H)]
for m_, path, body, hdr in calls:
    st_, out_, _ = api.handle(m_, BASE + path, body, hdr)
    brief = out_.get("error", out_) if isinstance(out_, dict) else out_
    print(f"  {m_:4s} {path:34s} → {st_}  {str(brief)[:110]}")
```

*Verified output (executed at build, 2.15s):*

```text
  GET  /suitability                       → 401  {'code': 'UNAUTHENTICATED', 'message': 'missing or invalid API key', 'request_id': 'fec8fb7429bc'}
  GET  /suitability                       → 200  {'combinatorial optimisation': {'classical': 'MILP / CP (production)', 'quantum annealing': 'research', 'gate-
  POST /transfers/compare                 → 200  {'options': [{'strategy': 'Hohmann', 'dv_km_s': 0.08347, 'tof_s': 2823.027479137278, 'propellant_kg': 4.554, '
  POST /satellites/EO-1/commands          → 403  {'code': 'GUARDRAIL', 'message': "'upload_command' is flight or launch authority: the operator's certified sys
  POST /launches/L1/go                    → 403  {'code': 'GUARDRAIL', 'message': "'launch_go' is flight or launch authority: the operator's certified systems 
  POST /spectrum/assign                   → 403  {'code': 'GUARDRAIL', 'message': "'assign_spectrum' is a regulatory act: national regulators and the ITU proce
  POST /integrations/space-track-sync     → 501  {'code': 'NOT_IMPLEMENTED', 'message': '/integrations/space-track-sync: specified, not implemented (user fetch
  GET  /audit                             → 403  {'code': 'FORBIDDEN', 'message': "role planner lacks 'audit'", 'request_id': '1403827534d9'}
```

The command-line tool exposes the same capabilities (`windows`, `contacts`, `launch`, `transfer`, `observe`, `tle`,
`workflow A–D`, `suitability`, `readiness`, `validate`, `spec`, `act`). A refused action exits with code 3, so scripts
cannot mistake a refusal for success.

```python
import os, subprocess
env = dict(os.environ, PYTHONPATH=os.pathsep.join(["quflow-space-economy", "quflow-aerospace", "quflow-government", "quflow-environment",
                                                   "quflow-maritime-fisheries"]))
for args in (["transfer", "400", "35786", "--di", "28.5", "--mass", "1000", "--isp", "320"], ["act", "execute_manoeuvre"]):
    pr = subprocess.run([sys.executable, "-m", "quflow_space.cli", *args], capture_output=True, text=True, env=env)
    print(f"$ quflow-space {' '.join(args)}   (exit {pr.returncode})")
    print("  " + "\n  ".join((pr.stdout or pr.stderr).strip().splitlines()[:6]))
```

*Verified output (executed at build, 4.01s):*

```text
$ quflow-space transfer 400 35786 --di 28.5 --mass 1000 --isp 320   (exit 0)
  {
   "front": [
    "Hohmann, plane change split 0.078/0.922"
   ],
   "min_dv": "Hohmann, plane change split 0.078/0.922",
   "min_propellant": "Hohmann, plane change split 0.078/0.922",
$ quflow-space act execute_manoeuvre   (exit 3)
  {
   "error": "GUARDRAIL",
   "message": "'execute_manoeuvre' is flight or launch authority: the operator's certified systems and authorised people decide (§9); QUFlow provides planning support and engineering simulation only"
  }
```

## 21.5 Architecture

The SDK is organised as shared engines plus domain packages, with explicit extension points for new solvers, data
adapters and domains.

```python
from quflow_space import architecture as arch
print("principles:")
for p_ in arch.PRINCIPLES:
    print("  -", p_)
print("shared engines:")
for k_, v_ in arch.ENGINES.items():
    print(f"  {k_:22s} {v_}")
print("extension points:", arch.extension_points())
```

*Verified output (executed at build, 0.00s):*

```text
principles:
  - 1 engineering-first
  - 2 scientific integrity
  - 3 hybrid by design
  - 4 modular architecture
  - 5 developer accessibility
  - 6 mission relevance
  - 7 safety-first
  - 8 explainability
  - 9 reproducibility
  - 10 hardware independence
  - 11 scalability
  - 12 honest performance claims
shared engines:
  5.1 space systems modelling ['core.model (Satellite, GroundStation, Target, LaunchVehicle, Payload, Mission, Constellation, SCHEMAS)']
  5.2 orbital mechanics and astrodynamics integration ['core.astro (reused validated two-body/J2 engine + vectorised batch layer checked against it)', 'integrations (TLE/OMM parsing, adapters to sgp4/Orekit/GMAT/SPICE)']
  5.3 mission optimisation formulation ['reused quflow_government Model (named rows, kinds)', 'core.formulation milp_to_qubo']
  5.4 quantum algorithm engine ['quantum (SUITABILITY, selected studies, circuit_estimate, qubo_study)', 'reused anneal / qaoa_p1 / brute_force']
  5.5 classical optimisation engine ['HiGHS MILP/LP', 'Hungarian, Held–Karp, min-cost flow, RCPSP, Dijkstra', 'Lambert, bounded scalar search']
  5.6 hybrid orchestration engine ['core.HybridOrchestrator (select, execute, decode, sample-and-fix, fallback)', 'guardrails.with_classical_fallback']
  5.7 space mission simulation ['core.simulation (satellite power/data/thermal, Monte Carlo, common random numbers)', 'astro.visibility_windows']
  5.8 space digital twin ['core.twin.SatelliteTwin', 'constellation.ConstellationTwin']
  5.9 space network optimisation ['comms (contacts, sharing, frequencies, ISL, routing, reliability, edge)']
  5.10 AI and predictive intelligence ['core.predictive (Prediction vs DECISION, registry, baselines, limit checks)']
  5.11 benchmarking and validation ['core.Benchmark', 'validation (14 §8 items, computed outcomes)', 'core.Tracker']
  5.12 developer interface ['client.QuFlowSpace', 'platform.api (REST /api/v1/space)', 'cli quflow-space', 'workflows', 'docs']
extension points: {'steps': ['register a ProblemSchema (inputs, decision variables, objective, hard/soft constraints, outputs, class)', 'write a model builder returning a quflow_government Model with named, typed rows', 'write an independent checker for any plan of that problem', 'optionally keep the core pure-binary with integer coefficients so milp_to_qubo and qubo_study apply', 'add the authority boundary for any action it could imply (guardrails)'], 'schemas_registered': ['acquisition_downlink', 'bandwidth_allocation', 'constellation_design', 'contact_schedule', 'frequency_assignment', 'ground_infrastructure', 'isl_topology', 'launch_manifest', 'observation_schedule', 'operations_schedule', 'power_allocation', 'satellite_selection', 'servicing_route', 'transfer_selection']}
```

## 21.6 The Kenya and East Africa context

Kenya has a national space agency, a growing community of satellite and ground-segment developers, and strong demand
for agricultural monitoring, disaster response, connectivity and coastal management. Equatorial geography makes
low-inclination orbits valuable (Chapter 14), and an equatorial launch site gives the largest Earth-rotation assist
(Chapter 7).

The SDK lists ten opportunities. For each, it records the needs, the modules involved, and the technical,
institutional, regulatory and funding requirements. Readiness is **computed** from the data classes each opportunity
depends on: public, user-provided and simulated data are immediately usable; registration needs free accounts;
commercial or institutional data needs an agreement. Confirming access to a source (by passing it as
`user-provided`) recomputes the readiness. Nothing in the assessment assumes access to any Kenyan or African facility.

```python
from quflow_space import kenya
base_k = kenya.assess()
print(base_k["statement"])
print("by level:", {lvl: len(v) for lvl, v in base_k["by_level"].items()})
for name_, o in base_k["opportunities"].items():
    print(f"  L{o['level']} {name_:48s} {o['readiness']:45s} blockers {o['blockers']}")
conf = kenya.assess({"commercial satellite operators": "user-provided", "commercial ground-station networks": "user-provided"})
moved = [n for n in base_k["opportunities"] if conf["opportunities"][n]["level"] < base_k["opportunities"][n]["level"]]
print("after confirming access to commercial operators and ground stations, these become more ready:", moved)
print("approximate public coordinates used by the scenario:", kenya.SITES)
```

*Verified output (executed at build, 0.00s):*

```text
public context is listed for orientation only; nothing in the SDK assumes access to any Kenyan or African facility or dataset
by level: {'immediate (pilot with public, partner or synthetic data)': 3, 'needs registration (free accounts and user agreements)': 2, 'needs agreement (commercial or institutional)': 4, 'long-term (no connector or access route yet)': 1}
  L2 EO scheduling for agricultural monitoring        needs agreement (commercial or institutional) blockers ['commercial satellite operators']
  L1 satellite-based climate intelligence             needs registration (free accounts and user agreements) blockers ['Copernicus', 'EUMETSAT']
  L0 coverage optimisation for underserved regions    immediate (pilot with public, partner or synthetic data) blockers []
  L2 ground-station resource optimisation             needs agreement (commercial or institutional) blockers ['AWS Ground Station', 'commercial ground-station networks']
  L2 disaster-response satellite task allocation      needs agreement (commercial or institutional) blockers ['commercial satellite operators']
  L2 satellite communications infrastructure          needs agreement (commercial or institutional) blockers ['commercial satellite operators']
  L0 African constellation research                   immediate (pilot with public, partner or synthetic data) blockers []
  L0 space research mission planning                  immediate (pilot with public, partner or synthetic data) blockers []
  L1 satellite data distribution and processing       needs registration (free accounts and user agreements) blockers ['Copernicus']
  L3 regional space infrastructure planning           long-term (no connector or access route yet)  blockers ['certified flight dynamics and conjunction services']
after confirming access to commercial operators and ground stations, these become more ready: ['EO scheduling for agricultural monitoring', 'disaster-response satellite task allocation', 'satellite communications infrastructure']
approximate public coordinates used by the scenario: {'Nairobi': (-1.29, 36.82, 1.7), 'Malindi coast': (-2.99, 40.19, 0.01), 'Mombasa': (-4.06, 39.67, 0.05), 'Kisumu': (-0.09, 34.77, 1.13), 'Eldoret': (0.51, 35.27, 2.1), 'Garissa': (-0.45, 39.65, 0.15), 'Lodwar': (3.12, 35.6, 0.5), 'Lamu': (-2.27, 40.9, 0.01)}
```

## 21.7 End-to-end workflows (§12)

Four workflows connect the domains. Each passes its outputs as inputs to the next step, labels every step, and ends
at the planning tier.

| Workflow | Steps | Question it answers |
|---|---|---|
| A — mission | launch → transfer → contacts → power → operations | can EO-1 be launched, raised and operated within its budgets? |
| B — communications | design → ISL → routing → bandwidth → reliability | which shell serves the region, and how well does its network share capacity? |
| C — Earth observation | opportunities → allocation → schedule → downlink → processing | which images reach customers, and when? |
| D — logistics | manifest → deployment → ground sites → replacement → lifecycle | how does the programme get to orbit and stay there? |

```python
from quflow_space import workflows
for key_, fn in (("A", workflows.mission_workflow), ("B", workflows.comms_workflow), ("C", workflows.eo_workflow), ("D", workflows.logistics_workflow)):
    w = fn()
    print(f"workflow {key_}: {w['status']}, tier {w['tier']}, steps {list(w['steps'])}")
    print("   dataflow:", " → ".join(str(x) for x in w["dataflow"]))
```

*Verified output (executed at build, 0.82s):*

```text
workflow A: OK, tier planning, steps ['launch', 'transfer', 'contacts', 'power', 'operations']
   dataflow: ('mission.best_window', 'launch time t, plane RAAN', 'deployed orbit') → ('mission.compare_transfers', 'propellant to climb', 'propellant margin') → ('deployed orbit', 'Elements', 'astro.visibility_windows') → ('astro.visibility_windows', 'pass windows', 'comms.schedule_contacts') → ('astro.sunlit', 'array power per slot', 'ops.power_allocation') → ('ops.energy_budget', 'energy per slot', 'ops.operations_schedule') → ('comms.schedule_contacts', 'contacts as mandatory downlink activities', 'ops.operations_schedule')
workflow B: OK, tier planning, steps ['design', 'isl', 'routing', 'bandwidth', 'reliability']
   dataflow: ('constellation.design_space', 'coverage, revisit, cost', 'constellation.cheapest_meeting') → ('chosen design', 'Walker satellites', 'comms.isl_graph') → ('comms.isl_graph', 'links with delays', 'comms.route_latency') → ('route latency', 'service class', 'comms.allocate_maxmin') → ('comms.isl_graph', 'edges', 'comms.two_terminal_reliability')
workflow C: OK, tier planning, steps ['opportunities', 'allocation', 'schedule', 'downlink', 'processing']
   dataflow: ('targets', 'requests', 'eo.imaging_opportunities') → ('eo.imaging_opportunities', 'opportunities', 'eo.allocate_requests') → ('eo.imaging_opportunities', 'opportunities', 'eo.observation_schedule') → ('astro.visibility_windows', 'contacts', 'eo.acquisition_downlink') → ('eo.acquisition_downlink', 'delivery times', 'eo.processing_allocation')
workflow D: OK, tier planning, steps ['manifest', 'deployment', 'ground_sites', 'replacement', 'lifecycle']
   dataflow: ('logistics.manifest', 'flights (day, orbit, payloads)', 'constellation.deployment_schedule') → ('deployed satellites', 'pass windows', 'logistics.site_selection') → ('satellite end-of-life years', 'existing_eol', 'constellation.replacement_plan') → ('selected sites', 'assets', 'logistics.lifecycle_plan')
```

## 21.8 Reference projects

Eight projects run end to end on the synthetic scenario. Each returns a computed conclusion; none of them is written
by hand.

```python
from quflow_space import reference_projects as rpj
allp = rpj.run_all()
for name_, res in allp.items():
    print(f"{name_}:")
    print("   ", res.get("conclusion", "(see result)"))
```

*Verified output (executed at build, 0.96s):*

```text
RP1 regional coverage for Kenya:
    for Kenya (±4.5° latitude) a 6-satellite, 2-plane shell at 600 km covers 51.8% of the time at 0° inclination versus 7.4% on a sun-synchronous orbit (7.0×): low inclinations concentrate passes near the equator
RP2 ground contact plan:
    with backlogs ×10 (more data than one day of passes can carry), the contact MILP downlinks 1771.2 Gbit (PARTIAL) versus 1707.1 Gbit for earliest-first greedy (+3.8%); unserved after the MILP: 728.9 Gbit
RP3 launch window from the Malindi coast:
    6 plane crossings in 3 days; the synthetic range band (90°–200°) rejects 3 and weather ≥ 0.75 leaves 2; earliest usable: day 1 (descending, azimuth 187.6°) with a ±91 s window for 50 m/s of plane correction
RP4 LEO→GEO transfer trade:
    LEO (400 km, 28.5°) → GEO: splitting the plane change saves 1.171 km/s over doing it at GEO (737 kg vs 819 kg of a 1000 kg spacecraft at Isp 320 s); electric propulsion needs 5.90 km/s but only 284 kg, taking 116 days — both are on the propellant–time front
RP5 emergency EO re-plan:
    the flood request is served (garissa-flood) while keeping 7.164 of 7.164 routine value; displaced: none
RP6 constellation design:
    2 of 9 designs are Pareto-efficient on (cost, coverage, max gap); the cheapest design covering ≥ 50 % of the time over Kenya is 10°:12/3/1 @ 600 km (91.1%, cost 120 synthetic units)
RP7 launch manifest and QUBO study:
    the manifest MILP places 5 of 5 payloads on 3 flights (OPTIMAL); dedicated one-to-one assignment of the top 3 places 3 at cost 13. QUBO study (9 binaries): HiGHS exact (production) gap 0.000; exhaustive QUBO gap 0.000; simulated annealing (quantum-inspired) gap 0.000; QAOA p=1 (statevector simulation) gap 0.000 — no advantage claimed
RP8 mission risk and contingency:
    within a budget of 5 units, schedule margin + spare wheel raises P(success) from 0.703 to 0.884 (95 % CI 0.874–0.894); not statistically separated from the next best at this sample size
```

## 21.9 The failure catalogue

A planning tool earns trust by how it fails. The catalogue holds 71 deliberate failure cases across eight areas.
Each one feeds the SDK an impossible input, an infeasible requirement, a stale dataset, a forbidden action or an
attack, and checks that the response is the right refusal, status or error, with a useful message. They include:

- satellites below the atmosphere;
- contradictory mandatory activities (INFEASIBLE with an IIS);
- backlogs larger than the passes can carry (PARTIAL);
- unreachable inclinations;
- stale TLEs and corrupted checksums;
- unregistered prediction models;
- interpretation without a validated model;
- self-approval and tampering after review;
- API calls without keys, guardrail routes for admins, and rate-limit exhaustion.

```python
from quflow_space import failure_tests
fc = failure_tests.run_all()
print(f"{fc['passed']}/{fc['total']} failure cases behave as specified; audit ledger valid: {fc['ledger_valid']}")
for area, (p_, t_) in fc["by_area"].items():
    print(f"  {area:14s} {p_}/{t_}")
for row in fc["rows"][::9]:
    print(f"  {row['id']:6s} {row['name']:48s} → {row['observed'][:90]}")
```

*Verified output (executed at build, 2.22s):*

```text
71/71 failure cases behave as specified; audit ledger valid: True
  foundation     10/10
  ops            8/8
  mission        9/9
  comms          8/8
  constellation  7/7
  eo             8/8
  logistics      7/7
  platform       14/14
  FD-01  satellite below the atmosphere                   → ValidationError: satellite 'x': alt_km 50.0 outside 160–40000
  FD-10  prediction from an unregistered model            → NotFound: prediction from unregistered model 'cloud-v0': register it with validation evide
  MS-01  inclination below site latitude                  → inclination 10.0° is not reachable by direct ascent from latitude 28.5°: a 18.50° plane ch
  CM-01  more data than passes                            → {'A': 946.0, 'B': 1000.0}
  CN-02  no candidate meets the requirement               → no candidate meets coverage ≥ 99% and revisit ≤ inf s; best coverage 0.0% (97.6°:2/1/0 @ 5
  EO-04  only opportunity after the emergency deadline    → {'status': 'OPTIMAL', 'emergency_value': 0.0, 'retained_routine_value': 0.0, 'original_rou
  LG-05  servicer lacks propellant for the tour           → propellant runs out (short by 267.92 kg): drop a client or refuel
  PL-07  plan edited after submission                     → ValidationError: p: content changed after submission
```

## 21.10 Course summary: the method in seven lines

1. Compute the geometry first (orbits, visibility, eclipse, link budgets, Δv) and check it against a reference.
2. Write each decision as a named model (variables, objective, hard and soft constraints) and validate its inputs.
3. Solve exactly where you can, and say OPTIMAL only with a proof. Otherwise say FEASIBLE, PARTIAL or INFEASIBLE, and
   explain why.
4. Check every plan independently of the method that produced it.
5. Keep labels on numbers (CALCULATED, SIMULATED, PREDICTION, DECISION), and record which predictions a decision used.
6. Treat weights as policy: name the approver and show the sensitivity.
7. Hand plans to people with authority through a checklist, segregation of duties, a fingerprint and an audit trail.
   QUFlow never flies, launches or regulates.

**Labs:** use case 20, templates 3–5 (the approval workflow and its attacks, guardrails, API status codes and export
screening, and the end-to-end workflows with validation and the Kenya assessment). Then return to any use case and
rebuild its template-1 component from scratch: the workbook's "Building the SDK from scratch" table lists them in
order.
