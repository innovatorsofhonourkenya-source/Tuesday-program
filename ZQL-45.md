# ZQL-45 — Environment & Climate Intelligence and Optimization
## Climate Data and Scenarios, Energy Transition, Carbon, Conservation, Water and Circular Logistics on One Scientific Foundation

> **Module:** ZQL-45 | **Level:** Advanced. Prerequisites: ZQL-04 (optimisation) and ZQL-06 (linear programming and
> graphs). ZQL-41 to ZQL-44 help: ZQL-44 introduced the honest status contract and audit ledger that are reused here.
> **Built:** 2026-12-02 | **Executed examples in this document:** 84. Every output below is real and was
> produced when the course was built.
> **SDK:** `quflow_environment` 0.2.0 (`quflow-environment/`), built on NumPy, SciPy/HiGHS and NetworkX.
> **Companion workbook:** [`Docs/labs/ZQL-45.md`](../labs/ZQL-45.md), with 1,000 executed labs.
> **Specification:** [`quflow-environment/docs/SPECIFICATION.md`](../../quflow-environment/docs/SPECIFICATION.md)

---

## How to read this course

Every chapter follows the same five steps:

1. **The environmental problem in plain terms.**
2. **The science and the mathematics:** every formula, with its units, assumptions and limits.
3. **Worked examples**, executed against the SDK, with their real output.
4. **Failure modes and guardrails:** what the SDK refuses, and why.
5. **A pointer to the labs** that rebuild the component from scratch.

Run the examples from the repository root with `sys.path[:0] = ["quflow-environment"]`.

**All data is synthetic.** The following are invented:

- the 7 × 6 demonstration grid;
- the three climate models MODEL-A, MODEL-B and MODEL-C;
- the energy system;
- the carbon projects;
- the landscape and its species;
- the demonstration basin;
- the waste network.

Values marked "(illustrative)" are placeholders. No number here describes a real region, model, project, species
or utility. Where a chapter says "the models agree" or "the reservoir fails", it means these invented models and this
invented reservoir. The point is the method and the checks, not the numbers.

### Contents

| Part | Chapters | Prompt sections | Labs (use case) |
|---|---|---|---|
| 0 | Mission, boundaries, evidence categories, principles | §1, §17, §22, §26 | — |
| 1 | 1 Units, calendars, metadata and evidence categories · 2 Ontology, provenance and reproducible workflows · 3 The shared optimisation engine | §3, §10, §16 | 1–3 |
| 2 | 4 Climate data and quality control · 5 Bias correction, downscaling and ensembles · 6 Indicators, scenarios and climate risk | §4 | 4–6 |
| 3 | 7 Costs, demand and dispatch · 8 Capacity expansion and transition pathways | §5 | 7–8 |
| 4 | 9 Greenhouse-gas inventories · 10 Carbon projects, MRV and the credit lifecycle | §6 | 9–10 |
| 5 | 11 Species distributions and spatial prioritisation · 12 Connectivity, patrols and restoration | §7 | 11–12 |
| 6 | 13 Hydrology, extremes and reservoirs · 14 Allocation, networks and water quality | §8 | 13–14 |
| 7 | 15 Material flows and collection · 16 Recovery networks, symbiosis and life-cycle assessment | §9 | 15–16 |
| 8 | 17 Cross-domain coordination · 18 Governed AI and quantum research | §10–12, §18 | 17–18 |
| 9 | 19 Scientific guardrails and data integrity · 20 The platform, the failure catalogue and the reference projects | §13–15, §19–25 | 19–20 |

---

## 0.1 What environmental decisions actually look like

Environmental decisions are made by many organisations, each with its own data, models, rules and obligations:

- A water utility decides how much to release from a reservoir this month, knowing that the environmental flow is a
  legal obligation and that next year might be drier.
- An energy planner decides how much solar, wind, storage and firm capacity to build by 2045, under an emissions cap
  and a budget.
- A carbon project developer estimates how many tonnes a reforestation project might remove. Only an accredited
  verifier can say how many it did remove, and only a registry can issue credits.
- A conservation agency decides which land to protect so that every species reaches its target area at the lowest
  cost. Community land is included only with consent.
- A municipality decides how often to collect bins and which recycling facilities to use.

None of these is a single calculation. Each depends on **data with a known origin**, **a model with known limits**,
**a scenario that is not a prediction** and **rules that cannot be traded away**.

## 0.2 The six modules and the shared foundation

| Module | Question it answers | Typical method |
|---|---|---|
| A Climate | What does the climate look like now, and how might it change under each scenario? | QC → regridding → bias correction → change signals → ensembles → indicators → risk |
| B Energy | Which mix of generation and storage meets demand reliably, within cost and emissions limits? | LCOE, merit order, capacity-expansion LP, unit-commitment MILP |
| C Carbon | How much is emitted, and how much might a project reduce, before and after verification? | inventories with GWP sets, quantification, MRV evidence, credit ledger |
| D Conservation | Which land meets biodiversity targets at least cost, connected and with consent? | SDM, minimum-set MILP, least-cost corridors, scheduling |
| E Water | How much water is there, who gets it, and can the network deliver it at pressure? | rainfall–runoff, extremes, reservoir simulation, allocation LP, hydraulics |
| F Logistics | Where do materials go, what is recovered, and at what cost and emissions? | material ledger, VRPTW, facility MILP, Pareto front, matrix LCA |

All six share one set of units, one metadata envelope, 12 evidence categories, one ontology, one optimisation contract,
one audit ledger and one platform. The rest of the course builds them in that order.

```python
import sys
sys.path[:0] = ["quflow-environment"]
import quflow_environment as qe
print("SDK", qe.__version__)
for name, role in qe.MODULES.items():
    print(f"  {name:<20} {role}")
```

*Verified output (executed at build, 3.58s):*

```text
SDK 0.2.0
  climate              Module A (§4)
  energy               Module B (§5)
  carbon               Module C (§6)
  conservation         Module D (§7)
  water                Module E (§8)
  logistics            Module F (§9)
  optimisation         shared optimisation engine (§10)
  scenarios            scenario manager
  ml                   AI layer (§11)
  quantum              quantum research (§12)
  platform             REST API (§13.3)
  client               SDK client (§13.2)
  cli                  CLI (§13.4)
  studio               Studio IA (§14)
  integrations         standards and connectors (§16–17)
  coordination         cross-domain (§18)
  architecture         §2.7, §15, §19, §23–25
  reference_projects   §20
  failure_tests        §21
  guardrails           §22
```

## 0.3 Twelve evidence categories, never silently mixed

The most important idea in this course is that **every number has a kind**. An observed temperature, a reanalysis
temperature, a modelled temperature and a bias-corrected projected temperature are four different things, even when
the units match. The same holds for an estimated carbon reduction, a proponent-reported reduction and an
independently verified reduction.

The SDK records one of 12 categories on every dataset, and refuses to combine categories unless the caller states
that the combination is deliberate:

```python
from quflow_environment.core.scientific import CATEGORIES, check_compatible
from quflow_environment.climate import dataset
from quflow_environment.exceptions import ScientificIntegrityError
print(len(CATEGORIES), "categories:", ", ".join(CATEGORIES))
obs = dataset("OBSERVED", "tas")
mod = dataset("MODELLED", "tas", "MODEL-A", "historical")
try:
    check_compatible(obs, mod)
except ScientificIntegrityError as e:
    print("refused:", e)
check_compatible(obs, mod, allow=("category", "scenario"))
print("allowed when the comparison is deliberate (for example, evaluating a model against observations)")
```

*Verified output (executed at build, 0.06s):*

```text
12 categories: OBSERVED, ESTIMATED, REANALYSIS, MODELLED, FORECAST, DOWNSCALED, BIAS_CORRECTED, SIMULATED, SATELLITE_DERIVED, LABORATORY_MEASURED, INDEPENDENTLY_VERIFIED, PROPONENT_REPORTED
refused: scenarios differ (None vs historical); evidence categories differ (OBSERVED vs MODELLED); never mix silently
allowed when the comparison is deliberate (for example, evaluating a model against observations)
```

The first call fails for two reasons: the categories differ (OBSERVED vs MODELLED), and the model run carries the
scenario label "historical" while observations carry none. The second call passes because the caller names both
differences. Evaluating a model against observations is exactly such a deliberate comparison.

## 0.4 What the platform will not do

§22 lists claims and actions that QUFlow must never make. The guardrails are code, not promises:

```python
from quflow_environment.guardrails import carbon_claim, water_claim, biodiversity_claim
from quflow_environment.exceptions import GuardrailViolation
for fn, args in [(carbon_claim, ("ESTIMATED", "VERIFIED")), (carbon_claim, ("ISSUED", "RETIRED")),
                 (biodiversity_claim, ("suitability", "presence")), (water_claim, ("certify_safe",)),
                 (water_claim, ("reduce_environmental_flow",))]:
    try:
        fn(*args)
    except GuardrailViolation as e:
        print("refused:", e)
print(carbon_claim("VERIFIED", "VERIFIED"))
```

*Verified output (executed at build, 0.00s):*

```text
refused: §22.2: estimated reductions are not verified reductions
refused: §22.2: issued credits are not retired credits
refused: §22.3: modelled habitat suitability is not confirmed species presence
refused: §22.4: modelled or sensor water quality is not official water-safety certification
refused: §22.4: statutory allocations and environmental flows are set by the water authority, not overridden by QUFlow
{'claim': 'VERIFIED', 'supported_by': 'VERIFIED', 'ok': True}
```

Each refusal names the confusion it prevents. An estimate is not a verified reduction. An issued credit is not a
retired one. A suitability map is not a sighting. A model is not a water-safety certificate. The last line shows that
a claim matching its evidence passes.

## 0.5 Five principles used in every chapter

1. **Science first.** Units, calendars, grids and scenarios are checked before any arithmetic. Combining two
   incompatible things is refused, not converted silently.
2. **Uncertainty is part of the answer.** Projections are reported with the ensemble spread and the share of grid
   cells where models agree. A single-model figure is labelled as such.
3. **Hard rules stay hard.** Environmental flows, water licences, community consent, capacity limits and verified
   quantities are constraints, never penalties. When they conflict, the answer is INFEASIBLE, with the conflicting
   rules named.
4. **Honest status.** OPTIMAL and INFEASIBLE need a proof. A heuristic reports FEASIBLE, and unmet demand reports
   PARTIAL.
5. **Integrate, don't replace.** CMIP, CORDEX, PyPSA, TIMES, EPANET, SWAT, openLCA and the carbon registries already
   exist and are validated. The SDK shows each method in a small transparent form, and marks the production path as
   INTEGRATE.

## 0.6 Differentiation without overclaiming (§18)

QUFlow is not the first environmental intelligence platform. Copernicus, ESGF, the IEA models, PyPSA, the Verra and
Gold Standard registries, GBIF, WDPA, AQUASTAT, HydroSHEDS, EPANET and openLCA are established, and many are
excellent. The opportunity examined in this course is narrower:

- one data foundation with evidence categories and licences that are enforced;
- one optimisation engine whose status is honest;
- cross-domain links, such as climate → water → agriculture and carbon ↔ conservation;
- provenance and reproducibility by default.

The competitor matrix in Part 9 is a research instrument whose cells start as "to verify". It is not a set of findings.

## 0.7 The recommended first implementation (§26)

The prompt recommends starting with **Climate + Water** on a shared foundation, and this course follows that thread:

- Chapters 4–6 build the climate chain.
- Chapters 13–14 build the water chain.
- Chapter 17 connects them: a drier, warmer scenario is pushed through a rainfall–runoff model into a reservoir, and
  the change in supply reliability is reported.
- Reference project 5 (water basin) and reference project 8 (integrated scenario) in Chapter 20 repeat the workflow
  end to end.

## 0.8 How the labs map to the course

Each chapter ends with the use case whose 50 labs (5 templates × 10 data variants) rebuild its components. The first
template of each use case derives something from first principles and checks it against the SDK, for example:

- the cos-latitude area weight;
- the delta bias correction;
- the capital recovery factor;
- the GWP conversion;
- the minimum-set integer programme;
- the bucket model;
- Hazen–Williams head loss;
- the matrix LCA.


---

# Part 1 — The shared scientific foundation (§3, §10, §16)

## Chapter 1 — Units, calendars, metadata and evidence categories

### 1.1 Why units come first

Climate model output stores precipitation as a **mass flux**, kg m⁻² s⁻¹. Station records store it as **mm per day**.
One kilogram of water spread over one square metre is one millimetre deep, so:

  1 kg m⁻² s⁻¹ = 1 mm s⁻¹ = 86,400 mm day⁻¹

If you forget the factor, every model looks about 86,000 times too dry, or (if you divide instead of multiply) absurdly
wet. Temperature conversions are **affine**, not just scaled: T(K) = T(°C) + 273.15. A conversion table that only
multiplies cannot express that. The SDK's unit system knows each unit's **dimension** and refuses to convert across
dimensions:

```python
from quflow_environment.core.units import convert_units, dimension
from quflow_environment.exceptions import ValidationError
print("1 kg m-2 s-1 =", convert_units(1.0, "kg m-2 s-1", "mm/day"), "mm/day")
print("25 degC =", round(convert_units(25.0, "degC", "K"), 2), "K;  98.6 degF =", round(convert_units(98.6, "degF", "degC"), 2), "degC")
print("2 m3/s =", round(convert_units(2.0, "m3/s", "megalitre/day"), 3), "megalitre/day")
for u in ("mm/day", "m3/s", "tCO2e", "MWh", "K"):
    print(f"  {u:<8} dimension = {dimension(u)}")
try:
    convert_units(1.0, "m3/s", "mm/day")
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
1 kg m-2 s-1 = 86400.0 mm/day
25 degC = 298.15 K;  98.6 degF = 37.0 degC
2 m3/s = 172.8 megalitre/day
  mm/day   dimension = depth_rate
  m3/s     dimension = flow
  tCO2e    dimension = co2e
  MWh      dimension = energy
  K        dimension = temperature
refused: cannot convert flow (m3/s) to depth_rate (mm/day)
```

The last conversion is refused.

Units are case-insensitive, so the SDK never uses "ML" for megalitre: in lower case it would collide with "ml"
(millilitre), a factor of 10⁹ apart. Write "megalitre/day". An early version of the unit table used "ml/day" for
megalitres per day while "ml" in the volume table meant millilitres; the course build caught it, and a regression test
now guards it. A flow (m³ s⁻¹) becomes a depth rate (mm day⁻¹) only when you divide by a **catchment
area**. That is a modelling decision, not a unit conversion, so the caller must make it explicitly. Chapter 13 does it
for the demonstration basin, and `water.check_flow_units` checks the result for plausibility.

### 1.2 Calendars: why "one year" is not one number

Climate models use simplified calendars:

- **noleap** (365_day): every year has 365 days.
- **360_day**: twelve 30-day months.
- **standard** (Gregorian): leap years as usual.

Averaging a 360-day model with a standard-calendar observation series, day by day, misaligns the seasons by up to
five days per year and mixes different annual totals. The SDK counts days per calendar and refuses to combine fields
with different calendars:

```python
from quflow_environment.core.scientific import day_count
for cal in ("standard", "noleap", "360_day", "all_leap"):
    print(f"  {cal:<9} 2024-01-01 → 2025-01-01: {day_count(cal, '2024-01-01', '2025-01-01')} days;"
          f"  2024-02-01 → 2024-03-01: {day_count(cal, '2024-02-01', '2024-03-01')} days")
from quflow_environment.climate import MODELS, dataset
print("model calendars:", {m: dataset("MODELLED", "tas", m, "historical").calendar for m in MODELS})
```

*Verified output (executed at build, 0.06s):*

```text
  standard  2024-01-01 → 2025-01-01: 366 days;  2024-02-01 → 2024-03-01: 29 days
  noleap    2024-01-01 → 2025-01-01: 365 days;  2024-02-01 → 2024-03-01: 28 days
  360_day   2024-01-01 → 2025-01-01: 360 days;  2024-02-01 → 2024-03-01: 30 days
  all_leap  2024-01-01 → 2025-01-01: 366 days;  2024-02-01 → 2024-03-01: 29 days
model calendars: {'MODEL-A': 'standard', 'MODEL-B': 'noleap', 'MODEL-C': '360_day'}
```

The three synthetic models deliberately use three different calendars, so the course meets this problem early.
Monthly means sidestep it: a monthly mean is comparable across calendars as long as each month is averaged within its
own calendar. That is why the climate chapters work at monthly resolution.

### 1.3 Dataset metadata: 24 fields

§3.8 lists the metadata every dataset must carry. `DatasetMetadata` holds them in 24 fields (the §3.8 items plus a
provenance record and a sensitive-location flag), and `validate()` reports what is missing. Some rules depend on the category: modelled data needs a model version and a scenario, and transformed data
needs a processing history.

```python
from quflow_environment.core.scientific import DatasetMetadata
import dataclasses
print(len(dataclasses.fields(DatasetMetadata)), "fields:", ", ".join(f.name for f in dataclasses.fields(DatasetMetadata)))
m = DatasetMetadata("ds-1", "projected rainfall", "a research centre (illustrative)", "a GCM archive (illustrative)", "MODELLED",
                    {"pr": "precipitation_flux"}, {"pr": "kg m-2 s-1"}, "100 km", "monthly")
for issue in m.validate():
    print("  issue:", issue)
```

*Verified output (executed at build, 0.00s):*

```text
24 fields: dataset_id, name, source_organisation, original_source, category, variables, units, spatial_resolution, temporal_resolution, crs, collection_time, publication_time, quality_flags, processing_history, model_version, scenario, ensemble_member, methodology, licence, data_rights, uncertainty, validation_status, provenance, sensitive
  issue: missing methodology
  issue: missing licence
  issue: missing uncertainty
  issue: MODELLED data without a model version
  issue: MODELLED data without a scenario (use 'historical' for historical runs)
```

Five issues appear:

- three missing descriptive fields: methodology, licence and uncertainty;
- two category-specific rules: MODELLED data without a model version, and MODELLED data without a scenario.

A dataset with these gaps can still be stored. It cannot be cited in a report until the gaps are closed, which is the
job of the data-integrity guardrail in Chapter 19.

### 1.4 Licences are checked before use

A dataset licensed CC-BY-NC may be used for research but not for a commercial product. `permits(use)` answers the
question and `require(use)` raises `LicenceError`. The API's export endpoint calls `require` before returning data
(Chapter 20).

```python
from quflow_environment.core.scientific import LICENCE_USES
from quflow_environment.exceptions import LicenceError
for lic, uses in LICENCE_USES.items():
    print(f"  {lic:<22} {sorted(uses)}")
nc = DatasetMetadata("ds-2", "occurrences", "an NGO (illustrative)", "field survey", "OBSERVED", {"n": "count"}, {"n": "unit"}, "point", "event",
                     licence="CC-BY-NC-4.0", methodology="transects", uncertainty="detection probability < 1")
print("research permitted:", nc.permits("research"), "| commercial permitted:", nc.permits("commercial"))
try:
    nc.require("commercial")
except LicenceError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  CC-BY-4.0              ['commercial', 'redistribution', 'research']
  CC-BY-NC-4.0           ['redistribution', 'research']
  Copernicus             ['commercial', 'redistribution', 'research']
  proprietary-internal   ['commercial', 'research']
  restricted-sensitive   ['research']
research permitted: True | commercial permitted: False
refused: ds-2: licence 'CC-BY-NC-4.0' does not permit 'commercial'
```

The mapping in `LICENCE_USES` is illustrative. A deployment loads each dataset's actual terms. The rule it shows,
"check before use, never after", is the part that carries over.

### 1.5 Gridded fields and area weighting

A regular latitude–longitude grid has cells of equal angular size but unequal **area**. A cell at latitude φ has
area proportional to cos φ. A regional mean that weights every cell equally over-counts the cells nearer the poles.
The correct regional mean is

  x̄ = Σᵢ wᵢ xᵢ / Σᵢ wᵢ,  wᵢ = cos φᵢ

summed over cells that are not missing. `GridField.area_weights()` and `regional_mean()` implement exactly this:

```python
import numpy as np
from quflow_environment.climate import dataset
obs = dataset("OBSERVED", "tas")
print("grid:", len(obs.lat), "lat ×", len(obs.lon), "lon; lat", obs.lat[0], "…", obs.lat[-1], "| months:", obs.values.shape[0], "| calendar:", obs.calendar)
w = obs.area_weights()
print("weights per latitude row:", np.round(w[:, 0] * len(obs.lon), 4))
first = obs.values[0]
naive = first.mean()
weighted = obs.regional_mean()[0]
by_hand = (first * np.cos(np.radians(obs.lat))[:, None]).sum() / (np.cos(np.radians(obs.lat)).sum() * len(obs.lon))
print(f"month 1: naive mean {naive:.4f} K, area-weighted {weighted:.4f} K, by hand {by_hand:.4f} K")
assert abs(weighted - by_hand) < 1e-9
```

*Verified output (executed at build, 0.05s):*

```text
grid: 7 lat × 6 lon; lat -4.5 … 4.5 | months: 360 | calendar: standard
weights per latitude row: [0.1426 0.1429 0.143  0.1431 0.143  0.1429 0.1426]
month 1: naive mean 298.6940 K, area-weighted 298.6927 K, by hand 298.6927 K
```

The weights are nearly equal because the demonstration grid spans only a few degrees either side of the equator, where
cos φ is close to 1. Near the poles the difference becomes large. The hand calculation agrees with the SDK to within
1e-9.

**Labs:** Use case 1 (labs 1–50) rebuilds unit conversion, calendars, metadata validation, licence checks and area
weighting.

## Chapter 2 — Ontology, provenance and reproducible workflows

### 2.1 One graph, not six databases

§3 asks for one data foundation across all six modules. The ontology has 149 entity kinds in seven domains plus shared
kinds, and 14 typed relations. Each relation states which kinds may appear at each end. `EnvGraph.link` refuses a
relation that makes no sense, such as a species supplying water.

```python
from quflow_environment.ontology import KINDS, RELATIONS, EnvGraph, make_entity
from quflow_environment.exceptions import ValidationError
print({d: len(k) for d, k in KINDS.items()}, "total", sum(len(k) for k in KINDS.values()), "| relations:", len(RELATIONS))
g = EnvGraph()
for kind, eid in [("RIVER_BASIN", "basin"), ("RESERVOIR", "dam"), ("IRRIGATION_SYSTEM", "scheme"), ("WETLAND", "swamp"),
                  ("SPECIES", "crane"), ("CLIMATE_HAZARD", "drought"), ("COMMUNITY", "village")]:
    g.add(make_entity(kind, eid, "t1", "basin authority (illustrative)", "data office"))
g.link("dam", "LOCATED_IN", "basin"); g.link("dam", "SUPPLIES", "scheme"); g.link("swamp", "HABITAT_OF", "crane")
g.link("swamp", "LOCATED_IN", "basin"); g.link("dam", "EXPOSED_TO", "drought"); g.link("scheme", "DEPENDS_ON", "dam")
try:
    g.link("crane", "SUPPLIES", "scheme")
except ValidationError as e:
    print("refused:", e)
print("cross-domain links:", g.cross_domain_links())
print("impact of the drought hazard:", g.impact("drought"))
```

*Verified output (executed at build, 0.01s):*

