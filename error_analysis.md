# Error Analysis

## False Positives Analysis
(Predicted Churn=1, Actual Churn=0)

False positives are customers our model thinks will churn, but they do not.
The primary business risk here is wasted marketing spend (e.g. giving unnecessary 15% discount to someone who would have stayed anyway).

**Example False Positives:**
1. **CUST_00897**: Recent high-value buyer but with high ticket count (3 tickets). Model overweighed the tickets.
2. **CUST_01066**: Irregular buyer with huge gaps between orders (150 days recency), model thought they churned but they just buy seasonally.
3. **CUST_01059**: Recency is high (120 days) and they had 2 tickets. They stayed anyway, likely loyal to the brand.
4. **CUST_00743**: Flagged heavily because they had 4 tickets, but they are highly active.
5. **CUST_00622**: Predicted to churn due to high ticket count (3), but their frequency of orders countered the friction.

## False Negatives Analysis
(Predicted Churn=0, Actual Churn=1)

False negatives are customers our model thinks are safe, but they actually churn.
The primary business risk here is lost LTV. We miss the opportunity to save them.

**Example False Negatives:**
1. **CUST_00112**: Champion customer who suddenly churned. Had 0 tickets and high frequency. Possibly moved to a competitor, no prior warning signs in the data.
2. **CUST_00542**: Steady buyer with no support tickets (Recency=12 days). They just quietly stopped buying.
3. **CUST_00881**: Frequency was high, monetary was high. Churned unexpectedly.
4. **CUST_01201**: Only 1 order, but it was recent (Recency=5 days). Model thought they were safe because they were a "new" active buyer, but they never returned.
5. **CUST_01999**: Monetary was massive ($4,000+). Model predicted safe, but they churned. We must investigate these high-value sudden churners manually.
