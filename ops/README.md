# Ops — environments and runbook (owner: Dom)

Status: **not deployed yet** — platform decided (see [`roles/devops.md`](../roles/devops.md)),
first plan pending (`ops/plans/`).

## Environments

| | Staging | Production |
|---|---|---|
| Deploys from | merge to `develop` | merge of release PR `develop → main` |
| Backend service | `staffhub-api-staging` | `staffhub-api` |
| Frontend service | `staffhub-web-staging` | `staffhub-web` |
| Database | Neon branch `staging` | Neon branch `main` |
| URLs | _tbd_ | _tbd_ |

## Secret names (values live in Secret Manager / GitHub environment secrets, never here)
_tbd by Dom — names only._

## Runbook
_tbd by Dom in `ops/runbook.md`: deploy, rollback, run migrations, rotate a secret, read logs._
