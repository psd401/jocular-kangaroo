---
type: operations guide
title: Deployment and Environments
description: How Jocular Kangaroo is deployed to dev and prod on AWS - CDK stacks, the Amplify WEB_COMPUTE build (amplify.yml), the environment variables the runtime needs, Cognito callback/logout alignment with AUTH_URL, the /api/ping, /api/health and /api/db/test-connection probes, and a troubleshooting runbook. Also flags where the docs/ guides have drifted from the code.
tags: [deployment, aws-amplify, aws-cdk, environment-variables, cognito, health-check, runbook, operations]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:11:50.794Z
sources:
  - id: openwiki-source-d55eb2763e4ba4f3ecabe28d
    resource: repo://__tests__/middleware-auth.test.ts
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-b2a5d2c3a1de1c425c34e169
    resource: repo://.gitleaksignore
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-81c481409b76c9f5d278397c
    resource: repo://app/api/auth/federated-signout/route.ts
  - id: openwiki-source-1678ab35cb12515d351ef8c1
    resource: repo://app/api/db/test-connection/route.ts
  - id: openwiki-source-cb8dbb28d49f672186ae4f68
    resource: repo://app/api/health/route.ts
  - id: openwiki-source-1a763d5d7cd8417037d1fb2b
    resource: repo://app/api/ping/route.ts
  - id: openwiki-source-f1b1f400cd530c11899cffa3
    resource: repo://auth.ts
  - id: openwiki-source-1f2994ce2c818471371d726c
    resource: repo://docs/DEPLOYMENT.md
  - id: openwiki-source-cc9e80c5ad880342a0d4489e
    resource: repo://docs/ENVIRONMENT_VARIABLES.md
  - id: openwiki-source-6bc2151545d655c162bbbe16
    resource: repo://docs/JOCKULAR_DEPLOYMENT.md
  - id: openwiki-source-67809c57c7abcab768f6a330
    resource: repo://infra/bin/infra.ts
  - id: openwiki-source-bc200f84daee9756cd4829df
    resource: repo://infra/lib/auth-stack.ts
  - id: openwiki-source-64c01987a2506e27af756285
    resource: repo://infra/lib/database-stack.ts
  - id: openwiki-source-443c7e390095ef6eae3b13e2
    resource: repo://infra/lib/frontend-stack.ts
  - id: openwiki-source-862443b88cee5adeb9e4ba55
    resource: repo://infra/README.md
  - id: openwiki-source-634ab3028e7034b380a8cdde
    resource: repo://lib/db/data-api-adapter.ts
  - id: openwiki-source-7b0442ccd9c611c800a20e5b
    resource: repo://lib/db/drizzle-client.ts
  - id: openwiki-source-c477884f980cd47ee5222c18
    resource: repo://lib/env-validation.ts
  - id: openwiki-source-9166d99273c429f447e8e564
    resource: repo://middleware.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:11:50.794Z" }
---

# Deployment and Environments

The app is a Next.js build (`output: 'standalone'` in `next.config.mjs`, "required for AWS Amplify hosting") hosted by AWS Amplify on the `WEB_COMPUTE` (SSR) platform. Everything it depends on (Aurora, Cognito, S3, the Amplify app itself) is created by the CDK app in `infra/`. There are two environments, `dev` and `prod`, expressed as separate stack sets that share an AWS account and region. The stack internals are in [Infrastructure (AWS CDK)](../architecture/infrastructure-cdk.md). This page covers the operational workflow around them. Configuration stored in the database rather than in the environment is in [Settings and Configuration](../concepts/settings-and-configuration.md), and the PR pipeline is in [CI/CD and Git Flow](./ci-cd.md).

## Deployment model at a glance

