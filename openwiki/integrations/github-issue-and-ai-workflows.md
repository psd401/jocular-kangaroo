---
type: integration
title: GitHub Integrations and AI Workflows
description: How the app files GitHub issues from the UI (createGithubIssueAction) and how the repository's GitHub Actions workflows run Claude review and mentions, security scans, Dependabot auto-merge and the weekly OpenWiki rebuild.
tags: [github, github-actions, claude, dependabot, openwiki, security-scan, server-actions]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:09:59.692Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-13781be5db8178fdbc9f2f9b
    resource: repo://.github/workflows/claude.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-3f56f02102fa8ab13b62807d
    resource: repo://actions/create-github-issue-action.ts
  - id: openwiki-source-3beacaa9930bf81957a5b773
    resource: repo://components/layout/global-header.tsx
  - id: openwiki-source-ef8e28861e5fd42c923f3530
    resource: repo://infra/database/schema/005-initial-data.sql
  - id: openwiki-source-f95c8c0860d320891c9861d1
    resource: repo://lib/settings-manager.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:09:59.692Z" }
---

# GitHub Integrations and AI Workflows

This repository touches GitHub in two separate ways:

1. **Runtime integration.** The Next.js app has a "Submit Issue" bug button. It calls a server action that creates an issue through the GitHub REST API.
2. **Repository automation.** Five workflows in `.github/workflows/` handle AI code review, `@claude` mentions, security scanning, Dependabot auto-merge and the OpenWiki update. Four of them are thin callers of reusable workflows in the shared `PSD401/.github` repository. The exception is `claude.yml`, which runs `anthropics/claude-code-action` directly.

For the wider pipeline (build and deploy), see the CI/CD page at `/openwiki/operations/ci-cd.md`.

## In-app issue submission

### Flow

```mermaid
sequenceDiagram
  participant U as User (global header popover)
  participant A as createGithubIssueAction
  participant S as Settings.getGitHub
  participant G as GitHub REST API
  U->>U: Title + description + auto-collected debug metadata
  U->>A: { title, description }
  A->>S: read GITHUB_ISSUE_TOKEN
  S-->>A: token or null
  alt no token
    A-->>U: isSuccess false, "GitHub token not configured..."
  else token present
    A->>G: POST /repos/psd401/jocular-kangaroo/issues
    G-->>A: html_url or error
    A-->>U: ActionState with html_url or message
  end
```

- **UI entrypoint.** The bug-icon popover in `components/layout/global-header.tsx` holds the form. On submit it appends a "Debug Info" block to the user's description. The block lists page URL, user agent, platform, screen size, ISO timestamp, locale and referrer. It then calls `createGithubIssueAction({ title, description })`. On success it shows a "View on GitHub" link to `html_url` and clears the form. On failure it shows `res.message`.
- **Server action.** `actions/create-github-issue-action.ts` is a `"use server"` module that returns the project's `ActionState` shape (see [Server Actions and ActionState](../concepts/server-actions-and-action-state.md)). It first reads the token with `Settings.getGitHub()`. It then does a `fetch` `POST` to `https://api.github.com/repos/psd401/jocular-kangaroo/issues` with a Bearer token and the `application/vnd.github+json` accept header. The request body carries `title`, `body` and the fixed label `user-submitted`.
- **Fixed target.** The repository `psd401/jocular-kangaroo` is hardcoded in the action. Pointing issues somewhere else requires a code change, not a setting.

### Token and configuration

`Settings.getGitHub()` returns `getSetting('GITHUB_ISSUE_TOKEN')`. `getSetting` checks a 5-minute in-memory cache, then the database settings table, then falls back to `process.env.GITHUB_ISSUE_TOKEN`. See [Settings and Configuration](../concepts/settings-and-configuration.md). The key is seeded as an empty secret in the `external_services` category (`infra/database/schema/005-initial-data.sql`) and is editable in the admin settings UI. Because of the cache, a newly saved token can take up to five minutes to reach other server instances unless the cache is revalidated. The token must be a GitHub personal access token that can create issues in the target repository.

### Failure semantics

| Condition | Result |
| --- | --- |
| No token configured | `isSuccess: false` with a message pointing to `GITHUB_ISSUE_TOKEN` in the admin panel. No request is made. |
| GitHub returns non-2xx | `isSuccess: false`. The message is GitHub's JSON `message`, or "Failed to create GitHub issue" if the body is not JSON. |
| Network or other exception | `isSuccess: false`, "Unexpected error creating GitHub issue", with the raw `error` attached. |

The action does not log failures and does not check the caller's role. Any user who can see the header button can submit.

## GitHub Actions workflows

All reusable workflow references are pinned to full commit SHAs with a version comment (for example `# v1.22.4`). Third-party actions are pinned the same way. Dependabot's `github-actions` ecosystem entry in `.github/dependabot.yml` keeps these pins current. That entry applies a 7-day default cooldown to new action versions, but excludes `PSD401/.github/*`, so the org's own reusable workflows are not held back by the cooldown.

