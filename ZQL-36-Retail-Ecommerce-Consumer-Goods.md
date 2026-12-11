# ZQL-36 — Retail, E-commerce & Consumer Goods: Decision Intelligence, Optimisation and Retail ML
## Master Course and Product–Technical Blueprint for the QUFlow Category J Portfolio (J.1–J.5)

> **Module:** ZQL-36 | **Level:** Advanced (after ZQL-27 Industrial Optimization and ZQL-29 Financial Optimization)
> **Products:** J.1 Retail Optimization SDK · J.2 Inventory and Assortment SDK · J.3 Retail Demand and ML SDK · J.4 Omnichannel Fulfillment SDK · J.5 Pricing and Promotion Optimization SDK
> **Code:** `quflow-optimization-core` (`quflow_optcore`), `quflow-retail` (`quflow_retail`). Pure Python + numpy
> **Built:** 2026-11-19 | **Executed examples in this document:** 62 (every `python` block was run at build time, and its real output is shown below it)
> **Companion workbook:** [`Docs/labs/ZQL-36-Retail-Ecommerce-Consumer-Goods.md`](../labs/ZQL-36-Retail-Ecommerce-Consumer-Goods.md): 1,000 executed labs (20 use cases × 5 templates × 10 data variants)

---

## How to read this course

**Part A** is the product and technical blueprint of the five Category J products: positioning, boundaries,
ontology, architecture, APIs, Studio, governance, build versus integrate, MVP, roadmap, acceptance criteria and risks.
**Part B** has one chapter per retail use case. Each derives the mathematics from first principles, runs worked
examples on the real SDK, interprets the numbers, and states data requirements, limitations and guardrails. Chapter *n*
corresponds to labs (n−1)·50+1 … n·50.

The three distinctions that run through every chapter:

1. **Prediction ≠ decision ≠ execution.** A forecast (J.3) is an input. An optimised plan (J.1/J.2/J.4/J.5) is
   OPTIMIZED until approved. Execution is a separate, evidenced event.
2. **Observed ≠ true.** Sales are censored demand when stock runs out. Co-purchase is association, not causation. A
   price coefficient from history is not a causal elasticity without an identification strategy.
3. **Classical first.** Every quantum or QUBO formulation is benchmarked against an exact classical method on
   identical instances, and no advantage is claimed from small instances.

| Symbol | Meaning |
|---|---|
| $D,S,H$ | annual demand, ordering cost, holding cost per unit-year |
| $\mu_d,\sigma_d,\mu_L,\sigma_L$ | demand and lead-time mean and standard deviation |
| $z,\ \Phi,\ \phi,\ G(z)$ | normal quantile, CDF, PDF, standard loss function |
| $v_i=e^{u_i}$ | MNL attraction of product $i$; $v_0$ the no-purchase option |
| $\varepsilon$ | price elasticity of demand |
| $x_{il},y_l$ | units of line $i$ from location $l$; location used |
| **Labels** | MEASURED, OBSERVED, DECLARED, VERIFIED, CALCULATED, ESTIMATED, FORECAST, PREDICTED, SIMULATED, OPTIMIZED, APPROVED, EXECUTED, SYNTHETIC |

All prices, costs, elasticities and demand series shipped with the SDK are **synthetic or illustrative**.

### Learning outcomes
1. Size inventory with EOQ, reorder points, safety stock (cycle service versus fill rate) and the newsvendor, and
   compare policies by simulation on common random numbers.
2. Optimise assortments under MNL choice (revenue-ordered sets, constrained enumeration, shelf-space MILP) and
   quantify substitution and walk-away demand.
3. Forecast retail demand honestly: baselines, rolling-origin backtests, intermittent methods, probabilistic
   forecasts with calibration, hierarchical reconciliation and censored sales.
4. Segment customers, model churn and CLV, build and evaluate recommenders, and mine baskets without confusing
   association with causation.
5. Formulate retail network problems: warehouse allocation, min-cost flow, p-median, maximal coverage, Huff
   cannibalisation and delivery routing.
6. Price and promote with evidence: elasticity estimation and confounding, guardrailed optimisation, markdown DP,
   promotion portfolios, A/B tests and difference-in-differences.
7. Orchestrate omnichannel fulfilment: explainable routing, idempotent reservations, evidence-gated lifecycles and
   sagas.
8. Schedule retail labour and energy within legal and comfort or food-safety constraints.

### Contents
Part A (A1–A14). Part B: 1 Inventory optimization · 2 Product assortment planning · 3 Warehouse allocation ·
4 Dynamic pricing research · 5 Demand forecasting · 6 Customer segmentation · 7 Recommendation-system research ·
8 Delivery optimization · 9 Store-location planning · 10 Distribution-network optimization · 11 Promotion planning ·
12 Supply-demand balancing · 13 Basket analysis · 14 Customer churn research · 15 Reverse logistics · 16 Workforce
scheduling · 17 Retail energy optimization · 18 Omnichannel fulfillment · 19 Product portfolio optimization ·
20 Consumer behaviour modelling · Closing.

---

# PART A: PRODUCT AND TECHNICAL BLUEPRINT

## A1. Executive product definition

Category J is a **developer-first retail decision infrastructure**: an embeddable optimisation, decision-science
and predictive layer that retailers, e-commerce platforms, marketplaces and consumer-goods businesses plug into the
systems they already run (ERP, POS, WMS, OMS, commerce platforms). It is not an ERP, POS, storefront or generic
dashboard.

| Product | Owns | Module | Consumes | Must not duplicate |
|---|---|---|---|---|
| **J.1 Retail Optimization** | shared retail optimisation primitives: supply–demand balancing, network flows, warehouse allocation, location models, workforce, energy, portfolio rationalisation | `optimization` (+ `quflow_optcore`) | forecasts, costs, capacities | the solver core (it *is* the shared layer) |
| **J.2 Inventory and Assortment** | inventory science (EOQ, safety stock, policies, newsvendor, pooling, multi-echelon) and choice-aware assortment (MNL, substitution, shelf space, allocation) | `inventory` | demand distributions, choice parameters | forecasting research (J.3) |
| **J.3 Retail Demand and ML** | forecasting (incl. intermittent, probabilistic, hierarchical), censoring, segmentation, CLV, churn, recommendations, basket analysis, behaviour models | `demand_ml` | transactions, events, catalogues | optimisation engines (J.1) |
| **J.4 Omnichannel Fulfillment** | order routing, reservations/ATP, lifecycle, sagas, delivery promises, returns orchestration | `fulfillment` | stock availability (J.2/WMS), optimisation (J.1) | WMS/TMS execution, inventory science |
| **J.5 Pricing and Promotion** | elasticity estimation, guardrailed price optimisation, promotion portfolios, markdowns, causal measurement, decision gating | `pricing` | price-response predictions (J.3), stock (J.2) | forecasting (J.3), solver core (J.1) |

The operating cycle is shared: *data → formulation → constraints and objectives → optimisation → scenario evaluation
→ recommendation → approval → execution integration → measurement*.

## A2. Market problems and customer segments

| Segment | Pain | First capabilities | Commercial model to validate |
|---|---|---|---|
| Supermarkets and grocery chains | high SKU counts, perishables, promotions | forecasting, replenishment, perishable inventory, promotion evaluation | per-store or per-SKU-volume subscription |
| Fashion and apparel | short lifecycles, size curves, markdowns | assortment, allocation, markdown DP | per-season licence |
| Electronics | high value, obsolescence, intermittent demand | intermittent forecasting, newsvendor, returns disposition | business tier |
| Pharmacies | expiry, critical availability, regulated substitution | safety stock, FEFO, allocation with floors | business tier |
| E-commerce and marketplaces | multi-node fulfilment, recommendations, churn | routing, reservations, recommender evaluation, CLV | API usage + platform fee |
| FMCG / CPG and distributors | trade promotions, supply–demand balancing | promotion portfolios, balancing, network flows | enterprise licence |
| Small and medium retailers (Kenya and East Africa) | spreadsheet data, limited IT, cost sensitivity | CSV onboarding, EOQ/ROP, basic forecasting, pricing guardrails | low-cost tier, partner-delivered |
| Developers, consultants, researchers | build retail decision apps without rebuilding maths | SDK, REST API, CLI, reproducible examples | developer tier |

## A3. Competitive landscape (categories)

| Category | Examples (public positioning; verify before external use) | Typical strength | QUFlow's angle |
|---|---|---|---|
| Enterprise retail planning | RELEX, Blue Yonder, Oracle Retail, SAP, o9, Kinaxis, ToolsGroup, Slimstock | end-to-end planning suites | embeddable, solver-independent, explainable primitives; affordable entry |
| Assortment and merchandising | Nextail, Centric, Aptos, Toolio, Impact Analytics | merchandising workflows | choice-model-aware assortment with substitution and exact benchmarks |
| Pricing and promotion | Revionics, PROS, Pricefx, Competera, NIQ, ClearDemand, Peak, Solvoyo | price science at scale | causal discipline (ACT/WAIT/EXPERIMENT), guardrails, transparent incrementality |
| Order management and orchestration | Manhattan, Salesforce OM, Fluent Commerce, IBM Sterling, Blue Yonder | enterprise OMS | developer-first orchestration: explainable routing, idempotent reservations, sagas |
| Recommendation infrastructure | Google Retail recommendations, Amazon Personalize, Algolia, Recombee | hosted recommenders | evaluation-first research tooling, exposure monitoring |
| Optimisation and ML infrastructure | OR-Tools, HiGHS, Gurobi, Pyomo, StatsForecast, MLflow, Feast | engines and tooling | **integrated** through adapters, not rebuilt |

Defensible advantages to build: retail-specific formulations with explanations (binding constraints, duals, IIS);
evidence labels across prediction, optimisation and execution; causal discipline in pricing and promotions;
developer experience; low-data onboarding for emerging markets; and one shared core for five products.

## A4. Boundaries and integration contracts

```text
 POS / e-commerce / ERP ──► J.3 Demand & ML ── forecasts (FORECAST, with quantiles & model version) ──┐
                                   │ price-response & uplift estimates (PREDICTED)                      ▼
                                   └──────────────────────────────────► J.5 Pricing & Promotion   J.2 Inventory & Assortment
                                                                             │ approved prices          │ stock targets, ATP
                                         J.1 Retail Optimization (shared formulation/solver/scenarios) ◄┘
                                                                             ▼
                                                     J.4 Omnichannel Fulfillment ──► WMS / TMS / carriers
```

Rules: forecasts keep their model version and uncertainty. Optimised outputs are OPTIMIZED until approved.
Fulfilment never treats a recommendation as stock. Only J.1/core implement solvers.

## A5. Retail ontology

| Group | Entities | Key rules |
|---|---|---|
| Organisation | Tenant, Workspace, User, Role | tenant isolation, RBAC |
| Product | Product, SKU, Variant, Category, Brand, PackagingRule | identifiers validated, units explicit, pack sizes per SKU |
| Location | Store, StoreCluster, DC, FulfilmentNode, Region | capacities and calendars versioned |
| Inventory | InventoryPosition (on hand, reserved, inbound, quarantined), Movement, Reservation | ATP = on hand − reservations − safety; observation time recorded |
| Demand | SalesTransaction, StockoutFlag, Forecast (point and quantiles), DemandScenario | censored sales marked; forecasts labelled |
| Customer | CustomerRef (pseudonymous), Event, Segment, ChurnLabel, CLV | data minimisation; no sensitive inference |
| Commercial | Price, PricePolicy, Promotion, Markdown, Elasticity (with design) | effective dates, approvals, causal design recorded |
| Fulfilment | Order, Line, FulfilmentPlan, Shipment, Return, Exception | state machines, evidence-gated transitions |
| Decision | Model, Run, Result, Recommendation, Approval, AuditEvent | fingerprint, status, explanations, hash chain |

## A6. Architecture

```text
 Experience     Retail Studio · Python SDK · REST API · CLI · webhooks
 Application    workspaces · approvals · reports · scenario management
 Domain         product & location · inventory · demand · customers · pricing · orders & returns
 Decision       quflow_optcore Model · LP/MILP · duals & IIS · ε-constraint · scenarios · QUBO research
 Predictive     forecasting · probabilistic & hierarchical · segmentation · churn/CLV · recommenders · baskets
 Execution      job queue · workers · solver adapters (HiGHS, CBC, OR-Tools, commercial) · ML runtimes
 Governance     identity · tenancy · labels · provenance · audit · usage metering
```

Control plane (users, workspaces, approvals, audit) is separated from the compute plane (optimisation, training,
inference). Long jobs are asynchronous, and results carry fingerprints for reproduction. Start as a modular monolith
and extract services only when scaling or ownership justifies it.

```python
import sys
sys.path[:0] = ["quflow-optimization-core", "quflow-agrifood", "quflow-retail"]
import numpy as np
from quflow_optcore import Model, explain
m = Model("allocation", "max")
for s, mg in {"A": 5, "B": 4, "C": 3}.items():
    m.add_var(f"a[{s}]", 0, {"A": 60, "B": 50, "C": 40}[s])
m.add_constraint({"a[A]": 1, "a[B]": 1, "a[C]": 1}, "<=", 100, "available", "stock to allocate")
m.set_objective({"a[A]": 5, "a[B]": 4, "a[C]": 3})
r = m.solve()
print(m.to_text()); print(r.summary()); print(explain(m, r)["binding_constraints"])
```

