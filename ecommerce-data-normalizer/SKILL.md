---
name: "ecommerce-data-normalizer"
description: "Use when the user provides the three domestic ecommerce reports (store sales export, Wanxiangtai ad report, Tmall-JD sales ledger) and asks for objective data consolidation, reconciliation, trend analysis, and structured outputs for downstream GTM-social-ecommerce closed-loop decision making."
---

# Ecommerce Data Normalizer

## When to use
- User uploads/provides three fixed reports and wants standardized analysis.
- User asks for "先整理再分析" and wants less subjective interpretation.
- User wants output packages that can be consumed in another workspace for management decisions.

Required core inputs:
1. Store sales export (Tmall backend)
2. Wanxiangtai ad report
3. Tmall-JD sales ledger

Current phase:
- Domestic ecommerce-first implementation (Tmall baseline).

Planned extension:
- Domestic channels: JD, Douyin ecommerce, Xiaohongshu ecommerce.
- Overseas channels: Amazon, Shopify, TikTok Shop and other marketplace exports.
- Reuse the same normalization framework and reconciliation logic, then add channel-specific metric adapters.

## Hard rules
1. Reconciliation first, interpretation second.
2. Output evidence tables before conclusions.
3. Every conclusion must reference a metric delta and date window.
4. Separate facts from hypotheses:
- Facts: directly calculated from source data.
- Hypotheses: possible causes with confidence and verification plan.
5. Do not output only prose. Must produce structured files.

## Workflow
1. Validate input completeness
- Check all 3 files exist.
- Check date coverage and overlap windows.
- Flag partial month windows explicitly.

2. Normalize and align
- Build daily-level normalized table (date-keyed).
- Build month-level summary table.
- Use "real Tmall" rule for sales reconciliation:
  - `real_tmall_gross = total_gross - jd_gross`
  - `real_tmall_net = total_net - jd_net`

3. Reconcile metrics across sources
- Compare store payment vs ledger-based real Tmall gross/net.
- Output variance amount and variance ratio.
- Detect severe mismatch thresholds (default 15%+ variance).

4. Trend and anomaly detection
- Week-over-week and period-over-period changes.
- Identify anomalies in:
  - refund rate
  - spend/net ratio
  - CTR/CPC/ROAS drift
- Emit only evidence-backed anomaly records.

5. Produce structured outputs
- `01_normalized_daily.csv`
- `02_monthly_summary.csv`
- `03_reconciliation.csv`
- `04_hypothesis_and_ab_tests.csv`
- `05_objective_analysis_report.md`
- `06_machine_summary.json`

6. Hand-off ready package
- Package outputs in one folder for downstream workspace.
- Keep naming stable so later automations can read these files.

7. Channel extension mode (when new channel files are provided)
- Keep core output schema unchanged.
- Add channel-specific source columns with stable prefixes, e.g.:
  - `source_jd_*`
  - `source_douyin_*`
  - `source_xhs_*`
  - `source_amazon_*`
  - `source_shopify_*`
- Preserve cross-channel comparability at month summary level.

## Output spec
Write outputs to:
- `/Users/cressvanish/Documents/New project/output/ecommerce-data/<YYYY-MM-DD>/`

Minimum required columns:

`01_normalized_daily.csv`
- date
- source_store_payment
- source_ad_spend
- source_ad_gmv
- source_ledger_total_gross
- source_ledger_total_refund
- source_ledger_total_net
- source_ledger_tmall_gross
- source_ledger_tmall_refund
- source_ledger_tmall_net
- source_ledger_jd_gross
- source_ledger_jd_refund
- source_ledger_jd_net

`02_monthly_summary.csv`
- month
- days_covered
- impressions
- clicks
- spend
- ad_gmv
- ctr
- cpc
- roas
- real_tmall_gross
- real_tmall_net
- refund_rate
- spend_to_net_ratio

`03_reconciliation.csv`
- month
- store_payment
- real_tmall_gross
- gross_variance
- gross_variance_pct
- real_tmall_net
- reconciliation_status

`04_hypothesis_and_ab_tests.csv`
- issue_id
- metric_signal
- possible_cause
- confidence_0_1
- proposed_ab_test
- success_metric
- fail_fast_window

`05_objective_analysis_report.md`
- Section 1: Fact table summary
- Section 2: Variance and anomalies
- Section 3: Hypotheses (ranked by confidence)
- Section 4: AB test queue (top 3 only)
- Section 5: Required next data submission

`06_machine_summary.json`
- run_date
- coverage
- key_metrics
- anomalies
- top_hypotheses
- next_actions

## References to load when needed
- Metric definitions and formulas: `references/metrics-dictionary.md`
- Input brief template: `assets/ecommerce-data-brief-template.md`

## Execution notes
- Prefer Python for deterministic table output.
- If pandas/openpyxl unavailable, parse `.xlsx` XML as fallback.
- Preserve source values; derived fields must be explicit.
