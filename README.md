# homeserver-monitoring

Lightweight monitoring for the k3s homeserver: kube-prometheus-stack (Prometheus Operator) collects metrics and Grafana shows them at `https://grafana.tilheini.ch`. Users sign in to Grafana through [Dex](https://github.com/Tilusch/homeserver-dex) (GitHub). It's a wrapper Helm chart, deployed by the `monitoring` Application in [homeserver-argocd](https://github.com/Tilusch/homeserver-argocd). That Application uses `ServerSideApply=true`, because the operator's CRDs are too big for a normal apply.

```
Chart.yaml       # depends on prometheus-community/kube-prometheus-stack and grafana-community/grafana (pins versions)
values.yaml      # upstream values under `kube-prometheus-stack:` and `grafana:`
renovate.json    # Renovate: chart + GitHub Actions updates
.github/workflows/helm-template.yaml   # CI: lints and renders the chart and checks the rules on every PR
```

## What runs

| Component | Purpose | Exposed |
|---|---|---|
| Prometheus Operator | Turns ServiceMonitors and PodMonitors into scrape config | No |
| Prometheus | Scrapes and stores metrics (15 days, max 4 GB on a 5Gi volume) | No (no login of its own) |
| node-exporter | Host metrics (CPU, memory, disk, network) | No |
| kube-state-metrics | Kubernetes object state (pods, deployments, ...) | No |
| Grafana | Dashboards, Dex login only | `grafana.tilheini.ch` |

Alertmanager, the default alert rules and the chart's own Grafana are turned off. So are the controller-manager, scheduler, kube-proxy and etcd monitors, because k3s runs those inside its own binary.

Grafana comes with a `Prometheus` datasource and a **Homeserver** folder of dashboards: Node Exporter Full and Kubernetes Views (Global, Namespaces, Pods).

## Scraping an app

Prometheus picks up every ServiceMonitor and PodMonitor in every namespace, with no special label (`serviceMonitorSelectorNilUsesHelmValues` and `podMonitorSelectorNilUsesHelmValues` are `false`). Many charts have a `serviceMonitor.enabled` value for this. Otherwise add one next to the app:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: my-app
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: my-app
  endpoints:
    - port: metrics          # name of the Service port
```

A PodMonitor looks the same with `podMetricsEndpoints` instead of `endpoints`. `prometheus.io/scrape` annotations have no effect.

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

## Values

`values.yaml` only sets what differs from the defaults of the two charts. Each value has a row here that says why it is set:

| `values.yaml` | Why it is set |
|---|---|
| `kube-prometheus-stack.fullnameOverride` | Names the resources `monitoring-...`, for example `monitoring-prometheus` and `monitoring-operator`. The Grafana datasource below points at that name. |
| `kube-prometheus-stack.prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues` | Picks up every ServiceMonitor, not only the ones labelled `release=monitoring`. The namespace selectors stay `{}` (the chart default), which means all namespaces. |
| `kube-prometheus-stack.prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues` | The same for PodMonitors. |
| `kube-prometheus-stack.prometheus.prometheusSpec.scrapeInterval` | ? One scrape a minute. The operator's default is 30s. |
| `kube-prometheus-stack.prometheus.prometheusSpec.evaluationInterval` | ? Rules are evaluated once a minute too. The operator's default is 30s. |
| `kube-prometheus-stack.prometheus.prometheusSpec.retention` | ? Keeps 15 days of metrics. The chart's default is 10 days. |
| `kube-prometheus-stack.prometheus.prometheusSpec.retentionSize` | Stays below the 5Gi volume. The oldest data is dropped first. |
| `kube-prometheus-stack.prometheus.prometheusSpec.storageSpec` | Stores the metrics on a 5Gi volume from k3s local-path, the default StorageClass. |
| `kube-prometheus-stack.prometheus.prometheusSpec.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `kube-prometheus-stack.prometheusOperator.admissionWebhooks.enabled` | The admission webhook only validates PrometheusRules. Turned off, so there is no cert job and no webhook for Argo CD to fight with. |
| `kube-prometheus-stack.prometheusOperator.tls.enabled` | Without the webhook the operator needs no TLS cert either. |
| `kube-prometheus-stack.prometheusOperator.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `kube-prometheus-stack.prometheusOperator.prometheusConfigReloader.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `kube-prometheus-stack.alertmanager.enabled` | Left out to keep it light. |
| `kube-prometheus-stack.grafana.enabled` | Grafana is its own dependency, under `grafana:`. |
| `kube-prometheus-stack.defaultRules.create` | No alerting or recording rules: there is nothing to send alerts to. |
| `kube-prometheus-stack.kubeControllerManager.enabled` | k3s runs this inside the k3s binary and doesn't expose its metrics by default. |
| `kube-prometheus-stack.kubeScheduler.enabled` | Same as `kubeControllerManager`. |
| `kube-prometheus-stack.kubeProxy.enabled` | Same as `kubeControllerManager`. |
| `kube-prometheus-stack.kubeEtcd.enabled` | Same as `kubeControllerManager`. |
| `kube-prometheus-stack.kube-state-metrics.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `kube-prometheus-stack.prometheus-node-exporter.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `grafana.fullnameOverride` | Names the resources `grafana`. |
| `grafana.testFramework.enabled` | The helm test pod is not needed under Argo CD. |
| `grafana.admin.existingSecret` | Admin credentials come from `grafana-secrets`, keys `admin-user` and `admin-password` (the chart's default key names). The local admin is only a fallback: the login form is off, so people sign in through Dex. |
| `grafana.envValueFrom` | The OAuth client secret shared with Dex. Grafana reads it as an env var from `grafana-secrets`, key `oidc-client-secret`, so it is never in the ConfigMap. |
| `grafana."grafana.ini".server.root_url` | Grafana's public address. The redirect back from Dex is built from it. |
| `grafana."grafana.ini".analytics` | ? No update checks and no usage reports. |
| `grafana."grafana.ini".users.allow_sign_up` | Nobody registers a local account. |
| `grafana."grafana.ini".auth.disable_login_form` | Dex only, so no login form. |
| `grafana."grafana.ini"."auth.basic".enabled` | No basic auth. Login goes through Dex only. |
| `grafana."grafana.ini"."auth.anonymous".enabled` | No access without a login. |
| `grafana."grafana.ini"."auth.generic_oauth"` | Signs people in through Dex as the client `grafana`, shown as a GitHub button. The URLs are Dex's endpoints, and the email address is the login name. |
| `grafana."grafana.ini"."auth.generic_oauth".auto_login` | Skips Grafana's login page and goes straight to Dex. |
| `grafana."grafana.ini"."auth.generic_oauth".allow_sign_up` | Creates the Grafana user on the first Dex login. |
| `grafana."grafana.ini"."auth.generic_oauth".role_attribute_path` | Dex sends no groups, so access is granted by email, see [Login](#login). |
| `grafana."grafana.ini"."auth.generic_oauth".role_attribute_strict` | Everyone the expression doesn't match is refused. |
| `grafana."grafana.ini"."auth.generic_oauth".allow_assign_grafana_admin` | Lets the expression grant `GrafanaAdmin`. |
| `grafana.ingress` | Serves Grafana at `grafana.tilheini.ch` through Traefik, with a Let's Encrypt certificate from the `letsencrypt-prod` ClusterIssuer. |
| `grafana.persistence` | Keeps users, preferences and dashboards edited in the UI (SQLite) across restarts. |
| `grafana.deploymentStrategy.type` | `Recreate`: never two pods on the same SQLite volume. |
| `grafana.resources` | Reserves CPU and memory for this component when Kubernetes schedules the pod. |
| `grafana.datasources` | The Prometheus above as the default datasource. Its Service is `<kube-prometheus-stack.fullnameOverride>-prometheus`, and `timeInterval` matches the scrape interval. |
| `grafana.dashboardProviders` | Loads the downloaded dashboards into the **Homeserver** folder. |
| `grafana.dashboards` | Dashboards downloaded from grafana.com at startup. Bump `revision` to update one. |

A `?` marks an unknown reason. Missing explanations are reminders. A memory limit always needs a reason on its own row.

Prometheus gets no ingress, which is the chart's default: it has no login. Query it through Grafana (Explore) or a port-forward.

## Check

```bash
kubectl -n monitoring get pods,ingress,certificate,pvc
```
```bash
kubectl get servicemonitors,podmonitors -A
```

All pods should be `Running` and the certificate `READY=True`. Open https://grafana.tilheini.ch. It should send you to GitHub through Dex and land you on the home page.

To look at Prometheus itself (targets, raw queries):

```bash
kubectl -n monitoring port-forward svc/monitoring-prometheus 9090:9090
```

Then open http://localhost:9090/targets. Each ServiceMonitor or PodMonitor shows up as `serviceMonitor/<namespace>/<name>/<n>` or `podMonitor/...`.

## Troubleshooting

- **Pod `CreateContainerConfigError`:** `grafana-secrets` is missing or a key is misspelled. Check with `kubectl -n monitoring describe pod -l app.kubernetes.io/name=grafana`.
- **"Login failed" / "invalid role" after GitHub:** your GitHub primary email isn't in `role_attribute_path`. The Grafana logs show the email Dex sent.
- **Dex: "Invalid client_secret" or "Unregistered redirect_uri":** `oidc-client-secret` doesn't match `GRAFANA_CLIENT_SECRET`, or Dex wasn't restarted after adding it.
- **Grafana can't reach `dex.tilheini.ch`:** same as in homeserver-dex: the pod must reach Dex through the public IP, or through a CoreDNS rewrite to Traefik.
- **Dashboards missing:** they're downloaded from grafana.com by the `download-dashboards` init container. Check `kubectl -n monitoring logs deploy/grafana -c download-dashboards`.
- **Monitor not in the targets list:** the operator logs say why it was skipped (`kubectl -n monitoring logs deploy/monitoring-operator`). A ServiceMonitor's `port` is the Service port's *name*, not its number.
- **Logs:** `kubectl -n monitoring logs deploy/grafana` and `kubectl -n monitoring logs prometheus-monitoring-prometheus-0 -c prometheus`

## Local preview

```bash
helm dependency update
```
```bash
helm template monitoring . -n monitoring
```

Commit `Chart.lock`. `charts/*.tgz` is git-ignored.

## Renovate lookup

The [shared lookup](https://github.com/Tilusch/homeserver-ci#renovate-lookup) checks this repository's dependencies on relevant PRs and daily at 01:17 UTC. It uses read-only access and opens no PRs. To retry, use **Actions → Renovate lookup → Run workflow**. Review the workflow pin in `.github/workflows/renovate-lookup.yaml` when approving shared CI updates.

## Rules

Read [AGENTS.md](AGENTS.md) before editing. Human PRs and `feature/*` PRs opened through a user account may omit the `Rendered diff` line. Other agent PRs must include it. To assert an expectation use `none`, `versions` or the changed objects, for example `Rendered diff: Deployment grafana`. Append JSON pointers only to check the exact fields on an object.

CI shows old and new values in the PR comment and job summary. Secret contents are hidden. A failed comparison or an incorrect expectation fails the check. Bots and `renovate/` branches default to `versions` and may only declare `none` or `versions`. See the [shared rules](https://github.com/Tilusch/homeserver-ci#rules) for the allowed changes, schema checks and secret scan.

When Renovate changes more than versions, review the rendered diff for the current commit before merging manually. Keep `template` required and `renovate-automerge` optional. The latter fails on broader changes or missing eligibility. With `platformAutomerge: false`, Renovate waits for all checks to pass. CI always runs the technical checks and validates any supplied declaration.

The default Grafana datasource must resolve to the HTTP port of a rendered Service whose selector points to a rendered Prometheus instance. The check also verifies the Grafana URL, Dex client ID, OAuth endpoints and Ingress issuer.

Follow the [local verification steps](https://github.com/Tilusch/homeserver-ci#local-verification) to review the pinned checker and set `checker` to its checkout. From this repository's root run `mise -C "$checker/rules" run --locked verify`. To check an expectation locally, prefix the command with `EXPECTED_DIFF=none`, `EXPECTED_DIFF=versions` or the expected object list.

Renovate tracks the checker and report workflow in `.github/workflows/helm-template.yaml` and the lookup workflow in `.github/workflows/renovate-lookup.yaml`. Review the commit on the [homeserver-ci main branch](https://github.com/Tilusch/homeserver-ci/tree/main) before approving the update in the Dependency Dashboard. Use the same commit for all three pins. Keep repository-specific instructions in `AGENTS.md`. In this workflow only the report job has permission to write a PR comment. After sync, confirm the running revision and [check the affected service](https://github.com/Tilusch/homeserver-argocd#check).

## Upgrading

Renovate opens a pull request when a new chart is out. To upgrade by hand, bump `version` under `dependencies` in `Chart.yaml`, run `helm dependency update`, then commit and push. To update a dashboard, bump its `revision` in `values.yaml`.

Each chart version ships one version of its app, the `appVersion`. For Grafana:

```bash
helm show chart grafana --repo https://grafana-community.github.io/helm-charts --version <chart version>
```
