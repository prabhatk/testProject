# Renewal / Churn Prediction at T-15 Days: Agent Problem Statement

Prepared by: \[\[YOUR NAME\]\] | Date: \[\[DATE\]\] | Version: \[\[v1\]\]

How to use: Fill every \[\[PLACEHOLDER\]\] field, then give this document and the dataset schema (and a 20-row sample if possible) to the agent.

## 1. Role of the Agent

You are a senior data scientist / ML engineer. Read this problem statement and the schema provided. Identify which columns map to the feature groups below, define the label and snapshot logic, build the features, train and evaluate the model, and report results. If something is ambiguous or missing, list your assumptions explicitly before proceeding. Do not silently guess.

## 2. Business Context

- Product / platform: \[\[e.g., OTT streaming app with sports and entertainment content\]\]
- Subscription types: \[\[e.g., monthly, quarterly, annual\]\]
- Business goal: Identify, 15 days before the subscription end date, which users will NOT renew, so the retention team can act (offers, reminders, nudges).
- Retention team capacity: \[\[e.g., can contact top 10% of at-risk users per cycle\]\]
- Cost of a wrong prediction: \[\[e.g., discount given to a user who would have renewed anyway\]\]

## 3. Problem Definition

**Task:** Binary classification, predicting renewal (1) vs churn (0) for each user-subscription cycle.

**Prediction point (T-15):** One snapshot per (user, subscription cycle), taken exactly 15 days before the cycle's end date.

**Label:**

- renewed = 1 if a new paid subscription starts within \[\[GRACE WINDOW, e.g., 7\]\] days after end date
- renewed = 0 otherwise
- Label column in dataset: \[\[LABEL COLUMN NAME or describe how to derive it\]\]

**Unit of data:** One row per user per cycle. Users with multiple cycles contribute multiple rows.

**Strict leakage rule:** Every feature must use only data available up to and including T-15. Never use data from the last 15 days of the cycle, cancellation events, or renewal-day payment outcomes.

## 4. Data Available

- Dataset / table name(s): \[\[TABLE NAMES or FILE PATHS\]\]
- Schema: \[\[PASTE SCHEMA HERE\]\]
- Date range: \[\[START DATE\]\] to \[\[END DATE\]\]
- Row count (approx.): \[\[NUMBER\]\]
- Environment: \[\[e.g., Databricks + PySpark, or Python + pandas\]\]

The agent must map the schema to these feature groups and report which groups are missing:

| Group | What to look for |
| --- | --- |
| A. Subscription | plan, price, billing cycle, tenure, previous renewals, auto-renew flag, promo/discount and expiry, upgrade/downgrade, trial vs paid |
| B. Usage | minutes, sessions, active days over 1, 3, 7, 14, 30, 60, 90 day windows, total and per category (sports, entertainment) |
| C. Content progress | % completion, unfinished series, last-watched status |
| D. Payment | payment method, failures, retries, refunds, card expiry |
| E. Support / sentiment | tickets, ratings, NPS/CSAT, cancel-page visits |
| F. Communication | email/push open and click rates, opt-outs |
| G. Profile | acquisition channel, device, city, signup cohort |
| H. Time | end-date month, day of week, sports seasons, festivals |

Custom groups or columns specific to our data: \[\[ADD ANY\]\]

## 5. Current Status (what has already been tried)

- Features used so far: \[\[e.g., usage minutes in 1 to 90 day windows by category\]\]
- Model: \[\[e.g., XGBoost with SHAP\]\]
- Result: AUC about 0.69 to 0.70, not satisfactory
- Target metric: \[\[e.g., AUC >= 0.80, PR-AUC, precision@top-10%\]\]

## 6. What the Agent Must Do

1. **Understand the schema.** Map columns to groups A to H. List what is available and what is missing.
2. **Audit the label.** Check grace window, involuntary vs voluntary churn (payment failure), dormant users, duplicates, class balance.
3. **Build the T-15 snapshot table.** Compute all features using only data up to T-15.
4. **Engineer features:**
   - Window ratios and slopes (7d/30d, 30d/90d, last 15d vs previous 15d)
   - Active days, longest gap between sessions, recency (overall and per category)
   - Sports vs entertainment share and sports-event dependency
   - Content progress features
   - Subscription, payment, tenure and renewal-history features
5. **Split by time**, not randomly. Train on older cycles, validate on later, test on the latest.
6. **Train models:** logistic regression baseline, then LightGBM / XGBoost / CatBoost. Handle imbalance (class weights or scale\_pos\_weight). Use early stopping and regularization.
7. **Evaluate:** AUC, PR-AUC, precision and recall at top 5/10/20%, lift, calibration, train vs test gap, and per-segment metrics (sports-only, entertainment-only, mixed, first renewal vs repeat, monthly vs annual).
8. **Explain:** SHAP summary and top 15 drivers in plain business language.
9. **Diagnose:** if the target is not met, state clearly whether the limit is data, label or model, and what extra data would help.

## 7. Constraints

- No future data (leakage) in any feature.
- Must be reproducible: fixed seeds, saved feature code, versioned outputs.
- Features must be computable in production at T-15 for new users.
- Business constraints: \[\[e.g., no PII usage, latency, tools allowed\]\]

## 8. Expected Deliverables

- Schema-to-feature mapping and a list of assumptions
- Label definition and data quality report
- Feature engineering code (\[\[PySpark / pandas\]\])
- Trained model and evaluation report with the metrics above
- SHAP-based insights and recommended retention actions per risk segment
- Scoring pipeline: input is users at T-15, output is churn probability and risk band (High / Medium / Low)
- Short summary of next steps and data gaps

## 9. Success Criteria

- Primary: \[\[e.g., AUC >= 0.80 on time-based test set\]\]
- Business: \[\[e.g., top 10% risk users capture at least 30% of all churners\]\]
- Explainability: top drivers understandable by the retention team

## 10. Questions the Agent Should Ask If Unclear

- Which column marks renewal, and what is the grace period?
- Is auto-renew available, and is it captured as of T-15?
- Are free trials and promo users part of the population?
- Should involuntary churn be modeled separately?

## 11. Notes

&#91;\[ANY EXTRA CONTEXT, KNOWN DATA ISSUES, OR BUSINESS RULES\]\]
