# Deployment Methods

This repository keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for installing and configuring **Argo CD** in the homelab Kubernetes cluster at **https://argo.joeckr.dev**. Argo CD components use Docker Hardened Images (`dhi.io/argocd:3.6.7-debian13`); the Redis HA dependency uses its own images.

`deploy/helm/` is a thin wrapper around the upstream [`argo-cd`](https://github.com/argoproj/argo-helm/tree/main/charts/argo-cd) Helm chart plus a Gateway API `HTTPRoute` ([`deploy/helm/templates/httproute.yaml`](../deploy/helm/templates/httproute.yaml)).

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Talos Kubernetes cluster (`argocd` namespace, PSS `restricted`) |

---

## Prerequisites

- **Talos Kubernetes cluster**: No host access is needed; all Argo CD components run as ordinary unprivileged pods.
- **Traefik with Gateway API**: Installed with Gateway API enabled and an existing `Gateway` (configure `httpRoute.gateway.*` in [`deploy/helm/values.yaml`](../deploy/helm/values.yaml)).
- **Longhorn**: Installed with a `longhorn` `StorageClass` for Redis HA persistence.
- **Cloudflare Tunnel**: Public hostname `argo.joeckr.dev` pointing at the Traefik service (e.g., `http://traefik.traefik.svc:80`). TLS terminates at Cloudflare; `argocd-server` runs with `server.insecure: true`.
- **Zitadel OIDC Application**: A Zitadel **User Agent / Web** application using the **PKCE** auth method (no client secret) with:
  - Redirect URI: `https://argo.joeckr.dev/auth/callback`
  - Post-logout URI: `https://argo.joeckr.dev`
  - Roles/groups claim included in the ID token (in Zitadel, enable "Add user roles to ID token" and map the role `argocd-admins`).
  - Set `issuer` and `clientID` under `argo-cd.configs.cm.oidc.config` in [`deploy/helm/values.yaml`](../deploy/helm/values.yaml).
- **DHI registry credentials**: Provide credentials with permission to pull from `dhi.io` as the `dhi-registry` Secret in the `argocd` namespace. The chart references this Secret for Argo CD component images; do not commit registry credentials.

---

## Kubernetes via Helm (`deploy/helm/`)

### 1. Create and Harden the Namespace

Create the `argocd` namespace and enforce the `restricted` Pod Security Standard:

```sh
kubectl create namespace argocd
kubectl label namespace argocd pod-security.kubernetes.io/enforce=restricted
```

Provision the registry pull secret out-of-band (or through External Secrets Operator):

```sh
kubectl -n argocd create secret docker-registry dhi-registry \
  --docker-server=dhi.io \
  --docker-username=<username> \
  --docker-password=<access-token>
```

### 2. Lint, Render, and Install

```sh
# Build chart dependencies and lint
mise run helm-l

# Render manifests locally to rendered.yaml for inspection
mise run helm-t

# Install or upgrade Argo CD in the argocd namespace
mise run helm-i
# runs: helm dependency build deploy/helm/
#       helm upgrade --install argocd deploy/helm/ --namespace argocd --create-namespace
```

### 3. Uninstall

```sh
mise run helm-u
# runs: helm uninstall argocd --namespace argocd
```

---

## Forgejo Integration

Secrets are never committed to Git. Create them out-of-band in the `argocd` namespace (or manage them via External Secrets Operator):

```sh
# Repository credentials (use a read-only Forgejo token)
kubectl -n argocd create secret generic forgejo-repo \
  --from-literal=type=git \
  --from-literal=url=https://forgejo.joeckr.dev \
  --from-literal=username=argocd \
  --from-literal=password=<token>
kubectl -n argocd label secret forgejo-repo argocd.argoproj.io/secret-type=repo-creds
```

For push-triggered syncs, add a Forgejo webhook (Gogs type) pointing to `https://argo.joeckr.dev/api/webhook` and store the shared secret under the `webhook.gogs.secret` key of the `argocd-secret` Secret.

---

## Operational Notes

- **Redis HA replicas**: `redis-ha` runs with a single replica (`replicas: 1`) to suit a small homelab cluster and persists to a `2Gi` `longhorn` PVC; raise `replicas` for multi-node HA.
- **Break-glass access**: With local admin disabled (`admin.enabled: false`), ensure your Zitadel user carries the `argocd-admins` role before first login, otherwise you only receive `role:readonly`. For break-glass recovery, temporarily set `admin.enabled: true`.
- **Dependency updates**: Run `mise run helm-d` (`helm dependency build deploy/helm/`) after bumping the upstream `argo-cd` dependency in [`deploy/helm/Chart.yaml`](../deploy/helm/Chart.yaml).

For full validation steps, see [Testing & Validation](testing.md).
