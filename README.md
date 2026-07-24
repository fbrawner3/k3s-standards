# K3s Proposed Manifests

## Status: DRAFT - Do not deploy until k3s cluster + Infisical are running

## Prerequisites (in order)

1. k3s cluster up (Navia, Chiori, Shenhe)
2. Ceph StorageClass `ceph-rbd` configured
3. NFS CSI driver installed (for Zhongli volumes)
4. MetalLB installed — apply `infra/metallb-pool.yaml` (verify IP range against router DHCP)
5. cert-manager installed — apply `infra/cert-manager-issuers.yaml` (fill in DNS provider)
6. **Infisical deployed and all secrets migrated** (first pod, before any app migrations)
7. Confirm Ningguang IP on Raiden (`<raiden-ip>`)

## Structure

```text
namespace.yaml          # homelab namespace
infra/                  # Cluster-level: MetalLB pool, cert-manager issuers
nfs-volumes/            # PV/PVC pairs for Zhongli NFS mounts
backup/                 # Restic/Backrest CronJob templates for PVC backup
app-templates/          # Canonical app-template values for simple apps
helm/                   # Canonical Helm values files for complex/platform apps
legacy-kompose/         # Reference-only kompose export; do not deploy directly
```

## Apps - App Templates

| Service | Notes |
|---------|-------|
| redis | Consolidated Redis for all apps (Gitea, Immich, Nextcloud, Infisical, Outline) — deployed alongside Infisical in Phase 2 |
| ~~outline-redis~~ | **REMOVED** — consolidated into `redis` |
| ~~nextcloud-redis~~ | **REMOVED** — consolidated into `redis` |
| anythingllm | `JWT_SECRET` via Infisical |
| homepage | k8s API integration; apply `rbac.yaml` before deploying |
| termix | SSH keys at `/kaveh_volumes/termix_data/termix_key` — see values.yaml for kubectl command |
| actual | Authentik OIDC configured |
| it-tools | Stateless, no PVC |
| ~~mealie~~ | **DECOMMISSIONED** — replaced by Nextcloud Cookbook |
| n8n | Credentials via Infisical |
| node-red | Stateful app-template deployment |
| speedtest | `APP_KEY` via Infisical |
| wordpress | DB on Yelan (MariaDB, <yelan-ip>) |
| outline | Secrets via Infisical |
| nocobase | DB on Ningguang (PostgreSQL) |
| appsmith | Internal app/frontend builder at `build.fndhome`; MongoDB on Albedo; shared SMTP via `smtp-secrets` |
| mathesar | Planned replacement for NocoDB at `tables.fndhome`; metadata DB on Ningguang |
| nocodb | Superseded table builder; retain until Mathesar validates CMDB access |
| wg-easy | WireGuard VPN UI at `wg-each.fndhome`; UDP NodePort `51820` |
| dailytxt | Secrets via Infisical |
| tdarr | AMD GPU via hostPath `/dev/dri/renderD128`; media via `zhongli-media` PVC |
| mediamtx | RTMP ingest on NodePort `31935`; recordings directly to `zhongli-media` raw subpath; Tdarr rescan hook |
| jellyfin | Media via `zhongli-media` PVC (read-only); AMD GPU hostPath |
| filebrowser | Zhongli NFS media mounts |
| surmai | Admin password via Infisical |
| syncthing | LoadBalancer for sync ports |
| onlyoffice | `JWT_SECRET` via Infisical |
| app-builder | nginx static site; copy HTML to PVC before deploy |
| family-portal | nginx static site; `nginx-configmap.yaml` must be applied before deploy |
| vaultwarden | `ADMIN_TOKEN` via Infisical |

## Apps - Helm Charts

| Service | Chart | Notes |
|---------|-------|-------|
| Infisical | infisical-helm-charts/infisical-standalone | First pod deployed; run `helm search repo` to pin version |
| Authentik | authentik/authentik | k3s Helm deployment. External DB on Ningguang. No Redis required (2025.4+ uses PostgreSQL for sessions). See `helm/authentik-values.yaml`. Migration runbook: `ai-obsidian/90-Runbooks/RB-001-authentik-db-migration.md` |
| Immich | bjw-s/app-template | External DB on Ningguang + shared Redis `redis:6379` + `immich-library` NFS PVC |
| Nextcloud | nextcloud/nextcloud | External DB on Ningguang + `nextcloud-redis`. **Data migration required**: Nextcloud files are on Thoma local disk (`/thoma_volumes/nextcloud`) — must copy to Ceph PVC before cutover |
| Gitea | gitea-charts/gitea | External DB on Ningguang + `redis-kaveh` cache |

## NFS Volumes (Zhongli <zhongli-ip>) — Verified from /etc/exports

| PVC | Export Path | Used By |
|-----|-------------|---------|
| immich-library | `/volume1/photos` | Immich |
| zhongli-media | `/volume1/media` | tdarr, jellyfin, mediamtx (subdirs: raw, video, podcast, archive) |
| zhongli-backups | `/volume1/backups` | Backrest CronJob PVC backup |

`/volume1/files` export exists and is mounted on Thoma, but has no confirmed k3s consumer.
`/volume1/pve-ha` export exists but has no k3s consumer — omitted.

## PVC Backup

k3s PVC data is backed up via restic CronJobs to the Zhongli backup repository.
See `backup/` directory for templates. Apply `backup/restic-secret.yaml` first.
Break-glass procedure: `ai-obsidian/90-Runbooks/RB-002-infisical-break-glass.md`

## Legacy Kompose Export

`legacy-kompose/` is the first-pass `kompose` conversion from Docker Compose.
Retained for comparison and reference only. Do not deploy directly.

## Secrets

All application secrets must be sourced from Infisical before app migration.
Do not create long-lived app Secrets manually — use the InfisicalSecret operator pattern.

## Special Notes

- `tdarr-node` runs inside the Tdarr pod with AMD GPU access via hostPath `/dev/dri`. No device plugin required.
- `mediamtx` records RTMP ingest directly into `zhongli-media` raw storage and calls Tdarr Scan Find New when a stream ends. Public RTMP should map `cbc-rtmp.geekygramps.com:1935` to k3s node `<k3s-node-ip>:31935`.
- `syncthing` needs a dedicated LoadBalancer IP from the MetalLB pool.
- `family-portal` nginx-configmap.yaml must be applied before the pod is deployed.
- All Ceph PVCs assume StorageClass `ceph-rbd` — confirm the name matches the cluster.
- Helm chart versions: run `helm search repo <chart>` before each install to pin `--version`.
