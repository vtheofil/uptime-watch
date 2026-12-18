# uptime-watch

[![ci](https://github.com/vtheofil/uptime-watch/actions/workflows/ci.yaml/badge.svg)](https://github.com/vtheofil/uptime-watch/actions/workflows/ci.yaml)
![Go 1.27](https://img.shields.io/badge/go-1.27-00ADD8)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

An uptime monitor written in Go and run the way production services are run:
container image built and scanned in CI, deployed to Kubernetes with Helm and
Argo CD, observed with Prometheus, Grafana and Alertmanager.

It checks a list of URLs on a schedule, stores every result in Postgres, shows
a status page, exposes a JSON API and exports metrics that drive alerts, which
reach you in Discord when a site goes down and again when it recovers.

| Status page | Grafana dashboard |
|---|---|
| ![Status page with one target down](docs/images/status-page.jpg) | ![Grafana dashboard: up/down timeline per target, with a short outage of demo-site](docs/images/grafana.jpg) |

```
            ┌──────────────┐  claim due targets   ┌──────────┐
            │    worker    │ ───────────────────▶ │          │
 sites ◀────│ (N replicas) │  store results       │ Postgres │
  HTTP GET  └──────────────┘ ───────────────────▶ │          │
                   │ /metrics                     └──────────┘
                   ▼                                    ▲
            ┌──────────────┐   scrape /metrics   ┌──────────────┐
            │  Prometheus  │ ◀─────────────────  │  api (serve) │ ◀── browser / curl
            └──────────────┘                     └──────────────┘
              │         │
          Grafana   Alertmanager → notifications
```

## Features

- **One binary, six commands**: `serve` (status page, API, `/healthz`, `/readyz`,
  `/metrics`), `worker` (the check loop), `migrate`, `prune`, `sync-targets`
  (targets kept in git), `check <url>`.
- **Horizontally scalable worker**: due targets are claimed with
  `UPDATE … WHERE id IN (SELECT … FOR UPDATE SKIP LOCKED)`, so any number of
  worker replicas share the work and never check the same target twice. A test
  proves it with concurrent workers on a real Postgres.
- **Bounded concurrency** with a channel used as a semaphore; the worker only
  claims as many targets as it has free slots.
- **Graceful shutdown** that matches Kubernetes: on `SIGTERM` the API fails
  `/readyz`, waits for the Service to drop it, then drains; the worker stops
  claiming and gives running checks a grace period to finish.
- **Up/down rule**: final status below 400 after following redirects is up;
  4xx/5xx, timeouts, DNS/TCP/TLS errors are down, with the error stored.
- **Metrics and alerts** for the failures that matter, including the one that
  is easy to miss: if the worker stops, the last result stays "up" forever, so
  `TargetChecksStale` alerts when results get older than three intervals.
- **Tests against real dependencies**: real HTTP servers (`httptest`) and a real
  Postgres in Docker (`testcontainers-go`); no mocks.

## Documentation

- [Architecture](docs/architecture.md): the components, one check from
  schedule to alert, from a commit to the cluster, where state lives.
- [Decision records](docs/adr/): why it is built this way, and what else was
  considered.
- [Runbook](docs/runbook.md): what to do for each alert, a failed deploy, a
  rollback or a rebuild. Every alert links to its section.

## Quick start

Requirements: Go 1.27, Docker and `make`. `make help` lists every command.

```bash
git clone https://github.com/vtheofil/uptime-watch.git && cd uptime-watch
make db        # Postgres in Docker (port 5433) + migrations
make run       # serve on :8080 and worker on :8081; Ctrl+C stops both
```

`make run` sets the admin token to `dev-token`. Add a target and open
<http://localhost:8080>:

```bash
curl -X POST localhost:8080/api/targets \
  -H "Authorization: Bearer dev-token" \
  -d '{"name":"go-dev","url":"https://go.dev","interval_seconds":30}'
```

Run the checks CI runs:

```bash
make lint      # gofmt, go vet, staticcheck, govulncheck
make test      # unit and integration tests (needs Docker)
make test-rules  # the alert rules, with promtool (needs helm and Docker)
```

## API

| Method and path | Purpose | Auth |
|---|---|---|
| `GET /` | Status page (HTML, refreshes every 30 s) | – |
| `GET /targets/new`, `POST /targets` | Add-target form (HTML); the admin token is a field of the form | token in the form |
| `GET /api/targets` | Targets with their latest check and 24 h uptime | – |
| `POST /api/targets` | Create a target: `name`, `url`, optional `interval_seconds` (≥ 10, default 60) and `timeout_ms` (100–30000, below the interval, default 5000) | Bearer token |
| `DELETE /api/targets/{id}` | Delete a target and its history | Bearer token |
| `GET /api/targets/{id}/checks?limit=100` | Latest checks of a target (limit 1–1000) | – |
| `GET /healthz` | Liveness: the process runs | – |
| `GET /readyz` | Readiness: the database answers and we are not shutting down | – |
| `GET /metrics` | Prometheus metrics | – |

The write endpoints need `Authorization: Bearer $ADMIN_TOKEN`. With
`ADMIN_TOKEN` unset they are switched off (403), and the server is read-only.

The status page links to an add-target form on its own page (the status page
reloads every 30 seconds, which would clear a half-filled form). The form
asks for the admin token in a password field instead of using a login and a
cookie: the browser stores nothing, and another site cannot submit the form
for you without knowing the token. After a target is added, the browser is
redirected to the status page (303), so reloading it does not add it twice.

## Configuration

All settings come from environment variables.

| Variable | Default | Used by |
|---|---|---|
| `DATABASE_URL` | – (required) | all but `check` |
| `ADMIN_TOKEN` | empty: write API off | serve |
| `PORT` | `8080` | serve, worker |
| `WORKER_CONCURRENCY` | `10` | worker |
| `WORKER_POLL_INTERVAL` | `5s` | worker |
| `WORKER_GRACE` | `10s` | worker |
| `SHUTDOWN_DELAY` | `0` (Helm chart: `5s`) | serve |
| `RETENTION_DAYS` | `30` | prune |
| `LOG_FORMAT` | `text` (Helm chart: `json`) | all |
| `LOG_LEVEL` | `info` | all |

## Metrics

| Metric | Type | From |
|---|---|---|
| `uptime_target_up{target}` | gauge (1/0) | serve, read from the database at scrape time |
| `uptime_target_last_check_timestamp_seconds{target}` | gauge | serve |
| `uptime_target_interval_seconds{target}` | gauge | serve |
| `uptime_checks_total{target,result}` | counter | worker |
| `uptime_check_duration_seconds{target}` | histogram | worker |
| `uptime_worker_inflight` | gauge | worker |
| `http_requests_total{route,code}` | counter | serve |
| `http_request_duration_seconds{route}` | histogram | serve |

Target state is exported by the API from the database, not by the worker: with
several workers, each one only sees the targets it checked.

## Running on Kubernetes

### kind + Helm

Extra requirements: [kind](https://kind.sigs.k8s.io/), `kubectl` and `helm`.

```bash
make kind-up          # a kind cluster with its own kubeconfig in .kube/ (your contexts stay untouched)
make kind-monitoring  # Prometheus, Grafana, Alertmanager (kube-prometheus-stack), ~5 minutes
make kind-deploy      # build the image, load it, install Postgres + the chart, run the e2e smoke test
make kind-ports       # open every UI on localhost (Ctrl+C closes them)
```

| UI | Address | Login |
|---|---|---|
| Status page | <http://localhost:18080> | – |
| Prometheus | <http://localhost:9090> | – |
| Grafana | <http://localhost:3000> | `admin` / `admin` on first login |
| Alertmanager | <http://localhost:9093> | – |
| Argo CD | <http://localhost:8443> | `admin` / `make kind-argocd-password` |

Every `make kind-*` target uses the kind kubeconfig, whatever your shell has
set, so it cannot reach another cluster by mistake. `make kind-deploy` turns on
the ServiceMonitor, alert rules and dashboard by itself when the monitoring
stack is installed. `make kind-down` deletes the cluster.

#### Watch an alert fire

Start a small web server in the cluster, monitor it, then take it down:

```bash
alias k="kubectl --kubeconfig $PWD/.kube/kind-uptime-watch.yaml"
k -n uptime-watch create deployment demo-site --image=nginx:alpine
k -n uptime-watch expose deployment demo-site --port 80
curl -X POST localhost:18080/api/targets -H "Authorization: Bearer $(make -s kind-token)" \
  -d '{"name":"demo-site","url":"http://demo-site.uptime-watch.svc","interval_seconds":10}'

k -n uptime-watch scale deployment demo-site --replicas=0   # the site goes down
```

About 10 seconds later the status page shows it down; `TargetDown` turns
pending in Prometheus, firing after 2 minutes, and reaches Alertmanager (and
Discord, see [Notifications](#notifications)) 30 seconds after that. Scale it
back to 1 and the alert resolves.

The chart (`deploy/helm/uptime-watch`) installs:

- `api` Deployment (2 replicas, liveness `/healthz`, readiness `/readyz`,
  PodDisruptionBudget) and its Service
- `worker` Deployment (liveness fails if the check loop is stuck) and a Service
  for scraping
- `migrate` Job as a pre-install/pre-upgrade hook (Argo CD runs it as PreSync)
- `prune` CronJob (daily, `concurrencyPolicy: Forbid`)
- optional `sync-targets` Job and its ConfigMap (see [Targets as code](#targets-as-code))
- optional ServiceMonitor, PrometheusRule and Grafana dashboard
- optional Gateway API `HTTPRoute` (`httpRoute` values)
- pods run as non-root with a read-only root filesystem, no capabilities and
  the default seccomp profile

Secrets are never in the chart or in git: it expects an existing Secret with
`DATABASE_URL` and `ADMIN_TOKEN` (`existingSecret`, default `uptime-watch`).

### GitOps with Argo CD

`deploy/argocd/root.yaml` is the only manifest applied by hand. It points Argo
CD at `deploy/argocd/apps/`, which holds one Application per component, ordered
with sync waves:

| Wave | Application | Source |
|---|---|---|
| -3 | `gateway-api` | Gateway API CRDs v1.6.3 from `kubernetes-sigs/gateway-api` |
| -3 | `external-secrets` | External Secrets Operator chart 2.15.0 |
| -2 | `traefik` | Traefik chart + `deploy/traefik/values.yaml` |
| -1 | `monitoring` | kube-prometheus-stack chart + `deploy/monitoring/values.yaml` |
| 0 | `postgres` | `deploy/kind/postgres.yaml` |
| 1 | `uptime-watch` | `deploy/helm/uptime-watch` |
| 2 | `routes` | `deploy/routes/`: HTTPRoutes for Grafana, Prometheus, Alertmanager, Argo CD |
| 2 | `image-updater` | Argo CD Image Updater chart 1.5.0 + `deploy/image-updater/` |
| 3 | `secrets` | `deploy/secrets/`: secrets copied from OpenBao (last, so a missing one blocks nothing) |

```bash
make kind-argocd   # installs Argo CD, creates the Secrets, applies the root app
```

The sync waves only order the Applications if Argo CD waits for each one to
be healthy, which it stopped doing by default in 1.8; the bootstrap adds the
Application health check that brings it back. It also refuses to run against
a kubectl context that is not a kind cluster unless `FORCE=1` is set.

Before you run it:

- Use a fresh cluster (`make kind-up` only). Argo CD installs Postgres, the
  monitoring stack and the app itself; mixing it with `make kind-deploy` gives
  two owners for the same resources.
- The image must be pullable: CI pushes it to `ghcr.io` from `main`. GHCR
  packages start private, so make the package public (package settings) or
  add an image pull secret.
- Argo CD reads this repository, so a fork needs its own URL in
  `deploy/argocd/root.yaml` and `deploy/argocd/apps/*.yaml`.

#### Every UI through Traefik

With Argo CD, Traefik is the cluster's entry point. It implements the
[Gateway API](https://gateway-api.sigs.k8s.io/): the chart creates a `Gateway`,
and each component adds an `HTTPRoute` for its host name. The kind node
publishes Traefik's NodePort (30080) on `localhost:8000` (`extraPortMappings`
in `deploy/kind/cluster.yaml`, so the cluster must be created with it), and
`*.localhost` names resolve to this machine:

```bash
make kind-urls
```

| UI | Address |
|---|---|
| Status page | <http://status.localhost:8000> |
| Prometheus | <http://prometheus.localhost:8000> |
| Grafana | <http://grafana.localhost:8000> |
| Alertmanager | <http://alertmanager.localhost:8000> |
| Argo CD | <http://argocd.localhost:8000> |

Unlike `kubectl port-forward`, which is tied to one pod and breaks when a
rollout replaces it, Traefik sends each request to a ready pod behind the
Service. It is plain HTTP on 127.0.0.1 only: fine for a laptop, not for
anything shared.

#### New versions deploy themselves

Merge a change to the app's code, and a few minutes later it runs:

```
merge to main ─▶ CI pushes ghcr.io/…:<sha> (only when cmd/, internal/, go.mod/go.sum or Dockerfile changed)
              ─▶ Argo CD Image Updater sees the newer image (it looks every 2 minutes)
              ─▶ commits the tag to deploy/helm/uptime-watch/.argocd-source-uptime-watch.yaml   [skip ci]
              ─▶ Argo CD deploys that commit
```

Git still says which version runs, in that one file, and every deploy is a
commit by `argocd-image-updater`. Pull before you work on main: those commits
arrive there by themselves. The updater pushes with a GitHub deploy key that
may write to this repository only, kept in OpenBao:

```bash
make openbao-deploy-key   # once: makes the key, stores it, prints the public half for GitHub
```

Then add the printed key on GitHub (Settings → Deploy keys, "Allow write
access") and run `make kind-refresh-secrets`. Rolling back works differently
with an updater: see the [runbook](docs/runbook.md#roll-back-a-release).

### Targets as code

Targets added with `curl` live only in the database: a new cluster starts
empty, and nothing records who added what. Targets can instead be listed in
the chart values, in git:

```yaml
gitTargets:
  enabled: true
  targets:
    - name: github
      url: https://github.com
      interval_seconds: 30   # optional, default 60
```

The chart turns the list into a ConfigMap, and the `sync-targets` Job (a
post-install/post-upgrade hook, PostSync in Argo CD) makes the database match
it after every deploy, in one transaction:

| The target is… | The sync… |
|---|---|
| in the list, not in the database | creates it (`source: git`) |
| in the list, with another URL, interval or timeout | updates it, keeping its checks |
| in the list, added earlier through the API | takes it over (`source: git`), keeping its checks |
| a git target that left the list | deletes it, with its checks |
| added through the API and not in the list | leaves it alone |

A bad entry (a typo in a field name, an interval below 10 s) fails the Job and
changes nothing. `GET /api/targets` and the status page show each target's
`source`. A git target deleted through the API comes back at the next deploy,
so change git targets in git. To try the sync locally:

```bash
echo '{"targets":[{"name":"go-dev","url":"https://go.dev"}]}' > /tmp/targets.json
DATABASE_URL='postgres://uptime:uptime@localhost:5433/uptime?sslmode=disable' \
  go run ./cmd/uptime-watch sync-targets /tmp/targets.json
```

### Alerts

| Alert | Fires when |
|---|---|
| `TargetDown` | a target's latest checks have been down for 2 minutes |
| `TargetChecksStale` | a target has no new result for 3 intervals (worker stopped or cannot write) |
| `UptimeWorkerDown` | no worker pod can be scraped for 5 minutes |
| `UptimeAPIDown` | no API pod can be scraped for 5 minutes |
| `NoInternet` | every canary target (`github`, `cloudflare`, `google`) is down while `self` is up: our network, not theirs. While it fires, `TargetDown` is held back |
| `SecretStoreNotReady` | External Secrets cannot read OpenBao for 15 minutes (usually: sealed after a restart). Rules in `deploy/secrets/alerts.yaml` |
| `ExternalSecretNotSynced` | one secret has not synced for 30 minutes while the store works |
| `ExternalSecretsDown` | External Secrets itself cannot be scraped for 15 minutes |

`NoInternet` exists because this runs on a laptop: without Wi-Fi every outside
target fails, and Discord would get one `TargetDown` per site when the network
returns. Instead Alertmanager holds them back with an inhibit rule, which the
chart brings as an `AlertmanagerConfig` next to its `PrometheusRule`; the
canaries and the target inside the cluster are set in
`metrics.prometheusRule.noInternet` of the chart. The rules
have unit tests (`deploy/helm/tests/`), run with `make test-rules`: promtool
evaluates them on made-up series, for example "all canaries down for 1 minute"
or "the network back for 4 minutes".

### Notifications

Alertmanager sends the alerts of the `uptime-watch` namespace, and every
`critical` alert of the cluster, to a Discord channel, including a message when
they resolve. Alerts are grouped (30 s), and a still-firing alert is repeated
every 4 hours. The webhook URL is a secret, so it is not in git: it lives in
OpenBao (next section), which External Secrets copies into the Secret
`monitoring/alertmanager-discord`.

Without that Secret, Alertmanager still runs and the Discord sends fail, which
the stack's own `AlertmanagerClusterFailedToSendAlerts` alert reports. When the
Secret appears, the kubelet adds it to the running pod within a minute or two,
and Alertmanager reads the file on every send: no restart.

One of the stack's default rules is turned off: `AlertmanagerClusterCrashlooping`
takes every change of a process's start time for a restart, and a laptop that
sleeps moves those start times without any restart (the reason is in
`deploy/monitoring/values.yaml`). `KubePodCrashLooping` still reports real
crash loops.

### Secrets from OpenBao

Generated secrets (the Postgres password, `ADMIN_TOKEN`) are made by
`bootstrap.sh` and die with the cluster, like the database. Secrets that come
from outside, like the Discord webhook, must survive a rebuild, so they live in
[OpenBao](https://openbao.org/) (the open-source fork of HashiCorp Vault),
which runs next to kind as a Docker container, not inside it:

```
OpenBao (Docker, kind network) ──► External Secrets Operator (in kind) ──► Secret alertmanager-discord ──► Alertmanager
   secret/uptime-watch/discord        ClusterSecretStore + ExternalSecret      (refreshed every 15 min)
```

```bash
make kind-up
make openbao-up        # starts OpenBao; the first time it also initialises it, then it unseals it
make openbao-discord   # first time only: asks for the webhook URL (hidden) and stores it in OpenBao
make kind-argocd       # also tells OpenBao about this cluster (Kubernetes auth)
```

After that, a rebuild (`make kind-down && make kind-up && make openbao-up &&
make kind-argocd`) brings the webhook back by itself.

- `make openbao-up` saves the unseal key and the root token to
  `~/.config/uptime-watch/openbao-init.json` (mode 600, outside the repo). Lose
  it and the secrets cannot be opened again. OpenBao starts sealed after every
  restart; `make openbao-up` unseals it, `make openbao-down` stops it (the
  secrets stay in its Docker volume). The UI is on <http://127.0.0.1:8200/ui>.
- `make openbao-autounseal` (once, asks for sudo) installs a systemd service
  that runs `make openbao-up` each time this machine starts, after Docker:
  `systemctl status uptime-watch-openbao-unseal` shows whether it ran. The
  key is already in a file on this machine, so this adds no risk here; a
  server would use auto-unseal with a cloud KMS
  ([ADR 0013](docs/adr/0013-unseal-on-start-and-alert-on-secrets.md)).
- No OpenBao token is stored in the cluster. External Secrets logs in with
  **Kubernetes auth**: it gets a short-lived token of the ServiceAccount
  `external-secrets/openbao-auth` from Kubernetes, OpenBao asks the cluster's
  API server whether that token is real (a TokenReview), and answers with a
  1-hour token that can only read `secret/uptime-watch/*` (policy
  `deploy/openbao/uptime-watch-read.hcl`). Nothing to renew, nothing that
  expires. A new cluster has a new CA, so `make kind-argocd` (or
  `make kind-openbao-auth`) tells OpenBao about it. If OpenBao is down or
  sealed, the `secrets` app turns Degraded: see the
  [runbook](docs/runbook.md#secrets-is-degraded).
- A new value in OpenBao reaches the cluster within 15 minutes, or at once with
  `make kind-refresh-secrets`.
- For a laptop, OpenBao runs with one unseal key, plain HTTP on 127.0.0.1 and a
  root token in a file. In production: split or KMS-managed unseal keys, TLS,
  and no root token after setup.
- `make kind-discord-secret` still sets the Secret by hand, for a cluster
  without OpenBao. Do not use both: the ExternalSecret owns that Secret.

## CI

`.github/workflows/ci.yaml` on every pull request and push to `main`:

1. **lint and test**: gofmt, go vet, staticcheck, govulncheck, `go test -race`
   (Postgres tests run in Docker on the runner), and the alert rules with
   promtool
2. **image**: build with BuildKit cache, scan with Trivy (fails on fixable
   HIGH/CRITICAL), push to `ghcr.io` on `main`, tagged with the commit SHA
3. **e2e**: create a kind cluster, install Postgres and the chart with one git
   target, add one target through the API and wait until the worker reports
   both up

## Design decisions

- **Scheduling in the database, not in memory.** In-memory timers would check
  every target once per worker replica. Claiming with `SKIP LOCKED` lets
  replicas scale out, survives restarts and costs one small query per poll.
  The trade-off: `next_check_at` moves forward when a target is claimed, so a
  worker that crashes mid-check loses that one check; the target is checked
  again one interval later.
- **Migrations as a separate step.** Running them at start-up would let two
  pods migrate at once. `uptime-watch migrate` runs once per release as a Job.
- **Constraints in the database.** Interval and timeout rules are `CHECK`
  constraints, so even a manual `INSERT` cannot store a bad target; the API
  turns constraint violations into readable 400 errors.
- **Alerting in the platform, not the app.** The app reports state through
  metrics; when and whom to notify is Alertmanager configuration.
- **Standard library first.** `net/http` routing (Go 1.22 patterns) and
  `html/template`; external modules are only `pgx`, `goose`,
  `prometheus/client_golang`, and `testcontainers-go` for tests.

## Ideas for later

- Show TLS certificate expiry and alert a few days before it.
- Check that a page contains a word, to catch "200 with an error page".
- A page per target with its response-time history, and deleting API targets from the page.
- Run checks from two regions, to tell "the site is down" from "our network is".
- Postgres through an operator (CloudNativePG) with backups, instead of a
  plain StatefulSet.

## Layout

```
cmd/uptime-watch/        commands: serve, worker, check, migrate, prune, sync-targets
internal/checker/        one HTTP check with a timeout; the up/down rule
internal/store/          Postgres: targets, checks, claiming, migrations (embedded)
internal/worker/         check loop, concurrency limit, graceful stop
internal/targetsfile/    reads and checks the targets file from git
internal/api/            handlers, status page template, admin token
internal/metrics/        Prometheus metrics and the status collector
internal/config/         environment variables
internal/testdb/         real Postgres in Docker for tests
deploy/helm/             Helm chart
deploy/kind/             kind cluster, development Postgres, e2e script
deploy/monitoring/       kube-prometheus-stack values
deploy/traefik/          Traefik values (Gateway API controller)
deploy/routes/           HTTPRoutes for the platform UIs
deploy/openbao/          OpenBao next to kind: compose file, config, setup scripts
deploy/secrets/          ClusterSecretStore and ExternalSecrets (from OpenBao)
deploy/argocd/           Argo CD root app and Applications
docs/images/             screenshots for this README
```