*Verified output (executed at build, 1.24s):*

```text
max +5·a[A] +4·a[B] +3·a[C]
subject to:
  [available] +1·a[A] +1·a[B] +1·a[C] <= 100
bounds: 3 variables, 0 integer
status=OPTIMAL objective=460 nodes=0 binding=['available']
[{'name': 'available', 'shadow_price': 4.0, 'description': 'stock to allocate'}]
```

## A7. SDK, REST API and CLI

```python
from quflow_optcore import Model, explain, diagnose_infeasibility, QUBO, AuditLog, Recommendation
from quflow_retail import optimization, inventory, demand_ml, fulfillment, pricing, quantum
```

| REST resource (`/api/v1`) | Methods | Notes |
|---|---|---|
| `/products`, `/locations`, `/inventory` | CRUD, import | units, pack sizes, observation timestamps |
| `/forecasts`, `/forecast-runs` | POST (async), GET | model, version, horizon, quantiles, backtest metrics |
| `/optimizations`, `/runs/{id}/result` | POST, GET | formulation text, status, binding constraints, duals, IIS |
| `/assortments`, `/allocations`, `/replenishment-plans` | CRUD, optimise | OPTIMIZED until approved |
| `/prices/scenarios`, `/promotions`, `/markdowns` | CRUD, optimise | guardrails, decision gate, approvals |
| `/experiments` | CRUD, analyse | design, randomisation unit, pre-registered metric |
| `/orders`, `/reservations`, `/fulfilment-plans`, `/returns` | CRUD, transitions | idempotency keys, evidence-gated transitions, sagas |
| `/recommendations/{id}/transitions`, `/audit` | POST, GET | actor, reason, hash-chain verification |

CLI (implemented subset): `python -m quflow_retail.cli eoq | rop | newsvendor | backtest`.

```python
import io, contextlib, json
from quflow_retail import cli
for args in (["eoq", "--demand", "12000", "--order-cost", "500", "--holding", "20"],
             ["rop", "--mean", "40", "--sd", "12", "--lead", "5", "--csl", "0.95"]):
    buf = io.StringIO()
    with contextlib.redirect_stdout(buf):
        cli.main(args)
    print(args[0], {k: round(v, 3) for k, v in json.loads(buf.getvalue()).items()})
```

*Verified output (executed at build, 0.17s):*

```text
eoq {'Q': 774.597, 'orders_per_year': 15.492, 'cycle_days': 23.561, 'annual_cost': 15491.933}
rop {'z': 1.645, 'safety_stock': 44.136, 'lead_time_demand': 200.0, 'ROP': 244.136}
```

## A8. Retail Studio (information architecture)
Overview · Data sources & quality · Catalogue · Locations · Inventory (policies, safety stock, replenishment,
multi-echelon, perishables) · Assortment (builder, substitution, shelf space) · Forecasting (projects, backtests,
hierarchies, probabilistic) · Customers (segments, churn, CLV) · Recommendations (experiments, exposure) · Baskets ·
Pricing (scenarios, guardrails, elasticities, markdowns) · Promotions (calendar, incrementality, experiments) ·
Fulfilment (routing studio, orders, reservations, exceptions, returns) · Network & locations · Workforce · Energy ·
Scenario studio · Optimisation runs · Approvals · Integrations · Developer console · Audit · Billing.
Each decision screen shows inputs (with labels and freshness), formulation, status, binding constraints, trade-offs,
alternatives and approval state. No fabricated metrics and no fake real-time data.

## A9. Security, privacy and responsible decisions
Tenant isolation, RBAC, encryption, secrets management, signed webhooks, rate limits, idempotency and hash-chained
audit. Customer data is pseudonymised and minimised, with no inference of sensitive characteristics from shopping
behaviour. Personalised pricing needs explicit legal and policy review. Kenya's Data Protection Act (2019) and other
jurisdictions' rules are assessed per deployment, and no compliance is claimed without that assessment.
Recommendations never publish prices, orders or rosters automatically.

## A10. Build versus integrate

| Capability | Decision |
|---|---|
| Retail ontology, formulations, explanations, scenarios, decision gates, labels, audit | **Build** |
| LP/MILP at scale | **Integrate** (HiGHS, CBC, OR-Tools; Gurobi/CPLEX by licence); the bundled engine stays the reference oracle |
| Forecasting libraries (StatsForecast, LightGBM, NeuralForecast), MLOps (MLflow, Feast) | **Integrate/extend** |
| Commerce, ERP, POS, WMS, carriers, payment | **Integrate** through adapters (no rebuild) |
| Quantum SDKs and hardware | **Integrate**, optional, benchmarked |

## A11. African and Kenyan retail design
Progressive data maturity: start from CSV or spreadsheet sales, then POS integration, then events, then real-time
omnichannel. Multiple currencies (KSh as a configuration, never hard-coded), local pack units declared per SKU, cash
and mobile-money payment *references* (no unlicensed payment handling), intermittent connectivity (asynchronous
sync), sparse histories (hierarchical and intermittent methods, decision gates that say WAIT when evidence is thin),
and informal or semi-formal retail and distributor networks.

## A12. MVP and roadmap
**MVP (J.1/J.2 foundation):** tenant/workspace, product and location models, CSV/JSON ingestion and validation, the
optimisation representation and solver abstraction, inventory optimisation, basic replenishment, constrained
assortment, multi-location allocation and basic supply–demand balancing. Also scenarios, audit, Python SDK, REST API,
CLI and three reference demonstrations (multi-store inventory, constrained assortment, regional allocation).

| Phase | Deliverables | Gate |
|---|---|---|
| 0 Discovery | interviews, data audits, competitor matrix | prioritised use cases with data |
| 1 Foundation | ontology, ingestion, validation, Model/solver, jobs | dual and enumeration tests pass |
| 2 Inventory & assortment | EOQ/ROP/SS, policies, MNL assortment, allocation | simulation-verified service levels |
| 3 Demand & ML | baselines, backtests, intermittent, probabilistic, hierarchy | backtest reports with calibration |
| 4 Fulfilment | routing, reservations, lifecycle, sagas | failure-injection tests pass |
| 5 Pricing & promotion | elasticity with design, guardrails, portfolios, markdowns, experiments | decision gate enforced |
| 6 Studio & enterprise | workflows, approvals, integrations, private deployment | security review |
| 7 Quantum research | QUBO benchmarks | decoded feasibility and classical baselines reported |

## A13. Acceptance criteria (selection)

| Criterion | Test | Pass condition |
|---|---|---|
| Optimisation results explainable | `explain()` on every run | binding constraints and duals match finite differences |
| Infeasibility diagnosed | conflicting contracts or floors | IIS returned; nothing relaxed |
| Service levels honest | simulation versus formula | simulated CSL within tolerance of target |
| Forecast evaluation honest | rolling-origin backtest | baselines included; MAPE refused on zeros |
| Censoring handled | stockout flags | unconstrained demand ≥ observed sales |
| Causal discipline | confounded synthetic data | naive versus controlled estimates reported; decision gate |
| Reservations idempotent | retry the same key | single reservation |
| Lifecycle evidence | DELIVERED without POD | refused |
| Returns safety | restock without inspection | refused |
| Quantum honesty | QUBO versus exact | decoded feasibility and exact baseline in every report |
| Works without quantum hardware | full test suite with numpy | pass |

## A14. Risk register (summary)

| Risk | L | I | Mitigation | Residual |
|---|---|---|---|---|
| Treating forecasts or sales as demand | H | H | labels, censoring handling, probabilistic forecasts | M |
| Confounded price/promo effects | H | H | decision gate, experiments, DiD with pre-trend checks | M |
| Infeasible or fragile plans | M | M | IIS, scenarios, sensitivity | L |
| Data quality in SME retail | H | M | validation reports, progressive onboarding | M |
| Integration failures | H | H | idempotency, sagas, reconciliation | M |
| Recommendation bias / feedback loops | M | M | exposure monitoring, diversity re-ranking | M |
| Privacy breaches | M | H | pseudonymisation, tenancy, audit | L |
| Quantum overclaiming | M | H | benchmark policy | L |
| Solver licence cost | M | M | solver-independent models | L |
| Product overlap within Category J | M | M | boundaries in A4, architecture review | L |

---

# PART B: THE 20 USE CASES

## A15. Methods primer: the mathematics used throughout Part B

This primer derives, once and carefully, the results the use-case chapters rely on. Each derivation ends with an
executed numerical check, so you can see the theory and the code agree.

### A15.1 Linear programming, duality and sensitivity
**Primal** $\max\{c^\top x: Ax\le b,\ x\ge0\}$ and **dual** $\min\{b^\top y: A^\top y\ge c,\ y\ge0\}$.

*Weak duality.* For feasible $x,y$: $c^\top x\le(A^\top y)^\top x=y^\top Ax\le y^\top b$. So any dual-feasible $y$ bounds
the primal objective.

*Strong duality.* At optimality $c^\top x^*=b^\top y^*$, which the simplex method certifies: its final basis $B$ gives
$y^{*\top}=c_B^\top B^{-1}$, and optimality (all reduced costs $c_j-y^{*\top}A_j\le0$) is exactly dual feasibility.

*Complementary slackness.* $y_i^*(b_i-a_i^\top x^*)=0$: a resource with slack has zero value.

*Sensitivity.* For a small change $\Delta b_i$ that keeps the basis optimal, $\Delta z^*=y_i^*\Delta b_i$. That is the
shadow price. Outside the range, the basis changes, and so does the price (the value function is piecewise-linear and
concave in $b$ for a max problem).

```python
from quflow_optcore import Model
m = Model("primer-lp", "max")
for v in ("x1", "x2", "x3"):
    m.add_var(v)
m.add_constraint({"x1": 1, "x2": 2, "x3": 1}, "<=", 40, "labour")
m.add_constraint({"x1": 3, "x2": 1, "x3": 2}, "<=", 60, "material")
m.add_constraint({"x1": 1, "x2": 1, "x3": 3}, "<=", 45, "machine")
m.set_objective({"x1": 5, "x2": 4, "x3": 3})
r = m.solve()
print(r.summary(), {k: round(v, 4) for k, v in r.values.items()})
y = r.duals
print("duals:", {k: round(v, 4) for k, v in y.items()})
print("strong duality: primal", round(r.objective, 6), "= dual", round(40 * y["labour"] + 60 * y["material"] + 45 * y["machine"], 6))
red = {v: c - (y["labour"] * a1 + y["material"] * a2 + y["machine"] * a3)
       for v, c, a1, a2, a3 in (("x1", 5, 1, 3, 1), ("x2", 4, 2, 1, 1), ("x3", 3, 1, 2, 3))}
print("reduced costs (≤ 0 at optimum):", {k: round(v, 6) for k, v in red.items()})
for d in (1, 5, 20):
    m2 = m.copy(); next(c for c in m2.constraints if c.name == "labour").rhs += d
    print(f"labour +{d}: Δz = {m2.solve().objective - r.objective:.4f}  vs  dual×Δ = {y['labour'] * d:.4f}")
```

*Verified output (executed at build, 0.01s):*

```text
status=OPTIMAL objective=128 nodes=0 binding=['labour', 'material'] {'x1': 16.0, 'x2': 12.0, 'x3': 0.0}
duals: {'labour': 1.4, 'material': 1.2, 'machine': 0.0}
strong duality: primal 128.0 = dual 128.0
reduced costs (≤ 0 at optimum): {'x1': 0.0, 'x2': 0.0, 'x3': -0.8}
labour +1: Δz = 1.4000  vs  dual×Δ = 1.4000
labour +5: Δz = 7.0000  vs  dual×Δ = 7.0000
labour +20: Δz = 28.0000  vs  dual×Δ = 28.0000
```

The machine constraint has slack, so its dual is 0 (complementary slackness), and x3 has a negative reduced cost: it is
not worth producing at these prices. For small changes, Δz matches dual × Δ. For a large change the basis switches and the linear prediction stops
holding. That is why the courses always say "duals are local".

### A15.2 Integer programming and branch-and-bound
For $x\in\mathbb Z$, solve the LP relaxation. If a variable is fractional ($x_j=2.4$), branch into $x_j\le2$ and $x_j\ge3$.
Any node whose LP bound is no better than the best integer solution found (the **incumbent**) is pruned. The search is
complete when no open node can beat the incumbent. Only then is the status `OPTIMAL`. If a node limit stops the
search, the status is `FEASIBLE` and the gap
$\frac{|\text{incumbent}-\text{best open bound}|}{|\text{incumbent}|}$ is reported. The SDK searches depth-first until the
first incumbent (quick feasible solutions) and best-bound afterwards (fast gap closure).