```mermaid
flowchart TD
  A["cdk deploy: Database, Auth, Storage stacks"] --> B["Read stack outputs"]
  B --> C["cdk deploy Frontend stack with baseDomain context"]
  C --> D["Connect GitHub repo and domain in Amplify console"]
  D --> E["Set env vars in Amplify console"]
  E --> F["Amplify build runs amplify.yml or buildSpec"]
  F --> G["Verify with /api/ping and /api/health"]
```

Caption: the end-to-end order of a fresh environment. Several steps are manual because CDK does not link stack outputs to the Amplify app.

1. **Deploy backing stacks.** `JocularKangaroo-DatabaseStack-<Dev|Prod>`, `-AuthStack-` and `-StorageStack-` are created from `infra/` with `bun run cdk deploy <stack>`. The Auth stack needs the `GoogleClientId` CloudFormation parameter (`--parameters GoogleClientId=...`). It also needs a pre-existing Secrets Manager secret `jocular-kangaroo-<env>-google-oauth` with a JSON `clientSecret` field. Database creation takes 10-15 minutes because of Aurora Serverless provisioning.
2. **Deploy the Frontend stack.** `infra/bin/infra.ts` instantiates the frontend stacks only when the `baseDomain` CDK context value is present. When it is, both `JocularKangaroo-FrontendStack-Dev` and `JocularKangaroo-FrontendStack-Prod` are declared, and each is deployed on its own, for example `cdk deploy JocularKangaroo-FrontendStack-Dev --context baseDomain=example.com`. Each creates the Amplify app `jocular-kangaroo-<env>`, a runtime SSR compute role, a service role and a WAF web ACL.
3. **Manual Amplify steps.** The GitHub repository connection (GitHub App) and the custom domain are done in the Amplify console, not in CDK. The WAF ACL is created but not associated with the CloudFront distribution. Its ARN is exported as `WAFArn` for manual association.
4. **Set environment variables** in the Amplify console from the Auth and Database stack outputs (see below), then redeploy. The `EnvironmentVariablesInstructions` stack output prints the list.
5. **Build and release.** Amplify builds from the connected branch. Pushing to the branch triggers a build, and rollback is a redeploy of a previous build in the Amplify console.

A first-time account/region needs `cdk bootstrap`. The prod Aurora cluster has deletion protection and `RETAIN`, and the prod Cognito user pool also uses `RETAIN`. Dev uses `DESTROY` for both, so `cdk destroy` of dev removes its data. See the stack page for the dev/prod differences (capacity, backups, security group exposure).

`infra/cdk.context.json` is untracked and listed in `.gitignore`. CDK writes it locally during a deploy, because context lookups key on the real AWS account id. Do not commit it, and do not copy account-specific values from it into docs or config. CI uses its own context file (`infra/test/ci-cdk.context.json`, per the `.gitignore` comment), so a local deploy always starts from a fresh local context.

## Amplify build (`amplify.yml`)

The repository-root `amplify.yml` defines one frontend app with these phases:

- **preBuild:** `nvm use 20`, then `npm install -g bun@1.4.5` (the Amplify image has Node and npm but not bun, and the pinned version matches CI), then `bun install --frozen-lockfile`. It also prints debug output and checks that key `components/ui/*.tsx` files exist. Those checks only log and never fail the build.
- **build:** creates `.env`, copies matching variables into it, prints some config and CSS-toolchain diagnostics, then runs `bun run build`.
- **artifacts:** base directory `.next`, all files. Cache paths are `node_modules` and `.next/cache`.
- **customHeaders:** every path gets `X-Frame-Options: SAMEORIGIN` and `X-Content-Type-Options: nosniff`. `/api/*` additionally gets `Cache-Control: no-store`, `Connection: keep-alive` and `Keep-Alive: timeout=60`.

The key operational detail is the `.env` step:

```bash
printenv | grep -E '^AUTH_|^NEXT_PUBLIC_|^RDS_|^SQL_|^S3_|^NODE_ENV' > .env
```

Variables set in the Amplify console are visible during the build. Per `docs/ENVIRONMENT_VARIABLES.md`, writing them into `.env` at build time is what guarantees the Next.js server can read them at runtime. Consequences:

