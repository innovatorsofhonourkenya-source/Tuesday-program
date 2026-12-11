# ZQL-42 — Real Estate & Property Intelligence and Optimization
## Portfolios, Valuation, Building Energy, Facilities and Urban Development on One Evidence-Based Foundation

> **Module:** ZQL-42 | **Level:** Advanced (prerequisites: ZQL-01 mathematics, ZQL-04 optimisation, ZQL-06 linear programming and graphs; ZQL-41 is helpful)
> **Built:** 2026-11-27 | **Executed examples in this document:** 85. Every output below is real and was produced when the course was built.
> **SDK:** `quflow_property` 0.2.0 (`quflow-property/`: NumPy, SciPy/HiGHS, NetworkX)
> **Companion workbook:** [`Docs/labs/ZQL-42.md`](../labs/ZQL-42.md), with 1,000 executed labs
> **Specification:** [`quflow-property/docs/SPECIFICATION.md`](../../quflow-property/docs/SPECIFICATION.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The property problem in plain terms.**
2. **The theory:** every formula you need, with its assumptions and its limits.
3. **Worked examples**, executed against the SDK with their real output.
4. **Failure modes and guardrails.**
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root, with `sys.path[:0] = ["quflow-property"]`. All data is **synthetic**:
- rents, prices, yields and tariffs are scenario inputs;
- the cities are illustrative;
- no number here describes a real property or market.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, architecture, guardrails | §1–3, §25–27 | — |
| 1 | 1 Evidence, money, units and provenance · 2 The property ontology | §6 | 1, 2 |
| 2 | 3 Property finance · 4 Portfolio risk and allocation · 5 Development and capital allocation | §7 | 3–5 |
| 3 | 6 Valuation approaches · 7 Market evidence and indices · 8 Automated valuation models | §8, §22 | 6–8 |
| 4 | 9 Building energy physics · 10 Energy analytics · 11 Energy optimisation · 12 Retrofit and automation | §9, §23 | 9–12 |
| 5 | 13 Reliability and prioritisation · 14 Scheduling and space · 15 Asset lifecycle | §10 | 13–15 |
| 6 | 16 Development envelopes and infrastructure · 17 Spatial analysis and planning | §11, §24 | 16, 17 |
| 7 | 18 Scenarios, machine learning and quantum research | §12–14 | 18 |
| 8 | 19 Governance and failure behaviour · 20 The platform and reference projects | §15–21, §28–32 | 19, 20 |

---

## 0.1 A property is several things at once

One building is simultaneously:
- a **financial asset**: cash flows, debt and a capitalised value;
- a **market object**: comparables, listings and indices;
- a **physical system**: envelope, HVAC, meters;
- an **operation**: assets, work orders, space;
- a **piece of a city**: a parcel under zoning rules, with infrastructure and accessibility.

Each view has mature tools: property management and accounting, ARGUS-style cash-flow models, valuation workpapers,
building simulation, CMMS, GIS. Decisions that cross them are made by hand. For example: does a retrofit add more
value than it costs? Can this parcel carry 300 homes on today's infrastructure?

QUFlow Property connects the views through one ontology, shared scenarios and governance. It keeps each discipline's
**own validated models**, because valuation, energy, facilities and planning are different technical fields.

## 0.2 Boundaries

```python
import sys
sys.path[:0] = ["quflow-property"]
import quflow_property as qp
from quflow_property.ecosystem import owner_of
print("SDK", qp.__version__)
for cap in ["building energy optimisation", "property accounting", "professional valuation certification",
            "statutory planning approval", "construction project scheduling", "facilities scheduling"]:
    print(f"  {cap:<40} -> {owner_of(cap)}")
```

*Verified output (executed at build, 0.28s):*

```text
SDK 0.2.0
  building energy optimisation             -> quflow-property
  property accounting                      -> external (accounting/ERP)
  professional valuation certification     -> registered valuers
  statutory planning approval              -> planning authority
  construction project scheduling          -> QUFlow Construction SDK
  facilities scheduling                    -> quflow-property
```

## 0.3 Architecture

```python
from quflow_property.architecture import LAYERS, check
rows = check()
for layer, mods in LAYERS:
    print(f"  {layer:<48} {'OK' if all(r['present'] for r in rows if r['layer'] == layer) else 'MISSING'}")
```

*Verified output (executed at build, 0.00s):*

```text
  User experience (Studio)                         OK
  API gateway                                      OK
  Identity, access and data governance             OK
  Property data foundation (ontology, provenance)  OK
  Portfolio & investment engine                    OK
  Valuation & market engine                        OK
  Building energy engine                           OK
  Facilities engine                                OK
  Urban & geospatial engine                        OK
  Optimisation & scenarios                         OK
  ML and research (quantum)                        OK
  Integration connectors                           OK
  Jobs, events and compute                         OK
```

## 0.4 Twelve product principles as executable rules

1. **Evidence-based investment.** Cash-flow assumptions, market evidence and risk are preserved.
2. **Transparent valuation.** Methods, comparables, limitations and uncertainty are shown. An AVM is never a valuation.
3. **Engineering-led energy work.** Comfort, ventilation and equipment limits are hard constraints.
4. **Real facility operations.** Qualifications, windows, access and parts are all respected.
5. **Planning with legal context.** A development scenario is not a development right.
6. **Integrate, don't rebuild.** Missing engines raise `IntegrationUnavailable` rather than being faked.
7. **Shared services, built once.**
8. **Explainable results.** IIS explanations, comparable reasons, interaction reports.
9. **Optional quantum.** Classical computation is the baseline.
10. **Market-specific models.** Never one country's assumptions everywhere.
11. **Analytics are not authority.** Valuers, engineers and planning authorities decide.
12. **Reproducible results.** Fingerprints, model versions and an audit chain.

```python
from quflow_property.optimisation import Result, Status
try:
    Result(Status.OPTIMAL, None, 1.0, "heuristic", False)
except Exception as e:
    print("refused:", e)
print(Result(Status.HEURISTIC, None, 1.0, "annealing", False).summary())
```

*Verified output (executed at build, 0.00s):*

```text
refused: status OPTIMAL requires a proof of optimality
HEURISTIC via annealing (objective 1; proven=False)
```

---

# Part 1 — The property data foundation (§6)

## Chapter 1 — Evidence, money, units and provenance

### 1.1 Eleven kinds of property information

A number about a property is only usable if you know how it came to exist. The SDK distinguishes the eleven §6.8
kinds:
- registered;
- surveyed;
- market observation;
- contractual;
- financial estimate;
- professional valuation;
- automated estimate;
- simulation;
- forecast;
- recommendation;
- actual operating measurement.

A value can move between kinds only along **governed edges**:
- automated estimate → professional valuation, by a signed review from a qualified valuer;
- recommendation → contractual, by an approved decision;
- market observation → registered, by a match against the official register.

Every other promotion is refused.

```python
from quflow_property.core import EvidenceKind as E, promotion_requirement, ObservationType, COMPLETED_DEAL_TYPES, GovernanceError
print([e.value for e in E])
print("AVM → professional valuation requires:", promotion_requirement(E.AUTOMATED_ESTIMATE, E.PROFESSIONAL_VALUATION))
try:
    promotion_requirement(E.FORECAST, E.MEASUREMENT)
except GovernanceError as e:
    print("refused:", e)
print("completed deals:", sorted(t.value for t in COMPLETED_DEAL_TYPES), "| asking price is a deal?",
      ObservationType.ASKING_PRICE in COMPLETED_DEAL_TYPES)
```

*Verified output (executed at build, 0.00s):*

```text
['registered_property_information', 'surveyed_information', 'market_observation', 'contractual_information', 'financial_estimate', 'professional_valuation_opinion', 'automated_valuation_estimate', 'simulation_result', 'forecast', 'optimisation_recommendation', 'actual_operating_measurement']
AVM → professional valuation requires: signed review by a qualified valuer
refused: forecast can never become actual_operating_measurement
completed deals: ['agreed_sale', 'completed_lease', 'registered_transaction'] | asking price is a deal? False
```

### 1.2 Money that refuses to mix currencies

`Money` stores a `Decimal` amount and an ISO 4217 code.
- Adding KES to USD raises an error.
- Conversion needs an explicit rate *and a named source*.
- Rounding follows the currency's minor unit with banker's rounding (ROUND_HALF_EVEN). For example, UGX has no
  minor unit.

```python
from quflow_property.core import Money, CurrencyError
rent = Money("1250000.555", "KES")
print(rent.rounded(), "| UGX rounding:", Money("1500.5", "UGX").rounded())
try:
    rent + Money(10, "USD")
except CurrencyError as e:
    print("refused:", e)
print("converted:", Money(10000, "USD").convert("KES", 129.5, "central bank mid-rate 2026-06-30 (illustrative)"))
```

*Verified output (executed at build, 0.00s):*

```text
Money(amount=Decimal('1250000.56'), currency='KES') | UGX rounding: Money(amount=Decimal('1500'), currency='UGX')
refused: cannot combine KES with USD without an explicit FX rate
converted: Money(amount=Decimal('1295000.0'), currency='KES')
```

### 1.3 Units across real estate and engineering

Areas (m², ft², acre, ha), energy (kWh, GJ, BTU, therm), power (kW, refrigeration tons, hp), flow and mass are all
dimension-checked: x_dst = x_src · f_src / f_dst within one dimension.

```python
from quflow_property.core import convert, Quantity, UnitError
print("1 acre =", round(convert(1, "acre", "m2"), 3), "m² | 10,000 ft² =", round(convert(10000, "ft2", "m2"), 2), "m²")
print("1 therm =", round(convert(1, "therm", "kWh"), 3), "kWh | 1 refrigeration ton =", round(convert(1, "ton_refrigeration", "kW"), 4), "kW")
print(Quantity(2.5, "ha") + Quantity(5000, "m2"))
try:
    convert(100, "kWh", "m2")
except UnitError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
1 acre = 4046.856 m² | 10,000 ft² = 929.03 m²
1 therm = 29.307 kWh | 1 refrigeration ton = 3.5169 kW
Quantity(value=3.0, unit='ha')
refused: cannot convert kWh (energy) to m2 (area)
```

### 1.4 Provenance, fingerprints and the audit ledger

`Provenance` carries everything §6.8 asks for:
- source and evidence kind;
- collection and effective dates;
- units, currency and CRS;
- owner, licence and version;
- quality status and uncertainty;
- transformation history and approval status.

A transformation returns a *new* record, so provenance is never edited in place. Fingerprints are SHA-256 over
canonical JSON. The `AuditLedger` hash-chains events, so editing any entry breaks verification.

```python
from quflow_property.core import Provenance, fingerprint, AuditLedger, GovernanceError
p = Provenance("county land registry extract", E.REGISTERED, collected="2026-05-02", effective="2026-04-30",
               crs="EPSG:21037", owner="registry", licence="statutory copy")
p2 = p.transformed("reprojected to UTM 37S", by="gis-pipeline")
print("history:", p2.history, "| original untouched:", p.history, "| age at 2026-06-30:", p.age_days("2026-06-30"), "days")
print("fingerprint stable under key order:", fingerprint({"a": 1, "b": 2}) == fingerprint({"b": 2, "a": 1}))
led = AuditLedger()
for step in ("import", "validate", "value"):
    led.record(step, "analyst", {"asset": "NBO-OFF-1"})
print("entries verified:", led.verify())
led.entries[1]["payload"]["asset"] = "edited"
try:
    led.verify()
except GovernanceError as e:
    print("tamper detected:", e)
```

*Verified output (executed at build, 0.00s):*

```text
history: [{'step': 'reprojected to UTM 37S', 'by': 'gis-pipeline'}] | original untouched: [] | age at 2026-06-30: 61 days
fingerprint stable under key order: True
entries verified: 3
tamper detected: audit ledger corrupted at seq 1
```

**Labs:** use case 1 (labs 1–50) rebuilds currency-safe money, unit conversion, evidence promotion rules, provenance
history and the hash chain.

---

## Chapter 2 — The shared property ontology

### 2.1 One connected model

`PropertyGraph` holds 143 entity kinds in seven groups:
- land and property;
- ownership and investment;
- market;
- building and engineering;
- facility;
- urban;
- computation and governance.

A relation schema lists the legal edges. Rules run on every write:
- an asking price can never be stored as a `SaleTransaction`, which needs a registered transaction or agreed sale;
- a `Valuation` must be a professional or automated opinion, never a simulation;
- spatial entities with geometry need a CRS;
- monetary attributes need a currency;
- the ownership shares of an asset cannot exceed 100%;
- a beneficial owner needs a lawful-basis reference;
- evidence promotion needs a governed act, and every update is appended to the entity's history.

```python
from quflow_property.ontology import PropertyGraph, KIND_DOMAIN, DOMAINS
from quflow_property.core import ValidationError
P = lambda e, **k: Provenance("course", e, **k)
print({d: len(k) for d, k in DOMAINS.items()}, "total", len(KIND_DOMAIN))
g = PropertyGraph()
g.add("Property", "NBO-OFF-1", P(E.REGISTERED, currency="KES"), value=2.4e9)
g.add("Building", "B1", P(E.SURVEYED), gfa_m2=6000)
g.relate("B1", "part_of", "NBO-OFF-1")
for kind, ev, extra in (("SaleTransaction", E.MARKET_OBSERVATION, {"price": 2.6e9, "observation_type": "asking_price"}),
                        ("Valuation", E.SIMULATION, {}), ("Parcel", E.SURVEYED, {"geometry": "POLYGON(...)"}),
                        ("BeneficialOwner", E.REGISTERED, {})):
    try:
        g.add(kind, f"x_{kind}", P(ev, currency="KES"), **extra)
    except (GovernanceError, ValidationError) as e:
        print(f"refused {kind}: {e}")
```

*Verified output (executed at build, 0.32s):*

```text
{'land_property': 22, 'ownership_investment': 19, 'market': 21, 'building_engineering': 20, 'facility': 21, 'urban': 20, 'computation_governance': 20} total 143
refused SaleTransaction: a sale transaction must be a completed deal (registered or agreed sale), not 'asking_price'; store asking prices as Listing
refused Valuation: Valuation cannot hold simulation_result
refused Parcel: Parcel x_Parcel has geometry but no CRS
refused BeneficialOwner: beneficial ownership may be recorded only with a lawful-basis reference
```

### 2.2 Ownership look-through

Funds own joint ventures, which own properties. The effective economic share of a property reachable from a holder
is the sum, over ownership paths, of the product of shares along each path.

  share(fund → JV → property) = 0.6 × 0.5 = 0.3

```python
g.add("Fund", "FUND-I", P(E.CONTRACTUAL)); g.add("JointVenture", "JV-1", P(E.CONTRACTUAL))
g.add("Property", "MSA-IND-1", P(E.REGISTERED))
g.relate("FUND-I", "owns", "JV-1", share=0.6); g.relate("JV-1", "owns", "NBO-OFF-1", share=0.5)
g.relate("FUND-I", "owns", "MSA-IND-1", share=1.0)
print(g.ownership_lookthrough("FUND-I"))
try:
    g.relate("FUND-I", "owns", "NBO-OFF-1", share=0.6)
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
{'NBO-OFF-1': 0.3, 'MSA-IND-1': 1.0}
refused: ownership of NBO-OFF-1 would exceed 100 % (110.0%)
```

### 2.3 Integrity checks and governed updates

`validate()` finds the following:
- leases without a tenant, or ending before they start;
- units on no floor;
- proposals on parcels with no surveyed boundary;
- floor areas that do not reconcile with gross floor area (a 2% tolerance);
- recommendations without a source result;
- quarantined records.

```python
for i, a in enumerate((2000, 2000, 1500)):
    g.add("Floor", f"F{i}", P(E.SURVEYED), area_m2=a); g.relate(f"F{i}", "part_of", "B1")
g.add("Lease", "L1", P(E.CONTRACTUAL), start=2025.0, end=2024.0)
print(g.validate())
g.add("Valuation", "AVM-7", P(E.AUTOMATED_ESTIMATE, currency="KES"), value=2.35e9)
try:
    g.update("AVM-7", "promote", "analyst", evidence=E.PROFESSIONAL_VALUATION)
except GovernanceError as e:
    print("refused:", e)
v = g.update("AVM-7", "reviewed and adopted", "registered valuer VRB/0412", evidence=E.PROFESSIONAL_VALUATION, governed_act="review 2026-06-30")
print(v.provenance.evidence.value, "| history:", v.history[-1]["step"], "| snapshot", g.snapshot()[:12])
```

*Verified output (executed at build, 0.00s):*

```text
['Lease L1 ends before it starts', 'Lease L1 has no tenant', 'Building B1: floors sum to 5500 m² but GFA is 6000 m²']
refused: changing evidence to professional_valuation_opinion requires: signed review by a qualified valuer
professional_valuation_opinion | history: reviewed and adopted | snapshot cc7cbacfbe3c
```

The floors sum to 5,500 m² against a GFA of 6,000. That is an 8% gap, well beyond the 2% tolerance, so the register
needs re-measuring under one consistent standard (for example IPMS) before any rent-per-m² analysis.

**Labs:** use case 2 (labs 51–100) builds the evidence admissibility table, ownership look-through, integrity
validation and governed updates.

---

# Part 2 — Portfolio and investment intelligence (§7)

## Chapter 3 — Property finance from first principles

### 3.1 Time value of money

A shilling today is worth more than a shilling next year, because it can be invested. With a discount rate r per
period, a cash flow CFₜ at the end of period t is worth CFₜ/(1+r)ᵗ today:

  NPV(r) = Σₜ CFₜ / (1+r)ᵗ

The **internal rate of return** is the rate that makes NPV zero. It is unique when the cash flows change sign exactly
once (Descartes' rule of signs). With more sign changes there can be several IRRs, and quoting one of them is
misleading. The SDK counts sign changes and returns every root, so the ambiguity is visible.

**MIRR** removes the ambiguity. It finances negative flows at the finance rate f and reinvests positive flows at the
reinvestment rate g:

  MIRR = (FV₊(g) / PV₋(f))^(1/n) − 1

```python
from quflow_property import finance as F
cf = [-100, 10, 10, 10, 10, 110]
print("NPV@8%:", round(F.npv(0.08, cf), 4), "| IRR:", round(F.irr(cf), 6), "| multiple:", F.equity_multiple(cf),
      "| payback:", F.payback_period(cf), "| discounted payback:", round(F.payback_period(cf, 0.08), 3))
odd = [-100, 230, -132]   # two sign changes: a refurbishment that pays back then needs re-investment
print("sign changes:", F.sign_changes(odd), "| all IRRs:", [round(float(x), 4) for x in F.all_irrs(odd)],
      "| MIRR(8%, 8%):", round(F.mirr(odd, 0.08, 0.08), 4))
```

*Verified output (executed at build, 0.01s):*

```text
NPV@8%: 7.9854 | IRR: 0.1 | multiple: 1.5 | payback: 4.545454545454545 | discounted payback: 4.893
sign changes: 2 | all IRRs: [0.1, 0.2] | MIRR(8%, 8%): 0.0795
```

At 8% the bond-like stream has NPV ≈ 7.99 and an IRR of exactly 10%. The coupon equals 10% of the outlay, so the IRR
*must* be 10%. That gives a self-check you can do in your head.

The second stream has two sign changes and **two** IRRs, 10% and 20%. Both make NPV zero, so neither is "the" return.
The MIRR at 8% (≈ 7.95%) is below the 8% cost of capital. The project destroys value, which no single quoted IRR
would have told you. The payback is 4.55 years undiscounted and 4.89 years discounted.

### 3.2 From rent to net operating income

| Line | Formula |
|---|---|
| Potential gross rent (PGR) | Σ contracted or market rent on all space |
| Effective gross income (EGI) | PGR·(1−vacancy)·(1−credit loss) + other income |
| Net operating income (NOI) | EGI − operating expenses |
| Cap rate | NOI / value |
| Gross yield | annual rent / price |
| Net yield | NOI / (price + acquisition costs) |
| Cash-on-cash | before-tax cash flow / equity |

NOI excludes debt service, depreciation and income tax. Capital reserves sit "below the line" unless a market
convention places them in OpEx, and that convention must be stated. Metrics are only comparable on the same **basis**:
cash or accrual, levered or unlevered, pre- or post-tax, period and currency. `assert_comparable` refuses mixed bases.

```python
egi = F.effective_gross_income(60_000_000, 0.08, 0.02, other_income=1_500_000)
n = F.noi(60_000_000, 0.08, 14_000_000, 0.02, 1_500_000)
print(f"EGI {egi:,.0f} | NOI {n:,.0f} | cap rate at 520M: {F.cap_rate(n, 520e6):.4f} | opex ratio {F.opex_ratio(14e6, egi):.3f}")
try:
    F.assert_comparable(F.MetricBasis(), F.MetricBasis(leverage="levered"))
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
EGI 55,596,000 | NOI 41,596,000 | cap rate at 520M: 0.0800 | opex ratio 0.252
refused: metrics are on incompatible bases: {'leverage': ('unlevered', 'levered')}
```

### 3.3 Debt: annuities, schedules and loan sizing

A level-payment loan of principal P at periodic rate r over n periods pays:

  PMT = P·r / (1 − (1+r)⁻ⁿ)

Lenders size a loan by the **most restrictive** of three tests:

| Test | Formula | Loan it allows |
|---|---|---|
| LTV | L/V ≤ LTV_max | V·LTV_max |
| DSCR | NOI / debt service ≥ DSCR_min | (NOI/DSCR_min)/PMT(1, r, n) |
| Debt yield | NOI / L ≥ DY_min | NOI/DY_min |

```python
print(f"PMT on 300M at 11% over 20y: {F.annuity_payment(300e6, 0.11, 20):,.0f}")
sch = F.amortisation_schedule(300e6, 0.11, 20, interest_only_periods=2)
print(f"year-1 interest {sch['interest'][0]:,.0f} principal {sch['principal'][0]:,.0f} | year-3 payment {sch['payment'][2]:,.0f} | final balance {sch['balance'][-1]:,.2f}")
sz = F.max_loan(n, 520e6, 0.11, 20, max_ltv=0.6, min_dscr=1.35, min_debt_yield=0.12)
print({k: (round(v) if isinstance(v, float) else v) for k, v in sz.items()})
```

*Verified output (executed at build, 0.00s):*

```text
PMT on 300M at 11% over 20y: 37,672,691
year-1 interest 33,000,000 principal 0 | year-3 payment 38,952,861 | final balance 0.00
{'loan': 245364886, 'binding': 'dscr', 'by_ltv': 312000000, 'by_dscr': 245364886, 'by_debt_yield': 346633333}
```

The DSCR test binds. At an 11% rate, the income supports less debt than the 60% LTV would allow. Rising rates shrink
loans through DSCR long before values fall far enough for LTV to bind.

### 3.4 The acquisition pro forma

`ProForma` builds the standard hold-period model:
- rent grows at g and is reduced by vacancy and credit loss;
- OpEx grows at its own rate, and a capex reserve is deducted;
- the exit is priced on the **forward** (year hold+1) NOI at the exit cap rate, net of selling costs;
- optional amortising debt adds levered IRR, multiple, minimum DSCR and year-1 cash-on-cash.

```python
import dataclasses
pf = F.ProForma(price=520e6, acquisition_cost_rate=0.06, year1_potential_rent=60e6, rent_growth=0.04, vacancy_rate=0.08,
                opex_year1=14e6, opex_growth=0.05, capex_reserve=1.5e6, hold_years=7, exit_cap_rate=0.095,
                selling_cost_rate=0.025, loan_ltv=0.5, loan_rate=0.11, amort_years=20)
out = pf.run()
print(f"going-in cap {out['going_in_cap']:.4f} | exit value {out['exit_value']:,.0f}")
print(f"unlevered IRR {out['unlevered_irr']:.4f} x{out['unlevered_multiple']:.2f} | levered IRR {out['levered_irr']:.4f} x{out['levered_multiple']:.2f} | min DSCR {out['dscr_min']:.2f}")
```

*Verified output (executed at build, 0.00s):*

```text
going-in cap 0.0792 | exit value 557,263,456
unlevered IRR 0.0782 x1.55 | levered IRR 0.0528 x1.39 | min DSCR 1.26
```

Leverage at 11% *lowers* the IRR here. Positive leverage needs the unlevered return to exceed the cost of debt, and an
11% loan against a 7.8% unlevered return is strongly negative leverage. The minimum DSCR of 1.26 would also fail a
1.35 covenant. This is the most common error in high-rate
markets.

### 3.5 Sensitivity: grids and tornadoes

```python
import numpy as np
grid = F.sensitivity_grid(pf, "exit_cap_rate", [0.085, 0.095, 0.105], "rent_growth", [0.02, 0.04, 0.06])
print(np.round(grid, 4))
for row in F.tornado(pf, {"exit_cap_rate": (0.085, 0.105), "rent_growth": (0.02, 0.06), "vacancy_rate": (0.04, 0.15),
                          "opex_growth": (0.03, 0.08)})[:4]:
    print(f"  {row['input']:<15} low {row['low']:.4f} high {row['high']:.4f} swing {row['swing']:.4f}")
```

*Verified output (executed at build, 0.02s):*

```text
[[0.0633 0.0907 0.1171]
 [0.0512 0.0782 0.1042]
 [0.0407 0.0674 0.093 ]]
  rent_growth     low 0.0512 high 0.1042 swing 0.0531
  vacancy_rate    low 0.0894 high 0.0575 swing 0.0319
  exit_cap_rate   low 0.0907 high 0.0674 swing 0.0234
  opex_growth     low 0.0848 high 0.0664 swing 0.0184
```

**Labs:** use case 3 (labs 101–150) builds NPV/IRR/MIRR, NOI, loan sizing, the pro forma and tornadoes.

---

## Chapter 4 — Portfolio representation, risk and allocation

### 4.1 A portfolio in one reporting currency

`Portfolio` holds `Asset`s at an economic share (the look-through from Chapter 2) and translates each currency with a
**sourced** FX rate. A rate without a named source is refused. The summary reports:
- value, NOI, debt, LTV and yield;
- the mix by type, market, liquidity and energy rating;
- the value-weighted climate exposure;
- the share of NOI by tenant.

```python
from quflow_property.investment import Asset, Portfolio
from quflow_property.core import CurrencyError
pt = Portfolio("East Africa Core", "KES", fx={"USD": (129.5, "CBK mid 2026-06-30 (illustrative)"), "UGX": (0.035, "")})
pt.add(Asset("NBO-OFF-1", "office", "Nairobi", 2.4e9, 2.1e8, "KES", energy_rating="D", climate_risk=0.2,
             tenants={"BankCo": 0.45, "TelcoA": 0.30, "others": 0.25}, debt=9e8), share=0.3)
pt.add(Asset("MSA-IND-1", "industrial", "Mombasa", 8.5e6, 7.9e5, "USD", liquidity="low", energy_rating="B",
             climate_risk=0.6, tenants={"LogiCo": 1.0}))
pt.add(Asset("NBO-RES-2", "residential", "Nairobi", 1.1e9, 7.2e7, "KES", liquidity="high", energy_rating="C"))
s = pt.summary()
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in s.items() if k not in ("by_type", "by_market", "by_liquidity", "by_energy", "tenant_share")})
print("by type:", {k: round(v, 3) for k, v in s["by_type"].items()}, "| tenants:", {k: round(v, 3) for k, v in s["tenant_share"].items()})
try:
    pt.add(Asset("KLA-RET-1", "retail", "Kampala", 3e10, 2.6e9, "UGX")); pt.summary()
except CurrencyError as e:
    print("refused:", e)
pt.holdings.pop()
```

*Verified output (executed at build, 0.01s):*

```text
{'value': 2920750000.0, 'noi': 237305000.0, 'debt': 270000000.0, 'ltv': 0.0924, 'yield': 0.0812, 'climate_weighted': 0.2754, 'currency': 'KES'}
by type: {'industrial': 0.377, 'office': 0.247, 'residential': 0.377} | tenants: {'LogiCo': 0.431, 'BankCo': 0.119, 'TelcoA': 0.08, 'others': 0.066}
refused: no sourced FX rate UGX->KES
```

### 4.2 Concentration

The Herfindahl–Hirschman index of shares sᵢ is HHI = Σ sᵢ². Its reciprocal 1/HHI is the **effective number** of
equal-weighted holdings. Ten assets where one is half the portfolio behave like about three and a half.

```python
from quflow_property import portfolio as PF
vals = [500, 100, 80, 70, 60, 50, 50, 40, 30, 20]
sh = np.array(vals) / sum(vals)
print("HHI", round(PF.hhi(sh), 4), "effective N", round(PF.effective_number(sh), 2), "top-3", round(PF.top_n_share(sh, 3), 3))
print({k: (round(float(v), 4) if not isinstance(v, str) else v) for k, v in PF.concentration_report(vals, {"type": ["office"] * 4 + ["retail"] * 3 + ["industrial"] * 3}, top_n=2)["type"].items()})
```

*Verified output (executed at build, 0.00s):*

```text
HHI 0.2828 effective N 3.54 top-3 0.68
{'hhi': 0.5962, 'effective_n': 1.6773, 'top2': 0.91, 'largest': 'office', 'largest_share': 0.75}
```

### 4.3 Appraisal smoothing

Valuers anchor on the previous valuation, so appraisal-based returns are autocorrelated and too smooth. Geltner's
first-order desmoothing recovers the underlying returns:

  rₜ = (r*ₜ − φ r*ₜ₋₁) / (1 − φ)

Here φ is the lag-1 autocorrelation. The desmoothed series is more volatile. Mixing smoothed property risk with
marked-to-market equity risk would otherwise over-allocate to property.

```python
rng = np.random.default_rng(3)
true = rng.normal(0.02, 0.05, 60)
app = np.zeros(60); app[0] = true[0]
for t in range(1, 60):
    app[t] = 0.6 * app[t - 1] + 0.4 * true[t]
d = PF.desmooth(app)
print(f"phi {d['phi']:.3f} | vol ratio desmoothed/appraisal {d['vol_ratio']:.2f} | appraisal vol {app.std(ddof=1):.4f} true vol {true.std(ddof=1):.4f}")
d6 = PF.desmooth(app, phi=0.6)
print(f"with the true phi 0.6: desmoothed vol {d6['returns'].std(ddof=1):.4f}")
```

*Verified output (executed at build, 0.01s):*

```text
phi 0.385 | vol ratio desmoothed/appraisal 1.46 | appraisal vol 0.0261 true vol 0.0540
with the true phi 0.6: desmoothed vol 0.0528
```

The smoothing really happened, with φ = 0.6. On 60 observations the estimated φ is only 0.385, because lag-1
autocorrelation is biased towards zero in short samples. Desmoothing with the estimate recovers some of the hidden
volatility but not all of it. Desmoothing with the true φ recovers almost all of it. In practice, use a φ estimated on
a long series, or one from transaction-based index research, and report the φ you used.

### 4.4 Tail risk: VaR, CVaR and stress tests

For a loss sample at confidence α:
- **VaR_α** is the α-quantile of losses.
- **CVaR_α** (expected shortfall) is the average loss beyond it. The Rockafellar–Uryasev form is
  CVaR = VaR + E[(L−VaR)⁺]/(1−α).

CVaR is coherent (sub-additive), so diversification never appears to increase it. That is not true of VaR.

```python
L = rng.normal(0, 1, 10000)
r = PF.var_cvar(L, 0.95)
print(f"VaR95 {r['VaR']:.3f} (normal theory 1.645) | CVaR95 {r['CVaR']:.3f} (normal theory 2.063)")
print(PF.stress_test([2.4e9, 1.1e9, 1.1e9], {"type": ["office", "residential", "industrial"], "market": ["Nairobi", "Nairobi", "Mombasa"]},
                     {"office_repricing": {"type:office": -0.20}, "nairobi_shock": {"market:Nairobi": -0.10, "type:office": -0.05}}))
```

*Verified output (executed at build, 0.00s):*

```text
VaR95 1.647 (normal theory 1.645) | CVaR95 2.049 (normal theory 2.063)
{'office_repricing': {'value_before': 4600000000.0, 'value_after': 4120000000.0, 'loss': 480000000.0, 'loss_pct': 0.10434782608695647}, 'nairobi_shock': {'value_before': 4600000000.0, 'value_after': 4130000000.0, 'loss': 470000000.0, 'loss_pct': 0.10217391304347823}}
```

### 4.5 Optimal allocation under a mandate

Real mandates restrict:
- the shares by type and by market;
- the maximum single-asset share;
- liquidity, energy rating and climate exposure;
- the minimum income yield;
- all-or-nothing deals and minimum tickets.

`allocate` solves the problem as a MILP with HiGHS. Each share is linearised, for example:

  Σ_{liquid} x ≥ ℓ·Σ x  ⇔  Σ ((1−ℓ)·[liquid] − ℓ·[not liquid])·x ≥ 0

so every cap is an exact constraint rather than a penalty.

```python
from quflow_property.investment import Opportunity, Mandate, allocate
opps = [Opportunity("A-office", 600, 0.13, 0.08, "office", "Nairobi", "medium", "D", 0.2),
        Opportunity("B-logistics", 500, 0.12, 0.09, "industrial", "Mombasa", "low", "B", 0.6, divisible=False),
        Opportunity("C-resi", 400, 0.11, 0.07, "residential", "Nairobi", "high", "C", 0.1),
        Opportunity("D-retail", 300, 0.14, 0.10, "retail", "Kampala", "medium", "F", 0.3, min_ticket=150),
        Opportunity("E-reit", 300, 0.10, 0.06, "office", "Nairobi", "high", "B", 0.1)]
m = Mandate(budget=1500, max_type={"office": 0.45}, max_market={"Nairobi": 0.6}, min_liquid_share=0.2,
            max_single_share=0.35, max_low_energy_share=0.25, max_climate_weighted=0.3, min_income_yield=0.075)
res = allocate(opps, m)
print(res.summary()); print({k: round(v, 1) for k, v in res.details["allocation"].items()},
      "| return", round(res.details["portfolio_return"], 4), "| income", round(res.details["portfolio_income"], 4))
bad = allocate(opps, dataclasses.replace(m, min_liquid_share=0.6, min_invested_share=0.9))
print(bad.status.value, "| IIS:", [i["constraint"] for i in bad.details["why"]["iis"]])
```

*Verified output (executed at build, 1.15s):*

```text
OPTIMAL via HiGHS (objective 176, gap 0.00%; proven=True)
{'A-office': 200.0, 'B-logistics': 500.0, 'C-resi': 400.0, 'D-retail': 150.0, 'E-reit': 250.0} | return 0.1173 | income 0.0793
INFEASIBLE | IIS: ['deploy', 'liquidity']
```

The logistics deal is indivisible at 500. That is 33% of the budget, within the 35% single-asset cap, so the solver
can take it whole. When the mandate is impossible (at least 60% liquid *and* 90% deployed, with only 700 of liquid
stock), the answer is INFEASIBLE. The irreducible infeasible subset names exactly which constraints conflict.

### 4.6 Mean–variance, mean–CVaR and rebalancing

| Model | Problem | Solver | Proof |
|---|---|---|---|
| Mean–variance | max μᵀw − (λ/2)wᵀΣw over the budget simplex with bounds | accelerated projected gradient | fixed-point residual |
| Mean–CVaR | min ζ + Σ uₛ/((1−α)S), uₛ ≥ −rₛᵀw − ζ | LP | LP duality |
| Rebalancing | adds w = w_old + b − s and a cost c·(b+s) in every scenario | LP | LP duality |

```python
mu = np.array([0.10, 0.12, 0.08, 0.14]); vol = np.array([0.12, 0.18, 0.08, 0.25])
C = np.array([[1, .5, .3, .4], [.5, 1, .2, .5], [.3, .2, 1, .2], [.4, .5, .2, 1]]) * np.outer(vol, vol)
mv = PF.mean_variance(mu, C, risk_aversion=4, ub=[0.5] * 4)
print("MV:", mv.status.value, np.round(mv.x, 3), "| risk contributions:", np.round(PF.risk_contributions(mv.x, C), 4))
Rs = rng.multivariate_normal(mu, C, 400)
from quflow_property.investment import rebalance_cvar
rb = rebalance_cvar(Rs, [0.25] * 4, [0.01, 0.02, 0.005, 0.03], alpha=0.95, min_return=0.09)
print("rebalance:", rb.status.value, np.round(rb.details["weights"], 3), "turnover", round(rb.details["turnover"], 3), "cost", round(rb.details["cost"], 5))
print("sample means:", np.round(Rs.mean(0), 4))
hard = rebalance_cvar(Rs, [0.25] * 4, [0.01, 0.02, 0.005, 0.03], min_return=0.095)
print("target 9.5%:", hard.status.value, "| IIS:", [i["constraint"] for i in hard.details["why"]["iis"]])
```

*Verified output (executed at build, 3.16s):*

```text
MV: OPTIMAL [0.291 0.204 0.348 0.157] | risk contributions: [0.0269 0.0289 0.0148 0.0301]
rebalance: OPTIMAL [0.312 0.25  0.25  0.188] turnover 0.125 cost 0.00249
sample means: [0.0926 0.1013 0.0749 0.104 ]
target 9.5%: INFEASIBLE | IIS: ['flow0', 'flow1', 'flow2', 'flow3', 'budget', 'return']
```

Look at the sample means. The best single asset returns about 10.4%, but moving the equal-weight book into it costs
3% of every unit bought. A 9.5% net target is therefore unreachable. The IIS is the `return` constraint together with
the identities that make it binding: the four flow balances w = w_old + b − s and the budget. The
cure is either a lower target or cheaper execution. It is not to drop the cost model.

**Labs:** use case 4 (labs 151–200) builds portfolios, concentration, desmoothing, VaR/CVaR, stress tests and
mandate MILPs.

---

## Chapter 5 — Development appraisal and capital allocation

### 5.1 The development appraisal

A developer spends on land and construction over time and receives a **gross development value** (GDV) at the end:
either sales revenue, or stabilised NOI / exit cap.

| Item | Formula |
|---|---|
| Construction | hard cost × (1 + soft) × (1 + contingency) |
| Drawdown | an S-curve, cumulative 3s² − 2s³ |
| Finance | interest on the balance, with draws at mid-period, plus lease-up carry |
| Profit | GDV·(1 − selling costs) − total cost |

The developer's hurdle is usually profit on cost (or on GDV).

The **residual land value** is the largest land price that still meets the hurdle. Profit falls monotonically as land
rises, so bisection finds it to any precision.

```python
from quflow_property.investment import Development, s_curve, strategy_comparison
print("S-curve (8 quarters):", np.round(s_curve(8), 4), "sum", s_curve(8).sum())
dv = Development(land=180e6, land_cost_rate=0.04, hard_cost=900e6, soft_cost_rate=0.12, contingency_rate=0.05,
                 build_periods=8, finance_rate=0.13, stabilised_noi=1.6e8, exit_cap=0.10)
ap = dv.appraise()
print({k: (round(float(v) / 1e6, 1) if abs(v) > 10 else round(float(v), 4)) for k, v in ap.items() if v is not None})
rlv = dv.residual_land_value(0.15)
print(f"residual land value @15% profit on cost: {rlv / 1e6:,.1f}M | check: {dv.appraise(rlv)['profit_on_cost']:.6f}")
```

*Verified output (executed at build, 0.01s):*

```text
S-curve (8 quarters): [0.043  0.1133 0.1602 0.1836 0.1836 0.1602 0.1133 0.043 ] sum 1.0
{'gdv': 1600.0, 'land_total': 187.2, 'construction': 1058.4, 'finance': 282.0, 'total_cost': 1527.6, 'profit': 40.4, 'profit_on_cost': 0.0265, 'profit_on_gdv': 0.0253, 'development_yield': 0.1047}
residual land value @15% profit on cost: 63.8M | check: 0.150000
```

The appraisal is sobering:
- At 13% finance over eight quarters plus lease-up, interest is about 282M.
- The scheme earns only 2.6% on cost.
- The development yield (stabilised NOI / total cost) is 10.5%, barely above the 10% exit cap, which leaves no margin
  for the risk taken.
- At a 15% hurdle the scheme can afford only about 64M for land, not 180M.

That is how residual valuation tells a landowner what a site is actually worth to a developer today.

### 5.2 Seven strategies on one convention

§7.7 compares:
- acquire and hold;
- acquire and refurbish;
- reposition;
- develop and lease;
- develop and sell;
- dispose;
- retain and optimise.

They are only comparable on one convention: year-0 outlay, annual NOI, and exit at the same horizon on forward NOI at
one exit cap and one discount rate.

```python
dv2 = dataclasses.replace(dv, sales_revenue=1.75e9)
for r in strategy_comparison(price=1.2e9, noi=1.1e8, hold=8, exit_cap=0.095, rate=0.13, refurb_cost=2.5e8, refurb_uplift=0.35,
                             dev=dv2, sell_now=1.3e9, opt_saving=8e6, opt_cost=3e7):
    print(f"  {r['strategy']:<22} NPV {r['npv'] / 1e6:>8,.1f}M  IRR {('%.4f' % r['irr']) if r['irr'] is not None else '   —  '}  x{r['multiple']:.2f}")
```

*Verified output (executed at build, 0.00s):*

```text
  dispose                NPV    100.0M  IRR    —    x1.08
  reposition             NPV    -55.8M  IRR 0.1220  x2.06
  develop_and_sell       NPV    -57.0M  IRR 0.1125  x1.38
  retain_and_optimise    NPV    -82.6M  IRR 0.1168  x2.01
  acquire_and_hold       NPV   -130.4M  IRR 0.1084  x1.92
  acquire_and_refurbish  NPV   -137.5M  IRR 0.1126  x2.04
  develop_and_lease      NPV   -142.1M  IRR 0.1112  x2.16
```

At a 13% required return, every hold strategy with a 9.5% exit cap has a negative NPV. The cleanest action is to
**dispose** at 1.3 billion, above the 1.2 billion price.

The ranking is by NPV at the common rate. IRR can rank differently, because IRR ignores scale. A small high-IRR
project can add less value than a large one with a lower IRR.

### 5.3 Multi-year capital programmes

Choose the start year of each project to maximise the NPV of benefits net of cost, subject to:
- annual budgets;
- precedences;
- mutually exclusive options;
- statutory or safety work that **must** start by a deadline.

Deadlines are hard constraints (kind `safety`). They are never traded against NPV.

```python
from quflow_property.investment import CapexProject, capital_programme
projects = [CapexProject("fire-doors", "NBO-OFF-1", [40], 0, "maintenance", mandatory_by=1),
            CapexProject("lifts", "NBO-OFF-1", [60, 60], 30, "improvement"),
            CapexProject("chiller", "NBO-OFF-1", [90], 22, "retrofit", exclusive="hvac"),
            CapexProject("vrf", "NBO-OFF-1", [70, 30], 25, "retrofit", exclusive="hvac"),
            CapexProject("bms", "NBO-OFF-1", [25], 9, "retrofit", requires=("chiller",)),
            CapexProject("pv", "MSA-IND-1", [55], 11, "retrofit")]
cp = capital_programme(projects, years=5, budget=[100, 100, 80, 80, 80], rate=0.12)
print(cp.summary()); print("starts:", cp.details["starts"], "| spend:", cp.details["spend"], "| deferred:", cp.details["deferred"])
```

*Verified output (executed at build, 0.03s):*

```text
OPTIMAL via HiGHS (objective 125.623, gap 0.00%; proven=True)
starts: {'fire-doors': 1, 'lifts': 1, 'chiller': 0, 'bms': 3, 'pv': 3} | spend: [90, 100, 60, 80, 0] | deferred: ['vrf']
```

The capital programme follows the rules:
- the mandatory fire doors start by year 1;
- only one of the mutually exclusive HVAC options (the chiller) is chosen;
- the BMS waits until the chiller is complete;
- every year stays within budget.

**Labs:** use case 5 (labs 201–250) builds S-curves, appraisals, residual land value, strategy comparison and capital
programmes.

---

# Part 3 — Valuation and market intelligence (§8, §22)

## Chapter 6 — The three approaches to value

### 6.1 Value is an opinion supported by evidence

Market value is the estimated amount for which a property would exchange on the valuation date, between a willing
buyer and a willing seller, in an arm's-length transaction after proper marketing.

The three classical approaches each read a different kind of evidence:

| Approach | Evidence | Best for |
|---|---|---|
| Sales comparison | completed transactions of similar property | homes, active markets |
| Income | rents, leases, yields | let commercial property |
| Cost | replacement cost and depreciation | special-purpose, thin markets |

Residual land value (Chapter 5) is a fourth method for development sites.

Every result of these approaches is a **financial estimate**. It becomes a professional valuation only when a
qualified valuer adopts and signs it (Chapter 8).

### 6.2 Evidence for this part

`synthetic_market` generates a SYNTHETIC city 10 km × 10 km with a known log-price process:

  ln p = 11.2 + 0.85 ln(floor area) + 0.08 ln(land) − 0.006·age + 0.05·condition + 0.03·amenities + type + location + 0.045·(t − 2018) + ε,  ε ~ N(0, 0.12²)

It contains a location premium centred at (3 km, 7 km). About 20% of records are asking prices, set 8% above the
eventual deal, and about 25% of properties sell twice. Because the truth is known, we can check every method against
it.

```python
from quflow_property.valuation.approaches import (synthetic_market, repeat_sales_index, Subject, AdjustmentRates,
    select_comparables, adjustment_grid, direct_capitalisation, LeaseRow, dcf_valuation, CostInputs, cost_approach,
    residual_land, reconcile)
obs = synthetic_market(600, seed=4)
from collections import Counter
print(len(obs), "observations |", Counter(o.type.value for o in obs), "| repeat-sold properties:",
      sum(1 for v in Counter(o.property_id for o in obs).values() if v > 1))
```

*Verified output (executed at build, 0.06s):*

```text
729 observations | Counter({'registered_transaction': 601, 'asking_price': 128}) | repeat-sold properties: 129
```

### 6.3 Sales comparison: selecting comparables

A comparable is **eligible** only if all of the following hold:
- it is a completed deal (asking prices are not evidence of value unless the valuer explicitly admits them, and then
  they carry a listing discount);
- it is the same type;
- it lies within the radius;
- it falls inside the evidence window, before the valuation date.

Eligible deals are ranked by a similarity score:

  score = d/R + |ln(Aₒ/Aₛ)| + |ageₒ − ageₛ|/20 + |condₒ − condₛ|/4 + Δt/T

Every rejection keeps its reasons, so the valuer can audit what the model did *not* use.

```python
subj = Subject(x=3200, y=6800, property_type="apartment", floor_area=120, land_area=120, age=8, condition=4, amenities=3, date=2023.9)
sel = select_comparables(subj, obs, k=6, radius=2000, max_age_years=3)
for e in sel["explanations"]:
    print(" ", e)
reasons = Counter(r for _, rs in sel["rejected"] for r in rs if "m away" not in r and "date" not in r)
print("rejection reasons (excluding distance/date):", dict(reasons))
```

*Verified output (executed at build, 0.00s):*

```text
  {'id': 'O200', 'distance_m': 1215.9, 'similarity_score': 1.723, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
  {'id': 'O102', 'distance_m': 1544.6, 'similarity_score': 1.866, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
  {'id': 'O720', 'distance_m': 1927.3, 'similarity_score': 1.92, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
  {'id': 'O180', 'distance_m': 769.1, 'similarity_score': 2.117, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
  {'id': 'O244', 'distance_m': 612.2, 'similarity_score': 2.312, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
  {'id': 'O598', 'distance_m': 1450.9, 'similarity_score': 2.321, 'why': 'closest by distance, size, age, condition and recency among eligible deals'}
rejection reasons (excluding distance/date): {'different property type': 395, 'asking_price is not a completed transaction': 128}
```

### 6.4 The adjustment grid

Each comparable is adjusted to the subject in log space, so adjustments add:

  ln p̂ₛ = ln pₒ + time + β_size·ln(Aₛ/Aₒ) + β_age·(ageₛ − ageₒ) + β_cond·Δcond + β_amen·Δamen [+ ln(1 − listing discount)]

- **Net** adjustment is the sum of the adjustments; **gross** is the sum of their absolute values.
- A comparable needing more than 40% gross adjustment is not really comparable, so it is rejected.
- The reconciled value weights each comparable by 1/(gross + 0.01): the least-adjusted evidence counts most.
- Time adjustment uses a market index, the subject of the next chapter.

```python
periods = [2018, 2019, 2020, 2021, 2022, 2023]
idx = repeat_sales_index(obs, periods)
grid = adjustment_grid(subj, sel["comparables"], index=idx)
for r in grid["rows"]:
    print(f"  {r['id']:<5} price {r['price']:>12,.0f}  time {r['adj_time']:+.3f} size {r['adj_size']:+.3f} age {r['adj_age']:+.3f} "
          f"cond {r['adj_condition']:+.3f} amen {r['adj_amenities']:+.3f}  gross {r['gross']:.3f} -> {r['adjusted_price']:>12,.0f}")
print(f"reconciled {grid['value']:,.0f} | range {grid['range'][0]:,.0f}–{grid['range'][1]:,.0f} | CV {grid['dispersion_cv']:.3f} | rejected {len(grid['rejected'])}")
import math
truth = math.exp(11.2 + 0.85 * math.log(120) + 0.08 * math.log(120) - 0.006 * 8 + 0.05 * 4 + 0.03 * 3
                 + 0.35 * math.exp(-((3200 - 3000) ** 2 + (6800 - 7000) ** 2) / 2 / 2500 ** 2) - 0.15 * 0.32 + 0.045 * 5.9)
print(f"noise-free model price of the subject: {truth:,.0f} | ratio {grid['value'] / truth:.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
  O200  price    9,208,620  time +0.112 size +0.152 age +0.006 cond +0.000 amen +0.000  gross 0.270 ->   12,066,177
  O102  price   14,185,463  time +0.000 size -0.121 age +0.029 cond +0.100 amen +0.090  gross 0.340 ->   15,650,481
  O720  price   20,048,779  time +0.021 size -0.189 age -0.018 cond -0.050 amen +0.060  gross 0.338 ->   16,813,959
  O180  price    9,329,069  time +0.021 size -0.057 age +0.058 cond +0.150 amen +0.090  gross 0.376 ->   12,127,936
reconciled 14,088,994 | range 12,066,177–16,813,959 | CV 0.172 | rejected 2
noise-free model price of the subject: 14,071,112 | ratio 1.001
```

### 6.5 The income approach

**Direct capitalisation** gives V = NOI / cap rate. It suits stabilised assets with level income.

**Discounted cash flow** values each lease separately:
- While the lease runs, rent is passing rent × (1 + escalation)ᵗ.
- In the year of expiry, the expected rent is the market rent × [p_renew + (1 − p_renew)·(1 − downtime)], minus the
  expected reletting cost.
- After expiry, the market rent grows at the market rate.
- The value is the PV of NOI − capex reserves for the hold, plus the PV of the exit: forward NOI / exit cap × (1 −
  selling costs).

The **share of value from the exit** should always be reported. When most of the value sits in a terminal assumption,
the valuation is really a bet on the exit yield.

```python
leases = [LeaseRow("BankCo", 1800, 18000, 0.05, 4.5, 17500, 0.7, 0.75, 2500),
          LeaseRow("TelcoA", 1200, 16500, 0.05, 2.0, 17500, 0.5, 1.0, 2500),
          LeaseRow("Café", 150, 30000, 0.06, 6.0, 31000, 0.8, 0.5, 1000),
          LeaseRow("vacant", 650, 0, 0.0, 0.0, 17000, 0.0, 1.0, 2500)]
d = dcf_valuation(leases, years=10, discount_rate=0.14, exit_cap=0.095, opex=1.6e7, opex_growth=0.05, market_growth=0.04,
                  capex_reserve=1.5e6)
print(f"DCF value {d['value']:,.0f} | PV cash flows {d['pv_cash_flows']:,.0f} | PV exit {d['pv_exit']:,.0f} | exit share {d['share_of_value_from_exit']:.2f} | initial yield {d['implied_initial_yield']:.4f}")
print("rent by year (M):", [round(x / 1e6, 1) for x in d["rent"]])
print(f"direct cap on year-1 NOI at 9.5%: {direct_capitalisation(d['noi'][0], 0.095):,.0f}")
try:
    dcf_valuation(leases, 10, 9.5, 0.095, 1.6e7, 0.05)
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
DCF value 487,981,593 | PV cash flows 279,590,192 | PV exit 208,391,401 | exit share 0.43 | initial yield 0.0801
rent by year (M): [55.1, 71.1, 62.6, 78.9, 70.4, 83.3, 85.7, 89.7, 93.3, 97.1, 101.0]
direct cap on year-1 NOI at 9.5%: 411,315,789
refused: implausible rates: discount 9.5, exit cap 0.095 (expected 0 < r < 50 %)
```

The rent profile shows each event (index 0 is the first year):
- The vacant suite earns nothing in the first year, an expected year of void, and market rent after that. That is the
  jump from 55.1M to 71.1M.
- TelcoA's lease expires at 2.0 years. It has a 50% renewal chance and one year of downtime if it leaves, so the third
  year dips to 62.6M.
- BankCo expires at 4.5 years, which shows as the fifth-year dip to 70.4M.

43% of the value comes from the exit. Year-1 NOI capitalised directly gives only 411M, because direct capitalisation
cannot see the vacant suite being let or the reversion to market rent.

The `9.5` passed as a discount rate (a percentage typed as a fraction) is caught.

### 6.6 The cost approach

  Value = land + site improvements + RCN − physical − functional − external depreciation

| Component | Formula |
|---|---|
| Physical (age–life) | RCN × effective age / economic life |
| Functional | cost to cure the curable + capitalised rent loss from incurable defects |
| External | building share × capitalised income loss from outside the property |

```python
c = cost_approach(CostInputs(land_value=3.2e8, gfa=4200, rcn_psm=95000, site_improvements=2.5e7, effective_age=12, economic_life=60,
                             curable_functional=1.2e7, incurable_rent_loss=1.8e6, external_income_loss=2.0e6, cap_rate=0.09))
print({k: (round(float(v) / 1e6, 1) if not isinstance(v, str) else v) for k, v in c.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'rcn': 399.0, 'physical': 79.8, 'functional': 32.0, 'external': 15.6, 'depreciated_building': 271.6, 'value': 616.6, 'evidence': 'financial_estimate'}
```

### 6.7 Reconciliation

The valuer weights the approaches by the quality of their evidence and writes down why. A spread above 20% triggers
a warning, because the approaches telling different stories is itself a finding.

```python
dv_res = residual_land(__import__("quflow_property.investment", fromlist=["Development"]).Development(
    land=0, land_cost_rate=0.04, hard_cost=4.0e8, soft_cost_rate=0.12, contingency_rate=0.05, build_periods=6,
    finance_rate=0.13, sales_revenue=8.2e8), 0.18, {"sales_revenue": [7.4e8, 8.2e8, 9.0e8], "hard_cost": [3.6e8, 4.4e8]})
print(f"residual land {dv_res['residual_land_value'] / 1e6:,.1f}M |", {k: [(round(a / 1e6), round(b / 1e6, 1)) for a, b in v] for k, v in dv_res["sensitivities"].items()})
rec = reconcile({"income": d["value"], "cost": c["value"]}, {"income": 0.8, "cost": 0.2},
                "let office with leases in place: income evidence dominates; cost as a cross-check")
print(f"reconciled {rec['value']:,.0f} | spread {rec['spread']:.3f} | warning: {rec['warning']}")
try:
    reconcile({"income": 1.0, "cost": 2.0}, {"income": 0.5, "cost": 0.5}, " ")
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.03s):*

```text
residual land 99.7M | {'sales_revenue': [(740, 49.7), (820, 99.7), (900, 149.8)], 'hard_cost': [(360, 141.0), (440, 58.4)]}
reconciled 513,714,164 | spread 0.250 | warning: approaches disagree by more than 20 %; investigate before relying on the result
refused: reconciliation needs a written rationale
```

The two approaches disagree by 25%. The building would cost about 617M to replace (depreciated), but its leases
support only about 488M. That gap is a finding, not noise: it is economic obsolescence the cost inputs have not
captured. The warning makes the valuer investigate rather than average it away.

The residual sensitivities show the **gearing** of residual land values:
- A ±10% change in sales revenue moves land value by **±50%** (49.7M ↔ 149.8M around 99.7M).
- A 10% rise in hard cost cuts it by 41%.

Never quote a residual land value without its sensitivities.

**Labs:** use case 6 (labs 251–300) builds comparable selection, adjustment grids, lease-by-lease DCF, the cost
approach and reconciliation.

---

## Chapter 7 — Market evidence and price indices

### 7.1 Why indices are hard for property

Each property is unique and trades rarely, so the "average price this quarter" mostly reflects *which* properties sold.
Two standard fixes exist.

**Hedonic index.** Regress ln p on characteristics plus period dummies. The dummy coefficients trace the
constant-quality index.

**Repeat-sales index (Bailey–Muth–Nourse).** Use only properties that sold twice:

  ln(p₂/p₁) = Σₜ βₜ·Dₜ + ε, with Dₜ = +1 in the second sale's period and −1 in the first's

The index is exp(β), normalised to 1 in the base period. The property's own characteristics cancel. The costs are
that fewer observations are usable and that houses which resell may be unrepresentative.

```python
print(f"pairs used {idx['pairs']} | residual sd {idx['residual_sd']:.3f}")
for p, v in zip(idx["periods"], idx["index"]):
    print(f"  {p}: {v:.3f}  (true trend exp(0.045·(t−2018)) = {math.exp(0.045 * (p + 0.5 - 2018)) / math.exp(0.045 * 0.5):.3f})")
```

*Verified output (executed at build, 0.00s):*

```text
pairs used 85 | residual sd 0.175
  2018: 1.000  (true trend exp(0.045·(t−2018)) = 1.000)
  2019: 1.061  (true trend exp(0.045·(t−2018)) = 1.046)
  2020: 1.169  (true trend exp(0.045·(t−2018)) = 1.094)
  2021: 1.146  (true trend exp(0.045·(t−2018)) = 1.145)
  2022: 1.255  (true trend exp(0.045·(t−2018)) = 1.197)
  2023: 1.282  (true trend exp(0.045·(t−2018)) = 1.252)
```

With only 85 pairs and a residual standard deviation of 17.5%, the index is noisy. 2020 overshoots the true trend
by about 7%, then 2021 falls back onto it. Thin repeat-sales indices need longer periods, smoothing or a hedonic
complement before anyone reads a single period's move as a market signal.

The SDK refuses to build an index with fewer pairs than periods, because that would be an underdetermined regression.

```python
try:
    repeat_sales_index(obs[:12], list(range(2018, 2024)))
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
refused: only 2 usable repeat-sale pairs for 5 index periods
```

### 7.2 Listings are not transactions

An asking price is a seller's hope. Our synthetic listings sit 8% above eventual deals. Treating them as sales would
bias every model and index upward. The ontology refuses to store an asking price as a `SaleTransaction`
(Chapter 2). The AVM trains on completed deals by default. Comparable selection rejects listings unless a valuer
admits them, and then it applies the listing discount.

```python
lst = [o for o in obs if not o.is_completed_deal]
sel2 = select_comparables(subj, obs, k=6, radius=2000, admit_listings=True)
print("listings in the market:", len(lst), "| listings chosen when admitted:", sum(1 for o in sel2["comparables"] if not o.is_completed_deal))
g2 = adjustment_grid(subj, sel2["comparables"], index=idx)
print("listing adjustment applied:", [round(r.get("adj_listing", 0), 4) for r in g2["rows"]], "| value", f"{g2['value']:,.0f}")
```

*Verified output (executed at build, 0.00s):*

```text
listings in the market: 128 | listings chosen when admitted: 2
listing adjustment applied: [-0.0834, 0, 0, 0, 0] | value 13,759,614
```

**Labs:** use case 7 (labs 301–350) builds the synthetic market, repeat-sales and hedonic indices and listing
treatment.

---

## Chapter 8 — Automated valuation models and the valuer workflow

### 8.1 Models

| Model | Idea | Strength | Weakness |
|---|---|---|---|
| Hedonic OLS | ln p = Xβ | interpretable coefficients | misses non-linearity and local effects |
| Ridge | OLS + λ‖β‖² | stable with correlated features | biased coefficients |
| k-NN comps | mean of k nearest (time-adjusted) | mirrors the comparable method | noisy where data are sparse |
| Gradient-boosted trees | additive shallow trees fitted to residuals | non-linear, interactions | opaque, can extrapolate badly |
| GWR | local weighted regression with a Gaussian kernel in space | location premiums | bandwidth choice, cost |
| Ensemble | non-negative weights summing to 1, fitted on validation data | robust | needs more data |

```python
import numpy as np
from quflow_property.valuation import avm as A
deals = [o for o in obs if o.is_completed_deal]
h = A.Hedonic().fit(A.features(deals), A.target(deals))
co = h.coefficients()
print({k: round(co[k], 4) for k in ("ln_fa", "ln_la", "age", "condition", "amenities", "t", "is_house", "is_townhouse")})
```

*Verified output (executed at build, 0.00s):*

```text
{'ln_fa': 0.8671, 'ln_la': 0.0776, 'age': -0.0056, 'condition': 0.0497, 'amenities': 0.0303, 't': 0.0471, 'is_house': 0.1117, 'is_townhouse': 0.0505}
```

The hedonic model recovers the true process:
- size elasticity ≈ 0.85;
- age ≈ −0.006 per year;
- condition ≈ 0.05;
- amenities ≈ 0.03;
- trend ≈ 0.045 per year.

Recovering known coefficients is the best test of a model you can build.

### 8.2 Honest validation

Random cross-validation leaks information. A neighbour of the test house is in the training set, and future sales
predict past ones. Real AVMs are judged by two tests:
- **Temporal split:** train before a cutoff, test after it.
- **Spatial block CV:** whole 2.5 km blocks are held out, so the model must predict places it has not seen.

The assessment-quality metrics (IAAO) are:

| Metric | Definition | Typical standard |
|---|---|---|
| MdAPE | median \|p̂ − p\|/p | lower is better |
| PPE10 | share of estimates within ±10% | higher is better |
| COD | 100·mean\|rᵢ − r̃\|/r̃, with ratio r = p̂/p | ≤ 10–15 for homes |
| PRD | mean(r) / (Σp̂/Σp) | 0.98–1.03 (> 1.03 means regressive: cheap homes over-valued) |

```python
tr, te = A.temporal_split(deals, 2022.5)
for name, mk in [("hedonic", lambda: A.Hedonic()), ("ridge", lambda: A.RidgeAVM(5)), ("knn", lambda: A.KNNComps(8)),
                 ("gbt", lambda: A.GBTrees(80, 3, 0.1)), ("gwr", lambda: A.GWR(2.5))]:
    p = np.exp(mk().fit(A.features(tr), A.target(tr)).predict(A.features(te)))
    m = A.metrics([o.price for o in te], p)
    print(f"  {name:<8} MdAPE {m['MdAPE']:.3f} PPE10 {m['PPE10']:.2f} COD {m['COD']:.1f} PRD {m['PRD']:.3f}")
folds = A.spatial_blocks(deals, 2500, 5)
print("spatial-block CV hedonic:", {k: round(v, 3) for k, v in A.cross_validate(lambda: A.Hedonic(), deals, folds).items() if k in ("MdAPE", "PPE10", "COD")})
print("spatial-block CV gwr    :", {k: round(v, 3) for k, v in A.cross_validate(lambda: A.GWR(2.5), deals, folds).items() if k in ("MdAPE", "PPE10", "COD")})
```

*Verified output (executed at build, 2.77s):*

```text
  hedonic  MdAPE 0.096 PPE10 0.52 COD 11.3 PRD 1.025
  ridge    MdAPE 0.101 PPE10 0.50 COD 11.4 PRD 1.028
  knn      MdAPE 0.179 PPE10 0.27 COD 20.7 PRD 1.104
  gbt      MdAPE 0.103 PPE10 0.48 COD 11.5 PRD 1.033
  gwr      MdAPE 0.093 PPE10 0.53 COD 10.8 PRD 1.023
spatial-block CV hedonic: {'MdAPE': 0.098, 'PPE10': 0.509, 'COD': 11.424}
spatial-block CV gwr    : {'MdAPE': 0.089, 'PPE10': 0.542, 'COD': 10.813}
```

The noise in the data is 12% in log terms, so no model can beat a MdAPE of about 0.12 × 0.674 ≈ 8%. That is the
median of |ε| for a normal distribution. A claimed MdAPE far below the noise floor signals leakage, not genius.

Reading the table:
- GWR is best (MdAPE 9.3%, COD 10.8), because the true process has a *local* location premium that one global
  coefficient set cannot represent.
- k-NN comps is worst. With 600 deals spread over 100 km², eight "nearest" neighbours in a ten-dimensional feature space
  are not very near.
- Every PRD is slightly above 1. There is mild regressivity: cheaper homes are over-valued relative to expensive ones.
  This is typical, and it is exactly what an assessor must monitor.

### 8.3 Fairness and segments

Errors must be checked by segment: north versus south, property type, price band. An AVM that is accurate on average
but regressive in poorer areas causes real harm in lending and taxation.

```python
p_all = np.exp(A.Hedonic().fit(A.features(tr), A.target(tr)).predict(A.features(te)))
for seg, m in A.segment_errors(te, p_all, lambda o: o.segment).items():
    print(f"  {seg:<6} n={m['n']:<3} MdAPE {m['MdAPE']:.3f} median ratio {m['median_ratio']:.3f} PRD {m['PRD']:.3f}")
for seg, m in A.segment_errors(te, p_all, lambda o: o.property_type).items():
    print(f"  {seg:<10} n={m['n']:<3} MdAPE {m['MdAPE']:.3f} median ratio {m['median_ratio']:.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
  north  n=99  MdAPE 0.084 median ratio 1.020 PRD 1.027
  south  n=100 MdAPE 0.105 median ratio 0.985 PRD 1.024
  apartment  n=90  MdAPE 0.100 median ratio 1.023
  house      n=63  MdAPE 0.090 median ratio 0.955
  townhouse  n=46  MdAPE 0.110 median ratio 1.007
```

### 8.4 A governed AVM estimate

`AVM` wraps a model with four things:
- **Split-conformal calibration.** Hold out 25% of the data and take the ⌈(n+1)(1−α)⌉/n quantile q of the absolute
  log residuals. The interval is [p̂·e⁻q, p̂·eq], with finite-sample coverage ≥ 1−α under exchangeability.
- **An applicability domain.** The Mahalanobis distance to the training data, with a 99th-percentile threshold,
  flags out-of-distribution subjects.
- **A reliability band A/B/C.** It is a rule-based count of interval width, local evidence, recency, completeness and
  OOD status. It is **not a probability**.
- **A version fingerprint** over the model, its data and α.

```python
avm = A.AVM(A.Hedonic(), alpha=0.2).fit(obs)
e = avm.estimate(subj)
print(f"estimate {e.value:,.0f} [{e.interval[0]:,.0f} – {e.interval[1]:,.0f}] ({1 - e.alpha:.0%}) band {e.reliability} | model {e.model}@{e.model_version} | comps within 1 km {e.comparables_within_1km} | OOD {e.out_of_distribution}")
far = Subject(9800, 200, "apartment", 900, 900, 95, 1, 0, 2027.0)
e2 = avm.estimate(far, completeness=0.6)
print(f"odd subject: band {e2.reliability} OOD {e2.out_of_distribution} | limitations:")
for l in e2.limitations:
    print("   -", l)
y_te = np.array([o.price for o in te])
avm_t = A.AVM(A.Hedonic(), alpha=0.2).fit(tr)
pt = np.exp(avm_t.model.predict(A.features(te)))
print("empirical coverage of the 80% interval on the future test set:", round(float(np.mean((y_te >= pt * math.exp(-avm_t.q)) & (y_te <= pt * math.exp(avm_t.q)))), 3))
others = {n: A.AVM(m, alpha=0.2).fit(obs).estimate(subj).value for n, m in
          [("gwr(auto bandwidth)", A.GWR()), ("knn", A.KNNComps(8)), ("gbt", A.GBTrees(80, 3, 0.1))]}
print({n: f"{v:,.0f}" for n, v in others.items()}, "| noise-free truth", f"{truth:,.0f}", "| comparables", f"{grid['value']:,.0f}")
near = [o for o in deals if math.hypot(o.x - subj.x, o.y - subj.y) < 1200]
res = A.target(near) - avm.model.predict(A.features(near))
print(f"mean log residual of the {len(near)} deals within 1.2 km: {res.mean():+.3f}")
```

*Verified output (executed at build, 5.71s):*

```text
estimate 11,940,217 [9,913,848 – 14,380,772] (80%) band B | model hedonic_ols@4f3cd8cca227 | comps within 1 km 8 | OOD False
odd subject: band C OOD True | limitations:
   - estimate of market value from completed transactions; not a professional valuation
   - subject lies outside the training data's feature range — treat as unreliable
   - only 2 comparable deals within 1 km
   - latest training data is 3.0 years old
empirical coverage of the 80% interval on the future test set: 0.849
{'gwr(auto bandwidth)': '12,212,471', 'knn': '12,928,232', 'gbt': '13,062,048'} | noise-free truth 14,071,112 | comparables 14,088,994
mean log residual of the 31 deals within 1.2 km: +0.138
```

This is the most important result in the chapter. The noise-free price of the subject is 14.07M:
- the adjustment grid on six nearby deals gives 14.09M;
- **every** AVM is 7–16% low, from 11.9M to 13.1M.

The deals around the subject show why. Their mean residual is +0.14: the global model under-prices this whole
neighbourhood by about 13%. The subject sits on the *peak* of a local location premium. Any smoother (a linear
hedonic, a GWR kernel, tree averages, neighbour means) flattens a peak towards its surroundings, so it is biased
downward there and upward in troughs. A bigger sample does not cure this. Local evidence does.

So:
- the band is B, not A;
- the interval is honestly wide and still contains the truth;
- the valuer, reading actual nearby transactions, overrules the model with a written reason.

That is the whole case for keeping automated estimates and professional opinions as different evidence kinds.

### 8.5 From automated estimate to professional opinion

The AVM never signs anything. The valuer must:
1. review the estimate;
2. select the evidence;
3. reject model suggestions *with reasons*;
4. record assumptions;
5. sign with a registration number and written judgement.

The signed output carries the `professional_valuation_opinion` evidence kind. The AVM figure is kept alongside it,
labelled as an automated estimate.

```python
from quflow_property.valuation.avm import ValuationCase
case = ValuationCase("VAL-2026-031", subj)
case.review_avm(e, "J. Mwangi")
case.select([c.id for c in sel["comparables"][:5]], "J. Mwangi")
case.reject(sel["comparables"][5].id, "sold between related parties per registry note", "J. Mwangi")
case.assume("unit is let on a standard 12-month tenancy; no onerous service-charge arrears")
try:
    case.sign(round(grid["value"], -4), "analyst", "", "looks fine")
except Exception as ex:
    print("refused:", ex)
out = case.sign(round(grid["value"], -4), "J. Mwangi", "VRB/0412",
                "adjustment-grid value from verified nearby deals; all AVMs are 7-16 % low because they smooth away the "
                "local location premium (nearby deals carry a +14 % residual); AVM noted, not relied on")
print({k: (round(v, 4) if isinstance(v, float) and abs(v) < 1 else v) for k, v in out.items()})
print(case.report())
```

*Verified output (executed at build, 0.00s):*

```text
refused: only a registered or qualified valuer can sign a valuation
{'case': 'VAL-2026-031', 'professional_valuation': 14090000.0, 'evidence': 'professional_valuation_opinion', 'valuer': 'J. Mwangi', 'registration': 'VRB/0412', 'avm_estimate_for_reference': 11940217.025750414, 'avm_evidence': 'automated_valuation_estimate', 'difference_to_avm': 0.18}
# Valuation review — case VAL-2026-031

## Automated estimate (AUTOMATED VALUATION ESTIMATE — not a valuation)
- value 11,940,217 (interval 9,913,848–14,380,772, 80%), reliability B (band is a rule-based reliability indicator, NOT a probability of correctness), model hedonic_ols@4f3cd8cca227

## Evidence reviewed
- O200
- O102
- O720
- O180
- O244

## Model suggestions rejected
- O598: sold between related parties per registry note

## Assumptions
- unit is let on a standard 12-month tenancy; no onerous service-charge arrears

## Professional judgement
adjustment-grid value from verified nearby deals; all AVMs are 7-16 % low because they smooth away the local location premium (nearby deals carry a +14 % residual); AVM noted, not relied on

## Opinion of value: 14,090,000 — signed by J. Mwangi (VRB/0412)
```

**Labs:** use case 8 (labs 351–400) builds hedonic, ridge, k-NN, GBT, GWR and ensemble AVMs, honest validation,
conformal intervals and the valuer workflow.

---

# Part 4 — Building energy intelligence (§9, §23)

## Chapter 9 — Building energy physics

### 9.1 Where energy goes

Over a period, a conditioned zone loses heat through its fabric and through air exchange:
- **Transmission:** H_tr = Σ Uᵢ·Aᵢ (W/K), over walls, roof, floor and windows, plus thermal bridges.
- **Ventilation and infiltration:** H_ve = ρc·V̇ = 0.34·(ACH·V + 3.6·q_vent[L/s]) W/K. The factor 0.34 Wh/m³K is the
  volumetric heat capacity of air.

Over a month of t hours, the losses at setpoint θ_set against an outdoor temperature θ_e are:

  Q_loss = (H_tr + H_ve)·(θ_set − θ_e)·t

The gains are internal (people, equipment, lights) plus solar through glazing: Q_sol = Σ g·F_sh·A_win·I_orient·t.

Not every gain is useful. In mild months, gains can exceed losses and the surplus overheats the space. The ISO
52016-1 / 13790 monthly method uses a **utilisation factor**:

  η = (1 − γᵃ)/(1 − γᵃ⁺¹),  γ = Q_gain/Q_loss,  a = 1 + τ/15 h,  τ = C_m/(H_tr + H_ve)

The heating need is Q_H = Q_loss − η·Q_gain. Cooling is symmetric. Heavy buildings (a large τ) use more of their
gains.

```python
from quflow_property.energy import *
Z = demo_zone(area=2000, glazing=0.35)
Ct, Cq, Ch = demo_climate("temperate"), demo_climate("tropical_highland"), demo_climate("hot")
b = monthly_balance(Z, Ct)
print(f"H_tr {b['H_tr']:.0f} W/K | H_ve {b['H_ve']:.0f} W/K | tau {b['tau_h']:.1f} h")
jan = b["monthly"][0]
loss = (b["H_tr"] + b["H_ve"]) * (Z.setpoint_heat - Ct.temp[0]) * 744 / 1000
print(f"January: loss {loss:,.0f} kWh, gains {jan['gains_kwh']:,.0f} kWh, heating need {jan['heating_kwh']:,.0f} kWh (between loss−gain {loss - jan['gains_kwh']:,.0f} and loss)")
for cl in (Ct, Cq, Ch):
    r = monthly_balance(Z, cl)
    print(f"  {cl.name:<18} heating {r['heating_kwh_m2']:6.1f}  cooling {r['cooling_kwh_m2']:6.1f} kWh/m²·yr")
```

*Verified output (executed at build, 0.01s):*

```text
H_tr 1940 W/K | H_ve 1999 W/K | tau 23.3 h
January: loss 49,820 kWh, gains 20,087 kWh, heating need 30,963 kWh (between loss−gain 29,733 and loss)
  temperate          heating   71.1  cooling   29.0 kWh/m²·yr
  tropical_highland  heating    0.9  cooling   74.9 kWh/m²·yr
  hot                heating    0.0  cooling  190.8 kWh/m²·yr
```

The same building behaves very differently by climate:
- in the temperate climate the load is mostly heating;
- in the hot climate it is all cooling;
- in a tropical highland city there is almost no heating, and cooling comes from the internal and solar gains.

### 9.2 From need to delivered energy and carbon

Delivered energy is need ÷ efficiency (a boiler) or ÷ COP (a heat pump or chiller), plus lighting, plug loads, fans,
pumps and hot water. Carbon uses **sourced** emission factors per carrier. Grid factors differ hugely between
countries, which is why principle 10 forbids one market's assumptions everywhere.

```python
F = {"electricity": 0.4, "gas": 0.2}
ae = annual_energy(Z, Ct, Systems(), F)
print({k: round(v) for k, v in ae.items()})
try:
    annual_energy(Z, Ct, Systems(cooling_cop=None), F)
except Exception as e:
    print("refused:", e, getattr(e, "details", ""))
```

*Verified output (executed at build, 0.00s):*

```text
{'heating': 157965, 'cooling': 19311, 'lighting': 44800, 'plug': 36000, 'fans_pumps': 20000, 'dhw': 10000, 'electricity_kwh': 120111, 'fuel_kwh': 167965, 'total_kwh': 288076, 'eui_kwh_m2': 144, 'carbon_kg': 81637}
refused: building model invalid {'issues': ['HVAC information missing: heating efficiency/COP and cooling COP are required']}
```

### 9.3 The 1R1C model for control and optimisation

For hourly control we need a model that is **linear in the controls**:

  C·dT/dt = (T_out − T)/R + G − Q  ⇒  T_{t+1} = T_t + (Δt/C)·[(T_out,t − T_t)/R + G_t − Q_t]

- R (K/kW) is the thermal resistance to outside.
- C (kWh/K) is the effective heat capacity.
- RC is the time constant.

The parameters are identified from logged data by least squares on ΔT = a(T_out − T) + b(G − Q), giving C = 1/b and
R = 1/(aC). A good data log must *excite* the system. A constant thermostat teaches you nothing.

```python
import numpy as np
rc = RC(2.0, 12.0)
rng = np.random.default_rng(0)
Tout = 22 + 6 * np.sin(np.arange(200) / 4); g = rng.uniform(0, 10, 200); q = rng.uniform(0, 8, 200)
T = rc.simulate(23, Tout, g, q)
fmt = lambda m: f"R={float(m.R):.4f} K/kW, C={float(m.C):.4f} kWh/K"
print("identified from clean data:", fmt(RC.identify(T, Tout, g, q)))
for sd in (0.05, 0.3):
    Tn = T + rng.normal(0, sd, T.size)
    print(f"identified with {sd} K sensor noise:", fmt(RC.identify(Tn, Tout, g, q)))
try:
    RC.identify(np.full(50, 22.0), np.full(49, 22.0), np.zeros(49), np.zeros(49))
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
identified from clean data: R=2.0000 K/kW, C=12.0000 kWh/K
identified with 0.05 K sensor noise: R=1.9946 K/kW, C=12.0346 kWh/K
identified with 0.3 K sensor noise: R=1.7876 K/kW, C=12.1472 kWh/K
refused: identified parameters are not physical; data lack excitation
```

Clean data recovers R = 2 and C = 12 exactly. A 0.05 K sensor noise shifts them only slightly, but heavier noise
distorts them much more. Noise on T enters both sides of the regression (ΔT and T_out − T), which is the classic
errors-in-variables problem, and its bias grows with the noise variance. Identified models must be validated on held-out days before they drive any schedule.

### 9.4 Simulation engines

Detailed design and compliance work uses EnergyPlus or OpenStudio, Radiance or Modelica. The SDK writes inputs and
orchestrates them. When an engine is missing it raises an error. It never substitutes its screening model for a
simulation.

```python
for e in engines():
    print(f"  {e['engine']:<24} {e['use']:<45} available={e['available']}")
print(to_idf(demo_zone(200)).splitlines()[:4])
try:
    run_energyplus(to_idf(Z), "nairobi.epw", "/tmp/ep")
except Exception as e:
    print(type(e).__name__, ":", str(e)[:90])
```

*Verified output (executed at build, 0.00s):*

```text
  EnergyPlus               whole-building hourly simulation              available=False
  OpenStudio               model authoring/measures on EnergyPlus        available=False
  BEopt                    residential optimisation (EnergyPlus)         available=False
  Radiance                 daylighting/lighting simulation               available=False
  Modelica (OpenModelica)  equation-based HVAC/controls simulation       available=False
['Version,23.2;', 'Building,Building,0,Suburbs,0.04,0.4,FullInteriorAndExterior,25,6;', 'Zone,office,0,0,0,0,1,1,autocalculate,600;', 'Material:NoMass,walls_mat,MediumRough,1.4967,0.9,0.7,0.7;']
IntegrationUnavailable : EnergyPlus is not installed; install it or route the job to a compute worker that has it.
```

**Labs:** use case 9 (labs 401–450) builds transmission and ventilation coefficients, utilisation factors, monthly
balances, delivered energy, carbon and 1R1C identification.

---

## Chapter 10 — Energy analytics, baselines and benchmarking

### 10.1 Intensity and degree days

- **EUI** = annual energy / floor area (kWh/m²·yr).
- **Degree days** summarise the weather: HDD = Σ max(0, θ_b − θ_day) and CDD = Σ max(0, θ_day − θ_b).

```python
print("EUI:", round(eui(ae["total_kwh"], Z.floor_area), 1), "| HDD(18) of [10, 15, 20]:", degree_days([10, 15, 20], 18),
      "| CDD(22) of [20, 25, 30]:", degree_days([20, 25, 30], 22, "cooling"))
```

*Verified output (executed at build, 0.00s):*

```text
EUI: 144.0 | HDD(18) of [10, 15, 20]: 11.0 | CDD(22) of [20, 25, 30]: 11.0
```

### 10.2 Change-point baselines (PRISM, ASHRAE Guideline 14)

Energy use versus outdoor temperature is flat in mild weather and rises once it is cold or hot enough:

| Model | Formula |
|---|---|
| 3PH | E = β₀ + β_h·max(0, τ_h − T) |
| 3PC | E = β₀ + β_c·max(0, T − τ_c) |
| 5P | E = β₀ + β_h·max(0, τ_h − T) + β_c·max(0, T − τ_c) |

The change points are chosen by grid search for minimum SSE, and slopes must be non-negative (physics). The
calibration statistics are:
- CV(RMSE) = √(SSE/(n−p))/ȳ;
- NMBE = Σ(y − ŷ)/((n−p)·ȳ).

Guideline 14 accepts a monthly model for measurement and verification when CV(RMSE) ≤ 15% and |NMBE| ≤ 5%.

```python
rng = np.random.default_rng(1)
Tm = rng.uniform(-5, 30, 36)
Em = 1000 + 60 * np.maximum(0, 14 - Tm) + 45 * np.maximum(0, Tm - 22) + rng.normal(0, 30, 36)
m5 = changepoint(Tm, Em, "5P")
print({k: (round(float(v), 3) if isinstance(v, (float, np.floating)) else ([round(float(x), 2) for x in v] if isinstance(v, list) else v)) for k, v in m5.items() if k != "predict"})
m3 = changepoint(Tm, Em, "3PH")
print(f"3PH on the same data: cv_rmse {m3['cv_rmse']:.3f} r2 {m3['r2']:.3f} G14 ok {m3['ashrae_g14_monthly_ok']}")
```

*Verified output (executed at build, 0.03s):*

```text
{'model': '5P', 'tau_heat': 14.284, 'tau_cool': 22.422, 'beta': [993.71, 58.39, 48.42], 'cv_rmse': 0.019, 'nmbe': 0.0, 'r2': 0.994, 'ashrae_g14_monthly_ok': True}
3PH on the same data: cv_rmse 0.076 r2 0.900 G14 ok True
```

The 5P model recovers the true change points (14 °C and 22 °C) and slopes (60 and 45) to within noise.

The 3PH model has no cooling term, yet it **still passes** the Guideline 14 thresholds (CV(RMSE) 7.6%). Its R² drops
from 0.994 to 0.90, and its residuals would rise systematically above 22 °C. Passing a statistical threshold does not
prove the model form is right. Always plot residuals against temperature before using a baseline for savings.

### 10.3 Weather normalisation and measured savings (IPMVP Option C)

Savings cannot be measured directly. They are the energy that *would have been used*, minus what was used:

  avoided = baseline model(post-period weather) − measured post-period use

Comparing raw bills before and after a retrofit confuses savings with a mild winter.

```python
post = 0.85 * (1000 + 60 * np.maximum(0, 14 - Tm[:12]) + 45 * np.maximum(0, Tm[:12] - 22))
print({k: round(v, 3) for k, v in savings(m5, Tm[:12], post).items()})
print("normal-year use (12 months at a typical profile):", round(normalise(m5, [2, 3, 7, 10, 14, 17, 19, 19, 15, 11, 7, 4])))
```

*Verified output (executed at build, 0.00s):*

```text
{'adjusted_baseline': 15611.756, 'measured': 13311.892, 'avoided': 2299.864, 'avoided_pct': 0.147}
normal-year use (12 months at a typical profile): 15210
```

The measured use is 85% of the noise-free baseline, so the true saving is 15%. The estimate of 14.7% differs only by
the baseline model's small fitting error.

### 10.4 Tariffs, power factor and benchmarks

The bill has three parts:
- **energy charges:** Σ load × time-of-use price;
- **demand charges:** the rate × billing-period peak;
- **fixed charges.**

Load factor (mean/peak) measures how "peaky" a site is. Power factor is P/√(P² + Q²). Many utilities penalise a power
factor below about 0.9.

```python
load = [50 + 30 * (8 <= t <= 18) for t in range(24)]
price = [0.1 if t < 7 or t > 21 else 0.3 for t in range(24)]
print({k: round(v, 3) for k, v in tariff_cost(load, price, 8).items()})
print("PF at 300 kW / 200 kvar:", {k: round(v, 3) for k, v in power_factor(300, 200).items()})
for r in benchmark({"HQ": 210, "Branch-A": 150, "Branch-B": 180, "DataHall": 900}, {"DataHall": 0.2}):
    print(f"  {r['building']:<9} EUI {r['eui']:>4} normalised {r['normalised']:>5.0f} percentile {r['percentile']:.0f}")
```

*Verified output (executed at build, 0.00s):*

```text
{'energy_cost': 369.0, 'demand_cost': 640.0, 'fixed': 0.0, 'total': 1009.0, 'peak_kw': 80.0, 'load_factor': 0.797, 'kwh': 1530.0}
PF at 300 kW / 200 kvar: {'pf': 0.832, 'kva': 360.555, 'kvar_to_unity': 200}
  Branch-A  EUI  150 normalised   150 percentile 0
  Branch-B  EUI  180 normalised   180 percentile 33
  DataHall  EUI  900 normalised   180 percentile 67
  HQ        EUI  210 normalised   210 percentile 100
```

The data hall's raw EUI of 900 is not a scandal. The normaliser adjusts for its service level (IT load), and after
that adjustment it sits mid-pack at 180, level with Branch-B. The real outlier is the HQ at 210. Comparing raw EUIs
would have sent the energy team to the wrong building.

**Labs:** use case 10 (labs 451–500) builds EUI, degree days, 3P/5P change-point models, normalisation, M&V savings,
tariffs and benchmarks.

---

## Chapter 11 — Energy optimisation

Every optimiser here returns an **advisory** schedule. Comfort and ventilation minima are hard constraints. Nothing in
this chapter writes to a building control system.

### 11.1 Battery dispatch with PV and demand charges (LP)

  min Σₜ pₜ·gₜ − Σₜ eₜ·xₜ + D·peak

subject to:
- energy balance: loadₜ − pvₜ + chₜ − disₜ = gₜ − xₜ;
- state of charge: SoCₜ₊₁ = SoCₜ + η_c·chₜ − disₜ/η_d, with SoC_min ≤ SoC ≤ SoC_max;
- peak ≥ gₜ;
- SoC_T ≥ SoC₀, so the battery is not drained to look good today.

```python
pv = [max(0, 40 * np.sin(np.pi * (t - 6) / 12)) if 6 <= t <= 18 else 0 for t in range(24)]
bd = battery_dispatch(load, pv, price, Battery(100, 40), demand_charge=8)
nob = tariff_cost(np.maximum(0, np.array(load) - pv), price, 8)
print(bd.summary(), "| without battery:", round(nob["total"], 2), "| peak", round(nob["peak_kw"], 1), "->", round(bd.details["peak_kw"], 1))
print("SoC:", [round(s) for s in bd.details["soc"]])
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL via HiGHS (objective 693.762, gap 0.00%; proven=True) | without battery: 917.85 | peak 80.0 -> 52.2
SoC: [52, 54, 56, 59, 61, 63, 65, 65, 57, 57, 57, 66, 78, 88, 94, 95, 87, 69, 39, 41, 44, 46, 48, 50]
```

The battery reduces the day's cost from 917.85 to 693.76:
- it charges on cheap night power and on surplus PV around midday;
- it discharges in the expensive evening;
- it shaves the grid peak from 80 kW to 52 kW, which is worth 8 per kW in demand charges.

It ends the day at its starting 50% state of charge.

### 11.2 Pre-cooling on the 1R1C model (LP)

Choose the hourly cooling power Qₜ ≤ capacity to minimise Σ price·Q/COP + D·peak:
- the occupied-hour comfort band is a **hard (safety)** constraint;
- ventilation is a fixed fan load, with no variable that could reduce outdoor air;
- after solving, the schedule is **re-simulated independently** and checked against the band.

```python
rc = RC(2.0, 12.0)
Tout = [22 + 8 * np.sin(np.pi * (t - 9) / 12) for t in range(24)]
gains = [15 * (8 <= t <= 18) + 3 for t in range(24)]
occ = [8 <= t <= 18 for t in range(24)]
pc = precool(rc, 24, Tout, gains, price, occ, (21, 25), 40, 3.0, vent_fan_kw=4, demand_charge=5)
print(pc.summary(), "| independent check:", pc.details["independent_check"])
print("cooling kW:", [round(x, 1) for x in pc.details["cooling_kw"]])
print("temperature:", [round(x, 1) for x in pc.details["temperature"]])
tiny = precool(rc, 24, Tout, gains, price, occ, (21, 25), 5, 3.0)
print("5 kW plant:", tiny.status.value, "| hard constraints in the IIS:", tiny.details["why"]["hard"][:4], "...")
dr = demand_response(rc, 24, Tout, gains, price, occ, (21, 25), 40, 3.0, [14, 15, 16])
print({k: (round(v, 2) if isinstance(v, float) else v) for k, v in dr.items()})
```

*Verified output (executed at build, 0.24s):*

```text
OPTIMAL via HiGHS (objective 63.1989, gap 0.00%; proven=True) | independent check: True
cooling kW: [0.0, 0.0, 0.0, 3.0, 15.6, 15.6, 15.6, 0.0, 0.0, 15.6, 15.6, 15.6, 15.6, 15.6, 15.6, 15.6, 15.6, 15.6, 15.6, 0.0, 0.0, 0.0, 0.0, 0.0]
temperature: [24.0, 23.9, 23.8, 23.7, 23.3, 21.8, 20.5, 19.3, 19.5, 21.0, 21.2, 21.6, 21.9, 22.4, 22.9, 23.4, 23.8, 24.3, 24.7, 25.0, 25.3, 25.5, 25.6, 25.6, 25.5]
5 kW plant: INFEASIBLE | hard constraints in the IIS: ['lo16', 'dyn16', 'dyn17', 'dyn18'] ...
{'baseline_kw': 6.8, 'event_kw': 1.83, 'reduction_kw': 4.97, 'status': 'OPTIMAL', 'note': 'reduction achievable within the comfort band; pre-cooling shifts load before the event'}
```

Look for the pre-cooling in the schedule:
- cooling runs in the cheap hours before 07:00 and drives the zone down to 19.3 °C, which is allowed while it is
  unoccupied;
- the building's thermal mass then carries that coolth into the expensive period;
- the demand charge caps the plant at a flat 15.6 kW instead of chasing the afternoon peak. When the plant is too small, the answer is INFEASIBLE with the violated
comfort hours named. The optimiser never quietly lets the office overheat.

### 11.3 Chiller staging (MILP)

Each chiller has:
- an on/off state u;
- a load between q_min·u and q_max·u;
- electric power from a convex piecewise-linear part-load curve;
- a fixed on-power;
- maintenance lock-outs, as **safety** constraints;
- a minimum up-time.

```python
ch = [Chiller("C1", 100, 400, [(200, 0.16), (200, 0.2)], fixed_kw=5),
      Chiller("C2", 80, 300, [(150, 0.15), (150, 0.22)], fixed_kw=4, unavailable=[3])]
dem = [150, 320, 500, 380, 450, 200]
cs = chiller_staging(dem, ch, [0.1, 0.1, 0.3, 0.3, 0.3, 0.1])
print(cs.summary()); print(cs.details["schedule"])
bad = chiller_staging([150, 320, 500, 600], ch, [0.1] * 4)
print("600 kW while C2 is locked out:", bad.status.value, [(c["constraint"], c["kind"]) for c in bad.details["why"]["iis"]])
```

*Verified output (executed at build, 0.10s):*

```text
OPTIMAL via HiGHS (objective 87.22, gap 0.00%; proven=True)
{'C1': [0.0, 170.0, 350.0, 380.0, 300.0, 200.0], 'C2': [150.0, 150.0, 150.0, 0.0, 150.0, 0.0]}
600 kW while C2 is locked out: INFEASIBLE [('maint|C2|3', 'safety'), ('qmax|C2|3', 'engineering'), ('meet3', 'physical')]
```

### 11.4 EV charging (LP)

```python
ev = ev_charging([EVSession("fleet-1", 0, 8, 40, 11), EVSession("fleet-2", 2, 6, 20, 7)], [5] * 8,
                 [0.3, 0.3, 0.1, 0.1, 0.1, 0.1, 0.3, 0.3], 20)
print(ev.summary(), "| site profile:", [round(x, 1) for x in ev.details["profile"]])
try:
    ev_charging([EVSession("late", 0, 2, 50, 11)], [0, 0], [0.1, 0.1], 50)
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL via HiGHS (objective 6, gap 0.00%; proven=True) | site profile: [0.0, 0.0, 15.0, 15.0, 15.0, 15.0, 0.0, 0.0]
refused: late: 50 kWh cannot be delivered in 2 h at 11 kW
```

**Labs:** use case 11 (labs 501–550) builds battery LPs, pre-cooling, demand response, chiller MILPs and EV charging.

---

## Chapter 12 — Retrofit optimisation and building automation

### 12.1 Measures interact

Each measure modifies the **model**: U-values, g-values, efficiencies, lighting power density, PV. A package is
evaluated by re-running the physics on the combined modifications. Insulation shrinks the heating load that a heat
pump would otherwise save on. Adding up the savings of single measures therefore **overstates** the package.

Finance per package:
- annual saving s = Δelectricity·p_e + Δfuel·p_f − Δmaintenance;
- NPV = −capex + Σ s/(1+r)ᵗ over the life;
- payback = capex/s;
- carbon saved using sourced factors.

```python
import copy
def ins(z, s):
    for e in z.elements:
        if e.kind in ("wall", "roof"): e.u *= 0.4
def hp(z, s): s.heating_eff, s.heating_fuel = 3.2, "electricity"
def led(z, s): s.lighting_wpm2 = 4.0
def glzA(z, s):
    for e in z.elements:
        if e.kind == "window": e.u, e.g_value = 1.1, 0.4
def glzB(z, s):
    for e in z.elements:
        if e.kind == "window": e.u = 1.6
M = [Measure("insulation", 120000, ins), Measure("heat_pump", 140000, hp, -1000), Measure("led", 50000, led),
     Measure("glazing_A", 180000, glzA, group="glazing"), Measure("glazing_B", 100000, glzB, group="glazing"),
     Measure("pv_60kWp", 70000, lambda z, s: None, pv_kwh=60 * 1100)]
P = {"electricity": 0.25, "fuel": 0.08}
S0 = Systems()
for mm in M:
    r = evaluate(Z, S0, Ct, [mm], P, F, horizon=20)
    print(f"  {mm.id:<11} capex {r['capex']:>7,} saving/yr {r['annual_saving']:>8,.0f} NPV {r['npv']:>9,.0f} payback {r['payback_years'] if r['payback_years'] is None else round(r['payback_years'], 1)}")
print({k: round(v, 3) for k, v in interaction_report(Z, S0, Ct, M[:2], P, F).items()})
```

*Verified output (executed at build, 0.01s):*

```text
  insulation  capex 120,000 saving/yr    2,055 NPV   -99,825 payback 58.4
  heat_pump   capex 140,000 saving/yr    2,530 NPV  -115,157 payback 55.3
  led         capex  50,000 saving/yr    5,600 NPV     4,982 payback 8.9
  glazing_A   capex 180,000 saving/yr    2,990 NPV  -150,645 payback 60.2
  glazing_B   capex 100,000 saving/yr    1,586 NPV   -84,431 payback 63.1
  pv_60kWp    capex  70,000 saving/yr   16,500 NPV    91,999 payback 4.2
{'sum_of_single_savings_kwh': 142852.267, 'modelled_joint_savings_kwh': 120554.808, 'additive_overstatement': 0.185}
```

At these prices (cheap gas at 0.08, electricity at 0.25), only the LED and PV measures pay back alone. The fabric
measures take 55–63 years. Adding single-measure savings overstates the insulation + heat-pump package by 18.5%. That
is exactly the interaction error that makes retrofit business cases disappoint.

### 12.2 The best package

The SDK enumerates every feasible package: 2ⁿ subsets, minus combinations that break exclusivity or the budget. Each
package is simulated whole. It reports the package with the best NPV and the cost–carbon Pareto set, because the
best-NPV package is rarely the deepest decarbonisation.

```python
bp = best_package(Z, S0, Ct, M, P, F, budget=400000)
bb = bp["best_by_npv"]
print("evaluated", bp["evaluated"], "| best:", bb["measures"], "capex", bb["capex"], "NPV", round(bb["npv"]), "EUI", round(bb["eui_before"]), "->", round(bb["eui_after"]))
for r in sorted(bp["pareto"], key=lambda r: r["capex"]):
    print(f"  pareto capex {r['capex']:>7,} carbon saved {r['carbon_saved_kg']:>8,.0f} kg  NPV {r['npv']:>9,.0f}  {r['measures']}")
```

*Verified output (executed at build, 0.03s):*

```text
evaluated 39 | best: ['led', 'pv_60kWp'] capex 120000 NPV 96981 EUI 144 -> 100
  pareto capex       0 carbon saved        0 kg  NPV         0  []
  pareto capex  50,000 carbon saved    8,960 kg  NPV     4,982  ['led']
  pareto capex  70,000 carbon saved   26,400 kg  NPV    91,999  ['pv_60kWp']
  pareto capex 120,000 carbon saved   35,360 kg  NPV    96,981  ['led', 'pv_60kWp']
  pareto capex 210,000 carbon saved   40,222 kg  NPV   -23,158  ['heat_pump', 'pv_60kWp']
  pareto capex 240,000 carbon saved   40,881 kg  NPV    -2,844  ['insulation', 'led', 'pv_60kWp']
  pareto capex 260,000 carbon saved   49,182 kg  NPV   -18,176  ['heat_pump', 'led', 'pv_60kWp']
  pareto capex 360,000 carbon saved   51,351 kg  NPV  -104,869  ['heat_pump', 'led', 'glazing_B', 'pv_60kWp']
  pareto capex 380,000 carbon saved   51,989 kg  NPV  -120,951  ['insulation', 'heat_pump', 'led', 'pv_60kWp']
```

The best-NPV package (LED + PV) cuts EUI from 144 to 100 kWh/m² and saves about 35 t CO₂ a year. The Pareto set shows
what deeper decarbonisation costs. Adding a heat pump raises carbon savings to 49 t but turns NPV negative. That is a
policy or carbon-price decision for the owner, not an optimiser's.

### 12.3 Uncertainty: prices and the performance gap

Real retrofits rarely save what the model says. This is the *performance gap*. The SDK runs a Monte Carlo over:
- lognormal energy prices;
- a normal performance factor on the savings.

It reports P10, P50 and P90 NPV, and the probability that NPV is positive.

```python
best_ms = [mm for mm in M if mm.id in bb["measures"]]
def run(pr, k):
    r = evaluate(Z, S0, Ct, best_ms, pr, F, horizon=20)
    ann = r["annual_saving"] * k
    return {"npv": -r["capex"] + ann * (1 - 1.08 ** -20) / 0.08}
u = npv_uncertainty(run, P, n=300, price_sd=0.25, perf_sd=0.2)
print({k: round(v, 3) if k == "p_positive" else round(v) for k, v in u.items()})
```

*Verified output (executed at build, 0.27s):*

```text
{'P10': 21601, 'P50': 84586, 'P90': 199667, 'p_positive': 0.957}
```

### 12.4 Read-only automation by default

Gateways map BACnet, Modbus, KNX, MQTT and OPC UA points with Haystack-style tags, and read them as
`actual_operating_measurement` evidence. Writing a setpoint requires a complete `ControlAuthorisation`:
- engineering sign-off;
- a cybersecurity assessment;
- customer authorisation;
- a fail-safe design.

Without all four, `write` raises `SafetyError`.

```python
pts = [Point("ahu1.sat", "BACnet", "analogInput:12", ["temp", "air", "supply", "ahu"], "degC"),
       Point("ahu1.sp", "BACnet", "analogValue:3", ["temp", "sp"], "degC", writable_in_bms=True)]
gw = Gateway(pts, lambda p: 13.5)
print(gw.read("ahu1.sat"))
for attempt in ("before authorisation", "incomplete authorisation"):
    try:
        if attempt == "incomplete authorisation":
            gw.authorise(ControlAuthorisation("PE/2231", "", "client letter 14", "FS-07"))
        gw.write("ahu1.sp", 14.0)
    except Exception as e:
        print(f"{attempt}: {type(e).__name__}: {e}")
gw.authorise(ControlAuthorisation("PE/2231", "CYB-2026-09", "client letter 14", "FS-07")); gw.write("ahu1.sp", 14.0)
print("authorised write logged:", gw.log[-1]["op"], gw.log[-1]["point"], gw.log[-1]["value"])
```

*Verified output (executed at build, 0.00s):*

```text
{'point': 'ahu1.sat', 'value': 13.5, 'unit': 'degC', 'evidence': 'actual_operating_measurement'}
before authorisation: SafetyError: direct control is disabled: advisory mode only (no engineering/cyber/customer/fail-safe authorisation on record)
incomplete authorisation: SafetyError: control authorisation incomplete: ['cybersecurity_assessment']
authorised write logged: write ahu1.sp 14.0
```

Even with 25% price volatility and a 20% performance gap, the LED + PV package has about a 96% chance of a positive
NPV. Its P10 is still positive.

**Labs:** use case 12 (labs 551–600) builds retrofit measures, interaction reports, package enumeration, Pareto sets,
Monte Carlo NPV and safe gateways.

---

# Part 5 — Facility scheduling and property operations (§10)

QUFlow Property sits **on top of** a CMMS or IWMS (Maximo, Planon, Archibus…). It coordinates and optimises the work.
The work-order system of record stays where it is.

## Chapter 13 — Reliability and maintenance prioritisation

### 13.1 Weibull reliability

The time to failure T of a component is often Weibull(β, η):

| Quantity | Formula |
|---|---|
| Reliability | R(t) = exp(−(t/η)^β) |
| Hazard | h(t) = (β/η)(t/η)^(β−1) |
| MTBF | η·Γ(1 + 1/β) |
| Conditional failure in the next Δ, given survival to age a | 1 − R(a+Δ)/R(a) |

The shape β tells you what kind of maintenance can work:
- **β < 1:** infant mortality.
- **β = 1:** random, memoryless failures. Age does not matter, so preventive replacement *cannot* help.
- **β > 1:** wear-out. Preventive replacement can pay.

**Fitting by median-rank regression.** Sort the n failure times and assign Bernard's median ranks
F̂ᵢ = (i − 0.3)/(n + 0.4). The linearised form ln(−ln(1 − F)) = β ln t − β ln η is then a straight line, with slope β.

```python
import datetime as dt
from quflow_property.facilities import *
rng = np.random.default_rng(0)
w = weibull_fit(6.0 * rng.weibull(2.5, 400))
print({k: (round(v, 3) if isinstance(v, float) else v) for k, v in w.items()})
for a in (1, 4, 8):
    print(f"  P(fail within 1 y | age {a}):  wear-out β=3 {failure_probability(3.0, 5.0, a, 1):.3f}   random β=1 {failure_probability(1.0, 5.0, a, 1):.3f}")
try:
    weibull_fit([1, 2])
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
{'beta': 2.341, 'eta': 6.379, 'mtbf': 5.652, 'wear_out': True, 'method': 'median-rank regression (Bernard)'}
  P(fail within 1 y | age 1):  wear-out β=3 0.054   random β=1 0.181
  P(fail within 1 y | age 4):  wear-out β=3 0.386   random β=1 0.181
  P(fail within 1 y | age 8):  wear-out β=3 0.824   random β=1 0.181
refused: at least three failure times are needed to fit a Weibull model
```

With β = 1 the probability is the same at every age, which is what "memoryless" means. Planned replacement of such
components wastes money.

### 13.2 Obligations are not scores

Statutory and contractual inspections are **mandatory** and carry due dates:
- lift thorough examinations;
- fire-alarm servicing;
- pressure systems;
- generators;
- legionella control.

They are never ranked against model scores. Everything else gets an explainable risk score:

  score = P(failure within horizon) × consequence + urgency
  consequence = 0.5·criticality + 0.3·occupant impact + 0.2·operational impact

Each component of the score is reported. Missing parts delay the earliest start. They do not lower the risk.

```python
D = dt.date(2026, 6, 1)
assets = [FacilityAsset("chiller-1", "B1", "hvac", "X", 2008, 20, 2, 4, 2e5, occupant_impact=4, operational_impact=4),
          FacilityAsset("lift-1", "B2", "lift", "Y", 2015, 25, 4, 5, 3e5, occupant_impact=5),
          FacilityAsset("pump-3", "B1", "pump", "Z", 2012, 15, 3, 3, 3e4),
          FacilityAsset("lights-L4", "B1", "lighting", "Z", 2020, 15, 5, 1, 2e4, occupant_impact=2, operational_impact=1)]
obl = [Obligation("LE-1", "lift-1", "lift thorough examination", 180, dt.date(2025, 11, 1), "lifting-equipment regulations (illustrative)"),
       Obligation("FA-2", "B1-fire", "fire alarm service", 90, dt.date(2026, 4, 20), "fire code s.7 (illustrative)")]
pr = prioritise(assets, obl, D, weibull={"pump": {"beta": 2.2, "eta": 12.0}}, parts_eta_days={"chiller-1": 10})
for m in pr["mandatory"]:
    print(f"  MANDATORY {m['obligation']} {m['regime']:<28} due {m['due']} overdue={m['overdue']} ({m['basis']})")
for r in pr["ranked"]:
    print(f"  {r['asset']:<10} score {r['score']:.2f} = P {r['p_failure']:.2f} × C {r['consequence']:.1f} + U {r['urgency']:.0f}  [{r['basis']}] earliest start +{r['earliest_start_days']} d")
```

*Verified output (executed at build, 0.00s):*

```text
  MANDATORY LE-1 lift thorough examination    due 2026-04-30 overdue=True (LEGAL/CONTRACTUAL: lifting-equipment regulations (illustrative))
  MANDATORY FA-2 fire alarm service           due 2026-07-19 overdue=False (LEGAL/CONTRACTUAL: fire code s.7 (illustrative))
  chiller-1  score 2.14 = P 0.54 × C 4.0 + U 0  [condition/age heuristic (no failure history)] earliest start +10 d
  lift-1     score 0.92 = P 0.20 × C 4.6 + U 0  [condition/age heuristic (no failure history)] earliest start +0 d
  pump-3     score 0.64 = P 0.21 × C 3.0 + U 0  [Weibull β=2.20, η=12.0] earliest start +0 d
  lights-L4  score 0.07 = P 0.05 × C 1.3 + U 0  [condition/age heuristic (no failure history)] earliest start +0 d
```

The lift examination is overdue. That is a legal fact, shown at the top on its own list, whatever any model thinks.

The chiller tops the model ranking. It is 18.4 years into a 20-year service life (not yet past it, so its urgency is
0) and in poor condition (2/5), so its heuristic failure probability is 0.54. It also has high consequences (4.0).

The pump is the only asset with a fitted Weibull model. Its score uses the conditional probability of failure given
its 14 years of survival, not a guess from condition.

The chiller's parts arrive in 10 days. That delays the earliest start but does not change the score: waiting for parts
does not make the chiller safer.

**Labs:** use case 13 (labs 601–650) builds Weibull fitting, conditional failure probabilities, obligation registers
and explainable risk scores.

---

## Chapter 14 — Work scheduling and space

### 14.1 Scheduling maintenance work (MILP)

Let x_{w,k,s} = 1 when work order w starts at slot s with technician k. A start is **admissible** only when all of the
following hold:
- the technician has the skill and a *valid* (unexpired) certificate;
- every slot of the job lies within their shift;
- the job is inside the order's window and after its parts arrive;
- disruptive work avoids occupied hours;
- mandatory work finishes by its statutory due slot.

The model constraints are then:
- each order is done at most once, and mandatory orders exactly once (a **legal** constraint);
- a technician does one job at a time;
- precedence: for w after p,

  Σ(s − H)·x_w − Σ(s + d_p)·x_p ≥ −H

  which forces start_w ≥ finish_p when both are scheduled and is slack otherwise; and w may only be scheduled if p is.

The objective is Σ priority − lateness − travel − cost.

```python
techs = [Technician("k1", {"hvac", "electrical"}, {"f_gas": dt.date(2027, 1, 1)}, set(range(0, 8)) | set(range(24, 32)), "B1"),
         Technician("k2", {"lift", "electrical"}, {"lift_cert": dt.date(2026, 1, 1)}, set(range(0, 8)), "B2"),
         Technician("k3", {"lift"}, {"lift_cert": dt.date(2027, 1, 1)}, set(range(24, 32)), "B2")]
W = [WorkOrder("w1-chiller", "chiller-1", "B1", 3, "hvac", "f_gas", priority=5),
     WorkOrder("w2-lift-exam", "lift-1", "B2", 2, "lift", "lift_cert", mandatory_by=32, priority=1),
     WorkOrder("w3-db-swap", "db", "B1", 2, "electrical", disruptive=True, priority=3),
     WorkOrder("w4-ahu", "ahu", "B1", 2, "hvac", after=["w1-chiller"], priority=2, parts_ready=4)]
occupied = set(range(1, 6))
sw = schedule_work(W, techs, 48, D, occupied=occupied)
print(sw.summary())
for p in sw.details["plan"]:
    print("  ", p)
print("unscheduled:", sw.details["unscheduled"])
bad = schedule_work([WorkOrder("w9", "lift-2", "B2", 2, "lift", "lift_cert", mandatory_by=8)], techs, 48, D)
print(bad.status.value, "|", bad.details["proof"], "|", bad.details["rejected"])
```

*Verified output (executed at build, 0.02s):*

```text
OPTIMAL via HiGHS (objective 10.39, gap 0.00%; proven=True)
   {'work_order': 'w1-chiller', 'technician': 'k1', 'start': 0, 'end': 3, 'mandatory': False}
   {'work_order': 'w4-ahu', 'technician': 'k1', 'start': 4, 'end': 6, 'mandatory': False}
   {'work_order': 'w3-db-swap', 'technician': 'k2', 'start': 6, 'end': 8, 'mandatory': False}
   {'work_order': 'w2-lift-exam', 'technician': 'k3', 'start': 24, 'end': 26, 'mandatory': True}
unscheduled: {}
INFEASIBLE | mandatory w9 has no admissible technician/slot before slot 8 | {'k1': ['lacks skill lift', 'no valid lift_cert certificate'], 'k2': ['no valid lift_cert certificate']}
```

Every rule is visible in the plan:
- The lift examination goes to k3, because k2's lift certificate expired on 1 January 2026.
- The distribution-board swap is disruptive, so it avoids the occupied slots 1–5.
- The AHU job waits for both its parts (slot 4) and the chiller job.
- A statutory lift job due by slot 8 has nobody qualified on shift. That is reported as INFEASIBLE with a proof and
  the rejection reasons, never silently dropped.

### 14.2 Space utilisation from aggregate counts only

| Metric | Definition |
|---|---|
| Utilisation | hours used / hours available |
| Occupancy when used | mean count / capacity |

A room can be busy all day with two people in a twelve-seat room. That calls for right-sizing, not more rooms. The SDK
accepts **aggregate counts only**. Records carrying personal fields (badge ID, email, name) are refused.

```python
u = space_utilisation({"Board": 12, "Huddle-1": 4, "Training": 30},
                      {"Board": [0, 2, 0, 0, 3, 0, 0, 0], "Huddle-1": [4, 3, 4, 4, 3, 2, 4, 3], "Training": [3, 2, 4, 2, 3, 2, 2, 3]}, 8)
for r in u:
    print(f"  {r['room']:<9} cap {r['capacity']:>2} utilisation {r['utilisation']:.2f} occupancy-when-used {r['occupancy_when_used']:.2f} -> {r['recommendation']}")
try:
    check_aggregate([{"room": "Board", "count": 3, "badge_id": "A17"}])
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  Board     cap 12 utilisation 0.25 occupancy-when-used 0.21 -> right-size (rooms used by small groups)
  Huddle-1  cap  4 utilisation 1.00 occupancy-when-used 0.84 -> high demand: add capacity or booking rules
  Training  cap 30 utilisation 1.00 occupancy-when-used 0.09 -> right-size (rooms used by small groups)
refused: space analytics accepts aggregate counts only; remove personal fields ['badge_id']
```

### 14.3 Allocating meetings to rooms (MILP)

Assign each booking to a room with enough capacity and the required features, with no overlaps, minimising empty
seats. An "unallocated" slack with a large penalty keeps the model feasible, so overload shows up as unallocated
bookings rather than as an infeasible model.

```python
rooms = {"big": (12, {"video"}), "small": (4, set()), "mid": (8, {"video"})}
bk = [Booking("b1", 9, 10, 3), Booking("b2", 9, 11, 7, {"video"}), Booking("b3", 10, 12, 10, {"video"}), Booking("b4", 9, 10, 4)]
a = allocate_rooms(bk, rooms)
print(a.summary(), a.details["allocation"], "| unallocated", a.details["unallocated"])
crowded = allocate_rooms(bk + [Booking("b5", 9, 10, 11, {"video"})], rooms)
print("with an extra 11-person video call at 9:00:", crowded.details["allocation"], "| unallocated", crowded.details["unallocated"])
```

*Verified output (executed at build, 0.06s):*

```text
OPTIMAL via HiGHS (objective 12, gap 0.00%; proven=True) {'b1': 'small', 'b2': 'mid', 'b3': 'big', 'b4': 'big'} | unallocated []
with an extra 11-person video call at 9:00: {'b2': 'mid', 'b3': 'big', 'b4': 'small', 'b5': 'big'} | unallocated ['b1']
```

### 14.4 Forecasting space demand

A linear trend plus additive seasonality, fitted on weekly peaks, with a ±1.96σ band. It is labelled a
**forecast**, which is never evidence of actual use.

```python
fc = forecast_space_demand([30, 35, 40, 32, 33, 38, 43, 35, 36, 41, 46, 38], horizon=4)
print([round(x, 1) for x in fc["forecast"]], [tuple(round(v, 1) for v in iv) for iv in fc["interval_95"]], fc["evidence"])
```

*Verified output (executed at build, 0.00s):*

```text
[39.3, 44.3, 49.3, 41.3] [(39.0, 39.5), (44.0, 44.5), (49.0, 49.5), (41.0, 41.5)] forecast
```

These weekly peaks are almost exactly a trend plus a four-week cycle, so the band is narrow (±0.25). On real sensor
data the residual spread, and therefore the band, would be far wider. The band is computed from the residuals, never
assumed.

**Labs:** use case 14 (labs 651–700) builds the scheduling MILP rule by rule, space metrics, privacy checks, room
allocation and demand forecasts.

---

## Chapter 15 — Asset lifecycle decisions

### 15.1 Optimal replacement age

Under **minimal repair**, a repaired component is "as bad as old", so the expected number of failures by age t is the
cumulative hazard H(t) = (t/η)^β. Replacing at age n gives the equivalent annual cost:

  EAC(n) = [C + Σₜ₌₁ⁿ c_r·(H(t) − H(t−1))·(1+i)⁻ᵗ − Sₙ·(1+i)⁻ⁿ] · CRF(i, n),  CRF = i/(1 − (1+i)⁻ⁿ)

The optimal age minimises EAC. With β ≤ 1 there is no wear-out and EAC keeps falling, so the optimum is to run to
failure, unless criticality says otherwise.

```python
ra = replacement_age(10000, 1500, 2.5, 8, 0.06, [8000 * 0.85 ** n for n in range(30)])
print("wear-out: optimal age", ra["optimal_age"], "EAC", round(ra["min_eac"]), "| EAC at ages 3, 6, 9, 12, 15:", [round(ra["eac"][a - 1]) for a in (3, 6, 9, 12, 15)])
flat = replacement_age(10000, 1500, 1.0, 8, 0.06, [0] * 30)
print("random failures: optimal age", flat["optimal_age"], "(the horizon) |", flat["note"])
```

*Verified output (executed at build, 0.00s):*

```text
wear-out: optimal age 15 EAC 1388 | EAC at ages 3, 6, 9, 12, 15: [1967, 1638, 1480, 1408, 1388]
random failures: optimal age 30 (the horizon) | with β ≤ 1 (no wear-out) the EAC keeps falling: run to failure unless criticality says otherwise
```

### 15.2 Repair or replace now?

This compares the expected present value of costs over the next five years:
- **keep:** repair now, then expected repairs at the asset's current age;
- **replace:** the share of a new unit's capital consumed over five years, plus the much lower expected repairs of a
  new unit.

```python
for age in (6, 10, 14):
    rr = repair_or_replace(age, 800, 3.0, 10, 1500, 10000, 0.06, 20)
    print(f"  age {age:>2}: keep {rr['pv_keep_5y']:>8,.0f}  replace {rr['pv_replace_5y_share']:>8,.0f}  -> {rr['recommend']}")
```

*Verified output (executed at build, 0.00s):*

```text
  age  6: keep    2,172  replace    2,647  -> repair
  age 10: keep    3,746  replace    2,647  -> replace
  age 14: keep    5,927  replace    2,647  -> replace
```

The answer flips with age. That is why it must be computed per asset, with its own failure history, rather than set by
a blanket policy.

**Labs:** use case 15 (labs 701–750) builds cumulative hazards, EAC curves, replacement ages and repair-or-replace
decisions.

---

# Part 6 — Urban development and land-use planning (§11, §24)

This module is decision support for developers, planners and authorities. A development scenario is **not** a
development right. Results from an unverified parcel record are labelled INDICATIVE. Only the planning authority
approves or refuses.

## Chapter 16 — Development envelopes and infrastructure

### 16.1 The zoning envelope

A rectangular plot has frontage w, depth d and setbacks (front, side, rear). The rules give:

| Quantity | Formula |
|---|---|
| Buildable footprint | A_b = min((w − 2·s_side)·(d − s_front − s_rear), coverage_max·A_plot) |
| Storeys | ⌊H_max / storey height⌋ |
| Gross floor area | GFA = min(FAR·A_plot, A_b·storeys) |
| Units | min(⌊GFA·efficiency / unit size⌋, ⌊density_max·A_plot/10⁴⌋) |
| Parking | units × ratio. Surface parking needs about 25 m² a space of unbuilt land; otherwise it must be structured, at a much higher cost |

The **binding** constraint (FAR, height/coverage, density or floor area) is reported, because that is what a designer
or a rezoning request would target.

```python
from quflow_property.urban import *
RULE = ZoningRule("R3", {"residential", "mixed_use"}, 2.5, 24, 0.5, 6, 3, 4, 250, 1.0, source="county bylaw s.12 (illustrative)")
p = Parcel("LR/209/1147", 40, 60, "R3", "EPSG:21037")
e = envelope(p, RULE, "residential")
print({k: v for k, v in e.items() if k not in ("rule_source",)})
print("by hand: footprint", min((40 - 6) * (60 - 10), 0.5 * 2400), "| storeys", int(24 // 3.2), "| GFA", min(2.5 * 2400, 1200 * 7),
      "| units", min(int(6000 * 0.8 // 75), int(250 * 2400 / 1e4)))
print(envelope(p, RULE, "industrial"))
print(envelope(Parcel("thin", 5, 60, "R3", "EPSG:21037"), RULE, "residential"))
try:
    Parcel("geo", 40, 60, "R3", "EPSG:4326")
except Exception as ex:
    print("refused:", ex)
```

*Verified output (executed at build, 0.01s):*

```text
{'permitted': True, 'use': 'residential', 'plot_m2': 2400, 'footprint_m2': 1200.0, 'storeys': 7, 'gfa_m2': 6000.0, 'binding': 'FAR', 'evidence': 'INDICATIVE (unverified parcel)', 'units': 60, 'units_binding': 'density', 'parking_spaces': 60, 'surface_parking_fits': False, 'warning': 'parcel boundary/title not verified — this is not a statement of development rights'}
by hand: footprint 1200.0 | storeys 7 | GFA 6000.0 | units 60
{'permitted': False, 'reason': 'industrial not permitted in R3 (county bylaw s.12 (illustrative))'}
{'permitted': False, 'reason': 'setbacks leave no buildable footprint'}
refused: parcel geo: planning geometry needs a projected CRS (got EPSG:4326)
```

The density cap binds before floor area: 60 units, not 64. Surface parking for 60 cars needs 1,500 m², but only 1,200
m² of the plot is unbuilt. The scheme needs a basement or podium, and that cost belongs in the appraisal. A WGS84
(degrees) parcel is refused, because areas computed in degrees are meaningless.

### 16.2 Infrastructure capacity is a separate question

Land capacity never implies infrastructure capacity. Demand per scenario uses screening rates:

| Demand | Rate |
|---|---|
| Population | 3.2 persons per unit |
| Water | 120 L/person/day |
| Wastewater | 0.8 × water |
| Electricity | 3 kVA per unit |
| Peak trips | 0.6 per unit |
| School places | 0.5 per unit |

Each demand is compared with the remaining capacity in a utility letter. **Unknown** capacity (None) is reported as
unknown. It is never assumed to be enough.

```python
cap = InfraCapacity(water_lpd=30000, wastewater_lpd=25000, electricity_kva=200, road_trips_peak=60, school_places=None,
                    source="utility capacity letter 2026-05 (illustrative)")
ic = infrastructure_check({"units": 60}, cap)
print({k: ({kk: round(vv) for kk, vv in v.items()} if isinstance(v, dict) else v) for k, v in ic.items()})
rows = compare_land_uses(p, RULE, ["residential", "mixed_use", "industrial"], cap,
                         {"residential": 120000, "mixed_use": 135000, "industrial": 60000},
                         {"residential": 80000, "mixed_use": 90000, "industrial": 40000})
for r in rows:
    print({k: (round(v) if isinstance(v, float) else v) for k, v in r.items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'population': 192.0, 'demand': {'water_lpd': 23040, 'wastewater_lpd': 18432, 'electricity_kva': 180, 'road_trips_peak': 36, 'school_places': 30}, 'shortfalls': {}, 'unknown_capacity': ['school_places'], 'infrastructure_ok': False, 'note': 'screening rates; utility providers confirm capacity', 'capacity_source': 'utility capacity letter 2026-05 (illustrative)'}
{'use': 'residential', 'gfa_m2': 6000, 'units': 60, 'population': 192, 'revenue': 720000000, 'cost': 480000000, 'margin': 240000000, 'infrastructure_shortfalls': {}, 'land_m2_per_unit': 40}
{'use': 'mixed_use', 'gfa_m2': 6000, 'units': 44, 'population': 141, 'revenue': 810000000, 'cost': 540000000, 'margin': 270000000, 'infrastructure_shortfalls': {'electricity_kva': 40.0, 'road_trips_peak': 11.400000000000006}, 'land_m2_per_unit': 55}
{'use': 'industrial', 'permitted': False, 'reason': 'industrial not permitted in R3 (county bylaw s.12 (illustrative))'}
```

`infrastructure_ok` is False even though nothing is short. The school capacity is unknown, and *unknown* is not
*enough*. Mixed use earns the largest margin (270M against 240M), but its commercial floor space needs 40 kVA more power and
11 more peak-hour trips than the utility letter and the road capacity allow. Planners need both numbers side by side.

### 16.3 Cadastral overlaps

Parcel polygons from different sources often overlap. The SDK computes each pairwise overlap area with
Sutherland–Hodgman clipping, and lists every overlap above a tolerance as a **conflict to resolve with the survey**. It
never "fixes" one automatically.

```python
parcels = {"LR/1": [(0, 0), (40, 0), (40, 60), (0, 60)], "LR/2": [(38, 0), (80, 0), (80, 60), (38, 60)],
           "LR/3": [(80, 0), (120, 0), (120, 60), (80, 60)]}
print(parcel_overlaps(parcels), "| area of LR/1:", polygon_area(parcels["LR/1"]))
```

*Verified output (executed at build, 0.00s):*

```text
[{'a': 'LR/1', 'b': 'LR/2', 'overlap_m2': 120.0}] | area of LR/1: 2400.0
```

**Labs:** use case 16 (labs 751–800) builds envelopes, binding constraints, unit and parking capacity,
infrastructure checks, land-use comparisons and overlap detection.

---

## Chapter 17 — Spatial analysis and planning workflows

### 17.1 Multi-criteria suitability, and how robust it is

Each layer is normalised to [0, 1], flipped where lower is better (for example slope), and combined with **explicit
weights that sum to 1**. Hard exclusions (flood zones, protected land) are masked out, not penalised.

Weights are value judgements, so `rank_stability` perturbs them, drawing from a Dirichlet distribution around the
stated weights. It reports how often the top sites stay on top.

```python
rng = np.random.default_rng(0)
L = {"slope": rng.uniform(0, 30, (8, 8)), "access": rng.uniform(0, 1, (8, 8)), "services": rng.uniform(0, 1, (8, 8))}
B = {"slope": False, "access": True, "services": True}
Wt = {"slope": 0.3, "access": 0.45, "services": 0.25}
ex = np.zeros((8, 8), bool); ex[0, :] = True; ex[:, 7] = True        # river corridor and protected forest edge
s = suitability(L, Wt, B, ex)
top = np.argsort(-np.nan_to_num(s["score"].ravel(), nan=-1))[:5]
print("top cells:", [divmod(int(i), 8) for i in top], "| excluded cells:", int(np.isnan(s["score"]).sum()))
for c in (50, 10):
    st = rank_stability(L, Wt, B, ex, n=300, concentration=c, top=5)
    print(f"  concentration {c}: mean top-5 overlap {st['mean_overlap']:.2f}")
try:
    suitability(L, {"slope": 0.5, "access": 0.6, "services": 0.1}, B)
except Exception as e2:
    print("refused:", e2)
```

*Verified output (executed at build, 0.09s):*

```text
top cells: [(1, 5), (5, 3), (4, 3), (2, 5), (6, 0)] | excluded cells: 15
  concentration 50: mean top-5 overlap 0.79
  concentration 10: mean top-5 overlap 0.68
refused: weights must sum to 1
```

A high concentration means the stakeholders roughly agree on the weights. A low concentration means the weights are
contested. If the top sites change under plausible disagreement, the analysis has found *contested* sites, and
consultation must settle them.

### 17.2 Accessibility: the two-step floating catchment area

1. For each facility j: Rⱼ = Sⱼ / Σ_{k: d_kj ≤ d₀} Pₖ, its supply per person in its catchment.
2. For each place i: Aᵢ = Σ_{j: d_ij ≤ d₀} Rⱼ, the supply per person it can reach.

Network distances come from NetworkX shortest paths on a road graph, not straight lines.

```python
import networkx as nx
G = nx.Graph()
edges = [("A", "B", 1.2), ("B", "C", 0.8), ("C", "D", 1.5), ("D", "E", 1.0), ("B", "F", 2.2), ("F", "E", 0.9), ("A", "G", 3.0)]
G.add_weighted_edges_from(edges, weight="length")
homes, clinics = ["A", "C", "E", "G"], ["B", "E"]
Dn = network_distances(G, homes, clinics)
print("network km:\n", Dn)
acc = accessibility_2sfca(Dn, [4000, 2500, 3000, 1500], [6, 4], d0=2.5)
print("doctors per person within 2.5 km:", np.round(acc["accessibility"] * 1000, 3), "per 1,000 | unserved:", acc["unserved_population"])
```

*Verified output (executed at build, 0.00s):*

```text
network km:
 [[1.2 4.3]
 [0.8 2.5]
 [3.1 0. ]
 [4.2 7.3]]
doctors per person within 2.5 km: [0.923 1.65  0.727 0.   ] per 1,000 | unserved: 1500.0
```

Settlement G is 4.2 km from the nearest clinic by road (G→A→B), so its 1,500 people are **unserved**. A city-wide average would
hide them.

### 17.3 Where to put facilities: maximal covering and p-median (MILP)

| Model | Objective |
|---|---|
| Maximal covering | open p sites to maximise the demand within d₀ (zᵢ ≤ Σ_{j covers i} yⱼ); existing facilities can be forced open |
| p-median | open exactly p sites to minimise Σ demand × distance to the assigned site |

The two objectives answer different questions, so they can pick different sites. On this data both choose sites 0
and 4, and both match brute-force enumeration, which proves the MILPs are right. Coverage counts people within d₀
regardless of how far inside the radius they are. The median counts every kilometre.

```python
import itertools
Dm = rng.uniform(0, 10, (10, 5)); pop = rng.integers(10, 100, 10)
mc = maximal_covering(Dm, pop, 2, 4)
best = max(sum(pop[i] for i in range(10) if any(Dm[i, j] <= 4 for j in c)) for c in itertools.combinations(range(5), 2))
print(mc.summary(), "| opened", mc.details["opened"], "| share covered", round(mc.details["share"], 3), "| brute force best", best)
pm = p_median(Dm, pop, 2)
bestm = min(sum(pop[i] * min(Dm[i, j] for j in c) for i in range(10)) for c in itertools.combinations(range(5), 2))
print(pm.summary(), "| opened", pm.details["opened"], "| mean distance", round(pm.details["mean_distance"], 3), "| brute force", round(float(bestm), 3))
```

*Verified output (executed at build, 0.05s):*

```text
OPTIMAL via HiGHS (objective 507, gap 0.00%; proven=True) | opened [0, 4] | share covered 0.788 | brute force best 507
OPTIMAL via HiGHS (objective 1653.5, gap 0.00%; proven=True) | opened [0, 4] | mean distance 2.572 | brute force 1653.504
```

### 17.4 Prioritising development under infrastructure limits (MILP)

Choose parcels, all or nothing, to meet a housing target and maximise suitability-weighted units, within the budget
and each service zone's infrastructure capacity. The infrastructure constraints are **physical**.

```python
cand = [{"id": f"P{i}", "units": 40 + 10 * i, "cost": 5 + i, "suitability": 0.5 + 0.05 * i, "zone": "Z1" if i < 3 else "Z2"} for i in range(6)]
r = prioritise_development(cand, 150, 20, {"Z1": 120, "Z2": 200})
print(r.summary(), r.details["selected"])
bad = prioritise_development(cand, 500, 20, {"Z1": 120, "Z2": 200})
print(bad.status.value, [(c["constraint"], c["kind"]) for c in bad.details["why"]["iis"]], "| hard:", bad.details["why"]["hard"])
print("units on all candidate parcels:", sum(q["units"] for q in cand))
```

*Verified output (executed at build, 0.04s):*

```text
OPTIMAL via HiGHS (objective 123.5, gap 0.00%; proven=True) ['P4', 'P5']
INFEASIBLE [('housing', 'mandate')] | hard: []
units on all candidate parcels: 390
```

A target of 500 homes is impossible here for a simpler reason than budget: all six candidate parcels together hold
only 390 units. The IIS is the housing constraint alone. It is a *mandate* (a policy target), not a hard constraint,
so the honest answer to the council is: find more land, or revise the target.

The feasible plan picks P4 and P5. Together they hold 170 units in zone Z2 for a cost of 19, within the budget of 20.

### 17.5 Growth scenarios and resilience screening

A cellular automaton grows a city: a cell urbanises with probability ∝ rate × suitability × the urban share of its
eight neighbours, with exclusions respected. It is labelled a **simulation**, an exploratory scenario, never a forecast.

```python
river = np.zeros((12, 12), bool); river[:, 6] = True                 # a river the city may not build on
g = cellular_growth(np.ones((12, 12)), np.eye(12, dtype=bool) & ~river, 6, 0.6, exclude=river)
print("urban cells by step:", g["history"], "| river cells urbanised:", int((g["urban"] & river).sum()), "|", g["evidence"])
es = exposure_screen([Parcel("a", 10, 10, "R3", "EPSG:21037", flood_zone=True), Parcel("b", 10, 30, "R3", "EPSG:21037")], {"a": 0.3, "b": 0.05})
print(es)
```

*Verified output (executed at build, 0.00s):*

```text
urban cells by step: [11, 15, 19, 27, 30, 37, 46] | river cells urbanised: 0 | simulation (exploratory scenario, not a forecast)
{'flood_exposed_share': 0.25, 'flood_parcels': ['a'], 'low_tree_cover_parcels': ['b'], 'level': 'SCREENING indicator — not a flood risk assessment or heat study'}
```

### 17.6 The planning workflow: software supports, the authority decides

A planning case moves draft → submitted → consultation → under review → approved / refused / deferred:
- consultation must record responses, or a nil return, before review;
- only the role `planning_authority` can decide.

```python
case = PlanningCase("PC-2026-14", "LR/209/1147", {"units": 60, "storeys": 7})
case.move("submitted", "developer", "applicant"); case.move("consultation", "officer", "planner")
case.comment("residents' association", "parking overspill onto Ngong Lane")
case.move("under_review", "officer", "planner")
for actor, role in (("analytics-bot", "planner"), ("committee", "planning_authority")):
    try:
        case.move("approved", actor, role); print("decided by", actor, "->", case.status)
    except Exception as e3:
        print("refused:", e3)
print(case.history)
```

*Verified output (executed at build, 0.00s):*

```text
refused: only the planning authority decides; the software supports the decision
decided by committee -> approved
[('draft', 'submitted', 'developer'), ('submitted', 'consultation', 'officer'), ('consultation', 'under_review', 'officer'), ('under_review', 'approved', 'committee')]
```

**Labs:** use case 17 (labs 801–850) builds suitability, weight robustness, network accessibility, 2SFCA, covering
and median models, development prioritisation, growth scenarios and the planning workflow.

---

# Part 7 — Scenarios, machine learning and quantum research (§12–14)

## Chapter 18 — Scenarios, governed machine learning and the quantum harness

### 18.1 Scenarios on one snapshot

A scenario is a **named, documented** set of shocks applied to a copy of one base case. The standard set covers:
- a market downturn;
- a rate rise;
- a vacancy rise;
- an energy-price rise;
- an equipment failure;
- climate exposure.

Every scenario in a `ScenarioSet` is bound to the fingerprint of **one** data snapshot. Comparing results computed on
different snapshots is refused, because the differences would mix assumption changes with data changes.

```python
from quflow_property.scenarios import ScenarioSet, STANDARD, compare, Insight, InsightKind, solver_table
from quflow_property.finance import ProForma
base = ProForma(price=520e6, acquisition_cost_rate=0.06, year1_potential_rent=60e6, rent_growth=0.04, vacancy_rate=0.08,
                  opex_year1=14e6, opex_growth=0.05, capex_reserve=1.5e6, hold_years=7, exit_cap_rate=0.095,
                  selling_cost_rate=0.025, loan_ltv=0.4, loan_rate=0.10, amort_years=20)
ss = ScenarioSet({"assets": ["NBO-OFF-1"], "as_of": "2026-06-30"}, base)
for k, v in STANDARD.items():
    ss.add(k, v, f"standard {k.replace('_', ' ')} stress", unit_capex=25e6)
for r in ss.run():
    print(f"  {r['scenario']:<24} unlevered {r['unlevered_irr']:.4f} levered {r['levered_irr']:.4f} min DSCR {r['min_dscr']:.2f} exit {r['exit_value'] / 1e6:,.0f}M")
other = ScenarioSet({"assets": ["NBO-OFF-1"], "as_of": "2026-03-31"}, base); other.add("baseline", {}, "base")
try:
    compare(ss.run(), other.run())
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
  baseline                 unlevered 0.0782 levered 0.0663 min DSCR 1.69 exit 557M
  market_downturn          unlevered 0.0117 levered -0.0545 min DSCR 1.50 exit 345M
  interest_rate_increase   unlevered 0.0726 levered 0.0455 min DSCR 1.48 exit 529M
  vacancy_increase         unlevered 0.0544 levered 0.0276 min DSCR 1.49 exit 491M
  energy_price_increase    unlevered 0.0697 levered 0.0527 min DSCR 1.62 exit 532M
  equipment_failure        unlevered 0.0331 levered -0.0031 min DSCR 1.69 exit 557M
  climate_exposure         unlevered 0.0664 levered 0.0471 min DSCR 1.66 exit 507M
refused: scenarios were run on different data snapshots — results are not comparable
```

Reading the stresses:
- The base case already has negative leverage: at a 10% loan rate the levered IRR (6.6%) is below the unlevered IRR
  (7.8%).
- A market downturn (rents −3% a year, exit cap +100 bp, vacancy +5 points) takes the levered IRR to **−5.5%**. Equity
  loses money while the property still returns 1.2%.
- The equipment-failure scenario adds 25M a year of capex. That leaves the DSCR untouched, because the DSCR is
  NOI-based, but it halves the unlevered return.

A single "base case" hides all of this.

### 18.2 Four kinds of insight

Every analytic output says what kind of statement it is:

| Kind | Question | Uncertainty required? |
|---|---|---|
| Descriptive | what happened | no |
| Diagnostic | why it happened | no |
| Predictive | what may happen | **yes** |
| Prescriptive | what the engine recommends | **yes** |

A forecast without its uncertainty, or a recommendation without its limitations, is refused.

```python
print(Insight(InsightKind.DESCRIPTIVE, "vacancy was 7 % at 30 June", "rent roll 2026-06-30"))
try:
    Insight(InsightKind.PREDICTIVE, "rents will rise 4 % next year", "Holt–Winters")
except Exception as e:
    print("refused:", e)
print(Insight(InsightKind.PREDICTIVE, "rents rise 4 % next year", "Holt–Winters on 2019-26 rents", "95 % interval −1 % to +9 %").kind.value)
print("solvers installed:", [s["solver"] for s in solver_table() if s["installed"]])
```

*Verified output (executed at build, 0.00s):*

```text
Insight(kind=<InsightKind.DESCRIPTIVE: 'what happened'>, statement='vacancy was 7 % at 30 June', evidence='rent roll 2026-06-30', uncertainty=None)
refused: predictive insights must state their uncertainty or limitations
what may happen
solvers installed: ['HiGHS (SciPy)', 'SciPy optimize', 'NetworkX']
```

### 18.3 Forecasting and anomaly detection

**Holt–Winters (additive)** keeps three components:
- level: Lₜ = α(yₜ − Sₜ₋ₘ) + (1−α)(Lₜ₋₁ + Tₜ₋₁);
- trend: Tₜ = β(Lₜ − Lₜ₋₁) + (1−β)Tₜ₋₁;
- season: Sₜ = γ(yₜ − Lₜ) + (1−γ)Sₜ₋ₘ.

The forecast is Lₙ + h·Tₙ + S. The smoothing parameters are chosen by grid search on the one-step SSE. The interval
widens with √h.

**Robust anomalies** use the residual from the seasonal median, scaled by 1.4826 × MAD (a robust σ). A point is
flagged when |r − median| / MAD > k.

```python
from quflow_property import ml
t = np.arange(48)
y = 100 + 2 * t + 10 * np.sin(2 * np.pi * t / 12)
hw = ml.holt_winters(y, 12, 6)
true = 100 + 2 * (48 + np.arange(6)) + 10 * np.sin(2 * np.pi * (48 + np.arange(6)) / 12)
print("forecast:", [round(float(v), 1) for v in hw["forecast"]], "\ntruth:   ", [round(float(v), 1) for v in true], "| params (α, β, γ):", hw["params"])
s = list(50 + 5 * np.sin(np.arange(96) * 2 * np.pi / 24)); s[30] += 40; s[70] -= 25
print("anomalies at:", ml.anomalies(s, 24))
```

*Verified output (executed at build, 0.02s):*

```text
forecast: [196.0, 203.0, 208.7, 212.0, 212.7, 211.0] 
truth:    [196.0, 203.0, 208.7, 212.0, 212.7, 211.0] | params (α, β, γ): (0.5, 0.1, 0.1)
anomalies at: [30, 70]
```

This series is an exact trend plus a season with no noise, so the forecast is exact. That is a correctness test of the
recursions, not evidence of forecasting skill. Both injected anomalies (+40 at index 30 and −25 at index 70) are found,
and nothing else is.

### 18.4 Fairness, privacy and honest validation

- **Fairness.** Compare median ratios (prediction/actual) across groups. A gap above 5% is flagged, which means
  systematic over-valuation in one area.
- **Privacy.** Direct identifiers (national ID, KRA PIN, phone, email) are refused in training data. Aggregates are
  published only for groups of at least k.
- **Validation.** *Rolling-origin* evaluation trains on the past and tests on the next block, then rolls forward.
- **Prediction intervals** use split-conformal calibration.
- **Feature importance** is measured by permutation.
- **Drift** is measured by the population stability index: PSI = Σ (aᵢ − eᵢ)·ln(aᵢ/eᵢ). Above 0.25 means a major
  shift.

In the example below:
- Eastlands is over-valued by 8.5% and Westlands under-valued by 3.5%, a 12-point gap that is flagged.
- Conformal coverage on new data is 96.7%, above the 90% target, as the finite-sample guarantee promises.
- Permutation importance correctly finds that the "noise" feature is irrelevant.

```python
rng = np.random.default_rng(0)
actual = rng.uniform(5e6, 2e7, 400)
groups = ["Eastlands" if i % 2 else "Westlands" for i in range(400)]
pred = actual * np.where(np.array(groups) == "Eastlands", 1.08, 0.97) * rng.lognormal(0, 0.05, 400)
f = ml.valuation_fairness(pred, actual, groups)
print({g: {k: round(v, 3) for k, v in d.items()} for g, d in f["groups"].items()}, "| gap", round(f["median_ratio_gap"], 3), "| flag", f["flag"])
for cols in (["floor_area", "kra_pin"],):
    try:
        ml.check_identifiers(cols)
    except Exception as e:
        print("refused:", e)
print(ml.k_anonymous({"Kilimani": 12, "Runda": 3, "Karen": 7}, 5))
rng = np.random.default_rng(1)
X = rng.normal(size=(600, 3)); yv = X @ [1, 2, 0] + rng.normal(0, 0.5, 600); tt = np.arange(600.0)
print(ml.rolling_origin(lambda: ml.Ridge(), X, yv, tt, [300, 400, 500]))
m = ml.Ridge().fit(X[:300], yv[:300])
q = ml.conformal(m, X[300:450], yv[300:450], 0.1)
print("conformal q", round(q, 3), "| coverage on new data", round(float(np.mean(np.abs(m.predict(X[450:]) - yv[450:]) <= q)), 3))
print("permutation importance:", [(n, round(v, 3)) for n, v in ml.permutation_importance(m, X[450:], yv[450:], ["size", "location", "noise"])])
print("PSI same distribution:", round(ml.psi(rng.normal(0, 1, 3000), rng.normal(0, 1, 3000)), 4), "| shifted by 1 sd:", round(ml.psi(rng.normal(0, 1, 3000), rng.normal(1, 1, 3000)), 3))
```

*Verified output (executed at build, 0.00s):*

```text
{'Eastlands': {'n': 200, 'median_ratio': 1.085, 'COD': 3.901, 'PRD': 1.0}, 'Westlands': {'n': 200, 'median_ratio': 0.965, 'COD': 4.109, 'PRD': 1.0}} | gap 0.12 | flag True
refused: direct identifiers ['kra_pin'] are not accepted in model training data; pseudonymise first
{'k': 5, 'ok': False, 'suppress': ['Runda']}
{'folds': [{'origin': 300, 'n_train': 300, 'mae': 0.4114857953057723}, {'origin': 400, 'n_train': 400, 'mae': 0.4419697258560994}, {'origin': 500, 'n_train': 500, 'mae': 0.3681220223183487}], 'mae': 0.40719251449340677}
conformal q 0.955 | coverage on new data 0.967
permutation importance: [('location', 11.0), ('size', 2.075), ('noise', 0.001)]
PSI same distribution: 0.0088 | shifted by 1 sd: 0.962
```

### 18.5 Model cards and the registry

A model enters the registry with a **card**:
- purpose and training data;
- features and metrics;
- **limitations** (required);
- a data fingerprint.

Promotion to production requires all three:
- a **human** reviewer;
- metrics within their thresholds;
- a fairness review without a flag.

The previous production version is retired.

```python
reg = ml.Registry()
card = ml.ModelCard("avm-nbo", "residential valuation research", "registered deals 2019-26", ["ln_fa", "age", "x", "y"],
                    {"MdAPE": 0.093, "COD": 10.8}, ["urban apartments and houses only; not for land or commercial"], "fp-7c1a")
v = reg.register(card)
for kw in ({"reviewer_kind": "ai"}, {"fairness": f}, {"thresholds": {"MdAPE": 0.08}}):
    try:
        reg.promote("avm-nbo", v, "lead.valuer", **kw)
    except Exception as e:
        print("refused:", e)
print(reg.promote("avm-nbo", v, "lead.valuer", thresholds={"MdAPE": 0.10}).stage, "| version", v)
```

*Verified output (executed at build, 0.00s):*

```text
refused: promotion needs a named human reviewer
refused: fairness review flagged a material group gap
refused: MdAPE 0.093 above threshold 0.08
production | version abb052b6c85e
```

### 18.6 The quantum research harness

Optimisation problems become **QUBOs** (min xᵀQx over binary x) by encoding constraints as penalties:
- capital allocation becomes a knapsack with binary slack bits;
- facility location becomes a p-median with one-hot assignment.

For the p-median:

  Σ dᵢⱼwᵢaᵢⱼ + P(Σⱼ aᵢⱼ − 1)² + P(Σⱼ xⱼ − p)² + P·Σ aᵢⱼ(1 − xⱼ)

The penalty P must exceed any objective gain from violating a constraint.

Every `study` reports the ten §14 items:
1. the problem;
2. its relevance;
3. the encoding;
4. the number of qubits;
5. how constraints are handled;
6. the embedding overhead;
7. the classical baseline;
8. runtime and solution quality;
9. execution cost;
10. a **no-advantage statement**, unless reproducible evidence is supplied.

QAOA here is an exact statevector simulation, not hardware.

```python
from quflow_property.quantum import p_median_qubo, decode_p_median, qaoa_statevector, study
from quflow_property.optimisation import knapsack_qubo, knapsack_01, qubo_brute_force
D3 = np.array([[1, 4], [3, 1], [2, 2]], float); w3 = [1, 1, 1]
Qp, info = p_median_qubo(D3, w3, 1)
xb, eb = qubo_brute_force(Qp)
print("p-median QUBO:", info, "| brute-force energy + constant =", eb + info["constant"], "| decoded objective", decode_p_median(xb, D3, w3, 1))
vals, wts, capk = [6, 10, 12, 7], [1, 2, 3, 2], 5
Qk, nb, Pk = knapsack_qubo(vals, wts, capk)
st = study("retrofit capital knapsack", "choose measures within a capex budget", Qk,
           lambda x: sum(v for v, b in zip(vals, x[:4]) if b) if sum(wt for wt, b in zip(wts, x[:4]) if b) <= capk else None,
           lambda: knapsack_01(vals, wts, capk).objective, "binary slack bits; penalty P above the sum of values", p=1, shots=300)
print({k: st[k] for k in ("problem", "qubits", "quadratic_terms", "constraint_handling", "advantage_claimed")})
for r in st["results"]:
    print("  ", {k: (round(v, 4) if isinstance(v, float) else v) for k, v in r.items()})
print(st["embedding_overhead"]["chimera_physical_estimate"], "physical qubits (Chimera clique estimate) |", st["statement"])
```

*Verified output (executed at build, 2.45s):*

```text
p-median QUBO: {'penalty': 14.0, 'constant': 56.0, 'n_sites': 2, 'n_demand': 3, 'qubits': 8} | brute-force energy + constant = 6.0 | decoded objective 6.0
{'problem': 'retrofit capital knapsack', 'qubits': 7, 'quadratic_terms': 21, 'constraint_handling': 'binary slack bits; penalty P above the sum of values', 'advantage_claimed': False}
   {'method': 'classical production solver', 'objective': 23.0, 'feasible': True, 'seconds': 0.0001}
   {'method': 'simulated annealing (quantum-inspired)', 'objective': 23, 'feasible': True, 'seconds': 0.1537}
   {'method': 'QAOA p=1 (exact statevector simulation)', 'objective': 23, 'feasible': True, 'feasible_share': 0.7433, 'p_optimal': 0.0069, 'seconds': 2.2898}
   {'method': 'QUBO exhaustive enumeration', 'objective': 23, 'feasible': True, 'seconds': 0.0002}
21 physical qubits (Chimera clique estimate) | No quantum advantage is claimed: results come from classical simulation and are compared with classical solvers, which remain the production path.
```

Read the results honestly:
- The classical solver finds the optimum (23) almost instantly.
- Simulated annealing finds it too, orders of magnitude more slowly (compare the `seconds` column).
- Depth-1 QAOA puts only 0.7% probability on the optimal bit string, and 26% of its samples break the budget. It
  reports 23 only because we drew 300 shots and checked each one classically. Exhaustive enumeration of 2⁷ states
  would have been faster.

Seven logical qubits already need about 21 physical qubits after clique embedding. That is why the harness exists: to measure
honestly, not to claim an advantage.

**Labs:** use case 18 (labs 851–900) builds scenario sets, insight labelling, Holt–Winters, anomaly detection,
fairness checks, rolling-origin validation, conformal intervals, PSI, model registries and QUBO studies.

---

# Part 8 — Governance, failure behaviour and the platform (§15–21, §28–32)

## Chapter 19 — Governance and failure behaviour

### 19.1 Data governance: tenancy, roles, clearance, purpose, retention

Property data includes owners' identities, tenants' details, mortgages, building security plans and occupancy. Every
read passes **four** checks, and every attempt is logged, granted or not:
1. **Tenancy:** the reader and the record belong to the same tenant.
2. **Role:** the role may read that data class.
3. **Clearance:** the data class's sensitivity is at or below the reader's clearance.
4. **Purpose:** for personal data, the stated purpose is among the recorded purposes.

Personal data needs a recorded **lawful basis**, as under the Kenya Data Protection Act 2019 s.30 or local law.
Retention periods drive deletion, except where a legal hold applies.

```python
from quflow_property.governance import *
gov = DataGovernance({"tenant_information": 365})
analyst = Principal("ana", "t1", {"analyst"}, clearance=1)
am = Principal("amy", "t1", {"asset_manager"}, clearance=3, purposes={"lease management"})
rec = Record("r1", "t1", "tenant_information", personal=True, lawful_basis="contract", purposes={"lease management"},
             created=dt.date(2024, 1, 1))
for who, purpose in ((analyst, "lease management"), (am, "marketing"), (Principal("x", "t2", {"admin"}, 3), "lease management"), (am, "lease management")):
    try:
        gov.read(who, rec, purpose); print(f"  {who.id:<4} {purpose:<17} GRANTED")
    except Exception as e:
        print(f"  {who.id:<4} {purpose:<17} refused: {e}")
try:
    Record("r2", "t1", "tenant_information", personal=True)
except Exception as e:
    print("refused:", e)
print("due for deletion on 2026-06-01:", gov.due_for_deletion([rec, Record("r3", "t1", "tenant_information", created=dt.date(2024, 1, 1), legal_hold=True)], dt.date(2026, 6, 1)))
```

*Verified output (executed at build, 0.00s):*

```text
  ana  lease management  refused: roles ['analyst'] may not read tenant_information
  amy  marketing         refused: purpose 'marketing' not among the recorded purposes ['lease management']
  x    lease management  refused: cross-tenant access
  amy  lease management  GRANTED
refused: personal data needs a recorded lawful basis (Kenya DPA 2019 s.30 or local law)
due for deletion on 2026-06-01: ['r1']
```

### 19.2 Domain rule checks

Each domain has checks that catch the most damaging mistakes before anything is published.

**Valuation (§22).** The check flags:
- an AVM labelled "certified";
- an undisclosed method;
- a listing used as a sale;
- missing intervals or market coverage;
- an uncalibrated "confidence %";
- a professional report issued without a signature.

**Building (§23).** Prohibited actions are refused outright:
- disabling ventilation;
- overriding fire systems;
- exceeding equipment limits;
- bypassing access control;
- autonomous safety control.

Maintenance tasks need their permits: isolation, confined space, fire watch, lockout.

**Planning (§24).** The check flags:
- "approved" from anyone but the authority;
- rights inferred from unverified parcels;
- approximate zoning treated as legal;
- missing public participation;
- protected attributes used as criteria;
- forecasts presented as guarantees;
- ignored infrastructure.

```python
for v in check_valuation_report({"evidence": "automated_valuation_estimate", "label": "Certified value",
                                 "comparables": [{"id": "L1", "type": "asking_price", "used_as": "sale"}],
                                 "confidence_is_probability": True, "issued_as_professional": True}):
    print("  valuation:", v)
for a in ("disable_ventilation", "override_fire_system"):
    try:
        guard_building_action(a)
    except Exception as e:
        print("  building:", e)
print("  maintenance:", check_maintenance_safety({"live_electrical": True, "lift_work": True, "lockout": False}))
for v in check_planning_output({"statement": "Scheme approved", "issued_by": "quflow", "parcel_verified": False,
                                "presents_as": "development_rights", "criteria": ["slope", "Ethnicity"],
                                "demand_forecast_as_guaranteed": True, "decision_stage": True}):
    print("  planning:", v)
```

*Verified output (executed at build, 0.00s):*

```text
  valuation: an AVM output is labelled as a certified valuation
  valuation: valuation method not disclosed
  valuation: comparable L1 is an unverified listing used as a completed sale
  valuation: AVM uncertainty (interval) not shown
  valuation: confidence presented as a probability without calibration evidence
  valuation: market coverage not reported
  valuation: professional valuation report issued without the required professional review
  building: not permitted: disabling required ventilation
  building: not permitted: overriding fire safety systems
  maintenance: ['live electrical work without an isolation permit', 'lift work without lockout']
  planning: claims planning approval without the planning authority
  planning: development rights inferred from an unverified parcel record
  planning: public participation not recorded
  planning: suitability criteria use protected attributes ['ethnicity'] (discriminatory outcome risk)
  planning: predicted demand presented as a guaranteed outcome
```

### 19.3 The ecosystem boundary

Property owns portfolio analytics, valuation research infrastructure, building-energy optimisation, facility
scheduling and urban analysis. It does **not** own:
- accounting;
- rent collection;
- professional certification;
- statutory approval;
- construction execution.

Calls to sister SDKs go through registered ports and carry a run ID. A construction-to-operations **handover** is
accepted only once commissioning has passed and the asset register is complete.

```python
from quflow_property.ecosystem import Ecosystem, Handover, owner_of
for cap in ("facilities scheduling", "site execution", "rent collection", "statutory planning approval", "drone surveys"):
    print(f"  {cap:<28} -> {owner_of(cap)}")
eco = Ecosystem()
try:
    eco.call("materials_discovery", "predict", [])
except Exception as e:
    print("refused:", e)
h = Handover("B1", "2026-05-30", [{"id": "AHU1", "asset_class": "hvac", "installed": 2026.4, "location": "roof"}],
             {"AHU1": "2028-05-30"}, {"fire_alarm": True, "hvac": False})
print(eco.accept_handover(h)); h.commissioning["hvac"] = True; print(eco.accept_handover(h)["accepted"])
```

*Verified output (executed at build, 0.00s):*

```text
  facilities scheduling        -> quflow-property
  site execution               -> QUFlow Construction SDK
  rent collection              -> external (property management)
  statutory planning approval  -> planning authority
  drone surveys                -> unclassified — decide before building
refused: QUFlow Materials Discovery SDK is not connected; the Property SDK does not duplicate it
{'accepted': False, 'issues': ['commissioning not passed: hvac'], 'assets_registered': 0, 'note': 'construction-phase data stays with the Construction SDK; operations start here'}
True
```

### 19.4 Thirty failure cases

§30 lists thirty ways property systems fail. Each case in the catalogue records:
- the input;
- the expected behaviour;
- the error raised;
- the recovery action;
- the audit event.

`run_all` executes every case against the real SDK and writes each one to a hash-chained ledger.

```python
from quflow_property.failure_tests import CASES, run_all
r = run_all()
print(f"{sum(c['passed'] for c in r['cases'])}/{len(r['cases'])} cases behave as specified | ledger entries {r['ledger_entries']}")
for c in r["cases"]:
    case = next(x for x in CASES if x.id == c["id"])
    print(f"  {c['id']} {'PASS' if c['passed'] else 'FAIL'} {case.name:<46} -> {case.audit_event}")
```

*Verified output (executed at build, 0.19s):*

```text
30/30 cases behave as specified | ledger entries 30
  F01 PASS Duplicate property records                     -> data.duplicate_rejected
  F02 PASS Missing parcel boundaries                      -> data.boundary_missing
  F03 PASS Inconsistent floor areas                       -> data.area_inconsistent
  F04 PASS Incorrect currency                             -> finance.currency_error
  F05 PASS Stale transactions                             -> valuation.stale_evidence
  F06 PASS Unverified comparable data                     -> valuation.unverified_excluded
  F07 PASS Missing rental evidence                        -> valuation.no_rent_evidence
  F08 PASS Inconsistent lease terms                       -> lease.inconsistent
  F09 PASS AVM out-of-distribution property               -> avm.ood
  F10 PASS Valuation model drift                          -> avm.drift
  F11 PASS Unrepresentative training data                 -> avm.fairness_flag
  F12 PASS Infeasible portfolio allocation                -> portfolio.infeasible
  F13 PASS Incorrect discount rate                        -> valuation.rate_invalid
  F14 PASS Missing energy meters                          -> energy.meter_gaps
  F15 PASS Incorrect energy units                         -> energy.unit_error
  F16 PASS Building model geometry errors                 -> energy.geometry_invalid
  F17 PASS Missing HVAC information                       -> energy.hvac_missing
  F18 PASS Energy simulation failure                      -> energy.sim_unavailable
  F19 PASS Unsafe optimisation recommendation             -> safety.refused
  F20 PASS Incomplete maintenance records                 -> facilities.insufficient_history
  F21 PASS Unavailable technicians                        -> facilities.unassigned
  F22 PASS Conflicting maintenance schedules              -> facilities.conflict
  F23 PASS Invalid zoning data                            -> urban.zoning_invalid
  F24 PASS Parcel overlap                                 -> urban.overlap
  F25 PASS Incorrect coordinate system                    -> urban.crs_invalid
  F26 PASS Missing infrastructure capacity                -> urban.capacity_unknown
  F27 PASS Infeasible urban scenario                      -> urban.infeasible
  F28 PASS Solver timeout                                 -> job.timed_out
  F29 PASS Permission violation                           -> auth.denied
  F30 PASS Integration failure                            -> integration.failed
```

**Labs:** use case 19 (labs 901–950) builds the four-check read path, lawful-basis rules, retention, valuation,
building and planning checks, handovers and failure cases.

---

## Chapter 20 — The platform and the reference projects

### 20.1 The REST API

`/api/v1/property` exposes 29 collections with the platform behaviours:
- bearer keys and tenant isolation (another tenant's record is a **404**, not a 403, so its existence does not leak);
- role permissions and API versioning;
- idempotency keys and rate limits;
- asynchronous runs (202, then results);
- approvals with MFA and separation of duties;
- **locked** approved records (409);
- an OpenAPI document and an audit chain.

Property-specific guards:
- an asking price posted as a transaction gets a **422**;
- certifying a valuation returns **501**, because the software does not certify.

```python
from quflow_property.platform.api import BASE, PropertyAPI
from quflow_property.platform.security import User, totp
api = PropertyAPI(rate_capacity=1000, rate_per_s=100)
k = {"admin": api.add_user(User("admin", "t1", {"admin"}, clearance="restricted", totp_secret=b"A" * 20)),
     "eng": api.add_user(User("eng", "t1", {"engineer"}, totp_secret=b"E" * 20)),
     "viewer": api.add_user(User("viewer", "t1", {"viewer"})), "other": api.add_user(User("other", "t2", {"admin"}))}
H = lambda key, **x: {"Authorization": f"Bearer {key}", **x}
print("no key:", api.handle("GET", BASE + "/portfolios")[0])
s1, p, _ = api.handle("POST", BASE + "/portfolios", {"name": "Core", "currency": "KES"}, H(k["admin"], **{"Idempotency-Key": "i1"}))
s2, p2, _ = api.handle("POST", BASE + "/portfolios", {"name": "Core", "currency": "KES"}, H(k["admin"], **{"Idempotency-Key": "i1"}))
print("idempotent create:", s1, s2, p["id"] == p2["id"], "| other tenant reads it:", api.handle("GET", BASE + f"/portfolios/{p['id']}", headers=H(k["other"]))[0],
      "| viewer writes:", api.handle("POST", BASE + "/portfolios", {"name": "x", "currency": "KES"}, H(k["viewer"]))[0])
st, body, _ = api.handle("POST", BASE + "/transactions", {"property_id": "x", "observation_type": "asking_price", "price": 1, "currency": "KES"}, H(k["admin"]))
print("listing as transaction:", st, body["error"]["message"][:80])
_, v, _ = api.handle("POST", BASE + "/valuations", {"name": "val-1"}, H(k["admin"]))
_, ap, _ = api.handle("POST", BASE + "/approvals", {"subject_kind": "valuations", "subject_id": v["id"], "summary": "sign-off"}, H(k["eng"]))
url = BASE + f"/approvals/{ap['id']}/decide"
print("approve without MFA / by requester / properly:", api.handle("POST", url, {"decision": "approved"}, H(k["admin"]))[0],
      api.handle("POST", url, {"decision": "approved"}, H(k["eng"], **{"X-MFA-Code": totp(b"E" * 20)}))[0],
      api.handle("POST", url, {"decision": "approved"}, H(k["admin"], **{"X-MFA-Code": totp(b"A" * 20)}))[0])
print("edit approved valuation:", api.handle("PATCH", BASE + f"/valuations/{v['id']}", {"name": "edited"}, H(k["admin"]))[0],
      "| certify:", api.handle("POST", BASE + "/valuations/x/certify", {}, H(k["admin"]))[0])
st, run, _ = api.handle("POST", BASE + "/runs", {"kind": "optimise.asset_value", "params": {"budget": 150000}}, H(k["admin"]))
api.jobs.drain()
res = api.handle("GET", BASE + f"/runs/{run['id']}/results", headers=H(k["admin"]))[1]
print("run:", st, res["result"]["status"], "|", res["result"]["proof"][:60], "| audit chain valid:",
      api.handle("GET", BASE + "/audit-events", headers=H(k["admin"]))[1]["chain_valid"]["valid"])
```

*Verified output (executed at build, 7.59s):*

```text
no key: 401
idempotent create: 201 201 True | other tenant reads it: 404 | viewer writes: 403
listing as transaction: 422 listings are market observations, not transactions: POST them to /market-data
approve without MFA / by requester / properly: 403 409 200
edit approved valuation: 409 | certify: 501
run: 202 OPTIMAL | exhaustive enumeration of 19 packages within budget (optimal | audit chain valid: True
```

### 20.2 The Python client: the §15.2 workflow

```python
from quflow_property import Client
client = Client.local()
portfolio = client.portfolios.create(name="Commercial Property Portfolio", currency="KES")
asset = client.properties.create(portfolio_id=portfolio.id, property_type="commercial", country="Kenya")
valuation = client.valuation.analyse(property_id=asset.id, methods=["income_approach", "sales_comparison"])
print(valuation.status, {k: round(v) for k, v in valuation.data["estimates"].items()}, "| spread", round(valuation.data["spread"], 3), "|", valuation.data["note"])
scenario = client.scenarios.create(name="Energy Retrofit Investment")
energy = client.energy.evaluate_retrofit(property_id=asset.id, scenario_id=scenario.id)
print(energy.status, "| interaction overstatement", round(energy.data["interaction"]["additive_overstatement"], 3))
result = client.optimisation.run(scenario_id=scenario.id, objective="maximise_risk_adjusted_asset_value")
print(result.status, "| best:", {k: (round(v, 3) if isinstance(v, float) else v) for k, v in result.data["best"].items()})
try:
    client.optimisation.run(scenario_id=scenario.id, objective="maximise_luck")
except Exception as e:
    print("refused:", e)
```

*Verified output (executed at build, 8.72s):*

```text
COMPUTED {'income_dcf': 8934768, 'direct_capitalisation': 10322581, 'sales_comparison': 10570962} | spread 0.165 | research estimates for review by a qualified valuer — not a professional valuation
OPTIMAL | interaction overstatement 0.349
OPTIMAL | best: {'measures': ['led', 'airtightness'], 'capex': 40000, 'value_uplift_mean': 13013.116, 'value_uplift_sd': 10411.457, 'p_value_loss': 0.095, 'score': 2601.659}
refused: unknown objective 'maximise_luck'
```

### 20.3 Connectors, the CLI and Studio

**Connectors** check what arrives:
- rent rolls give occupancy by area and the WAULT (Σ rent × remaining term / Σ rent), with errors listed;
- transaction files separate completed deals from listings;
- COBie components report missing fields;
- meter CSVs report duplicates, gaps and the peak;
- GeoJSON must declare a projected CRS.

**The CLI** has 20 commands, each checked against the caller's role. Exit codes are 0 (ok), 2 (validation), 3, 4 (not
found) and 5 (governance).

**Studio** renders nine sections as escaped HTML.

```python
from quflow_property.platform import connectors as cx
rr = cx.read_rent_roll("unit,tenant,area_m2,rent_pa,lease_start,lease_end\nA,Bank,500,6000000,2024,2030.5\nB,Cafe,100,1500000,2025,2027.5\nC,vacant,200,0,2024,2025\n", 2026.5)
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in rr.items() if k in ("occupancy_by_area", "wault_years", "errors")},
      "| hand WAULT:", round((4 * 6e6 + 1 * 1.5e6) / 7.5e6, 4))
m = cx.read_meter_csv("timestamp,value\nt0,10\nt1,12\nt1,12\nt2,\nt3,8\n", "kWh", 30)
print({k: m[k] for k in ("duplicates", "gaps", "peak_kw", "total_kwh")})
import io, tempfile, os, json
from quflow_property.cli import COMMANDS, main
ws = tempfile.mkdtemp()
o, e = io.StringIO(), io.StringIO()
print(len(COMMANDS), "CLI commands | analyst creating a portfolio -> exit", main(["--workspace", ws, "--role", "analyst", "portfolio", "create", "--name", "x", "--currency", "KES"], o, e), "|", e.getvalue().strip()[:70])
from quflow_property.studio import SECTIONS
print("Studio:", [t for _, t in SECTIONS])
```

*Verified output (executed at build, 0.02s):*

```text
{'errors': [], 'occupancy_by_area': 0.75, 'wault_years': 3.4} | hand WAULT: 3.4
{'duplicates': ['t1'], 'gaps': 1, 'peak_kw': 24.0, 'total_kwh': 30.0}
20 CLI commands | analyst creating a portfolio -> exit 5 | {"error": {"code": "QFP_FORBIDDEN", "message": "role 'analyst' may not
Studio: ['Executive Overview', 'Portfolio Intelligence', 'Property Valuation Lab', 'Building Energy Studio', 'Facilities Operations Centre', 'Urban Development Studio', 'Optimisation & Simulation Lab', 'Developer Console', 'Governance & Administration']
```

### 20.4 The eight reference projects (§29)

Each reference project runs end to end on **synthetic** data and exercises several modules together.

```python
from quflow_property.reference_projects import ALL
R = {k: f() for k, f in ALL.items()}
r1 = R["1 portfolio allocation"]["risk_adjusted_allocation"]
print("1 portfolio: weights", [round(x, 3) for x in r1["weights"]], "expected return", round(r1["expected_return"], 4))
v2 = R["2 residential valuation"]["valuation_estimates"]
print("2 residential:", {k: round(v) for k, v in v2.items()}, "| interval", [round(x) for x in R["2 residential valuation"]["model_uncertainty"]["interval"]])
r3 = R["3 commercial income valuation"]
print("3 commercial: occupancy", round(r3["rent_roll"]["occupancy_by_area"], 3), "| value range over discount × exit-cap grid",
      f"{min(r3['sensitivity'].values()) / 1e6:,.0f}M–{max(r3['sensitivity'].values()) / 1e6:,.0f}M", "| downside cash flows change value by",
      f"{r3['alternative_cash_flows']['change']:+.1%}")
r4 = R["4 building energy"]
print("4 energy: G14 ok", r4["energy_baseline"]["ashrae_g14_ok"], "| battery", round(r4["optimisation"]["battery"]["cost"], 1), "vs", round(r4["optimisation"]["battery"]["no_battery"], 1),
      "| comfort trade-off", [round(t["cost"], 1) for t in r4["cost_comfort_tradeoff"]])
r5 = R["5 retrofit investment"]
print("5 retrofit: overstatement", round(r5["interaction"]["additive_overstatement"], 3), "| NPV P10/P90", round(r5["uncertainty"]["P10"]), round(r5["uncertainty"]["P90"]))
r6 = R["6 maintenance scheduling"]
print("6 maintenance:", [(p["work_order"], p["technician"], p["start"], p["end"]) for p in r6["schedule"]])
r7 = R["7 urban residential development"]
print("7 urban: housing capacity", r7["housing_capacity"], "| infrastructure constraints", {k: round(v, 1) for k, v in r7["infrastructure_constraints"].items()})
r8 = R["8 integrated investment"]
print("8 integrated: discount to value", round(r8["acquisition"]["discount_to_value"], 4), "|", r8["decision_note"])
```

*Verified output (executed at build, 7.86s):*

```text
1 portfolio: weights [0.149, 0.45, 0.241, 0.16] expected return 0.1
2 residential: {'sales_comparison': 9951084, 'avm_gwr': 9732508} | interval [8025431, 11802694]
3 commercial: occupancy 0.647 | value range over discount × exit-cap grid 347M–415M | downside cash flows change value by -13.5%
4 energy: G14 ok True | battery 1226.5 vs 1751.6 | comfort trade-off [166.7, 163.1, 159.5]
5 retrofit: overstatement 0.401 | NPV P10/P90 16395 43862
6 maintenance: [('WO-LIFT', 'T2', 0, 3), ('WO-CH1', 'T1', 24, 28), ('WO-PUMP', 'T1', 28, 30), ('WO-GEN', 'C1', 31, 35)]
7 urban: housing capacity 283 | infrastructure constraints {'water_lpd': 28672.0, 'wastewater_lpd': 22937.6, 'electricity_kva': 399.0, 'road_trips_peak': 29.8, 'school_places': 51.5}
8 integrated: discount to value 0.05 | recommendation for an investment committee; valuation needs a registered valuer's report
```

What the projects show:
1. **Portfolio.** The allocation hits the 10% return floor with no weight above the 45% cap.
2. **Residential.** Sales comparison and the GWR AVM agree within about 2%, and both sit inside the AVM's interval.
3. **Commercial.** Value moves by about 20% across plausible discount-rate and exit-cap combinations. The downside
   cash-flow case removes a further 13%.
4. **Energy.** The baseline passes Guideline 14. The battery cuts cost by about 30%. Each degree of comfort-band
   tightening has a visible price.
5. **Retrofit.** Summing single measures would have overstated savings by 40%.
6. **Maintenance.** The statutory lift job finishes by its deadline. The pump waits for the chiller job. A contractor
   takes the generator.
7. **Urban.** The parcels' zoning capacity (283 homes) exceeds what the utilities can serve. The shortfalls are listed
   per service.
8. **Integrated.** The deal is priced at a 5% discount to the research value, and the decision note sends it to a
   registered valuer.

### 20.5 What the module adds up to

| Question | Where it is answered |
|---|---|
| What is this building worth, and how sure are we? | Chapters 6–8: three approaches, reconciliation, an AVM with an honest interval, a valuer's signature |
| Should we buy, hold, refurbish or sell? | Chapters 3–5: pro forma, strategies, mandates, capital programmes |
| Which retrofit, and when? | Chapters 9–12: physics, interactions, packages, uncertainty, read-only control |
| Which job first, and who does it? | Chapters 13–15: obligations, risk, admissible scheduling, lifecycle |
| What can this land carry? | Chapters 16–17: envelope, infrastructure, accessibility, prioritisation |
| Can we trust the answer? | Chapters 1–2 and 18–20: provenance, snapshots, proofs, IIS explanations, governance, the audit chain |

**Labs:** use case 20 (labs 951–1000) builds API behaviours, the client workflow, connectors, CLI exit codes, Studio
and the reference projects.