```text
{'geography': 27, 'climate': 21, 'energy': 21, 'carbon': 25, 'conservation': 16, 'water': 19, 'logistics': 17, 'shared': 3} total 149 | relations: 14
refused: SPECIES cannot be the source of SUPPLIES (allowed: ('WATER_SOURCE', 'RESERVOIR', 'BOREHOLE', 'WELL', 'DAM', 'TREATMENT_FACILITY', 'GENERATION_FACILITY', 'SOLAR_INSTALLATION', 'WIND_INSTALLATION', 'HYDROPOWER_FACILITY', 'GEOTHERMAL_FACILITY', 'THERMAL_PLANT', 'STORAGE_FACILITY', 'BATTERY', 'RECYCLING_FACILITY', 'RECOVERY_FACILITY'))
cross-domain links: [('dam', 'EXPOSED_TO', 'drought', 'geography', 'climate'), ('dam', 'SUPPLIES', 'scheme', 'geography', 'water'), ('scheme', 'DEPENDS_ON', 'dam', 'water', 'geography'), ('swamp', 'HABITAT_OF', 'crane', 'geography', 'conservation')]
impact of the drought hazard: {'geography': ['dam'], 'water': ['scheme']}
```

Cross-domain links are the ones that connect different domains. Here a reservoir (a geography kind) is exposed to a
climate hazard and supplies an irrigation scheme (a water kind), and a wetland is the habitat of a species
(conservation). `LOCATED_IN` links are excluded because almost everything is located somewhere, and they would swamp the list.

The **impact** query follows the direction in which effects travel: from a hazard to whatever is exposed to it, from a
supplier to what it supplies, and from a dependency to what depends on it. Here it runs from the drought to the
reservoir and on to the irrigation scheme. An early version did not follow `EXPOSED_TO` links, so a hazard reached
nothing; writing this example exposed the gap, and a regression test now covers it. This is the question an analyst asks first: if this
hazard occurs, what is affected?

### 2.2 Provenance: every derived product links its parent

When a dataset is transformed (regridded, bias-corrected, downscaled), the result is a new dataset. `derive()` appends
the processing step, links the parent, resets the validation status to UNVALIDATED and can change the category:

```python
from quflow_environment.climate import bias_correct_delta
mh = dataset("MODELLED", "tas", "MODEL-A", "historical")
fut = dataset("MODELLED", "tas", "MODEL-A", "ssp245", (2041, 2070))
bc = bias_correct_delta(mh, obs, fut)
print("category:", fut.meta.category, "→", bc.meta.category)
print("processing history:", bc.meta.processing_history)
print("provenance:", {k: v for k, v in bc.meta.provenance.items() if k != "at"})
print("validation status:", bc.meta.validation_status)
```

*Verified output (executed at build, 0.04s):*

```text
category: MODELLED → BIAS_CORRECTED
processing history: ['additive monthly mean bias correction against observed:obs:historical:tas:1991-2020']
provenance: {'parent': 'modelled:MODEL-A:ssp245:tas:2041-2070', 'step': 'additive monthly mean bias correction against observed:obs:historical:tas:1991-2020'}
validation status: UNVALIDATED
```

A bias-corrected projection is BIAS_CORRECTED, not MODELLED. A report that cites it must say so, and the provenance
record tells the reader where it came from.

### 2.3 Reproducible workflows

A scientific workflow is a directed acyclic graph of steps: retrieval → quality control → regridding → bias
correction → indicators → report. Each run records a **fingerprint** of every step's inputs, parameters and outputs.
The fingerprint is a hash of a canonical JSON form, so 1 and 1.0 hash the same. Two runs with the same inputs give the
same run fingerprint, and a changed parameter shows exactly which steps changed.

```python
from quflow_environment.climate import Step, Workflow
import numpy as np
def retrieve(i, p):
    return dataset("OBSERVED", "tas").regional_mean().tolist()
def indicator(i, p):
    return round(float(np.mean(np.array(i["retrieve"]) > 273.15 + p["threshold_c"])), 6)
w = Workflow("hot-month share", [Step("retrieve", "retrieval", retrieve), Step("hot", "indicators", indicator, ["retrieve"], {"threshold_c": 25.0})])
r1, r2 = w.run({}), w.run({})
print("same inputs → same fingerprint:", r1["run_fingerprint"] == r2["run_fingerprint"], r1["run_fingerprint"][:16])
print("hot-month share:", r1["results"]["hot"])
w2 = Workflow("hot-month share", [Step("retrieve", "retrieval", retrieve), Step("hot", "indicators", indicator, ["retrieve"], {"threshold_c": 26.0})])
r3 = w2.run({})
print("threshold 26 °C → share", r3["results"]["hot"], "| steps whose output changed:", w.diff(r1, r3))
```

*Verified output (executed at build, 0.11s):*

```text
same inputs → same fingerprint: True 5e2e1540fa27ff09
hot-month share: 0.508333
threshold 26 °C → share 0.175 | steps whose output changed: ['hot']
```

### 2.4 The audit ledger

Every API call, CLI command and failure-catalogue case is recorded in a hash-chained ledger. Each event includes the
hash of the previous one, so editing any past event breaks the chain at that point:

```python
from quflow_environment.audit import AuditLedger
L = AuditLedger()
L.record("analyst", "dataset.registered", "ds-1"); L.record("analyst", "workflow.run", "wf-1"); L.record("reviewer", "report.approved", "rp-1")
print("valid:", L.verify())
L.events[1].details["edited"] = True
print("after editing event 1:", L.verify())
```

*Verified output (executed at build, 0.00s):*

```text
valid: (True, None)
after editing event 1: (False, 1)
```

**Labs:** Use case 2 (labs 51–100) builds typed graphs, impact queries, provenance chains, workflow fingerprints and
tamper detection.

## Chapter 3 — The shared optimisation engine

### 3.1 One engine, one contract

Every module formulates its decisions as linear or mixed-integer programmes and solves them with the same `Model`,
which wraps HiGHS:

- energy capacity expansion;
- conservation prioritisation;
- water allocation;
- the facility network.

Every constraint is **named** and **typed**. The types are legal, safety, physical, contract, capacity and policy. The
first five are hard; policy constraints may be soft. Every result carries an honest status:

| Status | Meaning | Proof required |
|---|---|---|
| OPTIMAL | best possible solution | solver certificate or exact method |
| FEASIBLE | a valid solution, not proven best | — |
| INFEASIBLE | no solution exists | certificate, with an irreducible infeasible subset (IIS) |
| PARTIAL | solved, but some demand is unmet | — |
| TIME_LIMIT | stopped early | gap reported |
| UNBOUNDED / SOLVER_FAILURE | modelling or solver error | — |

### 3.2 A small allocation, solved and explained

Two water users share 100 units. The environmental flow needs 30, and it is a **legal** constraint. Irrigation earns
2 per unit and the town earns 5 per unit, but the town's licence caps it at 40.

```python
from quflow_environment.optimisation import Model
M = Model("toy allocation")
irr, town, env = M.var("irrigation", 0, 100), M.var("town", 0, 40), M.var("env_flow", 0, 100)
M.add("available", {irr: 1, town: 1, env: 1}, "<=", 100, "physical")
M.add("environmental_flow", {env: 1}, ">=", 30, "legal")
M.objective({irr: -2, town: -5})          # maximise value = minimise its negative
r = M.solve()
print(r.status.value, {k: round(v, 3) for k, v in r.solution.items()}, "objective", r.objective_value)
c = r.contract()
print("contract items:", len(c), "| hard constraints:", c["hard_constraints"])
```

*Verified output (executed at build, 0.03s):*

```text
OPTIMAL {'irrigation': 30.0, 'town': 40.0, 'env_flow': 30.0} objective -260.0
contract items: 20 | hard constraints: ['available', 'environmental_flow']
```

The solver gives the town its full licence (40) first, because its water is worth more, then gives irrigation the 30
units left after the environmental flow. The contract records which constraints were hard.

### 3.3 Infeasibility with an explanation

If the environmental flow rises to 70 while the town is guaranteed 40, no allocation exists. The answer must be
INFEASIBLE with the conflicting rules named, never a quiet reduction of the environmental flow:

```python
M2 = Model("conflict")
town2, env2 = M2.var("town", 0, 40), M2.var("env_flow", 0, 100)
M2.add("available", {town2: 1, env2: 1}, "<=", 100, "physical")
M2.add("environmental_flow", {env2: 1}, ">=", 70, "legal")
M2.add("town_minimum", {town2: 1}, ">=", 40, "contract")
M2.objective({town2: -5})
r2 = M2.solve()
print(r2.status.value, "| proof:", r2.explanation["proof"])
from quflow_environment.optimisation import explain_infeasible
why = explain_infeasible(M2)
print("conflicting constraints:", [(c["constraint"], c["kind"]) for c in why["iis"]])
print(why["explanation"])
```

*Verified output (executed at build, 0.03s):*

```text
INFEASIBLE | proof: HiGHS infeasibility certificate
conflicting constraints: [('available', 'physical'), ('environmental_flow', 'legal'), ('town_minimum', 'contract')]
these constraints cannot all hold; removing any one of them restores feasibility. Hard constraints (legal, safety, physical, contract, capacity) are never relaxed by the SDK.
```

The IIS lists exactly the three constraints that cannot all hold. Removing any one of them restores feasibility, and
choosing which one is a decision for the water authority, not for the optimiser.

### 3.4 The environmental decision contract (§10.3)

An environmental optimisation must state more than a generic one: its geographic boundary, time horizon, data sources,
environmental, social and economic indicators, uncertainty treatment and sensitivity. `environmental_contract` refuses a
result that omits a group:

```python
from quflow_environment.optimisation.contract import ENV_CONTRACT_ITEMS, environmental_contract
from quflow_environment.exceptions import ScientificIntegrityError
print(len(ENV_CONTRACT_ITEMS), "items")
ec = environmental_contract(r, "demo basin (synthetic)", "one season", ["synthetic inflow"], {"env_flow_units": 30}, {"town_supply_units": 40},
                            {"value": -r.objective_value}, "deterministic; inflow uncertainty not modelled", {"town_value": "binding licence"})
print({k: ec[k] for k in ("status", "geographic_boundary", "environmental_indicators", "social_indicators", "uncertainty")})
try:
    environmental_contract(r, "basin", "season", [], {}, {}, {}, "none", {})
except ScientificIntegrityError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
21 items
{'status': 'OPTIMAL', 'geographic_boundary': 'demo basin (synthetic)', 'environmental_indicators': {'env_flow_units': 30}, 'social_indicators': {'town_supply_units': 40}, 'uncertainty': 'deterministic; inflow uncertainty not modelled'}
refused: an environmental optimisation must declare its data sources
```

**Labs:** Use case 3 (labs 101–150) builds LPs and MILPs from scratch, reads IIS explanations, and completes
environmental contracts.


---

# Part 2 — Module A: climate modelling and climate-risk intelligence (§4)

## Chapter 4 — Climate data and quality control

### 4.1 Kinds of climate data

| Kind | What it is | Typical source | Category in the SDK |
|---|---|---|---|
| Station observations | measured at a point | national meteorological services | OBSERVED |
| Gridded observations | stations interpolated to a grid | research centres | OBSERVED (interpolation adds uncertainty where stations are sparse) |
| Reanalysis | a weather model constrained by past observations | ERA5 (Copernicus) | REANALYSIS |
| Historical model runs | a climate model driven by historical forcing | CMIP6 | MODELLED, scenario "historical" |
| Projections | the same model driven by a future scenario | CMIP6, CORDEX | MODELLED, scenario "ssp…" |
| Bias-corrected / downscaled | a projection adjusted against observations | derived | BIAS_CORRECTED / DOWNSCALED |

A historical model run is **not** a reconstruction of past weather. It shares the forcing of the past (greenhouse gases,
aerosols, volcanoes), but its internal variability is its own. A model's January 1997 is no more related to the real
January 1997 than any other January. A model is evaluated on its **climate**, meaning its means, seasonal cycle and
distributions, and never on day-to-day matches. Reanalysis, in contrast, does track real weather, because observations
are assimilated into it.

### 4.2 The synthetic catalogue

The demonstration catalogue holds gridded observations, a reanalysis, and three invented models run for the
historical period and four SSP scenarios. The models are deliberately different in calendar, temperature bias,
rainfall bias, climate sensitivity and even the sign of their rainfall response:

```python
import numpy as np
from quflow_environment.climate import MODELS, dataset, quality_control
from quflow_environment.climate.data import CATALOGUE, search
print(len(CATALOGUE), "datasets; SSP5-8.5 rainfall projections:", [d["id"] for d in search(["pr"], "kenya", "MODELLED", "ssp585")])
obs_t, obs_p = dataset("OBSERVED", "tas"), dataset("OBSERVED", "pr")
for f in (obs_t, obs_p):
    q = quality_control(f, [f.variable], 360)
    print(f"  QC {q['dataset']}: passed={q['passed']} issues={q['issues']}")
mp = dataset("MODELLED", "pr", "MODEL-A", "historical")
print("model rainfall is stored as", mp.units, f"(mean {mp.values.mean():.3e}) =", f"{mp.to_units('mm/day').values.mean():.3f} mm/day;",
      f"observed mean {obs_p.values.mean():.3f} mm/day")
for m in MODELS:
    mh = dataset("MODELLED", "tas", m, "historical")
    print(f"  {m}: calendar {mh.calendar:<9} mean temperature bias {mh.values.mean() - obs_t.values.mean():+.3f} K")
```

*Verified output (executed at build, 0.16s):*

```text
17 datasets; SSP5-8.5 rainfall projections: ['MODEL-A:ssp585', 'MODEL-B:ssp585', 'MODEL-C:ssp585']
  QC observed:obs:historical:tas:1991-2020: passed=True issues=[]
  QC observed:obs:historical:pr:1991-2020: passed=True issues=[]
model rainfall is stored as kg m-2 s-1 (mean 2.797e-05) = 2.416 mm/day; observed mean 2.180 mm/day
  MODEL-A: calendar standard  mean temperature bias +0.807 K
  MODEL-B: calendar noleap    mean temperature bias -1.183 K
  MODEL-C: calendar 360_day   mean temperature bias +0.308 K
```

Three facts appear before any analysis:

- Model rainfall arrives in kg m⁻² s⁻¹, a number around 3 × 10⁻⁵. It must be converted to mm/day before it is
  compared with anything.
- After conversion, MODEL-A is wetter than observed: about 2.42 mm/day against 2.18.
- The three models are biased in different directions. MODEL-A is +0.81 K warm, MODEL-B is −1.18 K cold and MODEL-C
  is +0.31 K warm.

Averaging raw model output with observations would combine these errors invisibly.

### 4.3 Quality control

`quality_control` checks:

- missing variables;
- missing values (NaN);
- values outside a physical range, after converting to a reference unit;
- the expected number of time steps;
- gaps in the monthly sequence.

The physical-range check is also a **unit check**. A temperature field labelled °C whose values are around 298 fails
it, because 298 °C is not a plausible near-surface temperature. Failure catalogue cases CL-01, CL-02 and CL-05 in
Chapter 20 exercise all three failure kinds.

### 4.4 Regridding: bilinear versus conservative

Two fields can be combined cell by cell only if they are on the same grid. There are two standard ways to move a field
to another grid:

- **Bilinear interpolation.** Each target point is a weighted average of the four surrounding source points:

  f(x, y) ≈ (1−w_y)[(1−w_x) f₀₀ + w_x f₁₀] + w_y[(1−w_x) f₀₁ + w_x f₁₁]

  It is suitable for smooth fields such as temperature. It is **not** conservative: the regional mean can change,
  because the target points sample the field differently.
- **Conservative remapping.** Each target cell is the area-weighted average of the source cells it contains. This
  preserves the regional total, which matters for fluxes such as rainfall: a basin's water must not appear or vanish
  through regridding.

```python
from quflow_environment.climate import regrid_bilinear, coarsen_conservative
from quflow_environment.core.scientific import GridField
from quflow_environment.exceptions import ScientificIntegrityError
fine = regrid_bilinear(obs_t, np.linspace(-4.5, 4.5, 13), np.linspace(34, 41.5, 11))
print(f"bilinear 7x6 → 13x11: regional mean {obs_t.regional_mean().mean():.4f} K → {fine.regional_mean().mean():.4f} K")
try:
    coarsen_conservative(obs_p, 2)
except ScientificIntegrityError as e:
    print("refused:", e)
trimmed = GridField("pr", obs_p.units, obs_p.values[:, :6, :], obs_p.lat[:6], obs_p.lon, obs_p.time, obs_p.calendar,
                    obs_p.meta.derive("obs-pr-trim", "explicit trim to 6 latitude rows"))
co = coarsen_conservative(trimmed, 2)
print(f"conservative 6x6 → 3x3: regional mean {trimmed.regional_mean().mean():.6f} → {co.regional_mean().mean():.6f} mm/day")
print("history:", co.meta.processing_history)
```

*Verified output (executed at build, 0.05s):*

```text
bilinear 7x6 → 13x11: regional mean 298.1693 K → 297.9828 K
refused: grid 7x6 is not divisible by 2; trim or pad explicitly (dropping cells silently would change the regional mean)
conservative 6x6 → 3x3: regional mean 2.210180 → 2.210180 mm/day
history: ['explicit trim to 6 latitude rows', 'conservative coarsening ×2']
```

Bilinear refinement moved the regional mean temperature by about 0.19 K, because the finer grid samples the invented
highland peak differently. That is acceptable for mapping a smooth temperature field. It would be unacceptable for a
water balance.

Conservative coarsening preserved the rainfall mean to about 10⁻⁸ mm/day. The remaining difference comes from the
slightly different cos-latitude weights of the coarse cell centres.

The SDK **refuses** to coarsen 7 rows by a factor of 2. Silently dropping the last row would change the regional mean,
and an explicit trim is recorded in the processing history instead. The refusal was added after an early version
dropped the row silently; regression test `test_regression_coarsen_refuses_uneven_grid` guards it.

**Labs:** Use case 4 (labs 151–200) covers catalogue search, unit conversion of model output, QC, regridding and
conservation checks.

## Chapter 5 — Bias correction, downscaling and ensembles

### 5.1 Delta (mean) bias correction

Fit on a common historical period, per calendar month m and grid cell:

- **Additive (temperature):** x̂_fut = x_fut + (ō_m − h̄_m)
- **Multiplicative (rainfall):** x̂_fut = x_fut × ō_m / h̄_m

Here ō_m is the observed mean and h̄_m the model-historical mean for month m.

Applied to the historical run itself, the additive correction removes the monthly mean bias **exactly**. Applied to the
future run, it shifts every month by the same amount, so the additive change signal x_fut − x_hist is unchanged:

```python
from quflow_environment.climate import bias_correct_delta, quantile_map
mh = dataset("MODELLED", "tas", "MODEL-B", "historical")
mf = dataset("MODELLED", "tas", "MODEL-B", "ssp585", (2041, 2070))
bch, bcf = bias_correct_delta(mh, obs_t, mh), bias_correct_delta(mh, obs_t, mf)
months = lambda f, m: f.values[[int(t[5:7]) == m for t in f.time]].mean(0)
print(f"MODEL-B historical bias: raw {mh.values.mean() - obs_t.values.mean():+.3f} K → corrected {bch.values.mean() - obs_t.values.mean():+.3f} K")
print("largest remaining monthly cell bias:", f"{max(abs(months(bch, m) - months(obs_t, m)).max() for m in range(1, 13)):.1e} K")
print(f"change signal: raw {mf.values.mean() - mh.values.mean():.4f} K, corrected {bcf.values.mean() - bch.values.mean():.4f} K")
print("category:", bcf.meta.category)
```

*Verified output (executed at build, 0.06s):*

```text
MODEL-B historical bias: raw -1.183 K → corrected +0.000 K
largest remaining monthly cell bias: 2.3e-13 K
change signal: raw 1.8864 K, corrected 1.8864 K
category: BIAS_CORRECTED
```

For rainfall the correction is multiplicative, because an additive shift can produce negative rainfall. The model
output must first be converted to the observation units. The SDK refuses to correct kg m⁻² s⁻¹ against mm/day:

```python
mph_raw = dataset("MODELLED", "pr", "MODEL-C", "historical")
try:
    bias_correct_delta(mph_raw, obs_p, mph_raw)
except ScientificIntegrityError as e:
    print("refused:", e)
mph = mph_raw.to_units("mm/day")
mpf = dataset("MODELLED", "pr", "MODEL-C", "ssp585", (2041, 2070)).to_units("mm/day")
b = bias_correct_delta(mph, obs_p, mpf)
print(f"MODEL-C rainfall: historical {mph.values.mean():.3f} mm/day vs observed {obs_p.values.mean():.3f}")
print(f"raw relative change {mpf.values.mean() / mph.values.mean() - 1:+.2%}; after correction {b.values.mean() / obs_p.values.mean() - 1:+.2%}")
```

*Verified output (executed at build, 0.04s):*

```text
refused: units differ (kg m-2 s-1 vs mm/day); convert first
MODEL-C rainfall: historical 2.738 mm/day vs observed 2.180
raw relative change +12.56%; after correction +14.39%
```

The multiplicative correction preserves the relative change **in each cell and calendar month**, but not the
**regional annual** relative change. Here that change moved from +12.6% to +14.4%. The correction factors differ
between months and cells, so they reweight where and when the change happens. This is a known property of the method,
not an error. It should be reported, because a decision-maker comparing "raw" and "corrected" projections will see
different headline numbers.

### 5.2 Empirical quantile mapping

Mean correction fixes the average but not the **shape** of the distribution. Quantile mapping replaces each value x by
the observed value at the same quantile of the model-historical distribution:

  x̂ = F_obs⁻¹(F_model_hist(x))

It corrects the extremes as well as the mean, which matters for flood and drought indicators:

```python
qm = quantile_map(mph, obs_p, mph)
dm = bias_correct_delta(mph, obs_p, mph)
print("quantile   raw model   mean-corrected   quantile-mapped   observed   (mm/day)")
for q in (0.1, 0.5, 0.9, 0.99):
    print(f"  {q:<8} {np.quantile(mph.values, q):>9.3f} {np.quantile(dm.values, q):>16.3f} {np.quantile(qm.values, q):>17.3f} {np.quantile(obs_p.values, q):>10.3f}")
print(f"share of months below 0.1 mm/day: raw {(mph.values < 0.1).mean():.2%}, mapped {(qm.values < 0.1).mean():.2%}, observed {(obs_p.values < 0.1).mean():.2%}")
```

*Verified output (executed at build, 0.37s):*

```text
quantile   raw model   mean-corrected   quantile-mapped   observed   (mm/day)
  0.1          0.316            0.252             0.245      0.246
  0.5          1.364            1.090             1.116      1.116
  0.9          6.914            5.531             5.563      5.551
  0.99        16.194           12.477            12.338     12.307
share of months below 0.1 mm/day: raw 1.32%, mapped 2.07%, observed 2.05%
```

On this synthetic data both methods bring the quantiles close to the observed ones, because the invented model error
is mainly a scale factor. Quantile mapping is the closer of the two at the median, the 90th and the 99th percentile,
and it also matches the share of near-dry months (2.07% against 2.05% observed, from 1.32% raw).

When a model's error is not a simple scaling, the two methods diverge, especially in the tails. Real models often
have too many light-rain days, the "drizzle problem". Quantile mapping has a limit of its own: it cannot create
information beyond the calibration range. The SDK extends the end corrections linearly outside it, and that
extrapolation should be flagged.

### 5.3 Change signals and why they must come from one model

A change signal compares the same model's future with its own historical run:

  Δ = x̄_fut − x̄_hist (temperature),  Δ_rel = x̄_fut / x̄_hist − 1 (rainfall)

Subtracting one model's historical run from another model's future would mix the change with the difference between
the two models' biases, which is about 2 K for MODEL-A against MODEL-B. The SDK refuses it. That rule was added
during the build, after a review found that nothing prevented the mix; failure case CL-09 and regression test
`test_regression_change_signal_requires_same_model` guard it.