- **Changing a variable requires a new build.** Editing it in the console alone does not change the deployed app. This matches the guidance in `docs/ENVIRONMENT_VARIABLES.md` to redeploy after changes.
- **Only the prefixes in the regex are carried over.** Any variable outside `AUTH_`, `NEXT_PUBLIC_`, `RDS_`, `SQL_`, `S3_` or `NODE_ENV` is dropped. This includes `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `DRIZZLE_LOG_LEVEL` and `APP_VERSION`. If a new variable needs to reach the runtime, extend the regex.
- **There are two build specs.** `FrontendStack` also embeds an inline `buildSpec` (bun 1.4.5, `bun install --frozen-lockfile`, `env | grep -E "^AUTH_|^NEXT_PUBLIC_|^RDS_|^SQL_" >> .env`, `bun run build`). It omits `S3_`/`NODE_ENV`, the Node 20 selection and the custom headers. Which spec Amplify applies depends on how the app is configured, so keep the two aligned whenever you change the Bun version or the variable list.
- AWS-prefixed variables cannot be set in the Amplify console, so they are not part of the regex. Amplify supplies `AWS_REGION` and `AWS_DEFAULT_REGION` at runtime.

## Required environment variables

The authoritative names come from the code (`lib/env-validation.ts`, `lib/db/drizzle-client.ts`, `auth.ts`, `app/api/health/route.ts`). `docs/ENVIRONMENT_VARIABLES.md` is the operator-facing list.

| Variable | Purpose | Source of value |
|---|---|---|
| `AUTH_URL` | Public base URL of the deployment. Used to build the NextAuth `redirect_uri` (`${AUTH_URL}/api/auth/callback/cognito`) and the logout return URI (`${AUTH_URL}/`). | Amplify app URL or custom domain |
| `AUTH_SECRET` | NextAuth JWT/session secret | `openssl rand -base64 32` |
| `AUTH_COGNITO_CLIENT_ID` | Cognito app client for NextAuth | Auth stack `UserPoolClientId` |
| `AUTH_COGNITO_ISSUER` | `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>` | Auth stack `UserPoolId` |
| `AUTH_COGNITO_CLIENT_SECRET` | Optional. The CDK client is public (`generateSecret: false`), so it is normally unset. | none |
| `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID` | Client-side and JWT-validation Cognito config | Auth stack outputs |
| `NEXT_PUBLIC_COGNITO_DOMAIN` | Cognito hosted-UI **hostname without scheme**. The sign-out code prefixes `https://` itself. | `jocular-kangaroo-<env>.auth.<region>.amazoncognito.com` |
| `NEXT_PUBLIC_AWS_REGION` | Region fallback | deployment region |
| `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN` | Aurora cluster ARN and credentials secret ARN for the Data API | Database stack `ClusterArn`, `DbSecretArn` |
| `RDS_DATABASE_NAME` | Database name passed to the Data API. Required by the Drizzle client. | Database name (the stack creates `jocularkangaroo`) |
| `SQL_LOGGING` | Set to `false` to silence SQL logging. The adapter logs SQL unless it equals `'false'`. | `false` in prod |
| `S3_BUCKET_NAME` | Listed as required in `lib/env-validation.ts`, but the runtime S3 bucket is read from the settings table (`S3_BUCKET`). | Storage stack |
| `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` | Optional. Only a warning is raised if both are missing. | provider |

Region resolution everywhere is `AWS_REGION` → `AWS_DEFAULT_REGION` → `NEXT_PUBLIC_AWS_REGION`. The RDS clients then fall back to `us-east-1`, so a missing region does not fail the Data API client.

Two points that are easy to get wrong:

