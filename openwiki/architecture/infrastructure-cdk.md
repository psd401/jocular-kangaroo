---
type: architecture
title: Infrastructure (AWS CDK)
description: How the AWS CDK app in infra/ defines the Database, Auth, Storage and Frontend (Amplify) stacks for dev and prod, how they connect through CloudFormation exports, how Cognito callback URLs and Google secrets are resolved, and how CI synthesizes with dummy secrets.
tags: [aws-cdk, infrastructure, cognito, aurora, amplify, s3, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:11:50.794Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-7eb3baf3e9deaac32df9d548
    resource: repo://amplify.yml
  - id: openwiki-source-67809c57c7abcab768f6a330
    resource: repo://infra/bin/infra.ts
  - id: openwiki-source-bc200f84daee9756cd4829df
    resource: repo://infra/lib/auth-stack.ts
  - id: openwiki-source-64c01987a2506e27af756285
    resource: repo://infra/lib/database-stack.ts
  - id: openwiki-source-443c7e390095ef6eae3b13e2
    resource: repo://infra/lib/frontend-stack.ts
  - id: openwiki-source-911cc9327b29db84c96867d9
    resource: repo://infra/lib/infra-stack.ts
  - id: openwiki-source-7c26eda6905cdd063aa42311
    resource: repo://infra/lib/storage-stack.ts
  - id: openwiki-source-7f4275ed0671c1a0d5f920da
    resource: repo://infra/test/ci-cdk.context.json
  - id: openwiki-source-3e377e70ea5b3f06875cfeda
    resource: repo://infra/test/infra.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:11:50.794Z" }
---

# Infrastructure (AWS CDK)

The `infra/` directory is a CDK app (`"app": "bun bin/infra.ts"` in `infra/cdk.json`). Its entrypoint, `infra/bin/infra.ts`, instantiates one set of stacks per environment (`dev` and `prod`). Each stack lives in `infra/lib/`. The Next.js app is built and hosted by AWS Amplify. See [Deployment and Environments](../operations/deployment-and-environments.md) for the operational workflow, [Authentication and Sessions](./authentication-and-sessions.md) for the app side of Cognito, and [Database Schema and Migrations](../operations/database-schema-and-migrations.md) for the schema that the DB init Lambda applies.

## Stack layout

`infra/bin/infra.ts` creates these stacks. Each environment stack takes `environment: 'dev' | 'prod'`, and its name carries a `-Dev` or `-Prod` suffix. `InfraStack` takes no environment.

| Stack id | Defined in | Purpose |
|---|---|---|
| `JocularKangaroo-DatabaseStack-{Dev,Prod}` | `database-stack.ts` | VPC, Aurora PostgreSQL Serverless v2, RDS Proxy, DB credentials secret, schema-init custom resource |
| `JocularKangaroo-AuthStack-{Dev,Prod}` | `auth-stack.ts` | Cognito user pool, Google identity provider, hosted-UI domain, web client |
| `JocularKangaroo-StorageStack-{Dev,Prod}` | `storage-stack.ts` | S3 documents bucket |
| `JocularKangaroo-FrontendStack-{Dev,Prod}` | `frontend-stack.ts` | Amplify app, IAM roles, WAF web ACL |
| `JocularKangaroo-InfraStack` | `infra-stack.ts` | Empty `cdk init` placeholder with no resources |

All stacks except `InfraStack` receive `env` from `CDK_DEFAULT_ACCOUNT` and `CDK_DEFAULT_REGION`. Every environment stack is tagged with `Environment` plus the shared `Project` and `Owner` tags for cost allocation.

The two `FrontendStack`s are created only when the `baseDomain` CDK context value is supplied (for example `cdk deploy JocularKangaroo-FrontendStack-Dev --context baseDomain=yourdomain.com`). Without it, the Database, Auth and Storage stacks still synthesize.

### Cross-stack wiring

The stacks do not reference each other's constructs. Props are not passed between them. They are decoupled and share values only through named CloudFormation outputs, each exported as `JocularKangaroo-<env>-<Name>`:

- Database: `RdsProxyEndpoint`, `ClusterEndpoint`, `ClusterReaderEndpoint`, `ClusterArn`, `DbSecretArn`
- Auth: `CognitoUserPoolId`, `CognitoUserPoolClientId`, `CognitoDomainUrl`
- Storage: `DocumentsBucketName`
- Frontend: `WAFArn`, `AmplifyAppId`, `AmplifyDefaultDomain`, `SSRComputeRoleArn`

The connection to the running app is manual. `FrontendStack` emits an `EnvironmentVariablesInstructions` output. It lists the variables to set in the Amplify console after deploy: `AUTH_URL`, `AUTH_SECRET`, `AUTH_COGNITO_CLIENT_ID`, `AUTH_COGNITO_ISSUER`, the `NEXT_PUBLIC_COGNITO_*` and `NEXT_PUBLIC_AWS_REGION` values, `RDS_RESOURCE_ARN`, `RDS_SECRET_ARN` and `SQL_LOGGING`. The operator copies these from the Auth and Database outputs.

```mermaid
flowchart LR
  DB[DatabaseStack] -- "ClusterArn / DbSecretArn exports" --> Op[Operator]
  Auth[AuthStack] -- "pool / client / domain exports" --> Op
  Op -- "sets env vars in Amplify console" --> FE[FrontendStack Amplify app]
  FE -- "SSR compute role: rds-data + secretsmanager" --> DB
```

## Database stack

- **Network:** A VPC with `public` and `PRIVATE_ISOLATED` /24 subnets. It uses 3 AZs in prod and 2 in dev.
- **Cluster:** `DatabaseCluster` on Aurora PostgreSQL 15.3 with Serverless v2, database name `jocularkangaroo`, encrypted storage, the Data API enabled, and `postgresql` logs exported to CloudWatch. The cluster sits in the isolated subnets.
- **Credentials:** A generated Secrets Manager secret with username `master`.
- **Prod vs dev:** The table below shows the differences.

| Setting | prod | dev |
|---|---|---|
| Capacity (ACU min–max) | 2–8 | 0.5–2 |
| Reader instance | one | none |
| Backup retention | 7 days | 1 day |
| Removal policy | `RETAIN` | `DESTROY` |
| Deletion protection | on | off |
| Port 5432 ingress | VPC CIDR only | any IPv4 (marked "DEV ONLY" in code) |
| RDS Proxy debug logging | off | on |

- **RDS Proxy:** The proxy requires TLS and uses the same secret. It is placed in the public subnets with the DB security group.
- **Schema initialization:** `DbInitLambda` (Node.js 20, 5 min timeout, 1024 MB) is built from `infra/database/lambda`. The build runs `npm install && npm run build` and copies `infra/database/schema` into the asset. It tries local bundling first and falls back to Docker. The Lambda is not in the VPC. It uses the RDS Data API, granted through `cluster.grantDataApiAccess` and `dbSecret.grantRead`. A `cr.Provider` and a `CustomResource` (`DbInit`) invoke it with the cluster ARN, secret ARN, database name and environment, and the resource depends on the cluster. The properties include `new Date().toISOString()` as a `Timestamp` plus a hand-edited `ForceRun` string, so the initialization re-runs on every deploy. Bump `ForceRun` or edit the Lambda to force a rerun in other situations. Log groups for the Lambda and the provider have one-week retention.

## Auth stack and Cognito callback URLs

`AuthStack` creates a user pool named `jocular-kangaroo-<env>-userpool`. Sign-in is by email, self sign-up is disabled, and recovery is email only. The password policy requires at least 12 characters with mixed case, digits and symbols. The pool is `RETAIN` in prod and `DESTROY` in dev.

- **Google IdP:** `UserPoolIdentityProviderGoogle` requests the `openid`, `profile` and `email` scopes. It maps email, given name, family name and picture. The client ID is a CloudFormation parameter, `GoogleClientId`, which is supplied at deploy time. The client secret is a `SecretValue` passed in as a prop by `bin/infra.ts`.
- **Domain:** The Cognito hosted domain prefix is `jocular-kangaroo-<env>`.
- **Web client:** `WebClient` is a public client (`generateSecret: false`). It uses only the authorization-code grant with `openid`, `email` and `profile` scopes, and Google is its only supported identity provider. It depends explicitly on the Google provider.

### Google secrets

In a real synth or deploy, the Google client secret is read from Secrets Manager at deploy time. `bin/infra.ts` uses `SecretValue.secretsManager('jocular-kangaroo-dev-google-oauth', { jsonField: 'clientSecret' })` for dev and the `-prod-` equivalent for prod. The secrets must therefore already exist as JSON with a `clientSecret` field.

### CI dummy secrets

When the context value `ci=true` is set, both Auth stacks use `SecretValue.unsafePlainText('dummy-secret-for-ci')` instead of the Secrets Manager reference. This lets CI synthesize without access to Secrets Manager. The dummy value is for synthesis only and must never be deployed.

The `cdk-validate` job in `.github/workflows/ci.yml` is the CI consumer of this switch. It installs root and `infra/` dependencies and runs `bun run build` in `infra/`. Its synth step copies `infra/test/ci-cdk.context.json` to `infra/cdk.context.json`, then runs `bun run cdk synth --context baseDomain=example.com --context ci=true` with dummy `CDK_DEFAULT_ACCOUNT=123456789012` and `CDK_DEFAULT_REGION=us-east-1`. The fixture holds cached availability zones for the dummy account, so the synth makes no live lookup. The following `CDK Diff` step repeats the copy, appends an "Infrastructure Changes" heading and a fenced block to `$GITHUB_STEP_SUMMARY`, and runs `cdk diff` with the same context and dummy values. The diff ends in `|| true`, so it is informational and cannot fail the job. Node and npm stay installed in CI because the DB init Lambda asset is bundled with npm.

`infra/cdk.context.json` is an untracked CDK lookup cache. The root `.gitignore` excludes it because its keys embed the deploying AWS account id, so it is never committed. A real deploy regenerates it locally, and CI replaces it with the fixture described above.

### Callback and logout URL logic

`getCallbackAndLogoutUrls(environment, baseDomain)` in `bin/infra.ts` builds the OAuth URL lists that are passed to `AuthStack`:

- **dev:**
  - Callback URLs are `http://localhost:3000/` and `:3001/`, plus the `/api/auth/callback/cognito` variants. These are the NextAuth callback paths.
  - Logout URLs are the same localhost roots plus `/oauth2/idpresponse`.
  - If `baseDomain` is set, `https://dev-jocularkangaroo.<domain>/` and its callback and logout variants are appended. The domain is `baseDomain` with the `jocularkangaroo.` prefix removed, so `jocularkangaroo.example.com` becomes `dev-jocularkangaroo.example.com`.
- **prod:**
  - URLs are `https://prod.<baseDomain>/` with `/api/auth/callback/cognito` (callback) and `/oauth2/idpresponse` (logout).
  - With no `baseDomain`, a `https://placeholder.example.com/` set is used so the client still has valid URLs.

The prod URL has no `jocularkangaroo.` stripping, so the dev and prod host patterns differ. Check the actual Amplify domain against these patterns when you add domains. A mismatch causes Cognito `redirect_mismatch` errors. See [Authentication and Sessions](./authentication-and-sessions.md).

## Storage stack

`StorageStack` creates a documents S3 bucket with all public access blocked, S3-managed encryption and versioning. A lifecycle rule expires current and noncurrent versions after 30 days. Prod buckets are `RETAIN`. Dev buckets are `DESTROY` with `autoDeleteObjects`. The bucket name is exported as `DocumentsBucketName`.

## Frontend stack (Amplify)

`FrontendStack` creates an `@aws-cdk/aws-amplify-alpha` `App` named `jocular-kangaroo-<env>` on the `WEB_COMPUTE` (SSR) platform with `autoBranchDeletion`. The stack defines the following resources:

- **Build spec:** The inline build spec installs `bun@1.4.5`, runs `bun install --frozen-lockfile`, writes env vars matching `AUTH_`, `NEXT_PUBLIC_`, `RDS_` or `SQL_` into `.env`, and runs `bun run build`. The artifact base directory is `.next`. The repo-level `amplify.yml` is a richer variant that also runs `nvm use 20`, prints debug checks, includes `S3_*` and `NODE_ENV` in the `.env`, and sets security headers: `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, and `no-store` caching for `/api/*`. The inline spec has none of those. Keep the two in sync when changing build behavior, such as the Bun version, which CI also pins to 1.4.5.
- **Repository connection:** It is not made in CDK. The repository link (GitHub App) and the domain association are manual steps in the Amplify console.
- **Roles:** There are two. `SSRComputeRole` is the runtime role for SSR compute. `AmplifyServiceRole` has the `AdministratorAccess-Amplify` managed policy. Both are assumed by `amplify.amazonaws.com`. Both get `rds-data:*` statement actions (`ExecuteStatement`, `BatchExecuteStatement` and the transaction actions) and `secretsmanager:GetSecretValue`/`DescribeSecret` on `*`. The app reaches Aurora through the Data API, not a VPC connection, so these roles are the app's database access path.
- **Role attachment:** The L2 construct cannot set the roles, so an `AwsCustomResource` (`UpdateAppRoles`) calls Amplify `updateApp` with `iamServiceRoleArn` and `computeRoleArn`. It runs on create and update. It is granted `amplify:UpdateApp`/`GetApp` and a conditioned `iam:PassRole`. The physical id includes `-roles-update-v4`.
- **WAF:** A CLOUDFRONT-scope `CfnWebACL` allows by default and blocks an IP above 2000 requests per 5 minutes. Its ARN is exported as `WAFArn`. It is **not** associated with the Amplify distribution in CDK, because the distribution id is not exposed. Association is a manual post-deploy step.
- **Rewrite rule:** A `/<*>` to `/index.html` rule with the `NOT_FOUND_REWRITE` status is also set.

## Tests and failure modes

`infra/test/infra.test.ts` holds one placeholder `test('SQS Queue Created')` whose body is entirely commented out, so it asserts nothing and provides no real coverage. The effective infrastructure check is the CI `cdk synth` and `cdk diff` in the `cdk-validate` job, which exercise `bin/infra.ts` with `baseDomain=example.com` and `ci=true`.

Points to watch when changing the stacks:

- A real deploy without `ci=true` fails at deploy time, when CloudFormation resolves the Google secret, unless the `jocular-kangaroo-<env>-google-oauth` secrets exist.
- The dev DB security group allows port 5432 from any IPv4 address, and it is shared by the cluster and the RDS Proxy (which is placed in public subnets). The code comment suggests restricting it to a specific IP.
- Changing the `jocularkangaroo.` stripping or the host patterns changes the Cognito client's allowed URLs. Update the Amplify `AUTH_URL` to match.
- Prod resources use `RETAIN`. Dev resources use `DESTROY`, so `cdk destroy` on dev removes data.
