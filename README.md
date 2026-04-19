# 🚀 Reusable GitHub Actions Templates

A production-ready library of **30 reusable GitHub Actions workflows** covering CI, CD, Security, IaC, Observability, and Governance.

## 📁 Repo Structure

```
.github/
└── workflows/
    ├── CI
    │   ├── reusable-build-test.yml
    │   ├── reusable-docker-build.yml
    │   ├── reusable-lint.yml
    │   ├── reusable-coverage-gate.yml
    │   └── reusable-dependency-update.yml
    ├── CD
    │   ├── reusable-deploy-staging.yml
    │   ├── reusable-gitops-k8s.yml
    │   ├── reusable-canary-deploy.yml
    │   ├── reusable-rollback.yml
    │   ├── reusable-release.yml
    │   └── reusable-multi-env-promote.yml
    ├── Security
    │   ├── reusable-codeql-sast.yml
    │   ├── reusable-container-scan.yml
    │   ├── reusable-secret-detection.yml
    │   ├── reusable-dependency-audit.yml
    │   └── reusable-oidc-auth.yml
    ├── IaC
    │   ├── reusable-terraform-plan.yml
    │   ├── reusable-terraform-apply.yml
    │   ├── reusable-terraform-drift.yml
    │   ├── reusable-opa-policy.yml
    │   └── reusable-helm-package.yml
    ├── Observability
    │   ├── reusable-dora-metrics.yml
    │   ├── reusable-smoke-test.yml
    │   ├── reusable-runner-health.yml
    │   └── reusable-secret-rotation.yml
    └── Governance
        ├── reusable-pr-labeler.yml
        ├── reusable-stale-cleanup.yml
        ├── reusable-license-check.yml
        ├── reusable-branch-protection.yml
        └── reusable-workflow-version.yml
examples/
└── caller-workflows/     # Copy these to your app repos
docs/
└── USAGE.md
```

## ⚡ Quick Start

### 1. Fork / Mirror this repo to your org

This repo should live at `your-org/.github-actions-lib` (or `your-org/.github`).

### 2. Call a workflow from your app repo

```yaml
# your-app-repo/.github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build-and-test:
    uses: your-org/.github-actions-lib/.github/workflows/reusable-build-test.yml@v1.0.0
    with:
      language: node
      node-version: "20"
      test-command: "npm test"
    secrets: inherit

  docker:
    needs: build-and-test
    uses: your-org/.github-actions-lib/.github/workflows/reusable-docker-build.yml@v1.0.0
    with:
      image-name: your-org/your-app
      registry: ghcr.io
    secrets: inherit
```

## 🔐 Required Org Secrets

| Secret | Used By | Description |
|--------|---------|-------------|
| `AWS_ROLE_ARN` | Terraform, Deploy | OIDC role ARN for AWS |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | Terraform | GCP OIDC provider |
| `KUBECONFIG_B64` | K8s deploy | Base64 kubeconfig |
| `SNYK_TOKEN` | Dependency audit | Snyk API token |
| `SLACK_WEBHOOK_URL` | Notifications | Slack incoming webhook |
| `DATADOG_API_KEY` | DORA metrics | Datadog ingest key |
| `SONAR_TOKEN` | Coverage gate | SonarCloud token |

## 📌 Versioning

- Tag releases: `git tag v1.0.0 && git push --tags`
- Callers pin to tags: `@v1.0.0`
- Breaking changes → bump major version
- Use Dependabot to auto-update callers

## 📖 Best Practices

- **Always pin** action versions to full commit SHA in production
- **Use OIDC** instead of long-lived static credentials
- **Separate plan and apply** for IaC — never auto-apply without review
- **Gate production** with GitHub Environments + required reviewers
- **Scan before push** — not after
