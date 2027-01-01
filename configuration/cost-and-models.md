---
title: Review usage and processing details
---

# Review usage and processing details

Customers choose a Review tier and see usage as successfully reviewed files. Areforge manages model selection and processing internally; a customer does not choose a model per file. This page documents technical details and the model-usage metrics available in the app, not the customer billing unit.

## Customer usage

| Tier | Successful files per increment | Credit use |
|---|---:|---:|
| Essential | 25 | 1 credit |
| Advanced | 50 | 3 credits |

Skipped files and failed reviews do not count. The current technical cap is 50 files per Review, so a 50-file Review uses 2 credits on Essential. Checks, linked-repository context, Change Impact, Advanced Database and Security Review, optional Security Gate status publication, and eligible sequence diagrams use no separate customer credits. These analyses can add internal AI processing cost, which Areforge tracks separately from customer credit usage.

## Review file limits

## Filters before the model

| Layer | Default | Effect |
|---|---|---|
| Ignore patterns | locks, minified, vendor, node_modules, dist, build, migrations, svg, snapshots | Matching files never reach the model |
| Include patterns | empty (all files) | A non-empty allowlist **narrows** the set |
| Minimum changed lines | 1 | Every text-changing file is eligible by default; a higher custom threshold skips smaller ordinary diffs, while sensitive and contract paths bypass it |
| Max diff lines per file | 1500 | A rendered diff over the cap is skipped entirely and flagged for manual review |
| Max files per run | 50 for both tiers | Sensitive and contract files first, then larger diffs; overflow is flagged for manual review. The Essential 25-file and Advanced 50-file values are billing increments, not per-run caps |
| Retry | — | A file that already produced a result is not sent again |

All of these except the file cap are [review settings or YAML](../configuration.md).

## Internal model selection

When per-file model selection is enabled, Areforge assigns each file an internal processing **tier**:

| Tier | When | Typical model |
|---|---|---|
| Strong | Path matches `sensitive_patterns` (auth, security, payment, billing, transaction) | opus-class |
| Cheap | Non-sensitive, and changed lines ≤ `trivial_max_changed_lines` (default 10) | haiku-class |
| Default | Everything else | sonnet-class |

Sensitive always wins over trivial. The concrete model IDs are instance settings. Customers do not select a model. The trivial-line ceiling remains available through advanced YAML/API configuration and is not shown in the standard App settings.

When selection is disabled, every file uses the default tier.

## What is recorded

For operational transparency, Areforge records input tokens, output tokens, and the model used for each reviewed file. Repository [insights](../app/insights.md) can roll those up:

- Tokens in / out
- Cost by model (from instance prices)
- Average tokens per MR
- Estimated engineering time saved and ROI, using the instance minutes-saved assumption and the organization (or personal-owner) **senior hourly rate**

If a model has no configured price, its tokens are left out of the total and the UI says so — the real cost is then higher than the figure shown.

## Internal cost analysis

These numbers are filled in from your own project: real provider usage, MR count, and your team’s hourly rate. Areforge does not invent them.

```text
AI Cost = MR Count × Average Tokens (post-filter) × Token Price
Engineering Saving = Review Hours Saved × Senior Hourly Rate
ROI = Engineering Saving ÷ AI Cost
```

The cost field is `total_cost_usd` over the selected range (or all time), not a calendar-month invoice.