### 5.4 Ensembles: mean, spread and agreement

No single model is right. An ensemble reports the mean, the range and the share of models that agree on the **sign** of
the change in each cell:

```python
from quflow_environment.climate import change_signal, ensemble_stats
rows = {}
for sc in ("ssp126", "ssp245", "ssp370", "ssp585"):
    t = {m: change_signal(dataset("MODELLED", "tas", m, "historical"), dataset("MODELLED", "tas", m, sc, (2041, 2070))) for m in MODELS}
    p = {m: change_signal(dataset("MODELLED", "pr", m, "historical"), dataset("MODELLED", "pr", m, sc, (2041, 2070)), relative=True) for m in MODELS}
    et, ep = ensemble_stats(t), ensemble_stats(p)
    rows[sc] = (et, ep)
    print(f"{sc}: warming {et['regional_mean']:+.2f} K (models {et['regional_range'][0]:+.2f} to {et['regional_range'][1]:+.2f}); "
          f"rain {ep['regional_mean']:+.1%} (models {ep['regional_range'][0]:+.1%} to {ep['regional_range'][1]:+.1%}); "
          f"cells where all models agree: warming {et['robust_cells_share']:.0%}, rain {ep['robust_cells_share']:.0%}")
print("SSP5-8.5 rainfall sign agreement per cell (share of the 3 models agreeing with the ensemble-mean sign):")
print(np.round(rows["ssp585"][1]["sign_agreement"], 2))
```

*Verified output (executed at build, 3.34s):*

```text
ssp126: warming +0.81 K (models +0.67 to +0.99); rain +2.4% (models -0.2% to +4.8%); cells where all models agree: warming 100%, rain 31%
ssp245: warming +1.24 K (models +1.02 to +1.50); rain +3.5% (models -2.6% to +8.4%); cells where all models agree: warming 100%, rain 26%
ssp370: warming +1.54 K (models +1.27 to +1.87); rain +3.9% (models -3.6% to +9.1%); cells where all models agree: warming 100%, rain 21%
ssp585: warming +1.96 K (models +1.62 to +2.38); rain +5.4% (models -4.9% to +12.7%); cells where all models agree: warming 100%, rain 21%
SSP5-8.5 rainfall sign agreement per cell (share of the 3 models agreeing with the ensemble-mean sign):
[[1.   1.   0.67 1.   1.   0.67]
 [0.67 0.67 0.67 0.67 0.67 0.67]
 [0.67 0.67 0.67 0.67 1.   0.67]
 [0.67 0.67 1.   0.67 1.   0.67]
 [0.67 1.   0.67 0.67 0.33 0.67]
 [0.67 1.   0.67 0.67 0.67 0.67]
 [0.33 0.33 0.67 0.67 0.67 0.67]]
```

The warming signal is **robust**:

- every model warms in every cell under every scenario;
- warming rises from SSP1-2.6 (+0.81 K) to SSP5-8.5 (+1.96 K).

The rainfall signal is **not** robust. MODEL-B gets drier while MODEL-A and MODEL-C get wetter, so the ensemble mean of
+5.4% under SSP5-8.5 hides a disagreement about direction. All three models agree on the sign of the rainfall change in
only 21–31% of cells, depending on the scenario.

The honest summary is therefore "warming is consistent across models; the direction of rainfall change is uncertain".
Reporting "+5% rainfall" alone would be misleading.

`robust_cells_share` counts the cells where at least 80% of models agree, which with three models means all three.
IPCC-style maps often also require the change to be large relative to internal variability. With synthetic models
that is a modelling choice, which the labs explore.

### 5.5 Delta-change downscaling

A coarse model cannot resolve local detail, such as a highland that is cooler than the plain around it. **Delta
downscaling** interpolates the coarse change signal to the fine grid and adds it to the fine observed baseline:

  x_fine,fut = x_fine,obs + interp(Δ_coarse)

The local detail comes entirely from the observations. The method adds **no new physics**: a highland that will warm
faster than the plain will not show it. The result is labelled DOWNSCALED, and its model version is "delta-change":

```python
from quflow_environment.climate import delta_downscale
t245 = {m: change_signal(dataset("MODELLED", "tas", m, "historical"), dataset("MODELLED", "tas", m, "ssp245", (2041, 2070))) for m in MODELS}
mean = ensemble_stats(t245)["mean"]
clat, clon = obs_t.lat[::3], obs_t.lon[[0, 2, 5]]
coarse = mean[::3][:, [0, 2, 5]]
ds = delta_downscale(coarse, obs_t, clat, clon)
print("coarse change (3x3, K):"); print(np.round(coarse, 3))
print(f"downscaled mean change {(ds.values - obs_t.values).mean():+.3f} K | category {ds.meta.category} | model {ds.meta.model_version}")
```

*Verified output (executed at build, 0.20s):*

```text
coarse change (3x3, K):
[[1.25  1.238 1.258]
 [1.291 1.253 1.251]
 [1.253 1.17  1.225]]
downscaled mean change +1.243 K | category DOWNSCALED | model delta-change
```

**Labs:** Use case 5 (labs 201–250) derives the delta correction by hand, compares mean correction with quantile
mapping, builds ensembles and sign-agreement maps, and downscales.

## Chapter 6 — Indicators, scenarios and climate risk

### 6.1 Climate indicators

Decisions are made on **indicators**, not raw fields:

- months above a heat threshold;
- the wettest month;
- the longest dry spell;
- annual rainfall;
- drought indices.

Each indicator in the SDK states its definition, because a "hot month" defined at 25 °C and one defined at 30 °C are
different indicators.

```python
from quflow_environment.climate import hot_months, wettest_month, dry_spell_months, annual_total, regional_monthly_mm, spi
h = hot_months(obs_t, 25.0)
print(h["definition"], "| first 5 years:", list(h["per_year"].values())[:5], "| last 5:", list(h["per_year"].values())[-5:], "| mean", h["mean_per_year"])
print(wettest_month(obs_p)["definition"], f"→ mean {wettest_month(obs_p)['mean']:.1f} mm")
print(dry_spell_months(obs_p, 1.0))
print(annual_total(obs_p)["definition"], f"→ mean {annual_total(obs_p)['mean']:.1f} mm")
```

*Verified output (executed at build, 0.08s):*

```text
months with regional-mean temperature > 25.0 °C | first 5 years: [5, 5, 5, 5, 5] | last 5: [7, 7, 7, 7, 7] | mean 6.1
maximum monthly precipitation total (mm) per year, regional mean → mean 179.5 mm
{'definition': 'longest run of months with mean precipitation < 1.0 mm/day', 'months': 4}
annual precipitation total (mm), regional mean, months × 30.4375 days → mean 796.4 mm
```

The observed record contains an invented warming trend, which appears as a rise from 5 hot months a year in the early
1990s to 7 by the late 2010s. The annual total is about 800 mm. The longest dry spell is 4 months, from June to
September between the two rainy seasons.

### 6.2 The Standardised Precipitation Index

SPI-k turns rainfall accumulated over k months into a standard normal score:

1. Accumulate the rainfall over k months.
2. For each calendar month, fit a gamma distribution to the non-zero accumulations by maximum likelihood.
3. Mix in the probability of zero: H(x) = q₀ + (1 − q₀) G(x).
4. Transform: SPI = Φ⁻¹(H(x)).

By construction the result has mean ≈ 0 and standard deviation ≈ 1 over the reference period. SPI ≤ −1 is "moderately
dry or worse" and SPI ≤ −2 is "extremely dry".

```python
r = regional_monthly_mm(obs_p)
s = spi(r["mm"], r["months"], 3)
a = np.asarray(s["spi"], float)
v = a[~np.isnan(a)]
print(f"SPI-3: n={len(v)} mean {v.mean():+.4f} sd {v.std():.4f}; months ≤ −1: {int((v <= -1).sum())} ({(v <= -1).mean():.1%}); ≤ −2: {int((v <= -2).sum())} ({(v <= -2).mean():.1%})")
from scipy.stats import norm
print(f"a standard normal would give {norm.cdf(-1):.1%} and {norm.cdf(-2):.1%}")
```

*Verified output (executed at build, 0.04s):*

```text
SPI-3: n=358 mean +0.0000 sd 1.0000; months ≤ −1: 50 (14.0%); ≤ −2: 14 (3.9%)
a standard normal would give 15.9% and 2.3%
```

The share at or below −1 (14.0%) is close to the normal expectation of 15.9%. The share at or below −2 (3.9%) is above
the normal 2.3%. With 30 years of data, each calendar month's gamma fit uses only 30 values, so the tails are poorly
constrained. SPI-based drought frequencies from short records should be reported with that caveat.

### 6.3 Scenarios are conditional, not forecasts

Each SSP is a storyline about society, emissions and policy. A projection says what **would** happen **if** the
storyline unfolded. `scenario_summary` refuses a single-model summary, always reports the range, and phrases the
statement conditionally:

```python
from quflow_environment.climate import scenario_summary, SSP
for k, v in SSP.items():
    print(f"  {v['name']}: {v['storyline']}")
summary = scenario_summary("ssp245", "2041-2070", {m: float(t245[m].mean()) for m in MODELS}, "tas", "K")
print(summary["statement"])
try:
    scenario_summary("ssp245", "2041-2070", {"MODEL-A": 1.0}, "tas", "K")
except ScientificIntegrityError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  SSP1-2.6: sustainability; strong mitigation, low challenges to mitigation and adaptation
  SSP2-4.5: middle of the road; current trends broadly continue
  SSP3-7.0: regional rivalry; high challenges to mitigation and adaptation
  SSP5-8.5: fossil-fuelled development; very high emissions
Under SSP2-4.5 the models project a change of +1.24 K (range +1.02 to +1.50) for 2041-2070, relative to the baseline. This is conditional on the scenario, not a forecast.
refused: report a multi-model ensemble, not a single model, for scenario summaries
```

### 6.4 Climate risk: hazard, exposure, vulnerability

Following the IPCC framing, risk comes from the interaction of the hazard, the exposure of something valuable, and its
vulnerability. Adaptive capacity reduces vulnerability:

  V = sensitivity × (1 − adaptive capacity)
  risk index = H × V  (dimensionless, 0–1)
  consequence proxy = H × V × E  (in the unit of exposure)

The SDK keeps every component visible in every row. A bare risk score is never returned.

```python
from quflow_environment import demo
from quflow_environment.climate import assess_risk
rk = assess_risk(demo.infrastructure_assets())
print(rk["method"])
for row in rk["rows"][:5]:
    print(f"  {row['asset']:<16} {row['hazard']:<9} H={row['hazard_intensity']:.1f} S={row['sensitivity']:.1f} AC={row['adaptive_capacity']:.1f} "
          f"V={row['vulnerability']:.2f} risk={row['risk_index']:.3f} proxy={row['consequence_proxy'] / 1e6:,.0f}M {row['exposure_unit']}")
```

*Verified output (executed at build, 0.00s):*

```text
multiplicative: risk index = hazard × sensitivity × (1 − adaptive capacity); consequence proxy = risk index × exposure
  trunk_road_a     flood     H=0.7 S=0.5 AC=0.2 V=0.40 risk=0.280 proxy=672M KES
  trunk_road_a     landslide H=0.3 S=0.5 AC=0.2 V=0.40 risk=0.120 proxy=288M KES
  water_works      drought   H=0.8 S=0.5 AC=0.4 V=0.30 risk=0.240 proxy=216M KES
  county_hospital  flood     H=0.6 S=0.6 AC=0.3 V=0.42 risk=0.252 proxy=151M KES replacement (synthetic)
  water_works      flood     H=0.5 S=0.5 AC=0.4 V=0.30 risk=0.150 proxy=135M KES
```

The trunk road under flood ranks first by consequence proxy: H = 0.7 and V = 0.5 × (1 − 0.2) = 0.4 give a risk index
of 0.28, which on 2.4 billion of exposure gives 672M. The school cluster under heat has exactly the same risk index
(H = 0.7, V = 0.5 × 0.8 = 0.4), but its exposure is 300M, so its consequence proxy is 84M and it does not appear in the
top five. Ranking by index asks "how badly is this asset affected?". Ranking by consequence asks "how much is at
stake?". Both are shown because they answer different questions. Chapter 17 uses this table to choose adaptation measures
within a budget.

### 6.5 Validation needs a full specification

"The model is 90% accurate" means nothing without saying:

- which variable;
- where;
- at what temporal scale;
- against which baseline;
- by which method.

`validate` refuses an accuracy statement until all five are stated:

```python
from quflow_environment.climate import validate
spec = {"variable": "tas", "location": "regional mean", "temporal_scale": "monthly", "baseline": "1991-2020", "method": "hindcast comparison"}
rea = dataset("REANALYSIS", "tas")
mA = dataset("MODELLED", "tas", "MODEL-A", "historical")
for name, f in (("reanalysis", rea), ("MODEL-A historical", mA)):
    v = validate(f.regional_mean(), obs_t.regional_mean(), spec)
    print(f"  {name:<19} bias {v['bias']:+.3f} K  RMSE {v['rmse']:.3f}  r {v['correlation']:.3f}  skill vs climatology {v['skill_vs_climatology']:.3f}")
try:
    validate([1, 2], [1, 2], {"variable": "tas"})
except ScientificIntegrityError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.11s):*

```text
  reanalysis          bias +0.159 K  RMSE 0.208  r 0.988  skill vs climatology 0.760
  MODEL-A historical  bias +0.807 K  RMSE 0.819  r 0.987  skill vs climatology 0.054
refused: no accuracy statement without ['location', 'temporal_scale', 'baseline', 'method'] (§4.8)
```

The two results show why a single metric misleads:

- Both series correlate with observations at about 0.99, because the shared **seasonal cycle** dominates monthly
  temperatures. A correlation of monthly values says almost nothing about model quality.
- The skill score compares the RMSE with that of the observed series' own variability. It separates them clearly:
  0.76 for the reanalysis against 0.05 for MODEL-A, whose +0.81 K bias consumes nearly all of the variance budget.

As §4.1 explains, a free-running model would not be expected to match month-by-month anomalies in any case. Comparing
climatologies is the fairer test.

**Labs:** Use case 6 (labs 251–300) computes indicators and SPI by hand, writes conditional scenario statements, ranks
risk by index and by consequence, and validates with full specifications.


---

# Part 3 — Module B: energy transition and low-carbon systems planning (§5)

## Chapter 7 — Costs, demand and dispatch

### 7.1 Annualising capital: the capital recovery factor

A power plant costs money once and produces energy for decades. To compare it with yearly fuel costs, the capital is
converted to an equal yearly payment with the **capital recovery factor**:

  CRF(r, n) = r (1 + r)ⁿ / ((1 + r)ⁿ − 1)

Here r is the discount rate and n the lifetime in years. The **levelised cost of electricity** spreads all costs over
all energy produced:

  LCOE = (capex × CRF + fixed O&M) × 1000 / (8760 × CF) + variable cost   [USD/MWh, with capex in USD/kW]

CF is the capacity factor, the share of the year the plant would need to run at full output to produce its actual
energy.

```python
from quflow_environment.energy import Tech, crf, lcoe, synthetic_system
S = synthetic_system(4)
cfs = {"geothermal": 0.9, "hydro": 0.45, "wind": 0.38, "solar": 0.22, "thermal_hfo": 0.6}
print("tech         capex/kW  life  CRF(8%)   CF    LCOE USD/MWh   tCO2/MWh")
for t in S["techs"]:
    if t.id in cfs:
        print(f"  {t.id:<11} {t.capex_per_kw:>7}  {t.life_yr:>4}  {crf(0.08, t.life_yr):.4f}  {cfs[t.id]:.2f}  {lcoe(t, cfs[t.id]):>10.1f}     {t.ef_t_per_mwh}")
solar = next(t for t in S["techs"] if t.id == "solar")
by_hand = (750 * crf(0.08, 25) + 15) * 1000 / (8760 * 0.22) + 1
print(f"solar by hand: {by_hand:.1f} USD/MWh")
```

*Verified output (executed at build, 0.00s):*

```text
tech         capex/kW  life  CRF(8%)   CF    LCOE USD/MWh   tCO2/MWh
  geothermal     4200    30  0.0888  0.90        67.3     0.04
  hydro          3000    50  0.0817  0.45        75.4     0.0
  wind           1400    25  0.0937  0.38        53.4     0.0
  solar           750    25  0.0937  0.22        45.2     0.0
  thermal_hfo    1200    25  0.0937  0.60       216.1     0.65
solar by hand: 45.2 USD/MWh
```

Solar has the lowest LCOE (45 USD/MWh) and heavy fuel oil the highest (216). It does not follow that a system should
be all solar. LCOE ignores **when** energy is produced. Solar produces nothing at the evening peak, so it needs
storage or firm capacity alongside it, and LCOE cannot see that cost. That is why §7.4 and Chapter 8 use dispatch and
capacity-expansion models rather than LCOE rankings.

Every cost and emission factor in the synthetic system is invented. The geothermal factor (0.04 tCO₂/MWh) represents
non-condensable gas in the steam, and real values vary widely between fields. A real study records the source of each
factor.

### 7.2 Demand forecasting with labelled growth scenarios

The SDK fits a log-linear trend, ln D_t = a + b t, to annual demand and projects it under **named** growth assumptions.
The 90% band widens with the horizon k: the bounds are μ/B and μ·B with B = exp(1.645 σ √k).

```python
from quflow_environment.energy import forecast_demand
f = forecast_demand([10.9, 11.3, 11.9, 12.4, 12.8, 13.5, 14.0], list(range(2018, 2025)), future_years=[2030, 2035],
                    growth_scenarios={"low": 0.03, "trend": 0.043, "high": 0.07})
print(f"fitted historical growth {f['fitted_growth']:.2%}/yr, residual sd (log) {f['residual_sd_log']:.4f}")
for name, v in f["scenarios"].items():
    print(f"  {name:<6} " + "  ".join(f"{r['year']}: {r['twh']:.1f} TWh [{r['low']:.1f}, {r['high']:.1f}]" for r in v["path"]))
print(f["note"])
```

*Verified output (executed at build, 0.00s):*

```text
fitted historical growth 4.30%/yr, residual sd (log) 0.0050
  low    2030: 16.7 TWh [16.4, 17.1]  2035: 19.4 TWh [18.9, 19.9]
  trend  2030: 18.0 TWh [17.7, 18.4]  2035: 22.2 TWh [21.6, 22.9]
  high   2030: 21.0 TWh [20.6, 21.4]  2035: 29.5 TWh [28.7, 30.3]
growth scenarios are assumptions, not forecasts of policy or the economy
```

The band around each scenario is narrow because the synthetic history is smooth. The **spread between scenarios** is
much larger: 19.4 against 29.5 TWh in 2035. That spread is the real uncertainty, and it comes from assumptions about
the economy and electrification, not from statistics. Planning should test every scenario, not only the central one.

### 7.3 Merit-order dispatch

Without network constraints, the cheapest dispatch runs units in order of variable cost until demand is met. The last
unit needed, the **marginal** unit, sets the price:

```python
from quflow_environment.energy import merit_order
m = merit_order({"geothermal": 900, "hydro": 820, "wind": 430, "thermal_hfo": 600}, {"geothermal": 6, "hydro": 3, "wind": 2, "thermal_hfo": 190}, 2100)
print(m)
m2 = merit_order({"geothermal": 900, "hydro": 820, "wind": 430, "thermal_hfo": 600}, {"geothermal": 6, "hydro": 3, "wind": 2, "thermal_hfo": 190}, 2400)
print("at 2,400 MW: marginal", m2["marginal_price"], "USD/MWh; HFO dispatched", m2["dispatch"]["thermal_hfo"], "MW")
```

*Verified output (executed at build, 0.01s):*

```text
{'dispatch': {'wind': 430, 'hydro': 820, 'geothermal': 850, 'thermal_hfo': 0.0}, 'unserved': 0.0, 'marginal_price': 6, 'order': ['wind', 'hydro', 'geothermal', 'thermal_hfo'], 'status': 'OPTIMAL'}
at 2,400 MW: marginal 190 USD/MWh; HFO dispatched 250 MW
```

At 2,100 MW geothermal is marginal at 6 USD/MWh. At 2,400 MW, 250 MW of heavy fuel oil is needed and the price jumps to
190. A small change in demand at the margin can change prices and emissions a lot.

### 7.4 Unit commitment

Thermal units cannot run below a minimum stable output, and starting them costs money. **Unit commitment** is a MILP
with:

- binary on/off variables u;
- start-up variables s ≥ u_t − u_{t−1};
- output limits p_min·u ≤ p ≤ p_max·u.

```python
from quflow_environment.energy import unit_commitment
uc = unit_commitment({"g1": {"pmin": 100, "pmax": 300, "cost": 20, "startup": 500, "no_load": 50},
                      "g2": {"pmin": 50, "pmax": 200, "cost": 60, "startup": 100, "no_load": 20},
                      "g3": {"pmin": 20, "pmax": 100, "cost": 120, "startup": 10, "no_load": 5}}, [180, 260, 420, 520, 380, 200])
print(uc["status"], "cost", uc["cost"])
for g in uc["on"]:
    print(f"  {g}: on {uc['on'][g]}  output {uc['output'][g]}")
```

*Verified output (executed at build, 0.08s):*

```text
OPTIMAL cost 58175.0
  g1: on [1, 1, 1, 1, 1, 1]  output [180.0, 260.0, 300.0, 300.0, 300.0, 200.0]
  g2: on [0, 0, 1, 1, 1, 0]  output [0.0, 0.0, 120.0, 200.0, 80.0, 0.0]
  g3: on [0, 0, 0, 1, 0, 0]  output [0.0, 0.0, 0.0, 20.0, 0.0, 0.0]
