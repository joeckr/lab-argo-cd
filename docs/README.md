# Documentation

Detailed documentation for `lab-argo-cd` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Prerequisites, `argocd` namespace setup, deploying the Helm wrapper chart (`deploy/helm/`), and configuring Forgejo credentials and webhooks.
- [GitOps (Argo CD & Secret Management)](gitops.md) — Argo CD GitOps workflow with Forgejo repositories, push-triggered webhooks, out-of-band secrets / External Secrets Operator, and GHCR OCI chart distribution.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`) compliance matrix, Zitadel OIDC with PKCE, RBAC, and static IaC scanning.
- [Testing & Validation](testing.md) — Static checks (`hk`, Trivy), Helm linting and template rendering, and live Kubernetes cluster verification.
