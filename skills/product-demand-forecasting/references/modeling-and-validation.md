# Modeling, stock constraints, and backtesting

This reference is the technical companion to [product-demand-forecasting](../SKILL.md). Examples are synthetic. Never publish business-specific numbers or file URLs in public documentation without authorization.

## Metric definitions and contracts

- `Creator impressions`: what the creator platform reports. An impression is not necessarily a unique person or a marketplace product listing view.
- `CPV`: creator spend / creator impressions, with both measured on a matched cohort and view-age window. Use a clear distinction between cost per impression and cost per 1,000 impressions. If you report CPV on TikTok creator content, define it as currency per recorded view.
- `STC`: add-to-cart actions / marketplace product views.
- `CTO`: orders / add-to-cart actions. Some systems report different event attribution windows; verify event definitions before using a funnel identity.
- `CVR`: orders / product views, not guaranteed equal to STC × CTO if unique users, distinct sessions, and date windows differ.
- `Stockout day`: a specified SKU unavailable for checkout; clarify whether preorder, alternate channel, or variant remains available.
- `Sales`: always specify whether order count, sold units, net units or paid GMV. Returns/cancellations require separate treatment.

Rows with missing values are **missing**, not zeros. Creator cost repeated across several videos may describe one deal, not separate incremental fees.

## Stage 0: reliable baseline

Given historical product monthly data `(E, C, O)`, use basic benchmark families:

- Naive `forecast_orders[t] = orders[t-1]`.
- Rolling median `forecast_orders[t] = median(orders[t-3:t-1])` if at least three valid months.
- Conditional funnel `forecast_orders[t] = forecast_seen[t] × forecast_STC[t] × forecast_CTO[t] × forecast_WSA[t]`.

Document whether baseline includes a trend and whether the period has launches, holidays, changes in price, or severe stockouts.

### Stock-normalization with explicit assumptions

Single-SKU proxy:
`demand_if_full_availability ≈ observed_orders × calendar_days / available_days`.

This is **not** a lost-sales observation. It assumes purchase intensity uniform across all days; conversions and product visibility may be very different on promotion days and while sold out. No estimate if available_days = 0. When available_days is tiny, refuse a precise central estimate without stronger evidence; use bounds or alternative historical demand.

Multi-variant availability:
`WSA = Σ(variant_demand_share_v × available_days_v / calendar_days)`.

Example with synthetic demand weights: Black 0.60 available 25/30, Ivory 0.20 available 10/30, Olive 0.15 available 30/30, Burgundy 0.05 unknown. If the unknown Burgundy is between 0 and 30 available days, then availability lies in
`0.60×25/30 + 0.20×10/30 + 0.15×1 + 0.05×[0,1] = [0.7167,0.7667]`.
Use that bound; do not fill unknown with 100% without labeling the assumption. Product-level stockout days cannot be summed across colors because days overlap.

Daily data should replace this proxy when available, but scarce daily data should not block transparent scenario planning.

## Stage 1: creators as durable marketing assets

Basic model:
`A[t] = V[t] + λ × A[t-1]`, with `0 ≤ λ < 1`.

- `V[t]` represents eligible recorded views for content cohorts originating in month `t`. If view accumulation by calendar month is unavailable, **the model indexes content cohorts** rather than actual monthly viewers. Do not call it observed monthly exposure.
- `A[t]` is a hypothetical marketing-memory index, not unique reach or an observed cohort of buyers.
- `λ` is an assumed or estimated monthly carryover. Compare e.g. 0.3, 0.5, 0.7, 0.9 in sensitivity tests. High λ means long memory; low λ means rapid decay. Neither is universal.
- If data start in month `t0` while campaigns ran before, acknowledge **left censoring**: `A[t0-1]` is unknown. Calibrate legacy adstock, use burn-in, or model a distinct baseline.
- Saturation can be modeled `f(A)=log(1+A)` or `f(A)=A/(K+A)`; estimate parameters only with enough history.

A simple conditional exposure model:
`Seen[t] = max(0, BaselineSeen[t] + β_i×f(A[t]) + External[t] + Other[t])`.

Use `β_i` by product or pooled category with explicit shrinkage; never transfer a numeric coefficient from one SKU to all SKUs without testing. Retargeting should not be double-counted as both a mediator and independent incremental lift.

### Alternative when detailed viewing times are missing

Treat known creator views as a **stock-of-content proxy**. Fit a scenario on content-cohort indexes; don't claim to know which month watchers saw each clip. Recent posts have less time to accumulate snapshot views. Normalize to D+7/D+30 where possible. If impossible, stress-test a recency correction and include a prominent data-quality limitation.

## Stage 2: separate other causes

Recommended event log: date/period, SKU, event class, affected audience, direction, evidence, and confidence.

- Launch and pricing: list price change, introduction of variants, promotional discount.
- Distribution: changes to Meta retargeting, affiliate, ecommerce ads, organic posts and creator ownership/creative quality.
- External trend: competitor or category virality and third-party social conversations; evidence must be dated and distinguished from causal claims.
- Inventory: restocks, stockouts, material defects, listing visibility while unavailable.