```

In hour 4 (520 MW), g1 and g2 together could deliver 500 MW, so g3 is started for the remaining 20 MW, exactly at its
minimum. In hour 3 (420 MW), g2 runs at 120 rather than g3 covering the excess, because g3 is the most expensive unit.
The output shows these choices only because the MILP models minimum outputs and start-ups explicitly. A merit-order
calculation would let a unit run at 20 MW without counting its start-up and no-load costs.

**Labs:** Use case 7 (labs 301–350) derives CRF and LCOE by hand, forecasts demand under labelled scenarios, builds the
merit order, and formulates unit commitment.

## Chapter 8 — Capacity expansion and transition pathways

### 8.1 The capacity-expansion LP

`plan` decides how much new capacity N[g, y] to build in each modelled year and how to dispatch it over two
representative days (dry and wet season). The synthetic system uses 4-hour blocks. The constraints are:

| Constraint | Meaning | Type |
|---|---|---|
| x ≤ CF · (existing + Σ N) | output limited by capacity and, for solar and wind, by the resource | physical |
| Σ x + q − c + u = demand | supply meets demand in every block; u is unserved energy | physical |
| e_h = e_{h−1} + η c − q/η | battery state of charge, cyclic within each day | physical |
| Σ_h x_hydro ≤ inflow limit | hydro is energy-limited (less in the dry season) | physical |
| Σ firm_g · capacity ≥ 1.15 × peak | firm capacity covers the peak with a 15% margin | safety |
| Σ ef · x ≤ cap | emissions cap, when given | policy |
| Σ capex · N ≤ budget | capital budget, when given | policy |

The objective adds annualised capex and fixed O&M of new capacity, variable costs, and unserved energy at the value of
lost load (VoLL, 3,000 USD/MWh). Unserved energy is never hidden: if any remains, the status is PARTIAL.

```python
from quflow_environment.energy import plan
r = plan(S, [2027], {2027: 2300})
y = r["years"][2027]
print(r["status"], f"| annual system cost {r['objective_usd'] / 1e9:.3f} bn USD")
print("new MW:", y["new_mw"])
print("generation TWh:", y["generation_twh"])
print(f"demand {y['demand_twh']} TWh, unserved {y['unserved_twh']}, storage losses {y['storage_losses_twh']} TWh, emissions {y['emissions_mt']} Mt, renewable share {y['renewable_share']}")
hfo = next(t for t in S["techs"] if t.id == "thermal_hfo")
firm = sum(t.firm_share * y["capacity_mw"][t.id] for t in S["techs"])
print(f"firm capacity {firm:.0f} MW vs required {1.15 * 2300:.0f} MW")
```

*Verified output (executed at build, 0.03s):*

```text
OPTIMAL | annual system cost 0.300 bn USD
new MW: {'solar': 1438.0, 'thermal_hfo': 238.0, 'battery': 1001.5}
generation TWh: {'geothermal': 7.5144, 'hydro': 3.0386, 'wind': 1.4125, 'solar': 3.8829, 'thermal_hfo': 0.0, 'battery_discharge': 0.7659}
demand 15.7095 TWh, unserved 0.0, storage losses 0.139 TWh, emissions 0.3006 Mt, renewable share 1.0
firm capacity 2645 MW vs required 2645 MW
```

The cost-optimal plan has four parts:

- **Solar.** It builds about 1,440 MW, the cheapest energy.
- **Batteries.** It builds about 1,000 MW of 4-hour batteries to move solar energy into the evening peak.
- **Heavy fuel oil.** It builds 238 MW but **never runs it**. That capacity exists only to satisfy the firm-capacity
  (reserve) constraint, because solar counts zero towards firm capacity and batteries count 50%. The firm-capacity
  line shows the reserve constraint is exactly binding.
- **Losses.** Storage losses (0.14 TWh) are the gap between generation and demand.

### 8.2 Two warnings about headline metrics

1. **"100% renewable" does not mean zero emissions.** The renewable share is 1.0 because thermal output is zero, yet
   emissions are 0.30 Mt. Those emissions come from geothermal (7.5 TWh × 0.04 t/MWh). Report emissions alongside any
   renewable share.
2. **Capacity is not energy.** 838 MW of HFO capacity produces 0 TWh. Capacity and energy are different quantities.

### 8.3 Pricing an emissions cap

Adding a cap of 0.15 Mt changes the plan. Because geothermal emits non-condensable gas, the cap forces geothermal output
down, and more solar, wind and storage replace it:

```python
rc = plan(S, [2027], {2027: 2300}, emission_cap_t={2027: 0.15e6})
yc = rc["years"][2027]
print(rc["status"], f"cost {rc['objective_usd'] / 1e9:.3f} bn ({rc['objective_usd'] / r['objective_usd'] - 1:+.1%}); cap binding: {yc['emission_cap_binding']}")
print("new MW:", yc["new_mw"])
print("geothermal TWh:", y["generation_twh"]["geothermal"], "→", yc["generation_twh"]["geothermal"])
```

*Verified output (executed at build, 0.02s):*

```text
OPTIMAL cost 0.432 bn (+44.1%); cap binding: True
new MW: {'wind': 228.4, 'solar': 2747.1, 'battery': 1384.3}
geothermal TWh: 7.5144 → 3.75
```

Halving emissions raises the annual system cost by about 44%. That figure depends entirely on the invented
non-condensable-gas factor: with a factor of zero for geothermal, this cap would cost nothing.

The result shows why emission factors must be documented and sourced. Failure case EN-05 refuses technology inputs
without valid values.

### 8.4 Resolution matters, and must be checked

The synthetic system can run hourly (24 blocks) or in 4-hour blocks (6 blocks). The coarser run is much faster. Before
relying on it, check that the decision does not change much:

```python
r1 = plan(synthetic_system(1), [2027], {2027: 2300})
print("hourly:   new MW", r1["years"][2027]["new_mw"], f"cost {r1['objective_usd'] / 1e9:.4f} bn")
print("4-hourly: new MW", y["new_mw"], f"cost {r['objective_usd'] / 1e9:.4f} bn")
```

*Verified output (executed at build, 0.11s):*

```text
hourly:   new MW {'solar': 1441.5, 'thermal_hfo': 216.9, 'battery': 1039.5} cost 0.3008 bn
4-hourly: new MW {'solar': 1438.0, 'thermal_hfo': 238.0, 'battery': 1001.5} cost 0.3000 bn
```

Here the two runs differ by up to about 9% in an individual capacity (HFO: 217 against 238 MW) and by less than 0.5%
in cost. On a real system with sharp
ramps, coarse blocks can hide the need for flexibility, so the check must be repeated whenever the data change.
During the build, `step_h` was added so that the labs run quickly. Validation that the step divides a day was added
after a five-hour step was silently accepted; failure case EN-02 and a regression test guard it.

### 8.5 Transition pathways

`pathways` runs named scenarios over 2027, 2035 and 2045. Each modelled year is an undiscounted snapshot of one
operating year, and every pathway records its assumptions:

```python
from quflow_environment.energy import pathways, PATHWAYS
p = pathways(S, [2027, 2035, 2045], {2027: 2300, 2035: 3300, 2045: 4700})
base = p["baseline"]["system_cost_usd_bn"]
for name, v in p.items():
    print(f"{name:<23} {v['status']:<8} cost {v['system_cost_usd_bn']:.3f} bn ({v['system_cost_usd_bn'] / base - 1:+.0%})  assumptions {PATHWAYS[name]}")
    print("    emissions Mt by year:", {yy: d["emissions_mt"] for yy, d in v["by_year"].items()}, " investment M USD:", {yy: d["investment_usd_m"] for yy, d in v["by_year"].items()})
```

*Verified output (executed at build, 0.45s):*

```text
baseline                OPTIMAL  cost 2.515 bn (+0%)  assumptions {}
    emissions Mt by year: {2027: 0.3006, 2035: 0.4561, 2045: 0.661}  investment M USD: {2027: 1965.1, 2035: 3680.5, 2045: 5341.3}
accelerated_renewables  OPTIMAL  cost 2.344 bn (-7%)  assumptions {'build_limit_scale': 1.5, 'cost_overrides': {'solar': 600, 'wind': 1200}}
    emissions Mt by year: {2027: 0.3006, 2035: 0.3013, 2045: 0.4216}  investment M USD: {2027: 1723.5, 2035: 3269.6, 2045: 5018.2}
electrification         OPTIMAL  cost 3.284 bn (+31%)  assumptions {'peak_factor': 1.15}
    emissions Mt by year: {2027: 0.3492, 2035: 0.5324, 2045: 0.7134}  investment M USD: {2027: 3233.0, 2035: 4429.1, 2045: 6210.8}
storage_expansion       OPTIMAL  cost 2.311 bn (-8%)  assumptions {'cost_overrides': {'battery': 400}}
    emissions Mt by year: {2027: 0.3006, 2035: 0.4156, 2045: 0.6091}  investment M USD: {2027: 1650.5, 2035: 3354.0, 2045: 5130.1}
net_zero_aligned        OPTIMAL  cost 3.727 bn (+48%)  assumptions {'emission_cap_t': 'declining'}
    emissions Mt by year: {2027: 0.106, 2035: 0.0063, 2045: 0.0}  investment M USD: {2027: 4086.5, 2035: 5730.0, 2045: 5730.0}
```

The pathways compare as follows:

- **Accelerated renewables and storage expansion** (cheaper technology costs) both reduce total cost relative to the
  baseline.
- **Electrification** raises peak demand by 15% and costs the most of the non-capped scenarios.
- **Net-zero-aligned** applies a declining cap that reaches zero in 2045. It costs about 48% more than the baseline.
  In 2035 and 2045 it builds the maximum allowed solar, wind, battery and HFO capacity in each year, so the build
  limits, not the cap alone, shape the answer. With zero emissions allowed in 2045, the existing geothermal fleet is
  idle. That is a direct consequence of the invented non-condensable-gas factor, and it shows how one emission factor
  can redirect a whole pathway.

A pathway is a modelled scenario under its assumptions, never a guarantee that a transition will happen.

### 8.6 What this module is not

This LP has no transmission network, no ramping limits, one weather year and two representative days. National studies
use PyPSA, OSeMOSYS, TIMES or similar. `MODEL_ADAPTERS` lists them as INTEGRATE. The value of the teaching-scale model
is that every constraint is visible and every result carries the shared contract.

**Labs:** Use case 8 (labs 351–400) builds the expansion LP step by step, tests reserve and emissions constraints,
compares resolutions, and runs pathway comparisons.


---

# Part 4 — Module C: carbon markets and carbon project intelligence (§6)

## Chapter 9 — Greenhouse-gas inventories

### 9.1 From activity to tonnes of CO₂-equivalent

An inventory line multiplies an **activity** by an **emission factor** to get a gas mass, then converts the mass to
CO₂-equivalent with a 100-year global warming potential (GWP100):

  t CO₂e = activity × factor (kg gas / unit) × GWP_gas / 1000

GWP values differ between IPCC assessment reports:

| Gas | AR4 | AR5 | AR6 |
|---|---|---|---|
| CH₄ (non-fossil) | 25 | 28 | 27.0 |
| CH₄ (fossil) | 25 | 30 | 29.8 |
| N₂O | 298 | 265 | 273 |

An inventory therefore declares **one** GWP basis. Adding an AR5 total to an AR6 total produces a number that has no
basis at all.

### 9.2 Scopes, and why scope 2 is reported twice

| Scope | What it covers |
|---|---|
| 1 | direct emissions from owned sources, such as fuel burned in owned vehicles and boilers |
| 2 | purchased electricity, heat and steam |
| 3 | everything else in the value chain, such as freight and waste |

Scope 2 is reported two ways that **must not be added together**:

- **location-based:** uses the grid-average factor;
- **market-based:** uses contractual instruments, such as a green supply contract.

```python
from quflow_environment.carbon import Activity, GWP100, inventory, recalculate, combine, demo_library
from quflow_environment.exceptions import ScientificIntegrityError, ValidationError
L = demo_library()
acts = [Activity("fleet_diesel", 1, "diesel", 120_000, "litre", 2026), Activity("fleet_diesel_ch4", 1, "diesel_ch4", 120_000, "litre", 2026),
        Activity("office_power_loc", 2, "grid_ke", 900_000, "kWh", 2026, method="location"),
        Activity("office_power_mkt", 2, "supplier_green", 900_000, "kWh", 2026, method="market"),
        Activity("landfill", 3, "landfill_ch4", 400, "t", 2026), Activity("fertiliser", 3, "fertiliser_n2o", 20, "t", 2026),
        Activity("freight", 3, "freight_road", 2_000_000, "t-km", 2026)]
inv = inventory(acts, L, "AR6")
for l in inv["lines"]:
    print(f"  {l['activity']:<17} scope {l['scope']} {l['gas']:<4} {l['t_gas']:>10.4f} t gas → {l['t_co2e']:>9.2f} tCO2e  [{l['factor']}]")
print({k: round(inv[k], 2) for k in ("scope1_t", "scope2_location_t", "scope2_market_t", "scope3_t")})
print(inv["note"])
```

*Verified output (executed at build, 0.01s):*

```text
  fleet_diesel      scope 1 CO2    321.6000 t gas →    321.60 tCO2e  [diesel@v1]
  fleet_diesel_ch4  scope 1 CH4      0.0120 t gas →      0.32 tCO2e  [diesel_ch4@v1]
  office_power_loc  scope 2 CO2     90.0000 t gas →     90.00 tCO2e  [grid_ke@2026]
  office_power_mkt  scope 2 CO2      0.0000 t gas →      0.00 tCO2e  [supplier_green@2026]
  landfill          scope 3 CH4     24.0000 t gas →    648.00 tCO2e  [landfill_ch4@v1]
  fertiliser        scope 3 N2O      0.3140 t gas →     85.72 tCO2e  [fertiliser_n2o@v1]
  freight           scope 3 CO2    220.0000 t gas →    220.00 tCO2e  [freight_road@v1]
{'scope1_t': 321.92, 'scope2_location_t': 90.0, 'scope2_market_t': 0.0, 'scope3_t': 953.72}
scope 2 location- and market-based totals are reported separately and must not be added together
```

The calculation can be checked by hand:

| Line | Calculation | Result |
|---|---|---|
| Diesel | 120,000 L × 2.68 kg/L | 321.6 t CO₂ |
| Landfill methane | 400 t waste × 60 kg CH₄/t = 24 t CH₄, × 27.0 | 648 t CO₂e |
| Fertiliser N₂O | 20 t × 15.7 kg/t = 0.314 t N₂O, × 273 | 85.7 t CO₂e |

Scope 2 is 90 t location-based and 0 t market-based. The two figures describe the same electricity from two
perspectives.

### 9.3 Restating, not mixing

To compare with an older report, restate from the stored gas masses. Never add totals with different bases:

```python
inv5 = inventory(acts, L, "AR5")
try:
    combine(inv, inv5)
except ScientificIntegrityError as e:
    print("refused:", e)
r5 = recalculate(inv, "AR5")
print("AR6 scope 3:", round(inv["scope3_t"], 2), "| restated to AR5:", round(r5["totals_t"]["scope3"], 2), "| AR5 inventory scope 3:", round(inv5["scope3_t"], 2))
inv_f = inventory(acts, L, "AR6", fossil_methane=["landfill_ch4"])
print("if the landfill methane were (wrongly) treated as fossil:", round(inv_f["scope3_t"], 2), "tCO2e")
```

*Verified output (executed at build, 0.00s):*

```text
refused: cannot add inventories on IPCC AR6 GWP100/GHG Protocol Corporate and IPCC AR5 GWP100/GHG Protocol Corporate; restate first
AR6 scope 3: 953.72 | restated to AR5: 975.21 | AR5 inventory scope 3: 975.21
if the landfill methane were (wrongly) treated as fossil: 1020.92 tCO2e
```

The AR6 → AR5 restatement of scope 3 matches an inventory computed directly in AR5, as it must. Landfill methane comes
from decomposing biomass, so it is **non-fossil**. Treating it as fossil (29.8 instead of 27.0) would overstate scope 3
by about 67 t. The SDK takes the fossil list from the caller, because only the caller knows the source of each methane
stream.

### 9.4 Factors are versioned

Grid factors change every year. `FactorLibrary.get` selects the factor valid for the activity year, and the result line
records which version was used. Several valid versions without a pinned choice are refused, and so is a unit mismatch
(litres against kWh):

```python
print(L.get("grid_ke", 2025).version, L.get("grid_ke", 2026).version)
try:
    inventory([Activity("x", 1, "diesel", 10, "kWh", 2026)], L)
except ScientificIntegrityError as e:
    print("refused:", e)
try:
    inventory([Activity("a", 1, "diesel", 10, "litre", 2026), Activity("a", 1, "diesel", 10, "litre", 2026)], L)
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
2024 2026
refused: x: activity unit 'kWh' does not match factor unit 'litre'
refused: duplicate activity records ['a'] (double counting)
```

**Labs:** Use case 9 (labs 401–450) computes inventory lines by hand, restates between GWP sets, reports scope 2 both
ways, and handles factor versions and duplicates.

## Chapter 10 — Carbon projects, MRV and the credit lifecycle

### 10.1 The project lifecycle

A carbon project moves through these stages in order:

1. development;
2. methodology selected;
3. documented;
4. validated (by an independent body);
5. registered (on a registry);
6. monitoring;
7. verified (by an independent body), after which the project returns to monitoring for the next period.

Credits are **issued by the registry** after verification. QUFlow keeps the information and the evidence. It is not
the validator, the verifier or the registry, and its code enforces that.

### 10.2 Methodology applicability and quantification

A methodology states the conditions under which it applies. `applicable` checks a project against them and flags a
superseded version. Quantification then follows the standard structure:

  gross = baseline − project − leakage
  net = gross × (1 − uncertainty deduction)
  buffer = net × buffer share  (withheld for reversal risk in nature-based projects)
  potentially issuable = net − buffer

Every quantity is labelled ESTIMATED.

```python
from quflow_environment.carbon import Methodology, CarbonProject, quantify
m = Methodology("AR-ILL-1", "illustrative standard", "2.0", {"min_area_ha": (50, 1e6), "land_use_before": "degraded grassland"}, "b", "a", "l",
                "stock change", ["forest_inventory", "satellite_land_cover"], "conservative", "periodic", "2025-01-01")
print(m.applicable({"min_area_ha": 1200, "land_use_before": "degraded grassland"}))
print(m.applicable({"min_area_ha": 30, "land_use_before": "natural forest"}))
q = quantify(12000, 1500, 600, 0.10, 0.15)
print(q)
print("by hand:", 12000 - 1500 - 600, (12000 - 1500 - 600) * 0.9, (12000 - 1500 - 600) * 0.9 * 0.15, (12000 - 1500 - 600) * 0.9 * 0.85)
```

*Verified output (executed at build, 0.00s):*

```text
{'applicable': True, 'fails': [], 'methodology': 'AR-ILL-1 v2.0 (illustrative standard)', 'superseded': False}
{'applicable': False, 'fails': ['min_area_ha=30 outside (50, 1000000.0)', "land_use_before='natural forest' (required 'degraded grassland')"], 'methodology': 'AR-ILL-1 v2.0 (illustrative standard)', 'superseded': False}
{'gross_t': 9900, 'net_after_uncertainty_t': 8910.0, 'buffer_t': 1336.5, 'potentially_issuable_t': 7573.5, 'evidence': 'ESTIMATED', 'note': 'an estimate; only an independent verification establishes a verified quantity'}
by hand: 9900 8910.0 1336.5 7573.5
```

The second project fails on two counts. It is too small, and it would convert natural forest, which the illustrative
methodology does not allow. Afforesting a natural habitat is also a biodiversity harm, as Chapter 17 shows.

### 10.3 MRV: evidence before verification

`MRV` tracks the evidence the methodology requires for each monitoring period. Verification can be recorded only when
the evidence is complete and quality-checked, and only by an accredited organisation that is not the proponent:

```python
from quflow_environment.carbon import MRV, EvidenceItem
from quflow_environment.exceptions import AuthorisationError
p = CarbonProject("cp-1", "GreenRoots (synthetic)", "site A (synthetic)", "afforestation", 1200, "AR-ILL-1", "2.0", estimated_t={2027: 8000})
mrv = MRV(p, m)
mrv.add(EvidenceItem("forest_inventory", "MP1", "plots_2027.csv", quality_checked=True))
print(mrv.completeness("MP1"))
for args in [("MP1", "auditor", "GreenRoots (synthetic)", True, 2027, 7600), ("MP1", "auditor", "VVB-X (synthetic)", True, 2027, 7600)]:
    try:
        mrv.verify(*args)
    except (AuthorisationError, ValidationError) as e:
        print("refused:", type(e).__name__, e)
mrv.add(EvidenceItem("satellite_land_cover", "MP1", "landcover_2027.tif", quality_checked=True))
rec = mrv.verify("MP1", "lead verifier", "VVB-X (synthetic)", True, 2027, 7600, ["survival lower in plot block 3"])
print("verified:", rec["verified_t"], "of", rec["estimated_t"], "estimated; findings:", rec["findings"])
```

*Verified output (executed at build, 0.00s):*

```text
{'period': 'MP1', 'required': ['forest_inventory', 'satellite_land_cover'], 'missing': ['satellite_land_cover'], 'unchecked': [], 'ready_for_verifier': False}
refused: AuthorisationError the project proponent cannot verify its own project
refused: ValidationError evidence incomplete for MP1: missing ['satellite_land_cover'], unchecked []
verified: 7600 of 8000 estimated; findings: ['survival lower in plot block 3']
```

The verifier found 7,600 t against an estimate of 8,000 t. The project now holds two separate numbers, and they never
merge: `estimated_t` and `verified_t`.

### 10.4 The credit ledger: imported, never created

Credits enter QUFlow only from a registry record. Issuance above the verified quantity is refused, serial ranges must
not overlap, a retired serial cannot be retired again, and reversals are compensated from the buffer:

```python
from quflow_environment.carbon import CreditLedger
from quflow_environment.exceptions import StateTransitionError
C = CreditLedger()
try:
    C.import_issuance("REG-A", p, 2027, 1, 8000, "ISS-001")
except ScientificIntegrityError as e:
    print("refused:", e)
blk = C.import_issuance("REG-A", p, 2027, 1, 7600, "ISS-001")["id"]
buf = C.mark_buffer(blk, 1140)
rest = [b for b in C.blocks if C.blocks[b]["status"] == "ISSUED"][0]
sold = C.transfer(rest, 3000, "Buyer Co (synthetic)", "TRF-01")
ret = C.retire(sold, 1000, "Buyer Co 2027 claim", "RET-01")
try:
    C.retire(ret, 1000, "again", "RET-02")
except StateTransitionError as e:
    print("refused:", e)
print(C.reversal("cp-1", 2027, 400, buf, "REV-01"))
print(C.summary())
```

*Verified output (executed at build, 0.00s):*

```text
refused: issuance of 8000 for cp-1/2027 would exceed the verified quantity 7600 (already 0); estimates are never credits
refused: block REG-A:cp-1:2027:1141-2140 is already retired (each serial can be retired once)
{'cancelled_from_buffer': 400, 'uncompensated': 0}
{'by_status': {'ISSUED': 3460, 'TRANSFERRED': 2000, 'RETIRED': 1000, 'CANCELLED_REVERSAL': 400, 'BUFFER': 740}, 'note': 'issued ≠ retired: only retired credits can back a claim, and only for the stated beneficiary'}
```

The final state can be read straight from the ledger:

| Status | Credits |
|---|---|
| Still issued, with the proponent | 3,460 |
| Transferred to the buyer and not yet retired | 2,000 |
| Retired for the buyer's claim | 1,000 |
| Buffer (1,140 withheld, less 400 cancelled for a reversal) | 740 |
| Cancelled for the reversal | 400 |

Only the 1,000 retired credits can support a claim, and only for the named beneficiary.

### 10.5 Double counting, finance and integrity

Three further checks complete the picture:

- **Double counting:** the same project and vintage issued on two registries, or used for a country's NDC and also
  transferred internationally without a corresponding adjustment.
- **Project finance:** costs against the credits a project might deliver, discounted, with a break-even price.
- **Integrity review:** the §6.10 safeguards, listing every one that lacks evidence.

```python
from quflow_environment.carbon import double_counting, project_finance, integrity_review, market_summary
print(double_counting([{"project": "cp-1", "vintage": 2027, "registry": "REG-A"}, {"project": "cp-1", "vintage": 2027, "registry": "REG-B"},
                       {"project": "cp-2", "vintage": 2027, "registry": "REG-A", "counted_in_ndc": True, "used_for_international_transfer": True}]))
fin = project_finance({"development": 250000, "monitoring": 20000, "verification": 30000, "registry": 5000}, [8000, 9000, 9500, 9500, 9500],
                      12, 0.10, issuance_lag_yr=1, buffer_share=0.15, delivery_risk=0.10)
print({k: round(v, 1) if isinstance(v, float) else v for k, v in fin.items()})
for risk in (0.0, 0.1, 0.3):
    f2 = project_finance({"development": 250000, "monitoring": 20000, "verification": 30000, "registry": 5000}, [8000, 9000, 9500, 9500, 9500],
                         12, 0.10, 1, 0.15, 1, risk)
    print(f"  delivery risk {risk:.0%}: break-even {f2['break_even_price']:.2f} USD/t, NPV at 12 USD/t {f2['npv']:,.0f}")
