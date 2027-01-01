---
slug: /
title: Introduction
---

# Areforge

Areforge is a **hosted code-review service** for GitLab and GitHub. It connects to GitLab Cloud, self-managed GitLab, and GitHub. On a merge-request or pull-request update it reviews changed files, posts **inline findings on changed lines**, adds an **advisory PR Risk summary and pre-merge checks**, and records the run in the app. Advanced also includes **Change Impact**, focused **Security Review**, **Database Review** for relevant changes, and Security Architecture / Blast Radius when the changed paths provide useful evidence.

Areforge itself is hosted by us. A self-managed GitLab keeps the Git host in your environment, while review requests are processed by the hosted Areforge service.

## How to use this documentation

The docs are grouped the way you actually work with Areforge:

- **Get started** — what the product does, a first review in a few minutes, and the path from CI `POST` to a comment on the line
- **Connect** — GitLab and GitHub tokens, the generated CI snippet, and how to rotate credentials
- **Reviews** — findings, PR Risk, pre-merge checks, Change Impact, sequence diagrams, and the repository system map
- **Configure** — dashboard settings, `.areforge.code-review.yaml`, and stack profiles
- **The app** — Home, organizations and teams, members, review history, insights, objectives, roles, and your account
- **Reference** — data governance, troubleshooting, FAQ

If you are new, start with [Quickstart](./getting-started.md). If the pipeline is already posting, jump to [How a review works](./how-a-review-works.md).

## What a review does today

- One job per file, in parallel. A failure in one file does not stop the others.
- Structured comments: line, severity, category, body — posted on the changed line.
- An advisory **PR Risk** score 0–100 on the MR summary, with the reasons that produced it. It is not a merge gate.
- Memory: if the same finding was reported on an earlier MR, a “said this before” note is attached. The finding still posts.
- When several components actually interact, a Mermaid **sequence diagram** is posted on that MR. Those diagrams merge over time into a **repository system map** in the app.
- Review history keeps the diff, findings, and results available in the app.

## What is already in the app

Home, repository reviews (with the stored diff and comments), KPIs and cost, the system map, and objectives (OKR) attached to those metrics. Reporting is at repository, team, and organization scope. Organizations, teams, invitations, and roles are live.

## Access and billing in the MVP

The MVP has two active Code Review tiers. **Essential** covers 25 successful files per increment, up to 3 advisory pre-merge checks, and context from up to 5 linked repositories per Review. **Advanced** covers 50 successful files per increment, up to 5 checks, context from up to 10 linked repositories, Change Impact, focused Security Review, and Database Review for relevant MR changes. Security Architecture and Blast Radius run when relevant evidence is available. Individual and organization accounts are billing ownership scopes; a billing account's tier controls capabilities and limits.

Usage is funded by prepaid credit commitments kept separate from the tier. Essential uses 1 credit per 25 successfully reviewed files; Advanced uses 3 credits per 50. Skipped and failed files do not count. The current technical cap is 50 files per Review, so a 50-file Review uses 2 credits on Essential. Checks, linked-repository context, Change Impact, database/security analyses, optional Security Gate status publication, and eligible sequence diagrams use no separate customer credits. Deep Scan is not an active repository-wide scan; the current App page is only a read-only preview.

Public prices and commitment sizes are not published, and self-service checkout is not open; pilot access and terms are arranged directly. Free is shown as a future option but is inactive. There is no active trial or public-repository offer. Future funded programs may grant limited access separately from purchased credits.

## Still on the roadmap

An IDE extension, a CLI, built-in SAST, and auto-fix. Invoice terms and a public purchase catalog will be announced when the pilot and market pricing work are complete.

## Next

- [Quickstart](./getting-started.md) — register a repository and see the first review
- [How a review works](./how-a-review-works.md) — from `POST` to comments
- [Connect CI](./ci.md) — the job, headers, and payload
- [Review configuration](./configuration.md) — `.areforge.code-review.yaml` and settings
