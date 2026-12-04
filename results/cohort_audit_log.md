# Cohort audit log

{
  "primary_rule": "delivered",
  "rule_comparison": [
    {
      "rule": "placed",
      "customers": 48594,
      "repeat_180d": 769,
      "repeat_rate": 0.015824998971066387
    },
    {
      "rule": "delivered",
      "customers": 48642,
      "repeat_180d": 766,
      "repeat_rate": 0.015747707742280334
    }
  ],
  "48_customer_gap": "Customers with prior placed but not prior delivered orders account for the 48 extra delivered-rule cohort members.",
  "positive_counts": "Delivered and placed order outcomes also differ. Do not carry the 769 positive count into a delivered-only model.",
  "delay_flag": "Six rounded-day disagreements exist in the full 96,470 order population. Exact timestamps resolve them.",
  "follow_up": "Exclusion totals combine insufficient observation and prior-order exclusions. Do not attribute the entire excluded group solely to the cutoff.",
  "bootstrap": "Monthly-block bootstrap follows the more specific revised proposal and minutes, replacing its residual customer-bootstrap wording.",
  "split": "60/20/20 chronological split implements prior design. Final PDF split paragraph is incomplete.",
  "peer_review": "Two algorithms agree. No human peer sign-off is claimed."
}