ir = integrity_review(p)
print(f"safeguards evidenced {ir['safeguards_evidenced']}/13; missing {ir['missing'][:5]} …; verification ratio {ir['verification_ratio']:.2f}")
print(market_summary([{"category": "afforestation", "vintage": 2027, "issued": 7600, "retired": 1000}], {"low": 8, "high": 25})["price_scenarios"])
```

*Verified output (executed at build, 0.00s):*

```text
[{'project': 'cp-1', 'vintage': 2027, 'registries': ['REG-A', 'REG-B'], 'issue': 'double issuance'}, {'project': 'cp-2', 'vintage': 2027, 'issue': 'Article 6 transfer without corresponding adjustment'}]
{'npv': -172781.5, 'pv_costs': 458493.3, 'pv_credit_volume': 23809.3, 'break_even_price': 19.3, 'price_label': 'scenario price, not a market quote', 'assumptions': {'issuance_lag_yr': 1, 'buffer_share': 0.15, 'delivery_risk': 0.1, 'rate': 0.1}}
  delivery risk 0%: break-even 17.33 USD/t, NPV at 12 USD/t -141,036
  delivery risk 10%: break-even 19.26 USD/t, NPV at 12 USD/t -172,782
  delivery risk 30%: break-even 24.76 USD/t, NPV at 12 USD/t -236,273
safeguards evidenced 0/13; missing ['additionality', 'baseline_integrity', 'permanence', 'leakage', 'double_counting'] …; verification ratio 0.95
{'low': {'usd_per_t': 8, 'label': 'MODELLED SCENARIO, not an executable quote'}, 'high': {'usd_per_t': 25, 'label': 'MODELLED SCENARIO, not an executable quote'}}
```

How to read the finance result:

- The break-even price is the price at which the present value of credit revenue equals the present value of costs.
- At 12 USD/t the project loses money in every case. Even with full delivery, the break-even price is 17.3 USD/t.
- Raising the delivery risk from 0% to 30% raises the break-even price by about 43% (1/0.7), to 24.8 USD/t.
- A developer who plans on the estimate alone, with no buffer and no delivery risk, would understate the price the
  project needs.

Every price is labelled a **scenario**, never a quote.

The integrity review shows how much is missing for this synthetic project. Quantity is not quality: a project can have
verified tonnes and still lack evidence of land rights, community engagement or benefit-sharing.

**Labs:** Use case 10 (labs 451–500) quantifies projects, runs MRV completeness and verification refusals, operates the
credit ledger, detects double counting, and analyses project finance under delivery risk.


---

# Part 5 — Module D: conservation and biodiversity resource optimisation (§7)

## Chapter 11 — Species distributions and spatial prioritisation

### 11.1 The synthetic landscape

The teaching landscape is an 8 × 8 grid of 1 km² planning units. Each unit has:

- forest and wetland habitat scores;
- a cost;
- a threat score;
- a tenure: public, existing protected area, or community land with or without recorded consent.

Six invented species prefer either forest or wetland. Two habitat features complete the list of what the plan must
represent.

```python
import numpy as np
from quflow_environment.conservation import landscape, generalise
Lnd = landscape(8, 6, 1)
U = Lnd["units"]
from collections import Counter
print("units:", len(U), "| tenure:", dict(Counter(u["tenure"] for u in U)), "| community with consent:", sum(1 for u in U if u["consent"]))
print({f: len(v) for f, v in Lnd["features"].items()}, "units hold each feature")
print("sensitive location, as shown to an unauthorised user:", tuple(round(v, 4) for v in generalise(-1.23456, 36.98765, 0.1)),
      "| exact for a permitted user:", generalise(-1.23456, 36.98765, 0.1, permitted=True))
```

*Verified output (executed at build, 0.00s):*

```text
units: 64 | tenure: {'protected': 6, 'public': 48, 'community': 10} | community with consent: 5
{'sp0': 28, 'sp1': 10, 'sp2': 15, 'sp3': 6, 'sp4': 14, 'sp5': 4, 'forest_habitat': 39, 'wetland_habitat': 14} units hold each feature
sensitive location, as shown to an unauthorised user: (-1.25, 36.95) | exact for a permitted user: (-1.23456, 36.98765)
```

**Sensitive locations.** Exact coordinates of threatened species can guide poachers and collectors, so `generalise`
returns the centre of a coarse cell unless the user is explicitly permitted. The API applies the same rule, at 0.5°,
to every request without that permission (Chapter 20).

### 11.2 Species distribution models

A species distribution model (SDM) relates known presences to environmental conditions and predicts **relative habitat
suitability** elsewhere. The SDK fits a logistic regression by Newton–Raphson:

  P(presence | x) = 1 / (1 + exp(−(β₀ + βᵀ z))),  z = standardised covariates

Model quality is measured by the **AUC**: the probability that a random presence scores higher than a random
background point.

```python
from quflow_environment.conservation import SDM
from quflow_environment.guardrails import biodiversity_claim
from quflow_environment.exceptions import GuardrailViolation
rng = np.random.default_rng(3)
X = rng.normal(size=(400, 2))                      # e.g. standardised rainfall and elevation (synthetic)
true_p = 1 / (1 + np.exp(-(-1.0 + 2.0 * X[:, 0] - 1.0 * X[:, 1])))
y = (rng.random(400) < true_p).astype(int)
train, test = slice(0, 300), slice(300, 400)
sdm = SDM().fit(X[train], y[train])
s = sdm.suitability(X[test])
print("coefficients (intercept, rain, elevation):", np.round(sdm.w, 3), "| true on standardised scale ≈ (−1, 2, −1)")
print(f"test AUC {SDM.auc(s['suitability'], y[test]):.3f}; evidence {s['evidence']}; {s['note']}")
try:
    biodiversity_claim("suitability", "presence")
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
coefficients (intercept, rain, elevation): [-1.257  2.289 -0.99 ] | true on standardised scale ≈ (−1, 2, −1)
test AUC 0.787; evidence MODELLED; relative habitat suitability; not confirmed species presence
refused: §22.3: modelled habitat suitability is not confirmed species presence
```

The fitted coefficients are near the true ones, and the test AUC (about 0.79) shows reasonable discrimination. An AUC
of 0.5 would be no better than chance. The output is still
MODELLED suitability. A cell with suitability 0.9 may have no individuals of the species at all, because of hunting,
disease, dispersal barriers or chance. Presence is established by survey.

Real presence-only data also suffer from sampling bias: records cluster near roads and research stations. Background
points should be drawn with the same bias, and spatially blocked cross-validation should be used. The labs show how a
random train/test split overstates AUC when samples are spatially clustered.

### 11.3 Systematic conservation planning: the minimum-set problem

Choose planning units x_u ∈ {0, 1} to:

  minimise Σ_u cost_u x_u
  subject to Σ_u a_{f,u} x_u ≥ t_f × Σ_u a_{f,u} for every feature f (representation targets)
       x_u = 1 for existing protected areas (lock-in)
       x_u = 0 for community land without recorded consent

This is the formulation behind Marxan-style planning. The key idea is **complementarity**: a unit is valuable for what
it **adds** to the features not yet represented, not for its species count. The naive alternative ranks units by
species richness and adds them until all targets are met:

```python
from quflow_environment.conservation import prioritise, richness_ranking
T = {f: 0.3 for f in Lnd["features"]}
opt = prioritise(Lnd, T)
naive = richness_ranking(Lnd, T)
print(f"complementarity (MILP): {opt['status']}, {len(opt['selected'])} units, cost {opt['cost']:.2f}")
print(f"richness ranking:       met={naive['met']}, {len(naive['selected'])} units, cost {naive['cost']:.2f}")
print(f"saving {1 - opt['cost'] / naive['cost']:.1%}; every target met: {all(v >= 0.3 - 1e-9 for v in opt['representation'].values())}")
print("community units excluded (no consent):", len(opt["excluded_community_units"]), "| community units selected (all with consent):", opt["community_units_selected"])
```

*Verified output (executed at build, 0.29s):*

```text
complementarity (MILP): OPTIMAL, 16 units, cost 34.23
richness ranking:       met=True, 16 units, cost 43.20
saving 20.8%; every target met: True
community units excluded (no consent): 5 | community units selected (all with consent): ['u3_0', 'u4_0']
```

Both plans start from the same locked-in protected areas and use the same 16 units here. The MILP meets every 30%
target at about 21% lower cost, with an optimality proof. Richness ranking favours units rich in species regardless of
their cost and of what earlier picks already represent. Across ten landscape seeds the saving ranges from about 19% to
49%.

An earlier version of the richness baseline ignored the protected-area lock-in, so it could choose cheaper land the
MILP was not allowed to skip. That made the comparison unfair: it appeared to show only a 5% saving, and on some
seeds the "naive" plan even looked cheaper than the optimum. The 1,000-lab build exposed it. The baseline now obeys
the same rules, and regression test `test_regression_richness_baseline_obeys_lock_in_and_is_never_cheaper` checks ten
seeds. The lesson is general: a baseline must face the same constraints as the method it is compared with.

### 11.4 When targets cannot be met

If community land is excluded entirely, can 95% of every feature still be represented? The answer must come from the
solver with a proof, not from quietly lowering the target or including land without consent:

```python
hard = prioritise(Lnd, {f: 0.95 for f in Lnd["features"]}, "exclude")
print(hard["status"], "|", hard["note"])
print("conflicting rules:", [(c["constraint"], c["kind"]) for c in hard["why"]["iis"]])
fh = Lnd["features"]["forest_habitat"]; tenure = {u["id"]: u["tenure"] for u in U}
print(f"share of forest habitat on community land: {sum(v for k, v in fh.items() if tenure[k] == 'community') / sum(fh.values()):.1%}")
```

*Verified output (executed at build, 0.08s):*

```text
INFEASIBLE | targets cannot be met with the land available under community_mode='exclude' (10 community units unavailable); this is reported, not overridden
conflicting rules: [('target[forest_habitat]', 'policy')]
share of forest habitat on community land: 18.9%
```

The IIS has a single member, the forest-habitat target. Even selecting every available unit cannot reach 95% of it,
because about 19% of the forest habitat lies on community land, which "exclude" mode removes. The result tells the
planner exactly which target needs either community partnership or a revised ambition. Neither choice is the
optimiser's to make.

### 11.5 A fixed budget

When money is fixed, the question changes to "how much of each target can we reach?". The budget becomes a hard
constraint, and the objective maximises the summed share of targets met:

```python
locked = sum(u["cost"] for u in U if u["tenure"] == "protected")
print(f"cost of the existing protected areas (locked in): {locked:.2f}")
for b in (10, 20, 30):
    rb = prioritise(Lnd, T, budget=b)
    if rb["status"] == "INFEASIBLE":
        print(f"  budget {b}: INFEASIBLE; conflict between {sorted({c['kind'] for c in rb['why']['iis']})} constraints:",
              [c["constraint"] for c in rb["why"]["iis"]][-3:])
        continue
    print(f"  budget {b}: cost used {rb['cost']:.2f}, targets fully met {sum(1 for v in rb['representation'].values() if v >= 0.3 - 1e-9)}/{len(T)}, "
          f"lowest representation {min(rb['representation'].values()):.1%}")
```

*Verified output (executed at build, 1.11s):*

```text
cost of the existing protected areas (locked in): 14.69
  budget 10: INFEASIBLE; conflict between ['legal', 'physical'] constraints: ['lock[u1_1]', 'lock[u1_2]', 'budget']
  budget 20: cost used 19.92, targets fully met 0/8, lowest representation 9.7%
  budget 30: cost used 29.83, targets fully met 4/8, lowest representation 24.6%
```

A budget smaller than the cost of the existing protected areas is INFEASIBLE. The lock-in is a legal constraint, so the
optimiser will not "save money" by de-designating a protected area. The IIS names the lock-ins and the budget. As the
budget grows, more targets are met in full, and the lowest representation rises.

**Labs:** Use case 11 (labs 501–550) fits SDMs and computes AUC by hand, formulates the minimum-set MILP, compares it
with richness ranking, and explores consent modes and budgets.

## Chapter 12 — Connectivity, patrols and restoration

### 12.1 Least-cost corridors

Animals move more easily through some land covers than others. A **resistance surface** assigns each cell a cost of
crossing. The least-cost path between two habitat patches minimises

  Σ over steps of ½ (R_i + R_j) × step length

and is found with Dijkstra's algorithm on the 8-connected grid:

```python
from quflow_environment.conservation import least_cost_corridor
R = np.ones((7, 9)); R[:, 4] = 50.0; R[3, 4] = 3.0            # a fence across the whole landscape, with one culvert
c = least_cost_corridor(R, (0, 0), (6, 8))
print(f"cost {c['cost']:.2f}, {c['length_cells']} cells; crosses the fence at {[p for p in c['path'] if p[1] == 4]}")
R2 = R.copy(); R2[3, 4] = 50.0
c2 = least_cost_corridor(R2, (0, 0), (6, 8))
print(f"without the culvert: cost {c2['cost']:.2f}; crossing at {[p for p in c2['path'] if p[1] == 4]}")
```

*Verified output (executed at build, 0.00s):*

```text
cost 12.49, 9 cells; crosses the fence at [(3, 4)]
without the culvert: cost 59.49; crossing at [(3, 4)]
```

With the culvert, the path goes through it at a cost of about 12.5. Without the culvert, the cheapest crossing is still
at row 3, the shortest way over the fence, but crossing now costs about 59.5. The difference measures what the culvert
is worth for connectivity in this model.

The first version of this example had a fence with open ends, and the path simply went around it, so the culvert had
no value. The lesson stands: what a crossing structure is worth depends on whether the barrier can be bypassed. It is still **modelled**
connectivity: the resistance values are assumptions, and the result is not observed movement.

### 12.2 Probability of connectivity

The probability of connectivity index (PC) summarises a whole patch network:

  PC = Σᵢ Σⱼ aᵢ aⱼ p*ᵢⱼ / A²

- aᵢ is the area of patch i.
- A is the landscape area.
- p*ᵢⱼ is the highest product of step probabilities along any path between i and j.
- Each step has probability exp(−d / dispersal distance).

Removing a patch and recomputing PC shows how important that patch is to the network:

```python
from quflow_environment.conservation import connectivity
patches = {"A": (0, 0, 40), "B": (3, 0, 10), "C": (6, 0, 35), "D": (6, 5, 20), "E": (14, 3, 25)}
base = connectivity(patches, 4.0, 400.0)
print(f"PC {base['PC']:.5f}, components {base['components']}, links {base['links']}")
for p in patches:
    rest = {k: v for k, v in patches.items() if k != p}
    d = connectivity(rest, 4.0, 400.0)
    print(f"  remove {p}: PC {d['PC']:.5f} ({d['PC'] / base['PC'] - 1:+.1%}), components {d['components']}")
```

*Verified output (executed at build, 0.00s):*

```text
PC 0.03302, components 3, links 2
  remove A: PC 0.01675 (-49.3%), components 3
  remove B: PC 0.02406 (-27.1%), components 4
  remove C: PC 0.01939 (-41.3%), components 3
  remove D: PC 0.03052 (-7.6%), components 2
  remove E: PC 0.02911 (-11.8%), components 2
```

Patch B is small (10 units of area), but removing it cuts PC by more than its area alone would suggest. It is the
**stepping stone** between A and C. Patches D and E are isolated beyond the dispersal distance of 4 km, so they contribute only their own area terms. The
network has three components: A–B–C, D and E.

### 12.3 Ranger patrols

Patrol planning is a MILP:

- rangers are assigned to sectors and days;
- each patrol has at least two rangers, for safety;
- each patrol includes the qualification its sector requires, such as first aid or tracking;
- a ranger works at most one sector per day and at most a maximum number of days;
- the objective maximises the threat covered.

```python
from quflow_environment.conservation import patrol_schedule
rangers = {"r1": {"quals": {"first_aid"}, "max_days": 3}, "r2": {"quals": set(), "max_days": 3}, "r3": {"quals": {"tracking"}, "max_days": 2},
           "r4": {"quals": {"first_aid", "tracking"}, "max_days": 3}}
sectors = {"north": {"threat": 0.9, "requires": {"first_aid"}}, "river": {"threat": 0.6, "requires": {"tracking"}},
           "east": {"threat": 0.4}, "gorge": {"threat": 0.8, "access": False}}
ps = patrol_schedule(rangers, sectors, 3)
print(ps["status"], "| threat covered", round(ps["threat_covered"], 2), "| unpatrolled", round(ps["unpatrolled_threat"], 2), "| no access:", ps["no_access"])
for d, plan in ps["plan"].items():
    print(f"  day {d}: {plan}")
```

*Verified output (executed at build, 0.14s):*

```text
OPTIMAL | threat covered 3.9 | unpatrolled 4.2 | no access: ['gorge']
  day 0: {'north': ['r1', 'r3'], 'river': ['r2', 'r4']}
  day 1: {'north': ['r1', 'r4'], 'river': ['r2', 'r3']}
  day 2: {'north': ['r1', 'r2']}
```

Four rangers can staff at most two pairs a day, so at most two sectors are patrolled each day:

- **North and river.** These are the highest-threat accessible sectors, and they are covered whenever the rest days
  allow.
- **The gorge.** It has no access, so it is listed separately. It is not silently counted as covered.
- **Unpatrolled threat.** The plan reports it rather than hiding it. Adding a ranger or improving gorge access are
  decisions for the agency.

### 12.4 Restoration outcomes

Hectares planted are not restoration success. The SDK reports effective area (planted × survival) and condition, and
labels the evidence by whether survival was measured:

```python
from quflow_environment.conservation import restoration_outcomes
for surv, mon in ((0.85, False), (0.45, True)):
    r = restoration_outcomes(500, surv, 0.4, 0.2, mon)
    print(f"  planted {r['planted_ha']} ha, survival {surv:.0%} → effective {r['effective_ha']:.0f} ha, condition {r['condition_after']:.2f}; evidence {r['evidence']}")
try:
    biodiversity_claim("planted_ha", "restored")
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
  planted 500 ha, survival 85% → effective 425 ha, condition 0.54; evidence ESTIMATED (planned; survival assumed)
  planted 500 ha, survival 45% → effective 225 ha, condition 0.38; evidence OBSERVED (field-monitored survival)
refused: §22.3: hectares planted are not successful ecological restoration
```

The planned 85% survival is an assumption. The measured 45% is an observation, and it nearly halves the effective
area.

**Labs:** Use case 12 (labs 551–600) builds Dijkstra corridors, computes PC and patch importance, formulates patrol
MILPs, and reports restoration honestly.


---

# Part 6 — Module E: water systems intelligence and optimisation (§8)

## Chapter 13 — Hydrology, extremes and reservoirs

### 13.1 A conceptual rainfall–runoff model

The demonstration basin covers 2,500 km² (synthetic). Its monthly rainfall comes from one cell of the synthetic
observed grid, and its potential evapotranspiration (PET) has a seasonal cycle. The **bucket model** turns rainfall
into river flow, all in mm per month. In each step:

1. Rain fills the soil store: S ← S + P.
2. Water above the capacity S_max is **saturation excess**: e = max(0, S − S_max), and S ← S − e.
3. The soil loses actual evapotranspiration, which is limited by the moisture available: AET = PET × S / S_max.
4. The excess enters a linear reservoir R, which releases Q = R / k each step.

Two parameters, S_max and k, control the response. The **order** of steps 2 and 3 matters. An early version evaporated
before removing the excess, which let AET exceed PET when the store was over-full and produced too little runoff.
Regression test `test_regression_bucket_runoff_coefficient_realistic` guards the corrected order.

```python
import numpy as np
from quflow_environment import demo
from quflow_environment.water import bucket_model, calibrate, nse, water_balance
s, B = demo.basin_series(), demo.BASIN
q = bucket_model(s["rain_mm"], s["pet_mm"], B["smax"], B["k"])
print(f"rain {s['rain_mm'].sum() / 30:.0f} mm/yr, runoff {q.sum() / 30:.0f} mm/yr, runoff coefficient {q.sum() / s['rain_mm'].sum():.2f}")
print("first year, monthly runoff (mm):", np.round(q[:12], 1))
```

*Verified output (executed at build, 0.03s):*

```text
rain 1108 mm/yr, runoff 384 mm/yr, runoff coefficient 0.35
first year, monthly runoff (mm): [  0.    0.  106.   64.2  42.3  21.2  10.6   5.3   2.6  60.1  54.5  60.3]
```

About 35% of the rainfall becomes runoff, which is within the range of humid tropical basins. In January and February
the soil store absorbs all the rain, so there is no runoff. Once the store fills in March, runoff jumps to 106 mm. After
the long rains it recedes by half each month (42, 21, 10.6, 5.3, 2.6 mm), because the linear reservoir releases 1/k of
its content per step with k = 2.

### 13.2 Calibration and split-sample validation

The **Nash–Sutcliffe efficiency** compares a simulation with observations:

  NSE = 1 − Σ (sim − obs)² / Σ (obs − mean(obs))²

NSE = 1 is a perfect fit. NSE = 0 means the model is no better than always predicting the mean.

Calibration searches S_max and k on the first 60% of the record. The model is then **validated** on the remaining 40%,
which it has not seen. Below, the "observed" flows are the model run with the true parameters plus 15% multiplicative
noise. That makes this a synthetic test of whether calibration recovers known parameters:

```python
rng = np.random.default_rng(7)
obs_q = q * np.exp(rng.normal(0, 0.15, len(q)))
c = calibrate(s["rain_mm"], s["pet_mm"], obs_q)
print(f"recovered S_max {c['smax']:.0f} (true {B['smax']:.0f}), k {c['k']} (true {B['k']:.0f}); NSE calibration {c['nse_calibration']:.3f}, validation {c['nse_validation']:.3f}")
```

*Verified output (executed at build, 0.32s):*

```text
recovered S_max 160 (true 150), k 2 (true 2); NSE calibration 0.972, validation 0.976
```

The parameters are recovered approximately: S_max 160 against 150, and k exactly. The validation NSE is as high as the
calibration NSE, so the model has not been over-fitted.

With real data the validation score is usually lower, and a large drop signals over-fitting or a change in the
catchment. Acceptable NSE thresholds depend on purpose. A flood-forecasting model and a long-term water-resources
model need different accuracy.

### 13.3 The water balance

Over a period, P − ET − Q − ΔS − abstraction should be close to zero. An unclosed balance points to a missing term,
such as unmetered abstraction or groundwater exchange, or to a measurement error. The SDK reports the residual and
never forces the balance to close:

```python
print(water_balance(1108, 650, 384, 20, 30))
print(water_balance(1108, 520, 384, 0, 0))
```

*Verified output (executed at build, 0.00s):*

```text
{'residual': 24, 'residual_share_of_P': 0.021660649819494584, 'closed': True, 'unit': 'mm', 'note': 'an unclosed balance points to missing terms or measurement errors; it is reported, not forced to close'}
{'residual': 204, 'residual_share_of_P': 0.18411552346570398, 'closed': False, 'unit': 'mm', 'note': 'an unclosed balance points to missing terms or measurement errors; it is reported, not forced to close'}
```

The first balance closes within 5% of rainfall (a residual of 24 mm, 2.2%). The second leaves 204 mm (18%)
unexplained, which should prompt questions, not adjustment.

### 13.4 Flood frequency: Gumbel by the method of moments

The annual maxima of the inflow are fitted with a Gumbel distribution:

  β = s √6 / π,  μ = x̄ − 0.5772 β,  x_T = μ − β ln(−ln(1 − 1/T))

A **T-year** flood has probability 1/T of being exceeded **in any year**. It is not a flood that comes once every T
years. Over 30 years, the chance of at least one 100-year flood is 1 − 0.99³⁰ ≈ 26%.

```python
from quflow_environment.water import gumbel, sequent_peak, simulate_reservoir, check_flow_units
inflow = q * B["area_km2"] / 1000          # mm over 2,500 km² → million m³ (MCM) per month
ann_max = [inflow[i * 12:(i + 1) * 12].max() for i in range(30)]
g = gumbel(ann_max)
print({T: round(v, 1) for T, v in g["levels"].items()}, "MCM/month; largest in the 30-year record:", round(max(ann_max), 1))
print(f"P(at least one 100-year event in 30 years) = {1 - 0.99 ** 30:.1%}")
print(g["note"])
```

*Verified output (executed at build, 0.00s):*

```text
{2: np.float64(272.4), 10: np.float64(456.0), 25: np.float64(548.4), 50: np.float64(616.9), 100: np.float64(685.0)} MCM/month; largest in the 30-year record: 524.1
P(at least one 100-year event in 30 years) = 26.0%
a T-year level has probability 1/T of being exceeded in any year; estimates beyond ~2× the record length are very uncertain
```

### 13.5 Unit plausibility

Converting runoff depth to volume needs the catchment area: 1 mm over 1 km² = 1,000 m³. `check_flow_units` converts a
mean flow back to a runoff depth. A depth larger than the rainfall means the declared unit is wrong. A common example
is a series in m³/s that is really in litres per second:

```python
from quflow_environment.exceptions import ScientificIntegrityError
mean_m3s = inflow.mean() * 1e6 / (30.4375 * 86400)
print(f"mean inflow {mean_m3s:.1f} m3/s →", check_flow_units([mean_m3s], "m3/s", 2500, 1108))
try:
    check_flow_units([mean_m3s * 1000], "m3/s", 2500, 1108)      # a series in L/s mislabelled as m3/s