```python
import itertools
rng = np.random.default_rng(5)
w, v = rng.integers(3, 15, 12), rng.integers(5, 40, 12)
mk = Model("knapsack", "max")
for i in range(12):
    mk.add_binary(f"x{i}")
mk.add_constraint({f"x{i}": float(w[i]) for i in range(12)}, "<=", 40, "cap")
mk.set_objective({f"x{i}": float(v[i]) for i in range(12)})
rk = mk.solve()
best = max(sum(v[i] for i in S) for r_ in range(13) for S in itertools.combinations(range(12), r_) if sum(w[i] for i in S) <= 40)
print(rk.summary(), "| enumeration optimum:", best)
lim = mk.solve(max_nodes=8)
print("with an 8-node limit:", lim.status, "objective", lim.objective, "gap", None if lim.gap is None else round(lim.gap, 4))
```

*Verified output (executed at build, 0.57s):*

```text
status=OPTIMAL objective=143 nodes=21 gap=0.0000 binding=[] | enumeration optimum: 143
with an 8-node limit: FEASIBLE objective 143.0 gap 0.028
```

### A15.3 The normal loss function (inventory service)
For $X\sim N(\mu,\sigma^2)$ and stock level $\mu+k\sigma$, expected shortage
$E[(X-\mu-k\sigma)^+]=\sigma\int_k^\infty(z-k)\phi(z)dz=\sigma\big(\phi(k)-k(1-\Phi(k))\big)=\sigma G(k)$, using
$\int_k^\infty z\phi(z)dz=\phi(k)$. This is the quantity behind fill rates and the newsvendor's expected shortage.

```python
from quflow_retail.inventory import loss_function
rng = np.random.default_rng(1)
Z = rng.normal(0, 1, 2_000_000)
for k in (-0.5, 0.0, 1.0, 2.0):
    print(f"k={k:+.1f}: G(k) = {loss_function(k):.5f} | Monte Carlo E[(Z-k)+] = {np.maximum(Z - k, 0).mean():.5f}")
```

*Verified output (executed at build, 0.74s):*

```text
k=-0.5: G(k) = 0.69780 | Monte Carlo E[(Z-k)+] = 0.69795
k=+0.0: G(k) = 0.39894 | Monte Carlo E[(Z-k)+] = 0.39875
k=+1.0: G(k) = 0.08332 | Monte Carlo E[(Z-k)+] = 0.08319
k=+2.0: G(k) = 0.00849 | Monte Carlo E[(Z-k)+] = 0.00850
```

### A15.4 Multinomial logit from random utility
If utilities are $U_j=u_j+\varepsilon_j$ with i.i.d. Gumbel errors, then
$P(\text{choose }j)=P(U_j>U_k\ \forall k\ne j)=\frac{e^{u_j}}{\sum_ke^{u_k}}$ (McFadden). The Gumbel assumption is what
yields both the closed form and the IIA property. Adding a constant to all $u$ changes nothing, so a reference
(no-purchase, $u_0=0$) is needed.

```python
u = np.array([0.0, 0.8, 0.3, -0.4])
sim = (u + rng.gumbel(size=(400_000, 4))).argmax(1)
print("simulated choice shares:", np.bincount(sim, minlength=4) / len(sim))
print("MNL closed form:        ", np.exp(u) / np.exp(u).sum())
```

*Verified output (executed at build, 0.82s):*

```text
simulated choice shares: [0.1913075 0.424485  0.25683   0.1273775]
MNL closed form:         [0.19063161 0.42425845 0.25732576 0.12778419]
```

### A15.5 Forecast error: bias, variance and why baselines matter
Mean squared error decomposes as $E[(y-\hat y)^2]=(E[\hat y]-E[y])^2+\text{Var}(\hat y-y)$: bias² plus error variance.
Scale-free metrics (MASE, RMSSE) divide by a naive method's in-sample error, so they are comparable across SKUs.
Any model that does not beat seasonal naive (MASE < 1 out of sample) is not adding value for that series.

```python
from quflow_retail.demand_ml import mase, rmsse, wape
y_ = 100 + 10 * np.sin(np.arange(56) * 2 * np.pi / 7) + rng.normal(0, 4, 56)
tr_, te_ = y_[:49], y_[49:]
biased = te_ + 6
noisy = te_ + rng.normal(0, 6, 7)
for name, f in (("biased", biased), ("noisy", noisy)):
    e = te_ - f
    print(f"{name:7s} MSE={np.mean(e ** 2):6.2f} = bias²({np.mean(e) ** 2:6.2f}) + var({np.var(e):6.2f}) | MASE={mase(te_, f, tr_, 7):.3f} WAPE={wape(te_, f):.3f}")
```

*Verified output (executed at build, 0.00s):*

```text
biased  MSE= 36.00 = bias²( 36.00) + var(  0.00) | MASE=1.493 WAPE=0.059
noisy   MSE= 23.43 = bias²(  0.15) + var( 23.28) | MASE=0.965 WAPE=0.038
```

### A15.6 Potential outcomes and identification
For unit $i$, outcomes $Y_i(1)$ (treated) and $Y_i(0)$ (control). Only one is observed. The average treatment effect is
$E[Y(1)-Y(0)]$. Randomisation makes treatment independent of potential outcomes, so the difference in means is unbiased.
Without randomisation, the naive difference equals ATE plus **selection bias**
$E[Y(0)\mid T=1]-E[Y(0)\mid T=0]$. Retail examples are discounting weak-demand weeks and promoting already-growing
stores. Difference-in-differences removes time-invariant selection under parallel trends.

```python
n = 20000
weak = rng.random(n) < 0.5                                # latent weak-demand weeks
y0 = 100 - 20 * weak + rng.normal(0, 5, n)                # sales without promotion
y1 = y0 + 8                                               # true promotion effect = +8
t_rand = rng.random(n) < 0.5
t_self = rng.random(n) < np.where(weak, 0.8, 0.2)         # promote mostly in weak weeks
for name, t in (("randomised", t_rand), ("self-selected", t_self)):
    obs = np.where(t, y1, y0)
    print(f"{name:13s} naive difference = {obs[t].mean() - obs[~t].mean():+.2f} (true +8.00)")
```

*Verified output (executed at build, 0.01s):*

```text
randomised    naive difference = +8.03 (true +8.00)
self-selected naive difference = -3.90 (true +8.00)
```

### A15.7 QUBO penalties: how large is large enough?
For $\min f(x)$ subject to $g(x)=0$, write $\min f(x)+P\,g(x)^2$. If $P>\max f-\min f$ over the relevant region, any
violating $x$ (with $g(x)^2\ge1$ for integer $g$) costs more than the best feasible $x$. So minimisers are feasible.
Too small a P returns infeasible "optima". Too large a P flattens the landscape and makes heuristic samplers struggle.
This is why the SDK reports decoded feasibility for every sample.

```python
from quflow_optcore import QUBO, brute_force
value = np.array([5., 4, 4, 3])
for P in (0.5, 2.0, 20.0):
    q = QUBO([f"x{i}" for i in range(4)])
    for i in range(4):
        q.add_linear(f"x{i}", -value[i])
    q.add_squared_penalty({f"x{i}": 1.0 for i in range(4)}, 2, P)          # choose exactly 2
    x, e = brute_force(q)
    print(f"P={P:5.1f}: chosen {x.tolist()} count={int(x.sum())} feasible={int(x.sum()) == 2}")
```

*Verified output (executed at build, 0.04s):*

```text
P=  0.5: chosen [1, 1, 1, 1] count=4 feasible=False
P=  2.0: chosen [1, 1, 1, 0] count=3 feasible=False
P= 20.0: chosen [1, 1, 0, 0] count=2 feasible=True
```

## Chapter 1: Inventory Optimization
*Product J.2 · Module `quflow_retail.inventory` · Labs 1–50*

### 1.1 Decisions
How much to order, when to reorder, how much safety stock to hold, and which replenishment policy to run for each
SKU, given demand and lead-time uncertainty and the costs of ordering, holding and shortage.

### 1.2 Economic order quantity
$TC(Q)=\frac{D}{Q}S+\frac{Q}{2}H$, so $TC'(Q)=0$ gives $Q^*=\sqrt{2DS/H}$ and $TC^*=\sqrt{2DSH}$. Because
$TC(Q)/TC^*=\tfrac12(Q/Q^*+Q^*/Q)$, a 25% error in Q costs about 2.5%: the EOQ is robust, so rounding to case packs is
cheap. The assumptions (constant demand, no shortages, fixed costs) fail for seasonal, promoted and perishable SKUs.

```python
from quflow_retail.inventory import eoq, eoq_cost, eoq_with_packs, reorder_point, safety_stock, ss_for_fill_rate, \
    fill_rate_given_ss, newsvendor, simulate_policy, demand_path, norm_ppf
e = eoq(12000, 500, 20)
print({k: round(v, 2) for k, v in e.items()})
for f in (0.5, 0.75, 1.25, 2.0):
    print(f"Q = {f}·Q*: cost +{100 * (eoq_cost(f * e['Q'], 12000, 500, 20) / e['annual_cost'] - 1):.2f}%")
print("rounded to 24-packs, MOQ 600:", {k: round(v, 3) for k, v in eoq_with_packs(12000, 500, 20, 24, 600).items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'Q': 774.6, 'orders_per_year': 15.49, 'cycle_days': 23.56, 'annual_cost': 15491.93}
Q = 0.5·Q*: cost +25.00%
Q = 0.75·Q*: cost +4.17%
Q = 1.25·Q*: cost +2.50%
Q = 2.0·Q*: cost +25.00%
rounded to 24-packs, MOQ 600: {'Q_continuous': 774.597, 'Q_feasible': 768, 'cost_penalty_pct': 0.004}
```

### 1.3 Safety stock and reorder point
Lead-time demand has mean $\mu_d\mu_L$ and variance $\mu_L\sigma_d^2+\mu_d^2\sigma_L^2$ (independent, stationary). Then
$SS=z\sqrt{\mu_L\sigma_d^2+\mu_d^2\sigma_L^2}$ and $ROP=\mu_d\mu_L+SS$. The cycle-service level $\alpha=\Phi(z)$ is the
probability of no stockout in a cycle.

**Fill rate** (type-2 service) is the fraction of demand served from stock:
$\beta=1-\frac{\sigma_LG(k)}{Q}$, with $G(k)=\phi(k)-k(1-\Phi(k))$. For large $Q$, a 98% fill rate needs far less
safety stock than a 98% cycle-service level.

```python
r = reorder_point(40, 12, 5, 0.95, sd_lt=1)
print({k: round(v, 2) for k, v in r.items()})
sl = (5 * 12 ** 2 + 40 ** 2 * 1) ** 0.5
for Q in (100, 400, 1200):
    print(f"Q={Q}: SS for 98% fill rate = {ss_for_fill_rate(Q, sl, 0.98):7.1f} | SS for 98% CSL = {norm_ppf(0.98) * sl:7.1f}")
```

*Verified output (executed at build, 0.00s):*

```text
{'z': 1.64, 'safety_stock': 79.23, 'lead_time_demand': 200, 'ROP': 279.23}
Q=100: SS for 98% fill rate =    64.7 | SS for 98% CSL =    98.9
Q=400: SS for 98% fill rate =    29.4 | SS for 98% CSL =    98.9
Q=1200: SS for 98% fill rate =    -8.9 | SS for 98% CSL =    98.9
```

A **negative** fill-rate safety stock (as for Q = 1,200 above) is not an error. With such large orders, the target fill
rate is reached even if the reorder point is set *below* mean lead-time demand, because stockouts happen in only a
small fraction of the many units ordered per cycle. In practice the safety stock is floored at 0, and the
cycle-service level is reported alongside so nobody is surprised by frequent (small) stockouts.

### 1.4 Policies and simulation
(s,Q), (s,S), (R,S) and base-stock policies decide on the **inventory position**. Closed forms hold only under their
assumptions, so compare policies by simulation on common random numbers (the same demand path for all).

```python
d = demand_path(250, 25, 7, seed=3)
s = 25 * 4 + 1.65 * 7 * 4 ** 0.5
for pol, p in {"sQ": {"s": s, "Q": 100}, "sS": {"s": s, "S": s + 100}, "RS": {"R": 5, "S": 25 * 9 + 1.65 * 7 * 3},
               "base_stock": {"S": s}}.items():
    res = simulate_policy(d, pol, p, 3, s, holding=0.2, order_cost=60, shortage=8)
    print(f"{pol:10s} cost {res['total_cost']:8.1f} fill {res['fill_rate']:.3f} CSL {res['cycle_service']:.3f} orders {res['orders']}")
```

*Verified output (executed at build, 0.05s):*

```text
sQ         cost   7471.9 fill 1.000 CSL 1.000 orders 63
sS         cost   7422.8 fill 0.997 CSL 0.996 orders 55
RS         cost   8449.5 fill 1.000 CSL 1.000 orders 50
base_stock cost  16617.5 fill 0.992 CSL 0.956 orders 250
```

### 1.5 Single-period and perishable stock
Newsvendor: $C_u=p-c$, $C_o=c-v$, critical ratio $CR=C_u/(C_u+C_o)$, $Q^*=F^{-1}(CR)$. Expected shortage
$\sigma G(z)$. For multi-period perishables, FIFO cohorts expire after the shelf life, so higher service raises waste.

```python
print({k: round(v, 2) for k, v in newsvendor(150, 70, 20, 500, 120).items()})
dp = demand_path(150, 20, 6, seed=4)
for S in (40, 80):
    res = simulate_policy(dp, "base_stock", {"S": S}, 1, S, 0.1, 0, 5, shelf_life=3, unit_cost=70)
    print(f"order-up-to {S}: fill {res['fill_rate']:.3f} waste {res['waste_units']:.0f} units")
```

