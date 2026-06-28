# T-Bank Travel: EDA & Product Hypotheses

Exploratory data analysis on T-Bank's travel service dataset (~800k rows).  
Focus: user behaviour, hotel booking conversion drivers, and cross-sell opportunity sizing.

---

## Key Findings

**Customer portrait**  
Typical user: male, 29–41 years old, higher education, lives in Moscow, holds Tinkoff Black or Black Premium subscription.

**Cross-sell opportunity (Hypothesis 1)**  
- 79% of air ticket buyers **never** book a hotel through T-Travel  
- Peak hotel conversion occurs **1–3 days after first air order** (28.5% vs 19.7% on day 0)  
- Customers who buy tickets **2+ weeks in advance** convert to hotel at 49% vs 35%  
- Conclusion: a targeted push notification in the 1–3 day window is the highest-leverage intervention

**International routes (Hypothesis 2)**  
- Dubai (53.7%) and Istanbul (46.7%) show above-average hotel conversion vs overall ~34.5%  
- Of 3,524 clients who flew to Istanbul or Dubai, **50.7% did not book a hotel through T-Travel**  
- International hotels cost 2.4× more (median 10,854 vs 4,529 RUB) — higher revenue per conversion  
- Conclusion: a popup hotel offer at the moment of international ticket purchase targets a high-value, high-intent segment

**Business traveller segment**  
- 52% of hotel bookings are for exactly 1 night — driven by business trips (top cities: Krasnodar, Rostov, Voronezh)  
- 1-night customers are the most loyal: **83.1% rebook** vs 74.3% average, median 3 bookings per client

**Data quality findings**  
Identified three systemic issues in the raw pipeline:  
1. `order_rk` placeholder (49,053 rows with `order_rk = const`, all nulls in status/type) — potential clients with no purchase  
2. 4 email-related features filled in <3% of rows — uninformative, excluded  
3. `cancel_dttm` missing despite confirmed cancellations in `order_status_cd` — logging error

---

## Stack

`Python` · `pandas` · `matplotlib` · `seaborn` · `Google Colab` · `Jupyter Notebook`

---

## Files

| File | Description |
|------|-------------|
| `tbank_travel_eda.ipynb` | Full analysis: data quality → univariate → bivariate → hypotheses |
