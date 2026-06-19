# Product Research Workflow With Keepa MCP

This guide shows how Amazon sellers and product managers can use Keepa MCP for structured product research.

Keepa data is powerful, but it should not be treated as a final launch decision by itself. Use it to form hypotheses, identify risks, and decide what evidence is still missing before sourcing, launching, or scaling.

## When To Use This Workflow

Use this workflow when you want to evaluate:

- A product idea before sourcing.
- A competitor ASIN before listing work.
- A category or niche before market entry.
- A portfolio of current ASINs for velocity or inventory risk.
- A deal or sourcing opportunity before buying stock.

## 1. Start With A Research Question

Good prompts start with the decision you need to make.

```text
Use Keepa to evaluate whether this product direction is worth deeper research.

Marketplace:
Category or niche:
Known ASINs:
Target price range:
Business constraint:
Decision needed:
```

Examples:

```text
Use Keepa to compare these 10 competitor ASINs for price stability, sales velocity, seller count, and seasonality.
```

```text
Use Keepa to analyze whether this Home & Kitchen niche has stable demand or only seasonal spikes.
```

```text
Use Keepa to check whether my inventory is at stockout risk or tying up cash for too long.
```

## 2. Read Price Stability Before Margin Assumptions

Price history helps determine whether a product's apparent margin is stable.

| Signal | Product-Manager Reading |
| --- | --- |
| Stable price band | Margin assumptions may be more reliable |
| Frequent price drops | Competition or promo pressure may be high |
| Long discount periods | Regular price may be unrealistic |
| Sudden price increase | Possible stockout, seasonality, or supply constraint |
| Large marketplace price spread | Check seller quality, fulfillment, and offer comparability |

Useful MCP prompts:

```text
Use Keepa price history to evaluate whether this ASIN has a stable selling price or frequent discount pressure.
```

```text
Compare price stability across these competitor ASINs and flag products where margin assumptions may be unreliable.
```

## 3. Validate Sales Velocity And Cash-Flow Risk

Sales velocity should be read together with price, inventory, seller count, and seasonality.

| Signal | Product-Manager Reading |
| --- | --- |
| High velocity + stable price | Candidate for deeper competitor/VOC review |
| High velocity + falling price | Demand exists, but price competition may be intense |
| Low velocity + high rank volatility | Risk of tying up inventory |
| Velocity concentrated in a short period | Possible event-driven or seasonal demand |
| Strong velocity but many sellers | Market may be real but hard to defend |

Useful MCP prompts:

```text
Use Keepa sales velocity to identify which ASINs are fast movers, slow movers, or seasonal movers.
```

```text
Analyze these ASINs for cash-flow risk. Flag products with low velocity or long inventory days.
```

## 4. Separate Trend From Seasonality

A product can look attractive during a seasonal spike but weak across the full year.

Questions to ask:

- Does demand repeat every year or only spike once?
- Does price remain stable during peak season?
- Do competitors stock out during spikes?
- Does rank recover after the season?
- Is the product tied to Q4, back-to-school, summer, gifting, or event cycles?

Useful MCP prompt:

```text
Use Keepa historical data to identify whether these ASINs show stable demand, seasonal demand, or one-time spikes.
```

## 5. Evaluate Competition Strength

Seller count and market saturation should be interpreted with product form and review barriers.

| Signal | Product-Manager Reading |
| --- | --- |
| Few sellers + high velocity | Potential opportunity, but check brand/IP/exclusivity risk |
| Many sellers + falling price | Commodity pressure likely |
| One dominant seller | Check brand moat, review moat, and supply advantage |
| High review count gap | New seller trust barrier may be high |
| Frequent seller changes | Market may be unstable or arbitrage-driven |

Useful MCP prompts:

```text
Use Keepa seller lookup and competitor analysis to identify whether this market is dominated by a few sellers or fragmented.
```

```text
Find products with high sales but fewer than five sellers, then flag possible IP, brand, or supply-chain risks.
```

## 6. Build A Decision Memo

After running Keepa tools, structure the output like this:

```text
## Summary
## Evidence Used
## Price Stability
## Sales Velocity
## Seasonality
## Competition Strength
## Inventory / Cash-Flow Risk
## Product Research Hypotheses
## Missing Evidence
## Next Actions
```

Missing evidence often includes:

- Review/VOC analysis.
- FBA fee and landed-cost model.
- Compliance and patent risk checks.
- Supplier quote and MOQ validation.
- Packaging and damage-risk review.
- Ad CPC and conversion assumptions.

## 7. Anti-Patterns

- Treating BSR or sales velocity as an exact sales forecast without context.
- Ignoring price drops when calculating margin.
- Assuming a seasonal spike is stable demand.
- Treating low seller count as automatically attractive.
- Moving to supplier commitment without VOC, cost, compliance, and patent checks.

## Copy-Ready Agent Prompt

```text
Use Keepa MCP to create a product research memo.

Inputs:
Marketplace:
Category or niche:
ASINs:
Target price range:
Business constraints:

Analyze:
1. Price stability
2. Sales velocity
3. Seasonality
4. Seller count and competition strength
5. Inventory and cash-flow risk
6. Missing evidence before sourcing or launch

Separate facts from interpretation.
Do not invent sales, margin, compliance, patent, or supplier conclusions.
Return a decision-support memo with next actions.
```
