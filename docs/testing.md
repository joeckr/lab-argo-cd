# Testing & Validation Process

Because Argo CD is a multi-controller Kubernetes-native application, validation focuses on static linting/security scanning, Helm chart rendering, and live Kubernetes cluster verification.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Stage 1: Static Checks  │ ──> │ Stage 2: Helm Render    │ ──> │ Stage 3: K8s Cluster    │
│ Linters & IaC security  │     │ Chart lint & template   │     │ Live Helm verification  │
│ (hk / trivy-config)     │     │ (helm-l / helm-t)       │     │ (helm-i / kubectl)      │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Stage 1: Static Checks (`hk` & Trivy)

Run all linters, secret scans, Helm lint, and Trivy IaC misconfiguration checks locally:

```sh
mise run hk
mise run trivy-config
mise run trivy-fs
```

---

## Stage 2: Helm Linting & Template Rendering

Build upstream chart dependencies, lint the wrapper chart, and inspect the rendered manifests in `rendered.yaml`:

```sh
# Build upstream argo-cd dependency and lint deploy/helm/
mise run helm-l

# Render full manifests to rendered.yaml (gitignored)
mise run helm-t
```

Verify that `rendered.yaml` contains:
- The `HTTPRoute` targeting `argocd-server:80` on `argo.joeckr.dev`.
- Argo CD component containers using `dhi.io/argocd:3.6.7-debian13` and the `dhi-registry` image pull Secret.
- Hardened `securityContext` fields (`runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `RuntimeDefault` seccomp) across all workloads.
- `redis-ha` with `storageClass: longhorn`.

---

## Stage 3: Cluster Deployment & Verification on Kubernetes

### 1. Cluster Prerequisites & Namespace Labels

Ensure `kubectl` targets your homelab cluster and the `argocd` namespace enforces the `restricted` Pod Security Standard:

```sh
kubectl config current-context
kubectl create namespace argocd
kubectl label namespace argocd pod-security.kubernetes.io/enforce=restricted
kubectl get ns argocd --show-labels
```

### 2. Deploying to the Cluster

Install or upgrade the Helm chart release:

```sh
mise run helm-i
```

### 3. Verifying PSS Compliance, Storage, & Ingress

Check pod health, PVC binding, and Gateway API routing:

```sh
# Verify all Argo CD and Redis HA pods are Ready under restricted PSS
kubectl -n argocd get pods
kubectl -n argocd get events --sort-by='.lastTimestamp'

# Verify Longhorn PVC is bound for redis-ha
kubectl -n argocd get pvc

# Verify HTTPRoute is accepted by the Traefik Gateway
kubectl -n argocd get httproute argocd-server -o yaml
```

> [!TIP]
> If the `argocd` namespace enforces the `restricted` Pod Security Standard and any pod specification is non-compliant, `kubectl -n argocd get events` or `kubectl -n argocd describe pod` will report admission errors from the `pod-security` admission controller.

Check server logs or test locally via port-forwarding before verifying Cloudflare Tunnel + Zitadel OIDC at `https://argo.joeckr.dev`:

```sh
kubectl -n argocd logs deployment/argocd-server -f
kubectl -n argocd port-forward svc/argocd-server 8080:80
```

### 4. Uninstalling from the Cluster

When tearing down a test installation:

```sh
mise run helm-u
```