*Verified output (executed at build, 0.01s):*

```text
{'critical_ratio': 0.62, 'z': 0.29, 'Q': 535.21, 'expected_sales': 467.68, 'expected_leftover': 67.52, 'expected_shortage': 32.32, 'expected_profit': 34038.66, 'fill_rate': 0.94}
order-up-to 40: fill 0.895 waste 0 units
order-up-to 80: fill 1.000 waste 252 units
```

### 1.6 Guardrails
State the policy's assumptions and the service measure. Use inventory **position**, not on-hand stock. Sales under
stockout are censored demand (chapter 5). Recommendations are OPTIMIZED until approved.

## Chapter 2: Product Assortment Planning
*Product J.2 · Labs 51–100*

### 2.1 Choice-based assortment
Under MNL, $P(i\mid S)=v_i/(v_0+\sum_{j\in S}v_j)$ and expected revenue per customer is $R(S)=\sum_{i\in S}p_iP(i\mid S)$.
Products interact: adding one lowers the others' shares. **IIA** means ratios between existing products are
unchanged.

### 2.2 Structural result and its limits
Unconstrained MNL assortment is revenue-ordered (Talluri & van Ryzin 2004): the best of the n "top-k by price" sets is
optimal. With cardinality or space constraints this no longer holds. Use enumeration (small n), mixed-integer or conic
reformulations, and report heuristic gaps.

```python
from quflow_retail.inventory import (mnl_probabilities, revenue_ordered_assortment, best_assortment_enumeration,
                                     substitution_demand, shelf_space_milp, facings)
rng = np.random.default_rng(21)
names = [f"p{i}" for i in range(7)]
price = {k: float(rng.integers(80, 400)) for k in names}
u = {k: float(np.round(1.6 - price[k] / 250 + rng.normal(0, 0.3), 3)) for k in names}
ro = revenue_ordered_assortment(u, price); ex = best_assortment_enumeration(u, price)
print("revenue-ordered:", ro["assortment"], round(ro["expected_revenue"], 3), "| exact:", sorted(ex["assortment"]), round(ex["expected_revenue"], 3))
width = {k: float(rng.integers(10, 40)) for k in names}
exc = best_assortment_enumeration(u, price, max_size=3, space=width, space_cap=70)
print("with ≤3 products and 70 cm:", sorted(exc["assortment"]), round(exc["expected_revenue"], 3), f"({exc['evaluated']} sets checked)")
```

*Verified output (executed at build, 0.00s):*

```text
revenue-ordered: ['p1', 'p5', 'p3'] 243.412 | exact: ['p1', 'p3', 'p5'] 243.412
with ≤3 products and 70 cm: ['p1', 'p5'] 234.319 (33 sets checked)
```

### 2.3 Substitution and walk-away
Removing products redistributes their first-choice demand in proportion to attractions, and the share $v_0/(\cdot)$
walks away. A delisting is profitable only if the cost saved exceeds the margin on walk-away demand.

```python
first = {k: float(rng.integers(20, 120)) for k in names}
out = substitution_demand(first, ["p5", "p6"], u)
print({k: round(v, 1) for k, v in out.items()}, "| removed demand:", first["p5"] + first["p6"])
```

*Verified output (executed at build, 0.00s):*

```text
{'p0': 141.0, 'p1': 114.9, 'p2': 73.5, 'p3': 100.4, 'p4': 115.6, '__walk_away__': 9.5} | removed demand: 88.0
```

### 2.4 Shelf space with diminishing returns
Facing $k$ earns $\pi_i(k^\beta-(k-1)^\beta)$. With ordered binaries $z_{ik}\le z_{i,k-1}$ the concave response becomes
an MILP with width and category-coverage constraints.

```python
items = {f"t{i}": {"profit": float(rng.integers(20, 90)), "width_cm": float(rng.integers(6, 16)),
                   "category": ["tea", "coffee", "cocoa"][i % 3], "space_elasticity": 0.4} for i in range(7)}
ms, rs = shelf_space_milp(items, 90, {"tea": 1, "coffee": 1, "cocoa": 1})
print(rs.status, round(rs.objective, 2), facings(rs))
```

*Verified output (executed at build, 1.97s):*

```text
OPTIMAL 381.07 {'t0': 1, 't1': 2, 't2': 1, 't3': 3, 't4': 1, 't5': 1}
```

## Chapter 3: Warehouse Allocation
*Product J.1 · Labs 101–150*

### 3.1 Transportation and throughput
$\min\sum c_{ij}x_{ij}$ s.t. $\sum_jx_{ij}\le\min(\text{stock}_i,\text{throughput}_i)$ and $\sum_ix_{ij}=d_j$. DC duals
($\le0$) price extra shipping capacity. Greedy nearest-DC allocation is order-dependent and never better than the LP.

```python
from quflow_retail.optimization import warehouse_allocation
from quflow_retail.inventory import allocate_stock, pooling_safety_stock, two_echelon_sim
dcs = {"Nairobi_DC": 300.0, "Nakuru_DC": 200.0}
stores = {f"S{j}": float(v) for j, v in enumerate([60, 80, 40, 90, 70])}
cost = {(i, j): float(c) for (i, j), c in zip([(i, j) for i in dcs for j in stores], rng.integers(2, 20, 10))}
mw, rw = warehouse_allocation(dcs, stores, cost, dc_throughput={"Nairobi_DC": 220, "Nakuru_DC": 200})
print(rw.summary()); print("DC duals:", {k: round(v, 2) for k, v in rw.duals.items() if k.startswith("dc[")})
```

*Verified output (executed at build, 0.01s):*

```text
status=OPTIMAL objective=2830 nodes=0 binding=['dc[Nakuru_DC]', 'store[S0]', 'store[S1]', 'store[S2]', 'store[S3]', 'store[S4]']
DC duals: {'dc[Nairobi_DC]': 0.0, 'dc[Nakuru_DC]': -4.0}
```

### 3.2 Scarce-stock allocation and equity
$\max\sum m_sa_s$ s.t. $\sum a_s\le A$, $a_s\le\min(d_s,\text{cap}_s)$, $a_s\ge\phi d_s$. Floors cost margin, and if they
exceed stock the model is infeasible.

```python
st = {"A": {"demand": 60, "margin": 5}, "B": {"demand": 50, "margin": 4}, "C": {"demand": 40, "margin": 3}}
for f in (0.0, 0.3, 0.8):
    _, ra = allocate_stock(100, st, min_fill=f)
    print(f"floor {f:.0%}: {ra.status} {None if not ra.is_feasible else {k: round(v) for k, v in ra.nonzero().items()}}")
```

*Verified output (executed at build, 0.01s):*

```text
floor 0%: OPTIMAL {'a[A]': 60, 'a[B]': 40}
floor 30%: OPTIMAL {'a[A]': 60, 'a[B]': 28, 'a[C]': 12}
floor 80%: INFEASIBLE None
```

### 3.3 Risk pooling and echelons
Centralised safety stock $z\sqrt{\sum\sigma_i^2+2\sum\rho\sigma_i\sigma_j}$ versus decentralised $z\sum\sigma_i$: the
square-root law when ρ = 0. Correlation erodes it. Multi-echelon simulation shows how DC stock buffers store service.

```python
for rho in (0, 0.3, 0.7):
    print(f"rho={rho}:", {k: round(v, 1) for k, v in pooling_safety_stock([12] * 6, 1.65, rho).items()})
dem = np.vstack([demand_path(150, 10 + 3 * s, 4, seed=40 + s) for s in range(3)])
for f in (0.5, 1.5):
    print(f"DC level ×{f}:", two_echelon_sim(dem, [30, 39, 48], f * dem.mean(1).sum() * 4, 1, 3))
```

*Verified output (executed at build, 0.21s):*

```text
rho=0: {'decentralised': 118.8, 'centralised': 48.5, 'saving_pct': 59.2}
rho=0.3: {'decentralised': 118.8, 'centralised': 76.7, 'saving_pct': 35.5}
rho=0.7: {'decentralised': 118.8, 'centralised': 102.9, 'saving_pct': 13.4}
DC level ×0.5: {'fill_rate': 0.5136162786874382, 'total_cost': 28485.383345653612}
DC level ×1.5: {'fill_rate': 0.9974192119018239, 'total_cost': 12149.0395}
```

## Chapter 4: Dynamic Pricing Research
*Product J.5 · Module `quflow_retail.pricing` · Labs 151–200*

### 4.1 Elasticity and its identification
Constant elasticity: $\ln q=\ln a+\varepsilon\ln p+u$. OLS recovers ε **only if** price variation is unrelated to
demand shocks. Retailers discount when demand is weak, so $\text{Cov}(\ln p,u)>0$ and naive estimates are biased
toward zero, sometimes with the wrong sign.

```python
from quflow_retail.pricing import (synthetic_price_history, estimate_elasticity, optimal_price_constant_elasticity,
                                   price_grid_optimise, markdown_dp, round_price, pack_ladder_violations, decision_gate)
clean = synthetic_price_history(104, -1.8, seed=1)
conf = synthetic_price_history(104, -1.8, seed=1, confounded=True)
print("randomised prices:", {k: round(v, 3) for k, v in estimate_elasticity(clean["price"], clean["units"]).items()})
print("confounded naive :", round(estimate_elasticity(conf["price"], conf["units"])["elasticity"], 3),
      "| with control:", round(estimate_elasticity(conf["price"], conf["units"], conf["latent_demand"][:, None])["elasticity"], 3))
```

*Verified output (executed at build, 0.00s):*

```text
randomised prices: {'elasticity': -1.894, 'se': 0.334, 'intercept': 13.991, 'r2': 0.24, 'n': 104}
confounded naive : 0.569 | with control: -1.719
```

### 4.2 Optimal prices, guardrails and architecture
Lerner condition $\frac{p-c}{p}=-\frac1\varepsilon$, so $p^*=c\frac{\varepsilon}{1+\varepsilon}$ for $\varepsilon<-1$. Guardrails
(margin floor, maximum change, price endings, pack ladders, KVI rules) are hard constraints, and rejected candidates are
reported with reasons.

```python
print("p* =", round(optimal_price_constant_elasticity(60, -2.5), 2))
g = price_grid_optimise(60, 100, lambda p: 500 * (p / 100) ** -2.5, range(70, 135, 5), min_margin=0.3, max_change=0.1)
print("best:", g["best"], "| rejected:", g["rejected"][:3])
print("ending:", round_price(1047), "| ladder:", pack_ladder_violations({"500g": (500, 120), "1kg": (1000, 250)}))
```

*Verified output (executed at build, 0.01s):*

```text
p* = 100.0
best: {'price': 100, 'units': 500.0, 'revenue': 50000.0, 'profit': 20000.0} | rejected: [(70, ['margin floor', 'max change']), (75, ['margin floor', 'max change']), (80, ['margin floor', 'max change'])]
ending: 999.0 | ladder: ['1kg (0.25/unit) dearer per unit than 500g (0.24/unit)']
```

### 4.3 Markdowns
Finite-horizon DP over (week, stock, discount). Weekly demand ~ Poisson$(\lambda(1-d)^\varepsilon)$, with monotone markdowns.
'No markdown' is always one of the options, so the DP never does worse.

```python
md = markdown_dp(40, 4, 100, [0, .2, .4, .6], 6, -2.0, salvage=15)
print(round(md["expected_revenue"], 1), md["policy_path_expected"])
print(decision_gate(-1.8, 0.25, 104), decision_gate(-0.3, 0.4, 104), decision_gate(-2.0, 0.3, 12))
```

*Verified output (executed at build, 0.16s):*

```text
2970.9 [(0, 0.2, 9.37), (1, 0.2, 9.37), (2, 0.2, 9.37), (3, 0.2, 9.37)]
{'decision': 'ACT', 'reason': 'CI [-2.29, -1.31] excludes 0'} {'decision': 'EXPERIMENT', 'reason': 'CI [-1.08, 0.484] includes 0; run a controlled test'} {'decision': 'WAIT', 'reason': 'only 12 observations (< 30)'}
```

## Chapter 5: Demand Forecasting
*Product J.3 · Module `quflow_retail.demand_ml` · Labs 201–250*

### 5.1 Baselines and metrics
Naive, seasonal naive, moving average and SES are mandatory baselines. MASE scales by in-sample seasonal-naive error
(< 1 beats it). WAPE $=\sum|e|/\sum|y|$. MAPE is undefined with zeros. The pinball loss scores quantiles.

### 5.2 Holt–Winters and rolling-origin backtests
Additive Holt–Winters: $\ell_t=\alpha(y_t-s_{t-m})+(1-\alpha)(\ell_{t-1}+b_{t-1})$,
$b_t=\beta(\ell_t-\ell_{t-1})+(1-\beta)b_{t-1}$, $s_t=\gamma(y_t-\ell_t)+(1-\gamma)s_{t-m}$. Backtest from several origins,
never training on the future.

