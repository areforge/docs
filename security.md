---
title: Data governance
---

# Data governance

This page describes the service boundary for teams connecting GitLab Cloud, self-managed GitLab, or GitHub to hosted Areforge.

## Where review requests are processed

Areforge itself is hosted by Areforge. A self-managed GitLab keeps the Git host in your environment, but review requests and the data needed to produce review results are processed by the hosted Areforge service. Do not treat connecting self-managed GitLab as deploying Areforge inside your network.

## Tokens

| Secret | Storage | Shown again? |
|---|---|---|
| Git-host access token | Encrypted at rest, stripped from every JSON response | Never |
| CI token | Hashed at rest | Only at create or rotation, once |

Each CI token is scoped to exactly one repository. Rotation is on the [Credentials](./setup/credentials.md) screen.

## The reviewer cannot be tool-injected

The code-review agent has **no tools** and is limited to a **single step**. Even if a diff or MR description carries a malicious instruction, the model can only return structured JSON findings. Custom guidance cannot override the hard principles (for example by asking it to ignore a real security issue).

YAML is read from the **base** branch, so a pull request cannot weaken its own review.

## Rate limit

The model-call limit is shared across workers. The file cap follows the selected plan: 25 files per increment for Essential and 50 for Advanced, with a current service maximum of 50 files in one Review.

## Review security and database changes

Advanced includes a focused Security Review of risks introduced by the current MR and Database Review when eligible changed files are database-related. These analyses use the Review's changed files; they are not a repository-wide security audit. Database migration paths are excluded by default, so the current Database Review does not analyze those files. Security Architecture and Security Blast Radius add same-repository, same-commit context when the diff gives them a relevant signal. Findings must stay tied to evidence in the reviewed change. If context or evidence is incomplete, Areforge shows a partial, unavailable, or unknown result instead of treating the change as clear.

The optional Security Gate evaluates the saved security results against a repository severity threshold. It can publish a status for the reviewed commit to GitHub or to a GitLab External Status Check after provider-specific setup. GitLab sends merge-request event data, which can include confidential MR data, to the configured callback URL. Publication is separate from enforcement: Areforge does not change branch protection, GitLab merge-request settings, or CI pipeline rules. See the setup guides for [GitHub](./setup/github.md#optional-security-gate-status) and [GitLab](./setup/gitlab.md#optional-security-gate-status).

The current Deep Scan page is only a read-only preflight preview of a repository reference, resolved SHA, file count, and coverage state. It does not analyze code or infrastructure, produce findings, estimate or reserve usage, or run a scan. Do not treat a `ready` preview as a security assessment or as evidence that the repository has no vulnerabilities. A separately metered repository-wide Deep Scan is not available yet.

## Audit trail

Every request, file run, and comment is recorded by the service. The app review page presents the stored diff plus the comments that were posted — proof that the review happened, not only better code.

## Access control

See [Roles](./app/roles.md). Individual developer insights are owner-only and formative. They are not a ranking and they are not wired to pay.

## What is not here yet

Public prices and credit commitment sizes, self-service checkout, invoice terms, step-up OTP for credential rotation, and an audit log UI for membership changes are not finalized. The MVP has Essential and Advanced Code Review tiers, funded by prepaid credit commitments kept separate from the tier. Essential uses 1 credit per 25 successful files; Advanced uses 3 per 50. Skipped and failed files do not count. Advanced database/security analyses and optional Security Gate status publication use no separate customer credits. There is no active Free, trial, or public-repository access program. Any future funded access program will keep its quota and cost budget separate from purchased credits. Pilot access and commercial terms are arranged directly.
