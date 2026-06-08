# Model Card: Customer Churn Prediction Model

## 1. Model Details
- **Model type:** Random Forest Classifier (ensemble tree)
- **Version:** 1.0
- **Created:** [Date]
- **Owner:** Analytics team
- **File:** model.pkl

## 2. Intended Use

### Primary use
Score individual customers for 60-day churn risk.
Output is used to prioritise outreach in the CRM system.

### Intended users
- CRM automation system (via API in Part 4)
- Marketing team (campaign targeting)
- Customer success team (proactive intervention)

### Out-of-scope uses
- Automatically restricting customer accounts
- Pricing decisions
- HR or employee-related decisions

---

## 3. Training Data
- **Source:** Company D2C orders, support tickets, web events, campaigns
- **Snapshot date:** 2023-12-31
- **Training samples:** 1,182
- **Target variable:** `churned` (1 = churned within 60 days of snapshot)
- **Class balance:** 19.6% churned / 80.4% retained

---

## 4. Features Used (Top 4)
| Feature | Description | Importance |
|---------|-------------|------------|
| recency_days | Days since last order | 0.380 |
| ticket_count | Total support tickets | 0.250 |
| monetary | Total lifetime spend | 0.220 |
| frequency | Total orders placed | 0.150 |

---

## 5. Performance (Test Set)

| Metric | Value |
|--------|-------|
| ROC-AUC | 0.52 |
| PR-AUC | 0.23 |
| Precision (churn class) | 0.20 |
| Recall (churn class) | 0.87 |
| F1 (churn class) | 0.32 |
| Decision threshold | 0.40 |

**Threshold justification:** At 0.40 we achieve recall of ~0.87,
meaning we catch ~87% of churners while keeping false positives manageable.
Missing a churner (false negative) costs approximately $1,500 in LTV vs.
$10 in wasted campaign spend for a false positive — so we heavily bias toward recall.

---

## 6. Limitations
- Model trained on data up to 2023-12-31 — performance may degrade over time
- Customers with fewer than 2 orders have very limited feature signals
- Does not account for external factors (competitor promotions, economic conditions)
- Trained on one product category — may need retraining for new categories

---

## 7. Ethical Risks & Mitigation
| Risk | Mitigation |
|------|-----------|
| Demographic bias in spend/engagement features | Audit segment-level performance quarterly |
| Over-reliance on model decisions | Model scores support human decisions — not replace them |
| Privacy: individual-level scores | Scores stored internally, not shared externally |
| Self-fulfilling prophecy | Don't reduce service quality for high-risk customers |

---

## 8. Monitoring & Retraining
- **Scheduled retraining:** Quarterly
- **Trigger-based retraining:** If ROC-AUC drops >5% on monthly cohort
- **What to monitor:** Score distribution, feature means, actual churn rate vs predicted

---

## 9. When NOT to Use
- Do not use as sole basis for any adverse action against a customer
- Do not use within 2 weeks of a major site outage or campaign event (data will be skewed)
- Do not apply to B2B accounts — trained on D2C behaviour only
