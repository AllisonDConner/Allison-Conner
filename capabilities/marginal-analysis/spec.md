# Market Garden Planting Model — Specification

Oct 14, 2026 · @Allison

## Purpose and prior

This model chooses integer bed counts for tomatoes, carrots and mesclun to maximize season profit for a price-taking 1.5-acre market garden. Prices are fixed by the market, so the supply rule is P = MC: add a bed of a crop while its marginal cost is below its revenue per bed, subject to bed caps, the 64-bed limit and available labor.

**Prior, written before the build.** Carrots and mesclun have low, slowly rising labor (2.5% and 1.25% per bed), so their marginal cost should stay below price all the way to their caps: expect 20 carrots and 30 mesclun, cap-bound. Tomatoes earn $8,800 a bed but their labor compounds at 10% per bed, so the economics, not the land, should stop them, at roughly 9–11 beds. That totals about 60 beds, so the 64-bed limit is probably *not* the binding constraint, and some ground stays empty.

**Mechanism expected, not shape.** Marginal cost per bed = fertilizer + the extra hours that bed triggers (its own hours plus the hours it adds to every existing bed of that crop) × the wage of the hour being consumed. Because the farmer's $34.72 hours are used before $17.36 temp hours, the bed whose hours cross the 720-hour line can cost *less* than the one before it. The model must produce the curve; the spec does not assert it.

## 1. Inputs (named contract)

Every input lives once, on the Inputs sheet, as a named cell. No calculated cell may contain a typed number that duplicates one of these. Per-crop inputs use the suffix `_TOM`, `_CAR`, `_MES`; formulas below write `_c` for "the crop in question."

**Farm-level**

| Name | Value | Unit | Source |
| --- | --- | --- | --- |
| WEEKS | 36 | weeks | Farm table: season |
| FIXED\_COST | 20,000 | $ / season | Farm table: fixed costs |
| BEDS\_AVAIL | 64 | beds | Farm table: beds available |
| OWN\_HRS | 720 | hrs / season | Farm table: your own field hours |
| OWN\_RATE | 34.72 | $ / hr | Farm table: implied rate on own hours |
| TEMP\_RATE | 17.36 | $ / hr | Farm table: temporary workers |
| TEMP\_HRS\_EACH | 1,440 | hrs / worker / season | Farm table: temporary workers |
| TEMP\_MAX | 4 | workers | Farm table: up to 4 |

**Per crop**

| Name | Tomatoes | Carrots | Mesclun | Unit | Source |
| --- | --- | --- | --- | --- | --- |
| CAP\_c | 20 | 20 | 30 | beds | Crop table: bed cap |
| PRICE\_c | 8,800 | 2,094 | 2,700 | $ revenue / bed / season | Crop table: revenue per bed (market-set) |
| HRS\_PER\_BED\_c | 2.5 | 0.833 | 1.25 | field hrs / week / bed | Crop table |
| FERT\_c | 880 | 440 | 880 | $ / bed / season | Crop table: fertilizer |
| DIM\_c | 0.10 | 0.025 | 0.0125 | decimal per bed | Crop table: diminishing-returns rate |

**Decision variables** (the only cells the optimizer may change): `BEDS_TOM`, `BEDS_CAR`, `BEDS_MES`, non-negative integers.

**Derived constants** (formulas, not inputs): `TEMP_HRS_MAX = TEMP_MAX × TEMP_HRS_EACH` = 5,760 hrs; `LABOR_HRS_MAX = OWN_HRS + TEMP_HRS_MAX` = 6,480 hrs.

## 2. Structure

Five sheets, read left to right. Inputs flow one way: nothing downstream writes back to Inputs except the optimizer changing the three decision cells.

| Sheet | Purpose | Contains |
| --- | --- | --- |
| Inputs | Single source of every given number and the decision | Farm and crop input tables, the three `BEDS_c` cells (shaded as the only editable cells), derived constants |
| Costs | Turns a bed plan into hours, dollars and a P&L | Labor hours per crop, farm labor split (own vs temp), blended rate, per-crop and farm P&L, constraint usage |
| MC\_Schedules | Shows where rising cost meets the flat price | One block per crop, q = 0 … CAP\_c: labor hours, total cost, marginal cost, price, MC ≤ P flag; plus a standalone tomatoes-only schedule |
| Optimize | Finds the profit-maximizing mix | Solver set-up (or exhaustive grid), optimal bed counts, profit, binding-constraint report |
| Checks | Acceptance tests from section 4 | One row per test: expected, model value, tolerance, PASS/FAIL; an overall `ALL_CHECKS_PASS` cell |