An external trend can change orders even with zero recorded paid KOL posts. Do not fit every unexplained spike to creator carryover; report unexplained residual.

## Stage 3: reverse investment arithmetic

Definitions:
`S*`: targeted realized orders (or units if compatible);
`WSA`: expected weighted availability in [0,1];
`p_STC`, `p_CTO`: compatible conversion assumptions;
`E0`: predicted Product Seen without new KOL;
`β`: incremental Seen per eligible creator view, under specific assumptions;
`c`: assumed blended cost per view.

Then
`E* = S*/(p_STC*p_CTO*WSA)`
`ΔE = max(0,E*−E0)`
`V* = ΔE/β` for **validated** `β>0`
`B* = V*×c`.

If beta is a directional scenario instead of a validated effect, show a matrix rather than a required budget. Avoid a false binary claim such as “no KOL = no sales”; historical awareness, organic discovery, retargeting, and brand demand can persist.

Synthetic example:
- Target 100 orders, assumed STC 0.05, CTO 0.10, WSA 1.0.
- Required Seen = 100/(0.05×0.10)=20,000.
- Baseline Seen = 16,000; gap = 4,000.
- Scenario β = 0.0025 additional Seen per KOL view; required views = 1.6M.
- CPV 5 currency units/view; budget scenario = 8M currency units.
- At CPV 10, budget doubles. At half β, budget doubles. Neither 8M nor beta is a proven forecast until calibrated.

Also compute implied spend per incremental **margin-positive** order and compare to contribution margin, repeat purchase lifetime value where relevant, and a cash/risk ceiling. If spend exceeds incremental margin for the intended window, either lengthen a defensible payback horizon, adjust targeting, or reject the spend recommendation.

## Stage 4: time-safe backtesting

Set up a panel with **at least one prediction row per product × forecast cutoff**, and capture the exact source snapshot. Small datasets often support only an exploratory validation, not statistical confidence.

1. Choose a locked forecast horizon (next month; optionally +2/+3 separately).
2. Choose a cutoff date `T`.
3. Use only data actually available as of `T`: training rows `≤ T` and marketing plans/stock forecasts already recorded at `T`.
4. Fit all parameters, including `λ`, `β`, conversion rates, benchmark selection and shock handling **inside the training window**. Never use actual future views or stockout days unless labeling the test a **conditional/nowcast backtest**.
5. Predict `T+1` and freeze predictions. Move the cutoff and repeat.
6. Compare identical cutoffs and SKUs across models. Report cases where a product had no reliable price/stock/marketing data and was excluded.
7. Include raw actual, prediction, absolute error, stockout status, known confounders and failures; do not cherry-pick successful SKUs.

Candidate models:

| Model | Inputs | Purpose |
| --- | --- | --- |
| M0 | Historical units/orders, forecast availability, seasonality | Hard-to-beat benchmark |
| M1 | Historical Seen, STC, CTO, forecast availability | Tests funnel usefulness |
| M2 | M1 + lagged creator-content cohorts/adstock | Tests incremental predictive value of creators |
| M3 | M2 + documented external/launch/price regimes | Tests known regime shifts (avoid post-hoc fit) |

**Avoid post-treatment leakage**: if future Product Seen is the target outcome, do not use that observed future Seen to predict orders and call it an end-to-end ex-ante forecast. Report conditional and ex-ante results separately.

### Error metrics

With actual `y_i` and frozen predictions `ŷ_i`:

- `MAE = Σ|y_i−ŷ_i| / n` in orders/units.
- `WAPE = Σ|y_i−ŷ_i| / Σ|y_i|` if total actual > 0; do **not** average percentages.
- `Bias = Σ(ŷ_i−y_i)/Σ y_i` when denominator > 0.
- `MAE_Seen`, `WAPE_Seen` for Product Seen as a separate target.
- If lots of zero actuals, use MAE and explicit zero-case counts alongside WAPE; avoid MAPE for zeros.

For rolling multi-step evaluation, compute `+1`, `+2`, `+3` month errors separately and do not tune a model on those holdouts then report them as out-of-sample. Do not invent WAPE from a table unless the predictions were generated reproducibly by the described algorithm. If no reproducible run exists, say **"proposed model; backtest not verified."**

### Promotion gate

Prefer the simpler model unless the more complex model beats it on repeated **closed out-of-time** test windows, not just one SKU. If M2 fails to beat M1, retain creator adstock as an optional scenario driver, not an approved production forecast coefficient. Freeze a new model version and prospectively compare actuals.

## Decision rule when evidence is scarce

A useful partial answer is still possible:

- Provide **scenario bands** with explicitly chosen beta, λ, CPV, STC, CTO, WSA.
- Give a baseline scenario excluding new creator activity, plus lower/higher-spend options.
- Label missing causal identification, low sample size, unknown stockout intervals or view-age mismatches.
- Recommend a small staged budget and checkpoint criteria; no autonomous spending.
- Prioritize additional data only when the decision would materially change; do not demand perfect data before helping.
