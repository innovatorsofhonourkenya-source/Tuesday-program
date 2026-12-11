# ZQL-43 — Hospitality & Tourism Intelligence and Optimization
## Workforce, Rooms and Venues, Itineraries, Revenue and Tourism Supply Chains on One Shared Decision Foundation

> **Module:** ZQL-43 | **Level:** Advanced (prerequisites: ZQL-04 optimisation, ZQL-06 linear programming and graphs; ZQL-41 and ZQL-42 are helpful)
> **Built:** 2026-11-28 | **Executed examples in this document:** 73. Every output below is real and was produced when the course was built.
> **SDK:** `quflow_hospitality` 0.2.0 (`quflow-hospitality/`: NumPy, SciPy/HiGHS, NetworkX)
> **Companion workbook:** [`Docs/labs/ZQL-43.md`](../labs/ZQL-43.md), with 1,000 executed labs
> **Specification:** [`quflow-hospitality/docs/SPECIFICATION.md`](../../quflow-hospitality/docs/SPECIFICATION.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The operational problem in plain terms.**
2. **The theory:** every formula and model you need, with assumptions and limits.
3. **Worked examples**, executed against the SDK with their real output.
4. **Failure modes and guardrails.**
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root, with `sys.path[:0] = ["quflow-hospitality"]`. All data is **synthetic** or
illustrative:
- the demo hotel, its staff and its bookings are invented;
- the Kenyan safari data uses approximate public coordinates but invented durations, fees and availability;
- no number here is a fact about a real business, destination or traveller.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, architecture, principles | §1, §17, §25 | — |
| 1 | 1 Metadata, money, units, time, provenance · 2 The shared ontology · 3 The shared optimisation contract | §3, §9 | 1–3 |
| 2 | 4 Workforce demand · 5 Rostering under labour rules · 6 Dynamic adjustment, breaks and analytics | §4 | 4–6 |
| 3 | 7 Inventory layers and room allocation · 8 Multi-property, venues and overbooking | §5 | 7–8 |
| 4 | 9 The routing engine · 10 Itinerary construction and validation · 11 Multi-modal journeys, groups and disruption | §6 | 9–11 |
| 5 | 12 Revenue metrics and forecasting · 13 Pricing and inventory control · 14 Profitability, groups and decision modes | §7 | 12–14 |
| 6 | 15 Requirements and inventory policy · 16 Suppliers and logistics · 17 Destination, sustainability and resilience | §8 | 15–17 |
| 7 | 18 Cross-module coordination, scenarios, governed ML and quantum research | §9.4, §10, §11, §18 | 18 |
| 8 | 19 Governance and the failure catalogue · 20 The platform and the reference projects | §12–16, §20–24 | 19, 20 |

---

## 0.1 Five decisions that are usually made apart

A hotel group, a safari lodge or a tour operator makes five kinds of decision every day:
1. who works where and when;
2. which room or venue each booking gets;
3. how a trip is sequenced;
4. which price and which business to accept;
5. what to buy, from whom, and how to move it.

Each decision usually lives in its own system: the PMS, the rostering tool, the revenue system, the tour-operations
platform, procurement. A forty-room group booking changes all five at once:
- arrivals and front-desk queues;
- housekeeping workload and room readiness;
- restaurant covers, linen and food orders;
- airport transfers;
- the displacement of transient guests.

QUFlow Hospitality is the **coordination and optimisation layer** across those systems. It does not replace them.

## 0.2 What QUFlow owns and what it integrates

```python
import sys
sys.path[:0] = ["quflow-hospitality"]
import quflow_hospitality as qh
from quflow_hospitality.architecture import owner_of, OWNS, INTEGRATES
print("SDK", qh.__version__, "| owns", len(OWNS), "capabilities | integrates", len(INTEGRATES), "system categories")
for cap in ["workforce scheduling optimisation", "itinerary optimisation", "hotel PMS", "payment processing", "channel managers",
            "building energy", "drone surveys"]:
    print(f"  {cap:<36} -> {owner_of(cap)}")
```

*Verified output (executed at build, 0.01s):*

```text
SDK 0.2.0 | owns 14 capabilities | integrates 14 system categories
  workforce scheduling optimisation    -> quflow-hospitality (BUILD)
  itinerary optimisation               -> quflow-hospitality (BUILD)
  hotel PMS                            -> external system (INTEGRATE)
  payment processing                   -> external system (INTEGRATE)
  channel managers                     -> external system (INTEGRATE)
  building energy                      -> QUFlow Real Estate & Property SDK
  drone surveys                        -> unclassified — decide BUILD / INTEGRATE / EXTEND / RESEARCH / POSTPONE before building
```

The last line matters as much as the others. A capability nobody has classified is not built until someone decides
whether to BUILD, INTEGRATE, EXTEND, RESEARCH or POSTPONE it (§23).

## 0.3 Architecture: one modular monolith, one shared foundation

```python
from quflow_hospitality.architecture import LAYERS, check
rows = check()
for layer, mods in LAYERS:
    print(f"  {layer:<70} {'OK' if all(r['present'] for r in rows if r['layer'] == layer) else 'MISSING'}")
```

*Verified output (executed at build, 2.93s):*

```text
  Shared foundation (metadata, money, units, time, provenance)           OK
  Shared domain ontology                                                 OK
  Shared optimisation (MILP, IIS, lexicographic, routing, algorithms)    OK
  Module A — workforce intelligence & scheduling                         OK
  Module B — room, venue & capacity allocation                           OK
  Module C — travel itinerary planning                                   OK
  Module D — revenue intelligence                                        OK
  Module E — tourism supply chain & destination                          OK
  Cross-module coordination & scenarios                                  OK
  AI/ML layer with governance                                            OK
  Quantum research harness                                               OK
  Simulation                                                             OK
  Security, privacy & governance                                         OK
  Platform: REST API, jobs, events, webhooks, audit                      OK
  Developer surface: client, CLI, Studio, integrations                   OK
```

## 0.4 The principles as executable rules

1. **Classical first.** The default methods are exact MILP and LP (HiGHS), dynamic programming, queueing theory and
   statistics.
2. **Hybrid-ready.** One optimisation contract, many engines.
3. **Quantum optional.** QUBO studies are always compared with an exact classical optimum, and no advantage is claimed.
4. **Operationally realistic.** Availability, qualifications, rest, readiness, opening hours, lead times and shelf life
   are all modelled.
5. **Human-controlled.** Rosters, rate changes, overbooking limits and disruption repairs are *proposals* until an
   authorised person approves them.
6. **Explainable.** Infeasibility comes with an irreducible infeasible subset and actionable alternatives.
7. **Interoperable.** Integrations are claimed only when implemented and tested.
8. **Modular.** Every module works on its own.
9. **Market-aware.** Currencies, time zones and labour rules are configuration, never assumptions.
10. **Reproducible.** Fingerprints, provenance records and hash-chained audit logs.

The honest-status rule (principle 6) is built into the result object itself:

```python
from quflow_hospitality.optimisation import Model, honest_status
print("heuristic with no bound:", honest_status(True, 120.0, None).value)
print("objective equals a valid lower bound:", honest_status(True, 120.0, 120.0).value)
print("feasible but 3 bookings unserved:", honest_status(True, 120.0, None, unserved=3).value)
m = Model("tiny", "min"); x = m.var("x", 0, 10); m.add("need", {x: 1}, ">=", 4, "capacity"); m.objective({x: 2})
r = m.solve()
print(r.summary())
```

*Verified output (executed at build, 0.01s):*

```text
heuristic with no bound: FEASIBLE
objective equals a valid lower bound: OPTIMAL
feasible but 3 bookings unserved: PARTIAL
{'problem': 'MILP', 'status': 'OPTIMAL', 'objective': 8.0, 'lower_bound': 8.0, 'gap': 0.0, 'solver': 'HiGHS', 'runtime_s': 0.0081, 'warnings': 0, 'violations': 0, 'optimality_proven': True}
```

---

# Part 1 — The shared foundation (§3, §9)

## Chapter 1 — Metadata, money, units, time and provenance

### 1.1 The metadata every record carries

§3.8 asks every important record to carry:
- identity: id, tenant and organisation;
- origin: source system and external id;
- timing: created, updated and effective times;
- context: time zone, currency, unit and coordinates;
- stewardship: owner, data quality, version, licence and confidence;
- history: transformation history and approval status.

`Meta.validate()` returns a list of problems instead of failing silently.

```python
from quflow_hospitality.core import Meta
good = Meta("tenant_ke", source_system="OPERA", external_id="RES-88123", timezone="Africa/Nairobi", currency="KES",
            effective_at="2027-01-01T14:00:00+03:00", coordinates=(-1.29, 36.82), confidence=0.9)
bad = Meta("", timezone="Nairobi", currency="kes", effective_at="2027-01-01T14:00:00", coordinates=(95, 200), confidence=1.4)
print("good:", good.validate())
for issue in bad.validate():
    print("  bad:", issue)
good.transform("deduplicated against PMS export", by="etl")
print("version", good.version, "history", good.history)
```

*Verified output (executed at build, 0.00s):*

```text
good: []
  bad: tenant_id is required
  bad: 'Nairobi' is not an IANA time-zone identifier (expected e.g. 'Africa/Nairobi')
  bad: 'kes' is not an ISO 4217 currency code
  bad: effective_at '2027-01-01T14:00:00' has no UTC offset (ISO 8601 with offset required)
  bad: coordinates (95, 200) out of range
  bad: confidence must be in [0, 1]
version 2 history [{'step': 'deduplicated against PMS export', 'version': 1, 'by': 'etl'}]
```

### 1.2 Money that refuses to mix currencies

Amounts are `Decimal`, so 0.1 + 0.2 really is 0.3. Every amount carries an ISO 4217 code from a **registry**, and the
registry matters. "KSH" is a common informal abbreviation, but Kenya's code is KES. A well-formed wrong code is
refused, because a portfolio stored in "KSH" would fail later, far from the cause.

Rounding uses each currency's minor unit (KES 2, UGX 0, RWF 0) with banker's rounding, so ties go to the even neighbour
and totals carry no rounding bias. Conversion needs an explicit rate table and records its as-of date. There are no
implicit or live rates.

```python
from quflow_hospitality.core import Money, convert, register_currency
from quflow_hospitality.exceptions import CurrencyMismatchError, ValidationError
print(Money("12.345", "KES").rounded(), "|", Money("12.355", "KES").rounded(), "|", Money("1500.5", "UGX").rounded())
for attempt in (lambda: Money(1, "KSH"), lambda: Money(100, "KES") + Money(1, "USD")):
    try:
        attempt()
    except (ValidationError, CurrencyMismatchError) as e:
        print("refused:", e)
print(convert(Money(250, "USD"), "KES", {("USD", "KES"): 129.4}, as_of="2027-01-01"))
print(convert(Money(32350, "KES"), "USD", {("USD", "KES"): 129.4}))
```

*Verified output (executed at build, 0.00s):*

```text
KES 12.34 | KES 12.36 | UGX 1,500
refused: 'KSH' is not a supported ISO 4217 code (did you mean KES for Kenya?); use register_currency() to add a genuine code
refused: cannot combine KES and USD without conversion
KES 32,350.00
USD 250.00
```

12.345 rounds down to 12.34 because 4 is even. 12.355 rounds up to 12.36 because 6 is even. That is banker's rounding.
The second conversion inverts the USD→KES rate rather than inventing a KES→USD one.

### 1.3 Units and time zones

Operational quantities (kg, litres, dozens, kilometres, hours, kWh) are dimension-checked.

Time needs more care. Every timestamp must carry a UTC offset. The **business date** of an event is local to the
property. One instant can fall on different business dates at two properties of the same group: 21:30 UTC is already
2 January in Nairobi (00:30) but still 1 January in Kigali (23:30). A group report that buckets by UTC date
mis-assigns late arrivals at both. Hotel nights are the dates [arrival, departure).

```python
from quflow_hospitality.core import convert_units, Quantity, parse_iso, local_date, nights_between, date_range
print(convert_units(3, "dozen", "unit"), "eggs |", Quantity(2, "kg") + Quantity(750, "g"), "|", round(convert_units(90, "min", "h"), 3), "h")
print("21:30 UTC on 1 Jan is business date", local_date("2027-01-01T21:30:00+00:00", "Africa/Nairobi"), "in Nairobi (UTC+3) but",
      local_date("2027-01-01T21:30:00+00:00", "Africa/Kigali"), "in Kigali (UTC+2)")
print("nights:", nights_between("2027-01-30", "2027-02-02"), [str(d) for d in date_range("2027-01-30", "2027-02-02")])
for bad in ("2027-01-01T10:00:00", "01/02/2027"):
    try:
        parse_iso(bad)
    except Exception as e:
        print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
36.0 eggs | Quantity(value=2.75, unit='kg') | 1.5 h
21:30 UTC on 1 Jan is business date 2027-01-02 in Nairobi (UTC+3) but 2027-01-01 in Kigali (UTC+2)
nights: 3 ['2027-01-30', '2027-01-31', '2027-02-01']
refused: '2027-01-01T10:00:00' has no UTC offset; naive timestamps are ambiguous across properties
refused: '01/02/2027' is not ISO 8601
```

### 1.4 Fingerprints and the hash-chained audit log

A fingerprint is SHA-256 over canonical JSON (sorted keys, normalised floats), so identical inputs give identical
fingerprints on any machine. The audit log chains each entry to the previous hash. Editing, inserting or deleting any
entry breaks verification.

```python
from quflow_hospitality.core import fingerprint, AuditLog
print(fingerprint({"rate": 14000, "room": "deluxe"}) == fingerprint({"room": "deluxe", "rate": 14000}))
log = AuditLog()
for step in ("roster.proposed", "roster.approved", "roster.published"):
    log.record(step, "gm", {"property": "hotel_001", "week": "2027-W01"})
print("entries", len(log), "valid", log.verify())
log.entries[1].payload["week"] = "2027-W02"
print("after tampering, valid =", log.verify())
```

*Verified output (executed at build, 0.16s):*

```text
True
entries 3 valid True
after tampering, valid = False
```

**Labs:** use case 1 (labs 1–50) rebuilds metadata validation, currency-safe money, units, business dates and the
hash chain.

---

## Chapter 2 — The shared hospitality ontology

### 2.1 One model instead of five databases

`HospitalityGraph` defines 170 entity kinds in seven domains (§3.1–3.7). A relation schema lists the legal edges:
- Room *on* Floor;
- Reservation *at* Property;
- Assignment *of* Employee *to* Shift;
- ItineraryStop *at* Attraction;
- PurchaseOrder *to* Supplier, and so on.

The SAME property, rooms and dates are then visible to the roster, the room allocator, the revenue forecast and the
procurement plan.

```python
from quflow_hospitality.ontology import HospitalityGraph, DOMAINS, check_features
from quflow_hospitality.exceptions import GovernanceError
print({d: len(k) for d, k in DOMAINS.items()}, "total", sum(len(k) for k in DOMAINS.values()))
M = lambda **k: Meta("tenant_ke", timezone="Africa/Nairobi", **k)
g = HospitalityGraph()
g.add("HotelGroup", "grp", M()); g.add("Brand", "safari_brand", M()); g.add("Lodge", "mara_lodge", M())
g.add("Property", "prop_mara", M(source_system="OPERA", external_id="PROP-17"))
g.relate("safari_brand", "part_of", "grp"); g.relate("mara_lodge", "part_of", "safari_brand"); g.relate("prop_mara", "operated_by", "mara_lodge")
print("ancestors of mara_lodge:", g.ancestors("mara_lodge"), "| external id resolves to:", g.resolve("OPERA", "PROP-17").id)
try:
    g.relate("grp", "part_of", "mara_lodge")
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'organisation': 23, 'accommodation': 30, 'guest': 16, 'workforce': 22, 'travel': 29, 'commercial': 27, 'supply_chain': 23} total 170
ancestors of mara_lodge: ['safari_brand', 'grp'] | external id resolves to: prop_mara
refused: grp part_of mara_lodge would create a cycle in the organisation hierarchy
```

### 2.2 Privacy by design in the model itself

§3.3 says sensitive guest characteristics may be collected only for a declared purpose and must never become pricing
or allocation features. The ontology enforces both:
- a halal dietary requirement may be stored to deliver the meal;
- religion can never be a feature of a pricing model.

```python
for kind, purpose, attrs in (("Guest", None, {"religion": "x"}), ("Guest", "dietary_service", {"religion": "halal meals"}),
                             ("Employee", "dietary_service", {"health": "y"})):
    try:
        g.add(kind, f"{kind}_{purpose}", M(), purpose=purpose, **attrs); print(f"stored {kind} with purpose {purpose}")
    except GovernanceError as e:
        print(f"refused {kind}/{purpose}: {e}")
try:
    check_features(["lead_time", "channel", "nationality"], "dynamic pricing")
except GovernanceError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused Guest/None: sensitive characteristics ['religion'] need a declared service purpose (['accessibility_service', 'dietary_service', 'legal_obligation', 'medical_emergency']); got None
stored Guest with purpose dietary_service
refused Employee/dietary_service: Employee records may not hold sensitive characteristics ['health']
refused: sensitive characteristics ['nationality'] may not be used as features for dynamic pricing
```

### 2.3 Integrity checks

```python
g.add("Room", "r101", M(), capacity=2); g.add("Room", "r102", M(), capacity=0)
g.add("Reservation", "res1", M(), arrival="2027-01-05", departure="2027-01-03")
g.add("Property", "prop_utc", Meta("tenant_ke"))
for issue in g.validate():
    print(" ", issue)
print("snapshot", g.snapshot()[:16])
```

*Verified output (executed at build, 0.00s):*

```text
  Room r101 has no room type
  Room r102 has no room type
  Room r102 has non-positive capacity
  Reservation res1: departure 2027-01-03 not after arrival 2027-01-05
  Reservation res1 is not linked to a property
  Property prop_utc uses the UTC default time zone — set its IANA zone (e.g. Africa/Nairobi)
snapshot 95d2a16f1659a315
```

**Labs:** use case 2 (labs 51–100) builds hierarchies, external-id registries, privacy rules and integrity checks.

---

## Chapter 3 — The shared optimisation contract

### 3.1 One contract for every solver

§9.3 lists what every optimisation result must expose:
- the problem: type, id, decision variables, objectives, hard and soft constraints, units and assumptions;
- the solver: its configuration and the time limit;
- the outcome: status, objective, bound and gap, runtime, warnings and violations;
- provenance.

The `Model` class builds named variables and **typed** constraints. The type decides what the SDK may relax:

| Kind | Meaning | Relaxed by the SDK? |
|---|---|---|
| legal, safety, physical, contract, capacity | hard | never |
| policy, service, budget … | business rule | a human may decide to relax it |
| soft | goal with a priced slack | missed amount is reported |

### 3.2 Soft goals: say how much was missed

A soft goal "a ≥ 6" becomes a ≥ 6 − s with s ≥ 0 and a penalty p·s in the objective. The solution reports s, the
shortfall, so a missed goal is visible rather than silently dropped.

```python
from quflow_hospitality.optimisation import Model, Status, explain_infeasible, solve_lexicographic
for penalty in (500, 2000):
    m = Model("staffing", "min")
    fd = m.var("front_desk", 0, 4, integer=True)
    m.add_soft("cover_peak", {fd: 1}, ">=", 6, penalty=penalty, description="target 6 agents at the 15:00 peak")
    m.objective({fd: 900})
    r = m.solve()
    print(f"penalty {penalty}/agent short: {r.status.value}, hire {r.solution['front_desk']:.0f} | soft goals missed:", r.explanation["soft_goals_missed"])
```

*Verified output (executed at build, 0.10s):*

```text
penalty 500/agent short: OPTIMAL, hire 0 | soft goals missed: {'cover_peak': 6.0}
penalty 2000/agent short: OPTIMAL, hire 4 | soft goals missed: {'cover_peak': 2.0}
```

Read the first line carefully. With a penalty of 500 for each missing agent and a cost of 900 for each agent hired, the
*optimal* decision is to hire nobody and miss the whole target. The optimiser is right and the penalty is wrong. A soft
goal's penalty is the **price you are willing to pay per unit of shortfall**, and it must exceed the marginal cost of
meeting the goal, or the goal will never be met.

With 2,000 per agent, all 4 available agents are hired and the remaining shortfall of 2 is reported. That shortfall is
the number to bring to the manager: hire, borrow from another department, or accept the queue.

### 3.3 Infeasibility: the irreducible infeasible subset

When hard rules cannot all hold, a feasible answer would be a lie. The **deletion filter** finds a minimal set of
conflicting constraints:
1. start with all rows;
2. drop row i;
3. if the remainder is still infeasible, keep it dropped; otherwise put it back.

The surviving rows are an IIS: they conflict, and removing any one restores feasibility. They are split into hard rows
and relaxable rules.

```python
m = Model("conflict", "min")
a, b = m.var("am_staff", 0, 10, integer=True), m.var("pm_staff", 0, 10, integer=True)
m.add("am_min", {a: 1}, ">=", 3, "capacity", "safe minimum in the morning")
m.add("pm_min", {b: 1}, ">=", 3, "capacity", "safe minimum in the evening")
m.add("headcount", {a: 1, b: 1}, "<=", 5, "policy", "only 5 staff on the payroll")
m.add("lunch", {a: 1}, "<=", 9, "policy", "irrelevant rule")
m.objective({a: 1, b: 1})
r = m.solve()
why = explain_infeasible(m)
print(r.status.value, "| IIS:", [c["constraint"] for c in why["iis"]], "| hard:", why["hard"], "| relaxable:", why["relaxable"])
```

*Verified output (executed at build, 0.02s):*

```text
INFEASIBLE | IIS: ['am_min', 'pm_min', 'headcount'] | hard: ['am_min', 'pm_min'] | relaxable: ['headcount']
```

The irrelevant `lunch` rule is not in the IIS. The manager learns exactly which decision to revisit: hire, or accept
fewer staff by changing the *policy*. The safety minimums are not up for negotiation.

### 3.4 Lexicographic objectives instead of arbitrary weights

§4.4 forbids hiding trade-offs inside one weighted score. Lexicographic optimisation solves objectives in priority
order:
1. minimise f₁ and record f₁*;
2. add f₁ ≤ f₁*(1 + ε);
3. minimise f₂; and so on.

Every stage is reported, so the cost of each lower priority is visible.

```python
m = Model("lex", "min")
x = {k: m.var(k, 0, 10) for k in ("staff_a", "staff_b", "agency")}
m.add("cover", {x["staff_a"]: 1, x["staff_b"]: 1, x["agency"]: 1}, ">=", 12, "capacity")
m.add("a_cap", {x["staff_a"]: 1}, "<=", 6, "contract")
out = solve_lexicographic(m, [("agency_hours", {x["agency"]: 1}, "min"), ("cost", {x["staff_a"]: 30, x["staff_b"]: 28, x["agency"]: 45}, "min")])
for s in out["stages"]:
    print(" ", s)
print({k: round(out["result"].solution[k], 3) for k in x})
```

*Verified output (executed at build, 0.01s):*

```text
  {'objective': 'agency_hours', 'sense': 'min', 'status': 'OPTIMAL', 'value': 0.0}
  {'objective': 'cost', 'sense': 'min', 'status': 'OPTIMAL', 'value': 340.0}
{'staff_a': 2.0, 'staff_b': 10.0, 'agency': 0.0}
```

Agency use is minimised first (to 0, since the in-house staff can cover 16 ≥ 12 hours). Cost is minimised only within
that, so staff B (the cheaper one) is used up to its 10-hour bound and staff A covers the rest.

**Labs:** use case 3 (labs 101–150) builds typed models, soft goals, the deletion filter and lexicographic solving.

---

# Part 2 — Workforce intelligence and staff scheduling (§4)

## Chapter 4 — From operational activity to staffing demand

### 4.1 Every department has its own demand model

§4.2 is explicit: do not assume every department needs the same interval or the same model.

| Department | Natural model | Interval |
|---|---|---|
| Front office | a queue: arrivals and service times | 15–60 min |
| Housekeeping | a task list: rooms × minutes per room type | day |
| Food & beverage | covers per server or cook, by service period | hour or meal |
| Maintenance, events, transport | task lists with standard times, plus minimum coverage | day or event |

### 4.2 The front desk is a queue: Erlang C

Guests arrive at rate λ (per hour), each takes on average h hours to serve, and N agents are on duty. The **offered
load** is A = λh (Erlangs). With A ≥ N the queue grows forever. With N > A, Erlang C gives the probability that an
arriving guest has to wait:

  P_w(N, A) = [Aᴺ/N! · N/(N−A)] / [Σ_{k=0}^{N−1} Aᵏ/k! + Aᴺ/N! · N/(N−A)]

The **service level**, the share served within a target wait t, is:

  SL(t) = 1 − P_w · e^{−(N−A)·t/h}

Staffing for a target is the smallest N with SL ≥ target. These formulas assume Poisson arrivals and exponential
service. Chapter 18 checks them against a discrete-event simulation.

```python
from quflow_hospitality.workforce import erlang_c, service_level, required_agents, front_office_profile
print("Erlang C P_wait(N=10, A=8) =", round(erlang_c(10, 8), 5), "(standard tables: 0.4092)")
lam, h, t = 60, 4 / 60, 3 / 60           # 60 guests/h, 4-minute check-in, 3-minute target
for n in range(4, 8):
    print(f"  N={n}: P(wait)={erlang_c(n, lam * h):.3f}  SL(3 min)={service_level(n, lam, h, t):.3f}")
print(required_agents(lam, h, t, 0.8))
```

*Verified output (executed at build, 0.00s):*

```text
Erlang C P_wait(N=10, A=8) = 0.40918 (standard tables: 0.4092)
  N=4: P(wait)=1.000  SL(3 min)=0.000
  N=5: P(wait)=0.554  SL(3 min)=0.738
  N=6: P(wait)=0.285  SL(3 min)=0.936
  N=7: P(wait)=0.135  SL(3 min)=0.986
{'agents': 6, 'offered_load': 4.0, 'service_level': 0.9364612669655195, 'occupancy': 0.6666666666666666, 'p_wait': 0.2847608453837598}
```

With A = 4 Erlangs, 4 agents is unstable (every guest waits and the queue keeps growing). 5 agents serve only 74% of
guests within 3 minutes. **6 agents** reach the 80% target, at 67% occupancy. A ratio rule such as "one agent per 15
arrivals an hour" would have said 4.

A day of arrivals and departures spread over the hours gives an hourly staffing profile:

```python
curve = [0] * 6 + [0.02, 0.04, 0.05, 0.05, 0.05, 0.06, 0.08, 0.10, 0.16, 0.14, 0.10, 0.07, 0.05, 0.03] + [0] * 4
prof = front_office_profile([120 * c for c in curve], [110 * c for c in curve[::-1]], checkin_min=4, checkout_min=3)
print("agents by hour 06–19:", [r["agents"] for r in prof[6:20]], "| staff-hours:", sum(r["staff_hours"] for r in prof))
```

*Verified output (executed at build, 0.00s):*

```text
agents by hour 06–19: [2, 2, 3, 3, 2, 2, 2, 2, 3, 3, 2, 2, 2, 1] | staff-hours: 41.0
```

### 4.3 Housekeeping credits, F&B covers and task lists

Housekeeping workload is a weighted count:

  minutes = departures·m_out + stayovers·m_stay + inspections·m_insp + deep cleans·m_deep

  paid hours = minutes / 60 / productivity

where productivity is the share of paid time spent actually cleaning, excluding linen runs, travel and breaks.

```python
from quflow_hospitality.workforce import housekeeping_workload, HousekeepingStandards, fnb_staffing, banquet_staffing, task_workload
print(housekeeping_workload(departures=48, stayovers=70, inspections=20))
print("resort standards:", housekeeping_workload(48, 70, std=HousekeepingStandards(checkout_min=55, stayover_min=30, productivity=0.8)))
print([r for r in fnb_staffing([0, 35, 120, 90, 20], covers_per_server=16, covers_per_cook=30)][:4])
print(banquet_staffing(240, "plated"), task_workload({"ac_filter": 12, "ppm_lift": 1}, {"ac_filter": 25, "ppm_lift": 180}, minimum_staff=1))
```

*Verified output (executed at build, 0.00s):*

```text
{'minutes': 3420.0, 'paid_hours': 67.05882352941177, 'attendants': 9, 'linen_sets': 83.0}
resort standards: {'minutes': 4740.0, 'paid_hours': 98.75, 'attendants': 13, 'linen_sets': 83.0}
[{'interval': 0, 'covers': 0, 'servers': 0, 'cooks': 0, 'staff_hours': 0.0}, {'interval': 1, 'covers': 35, 'servers': 3, 'cooks': 2, 'staff_hours': 5.0}, {'interval': 2, 'covers': 120, 'servers': 8, 'cooks': 4, 'staff_hours': 12.0}, {'interval': 3, 'covers': 90, 'servers': 6, 'cooks': 3, 'staff_hours': 9.0}]
{'servers': 24, 'captains': 3, 'setup_hours': 4} {'hours': 8.0, 'staff': 1}
```

The same 118 rooms need 47 % more paid hours (98.8 against 67.1) under resort standards. That is why rates are **property data**, never
constants.

### 4.4 Forecasting workload with honest intervals

`forecast_department` fits workload = β·driver (for example housekeeping hours per occupied room) on history. It
reports:
- a prediction interval from the residual spread;
- a backtest MAE and MAPE on the last quarter of the history;
- warnings for missing values and extreme observations;
- for each planned staffing level, P(understaffed) = P(workload > planned hours) under a normal approximation.

```python
import numpy as np
rng = np.random.default_rng(4)
occ = rng.integers(60, 140, 60).astype(float)
work = 0.55 * occ + rng.normal(0, 4, 60)
work[[5, 17]] = np.nan; work[40] = 400
from quflow_hospitality.workforce import forecast_department
for excl in (False, True):
    fc = forecast_department(occ, work, [130, 90, 70], capacity_hours=[70, 70, 70], exclude_outliers=excl)
    print(f"exclude_outliers={excl}: rate {fc['rate_per_driver_unit']:.4f} h/room, residual sd {fc['residual_sd']:.2f}, warnings {fc['warnings']}")
    for r in fc["forecast"]:
        print("   ", {k: round(v, 3) for k, v in r.items()})
```

*Verified output (executed at build, 0.00s):*

```text
exclude_outliers=False: rate 0.5936 h/room, residual sd 46.77, warnings ['2 missing observations dropped', '1 extreme observations kept in the fit (intervals will be wide)']
    {'period': 0, 'workload': 77.162, 'lower': 0.224, 'upper': 154.1, 'p_understaffed': 0.561, 'p_overstaffed_25pct': 0.325}
    {'period': 1, 'workload': 53.42, 'lower': 0.0, 'upper': 130.358, 'p_understaffed': 0.361, 'p_overstaffed_25pct': 0.522}
    {'period': 2, 'workload': 41.549, 'lower': 0.0, 'upper': 118.487, 'p_understaffed': 0.272, 'p_overstaffed_25pct': 0.621}
exclude_outliers=True: rate 0.5486 h/room, residual sd 3.92, warnings ['2 missing observations dropped', '1 extreme observations excluded from the fit (check them for data errors)']
    {'period': 0, 'workload': 71.321, 'lower': 64.875, 'upper': 77.767, 'p_understaffed': 0.632, 'p_overstaffed_25pct': 0.0}
    {'period': 1, 'workload': 49.376, 'lower': 42.93, 'upper': 55.822, 'p_understaffed': 0.0, 'p_overstaffed_25pct': 0.955}
    {'period': 2, 'workload': 38.404, 'lower': 31.958, 'upper': 44.849, 'p_understaffed': 0.0, 'p_overstaffed_25pct': 1.0}
```

One bad record (400 hours on a normal day: a typing error or a double import) is enough to ruin the model when it is
kept. The residual spread jumps roughly tenfold and the 90% interval runs from almost zero to well over a hundred
hours, so "P(understaffed)" becomes noise. The SDK screens the workload-per-room ratio with a robust rule (median ± 6
MAD) and **excludes** flagged records from the fit by default. It reports the exclusion, because a flagged record may
be a real event that deserves a separate model. With the bad record excluded, the rate is close to the true 0.55
h/room and the intervals are usable.

**Labs:** use case 4 (labs 151–200) rebuilds Erlang C, service levels, housekeeping credits, F&B ratios and workload
forecasts.

---

## Chapter 5 — Rostering under labour rules

### 5.1 The model

Let x_{e,s} = 1 when employee e works shift s. A pair (e, s) is created only if e is **eligible**:
- available that day;
- qualified for the role;
- holding the required skills and an unexpired certificate;
- authorised at the property.

The constraints are:

| Rule | Formulation | Kind |
|---|---|---|
| minimum safe staffing | Σ_e x_{e,s} ≥ min_s | capacity |
| target coverage | Σ_e x_{e,s} + under_s − over_s = target_s | service (soft) |
| supervisor on duty | Σ_{supervisors} x_{e,s} ≥ k_s | safety |
| no overlap, minimum rest | x_{e,a} + x_{e,b} ≤ 1 whenever b starts before a ends + rest | legal |
| maximum hours | Σ_s hours_s·x_{e,s} ≤ H_e | legal |
| contract minimum | Σ_s hours_s·x_{e,s} ≥ G_e | contract |
| maximum consecutive days | Σ over any (D+1)-day window ≤ D | legal |
| overtime | ot_e ≥ Σ hours − threshold | definition |
| fairness | max_unpopular ≥ Σ_{weekend/night} x_{e,s} for every e | definition |

Shift templates longer than the break threshold must carry the policy break, or they are rejected before solving.

### 5.2 A week at the demo hotel

```python
import datetime as dt
from quflow_hospitality import demo
from quflow_hospitality.workforce import optimise_schedule, validate_roster
E, S, pol = demo.staff_and_shifts(7)
print(len(E), "employees,", len(S), "shifts | policy:", {k: v for k, v in vars(pol).items() if k in ("max_hours", "min_rest_hours", "max_consecutive_days", "overtime_threshold")})
out = optimise_schedule(E, S, pol, today=dt.date(2027, 1, 1))
ros = out["roster"]
print(out["result"].summary())
print("status", out["status"], "| labour cost", round(ros["labour_cost"]), "| understaffed", ros["understaffed"])
print("hours:", {e: h for e, h in sorted(ros["hours"].items())})
print("night/weekend shifts each:", ros["unpopular_counts"])
print("independent validator:", validate_roster(ros["assignments"], E, S, pol, dt.date(2027, 1, 1)))
```

*Verified output (executed at build, 0.32s):*

```text
15 employees, 28 shifts | policy: {'max_hours': 48, 'min_rest_hours': 11.0, 'max_consecutive_days': 6, 'overtime_threshold': 45.0}
{'problem': 'MILP (rostering)', 'status': 'OPTIMAL', 'objective': 398460.0, 'lower_bound': 398459.99999999994, 'gap': 0.0, 'solver': 'HiGHS', 'runtime_s': 0.2816, 'warnings': 0, 'violations': 0, 'optimality_proven': True}
status OPTIMAL | labour cost 398400 | understaffed {}
hours: {'fo0': 40.0, 'fo1': 40.0, 'fo2': 40.0, 'fo3': 40.0, 'fo4': 40.0, 'fo5': 40.0, 'fo6': 40.0, 'hk0': 16.0, 'hk1': 32.0, 'hk2': 40.0, 'hk3': 32.0, 'hk4': 40.0, 'hk5': 24.0, 'hk6': 24.0, 'hk7': 16.0}
night/weekend shifts each: {'fo0': 2, 'fo1': 2, 'fo2': 2, 'fo3': 3, 'fo4': 3, 'fo5': 2, 'fo6': 1, 'hk0': 1, 'hk1': 1, 'hk2': 2, 'hk3': 2, 'hk4': 1, 'hk5': 0, 'hk6': 1, 'hk7': 0}
independent validator: []
```

The default objective is a weighted sum, and the weights are returned with the result. One weight is critical: the
**understaffing penalty**, a price per missing person-shift. If it is cheaper than paying someone for a shift, the
optimiser will rationally leave shifts short. The SDK therefore defaults it to 10 × the most expensive shift, and
warns when a user sets it lower. This is what a too-low penalty does:

```python
low = optimise_schedule(E, S, pol, today=dt.date(2027, 1, 1), weights={"under": 1000})
print(low["status"], "| shifts short:", len(low["roster"]["understaffed"]), "| cost", round(low["roster"]["labour_cost"]), "| warnings:", low["warnings"])
print("default weight:", out["weights"]["under"], "->", out["status"], "| cost", round(ros["labour_cost"]))
```

*Verified output (executed at build, 0.08s):*

```text
PARTIAL | shifts short: 21 | cost 254400 | warnings: ['understaffing weight 1000 is below the cost of one shift (8000): the optimiser will prefer leaving shifts short']
default weight: 80000.0 -> OPTIMAL | cost 398400
```

The "cheaper" roster with the low penalty leaves 21 shifts one person short. It looks cheaper only because the
shortage was priced at less than the wage.

### 5.3 Priorities instead of a weighted score

§4.4 prefers explicit priorities over weights. Here the order is: minimise understaffing first, then cost, then the
maximum number of unpopular (night or weekend) shifts any one person works.

```python
lex = optimise_schedule(E, S, pol, today=dt.date(2027, 1, 1), priority=["under", "cost", "fairness"])
for s in lex["stages"]:
    print(" ", s)
fair = optimise_schedule(E, S, pol, today=dt.date(2027, 1, 1), priority=["under", "fairness", "cost"])
for s in fair["stages"]:
    print(" ", s)
print("roster labour cost (incl. overtime premium): cost-first", round(lex["roster"]["labour_cost"]), "| fairness-first", round(fair["roster"]["labour_cost"]))
```

*Verified output (executed at build, 1.02s):*

```text
  {'objective': 'under', 'sense': 'min', 'status': 'OPTIMAL', 'value': 0.0}
  {'objective': 'cost', 'sense': 'min', 'status': 'OPTIMAL', 'value': 398400.0}
  {'objective': 'fairness', 'sense': 'min', 'status': 'OPTIMAL', 'value': 3.0}
  {'objective': 'under', 'sense': 'min', 'status': 'OPTIMAL', 'value': 0.0}
  {'objective': 'fairness', 'sense': 'min', 'status': 'OPTIMAL', 'value': 3.0}
  {'objective': 'cost', 'sense': 'min', 'status': 'OPTIMAL', 'value': 398400.0}
roster labour cost (incl. overtime premium): cost-first 398400 | fairness-first 398400
```

In this week the priorities do not conflict. Full cover, the minimum true labour cost of 398,400 and a fairness level
of 3 (nobody works more than three night or weekend shifts) are all achievable together, so both orders reach
identical values. When priorities *do* conflict (use-case 5 labs), the stage table shows exactly what each higher
priority costs.

"Cost" means the **true** labour bill: base wages plus the overtime premium. An earlier version of this SDK minimised
base wages only. It piled hours onto the cheapest staff (seven people at 48 hours) and *raised* the real bill by 8,700
in overtime premium. Writing this chapter against real outputs caught the error. It is now fixed and covered by a
regression test asserting that the cost stage equals the roster's actual labour cost.

### 5.4 When the rules cannot all hold

A schedule that breaks the law is not a schedule. If the hard rules conflict, the answer is INFEASIBLE with the
conflicting rows and **actionable alternatives**. Here the hotel loses every night-audit-qualified employee:

```python
E2 = [e for e in E if "night_audit" not in e.skills]
bad = optimise_schedule(E2, S, pol, today=dt.date(2027, 1, 1))
print(bad["status"], "| IIS kinds:", sorted({c["kind"] for c in bad["why"]["iis"]}))
for a in bad["alternatives"][:3]:
    print("  -", a)
```

*Verified output (executed at build, 0.80s):*

```text
INFEASIBLE | IIS kinds: ['capacity']
  - FO-N-6 needs 1 × front_desk — blockers: fo0: missing skills ['night_audit']; fo1: missing skills ['night_audit']; fo5: missing skills ['night_audit']; fo6: missing skills ['night_audit']. Options: add a qualified contractor or agency worker, extend availability, cross-train, or re-time the shift
```

**Labs:** use case 5 (labs 201–250) builds eligibility, each labour rule, lexicographic stages and infeasibility
alternatives.

---

## Chapter 6 — Dynamic adjustment, breaks and workforce analytics

### 6.1 Absence and re-rostering with stability

When someone calls in sick, rebuilding the whole week from scratch would move dozens of people. `reschedule` adds a
**change penalty**: keeping an existing assignment earns −c, and every new one costs +c. The new plan therefore
disturbs as few people as possible while restoring coverage. The result is PROPOSED, and publishing needs an
authorised approver.

```python
from quflow_hospitality.workforce import reschedule, publish
prev = {}
for e, s in ros["assignments"]:
    prev.setdefault(e, set()).add(s)
absent = "fo3"
rs = reschedule(E, S, prev, pol, today=dt.date(2027, 1, 1), absent=[absent])
print("status", rs["status"], "| removed", rs["removed"], "| added", rs["added"], "| kept", rs["kept"], "of", len(ros["assignments"]))
try:
    publish(rs, None, "analyst")
except Exception as e:
    print("refused:", e)
print(publish(rs, "duty manager", "manager")["approval"])
```

*Verified output (executed at build, 0.11s):*

```text
status OPTIMAL | removed [('fo2', 'FO-AM-0'), ('fo2', 'FO-PM-1'), ('fo3', 'FO-AM-2'), ('fo3', 'FO-AM-3'), ('fo3', 'FO-N-0'), ('fo3', 'FO-N-4'), ('fo3', 'FO-PM-6'), ('fo5', 'FO-PM-2'), ('fo6', 'FO-PM-5')] | added [('fo0', 'FO-AM-0'), ('fo1', 'FO-PM-1'), ('fo2', 'FO-N-0'), ('fo2', 'FO-N-4'), ('fo4', 'FO-PM-5'), ('fo5', 'FO-AM-2'), ('fo5', 'FO-AM-3'), ('fo6', 'FO-PM-2'), ('fo6', 'FO-PM-6')] | kept 54 of 63
refused: publishing a roster change needs an authorised human approver
APPROVED
```

fo3's five shifts must be re-covered. Two of them are night audits that only three employees are qualified for, and
the rest rules then ripple through the week. So four other assignments move as well. The other 54 of 63 assignments
are untouched, which is the point of the stability penalty: the fewest possible phone calls to staff.

### 6.2 Placing breaks so cover never collapses

Each person's break must fall inside a window (for example not in the first or last two hours of the shift). If
everyone breaks at 12:00, the desk is empty. `place_breaks` chooses times on a 30-minute grid to minimise the largest
number on break at once: exhaustively for small teams, greedily beyond.

```python
from quflow_hospitality.workforce import place_breaks
team = {f"agent{i}": (6, 14.5) for i in range(4)}
b = place_breaks(team, 30)
print(b["method"], "| max simultaneous breaks:", b["max_simultaneous"], "|", {k: f"{int(v):02d}:{int(v % 1 * 60):02d}" for k, v in b["breaks"].items()})
```

*Verified output (executed at build, 0.05s):*

```text
exhaustive | max simultaneous breaks: 1 | {'agent0': '08:00', 'agent1': '08:30', 'agent2': '09:00', 'agent3': '09:30'}
```

### 6.3 Operational analytics, not employee scoring

§4.6 lists labour cost per occupied room, per guest and per cover; overtime share; coverage; absenteeism; schedule
changes; and preference fulfilment. The section also warns against turning these into individual performance
scores, and the SDK refuses to.

```python
from quflow_hospitality.workforce import labour_kpis, department_distribution, individual_ranking
k = labour_kpis(scheduled_hours=1180, actual_hours=1236, labour_cost=1_043_000, overtime_hours=48, occupied_rooms=210, guests=380,
                covers=640, required_shift_slots=84, filled_shift_slots=81, absences=3, planned_shifts=140, changed_shifts=9,
                preferences_requested=22, preferences_met=17)
print({a: (round(b, 3) if isinstance(b, float) else b) for a, b in k.items()})
print(department_distribution({"front_office": 380, "housekeeping": 520, "fnb": 336}))
try:
    individual_ranking()
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'hours_variance': 56, 'hours_variance_pct': 0.047, 'labour_cost_per_occupied_room': 4966.667, 'labour_cost_per_guest': 2744.737, 'labour_cost_per_cover': 1629.688, 'overtime_pct': 0.039, 'coverage_fulfilment': 0.964, 'absenteeism_rate': 0.021, 'schedule_change_rate': 0.064, 'preference_fulfilment': 0.773}
{'housekeeping': 0.42071197411003236, 'front_office': 0.3074433656957929, 'fnb': 0.27184466019417475}
refused: workforce analytics are operational indicators; ranking individual employees from them is not supported (avoid opaque individual profiling)
```

**Labs:** use case 6 (labs 251–300) builds stable re-rostering, approvals, break placement and labour KPIs.

---

# Part 3 — Room, venue and capacity allocation (§5)

## Chapter 7 — Inventory layers and room allocation

### 7.1 A room that exists is not a room you can sell, or give to a guest now

§3.2 and §5.6 insist on separating physical inventory from sellable inventory. For a stay date:

| Layer | Meaning |
|---|---|
| physical | every room that exists |
| − out of order (OOO) | under repair; excluded from rooms *available* by default |
| − out of service (OOS) | minor issue; still counted available, but not assignable |
| − group block | held under a group contract and not yet released |
| − operational hold | staff use, owner use, show room |
| = sellable | what revenue management may sell |

On the **arrival day** one more condition applies: a room is assignable only if housekeeping has released it (clean
or inspected). Available is not the same as ready (§5.2).

```python
from quflow_hospitality import demo
from quflow_hospitality.accommodation import Room, Reservation, AllocationPolicy, inventory_layers, allocate_rooms, validate_allocation
rooms = demo.rooms()
rooms[10].holds = [("2027-01-01", "2027-01-03", "group: Safari Co block")]
rooms[11].out_of_service = [("2027-01-01", "2027-01-02")]
lay = inventory_layers(rooms, "2027-01-01", arrival_day="2027-01-01")
print({k: v for k, v in lay.items() if k != "sellable_rooms"})
```

*Verified output (executed at build, 0.00s):*

```text
{'physical': 37, 'out_of_order': 1, 'out_of_service': 1, 'group_block': 1, 'operational_hold': 0, 'sellable': 34, 'available_for_sale': 36, 'definition': 'available = physical − out_of_order', 'ready_now': 33, 'not_released_by_housekeeping': 1}
```

### 7.2 The allocation model

Decision variables are y_{r,k} = 1 when reservation r gets room k for its whole stay, and u_r = 1 when r cannot be
accommodated. A pair (r, k) exists only if it is eligible:
- capacity ≥ party size;
- room type equal to the booked type or an allowed upgrade (never a downgrade);
- accessible when required;
- sellable on every night of the stay;
- released by housekeeping if the guest arrives today.

The constraints:

| Rule | Formulation | Kind |
|---|---|---|
| each booking gets one room or is reported | Σ_k y_{r,k} + u_r = 1 | contract |
| one stay per room per night | Σ_{r ∋ n} y_{r,k} ≤ 1 for every room k and night n | physical |
| confirmed room kept | y_{r,k*} = 1 | contract |
| group floors counted | y_{r,k} ≤ f_{g,floor(k)}, minimise Σ f | definition |

The objective prices, in order of size:
1. unaccommodated bookings;
2. relocations;
3. upgrades, which carry compensation and dilute premium inventory;
4. group separation;
5. unmet preferences;
6. rooms not yet clean;
7. room moves.

```python
res = demo.reservations("2027-01-01", 2, load=0.85)
res[0].group = res[1].group = res[2].group = "wedding"
res[3].accessible_required = True
out = allocate_rooms(res, rooms, demo.policy(), operating_day="2027-01-01")
print(out["result"].summary())
print("status", out["status"], "| assigned", len(out["assignment"]), "| unaccommodated", out["unaccommodated"])
print("cost terms:", out["cost_terms"], "| wedding floors:", out["group_floors"]["wedding"])
print("independent validator:", out["violations"])
for rid, e in out["explanations"].items():
    print("  why not", rid, e["why_not"])
```

*Verified output (executed at build, 0.24s):*

```text
{'problem': 'MILP (assignment with time conflicts)', 'status': 'OPTIMAL', 'objective': 80326.0, 'lower_bound': 80326.0, 'gap': 0.0, 'solver': 'HiGHS', 'runtime_s': 0.0791, 'warnings': 0, 'violations': 0, 'optimality_proven': True}
status PARTIAL | assigned 42 | unaccommodated ['R000', 'R002', 'R003', 'R015', 'R028', 'R029', 'R037', 'R042']
cost terms: {'unassigned': 8.0, 'relocation': 0, 'upgrade': 2.0, 'premium': 1.0, 'accessible_dilution': 2.0, 'group_floor': 1.0, 'preference': 0.0, 'not_clean': 1.0, 'move': 0} | wedding floors: [3]
independent validator: []
  why not R000 {'out_of_order': 1, 'housekeeping status dirty': 1, 'group_block': 1, 'out_of_service': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 30}
  why not R002 {'out_of_order': 1, 'housekeeping status dirty': 1, 'group_block': 1, 'out_of_service': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 30}
  why not R003 {'downgrade': 24, 'accessible room required': 35, 'out_of_order': 1, 'housekeeping status dirty': 1, 'group_block': 1, 'out_of_service': 1}
  why not R015 {'out_of_order': 1, 'housekeeping status dirty': 1, 'group_block': 1, 'out_of_service': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 30}
  why not R028 {'out_of_order': 1, 'group_block': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 32}
  why not R029 {'downgrade': 24, 'accessible room required': 35, 'out_of_order': 1, 'group_block': 1}
  why not R037 {'out_of_order': 1, 'group_block': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 32}
  why not R042 {'out_of_order': 1, 'group_block': 1, 'upgrade of 2 step(s) not allowed': 3, 'eligible but already occupied on at least one night': 32}
```

Read the explanations, because they carry the real findings:
- **Most refusals are capacity.** About 50 bookings over two nights compete for 37 rooms, so for R000, R002 and the
  others, 30–32 rooms were eligible but already occupied on at least one of their nights. The 8 unaccommodated
  bookings are the true overflow. Chapter 8 offers relocation for them.
- **R003 and R029 are different.** They have **no** "eligible but occupied" entry: no room in the hotel could ever
  take them. Both booked a deluxe room *and* need an accessible one, but the hotel's only accessible rooms are
  standard, and a downgrade is not allowed. That is an **inventory gap**, not a scheduling problem. The options are to
  offer the accessible standard room with the guest's consent and compensation, or to adapt a deluxe room. The
  optimiser must not quietly give these guests an inaccessible room.
- **The two accessible standard rooms went to guests without the need** (accessible_dilution = 2). That is right here:
  nobody who needs them can use them, because the bookings that need them are deluxe. When an accessible guest *can*
  use them, the dilution cost reserves them (see the regression test in `test_c_accommodation.py`).
- **The wedding** shares one floor, and the one guest arriving today into a not-yet-clean room was avoided where
  possible: not_clean = 1, because every clean alternative was taken.

### 7.3 Why the independent validator matters

`validate_allocation` re-checks any allocation, including one typed in by hand or produced by another system, without
sharing code with the MILP:

```python
hand = dict(out["assignment"]); first = next(iter(hand)); hand[first] = "S05"
print(validate_allocation(hand, res, rooms, demo.policy(), operating_day="2027-01-01")[:3])
```

*Verified output (executed at build, 0.00s):*

```text
['R001 in S05 night 2027-01-01: downgrade', 'R001 in S05 night 2027-01-01: out_of_order that night']
```

**Labs:** use case 7 (labs 301–350) builds the inventory layers, eligibility, the allocation MILP and its validator.

---

## Chapter 8 — Multi-property allocation, venues and overbooking

### 8.1 When the home property is full

A group operating several lodges can move a booking to a sister property. That is allowed only when:
- the operator permits the move (with a cost);
- the alternative's service tier is not lower.

Rooms across properties enter one model. The relocation cost (transfer, rate difference, goodwill) is an objective
term, so the solver relocates only when nothing at home fits.

```python
from quflow_hospitality.accommodation import relocation_options
home = [Room(f"A{i}", "standard", 2, property_id="Mara") for i in range(3)]
sister = [Room(f"B{i}", "standard", 2, property_id="Naboisho") for i in range(3)] + [Room("C0", "standard", 2, property_id="Budget")]
bk = [Reservation(f"R{i}", "standard", "2027-07-10", "2027-07-13", 2, property_id="Mara") for i in range(5)]
pol = AllocationPolicy(demo.LADDER, relocation={("Mara", "Naboisho"): 180.0, ("Mara", "Budget"): 20.0},
                       service_tier={"Mara": 5, "Naboisho": 5, "Budget": 3})
mp = allocate_rooms(bk, home + sister, pol)
print(mp["assignment"], "| relocation cost", mp["cost_terms"]["relocation"], "| unaccommodated", mp["unaccommodated"])
print("why the cheaper Budget camp was not used:", mp["rejected"]["R0"]["C0"])
for o in relocation_options(bk[0], [{"property": "Naboisho", "free_rooms_of_type": 3, "distance_km": 18, "transfer_cost": 120, "rate_difference": 20,
                                     "service_tier": 5, "home_tier": 5},
                                    {"property": "Amboseli camp", "free_rooms_of_type": 5, "distance_km": 260, "transfer_cost": 60, "rate_difference": 0,
                                     "service_tier": 5, "home_tier": 5}]):
    print("  ", o)
```

*Verified output (executed at build, 0.04s):*

```text
{'R0': 'B2', 'R1': 'A2', 'R2': 'B0', 'R3': 'A0', 'R4': 'A1'} | relocation cost 360.0 | unaccommodated []
why the cheaper Budget camp was not used: ['lower service tier']
   {'property': 'Naboisho', 'feasible': True, 'reasons': [], 'cost_to_operator': 180, 'explanation': 'transfer 120 + rate difference 20 × 3 nights'}
   {'property': 'Amboseli camp', 'feasible': False, 'reasons': ['260 km away (> 50.0)'], 'cost_to_operator': 60.0, 'explanation': 'transfer 60 + rate difference 0 × 3 nights'}
```

### 8.2 Venues with setup and breakdown buffers

An event occupies its venue from start − setup to end + breakdown + cleaning. A banquet layout needs hours to set and
strike, while a boardroom needs minutes. Two events may share a venue only if their *occupied* intervals do not
overlap. Shared equipment (projectors, staging) is a pool that concurrent events may not exceed.

```python
from quflow_hospitality.accommodation import Venue, Event, schedule_events, LAYOUT_BUFFERS
print("buffers (setup h, breakdown+clean h):", LAYOUT_BUFFERS)
V = [Venue("Ballroom", {"banquet": 220, "theatre": 400, "reception": 350}, {"av", "stage"}, kitchen_covers_per_hour=120),
     Venue("Baobab", {"theatre": 80, "classroom": 50, "banquet": 60}, {"av"}), Venue("Boardroom", {"boardroom": 14}, {"av"})]
E = [Event("conference", 9, 13, 300, "theatre", {"av"}, equipment={"projector": 2}),
     Event("workshop", 14, 17, 45, "classroom", {"av"}, equipment={"projector": 1}),
     Event("board", 10, 12, 12, "boardroom", {"av"}, equipment={"projector": 1}),
     Event("gala", 19, 23, 200, "banquet", {"stage"}, catering_covers=200),
     Event("cocktail", 17, 18.5, 180, "reception")]
sv = schedule_events(E, V, {"projector": 3})
print(sv["status"], sv["plan"], "| unplaced", sv["unplaced"])
for d in sv["detail"]:
    print("  ", {k: (round(v, 2) if isinstance(v, float) else v) for k, v in d.items()})
```

*Verified output (executed at build, 0.01s):*

```text
buffers (setup h, breakdown+clean h): {'theatre': (1.0, 1.0), 'classroom': (1.5, 1.0), 'banquet': (3.0, 2.0), 'reception': (1.5, 1.0), 'boardroom': (0.5, 0.5), 'seats': (0.25, 0.25)}
PARTIAL {'conference': 'Ballroom', 'workshop': 'Baobab', 'board': 'Boardroom', 'gala': 'Ballroom'} | unplaced ['cocktail']
   {'event': 'conference', 'venue': 'Ballroom', 'occupied': (8.0, 14.0), 'fill': 0.75, 'servers': 0, 'kitchen_ok': True}
   {'event': 'workshop', 'venue': 'Baobab', 'occupied': (12.5, 18.0), 'fill': 0.9, 'servers': 0, 'kitchen_ok': True}
   {'event': 'board', 'venue': 'Boardroom', 'occupied': (9.5, 12.5), 'fill': 0.86, 'servers': 0, 'kitchen_ok': True}
   {'event': 'gala', 'venue': 'Ballroom', 'occupied': (16.0, 25.0), 'fill': 0.91, 'servers': 17, 'kitchen_ok': True}
```

The cocktail reception (17:00–18:30, 180 guests) is **unplaced**:
- the Ballroom is the only venue with a reception layout for 180;
- the gala's banquet setup claims the Ballroom from 16:00, three hours before dinner;
- the cocktail's own occupied window is 15:30–19:30.

The schedule reports the clash instead of squeezing the setup. The organiser's options are a different layout in the
Baobab, a later reception, or a faster (more costly) gala setup crew.

### 8.3 Overbooking as risk research, not a target

Some confirmed guests will not arrive. If booking i shows with probability pᵢ (one minus the cancellation and no-show
probabilities for its segment, channel and lead time), the number of shows S has a **Poisson-binomial** distribution,
computed exactly by recursion:

  P₀(0) = 1,  Pᵢ(k) = Pᵢ₋₁(k)(1 − pᵢ) + Pᵢ₋₁(k − 1)·pᵢ

For capacity C and b accepted bookings:

| Quantity | Formula |
|---|---|
| probability of walking a guest | P(S > C) |
| expected walks | Σ (k − C)⁺ P(k) |
| expected contribution | r·E[min(S, C)] − w·E[walks] |

Here w is the relocation and compensation cost per walked guest. The recommendation maximises expected contribution
**subject to** a ceiling on P(walk) and on the number of extra bookings. It is a proposal that needs approval (§5.5).

```python
import numpy as np
from quflow_hospitality.accommodation import recommend_limit, show_distribution
p = [0.95] * 20 + [0.85] * 15 + [0.75] * 10          # direct, OTA refundable, OTA long-lead — by segment
for cap_walk in (0.01, 0.05, 0.15):
    rec = recommend_limit(p, capacity=37, rate=14000, walk_cost=45000, max_p_walk=cap_walk, max_extra=8, alternatives_available=4)
    r = rec["at_recommendation"]
    print(f"P(walk) ceiling {cap_walk:.2f}: accept {rec['recommended_bookings']} (+{rec['overbook_by']}) | P(walk) {r['p_exceed_capacity']:.3f} | "
          f"E[walks] {r['expected_walks']:.3f} | exposure {r['compensation_exposure']:,.0f} | gain vs none {rec['gain_vs_no_overbooking']:,.0f}")
print(rec["approval"], "|", rec["warning"])
```

*Verified output (executed at build, 0.01s):*

```text
P(walk) ceiling 0.01: accept 37 (+0) | P(walk) 0.000 | E[walks] 0.000 | exposure 0 | gain vs none 0
P(walk) ceiling 0.05: accept 38 (+1) | P(walk) 0.013 | E[walks] 0.013 | exposure 595 | gain vs none 9,721
P(walk) ceiling 0.15: accept 39 (+2) | P(walk) 0.060 | E[walks] 0.070 | exposure 3,136 | gain vs none 16,889
PROPOSED | probabilities are estimates from historical behaviour; a walk is a real guest without a room
```

The ceiling on P(walk) is a business choice about guest risk. It is not the optimiser's to make.

**Labs:** use case 8 (labs 351–400) builds relocation, venue buffers and equipment pools, the exact Poisson-binomial
distribution and risk-limited overbooking.

---

# Part 4 — Travel itinerary planning and optimisation (§6)

## Chapter 9 — The shared routing engine

§6.3 warns against using a shortest-path algorithm when the problem has time windows, several travellers, capacities
or several days. §17.3 says the SDK must not grow a second logistics engine. So one routing module serves
itineraries, guest transfers and supplier deliveries.

### 9.1 Estimated travel times, labelled as estimates

The great-circle distance between (φ₁, λ₁) and (φ₂, λ₂) on a sphere of radius R is:

  d = 2R·arcsin √( sin²(Δφ/2) + cos φ₁ cos φ₂ sin²(Δλ/2) )

A road estimate multiplies it by a **detour factor** and divides by a speed. The result is labelled ESTIMATE, and it is
replaced by a better-sourced figure (an operator's published transfer time, or a routing service) when one exists. It
is never presented as live traffic (§14.4).

```python
from quflow_hospitality.optimisation import haversine_km, road_estimate
from quflow_hospitality.travel import travel_matrix
from quflow_hospitality.travel.samples import PLACES, ROAD_OVERRIDES
P = {p.id: p for p in PLACES}
print(f"Nairobi–Maasai Mara great circle: {haversine_km((P['NBO'].lat, P['NBO'].lon), (P['MARA'].lat, P['MARA'].lon)):.1f} km")
print(road_estimate((P["NBO"].lat, P["NBO"].lon), (P["MARA"].lat, P["MARA"].lon), detour=1.3, speed_kmh=55))
est, ovr = travel_matrix(PLACES), travel_matrix(PLACES, overrides=ROAD_OVERRIDES)
i, j = est["ids"].index("NBO"), est["ids"].index("MARA")
print(f"estimate {est['hours'][i][j]:.2f} h [{est['source'][i][j]}] vs {ovr['hours'][i][j]} h [{ovr['source'][i][j]}]")
```

*Verified output (executed at build, 0.00s):*

```text
Nairobi–Maasai Mara great circle: 187.8 km
{'km': 244.13266995671339, 'hours': 4.438775817394789, 'source': 'ESTIMATE: great-circle × 1.3 ÷ 55 km/h', 'confirmed': False}
estimate 4.44 h [ESTIMATE: great-circle × 1.3 ÷ 55.0 km/h] vs 5.5 h [illustrative operator estimate]
```

A 1.3 detour at 55 km/h says 4.4 hours. The (illustrative) operator figure says 5.5 hours, because the last stretch
into the reserve is slow. The difference is why sourced figures must override generic estimates, and why every leg
keeps its source.

### 9.2 The orienteering problem with time windows, solved exactly

A sightseeing day is not a travelling-salesperson tour, because you cannot visit everything. It is an **Orienteering
Problem with Time Windows (OPTW)**:
- start at the morning base and end at the evening base;
- each stop i has an interest score sᵢ, a visit length dᵢ and an opening window [aᵢ, bᵢ] for the start of the visit;
- arriving early means waiting;
- the day must end by a deadline;
- fees must fit the budget.

The goal is to maximise the total score.

The SDK solves it **exactly** with label-setting dynamic programming:
- a label is (set visited, last stop, time, money);
- an extension is feasible only if it starts within the window and can still reach the end by the deadline;
- a label is discarded when another label for the same (set, last) is no later *and* no costlier (dominance).

Dominance is safe because a later, costlier label can never extend to anything the better label cannot. The method is
exact up to about 15 candidate stops.

```python
import itertools
import numpy as np
from quflow_hospitality.optimisation import orienteering_tw
rng = np.random.default_rng(3)
pts = rng.uniform(0, 4, (8, 2)); T = np.linalg.norm(pts[:, None] - pts[None], axis=2) / 2   # hours
svc = [0] + [1.0] * 7
win = [(0, 24), (8, 10), (9, 15), (13, 16), (8, 12), (10, 17), (14, 15), (8, 18)]
score = [0, 5, 3, 4, 2, 6, 4, 1]
r = orienteering_tw(0, 0, T, svc, win, score, t0=8.0, deadline=17.0)
print(r["status"], "| route", r["route"], "| score", r["score"], "| states explored", r["states_explored"], "|", r["proof"])
for s in r["schedule"]:
    print("  ", {k: round(v, 2) if isinstance(v, float) else v for k, v in s.items()})

def feasible(order):
    t, cur = 8.0, 0
    for c in order:
        t = max(t + T[cur][c], win[c][0])
        if t > win[c][1]:
            return False
        t += svc[c]; cur = c
    return t + T[cur][0] <= 17.0
best = max(sum(score[c] for c in o) for k in range(8) for o in itertools.permutations(range(1, 8), k) if feasible(o))
print("brute force over every ordered subset:", best)
```

*Verified output (executed at build, 0.14s):*

```text
OPTIMAL | route [0, 1, 5, 2, 6, 0] | score 18.0 | states explored 113 | exact label-setting DP with dominance (time, cost)
   {'stop': 1, 'arrive': 9.59, 'start': 9.59, 'wait': 0.0, 'leave': 10.59}
   {'stop': 5, 'arrive': 11.42, 'start': 11.42, 'wait': 0.0, 'leave': 12.42}
   {'stop': 2, 'arrive': 13.04, 'start': 13.04, 'wait': 0.0, 'leave': 14.04}
   {'stop': 6, 'arrive': 14.78, 'start': 14.78, 'wait': 0.0, 'leave': 15.78}
brute force over every ordered subset: 18
```

The DP explores a small number of labels where brute force enumerates every ordered subset, and both reach the same
optimum. That is the independent check.

### 9.3 Vehicle routing with time windows (VRPTW)

For guest transfers and deliveries, several vehicles with capacity Q serve customers with demands and time windows,
starting and ending at a depot within the drivers' shift. The MILP uses:
- arcs x_{ijk};
- flow conservation;
- time propagation t_j ≥ t_i + sᵢ + T_ij − M(1 − x_{ijk});
- load propagation (the signed load stays within [0, Q]);
- one visit per customer;
- separate departure and return times at the depot.

Pickup-and-delivery pairs add "same vehicle, pickup first". Small instances are solved with a proof. Larger ones use
cheapest-insertion, which is reported as FEASIBLE and never as optimal.

```python
from quflow_hospitality.optimisation import vrptw, vrptw_insertion
rng = np.random.default_rng(1)
pts = rng.uniform(0, 10, (7, 2)); T = np.linalg.norm(pts[:, None] - pts[None], axis=2) / 4
demand = [0, 3, 4, 2, 3, 2, 4]
windows = [(0, 10)] + [(0, 6), (1, 4), (2, 8), (0, 3), (3, 9), (1, 7)]
service = [0] + [0.25] * 6
ex = vrptw(T, demand, windows, service, vehicles=2, capacity=10)
print(ex["status"], "| cost", round(ex["total_cost"], 3), "| check", ex["check"])
for rt in ex["routes"]:
    print("  vehicle", rt["vehicle"], rt["route"], "load", rt["load"], "arrivals", {k: round(v, 2) for k, v in rt["arrival"].items()})
h = vrptw_insertion(T, demand, windows, service, 2, 10)
print("insertion heuristic:", h["status"], round(h["total_cost"], 3), "| gap to optimum", f"{(h['total_cost'] / ex['total_cost'] - 1):.1%}")
```

*Verified output (executed at build, 0.83s):*

```text
OPTIMAL | cost 9.268 | check []
  vehicle 0 [0, 2, 4, 3, 0] load 9 arrivals {2: 1.41, 4: 2.81, 3: 8.0}
  vehicle 1 [0, 5, 6, 1, 0] load 9 arrivals {5: 3.0, 6: 4.48, 1: 6.0}
insertion heuristic: FEASIBLE 9.74 | gap to optimum 5.1%
```

Both vehicles leave full (9 of 10 units each), and every arrival respects its window. The independent route simulation
(`check`) finds nothing wrong. The insertion heuristic is 5.1% worse here. It is fast and feasible but unproven, so it
reports FEASIBLE. It is the method for fleets too large for the exact model.

**Labs:** use case 9 (labs 401–450) rebuilds haversine estimates, the OPTW dynamic program, the VRPTW MILP, route
checking and insertion.

---

## Chapter 10 — Itinerary construction and validation

### 10.1 A Kenyan safari, day by day

`plan_trip` combines everything:
- lodging availability for the party on each night (rooms = ⌈travellers/2⌉);
- the budget left after lodging;
- each day's OPTW, from the previous night's lodge to tonight's, with attraction closures, group capacity and
  accessibility;
- mandatory stops, which are tried on each day and refused if they fit on no day.

Each day is solved exactly. The day-by-day decomposition of the whole trip is a heuristic, so the trip status is
FEASIBLE, not OPTIMAL.

```python
from quflow_hospitality.travel import TripRequest, plan_trip, validate_itinerary, to_ics, freshness
from quflow_hospitality.travel.samples import ATTRACTIONS, lodgings
MX = ovr
req = TripRequest("NBO", ["mara_camp", "mara_camp", "nakuru_lodge"], "2027-02-01", 4, travellers=4, budget=5000,
                  interests={"wildlife": 3, "culture": 1, "birds": 1, "photography": 1}, end_place="NBO")
trip = plan_trip(req, PLACES, ATTRACTIONS, lodgings(), MX)
print(trip["status"], "|", trip["note"])
for d in trip["days"]:
    print(f"  {d['date']} {d['from']}→{d['to']} drive {d['drive_h']} h:", [(s["attraction"], s["start"]) for s in d["stops"]], "ends", d["end_h"])
print("lodging", trip["lodging_cost"], "+ fees", trip["activity_fees"], "=", trip["total_cost"], "of", trip["budget"], "| warnings", trip["warnings"])
print("confirm with suppliers:", trip["to_confirm_with_suppliers"], "|", trip["travel_time_source"])
```

*Verified output (executed at build, 0.00s):*

```text
FEASIBLE | each day solved exactly; the multi-day decomposition is a heuristic
  2027-02-01 NBO→MARA drive 5.5 h: [('giraffe_centre', 9.0), ('mara_pm_drive', 15.5)] ends 18.5
  2027-02-02 MARA→MARA drive 0.0 h: [('mara_am_drive', 7.0), ('maasai_village', 11.0)] ends 12.5
  2027-02-03 MARA→NAK drive 5.0 h: [('nakuru_drive', 12.0)] ends 16.0
  2027-02-04 NAK→NBO drive 3.11 h: [('elephant_orphanage', 11.0), ('nairobi_museum', 12.0)] ends 14.0
lodging 2240.0 + fees 1180.0 = 3420.0 of 5000 | warnings []
confirm with suppliers: ['elephant_orphanage', 'giraffe_centre', 'maasai_village', 'mara_am_drive', 'mara_pm_drive', 'nairobi_museum', 'nakuru_drive', 'mara_camp', 'mara_camp', 'nakuru_lodge'] | ESTIMATED (not live traffic)
```

### 10.2 The deterministic gate, for LLM-generated plans too

§10.3 allows natural-language itinerary generation, but an LLM's plan must pass deterministic validation and may not
claim supplier confirmations. `validate_itinerary` re-checks any plan:
- dates and closures;
- opening hours;
- feasible transfers between consecutive stops;
- party capacity;
- lodging rooms;
- the budget;
- that every "confirmed" stop carries a supplier reference;
- that every attraction exists in the inventory.

```python
print("optimised plan:", validate_itinerary(trip, PLACES, ATTRACTIONS, lodgings(), 4, 5000, MX, day_end_h=18.5))
llm_plan = {"days": [{"day": 1, "date": "2027-02-01", "from": "NBO", "stops": [
                {"attraction": "giraffe_centre", "start": 9.0, "confirmed": True},
                {"attraction": "mara_pm_drive", "start": 11.0},
                {"attraction": "hot_air_balloon", "start": 6.0}]},
            {"day": 2, "date": "2027-02-30", "from": "MARA", "stops": []}], "lodgings": ["mara_camp"]}
for v in validate_itinerary(llm_plan, PLACES, ATTRACTIONS, lodgings(), 4, 300, MX):
    print("  ✗", v)
```

*Verified output (executed at build, 0.00s):*

```text
optimised plan: []
  ✗ 2027-02-01: giraffe_centre marked confirmed without a supplier confirmation reference
  ✗ 2027-02-01: mara_pm_drive starts at 11.0 outside 14.5–15.5
  ✗ 2027-02-01: impossible transfer NBO->MARA: 5.50 h needed, 1.00 h scheduled
  ✗ 2027-02-01: unknown attraction hot_air_balloon (not in the inventory — possibly invented)
  ✗ day 2: invalid date '2027-02-30'
  ✗ cost 1,300 exceeds budget 300
```

### 10.3 Freshness and export

Every attraction carries a source and an as-of date. `freshness` lists the stale ones, so a planner re-checks them
before quoting a price. iCal export writes each stop with its time zone and its confirmation status.

```python
for f in freshness(ATTRACTIONS[:4], "2027-01-20", max_age_days=60):
    print("  ", f)
print(to_ics(trip).splitlines()[5:11])
```

*Verified output (executed at build, 0.00s):*

```text
   {'id': 'mara_am_drive', 'source': 'operator website (illustrative)', 'as_of': '2026-11-01', 'age_days': 80, 'stale': True, 'confirmed': False}
   {'id': 'mara_pm_drive', 'source': 'operator website (illustrative)', 'as_of': '2026-11-01', 'age_days': 80, 'stale': True, 'confirmed': False}
   {'id': 'maasai_village', 'source': 'operator website (illustrative)', 'as_of': '2026-11-01', 'age_days': 80, 'stale': True, 'confirmed': False}
   {'id': 'nakuru_drive', 'source': 'operator website (illustrative)', 'as_of': '2026-11-01', 'age_days': 80, 'stale': True, 'confirmed': False}
['DTSTART;TZID=Africa/Nairobi:20270201T090000', 'DTEND;TZID=Africa/Nairobi:20270201T100000', 'SUMMARY:giraffe_centre', 'DESCRIPTION:source operator website (illustrative) (as of 2026-11-01); confirmed=False', 'END:VEVENT', 'BEGIN:VEVENT']
```

**Labs:** use case 10 (labs 451–500) builds trip planning, mandatory stops, budget and capacity refusals, the validator
and exports.

---

## Chapter 11 — Multi-modal journeys, groups and disruption

### 11.1 Connections across time zones

Scheduled services are connections (from, to, departure, arrival), each with its own UTC offset. The **Connection Scan
Algorithm** sorts connections by departure and relaxes:

  arr[to] ← min(arr[to], c.arr)  if  c.dep ≥ arr[from] + minimum transfer time

It is exact for the given timetable. Reliability is the product of each leg's on-time probability, which assumes the
legs are independent (stated with the result).

```python
from quflow_hospitality.travel import Connection, earliest_arrival
C = [Connection("NBO", "KGL", "2027-03-01T08:00:00+03:00", "2027-03-01T08:20:00+02:00", "flight", "KQ476", 0.88, 310),
     Connection("NBO", "KGL", "2027-03-01T10:00:00+03:00", "2027-03-01T10:15:00+02:00", "flight", "RW201", 0.92, 280),
     Connection("KGL", "MUSANZE", "2027-03-01T09:30:00+02:00", "2027-03-01T12:00:00+02:00", "shuttle", "S-0930", 0.95, 35),
     Connection("KGL", "MUSANZE", "2027-03-01T11:00:00+02:00", "2027-03-01T13:30:00+02:00", "shuttle", "S-1100", 0.95, 35),
     Connection("KGL", "MUSANZE", "2027-03-01T13:00:00+02:00", "2027-03-01T15:30:00+02:00", "shuttle", "S-1300", 0.95, 35)]
for mt in (0.5, 1.5):
    j = earliest_arrival(C, "NBO", "MUSANZE", "2027-03-01T06:00:00+03:00", min_transfer_h={"KGL": mt})
    print(f"min transfer {mt} h: arrive {j['arrival_utc']} | door-to-door {j['door_to_door_h']:.2f} h | reliability {j['connection_reliability']:.3f} |",
          [(l["service"], round(l["hours"], 2)) for l in j["legs"]])
```

*Verified output (executed at build, 0.00s):*

```text
min transfer 0.5 h: arrive 2027-03-01T10:00:00+00:00 | door-to-door 7.00 h | reliability 0.836 | [('KQ476', 1.33), ('S-0930', 2.5)]
min transfer 1.5 h: arrive 2027-03-01T11:30:00+00:00 | door-to-door 8.50 h | reliability 0.836 | [('KQ476', 1.33), ('S-1100', 2.5)]
```

The 08:00 flight lands at 08:20 *Kigali* time, a 1 h 20 min flight. A 30-minute minimum transfer catches the 09:30
shuttle. A 1.5-hour minimum moves you to the 11:00 shuttle, arriving an hour and a half later. Read the departure
and arrival times without their offsets and you would think the flight takes 20 minutes and every connection works.

### 11.2 Groups: maximise the minimum, then the total

Group members have different interests and budgets. Some activities are **shared** (the whole group goes), others are
**optional** (they need a guide and seats). Maximising the *total* satisfaction can leave one traveller with nothing.
The SDK solves lexicographically:
1. maximise the minimum individual satisfaction;
2. then maximise the total.

The constraints are seats, guides, per-person budgets and one activity per time slot.

```python
from quflow_hospitality.travel import plan_group
U = {"amina": {"game_drive": 5, "village": 2, "balloon": 5, "spa": 0},
     "brian": {"game_drive": 4, "village": 5, "balloon": 1, "spa": 2},
     "chen":  {"game_drive": 5, "village": 1, "balloon": 4, "spa": 4},
     "dana":  {"game_drive": 3, "village": 4, "balloon": 0, "spa": 5}}
fees = {"game_drive": 80, "village": 25, "balloon": 450, "spa": 120}
g = plan_group(U, fees, {"amina": 700, "brian": 200, "chen": 600, "dana": 250}, shared=["game_drive"],
               seats={"balloon": 2, "spa": 3}, slots={"village": "am2", "balloon": "am2", "spa": "pm2"}, guides=2)
print(g["status"], "| running", g["running"], "| min", g["min_satisfaction"], "total", g["total_satisfaction"])
for t, acts in g["plan"].items():
    print(f"  {t:<6} {acts} spend {g['spend'][t]} satisfaction {g['satisfaction'][t]}")
```

*Verified output (executed at build, 0.05s):*

```text
OPTIMAL | running ['game_drive', 'village', 'spa'] | min 7 total 38
  amina  ['game_drive', 'village'] spend 105 satisfaction 7
  brian  ['game_drive', 'village'] spend 105 satisfaction 9
  chen   ['game_drive', 'village', 'spa'] spend 225 satisfaction 10
  dana   ['game_drive', 'village', 'spa'] spend 225 satisfaction 12
```

Why no balloon, when Amina and Chen love it and can afford it? Only **two guides** are available, so at most two
optional activities can run. The village (in the same morning slot as the balloon) and the spa together lift everyone,
including Brian and Dana, who would gain nothing from a balloon flight they cannot afford or do not want. The
max-min stage guarantees nobody scores below 7. Only then is the total (38) maximised. With a third guide the balloon
becomes possible, and that is the question to put to the operator.

### 11.3 Disruption repair that respects what is already sold

When an attraction closes or a supplier cancels, only the affected days are re-planned, from the disruption date
onward. Earlier days are kept. A component marked **locked** (confirmed, non-refundable) may not be dropped *or moved
to another date* without an authorised approval.

```python
from quflow_hospitality.travel import repair, apply_repair
rp = repair(trip, req, PLACES, ATTRACTIONS, lodgings(), {"type": "closure", "date": "2027-02-02", "attraction": "maasai_village"},
            locked=["mara_pm_drive"], matrix=MX)
print(rp["status"], "| kept days", rp["kept_days"], "| removed", rp["removed"], "| added", rp["added"], "| approval needed:", rp["approval_required"])
cx = repair(trip, req, PLACES, ATTRACTIONS, lodgings(), {"type": "supplier_cancellation", "date": "2027-02-02", "attraction": "mara_am_drive"},
            locked=["mara_am_drive"], matrix=MX)
print("locked game drive cancelled:", cx["locked_components_changed"], "| approval needed:", cx["approval_required"])
try:
    apply_repair(cx)
except Exception as e:
    print("refused:", e)
print("with approval:", apply_repair(cx, approver="tour manager")["approved_by"])
```

*Verified output (executed at build, 0.00s):*

```text
FEASIBLE | kept days 1 | removed [('2027-02-02', 'maasai_village')] | added [] | approval needed: False
locked game drive cancelled: ['mara_am_drive on 2027-02-02'] | approval needed: True
refused: the repair changes confirmed or non-refundable components; an authorised user must approve
with approval: tour manager
```

**Labs:** use case 11 (labs 501–550) builds connection scan, time-zone-correct durations, fair group selection and
disruption repair.

---

# Part 5 — Revenue management research and commercial intelligence (§7)

## Chapter 12 — Revenue metrics and demand forecasting

### 12.1 Metrics are only as good as their denominators

| Metric | Definition |
|---|---|
| ADR | room revenue / rooms sold |
| Occupancy | rooms sold / rooms available for sale |
| RevPAR | room revenue / rooms available = ADR × Occupancy (only when "sold" and "available" are the same in both) |
| TRevPAR | total property revenue / rooms available |
| GOPPAR | gross operating profit / rooms available |
| CPOR | relevant operating cost / *occupied* rooms |

The SDK states its **denominator policy** with every result:
- rooms available = physical room-nights − out-of-order;
- complimentary and house-use rooms count as *occupied*, because they use housekeeping;
- they are excluded from *sold*, because they earn no room revenue, so ADR is not diluted by zero-rate rooms.

```python
from quflow_hospitality.core import Money
from quflow_hospitality.revenue import PeriodData, DenominatorPolicy, kpis
d = PeriodData("2027-01", physical_room_nights=37 * 31, paid_rooms_sold=842, room_revenue=Money(11_788_000, "KES"),
               total_revenue=Money(17_960_000, "KES"), out_of_order_room_nights=31, comp_rooms=14, house_use_rooms=6,
               gross_operating_profit=Money(5_210_000, "KES"), operating_costs=Money(4_380_000, "KES"))
for pol in (DenominatorPolicy(), DenominatorPolicy(comp_rooms_in_sold=True, exclude_out_of_order=False)):
    k = kpis(d, pol)
    print(f"{k['denominator_policy']}\n   available {k['rooms_available']} sold {k['rooms_sold']} occupancy {k['occupancy']:.4f} ADR {k['adr']} "
          f"RevPAR {k['revpar']} TRevPAR {k['trevpar']} GOPPAR {k['goppar']} CPOR {k['cpor']} identity {k['revpar_identity_holds']}")
```

*Verified output (executed at build, 0.00s):*

```text
available = physical − OOO; sold excludes complimentary and excludes house-use rooms
   available 1116 sold 842 occupancy 0.7545 ADR KES 14,000.00 RevPAR KES 10,562.72 TRevPAR KES 16,093.19 GOPPAR KES 4,668.46 CPOR KES 5,081.21 identity True
available = physical − OOO (OOO NOT excluded); sold includes complimentary and excludes house-use rooms
   available 1147 sold 856 occupancy 0.7463 ADR KES 13,771.03 RevPAR KES 10,277.24 TRevPAR KES 15,658.24 GOPPAR KES 4,542.28 CPOR KES 5,081.21 identity True
```

The *same month* reports a higher occupancy and a lower ADR under the second policy. Neither is wrong. Comparing a
property that uses one policy with a competitor that uses the other is the error.

### 12.2 Booking metrics and pace

```python
from quflow_hospitality.revenue import booking_metrics, pace, pickup
bk = [{"status": "stayed", "nights": 3, "revenue": 42000, "channel": "direct", "guests": 2, "ancillary": 9000},
      {"status": "stayed", "nights": 2, "revenue": 30000, "channel": "ota", "commission": 5400, "guests": 2, "ancillary": 2000},
      {"status": "stayed", "nights": 1, "revenue": 16000, "channel": "ota", "commission": 2880, "guests": 1},
      {"status": "cancelled", "nights": 2, "revenue": 0, "channel": "ota"}, {"status": "no_show", "nights": 1, "revenue": 0, "channel": "direct"}]
bm = booking_metrics(bk)
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in bm.items() if k != "channel"})
print(bm["channel"])
print(pace({60: 8, 30: 17, 14: 24, 7: 29}, {60: 10, 30: 15, 14: 20, 7: 27}), pickup(29, 24, 7))
```

*Verified output (executed at build, 0.00s):*

```text
{'bookings': 5, 'cancellation_rate': 0.2, 'no_show_rate': 0.25, 'average_length_of_stay': 2.0, 'average_booking_value': 29333.333, 'net_revenue': 79720.0, 'ancillary_per_guest': 2200.0}
{'direct': {'gross': 42000.0, 'commission': 0.0, 'bookings': 1, 'net': 42000.0, 'commission_rate': 0.0}, 'ota': {'gross': 46000.0, 'commission': 8280.0, 'bookings': 2, 'net': 37720.0, 'commission_rate': 0.18}}
{60: {'on_books': 8, 'stly': 10, 'variance': -2}, 30: {'on_books': 17, 'stly': 15, 'variance': 2}, 14: {'on_books': 24, 'stly': 20, 'variance': 4}, 7: {'on_books': 29, 'stly': 27, 'variance': 2}} {'pickup': 5, 'per_day': 0.7142857142857143}
```

### 12.3 Forecasting with backtests, empirical intervals and a leakage guard

The candidate models are:
- **seasonal naive**: same weekday last week;
- **additive Holt–Winters** with weekly seasonality.

Each is evaluated by **rolling-origin backtests**: train to day t, forecast t+1…t+h, roll forward. The winner is the
one with the lower MAE. MASE is its MAE divided by the seasonal-naive MAE; below 1 means it beats the naive rule.

Prediction intervals are **empirical quantiles of the backtest errors**, not a model's own confidence (§7.4: "do not
treat a model's confidence score as proof of predictive accuracy"). Forecasts are capped at capacity and labelled as
constrained demand.

```python
import numpy as np
from quflow_hospitality import demo
from quflow_hospitality.revenue import forecast
y = demo.occupancy_history(364)
f = forecast(y, 28, capacity=37, level=0.8)
print("chosen:", f["model"])
for m, b in f["backtest"].items():
    print(f"  {m:<15} MAE {b['mae']:.3f} RMSE {b['rmse']:.3f} bias {b['bias']:+.3f} MASE {b['mase_vs_seasonal_naive']:.3f} (n={b['n']})")
print("next 7 days:", np.round(f["forecast"][:7], 1), "\n80% lower:", np.round(f["lower"][:7], 1), "\n80% upper:", np.round(f["upper"][:7], 1))
print(f["warnings"], "|", f["note"])
```

*Verified output (executed at build, 0.46s):*

```text
chosen: holt_winters
  seasonal_naive  MAE 1.833 RMSE 2.717 bias +0.262 MASE 1.000 (n=84)
  holt_winters    MAE 1.488 RMSE 1.951 bias +0.303 MASE 0.812 (n=84)
next 7 days: [32.9 33.8 33.5 33.1 37.  37.  37. ] 
80% lower: [31.1 32.  31.7 31.3 37.  37.  37. ] 
80% upper: [35.5 36.3 36.  35.7 37.  37.  37. ]
['forecast is of *constrained* demand (capped at capacity); unconstrained demand may be higher'] | intervals from backtest residuals, not model confidence
```

The **pickup model** forecasts final rooms for a stay date as the rooms on the books at lead L plus the average
pickup from lead L seen on past dates. Its classic failure is **leakage**: training on rows that contain bookings
made after the forecast's as-of date. That shows up as excellent backtests and poor live forecasts, so the SDK
refuses such rows.

```python
from quflow_hospitality.revenue import pickup_forecast, psi
hist = [{"stay_date": f"2026-12-{i:02d}", "lead": 14, "on_books": 18 + i % 6, "final": 30 + i % 5, "booking_cutoff": "2026-12-31"} for i in range(1, 21)]
pf = pickup_forecast(hist, {"2027-02-10": 21, "2027-02-11": 26}, 14, as_of="2027-01-27", capacity=37)
for k, v in pf.items():
    print(" ", k, {a: (round(b, 2) if isinstance(b, float) else b) for a, b in v.items()})
try:
    pickup_forecast(hist + [{**hist[0], "booking_cutoff": "2027-02-05"}], {}, 14, as_of="2027-01-27")
except Exception as e:
    print("refused:", e)
rng = np.random.default_rng(0)
print("PSI first half-year vs next quarter:", round(psi(y[:180], y[180:270]), 3), "| after an extra 6-room shift:", round(psi(y[:180], y[180:270] + 6), 3))
```

*Verified output (executed at build, 0.00s):*

```text
  2027-02-10 {'forecast': 32.6, 'lower': 29.4, 'upper': 35.8, 'unconstrained': 32.6, 'sold_out_risk': False}
  2027-02-11 {'forecast': 37, 'lower': 34.4, 'upper': 37, 'unconstrained': 37.6, 'sold_out_risk': True}
  _model {'mean_pickup': 11.6, 'sd': 2.5, 'observations': 20, 'lead': 14, 'capacity': 37, 'note': 'the lower bound never falls below rooms already on the books'}
refused: 1 training rows contain bookings made after the as-of date 2027-01-27 (leakage)
PSI first half-year vs next quarter: 0.494 | after an extra 6-room shift: 6.776
```

For 11 February, 26 rooms on the books plus the usual 11.6 pickup would give 37.6 rooms, more than the hotel has. The
forecast is capped at 37 and the date flagged as a **sold-out risk**. The unconstrained 37.6 is kept, because
unconstrained demand is what pricing needs to know: this date can carry a higher rate.

The PSI of 0.49 between the first half-year and the next quarter is **real drift**, not noise. The demo occupancy has
an upward trend, so recent values sit higher than the reference period. PSI above 0.25 says the model's training data
no longer describes the present. Re-estimate, or model the trend explicitly.

**Labs:** use case 12 (labs 551–600) builds KPI denominators, booking metrics, backtests, intervals, pickup and drift.

---

## Chapter 13 — Pricing and inventory control

### 13.1 Elasticity, and why observational estimates mislead

With constant elasticity ε, demand is q = A·p^ε. A log–log regression ln q = a + ε ln p (+ weekday controls)
estimates ε. In a hotel, **prices respond to demand**: managers raise rates on busy days. High prices and high
demand then appear together, the regression mistakes that for weak (or even positive) price sensitivity, and the
estimate is biased towards zero. A causal estimate needs price *experiments* (§7.5).

```python
from quflow_hospitality.revenue import estimate_elasticity, optimal_price
rng = np.random.default_rng(1)
p = rng.uniform(9000, 18000, 300)                                      # randomised test prices
q = 4e8 * p ** -1.6 * rng.lognormal(0, 0.08, 300)
print("randomised prices:", {k: (round(v, 3) if isinstance(v, float) else v) for k, v in estimate_elasticity(p, q).items() if k != "caveat"})
busy = rng.lognormal(0, 0.35, 300)                                     # demand shocks the manager can see
p2 = 13000 * busy ** 0.7                                               # ...and prices react to them
q2 = 4e8 * busy * p2 ** -1.6 * rng.lognormal(0, 0.08, 300)
e2 = estimate_elasticity(p2, q2)
print("prices set in response to demand:", round(e2["elasticity"], 3), "| true -1.6 |", e2["caveat"][:90], "...")
```

*Verified output (executed at build, 0.00s):*

```text
randomised prices: {'elasticity': -1.588, 'std_error': 0.023, 'ci95': (-1.6326492039955476, -1.5439577099160198), 'needs_experiment': True}
prices set in response to demand: -0.175 | true -1.6 | observational estimate: if prices were set in response to demand, the elasticity is biased ...
```

With constant elasticity ε < −1 and unit variable cost c, profit (p − c)·A·p^ε is maximised at:

  p* = c·ε / (1 + ε)

Capacity C adds p ≥ (A/C)^{−1/ε}, the price at which demand fits the rooms. Rate floors and ceilings clip the result.
The binding reason is reported.

```python
for A, cap in ((4e8, 37), (4e8, 80), (9e8, 37)):
    print(optimal_price(A, -1.6, unit_cost=3500, capacity=cap, floor=8000, ceiling=30000))
```

*Verified output (executed at build, 0.00s):*

```text
{'price': 24897.825399049692, 'expected_rooms': 36.99999999999997, 'expected_profit': 791719.5397648381, 'unconstrained_price': 9333.333333333332, 'capacity_price': 24897.825399049692, 'binding': ['capacity: demand at the unconstrained price would exceed rooms'], 'status': 'proposal'}
{'price': 15376.456101806878, 'expected_rooms': 79.99999999999993, 'expected_profit': 950116.4881445494, 'unconstrained_price': 9333.333333333332, 'capacity_price': 15376.456101806878, 'binding': ['capacity: demand at the unconstrained price would exceed rooms'], 'status': 'proposal'}
{'price': 30000, 'expected_rooms': 37, 'expected_profit': 980500, 'unconstrained_price': 9333.333333333332, 'capacity_price': 41330.95981347561, 'binding': ['capacity: demand at the unconstrained price would exceed rooms', 'rate ceiling'], 'status': 'proposal'}
```

With ε = −1.6 and a variable cost of 3,500, the unconstrained optimum is 3,500 × 1.6/0.6 ≈ 9,333. At that price demand
would far exceed 37 rooms, so **capacity binds**: the right price is the one at which demand just fills the hotel
(about 24,900). With 80 rooms the same market supports a fill price of about 15,400. When demand is so strong
(A = 9×10⁸) that even the 30,000 ceiling sells out, the ceiling binds. That is the signal that the ceiling, not the
market, is limiting revenue.

### 13.2 Protecting rooms for higher-paying demand: Littlewood and EMSR-b

Two fare classes share a capacity. Accept a low-fare request only while P(high-fare demand > y) < r_low/r_high,
where y is the number of rooms still protected for the high fare. This is **Littlewood's rule**:

  y* = F_H⁻¹(1 − r_L / r_H)

For more classes, **EMSR-b** aggregates all higher classes into one, with a demand-weighted average fare and
summed means and variances.

```python
from quflow_hospitality.revenue import littlewood, emsr_b
print("Littlewood: protect", round(littlewood(18000, 11000, mu_high=14, sd_high=4), 2), "rooms for the 18,000 rate")
print(emsr_b([18000, 14000, 11000, 8500], mu=[8, 12, 15, 20], sd=[3, 4, 5, 6], capacity=37))
```

*Verified output (executed at build, 0.00s):*

```text
Littlewood: protect 12.87 rooms for the 18,000 rate
{'protection_levels': [5.705870978640839, 17.303961803374502, 32.77129944924505], 'booking_limits': [37, 31, 20, 4]}
```

### 13.3 Exact capacity control by dynamic programming

With at most one request per period, fare class j arriving with probability λⱼ, and x rooms left:

  V_t(x) = Σⱼ λⱼ·max(rⱼ + V_{t−1}(x−1), V_{t−1}(x)) + (1 − Σλⱼ)·V_{t−1}(x)

Accept class j exactly when rⱼ ≥ V_{t−1}(x) − V_{t−1}(x−1), the **bid price** of the last room.

```python
from quflow_hospitality.revenue import dp_capacity_control
dp = dp_capacity_control(capacity=10, periods=40, fares=[18000, 11000, 8500], arrival_probs=[0.08, 0.2, 0.3])
print("expected revenue", round(dp["value"]), "| bid price by rooms left (1..10):", [round(b) for b in dp["bid_prices_at_start"]])
acc = dp["accept"][0]
print("at the start, accept classes with x rooms left:", {x: [j for j in range(3) if acc[x][j]] for x in (1, 3, 6, 10)})
```

*Verified output (executed at build, 0.00s):*

```text
expected revenue 127808 | bid price by rooms left (1..10): [17645, 16500, 14730, 12999, 11809, 11214, 11005, 10892, 10674, 10339]
at the start, accept classes with x rooms left: {1: [0], 3: [0], 6: [0], 10: [0, 1]}
```

The bid price falls as rooms remain: the last room is worth 17,645 (almost the top fare), the tenth about 10,339. With
40 periods to go:
- the 8,500 fare is never worth accepting;
- the 11,000 fare is accepted only while all 10 rooms remain.

Rooms are protected for the 18,000 demand that is still expected to arrive.

### 13.4 Multi-night stays: LP bid prices

A 3-night stay uses three nights of capacity. The deterministic LP is:

  max Σ r_k y_k  s.t.  Σ_{k uses night n} y_k ≤ C_n,  0 ≤ y_k ≤ D_k

Its capacity **duals** are bid prices: accept product k only if its rate is at least the sum of the bid prices of the
nights it uses. The LP value is an upper bound on expected revenue, because it ignores randomness.

```python
from quflow_hospitality.revenue import network_bid_prices
prods = [{"id": "Fri-1n", "nights": ["Fri"], "rate": 16000, "demand": 30}, {"id": "Sat-1n", "nights": ["Sat"], "rate": 17000, "demand": 30},
         {"id": "FriSat-2n", "nights": ["Fri", "Sat"], "rate": 30000, "demand": 15}, {"id": "ThuFriSat-3n", "nights": ["Thu", "Fri", "Sat"], "rate": 40000, "demand": 8},
         {"id": "Thu-1n", "nights": ["Thu"], "rate": 11000, "demand": 20}]
nb = network_bid_prices({"Thu": 37, "Fri": 37, "Sat": 37}, prods)
print("bid prices:", nb["bid_prices"], "| revenue bound", nb["revenue_bound"])
for r in nb["products"]:
    print("  ", r)
```

*Verified output (executed at build, 0.01s):*

```text
bid prices: {'Thu': 0.0, 'Fri': 16000.0, 'Sat': 17000.0} | revenue bound 1497000.0
   {'product': 'Fri-1n', 'rate': 16000, 'displacement_cost': 16000.0, 'accept': True, 'allocation': 29.0}
   {'product': 'Sat-1n', 'rate': 17000, 'displacement_cost': 17000.0, 'accept': True, 'allocation': 29.0}
   {'product': 'FriSat-2n', 'rate': 30000, 'displacement_cost': 33000.0, 'accept': False, 'allocation': 0.0}
   {'product': 'ThuFriSat-3n', 'rate': 40000, 'displacement_cost': 33000.0, 'accept': True, 'allocation': 8.0}
   {'product': 'Thu-1n', 'rate': 11000, 'displacement_cost': 0.0, 'accept': True, 'allocation': 20.0}
```

Thursday has spare rooms, so its bid price is 0. Friday and Saturday are scarce, so their bid prices equal the
single-night rates that would otherwise fill them:
- **Fri+Sat for 30,000 is rejected**, because it displaces 16,000 + 17,000 = 33,000 of single nights;
- **Thu–Sat for 40,000 is accepted**, because Thursday is free and the two scarce nights cost 33,000.

A length-of-stay rule written as "always prefer longer stays" would get the first case wrong.

**Labs:** use case 13 (labs 601–650) builds elasticity under randomised versus reactive pricing, constrained optimal
prices, Littlewood and EMSR-b, the DP and LP bid prices.

---

## Chapter 14 — Profitability, group business and decision workflows

### 14.1 Revenue is not profit

Expected contribution of a booking =
- rate × nights − discount;
- − channel commission − payment fee;
- − variable cost per occupied night (housekeeping, amenities, laundry, energy) − included F&B;
- − acquisition cost;
- adjusted for the cancellation probability (with what a deposit or a resale recovers);
- + ancillary margin.

```python
from quflow_hospitality.revenue import Booking, compare
rows = compare([Booking("OTA_14k", 14000, 3, "ota", commission_rate=0.18, payment_fee_rate=0.025, variable_cost_per_night=2600, cancel_prob=0.22, cancel_recovery=0.0),
                Booking("Direct_12.5k", 12500, 3, "direct", payment_fee_rate=0.025, variable_cost_per_night=2600, acquisition_cost=600, cancel_prob=0.08, cancel_recovery=0.3,
                        ancillary_margin=3500),
                Booking("Wholesale_9.8k", 9800, 3, "wholesale", commission_rate=0.0, variable_cost_per_night=2600, fnb_cost=2700, cancel_prob=0.05)])
for r in rows:
    print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in r.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'booking': 'Direct_12.5k', 'gross_revenue': 37500.0, 'commission': 0.0, 'payment_fee': 937.5, 'variable_cost': 7800.0, 'contribution_if_stays': 32262.5, 'expected_contribution': 29981.5, 'margin': 0.8, 'rank_by_revenue': 2, 'rank_by_contribution': 1}
{'booking': 'OTA_14k', 'gross_revenue': 42000.0, 'commission': 7560.0, 'payment_fee': 1050.0, 'variable_cost': 7800.0, 'contribution_if_stays': 25590.0, 'expected_contribution': 19960.2, 'margin': 0.475, 'rank_by_revenue': 1, 'rank_by_contribution': 2}
{'booking': 'Wholesale_9.8k', 'gross_revenue': 29400.0, 'commission': 0.0, 'payment_fee': 0.0, 'variable_cost': 10500, 'contribution_if_stays': 18900.0, 'expected_contribution': 17955.0, 'margin': 0.611, 'rank_by_revenue': 3, 'rank_by_contribution': 3}
```

### 14.2 Should we take the group? Displacement

A block of k rooms displaces transient demand only on nights when transient demand would have filled more than C − k
rooms. With transient demand D ~ N(μ, σ):

  E[min(D, c)] = μ − σ·L((c − μ)/σ),  L(z) = φ(z) − z(1 − Φ(z))  (the standard normal loss function)

The expected displaced rooms are E[min(D, C)] − E[min(D, C − k)]. The group is worth more than its displacement only
when its contribution (rooms × (rate − cost) + F&B margin − setup, reduced for attrition and cancellation) exceeds the
lost transient contribution.

```python
from quflow_hospitality.revenue import group_displacement
for label, mu in (("shoulder season", 20), ("peak week", 34)):
    g = group_displacement(37, [{"mu": mu, "sd": 5, "transient_rate": 15500}] * 3, block=15, group_rate=10500, group_cost_per_room=2600,
                           transient_cost_per_room=2600, fnb_margin=380000, setup_cost=60000, attrition=0.1, cancel_prob=0.05)
    print(f"{label}: displaced {sum(n['expected_displaced_rooms'] for n in g['nights']):.1f} room-nights worth {g['displaced_transient_contribution']:,.0f} | "
          f"group {g['group_contribution']:,.0f} | net {g['net_benefit']:,.0f} -> {g['recommend']} | break-even group rate {g['break_even_group_rate']:,.0f}")
```

*Verified output (executed at build, 0.01s):*

```text
shoulder season: displaced 3.5 room-nights worth 44,573 | group 604,952 | net 560,379 -> accept | break-even group rate -4,065
peak week: displaced 33.5 room-nights worth 432,288 | group 604,952 | net 172,664 -> accept | break-even group rate 6,012
```

In the shoulder season the hotel would sell only about 20 of 37 rooms. A 15-room block displaces just 3.5 transient
room-nights, and the break-even group rate is *negative*: the F&B margin alone (380,000) covers the displacement and
setup, so any positive room rate adds value. In the peak week the same block displaces 33.5 room-nights worth
432,000. It is still acceptable at 10,500, but the break-even rate rises to about 6,000 and the margin of safety
shrinks. A block that also asked for a lower rate, or more rooms, could flip the decision.

### 14.3 Research, recommendation, controlled execution

§7.8 defines three modes:
- in **research** mode the desk analyses only;
- in **recommendation** mode it proposes rates inside the configured floors and ceilings;
- **controlled execution** pushes an *approved* change through an *authorised, tested* integration, respecting
  parity clauses.

Nothing is executed by default. Recommendations and executed changes are kept apart, and every step is audited.

```python
from quflow_hospitality.revenue import RevenueDesk, RateRecommendation
desk = RevenueDesk("controlled_execution", {"deluxe": 9000}, {"deluxe": 26000}, parity_channels={"ota": 0.0},
                   integrations={"booking_engine": lambda r: "BE-55102"})
rec = desk.recommend(RateRecommendation("hotel_001", "deluxe", "2027-02-14", 15500, 19500, "pickup 40% ahead of last year; event in town"))
steps = []
for action in (lambda: desk.execute(rec.id, "booking_engine"), lambda: desk.approve(rec.id, "intern", "analyst"),
               lambda: desk.approve(rec.id, "R. Wanjiru", "revenue_manager"), lambda: desk.execute(rec.id, "ota", 17000),
               lambda: desk.execute(rec.id, "gds"), lambda: desk.execute(rec.id, "booking_engine")):
    try:
        out = action(); steps.append(("ok", out if isinstance(out, dict) else out.status))
    except Exception as e:
        steps.append((type(e).__name__, str(e)[:70]))
for s in steps:
    print("  ", s)
print("view:", {k: len(v) for k, v in desk.view().items()}, "| audit chain valid:", desk.audit.verify())
```

*Verified output (executed at build, 0.00s):*

```text
   ('GovernanceError', 'only approved recommendations can be executed')
   ('GovernanceError', 'role analyst may not approve rate changes')
   ('ok', 'APPROVED')
   ('GovernanceError', 'ota rate 17000 breaches the parity clause')
   ('IntegrationNotAvailable', "no authorised, tested integration for channel 'gds'")
   ('ok', {'recommendation': '60eec8e793', 'channel': 'booking_engine', 'rate': 19500, 'external_ref': 'BE-55102', 'approved_by': 'R. Wanjiru'})
view: {'recommended': 0, 'executed': 1} | audit chain valid: True
```

**Labs:** use case 14 (labs 651–700) builds contribution rankings, displacement, break-even group rates and the
three-mode desk.

---

# Part 6 — Tourism supply chain and destination operations (§8)

## Chapter 15 — Requirements and inventory policy

### 15.1 From demand to requirements

Every item has property-specific consumption rates per **driver**: occupied room-nights, guest-nights, breakfast
covers, banquet covers, tour departures. Then:

  gross requirement = Σ_driver rate × forecast(driver) × (1 + waste)

  net requirement = max(0, gross − on hand − on order)

§8.3 insists that rates are **not** universal. A safari camp's water per guest is not a city hotel's.

```python
from quflow_hospitality.supply_chain import requirements, eoq, safety_stock, newsvendor, fefo, plan_replenishment, stockout_risk
rates = {"eggs": {"breakfast_covers": 1.6}, "fresh_milk_l": {"breakfast_covers": 0.25, "banquet_covers": 0.05},
         "linen_sets": {"departures": 1.0, "stayovers": 0.5}, "amenity_kits": {"guest_nights": 1.0}, "diesel_l": {"transfer_km": 0.12}}
drivers = {"breakfast_covers": 1900, "banquet_covers": 400, "departures": 540, "stayovers": 760, "guest_nights": 2400, "transfer_km": 3100}
req = requirements(rates, drivers, on_hand={"eggs": 1200, "linen_sets": 600, "amenity_kits": 900}, on_order={"eggs": 600},
                   waste={"eggs": 0.04, "fresh_milk_l": 0.08})
for item, r in req.items():
    print(f"  {item:<13} gross {r['gross']:>8.1f}  on hand {r['on_hand']:>6.0f}  on order {r['on_order']:>5.0f}  net {r['net']:>8.1f}")
```

*Verified output (executed at build, 0.00s):*

```text
  eggs          gross   3161.6  on hand   1200  on order   600  net   1361.6
  fresh_milk_l  gross    534.6  on hand      0  on order     0  net    534.6
  linen_sets    gross    920.0  on hand    600  on order     0  net    320.0
  amenity_kits  gross   2400.0  on hand    900  on order     0  net   1500.0
  diesel_l      gross    372.0  on hand      0  on order     0  net    372.0
```

### 15.2 Policies and their assumptions

| Policy | Formula | Valid when |
|---|---|---|
| EOQ | Q* = √(2DK/h) | demand steady, no quantity discounts, the item keeps longer than Q*/D |
| Safety stock | SS = z·√(L·σ_d² + d̄²·σ_L²); reorder point = d̄L + SS | lead time *and* demand are uncertain |
| Newsvendor (perishables) | q* = F⁻¹(c_u/(c_u + c_o)) | one selling window, over- and under-stock costs known |
| FEFO | issue first-expiring stock first; expired stock is never issued | always, for dated items |

```python
e = eoq(annual_demand=18000, order_cost=900, holding_cost_per_unit_year=6.0, shelf_life_days=21, demand_cv=0.35)
print("EOQ:", {k: (round(v, 1) if isinstance(v, float) else v) for k, v in e.items()})
ss = safety_stock(mean_daily=60, sd_daily=12, lead_days=3, sd_lead_days=1.0, service_level=0.95)
print("safety stock:", {k: round(v, 2) for k, v in ss.items()})
print("newsvendor (bread rolls):", {k: round(v, 3) for k, v in newsvendor(mean=220, sd=35, unit_cost=25, price_or_shortage_cost=90, salvage=5).items()})
print(fefo([{"id": "B1", "qty": 40, "expiry": "2027-03-04"}, {"id": "B0", "qty": 15, "expiry": "2027-02-27"}, {"id": "B2", "qty": 60, "expiry": "2027-03-02"}],
           75, "2027-03-01"))
```

*Verified output (executed at build, 0.00s):*

```text
EOQ: {'order_quantity': 1035.6, 'orders_per_year': 17.4, 'cycle_days': 21.0, 'annual_cost': 18749.7, 'warnings': ['demand is volatile (CV 0.35); EOQ assumes steady demand', 'EOQ covers 47 days but the item keeps 21; order quantity capped']}
safety stock: {'z': 1.64, 'sigma_lead_time_demand': 63.5, 'safety_stock': 104.44, 'reorder_point': 284.44, 'ignoring_lead_time_risk': 34.19}
newsvendor (bread rolls): {'critical_ratio': 0.765, 'order': 245.253, 'expected_shortage': 4.821, 'expected_waste': 30.074, 'fill_rate': 0.978}
{'picks': [{'batch': 'B2', 'qty': 60, 'expiry': '2027-03-02'}, {'batch': 'B1', 'qty': 15, 'expiry': '2027-03-04'}], 'shortfall': 0.0, 'expired_batches': ['B0']}
```

Reading the results:
- **EOQ** would order 47 days of an item that keeps 21, so the SDK caps the order at the shelf life and says why. It
  also warns that a demand CV of 0.35 strains EOQ's steady-demand assumption.
- **Safety stock** is 104 units with lead-time uncertainty included. Ignoring a one-day standard deviation in lead time
  would have given 34, a third of what is needed. The lead-time term d̄²σ_L² dominates.
- **Bread rolls:** running out costs 65 and wasting costs 20, so the newsvendor orders above the mean (245 against 220)
  and accepts about 30 rolls of expected waste.
- **FEFO** issues the batch expiring on 2 March before the one expiring on 4 March, and never touches the one that
  expired on 27 February.

### 15.3 A replenishment plan that respects MOQ, storage, lead time and shelf life

The lot-sizing MILP over the horizon has:
- an order quantity q_t, with a binary trigger o_t and the minimum order q_t ≥ MOQ·o_t;
- arrival after the lead time L;
- the inventory balance I_t = I_{t−1} + q_{t−L} − d_t + short_t;
- storage I_t ≤ S;
- shelf life: I_t ≤ demand of the next *shelf-life* periods, so nothing is bought only to expire;
- a penalised shortage, so stock-outs are reported rather than hidden.

The objective minimises purchase, ordering, holding and shortage costs.

```python
import numpy as np
from quflow_hospitality import demo
occ = demo.occupancy_history(210)[-14:]
milk = [float(x) for x in np.round(occ * 1.8 * 0.8 * 0.25)]
opening = milk[0] + milk[1] + 5
plan = plan_replenishment(milk, opening, unit_cost=1.2, order_cost=15, holding_cost=0.05, shortage_cost=6, lead_time=2, moq=40, storage=200, shelf_life=3)
naive = plan_replenishment(milk, opening, unit_cost=1.2, order_cost=15, holding_cost=0.05, shortage_cost=6, lead_time=2, moq=40, storage=200)
print("daily milk demand (L):", milk)
print("with shelf life:   ", plan["status"], "orders", plan["orders"], "cost", plan["total_cost"])
print("ignoring shelf life:", naive["status"], "orders", naive["orders"], "cost", naive["total_cost"])
print("litres held beyond 3 days' demand (would spoil):", [round(max(0, i - sum(milk[t + 1:t + 4])), 1) for t, i in enumerate(naive["inventory"])])
print("stock-out risk if we hold", opening, "L through a 2-day lead time:", stockout_risk(opening, float(np.mean(milk)), float(np.std(milk)), 2, 0.5))
```

*Verified output (executed at build, 0.32s):*

```text
daily milk demand (L): [11.0, 11.0, 12.0, 12.0, 13.0, 13.0, 13.0, 12.0, 13.0, 12.0, 12.0, 13.0, 13.0, 13.0]
with shelf life:    OPTIMAL orders [45.0, 0.0, 0.0, 0.0, 50.0, 0.0, 0.0, 0.0, 51.0, 0.0, 0.0, 0.0, 0.0, 0.0] cost 232.70000000000002
ignoring shelf life: OPTIMAL orders [70.0, 0.0, 0.0, 0.0, 0.0, 0.0, 76.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0] cost 225.30000000000004
litres held beyond 3 days' demand (would spoil): [0, 0, 25.0, 12.0, 0, 0, 0, 0, 26.0, 13.0, 0, 0, 0, 0]
stock-out risk if we hold 27.0 L through a 2-day lead time: {'p_stockout_before_delivery': 0.35925, 'expected_shortfall': 1.5337505691392521}
```

The plan that ignores shelf life is **cheaper on paper** (225 against 233), because it orders twice instead of three
times. But it holds up to 26 litres beyond what can be used in three days. That milk spoils. The waste-aware plan pays
7.40 more in ordering costs and wastes nothing. Opening stock of 27 litres for a 2-day lead time carries a 36% chance
of running out before the first delivery. That is a reason to raise the opening order or shorten the lead time.

**Labs:** use case 15 (labs 701–750) builds requirements, EOQ with validity checks, safety stock, the newsvendor
quantity, FEFO and the lot-sizing MILP.

---

## Chapter 16 — Suppliers and logistics

### 16.1 Qualify first, then rank, then allocate

§8.5 says: do not pick the cheapest supplier if its quality or reliability is inferior. The SDK separates three steps.

**Qualification (hard).** A supplier must meet the minimum quality and on-time reliability, hold a valid certification
or contract, and actually have the product. Rejected suppliers keep their reasons, however cheap they are.

**Ranking.** TOPSIS over the qualified set:
1. normalise each criterion by its vector norm and weight it;
2. find the ideal point (best on every criterion) and the anti-ideal;
3. compute closeness C = d⁻/(d⁺ + d⁻).

Price and lead time are costs; quality, reliability and capacity are benefits. Sustainability is used only if
*verified* for every supplier, and is never imputed.

**Allocation (MILP).** Minimise expected cost Σ (price + (1 − reliability) × shortfall penalty) × q, subject to
capacity, MOQ, a maximum share per supplier (diversification) and an optional local-sourcing goal.

```python
from quflow_hospitality.supply_chain import Supplier, qualify, topsis, allocate_volume
sup = [Supplier("CheapCo", 78, 5.5, 0.71, 1, 2000), Supplier("FarmCoop", 96, 8.6, 0.93, 1, 700, moq=150, local=True),
       Supplier("CityWholesale", 101, 8.9, 0.97, 2, 1500), Supplier("RegionalFresh", 109, 9.2, 0.98, 2, 900),
       Supplier("Uncertified", 70, 8.0, 0.95, 1, 1000, certified=False)]
q = qualify(sup, min_quality=7, min_reliability=0.9)
print("rejected:", q["rejected"])
for r in topsis(q["qualified"], {"price": 0.35, "quality": 0.25, "reliability": 0.3, "lead_days": 0.1}):
    print("  ", {k: (round(v, 3) if isinstance(v, float) else v) for k, v in r.items()})
a = allocate_volume(q["qualified"], 1600, shortfall_penalty=220, max_share=0.6, min_local_share=0.25)
print("allocation:", {k: round(v) for k, v in a["allocation"].items()}, "| purchase", round(a["purchase_cost"]), "| expected cost", round(a["expected_cost"]),
      "| expected short units", round(a["expected_shortfall_units"], 1))
```

*Verified output (executed at build, 0.05s):*

```text
rejected: {'CheapCo': ['quality 5.5 < 7', 'reliability 71% < 90%'], 'Uncertified': ['no valid certification / contract']}
   {'supplier': 'FarmCoop', 'closeness': 0.76, 'd_ideal': 0.013, 'd_anti': 0.042, 'price': 96}
   {'supplier': 'CityWholesale', 'closeness': 0.339, 'd_ideal': 0.035, 'd_anti': 0.018, 'price': 101}
   {'supplier': 'RegionalFresh', 'closeness': 0.24, 'd_ideal': 0.042, 'd_anti': 0.013, 'price': 109}
allocation: {'FarmCoop': 640, 'CityWholesale': 960} | purchase 158400 | expected cost 174592 | expected short units 73.6
```

CheapCo is the cheapest at 78, but fails on both quality (5.5) and reliability (71%), so it is out *with reasons*.
TOPSIS ranks FarmCoop first: cheapest of the qualified, local and quick. The allocation nevertheless gives the larger
share to CityWholesale, and the two methods answer different questions.
- **Allocation uses reliability-adjusted cost.** FarmCoop's 7% shortfall rate at a 220 penalty makes its expected unit
  cost 96 + 0.07 × 220 = 111.4, against 101 + 0.03 × 220 = 107.6 for CityWholesale.
- CityWholesale gets the maximum 60% share (960). FarmCoop takes the rest (640), well above the 25% local floor.

A ranking helps a buyer shortlist. An allocation decides the volumes under the contracts.

### 16.2 Deliveries, laundry and shuttles on the shared router

The supply chain reuses the VRPTW of Chapter 9 through `plan_runs`, so the SDK has one routing engine (§17.3).

```python
from quflow_hospitality.supply_chain import plan_runs
rng = np.random.default_rng(8)
pts = rng.uniform(0, 1, (8, 2)); T = np.linalg.norm(pts[:, None] - pts[None], axis=2) * 1.5
stops = [{"id": n, "load": l, "window": w, "service_h": 0.3} for n, l, w in
         [("lodge_A", 4, (0, 3)), ("lodge_B", 3, (1, 5)), ("camp_C", 5, (0, 6)), ("hotel_D", 2, (2, 4)),
          ("hotel_E", 4, (0, 8)), ("lodge_F", 3, (3, 8)), ("camp_G", 2, (0, 8))]]
runs = plan_runs(stops, {"window": (0, 9)}, T, vehicles=2, capacity=12, cost_per_hour=1800, fuel_cost_per_hour=1100)
print(runs["status"], "| total cost", round(runs["total_cost"]), "| independent check", runs["independent_check"])
for r in runs["routes"]:
    print("  ", r["stops"], "load", r["load"])
```

*Verified output (executed at build, 12.45s):*

```text
OPTIMAL | total cost 16402 | independent check []
   ['DEPOT', 'hotel_D', 'camp_C', 'lodge_B', 'camp_G', 'DEPOT'] load 12
   ['DEPOT', 'lodge_A', 'hotel_E', 'lodge_F', 'DEPOT'] load 11
```

**Labs:** use case 16 (labs 751–800) builds qualification, TOPSIS, the allocation MILP and delivery routing.

---

## Chapter 17 — Destination capacity, sustainability indicators and resilience

### 17.1 Where a destination breaks first

For each day, stress = demand / capacity for beds, park slots, guides, water, energy and waste. The **bottleneck** is
the largest ratio, and a stress above 1 means the day cannot be served as planned.

```python
from quflow_hospitality.supply_chain import capacity_stress, redistribute, indicators, resilience
days = [{"date": f"2027-08-{d:02d}", "visitors": v} for d, v in zip(range(1, 8), [2600, 2900, 3400, 3900, 4200, 3600, 2800])]
st = capacity_stress(days, {"beds": 4000, "park_slots": 2000, "guides": 120, "water_m3": 1300},
                     {"beds": 1, "park_slots": 0.55, "guides": 1 / 30, "water_m3": 0.3})
for s in st:
    print(f"  {s['date']} {s['visitors']:>5} visitors | bottleneck {s['bottleneck']:<10} stress {s['max_stress']:.2f} | servable {s['servable']}")
```

*Verified output (executed at build, 0.00s):*

```text
  2027-08-01  2600 visitors | bottleneck guides     stress 0.72 | servable True
  2027-08-02  2900 visitors | bottleneck guides     stress 0.81 | servable True
  2027-08-03  3400 visitors | bottleneck guides     stress 0.94 | servable True
  2027-08-04  3900 visitors | bottleneck guides     stress 1.08 | servable False
  2027-08-05  4200 visitors | bottleneck guides     stress 1.17 | servable False
  2027-08-06  3600 visitors | bottleneck guides     stress 1.00 | servable True
  2027-08-07  2800 visitors | bottleneck guides     stress 0.78 | servable True
```

### 17.2 Spreading visitors: a minimax LP

Visitors go to sites in proportion to their preferences, which can be stretched up to a flexibility factor. The LP
chooses x_{d,s} to minimise the **highest** utilisation u:

  min u  s.t.  Σₛ x_{d,s} = V_d,  x_{d,s} ≤ pref_s·V_d·flex,  x_{d,s} ≤ u·cap_{d,s}

```python
rd = redistribute([d["visitors"] for d in days], [[1100, 800, 700]] * 7, [0.55, 0.25, 0.2], flex=1.6)
print(rd["status"], "| max utilisation", round(rd["max_utilisation"], 3), "vs naive", round(rd["naive_max_utilisation"], 3))
print(np.round(rd["plan"][3]), "on the peak day (capacity [1100, 800, 700])")
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL | max utilisation 1.615 vs naive 2.1
[1777.  992. 1131.] on the peak day (capacity [1100, 800, 700])
```

The minimax plan cuts the worst site's overload from 2.1× to 1.6× capacity. It cannot cure it: on the peak days
visitors exceed the three sites' combined 2,600 places. The stress table already said the guides run out first, on 4
and 5 August. The honest outputs are therefore a **visitor cap**, more guides and time-slotted park entry. A better
spread alone will not do it.

### 17.3 Sustainability indicators with stated methods

§8.8 allows only indicators with documented methods and reliable inputs. Missing data gives *not computed, because
…*, never a guess. Emissions need a **sourced** factor. No composite "sustainable" label is produced.

```python
ind = indicators({"food_waste_kg": 310, "covers": 4200, "water_m3": 1850, "guest_nights": 2400, "energy_kwh": None, "vehicle_km": 9600,
                  "local_spend": 2.1e6, "total_spend": 6.4e6, "hhi": 0.22}, factors={"vehicle": (0.27, "")})
for k, v in ind.items():
    print("  ", k, v)
```

*Verified output (executed at build, 0.00s):*

```text
   food_waste_per_cover {'value': 0.07380952380952381, 'method': 'kg food waste (weighed) / covers served'}
   water_per_guest_night {'value': 0.7708333333333334, 'method': 'm³ metered water / guest-nights'}
   energy_per_guest_night {'value': None, 'reason': "missing ['energy_kwh']", 'method': 'kWh metered energy / guest-nights'}
   local_procurement_share {'value': 0.328125, 'method': "spend with local suppliers / total spend (documented 'local' rule)"}
   supplier_diversity {'value': 4.545454545454546, 'method': '1 / HHI of supplier spend shares'}
   transport_emissions {'value': None, 'reason': 'no sourced emission factor supplied', 'method': 'Σ vehicle-km × emission factor (kg CO₂e/km, sourced)'}
   _note indicators describe measured performance; no composite 'sustainable' label is produced
```

### 17.4 Resilience: what if a supplier fails, a road closes or demand spikes?

```python
base = [Supplier("FarmCoop", 96, 8.6, 0.93, 1, 700, local=True), Supplier("CityWholesale", 101, 8.9, 0.97, 2, 1500),
        Supplier("RegionalFresh", 109, 9.2, 0.98, 2, 900)]
res = resilience(base, 1600, 220, {"coop_fails": {"fail": ["FarmCoop"]}, "road_closed": {"extra_lead_days": {"FarmCoop": 2, "CityWholesale": 1}},
                                   "demand_spike": {"volume_factor": 1.6}, "spike_and_failure": {"fail": ["CityWholesale"], "volume_factor": 1.3}},
                 max_share=0.6)
for name, r in res.items():
    print(f"  {name:<18} {r['status']:<10} cost {r['cost'] if r['cost'] is None else round(r['cost'])} unmet {r.get('unmet_volume', 0)} "
          f"change {r.get('cost_change')} | {r.get('recovery_actions', '')}")
```

*Verified output (executed at build, 0.08s):*

```text
  baseline           OPTIMAL    cost 174592 unmet 0 change None | 
  coop_fails         OPTIMAL    cost 175872 unmet 0.0 change 1280.0 | ["activate standby contracts to replace ['FarmCoop']"]
  road_closed        OPTIMAL    cost 174592 unmet 0.0 change 0.0 | ['raise safety stock for the longer lead time until roads reopen']
  demand_spike       OPTIMAL    cost 280204 unmet 0.0 change 105612.0 | []
  spike_and_failure  OPTIMAL    cost 180040 unmet 480.0 change 5448.0 | ['secure 480 units from new or emergency suppliers, or adjust menus / service', "activate standby contracts to replace ['CityWholesale']"]
```

Read each scenario for what it changes:
- **Losing the co-op** costs only 1,280 more: the two wholesalers can absorb its volume.
- **A road closure** changes no cost at all. It changes *lead time*, so its recovery action is safety stock (Chapter
  15), not a different supplier.
- **A 60% demand spike** is servable, at 106,000 more.
- **A spike combined with losing CityWholesale** leaves 480 units unmet. The cost appears to rise by only 5,448 because
  the unmet volume is not bought at all. The 480 units, not the cost, are the headline, and the recovery actions say
  what to do about them.

**Labs:** use case 17 (labs 801–850) builds stress tests, the minimax LP, method-bound indicators and resilience
scenarios.

---

# Part 7 — Cross-module coordination, scenarios, governed ML and quantum research (§9.4, §10, §11, §18)

## Chapter 18 — Making the decisions work together

### 18.1 One forecast, every consequence

§25 names the central engineering challenge: the decisions must work *together*. `operational_plan` takes a day's
arrivals, departures and stayovers and runs them through the **same** functions the modules use:

| Consequence | Model |
|---|---|
| front-office staffing | Erlang C by hour |
| housekeeping hours | credits |
| room readiness | can the rostered attendants clean the check-out rooms between check-out (11:00) and check-in (14:00)? |
| breakfast and dinner covers | F&B staffing |
| linen, amenities, eggs and coffee | supply-chain requirements |
| transfer passengers and vehicle runs | transfer share |
| room revenue and contribution | revenue |

`propagate` compares a changed forecast with the baseline and reports deltas and alerts.

```python
from quflow_hospitality.coordination import DayForecast, PropertyProfile, operational_plan, propagate, validate_package
prop = PropertyProfile(rooms=200, attendants_rostered=15, variable_cost_per_room=2500)
base = [DayForecast(f"2027-05-0{d}", 60, 55, 80, adr=14000) for d in range(1, 4)]
group = [DayForecast("2027-05-01", 100, 55, 80, adr=13200), DayForecast("2027-05-02", 60, 55, 120, adr=13500),
         DayForecast("2027-05-03", 60, 95, 80, adr=14000)]
out = propagate(base, group, prop)
for d in out["deltas"]:
    print(d["date"], {k: (round(v, 1) if isinstance(v, float) else v) for k, v in d.items() if k not in ("date", "supplies", "alerts")})
    print("     supplies Δ", {k: round(v, 1) for k, v in d["supplies"].items()}, "| alerts", d["alerts"])
```

*Verified output (executed at build, 0.00s):*

```text
2027-05-01 {'occupied_rooms': 40, 'front_office_hours': 3.0, 'housekeeping_hours': 0.0, 'housekeeping_attendants': 0, 'rooms_not_ready_by_checkin': 0, 'breakfast_covers': 57.6, 'fnb_servers': 6, 'transfer_passengers': 21.6, 'vehicle_runs': 3, 'room_revenue': 416000, 'room_contribution': 316000}
     supplies Δ {'linen_sets': 0.0, 'amenity_kits': 72.0, 'eggs': 92.2, 'coffee_kg': 0.9} | alerts []
2027-05-02 {'occupied_rooms': 40, 'front_office_hours': 0.0, 'housekeeping_hours': 15.7, 'housekeeping_attendants': 2, 'rooms_not_ready_by_checkin': 0, 'breakfast_covers': 57.6, 'fnb_servers': 6, 'transfer_passengers': 0.0, 'vehicle_runs': 0, 'room_revenue': 470000, 'room_contribution': 370000}
     supplies Δ {'linen_sets': 20.0, 'amenity_kits': 72.0, 'eggs': 92.2, 'coffee_kg': 0.9} | alerts []
2027-05-03 {'occupied_rooms': 0, 'front_office_hours': 2.0, 'housekeeping_hours': 31.4, 'housekeeping_attendants': 4, 'rooms_not_ready_by_checkin': 3, 'breakfast_covers': 0.0, 'fnb_servers': 0, 'transfer_passengers': 0.0, 'vehicle_runs': 0, 'room_revenue': 0, 'room_contribution': 0}
     supplies Δ {'linen_sets': 40.0, 'amenity_kits': 0.0, 'eggs': 0.0, 'coffee_kg': 0.0} | alerts ['3 rooms will not be ready by check-in: add attendants or stagger arrivals']
```

A 40-room group arriving on 1 May and leaving on 3 May changes every department:
- **Day 1:** more check-ins raise front-office hours, breakfast covers, eggs and amenity kits, and transfer runs. Room
  revenue rises, at a lower ADR.
- **Day 2:** the group is in-house as stayovers, so housekeeping hours rise.
- **Day 3:** the group checks out. 95 departures between 11:00 and 14:00 exceed what 15 attendants can turn, so rooms
  will **not be ready** for arriving guests.

That alert reaches operations *before* the revenue manager signs the group contract. That is the point of §18.1.

### 18.2 Itinerary-to-capacity: no "feasible" package until it is validated

```python
comps = [{"service": "balloon_flight", "date": "2027-02-02", "start_h": 6.0, "end_h": 9.0, "opens_h": 5.5, "closes_h": 10},
         {"service": "game_drive", "date": "2027-02-02", "start_h": 9.5, "end_h": 13.0},
         {"service": "bush_dinner", "date": "2027-02-02", "start_h": 19.0, "end_h": 22.0}]
for caps in ({"balloon_flight": {"2027-02-02": 12}, "game_drive": {"2027-02-02": 6}},
             {"balloon_flight": {"2027-02-02": 12}, "game_drive": {"2027-02-02": 6}, "bush_dinner": {"2027-02-02": 20}},
             {"balloon_flight": {"2027-02-02": 3}, "game_drive": {"2027-02-02": 6}, "bush_dinner": {"2027-02-02": 20}}):
    v = validate_package(comps, caps, party=4)
    print(v["status"], "| issues", v["issues"], "| unverified", v["unverified"])
```

*Verified output (executed at build, 0.00s):*

```text
UNVERIFIED | issues [] | unverified ['bush_dinner on 2027-02-02: no capacity data from the supplier']
FEASIBLE | issues [] | unverified []
INFEASIBLE | issues ['balloon_flight on 2027-02-02: 3 places free for a party of 4'] | unverified []
```

A missing capacity answer from the bush-dinner supplier keeps the package **UNVERIFIED**, not "probably fine".

### 18.3 Scenarios bound to one input snapshot

Every scenario is named and justified, and it records the fingerprint of the inputs it ran on. Scenarios built on
different snapshots cannot be compared, because their differences would mix data changes with assumption changes.

```python
from quflow_hospitality.scenarios import ScenarioManager, STANDARD, compare
def runner(inputs, shocks):
    f = shocks.get("demand_factor", 1)
    days = [DayForecast(d["date"], round(d["arr"] * f), round(d["dep"] * f), round(d["stay"] * f), adr=inputs["adr"] * shocks.get("price_factor", 1))
            for d in inputs["days"]]
    plan = operational_plan(days, PropertyProfile(rooms=200, attendants_rostered=round(15 * shocks.get("staff_factor", 1))))
    return {"revenue": round(sum(x["room_revenue"] for x in plan)), "hk_hours": round(sum(x["housekeeping_hours"] for x in plan), 1),
            "not_ready": sum(x["rooms_not_ready_by_checkin"] for x in plan)}
inputs = {"adr": 14000, "days": [{"date": "2027-05-01", "arr": 70, "dep": 60, "stay": 90}, {"date": "2027-05-02", "arr": 65, "dep": 70, "stay": 85}]}
sm = ScenarioManager(inputs, runner)
for k in ("baseline", "peak_season", "staff_shortage", "alternative_pricing"):
    sm.add(k, STANDARD[k], f"standard {k.replace('_', ' ')} scenario")
for name, res in sm.run().items():
    print(f"  {name:<20} {STANDARD[name]} -> {res}")
try:
    compare(sm, ScenarioManager({**inputs, "adr": 15000}, runner))
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  baseline             {} -> {'revenue': 4340000, 'hk_hours': 170.6, 'not_ready': 11}
  peak_season          {'demand_factor': 1.25} -> {'revenue': 5418000, 'hk_hours': 213.3, 'not_ready': 42}
  staff_shortage       {'staff_factor': 0.8} -> {'revenue': 4340000, 'hk_hours': 170.6, 'not_ready': 35}
  alternative_pricing  {'price_factor': 1.08} -> {'revenue': 4687200, 'hk_hours': 170.6, 'not_ready': 11}
refused: these scenario sets were built on different input snapshots and are not comparable
```

The scenarios carry an operational warning that a revenue view alone would miss:
- Even the baseline leaves 11 rooms unready at check-in. These two days have 60–70 departures for 15 attendants.
- A peak season (+25% demand) raises revenue by a quarter but leaves 42 rooms unready.
- A 20% staff shortage, with no change in revenue, leaves 35 rooms unready.
- A rate rise of 8% adds revenue with no operational cost (in this model, which assumes demand does not respond to
  price; Chapter 13 explains why that assumption must be tested).

### 18.4 Governed ML: a calibrated cancellation model

Cancellation probabilities feed overbooking research (Chapter 8), so they must be **calibrated**: among bookings given
30%, about 30% should cancel. The model is a logistic regression on features known at booking time (lead time,
refundability, channel, nights), fitted by Newton/IRLS. It is judged by:
- **AUC** (ranking quality);
- the **Brier score** against the base-rate baseline;
- a **calibration table** and the expected calibration error (ECE).

Sensitive characteristics are refused as features.

```python
import numpy as np
from quflow_hospitality.ml import CancellationModel, evaluate_probabilities, ModelCard, Registry, workload_anomalies
rng = np.random.default_rng(0)
rows = [{"lead_days": int(rng.integers(0, 240)), "refundable": int(rng.integers(0, 2)), "ota": int(rng.integers(0, 2)), "nights": int(rng.integers(1, 6))}
        for _ in range(5000)]
true = lambda r: -2.6 + 0.011 * r["lead_days"] + 1.1 * r["refundable"] + 0.6 * r["ota"] - 0.05 * r["nights"]
y = [int(rng.random() < 1 / (1 + np.exp(-true(r)))) for r in rows]
m = CancellationModel(["lead_days", "refundable", "ota", "nights"]).fit(rows[:3500], y[:3500])
print("coefficients:", {k: round(v, 4) for k, v in m.coefficients().items()}, "(true 0.011, 1.1, 0.6, −0.05)")
ev = evaluate_probabilities(m.predict(rows[3500:]), y[3500:])
print(f"AUC {ev['auc']:.3f} | Brier {ev['brier']:.4f} vs base rate {ev['brier_baseline']:.4f} | ECE {ev['expected_calibration_error']:.4f}")
for r in ev["calibration"][:6]:
    print("  ", {k: (round(v, 3) if isinstance(v, float) else v) for k, v in r.items()})
try:
    CancellationModel(["lead_days", "nationality"])
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.08s):*

```text
coefficients: {'lead_days': 0.0106, 'refundable': 1.0931, 'ota': 0.597, 'nights': -0.0899} (true 0.011, 1.1, 0.6, −0.05)
AUC 0.750 | Brier 0.1903 vs base rate 0.2329 | ECE 0.0246
   {'bin': (0.0, 0.1), 'n': 69, 'predicted': 0.077, 'observed': 0.058}
   {'bin': (0.1, 0.2), 'n': 260, 'predicted': 0.151, 'observed': 0.15}
   {'bin': (0.2, 0.3), 'n': 270, 'predicted': 0.248, 'observed': 0.23}
   {'bin': (0.3, 0.4), 'n': 262, 'predicted': 0.348, 'observed': 0.328}
   {'bin': (0.4, 0.5), 'n': 223, 'predicted': 0.447, 'observed': 0.39}
   {'bin': (0.5, 0.6), 'n': 185, 'predicted': 0.551, 'observed': 0.589}
refused: sensitive characteristics ['nationality'] may not be used as features for cancellation prediction
```

The fitted coefficients are close to the data-generating values. The model beats the base rate on Brier score
(0.190 against 0.233). Its calibration error is 2.5 percentage points, so predicted and observed cancellation rates
agree bin by bin to within a few points. Only a model checked like this should feed the overbooking calculation of
Chapter 8.

The registry records a **model card**. Promotion needs a named human reviewer and passing thresholds, and `rollback`
restores the previous production version.

```python
reg = Registry()
card = dict(purpose="cancellation probability for overbooking research", training_data="bookings 2025-26 (synthetic)",
            features=["lead_days", "refundable", "ota", "nights"], validation="time-ordered hold-out", uncertainty="calibration table + ECE",
            limitations=["leisure segments only; groups excluded"], fairness_review="no sensitive features; segment errors checked",
            drift_monitoring="monthly PSI on lead time and channel mix", human_oversight="revenue manager")
v1 = reg.register(ModelCard("cxl", metrics={"auc": 0.70, "ece": 0.03}, **card))
v2 = reg.register(ModelCard("cxl", metrics={"auc": round(ev["auc"], 3), "ece": round(ev["expected_calibration_error"], 3)},
                            **{**card, "training_data": "bookings 2025-27 (synthetic)"}))
reg.promote("cxl", v1, "R. Wanjiru")
for kw in ({"reviewer_is_human": False}, {"thresholds": {"auc": 0.9}}):
    try:
        reg.promote("cxl", v2, "R. Wanjiru", **kw)
    except Exception as e:
        print("refused:", e)
reg.promote("cxl", v2, "R. Wanjiru", thresholds={"auc": 0.7})
print("production:", reg.production("cxl").version == v2, "| rollback restores v1:", reg.rollback("cxl", "R. Wanjiru").version == v1, "| history", len(reg.history))
print("workload anomalies at days:", workload_anomalies([62, 58, 61, 60, 140, 59, 63, 12, 61], [60] * 9))
```

*Verified output (executed at build, 0.00s):*

```text
refused: promotion needs a named human reviewer
refused: auc=0.75 fails the threshold 0.9
production: True | rollback restores v1: True | history 5
workload anomalies at days: [4, 7]
```

### 18.5 Checking Erlang C by simulation

Chapter 4's staffing rested on assumptions. A discrete-event simulation of the same desk (Poisson arrivals,
exponential service, first-in first-out) tests them:

```python
from quflow_hospitality.simulation import simulate_queue, monte_carlo_occupancy
from quflow_hospitality.workforce import service_level, erlang_c
for n in (5, 6, 7):
    sim = simulate_queue(60, 4 / 60, n, hours=4000, seed=n)
    print(f"N={n}: simulated P(wait) {sim['p_wait']:.3f} vs Erlang C {erlang_c(n, 4):.3f} | simulated SL {sim['service_level']:.3f} vs formula {service_level(n, 60, 4 / 60, 3 / 60):.3f}")
print(monte_carlo_occupancy(mean_rooms=30, sd_rooms=4, capacity=37, attendants=3, rooms_per_attendant=12))
```

*Verified output (executed at build, 2.36s):*

```text
N=5: simulated P(wait) 0.554 vs Erlang C 0.554 | simulated SL 0.743 vs formula 0.738
N=6: simulated P(wait) 0.283 vs Erlang C 0.285 | simulated SL 0.939 vs formula 0.936
N=7: simulated P(wait) 0.135 vs Erlang C 0.135 | simulated SL 0.986 vs formula 0.986
{'p_understaffed': 0.0519, 'expected_shortfall_attendants': 0.0519, 'p_sold_out': 0.0519}
```

Simulation and formula agree to within half a percentage point at every staffing level, which confirms the
Erlang-C staffing of Chapter 4 *under its assumptions*. Real check-in peaks are burstier than Poisson (a coach of 40
arrives together), so the same simulation, fed with observed arrival times, is the tool to use when the assumptions
fail. In the Monte Carlo line, three attendants fall short exactly when the hotel sells out (37 rooms need a fourth
attendant at 12 rooms each), so both probabilities are 5.2%.

### 18.6 Quantum research, measured honestly

Room assignment can be written as a QUBO, min xᵀQx over binary x:
- one-hot penalties P(Σ_k x_{r,k} − 1)², so each booking gets one room;
- conflict penalties P·x_{r,k}·x_{r′,k} for overlapping stays in the same room;
- assignment costs on the diagonal.

P must exceed any gain from breaking a constraint. The study runs four methods against the exact classical optimum:
1. exhaustive search;
2. simulated annealing (quantum-inspired);
3. depth-1 QAOA (statevector simulation);
4. the exact classical solver itself.

It reports the §11.3 items and a **no-advantage statement**.

```python
import itertools
from quflow_hospitality.quantum import room_assignment_qubo, study
costs = {("r1", "A"): 0, ("r1", "B"): 2, ("r2", "A"): 1, ("r2", "C"): 0, ("r3", "B"): 0, ("r3", "C"): 3, ("r4", "A"): 2, ("r4", "C"): 1}
conflicts = [(("r1", "A"), ("r2", "A")), (("r2", "C"), ("r3", "C")), (("r1", "B"), ("r3", "B")), (("r2", "A"), ("r4", "A")), (("r2", "C"), ("r4", "C"))]
R = ["r1", "r2", "r3", "r4"]
Q, pairs, const = room_assignment_qubo(costs, conflicts, R)
def decode(z):
    sel = [pairs[i] for i in range(len(pairs)) if z[i]]
    if sorted(p[0] for p in sel) != R or any((a, b) in conflicts or (b, a) in conflicts for a, b in itertools.combinations(sel, 2)):
        return None
    return sum(costs[p] for p in sel)
exact = min(c for combo in itertools.product(*[[p for p in costs if p[0] == r] for r in R])
            for c in [decode([1 if p in combo else 0 for p in pairs])] if c is not None)
st = study("room assignment (4 bookings, 3 rooms)", Q, decode, lambda: exact, "one-hot + conflict penalties", len(R) + len(conflicts))
print({k: st[k] for k in ("variables", "quadratic_terms", "constraint_penalty_terms", "hardware_note", "advantage_claimed")})
for r in st["results"]:
    print("  ", {k: (round(v, 4) if isinstance(v, float) else v) for k, v in r.items()})
print(st["statement"])
```

*Verified output (executed at build, 0.24s):*

```text
{'variables': 8, 'quadratic_terms': 9, 'constraint_penalty_terms': 9, 'hardware_note': 'simulated on CPU; no QPU used', 'advantage_claimed': False}
   {'method': 'exact classical (production)', 'objective': 2, 'feasible': True, 'seconds': 0.0}
   {'method': 'simulated annealing (quantum-inspired)', 'objective': 2, 'feasible': True, 'seconds': 0.1367}
   {'method': 'QAOA p=1 (statevector simulation)', 'objective': 2, 'feasible': True, 'feasibility_rate': 0.041, 'p_optimal': 0.0224, 'seconds': 0.0985}
   {'method': 'QUBO exhaustive', 'objective': 2, 'feasible': True, 'seconds': 0.0002}
No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remains the production method.
```

All four methods reach the optimum of 2 on this tiny instance. The rows that matter are the costs of getting there:
- the exact solver is instant;
- QAOA's best sampled answer is optimal only because 512 shots were drawn and each was checked classically. Its state
  puts just 2.2% probability on the optimal assignment, and only 4.1% of its samples are feasible assignments at all;
- eight logical variables would already need roughly 24 physical qubits after embedding.

That is the honest benchmark §11.3 demands: interesting research, no operational advantage.

**Labs:** use case 18 (labs 851–900) builds the coordination chain, package validation, scenario snapshots, the
calibrated model and registry, queue simulation and QUBO studies.

---

# Part 8 — Governance, the failure catalogue and the platform (§12–16, §20–24)

## Chapter 19 — Security, privacy and the §21 failure catalogue

### 19.1 Who may read what, and for what purpose

Guest and employee personal data must carry a **lawful basis** and **declared purposes**. Kenyan deployments are
assessed under the Data Protection Act 2019, and every other jurisdiction under its own law; the lawful bases are
configuration, not a universal checklist. A read is granted only when all of the following hold:
- the principal's tenant matches the record's tenant;
- the property is within the principal's scope;
- a role permits the data class;
- the purpose is one of the record's declared purposes.

Every attempt, granted or refused, is written to a hash chain.

```python
from quflow_hospitality.governance import AccessPolicy, Principal, Record, reject_card_data, travel_guidance, labour_rules_note
pol = AccessPolicy({"guest_personal": 365, "employee_personal": 2555})
guest = Record("g-7781", "t_ke", "hotel_001", "guest_personal", {"name": "A. Guest", "room": "D04", "phone": "+254700000000"},
               lawful_basis="contract", purposes={"stay_management", "safety"}, created="2024-11-02")
tries = [(Principal("fo1", "t_ke", {"front_office"}, {"hotel_001"}), "stay_management"),
         (Principal("fo1", "t_ke", {"front_office"}, {"hotel_001"}), "marketing"),
         (Principal("rm1", "t_ke", {"revenue_manager"}, {"hotel_001"}), "stay_management"),
         (Principal("fo9", "t_ke", {"front_office"}, {"lodge_02"}), "stay_management"),
         (Principal("ops", "t_ug", {"admin"}, {"hotel_001"}), "stay_management")]
for who, purpose in tries:
    try:
        pol.read(who, guest, purpose); print(f"  {who.id:<4} {purpose:<16} GRANTED")
    except Exception as e:
        print(f"  {who.id:<4} {purpose:<16} refused: {e}")
print("log entries", len(pol.log), "| chain valid", pol.log.verify(), "| due for deletion on 2026-06-01:", pol.retention_due([guest], "2026-06-01"))
print(pol.erase(guest, "data protection officer").fields)
try:
    Record("g-9", "t_ke", "hotel_001", "guest_personal", {"name": "B"})
except Exception as e:
    print("refused:", e)
for payload in ({"note": "guest paid with 4111-1111-1111-1111"}, {"booking_ref": "1234567812345678"}):
    try:
        reject_card_data(payload); print("accepted:", payload)
    except Exception as e:
        print("refused:", e)
print(travel_guidance("An East African Tourist Visa may cover Kenya, Uganda and Rwanda", "official immigration portals of each country"))
print(labour_rules_note())
```

*Verified output (executed at build, 0.00s):*

```text
  fo1  stay_management  GRANTED
  fo1  marketing        refused: purpose 'marketing' is not a declared purpose ['safety', 'stay_management']
  rm1  stay_management  refused: roles ['revenue_manager'] may not read guest_personal
  fo9  stay_management  refused: no access to property hotel_001
  ops  stay_management  refused: cross-tenant access
log entries 5 | chain valid True | due for deletion on 2026-06-01: ['g-7781']
{'name': '[erased]', 'room': '[erased]', 'phone': '[erased]'}
refused: personal data needs a lawful basis and at least one declared purpose
refused: payment card number detected — card data must stay with an authorised payment provider
accepted: {'booking_ref': '1234567812345678'}
{'text': 'An East African Tourist Visa may cover Kenya, Uganda and Rwanda', 'status': 'INFORMATIONAL — not official advice', 'check_with': 'official immigration portals of each country'}
Labour policies (hours, rest, breaks, overtime, consecutive days) are configuration derived from employment contracts, collective agreements and the law of each jurisdiction; the SDK enforces what is configured and does not give legal advice.
```

The 16-digit booking reference is accepted because it fails the Luhn check that real card numbers pass. The card
detector does not block every long number, only plausible card numbers.

### 19.2 The §21 test catalogue, executed

§21 lists 63 named failure situations across six areas. The SDK turns each into an executable case (64 in all,
including a rate-limiting case), which records:
- its input;
- the required behaviour;
- the structured error;
- the recovery path;
- the audit event.

`run_all` runs them against the real code and writes the results to a hash chain.

```python
from collections import Counter
from quflow_hospitality.failure_tests import CASES, run_all
r = run_all()
print(f"{sum(c['passed'] for c in r['cases'])}/{len(r['cases'])} passed | audit entries {r['audit_entries']} | chain valid {r['audit_valid']}")
print(dict(Counter(c.area for c in CASES)))
for c in r["cases"][::6]:
    print(f"  {c['id']} {c['name']:<36} expected: {c['expected'][:42]:<42} observed: {c['observed'][:60]}")
```

*Verified output (executed at build, 12.57s):*

```text
64/64 passed | audit entries 64 | chain valid True
{'workforce': 10, 'accommodation': 10, 'itinerary': 10, 'revenue': 11, 'supply_chain': 10, 'platform': 13}
  WF01 Employee unavailable                 expected: INFEASIBLE + alternatives                  observed: INFEASIBLE
  WF07 Insufficient coverage                expected: PARTIAL with the shortfall                 observed: PARTIAL
  AC03 Room under maintenance               expected: out-of-order room not used                 observed: {'A': {'why_not': {'out_of_order': 1}, 'rooms_considered': 1
  AC09 Overbooking risk                     expected: limit honours P(walk) ceiling, needs appro observed: overbook by 0
  IT05 Budget exceeded                      expected: INFEASIBLE                                 observed: lodging alone costs 900 > budget 400
  RV01 Missing booking data                 expected: ValidationError                            observed: ValidationError: no bookings
  RV07 Extreme outliers                     expected: warning                                    observed: ['extreme outliers present — check for events or data errors
  SC02 Incorrect stock level                expected: ValidationError                            observed: ValidationError: on-hand stock 500 exceeds storage 100 — che
  SC08 Supplier failure                     expected: unmet volume + actions                     observed: {'status': 'OPTIMAL', 'cost': 725.0000000000001, 'allocation
  PF04 Integration timeout                  expected: job timed out                              observed: timed_out
  PF10 Incorrect units                      expected: ValidationError                            observed: ValidationError: cannot convert mass (kg) to distance (km)
```

**Labs:** use case 19 (labs 901–950) builds purpose-bound access, retention and erasure, card-data detection and
selected failure cases.

---

## Chapter 20 — The platform and the eight reference projects

### 20.1 The REST API

`/api/v1/hospitality` exposes 34 collections. The platform behaviours:
- bearer keys and versioning;
- tenant isolation (another tenant's record returns 404, so its existence does not leak) and property scope;
- filtering (`?field=value`), sorting (`?sort=-field`) and cursor pagination;
- idempotency keys and rate limits;
- asynchronous jobs (202, then results);
- approvals with MFA and separation of duties;
- approved records locked (409);
- payment-card data refused (403);
- live rate execution returns **501** until an authorised, tested channel integration exists.

```python
from quflow_hospitality.platform.api import BASE, HospitalityAPI
from quflow_hospitality.platform.security import User, totp
api = HospitalityAPI(rate_capacity=500, rate_per_s=50)
k = {"admin": api.add_user(User("admin", "t_ke", {"admin"}, clearance="restricted")),
     "ops": api.add_user(User("ops", "t_ke", {"operations_manager"}, totp_secret=b"O" * 20)),
     "rm": api.add_user(User("rm", "t_ke", {"revenue_manager"}, totp_secret=b"R" * 20)),
     "other": api.add_user(User("x", "t_ug", {"admin"}))}
H = lambda key, **x: {"Authorization": f"Bearer {key}", **x}
_, p, _ = api.handle("POST", BASE + "/properties", {"name": "Mara Lodge", "timezone": "Africa/Nairobi", "currency": "KES"}, H(k["admin"], **{"Idempotency-Key": "p1"}))
for i, rt in enumerate(["deluxe", "standard", "suite", "standard"]):
    api.handle("POST", BASE + "/accommodation/rooms", {"number": f"{101 + i}", "room_type": rt, "capacity": 2, "property_id": p["id"]}, H(k["ops"]))
page = api.handle("GET", BASE + "/accommodation/rooms", headers=H(k["ops"]), query={"room_type": "standard", "sort": "-number"})[1]
print("filtered + sorted:", [r["number"] for r in page["items"]], "| total", page["total"])
print("other tenant reads the property:", api.handle("GET", BASE + f"/properties/{p['id']}", headers=H(k["other"]))[0])
print("currency 'KSH':", api.handle("POST", BASE + "/properties", {"name": "X", "timezone": "Africa/Nairobi", "currency": "KSH"}, H(k["admin"]))[1]["error"]["message"][:70])
_, rec, _ = api.handle("POST", BASE + "/revenue/pricing-recommendations", {"property_id": p["id"], "room_type": "deluxe", "stay_date": "2027-02-14",
                                                                             "proposed_rate": 19500, "floor": 9000, "ceiling": 26000}, H(k["rm"]))
_, ap, _ = api.handle("POST", BASE + "/approvals", {"subject_kind": "revenue/pricing-recommendations", "subject_id": rec["id"], "summary": "Valentine's"}, H(k["rm"]))
u = BASE + f"/approvals/{ap['id']}/decide"
print("approve: no MFA", api.handle("POST", u, {"decision": "approved"}, H(k["ops"]))[0], "| by the requester",
      api.handle("POST", u, {"decision": "approved"}, H(k["rm"], **{"X-MFA-Code": totp(b"R" * 20)}))[0], "| properly",
      api.handle("POST", u, {"decision": "approved"}, H(k["ops"], **{"X-MFA-Code": totp(b"O" * 20)}))[0])
print("edit after approval:", api.handle("PATCH", BASE + f"/revenue/pricing-recommendations/{rec['id']}", {"proposed_rate": 30000}, H(k["rm"]))[0],
      "| execute:", api.handle("POST", BASE + f"/revenue/pricing-recommendations/{rec['id']}/execute", {}, H(k["rm"]))[0])
st, job, _ = api.handle("POST", BASE + "/jobs", {"kind": "workforce.schedule", "params": {}}, H(k["ops"]))
api.jobs.drain()
res = api.handle("GET", BASE + f"/jobs/{job['id']}/results", headers=H(k["ops"]))[1]
print("job", st, "->", res["result"]["status"], "| violations", res["result"]["violations"], "| reproducibility key", res["provenance"]["reproducibility_key"][:16])
print("audit chain:", api.handle("GET", BASE + "/audit", headers=H(k["admin"]))[1]["chain"])
```

*Verified output (executed at build, 10.80s):*

```text
filtered + sorted: ['104', '102'] | total 2
other tenant reads the property: 404
currency 'KSH': 'KSH' is not a supported ISO 4217 code (did you mean KES for Kenya?); 
approve: no MFA 403 | by the requester 409 | properly 200
edit after approval: 409 | execute: 501
job 202 -> OPTIMAL | violations [] | reproducibility key 6ceb6d4efe8059b4
audit chain: {'valid': True, 'events': 11}
```

### 20.2 The developer surface of §12.2

```python
from quflow_hospitality import QuFlowHospitality
client = QuFlowHospitality()
plan = client.workforce.forecast(property_id="hotel_001", start_date="2027-01-01", end_date="2027-01-08", interval="1h")
print("workforce.forecast:", [(d["date"], d["front_office_peak"], round(d["housekeeping_hours"], 1)) for d in plan.data["days"]][:3], "…", plan.evidence)
roster = client.workforce.optimise_schedule(property_id="hotel_001", demand=plan,
                                            constraints={"respect_availability": True, "respect_qualifications": True, "respect_rest_periods": True})
print("workforce.optimise_schedule:", roster.status, "| cost", round(roster.data["roster"]["labour_cost"]), "| violations", roster.data["violations"])
rooms = client.accommodation.optimise_rooms(property_id="hotel_001", arrival_date="2027-01-01", departure_date="2027-01-05")
print("accommodation.optimise_rooms:", rooms.status, "| assigned", len(rooms.data["assignment"]), "| unaccommodated", len(rooms.data["unaccommodated"]))
trip = client.travel.optimise_itinerary(origin="Nairobi", destination="Maasai Mara", start_date="2027-02-01", travellers=4)
print("travel.optimise_itinerary:", trip.status, "| cost", trip.data["total_cost"], "|", [len(d["stops"]) for d in trip.data["days"]], "stops per day")
rev = client.revenue.forecast(property_id="hotel_001", horizon_days=90)
print("revenue.forecast:", rev.data["model"], "| first week", [round(float(x), 1) for x in rev.data["forecast"][:7]])
sup = client.supply_chain.optimise_replenishment(property_id="hotel_001", planning_horizon_days=30)
print("supply_chain.optimise_replenishment:", sup.status, "| orders placed", sup.data["orders_placed"], "| cost", round(sup.data["total_cost"]))
try:
    client.workforce.optimise_schedule(property_id="hotel_001", constraints={"respect_rest_periods": False})
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 3.48s):*

```text
workforce.forecast: [('2027-01-01', 1, 17.6), ('2027-01-02', 1, 16.5), ('2027-01-03', 1, 16.5)] … forecast
workforce.optimise_schedule: OPTIMAL | cost 364800 | violations []
accommodation.optimise_rooms: PARTIAL | assigned 82 | unaccommodated 14
travel.optimise_itinerary: FEASIBLE | cost 3880.0 | [2, 2, 1, 2] stops per day
revenue.forecast: holt_winters | first week [28.8, 27.3, 29.8, 28.1, 34.5, 33.8, 33.8]
supply_chain.optimise_replenishment: OPTIMAL | orders placed 4 | cost 29918
refused: hard rules cannot be switched off: ['respect_rest_periods']
```

The last call shows the client honouring §4.3: a caller cannot switch a hard legal rule off.

### 20.3 Integrations, the CLI and Studio

```python
import io, tempfile
from quflow_hospitality.integrations import Registry, CONTRACT_FIELDS
from quflow_hospitality.cli import COMMANDS, main
from quflow_hospitality.studio import SECTIONS
reg = Registry()
print("contract items:", CONTRACT_FIELDS)
print(reg.matrix()[:4], "…")
try:
    reg.get("Mews")
except Exception as e:
    print("refused:", e)
ws = tempfile.mkdtemp()
for args in (["--role", "admin", "hospitality", "init", "--property", "hotel_001"],
             ["--role", "viewer", "accommodation", "allocate", "--arrival", "2027-01-01", "--departure", "2027-01-02"],
             ["--role", "admin", "hospitality", "init", "--property", "x", "--currency", "KSH"],
             ["--role", "travel_planner", "travel", "route-compare", "--a", "NBO", "--b", "MARA"]):
    o, e = io.StringIO(), io.StringIO()
    code = main(["--workspace", ws, *args], o, e)
    print(f"  exit {code}: {' '.join(args[2:4])} {(o.getvalue() or e.getvalue()).strip()[:90]}")
print(len(COMMANDS), "CLI commands | Studio:", [t for _, t in SECTIONS])
```

*Verified output (executed at build, 0.07s):*

```text
contract items: ('data_ownership', 'direction', 'frequency', 'conflict_resolution', 'authentication', 'rate_limits', 'failure_handling', 'retry_policy', 'auditability', 'retention')
[{'name': 'csv_reservations', 'category': 'file import', 'status': 'SUPPORTED (tested)'}, {'name': 'OPERA Cloud', 'category': 'PMS', 'status': 'INTEGRATE target — not implemented'}, {'name': 'Mews', 'category': 'PMS', 'status': 'INTEGRATE target — not implemented'}, {'name': 'Cloudbeds', 'category': 'PMS', 'status': 'INTEGRATE target — not implemented'}] …
refused: no implemented and tested adapter for Mews (PMS: catalogued INTEGRATE target)
  exit 0: hospitality init {
 "initialised": "hotel_001"
}
  exit 5: accommodation allocate {"error": {"code": "FORBIDDEN", "message": "role 'viewer' may not run 'accommodation' comm
  exit 2: hospitality init {"error": {"code": "VALIDATION_ERROR", "message": "'KSH' is not a supported ISO 4217 code 
  exit 0: travel route-compare {
 "route": "NBO->MARA",
 "estimate_h": 4.438775817394789,
 "estimate_source": "ESTIMATE: 
20 CLI commands | Studio: ['Executive Overview', 'Workforce Intelligence Studio', 'Accommodation and Capacity Studio', 'Travel and Itinerary Studio', 'Revenue Intelligence Studio', 'Tourism Supply-Chain Studio', 'Optimisation and Simulation Lab', 'Developer Console', 'Governance and Administration']
```

### 20.4 The eight reference projects (§20)

```python
from quflow_hospitality.reference_projects import ALL
R = {k: f() for k, f in ALL.items()}
p1 = R["1 hotel workforce"]; print("1 workforce:", p1["status"], "| cost", round(p1["labour_cost"]), "| fairness", p1["fairness"], "| violations", p1["violations"])
s = R["2 multi-property allocation"]["scenarios"]
print("2 multi-property: unaccommodated", {k: len(v["unaccommodated"]) for k, v in s.items()}, "| relocation cost", s["multi_property"]["cost_terms"]["relocation"])
r3 = R["3 kenyan safari itinerary"]["routes"]
print("3 safari:", {k: (v["status"], v["total_cost"], round(v["relevance"], 2), round(v["drive_h"], 1)) for k, v in r3.items()})
p4 = R["4 revenue forecasting"]; print("4 revenue:", p4["model"], {k: round(v) for k, v in p4["revenue_scenarios"].items()}, "| RevPAR", p4["kpis"]["revpar"])
p5 = R["5 procurement planning"]; print("5 procurement:", p5["waste_aware"]["total_cost"], "vs", p5["without_shelf_life"]["total_cost"], "| would spoil", max(p5["naive_stock_beyond_shelf_life"]))
p6 = R["6 destination capacity"]; print("6 destination: unservable days", [x["date"] for x in p6["stress"] if not x["servable"]], "|", p6["redistribution"])
p7 = R["7 integrated operations"]; print("7 integrated: day-3 rooms not ready", p7["deltas"][2]["rooms_not_ready_by_checkin"], "| alerts", p7["deltas"][2]["alerts"])
p8 = R["8 supply disruption"]; print("8 disruption:", {k: v.get("unmet_volume") for k, v in p8["supplier_scenarios"].items()}, "| shortage with road closed",
                                     sum(p8["replenishment"]["road_closed_lead"]))
```

*Verified output (executed at build, 1.98s):*

```text
1 workforce: OPTIMAL | cost 398400 | fairness {'max_unpopular': 3, 'min_unpopular': 0} | violations []
2 multi-property: unaccommodated {'home_only': 3, 'upgrades': 2, 'multi_property': 0} | relocation cost 300.0
3 safari: {'mara_and_nakuru': ('FEASIBLE', 3420.0, 19.07, 13.6), 'mara_only': ('FEASIBLE', 3880.0, 13.07, 18.5)}
4 revenue: holt_winters {'base': 14080745, 'rate_up_8pct': 15207204} | RevPAR KES 12,619.14
5 procurement: 221.15 vs 214.00000000000003 | would spoil 34.0
6 destination: unservable days ['2027-08-04', '2027-08-05'] | {'max_utilisation': 1.6153846153846156, 'naive_max': 2.1, 'status': 'OPTIMAL'}
7 integrated: day-3 rooms not ready 3 | alerts ['3 rooms will not be ready by check-in: add attendants or stagger arrivals']
8 disruption: {'baseline': None, 'coop_fails': 0.0, 'road_closure': 0.0, 'demand_spike': 0.0, 'combined': 0.0} | shortage with road closed 150.0
```

### 20.5 What the module adds up to

| Question | Where it is answered |
|---|---|
| Who works, when, within the law? | Chapters 4–6: Erlang C, credits, rostering MILP, lexicographic priorities, IIS alternatives, stable re-rostering |
| Which room, and is it ready? | Chapters 7–8: inventory layers, allocation, accessibility protection, relocation, venues, risk-limited overbooking |
| Is this trip actually feasible? | Chapters 9–11: exact OPTW, VRPTW, connection scan across time zones, fair groups, repair that respects what was sold |
| Which business is worth taking? | Chapters 12–14: honest metrics, backtested forecasts, bid prices, contribution, displacement, gated execution |
| What do we buy, from whom, and is the destination coping? | Chapters 15–17: requirements, waste-aware lot sizing, qualified suppliers, shared routing, stress tests, resilience |
| Do the decisions fit together, and can we trust them? | Chapters 1–3 and 18–20: one ontology, one optimisation contract, coordination, calibrated ML, governance, audit |

**Labs:** use case 20 (labs 951–1000) builds API behaviours, the client workflow, integrations, CLI exit codes,
Studio and the reference projects.