## 3. Calculation logic

All formulas use the names from section 1. `c` ranges over TOM, CAR, MES.

**3.1 Labor hours (the engine).** Season hours needed for q beds of crop c:

```latex
\mathrm{LABOR\_HRS}_c(q) = q \times \mathrm{HRS\_PER\_BED}_c \times \mathrm{WEEKS} \times (1 + \mathrm{DIM}_c)^{q}
```

The exponent is q, the bed count of that crop only; crops do not affect each other's hours. LABOR\_HRS\_c(0) = 0. A linear version (no exponent) is a defect, not a simplification.

**3.2 Farm hours and the permanent-first rule.**

- `TOTAL_HRS = Σ_c LABOR_HRS_c(BEDS_c)`
- `OWN_HRS_USED = MIN(TOTAL_HRS, OWN_HRS)` — the farmer's hours are consumed first, always
- `TEMP_HRS_USED = MAX(0, TOTAL_HRS − OWN_HRS)`
- `LABOR_COST = OWN_HRS_USED × OWN_RATE + TEMP_HRS_USED × TEMP_RATE`
- `TEMP_WORKERS = ROUNDUP(TEMP_HRS_USED / TEMP_HRS_EACH, 0)` — reported headcount; cost is charged on hours used

**3.3 Blended rate and per-crop allocation.** The own/temp split is a farm-level fact; crops share it at one rate.

- `BLENDED_RATE = LABOR_COST / TOTAL_HRS` (0 if TOTAL\_HRS = 0)
- `LABOR_COST_c = LABOR_HRS_c(BEDS_c) × BLENDED_RATE`

**3.4 P&L.**

- `REVENUE_c = BEDS_c × PRICE_c`; `FERT_COST_c = BEDS_c × FERT_c`
- `CONTRIB_c = REVENUE_c − FERT_COST_c − LABOR_COST_c`
- `TOTAL_COST = LABOR_COST + Σ FERT_COST_c + FIXED_COST`
- `PROFIT = Σ REVENUE_c − TOTAL_COST` (equivalently Σ CONTRIB\_c − FIXED\_COST; both must agree)

**3.5 Marginal cost.** Defined as the change in farm total cost from adding the q-th bed of crop c, holding the other two crops at a stated level:

```latex
\mathrm{MC}_c(q) = \mathrm{TOTAL\_COST}(\ldots, q, \ldots) - \mathrm{TOTAL\_COST}(\ldots, q-1, \ldots)
```

This is computed from 3.2, not from the blended rate, so it charges each extra hour at the wage actually paid for it. Two schedules are required per crop: (a) others held at the optimal mix, used to verify P = MC at the solution; (b) tomatoes alone (others at 0), which exposes the dip where hours cross OWN\_HRS. Fixed cost cancels and must not appear in MC.

**3.6 Optimization.** Maximize PROFIT over integer BEDS\_TOM, BEDS\_CAR, BEDS\_MES subject to:

- `0 ≤ BEDS_c ≤ CAP_c`, integer
- `Σ BEDS_c ≤ BEDS_AVAIL`
- `TOTAL_HRS ≤ LABOR_HRS_MAX`

Use an exhaustive search of all 21 × 21 × 31 = 13,671 combinations (or Solver Evolutionary/GRG with integer constraints, then confirm against the grid). Report each constraint's slack and flag binding ones (slack = 0, or < 1 bed's worth for the bed constraint).

## 4. Validation rules (acceptance criteria)

The model is accepted only when every row below shows PASS. Check figures were computed independently from the section 1 inputs; tolerance is ±$1 on dollars, ±0.1 on hours, exact on bed counts.