```python
from quflow_retail.demand_ml import MODELS, backtest, croston, empirical_quantiles, pinball, summing_matrix, reconcile, \
    unconstrain_stockouts, mape
t = np.arange(140)
y = 50 + 0.1 * t + 10 * np.sin(2 * np.pi * t / 7) + rng.normal(0, 3, 140)
for mdl in ("naive", "seasonal_naive", "ses", "holt_winters", "croston"):
    b = backtest(y, mdl, 7, 5, 7)
    print(f"{mdl:15s} MASE {b['MASE']:.3f} WAPE {b['WAPE']:.3f} bias {b['bias']:+.2f}")
print("MAPE with a zero actual:", mape([0, 10], [1, 9]))
```

*Verified output (executed at build, 0.03s):*

```text
naive           MASE 3.347 WAPE 0.165 bias -9.25
seasonal_naive  MASE 1.092 WAPE 0.054 bias -1.35
ses             MASE 2.428 WAPE 0.120 bias -4.97
holt_winters    MASE 0.817 WAPE 0.040 bias -0.72
croston         MASE 2.196 WAPE 0.108 bias -2.87
MAPE with a zero actual: inf
```

### 5.3 Intermittent demand
ADI/CV² classification (smooth, erratic, intermittent, lumpy). Croston forecasts $z/p$, SBA multiplies by $(1-\alpha/2)$
to correct its bias, and TSB smooths the occurrence probability so forecasts decay for dying items.

### 5.4 Probabilistic, hierarchical and censored
Empirical error quantiles give P10/P50/P90. Check coverage. Reconciliation $\tilde y=S(S^\top W^{-1}S)^{-1}S^\top W^{-1}\hat y$
makes forecasts coherent. Stockout days are censored and must be unconstrained before forecasting.

```python
q = empirical_quantiles(y, "holt_winters", 7, 7)
print({k: v[:3].round(1).tolist() for k, v in q.items()}, "| pinball(P90):", round(pinball(y[-7:], q[0.9], 0.9), 3))
nodes, S = summing_matrix({"total": ["east", "west"], "east": ["s1", "s2"], "west": ["s3"]}, ["s1", "s2", "s3"])
base = np.array([140., 85, 50, 40, 42, 51])
print(nodes, "OLS:", reconcile(base, S, "ols").round(2), "BU:", reconcile(base, S, "bu"))
sales = np.array([30, 28, 12, 31, 29, 10, 33.]); flags = np.array([0, 0, 1, 0, 0, 1, 0], bool)
print("unconstrained:", unconstrain_stockouts(sales, flags))
```

*Verified output (executed at build, 0.06s):*

```text
{0.1: [59.6, 67.8, 70.1], 0.5: [63.6, 71.8, 74.1], 0.9: [66.0, 74.2, 76.5]} | pinball(P90): 0.31
['total', 'east', 'west', 's1', 's2', 's3'] OLS: [137.46  85.69  51.77  41.85  43.85  51.77] BU: [133.  82.  51.  40.  42.  51.]
unconstrained: [30.  28.  30.2 31.  29.  30.2 33. ]
```

## Chapter 6: Customer Segmentation
*Product J.3 · Labs 251–300*

RFM: recency, frequency and monetary value, each scored by quantile. k-means minimises inertia
$\sum\lVert x_i-c_{a(i)}\rVert^2$ (on standardised features). Choose k with the elbow, the silhouette
$s=\frac{b-a}{\max(a,b)}$, **stability** across seeds and business interpretability. Profile segments with value
(CLV), not just size.

```python
from quflow_retail.demand_ml import synthetic_customers, rfm, segment_customers, segment_stability, clv_simple
cu = synthetic_customers(300, seed=6)
sc = rfm(cu["transactions"], 365)
print("example RFM:", list(sc.items())[0])
seg = segment_customers(cu["X"], (2, 3, 4, 5), seed=6)
print("k, inertia, silhouette:", seg["table"], "| best k", seg["best_k"], "| stability(k=3):", round(segment_stability(cu["X"], 3), 3))
for j in np.unique(seg["labels"]):
    idx = seg["labels"] == j
    ret = float(np.clip(1 - cu["churn"][idx].mean(), .05, .95))
    print(f"segment {j}: n={idx.sum()} retention {ret:.2f} CLV {clv_simple(0.25 * cu['X'][idx, 2].mean(), ret, 0.1):,.0f}")
```

*Verified output (executed at build, 5.04s):*

```text
example RFM: ('C0', {'recency': 223.0, 'frequency': 12, 'monetary': 19158.12, 'R': 3, 'F': 3, 'M': 3, 'RFM': '333'})
k, inertia, silhouette: [(2, 291.15, 0.6709), (3, 98.66, 0.6564), (4, 71.71, 0.6605), (5, 44.64, 0.6105)] | best k 2 | stability(k=3): 1.0
segment 0: n=244 retention 0.10 CLV 3,870
segment 1: n=56 retention 0.77 CLV 189,585
```

## Chapter 7: Recommendation-System Research
*Product J.3 · Labs 301–350*

Implicit feedback matrix $M$. Popularity baseline. Item-kNN with cosine similarity
$\frac{M_{:i}\cdot M_{:j}}{\lVert M_{:i}\rVert\lVert M_{:j}\rVert}$. Offline metrics: precision@k, recall@k, NDCG@k
$=\sum\frac{rel_r}{\log_2(r+1)}/\text{IDCG}$ and catalogue coverage. Split by leave-last-out per user, never letting test
interactions into training. Cold-start users get labelled fallbacks. Monitor exposure concentration (popularity bias),
and treat diversity as an explicit objective. Offline gains are not online business impact until an A/B test shows it.

```python
from quflow_retail.demand_ml import synthetic_interactions, leave_last_out, evaluate_recommender
Mtr, Mte = leave_last_out(synthetic_interactions(150, 40, seed=7), seed=7)
for meth in ("popular", "item_knn"):
    print(meth, {k: round(v, 4) for k, v in evaluate_recommender(Mtr, Mte, meth, 5).items()})
```

*Verified output (executed at build, 0.24s):*

```text
popular {'precision@k': 0.1587, 'recall@k': 0.3967, 'ndcg@k': 0.3329, 'catalog_coverage': 0.275, 'users': 150}
item_knn {'precision@k': 0.1733, 'recall@k': 0.4333, 'ndcg@k': 0.3662, 'catalog_coverage': 0.95, 'users': 150}
```

## Chapter 8: Delivery Optimization
*Product J.1/J.4 · Module `quflow_optcore.routing` · Labs 351–400*

Nearest neighbour + 2-opt for single tours. Clarke–Wright savings $s_{ij}=d_{0i}+d_{0j}-d_{ij}$ for capacitated routes,
with duration limits for driver hours or hold times. Results are HEURISTIC and verified (coverage, depot, capacity).
Delivery **promises** use a high quantile of historical transit after the dispatch cut-off, while estimates use the
median. Neither is a guarantee.

```python
from quflow_optcore.routing import distance_matrix, savings_routes, route_length, verify_routes, nearest_neighbour_tour, two_opt
from quflow_retail.fulfillment import delivery_promise
xy = rng.uniform(0, 30, (11, 2)); xy[0] = [15, 15]; D = distance_matrix(xy); dem = [0] + rng.integers(1, 7, 10).tolist()
R = savings_routes(D, dem, 15)
print("routes", R, "km", round(sum(route_length(r, D) for r in R), 1), "violations", verify_routes(R, dem, 15))
nn = nearest_neighbour_tour(D); print("TSP NN", round(route_length(nn, D), 1), "-> 2-opt", round(route_length(two_opt(nn, D), D), 1))
print(delivery_promise(15.5, 14, 2, rng.gamma(4, 6, 300)))
```

*Verified output (executed at build, 0.02s):*

```text
routes [[0, 5, 6, 2, 0], [0, 4, 1, 8, 3, 10, 0], [0, 7, 9, 0]] km 106.9 violations []
TSP NN 90.7 -> 2-opt 84.9
{'ready_at_h': 34, 'estimate_h': 56.783417331861216, 'promise_h': 74.44724030174115, 'promise_quantile': 0.9}
```

## Chapter 9: Store-Location Planning
*Product J.1 · Labs 401–450*

Huff: $P_{ij}=\frac{A_j/d_{ij}^\lambda}{U_0+\sum_kA_k/d_{ik}^\lambda}$. p-median minimises weighted distance and maximal
coverage maximises demand within a radius. **Cannibalisation**: new-store sales split into sales taken from own stores
and net new sales (taken from the outside option $U_0$). Investment cases use net new sales. Optimal candidates are not
automatically available sites.

```python
from quflow_retail.optimization import p_median, maximal_coverage, store_cannibalisation
xy = rng.uniform(0, 10, (14, 2)); cand = rng.uniform(0, 10, (6, 2))
Dc = np.sqrt(((xy[:, None] - cand[None]) ** 2).sum(-1)); w = rng.integers(1, 10, 14).astype(float)
_, rp = p_median(w, Dc, 2); print("p-median sites", [j for j in range(6) if rp.values[f"y{j}"] > .5], round(rp.objective, 2))
_, rc = maximal_coverage(w, Dc, 3.0, 2); print("coverage", rc.objective, "of", w.sum())
print(store_cannibalisation(rng.uniform(50, 200, 6), [1, 1.2, 1.4], rng.uniform(1, 10, (6, 3)), 2, outside=0.6))
```

*Verified output (executed at build, 0.46s):*

```text
p-median sites [1, 5] 206.54
coverage 33.0 of 64.0
{'before': [72.36, 78.65], 'after': [63.73, 51.77, 183.21], 'new_store_sales': 183.20900094163898, 'cannibalised': 35.50217816129671, 'net_new': 147.70682278034226, 'cannibalisation_rate': 0.19377966136394079}
```

## Chapter 10: Distribution-Network Optimization
*Product J.1 · Labs 451–500*

Min-cost flow: $\min\sum c_{ij}f_{ij}$ s.t. $\sum_jf_{nj}-\sum_if_{in}=b_n$ and $0\le f\le u$. Optimal solutions are
integral for integer data (total unimodularity). Unbalanced networks are refused, and dummy nodes make shortages explicit
with a penalty. Resilience: an N−1 analysis removes lanes or DCs and re-solves. Shared capacity across products needs a
multi-commodity model.

```python
from quflow_retail.optimization import min_cost_flow
nodes = {"plant": 100, "dc1": 0, "dc2": 0, "A": -45, "B": -55}
arcs = {("plant", "dc1"): (1.0, 70), ("plant", "dc2"): (3.0, 70), ("dc1", "A"): (2.0, 60), ("dc1", "B"): (3.0, 60),
        ("dc2", "A"): (4.0, 60), ("dc2", "B"): (1.5, 60)}
_, rf = min_cost_flow(nodes, arcs); print(rf.summary(), rf.nonzero())
for lane in list(arcs)[:3]:
    _, r2 = min_cost_flow(nodes, {k: v for k, v in arcs.items() if k != lane})
    print("without", lane, "->", r2.status, None if not r2.is_feasible else round(r2.objective - rf.objective, 1))
```

*Verified output (executed at build, 0.06s):*

```text
status=OPTIMAL objective=370 nodes=0 binding=['balance[plant]', 'balance[dc1]', 'balance[dc2]', 'balance[A]', 'balance[B]'] {'f[plant,dc1]': 70.0, 'f[plant,dc2]': 30.0, 'f[dc1,A]': 45.0, 'f[dc1,B]': 25.0, 'f[dc2,B]': 30.0}
without ('plant', 'dc1') -> INFEASIBLE None
without ('plant', 'dc2') -> INFEASIBLE None
without ('dc1', 'A') -> OPTIMAL 165.0
```


## Chapter 11: Promotion Planning
*Product J.5 · Labs 501–550*

### 11.1 Incremental value
With baseline $B$, uplift $U$, price $p$, discount $d$ and cost $c$:
$\Delta=(B+U)(p(1-d)-c)-B(p-c)-\text{cannibalised}-\text{pull-forward}\cdot(p-c)-\text{fixed}$. The discount given to
baseline buyers is the hidden cost. Break-even uplift
$U^*=\frac{Bpd+\text{cannibalised}+PF(p-c)+F}{p(1-d)-c}$.

```python
from quflow_retail.pricing import promo_value, promotion_portfolio, ab_test, sample_size_per_arm, diff_in_diff, pre_trend_gap
print({k: round(v, 1) for k, v in promo_value(1000, 500, 200, 0.15, 120).items()})
print({k: round(v, 1) for k, v in promo_value(1000, 500, 200, 0.15, 120, cannibalised_margin=6000, pull_forward_units=120).items()})
```

*Verified output (executed at build, 0.00s):*

```text
{'without': 80000, 'with': 75000.0, 'incremental': -5000.0, 'discount_given_to_baseline': 30000.0, 'breakeven_uplift': 600.0}
{'without': 80000, 'with': 59400.0, 'incremental': -20600.0, 'discount_given_to_baseline': 30000.0, 'breakeven_uplift': 912.0}
```

### 11.2 Portfolio selection
$\max\sum v_kz_k$ s.t. budget, weekly slots and conflicts, $z\in\{0,1\}$. Values must be *net* incremental estimates.

