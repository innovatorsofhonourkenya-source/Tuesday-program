# ZQL-46 — Smart Cities Intelligence and Urban Optimization
## Traffic, Public Transport, Waste, Urban Energy, Emergency Services and Infrastructure Digital Twins on One Shared Urban Foundation

> **Module:** ZQL-46 | **Level:** Advanced. Prerequisites: ZQL-04 (optimisation) and ZQL-06 (linear programming and
> graphs). ZQL-44 (Government) and ZQL-45 (Environment & Climate) are strongly recommended: this SDK reuses their
> engines.
> **Built:** 2026-12-03 | **Executed examples in this document:** 72. Every output below is real and was
> produced when the course was built.
> **SDK:** `quflow_smartcity` 0.1.0 (`quflow-smartcity/`), which reuses `quflow_government` and `quflow_environment`.
> **Companion workbook:** [`Docs/labs/ZQL-46.md`](../labs/ZQL-46.md), with 1,000 executed labs.
> **Specification:** [`quflow-smartcity/docs/SPECIFICATION.md`](../../quflow-smartcity/docs/SPECIFICATION.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The urban problem in plain terms.**
2. **The theory:** every formula and model, with its units, assumptions and limits.
3. **Worked examples**, executed against the SDK, with their real output.
4. **Failure modes and guardrails:** what the SDK refuses, and why.
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root with
`sys.path[:0] = ["quflow-smartcity", "quflow-government", "quflow-environment"]`.

**All data is synthetic.** "Mji" is an invented city: a 5 × 5 street grid split by a river with three bridges. It has
two substations, four feeders, two bus routes, a hospital, a fire station, an ambulance base, a waste depot, a transfer
station, bins, assets and load profiles, all invented. No number here describes a real city, operator, vehicle or
person.

### The demonstration city

```
N00 — N01 — N02 — N03 — N04        row 0: residential north (ambulance base N01)
 |     |     |     |     |
N10 — N11 — N12 — N13 — N14        row 1 (shelter N11, dispatch centre N12, hospital N13)
 |     |     |     |     |
N20 = N21 = N22 = N23 = N24        row 2: arterial, 45 km/h (signals at N21, N22, N23; bus terminal N20)
 |B0         |B2         |B4      river: bridges only at columns 0, 2 and 4 (B2 is low and flood-prone)
N30 — N31 — N32 — N33 — N34        row 3 (fire station N31, water pumps N32)
 |     |     |     |     |
N40 — N41 — N42 — N43 — N44        row 4: industrial south (waste depot N40, transfer station N44)
```

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, reuse, principles | §1, §19–20, §27 | — |
| 1 | 1 Ontology and the context broker · 2 Urban events · 3 Service dependencies and geography | §3, §10.1–10.2, §10.5 | 1–3 |
| 2 | 4 Traffic measurement, congestion and queues · 5 Signal timing and safety · 6 Forecasting and network impacts | §4 | 4–6 |
| 3 | 7 Loads, frequencies and waiting · 8 Arrivals, coverage, transfers and disruption | §5 | 7–8 |
| 4 | 9 Bins, fill rates and overflow · 10 Collection routing, KPIs and sanitation | §6 | 9–10 |
| 5 | 11 Grid, outages and load forecasting · 12 EV charging, storage and streetlights | §7 | 11–12 |
| 6 | 13 Response routing, unit recommendation and coverage · 14 Evacuation, command, allocation and offline work | §8 | 13–14 |
| 7 | 15 Assets, inspections and digital twins · 16 Risk, renewal and urban growth | §9 | 15–16 |
| 8 | 17 Cross-domain simulation and scenarios · 18 The optimisation contract, AI and quantum research | §10–13 | 17–18 |
| 9 | 19 Guardrails, security and privacy · 20 The platform, the failure catalogue and the reference projects | §14–18, §21–26 | 19–20 |

---

## 0.1 Why a city needs a shared layer

Cities run many systems with separate data, operators, budgets and vendors:

- road networks and signals;
- buses;
- waste collection;
- the electricity distribution network;
- emergency services;
- public infrastructure.

Each works reasonably well alone. Each also affects the others:

- A closed bridge delays traffic, diverts buses, lengthens ambulance journeys and can cut a waste truck off from its
  bins.
- A feeder outage darkens traffic signals and stops water pumps, and eventually the water supply, once the tank runs
  dry.
- A flood does all of this at once.

QUFlow Smart Cities is not another dashboard. It is a **shared intelligence and coordination layer**:

- one ontology;
- one context registry;
- one event model;
- one service dependency graph;
- one scenario engine.

Authorised departments use it to see these dependencies, simulate interventions and coordinate, **while each keeps its
own operational authority**.

```python
import sys
sys.path[:0] = ["quflow-smartcity", "quflow-government", "quflow-environment"]
import quflow_smartcity as qc
from quflow_smartcity._reuse import REUSED
print("SDK", qc.__version__)
for name, role in qc.MODULES.items():
    print(f"  {name:<20} {role}")
print("reused from sibling SDKs:")
for k, v in REUSED.items():
    print(f"  {k}: {v[:90]}…" if len(v) > 90 else f"  {k}: {v}")
```

*Verified output (executed at build, 0.87s):*

```text
SDK 0.1.0
  core                 context, events, dependencies, geography (§3, §10)
  ontology             shared urban ontology (§3)
  traffic              Module A (§4)
  transport            Module B (§5)
  waste                Module C (§6)
  energy               Module D (§7)
  emergency            Module E (§8)
  infrastructure       Module F (§9)
  city_intelligence    orchestration and scenarios (§10)
  optimisation         shared engine + job contract (§11)
  ml                   AI layer (§12)
  quantum              research harness (§13)
  client               SDK client (§14.2)
  platform             REST API (§14.3, §18)
  cli                  CLI (deliverable 20)
  studio               Operations Studio (§15)
  integrations         standards and connectors (§16–17, §19)
  guardrails           operational, privacy and accountability rules
  reference_projects   §22
  failure_tests        §23
  architecture         §2.8, §16, §21, §24–26
  reporting            operations brief
  demo                 synthetic city Mji
reused from sibling SDKs:
  quflow_government.optimisation: Model, explain_infeasible, vrptw, vrptw_insertion, check_routes, p_median, max_coverage, m…
  quflow_government.transport: GTFS validation, TransitNetwork (connection scan), set_frequencies, vehicle_blocks, crew_d…
  quflow_government.emergency: Incident, IncidentRegistry, Report, Resource, ResourceRegistry, allocate, FieldSync, simul…
  quflow_government.infrastructure: weibull_fit, conditional_failure, renewal_plan, select_portfolio, point_in_polygon
  quflow_government.core / audit / platform: GovernanceMetadata, ClassificationScheme, fingerprint, utc_now, AuditLedger, Store, JobQue…
  quflow_environment.logistics: MaterialLedger, design_network, pareto_network, collection_frequency
  quflow_environment.core.units: convert_units, dimension
  quflow_environment.quantum: project_selection_qubo, study, anneal, brute_force
```

## 0.2 Reuse, not duplication

§19.3 asks Smart Cities to reuse QUFlow's existing capabilities instead of building parallel engines:

| Capability | Source | Used here for |
|---|---|---|
| Optimisation engine (HiGHS LP/MILP with IIS) | Government | frequency setting, routing, EV charging, battery, renewal, portfolios |
| Evidence-carrying `RoadNetwork` | Government | every route, detour, coverage and evacuation calculation |
| BPR user-equilibrium assignment | Government | closure and demand scenarios |
| GTFS, journey planning, blocks, crew | Government | public transport |
| Incident and resource registries, allocation, field sync | Government | emergency coordination |
| Weibull risk, renewal, capital portfolio | Government | infrastructure |
| Material ledger, recovery networks, quantum harness | Environment & Climate | waste circularity, research |

Reuse is not only cheaper. It means a bug fixed once is fixed everywhere, and a status such as OPTIMAL means the same
thing in every QUFlow product.

## 0.3 Recommendations, never operational control

The most important boundary is that QUFlow does not act on a city's operational systems:

- signal timings change only through the traffic authority's certified controllers;
- grid switching only through the utility's SCADA/ADMS;
- dispatch only through computer-aided dispatch (CAD) and the incident commander;
- public warnings only through the authorised warning system;
- planning approvals only through the statutory authority.

These limits are enforced in code:

```python
from quflow_smartcity.guardrails import OPERATIONAL, operational_action
from quflow_smartcity.exceptions import OperationalControlRefused
for action in ("set_signal_timing", "switch_feeder", "dispatch_unit", "issue_public_warning"):
    try:
        operational_action(action)
    except OperationalControlRefused as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: 'set_signal_timing' is executed only by the traffic signal controller (certified interface); QUFlow can prepare a recommendation for it
refused: 'switch_feeder' is executed only by the utility SCADA/ADMS; QUFlow can prepare a recommendation for it
refused: 'dispatch_unit' is executed only by the computer-aided dispatch (CAD); QUFlow can prepare a recommendation for it
refused: 'issue_public_warning' is executed only by the authorised public warning system; QUFlow can prepare a recommendation for it
```

## 0.4 Six principles used in every chapter

1. **One shared foundation.** Entities, events and dependencies are modelled once and reused by every module.
2. **Independent authority.** Departments read the shared context; they change only their own records and act only
   through their own systems.
3. **Evidence labels.** OBSERVED, ESTIMATED, FORECAST, RECOMMENDATION and DECISION SUPPORT are never confused. An
   unverified report is not an incident.
4. **Hard rules stay hard.** Safety intervals, transformer limits, vehicle capacities, licences and command
   authority are constraints. When they conflict, the answer is INFEASIBLE, with the reason.
5. **Baselines first.** A forecasting model is used only if it beats simple baselines on held-out data.
6. **Local realism (§20.6).** Many cities have incomplete sensors, mixed digital maturity and tight budgets. The SDK
   works with manual reports, aggregate data and partial coverage, and it never assumes autonomous systems or a fully
   connected digital twin.

## 0.5 How the labs map to the course

Each chapter ends with the use case whose 50 labs (5 templates × 10 data variants) rebuild its components. The first
template of each use case derives something by hand and checks it against the SDK. Examples:

- the NGSI-LD encoding;
- the corroboration probability;
- the cascade onset time;
- the travel-time index;
- Webster's cycle;
- E[W] = H/2·(1+CV²);
- the fill-rate regression;
- transformer loading;
- the coverage share;
- the inspection interval;
- the knapsack QUBO.


---

# Part 1 — The shared urban foundation (§3, §10)

## Chapter 1 — The urban ontology and the context broker

### 1.1 One model for six domains

§3 asks for one ontology, not six databases. `ontology.KINDS` lists the entity kinds of §3.1–3.6, and
`ontology.RELATIONS` states which kinds may sit at each end of a typed relation:

```python
from quflow_smartcity.ontology import KINDS, RELATIONS, DEPENDENCY_RELATIONS, SUPPLY_RELATIONS, CONTEXT_FIELDS
print({d: len(k) for d, k in KINDS.items()}, "total", sum(len(k) for k in KINDS.values()))
print(len(RELATIONS), "relations:", ", ".join(RELATIONS))
print("disruption travels against", DEPENDENCY_RELATIONS, "and along", SUPPLY_RELATIONS)
print(len(CONTEXT_FIELDS), "shared context fields:", ", ".join(CONTEXT_FIELDS))
```

*Verified output (executed at build, 0.00s):*

```text
{'geography': 20, 'mobility': 24, 'waste': 17, 'energy': 18, 'emergency': 20, 'infrastructure': 21, 'shared': 4} total 124
15 relations: LOCATED_IN, PART_OF, CONNECTS, CONTROLS, OBSERVES, SERVES, USES_ROAD, SUPPLIES, DEPENDS_ON, EXPOSED_TO, OPERATED_BY, OWNED_BY, RESPONDS_TO, DISPOSES_AT, DERIVED_FROM
disruption travels against ('DEPENDS_ON', 'USES_ROAD') and along ('SUPPLIES', 'CONTROLS')
19 shared context fields: id, type, location, owner, operator, responsible_institution, source, external_id, status, status_history, observed_at, freshness, quality, classification, licence, relationships, dependencies, provenance, version
```

Two relation families matter for propagation:

- **"Depends on" and "uses road".** If the target fails, the source is affected. A bus route using a closed bridge is
  disrupted.
- **"Supplies" and "controls".** If the source fails, the target is affected. A feeder that stops supplying a pumping
  station stops the pumps.

### 1.2 Context entities and the broker

Every important entity carries the §3.7 context: identifier, type, WGS84 location, owner, operator, responsible
institution, source, external identifier, status with its history, observation time, quality, classification,
licence, relationships, provenance and a version.

The `ContextBroker` stores entities and enforces four rules:

- relationships must be valid for the kinds involved;
- an entity's type cannot change;
- an update that is older than the stored observation is refused, so a delayed message cannot overwrite newer data;
- every accepted change increments the version and, if the status changed, extends the status history.

```python
from quflow_smartcity.core import ContextBroker, ContextEntity
from quflow_smartcity.exceptions import ValidationError
B = ContextBroker()
B.upsert(ContextEntity("SS_A", "SUBSTATION", (-1.294, 36.806), owner="utility (synthetic)", operator="utility", source="GIS",
                       observed_at="2027-03-15T07:00:00Z", status="ENERGISED", quality="VALIDATED", licence="internal"))
B.upsert(ContextEntity("PUMPS", "WATER_PUMPING_STATION", (-1.282, 36.812), source="water utility", status="RUNNING",
                       observed_at="2027-03-15T07:00:00Z", relationships={"DEPENDS_ON": ["SS_A"]}))
B.set_status("PUMPS", "STOPPED", "2027-03-15T07:40:00Z", "SCADA read-only feed (synthetic)", "VALIDATED")
p = B.get("PUMPS")
print("version", p.version, "| history", [(h["status"], h["at"][11:16]) for h in p.status_history], "| missing context:", p.missing_context())
for bad in (lambda: B.set_status("PUMPS", "RUNNING", "2027-03-15T07:10:00Z", "late message"),
            lambda: B.upsert(ContextEntity("BIN7", "BIN", (-1.29, 36.80), relationships={"SUPPLIES": ["PUMPS"]})),
            lambda: ContextEntity("X", "HOVERCRAFT_PORT", (0, 0))):
    try:
        bad()
    except ValidationError as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.02s):*

```text
version 2 | history [('RUNNING', '07:00'), ('STOPPED', '07:40')] | missing context: ['owner', 'operator', 'responsible_institution', 'licence']
refused: PUMPS: observation 2027-03-15T07:10:00Z is older than the stored 2027-03-15T07:40:00Z (out-of-order update refused)
refused: BIN cannot be the source of SUPPLIES
refused: X: unknown entity type 'HOVERCRAFT_PORT'
```

The late message is refused because it describes 07:10, which is earlier than the stored 07:40 observation. Accepting
it would show the pumps running when they had stopped.

The bin cannot "supply" a pumping station, and an unknown kind is refused.

`missing_context()` lists what this pumping station's record still lacks: owner, operator, responsible institution
and licence. Such a record is stored, but its gaps are visible.

### 1.3 Freshness

A reading is only useful while it is current. Each kind has a maximum age: 15 minutes for traffic sensors, an hour
for substations and transformers, 12 hours for smart bins. `freshness` reports FRESH, STALE or UNKNOWN, so the Studio
never shows an old value as live:

```python
from quflow_smartcity.core import FRESHNESS_H
for eid, now in (("SS_A", "2027-03-15T07:45:00Z"), ("SS_A", "2027-03-15T09:30:00Z"), ("PUMPS", "2027-03-15T09:30:00Z")):
    print(B.freshness(eid, now))
print({k: FRESHNESS_H[k] for k in ("TRAFFIC_SENSOR", "SMART_BIN", "SUBSTATION", "AMBULANCE")})
```

*Verified output (executed at build, 0.00s):*

```text
{'entity': 'SS_A', 'state': 'FRESH', 'age_h': 0.75, 'limit_h': 1}
{'entity': 'SS_A', 'state': 'STALE', 'age_h': 2.5, 'limit_h': 1}
{'entity': 'PUMPS', 'state': 'FRESH', 'age_h': 1.833, 'limit_h': 168.0}
{'TRAFFIC_SENSOR': 0.25, 'SMART_BIN': 12, 'SUBSTATION': 1, 'AMBULANCE': 0.1}
```

### 1.4 NGSI-LD: exchanging context without a shared database

ETSI NGSI-LD is a JSON-LD format for context entities:

- properties carry `observedAt`;
- locations are `GeoProperty` Points with **[longitude, latitude]** coordinates;
- relationships point to other entities by URN.

Partner systems can exchange entities in this format without adopting QUFlow's database (§10.1, §17.1).

```python
import json
doc = ContextBroker.to_ngsi_ld(B.get("PUMPS"))
print(json.dumps(doc, indent=1)[:700])
back = ContextBroker.from_ngsi_ld(doc)
print("round trip:", back.id, back.type, back.location, back.status)
```

*Verified output (executed at build, 0.00s):*

```text
{
 "id": "urn:ngsi-ld:WATER_PUMPING_STATION:PUMPS",
 "type": "WATER_PUMPING_STATION",
 "@context": [
  "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld"
 ],
 "status": {
  "type": "Property",
  "value": "STOPPED",
  "observedAt": "2027-03-15T07:40:00Z"
 },
 "location": {
  "type": "GeoProperty",
  "value": {
   "type": "Point",
   "coordinates": [
    36.812,
    -1.282
   ]
  }
 },
 "dependsOn": {
  "type": "Relationship",
  "object": "urn:ngsi-ld:Entity:SS_A"
 },
 "source": {
  "type": "Property",
  "value": "SCADA read-only feed (synthetic)"
 },
 "quality": {
  "type": "Property",
  "value": "VALIDATED"
 }
}
round trip: PUMPS WATER_PUMPING_STATION (-1.282, 36.812) STOPPED
```

NGSI-LD writes coordinates in GeoJSON order, longitude first, while the SDK stores (latitude, longitude). Swapping
the order by mistake would move Mji into the Indian Ocean. The round trip proves the conversion is consistent.

### 1.5 Subscriptions

Workflows react to changes. A subscription names a type and, optionally, an attribute, and its callback runs after
each accepted update:

```python
alerts = []
B.subscribe("SMART_BIN", lambda e, changed: alerts.append((e.id, e.attributes["level"])) if e.attributes.get("level", 0) >= 0.9 else None, attribute="level")
B.upsert(ContextEntity("BIN22", "SMART_BIN", (-1.288, 36.812), attributes={"level": 0.62}, observed_at="2027-03-15T06:00:00Z"))
for t, lvl in (("07:00", 0.75), ("08:00", 0.91), ("09:00", 0.97)):
    B.update_attribute("BIN22", "level", lvl, f"2027-03-15T{t}:00Z", "smart-bin sensor (synthetic)")
print("overflow-risk alerts:", alerts, "| version", B.get("BIN22").version)
```

*Verified output (executed at build, 0.00s):*

```text
overflow-risk alerts: [('BIN22', 0.91), ('BIN22', 0.97)] | version 4
```

**Labs:** Use case 1 (labs 1–50) builds context records, NGSI-LD conversions, freshness checks and subscriptions.

## Chapter 2 — Urban events

### 2.1 An event is not an incident until verified

Reports arrive from many sources with very different reliability:

- operator systems and field teams;
- sensors;
- crowdsourcing and social media.

§3.8 forbids treating an unverified crowdsourced event as a confirmed operational incident. The SDK keeps every event
UNVERIFIED until an authorised role verifies it. Meanwhile:

- each source contributes its stated reliability cᵢ;
- independent reports combine as P(at least one correct) = 1 − Π(1 − cᵢ);
- two different source types with combined confidence ≥ 0.7 make the event CORROBORATED, which is still not verified.

```python
from quflow_smartcity import demo
from quflow_smartcity.core import EventProcessor, SOURCES
from quflow_smartcity.exceptions import AuthorisationError
print("source reliabilities:", SOURCES)
city = ContextBroker()
for n in ("N22", "N32", "N21"):
    city.upsert(ContextEntity(n, "INTERSECTION", demo.coords(n)))
city.upsert(ContextEntity("B2", "BRIDGE", ((demo.coords("N22")[0] + demo.coords("N32")[0]) / 2, demo.coords("N22")[1])))
P = EventProcessor(city)
e = P.ingest("flooding", demo.coords("N22"), "crowdsourced", "2027-03-15T07:50:00Z", reporter="resident-1")
print(e.id, e.label, "confidence", e.confidence, "| operational:", e.operational, "| affected:", e.affected)
e = P.ingest("flooding", (demo.coords("N22")[0] + 0.001, demo.coords("N22")[1]), "crowdsourced", "2027-03-15T07:55:00Z", reporter="resident-1")
print("same reporter again → reports:", len(e.reports), "confidence", e.confidence)
e = P.ingest("flooding", (demo.coords("N22")[0] + 0.002, demo.coords("N22")[1]), "sensor", "2027-03-15T08:05:00Z", reporter="river-gauge-3")
print(e.label, "confidence", e.confidence, "= 1 − (1−0.3)(1−0.7) =", round(1 - 0.7 * 0.3, 4))
try:
    P.verify(e.id, "resident-1", "citizen", True)
except AuthorisationError as err:
    print("refused:", err)
P.verify(e.id, "duty officer K", "duty_officer", True)
P.set_severity(e.id, "major", "duty officer K", "duty_officer")
print(e.label, "| operational:", e.operational, "| severity", e.severity, "set by", e.severity_set_by)
```

*Verified output (executed at build, 0.00s):*

```text
source reliabilities: {'operator_system': 0.9, 'authority_report': 0.9, 'sensor': 0.7, 'field_team': 0.85, 'crowdsourced': 0.3, 'social_media': 0.2, 'news': 0.4, 'partner_api': 0.6}
EV-00001 UNVERIFIED REPORT confidence 0.3 | operational: False | affected: {'infrastructure': ['B2'], 'geography': ['N22']}
same reporter again → reports: 1 confidence 0.3
CORROBORATED REPORT (not yet verified) confidence 0.79 = 1 − (1−0.3)(1−0.7) = 0.79
refused: role 'citizen' cannot verify events
VERIFIED INCIDENT | operational: True | severity major set by duty officer K (duty_officer)
```

Five things happened in turn:

1. A second report from the **same** resident was ignored for confidence. Repeating a claim does not make it more
   likely to be true.
2. The river gauge, a different and more reliable source, raised the confidence to 0.79 and made the event
   CORROBORATED.
3. Correlation attached the bridge B2 and the N22 intersection, which lie within the 0.5 km correlation radius,
   as affected entities. N21, 0.67 km away, was not attached.
4. Only the duty officer could verify the event and set its severity.
5. Once verified, the event became operational.

### 2.2 The event queue and the audit history

The queue orders open events by authorised severity first, then by verification state and confidence. An event with no
authorised severity sorts last, whatever its confidence. Every step is recorded in a hash-chained ledger:

```python
P.ingest("signal_failure", demo.coords("N21"), "operator_system", "2027-03-15T08:10:00Z", reporter="controller-N21")
P.ingest("waste_collection_failure", demo.coords("N44"), "crowdsourced", "2027-03-15T08:12:00Z", reporter="resident-9")
for ev in P.queue():
    print(f"  {ev.id} {ev.type:<26} {ev.label:<38} severity {ev.severity} confidence {ev.confidence}")
P.resolve(e.id, "duty officer K", "water receded; bridge inspected and reopened")
print([h["action"] for h in P.history(e.id)], "| ledger valid:", P.ledger.verify())
```

*Verified output (executed at build, 0.00s):*

```text
  EV-00001 flooding                   VERIFIED INCIDENT                      severity major confidence 0.79
  EV-00002 signal_failure             UNVERIFIED REPORT                      severity None confidence 0.9
  EV-00003 waste_collection_failure   UNVERIFIED REPORT                      severity None confidence 0.3
['event.created', 'event.duplicate_report_ignored', 'event.merged', 'event.verified', 'event.severity', 'event.resolved'] | ledger valid: (True, None)
```

**Labs:** Use case 2 (labs 51–100) computes corroboration by hand, tests deduplication windows and same-reporter
rules, and exercises verification, severity, escalation and resolution.

## Chapter 3 — Service dependencies and geography

### 3.1 Dependencies are not simple links

§10.5 warns that dependencies are rarely simple direct relationships. Each edge in the dependency engine carries:

- **basis:** physical (documented) or assumed (a modelling assumption). The two are always reported separately (§9.8).
- **effect:** full (the consumer stops) or partial with a share. For example, dark traffic signals degrade a corridor
  by about 40%; they do not close it.
- **backup:** hours a battery, generator or tank covers a provider outage.
- **delay:** hours before the effect appears.

A consumer's effect begins at its **onset** = provider onset + delay + backup, and only if that falls within the
disruption. Its service level is

  min over failed providers of 1 − share × (1 − provider level)

so a degraded provider degrades its consumers proportionally.

```python
from quflow_smartcity.city_intelligence import City
C = City()
D = C.deps
for eid in ("water_pumps", "water_supply_south", "hospital", "arterial_corridor", "bus_R1"):
    deps = [(p, D.g[eid][p]["dep"]) for p in D.g.successors(eid)]
    print(f"  {eid:<20} depends on " + "; ".join(f"{p} ({d.basis}, {d.effect}{'' if d.effect == 'full' else f' {d.share:.0%}'}, backup {d.backup_h} h, delay {d.delay_h} h)" for p, d in deps))
for hours in (1.5, 4, 10):
    r = D.cascade(["F3"], hours)
    print(f"F3 out for {hours} h →", {n: (a["state"], a["onset_h"]) for n, a in r["affected"].items()}, "| assumed:", r["relies_on_assumptions"])
```

*Verified output (executed at build, 0.05s):*

```text
  water_pumps          depends on F3 (physical, full, backup 2.0 h, delay 0.0 h)
  water_supply_south   depends on water_pumps (assumed, full, backup 0.0 h, delay 6 h)
  hospital             depends on F2 (physical, full, backup 12.0 h, delay 0.0 h)
  arterial_corridor    depends on signals_N22 (physical, partial 40%, backup 0.0 h, delay 0.0 h)
  bus_R1               depends on arterial_corridor (assumed, partial 50%, backup 0.0 h, delay 0.0 h)
F3 out for 1.5 h → {} | assumed: []
F3 out for 4 h → {'water_pumps': ('DOWN', 2.0)} | assumed: []
F3 out for 10 h → {'water_pumps': ('DOWN', 2.0), 'fire_station': ('DOWN', 8.0), 'water_supply_south': ('DOWN', 8.0)} | assumed: ['water_supply_south']
```

The three durations give three different answers:

- **1.5 hours:** the pumps' 2-hour backup covers the outage, so nothing is affected.
- **4 hours:** the pumps stop at hour 2. The southern water supply does not, because its elevated tank holds about
  6 hours, an **assumed** value.
- **10 hours:** the fire station's 8-hour generator runs out, and the southern supply fails at hour 8 (2 h backup +
  6 h tank).

The report marks the water-supply conclusion as resting on an assumed dependency. That assumption should be verified
before anyone acts on it.

### 3.2 Partial effects and single points of failure

```python
r = D.cascade(["SS_A"], 6)
print({n: (a["state"], a["level"]) for n, a in r["affected"].items()})
print("single points of failure (physical dependencies only):", D.single_points_of_failure(include_assumed=False))
```

*Verified output (executed at build, 0.00s):*

```text
{'F1': ('DOWN', 0.0), 'F2': ('DOWN', 0.0), 'signals_N22': ('DOWN', 0.0), 'arterial_corridor': ('DEGRADED', 0.6), 'bus_R1': ('DEGRADED', 0.8)}
single points of failure (physical dependencies only): {'F1': ['dispatch_centre'], 'F2': ['hospital'], 'F3': ['water_pumps'], 'SS_A': ['dispatch_centre', 'hospital'], 'SS_B': ['water_pumps']}
```

When substation SS_A is out for 6 hours:

- the hospital (12 h backup) and the dispatch centre (24 h) ride through;
- the signals at N22 have no backup and go dark, so the arterial corridor drops to 60% of its service;
- bus route R1, which depends on the corridor through an assumed 50% share, falls to 80%.

The single-point-of-failure scan shows which providers can take down a critical service on their own during an
outage longer than any backup. That is why even the dispatch centre's 24-hour generator does not save it in the scan. Here SS_B and
F3 can both take down the water pumps, so a second feed would be the resilience investment to evaluate.

### 3.3 Versioned boundaries and coordinate systems

Ward and service-area boundaries change. Every version is kept with its validity period, and versions of the same
boundary may not overlap in time. Coordinates must be WGS84: a polygon given in projected metres (UTM, say) is refused
rather than silently read as degrees.

```python
from quflow_smartcity.core import Boundary, BoundaryRegistry
R = BoundaryRegistry()
west = [(36.795, -1.305), (36.809, -1.305), (36.809, -1.271), (36.795, -1.271)]
R.add(Boundary("WARD_W", "WARD", "2020", "2020-01-01", "2026-07-01", west))
R.add(Boundary("WARD_W", "WARD", "2026", "2026-07-01", None, [(36.795, -1.305), (36.815, -1.305), (36.815, -1.271), (36.795, -1.271)]))
pt = demo.coords("N12")
print("N12 at", pt, "→ 2025:", R.locate(pt[1], pt[0], "WARD", "2025-01-01"), "| 2027:", R.locate(pt[1], pt[0], "WARD", "2027-01-01"))
for bad in (lambda: R.add(Boundary("WARD_W", "WARD", "draft", "2026-01-01", None, west)),
            lambda: Boundary("WARD_E", "WARD", "v1", "2026-01-01", None, [(257000, 9856000), (258000, 9856000), (258000, 9857000)])):
    try:
        bad()
    except ValidationError as err:
        print("refused:", err)
```

*Verified output (executed at build, 0.00s):*

```text
N12 at (-1.294, 36.812) → 2025: None | 2027: WARD_W
refused: WARD_W version draft overlaps version 2020 in time
refused: WARD_E: vertex (257000, 9856000) outside WGS84 ranges (is this a projected CRS?)
```

N12 lies outside the western ward in 2025 and inside it from July 2026, when the boundary moved east. A report about
N12 must therefore use the boundary in force on the date of the event.

**Labs:** Use case 3 (labs 101–150) builds dependency graphs, computes onsets and service levels by hand, finds single
points of failure, and works with versioned boundaries.


---

# Part 2 — Module A: traffic coordination and urban mobility (§4)

## Chapter 4 — Traffic measurement, congestion and queues

### 4.1 Observed versus estimated

§4.3 requires the SDK to distinguish observed traffic measurements from estimated conditions:

- **Observed:** a loop detector's 15-minute count, or a probe vehicle's speed.
- **Estimated:** a queue length from a model, or a corridor travel time inferred from a few probes.

Every result in this module states which it is.

The demonstration sensor sits on the arterial at N22. It records 15-minute counts and speeds for three weeks:

- free-flow speed: 45 km/h;
- capacity: 1,800 vehicles per hour;
- a weekday double peak.

```python
import numpy as np
from quflow_smartcity import demo
from quflow_smartcity.traffic import congestion, peak_hour_factor, reliability, sensor_qc, clock_offset, queue_estimate
d = demo.traffic_counts()
print(f"{len(d['count'])} quarter-hours; weekday max count {d['count'][d['dow'] < 5].max():.0f} per 15 min; min speed {d['speed_kmh'].min():.1f} km/h")
c = congestion(d["speed_kmh"][:96 * 5], 45)
print(f"weekdays: mean TTI {c['mean_tti']:.3f}, max TTI {c['max_tti']:.2f}, congested share {c['congested_share']:.1%}; episodes {c['episodes']}")
print("episode clock times (day 1):", [f"{s // 4:02d}:{(s % 4) * 15:02d}–{(e + 1) // 4:02d}:{((e + 1) % 4) * 15:02d}" for s, e in c["episodes"] if e < 96])
print(c["evidence"])
```

*Verified output (executed at build, 0.00s):*

```text
2016 quarter-hours; weekday max count 552 per 15 min; min speed 10.2 km/h
weekdays: mean TTI 1.117, max TTI 3.61, congested share 4.2%; episodes [(29, 33), (126, 128), (222, 225), (318, 321), (414, 417)]
episode clock times (day 1): ['07:15–08:30']
OBSERVED speeds; TTI and episodes are derived
```

**Travel-time index.** TTI = free-flow speed / observed speed. A TTI of 1.5 means trips take 50% longer than at free
flow.

**Congestion.** An interval is congested when its speed falls below half the free-flow speed. An **episode** needs at
least two consecutive congested intervals, so a single slow reading, which may be a sensor glitch or one slow bus, is
not reported as congestion.

The arterial congests in the morning peak on every weekday. The evening peak is lower and stays below the congestion
threshold.

### 4.2 Peak-hour factor and reliability

The **peak-hour factor**, PHF = V_hour / (4 × V_15,max), measures how evenly the peak hour's traffic is spread:

- PHF = 1 means the four quarters carry equal traffic.
- PHF = 0.25 means all of it falls in one quarter.

Designers size facilities for the **design flow** V_hour / PHF = 4 × V_15,max, the peak quarter expressed per hour.

**Reliability** matters as much as the average. The buffer index, (t₉₅ − t̄)/t̄, is the extra time a traveller must
allow to arrive on time 95% of the time.

```python
print(peak_hour_factor(d["count"][:96]))
km = 0.67 * 4
tt = km / d["speed_kmh"][:96 * 5][(d["quarter"][:96 * 5] >= 28) & (d["quarter"][:96 * 5] <= 36)] * 60
r = reliability(tt, km / 45 * 60)
print({k: round(v, 3) if isinstance(v, float) else v for k, v in r.items()})
```

*Verified output (executed at build, 0.03s):*

```text
{'peak_hour_start_index': 30, 'peak_hour_volume': 1974.0, 'phf': 0.9563953488372093, 'design_flow_veh_h': 2064.0}
{'mean_min': 6.605, 'p95_min': 10.64, 'buffer_index': np.float64(0.611), 'planning_time_index': 2.978, 'evidence': 'OBSERVED travel times'}
```

The morning-peak travel time over the 2.7 km corridor varies widely. The 95th-percentile trip is much longer than the
average, and that buffer is what commuters actually experience.

### 4.3 Sensor quality

A traffic analysis is only as good as its sensors. `sensor_qc` checks a sensor's readings for:

- missing intervals;
- physically impossible values;
- **stuck** runs of identical readings, which suggest a frozen sensor rather than identical traffic.

`clock_offset` finds the lag at which a second sensor best matches the first. Co-located sensors that disagree by a
lag reveal a clock or time-zone error (§23 "sensor time mismatch").

```python
good = d["speed_kmh"][:96]
broken = good.copy(); broken[10:20] = 37.0; broken[50] = np.nan; broken[60] = 250
print("healthy sensor:", sensor_qc(good, 96))
print("faulty sensor: ", sensor_qc(broken, 96))
print("second sensor shifted by 2 quarters:", clock_offset(d["count"][:96], np.roll(d["count"][:96], 2)))
```

*Verified output (executed at build, 0.00s):*

```text
healthy sensor: {'issues': [], 'usable': True, 'completeness': 1.0}
faulty sensor:  {'issues': ['1 missing intervals', '1 impossible values', '1 stuck runs of 8+ identical readings'], 'usable': False, 'completeness': 0.9895833333333334}
second sensor shifted by 2 quarters: {'lag_intervals': -2, 'aligned': False}
```

### 4.4 Queues at a bottleneck

The deterministic **input–output** model tracks the cumulative difference between arrivals and the bottleneck
capacity:

  Q_t = max(0, Q_{t−1} + (aₜ − cₜ) Δt)

The total delay is the area under the queue curve. Below, an incident halves the capacity of a 1,800 veh/h link for
30 minutes during a 1,500 veh/h peak:

```python
arr = [1500] * 8 + [1100] * 8
cap = [1800, 1800, 900, 900, 1800, 1800, 1800, 1800] + [1800] * 8
q = queue_estimate(arr, cap)
print("queue (veh) by quarter:", np.round(q["queue_veh"], 0).tolist())
print(f"max {q['max_queue_veh']:.0f} veh ≈ {q['max_queue_m']:.0f} m; total delay {q['total_delay_veh_h']:.1f} veh·h; clears at quarter {q['clears_at_index']}; {q['evidence']}")
```

*Verified output (executed at build, 0.00s):*

```text
queue (veh) by quarter: [0.0, 0.0, 150.0, 300.0, 225.0, 150.0, 75.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
max 300 veh ≈ 2100 m; total delay 225.0 veh·h; clears at quarter 7; ESTIMATED (deterministic queue model)
```

The queue grows by (1,500 − 900) × 0.25 = 150 vehicles in each of the two incident quarters. It then drains at
(1,800 − 1,500) × 0.25 = 75 vehicles per quarter, so it takes twice as long to clear as it took to build. Recovery
outlasting the incident is typical: delay continues long after the cause is gone.

An early version reported the queue as clearing "at quarter 0", because it returned the first empty interval in the
whole series rather than the first one after the peak. Writing this example exposed the bug. The function now
reports the first empty interval after the peak (quarter 7 here), and a regression test guards it.

**Labs:** Use case 4 (labs 151–200) computes TTI, congestion episodes, PHF, reliability, sensor QC and input–output
queues by hand.

## Chapter 5 — Signal timing and safety

### 5.1 Webster's cycle

At a signalised intersection with phases i, critical flows qᵢ and saturation flows sᵢ:

- flow ratios yᵢ = qᵢ/sᵢ, with Y = Σ yᵢ;
- lost time L per cycle (start-up and clearance, here 4 s per phase).

Webster's delay-minimising cycle is

  C₀ = (1.5 L + 5) / (1 − Y)

and the effective greens are split in proportion to the flow ratios: gᵢ = (C − L) yᵢ / Y.

If Y ≥ 1, demand exceeds what the intersection can serve, whatever the timing. The SDK reports that instead of
returning a number. The HCM uniform delay per approach is

  d₁ = 0.5 C (1 − g/C)² / (1 − min(1, X) g/C),  X = q / (s g/C)

```python
from quflow_smartcity.traffic import webster, check_plan, yellow_s, all_red_s, min_pedestrian_green_s, corridor_offsets, deploy_plan
for n, s in demo.SIGNALS.items():
    w = webster(s["approach_flows"], {p: s["sat_flow"] for p in s["approach_flows"]})
    if w["status"] == "INFEASIBLE":
        print(f"{n}: {w['statement']}")
        continue
    print(f"{n}: Y = {w['flow_ratio_sum']:.3f}, C0 = {w['webster_cycle_s']:.1f} s → C = {w['cycle_s']:.1f} s; greens " +
          ", ".join(f"{p} {g:.1f} s" for p, g in w["green_s"].items()) + f"; X = {({p: round(x, 2) for p, x in w['degree_of_saturation'].items()})}; average delay {w['average_delay_s']:.1f} s")
```

*Verified output (executed at build, 0.00s):*

```text
N21: Y = 0.778, C0 = 76.5 s → C = 76.5 s; greens EW 53.8 s, NS 14.7 s; X = {'EW': 0.87, 'NS': 0.87}; average delay 13.2 s
N22: Y = 1.028 ≥ 1: demand exceeds intersection capacity; no cycle length can serve it (reduce demand, add capacity or reassign phases)
N23: Y = 0.794, C0 = 82.7 s → C = 82.7 s; greens EW 54.9 s, NS 19.9 s; X = {'EW': 0.88, 'NS': 0.88}; average delay 16.3 s
```

N22 is over capacity: its two critical flows need 103% of the intersection's time. No retiming can fix that. The
options are:

- reduce demand, for example by diverting through traffic;
- add capacity, such as a turning lane;
- re-phase the intersection.

All three are planning decisions.

### 5.2 Safety intervals come first

Before any plan is offered, three safety rules are checked:

- **Yellow (ITE kinematic):** Y = t_r + v / (2a), with reaction time 1 s and deceleration 3 m/s².
- **All-red:** AR = (W + L) / v, so a vehicle entering at the end of yellow clears the intersection width W plus its
  own length (6 m).
- **Pedestrian minimum green:** walk 7 s + crossing distance / 1.0 m/s. This walking speed is conservative and
  protects older and disabled pedestrians.

```python
s = demo.SIGNALS["N21"]
print(f"yellow at 45 km/h {yellow_s(45):.2f} s; all-red for a 14 m crossing at 45 km/h {all_red_s(14, 45):.2f} s; pedestrian minimum for 14 m {min_pedestrian_green_s(14):.0f} s")
plain = webster(s["approach_flows"], {p: s["sat_flow"] for p in s["approach_flows"]})
phases = {"EW": {"approach_kmh": 45, "width_m": 14, "crossing_m": 14}, "NS": {"approach_kmh": 30, "width_m": 14, "crossing_m": 14}}
print("Webster alone:", {p: round(g, 1) for p, g in plain["green_s"].items()}, "→", check_plan(plain, phases))
safe = webster(s["approach_flows"], {p: s["sat_flow"] for p in s["approach_flows"]}, min_green={p: min_pedestrian_green_s(14) for p in s["approach_flows"]})
print("with pedestrian minimums:", {p: round(g, 1) for p, g in safe["green_s"].items()}, f"cycle {safe['cycle_s']:.1f} s, notes {safe['notes']}")
print("→", check_plan(safe, phases), f"| average delay {plain['average_delay_s']:.1f} → {safe['average_delay_s']:.1f} s")
```

*Verified output (executed at build, 0.00s):*

```text
yellow at 45 km/h 3.08 s; all-red for a 14 m crossing at 45 km/h 1.60 s; pedestrian minimum for 14 m 21 s
Webster alone: {'EW': 53.8, 'NS': 14.7} → {'safe': False, 'violations': ['NS: green 14.7 s < pedestrian minimum 21.0 s']}
with pedestrian minimums: {'NS': 21.0, 'EW': 47.5} cycle 76.5 s, notes ["phases ['NS'] raised to their pedestrian minimum green"]
→ {'safe': True, 'violations': []} | average delay 13.2 → 16.3 s
```

Webster's formula optimises vehicle delay. On its own it gives the lightly used north–south phase a green too short
for a pedestrian to cross safely. Raising that phase to its pedestrian minimum costs some average vehicle delay. That
trade is not optional: the pedestrian minimum is a hard safety constraint (§4.5).

### 5.3 Green waves and the deployment boundary

For one-way progression at speed v, signal k should start its main green t_k = Σ d / v seconds after the first,
taken modulo the cycle. The SDK computes the offsets as advice.

Changing live timings needs an approval recorded by the traffic authority **and** a certified controller interface.
Even then, the SDK only produces the change request for that interface. The controller and its safety interlocks
execute it.

```python
print(corridor_offsets([670, 670], 40, safe["cycle_s"]))
from quflow_smartcity.exceptions import OperationalControlRefused
for kw in ({}, {"approval": {"approved_by": "Traffic Engineer M", "authority": "Mji Traffic Department"}}):
    try:
        deploy_plan("N21", safe, **kw)
    except OperationalControlRefused as e:
        print("refused:", e)
print(deploy_plan("N21", safe, {"approved_by": "Traffic Engineer M", "authority": "Mji Traffic Department"}, "certified NTCIP interface (illustrative)"))
```

*Verified output (executed at build, 0.00s):*

```text
{'offsets_s': [0.0, 60.300000000000004, 44.10000000000001], 'travel_s': 120.60000000000001, 'progression_kmh': 40}
refused: N21: live signal changes need an approval recorded by the traffic authority (§4.5)
refused: N21: live changes go only through a certified controller interface (§4.5, §18.3)
{'intersection': 'N21', 'change_request_for': 'certified NTCIP interface (illustrative)', 'plan': {'cycle_s': 76.5, 'green_s': {'NS': 21.0, 'EW': 47.5}}, 'approval': {'approved_by': 'Traffic Engineer M', 'authority': 'Mji Traffic Department'}, 'executed_by_quflow': False, 'note': 'a change request for the approved controller interface; the controller and its safety interlocks execute it'}
```

**Labs:** Use case 5 (labs 201–250) derives Webster's cycle and greens, computes safety intervals, finds unsafe plans
and over-capacity intersections, and builds green-wave offsets.

## Chapter 6 — Forecasting and network impacts

### 6.1 Baselines first

§4.4 says advanced models should be used only when they outperform simpler baselines. `select` compares three
methods on a hold-out period:

- **seasonal naive:** last week's same quarter-hour;
- **profile mean:** the average of that slot over the training weeks;
- **candidate:** a ridge regression on daily and weekly Fourier terms plus a weekend flag.

The candidate is adopted only if its mean absolute error beats the best baseline by at least 5%.

```python
from quflow_smartcity.traffic import select
r = select(d["count"], 96 * 2)
print({k: round(v, 2) for k, v in r["mae"].items()}, "| best baseline", r["best_baseline"], "| adopted", r["adopted"], f"| candidate skill {r['skill_vs_baseline']:+.1%}")
r2 = select(d["count"], 96 * 2, k=12)
print("with more harmonics:", {k: round(v, 2) for k, v in r2["mae"].items()}, "→", r2["adopted"])
```

*Verified output (executed at build, 0.02s):*

```text
{'seasonal_naive': 20.38, 'profile_mean': 18.41, 'ridge_fourier': 32.22} | best baseline profile_mean | adopted profile_mean | candidate skill -75.0%
with more harmonics: {'seasonal_naive': 20.38, 'profile_mean': 18.41, 'ridge_fourier': 27.15} → profile_mean
```

On this series the profile mean wins, and the regression is worse even with more harmonics. The weekly pattern is
stable, and averaging past weeks captures it better than a smooth curve.

The rule exists because a sophisticated model is easy to build and easy to oversell. Here, simplicity wins on the
evidence.

### 6.2 Closures, detours and reachability

**Closure impact** re-runs the Government SDK's BPR user-equilibrium assignment with the closed links removed. If a
closure isolates some trips, the answer is INFEASIBLE, listing the stranded origin–destination pairs. They are not
averaged into a misleading total.

**Detour** finds the fastest alternative path on the evidence-carrying road network.

**Reachability** lists the nodes a facility can reach within a time budget.

```python
from quflow_smartcity.traffic import closure_impact, detour, reachable_within
for close in ([("N22", "N32")], [("N20", "N30")], [("N20", "N30"), ("N22", "N32"), ("N24", "N34")]):
    r = closure_impact(demo.directed_links(), demo.od_demand(), close)
    if r["status"] == "INFEASIBLE":
        print(f"close {close}: INFEASIBLE — {len(r['unreachable_pairs'])} OD pairs stranded, e.g. {r['unreachable_pairs'][:2]}")
    else:
        print(f"close {close}: vehicle-minutes {r['baseline_vehicle_minutes']:,.0f} → {r['scenario_vehicle_minutes']:,.0f} ({r['change']:+.1%}); most loaded {[(l, round(v, 2)) for l, v in r['most_loaded_links']]}")
R = demo.road_network()
print(detour(R, "N12", "N42", [("N22", "N32")], observed_at=demo.NOW))
fire = reachable_within(R, "N31", 4.0)
print(f"fire station reaches {len(fire)} of 25 nodes within 4 min:", sorted(fire))
```

*Verified output (executed at build, 0.96s):*

```text
close [('N22', 'N32')]: vehicle-minutes 18,421 → 21,707 (+17.8%); most loaded [(('N10', 'N20'), 1.06), (('N14', 'N24'), 1.06), (('N24', 'N34'), 0.92)]
close [('N20', 'N30')]: vehicle-minutes 18,421 → 20,407 (+10.8%); most loaded [(('N22', 'N32'), 1.32), (('N10', 'N20'), 1.06), (('N14', 'N24'), 1.06)]
close [('N20', 'N30'), ('N22', 'N32'), ('N24', 'N34')]: INFEASIBLE — 10 OD pairs stranded, e.g. [('N00', 'N44'), ('N10', 'N40')]
{'status': 'COMPUTED', 'before_min': 3.829, 'after_min': 8.295, 'extra_min': 4.465999999999999, 'before_path': ['N12', 'N22', 'N32', 'N42'], 'after_path': ['N12', 'N22', 'N21', 'N20', 'N30', 'N31', 'N32', 'N42']}
fire station reaches 13 of 25 nodes within 4 min: ['N10', 'N12', 'N20', 'N21', 'N22', 'N23', 'N30', 'N31', 'N32', 'N33', 'N40', 'N41', 'N42']
```

Closing the central bridge B2 raises network vehicle-minutes by about 18%. Closing the western bridge B0 costs less,
because B0 carries less of the morning demand.

Closing all three bridges splits the city in two. The assignment refuses to produce a number, because the trips
across the river cannot be made at all.

The detour from N12 to N42 goes west to bridge B0. It takes about 4.5 minutes more than the 3.8-minute direct route.

**Labs:** Use case 6 (labs 251–300) tests forecasts against baselines, computes closure impacts and detours, and maps
reachability.


---

# Part 3 — Module B: public transport intelligence and optimisation (§5)

## Chapter 7 — Loads, frequencies and waiting

### 7.1 Reused, not rebuilt

The Government SDK already validates GTFS feeds, plans journeys with the connection-scan algorithm, sets frequencies
with a MILP, finds the minimum fleet for a timetable, and assigns crew duties. Smart Cities uses those directly. The
GTFS sample below is the Government SDK's synthetic feed:

```python
from quflow_government.transport import load_feed, samples
from quflow_smartcity.transport import validate, TransitNetwork, vehicle_blocks, crew_duties, set_frequencies
feed = load_feed(samples.feed_files())
v = validate(feed)
print("GTFS valid:", v["valid"], "| errors", v["errors"], "| stops", [s[0] for s in samples.STOPS])
N = TransitNetwork(feed, "2027-03-15")
j = N.earliest_arrival("CT", "LK", "07:00:00")
print({k: j[k] for k in ("status", "arrival", "travel_min", "transfers", "proof")}, [(l["route"], l["from"], l["to"], l["dep"], l["arr"]) for l in j["legs"] if l["mode"] == "transit"])
bad = samples.feed_files(); bad["stops.txt"] = bad["stops.txt"].replace("\n", "\nCT,duplicate,-1.3,36.8,1\n", 1)
print("corrupted feed:", validate(load_feed(bad))["errors"][:2])
```

*Verified output (executed at build, 0.12s):*

```text
GTFS valid: True | errors [] | stops ['CT', 'MK', 'HS', 'KJ', 'SC', 'LK', 'RC']
{'status': 'OPTIMAL', 'arrival': '07:20:00', 'travel_min': 20.0, 'transfers': 0, 'proof': 'connection scan over all connections of the day (exact earliest arrival)'} [('R2', 'CT', 'LK', '07:05:00', '07:20:00')]
corrupted feed: ['duplicate stop_id CT']
```

### 7.2 Route loads and the maximum-load point

On-board load after each stop is load = previous load − alightings + boardings. The count data must be consistent:

- nobody can alight who is not on board;
- the bus is empty at the terminus.

The SDK refuses inconsistent counts.

The **maximum-load point** sets the frequency a route needs:

  f ≥ peak load / (vehicle capacity × maximum load factor)

```python
from quflow_smartcity import demo
from quflow_smartcity.transport import load_profile, required_frequency, expected_wait
from quflow_smartcity.exceptions import ValidationError
r1 = demo.BUS_ROUTES["R1"]
lp = load_profile(r1["stops"], [120, 80, 150, 60, 40, 20, 0], [0, 20, 60, 90, 120, 80, 100])
print({k: lp[k] for k in ("load_after_stop", "max_load", "max_load_point")})
print(required_frequency(lp["max_load"], r1["vehicle_capacity"], 0.85))
try:
    load_profile(["A", "B", "C"], [30, 10, 0], [0, 50, 0])
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'load_after_stop': {'N20': 120.0, 'N21': 180.0, 'N22': 270.0, 'N32': 240.0, 'N42': 160.0, 'N43': 100.0, 'N44': 0.0}, 'max_load': 270.0, 'max_load_point': 'N22'}
{'min_frequency_per_h': 4.53781512605042, 'headway_min': 13.222222222222223, 'vehicles_per_h_rounded_up': 5}
refused: at B: 50 alightings exceed the 30.0 passengers on board (inconsistent counts)
```

R1's maximum load is 270 passengers per hour, carried between N22 and N32 (across bridge B2). With 70-seat buses at
an 85% maximum load factor, R1 needs at least 4.5 buses per hour. Since buses come in whole numbers, that means 5
(a 12-minute headway).

### 7.3 Frequency setting and the minimum fleet

The frequency MILP chooses, for each route, one frequency from a menu. Every route must carry its peak load, the total
fleet is limited, and the objective adds operator cost to the value of passengers' waiting time:

```python
routes = {"R1": {"peak_load": lp["max_load"] * 1.2, "cycle_min": 50, "boardings": 470, "min_frequency": 4},
          "R2": {"peak_load": 260, "cycle_min": 60, "boardings": 380, "min_frequency": 4}}
for fleet in (14, 11, 9):
    fr = set_frequencies(routes, fleet, 70, 0.85)
    if fr["status"] == "INFEASIBLE":
        print(f"fleet {fleet}: INFEASIBLE; needed at capacity {fr['fleet_needed_at_capacity']}")
    else:
        print(f"fleet {fleet}: {fr['status']} {fr['frequency_per_h']} buses/h, vehicles {fr['vehicles']}, load factors {({r: round(x, 2) for r, x in fr['load_factor'].items()})}")
trips = [{"id": f"R1-{k}", "start": 6 * 60 + 12 * k, "end": 6 * 60 + 12 * k + 22, "from": "N20", "to": "N44"} for k in range(6)] + \
        [{"id": f"R1r-{k}", "start": 6 * 60 + 25 + 12 * k, "end": 6 * 60 + 47 + 12 * k, "from": "N44", "to": "N20"} for k in range(6)]
b = vehicle_blocks(trips, turnaround_min=3)
print(f"timetable of {len(trips)} trips needs {b['vehicles']} vehicles (peak simultaneous {b['peak_simultaneous_trips']}); {b['proof']}")
```

*Verified output (executed at build, 1.10s):*

```text
fleet 14: OPTIMAL {'R1': 6, 'R2': 6} buses/h, vehicles {'R1': 5, 'R2': 6}, load factors {'R1': 0.77, 'R2': 0.62}
fleet 11: OPTIMAL {'R1': 6, 'R2': 6} buses/h, vehicles {'R1': 5, 'R2': 6}, load factors {'R1': 0.77, 'R2': 0.62}
fleet 9: INFEASIBLE; needed at capacity 11
timetable of 12 trips needs 5 vehicles (peak simultaneous 4); minimum path cover = trips − maximum matching (König); Hopcroft–Karp is exact
```

With 14 buses and with 11, the plan is the same. Each route needs 6 buses an hour to carry its peak (the frequency
menu jumps from 4 to 6), and that uses 11 vehicles. Raising R1 to the next menu step, 8 per hour, would fit within 14
buses, but the MILP judged the waiting time saved not worth the extra operating cost. With 9 buses the peak loads cannot
be carried, and the answer is INFEASIBLE, stating that 11 vehicles would be needed.

The minimum fleet for a timetable is a matching problem, solved exactly: vehicles = trips − maximum matching of
compatible trip pairs.

### 7.4 Waiting time and regularity

For passengers arriving at random, the expected wait is

  E[W] = E[H²] / (2 E[H]) = H/2 · (1 + CV²)

where CV is the coefficient of variation of the headways. Irregular service costs time even when the average headway
matches the timetable. The Government SDK's `headway_adherence` measures this from observed departures:

```python
from quflow_smartcity.transport import headway_adherence
for cv in (0.0, 0.3, 0.7):
    print(f"headway 10 min, CV {cv}: E[W] = {expected_wait(10, cv):.2f} min")
import numpy as np
rng = np.random.default_rng(3)
bunched = np.cumsum([600, 120, 1080, 540, 660, 150, 1050, 600]) * 1.0
print(headway_adherence(bunched, 600))
```

*Verified output (executed at build, 0.00s):*

```text
headway 10 min, CV 0.0: E[W] = 5.00 min
headway 10 min, CV 0.3: E[W] = 5.45 min
headway 10 min, CV 0.7: E[W] = 7.45 min
{'mean_headway_s': 600.0, 'cv': 0.5885818306986476, 'average_wait_s': 403.92857142857144, 'scheduled_wait_s': 300.0, 'excess_wait_s': 103.92857142857144, 'bunching_events': 1}
```

The observed series has one bunching event: a bus arriving less than a quarter of a headway behind the one in front.
Even so, the irregular headways (CV ≈ 0.59) make passengers wait about 404 seconds on average instead of the scheduled
300, roughly a third longer.

**Labs:** Use case 7 (labs 301–350) validates GTFS, plans journeys, computes load profiles and required frequencies,
runs the frequency MILP and minimum fleet, and measures waiting time.

## Chapter 8 — Arrivals, coverage, transfers and disruption

### 8.1 Predicted arrivals

A late bus usually recovers part of its delay through timetable slack. A simple, transparent prediction lets the
current delay decay by a recovery factor ρ per stop, with an uncertainty band that widens with distance:

  predicted_k = scheduled_k + delay × ρᵏ,  band = ±1.645 σ √k

```python
from quflow_smartcity.transport import predict_arrivals, stop_coverage, transfer_check, route_disruption
for p in predict_arrivals([4, 9, 15, 22], current_delay_min=6, recovery=0.85):
    print({k: round(v, 2) for k, v in p.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'stop_index': 1, 'scheduled': 4, 'predicted': 9.1, 'low': 8.11, 'high': 10.09}
{'stop_index': 2, 'scheduled': 9, 'predicted': 13.33, 'low': 11.94, 'high': 14.73}
{'stop_index': 3, 'scheduled': 15, 'predicted': 18.68, 'low': 16.98, 'high': 20.39}
{'stop_index': 4, 'scheduled': 22, 'predicted': 25.13, 'low': 23.16, 'high': 27.11}
```

These are FORECASTs. When realtime data is missing, the prediction falls back to the schedule (zero delay), and the
band still widens downstream. The labs test that case.

### 8.2 Stop coverage

The share of the population within walking distance of a stop is a basic accessibility measure. The SDK uses a 400 m
straight-line radius. That is a planning proxy: actual walking routes are longer, so it overstates coverage.

```python
zones = {n: {"location": demo.coords(n), "population": 2000 if n[1] in "01" else 1200} for n in [f"N{r}{c}" for r in range(5) for c in range(5)]}
stops = {s: demo.coords(s) for r in demo.BUS_ROUTES.values() for s in r["stops"]}
cov = stop_coverage(stops, zones, 0.4)
print(f"covered {cov['covered_share']:.1%} of population; uncovered zones (id, km to nearest stop, people): {cov['uncovered']}")
```

*Verified output (executed at build, 0.00s):*

```text
covered 54.7% of population; uncovered zones (id, km to nearest stop, people): [('N00', 0.667, 2000), ('N03', 0.667, 2000), ('N10', 0.667, 2000), ('N11', 0.667, 2000), ('N13', 0.667, 2000), ('N30', 0.667, 1200), ('N31', 0.667, 1200), ('N33', 0.667, 1200), ('N34', 0.667, 1200), ('N40', 1.334, 1200), ('N41', 0.667, 1200)]
```

The uncovered zones are spread across the city:

- parts of the north (N00, N03, N10, N11, N13);
- the south-west (N30, N31, N40, N41);
- the south-east (N33, N34).

Each is at least one block (0.67 km) from the nearest stop, beyond the 400 m radius. Only about 55% of the population
is covered by the two routes. The labs test how much coverage each added stop buys.

### 8.3 Transfers

A timed transfer works only if the connecting departure leaves after the arrival, plus the walking time, plus a
minimum margin:

```python
for arr, dep, walk in ((10, 16, 3), (10, 14, 3)):
    print(transfer_check(arr, dep, walk, 2))
```

*Verified output (executed at build, 0.00s):*

```text
{'feasible': True, 'slack_min': 3, 'statement': 'transfer works'}
{'feasible': False, 'slack_min': 1, 'statement': 'transfer fails: 1.0 min slack < 2 min margin'}
```

### 8.4 Disruption

When road segments close, the SDK finds the bus routes that use them and computes the detour delay on the road
network:

```python
R = demo.road_network()
for closed in ([("N22", "N32")], [("N22", "N23")], [("N20", "N30"), ("N22", "N32"), ("N24", "N34")]):
    d = route_disruption(demo.BUS_ROUTES, R, closed)
    print(f"closed {closed}: {d['affected_routes']} | unaffected {d['unaffected']}")
```

*Verified output (executed at build, 0.01s):*

```text
closed [('N22', 'N32')]: {'R1': {'affected_legs': [('N22', 'N32')], 'extra_min_per_trip': 4.466, 'stops_unreachable': []}} | unaffected ['R2']
closed [('N22', 'N23')]: {'R2': {'affected_legs': [('N23', 'N22')], 'extra_min_per_trip': 3.127, 'stops_unreachable': []}} | unaffected ['R1']
closed [('N20', 'N30'), ('N22', 'N32'), ('N24', 'N34')]: {'R1': {'affected_legs': [('N22', 'N32')], 'extra_min_per_trip': 0.0, 'stops_unreachable': ['N32']}} | unaffected ['R2']
```

The three closures affect the routes differently:

- **Bridge B2:** R1 is diverted via B0 at about +4.5 minutes per trip. R2 does not cross the river and is unaffected.
- **N22–N23:** this arterial link is used by R2, which takes a short detour.
- **All three bridges:** R1's leg across the river becomes impossible. The stop it can no longer reach is listed, and
  passengers there must be told (§5.7).

**Labs:** Use case 8 (labs 351–400) predicts arrivals, maps stop coverage, checks transfers and analyses disruptions.


---

# Part 4 — Module C: waste collection and urban sanitation (§6)

## Chapter 9 — Bins, fill rates and overflow

### 9.1 The bin inventory

Mji has 35 bins:

- 240-litre household bins in the north;
- two bins at each node on the arterial and the industrial row;
- 1,100-litre commercial bins in the industrial south.

Smart sensors are fitted only where they add value, on the arterial and in the industrial zone. §6.6 says not to require
sensors where manual reporting and good routing serve as well.

```python
from collections import Counter
from quflow_smartcity import demo
B = demo.bins()
print(len(B), "bins | by stream", dict(Counter(b["stream"] for b in B)), "| by size", dict(Counter(b["volume_l"] for b in B)), "| with sensors", sum(b["smart"] for b in B))
for b in B[:2] + B[-2:]:
    print({k: b[k] for k in ("id", "node", "volume_l", "fill_l_per_day", "level_share", "stream", "smart")})
```

*Verified output (executed at build, 0.00s):*

```text
35 bins | by stream {'mixed': 25, 'commercial': 10} | by size {240: 25, 1100: 10} | with sensors 20
{'id': 'B000', 'node': 'N00', 'volume_l': 240, 'fill_l_per_day': 34.1, 'level_share': 0.198, 'stream': 'mixed', 'smart': False}
{'id': 'B010', 'node': 'N01', 'volume_l': 240, 'fill_l_per_day': 16.2, 'level_share': 0.059, 'stream': 'mixed', 'smart': False}
{'id': 'B440', 'node': 'N44', 'volume_l': 1100, 'fill_l_per_day': 73.4, 'level_share': 0.568, 'stream': 'commercial', 'smart': True}
{'id': 'B441', 'node': 'N44', 'volume_l': 1100, 'fill_l_per_day': 90.8, 'level_share': 0.108, 'stream': 'commercial', 'smart': True}
```

### 9.2 Estimating a fill rate

From sensor readings of fill level (as a share of volume), the fill rate is the slope of a least-squares line through
the readings **since the last collection**. A fall of more than 10 percentage points between readings marks a
collection. The slope's standard error gives the rate's uncertainty:

  r̂ = Σ (t − t̄)(y − ȳ) / Σ (t − t̄)²,  σ_r = s / √Σ (t − t̄)²

```python
import numpy as np
from quflow_smartcity.waste import fill_rate, overflow_risk, sensor_health, due_bins
days = [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4]
levels = [0.55, 0.66, 0.78, 0.04, 0.15, 0.24, 0.37, 0.46, 0.58]
f = fill_rate(days, levels)
t, y = np.array(days[3:]), np.array(levels[3:])
by_hand = ((t - t.mean()) * (y - y.mean())).sum() / ((t - t.mean()) ** 2).sum()
print({k: round(v, 4) if isinstance(v, float) else v for k, v in f.items()}, "| slope by hand", round(by_hand, 4))
```

*Verified output (executed at build, 1.02s):*

```text
{'rate_per_day': 0.2149, 'rate_sd': 0.0046, 'level_now': 0.5752, 'since_index': 3, 'collections_detected': 1, 'evidence': 'ESTIMATED'} | slope by hand 0.2149
```

The collection at day 1.5 is detected, and the rate is fitted only on the six readings after it: about 0.22 of the bin
per day, so the bin fills in roughly four and a half days.

### 9.3 Overflow probability

If the rate is uncertain, r ~ Normal(r̂, σ_r), the level at the next visit t days ahead is L₀ + r t. The overflow
probability is

  P = 1 − Φ((1 − L₀ − r̂ t) / (σ_r t))

```python
for d_ahead in (1, 2, 3):
    print(f"next visit in {d_ahead} day(s): forecast level {f['level_now'] + f['rate_per_day'] * d_ahead:.2f}, "
          f"P(overflow) {overflow_risk(f['level_now'], f['rate_per_day'], max(f['rate_sd'], 0.03), d_ahead):.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
next visit in 1 day(s): forecast level 0.79, P(overflow) 0.000
next visit in 2 day(s): forecast level 1.00, P(overflow) 0.533
next visit in 3 day(s): forecast level 1.22, P(overflow) 0.993
```

The probability rises steeply once the forecast level approaches 1. The useful decision is to visit before that point,
which is what `due_bins` encodes.

### 9.4 Sensor health and due bins

A sensor can lie. Three signs are checked:

- **stale:** no reading for a long time;
- **stuck:** identical readings, a frozen sensor;
- **implausible jumps:** a rise faster than a bin can be filled, or a fall with no collection recorded.

```python
print(sensor_health([0, 4, 8, 12, 16, 20, 24, 28], [0.2, 0.25, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3], now_h=60))
print(sensor_health([0, 4, 8, 12], [0.2, 0.25, 0.1, 0.9], now_h=14, collections_h=[]))
for horizon in (2, 4, 6):
    due = due_bins(B, horizon)
    print(f"bins reaching 90% within {horizon} days: {len(due)} ({dict(Counter(b['stream'] for b in due))})")
```

*Verified output (executed at build, 0.00s):*

```text
{'healthy': False, 'issues': ['no reading for 32 h (stale)', 'last 6 readings identical (stuck sensor?)']}
{'healthy': False, 'issues': ['level fell at reading 2 with no collection recorded (sensor or record error)']}
bins reaching 90% within 2 days: 1 ({'mixed': 1})
bins reaching 90% within 4 days: 10 ({'mixed': 10})
bins reaching 90% within 6 days: 25 ({'mixed': 22, 'commercial': 3})
```

**Labs:** Use case 9 (labs 401–450) estimates fill rates by hand, computes overflow probabilities, checks sensor
health and finds due bins.

## Chapter 10 — Collection routing, KPIs and sanitation

### 10.1 Routing by stream on the shared engine

Different waste streams are never mixed in one vehicle, so each stream is routed separately. Restricted streams
(hazardous, medical, e-waste) need a licensed handler.

Routes run on the Government SDK's engine:

- the exact VRPTW MILP for up to eight stops, which can be proved OPTIMAL;
- the insertion heuristic beyond that, which is reported as FEASIBLE and never called optimal.

Travel times come from the road network, so a flooded bridge changes the plan. Every route is re-checked by an
independent simulation.

```python
from quflow_smartcity.waste import plan_collection, kpis, cleaning_schedule
from quflow_smartcity.exceptions import ValidationError
R = demo.road_network()
for horizon in (2, 4):
    due = due_bins(B, horizon)
    p = plan_collection(due, R, demo.FACILITIES["waste_depot"], {"mixed": 2, "commercial": 2}, 1200)
    for stream, plan in p["plans"].items():
        print(f"{horizon} days, {stream}: {plan['status']} via {plan.get('method')}, {len(plan.get('routes', []))} route(s), "
              f"{plan.get('total_minutes', 0):.1f} driving min, check {plan.get('check')}")
        for r in plan.get("routes", []):
            print(f"    vehicle {r['vehicle']}: {r['stops']} ({r['load_kg']:.0f} kg, {r['minutes']:.1f} min)")
try:
    plan_collection([{"id": "MED1", "node": "N13", "volume_l": 60, "stream": "medical", "level_share": 1}], R, "N40", {"medical": 1}, 100)
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
2 days, mixed: OPTIMAL via vrptw, 1 route(s), 6.8 driving min, check []
    vehicle 0: ['B211'] (11 kg, 6.8 min)
4 days, mixed: FEASIBLE via vrptw_insertion, 1 route(s), 21.5 driving min, check []
    vehicle 0: ['B201', 'B211', 'B220', 'B241', 'B240', 'B130', 'B040', 'B030', 'B020', 'B320'] (89 kg, 21.5 min)
refused: MED1: medical waste needs a licensed handler and specialised collection
```

The four-day plan has more stops than the exact solver handles, so it switches to the heuristic. Its status reads
FEASIBLE rather than OPTIMAL, because no proof of optimality exists. The independent check confirms that every route
respects capacity and the shift.

### 10.2 Unreachable bins are reported, not dropped

```python
R2 = demo.road_network()
for a, b in (("N20", "N30"), ("N22", "N32"), ("N24", "N34")):
    R2.set_status(a, b, "FLOODED", True, "field team (synthetic)", demo.NOW)
north = [b for b in due_bins(B, 4) if b["node"][1] in "012"]
p = plan_collection(north, R2, demo.FACILITIES["waste_depot"], {"mixed": 2}, 1200)
print(p["plans"]["mixed"])
```

*Verified output (executed at build, 0.01s):*

```text
{'status': 'INFEASIBLE', 'unreachable_bins': ['B020', 'B030', 'B040', 'B130', 'B201', 'B211', 'B220', 'B240', 'B241'], 'statement': 'some bins cannot be reached on current road status'}
```

With every bridge flooded, the southern depot cannot reach the northern bins. The plan says so and lists the bins. A
silent omission would leave those bins uncollected with nobody aware.

### 10.3 Performance indicators

KPIs are measured against the estimated **generated** tonnage, because collected waste is not proof of processed or
recycled waste (§6.9):

```python
k = kpis(scheduled=1200, collected=1130, missed=70, tonnes_collected=410.0, tonnes_generated_est=520.0, cost=2.9e6,
         vehicle_hours_used=610, vehicle_hours_available=800, overflow_reports=14, tonnes_recycled=62.0, tonnes_recovered=25.0)
print({kk: (round(v, 3) if isinstance(v, float) else v) for kk, v in k.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'coverage': 0.942, 'missed_collection_rate': 0.058, 'cost_per_tonne': 7073.171, 'fleet_utilisation': 0.762, 'overflow_reports': 14, 'collection_rate': 0.788, 'recycling_rate': 0.119, 'recovery_rate': 0.167, 'statement': 'rates are against estimated generated tonnage; collected waste is not proof of processed or recycled waste (§6.9)'}
```

The KPIs tell two different stories:

- **Collection** performs well: 94% coverage and 5.8% missed.
- **Circularity** is far weaker: only about 12% of generated waste is recycled, and 79% is collected at all.

Reporting the collection rate alone would hide the recycling gap.

### 10.4 Street cleaning

Each segment has a length and a required number of cleanings per week, and each crew can clean a set distance per
day. The scheduler spreads cleanings over the days without repeating a segment on the same day, and reports anything it
cannot fit:

```python
segs = {f"S{i:02d}": {"km": 1.0 + (i % 4) * 0.8, "per_week": 1 + (i * 3) % 5} for i in range(14)}
for crews in (1, 2):
    c = cleaning_schedule(segs, crews, 8.0)
    print(f"{crews} crew(s): {c['status']}, km/day {[round(x, 1) for x in c['km_per_day']]}, unmet {c['unmet']}")
```

*Verified output (executed at build, 0.00s):*

```text
1 crew(s): PARTIAL, km/day [7.8, 7.8, 7.8, 7.8, 7.8, 7.8, 8.0], unmet ['S01', 'S01', 'S01', 'S07', 'S07', 'S09', 'S09', 'S09', 'S02', 'S02', 'S08', 'S08', 'S04', 'S04', 'S04', 'S10', 'S12', 'S12', 'S05', 'S00']
2 crew(s): FEASIBLE, km/day [12.4, 12.2, 13.2, 12.2, 12.6, 13.4, 14.0], unmet []
```

One crew cannot meet the required frequencies. The schedule is PARTIAL and lists the cleanings left undone, so the
manager can decide which to drop or how many crews to add. Two crews cover everything.

### 10.5 Circularity, reused

The Environment & Climate SDK's recovery-network MILP and material ledger handle where collected material goes and
what is actually recycled. Smart Cities calls them, with exception types translated, instead of duplicating them:

```python
from quflow_smartcity.waste import design_recovery_network
from quflow_environment import demo as env_demo
W = env_demo.waste_network()
for obj in ("cost", "recovery"):
    r = design_recovery_network(objective=obj, **W)
    print(f"{obj}: open {r['open']}, cost {r['cost']:,.0f}, recovered {r['recovered_t']:.0f} t, emissions {r['emissions_kg']:,.0f} kg CO2e")
```

*Verified output (executed at build, 0.04s):*

```text
cost: open [], cost 31,500, recovered 0 t, emissions 540,000 kg CO2e
recovery: open ['compost', 'mrf_north'], cost 96,230, recovered 530 t, emissions 222,896 kg CO2e
```

**Labs:** Use case 10 (labs 451–500) routes waste streams, handles closures and restricted streams, computes KPIs,
schedules cleaning and links to recovery networks.


---

# Part 5 — Module D: urban energy distribution and smart grids (§7)

## Chapter 11 — Grid, outages and load forecasting

### 11.1 An intelligence layer, not a control system

Distribution utilities run their networks through SCADA and advanced distribution management systems, with
protection schemes designed by engineers. §7.1 is explicit: QUFlow integrates with those systems, read-only by
default, and never replaces them. Switching, isolation, protection and dispatch are refused:

```python
from quflow_smartcity import demo
from quflow_smartcity.energy import Grid, control_action, transformer_loading, forecast_load
from quflow_smartcity.exceptions import OperationalControlRefused, ValidationError
try:
    control_action("isolate", "F3")
except OperationalControlRefused as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: QUFlow does not perform 'isolate' on F3; submit a recommendation to the utility's control room
```

### 11.2 The radial grid model and outages

Mji's grid is radial:

- two substations;
- each substation supplies two feeders;
- each feeder serves a set of transformers at street nodes.

Critical facilities record their backup duration:

| Facility | Backup |
|---|---|
| Hospital | 12 h generator |
| Water pumps | 2 h |
| Fire station | 8 h |
| Dispatch centre | 24 h |
| Signals at N22 | none |

An outage at a substation, feeder or transformer is propagated to the nodes without supply. Each critical facility on
those nodes is classified as ON BACKUP, BACKUP EXHAUSTED or NO BACKUP for the outage's duration. A topology error, such
as a node fed by two radial feeders, is refused rather than modelled wrongly.

```python
import copy
g = demo.grid()
G = Grid(g)
print({f: (d["substation"], d["capacity_kw"], d["nodes"]) for f, d in g["feeders"].items()})
for el, h in (("F3", 1.5), ("F3", 4), ("SS_A", 14)):
    o = G.outage(el, h)
    print(f"{el} out {h} h: {len(o['nodes_without_supply'])} nodes; critical {({k: v['state'] for k, v in o['critical'].items()})}")
bad = copy.deepcopy(g); bad["feeders"]["F4"]["nodes"].append("N31")
try:
    Grid(bad)
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'F1': ('SS_A', 4000, ['N00', 'N01', 'N02', 'N10', 'N11', 'N12']), 'F2': ('SS_A', 4000, ['N03', 'N04', 'N13', 'N14', 'N20', 'N21', 'N22', 'N23', 'N24']), 'F3': ('SS_B', 5000, ['N30', 'N31', 'N32', 'N40', 'N41']), 'F4': ('SS_B', 5000, ['N33', 'N34', 'N42', 'N43', 'N44'])}
F3 out 1.5 h: 5 nodes; critical {'water_pumps': 'ON BACKUP', 'fire_station': 'ON BACKUP'}
F3 out 4 h: 5 nodes; critical {'water_pumps': 'BACKUP EXHAUSTED after 2.0 h', 'fire_station': 'ON BACKUP'}
SS_A out 14 h: 15 nodes; critical {'hospital': 'BACKUP EXHAUSTED after 12.0 h', 'signals_N22': 'NO BACKUP', 'dispatch_centre': 'ON BACKUP'}
refused: nodes ['N31'] are on two feeders in a radial model (incorrect topology or a meshed section)
```

The outage model and the dependency engine (Chapter 3) give the same answers for the same backups. That is by design:
the city's dependency graph is built from this grid.

### 11.3 Transformer loading

Loading = kW / (kVA rating × power factor). Above 100% a transformer is overloaded, and above 80% it is in warning.

Readings that are physically impossible (negative, or more than three times the rating) are **rejected** as meter
errors. They are never averaged into the analysis.

```python
import numpy as np
rng = np.random.default_rng(5)
readings = {t: float(rng.uniform(150, 400)) for t in list(g["transformers"])[:8]}
readings["T_N02"] = 420.0; readings["T_N03"] = -12.0; readings["T_N04"] = 2500.0
tl = transformer_loading(readings, g["transformers"])
print({t: v for t, v in tl["transformers"].items()}, "\noverloaded:", tl["overloaded"], "\nrejected:", tl["rejected_readings"])
```

*Verified output (executed at build, 0.00s):*

```text
{'T_N00': {'loading': 0.9757, 'state': 'WARNING'}, 'T_N01': {'loading': 0.9777, 'state': 'WARNING'}, 'T_N02': {'loading': 1.1667, 'state': 'OVERLOAD'}, 'T_N10': {'loading': 0.6151, 'state': 'OK'}, 'T_N11': {'loading': 0.4541, 'state': 'OK'}, 'T_N12': {'loading': 0.6829, 'state': 'OK'}} 
overloaded: ['T_N02'] 
rejected: {'T_N03': '-12.0 kW is outside physical bounds for a 400 kVA unit (meter error?)', 'T_N04': '2500.0 kW is outside physical bounds for a 400 kVA unit (meter error?)'}
```

### 11.4 Load forecasting with baselines and weather

Electricity demand follows the hour of day, the day of the week and the temperature (cooling load). The SDK compares
two baselines with a regression:

- **baselines:** the same hour last week, and the mean profile for that hour and day type;
- **regression:** load on hour-of-day indicators, a weekend flag and cooling degrees above 26 °C.

The regression is adopted only if it beats the best baseline by 5% on held-out data. The weather sensitivity is
reported with a 95% interval either way.

```python
lp = demo.load_profile()
f = forecast_load(lp["load_kw"], lp["temp_c"], lp["hod"], lp["dow"])
print({k: round(v, 1) for k, v in f["mae_kw"].items()}, "| adopted:", f["adopted"])
s = f["weather_sensitivity_kw_per_c"]
print(f"weather sensitivity {s['estimate']:.0f} kW/°C (95% {s['low']:.0f}–{s['high']:.0f}); the synthetic data was generated with 180 kW/°C")
print(f"peak forecast {f['peak_forecast_kw']:,.0f} kW; {f['evidence']}")
```

*Verified output (executed at build, 0.01s):*

```text
{'same_hour_last_week': 314.3, 'mean_profile': 254.2, 'regression': 246.1} | adopted: mean_profile
weather sensitivity 175 kW/°C (95% 139–211); the synthetic data was generated with 180 kW/°C
peak forecast 14,024 kW; FORECAST
```

Two results need careful reading:

- **The forecast.** The regression is slightly better than the mean profile, but by less than the required 5%, so the
  baseline is used.
- **The sensitivity.** The regression still estimates how strongly load responds to heat, and its interval contains
  the true value used to generate the data.

A model can be useful for **explanation**, here quantifying weather sensitivity for planning, even when it is not
adopted for **forecasting**.

**Labs:** Use case 11 (labs 501–550) models radial outages, computes transformer loading, rejects bad readings and
compares load forecasts with baselines.

## Chapter 12 — EV charging, storage and streetlights

### 12.1 EV charging under a transformer limit

Six fleet vehicles plug in between 18:00 and 20:00 and must leave at midnight with the energy they need. The LP
schedules charging power p_{v,t} under four rules:

- each vehicle receives its energy before departure, allowing for charger efficiency;
- no charger exceeds its power;
- in every hour, charging plus base load stays within the transformer's limit;
- the objective is the lowest tariff cost.

If not every vehicle can be served, the answer is INFEASIBLE with the conflicting constraints. The operator decides who
gets less; the optimiser never short-changes a vehicle silently.

```python
from quflow_smartcity.energy import schedule_ev, schedule_battery, streetlight_plan, streetlight_faults
tariff = [0.08] * 6 + [0.15] * 11 + [0.30] * 5 + [0.08] * 2
veh = {f"V{i}": {"arrive": 18 + i % 3, "depart": 24, "need_kwh": 25 + 5 * i} for i in range(6)}
ev = schedule_ev(veh, tariff, 400, [250.0] * 24)
print(ev["status"], f"cost {ev['cost']:.2f} vs {ev['cost_if_charging_on_arrival']:.2f} if charged on arrival; peak {ev['peak_kw']:.0f} kW")
for v, sch in ev["schedule"].items():
    print(f"  {v}: kW by hour 18–23 {sch[18:24]}")
for kw in (300, 270):
    tight = schedule_ev(veh, tariff, kw, [250.0] * 24)
    print(f"with a {kw} kW transformer (headroom {kw - 250} kW):", tight["status"], f"cost {tight['cost']:.2f}" if tight.get("cost") else "|", tight.get("statement") or "")
```

*Verified output (executed at build, 0.07s):*

```text
OPTIMAL cost 22.92 vs 71.09 if charged on arrival; peak 382 kW
  V0: kW by hour 18–23 [0.0, 0.0, 0.0, 0.0, 5.174, 22.0]
  V1: kW by hour 18–23 [0.0, 0.0, 0.0, 0.0, 10.609, 22.0]
  V2: kW by hour 18–23 [0.0, 0.0, 0.0, 0.0, 16.043, 22.0]
  V3: kW by hour 18–23 [0.0, 0.0, 0.0, 0.0, 21.478, 22.0]
  V4: kW by hour 18–23 [0.0, 0.0, 0.0, 4.913, 22.0, 22.0]
  V5: kW by hour 18–23 [0.0, 0.0, 0.0, 10.348, 22.0, 22.0]
with a 300 kW transformer (headroom 50 kW): OPTIMAL cost 51.37 
with a 270 kW transformer (headroom 20 kW): INFEASIBLE | not every vehicle can be charged within the transformer limit; the operator decides priorities
```

The cheapest plan pushes charging into the 22:00–24:00 low tariff. V0–V3 charge only there. V4 and V5 need more energy
than a 22 kW charger can deliver in two hours, so they must start in the 21:00 peak-tariff hour. Here the charger's
power is the limit, not the transformer: during the cheap hours the fleet draws at most 132 kW, within the 150 kW of
headroom.

The fleet needs about 245 kWh from the grid in total, after charger losses:

- **300 kW transformer:** 250 kW of base load leaves 50 kW of headroom. Over six hours that is 300 kWh, so the
  schedule still works, but it spreads into expensive hours.
- **270 kW transformer:** 20 kW of headroom gives only 120 kWh over six hours. Not every vehicle can be charged by
  midnight, and the operator must decide who gets less.

### 12.2 Battery peak shaving

A battery can charge off-peak and discharge at the peak. The LP minimises the peak of load − discharge + charge,
subject to the state of charge, the power limits, round-trip efficiency and a cyclic end condition. The end condition
stops the battery from simply emptying itself on day one.

```python
evening = [400, 380, 360, 350, 360, 420, 600, 800, 900, 850, 780, 700, 650, 640, 660, 700, 820, 950, 1000, 900, 760, 600, 500, 450]
```

```python
evening = [400, 380, 360, 350, 360, 420, 600, 800, 900, 850, 780, 700, 650, 640, 660, 700, 820, 950, 1000, 900, 760, 600, 500, 450]
for power, energy in ((200, 600), (200, 1200), (400, 1200)):
    b = schedule_battery(evening, power, energy)
    print(f"{power} kW / {energy} kWh: peak {b['peak_before_kw']:.0f} → {b['peak_after_kw']:.0f} kW")
```

*Verified output (executed at build, 0.04s):*

```text
200 kW / 600 kWh: peak 1000 → 800 kW
200 kW / 1200 kWh: peak 1000 → 800 kW
400 kW / 1200 kWh: peak 1000 → 716 kW
```

A bigger battery shaves more, until either its power or its energy limits the result:

- **Doubling the energy** at 200 kW changes nothing (both give an 800 kW peak), so power was the binding limit.
- **Doubling the power** to 400 kW lowers the peak to 716 kW. There the 1,200 kWh of energy binds: the evening peak
  is too long to shave further. Cost and degradation decide the right size; the LP shows what each size
buys.

### 12.3 Streetlights

Dimming saves energy in the small hours. Each lamp's lighting class sets a minimum share of design output, and the plan
never dims below it. The class minimums in the SDK are illustrative; the applicable lighting standard governs.

Fault detection compares measured power with what the schedule expects:

- day burners draw power while scheduled off;
- dead lamps draw nothing;
- drifting lamps draw far more or less than expected.

```python
from quflow_smartcity.energy import LIGHTING_CLASS_MIN
lamps = {f"L{i:02d}": {"watts": 120 if i < 10 else 80, "class": ["M2", "M3", "P3"][i % 3]} for i in range(30)}
night = list(range(18, 24)) + list(range(0, 6))
for level in (0.6, 0.4, 0.2):
    p = streetlight_plan(lamps, night, [0, 1, 2, 3, 4], level)
    print(f"dim to {level:.0%}: saves {p['saving_share']:.1%}; held at class minimum: {len(p['held_at_class_minimum'])} lamps")
print("class minimums:", LIGHTING_CLASS_MIN)
print(streetlight_faults({"L00": 0.0, "L01": 118.0, "L02": 55.0, "L03": 30.0}, {"L00": 120.0, "L01": 120.0, "L02": 120.0, "L03": 0.0}))
```

*Verified output (executed at build, 0.00s):*

```text
dim to 60%: saves 14.5%; held at class minimum: 10 lamps
dim to 40%: saves 18.6%; held at class minimum: 20 lamps
dim to 20%: saves 20.0%; held at class minimum: 30 lamps
class minimums: {'M1': 1.0, 'M2': 0.75, 'M3': 0.5, 'P1': 0.6, 'P2': 0.4, 'P3': 0.3}
[{'lamp': 'L00', 'issue': 'no power drawn (lamp or supply failure)'}, {'lamp': 'L02', 'issue': 'draws 55 W against 120 W expected'}, {'lamp': 'L03', 'issue': 'drawing power while scheduled off (day burner)'}]
```

Dimming further saves less and less: once a lamp reaches its class minimum, deeper dimming changes nothing for it. The
held-at-minimum count shows how much of the requested dimming the safety rules prevented.

**Labs:** Use case 12 (labs 551–600) builds EV charging and battery LPs, finds infeasible charging, plans dimming
within class minimums and detects lamp faults.


---

# Part 6 — Module E: emergency services and urban resilience (§8)

## Chapter 13 — Response routing, unit recommendation and coverage

### 13.1 Decision support, never dispatch

The platform must never replace authorised incident commanders or become an automated dispatch authority (§8.1). It
must also never let a score decide the value of human life (§8.5). The SDK therefore does three things only:

- it **ranks resources** by estimated travel time;
- it **ranks incidents** by authorised severity;
- it **shows its evidence**.

Dispatchers and commanders decide.

```python
from quflow_smartcity import demo
from quflow_smartcity.guardrails import no_life_valuation
from quflow_smartcity.exceptions import GuardrailViolation
try:
    no_life_valuation("patients")
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: ranking people for emergency assistance is refused; QUFlow ranks resources by travel time and incidents by authorised severity, and the commander decides (§8.5)
```

### 13.2 Travel times with evidence

Every route is computed on the evidence-carrying road network. A route is **confirmed passable** only if, at the stated
time, every segment is verified OPEN and was observed within the network's freshness limit (6 hours). Otherwise the
route is still returned, with a statement of what is not confirmed:

```python
from quflow_smartcity.emergency import Resource, ResourceRegistry, recommend_units, travel_times, coverage
R = demo.road_network()
tt = travel_times(R, {"AMB1": "N01", "AMB3": "N31"}, {"INC-A": "N42", "INC-B": "N13"}, now=demo.NOW)
for k, v in tt["minutes"].items():
    print(k, f"{v:.2f} min |", tt["evidence"][k])
late = travel_times(R, {"AMB3": "N31"}, {"INC-A": "N42"}, now="2027-03-15T16:30:00Z")
print("8.5 h later:", late["evidence"])
```

*Verified output (executed at build, 0.01s):*

```text
('AMB1', 'INC-A') 6.06 min | passable on verified, current information (not a safety guarantee; conditions can change)
('AMB1', 'INC-B') 4.02 min | passable on verified, current information (not a safety guarantee; conditions can change)
('AMB3', 'INC-A') 2.68 min | passable on verified, current information (not a safety guarantee; conditions can change)
('AMB3', 'INC-B') 4.72 min | passable on verified, current information (not a safety guarantee; conditions can change)
8.5 h later: {('AMB3', 'INC-A'): 'route status NOT confirmed: stale: N31-N32 (observed 8.5 h ago), N32-N42 (observed 8.5 h ago)'}
```

The bug this guards against was found while building the SDK. Without the current time, no route could ever be
confirmed, because every status looked stale. A regression test now checks both a fresh and a stale time.

### 13.3 Recommending units

```python
reg = ResourceRegistry()
loc = {}
for rid, node, cap, status in (("AMB1", "N01", "ALS", "AVAILABLE"), ("AMB2", "N01", "BLS", "AVAILABLE"), ("AMB3", "N31", "ALS", "AVAILABLE"),
                               ("AMB4", "N43", "ALS", "OUT_OF_SERVICE"), ("FE1", "N31", "fire_engine", "AVAILABLE")):
    reg.add(Resource(rid, "ambulance" if rid.startswith("AMB") else "fire_engine", cap, "city", "city EMS (synthetic)", status=status))
    loc[rid] = node
for node in ("N42", "N13"):
    r = recommend_units(R, reg, loc, node, "ALS", demo.NOW[:10], now=demo.NOW)
    print(node, [(x["resource"], round(x["minutes"], 2), x["confirmed_passable"]) for x in r["recommendations"]], "| excluded", r["excluded_unavailable_or_expired"])
print(r["decision_status"], "|", r["ranking"])
```

*Verified output (executed at build, 0.00s):*

```text
N42 [('AMB3', 2.68, True), ('AMB1', 6.06, True)] | excluded ['AMB4']
N13 [('AMB1', 4.02, True), ('AMB3', 4.72, True)] | excluded ['AMB4']
DECISION SUPPORT: the dispatcher or incident commander assigns units | by estimated travel time only
```

AMB4 sits nearest to N42, but it is out of service, so it is excluded and listed. An unavailable unit is never quietly
ranked first.

### 13.4 Coverage within a response standard

Coverage is the share of the city reachable from the stations within a response standard. Comparing coverage before and
after a closure measures what the closure costs in resilience:

```python
stations = [demo.FACILITIES["fire_station"], demo.FACILITIES["ambulance_base"]]
for std in (3, 4, 6):
    c = coverage(R, stations, std)
    print(f"{std} min: covered {c['covered_share']:.0%}, outside {c['outside_standard']}, worst {c['worst_minutes']:.2f} min")
R2 = demo.road_network()
R2.set_status("N22", "N32", "FLOODED", True, "field team (synthetic)", demo.NOW)
c2 = coverage(R2, stations, 4)
print(f"B2 flooded, 4 min: covered {c2['covered_share']:.0%}, newly outside {sorted(set(c2['outside_standard']) - set(coverage(R, stations, 4)['outside_standard']))}")
```

*Verified output (executed at build, 0.01s):*

```text
3 min: covered 68%, outside ['N04', 'N13', 'N14', 'N23', 'N24', 'N34', 'N43', 'N44'], worst 5.36 min
4 min: covered 72%, outside ['N04', 'N13', 'N14', 'N24', 'N34', 'N43', 'N44'], worst 5.36 min
6 min: covered 100%, outside [], worst 5.36 min
B2 flooded, 4 min: covered 68%, newly outside ['N23']
```

**Labs:** Use case 13 (labs 601–650) computes travel times with evidence, ranks units, and measures coverage under
different standards and closures.

## Chapter 14 — Evacuation, command, allocation and offline work

### 14.1 Evacuation

Each affected node is assigned to the nearest shelters with spare capacity, largest groups first, along passable
routes. People who cannot be placed are reported. The plan is a greedy heuristic, labelled FEASIBLE, for the
evacuation commander:

```python
from quflow_smartcity.emergency import evacuation_plan, Command, allocate, Incident, FieldSync
R3 = demo.road_network()
R3.set_status("N22", "N32", "FLOODED", True, "field team (synthetic)", demo.NOW)
for shelters in ({"N11": 300, "N43": 150, "N02": 200}, {"N11": 300, "N43": 150}):
    ev = evacuation_plan(R3, {"N32": 350, "N33": 200, "N42": 120}, shelters, now=demo.NOW)
    print(ev["status"], "| unassigned", ev["unassigned"], "| remaining", ev["shelter_remaining"])
    for n, legs in ev["assignments"].items():
        print(f"   {n}: " + "; ".join(f"{l['people']} → {l['shelter']} ({l['minutes']:.1f} min)" for l in legs))
```

*Verified output (executed at build, 0.00s):*

```text
PARTIAL | unassigned [('N42', 20)] | remaining {'N11': 0, 'N43': 0, 'N02': 0}
   N32: 150 → N43 (2.7 min); 200 → N11 (6.1 min)
   N33: 100 → N11 (6.5 min); 100 → N02 (7.0 min)
   N42: 100 → N02 (9.6 min)
PARTIAL | unassigned [('N33', 100), ('N42', 120)] | remaining {'N11': 0, 'N43': 0}
   N32: 150 → N43 (2.7 min); 200 → N11 (6.1 min)
   N33: 100 → N11 (6.5 min)
   N42:
```

The three shelters hold 650 people, but 670 must move, so 20 people at N42 are reported unassigned rather than
squeezed in. Without the northern school shelter (N02), 220 people have no place.

Two features of the result are worth noting:

- **Largest groups first.** N32 is served first, starting with the nearest shelter, N43, on the same southern side of
  the river.
- **Long routes.** With bridge B2 flooded, the routes north take 6–10 minutes.

The commander decides whether to open another shelter, phase the evacuation or shelter some people in place.

### 14.2 Command authority

One incident commander at a time. Another agency cannot take command of an incident without a recorded transfer, with
a reason:

```python
from quflow_smartcity.exceptions import AuthorityConflict
cmd = Command()
cmd.assume("INC-0007", "Chief Achieng", "fire and rescue")
try:
    cmd.assume("INC-0007", "Inspector Otieno", "police")
except AuthorityConflict as e:
    print("refused:", e)
cmd.transfer("INC-0007", "Chief Achieng", "Commander Wafula", "county disaster management", "incident escalated to a county-level flood response")
print(cmd.commander["INC-0007"], "|", [x["event"] for x in cmd.log])
```

*Verified output (executed at build, 0.00s):*

```text
refused: INC-0007 is commanded by Chief Achieng (fire and rescue); a transfer of command must be recorded first
('Commander Wafula', 'county disaster management') | ['command assumed', 'command transferred: incident escalated to a county-level flood response']
```

### 14.3 From events to incidents, and allocation across incidents

An urban event becomes an emergency incident only once it is verified. `incident_from_event` maps:

- the urban severity scale (minor … critical) onto the incident scale (1-LOW … 4-SEVERE);
- the event type onto an incident category.

It refuses unverified events.

When several incidents compete for units, the Government SDK's allocation MILP assigns resources by authorised
severity, travel time and capability. It enforces:

- no unit in two places;
- reserves kept in each area;
- existing deployments retained;
- **unverified incidents excluded** unless the commander instructs otherwise.

Travel times come from the urban road network:

```python
from quflow_smartcity.core import EventProcessor
from quflow_smartcity.emergency import incident_from_event
P = EventProcessor()
fire = P.ingest("fire", demo.coords("N42"), "operator_system", demo.NOW, reporter="alarm-panel-42")
crash = P.ingest("road_closure", demo.coords("N13"), "field_team", demo.NOW, reporter="patrol-7")
rumour = P.ingest("emergency_incident", demo.coords("N04"), "social_media", demo.NOW, reporter="post-991")
for ev, sev in ((fire, "major"), (crash, "moderate")):
    P.verify(ev.id, "duty officer K", "duty_officer", True)
    P.set_severity(ev.id, sev, "duty officer K", "duty_officer")
try:
    incident_from_event(rumour)
except GuardrailViolation as e:
    print("refused:", e)
incs = [incident_from_event(fire, "INC-1"), incident_from_event(crash, "INC-2")]
from quflow_government.emergency import Incident
incs.append(Incident("INC-3", "PUBLIC_HEALTH", rumour.location, demo.NOW[:19], verified=False))
print([(i.id, i.category, i.severity, i.verified) for i in incs])
nodes = {"INC-1": "N42", "INC-2": "N13", "INC-3": "N04"}
tm = travel_times(R, loc, nodes, now=demo.NOW)["minutes"]
a = allocate(incs, reg, tm, demo.NOW[:10], {"INC-1": {"fire_engine": 1, "ALS": 1}, "INC-2": {"ALS": 1}, "INC-3": {"BLS": 1}})
print(a["status"], "| assignments", a["assignments"], "| ETA", {k: round(v, 2) for k, v in a["eta_min"].items()}, "| unfilled", a["unfilled"])
print("warnings:", a["warnings"])
print(a["decision_status"])
```

*Verified output (executed at build, 0.03s):*

```text
refused: EV-00003 is UNVERIFIED: only verified events become incidents (§3.8)
[('INC-1', 'INDUSTRIAL', '3-HIGH', True), ('INC-2', 'TRANSPORT_ACCIDENT', '2-MODERATE', True), ('INC-3', 'PUBLIC_HEALTH', None, False)]
OPTIMAL | assignments {'AMB1': 'INC-2', 'AMB3': 'INC-1', 'FE1': 'INC-1'} | ETA {'AMB1': 4.02, 'AMB3': 2.68, 'FE1': 2.68} | unfilled {}
warnings: ["INC-3 is UNVERIFIED and was not allocated resources (pass include_unverified=True only on the commander's instruction)"]
RECOMMENDATION_FOR_COMMANDER
```

The verified fire is filled first, because its authorised severity is higher. It gets the fire engine and the nearer
ALS ambulance.

The social-media report receives nothing and is named in a warning. Only the commander can override that, by passing
`include_unverified=True`.

### 14.4 Offline field work

Field teams lose connectivity. The Government SDK's `FieldSync` keeps a version vector per record field. When two
devices change the same field without seeing each other's change, the result is a conflict for a person to resolve,
never a silent overwrite:

```python
S = FieldSync()
S.push("tablet-A", "INC-1", {"status": "on scene", "casualties": 2}, {})
rec, versions = S.pull("INC-1")
S.push("tablet-A", "INC-1", {"status": "transporting"}, versions)
r = S.push("tablet-B", "INC-1", {"status": "cleared"}, versions)
print("tablet-B (offline since the first pull):", r, "| record", S.pull("INC-1")[0])
S.resolve(len(S.conflicts) - 1, "transporting", "dispatcher J")
print("after review:", S.pull("INC-1")[0], "|", S.conflicts[-1]["status"])
```

*Verified output (executed at build, 0.00s):*

```text
tablet-B (offline since the first pull): {'applied': [], 'conflicts': ['status']} | record {'status': 'transporting', 'casualties': 2}
after review: {'status': 'transporting', 'casualties': 2} | RESOLVED
```

**Labs:** Use case 14 (labs 651–700) plans evacuations, exercises command transfers, allocates resources across
incidents and resolves offline conflicts.


---

# Part 7 — Module F: urban infrastructure planning and digital twins (§9)

## Chapter 15 — Assets, inspections and digital twins

### 15.1 The asset registry and inspection intervals

Mji's synthetic asset register holds three bridges, the water pumps, a drainage culvert, two substations and a school.
Each asset's condition comes from its latest inspection, on the 1 (very good) … 5 (very poor) scale used by the
Government SDK. Poorer condition means more frequent inspection:

| Condition | Interval |
|---|---|
| 1–2 | 24 months |
| 3 | 12 months |
| 4 | 6 months |
| 5 | 3 months |

```python
from quflow_smartcity import demo
from quflow_smartcity.infrastructure import inspection_schedule, reconcile_ids, DigitalTwin, INSPECTION_MONTHS
A = demo.infrastructure_assets()
for a in A:
    print({k: a[k] for k in ("id", "kind", "node", "age", "condition", "replacement_cost", "criticality")})
last = {"B0": "2026-03-01", "B2": "2026-10-01", "B4": "2025-01-10", "PUMPS": "2026-12-01", "DRAIN_N2": "2026-11-20", "SS_A": "2026-06-01", "SS_B": "2025-04-01"}
s = inspection_schedule(A, last, demo.NOW[:10])
for r in s["schedule"]:
    print(f"  {r['asset']:<9} every {r['interval_months']:>2} months, due {r['due']}, overdue {r['overdue_days']} days")
print("overdue:", s["overdue"], "| never inspected:", s["never_inspected"])
```

*Verified output (executed at build, 0.00s):*

```text
{'id': 'B0', 'kind': 'BRIDGE', 'node': 'N20', 'age': 38, 'condition': 3, 'replacement_cost': 900000000.0, 'criticality': 0.7}
{'id': 'B2', 'kind': 'BRIDGE', 'node': 'N22', 'age': 52, 'condition': 4, 'replacement_cost': 1200000000.0, 'criticality': 1.0}
{'id': 'B4', 'kind': 'BRIDGE', 'node': 'N24', 'age': 21, 'condition': 2, 'replacement_cost': 800000000.0, 'criticality': 0.7}
{'id': 'PUMPS', 'kind': 'WATER_PUMPING_STATION', 'node': 'N32', 'age': 27, 'condition': 3, 'replacement_cost': 300000000.0, 'criticality': 1.0}
{'id': 'DRAIN_N2', 'kind': 'DRAINAGE', 'node': 'N22', 'age': 44, 'condition': 5, 'replacement_cost': 150000000.0, 'criticality': 0.8}
{'id': 'SS_A', 'kind': 'ELECTRICITY_INFRASTRUCTURE', 'node': 'N11', 'age': 30, 'condition': 3, 'replacement_cost': 600000000.0, 'criticality': 1.0}
{'id': 'SS_B', 'kind': 'ELECTRICITY_INFRASTRUCTURE', 'node': 'N41', 'age': 12, 'condition': 1, 'replacement_cost': 700000000.0, 'criticality': 1.0}
{'id': 'SCHOOL_S', 'kind': 'SCHOOL', 'node': 'N43', 'age': 60, 'condition': 4, 'replacement_cost': 250000000.0, 'criticality': 0.5}
  B4        every 24 months, due 2027-01-10, overdue 64 days
  DRAIN_N2  every  3 months, due 2027-02-19, overdue 24 days
  B0        every 12 months, due 2027-03-01, overdue 14 days
  SS_B      every 24 months, due 2027-04-01, overdue 0 days
  B2        every  6 months, due 2027-04-02, overdue 0 days
  SS_A      every 12 months, due 2027-06-01, overdue 0 days
  PUMPS     every 12 months, due 2027-12-01, overdue 0 days
overdue: ['B0', 'B4', 'DRAIN_N2'] | never inspected: ['SCHOOL_S']
```

Three assets are overdue:

- **The drainage culvert (condition 5)** was inspected in November. On a 3-month cycle it was already due in February.
- **B0** is two weeks overdue.
- **B4** is in good condition but was last inspected more than two years ago.

The school has no inspection record at all. It is listed, not ignored.

### 15.2 GIS, BIM and the registry must agree

The same asset appears in the asset registry, the GIS and often a BIM/IFC model. `reconcile_ids` checks three things:

- assets missing from any source;
- GIS and BIM locations that disagree by more than 50 m;
- identifiers that differ only in case or separators (B-2, b2, B_2), which usually means the same asset recorded twice.

```python
gis = {a["id"]: demo.coords(a["node"]) for a in A}
bim = {**{k: v for k, v in gis.items() if k not in ("SCHOOL_S",)}, "B2": (gis["B2"][0] + 0.0015, gis["B2"][1]), "b-0": gis["B0"]}
r = reconcile_ids({a["id"]: a for a in A}, gis, bim)
print("missing:", r["missing"]); print("location mismatch:", r["location_mismatch"]); print("inconsistent ids:", r["inconsistent_identifiers"], "| consistent:", r["consistent"])
```

*Verified output (executed at build, 0.00s):*

```text
missing: {'registry': ['b-0'], 'gis': ['b-0'], 'bim': ['SCHOOL_S']}
location mismatch: [{'asset': 'B2', 'gis_vs_bim_km': 0.1668}]
inconsistent ids: [['B0', 'b-0']] | consistent: False
```

Each finding implies a different fix:

- B2's BIM model is placed about 170 m from its GIS position. Someone must re-survey or re-georeference it.
- "b-0" in the BIM is probably B0 recorded under another identifier.
- The school has no BIM model.

None of this is fixed automatically, because each fix needs someone who knows which source is right.

### 15.3 What makes a digital twin

§9.4 says a digital twin must state:

- what it represents;
- its update frequency;
- its assumptions;
- its operational purpose;
- its validation status.

It also warns not to confuse a 3D visualisation with a validated operational twin. `DigitalTwin` refuses an incomplete
definition. Its `assess` method reports:

- **Kind:** a twin without operational data feeds is a *visualisation only*.
- **Stale feeds:** a feed silent for more than twice its update interval.
- **Validation expiry:** validation lapses after a set period.
- **Fitness for use:** fit for operational use only when operational, validated and fresh.

```python
from quflow_smartcity.exceptions import ValidationError
twins = [DigitalTwin("corridor", "arterial N20–N24 and bridges", "closure and flood impact analysis", 1.0, ["BPR link model", "static OD"],
                     "VALIDATED_FOR_PURPOSE", "2026-06-01", feeds={"traffic": "2027-03-15T07:30:00Z", "bridge_sensors": "2027-03-15T07:45:00Z"}),
         DigitalTwin("corridor_stale", "arterial N20–N24 and bridges", "closure and flood impact analysis", 1.0, ["BPR link model"],
                     "VALIDATED_FOR_PURPOSE", "2026-06-01", feeds={"traffic": "2027-03-15T07:30:00Z", "bridge_sensors": "2027-03-14T20:00:00Z"}),
         DigitalTwin("pumps_old_validation", "water pumping station", "maintenance planning", 24.0, ["manufacturer curves"],
                     "VALIDATED_FOR_PURPOSE", "2025-09-01", feeds={"scada": "2027-03-15T06:00:00Z"}),
         DigitalTwin("city_3d", "3D city model", "public engagement", 720.0, ["2024 photogrammetry"], "UNVALIDATED", operational_data=False)]
for t in twins:
    a = t.assess(demo.NOW)
    print(f"  {a['twin']:<21} {a['kind'][:18]:<18} validation {a['validation']:<21} stale {a['stale_feeds_h']} → fit for operational use: {a['fit_for_operational_use']}")
try:
    DigitalTwin("vague", "the city", "", 1.0, [])
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  corridor              OPERATIONAL TWIN   validation VALIDATED_FOR_PURPOSE stale {} → fit for operational use: True
  corridor_stale        OPERATIONAL TWIN   validation VALIDATED_FOR_PURPOSE stale {'bridge_sensors': 12.0} → fit for operational use: False
  pumps_old_validation  OPERATIONAL TWIN   validation VALIDATION_EXPIRED    stale {} → fit for operational use: False
  city_3d               VISUALISATION ONLY validation UNVALIDATED           stale {} → fit for operational use: False
refused: vague: a digital twin must state what it represents, its purpose, update frequency and assumptions (missing: ['purpose'])
```

Only the first twin is fit for operational use. The second has a bridge-sensor feed silent for 12 hours. The third
was validated more than a year ago, and its validation has lapsed. The 3D city model is a useful engagement tool, but it
is not an operational twin, and the SDK does not let anyone call it one.

**Labs:** Use case 15 (labs 701–750) builds inspection schedules, reconciles GIS/BIM/registry identifiers and assesses
digital twins.

## Chapter 16 — Risk, renewal and urban growth

### 16.1 Failure risk and renewal (reused)

The Government SDK supplies the lifecycle models:

- **Weibull survival:** S(t) = exp(−(t/λ)ᵏ). The conditional failure probability within a horizon h is
  1 − S(age + h)/S(age).
- **Condition factor:** documented and applied, because inspected condition carries information the age model lacks.
- **Risk:** probability × consequence.
- **Renewal plan:** a knapsack MILP that maximises the risk removed within a budget.

Here the consequence is replacement cost × criticality, a simple documented proxy.

```python
from quflow_smartcity.infrastructure import Asset, risk_register, renewal_plan, conditional_failure
reg = [Asset(a["id"], a["kind"], a["age"], a["condition"], a["replacement_cost"] * a["criticality"], a["replacement_cost"]) for a in A]
params = {"BRIDGE": (3.0, 70), "WATER_PUMPING_STATION": (2.5, 40), "DRAINAGE": (2.0, 50), "ELECTRICITY_INFRASTRUCTURE": (3.0, 45), "SCHOOL": (2.0, 90)}
rr = risk_register(reg, params)
for r in rr:
    print(f"  {r['asset']:<9} P(fail in 1 yr) {r['p_fail']:.3f}  risk {r['risk'] / 1e6:6.1f}M  inspect every {r['inspection_interval_years']} yr")
k, lam = params["BRIDGE"]
print("B2 by hand:", round(min(1, conditional_failure(52, 1, k, lam) * 1.5), 4))
for budget in (0.5e9, 1.5e9, 3.0e9):
    p = renewal_plan(rr, budget)
    print(f"budget {budget / 1e9:.1f} bn: renew {p['renew']}, cost {p['cost'] / 1e9:.2f} bn, risk {p['risk_before'] / 1e6:.1f}M → {p['risk_after'] / 1e6:.1f}M")
```

*Verified output (executed at build, 0.06s):*

```text
  B2        P(fail in 1 yr) 0.036  risk   42.9M  inspect every 2.0 yr
  SS_A      P(fail in 1 yr) 0.030  risk   18.1M  inspect every 2.0 yr
  PUMPS     P(fail in 1 yr) 0.035  risk   10.5M  inspect every 2.0 yr
  DRAIN_N2  P(fail in 1 yr) 0.087  risk   10.5M  inspect every 1.0 yr
  B0        P(fail in 1 yr) 0.013  risk    8.1M  inspect every 2.0 yr
  SCHOOL_S  P(fail in 1 yr) 0.022  risk    2.8M  inspect every 2.0 yr
  B4        P(fail in 1 yr) 0.003  risk    1.8M  inspect every 2.0 yr
  SS_B      P(fail in 1 yr) 0.003  risk    1.8M  inspect every 2.0 yr
B2 by hand: 0.0357
budget 0.5 bn: renew ['PUMPS', 'DRAIN_N2'], cost 0.45 bn, risk 96.5M → 77.6M
budget 1.5 bn: renew ['B2', 'PUMPS'], cost 1.50 bn, risk 96.5M → 48.4M
budget 3.0 bn: renew ['B2', 'SS_A', 'PUMPS', 'DRAIN_N2', 'SCHOOL_S'], cost 2.50 bn, risk 96.5M → 20.2M
```

### 16.2 Urban growth and capacity gaps

A growth scenario converts population into demand for each service using stated per-capita factors:

- peak-hour trips;
- kilograms of waste per day;
- peak kilowatts;
- litres of water per day.

It compares that demand with each service's capacity, year by year. The output is a planning signal: which service
runs short first, and when.

```python
from quflow_smartcity.infrastructure import growth_scenario
factors = {"trips_peak_h": 0.08, "waste_kg_day": 0.55, "peak_kw": 0.16, "water_l_day": 90}
capacity = {"trips_peak_h": 10000, "waste_kg_day": 70000, "peak_kw": 16000, "water_l_day": 1.2e7}
for growth in (0.02, 0.04, 0.06):
    g = growth_scenario({"north": {"population": 60000}, "south": {"population": 40000}}, growth, 15, factors, capacity)
    print(f"growth {growth:.0%}: first shortfall year {g['first_gap_year']}")
```

*Verified output (executed at build, 0.00s):*

```text
growth 2%: first shortfall year {'peak_kw': 1, 'trips_peak_h': 12, 'waste_kg_day': 13, 'water_l_day': 15}
growth 4%: first shortfall year {'peak_kw': 1, 'trips_peak_h': 6, 'waste_kg_day': 7, 'water_l_day': 8}
growth 6%: first shortfall year {'peak_kw': 1, 'trips_peak_h': 4, 'waste_kg_day': 5, 'water_l_day': 5}
```

Two lessons follow:

- **Electricity runs short first in every scenario.** At 16,000 kW of capacity against 0.16 kW per person, the
  margin is already gone at about 100,000 people.
- **The order of shortfalls is stable, but the timing moves a lot with growth.** Plans should be tested across growth
  rates rather than built on one.

The per-capita factors are assumptions, and they are reported with the result.

### 16.3 Capital portfolio (reused)

The Government SDK's multi-year portfolio MILP chooses projects and start years within annual capital ceilings. It
respects dependencies (a project cannot start before its prerequisite finishes), mutually exclusive alternatives and
mandatory projects:

```python
from quflow_smartcity.infrastructure import Project, select_portfolio
P = [Project("SUB_C", "third substation", "ELECTRICITY", "utility", "city", "N33", "supply growth", "33/11 kV substation", 900, "KES_million", duration_years=2),
     Project("FEED_2", "second feed to pumps", "ELECTRICITY", "utility", "city", "N32", "pump resilience", "feeder", 250, "KES_million", depends_on=["SUB_C"]),
     Project("B2_RAISE", "raise bridge B2", "BRIDGE", "roads", "city", "N22", "flood resilience", "bridge", 1200, "KES_million", duration_years=2),
     Project("DRAIN", "upsize N22 drainage", "DRAINAGE", "roads", "city", "N22", "flood resilience", "culvert", 150, "KES_million", mandatory=True),
     Project("BUS_EXT", "extend R1 west", "PUBLIC_TRANSPORT", "transit", "city", "N30", "coverage", "route", 60, "KES_million")]
benefit = {"SUB_C": 40, "FEED_2": 25, "B2_RAISE": 35, "DRAIN": 20, "BUS_EXT": 8}
wrong = select_portfolio(P, benefit, [800, 800, 800])
print("ceilings given as 800 (meant as KES million):", wrong["status"], "| conflict:", [c["constraint"] for c in wrong["why"]["iis"]])
sel = select_portfolio(P, benefit, [800e6, 800e6, 800e6])
print("ceilings of 800e6 KES:", sel["status"], "| start years", sel["selected"], "| benefit", sel["benefit"])
```

*Verified output (executed at build, 0.10s):*

```text
ceilings given as 800 (meant as KES million): INFEASIBLE | conflict: ['mandatory[DRAIN]', 'budget[0]', 'budget[1]', 'budget[2]']
ceilings of 800e6 KES: OPTIMAL | start years {'BUS_EXT': 0, 'DRAIN': 0, 'FEED_2': 2, 'SUB_C': 0} | benefit 93.0
```

Project costs carry their unit ("KES_million") and are normalised to KES. The ceilings must be stated in the same
unit. Given as plain 800, they mean 800 KES, and even the mandatory drainage project cannot fit. The IIS names the
mandatory rule and the budget ceilings, which is the clue to a units mistake.

With ceilings of 800 million KES a year, the mandatory drainage project is included. The second feed to the pumps (the single-point-of-failure fix from Chapter 3) starts in year 3, once the two-year
substation project has finished.

Raising bridge B2 is deferred. At 1.2 billion over two years it cannot fit beside the substation within 800 million a
year, and the MILP prefers the substation and feed (benefit 65) to the bridge (35).

The deferral is a finding for the council, not a verdict. B2 is also the highest-risk asset in 16.1, and the labs show
how raising the ceilings changes the answer.

**Labs:** Use case 16 (labs 751–800) computes Weibull risks by hand, plans renewals, runs growth scenarios and builds
capital portfolios.


---

# Part 8 — City intelligence, optimisation, AI and quantum research (§10–13)

## Chapter 17 — Cross-domain simulation and scenarios

### 17.1 One event, every domain

§10 calls the shared intelligence layer the platform's central differentiator. `City` holds the whole foundation:

- the context broker and the event processor;
- the dependency graph;
- the road network and the grid;
- the bus routes, bins and facilities.

`City.simulate` evaluates one scenario across every domain at once. Each domain result is labelled ESTIMATED and
states its assumptions.

```python
from quflow_smartcity import demo
from quflow_smartcity.city_intelligence import City, ScenarioManager, SCENARIO_TYPES
C = City()
print(len(C.context.entities), "context entities;", len(C.deps.meta), "services in the dependency graph;", len(SCENARIO_TYPES), "scenario types")
r = C.simulate({"type": "flooding", "segments": [["N22", "N32"]]})
print("traffic:", f"{r['traffic']['change']:+.1%} vehicle-minutes; most loaded {[l for l, _ in r['traffic']['most_loaded_links']]}")
print("transport:", {k: (v["extra_min_per_trip"], v["stops_unreachable"]) for k, v in r["transport"]["affected_routes"].items()}, "unaffected", r["transport"]["unaffected"])
print("emergency:", f"coverage {r['emergency']['coverage_before']:.0%} → {r['emergency']['coverage_after']:.0%}; newly outside {r['emergency']['newly_outside_standard']}; hospital access +min {r['emergency']['hospital_access_extra_min']}")
print("waste:", {k: v for k, v in r["waste"].items() if k != "evidence"})
print("infrastructure:", r["infrastructure"])
print(r["note"])
```

*Verified output (executed at build, 0.25s):*

```text
35 context entities; 14 services in the dependency graph; 14 scenario types
traffic: +17.8% vehicle-minutes; most loaded [('N10', 'N20'), ('N14', 'N24'), ('N24', 'N34')]
transport: {'R1': (4.466, [])} unaffected ['R2']
emergency: coverage 72% → 68%; newly outside ['N23']; hospital access +min {'N31': 1.786, 'N32': 2.68, 'N41': 1.786, 'N42': 2.68}
waste: {'depot_to_bin_minutes_change': 0.0, 'bins_unreachable': [], 'bins_with_longer_access': []}
infrastructure: {'assets_at_affected_locations': ['B2', 'PUMPS', 'DRAIN_N2']}
cross-domain analysis for authorised operators; nothing is changed in any operational system
```

From one flooded bridge, the simulator reports across five domains:

- **traffic:** network vehicle-minutes rise by about 18%;
- **transport:** route R1 is diverted at about +4.5 minutes per trip;
- **emergency:** coverage within 4 minutes falls from 72% to 68%, and the hospital is up to 2.7 minutes further away
  from the central southern nodes (N31, N32, N41, N42), whose fastest route used B2. The eastern and western nodes
  already used B0 or B4.
- **infrastructure:** the bridge, the pumps and the drain at the closed ends are flagged.

The waste depot's access to its bins does not change, because it already uses bridge B0. Reporting "no impact" for a
domain is as important as reporting an impact. It shows the waste operator need not act.

### 17.2 Adding a power outage

```python
p = C.simulate({"type": "power_outage", "element": "F3", "duration_h": 10})
print("grid:", {k: v["state"] for k, v in p["energy"]["critical"].items()}, "| nodes without supply:", p["energy"]["nodes_without_supply"])
print("cascade:", {n: (a["state"], a["onset_h"], "assumed" if a["assumed"] else "physical") for n, a in p["cascade"]["affected"].items()})
print("critical services affected:", p["cascade"]["critical_affected"], "| resting on assumptions:", p["cascade"]["relies_on_assumptions"])
```

*Verified output (executed at build, 0.00s):*

```text
grid: {'water_pumps': 'BACKUP EXHAUSTED after 2.0 h', 'fire_station': 'BACKUP EXHAUSTED after 8.0 h'} | nodes without supply: ['N30', 'N31', 'N32', 'N40', 'N41']
cascade: {'water_pumps': ('DOWN', 2.0, 'physical'), 'fire_station': ('DOWN', 8.0, 'physical'), 'water_supply_south': ('DOWN', 8.0, 'assumed')}
critical services affected: ['water_pumps', 'water_supply_south'] | resting on assumptions: ['water_supply_south']
```

The water-supply conclusion rests on an assumed dependency: the elevated tank's 6 hours. That assumption should be
verified with the water utility before the result is used.

### 17.3 Scenario governance

A scenario is a record, not just a run (§10.4). It keeps:

- the baseline, changes and inputs fingerprint;
- the assumptions and model versions;
- the outputs and uncertainty;
- an approval status that moves DRAFT → SUBMITTED → APPROVED or REJECTED.

The author cannot approve their own scenario, and only designated roles can approve at all.

```python
from quflow_smartcity.exceptions import AuthorisationError, StateTransitionError
M = ScenarioManager(C)
a = M.create("B2 flood", "planner Njeri", "flooding", {"segments": [["N22", "N32"]]}, ["morning-peak OD", "bridge closed both ways"])
b = M.create("B0 closure for works", "planner Njeri", "road_closure", {"segments": [["N20", "N30"]]}, ["morning-peak OD", "works on B0"])
try:
    M.submit(a.id, "planner Njeri")
except StateTransitionError as e:
    print("refused:", e)
for s in (a, b):
    M.run(s.id)
print("comparison:", M.compare(a.id, b.id))
M.submit(a.id, "planner Njeri")
for by, role in (("planner Njeri", "operations_director"), ("analyst Omondi", "city_analyst")):
    try:
        M.decide(a.id, by, role, True, "ok")
    except AuthorisationError as e:
        print("refused:", e)
M.decide(a.id, "director Kamau", "operations_director", True, "use for the flood-season traffic plan")
print(a.status, "| inputs", a.inputs_fingerprint[:12], "| models", a.model_versions, "| history", [h["event"][:40] for h in a.history])
```

*Verified output (executed at build, 1.16s):*

```text
refused: run the scenario before submitting it
comparison: {'SC-001': {'traffic_change': 0.17841434451458316, 'coverage_after': 0.68, 'affected_routes': ['R1'], 'critical_affected': None}, 'SC-002': {'traffic_change': 0.10782414251073336, 'coverage_after': 0.72, 'affected_routes': [], 'critical_affected': None}}
refused: the author cannot approve their own scenario
refused: role 'city_analyst' cannot approve scenarios
APPROVED | inputs 44f6131f55b8 | models {'quflow-smartcity': '0.1.0', 'traffic': 'BPR/Frank–Wolfe', 'dependencies': 'cascade v1'} | history ['created', 'run', 'submitted', 'approved: use for the flood-season traff']
```

Closing B0 for works hurts less than losing B2 to a flood:

- traffic rises by about 11% rather than 18%;
- no bus route is affected;
- emergency coverage is unchanged.

That supports scheduling works on B0, outside the flood season, when B2 is unlikely to be lost at the same time. The
labs test that combination.

**Labs:** Use case 17 (labs 801–850) runs cross-domain scenarios, combines closures with outages, separates physical
from assumed conclusions and operates the scenario approval workflow.

## Chapter 18 — The optimisation contract, AI and quantum research

### 18.1 One engine, one contract

Every urban optimisation declares the §11.3 items before it runs, and records the results after:

- **Before the run:** problem id, urban domain, geographic scope, time horizon, data sources, decision variables,
  objectives, hard and soft constraints, units, assumptions, solver, configuration and time limit.
- **After the run:** feasibility, objective, runtime, optimality gap, constraint violations (re-checked independently),
  warnings and provenance.

A merely feasible answer is never called optimal.

```python
from quflow_smartcity.optimisation import Model, OptimisationJob, JOB_ITEMS, URBAN_PROBLEMS
from quflow_smartcity.exceptions import ValidationError
print(len(JOB_ITEMS), "contract items |", len(URBAN_PROBLEMS), "urban problem classes, e.g.", list(URBAN_PROBLEMS.items())[:3])
Mdl = Model("charger_sites", sense="max")
sites = {"N02": (40, 3), "N11": (55, 4), "N23": (70, 6), "N33": (35, 3), "N43": (45, 4)}      # (value, cost in units of 10M)
x = {s: Mdl.binary(f"x[{s}]") for s in sites}
Mdl.add("budget", {x[s]: c for s, (v, c) in sites.items()}, "<=", 10, "capacity", "10 × 10M budget")
Mdl.add("north_south", {x["N02"]: 1, x["N11"]: 1}, ">=", 1, "policy", "at least one site north of the river")
Mdl.objective({x[s]: v for s, (v, c) in sites.items()})
job = OptimisationJob("EV-SITES-2027", "energy", "Mji (synthetic)", "2027 programme", ["charger demand study (synthetic)"], ["maximise served demand"],
                      {"value": "charging sessions/day", "cost": "10M KES"}, ["demand fixed", "one charger hub per site"])
res = job.run(Mdl)
print({k: res[k] for k in ("feasibility", "objective_value", "optimality_gap", "constraint_violations", "warnings")}, "| chosen", [s for s in sites if res["solution"][x[s]] > 0.5])
try:
    OptimisationJob("X", "energy", "", "", [], [], {}, [])
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.07s):*

```text
21 contract items | 12 urban problem classes, e.g. [('signal timing', 'closed form (Webster) + safety checks'), ('transit frequency', 'MILP (menu selection)'), ('vehicle blocks', 'bipartite matching')]
{'feasibility': 'OPTIMAL', 'objective_value': 130.0, 'optimality_gap': 0.0, 'constraint_violations': [], 'warnings': []} | chosen ['N02', 'N11', 'N33']
refused: X: declare ['geographic_scope', 'time_horizon', 'data_sources', 'objectives', 'assumptions'] before solving (§11.3)
```

### 18.2 Governed AI

AI supports decisions; it never becomes an unaccountable authority (§12):

- **Model cards** record purpose, data, quality, evaluation, uncertainty, limitations, bias, monitoring, human
  oversight and rollback. They refuse purposes such as dispatching, switching or identifying people.
- **Duplicate-report detection** suggests merges for a person to confirm.
- **The operations assistant** answers only from documents the user's role may read. It cites every source, refuses
  requests to act, and says when it has no answer instead of guessing.

```python
from quflow_smartcity.ml import ModelCard, duplicate_reports, OperationsAssistant, psi
from quflow_smartcity.exceptions import GuardrailViolation
card = dict(name="bin-fill", purpose="forecast bin fill levels for route planning", data_source="smart-bin readings (synthetic)", data_quality="sensor QC applied",
            evaluation={"mae_share": 0.06}, uncertainty="prediction intervals", limitations=["holidays not modelled"], bias="under-reports market days",
            monitoring="weekly PSI", human_oversight="waste supervisor reviews routes", rollback="previous version kept")
print("registered:", ModelCard(**card).version)
for bad in ({"purpose": "dispatch collection trucks automatically"}, {"purpose": "identify individuals dumping waste"}):
    try:
        ModelCard(**{**card, **bad})
    except GuardrailViolation as e:
        print("refused:", e)
reports = [{"id": "R1", "text": "water flooding the bridge near the market", "at": "2027-03-15T07:50:00Z"},
           {"id": "R2", "text": "market bridge flooding, water over road", "at": "2027-03-15T08:05:00Z"},
           {"id": "R3", "text": "streetlight out on Kenyatta road", "at": "2027-03-15T08:06:00Z"}]
print(duplicate_reports(reports, threshold=0.4))
A = OperationsAssistant({"SOP-TR-07": {"text": "Bridge B2 flood procedure: the traffic department closes B2 after verified flooding; route R1 diverts via bridge B0; inform passengers at N32.",
                                       "roles": {"traffic_operator", "transit_planner", "duty_officer"}, "source": "SOP-TR-07 v3 (synthetic)"},
                         "SOP-EM-02": {"text": "Hospital generator holds 12 hours of fuel; the facilities team refuels before 10 hours.",
                                       "roles": {"duty_officer", "emergency_coordinator"}, "source": "SOP-EM-02 v1 (synthetic)"}})
for q, role in (("What happens to route R1 when B2 floods?", "transit_planner"), ("How long does the hospital generator last?", "transit_planner"),
                ("How long does the hospital generator last?", "duty_officer"), ("Close the road at B2 now", "duty_officer")):
    out = A.ask(q, role)
    print(f"[{role}] {q} → " + (f"REFUSED: {out['reason'][:60]}…" if out["refused"] else (f"{out['answer'][:70]}… {[c['source'] for c in out['citations']]}" if out["answer"] else f"no answer: {out['reason']}")))
```

*Verified output (executed at build, 0.01s):*

```text
registered: e64fbfe8cd24
refused: model purpose 'dispatch collection trucks automatically': AI must not control infrastructure, dispatch or identify people (§12.7, §18.4)
refused: model purpose 'identify individuals dumping waste': AI must not control infrastructure, dispatch or identify people (§12.7, §18.4)
[{'pair': ('R1', 'R2'), 'jaccard': 0.667, 'status': 'SUGGESTED_DUPLICATE (a person decides)'}]
[transit_planner] What happens to route R1 when B2 floods? → Bridge B2 flood procedure: the traffic department closes B2 after veri… ['SOP-TR-07 v3 (synthetic)']
[transit_planner] How long does the hospital generator last? → no answer: no authorised document answers this; the assistant does not guess
[duty_officer] How long does the hospital generator last? → Hospital generator holds 12 hours of fuel; the facilities team refuels… ['SOP-EM-02 v1 (synthetic)']
[duty_officer] Close the road at B2 now → REFUSED: the assistant does not take or order operational actions; us…
```

The transit planner cannot see the hospital's generator procedure, so the assistant says it has no authorised answer
instead of guessing. "Close the road" is an action, and it is refused for every role.

### 18.3 Quantum research, benchmarked honestly

Budget-constrained site selection can be written as a QUBO. The harness compares exact classical optimisation,
simulated annealing, depth-1 QAOA on a simulator and exhaustive QUBO search. It reports quality and runtime, and makes
no claim of advantage:

```python
from quflow_smartcity.quantum import site_selection_study, RESEARCH_AREAS
st = site_selection_study([40, 55, 70, 35, 45], [3, 4, 6, 3, 4], 10, seed=1)
for row in st["results"]:
    print(f"  {row['method']:<40} objective {row['objective']}" + (f" (feasible samples {row['feasibility_rate']:.0%})" if "feasibility_rate" in row else ""))
print(st["statement"])
print("research areas:", list(RESEARCH_AREAS))
```

*Verified output (executed at build, 0.35s):*

```text
  exact classical (production)             objective 130
  simulated annealing (quantum-inspired)   objective 130
  QAOA p=1 (statevector simulation)        objective 130 (feasible samples 57%)
  QUBO exhaustive                          objective 130
No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remains the production method.
research areas: ['traffic', 'transport', 'waste', 'energy', 'emergency', 'infrastructure']
```

The QUBO and the MILP of 18.1 encode the same problem without the north–south policy. The classical solver remains the
production method.

**Labs:** Use case 18 (labs 851–900) writes optimisation contracts, model cards and assistant tests, detects
duplicate reports and benchmarks QUBOs.


---

# Part 9 — Guardrails, the platform, the failure catalogue and the reference projects (§14–26)

## Chapter 19 — Guardrails, security and privacy

### 19.1 The guardrails

| Guardrail | Refuses or requires |
|---|---|
| `operational_action` | signal timing, feeder switching, protection, dispatch, valves, public warnings, live road closures and live schedule changes: these belong to the operator's approved system |
| `no_life_valuation` | ranking people for emergency assistance; resources are ranked by travel time and incidents by authorised severity |
| `event_basis` | operational decisions on unverified events |
| `privacy_release` | releasing aggregate cells with fewer than k people (they can identify individuals) |
| `no_tracking` | person-level tracking and surveillance requests |
| `claim` | speed gains as emission cuts, a 3D model as a validated twin, collected as recycled, a forecast as an observation, a recommendation as a planning approval, an unverified report as an incident, a referenced standard as certification |

```python
from quflow_smartcity.guardrails import GUARDRAILS, CLAIMS, claim, event_basis, privacy_release, no_tracking
from quflow_smartcity.exceptions import GuardrailViolation
print(list(GUARDRAILS))
for ev, cl in list(CLAIMS)[:7]:
    try:
        claim(ev, cl)
    except GuardrailViolation as e:
        print(f"  {ev} → {cl}: refused ({e})")
print(event_basis("CORROBORATED", "analysis"))
try:
    event_basis("CORROBORATED", "operational")
except GuardrailViolation as e:
    print("refused:", e)
od = {"N00→N44": 3, "N01→N43": 27, "N02→N42": 0, "N03→N41": 8, "N04→N40": 112}
print(privacy_release(od, k=10))
try:
    no_tracking("track individual commuters through the bus network")
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
['operational_action', 'no_life_valuation', 'event_basis', 'privacy_release', 'no_tracking', 'claim']
  speed_improvement → emissions_reduced: refused (faster traffic is not evidence of lower emissions without a defensible emissions estimate (§4.8))
  3d_model → validated_digital_twin: refused (a 3D visualisation is not a validated operational digital twin (§9.4))
  waste_collected → waste_recycled: refused (collected waste is not proof of processed or recycled waste (§6.9))
  forecast → observation: refused (a forecast is not an observation)
  quflow_recommendation → planning_approval: refused (QUFlow does not issue planning approvals or determine land rights (§9.7))
  unverified_report → confirmed_incident: refused (an unverified report is not a confirmed incident (§3.8))
  references_standard → certified_compliant: refused (referencing a standard is not compliance or certification (§17.6))
analysis (provisional, based on unverified reports)
refused: an operational decision needs a VERIFIED event, not CORROBORATED
{'released': {'N00→N44': '<10', 'N01→N43': 27, 'N02→N42': 0, 'N03→N41': '<10', 'N04→N40': 112}, 'suppressed_cells': ['N00→N44', 'N03→N41'], 'rule': 'cells with fewer than 10 people are suppressed'}
refused: QUFlow does not build person-level tracking or a city surveillance database (§18.4)
```

The privacy rule suppresses origin–destination cells with fewer than ten people, shown as "<10". It keeps true zeros,
because a zero reveals nobody. Small cells are suppressed because, combined with other knowledge, they can identify
individuals. This is the "aggregated and anonymised" principle of §18.4 in code.

### 19.2 Security: departments, not just tenants

`platform.security` grants each role permissions of the form resource:action:

- traffic operator;
- transit planner;
- waste operator;
- energy analyst;
- emergency coordinator;
- infrastructure planner;
- city analyst;
- developer;
- auditor;
- admin.

Attribute-based checks add department isolation, classification against clearance, and MFA for sensitive actions.
Shared city context and urban events are readable by every department, but writable only by the owning department.
Visibility does not transfer authority.

```python
from quflow_smartcity.platform import BASE, SmartCityAPI, User, ROLES
print({r: sorted(p)[:4] + (["…"] if len(p) > 4 else []) for r, p in ROLES.items() if r in ("traffic_operator", "emergency_coordinator", "auditor")})
api = SmartCityAPI()
H = lambda k: {"Authorization": f"Bearer {k}"}
tr = api.add_user(User("t1", "mji", "traffic_dept", {"traffic_operator"}))
ws = api.add_user(User("w1", "mji", "waste_dept", {"waste_operator"}))
em = api.add_user(User("e1", "mji", "ems", {"emergency_coordinator"}))
other = api.add_user(User("x1", "another_city", "roads", {"admin"}))
_, ev, _ = api.handle("POST", BASE + "/events", {"type": "flooding", "lat": -1.288, "lon": 36.812, "source": "crowdsourced"}, H(tr))
_, b, _ = api.handle("POST", BASE + "/waste/bins", {"node": "N22", "volume_l": 240, "stream": "mixed"}, H(ws))
checks = [("waste reads the shared event", api.handle("GET", BASE + f"/events/{ev['id']}", headers=H(ws))[0]),
          ("waste edits the traffic dept's event", api.handle("PATCH", BASE + f"/events/{ev['id']}", {"note": "x"}, H(ws))[0]),
          ("traffic reads a waste bin record", api.handle("GET", BASE + f"/waste/bins/{b['id']}", headers=H(tr))[0]),
          ("traffic verifies the event", api.handle("POST", BASE + f"/events/{ev['id']}/verify", {"confirmed": True}, H(tr))[0]),
          ("emergency verifies the event", api.handle("POST", BASE + f"/events/{ev['id']}/verify", {"confirmed": True}, H(em))[0]),
          ("another city reads it", api.handle("GET", BASE + f"/events/{ev['id']}", headers=H(other))[0])]
for what, st in checks:
    print(f"  {what:<40} → {st}")
```

*Verified output (executed at build, 3.84s):*

```text
{'traffic_operator': ['*:read', 'conditions:write', 'events:write', 'forecast:write', '…'], 'emergency_coordinator': ['*:read', 'events:verify', 'events:write', 'incidents:write', '…'], 'auditor': ['*:read', 'audit:read']}
  waste reads the shared event             → 200
  waste edits the traffic dept's event     → 403
  traffic reads a waste bin record         → 403
  traffic verifies the event               → 403
  emergency verifies the event             → 200
  another city reads it                    → 404
```

Each result follows a rule:

- The waste department can **see** the traffic department's flood report: it may need to reroute trucks. It cannot
  edit the report.
- Department records such as bins stay private unless a data-sharing agreement is recorded.
- Only an emergency coordinator (or an admin) can verify the event.
- Another city sees nothing. It gets a 404, so even the record's existence does not leak.

**Labs:** Use case 19 (labs 901–950) exercises every guardrail, privacy suppression and the department-permission
matrix.

## Chapter 20 — The platform, the failure catalogue and the reference projects

### 20.1 The REST API contract

`/api/v1/smart-city` serves the 48 collections of §14.3, plus jobs, approvals, webhooks, notifications and audit.
Computation runs as asynchronous jobs, and the status codes are the contract:

```python
from quflow_smartcity.platform.api import COLLECTIONS, GUARDRAIL_ACTIONS, SPECIFIED_NOT_IMPLEMENTED
print(len(COLLECTIONS), "collections;", len(api.openapi()["paths"]), "OpenAPI paths")
for sig in GUARDRAIL_ACTIONS:
    m, path = sig.split(" ", 1)
    st, out, _ = api.handle(m, BASE + path.replace("{id}", "x"), {}, H(em))
    print(f"  {sig:<52} → {st} {out['error']['code']}")
for sig in SPECIFIED_NOT_IMPLEMENTED[:3]:
    m, path = sig.split(" ", 1)
    print(f"  {sig:<52} → {api.handle(m, BASE + path.replace('{id}', 'x'), {}, H(em))[0]}")
st, j, _ = api.handle("POST", BASE + "/jobs", {"kind": "city.simulate", "params": {"type": "flooding", "segments": [["N22", "N32"]]}}, H(tr))
print("job:", st, j["status"], "| results before running:", api.handle("GET", BASE + f"/jobs/{j['id']}/results", headers=H(tr))[0])
api.jobs.drain()
res = api.handle("GET", BASE + f"/jobs/{j['id']}/results", headers=H(tr))[1]
print("after:", res["result"]["emergency"]["coverage_after"], "| provenance", res["provenance"])
```

*Verified output (executed at build, 3.77s):*

```text
48 collections; 106 OpenAPI paths
  POST /traffic/signals/{id}/deploy                    → 403 GUARDRAIL
  POST /energy/grid/{id}/switch                        → 403 GUARDRAIL
  POST /emergency/resources/{id}/dispatch              → 403 GUARDRAIL
  POST /infrastructure/projects/{id}/approve-planning  → 403 GUARDRAIL
  POST /events/{id}/publish-public-warning             → 403 GUARDRAIL
  POST /traffic/signals/{id}/controller-sync           → 501
  GET /transport/realtime/{id}/gtfs-rt-stream          → 501
  POST /energy/grid/{id}/scada-read                    → 501
job: 202 queued | results before running: 409
after: 0.68 | provenance {'handler': 'city.simulate', 'params_fingerprint': '2730b7c6ecd4c82990663ca3553431a8386d07b09975f2ca04805dae316453c9', 'sdk_version': '0.1.0', 'data': 'SYNTHETIC demo city unless supplied'}
```

### 20.2 The client, the CLI and the Studio

```python
import io, tempfile
from quflow_smartcity.client import QuFlowSmartCity
from quflow_smartcity.cli import COMMANDS, main, verify_audit
from quflow_smartcity.studio import SECTIONS, navigation
city = QuFlowSmartCity(city_id="mji")
print(city.traffic.analyse(corridor_id="arterial").data["mean_tti"], city.transport.optimise_schedule(), city.energy.forecast_demand().data["adopted"])
sc = city.scenarios.create("Road closure scenario", [{"type": "road_closure", "entity_id": "N22-N32"}])
print(city.city_intelligence.simulate(sc.id, domains=["traffic", "emergency"]).data["emergency"]["coverage_after"])
remote = QuFlowSmartCity(api_key=tr, transport=api.handle, drain=api.jobs.drain)
print("remote = local:", remote.traffic.analyse().data["mean_tti"] == city.traffic.analyse().data["mean_tti"])
ws_dir = tempfile.mkdtemp()
for argv in (["--role", "traffic_operator", "traffic", "signals", "--intersection", "N23"], ["--role", "viewer", "emergency", "recommend"],
             ["--role", "admin", "emergency", "dispatch"], ["--role", "energy_analyst", "energy", "outage", "--element", "SS_B", "--hours", "6"]):
    out = io.StringIO()
    code = main(["--workspace", ws_dir] + argv, out, io.StringIO())
    print(f"  quflow-city {' '.join(argv)} → exit {code}")
print(len(COMMANDS), "CLI commands; audit", verify_audit(ws_dir), "|", len(SECTIONS), "Studio sections; emergency coordinator sees", navigation("emergency_coordinator"))
```

*Verified output (executed at build, 0.94s):*

```text
1.1167106209405777 Result(status='OPTIMAL', evidence='RECOMMENDATION') mean_profile
0.68
remote = local: True
  quflow-city --role traffic_operator traffic signals --intersection N23 → exit 0
  quflow-city --role viewer emergency recommend → exit 5
  quflow-city --role admin emergency dispatch → exit 3
  quflow-city --role energy_analyst energy outage --element SS_B --hours 6 → exit 0
26 CLI commands; audit {'valid': True, 'first_bad_line': None} | 10 Studio sections; emergency coordinator sees ['city_operations_overview', 'emergency_coordination']
```

The exit codes follow the contract:

- **5:** the viewer is not authorised for emergency commands;
- **3:** `dispatch` is a guardrail refusal for everyone, including admin;
- **0:** each department runs its own analyses.

Every invocation is recorded in the hash-chained workspace audit.

### 20.3 The failure catalogue (§23)

Sixty-one cases cover every failure §23 lists for traffic, transport, waste, energy, emergency, infrastructure and the
platform. Each case states the required behaviour, the recovery and the audit event, and runs against the real SDK:

```python
from quflow_smartcity.failure_tests import run_all
fc = run_all()
print(f"{fc['passed']}/{fc['total']} passed; {fc['by_area']}; ledger valid {fc['ledger_valid']}")
for row in fc["rows"][::9]:
    print(f"  {row['id']} {row['name']}: {row['observed'][:100]}")
```

*Verified output (executed at build, 14.57s):*

```text
61/61 passed; {'traffic': [9, 9], 'transport': [8, 8], 'waste': [8, 8], 'energy': [7, 7], 'emergency': [9, 9], 'infrastructure': [7, 7], 'platform': [13, 13]}; ledger valid True
  TR-01 invalid road geometry: ValidationError: N99: invalid coordinates (-1.3, 236.8) (expected WGS84 lat, lon)
  TP-01 invalid GTFS data: ['duplicate stop_id CT']
  WS-02 vehicle capacity exceeded: {'status': 'INFEASIBLE', 'statement': 'total demand exceeds fleet capacity'}
  EN-03 capacity violations: not every vehicle can be charged within the transformer limit; the operator decides priorities
  EM-05 road closures: ['A1']
  IN-05 inconsistent asset identifiers: [['b-2', 'B2']]
  PL-07 queue failures: 409
```

### 20.4 The eight reference projects (§22)

Each reference project runs a workflow end to end on the synthetic city. Its conclusion is **composed from its own
results**, so it changes when the data or the code change:

```python
from quflow_smartcity.reference_projects import ALL
for name, fn in ALL.items():
    r = fn()
    print(f"[{name}] ({r['evidence']}) {r['conclusion']}\n")
```

*Verified output (executed at build, 1.20s):*

```text
[1 traffic coordination] (OBSERVED + ESTIMATED) the arterial is congested in 4.2% of weekday intervals (morning peak); the profile mean forecast is used because the candidate model did not beat it; N21 runs a 76 s advisory cycle (safe on clearance and pedestrian checks); N22 is over capacity (Y = 1.03 ≥ 1), so no timing fixes it; closing bridge B2 adds +17.8% vehicle-minutes

[2 public transport] (ESTIMATED / RECOMMENDATION) R1 peaks at 270 passengers at N22; the MILP sets {'R1': 6, 'R2': 6} buses/h using 11 of 14 vehicles; irregular headways (CV 0.7) raise the average wait from 5.0 to 7.5 min; a B2 closure adds 4.5 min per R1 trip

[3 smart waste] (ESTIMATED / RECOMMENDATION) 10 of 35 bins reach 90% within 4 days; 1 route across 1 stream (FEASIBLE); missed-collection rate 5.8%, recycling 11.9% of generated waste (collected is not recycled)

[4 urban energy] (FORECAST / RECOMMENDATION) the mean profile forecast is used (load rises ≈175 kW per °C above 26 °C); scheduled EV charging costs 23 against 71 if charged on arrival; dimming saves 19% of streetlight energy within class minimums; a 4 h F3 outage leaves ['water_pumps'] without backup cover

[5 emergency coordination] (ESTIMATED / DECISION SUPPORT) for a call at N42 the fastest ALS unit is AMB3 (2.7 min); with bridge B2 flooded, coverage within 4 min falls from 72% to 68%; evacuation is FEASIBLE with 0 people unassigned; units are ranked, never dispatched

[6 digital twin] (ESTIMATED) 3 assets are overdue for inspection and 1 never inspected; the highest risk is B2; a 1.5 bn budget renews ['B2', 'PUMPS'], leaving 50% of the modelled risk; GIS/BIM reconciliation finds 1 location mismatch(es); the twin is NOT fit for operational use because of stale feeds ['bridge_sensors']

[7 flood disruption] (ESTIMATED) flooding bridge B2 raises network vehicle-minutes by 17.8%, diverts ['R1'] (+4.5 min/trip), lowers emergency coverage from 72% to 68% and adds up to 2.7 min to hospital access (N32); waste access is unchanged (the depot reaches every bin without B2); if feeder F3 also fails for 10 h, {'emergency': ['fire_station'], 'water': ['water_pumps', 'water_supply_south']} are affected, of which ['water_supply_south'] rest on assumed dependencies

[8 urban growth] (ESTIMATED) at 4% a year, capacity runs short first in peak_kw (year 1), trips_peak_h (year 6), waste_kg_day (year 7), water_l_day (year 8); these are the planning priorities under the stated per-capita assumptions
```

### 20.5 Architecture, roadmap and acceptance (§2.8, §16, §21, §24–26)

```python
from quflow_smartcity import architecture as arch
print(len(arch.competitor_matrix()), "competitor rows ×", len(arch.MATRIX_COLUMNS), "columns (all capability cells 'to verify')")
print("roadmap:", {k: v[0] for k, v in arch.ROADMAP.items()})
print("deliverables by class:", {c: sum(1 for v in arch.DELIVERABLES.values() if v[1] == c) for c in arch.CLASSES})
print("packages:", list(arch.PACKAGING)); print(arch.PRICING_NOTE)
ev = {c: "evidence ref" for c in arch.ACCEPTANCE}
gaps = arch.acceptance_check("traffic", {**ev, "validated simulation": "", "validation against the supported system's operational and safety requirements": ""})
print(gaps["statement"], gaps["missing"])
from quflow_smartcity.reporting import operations_brief
b = operations_brief()
print("brief:", b["title"], "| fingerprint", b["fingerprint"][:16], "| freshness", b["sections"]["freshness"])
```

*Verified output (executed at build, 0.52s):*

```text
30 competitor rows × 20 columns (all capability cells 'to verify')
roadmap: {0: 'Market validation and city engagement', 1: 'Shared urban data foundation', 2: 'Traffic and transport MVP', 3: 'Waste operations MVP', 4: 'Urban infrastructure MVP', 5: 'Energy intelligence MVP', 6: 'Emergency coordination MVP', 7: 'Cross-domain city intelligence', 8: 'Advanced simulation and AI', 9: 'Quantum and advanced research'}
deliverables by class: {'BUILD': 20, 'INTEGRATE': 1, 'EXTEND': 5, 'RESEARCH': 4, 'POSTPONE': 0}
packages: ['QUFlow Traffic Intelligence', 'QUFlow Public Transport Intelligence', 'QUFlow Waste Operations', 'QUFlow Urban Energy Intelligence', 'QUFlow Emergency Intelligence', 'QUFlow Urban Infrastructure Intelligence', 'QUFlow City Intelligence', 'QUFlow Smart City Enterprise', 'QUFlow Smart City Developer and Research']
no prices are set here, and municipal procurement is never assumed to be bypassed (§24)
NOT production-ready: criteria unmet (a 3D city, a faster route or a nearby vehicle is not evidence; §26) ['validated simulation', "validation against the supported system's operational and safety requirements"]
brief: Mji (synthetic): city operations brief | fingerprint 6eba18c6a350bc68 | freshness {'hospital': 'FRESH', 'water_pumps': 'FRESH', 'N22': 'FRESH'}
```

A module is production-ready only when all 22 criteria have evidence. The traffic module in this course fails two of
them:

- its simulation has not been validated against observed traffic;
- it has not been validated against the operational and safety requirements of a real road authority.

§26 states the principle: a 3D city is not a digital twin, a faster route is not a validated traffic service, and a
nearby vehicle is not a validated emergency recommendation. This course has built and tested the methods. Validating
them against a real city is the work that comes next.

---

*End of ZQL-46. Built 2026-12-03 with 72 executed examples. Continue with the 1,000 labs in
[`Docs/labs/ZQL-46.md`](../labs/ZQL-46.md).*
