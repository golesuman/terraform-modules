# terraform-modules

Shareable, versioned Terraform building blocks for event-driven AWS services.
Extracted from [orderflow](../orderflow) — every module is battle-tested there
first, then published here.

## Modules

| Module | Provides |
|---|---|
| `lambda` | Python 3.12 ARM64 function from versioned S3 zip, per-function IAM, optional Secrets Manager container (value set out-of-band), DLQ-ready, EventBridge invoke permission |
| `api-gw` | Regional HTTP API + `$default` stage, throttling, access logs |
| `eventbridge` | Custom bus, chained rules with DLQ + retry policy, 7-day archive |
| `dynamodb` | Single-table + GSI + TTL + PITR, on-demand |
| `edge` | CloudFront (API origin uncached + S3 origin cached via OAC) + WAF (managed groups + rate rule), private-bucket policy included |
| `assets` | Private, versioned S3 bucket for edge-cached statics |
| `iam` | GitHub OIDC provider + scoped deployer role (no static keys) |
| `observability` | SLO dashboard (API p95, Lambda errors/throttles, bus matched/failed, DynamoDB) + DLQ alarm |

## Use

```hcl
module "fn" {
  source  = "git::ssh://git@github.com-personal:golesuman/terraform-modules.git//lambda?ref=v1.0.0"
  project = "orders"
  env     = "dev"
  # ...
}
```

Pin `?ref=vX.Y.Z`. Never track `main` — shared modules, shared fate.

## Versioning (release-it in CI)

One tag versions the whole library. `feat` → minor, `fix` → patch,
`BREAKING CHANGE` footer → major. Nothing is tagged by hand:

1. Merge conventional commits to `main` as usual.
2. Actions → **release** (dispatch): pick `auto` (infer) or force
   `patch|minor|major`. Preview with `dry_run: true` first.
3. Run for real → release-it bumps `package.json`, prepends `CHANGELOG.md`,
   commits `chore(release): vX.Y.Z`, pushes tag, and publishes the GitHub
   Release — those notes *are* the "what changed" document.

Rules: never retag, never `main`-pin in consumers, one minor of deprecation
warnings before any removal, breaking change = major + migration section.
Every release keeps [orderflow](../orderflow) green on the new tag before
it ships (repoint + zero-diff plan = the extraction proof).

## Local check

```bash
for d in */; do (cd "$d" && terraform init -backend=false && terraform validate); done
terraform fmt -recursive -check .
```