```python
cands = {"P1": {"value": 9000, "cost": 5000, "week": 1}, "P2": {"value": 7000, "cost": 3000, "week": 1},
         "P3": {"value": 6000, "cost": 4000, "week": 2}, "P4": {"value": 4000, "cost": 1000, "week": 2},
         "P5": {"value": -1500, "cost": 500, "week": 3}}
_, rpp = promotion_portfolio(cands, 9000, 1, [("P2", "P4")])
print(rpp.summary(), [k for k in cands if rpp.values[f"z[{k}]"] > .5])
```

*Verified output (executed at build, 0.00s):*

```text
status=OPTIMAL objective=15000 nodes=1 gap=0.0000 binding=['budget', 'week[1]', 'week[2]'] ['P1', 'P3']
```

### 11.3 Measuring incrementality
A/B test sample size per arm $n=2(z_{1-\alpha/2}+z_{1-\beta})^2\sigma^2/\delta^2$. Report effect and CI. When randomisation is
impossible, use difference-in-differences under parallel trends (check pre-trends), and act only through the decision
gate (ACT/WAIT/EXPERIMENT).

```python
n = sample_size_per_arm(200, 30); a = rng.normal(1000, 200, n); b = rng.normal(1030, 200, n)
print("n per arm", n, {k: (round(v, 3) if isinstance(v, float) else v) for k, v in ab_test(a, b).items() if k != "ci"})
tt = 100 + 0.5 * np.arange(16) + rng.normal(0, 2, 16); tt[8:] += 5; cc = 90 + 0.5 * np.arange(16) + rng.normal(0, 2, 16)
print(diff_in_diff(tt[:8], tt[8:], cc[:8], cc[8:]), "| pre-trend gap", round(pre_trend_gap(tt[:8], cc[:8]), 3))
```

*Verified output (executed at build, 0.00s):*

```text
n per arm 698 {'diff': 67.871, 'lift_pct': 6.838, 'se': 10.323, 'z': 6.575, 'p_value': 0.0, 'significant': True}
{'treated_change': 8.885943743841437, 'control_change': 4.441480926767511, 'did': 4.444462817073926} | pre-trend gap 0.272
```

## Chapter 12: Supply-Demand Balancing
*Product J.1 · Labs 551–600*

$\max\sum w_cx_{pc}-\sum k_cu_{pc}$ s.t. $x_{pc}+\text{substitute flows}+u_{pc}=d_{pc}$ and $\sum_cx_{pc}\le s_p$. Unmet demand is
explicit. Priorities and floors are policy, and contracts are hard constraints (their conflicts are diagnosed with the
IIS). A supply sweep shows how shortages cascade by priority.

```python
from quflow_retail.optimization import balance_supply_demand
dmd = {"online": {"A": 60, "B": 20, "_priority": 1.3, "_short_cost": 2}, "store": {"A": 80, "B": 30, "_short_cost": 1}}
for sub in (None, {"A": {"B": 0.3}}):
    _, rb = balance_supply_demand({"A": 90, "B": 60}, dmd, sub)
    print("substitution" if sub else "no substitution", {k: round(v, 1) for k, v in rb.nonzero().items()})
```

*Verified output (executed at build, 0.00s):*

```text
no substitution {'x[A,online]': 60.0, 'x[B,online]': 20.0, 'x[A,store]': 30.0, 'unmet[A,store]': 50.0, 'x[B,store]': 30.0}
substitution {'x[A,online]': 60.0, 'x[B,online]': 20.0, 'x[A,store]': 30.0, 'unmet[A,store]': 40.0, 'sub[B->A,store]': 10.0, 'x[B,store]': 30.0}
```

## Chapter 13: Basket Analysis
*Product J.3 · Labs 601–650*

support, confidence $=s(A\cup B)/s(A)$, lift $=\text{conf}/s(B)$, leverage $=s(A\cup B)-s(A)s(B)$ and conviction
$=(1-s(B))/(1-\text{conf})$. Apriori exploits downward closure. Replicate rules on a hold-out period. **Association is not
causation**: a common cause (weekend, payday) creates lift without any causal link, and stratified lift reveals it.
Bundles that share items interact quadratically, which makes them a natural QUBO benchmark against exact enumeration.

```python
from quflow_retail.demand_ml import synthetic_baskets, apriori, association_rules
rules = association_rules(apriori(synthetic_baskets(1000, seed=13), 0.03), 0.4)
for r_ in rules[:4]:
    print(r_["A"], "->", r_["B"], {k: round(r_[k], 3) for k in ("support", "confidence", "lift", "leverage")})
```

*Verified output (executed at build, 0.07s):*

```text
('tea',) -> ('milk', 'sugar') {'support': 0.082, 'confidence': 0.631, 'lift': 4.233, 'leverage': 0.063}
('milk', 'sugar') -> ('tea',) {'support': 0.082, 'confidence': 0.55, 'lift': 4.233, 'leverage': 0.063}
('milk', 'rice') -> ('tea',) {'support': 0.036, 'confidence': 0.414, 'lift': 3.183, 'leverage': 0.025}
('tea',) -> ('milk',) {'support': 0.13, 'confidence': 1.0, 'lift': 2.967, 'leverage': 0.086}
```

## Chapter 14: Customer Churn Research
*Product J.3 · Labs 651–700*

Churn is a **definition**: no purchase in an outcome window after a cut-off, with features from before the cut-off
only. Logistic models give $P(\text{churn})$, judged by AUC against a recency baseline, Brier score and calibration.
Target when $p\cdot s\cdot V>C$. Lifetimes are right-censored, so use Kaplan–Meier, never the median of churned customers
only. Retention value $=p\cdot s\cdot CLV-C$ ranks offers. Uplift must be measured with holdouts.

```python
from quflow_retail.demand_ml import kaplan_meier
from quflow_optcore import ml
cu2 = synthetic_customers(500, seed=14)
tr, te = ml.random_split(500, 0.3, seed=14)
pr_ = ml.LogisticRegression().fit(cu2["X"][tr], cu2["churn"][tr]).predict_proba(cu2["X"][te])
print("AUC", round(ml.roc_auc(cu2["churn"][te], pr_), 3), "| recency-only AUC", round(ml.roc_auc(cu2["churn"][te], cu2["X"][te, 0]), 3),
      "| Brier", round(ml.brier(cu2["churn"][te], pr_), 4))
life = rng.exponential(200, 400); obs = np.minimum(life, 240); ev = life <= 240
km = kaplan_meier(np.round(obs), ev)
print("KM median", next(t_ for t_, s_ in km if s_ <= 0.5), "| true", round(np.log(2) * 200, 1), "| naive", round(float(np.median(obs[ev])), 1))
```

*Verified output (executed at build, 5.95s):*

```text
AUC 0.96 | recency-only AUC 0.956 | Brier 0.0751
KM median 149.0 | true 138.6 | naive 86.3
```

## Chapter 15: Reverse Logistics
*Product J.4 · Labs 701–750*

Disposition by expected net recovery $P(\text{ok}\mid\text{condition})\cdot r\cdot V-C$. A state machine forbids restocking
without a passed inspection. Return flows are a transportation problem. Returns re-enter stock with a lag, which
changes net demand. For value-decaying items, expediting pays above the break-even value
$\frac{C_e-C_s}{(1-\delta)^{w_e}-(1-\delta)^{w_s}}$.

```python
from quflow_optcore import QuflowError
from quflow_retail.fulfillment import return_disposition, advance_return
opts = {"restock": {"recovery": .95, "cost": 150, "p_ok": {"new": 1, "opened": .6}},
        "refurbish": {"recovery": .7, "cost": 900, "p_ok": {"opened": .95, "damaged": .7}},
        "liquidate": {"recovery": .3, "cost": 100, "p_ok": {"new": 1, "opened": 1, "damaged": 1}}}
for cond in ("new", "opened", "damaged"):
    print(cond, return_disposition(8000, cond, opts)["ranking"])
try:
    advance_return("INSPECTED", "RESTOCKED", inspected_ok=False)
except QuflowError as e:
    print("blocked:", e.code)
```

*Verified output (executed at build, 0.00s):*

```text
new [(7450.0, 'restock'), (2300.0, 'liquidate'), (-900.0, 'refurbish')]
opened [(4420.0, 'refurbish'), (4410.0, 'restock'), (2300.0, 'liquidate')]
damaged [(3020.0, 'refurbish'), (2300.0, 'liquidate'), (-150.0, 'restock')]
blocked: INSPECTION_REQUIRED
```

## Chapter 16: Workforce Scheduling
*Product J.1 · Labs 751–800*

Requirements $r_h=\lceil\lambda_h/(\mu\rho)\rceil$. Shift covering $\min\sum c_sn_s$ s.t. $\sum_{s\ni h}n_s\ge r_h$, with
integer $n_s$. Fairness by min–max (epigraph variable). Legal limits (weekly days, rest windows) are hard constraints,
and infeasibility signals a headcount gap, never a reason to bend the law.

```python
from quflow_retail.optimization import shift_schedule
req = [2, 2, 3, 4, 6, 6, 5, 4, 5, 6, 4, 2]
_, rs_ = shift_schedule(req, {"early": (0, 8, 800), "mid": (2, 8, 820), "late": (4, 8, 860), "peak4": (4, 4, 480)})
print(rs_.status, rs_.objective, {k: int(v) for k, v in rs_.values.items() if v > .5})
```

*Verified output (executed at build, 0.02s):*

```text
OPTIMAL 6680.0 {'n[early]': 2, 'n[mid]': 2, 'n[late]': 4}
```

## Chapter 17: Retail Energy Optimization
*Product J.1 · Labs 801–850*

First-order thermal model $T_{h+1}=T_h+a(T_{amb}-T_h)-bP_h$ with steady state $T^*=T_{amb}-bP/a$. The LP minimises tariff
cost plus a demand charge $\kappa\max_hP_h$ (epigraph). Comfort bands (and food-safety bands for refrigeration) are hard.
If capacity cannot hold them, the model is infeasible: a capacity gap, not a relaxation.

```python
from quflow_retail.optimization import store_energy_schedule
tar = [12] * 4 + [35] * 4 + [12] * 4
for dc in (0, 40):
    _, re_ = store_energy_schedule(tar, [31] * 12, [h >= 2 for h in range(12)], demand_charge=dc)
    print(f"demand charge {dc}: cost {re_.objective:.1f} peak {max(re_.values[f'P[{h}]'] for h in range(12)):.2f} kW")
```

*Verified output (executed at build, 0.06s):*

```text
demand charge 0: cost 349.8 peak 10.10 kW
demand charge 40: cost 516.7 peak 2.22 kW
```

## Chapter 18: Omnichannel Fulfillment
*Product J.4 · Labs 851–900*

### 18.1 Explainable routing
Hard eligibility (open, coverage, deadline, stock) first, then $\min\sum c_{il}x_{il}+\sum(\text{ship}_l+\text{split})y_l$ with
$x_{il}\le\text{stock}_{il}y_l$. Every exclusion has reasons, and the split penalty prices consolidation.

```python
from quflow_retail.fulfillment import route_order, ReservationLedger, Order, run_saga
locs = {"Westlands": {"stock": {"a": 2, "b": 0}, "pick_cost": 2, "ship_cost": 6, "lead_h": 6},
        "CBD": {"stock": {"a": 1, "b": 1}, "pick_cost": 2, "ship_cost": 6, "lead_h": 8},
        "Mombasa_Rd_DC": {"stock": {"a": 9, "b": 9}, "pick_cost": 1, "ship_cost": 12, "lead_h": 20},
        "Kisumu": {"stock": {"a": 5, "b": 5}, "pick_cost": 1, "ship_cost": 9, "lead_h": 40}}
for pen in (0, 10):
    o_ = route_order({"a": 2, "b": 1}, locs, split_penalty=pen, delivery_deadline_h=24)
    print(f"split penalty {pen}: plan {o_['plan']} cost {o_['cost']} excluded {o_['excluded']}")
```

*Verified output (executed at build, 0.02s):*

```text
split penalty 0: plan {'Mombasa_Rd_DC': {'a': 2, 'b': 1}} cost 15.0 excluded {'Kisumu': ['too slow']}
split penalty 10: plan {'Mombasa_Rd_DC': {'a': 2, 'b': 1}} cost 25.0 excluded {'Kisumu': ['too slow']}
```

### 18.2 Reservations, lifecycle and sagas
ATP $=$ on hand − active reservations − safety. Idempotency keys make retries safe, TTLs release abandoned holds, and
transfers reserve before releasing. Order transitions are explicit, with evidence gates (carrier handoff, proof of
delivery). Sagas compensate completed steps in reverse order when a later step fails.

```python
L_ = ReservationLedger({("a", "CBD"): 5}, {("a", "CBD"): 1})
r1 = L_.reserve("ord-9", "a", "CBD", 2); r2 = L_.reserve("ord-9", "a", "CBD", 2)
print("idempotent:", r1 is r2, "| ATP:", L_.atp("a", "CBD"))
ordr = Order("ord-9", {"a": 2})
for s_ in ("VALIDATED", "RESERVED", "ROUTED", "PICKING", "PACKED"):
    ordr.transition(s_, "system")
try:
    ordr.transition("SHIPPED", "carrier")
except QuflowError as e:
    print("blocked:", e.code)
print(run_saga([("reserve", lambda: None, lambda: print("compensate: release")), ("pay", lambda: 1 / 0, lambda: None)]))
```

