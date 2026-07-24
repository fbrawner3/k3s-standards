# Migration Gate — Required Steps Before Any Service Deploy

Every service must pass all gates before deploying to the cluster. No exceptions.

---

## Gate 1 — Secret Contract

- [ ] InfisicalStaticSecret CRD exists for this app in `k3s-proposed/infisical-crds/`
- [ ] All required secrets entered in Infisical UI at correct path and environment (`prod`)
- [ ] `creationPolicy: Orphan` — never Owner, never Merge
- [ ] Secret keys in Infisical match exactly what the app env vars expect (case-sensitive)
- [ ] Non-secret config (host, port, URLs) is in values file, NOT in Infisical

Verify CRD applied and secret synced:
```bash
kubectl apply -f k3s-proposed/infisical-crds/<app>.yaml
kubectl get infisicalstaticsecret <app>-isec -n homelab -o jsonpath='{.status.conditions[*].message}{"\n"}'
kubectl get secret <app>-secrets -n homelab
```

Check key names without printing values:
```bash
kubectl get secret <app>-secrets -n homelab -o jsonpath='{.data}' | python3 -c "import sys,json; [print(k) for k in json.load(sys.stdin)]"
```

---

## Gate 2 — Render Check

No Rancher. Render locally before any deploy.

```bash
helm template <app> <chart-path-or-repo> \
  --values k3s-proposed/helm/<app>-values.yaml \
  --namespace homelab 2>&1 | tee /tmp/<app>-render.yaml

# Must have no errors. Check:
grep -i "error\|nil pointer\|wrong type\|invalid" /tmp/<app>-render.yaml
```

For app-templates (bjw-s chart):
```bash
helm template <app> bjw-s/app-template \
  --values k3s-proposed/app-templates/<app>/values.yaml \
  --namespace homelab 2>&1 | tee /tmp/<app>-render.yaml
```

Server-side dry-run is mandatory before every deploy:
```bash
kubectl apply --dry-run=server -f /tmp/<app>-render.yaml
```

Do not deploy if server dry-run reports invalid NodePort, forbidden sysctls, rejected securityContext, missing PVCs, invalid CRDs, or any other API admission error.

Do not set pod-level `securityContext.sysctls` in app-template values unless the exact sysctls are already allowed by cluster policy. Prefer an init container for host/kernel setup, or document and approve the cluster policy change first.

---

## Gate 3 — Workload Kinds Check

Rendered manifest must contain Deployment (or StatefulSet). No Deployment = no pods.

```bash
grep '^kind:' /tmp/<app>-render.yaml
```

Required kinds present:
- [ ] `Deployment` or `StatefulSet`
- [ ] `Service`
- [ ] `PersistentVolumeClaim` (if app has persistence)

Missing Deployment = chart has a gating condition not satisfied. Fix values before proceeding.

---

## Gate 4 — Service Name Check

bjw-s app-template: service name = `<helm-release-name>-<service-key>`.
`helm install vaultwarden` + `service.main` → service `vaultwarden-main`.

Official charts: check with `helm template | grep 'kind: Service' -A5`.

Record expected service name here before deploy:
```
Expected service name: ________________________
```

Any other app that calls this service must use this exact name (or full DNS: `<name>.homelab.svc.cluster.local`).

---

## Gate 5 — Runtime Env Check

After deploy, before calling app working:

```bash
# Confirm secret keys injected
kubectl exec -n homelab deploy/<app>-main -- env | grep -i <key_prefix>

# Confirm no startup crash loop
kubectl get pods -n homelab
kubectl describe pod -n homelab -l app.kubernetes.io/name=<app>

# Check logs for startup errors
kubectl logs -n homelab deploy/<app>-main --since=2m
```

If pods are being rejected or recreated repeatedly, immediately stop the controller before investigating:
```bash
kubectl scale deploy/<app>-main -n homelab --replicas=0
```

Do not leave a failing ReplicaSet active while debugging admission errors such as `SysctlForbidden`, invalid NodePort ranges, image pull failures, or PVC attach failures.

---

## Gate 6 — Acceptance Test

Minimum test before marking migration done:
- [ ] Pod running, not restarting
- [ ] App responds on its ClusterIP port (exec curl from within cluster or use port-forward)
- [ ] If app has login: confirm login works
- [ ] If app has DB: confirm data visible / not empty

```bash
kubectl port-forward -n homelab svc/<app>-main <local-port>:<app-port>
# then hit http://localhost:<local-port> in browser
```

---

## Gate 7 — Traefik IngressRoute (.fndhome)

Every service with a `.fndhome` hostname needs a Traefik IngressRoute. No NPM for k3s services.

- [ ] Add route to `k3s-proposed/ingress/fndhome-routes.yaml`
- [ ] DNS A record in Technitium → `<k3s-node-ip>`
- [ ] Remove NPM proxy host for this service if one exists

IngressRoute template:
```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: <app>-fndhome
  namespace: homelab
spec:
  entryPoints:
    - web
  routes:
    - match: Host(`<app>.fndhome`)
      kind: Rule
      services:
        - name: <service-name>
          port: <port>
```

Apply:
```bash
kubectl apply -f ~/ingress/fndhome-routes.yaml
```

`.brawnandmoore.com` external URLs → Pangolin only, not Traefik.

---

## Gate 8 — Rollback Checkpoint

Record before every deploy:
```
Previous helm revision: ________________________
```

Rollback command:
```bash
helm rollback <app> <revision> -n homelab
# revision 0 = previous
helm rollback <app> 0 -n homelab
```

For app-templates deployed outside Helm (kubectl apply):
```bash
kubectl rollout undo deployment/<app>-main -n homelab
```

---

## Shortcut — Gate Summary Checklist

```
App: _______________
Date: _______________

[ ] Gate 1: Secret synced, keys verified
[ ] Gate 2: helm template renders with zero errors and server dry-run passes
[ ] Gate 3: Deployment kind present in render
[ ] Gate 4: Service name documented
[ ] Gate 5: Runtime env confirmed post-deploy
[ ] Gate 6: App responds and passes acceptance test
[ ] Gate 7: Traefik IngressRoute applied, DNS → <k3s-node-ip>, NPM entry removed
[ ] Gate 8: Rollback revision recorded
```
