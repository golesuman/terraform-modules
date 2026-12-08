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

## Versioning (automatic releases in CI)

One tag versions the whole library. `feat` → minor, `fix` → patch,
`BREAKING CHANGE` footer → major:

1. Merge conventional commits to `main`. Pushes containing only
   `docs:`/`chore:`/`ci:` are ignored — they never cut empty releases.
2. The **release** workflow resolves the bump from the commits and runs
   release-it: tag `vX.Y.Z` + `CHANGELOG.md` entry + GitHub Release notes.
3. Manual override stays available: Actions → **release** → Run workflow
   (force a bump, or `dry_run: true` to preview).

Rules: never retag, never `main`-pin in consumers, one minor of deprecation
warnings before any removal, breaking change = major + migration section.
Every release keeps [orderflow](../orderflow) green on the new tag before
it ships (repoint + zero-diff plan = the extraction proof).

## Local check

```bash
for d in */; do (cd "$d" && terraform init -backend=false && terraform validate); done
terraform fmt -recursive -check .
```
