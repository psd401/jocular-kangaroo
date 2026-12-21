---
type: operations guide
title: CI/CD and Git Flow
description: How pull requests are validated and merged in this repository - GitHub Actions pipelines (CI, PSD CI, Security Scan with gitleaks, Dependabot auto-merge, Claude review), the main-targeted PR branch policy (dev is stale and not a PR target), the PR template and Dependabot configuration.
tags: [ci-cd, github-actions, git-flow, security-scan, gitleaks, dependabot, pull-requests]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:09:59.692Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-1e075575622e1a77a3dc46e6
    resource: repo://.github/pull_request_template.md
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-b2a5d2c3a1de1c425c34e169
    resource: repo://.gitleaksignore
  - id: openwiki-source-a2371d6362e5db4bc834ad03
    resource: repo://CLAUDE.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-7f4275ed0671c1a0d5f920da
    resource: repo://infra/test/ci-cdk.context.json
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:09:59.692Z" }
---

# CI/CD and Git Flow

All automation lives under `.github/`. Everything is **pull-request driven**: the repo-local `CI` workflow deliberately has no `push` trigger, and most other workflows delegate to reusable workflows in the org repo `PSD401/.github`, pinned by commit SHA. The quality rules these pipelines enforce are described in [Conventions and Quality Gates](./conventions-and-quality-gates.md); the `@claude` mention workflow (`claude.yml`) and the in-app GitHub issue feature are covered in [GitHub Issue and AI Workflows](../integrations/github-issue-and-ai-workflows.md). The weekly OpenWiki rebuild (`openwiki.yml`) is summarized in its own section below.

## Branch policy

- PRs target `main`. `dev` is stale (last commit 2025-09-26) and is not a PR target (`CLAUDE.md`, Critical Rules item 4, "Git Flow": "PRs target `main`. The `dev` branch is stale (last commit 2025-09-26) and is not a PR target.").
- `ci.yml` still lists `dev` in its `pull_request` branch filter alongside `main`, so PRs whose base is `dev` are still validated. That filter is a trigger only; it does not make `dev` a PR target.
- `CONTRIBUTING.md` requires that every PR passes CI, gets approval from at least one other contributor, uses the PR template, describes what/why, and references related issues.
- `bun` is the only package manager; `bun.lock` is committed and CI installs with `--frozen-lockfile`, so a PR that changes dependencies without updating the lockfile fails. The one exception is `infra/database/lambda/`, which keeps npm because CDK bundles that Lambda with npm.

## Workflow map

```mermaid
flowchart LR
  PR[Pull request to main] --> CI[ci.yml: CI, also triggers on PRs to dev]
  PR --> PSD[psd-ci.yml: PSD CI]
  PR --> SEC[security-scan.yml]
  PR --> REV[claude-review.yml]
  PR -->|dependabot only| AM[dependabot-auto-merge.yml]
  Main[push to main] --> SEC
  Cron9[Mon 09:00 UTC cron / manual] --> SEC
  Cron8[Mon 08:00 UTC cron / manual] --> OW[openwiki.yml: OpenWiki Update]
  CI --> T[test job: lint, typecheck, jest]
  CI --> C[cdk-validate job: build, synth, diff]
```

### `ci.yml` - CI

Triggered on `pull_request` for branches `main` and `dev`. A `concurrency` group of workflow + ref with `cancel-in-progress: true` cancels superseded runs. The header comment records that there is intentionally no push trigger, since a PR run already tests the merge result (an org standard, to save Actions minutes). Both jobs use `contents: read`, `persist-credentials: false`, SHA-pinned actions, Node 20.x and Bun 1.4.5.

Two jobs:

1. **Test, Lint, and Type Check** - `bun install --frozen-lockfile`, then `bun run lint`, `bun run typecheck`, `bun run test` (with `CI=true`). Node stays installed because `next`, `jest` and `tsc` run via Node shebangs.
2. **Validate CDK Infrastructure** - installs root and `infra/` dependencies, runs `bun run build` in `infra/`, then a synth step runs `cdk synth --context baseDomain=example.com --context ci=true` with dummy `CDK_DEFAULT_ACCOUNT`/`CDK_DEFAULT_REGION` values (synthesis only, never deployment). The synth step and the diff step each begin with the same fixture-copy: `infra/test/ci-cdk.context.json` is copied to `infra/cdk.context.json`. That fixture holds the cached availability zones for the dummy account, so CI makes no live context lookup. `infra/cdk.context.json` itself is git-ignored (`.gitignore`), because CDK's lookup keys embed the real account id; a real deploy regenerates it locally. Node/npm remain installed because the `DbInitLambda` asset is bundled with npm.

The final **CDK Diff** step runs `cdk diff` with the same context and dummy values. It pipes the output through `tee` into `$GITHUB_STEP_SUMMARY` under "Infrastructure Changes", and the command ends with `|| true`. The diff is therefore informational only: a failing diff cannot fail the job, and only the build and synth steps gate it.

Notably, CI does **not** run `next build`. `CONTRIBUTING.md` says PRs must pass "lint, build, and tests", but the workflow gates only on lint, typecheck, tests and CDK synth.

