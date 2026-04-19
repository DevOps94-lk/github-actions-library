# Usage Guide — GitHub Actions Reusable Workflow Library

## How reusable workflows work

A **reusable workflow** lives in one central repo (this one). Other repos call it with `uses:` instead of duplicating YAML everywhere.

```
your-org/.github-actions-lib   ← this repo (workflows live here)
       ↑ called by
your-org/app-a/.github/workflows/ci.yml
your-org/app-b/.github/workflows/ci.yml
your-org/infra/.github/workflows/terraform.yml
```

## Setting up the library repo

### Step 1 — Fork or create this repo in your org

Name it something clear: `.github-actions-lib` or `shared-workflows`.

### Step 2 — Make it accessible to your org repos

Go to **Settings → Actions → General → Access** and set to:
- `Accessible from repositories in the organization`

### Step 3 — Set org-level secrets

Go to **Org Settings → Secrets and variables → Actions** and create:

| Secret | Description |
|--------|-------------|
| `AWS_ROLE_ARN` | OIDC role ARN — never use static keys |
| `KUBECONFIG_B64` | Base64-encoded kubeconfig |
| `SLACK_WEBHOOK_URL` | Slack incoming webhook |
| `DATADOG_API_KEY` | Datadog ingest API key |
| `SNYK_TOKEN` | Snyk API token |
| `SONAR_TOKEN` | SonarCloud token |
| `GITOPS_TOKEN` | PAT with write access to GitOps manifests repo |
| `ORG_ADMIN_TOKEN` | PAT for branch protection audits |

### Step 4 — Create GitHub Environments in each app repo

Go to **Repo Settings → Environments** and create:
- `dev` — no protection rules
- `staging` — no wait timer, no required reviewers
- `production` — **required reviewers** (your team leads), optional 30-min wait timer

### Step 5 — Tag a release

```bash
git tag v1.0.0
git push --tags
```

Now callers can pin to `@v1.0.0`.

---

## Calling a workflow from your app repo

```yaml
# your-app/.github/workflows/ci.yml
jobs:
  build:
    uses: your-org/.github-actions-lib/.github/workflows/reusable-build-test.yml@v1.0.0
    with:
      language: node
      node-version: "20"
    secrets: inherit
```

`secrets: inherit` passes all your repo secrets to the called workflow.

---

## Workflow reference

### CI Workflows

| File | Purpose | Key inputs |
|------|---------|-----------|
| `reusable-build-test.yml` | Build & test any language | `language`, `test-command` |
| `reusable-docker-build.yml` | Build & push Docker image | `image-name`, `registry` |
| `reusable-lint.yml` | Lint & format check | `language`, `enable-super-linter` |
| `reusable-coverage-gate.yml` | Enforce min coverage | `language`, `min-coverage` |
| `reusable-dependency-update.yml` | Auto-merge Dependabot PRs | `auto-merge-patch` |

### CD Workflows

| File | Purpose | Key inputs |
|------|---------|-----------|
| `reusable-deploy-staging.yml` | Deploy to environment | `environment`, `image-tag`, `deploy-type` |
| `reusable-gitops-k8s.yml` | GitOps image tag update | `gitops-repo`, `service-name` |
| `reusable-rollback.yml` | Emergency rollback | `service-name`, `environment` |
| `reusable-release.yml` | Semantic versioning | `release-type`, `language` |
| `reusable-multi-env-promote.yml` | dev→staging→prod promotion | `image-tag`, `service-name` |

### Security Workflows

| File | Purpose | Key inputs |
|------|---------|-----------|
| `reusable-codeql-sast.yml` | Static code analysis | `languages`, `queries` |
| `reusable-container-scan.yml` | Trivy image scan + SBOM | `image-ref`, `fail-on` |
| `reusable-secret-detection.yml` | Gitleaks / TruffleHog | `scanner`, `fail-on-detection` |
| `reusable-dependency-audit.yml` | npm audit / pip-audit | `language`, `fail-on-severity` |

### IaC Workflows

| File | Purpose | Key inputs |
|------|---------|-----------|
| `reusable-terraform-plan.yml` | Plan on PR (with comment) | `environment`, `working-directory` |
| `reusable-terraform-apply-drift.yml` | Apply + drift detection | `environment`, `var-file` |
| `reusable-helm-opa.yml` | Helm lint + Checkov policy | `chart-path`, `framework` |

### Observability & Governance Workflows

| File | Purpose | Key inputs |
|------|---------|-----------|
| `reusable-observability.yml` | DORA metrics + smoke tests | `service-name`, `base-url` |
| `reusable-ops.yml` | Secret rotation + runner health | `warn-days-before`, `runner-label` |
| `reusable-governance.yml` | PR labels + stale + license | `language`, `allowed-licenses` |

---

## Versioning strategy

```
v1.0.0  — initial release
v1.1.0  — new inputs added (backwards compatible)
v2.0.0  — breaking change (rename inputs, remove support)
```

- Callers pin to a **tag** (e.g., `@v1.0.0`), never `@main`
- Dependabot in this repo opens PRs to bump pinned action SHAs
- Use `@v1` as a floating major tag if you want zero-friction minor updates

```bash
# Update the v1 floating tag after a minor release
git tag -f v1 v1.2.0
git push origin v1 --force
```

---

## Security best practices

1. **No static cloud credentials** — use OIDC (`role-to-assume`) everywhere
2. **Pin all action SHAs** — tags can be force-pushed, SHAs cannot
3. **Minimal permissions** — every job declares only the permissions it needs
4. **Scan before push** — container scan runs before the image is used downstream
5. **Separate plan and apply** — Terraform plan is always a separate job from apply
6. **Gate production** — always use GitHub Environments with required reviewers

---

## Common patterns

### Pattern 1: Security-first CI

```yaml
jobs:
  secret-scan:    # runs first, blocks everything if secrets leak
    uses: .../reusable-secret-detection.yml@v1.0.0
  sast:
    uses: .../reusable-codeql-sast.yml@v1.0.0
  build:
    needs: [secret-scan, sast]  # only build if security passes
    uses: .../reusable-build-test.yml@v1.0.0
```

### Pattern 2: Progressive delivery

```yaml
jobs:
  docker:     → container-scan → deploy-staging → smoke-test → deploy-production
```

### Pattern 3: IaC with guardrails

```yaml
jobs:
  policy:         # OPA/Checkov — fails fast on violations
  plan:           # Shows diff as PR comment
  apply-staging:  # Auto-applies on merge
  apply-prod:     # Requires human approval via GitHub Environments
  drift:          # Scheduled — opens Issue on out-of-band changes
```
