# First Order Delivery Experience and Repeat Purchasing

CISC7204 Class B, Team 05 — executed analysis deliverable.

## Problem / research question

Does a customer's first-order delivery experience predict whether they will
come back and buy again? Using only information available by **14 days** after a
customer's first delivered order, we predict whether that customer makes a
**repeat purchase within the following 180 days**.

We deliberately answer a prediction question, not a causal one: the goal is to
rank and flag likely repeat purchasers early, while acknowledging that
"late delivery causes churn" cannot be established from observational data.

## Dataset source and usage permissions

Two sources are used:

- **Olist Brazilian E-Commerce Public Dataset** — a public, de-identified
  e-commerce dataset supplied as pre-cleaned feature tables
  (`cleaned_orders_features.csv`, `cleaned_customer_features.csv`) plus the
  raw `olist_*` tables. It is provided for teaching/research use; check the
  original Olist/Kaggle page for the exact license before any redistribution.
- **Online Retail II (UCI)** — used as a separate purchasing benchmark for
  RFM segmentation.
  Chen, D. (2012). Online Retail II. UCI Machine Learning Repository,
  https://doi.org/10.24432/C5CG6D, licensed under CC BY 4.0.

The raw input files are **not** stored in this repository; see
*Instructions for running the analysis* below.

## Methods and tools

**Tools:** Python 3.12 with pandas, NumPy, scikit-learn, Matplotlib, and
Jupyter/IPython (see `requirements.txt`).

**Cohort design (day-14 landmark):**

- Index order = first observed *delivered* order with valid timestamps.
- Landmark = index delivery date + 14 days.
- Follow-up window = (landmark, landmark + 180 days], fully observed before the
  endpoint `2018-08-31`.
- Customers with any other eligible order at or before the landmark are
  excluded. The primary rule is `delivered`; a `placed` variant is reproduced
  for reconciliation.

**Modelling:**

- Predictors restricted to information available by the landmark (controls:
  payment, item count, freight ratio, state, category, calendar time;
  experience: delivery time, delay, lateness flag, voucher use, review score).
- 60/20/20 chronological train/validation/test split (timestamp ties kept
  together).
- Models compared: constant-prevalence dummy, control-only logistic regression,
  full logistic regression, and random forest.
- Model selected on validation average precision; decision threshold selected
  on validation F1. Test labels are used only once, for final evaluation.
- Uncertainty via 500 resamples of whole calendar months (month-block bootstrap).
- Sensitivities: 90-day outcome, review-free model, and both order rules/endpoints.

## Key findings and one limitation

- The delivered-rule cohort contains **48,642 customers**, of whom **766
  (1.57%)** repeat within 180 days — a low base rate that dominates all metrics.
- The full **logistic regression** was selected. On held-out test data
  (n = 9,729; 144 repeaters), it achieved average precision **0.0201**, ROC AUC
  **0.569**, and Brier score **0.0146** — only a small improvement over the
  control-only model (AP 0.0198) and the dummy baseline (AP 0.0148).
- The bootstrap interval for *selected model minus controls* AP is
  **(-0.0025, +0.0043)**, which includes zero, so the delivery-experience
  features add little reliable predictive value beyond the control variables.
- Descriptive rates by review score are broadly flat (Wilson 95% intervals
  overlap), and validation permutation-importance drops for delivery, voucher,
  and review groups are all close to zero.

![Test precision-recall curves](results/figures/04_precision_recall.png)

![Repeat rate by delivery experience, voucher use and review score](results/figures/02_group_repeat_rates.png)

**Limitation:** this is a retrospective, observational analysis using each
order's *final recorded* status, and the low repeat prevalence (1.57%) plus only
three test months limit statistical resolution. None of the associations should
be interpreted as causal effects of the delivery experience.

## Instructions for running the analysis

1. **Environment.** Create a Python 3.12 environment and install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. **Input data.** Supply the raw inputs (not committed here). Create the
   directory `inputs/Data Collector_WANGCUI _ LU YINHAI/` containing:

   - `cleaned_orders_features.csv`
   - `cleaned_customer_features.csv`
   - `olist_ecommerce/olist_orders_dataset.csv`
   - `olist_ecommerce/olist_customers_dataset.csv`
   - `olist_ecommerce/olist_order_reviews_dataset.csv`

   And place the UCI workbook at `inputs/uci/online_retail_II.xlsx`
   (or point `TEAM05_UCI` at its location).

3. **Run.** Open `Team05_Executed_Analysis.ipynb` in Jupyter and run all cells
   top to bottom. Outputs are written to `results/` (figures to
   `results/figures/`) by default.

Optional environment variables:

| Variable | Purpose | Default |
| --- | --- | --- |
| `TEAM05_DATA` | Root folder containing the input tables | auto-detected `inputs/Data Collector_WANGCUI _ LU YINHAI` |
| `TEAM05_OUTPUT` | Output directory | `results/` |
| `TEAM05_UCI` | Path to `online_retail_II.xlsx` | `inputs/uci/online_retail_II.xlsx` |
| `TEAM05_ORDER_RULE` | `delivered` or `placed` index rule | `delivered` |
