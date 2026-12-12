# Executive Summary: Why Customers Leave and Where to Act

**Prepared by:** Benjamin
**Data:** Telco Customer Churn (Kaggle), 7,043 customers
**Method:** data cleaning, exploratory analysis, statistical tests, Looker Studio dashboard

## Business question

Which customers are leaving, and where should the company focus retention to protect revenue?

## Headline

One in four customers has left: **26.5%** (1,869 of 7,043; 95% confidence interval 25.5% to 27.6%). Those customers paid **139K a month**, which is **30.5%** of all monthly revenue, because churned customers pay more than loyal ones (74.44 against 61.27 a month; the 13.18 gap is statistically significant, 95% CI 11.77 to 14.58). Churn is concentrated in a few identifiable groups, so it can be targeted.

| Segment | Customers | Churn rate | Share of all churners |
|---|---|---|---|
| Month-to-month contract | 3,875 | 42.7% | 88.6% |
| One-year contract | 1,473 | 11.3% | |
| Two-year contract | 1,695 | 2.8% | |
| First year (0 to 12 months) | 2,186 | 47.4% | 55.5% |
| Fiber optic internet | 3,096 | 41.9% | 69.4% |
| Pays by electronic check | 2,365 | 45.3% | 57.3% |
| All customers | 7,043 | 26.5% | 100% |

## What the analysis found

- **Contract type is the strongest driver.** Month-to-month customers churn at 42.7%, against 11.3% on one-year and 2.8% on two-year contracts (chi-square 1,184.6, p below 0.001, Cramer's V 0.41, a strong association). They make up 88.6% of all churners.
- **Risk is highest early.** Churned customers had a median tenure of 10 months, against 38 for those who stayed. The first year has 47.4% churn and produces 55.5% of all churners. After four years the churn rate is 9.5%.
- **Fiber optic and electronic check stand out.** Fiber customers churn at 41.9% (DSL 19.0%) and pay 91.50 a month on average. Electronic-check payers churn at 45.3%, against 15% to 17% for automatic payment. Among internet customers, those with tech support churn at 15.2%, against 41.6% for those without it.

## Three recommendations

1. **Move month-to-month customers to annual contracts.** Offer a price lock or a discount at sign-up and again at months 6 to 9. If month-to-month churn fell from 42.7% to 35%, about 299 customers would stay, worth roughly 19,800 a month (about 238,000 a year). At 30%, about 493 customers and about 392,000 a year.
2. **Run a first-year retention programme.** Add an onboarding check at day 30, month 3 and month 6, and enrol new customers in automatic payment with a small credit. Track first-year churn monthly and aim for 35% or lower, from 47.4%.
3. **Fix the fiber optic offer.** Review service quality and pricing for fiber, and bundle a free tech support and online security trial. Fiber holds 69.4% of all churners, and customers with tech support churn far less.

## Caveats

The data is one snapshot with no dates, so these findings are associations, not proven causes. For example, lower churn with tech support may reflect the kind of customer who buys it. The revenue estimates are illustrative what-ifs that assume the lower churn rate is reachable and that retained customers keep paying their current average (66.40 a month for month-to-month). Test each action on a pilot group before a full rollout.

## Supporting files

- `churn_analysis.ipynb`: the full analysis (cleaning, EDA, charts, statistical tests)
- `telco_churn_dashboard_data.csv`: the cleaned data used in the dashboard
- Dashboard: see `work_log.md`
