# homeserver-monitoring

Lightweight monitoring for the k3s homeserver: Prometheus collects metrics and Grafana shows them at `https://grafana.tilheini.ch`. Users sign in to Grafana through [Dex](https://github.com/Tilusch/homeserver-dex) (GitHub). It's a wrapper Helm chart, deployed by the `monitoring` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd).

```
Chart.yaml       # depends on prometheus-community/prometheus and grafana-community/grafana (pins versions)
values.yaml      # upstream values under `prometheus:` and `grafana:`
renovate.json    # Renovate: chart + GitHub Actions updates
.github/workflows/helm-template.yaml   # CI: renders the chart on every PR
```

## What runs

| Component | Purpose | Exposed |
|---|---|---|
| Prometheus server | Scrapes and stores metrics (15 days, max 4 GB on a 5Gi volume) | No (no login of its own) |
| node-exporter | Host metrics (CPU, memory, disk, network) | No |
| kube-state-metrics | Kubernetes object state (pods, deployments, ...) | No |
| Grafana | Dashboards, Dex login only | `grafana.tilheini.ch` |

This is the plain `prometheus` chart, not `kube-prometheus-stack`, so there is no operator and there are no CRDs. Alertmanager and pushgateway are turned off. Prometheus finds targets through the Kubernetes API, so any pod or service with the `prometheus.io/scrape: "true"` annotation gets scraped.

Grafana comes with a `Prometheus` datasource and a **Homeserver** folder of dashboards: Node Exporter Full and Kubernetes Views (Global, Namespaces, Pods).

## Login

The login form and basic auth are turned off, and Grafana redirects straight to Dex. Dex has no groups, so access is granted by email in `grafana.grafana.ini."auth.generic_oauth".role_attribute_path`:

- listed emails become Grafana admins
- everyone else is refused (`role_attribute_strict`)

To let someone in read-only, extend the expression, for example:

```
contains(['me@example.com'], email) && 'GrafanaAdmin' || contains(['friend@example.com'], email) && 'Viewer' || ''
```

## Secrets

Secrets never go into Git. Grafana reads them from the `grafana-secrets` Secret in the `monitoring` namespace:

| Key | What |
|---|---|
| `admin-user` / `admin-password` | Local Grafana admin. It's a fallback only, because the login form is off |
| `oidc-client-secret` | Same value as `GRAFANA_CLIENT_SECRET` in `dex-secrets` |

1. Add the client secret to Dex, then restart Dex (the `grafana` client is already in homeserver-dex `values.yaml`):
   ```bash
   kubectl -n dex patch secret dex-secrets --type merge -p '{"stringData":{"GRAFANA_CLIENT_SECRET":"'"$(openssl rand -hex 32)"'"}}'
   ```
   ```bash
   kubectl -n dex rollout restart deploy/dex
   ```
2. Create the Grafana secret with the same value:
   ```bash
   kubectl create namespace monitoring
   ```
   ```bash
   kubectl -n monitoring create secret generic grafana-secrets \
     --from-literal=admin-user=admin \
     --from-literal=admin-password="$(openssl rand -hex 24)" \
     --from-literal=oidc-client-secret="$(kubectl -n dex get secret dex-secrets -o jsonpath='{.data.GRAFANA_CLIENT_SECRET}' | base64 -d)"
   ```

## Check

```bash
kubectl -n monitoring get pods,ingress,certificate,pvc
```

All pods should be `Running` and the certificate `READY=True`. Open https://grafana.tilheini.ch. It should send you to GitHub through Dex and land you on the home page.

To look at Prometheus itself (targets, raw queries):

```bash
kubectl -n monitoring port-forward svc/prometheus-server 9090:80
```

Then open http://localhost:9090/targets.

## Troubleshooting

- **Pod `CreateContainerConfigError`:** `grafana-secrets` is missing or a key is misspelled. Check with `kubectl -n monitoring describe pod -l app.kubernetes.io/name=grafana`.
- **"Login failed" / "invalid role" after GitHub:** your GitHub primary email isn't in `role_attribute_path`. The Grafana logs show the email Dex sent.
- **Dex: "Invalid client_secret" or "Unregistered redirect_uri":** `oidc-client-secret` doesn't match `GRAFANA_CLIENT_SECRET`, or Dex wasn't restarted after adding it.
- **Grafana can't reach `dex.tilheini.ch`:** same as in homeserver-dex: the pod must reach Dex through the public IP, or through a CoreDNS rewrite to Traefik.
- **Dashboards missing:** they're downloaded from grafana.com by the `download-dashboards` init container. Check `kubectl -n monitoring logs deploy/grafana -c download-dashboards`.
- **Logs:** `kubectl -n monitoring logs deploy/grafana` and `kubectl -n monitoring logs deploy/prometheus-server -c prometheus-server`

## Local preview

```bash
helm dependency update
```
```bash
helm template monitoring . -n monitoring
```

Commit `Chart.lock`. `charts/*.tgz` is git-ignored.

## Upgrading

Renovate opens a pull request when a new chart is out. To upgrade by hand, bump `version` under `dependencies` in `Chart.yaml`, run `helm dependency update`, then commit and push. To update a dashboard, bump its `revision` in `values.yaml`.
