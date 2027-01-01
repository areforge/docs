---
title: GitHub
---

# Connect GitHub

GitHub is a first-class path alongside GitLab Cloud and self-managed GitLab. Areforge itself is hosted by Areforge.

## Register the repository

In the app: **Add repository** → GitHub.

| Field | Value |
|---|---|
| Repository identifier | `owner/repo` |
| Access token | A token that can read the repository and post review comments on pull requests |
| Stack profile | Optional. See [Stack profiles](../configuration/stack-profiles.md) |
| Ownership | Personal, or a team you already belong to |

On success, save the **CI token** (shown once) and paste the generated workflow under `.github/workflows/`. Full contract: [Connect CI](../ci.md).

## Access token

A classic personal access token with `repo` (private repositories) can read the code and post pull-request comments.

A fine-grained token for that repository needs at least:

- **Contents:** Read
- **Pull requests:** Read and write

Areforge stores the token encrypted and never returns it in JSON. If GitHub revokes it, replace it from [Credentials](./credentials.md).

## Actions secret

Store `AI_PLATFORM_TOKEN` as a repository (or organization) Actions secret. The generated snippet reads that name.

```yaml
name: AI Code Review
on:
  pull_request:
jobs:
  ai-code-review:
    runs-on: ubuntu-latest
    steps:
      - name: Request AI review
        env:
          AI_PLATFORM_TOKEN: ${{ secrets.AI_PLATFORM_TOKEN }}
        run: >
          curl -sS -X POST "https://areforge.example/api/v1/code-review"
          -H "Authorization: Bearer $AI_PLATFORM_TOKEN"
          -H "X-Repository-Id: owner/repo"
          -H "Content-Type: application/json"
          -d '{"merge_request_iid": ${{ github.event.pull_request.number }},
               "source_branch": "${{ github.head_ref }}",
               "target_branch": "${{ github.base_ref }}",
               "head_sha": "${{ github.event.pull_request.head.sha }}"}'
```

Use the snippet from the app, not this example. The generated GitHub snippet does not set `continue-on-error`; a failed `curl` fails that job.

**`head_sha` must be `github.event.pull_request.head.sha`.** On a `pull_request` event, `github.sha` is the throwaway merge commit, not the branch head. Areforge keys a run by that SHA; the wrong one either duplicates or never matches the comments.

## After the POST

Areforge fetches the pull request and the diff with the **access token**, reviews each file, and posts comments with that same token. The CI token only authorizes the `POST`.

## Optional Security Gate status

Areforge can publish the Security Gate result as a GitHub **commit status** on the exact commit reviewed by the MR/PR. This is separate from the CI workflow above: it does not create a GitHub Actions run or change branch protection.

In the repository's Review settings in Areforge, enable **Publish status in git provider**. Areforge uses the repository access token already stored for this repository and publishes the context `areforge/security-gate`. The token needs permission to write commit statuses. Run a test Review and confirm that the status is attached to the source commit.

To require the status before merge, a repository administrator must separately add `areforge/security-gate` to the required status checks for the target branch in branch protection or a ruleset. Areforge does not change these merge rules. See GitHub's [commit status API](https://docs.github.com/en/rest/commits/statuses) and [protected branches guide](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
