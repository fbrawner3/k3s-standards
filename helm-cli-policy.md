# Helm CLI Policy

Rancher is uninstalled. Helm CLI is the sole deployment authority.

---

## Deploy Workflow

```
1. Edit values file locally (Windows workstation)
2. helm template — render and verify locally
3. scp values file to navia
4. helm upgrade --install on navia
```

Never edit values files on navia directly and re-run — changes will not be in the repo.

---

## Standard Deploy Command

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml   # required every shell, or add to ~/.bashrc

helm upgrade --install <app> <chart> \
  --namespace homelab \
  --create-namespace \
  --version <pinned-version> \
  --values /home/deploy-user/<app>-values.yaml \
  --timeout 5m
```

No `--wait` — it causes rollback on template errors, hiding the actual problem.
No `--atomic` — same reason.

If deploy fails, check what rendered:
```bash
helm get manifest <app> -n homelab | grep '^kind:'
```

---

## SCP Values File

```bash
# From Windows workstation (adjust path as needed)
scp k3s-proposed/helm/<app>-values.yaml deploy-user@<k3s-node-ip>:~/
# or for app-templates
scp k3s-proposed/app-templates/<app>/values.yaml deploy-user@<k3s-node-ip>:~/<app>-values.yaml
```

---

## KUBECONFIG — Permanent Fix

Add to `/home/deploy-user/.bashrc` on navia:
```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
```

Without this, every new shell requires `export KUBECONFIG=...` or all kubectl/helm commands fail with "cluster unreachable."

---

## Helm Repo Setup (navia)

```bash
# bjw-s app-template (for app-templates/)
helm repo add bjw-s https://bjw-s-labs.github.io/helm-charts
helm repo update

# Official charts (add as needed per app)
helm repo add gitea-charts https://dl.gitea.com/charts/
helm repo add immich https://immich-app.github.io/immich-charts
helm repo add nextcloud https://nextcloud.github.io/helm/
helm repo add authentik https://charts.goauthentik.io
helm repo update
```

---

## Service Name Reference

bjw-s app-template service naming: `<helm-release-name>-<service-key>`

| Helm release name | Service key | Service DNS name |
|---|---|---|
| `redis` | `main` | `redis` |
| `vaultwarden` | `main` | `vaultwarden-main` |
| ~~`mealie`~~ | DECOMMISSIONED | replaced by Nextcloud Cookbook |

Always verify after deploy:
```bash
kubectl get svc -n homelab
```

---

## Helm Service Names — Official Charts

Official charts (gitea, immich, nextcloud) generate compound names from release + subchart.
Always `kubectl get svc -n homelab` before assuming any service name.

---

## Rollback

```bash
helm history <app> -n homelab          # list revisions
helm rollback <app> <revision> -n homelab
helm rollback <app> 0 -n homelab       # previous revision shorthand
```

---

## NodePort Allocation — Pangolin-Exposed Services

Kirara (Newt tunnel connector) cannot reach ClusterIP services. Any app exposed through Pangolin to `*.brawnandmoore.com` requires a NodePort service.

**Reserved range**: `30900–30999` for Pangolin-exposed services.
**k3s NodePort range**: `30000–32767`.

**Before assigning any NodePort:**
```bash
kubectl get svc -A | grep <candidate-port>
```

Must return empty before using that port.

| NodePort | App | Service | External URL |
|---|---|---|---|
| 30900 | authentik | outpost (port 9000) | auth.brawnandmoore.com |
| 30905 | vaultwarden | HTTP (port 80) | vault.brawnandmoore.com |
| 30910 | syncthing | web UI (port 8384) | internal only |
| 30915 | it-tools | HTTP (port 80) | it-tools.brawnandmoore.com |
| 30920 | node-red | HTTP (port 1880) | internal only |
| 30925 | family-portal | HTTP (port 80) | family.brawnandmoore.com |
| 30930 | actual | HTTP (port 5006) | budget.brawnandmoore.com |
| 30935 | surmai | HTTP (port 8080) | travel.brawnandmoore.com |
| 30940 | dailytxt | HTTP (port 80) | diary.brawnandmoore.com |
| ~~30945~~ | ~~mealie~~ | DECOMMISSIONED | recipes.brawnandmoore.com |
| 30950 | nocobase | HTTP (port 80) | cmdb.brawnandmoore.com |
| 30955 | outline | HTTP (port 3000) | kb.brawnandmoore.com |
| 30960 | n8n | HTTP (port 5678) | n8n.brawnandmoore.com |
| 30965 | wordpress | HTTP (port 80) | future WordPress route |
| 30970 | termix | HTTP (port 8080) | terminal.brawnandmoore.com |
| 30975 | onlyoffice | HTTP (port 80) | office.brawnandmoore.com |
| 30980 | jellyfin | HTTP (port 8096) | video.brawnandmoore.com |
| 30985 | filebrowser | HTTP (port 80) | uploads.brawnandmoore.com |
| 30990 | tdarr | HTTP (port 8265) | internal only |
| 30995 | gitea | HTTP (port 3000) | git.brawnandmoore.com |
| 30996 | gitea | SSH (port 22) | git SSH test path |
| 30997 | nextcloud | HTTP (port 80) | nextcloud.brawnandmoore.com |
| 30998 | immich | HTTP (port 2283) | photos.brawnandmoore.com |
| 30999 | bookstack | HTTP (port 8080) | notes.brawnandmoore.com |


## NodePort Allocation - Non-HTTP Ingest Services

| NodePort | App | Service | External URL |
|---|---|---|---|
| 31935 | mediamtx | RTMP ingest (service/container port 1935) | cbc-rtmp.geekygramps.com:1935 via router/NAT |
| 51820 | wg-easy | WireGuard UDP (service/container port 51820) | Intentionally outside default range for WireGuard compatibility |
**Rules:**
- Internal-only `*.fndhome` services do NOT need NodePort — Traefik ingress handles those.
- Every NodePort must be unique cluster-wide, not just per-namespace.
- Document every allocation in this table before deploying.
- Ports outside `30000-32767` are exceptions and require k3s service NodePort range support before apply.
