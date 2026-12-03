# Forecast decision record template

Use this as an internal report, issue or pull-request attachment. Replace every placeholder from verified source data or label it explicitly as an assumption. Keep client-specific figures in a private workspace, not in a public skills repository.

## Decision and version
- Forecast ID / version:
- Decision date and timezone:
- SKU / variant / product family:
- Forecast horizon and cutoff:
- Objective: new demand / maintain / capture trend / recover stock-constrained demand:
- Requested decision: budget, target, reallocation, inventory gate:
- Authority: approver for spend and operational actions:

## Source ledger
| Source | System/tab | Snapshot/as-of | Data definition | Coverage | Missing / reliability |
| --- | --- | --- | --- | --- | --- |
| Funnel |  |  | Product Seen, ATC, orders/units |  |  |
| KOL |  |  | Content date, cost, measured views |  |  |
| Inventory |  |  | Variant availability by date |  |  |
| Other channels |  |  | Ads, affiliates, organic |  |  |
| Events |  |  | Launch, price, promotion, external trend |  |  |

## Forecast assumptions

| Parameter | Value | Observed / calibrated / assumed | Why | Sensitivity |
| --- | --- | --- | --- | --- |
| Baseline Product Seen without new KOL |  |  |  |  |
| Legacy marketing carryover |  |  |  |  |
| New KOL response coefficient beta |  |  |  |  |
| Monthly carryover lambda |  |  |  |  |
| Blended CPV |  |  |  |  |
| Seen to cart |  |  |  |  |
| Cart to order |  |  |  |  |
| Weighted stock availability |  |  |  |  |
| External trend / regime |  |  |  |  |

## Three scenarios

| Metric | Conservative | Base | Upside |
| --- | --- | --- | --- |
| KOL budget |  |  |  |
| Eligible creator impressions |  |  |  |
| Total Product Seen |  |  |  |
| ATC |  |  |  |
| Underlying orders/units |  |  |  |
| Realized orders/units |  |  |  |
| Gross/contribution margin per additional order |  |  |  |
| Marketing payback assumption |  |  |  |

**Mandatory distinction**: separate estimated sales *without new KOL* from additional modeled sales. If the incremental response is not validated, present it as a hypothetical decision scenario rather than attributed KOL orders.

## Stock and spending gates

- Can the intended hero variants remain purchasable across the activation? If no, delay spend or reallocate.
- Are price and promotion assumptions stable enough?
- Is creator spend contracted, paid, or accrued? Are multi-post fees deduplicated?
- Is CPV measured on a comparable view-age window?
- Is modeled cost per incremental order below contribution margin or within an explicitly approved lifetime-value payback?
- Which day or metric triggers pause, revise, or scale (e.g., D+7 views/CPV, marketplace Seen, ATC)?
- Who approves execution? The agent must not autonomously change budgets or source files.

## Evidence and validation record

- M0 baseline error: MAE ___, WAPE ___ on ___ closed, out-of-time product-months.
- M1 funnel error: MAE ___, WAPE ___ on the same rows.
- M2 adstock error: MAE ___, WAPE ___ on the same rows.
- Product Seen error reported separately.
- Parameters selected before holdout? yes/no.
- Future realized creator impressions, Product Seen or stockout used as model input? yes/no; if yes, label **conditional/nowcast** not ex-ante forecast.
- Key failed prediction / regime change:
- Promotion criterion met? yes/no/insufficient evidence.
- Forecast status: exploratory scenario / conditionally validated / prospectively validated.
- Next validation date and actual-outcome check:

## Recommendation sentence

"At an assumed CPV of __ and 100% / __% stock availability, a __ budget would buy about __ eligible creator impressions. Under an **assumed or empirically estimated** response of __ marketplace Product Seen per 1,000 creator impressions, the model yields __ Product Seen, __ ATC and __ orders over __ months. The baseline without new KOL is __; incremental effect is **[hypothetical / validated]**. The decision should be revisited if __ or __ changes."

## Error handling

If sources conflict, freeze no single 'truth' silently; show definitions and compare. If actual stockout is unknown, use bounds rather than inventing zero days. If data are insufficient for a coefficient, never backsolve one from the sales target and call it predictive. If a previous model generated unsupported accuracy claims, flag and supersede them with a reproducible versioned analysis.