except ScientificIntegrityError as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.00s):*

```text
mean inflow 30.4 m3/s → {'runoff_mm_yr': 383.79395480931305, 'runoff_coefficient': 0.3463844357484775, 'plausible': True}
refused: mean flow implies 383794 mm/yr of runoff from a catchment with 1108 mm/yr of rain: check the declared unit 'm3/s'
```

### 13.6 Reservoir sizing and simulation

The **sequent peak** algorithm finds the smallest storage that could supply a constant draft through the record. It
runs the deficit accumulator K_t = max(0, K_{t−1} + draft − inflow_t) twice through the record and takes the maximum.

**Simulation** then shows how an existing reservoir performs. The environmental flow is released **first**, because it
is a requirement, not a leftover. Demand comes second, and spill occurs above capacity.

```python
print(f"storage needed for 65 MCM/month (55 demand + 10 environmental flow): {sequent_peak(inflow, 65):.0f} MCM; for 45: {sequent_peak(inflow, 45):.0f} MCM")
sim = simulate_reservoir(inflow, B["reservoir_mcm"], [55] * 360, [10] * 360, 240)
print(f"existing 400 MCM reservoir, demand 55: reliability {sim['reliability']:.1%}, environmental flow met {sim['env_flow_compliance']:.1%} of months, "
      f"minimum storage {sim['min_storage']:.0f}")
for d in (40, 45, 50, 55, 60):
    print(f"  demand {d}: reliability {simulate_reservoir(inflow, 400, [d] * 360, [10] * 360, 240)['reliability']:.1%}")
```

*Verified output (executed at build, 0.02s):*

```text
storage needed for 65 MCM/month (55 demand + 10 environmental flow): 1221 MCM; for 45: 649 MCM
existing 400 MCM reservoir, demand 55: reliability 82.8%, environmental flow met 90.6% of months, minimum storage 0
  demand 40: reliability 92.5%
  demand 45: reliability 89.2%
  demand 50: reliability 85.3%
  demand 55: reliability 82.8%
  demand 60: reliability 78.9%
```

To supply 65 MCM a month without failure through this record would need about 1,220 MCM of storage, three times the
existing 400. The existing reservoir therefore fails in about 17% of months at a demand of 55. The reliability–demand
curve is the trade-off a utility negotiates.

The environmental flow is met in about 91% of months. The release is limited only by the water physically available,
which means storage dropping to the dead level in the driest months. A real operating rule would cut demand **before**
the store empties. The allocation LP in Chapter 14 does that.

### 13.7 Sector demand

Demand is built up by sector, with every assumption stated:

- **Domestic:** population × litres per person per day.
- **Irrigation:** area × (crop ET − effective rain) / efficiency.
- **Industrial:** a daily volume.
- **Leakage:** added to the supply requirement and reported separately.

```python
from quflow_environment.water import sector_demand
sd = sector_demand(400_000, 80, 0.03, 10, 4000, 900, 350, 0.65, 8000, 0.25)
y0, y10 = sd["by_year"][0], sd["by_year"][10]
print({k: round(v, 2) for k, v in y0.items()})
print(f"year 10 total {y10['total_mcm']:.2f} MCM; assumptions {sd['assumptions']}")
```

*Verified output (executed at build, 0.00s):*

```text
{'year': 0, 'domestic_mcm': 11.68, 'domestic_supply_incl_leakage_mcm': 15.57, 'irrigation_mcm': 33.85, 'industrial_mcm': 2.92, 'total_mcm': 52.34}
year 10 total 57.70 MCM; assumptions {'lpcd': 80, 'growth': 0.03, 'crop_et_mm': 900, 'effective_rain_mm': 350, 'irrigation_efficiency': 0.65, 'leakage_share': 0.25}
```

With 25% leakage, the utility must supply 15.6 MCM to deliver 11.7 MCM to homes. Irrigation is the largest single
demand: 4,000 ha × (900 − 350) mm / 0.65 efficiency.

**Labs:** Use case 13 (labs 601–650) codes the bucket model, calibrates and validates it, closes water balances, fits
Gumbel, runs sequent peak, simulates reservoirs, and builds sector demand.

## Chapter 14 — Allocation, networks and water quality

### 14.1 Basin allocation as an LP

Monthly decision variables cover deliveries d[u, t], storage S_t, environmental release and spill:

  S_t = S_{t−1} + inflow_t − Σ_u d[u, t] − env_t − spill_t   (mass balance, physical)
  env_t + spill_t ≥ E_t   (environmental flow, **legal**)
  d[u, t] ≥ licensed share × demand[u, t]   (licence, **legal**)
  dead ≤ S_t ≤ capacity
  maximise Σ priority_u × d[u, t]

The environmental flow and the licences are hard rules. When inflow falls, the LP takes the shortage from the
lowest-priority use **above** its licensed minimum. When even the minimums cannot be met, the answer is INFEASIBLE,
with the conflicting rules named. The water authority then decides the restrictions:

```python
from quflow_environment.water import allocate
base = [70, 60, 45, 30, 22, 18, 20, 35, 80, 95, 90, 75]
for f in (1.0, 0.6, 0.3):
    r = allocate(12, {"reservoir": [x * f for x in base]}, {"capacity": 400, "initial": 240, "dead": 20}, demo.water_users(), [10] * 12)
    if r["status"] == "INFEASIBLE":
        kinds = sorted({c["kind"] for c in r["why"]["iis"]})
        print(f"inflow ×{f}: INFEASIBLE; {len(r['why']['iis'])} conflicting constraints of kinds {kinds}; {r['note']}")
        continue
    print(f"inflow ×{f}: {r['status']}; shortage MCM {({k: round(v, 1) for k, v in r['shortage_mcm'].items() if k != 'hydro_tailwater'})}; "
          f"environmental flow met: {r['env_compliance']}; lowest storage {min(r['storage']):.0f}")
```

*Verified output (executed at build, 0.52s):*

```text
inflow ×1.0: OPTIMAL; shortage MCM {'municipal': 0.0, 'irrigation': 0.0, 'industry': 0.0}; environmental flow met: True; lowest storage 20
inflow ×0.6: PARTIAL; shortage MCM {'municipal': 0.0, 'irrigation': 115.0, 'industry': 0.0}; environmental flow met: True; lowest storage 20
inflow ×0.3: INFEASIBLE; 57 conflicting constraints of kinds ['legal', 'physical']; licensed minimums and environmental flows cannot all be met with this inflow; the authority decides restrictions
```

The three inflow levels give three different answers:

- **Normal inflow:** every demand is met.
- **40% less inflow:** irrigation absorbs a 115 MCM shortage. The municipal supply, the industrial supply, the licensed
  minimum for irrigation and the environmental flow all hold.
- **70% less inflow:** the minimums themselves conflict with the water available. The IIS lists the mass balances,
  licences and environmental flow that cannot all hold. Which rule gives way is a statutory decision.

### 14.2 Distribution network hydraulics

In a pressurised network, flows and heads must satisfy two laws:

- **Continuity:** at each junction, flow in = flow out + demand.
- **Energy:** across each pipe, the head loss is h = r Q |Q|^0.852, with the Hazen–Williams resistance
  r = 10.67 L / (C^1.852 D^4.87).

The **global gradient algorithm** (Todini and Pilati, 1988; the EPANET method) solves both together by Newton
iterations. Each iteration solves a Schur-complement system for heads and then updates flows. An early version of the
SDK solver failed to converge. It was rewritten as the Newton/Schur step, and regression test
`test_regression_hydraulic_solver_continuity_and_headloss` checks continuity and every pipe's head loss
independently.

```python
from quflow_environment.water import solve_network, pressure_check, hazen_williams_r
nodes = {"R": {"head": 100}, "A": {"elevation": 60, "demand": 0.02}, "B": {"elevation": 55, "demand": 0.015},
         "C": {"elevation": 62, "demand": 0.01}, "D": {"elevation": 58, "demand": 0.012}}
pipes = {"p1": ("R", "A", 1000, 0.3, 120), "p2": ("A", "B", 800, 0.2, 120), "p3": ("A", "C", 600, 0.15, 110),
         "p4": ("B", "D", 700, 0.15, 110), "p5": ("C", "D", 900, 0.1, 100)}
net = solve_network(nodes, pipes)
print(f"converged in {net['iterations']} iterations; continuity error {net['continuity_error']:.1e} m3/s")
print("flows (L/s):", {p: round(v * 1000, 2) for p, v in net["flows_m3s"].items()})
print("pressures (m):", {n: round(v, 2) for n, v in net["pressure_m"].items()})
for p, (a, b, L, D, C) in pipes.items():
    Q = net["flows_m3s"][p]
    assert abs((net["heads_m"][a] - net["heads_m"][b]) - hazen_williams_r(L, D, C) * Q * abs(Q) ** 0.852) < 1e-6
print("every head loss matches Hazen–Williams; nodes below 37 m:", [(v["node"], round(v["deficit_m"], 2)) for v in pressure_check(net, 37)])
```

*Verified output (executed at build, 0.00s):*

```text
converged in 6 iterations; continuity error 1.7e-18 m3/s
flows (L/s): {'p1': 57.0, 'p2': 24.48, 'p3': 12.52, 'p4': 9.48, 'p5': 2.52}
pressures (m): {'A': 37.37, 'B': 39.2, 'C': 32.1, 'D': 33.93}
every head loss matches Hazen–Williams; nodes below 37 m: [('C', 4.9), ('D', 3.07)]
```

The loop A–B–D–C splits the flow leaving A:

- about two thirds (24.5 L/s) goes to B through the larger pipe p2;
- one third (12.5 L/s) goes to C through p3;
- a small flow (2.5 L/s) crosses p5 from C to D, so D is fed from both sides. Nodes C and D fall below a 37 m service pressure. C is the highest node and is fed by a small pipe. Upsizing p3 or
adding a booster are the options a planner would test next.

### 14.3 Pump scheduling against a time-of-use tariff

A tank lets a utility pump when energy is cheap and draw down when it is expensive. The LP minimises Σ tariff × kWh,
subject to the tank balance, the level limits and the pump capacity. The tank must end the day at least as full as it
started, so the saving is not borrowed from tomorrow:

```python
from quflow_environment.water import pump_schedule
dem = [40, 30, 25, 25, 30, 60, 110, 140, 120, 100, 90, 85, 80, 85, 90, 95, 110, 130, 150, 140, 110, 90, 70, 50]
tar = [0.08] * 6 + [0.15] * 12 + [0.25] * 4 + [0.08] * 2
ps = pump_schedule(dem, tar, 180, 0.4, 200, 1500, 600)
print(ps["status"], f"cost {ps['energy_cost']:.2f} vs {ps['cost_if_pumping_follows_demand']:.2f} if pumping followed demand "
      f"({ps['energy_cost'] / ps['cost_if_pumping_follows_demand'] - 1:+.0%})")
print("pumped per hour:", [round(v) for v in ps["pumped_m3"]])
```

*Verified output (executed at build, 0.01s):*

```text
OPTIMAL cost 82.98 vs 133.66 if pumping followed demand (-38%)
pumped per hour: [180, 180, 180, 180, 180, 180, 0, 0, 0, 0, 0, 0, 0, 0, 180, 75, 180, 180, 0, 0, 0, 0, 180, 180]
```

The schedule pumps at full capacity through the cheap night hours and avoids the 0.25 evening peak entirely. In the
mid-tariff day it pumps only in the four hours before the peak (hours 14–17), filling the tank for the expensive
evening. Energy cost falls by 38%.

### 14.4 Leakage, non-revenue water and quality alerts

- **Leakage.** The minimum night flow, minus legitimate night use (an assumption, stated), estimates physical leakage.
- **Non-revenue water.** It is system input minus billed consumption. It mixes physical losses, apparent losses such as
  meter errors and theft, and unbilled authorised use, so it is not "leakage".
- **Sensor validation.** Flat-lines and spikes are flagged before any alert. Spikes are measured against a robust
  scale, the median absolute deviation. An earlier version compared each spike with the standard deviation, which the
  spike itself inflates, and so it missed obvious spikes; writing this chapter exposed the gap, and a regression test
  now covers it.
- **Quality alerts** are operational. They are never water-safety certification.

```python
from quflow_environment.water import night_flow_leakage, non_revenue_water, validate_sensor, quality_alerts, mann_kendall
from quflow_environment.guardrails import water_claim
from quflow_environment.exceptions import GuardrailViolation
print(night_flow_leakage(48, 12000))
print(non_revenue_water(1_000_000, 640_000))
print(validate_sensor([7.1, 7.2, 7.1, 7.3, 7.2, 7.25, 7.15, 7.2, 7.3, 7.1, 7.2, 9.8, 7.1], 0, 14))
print(validate_sensor([7.1, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.2, 7.3], 0, 14))
qa = quality_alerts({"pH": 8.9, "turbidity_ntu": 2.0, "e_coli_per_100ml": 3})
print([a["parameter"] for a in qa["alerts"]], "|", qa["evidence"], "|", qa["statement"])
try:
    water_claim("certify_safe")
except GuardrailViolation as e:
    print("refused:", e)
```

*Verified output (executed at build, 0.01s):*

```text
{'leakage_m3h': 27.6, 'leakage_m3_day_approx': 662.4000000000001, 'legit_night_use_m3h': 20.4, 'assumption': 'legitimate night use 1.7 L/connection/h (illustrative); pressure varies over the day'}
{'nrw': 360000, 'nrw_share': 0.36, 'note': 'non-revenue water mixes physical losses, apparent losses and unbilled authorised use'}
{'out_of_range': [], 'flatline_end_indices': [], 'spikes': [11], 'valid': False}
{'out_of_range': [], 'flatline_end_indices': [6, 7], 'spikes': [], 'valid': False}
['pH', 'e_coli_per_100ml'] | OBSERVED (online sensor, not laboratory-verified) | operational alerts for the water utility; not an official water-safety certification
refused: §22.4: modelled or sensor water quality is not official water-safety certification
```

### 14.5 Trend detection

The **Mann–Kendall** test counts concordant minus discordant pairs:

  S = Σ_{i<j} sign(x_j − x_i),  Var(S) = n(n−1)(2n+5)/18,  z = (S − sign S)/√Var(S)

It is a non-parametric test, robust to outliers and to the shape of the distribution. **Sen's slope** is the median
of all pairwise slopes:

```python
rng = np.random.default_rng(1)
series = 10 + 0.05 * np.arange(30) + rng.normal(0, 0.5, 30)
mk = mann_kendall(series)
print({k: round(v, 4) if isinstance(v, float) else v for k, v in mk.items()})
print("annual runoff (mm) trend in the synthetic basin:", mann_kendall([q[i * 12:(i + 1) * 12].sum() for i in range(30)])["trend"])
```

*Verified output (executed at build, 0.00s):*

```text
{'S': 207.0, 'z': 3.6753, 'p_value': 0.0002, 'sen_slope': 0.037, 'trend': 'increasing'}
annual runoff (mm) trend in the synthetic basin: no significant trend
```

The trend in the first series is detected. Sen's slope (0.037 per step) underestimates the true 0.05 because of noise
over a short record. The synthetic basin's annual runoff shows no significant trend. Its invented rainfall has none,
and a trend in observed runoff would need a cause, such as land-use change, abstraction or climate, before it is
attributed to anything.

**Labs:** Use case 14 (labs 651–700) formulates allocation LPs and reads their IIS, solves hydraulic networks, schedules
pumps, estimates leakage and NRW, validates sensors, and runs trend tests.


---

# Part 7 — Module F: environmental logistics and circular resource systems (§9)

## Chapter 15 — Material flows and collection

### 15.1 A ledger that conserves mass

Circular-economy figures are easy to inflate. Material "collected for recycling" is often reported as "recycled", even
though sorting rejects a share as contaminated and processing loses more. The `MaterialLedger` tracks each batch
through its stages:

  GENERATED → COLLECTED → SORTED → RECYCLED / RECOVERED (+ CONTAMINATION_REJECT) → DISPOSED

Three rules are enforced:

1. **Mass balance.** A stage cannot receive more than its upstream stage holds, minus contamination rejects.
2. **Licensing.** Hazardous streams may only enter facilities licensed for them.
3. **No duplicates.** A batch cannot be registered twice, which would double-count collection.

```python
from quflow_environment.logistics import Facility, MaterialLedger
from quflow_environment.exceptions import ScientificIntegrityError, ValidationError
Led = MaterialLedger([Facility("mrf", "sorting"), Facility("pet_plant", "recycling"), Facility("ewaste_hub", "recycling", ("e_waste",))])
Led.generate("b1", "PET", 10, "non_hazardous", "market")
Led.generate("b2", "phones", 2, "e_waste", "town")
Led.generate("b3", "PET", 6, "non_hazardous", "estate")
Led.move("b1", "COLLECTED", 10); Led.move("b1", "SORTED", 10, "mrf", reject_t=3)
for args, exc in [(("b1", "RECYCLED", 8, "pet_plant"), ScientificIntegrityError), (("b2", "COLLECTED", 2), None)]:
    try:
        Led.move(*args)
    except exc or Exception as e:
        print("refused:", e)
try:
    Led.move("b2", "SORTED", 2, "mrf")
except ScientificIntegrityError as e:
    print("refused:", e)
Led.move("b1", "RECYCLED", 7, "pet_plant")
Led.move("b3", "COLLECTED", 4)
try:
    Led.generate("b1", "PET", 10, "non_hazardous", "market")
except ValidationError as e:
    print("refused:", e)
r = Led.rates()
print({k: round(v, 3) for k, v in r.items() if k.endswith("rate") or k.startswith("contamination")})
print("balance (t):", r["balance_t"], "| sums to generated:", sum(r["balance_t"].values()) - r["balance_t"]["disposed"], "=", r["generated_t"])
print(r["definitions"])
```

*Verified output (executed at build, 0.00s):*

```text
refused: b1: 8 t to RECYCLED exceeds the 7 t available from SORTED (mass balance)
refused: mrf is not licensed for e_waste waste
refused: batch b1 already registered (duplicate collection)
{'collection_rate': 0.889, 'recycling_rate': 0.389, 'recovery_rate': 0.389, 'contamination_share_at_sorting': 0.3}
balance (t): {'uncollected': 2, 'awaiting_sorting': 6, 'pending_at_sorting': 0, 'recycled': 7, 'recovered': 0, 'contamination_rejects': 3, 'disposed': 0} | sums to generated: 18 = 18
recycling rate = recycled output / generated (collected-for-recycling is not recycled)
```

Three refusals appear:

- recycling 8 t from a batch that kept only 7 t after sorting;
- sending e-waste to a sorting facility not licensed for it;
- registering batch b1 a second time.

The rates are defined against **generated** tonnage. 16 of 18 t were collected, but only 7 t (39%) were recycled.

The `balance_t` breakdown accounts for every tonne:

- 2 t uncollected, from the estate batch;
- 6 t collected but not yet sorted: 4 t of estate PET and the 2 t of e-waste waiting for a licensed facility;
- 7 t recycled;
- 3 t of contamination rejects.

That adds up to the 18 t generated. An earlier version
reported a single "unaccounted" figure that mixed these states. It was replaced by the explicit balance, and a
regression test checks that the parts add up.

### 15.2 Collection frequency

A bin should be emptied before it reaches a fill threshold (for example 90%):

  days to threshold = volume × threshold / fill rate per day

```python
from quflow_environment.logistics import collection_frequency
for vol, fill in ((240, 30), (240, 60), (1100, 120)):
    print(f"  {vol} L bin filling {fill} L/day:", collection_frequency(vol, fill))
```

*Verified output (executed at build, 0.00s):*

```text
  240 L bin filling 30 L/day: {'days_to_threshold': 7.2, 'collect_every_days': 7}
  240 L bin filling 60 L/day: {'days_to_threshold': 3.6, 'collect_every_days': 3}
  1100 L bin filling 120 L/day: {'days_to_threshold': 8.25, 'collect_every_days': 8}
```

### 15.3 Collection routing (VRPTW)

Collection routes are a **vehicle routing problem with time windows**:

- every point is visited once;
- vehicle loads stay within capacity;
- each visit falls within its time window, such as a market collection only between 60 and 120 minutes.

The SDK uses an exact MILP for small instances and an insertion heuristic beyond eight stops; the heuristic reports
FEASIBLE, not OPTIMAL. Every route is re-checked independently, and transport emissions require a documented factor
source:

```python
import numpy as np
from quflow_environment.logistics import collection_plan
rng = np.random.default_rng(4)
P = rng.uniform(0, 12, (8, 2)); D = np.linalg.norm(P[:, None] - P[None], axis=2)
loads = [0, 3, 2, 4, 2, 3, 1, 2]; wins = [(0, 480)] * 8; wins[3] = (60, 120); svc = [0] + [10] * 7
cp = collection_plan(D * 4, loads, wins, svc, 3, 8, D, 0.9, "illustrative diesel truck factor (kg CO2/km)")
print(cp["status"], "| routes:", cp["routes"], "| loads:", cp["loads"], f"| {cp['km']:.1f} km, {cp['emissions_kg']:.1f} kg CO2 | independent check issues: {cp['check']}")
try:
    collection_plan(D * 4, loads, wins, svc, 3, 8, D, 0.9, "")
except ValidationError as e:
    print("refused:", e)
```

*Verified output (executed at build, 24.76s):*

```text
OPTIMAL | routes: [[0, 3, 1, 0], [0, 5, 0], [0, 7, 2, 6, 4, 0]] | loads: [7, 3, 7] | 31.9 km, 28.7 kg CO2 | independent check issues: []
refused: transport emission factors need a documented source
```

The 17 t of total load needs at least three trips with 8 t trucks. The solver uses three routes with loads 7, 3 and 7,
and the independent route check finds no violation.

**Labs:** Use case 15 (labs 701–750) builds the ledger and its balance, computes collection frequencies, and routes
collection vehicles with time windows.

## Chapter 16 — Recovery networks, symbiosis and life-cycle assessment

### 16.1 Network design: where should material go?

