# Metrics Dictionary

## Core formulas
- Refund rate (amount) = refund_amount / gross_sales
- Net retention = net_sales / gross_sales
- CTR = clicks / impressions
- CPC = spend / clicks
- ROAS = attributed_gmv / spend
- Spend-to-net ratio = spend / real_tmall_net

## Reconciliation formulas
- real_tmall_gross = ledger_total_gross - jd_gross
- real_tmall_net = ledger_total_net - jd_net
- gross_variance = store_payment - real_tmall_gross
- gross_variance_pct = gross_variance / real_tmall_gross

## Status thresholds
- reconciliation_status=OK: abs(gross_variance_pct) < 15%
- reconciliation_status=WARN: 15% <= abs(gross_variance_pct) < 25%
- reconciliation_status=CRITICAL: abs(gross_variance_pct) >= 25%

## Anomaly thresholds (default)
- refund_rate > 25% => red
- spend_to_net_ratio > 30% => red
- ROAS < 2.5 => red (for current phase baseline)