- **`RDS_DATABASE_NAME` is missing from `/api/health`'s required list and from `docs/ENVIRONMENT_VARIABLES.md`.** `getDb()` in `lib/db/drizzle-client.ts` throws without it. The older Data API adapter tolerates an unset value, because the database can come from the secret. A deployment can therefore show a healthy `/api/health` while Drizzle-backed code paths and `/api/db/test-connection` fail. If you see that split, check this variable first.
- **`requireValidEnv()` in `lib/env-validation.ts` is not currently called anywhere.** Missing variables surface lazily, when the first auth or database call fails, so rely on `/api/health` instead of a startup check.

Credentials are not set as variables. The app uses the AWS SDK credential provider chain (`fromNodeProviderChain()`), and on Amplify it gets credentials from the **SSR compute role** that `FrontendStack` creates. That role has `rds-data:*` statement actions and `secretsmanager:GetSecretValue`/`DescribeSecret`. The service role is separate and only covers build and deploy. The failure "Could not load credentials from any providers" almost always means the SSR compute role is not attached to the Amplify app. The `UpdateAppRoles` custom resource sets both roles through Amplify `updateApp`.

## Cognito callback and logout configuration

The Cognito web client is public and uses only the authorization-code grant. Its allowed callback and logout URLs are computed in `infra/bin/infra.ts` (`getCallbackAndLogoutUrls`) and baked into the Auth stack, so they must match the app's `AUTH_URL` exactly.

| Env | Callback URLs | Logout URLs |
|---|---|---|
| dev | `http://localhost:3000/` and `:3001/` (plus `/api/auth/callback/cognito`). With `baseDomain`, `https://dev-jocularkangaroo.<domain>/` and its callback variant. | localhost roots and `/oauth2/idpresponse`. With `baseDomain`, the dev host root and `/oauth2/idpresponse`. |
| prod | `https://prod.<baseDomain>/` and `/api/auth/callback/cognito` | `https://prod.<baseDomain>/` and `/oauth2/idpresponse` |

Without `baseDomain`, prod falls back to `https://placeholder.example.com/...`, so a prod Auth stack deployed that way cannot be used for real sign-in. The app side:

- `auth.ts` sets the OAuth `redirect_uri` to `${AUTH_URL}/api/auth/callback/cognito`.
- `app/api/auth/federated-signout/route.ts` redirects to `https://${NEXT_PUBLIC_COGNITO_DOMAIN}/logout?client_id=...&logout_uri=${AUTH_URL}/`. The logout URI **must include the trailing slash** to match the registered logout URL. If the Cognito domain or client ID is missing it redirects to `AUTH_URL` (or `http://localhost:3000`) without signing out of Cognito.
- Google's own console needs `https://jocular-kangaroo-<env>.auth.<region>.amazoncognito.com/oauth2/idpresponse` as an authorized redirect URI, and the client ID passed at deploy time must be that same Google client.

To add a hostname (a custom domain, for example), add it to the callback and logout lists, redeploy the Auth stack, and set `AUTH_URL` to that origin. A mismatch shows up as Cognito `redirect_mismatch` errors. See [Authentication and Sessions](../architecture/authentication-and-sessions.md) for the sign-in flow.

## Health and diagnostic endpoints

| Endpoint | Auth | Behavior |
|---|---|---|
| `GET /api/ping` | public | Logs and returns `200` with plain text `pong`. It touches no dependencies, so it only proves the server process is serving requests. |
| `GET /api/health` | public | Runs three checks and returns JSON. `200` with `status: "healthy"` only if all checks are healthy, otherwise `503` with `status: "unhealthy"`. It sends `Cache-Control: no-store`. |
| `GET /api/db/test-connection` | session required | Runs `testDrizzleConnection()` (`SELECT 1, NOW()`) through the Drizzle Data API client. Returns `401` without a session, `500` with the error message on failure, or `200` with `{ success, message, timestamp, data }`. |

`/api/ping` and `/api/health` are in `PUBLIC_PATHS` in `middleware.ts` (covered by `__tests__/middleware-auth.test.ts`), so load balancers and uptime monitors can call them without signing in. `/api/db/test-connection` is deliberately not public. Unauthenticated callers are redirected to sign-in by the middleware before reaching its own `401` check.