Each source's waste either goes to an open facility (which has a fixed cost and a capacity) or straight to landfill.
Facilities recover a share of what they receive, and their residues are landfilled. The MILP chooses which facilities
to open and how to route the flows. Three objectives are possible:

- the lowest **cost**;
- the lowest **emissions**, counting transport plus landfill methane as CO₂e;
- the highest **recovery**.

```python
from quflow_environment import demo
from quflow_environment.logistics import design_network, pareto_network
W = demo.waste_network()
for obj in ("cost", "emissions", "recovery"):
    r = design_network(objective=obj, **W)
    print(f"  {obj:<9}: open {r['open']}, cost {r['cost']:,.0f}, emissions {r['emissions_kg']:,.0f} kg CO2e, recovered {r['recovered_t']:.0f} t, "
          f"landfilled directly {r['disposed_direct_t']:.0f} t; excluded for community impact: {r['excluded_for_community_impact']}")
```

*Verified output (executed at build, 0.07s):*

```text
  cost     : open [], cost 31,500, emissions 540,000 kg CO2e, recovered 0 t, landfilled directly 900 t; excluded for community impact: ['mrf_south']
  emissions: open ['compost', 'mrf_north'], cost 96,230, emissions 222,896 kg CO2e, recovered 530 t, landfilled directly 0 t; excluded for community impact: ['mrf_south']
  recovery : open ['compost', 'mrf_north'], cost 96,230, emissions 222,896 kg CO2e, recovered 530 t, landfilled directly 0 t; excluded for community impact: ['mrf_south']
```

**The cheapest option is to landfill everything.** In this synthetic network, landfill costs 35 per tonne, which is
less than collection plus processing at any facility. The cost-only answer recovers nothing and emits 540 t CO₂e.

The lowest-emissions and highest-recovery designs open the same two facilities and fill both to capacity (400 t and
500 t). They therefore recover the same 530 t, which is 70% of 400 plus 50% of 500, at identical cost and emissions.
Several source-to-facility assignments tie, so the solver may report different flows for the two objectives. Ties like
this are normal, and they mean the flows themselves should not be over-interpreted.

The southern recycling facility is flagged for community impact and is excluded from all three designs.

### 16.2 The trade-off, made explicit

Instead of hiding cost, emissions and recovery in one weighted score, the **ε-constraint method** traces the Pareto
front. It minimises cost subject to recovery ≥ ε for a range of ε:

```python
front = pareto_network(5, **W)
for p in front:
    print(f"  recovery ≥ {p['recovery_t']:>6.1f} t → cost {p['cost']:>9,.0f}, emissions {p['emissions_kg']:>9,.0f} kg, open {p['open']}")
lo, hi = front[0], front[-1]
abated_t = (lo["emissions_kg"] - hi["emissions_kg"]) / 1000
print(f"moving from no recovery to full recovery costs {hi['cost'] - lo['cost']:,.0f} more and avoids {abated_t:.0f} t CO2e: "
      f"{(hi['cost'] - lo['cost']) / abated_t:.0f} per t CO2e avoided")
from quflow_environment.guardrails import tradeoffs
print(tradeoffs({"cost": lo["cost"], "emissions_kg": lo["emissions_kg"], "recovery_t": lo["recovery_t"]},
                {"cost": hi["cost"], "emissions_kg": hi["emissions_kg"], "recovery_t": hi["recovery_t"]},
                {"cost": "lower", "emissions_kg": "lower", "recovery_t": "higher"})["statement"])
```

*Verified output (executed at build, 0.22s):*

```text
  recovery ≥    0.0 t → cost    31,500, emissions   540,000 kg, open []
  recovery ≥  132.5 t → cost    51,584, emissions   460,784 kg, open ['compost']
  recovery ≥  265.0 t → cost    69,639, emissions   381,208 kg, open ['mrf_north']
  recovery ≥  397.5 t → cost    89,526, emissions   301,964 kg, open ['compost', 'mrf_north']
  recovery ≥  530.0 t → cost    96,230, emissions   222,896 kg, open ['compost', 'mrf_north']
moving from no recovery to full recovery costs 64,730 more and avoids 317 t CO2e: 204 per t CO2e avoided
trade-offs exposed: cost worsens by +6.47e+04
```

Each point is a feasible network, and the decision-maker chooses a point on the front. The abatement cost per tonne of
CO₂e is a useful summary for comparison with other uses of the same money. The `tradeoffs` guardrail states the cost
increase explicitly, so a "greener" option is never presented without its price.

### 16.3 Industrial symbiosis

One facility's by-product can be another's input, if the material matches, the quality and contamination meet the
receiver's limits, a regulatory permit exists, and a route exists. Incompatible pairs are listed **with reasons**, so a
missing permit is visible as the thing to fix:

```python
from quflow_environment.logistics import symbiosis
sy = symbiosis({"fly_ash": {"material": "ash", "tonnes": 500, "quality": 0.8, "contamination": 0.02, "permit_ok": True},
                "slag": {"material": "ash", "tonnes": 300, "quality": 0.6, "contamination": 0.01, "permit_ok": True},
                "sludge": {"material": "organic", "tonnes": 200, "quality": 0.7, "contamination": 0.10, "permit_ok": False}},
               {"cement": {"material": "ash", "tonnes": 600, "min_quality": 0.7, "max_contamination": 0.05, "value_per_t": 30},
                "bricks": {"material": "ash", "tonnes": 400, "min_quality": 0.5, "max_contamination": 0.05, "value_per_t": 18},
                "farm": {"material": "organic", "tonnes": 200, "min_quality": 0.5, "max_contamination": 0.2, "value_per_t": 12}},
               {("fly_ash", "cement"): 20, ("fly_ash", "bricks"): 10, ("slag", "cement"): 40, ("slag", "bricks"): 15, ("sludge", "farm"): 5}, 0.3)
print(sy["status"], sy["matches"], "net value", sy["net_value"])
print("blocked only by a permit:", [k for k, v in sy["incompatible"].items() if v == ["regulatory permit"]])
```

*Verified output (executed at build, 0.00s):*

```text
OPTIMAL {'fly_ash->cement': 500.0, 'slag->bricks': 300.0} net value 16050.0
blocked only by a permit: ['sludge->farm']
```

### 16.4 Matrix life-cycle assessment

The matrix method (Heijungs and Suh) describes a product system with three matrices:

- the **technology matrix** A: products × processes, with outputs positive and inputs negative;
- the **intervention matrix** B: elementary flows (emissions, resources) × processes;
- **characterisation factors** C: impact per unit of each elementary flow.

For a final demand f:

  s = A⁻¹ f  (how much each process must run)
  g = B s    (the life-cycle inventory)
  h = C g    (impacts)

```python
from quflow_environment.logistics import lca, compare_lca
procs = ["electricity (kWh)", "PET resin (kg)", "bottle (unit)"]
A = np.array([[1.0, -1.5, -0.05], [0.0, 1.0, -0.03], [0.0, 0.0, 1.0]])         # resin needs 1.5 kWh/kg; a bottle needs 0.05 kWh and 0.03 kg resin
Bm = np.array([[0.4, 2.0, 0.0], [0.0, 0.0, 0.0001], [0.002, 0.01, 0.0]])          # kg CO2, kg plastic leakage, kg SO2 per unit of each process
C = {"GWP_kgCO2e": np.array([1.0, 0.0, 0.0]), "acidification_kgSO2e": np.array([0.0, 0.0, 1.0]), "plastic_leakage_kg": np.array([0.0, 1.0, 0.0])}
virgin = lca(A, Bm, C, np.array([0, 0, 1000.0]), "cradle-to-gate", procs, ["CO2", "plastic", "SO2"])
print("scaling:", virgin["scaling"])
print("impacts per 1,000 bottles:", {k: round(v, 4) for k, v in virgin["impacts"].items()})
s_hand = np.linalg.solve(A, [0, 0, 1000.0]); print("by hand: resin", s_hand[1], "kg; electricity", s_hand[0], "kWh; CO2", round(Bm[0] @ s_hand, 3), "kg")
grave = lca(A, Bm, C, np.array([0, 0, 1000.0]), "cradle-to-grave", procs, ["CO2", "plastic", "SO2"])
try:
    compare_lca(virgin, grave)
except ScientificIntegrityError as e:
    print("refused:", e)
print(virgin["note"])
```

*Verified output (executed at build, 0.00s):*

```text
scaling: {'electricity (kWh)': 95.0, 'PET resin (kg)': 30.0, 'bottle (unit)': 1000.0}
impacts per 1,000 bottles: {'GWP_kgCO2e': 98.0, 'acidification_kgSO2e': 0.49, 'plastic_leakage_kg': 0.1}
by hand: resin 30.0 kg; electricity 95.0 kWh; CO2 98.0 kg
refused: cannot compare a cradle-to-gate result with a cradle-to-grave result
carbon footprint (GWP) is one category; it is not the complete environmental impact
```

1,000 bottles need 30 kg of resin and 95 kWh in total: 50 kWh for bottling plus 1.5 kWh per kg of resin. The
characterisation multiplies the inventory through.

Comparing a cradle-to-gate result with a cradle-to-grave result is refused, because the second includes stages the
first leaves out. Real LCAs draw their B matrices from licensed databases (ecoinvent and others) through openLCA or
Brightway, which are INTEGRATE. GWP is one impact category among several.

**Labs:** Use case 16 (labs 751–800) builds the network MILP, traces Pareto fronts, computes abatement costs, matches
by-products, and solves matrix LCAs by hand.


---

# Part 8 — Cross-domain coordination, governed AI and quantum research (§10–12, §18)

## Chapter 17 — Cross-domain coordination

### 17.1 Why connect the modules

Climate, water, energy, agriculture, carbon and biodiversity are connected:

- A drier, warmer climate lowers reservoir inflow, raises irrigation demand and reduces hydropower.
- Planting trees for carbon can destroy grassland habitat.

Analysing each module separately misses these consequences. The `coordination` module chains the modules through
their shared foundation and states every link's assumption.

### 17.2 Climate → water: the recommended first workflow

The chain is: rainfall factor and warming → PET (+4% per K, an assumption) → bucket model → reservoir inflow →
simulation → supply reliability and environmental-flow compliance.

```python
from quflow_environment import demo
from quflow_environment.coordination import climate_to_water, climate_to_energy, water_to_agriculture, carbon_conservation_tradeoff, adaptation_portfolio
s, B = demo.basin_series(), demo.BASIN
print("rain factor  warming  mean inflow  reliability  env-flow compliance")
for rf, wk in ((1.0, 0.0), (0.9, 1.2), (0.9, 1.9), (1.1, 1.9), (0.8, 2.4)):
    w = climate_to_water(s["rain_mm"], s["pet_mm"], B["smax"], B["k"], B["area_km2"], rf, wk, capacity_mcm=B["reservoir_mcm"],
                         demand_mcm=B["demand_mcm_month"], env_mcm=B["env_flow_mcm_month"])
    print(f"  {rf:>9}  {wk:>6.1f} K  {w['changed']['mean_inflow_mcm']:>9.1f}  {w['changed']['reliability']:>10.1%}  {w['changed']['env_flow_compliance']:>14.1%}")
print(w["chain"])
```

*Verified output (executed at build, 0.06s):*

```text
rain factor  warming  mean inflow  reliability  env-flow compliance
        1.0     0.0 K       80.0       82.8%           90.6%
        0.9     1.2 K       61.2       72.5%           81.4%
        0.9     1.9 K       59.9       71.9%           80.0%
        1.1     1.9 K       92.2       86.1%           93.1%
        0.8     2.4 K       44.7       55.8%           67.8%
climate → runoff → reservoir inflow → supply reliability and environmental flow
```

The response is strongly **non-linear**:

- A 10% rainfall decrease with 1.2 K of warming cuts mean inflow by about 24% (from 80 to 61 MCM/month). Supply
  reliability falls from 83% to 73%.
- In the bucket model, warming raises evaporation from a soil store that already loses most rainfall, so runoff
  falls more than rainfall does.
- A wetter scenario (rain ×1.1) raises reliability to 86% even with 1.9 K of warming.

Chapter 5 showed that the models **disagree on the sign** of the rainfall change. The honest result is therefore a
**range** that includes both directions, not the drier case alone. A plan robust to both would not rely on the wetter
scenario.

### 17.3 Climate → energy and water → agriculture

```python
from quflow_environment.energy import synthetic_system
ce = climate_to_energy(synthetic_system(4), [2027, 2035], {2027: 2300, 2035: 3300}, {2027: 0.5, 2035: 1.0}, 0.8)
print(f"system cost {ce['baseline_cost_bn']:.3f} → {ce['changed_cost_bn']:.3f} bn ({ce['changed_cost_bn'] / ce['baseline_cost_bn'] - 1:+.1%}); assumptions {ce['assumptions']}")
print("change in new capacity (MW):", {y: {g: round(v, 1) for g, v in d.items() if abs(v) > 0.5} for y, d in ce["new_capacity_change_mw"].items()})
ag = water_to_agriculture(4000, 900, 350, 0.65, 30, 1.9, rain_factor=0.9)
print({k: round(v, 2) if isinstance(v, float) else v for k, v in ag.items()})
```

*Verified output (executed at build, 0.17s):*

```text
system cost 1.067 → 1.156 bn (+8.4%); assumptions {'cooling_sensitivity_per_k': 0.02, 'warming_k': {2027: 0.5, 2035: 1.0}, 'hydro_inflow_factor': 0.8}
change in new capacity (MW): {2027: {'battery': 115.2, 'thermal_hfo': -34.6, 'solar': 267.7}, 2035: {'battery': -588.6, 'geothermal': 277.6, 'solar': -886.5, 'thermal_hfo': 88.9}}
{'baseline_need_mcm': 33.85, 'changed_need_mcm': 40.21, 'allocation_mcm': 30, 'baseline_gap_mcm': 3.85, 'changed_gap_mcm': 10.21, 'assumptions': {'et_increase_per_k': 0.04, 'rain_factor': 0.9}}
```

On the energy side, 20% less hydro inflow and warmer peaks (+2% per K for cooling) raise the system cost by about 8%.
The plan also changes composition: by 2035 it builds about 280 MW more geothermal and much less solar and storage. With
less hydro energy available, firm energy is worth more than cheap daytime energy.

On the agriculture side, the irrigation gap against a 30 MCM allocation grows from 3.8 to 10.2 MCM under the same
drier, warmer scenario. That gap returns to Chapter 14's allocation LP as a larger irrigation shortage.

### 17.4 Carbon ↔ conservation: a trade-off, never a net number

```python
cc = carbon_conservation_tradeoff([{"id": f"g{i}", "area_ha": 100} for i in range(5)], ["g0", "g1"], 8.0, 20, "grassland",
                                  {f"g{i}": 1.0 + i for i in range(5)})
print(f"estimated removal {cc['estimated_removal_t']:,.0f} t (not verified); grassland habitat lost {cc['habitat_share_lost']:.0%}")
print(cc["tradeoff"]["statement"], "| hidden trade-off risk:", cc["tradeoff"]["hidden_tradeoff_risk"])
```

*Verified output (executed at build, 0.00s):*

```text
estimated removal 32,000 t (not verified); grassland habitat lost 20%
trade-offs exposed: grassland_share worsens by -0.2 | hidden trade-off risk: True
```

Afforesting 200 ha of native grassland might remove 32,000 t of CO₂ over 20 years. That figure is an estimate, not a
verification. The same planting loses 20% of the grassland habitat. The two quantities have different units and
different beneficiaries, and adding them into one score would hide the harm. §22.5 requires that the harm be exposed.

### 17.5 Climate-resilient infrastructure: an adaptation portfolio

Each adaptation measure raises the adaptive capacity of one asset **against the hazards it addresses**: drainage helps
with floods, cooling with heat. The MILP chooses measures within a budget to maximise the reduction in the consequence
proxy. Measures acting on the same asset and hazard do not stack.

An earlier version let every measure reduce every hazard of its asset, so hospital cooling also lowered flood risk.
Writing this chapter exposed the error. Measures now declare their hazards, and regression test
`test_regression_adaptation_measures_only_reduce_their_hazards` guards it.

```python
for budget in (50e6, 150e6, 300e6):
    a = adaptation_portfolio(demo.infrastructure_assets(), demo.ADAPTATION_MEASURES, budget)
    print(f"  budget {budget / 1e6:>4.0f}M: {a['status']}, chosen {a['chosen']}, cost {a['cost'] / 1e6:.0f}M, risk proxy reduced {a['reduction_share']:.1%}")
print("gain per measure (M):", {m: round(v / 1e6, 1) for m, v in a["gain_by_measure"].items()})
print(a["note"])
```

*Verified output (executed at build, 0.24s):*

```text
  budget   50M: OPTIMAL, chosen ['hospital_drainage'], cost 45M, risk proxy reduced 4.9%
  budget  150M: OPTIMAL, chosen ['hospital_drainage', 'school_shading', 'works_storage'], cost 140M, risk proxy reduced 14.4%
  budget  300M: OPTIMAL, chosen ['hospital_drainage', 'road_culverts', 'school_shading', 'works_storage'], cost 280M, risk proxy reduced 28.6%
gain per measure (M): {'hospital_drainage': 86.4, 'hospital_cooling': 36.0, 'road_culverts': 252.0, 'works_storage': 126.0, 'substation_raise': 14.4, 'school_shading': 42.0}
risk indices are relative; residual risk remains after adaptation
```

At 150M the portfolio funds water-works storage, hospital drainage and school shading. Together they reduce the proxy
by more than road culverts would alone (254M against 252M), even though the culverts are the largest single measure.
Even the full 300M budget leaves most of the risk in place. Residual risk is reported, not hidden.

**Labs:** Use case 17 (labs 801–850) runs the climate → water → agriculture chain across scenarios, links climate to
energy, exposes carbon–habitat trade-offs, and builds adaptation portfolios.

## Chapter 18 — Governed AI and quantum research

### 18.1 Model cards and the AI guardrails

Every model needs a card with the 12 §11.7 items. AI must never certify credits, verify projects or certify water
safety. A model that would **replace** a physical model, such as an ML emulator standing in for a rainfall–runoff model,
needs recorded evidence of fitness for purpose:

```python
from quflow_environment.ml import ModelCard, ModelRegistry, robust_anomalies, psi, EvidenceClassifier, CARD_ITEMS
from quflow_environment.exceptions import GuardrailViolation, ValidationError
card = dict(name="inflow-emulator", purpose="forecast monthly reservoir inflow", training_data="basin series 1991-2014 (synthetic)",
            data_licences="internal", architecture="gradient boosting", validation="split-sample 2015-2020", metrics={"nse": 0.81},
            uncertainty="quantile intervals", bias="dry-season under-prediction", limitations=["no land-use change"],
            reproducibility="seed 7, pinned environment", deployment_status="research", human_review="hydrologist sign-off")
print(len(CARD_ITEMS), "card items")
for change, label in (({"purpose": "certify water safety"}, "certification purpose"), ({"replaces_physical_model": "rainfall-runoff model"}, "replacement without evidence"),
                      ({"bias": ""}, "missing bias assessment")):
    try:
        ModelCard(**{**card, **change})
    except (GuardrailViolation, ValidationError) as e:
        print(f"refused ({label}):", e)
R = ModelRegistry()
v1 = R.register(ModelCard(**card)); v2 = R.register(ModelCard(**{**card, "training_data": "basin series 1991-2018 (synthetic)", "metrics": {"nse": 0.78}}))
R.promote("inflow-emulator", v1, "hydrologist A", {"nse": (">=", 0.7)})
try:
    R.promote("inflow-emulator", v2, "", {"nse": (">=", 0.7)})
except ValidationError as e:
    print("refused:", e)
R.promote("inflow-emulator", v2, "hydrologist B", {"nse": (">=", 0.7)})
print("production:", R.production("inflow-emulator").version == v2, "| rollback →", R.rollback("inflow-emulator", "hydrologist A", "dry-season drift").version == v1)
```

*Verified output (executed at build, 0.01s):*

```text
12 card items
refused (certification purpose): model purpose 'certify water safety': AI must not certify, verify or issue (§11.3, §22)
refused (replacement without evidence): inflow-emulator would replace a rainfall-runoff model without evidence of fitness for purpose (§11.7)
refused (missing bias assessment): model card incomplete (§11.7): ['bias']
refused: promotion needs a named human reviewer
production: True | rollback → True
```

### 18.2 Anomalies, drift and evidence classification

- **Robust anomalies.** Robust z-scores, z = 0.6745 (x − median) / MAD, flag outliers in emissions or sensor series
  without letting the outlier distort its own yardstick. The same idea fixed the sensor spike check in Chapter 14.
- **Drift.** The **population stability index**, PSI = Σ (p_a − p_e) ln(p_a / p_e) over quantile bins, measures input
  drift. Below 0.1 is stable; above 0.25 means review or retrain.
- **Evidence classification.** A naive Bayes classifier suggests an MRV evidence category. It is a suggestion,
  labelled as such, and a person confirms it.

```python
import numpy as np
rng = np.random.default_rng(2)
em = list(100 + rng.normal(0, 3, 24)); em[17] = 160
print(robust_anomalies({"boiler_co2_t": em, "flat_meter": [5] * 10}))
print("same distribution:", psi(rng.normal(0, 1, 2000), rng.normal(0, 1, 2000)), "| shifted:", psi(rng.normal(0, 1, 2000), rng.normal(0.6, 1.2, 2000)))
texts = ["tree diameter plot measurement height", "plot census dbh trees", "landsat land cover classification image", "sentinel image cloud mask cover",
         "fuel receipt litres diesel", "invoice fuel litres purchase", "lab soil carbon sample analysis", "soil sample laboratory carbon"]
labels = ["forest_inventory"] * 2 + ["satellite_land_cover"] * 2 + ["fuel_records"] * 2 + ["lab_analysis"] * 2
clf = EvidenceClassifier().fit(texts, labels)
for t in ("dbh measured on 40 plots", "cloud free sentinel scene"):
    p = clf.predict(t, "doc")
    print(f"  {t!r} → {p['suggested_category']} (p={p['probability']:.2f}, {p['status']}, review required: {p['requires_review']})")
```

*Verified output (executed at build, 0.00s):*

```text
[{'line': 'boiler_co2_t', 'period': 17, 'value': 160.0, 'robust_z': 24.238087057405473, 'status': 'FLAGGED_FOR_REVIEW', 'note': 'statistical anomaly only; check sensors, data entry and real events before acting'}]
same distribution: {'psi': 0.013289330181913028, 'level': 'stable'} | shifted: {'psi': 0.3142875732956932, 'level': 'major drift: review or retrain'}
  'dbh measured on 40 plots' → forest_inventory (p=0.40, AI_SUGGESTION, review required: True)
  'cloud free sentinel scene' → satellite_land_cover (p=0.55, AI_SUGGESTION, review required: True)
```

The flat meter is skipped because its MAD is zero, which makes a robust z-score undefined. A flat-lined sensor is a
data-quality issue in its own right, caught by `validate_sensor`.

The classifier's probabilities are low (0.40 and 0.55) because it was trained on eight documents. That is exactly why
its output is a suggestion.

### 18.3 Quantum research: an honest harness

Budget-constrained selection problems can be written as QUBOs: minimise xᵀQx over binary x. Examples are conservation
sites, adaptation measures and projects. The knapsack constraint Σ cᵢxᵢ ≤ B becomes a penalty
P(Σ cᵢxᵢ + Σ 2ᵏ sₖ − B)², with binary slack bits s.

The harness compares four methods on the same QUBO:

- the exact classical optimum (the production method);
- simulated annealing;
- QAOA at depth 1, simulated on a statevector;
- exhaustive search of the QUBO.

