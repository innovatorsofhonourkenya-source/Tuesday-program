# ZQL-38 — Insurance & Actuarial Services
# Insurance Risk & Portfolio Intelligence, Actuarial Simulation, Claims Optimization and Fraud Analytics on QUFlow
## Master Curriculum & Engineering Treatise

> **Course ID**: ZQL-38 | **Market**: K — Insurance and Actuarial Services | **Track**: ZQL-08 (QUBO) → ZQL-29 (Financial Optimization) → ZQL-38
> **Version**: 1.0.0 | **Built**: 2026-11-19 | **Executed examples in this document**: 42
> **SDKs**: `quflow-insurance` v0.1.0 — `quflow_insurance` (K.1 Insurance Risk & Portfolio, plus the shared `core`), `quflow_actuarial` (K.2 Actuarial Simulation), `quflow_claims` (K.3 Claims Optimization), `quflow_fraud` (K.4 Fraud Analytics foundation)
> **Prerequisites**: probability and statistics (ZQL-01 level), linear algebra, Python/NumPy; ZQL-29 helps for optimisation and risk measures
> **Companion workbook**: [`Docs/labs/ZQL-38.md`](../labs/ZQL-38.md) — 1,000 end-to-end labs; every lab was executed and its output embedded
> **Source of truth for numbers**: every code block followed by *Verified output* was executed against the SDKs when this document was built. If a formula, model or SDK changes, rebuilding updates the numbers or fails the build (`python3 scripts/zql38_labs/course.py`).

---

## 0. Course Overview

### 0.1 Why this course exists

Insurance is the business of pricing, holding and paying for uncertain losses. Four kinds of computation sit behind it, and they are
routinely confused:

1. **Portfolio risk intelligence** — *what risks do we carry, where are they concentrated, how do they combine, how much capital do they
   consume, how does reinsurance change them, and which portfolio changes improve risk-adjusted performance?* (K.1)
2. **Actuarial modelling** — *what will claims cost, how much must be reserved, how long will annuitants live, how will policyholders behave,
   and what are the cash flows and their present values?* (K.2)
3. **Claims operations** — *which claim needs attention first, who should handle it, when should the assessor visit, where are the delays,
   and what capacity do we need?* (K.3)
4. **Fraud analytics** — *which claims or networks look unusual enough that a human investigator should look?* (K.4)

Mixing them produces the classic failures: an exposure total presented as "risk", a priority score that quietly denies claims, a Monte
Carlo estimate reported as exact, a fraud score treated as a verdict, a Solvency II formula applied in a jurisdiction where it does not apply,
a "quantum advantage" slide built on a 6-variable toy. This course teaches each computation **correctly, from first principles**, shows where
it lives in the product family, and builds the software discipline — validation, evidence classes, reproducibility, governance — that makes
the numbers usable in a regulated business.

You will build and use four real packages (pure Python + NumPy, Python ≥ 3.9):

| Package | Product | What it owns |
|---|---|---|
| `quflow_insurance` | **K.1 Insurance Risk & Portfolio SDK** | exposure data, accumulation, concentration, VaR/TVaR, copulas, cat ELT/YLT/EP curves, reinsurance gross→net, capital & allocation, portfolio optimisation, stress & reverse stress, risk appetite, ALM integration, model governance, events, client, CLI, REST |
| `quflow_actuarial` | **K.2 Actuarial Simulation SDK** | distributions & MLE, financial maths & yield curves, numerics, experience studies, GLMs, credibility, reserving, life contingencies, mortality projection, multi-state models, survival/lapse, aggregate loss, Monte Carlo & variance reduction, ESG, cash-flow projection, IFRS 17 calculation support |
| `quflow_claims` | **K.3 Claims Optimization SDK** | prioritisation, eligibility-constrained assignment, workload balancing, inspection routing, workflow CPM & simulation, process mining, SLA clocks, providers, staffing, surge planning, settlement readiness, decision governance |
| `quflow_fraud` | **K.4 Fraud Analytics (foundation)** | robust anomaly signals, Benford, isolation forest, shared-attribute networks, entity resolution, alert evaluation at capacity, referral selection |
| `quflow_insurance.core` | shared services | evidence classes, hash-chained audit ledger, run records, model registry, LP solver, Hungarian assignment, signed idempotent events, special functions |

### 0.2 Target audience

- **Actuaries** (pricing, reserving, life, capital) who want transparent, reproducible, programmable versions of their methods.
- **Chief Risk Officers, ERM and capital teams** who need portfolio risk, capital allocation and appetite monitoring they can defend.
- **Reinsurance and catastrophe-risk analysts** who integrate vendor models and need correct gross→net mechanics.
- **Claims operations leaders and operations researchers** who want optimisation with hard constraints and human governance.
- **Fraud/SIU analysts and data scientists** who need explainable, capacity-aware referral systems.
- **Insurance software engineers** building APIs, data pipelines, model registries and audit trails.
- **Quantum software engineers** who want to know where QUBO formulations can be tested credibly in insurance — and where they cannot.

### 0.3 The product boundary (memorise this table)

| Question | Owner | Consumes from | Never does |
|---|---|---|---|
| Exposure, accumulation, concentration, portfolio VaR/TVaR, cat EP curves, gross→net, capital allocation, portfolio optimisation, appetite | **K.1** | K.2 severities/reserves/projections; vendor cat models | rebuild proprietary hazard/vulnerability science; replace policy admin |
| Distributions, pricing GLMs, credibility, reserves, life/health/behaviour models, aggregate loss, ESG, cash flows, IFRS 17 inputs | **K.2** | experience data | portfolio capital allocation; reinsurance portfolio decisions |
| Triage, assignment, workload, routing, SLA clocks, process mining, capacity, settlement readiness | **K.3** | K.2 volume/severity estimates; K.4 referrals; K.1 cat event volumes | deny claims; label fraud; reserve |
| Anomaly signals, networks, entity resolution, referral selection | **K.4** | claims/policy data | determine fraud; deny claims |

Shared services (identity, tenancy, audit, registry, events, compute) are implemented **once** in `quflow_insurance.core`.

### 0.4 Twelve product principles (applied in every chapter)

1. **Mathematical correctness first** — every method has a definition, assumptions and a reference check.
2. **Classical first** — established actuarial, statistical and OR methods are the default; quantum is optional research.
3. **Evidence classes** — exact, analytical approximation, numerical approximation, simulation estimate, external model output, user-supplied, illustrative. Never blur them.
4. **Missing is not zero** — unknown values stay unknown and are counted.
5. **Conventions stated** — quantile convention, exceedance basis (OEP/AEP), gross/net, time unit, currency.
6. **Dependence is a modelling choice** — never assume independence because data are stored separately; test alternatives.
7. **Reproducibility** — seeds, fingerprints, model and data versions on every run.
8. **Governance by design** — independent validation, approval for a named use, no silent production replacement.
9. **Human accountability** — optimisation recommends; people approve, override with reasons, and remain responsible.
10. **Jurisdiction as configuration** — regulatory rules are configurable, validated by qualified professionals, never hard-coded globally.
11. **Integration over replacement** — sit beside policy, claims, actuarial and finance systems.
12. **No unearned claims** — no "regulator-approved", "actuarially validated", "compliant", "guaranteed savings" or "quantum advantage" without evidence.

### 0.5 Evidence classes in code

Every engine returns or labels its outputs with `quflow_insurance.core.ResultKind`:

```python
from quflow_insurance.core import ResultKind, Result, DataOrigin
print([k.value for k in ResultKind])
print([o.value for o in DataOrigin])
r = Result(value=123.4, kind=ResultKind.SIMULATION_ESTIMATE, metadata={"seed": 42, "n": 100_000})
print(r.to_dict(), "| estimate?", r.is_estimate())
```

*Verified output (executed when this document was built):*

```text
['exact', 'analytical_approximation', 'numerical_approximation', 'simulation_estimate', 'external_model_output', 'user_supplied', 'illustrative']
['observed', 'external_reference', 'expert_assumption', 'estimated', 'synthetic']
{'value': 123.4, 'kind': 'simulation_estimate', 'metadata': {'seed': 42, 'n': 100000}, 'warnings': []} | estimate? True
```

`DataOrigin` keeps observed data, external reference data, expert assumptions, estimated parameters and synthetic data apart — essential in
emerging markets where thin data is supplemented by expert judgement (K.2 §17.2).

### 0.6 Architecture

```
                         ┌──────────────────────── Enterprise systems ─────────────────────────┐
                         │ policy admin · claims core · finance/IFRS 17 · vendor cat models     │
                         └───────────────┬───────────────────────────────┬─────────────────────┘
                              exposures, claims, triangles        event logs, claims refs
                                         │                               │
  ┌──────────── quflow_actuarial (K.2) ──┴────────┐   ┌────── quflow_claims (K.3) ─┴───────┐   ┌─ quflow_fraud (K.4) ─┐
  │ distributions · GLM · credibility · reserving │   │ triage · assignment · routing ·     │   │ signals · iForest ·   │
  │ life · multistate · survival · aggregate ·    │──▶│ SLA · process mining · capacity ·   │◀──│ networks · referrals  │
  │ Monte Carlo · ESG · projection · IFRS 17      │   │ settlement · decisions              │   └──────────────────────┘
  └──────────────────────┬────────────────────────┘   └─────────────────────────────────────┘
          severities, reserves, cash flows                     ▲ cat event volumes
                         ▼                                     │
  ┌────────────────────────── quflow_insurance (K.1) ─────────┴──────────────────────────────────┐
  │ exposures · accumulation · concentration · risk · dependency · catastrophe · reinsurance ·   │
  │ capital · optimisation · scenarios · appetite · ALM · client · CLI · REST                     │
  └──────────────────────────────────────────┬───────────────────────────────────────────────────┘
                                             ▼
  ┌──────────────── quflow_insurance.core (shared once for K.1–K.4) ─────────────────────────────┐
  │ ResultKind · AuditLedger · RunRecord · ModelRegistry · linprog · linear_sum_assignment ·      │
  │ EventBus / HMAC webhooks · special functions (Φ, Φ⁻¹, Γ-inc, B-inc, t, χ², haversine)        │
  └──────────────────────────────────────────────────────────────────────────────────────────────┘
```

Design decisions worth noticing:

- **One LP solver, one assignment solver.** Portfolio optimisation (K.1), investment allocation (K.1), surge deployment (K.3) all call
  `core.linprog`; claims, underwriting-referral and investigation routing all call `core.linear_sum_assignment`. A production deployment can
  swap in HiGHS or OR-Tools behind the same result contract.
- **No microservices for their own sake.** The packages are libraries; the optional FastAPI app (`quflow_insurance.api.create_app`) exposes
  them. Services are extracted only for real scaling, reliability or ownership reasons (K.1 §19).
- **NumPy only.** Everything runs where Python runs — including low-bandwidth, cost-conscious deployments common for smaller African insurers.

### 0.7 Installing and verifying

```python
import quflow_insurance, quflow_actuarial, quflow_claims, quflow_fraud, numpy
print("quflow_insurance", quflow_insurance.__version__, "| quflow_actuarial", quflow_actuarial.__version__,
      "| quflow_claims", quflow_claims.__version__, "| quflow_fraud", quflow_fraud.__version__, "| numpy", numpy.__version__)
```

*Verified output (executed when this document was built):*

```text
quflow_insurance 0.1.0 | quflow_actuarial 0.1.0 | quflow_claims 0.1.0 | quflow_fraud 0.1.0 | numpy 2.0.2
```

```bash
pip install -e quflow-insurance             # numpy is the only runtime dependency
pip install -e "quflow-insurance[api,dev]"  # optional: FastAPI service and pytest
python -m pytest -q quflow-insurance/tests  # 53 tests incl. published reference values (RAA chain ladder 52,135; Mack S.E. 26,909)
```

### 0.8 The fifteen use cases and where they are taught

| Use case | Product | Chapters | Lab domains |
|---|---|---|---|
| Insurance portfolio optimisation | K.1 | 10 | 8 |
| Claims triage and prioritisation | K.3 | 31 | 16 |
| Fraud detection (referrals) | K.4 | 41–43 | 20 |
| Catastrophe-risk scenario analysis | K.1 | 3, 7, 11 | 2, 5, 8 |
| Actuarial modelling research | K.2 | 15–30 | 10–15 |
| Reinsurance optimisation | K.1 | 8 | 6 |
| Premium and risk segmentation | K.2 | 19 | 11 |
| Capital allocation | K.1 | 9 | 7 |
| Claims resource scheduling | K.3 | 32–34, 38 | 17, 18 |
| Underwriting workflow support | K.3 | 32 | 17 |
| Customer retention analysis | K.2 | 25 | 14 |
| Insurance investment optimisation | K.1 | 13 | 9 |
| Exposure aggregation | K.1 | 2 | 1 |
| Scenario generation | K.1/K.2 | 11, 28 | 8, 15 |
| Risk concentration analysis | K.1 | 4 | 3 |

### 0.9 How to study

Each chapter follows the same rhythm: **problem → definitions and formulas → derivation or intuition → executed worked example →
validation → pitfalls and guardrails → lab mapping**. Read the chapter, run its example, then complete the mapped labs: variant 1 of each lab
template teaches the concept; variants 2–10 change the regime so you see how results move. Keep the audit ledger from the labs — by the end you
will have 1,000 reproducible, fingerprinted results.

---

# Part I — K.1 Insurance Risk & Portfolio SDK

## 1. The Insurance Domain and Its Data Model

### 1.1 Business lines are not interchangeable

| Domain | Typical risk drivers | Time horizon | Key models | Where in QUFlow |
|---|---|---|---|---|
| Property & casualty (property, motor, liability, marine, engineering, cyber, agriculture) | frequency, severity, catastrophes, inflation, litigation | short (1 year) with long tails for liability | frequency–severity, cat models, reserving triangles | K.1 + K.2 |
| Life (term, whole life, endowment, annuities, group, credit life) | mortality, longevity, lapse, interest rates | decades | life tables, Lee–Carter, cash-flow projection | K.2 → K.1 |
| Health (medical, critical illness, disability, LTC) | morbidity, utilisation, medical inflation, recovery | 1 year to decades | multi-state models, GLMs | K.2 → K.1 |
| Microinsurance & emerging-market (index, mobile, funeral, credit-linked) | thin data, basis risk, mobile distribution, FX | short | credibility, Bayesian priors, scenario analysis | K.2 + K.1 |

*Never apply property-catastrophe methods directly to life or health portfolios* — their risk drivers, data and dependence structures differ.

### 1.2 Core entities and relationships

`Organisation → Legal entity → Portfolio (versions) → Business line → Product → Policy (versions) → Coverage (limit, deductible) →
Risk object / Location → Exposure (TIV, currency, attributes, data quality)`; `Treaty/Programme → Layers → Reinsurers`; `Scenario`, `Model →
Model version`, `Simulation run`, `Optimisation run`, `Approval`, `Audit event`. In code an exposure is:

```python
from datetime import date
from quflow_insurance import exposures as ex
e = ex.Exposure(policy_id="P001", location_id="L001", tiv=25_000_000.0, currency="KES", inception=date(2026, 1, 1),
                expiry=date(2026, 12, 31), lat=-1.2864, lon=36.8172, attrs={"region": "Nairobi", "line": "property", "peril": "flood"},
                limit=25_000_000.0, deductible=250_000.0, quality=ex.DataQuality(source="core-system-A", geocode_confidence=0.95))
print(e.dim("region"), e.dim("peril"), e.dim("currency"), "| completeness", round(e.quality.completeness, 3))
```

*Verified output (executed when this document was built):*

```text
Nairobi flood KES | completeness 1.0
```

Dimensions (`region`, `county`, `peril`, `broker`, `industry`…) live in a configurable `attrs` map — never hard-code one country's
administrative hierarchy.

## 2. Exposure Management: Ingestion, Validation, Normalisation, Aggregation

### 2.1 Validation rules

| Code | Rule | Severity |
|---|---|---|
| `MISSING_POLICY_ID`, `MISSING_TIV`, `MISSING_CURRENCY`, `MISSING_DATES` | required field absent | error |
| `NEGATIVE_TIV`, `INVALID_PERIOD` (expiry ≤ inception), `INVALID_COORDINATES`, `INVALID_DEDUCTIBLE`, `DUPLICATE`, `UNKNOWN_CURRENCY` | invalid value | error |
| `ZERO_TIV`, `MISSING_COORDINATES`, `NULL_ISLAND` (0,0), `LOW_GEOCODE_CONFIDENCE`, `LIMIT_EXCEEDS_TIV`, `DEDUCTIBLE_GE_LIMIT` | suspicious / reduced quality | warning |

The single most important rule: **a missing TIV is not zero**. Zero-filling biases every total, accumulation and PML downwards by an unknown
amount. The aggregation engine keeps unknowns in a separate counter so reports can say exactly how much of the book is unquantified.

```python
from quflow_insurance import exposures as ex
csv_text = """policy_id,location_id,tiv,currency,inception,expiry,lat,lon,region,peril
P1,L1,12000000,KES,2026-01-01,2026-12-31,-1.29,36.82,Nairobi,flood
P2,L2,,KES,2026-01-01,2026-12-31,-4.04,39.67,Mombasa,wind
P3,L3,90000,USD,2026-01-01,2026-12-31,-0.09,34.77,Kisumu,flood
P4,L4,5000000,KES,2026-03-01,2026-02-01,0,0,Nairobi,fire
P1,L1,12000000,KES,2026-01-01,2026-12-31,-1.29,36.82,Nairobi,flood"""
recs = ex.read_csv(csv_text)
rep = ex.validate(recs)
print("issues:", rep.summary())
print("usable records:", rep.valid_records)
ex.normalise(recs, {"USD": 129.0}, "KES")
agg = ex.aggregate(recs, ["region"])
print({k[0]: f"{v:,.0f}" for k, v in agg.totals.items()}, "| unknown-TIV records:", agg.missing_value_counts)
```

*Verified output (executed when this document was built):*

```text
issues: {'MISSING_TIV': 1, 'INVALID_PERIOD': 1, 'NULL_ISLAND': 1, 'DUPLICATE': 1}
usable records: [0, 2]
{'Nairobi': '29,000,000', 'Kisumu': '11,610,000'} | unknown-TIV records: {('Mombasa',): 1}
```

### 2.2 Normalisation and FX provenance

$TIV^{base}_i = TIV_i\cdot r_{c_i}$ with $r$ = units of base per unit of currency at the valuation date. Missing rates leave the converted
value **undefined** (`None`), and direction errors (KES/USD vs USD/KES) are the most frequent 100× bug — test with round trips.

### 2.3 Aggregation identities

For dimensions $\mathbf d$: $A(\mathbf v) = \sum_{i:\mathbf d(e_i)=\mathbf v}TIV_i$. Two identities test any implementation:
(i) $\sum_{\mathbf v}A(\mathbf v) = \sum_iTIV_i$ (known values); (ii) marginalising a fine roll-up reproduces the coarse roll-up.

### 2.4 Versioning, lineage and tenancy

A portfolio version change set $(A, R, C)$ — added, removed, changed — satisfies the bridge
$\sum TIV_{v+1} = \sum TIV_v - \sum_RTIV_v + \sum_ATIV_{v+1} + \sum_C\Delta TIV$. Every calculation stores a SHA-256 fingerprint of its inputs
(`core.fingerprint`); `InsuranceClient` binds data to a tenant, so another tenant cannot read it. Labs 1–50 (Domain 1).

## 3. Accumulation and Geospatial Analysis

### 3.1 Distance

Haversine: $d = 2R\arcsin\sqrt{\sin^2\frac{\Delta\phi}2 + \cos\phi_1\cos\phi_2\sin^2\frac{\Delta\lambda}2}$, $R = 6371.0088$ km.
Great-circle distance is right for accumulation radii; **it is not road distance** (K.3 routing must use a routing engine or label estimates).

### 3.2 Grid, zone and circle accumulation

- **Grid**: cell $(\lfloor\phi/h\rfloor,\lfloor\lambda/h\rfloor)$; totals are conserved for any $h$; results depend on resolution and origin (MAUP).
- **Zones**: sum TIV by hazard zone and compare with underwriting limits; utilisation bands warning/elevated/breach.
- **Worst circle**: $\max_x\sum_iTIV_i\mathbf 1\{d(x,x_i)\le r\}$; scanning centres at exposure locations gives a lower bound on the true maximum.

```python
from quflow_insurance import exposures as ex
E = ex.synthetic_portfolio(600, seed=7)
ex.normalise(E, {}, "KES")
for r in (1, 5, 20):
    best, centre = ex.max_circle_accumulation(E, r)
    print(f"worst {r:>2} km circle: {best:,.0f} KES ({best / sum(e.tiv_base for e in E):.1%} of book) at {tuple(round(c, 3) for c in centre)}")
print("largest 0.1° grid cell:", f"{max(ex.grid_accumulation(E, 0.1).values()):,.0f}")
```

*Verified output (executed when this document was built):*

```text
worst  1 km circle: 126,701,000 KES (2.5% of book) at (0.558, 35.237)
worst  5 km circle: 468,669,000 KES (9.3% of book) at (0.534, 35.244)
worst 20 km circle: 1,121,645,000 KES (22.4% of book) at (-0.292, 36.061)
largest 0.1° grid cell: 506,292,000
```

### 3.3 Deterministic event footprints (illustrative)

Gross event loss $= \sum_j\min\big((V_j\,DR(I_j) - D_j)^+,\ L_j\big)$ with a vulnerability curve $DR(I)$. The SDK's parametric curve
$DR = x^k/(1+x^k)$, $x = (I-I_t)^+/(I_h-I_t)$, is **illustrative** — monotone, bounded, zero below threshold — for teaching and testing.
Calibrated vulnerability comes from licensed or validated models. Labs 51–100 (Domain 2).

## 4. Concentration and Diversification

| Measure | Formula | Reads as |
|---|---|---|
| HHI | $H = \sum s_i^2$ | 1/n (even) … 1 (single segment) |
| Normalised HHI | $H^* = (H-1/n)/(1-1/n)$ | 0 … 1 |
| Effective number | $N_{eff}=1/H$ | "behaves like $N_{eff}$ equal segments" |
| Gini | $G = \frac{2\sum i\,a_{(i)}}{n\sum a} - \frac{n+1}{n}$ | inequality of the whole distribution |
| Normalised entropy | $-\sum s\ln s/\ln n$ | 1 = even |
| Top-N share | $\sum_{\text{top }N}s_i$ | headline exposure share |
| Tail (co-TVaR) share | $E[L_k\mid S\ge VaR_\alpha]/TVaR_\alpha(S)$ | contribution to tail risk |

**Exposure, expected-loss, tail-loss, capital and counterparty concentration are different measures** — a small cat segment can dominate the
tail. Alerts carry the measure type, value, threshold, change since last period and a suggested investigation.

```python
import numpy as np
from quflow_insurance import concentration as cn
amounts = {"Nairobi": 520, "Mombasa": 210, "Kisumu": 120, "Nakuru": 90, "Eldoret": 60}
print({k: round(v, 4) for k, v in cn.concentration_profile(list(amounts.values())).items()})
prev = {"Nairobi": 450, "Mombasa": 230, "Kisumu": 130, "Nakuru": 100, "Eldoret": 90}
for a in cn.share_alerts(amounts, "exposure", previous=prev):
    print(f"[{a.level}] {a.source} share {a.value:.1%} (Δ {a.change:+.1%})")
```

*Verified output (executed when this document was built):*

```text
{'hhi': 0.3406, 'normalised_hhi': 0.1757, 'effective_number': 2.936, 'gini': 0.416, 'entropy_normalised': 0.8125, 'top1': 0.52, 'top3': 0.85}
[critical] Nairobi share 52.0% (Δ +7.0%)
[warning] Mombasa share 21.0% (Δ -2.0%)
```

**Diversification benefit** $DB = \sum_k\rho(L_k) - \rho(\sum_kL_k)\ge0$ for subadditive $\rho$ (TVaR). It shrinks as dependence rises and is
zero for comonotonic risks; a Gaussian copula can overstate tail diversification versus a t-copula with the same correlation. Labs 101–150.

## 5. Portfolio Risk Measures

### 5.1 Definitions and conventions

$$VaR_\alpha(L) = \inf\{x : F_L(x)\ge\alpha\},\qquad
ES_\alpha(L) = \frac{1}{1-\alpha}\Big(E[L\mathbf 1\{L>VaR_\alpha\}] + VaR_\alpha\big(P(L\le VaR_\alpha)-\alpha\big)\Big).$$
On $n$ equally weighted scenarios VaR is the $\lceil\alpha n\rceil$-th order statistic. The Acerbi–Tasche form of ES is coherent for *any*
distribution; the conditional tail expectation $CTE_\alpha = E[L\mid L\ge VaR_\alpha]$ equals ES for continuous $F$ but is **≤ ES** when there is an
atom at VaR (capped losses, claim counts), and it is not coherent. VaR is not subadditive in general — never use VaR alone as a description of
tail risk.

```python
import numpy as np
from quflow_insurance import risk
g = np.random.default_rng(1)
L = np.minimum(g.lognormal(3, 1, 50_000), 150.0)         # losses capped at a 150 limit -> atom holding ~2.2% of mass
for a in (0.95, 0.98):
    print(f"α={a}: VaR {risk.var(L, a):.3f} | ES {risk.tvar(L, a):.3f} | CTE {risk.cte(L, a):.3f}")
rep = risk.risk_report(g.lognormal(0, 1, 100_000))
print(f"mean {rep.mean:.4f} ± {rep.standard_error_mean:.4f} | VaR99 {rep.var[0.99]:.3f} CI95 {tuple(round(x, 3) for x in rep.var_ci95[0.99])} | {rep.kind}")
```

*Verified output (executed when this document was built):*

```text
α=0.95: VaR 102.866 | ES 134.353 | CTE 134.340
α=0.98: VaR 150.000 | ES 150.000 | CTE 150.000
mean 1.6493 ± 0.0068 | VaR99 10.240 CI95 (10.018, 10.493) | simulation_estimate
```

### 5.2 Monte Carlo error

Mean: $\hat\sigma/\sqrt n$. Quantiles: order-statistic interval with ranks $n\alpha\pm z\sqrt{n\alpha(1-\alpha)}$. A large $n$ removes sampling
error only — not model, parameter or data error. `risk_report` always labels results `simulation_estimate`.

### 5.3 Return periods

$x_{RP}$ satisfies $P(Y>x_{RP}) = 1/RP$ for an **annual** variable $Y$ — the annual maximum event loss (OEP) or the annual aggregate (AEP).
`risk.return_period_loss(..., basis=...)` and `catastrophe.pml(..., basis=...)` refuse a call without a basis. Probability of ruin over a horizon
$P(\min_t(u + \sum_{s\le t}X_s)<0)$ is available as `risk.probability_of_ruin`. Labs 151–200 (Domain 4).

## 6. Dependency Modelling

### 6.1 Copulas

Sklar: $F(x_1,\dots,x_d) = C(F_1(x_1),\dots,F_d(x_d))$. Marginals (often from K.2) and dependence are modelled separately.

| Copula | Simulation | Tail dependence | Calibration from Kendall τ |
|---|---|---|---|
| Gaussian | $\Phi(LZ)$ | $\lambda_L=\lambda_U=0$ | $\rho=\sin(\pi\tau/2)$ |
| Student-t(ν) | $t_\nu(LZ/\sqrt{W/\nu})$ | $2t_{\nu+1}\big(-\sqrt{(\nu+1)(1-\rho)/(1+\rho)}\big)$ | $\rho=\sin(\pi\tau/2)$ |
| Clayton(θ) | gamma frailty | $\lambda_L = 2^{-1/\theta}$ | $\theta = 2\tau/(1-\tau)$ |
| Gumbel(θ) | positive-stable frailty | $\lambda_U = 2-2^{1/\theta}$ | $\theta = 1/(1-\tau)$ |

**Rank reordering (Iman–Conover)** imposes a copula's ranks on independently simulated marginals — marginals are preserved exactly, so a
dependence-sensitivity table isolates the effect of the dependence assumption:

```python
import numpy as np
from quflow_insurance import dependency as dep
g = np.random.default_rng(3)
X = np.column_stack([g.lognormal(3, 0.6, 100_000), g.lognormal(3.2, 0.9, 100_000), g.lognormal(3.4, 1.2, 100_000)])
tau = 0.3; rho = dep.gaussian_from_kendall(tau)
R = np.full((3, 3), rho); np.fill_diagonal(R, 1)
cops = {"gaussian": dep.gaussian_copula(R, 100_000, g), "t(3)": dep.t_copula(R, 3, 100_000, g),
        "gumbel": dep.gumbel_copula(dep.gumbel_theta_from_kendall(tau), 3, 100_000, g)}
for name, m in dep.sensitivity(X, cops, 0.99).items():
    print(f"{name:12s} mean {m['mean']:8.2f} | VaR99 {m['var']:8.2f} | TVaR99 {m['tvar']:8.2f}")
print("theoretical λ_U t(3), ρ=%.3f: %.3f | Gumbel: %.3f" % (rho, dep.theoretical_tail_dependence("t", rho=rho, df=3)["upper"],
      dep.theoretical_tail_dependence("gumbel", theta=dep.gumbel_theta_from_kendall(tau))["upper"]))
```

*Verified output (executed when this document was built):*

```text
gaussian     mean   122.61 | VaR99   647.63 | TVaR99   961.51
t(3)         mean   122.61 | VaR99   672.98 | TVaR99  1031.84
gumbel       mean   122.61 | VaR99   702.91 | TVaR99  1068.05
independence mean   122.61 | VaR99   571.92 | TVaR99   860.97
theoretical λ_U t(3), ρ=0.454: 0.288 | Gumbel: 0.375
```

Correlation is not a complete description of dependence; geographically separated exposures are not automatically independent (common
weather systems, economic shocks, legal environments). Indefinite "correlation" matrices are repaired with `nearest_correlation` and flagged.

## 7. Catastrophe-Risk Integration

### 7.1 Stages and ownership

Hazard → exposure → vulnerability → financial terms → event loss → portfolio aggregation → reinsurance. QUFlow owns exposure preparation,
financial terms, event-loss ingestion, YLT simulation, EP metrics, accumulation and gross→net; hazard and vulnerability come from licensed or
customer models via **adapters** that normalise units, attach metadata (source, version, coverage, horizon, assumptions, **limitations**,
licence, redistributability) and fingerprint the output.

### 7.2 ELT → YLT → EP curves

$AAL = \sum_e\lambda_e\mu_e$ (exact for the ELT). YLT: $N\sim\text{Poisson}(\Lambda)$, events ∝ $\lambda_e$, losses from Beta damage ratios
matched to $(\mu_e,\sigma_e)$ (secondary uncertainty). Without secondary uncertainty the OEP is exact:
$P(\max L > x) = 1-\exp(-\sum_{\mu_e>x}\lambda_e)$.

```python
import numpy as np
from quflow_insurance import catastrophe as cat
elt = cat.synthetic_elt(150, seed=7, total_rate=0.8)
ylt = cat.simulate_ylt(elt, 40_000, np.random.default_rng(7), secondary_uncertainty=False)
x = float(np.quantile(elt.mean_loss, 0.9))
print(f"AAL ELT {elt.aal:,.0f} | AAL YLT {cat.annual_aggregate(ylt).mean():,.0f}")
print(f"OEP at {x:,.0f}: exact {cat.exact_oep_from_elt(elt, x):.5f} | simulated {(cat.annual_maximum(ylt) > x).mean():.5f}")
for b in ("OEP", "AEP"):
    p = cat.pml(ylt, 200, b)
    print(f"1-in-200 {b}: {p['loss']:,.0f} ({p['convention']})")
print("event set limitations:", elt.metadata.limitations)
```

*Verified output (executed when this document was built):*

```text
AAL ELT 19,533,145 | AAL YLT 19,455,843
OEP at 60,107,638: exact 0.06316 | simulated 0.06185
1-in-200 OEP: 293,316,949 (OEP loss with annual exceedance probability 1/200)
1-in-200 AEP: 307,946,723 (AEP loss with annual exceedance probability 1/200)
event set limitations: ['synthetic; not a hazard model', "peril label 'flood' is nominal"]
```

Secondary uncertainty leaves AAL unchanged and always increases the variance of annual loss, $\operatorname{Var}(S)=\sum_e\lambda_e(\sigma_e^2+\mu_e^2)$,
but its effect on a *given* return-period quantile can go either way (skewed damage ratios) — measure it. Emerging-market cat analysis must
surface data limitations (informal construction, sparse hazard observations, uncertain insured values) rather than hide them. Labs 201–250.

## 8. Reinsurance and Net Portfolio Risk

### 8.1 Contract mathematics

| Contract | Ceded amount |
|---|---|
| Quota share $c$ | $cL$ |
| Surplus ($R$ line, $k$ lines) | $f_iL_i$, $f_i = \min((TIV_i-R)^+, kR)/TIV_i$ |
| Per-risk XoL $M$ xs $A$ | $\min((L_i-A)^+, M)$ per risk |
| Cat XoL with $r$ reinstatements | $\min((L_{event}-A)^+, M, \text{remaining of } M(1+r))$; RIP $=P\rho\min(\sum R, rM)/M$ |
| Aggregate XoL / stop loss | $\min((N_{year}-A)^+, M)$ on the annual net after inuring covers |

Expected layer cost has an exact LEV identity: $E[R] = E[L\wedge(A+M)] - E[L\wedge A]$.

### 8.2 Inuring order and reconciliation

Contracts apply in order; each sees the loss net of earlier contracts. In every simulated year
**gross = net + Σ ceded**; counterparty exposure is ceded amounts split by panel shares.

```python
import numpy as np
from quflow_insurance import catastrophe as cat, reinsurance as ri, risk
elt = cat.synthetic_elt(150, seed=11, total_rate=1.0)
years = ri.years_from_event_losses(cat.simulate_ylt(elt, 20_000, np.random.default_rng(11)))
prog = ri.Programme([ri.QuotaShare(name="QS30", cession=0.3, reinsurer_shares={"Re-Africa": 0.5, "Re-Global": 0.5}),
                     ri.OccurrenceXoL(name="CatXL", attachment=5e7, limit=2e8, reinstatements=1, premium=2.5e7,
                                      reinsurer_shares={"Re-Global": 1.0}),
                     ri.AggregateXoL(name="StopLoss", attachment=1.2e8, limit=1e8)])
r = prog.apply(years)
print({k: f"{v:,.0f}" for k, v in r.expected().items()})
print(f"TVaR99 gross {risk.tvar(r.gross_annual, 0.99):,.0f} -> net {risk.tvar(r.net_annual, 0.99):,.0f}")
print("reconciles:", bool(np.allclose(r.gross_annual, r.net_annual + sum(r.ceded_by_contract.values()))),
      "| E[RIP]", f"{r.reinstatement_premium['CatXL'].mean():,.0f}", "| exhaustion years", r.limit_exhausted_years)
print("counterparty shares:", {k: f"{v:.1%}" for k, v in ri.counterparty_concentration(r.counterparty_expected).items()})
```

*Verified output (executed when this document was built):*

```text
{'gross': '28,721,780', 'net': '13,172,643', 'ceded': '15,549,136', 'ceded:QS30': '8,616,534', 'ceded:CatXL': '6,513,795', 'ceded:StopLoss': '418,807'}
TVaR99 gross 549,823,810 -> net 150,516,241
reconciles: True | E[RIP] 806,968 | exhaustion years {'QS30': 0, 'CatXL': 1, 'StopLoss': 56}
counterparty shares: {'Re-Africa': '27.7%', 'Re-Global': '69.6%', 'panel': '2.7%'}
```

### 8.3 Optimising reinsurance

Compare structures on **net cost** (premium + expected RIP − expected recoveries) *and* **risk transfer** (ΔTVaR, Δcapital); keep the
non-dominated set; buy if net cost < cost of capital × capital relief. Never optimise on premium alone; monitor counterparty concentration.
Labs 251–300 (Domain 6).

## 9. Capital Modelling and Allocation

### 9.1 Concepts kept apart

Required capital (here $\rho(L) - E[L]$ or $\rho(L)$, basis stated), available capital/own funds (from finance), solvency ratio = own funds /
required. The structural aggregation $C = \sqrt{s^\top Rs}$ used by several standard formulas is reproduced as a *structure* — it is not an
implementation of Solvency II, NAIC RBC or the Kenyan IRA risk-based capital rules, which must be configured from the applicable regulations.

### 9.2 Allocation methods

| Method | Formula | Adds up? | Notes |
|---|---|---|---|
| Proportional | $\rho(N)\rho_i/\sum\rho_j$ | yes | ignores dependence |
| Standalone | $\rho(L_i)$ | no (sum ≥ total) | no diversification |
| Incremental | $\rho(N)-\rho(N\setminus i)$ | no (sum ≤ total) | marginal at line level |
| **Euler** | $x_i\partial\rho/\partial x_i$; TVaR → $E[L_i\mid S\ge VaR]$ | yes (homogeneous $\rho$) | RORAC-compatible |
| Shapley | average marginal contribution over join orders | yes | $2^n$ coalitions |

```python
import numpy as np
from quflow_insurance import capital, risk
g = np.random.default_rng(5)
n = 40_000
f = g.standard_normal(n)
L = np.column_stack([g.gamma(4, 25, n), g.lognormal(3.5, 0.6, n) * np.exp(0.3 * f), (g.random(n) < 0.03) * g.pareto(1.8, n) * 300])
for m in ("proportional", "incremental", "euler", "shapley"):
    a = capital.allocate(L, m, "tvar", 0.99)
    print(f"{m:12s} {np.round(a['allocation'], 1)} sum {a['sum_allocation']:.1f} / TVaR {a['total']:.1f} full={a['full_allocation']}")
grad = capital.euler_gradient_check(L, lambda x: risk.tvar(L @ x, 0.99))
print("finite-difference gradient:", np.round(grad, 1))
print("√(sᵀRs):", round(capital.correlation_aggregation([400, 250, 120], np.array([[1, .25, .25], [.25, 1, .25], [.25, .25, 1]])), 1))
```

*Verified output (executed when this document was built):*

```text
proportional [218.3 154.8 691. ] sum 1064.1 / TVaR 1064.1 full=True
incremental  [109.7  47.2 702. ] sum 858.9 / TVaR 1064.1 full=False
euler        [117.4  59.4 887.2] sum 1064.1 / TVaR 1064.1 full=True
shapley      [176.9 103.9 783.3] sum 1064.1 / TVaR 1064.1 full=True
finite-difference gradient: [117.4  59.4 887.2]
√(sᵀRs): 570.9
```

### 9.3 Risk-adjusted return

$\text{RORAC}_i = E[\Pi_i]/RC_i$ with profit and capital on the same period and basis; a line adds value if RORAC > hurdle. Portfolio
RORAC is the capital-weighted average of line RORACs under Euler allocation. High RORAC is not an automatic growth recommendation —
data, cycle, concentration and strategy must be reviewed (guardrail 28). Labs 301–350 (Domain 7).

## 10. Insurance Portfolio Optimisation

### 10.1 Mean–CVaR LP (Rockafellar–Uryasev)

Decision $x_j$ = scale of segment $j$; scenario profits $P_{sj}$:
$$\max_{x,t,u}\ \mu^\top x - \lambda\Big(t + \tfrac{1}{(1-\alpha)S}\textstyle\sum_su_s\Big)\ \ \text{s.t.}\ u_s\ge -P_s^\top x - t,\ u_s\ge0,\ lo\le x\le hi,$$
plus capital $\sum c_jx_j\le C$, concentration $\sum_{j\in G}e_jx_j\le E_G$, appetite $CVaR\le\bar\kappa$. For $\lambda>0$ the optimal
bracket equals the Acerbi–Tasche TVaR of the optimal losses; at $\lambda=0$ it is only an upper bound — always recompute TVaR from the
optimal losses.

```python
import numpy as np
from quflow_insurance import optimisation as opt
g = np.random.default_rng(9)
P = g.normal([12, 7, 3], [35, 12, 3], (300, 3)) + np.column_stack([(g.random(300) < 0.03) * -150.0, np.zeros(300), np.zeros(300)])
prob = opt.PortfolioProblem(P, ["coastal property", "motor", "health"], [0.5] * 3, [2.0] * 3, risk_aversion=0.5, alpha=0.95,
                            capital_per_unit=[3.0, 2.0, 1.0], capital_budget=7.5)
s = opt.optimise_portfolio(prob)
print(s.status, np.round(s.x, 3), f"E[profit] {s.expected_profit:.2f} CVaR95 {s.cvar:.2f}", "binding:", s.binding)
for f in opt.efficient_frontier(prob, [0, 0.5, 2, 8]):
    print(f"λ={f['lambda']:<4} profit {f['expected_profit']:7.2f} CVaR {f['cvar']:7.2f}")
print(s.explanation[-1])
```

*Verified output (executed when this document was built):*

```text
optimal [0.5 2.  2. ] E[profit] 24.91 CVaR95 39.25 binding: ['capital_budget', 'bound:coastal property', 'bound:motor', 'bound:health']
λ=0    profit   24.91 CVaR   39.25
λ=0.5  profit   24.91 CVaR   39.25
λ=2    profit   21.36 CVaR   36.94
λ=8    profit   18.64 CVaR   35.87
Recommendation only: requires review by risk, actuarial and underwriting owners before action.
```

### 10.2 Method choice

LP for linear/CVaR objectives; MILP for discrete entry/exit and minimum sizes; QP for variance objectives; stochastic and robust programming for
parameter uncertainty; heuristics for very large combinatorial problems. Use the shared solver infrastructure; do not build a separate solver
platform. Every solution reports status, binding constraints and an explanation and requires approval. Labs 351–400 (Domain 8).

## 11. Scenarios, Stress Testing and Reverse Stress Testing

A `Scenario` records id, name, category (natural catastrophe, economic, insurance, emerging, combined), kind (deterministic, stochastic,
historical replay, hypothetical, reverse stress), horizon, shocks, assumptions, author, version and approval status; **hypothetical scenarios
cannot carry a probability**. Shocks act on a one-year view: claims × frequency × severity × (1+claims inflation) × (1 + FX depreciation ×
FX share) + cat loss, premium collection, expense inflation, reinsurance cost, asset loss $= A\cdot D\cdot\Delta r$, requirement multiplier.

**Reverse stress testing** searches normalised shock space between base and stated worst cases for the smallest combinations that reach an
adverse outcome (solvency ratio ≤ θ) — narratives for management action, not forecasts.

```python
from quflow_insurance import scenarios as sc
base = sc.BaseFinancials(premium=1000, expected_claims=620, expenses=260, investment_income=60, own_funds=450,
                         required_capital=300, reinsurance_cost=40, fx_liability_share=0.25, asset_value=1500, asset_duration=4.0)
for name, sh in {"inflation 15%": {"claims_inflation": 0.15}, "KES -30%": {"fx_depreciation": 0.3},
                 "flood 250": {"cat_loss": 250.0}, "rates +200bp": {"rate_shock_bp": 200}}.items():
    o = sc.apply_shocks(base, sh)
    print(f"{name:14s} CR {o['combined_ratio']:.1%} | own funds {o['own_funds']:.0f} | solvency {o['solvency_ratio']:.0%}")
found = sc.reverse_stress(lambda s: sc.apply_shocks(base, s)["solvency_ratio"], 1.0,
                          {"severity": (1.0, 1.6), "cat_loss": (0.0, 400.0)}, n_directions=32, seed=1)
print("closest breaking combination:", {k: round(v, 3) for k, v in found[0]["shocks"].items()})
```

*Verified output (executed when this document was built):*

```text
inflation 15%  CR 101.3% | own funds 357 | solvency 119%
KES -30%       CR 96.7% | own funds 404 | solvency 134%
flood 250      CR 117.0% | own funds 200 | solvency 67%
rates +200bp   CR 92.0% | own funds 330 | solvency 110%
closest breaking combination: {'severity': 1.112, 'cat_loss': 80.675}
```

## 12. Risk Appetite, Monitoring and Early Warning

Limits have a metric, direction (max/min), warning level, hard limit and escalation owner; evaluations carry model and data versions; missing
metrics are `missing_data`; breaches are ledger events. Early warning: CUSUM $S_t=\max(0,S_{t-1}+x_t-\mu_0-k)$ for persistent shifts, EWMA
smoothing, and the population stability index for data/model drift. Early warning cannot predict every catastrophe — it produces evidence for
investigation. Labs 401–450 (Domain 9, part).

```python
from quflow_insurance import appetite as ap
ra = ap.RiskAppetite([ap.Limit("solvency_ratio", "min", 1.5, 1.3, "Board"), ap.Limit("tvar99_net", "max", 80, 100, "CRO"),
                      ap.Limit("top_zone_share", "max", 0.25, 0.30, "CUO")])
for e in ra.evaluate({"solvency_ratio": 1.42, "tvar99_net": 112}, "capital 1.3", "portfolio 2026-10"):
    print(f"{e.metric:16s} {e.status:12s} -> {e.escalate_to}")
print("ledger verified:", ra.ledger.verify(), "| breach events:", len(ra.ledger.entries))
```

*Verified output (executed when this document was built):*

```text
solvency_ratio   warning      -> Board
tvar99_net       breach       -> CRO
top_zone_share   missing_data -> CUO
ledger verified: True | breach events: 1
```

## 13. Asset–Liability Integration and Insurance Investment Optimisation

K.1 integrates asset and liability cash flows (detailed liability projections come from K.2): PVs, Macaulay and modified duration, convexity,
duration gap $D_A - D_L\,PV_L/PV_A$, surplus change under rate shocks ($\Delta U\approx-(D_A^*A - D_L^*L)\Delta i + \tfrac12(C_AA-C_LL)\Delta i^2$),
currency net open positions and liquidity coverage. The **investment allocation LP** maximises expected return subject to full investment,
$|D^\top w - D_L|\le\tau$, asset-class caps and a credit-risk budget — an integration demo, not a full investment platform.

```python
from quflow_insurance import alm, optimisation as opt
pos = alm.alm_position([300, 300, 300, 100, 100], [1, 2, 3, 4, 5], [100, 150, 200, 250, 300, 300, 300], [1, 2, 3, 4, 5, 6, 7], 0.08)
print(f"surplus {pos['surplus']:.1f} | duration gap {pos['duration_gap']:.3f} | Δsurplus: {({k: round(v, 1) for k, v in pos['surplus_change_by_shock_bp'].items()})}")
res = opt.investment_allocation([0.10, 0.12, 0.135, 0.15, 0.16], [0.3, 4.2, 7.5, 3.8, 0], 5.0, 0.5, [1, 1, 0.6, 0.3, 0.15],
                                credit_weights=[0, 0, 0, 0.5, 1.0], credit_limit=0.2)
print({n: round(float(w), 3) for n, w in zip(["T-bills", "5y", "10y", "corporate", "equity"], res["weights"])},
      f"E[r] {res['expected_return']:.2%} duration {res['asset_duration']:.2f}")
```

*Verified output (executed when this document was built):*

```text
surplus -217.3 | duration gap -2.835 | Δsurplus: {-200: -55.8, -100: -26.9, 100: 25.0, 200: 48.3}
{'T-bills': 0.0, '5y': 0.156, '10y': 0.494, 'corporate': 0.3, 'equity': 0.05} E[r] 13.84% duration 5.50
```

## 14. Governance, Developer Infrastructure and Security

### 14.1 Model governance

`ModelRegistry`: register (purpose, methodology, assumptions, **limitations** required) → submit for validation → independent validation
(validator ≠ owner/developer) → approval for **named uses** by a non-owner → promotion to production only for an approved use → deprecation.
Released versions are immutable. Every step is a hash-chained ledger event; tampering breaks verification.

```python
from quflow_insurance.core import ModelRegistry, ModelVersion, GuardrailViolation, AuditLedger
reg = ModelRegistry()
reg.register(ModelVersion("cat-accum", "1", "alice", "alice", "accumulation", "grid+circle scan", ["geocodes valid"], ["exposure-centred circles"]))
reg.submit_for_validation("cat-accum", "1", "alice")
try:
    reg.record_validation("cat-accum", "1", "alice", True, [])
except GuardrailViolation as e:
    print("refused:", e)
reg.record_validation("cat-accum", "1", "validator", True, ["back-test ok"])
reg.approve("cat-accum", "1", "cro", ["accumulation_reporting"])
reg.promote("cat-accum", "1", "platform", "accumulation_reporting")
print("production:", reg.production_version("cat-accum"), "| ledger ok:", reg.ledger.verify())
reg.ledger.entries[1]["actor"] = "mallory"
print("after tampering, ledger ok:", reg.ledger.verify())
```

*Verified output (executed when this document was built):*

```text
refused: independent review required: validator cannot be owner or developer
production: 1 | ledger ok: True
after tampering, ledger ok: False
```

### 14.2 APIs, events, CLI, tenancy

- **Python SDK** — `InsuranceClient(tenant=..., environment="sandbox")` with `portfolios`, `exposures`, `risk_metrics`; every call is audited.
- **REST** — `quflow_insurance.api.create_app()` (FastAPI, optional): `/api/v1/insurance/risk-metrics`, `/api/v1/insurance/capital/allocate`,
  `/api/v1/actuarial/reserving/chain-ladder`, `/api/v1/claims-optimization/prioritization`; API-key → tenant; long simulations as jobs.
- **Events** — versioned catalogue (`portfolio.created`, `exposure.validation.completed`, `risk.appetite.breached`, `claim.assigned`,
  `sla.breach`, `fraud.referral.created`…), HMAC-SHA256 signatures over `timestamp.body`, replay window, idempotency keys, retries, dead letters.
- **CLI** — `quflow-insurance data validate | exposure aggregate | cat analyze | reinsurance analyze | capital analyze`, `quflow-actuarial
  reserving run | simulation run`, `quflow-claims assign optimize | inspections schedule`; JSON in, JSON out, seeds on the command line.
- **Security** — tenant isolation, encryption in transit/at rest (deployment), secrets never in browser storage, least-privilege roles,
  data minimisation (assessors see only what their task needs), audit of exports.

```python
from quflow_insurance.core import EventBus, sign, verify_signature
bus, got = EventBus(), []
bus.subscribe("risk.appetite.breached", got.append)
print(bus.publish("risk.appetite.breached", {"metric": "tvar99_net"}, "evt-1"), bus.publish("risk.appetite.breached", {"metric": "tvar99_net"}, "evt-1"))
s = sign(b"tenant-secret", {"id": "evt-1"}, 1_800_000_000)
print("delivered once:", len(got) == 1, "| valid:", verify_signature(b"tenant-secret", {"id": "evt-1"}, 1_800_000_000, s, now=1_800_000_030),
      "| replayed an hour later:", verify_signature(b"tenant-secret", {"id": "evt-1"}, 1_800_000_000, s, now=1_800_003_600))
```

*Verified output (executed when this document was built):*

```text
True False
delivered once: True | valid: True | replayed an hour later: False
```

Labs 401–450 (Domain 9) exercise appetite, monitoring, ALM, investment and governance end to end.

---

# Part II — K.2 Actuarial Simulation SDK

## 15. Probability Distributions for Insurance

### 15.1 Catalogue and parameterisations

| Family | pdf / pmf | Mean | Variance | Use |
|---|---|---|---|---|
| Poisson(λ) | $e^{-\lambda}\lambda^k/k!$ | λ | λ | claim counts |
| Negative binomial(r, β) | $\binom{k+r-1}{k}(1+\beta)^{-r}(\tfrac{\beta}{1+\beta})^k$ | rβ | rβ(1+β) | over-dispersed counts |
| Binomial(n, q) | $\binom nk q^k(1-q)^{n-k}$ | nq | nq(1−q) | fixed exposure counts |
| ZIP(π, λ) | $P(0)=\pi+(1-\pi)e^{-\lambda}$ | (1−π)λ | (1−π)λ(1+πλ) | excess zeros |
| Exponential(θ) | $e^{-x/\theta}/\theta$ | θ | θ² | memoryless severities |
| Gamma(α, θ) | $x^{\alpha-1}e^{-x/\theta}/(\Gamma(\alpha)\theta^\alpha)$ | αθ | αθ² | attritional severity |
| Lognormal(μ, σ) | $\frac{1}{x\sigma\sqrt{2\pi}}e^{-(\ln x-\mu)^2/2\sigma^2}$ | $e^{\mu+\sigma^2/2}$ | $(e^{\sigma^2}-1)e^{2\mu+\sigma^2}$ | property, motor |
| Weibull(τ, θ) | $\frac\tau\theta(\frac x\theta)^{\tau-1}e^{-(x/\theta)^\tau}$ | $\theta\Gamma(1+1/\tau)$ | … | flexible tails |
| Pareto II(α, θ) | $\alpha\theta^\alpha/(x+\theta)^{\alpha+1}$ | θ/(α−1) | exists for α>2 | large losses |
| GPD(ξ, σ) | $\frac1\sigma(1+\xi x/\sigma)^{-1/\xi-1}$ | σ/(1−ξ) | exists for ξ<½ | excesses over thresholds (EVT) |
| Burr XII(α, γ, θ) | $\frac{\alpha\gamma(x/\theta)^\gamma}{x(1+(x/\theta)^\gamma)^{\alpha+1}}$ | moment formula | … | heavy, flexible |
| Inverse Gaussian(μ, λ) | $\sqrt{\lambda/2\pi x^3}e^{-\lambda(x-\mu)^2/2\mu^2x}$ | μ | μ³/λ | right-skewed costs |

Limited expected value $E[X\wedge u] = \int_0^uS(x)dx$ underpins deductibles, limits and layer pricing; closed forms exist for lognormal and
Pareto (used in Chapter 8).

### 15.2 Fitting and choosing

MLE maximises $\sum\ln f(x_i;\theta)$ (Nelder–Mead on log-parameters when no closed form). Compare with AIC $=2k-2\ell$, BIC $=k\ln n-2\ell$,
KS $\sup|F_n-F|$ and Anderson–Darling (tail-weighted). The best AIC is not automatically the right model: inspect tail quantiles, out-of-sample
fit and mean-excess plots ($e(u) = E[X-u\mid X>u]$ increasing linearly ⇒ heavy GPD tail with ξ>0).

```python
import numpy as np
from quflow_actuarial import distributions as D
x = D.Lognormal(8, 1.0).sample(3000, np.random.default_rng(1))
for r in D.compare_fits(x):
    print(f"{r['name']:12s} AIC {r['aic']:10.1f} KS {r['ks']:.4f} AD {r['ad']:7.3f} q99.5 {float(r['dist'].ppf(0.995)):10.0f}")
print("mean excess at 5k/10k/20k:", [round(v) for v in D.mean_excess(x, [5000, 10000, 20000])])
print("NB from mean 2, var 5:", D.method_of_moments("negative_binomial", 2.0, 5.0).params)
```

*Verified output (executed when this document was built):*

```text
lognormal    AIC    56477.2 KS 0.0086 AD   0.175 q99.5      38647
pareto       AIC    56861.8 KS 0.0834 AD  38.268 q99.5      32805
gamma        AIC    56938.0 KS 0.0755 AD  34.269 q99.5      24081
exponential  AIC    56969.0 KS 0.0648 AD  35.553 q99.5      25897
weibull      AIC    56971.0 KS 0.0643 AD  35.484 q99.5      25847
mean excess at 5k/10k/20k: [5940, 7951, 12143]
NB from mean 2, var 5: {'r': 1.3333333333333333, 'beta': 1.5}
```

## 16. Financial Mathematics and Yield Curves

$v=(1+i)^{-1}$, $d=iv$, $\delta=\ln(1+i)$, $i^{(m)}=m[(1+i)^{1/m}-1]$; $a_{\overline n|}=(1-v^n)/i$, $\ddot a_{\overline n|}=(1+i)a_{\overline n|}$,
$\bar a_{\overline n|}=(1-v^n)/\delta$, $(Ia)_{\overline n|}=(\ddot a_{\overline n|}-nv^n)/i$, $(Da)_{\overline n|}=(n-a_{\overline n|})/i$;
amortisation payment $L/a_{\overline n|}$; duration $D=\sum tCF_tv^t/PV$, convexity $\sum t(t+1)CF_tv^{t+2}/PV$,
$\Delta P\approx P(-D^*\Delta y+\tfrac12C\Delta y^2)$.

**Curves**: bootstrap spots from par yields $DF_n=(1-c_n\sum_{t<n}DF_t)/(1+c_n)$; interpolate linearly in spots, in log-discount factors
(piecewise-flat forwards — the default) or with a natural cubic spline; forwards $(DF_{t_1}/DF_{t_2})^{1/(t_2-t_1)}-1$; extrapolation flagged.

```python
import numpy as np
from quflow_actuarial import finmath as fm
par = [0.10, 0.11, 0.12, 0.125, 0.13]
spots = fm.bootstrap_from_par(par)
yc = fm.YieldCurve(np.arange(1, 6), spots, "log_df")
print("spots", np.round(spots, 5), "| par(5) reprices:", round(yc.par_yield(5), 10))
print("1y forwards", [round(float(yc.forward(k, k + 1)), 5) for k in range(1, 5)], "| DF(3.5)", round(float(yc.df(3.5)), 6))
cf, t = [0, 0, 0, 0, 1000], [1, 2, 3, 4, 5]
print("PV", round(yc.pv(cf, t), 2), "| +100bp", round(yc.shifted(100).pv(cf, t), 2),
      "| ä_10 at 6%", round(fm.annuity_due(10, 0.06), 6), "| IRR", round(fm.irr([-950, 80, 80, 80, 1080]), 6))
```

*Verified output (executed when this document was built):*

```text
spots [0.1     0.11056 0.12168 0.12737 0.13353] | par(5) reprices: 0.13
1y forwards [0.12121, 0.14427, 0.14461, 0.15852] | DF(3.5) 0.662309
PV 534.35 | +100bp 511.39 | ä_10 at 6% 7.801692 | IRR 0.095624
```

## 17. Numerical Methods

Root finding (bisection — linear, guaranteed; Newton — quadratic, can diverge; Brent — superlinear, guaranteed), quadrature (Gauss–Legendre
exact for degree ≤ 2n−1; adaptive Simpson for awkward integrands), Nelder–Mead optimisation, natural cubic splines, matrix exponential by
scaling-and-squaring. Every routine exposes iterations, convergence flags and residuals — a validator must be able to see them.

## 18. Experience Studies

Central exposure $E^c$ = time at risk inside the study window (split by age if needed); actual $A$; expected $E=\sum E^c\mu^{ref}$;
$A/E$ with an **exact Poisson (Garwood) interval** $[\chi^2_{\gamma/2}(2A)/2,\ \chi^2_{1-\gamma/2}(2A+2)/2]/E$. Classical full credibility
($p=90\%$, $k=5\%$) needs ≈1,082 claims; smaller studies need credibility blending (Chapter 20). An A/E near 1 with a wide interval proves little.

```python
from quflow_actuarial import experience as ex
rows = [{"band": "40s", "exposure": 5200, "deaths": 14, "expected": 11.2}, {"band": "50s", "exposure": 4100, "deaths": 27, "expected": 30.5},
        {"band": "60s", "exposure": 2500, "deaths": 41, "expected": 35.9}]
for r in ex.actual_vs_expected(rows, ["band"]):
    print(f"{r.segment[0]}: A/E {r.ae:.3f} [{r.ci_low:.3f}, {r.ci_high:.3f}] — {r.credibility_note}")
print("Garwood 95% for 10 events:", tuple(round(v, 4) for v in ex.poisson_ci(10)))
```

*Verified output (executed when this document was built):*

```text
40s: A/E 1.250 [0.683, 2.097] — partial credibility (Z≈0.11)
50s: A/E 0.885 [0.583, 1.288] — partial credibility (Z≈0.16)
60s: A/E 1.142 [0.820, 1.549] — partial credibility (Z≈0.19)
Garwood 95% for 10 events: (4.7954, 18.3904)
```

## 19. Pricing with GLMs and Risk Segmentation

### 19.1 The model

$g(\mu_i) = \text{offset}_i + x_i^\top\beta$, variance $\phi V(\mu)$: Poisson $V=\mu$ (frequency, offset = log exposure), Gamma $V=\mu^2$
(severity), Tweedie $V=\mu^p$, $1<p<2$ (pure premium directly), negative binomial $V=\mu+\mu^2/\theta$, binomial (lapse/claim incidence).
**IRLS**: $z=\eta-\text{off}+(y-\mu)g'(\mu)$, $W=1/(V(\mu)g'(\mu)^2)$, $\beta\leftarrow(X^\top WX)^{-1}X^\top Wz$; at convergence
$\widehat{Cov}(\hat\beta)=\hat\phi(X^\top WX)^{-1}$, Gamma dispersion by Pearson $\hat\phi=\sum(y-\hat\mu)^2/V(\hat\mu)/(n-p)$.

### 19.2 From relativities to a premium

Pure premium relativity = frequency relativity × severity relativity (log links). Gross premium
$G=(P+F+C_{ri}+R)/(1-V-Q)$; loss-ratio rate indication $LR_{proj}/LR_{perm}-1$ with trended losses. Segmentation quality: out-of-sample decile
lift and ordered-Lorenz Gini. Rating factors must be lawful and not proxies for protected characteristics; a GLM never bypasses actuarial
review.

```python
import numpy as np
from quflow_actuarial import glm
g = np.random.default_rng(4)
n = 30_000
use = g.choice(["private", "commercial", "PSV"], n, p=[0.6, 0.3, 0.1])
expo = g.uniform(0.25, 1, n)
true = {"private": 1.0, "commercial": 1.4, "PSV": 2.2}
y = g.poisson(expo * 0.12 * np.array([true[u] for u in use]))
X, names = glm.design_matrix([{"use": u} for u in use], ["use"], base_levels={"use": "private"})
f = glm.GLM("poisson").fit(X, y, offset=np.log(expo), names=names)
print({k: round(v, 3) for k, v in f.relativities().items()}, "| SE", np.round(f.se, 4), "| converged", f.converged)
print("gross premium:", round(glm.gross_premium(12000, 1500, 0.20, 0.05, risk_load=600, reinsurance_cost=400), 2),
      "| indicated change:", f"{glm.rate_indication(0.68 * glm.trend_factor(0.06, 2), 0.65):+.1%}")
```

*Verified output (executed when this document was built):*

```text
{'intercept': 0.115, 'use=PSV': 2.349, 'use=commercial': 1.473} | SE [0.0277 0.0521 0.0426] | converged True
gross premium: 19333.33 | indicated change: +17.5%
```

## 20. Credibility

Limited fluctuation: $n_F=(z_{(1+p)/2}/k)^2(1+CV_X^2)$, $Z=\min(1,\sqrt{n/n_F})$. **Bühlmann–Straub**: EPV
$\hat\sigma^2=\sum m_{ij}(X_{ij}-\bar X_i)^2/\sum(n_i-1)$, VHM $\hat a=[\sum m_i(\bar X_i-\bar X)^2-\hat\sigma^2(r-1)]/[m-\sum m_i^2/m]$
(truncated at 0), $Z_i=m_i/(m_i+\hat\sigma^2/\hat a)$, premium $Z_i\bar X_i+(1-Z_i)\hat\mu$. **Poisson–gamma** is exactly credibility:
posterior mean $(\alpha+N)/(\beta+E)=Z\frac NE+(1-Z)\frac\alpha\beta$, $Z=E/(E+\beta)$ — the natural tool for microinsurance groups with a
few claims.

```python
import numpy as np
from quflow_actuarial import credibility as cr
g = np.random.default_rng(2)
true = np.maximum(0.01, g.normal(0.10, 0.03, 20)); M = g.uniform(50, 2000, (20, 1)) * np.ones((20, 5))
S = g.poisson(M * true[:, None]).astype(float)
b = cr.buhlmann_straub(S, M)
print(f"EPV {b.epv:.5f} VHM {b.vhm:.6f} k {b.k:.0f} | Z range {b.z.min():.2f}–{b.z.max():.2f}")
print("RMSE raw vs credibility:", round(float(np.sqrt(np.mean((S.sum(1) / M.sum(1) - true) ** 2))), 5), round(float(np.sqrt(np.mean((b.premiums - true) ** 2))), 5))
print(cr.poisson_gamma_posterior(2.0, 20.0, 3, 15.0))
```

*Verified output (executed when this document was built):*

```text
EPV 0.12286 VHM 0.000743 k 165 | Z range 0.88–0.98
RMSE raw vs credibility: 0.00457 0.00447
{'posterior_alpha': 5.0, 'posterior_rate': 35.0, 'posterior_mean': 0.14285714285714285, 'z': 0.42857142857142855, 'credibility_form': 0.14285714285714285}
```

## 21. Claims Reserving

### 21.1 Methods

- **Chain ladder**: $\hat f_j=\sum_iC_{i,j+1}/\sum_iC_{ij}$, $\hat U_i=C_{i,d_i}\prod_{k\ge d_i}\hat f_k\times$tail.
- **Bornhuetter–Ferguson**: $\hat U_i=C_{i,d_i}+(1-1/CDF_{d_i})\,ELR\,P_i$ — stable for immature years.
- **Cape Cod**: $\widehat{ELR}=\sum C_{i,d_i}/\sum P_i/CDF_{d_i}$, then BF.
- **Mack (1993)**: $\hat\sigma_j^2$, per-origin MSE (process + parameter) and total with covariance; reference on RAA: total S.E. **26,909**.
- **ODP bootstrap**: Pearson residuals, scale $\hat\phi$, resampled pseudo-triangles, gamma process error → full reserve distribution.

Distinguish case reserves, IBNR, IBNER, outstanding claims liabilities and ultimates; never assume the latest factors are reliable; report
method sensitivity (simple vs volume-weighted, excluding high/low, latest-n, tail factors).

```python
import numpy as np
from quflow_actuarial.reserving import RAA, Triangle, ChainLadder, BornhuetterFerguson, CapeCod, Mack, ODPBootstrap
tri = Triangle.from_cumulative(RAA)
cl, mk = ChainLadder().fit(tri), Mack().fit(tri)
print("factors", np.round(cl.factors, 3))
print(f"chain-ladder IBNR {cl.total_ibnr:,.0f} (reference 52,135) | Mack S.E. {mk.total_se:,.0f} (reference 26,909) | CV {mk.cv():.1%}")
prem = np.full(10, 40000.0)
print(f"BF(ELR 0.6) {BornhuetterFerguson(0.6, prem).fit(tri).total_ibnr:,.0f} | Cape Cod {CapeCod(prem).fit(tri).total_ibnr:,.0f}")
bs = ODPBootstrap(1000, 1).fit(tri)
print("bootstrap mean", round(bs.distribution.mean()), "| percentiles", {k: round(v) for k, v in bs.diagnostics["percentiles"].items()})
```

*Verified output (executed when this document was built):*

```text
factors [2.999 1.624 1.271 1.172 1.113 1.042 1.033 1.017 1.009]
chain-ladder IBNR 52,135 (reference 52,135) | Mack S.E. 26,909 (reference 26,909) | CV 51.6%
BF(ELR 0.6) 64,460 | Cape Cod 59,116
bootstrap mean 54142 | percentiles {0.5: 51871, 0.75: 66517, 0.9: 78060, 0.95: 89675, 0.995: 119273}
```

## 22. Life Contingencies

${}_tp_x=l_{x+t}/l_x$; $A_x=\sum v^{k+1}{}_kp_xq_{x+k}$; $\ddot a_x=\sum v^k{}_kp_x$; $A_x=1-d\ddot a_x$; term, pure endowment ${}_nE_x=v^n{}_np_x$,
endowment; UDD: $\bar A_x=(i/\delta)A_x$, $\ddot a_x^{(m)}=\alpha(m)\ddot a_x-\beta(m)$; joint life ${}_tp_{xy}={}_tp_x{}_tp_y$ (independence assumed),
last survivor $\ddot a_{\overline{xy}}=\ddot a_x+\ddot a_y-\ddot a_{xy}$. Equivalence-principle premiums; prospective and retrospective reserves
coincide on the same basis; Fackler recursion $({}_tV+P)(1+i)=q_{x+t}S+p_{x+t}\,{}_{t+1}V$.

```python
from quflow_actuarial.life import LifeTable, GompertzMakeham, joint_life_a_due
lt = LifeTable.from_law(GompertzMakeham())          # SYNTHETIC basis from a stated law
i = 0.05
print(f"e40 {lt.curtate_expectation(40):.2f} | A40 {lt.A(40, i):.5f} | ä40 {lt.a_due(40, i):.4f} | 1-dä {1 - i / 1.05 * lt.a_due(40, i):.5f}")
P = lt.net_premium(40, i, sum_insured=1_000_000)
print(f"whole-life premium {P:,.2f} | 10V prospective {lt.prospective_reserve(40, 10, i, P, sum_insured=1_000_000):,.2f}"
      f" retrospective {lt.retrospective_reserve(40, 10, i, P, sum_insured=1_000_000):,.2f}")
print(f"gross endowment premium {lt.gross_premium(40, i, 1_000_000, 20, 20000, 0.05, 500):,.2f} | ä_65:62 joint {joint_life_a_due(lt, 65, lt, 62, i):.4f}")
```

*Verified output (executed when this document was built):*

```text
e40 38.33 | A40 0.18060 | ä40 17.2075 | 1-dä 0.18060
whole-life premium 10,495.20 | 10V prospective 106,846.30 retrospective 106,846.30
gross endowment premium 34,351.60 | ä_65:62 joint 9.6405
```

## 23. Mortality Modelling and Longevity

Gompertz–Makeham $\mu_x=A+Bc^x$ (closed-form survival) fitted by Poisson MLE; **Lee–Carter** $\ln m_{x,t}=a_x+b_xk_t$ by SVD with $\sum b=1$,
$\sum k=0$, $k$ forecast as a random walk with drift; **CBD** logit $q_{x,t}=\kappa_1+\kappa_2(x-\bar x)$ by OLS per year; improvement scales
$q_{x,t}=q_x(1-AI_x)^t$. Projections are predictions with parameter, model and data uncertainty — sparse old-age data in particular must be
reported, and simulated $k$ paths give a distribution of annuity values (longevity risk).

```python
import numpy as np
from quflow_actuarial.life import LeeCarter, synthetic_mortality_surface, cbd_fit
d = synthetic_mortality_surface(np.arange(50, 95), np.arange(2000, 2025), improvement=0.015, noise=0.03, seed=3)
M = np.log(d["true_m"]) + np.random.default_rng(3).normal(0, 0.02, d["true_m"].shape)   # large-population surface
lc = LeeCarter.fit(M)
print(f"(raw small-count surface would give explained {LeeCarter.fit(d['log_m']).explained:.3f} — Poisson noise dominates at young ages)")
print(f"explained {lc.explained:.3f} | drift {lc.drift:.3f} ± {lc.drift_sd:.3f} | b sums to {lc.b.sum():.3f}")
paths = lc.forecast(10, n_sims=500, rng=np.random.default_rng(3))
print("age-65 log m in 10y: central", round(float(lc.forecast(10)[15, -1]), 4), "| 5–95%", np.round(np.quantile(paths[:, 15, -1], [0.05, 0.95]), 4))
kap = cbd_fit(1 - np.exp(-np.exp(M)), np.arange(50, 95))
print("CBD κ1 first/last year:", round(kap[0, 0], 3), round(kap[0, -1], 3))
```

*Verified output (executed when this document was built):*

```text
(raw small-count surface would give explained 0.563 — Poisson noise dominates at young ages)
explained 0.841 | drift -0.681 ± 0.516 | b sums to 1.000
age-65 log m in 10y: central -4.6718 | 5–95% [-4.7367 -4.6086]
CBD κ1 first/last year: -3.442 -3.814
```

## 24. Health, Disability and Multi-State Models

Generator $Q(x)$ with intensities $\mu^{ij}(x)$; Kolmogorov forward $\frac d{dt}P=PQ$; constant $Q$ ⇒ $P(t)=e^{Qt}$. EPV of a sickness annuity
$\int e^{-\delta t}{}_tp^{HS}_xdt$, of an inception benefit $\int e^{-\delta t}{}_tp^{HH}_x\sigma(x+t)dt$; waiting periods remove short spells.
Clinical diagnosis is out of scope — states are insurance states.

```python
import numpy as np
from quflow_actuarial.multistate import MultiStateModel, healthy_sick_dead
from quflow_actuarial.life import GompertzMakeham
m = MultiStateModel.constant(["healthy", "sick", "dead"], {("healthy", "sick"): .1, ("sick", "healthy"): .5, ("healthy", "dead"): .01, ("sick", "dead"): .05})
print(np.round(m.transition_matrix_constant(3), 5))
law = GompertzMakeham()
hsd = healthy_sick_dead(lambda a: 0.05 * 1.05 ** (a - 40), 0.5, lambda a: float(law.mu(a)), 0.02)
print("EPV sickness annuity (age 40, 20y, δ=5%):", round(hsd.epv_annuity(40, "healthy", "sick", 0.05, 20), 4))
```

*Verified output (executed when this document was built):*

```text
[[0.83169 0.12867 0.03964]
 [0.64335 0.26554 0.0911 ]
 [0.      0.      1.     ]]
EPV sickness annuity (age 40, 20y, δ=5%): 1.3269
```

## 25. Policyholder Behaviour and Customer Retention

Kaplan–Meier $\hat S(t)=\prod(1-d_i/n_i)$ with Greenwood variance and log–log CIs (censoring handled — "lapsed/issued" is biased); Nelson–Aalen;
**Cox** $h(t\mid x)=h_0(t)e^{x^\top\beta}$ by partial likelihood (Breslow ties) → hazard ratios for retention drivers; competing risks via
Aalen–Johansen cumulative incidence (1−KM per cause overstates); persistency projection with dependent decrements; cohort retention curves.
Associations are not causal; features must be lawful and fair.

```python
from quflow_actuarial import behaviour as bh
d = bh.synthetic_lapse_data(3000, seed=5, base_rate=0.12, effect=0.6)
km = bh.kaplan_meier(d["duration"], d["event"])
lo, hi = km.ci()
cox = bh.cox_ph(d["duration"], d["event"], d["x"][:, None], names=["monthly_mobile_money"])
print(f"S(2y) {km.at(2.0):.3f} | median {km.median()} | HR {cox.hazard_ratios()} (true {2.718281828 ** 0.6:.3f}) ± SE {cox.se[0]:.3f}")
```

*Verified output (executed when this document was built):*

```text
S(2y) 0.682 | median 3.5562 | HR {'monthly_mobile_money': 1.798777258874046} (true 1.822) ± SE 0.048
```

## 26. Aggregate Loss Models

$E[S]=E[N]E[X]$, $\operatorname{Var}S=E[N]\operatorname{Var}X+\operatorname{Var}N\,E[X]^2$. Methods: Monte Carlo (estimate + s.e.),
**Panjer** for the (a,b,0) class $g_s=\frac1{1-af_0}\sum_j(a+bj/s)f_jg_{s-j}$, **FFT** $g=\text{IFFT}(P_N(\text{FFT}f))$; discretisation by
rounding or mean preservation; stop-loss premiums from the pmf. Panjer/FFT error = discretisation + truncation; MC error = sampling.

```python
from quflow_actuarial import aggregate as ag, distributions as D
f, s = D.Poisson(3), D.Gamma(2, 1000)
pj, ff = ag.aggregate_numerical(f, s, 50, 2000), ag.aggregate_numerical(f, s, 50, 2000, "fft")
mc = ag.aggregate_monte_carlo(f, s, 200_000, 1)
print(f"mean exact {ag.compound_moments(f, s)['mean']:.1f} | Panjer {pj.mean:.1f} | FFT {ff.mean:.1f} | MC {mc.mean:.1f} ± {mc.standard_error:.1f}")
print(f"q99 Panjer {pj.quantiles[0.99]:.0f} | MC {mc.quantiles[0.99]:.0f} | stop-loss E[(S-10000)+] {ag.stop_loss_premium(pj.pmf, 50, 10000):.2f}")
```

*Verified output (executed when this document was built):*

```text
mean exact 6000.0 | Panjer 6000.0 | FFT 6000.0 | MC 5995.2 ± 9.5
q99 Panjer 18550 | MC 18631 | stop-loss E[(S-10000)+] 531.81
```

## 27. Monte Carlo, Variance Reduction and Nested Simulation

`MonteCarloEngine` spawns independent PCG64 streams per batch from a `SeedSequence` (bit-reproducible in parallel), records convergence
checkpoints and a `RunRecord`, and refuses to present a partial run as complete. Variance reduction: antithetic, control variates, stratified,
Latin hypercube, randomised QMC (Halton + random shift), importance sampling (exponential tilting for tails); report VRF = $(se_{crude}/se)^2$.
**Nested simulation** (outer real-world scenarios × inner valuations) costs $n_{outer}n_{inner}$; proxy models (LSMC polynomials) must record
training lineage, validation error, out-of-domain flags and require approval before controlled use — never silently replacing full calculations.

```python
import numpy as np
from quflow_actuarial import simulation as sm
g = np.random.default_rng(8)
f = lambda U: np.exp(U[:, 0])
c, a, st = sm.crude(f, 10_000, 1, g), sm.antithetic(f, 10_000, 1, g), sm.stratified_1d(f, 10_000, 100, g)
q = sm.rqmc(f, 1000, 1, 10, 8)
print(f"e-1 = {np.e - 1:.6f} | crude ±{c.standard_error:.1e} | antithetic VRF {sm.variance_reduction_factor(c.standard_error, a.standard_error):.0f}"
      f" | stratified VRF {sm.variance_reduction_factor(c.standard_error, st.standard_error):.0f} | RQMC ±{q.standard_error:.1e}")
print("IS estimate of P(Z>4):", f"{sm.importance_sampling_normal_tail(4.0, 100_000, g).estimate:.3e}", "(exact 3.167e-05)")
x = g.uniform(-1, 1, 400); y = x ** 3 + 0.1 * g.normal(size=400)
proxy = sm.PolynomialProxy.fit(x[:300], y[:300], x[300:], y[300:], degree=3)
try:
    proxy.predict([0.5])
except PermissionError as e:
    print("proxy refused:", e)
print("validation RMSE", round(proxy.validation_rmse, 4), "| out-of-domain flag for 1.5:", bool(proxy.predict([1.5], allow_unapproved=True)[1][0]))
```

*Verified output (executed when this document was built):*

```text
e-1 = 1.718282 | crude ±4.9e-03 | antithetic VRF 30 | stratified VRF 8814 | RQMC ±2.7e-04
IS estimate of P(Z>4): 3.157e-05 (exact 3.167e-05)
proxy refused: proxy not approved for controlled use; pass allow_unapproved=True for research
validation RMSE 0.0893 | out-of-domain flag for 1.5: True
```

## 28. Economic Scenario Generation

Vasicek (exact Gaussian transitions; $P(0,T)=A(T)e^{-B(T)r_0}$), CIR (exact non-central χ²; Feller $2ab\ge\sigma^2$), correlated equity /
AR(1) inflation / FX scenarios; deterministic shocks; versioned `ScenarioSet` with the note *"scenarios illustrate possible outcomes under
stated assumptions; they are not forecasts"*. Validate generators against their own closed forms before use.

```python
import numpy as np
from quflow_actuarial import esg
v = esg.Vasicek(0.3, 0.05, 0.01); g = np.random.default_rng(6)
print("Vasicek P(0,5): closed", round(v.zcb_price(0.03, 5), 6), "| simulated", round(float(esg.discount_factors_from_paths(v.simulate(0.03, 5, 500, 20000, g), 5).mean()), 6))
c = esg.CIR(0.5, 0.05, 0.1)
print("CIR P(0,5): closed", round(c.zcb_price(0.03, 5), 6), "| Feller", c.feller)
eco = esg.correlated_economy(2000, 5, np.array([[1, .2, -.3], [.2, 1, .4], [-.3, .4, 1]]), 6)
print("mean inflation path:", np.round(eco.variables["inflation"].mean(axis=0), 4), "|", eco.note)
```

*Verified output (executed when this document was built):*

```text
Vasicek P(0,5): closed 0.820839 | simulated 0.820646
CIR P(0,5): closed 0.809405 | Feller True
mean inflation path: [0.06   0.0594 0.0594 0.0591 0.0596] | Scenarios illustrate possible outcomes under stated assumptions; they are not forecasts.
```

## 29. Cash-Flow Projection and Actuarial ALM

Model points (age, term, sum insured, premium, policy count) are projected with dependent decrements (deaths, then lapses), premiums and
expenses at the start of the year, claims at the end; PVs on a curve give the best-estimate liability (outflows − inflows). ALM compares
asset and liability PVs, effective durations (±1 bp revaluation) and surplus under shocks; K.1 aggregates these at portfolio level.

## 30. IFRS 17 Calculation Support

PV of future cash flows (outflows − inflows) on the locked-in/current curve; risk adjustment by cost of capital
$RA=\text{CoC}\sum_t\text{Capital}_tDF(t+1)$ or by confidence level $q_\gamma(PV)-E[PV]$ (disclose the implied level); FCF = PV + RA;
$CSM_0=\max(0,-FCF)$, otherwise a loss component (onerous group); roll-forward: accrete at the locked-in rate, adjust for future service,
release by coverage units. Measurement models GMM/PAA/VFA are configured per group — **calculation support only**: accounting policy, grouping,
judgements and controls remain the insurer's responsibility.

```python
import numpy as np
from quflow_actuarial import ifrs17, projection
from quflow_actuarial.finmath import YieldCurve
from quflow_actuarial.life import LifeTable, GompertzMakeham
lt = LifeTable.from_law(GompertzMakeham()); yc = YieldCurve([1, 10], [0.09, 0.11])
cf = projection.project(projection.ModelPoint("G1", 40, 10, 1_000_000, 6000, 1000), projection.Basis(lt, [0.1, 0.08, 0.05], 300, 0.05, [0.25, 0.05]))
pv = projection.present_values(cf, yc)
ra = ifrs17.ra_cost_of_capital(0.5 * cf["claims"], 0.06, yc)
ir = ifrs17.initial_recognition(pv["bel"], ra)
rows = ifrs17.csm_roll_forward(ir.csm, 0.08, cf["inforce"][:-1])
print(f"BEL {pv['bel']:,.0f} | RA {ra:,.0f} | FCF {ir.fulfilment_cash_flows:,.0f} | CSM {ir.csm:,.0f} | onerous {ir.onerous}")
print("first releases:", [round(r.release) for r in rows[:4]], "| closing after 10y:", round(rows[-1].closing, 6))
```

*Verified output (executed when this document was built):*

```text
BEL -14,732,354 | RA 347,036 | FCF -14,385,317 | CSM 14,385,317 | onerous False
first releases: [2098483, 2035803, 2018597, 2066480] | closing after 10y: 0.0
```

Labs 451–750 (Domains 10–15) build every engine of this part from scratch and cross-check it.

---

# Part III — K.3 Claims Optimization SDK

K.3 is the **operational decision layer** beside an existing claims system (Guidewire ClaimCenter, Duck Creek Claims, Snapsheet or an in-house
core). It decides *order, assignment, timing and capacity* — never coverage, liability or fraud. It consumes K.2 volume/severity estimates, K.1
catastrophe event volumes and K.4 referrals through defined interfaces.

## 31. Claims Prioritisation and Triage

### 31.1 Score, classes and rules

Components in [0,1]: urgency $U$, SLA pressure $S=\text{clip}(1-\text{remaining}/H)$, complexity $C=(c-1)/4$, inactivity $D$, escalation $E$;
$P=w_uU+w_sS+w_cC+w_dD+w_eE$ with $w\ge0$, $\sum w=1$. Classes by thresholds; **rules before scores**: safety ⇒ critical; statutory clock ≤ 2 days ⇒
≥ urgent. Modes: weighted (trade-offs) or lexicographic (strict hierarchy). Weights can be elicited with AHP (principal eigenvector, consistency
ratio < 0.1).

### 31.2 Guardrails as property tests

Monotonicity ($\partial P/\partial c\ge0$: complex or expensive claims are never deprioritised), fraud-referral neutrality, weight validation,
no `deny/reject/decline/fraudulent` outputs anywhere in K.3.

```python
from quflow_claims import Claim, prioritisation as pr
claims = [Claim("C1", urgency=0.2, sla_due=8, last_activity=-1, complexity=1), Claim("C2", urgency=0.9, sla_due=2, last_activity=-5, complexity=4),
          Claim("C3", safety_flag=True), Claim("C4", statutory_deadline=True, sla_due=1.0, urgency=0.0, last_activity=0.0),
          Claim("C5", urgency=0.4, sla_due=5, last_activity=-12, complexity=3, fraud_referral=True)]
for r in pr.prioritise(claims, pr.PriorityPolicy()):
    print(f"#{r.rank} {r.claim_id} {r.priority_class:8s} {r.score:.3f} | {r.reasons[0]}")
print("monotone for all:", all(pr.monotonicity_check(c, pr.PriorityPolicy()) for c in claims))
w = pr.ahp_weights([[1, 1, 4, 2, 3], [1, 1, 4, 2, 3], [1/4, 1/4, 1, 1/2, 3/4], [1/2, 1/2, 2, 1, 1.5], [1/3, 1/3, 4/3, 2/3, 1]])
print("AHP weights", [round(float(x), 3) for x in w["weights"]], "CR", round(w["consistency_ratio"], 4))
```

*Verified output (executed when this document was built):*

```text
#1 C3 critical 1.000 | RULE: safety/emergency → critical
#2 C2 urgent   0.684 | urgency=0.90×0.35
#3 C4 urgent   0.270 | RULE: statutory clock ≤ 2 days → at least urgent
#4 C5 high     0.469 | urgency=0.40×0.35
#5 C1 low      0.141 | urgency=0.20×0.35
monotone for all: True
AHP weights [0.324, 0.324, 0.081, 0.162, 0.108] CR 0.0
```

## 32. Assignment of Claims (and Underwriting Referrals, and Investigations)

### 32.1 Eligibility, then optimisation

Hard eligibility: available ∧ skills ⊆ ∧ certifications valid on the date ∧ region ∧ authority ≥ reserve (or sum insured) ∧ no conflict ∧ capacity.
Ineligible pairs get infinite cost. Then
$$\min\sum_{ij}c_{ij}x_{ij}\quad\text{s.t.}\ \sum_jx_{ij}\le1,\ \sum_ix_{ij}\le k_j,$$
solved exactly by the Hungarian algorithm on slot-expanded columns (workload cost rising per slot), with an hours-capacity repair and re-insertion
pass (status downgraded to `feasible_repaired` when used) and an independent verifier. A greedy baseline quantifies the value of optimisation.
The same engine routes **underwriting referrals** (authority bands × specialisms) and **fraud investigations** (Chapter 43).

```python
from datetime import date
import numpy as np
from quflow_claims import Claim, Resource, assignment as asg
g = np.random.default_rng(2)
claims = [Claim(f"C{i}", region=["Nairobi", "Mombasa"][i % 2], effort_hours=float(g.integers(2, 7)), required_skills=("motor",),
                reserve_estimate=float(g.lognormal(12, 0.8)), lat=-1.29 + g.normal(0, .1), lon=36.82 + g.normal(0, .1)) for i in range(16)]
res = [Resource(f"A{j}", skills={"motor"}, regions={"Nairobi", "Mombasa"} if j < 3 else {"Nairobi"}, capacity_hours=20,
                authority_limit=[2e5, 1e6, 5e6][j % 3], lat=-1.29 + g.normal(0, .1), lon=36.82 + g.normal(0, .1)) for j in range(5)]
on = date(2026, 11, 19)
s, gr = asg.optimise_assignment(claims, res, on), asg.greedy_assignment(claims, res, on)
print(f"optimal {s.status}: {len(s.assignments)} assigned, cost {s.objective_value:.3f} | greedy: {len(gr.assignments)} assigned, cost {gr.objective_value:.3f}")
print("violations:", asg.verify_assignment(s, claims, res, on), "| example:", next(iter(s.explanations.values())))
print("unassigned reasons:", {k: v[:1] for k, v in list(s.unassigned.items())[:2]})
```

*Verified output (executed when this document was built):*

```text
optimal optimal: 16 assigned, cost 14.740 | greedy: 16 assigned, cost 18.381
violations: [] | example: A4: eligible (skills ['motor'], region Nairobi, authority 1,000,000); slot 1; cost 0.886
unassigned reasons: {}
```

## 33. Workload Balancing

Workload is remaining effort (optionally weighted by deadline pressure), not claim count. Minimise peak utilisation by moving **unlocked**
items (continuity locks) under a move limit; every move must reduce the peak. For identical teams, LPT gives ≤ 4/3 of optimal and the bound
$\max(\max p,\sum p/m)$ certifies it. Recommendations need supervisor approval; active claims are never silently reassigned.

## 34. Inspection Scheduling and Routing

VRP with time windows: regret-2 insertion (waiting allowed, skills, shift end), then 2-opt and relocate accepting only feasible improvements;
unschedulable visits returned with reasons; a verifier re-simulates every route. Travel times are **estimates** (great-circle × circuity ÷ speed)
unless a routing-engine matrix (OSRM, GraphHopper, HERE, Google) is supplied — the schedule says which basis it used. Mobile field workflows
should show assessors only what the task needs (data minimisation) and tolerate intermittent connectivity.

```python
import numpy as np
from quflow_claims import Assessor, Inspection, scheduling as sc
g = np.random.default_rng(4)
ins = [Inspection(f"I{i:02d}", f"C{i}", -1.29 + g.normal(0, .06), 36.82 + g.normal(0, .06), 45, (s, s + 180), ("fire",) if i < 2 else ())
       for i, s in enumerate(g.choice([0, 120, 240], 10))]
ass = [Assessor("S0", -1.29, 36.82, skills={"fire"}, speed_kmh=25), Assessor("S1", -1.27, 36.85, speed_kmh=25)]
s0, s1 = sc.schedule_inspections(ins, ass, improve=False), sc.schedule_inspections(ins, ass)
for k, r in s1.routes.items():
    print(k, " -> ".join(f"{i}@{s1.appointments[i][1]:.0f}m" for i in r))
print(f"travel {s0.total_travel_min:.1f} -> {s1.total_travel_min:.1f} min | feasible {s1.feasible} | {s1.travel_basis} | unscheduled {s1.unscheduled}")
```

*Verified output (executed when this document was built):*

```text
S0 I07@24m -> I00@240m -> I06@310m -> I05@397m
S1 I03@120m -> I09@209m -> I08@281m -> I02@346m
travel 297.9 -> 297.9 min | feasible True | ESTIMATE: great-circle × 1.35 circuity ÷ speed | unscheduled {'I01': 'no feasible slot within time window / shift', 'I04': 'no feasible slot within time window / shift'}
```

## 35. Workflow Engineering and Process Mining

Workflows are DAGs; CPM gives ES/EF/LS/LF and float — only critical-path improvements shorten cycle time; parallelisable pairs are redesign
candidates. Discrete-event simulation (Poisson arrivals, gamma service, multi-server stages) is validated against M/M/c theory before being trusted
for what-if analysis (team sizes, approval thresholds, volumes). **Process mining** on event logs exported from the claims system: directly-follows
graph, variants, transition waits ranked into bottlenecks, rework counts, conformance fitness against the designed process.

```python
from quflow_claims import workflow as wf, process_mining as pm
g = (wf.WorkflowGraph("property").add(wf.Task("notify", 0)).add(wf.Task("ack", 1), ["notify"]).add(wf.Task("site visit", 5), ["ack"])
     .add(wf.Task("report", 7), ["site visit"]).add(wf.Task("documents", 6), ["ack"]).add(wf.Task("approval", 2), ["report", "documents"]))
cp = g.critical_path()
print("critical path:", " -> ".join(cp["critical"]), f"({cp['duration']} days) | float:", {k: v for k, v in cp["slack"].items() if v})
sim = wf.simulate_line(0.8, [("review", 1.0, 1), ("approval", 0.5, 2)], 30_000, 1)
print("DES waits", {k: round(v, 3) for k, v in sim["stage_wait"].items()}, "| M/M/1 Wq", round(wf.mm_c_metrics(0.8, 1.0, 1)["Wq"], 3))
log = pm.synthetic_log(300, seed=3, rework_prob=0.25)
print("bottlenecks:", [(k, round(v)) for k, v in pm.bottlenecks(log, 2)], "| rework:", pm.rework(log))
```

*Verified output (executed when this document was built):*

```text
critical path: notify -> ack -> site visit -> report -> approval (15.0 days) | float: {'documents': 6.0}
DES waits {'review': 4.279, 'approval': 0.02} | M/M/1 Wq 4.0
bottlenecks: [(('request_documents', 'documents_received'), 1190), (('documents_received', 'assessment'), 597)] | rework: {'request_documents': 81, 'documents_received': 81}
```

## 36. SLA and Regulatory Clocks

Rules are configuration: jurisdiction, source, **kind (statutory vs internal)**, trigger event, milestone, duration, business/calendar days,
permitted pause reasons, version, validator and review date. Due dates use tenant holiday calendars; only permitted pauses extend clocks; each
clock carries an explanation. **Kenya**: the Insurance Act (Cap. 487) s.203 and the Insurance (Claims Management) Guidelines, 2022 describe
acknowledgement, documentation, decision and payment steps. QUFlow ships `KE_TEMPLATE` listing those clock *types* with durations deliberately
empty — statutory rules cannot run until filled in and validated by qualified Kenyan legal/compliance professionals, and the product is never
advertised as automatically compliant. Single-server sequencing theory (EDD minimises maximum lateness, WSPT minimises Σ wC, Moore–Hodgson
minimises late jobs) orders an adjuster's day; breach probabilities are predictions with uncertainty.

```python
from datetime import date
from dataclasses import replace
from quflow_claims import sla
rule = sla.SLARule("ACK-INT", "KE", "internal standard v3", "internal", "claim.notified", "acknowledge", 3, pause_allowed_on=("awaiting_customer",))
c = sla.compute_clock(rule, date(2026, 12, 23), date(2026, 12, 30), holidays={date(2026, 12, 25), date(2026, 12, 26)})
print(c.due, c.status, "|", c.explanation)
try:
    sla.compute_clock(sla.KE_TEMPLATE[2], date(2026, 12, 1), date(2026, 12, 2))
except ValueError as e:
    print("refused:", e)
print("Moore–Hodgson:", sla.moore_hodgson([("a", 2, 3), ("b", 3, 4), ("c", 2, 5), ("d", 4, 6)]))
```

*Verified output (executed when this document was built):*

```text
2026-12-29 breach | internal clock 'acknowledge' (internal standard v3, v1.0) triggered by claim.notified on 2026-12-23; 3 business days + 0 paused → due 2026-12-29
refused: rule KE-DECISION is not usable: duration missing or statutory rule not validated
Moore–Hodgson: {'on_time': ['a', 'c'], 'late': ['b', 'd']}
```

## 37. Service Providers

Filters (approved, certified, region, capacity, conflicts, quality floor) then a normalised multi-criteria score; price-only selection is refused;
provider performance is compared on **case-mix-adjusted** O/E ratios so specialists in hard work are not penalised.

## 38. Capacity, Staffing and Catastrophe Surge

Holt–Winters forecasts of claim **volume** (predictions with intervals; validated on a hold-out against seasonal-naïve), backlog
$B_{t+1}=\max(0,B_t+A_t-K_t)$, Little's law $L=\lambda W$, Erlang C staffing for a service level. After an event, the surge LP deploys
assessor-days from own regions, temporary pools and outsourcers at minimum cost with a penalised unmet-demand variable so shortfalls are visible.

```python
from quflow_claims import capacity as cap
print("Erlang C:", cap.erlang_c_staff(30, 0.25, 5 / 60, 0.8))
plan = cap.surge_deployment({"Mombasa": 150, "Kilifi": 80}, {"Mombasa": 40, "Kilifi": 10}, {"Nairobi staff": 50, "temp pool": 40, "outsourced": 60},
                            {"Nairobi staff": {"Mombasa": 3, "Kilifi": 3.5}, "temp pool": {"Mombasa": 2, "Kilifi": 2.2}, "outsourced": {"Mombasa": 4, "Kilifi": 4}})
print("\n".join(plan.explanation), f"\ncost {plan.cost:.1f} | unmet {plan.unmet}")
```

*Verified output (executed when this document was built):*

```text
Erlang C: {'staff': 10, 'service_level': 0.8667473216756194, 'p_wait': 0.3066112002212967, 'occupancy': 0.75}
Mombasa: deploy 50.0 assessor-days from Nairobi staff
Mombasa: deploy 40.0 assessor-days from temp pool
Kilifi: deploy 60.0 assessor-days from outsourced
Mombasa: UNMET 20.0 assessor-days — capacity insufficient; escalate
Kilifi: UNMET 10.0 assessor-days — capacity insufficient; escalate 
cost 470.0 | unmet {'Mombasa': 20.0, 'Kilifi': 10.0}
```

## 39. Settlement Readiness and Decision Governance

Readiness checks operational prerequisites only (documents, assessment, approvals, payee verification, payment instructions); approval routing
follows a configured authority matrix (+ specialist review, + committee above the top band). `DecisionLog` enforces
*suggested → approved/overridden (with reason) → executed*, audits every transition and reports the override rate as a monitoring KPI.

```python
from quflow_claims import settlement as st
from quflow_claims.governance import DecisionLog
print(st.readiness("C9", {"documents_received": True, "assessment_completed": True}))
print(st.approval_route(2_500_000, [st.AuthorityBand(1e5, ("handler",)), st.AuthorityBand(1e6, ("team_lead",)), st.AuthorityBand(5e6, ("manager",))], specialist_review=True))
log = DecisionLog(); log.suggest("D1", "assignment", {"C9": "A2"}, {"policy": "v1"}, "cheapest eligible")
log.override("D1", "supervisor", {"C9": "A4"}, "claimant prefers Kiswahili-speaking adjuster"); log.execute("D1")
print("override rate", log.override_rate(), "| ledger ok", log.ledger.verify())
```

*Verified output (executed when this document was built):*

```text
Readiness(claim_id='C9', ready=False, missing=['approvals_recorded', 'payee_verified', 'payment_instructions_validated'], next_actions=["complete 'approvals_recorded'", "complete 'payee_verified'", "complete 'payment_instructions_validated'"])
['specialist_reviewer', 'manager']
override rate 1.0 | ledger ok True
```

## 40. Operations Analytics and Service Fairness

KPIs with explicit definitions (actual vs expected vs internal SLA vs statutory vs customer waiting time): time to assignment, median/p90 cycle
time, SLA adherence, reopen rate, backlog. Segment outcomes (region, product, channel; protected attributes only where lawfully monitored) and
report disparity ratios; investigate drivers (capacity, provider coverage, case mix) before acting. Value claims ("faster settlement", "lower cost")
require before-and-after pilot evidence with attention to causation. Labs 751–950 (Domains 16–19).

---

# Part IV — K.4 Fraud Analytics (Foundation) and Quantum-Optional Research

## 41. Fraud Signals

**Principle**: K.4 produces *referrals for human review* — `refer_for_review` or `no_referral` — with reasons. It never labels a person as
fraudulent, never denies or delays a legitimate claim by itself, and its referrals do not lower service priority in K.3.

Signals: robust z-scores $z=0.6745(x-\tilde x)/\text{MAD}$ within **peer groups**; Benford first-digit χ² tests (a data-pattern signal,
easily triggered innocently by tariffs or thresholds); velocity rules (too many claims per entity in a sliding window); and an **isolation forest**
— random partitioning trees whose average isolation depth gives $s(x)=2^{-E[h(x)]/c(\psi)}$, $c(\psi)=2H(\psi-1)-2(\psi-1)/\psi$.

```python
import numpy as np
from quflow_fraud import signals as sg, IsolationForest
g = np.random.default_rng(0)
amt = g.lognormal(10, 0.4, 2000); grp = np.array([f"G{x}" for x in g.integers(0, 4, 2000)]); amt[:20] *= 5
flag = sg.peer_group_outliers(amt, grp)
print(f"peer-group flags {len(flag)} (planted caught {len(set(flag) & set(range(20)))}/20)")
print("Benford on lognormal amounts p =", round(sg.benford_test(g.lognormal(9, 2, 5000))["p_value"], 3),
      "| on narrow-range amounts p =", f"{sg.benford_test(g.uniform(1000, 9999, 5000))['p_value']:.1e}")
X = g.normal(0, 1, (1500, 4)); X[:15, :2] += 4
s = IsolationForest(100, 256, seed=0).fit(X).score(X)
print("isolation score planted vs others:", round(float(s[:15].mean()), 3), round(float(s[15:].mean()), 3))
refs = sg.combine_signals(["C1", "C2"], {"iforest": [0.8, 0.3], "network": [0.9, 0.1]}, {"iforest": 0.5, "network": 0.5}, 0.6)
print([(r.claim_id, r.label, r.reasons) for r in refs], "|", refs[0].note)
```

*Verified output (executed when this document was built):*

```text
peer-group flags 47 (planted caught 19/20)
Benford on lognormal amounts p = 0.49 | on narrow-range amounts p = 0.0e+00
isolation score planted vs others: 0.667 0.437
[('C1', 'refer_for_review', ['iforest=0.80', 'network=0.90']), ('C2', 'no_referral', [])] | Signal for human review only — not a finding of fraud and not a claim decision.
```

## 42. Networks and Entity Resolution

Claims sharing phones, bank accounts, addresses, repairers or witnesses form a graph; union-find components reveal clusters; ring metrics
(size, density $2|E|/(n(n-1))$, number of attribute types) prioritise them; very common values are suppressed above a group-size cap to avoid
false hubs (a large garage is not a ring). Entity resolution clusters near-duplicate names with Jaro–Winkler similarity inside blocks;
matches are candidates investigators can correct.

```python
from quflow_fraud import network as nw
recs = [{"claim_id": "A", "phone": "0711", "bank": "B1"}, {"claim_id": "B", "phone": "0711", "bank": "B2"},
        {"claim_id": "C", "phone": "0722", "bank": "B2"}, {"claim_id": "D", "phone": "0733", "bank": "B3"}]
E = nw.shared_attribute_edges(recs, ["phone", "bank"])
comps = nw.components([r["claim_id"] for r in recs], E)
print(comps, nw.ring_metrics(comps[0], E))
print("JW(MARTHA, MARHTA) =", round(nw.jaro_winkler("MARTHA", "MARHTA"), 4),
      "| clusters:", nw.resolve_entities({"1": "Wanjiku Kamau", "2": "Wanjku Kamau", "3": "Otieno Odhiambo"}))
```

*Verified output (executed when this document was built):*

```text
[{'C', 'A', 'B'}, {'D'}] {'size': 3, 'edges': 2, 'density': 0.6666666666666666, 'attribute_types': 2, 'by_attribute': {'phone': 1, 'bank': 1}}
JW(MARTHA, MARHTA) = 0.9611 | clusters: [{'1', '2'}]
```

## 43. Evaluation, Capacity and Fairness

Evaluate at **investigator capacity**: precision@k, recall@k, average precision, ROC-AUC (Mann–Whitney with ties); state that labels exist only
for previously investigated claims (selection bias). Choose referrals with a 0/1 knapsack on expected value vs review hours (exact DP), monitor
referral-rate disparity across groups, and route selected cases to investigators through the K.3 assignment engine.

```python
import numpy as np
from quflow_fraud import evaluation as ev
s = np.array([.9, .8, .75, .6, .4, .3, .2, .1]); y = np.array([1, 0, 1, 1, 0, 0, 0, 0])
print("AUC", round(ev.roc_auc(s, y), 3), "| AP", round(ev.average_precision(s, y), 3), "| P@3", ev.precision_recall_at_k(s, y, 3))
print(ev.select_referrals([120, 80, 60, 40, 30], [6, 4, 3, 2, 2], 9))
print(ev.referral_rate_disparity([1, 0, 0, 1, 1, 0, 0, 0], ["N", "N", "N", "N", "R", "R", "R", "R"]))
```

*Verified output (executed when this document was built):*

```text
AUC 0.867 | AP 0.806 | P@3 {'k': 3, 'precision': 0.6666666666666666, 'recall': 0.6666666666666666, 'lift': 1.7777777777777777}
{'selected': [0, 2], 'value': 180.0, 'hours_used': 9, 'status': 'optimal'}
{'rates': {'N': 0.5, 'R': 0.25}, 'ratio': 2.0}
```

## 44. Quantum-Optional Research (and How to Report It Honestly)

### 44.1 Where QUBO formulations fit

Combinatorial subproblems — segment/layer **selection under a budget**, assignment variants, scenario subset selection — can be written as
QUBOs: minimise $z^\top Qz$ with $Q=\lambda\Sigma-\text{diag}(\mu)+Pcc^\top-2PB\,\text{diag}(c)$ and offset $PB^2$; a penalty
$P>\sum|\mu|+\lambda\sum|\Sigma|$ makes every infeasible solution worse than every feasible one. The Ising map $z=(1-s)/2$ gives fields and
couplings for annealers or QAOA. VaR/TVaR, reserving and catastrophe models are **not** forced into quantum algorithms for branding.

### 44.2 Research protocol

Define the insurance problem and its classical formulation; build a strong classical baseline (exact for small $n$; MILP/heuristics for large);
use realistic sizes; include encoding, data preparation and execution overhead; measure solution quality, runtime, resources and scalability;
make it reproducible; evaluate commercial relevance; **claim no advantage without a fair, reproducible end-to-end benchmark**; never feed
quantum outputs into regulated workflows without validation and governance. Amplitude-estimation Monte Carlo is a legitimate research topic —
but state preparation, oracle construction, circuit depth and noise determine end-to-end cost, and current hardware does not beat classical Monte
Carlo on the problems in this course.

```python
import numpy as np
from quflow_insurance.research import qubo
g = np.random.default_rng(1)
n = 10; mu = g.uniform(1, 5, n); A = g.normal(size=(n, n)); Sig = A @ A.T / n
b = qubo.benchmark(mu, Sig, 1.0, np.ones(n), 4, seed=1)
print({k: (round(v, 4) if isinstance(v, float) else v) for k, v in b.items() if k not in ("exact_solution", "heuristic_solution")})
```

*Verified output (executed when this document was built):*

```text
{'n_variables': 10, 'exact_energy': -15.2675, 'heuristic_energy': -11.2922, 'heuristic_feasible': True, 'gap': 3.9753, 'runtime_exact_s': 0.0057, 'runtime_heuristic_s': 0.1367, 'claim': 'no quantum advantage claimed; classical exact baseline reported'}
```

Labs 951–1000 (Domain 20) build these components from scratch.

---

# Part V — Building the Product: Market, Regulation, Adaptation, Commercial Model, Roadmap and Validation

## 45. Market and Competitive Landscape (research framing)

This chapter gives the **structure** for competitive research, not conclusions. Public product descriptions are marketing; capabilities must be
verified from technical documentation, APIs, case studies and pilots before they appear in a positioning document. Mark every cell
*verified (source, date)*, *vendor claim* or *unknown*.

| Segment | Representative vendors to research | What they are known for (to verify) | Relationship to QUFlow |
|---|---|---|---|
| Catastrophe & exposure modelling | Moody's RMS, Verisk (incl. Touchstone, former AIR), Karen Clark & Company, CoreLogic/Cotality, JBA, Fathom, Reask, ICEYE, ZestyAI, Cape Analytics | hazard, vulnerability and financial loss models; event sets; exposure analytics | **integrate** via adapters; never redistribute proprietary data or algorithms |
| Enterprise risk & capital | WTW Igloo/RiskAgility, Aon PathWise, FIS (Prophet, Insurance Risk Suite), SS&C Algorithmics, SAS, Milliman (Integrate, MG-ALFA, Mind), Moody's insurance solutions, Swiss Re analytics, Guy Carpenter, Gallagher Re | economic capital, ALM, actuarial projection, stochastic modelling, governance | compete on developer access, interoperability, transparency; integrate where customers already license them |
| Core insurance platforms | Guidewire, Sapiens, Duck Creek, Insurity, Fadata, EIS, Majesco, Socotra | policy, billing, claims administration, workflow | **adjacent** — sources of data and targets for K.3 recommendations; not direct competitors |
| Claims & fraud specialists | Snapsheet, Five Sigma, Hi Marley, Shift Technology, FINEOS, Origami Risk | digital claims workflow, communications, fraud detection | K.3/K.4 differentiate on optimisation, constraints, explainability and APIs |
| Reinsurance placement | Supercede, Tremor, Whitespace | placement, market access, contract workflow | analytics ends where placement begins; integrate outputs |
| Optimisation & workflow | Google OR-Tools, HiGHS, Gurobi, CPLEX, FICO Xpress, Timefold, Camunda, Temporal, Celonis | solvers, workflow engines, process mining | integrate behind QUFlow's solver and event abstractions |
| Open source | NumPy, SciPy, pandas, Polars, DuckDB, statsmodels, scikit-learn, PyMC, Stan, NumPyro, JAX, chainladder-python, R ChainLadder/actuar/lifecontingencies/StMoMo, lifelib, modelx, Oasis LMF, GeoPandas, PostGIS | building blocks and reference implementations | integrate after licence, maintenance and security review; use as validation references |

Evaluation dimensions for every vendor: portfolio management, exposure management, catastrophe modelling, risk aggregation, capital modelling,
stress testing, reinsurance, optimisation, geospatial, APIs/SDKs, data infrastructure, explainability, governance, deployment (SaaS/private/on-prem),
target segment, commercial model, documented limitations, **verifiable** differentiation. A 2025 Milliman market-practice survey (cited in the
product brief) reports continued use of Prophet and Excel alongside growing Python and R use in life modelling — a signal of demand for
programmable, interoperable tooling, not proof of willingness to pay.

### 45.1 Where Zuntenium can credibly compete

Developer-first APIs/SDKs/CLI; one interoperable data model across risk, actuarial, claims and fraud; transparent, reproducible calculations with
evidence classes; governance built in; NumPy-only core suitable for cost-conscious and low-bandwidth deployments; explicit support for thin-data
emerging-market portfolios; vendor-neutral model adapters. **Not** credible without evidence: better hazard science than specialist cat modellers,
lower prices as a durable moat, "faster" or "cheaper" outcomes before measured pilots, quantum advantage.

## 46. Build, Integrate or Extend

| Capability | Strategy | Rationale |
|---|---|---|
| Insurance ontology, exposure data model, normalisation, aggregation, concentration, appetite, scenario management | BUILD | core differentiation; no off-the-shelf equivalent with this governance |
| Portfolio risk orchestration, reinsurance financial terms, capital allocation workflows, optimisation domain logic | BUILD | domain logic; solvers integrated underneath |
| Model governance, audit, events, APIs, SDKs, CLI, Studio | BUILD | product experience and control plane |
| Statistical, numerical, geospatial libraries | INTEGRATE | mature; licences permissive (verify each) |
| Actuarial engines (reserving, life) | INTEGRATE / EXTEND | validate against chainladder-python, R ChainLadder, lifelib; extend with governance and APIs |
| Catastrophe models, hazard & climate datasets, reinsurance market data | INTEGRATE | proprietary science and licences; never rebuild without data, expertise and a defensible reason |
| LP/MILP/CP solvers, routing engines, workflow orchestration, monitoring | INTEGRATE | HiGHS/OR-Tools/OSRM/Temporal/OpenTelemetry behind abstractions |
| Quantum frameworks | EXPERIMENT | research adapters only (Qiskit, PennyLane, Cirq, Braket, D-Wave Ocean) |

Challenge each decision on technical maturity, licensing, model validity, cost, integration complexity, customer demand, maintenance,
performance and data ownership. The reference implementation in this course deliberately re-implements small classical solvers in NumPy so
every lab runs anywhere; production can swap in HiGHS/OR-Tools behind the same result contracts.

## 47. Regulatory and Professional Context (research, not legal advice)

| Area | Frameworks to research | How QUFlow supports (without claiming compliance) |
|---|---|---|
| Supervision & ERM | IAIS Insurance Core Principles (incl. ICP 16 ERM, ORSA), IAIS ComFrame, Insurance Capital Standard where applicable | appetite limits, stress/reverse stress, model governance evidence, reproducible runs |
| Capital | Solvency II standard formula/internal models; NAIC RBC and ORSA (US); local risk-based capital regimes | configurable aggregation structures, scenario capital, allocation — the regime itself configured and validated per jurisdiction |
| Accounting | IFRS 17 (GMM, PAA, VFA) | cash flows, discounting, RA methods, CSM mechanics, lineage — the insurer owns policies and judgements |
| Actuarial practice | IAA guidance, local actuarial standards and professional bodies | documentation, validation workflow, limitations registers |
| Kenya | Insurance Act (Cap. 487) incl. s.203 claims settlement; Insurance Regulatory Authority guidelines incl. Insurance (Claims Management) Guidelines 2022 and risk-based capital requirements; Data Protection Act 2019 and the Office of the Data Protection Commissioner | jurisdiction profiles (statutory clocks, reporting configuration, retention) that are **unusable until validated** by qualified professionals |
| Other African markets | national insurance acts and supervisors; regional reinsurance arrangements; data-protection laws | same profile mechanism; no foreign regime as a universal default |

Rules for the product: no "regulator-approved", "compliant" or "certified" claims; configurable jurisdiction profiles with source, effective date,
version and reviewer; model approval ≠ regulatory approval; privacy by design (minimisation, purpose limitation, pseudonymisation, retention,
deletion, subject-request workflows, extra controls for health data).

## 48. African Market Adaptation

- **Thin data**: credibility (Ch. 20), Bayesian priors, hierarchical pooling across regions/schemes, expert assumptions labelled as such
  (`DataOrigin.EXPERT_ASSUMPTION`), scenario-based analysis and sensitivity tests; never present sparse-data outputs as well-calibrated.
- **Exposure data quality**: informal addresses, centroid geocodes, uncertain insured values — carry `DataQuality`, report low-confidence shares
  and run accumulation sensitivities (Lab 21–30).
- **Microinsurance and mobile distribution**: high lapse, mobile-money payments, monthly premiums — survival models for persistency (Ch. 25),
  Poisson–gamma credibility for small groups.
- **Agriculture and climate**: crop/livestock exposure, weather-index products and basis risk, drought and flood accumulation; keep weather
  observations, forecasts, climate projections and hypothetical stress scenarios separate.
- **Macro**: multi-currency books, FX depreciation and inflation volatility (stress tests Ch. 11), USD-linked reinsurance costs.
- **Operations**: limited assessors, rural travel, intermittent connectivity — routing with honest travel estimates, offline-capable field
  workflows, surge planning with visible shortfalls.
- **Cost-conscious deployment**: NumPy-only core, batch processing, shared cloud or private deployment, spreadsheet onboarding.

## 49. Commercial Model (to be validated by customer discovery)

| Package | Target | Contents |
|---|---|---|
| Developer & Research | developers, students, universities | SDKs, local execution, sample data, sandbox APIs, this curriculum |
| Professional | consultants, insurtechs, small insurers | multiple portfolios, aggregation, risk metrics, reserving/pricing engines, standard reports |
| Business | mid-size insurers, brokers, TPAs | reinsurance, capital, appetite monitoring, claims assignment & scheduling, model registry, team workflows |
| Enterprise | large insurers, reinsurers, pension institutions | private deployment, SSO, advanced governance, integrations, distributed simulation, support |
| Usage components | all | exposure records, simulation runs, scenario executions, optimisation jobs, API calls, external model executions |

Model infrastructure and support costs **before** pricing; make heavy simulation costs predictable (quotas, pre-agreed compute budgets); measure
value (time to reproduce results, manual reconciliation removed, time to assign/inspect, SLA adherence) in pilots with before/after designs and
honest attribution — no promised percentages before validated deployments.

## 50. MVP and Roadmap

| Phase | K.1 | K.2 | K.3 | Exit criterion |
|---|---|---|---|---|
| 1 Foundation | tenancy, portfolios, ingestion, validation, normalisation, geographic aggregation, basic concentration, SDK/REST/sandbox | distributions, financial maths, numerics, data contracts, run metadata | ontology, prioritisation, basic assignment, audit | import data, validate, aggregate, reproduce outputs |
| 2 Analytics | VaR/TVaR, dependency, diversification, scenarios, reporting, model versioning | experience studies, GLMs, credibility, triangles, deterministic & stochastic reserving | workload balancing, overrides, recommendation history | results match reference implementations (RAA etc.) |
| 3 Transfer & capital | reinsurance programmes, layers, gross→net, capital allocation, appetite | life, health, behaviour models | inspection scheduling, routing, providers, field workflows | gross/net reconciles; feasible schedules |
| 4 Catastrophe & simulation | geospatial accumulation, vendor adapters, ELT/YLT, EP curves | Monte Carlo infrastructure, aggregate loss, variance reduction, ESG, projections | workflow engine, SLA clocks, process mining | validated EP metrics; documented convergence |
| 5 Optimisation & enterprise | portfolio/reinsurance/capital optimisation, reverse stress, monitoring, private deployment | Studio, registry, approvals, IFRS 17 interfaces | capacity, catastrophe surge, Studio, integrations | governed recommendations in a pilot beside an existing core system |
| 6 Research | QUBO/hybrid research adapters with exact baselines | nested simulation, proxies, GPU/distributed where measured | stochastic/robust optimisation | benchmarks reproducible; no unearned claims |

## 51. Validation and Testing Strategy

1. **Mathematical**: reference values (RAA chain ladder 52,135; Mack S.E. 26,909), identities ($A=1-d\ddot a$, prospective = retrospective,
   Panjer = FFT, Euler full allocation, gross = net + ceded), limiting cases, edge cases (zero claims, extreme severities, exhausted limits,
   multiple reinstatements, currency and period mismatches, numerical instability).
2. **Statistical**: parameter recovery on synthetic data with known truth, goodness of fit, CI coverage studies, out-of-sample checks.
3. **Simulation**: seed reproducibility (bitwise), convergence tables, Monte Carlo standard errors, variance-reduction validation, parallel stream independence.
4. **Optimisation**: brute-force optimality on small instances, independent feasibility verifiers, solver status and gap reporting, infeasibility surfaced.
5. **Governance & security**: tenant isolation, role permissions, override/approval flows, signature verification and replay windows, ledger tamper detection, export controls.
6. **Performance**: runtime and memory on small/medium/large portfolios; measured, not assumed, gains from GPU/distributed execution.

The SDK test-suite (53 tests) and the 1,000 executed labs are the first two layers of this strategy; independent actuarial validation and pilots
are the next — and are required before any "validated" claim.

## 52. Technical Risk Register (excerpt)

| Risk | Impact | Mitigation |
|---|---|---|
| Zero-filled missing exposure | understated accumulations/PML | `None` semantics, missing counters, data-quality KPIs |
| Wrong FX direction or stale rates | 100× errors | provenance, round-trip tests, staleness checks |
| Unlabelled return periods / VaR conventions | inconsistent PMLs across teams | mandatory basis arguments, convention strings in outputs |
| Dependence mis-specified | understated tail capital | sensitivity tables across copulas; tail-dependence diagnostics |
| Vendor model misuse or redistribution | legal/licence breach | adapters with licence flags, `redistributable=False` default |
| Inuring order errors | wrong net, wrong recoveries | per-contract cessions, reconciliation in every year |
| Unvalidated model promoted | regulatory/financial harm | registry: independent validation, scoped approval, immutable releases |
| Optimiser acts without oversight | customer harm, accountability gaps | suggest/approve/override/execute; override reasons; requires_approval |
| Statutory clocks misconfigured | regulatory breach | unusable until validated; versioned rules; explanations |
| Fraud scores treated as verdicts | unfair treatment | referral-only outputs, disparity monitoring, investigator correction |
| Simulation presented as exact | false precision | evidence classes, standard errors, seeds |
| Quantum hype | reputational risk | exact baselines, protocol, no-advantage default |

## 53. Product Acceptance Criteria (summary)

A risk manager can import a portfolio, see validation issues and unknown-value counts, aggregate and map accumulations, compute VaR/TVaR with
stated conventions and errors, compare dependence assumptions, ingest a vendor ELT, produce OEP/AEP curves, apply a reinsurance programme with
reconciliation, allocate capital with full-allocation checks, optimise segment mix under capital/concentration/appetite constraints, run stress and
reverse stress tests, evaluate appetite and see audited breaches. An actuary can reproduce RAA reference values, fit and compare distributions,
price with GLMs, apply credibility, value life and health benefits, project cash flows and produce IFRS 17 building blocks with lineage. A claims
supervisor can prioritise with explanations, assign with hard constraints, balance workloads, schedule inspections, mine process logs, configure
validated SLA rules, plan surge capacity and approve or override every recommendation with an audit trail. Every number is reproducible from its
fingerprinted inputs, seed and versions.

## 54. Deliverables Index (mapping the product brief to this repository)

| Brief deliverable | Where |
|---|---|
| Domain ontology, data dictionary, exposure spec | Ch. 1–2; `quflow_insurance/exposures.py` |
| Risk measurement, aggregation, dependency specs | Ch. 5–6; `risk.py`, `dependency.py` |
| Catastrophe integration spec | Ch. 7; `catastrophe.py` |
| Reinsurance data model & financial modelling | Ch. 8; `reinsurance.py` |
| Capital analytics & allocation | Ch. 9; `capital.py` |
| Portfolio optimisation, scenario & stress, concentration, appetite | Ch. 4, 10–12; `optimisation.py`, `scenarios.py`, `concentration.py`, `appetite.py` |
| Actuarial engine catalogue (12 engines) | Ch. 15–30; `quflow_actuarial/*` |
| Claims optimisation engines (12 engines) | Ch. 31–40; `quflow_claims/*` |
| Fraud analytics foundation | Ch. 41–43; `quflow_fraud/*` |
| Model governance, security, events, API, SDK, CLI | Ch. 14; `core/*`, `client.py`, `api.py`, `cli.py` |
| Build-vs-integrate, market, regulatory, commercial, roadmap, risk register, acceptance | Ch. 45–53 |
| Testing & benchmarking plan; reference implementation projects | Ch. 51; `quflow-insurance/tests`; Labs 1–1000 |

## 55. Glossary

**AAL** average annual loss · **AEP/OEP** aggregate/occurrence exceedance probability · **A/E** actual-to-expected · **BEL** best-estimate
liability · **BF** Bornhuetter–Ferguson · **CDF** cumulative development factor (reserving) or cumulative distribution function · **CoC** cost of
capital · **CSM** contractual service margin · **CTE** conditional tail expectation · **ELT/YLT** event/year loss table · **EPV** expected present
value · **ES/TVaR** expected shortfall / tail value-at-risk · **Euler allocation** gradient-based capital allocation · **FCF** fulfilment cash
flows · **GLM** generalised linear model · **HHI** Herfindahl–Hirschman index · **IBNR/IBNER** incurred but not (enough) reported · **LEV**
limited expected value · **MAUP** modifiable areal unit problem · **ODP** over-dispersed Poisson · **PML** probable maximum loss · **PSI**
population stability index · **QUBO** quadratic unconstrained binary optimisation · **RA** risk adjustment · **RIP** reinstatement premium ·
**RORAC** return on risk-adjusted capital · **SLA** service-level agreement · **TIV** total insured value · **UDD** uniform distribution of deaths ·
**VaR** value-at-risk · **VRPTW** vehicle routing problem with time windows · **XoL** excess of loss.

## 56. Lab Map (1,000 executed labs)

| Domain | Labs | Code | Product | Topic | Templates |
|---|---|---|---|---|---|
| 1 | 1–50 | `INS-DATA` | K.1 Insurance Risk & Portfolio SDK | Insurance Data Foundation: Exposure Ingestion, Validation & Lineage | Exposure Validator from Scratch; Currency Normalisation to KES with Missing FX Rates; Geocoding Quality & Quality-Weighted Exposure; Multi-Dimensional Exposure Roll-Up by region; Portfolio Versioning & Lineage |
| 2 | 51–100 | `INS-ACC` | K.1 Insurance Risk & Portfolio SDK | Accumulation & Geospatial Exposure Analysis | Great-Circle Distances from Scratch; Grid Accumulation at 0.05° and the Modifiable-Areal-Unit Effect; Worst-Circle Accumulation within 0.5 km; Zone Accumulation vs Zone Limits; Deterministic Event Footprint |
| 3 | 101–150 | `INS-CON` | K.1 Insurance Risk & Portfolio SDK | Risk Concentration & Diversification Intelligence | Herfindahl–Hirschman Index & Effective Number of Segments; Gini, Lorenz Curve & Entropy for homeowners; Concentration Alerts with Movement Since Last Period; Exposure ≠ Expected Loss ≠ Tail Loss; Diversification Benefit vs Dependence |
| 4 | 151–200 | `INS-RSK` | K.1 Insurance Risk & Portfolio SDK | Portfolio Risk Measures, Monte Carlo Error & Dependency Modelling | VaR & TVaR from Scratch with Explicit Quantile Conventions; Monte Carlo Error; VaR Is Not Subadditive; Copula Tail Dependence; Aggregate Risk Under Alternative Dependence Assumptions |
| 5 | 201–250 | `INS-CAT` | K.1 Insurance Risk & Portfolio SDK | Catastrophe Risk Integration: ELT, YLT, OEP/AEP & Vendor Adapters | Event Loss Table from Scratch; Year Loss Tables, OEP & AEP Curves vs the Exact Occurrence Curve; PML Conventions; Secondary Uncertainty; Vendor ELT Adapter |
| 6 | 251–300 | `INS-RE` | K.1 Insurance Risk & Portfolio SDK | Reinsurance & Net Portfolio Risk | Excess-of-Loss Layer 400kxs100k; Proportional Treaties; Catastrophe XoL with 1 Reinstatement; Inuring Programme Gross → Net; Comparing Reinsurance Structures |
| 7 | 301–350 | `INS-CAP` | K.1 Insurance Risk & Portfolio SDK | Capital Modelling & Allocation | Standalone vs Diversified Capital for 2 Lines; Euler; Allocation Methods Compared; Correlation-Matrix Capital Aggregation √; Risk-Adjusted Return by Line |
| 8 | 351–400 | `INS-OPT` | K.1 Insurance Risk & Portfolio SDK | Portfolio Optimisation, Stress & Reverse Stress Testing | Mean–CVaR Portfolio LP from Scratch; Efficient Frontier of Expected Profit vs CVaR; Capital & Concentration Constraints; Stress Testing the Insurer; Reverse Stress Testing |
| 9 | 401–450 | `INS-GOV` | K.1 Insurance Risk & Portfolio SDK | Risk Appetite, Monitoring, ALM, Investment & Model Governance | Risk Appetite Statement Evaluation & Escalation; Early Warning; Asset–Liability Position; Insurance Investment Allocation LP Under Duration Matching; Model Governance & Developer Infrastructure |
| 10 | 451–500 | `ACT-FND` | K.2 Actuarial Simulation SDK | Actuarial Mathematics Foundations: Distributions, MLE, Interest & Numerics | The Exponential Distribution from Scratch; Maximum Likelihood from Scratch; Annuities-Certain & Interest Identities at i = 0.05, n = 10; Yield Curve Construction; Root-Finding & Quadrature |
| 11 | 501–550 | `ACT-PRC` | K.2 Actuarial Simulation SDK | Experience Studies, GLM Pricing, Premium & Risk Segmentation, Credibility | Mortality Experience Study; Poisson Frequency GLM by IRLS from Scratch; Severity GLM, Pure Premium & Risk Segmentation; From Technical Price to Gross Premium, Rate Indication & Segmentation Lift; Credibility for Thin Data |
| 12 | 551–600 | `ACT-RSV` | K.2 Actuarial Simulation SDK | Claims Reserving: Chain Ladder, BF, Cape Cod, Mack & Bootstrap | Chain Ladder from Scratch on the RAA reference triangle; Bornhuetter–Ferguson & Cape Cod; Mack Standard Errors from Scratch on RAA; ODP Bootstrap Reserve Distribution; Reserving Diagnostics |
| 13 | 601–650 | `ACT-LIFE` | K.2 Actuarial Simulation SDK | Life Contingencies, Mortality Modelling, Longevity & Pensions | Life Tables from a Gompertz–Makeham Law; Assurances & Life Annuities by Explicit Summation; Premiums & Reserves; Longevity; Joint Lives, Last Survivor & a Pension Liability on a Yield Curve |
| 14 | 651–700 | `ACT-HLTH` | K.2 Actuarial Simulation SDK | Health & Disability Multi-State Models, Lapse, Persistency & Customer Retention | Healthy–Sick–Dead Transition Probabilities; Disability Income EPV with Age-Dependent Incidence; Kaplan–Meier Lapse Curves with Greenwood Intervals; Customer Retention Drivers with a Cox Model; Persistency Projection & Competing Risks |
| 15 | 701–750 | `ACT-SIM` | K.2 Actuarial Simulation SDK | Aggregate Loss, Monte Carlo & Variance Reduction, Economic Scenarios, IFRS 17 Support | Compound Loss Moments & Monte Carlo with Policy Terms; Panjer Recursion vs FFT vs Monte Carlo; Variance Reduction Shoot-Out for an Excess-of-Loss Expectation; Economic Scenario Generator; IFRS 17 Calculation Support |
| 16 | 751–800 | `CLM-PRI` | K.3 Claims Optimization SDK | Claims Triage, Prioritisation, SLA Clocks & Sequencing | Transparent Priority Scores from Scratch; Safeguards; Weighted vs Lexicographic Queues and AHP-Derived Weights; SLA & Regulatory Clocks with Business Days, Holidays and Pauses; Deadline-Aware Sequencing |
| 17 | 801–850 | `CLM-ASG` | K.3 Claims Optimization SDK | Assignment, Workload Balancing, Underwriting Workflow Support & Decision Governance | Assignment Eligibility Matrix from Scratch; Optimal Assignment; Workload Balancing with Continuity Locks; Underwriting Workflow Support; Human Decision Governance |
| 18 | 851–900 | `CLM-FLD` | K.3 Claims Optimization SDK | Field Operations: Inspection Routing, Providers, Staffing, Forecasting & Catastrophe Surge | Inspection Scheduling & Routing with Time Windows; Service-Provider Allocation with Quality Floors and Case-Mix Adjustment; Contact-Centre & Desk Staffing with Erlang C; Claims Volume Forecasting & Backlog Projection; Catastrophe Surge Response |
| 19 | 901–950 | `CLM-WF` | K.3 Claims Optimization SDK | Workflow Engineering, Process Mining, Settlement Readiness & Operations Analytics | Claims Workflow as a DAG; Discrete-Event Simulation of a Claims Line vs Queueing Theory; Process Mining a Claims Event Log; Settlement Readiness & Approval Routing; Claims Operations KPIs & Service-Fairness Monitoring |
| 20 | 951–1000 | `FRD-QNT` | K.4 Fraud Analytics (foundation) · Research | Fraud Analytics Foundations & Quantum-Optional Research | Robust Anomaly Signals; Isolation Forest from Scratch & Alert Evaluation at Review Capacity; Suspicious-Claim Networks & Entity Resolution; Capacity-Constrained Referral Selection, Fairness Monitoring & Hand-off to Investigators; Quantum-Optional Research |

## 57. References and Further Reading

- Klugman, Panjer & Willmot, *Loss Models: From Data to Decisions* — distributions, aggregate loss, Panjer, credibility.
- Mack, T. (1993), "Distribution-free calculation of the standard error of chain ladder reserve estimates", *ASTIN Bulletin* 23(2).
- England, P. & Verrall, R. (2002), "Stochastic claims reserving in general insurance", *British Actuarial Journal* 8(3).
- Bühlmann, H. & Gisler, A., *A Course in Credibility Theory and its Applications*.
- Dickson, Hardy & Waters, *Actuarial Mathematics for Life Contingent Risks* — life contingencies, multi-state models.
- Lee, R. & Carter, L. (1992), "Modeling and forecasting U.S. mortality", *JASA* 87; Cairns, Blake & Dowd (2006), *Journal of Risk and Insurance* 73.
- McNeil, Frey & Embrechts, *Quantitative Risk Management* — risk measures, copulas, EVT, capital allocation.
- Acerbi, C. & Tasche, D. (2002), "On the coherence of expected shortfall", *Journal of Banking & Finance* 26.
- Tasche, D. (1999/2008), Euler allocation and RORAC compatibility.
- Rockafellar, R.T. & Uryasev, S. (2000), "Optimization of conditional value-at-risk", *Journal of Risk* 2.
- Glasserman, P., *Monte Carlo Methods in Financial Engineering* — variance reduction, QMC.
- Ohlsson & Johansson, *Non-Life Insurance Pricing with Generalized Linear Models*.
- Pinedo, M., *Scheduling: Theory, Algorithms, and Systems*; Toth & Vigo, *Vehicle Routing*; Gross & Harris, *Fundamentals of Queueing Theory*.
- van der Aalst, W., *Process Mining: Data Science in Action*.
- Liu, Ting & Zhou (2008), "Isolation Forest", *ICDM*.
- Lucas, A. (2014), "Ising formulations of many NP problems", *Frontiers in Physics* 2.
- IFRS Foundation, *IFRS 17 Insurance Contracts*; IAIS, *Insurance Core Principles and ComFrame*.
- Kenya: Insurance Act (Cap. 487); Insurance Regulatory Authority, *Insurance (Claims Management) Guidelines, 2022*; Data Protection Act, 2019 —
  consult current official texts and qualified counsel.

---

## Appendix A — Concept Compendium: the Theory Behind All 100 Lab Templates

Each of the 20 lab domains has five concept templates; each template is run in ten variants in the workbook. This appendix collects every
template's question, theory, formulas, verification logic and pitfalls in one place, so the course contains the complete theoretical
foundation of all 1,000 labs. Parameters shown are those of the template's first variant.

### A.1 Domain 1 — Insurance Data Foundation: Exposure Ingestion, Validation & Lineage (K.1 Insurance Risk & Portfolio SDK; Labs 1–50)

Everything in portfolio risk analysis starts with exposure data, and most real-world errors start there too. This domain
builds the exposure data contract from scratch — validation rules that never turn unknowns into zeros, FX normalisation with provenance,
data-quality metadata, multi-dimensional roll-ups with reconciliation identities, and versioned portfolios with fingerprints and tenant
isolation. Every lab cross-checks a from-scratch implementation against `quflow_insurance.exposures` and `InsuranceClient`.

#### A.1.1 Exposure Validator from Scratch: Injected Defects (motor book)

*Concept:* Exposure data contracts, defect taxonomy, missing ≠ zero · *Evidence class:* `exact` · *Labs:* 1–10

**Question.** Before any risk number is produced, which exposure records are unusable, and why?

An exposure record $e = (\text{policy}, \text{location}, TIV, \text{ccy}, t_0, t_1, \phi, \lambda, \dots)$ is *usable*
only if it satisfies a data contract. We distinguish **errors** (record cannot enter calculations) from **warnings**
(record enters, but its uncertainty must be reported):

| Code | Rule | Class |
|---|---|---|
| `MISSING_TIV` | $TIV$ absent | error — **never imputed as 0** |
| `INVALID_COORDINATES` | $\phi \notin [-90,90]$ or $\lambda \notin [-180,180]$ | error |
| `INVALID_PERIOD` | $t_1 \le t_0$ | error |
| `DUPLICATE` | same (policy, location) key seen before | error |

Why "missing ≠ zero" matters: if $k$ of $n$ records have unknown TIV and we set them to 0, the portfolio total
$\sum_i TIV_i$ is biased *downwards* by an unknown amount, and every downstream accumulation, concentration and
PML looks better than reality. Keeping `None` and *counting* the gaps lets the risk report state
"$k$ records ($k/n$ of the book) excluded — exposure understated by an unknown amount".

**Verification principle.** We inject a known number of defects of each type into a synthetic file, implement our own
validator with the standard library only, and require that *both* our validator and `quflow_insurance.exposures.validate`
recover exactly the injected counts.

**How the labs verify it.** Both validators must match the injected truth exactly. The usable-record count is the number of rows with no error-class issue; it, not the raw row count, is the denominator for any portfolio statistic.

**Pitfalls.** (1) Using `float(row['tiv'] or 0)` silently converts blanks to zero — the most common exposure-data bug. (2) Counting duplicates with a set *after* inserting the key double-counts nothing but misses the first copy's identity; record which row it duplicates. (3) Checking latitude only: longitudes outside ±180 are equally invalid.

**Variants:** defect mix 1; defect mix 2; defect mix 3; defect mix 4; defect mix 5; defect mix 6; defect mix 7; defect mix 8; defect mix 9; defect mix 10.

#### A.1.2 Currency Normalisation to KES with Missing FX Rates

*Concept:* Base-currency normalisation, FX provenance, unconverted exposure · *Evidence class:* `exact` · *Labs:* 11–20

**Question.** What is the portfolio's exposure in the reporting currency, and how much of it cannot be converted?

Each record carries $TIV_i$ in currency $c_i$. With FX quotes $r_c$ = units of base per unit of $c$,
$$TIV_i^{base} = TIV_i \cdot r_{c_i}, \qquad r_{base} = 1.$$
If $r_{c_i}$ is unknown the converted value is **undefined**, not zero. The reporting identity is
$$\text{Total}^{base} = \sum_{i: r_{c_i}\ \text{known}} TIV_i\, r_{c_i} \quad\text{plus an explicit count of unconverted records.}$$
FX rates are themselves data with a source and timestamp (e.g. central-bank fixing at valuation date). Using a stale or
wrong-direction rate (KES per USD vs USD per KES) is a 100× error in East African books, so we cross-check direction with
an inverse round trip $r_{c} \cdot r^{-1}_{c} = 1$.

**How the labs verify it.** The unconverted count must equal the records in currencies absent from the FX table. If your total looks 100× off, invert the FX direction.

**Pitfalls.** (1) Quoting KES/USD when the code expects USD/KES produces totals off by a factor of ~16,000. (2) Defaulting a missing rate to 1.0 is as bad as defaulting TIV to 0.

**Variants:** KES base / full table; KES base / EUR missing; USD base / East Africa; USD base / two missing; EUR base / Europe parent; ZAR base / regional reinsurer; NGN base / West Africa; KES base / single currency; KES base / empty table; GBP base / Lloyd's style.

#### A.1.3 Geocoding Quality & Quality-Weighted Exposure (threshold 0.6)

*Concept:* Data-quality metadata, geocode confidence, reportable uncertainty · *Evidence class:* `calculated` · *Labs:* 21–30

**Question.** How much of the book's exposure sits on locations we are not confident about?

Each record carries a geocode confidence $\kappa_i \in [0,1]$ (e.g. rooftop ≈ 0.95, street ≈ 0.8, town centroid ≈ 0.4).
Accumulation analysis is only as good as location quality. Given a threshold $\kappa^*$, split exposure into
$$TIV_{high} = \sum_{i:\kappa_i \ge \kappa^*} TIV_i, \qquad TIV_{low} = \sum_{i:\kappa_i<\kappa^*} TIV_i,$$
and report the *share at low confidence* $s_{low} = TIV_{low}/(TIV_{high}+TIV_{low})$. A useful additional statistic is the
TIV-weighted mean confidence $\bar\kappa_{TIV} = \sum_i TIV_i\kappa_i / \sum_i TIV_i$, which can be far below the simple mean
if large risks are poorly geocoded (common for commercial portfolios with head-office addresses).
In emerging markets — informal addresses, rural plots — $s_{low}$ is often material; the right response is to *report* it and
run accumulation sensitivities, not to hide it.

**How the labs verify it.** Report the share of TIV at low confidence next to every accumulation figure. A large negative gap between weighted and simple mean confidence means your biggest risks are your worst-located ones.

**Variants:** Beta(8,2), corr 0.0, threshold 0.6; Beta(8,2), corr 1.0, threshold 0.6; Beta(8,2), corr -1.0, threshold 0.6; Beta(3,3), corr 0.0, threshold 0.5; Beta(3,3), corr -2.0, threshold 0.5; Beta(2,5), corr 0.0, threshold 0.4; Beta(2,5), corr 2.0, threshold 0.4; Beta(12,1), corr 0.5, threshold 0.8; Beta(5,5), corr -0.5, threshold 0.7; Beta(1.5,1.5), corr -1.5, threshold 0.6.

#### A.1.4 Multi-Dimensional Exposure Roll-Up by region

*Concept:* Aggregation across configurable dimensions; shares; reconciliation · *Evidence class:* `exact` · *Labs:* 31–40

**Question.** How is total insured value distributed across region?

Aggregation is a group-by over a tuple of dimensions $\mathbf{d} = (d_1,\dots,d_k)$:
$$A(\mathbf{v}) = \sum_{i:\ \mathbf{d}(e_i)=\mathbf{v}} TIV_i, \qquad s(\mathbf{v}) = A(\mathbf{v}) / \sum_{\mathbf{v}'}A(\mathbf{v}').$$
Two reconciliation identities must always hold: (1) $\sum_{\mathbf v} A(\mathbf v) = \sum_i TIV_i$ over records with known TIV;
(2) marginalising a finer roll-up over one dimension reproduces the coarser roll-up, e.g.
$\sum_{p} A(r, p) = A(r)$. These identities are the cheapest and most effective test of an aggregation engine.
Dimensions are *configurable* (region, county, line, peril, broker, channel, industry…) — never hard-code one country's
administrative structure; a missing attribute aggregates to an explicit `<unknown>` bucket.

**How the labs verify it.** The number of cells is at most the product of the dimension cardinalities. Reconciliation must be exact to floating-point precision; any gap means records were dropped or double-counted.

**Variants:** region; region × peril; region × line; line × peril; region × line × peril; peril; line; peril × region; currency × region; region × peril × line.

#### A.1.5 Portfolio Versioning & Lineage: Renewal Changes (annual renewal)

*Concept:* Portfolio versions, change sets, SHA-256 fingerprints, tenant isolation · *Evidence class:* `calculated` · *Labs:* 41–50

**Question.** What changed between two portfolio versions, and can we prove which version a risk number used?

A portfolio is a time-indexed object: $P_{v+1} = P_v \setminus \text{cancelled} \cup \text{new}$ with modified
records in between. A *change set* has three parts — added keys $A = K_{v+1}\setminus K_v$, removed keys $R = K_v\setminus K_{v+1}$,
and changed keys $C = \{k\in K_v\cap K_{v+1}: TIV_v(k)\ne TIV_{v+1}(k)\}$ — and satisfies the bridge identity
$$\sum TIV_{v+1} = \sum TIV_v - \sum_{k\in R}TIV_v(k) + \sum_{k\in A}TIV_{v+1}(k) + \sum_{k\in C}\big(TIV_{v+1}(k)-TIV_v(k)\big).$$
To prove which data a calculation used, we store a **fingerprint**: SHA-256 of the canonical JSON of the inputs.
Any change to any record changes the fingerprint; identical inputs always give the same fingerprint (determinism).
`InsuranceClient` keeps versions per tenant and never exposes one tenant's portfolios to another.

**How the labs verify it.** The bridge identity must reconcile to rounding; fingerprints of identical data must match and of changed data must differ.

**Variants:** annual renewal; inflation indexation; lapse wave; growth year; re-survey of values; broker transfer-in; run-off; no change; devaluation re-pricing; mixed.

### A.2 Domain 2 — Accumulation & Geospatial Exposure Analysis (K.1 Insurance Risk & Portfolio SDK; Labs 51–100)

Accumulation answers "how much could one event hit?". You will implement great-circle distance, grid and worst-circle
accumulation, zone-limit monitoring and a deterministic scenario footprint with policy terms — keeping clear that straight-line distance is
not road distance and that illustrative vulnerability curves are not calibrated catastrophe models.

#### A.2.1 Great-Circle Distances from Scratch: Nairobi ↔ Mombasa

*Concept:* Haversine formula, spherical Earth, why straight-line ≠ road distance · *Evidence class:* `exact` · *Labs:* 51–60

**Question.** How far apart are two insured sites, and what accuracy can a spherical formula claim?

For latitudes $\phi$ and longitudes $\lambda$ in radians, the haversine formula gives the central angle
$$a = \sin^2\!\frac{\Delta\phi}{2} + \cos\phi_1\cos\phi_2\sin^2\!\frac{\Delta\lambda}{2},\qquad d = 2R\arcsin\sqrt{a},$$
with mean Earth radius $R = 6371.0088$ km. It is numerically stable for small distances (unlike the spherical law of cosines).
The ellipsoidal error is at most ~0.5 %. The *equirectangular* approximation
$d \approx R\sqrt{(\Delta\lambda\cos\bar\phi)^2 + (\Delta\phi)^2}$ is fine for short hops but degrades with distance.
Accumulation zones (Domain 2) use great-circle distance; **routing (Domain 18) must not** — road travel is longer by a circuity factor
(typically 1.2–1.6) and depends on the network, so it must come from a routing engine or be labelled an estimate.

**How the labs verify it.** Scratch and SDK distances must agree to 1e-9 km. Relative error of the flat approximation grows with distance and latitude.

**Variants:** Nairobi–Mombasa; Nairobi–Kisumu; Nakuru–Eldoret; Kampala–Nairobi; Dar es Salaam–Mombasa; Kigali–Kampala; Nairobi CBD–JKIA; Mombasa–Malindi; Addis Ababa–Nairobi; Kisumu–Kakamega.

#### A.2.2 Grid Accumulation at 0.05° and the Modifiable-Areal-Unit Effect

*Concept:* Lat/lon grid accumulation, nested grids, resolution sensitivity · *Evidence class:* `exact` · *Labs:* 61–70

**Question.** What is the largest insured value in any grid cell, and how much does the answer depend on cell size?

Grid accumulation assigns each geocoded exposure to a cell $(\lfloor\phi/h\rfloor, \lfloor\lambda/h\rfloor)$ and sums TIV per cell.
Two facts make it testable:
1. **Conservation** — the sum over all cells equals the total geocoded TIV, for any $h$.
2. **Nesting** — for $h' = 2h$, $\lfloor x/2h\rfloor = \lfloor\lfloor x/h\rfloor/2\rfloor$, so every coarse cell is the union of four
fine cells and $\max A_{2h} \ge \max A_h$.
The *modifiable areal unit problem* (MAUP) is that the reported "maximum accumulation" changes with $h$ and with the grid origin —
a reason to complement grids with radius scans (next template) and to state the resolution in every report. Records without
coordinates are excluded *and counted*.

**How the labs verify it.** Coarser cells hold more exposure; the ratio of the two maxima indicates how clustered the portfolio is.

**Pitfalls.** (1) Using `int()` instead of `floor` merges cells across the equator/prime meridian. (2) Comparing maxima across grids with different origins is not a nesting comparison.

**Variants:** cell 0.05°, n=400; cell 0.1°, n=400; cell 0.2°, n=400; cell 0.025°, n=800; cell 0.5°, n=600; cell 0.1°, n=1500; cell 0.05°, n=1000; cell 0.01°, n=500; cell 1.0°, n=700; cell 0.25°, n=900.

#### A.2.3 Worst-Circle Accumulation within 0.5 km

*Concept:* Radius scans, exposure-centred heuristic, monotonicity in radius · *Evidence class:* `exact` · *Labs:* 71–80

**Question.** What is the largest insured value inside any circle of radius 0.5 km (e.g. a fire-spread or blast zone)?

For a centre $x$ and radius $r$, $A_r(x) = \sum_i TIV_i\,\mathbf 1\{d(x, x_i)\le r\}$. The worst-circle accumulation is
$\max_x A_r(x)$. Searching all centres is a continuous problem; the standard practical heuristic evaluates centres **at exposure
locations** only, which is a *lower bound* on the true maximum (the optimum circle may be centred between sites). Properties used for
verification:
- monotonicity: $r_1 < r_2 \Rightarrow \max A_{r_1} \le \max A_{r_2}$ (for exposure-centred scans with the same centres);
- bounds: $\max_i TIV_i \le \max A_r \le \sum_i TIV_i$.
Typical uses: terrorism/explosion (≈200–500 m), fire following (1–5 km), flood/wind clusters (10–50 km) — the radius must come from the
peril, not from convenience.

**How the labs verify it.** The share of the book inside the worst circle is the headline accumulation statistic; compare it with any internal limit.

**Variants:** r=0.5 km, n=300; r=1 km, n=300; r=2 km, n=400; r=5 km, n=400; r=10 km, n=500; r=15 km, n=300; r=25 km, n=600; r=50 km, n=400; r=3 km, n=800; r=0.25 km, n=600.

#### A.2.4 Zone Accumulation vs Zone Limits (flood A/B/C)

*Concept:* Hazard-zone accumulation, limit utilisation, breach reporting · *Evidence class:* `calculated` · *Labs:* 81–90

**Question.** Is any hazard zone over its underwriting accumulation limit?

Underwriting guidelines often cap the TIV written in a hazard zone $z$ (e.g. flood zone A): $A(z) \le L(z)$.
Utilisation $u(z) = A(z)/L(z)$ is reported with three bands — *warning* ($u\ge 0.8$), *elevated* ($u\ge 0.9$), *breach* ($u>1$).
Zones come from external hazard maps (licensed or public) and are **inputs**; QUFlow does not produce authoritative hazard maps.
The calculation is simple; the discipline is in reporting: utilisation by zone, the change since last month, and which new
policies pushed a zone over its limit (so that the referral goes to the right underwriter).

**How the labs verify it.** Utilisation bands are configurable; the zones must partition the book so that the sum of zone TIV equals the total.

**Variants:** flood A/B/C; tight A limit; coastal surge; wildfire WUI; earthquake rift; drought county; flash flood urban; generous limits; hail belt; riverine.

#### A.2.5 Deterministic Event Footprint: Nairobi flash flood

*Concept:* Hazard intensity × vulnerability × exposure × policy terms (illustrative) · *Evidence class:* `illustrative` · *Labs:* 91–100

**Question.** What gross loss would this single scenario event cause to the portfolio?

A scenario event has a *footprint* of intensity $I_j$ at each location $j$; here a decaying field
$I_j = I_0 e^{-d_j/\ell}$ around an epicentre. An **illustrative** vulnerability curve maps intensity to a mean damage ratio,
$$DR(I) = \frac{x^k}{1+x^k},\quad x = \frac{(I - I_t)^+}{I_h - I_t},$$
so damage is 0 below the threshold $I_t$ and 50 % at $I_h$. Ground-up loss is $V_j\,DR_j$; insured (gross) loss applies terms
$$L_j = \min\big(\max(V_j DR_j - D_j, 0),\ \text{Lim}_j\big).$$
The sum $L_{gross} = \sum_j L_j$ is a **deterministic scenario loss**, not a probabilistic estimate and not a calibrated cat model —
real vulnerability curves are peril-, construction- and region-specific and come from licensed or validated models.
Checks: gross ≤ ground-up; increasing deductibles never increases loss; zero intensity gives zero loss.

**How the labs verify it.** Gross loss ≤ ground-up loss, and loss is monotone non-increasing in the deductible. Report the event as a named scenario with its parameters.

**Pitfalls.** (1) Applying the deductible to the damage ratio instead of the ground-up loss. (2) Presenting a scenario loss as a 1-in-N year loss — it has no return period unless one is defensibly assigned.

**Variants:** Nairobi flash flood; Mombasa storm surge; Kisumu lake flood; Nakuru quake (MMI-like); Eldoret hail; weak event; severe wide event; high deductible; fire following; regional windstorm.

### A.3 Domain 3 — Risk Concentration & Diversification Intelligence (K.1 Insurance Risk & Portfolio SDK; Labs 101–150)

Concentration has several faces — exposure, expected loss, tail loss, capital, counterparty — and they rank segments
differently. This domain implements HHI, Gini/Lorenz, entropy, configurable alerts with movement tracking, the three-view comparison and
diversification benefit under dependence.

#### A.3.1 Herfindahl–Hirschman Index & Effective Number of Segments (five regions, even)

*Concept:* HHI, normalised HHI, effective number 1/H · *Evidence class:* `exact` · *Labs:* 101–110

**Question.** How concentrated is the book across five regions, even?

For non-negative amounts $a_i$ with shares $s_i = a_i/\sum_j a_j$:
$$H = \sum_i s_i^2 \in [1/n, 1], \qquad H^* = \frac{H - 1/n}{1 - 1/n}\in[0,1], \qquad N_{eff} = 1/H.$$
$N_{eff}$ reads naturally: "the book behaves like $N_{eff}$ equally sized segments". It is scale-invariant ($a \mapsto c\,a$ leaves $H$
unchanged) and maximal ($H=1$) for a single segment. HHI measures **exposure share concentration only** — it says nothing about
how correlated or how heavy-tailed the segments are (Template 4 shows exposure, expected-loss and tail concentration can rank segments
differently).

**How the labs verify it.** N_eff close to n means an even book; N_eff near 1 means one segment dominates. Always state what the segments are.

**Variants:** five regions, even; five regions, skewed; broker panel; single dominant client; lines of business; reinsurer panel; industry sectors; two segments; long tail of small segments; counties.

#### A.3.2 Gini, Lorenz Curve & Entropy for homeowners

*Concept:* Inequality and information measures of concentration · *Evidence class:* `exact` · *Labs:* 111–120

**Question.** Do a few policies or segments carry most of the exposure?

Sort amounts ascending $a_{(1)}\le\dots\le a_{(n)}$. The **Lorenz curve** plots $L(k/n) = \sum_{i\le k}a_{(i)}/\sum a$.
The **Gini coefficient** is twice the area between the diagonal and the Lorenz curve; the sorted-rank formula is
$$G = \frac{2\sum_i i\,a_{(i)}}{n\sum_i a_i} - \frac{n+1}{n}\in[0, 1-1/n].$$
**Normalised Shannon entropy** $\tilde H = -\sum_i s_i\ln s_i / \ln n \in[0,1]$ is 1 for an even book. Gini emphasises the *shape* of
inequality across all risks (useful at policy level — "the top 1 % of policies hold 30 % of TIV"); HHI emphasises large shares
(useful at segment level). We verify $G$ against the trapezoidal Lorenz area $G = 1 - 2\int_0^1 L(p)\,dp$ (with the discrete correction).

**How the labs verify it.** For lognormal TIVs the population Gini is $2\Phi(\sigma/\sqrt2)-1$; compare your sample value with it.

**Variants:** homeowners; SME property; commercial; large corporate; motor fleet; mixed book; microinsurance; specialty; agri cover; engineering.

#### A.3.3 Concentration Alerts with Movement Since Last Period (regional exposure)

*Concept:* Warning/elevated/critical thresholds, change tracking, investigation suggestions · *Evidence class:* `exact` · *Labs:* 121–130

**Question.** Which segments breach concentration thresholds this period, and which are getting worse?

An alert fires when a segment share $s_k$ crosses configurable thresholds $w < e < c$ (warning, elevated, critical).
Each alert must carry: source segment, measure type (exposure, expected loss, tail loss, capital or counterparty — they are different
measures), value, threshold, **change since last period** $\Delta s_k = s_k^{(t)} - s_k^{(t-1)}$, and a suggested investigation.
A segment at 25 % and rising 5 points a quarter deserves more attention than one at 31 % and falling.

**How the labs verify it.** Alerts are evidence for an investigation, not decisions. Rising shares near a threshold warrant the same attention as small breaches.

**Variants:** regional exposure; broker channel; reinsurer counterparty; expected loss by peril; tail loss by region; capital by line; industry; calm book; single large insured; retrocession panel.

#### A.3.4 Exposure ≠ Expected Loss ≠ Tail Loss: Three Concentration Views (base mix)

*Concept:* Distinguishing exposure, expected-loss and tail (co-TVaR) concentration · *Evidence class:* `simulation_estimate` · *Labs:* 131–140

**Question.** Which segment *really* drives portfolio risk — the biggest, the most loss-making, or the most tail-dangerous?

Three different shares for segment $k$ with simulated annual loss $L_k$ and portfolio $S=\sum_k L_k$:
$$s_k^{exp} = \frac{TIV_k}{\sum TIV},\qquad s_k^{EL} = \frac{E[L_k]}{E[S]},\qquad s_k^{tail} = \frac{E[L_k\mid S\ge VaR_\alpha(S)]}{TVaR_\alpha(S)}.$$
A low-frequency high-severity cat segment can have a small exposure share and small expected loss share but dominate the tail.
The tail share uses the Euler/co-TVaR allocation (Domain 7), so the shares add to 1. Guardrail: never present an exposure share as
"risk concentration".

**How the labs verify it.** The three views rank segments differently, and which segment dominates the tail depends on α (compare the α = 0.95 and α = 0.999 variants). Exposure-based limits alone will not control tail risk.

**Variants:** base mix; bigger cat book; rarer cat; small cat exposure; heavy medium; lower α; higher α; microinsurance + agri cat; commercial property; reinsurer view.

#### A.3.5 Diversification Benefit vs Dependence: Two Lines at ρ = 0.0

*Concept:* Standalone vs combined TVaR, Gaussian copula, diversification under stress · *Evidence class:* `simulation_estimate` · *Labs:* 141–150

**Question.** How much capital does combining two lines save, and how fragile is that saving to dependence?

For lines $L_1, L_2$ and a coherent measure $\rho$ (TVaR), subadditivity gives
$\rho(L_1+L_2)\le\rho(L_1)+\rho(L_2)$; the **diversification benefit** is
$$DB = \rho(L_1)+\rho(L_2)-\rho(L_1+L_2) \ge 0, \qquad DB\% = DB/(\rho(L_1)+\rho(L_2)).$$
We generate dependent lognormal losses with a Gaussian copula of correlation $\rho_c$ and compare with the comonotonic upper bound
(perfect rank dependence; for TVaR the comonotonic sum is additive, DB = 0). Diversification benefit **shrinks** as dependence rises —
and a Gaussian copula has no tail dependence, so it may *overstate* tail diversification relative to a t-copula with the same
correlation (Domain 4). Do not assume diversification is constant under stress.

**How the labs verify it.** DB falls as ρ rises and is typically lower under the t-copula; the comonotonic case is the zero-diversification bound.

**Variants:** ρ=0.0, α=0.99; ρ=0.25, α=0.99; ρ=0.5, α=0.99; ρ=0.75, α=0.99; ρ=0.9, α=0.99; ρ=-0.3, α=0.99; ρ=0.5, α=0.95; ρ=0.5, α=0.995; ρ=0.3, α=0.999; ρ=0.6, α=0.975.

### A.4 Domain 4 — Portfolio Risk Measures, Monte Carlo Error & Dependency Modelling (K.1 Insurance Risk & Portfolio SDK; Labs 151–200)

Risk numbers are only meaningful with their conventions and their error. You will implement VaR/TVaR/CTE with an explicit
quantile convention, Monte Carlo confidence intervals with coverage tests, the VaR subadditivity counterexample, copula tail dependence
and dependence-sensitivity tables via rank reordering.

#### A.4.1 VaR & TVaR from Scratch with Explicit Quantile Conventions (lognormal)

*Concept:* Lower quantile VaR, Acerbi–Tasche expected shortfall, CTE vs ES on discrete losses · *Evidence class:* `calculated` · *Labs:* 151–160

**Question.** What are VaR and TVaR at level 0.99, and does the convention matter?

For losses $L$ with distribution $F$: $VaR_\alpha(L) = \inf\{x: F(x)\ge\alpha\}$ (lower quantile). Expected shortfall, valid for
**any** distribution (Acerbi & Tasche 2002):
$$ES_\alpha = \frac{1}{1-\alpha}\Big(E[L\,\mathbf 1\{L>VaR_\alpha\}] + VaR_\alpha\,\big(P(L\le VaR_\alpha)-\alpha\big)\Big).$$
For continuous $F$ this equals $E[L\mid L\ge VaR_\alpha]$ (the CTE). For **discrete** or empirical losses with an atom at VaR,
$CTE_\alpha \le ES_\alpha$: the CTE averages the *whole* atom at VaR, the smallest value in the tail, which drags it down — and CTE
is not coherent (it can fail subadditivity), while ES is. On a sample of $n$ equally weighted points, VaR is the $\lceil\alpha n\rceil$-th order statistic.
VaR alone says nothing about how bad losses are beyond it — always report TVaR alongside it.

**How the labs verify it.** When the sample has ties at VaR (discrete severities, capped losses), CTE < ES; with continuous data they coincide up to one observation's weight.

**Pitfalls.** (1) Using `np.quantile` with its default linear interpolation gives a *different* VaR from the lower-quantile convention. (2) Computing `L[L > VaR].mean()` (strictly greater) as ES under-states tail risk when there is an atom at VaR.

**Variants:** lognormal; Pareto tail; capped losses (atom); integer claim counts; zero-inflated; normal; small sample; two-point; gamma; Weibull light tail.

#### A.4.2 Monte Carlo Error: Standard Errors & Quantile Confidence Intervals (n = 1000)

*Concept:* Simulation error, order-statistic CIs, convergence · *Evidence class:* `simulation_estimate` · *Labs:* 161–170

**Question.** How precise is a simulated VaR or mean, and how many simulations are enough?

For an i.i.d. sample, the mean estimator has standard error $\hat\sigma/\sqrt n$. Quantiles converge more slowly in the tail:
a distribution-free $(1-\gamma)$ CI for the $\alpha$-quantile uses order statistics with ranks
$$n\alpha \pm z_{1-\gamma/2}\sqrt{n\alpha(1-\alpha)}.$$
Its width shrinks like $1/\sqrt n$ but is wide in absolute terms when the tail is heavy. "More simulations" only reduces *sampling*
error — it does nothing for model, parameter or data error. We check coverage: across 200 independent replications, the 95 % CI should
contain the true quantile roughly 95 % of the time.

**How the labs verify it.** Coverage near 95 % confirms the CI method; mean-CI under-coverage at small n and large σ is a real phenomenon, not a bug.

**Variants:** n=1000, σ=1.0; n=5000, σ=1.0; n=20000, σ=1.0; n=2000, σ=0.5; n=2000, σ=2.0; n=10000, σ=1.5; n=500, σ=1.0; n=50000, σ=0.8; n=3000, σ=1.2; n=8000, σ=2.0.

#### A.4.3 VaR Is Not Subadditive: Two Credit-Like Exposures (p = 0.04)

*Concept:* Coherence axioms, subadditivity failure of VaR, TVaR coherence · *Evidence class:* `simulation_estimate` · *Labs:* 171–180

**Question.** Can merging two portfolios *increase* VaR — and does TVaR behave better?

A risk measure is **coherent** if it is monotone, translation-invariant, positively homogeneous and subadditive:
$\rho(X+Y)\le\rho(X)+\rho(Y)$. VaR fails subadditivity for discrete or heavy-tailed losses. Classic example: two independent
exposures each lose $M$ with probability $p$ just below $1-\alpha$. Then $VaR_\alpha(X)=VaR_\alpha(Y)=0$ but
$P(X+Y\ge M) = 1-(1-p)^2 > 1-\alpha$, so $VaR_\alpha(X+Y) = M > 0$. TVaR is coherent and always subadditive.
Practical consequence: VaR-based limits can penalise diversification and can be gamed by concentrating risk just beyond the quantile.

**How the labs verify it.** Whenever p is just below 1−α, VaR of the merged book jumps from 0 to M; TVaR never violates subadditivity.

**Variants:** p=0.04, α=0.95; p=0.03, α=0.95; p=0.008, α=0.99; p=0.006, α=0.99; p=0.02, α=0.95; p=0.004, α=0.995; p=0.08, α=0.9; p=0.06, α=0.9; p=0.001, α=0.999; p=0.1, α=0.95.

#### A.4.4 Copula Tail Dependence: t vs Gaussian

*Concept:* Tail-dependence coefficients, empirical λ estimation, Kendall's τ calibration · *Evidence class:* `simulation_estimate` · *Labs:* 181–190

**Question.** Do extreme losses in two lines tend to happen together, beyond what correlation suggests?

The upper tail-dependence coefficient is $\lambda_U = \lim_{q\to1}P(V>q\mid U>q)$. Closed forms:
Gaussian $\lambda=0$ for $|\rho|<1$; Student-t $\lambda = 2\,t_{\nu+1}\!\big(-\sqrt{(\nu+1)(1-\rho)/(1+\rho)}\big)$;
Gumbel $\lambda_U = 2-2^{1/\theta}$; Clayton $\lambda_L = 2^{-1/\theta}$ (lower tail; the survival Clayton has upper-tail dependence).
To compare fairly we calibrate all copulas to the **same Kendall's τ**: Gaussian/t $\rho = \sin(\pi\tau/2)$, Gumbel $\theta = 1/(1-\tau)$,
Clayton $\theta = 2\tau/(1-\tau)$. The empirical estimator at a finite $q$ is biased toward the asymptotic value from above for
Gaussian copulas (it decays slowly) — interpret it with care.

**How the labs verify it.** The Gaussian copula's empirical λ decays to zero as q→1; the other families keep a positive limit. Model choice changes tail capital.

**Variants:** t, τ=0.3; t, τ=0.5; t, τ=0.3; gumbel, τ=0.3; gumbel, τ=0.5; gumbel, τ=0.2; clayton, τ=0.3; clayton, τ=0.5; t, τ=0.6; gumbel, τ=0.6.

#### A.4.5 Aggregate Risk Under Alternative Dependence Assumptions (2 lines)

*Concept:* Iman–Conover rank reordering, dependence sensitivity of VaR/TVaR · *Evidence class:* `simulation_estimate` · *Labs:* 191–200

**Question.** How much does portfolio TVaR change if we are wrong about dependence?

Separate marginal modelling from dependence: simulate each line's losses independently from its own model (often owned by the
actuarial team, K.2), then impose a dependence structure by **rank reordering** (Iman–Conover): reorder each marginal sample to
follow the ranks of a copula sample. Marginals are preserved exactly; only the joint ranks change. Running the same marginals under
independence, Gaussian, t and Gumbel structures gives a **dependence sensitivity** table — required by K.1 §6.5 because dependence
parameters are uncertain and correlation alone does not fix the tail.

**How the labs verify it.** Report the full table, not a single number: the spread across dependence assumptions is part of model uncertainty.

**Variants:** 2 lines, τ=0.3, α=0.99; 3 lines, τ=0.3, α=0.99; 4 lines, τ=0.2, α=0.99; 3 lines, τ=0.5, α=0.99; 5 lines, τ=0.25, α=0.995; 2 lines, τ=0.6, α=0.99; 3 lines, τ=0.1, α=0.99; 4 lines, τ=0.4, α=0.975; 3 lines, τ=0.3, α=0.999; 6 lines, τ=0.2, α=0.99.

### A.5 Domain 5 — Catastrophe Risk Integration: ELT, YLT, OEP/AEP & Vendor Adapters (K.1 Insurance Risk & Portfolio SDK; Labs 201–250)

QUFlow integrates catastrophe models; it does not replace them. This domain builds the integration layer: event loss
tables and AAL, year loss tables and exact OEP validation, return-period conventions, secondary uncertainty and a vendor adapter that
normalises units and enforces metadata and licence guardrails.

#### A.5.1 Event Loss Table from Scratch: AAL = Σ λₑ μₑ (50 events)

*Concept:* ELT structure, average annual loss, metadata · *Evidence class:* `exact` · *Labs:* 201–210

**Question.** What is the portfolio's average annual catastrophe loss according to an event loss table?

An **event loss table** (ELT) lists events $e$ with annual occurrence rate $\lambda_e$, mean loss $\mu_e$, loss standard deviation
$\sigma_e$ (secondary uncertainty) and exposed value $E_e$. With Poisson occurrence, the **average annual loss** is exact:
$$AAL = E\Big[\sum_{\text{events in year}} L\Big] = \sum_e \lambda_e\,\mu_e.$$
The total rate $\Lambda = \sum_e\lambda_e$ is the expected number of events per year; $P(\text{no event}) = e^{-\Lambda}$.
ELTs normally come from a vendor or internal cat model; QUFlow ingests them with metadata (source, version, coverage, horizon,
limitations, licence). Integrity checks: non-negative rates and losses; mean loss never exceeds exposed value.

**How the labs verify it.** AAL is exact for the ELT as given; the uncertainty is in the ELT itself (model, data), which must be stated in the report.

**Variants:** 50 events, Λ=0.5; 100 events, Λ=0.8; 200 events, Λ=1.2; 500 events, Λ=2.0; 20 events, Λ=0.1; 1000 events, Λ=3.0; 150 events, Λ=0.3; 300 events, Λ=0.6; 75 events, Λ=1.5; 400 events, Λ=0.9.

#### A.5.2 Year Loss Tables, OEP & AEP Curves vs the Exact Occurrence Curve (50000 years)

*Concept:* Poisson YLT simulation, occurrence vs aggregate exceedance · *Evidence class:* `simulation_estimate` · *Labs:* 211–220

**Question.** What is the probability that the largest event, or the annual total, exceeds a given loss?

Simulating a **year loss table** (YLT): draw $N\sim\text{Poisson}(\Lambda)$ events per year, choose each event with probability
$\lambda_e/\Lambda$, and draw its loss. Two curves follow:
- **OEP** (occurrence): $P(\max_{\text{events}} L > x)$ — drives per-occurrence XoL and PML for a single event.
- **AEP** (aggregate): $P(\sum_{\text{events}} L > x)$ — drives aggregate covers, earnings and capital.
Without secondary uncertainty the OEP is exact: $P(\max > x) = 1 - \exp(-\sum_{e:\mu_e>x}\lambda_e)$ (thinning of a Poisson process).
Always AEP ≥ OEP pointwise. We verify the simulated OEP against the exact formula at several thresholds.

**How the labs verify it.** The OEP agreement validates the YLT engine; AEP ≥ OEP must hold at every return period. Label both with their basis.

**Variants:** 50,000 years, Λ=0.8; 100,000 years, Λ=0.8; 40,000 years, Λ=1.5; 60,000 years, Λ=0.3; 80,000 years, Λ=2.5; 30,000 years, Λ=1.0; 120,000 years, Λ=0.5; 50,000 years, Λ=3.0; 70,000 years, Λ=0.2; 90,000 years, Λ=1.1.

#### A.5.3 PML Conventions: OEP vs AEP at 100-Year Return Period

*Concept:* Return-period labelling, exceedance basis, time unit · *Evidence class:* `simulation_estimate` · *Labs:* 221–230

**Question.** What does 'the 1-in-100 PML' mean — and why do two analysts quote different numbers?

A return-period loss $x_{RP}$ satisfies $P(Y > x_{RP}) = 1/RP$ for an **annual** loss variable $Y$. Which $Y$?
- OEP basis: $Y$ = largest single event loss in the year;
- AEP basis: $Y$ = total of all event losses in the year.
"1-in-200 PML" without a basis is ambiguous; AEP ≥ OEP, and the gap grows with event frequency. The convention must also state the
time unit (annual), gross/net perspective, whether secondary uncertainty is included, and the event set. `catastrophe.pml` refuses a
call without a basis.

**How the labs verify it.** With Λ = 0.8 events a year, the AEP/OEP ratio shows how much multiple events in one year add at this return period.

**Variants:** RP 100, Λ=0.8; RP 200, Λ=0.8; RP 250, Λ=1.5; RP 50, Λ=2.5; RP 500, Λ=0.5; RP 100, Λ=3.0; RP 200, Λ=0.2; RP 1000, Λ=1.0; RP 25, Λ=1.2; RP 200, Λ=2.0.

#### A.5.4 Secondary Uncertainty: How Loss Variability per Event Moves the Tail (CV ×1.5)

*Concept:* Beta damage-ratio sampling, mean preservation, tail inflation · *Evidence class:* `simulation_estimate` · *Labs:* 231–240

**Question.** If the cat model's per-event loss uncertainty is larger than assumed, what happens to AAL and the 1-in-250?

Given an event occurs, its loss is uncertain: $L_e = E_e\,B_e$ with damage ratio $B_e\sim\text{Beta}(a_e,b_e)$ matched to the ELT
mean $\mu_e$ and SD $\sigma_e$:
$$m = \mu_e/E_e,\quad v=(\sigma_e/E_e)^2,\quad k = \frac{m(1-m)}{v}-1,\quad a_e = mk,\ b_e=(1-m)k.$$
Because the Beta mean equals $m$, **AAL is unchanged** by secondary uncertainty. What *is* guaranteed to change is the variance of
annual loss: for a compound Poisson process $\operatorname{Var}(S) = \sum_e\lambda_e E[L_e^2] = \sum_e\lambda_e(\sigma_e^2+\mu_e^2)$, which rises
with every $\sigma_e$. The effect on a *specific* return-period quantile is **not** monotone: Beta damage ratios are right-skewed (median
below mean), so adding uncertainty can lower the OEP at one return period while raising it at longer ones. Do not assume a direction —
run the sensitivity (doubling or halving σ is standard) and report it.

**How the labs verify it.** AAL is stable across the three runs (within Monte Carlo error) and the variance ordering is exact; the 1-in-250 OEP moves, in a direction you must measure rather than assume.

**Variants:** SD ×1.5, Λ=0.8; SD ×2.0, Λ=0.8; SD ×0.5, Λ=0.8; SD ×1.25, Λ=1.5; SD ×2.0, Λ=0.3; SD ×1.75, Λ=2.0; SD ×3.0, Λ=0.8; SD ×1.1, Λ=1.0; SD ×2.5, Λ=0.5; SD ×1.5, Λ=2.5.

#### A.5.5 Vendor ELT Adapter: Normalise, Validate & Respect the Licence (flood vendor (USD))

*Concept:* External model adapters, output normalisation, metadata guardrails · *Evidence class:* `exact` · *Labs:* 241–250

**Question.** How do we ingest a licensed cat-model output so it is reproducible and cannot be misused?

External cat models (licensed vendor or customer-owned) return event losses in their own formats and units. An **adapter**
(1) maps fields to the canonical ELT, (2) converts units/currency, (3) attaches metadata (source, version, kind, coverage, horizon,
assumptions, limitations, licence, redistributability), (4) validates integrity, and (5) fingerprints the result for lineage.
QUFlow does not contain or redistribute proprietary hazard/vulnerability models; the adapter carries `redistributable=False` by default
and the event set refuses registration without documented limitations. Evidence class of adapter outputs: `external_model_output`.

**How the labs verify it.** If the AAL check fails, the unit or currency conversion is wrong. A vendor version change must change the fingerprint.

**Variants:** flood vendor (USD); EQ vendor (USD); internal model (KES); cyclone vendor (EUR); drought index model; wildfire research set; hail vendor (ZAR); pan-African flood; pandemic scenarios; cyber cat set.

### A.6 Domain 6 — Reinsurance & Net Portfolio Risk (K.1 Insurance Risk & Portfolio SDK; Labs 251–300)

Gross and net are never interchangeable. This domain implements layer recoveries with exact LEV pricing checks,
proportional treaties, catastrophe XoL with reinstatements and reinstatement premiums, inuring programmes with reconciliation and
counterparty exposure, and structure comparison on cost *and* tail-risk transfer.

#### A.6.1 Excess-of-Loss Layer 400kxs100k: Recovery, Expected Layer Loss & LEV Identity

*Concept:* Layer recovery R = min((L−A)+, M), limited expected values, exact vs simulated layer cost · *Evidence class:* `calculated` · *Labs:* 251–260

**Question.** What does a 400k xs 100k layer recover on average, and how sure are we?

For a covered loss $L$, attachment $A$ and limit $M$, the layer recovery is $R = \min\big((L-A)^+, M\big)$.
Its expectation has an exact identity in terms of the **limited expected value** $E[L\wedge u] = \int_0^u S(x)\,dx$:
$$E[R] = E[L\wedge(A+M)] - E[L\wedge A].$$
For a Pareto II($\alpha,\theta$) severity, $E[L\wedge u] = \frac{\theta}{\alpha-1}\Big(1-\big(\frac{\theta}{u+\theta}\big)^{\alpha-1}\Big)$.
The layer's *loss cost* per claim is $E[R]$; per year multiply by expected claim frequency. Three useful layer statistics:
probability of attachment $P(L>A)=S(A)$, probability of exhaustion $S(A+M)$, and expected loss given attachment $E[R]/S(A)$.
We compute $E[R]$ exactly (K.2 distribution maths) and by simulation, and require agreement within Monte Carlo error.

**How the labs verify it.** The simulated mean must sit within ~4 standard errors of the exact layer cost; exhaustion probability ≤ attachment probability.

**Variants:** 400k xs 100k, α=2.5; 500k xs 500k, α=2.5; 4,000k xs 1,000k, α=1.8; 50k xs 50k, α=3.0; 800k xs 200k, α=2.2; 8,000k xs 2,000k, α=1.5; 100k xs 0k, α=3.0; 250k xs 250k, α=4.0; 20,000k xs 10,000k, α=1.6; 425k xs 75k, α=2.8.

#### A.6.2 Proportional Treaties: Quota Share 0.3 vs Surplus 9 Lines on 3.0m Retention

*Concept:* Quota share, surplus share cession fractions, net retained risk profile · *Evidence class:* `calculated` · *Labs:* 261–270

**Question.** How do quota share and surplus share change the distribution of retained losses by risk size?

**Quota share**: a fixed fraction $c$ of every risk is ceded: $C_i = c\,L_i$, net $(1-c)L_i$. It scales the whole book —
mean and tail shrink by the same factor; it provides capital relief, not tail shaping.
**Surplus share**: the cedant retains a *line* $R$ of each risk's sum insured; the cession fraction depends on the risk's size:
$$f_i = \frac{\min\big((TIV_i - R)^+,\ kR\big)}{TIV_i},\qquad C_i = f_i L_i,$$
where $k$ is the number of lines. Small risks ($TIV\le R$) are fully retained; large risks are ceded proportionally up to the treaty
capacity $kR$. Surplus therefore homogenises the retained portfolio — the retained *sum insured* per risk is capped near $R$ — which a
quota share cannot do.

**How the labs verify it.** Quota share leaves the CV unchanged; surplus lowers it when risk sizes vary widely — that is its purpose.

**Variants:** QS 30%, surplus 9×3,000,000; QS 50%, surplus 4×3,000,000; QS 20%, surplus 9×1,000,000; QS 40%, surplus 5×5,000,000; QS 25%, surplus 14×2,000,000; QS 60%, surplus 3×4,000,000; QS 10%, surplus 20×1,500,000; QS 35%, surplus 9×3,000,000; QS 50%, surplus 4×8,000,000; QS 30%, surplus 12×800,000.

#### A.6.3 Catastrophe XoL with 1 Reinstatement(s): Capacity & Reinstatement Premium

*Concept:* Annual capacity M(1+r), pro-rata-as-to-amount reinstatement premium, multi-event years · *Evidence class:* `simulation_estimate` · *Labs:* 271–280

**Question.** In a year with several catastrophes, how much does the layer pay, and how much extra premium does the cedant owe?

A per-occurrence cat XoL with limit $M$ and $r$ reinstatements has **annual capacity** $M(1+r)$. Event $j$ recovers
$R_j = \min\big((L_j-A)^+, M, \text{remaining capacity}\big)$. Each unit of limit used *that can be reinstated* (the first $rM$ of
recoveries in the year) triggers a reinstatement premium, pro rata as to amount:
$$RIP = P \cdot \rho \cdot \frac{\min(\sum_j R_j,\ rM)}{M},$$
with upfront premium $P$ and reinstatement rate $\rho$ (100 % = "1 @ 100 %"). Recoveries beyond $rM$ use the last limit, which is
*not* reinstated, so they carry no RIP. After capacity is exhausted further events are fully retained — the cedant's net tail depends on
the order and count of events in the year, not just on each event's size.

**How the labs verify it.** Recoveries never exceed M(1+r) in a year; RIP never exceeds r × P × ρ. More reinstatements reduce exhaustion but raise expected RIP.

**Pitfalls.** (1) Charging RIP on the final (non-reinstated) limit. (2) Resetting capacity per event instead of per year.

**Variants:** 1 reinstatement(s) @ 100%, Λ=1.0; 0 reinstatement(s) @ 100%, Λ=1.0; 2 reinstatement(s) @ 100%, Λ=1.5; 1 reinstatement(s) @ 50%, Λ=1.0; 3 reinstatement(s) @ 100%, Λ=2.5; 1 reinstatement(s) @ 100%, Λ=0.5; 2 reinstatement(s) @ 150%, Λ=2.0; 1 reinstatement(s) @ 100%, Λ=3.0; 4 reinstatement(s) @ 100%, Λ=4.0; 1 reinstatement(s) @ 0%, Λ=1.2.

#### A.6.4 Inuring Programme Gross → Net: QS 0.3 → Cat XoL → Stop Loss (standard programme)

*Concept:* Inuring order, gross/ceded/net reconciliation, counterparty exposure · *Evidence class:* `simulation_estimate` · *Labs:* 281–290

**Question.** What is the net retained loss distribution after a full reinsurance programme, and who are we exposed to?

Contracts apply in **inuring order**: each contract sees the loss *net of all contracts that inure to its benefit*. For a
programme QS → per-occurrence XoL → annual aggregate stop loss:
1. event loss $L$ → QS cedes $cL$, leaves $(1-c)L$;
2. XoL recovers $\min(((1-c)L - A)^+, M)$ per event (with reinstatement capacity);
3. annual net after 1–2, $N$, → stop loss recovers $\min((N - A_{SL})^+, M_{SL})$.
Reconciliation identity: $\text{gross} = \text{net} + \sum_{\text{contracts}}\text{ceded}$ in every simulated year. Order matters: placing the
XoL before the QS gives a different net and different recoveries per contract. Ceded amounts are split across reinsurers by their shares to
give **counterparty exposure** — a concentration that must be monitored (Domain 3).

**How the labs verify it.** The reconciliation identity must hold to floating-point precision in every year. Counterparty concentration is a credit-risk input.

**Variants:** standard programme; no quota share; heavy QS; high-frequency cat; thin stop loss; low attachment XoL; rare-event book; single reinsurer panel; microinsurance pool; broad panel.

#### A.6.5 Comparing Reinsurance Structures: Cost vs Tail-Risk Transfer (market average)

*Concept:* Net cost of reinsurance, TVaR reduction, Pareto-efficient structures · *Evidence class:* `simulation_estimate` · *Labs:* 291–300

**Question.** Which candidate programme buys the most tail protection per unit of expected cost?

Never optimise on premium alone. For each candidate structure $k$:
$$\text{net cost}_k = \text{premium}_k + E[\text{RIP}_k] - E[\text{recoveries}_k], \qquad \Delta TVaR_k = TVaR_\alpha(\text{gross}) - TVaR_\alpha(\text{net}_k).$$
A structure is **dominated** if another has lower net cost *and* larger TVaR reduction. The non-dominated set is the efficient frontier
of risk transfer; the choice along it depends on risk appetite and the cost of capital: buy reinsurance if
$\text{net cost} < \text{CoC}\times\Delta\text{Capital}$ (capital relief valued at the cost-of-capital rate). Premiums here are illustrative
loadings on expected recoveries — real prices come from the market.

**How the labs verify it.** QS gives proportional relief at proportional cost; high XoL layers transfer tail risk cheaply per unit of ΔTVaR — check which are efficient.

**Variants:** market average; hard market; soft market; high CoC; α=0.995; frequent cats; cheap stop loss; expensive QS; α=0.975; low CoC.

### A.7 Domain 7 — Capital Modelling & Allocation (K.1 Insurance Risk & Portfolio SDK; Labs 301–350)

Capital is a tail measure in excess of expected loss, and how it is allocated drives pricing and performance. You will
compute standalone vs diversified capital, Euler (co-TVaR) allocation with a gradient proof, compare four allocation methods, aggregate
module capitals with a correlation matrix and evaluate RORAC with governed recommendations.

#### A.7.1 Standalone vs Diversified Capital for 2 Lines (two lines)

*Concept:* Standalone risk capital, diversified capital, diversification benefit · *Evidence class:* `simulation_estimate` · *Labs:* 301–310

**Question.** How much capital do the lines need on their own versus together?

With risk capital defined as $\rho(L) = TVaR_\alpha(L) - E[L]$ (capital in excess of expected loss, which premium should cover):
$$C^{sa} = \sum_k \rho(L_k), \qquad C^{div} = \rho\Big(\sum_k L_k\Big), \qquad DB = C^{sa} - C^{div}.$$
Because TVaR is subadditive and the mean is additive, $DB \ge 0$. Exposure, expected loss and capital are different quantities:
exposure is a volume, expected loss is a mean, capital is a tail measure in excess of the mean — never confuse them (guardrails 2–3).
The basis (TVaR vs VaR, α, horizon, with or without mean) must be stated; the regulatory capital framework (Solvency II, RBC, IRA Kenya
risk-based capital) is a separate, configurable calculation.

**How the labs verify it.** Diversified capital is below the standalone sum; the benefit falls as ρ rises and vanishes for comonotonic lines.

**Variants:** two lines; three lines; four lines; strong dependence; independent; Solvency-style 99.5%; six lines; negative dependence; α=0.975; five lines.

#### A.7.2 Euler (co-TVaR) Capital Allocation from Scratch, with Gradient Check (α = 0.99)

*Concept:* Euler's theorem, Acerbi–Tasche weights, full allocation, finite-difference validation · *Evidence class:* `simulation_estimate` · *Labs:* 311–320

**Question.** How should diversified capital be allocated back to lines so the pieces add up and reflect marginal risk?

For a risk measure $\rho$ positively homogeneous of degree 1, Euler's theorem gives
$$\rho(x) = \sum_i x_i\frac{\partial\rho(x)}{\partial x_i}, \qquad RC_i = x_i\frac{\partial\rho}{\partial x_i},$$
so Euler allocations add up to the total (*full allocation*). For TVaR on a scenario sample the derivative is the co-TVaR
$RC_i = E[L_i\mid S\ge VaR_\alpha(S)]$, computed with the same Acerbi–Tasche weights used by `risk.tvar`:
weight $1/n$ on scenarios ranked above $k=\lceil\alpha n\rceil$, $(k/n-\alpha)$ on rank $k$, all divided by $1-\alpha$.
**Validation**: perturb line weights $x_i\to x_i\pm h$ and difference $\rho(\sum_j x_jL_j)$ numerically — the result must match the
co-TVaR. Euler allocation is the unique allocation consistent with RORAC-based performance measurement (Tasche).

**How the labs verify it.** The allocation adds up to TVaR exactly and matches the numerical gradient; lines with heavier, more tail-dependent losses receive more.

**Variants:** α=0.99, h=0.0001; α=0.995, h=0.0001; α=0.975, h=0.0001; α=0.95, h=0.0001; α=0.99, h=1e-05; α=0.999, h=0.0001; α=0.98, h=0.0001; α=0.9, h=0.0001; α=0.99, h=5e-05; α=0.995, h=2e-05.

#### A.7.3 Allocation Methods Compared: Proportional, Incremental, Euler, Shapley (3 lines, mild)

*Concept:* Properties of capital allocation methods, full allocation, cooperative-game view · *Evidence class:* `simulation_estimate` · *Labs:* 321–330

**Question.** Different allocation methods give different line-level capital — which properties does each satisfy?

Let $\rho(T)$ be the capital of a coalition $T$ of lines.
- **Proportional**: $\rho(N)\,\rho(\{i\})/\sum_j\rho(\{j\})$ — adds up; ignores dependence.
- **Incremental (marginal)**: $\rho(N) - \rho(N\setminus\{i\})$ — reflects dependence but generally **does not** add up.
- **Euler**: $x_i\partial\rho/\partial x_i$ — adds up for homogeneous $\rho$; marginal at the infinitesimal level.
- **Shapley**: $\phi_i = \sum_{T\subseteq N\setminus\{i\}}\frac{|T|!(n-|T|-1)!}{n!}\big(\rho(T\cup\{i\})-\rho(T)\big)$ — adds up (efficiency),
symmetric, but requires $2^n$ coalition evaluations.
No method is "correct"; choose by purpose (pricing, performance, limit setting) and document the choice.

**How the labs verify it.** Euler, Shapley and proportional add up; incremental does not. Systemic lines get more capital under Euler/Shapley than under proportional.

**Variants:** 3 lines, mild; 4 lines, mild; 4 lines, systemic; 5 lines; 3 lines, independent-ish; 6 lines; 2 lines; 5 lines, strong; 4 lines, weak; 7 lines.

#### A.7.4 Correlation-Matrix Capital Aggregation √(sᵀRs), Euler Contributions & Solvency Ratio (non-life + market + credit)

*Concept:* Standard-formula-style aggregation structure, contributions, solvency ratio, stress · *Evidence class:* `calculated` · *Labs:* 331–340

**Question.** Given module capitals and a correlation matrix, what is the aggregate requirement, who drives it, and what is the solvency ratio?

Several standard formulas aggregate module capitals $s$ with a correlation matrix $R$:
$$C = \sqrt{s^\top R s}.$$
This is exact for elliptical (e.g. normal) risks and a *convention* otherwise. Its Euler contributions are
$c_i = s_i (Rs)_i / C$, which sum to $C$. The **solvency ratio** is own funds / required capital. A capital stress reduces own funds by
the stress loss and may increase the requirement. This lab reproduces the *structure* only; it is **not** an implementation of Solvency II,
NAIC RBC or the IRA Kenya risk-based capital framework, whose module definitions, correlations and calibrations must be configured
from the applicable rules (guardrail 15).

**How the labs verify it.** Aggregated capital lies between √(Σs²) (independence) and Σs (perfect correlation). State the framework and its source when reporting.

**Variants:** non-life + market + credit; high correlation; independent modules; five modules; thin capital; one dominant module; negative correlation; perfect correlation; life + health + market; microinsurer.

#### A.7.5 Risk-Adjusted Return by Line: RORAC & a Capital-Constrained Decision (current pricing)

*Concept:* RORAC = E[profit]/allocated capital, hurdle rates, governed recommendations · *Evidence class:* `simulation_estimate` · *Labs:* 341–350

**Question.** Which lines earn their cost of capital, and what should — and should not — be concluded?

**RORAC** of line $i$ is $\text{RORAC}_i = E[\Pi_i]/RC_i$ with expected underwriting profit $E[\Pi_i]$ (premium − expected
claims − expenses, *same period, same basis*) and Euler-allocated risk capital $RC_i$. A line creates value if
$\text{RORAC}_i > h$ (hurdle = cost of capital). With Euler allocation, "grow the line with RORAC above the portfolio RORAC" is a
locally correct direction (Tasche) — but only locally: large changes alter the allocation. Do not mix accounting, underwriting and investment
profit without reconciliation, and do **not** recommend expansion just because RORAC is high: thin data, cycle effects, concentration and
strategic constraints require governance (guardrail 28).

**How the labs verify it.** Lines below the hurdle destroy value at current prices *under this model*; the decision still needs data-quality and strategic review.

**Variants:** current pricing; soft market; hard market; high hurdle; cat under-priced; liability under-priced; low hurdle; motor price war; balanced; emerging market CoC.

### A.8 Domain 8 — Portfolio Optimisation, Stress & Reverse Stress Testing (K.1 Insurance Risk & Portfolio SDK; Labs 351–400)

Portfolio decisions balance expected profit, tail risk, capital and concentration. This domain builds the
Rockafellar–Uryasev mean–CVaR LP by hand, traces efficient frontiers, adds binding business constraints with explanations, and
implements deterministic and reverse stress testing that never masquerades as forecasting.

#### A.8.1 Mean–CVaR Portfolio LP from Scratch (Rockafellar–Uryasev), λ = 0.0

*Concept:* Scenario LP linearisation of CVaR, optimality, equivalence of LP CVaR and TVaR · *Evidence class:* `exact` · *Labs:* 351–360

**Question.** How should segment sizes change to trade expected profit against tail risk?

Decision $x_j$ = scale of segment $j$; scenario profits $P_{sj}$; portfolio loss $\ell_s(x) = -\sum_j P_{sj}x_j$. Rockafellar &
Uryasev: $CVaR_\alpha(\ell) = \min_t\big\{t + \frac{1}{(1-\alpha)S}\sum_s(\ell_s - t)^+\big\}$. Introducing $u_s\ge(\ell_s-t)^+$ gives the LP
$$\max_{x,t,u}\ \mu^\top x - \lambda\Big(t + \frac{1}{(1-\alpha)S}\sum_s u_s\Big)\quad\text{s.t.}\ u_s\ge -P_s^\top x - t,\ u_s\ge0,\ lo\le x\le hi.$$
For $\lambda>0$, at the optimum $t$ is a VaR and the bracket equals the sample CVaR — which equals the Acerbi–Tasche TVaR of the
optimal loss vector. For $\lambda=0$ the CVaR term costs nothing, $t,u$ are not pinned down, and the bracket is only an **upper bound**
on CVaR (the RU function is ≥ CVaR for every $t$) — so always recompute TVaR from the optimal losses rather than reading $t$. We build the LP by hand with the dependency-free simplex and compare with `optimise_portfolio`.

**How the labs verify it.** The LP CVaR equals the sample TVaR at the optimum — a strong check that the formulation is right. Higher λ shrinks the risky segment.

**Pitfalls.** (1) Leaving t ≥ 0 by default: when the optimal VaR is negative (profits), the LP becomes wrong. (2) Forgetting the 1/((1−α)S) factor on u.

**Variants:** λ=0.0, α=0.95, S=300; λ=0.2, α=0.95, S=300; λ=0.5, α=0.95, S=300; λ=1.0, α=0.95, S=300; λ=2.0, α=0.95, S=300; λ=0.5, α=0.99, S=400; λ=0.3, α=0.9, S=250; λ=5.0, α=0.95, S=300; λ=0.8, α=0.975, S=400; λ=1.5, α=0.99, S=400.

#### A.8.2 Efficient Frontier of Expected Profit vs CVaR (3 segments)

*Concept:* Parametric frontier over λ, monotonicity, interpretation · *Evidence class:* `exact` · *Labs:* 361–370

**Question.** What is the menu of achievable (expected profit, tail risk) combinations?

Solving the mean–CVaR LP for a grid of $\lambda\ge0$ traces the efficient frontier: as $\lambda$ increases, optimal CVaR is
non-increasing and expected profit is non-increasing (both are monotone in the penalty parameter by a standard exchange argument).
The frontier is concave in the (CVaR, profit) plane for the LP formulation. Board-level risk appetite is a point on this curve:
"maximise profit subject to CVaR ≤ limit" is equivalent to choosing the matching $\lambda$ (Lagrangian duality).

**How the labs verify it.** At λ=0 the optimiser maximises expected profit (all risky segments at upper bounds); at large λ it minimises CVaR.

**Variants:** 3 segments; 4 segments; 5 segments; 2 segments; fine grid; 6 segments; coarse grid; risk-averse range; risk-seeking range; 3 segments alt.

#### A.8.3 Capital & Concentration Constraints: Binding Constraints & Explanations (capital binding)

*Concept:* Capital budget, group exposure limits, CVaR appetite limits, binding-constraint explanations · *Evidence class:* `exact` · *Labs:* 371–380

**Question.** Which constraints actually limit the optimal portfolio, and how do we explain the recommendation?

Add business constraints to the mean–CVaR LP: capital $\sum_j c_jx_j\le C$, a regional/peril group limit
$\sum_{j\in G}e_jx_j\le E_G$, and optionally an appetite constraint $CVaR\le\bar\kappa$. A constraint is **binding** if its slack is ~0 at the
optimum; only binding constraints change the decision locally (complementary slackness). The SDK returns the binding list and a
plain-language explanation so the recommendation can be reviewed; it always sets `requires_approval=True`.

**How the labs verify it.** Only binding constraints shape the answer; relaxing a non-binding one changes nothing. Infeasibility is reported explicitly.

**Variants:** capital binding; group binding; loose; appetite binding; all tight; infeasible lower bounds; moderate; tight appetite; group + capital; generous appetite.

#### A.8.4 Stress Testing the Insurer: claims inflation 15%

*Concept:* Deterministic shocks on a one-year P&L/balance sheet, loss ratio, combined ratio, solvency ratio · *Evidence class:* `illustrative` · *Labs:* 381–390

**Question.** What happens to profit, own funds and solvency under this stress?

A deterministic stress applies named shocks to a base plan:
claims $= \text{EL}\times f_{freq}\times f_{sev}\times(1+\pi_{claims})\times(1+d_{FX}\,w_{FX}) + \text{cat loss}$, premium collected
$\times$ collection factor, expenses $\times(1+\pi_{exp})$, reinsurance cost $\times$ factor, asset loss $= A\cdot D\cdot\Delta r$.
Outputs: underwriting result, loss ratio, combined ratio, own funds after the stress, required capital (optionally scaled) and the
**solvency ratio**. A hypothetical stress is not a forecast and carries no probability — the `Scenario` object refuses one.

**How the labs verify it.** Read the solvency ratio after stress against the appetite floor (e.g. 130 %); combined ratios above 100 % mean underwriting losses.

**Variants:** claims inflation 15%; currency depreciation 30%; severity shock +25%; frequency shock +20%; reinsurance cost +50%; major flood 250; rates +200bp; premium collection −15%; stagflation combo; pandemic-style.

#### A.8.5 Reverse Stress Testing: What Breaks Solvency at 1.0?

*Concept:* Searching for minimal shock combinations, plausibility, not a forecast · *Evidence class:* `illustrative` · *Labs:* 391–400

**Question.** Which plausible combinations of shocks would push the solvency ratio down to 1.0?

Reverse stress testing starts from an adverse outcome — here solvency ratio ≤ $\theta$ — and searches for shock combinations
that cause it. Normalise each factor $k$ to $s_k\in[0,1]$ between its base and a stated worst case; along a direction $d$ in the positive
orthant, bisect on $t$ such that $\text{SR}(t\,d) = \theta$. The smallest $\|s\|$ over directions identifies the "closest" breaking
combinations, which are then reviewed by experts for plausibility. Directions that never reach $\theta$ within the worst case are
reported as unreachable. Results are **narratives for management action**, not probability statements.

**How the labs verify it.** The closest combinations tell management which mix of events is most dangerous; each must be judged for plausibility.

**Variants:** SR ≤ 100%; SR ≤ 120%; SR ≤ 100%; SR ≤ 80%; SR ≤ 130%; SR ≤ 100%; SR ≤ 110%; SR ≤ 50%; SR ≤ 100%; SR ≤ 140%.

### A.9 Domain 9 — Risk Appetite, Monitoring, ALM, Investment & Model Governance (K.1 Insurance Risk & Portfolio SDK; Labs 401–450)

The operating layer of K.1: risk appetite limits with escalation and evidence, statistical early warning (CUSUM, EWMA,
PSI), asset–liability duration and currency mismatch, an ALM-aware investment LP, and the developer/governance infrastructure — model
registry with independent validation, signed idempotent webhooks and tenant isolation.

#### A.9.1 Risk Appetite Statement Evaluation & Escalation (all within appetite)

*Concept:* Quantitative limits, warning/breach statuses, missing data, evidence on every breach · *Evidence class:* `calculated` · *Labs:* 401–410

**Question.** Are we inside our risk appetite this month, and who must be told if not?

A risk appetite framework turns qualitative statements ("we will not lose more than one year's profit in a 1-in-200 year
event") into limits on metrics with a direction (max/min), a warning level, a hard limit and an escalation owner. Each evaluation must
carry the model and data versions so a breach can be reproduced; a **missing** metric is its own status (`missing_data`) — never
silently "ok". Breaches are written to the audit ledger as `risk.appetite.breached` events.

**How the labs verify it.** Every breach must have an owner and an audited event; missing data is a finding, not a pass.

**Variants:** all within appetite; solvency warning; tail breach; missing metric; multiple breaches; concentration warning; reinsurance exhaustion; liquidity; data quality; microinsurer.

#### A.9.2 Early Warning: CUSUM, EWMA and PSI Drift on shifted loss ratio

*Concept:* Change detection on loss ratios, smoothing, distribution drift · *Evidence class:* `calculated` · *Labs:* 411–420

**Question.** Has the claims experience shifted, and did the inputs to our models drift?

**CUSUM** (Page): $S_t = \max(0, S_{t-1} + x_t - \mu_0 - k)$, alarm when $S_t>h$; $k\approx\delta/2$ for a shift of size $\delta$.
It detects small persistent shifts faster than threshold rules. **EWMA** $z_t = \lambda x_t + (1-\lambda)z_{t-1}$ smooths noise.
**PSI** (population stability index) $\sum_b (p_b^{cur}-p_b^{ref})\ln(p_b^{cur}/p_b^{ref})$ measures drift of an input or score
distribution; rules of thumb: < 0.1 stable, 0.1–0.25 moderate, > 0.25 significant. An early-warning system cannot predict every
catastrophe — it flags evidence for investigation.

**How the labs verify it.** A good monitor alarms soon after the shift and rarely before it. No-shift variants test the false-alarm behaviour.

**Variants:** shift +0.08 at month 18; shift +0.05 at month 20; shift +0.12 at month 12; shift +0.0 at month 18; shift +0.04 at month 10; shift +0.1 at month 24; shift +0.06 at month 15; shift +0.0 at month 18; shift +0.15 at month 30; shift +0.07 at month 6.

#### A.9.3 Asset–Liability Position: Duration Gap, Rate Shocks & Currency Mismatch (short assets, long liabilities)

*Concept:* PV, Macaulay/modified duration, convexity, surplus sensitivity, FX open positions · *Evidence class:* `calculated` · *Labs:* 421–430

**Question.** How exposed is the insurer's surplus to interest-rate and currency moves?

With flat annual rate $i$: $PV = \sum CF_t(1+i)^{-t}$, Macaulay duration $D = \sum t\,CF_t v^t/PV$, modified duration
$D^* = D/(1+i)$, convexity $C = \sum t(t+1)CF_t v^{t+2}/PV$. Surplus $U = PV_A - PV_L$ changes approximately by
$\Delta U \approx -(D_A^*PV_A - D_L^*PV_L)\Delta i$; the duration gap $D_A - D_L\,PV_L/PV_A$ summarises it. Currency: net open position
per currency $NOP_c = A_c - L_c$ and impact $-NOP_c\cdot d_c$ for a depreciation $d_c$ of the base currency's assets in $c$ … here simplified
to a loss on net long positions. Detailed actuarial cash flows come from K.2; K.1 integrates and reports.

**How the labs verify it.** A positive duration gap means surplus falls when rates rise. Currency mismatch is often the larger risk for African insurers with USD liabilities.

**Variants:** short assets, long liabilities; matched; long assets; annuity book; general insurer; low rates; USD liabilities; zero-coupon funded; high rates; pension scheme.

#### A.9.4 Insurance Investment Allocation LP Under Duration Matching (KES government & corporate)

*Concept:* ALM-aware investment LP, duration constraint, asset-class and credit limits · *Evidence class:* `exact` · *Labs:* 431–440

**Question.** Which investment mix maximises expected return while keeping asset duration close to the liabilities?

Choose weights $w$ over asset classes to
$$\max\ r^\top w\quad\text{s.t.}\ \mathbf 1^\top w = 1,\quad |D^\top w - D_L|\le\tau,\quad lo\le w\le hi,\quad c^\top w\le\bar c,$$
where $D$ are asset durations, $D_L$ the liability duration, $\tau$ the tolerance and $c$ credit-risk weights. It is an LP, solved exactly.
This is an *integration* demo: a full investment model (credit migration, liquidity, regulatory admissibility, ALM simulation) belongs to
specialist engines. The LP output is a recommendation for the investment committee.

**How the labs verify it.** The LP optimum is at least as good as every grid point; duration matching usually binds and pushes weight into long bonds.

**Variants:** KES government & corporate; short liabilities; long liabilities; tight credit; infeasible duration; EUR portfolio; microinsurer; pension-like; wide tolerance; USD assets for USD liabilities.

#### A.9.5 Model Governance & Developer Infrastructure: Registry, Webhooks, Tenancy (cat accumulation model)

*Concept:* Independent validation, approval for specified use, signed idempotent events, tenant isolation · *Evidence class:* `exact` · *Labs:* 441–450

**Question.** Can a risk model reach production without independent review — and can events be forged or replayed?

Model governance (K.1 §15.4, §20.4): register a version with purpose, methodology, assumptions and **limitations**; submit for
validation; an **independent** validator records findings; an approver (not owner/developer) approves it for **named uses**; promotion to
production requires approval for that use; released versions are immutable; every step is a hash-chained ledger event.
Webhooks (K.1 §17.3) are signed with HMAC-SHA256 over `timestamp.body`, rejected outside a time tolerance (replay protection), and
deduplicated by idempotency key. Tenants never see each other's portfolios.

**How the labs verify it.** All forbidden actions are refused, the correct path succeeds, duplicate events are delivered once and stale/tampered webhooks fail.

**Variants:** cat accumulation model; capital model; pricing GLM; reserving model; all violations; fraud scorer; claims ETA model; ESG; mortality projection; IFRS17 RA.

### A.10 Domain 10 — Actuarial Mathematics Foundations: Distributions, MLE, Interest & Numerics (K.2 Actuarial Simulation SDK; Labs 451–500)

The mathematical core every other engine depends on. You will test distribution objects against their own densities,
fit models by maximum likelihood from scratch, verify the classical annuity identities, bootstrap and interpolate yield curves and
measure convergence of root-finding and quadrature.

#### A.10.1 The Exponential Distribution from Scratch: Density → CDF → Moments by Numerical Integration

*Concept:* Distribution primitives, pdf/cdf/ppf consistency, moments · *Evidence class:* `numerical_approximation` · *Labs:* 451–460

**Question.** Can we trust the distribution engine — does its CDF integrate its own density and do its moments match theory?

Every distribution object must satisfy internal consistency: $F(x) = \int_0^x f(t)\,dt$ (or $\sum_{k\le x}p_k$),
$F(F^{-1}(p)) = p$, and $E[X] = \int x f(x)\,dx$ equal to the closed-form mean. For the Exponential family:
$$f(x) = \tfrac1\theta e^{-x/\theta}$$
We implement the density **from the formula**, integrate it numerically (adaptive Simpson for continuous, summation for discrete),
and compare with the SDK's `cdf`, `ppf` and `mean`. This is how a model-validation team tests a library rather than trusting it.
Parameters: θ = 250.

**How the labs verify it.** All four checks must pass to 1e-6: a failing CDF check usually means a parameterisation mismatch (scale vs rate, θ vs 1/θ).

**Variants:** Exponential; Gamma; Lognormal; Weibull; Pareto II (Lomax); Generalised Pareto; Burr XII; Inverse Gaussian; Poisson; Negative Binomial.

#### A.10.2 Maximum Likelihood from Scratch: Fitting lognormal and Choosing a Model

*Concept:* Log-likelihood, Nelder–Mead MLE, AIC/BIC, KS & Anderson–Darling, parameter recovery · *Evidence class:* `calculated` · *Labs:* 461–470

**Question.** Which severity distribution fits our claims, and how confident are we in the parameters?

For data $x_1..x_n$ and density $f(x;\theta)$, the MLE maximises $\ell(\theta) = \sum_i\ln f(x_i;\theta)$. Optimising over
log-parameters keeps scale/shape parameters positive. Model comparison: $AIC = 2k - 2\ell$, $BIC = k\ln n - 2\ell$ (lower is better),
plus goodness of fit — KS statistic $D_n = \sup|F_n - F|$ and Anderson–Darling (tail-weighted). **Statistics alone do not choose the
model** (K.2 Engine 1.1): check tail behaviour, out-of-sample fit and actuarial judgement; a lognormal and a Pareto can fit the body
equally and differ by an order of magnitude at the 1-in-200 level.

**How the labs verify it.** The generating family should win on AIC for large n; for small n or similar families several models are statistically indistinguishable — read the tail quantiles.

**Variants:** lognormal, n=3000; gamma, n=3000; weibull, n=3000; pareto, n=3000; exponential, n=3000; lognormal, n=800; gamma, n=5000; lognormal, n=5000; pareto, n=4000; weibull, n=4000.

#### A.10.3 Annuities-Certain & Interest Identities at i = 0.05, n = 10

*Concept:* a_n, ä_n, m-thly and continuous annuities, increasing/decreasing annuities, amortisation · *Evidence class:* `exact` · *Labs:* 471–480

**Question.** What are the present values of standard payment streams, and do the classical identities hold numerically?

With $v=1/(1+i)$, $d=iv$, $\delta=\ln(1+i)$, $i^{(m)}=m[(1+i)^{1/m}-1]$:
$$a_{\overline n|} = \frac{1-v^n}{i},\quad \ddot a_{\overline n|} = \frac{1-v^n}{d} = (1+i)a_{\overline n|},\quad
\bar a_{\overline n|} = \frac{1-v^n}{\delta},\quad a^{(m)}_{\overline n|} = \frac{1-v^n}{i^{(m)}},$$
$$(Ia)_{\overline n|} = \frac{\ddot a_{\overline n|}-nv^n}{i},\qquad (Da)_{\overline n|} = \frac{n - a_{\overline n|}}{i},\qquad (Ia)+(Da) = (n+1)a_{\overline n|}.$$
Ordering: $a_{\overline n|} < a^{(m)}_{\overline n|} < \bar a_{\overline n|} < \ddot a_{\overline n|}$ for $i>0$ (earlier payments are worth more).
A level-payment loan $L$ amortises with payment $L/a_{\overline n|}$; the outstanding balance after $k$ payments is $P\,a_{\overline{n-k}|}$.

**How the labs verify it.** All identities hold to floating-point precision. The ordering shows the value of receiving money earlier.

**Variants:** i=0.05, n=10, m=12; i=0.12, n=20, m=12; i=0.03, n=30, m=4; i=0.08, n=5, m=2; i=0.15, n=15, m=12; i=0.065, n=25, m=12; i=0.1, n=40, m=4; i=0.01, n=10, m=12; i=0.2, n=8, m=52; i=0.0725, n=12, m=2.

#### A.10.4 Yield Curve Construction: Bootstrapping & Interpolation (upward KES curve)

*Concept:* Par-to-spot bootstrapping, log-DF vs linear vs cubic interpolation, forwards, parallel shifts · *Evidence class:* `exact` · *Labs:* 481–490

**Question.** What discount curve should value our liabilities, and how sensitive are values to the interpolation choice?

Annual-coupon par yields $c_n$ price a par bond at 1: $1 = c_n\sum_{t\le n}DF_t + DF_n$, giving the bootstrap
$$DF_n = \frac{1 - c_n\sum_{t<n}DF_t}{1+c_n},\qquad s_n = DF_n^{-1/n}-1.$$
Between pillars we must choose an interpolation: linear in spot rates, **linear in log-discount factors** (piecewise-constant forwards —
arbitrage-friendly, the default here) or a natural cubic spline on spots (smooth, but forwards can oscillate). Forward rate between
$t_1,t_2$: $(DF_{t_1}/DF_{t_2})^{1/(t_2-t_1)}-1$. Beyond the last pillar we extrapolate flat and **flag** it. Interpolation choice changes
liability values — a model-risk item to document.

**How the labs verify it.** Differences in PV between interpolators at off-pillar maturities are model risk; report the chosen method.

**Variants:** upward KES curve; flat; inverted; humped; low-rate EUR; steep; long curve; USD; beyond last pillar; two-year.

#### A.10.5 Root-Finding & Quadrature: Solving for the IRR and Integrating to Precision (bond-like)

*Concept:* Bisection vs Brent vs Newton convergence, Gauss–Legendre and adaptive Simpson accuracy · *Evidence class:* `numerical_approximation` · *Labs:* 491–500

**Question.** How do we solve actuarial equations (IRR, implied rates) and evaluate integrals reliably — and how do we know we converged?

**IRR**: solve $g(r) = \sum_t CF_t(1+r)^{-t} = 0$. Bisection halves a bracket (linear convergence, guaranteed); Newton uses
$r_{k+1} = r_k - g/g'$ (quadratic near the root, can diverge); Brent combines inverse quadratic interpolation, secant and bisection
(superlinear and guaranteed). Expose iterations and residuals, never just "the answer".
**Quadrature**: $n$-point Gauss–Legendre integrates polynomials of degree $\le 2n-1$ exactly; adaptive Simpson refines where the error
estimate $|S_{left}+S_{right}-S|/15$ is large. We integrate a known function and watch the error fall.

**How the labs verify it.** Brent converges in far fewer iterations than bisection with the same guarantee; GL error collapses rapidly for smooth integrands but only slowly for √x, whose derivative is singular at 0 — adaptive Simpson handles that case better.

**Variants:** bond-like; project; annuity purchase; deep discount; loss-making; high return; policy cash flows; insurer IRR on capital; long annuity; short.

### A.11 Domain 11 — Experience Studies, GLM Pricing, Premium & Risk Segmentation, Credibility (K.2 Actuarial Simulation SDK; Labs 501–550)

From experience to price: A/E studies with exact intervals, Poisson and Gamma GLMs implemented by IRLS, pure premium and
segmentation, gross premium and rate indication with lift/Gini validation, and credibility for thin data — essential for microinsurance and
emerging markets.

#### A.11.1 Mortality Experience Study: Exposure, Actual vs Expected & Exact Poisson Intervals (group life scheme)

*Concept:* Central exposure, A/E ratios, Garwood intervals, credibility notes · *Evidence class:* `calculated` · *Labs:* 501–510

**Question.** Is our insured lives' mortality lighter or heavier than the reference table, and how sure can we be?

For each life, central exposure $E^c$ is time at risk within the study window. Expected deaths
$E = \sum_{\text{lives}} \sum_x E^c_x\,\mu^{ref}_x$; actual deaths $A$. The ratio $A/E$ estimates the mortality multiplier relative to the
reference. Treating $A$ as Poisson, the exact (Garwood) interval for its mean is $[\chi^2_{\gamma/2}(2A)/2,\ \chi^2_{1-\gamma/2}(2A+2)/2]$;
dividing by $E$ gives the CI for $A/E$. The classical full-credibility standard (90 % probability, ±5 %) needs about 1,082 deaths —
small portfolios (microinsurance, group schemes) rarely have it, so A/E must be blended with the reference (credibility, Template 5).

**How the labs verify it.** With few deaths the interval is wide and often includes 1 even when the true multiplier differs — the reason credibility exists.

**Variants:** group life scheme; large book; heavy mortality; annuitants; microinsurance funeral; small scheme; credit life; pensioners; young workforce; mixed.

#### A.11.2 Poisson Frequency GLM by IRLS from Scratch (motor: region × use)

*Concept:* Log-link Poisson GLM, exposure offset, IRLS, standard errors, deviance · *Evidence class:* `calculated` · *Labs:* 511–520

**Question.** What are the claim-frequency relativities by rating factor, adjusting for exposure?

Claim counts $N_i\sim\text{Poisson}(\mu_i)$ with $\ln\mu_i = \ln e_i + x_i^\top\beta$ (offset = log exposure). IRLS iterates
$$z = \eta - \text{offset} + (y-\mu)\frac{d\eta}{d\mu},\quad W = \text{diag}\Big(\frac{1}{V(\mu)(d\eta/d\mu)^2}\Big),\quad \beta \leftarrow (X^\top WX)^{-1}X^\top Wz,$$
with $V(\mu)=\mu$ and $d\eta/d\mu = 1/\mu$ for the log link (so $W=\mu$). At convergence $\widehat{\text{Cov}}(\hat\beta) = (X^\top WX)^{-1}$.
Relativities $e^{\hat\beta_j}$ multiply the base-level frequency. Deviance $2\sum[y\ln(y/\mu)-(y-\mu)]$ measures fit; compare nested
models with deviance differences (χ²).

**How the labs verify it.** Estimates should be close to the truth within a few standard errors; small levels have wide SEs — a credibility issue.

**Variants:** motor: region × use; motor: age band; health: plan × gender; property: construction; small portfolio; three factors; boda-boda microinsurance; no effect factor; rare event; fleet size.

#### A.11.3 Severity GLM, Pure Premium & Risk Segmentation (motor vehicle class)

*Concept:* Gamma log-link GLM, dispersion, pure premium = frequency × severity relativities · *Evidence class:* `calculated` · *Labs:* 521–530

**Question.** What is the technical pure premium per segment, and how should the book be segmented?

Severity per claim $Y\sim\text{Gamma}$ with mean $\mu = e^{x^\top\gamma}$ and variance $\phi\mu^2$ (constant CV). The Gamma GLM's
dispersion is estimated by the Pearson statistic $\hat\phi = \frac{1}{n-p}\sum(y-\hat\mu)^2/\hat\mu^2$. With log links in both models,
$$\text{pure premium relativity}_j = e^{\hat\beta_j}\cdot e^{\hat\gamma_j},\qquad PP(\text{cell}) = \text{base frequency}\times\text{base severity}\times\prod_j\text{relativities}.$$
**Segmentation** groups cells with similar pure premium into rating classes. A GLM pure premium is a technical component; expenses, risk
and profit loads, reinsurance cost and regulatory/fairness review come after (Template 4).

**How the labs verify it.** Pure premiums should track the truth within sampling error; levels with few claims are least precise.

**Variants:** motor vehicle class; health plan; property construction; region; cover type; SME industry; high-CV severity; low-CV severity; crop type (agri); mobile phone cover.

#### A.11.4 From Technical Price to Gross Premium, Rate Indication & Segmentation Lift (motor private)

*Concept:* Expense/risk/profit loading, loss-ratio rate indication, decile lift, Gini of a pricing model · *Evidence class:* `calculated` · *Labs:* 531–540

**Question.** What gross premium should we charge, is the current rate adequate, and does our model separate risks well?

Gross premium from pure premium $P$, fixed expense $F$, variable expense ratio $V$, profit ratio $Q$, risk load $R$ and reinsurance
cost $C_{ri}$: $$G = \frac{P + F + C_{ri} + R}{1 - V - Q}.$$
**Loss-ratio rate indication**: indicated change $= LR_{projected}/LR_{permissible} - 1$ with $LR_{permissible} = 1 - V - Q - F/G$ (here
computed directly) and projected losses trended by $(1+\text{trend})^{\text{years}}$. **Segmentation quality** (out of sample): sort policies by
predicted cost, compare actual loss cost by decile (lift), and compute the ordered-Lorenz Gini — higher means better separation.
Fairness review must confirm that rating factors are lawful and not proxies for protected characteristics.

**How the labs verify it.** A useful model shows monotone-ish lift and a Gini clearly above random; a rate indication is a technical input to a governed pricing decision.

**Variants:** motor private; health individual; property SME; microinsurance; motor commercial; weak model; strong model; over-priced book; high inflation; travel.

#### A.11.5 Credibility for Thin Data: Bühlmann–Straub & Poisson–Gamma (group life schemes)

*Concept:* Structural parameters (EPV, VHM), credibility factors, Bayesian credibility · *Evidence class:* `calculated` · *Labs:* 541–550

**Question.** How much weight should a small group's own claims experience get versus the portfolio average?

Bühlmann–Straub: group $i$ in year $j$ has exposure $m_{ij}$ and loss ratio (or rate) $X_{ij}$. Estimators
$$\hat\sigma^2 = \frac{\sum_{ij}m_{ij}(X_{ij}-\bar X_i)^2}{\sum_i(n_i-1)},\qquad
\hat a = \frac{\sum_i m_i(\bar X_i-\bar X)^2 - \hat\sigma^2(r-1)}{m - \sum_i m_i^2/m},\qquad Z_i = \frac{m_i}{m_i+\hat\sigma^2/\hat a},$$
and premium $Z_i\bar X_i + (1-Z_i)\hat\mu$. If $\hat a\le0$ the groups are statistically indistinguishable and $Z=0$.
**Poisson–gamma**: prior $\lambda\sim\Gamma(\alpha,\beta)$, $N\mid\lambda\sim\text{Poisson}(\lambda E)$ ⇒ posterior mean
$\frac{\alpha+N}{\beta+E} = Z\frac{N}{E}+(1-Z)\frac{\alpha}{\beta}$ with $Z=E/(E+\beta)$ — Bayes and Bühlmann coincide. Credibility does
not create data; it rationally blends what little there is.

**How the labs verify it.** Large groups get Z near 1; small groups lean on the collective. Credibility typically beats both extremes on average.

**Variants:** group life schemes; SME health groups; few groups; homogeneous; heterogeneous; microinsurance cooperatives; fleet schemes; two years only; agri groups; large book.

### A.12 Domain 12 — Claims Reserving: Chain Ladder, BF, Cape Cod, Mack & Bootstrap (K.2 Actuarial Simulation SDK; Labs 551–600)

The reserving engine, validated against the public RAA triangle (chain-ladder IBNR 52,135; Mack total S.E. 26,909).
You will implement deterministic and stochastic methods from scratch and quantify method sensitivity — K.2 calculates reserves; K.1 only
consumes them for portfolio risk.

#### A.12.1 Chain Ladder from Scratch on the RAA reference triangle

*Concept:* Triangles, link ratios, volume-weighted factors, CDFs, ultimates, IBNR · *Evidence class:* `exact` · *Labs:* 551–560

**Question.** How much more will the claims in these accident years cost before they are settled?

Cumulative claims $C_{ij}$ (origin $i$, development $j$). Volume-weighted age-to-age factors
$$\hat f_j = \frac{\sum_{i}C_{i,j+1}}{\sum_i C_{ij}}\quad(\text{over origins observed at } j+1),\qquad CDF_j = \prod_{k\ge j}\hat f_k\times\text{tail},$$
ultimate $\hat U_i = C_{i,d_i}\cdot CDF_{d_i}$ and reserve (IBNR in the broad sense) $\hat U_i - C_{i,d_i}$. Assumptions: future development of
each origin is proportional to its latest diagonal with the same factors (no calendar-year effects, stable mix, stable handling). On the public
RAA triangle the chain-ladder total reserve is **52,135** (Mack 1993; R `ChainLadder`), which validates any implementation.

**How the labs verify it.** On RAA the total must equal 52,135. On synthetic data the chain-ladder total is close to the truth when the pattern is stable.

**Variants:** the RAA reference triangle; synthetic triangle 1; synthetic triangle 2; synthetic triangle 3; synthetic triangle 4; synthetic triangle 5; synthetic triangle 6; synthetic triangle 7; synthetic triangle 8; synthetic triangle 9.

#### A.12.2 Bornhuetter–Ferguson & Cape Cod (ELR 0.6) on RAA

*Concept:* A priori expected losses, percent unreported, data-driven ELR · *Evidence class:* `exact` · *Labs:* 561–570

**Question.** When recent years have little development, how do we stabilise the reserve with prior expectations?

**BF**: $\hat U_i = C_{i,d_i} + (1 - 1/CDF_{d_i})\cdot ELR\cdot P_i$ — the unreported share $(1-1/CDF)$ of an *a priori* expected
ultimate ($ELR\times$ premium) is added to actual reported claims. Immature years lean on the prior; mature years on actuals.
**Cape Cod** estimates the ELR from the data: $\widehat{ELR} = \sum_iC_{i,d_i}\big/\sum_iP_i/CDF_{d_i}$ (claims over "used-up" premium),
then applies BF. Chain ladder is the special case "trust the data fully"; BF is less sensitive to a lucky/unlucky first diagonal. All three are
standard; none is universally superior — compare them.

**How the labs verify it.** BF's response to a shock in an immature year is the shock itself; chain ladder leverages it by the CDF — a key reason to use BF for young years.

**Variants:** RAA, ELR 0.6; RAA, ELR 0.5; RAA, ELR 0.65; synthetic 10×10, ELR 0.62; synthetic 8×8, ELR 0.7; synthetic slow pattern, ELR 0.62; synthetic fast pattern, ELR 0.62; synthetic noisy, ELR 0.6; synthetic 12×12, ELR 0.65; RAA pessimistic prior, ELR 0.8.

#### A.12.3 Mack Standard Errors from Scratch on RAA

*Concept:* Distribution-free chain-ladder variance: process + parameter error, total with covariance · *Evidence class:* `calculated` · *Labs:* 571–580

**Question.** How uncertain is the chain-ladder reserve?

Mack (1993): $E[C_{i,j+1}\mid C_{i,j}] = f_jC_{ij}$, $\operatorname{Var}(C_{i,j+1}\mid C_{ij}) = \sigma_j^2C_{ij}$, origins independent.
$$\hat\sigma_j^2 = \frac{1}{n_j-1}\sum_i C_{ij}\Big(\frac{C_{i,j+1}}{C_{ij}}-\hat f_j\Big)^2,\quad \hat\sigma^2_{n-2} = \min\Big(\frac{\hat\sigma^4_{n-3}}{\hat\sigma^2_{n-4}},\hat\sigma^2_{n-4},\hat\sigma^2_{n-3}\Big),$$
$$\widehat{mse}(\hat R_i) = \hat C_{in}^2\sum_{k=d_i}^{n-2}\frac{\hat\sigma_k^2}{\hat f_k^2}\Big(\frac1{\hat C_{ik}}+\frac1{\sum_{j\le n-2-k}C_{jk}}\Big),$$
and the total adds $\sum_{i<l}\hat C_{in}\hat C_{ln}\sum_k\frac{2\hat\sigma_k^2/\hat f_k^2}{\sum_jC_{jk}}$ (shared parameter error). Reference (R
`MackChainLadder(RAA)`): total S.E. **26,909**, 1990 origin **24,566**.

**How the labs verify it.** Per-origin S.E. grows for younger origins; the total CV summarises reserve uncertainty for capital and IFRS 17 risk adjustment inputs.

**Variants:** RAA; synthetic triangle 1; synthetic triangle 2; synthetic triangle 3; synthetic triangle 4; synthetic triangle 5; synthetic triangle 6; synthetic triangle 7; synthetic triangle 8; synthetic triangle 9.

#### A.12.4 ODP Bootstrap Reserve Distribution (1000 sims, seed 1) on RAA

*Concept:* Over-dispersed Poisson residual bootstrap, process variance, percentiles, reproducibility · *Evidence class:* `simulation_estimate` · *Labs:* 581–590

**Question.** What is the full distribution of the reserve — not just its mean and standard error?

England & Verrall (2002): fit chain ladder, back out fitted incrementals $m_{ij}$, compute Pearson residuals
$r_{ij} = (I_{ij}-m_{ij})/\sqrt{m_{ij}}$, scale $\hat\phi = \sum r^2/(N-p)$ with $p = 2n-1$. Each bootstrap iteration resamples
bias-adjusted residuals $r\sqrt{N/(N-p)}$, rebuilds a pseudo-triangle $I^* = m + r^*\sqrt m$, refits chain ladder (parameter error) and draws
future incrementals from a Gamma with mean $m$ and variance $\hat\phi m$ (process error). The result is a **simulation estimate** of the reserve
distribution, reproducible from its seed; its mean should be close to the chain-ladder reserve and its S.D. of the same order as Mack's.

**How the labs verify it.** The bootstrap distribution is right-skewed (99.5th percentile far above the mean) — something a mean ± S.E. summary hides.

**Variants:** RAA; RAA; synthetic 10×10; synthetic 8×8; synthetic noisy; synthetic smooth; synthetic 12×12; RAA small run; synthetic slow; synthetic 9×9.

#### A.12.5 Reserving Diagnostics: Factor Selection, Tail Factors & Method Sensitivity (RAA)

*Concept:* Simple vs volume-weighted factors, exclude high/low, latest-n, curve-fit tails · *Evidence class:* `calculated` · *Labs:* 591–600

**Question.** How much does the reserve depend on judgement calls in factor selection and the tail?

Alternative factor estimators: volume-weighted $\sum C_{j+1}/\sum C_j$; simple average of link ratios (more weight to small
origins); excluding the highest and lowest ratio (robustness); latest-$n$ origins (responsiveness to change). A **tail factor** extends
development beyond the triangle; exponential decay fits $\ln(f_j-1) = a + bj$ to the last factors and multiplies $\prod_k(1+e^{a+bk})$ for
future $k$. Reporting the reserve range across defensible selections is part of documenting method sensitivity — never just keep the most
recent factors because they are recent (K.2 Engine 4.5).

**How the labs verify it.** The spread across selections is a minimum statement of method uncertainty; it complements (not replaces) stochastic S.E.

**Variants:** RAA; RAA; synthetic 10×10; synthetic slow tail; synthetic noisy; synthetic 12×12; synthetic short; synthetic fast; synthetic trend; synthetic 11×11.

### A.13 Domain 13 — Life Contingencies, Mortality Modelling, Longevity & Pensions (K.2 Actuarial Simulation SDK; Labs 601–650)

Life actuarial mathematics built from a stated (synthetic) Gompertz–Makeham basis: survival functions, assurances and annuities
with their exact identities, equivalence-principle premiums and reserves, Lee–Carter longevity projection and joint-life pension liabilities on a
yield curve.

#### A.13.1 Life Tables from a Gompertz–Makeham Law: Survival, Deferred Death & Expectation of Life (A=0.0005, B=3e-05, c=1.1)

*Concept:* μ_x = A + Bcˣ, ₜpₓ, ₜqₓ, u|tqx, curtate and complete expectation of life · *Evidence class:* `exact` · *Labs:* 601–610

**Question.** What are survival probabilities and life expectancy implied by the mortality basis?

Gompertz–Makeham force of mortality $\mu_x = A + Bc^x$ integrates in closed form:
$${}_tp_x = \exp\Big(-At - \frac{Bc^x(c^t-1)}{\ln c}\Big),\qquad q_x = 1-{}_1p_x.$$
A life table with radix $l_{x_0}$ has $l_{x+1} = l_x(1-q_x)$, ${}_tp_x = l_{x+t}/l_x$, deferred probability ${}_{u|t}q_x = {}_up_x - {}_{u+t}p_x$,
curtate expectation $e_x = \sum_{k\ge1}{}_kp_x$ and complete expectation $\mathring e_x \approx e_x + \tfrac12$ (UDD). The table here is
**synthetic** — generated from a stated law — not a published population or insured-lives table.

**How the labs verify it.** eₓ falls with age and with heavier mortality (larger A or B). All routes to ₜpₓ agree to 1e-9.

**Variants:** x=40, t=10, B=3e-05; x=65, t=20, B=3e-05; x=30, t=25, B=5e-05; x=50, t=15, B=2e-05; x=25, t=40, B=4e-05; x=80, t=10, B=3e-05; x=60, t=25, B=1.5e-05; x=20, t=30, B=8e-05; x=0, t=60, B=3e-05; x=45, t=35, B=2.5e-05.

#### A.13.2 Assurances & Life Annuities by Explicit Summation (age 40, i = 0.05)

*Concept:* A_x, ä_x, term/endowment/pure endowment, UDD continuous and m-thly adjustments, increasing assurance · *Evidence class:* `exact` · *Labs:* 611–620

**Question.** What is the expected present value of each standard life benefit, and do the actuarial identities hold?

With curtate future lifetime $K_x$: $A_x = E[v^{K+1}] = \sum_k v^{k+1}{}_kp_xq_{x+k}$, $\ddot a_x = \sum_k v^k{}_kp_x$, and the
fundamental identity $A_x = 1 - d\,\ddot a_x$. Term $A^1_{x:\overline n|}$, pure endowment ${}_nE_x = v^n{}_np_x$, endowment
$A_{x:\overline n|} = A^1_{x:\overline n|} + {}_nE_x = 1 - d\,\ddot a_{x:\overline n|}$. Under UDD: $\bar A_x = \frac{i}{\delta}A_x$ and
$\ddot a^{(m)}_x = \alpha(m)\ddot a_x - \beta(m)$. Increasing assurance $(IA)_x = \sum_k (k+1)v^{k+1}{}_kp_xq_{x+k}$.

**How the labs verify it.** All identities hold to ~1e-12. Higher interest lowers both A and ä; older ages raise A and lower ä.

**Variants:** x=40, i=0.05, n=20; x=30, i=0.04, n=30; x=50, i=0.06, n=15; x=65, i=0.05, n=10; x=25, i=0.08, n=35; x=45, i=0.1, n=20; x=60, i=0.03, n=25; x=35, i=0.12, n=25; x=55, i=0.07, n=10; x=20, i=0.06, n=45.

#### A.13.3 Premiums & Reserves: Equivalence Principle, Prospective = Retrospective, Recursion (standard)

*Concept:* Net & gross premiums, policy values, Fackler recursion · *Evidence class:* `exact` · *Labs:* 621–630

**Question.** What premium makes the contract fair on the basis, and what reserve must be held at each duration?

**Equivalence principle**: EPV(premiums) = EPV(benefits [+ expenses]). Net annual premium for whole life:
$P = A_x/\ddot a_x$; for an $n$-year endowment $P = A_{x:\overline n|}/\ddot a_{x:\overline n|}$. Gross premium with initial expense $I$,
renewal expense $e$ of premium and per-policy $c$: $G\ddot a = SA + I + eG(\ddot a-1) + c\ddot a$.
**Prospective reserve** ${}_tV = S\,A_{x+t} - P\,\ddot a_{x+t}$; **retrospective** ${}_tV = (P\ddot a_{x:\overline t|} - S A^1_{x:\overline t|})/{}_tE_x$;
they are equal when premiums are on the same basis. Recursion (Fackler): $({}_tV + P)(1+i) = q_{x+t}S + p_{x+t}\,{}_{t+1}V$.
Mathematical valuation is separate from commercial pricing decisions.

**How the labs verify it.** Prospective and retrospective reserves coincide; reserves grow with duration because level premiums pre-fund rising mortality.

**Variants:** standard; young life; older life; high interest; low interest; credit life; funeral cover; long duration; short endowment; group-type.

#### A.13.4 Longevity: Lee–Carter Fit, Forecast & Annuity Value Sensitivity (improvement 0.015)

*Concept:* log m = a + b k, SVD fit, random walk with drift, simulated paths, annuity impact · *Evidence class:* `prediction` · *Labs:* 631–640

**Question.** How much would mortality improvement raise the cost of annuities and pensions?

Lee–Carter: $\ln m_{x,t} = a_x + b_xk_t + \varepsilon_{x,t}$ with $\sum_xb_x = 1$, $\sum_tk_t=0$. Fit: $a_x$ = row means; the first
singular vectors of the centred matrix give $b_x$, $k_t$ (rescaled). Forecast $k_t$ as a random walk with drift
$\hat\delta = (k_T-k_1)/(T-1)$ and innovation S.D. $\hat s$. Central projection $\ln m_{x,T+h} = a_x + b_x(k_T + h\hat\delta)$ — **not** a
prediction of fact: parameter, model and data uncertainty (especially at old ages with sparse data) must be reported. Longevity risk
for an annuity book: recompute $\ddot a_{65}$ on improved mortality ($q_x \approx 1-e^{-m_x}$).

**How the labs verify it.** Improvement of 0.015 a year raises ä65 materially within a decade — the core of longevity risk for annuity writers and pension funds.

**Variants:** improvement 1.5%, noise 0.03; improvement 1.0%, noise 0.03; improvement 2.5%, noise 0.03; improvement 2.0%, noise 0.01; improvement 2.0%, noise 0.06; improvement 0.5%, noise 0.02; improvement 3.0%, noise 0.04; improvement 1.5%, noise 0.08; improvement 1.2%, noise 0.02; improvement 1.8%, noise 0.05.

#### A.13.5 Joint Lives, Last Survivor & a Pension Liability on a Yield Curve (retiree couple)

*Concept:* ä_xy, ä_{x̄ȳ}, reversionary annuities, cohort pension PV on spot curve · *Evidence class:* `exact` · *Labs:* 641–650

**Question.** What does a pension with a spouse's benefit cost, and what is the scheme's liability on today's curve?

For independent lives $(x),(y)$: ${}_tp_{xy} = {}_tp_x\,{}_tp_y$, $\ddot a_{xy} = \sum v^t{}_tp_{xy}$, last survivor
$\ddot a_{\overline{xy}} = \ddot a_x + \ddot a_y - \ddot a_{xy}$, reversionary annuity to $(y)$ after $(x)$'s death $a_{x|y} = a_y - a_{xy}$.
A pension of $P$ to the member plus a fraction $\omega$ continuing to the spouse costs
$P\big[\ddot a_x + \omega(\ddot a_y - \ddot a_{xy})\big]$ at a flat rate. A scheme liability discounts expected cash flows on the **spot curve**:
$L = \sum_t CF_t\,DF(t)$, $CF_t = P\,{}_tp_x + \omega P({}_tp_y - {}_tp_{xy})$. Independence of spouses' lifetimes is an assumption (in reality
lifetimes are positively dependent — the 'broken heart' effect).

**How the labs verify it.** The spouse benefit adds the reversionary value; discounting on an upward-sloping curve lowers the liability versus a flat rate equal to the short rate.

**Variants:** retiree couple; older couple; full reversion; no spouse benefit; younger spouse; flat curve; inverted curve; early retirement; same-age couple; low-rate EUR.

### A.14 Domain 14 — Health & Disability Multi-State Models, Lapse, Persistency & Customer Retention (K.2 Actuarial Simulation SDK; Labs 651–700)

Multi-state models for health and disability (matrix exponentials and Kolmogorov equations), disability income EPVs, and
policyholder behaviour with survival analysis — Kaplan–Meier, Cox proportional hazards and competing risks — supporting persistency
assumptions and customer retention analysis.

#### A.14.1 Healthy–Sick–Dead Transition Probabilities: Matrix Exponential vs RK4 vs Euler (income protection)

*Concept:* Kolmogorov forward equations, generator matrices, numerical ODE accuracy · *Evidence class:* `numerical_approximation` · *Labs:* 651–660

**Question.** What is the probability a healthy life is sick, recovered or dead after t years?

A continuous-time Markov model has generator $Q$ (off-diagonal intensities $\mu^{ij}\ge0$, rows summing to 0). Transition
probabilities solve Kolmogorov's forward equations $\frac{d}{dt}P(t) = P(t)Q$, $P(0)=I$. For constant intensities $P(t) = e^{Qt}$
(matrix exponential). Numerically: Euler $P_{k+1} = P_k(I + hQ)$ is first order; RK4 is fourth order. Checks: rows of $P$ sum to 1,
entries in [0,1], the dead state is absorbing. Clinical diagnosis is out of scope — the model handles *insurance states*.

**How the labs verify it.** RK4 matches the exponential to 1e-9; Euler is visibly less accurate — a reminder to report numerical method and step size.

**Variants:** income protection; long-term care; short-term disability; chronic illness; hospitalisation; critical illness; high recovery; elderly; young workforce; long horizon.

#### A.14.2 Disability Income EPV with Age-Dependent Incidence (income protection 40)

*Concept:* EPV of sickness annuities and transition benefits in a multi-state model · *Evidence class:* `numerical_approximation` · *Labs:* 661–670

**Question.** What is the expected present value of a disability income benefit for a healthy life aged 40?

In the healthy–sick–dead model with age-dependent incidence $\sigma(x) = \sigma_0 c_\sigma^{x-40}$, recovery $\rho$, mortality
$\mu_H(x)$ (GM) and extra mortality while sick, the EPV of a continuous benefit of 1 p.a. while sick is
$$\bar a^{HS}_x = \int_0^T e^{-\delta t}\,{}_tp_x^{HS}\,dt,$$
and a lump sum on falling sick is $\int_0^T e^{-\delta t}\,{}_tp_x^{HH}\,\sigma(x+t)\,dt$. Transition probabilities come from integrating the
forward equations step by step (age-dependent, so no closed form). A waiting period $w$ multiplies (approximately, constant exit rate)
by $e^{-(\rho+\mu_S) w}$. We cross-check the SDK's integral with an independent monthly discrete-time calculation.

**How the labs verify it.** EPVs rise with incidence and fall with recovery; the waiting period removes short claims, which dominate when recovery is fast.

**Variants:** income protection 40; income protection 30; manual workers; slow recovery; high discount; older entrants; short term; long waiting period; group scheme; LTC-like.

#### A.14.3 Kaplan–Meier Lapse Curves with Greenwood Intervals (savings product)

*Concept:* Censoring, product-limit estimator, Greenwood variance, log–log CI, median · *Evidence class:* `calculated` · *Labs:* 671–680

**Question.** What share of policies remain in force by duration, accounting for policies still active at the study date?

With distinct lapse times $t_1<t_2<\dots$, at-risk counts $n_i$ and lapses $d_i$:
$$\hat S(t) = \prod_{t_i\le t}\Big(1-\frac{d_i}{n_i}\Big),\qquad \widehat{\operatorname{Var}}\,\hat S(t) = \hat S(t)^2\sum_{t_i\le t}\frac{d_i}{n_i(n_i-d_i)}\ \ (\text{Greenwood}).$$
Policies still in force at the study end are **censored** — they contribute to $n_i$ until censoring and are never counted as lapses. The
log–log interval $\hat S^{\exp(\pm z\,se/(\hat S\ln\hat S))}$ stays inside [0,1]. Ignoring censoring (e.g. computing "lapsed / issued") biases
persistency downwards.

**How the labs verify it.** KM tracks the true survival within its CI; the naive ratio differs, increasingly so as censoring grows.

**Variants:** savings product; term life; microinsurance (high lapse); health annual; funeral cover; heavy censoring; light censoring; small study; motor renewals; pension plan.

#### A.14.4 Customer Retention Drivers with a Cox Model (mobile-money monthly payers)

*Concept:* Partial likelihood, Breslow ties, Newton–Raphson, hazard ratios, proportional hazards · *Evidence class:* `calculated` · *Labs:* 681–690

**Question.** Which policy features are associated with faster lapse, and by how much?

Cox model: $h(t\mid x) = h_0(t)e^{x^\top\beta}$. The partial likelihood (Breslow ties)
$$\ell(\beta) = \sum_{t_i}\Big[\sum_{j\in D_i}x_j^\top\beta - d_i\ln\sum_{j\in R_i}e^{x_j^\top\beta}\Big]$$
is maximised by Newton–Raphson with score $U = \sum_i[\sum_{D_i}x_j - d_i\bar x_i]$ and information from weighted covariances over risk sets.
$e^{\beta}$ is the **hazard ratio**. Associations are not causal effects; features must be lawful and fair (do not infer sensitive traits).
Retention actions based on such models belong to a governed process.

**How the labs verify it.** The estimated hazard ratio should bracket the truth; a feature with HR > 1 is associated with faster lapse (lower retention).

**Variants:** mobile-money monthly payers; bancassurance channel; no effect; strong effect; large study; small effect; protective feature; high lapse book; small sample; agent-sold.

#### A.14.5 Persistency Projection & Competing Risks: Lapse vs Death (term life)

*Concept:* Dependent decrement projection, Aalen–Johansen cumulative incidence, retention curves · *Evidence class:* `calculated` · *Labs:* 691–700

**Question.** How many policies will remain in force, and what share of exits will be lapses rather than deaths?

With dependent annual rates $q^{(d)}_t$ (death) and $q^{(l)}_t$ (lapse, applied to survivors), in-force evolves as
$l_{t+1} = l_t(1-q^{(d)}_t)(1-q^{(l)}_t)$. With competing risks, the probability of exiting by cause $k$ by time $t$ is the **cumulative
incidence** $F_k(t) = \sum_{t_i\le t}\hat S(t_i^-)\,d_{ik}/n_i$ (Aalen–Johansen), which — unlike $1-\text{KM}$ treating other causes as
censored — never overstates a cause. Identity: $\sum_kF_k(t) = 1 - \hat S_{all}(t)$.

**How the labs verify it.** CIFs sum to the all-cause exit probability; 1−KM for one cause is biased upward whenever the competing cause is material.

**Variants:** term life; savings; microinsurance; older lives; death-dominated; credit life; funeral; health; pension savings; high churn digital.

### A.15 Domain 15 — Aggregate Loss, Monte Carlo & Variance Reduction, Economic Scenarios, IFRS 17 Support (K.2 Actuarial Simulation SDK; Labs 701–750)

The simulation engines: compound-loss moments and Monte Carlo with policy terms, Panjer vs FFT vs MC, a measured variance-
reduction shoot-out, short-rate ESGs validated against closed-form prices, and IFRS 17 fulfilment-cash-flow, risk-adjustment and CSM
calculation support.

#### A.15.1 Compound Loss Moments & Monte Carlo with Policy Terms (N ~ Poisson(3), X ~ Lognormal(8,1))

*Concept:* E[S] = E[N]E[X], Var[S] = E[N]Var[X] + Var[N]E[X]², deductibles and per-occurrence limits · *Evidence class:* `simulation_estimate` · *Labs:* 701–710

**Question.** What are the mean and variability of annual aggregate losses, and how do policy terms change them?

For $S = \sum_{i=1}^NX_i$ with i.i.d. severities independent of $N$:
$$E[S] = E[N]E[X],\qquad \operatorname{Var}[S] = E[N]\operatorname{Var}[X] + \operatorname{Var}[N]E[X]^2.$$
Over-dispersed frequency (negative binomial) inflates the second term. With a per-claim deductible $d$ and limit $u$, the payment per claim
is $Y = \min((X-d)^+, u)$ and $E[Y] = E[X\wedge(d+u)] - E[X\wedge d]$ (limited expected values) — exact for the lognormal. A Monte Carlo
estimate of $E[S]$ must land within a few standard errors of the formula; it is labelled a simulation estimate.

**How the labs verify it.** Means agree within Monte Carlo error; policy terms reduce expected cost by exactly the LEV difference.

**Variants:** Poisson(3), Lognormal(8,1); NB(2,1.5), Lognormal(8,1); Poisson(0.8), Lognormal(8.2,0.7); Poisson(10), Gamma(2,1500); NB(5,0.5), Weibull(1.3,4000); Poisson(2), Pareto(3.5,5000); Binomial(50,0.05), Lognormal(7.5,0.8); Poisson(25), Exp(800); NB(1,4), Gamma(3,500); Poisson(5), Lognormal(9,1.2).

#### A.15.2 Panjer Recursion vs FFT vs Monte Carlo (span h = 50.0, rounding discretisation)

*Concept:* (a,b,0) recursion, characteristic-function inversion, discretisation & truncation error, stop-loss premiums · *Evidence class:* `numerical_approximation` · *Labs:* 711–720

**Question.** Which aggregate-loss method should we use, and how accurate are they?

Discretise severity on $\{0,h,2h,\dots\}$ (rounding or mean-preserving). For (a,b,0) frequencies (Poisson, NB, binomial),
**Panjer**: $g_0 = P_N(f_0)$, $g_s = \frac{1}{1-af_0}\sum_{j=1}^s(a+\tfrac{bj}{s})f_jg_{s-j}$ — exact for the discretised severity, $O(s^2)$.
**FFT**: $\hat g = P_N(\hat f)$ on a padded grid, $O(m\log m)$; wrap-around error is controlled by padding. **Monte Carlo** has sampling error
$\propto 1/\sqrt n$. The only error of Panjer/FFT is discretisation (span $h$) and truncation (grid length). Stop-loss premium
$E[(S-d)^+] = \sum_s(sh-d)^+g_s$ follows directly from the pmf.

**How the labs verify it.** Panjer and FFT agree to ~1e-10 on the same grid; their difference from the exact mean is discretisation error of order h.

**Variants:** Poisson(3) × Gamma(2,1000); Poisson(3) × Gamma(2,1000); NB(2,1.5) × Lognormal(7,0.8); Binomial(20,0.1) × Exp(2000); Poisson(8) × Weibull(1.5,600); Poisson(1) × Pareto(4,3000); NB(4,0.5) × Gamma(1.5,800); Poisson(12) × Lognormal(6,0.6); Poisson(0.5) × Lognormal(9,0.9); Binomial(100,0.03) × Gamma(3,400).

#### A.15.3 Variance Reduction Shoot-Out for an Excess-of-Loss Expectation (low deductible)

*Concept:* Crude MC, antithetic, stratified, Latin hypercube, randomised QMC, control variates — measured VRF · *Evidence class:* `simulation_estimate` · *Labs:* 721–730

**Question.** How do we get a more precise simulation answer for the same computing budget — and prove it?

Target $\theta = E[(X-d)^+]$ with $X = e^{\mu+\sigma Z}$ (lognormal), known exactly via limited expected values, so every
estimator's error is measurable. Variance-reduction factor $VRF = (se_{crude}/se_{method})^2$ at equal sample size:
- **antithetic** $(U, 1-U)$ — effective for monotone payoffs;
- **stratified** sampling on $U$ — removes between-strata variance;
- **Latin hypercube** — stratifies every margin;
- **randomised QMC** (Halton + random shift) — low-discrepancy points with an honest error from independent replicates;
- **control variate** $X$ itself with known mean $e^{\mu+\sigma^2/2}$: $\hat\theta - b(\bar X - E X)$.
Each must be unbiased (or have bias that vanishes fast) — check against the exact value.

**How the labs verify it.** Stratified and RQMC typically give large VRFs in one dimension; the control variate's gain falls as d rises (lower correlation). For deep layers (P(X>d) of a few tenths of a percent) every uniform-sampling method can do *worse* than crude MC — the deep-excess variant shows it — and importance sampling (shifting mass into the tail) is the appropriate tool.

**Variants:** low deductible; at-the-money; high layer; light tail; heavy tail; near-zero deductible; moderate; cat-like; small claims; deep excess.

#### A.15.4 Economic Scenario Generator: Vasicek Short Rates vs Closed-Form Bond Prices

*Concept:* Exact simulation, zero-coupon bond prices, moments, correlated equity/inflation/FX scenarios · *Evidence class:* `simulation_estimate` · *Labs:* 731–740

**Question.** Do the simulated interest-rate scenarios reproduce the model's own analytical prices — and what do correlated scenarios look like?

**Vasicek** $dr = a(b-r)dt+\sigma dW$: $r_{t+\Delta}\mid r_t\sim N\big(b+(r_t-b)e^{-a\Delta},\ \sigma^2\frac{1-e^{-2a\Delta}}{2a}\big)$; bond price
$P(0,T) = A(T)e^{-B(T)r_0}$, $B=(1-e^{-aT})/a$. **CIR** $dr = a(b-r)dt+\sigma\sqrt r\,dW$: exact non-central χ² transitions; positive rates when
$2ab\ge\sigma^2$ (Feller). Pathwise discount factors $e^{-\int r}$ averaged over paths must reproduce $P(0,T)$ (up to MC and time-step
error). A correlated-economy generator adds equity returns, AR(1) inflation and FX depreciation with a given correlation. Scenarios illustrate
possible outcomes under stated assumptions — **not forecasts**.

**How the labs verify it.** Simulated bond prices match the model's closed form; this is a validation of the generator, not evidence the model describes real rates.

**Variants:** Vasicek a=0.3 b=0.05 σ=0.01; Vasicek a=0.5 b=0.12 σ=0.02; CIR a=0.5 b=0.05 σ=0.1; CIR a=0.8 b=0.1 σ=0.15; Vasicek a=0.1 b=0.04 σ=0.015; CIR a=0.3 b=0.06 σ=0.05; Vasicek a=1.0 b=0.08 σ=0.03; CIR a=1.2 b=0.09 σ=0.12; Vasicek a=0.2 b=0.025 σ=0.008; CIR a=0.4 b=0.13 σ=0.2.

#### A.15.5 IFRS 17 Calculation Support: Fulfilment Cash Flows, Risk Adjustment & CSM (profitable term group)

*Concept:* PV of future cash flows, RA by cost of capital and confidence level, CSM at initial recognition, roll-forward, onerous groups · *Evidence class:* `calculated` · *Labs:* 741–750

**Question.** For this group of contracts, what are the fulfilment cash flows, risk adjustment and contractual service margin?

General Measurement Model building blocks (calculation support only — accounting policy, grouping and judgements are the insurer's):
**PV of future cash flows** = PV(outflows) − PV(inflows) on the locked-in or current curve. **Risk adjustment** by an approved method: cost of
capital $RA = \text{CoC}\sum_t \text{Capital}_t\,DF(t+1)$, or confidence level $RA = q_\gamma(PV) - E[PV]$ with the implied confidence level
disclosed. **Fulfilment cash flows** FCF = PV + RA. At initial recognition $CSM = \max(0, -FCF)$; if FCF > 0 the group is **onerous** and a loss
component is recognised. Roll-forward each period: accrete interest at the locked-in rate, adjust for future-service changes, release
$CSM\times\frac{\text{units provided}}{\text{units provided} + \text{remaining}}$.

**How the labs verify it.** Profitable groups have negative FCF and a positive CSM released over the coverage period; onerous groups recognise a loss component immediately.

**Variants:** profitable term group; thin margin; onerous group; older lives; long term; high CoC; credit life; low rates; high lapse; funeral group.

### A.16 Domain 16 — Claims Triage, Prioritisation, SLA Clocks & Sequencing (K.3 Claims Optimization SDK; Labs 751–800)

The decision layer of claims operations: transparent priority scores, safety and statutory rules enforced before scoring,
property-tested guardrails, AHP-derived weights, business-day SLA clocks with validated jurisdiction profiles, and provably optimal
single-server sequencing.

#### A.16.1 Transparent Priority Scores from Scratch (balanced policy)

*Concept:* Weighted multi-criteria scoring, component normalisation, priority classes, explanations · *Evidence class:* `calculated` · *Labs:* 751–760

**Question.** Which open claims should the team work on first, and can we explain every position in the queue?

Each claim gets components in $[0,1]$: urgency $U$ (intake urgency + vulnerability), service-level pressure
$S = \text{clip}(1 - \text{days remaining}/H)$, complexity $C = (c-1)/4$ (complexity *raises* priority — complex claims are never
penalised), inactivity $D = \text{clip}(\text{days idle}/D_{max})$, escalation $E\in\{0,1\}$. The score
$$P_i = w_uU_i + w_sS_i + w_cC_i + w_dD_i + w_eE_i,\qquad \sum w = 1,\ w\ge0,$$
maps to classes by thresholds (critical/urgent/high/standard/low). The score orders **work**, nothing else: it never decides coverage or
liability. Every record carries its components and reasons so a supervisor can see *why* a claim is where it is.

**How the labs verify it.** Scores reproduce exactly; the reasons list shows each contributing component × weight.

**Variants:** balanced policy; SLA-driven; urgency-driven; anti-stagnation; complexity-aware; equal weights; large queue; small team queue; SLA only; health claims admin.

#### A.16.2 Safeguards: Safety Rules, Statutory Clocks, Monotonicity & Fraud-Referral Neutrality (motor book)

*Concept:* Rule-based overrides before scoring, guardrail tests, no adverse treatment of complex claims · *Evidence class:* `exact` · *Labs:* 761–770

**Question.** Can the prioritisation engine ever deprioritise an emergency, a statutory deadline or a complex claim?

Guardrails are encoded as **rules evaluated before scores** and as **property tests**:
1. safety/emergency ⇒ class critical (regardless of score);
2. statutory clock with ≤ 2 days remaining ⇒ at least urgent;
3. **monotonicity**: increasing complexity or effort never lowers the score ($\partial P/\partial c \ge 0$ because $w_c\ge0$ and $C$ increases in $c$);
4. a fraud *referral* from K.4 creates an investigation task but does not change service priority;
5. weights must be non-negative and sum to one (validated).
Property tests run over many random claims, not just one example.

**How the labs verify it.** All five properties must hold for every claim — these are release-blocking tests, not tuning targets.

**Variants:** motor book; property after storm; health admin; no safety cases; many statutory; large queue; small queue; fraud-heavy; injury claims; life claims.

#### A.16.3 Weighted vs Lexicographic Queues and AHP-Derived Weights (consistent judgements)

*Concept:* Multi-criteria decision analysis, lexicographic ordering, analytic hierarchy process, consistency ratio · *Evidence class:* `calculated` · *Labs:* 771–780

**Question.** Should the queue be a weighted score or a strict hierarchy of criteria — and where do the weights come from?

**Lexicographic** ordering sorts by class, then SLA pressure, then urgency, then score: a higher-priority criterion can never be
traded off against a lower one. **Weighted** scoring allows trade-offs. Weights can be elicited with the **AHP**: experts fill a reciprocal
pairwise matrix $A$ ($a_{ij}$ = importance of $i$ over $j$, $a_{ji}=1/a_{ij}$); weights are the normalised principal eigenvector, and the
consistency ratio $CR = \frac{(\lambda_{max}-n)/(n-1)}{RI_n}$ should be < 0.10. Measure how different the two queues are with Kendall's τ on
the rank positions.

**How the labs verify it.** If CR > 0.1 the expert judgements are inconsistent and should be revisited before the weights are used.

**Variants:** consistent judgements; SLA dominant; urgency dominant; inconsistent; all equal; escalation heavy; inactivity focus; large queue; complexity respected; mildly inconsistent.

#### A.16.4 SLA & Regulatory Clocks with Business Days, Holidays and Pauses (acknowledgement)

*Concept:* Configurable rule profiles, statutory vs internal targets, permitted pauses, audit explanations · *Evidence class:* `exact` · *Labs:* 781–790

**Question.** When is each claim milestone due, is it at risk, and which rule version produced that answer?

A rule = (jurisdiction, source, kind ∈ {statutory, internal}, trigger event, milestone, duration, business/calendar days, permitted
pause reasons, version, validator). Due date: add $n$ business days (skipping weekends and listed holidays) after the trigger, extended by
the business days of **permitted** pauses only. Status: breach if today > due; warning if ≤ $w$ business days remain. Statutory rules are
**unusable until validated** by a named professional — the bundled Kenya template (Insurance Act Cap. 487 s.203; Insurance (Claims
Management) Guidelines 2022) intentionally has no durations, so it cannot be used by accident. The explanation string records rule, version,
trigger and arithmetic.

**How the labs verify it.** Scratch and SDK due dates agree; unvalidated statutory rules cannot run; every clock explains itself.

**Variants:** acknowledgement; document request; assessment; decision with long pause; settlement offer; Easter week; breached; Madaraka Day; two pauses; year end.

#### A.16.5 Deadline-Aware Sequencing: EDD, WSPT & Moore–Hodgson vs Brute Force (5 tasks)

*Concept:* Single-server scheduling theory, maximum lateness, number of late jobs, breach probability · *Evidence class:* `exact` · *Labs:* 791–800

**Question.** In what order should one adjuster work through their tasks to minimise lateness — and is the rule provably optimal?

For one server with processing times $p_j$, due dates $d_j$, weights $w_j$:
- **EDD** (earliest due date) minimises maximum lateness $L_{max}$ (Jackson's rule);
- **WSPT** (sort by $p_j/w_j$) minimises total weighted completion time $\sum w_jC_j$ (Smith's rule);
- **Moore–Hodgson** minimises the number of late jobs: schedule in EDD order; whenever a job is late, remove the longest scheduled job.
These are *exact* results — we confirm them by enumerating all $n!$ sequences for small $n$. Completion times are predictions; we add a
lognormal breach-probability estimate (with an uncertainty CV) instead of treating durations as certain.

**How the labs verify it.** All three classical rules match the brute-force optimum for their own objective — and each is generally *not* optimal for the others.

**Variants:** n=5, tightness 0.8; n=6, tightness 0.7; n=7, tightness 0.9; n=6, tightness 0.5; n=7, tightness 1.1; n=5, tightness 0.6; n=8, tightness 0.8; n=6, tightness 1.0; n=7, tightness 0.6; n=4, tightness 0.7.

### A.17 Domain 17 — Assignment, Workload Balancing, Underwriting Workflow Support & Decision Governance (K.3 Claims Optimization SDK; Labs 801–850)

Matching work to people under hard constraints: eligibility with reasons, Hungarian assignment proven optimal by brute force,
workload balancing that respects continuity, the same engine routing underwriting referrals by authority, and a governed
suggest→approve/override→execute decision log.

#### A.17.1 Assignment Eligibility Matrix from Scratch (motor team)

*Concept:* Hard constraints: availability, skills, certifications with expiry, regions, authority, conflicts, capacity · *Evidence class:* `exact` · *Labs:* 801–810

**Question.** Which adjusters are *allowed* to take each claim, and why are the others excluded?

Before any optimisation, build the eligibility matrix $E_{ij}\in\{0,1\}$ with a reason for every zero:
available ∧ required skills ⊆ skills ∧ required certifications valid on the assignment date ∧ region covered ∧ authority ≥ reserve
estimate ∧ no conflict of interest ∧ spare slots and hours. Ineligible pairs get infinite cost and can never be chosen — this is how
"never assign tasks to unqualified personnel" and "never ignore certification requirements" become mathematical facts rather than
intentions. Claims with an all-zero row must be escalated with the reasons, not silently dropped.

**How the labs verify it.** The scratch and SDK matrices match exactly; orphan claims are surfaced with reasons for supervisor action.

**Variants:** motor team; mixed skills; specialist heavy; large team; tiny team; health reviewers; cert-heavy; marine & cargo; agri assessors; all-skill pool.

#### A.17.2 Optimal Assignment: Hungarian vs Brute Force vs Greedy (4x3)

*Concept:* Linear assignment, slot expansion for capacity, proven optimality, independent feasibility verification · *Evidence class:* `exact` · *Labs:* 811–820

**Question.** What is the lowest-cost feasible assignment of claims to adjusters, and how much better is it than first-come assignment?

With binary $x_{ij}$: $\min\sum_{ij}c_{ij}x_{ij}$ s.t. $\sum_jx_{ij}\le1$ per claim, $\sum_ix_{ij}\le k_j$ per adjuster, $x_{ij}=0$ if
ineligible. Expanding adjuster $j$ into $k_j$ slot-columns with increasing workload cost turns it into a rectangular **linear assignment
problem**, solved exactly by the Hungarian algorithm ($O(n^2m)$). The cost $c_{ij}$ combines travel distance, utilisation after
assignment, skill depth and continuity. We prove optimality on small instances by brute force, compare with a greedy baseline, and always
run an independent verifier — an infeasible plan is a failure however good its cost.

**How the labs verify it.** Hungarian matches the brute-force optimum exactly; greedy is often a few per cent worse — the measurable value of optimisation.

**Variants:** 4 claims × 3 adjusters; 5 claims × 3 adjusters; 6 claims × 3 adjusters; 5 claims × 4 adjusters; 6 claims × 4 adjusters; 4 claims × 2 adjusters; 6 claims × 3 adjusters; 5 claims × 5 adjusters; 3 claims × 3 adjusters; 6 claims × 5 adjusters.

#### A.17.3 Workload Balancing with Continuity Locks (one overloaded adjuster)

*Concept:* Weighted workload, min–max utilisation local search, move limits, LPT bound · *Evidence class:* `calculated` · *Labs:* 821–830

**Question.** How should open work be redistributed so nobody is overloaded — without breaking claim ownership?

Workload is remaining effort, not claim count. Balancing minimises the maximum utilisation $\max_k L_k/\text{cap}_k$ by moving
**unlocked** items (locked = continuity matters: recent customer contact, complex negotiation) to eligible colleagues, at most $M$ moves.
Each accepted move strictly lowers the peak. For identical resources, LPT list scheduling gives makespan $\le \tfrac43 OPT$ and the lower
bound $\max(\max_j p_j, \sum p_j/m)$ certifies quality. Reassignments are recommendations; active claims are never silently reassigned.

**How the labs verify it.** Balancing lowers the peak while respecting locks and the move limit; the LPT ratio certifies near-optimal evenness for identical teams.

**Variants:** one overloaded adjuster; two teams; heavy locks; no locks; tight move limit; even already; large team; new joiner; all locked; cat surge backlog.

#### A.17.4 Underwriting Workflow Support: Referral Routing by Authority & Specialism (property referrals)

*Concept:* Underwriting referrals as an assignment problem with authority bands and specialist skills · *Evidence class:* `calculated` · *Labs:* 831–840

**Question.** Which underwriter should review each referred risk, given authority limits and specialisms?

Underwriting referrals (large sums insured, unusual occupancies, accumulation-zone breaches from K.1) must go to an underwriter
with sufficient **authority** for the sum insured and the right **specialism**. This is the same constrained assignment as claims: eligibility
(authority ≥ amount, skill match, capacity) then minimum-cost matching with workload balance. The output is a routing recommendation; the
underwriting decision itself stays with the human underwriter (the engine never accepts or declines a risk).

**How the labs verify it.** Every routed referral respects authority and specialism; very large risks escalate to senior authority rather than being forced onto someone.

**Variants:** property referrals; motor fleet; marine; high values; small team; liability; agri schemes; specialty; SME package; mixed portfolio.

#### A.17.5 Human Decision Governance: Suggest → Approve/Override → Execute (typical day)

*Concept:* Decision log, override reasons, execution gating, override-rate monitoring, tamper-evident audit · *Evidence class:* `exact` · *Labs:* 841–850

**Question.** How do we prove what the engine recommended, what a person decided and why?

Every recommendation is a **Decision** with state machine *suggested → approved | overridden | rejected → executed*. Rules:
only approved or overridden decisions can be executed; an override requires a non-empty reason; the original recommendation and the
final action are both kept; every transition is written to the hash-chained ledger. The **override rate** (overrides / decided) is a model
monitoring signal: persistently high rates mean the optimiser's objectives or data are wrong — or the guidance is being ignored.

**How the labs verify it.** Execution is impossible without a human decision; overrides without reasons are refused; the override rate is a monitoring KPI.

**Variants:** typical day; high override; all approved; all overridden; cat event; single decision; audit sample; health admin; new policy pilot; night shift.

### A.18 Domain 18 — Field Operations: Inspection Routing, Providers, Staffing, Forecasting & Catastrophe Surge (K.3 Claims Optimization SDK; Labs 851–900)

Field and capacity optimisation: VRPTW inspection schedules with verification and honest travel-time labelling, fair
provider allocation with case-mix adjustment, Erlang-C staffing, Holt–Winters volume forecasting with backlog projection, and
catastrophe-surge deployment LPs that make shortfalls visible.

#### A.18.1 Inspection Scheduling & Routing with Time Windows (Nairobi motor day)

*Concept:* VRPTW insertion heuristic, 2-opt & relocate, skills, shifts, feasibility verification, travel-time labelling · *Evidence class:* `calculated` · *Labs:* 851–860

**Question.** Which assessor should visit which sites, in what order, within customers' time windows and shift hours?

Vehicle routing with time windows: each assessor $k$ starts and ends at home within shift $[a_k,b_k]$; inspection $i$ has location,
duration $s_i$ and window $[e_i,l_i]$ and required skills. Travel time $t_{ij}$ here is an **estimate**: great-circle km × circuity ÷ speed —
production must use a routing engine. Construction: regret-2 cheapest insertion (insert the inspection whose second-best option is most
costly first) respecting windows (waiting allowed), skills and shift end; improvement: 2-opt within routes and relocate between routes,
accepting only feasible improvements. A verifier re-checks every route; unschedulable inspections are returned with reasons.

**How the labs verify it.** Improvement reduces travel without breaking feasibility; inspections that cannot fit are listed with reasons rather than squeezed in.

**Variants:** Nairobi motor day; Mombasa property; tight windows; rural spread; flood response; single assessor; many fire jobs; congested city; agri field visits; big team.

#### A.18.2 Service-Provider Allocation with Quality Floors and Case-Mix Adjustment (default weights)

*Concept:* Hard filters, min–max normalised multi-criteria scores, never price-only, O/E case-mix adjustment · *Evidence class:* `calculated` · *Labs:* 861–870

**Question.** Which garage/assessor/restorer should receive this job — and are we judging providers fairly?

Hard filters first: approved, certified, covers region, has capacity, no conflict, quality ≥ floor. Among eligible providers,
score $= w_q\tilde q + w_t\tilde t + w_c\tilde c + w_l\tilde l$ with min–max normalised criteria (quality ↑, turnaround ↓, cost ↓, load ↓);
price-only selection ($w_c = 1$) is refused. **Case-mix adjustment**: a provider handling harder jobs has longer raw turnaround; compare
observed with *expected for its mix* — $O/E = \sum\text{observed}/\sum\text{expected}$ — so complex-work specialists are not penalised.

**How the labs verify it.** The chosen provider matches the hand calculation; fair performance comparison needs case-mix adjustment.

**Variants:** default weights; cost-sensitive; speed-first; high quality floor; large network; small network; load balancing; quality only; low floor; restoration contractors.

#### A.18.3 Contact-Centre & Desk Staffing with Erlang C (FNOL line)

*Concept:* M/M/c queues, probability of waiting, service level, occupancy, Little's law · *Evidence class:* `calculated` · *Labs:* 871–880

**Question.** How many claims handlers are needed so that 80% of first-notification calls wait less than 5 minutes?

With Poisson arrivals $\lambda$, exponential handling time mean $1/\mu$, $c$ servers and offered load $a=\lambda/\mu$:
$$C(c,a) = \frac{\frac{a^c}{c!}\frac{c}{c-a}}{\sum_{k<c}\frac{a^k}{k!} + \frac{a^c}{c!}\frac{c}{c-a}},\qquad SL(t) = 1 - C(c,a)\,e^{-(c\mu-\lambda)t},$$
mean wait $W_q = C/(c\mu-\lambda)$, occupancy $a/c$. Choose the smallest $c$ with $SL(t)\ge$ target. Little's law $L = \lambda W$ links
queue length and waiting time. Erlang C assumes stationarity and no abandonment — a planning approximation to validate with simulation
(Domain 19).

**How the labs verify it.** Staffing rises less than proportionally with volume (economies of scale), and occupancy above ~85 % signals burnout risk.

**Variants:** FNOL line; busy Monday; post-storm surge; small insurer; premium service; document desk; medical claims desk; night shift; call-back queue; broker hotline.

#### A.18.4 Claims Volume Forecasting & Backlog Projection (motor FNOL)

*Concept:* Holt–Winters additive seasonality, prediction intervals, hold-out accuracy, backlog dynamics · *Evidence class:* `prediction` · *Labs:* 881–890

**Question.** How many claims will arrive in the coming months, and will the backlog grow at current capacity?

Holt–Winters additive: level $\ell_t = \alpha(y_t-s_{t-m}) + (1-\alpha)(\ell_{t-1}+b_{t-1})$, trend
$b_t = \beta(\ell_t-\ell_{t-1})+(1-\beta)b_{t-1}$, season $s_t = \gamma(y_t-\ell_t)+(1-\gamma)s_{t-m}$; forecast
$\hat y_{t+h} = \ell_t + hb_t + s_{t+h-m}$. Prediction intervals from residual S.D. are approximate. Backlog:
$B_{t+1} = \max(0, B_t + A_t - K_t)$ with arrivals $A$ and capacity $K$. Forecasts are **predictions** with uncertainty; claim-cost
forecasting belongs to K.2 — K.3 forecasts operational volume.

**How the labs verify it.** Holt–Winters should beat seasonal-naïve when there is trend; when capacity is below forecast demand, the backlog grows month by month.

**Variants:** motor FNOL; health claims; flat volume; growing book; strong seasonality; over-capacity; under-capacity; short history; agri seasonal; declining.

#### A.18.5 Catastrophe Surge Response: Assessor Deployment LP (Nairobi flash flood)

*Concept:* Regional demand vs capacity, deployment cost minimisation, visible unmet demand · *Evidence class:* `exact` · *Labs:* 891–900

**Question.** After a regional event, where should temporary and outsourced assessors go, and what demand cannot be met?

Decision $x_{sr}$ = assessor-days sent from source $s$ (own staff in other regions, temporary pool, outsourced firms) to region $r$;
unmet demand $u_r\ge0$ at a high penalty $\pi$:
$$\min\sum_{s,r}c_{sr}x_{sr} + \pi\sum_ru_r\quad\text{s.t.}\quad \text{local}_r + \sum_sx_{sr} + u_r \ge D_r,\qquad \sum_rx_{sr}\le A_s.$$
The penalty keeps the LP always feasible so **shortfalls are visible** rather than hidden as infeasibility. Event demand comes from event data
and K.1/K.2 claim-volume estimates; K.3 does not compute catastrophe losses. The plan is a recommendation for the catastrophe response lead.

**How the labs verify it.** Cheapest sources fill nearby regions first; any shortfall appears explicitly in `unmet` for escalation (e.g. emergency outsourcing).

**Variants:** Nairobi flash flood; coastal cyclone; insufficient capacity; ample capacity; no surge; drought (agri); road closure; multi-region quake; hailstorm; cheap outsourcing.

### A.19 Domain 19 — Workflow Engineering, Process Mining, Settlement Readiness & Operations Analytics (K.3 Claims Optimization SDK; Labs 901–950)

Understanding and improving the process: critical paths, discrete-event simulation validated against queueing theory,
process mining of event logs, settlement readiness and approval routing that never makes coverage determinations, and KPI and
service-fairness monitoring.

#### A.19.1 Claims Workflow as a DAG: Critical Path & Parallelisation (motor claim)

*Concept:* Topological order, CPM (ES/EF/LS/LF), float, critical path, independent tasks · *Evidence class:* `exact` · *Labs:* 901–910

**Question.** Which steps determine how long a claim takes, and which could run in parallel?

A workflow is a directed acyclic graph of tasks with durations. **CPM** forward pass: $ES_j = \max_{i\to j}EF_i$, $EF_j = ES_j+d_j$;
backward pass: $LF_i = \min_{i\to j}LS_j$, $LS_i = LF_i - d_i$; total float $= LS - ES$. Zero-float tasks form the **critical path** — shortening
anything else does not shorten the claim. Pairs with no path between them can run in parallel (e.g. document collection and assessment
scheduling). Cycles (rework loops) must be modelled explicitly, not hidden: a DAG check refuses them.

**How the labs verify it.** Only critical-path improvements reduce cycle time; parallelisable pairs are opportunities to redesign the process.

**Variants:** motor claim; property claim; health claim; life claim; agri index claim; large commercial; simple glass claim; theft claim; bodily injury; marine cargo.

#### A.19.2 Discrete-Event Simulation of a Claims Line vs Queueing Theory (review + assessment)

*Concept:* Poisson arrivals, gamma service, multi-server stages, utilisation, bottlenecks, M/M/c validation · *Evidence class:* `simulation_estimate` · *Labs:* 911–920

**Question.** Where do claims wait, which stage is the bottleneck, and does the simulator agree with theory?

A claim passes stages in sequence; stage $k$ has $c_k$ servers and service times with mean $1/\mu_k$ and coefficient of variation
$v$. With Poisson arrivals and exponential service ($v=1$), each stage is an M/M/c queue in steady state (Burke's theorem: the output of a
stable M/M/c is Poisson), so the simulated mean waits must match Erlang C $W_q$. With $v<1$ (more regular work) waits fall — Kingman's
approximation $W_q\approx\frac{\rho}{1-\rho}\frac{1+v^2}{2}\frac1\mu$ for one server. Utilisation $\rho = \lambda/(c\mu)$; the stage with
highest $\rho$ is the bottleneck. Simulated results are estimates from a seeded run.

**How the labs verify it.** Waits match theory within simulation error; reducing variability (standard work, triage) cuts queueing even without new staff.

**Variants:** review + assessment; three stages; balanced team; approval bottleneck; light load; health admin; heavy load; many servers; FNOL desk; cat surge.

#### A.19.3 Process Mining a Claims Event Log: Variants, Bottlenecks, Rework, Conformance (baseline)

*Concept:* Directly-follows graphs, variant analysis, waiting-time attribution, rework detection, conformance fitness · *Evidence class:* `calculated` · *Labs:* 921–930

**Question.** From the claims system's event log, where is time lost and how often does the process deviate from design?

An event log is a set of (case, activity, timestamp). Derived artefacts:
- **directly-follows graph** (DFG): counts of activity $a$ immediately followed by $b$;
- **variants**: distinct activity sequences and their frequencies;
- **transition waits**: elapsed time per $(a\to b)$; total contribution = mean × frequency ranks **bottlenecks**;
- **rework**: repeated activities within a case;
- **conformance**: share of cases whose transitions are all allowed by the reference model (simple DFG fitness).
QUFlow analyses logs exported from the claims system of record; it does not become that system.

**How the labs verify it.** Document collection dominates waiting when the document delay is long — the typical finding that motivates digital document intake.

**Variants:** baseline; heavy rework; no rework; slow documents; fast documents; large log; small log; digital intake pilot; legacy process; cat backlog.

#### A.19.4 Settlement Readiness & Approval Routing (motor)

*Concept:* Operational prerequisites, authority bands, specialist review, forbidden determinations · *Evidence class:* `exact` · *Labs:* 931–940

**Question.** Is this claim operationally ready for settlement, and who must approve the amount?

Settlement readiness checks **operational prerequisites** only — documents received, assessment completed, approvals recorded,
payee verified through approved processes, payment instructions validated. It never decides coverage or liability. Approval routing
selects the smallest authority band with $\text{upto}\ge$ amount (all listed roles must approve); amounts above the top band go to a
committee; specialist review is prepended when required. A guardrail function rejects any attempt by an operational engine to emit
determinations such as "deny" or "fraudulent".

**How the labs verify it.** Routing follows the configured authority matrix exactly; the engine never emits coverage or fraud determinations.

**Variants:** motor; property; health; life; micro; commercial; agri index; travel; marine; liability.

#### A.19.5 Claims Operations KPIs & Service-Fairness Monitoring (even service)

*Concept:* Time to assignment, cycle-time percentiles, SLA adherence, reopen rate, segment KPIs, disparity ratios · *Evidence class:* `calculated` · *Labs:* 941–950

**Question.** How is the claims operation performing, and are some customer groups systematically waiting longer?

KPIs must say exactly what they measure (actual vs expected vs SLA vs statutory — `METRIC_DEFINITIONS`). Core measures: time to
assignment, median and p90 cycle time on completed claims, SLA adherence $=P(\text{closed}\le\text{due})$, reopen rate, open backlog. Fairness:
compare a service outcome (e.g. median days to settlement) across segments (region, product, channel — and lawful protected-attribute
monitoring where permitted); report the **disparity ratio** max/min and investigate drivers. Disparity can have legitimate causes (claim mix)
— compare like with like before concluding, and never use protected characteristics to prioritise.

**How the labs verify it.** Regions with injected longer delays are flagged; investigate before acting — the cause is often capacity, not policy.

**Variants:** even service; rural lag; coast backlog; many regions; small sample; channels; products; post-cat; slow everywhere; improving team.

### A.20 Domain 20 — Fraud Analytics Foundations & Quantum-Optional Research (K.4 Fraud Analytics (foundation) · Research; Labs 951–1000)

Fraud analytics as explainable *referrals*: robust anomaly signals, isolation forests evaluated at investigator capacity,
shared-attribute networks with entity resolution, and capacity-constrained referral selection with fairness monitoring and hand-off to K.3.
The domain closes with quantum-optional research done honestly — QUBO encodings validated against exact classical optima, with no claim of
advantage.

#### A.20.1 Robust Anomaly Signals: MAD z-Scores, Peer Groups & Benford's Law (motor repairs)

*Concept:* Median/MAD robust statistics, peer-group comparison, first-digit tests — signals, not findings · *Evidence class:* `calculated` · *Labs:* 951–960

**Question.** Which claim amounts look unusual relative to comparable claims, and is the amount distribution itself suspicious?

Robust z-score (Iglewicz–Hoaglin): $z_i = 0.6745\,(x_i - \tilde x)/\text{MAD}$, MAD = median $|x_i-\tilde x|$; $|z|>3.5$ is a common
review threshold. Unlike mean/SD, median and MAD are not dragged by the outliers they are meant to find. **Peer groups** (same product,
region, vehicle class) avoid flagging claims that are only "unusual" because their segment is expensive. **Benford's law** predicts first
digit $d$ with probability $\log_{10}(1+1/d)$ for amounts spanning several orders of magnitude; a χ² test (8 d.f.) measures deviation.
Deviations are *data-pattern signals*: pricing grids, thresholds or rounding create them innocently. Output is a referral signal for a human.

**How the labs verify it.** Peer-group scoring catches most planted inflations with few false alarms; a Benford deviation alone proves nothing.

**Variants:** motor repairs; health invoices; property; strong inflation; mild inflation; many groups; single group; microinsurance; travel medical; crop claims.

#### A.20.2 Isolation Forest from Scratch & Alert Evaluation at Review Capacity (clear anomalies)

*Concept:* Random isolation trees, path length c(n), anomaly score, AUC, precision@k, average precision · *Evidence class:* `prediction` · *Labs:* 961–970

**Question.** Can an unsupervised model surface unusual claims, and how good are its alerts within investigator capacity?

An isolation tree splits a random feature at a random value until points are isolated; anomalies isolate in fewer splits.
Average path length $h(x)$ over trees is normalised by $c(\psi) = 2H(\psi-1) - 2(\psi-1)/\psi$ (expected path in a BST of $\psi$ points):
$$s(x) = 2^{-E[h(x)]/c(\psi)}\in(0,1],\quad s\approx1\ \text{anomalous},\ s<0.5\ \text{normal}.$$
Evaluation must reflect **capacity**: investigators can review $k$ claims, so precision@k and recall@k matter more than global accuracy;
also report ROC-AUC (rank quality) and average precision. Labels from past investigations are biased (only investigated claims have
outcomes) — state this limitation with every metric.

**How the labs verify it.** The isolation forest ranks planted anomalies highly; whether it beats the baseline depends on how many features carry the signal.

**Variants:** clear anomalies; subtle anomalies; single-feature; all features; rare fraud; many anomalies; few trees; tight capacity; generous capacity; small portfolio.

#### A.20.3 Suspicious-Claim Networks & Entity Resolution (motor staged accidents)

*Concept:* Shared-attribute graphs, union-find components, ring metrics, hub suppression, Jaro–Winkler matching · *Evidence class:* `calculated` · *Labs:* 971–980

**Question.** Are seemingly unrelated claims connected through shared phones, bank accounts, addresses or repairers?

Build a graph with claims as nodes and an edge when two claims share an attribute value (phone, bank account, address,
repairer, witness). Very common values (a large garage) are **suppressed** above a group-size cap to avoid false hubs. Connected
components via union-find reveal clusters; ring metrics — size, edge density $2|E|/(n(n-1))$, number of distinct shared attribute types —
help prioritise review. **Entity resolution** clusters near-duplicate names with the Jaro–Winkler similarity
$JW = J + \ell p(1-J)$ (Jaro $J$, common-prefix length $\ell\le4$, $p=0.1$) inside blocks to keep it tractable. Matches and rings are
candidates for investigators, who can correct them.

**How the labs verify it.** Planted rings appear as dense components; the busy garage does not create a giant false component when suppressed.

**Variants:** motor staged accidents; health provider rings; no rings; one large ring; hub kept (cap high); many small rings; funeral claims; crop claims; small book; dense portfolio.

#### A.20.4 Capacity-Constrained Referral Selection, Fairness Monitoring & Hand-off to Investigators (SIU weekly)

*Concept:* 0/1 knapsack (exact DP), referral-rate disparity, K.4 → K.3 integration · *Evidence class:* `exact` · *Labs:* 981–990

**Question.** With limited investigator hours, which referrals should be reviewed, is the burden fair, and who investigates?

Each referral $i$ has expected investigative value $v_i$ (e.g. score × amount at risk) and review hours $w_i$; with capacity $W$:
$$\max\sum_iv_ix_i\quad\text{s.t.}\quad\sum_iw_ix_i\le W,\ x_i\in\{0,1\},$$
solved exactly by dynamic programming over integer hours ($O(nW)$) and verified here by brute force on small instances. Fairness: compare
referral rates across groups (region, channel; protected attributes only where lawfully monitored) — the **disparity ratio** max/min flags
unequal investigative burden on legitimate customers. Selected referrals become investigation tasks routed by the K.3 assignment engine to
investigators with the right skills. Referral never means denial: service on the claim continues in parallel.

**How the labs verify it.** The DP equals the brute-force optimum; any disparity must be explained (genuine risk difference?) or corrected before go-live.

**Variants:** SIU weekly; small team; busy week; generous capacity; tight capacity; health SIU; motor SIU; tiny; many regions; balanced.

#### A.20.5 Quantum-Optional Research: QUBO for segment growth selection vs Exact Classical Baseline

*Concept:* Constrained selection as QUBO, penalty sufficiency, Ising mapping, brute force, simulated annealing, honest benchmarking · *Evidence class:* `illustrative` · *Labs:* 991–1000

**Question.** Can this insurance selection problem be posed for quantum/annealing hardware — and what does an honest comparison show?

Select $z\in\{0,1\}^n$ (segments to grow, layers to buy) to maximise $\mu^\top z - \lambda z^\top\Sigma z$ subject to $c^\top z = B$.
QUBO form: minimise $E(z) = z^\top Qz + \text{const}$ with
$$Q = \lambda\Sigma - \text{diag}(\mu) + P\,cc^\top - 2PB\,\text{diag}(c),\qquad \text{const} = PB^2,$$
using $z_i^2=z_i$. A penalty $P > \sum|\mu_i| + \lambda\sum|\Sigma_{ij}|$ guarantees every infeasible $z$ has higher energy than every
feasible one. The Ising map $z = (1-s)/2$ gives fields $h$ and couplings $J$ for annealers/QAOA. **Research protocol**: report problem size,
exact optimum (brute force for small $n$), heuristic gap, runtimes including encoding — and **claim no quantum advantage** without a fair,
reproducible end-to-end benchmark. Nothing here feeds production risk calculations.

**How the labs verify it.** The exact optimum is feasible, SA usually matches it for small n, and the Ising map is exact. Report these facts; do not extrapolate advantage.

**Variants:** segment growth selection; reinsurance layer purchase; risk-averse selection; weighted costs; larger instance; budget of one; risk-neutral; tight weighted budget; broker panel choice; capital projects.


---

## Appendix B — SDK API Reference (generated from the code)

Generated by introspecting the installed packages when this document was built, so signatures cannot drift from the implementation.

### `quflow_insurance.core.evidence`

Evidence classes for every number the insurance SDKs return.

Guardrail (K.1 §19.3, K.2 §2.3): every result must say whether it is exact, an
analytical or numerical approximation, a simulation estimate, an external model
output or a user-supplied value. A Monte Carlo number is never "exact".

| Object | Signature | Summary |
|---|---|---|
| class `DataOrigin` | `(value, names=None, *, module=None, qualname=None, type=None, start=1)` | Where an input came from (K.2 §17.2: never blur these). |
| class `GuardrailViolation` | `(...)` | Raised when a request would break a non-negotiable product guardrail. |
| class `Result` | `(value: Any, kind: quflow_insurance.core.evidence.ResultKind, metadata: Dict[str, Any] = <factory>, warning...` | A value with its evidence class, metadata and warnings. |
| &nbsp;&nbsp;`.is_estimate` | `(self) -> bool` |  |
| &nbsp;&nbsp;`.to_dict` | `(self) -> Dict[str, Any]` |  |
| class `ResultKind` | `(value, names=None, *, module=None, qualname=None, type=None, start=1)` | An enumeration. |

### `quflow_insurance.core.audit`

Hash-chained, append-only audit ledger and reproducibility fingerprints.

| Object | Signature | Summary |
|---|---|---|
| class `AuditLedger` | `(path: Optional[str] = None)` | Append-only ledger where each entry commits to the previous entry's hash. |
| &nbsp;&nbsp;`.append` | `(self, event_type: str, actor: str, payload: Dict[str, Any]) -> Dict[str, Any]` |  |
| &nbsp;&nbsp;`.head` | `(self) -> str` |  |
| &nbsp;&nbsp;`.verify` | `(self) -> bool` |  |
| class `RunRecord` | `(model_id: str, model_version: str, config: Dict[str, Any], inputs_fingerprint: str, seed: Optional[int] = ...` | Everything needed to reproduce a model or simulation run (K.1 §20.3, K.2 §22.3). |
| &nbsp;&nbsp;`.config_fingerprint` | `(self) -> str` |  |
| &nbsp;&nbsp;`.reproduces` | `(self, other_output: Any) -> bool` |  |
| def `canonical_json` | `(obj: Any) -> str` |  |
| def `fingerprint` | `(obj: Any) -> str` | SHA-256 of the canonical JSON form of ``obj`` (inputs, configs, results). |

### `quflow_insurance.core.governance`

Model registry with independent validation and no silent production replacement.

Shared by K.1–K.4 (one governance service for the product family, K.2 §18.5).
Approval here is *internal model approval for a specified use*; it is never
regulatory certification.

| Object | Signature | Summary |
|---|---|---|
| class `ModelRegistry` | `(require_independent_review: bool = True, ledger: Optional[quflow_insurance.core.audit.AuditLedger] = None)` |  |
| &nbsp;&nbsp;`.approve` | `(self, model_id: str, version: str, approver: str, uses: List[str]) -> None` |  |
| &nbsp;&nbsp;`.deprecate` | `(self, model_id: str, version: str, actor: str, reason: str) -> None` |  |
| &nbsp;&nbsp;`.get` | `(self, model_id: str, version: str) -> quflow_insurance.core.governance.ModelVersion` |  |
| &nbsp;&nbsp;`.production_version` | `(self, model_id: str) -> Optional[str]` |  |
| &nbsp;&nbsp;`.promote` | `(self, model_id: str, version: str, actor: str, use: str) -> None` |  |
| &nbsp;&nbsp;`.record_validation` | `(self, model_id: str, version: str, validator: str, passed: bool, findings: List[str]) -> None` |  |
| &nbsp;&nbsp;`.register` | `(self, mv: quflow_insurance.core.governance.ModelVersion) -> quflow_insurance.core.governance.Mod...` |  |
| &nbsp;&nbsp;`.submit_for_validation` | `(self, model_id: str, version: str, actor: str) -> None` |  |
| class `ModelVersion` | `(model_id: str, version: str, owner: str, developer: str, purpose: str, methodology: str, assumptions: List...` | ModelVersion(model_id: str, version: str, owner: str, developer: str, purpose: str, methodology: str, assumptions: List[str], limitations: List[str], approved_uses: List[str] = <factory>, status: str = 'draft', validator |

### `quflow_insurance.core.lp`

Dense two-phase simplex LP solver (Bland's rule) — dependency-free.

    minimise    c @ x
    subject to  A_ub @ x <= b_ub,  A_eq @ x == b_eq,  lo <= x <= hi

Intended for the small and medium LPs used in insurance portfolio, reinsurance,
investment and catastrophe-surge allocation problems (hundreds to a few thousand
variables). Production deployments can swap in HiGHS through the same result
contract; this solver exists so every lab runs with NumPy alone.

| Object | Signature | Summary |
|---|---|---|
| class `LPResult` | `(status: str, x: Optional[numpy.ndarray], fun: Optional[float], iterations: int, solver: str = 'quflow-simp...` | LPResult(status: str, x: Optional[numpy.ndarray], fun: Optional[float], iterations: int, solver: str = 'quflow-simplex-bland') |
| &nbsp;&nbsp;`.success` | `(self) -> bool` |  |
| def `linprog` | `(c: Sequence[float], A_ub=None, b_ub=None, A_eq=None, b_eq=None, bounds: Optional[Sequence[Tuple[Optional[f...` |  |

### `quflow_insurance.core.assignment`

Rectangular linear assignment (Hungarian / Kuhn–Munkres with potentials), O(n^2 m).

Infeasible pairs are given ``np.inf`` cost; they are never selected. The solver
returns a proven-optimal assignment of minimum total cost among assignments that
use only feasible pairs, maximising the number of rows assigned first.

| Object | Signature | Summary |
|---|---|---|
| def `linear_sum_assignment` | `(cost: numpy.ndarray) -> Tuple[List[int], List[int]]` | Return (rows, cols) of an optimal assignment; rows with only inf costs stay unassigned. |

### `quflow_insurance.core.events`

Versioned event catalogue, HMAC-signed webhooks and idempotent delivery.

| Object | Signature | Summary |
|---|---|---|
| class `EventBus` | `(max_retries: int = 3, seen: set = <factory>, subscribers: Dict[str, List[Callable[[Dict[str, Any]], NoneTy...` | In-process bus with idempotency keys and bounded retries (models webhook delivery). |
| &nbsp;&nbsp;`.publish` | `(self, event_type: str, payload: Dict[str, Any], idempotency_key: str, version: int = 1) -> bool` |  |
| &nbsp;&nbsp;`.subscribe` | `(self, event_type: str, fn: Callable[[Dict[str, Any]], NoneType]) -> None` |  |
| def `sign` | `(secret: bytes, body: Dict[str, Any], timestamp: int) -> str` |  |
| def `verify_signature` | `(secret: bytes, body: Dict[str, Any], timestamp: int, signature: str, tolerance_s: int = 300, now: float = ...` |  |

### `quflow_insurance.core.special`

Special functions needed by the insurance engines, implemented with NumPy + math only.

Accuracy targets (tested): norm_cdf/norm_ppf ~1e-12 relative after Halley refinement;
regularised incomplete gamma ~1e-12; incomplete beta ~1e-10.

| Object | Signature | Summary |
|---|---|---|
| def `betainc` | `(a, b, x)` | Regularised incomplete beta I_x(a, b), vectorised (Lentz continued fraction on arrays). |
| def `chi2_ppf` | `(p, df)` | Chi-square quantile via bisection on the regularised incomplete gamma. |
| def `gammainc` | `(a, x)` | Regularised lower incomplete gamma P(a, x), vectorised: series for x < a+1, Lentz CF otherwise. |
| def `gammaln` | `(x)` |  |
| def `haversine_km` | `(lat1, lon1, lat2, lon2)` | Great-circle distance in km (sphere R = 6371.0088 km). Not road distance. |
| def `norm_cdf` | `(x)` |  |
| def `norm_pdf` | `(x)` |  |
| def `norm_ppf` | `(p)` | Acklam's rational approximation refined by one Halley step. |
| def `t_cdf` | `(x, df)` |  |

### `quflow_insurance.exposures`

Exposure management: ingestion, validation, normalisation, aggregation, accumulation.

Guardrails enforced here:
* missing values stay missing (``None``) — they are counted and reported, never turned into 0;
* every record carries data-quality metadata (source, geocode confidence, missing attributes);
* exposure is *exposure* (sum insured / TIV), not expected loss and not capital.

| Object | Signature | Summary |
|---|---|---|
| class `AggregationResult` | `(dims: Tuple[str, ...], totals: Dict[Tuple, float], counts: Dict[Tuple, int], missing_value_counts: Dict[Tu...` | AggregationResult(dims: Tuple[str, ...], totals: Dict[Tuple, float], counts: Dict[Tuple, int], missing_value_counts: Dict[Tuple, int], measure: str) |
| &nbsp;&nbsp;`.grand_total` | `(self) -> float` |  |
| &nbsp;&nbsp;`.shares` | `(self) -> Dict[Tuple, float]` |  |
| &nbsp;&nbsp;`.top` | `(self, n: int = 5) -> List[Tuple[Tuple, float]]` |  |
| class `DataQuality` | `(source: str = 'unknown', geocode_confidence: Optional[float] = None, classification_confidence: Optional[f...` | DataQuality(source: str = 'unknown', geocode_confidence: Optional[float] = None, classification_confidence: Optional[float] = None, missing_attributes: List[str] = <factory>, manual_overrides: List[str] = <factory>, vali |
| &nbsp;&nbsp;`.completeness` | `(self) -> float` |  |
| class `Exposure` | `(policy_id: Optional[str], location_id: Optional[str], tiv: Optional[float], currency: Optional[str], incep...` | Exposure(policy_id: Optional[str], location_id: Optional[str], tiv: Optional[float], currency: Optional[str], inception: Optional[datetime.date], expiry: Optional[datetime.date], lat: Optional[float] = None, lon: Optiona |
| &nbsp;&nbsp;`.dim` | `(self, name: str) -> Optional[str]` |  |
| class `Issue` | `(code: str, severity: str, record: int, detail: str) -> None` | Issue(code: str, severity: str, record: int, detail: str) |
| class `ValidationReport` | `(n_records: int, issues: List[quflow_insurance.exposures.Issue]) -> None` | ValidationReport(n_records: int, issues: List[quflow_insurance.exposures.Issue]) |
| &nbsp;&nbsp;`.count` | `(self, code: str) -> int` |  |
| &nbsp;&nbsp;`.errors` | `(self) -> List[quflow_insurance.exposures.Issue]` |  |
| &nbsp;&nbsp;`.summary` | `(self) -> Dict[str, int]` |  |
| &nbsp;&nbsp;`.valid_records` | `(self) -> List[int]` |  |
| &nbsp;&nbsp;`.warnings` | `(self) -> List[quflow_insurance.exposures.Issue]` |  |
| def `aggregate` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], dims: Sequence[str], measure: str = 'tiv_base') ...` | Multi-dimensional roll-up. Records whose measure is unknown are counted separately. |
| def `circle_accumulation` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], lat: float, lon: float, radius_km: float, measur...` |  |
| def `grid_accumulation` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], cell_deg: float = 0.1, measure: str = 'tiv_base'...` | Accumulate exposure on a lat/lon grid (cell index = floor(coord / cell_deg)). |
| def `max_circle_accumulation` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], radius_km: float, measure: str = 'tiv_base') -> ...` | Largest accumulation in any circle centred on an exposure location (standard 'worst circle' scan). |
| def `normalise` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], fx_to_base: Dict[str, float], base: str = 'KES')...` | Convert TIV to base currency. Unknown FX leaves ``tiv_base=None`` (never zero). |
| def `read_csv` | `(text_or_path: str, source: str = 'csv', dims: Sequence[str] = ('region', 'line', 'peril', 'industry', 'bro...` | Parse exposures from CSV text (or a file path). Unknowns become ``None``. |
| def `synthetic_portfolio` | `(n: int, seed: int = 2026, base_lat: float = -1.29, base_lon: float = 36.82, regions: Sequence[str] = ('Nai...` | Seeded SYNTHETIC portfolio (labelled as such in data quality). Not real customer data. |
| def `validate` | `(exposures: Sequence[quflow_insurance.exposures.Exposure], known_currencies: Iterable[str] = {'TZS', 'ZAR',...` |  |

### `quflow_insurance.concentration`

Risk concentration measures and threshold alerts.

Exposure share, expected-loss share, tail-loss share, capital share and counterparty share
are *different* measures (K.1 §5.4). Every function here is told which one it measures.

| Object | Signature | Summary |
|---|---|---|
| class `ConcentrationAlert` | `(source: str, measure_type: str, metric: str, value: float, threshold: float, level: str, previous: Optiona...` | ConcentrationAlert(source: str, measure_type: str, metric: str, value: float, threshold: float, level: str, previous: Optional[float], suggestion: str) |
| &nbsp;&nbsp;`.change` | `(self) -> Optional[float]` |  |
| def `concentration_profile` | `(values: Sequence[float]) -> Dict[str, float]` |  |
| def `effective_number` | `(values) -> float` | 1/H — the number of equally sized segments with the same HHI. |
| def `entropy` | `(values, normalised: bool = True) -> float` |  |
| def `gini` | `(values) -> float` | Gini coefficient with the (n+1−2Σ...) sorted-rank formula; 0 = equal, →1 = concentrated. |
| def `hhi` | `(values) -> float` | Herfindahl–Hirschman index  H = Σ s_i²  ∈ [1/n, 1]. |
| def `normalised_hhi` | `(values) -> float` | H* = (H − 1/n)/(1 − 1/n) ∈ [0, 1]; 0 = perfectly even, 1 = single segment. |
| def `share_alerts` | `(amounts: Mapping[str, float], measure_type: str, thresholds: Mapping[str, float] = None, previous: Optiona...` | Alert on any segment whose share breaches warning/elevated/critical thresholds. |
| def `tail_concentration` | `(component_losses: numpy.ndarray, alpha: float = 0.99) -> numpy.ndarray` | Share of portfolio TVaR_α attributable to each component (Euler / co-TVaR shares). |
| def `top_n_share` | `(values, n: int = 5) -> float` |  |

### `quflow_insurance.risk`

Portfolio risk measures with explicit quantile conventions.

Conventions (documented, K.1 §6.3):
* ``var(L, α)`` = inf{x : F_n(x) ≥ α} on the empirical distribution of simulated or
  scenario losses (the lower α-quantile; "losses are positive").
* ``tvar(L, α)`` = Acerbi–Tasche expected shortfall, correct for discrete distributions:
      ES_α = (1/(1−α)) [ E[L·1{L>VaR}] + VaR·(P(L≤VaR) − α) ]
  which equals E[L | L ≥ VaR] when F is continuous at VaR.
* ``cte(L, α)`` = E[L | L ≥ VaR_α] (can differ from ES for discrete losses).
Return-period losses must state their basis ("OEP" or "AEP") and time unit.

| Object | Signature | Summary |
|---|---|---|
| class `RiskReport` | `(n: int, mean: float, std: float, var: Dict[float, float], tvar: Dict[float, float], standard_error_mean: f...` | RiskReport(n: int, mean: float, std: float, var: Dict[float, float], tvar: Dict[float, float], standard_error_mean: float, var_ci95: Dict[float, tuple], kind: str = 'simulation_estimate', convention: str = 'VaR: lower em |
| def `cte` | `(losses, alpha: float) -> float` |  |
| def `exceedance_probability` | `(losses, threshold: float) -> float` |  |
| def `expected_shortfall` | `(losses, alpha: float) -> float` |  |
| def `mc_standard_error` | `(losses) -> float` |  |
| def `probability_of_ruin` | `(initial_capital: float, annual_net_results: numpy.ndarray) -> float` | Finite-horizon ruin probability: P(min_t (u + Σ_{s≤t} X_s) < 0) over simulated paths. |
| def `quantile_ci` | `(losses, alpha: float, conf: float = 0.95)` | Distribution-free order-statistic confidence interval for the α-quantile. |
| def `return_period_loss` | `(annual_losses, return_period: float, basis: str) -> float` | Loss with annual exceedance probability 1/RP. ``basis`` must be 'OEP' or 'AEP'. |
| def `risk_report` | `(losses, alphas: Sequence[float] = (0.95, 0.99, 0.995), kind: quflow_insurance.core.evidence.ResultKind = <...` |  |
| def `standalone_vs_combined` | `(component_losses: numpy.ndarray, alpha: float, measure: str = 'tvar') -> Dict[str, float]` |  |
| def `tvar` | `(losses, alpha: float) -> float` |  |
| def `var` | `(losses, alpha: float) -> float` |  |

### `quflow_insurance.dependency`

Dependency modelling: copulas, rank reordering and tail-dependence diagnostics.

Correlation is not a complete description of dependence (K.1 §6.5). The Gaussian copula
has zero tail dependence; the Student-t and Gumbel copulas have upper-tail dependence;
the Clayton copula has lower-tail dependence (use the survival Clayton for upper tails).
Use ``sensitivity`` to compare aggregate risk across dependence assumptions.

| Object | Signature | Summary |
|---|---|---|
| def `apply_marginals` | `(u: numpy.ndarray, ppfs: Sequence[Callable[[numpy.ndarray], numpy.ndarray]]) -> numpy.ndarray` |  |
| def `clayton_copula` | `(theta: float, d: int, n: int, rng: numpy.random._generator.Generator) -> numpy.ndarray` | Marshall–Olkin sampling, θ > 0 (lower-tail dependence λ_L = 2^(−1/θ)). |
| def `clayton_theta_from_kendall` | `(tau: float) -> float` |  |
| def `empirical_tail_dependence` | `(u: numpy.ndarray, v: numpy.ndarray, q: float = 0.99, upper: bool = True) -> float` | λ̂ at level q: P(V>q ¦ U>q) (upper) or P(V<1−q ¦ U<1−q) (lower), using pseudo-observations. |
| def `gaussian_copula` | `(corr: numpy.ndarray, n: int, rng: numpy.random._generator.Generator) -> numpy.ndarray` |  |
| def `gaussian_from_kendall` | `(tau: float) -> float` | ρ = sin(πτ/2) for elliptical copulas. |
| def `gumbel_copula` | `(theta: float, d: int, n: int, rng: numpy.random._generator.Generator) -> numpy.ndarray` | Marshall–Olkin with a positive stable frailty (Chambers–Mallows–Stuck), θ ≥ 1. |
| def `gumbel_theta_from_kendall` | `(tau: float) -> float` |  |
| def `is_psd` | `(C: numpy.ndarray, tol: float = -1e-10) -> bool` |  |
| def `kendall_tau` | `(x, y, max_n: int = 3000) -> float` |  |
| def `nearest_correlation` | `(C: numpy.ndarray, eps: float = 1e-10) -> numpy.ndarray` | Clip negative eigenvalues and rescale to unit diagonal (simple PSD repair). |
| def `rank_reorder` | `(samples: numpy.ndarray, copula_u: numpy.ndarray) -> numpy.ndarray` | Iman–Conover style reordering: give independent marginal samples the ranks of a copula sample. |
| def `sensitivity` | `(marginal_samples: numpy.ndarray, copulas: Dict[str, numpy.ndarray], alpha: float = 0.99) -> Dict[str, Dict...` | Aggregate VaR/TVaR of the summed portfolio under alternative dependence structures. |
| def `spearman` | `(x, y) -> float` |  |
| def `survival` | `(u: numpy.ndarray) -> numpy.ndarray` | Rotate a copula sample by 180° (e.g. survival Clayton → upper-tail dependence). |
| def `t_copula` | `(corr: numpy.ndarray, df: float, n: int, rng: numpy.random._generator.Generator) -> numpy.ndarray` |  |
| def `theoretical_tail_dependence` | `(family: str, **p) -> Dict[str, float]` |  |

### `quflow_insurance.catastrophe`

Catastrophe-risk integration: event sets, event loss tables, year loss tables and EP metrics.

This module does NOT contain a hazard or vulnerability model of any real region. It
(1) prepares exposure for external models, (2) ingests and normalises event-loss outputs,
(3) applies policy financial terms, (4) simulates year loss tables from an ELT, and
(5) computes AAL / OEP / AEP / PML with an explicit convention. The parametric
vulnerability curve provided is ILLUSTRATIVE for teaching and testing only.

| Object | Signature | Summary |
|---|---|---|
| class `EventLossTable` | `(event_ids: numpy.ndarray, rates: numpy.ndarray, mean_loss: numpy.ndarray, sd_loss: numpy.ndarray, exposure...` | ELT rows: one per event with annual rate, mean loss, loss SD and exposed value. |
| &nbsp;&nbsp;`.aal` | `(self) -> float` | Average annual loss = Σ λ_e μ_e (exact for the ELT as given). |
| &nbsp;&nbsp;`.check` | `(self) -> None` |  |
| &nbsp;&nbsp;`.total_rate` | `(self) -> float` |  |
| class `EventSetMetadata` | `(source: str, version: str, kind: str, geographic_coverage: str, time_horizon: str, generation_assumptions:...` | EventSetMetadata(source: str, version: str, kind: str, geographic_coverage: str, time_horizon: str, generation_assumptions: str, frequency_assumptions: str, limitations: List[str], licence: str = 'customer-provided', red |
| def `aep` | `(ylt, return_periods=(10, 50, 100, 200, 250)) -> Dict[float, float]` | Aggregate EP: distribution of the total of all event losses in a year. |
| def `annual_aggregate` | `(ylt: Sequence[numpy.ndarray]) -> numpy.ndarray` |  |
| def `annual_maximum` | `(ylt: Sequence[numpy.ndarray]) -> numpy.ndarray` |  |
| def `apply_policy_terms` | `(ground_up, deductible, limit, sublimit: Optional[float] = None)` | Insured loss per location = min(max(GU − D, 0), L) and an optional sublimit. |
| def `deterministic_event_loss` | `(values, intensities, deductibles, limits, threshold: float, half_damage: float, shape: float = 3.0) -> Dic...` | Gross loss for one scenario event: Σ terms(V_j × DR_j). ILLUSTRATIVE vulnerability. |
| def `ep_curve` | `(annual_losses: numpy.ndarray, return_periods: Sequence[float] = (2, 5, 10, 25, 50, 100, 200, 250, 500)) ->...` |  |
| def `exact_oep_from_elt` | `(elt: quflow_insurance.catastrophe.EventLossTable, threshold: float) -> float` | Without secondary uncertainty: P(max event loss > x) = 1 − exp(−Σ_{μ_e > x} λ_e). |
| def `illustrative_damage_ratio` | `(intensity, threshold: float, half_damage: float, shape: float = 3.0)` | ILLUSTRATIVE vulnerability curve DR(I) = (x^k)/(1+x^k), x=(I−t)/(h−t) for I>t, else 0. |
| def `oep` | `(ylt, return_periods=(10, 50, 100, 200, 250)) -> Dict[float, float]` | Occurrence EP: distribution of the largest event loss in a year. |
| def `pml` | `(ylt, return_period: float, basis: str) -> Dict[str, object]` | Probable Maximum Loss with its convention stated. ``basis`` ∈ {'OEP','AEP'}. |
| def `simulate_ylt` | `(elt: quflow_insurance.catastrophe.EventLossTable, years: int, rng: numpy.random._generator.Generator, seco...` | Year loss table: per simulated year, the array of event losses that occurred. |
| def `synthetic_elt` | `(n_events: int, seed: int = 7, total_rate: float = 0.8, exposure: float = 5000000000.0, peril: str = 'flood...` | SYNTHETIC event loss table for labs (heavy-tailed losses, labelled synthetic). |

### `quflow_insurance.reinsurance`

Reinsurance financial terms: gross → ceded → net, applied in inuring order.

Supported: quota share, surplus share (per risk), per-risk XoL, per-occurrence / catastrophe
XoL with reinstatements and reinstatement premiums, aggregate XoL and stop loss.

Operating basis: a year loss table (YLT) where each simulated year holds the events of that
year and, for each event, the per-risk losses (so per-risk treaties act before occurrence
treaties). Contracts are applied in the order given — each contract sees the loss *net of
all contracts listed before it* (inuring). Gross and net are never interchangeable: every
result reports both, plus per-contract recoveries.

| Object | Signature | Summary |
|---|---|---|
| class `AggregateXoL` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, attachment: float = 20000...` | Aggregate XoL / stop loss on annual aggregate (after inuring contracts). |
| class `Contract` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0) -> None` | Contract(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0) |
| &nbsp;&nbsp;`.counterparty_split` | `(self, amount: float) -> Dict[str, float]` |  |
| class `OccurrenceXoL` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, attachment: float = 10000...` | Per-occurrence (cat) XoL: R = min(max(L_event − A, 0), M), subject to reinstatements. |
| class `PerRiskXoL` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, attachment: float = 10000...` | PerRiskXoL(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, attachment: float = 1000000.0, limit: float = 4000000.0) |
| &nbsp;&nbsp;`.per_risk` | `(self, losses: numpy.ndarray, tivs: numpy.ndarray) -> numpy.ndarray` |  |
| class `Programme` | `(contracts: Sequence[quflow_insurance.reinsurance.Contract])` |  |
| &nbsp;&nbsp;`.apply` | `(self, years: Sequence[quflow_insurance.reinsurance.YearLosses]) -> quflow_insurance.reinsurance....` |  |
| &nbsp;&nbsp;`.total_premium` | `(self) -> float` |  |
| class `ProgrammeResult` | `(gross_annual: numpy.ndarray, net_annual: numpy.ndarray, ceded_by_contract: Dict[str, numpy.ndarray], reins...` | ProgrammeResult(gross_annual: numpy.ndarray, net_annual: numpy.ndarray, ceded_by_contract: Dict[str, numpy.ndarray], reinstatement_premium: Dict[str, numpy.ndarray], limit_exhausted_years: Dict[str, int], counterparty_ex |
| &nbsp;&nbsp;`.ceded_annual` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.expected` | `(self) -> Dict[str, float]` |  |
| &nbsp;&nbsp;`.utilisation` | `(self, contract: str, capacity: float) -> float` |  |
| class `QuotaShare` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, cession: float = 0.5, eve...` | QuotaShare(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, cession: float = 0.5, event_limit: Optional[float] = None, commission: float = 0.0) |
| &nbsp;&nbsp;`.per_risk` | `(self, losses: numpy.ndarray, tivs: numpy.ndarray) -> numpy.ndarray` |  |
| class `SurplusShare` | `(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, retention_line: float = 1...` | SurplusShare(name: str, reinsurer_shares: Dict[str, float] = <factory>, premium: float = 0.0, retention_line: float = 1000000.0, lines: int = 9) |
| &nbsp;&nbsp;`.per_risk` | `(self, losses: numpy.ndarray, tivs: numpy.ndarray) -> numpy.ndarray` | Cession fraction f_i = min(max(TIV_i − R, 0), lines·R) / TIV_i. |
| class `YearLosses` | `(events: List[tuple]) -> None` | One simulated year: list of events; each event = (per-risk losses, per-risk TIVs). |
| def `counterparty_concentration` | `(cp: Dict[str, float]) -> Dict[str, float]` |  |
| def `evaluate_structures` | `(years: Sequence[quflow_insurance.reinsurance.YearLosses], structures: Dict[str, quflow_insurance.reinsuran...` | Compare alternative programmes on cost AND risk transfer (never premium alone). |
| def `xol_recovery` | `(loss, attachment: float, limit: float)` | Simplified layer recovery R = min(max(L − A, 0), M). |
| def `years_from_event_losses` | `(ylt: Sequence[numpy.ndarray]) -> List[quflow_insurance.reinsurance.YearLosses]` | Wrap a catastrophe YLT (event totals) as single-risk events for occurrence/aggregate covers. |

### `quflow_insurance.capital`

Capital analytics and allocation.

Definitions (kept distinct, K.1 §9.1):
* required capital (risk capital) — here ρ(L) − E[L] or ρ(L), per the configured basis;
* available capital / own funds — supplied by finance, never computed from exposure;
* solvency ratio = own funds / required capital.

Allocation methods: proportional (to standalone), standalone, incremental (marginal),
Euler (co-TVaR / covariance), Shapley (exact for ≤ 12 segments).
Euler allocations add up to the total when ρ is positively homogeneous of degree 1
(e.g. TVaR, VaR, standard deviation) — by Euler's theorem Σ x_i ∂ρ/∂x_i = ρ(x).
The ``sqrt(s' C s)`` aggregation provided is a *structure* used by several standard
formulas; it is not an implementation of any specific regulatory framework.

| Object | Signature | Summary |
|---|---|---|
| def `allocate` | `(L: numpy.ndarray, method: str = 'euler', measure: str = 'tvar', alpha: float = 0.99) -> Dict[str, object]` |  |
| def `capital_stress` | `(own_funds: float, required: float, loss_shock: float, scr_change: float = 0.0) -> Dict[str, float]` |  |
| def `correlation_aggregation` | `(standalone_capital: Sequence[float], corr: numpy.ndarray) -> float` | C = sqrt(sᵀ R s) — a structural aggregation formula; not a framework implementation. |
| def `correlation_aggregation_contributions` | `(standalone_capital: Sequence[float], corr: numpy.ndarray) -> numpy.ndarray` | Euler contributions of C = sqrt(sᵀRs): s_i (R s)_i / C — sums to C. |
| def `diversification` | `(L: numpy.ndarray, rho: Callable) -> Dict[str, float]` |  |
| def `euler_gradient_check` | `(L: numpy.ndarray, rho_of_weights: Callable[[numpy.ndarray], float], h: float = 0.0001) -> numpy.ndarray` | Numerical x_i ∂ρ/∂x_i at x = 1 (finite differences) — used to validate Euler formulas. |
| def `euler_std_allocation` | `(L: numpy.ndarray) -> numpy.ndarray` | RC_i = Cov(L_i, S)/σ(S) — sums exactly to σ(S). |
| def `euler_tvar_allocation` | `(L: numpy.ndarray, alpha: float) -> numpy.ndarray` | Co-TVaR with Acerbi–Tasche weights, so Σ_i RC_i = TVaR_α(S) exactly (absent ties at VaR). |
| def `incremental_allocation` | `(L: numpy.ndarray, rho: Callable) -> numpy.ndarray` | ρ(all) − ρ(all without i). Does not in general sum to ρ(all). |
| def `proportional_allocation` | `(L: numpy.ndarray, rho: Callable) -> numpy.ndarray` |  |
| def `raroc` | `(revenue: float, expected_loss: float, expenses: float, capital_return: float, capital: float) -> float` | (revenue − expected loss − expenses + return on capital) / capital. Reconcile bases explicitly. |
| def `risk_measure` | `(name: str, alpha: float) -> Callable[[numpy.ndarray], float]` |  |
| def `rorac` | `(expected_profit: float, allocated_capital: float) -> float` | Return on risk-adjusted capital = E[profit] / allocated risk capital (same basis, same period). |
| def `shapley_allocation` | `(L: numpy.ndarray, rho: Callable, max_players: int = 12) -> numpy.ndarray` | Exact Shapley value of the cost game v(T) = ρ(Σ_{j∈T} L_j), v(∅)=0. Efficient: sums to ρ(S). |
| def `solvency_ratio` | `(own_funds: float, required_capital: float) -> float` |  |
| def `standalone` | `(L: numpy.ndarray, rho: Callable) -> numpy.ndarray` |  |

### `quflow_insurance.optimisation`

Insurance portfolio optimisation: mean − λ·CVaR over segment scale factors (scenario LP).

Decision x_j = scale of segment j relative to today (1.0 = unchanged). Scenario profit of
segment j in scenario s is P[s, j] (premium − claims − expenses for the segment at today's
size, from the actuarial/catastrophe models). Portfolio loss in scenario s is −Σ_j P[s,j] x_j.

Rockafellar–Uryasev linearisation of CVaR_α (= TVaR_α for the loss):

    max  μᵀx − λ ( t + 1/((1−α)S) Σ_s u_s )
    s.t. u_s ≥ −P_sᵀx − t,  u_s ≥ 0
         lo_j ≤ x_j ≤ hi_j                      (growth / contraction limits)
         Σ_j c_j x_j ≤ C                        (capital or capacity budget, optional)
         Σ_{j∈G} e_j x_j ≤ E_G                  (exposure / concentration limits, optional)
         t + 1/((1−α)S) Σ u_s ≤ CVaR_max        (risk appetite, optional)

Solved exactly by the bundled simplex (or HiGHS when integrated). Output is a
*recommendation requiring governance approval* — never an automatic business decision.

| Object | Signature | Summary |
|---|---|---|
| class `PortfolioProblem` | `(scenario_profit: numpy.ndarray, segment_names: Sequence[str], lower: Sequence[float], upper: Sequence[floa...` | PortfolioProblem(scenario_profit: numpy.ndarray, segment_names: Sequence[str], lower: Sequence[float], upper: Sequence[float], risk_aversion: float = 1.0, alpha: float = 0.99, capital_per_unit: Optional[Sequence[float]]  |
| class `PortfolioSolution` | `(status: str, x: Optional[numpy.ndarray], expected_profit: Optional[float], cvar: Optional[float], objectiv...` | PortfolioSolution(status: str, x: Optional[numpy.ndarray], expected_profit: Optional[float], cvar: Optional[float], objective: Optional[float], binding: List[str], explanation: List[str], requires_approval: bool = True,  |
| def `efficient_frontier` | `(p: quflow_insurance.optimisation.PortfolioProblem, lambdas: Sequence[float]) -> List[Dict[str, float]]` |  |
| def `investment_allocation` | `(expected_returns: Sequence[float], durations: Sequence[float], liability_duration: float, duration_toleran...` | Insurance investment LP: max expected return s.t. Σw=1, ¦D_A − D_L¦ ≤ tol, asset-class limits. |
| def `optimise_portfolio` | `(p: quflow_insurance.optimisation.PortfolioProblem) -> quflow_insurance.optimisation.PortfolioSolution` |  |

### `quflow_insurance.scenarios`

Scenario management, stress testing and reverse stress testing.

A hypothetical stress scenario is not a forecast and carries no probability unless one is
defensibly supplied. Scenario objects make that explicit.

| Object | Signature | Summary |
|---|---|---|
| class `BaseFinancials` | `(premium: float, expected_claims: float, expenses: float, investment_income: float, own_funds: float, requi...` | Minimal one-year insurer P&L/balance-sheet view used by stress tests. |
| class `Scenario` | `(scenario_id: str, name: str, description: str, category: str, kind: str, horizon_years: float, shocks: Dic...` | Scenario(scenario_id: str, name: str, description: str, category: str, kind: str, horizon_years: float, shocks: Dict[str, float], assumptions: List[str], author: str, version: str = '1.0', probability: Optional[float] =  |
| &nbsp;&nbsp;`.is_forecast` | `(self) -> bool` |  |
| def `apply_shocks` | `(base: quflow_insurance.scenarios.BaseFinancials, shocks: Dict[str, float]) -> Dict[str, float]` | Apply a scenario. Recognised shocks: frequency (×), severity (×), claims_inflation (+rate), expense_inflation (+rate), fx_depreciation (+rate, on fx share of claims), rate_shock_bp (parallel, assets), reinsurance_cost (× |
| def `reverse_stress` | `(metric: Callable[[Dict[str, float]], float], threshold: float, directions: Dict[str, Tuple[float, float]],...` | Find the *smallest* shock combinations (in normalised units) that drive ``metric`` to ``threshold``. Each factor k has (base, worst) values; s ∈ [0,1]^K moves base→worst. For random directions d on the positive orthant w |
| def `run_stress_tests` | `(base: quflow_insurance.scenarios.BaseFinancials, scenarios: Sequence[quflow_insurance.scenarios.Scenario])...` |  |
| def `sensitivity_table` | `(fn: Callable[[float], float], values: Sequence[float]) -> List[Tuple[float, float]]` |  |

### `quflow_insurance.appetite`

Risk appetite statements, limit monitoring and early-warning indicators.

| Object | Signature | Summary |
|---|---|---|
| class `AppetiteEvaluation` | `(metric: str, value: float, status: str, limit: float, escalate_to: Optional[str], evidence: Dict[str, str]...` | AppetiteEvaluation(metric: str, value: float, status: str, limit: float, escalate_to: Optional[str], evidence: Dict[str, str]) |
| class `Limit` | `(metric: str, direction: str, warning: float, limit: float, escalate_to: str, statement: str = '') -> None` | Limit(metric: str, direction: str, warning: float, limit: float, escalate_to: str, statement: str = '') |
| &nbsp;&nbsp;`.status` | `(self, value: float) -> str` |  |
| class `RiskAppetite` | `(limits: List[quflow_insurance.appetite.Limit], ledger: quflow_insurance.core.audit.AuditLedger = <factory>...` | RiskAppetite(limits: List[quflow_insurance.appetite.Limit], ledger: quflow_insurance.core.audit.AuditLedger = <factory>) |
| &nbsp;&nbsp;`.evaluate` | `(self, metrics: Dict[str, float], model_version: str, data_version: str) -> List[quflow_insurance...` |  |
| def `cusum` | `(series: Sequence[float], target: float, k: float, h: float) -> Dict[str, object]` | Upper one-sided CUSUM S_t = max(0, S_{t−1} + x_t − target − k); alarm when S_t > h. |
| def `data_quality_trend` | `(completeness_by_period: Sequence[float], drop_alert: float = 0.05) -> List[int]` |  |
| def `ewma` | `(series: Sequence[float], lam: float = 0.2) -> numpy.ndarray` |  |
| def `growth_rate` | `(series: Sequence[float]) -> numpy.ndarray` |  |
| def `population_stability_index` | `(expected: Sequence[float], actual: Sequence[float], bins: int = 10) -> float` | PSI between a reference and a current distribution (model/data drift indicator). |

### `quflow_insurance.alm`

Portfolio-level asset–liability integration (K.1 §13).

Detailed actuarial cash-flow projection belongs to ``quflow_actuarial``; this module
combines asset and liability cash-flow *references* into portfolio risk indicators.

| Object | Signature | Summary |
|---|---|---|
| def `alm_position` | `(asset_cf, asset_t, liab_cf, liab_t, rate: float, shocks_bp: Sequence[float] = (-200, -100, 100, 200)) -> D...` |  |
| def `convexity` | `(cashflows, times, rate) -> float` |  |
| def `currency_mismatch` | `(assets_by_ccy: Dict[str, float], liabilities_by_ccy: Dict[str, float], depreciation: Dict[str, float]) -> ...` | Net open position per currency and the base-currency surplus impact of depreciation shocks. |
| def `liquidity_stress` | `(liquid_assets: float, haircuts: Dict[str, float], holdings: Dict[str, float], stressed_outflows: float) ->...` |  |
| def `macaulay_duration` | `(cashflows, times, rate) -> float` |  |
| def `modified_duration` | `(cashflows, times, rate) -> float` |  |
| def `pv` | `(cashflows: Sequence[float], times: Sequence[float], rate: float) -> float` |  |

### `quflow_insurance.client`

In-process client facade mirroring the REST API (sandbox environment).

    client = InsuranceClient(environment="sandbox")
    pid = client.portfolios.create("PORT-001", exposures)
    agg = client.exposures.aggregate(pid, ["region", "peril"])
    risk = client.risk_metrics.calculate(losses, metrics=["expected_loss", "value_at_risk", "expected_shortfall"])

Tenant isolation: each client is bound to a tenant; portfolios of other tenants are invisible.

| Object | Signature | Summary |
|---|---|---|
| class `InsuranceClient` | `(tenant: str = 'sandbox-tenant', environment: str = 'sandbox', api_key: str = 'sandbox', ledger: quflow_ins...` | InsuranceClient(tenant: str = 'sandbox-tenant', environment: str = 'sandbox', api_key: str = 'sandbox', ledger: quflow_insurance.core.audit.AuditLedger = <factory>, bus: quflow_insurance.core.events.EventBus = <factory>) |

### `quflow_insurance.research.qubo`

Quantum-optional research: QUBO encodings of insurance selection problems + classical baselines.

Nothing here is used by production risk calculations (K.1 §22). Every experiment reports
encoding size, the exact classical optimum (where enumerable), the heuristic result and
runtimes, so claims of advantage can be checked — and by default none are made.

Problem: choose a subset of candidate segments / reinsurance layers z ∈ {0,1}^n to
    maximise  Σ μ_i z_i − λ zᵀΣz   s.t.  Σ c_i z_i = B  (budget in integer units)
QUBO: minimise  −μᵀz + λ zᵀΣz + P (cᵀz − B)²   with penalty P > Σ|μ_i| + λΣ|Σ_ij| (sufficient).

| Object | Signature | Summary |
|---|---|---|
| def `benchmark` | `(mu, sigma, lam, cost, budget, seed: int = 0) -> Dict[str, object]` |  |
| def `brute_force` | `(Q: numpy.ndarray, offset: float = 0.0, max_n: int = 22)` |  |
| def `build_qubo` | `(mu: Sequence[float], sigma: numpy.ndarray, lam: float, cost: Sequence[float], budget: float, penalty: floa...` |  |
| def `qubo_energy` | `(Q: numpy.ndarray, z: numpy.ndarray, offset: float = 0.0) -> float` |  |
| def `simulated_annealing` | `(Q: numpy.ndarray, offset: float = 0.0, sweeps: int = 2000, seed: int = 0, t0: float = None, t1: float = 0....` |  |
| def `to_ising` | `(Q: numpy.ndarray, offset: float = 0.0)` | z = (1 − s)/2 mapping: returns h, J, constant with E = Σ h_i s_i + Σ_{i<j} J_ij s_i s_j + const. |

### `quflow_actuarial.distributions`

Frequency and severity distributions with pdf/cdf/sf/ppf, moments, sampling, MLE and diagnostics.

Parameterisations (Klugman–Panjer–Willmot "Loss Models" conventions where applicable):
  Poisson(lam)                 P(N=k) = e^{−λ} λ^k / k!
  NegativeBinomial(r, beta)    P(N=k) = C(k+r−1,k) (1/(1+β))^r (β/(1+β))^k ;  E=rβ, Var=rβ(1+β)
  Binomial(n, q)
  ZeroInflatedPoisson(pi, lam) P(0) = π + (1−π)e^{−λ}
  Exponential(theta)           F = 1 − e^{−x/θ}
  Gamma(alpha, theta)          f = x^{α−1} e^{−x/θ} / (Γ(α) θ^α)
  Lognormal(mu, sigma)         ln X ~ N(μ, σ²)
  Weibull(tau, theta)          F = 1 − exp(−(x/θ)^τ)
  Pareto(alpha, theta)         (Lomax / Pareto II) F = 1 − (θ/(x+θ))^α
  GeneralizedPareto(xi, sigma) F = 1 − (1 + ξx/σ)^{−1/ξ}  (ξ≠0), exponential at ξ=0
  Burr(alpha, gamma, theta)    F = 1 − (1 + (x/θ)^γ)^{−α}
  InverseGaussian(mu, lam)
  Normal(mu, sigma), Empirical(sample), Mixture(components, weights)

No distribution is universally appropriate (K.2 Engine 1.1): use ``compare_fits`` with
AIC/BIC, KS and Anderson–Darling, plus out-of-sample checks and actuarial judgement.

| Object | Signature | Summary |
|---|---|---|
| class `Binomial` | `(n: int, q: float)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Burr` | `(alpha, gamma, theta)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.moment` | `(self, k)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Distribution` | `()` |  |
| &nbsp;&nbsp;`.aic` | `(self, x) -> float` |  |
| &nbsp;&nbsp;`.bic` | `(self, x) -> float` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u: float, n: int = 400) -> float` | E[min(X,u)] = ∫_0^u S(x) dx (numerical, Gauss–Legendre). |
| &nbsp;&nbsp;`.loglik` | `(self, x) -> float` |  |
| &nbsp;&nbsp;`.params` | `(self) -> Dict[str, float]` |  |
| &nbsp;&nbsp;`.pdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n: int, rng: numpy.random._generator.Generator)` |  |
| &nbsp;&nbsp;`.sf` | `(self, x)` |  |
| class `Empirical` | `(sample)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, t)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Exponential` | `(theta)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u, n=None)` | E[X∧u] = θ(1 − e^{−u/θ}). |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Gamma` | `(alpha, theta)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u, n=None)` | E[X∧u] = αθ·P(α+1, u/θ) + u·(1 − P(α, u/θ)). |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `GeneralizedPareto` | `(xi, sigma)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, excesses)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `InverseGaussian` | `(mu, lam)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Lognormal` | `(mu, sigma)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u, n=None)` | E[X∧u] = e^{μ+σ²/2} Φ((ln u − μ − σ²)/σ) + u(1 − Φ((ln u − μ)/σ)). |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Mixture` | `(components: Sequence[quflow_actuarial.distributions.Distribution], weights: Sequence[float])` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.pdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `NegativeBinomial` | `(r: float, beta: float)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, k)` |  |
| &nbsp;&nbsp;`.from_mean_var` | `(cls, mean, var)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Normal` | `(mu, sigma)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Pareto` | `(alpha, theta)` | Pareto II (Lomax). Mean exists for α>1, variance for α>2. |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u, n=None)` | E[min(X,u)] = ∫_0^u S(x) dx (numerical, Gauss–Legendre). |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Poisson` | `(lam: float)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, k)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.pgf` | `(self, z)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `Weibull` | `(tau, theta)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, x)` |  |
| &nbsp;&nbsp;`.limited_expected_value` | `(self, u, n=None)` | E[X∧u] = θΓ(1+1/τ)·P(1+1/τ, (u/θ)^τ) + u·exp(−(u/θ)^τ). |
| &nbsp;&nbsp;`.logpdf` | `(self, x)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.ppf` | `(self, p)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| class `ZeroInflatedPoisson` | `(pi: float, lam: float)` |  |
| &nbsp;&nbsp;`.cdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.fit` | `(cls, k)` |  |
| &nbsp;&nbsp;`.logpdf` | `(self, k)` |  |
| &nbsp;&nbsp;`.mean` | `(self)` |  |
| &nbsp;&nbsp;`.sample` | `(self, n, rng)` |  |
| &nbsp;&nbsp;`.var` | `(self)` |  |
| def `anderson_darling` | `(x, dist: quflow_actuarial.distributions.Distribution) -> float` |  |
| def `compare_fits` | `(x, candidates: Sequence[str] = ('exponential', 'gamma', 'lognormal', 'weibull', 'pareto')) -> List[Dict]` | Fit each candidate by MLE; report loglik, AIC, BIC, KS and AD (lower is better). Sorted by AIC. |
| def `ks_statistic` | `(x, dist: quflow_actuarial.distributions.Distribution) -> float` |  |
| def `mean_excess` | `(x, thresholds) -> List[float]` | Empirical mean excess e(u) = E[X − u ¦ X > u]; linear increasing ⇒ heavy (GPD ξ>0) tail. |
| def `method_of_moments` | `(name: str, mean: float, var: float) -> quflow_actuarial.distributions.Distribution` |  |

### `quflow_actuarial.numerics`

Numerical methods with exposed tolerances and convergence information (K.2 Engine 1.3).

| Object | Signature | Summary |
|---|---|---|
| class `NaturalCubicSpline` | `(x: Sequence[float], y: Sequence[float], extrapolate: str = 'raise')` | Natural cubic spline through (x_i, y_i); linear (flat-slope) extrapolation is NOT applied — evaluation outside [x_0, x_n] raises unless ``extrapolate='flat'``. |
| class `RootResult` | `(root: float, iterations: int, converged: bool, method: str, residual: float) -> None` | RootResult(root: float, iterations: int, converged: bool, method: str, residual: float) |
| def `adaptive_simpson` | `(f: Callable[[float], float], a: float, b: float, tol: float = 1e-10, depth: int = 50) -> float` |  |
| def `bisection` | `(f: Callable[[float], float], a: float, b: float, tol: float = 1e-12, max_iter: int = 500) -> quflow_actuar...` |  |
| def `brent` | `(f: Callable[[float], float], a: float, b: float, tol: float = 1e-12, max_iter: int = 200) -> quflow_actuar...` | Brent's method (inverse quadratic interpolation + secant + bisection). |
| def `derivative` | `(f: Callable[[float], float], x: float, h: Optional[float] = None) -> float` |  |
| def `expm` | `(A: numpy.ndarray, terms: int = 30) -> numpy.ndarray` | Matrix exponential by scaling and squaring with a Taylor series. |
| def `gauss_legendre` | `(f: Callable[[numpy.ndarray], numpy.ndarray], a: float, b: float, n: int = 32) -> float` |  |
| def `nelder_mead` | `(f: Callable[[numpy.ndarray], float], x0: Sequence[float], step: float = 0.1, tol: float = 1e-10, max_iter:...` | Nelder–Mead simplex minimiser. Returns (x, f(x), iterations, converged). |
| def `newton` | `(f: Callable[[float], float], df: Callable[[float], float], x0: float, tol: float = 1e-12, max_iter: int = ...` |  |

### `quflow_actuarial.finmath`

Financial mathematics: interest conversions, annuities-certain, amortisation, IRR, duration, yield curves.

Notation: i effective annual rate, v = 1/(1+i), d = i/(1+i) = iv, δ = ln(1+i), i^(m) nominal convertible m-thly.

| Object | Signature | Summary |
|---|---|---|
| class `AmortisationRow` | `(period: int, payment: float, interest: float, principal: float, balance: float) -> None` | AmortisationRow(period: int, payment: float, interest: float, principal: float, balance: float) |
| class `YieldCurve` | `(maturities: Sequence[float], spots: Sequence[float], interpolation: str = 'log_df')` | Spot curve from (maturity, annual-effective spot rate) pillars. |
| &nbsp;&nbsp;`.df` | `(self, t)` |  |
| &nbsp;&nbsp;`.extrapolated` | `(self, t) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.forward` | `(self, t1, t2)` | Annual-effective forward rate between t1 and t2: (DF1/DF2)^{1/(t2−t1)} − 1. |
| &nbsp;&nbsp;`.par_yield` | `(self, n: int) -> float` |  |
| &nbsp;&nbsp;`.pv` | `(self, cashflows, times) -> float` |  |
| &nbsp;&nbsp;`.shifted` | `(self, bp: float) -> 'YieldCurve'` |  |
| &nbsp;&nbsp;`.spot` | `(self, t)` |  |
| def `amortisation_schedule` | `(loan: float, n: int, i: float) -> List[quflow_actuarial.finmath.AmortisationRow]` |  |
| def `annuity_due` | `(n: int, i: float) -> float` | ä_n = (1 − vⁿ)/d = (1+i) a_n. |
| def `annuity_immediate` | `(n: int, i: float) -> float` | a_n = (1 − vⁿ)/i (n if i = 0). |
| def `annuity_m` | `(n: int, i: float, m: int, due: bool = False) -> float` | a_n^(m) = (1 − vⁿ)/i^(m);  ä_n^(m) = (1 − vⁿ)/d^(m). |
| def `bootstrap_from_par` | `(par_yields: Sequence[float]) -> numpy.ndarray` | Annual-coupon par yields for maturities 1..N → spot rates (exact bootstrap). |
| def `continuous_annuity` | `(n: float, i: float) -> float` |  |
| def `convexity` | `(cashflows, times, i: float) -> float` |  |
| def `decreasing_annuity` | `(n: int, i: float) -> float` | (Da)_n = (n − a_n)/i. |
| def `deferred_annuity` | `(defer: int, n: int, i: float) -> float` |  |
| def `discount_rate` | `(i: float) -> float` |  |
| def `effective_from_continuous` | `(delta: float) -> float` |  |
| def `effective_from_nominal` | `(im: float, m: int) -> float` |  |
| def `force_of_interest` | `(i: float) -> float` |  |
| def `fv` | `(cashflows, times, rate: float, horizon: float) -> float` |  |
| def `increasing_annuity` | `(n: int, i: float) -> float` | (Ia)_n = (ä_n − n vⁿ)/i. |
| def `irr` | `(cashflows: Sequence[float], times: Optional[Sequence[float]] = None, lo: float = -0.99, hi: float = 10.0) ...` |  |
| def `macaulay_duration` | `(cashflows, times, i: float) -> float` |  |
| def `modified_duration` | `(cashflows, times, i: float) -> float` |  |
| def `nominal_from_effective` | `(i: float, m: int) -> float` | i^(m) = m[(1+i)^{1/m} − 1]. |
| def `perpetuity` | `(i: float, due: bool = False) -> float` |  |
| def `price_change_approx` | `(price: float, mod_dur: float, conv: float, dy: float) -> float` | ΔP ≈ P(−D_mod Δy + ½ C Δy²). |
| def `pv` | `(cashflows: Sequence[float], times: Sequence[float], rate) -> float` | PV = Σ CF_t (1+i_t)^{−t}; ``rate`` may be a scalar or a per-time sequence of spot rates. |
| def `pv_continuous` | `(cashflows, times, rates) -> float` | PV = Σ CF_t e^{−r_t t}. |
| def `simple_interest_accumulation` | `(P: float, i: float, t: float) -> float` |  |
| def `v` | `(i: float) -> float` |  |

### `quflow_actuarial.experience`

Experience studies: exposure, actual-versus-expected with exact Poisson intervals, segmentation.

An A/E near 1 does not prove a model is right: it must be read with exposure, deaths/claims
count, the confidence interval and data quality (K.2 Engine 2.3).

| Object | Signature | Summary |
|---|---|---|
| class `AERow` | `(segment: tuple, exposure: float, actual: float, expected: float, ae: float, ci_low: float, ci_high: float,...` | AERow(segment: tuple, exposure: float, actual: float, expected: float, ae: float, ci_low: float, ci_high: float, credibility_note: str) |
| def `actual_vs_expected` | `(records: Sequence[Dict], segment_keys: Sequence[str], actual_key: str = 'deaths', expected_key: str = 'exp...` | A/E by segment. CI from the exact Poisson interval on the actual count divided by E. |
| def `central_exposure` | `(entry: datetime.date, exit_: datetime.date, study_start: datetime.date, study_end: datetime.date) -> float` | Time at risk (years) inside the study window. |
| def `crude_rates` | `(deaths: Sequence[float], exposure: Sequence[float]) -> numpy.ndarray` | Central rate m_x = d_x / E^c_x (missing exposure → nan, never 0). |
| def `exposure_by_age` | `(dob: datetime.date, entry: datetime.date, exit_: datetime.date, study_start: datetime.date, study_end: dat...` | Split time at risk into age-last-birthday bands (exact daily split). |
| def `lapse_rates_by_duration` | `(durations_at_exit: Sequence[int], lapsed: Sequence[bool], max_duration: int) -> Dict[int, Dict[str, float]]` | Discrete lapse rate per policy year: lapses / policies in force at start of year. |
| def `poisson_ci` | `(count: int, conf: float = 0.95)` | Exact (Garwood) interval for a Poisson mean: [χ²_{a/2}(2k)/2, χ²_{1−a/2}(2k+2)/2]. |
| def `standardised_mortality_ratio` | `(deaths: Sequence[float], exposure: Sequence[float], reference_rates: Sequence[float]) -> float` |  |
| def `year_fraction` | `(d1: datetime.date, d2: datetime.date) -> float` |  |

### `quflow_actuarial.glm`

Generalised linear models by IRLS for pricing (frequency, severity, pure premium) and segmentation.

Families: gaussian, poisson, gamma, inverse_gaussian, binomial, negative_binomial(θ fixed), tweedie(p).
Links: log (default), identity, logit. Supports offsets (log exposure), prior weights,
ridge penalty, categorical design with base levels, deviance, AIC/BIC, Pearson & deviance residuals.
A GLM output is a technical price component; it must not bypass actuarial review (K.2 Engine 3).

| Object | Signature | Summary |
|---|---|---|
| class `Family` | `(name: str, p: float = 1.5, theta: float = 1.0)` |  |
| &nbsp;&nbsp;`.loglik` | `(self, y, mu, w, phi)` |  |
| &nbsp;&nbsp;`.unit_deviance` | `(self, y, mu)` |  |
| &nbsp;&nbsp;`.variance` | `(self, mu)` |  |
| class `GLM` | `(family: str = 'poisson', link: str = 'log', p: float = 1.5, theta: float = 1.0, ridge: float = 0.0, max_it...` |  |
| &nbsp;&nbsp;`.fit` | `(self, X: numpy.ndarray, y: Sequence[float], offset: Optional[Sequence[float]] = None, weights: O...` |  |
| class `GLMResult` | `(coef: numpy.ndarray, se: numpy.ndarray, names: List[str], deviance: float, null_deviance: float, dispersio...` | GLMResult(coef: numpy.ndarray, se: numpy.ndarray, names: List[str], deviance: float, null_deviance: float, dispersion: float, loglik: float, aic: float, bic: float, iterations: int, converged: bool, family: str, link: st |
| &nbsp;&nbsp;`.relativities` | `(self) -> Dict[str, float]` | exp(β) — multiplicative factors relative to base levels (log link). |
| &nbsp;&nbsp;`.z_values` | `(self) -> numpy.ndarray` |  |
| class `Link` | `(name: str)` |  |
| &nbsp;&nbsp;`.deriv` | `(self, mu)` |  |
| &nbsp;&nbsp;`.fun` | `(self, mu)` |  |
| &nbsp;&nbsp;`.inv` | `(self, eta)` |  |
| def `design_matrix` | `(rows: Sequence[Dict[str, object]], categorical: Sequence[str], numeric: Sequence[str] = (), base_levels: O...` | One-hot design with an intercept; the base level of each factor is dropped. |
| def `gini_lorenz` | `(pred, actual) -> float` | Ordered Lorenz / Gini index of a pricing model (higher = better risk separation). |
| def `gross_premium` | `(pure: float, fixed_expense: float, variable_expense_ratio: float, profit_ratio: float, risk_load: float = ...` | G = (P + F + R_ri + risk load) / (1 − V − Q). |
| def `lift_by_decile` | `(pred: Sequence[float], actual: Sequence[float], exposure: Sequence[float], bins: int = 10)` | Out-of-sample segmentation check: actual/expected loss cost by predicted decile. |
| def `pure_premium` | `(freq: quflow_actuarial.glm.GLMResult, sev: quflow_actuarial.glm.GLMResult) -> Dict[str, float]` | Pure premium relativity = frequency relativity × severity relativity (log links, same design). |
| def `rate_indication` | `(projected_loss_ratio: float, permissible_loss_ratio: float) -> float` | Loss-ratio method: indicated change = LR_projected / LR_permissible − 1. |
| def `trend_factor` | `(annual_trend: float, years: float) -> float` |  |

### `quflow_actuarial.credibility`

Credibility theory: limited fluctuation, Bühlmann, Bühlmann–Straub, Poisson–gamma Bayesian.

Credibility blends experience with a collective; it is not a substitute for adequate data.

| Object | Signature | Summary |
|---|---|---|
| class `BuhlmannResult` | `(collective_mean: float, epv: float, vhm: float, k: float, z: numpy.ndarray, premiums: numpy.ndarray) -> None` | BuhlmannResult(collective_mean: float, epv: float, vhm: float, k: float, z: numpy.ndarray, premiums: numpy.ndarray) |
| def `buhlmann` | `(data: numpy.ndarray) -> quflow_actuarial.credibility.BuhlmannResult` | Balanced Bühlmann: ``data`` shape (r risks, n years). Nonparametric estimators; VHM truncated at 0 (Z = 0 if the estimate is non-positive). |
| def `buhlmann_straub` | `(losses: numpy.ndarray, exposures: numpy.ndarray) -> quflow_actuarial.credibility.BuhlmannResult` | Bühlmann–Straub with exposure weights m_ij; X_ij = losses/exposure. Credibility-weighted collective mean. |
| def `full_credibility_claims` | `(p: float = 0.9, k: float = 0.05, severity_cv: float = 0.0) -> float` | n_F = (z_{(1+p)/2}/k)² (1 + CV_X²) claims for aggregate losses (frequency-only if CV=0). |
| def `limited_fluctuation_z` | `(n_claims: float, n_full: float) -> float` | Square-root rule Z = min(1, √(n / n_F)). |
| def `poisson_gamma_posterior` | `(alpha: float, beta: float, claims: int, exposure: float) -> Dict[str, float]` | Prior λ ~ Gamma(α, rate β); N ¦ λ ~ Poisson(λ·E). Posterior Gamma(α+N, β+E). |

### `quflow_actuarial.reserving`

Claims reserving: triangles, deterministic methods (chain ladder, BF, Cape Cod, ELR) and
stochastic methods (Mack 1993 standard errors, ODP bootstrap).

Terminology kept distinct: case reserves, IBNR (here = ultimate − latest cumulative, i.e.
IBNR incl. IBNER when run on incurred, pure IBNR+IBNER relative to paid when run on paid),
outstanding claims liabilities and ultimate claims. No method is universally superior.

| Object | Signature | Summary |
|---|---|---|
| class `BornhuetterFerguson` | `(apriori_loss_ratio, premium: Sequence[float], cl: Optional[quflow_actuarial.reserving.ChainLadder] = None)` | Ult_i = C_i + (1 − 1/CDF_i) × ELR_i × Premium_i. |
| &nbsp;&nbsp;`.fit` | `(self, tri: quflow_actuarial.reserving.Triangle) -> quflow_actuarial.reserving.ReserveResult` |  |
| class `CapeCod` | `(premium: Sequence[float], cl: Optional[quflow_actuarial.reserving.ChainLadder] = None)` | ELR estimated from the data: ELR = Σ C_i / Σ (P_i / CDF_i) (used-up premium), then BF. |
| &nbsp;&nbsp;`.fit` | `(self, tri: quflow_actuarial.reserving.Triangle) -> quflow_actuarial.reserving.ReserveResult` |  |
| class `ChainLadder` | `(method: str = 'volume', tail: float = 1.0, exclude_high_low: bool = False, n_periods: Optional[int] = None)` |  |
| &nbsp;&nbsp;`.fit` | `(self, tri: quflow_actuarial.reserving.Triangle) -> quflow_actuarial.reserving.ReserveResult` |  |
| class `Mack` | `()` | Mack (1993) distribution-free chain ladder standard errors. |
| &nbsp;&nbsp;`.fit` | `(self, tri: quflow_actuarial.reserving.Triangle) -> quflow_actuarial.reserving.ReserveResult` |  |
| class `ODPBootstrap` | `(n_sims: int = 2000, seed: int = 2026, process: str = 'gamma')` | Over-dispersed Poisson bootstrap of the chain ladder (England & Verrall 2002). |
| &nbsp;&nbsp;`.fit` | `(self, tri: quflow_actuarial.reserving.Triangle) -> quflow_actuarial.reserving.ReserveResult` |  |
| class `ReserveResult` | `(method: str, ultimate: numpy.ndarray, latest: numpy.ndarray, factors: numpy.ndarray, cdf: numpy.ndarray, p...` | ReserveResult(method: str, ultimate: numpy.ndarray, latest: numpy.ndarray, factors: numpy.ndarray, cdf: numpy.ndarray, projected: Optional[numpy.ndarray] = None, se: Optional[numpy.ndarray] = None, total_se: Optional[flo |
| &nbsp;&nbsp;`.cv` | `(self) -> Optional[float]` |  |
| &nbsp;&nbsp;`.ibnr` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.total_ibnr` | `(self) -> float` |  |
| class `Triangle` | `(cumulative: numpy.ndarray, origins: Optional[Sequence] = None, basis: str = 'incurred', currency: str = 'K...` | Cumulative claims triangle (origin × development); NaN below the latest diagonal. |
| &nbsp;&nbsp;`.calendar_diagonals` | `(self) -> Dict[int, List[tuple]]` |  |
| &nbsp;&nbsp;`.from_cumulative` | `(cls, rows: Sequence[Sequence[float]], **kw) -> 'Triangle'` |  |
| &nbsp;&nbsp;`.from_incremental` | `(cls, rows: Sequence[Sequence[float]], **kw) -> 'Triangle'` |  |
| &nbsp;&nbsp;`.incremental` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.latest` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.latest_dev` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.link_ratios` | `(self) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.shape` | `(self)` |  |
| def `actual_vs_expected_development` | `(tri_prev: quflow_actuarial.reserving.Triangle, tri_now: quflow_actuarial.reserving.Triangle) -> numpy.ndarray` | One-period A vs E of incremental development using last period's chain-ladder factors. |
| def `curve_fit_tail` | `(f: numpy.ndarray, extra: int = 50, use_last: int = 5) -> float` | Exponential decay tail: fit ln(f_j − 1) = a + b j on the last factors > 1 and extrapolate. |
| def `development_factors` | `(tri: quflow_actuarial.reserving.Triangle, method: str = 'volume', exclude_high_low: bool = False, n_period...` | Age-to-age factors f_j. 'volume': ΣC_{i,j+1}/ΣC_{i,j}; 'simple': mean of link ratios. ``n_periods`` uses only the latest n origins available at each age. |
| def `expected_loss_ratio_method` | `(premium: Sequence[float], elr, latest_paid: Sequence[float]) -> quflow_actuarial.reserving.ReserveResult` |  |

### `quflow_actuarial.life`

Life contingencies and mortality modelling.

Survival: ₜpₓ = l_{x+t}/lₓ, ₜqₓ = 1 − ₜpₓ. Assurances (paid end of year of death) and
annuities on a curtate life table with annual-effective interest i:
  A_x = Σ_k v^{k+1} ₖpₓ q_{x+k};  ä_x = Σ_k vᵏ ₖpₓ;  A_x = 1 − d ä_x  (identity used as a test).
Term A¹_{x:n}, pure endowment ₙEₓ = vⁿ ₙpₓ, endowment A_{x:n} = A¹_{x:n} + ₙEₓ.
m-thly annuities use UDD: ä_x^(m) = α(m) ä_x − β(m), α=i d/(i^(m) d^(m)), β=(i−i^(m))/(i^(m) d^(m)).
Mortality models: Gompertz–Makeham law, Lee–Carter (SVD), Cairns–Blake–Dowd (per-year OLS).
All bundled tables are SYNTHETIC (generated from a stated law) — not published population tables.

| Object | Signature | Summary |
|---|---|---|
| class `GompertzMakeham` | `(A: float = 0.0005, B: float = 3e-05, c: float = 1.1) -> None` | μ_x = A + B cˣ.  ₜpₓ = exp(−A t − B cˣ (cᵗ − 1)/ln c). |
| &nbsp;&nbsp;`.fit` | `(cls, ages, deaths, exposure)` | Poisson MLE for central rates on ages (log-parameterised Nelder–Mead). |
| &nbsp;&nbsp;`.mu` | `(self, x)` |  |
| &nbsp;&nbsp;`.qx` | `(self, x)` |  |
| &nbsp;&nbsp;`.tpx` | `(self, t, x)` |  |
| class `LeeCarter` | `(a: numpy.ndarray, b: numpy.ndarray, k: numpy.ndarray, explained: float) -> None` | log m_{x,t} = a_x + b_x k_t, Σb_x = 1, Σk_t = 0 (SVD fit); k_t forecast as RW with drift. |
| &nbsp;&nbsp;`.drift` | `(self) -> float` |  |
| &nbsp;&nbsp;`.drift_sd` | `(self) -> float` |  |
| &nbsp;&nbsp;`.fit` | `(cls, log_m: numpy.ndarray) -> 'LeeCarter'` |  |
| &nbsp;&nbsp;`.forecast` | `(self, h: int, n_sims: int = 0, rng: Optional[numpy.random._generator.Generator] = None) -> numpy...` | Central forecast (n_sims=0) of log m for h years ahead, or simulated paths (n_sims, ages, h). |
| class `LifeTable` | `(ages: Sequence[int], qx: Sequence[float], radix: float = 100000.0, label: str = 'user')` |  |
| &nbsp;&nbsp;`.A` | `(self, x: int, i: float, n: Optional[int] = None) -> float` | Whole life (n=None) or term assurance A¹_{x:n}, benefit end of year of death. |
| &nbsp;&nbsp;`.A_continuous_udd` | `(self, x: int, i: float, n: Optional[int] = None) -> float` | Ā = (i/δ) A under UDD. |
| &nbsp;&nbsp;`.a_due` | `(self, x: int, i: float, n: Optional[int] = None) -> float` | ä_x or temporary ä_{x:n}. |
| &nbsp;&nbsp;`.a_due_m` | `(self, x: int, i: float, m: int, n: Optional[int] = None) -> float` | m-thly annuity-due under UDD: α(m) ä − β(m)(1 − ₙEₓ). |
| &nbsp;&nbsp;`.a_immediate` | `(self, x: int, i: float, n: Optional[int] = None) -> float` |  |
| &nbsp;&nbsp;`.complete_expectation` | `(self, x: int) -> float` | e̊_x ≈ e_x + ½ under UDD. |
| &nbsp;&nbsp;`.curtate_expectation` | `(self, x: int) -> float` | e_x = Σ_{k≥1} ₖpₓ. |
| &nbsp;&nbsp;`.deferred_A` | `(self, x: int, u: int, i: float) -> float` |  |
| &nbsp;&nbsp;`.deferred_a_due` | `(self, x: int, u: int, i: float, n: Optional[int] = None) -> float` |  |
| &nbsp;&nbsp;`.deferred_q` | `(self, u: int, t: int, x: int) -> float` | u¦tqx = ᵤpₓ − ᵤ₊ₜpₓ. |
| &nbsp;&nbsp;`.endowment` | `(self, x: int, n: int, i: float) -> float` |  |
| &nbsp;&nbsp;`.from_csv` | `(cls, path: str) -> 'LifeTable'` |  |
| &nbsp;&nbsp;`.from_law` | `(cls, law: 'GompertzMakeham', x0: int = 0, omega: int = 120, label: str = 'synthetic-GM') -> 'Lif...` |  |
| &nbsp;&nbsp;`.gross_premium` | `(self, x: int, i: float, sum_insured: float, n: int, initial_expense: float, renewal_expense_rate...` | G ä = S A + I + e G (ä − 1) + c ä  →  G = (S A + I + c ä) / (ä − e(ä − 1)). |
| &nbsp;&nbsp;`.increasing_A` | `(self, x: int, i: float, n: Optional[int] = None) -> float` | (IA)_x: benefit k+1 if death in year k+1. |
| &nbsp;&nbsp;`.l` | `(self, x) -> float` |  |
| &nbsp;&nbsp;`.nEx` | `(self, x: int, n: int, i: float) -> float` |  |
| &nbsp;&nbsp;`.net_premium` | `(self, x: int, i: float, benefit: str = 'whole_life', n: Optional[int] = None, premium_term: Opti...` | Equivalence principle: P ä = S × A (annual premiums in advance). |
| &nbsp;&nbsp;`.prospective_reserve` | `(self, x: int, t: int, i: float, premium: float, benefit: str = 'whole_life', n: Optional[int] = ...` | ₜV = S·A_{x+t(:n−t)} − P·ä_{x+t(:n−t)}. |
| &nbsp;&nbsp;`.qx` | `(self, x) -> float` |  |
| &nbsp;&nbsp;`.reserve_recursion_check` | `(self, x: int, t: int, i: float, premium: float, sum_insured: float = 1.0) -> float` | Fackler/Thiele discrete: (ₜV + P)(1+i) = q S + p ₜ₊₁V. Returns the residual (≈0). |
| &nbsp;&nbsp;`.retrospective_reserve` | `(self, x: int, t: int, i: float, premium: float, sum_insured: float = 1.0) -> float` | ₜV = (P ä_{x:t} − S A¹_{x:t}) / ₜEₓ (equals prospective under the same basis). |
| &nbsp;&nbsp;`.tpx` | `(self, t: int, x: int) -> float` |  |
| &nbsp;&nbsp;`.tqx` | `(self, t: int, x: int) -> float` |  |
| def `cbd_fit` | `(q: numpy.ndarray, ages: Sequence[float]) -> numpy.ndarray` | Cairns–Blake–Dowd: logit q_{x,t} = κ1_t + κ2_t (x − x̄). Returns κ (2 × years) by OLS per year. |
| def `improvement_scale` | `(base_q: Sequence[float], annual_improvement: Sequence[float], years: int) -> numpy.ndarray` | q_{x, t} = q_x (1 − AI_x)^t. |
| def `joint_life_a_due` | `(t1: quflow_actuarial.life.LifeTable, x: int, t2: quflow_actuarial.life.LifeTable, y: int, i: float) -> float` | ä_{xy} assuming independent lives: Σ vᵏ ₖpₓ ₖp_y. |
| def `last_survivor_a_due` | `(t1: quflow_actuarial.life.LifeTable, x: int, t2: quflow_actuarial.life.LifeTable, y: int, i: float) -> float` | ä_{x̄ȳ} = ä_x + ä_y − ä_{xy}. |
| def `reversionary_annuity` | `(t_payee: quflow_actuarial.life.LifeTable, y: int, t_failing: quflow_actuarial.life.LifeTable, x: int, i: f...` | a_{x¦y} = a_y − a_{xy} (annual, immediate): pays to (y) after the death of (x). |
| def `synthetic_mortality_surface` | `(ages: Sequence[int], years: Sequence[int], law: quflow_actuarial.life.GompertzMakeham = None, improvement:...` | SYNTHETIC deaths/exposure/log-rates generated from a GM law with improvement and Poisson noise. |

### `quflow_actuarial.multistate`

Multi-state models for health, disability and long-term care.

Continuous-time Markov model with transition intensities μ^{ij}(x). Transition probabilities
solve Kolmogorov's forward equations  d/dt P(t) = P(t) Q(x+t); for constant intensities
P(t) = exp(Q t). Discrete annual models use a transition matrix per age.
Clinical diagnosis and medical prediction are out of scope (K.2 Engine 6).

| Object | Signature | Summary |
|---|---|---|
| class `MultiStateModel` | `(states: Sequence[str], intensities: Callable[[float], numpy.ndarray])` |  |
| &nbsp;&nbsp;`.check_generator` | `(self, x: float) -> bool` |  |
| &nbsp;&nbsp;`.constant` | `(cls, states: Sequence[str], rates: Dict[tuple, float]) -> 'MultiStateModel'` |  |
| &nbsp;&nbsp;`.epv_annuity` | `(self, x: float, start: str, in_state: str, delta: float, horizon: float, steps_per_year: int = 1...` | EPV of a continuous annuity of 1 p.a. while in ``in_state``: ∫ e^{−δt} P_{start,in}(t) dt. |
| &nbsp;&nbsp;`.epv_transition_benefit` | `(self, x: float, start: str, frm: str, to: str, delta: float, horizon: float, steps_per_year: int...` | EPV of 1 paid on each transition frm→to: ∫ e^{−δt} P_{start,frm}(t) μ^{frm,to}(x+t) dt. |
| &nbsp;&nbsp;`.transition_matrix` | `(self, x: float, t: float, steps: int = 400) -> numpy.ndarray` | P(x, x+t) by RK4 on Kolmogorov forward equations (exact via expm if Q is constant). |
| &nbsp;&nbsp;`.transition_matrix_constant` | `(self, t: float) -> numpy.ndarray` |  |
| def `discrete_projection` | `(P_by_year: Sequence[numpy.ndarray], initial: Sequence[float]) -> numpy.ndarray` | Occupancy vector by year for a discrete-time model: π_{t+1} = π_t P_t. |
| def `healthy_sick_dead` | `(age_fn_incidence: Callable[[float], float], recovery: float, mortality_healthy: Callable[[float], float], ...` | Standard 3-state disability income model (H, S, D). |
| def `waiting_period_factor` | `(recovery_rate: float, waiting_years: float) -> float` | Probability a sickness lasts beyond the waiting period under a constant exit rate. |

### `quflow_actuarial.behaviour`

Policyholder behaviour: lapse, persistency and retention via survival analysis.

Kaplan–Meier with Greenwood variance, Nelson–Aalen cumulative hazard, Cox proportional
hazards (Newton–Raphson, Breslow ties), discrete-time logistic hazard, competing risks
(cumulative incidence) and persistency projection. Sensitive attributes require a lawful
basis and must not be inferred (K.2 Engine 7.3).

| Object | Signature | Summary |
|---|---|---|
| class `CoxResult` | `(beta: numpy.ndarray, se: numpy.ndarray, loglik: float, iterations: int, names: List[str]) -> None` | CoxResult(beta: numpy.ndarray, se: numpy.ndarray, loglik: float, iterations: int, names: List[str]) |
| &nbsp;&nbsp;`.hazard_ratios` | `(self) -> Dict[str, float]` |  |
| class `KMResult` | `(times: numpy.ndarray, survival: numpy.ndarray, at_risk: numpy.ndarray, events: numpy.ndarray, se: numpy.nd...` | KMResult(times: numpy.ndarray, survival: numpy.ndarray, at_risk: numpy.ndarray, events: numpy.ndarray, se: numpy.ndarray) |
| &nbsp;&nbsp;`.at` | `(self, t: float) -> float` |  |
| &nbsp;&nbsp;`.ci` | `(self, conf: float = 0.95)` | Log–log transformed pointwise interval (stays inside [0,1]). |
| &nbsp;&nbsp;`.median` | `(self) -> Optional[float]` |  |
| def `cox_ph` | `(durations, events, X, names: Optional[Sequence[str]] = None, max_iter: int = 50, tol: float = 1e-10) -> qu...` | Cox partial likelihood with Breslow ties, Newton–Raphson. |
| def `cumulative_incidence` | `(durations, cause: Sequence[int], of_cause: int) -> Dict[str, numpy.ndarray]` | Aalen–Johansen cumulative incidence for competing risks (cause 0 = censored). |
| def `kaplan_meier` | `(durations: Sequence[float], events: Sequence[bool]) -> quflow_actuarial.behaviour.KMResult` | Ŝ(t) = Π_{tᵢ≤t}(1 − dᵢ/nᵢ); Greenwood Var = Ŝ² Σ dᵢ/(nᵢ(nᵢ−dᵢ)). |
| def `nelson_aalen` | `(durations, events) -> Dict[str, numpy.ndarray]` |  |
| def `persistency_projection` | `(lapse_rates: Sequence[float], mortality: Sequence[float], initial: float = 1.0) -> numpy.ndarray` | Policies in force at the start of each year with independent annual decrements applied in the order death then lapse (dependent rates: (aq)_lapse = q_lapse(1 − q_death/2) under UDD-style approximation is NOT applied here |
| def `retention_curve` | `(cohort_sizes: Sequence[int], active_by_period: Sequence[Sequence[int]]) -> numpy.ndarray` | Customer retention: share of each cohort still active by period (rows = cohorts). |
| def `synthetic_lapse_data` | `(n: int, seed: int = 5, base_rate: float = 0.12, effect: float = 0.6, max_years: int = 10)` | SYNTHETIC policies with a binary covariate (e.g. 'monthly_mobile_money') that multiplies the hazard by e^effect. |

### `quflow_actuarial.aggregate`

Aggregate loss S = X₁ + … + X_N: moments, Monte Carlo, Panjer recursion and FFT.

Moments: E[S] = E[N]E[X];  Var[S] = E[N]Var[X] + Var[N]E[X]².
Panjer (a,b,0) class: Poisson (a=0, b=λ), NegBin (a=β/(1+β), b=(r−1)a), Binomial (a=−q/(1−q), b=(n+1)q/(1−q)).
  g₀ = P_N(f₀);  g_s = [1/(1 − a f₀)] Σ_{j=1}^{s} (a + b j/s) f_j g_{s−j}.
FFT: g = IFFT(P_N(FFT(f))) on a padded grid (wrap-around error controlled by padding).
Discretisation: rounding (mass at multiples of h) or mean-preserving (local moment matching).
Monte Carlo results are estimates with standard errors; Panjer/FFT are numerical approximations
whose error comes from discretisation (span h) and truncation.

| Object | Signature | Summary |
|---|---|---|
| class `AggregateResult` | `(method: str, kind: str, mean: float, sd: float, quantiles: Dict[float, float], tvar: Dict[float, float], s...` | AggregateResult(method: str, kind: str, mean: float, sd: float, quantiles: Dict[float, float], tvar: Dict[float, float], standard_error: Optional[float] = None, samples: Optional[numpy.ndarray] = None, pmf: Optional[nump |
| &nbsp;&nbsp;`.expected_loss` | `(self)` |  |
| def `aggregate_monte_carlo` | `(freq, sev, n_sims: int, seed: int, levels=(0.5, 0.9, 0.95, 0.99, 0.995), per_occurrence_limit: Optional[fl...` |  |
| def `aggregate_numerical` | `(freq, sev, h: float, n: int, method: str = 'panjer', discretisation: str = 'rounding', levels=(0.5, 0.9, 0...` |  |
| def `compound_moments` | `(freq: quflow_actuarial.distributions.Distribution, sev: quflow_actuarial.distributions.Distribution) -> Di...` |  |
| def `discretise` | `(sev: quflow_actuarial.distributions.Distribution, h: float, n: int, method: str = 'rounding') -> numpy.nda...` | Severity mass function on {0, h, 2h, …, (n−1)h}; residual tail mass placed at the last point. |
| def `fft_aggregate` | `(freq: quflow_actuarial.distributions.Distribution, f: numpy.ndarray, n_out: int, pad_factor: int = 4) -> n...` |  |
| def `panjer` | `(freq: quflow_actuarial.distributions.Distribution, f: numpy.ndarray, n_out: Optional[int] = None) -> numpy...` |  |
| def `stop_loss_premium` | `(g: numpy.ndarray, h: float, d: float) -> float` | E[(S − d)+] from a discrete aggregate pmf. |

### `quflow_actuarial.simulation`

Monte Carlo infrastructure: seeded engine, batching, convergence, variance reduction,
quasi-Monte Carlo, importance sampling and nested simulation with proxy models.

Every estimator returns its standard error; variance-reduction functions report the
variance-reduction factor versus crude MC on the same budget. Proxy models never silently
replace full calculations: they carry an out-of-domain check and a validation error.

| Object | Signature | Summary |
|---|---|---|
| class `MCEstimate` | `(estimate: float, standard_error: float, n: int, method: str, ci95: tuple = (), diagnostics: Dict[str, floa...` | MCEstimate(estimate: float, standard_error: float, n: int, method: str, ci95: tuple = (), diagnostics: Dict[str, float] = <factory>) |
| class `MonteCarloEngine` | `(simulations: int = 100000, seed: int = 42, batch_size: int = 25000)` | Seeded, batched MC with independent PCG64 streams per batch (reproducible in parallel). |
| &nbsp;&nbsp;`.aggregate_loss` | `(self, frequency, severity, levels=(0.95, 0.99, 0.995))` |  |
| &nbsp;&nbsp;`.run` | `(self, sampler: Callable[[numpy.random._generator.Generator, int], numpy.ndarray]) -> Dict[str, o...` |  |
| &nbsp;&nbsp;`.streams` | `(self, n_batches: int) -> List[numpy.random._generator.Generator]` |  |
| class `PolynomialProxy` | `(degree: int, coef: numpy.ndarray, domain: tuple, validation_rmse: float, training_fingerprint: str, approv...` | Least-squares polynomial proxy for a valuation function (LSMC style), with governance fields. |
| &nbsp;&nbsp;`.fit` | `(cls, x_train, y_train, x_val, y_val, degree: int = 3) -> 'PolynomialProxy'` |  |
| &nbsp;&nbsp;`.predict` | `(self, x, allow_unapproved: bool = False)` |  |
| def `antithetic` | `(f: Callable[[numpy.ndarray], numpy.ndarray], n: int, d: int, rng) -> quflow_actuarial.simulation.MCEstimate` | Pairs (U, 1−U); n total evaluations. Helps when f is monotone in U. |
| def `control_variate` | `(y: numpy.ndarray, c: numpy.ndarray, c_mean: float) -> quflow_actuarial.simulation.MCEstimate` | θ̂ = ȳ − b(c̄ − E[c]), b = Cov(y,c)/Var(c) estimated from the same sample (small bias O(1/n)). |
| def `convergence_table` | `(samples: numpy.ndarray, checkpoints: Sequence[int]) -> List[Dict[str, float]]` |  |
| def `crude` | `(f: Callable[[numpy.ndarray], numpy.ndarray], n: int, d: int, rng) -> quflow_actuarial.simulation.MCEstimate` |  |
| def `halton` | `(n: int, d: int, rng: Optional[numpy.random._generator.Generator] = None) -> numpy.ndarray` | Halton points; with ``rng`` a random shift (Cranley–Patterson) gives unbiased RQMC replicates. |
| def `importance_sampling_normal_tail` | `(threshold: float, n: int, rng) -> quflow_actuarial.simulation.MCEstimate` | P(Z > c) for Z~N(0,1) via exponential tilting to N(c,1): weight w = exp(−cY + c²/2). |
| def `latin_hypercube` | `(n: int, d: int, rng) -> numpy.ndarray` |  |
| def `nested_simulation` | `(outer: Callable[[numpy.random._generator.Generator, int], numpy.ndarray], inner_value: Callable[[numpy.nda...` | Outer real-world scenarios → inner risk-neutral (or valuation) MC per scenario. |
| def `required_simulations` | `(sd: float, half_width: float, conf: float = 0.95) -> int` | n ≥ (z σ / h)² to get a ±h CI on a mean (variance-based; ignores tail-quantile needs). |
| def `rqmc` | `(f: Callable[[numpy.ndarray], numpy.ndarray], n: int, d: int, replicates: int, seed: int) -> quflow_actuari...` |  |
| def `stratified_1d` | `(f: Callable[[numpy.ndarray], numpy.ndarray], n: int, strata: int, rng) -> quflow_actuarial.simulation.MCEs...` | Equal-probability strata on U(0,1) with proportional allocation. |
| def `van_der_corput` | `(n: int, base: int = 2, skip: int = 1) -> numpy.ndarray` |  |
| def `variance_reduction_factor` | `(crude_se: float, other_se: float) -> float` |  |

### `quflow_actuarial.esg`

Economic scenario generation: short-rate models, correlated asset/inflation/FX scenarios.

Vasicek  dr = a(b − r)dt + σ dW  (exact Gaussian transition; closed-form ZCB price).
CIR      dr = a(b − r)dt + σ√r dW (exact non-central χ² transition; Feller 2ab ≥ σ² keeps r > 0).
Simulated scenarios describe *possible* paths under stated assumptions — they are not predictions.

| Object | Signature | Summary |
|---|---|---|
| class `CIR` | `(a: float, b: float, sigma: float) -> None` | CIR(a: float, b: float, sigma: float) |
| &nbsp;&nbsp;`.feller` | `(self) -> bool` |  |
| &nbsp;&nbsp;`.simulate` | `(self, r0: float, T: float, steps: int, n: int, rng) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.zcb_price` | `(self, r0: float, T: float) -> float` |  |
| class `ScenarioSet` | `(name: str, version: str, variables: Dict[str, numpy.ndarray], assumptions: Dict[str, object], seed: Option...` | ScenarioSet(name: str, version: str, variables: Dict[str, numpy.ndarray], assumptions: Dict[str, object], seed: Optional[int], kind: str = 'stochastic', note: str = 'Scenarios illustrate possible outcomes under stated as |
| class `Vasicek` | `(a: float, b: float, sigma: float) -> None` | Vasicek(a: float, b: float, sigma: float) |
| &nbsp;&nbsp;`.mean` | `(self, r0: float, t: float) -> float` |  |
| &nbsp;&nbsp;`.simulate` | `(self, r0: float, T: float, steps: int, n: int, rng) -> numpy.ndarray` |  |
| &nbsp;&nbsp;`.variance` | `(self, t: float) -> float` |  |
| &nbsp;&nbsp;`.zcb_price` | `(self, r0: float, T: float) -> float` | P(0,T) = A(T) e^{−B(T) r0}, B = (1 − e^{−aT})/a, ln A = (B − T)(a²b − σ²/2)/a² − σ²B²/(4a). |
| def `correlated_economy` | `(n: int, years: int, corr: numpy.ndarray, seed: int, equity_mu: float = 0.1, equity_sigma: float = 0.2, inf...` | Annual correlated shocks for (equity log-return, inflation AR(1) innovation, FX log-change). |
| def `deterministic_shock` | `(base_curve_spots: Sequence[float], shock_bp: float) -> numpy.ndarray` |  |
| def `discount_factors_from_paths` | `(r: numpy.ndarray, T: float) -> numpy.ndarray` | Pathwise exp(−∫r dt) by the trapezoid rule. |

### `quflow_actuarial.projection`

Actuarial cash-flow projection for model points and ALM calculations.

Annual projection of a block of level-premium term or endowment policies with
mortality and lapse decrements (dependent rates, deaths before lapses), expenses and
commission. Produces expected cash flows by year and present values on a yield curve.

| Object | Signature | Summary |
|---|---|---|
| class `Basis` | `(table: quflow_actuarial.life.LifeTable, lapse: Sequence[float], expense_per_policy: float, expense_inflati...` | Basis(table: quflow_actuarial.life.LifeTable, lapse: Sequence[float], expense_per_policy: float, expense_inflation: float, commission_rates: Sequence[float], mortality_multiplier: float = 1.0) |
| class `ModelPoint` | `(mp_id: str, age: int, term: int, sum_insured: float, annual_premium: float, policies: float, product: str ...` | ModelPoint(mp_id: str, age: int, term: int, sum_insured: float, annual_premium: float, policies: float, product: str = 'term', cohort: str = '2026') |
| def `alm_summary` | `(asset_cf: Sequence[float], liab_cf: Sequence[float], curve: quflow_actuarial.finmath.YieldCurve, shocks_bp...` |  |
| def `liability_cashflows` | `(cf: Dict[str, numpy.ndarray]) -> numpy.ndarray` | Net liability outgo per year (end-of-year convention approximation for ALM). |
| def `present_values` | `(cf: Dict[str, numpy.ndarray], curve: quflow_actuarial.finmath.YieldCurve) -> Dict[str, float]` |  |
| def `project` | `(mp: quflow_actuarial.projection.ModelPoint, basis: quflow_actuarial.projection.Basis) -> Dict[str, numpy.n...` |  |
| def `project_portfolio` | `(mps: Sequence[quflow_actuarial.projection.ModelPoint], basis: quflow_actuarial.projection.Basis, curve: qu...` |  |

### `quflow_actuarial.ifrs17`

IFRS 17 actuarial calculation SUPPORT (not compliance).

Provides fulfilment-cash-flow building blocks for configurable workflows:
* PV of future cash flows (outflows − inflows) on a locked-in or current curve;
* risk adjustment by configurable methods (cost of capital, confidence level);
* contractual service margin at initial recognition and a simple roll-forward
  (interest accretion at the locked-in rate, release by coverage units);
* onerous-contract loss component; PAA liability for remaining coverage.
The insurer remains responsible for accounting policies, grouping, judgements and controls.

| Object | Signature | Summary |
|---|---|---|
| class `CSMRollRow` | `(period: int, opening: float, accretion: float, changes_future_service: float, release: float, closing: flo...` | CSMRollRow(period: int, opening: float, accretion: float, changes_future_service: float, release: float, closing: float, coverage_units_provided: float, coverage_units_remaining: float) |
| class `IFRS17Output` | `(group_id: str, cohort: str, measurement_model: str, valuation_date: str, currency: str, assumption_version...` | IFRS17Output(group_id: str, cohort: str, measurement_model: str, valuation_date: str, currency: str, assumption_version: str, curve_ref: str, pv_fcf: float, risk_adjustment: float, csm: float, loss_component: float, line |
| class `InitialRecognition` | `(pv_fcf: float, risk_adjustment: float, fulfilment_cash_flows: float, csm: float, loss_component: float, on...` | InitialRecognition(pv_fcf: float, risk_adjustment: float, fulfilment_cash_flows: float, csm: float, loss_component: float, onerous: bool) |
| def `csm_roll_forward` | `(opening_csm: float, locked_in_rate: float, coverage_units: Sequence[float], future_service_changes: Option...` | Each period: accrete at the locked-in rate, adjust for future-service changes, then release CSM × units provided / (units provided + units remaining). |
| def `implied_confidence_level` | `(pv_distribution: Sequence[float], ra: float) -> float` |  |
| def `initial_recognition` | `(pv_future_cash_flows: float, risk_adjustment: float, pre_recognition_cash_flows: float = 0.0) -> quflow_ac...` | FCF = PV + RA. CSM = max(0, −(FCF + pre-recognition flows)); otherwise a loss component. |
| def `paa_lrc` | `(premiums_received: float, acquisition_cf: float, revenue_recognised: float, acquisition_amortised: float =...` | PAA liability for remaining coverage = premiums received − acquisition CF − revenue + amortisation. |
| def `pv_fcf` | `(outflows: Sequence[float], inflows: Sequence[float], times: Sequence[float], curve: quflow_actuarial.finma...` | PV of future cash flows = PV(outflows) − PV(inflows). |
| def `ra_confidence_level` | `(pv_distribution: Sequence[float], level: float) -> float` | RA = quantile_level(PV of outflows) − mean — and report the implied level (disclosure). |
| def `ra_cost_of_capital` | `(capital_by_year: Sequence[float], coc_rate: float, curve: quflow_actuarial.finmath.YieldCurve) -> float` | RA = Σ_t CoC × Capital_t × DF(t+1) (capital held during year t+1). |

### `quflow_claims.model`

Claims-operations data model (operational references only — not the claims system of record).

| Object | Signature | Summary |
|---|---|---|
| class `Assessor` | `(assessor_id: str, home_lat: float, home_lon: float, shift: Tuple[float, float] = (0.0, 540.0), skills: Set...` | Assessor(assessor_id: str, home_lat: float, home_lon: float, shift: Tuple[float, float] = (0.0, 540.0), skills: Set[str] = <factory>, speed_kmh: float = 30.0) |
| class `Claim` | `(claim_id: str, claim_type: str = 'motor', region: str = 'Nairobi', reported: float = 0.0, last_activity: f...` | Claim(claim_id: str, claim_type: str = 'motor', region: str = 'Nairobi', reported: float = 0.0, last_activity: float = 0.0, sla_due: float = 10.0, complexity: float = 1.0, effort_hours: float = 4.0, urgency: float = 0.0, |
| class `Inspection` | `(inspection_id: str, claim_id: str, lat: float, lon: float, duration_min: float, window: Tuple[float, float...` | Inspection(inspection_id: str, claim_id: str, lat: float, lon: float, duration_min: float, window: Tuple[float, float], required_skills: Tuple[str, ...] = (), priority: float = 1.0) |
| class `Provider` | `(provider_id: str, category: str, regions: Set[str], capacity: int, current_jobs: int, certified: bool, app...` | Provider(provider_id: str, category: str, regions: Set[str], capacity: int, current_jobs: int, certified: bool, approved: bool, quality_score: float, turnaround_days: float, unit_cost: float, conflicts: Set[str] = <facto |
| class `Resource` | `(resource_id: str, role: str = 'adjuster', team: str = 'A', skills: Set[str] = <factory>, certifications: D...` | Resource(resource_id: str, role: str = 'adjuster', team: str = 'A', skills: Set[str] = <factory>, certifications: Dict[str, datetime.date] = <factory>, regions: Set[str] = <factory>, capacity_hours: float = 40.0, current |
| &nbsp;&nbsp;`.remaining_hours` | `(self) -> float` |  |

### `quflow_claims.prioritisation`

Claims prioritisation and triage (operational order of work, never a coverage decision).

Score  Pᵢ = w_u Uᵢ + w_s Sᵢ + w_c Cᵢ + w_d Dᵢ + w_e Eᵢ  with components in [0, 1]:
  U urgency (intake urgency, safety, vulnerability), S service-level pressure
  (1 − remaining/horizon, clipped), C complexity-adjusted importance (complexity raises
  priority — complex claims are never penalised), D inactivity, E escalation.
Safeguards: safety/emergency and statutory-clock claims are lifted to at least 'critical'/'urgent'
by rule, *before* scoring; the engine has no 'deny' or 'reject' output; fraud referrals are
routed to investigation queues without lowering service priority.

| Object | Signature | Summary |
|---|---|---|
| class `PriorityPolicy` | `(weights: Dict[str, float] = <factory>, sla_horizon_days: float = 10.0, inactivity_cap_days: float = 14.0, ...` | PriorityPolicy(weights: Dict[str, float] = <factory>, sla_horizon_days: float = 10.0, inactivity_cap_days: float = 14.0, thresholds: Dict[str, float] = <factory>, mode: str = 'weighted', version: str = '1.0') |
| class `PriorityRecord` | `(claim_id: str, score: float, priority_class: str, components: Dict[str, float], reasons: List[str], queue:...` | PriorityRecord(claim_id: str, score: float, priority_class: str, components: Dict[str, float], reasons: List[str], queue: str, rank: int = 0, supervisor_review: bool = False) |
| def `ahp_weights` | `(pairwise: numpy.ndarray) -> Dict[str, float]` | Analytic Hierarchy Process: principal eigenvector weights + consistency ratio (MCDA option). |
| def `components` | `(c: quflow_claims.model.Claim, now: float, p: quflow_claims.prioritisation.PriorityPolicy) -> Dict[str, float]` |  |
| def `monotonicity_check` | `(claim: quflow_claims.model.Claim, policy: quflow_claims.prioritisation.PriorityPolicy, now: float = 0.0) -...` | Guardrail test: increasing complexity or effort must never lower the priority score. |
| def `prioritise` | `(claims: Sequence[quflow_claims.model.Claim], policy: quflow_claims.prioritisation.PriorityPolicy, now: flo...` |  |

### `quflow_claims.assignment`

Adjuster / reviewer assignment under hard eligibility constraints.

Eligibility (hard): available, required skills ⊆ skills, required certifications valid on the
assignment date, region covered, authority ≥ reserve estimate, no conflict of interest,
remaining claim slots and hours. Ineligible pairs are never assigned (guardrails 4–6).

Optimisation: min Σ c_ij x_ij s.t. each claim ≤ 1 resource, each resource ≤ its slots — solved
exactly by expanding each resource into k slot-columns with increasing marginal workload cost
and running the Hungarian algorithm (proven optimal for the expanded problem). A greedy
baseline is provided for comparison and reported as "heuristic".

| Object | Signature | Summary |
|---|---|---|
| class `AssignmentSolution` | `(status: str, assignments: Dict[str, str], unassigned: Dict[str, List[str]], objective_value: float, explan...` | AssignmentSolution(status: str, assignments: Dict[str, str], unassigned: Dict[str, List[str]], objective_value: float, explanations: Dict[str, str], solver: str, diagnostics: Dict[str, object] = <factory>, requires_appro |
| class `AssignmentWeights` | `(skill_depth: float = 1.0, distance_per_km: float = 0.02, load: float = 2.0, continuity: float = 3.0, cost:...` | AssignmentWeights(skill_depth: float = 1.0, distance_per_km: float = 0.02, load: float = 2.0, continuity: float = 3.0, cost: float = 0.0) |
| def `eligibility` | `(c: quflow_claims.model.Claim, r: quflow_claims.model.Resource, on: datetime.date) -> Tuple[bool, str]` |  |
| def `greedy_assignment` | `(claims: Sequence[quflow_claims.model.Claim], resources: Sequence[quflow_claims.model.Resource], on: dateti...` | First-come cheapest-eligible baseline (claims in the given priority order). |
| def `optimise_assignment` | `(claims: Sequence[quflow_claims.model.Claim], resources: Sequence[quflow_claims.model.Resource], on: dateti...` |  |
| def `verify_assignment` | `(sol: quflow_claims.assignment.AssignmentSolution, claims: Sequence[quflow_claims.model.Claim], resources: ...` | Independent feasibility check — returns a list of violations (empty = feasible). |

### `quflow_claims.workload`

Workload measurement and balancing.

Workload ≠ claim count: weighted workload = Σ remaining effort hours × (1 + deadline pressure).
Balancing minimises the maximum utilisation (min–max) by moving *unlocked* claims only,
with a cap on reassignments to preserve continuity. LPT gives a 4/3-approximation for the
pure makespan problem; the lower bound max(max job, total/m) certifies quality.

| Object | Signature | Summary |
|---|---|---|
| class `BalanceResult` | `(before: Dict[str, float], after: Dict[str, float], moves: List[Tuple[str, str, str]], imbalance_before: Di...` | BalanceResult(before: Dict[str, float], after: Dict[str, float], moves: List[Tuple[str, str, str]], imbalance_before: Dict[str, float], imbalance_after: Dict[str, float], explanations: List[str] = <factory>, requires_app |
| class `WorkItem` | `(claim_id: str, owner: str, hours: float, skill: str = 'general', locked: bool = False) -> None` | WorkItem(claim_id: str, owner: str, hours: float, skill: str = 'general', locked: bool = False) |
| def `balance` | `(items: Sequence[quflow_claims.workload.WorkItem], capacity: Dict[str, float], skills: Dict[str, Set[str]],...` | Local search: repeatedly move the unlocked item from the most-utilised resource that most reduces max utilisation to an eligible less-utilised resource; stop at max_moves or no gain. |
| def `imbalance_metrics` | `(util: Dict[str, float]) -> Dict[str, float]` |  |
| def `loads_of` | `(items: Sequence[quflow_claims.workload.WorkItem]) -> Dict[str, float]` |  |
| def `lpt_schedule` | `(hours: Sequence[float], m: int) -> Dict[str, object]` | Longest-processing-time list scheduling on m identical resources + lower bound. |
| def `utilisation` | `(loads: Dict[str, float], capacity: Dict[str, float]) -> Dict[str, float]` |  |
| def `weighted_workload` | `(remaining_hours: Sequence[float], days_to_due: Sequence[float], horizon: float = 10.0) -> float` |  |

### `quflow_claims.scheduling`

Inspection scheduling and routing: VRP with time windows, skills and shifts.

Travel: great-circle distance × road-circuity factor ÷ speed — an ESTIMATE, flagged as such.
Production deployments should supply a road travel-time matrix from OSRM/GraphHopper/HERE/Google
(``travel_matrix`` argument). Straight-line distance is never presented as road time.

Algorithm: regret-2 cheapest insertion respecting time windows, skills and shift end,
followed by intra-route 2-opt and inter-route relocate, accepting only feasible improvements.
Unschedulable inspections are returned with reasons. A full feasibility verifier is provided.

| Object | Signature | Summary |
|---|---|---|
| class `Schedule` | `(routes: Dict[str, List[str]], appointments: Dict[str, Tuple[str, float, float]], unscheduled: Dict[str, st...` | Schedule(routes: Dict[str, List[str]], appointments: Dict[str, Tuple[str, float, float]], unscheduled: Dict[str, str], total_travel_min: float, travel_basis: str, feasible: bool, diagnostics: Dict[str, object] = <factory |
| def `nearest_neighbour_baseline` | `(inspections, assessors, circuity: float = 1.35) -> float` | Naive baseline: each assessor greedily visits the nearest feasible inspection (for comparison). |
| def `schedule_inspections` | `(inspections: Sequence[quflow_claims.model.Inspection], assessors: Sequence[quflow_claims.model.Assessor], ...` |  |
| def `travel_minutes` | `(lat1, lon1, lat2, lon2, speed_kmh: float, circuity: float = 1.35) -> float` |  |
| def `verify_schedule` | `(s: quflow_claims.scheduling.Schedule, inspections, assessors, circuity: float = 1.35, travel_matrix=None) ...` |  |

### `quflow_claims.sla`

Service-level and regulatory clocks, deadline-aware sequencing.

Rule profiles are configuration, not legal advice. A statutory deadline and an internal
service target are different objects. The bundled ``KE_TEMPLATE`` lists the *kinds* of
clocks described in the Kenya Insurance Act (Cap. 487, s.203) and the Insurance (Claims
Management) Guidelines, 2022 with durations deliberately set to ``None``: they must be
filled in and validated by qualified Kenyan legal/compliance professionals before use.

| Object | Signature | Summary |
|---|---|---|
| class `Clock` | `(rule: quflow_claims.sla.SLARule, started: datetime.date, paused_days: int, due: datetime.date, status: str...` | Clock(rule: quflow_claims.sla.SLARule, started: datetime.date, paused_days: int, due: datetime.date, status: str, explanation: str) |
| class `SLARule` | `(rule_id: str, jurisdiction: str, source: str, kind: str, trigger_event: str, milestone: str, duration_days...` | SLARule(rule_id: str, jurisdiction: str, source: str, kind: str, trigger_event: str, milestone: str, duration_days: Optional[int], business_days: bool = True, pause_allowed_on: Tuple[str, ...] = (), claim_types: Tuple[st |
| &nbsp;&nbsp;`.usable` | `(self) -> bool` |  |
| def `add_business_days` | `(start: datetime.date, n: int, holidays: Set[datetime.date] = frozenset()) -> datetime.date` |  |
| def `business_days_between` | `(a: datetime.date, b: datetime.date, holidays: Set[datetime.date] = frozenset()) -> int` |  |
| def `compute_clock` | `(rule: quflow_claims.sla.SLARule, trigger_date: datetime.date, today: datetime.date, pauses: Sequence[Tuple...` |  |
| def `edd` | `(jobs: Sequence[Tuple[str, float, float]]) -> List[str]` | Earliest due date (minimises maximum lateness on one server). jobs: (id, p, d). |
| def `lateness` | `(sequence: Sequence[str], jobs: Dict[str, Tuple[float, float]]) -> Dict[str, float]` |  |
| def `moore_hodgson` | `(jobs: Sequence[Tuple[str, float, float]]) -> Dict[str, List[str]]` | Minimise the number of late jobs (one server). Returns on-time sequence and late set. |
| def `sla_breach_probability` | `(remaining_work_hours: float, hours_until_due: float, cv: float = 0.5) -> float` | Lognormal completion-time model: P(T > due) with E[T] = remaining work and CV given (a prediction). |
| def `wspt` | `(jobs: Sequence[Tuple[str, float, float]]) -> List[str]` | Weighted shortest processing time (minimises Σ w C). jobs: (id, p, w). |

### `quflow_claims.workflow`

Claims workflows as directed acyclic graphs: validation, critical path and discrete-event simulation.

| Object | Signature | Summary |
|---|---|---|
| class `Task` | `(name: str, duration: float, team: str = 'claims', approval: bool = False) -> None` | Task(name: str, duration: float, team: str = 'claims', approval: bool = False) |
| class `WorkflowGraph` | `(name: str, version: str = '1.0')` |  |
| &nbsp;&nbsp;`.add` | `(self, task: quflow_claims.workflow.Task, after: Sequence[str] = ()) -> 'WorkflowGraph'` |  |
| &nbsp;&nbsp;`.critical_path` | `(self, durations: Optional[Dict[str, float]] = None) -> Dict[str, object]` | CPM: earliest/latest start & finish, total float; the critical path has zero float. |
| &nbsp;&nbsp;`.parallelisable_pairs` | `(self) -> List[Tuple[str, str]]` | Pairs of tasks with no path between them (could run in parallel). |
| &nbsp;&nbsp;`.topological` | `(self) -> List[str]` |  |
| def `mm_c_metrics` | `(lam: float, mu: float, c: int) -> Dict[str, float]` | Analytic M/M/c (Erlang C): P(wait), mean queue wait Wq, utilisation ρ = λ/(cμ). |
| def `simulate_line` | `(arrival_rate: float, stages: Sequence[Tuple[str, float, int]], n_claims: int, seed: int, service_cv: float...` | Discrete-event simulation of claims flowing through sequential stages. |

### `quflow_claims.process_mining`

Process mining on claims event logs (case id, activity, timestamp) from existing claims systems.

| Object | Signature | Summary |
|---|---|---|
| def `bottlenecks` | `(log: Sequence[Tuple[str, str, float]], top: int = 3) -> List[Tuple[Tuple[str, str], float]]` | Rank transitions by total waiting time contributed (mean × frequency). |
| def `conformance` | `(log: Sequence[Tuple[str, str, float]], allowed: Dict[str, Sequence[str]], start: str, end: str) -> Dict[st...` | Token-free conformance check against an allowed directly-follows model: fitness = share of cases whose every transition is allowed and which start/end correctly. |
| def `cycle_times` | `(log: Sequence[Tuple[str, str, float]]) -> Dict[str, float]` |  |
| def `directly_follows` | `(log: Sequence[Tuple[str, str, float]]) -> collections.Counter` |  |
| def `rework` | `(log: Sequence[Tuple[str, str, float]]) -> Dict[str, int]` | Count repeated activities per activity type across cases (rework indicator). |
| def `synthetic_log` | `(n_cases: int, seed: int = 3, rework_prob: float = 0.2, doc_delay: float = 3.0) -> List[Tuple[str, str, flo...` | SYNTHETIC property-claims event log with optional document-request rework loop. |
| def `traces` | `(log: Sequence[Tuple[str, str, float]]) -> Dict[str, List[Tuple[str, float]]]` |  |
| def `transition_waits` | `(log: Sequence[Tuple[str, str, float]]) -> Dict[Tuple[str, str], Dict[str, float]]` | Mean/median elapsed time between directly-following activities — where time is lost. |
| def `variants` | `(log: Sequence[Tuple[str, str, float]]) -> collections.Counter` |  |

### `quflow_claims.providers`

Service-provider allocation (garages, assessors, restoration, medical review).

Hard filters: approved, certified, covers region, capacity, no conflict, quality ≥ threshold.
Score among eligible providers = weighted min–max-normalised (quality ↑, turnaround ↓, cost ↓, load ↓).
Never selects on price alone; scores use case-mix-adjusted quality/turnaround to avoid penalising
providers who take complex work.

| Object | Signature | Summary |
|---|---|---|
| class `ProviderChoice` | `(claim_id: str, provider_id: Optional[str], score: Optional[float], ranking: List[tuple], excluded: Dict[st...` | ProviderChoice(claim_id: str, provider_id: Optional[str], score: Optional[float], ranking: List[tuple], excluded: Dict[str, str], explanation: str) |
| def `allocate_provider` | `(claim_id: str, region: str, category: str, providers: Sequence[quflow_claims.model.Provider], min_quality:...` |  |
| def `case_mix_adjusted` | `(observed: Sequence[float], expected_for_mix: Sequence[float]) -> numpy.ndarray` | O/E ratio: a provider handling harder jobs is compared with the expectation for *its* mix. |

### `quflow_claims.capacity`

Capacity planning, workforce sizing and catastrophe-surge response.

Forecasts here consume demand signals (seasonality, K.2 frequency outputs, cat event feeds);
they are operational predictions with uncertainty, not actuarial claim-cost models.

| Object | Signature | Summary |
|---|---|---|
| class `SurgePlan` | `(status: str, deploy: Dict[str, Dict[str, float]], cost: Optional[float], unmet: Dict[str, float], explanat...` | SurgePlan(status: str, deploy: Dict[str, Dict[str, float]], cost: Optional[float], unmet: Dict[str, float], explanation: List[str], requires_approval: bool = True) |
| def `backlog_projection` | `(opening: float, arrivals: Sequence[float], capacity: Sequence[float]) -> numpy.ndarray` |  |
| def `erlang_c_staff` | `(arrivals_per_hour: float, aht_hours: float, target_wait_hours: float, service_level: float, max_staff: int...` | Smallest c with P(Wait ≤ t) = 1 − C(c,a) e^{−(cμ−λ)t} ≥ SL (Erlang C). |
| def `holt_winters_additive` | `(y: Sequence[float], season: int, alpha: float = 0.3, beta: float = 0.05, gamma: float = 0.2, horizon: int ...` |  |
| def `littles_law_wip` | `(throughput_per_day: float, cycle_time_days: float) -> float` |  |
| def `surge_deployment` | `(demand: Dict[str, float], local_capacity: Dict[str, float], sources: Dict[str, float], cost: Dict[str, Dic...` | LP: choose assessor-days x[s,r] from sources (own regions, temporary pool, outsourced) to cover inspection demand above local capacity; unmet demand u_r is allowed at a high penalty so the plan is always feasible and sho |

### `quflow_claims.settlement`

Settlement workflow coordination: readiness checks and approval routing.

The engine checks *operational prerequisites*; it never decides coverage, liability or denial.

| Object | Signature | Summary |
|---|---|---|
| class `AuthorityBand` | `(upto: float, approvers: Tuple[str, ...]) -> None` | AuthorityBand(upto: float, approvers: Tuple[str, ...]) |
| class `Readiness` | `(claim_id: str, ready: bool, missing: List[str], next_actions: List[str]) -> None` | Readiness(claim_id: str, ready: bool, missing: List[str], next_actions: List[str]) |
| def `approval_route` | `(amount: float, bands: Sequence[quflow_claims.settlement.AuthorityBand], specialist_review: bool = False) -...` |  |
| def `assert_operational_output` | `(labels: Sequence[str]) -> None` | Guardrail: operational engines must not emit coverage/fraud determinations. |
| def `readiness` | `(claim_id: str, status: Dict[str, bool], prerequisites: Sequence[str] = ('documents_received', 'assessment_...` |  |

### `quflow_claims.governance`

Human decision governance: suggested → approved/overridden → executed, with reasons and audit.

| Object | Signature | Summary |
|---|---|---|
| class `Decision` | `(decision_id: str, kind: str, recommendation: Dict[str, Any], config_fingerprint: str, explanation: str, st...` | Decision(decision_id: str, kind: str, recommendation: Dict[str, Any], config_fingerprint: str, explanation: str, state: str = 'suggested', final: Optional[Dict[str, Any]] = None, decided_by: Optional[str] = None, reason: |
| class `DecisionLog` | `(ledger: Optional[quflow_insurance.core.audit.AuditLedger] = None, require_override_reason: bool = True)` |  |
| &nbsp;&nbsp;`.approve` | `(self, decision_id: str, user: str) -> quflow_claims.governance.Decision` |  |
| &nbsp;&nbsp;`.execute` | `(self, decision_id: str, system: str = 'claims-core') -> quflow_claims.governance.Decision` |  |
| &nbsp;&nbsp;`.override` | `(self, decision_id: str, user: str, final: Dict[str, Any], reason: str) -> quflow_claims.governan...` |  |
| &nbsp;&nbsp;`.override_rate` | `(self) -> float` |  |
| &nbsp;&nbsp;`.suggest` | `(self, decision_id: str, kind: str, recommendation: Dict[str, Any], config: Dict[str, Any], expla...` |  |

### `quflow_claims.analytics`

Claims operations KPIs with explicit metric definitions (actual ≠ expected ≠ SLA ≠ statutory).

| Object | Signature | Summary |
|---|---|---|
| def `disparity_ratio` | `(metric_by_group: Dict[str, float]) -> float` | max/min across groups — a fairness monitor for service outcomes (e.g. time to settlement). |
| def `kpis` | `(reported: Sequence[float], assigned: Sequence[float], closed: Sequence[float], due: Sequence[float], reope...` |  |
| def `segment_kpi` | `(values: Sequence[float], segments: Sequence[str]) -> Dict[str, Dict[str, float]]` |  |

### `quflow_fraud.signals`

Anomaly signals: robust z-scores, peer-group outliers, Benford first-digit test, velocity rules,
and a NumPy isolation forest. Each signal carries a human-readable reason.

| Object | Signature | Summary |
|---|---|---|
| class `IsolationForest` | `(n_trees: int = 100, sample_size: int = 256, seed: int = 0)` | Liu, Ting & Zhou (2008). score s(x) = 2^{−E[h(x)]/c(ψ)} ∈ (0,1]; ≈1 anomalous, <0.5 normal. |
| &nbsp;&nbsp;`.fit` | `(self, X) -> 'IsolationForest'` |  |
| &nbsp;&nbsp;`.score` | `(self, X) -> numpy.ndarray` |  |
| class `Referral` | `(claim_id: str, label: str, score: float, reasons: List[str] = <factory>, note: str = 'Signal for human rev...` | Referral(claim_id: str, label: str, score: float, reasons: List[str] = <factory>, note: str = 'Signal for human review only — not a finding of fraud and not a claim decision.') |
| def `benford_test` | `(amounts: Sequence[float]) -> Dict[str, object]` | Chi-square test of first digits against Benford's law (8 d.f.). Deviation ≠ fraud: it is a data-pattern signal that may reflect thresholds, pricing grids or data entry practices. |
| def `combine_signals` | `(claim_ids: Sequence[str], signal_scores: Dict[str, Sequence[float]], weights: Dict[str, float], threshold:...` | Weighted combination of normalised signals with per-signal reasons. |
| def `peer_group_outliers` | `(values: Sequence[float], groups: Sequence[str], threshold: float = 3.5) -> List[int]` |  |
| def `robust_z` | `(x: Sequence[float]) -> numpy.ndarray` | z = 0.6745 (x − median)/MAD (Iglewicz–Hoaglin); ¦z¦ > 3.5 is a common review threshold. |
| def `velocity_flags` | `(timestamps_by_entity: Dict[str, Sequence[float]], window: float, max_events: int) -> Dict[str, int]` | Entities with more than ``max_events`` claims inside any sliding window. |

### `quflow_fraud.network`

Suspicious-claim networks: shared-attribute graphs, connected components, ring metrics,
and entity resolution (Jaro–Winkler with blocking).

| Object | Signature | Summary |
|---|---|---|
| class `UnionFind` | `()` |  |
| &nbsp;&nbsp;`.find` | `(self, x: str) -> str` |  |
| &nbsp;&nbsp;`.union` | `(self, a: str, b: str) -> None` |  |
| def `components` | `(nodes: Sequence[str], edges: Sequence[Tuple[str, str, str]]) -> List[Set[str]]` |  |
| def `jaro_winkler` | `(s1: str, s2: str, p: float = 0.1) -> float` |  |
| def `resolve_entities` | `(names: Dict[str, str], block_key=<function <lambda> at 0x1060fc310>, threshold: float = 0.92) -> List[Set[...` | Cluster person/organisation records whose names match above ``threshold`` within blocks. Matches are candidates for review — entity resolution errors must be correctable by humans. |
| def `ring_metrics` | `(component: Set[str], edges: Sequence[Tuple[str, str, str]]) -> Dict[str, float]` |  |
| def `shared_attribute_edges` | `(records: Sequence[Dict[str, str]], keys: Sequence[str], id_key: str = 'claim_id', max_group: int = 50) -> ...` | Edges between claims sharing a phone, bank account, address, repairer, etc. Very common values (e.g. a large garage) are skipped above ``max_group`` to avoid false hubs. |

### `quflow_fraud.evaluation`

Alert evaluation at investigator capacity, fairness monitoring and referral selection.

Metrics are computed on *historically confirmed investigation outcomes* (labels with their own
bias: only investigated claims have outcomes). Report that limitation alongside every metric.

| Object | Signature | Summary |
|---|---|---|
| def `average_precision` | `(scores: Sequence[float], labels: Sequence[int]) -> float` |  |
| def `precision_recall_at_k` | `(scores: Sequence[float], labels: Sequence[int], k: int) -> Dict[str, float]` |  |
| def `referral_rate_disparity` | `(referred: Sequence[bool], group: Sequence[str]) -> Dict[str, object]` | Referral rate by group and the max/min ratio — monitor for disparate operational burden. |
| def `roc_auc` | `(scores: Sequence[float], labels: Sequence[int]) -> float` | Mann–Whitney U formulation with average ranks for ties. |
| def `select_referrals` | `(expected_value: Sequence[float], hours: Sequence[int], capacity_hours: int) -> Dict[str, object]` | 0/1 knapsack (exact DP over integer hours): choose referrals maximising expected investigative value within investigator capacity. Output feeds K.3 assignment. |


---

*End of ZQL-38 master course. Continue with the 1,000-lab workbook: [`Docs/labs/ZQL-38.md`](../labs/ZQL-38.md).*
