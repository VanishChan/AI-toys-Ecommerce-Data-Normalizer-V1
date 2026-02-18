# ecommerce-data-normalizer Skill

A standalone Codex skill for objective ecommerce data normalization and reconciliation.

## Scope
Current focus: domestic ecommerce baseline (Tmall-led, with Tmall-JD reconciliation).

Roadmap:
- Domestic: JD, Douyin ecommerce, Xiaohongshu ecommerce
- Overseas: Amazon, Shopify, TikTok Shop

## Core principle
Reconciliation first, interpretation second.

## Inputs
1. Store sales export
2. Ad report (Wanxiangtai or equivalent)
3. Tmall-JD ledger (or channel ledger)

## Outputs
- 01_normalized_daily.csv
- 02_monthly_summary.csv
- 03_reconciliation.csv
- 04_hypothesis_and_ab_tests.csv
- 05_objective_analysis_report.md
- 06_machine_summary.json

## Usage
Copy `ecommerce-data-normalizer/` into your Codex skills directory and trigger it with a brief plus three input files.
