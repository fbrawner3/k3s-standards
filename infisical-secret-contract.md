# Infisical Secret Contract

Rules for all InfisicalStaticSecret CRDs in this repo. No exceptions.

---

## creationPolicy: Orphan — Always

```yaml
targets:
  - name: <app>-secrets
    namespace: homelab
    kind: Secret
    creationPolicy: Orphan   # ALWAYS Orphan
```

**Never use `Owner`** — Infisical wipes any key in the k8s Secret not present in its project.
If the Helm chart created keys in that Secret first (e.g. generated passwords), Owner destroys them.

**`Merge` does not exist** — the operator only supports `Owner` and `Orphan`. Do not suggest it.

---

## What Goes in Infisical vs Values

| Data type | Where it lives |
|---|---|
| Passwords | Infisical |
| API keys / tokens | Infisical |
| SMTP credentials | Infisical |
| DB connection passwords | Infisical |
| Secret keys / signing keys | Infisical |
| DB host, port, name | values file (env: block) |
| App URLs, ports | values file (env: block) |
| Feature flags | values file (env: block) |
| Admin usernames (non-secret) | values file (env: block) |

If you put non-secret config in Infisical, you force every deploy to depend on Infisical being healthy for config that never needed to be secret.

---

## Consuming Secrets in App Templates

Every key synced by Infisical must be consumed. Preferred method:

```yaml
# bjw-s app-template
controllers:
  main:
    containers:
      main:
        envFrom:
          - secretRef:
              name: <app>-secrets   # matches InfisicalStaticSecret target name
        env:
          # non-secret config stays here
          DB_HOST: "<raiden-ip>"
          TZ: America/Chicago
```

Use `secretKeyRef` only when you need a single key with a different env var name:
```yaml
env:
  MY_ENV_VAR:
    valueFrom:
      secretKeyRef:
        name: <app>-secrets
        key: INFISICAL_KEY_NAME
```

---

## Secret Key Naming — Authentik Exception

`AUTHENTIK_SECRET_KEY` uses **single underscore**. All other Authentik config uses double underscore (`AUTHENTIK_POSTGRESQL__HOST`). Do not "fix" the secret key to double underscore — it will break.

---

## CRD Template

```yaml
apiVersion: secrets.infisical.com/v1beta1
kind: InfisicalStaticSecret
metadata:
  name: <app>-isec
  namespace: homelab
spec:
  infisicalAuthRef:
    name: infisical-auth
    namespace: infisical
  syncOptions:
    refreshInterval: 60s
  sources:
    - projectId: ce308521-e953-4580-9a39-338ba638eca4
      environmentSlug: prod
      secretPath: /<app>
  targets:
    - name: <app>-secrets
      namespace: homelab
      kind: Secret
      creationPolicy: Orphan
```

---

## Verify Secret Synced Before Deploying App

```bash
kubectl get infisicalstaticsecret <app>-isec -n homelab \
  -o jsonpath='{.status.conditions[*].message}{"\n"}'
# Must show: Reconciliation successful

kubectl get secret <app>-secrets -n homelab
# Must exist before app deploy

# Check keys without printing values
kubectl get secret <app>-secrets -n homelab -o jsonpath='{.data}' \
  | python3 -c "import sys,json; [print(k) for k in json.load(sys.stdin)]"
```

---

## Environment Slugs

| Infisical Environment | Slug |
|---|---|
| Production | `prod` |

All CRDs in this repo use `environmentSlug: prod`.

---

## Shared SMTP Secret

Reusable SMTP credentials live in Infisical at `/SMTP` and sync to Kubernetes Secret `smtp-secrets` through `infisical-crds/smtp.yaml`.

Current shared keys:

| Key | Purpose |
|---|---|
| `EMAIL_USERNAME` | Shared SMTP login username |
| `EMAIL_PASSWORD` | Shared SMTP login password |

App templates may consume `smtp-secrets` in addition to their app-specific Secret. Prefer `secretKeyRef` mappings when an app expects different environment variable names:

```yaml
env:
  APP_MAIL_USERNAME:
    valueFrom:
      secretKeyRef:
        name: smtp-secrets
        key: EMAIL_USERNAME
  APP_MAIL_PASSWORD:
    valueFrom:
      secretKeyRef:
        name: smtp-secrets
        key: EMAIL_PASSWORD
```

Keep SMTP host, port, TLS flags, and sender addresses in app template values unless they truly need to be secret.