### What `/api/health` checks

1. **environment**: reports `unhealthy` if any of `AUTH_URL`, `AUTH_SECRET`, `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_ISSUER`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_COGNITO_DOMAIN`, `NEXT_PUBLIC_AWS_REGION`, `RDS_RESOURCE_ARN` or `RDS_SECRET_ARN` is unset. It lists them in `missingVariables` and shows which region source won.
2. **authentication**: skipped as `unhealthy` ("Authentication environment variables not set") when `AUTH_SECRET` or `AUTH_COGNITO_CLIENT_ID` is missing. Otherwise it calls `getServerSession()` and reports `healthy`, regardless of whether the caller has a session.
3. **database**: skipped as `unhealthy` with `configured: false` if `RDS_RESOURCE_ARN` or `RDS_SECRET_ARN` is missing. Otherwise it runs `validateDataAPIConnection()` from the data adapter (config check, client creation, `SELECT 1 as test`).

When unhealthy, the body adds `diagnostics.hints` (missing Amplify variables, credentials or region problems inferred from the DB error message, or "database not configured") plus a `deploymentChecklist`. The stack trace in a database error is included only when `NODE_ENV` is not `production`. The endpoint exposes variable names and configuration booleans but not values. The source comments note that access could be restricted with a session check (the code is commented out), a decision to revisit for prod.

## Runbook

**New environment smoke test**
1. `curl https://<host>/api/ping` returns `pong`.
2. `curl -i https://<host>/api/health` returns `200`. On `503`, read `checks.*` and `diagnostics`.
3. Sign in, then open `/api/db/test-connection` in the browser. A `200` confirms the Drizzle path including `RDS_DATABASE_NAME`.
4. Per `docs/JOCKULAR_DEPLOYMENT.md`: create the first admin user in Cognito (`aws cognito-idp admin-create-user`), sign in, and grant the Administrator role in the database. Then walk through the post-deploy checklist (student, intervention and document upload) and configure Settings.

**Symptom triage**

| Symptom | Likely cause and action |
|---|---|
| `/api/health` environment `unhealthy` | Variable missing in the Amplify console. Add it and **redeploy** so the `.env` file is regenerated. |
| "Could not load credentials from any providers" | SSR compute role not attached to the Amplify app (check Amplify → IAM roles, or the `UpdateAppRoles` custom resource). It needs `rds-data` and Secrets Manager access. |
| Region errors from the Data API | Set `NEXT_PUBLIC_AWS_REGION` as the fallback. |
| Health healthy but `/api/db/test-connection` returns 500 | Check `RDS_DATABASE_NAME` and the ARN formats. The Drizzle client validates ARNs against `arn:aws:<svc>:<region>:<12-digit account>:...`. |
| 500s on API routes | Check CloudWatch logs (Amplify log group, plus the `_CUSTOM_LOG_GROUP` marker the stack sets), then `/api/health`. |
| Cognito `redirect_mismatch` or sign-in loop | `AUTH_URL` does not match a registered callback/logout URL (host, scheme or trailing slash). Redeploy the Auth stack with the right `baseDomain`. |
| Google login fails | Wrong `GoogleClientId` parameter, wrong secret in `jocular-kangaroo-<env>-google-oauth`, or missing Google redirect URI. |
| Auth stack deploy fails on missing parameter or secret | Supply `--parameters GoogleClientId=...` and create the secret first. |
| "Maximum number of VPCs reached" | Account VPC quota (default 5). Request an increase or point the database stack at an existing VPC. |
| DB init Lambda build errors | Run `npm install && npm run build` in `infra/database/lambda` (this directory intentionally uses npm). |