*Verified output (executed at build, 0.00s):*

```text
idempotent: True | ATP: 2
blocked: EVIDENCE_REQUIRED
compensate: release
{'status': 'COMPENSATED', 'failed_step': 'pay', 'error': 'division by zero', 'compensated': ['reserve']}
```

## Chapter 19: Product Portfolio Optimization
*Product J.1/J.2 · Labs 901–950*

ABC (cumulative revenue) × XYZ (demand CV) assigns management policies. Rationalisation:
$\max\sum(\pi_i-\kappa_i-\tau\pi_i)k_i+\sum\tau\pi_i$ s.t. range size, category coverage and supplier-share limits. The
transfer rate τ is the key assumption: decisions that hold for all plausible τ are robust, and the rest need tests.
Including each SKU's inventory cost (safety stock $\propto\sigma_i$) changes decisions for erratic SKUs, which is the
case for joint assortment–inventory optimisation.

```python
from quflow_retail.inventory import abc_xyz
from quflow_retail.optimization import portfolio_rationalisation
rev = {f"s{i}": float(v) for i, v in enumerate(np.sort(rng.pareto(1.3, 12) * 1000)[::-1])}
print(abc_xyz(rev, {k: float(np.round(rng.uniform(.1, 1.6), 2)) for k in rev}))
skus = {f"s{i}": {"contribution": float(rng.integers(200, 2000)), "complexity_cost": 300.0, "category": "xy"[i % 2],
                  "supplier": "AB"[i % 2], "transfer": 0.3} for i in range(8)}
_, rpf = portfolio_rationalisation(skus, 5, {"x": 1, "y": 1}, max_supplier_share=0.6)
print(rpf.summary(), [k for k in skus if rpf.values[f"keep[{k}]"] > .5])
```

*Verified output (executed at build, 0.01s):*

```text
{'s0': 'AY', 's1': 'AZ', 's2': 'AX', 's3': 'BZ', 's4': 'BZ', 's5': 'BX', 's6': 'BY', 's7': 'CZ', 's8': 'CX', 's9': 'CZ', 's10': 'CZ', 's11': 'CY'}
status=OPTIMAL objective=6020.2 nodes=1 gap=0.0000 binding=['range_size', 'supplier[B]'] ['s1', 's2', 's4', 's5', 's7']
```

## Chapter 20: Consumer Behaviour Modelling
*Product J.3 · Labs 951–1000*

Brand switching $\pi_{t+1}=\pi_tP$ with stationary $\pi^*=\pi^*P$. Conditional logit
$P(j)=e^{x_j^\top\beta}/\sum_ke^{x_k^\top\beta}$ estimated by maximum likelihood, with WTP $=-\beta_a/\beta_{price}$.
Concentration: Lorenz curve and Gini. Heterogeneity: segment-level models instead of one pooled model. Counterfactual
shares from a fitted model are MODEL ESTIMATES, with bootstrap uncertainty and IIA caveats.

```python
from quflow_retail.demand_ml import markov_shares, stationary, fit_mnl, willingness_to_pay
P = np.array([[.8, .12, .08], [.1, .8, .1], [.05, .15, .8]])
print("after 10 periods", markov_shares(P, [.6, .3, .1], 10)[-1].round(3), "| stationary", stationary(P).round(3))
N = 1200; X = np.zeros((N, 3, 2)); X[..., 0] = rng.normal(0, 1, (N, 3)); X[..., 1] = rng.uniform(1, 5, (N, 3))
ch = (X @ np.array([1.0, -0.7]) + rng.gumbel(size=(N, 3))).argmax(1)
b_ = fit_mnl(ch, X, iters=3000, lr=0.2)
print("β̂", b_.round(3), "| WTP", round(willingness_to_pay(b_, 0, 1), 3), "(true", round(1 / 0.7, 3), ")")
```

*Verified output (executed at build, 9.03s):*

```text
after 10 periods [0.295 0.399 0.305] | stationary [0.281 0.404 0.315]
β̂ [ 1.098 -0.701] | WTP 1.567 (true 1.429 )
```


---

# PART C: PRACTITIONER REFERENCE FOR THE 20 USE CASES

Each entry condenses a use case into what a delivery team needs on one page: the decision, the people, the data, the
method and its key formula, how it fails, how to validate it, the guardrail, and where to practise it. Each ends with a
small worked check you can redo by hand.

### C1. Inventory optimization (J.2)
- **Decision:** order quantity, reorder point, safety stock and policy per SKU-location. **Users:** replenishment
  planners, buyers.
- **Data:** daily sales with stockout flags, lead-time history per supplier, costs (ordering, holding, shortage), pack
  sizes and MOQs.
- **Method:** EOQ, $SS=z\sqrt{\mu_L\sigma_d^2+\mu_d^2\sigma_L^2}$, fill-rate sizing via $G(k)$, and policy simulation.
- **Failure modes:** using sales as demand under stockouts, ignoring lead-time variability, confusing CSL with fill
  rate, and normal assumptions for intermittent items.
- **Validation:** simulate the policy on held-out demand and compare achieved service with the target. Backtest costs.
- **Guardrail:** state assumptions and the service measure. Recommendations need approval.
- **Labs:** 1–50.

```python
from quflow_retail.inventory import safety_stock, norm_ppf
print("by hand: SS = 1.645·sqrt(5·12² + 40²·1²) =", round(1.645 * (5 * 144 + 1600) ** 0.5, 2),
      "| SDK:", round(safety_stock(norm_ppf(0.95), 12, 5, 40, 1), 2))
```

*Verified output (executed at build, 0.00s):*

```text
by hand: SS = 1.645·sqrt(5·12² + 40²·1²) = 79.23 | SDK: 79.23
```

### C2. Product assortment planning (J.2)
- **Decision:** which products to range per store or cluster, and their facings. **Users:** category managers, space
  planners.
- **Data:** prices and margins, choice parameters (estimated from transactions or experiments), widths, category roles.
- **Method:** MNL $P(i\mid S)=v_i/(v_0+\sum v_j)$, revenue-ordered sets (unconstrained), enumeration or MILP (constrained),
  and a facings MILP.
- **Failure modes:** IIA for near-duplicates, hand-tuned utilities, ignoring walk-away demand.
- **Validation:** delisting and space tests, and holdout prediction of shares.
- **Guardrail:** must-carry and category-role rules are hard constraints, and substitution estimates are labelled.
- **Labs:** 51–100.

```python
v = np.exp(np.array([1.0, 0.5])); print("P(i|{1,2}) with v0=1:", (v / (1 + v.sum())).round(4), "| no purchase:", round(1 / (1 + v.sum()), 4))
```

*Verified output (executed at build, 0.00s):*

```text
P(i|{1,2}) with v0=1: [0.5065 0.3072] | no purchase: 0.1863
```

### C3. Warehouse allocation (J.1)
- **Decision:** which DC serves which store, and how much. **Users:** network and replenishment planners.
- **Data:** DC stock and throughput, store requirements, lane costs.
- **Method:** transportation LP with throughput limits and DC duals. Allocation with equity floors. Pooling.
- **Failure modes:** greedy nearest-DC rules, ignoring throughput, floors that exceed stock.
- **Validation:** compare with historical allocations on cost and service.
- **Guardrail:** report infeasible floors, never relax them.
- **Labs:** 101–150.

```python
print("square-root law: 6 equal stores, ρ=0 -> central SS / local SS =", round(1 / 6 ** 0.5, 4))
```

*Verified output (executed at build, 0.00s):*

```text
square-root law: 6 equal stores, ρ=0 -> central SS / local SS = 0.4082
```

### C4. Dynamic pricing research (J.5)
- **Decision:** regular and dynamic price recommendations under guardrails. **Users:** pricing analysts, category
  managers.
- **Data:** price and sales history **with the source of price variation**, costs, competitor prices (licensed), and
  policies.
- **Method:** log-log elasticity with controls or experiments, Lerner rule, guardrailed grid search, markdown DP.
- **Failure modes:** confounded elasticity, revenue-maximising instead of profit-maximising prices, uncontrolled
  volatility.
- **Validation:** price experiments, and comparing predicted with realised units after changes.
- **Guardrail:** the decision gate (ACT/WAIT/EXPERIMENT). No automatic publication, and personalised pricing needs
  legal review.
- **Labs:** 151–200.

```python
print("Lerner: ε=-3, c=60 -> p* =", 60 * -3 / (1 - 3), "| margin", round((90 - 60) / 90, 4), "= -1/ε =", round(1 / 3, 4))
```

*Verified output (executed at build, 0.00s):*

```text
Lerner: ε=-3, c=60 -> p* = 90.0 | margin 0.3333 = -1/ε = 0.3333
```

### C5. Demand forecasting (J.3)
- **Decision:** none directly. It produces FORECAST inputs (point and quantiles) for J.2/J.4/J.5. **Users:** demand
  planners, data scientists.
- **Data:** sales with stockout flags, calendar, prices and promotions, and the hierarchy.
- **Method:** baselines, ETS/Holt–Winters, Croston/SBA/TSB, empirical quantiles, reconciliation, unconstraining.
- **Failure modes:** random splits on time series, MAPE with zeros, ignoring censoring, incoherent hierarchy.
- **Validation:** rolling-origin backtests, calibration of intervals, decision-focused evaluation.
- **Guardrail:** every forecast carries model, version, horizon and uncertainty.
- **Labs:** 201–250.

```python
print("MASE example: MAE 4 vs in-sample seasonal-naive MAE 5 -> MASE =", 4 / 5)
```

*Verified output (executed at build, 0.00s):*

```text
MASE example: MAE 4 vs in-sample seasonal-naive MAE 5 -> MASE = 0.8
```

### C6. Customer segmentation (J.3)
- **Decision:** segment definitions for CRM and assortment localisation. **Users:** CRM and marketing analysts.
- **Data:** pseudonymous transactions (date, amount), optional channel and category.
- **Method:** RFM and standardised k-means, with silhouette, stability and CLV profiling.
- **Failure modes:** unscaled features, choosing k by one score, unstable segments, invented explanations.
- **Validation:** stability across seeds and months, and campaign response by segment.
- **Guardrail:** no sensitive attributes, and segmentation models are versioned.
- **Labs:** 251–300.

```python
print("silhouette for a=1.0, b=3.0 ->", (3 - 1) / 3)
```

*Verified output (executed at build, 0.00s):*

```text
silhouette for a=1.0, b=3.0 -> 0.6666666666666666
```

### C7. Recommendation-system research (J.3)
- **Decision:** ranked candidate lists per context. **Users:** e-commerce product teams.
- **Data:** implicit events (views, carts, purchases) with timestamps, catalogue, stock status.
- **Method:** popularity baseline, item-kNN cosine, NDCG and coverage, MMR diversity, business filters.
- **Failure modes:** test leakage, treating missing as negative, popularity feedback loops, click-only objectives.
- **Validation:** offline replay, then online A/B tests on business metrics.
- **Guardrail:** monitor exposure, and label non-personalised fallbacks.
- **Labs:** 301–350.

```python
print("NDCG@3 for hits at ranks 1 and 3 with 2 relevant:", round((1 + 1 / np.log2(4)) / (1 + 1 / np.log2(3)), 4))
```

*Verified output (executed at build, 0.00s):*

```text
NDCG@3 for hits at ranks 1 and 3 with 2 relevant: 0.9197
```

### C8. Delivery optimization (J.1/J.4)
- **Decision:** routes, vehicle assignment, delivery promises. **Users:** dispatchers, last-mile partners.
- **Data:** geocoded addresses, demands, vehicle capacities, driver-hour rules, transit history.
- **Method:** NN + 2-opt, savings with capacity and duration limits, quantile promises.
- **Failure modes:** straight-line distances where roads differ, unverified routes, promises from averages.
- **Validation:** route verification, and promise hit rate against actuals.
- **Guardrail:** driver-hour rules are hard, and routes are labelled HEURISTIC.
- **Labs:** 351–400.

```python
print("saving of combining i,j with d0i=10, d0j=12, dij=5:", 10 + 12 - 5)
```

*Verified output (executed at build, 0.00s):*

```text
saving of combining i,j with d0i=10, d0j=12, dij=5: 17
```

### C9. Store-location planning (J.1)
- **Decision:** which sites to open or close. **Users:** real-estate and expansion teams.
- **Data:** demand points and spend, candidate sites, travel distances or times, competitor locations.
- **Method:** Huff with outside option, p-median, maximal coverage, cannibalisation split, QUBO research.
- **Failure modes:** distance-only decisions, U₀ = 0 (no market expansion), unavailable sites.
- **Validation:** back-cast existing store sales with the calibrated model.
- **Guardrail:** report net new sales, and check site availability and permits.
- **Labs:** 401–450.

```python
A = np.array([1, 2]); d = np.array([2, 4]); U = A / d ** 2; print("Huff shares (U0=0):", (U / U.sum()).round(4))
```

*Verified output (executed at build, 0.00s):*

```text
Huff shares (U0=0): [0.6667 0.3333]
```