**4.1 q = 1 hand calculation** (one bed of one crop, nothing else planted, so every hour is the farmer's at $34.72)

| Crop | Hours: 1 × hrs/wk × 36 × (1 + dim) | Cost: hrs × 34.72 + fert | Price | MC < P? |
| --- | --- | --- | --- | --- |
| Tomatoes | 2.5 × 36 × 1.10 = 99.00 | 3,437.28 + 880 = $4,317.28 | $8,800 | Yes |
| Carrots | 0.833 × 36 × 1.025 = 30.74 | 1,067.21 + 440 = $1,507.21 | $2,094 | Yes |
| Mesclun | 1.25 × 36 × 1.0125 = 45.56 | 1,581.93 + 880 = $2,461.93 | $2,700 | Yes |

**4.2 Labor function at the caps** (verifies the exponent): LABOR\_HRS\_TOM(20) = 12,109.50; LABOR\_HRS\_CAR(20) = 982.78; LABOR\_HRS\_MES(30) = 1,959.68. Tomatoes at cap alone exceed LABOR\_HRS\_MAX, so the optimizer must never return 20 tomatoes.

**4.3 Optimal plan check figures**

| Output | Expected |
| --- | --- |
| BEDS\_TOM / BEDS\_CAR / BEDS\_MES | 10 / 20 / 30 |
| Beds used / idle | 60 / 4 |
| TOTAL\_HRS | 5,276.82 |
| OWN\_HRS\_USED / TEMP\_HRS\_USED | 720.00 / 4,556.82 |
| TEMP\_WORKERS | 4 (3.16 worker-seasons of hours) |
| LABOR\_COST | $104,104.84 ($24,998.40 own + $79,106.44 temp) |
| BLENDED\_RATE | $19.73 / hr |
| Total revenue | $210,880 |
| Total fertilizer | $44,000 |
| PROFIT | $42,775.16 |
| CONTRIB\_TOM / CAR / MES (blended) | $33,145.95 / $13,691.10 / $15,938.10 |
| Binding constraints | CAP\_CAR, CAP\_MES; tomatoes stopped by P = MC; bed limit and labor limit slack |

**4.4 Marginal-cost tests** (others held at the optimum)

- MC\_TOM(10) = $8,248 < $8,800 ≤ MC\_TOM(11) = $9,390: the tomato stopping point.
- MC\_CAR(20) = $1,688 < $2,094 and MC\_MES(30) = $2,420 < $2,700: both would expand past their caps if allowed.
- Tomatoes-alone schedule must dip: MC\_TOM(5) = $7,660, MC\_TOM(6) = $4,906 (hours cross 720 between beds 5 and 6). A schedule that rises monotonically here means the permanent-first rule is missing.

**4.5 Neighbor test.** Profit at (9,20,30) = $42,223.27 and (11,20,30) = $42,184.98, both below the optimum; (10,19,30) and (10,20,29) also lower.

**4.6 Integrity rules**

- No error cells (#DIV/0!, #VALUE!, #NAME?, #REF!) anywhere, including at BEDS\_c = 0.
- Every calculated cell contains a formula; the only hard-typed numbers are on Inputs.
- No cell addresses in documented logic; every name in section 3 exists in the workbook's name manager.
- PROFIT computed two ways (3.4) agrees to the cent; Σ LABOR\_COST\_c = LABOR\_COST.
- Changing any input re-flows to every output with no manual step except re-running the optimizer.

## 5. Outputs

The Optimize sheet reports these named results; the recommendation memo draws only from them.

| Name | What it reports |
| --- | --- |
| OPT\_BEDS\_TOM, OPT\_BEDS\_CAR, OPT\_BEDS\_MES | The planting plan |
| OPT\_BEDS\_USED, OPT\_BEDS\_IDLE | Ground used and left empty |
| OPT\_PROFIT | Season profit after fixed costs |
| OPT\_REVENUE, OPT\_FERT, OPT\_LABOR\_COST | P&L lines |
| OPT\_TOTAL\_HRS, OPT\_OWN\_HRS, OPT\_TEMP\_HRS | Hours and the permanent/temp split |
| OPT\_TEMP\_WORKERS | Temporary workers to hire |
| OPT\_BLENDED\_RATE | Labor $ per hour used in crop P&L |
| OPT\_CONTRIB\_c | Contribution by crop at the blended rate |
| MC\_AT\_OPT\_c, MC\_NEXT\_c | Marginal cost of the last bed planted and the next bed, beside PRICE\_c |
| BINDING\_c, BINDING\_BEDS, BINDING\_LABOR | TRUE/FALSE per constraint, with slack |
| MC\_SCHEDULE\_c | Full q = 1 … CAP\_c tables (with price line) for charting |
| ALL\_CHECKS\_PASS | TRUE only if every section 4 test passes |
