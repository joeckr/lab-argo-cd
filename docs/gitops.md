# GitOps with Argo CD

This repository packages **Argo CD** as a hardened wrapper Helm chart under [`deploy/helm/`](../deploy/helm/), published to GHCR as an OCI Helm chart on every semantic release. Argo CD workloads use `dhi.io/argocd:3.6.7-debian13`.

```text
Cloudflare Tunnel (https://argo.joeckr.dev, TLS termination)
  │
  ▼  Traefik Kubernetes Gateway
HTTPRoute (deploy/helm/templates/httproute.yaml -> argocd-server:80)
  │
  ▼  Argo CD (DHI image, argocd namespace, PSS restricted)
  ├── Auth: Zitadel OIDC (PKCE, argocd-admins -> role:admin)
  ├── State: redis-ha (Longhorn 2Gi PVC)
  └── Git: Forgejo (https://forgejo.joeckr.dev + Gogs push webhooks)
```

---

## 1. Ingress & External Access

- [`deploy/helm/templates/httproute.yaml`](../deploy/helm/templates/httproute.yaml) creates a `gateway.networking.k8s.io/v1` `HTTPRoute` binding `argo.joeckr.dev` to `argocd-server:80` through the configured Traefik `Gateway` (`traefik/traefik-gateway`).
- TLS terminates at Cloudflare Tunnel, so `argo-cd.configs.params.server.insecure` is set to `true`.

---

## 2. Forgejo Repositories & Webhooks

Argo CD syncs GitOps repositories hosted on Forgejo (`https://forgejo.joeckr.dev`) using credential templates stored out-of-band as Kubernetes `Secret` resources:

- **Repository credentials**: Label a `Secret` with `argocd.argoproj.io/secret-type=repo-creds` containing `type=git`, `url=https://forgejo.joeckr.dev`, `username`, and a read-only token as `password`.
- **Push webhooks**: Configure a Gogs-type webhook in Forgejo targeting `https://argo.joeckr.dev/api/webhook` and populate `webhook.gogs.secret` in `argocd-secret` so pushes reconcile immediately without waiting for the default polling interval.

---

## 3. Out-of-Band Secrets & External Secrets Operator (ESO)

Secrets are **never committed to Git**. Create them out-of-band during bootstrap or sync them into the `argocd` namespace using External Secrets Operator:

| Secret Name | Keys | Label / Consumer |
|---|---|---|
| `dhi-registry` | Docker registry credentials | Image pulls from `dhi.io` (referenced by `global.imagePullSecrets`) |
| `forgejo-repo` | `type`, `url`, `username`, `password` | Label `argocd.argoproj.io/secret-type=repo-creds` (Argo CD repo credentials) |
| `argocd-secret` | `webhook.gogs.secret` | Forgejo (Gogs-compatible) webhook signature verification |

Because Zitadel authentication uses OIDC with **PKCE** (`enablePKCEAuthentication: true`), no OIDC client secret needs to be stored in the cluster.

---

## 4. Consuming the Published OCI Helm Chart

Releases merged to `main` automatically package and publish [`deploy/helm/`](../deploy/helm/) to GHCR (`oci://ghcr.io/joeckr/charts/argo-cd-homelab`), allowing Argo CD itself (self-management) or another GitOps controller to track semantic releases directly:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: argocd
  namespace: argocd
spec:
  project: default
  source:
    repoURL: ghcr.io/joeckr/charts
    chart: argo-cd-homelab
    targetRevision: "0.1.0"
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
```