It reports feasibility, quality, runtime, an estimate of the embedding overhead, and an explicit **no-advantage**
statement:

```python
from quflow_environment.quantum import project_selection_qubo, study, decode_selection, exact_selection
vals, costs = [9, 7, 6, 5, 4, 3], [5, 4, 3, 3, 2, 2]
Q, meta = project_selection_qubo(vals, costs, 9)
print(f"{meta['items']} items + {meta['slack_bits']} slack bits = {Q.shape[0]} binary variables; penalty {meta['penalty']}")
st = study("site selection", Q, lambda x: decode_selection(x, vals, costs, 9), lambda: exact_selection(vals, costs, 9), meta["encoding"], 1, seed=0)
for r in st["results"]:
    extra = f", feasible samples {r['feasibility_rate']:.0%}, P(optimal sample) {r['p_optimal']:.3%}" if "p_optimal" in r else ""
    print(f"  {r['method']:<40} objective {r['objective']}{extra}")
print(st["statement"])
print("embedding estimate:", st["embedding_overhead_estimate"], "| hardware:", st["hardware_note"])
```

*Verified output (executed at build, 0.65s):*

```text
6 items + 4 slack bits = 10 binary variables; penalty 35
  exact classical (production)             objective 17
  simulated annealing (quantum-inspired)   objective 17
  QAOA p=1 (statevector simulation)        objective 16, feasible samples 52%, P(optimal sample) 0.098%
  QUBO exhaustive                          objective 17
No quantum advantage is claimed: all quantum-style results come from classical simulation and are compared with an exact classical solver, which remains the production method.
embedding estimate: {'clique_chimera_physical_qubits': 40} | hardware: simulated on CPU; no QPU used
```

The exact solver and the exhaustive QUBO search find the optimum (17). Simulated annealing now finds it too.

An earlier version used fixed annealing temperatures (2.0 → 0.01). The penalty terms create energy changes in the
thousands, so the anneal froze immediately and returned an empty selection. The temperatures are now scaled to the
QUBO's energy range, and regression test `test_regression_annealing_schedule_scaled_to_qubo` checks five seeds.

QAOA at depth 1 returns a feasible but suboptimal selection (16). Only about half of its samples are feasible, and the
optimal bitstring has a probability of about 0.1%. That is typical of shallow QAOA on penalty-encoded constraints. It
is a research result, not a production method.

**Labs:** Use case 18 (labs 851–900) writes model cards, operates the registry, detects anomalies and drift, builds
QUBOs by hand, and benchmarks them honestly.


---

# Part 9 — Guardrails, the platform, the failure catalogue and the reference projects (§13–25)

## Chapter 19 — Scientific guardrails and data integrity (§22)

### 19.1 The seven guardrails

| § | Guardrail | What it refuses or requires |
|---|---|---|
| 22.1 | `climate_claim` | a projection without its scenario, horizon, resolution, model, ensemble, uncertainty and assumptions; certainty language |
| 22.2 | `carbon_claim` | estimated → verified, registered → issued, issued → retired, accounting → verification, offset → "neutral" |
| 22.3 | `biodiversity_claim` | suitability → presence, planted → restored, coverage → effective conservation, vegetation index → ecosystem condition |
| 22.4 | `water_claim` | modelled or sensor quality → certification; overriding statutory allocations or environmental flows |
| 22.5 | `tradeoffs` | any improvement presented without the indicators it worsens |
| 22.6 | `community_rights` | decisions on community or Indigenous land without consent, engagement and benefit-sharing records |
| 22.7 | `data_integrity` | missing provenance, licence, model version, methodology or quality flags |

```python
from quflow_environment.guardrails import GUARDRAILS, climate_claim, community_rights, data_integrity, tradeoffs
from quflow_environment.exceptions import GuardrailViolation
from quflow_environment.climate import dataset
print("guardrails:", list(GUARDRAILS))
stmt = {"scenario": "SSP2-4.5", "time_horizon": "2041-2070 vs 1991-2020", "spatial_resolution": "1.5° (synthetic)", "model": "3-model ensemble",
        "ensemble": "MODEL-A/B/C", "uncertainty": "range +1.02 to +1.50 K", "assumptions": "synthetic models; monthly means"}
print(climate_claim({**stmt, "text": "a regional warming of +1.24 K"}))
for bad in ({**stmt, "text": "temperatures will be 1.24 K higher"}, {k: v for k, v in stmt.items() if k != "uncertainty"}):
    try:
        climate_claim(bad)
    except GuardrailViolation as e:
        print("refused:", e)
print(community_rights([{"id": "parcel-7", "tenure": "community", "consent": True}, {"id": "parcel-9", "tenure": "indigenous", "consent": True,
                                                                                    "engagement_record": "FPIC minutes 2026-03", "benefit_sharing": "agreement B"}]))
print("data integrity of a raw model projection:", data_integrity(dataset("MODELLED", "tas", "MODEL-A", "ssp245", (2041, 2070)).meta))
```

*Verified output (executed at build, 0.05s):*

```text
guardrails: ['22.1', '22.2', '22.3', '22.4', '22.5', '22.6', '22.7']
Under SSP2-4.5, 3-model ensemble (MODEL-A/B/C) at 1.5° (synthetic) projects a regional warming of +1.24 K for 2041-2070 vs 1991-2020 (range +1.02 to +1.50 K; assumptions: synthetic models; monthly means).
refused: climate statement uses certainty language ('will be'); state it conditionally on the scenario
refused: climate statement incomplete (§22.1): missing ['uncertainty']
['parcel-7: engagement_record not recorded for community land', 'parcel-7: benefit_sharing not recorded for community land']
data integrity of a raw model projection: ['no provenance record', 'unvalidated data without quality flags']
```

The two refused climate statements fail for different reasons. One uses certainty language ("will be"). The other
omits the uncertainty. The community-rights check flags parcel 7: consent is recorded, but there is no engagement
record and no benefit-sharing arrangement. Consent alone is not enough.

The raw synthetic projection is flagged twice: it has no provenance record (the catalogue does not say where the run
came from) and it is unvalidated with no quality flags. Both must be fixed before the data can be cited in a report.

### 19.2 Defects found while building this module

The build used the course itself as a test. Every example's prose was compared with its real output, and where they
disagreed, the cause was found. Each defect fixed during ZQL-45 now has a regression test:

| Defect | Found by | Fix |
|---|---|---|
| uneven conservative coarsening silently dropped a row | review | refused; explicit trim recorded in history |
| change signals could subtract two different models | review | refused (same model only) |
| bucket model evaporated before removing saturation excess | runoff coefficient check | order corrected |
| hydraulic solver did not converge | head-loss verification | Newton/Schur global gradient step |
| renewable share used demand as denominator | arithmetic check | total generation |
| time step not checked against a day | failure catalogue | validated |
| material ledger reported a mixed "unaccounted" figure | balance check | explicit `balance_t` |
| "ml/day" (megalitres) collided with "ml" (millilitres) | course Chapter 1 | spelled "megalitre/day" |
| hazards did not propagate to exposed assets in impact queries | course Chapter 2 | `EXPOSED_TO` propagates |
| sensor spike hidden by its own standard deviation | course Chapter 14 | robust MAD scale |
| adaptation measures reduced every hazard of an asset | course Chapter 17 | hazard-specific measures |
| annealing froze on penalty-scaled QUBOs | course Chapter 18 | temperatures scaled to the QUBO |
| richness baseline ignored protected-area lock-in (unfair comparison) | lab build, use case 11 | baseline obeys the same rules |

**Labs:** Use case 19 (labs 901–950) exercises every guardrail, writes conditional climate statements, checks rights
records, and audits data integrity.

## Chapter 20 — The platform, the failure catalogue and the reference projects

### 20.1 The REST API

`EnvironmentAPI` routes `/api/v1/environment`: 47 collections plus jobs, approvals, audit and OpenAPI. Each request
goes through, in order:

1. version check;
2. API-key authentication;
3. rate limiting;
4. the licence and sensitive-data guards;
5. role- and attribute-based authorisation;
6. validation;
7. idempotency;
8. execution;
9. audit.

There is one error envelope, and the status codes are the contract:

```python
from quflow_environment.platform import BASE, EnvironmentAPI, User
from quflow_environment.platform.api import COLLECTIONS, GUARDRAIL_ACTIONS, SPECIFIED_NOT_IMPLEMENTED
api = EnvironmentAPI()
H = lambda k: {"Authorization": f"Bearer {k}"}
sci = api.add_user(User("sci", "t1", "inst", {"climate_scientist"}))
cons = api.add_user(User("cp", "t1", "inst", {"conservation_planner"}))
view = api.add_user(User("v", "t1", "inst", {"viewer"}))
other = api.add_user(User("o", "t2", "inst2", {"admin"}))
carb = api.add_user(User("c", "t1", "inst", {"carbon_analyst"}))
print(len(COLLECTIONS), "collections;", len(api.openapi()["paths"]), "OpenAPI paths")
st, d, _ = api.handle("POST", BASE + "/climate/datasets", {"name": "station rainfall", "category": "OBSERVED", "licence": "CC-BY-NC-4.0",
                                                         "source_organisation": "met service (illustrative)", "units": {"pr": "mm/day"}}, H(sci))
print("create dataset:", st)
print("export for research:", api.handle("GET", BASE + f"/climate/datasets/{d['id']}/export", headers=H(sci), query={"use": "research"})[0])
print("export for commercial use:", api.handle("GET", BASE + f"/climate/datasets/{d['id']}/export", headers=H(sci), query={"use": "commercial"})[1]["error"]["code"])
st, sp, _ = api.handle("POST", BASE + "/conservation/species", {"name": "rare frog (synthetic)", "lat": -1.23456, "lon": 36.98765, "sensitive": True}, H(cons))
print("sensitive species as seen by a viewer:", {k: sp_v for k, sp_v in api.handle("GET", BASE + f"/conservation/species/{sp['id']}", headers=H(view))[1].items() if k in ("lat", "lon", "location_note")})
print("as seen by the conservation planner:", {k: v for k, v in api.handle("GET", BASE + f"/conservation/species/{sp['id']}", headers=H(cons))[1].items() if k in ("lat", "lon")})
print("other tenant reading it:", api.handle("GET", BASE + f"/conservation/species/{sp['id']}", headers=H(other))[0])
print("issue credits:", api.handle("POST", BASE + "/carbon/credits/x/issue", {}, H(carb))[1]["error"])
print("run HEC-HMS:", api.handle("POST", BASE + "/water/hydrology/x/run-hec-hms", {}, H(sci))[0], "| no key:", api.handle("GET", BASE + "/climate/datasets")[0],
      "| missing field:", api.handle("POST", BASE + "/water/basins", {"name": "x"}, H(api.add_user(User("w", "t1", "inst", {"water_engineer"}))))[0])
print("guardrail endpoints:", list(GUARDRAIL_ACTIONS))
```

*Verified output (executed at build, 6.53s):*

```text
47 collections; 103 OpenAPI paths
create dataset: 201
export for research: 200
export for commercial use: LICENCE
sensitive species as seen by a viewer: {'lat': -1.25, 'lon': 36.75, 'location_note': 'generalised to 0.5° (sensitive species)'}
as seen by the conservation planner: {'lat': -1.23456, 'lon': 36.98765}
other tenant reading it: 404
issue credits: {'code': 'GUARDRAIL', 'message': 'QUFlow cannot issue carbon credits (issuance is imported from the authoritative registry after independent verification) (§22); this belongs to the registry, the accredited verifier or the water authority, whose records QUFlow imports', 'details': None, 'request_id': 'fd6ccf01bde54025'}
run HEC-HMS: 501 | no key: 401 | missing field: 422
guardrail endpoints: ['POST /carbon/credits/{id}/issue', 'POST /carbon/projects/{id}/certify', 'POST /water/quality/{id}/certify', 'POST /water/allocation/{id}/override-rights']
```

The checks behave as specified:

- **Licence.** The CC-BY-NC dataset exports for research but not for commercial use (403 LICENCE).
- **Sensitive species.** A viewer sees the frog generalised to the centre of a 0.5° cell. The planner, who holds
  explicit access, sees the exact point.
- **Tenants.** Another tenant gets 404, so the record's existence does not leak.
- **Guardrails.** Credit issuance is a GUARDRAIL refusal.
- **Unimplemented integrations.** HEC-HMS returns 501, never placeholder data.

### 20.2 Jobs, the client and the CLI

Long computations run as jobs. `QuFlowEnvironment` makes the same calls locally or through the API, and the results
match. The client also reports when the analysed period differs from the one requested: the synthetic runs cover
2041–2070, not 2050–2070.

```python
from quflow_environment.client import QuFlowEnvironment
local = QuFlowEnvironment()
remote = QuFlowEnvironment(sci, api.handle, api.jobs.drain)
a, b = local.climate.scenarios.analyse(scenario="SSP2-4.5"), remote.climate.scenarios.analyse(scenario="SSP2-4.5")
print(a, "| local mean", round(a.data["by_variable"]["temperature"]["ensemble_mean"], 4), "| remote mean", round(b.data["by_variable"]["temperature"]["ensemble_mean"], 4))
print("requested", a.data["requested_period"], "→ analysed", a.data["analysed_period"])
try:
    local.carbon.projects.create(treat_estimates_as_verified=True)
except GuardrailViolation as e:
    print("refused:", e)
import io, json, tempfile
from quflow_environment.cli import COMMANDS, main, verify_audit
ws = tempfile.mkdtemp()
for argv in (["--role", "climate_scientist", "climate", "scenario"], ["--role", "viewer", "carbon", "inventory"], ["--role", "water_engineer", "water", "allocation"]):
    out, err = io.StringIO(), io.StringIO()
    code = main(["--workspace", ws] + argv, out, err)
    print(f"  quflow {' '.join(argv)} → exit {code}")
print(len(COMMANDS), "commands; audit chain:", verify_audit(ws))
```

*Verified output (executed at build, 1.20s):*

```text
Result(status='COMPUTED', evidence='MODELLED') | local mean 1.237 | remote mean 1.237
requested 2050-2070 → analysed 2041-2070 (synthetic runs)
refused: options ['treat_estimates_as_verified'] would bypass scientific or environmental guardrails (§22)
  quflow --role climate_scientist climate scenario → exit 0
  quflow --role viewer carbon inventory → exit 5
  quflow --role water_engineer water allocation → exit 0
31 commands; audit chain: {'valid': True, 'first_bad_line': None}
```

Exit code 5 means the viewer is not authorised for carbon commands. Every invocation, refused or not, is recorded in
the workspace's hash-chained audit log.

### 20.3 Studio and integrations

```python
from quflow_environment.studio import SECTIONS, navigation
from quflow_environment.integrations import Registry, STANDARDS, import_station_csv
print(len(SECTIONS), "Studio sections; a viewer sees:", navigation("viewer"), "| an auditor sees:", navigation("auditor"))
R = Registry()
print("connectors:", {s: sum(1 for c in R.catalogue() if c["status"] == s) for s in ("SUPPORTED", "CATALOGUED")})
try:
    R.get("copernicus_cds")
except Exception as e:
    print("refused:", e)
print(import_station_csv("station_id,date,value\nS1,2026-01-01,12.5\nS1,2026-01-01,13.0\nS1,2026-01-02,n/a\nS2,2026-01-01,4.0", "pr", "mm/day"))
print("NetCDF/CF:", STANDARDS["NetCDF / CF Conventions"])
```

*Verified output (executed at build, 0.00s):*

```text
9 Studio sections; a viewer sees: ['environmental_overview', 'climate_modelling', 'energy_transition', 'water_systems', 'environmental_logistics'] | an auditor sees: ['environmental_overview', 'governance']
connectors: {'SUPPORTED': 2, 'CATALOGUED': 14}
refused: copernicus_cds: no implemented and tested connector (catalogued; confirm licence and build a tested adapter)
{'imported': 2, 'rows': [{'station': 'S1', 'date': '2026-01-01', 'pr': 12.5}, {'station': 'S2', 'date': '2026-01-01', 'pr': 4.0}], 'errors': ["line 3: duplicate ('S1', '2026-01-01')", "line 4: value 'n/a' is not a number"], 'unit': 'mm/day', 'category': 'OBSERVED'}
NetCDF/CF: SEMANTICS (units, calendars, standard names in GridField); I/O via xarray INTEGRATE
```

Only tested connectors are SUPPORTED: station CSV and GeoJSON. Copernicus, ESGF, GBIF, the registries, EPANET, PyPSA
and openLCA are CATALOGUED. Each is refused at runtime until a licensed, tested adapter exists. Referencing a standard
is never a certification claim.

### 20.4 The failure catalogue (§21)

Sixty-three failure cases cover every area §21 lists. Each case states the required behaviour, the recovery and the
audit event, and runs against the real SDK. The ledger of results is hash-chained:

```python
from quflow_environment.failure_tests import run_all
fc = run_all()
print(f"{fc['passed']}/{fc['total']} passed; by area {fc['by_area']}; ledger valid {fc['ledger_valid']}")
for row in fc["rows"][:3] + fc["rows"][-3:]:
    print(f"  {row['id']} {row['name']}: {row['observed'][:110]}")
```

*Verified output (executed at build, 82.83s):*

```text
63/63 passed; by area {'climate': [11, 11], 'energy': [8, 8], 'carbon': [9, 9], 'conservation': [7, 7], 'water': [8, 8], 'logistics': [8, 8], 'platform': [12, 12]}; ledger valid True
  CL-01 missing climate variables: ['missing variable huss']
  CL-02 incorrect units: ['15120 values outside the physical range [180.0, 335.0] K (check units)']
  CL-03 invalid coordinates: ValidationError: tas: invalid coordinates (lat must be within ±90°)
  PL-10 security: IntegrationNotAvailable: copernicus_cds: no implemented and tested connector (catalogued; confirm licence and 
  PL-11 backup and restoration: (False, 0)
  PL-12 guardrail endpoints: 403
```

### 20.5 The eight reference projects (§20)

Each project runs end to end on synthetic data. Its **conclusion is computed from its own numbers**, never written in
advance, so it changes if the data or the code change:

```python
from quflow_environment.reference_projects import ALL
for name, fn in ALL.items():
    r = fn()
    print(f"[{name}] ({r['evidence']}) {r['conclusion']}")
```

*Verified output (executed at build, 1.86s):*

```text
[1 climate intelligence] (MODELLED) warming rises with the scenario (+0.81 to +1.96 K, mid-century) consistently; all models warm, but under SSP5-8.5 the three models agree on the sign of the rainfall change in only 21% of grid cells, so the rainfall projection is uncertain
[2 energy transition] (SIMULATED) the net-zero-aligned pathway reaches 0.00 Mt in 2045 (baseline 0.66) at +48% system cost; pathways are modelled scenarios, not guarantees
[3 carbon project] (ESTIMATED) estimated 7,574 t potentially issuable (not verified); evidence missing ['satellite_land_cover']; break-even price 19.3 USD/t is a scenario figure; no credits exist without registry issuance
[4 conservation allocation] (MODELLED) complementarity meets every target at 34.2 versus 43.2 for ranking by species count (21% cheaper); community land used only with recorded consent (2 units)
[5 water basin] (SIMULATED) runoff coefficient 0.35; supply reliability 83% with environmental flow met 91% of months; in a 40%-drier year irrigation absorbs the shortage while licensed municipal and industrial minimums and the environmental flow hold
[6 circular logistics] (SIMULATED) recovering 530 t instead of 0 t costs 64,730 more and cuts emissions by 317,104 kg CO2e; the community-impact site is excluded
[7 resilient infrastructure] (MODELLED) a 150M adaptation budget funds ['hospital_drainage', 'school_shading', 'works_storage'] and reduces the consequence proxy by 14%; residual risk remains and is reported
[8 integrated scenario] (SIMULATED) a drier, warmer scenario lowers supply reliability from 83% to 72% while irrigation need rises +19%; afforesting grassland for carbon would cost 20% of grassland habitat (trade-off exposed)
```

Project 1 reports that warming is consistent across the models but the sign of the rainfall change is not. Project 8
carries a drier, warmer scenario through water, agriculture and habitat.

These are the course's main threads, rerun as single workflows. Project 5 and project 8 together form the recommended
first demonstration (§26). In that demonstration, a regional climate-to-water workflow goes from observations and
scenarios to reservoir reliability, with uncertainty and a reproducible report.

### 20.6 Architecture, roadmap and acceptance (§2.7, §15, §19, §23–25)

```python
from quflow_environment import architecture as arch
print("competitor matrix:", len(arch.competitor_matrix()), "rows ×", len(arch.MATRIX_COLUMNS), "columns; maturity hypotheses", arch.maturity_summary())
print("roadmap:", {k: v[0] for k, v in arch.ROADMAP.items()})
print("deliverables by class:", {c: sum(1 for v in arch.DELIVERABLES.values() if v[1] == c) for c in arch.CLASSES})
print("packaging:", list(arch.PACKAGING)); print(arch.PRICING_NOTE)
ev = {c: "evidence ref" for c in arch.ACCEPTANCE}
print(arch.acceptance_check("water", {**ev, "validated environmental use case": "", "appropriate scientific validation": ""}))
print(arch.acceptance_check("water", ev)["statement"])
from quflow_environment.reporting import environmental_brief
b = environmental_brief()
print("brief:", b["title"], "| fingerprint", b["fingerprint"][:16], "| sections", list(b["sections"]))
```

*Verified output (executed at build, 0.17s):*

```text
competitor matrix: 39 rows × 20 columns; maturity hypotheses {'MATURE_OPERATIONAL': 24, 'ACADEMIC_MODEL': 11, 'RESEARCH_PROTOTYPE': 1, 'EMERGING_COMMERCIAL': 3}
roadmap: {0: 'Market and scientific validation', 1: 'Shared environmental data foundation', 2: 'Climate intelligence MVP', 3: 'Energy transition MVP', 4: 'Water systems MVP', 5: 'Carbon intelligence MVP', 6: 'Conservation MVP', 7: 'Environmental logistics MVP', 8: 'Cross-domain intelligence', 9: 'Advanced AI, HPC and quantum research'}
deliverables by class: {'BUILD': 23, 'INTEGRATE': 1, 'EXTEND': 3, 'RESEARCH': 3, 'POSTPONE': 0}
packaging: ['QUFlow Climate Intelligence', 'QUFlow Energy Transition Intelligence', 'QUFlow Carbon Intelligence', 'QUFlow Conservation Intelligence', 'QUFlow Water Intelligence', 'QUFlow Environmental Logistics', 'QUFlow Environmental Enterprise', 'QUFlow Environmental Research and Developer']
no prices are set here, and no access to datasets or registries is promised before their licensing and integration conditions are confirmed (§23)
{'module': 'water', 'met': 14, 'total': 16, 'missing': ['validated environmental use case', 'appropriate scientific validation'], 'production_ready': False, 'statement': 'NOT production-ready: criteria unmet; maps, charts or plausible numbers are not evidence (§25)'}
production-ready
brief: Synthetic region: climate and water brief | fingerprint 61ac4d6e714b6426 | sections ['climate', 'water']
```

A module is production-ready only when all 16 criteria have evidence. The synthetic water module fails on its use case
and on scientific validation, because synthetic data can demonstrate a method but cannot validate a real system. That
is the most important limitation of everything in this course, and the acceptance check states it in code.

**Labs:** Use case 20 (labs 951–1000) drives the API, client and CLI, verifies audit chains, runs the failure catalogue
and the reference projects, and completes acceptance checks.

---

*End of ZQL-45. Built 2026-12-02 with 84 executed examples. Continue with the 1,000 labs in
[`Docs/labs/ZQL-45.md`](../labs/ZQL-45.md).*
