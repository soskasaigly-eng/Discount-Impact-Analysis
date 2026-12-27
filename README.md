# Discount Impact Analysis — Algerian E-commerce

> **Do discounts raise profit, or just orders?**
> A Python pipeline that measures the real impact of promotions on an online store with cash-on-delivery (COD) sales.

## The idea in one minute

In a COD market, an order is not revenue: it can be cancelled before shipping or refused at the door, and both still cost money. So order counts can make a promotion look better than it is.
This project compares **discounted vs non-discounted orders** with three measures, each with a bootstrap confidence interval:

| Measure | Question it answers | Definition |
|---|---|---|
| **CM1 → CM3** | Is the order profitable? | CM1 = net revenue − COGS · CM2 = CM1 + shipping revenue − fulfilment · CM3 = CM2 − marketing spend (delivered orders only) |
| **AOV** | Do discounted orders carry smaller baskets? | Net revenue ÷ delivered orders |
| **RR (refusal rate)** | Are discounted COD orders refused more? | COD refused ÷ COD delivery attempted |

Every stage runs automatic accounting checks (totals reconcile, no revenue on undelivered orders, groups partition the orders) and prints `all good`, a warning or an error.

## Key results

| Metric | Discount orders | No-discount orders | Difference |
|---|---:|---:|---|
| Orders placed | 13,555 | 22,583 | 37.5% of orders carry a discount |
| Delivered, % of placed | 66.5% | 73.5% | −6.9 pp |
| AOV (net, delivered) | 5,834 DZD | 6,789 DZD | −955 DZD (−14.1%) · 95% CI [−1,088; −823] |
| CM2 per placed order | 1,308 DZD | 2,189 DZD | −40% |
| COD refusal rate | 25.65% | 18.86% | **+6.79 pp (1.36×)** · 95% CI [5.70; 7.87] |

**Whole-period profit (DZD):**

| Net revenue | CM1 | CM2 | Marketing | CM3 |
|---:|---:|---:|---:|---:|
| 165.3M | 42.7% | 40.6% | −25.1M | **42.0M (25.4%)** |

- The refusal gap appears in **all 7 categories** (+5.0 to +8.8 pp) and survives category standardization (6.82 pp), so it is not a category-mix effect.
- Takeaway: a promotion must lift volume enough to cover smaller baskets, lower delivery success and more refusals. More orders alone is not proof it paid off.

## Repository

```
clean_orders.py                cleaning + discount classification
cm3_calculator.py              CM1, CM2, CM3 + reconciliation checks
aov_calculator.py              AOV by discount group + bootstrap
refusal_rate.py                COD refusal rate + category RR
discount_impact_pipeline.py    end-to-end run (single file)
dz_ecom_dataset/               7 simulated CSV files + data dictionary
docs/                          README.pdf, Discount_Impact_Report.pdf
```

## Run it

```bash
pip install pandas numpy
python discount_impact_pipeline.py   # prints checks and saves discount_impact_report.txt
```

## Limitations and next steps

- Observational comparison, **not causal**: customers, channels and season differ between groups. Next: campaign-window analysis (pull-forward effect) and difference-in-differences inside each campaign.
- Marketing spend is only available per day and channel, so the group profit view stops at CM2.
- Free-shipping value is estimated; "refused" includes all COD return reasons.
- Planned: channel performance (CPA, CTR, conversion, ROAS) and a COD risk model.

📄 Full details: [Discount_Impact_Report.pdf](Discount_Impact_Report.pdf)
