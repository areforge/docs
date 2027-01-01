---
title: GitLab
---

# Connect GitLab

GitLab is a first-class path, including self-hosted GitLab.

## Register the repository

In the app: **Add repository** → GitLab.

| Field | Value |
|---|---|
| Repository identifier | Numeric project ID, or the full path such as `group/repo` |
| Access token | A token that can read the project and post notes / discussions on merge requests |
| Server address | Optional. Set this for self-hosted GitLab (`https://gitlab.example.com`). Leave empty for gitlab.com |
| Stack profile | Optional. See [Stack profiles](../configuration/stack-profiles.md) |
| Ownership | Personal, or a team you already belong to |

On success, save the **CI token** (shown once) and paste the generated job into `.gitlab-ci.yml`. Full contract: [Connect CI](../ci.md).

## Access token

Use a **project access token** or a personal access token with enough scope to:

- Read the repository and merge-request diffs
- List discussions on the merge request
- Post inline discussions and notes

On GitLab, the `api` scope covers that. Restrict the token to this project when you can. Areforge stores it encrypted and never returns it in JSON.

If the token is revoked at GitLab, reviews stop. Replace it from the repository’s [Credentials](./credentials.md) screen; you do not recreate the repository.

## CI variable

Define `AI_PLATFORM_TOKEN` as a **masked** CI/CD variable on that project (protected if your host supports it). The generated snippet reads that name.

```yaml
ai-code-review:
  stage: review
  image: curlimages/curl:latest
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
  script:
    - >
      curl -sS -X POST "https://areforge.example/api/v1/code-review"
      -H "Authorization: Bearer $AI_PLATFORM_TOKEN"
      -H "X-Repository-Id: group/repo"
      -H "Content-Type: application/json"
      -d '{"merge_request_iid": '"$CI_MERGE_REQUEST_IID"',
           "source_branch": "'"$CI_MERGE_REQUEST_SOURCE_BRANCH_NAME"'",
           "target_branch": "'"$CI_MERGE_REQUEST_TARGET_BRANCH_NAME"'",
           "head_sha": "'"$CI_COMMIT_SHA"'"}'
  allow_failure: true
```

Use the snippet from the app, not this example: the URL and `X-Repository-Id` must be the ones issued for **this** repository. `allow_failure: true` so a review outage does not fail the pipeline.

## After the POST

Areforge fetches the MR, the diff, and existing discussions with the **access token**, reviews each file, and posts comments with that same token. The CI token only authorizes the `POST`.

## Optional Security Gate status

The Security Gate can publish the result for the reviewed commit to a GitLab **External Status Check**. This is a separate, optional setup from the CI job above. It does not create or modify a pipeline, and Areforge does not enable merge enforcement for you.

GitLab External Status Checks require the **Ultimate** tier and are configured per project. In the GitLab project, open **Settings → Merge requests → Status checks → Add status check**. This setup belongs in Status checks; do not add the URL under the general **Webhooks** settings.

1. In the repository's Review settings in Areforge, find the GitLab Security Gate section and copy its **Callback URL**.
2. Choose a random HMAC secret of at least 32 characters. Keep it available while configuring both services.
3. In GitLab, create a status check such as `Areforge Security Gate`. Paste the Areforge Callback URL into **API to check**, enter the same secret under **HMAC shared secret**, and choose the target branches. Use HTTPS for a deployed service.
4. Save the status check. GitLab does not show the shared secret again. Retrieve the generated check ID from `GET /projects/:id/external_status_checks` and enter the ID and same secret in Areforge. For example:

   ```bash
   curl --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
     "$GITLAB_URL/api/v4/projects/$GITLAB_PROJECT_ID/external_status_checks"
   ```

5. Save the Areforge settings and enable **Publish status in git provider**. First verify the result on a test MR before making the check required.

GitLab sends merge-request event data to the Callback URL, signed with HMAC. Areforge verifies the signature and matches the project, check ID, MR, and head SHA. When the Security Gate snapshot for that exact commit is ready, Areforge publishes `pending`, `passed`, or `failed` back through GitLab's external status-check response API. GitLab's event payload can include confidential merge-request data, so make sure this service boundary is approved for the project.

The Callback URL must be reachable **from the GitLab server**, not just from a developer's browser. A local URL such as `http://localhost:8000/...` will not work with GitLab.com or a GitLab server on another host. For self-managed GitLab behind a VPN, provide a network route or HTTPS ingress from the GitLab server to Areforge. The repository access token already stored in Areforge must be able to publish status-check responses; GitLab requires a user with Developer, Maintainer, or Owner access for that operation.

Status checks apply to new merge requests and are not retroactive. To block merges on the result, a GitLab project administrator must separately enable **Status checks must succeed** in **Settings → Merge requests**. A status check left pending for more than two minutes fails. See GitLab's [External status checks guide](https://docs.gitlab.com/user/project/merge_requests/status_checks/) and [External Status Checks API](https://docs.gitlab.com/api/status_checks/).
