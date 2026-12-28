---
title: FAQ
---

# FAQ

## Does our code leave our network?

Areforge is hosted by us, so review requests are processed by the hosted service. Your GitLab can be self-managed, but that does not make Areforge self-hosted. See [Data governance](./security.md) for the current service boundary.

## If AI writes the code and already knows our conventions, what is this service for?

Conventions and file structure can be respected at write time. The author is still not an independent reviewer. Logic bugs, security issues, and project-specific business rules are not visible the moment the code is written. Teams are not uniform — some people use Claude Code, some Cursor or Copilot, some write by hand; a tool-independent review at CI is the layer that makes them consistent. Enterprise and banking customers also need **proof that a review happened**, not just good code.

## Does it replace human reviewers?

No, and it is not meant to. The goal is a first-pass layer before the MR reaches a human, so senior engineers spend their attention on architecture and business logic rather than repetitive mechanical work.

## Does it work with GitHub?

Yes. Areforge connects to GitHub, GitLab Cloud, and self-managed GitLab. The review service itself is hosted by Areforge.

## Is there Persian output?

Yes. Review language is set at organization or repository scope, or in YAML. English is the default; Persian output works.

## Do I need to choose a model or manage tokens?

No. Areforge manages model selection and execution behind the scenes. Customer credit usage is based on files that complete Review successfully; model-use details do not define your plan charge. Technical processing details are in [Review usage and processing details](./configuration/cost-and-models.md).

## What is different between Essential and Advanced?

Essential covers 25 successful files per increment, up to 3 advisory checks, and context from up to 5 linked repositories per Review. Advanced covers 50 files, up to 5 checks, and context from up to 10 linked repositories, and adds Change Impact.

## How are credits used?

Essential uses 1 credit per 25 successfully reviewed files; Advanced uses 3 credits per 50. Skipped and failed files do not count. Checks, linked-repository context, Change Impact, and eligible sequence diagrams do not use separate customer credits. Prepaid credit commitments fund usage separately from the tier. Public prices, commitment sizes, and self-service checkout are not published; pilot access and terms are arranged directly.

## Is Free or free access for public repositories active?

No. Free is shown as a future option and cannot be activated today. There is no active trial or public-repository access program in the MVP. Any future funded access program will keep its quota and cost budget separate from purchased credits.

## How long does setup take?

Register the repository, get its CI token and snippet, and add the job to your pipeline. Pilot access is currently arranged directly. [Quickstart](./getting-started.md).

## Is there an IDE extension or a CLI?

Not yet. Reviews run from CI on the merge request / pull request. Those surfaces are on the roadmap.

## Can a pull request turn the review down?

No. `.areforge.code-review.yaml` is read from the **base** branch. Custom guidance cannot override the reviewer’s hard principles.

## Are individual KPIs used for performance review?

No. Individual insights are formative and owner-only (plus the person themselves). They are not a ranking and they are not wired to pay. Team and organization dashboards stay at aggregate scope. See [Roles](./app/roles.md).
