# Security & Hardened Architecture

Modern hardened Kubernetes clusters prioritize workload security and least privilege by enforcing strict runtime constraints. The Argo CD wrapper chart in [`deploy/helm/`](../deploy/helm/) is configured to run all Argo CD and Redis HA components under Kubernetes **Pod Security Standards (PSS) `restricted`** enforcement on Talos Linux without requiring host access or root privileges.

Argo CD components use the Docker Hardened Image `dhi.io/argocd:3.6.7-debian13`, which runs as non-root. The chart also references the out-of-band `dhi-registry` pull Secret. Redis HA and HAProxy use their own images.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile:

- **Namespace Enforcement**: Label the `argocd` namespace with `pod-security.kubernetes.io/enforce=restricted`.
- **Must Run As Non-Root**: Global pod security context and every component container context enforce `runAsNonRoot: true`.
- **Read-Only Root Filesystem**: All Argo CD components (`controller`, `server`, `repoServer`, `applicationSet`, `notifications`) as well as `redis-ha` and its `haproxy` proxy enforce `readOnlyRootFilesystem: true`.
- **Drop All Capabilities**: Every container explicitly drops all Linux capabilities (`capabilities.drop: ["ALL"]`).
- **Disallow Privilege Escalation**: Every container sets `allowPrivilegeEscalation: false`.
- **RuntimeDefault Seccomp**: Pod and container security contexts enforce `seccompProfile: { type: RuntimeDefault }`.
- **Authentication & RBAC**:
  - Local `admin` account is disabled (`admin.enabled: false`).
  - Built-in `dex` is disabled (`dex.enabled: false`); Argo CD authenticates directly against Zitadel via OIDC with **PKCE** (`enablePKCEAuthentication: true`), avoiding any OIDC client secret in the cluster.
  - Default RBAC policy is `role:readonly` (`policy.default: role:readonly`), with administrative access granted only to the `argocd-admins` group claim (`g, argocd-admins, role:admin`).
- **Secret Hygiene**: Forgejo repository tokens and webhook secrets are never committed to Git and are provisioned out-of-band or via External Secrets Operator.

### Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | Configured in `global.securityContext` and shared `&containerSecurityContext` anchor in `deploy/helm/values.yaml` |
| **Argo CD Image** | Hardened, non-root runtime image | `dhi.io/argocd:3.6.7-debian13`; pull credentials are supplied by the `dhi-registry` Secret |
| **Read-Only Root FS** | Immutable container filesystem | `readOnlyRootFilesystem: true` across all Argo CD controllers, server, `redis-ha`, and `haproxy` |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` on all containers |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | Configured on all containers |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` globally and per container |
| **Authentication** | No static local admin or unnecessary secrets | `admin.enabled: false`, `dex.enabled: false`, Zitadel OIDC with PKCE |
| **Authorization** | Least-privilege RBAC default | `policy.default: role:readonly`; `argocd-admins` mapped to `role:admin` |
| **Secret Scanning** | Prevent credential leaks in Git | `betterleaks` in `hk.pkl` and `.github/workflows/security.yml` |
| **IaC Misconfig Scanning** | Static policy checks in CI & hooks | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| **Workflow Security** | Audit GitHub Actions workflows | `zizmor` in `hk.pkl` and `.github/workflows/security.yml` |
