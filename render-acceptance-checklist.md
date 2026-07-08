# Render and Acceptance Checklist

Run these commands in order. Do not deploy until render passes clean.

---

## Step 1 — Render

### Official Helm chart:
```bash
helm template <app> <repo>/<chart> \
  --version <pinned-version> \
  --values ~/<app>-values.yaml \
  --namespace homelab \
  2>&1 | tee /tmp/<app>-render.yaml
```

### bjw-s app-template:
```bash
helm template <app> bjw-s/app-template \
  --values ~/<app>-values.yaml \
  --namespace homelab \
  2>&1 | tee /tmp/<app>-render.yaml
```

---

## Step 2 — Check for Errors

```bash
grep -iE "error|nil pointer|wrong type|invalid memory|may not contain" /tmp/<app>-render.yaml
```

Zero output = clean. Any output = fix before proceeding.

---

## Step 3 — Verify Deployment Rendered

```bash
grep '^kind:' /tmp/<app>-render.yaml
```

Must contain `Deployment` or `StatefulSet`. If missing, chart has a gating condition.
Common cause: `server.enabled: null` or `worker.enabled: null` — null = false in Go templates.

---

## Step 4 — Check Service Names

```bash
grep -A5 'kind: Service' /tmp/<app>-render.yaml | grep 'name:'
```

Record these before deploying. Any app that calls this service must use this exact name.

---

## Step 4.5 — Server Dry-Run

```bash
kubectl apply --dry-run=server -f /tmp/<app>-render.yaml
```

This must pass before `helm upgrade --install`.

Stop and fix the values if dry-run catches:
- invalid NodePort range
- forbidden sysctls
- rejected securityContext
- missing namespaces, PVCs, or CRDs
- any other API admission error

---

## Step 5 — Deploy

```bash
helm upgrade --install <app> <chart> \
  --namespace homelab \
  --version <pinned-version> \
  --values ~/<app>-values.yaml \
  --timeout 5m
```

---

## Step 6 — Post-Deploy Verification

```bash
# Pods running
kubectl get pods -n homelab

# Services exist
kubectl get deploy,sts,svc,pvc,ingress -n homelab

# Describe pod if not Running
kubectl describe pod -n homelab -l app.kubernetes.io/name=<app>

# Logs
kubectl logs -n homelab deploy/<app>-main --since=2m
```

---

## Step 7 — Confirm Secret Injected

```bash
# Confirm env var present (don't print value)
kubectl exec -n homelab deploy/<app>-main -- env | grep -i <KEY_PREFIX> | cut -d= -f1
```

---

## Step 8 — Smoke Test via Port-Forward

```bash
kubectl port-forward -n homelab svc/<app>-main <local-port>:<app-port>
# Hit http://localhost:<local-port> in browser
```

---

## Step 9 — Rollout Restart (config change after deploy)

`helm upgrade --force` does NOT restart pods. Use:
```bash
kubectl rollout restart deployment/<app>-main -n homelab
kubectl rollout status deployment/<app>-main -n homelab
```

---

## Step 10 — Rollback

```bash
helm history <app> -n homelab
helm rollback <app> 0 -n homelab   # 0 = previous revision
```