| Workflow | Triggers | What it does |
| --- | --- | --- |
| `claude-review.yml` | `pull_request`: opened, synchronize, ready_for_review, reopened | Calls `reusable-claude-review.yml` for an AI review of the PR. |
| `claude.yml` | `issue_comment`, `pull_request_review_comment`, `pull_request_review`, `issues` (opened, assigned) | Runs Claude Code when `@claude` is mentioned. |
| `security-scan.yml` | `pull_request`, push to `main`, Monday 09:00 UTC cron, manual | Calls `reusable-security-scan.yml`. |
| `dependabot-auto-merge.yml` | `pull_request` | Enables auto-merge on qualifying Dependabot PRs. |
| `openwiki.yml` | Manual, Monday 08:00 UTC cron | Calls `reusable-openwiki.yml` to rebuild this wiki. |

### Claude review (`claude-review.yml`)

- The `claude-review` job is skipped when `github.actor == 'dependabot[bot]'`. Dependabot-triggered callers cannot grant `id-token: write` to a reusable workflow, which would fail with `startup_failure`. The reusable also guards itself, and the comments say both guards are needed.
- Permissions are `contents: read`, `pull-requests: read`, `issues: read` and `id-token: write`. The caller must grant these because the organization default token is read-only and a reusable cannot elevate.
- Only the secret `BEDROCK_API_KEY` is passed in, so the review model runs through AWS Bedrock.
- A second job, `claude-review-dependabot`, has the same `name: claude-review`. It runs only for Dependabot and calls `reusable-claude-review-skip.yml`, a no-op. Production repositories require a `claude-review / claude-review` status check. A skipped job would report only `claude-review`, so Dependabot PRs would never satisfy the requirement without this job. It uses `permissions: {}`.

### `@claude` mentions (`claude.yml`)

- The job runs only when the text of the triggering event contains `@claude`. That means a comment body, a review body, or an issue title or body.
- It checks out with `persist-credentials: false` and `fetch-depth: 1`. It then runs `anthropics/claude-code-action` with `claude_code_oauth_token` from `secrets.CLAUDE_CODE_OAUTH_TOKEN`. This differs from the review workflow, which uses Bedrock.
- Job permissions are `contents: read`, `pull-requests: read`, `issues: read`, `id-token: write` and `actions: read`. `actions: read` lets Claude read CI results on PRs. The `prompt` and `claude_args` inputs are commented-out examples. By default Claude follows the instructions in the mentioning comment.

### Security scan (`security-scan.yml`)

The workflow sets top-level and job-level `permissions: contents: read` and delegates everything to `reusable-security-scan.yml`. The scan covers pull requests, pushes to `main`, a weekly scheduled run and manual dispatch. The scan tooling lives in the shared repository, not here.

### Dependabot auto-merge (`dependabot-auto-merge.yml`)

- The job runs only if `pull_request.user.login` is `dependabot[bot]`. Workflow-level permissions are empty. The job gets `contents: write` and `pull-requests: write`.
- The header comment states the policy. Auto-merge is enabled only when every update in the PR is a patch to a development dependency, or a patch or minor bump of the shared `PSD401/.github` workflows. This follows `standards/04-security.md` rule 4. GitHub merges the PR once the required checks pass. Everything else waits for a person.
- Inputs are `merge_method: squash` and `psd_reusable_pins: true`. The merge method must be one the repository allows.
- `.github/dependabot.yml` shapes the PRs this policy sees. It runs weekly on Monday at 10:00 America/Los_Angeles for three ecosystems:
  - `bun` at `/`, with all minor and patch updates grouped.
  - `bun` at `/infra`, with the AWS CDK packages (`aws-cdk*`, `@aws-cdk/*`, `constructs`) grouped separately from other minor and patch updates.
  - `github-actions` at `/`, weekly on Monday, with a 7-day default cooldown. The cooldown `exclude` pattern `PSD401/.github/*` covers the shared reusable workflows, which Dependabot names `PSD401/.github/.github/workflows/<file>.yml`. The pattern is case-sensitive, so it is written with the same owner casing as the `uses:` lines. Bumps to those reusables, which are the ones this policy can auto-merge, are therefore not delayed by the cooldown. Other actions wait out the 7 days.

### OpenWiki update (`openwiki.yml`)

- It runs on `workflow_dispatch` and a weekly cron (`0 8 * * 1`). There is deliberately no push trigger. Since reusable v1.2.1, push runs are skipped unless the caller passes `run_on_push: true`, so the Monday run is the regular rebuild.
- The caller grants only `contents: read` and `pull-requests: read`. The reusable uses `GITHUB_TOKEN` read-only. Writes go through the `psd-automation` GitHub App, authenticated with `PSD_AUTOMATION_APP_PRIVATE_KEY`. The model credential is `BEDROCK_API_KEY`. `base_branch` is `main`.

## Operating notes

- **Secrets used.** Workflows use these repository secrets: `BEDROCK_API_KEY` (review and OpenWiki), `CLAUDE_CODE_OAUTH_TOKEN` (mentions) and `PSD_AUTOMATION_APP_PRIVATE_KEY` (OpenWiki). The in-app issue feature uses the `GITHUB_ISSUE_TOKEN` setting instead. It is not a GitHub Actions secret.
- **Changing behavior.** Most behavior (review prompts, scan tools, merge rules, wiki generation) lives in `PSD401/.github`. To change it, bump the pinned SHA in the caller. Editing the caller only changes triggers, permissions and inputs.
- **Required check name.** Keep the `claude-review` job names aligned between the two jobs in `claude-review.yml`. Branch protection depends on that name.
- **No automated tests** cover these workflows or the issue action. Verify changes by running the workflow on a PR or with `workflow_dispatch`, and by submitting a test issue from the header.
