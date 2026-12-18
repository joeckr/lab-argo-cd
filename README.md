# lab-argo-cd

Source of truth for installing [Argo CD](https://argo-cd.readthedocs.io/) in the homelab at **https://argo.joeckr.dev**.

`deploy/helm/` is a thin wrapper around the upstream [`argo-cd`](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd) Helm chart plus a Gateway API `HTTPRoute`.

> **Note**: This repository intentionally **does NOT include a Dockerfile**. If a custom image build is required, use an OCI image repository (such as `skeleton-oci`). Lab repositories focus on configuring, deploying, and testing upstream or pre-built services.

---

## Architecture

| Concern | Approach |
|---|---|
| Talos Linux | No host access needed; everything runs as ordinary unprivileged pods |
| Pod Security Standard | All components run as non-root, `drop: ALL`, no privilege escalation, `RuntimeDefault` seccomp, read-only root FS. Label the namespace `pod-security.kubernetes.io/enforce: restricted` |
| Argo CD images | Docker Hardened Image `dhi.io/argocd:3.6.7-debian13`; workloads pull using the `dhi-registry` Secret |
| Storage | Redis HA persists to a Longhorn PVC (`storageClass: longhorn`) |
| Ingress | Traefik Kubernetes Gateway (`HTTPRoute` → `argocd-server:80`); server runs with `server.insecure=true` as TLS ends at Cloudflare |
| Public access | Cloudflare Tunnel → Traefik |
| Auth | Zitadel OIDC with PKCE (no client secret); local `admin` disabled |
| Git | Forgejo repositories and webhooks |

---

## Features

- **Helm Chart (`deploy/helm/`)**:
  - Single source of truth wrapping the upstream `argo-cd` Helm chart with Docker Hardened Argo CD images, PSS `restricted` defaults (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `RuntimeDefault` seccomp, `ALL` capabilities dropped), Longhorn-backed `redis-ha`, Zitadel OIDC (PKCE), and a Gateway API `HTTPRoute`.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, GitOps architecture, security standards, and testing workflows outside of the root README.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Pinned tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting (`deploy/helm/`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.27.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Prerequisites, `argocd` namespace hardening, Helm installation, Forgejo credentials/webhooks, and operational notes.
- [GitOps (Argo CD & Secret Management)](docs/gitops.md) — Ingress topology, Forgejo sync & webhooks, out-of-band secrets / ESO, and consuming the published GHCR OCI chart.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix, Zitadel OIDC with PKCE, RBAC, and static scanning.
- [Testing & Validation](docs/testing.md) — Static checks (`hk`, Trivy), Helm linting/rendering, and live Kubernetes cluster verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── FUNDING.yml
│   ├── dependabot.yml
│   └── workflows/
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Secret scanning, Trivy config scan, and workflow audits
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Wrapper Helm chart definition (upstream argo-cd dependency)
│       ├── values.yaml              # Hardened Argo CD, Redis HA, Zitadel OIDC, and HTTPRoute values
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           └── httproute.yaml       # Gateway API HTTPRoute for argocd-server
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Prerequisites, Helm install, and Forgejo setup
│   ├── gitops.md                    # Argo CD GitOps architecture and secret management
│   ├── security.md                  # PSS restricted compliance matrix and OIDC/RBAC hardening
│   └── testing.md                   # Static checks, Helm rendering, and cluster validation
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
├── LICENSE
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools, git hooks, and apply GitHub repo settings
mise run install
```

### Install Argo CD

See [Deployment Methods](docs/deployment.md) for prerequisites (including the DHI image pull secret), Traefik Gateway, Longhorn, Cloudflare Tunnel, Zitadel OIDC PKCE, and Forgejo secret/webhook setup.

```bash
kubectl create namespace argocd
kubectl label namespace argocd pod-security.kubernetes.io/enforce=restricted

mise run helm-i   # helm dependency build + helm upgrade --install argocd deploy/helm/ -n argocd
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template argocd deploy/helm/ --namespace argocd > rendered.yaml` |
| `helm-i` | Install/upgrade Helm chart in `argocd` namespace | `helm upgrade --install argocd deploy/helm/ --namespace argocd --create-namespace` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall argocd --namespace argocd` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and packages and pushes the Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