**Backups and recovery (from `docs/OPERATIONS.md`)**: Aurora automated backups (7 days prod, 1 day dev) and manual snapshots. Prod is multi-AZ, and S3 versioning lets you recover overwritten documents within the 30-day noncurrent-version window. The frontend is redeployed from GitHub through Amplify. Resources are tagged `Environment`, `Project` and `Owner`, so activate them as Cost Allocation Tags in Billing.

**Secrets**: Google client secrets and GitHub tokens belong in Secrets Manager. The Google **client ID is public** and is passed as a CloudFormation parameter, never stored as a secret. Never commit environment values. Cloud account ids stay out of this public repository (psd-dev-standards standards/22 Part E), so docs and examples use placeholders such as `<aws-account-id>`. `.gitleaksignore` lists reviewed false positives for the CI scan, and new findings are not covered by it. Rotate `AUTH_SECRET` periodically, and keep `SQL_LOGGING=false` in production.

## Documentation drift to be aware of

Several guides under `docs/` and `infra/` no longer match the code. Verify against the source before following them:

- `docs/DEPLOYMENT.md`, `docs/JOCKULAR_DEPLOYMENT.md` and `docs/ENVIRONMENT_VARIABLES.md` use the misspelled stack prefix `JockularKangaroo-...` (`ENVIRONMENT_VARIABLES.md` in its `aws cloudformation describe-stacks` example). The real stack ids are `JocularKangaroo-...` (`infra/bin/infra.ts`).
- `docs/DEPLOYMENT.md` is now placeholder-based for its development database example: `RDS_RESOURCE_ARN` and `RDS_SECRET_ARN` use `<aws-account-id>`, `<cluster-name>` and `<secret-name>`. Keep it that way. Do not paste real account ids, ARNs or resource names into any `docs/` file, because this repository is public. The guide still has a few stale items. It shows a `S3_BUCKET_NAME` example with a concrete, generated-looking bucket name, which is not a placeholder, so do not copy that value. It also has a GitHub personal-access-token step for the frontend (the Frontend stack uses a GitHub App connection instead), and it names `NEXT_PUBLIC_USER_POOL_ID` and `NEXT_PUBLIC_USER_POOL_CLIENT_ID`, which the code does not read. It also tells you to run `cdk` directly, while the repo runs CDK through `bun run cdk`.
- The `.gitleaksignore` entry for `docs/DEPLOYMENT.md` is a baseline fingerprint of an earlier revision of that file. It was reviewed as a false positive when that revision contained a Secrets Manager ARN example. The current placeholder text does not need a new suppression, and the old fingerprint stays until the baseline is regenerated.
- `docs/JOCKULAR_DEPLOYMENT.md` refers to `VPC-*` and `AmplifyStack-*` stacks, `NEXTAUTH_URL`/`NEXTAUTH_SECRET`, a `bun run db:migrate:prod` script, a `JockularKangaroo/github-token` secret and an editable `infra/config/index.ts`. None of these exist in the repo. The app reads `AUTH_URL` and `AUTH_SECRET`, `package.json` has only `db:migrate` and similar Drizzle scripts, the VPC lives inside `DatabaseStack`, and the frontend uses a GitHub App connection rather than a token.
- The `NEXT_PUBLIC_COGNITO_DOMAIN` example in `docs/ENVIRONMENT_VARIABLES.md` is misspelled. The real prefix is `jocular-kangaroo-<env>`.
- `infra/README.md` is the untouched `cdk init` boilerplate. CDK commands are run through `bun run cdk` from `infra/`.
- Database schema changes are applied by the DB init Lambda on each CDK deploy and by Drizzle (`drizzle.config.ts` reads `.env.local` and uses the `aws-data-api` driver), not by a `db:migrate:prod` script.

Related: [Infrastructure (AWS CDK)](../architecture/infrastructure-cdk.md), [Settings and Configuration](../concepts/settings-and-configuration.md), [CI/CD and Git Flow](./ci-cd.md), [Logging and Error Handling](../concepts/logging-and-error-handling.md).