### `psd-ci.yml` - PSD CI

Runs on every `pull_request` (any base branch) with `contents: read` and calls the org reusable `reusable-psd-ci.yml` (pinned to v1.22.4). It passes `build-command: ""`, which skips the reusable's build step; the comment explains that `ci.yml` already covers lint/typecheck/jest and `next build` is not yet proven on a secret-less runner.

### `security-scan.yml` - Security Scan

Calls the org `reusable-security-scan.yml` (v1.22.4, secret scanning with gitleaks among its checks) with read-only permissions. Triggers: every `pull_request`, `push` to `main`, a weekly cron (`0 9 * * 1`, Mondays 09:00 UTC) and `workflow_dispatch`. The scheduled run catches newly disclosed issues in unchanged code.

**Gitleaks baseline (`.gitleaksignore`)**: lists reviewed historical findings, one fingerprint per line (`commit:file:rule:line`). It currently contains a single false positive on its last line - a Secrets Manager ARN example in `docs/DEPLOYMENT.md` flagged as `generic-api-key`. The file states that new findings are not covered: anything not listed still fails the scan. To suppress a genuine false positive, add its fingerprint with a justification comment; do not add real secrets - rotate them instead.

### `claude-review.yml` and `dependabot-auto-merge.yml`

- **Claude Review** runs on PR `opened`, `synchronize`, `ready_for_review`, `reopened` via the org reusable, using the `BEDROCK_API_KEY` secret and `id-token: write`. Dependabot PRs cannot be granted `id-token: write`, so for them a second job named `claude-review` calls a no-op reusable; this keeps the required `claude-review / claude-review` status check passing.
- **Dependabot auto-merge** runs only when the PR author is `dependabot[bot]`. Per the header comment, it enables auto-merge (method `squash`) for PRs whose updates are all patch bumps of dev dependencies, or patch/minor bumps of the shared `PSD401/.github` workflows; GitHub then merges once required checks pass. Every other PR waits for a person.

### `openwiki.yml` - OpenWiki Update

Runs on `workflow_dispatch` and on a weekly cron (`0 8 * * 1`, Mondays 08:00 UTC). It has no `push` trigger; the org reusable skips push runs unless the caller opts in, so the Monday run is the regular rebuild. The job calls the org `reusable-openwiki.yml` (pinned to v1.22.4) with `base_branch: main` and passes `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY`. The caller grants only `contents: read` and `pull-requests: read`: the reusable reads with `GITHUB_TOKEN`, and its writes go through the `psd-automation` GitHub App. The weekly run is therefore the mechanism that keeps this wiki current with `main`.

## Dependabot (`.github/dependabot.yml`)

Weekly updates on Mondays (10:00 America/Los_Angeles for the bun ecosystems):

| Ecosystem | Directory | PR limit | Grouping |
|---|---|---|---|
| `bun` | `/` | 10 | one `minor-and-patch` group for all deps |
| `bun` | `/infra` | 5 | `aws-cdk` group (`aws-cdk*`, `@aws-cdk/*`, `constructs`) plus a `minor-and-patch` group for the rest |
| `github-actions` | `/` | 5 | ungrouped; 7-day default cooldown; excludes `PSD401/.github/*` from the cooldown |

The `github-actions` entry sets a 7-day default cooldown for third-party actions. Its `exclude` list skips the cooldown for the org's own `PSD401/.github` reusable workflows, so a bump to those workflows opens a PR as soon as the release is out. The file's comment notes that Dependabot names each one `PSD401/.github/.github/workflows/<file>.yml` and matches the pattern case-sensitively, which is why the exclusion is written with the owner exactly as the `uses:` lines write it. Any change to the case of `PSD401` or the `.github` path would stop the exclusion from matching.

Major updates are not grouped, so they arrive as individual PRs and require human review. Security updates are created immediately regardless of the schedule.

## Pull request template

`.github/pull_request_template.md` has a Description, a checklist and a Related Issues section. The checklist mirrors the conventions in `CONTRIBUTING.md`: no `console.*` in production/shared code (server logging via Winston `@/lib/logger`, never imported in client components/hooks); lint and tests pass; project type conventions followed; no unjustified `as any`; snake_case DB fields; strict-mode errors resolved; env vars handled securely with `.env.example` updated; docs updated; code reviewed; and the app builds without module errors (e.g. `fs` in the browser). Since CI does not build, that last item is a manual check.

## Before opening a PR

1. `bun run lint`, `bun run typecheck`, `bun run test` (the same three gates as CI).
2. If `infra/` changed, `cd infra && bun run build` and a `cdk synth` with the CI context flags.
3. Branch from and open the PR against `main`; fill in the template.
4. Update `.env.example`, `CLAUDE.md` and docs when behavior or architecture changes.

## Security policy

`SECURITY.md` is still largely the GitHub template: it lists supported versions (5.1.x and 4.0.x marked supported) and a "Reporting a Vulnerability" section containing only placeholder guidance, with no concrete reporting channel. Treat it as incomplete.
