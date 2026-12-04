# Observability Stack

## Purpose

Defines the Authentik Worker charm's observability integrations — Loki log
forwarding, Prometheus metrics scraping, Grafana dashboards, and tracing — so
operators receive logs, metrics, dashboards, and traces for the background task
workload out of the box.

The worker's surface mirrors the server's, with two deliberate differences: the
relation-name constants are spelled differently in `src/constants.py`, and the
worker's alert rules and dashboard describe background task health rather than
HTTP traffic.

## Requirements

### Requirement: Charm must integrate with Loki via LogForwarder

`charm.py` MUST instantiate `LogForwarder` from `charms.loki_k8s.v1.loki_push_api`
and bind it to the `logging` relation (`LOGGING_RELATION = "logging"`).
No explicit event wiring is required — `LogForwarder` handles forwarding passively.

#### Scenario: Log forwarding integration completes without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-worker:logging loki-k8s:logging` is run
- **THEN** the integration completes without errors and worker logs are forwarded to Loki

### Requirement: Charm must expose Prometheus metrics via MetricsEndpointProvider

`charm.py` MUST instantiate `MetricsEndpointProvider` (`authentik_worker_metrics`) targeting `*:{METRICS_PORT}` (9300) at `/metrics` on `METRICS_RELATION = "metrics-endpoint"`. `METRICS_PORT` MUST NOT be passed to `unit.open_port()`; `WorkloadService.open_port()` only opens `HTTP_PORT` (9000).

#### Scenario: Prometheus metrics integration completes without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-worker:metrics-endpoint prometheus-k8s:metrics-endpoint` is run
- **THEN** Prometheus can scrape metrics from `/metrics` on port 9300

#### Scenario: Metrics port is not published on the Kubernetes Service
- **GIVEN** the charm is deployed
- **WHEN** the application's Kubernetes Service is inspected
- **THEN** port 9300 is absent from it

### Requirement: Charm must provide Grafana dashboard via GrafanaDashboardProvider

`charm.py` MUST instantiate `GrafanaDashboardProvider` from
`charms.grafana_k8s.v0.grafana_dashboard` bound to
`GRAFANA_RELATION = "grafana-dashboard"`.
A dashboard template MUST exist at
`src/grafana_dashboards/authentik-worker.json.tmpl`.

#### Scenario: Grafana dashboard integration completes without error
- **GIVEN** `src/grafana_dashboards/authentik-worker.json.tmpl` exists and the charm is deployed
- **WHEN** `juju integrate authentik-worker:grafana-dashboard grafana-k8s:grafana-dashboard` is run
- **THEN** the dashboard template is sent to Grafana without errors

### Requirement: Charm must send traces to Tempo via TracingEndpointRequirer

`charm.py` MUST instantiate `TracingEndpointRequirer` (`protocols=["otlp_http"]`, `TRACING_RELATION = "tracing"`). `integrations.py` MUST implement `TracingData.load(requirer)` (`EnvVarConvertible`) returning `{}` when unready or `{"OTEL_EXPORTER_OTLP_ENDPOINT": <endpoint>}` when ready, merged during reconciliation.

#### Scenario: Tracing env vars are absent when not integrated
- **GIVEN** no `tracing` relation exists
- **WHEN** `TracingData.to_env_vars()` is called
- **THEN** an empty dict `{}` is returned

#### Scenario: Tracing env vars are set when endpoint is ready
- **GIVEN** a `tracing` relation is established and the endpoint is available
- **WHEN** `TracingData.to_env_vars()` is called
- **THEN** `{"OTEL_EXPORTER_OTLP_ENDPOINT": "<endpoint-url>"}` is returned

#### Scenario: Tracing integration connects without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-worker:tracing tempo-coordinator-k8s:tracing` is run
- **THEN** the integration completes and the OTLP endpoint env var is passed to the workload

### Requirement: Prometheus and Loki alert rule files must exist

The charm source MUST contain `authentik_worker_unavailable.rule`, `authentik_worker_task_backlog.rule` (using `max by (juju_model, juju_application, queue_name, actor_name)` before summing `authentik_tasks_queued`), and `authentik_worker_high_severity_log.rule`.

#### Scenario: Alert rule files are present in the charm
- **GIVEN** the charm is packed with `charmcraft pack`
- **WHEN** the resulting archive is inspected
- **THEN** all alert rule files are present at their expected paths

### Requirement: Observability relation name constants must be defined in src/constants.py

`src/constants.py` MUST export the following constants so that `charm.py` can
reference relation names without string literals:

```python
LOGGING_RELATION = "logging"
TRACING_RELATION = "tracing"
METRICS_RELATION = "metrics-endpoint"
GRAFANA_RELATION = "grafana-dashboard"
```

#### Scenario: Constants are importable and match charmcraft.yaml relation names
- **GIVEN** the constants are defined in `src/constants.py`
- **WHEN** each constant is compared against the corresponding relation name in `charmcraft.yaml`
- **THEN** all values match

### Requirement: Terraform module must expose observability endpoints

`terraform/outputs.tf` MUST list every observability endpoint the charm declares,
so that consuming modules have a single authoritative source for the endpoint
names. The `provides` map MUST include both `metrics-endpoint` and
`grafana-dashboard`, and the `requires` map MUST include both `logging` and
`tracing`.

#### Scenario: Terraform outputs match charmcraft.yaml
- **GIVEN** `terraform/outputs.tf` and `charmcraft.yaml` are both parsed
- **WHEN** the endpoint names in the `provides` and `requires` output maps are compared against the endpoints declared in `charmcraft.yaml`
- **THEN** every declared observability endpoint appears in the corresponding output map