### C10. Distribution-network optimization (J.1)
- **Decision:** flows, capacities, contingency lanes. **Users:** network planners.
- **Data:** nodes (supply and demand), lanes (cost, capacity), product groups.
- **Method:** min-cost flow, dummy nodes, N−1 resilience, multi-commodity LP.
- **Failure modes:** silent balancing, separate per-product plans that double-book capacity.
- **Validation:** conservation checks and historical cost reconciliation.
- **Guardrail:** report shortages and critical lanes explicitly.
- **Labs:** 451–500.

```python
print("conservation at a DC: inflow 70 − outflow (45+25) =", 70 - (45 + 25))
```

*Verified output (executed at build, 0.00s):*

```text
conservation at a DC: inflow 70 − outflow (45+25) = 0
```

### C11. Promotion planning (J.5)
- **Decision:** which promotions, when, how deep. **Users:** promotion planners, trade marketing.
- **Data:** baseline forecasts, uplift estimates **with their design**, costs, funding, conflicts.
- **Method:** incremental value, portfolio MILP, A/B sample size, DiD with pre-trend checks.
- **Failure modes:** revenue-only evaluation, ignoring baseline discount, cannibalisation and pull-forward, confounding.
- **Validation:** holdout stores, post-promotion measurement.
- **Guardrail:** decision gate and approval before publishing.
- **Labs:** 501–550.

```python
print("break-even uplift (B=1000, p=200, d=0.15, c=120):", round(1000 * 200 * 0.15 / (200 * 0.85 - 120), 1), "units")
```

*Verified output (executed at build, 0.00s):*

```text
break-even uplift (B=1000, p=200, d=0.15, c=120): 600.0 units
```

### C12. Supply-demand balancing (J.1)
- **Decision:** who gets scarce supply. **Users:** S&OP and allocation teams.
- **Data:** supply, channel demand, priorities, contracts, substitution acceptance.
- **Method:** balancing LP with explicit unmet demand, floors, substitution flows, supply sweeps.
- **Failure modes:** hidden priorities, broken contracts, overstated substitution.
- **Validation:** scenario playbooks reviewed with commercial teams.
- **Guardrail:** contracts are hard, and IIS is reported when infeasible.
- **Labs:** 551–600.

```python
print("largest feasible uniform floor = supply/total demand =", round(110 / 190, 4))
```

*Verified output (executed at build, 0.00s):*

```text
largest feasible uniform floor = supply/total demand = 0.5789
```

### C13. Basket analysis (J.3)
- **Decision:** cross-merchandising and bundle candidates. **Users:** category and e-commerce teams.
- **Data:** basket-level transactions.
- **Method:** support, confidence, lift, leverage, conviction, Apriori, stratification, bundle QUBO.
- **Failure modes:** low-support noise, causal interpretation of lift, common causes.
- **Validation:** replicate rules on hold-out periods, then test placements.
- **Guardrail:** call rules associations, not effects.
- **Labs:** 601–650.

```python
print("lift with s(A)=0.2, s(B)=0.25, s(AB)=0.1:", 0.1 / (0.2 * 0.25))
```

*Verified output (executed at build, 0.00s):*

```text
lift with s(A)=0.2, s(B)=0.25, s(AB)=0.1: 2.0
```

### C14. Customer churn research (J.3)
- **Decision:** who to target with retention offers. **Users:** CRM teams.
- **Data:** transactions before the cut-off, outcome window after it, offer costs, uplift estimates.
- **Method:** churn definition, logistic model, calibration, Kaplan–Meier, expected value of intervention.
- **Failure modes:** leakage from the outcome window, a universal inactivity threshold, ignoring censoring, targeting
  on propensity rather than uplift.
- **Validation:** holdout groups for realised retention.
- **Guardrail:** probabilistic language, and no sensitive-attribute targeting.
- **Labs:** 651–700.

```python
print("target if p·s·V > C: p=0.3, s=0.25, V=8000, C=500 ->", 0.3 * 0.25 * 8000 > 500)
```

*Verified output (executed at build, 0.00s):*

```text
target if p·s·V > C: p=0.3, s=0.25, V=8000, C=500 -> True
```

### C15. Reverse logistics (J.4)
- **Decision:** return disposition, routing, expediting. **Users:** returns centres.
- **Data:** item value, condition at inspection, processing costs, value decay.
- **Method:** expected net recovery, state machine, reverse transportation LP, net-demand simulation.
- **Failure modes:** restocking uninspected items, ignoring decay, counting returns as stock early.
- **Validation:** realised recovery against expected.
- **Guardrail:** inspection gate before restock.
- **Labs:** 701–750.

```python
print("net recovery opened item V=8000 refurbish:", 0.95 * 0.7 * 8000 - 900, "| restock:", 0.6 * 0.95 * 8000 - 150)
```

*Verified output (executed at build, 0.00s):*

```text
net recovery opened item V=8000 refurbish: 4419.999999999999 | restock: 4410.0
```

### C16. Workforce scheduling (J.1)
- **Decision:** shifts and rosters. **Users:** store managers, HR.
- **Data:** forecast traffic, service rates, shift templates, availability, legal limits.
- **Method:** requirement rule or Erlang C, covering MILP, min–max fairness, weekly legal constraints.
- **Failure modes:** illegal shifts, unfair weekend loads, hidden understaffing.
- **Validation:** queue and wait metrics, and staff feedback.
- **Guardrail:** labour law is hard, and infeasibility means a headcount gap.
- **Labs:** 751–800.

```python
print("cashiers for 90 tx/h, μ=25, ρ=0.8:", int(np.ceil(90 / (25 * 0.8))))
```

*Verified output (executed at build, 0.00s):*

```text
cashiers for 90 tx/h, μ=25, ρ=0.8: 5
```

### C17. Retail energy optimization (J.1)
- **Decision:** HVAC and refrigeration schedules. **Users:** facilities and energy managers.
- **Data:** tariffs, weather, occupancy, calibrated thermal parameters, comfort and food-safety bands.
- **Method:** thermal state-space LP, demand-charge epigraph, infeasibility as a capacity gap.
- **Failure modes:** uncalibrated models, relaxing bands, direct equipment control without interlocks.
- **Validation:** metered consumption against model, and comfort complaints.
- **Guardrail:** bands are hard, and there is no direct control without an authorised integration.
- **Labs:** 801–850.

```python
print("steady state T* = 30 − 0.5·4/0.15 =", round(30 - 0.5 * 4 / 0.15, 2), "°C")
```

*Verified output (executed at build, 0.00s):*

```text
steady state T* = 30 − 0.5·4/0.15 = 16.67 °C
```

### C18. Omnichannel fulfillment (J.4)
- **Decision:** where each order line ships from, and how. **Users:** fulfilment operations, e-commerce engineering.
- **Data:** ATP by location (with observation time), costs, lead times, coverage, capacity.
- **Method:** eligibility filters, routing MILP with split penalty, idempotent reservations, evidence-gated lifecycle,
  sagas.
- **Failure modes:** stale stock, double reservations on retries, delivered without proof, orphaned reservations.
- **Validation:** failure-injection tests, and reconciliation jobs.
- **Guardrail:** explainable routing, and no destructive recovery without safeguards.
- **Labs:** 851–900.

```python
print("ATP = on hand 10 − reserved 3 − safety 2 =", 10 - 3 - 2)
```

*Verified output (executed at build, 0.00s):*

```text
ATP = on hand 10 − reserved 3 − safety 2 = 5
```

### C19. Product portfolio optimization (J.1/J.2)
- **Decision:** range rationalisation and supplier balance. **Users:** category directors.
- **Data:** contribution, complexity and inventory cost per SKU, transfer estimates, supplier mapping.
- **Method:** ABC–XYZ, keep/drop MILP, transfer sensitivity, supplier caps, joint inventory cost.
- **Failure modes:** a single transfer assumption, ignoring inventory cost of erratic SKUs.
- **Validation:** delisting tests on robust versus uncertain SKUs.
- **Guardrail:** separate robust decisions from assumption-driven ones.
- **Labs:** 901–950.

```python
print("keep if π(1−τ) > κ: π=900, τ=0.3, κ=500 ->", 900 * 0.7 > 500)
```

*Verified output (executed at build, 0.00s):*

```text
keep if π(1−τ) > κ: π=900, τ=0.3, κ=500 -> True
```

### C20. Consumer behaviour modelling (J.3)
- **Decision:** inputs to assortment, pricing and CRM (shares, WTP, heterogeneity). **Users:** insights and pricing teams.
- **Data:** purchase sequences, choice sets with attributes, segments.
- **Method:** Markov switching, conditional logit ML, Lorenz/Gini, segment models, bootstrap counterfactuals.
- **Failure modes:** IIA in counterfactuals, observational bias, pooled models hiding heterogeneity.
- **Validation:** holdout choice prediction, and experiments.
- **Guardrail:** counterfactuals are MODEL ESTIMATES, and segment pricing needs fairness review.
- **Labs:** 951–1000.

```python
P2 = np.array([[0.9, 0.1], [0.2, 0.8]]); print("stationary shares (closed form b/(a+b)):", round(0.2 / 0.3, 4), round(0.1 / 0.3, 4))
```

*Verified output (executed at build, 0.01s):*

```text
stationary shares (closed form b/(a+b)): 0.6667 0.3333
```


---

# Closing: Capstone, Assessment and References

## Capstone: a regional retailer's quarter
For a synthetic 12-store retailer with one DC:
(1) validate data and forecast demand with backtests, quantiles and reconciliation;
(2) set inventory policies per ABC–XYZ class and verify service by simulation;
(3) choose store assortments under shelf constraints and quantify walk-away demand;
(4) allocate scarce stock with floors and balance channels with substitution;
(5) price and plan promotions with guardrails, net incrementality and an A/B design;
(6) route omnichannel orders with reservations and sagas, and plan delivery routes;
(7) roster staff within legal limits and schedule HVAC and refrigeration within bands;
(8) segment customers, value them with CLV, and target retention through a decision gate;
(9) run a QUBO benchmark of a bundle or site-selection subproblem against exact enumeration.
Every number carries its label, every optimisation its status and binding constraints, and every recommendation its
approver.

## Self-assessment
1. Why is EOQ robust to errors in Q? Quantify it.
2. Derive the safety stock under demand and lead-time uncertainty and state the assumptions.
3. Why can a 98% fill rate need less stock than a 98% cycle-service level?
4. When is revenue-ordered assortment optimal, and when does it fail?
5. Why is MAPE unsuitable for many retail SKUs?
6. How does confounding bias a naive elasticity estimate?
7. What makes a promotion's lift *incremental*?
8. Why must test interactions never inform the recommender's similarity matrix?
9. What does a positive lift fail to prove?
10. Why is a reservation transfer done reserve-first, release-second?

## References
- Harris, F.W. (1913). How many parts to make at once. *Factory* (EOQ). Silver, E.A., Pyke, D.F., Thomas, D.J. (2017).
  *Inventory and Production Management in Supply Chains*, 4th ed. (policies, safety stock, fill rate, loss function).
- Axsäter, S. (2015). *Inventory Control*, 3rd ed. (multi-echelon). Eppen, G.D. (1979). Effects of centralization on
  expected costs in a multi-location newsboy problem. *Management Science* 25 (risk pooling).
- Talluri, K., van Ryzin, G. (2004). Revenue management under a general discrete choice model of consumer behavior.
  *Management Science* 50 (revenue-ordered assortments). Train, K. (2009). *Discrete Choice Methods with Simulation*.
- Hyndman, R.J., Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*, 3rd ed. (ETS, MASE, reconciliation).
  Hyndman, R.J., Koehler, A.B. (2006). Another look at measures of forecast accuracy. *IJF* 22.
- Croston, J.D. (1972); Syntetos, A.A., Boylan, J.E. (2005); Teunter, R., Syntetos, A., Babai, Z. (2011) (intermittent demand).
- Wickramasuriya, S.L., Athanasopoulos, G., Hyndman, R.J. (2019). Optimal forecast reconciliation (MinT). *JASA* 114.
- Agrawal, R., Srikant, R. (1994). Fast algorithms for mining association rules (Apriori).
- Fader, P.S., Hardie, B.G.S. (2009). Probability models for customer-base analysis; Kaplan, E.L., Meier, P. (1958).
- Huff, D.L. (1964). Defining and estimating a trading area. *Journal of Marketing* 28; Hakimi, S.L. (1964) (p-median);
  Church, R., ReVelle, C. (1974) (maximal covering). Clarke, G., Wright, J.W. (1964) (savings).
- Ahuja, R.K., Magnanti, T.L., Orlin, J.B. (1993). *Network Flows*.
- Phillips, R.L. (2021). *Pricing and Revenue Optimization*, 2nd ed. Angrist, J.D., Pischke, J.-S. (2009). *Mostly
  Harmless Econometrics* (identification, DiD). Kohavi, R., Tang, D., Xu, Y. (2020). *Trustworthy Online Controlled Experiments*.
- Garcia-Molina, H., Salem, K. (1987). Sagas. *ACM SIGMOD*.
- Lucas, A. (2014). Ising formulations of many NP problems. *Frontiers in Physics* 2:5.

*End of ZQL-36 master course. Continue with the 1,000-lab workbook.*
