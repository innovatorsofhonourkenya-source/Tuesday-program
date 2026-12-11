# ZQL-44 — Government & Public Services Intelligence and Optimization
## Public Resources, Transport, Emergency Logistics, Infrastructure Investment and Secure Digital Government on One Accountable Foundation

> **Module:** ZQL-44 | **Level:** Advanced (prerequisites: ZQL-04 optimisation, ZQL-06 linear programming and graphs; ZQL-41 to ZQL-43 are helpful)
> **Built:** 2026-11-28 | **Executed examples in this document:** 81. Every output below is real and was produced when the course was built.
> **SDK:** `quflow_government` 0.2.0 (`quflow-government/`: NumPy, SciPy/HiGHS, NetworkX)
> **Companion workbook:** [`Docs/labs/ZQL-44.md`](../labs/ZQL-44.md), with 1,000 executed labs
> **Specification:** [`quflow-government/docs/SPECIFICATION.md`](../../quflow-government/docs/SPECIFICATION.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The public-service problem in plain terms.**
2. **The theory:** every formula and model, with its assumptions and limits.
3. **Worked examples**, executed against the SDK, with their real output.
4. **Failure modes and guardrails:** what the SDK refuses, and why.
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root with `sys.path[:0] = ["quflow-government"]`. **All data is synthetic.**
"Mjini County", its wards, budgets, roads, incidents, projects and systems are invented. Legal references marked
"(illustrative)" are placeholders. No number here describes a real institution, place or person.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, architecture, principles | §1, §16, §21, §25 | — |
| 1 | 1 Governance metadata, classification, provenance, audit · 2 The shared ontology · 3 The shared optimisation engine | §3, §9 | 1–3 |
| 2 | 4 Budgets and demand forecasting · 5 Allocation and staff deployment · 6 Equity, performance and expenditure scenarios | §4 | 4–6 |
| 3 | 7 GTFS and journey planning · 8 Demand, frequencies, fleet, crew and EVs · 9 Traffic simulation and accessibility | §5 | 7–9 |
| 4 | 10 Incidents and preparedness · 11 Resource allocation and relief logistics · 12 Evacuation, humanitarian supply, simulation, operations | §6 | 10–12 |
| 5 | 13 Project registry and appraisal · 14 Portfolio prioritisation and delivery · 15 Asset lifecycle and geospatial screening | §7 | 13–15 |
| 6 | 16 Assessment, architecture and interoperability · 17 Workflows, identity and Zero Trust · 18 Security, data governance, resilience, PQC | §8, §11.3 | 16–18 |
| 7 | 19 Scenarios, cross-agency coordination, governed AI and quantum research | §9.4, §10, §11, §17 | 19 |
| 8 | 20 Guardrails, the platform, the failure catalogue and the reference projects | §12–16, §18–24 | 20 |

---

## 0.1 What public institutions actually decide

A county government does not "run an algorithm". Officials decide:

- how a limited budget is spread across programmes and wards;
- where clinics, schools and boreholes go;
- how often buses run, and to which villages;
- which rescue boats go where when the river floods;
- which capital projects enter a three-year programme;
- which systems may exchange which data, under which agreement.

These decisions are made by different departments, in different systems, under different laws. They are also
**accountable**. Someone authorised must take each one, record it, and be able to explain it and defend it on appeal.

The SDK's job is to make each decision **better informed** and **traceable**. It never makes the decision itself.

## 0.2 The five modules and the shared foundation

| Module | Question it answers | Typical method |
|---|---|---|
| A Public resources | How should this budget, staff and equipment be spread to meet service demand fairly? | demand forecast → lexicographic MILP with legal constraints |
| B Transport | Which routes, frequencies and vehicles serve people's journeys to services? | GTFS, connection scan, frequency MILP, matching, equilibrium |
| C Emergency | Which verified needs get which available resources, by which passable roads? | allocation MILP, VRPTW on evidence-carrying roads, shelter MILP |
| D Infrastructure | Which projects, in which years, within capital ceilings, with what risk? | appraisal, MCA, multi-year portfolio MILP, Monte Carlo |
| E Digital government | Which systems connect, under which agreements, with which controls? | governed gateway, PDP, maturity and control assessments |

All five share one ontology, one governance envelope, one optimisation contract, one audit ledger, one scenario
manager and one platform. The rest of the course builds them in that order.

```python
import sys
sys.path[:0] = ["quflow-government"]
import quflow_government as qg
print("SDK", qg.__version__)
for name, role in qg.MODULES.items():
    print(f"  {name:<20} {role}")
```

*Verified output (executed at build, 0.80s):*

```text
SDK 0.2.0
  public_resources     Module A (§4)
  transport            Module B (§5)
  emergency            Module C (§6)
  infrastructure       Module D (§7)
  digital_government   Module E (§8)
  optimisation         shared optimisation engine (§9)
  scenarios            scenario manager (§9.4)
  ml                   AI layer and governance (§10)
  quantum              quantum research (§11)
  platform             REST API (§12.3)
  client               SDK client (§12.2)
  cli                  CLI (§12.4)
  studio               Studio IA (§13)
  integrations         standards and connectors (§15–16)
  coordination         §17
  architecture         §2.7, §14, §18, §22–24
  reference_projects   §19
  failure_tests        §20
  guardrails           §21
```

## 0.3 Recommendations, not decisions

§21.1 lists actions the platform must never take on its own: approving expenditure, changing appropriations,
awarding contracts, determining entitlement, denying essential services, making final emergency-command or planning
decisions, law-enforcement actions, and issuing credentials. The guardrail is code, not a promise:

```python
from quflow_government.guardrails import require_authorised_decision
from quflow_government.exceptions import GuardrailViolation
try:
    require_authorised_decision("approve_expenditure")
except GuardrailViolation as e:
    print("refused:", e)
print(require_authorised_decision("approve_expenditure", decided_by="CEC Finance (illustrative)", authority="PFM regulations (illustrative)",
                                  recommendation_id="ALLOC-2027-01"))
```

*Verified output (executed at build, 0.00s):*

```text
refused: QUFlow cannot approve public expenditure (§21.1); an authorised official must take and record the decision in the authoritative system
{'action': 'approve_expenditure', 'decided_by': 'CEC Finance (illustrative)', 'authority': 'PFM regulations (illustrative)', 'recommendation_id': 'ALLOC-2027-01', 'executed_by_quflow': False, 'note': 'decision recorded; execution happens in the authoritative system'}
```

The second call does not spend anything. It returns a **decision record** that the authoritative financial system
executes. `executed_by_quflow` is always `False`.

## 0.4 Five principles used in every chapter

1. **Public value first.** Objectives are service outcomes (coverage, access, response time), not just lower spending.
2. **Hard rules stay hard.** Appropriations, funding restrictions, capacity, qualifications, safety minimums and
   command authority are never traded for a better objective value. When they conflict, the answer is INFEASIBLE,
   with the conflicting rules named.
3. **Honest status.** OPTIMAL and INFEASIBLE need a proof. A heuristic says FEASIBLE. Unmet need says PARTIAL.
4. **Evidence labels.** OBSERVED, PREDICTION, OPTIMISED, SIMULATED and UNVERIFIED_REPORT are never mixed up. A forecast
   is not a count, and a social-media report is not an incident.
5. **No hidden weights.** Priorities are an ordered list or documented weights with an approver. Political criteria
   and demographic proxies are refused.

## 0.5 Differentiation without overclaiming (§17)

QUFlow is not the first platform for digital government. Large cloud, ERP, GIS, workflow and transport-modelling
vendors exist, and many institutions already use them. The opportunity examined in this course is narrower:

- reusable optimisation across agencies;
- open, governed integration;
- explainability and audit by default;
- deployment that fits institutions with very different digital maturity.

The competitor matrix in Part 8 is a research instrument whose cells start as "to verify". It is not a set of
findings.

## 0.6 How the labs map to the course

Each chapter ends with the use case whose 50 labs (5 templates × 10 data variants) rebuild its components. The first
template of each use case derives something from first principles and checks it against the SDK. Examples: the
Gini coefficient, the 2SFCA ratio, the connection scan, the critical path, NPV, and Mosca's inequality.

---

# Part 1 — The shared foundation (§3, §9)

## Chapter 1 — Governance metadata, classification, provenance and audit

### 1.1 The governance envelope (§3.8)

Every record carries the same governance envelope:

- **identity:** identifier, institution and tenant;
- **classification:** sensitivity level;
- **ownership:** owner and steward;
- **origin:** source system and external id;
- **timing:** collection and effective dates;
- **location:** geographic reference;
- **quality and version:** quality status and data version;
- **policies:** access and retention;
- **legal basis or authorised purpose**;
- **history:** provenance, approval status and change history.

`GovernanceMetadata.validate()` lists what is missing instead of failing silently. It also checks two rules that
matter in government: personal data needs a recorded legal basis, and it may not sit below CONFIDENTIAL.

```python
from quflow_government.core import GovernanceMetadata, ClassificationScheme
m = GovernanceMetadata("rec-1", "county-tenant", "county_health", classification="INTERNAL", data_owner="Director of Health",
                       source_system="HMIS export", retention_policy="7 years (illustrative)", contains_personal_data=True)
print(m.validate())
m.change("classification", "CONFIDENTIAL", actor="data_steward_1", reason="contains patient-level fields")
m.change("legal_basis", "public health duty (illustrative)", actor="dpo", reason="lawful basis recorded")
print(m.validate(), "| version", m.version, "| changes", [(c.field, c.new) for c in m.change_history])
```

*Verified output (executed at build, 0.00s):*

```text
['personal data without a recorded legal basis / authorised purpose', 'personal data classified below CONFIDENTIAL']
[] | version 3 | changes [('classification', 'CONFIDENTIAL'), ('legal_basis', 'public health duty (illustrative)')]
```

### 1.2 A configurable classification scheme

Jurisdictions name their levels differently. The SDK only requires that the levels are **ordered**, so that "may a
user cleared to X read Y?" is a comparison. Combined data takes the highest classification of its inputs; there is
never an automatic downgrade.

```python
s = ClassificationScheme()
print(s.levels)
print("CONFIDENTIAL reads INTERNAL:", s.dominates("CONFIDENTIAL", "INTERNAL"), "| INTERNAL reads RESTRICTED:", s.dominates("INTERNAL", "RESTRICTED"))
print("combined:", s.max("PUBLIC", "CONFIDENTIAL", "INTERNAL"))
custom = ClassificationScheme(("OPEN", "OFFICIAL", "OFFICIAL_SENSITIVE", "SECRET"), name="example national scheme")
print(custom.dominates("OFFICIAL_SENSITIVE", "OFFICIAL"))
```

*Verified output (executed at build, 0.00s):*

```text
('PUBLIC', 'INTERNAL', 'CONFIDENTIAL', 'RESTRICTED', 'HIGHLY_SENSITIVE')
CONFIDENTIAL reads INTERNAL: True | INTERNAL reads RESTRICTED: False
combined: CONFIDENTIAL
True
```

### 1.3 Money, units and provenance

- **Money:** currency-strict, using an ISO 4217 registry. "KSH" is refused because Kenya's code is KES.
- **Fingerprints:** a SHA-256 hash of a canonical JSON encoding. Equal inputs give equal fingerprints, which is what
  makes a scenario reproducible.
- **Provenance:** a record carries an evidence label, so a forecast can never be presented as a measurement.

```python
from quflow_government.core import Money, fingerprint, Provenance
from quflow_government.exceptions import ValidationError
print(Money(1250000, "KES") + Money(250000.505, "KES"))
try:
    Money(10, "KSH")
except ValidationError as e:
    print("refused:", e)
print(fingerprint({"b": 1, "a": [1.0, 2]}) == fingerprint({"a": [1, 2.0], "b": 1}))
p = Provenance("county HMIS (synthetic)", "quasi-Poisson forecast", evidence="PREDICTION", parameters={"horizon": 3})
print(p.to_dict()["evidence"])
try:
    Provenance("x", "y", evidence="FACT")
except ValueError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
KES 1,500,000.50
refused: 'KSH' is not a supported ISO 4217 code (did you mean KES for Kenya?); use register_currency() to add a genuine code
True
PREDICTION
refused: unknown evidence label 'FACT'; use one of ('OBSERVED', 'CALCULATED', 'PREDICTION', 'SIMULATED', 'OPTIMISED', 'MODEL_ESTIMATE', 'UNVERIFIED_REPORT')
```

### 1.4 The tamper-evident audit ledger

Each event stores the hash of the previous one: h_i = SHA256(payload_i ‖ h_{i−1}). Editing any past event changes its
hash and breaks every link after it, so `verify()` reports the **first** broken position. The ledger is
tamper-*evident*, not tamper-proof. Production anchors the head hash elsewhere, for example in WORM storage or a
second institution's log.

```python
from quflow_government.audit import AuditLedger
L = AuditLedger()
for actor, action in [("planner_1", "allocation.proposed"), ("cec_finance", "approval.decided"), ("system", "report.generated")]:
    L.record(actor, action, "ALLOC-2027-01")
print(len(L), L.verify(), L.head[:16])
L.events[1].details["note"] = "edited later"
print("after tampering:", L.verify())
```

*Verified output (executed at build, 0.00s):*

```text
3 (True, None) 0731ffe3bd6a743f
after tampering: (False, 1)
```

## Chapter 2 — The shared ontology (§3.1–3.7)

### 2.1 Institutions and versioned geography

Institutions form a hierarchy: nation → ministry → agency, and county → department. Typed relationships such as
MUTUAL_AID, DATA_SHARING and FUNDING connect them across the hierarchy.

Administrative boundaries change, so each area has a **boundary version** and a validity period. A crosswalk moves
aggregates from old areas to new ones with shares that sum to 1 for each old area, so totals are preserved exactly.

```python
from quflow_government.ontology import Institution, InstitutionRegistry, AdministrativeArea, BoundaryRegistry
I = InstitutionRegistry()
I.add(Institution("ng", "National Government", "NATIONAL_GOVERNMENT"))
I.add(Institution("mjini", "Mjini County (synthetic)", "COUNTY_GOVERNMENT", "ng"))
I.add(Institution("mjini_health", "County Health Department", "COUNTY_DEPARTMENT", "mjini"))
I.add(Institution("neighbour", "Neighbour County (synthetic)", "COUNTY_GOVERNMENT", "ng"))
I.relate("mjini", "neighbour", "MUTUAL_AID")
print(I.path("mjini_health"), "| within county:", I.is_within("mjini_health", "mjini"), "| mutual aid:", I.related("mjini", "MUTUAL_AID"))
B = BoundaryRegistry()
B.add(AdministrativeArea("w1", "Ward 1", "WARD", population=12000, boundary_version="v2019", valid_to="2027-01-01"))
B.add(AdministrativeArea("w1", "Ward 1", "WARD", population=8000, boundary_version="v2027", valid_from="2027-01-01"))
B.add(AdministrativeArea("w9", "Ward 9 (new)", "WARD", population=4000, boundary_version="v2027", valid_from="2027-01-01"))
print([a.id for a in B.as_of("2026-06-01")], [a.id for a in B.as_of("2027-06-01")])
print(BoundaryRegistry.crosswalk({"w1": 300.0}, {("w1", "w1"): 0.65, ("w1", "w9"): 0.35}))
```

*Verified output (executed at build, 0.01s):*

```text
National Government > Mjini County (synthetic) > County Health Department | within county: True | mutual aid: ['neighbour']
['w1'] ['w1', 'w9']
{'w1': 195.0, 'w9': 105.0}
```

### 2.2 One entity graph for five modules

§3.3–3.7 list about a hundred entity types, from budget lines to bus stops, shelters, bridges and APIs. Avoiding
"five isolated data models" means that a bus stop can **serve** a clinic, a project can **upgrade** a road segment
and a clinic can **depend on** a health information system, all in one graph. Relations are typed: a ward cannot
"serve" a clinic.

```python
from quflow_government.ontology import GovGraph, make_entity, KINDS
print({d: len(k) for d, k in KINDS.items()})
g = GovGraph()
for kind, eid in [("ADMINISTRATIVE_AREA", "kanga"), ("PUBLIC_FACILITY", "kanga_clinic"), ("BUS_STOP", "KJ"), ("ROAD_SEGMENT", "kanga_road"),
                  ("PROJECT", "road_upgrade"), ("SYSTEM", "hmis")]:
    g.add(make_entity(kind, eid, "t", "mjini", "owner (synthetic)"))
g.link("kanga_clinic", "LOCATED_IN", "kanga"); g.link("KJ", "SERVES", "kanga_clinic"); g.link("KJ", "DEPENDS_ON", "kanga_road")
g.link("road_upgrade", "UPGRADES", "kanga_road"); g.link("kanga_clinic", "DEPENDS_ON", "hmis")
for row in g.cross_domain_links():
    print("  ", row)
print("if the road fails:", g.impact("kanga_road"))
print(g.check()["ok"])
```

*Verified output (executed at build, 0.00s):*

```text
{'public_resources': 23, 'transport': 24, 'emergency': 22, 'infrastructure': 19, 'digital_government': 24, 'shared': 3}
   ('KJ', 'SERVES', 'kanga_clinic', 'transport', 'public_resources')
   ('kanga_clinic', 'DEPENDS_ON', 'hmis', 'public_resources', 'digital_government')
   ('road_upgrade', 'UPGRADES', 'kanga_road', 'public_resources', 'transport')
if the road fails: {'public_resources': ['kanga_clinic'], 'transport': ['KJ']}
True
```

The impact query follows dependencies. If the road fails, the bus stop that depends on it is affected, and so is
the clinic that the stop serves. This is the shared model at work: a transport fact reaches a health service.

## Chapter 3 — The shared optimisation engine (§9)

### 3.1 The contract and the status vocabulary

Every solver returns an `OptimisationResult` whose `contract()` lists all twenty §9.3 items. The status is the
strongest one the *evidence* supports:

| Status | Evidence needed |
|---|---|
| OPTIMAL | LP certificate, closed branch-and-bound gap, exact algorithm or exhaustive search |
| INFEASIBLE | solver certificate or exhaustive search |
| FEASIBLE | every hard constraint satisfied, optimality not proven |
| PARTIAL | hard constraints hold, but some demand is unserved |
| TIME_LIMIT / SOLVER_FAILURE / UNBOUNDED | reported as they are, never hidden |

`Model` builds MILPs from *named, typed* constraints. Legal, safety, physical, contract and capacity rows are never
relaxed by the SDK. When a model is infeasible, `explain_infeasible` runs a deletion filter to find an **irreducible
infeasible subset** (IIS): the constraints cannot all hold, but removing any one restores feasibility.

```python
from quflow_government.optimisation import Model, explain_infeasible
M = Model("toy_allocation", sense="max")
x = {w: M.var(f"x[{w}]", 0) for w in ("kanga", "lakeside")}
M.add("budget", {x["kanga"]: 1, x["lakeside"]: 1}, "<=", 100, "legal", "authorised budget")
M.add("mandate_kanga", {x["kanga"]: 1}, ">=", 70, "legal", "mandated minimum in Kanga")
M.add("mandate_lake", {x["lakeside"]: 1}, ">=", 40, "policy", "council target for Lakeside")
M.objective({x["kanga"]: 1.0, x["lakeside"]: 1.2})
r = M.solve()
print(r.status.value, r.solution_quality)
why = explain_infeasible(M)
print("IIS:", [i["constraint"] for i in why["iis"]], "| relaxable:", why["relaxable"])
```

*Verified output (executed at build, 1.12s):*

```text
INFEASIBLE proven infeasible: no plan satisfies every hard constraint
IIS: ['budget', 'mandate_kanga', 'mandate_lake'] | relaxable: ['mandate_lake']
```

The IIS separates the legal rows, which only a competent authority can change, from the council target, which is
policy. That tells officials *what* would have to give, without the SDK giving it away.

### 3.2 Location-allocation and accessibility

**p-median.** Open p sites to minimise Σᵢ popᵢ·dᵢⱼ, where each area i is assigned to an open site j.

**Maximal covering.** Open p sites to maximise the population within a travel standard.

**Two-step floating catchment area (2SFCA).** It measures how much supply each person can reach:

- step 1: each site's supply per person in its catchment, Rⱼ = Sⱼ / Σ_{i: dᵢⱼ≤d₀} Pᵢ;
- step 2: each area's accessible supply, Aᵢ = Σ_{j: dᵢⱼ≤d₀} Rⱼ.

```python
import itertools, numpy as np
from quflow_government.optimisation import p_median, max_coverage, two_step_fca
rng = np.random.default_rng(1)
P, S = rng.uniform(0, 10, (8, 2)), rng.uniform(0, 10, (5, 2))
D = np.linalg.norm(P[:, None] - S[None], axis=2) * 6           # minutes
pop = rng.integers(500, 5000, 8)
pm = p_median(D, pop, 2)
brute = min(itertools.combinations(range(5), 2), key=lambda c: sum(pop[i] * min(D[i, j] for j in c) for i in range(8)))
print("p-median", pm["status"], pm["open"], "brute force", list(brute), "| mean minutes", round(pm["mean_distance"], 1))
mc = max_coverage(D, pop, 2, 25)
print("max coverage", mc["open"], f"covers {mc['coverage_share']:.0%}", "| unreachable within 25 min:", mc["unreachable_within_standard"])
f = two_step_fca(D, [40, 25, 30, 10, 20], pop, 25)
print("2SFCA per 1,000:", [round(1000 * a, 2) for a in f["access"]], "| zero access:", f["zero_access_areas"])
```

*Verified output (executed at build, 0.05s):*

```text
p-median OPTIMAL [1, 3] brute force [1, 3] | mean minutes 17.9
max coverage [1, 2] covers 71% | unreachable within 25 min: []
2SFCA per 1,000: [1.49, 1.49, 6.82, 11.19, 4.46, 11.19, 1.49, 6.82] | zero access: []
```

### 3.3 Networks, scheduling and decisions under uncertainty

The engine also provides:

- **network flow:** minimum-cost flow, with unmet demand reported as PARTIAL, and max-flow/min-cut;
- **scheduling:** CPM, resource-constrained scheduling (a heuristic labelled FEASIBLE, and an exact time-indexed
  MILP), and schedule risk;
- **decisions under uncertainty:** Pareto fronts, robust choice (worst case, minimax regret and expected value, with
  ties reported), simulation optimisation with common random numbers, a complete CSP search and convex QP.

```python
from quflow_government.optimisation import Activity, cpm, rcpsp_serial, rcpsp_exact, robust_choice, min_cost_flow
A = [Activity("design", 3, [], {"engineers": 2}), Activity("tender", 2, ["design"], {"engineers": 1}),
     Activity("site_prep", 4, ["design"], {"engineers": 2}), Activity("works", 1, ["tender", "site_prep"], {"engineers": 1})]
c = cpm(A)
print("CPM duration", c["duration"], "critical", c["critical"], "| with 2 engineers: heuristic", rcpsp_serial(A, {"engineers": 2})["makespan"],
      "exact", rcpsp_exact(A, {"engineers": 2})["makespan"])
print(min_cost_flow({"store": 500, "kanga": -300, "lake": -300}, [("store", "kanga", 400, 2), ("store", "lake", 150, 3)], unmet_penalty=1000))
print(robust_choice({"repair": {"dry": 40, "flood": 5}, "rebuild": {"dry": 30, "flood": 30}}, {"dry": 0.7, "flood": 0.3}))
```

*Verified output (executed at build, 0.01s):*

```text
CPM duration 8.0 critical ['design', 'site_prep', 'works'] | with 2 engineers: heuristic 10 exact 10
{'status': 'PARTIAL', 'flow': {('store', 'kanga'): 300.0, ('store', 'lake'): 150.0}, 'cost': 1050.0, 'unmet': {'lake': 150.0}, 'proof': 'network simplex (exact)'}
{'max_regret': {'repair': 25, 'rebuild': 10}, 'worst_case': {'repair': 5, 'rebuild': 30}, 'minimax_regret_choice': 'rebuild', 'maximin_choice': 'rebuild', 'ties': {}, 'expected': {'repair': 29.5, 'rebuild': 30.0}, 'expected_value_choice': 'rebuild'}
```

Here rebuild wins on every criterion: expected value 30.0 against 29.5, worst case 30 against 5, and maximum regret
10 against 25. Make floods rarer and the criteria disagree:

```python
r2 = robust_choice({"repair": {"dry": 40, "flood": 5}, "rebuild": {"dry": 30, "flood": 30}}, {"dry": 0.8, "flood": 0.2})
print("expected", r2["expected"], "-> best", r2["expected_value_choice"], "| maximin", r2["maximin_choice"], "| minimax regret", r2["minimax_regret_choice"])
```

*Verified output (executed at build, 0.00s):*

```text
expected {'repair': 33.0, 'rebuild': 30.0} -> best repair | maximin rebuild | minimax regret rebuild
```

At a 20% flood probability, repair has the higher expected value (33 against 30), but rebuild still has the better
worst case and the lower regret. A single criterion would hide that disagreement, so all three are reported, and the
risk attitude is the decision-maker's to choose.

**Labs:** use cases 1–3 rebuild the envelope checks, the hash chain, the crosswalk, the entity graph, the IIS and the
location models from first principles.

---

# Part 2 — Module A: public-resource allocation and service planning (§4)

## Chapter 4 — Budgets, funding rules and demand forecasting

### 4.1 Money is not fungible in government

A county does not hold one pot of money. It holds:

- an **equitable share** that may fund most programmes;
- a **conditional health grant** that may only fund primary health care;
- a **development-partner water fund** restricted to rural water in four named wards.

On top of these sources sit **appropriations**, the legal ceilings per programme. A plan that moves grant money to
another programme is not a cheaper plan; it is an unlawful one. `FundingSource.permits` and `Budget.check_plan`
encode these rules, and every allocation the optimiser produces is re-checked by them independently.

```python
from quflow_government import demo
from quflow_government.public_resources import ExecutionLedger
B = demo.budget()
print("budget issues:", B.validate())
for s in B.sources:
    print(f"  {s.id:<16} {s.amount/1e6:>6.1f}M  programmes={s.allowed_programmes} categories={s.allowed_categories} areas={s.allowed_areas}")
plan = [{"programme": "rural_water", "source": "health_grant", "amount": 5e6},
        {"programme": "rural_water", "source": "water_partner", "amount": 2e6, "area": "town_centre"},
        {"programme": "rural_water", "source": "equitable_share", "amount": 75e6}]
for issue in B.check_plan(plan):
    print("  plan issue:", issue)
```

*Verified output (executed at build, 0.00s):*

```text
budget issues: []
  equitable_share   140.0M  programmes=None categories=['PROGRAMME', 'OPERATIONAL'] areas=None
  health_grant       45.0M  programmes=['phc'] categories=None areas=None
  water_partner      30.0M  programmes=['rural_water'] categories=None areas=['kanga', 'lakeside', 'rural_east', 'rural_north']
  plan issue: health_grant may fund only programmes ['phc']
  plan issue: water_partner is restricted to areas ['kanga', 'lakeside', 'rural_east', 'rural_north']
  plan issue: programme rural_water exceeds its appropriation: 82,000,000 > 70,000,000
```

Budget *execution* separates commitments from spending. A line can be fully committed long before it is spent, and
nothing may be paid that was not committed:

```python
L = ExecutionLedger({"phc": 100e6, "rural_water": 70e6})
L.commit("phc", 82e6); L.spend("phc", 51e6); L.commit("rural_water", 30e6); L.spend("rural_water", 12e6)
for k, v in L.report().items():
    print(k, {m: round(x, 3) for m, x in v.items()})
```

*Verified output (executed at build, 0.00s):*

```text
phc {'allocated': 100000000.0, 'committed': 82000000.0, 'spent': 51000000.0, 'commitment_rate': 0.82, 'execution_rate': 0.51, 'uncommitted': 18000000.0}
rural_water {'allocated': 70000000.0, 'committed': 30000000.0, 'spent': 12000000.0, 'commitment_rate': 0.429, 'execution_rate': 0.171, 'uncommitted': 40000000.0}
```

### 4.2 Forecasting service demand from aggregates (§4.3)

For ward *a* and month *t*:

  E[visits] = population_a × rate_a × seasonal_t × (1 + g)^(t/12)

- The rate is estimated from history with the **same population denominator** (same boundary version and year).
- The seasonal index has mean 1.
- Intervals use a quasi-Poisson dispersion φ = Σ (y − μ)²/μ / (n − 1), floored at 1. A noisy history therefore
  gives honestly wider intervals than a Poisson model would claim.

The output carries the label PREDICTION and a list of **limitations**. A ward without a population figure is
reported as not computed, never filled in.

```python
from quflow_government.public_resources import AreaHistory, forecast_service_demand, backtest
H = demo.histories() + [AreaHistory("new_settlement", None, None, "v2027", [120, 135])]
f = forecast_service_demand(H, horizon=3, growth=0.03)
print("next 3 months, county total:", [round(x) for x in f["total_expected"]])
for a in ("town_centre", "rural_east"):
    r = f["areas"][a]
    print(f"  {a:<12} rate/capita {r['rate_per_capita']:.4f} dispersion {r['dispersion']:.2f} month1 "
          f"{r['forecast'][0]['expected']:.0f} [{r['forecast'][0]['lower']:.0f}, {r['forecast'][0]['upper']:.0f}] pressure {r['pressure']:.2f}")
print("pressure ranking:", [(a, round(p, 2)) for a, p in f["pressure_ranking"]])
print("not computed:", f["not_computed"], f["limitations"])
print("backtest (rural_east, 6-month hold-out):", {k: round(v, 3) if isinstance(v, float) else v for k, v in backtest(demo.histories()[4].counts, 14000, 6).items()})
```

*Verified output (executed at build, 0.01s):*

```text
next 3 months, county total: [15587, 16586, 17291]
  town_centre  rate/capita 0.1175 dispersion 1.00 month1 6147 [6018, 6276] pressure 1.05
  rural_east   rate/capita 0.0785 dispersion 1.00 month1 1115 [1060, 1170] pressure 1.78
pressure ranking: [('rural_east', 1.78), ('kanga', 1.45), ('lakeside', 1.17), ('market_ward', 1.17), ('town_centre', 1.05)]
not computed: ['new_settlement'] {'new_settlement': ['population denominator missing']}
backtest (rural_east, 6-month hold-out): {'mae': 25.517, 'mape': 0.025, 'interval_coverage': 1.0, 'naive_mae': 117.767, 'beats_naive': True}
```

*Pressure* is the peak forecast divided by capacity. Above 1, the facility cannot meet the expected demand. Here
Rural East has the highest pressure at 1.78: its clinic can serve 700 visits a month, and the forecast rises to about
1,250 in the third month. Rural North has no capacity record, so it gets no pressure figure; the gap is visible, not
guessed.

The backtest holds out the last six months and compares the model with a naive mean. For Rural East the seasonal
model's mean absolute error is 25.5 visits against 117.8 for the naive mean, and the 90% intervals cover all six
held-out months. The labs make you read the backtest before trusting a forecast; on short or flat histories the
seasonal model does not always win.

Using the wrong denominator is refused:

```python
from quflow_government.exceptions import ValidationError
try:
    forecast_service_demand([AreaHistory("ward_x", 9000.0, 2025, "v2027", [300, 310, 290], count_boundary_version="v2019")])
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: ward_x: counts use boundary version v2019 but the population uses v2027; crosswalk first (incorrect population denominator)
```

## Chapter 5 — Allocation optimisation and staff deployment (§4.4)

### 5.1 The model

Service cells are (programme, ward) pairs. The decision variables are x[c,f] ≥ 0, the shillings from source f spent on
cell c, created only where f legally permits c.

  served[c] = Σ_f x[c,f] / unit_cost[c]

**Hard constraints:**

- funding-source amounts and restrictions;
- programme appropriations;
- the total authorised budget;
- served ≤ demand;
- served ≤ facility capacity;
- served ≥ mandated minimum share × demand.

**Objectives,** optimised **lexicographically** in an order the institution states:

1. **equity:** maximise the lowest ratio served / achievable demand, where achievable demand = min(demand, capacity).
   Capacity is a physical limit that funding cannot lift, so it must not mask how fairly the money is spread.
2. **service_coverage:** maximise total service units.
3. **operational_efficiency:** minimise spending at the levels already secured.
4. **preserve_flexible_funds** (optional): use restricted and conditional money first.

There are no hidden weights. Each stage's value is reported, so the cost of a lower priority is visible.

```python
from quflow_government.public_resources import optimise_allocation
r = optimise_allocation(demo.budget(), demo.cells())
print(r["status"], r["decision_status"], "| stages:", [(s["objective"], round(s["value"], 3)) for s in r["stages"]])
print("source use (M):", {k: round(v / 1e6, 2) for k, v in r["source_use"].items()}, "| unmet units:", round(r["unmet_demand"]))
print("binding legal limits:", [b["constraint"] for b in r["binding_constraints"]])
print("warnings:", r["warnings"])
for c in r["cells"]:
    print(f"  {c['cell']:<24} coverage {c['coverage_before']:.2f} -> {c['coverage_after']:.2f}  binding {c['binding']}")
print("independent re-check of the plan:", demo.budget().check_plan([{"programme": a["programme"], "source": a["source"], "amount": a["amount"], "area": a["area"]} for a in r["allocation"]]))
```

*Verified output (executed at build, 0.04s):*

```text
PARTIAL RECOMMENDATION | stages: [('equity', 0.995), ('service_coverage', 61501.68), ('operational_efficiency', 116814860.486)]
source use (M): {'equitable_share': 86.81, 'health_grant': 0.0, 'water_partner': 30.0} | unmet units: 3698
binding legal limits: ['source[water_partner]', 'appropriation[rural_water]']
warnings: ["restricted/conditional source health_grant is 100% unused; check whether it lapses and whether it can substitute flexible funds (objective 'preserve_flexible_funds')"]
  phc@town_centre          coverage 0.70 -> 1.00  binding ['demand[phc@town_centre]']
  phc@market_ward          coverage 0.70 -> 0.94  binding ['capacity[phc@market_ward]']
  phc@kanga                coverage 0.70 -> 0.78  binding ['capacity[phc@kanga]']
  phc@lakeside             coverage 0.70 -> 0.94  binding ['capacity[phc@lakeside]']
  phc@rural_east           coverage 0.64 -> 0.64  binding ['capacity[phc@rural_east]']
  phc@rural_north          coverage 0.70 -> 1.00  binding ['demand[phc@rural_north]']
  rural_water@kanga        coverage 0.30 -> 0.99  binding []
  rural_water@lakeside     coverage 0.30 -> 0.99  binding []
  rural_water@rural_east   coverage 0.13 -> 0.99  binding []
  rural_water@rural_north  coverage 0.06 -> 0.99  binding []
independent re-check of the plan: []
```

Read the result carefully:

- **The water appropriation binds.** The 70M ceiling is reached, which is why rural water stops short of full
  coverage even though flexible money is left over. Under equity-first the shortfall is shared, so every water cell
  ends at 99.5%. Only the competent authority can raise an appropriation; the SDK reports the limit and does not lift
  it.
- **Capacity, not money, limits PHC.** The binding rows on Market, Kanga, Lakeside and Rural East are facility
  capacity. Rural East stays at 64% because its clinic is already full.
- **The conditional grant is idle.** The 45M PHC grant is unused because flexible money was spent on PHC instead.
  Conditional grants that go unused may lapse, so the result warns about it.

Adding the optional stage fixes the second point without changing service levels:

```python
r2 = optimise_allocation(demo.budget(), demo.cells(), ("equity", "service_coverage", "preserve_flexible_funds", "operational_efficiency"))
print({k: round(v / 1e6, 2) for k, v in r2["source_use"].items()}, "| unmet", round(r2["unmet_demand"]), "| warnings", r2["warnings"])
```

*Verified output (executed at build, 0.06s):*

```text
{'equitable_share': 41.81, 'health_grant': 45.0, 'water_partner': 30.0} | unmet 3698 | warnings []
```

### 5.2 Priorities change outcomes: make the trade-off visible (§4.5)

In a constrained year (flexible funds cut to 20M), the order of priorities matters a great deal:

```python
tight = demo.budget(); tight.sources[0].amount, tight.total_authorised = 20e6, 95e6
for order in (("equity", "service_coverage", "operational_efficiency"), ("service_coverage", "equity", "operational_efficiency")):
    t = optimise_allocation(tight, demo.cells(), order)
    print(f"{order[0]:<17} min coverage {t['distribution']['min_coverage_after']:.0%}  units {sum(c['served'] for c in t['cells']):,.0f}  "
          f"gini {t['distribution']['gini_coverage_after']:.3f}  worse-off {t['cells_worse_than_before']}")
```

*Verified output (executed at build, 0.09s):*

```text
equity            min coverage 60%  units 55,071  gini 0.081  worse-off ['phc@rural_east']
service_coverage  min coverage 20%  units 56,501  gini 0.172  worse-off []
```

- **Equity first:** every cell gets at least 60% of its achievable demand, and 55,071 units are served.
- **Coverage first:** 56,501 units are served, but some cells fall to the 20% mandated floor.

Neither answer is "right". The choice belongs to the authorised body, and the SDK makes the price of each choice
explicit: about 1,430 service units for 40 points of minimum coverage. Note that equity-first leaves one cell worse
off than before. That consequence is reported, not hidden.

### 5.3 When the rules conflict

If a mandate cannot be met within the law and the capacity, the answer is INFEASIBLE, and the result names the
conflicting rules:

```python
B3 = demo.budget(); B3.programmes[0].minimum_service_share = 0.95
r3 = optimise_allocation(B3, demo.cells())
print(r3["status"], [(i["constraint"], i["kind"]) for i in r3["why"]["iis"]])
print(r3["alternatives"])
```

*Verified output (executed at build, 0.17s):*

```text
INFEASIBLE [('capacity[phc@rural_east]', 'capacity'), ('mandate[phc@rural_east]', 'legal')]
['raise a funding source or appropriation (an authorised budget decision)', 'reduce a mandated minimum share only through the competent authority', 'expand capacity in the areas listed']
```

A 95% PHC mandate collides with the physical capacity of the Rural East clinic. No amount of money fixes that
within the period. The alternatives are listed for the officials who can act on them.

### 5.4 Political criteria are refused (§21.2)

```python
from quflow_government.guardrails import check_allocation_criteria
from quflow_government.exceptions import GuardrailViolation
for crit in (["service_coverage", "travel_time"], ["votes_2022"], ["party_stronghold"], ["ethnic_share"], ["third_party_providers"]):
    try:
        print("accepted:", check_allocation_criteria(crit))
    except GuardrailViolation as e:
        print("refused :", str(e)[:110])
try:
    check_allocation_criteria(["coverage"], {"coverage": 0.7})
except GuardrailViolation as e:
    print("refused :", e)
```

*Verified output (executed at build, 0.00s):*

```text
accepted: ['service_coverage', 'travel_time']
refused : criteria ['votes_2022'] refer to political support or electoral outcomes; public resources follow documented s
refused : criteria ['party_stronghold'] refer to political support or electoral outcomes; public resources follow docume
refused : criteria ['ethnic_share'] are demographic proxies that must not determine allocations (§4.5: no arbitrary demo
accepted: ['third_party_providers']
refused : weights ['coverage'] have no documented basis and approver (hidden weighting is not allowed, §4.5)
```

The matching is whole-word: "third_party_providers" is not a political "party". Weights must name their legal or
policy basis and an approver; otherwise they count as hidden weighting.

### 5.5 Staff deployment

Staff deployment is an integer MILP over cadres and facilities:

- hard rules: availability per cadre, minimum staffing (a safety standard) and required qualifications;
- objective: maximise need covered first, then minimise transfers from current postings.

```python
from quflow_government.public_resources import StaffPool, deploy_staff
pools = [StaffPool("nurse", 18, ("nursing",)), StaffPool("clinical_officer", 6, ("clinical",))]
fac = {w: {"minimum": {"nurse": 2, "clinical_officer": 1}, "need": {"nurse": max(2, round(v[2] / 900)), "clinical_officer": max(1, round(v[2] / 2500))},
           "current": {"nurse": 4 if not v[1] else 2, "clinical_officer": 1}} for w, v in demo.WARDS.items()}
s = deploy_staff(pools, fac)
print(s["status"], s["plan"], "| gaps", s["gaps"], "| transfers", s["transfers"])
```

*Verified output (executed at build, 0.03s):*

```text
PARTIAL {'town_centre': {'nurse': 5, 'clinical_officer': 1}, 'market_ward': {'nurse': 4, 'clinical_officer': 1}, 'kanga': {'nurse': 3, 'clinical_officer': 1}, 'lakeside': {'nurse': 2, 'clinical_officer': 1}, 'rural_east': {'nurse': 2, 'clinical_officer': 1}, 'rural_north': {'nurse': 2, 'clinical_officer': 1}} | gaps {'town_centre': {'nurse': 2, 'clinical_officer': 1}} | transfers 2
```

## Chapter 6 — Equity analysis, performance and expenditure scenarios (§4.5–4.8)

### 6.1 Measuring access and disparity

- **Accessibility:** travel time from each ward to its nearest facility, the population share within a standard,
  and rural versus urban figures.
- **Population-weighted Gini:** 0 is perfect equality; values towards 1 mean concentration.
- **Theil T index:** decomposes inequality exactly into *between*-group and *within*-group parts, for example rural
  against urban.

```python
from quflow_government.public_resources import accessibility, gini, theil
net = demo.road_network()
wards = list(demo.WARDS)
M, _ = net.travel_matrix(wards + ["hospital"])
acc = accessibility([[row[-1]] for row in M[:-1]], [demo.WARDS[w][0] for w in wards], 45, wards, [demo.WARDS[w][1] for w in wards])
print("minutes to hospital:", acc["nearest"])
print(f"within 45 min: {acc['share_within_standard']:.1%} | rural {acc['rural_share_within_standard']:.1%} | urban {acc['urban_share_within_standard']:.1%}")
print("underserved:", acc["underserved"])
cap_per_1000 = [1000 * (v[3] or 0) / v[0] for v in demo.WARDS.values()]
print("gini of monthly clinic capacity per 1,000:", round(gini(cap_per_1000, [v[0] for v in demo.WARDS.values()]), 3))
t = theil(cap_per_1000, [v[0] for v in demo.WARDS.values()], ["rural" if v[1] else "urban" for v in demo.WARDS.values()])
print({k: (round(x, 4) if isinstance(x, float) else x) for k, x in t.items()})
```

*Verified output (executed at build, 0.00s):*

```text
minutes to hospital: {'town_centre': 15.0, 'market_ward': 8.0, 'kanga': 33.0, 'lakeside': 45.0, 'rural_east': 73.0, 'rural_north': 90.0}
within 45 min: 84.5% | rural 64.6% | urban 100.0%
underserved: [{'area': 'rural_east', 'population': 14000.0, 'nearest': 73.0}, {'area': 'rural_north', 'population': 9000.0, 'nearest': 90.0}]
gini of monthly clinic capacity per 1,000: 0.191
{'T': 0.0978, 'between': 0.0486, 'within': 0.0493, 'groups': ['rural', 'urban']}
```

Every urban resident is within 45 minutes of the hospital, compared with about two thirds of rural residents. Rural
East (73 min) and Rural North (90 min) are underserved.

### 6.2 Vulnerability indicators: only documented and lawful

A composite index is allowed only with a lawful basis, documented weights and an approver, and never with
demographic proxies:

```python
from quflow_government.public_resources import vulnerability_index
ind = {"distance_to_clinic_min": {"kanga": 33, "rural_east": 73, "rural_north": 90}, "households_without_piped_water": {"kanga": 0.62, "rural_east": 0.81, "rural_north": 0.9}}
doc = {k: {"basis": "county service standard (illustrative)", "approved_by": "Planning Committee (illustrative)"} for k in ind}
v = vulnerability_index(ind, {"distance_to_clinic_min": 0.5, "households_without_piped_water": 0.5}, doc, "statutory service planning duty (illustrative)")
print({a: round(x, 3) for a, x in v["score"].items()}, "|", v["caution"])
```

*Verified output (executed at build, 0.00s):*

```text
{'kanga': 0.0, 'rural_east': 0.69, 'rural_north': 1.0} | a composite summarises; the underlying indicators must be shown alongside it
```

### 6.3 Outputs are not outcomes (§4.6)

"Twelve facilities built" is an output. "Immunisation coverage rose because of the programme" is an outcome claim,
and it needs a baseline, a comparison and an attribution method:

```python
from quflow_government.public_resources import Indicator, assess_outcome_claim, programme_kpis
print(assess_outcome_claim(Indicator("o1", "facilities built", "OUTPUT", "count", 12)))
print(assess_outcome_claim(Indicator("o2", "immunisation coverage", "OUTCOME", "share", 0.82, baseline=0.70)))
print(assess_outcome_claim(Indicator("o3", "immunisation coverage", "OUTCOME", "share", 0.82, baseline=0.70, comparison=0.74,
                                     attribution_method="difference-in-differences against comparison wards")))
print(programme_kpis(spend=82e6, units=61500, demand=65000, capacity=63000, available_hours=8760, downtime_hours=300, allocated=100e6,
                     delivery_days=[3, 5, 8, 4, 6]))
```

*Verified output (executed at build, 0.00s):*

```text
{'indicator': 'o1', 'claim_supported': False, 'reason': 'output indicators show what was delivered, not whether outcomes improved'}
{'indicator': 'o2', 'claim_supported': False, 'reason': 'missing comparison, attribution method', 'change_from_baseline': 0.12}
{'indicator': 'o3', 'claim_supported': True, 'change_from_baseline': 0.12, 'estimated_effect': 0.07999999999999996, 'method': 'difference-in-differences against comparison wards', 'caution': 'an estimated effect under the stated method, not proof of causation'}
{'budget_execution': 0.82, 'cost_per_service_unit': 1333.3333333333333, 'capacity_utilisation': 0.9761904761904762, 'unmet_demand': 3500, 'unmet_share': 0.05384615384615385, 'asset_availability': 0.9657534246575342, 'median_delivery_days': 5, 'denominators': {'budget_execution': 'allocated budget', 'cost_per_service_unit': 'service units delivered', 'capacity_utilisation': 'service capacity', 'unmet_share': 'estimated demand'}}
```

The estimated effect (+8 points) is smaller than the raw change (+12) because coverage also rose by 4 points in the
comparison wards.

### 6.4 Expenditure scenarios (§4.7)

The nine §4.7 scenarios run on **one input snapshot**. Each scenario records its assumptions, and no scenario
approves anything:

```python
from quflow_government.public_resources import EXPENDITURE_SCENARIOS, run_expenditure_scenarios

def runner(shock):
    b = demo.budget()
    f = shock.get("budget_factor", 1.0)
    for s in b.sources:
        s.amount *= f
    b.total_authorised *= f
    cells = demo.cells()
    for c in cells:
        c.demand *= shock.get("demand_factor", 1.0)
        c.unit_cost *= shock.get("cost_factor", 1.0)
        if c.capacity is not None:
            c.capacity *= shock.get("capacity_factor", 1.0)
    r = optimise_allocation(b, cells)
    if r["status"] == "INFEASIBLE":
        return {"status": "INFEASIBLE", "conflict": [i["constraint"] for i in r["why"]["iis"]]}
    return {"status": r["status"], "min_coverage": round(r["distribution"]["min_coverage_after"], 3), "unmet": round(r["unmet_demand"])}

sc = run_expenditure_scenarios(runner, {"budget": "budget_2027", "cells": "demo"},
                               {k: EXPENDITURE_SCENARIOS[k] for k in ("baseline", "budget_reduction", "increased_demand", "inflation", "maintenance_backlog")})
for k, v in sc["scenarios"].items():
    print(f"  {k:<20} {v}")
```

*Verified output (executed at build, 0.42s):*

```text
  baseline             {'assumptions': {}, 'status': 'PARTIAL', 'min_coverage': 0.636, 'unmet': 3698}
  budget_reduction     {'assumptions': {'budget_factor': 0.85}, 'status': 'PARTIAL', 'min_coverage': 0.636, 'unmet': 3698}
  increased_demand     {'assumptions': {'demand_factor': 1.2}, 'status': 'INFEASIBLE', 'conflict': ['capacity[phc@rural_east]', 'mandate[phc@rural_east]']}
  inflation            {'assumptions': {'cost_factor': 1.12}, 'status': 'PARTIAL', 'min_coverage': 0.636, 'unmet': 5691}
  maintenance_backlog  {'assumptions': {'capacity_factor': 0.9}, 'status': 'INFEASIBLE', 'conflict': ['capacity[phc@rural_east]', 'mandate[phc@rural_east]']}
```

Read the scenarios against each other:

- **Budget reduction:** cutting all funds by 15% changes nothing. The binding limits are capacity and the water
  appropriation, not money. That is useful evidence in a budget hearing.
- **Increased demand and maintenance backlog:** both are INFEASIBLE. The Rural East clinic can no longer meet the 60%
  PHC mandate, and the IIS names exactly that capacity-mandate pair.
- **Inflation:** the plan stays feasible, but unmet demand rises from 3,698 to 5,691 units.

**Labs:** use cases 4–6 rebuild:

- the funding rules and the execution ledger;
- the quasi-Poisson forecast and its backtest;
- the allocation MILP, with an independent check;
- the lexicographic trade-off;
- Gini, Theil and the 2SFCA ratio, by hand;
- the outcome-claim test.

---

# Part 3 — Module B: public transport and mobility planning (§5)

## Chapter 7 — GTFS data and journey planning

### 7.1 GTFS is an interoperability standard, not an operations system

A GTFS Schedule feed is a set of CSV files:

- **agency:** includes the time zone;
- **stops:** with coordinates;
- **routes and trips;**
- **stop_times:** times may exceed 24:00:00 for trips after midnight;
- **calendar:** which days each service runs.

The sample feed describes a fictional county town. Route R1 runs Central Terminal → Market → Hospital → Kanga
Junction. R2 runs to the school and Lakeside. R3 is a 90-minute rural feeder from Kanga Junction to the Rural
Clinic. All routes run in both directions.

`validate` reports the §20 transport failures: missing files, duplicate stops, invalid coordinates, unknown references,
non-increasing stop times, implausible speeds and non-IANA time zones.

```python
from quflow_government.transport import load_feed, validate, samples, parse_time
F = load_feed(samples.feed_files())
v = validate(F)
print("valid:", v["valid"], v["counts"])
print("services on Monday 2027-03-01:", F.services_on("2027-03-01"), "| Sunday:", F.services_on("2027-03-07"))
print("R1 headways (min):", sorted(set(F.headways("2027-03-01", "R1"))), "| R3:", sorted(set(F.headways("2027-03-01", "R3"))))
print("25:10:00 on the 1 March service day is", F.to_local("2027-03-01", parse_time("25:10:00")))
bad = samples.feed_files()
bad["stops.txt"] += "\nMK,Market (copy),-0.105,34.758,1"
bad["stop_times.txt"] = bad["stop_times.txt"].replace("R1_a000,06:06:00,06:06:00,MK,2", "R1_a000,05:30:00,05:30:00,MK,2")
bad["agency.txt"] = bad["agency.txt"].replace("Africa/Nairobi", "EAT")
for e in validate(load_feed(bad))["errors"]:
    print("  error:", e)
```

*Verified output (executed at build, 0.11s):*

```text
valid: True {'agency.txt': 1, 'stops.txt': 7, 'routes.txt': 3, 'trips.txt': 216, 'stop_times.txt': 744, 'calendar.txt': 1}
services on Monday 2027-03-01: ['WK'] | Sunday: []
R1 headways (min): [15.0] | R3: [90.0]
25:10:00 on the 1 March service day is 2027-03-02 01:10:00+03:00
  error: agency_timezone: 'EAT' is not an IANA time-zone identifier (expected e.g. 'Africa/Nairobi')
  error: duplicate stop_id MK
  error: trip R1_a000 seq 2: arrival 05:30:00 is before the previous departure (incorrect timetable)
```

GTFS times count from "noon minus 12 hours" of the service day. That equals midnight except on daylight-saving
changeover days. Nairobi has no DST, but the SDK uses the rule so feeds from other countries work.

### 7.2 Earliest-arrival journeys: the Connection Scan Algorithm

Sort every connection of the day (departure, arrival, from stop, to stop, trip) by departure time, then scan it once:

- A connection is usable if you are already on its trip, or if you reach its stop in time to board. Boarding needs the
  minimum transfer time, unless the stop is the origin or you walked there.
- If a usable connection improves the arrival time at its destination stop, record it.

One pass gives the exact earliest arrival at every stop.

```python
from quflow_government.transport import TransitNetwork
N = TransitNetwork(F, "2027-03-01", min_transfer_s=180)
for o, d, t in (("SC", "HS", "07:00:00"), ("MK", "RC", "07:00:00"), ("RC", "CT", "07:00:00")):
    r = N.earliest_arrival(o, d, t)
    print(f"{o}->{d} at {t}: arrive {r['arrival']} ({r['travel_min']:.0f} min, wait {r['initial_wait_min']:.0f}, {r['transfers']} transfer)",
          [(l["route"], l["from"], l["to"], l["dep"], l["arr"]) for l in r["legs"]])
acc = TransitNetwork(F, "2027-03-01", accessible_only=True)
print("step-free SC->HS:", acc.earliest_arrival("SC", "HS", "07:00:00")["arrival"], "| step-free CT->LK:", acc.earliest_arrival("CT", "LK", "07:00:00"))
```

*Verified output (executed at build, 0.04s):*

```text
SC->HS at 07:00:00: arrive 07:43:00 (43 min, wait 13, 1 transfer) [('R2', 'SC', 'CT', '07:13:00', '07:20:00'), ('R1', 'CT', 'HS', '07:30:00', '07:43:00')]
MK->RC at 07:00:00: arrive 08:35:00 (95 min, wait 6, 1 transfer) [('R1', 'MK', 'KJ', '07:06:00', '07:22:00'), ('R3', 'KJ', 'RC', '08:00:00', '08:35:00')]
RC->CT at 07:00:00: arrive 08:19:00 (79 min, wait 10, 1 transfer) [('R3', 'RC', 'KJ', '07:10:00', '07:45:00'), ('R1', 'KJ', 'CT', '07:57:00', '08:19:00')]
step-free SC->HS: 07:43:00 | step-free CT->LK: {'status': 'INFEASIBLE', 'reason': 'origin or destination stop is not step-free accessible'}
```

The accessible network refuses Lakeside because its stop is not step-free. The SDK does not silently offer a journey
that a wheelchair user cannot make (§5.8).

### 7.3 Transfers that do not work

`transfer_check` lists each feeder arrival with the first connecting departure that can actually be caught:

```python
for row in N.transfer_check("R1", "R3", "KJ")[:6]:
    print(row)
```

*Verified output (executed at build, 0.01s):*

```text
{'arrive': '06:22:00', 'next_departure': '06:30:00', 'wait_min': 8.0, 'impossible_scheduled': None}
{'arrive': '06:37:00', 'next_departure': '08:00:00', 'wait_min': 83.0, 'impossible_scheduled': None}
{'arrive': '06:52:00', 'next_departure': '08:00:00', 'wait_min': 68.0, 'impossible_scheduled': None}
{'arrive': '07:07:00', 'next_departure': '08:00:00', 'wait_min': 53.0, 'impossible_scheduled': None}
{'arrive': '07:22:00', 'next_departure': '08:00:00', 'wait_min': 38.0, 'impossible_scheduled': None}
{'arrive': '07:37:00', 'next_departure': '08:00:00', 'wait_min': 23.0, 'impossible_scheduled': None}
```

R1 reaches Kanga Junction every 15 minutes, but R3 leaves only every 90 minutes. A passenger arriving at 06:37
waits 83 minutes. That is the **transfer burden** of a rural feeder that is not timed to the trunk route.

## Chapter 8 — Demand, frequencies, fleet, crew and electric buses

### 8.1 Observed counts versus inferred demand (§5.4)

Automatic passenger counts record only the people who travelled. Demand for trips that the timetable makes
impossible is invisible in them. The SDK therefore labels counts OBSERVED and model outputs INFERRED.

```python
from quflow_government.transport import from_counts, gravity_od, calibrate_beta
import numpy as np
c = from_counts(samples.OBSERVED_BOARDINGS["R1"], capacity_per_vehicle=70, vehicles_per_hour=[4] * 24)
print({k: v for k, v in c.items() if k in ("evidence", "total", "peak_hour", "peak_boardings", "overcrowded_hours")})
O = [18000, 12000, 7000]; Dj = [9000, 4000, 800]
C = np.array([[5, 15, 35], [15, 5, 25], [35, 25, 8]], float)
cal = calibrate_beta(O, Dj, C, observed_mean_cost=12.0)
g = gravity_od(O, Dj, C, cal["beta"])
print("beta", round(cal["beta"], 4), "| evidence", g["evidence"], "| row sums", np.round(np.array(g["flows"]).sum(1)), "| mean cost", round(g["mean_cost"], 3))
```

*Verified output (executed at build, 0.05s):*

```text
{'evidence': 'OBSERVED', 'total': 4920.0, 'peak_hour': 7, 'peak_boardings': 610.0, 'overcrowded_hours': [6, 7, 8, 15, 16, 17, 18]}
beta 0.0593 | evidence INFERRED | row sums [18000. 12000.  7000.] | mean cost 12.0
```

The doubly constrained gravity model is T_ij = A_i O_i B_j D_j e^(−β c_ij). The balancing factors A and B are found by
iterative proportional fitting, so trips leaving each zone equal its productions and trips arriving equal its
attractions. β is **calibrated** so that the modelled mean trip time matches the observed one (12 minutes). It is
never assumed.

### 8.2 Frequency setting (§5.5)

Each route takes one frequency f from a menu (vehicles per hour). The model:

- **load constraint:** f × capacity × maximum load factor ≥ peak load;
- **fleet constraint:** vehicles = ⌈cycle × f / 60⌉, with the total at most the fleet;
- **objective:** minimise operator cost per hour plus the value of passengers' waiting time. With random arrivals,
  the average wait is half the headway.

```python
from quflow_government.transport import set_frequencies
routes = {"R1": {"peak_load": 610, "cycle_min": 54, "boardings": 610}, "R2": {"peak_load": 380, "cycle_min": 40, "boardings": 380},
          "R3": {"peak_load": 40, "cycle_min": 80, "boardings": 40, "min_frequency": 1}}
for fleet in (16, 20, 12):
    r = set_frequencies(routes, fleet, 70, menu=(1, 2, 3, 4, 6, 8, 10, 12))
    if r["status"] == "INFEASIBLE":
        print(fleet, "INFEASIBLE:", [i["constraint"] for i in r["why"]["iis"]], "| vehicles needed just to carry the peak:", r["fleet_needed_at_capacity"])
    else:
        print(fleet, r["status"], r["frequency_per_h"], r["vehicles"], "| operator", round(r["operator_cost_per_h"]), "| waiting", round(r["passenger_wait_cost_per_h"]))
```

*Verified output (executed at build, 0.05s):*

```text
16 OPTIMAL {'R1': 10, 'R2': 6, 'R3': 1} {'R1': 9, 'R2': 4, 'R3': 2} | operator 52500 | waiting 12325
20 OPTIMAL {'R1': 10, 'R2': 6, 'R3': 1} {'R1': 9, 'R2': 4, 'R3': 2} | operator 52500 | waiting 12325
12 INFEASIBLE: ['load[R1]', 'load[R2]', 'fleet'] | vehicles needed just to carry the peak: 15
```

With 12 vehicles the peak loads cannot be carried at all: 15 vehicles are needed, and the IIS names the R1 and R2
load rows together with the fleet limit. With 20 vehicles the plan does not change from the 16-vehicle plan.
Another R1 bus (12 per hour instead of 10) would cost more in vehicle-hours than the waiting time it saves at this
value of time. The objective makes that exchange rate explicit, and the institution sets it.

### 8.3 How many vehicles does a timetable need?

Trip j can follow trip i on the same vehicle if it starts no earlier than i ends, plus turnaround and any deadhead.
The minimum fleet equals the number of trips minus a maximum matching in this compatibility graph (König's theorem).
Each chain of matched trips is one vehicle's block.

```python
from quflow_government.transport import vehicle_blocks, crew_duties, ev_block_feasibility
trips = []
for t in F.trips_on("2027-03-01", "R1"):
    st = F.stop_times(t)
    trips.append({"id": t, "start": st[0]["dep"] / 60, "end": st[-1]["arr"] / 60, "from": st[0]["stop_id"], "to": st[-1]["stop_id"]})
vb = vehicle_blocks(trips, turnaround_min=5)
print("R1 trips", len(trips), "| minimum vehicles", vb["vehicles"], "| peak simultaneous trips", vb["peak_simultaneous_trips"])
print("first block:", vb["blocks"][0][:6], "...", len(vb["blocks"][0]), "trips")
```

*Verified output (executed at build, 0.03s):*

```text
R1 trips 114 | minimum vehicles 4 | peak simultaneous trips 4
first block: ['R1_a000', 'R1_b000', 'R1_a004', 'R1_b004', 'R1_a008', 'R1_b008'] ... 30 trips
```

Here the minimum fleet (4) equals the peak number of trips running at the same moment. That peak is a lower bound
on any fleet, and the matching proves it is achievable with 5-minute turnarounds. When turnaround or deadhead times
are longer, the matching needs more vehicles than the peak, and the gap shows the cost of layover rules.

**Crew duties** assign blocks to drivers under a maximum duty length and a minimum break. They use complete search,
so an impossible roster is *proved* impossible. **Electric buses** are checked block by block for energy against
usable battery capacity minus the reserve.

```python
blocks = {"early": (360, 600), "midday": (640, 900), "late": (930, 1200), "split": (420, 690)}
print(crew_duties(blocks, {"d1": (300, 1000), "d2": (400, 1250), "d3": (600, 1250)}, max_duty_h=9))
print(ev_block_feasibility({"early": {"km": 190}, "midday": {"km": 240, "layover_min_at_depot": 30}, "late": {"km": 280}}, usable_kwh=300,
                           reserve_share=0.15, kwh_per_km=1.1, charger_kw=150))
```

*Verified output (executed at build, 0.00s):*

```text
{'status': 'OPTIMAL', 'assignment': {'early': 'd1', 'late': 'd3', 'split': 'd2', 'midday': 'd1'}, 'drivers_used': 3, 'duties': {'d1': ['early', 'midday'], 'd3': ['late'], 'd2': ['split']}, 'proof': 'all solutions enumerated'}
{'blocks': {'early': {'energy_kwh': 209.0, 'available_kwh': 255.0, 'feasible': True, 'margin_kwh': 46.0}, 'midday': {'energy_kwh': 264.0, 'available_kwh': 330.0, 'feasible': True, 'margin_kwh': 66.0}, 'late': {'energy_kwh': 308.0, 'available_kwh': 255.0, 'feasible': False, 'margin_kwh': -53.0, 'charging_minutes_needed': 21.2}}, 'infeasible': ['late'], 'factors_applied': [], 'note': 'energy estimates from stated consumption factors; validate against telematics before procurement'}
```

## Chapter 9 — Traffic simulation and accessibility

### 9.1 User equilibrium (§5.7)

Link travel time follows the BPR curve t(v) = t₀(1 + 0.15 (v/c)⁴). The Frank–Wolfe algorithm finds **Wardrop's user
equilibrium**: no driver can reduce their own travel time by switching route. The convergence measure is the
relative gap.

This is a planning model of average conditions. It does not predict exact future traffic.

```python
from quflow_government.transport import assign, scenario
links = [("A", "B", 10, 1000), ("A", "C", 15, 1500), ("B", "D", 10, 1000), ("C", "D", 10, 1500), ("B", "C", 3, 800)]
r = assign(links, {("A", "D"): 3000})
t = r["times"]
print({k: round(v) for k, v in r["flows"].items()}, "| gap", f"{r['relative_gap']:.1e}")
print("path times: A-B-D", round(t["A", "B"] + t["B", "D"], 2), "| A-C-D", round(t["A", "C"] + t["C", "D"], 2), "| A-B-C-D", round(t["A", "B"] + t["B", "C"] + t["C", "D"], 2))
s = scenario(links, {("A", "D"): 3000}, close=[("A", "B")])
print(f"closing A-B: total vehicle-minutes {s['change']:+.1%}", "| most loaded:", [(k, round(v, 2)) for k, v in s["most_loaded_links"][:2]])
```

*Verified output (executed at build, 0.00s):*

```text
{('A', 'B'): 1364, ('A', 'C'): 1636, ('B', 'D'): 1361, ('C', 'D'): 1639, ('B', 'C'): 3} | gap 2.5e-05
path times: A-B-D 30.33 | A-C-D 30.33 | A-B-C-D 30.33
closing A-B: total vehicle-minutes +180.3% | most loaded: [(('A', 'C'), 2.0), (('C', 'D'), 2.0)]
```

At equilibrium every used path has the same time, here about 30.3 minutes. Closing link A–B pushes all traffic onto
A–C–D, which then runs well above capacity.

### 9.2 Access to services by public transport (§5.8)

For each area, door-to-service time = walk to the best stop + wait + ride + transfers. These are aggregates by
area, never tracked individuals.

```python
from quflow_government.transport import walking_access, service_access, fare_affordability
w = walking_access(samples.AREAS)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in w.items()})
sa = service_access(N, samples.AREAS, samples.SERVICES, "07:00:00", standard_min=60)
for a in ("lakeside", "kanga", "rural_east", "rural_north"):
    print(f"  {a:<12}", sa["minutes"][a])
print("hospital within 60 min:", f"{sa['summary']['hospital']['share_within_standard']:.1%}", "| no access:", sa["summary"]["hospital"]["no_access"],
      "| beyond:", sa["summary"]["hospital"]["beyond_standard"])
print(fare_affordability(60, 44, {"lowest quintile (illustrative)": 9000, "median (illustrative)": 32000}))
```

*Verified output (executed at build, 0.01s):*

```text
{'max_walk_min': 10.0, 'share_within_walk': 0.873, 'areas_without_walk_access': ['rural_east', 'rural_north'], 'rural_share_within_walk': 0.591, 'urban_share_within_walk': 1.0}
  lakeside     {'hospital': 58.0, 'secondary_school': 33.0, 'clinic': 58.0, 'market': 51.0}
  kanga        {'hospital': 21.0, 'secondary_school': 52.0, 'clinic': 21.0, 'market': 28.0}
  rural_east   {'hospital': 156.0, 'secondary_school': 192.0, 'clinic': 18, 'market': 163.0}
  rural_north  {'hospital': None, 'secondary_school': None, 'clinic': None, 'market': None}
hospital within 60 min: 87.3% | no access: ['rural_north'] | beyond: ['rural_east']
{'monthly_cost': 2640, 'share_of_income': {'lowest quintile (illustrative)': 0.29333333333333333, 'median (illustrative)': 0.0825}, 'above_threshold': ['lowest quintile (illustrative)'], 'threshold': 0.1, 'note': 'an affordability indicator; the threshold is a policy choice'}
```

Rural North has no stop within walking range, so it has no public-transport access at all. Rural East reaches its
own clinic in 18 minutes on foot, but the hospital takes 156 minutes because of the 90-minute feeder. The next
chapter of the course (Part 7) shows how a timetable change moves these numbers.

### 9.3 Reliability and analytics (§5.9)

- **On-time performance:** the share of departures within −1 to +5 minutes of the schedule.
- **Headway regularity:** irregular headways raise the average wait above half the headway. The excess waiting time
  is E[H²]/(2E[H]) − H_s/2.
- **Emissions:** reported only with a sourced emission factor.

```python
from quflow_government.transport import reliability, headway_adherence, operating_kpis
sched = {f"t{i}": 360 * 60 + i * 900 for i in range(8)}
actual = {f"t{i}": sched[f"t{i}"] + d for i, d in enumerate([30, 120, 400, -90, 60, 700, 200, 0])}
print(reliability(sched, actual))
print(headway_adherence([0, 300, 420, 900, 1200, 1260, 1800], 300))
print(operating_kpis(4920, 380000, 200, 170, 20, 18, 4200))
```

*Verified output (executed at build, 0.00s):*

```text
{'matched': 8, 'on_time_share': 0.625, 'early_share': 0.125, 'late_share': 0.25, 'mean_delay_s': 177.5, 'p90_delay_s': 489.99999999999994, 'missing_actuals': 0}
{'mean_headway_s': 300.0, 'cv': 0.5773502691896257, 'average_wait_s': 200.0, 'scheduled_wait_s': 150.0, 'excess_wait_s': 50.0, 'bunching_events': 1}
{'cost_per_passenger_journey': 77.23577235772358, 'passengers_per_vehicle_hour': 24.6, 'revenue_hour_share': 0.85, 'fleet_availability': 0.9, 'emissions': {'value': None, 'reason': 'no emission factor with a documented source and method supplied'}}
```

**Labs:** use cases 7–9 rebuild:

- the GTFS validator, the time-zone rule and the connection scan;
- gravity balancing and β calibration;
- the frequency MILP against brute force;
- vehicle blocks against peak overlap;
- the Wardrop check;
- the excess-waiting-time formula.

---

# Part 4 — Module C: emergency response and humanitarian logistics (§6)

This module is **decision support for authorised emergency command**. Incident commanders keep operational control.
The SDK never assesses severity itself, never dispatches on its own, and never presents a route as safe without
evidence (§6.1, §6.6, §6.7, §21.5).

## Chapter 10 — Incidents and preparedness

### 10.1 Reports are not incidents

Each report carries its source, its time of observation and a source-reliability grade (A for an official agency, E
for social media). The registry applies four rules:

- **Duplicates:** a report of the same type within 2 km and 2 hours of an open incident is attached to it, not
  opened twice.
- **Verification:** an incident becomes VERIFIED only through an authorised role.
- **Severity:** set only by an authorised responder, with a recorded basis.
- **Command:** an incident has one commander at a time; any change is a recorded handover.

```python
from quflow_government.emergency import IncidentRegistry, Report
from quflow_government.exceptions import AuthorisationError, StateTransitionError
R = IncidentRegistry()
print(R.report(Report("r1", "FLOOD", (-0.120, 34.780), "2027-04-10T05:40", "public_call", "river rising at Kanga", 400)))
print(R.report(Report("r2", "FLOOD", (-0.121, 34.781), "2027-04-10T06:10", "social_media", "Kanga bridge under water")))
print(R.report(Report("r3", "INFRASTRUCTURE_FAILURE", (-0.150, 34.820), "2027-04-10T06:50", "social_media", "power line down"))["incident"])
for attempt in (lambda: R.transition("INC-0001", "VERIFIED", "clerk", "call_taker", "2027-04-10T06:20"),
                lambda: R.set_severity("INC-0001", "4-SEVERE", "model", "software", "model score", "2027-04-10T06:21"),
                lambda: R.transition("INC-0001", "ACTIVE", "sup", "field_supervisor", "2027-04-10T06:22")):
    try:
        attempt()
    except (AuthorisationError, StateTransitionError) as e:
        print("refused:", e)
R.transition("INC-0001", "VERIFIED", "sup_otieno", "field_supervisor", "2027-04-10T06:40")
R.assign_commander("INC-0001", "cmd_wanjiku", "duty_1", "duty_officer", "2027-04-10T06:45")
try:
    R.assign_commander("INC-0001", "cmd_other", "cmd_other", "incident_commander", "2027-04-10T06:50")
except AuthorisationError as e:
    print("refused:", e)
R.set_severity("INC-0001", "4-SEVERE", "cmd_wanjiku", "incident_commander", "40 households cut off; water rising", "2027-04-10T06:55")
R.transition("INC-0001", "ACTIVE", "cmd_wanjiku", "incident_commander", "2027-04-10T06:56")
for row in R.picture("2027-04-10T08:30", "public_information_officer"):
    print(row)
print("audit chain:", R.ledger.verify(), len(R.ledger), "events")
```

*Verified output (executed at build, 0.00s):*

```text
{'incident': 'INC-0001', 'new': True, 'verified': False, 'note': 'UNVERIFIED: shown as a report, not a confirmed incident, until an authorised responder verifies it'}
{'incident': 'INC-0001', 'new': False, 'corroborating_reports': 2, 'note': 'attached as a probable duplicate; a responder can split it if it is a separate incident'}
INC-0002
refused: role 'call_taker' cannot verify incidents (needs one of ('incident_commander', 'duty_officer', 'field_supervisor'))
refused: severity is assessed by an authorised responder (one of ('incident_commander', 'duty_officer', 'medical_officer')); role 'software' cannot set it, and the software never assesses severity itself
refused: INC-0001: REPORTED → ACTIVE is not allowed (allowed: ('VERIFIED', 'REJECTED'))
refused: INC-0001 already has incident commander cmd_wanjiku: a second commander is a conflict of command authority; use a recorded handover
{'id': 'INC-0001', 'category': 'FLOOD', 'status': 'ACTIVE', 'verification': 'VERIFIED', 'severity': '4-SEVERE', 'commander': 'cmd_wanjiku', 'last_update_min': 94, 'stale': True, 'reports': 2, 'location': 'restricted'}
{'id': 'INC-0002', 'category': 'INFRASTRUCTURE_FAILURE', 'status': 'REPORTED', 'verification': 'UNVERIFIED REPORT', 'severity': 'not assessed', 'commander': 'none', 'last_update_min': 100, 'stale': True, 'reports': 1, 'location': 'restricted'}
audit chain: (True, None) 7 events
```

The operational picture puts verification and freshness on every row, and it hides locations from roles that are
not authorised to see them. Both rows are flagged *stale*: neither has been updated within the last hour.

### 10.2 Preparedness: readiness, credentials and mutual aid (§6.4)

Readiness compares what is available *today* with what the response plan requires. Resources out of service, or
with expired credentials, do not count. Each remaining gap is matched to signed mutual-aid agreements, which are
taken in order of activation time.

```python
from quflow_government import demo
E = demo.emergency()
rd = E["resources"].readiness(E["plan"], "2027-04-10", "mjini_county")
print(rd["by_kind"])
print("expired credentials:", rd["expired_credentials"], "| out of service:", rd["out_of_service"])
for k, v in rd["mutual_aid"].items():
    print(f"  {k:<12} gap {v['gap']} -> mutual aid {v['covered_by_mutual_aid']} (residual {v['residual_gap']}) via {v['via']}")
```

*Verified output (executed at build, 0.01s):*

```text
{'rescue_boat': {'required': 4, 'available': 2, 'readiness': 0.5}, 'ambulance': {'required': 4, 'available': 3, 'readiness': 0.75}, 'water_truck': {'required': 3, 'available': 2, 'readiness': 0.6666666666666666}}
expired credentials: ['boat-2'] | out of service: ['amb-4']
  rescue_boat  gap 2 -> mutual aid 2 (residual 0) via [{'agreement': 'MA-2026-03', 'units': 2, 'activation_hours': 8}]
  ambulance    gap 1 -> mutual aid 0 (residual 1) via []
  water_truck  gap 1 -> mutual aid 1 (residual 0) via [{'agreement': 'MA-2026-03', 'units': 1, 'activation_hours': 8}]
```

### 10.3 Prepositioning relief stock under uncertainty

Stock has to be placed before anyone knows which scenario will happen. The two-stage stochastic model works as
follows:

- **first stage:** decide the stock yᵈ at each depot, at a stocking cost;
- **second stage:** for each scenario s, decide the shipments x and the unmet need u;
- **objective:** minimise Σ cost·y + Σₛ pₛ (Σ c·x + penalty·u);
- **blocked roads:** a scenario can block a depot–area road, which removes those shipments.

```python
from quflow_government.emergency import preposition
p = preposition({"town": {"capacity": 900, "stock_cost": 2}, "kanga_store": {"capacity": 600, "stock_cost": 3}}, ["kanga", "lakeside", "rural_east"],
                {"major_flood": {"p": 0.25, "need": {"kanga": 450, "lakeside": 300, "rural_east": 150}, "blocked": [("town", "kanga")]},
                 "minor_flood": {"p": 0.45, "need": {"kanga": 150, "lakeside": 100}},
                 "no_flood": {"p": 0.30, "need": {}}},
                {("town", "kanga"): 4, ("town", "lakeside"): 3, ("town", "rural_east"): 6, ("kanga_store", "kanga"): 1,
                 ("kanga_store", "lakeside"): 4, ("kanga_store", "rural_east"): 3}, unmet_penalty=40)
print(p["status"], p["stock"], "| expected unmet", round(p["expected_unmet"], 1), "| per scenario", p["per_scenario"])
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL {'town': 450.0, 'kanga_store': 450.0} | expected unmet 0.0 | per scenario {'major_flood': {'unmet': 0.0, 'transport': 2250.0}, 'minor_flood': {'unmet': 0.0, 'transport': 450.0}, 'no_flood': {'unmet': 0.0, 'transport': 0.0}}
```

The model stocks Kanga's own store, because the major-flood scenario cuts the town–Kanga road. Scenario
probabilities are planning assumptions and are stated as such.

## Chapter 11 — Resource allocation and relief logistics

### 11.1 Allocation that respects command and evidence (§6.6)

`allocate` assigns available resources to the requirements of *verified* incidents:

- **Hard rules:** each resource goes to at most one incident; capabilities must match; credentials must be valid;
  reserves stay at their stations; existing deployments are locked, and must be operable.
- **Priority:** severity levels are filled lexicographically, highest first. The levels come only from authorised
  assessments.
- **Then:** total travel time is minimised.

The model never ranks people or weighs the value of lives.

```python
from quflow_government.emergency import allocate
a = allocate(list(E["registry"].incidents.values()), E["resources"], E["travel_min"], "2027-04-10", E["requirements"],
             reserves={("town_centre", "ambulance"): 1})
print(a["status"], a["decision_status"])
print("assignments:", a["assignments"], "| ETA:", a["eta_min"])
print("unfilled:", a["unfilled"])
for w in a["warnings"]:
    print("  warning:", w)
print("stages:", [(s["objective"], s["value"]) for s in a["stages"]])
```

*Verified output (executed at build, 0.02s):*

```text
PARTIAL RECOMMENDATION_FOR_COMMANDER
assignments: {'boat-1': 'INC-0001', 'boat-3': 'INC-0001', 'amb-2': 'INC-0002', 'amb-3': 'INC-0001', 'truck-2': 'INC-0001'} | ETA: {'boat-1': 35, 'boat-3': 35, 'amb-2': 30, 'amb-3': 5, 'truck-2': 25}
unfilled: {'INC-0002/swift_water': 1}
  warning: INC-0003 is UNVERIFIED and was not allocated resources (pass include_unverified=True only on the commander's instruction)
  warning: excluded for expired credentials: ['boat-2']
stages: [('filled[4-SEVERE]', 4.0), ('filled[3-HIGH]', 1.0), ('travel_minutes', 130.0)]
```

All four severe-flood requirements are filled first: two swift-water boats, one BLS ambulance and one water truck.
The high-severity Lakeside flood gets its ALS ambulance, but it lacks a boat. The boat with expired credentials
(boat-2) is excluded even though it is stationed in Kanga, the unverified power-line report gets nothing, and one
town ambulance stays in reserve.

Note what the priority rule did: boat-3, stationed at Lakeside, goes 35 minutes to the severe Kanga flood rather
than 5 minutes to the Lakeside flood, because only two boats are usable and the severe incident needs both. The
authorised severity assessment drives that outcome. The model applies it and shows its consequence; it does not
judge it. The unfilled Lakeside boat is a decision for the commander, perhaps through the mutual-aid agreement
(8 hours to activate). A locked deployment of an
out-of-service vehicle is refused:

```python
from quflow_government.exceptions import ResourceConflictError
try:
    allocate(list(E["registry"].incidents.values()), E["resources"], E["travel_min"], "2027-04-10", E["requirements"], locked={"amb-4": "INC-0001"})
except ResourceConflictError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: locked deployment amb-4 is OUT_OF_SERVICE: it cannot be kept in the plan
```

### 11.2 Roads as evidence: routing relief (§6.7)

The road network records, for each segment, its status, whether that status is verified, its source and when it was
observed.

- Closed or flooded segments are removed, even when the report is unverified, because you cannot route through a
  possible flood on faith.
- A route is called *passable on verified, current information* only if every segment is verified OPEN and fresh.
- Otherwise each leg states what is not known.

Relief delivery reuses the shared VRPTW engine (§16.3: one routing engine).

```python
from quflow_government.emergency import relief_routes, distribution_flow, check_delivery_sequence
net = demo.road_network()
net.set_status("market_ward", "kanga", "FLOODED", True, "field team", "2027-04-10T07:00")
net.set_status("kanga", "lakeside", "UNKNOWN", False, "no report since storm", "2027-04-10T05:00")
rr = relief_routes(net, {"depot": {"vehicles": 2, "capacity": 60, "window": (0, 480)}},
                   {"kanga": {"demand": 25, "window": (0, 300), "service_min": 30}, "lakeside": {"demand": 20, "window": (0, 300), "service_min": 30},
                    "rural_east": {"demand": 10, "window": (0, 420), "service_min": 20}}, "2027-04-10T08:00")
print(rr["status"], "| unreachable:", rr["unreachable"])
for d, plan in rr["plans"].items():
    for route in plan["routes"]:
        print("  route", route["stops"], "load", route["load"], "| all legs confirmed:", route["all_legs_confirmed"])
        for leg in route["legs"]:
            if not leg["confirmed_passable"]:
                print("     ", leg["from"], "->", leg["to"], ":", leg["statement"])
    print("  independent route check:", plan["check"])
print(distribution_flow({"town_store": 900, "kanga_store": 300}, {"kanga": 450, "lakeside": 300, "rural_east": 150},
                        [("town_store", "lakeside", 400, 3), ("town_store", "rural_east", 200, 6), ("kanga_store", "kanga", 300, 1),
                         ("kanga_store", "rural_east", 100, 3)])["coverage"])
print(check_delivery_sequence([{"id": "s1", "action": "deliver", "item": "water", "qty": 20}, {"id": "s2", "action": "pickup", "item": "water", "qty": 50}], 40))
```

*Verified output (executed at build, 0.06s):*

```text
OPTIMAL | unreachable: []
  route ['depot', 'lakeside', 'rural_east', 'kanga', 'depot'] load 55 | all legs confirmed: False
      lakeside -> rural_east : route status NOT confirmed: unverified or unknown: lakeside-kanga (UNKNOWN, unverified)
  independent route check: []
{'kanga': 0.6666666666666666, 'lakeside': 1.0, 'rural_east': 1.0}
['s1: delivers 20 water before enough was picked up (incorrect delivery sequence)', 's1: negative load -20.0']
```

One vehicle serves all three points: Depot → Lakeside → Rural East → Kanga → Depot. It never uses the flooded
Market–Kanga road, and it returns on the direct Kanga–Depot road. The Lakeside → Rural East leg passes over the
Kanga–Lakeside segment, whose status is unknown, so that leg is flagged. The commander sees that this route is a
recommendation on incomplete information.

The distribution flow covers Kanga only up to the 300 units in its own store. Its unmet share is reported, not
hidden.

## Chapter 12 — Evacuation, humanitarian supply, simulation and operations

### 12.1 Shelters and people who cannot self-evacuate (§6.8)

The shelter MILP has these hard rules:

- every person is sheltered;
- the travel limit is respected;
- shelter capacity is respected;
- accessible places go to the people who need them;
- optionally, each area's people are kept together.

People who cannot self-evacuate get an explicit assisted-transport requirement: vehicle trips, and hours for a given
number of vehicles.

```python
from quflow_government.emergency import shelter_plan, clearance_time, needs
areas = {"kanga": {"people": 800, "needs_accessible": 40, "cannot_self_evacuate": 70}, "lakeside": {"people": 500, "needs_accessible": 30, "cannot_self_evacuate": 45}}
tt = {("kanga", "school"): 40, ("kanga", "hall"): 25, ("lakeside", "school"): 15, ("lakeside", "hall"): 50}
sh = {"school": {"capacity": 900, "accessible_places": 50}, "hall": {"capacity": 600, "accessible_places": 25}}
sp = shelter_plan(areas, sh, tt, 60, assisted_vehicles=2)
print(sp["status"], sp["plan"], {k: round(v, 2) for k, v in sp["occupancy"].items()}, sp["assisted_evacuation"])
together = shelter_plan(areas, sh, tt, 60, keep_together=True)
print("keep areas together:", together["status"], together["total_shortfall"], "| IIS size", len(together["why"]["iis"]))
print(clearance_time([("zone", "north_rd", 900), ("zone", "east_rd", 600), ("north_rd", "safe", 500), ("east_rd", "safe", 700)], "zone", "safe", 6000))
print(needs(1300, 7))
```

*Verified output (executed at build, 0.09s):*

```text
OPTIMAL {'kanga': {'school': 200, 'hall': 600}, 'lakeside': {'school': 500}} {'school': 0.78, 'hall': 1.0} {'people': 115, 'vehicle_trips': 4, 'seats_per_vehicle': 30, 'vehicles': 2, 'rounds': 2, 'hours': 3.0}
keep areas together: INFEASIBLE {'places': 0, 'accessible_places': 0} | IIS size 14
{'status': 'OPTIMAL', 'people_per_hour': 1100.0, 'bottleneck': [('north_rd', 'safe'), ('zone', 'east_rd')], 'clearance_hours': 5.454545454545454, 'note': 'a capacity-based lower bound on clearance time; real evacuations are slower (behaviour, congestion, warnings)'}
{'water_litres': 136500.0, 'food_kcal': 19110000.0, 'covered_shelter_m2': 4550.0, 'standards': {'water_l_per_person_day': 15.0, 'food_kcal_per_person_day': 2100.0, 'shelter_m2_per_person': 3.5}, 'source': 'ILLUSTRATIVE defaults: configure from the applicable humanitarian standard'}
```

Keeping each area together is infeasible, even though there are enough places in total. Kanga's 800 people only fit
in the school, which pushes Lakeside into the hall, and the hall has 25 accessible places for 30 people who need
them. The totals look fine, but the IIS explains why the plan fails.

Clearance is limited by the min cut: north road 500 + east road 600 = 1,100 people per hour. That gives 5.5 hours as
a **lower bound**, because real evacuations are slower. The water and food figures use labelled illustrative
standards. Each agency configures the applicable humanitarian standard.

### 12.2 Chain of custody for relief (§6.9)

Relief moves through five stages: procured, received, warehoused, dispatched and distributed. Quantities are
conserved at every step, and every loss needs a recorded reason.

```python
from quflow_government.emergency import ReliefLedger
from quflow_government.exceptions import ValidationError
L = ReliefLedger()
L.record("PROCURED", "tarpaulin", 1000, "procurement", "2027-04-08", "PO-77 (synthetic)")
L.record("RECEIVED", "tarpaulin", 950, "store", "2027-04-09", "GRN-12")
L.record("WAREHOUSED", "tarpaulin", 950, "store", "2027-04-09")
L.record("LOST", "tarpaulin", 20, "store", "2027-04-10", reason="water damage in store B")
L.record("DISPATCHED", "tarpaulin", 900, "logistics", "2027-04-10", "WB-3")
for attempt in (("DISPATCHED", 40), ("DISTRIBUTED", 950)):
    try:
        L.record(attempt[0], "tarpaulin", attempt[1], "x", "2027-04-11")
    except ValidationError as e:
        print("refused:", e)
L.record("DISTRIBUTED", "tarpaulin", 850, "distribution point", "2027-04-11")
print(L.accountability("tarpaulin"))
```

*Verified output (executed at build, 0.00s):*

```text
refused: cannot record 40 tarpaulin as DISPATCHED: only 30 available at WAREHOUSED (quantities must be conserved)
refused: cannot record 950 tarpaulin as DISTRIBUTED: only 900 available at DISPATCHED (quantities must be conserved)
{'item': 'tarpaulin', 'PROCURED': 1000.0, 'RECEIVED': 950.0, 'WAREHOUSED': 950.0, 'DISPATCHED': 900.0, 'DISTRIBUTED': 850.0, 'LOST': 20.0, 'in_warehouse': 30.0, 'in_transit': 50.0, 'not_yet_received': 50.0, 'distribution_rate': 0.85}
```

### 12.3 Simulating the response (§6.10) and working offline (§6.11)

The response simulation is a Monte Carlo model:

- incidents arrive in each area as a Poisson process;
- the nearest free unit responds;
- scenarios can add road-closure minutes, remove units, delay dispatch or raise demand.

Every assumption is returned with the results.

```python
from quflow_government.emergency import simulate_response, FieldSync
units = {"u1": "town", "u2": "town", "u3": "kanga"}
tm = {(a, b): (5 if a == b else 25) for a in ("town", "kanga", "lake") for b in ("town", "kanga", "lake")}
rates = {"town": 0.3, "kanga": 0.15, "lake": 0.1}
for label, kw in (("baseline", {}), ("one unit down", {"shortage": 1}), ("one unit down + closure", {"shortage": 1, "closure_extra_min": 15}),
                  ("radio failure (10 min dispatch delay)", {"dispatch_delay_min": 10})):
    s = simulate_response(rates, units, tm, reps=100, **kw)
    print(f"  {label:<38} p50 {s['response_min']['p50']:5.1f}  p90 {s['response_min']['p90']:6.1f}  waiting {s['share_waiting_for_unit']:.1%}  utilisation {s['unit_utilisation']:.1%}")
S = FieldSync()
S.push("tablet_1", "shelter_school", {"occupied": 610, "status": "OPEN"}, {})
rec, ver = S.pull("shelter_school")
print(S.push("tablet_2", "shelter_school", {"occupied": 640}, ver), S.push("tablet_3", "shelter_school", {"occupied": 655, "water_l": 9000}, ver))
print(S.conflicts)
```

*Verified output (executed at build, 0.10s):*

```text
  baseline                               p50   5.0  p90   25.0  waiting 6.5%  utilisation 24.1%
  one unit down                          p50  25.0  p90   55.3  waiting 22.0%  utilisation 40.0%
  one unit down + closure                p50  40.0  p90  118.4  waiting 35.9%  utilisation 53.6%
  radio failure (10 min dispatch delay)  p50  15.0  p90   35.0  waiting 6.5%  utilisation 24.1%
{'applied': ['occupied'], 'conflicts': []} {'applied': ['water_l'], 'conflicts': ['occupied']}
[{'record': 'shelter_school', 'field': 'occupied', 'server_value': 640, 'device_value': 655, 'device': 'tablet_3', 'status': 'NEEDS_HUMAN_RESOLUTION'}]
```

Losing one of three units raises the 90th-percentile response time from 25 to about 55 minutes. Adding a 15-minute
road closure takes it to about 118. These are planning estimates under the stated assumptions, not predictions.

Two tablets that both changed `occupied` while offline produce a **conflict** for a person to resolve. The SDK does
not decide which count is right. Independent fields, such as `water_l`, merge normally.

**Labs:** use cases 10–12 rebuild:

- the incident rules and readiness;
- the stochastic prepositioning model;
- the lexicographic allocation, with an independent re-check;
- evidence-aware routing;
- shelters and the min-cut clearance bound;
- the custody ledger;
- the simulation, compared against queueing intuition.

---

# Part 5 — Module D: infrastructure planning and public capital investment (§7)

## Chapter 13 — The project registry and appraisal

### 13.1 A registry that knows what evidence each stage needs (§7.2)

Projects move through stages: CONCEPT → PRE_FEASIBILITY → FEASIBILITY → APPRAISED → APPROVED → PROCUREMENT →
IMPLEMENTATION → COMPLETED → OPERATION. Two rules govern the transitions:

- A stage cannot be skipped.
- A stage needs its evidence. APPRAISED requires a feasibility study and an appraisal record; APPROVED additionally
  requires the approval record.

Every cost states its unit, for example "KES_million". Mixing a figure in millions with one in shillings is the
classic infrastructure data error that the registry catches.

```python
from quflow_government.infrastructure import Project, ProjectRegistry, Risk, normalise_amount
from quflow_government.exceptions import ValidationError, StateTransitionError
R = ProjectRegistry()
R.add(Project("bridge", "Kanga bridge", "BRIDGE", "roads", "county", "kanga", "access", "40 m bridge", 180, "KES_million", stage="FEASIBILITY",
              risks=[Risk("r1", "land", 0.3, 40e6, 120, "lands officer", "early valuation")]))
R.add(Project("road", "Kanga road", "ROAD", "roads", "county", "rural_east", "access", "31 km bitumen", 520, "KES_million", stage="APPRAISED",
              depends_on=["bridge", "drainage"], risks=[Risk("r2", "rain delays", 0.5)]))
R.add(Project("road_b", "Kanga road (resubmitted)", "ROAD", "roads", "county", "rural_east", "access", "31 km Bitumen ", 515, "KES_million"))
for pid, issues in R.validate().items():
    for i in issues:
        print(f"  {pid}: {i}")
print(normalise_amount(520, "KES_million"))
for attempt in (lambda: R.advance("bridge", "APPROVED", "pm", "2027-02-01"), lambda: R.advance("bridge", "APPRAISED", "pm", "2027-02-01"),
                lambda: normalise_amount(5, "KSH_million")):
    try:
        attempt()
    except (ValidationError, StateTransitionError) as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  road: depends on unregistered project drainage (missing dependency)
  road: stage APPRAISED claimed without feasibility_study (inadequate evidence)
  road: stage APPRAISED claimed without appraisal (inadequate evidence)
  road: missing lifecycle cost input annual_opex
  road: missing lifecycle cost input annual_maintenance
  road: missing lifecycle cost input life_years
  road: risk r2 incomplete: ['owner', 'response', 'impact']
  road_b: possible duplicate of road (same category, location and scope)
{'amount': 520000000.0, 'currency': 'KES'}
refused: bridge: FEASIBILITY → APPROVED is not a valid stage change (allowed ('APPRAISED', 'CANCELLED'))
refused: bridge: cannot move to APPRAISED without ['feasibility_study', 'appraisal'] (inadequate project evidence)
refused: 'KSH' is not a supported ISO 4217 code (did you mean KES for Kenya?); use register_currency() to add a genuine code
```

### 13.2 Appraisal without forcing everything into money (§7.3)

The core measures:

- **NPV** = Σ (B_t − C_t)/(1 + r)^t, at the official real social discount rate r. The rate is stated as a fraction;
  "6" is refused as a probable unit error.
- **BCR** = PV(benefits) / PV(costs). The **lifecycle cost** is PV(costs), including operations, maintenance and
  renewals.
- **IRR** is reported only when it is unique. Flows that change sign several times can have several IRRs.
- **Cost-effectiveness** is PV(cost) / PV(outcome units), for outcomes such as "people with all-season access".
- **Non-monetised considerations** are kept alongside the NPV, never inside it.

```python
from quflow_government.infrastructure import Appraisal, npv, irr, check_rate
print(round(npv([-100, 30, 40, 50], 0.10), 4), irr([-100, 30, 40, 50])["irr"], irr([-100, 230, -132])["reason"])
try:
    check_rate(6)
except ValidationError as e:
    print("refused:", e)
A = Appraisal("kanga_road", capex_profile=[260e6, 260e6], annual_opex=1e6, annual_maintenance=9e6, life_years=20,
              benefits={"travel_time_savings": [0, 0] + [55e6] * 20, "vehicle_operating_costs": [0, 0] + [18e6] * 20},
              benefit_methods={"travel_time_savings": "value of time × hours saved (national guidance; illustrative values)",
                               "vehicle_operating_costs": "roughness-based VOC model (illustrative)"},
              non_monetised={"wet-season access to Rural East clinic": "road impassable about six weeks a year today (synthetic)",
                             "school attendance in the rainy season": "qualitative, from head teachers (synthetic)"},
              renewals={10: 40e6})
e = A.evaluate(0.06)
print({k: (round(v / 1e6, 2) if isinstance(v, float) and abs(v) > 1000 else v) for k, v in e.items() if k in ("npv", "pv_costs", "pv_benefits", "bcr")},
      "| IRR", round(e["irr"]["irr"], 4))
print("kept outside the NPV:", list(e["non_monetised_considerations"]))
print(A.cost_effectiveness(0.06, outcome_units_per_year=14000, outcome_name="people with all-season road access"))
```

*Verified output (executed at build, 0.06s):*

```text
-2.1037 0.08896339469335002 multiple IRRs: use NPV at the official discount rate
refused: discount rate 6 is outside [0, 0.25]; state it as a fraction (6% = 0.06)
{'npv': 156.54, 'pv_costs': 633.37, 'pv_benefits': 789.91, 'bcr': 1.2471563511650967} | IRR 0.0939
kept outside the NPV: ['wet-season access to Rural East clinic', 'school attendance in the rainy season']
{'pv_cost': 633368597.3597332, 'pv_outcome_units': 151489.5255282203, 'cost_per_unit': 4180.939871263547, 'outcome': 'people with all-season road access', 'note': 'discounted cost per discounted outcome unit'}
```

### 13.3 Sensitivity, switching values and risk (§7.3)

A deterministic NPV is a single point. The **tornado** shows which assumption moves it most. **Switching values**
show how far an assumption can move before the NPV reaches zero. A **risk-adjusted** Monte Carlo draws cost
overruns, benefit realisation and delays from stated ranges.

```python
s = A.sensitivity(0.06)
print("base NPV (M):", round(s["base_npv"] / 1e6, 1))
for k, (lo, hi) in s["tornado"].items():
    print(f"  {k:<26} {lo/1e6:8.1f} .. {hi/1e6:8.1f}")
print("switching values:", {k: round(v, 3) for k, v in s["switching_values"].items()})
rk = A.risk_adjusted(0.06, n=3000, seed=1)
print({k: (round(v / 1e6, 1) if k not in ("prob_negative_npv", "assumptions") else v) for k, v in rk.items() if k != "assumptions"})
print(rk["assumptions"])
```

*Verified output (executed at build, 125.26s):*

```text
base NPV (M): 156.5
  benefits                       -1.4 ..    314.5
  discount_rate                  56.1 ..    288.3
  capital_and_renewal_cost       51.5 ..    261.6
  delay_2y                      139.3 ..    156.5
  delay_1y                      147.7 ..    156.5
switching values: {'benefit_reduction_to_zero_npv': 0.198, 'capital_increase_to_zero_npv': 0.298}
{'p10': -185.7, 'p50': -29.6, 'p90': 103.1, 'mean': -35.9, 'prob_negative_npv': 0.602, 'deterministic_npv': 156.5}
{'cost_overrun_triangular': (0.95, 1.1, 1.6), 'benefit_realisation_triangular': (0.6, 0.95, 1.15), 'delay_year_probabilities': [0.5, 0.3, 0.2], 'samples': 3000, 'seed': 1}
```

The deterministic NPV is +156.5M, yet a benefit shortfall of about 20% would wipe it out (switching value 0.198), and
so would a capital overrun of about 30%. Under the stated overrun, benefit and delay ranges, 60% of simulated outcomes
are negative and the median NPV is −29.6M. That does not
mean "do not build". The non-monetised access benefits, which are outside the NPV, may justify the road. It means the
decision should be taken knowing the risk, not on the point estimate alone.

### 13.4 Multi-criteria analysis with documented weights

MCA scores each option on several criteria:

- each criterion is min–max normalised, in the right direction;
- the weights need a documented basis and an approver;
- the result includes **rank stability**: how often the leader stays first when each weight moves ±25%.

```python
from quflow_government.infrastructure import mca
doc = {k: {"basis": "county appraisal guideline (illustrative)", "approved_by": "Planning Committee (illustrative)"} for k in ("cost", "people_served", "risk")}
m = mca({"bridge+road": {"cost": 700, "people_served": 38000, "risk": 3}, "clinic": {"cost": 210, "people_served": 9000, "risk": 2},
         "boreholes": {"cost": 260, "people_served": 18000, "risk": 1}},
        {"cost": {"sense": "min"}, "people_served": {"sense": "max"}, "risk": {"sense": "min"}}, {"cost": 0.4, "people_served": 0.4, "risk": 0.2}, doc)
print(m["ranking"], {k: round(v, 3) for k, v in m["scores"].items()}, "| stability", m["rank_stability"], "| stable leader:", m["stable_leader"])
```

*Verified output (executed at build, 0.00s):*

```text
['boreholes', 'clinic', 'bridge+road'] {'boreholes': 0.683, 'bridge+road': 0.4, 'clinic': 0.5} | stability {'boreholes': 1.0, 'bridge+road': 0.0, 'clinic': 0.0} | stable leader: True
```

## Chapter 14 — Portfolio prioritisation and delivery (§7.4–7.5)

### 14.1 The multi-year capital MILP

The decision variable s[p, y] = 1 if project p starts in year y. The constraints:

- **One start:** at most one start year per project; mandatory projects (statutory or safety) must start.
- **Horizon:** a project must finish within the horizon, otherwise its later spending would escape the ceilings.
- **Annual ceilings:** Σ cash_p(t − y)·s[p, y] ≤ budget_t for every year t.
- **Dependencies:** B may be selected only if A is, and B starts only after A completes. With big-M,
  Σ y·s[B,y] − Σ (y + dur_A)·s[A,y] − 2Y·sel_B ≥ −2Y.
- **Alternatives:** at most one per group. **Regional floors:** a minimum number of projects per region, if set.

The objective maximises the documented benefit score.

```python
from quflow_government import demo
from quflow_government.infrastructure import select_portfolio, sensitivity, infrastructure_scenarios, cash_profile
P = list(demo.projects().projects.values())
for p in P:
    print(f"  {p.id:<13} {p.capex_normalised/1e6:>5.0f}M over {p.duration_years}y  benefit {demo.BENEFIT_SCORES[p.id]:>3}  "
          f"deps {p.depends_on} alt {p.alternatives_of} mandatory {p.mandatory}")
r = select_portfolio(P, demo.BENEFIT_SCORES, demo.CAPITAL_BUDGETS)
print(r["status"], "| start years:", r["selected"], "| benefit", r["benefit"])
print("spend (M):", [round(x / 1e6) for x in r["annual_spend"]], "vs ceilings", [round(x / 1e6) for x in r["budgets"]])
print("excluded:", r["excluded"])
```

*Verified output (executed at build, 0.07s):*

```text
  kanga_bridge    180M over 1y  benefit  62  deps [] alt None mandatory True
  kanga_road      520M over 2y  benefit  85  deps ['kanga_bridge'] alt None mandatory False
  rn_clinic       210M over 1y  benefit  78  deps [] alt None mandatory False
  lake_water_a    260M over 1y  benefit  70  deps [] alt lakeside_water mandatory False
  lake_water_b    430M over 2y  benefit  74  deps [] alt lakeside_water mandatory False
  market_hall     300M over 2y  benefit  40  deps [] alt None mandatory False
  school_block    150M over 1y  benefit  55  deps [] alt None mandatory False
OPTIMAL | start years: {'kanga_bridge': 0, 'lake_water_a': 0, 'market_hall': 1, 'rn_clinic': 2, 'school_block': 1} | benefit 305.0
spend (M): [440, 300, 360] vs ceilings [450, 500, 400]
excluded: {'kanga_road': ['budget: lower benefit per unit of constrained capital than the selected set'], 'lake_water_b': ['alternative lake_water_a chosen']}
```

Kanga Road has the highest benefit score (85), but it is excluded. Its 520M over two years would crowd out the
clinic, the boreholes and the school, which together score more within the ceilings. A larger budget changes that,
as the scenarios show.

An early version of this model had a real bug. When the dependency row was built, the big-M coefficient
*overwrote* each start-year coefficient instead of adding to it. HiGHS then "proved" OPTIMAL on the wrong model. A
randomised comparison with exhaustive enumeration caught it, and a regression test now checks 15 random portfolios
against brute force. Verify optimisers against independent methods.

### 14.2 Sensitivity and §7.8 scenarios

```python
sv = sensitivity(P, demo.BENEFIT_SCORES, demo.CAPITAL_BUDGETS, trials=8)
print("selection frequency:", {k: round(v, 2) for k, v in sv["selection_frequency"].items()})
print("robust in:", sv["robust_in"], "| sensitive:", sv["sensitive"], "| robust out:", sv["robust_out"])
sc = infrastructure_scenarios(P, demo.BENEFIT_SCORES, demo.CAPITAL_BUDGETS, exposed=["lake_water_a"])
for k, v in sc.items():
    print(f"  {k:<20} {v['status']:<9} benefit {v['benefit']}  {v['selected']}")
```

*Verified output (executed at build, 1.59s):*

```text
selection frequency: {'kanga_bridge': 1.0, 'kanga_road': 0.2, 'rn_clinic': 1.0, 'lake_water_a': 1.0, 'lake_water_b': 0.0, 'market_hall': 0.8, 'school_block': 0.9}
robust in: ['kanga_bridge', 'lake_water_a', 'rn_clinic'] | sensitive: ['kanga_road', 'market_hall', 'school_block'] | robust out: ['lake_water_b']
  baseline             OPTIMAL   benefit 305.0  ['kanga_bridge', 'lake_water_a', 'market_hall', 'rn_clinic', 'school_block']
  budget_increase      OPTIMAL   benefit 350.0  ['kanga_bridge', 'kanga_road', 'lake_water_a', 'rn_clinic', 'school_block']
  budget_reduction     OPTIMAL   benefit 269.0  ['kanga_bridge', 'lake_water_b', 'rn_clinic', 'school_block']
  cost_escalation      OPTIMAL   benefit 305.0  ['kanga_bridge', 'lake_water_a', 'market_hall', 'rn_clinic', 'school_block']
  material_shortage    OPTIMAL   benefit 265.0  ['kanga_bridge', 'lake_water_a', 'rn_clinic', 'school_block']
  project_delay        OPTIMAL   benefit 265.0  ['kanga_bridge', 'lake_water_a', 'rn_clinic', 'school_block']
  climate_hazard       OPTIMAL   benefit 280.0  ['kanga_bridge', 'kanga_road', 'rn_clinic', 'school_block']
  population_growth    OPTIMAL   benefit 335.5  ['kanga_bridge', 'lake_water_a', 'market_hall', 'rn_clinic', 'school_block']
  maintenance_backlog  OPTIMAL   benefit 305.0  ['kanga_bridge', 'lake_water_a', 'market_hall', 'rn_clinic', 'school_block']
```

### 14.3 The prioritisation record (§7.4)

§7.4 asks every prioritisation to document its criteria, weights, data, assumptions, constraints, sensitivity,
distributional effects and approval authority. The record refuses to be produced if any item is missing, or if a
weight has no documented basis:

```python
from quflow_government.infrastructure import prioritisation_record
rec = prioritisation_record({"benefit_score": "documented MCA score (demand, access, safety, condition)"}, {"benefit_score": 1.0}, demo.BENEFIT_DOCUMENTATION,
                            ["project registry 2027 (synthetic)"], ["even cash profiles", "costs at 2027 prices"],
                            ["annual capital ceilings", "dependencies", "mandatory bridge"], {"robust_in": sv["robust_in"], "sensitive": sv["sensitive"]},
                            r["by_region"], "County Assembly through the budget process (illustrative)")
print(rec["status"], "| approval authority:", rec["approval_authority"])
```

*Verified output (executed at build, 0.00s):*

```text
DOCUMENTED_FOR_AUTHORISED_DECISION | approval authority: County Assembly through the budget process (illustrative)
```

### 14.4 Delivery: earned value, change orders and capacity (§7.5)

Earned-value management compares three figures: planned value (PV), earned value (EV) and actual cost (AC). The
cost performance index is CPI = EV/AC and the schedule performance index is SPI = EV/PV. The estimate at completion,
EAC = BAC/CPI, assumes that today's cost efficiency continues.

```python
from quflow_government.infrastructure import earned_value, change_orders, contractor_capacity
print(earned_value(bac=520e6, pv=210e6, ev=180e6, ac=230e6))
print(change_orders(520e6, [{"id": "CO-1", "amount": 18e6, "reason": "rock at chainage 12+400"}, {"id": "CO-2", "amount": 41e6, "reason": "drainage redesign"}])["flags"])
print(contractor_capacity({"contractor_a": [("kanga_road", 0, 18), ("market_hall", 6, 20), ("school_block", 8, 14)]}, {"contractor_a": 2}))
```

*Verified output (executed at build, 0.00s):*

```text
{'cpi': 0.782608695652174, 'spi': 0.8571428571428571, 'cost_variance': -50000000.0, 'schedule_variance': -30000000.0, 'eac': 664444444.4444444, 'etc': 434444444.4444444, 'vac': -144444444.44444442, 'tcpi': 1.1724137931034482, 'percent_complete': 0.34615384615384615, 'method': 'EAC = BAC / CPI (assumes current cost efficiency continues)'}
['CO-2']
["contractor_a: 3 concurrent projects in month 8 > capacity 2 (['kanga_road', 'market_hall', 'school_block'])"]
```

## Chapter 15 — Asset lifecycle and geospatial screening (§7.6–7.7)

### 15.1 Failure risk as a probability, never a certainty

Asset failures are modelled with a Weibull distribution, fitted by maximum likelihood with **right-censoring**:
bridges still standing count as survivors to their current age. The shape parameter k says how risk changes with
age: k > 1 means wear-out, k < 1 means early-life failures. From the fit:

- conditional failure probability over the next h years: 1 − S(age + h)/S(age);
- risk = P(failure) × consequence;
- a renewal plan within budget, chosen by a knapsack MILP that maximises risk reduction.

```python
import numpy as np
from quflow_government.infrastructure import weibull_fit, conditional_failure, Asset, risk_register, renewal_plan, repair_or_replace
rng = np.random.default_rng(4)
life = 35 * rng.weibull(2.8, 300); obs_age = rng.uniform(5, 50, 300)
fit = weibull_fit(np.minimum(life, obs_age), life <= obs_age)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in fit.items()})
print("P(fail in next 5 y | age 25):", round(conditional_failure(25, 5, fit["shape"], fit["scale"]), 3), "| age 40:", round(conditional_failure(40, 5, fit["shape"], fit["scale"]), 3))
assets = [Asset(f"culvert_{i}", "culvert", 8 + 7 * i, 1 + i % 5, consequence=(30 + 15 * i) * 1e6, renewal_cost=(6 + 2 * i) * 1e6) for i in range(6)]
reg = risk_register(assets, {"culvert": (fit["shape"], fit["scale"])}, horizon=1)
print([(r["asset"], round(r["p_fail"], 3), round(r["risk"] / 1e6, 2), r["inspection_interval_years"]) for r in reg])
print(renewal_plan(reg, 30e6))
print(repair_or_replace(repair_cost_per_year=4e6, remaining_life_if_repaired=8, replace_capex=30e6, replace_life=40, replace_annual=0.5e6, rate=0.06))
```

*Verified output (executed at build, 0.06s):*

```text
{'shape': 2.834, 'scale': 35.7, 'failures': 119, 'censored': 181, 'interpretation': 'shape > 1: wear-out (failure risk rises with age); < 1: early-life failures'}
P(fail in next 5 y | age 25): 0.218 | age 40: 0.421
[('culvert_4', 0.198, 17.85, 1.0), ('culvert_3', 0.082, 6.12, 1.0), ('culvert_5', 0.054, 5.66, 1.0), ('culvert_2', 0.033, 2.01, 2.0), ('culvert_1', 0.014, 0.61, 2.0), ('culvert_0', 0.003, 0.09, 2.0)]
{'status': 'OPTIMAL', 'renew': ['culvert_4', 'culvert_3'], 'cost': 26000000.0, 'risk_before': 32339390.946346328, 'risk_after': 10763293.704812527, 'deferred': ['culvert_5', 'culvert_2', 'culvert_1', 'culvert_0']}
{'keep_and_repair_eac': 4000000.0, 'replace_eac': 2493846.077620265, 'cheaper': 'replace', 'note': 'equivalent annual cost comparison; service and safety risks are assessed alongside it'}
```

The fit recovers the true parameters (shape 2.8, scale 35) to within sampling error. The labs show that it
converges as the sample grows.

### 15.2 Geospatial screening (§7.7)

The geospatial tools are:

- point-in-polygon by ray casting;
- segment intersection;
- conflicts between project features and constraint layers;
- the exposed share of a corridor inside a hazard zone;
- coverage gaps beyond a service radius.

Production geometry uses PostGIS, GEOS and GDAL (INTEGRATE). These functions are for screening.

```python
from quflow_government.infrastructure import spatial_conflicts, exposure, coverage_gaps
flood_zone = [(34.76, -0.11), (34.80, -0.11), (34.80, -0.13), (34.76, -0.13)]
protected = [(34.83, -0.14), (34.86, -0.14), (34.86, -0.17), (34.83, -0.17)]
features = {"rn_clinic": {"type": "Point", "coordinates": [34.77, -0.12]}, "lake_boreholes": {"type": "Point", "coordinates": [34.73, -0.09]},
            "kanga_road": {"type": "LineString", "coordinates": [[34.70, -0.12], [34.85, -0.12], [34.85, -0.16]]}}
print(spatial_conflicts(features, {"flood_zone": {"fz1": flood_zone}, "protected_area": {"pa1": protected}}))
print(exposure([(34.70, -0.12), (34.85, -0.12), (34.85, -0.16)], flood_zone, 200))
print(coverage_gaps({"village_a": ((34.70, -0.10), 3000), "village_b": ((34.90, -0.20), 1500), "village_c": ((34.78, -0.12), 2200)},
                    {"town_hc": (34.75, -0.10), "proposed_rn_clinic": (34.77, -0.12)}, radius_m=5000))
```

*Verified output (executed at build, 0.00s):*

```text
[{'feature': 'rn_clinic', 'layer': 'flood_zone', 'polygon': 'fz1'}, {'feature': 'kanga_road', 'layer': 'flood_zone', 'polygon': 'fz1'}, {'feature': 'kanga_road', 'layer': 'protected_area', 'polygon': 'pa1'}]
{'length_m': 21127.028662669356, 'exposed_m': 4419.99474513193, 'exposed_share': 0.20921042971565096, 'method': 'midpoint sampling, 200 samples per segment'}
{'covered_share': 0.3283582089552239, 'gaps': [{'point': 'village_a', 'population': 3000, 'nearest_m': 5559.74554368887}, {'point': 'village_b', 'population': 1500, 'nearest_m': 16973.11735229917}], 'radius_m': 5000, 'note': 'straight-line distance; use network travel time for access standards'}
```

The proposed clinic site lies inside the flood zone, so the screen sends it back to design. The road crosses both
the flood zone and the protected area, and about a fifth of its length is exposed to flooding.

**Labs:** use cases 13–15 rebuild:

- the stage rules;
- NPV, IRR uniqueness and switching values, by hand;
- the Monte Carlo appraisal;
- the portfolio MILP against brute force;
- EVM;
- the Weibull fit, with and without censoring;
- ray casting.

---

# Part 6 — Module E: secure digital government transformation (§8, §11.3)

## Chapter 16 — Assessment, enterprise architecture and governed interoperability

### 16.1 A maturity baseline built on evidence (§8.2)

Maturity is scored from 0 (absent) to 4 (optimised) on the fourteen §8.2 dimensions. A score above 1 counts only
with evidence. A claim of "3" without an inventory export, a test report or similar is capped at 1 and flagged.

The roadmap is ordered by prerequisites:

- an inventory before data governance, identity and architecture;
- identity, data governance and API readiness before broad interoperability.

Connecting systems before the controls exist multiplies risk.

```python
from quflow_government.digital_government import assess_maturity, DIMENSIONS
print(len(DIMENSIONS), "dimensions")
m = assess_maturity({"system_inventory": 2, "application_architecture": 1, "api_readiness": 2, "interoperability": 3, "identity_and_access": 1,
                     "data_governance": 1, "cybersecurity": 2, "disaster_recovery": 0, "digital_skills": 2},
                    {"system_inventory": ["application inventory export (synthetic)"], "api_readiness": ["API catalogue (synthetic)"]})
print("scores:", m["scores"])
print("roadmap:", m["roadmap_order"])
for f in m["flags"]:
    print("  flag:", f)
```

*Verified output (executed at build, 0.02s):*

```text
14 dimensions
scores: {'system_inventory': 2, 'application_architecture': 1, 'api_readiness': 2, 'interoperability': 1, 'cybersecurity': 1, 'identity_and_access': 1, 'digital_skills': 1, 'data_governance': 1, 'disaster_recovery': 0}
roadmap: ['digital_skills', 'system_inventory', 'disaster_recovery', 'application_architecture', 'cybersecurity', 'data_governance', 'identity_and_access', 'api_readiness', 'interoperability']
  flag: digital_maturity_strategy: not assessed
  flag: data_architecture: not assessed
  flag: interoperability: claimed 3 without evidence; capped at 1
  flag: cybersecurity: claimed 2 without evidence; capped at 1
  flag: infrastructure_readiness: not assessed
  flag: digital_skills: claimed 2 without evidence; capped at 1
  flag: service_accessibility: not assessed
  flag: procurement_and_vendor_dependency: not assessed
```

### 16.2 Enterprise architecture and single points of failure (§8.3)

The model represents business, data, application, technology, security, integration and service elements, connected
by typed relations. From it the SDK finds:

- **single points of failure:** elements whose loss takes down a service;
- **misclassified flows:** data that moves from a CONFIDENTIAL system into a PUBLIC one;
- **missing agreements:** flows without a data-sharing agreement;
- **missing owners and specifications:** elements with no owner, and APIs with no OpenAPI specification.

```python
from quflow_government.reference_projects import maturity_project
mp = maturity_project()
print("single points of failure:")
for s in mp["architecture"]["spof"][:4]:
    print("  ", s)
print("conformance issues:")
for c in mp["architecture"]["conformance"]:
    print("  ", c)
print(mp["architecture"]["diagram"].splitlines()[:6], "...")
```

*Verified output (executed at build, 0.00s):*

```text
single points of failure:
   {'element': 'county_db', 'services': ['health_service', 'revenue_service'], 'criticality': 4}
   {'element': 'server_room', 'services': ['health_service', 'revenue_service'], 'criticality': 4}
   {'element': 'hmis', 'services': ['health_service'], 'criticality': 4}
   {'element': 'mpesa_api', 'services': ['revenue_service'], 'criticality': 4}
conformance issues:
   server_room: critical infrastructure without a recovery time objective
   mpesa_api: no institutional owner
   mpesa_api: API without an OpenAPI specification
   data flow county_db→open_portal moves CONFIDENTIAL data into a PUBLIC system
   data flow county_db→open_portal has no data-sharing agreement reference
['graph LR', '  subgraph data', '    county_db["county_db"]', '  end', '  subgraph application', '    revenue_app["revenue_app"]'] ...
```

The county's revenue and health services share one database and one server room. That is the finding to take to the
investment committee: a single failure stops both critical services.

### 16.3 Connectivity does not authorise sharing (§8.4)

Every exchange through the gateway must match a registered agreement. The agreement names:

- the legal authority and the purpose;
- the data owner and the recipient;
- the permitted fields, the access policy and the retention period;
- the security and audit requirements;
- the validity dates and both parties' signatures.

The gateway returns only the permitted fields, validates them against the agreed schema, enforces mTLS and
encryption, and audits every decision, refusals included.

```python
from quflow_government.digital_government import DataSharingAgreement, ExchangeGateway
from quflow_government.exceptions import DataSharingError, AuthorisationError
G = ExchangeGateway(today="2027-05-01")
G.register_agreement(DataSharingAgreement(
    "DSA-07", "county health services law (illustrative)", "emergency referral", "county_health", "national_referral_desk",
    ["facility_id", "beds_free", "updated"], "role:referral_officer", 30, {"mtls": True, "encryption_in_transit": True},
    "every request logged with purpose", "2027-01-01", "2027-12-31", "bed_registry",
    {"facility_id": "string", "beds_free": "integer", "updated": "date"}, ["county_health", "national_referral_desk"]))
G.connectors["bed_registry"] = lambda rid: {"facility_id": rid, "beds_free": 4, "updated": "2027-04-30", "patient_names": ["(synthetic)"], "ward_notes": "..."}
G.register_client("referral_app", "national_referral_desk", "key-fp-1", mtls=True)
G.register_client("analytics_vendor", "analytics_company", "key-fp-2", mtls=True)
print(G.request("referral_app", "DSA-07", "emergency referral", "kanga_hc", ["facility_id", "beds_free"]))
for args, kw in ((("referral_app", "DSA-07", "research", "kanga_hc", ["beds_free"]), {}),
                 (("referral_app", "DSA-07", "emergency referral", "kanga_hc", ["patient_names"]), {}),
                 (("analytics_vendor", "DSA-07", "emergency referral", "kanga_hc", ["beds_free"]), {}),
                 (("referral_app", "DSA-07", "emergency referral", "kanga_hc", ["beds_free"]), {"encrypted": False})):
    try:
        G.request(*args, **kw)
    except (DataSharingError, AuthorisationError) as e:
        print("refused:", e)
G.revoke_client_key("referral_app", "key found in a public repository")
try:
    G.request("referral_app", "DSA-07", "emergency referral", "kanga_hc", ["beds_free"])
except AuthorisationError as e:
    print("refused:", e)
print("audit events:", len(G.ledger), "| chain valid:", G.ledger.verify()[0], "|", [e.action for e in G.ledger.events][-3:])
```

*Verified output (executed at build, 0.00s):*

```text
{'data': {'facility_id': 'kanga_hc', 'beds_free': 4}, 'agreement': 'DSA-07', 'retention_days': 30, 'source': 'authoritative system: county_health', 'withheld_fields': ['patient_names', 'updated', 'ward_notes']}
refused: purpose 'research' is not the agreed purpose 'emergency referral'
refused: fields ['patient_names'] are not permitted by DSA-07 (possible data leakage blocked)
refused: analytics_company is not the recipient named in DSA-07
refused: DSA-07 requires encryption in transit (missing encryption)
refused: client key revoked (compromised integration key): rotate credentials
audit events: 7 | chain valid: True | ['exchange.refused', 'client.key_revoked', 'exchange.refused']
```

Authoritative registries stay authoritative. The gateway passes each request to the owning system's connector and
keeps no copy of the record (§8.5).

Two more mechanisms protect message delivery:

- **Event deduplication:** event ids make at-least-once delivery safe.
- **Signed webhooks:** HMAC signatures with a timestamp window reject replayed messages.

```python
from quflow_government.digital_government import sign_webhook, verify_webhook
seen = []
print(G.consume_event("evt-1", {"x": 1}, lambda p: seen.append(p) or "processed"), G.consume_event("evt-1", {"x": 1}, lambda p: seen.append(p)), len(seen))
sig = sign_webhook(b"shared-secret", '{"incident":"INC-0001"}', 1_800_000_000)
print(verify_webhook(b"shared-secret", '{"incident":"INC-0001"}', 1_800_000_000, sig, now=1_800_000_100))
try:
    verify_webhook(b"shared-secret", '{"incident":"INC-0001"}', 1_800_000_000, sig, now=1_800_009_000)
except AuthorisationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'duplicate': False, 'result': 'processed'} {'duplicate': True, 'result': 'processed'} 1
True
refused: webhook timestamp outside the tolerance window (possible replay)
```

## Chapter 17 — Workflows, identity and Zero Trust

### 17.1 Workflows that follow the law, not a template (§8.6)

Each workflow declares its own states and transitions. For each transition it names the roles allowed to make it
and the documents required, and each state has a statutory deadline in **working days**. A refusal must carry a
written reason, and an appeal route exists. A complaint, a permit and an inter-agency referral are different
definitions; no single approval logic is assumed.

```python
from quflow_government.digital_government import WorkflowEngine, permit_workflow, WorkflowDefinition, Transition, add_working_days
from quflow_government.exceptions import ValidationError, StateTransitionError
W = WorkflowEngine(holidays=["2027-06-01"])
W.define(permit_workflow())
W.open("BP-2027-118", "building_permit", "2027-05-24", "registry")
for attempt in (lambda: W.move("BP-2027-118", "SCREENED", "r1", "registry_officer", "2027-05-25"),):
    try:
        attempt()
    except ValidationError as e:
        print("refused:", e)
W.attach("BP-2027-118", "application_form", "r1"); W.attach("BP-2027-118", "site_plan", "r1")
W.move("BP-2027-118", "SCREENED", "r1", "registry_officer", "2027-05-25")
try:
    W.move("BP-2027-118", "INSPECTION", "applicant_1", "applicant", "2027-05-26")
except AuthorisationError as e:
    print("refused:", e)
print("10 working days from 25 May (1 June is a public holiday):", add_working_days("2027-05-25", 10, {"2027-06-01"}))
print("overdue on 15 June:", W.overdue("2027-06-15"))
print(WorkflowDefinition("bad", "bad", "", "A", ("Z",), [Transition("A", "B", ("clerk",))]).validate())
```

*Verified output (executed at build, 0.00s):*

```text
refused: BP-2027-118: documents required for SCREENED: ['application_form', 'site_plan']
refused: BP-2027-118: role 'applicant' cannot move SCREENED → INSPECTION (allowed ('planning_officer',))
10 working days from 25 May (1 June is a public holiday): 2027-06-09
overdue on 15 June: [{'case': 'BP-2027-118', 'state': 'SCREENED', 'due': '2027-06-09', 'overdue_wd': 4, 'escalate_to': 'director_planning'}]
['no legal mandate recorded for the workflow', 'state Z is unreachable', 'no final state is reachable']
```

### 17.2 Identity: no shadow national ID database (§8.7)

Identities come from the authoritative identity provider through federation. The SDK keeps only a pairwise
pseudonymous subject id. Each service's risk sets its required assurance levels (IAL, AAL and FAL, in the sense of
NIST SP 800-63-4). Assertions are checked for issuer, audience, expiry, signature and revocation.

```python
from quflow_government.digital_government import (required_assurance, check_authentication, sign_assertion, validate_assertion,
                                                  reject_national_id_storage)
from quflow_government.exceptions import GuardrailViolation
print({lvl: required_assurance(lvl) for lvl in ("low", "moderate", "high")})
try:
    check_authentication({"IAL": 2, "AAL": 1, "FAL": 2}, "moderate")
except AuthorisationError as e:
    print("refused:", e)
keys = {"idp.gov.example": b"demo-key"}
tok = sign_assertion({"iss": "idp.gov.example", "aud": "quflow", "sub": "ppid-7f3a", "exp": 2000, "nbf": 0, "jti": "j-1"}, keys["idp.gov.example"])
print("subject:", validate_assertion(tok, keys, "quflow", 1500)["sub"])
for now, aud, revoked in ((2600, "quflow", set()), (1500, "other_service", set()), (1500, "quflow", {"j-1"})):
    try:
        validate_assertion(tok, keys, aud, now, revoked)
    except AuthorisationError as e:
        print("refused:", e)
try:
    reject_national_id_storage({"name": "(synthetic)", "national_id": "00000000"})
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'low': {'IAL': 1, 'AAL': 1, 'FAL': 1}, 'moderate': {'IAL': 2, 'AAL': 2, 'FAL': 2}, 'high': {'IAL': 3, 'AAL': 3, 'FAL': 3}}
refused: assurance too low for a moderate-impact service: {'AAL': (1, 2)} (have, need)
subject: ppid-7f3a
refused: assertion expired (expired credentials)
refused: assertion was issued for audience 'quflow', not for this service 'other_service'
refused: credential revoked
refused: field 'national_id': QUFlow does not store national identity numbers; use the identity provider's pairwise pseudonymous identifier (no shadow identity database, §8.7)
```

### 17.3 Zero Trust: every request evaluated (§8.9)

The policy decision point evaluates each request on its own merits. It checks:

- identity, credential validity and assurance level;
- the role's permission for the action;
- the institution, area and purpose;
- device posture;
- the subject's clearance against the resource's classification.

Network location confers nothing. Privileged access is granted just in time, with an approver and an expiry.

```python
from quflow_government.digital_government import PolicyDecisionPoint, Subject, Resource, access_review
pdp = PolicyDecisionPoint({"planner": {"read"}, "records_admin": {"read", "write"}})
s = Subject("ppid-7f3a", "mjini_county", {"planner"}, "CONFIDENTIAL", {"kanga"})
res = Resource("permits_db", "mjini_county", "CONFIDENTIAL", "kanga", "moderate", {"permit_processing"})
good_device = {"managed": True, "patched": True, "disk_encrypted": True}
print(pdp.decide(s, "read", res, "permit_processing", good_device, "2027-05-01T10:00")["allow"])
print(pdp.decide(s, "write", res, "marketing", {"managed": False}, "2027-05-01T10:00")["reasons"])
pdp.grant_elevation("ppid-7f3a", "records_admin", "ciso_1", "2027-05-01T12:00", "correct data-entry error, ticket SR-221")
print("11:00:", pdp.decide(s, "write", res, "permit_processing", good_device, "2027-05-01T11:00")["allow"],
      "| 13:00:", pdp.decide(s, "write", res, "permit_processing", good_device, "2027-05-01T13:00")["allow"])
print(access_review([Subject("u1", "c", {"admin"}, last_login="2027-01-02"), Subject("svc-batch", "c", {"read"}, kind="service_account"),
                     Subject("u2", "c", {"planner"}, credential_expiry="2027-03-31")], "2027-05-01"))
```

*Verified output (executed at build, 0.00s):*

```text
True
["no role grants 'write'", "purpose 'marketing' not permitted for this resource", 'device posture does not meet policy (managed, patched, encrypted)']
11:00: True | 13:00: False
{'dormant': ['u1'], 'expired_credentials': ['u2'], 'privileged_people': ['u1'], 'ownerless_service_accounts': ['svc-batch']}
```

## Chapter 18 — Security, data governance, resilience and post-quantum migration

### 18.1 Controls, threats and Zero Trust maturity (§8.8–8.9)

The control catalogue maps to the six NIST CSF 2.0 functions: GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND and
RECOVER. A control claimed IMPLEMENTED without evidence is recorded as PARTIAL. STRIDE is applied to each data flow.
Zero Trust maturity is tracked per pillar, and buying a product does not move a pillar.

None of this is a certification (§15.5).

```python
from quflow_government.digital_government import control_assessment, threat_model, zero_trust_maturity
ca = control_assessment({"GV-1": "IMPLEMENTED", "ID-1": "IMPLEMENTED", "PR-1": "PARTIAL", "PR-3": "IMPLEMENTED", "DE-1": "NOT_IMPLEMENTED", "RC-1": "NOT_IMPLEMENTED"},
                        {"GV-1": "approved security policy (synthetic)", "ID-1": "inventory export"})
print({k: (round(v, 2) if v is not None else None) for k, v in ca["by_function"].items()}, "| flags:", ca["flags"])
print("first gaps:", ca["gaps"][:6])
for t in threat_model([{"id": "citizen_portal->permits_api", "crosses_trust_boundary": True, "authenticated": True, "encrypted": True,
                        "logged": True, "rate_limited": False, "authorised": False, "classification": "CONFIDENTIAL"}]):
    print("  ", t)
print(zero_trust_maturity({"identity": "advanced", "devices": "initial", "data": "initial"}, {"identity": "SSO + phishing-resistant MFA rollout report"},
                          products=["ZT network product (purchased)"]))
```

*Verified output (executed at build, 0.00s):*

```text
{'GOVERN': 1.0, 'IDENTIFY': 1.0, 'PROTECT': 0.5, 'DETECT': 0.0, 'RESPOND': None, 'RECOVER': 0.0} | flags: ['PR-3: IMPLEMENTED claimed without evidence; recorded as PARTIAL']
first gaps: ['GV-2', 'ID-2', 'ID-3', 'PR-1', 'PR-2', 'PR-3']
   {'flow': 'citizen_portal->permits_api', 'threat': 'tampering', 'mitigation': 'end-to-end integrity: sign messages (TLS protects only the transport hop)', 'priority': 'high'}
   {'flow': 'citizen_portal->permits_api', 'threat': 'denial of service', 'mitigation': 'rate limiting and quotas', 'priority': 'high'}
   {'flow': 'citizen_portal->permits_api', 'threat': 'elevation of privilege', 'mitigation': 'per-request authorisation (policy decision point)', 'priority': 'high'}
{'pillars': {'identity': 'advanced', 'devices': 'traditional', 'networks': 'traditional', 'applications_workloads': 'traditional', 'data': 'traditional'}, 'next_increment': ['devices', 'networks'], 'flags': ['devices: stage initial claimed without evidence; recorded as traditional', 'data: stage initial claimed without evidence; recorded as traditional'], 'products_listed': ['ZT network product (purchased)'], 'note': 'purchasing a zero-trust product is not a zero-trust posture; stages move on evidence of operation'}
```

### 18.2 Data governance and privacy (§8.10)

For Kenyan deployments, assessments are configured under the Data Protection Act, 2019, its regulations and the
guidance of the Office of the Data Protection Commissioner. Legal review is required for each deployment. The SDK
supports this work with:

- an inventory and issue list;
- minimisation;
- retention sweeps that respect legal holds;
- data-subject requests;
- DPIA triggers;
- a breach-notification clock whose deadline is configured, not assumed.

```python
from quflow_government.digital_government import DataAsset, governance_issues, minimise, retention_sweep, dsr_request, dpia_required, breach_clock
cases = DataAsset("permit_cases", "Director of Planning", "records officer", "CONFIDENTIAL", True, ["permit processing"], "statutory duty (illustrative)",
                  ["applicant_name", "plot_no", "phone", "decision"], 730, "KE",
                  records=[{"id": "c1", "created": "2024-03-01", "subject": "s1"}, {"id": "c2", "created": "2026-11-01", "subject": "s2"},
                           {"id": "c3", "created": "2023-05-01", "subject": "s1"}])
crm = DataAsset("vendor_crm_copy", "ICT", "", "INTERNAL", True, [], None, ["name", "phone"], 0, "US", encrypted_at_rest=False)
print(governance_issues([cases, crm]))
print(minimise(["applicant_name", "phone", "plot_no", "decision"], ["plot_no", "decision"]))
print(retention_sweep(cases, "2027-05-01", holds=["c3"]))
print(dsr_request("erasure", cases, "s1", legal_exceptions=["planning records retention duty (illustrative)"], received="2027-05-01"))
print(dpia_required(cases, large_scale=True, sensitive_categories=False, systematic_monitoring=False, new_technology=True))
print(breach_clock("2027-05-02T09:30:00"))
```

*Verified output (executed at build, 0.00s):*

```text
{'vendor_crm_copy': ['personal data without a lawful basis', 'personal data classified INTERNAL', 'no declared purpose (purpose limitation)', 'not encrypted at rest (missing encryption)', 'stored in US: cross-border transfer needs an approved safeguard', 'no retention period']}
{'keep': ['decision', 'plot_no'], 'drop': ['applicant_name', 'phone'], 'minimised': False}
{'due_for_deletion': ['c1'], 'on_legal_hold': ['c3'], 'retention_days': 730}
{'kind': 'erasure', 'records_found': 2, 'outcome': 'PARTIAL_OR_REFUSED_WITH_REASONS', 'note': "retained under ['planning records retention duty (illustrative)']; the subject is told why", 'due': '2027-05-31', 'deadline_source': 'configure from the applicable regulations (Kenya: Data Protection Act, 2019 and its regulations)'}
{'required': True, 'triggers': ['large-scale processing', 'new technology'], 'note': 'assess under the applicable law (Kenya: Data Protection Act, 2019, and ODPC guidance)'}
{'detected_at': '2027-05-02T09:30:00', 'notify_regulator_by': '2027-05-05T09:30:00', 'basis': '72 h configured (verify against the current regulations)'}
```

### 18.3 Resilience: recovery objectives that are tested (§8.11)

Each service has a criticality tier, and the tier sets the strictest recovery time objective (RTO) and recovery
point objective (RPO) allowed. A target is only credible if a restore test achieved it. The recovery order follows
the dependencies: the identity provider comes before the payment service that needs it.

```python
from quflow_government.digital_government import resilience_check
rc = resilience_check({"e_payments": {"tier": 1, "rto_h": 4, "rpo_h": 0.25, "backup_offline": True, "depends_on": ["idp", "core_db"],
                                      "last_test": {"achieved_rto_h": 6, "achieved_rpo_h": 0.1, "restored": True}},
                       "idp": {"tier": 2, "rto_h": 24, "rpo_h": 4, "backup_offline": False, "last_test": {"achieved_rto_h": 3, "restored": False}},
                       "core_db": {"tier": 1, "rto_h": 4, "rpo_h": 0.25, "backup_offline": True,
                                   "last_test": {"achieved_rto_h": 2, "achieved_rpo_h": 0.2, "restored": True}}})
for svc, issues in rc["issues"].items():
    print(svc, issues)
print("recovery order:", rc["recovery_order"])
```

*Verified output (executed at build, 0.00s):*

```text
e_payments ['test achieved RTO 6 h > target 4 h', 'depends on idp (tier 2), which recovers more slowly']
idp ['last recovery test failed to restore (inadequate backup recovery)', 'no offline or immutable backup copy']
recovery order: ['core_db', 'idp', 'e_payments']
```

The payment service is tier 1, but it depends on a tier-2 identity provider whose last restore test failed. The
payment service's 4-hour RTO is therefore not credible. That is a dependency gap the service's own figures would
never show.

### 18.4 Post-quantum migration planning (§11.3)

Four disciplines are kept separate: quantum optimisation research, quantum computing infrastructure, post-quantum
cryptography and quantum-safe transformation. PQC work here is **planning**:

- a cryptographic inventory;
- vulnerability classification: RSA, ECC and Diffie–Hellman are broken by Shor's algorithm, while AES-128 should move
  to AES-256 because of Grover's algorithm;
- **Mosca's inequality** for urgency. If the data's confidentiality life *x* plus the migration time *y* exceeds the
  assumed years *z* until a cryptographically relevant quantum computer, migration is already late. *z* is a stated
  planning assumption.

The targets are the NIST standards: ML-KEM (FIPS 203) for key establishment, and ML-DSA (FIPS 204) or SLH-DSA
(FIPS 205) for signatures. No experimental cryptography is implemented.

```python
from quflow_government.digital_government import CryptoUse, pqc_inventory
inv = pqc_inventory([CryptoUse("land_registry_signing", "signature", "RSA-2048", "PKI / document signing", 30, 5),
                     CryptoUse("tax_portal_tls", "key_establishment", "ECDH-P256", "TLS 1.3", 10, 4, vendor_pqc_support=True),
                     CryptoUse("ward_wifi_vpn", "key_establishment", "DH-2048", "IPsec", 1, 3),
                     CryptoUse("backups", "encryption", "AES-128", "storage", 20, 1), CryptoUse("audit_hashes", "hash", "SHA-256", "ledger", 10, 1)],
                    threat_years=12)
for r in inv["inventory"]:
    print(f"  {r['system']:<22} {r['algorithm']:<10} x+y={r['mosca']['x'] + r['mosca']['y']:>4} z={r['mosca']['z']}  {r['urgency']:<7} -> {r['target']}"
          + (f"  [blocker: {r['blocker']}]" if r["blocker"] else ""))
print(inv["assumption"])
```

*Verified output (executed at build, 0.00s):*

```text
  land_registry_signing  RSA-2048   x+y=  35 z=12  URGENT  -> ML-DSA (FIPS 204) or SLH-DSA (FIPS 205) for long-lived roots  [blocker: vendor PQC support not available]
  tax_portal_tls         ECDH-P256  x+y=  14 z=12  URGENT  -> ML-KEM (FIPS 203), hybrid with ECDH where justified
  backups                AES-128    x+y=  21 z=12  REVIEW  -> AES-256
  ward_wifi_vpn          DH-2048    x+y=   4 z=12  MONITOR -> ML-KEM (FIPS 203), hybrid with ECDH where justified  [blocker: vendor PQC support not available]
  audit_hashes           SHA-256    x+y=  11 z=12  OK      -> no change required for quantum resistance on current guidance
cryptographically relevant quantum computer assumed in 12 years (planning input)
```

The land registry's signatures must remain valid for decades, so migrating them is urgent today. The VPN's short-lived
session keys can wait under the same assumption.

**Labs:** use cases 16–18 rebuild:

- the evidence cap and the roadmap ordering;
- the SPOF analysis;
- every gateway refusal;
- working-day arithmetic;
- assertion validation and PDP decisions;
- STRIDE;
- retention with legal holds;
- tier-based resilience checks;
- Mosca's inequality.

---

# Part 7 — Scenarios, cross-agency coordination, governed AI and quantum research (§9.4, §10, §11, §17)

## Chapter 19 — Connecting the modules

### 19.1 Scenarios on one snapshot (§9.4)

The scenario manager fingerprints the inputs once. It then applies each named shock, with its rationale, to a copy
of the inputs. Two rules keep comparisons honest:

- `compare` refuses result sets built on different snapshots, because the difference would mix data changes with
  assumption changes.
- A runner that modifies the snapshot is detected.

```python
from quflow_government.scenarios import STANDARD, ScenarioManager, compare
from quflow_government.exceptions import ValidationError
print(len(STANDARD), "standard scenarios:", list(STANDARD)[:7], "...")
sm = ScenarioManager({"phc_visits_per_month": 15500.0, "fleet": 16, "capital_m": 1350.0},
                     lambda i, s: {"phc_visits": i["phc_visits_per_month"] * s.get("demand_factor", 1) * s.get("population_factor", 1),
                                   "fleet_available": i["fleet"] * s.get("resource_factor", 1),
                                   "capital_m": i["capital_m"] * s.get("budget_factor", 1)})
for k in ("baseline", "increased_service_demand", "budget_reduction", "severe_weather", "resource_shortage"):
    sm.add(k, STANDARD[k], "standard county planning scenario")
sm.run()
for k, row in sm.table(["phc_visits", "fleet_available", "capital_m"])["rows"].items():
    print(f"  {k:<26}", {m: round(v, 3) if isinstance(v, float) else v for m, v in row["vs_baseline"].items()})
try:
    compare(sm, ScenarioManager({"phc_visits_per_month": 16000.0, "fleet": 16, "capital_m": 1350.0}, sm.runner))
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
14 standard scenarios: ['baseline', 'increased_service_demand', 'budget_reduction', 'population_growth', 'infrastructure_failure', 'transport_disruption', 'emergency_incident'] ...
  baseline                   {'phc_visits': 0.0, 'fleet_available': 0.0, 'capital_m': 0.0}
  increased_service_demand   {'phc_visits': 0.2, 'fleet_available': 0.0, 'capital_m': 0.0}
  budget_reduction           {'phc_visits': 0.0, 'fleet_available': 0.0, 'capital_m': -0.15}
  severe_weather             {'phc_visits': 0.15, 'fleet_available': 0.0, 'capital_m': 0.0}
  resource_shortage          {'phc_visits': 0.0, 'fleet_available': -0.2, 'capital_m': 0.0}
refused: scenario sets use different input snapshots; their differences would mix data and assumption changes
```

### 19.2 Resource → service (§17.1)

The chain runs from forecast demand, through service cells and the budget allocation, to coverage. Wards without a
population denominator are excluded and listed. They are never guessed.

```python
from quflow_government import demo
from quflow_government.coordination import resource_to_service
rts = resource_to_service(demo.histories(), "phc", {w: v[4] for w, v in demo.WARDS.items()}, {w: v[3] for w, v in demo.WARDS.items()},
                          {w: (v[2] * 0.7 if v[3] is None else min(v[2] * 0.7, v[3])) for w, v in demo.WARDS.items()}, demo.budget())
a = rts["allocation"]
print(rts["chain"], "|", a["status"])
for c in a["cells"]:
    print(f"  {c['area']:<12} forecast {c['demand']:7.0f}  served {c['served']:7.0f}  coverage {c['coverage_before']:.2f} -> {c['coverage_after']:.2f}  {c['binding']}")
```

*Verified output (executed at build, 0.03s):*

```text
demand forecast → service cells → allocation → coverage | PARTIAL
  town_centre  forecast    6132  served    6132  coverage 0.70 -> 1.00  ['demand[phc@town_centre]']
  market_ward  forecast    3614  served    3400  coverage 0.70 -> 0.94  ['capacity[phc@market_ward]']
  kanga        forecast    2290  served    1800  coverage 0.70 -> 0.79  ['capacity[phc@kanga]']
  lakeside     forecast    1578  served    1500  coverage 0.71 -> 0.95  ['capacity[phc@lakeside]']
  rural_east   forecast    1112  served     700  coverage 0.63 -> 0.63  ['capacity[phc@rural_east]']
  rural_north  forecast     823  served     823  coverage 0.68 -> 1.00  ['demand[phc@rural_north]']
```

Next month's forecast PHC demand exceeds clinic capacity in four wards: Market, Kanga, Lakeside and Rural East. In
each of them the binding row is facility **capacity**, not money. Town Centre is within capacity, and Rural North has
no capacity record, so its full demand is treated as achievable (a data gap the planning officer should close). A
**capital** question (Chapter 14) is therefore hiding behind a **budget** question. Because both modules share one
foundation, that is visible.

### 19.3 Transport → service access (§17.3)

Doubling the rural feeder's frequency (R3 from every 90 to every 45 minutes) changes door-to-hospital times:

```python
from quflow_government.coordination import transport_access_change
from quflow_government.transport import TransitNetwork, load_feed, samples
before = TransitNetwork(load_feed(samples.feed_files()), "2027-03-01")
after = TransitNetwork(load_feed(samples.feed_files({"R3": 45})), "2027-03-01")
ch = transport_access_change(before, after, samples.AREAS, {"hospital": ["HS"], "secondary_school": ["SC"]}, "07:00:00", 60)
print("rural_east:", ch["minutes"]["rural_east"])
print("gainers:", ch["gainers"], "| losers:", ch["losers"])
print("share within 60 min (before, after):", {k: tuple(round(x, 3) for x in v) for k, v in ch["share_within_standard"].items()})
```

*Verified output (executed at build, 0.08s):*

```text
rural_east: {'hospital': {'before': 156.0, 'after': 111.0}, 'secondary_school': {'before': 192.0, 'after': 152.0}}
gainers: {'hospital': ['rural_east'], 'secondary_school': ['rural_east']} | losers: {'hospital': [], 'secondary_school': []}
share within 60 min (before, after): {'hospital': (0.873, 0.873), 'secondary_school': (0.873, 0.873)}
```

Rural East's trip to the hospital falls from 156 to 111 minutes. That is a large gain, but it is still beyond the
60-minute standard, so the share of people within the standard does not change. Rural North has no stop at all, and
frequency cannot fix that. Pairing the change with the infrastructure scenario below shows what would.

### 19.4 Infrastructure → service outcomes (§17.5)

```python
from quflow_government.coordination import infrastructure_access_change
up = infrastructure_access_change(demo.road_network(), [("kanga", "rural_east", 22)], {w: v[0] for w, v in demo.WARDS.items()}, ["hospital"], 45)
print("before:", up["before_min"]); print("after: ", up["after_min"])
print(f"within 45 min: {up['share_within_before']:.1%} -> {up['share_within_after']:.1%} | newly within: {up['newly_within']}")
```

*Verified output (executed at build, 0.00s):*

```text
before: {'town_centre': 15.0, 'market_ward': 8.0, 'kanga': 33.0, 'lakeside': 45.0, 'rural_east': 73.0, 'rural_north': 90.0}
after:  {'town_centre': 15.0, 'market_ward': 8.0, 'kanga': 33.0, 'lakeside': 45.0, 'rural_east': 55.0, 'rural_north': 90.0}
within 45 min: 84.5% -> 84.5% | newly within: []
```

Upgrading the Kanga–Rural East road cuts Rural East's drive from 73 to 55 minutes. That is still outside the
45-minute standard, so the access figure does not move. This is exactly the kind of result a single-project appraisal
would miss: the road helps, but on its own it does not close the access gap. A clinic, a transport service or both
are needed.

### 19.5 Preparedness → response, and cross-agency coordination (§17.2, §17.4)

```python
from quflow_government.coordination import preparedness_to_response, CoordinationHub, deployment_profile, label
E = demo.emergency()
pr = preparedness_to_response(E["resources"], E["plan"], "mjini_county", list(E["registry"].incidents.values()), E["travel_min"],
                              E["requirements"], "2027-04-10", reserves={("town_centre", "ambulance"): 1})
print("unfilled:", pr["allocation"]["unfilled"], "| mutual-aid options:", pr["mutual_aid_options"])
H = CoordinationHub(); H.agreements[("mjini_county", "neighbour_county")] = "MA-2026-03"
H.request("REQ-1", "mjini_county", "neighbour_county", {"rescue_boat": 1}, "Lakeside flood response", "duty_officer_1")
print(H.decide("REQ-1", "officer_neighbour", "neighbour_county", {"rescue_boat": 1}, "boat available; 8 h activation"))
print(label("RECOMMENDATION", "sw"), "|", label("PARTIAL", "sw"))
print(deployment_profile(1.3, "intermittent", 2, ["en", "sw"], ["IFMIS export", "paper registers"]))
```

*Verified output (executed at build, 0.02s):*

```text
unfilled: {'INC-0002/swift_water': 1} | mutual-aid options: [{'unfilled': 'INC-0002/swift_water', 'agreement': 'MA-2026-03', 'provider': 'neighbour_county', 'kind': 'rescue_boat', 'available': 2, 'activation_hours': 8}]
{'id': 'REQ-1', 'requester': 'mjini_county', 'provider': 'neighbour_county', 'need': {'rescue_boat': 1}, 'purpose': 'Lakeside flood response', 'agreement': 'MA-2026-03', 'status': 'ACCEPTED', 'accepted': {'rescue_boat': 1}, 'decided_by': 'officer_neighbour', 'reason': 'boat available; 8 h activation', 'shortfall': {}}
Pendekezo: linahitaji uamuzi ulioidhinishwa | Baadhi ya mahitaji hayajatimizwa
{'start_with': ['public_resources (one workflow)', 'infrastructure registry'], 'deployment': 'government-approved cloud or on-premises', 'offline_first': True, 'sync': 'FieldSync with human conflict resolution', 'integration': ['CSV/flat-file import from IFMIS export first; API later', 'CSV/flat-file import from paper registers first; API later'], 'support_model': 'managed support and training', 'languages': ['en', 'sw'], 'ui_labels_available': ['en', 'sw'], 'note': 'start with one well-defined workflow and demonstrate value (§24)'}
```

The preparedness registry and the incident allocation use the same records, so the unfilled Lakeside boat maps
directly to the signed mutual-aid agreement. The neighbouring county decides on its own resources; the hub records
the request and the decision and replaces nobody's system. The deployment profile starts from the institution's own
baseline (§17.7).

## Chapter 20 — Governed AI (§10)

### 20.1 The model card is the gate

Every model needs the twelve §10.6 items:

- purpose;
- data provenance;
- training data;
- validation;
- metrics;
- uncertainty;
- limitations;
- fairness assessment;
- security assessment;
- human oversight;
- drift monitoring;
- rollback plan.

Version history lives in the registry. A purpose that would make the model a decision authority is refused outright.

```python
from quflow_government.ml import ModelCard, ModelRegistry
from quflow_government.exceptions import GuardrailViolation
card = dict(name="phc_demand", purpose="forecast monthly clinic visits for planning", data_provenance="county HMIS aggregates (synthetic)",
            training_data="2024-2026 monthly ward counts", validation="rolling-origin backtest, 6-month hold-out", metrics={"mape": 0.11},
            uncertainty="quasi-Poisson intervals", limitations=["no outbreak shocks", "short history for new wards"],
            fairness_assessment="error compared across rural and urban wards", security_assessment="aggregate data only",
            human_oversight="planning officer reviews every forecast", drift_monitoring="PSI monthly on inputs", rollback_plan="previous version retained")
reg = ModelRegistry()
v1 = reg.register(ModelCard(**card)); v2 = reg.register(ModelCard(**{**card, "training_data": "2024-2027 monthly ward counts", "metrics": {"mape": 0.09}}))
reg.promote("phc_demand", v1, "analyst_a", {"mape": ("<=", 0.15)}); reg.promote("phc_demand", v2, "analyst_b", {"mape": ("<=", 0.15)})
print("production:", reg.production("phc_demand").version == v2, "| rollback ->", reg.rollback("phc_demand", "lead", "input drift").version == v1)
for bad in ({**card, "purpose": "determine eligibility for cash transfers"}, {**card, "fairness_assessment": ""}):
    try:
        ModelCard(**bad)
    except (GuardrailViolation, ValidationError) as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
production: True | rollback -> True
refused: model purpose 'determine eligibility for cash transfers' would make AI a decision authority (§10.5, §21.1)
refused: model card incomplete (§10.6): ['fairness_assessment']
```

### 20.2 Anomalies, drift and AI suggestions

- **Budget anomalies:** robust z-scores, 0.6745 (x − median)/MAD, flag lines for review. They establish nothing about
  wrongdoing.
- **Drift:** the population stability index (PSI) measures it. Below 0.1 is stable; above 0.25 means major drift.
- **Report triage:** a naive-Bayes classifier *suggests* a category with a probability. The report stays unverified
  until a responder reviews it.
- **Situation summaries:** extractive only. Every sentence is quoted from a source report and labelled as a draft.

```python
import numpy as np
from quflow_government.ml import budget_anomalies, psi, ReportClassifier, extractive_summary
print(budget_anomalies({"fuel": [4.1, 4.3, 3.9, 4.2, 4.0, 4.4, 11.8, 4.2], "stationery": [1.0, 1.1, 0.9, 1.0, 1.2, 1.0, 1.1, 1.0]}))
rng = np.random.default_rng(0)
print(psi(rng.normal(300, 40, 5000), rng.normal(302, 40, 5000)), psi(rng.normal(300, 40, 5000), rng.normal(340, 55, 5000)))
texts = ["river burst its banks water rising homes flooded", "road flooded bridge washed away", "fire in market stalls heavy smoke",
         "bush fire spreading with wind", "cholera cases at clinic diarrhoea", "vomiting and diarrhoea cases rising in school"]
clf = ReportClassifier().fit(texts, ["FLOOD", "FLOOD", "WILDFIRE", "WILDFIRE", "PUBLIC_HEALTH", "PUBLIC_HEALTH"])
print(clf.predict("water entering homes near the river", "rep-81"))
print(extractive_summary([{"id": "rep-1", "text": "Water is rising at Kanga. Two roads are closed."},
                          {"id": "rep-3", "text": "The school shelter is full. Food is needed tonight."}], ["water", "shelter", "closed", "food"]))
```

*Verified output (executed at build, 0.00s):*

```text
[{'line': 'fuel', 'period': 6, 'value': 11.8, 'robust_z': 34.17466666666658, 'status': 'FLAGGED_FOR_REVIEW', 'note': 'statistical anomaly only; not evidence of wrongdoing'}]
{'psi': 0.009836425167868404, 'level': 'stable'} {'psi': 0.6805784211337607, 'level': 'major drift: review or retrain'}
{'suggested_category': 'FLOOD', 'probability': 0.7822630539183191, 'status': 'AI_SUGGESTION', 'source_report': 'rep-81', 'requires_review': True, 'note': 'a triage suggestion; the report stays unverified until a responder reviews it'}
{'draft': [{'sentence': 'Water is rising at Kanga.', 'source': 'rep-1'}, {'sentence': 'Two roads are closed.', 'source': 'rep-1'}, {'sentence': 'The school shelter is full.', 'source': 'rep-3'}, {'sentence': 'Food is needed tonight.', 'source': 'rep-3'}], 'status': 'DRAFT_FOR_REVIEW', 'method': 'extractive (no generated text); every sentence is quoted from a source report'}
```

## Chapter 21 — Quantum research, benchmarked honestly (§11)

Budget-constrained project selection is a knapsack problem: maximise Σ vᵢxᵢ subject to Σ cᵢxᵢ ≤ B. As a QUBO, binary
slack bits s turn the inequality into an equality, and a penalty enforces it:

  P (Σ cᵢxᵢ + Σₖ 2ᵏ sₖ − B)²

The penalty P must exceed any gain from breaking the budget. The study compares the exact classical optimum,
simulated annealing, QAOA at depth p = 1 (simulated as a statevector) and exhaustive QUBO search. It also reports
every §11.4 item.

```python
from quflow_government.quantum import project_selection_qubo, brute_force, decode_selection, exact_selection, study
v, c, B = [78, 62, 55, 40, 70], [4, 3, 3, 6, 5], 10          # benefit scores; costs in 50M units; budget 500M
Q, meta = project_selection_qubo(v, c, B)
print(meta)
xb, e = brute_force(Q)
print("QUBO optimum:", decode_selection(xb, v, c, B), "| exact:", exact_selection(v, c, B), "| energy + constant:", round(e + meta["constant"], 6))
st = study("capital project selection", Q, lambda z: (lambda r: None if r is None else -r)(decode_selection(z, v, c, B)),
           lambda: -exact_selection(v, c, B), meta["encoding"], 1, seed=3)
for r in st["results"]:
    print("  ", {k: (round(x, 4) if isinstance(x, float) else x) for k, x in r.items()})
print(st["hardware_note"], "|", st["statement"][:150])
```

*Verified output (executed at build, 0.29s):*

```text
{'items': 5, 'slack_bits': 4, 'penalty': 306, 'constant': 30600, 'encoding': 'knapsack with binary slack', 'note': 'slack bits cover 0…(2^k − 1)·unit; budgets that are not reachable exactly need a finer unit'}
QUBO optimum: 195 | exact: 195 | energy + constant: -195.0
   {'method': 'exact classical (production)', 'objective': -195, 'feasible': True, 'seconds': 0.0}
   {'method': 'simulated annealing (quantum-inspired)', 'objective': -78, 'feasible': True, 'seconds': 0.1442}
   {'method': 'QAOA p=1 (statevector simulation)', 'objective': -140, 'feasible': True, 'feasibility_rate': 0.4883, 'p_optimal': 0.002, 'seconds': 0.1463}
   {'method': 'QUBO exhaustive', 'objective': -195, 'feasible': True, 'seconds': 0.0003}
simulated on CPU; no QPU used | No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remai
```

The QUBO's exhaustive optimum equals the exact optimum, so the encoding is correct. The heuristics are another
matter. Annealing and QAOA may return worse selections, or fail to return a feasible one at all, and the table
shows which happened in this run.

None of this is evidence of quantum advantage. A five-project problem is solved exactly in microseconds, and
everything here ran on a CPU.

**Labs:** use case 19 rebuilds:

- the scenario snapshot rule;
- the three coordination chains;
- the model-card gate and rollback;
- PSI and the robust z-score, by hand;
- naive Bayes;
- the QUBO expansion, checked term by term.

---

# Part 8 — Guardrails, the platform, the failure catalogue and the reference projects (§12–16, §18–24)

## Chapter 22 — The §21 guardrails in code

§21 sets out five guardrails, each enforced by a function:

| Guardrail | Function | What it refuses |
|---|---|---|
| 21.1 No autonomous authority | `require_authorised_decision` | any prohibited action without a named official and authority |
| 21.2 No political manipulation | `check_allocation_criteria` | political criteria, demographic proxies, undocumented weights |
| 21.3 No indiscriminate surveillance | `check_personal_processing` | bulk monitoring; personal processing without a lawful basis, necessity and retention |
| 21.4 No opaque benefit decisions | `check_eligibility_workflow` | black-box eligibility, or a workflow missing rules, review, explanation, appeal or evidence |
| 21.5 Emergency safety | `emergency_safety_check` | autonomous dispatch; recommendations with no commander |

The emergency check also flags stale and unverified data on every output.

```python
from quflow_government.guardrails import (check_personal_processing, check_eligibility_workflow, emergency_safety_check, PROHIBITED_AUTONOMOUS_ACTIONS)
from quflow_government.exceptions import GuardrailViolation
print(len(PROHIBITED_AUTONOMOUS_ACTIONS), "prohibited autonomous actions:", list(PROHIBITED_AUTONOMOUS_ACTIONS))
for f in (lambda: check_personal_processing("track all residents' phones for planning", "consent", ["location"], "n/a", scope="bulk", retention_days=30),
          lambda: check_personal_processing("contact households in a flood zone", None, ["phone"], None),
          lambda: check_eligibility_workflow("social protection regulations (illustrative)", "black_box", True, True, "appeals board", True),
          lambda: check_eligibility_workflow(None, "rules_engine", False, True, None, True),
          lambda: emergency_safety_check([], "2027-04-10T08:00", 60, "cmd", dispatch_mode="autonomous"),
          lambda: emergency_safety_check([], "2027-04-10T08:00", 60, None)):
    try:
        f()
    except GuardrailViolation as e:
        print("refused:", e)
print(check_personal_processing("notify households in a mapped flood zone", "public safety duty (illustrative)", ["phone"],
                                "aggregate warnings cannot reach individual households in time", scope="targeted", retention_days=30))
print(emergency_safety_check([{"id": "r1", "observed_at": "2027-04-10T05:30", "verified": True, "uncertainty": "±2 h"},
                              {"id": "r2", "observed_at": "2027-04-10T07:40", "verified": False}], "2027-04-10T08:00", 60, "cmd_wanjiku"))
```

*Verified output (executed at build, 0.00s):*

```text
10 prohibited autonomous actions: ['approve_expenditure', 'change_appropriation', 'award_contract', 'determine_entitlement', 'deny_essential_service', 'final_emergency_command', 'issue_credential', 'final_planning_decision', 'law_enforcement_action', 'immigration_decision']
refused: indiscriminate monitoring of people is not supported (§21.3)
refused: personal data processing refused: no lawful basis recorded; necessity not documented (why aggregate or de-identified data would not suffice); no retention period
refused: black-box models may not approve or deny public benefits (§21.4)
refused: eligibility workflow refused; missing: legally authorised rules, human review, accessible appeal process
refused: autonomous dispatch is not supported; recommendations go to the incident commander (§21.5)
refused: no incident commander recorded: command authority must be preserved (§21.5)
{'purpose': 'notify households in a mapped flood zone', 'legal_basis': 'public safety duty (illustrative)', 'fields': ['phone'], 'scope': 'targeted', 'retention_days': 30, 'safeguards': ['access logging', 'purpose-bound access', 'retention enforcement']}
{'commander': 'cmd_wanjiku', 'stale': [('r1', 150)], 'unverified': ['r2'], 'missing_uncertainty': ['r2'], 'fallback_procedure': "use the agency's standard operating procedure and radio net if systems fail", 'release': 'RECOMMENDATION_FOR_COMMANDER', 'warnings': ['1 stale record(s)', '1 unverified report(s): not treated as confirmed facts']}
```

## Chapter 23 — The platform: API, client, CLI, Studio and integrations (§12–16)

### 23.1 The REST API: status codes are the contract (§12.3)

`GovernmentAPI.handle` runs each request through the same sequence:

1. version check;
2. API-key authentication;
3. rate limiting;
4. the national-ID storage guard;
5. routing;
6. RBAC and ABAC: tenant, institution, classification, area, and MFA for sensitive actions;
7. validation;
8. idempotency;
9. execution;
10. audit and events.

```python
from quflow_government.platform import GovernmentAPI, User, BASE, COLLECTIONS, GUARDRAIL_ACTIONS, SPECIFIED_NOT_IMPLEMENTED
from quflow_government.platform.security import totp
api = GovernmentAPI(rate_capacity=500, rate_per_s=50)
secret = b"12345678901234567890"
planner = api.add_user(User("planner_1", "mjini", "county_health", {"planner"}))
roads = api.add_user(User("roads_1", "mjini", "county_roads", {"planner"}))
other = api.add_user(User("admin_x", "other_county", "x", {"admin"}))
cec = api.add_user(User("cec_finance", "mjini", "county_health", {"budget_authority"}, totp_secret=secret))
auditor = api.add_user(User("auditor_1", "mjini", "county_health", {"auditor"}))
H = lambda k, **h: {"Authorization": f"Bearer {k}", **h}
print(len(COLLECTIONS), "collections")
out = {"no key": api.handle("GET", BASE + "/institutions")[0], "bad version": api.handle("GET", BASE + "/institutions", headers=H(planner, **{"X-API-Version": "9"}))[0]}
st, al, _ = api.handle("POST", BASE + "/public-resources/allocations", {"name": "PHC 2027 scenario", "area": "kanga"}, H(planner, **{"Idempotency-Key": "k-1"}))
out["create"] = (st, al["decision_status"])
out["same key, same body"] = api.handle("POST", BASE + "/public-resources/allocations", {"name": "PHC 2027 scenario", "area": "kanga"}, H(planner, **{"Idempotency-Key": "k-1"}))[1]["id"] == al["id"]
out["same key, new body"] = api.handle("POST", BASE + "/public-resources/allocations", {"name": "other"}, H(planner, **{"Idempotency-Key": "k-1"}))[0]
out["other institution"] = api.handle("GET", BASE + f"/public-resources/allocations/{al['id']}", headers=H(roads))[0]
out["other tenant"] = api.handle("GET", BASE + f"/public-resources/allocations/{al['id']}", headers=H(other))[0]
out["commit expenditure"] = api.handle("POST", BASE + f"/public-resources/allocations/{al['id']}/commit", {}, H(planner))[1]["error"]["code"]
out["auto-dispatch body"] = api.handle("POST", BASE + "/emergency/deployments", {"incident_id": "INC-1", "resource_id": "boat-1", "mode": "dispatch"}, H(planner))[0]
out["live dispatch endpoint"] = api.handle("POST", BASE + "/emergency/deployments/x/dispatch-live", {}, H(planner))[0]
out["national id in body"] = api.handle("POST", BASE + "/digital-government/systems", {"name": "x", "owner": "y", "national_id": "1"}, H(planner))[0]
out["missing fields"] = api.handle("POST", BASE + "/public-resources/budgets", {"fiscal_year": "2027/28"}, H(planner))[1]["error"]["message"]
_, ap, _ = api.handle("POST", BASE + "/approvals", {"subject_kind": "public-resources/allocations", "subject_id": al["id"], "summary": "approve PHC scenario",
                                                     "authority": "CEC Finance (illustrative)"}, H(planner))
out["approve without MFA"] = api.handle("POST", BASE + f"/approvals/{ap['id']}/decide", {"decision": "approved", "reason": "within ceiling"}, H(cec))[0]
out["approve with MFA"] = api.handle("POST", BASE + f"/approvals/{ap['id']}/decide", {"decision": "approved", "reason": "within ceiling"},
                                     H(cec, **{"X-MFA-Code": totp(secret)}))[1]["executed_by_quflow"]
out["edit after approval"] = api.handle("PATCH", BASE + f"/public-resources/allocations/{al['id']}", {"name": "changed"}, H(planner))[0]
out["planner reads audit"] = api.handle("GET", BASE + "/audit", headers=H(planner))[0]
out["auditor reads audit"] = api.handle("GET", BASE + "/audit", headers=H(auditor))[1]["chain_valid"]
for k, v in out.items():
    print(f"  {k:<24} {v}")
```

*Verified output (executed at build, 5.84s):*

```text
40 collections
  no key                   401
  bad version              400
  create                   (201, 'RECOMMENDATION')
  same key, same body      True
  same key, new body       409
  other institution        403
  other tenant             404
  commit expenditure       GUARDRAIL
  auto-dispatch body       403
  live dispatch endpoint   501
  national id in body      403
  missing fields           missing fields ['total', 'currency']
  approve without MFA      403
  approve with MFA         False
  edit after approval      409
  planner reads audit      403
  auditor reads audit      True
```

Approval records the decision; QUFlow does not execute it (`executed_by_quflow` is False). After approval the record
is locked (409). The audit log is readable by auditors only. The `*:read` wildcard deliberately does not cover it. An early version
let planners through; a smoke test of the API caught it, and failure case PL-03 now guards against it.

### 23.2 Asynchronous jobs and the §12.2 client

```python
from quflow_government import QuFlowGovernment
st, job, _ = api.handle("POST", BASE + "/jobs", {"kind": "infrastructure.portfolio"}, H(planner))
api.jobs.drain()
st, res, _ = api.handle("GET", BASE + f"/jobs/{job['id']}/results", headers=H(planner))
print(st, res["result"]["status"], sorted(res["result"]["selected"]), res["provenance"]["data"])
client = QuFlowGovernment()
demand = client.public_resources.forecast_demand(service_id="public_health_service", region_id="mjini_county", horizon_days=90)
allocation = client.public_resources.optimise_allocation(demand=demand, budget_id="budget_2027", objectives=["service_coverage", "operational_efficiency", "equity"])
transport_demand = client.transport.forecast_demand(network_id="network_001", horizon_days=30)
schedule = client.transport.optimise_schedule(network_id="network_001", demand=transport_demand)
emergency_plan = client.emergency.optimise_logistics(incident_id="incident_001", resource_registry="regional_resources")
portfolio = client.infrastructure.evaluate_portfolio(portfolio_id="infrastructure_2027")
assessment = client.digital_government.assess_maturity(institution_id="agency_001")
for name, r in (("demand", demand), ("allocation", allocation), ("transport", transport_demand), ("schedule", schedule), ("emergency", emergency_plan),
                ("portfolio", portfolio), ("assessment", assessment)):
    print(f"  {name:<11} {r}")
try:
    client.emergency.optimise_logistics(autonomous_dispatch=True)
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.97s):*

```text
200 OPTIMAL ['kanga_bridge', 'lake_water_a', 'market_hall', 'rn_clinic', 'school_block'] SYNTHETIC demo county unless supplied
  demand      Result(status='COMPUTED', evidence='PREDICTION', decision_status=None)
  allocation  Result(status='PARTIAL', evidence='OPTIMISED', decision_status='RECOMMENDATION')
  transport   Result(status='COMPUTED', evidence='PREDICTION', decision_status=None)
  schedule    Result(status='OPTIMAL', evidence='OPTIMISED', decision_status='RECOMMENDATION')
  emergency   Result(status='PARTIAL', evidence='OPTIMISED', decision_status='RECOMMENDATION_FOR_COMMANDER')
  portfolio   Result(status='OPTIMAL', evidence='OPTIMISED', decision_status='RECOMMENDATION')
  assessment  Result(status='COMPUTED', evidence='ASSESSMENT', decision_status=None)
refused: options ['autonomous_dispatch'] would switch off hard rules or guardrails; they are not client settings
```

### 23.3 CLI, Studio and integrations (§12.4, §13, §15–16)

```python
import io, tempfile
from quflow_government.cli import COMMANDS, main, verify_audit
from quflow_government.studio import SECTIONS, navigation, view
from quflow_government.integrations import Registry, import_service_csv, STANDARDS
from quflow_government.exceptions import IntegrationNotAvailable
ws = tempfile.mkdtemp()
print(len(COMMANDS), "CLI commands")
codes = {c: main(["--workspace", ws, "--role", r, *c.split(), *x], io.StringIO(), io.StringIO()) for c, r, x in (
    ("resources allocate", "planner", []), ("infrastructure appraise", "infrastructure_planner", ["--rate", "0.06"]),
    ("emergency logistics", "viewer", []), ("government init", "admin", ["--institution", "mjini", "--currency", "KSH"]),
    ("infrastructure project", "admin", ["--id", "unknown"]))}
print("exit codes:", codes, "| audit chain:", verify_audit(ws))
print(len(SECTIONS), "Studio sections | viewer sees:", navigation("viewer"))
v = view("emergency_operations", "incident_commander")
print(v["banner"], "|", [(r["id"], r["verification"], r["stale"]) for r in v["incidents"]])
print(import_service_csv("area_id,period,visits\nkanga,2027-01,2300\nkanga,2027-01,2310\nlakeside,2027-01,-4\n"))
print([(c["name"], c["status"]) for c in Registry().catalogue()][:5])
try:
    Registry().get("ifmis")
except IntegrationNotAvailable as e:
    print("refused:", e)
print({k: STANDARDS[k] for k in ("GTFS Schedule", "NIST SP 800-207", "Kenya Data Protection Act, 2019")})
```

*Verified output (executed at build, 19.60s):*

```text
24 CLI commands
exit codes: {'resources allocate': 0, 'infrastructure appraise': 0, 'emergency logistics': 5, 'government init': 2, 'infrastructure project': 4} | audit chain: {'valid': True, 'first_bad_line': None}
9 Studio sections | viewer sees: ['executive_overview', 'public_resource_intelligence', 'transport_planning', 'infrastructure_investment']
Verification and data freshness are shown on every row; UNVERIFIED rows are reports, not facts | [('INC-0001', 'VERIFIED', False), ('INC-0002', 'VERIFIED', False), ('INC-0003', 'UNVERIFIED REPORT', False)]
{'imported': 1, 'rows': [{'area_id': 'kanga', 'period': '2027-01', 'visits': 2300.0}], 'errors': ["line 3: duplicate record for ('kanga', '2027-01')", "line 4: visits '-4' is not a non-negative number"]}
[('csv_service_counts', 'SUPPORTED'), ('geojson', 'SUPPORTED'), ('gtfs_schedule', 'SUPPORTED'), ('ifmis', 'CATALOGUED'), ('national_identity', 'CATALOGUED')]
refused: ifmis: no implemented and tested connector (catalogued; needs an agreement and an authorised, tested adapter)
{'GTFS Schedule': 'USED', 'NIST SP 800-207': 'REFERENCE (policy decision point)', 'Kenya Data Protection Act, 2019': 'CONFIGURED (assessments); legal review required per deployment'}
```

## Chapter 24 — The failure catalogue, reference projects and product decisions (§18–24)

### 24.1 Failure behaviour as executable specification (§20)

Each of the 65 §20 cases states its input, the required behaviour, the recovery path and its audit event, and runs
against the real SDK:

```python
from quflow_government.failure_tests import CASES, run_all
r = run_all()
print(r["passed"], "/", r["total"], {k: f"{a}/{b}" for k, (a, b) in r["by_area"].items()}, "| ledger valid:", r["ledger_valid"])
for c in CASES[:3] + CASES[30:32] + CASES[-2:]:
    print(f"  {c.id} {c.name}: {c.expected} | recovery: {c.recovery}")
```

*Verified output (executed at build, 9.71s):*

```text
65 / 65 {'public_resources': '10/10', 'transport': '10/10', 'emergency': '11/11', 'infrastructure': '10/10', 'digital_government': '12/12', 'platform': '12/12'} | ledger valid: True
  PR-01 budget constraint violation: plan over a source amount is rejected with the source named | recovery: reduce the line or obtain an authorised supplementary budget
  PR-02 invalid funding source: a restricted grant cannot fund another programme | recovery: fund from a permitted source
  PR-03 duplicate resource records: duplicate service cells are refused | recovery: merge or correct the records
  EM-11 conflicting command authority: a second commander is refused without a recorded handover | recovery: hand over formally
  IN-01 duplicate project: possible duplicate flagged | recovery: merge proposals
  PL-11 disaster recovery: dependency-ordered recovery; untested services flagged | recovery: schedule a recovery test
  PL-12 audit integrity: every API call is in a verifiable hash chain | recovery: none
```

Every defect found while building ZQL-44 is now fixed and guarded by a regression test. Each was found by a
different kind of check:

- **the failure catalogue:** an out-of-service ambulance could be *locked* into an emergency plan;
- **API smoke tests:** the `*:read` wildcard exposed the audit log;
- **comparison with brute force:** the portfolio MILP overwrote dependency coefficients and claimed a false optimum;
- **writing the course against real outputs:**
  - fingerprints treated 1 and 1.0 as different inputs;
  - GTFS headways mixed directions;
  - the maturity roadmap put architecture before the inventory;
  - capacity limits that bound in substance were not labelled as binding.

### 24.2 The eight reference projects (§19)

```python
from quflow_government.reference_projects import ALL
for name, fn in ALL.items():
    res = fn()
    print(f"  {name:<32} {res['conclusion']}")
```

*Verified output (executed at build, 2.03s):*

```text
  1 public health allocation       equity-first: minimum coverage 60%, 55,071 units; coverage-first: minimum 20%, 56,501 units; the trade-off is shown, not decided
  2 county transport               doubling the rural feeder frequency cuts rural east's hospital journey; rural north has no stop at all
  3 flood logistics                relief routes avoid the flooded Kanga road; legs over unverified roads are flagged for the commander
  4 infrastructure portfolio       the mandatory bridge is always in; the others move with budget and cost assumptions
  5 digital maturity               the shared server room is a single point of failure for both critical services
  6 service accessibility          the Kanga–Rural East upgrade cuts rural east's hospital time from 73 to 55 min, still beyond the 45-minute standard; the road alone does not close the gap (a clinic or transport service is also needed)
  7 emergency readiness            mutual aid covers the boat gap within 8 h; one ambulance gap has no agreement behind it
  8 integrated county operations   one data foundation links service demand, budgets, transport, infrastructure, emergencies and systems
```

Each conclusion is computed from the project's own numbers. When a first draft claimed that a road upgrade brought
Rural East within the access standard, the computed figure (55 minutes against a 45-minute standard) contradicted
it, and the text was changed to say what the data shows.

### 24.3 Product decisions: roadmap, packaging, deliverables and acceptance (§18, §22–24)

```python
from quflow_government.architecture import ROADMAP, BUILD_STATUS, PACKAGING, PRICING_NOTE, DELIVERABLES, acceptance_check, competitor_matrix, MATRIX_COLUMNS
for phase, (name, items, deliverable) in ROADMAP.items():
    print(f"  phase {phase}: {name:<45} -> {BUILD_STATUS[phase]}")
print(list(PACKAGING), "|", PRICING_NOTE)
cls = {}
for k, (where, c) in DELIVERABLES.items():
    cls[c] = cls.get(c, 0) + 1
print(len(DELIVERABLES), "deliverables by class:", cls)
ev = {c: "evidence ref (synthetic)" for c in ("documented legal and operational purpose", "defined data owner", "enforced access controls",
                                              "explainable recommendations", "enforced hard constraints", "transparent uncertainty",
                                              "human approval where necessary", "reproducible scenarios", "complete audit records",
                                              "API and SDK documentation", "user documentation")}
print(acceptance_check("public_resources", ev))
m = competitor_matrix()
print(len(m), "competitor rows x", len(MATRIX_COLUMNS), "columns | first:", m[0]["company_product"], "->", m[0]["resource_optimisation"])
```

*Verified output (executed at build, 0.00s):*

```text
  phase 0: Public-sector market validation               -> RESEARCH (fieldwork, not software)
  phase 1: Shared data and governance foundation         -> BUILD (implemented)
  phase 2: Public-resource planning MVP                  -> BUILD (implemented)
  phase 3: Transport planning MVP                        -> BUILD (implemented)
  phase 4: Emergency logistics MVP                       -> BUILD (implemented)
  phase 5: Infrastructure investment MVP                 -> BUILD (implemented)
  phase 6: Secure digital government MVP                 -> BUILD (implemented; external IdP/SIEM INTEGRATE)
  phase 7: Cross-agency coordination                     -> BUILD (coordination.py)
  phase 8: Advanced simulation, AI and quantum research  -> RESEARCH (harnesses implemented; no production claims)
['QUFlow Public Resource Intelligence', 'QUFlow Transport Intelligence', 'QUFlow Emergency Intelligence', 'QUFlow Infrastructure Intelligence', 'QUFlow Digital Government Intelligence', 'QUFlow Government Enterprise', 'QUFlow Government Developer and Research'] | no prices are set here; government procurement, budget cycles and vendor qualification shape any offer (§22)
26 deliverables by class: {'BUILD': 22, 'RESEARCH': 2, 'EXTEND': 1, 'INTEGRATE': 1}
{'module': 'public_resources', 'met': 11, 'total': 19, 'missing': ['validated institutional use case', 'approved integration pathways', 'validated input data', 'tested integration failure handling', 'security testing', 'backup and recovery', 'operational monitoring', 'clear service ownership'], 'production_ready': False, 'statement': 'NOT production-ready: criteria unmet (§23–24)'}
18 competitor rows x 19 columns | first: Microsoft (government cloud and public-sector solutions) -> to verify
```

The acceptance check is the course's final lesson. The public-resources module is built, tested and documented, but
it is **not production-ready**. Eight criteria remain unmet, including a validated institutional use case, approved
integration pathways, security testing, backup and recovery, monitoring and clear service ownership. Those come from
a real deployment with a real institution (§24: "start with one well-defined public-service workflow and
demonstrate measurable value").

The competitor matrix is the same kind of discipline applied to market claims: every capability starts as "to
verify".

**Labs:** use case 20 rebuilds every guardrail, the API status-code contract, idempotency, approvals with MFA and
separation of duties, the CLI exit codes, the audit chain, the failure catalogue and the reference projects.
