# Vinorama Customer Segmentation & LTV Analysis

![Segmentation Dashboard](vinorama_segmentation.png)

## Problem Statement

Vinorama, a US-based DTC wine retailer, is spending marketing budget
uniformly across 4,000 customers with dramatically different behaviors
and values. This analysis segments customers using RFM scoring and
K-means clustering, models 12-month lifetime value using BG/NBD and
Gamma-Gamma probabilistic models, and delivers a concrete budget
reallocation strategy.

---

## Methodology

### Stage 1: RFM Scoring
Every customer scored 1–5 on three dimensions:
- **Recency** — days since last purchase (lower = better)
- **Frequency** — number of orders placed
- **Monetary** — total spend over observation period

### Stage 2: K-Means Clustering
- Standardized RFM features before clustering (distance-based algorithm)
- Tested k=2 through k=8 using elbow method and silhouette score
- Selected k=5 for business interpretability
- Silhouette score peaked at k=2-3; k=5 chosen as analytically justified
  override — a defensible tradeoff between statistical optimality and
  actionable segment granularity

### Stage 3: BG/NBD + Gamma-Gamma LTV Modeling
**BG/NBD** (Beta Geometric / Negative Binomial Distribution):
- Models how many purchases a customer will make
- Estimates probability customer is still active (not churned)

**Gamma-Gamma**:
- Given a customer purchases, models their expected order value
- Applied only to repeat purchasers (frequency > 0)

**Combined** to produce 12-month discounted LTV per customer
using 10% annual discount rate (standard DTC e-commerce benchmark)

---

## Key Findings

### The Pareto Insight
| Segment | Customers | % of Customers | Avg LTV | % of Total LTV |
|---------|-----------|---------------|---------|----------------|
| Champions | 232 | 5.8% | $5,507 | 23.9% |
| Loyal Customers | 941 | 23.5% | $2,568 | 45.2% |
| At Risk | 2,123 | 53.1% | $1,007 | 27.1% |
| New Customers | 520 | 13.0% | $320 | 3.1% |
| Lost | 184 | 4.6% | $223 | 0.7% |

**31.7% of customers drive 69.1% of projected 12-month revenue.**

### LTV Gap is Striking
Champions have 17x higher average LTV than New Customers ($5,507 vs $320).
A Champion predicts 10.2 purchases in the next 90 days vs 0.8 for Lost customers.

### The At Risk Problem
At Risk is the largest segment (53% of customers) with moderate LTV.
Not all are worth saving — only the top 30% by RFM score justify
win-back campaign spend.

---

## Targeting Strategy

See [targeting_memo.txt](targeting_memo.txt) for full recommendations.

| Segment | Strategy | Budget Priority |
|---------|----------|----------------|
| Champions | Retention + exclusivity | High |
| Loyal Customers | Upsell to higher price points | High |
| At Risk (top 30%) | Win-back campaign | Medium |
| New Customers | Convert to repeat buyers | Medium |
| Lost | Suppress from paid campaigns | Zero |

**Projected impact:** 15-20% improvement in blended retention ROI
by concentrating spend on highest-LTV segments.

---

## Modeling Notes

- BG/NBD prob_alive values clustered near 1.0 — artifact of simulated
  data generated with consistent purchase patterns. Real transaction data
  would show meaningful churn probability variation across segments.
- K-means struggled to separate Lost vs New Customers on RFM alone —
  both show low frequency and moderate recency. A recency threshold
  rule (>180 days = Lost) would improve separation in production.
- Gamma-Gamma assumes purchase frequency and order value are independent
  — a known limitation acknowledged in the original Fader et al. paper.

---

## Tools & Technologies

- **Python** — pandas, scikit-learn, lifetimes, matplotlib
- **Models** — K-Means clustering, BG/NBD, Gamma-Gamma
- **Methods** — RFM scoring, silhouette analysis, probabilistic LTV
- **Benchmarks** — US DTC e-commerce parameters (Wine Institute 2023,
  Klaviyo DTC Benchmark Report)

---

## Project Structure
```
.
├── vinorama_customer_segmentation.ipynb  # Full pipeline
├── vinorama_segmentation.png             # 8-panel dashboard
├── cluster_selection.png                 # Elbow + silhouette charts
├── targeting_memo.txt                    # Budget strategy memo
└── README.md
```

---

*Customer data simulated using published US DTC e-commerce benchmarks.
Methodology based on Fader, Hardie & Lee (2005) BG/NBD model and
Fader & Hardie (2013) Gamma-Gamma spending model.*
