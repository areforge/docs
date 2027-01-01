---
title: How a review works
---

# How a review works

A review starts when CI `POST`s the code-review endpoint. Everything after that is automatic.

## 1. CI sends the request

The pipeline posts the MR identifier, branches, and `head_sha` to `POST /api/v1/code-review` with the repository bearer token. It gets an immediate `202`. The work happens on the queue. Same head SHA again → `Already requested`; no second run.

Contract: [Connect CI](./ci.md).

## 2. Worthless files are dropped

Areforge fetches the diff from the git host with the **repository access token** (not the CI token), then partitions files:

- Deleted files
- Ignore-pattern matches (locks, minified, `vendor/`, `node_modules/`, `dist/`, `build/`, migrations, snaps, SVGs — plus anything you add)
- Include-pattern misses, when an allowlist is set
- Ordinary diffs below the minimum-lines threshold (default 1 changed line). Sensitive and contract paths also bypass a higher custom threshold.
- Files whose rendered diff is larger than the per-file cap (default 1500 lines)

Sensitive and contract paths are selected first, using built-in path rules and your effective `sensitive_patterns`. Both old and new paths are considered on renames. Within each priority group, larger diffs come first, with path order breaking ties. Excludes and size limits still apply. Files with no text changes are skipped. A rendered per-file diff over the 1,500-line cap is skipped entirely and flagged for manual review. The technical cap is 50 files for both tiers. Essential bills in increments of 25 successful files and Advanced in increments of 50. Sensitive files beyond capacity are explicitly flagged for manual review. Path rules are heuristics and can miss risks in ordinary-looking files.

## 3. Every file is an independent review

Each remaining file is its own job in one batch, running in parallel. A failure in one file does not stop the others.

The model sees only the changed hunks, plus the MR title and a short description. Output is constrained to a structured schema: line, severity, category, body. Empty findings are allowed — filler comments are forbidden.

Review processing and model selection are managed by the service. Customers choose the Review tier and its capabilities, not a model for each file. Technical processing details are in [Review usage and processing details](./configuration/cost-and-models.md).

## 4. Comments on the exact line, plus a risk score

Each finding is posted as an inline discussion on the changed line. If the host rejects the inline position, Areforge falls back to a general note on that file and line.

At the end, one summary note on the MR:

- Files reviewed and comments posted
- Advisory **PR Risk** 0–100, with the top reasons
- Skipped files (collapsed)
- Advisory pre-merge check results
- Change Impact, focused Security Review, and Database Review on Advanced when relevant to the MR
- Security Architecture and Blast Radius when the changed paths and available evidence support them
- A sequence diagram, only when several components actually interact

The same run is stored in the app: the diff, comments, checks, available impact details, and risk score.

## Usage and billing

The MVP has two active tiers: Essential (25 files per increment, up to 3 checks, and up to 5 linked repositories per Review) and Advanced (50 files per increment, up to 5 checks, up to 10 linked repositories, Change Impact, focused Security Review, and Database Review for relevant MR changes). Security Architecture and Blast Radius are included when relevant evidence is available. Reviews use prepaid credit commitments kept separate from the tier. Essential uses 1 credit per 25 successfully reviewed files; Advanced uses 3 credits per 50. Skipped files and failed reviews do not count. If only some files succeed, only those files count. Checks, linked context, Change Impact, database/security analyses, optional Security Gate status publication, and eligible sequence diagrams do not use separate customer credits. An eligible diagram or analysis may need an additional model call, which is included in Areforge's internal cost analysis. Public prices and commitment sizes are not published; pilot access is arranged directly.

## A second push on the same MR

A new `head_sha` creates a **new increment**. The first run reviews the full MR diff. After that, Areforge compares the new head with the latest completed review and sends only the changed diff since that review. If several pushes arrive while a review is running, their requests run in order; an outdated queued head is skipped before AI work or credit reservation.

Each successfully reviewed file in the increment is counted once. A file changed again in a later increment can count again because it has a new diff. A retry of the same head is different: saved file results are reused and are not sent to the model again. The same finding is not posted twice on that MR: comments carry a fingerprint, so a rephrased repeat is dropped.

## What you will not see

- Comments on formatting or style that a linter should catch
- Comments on unchanged lines
- A merge gate from PR Risk — the score is advisory
- A sequence diagram on a one-file or isolated change
