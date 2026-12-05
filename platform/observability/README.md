# Observability

Stack of SRS 4.5: VictoriaMetrics, VictoriaLogs, Tempo (blocks in the Garage bucket `tempo-traces`), Grafana,
vmalert and Alertmanager in `observability`; OTel Collector (DaemonSet) and Target Allocator in `kube-system`.

- Services send traces and logs over OTLP/HTTP to `otel-collector.kube-system:4318`; metrics are scraped from `/metrics`, OTLP metrics are not accepted. Pod logs are tailed by the collector of each node.
- Alert rules (SRS 4.5.4) are inline in `vmalert/values.yaml`; `make alerts` checks them with `vmalert -dryRun`.
  Volume usage (`container_fs_*` of the node disks, `PVCAlmostFull`) comes from a static kubelet cAdvisor scrape of the OTel
  Collector: local-path volumes are hostPath directories, the kubelet has no `kubelet_volume_stats_*` for them.
- Metrics are scraped by the collectors from every ServiceMonitor and PodMonitor (`config/monitors.yaml`, charts).
  Pods with a sidecar are read on the merged istio agent endpoint `:15020/stats/prometheus`.
- Grafana: `kubectl -n observability port-forward svc/grafana 3000:80`. Dashboards of SRS 4.5.3 (folders `Weigate` and
  `Platform`) are JSON files in `config/dashboards/`, provisioned from ConfigMaps `grafana-dashboards` and
  `grafana-dashboards-platform` (one ConfigMap holds at most 1 MiB); `make dashboards` checks JSON and metric names.

| Component | requests | limits |
|---|---|---|
| VictoriaMetrics | 192Mi | 448Mi |
| VictoriaLogs | 96Mi | 256Mi |
| Tempo | 192Mi | 768Mi |
| Grafana | 96Mi | 256Mi |
| OTel Collector (3 nodes × 160Mi/320Mi) | 480Mi | 960Mi |
| OTel Target Allocator | 48Mi | 96Mi |
| vmalert | 24Mi | 96Mi |
| Alertmanager | 32Mi | 64Mi |
| kube-state-metrics | 48Mi | 128Mi |
| **Total** | **1208Mi** | **3072Mi** (SRS 6.2: ~2.5 GB) |

Secrets are not in git. Before the first sync, the user puts the values into OpenBao (Garage keys of `tempo-traces`
are already in `garage/keys`):

```sh
bao kv put -mount=secret grafana/admin admin-user=admin admin-password="$(openssl rand -base64 24)"
bao kv put -mount=secret alertmanager/telegram telegram-bot-token=<bot token> telegram-chat-id=<chat id>
```

The stand cannot reach `api.telegram.org` directly, so Alertmanager sends through an HTTP proxy. Its address is the
optional property `telegram-proxy-url` (`http://host:port`); without it Alertmanager connects directly, and the
secret still syncs:

```sh
bao kv patch -mount=secret alertmanager/telegram telegram-proxy-url=<http://host:port>
```

The proxy must allow only HTTP `CONNECT` to `api.telegram.org:443`.

## Dashboards

Components with an official dashboard use it; the Weigate dashboards cover the rest of SRS 4.5.3: application circuit
breakers, Envoy retries and outlier ejections, Kafka produce/consume latency and consumer lag (Golden signals), 429 and
Envoy RLS (Gateway and Rate Limiter), blockchain and business metrics.

| Dashboard | File | Source, author | License | ID, revision |
|---|---|---|---|---|
| Golden signals | `golden-signals.json` | Weigate | — | — |
| Gateway and Rate Limiter | `gateway.json` | Weigate | — | — |
| Rate Limiter | `rate-limiter.json` | Weigate | — | — |
| Rates | `rates.json` | Weigate | — | — |
| Resilience & Kafka | `resilience-kafka.json` | Weigate | — | — |
| Webhooks | `webhooks.json` | Weigate | — | — |
| Blockchain | `chain.json` | Weigate | — | — |
| Business | `business.json` | Weigate | — | — |
| Traces | `traces.json` | Weigate | — | — |
| Istio Mesh Dashboard | `istio-mesh.json` | grafana.com, Istio | Apache-2.0 | 7639, rev. 347 |
| Istio Service Dashboard | `istio-service.json` | grafana.com, Istio | Apache-2.0 | 7636, rev. 346 |
| Istio Workload Dashboard | `istio-workload.json` | grafana.com, Istio | Apache-2.0 | 7630, rev. 347 |
| Istio Control Plane Dashboard | `istio-control-plane.json` | grafana.com, Istio | Apache-2.0 | 7645, rev. 346 |
| Kubernetes / Views / Global | `k8s-views-global.json` | grafana.com, dotdc (dotdc/grafana-dashboards-kubernetes) | Apache-2.0 | 15757, rev. 46 |
| Kubernetes / Views / Namespaces | `k8s-views-namespaces.json` | grafana.com, dotdc | Apache-2.0 | 15758, rev. 47 |
| Kubernetes / Views / Pods | `k8s-views-pods.json` | grafana.com, dotdc | Apache-2.0 | 15760, rev. 42 |
| Cilium v1.12 Agent Metrics | `cilium-agent.json` | grafana.com, Isovalent (Cilium) | Apache-2.0 | 16611, rev. 1 |
| Cilium v1.12 Hubble Metrics | `hubble.json` | grafana.com, Isovalent (Cilium) | Apache-2.0 | 16613, rev. 1 |
| CloudNativePG | `cloudnative-pg.json` | grafana.com, CloudNativePG | Apache-2.0 | 20417, rev. 4 |
| Strimzi Kafka | `strimzi-kafka.json` | Strimzi, `packaging/examples/metrics/grafana-dashboards/` of strimzi-kafka-operator | Apache-2.0 | tag 1.3.1 |
| Strimzi Kafka Exporter | `strimzi-kafka-exporter.json` | Strimzi, same directory | Apache-2.0 | tag 1.3.1 |

The official dashboards are adapted to the stand:

- datasource VictoriaMetrics (`victoriametrics`), no `__inputs`/`__requires`, a fixed `uid`; variables `datasource`,
  `cluster` (one cluster) and those of absent exporters are removed;
- panels and queries without a metric on the stand are removed: node-exporter, `kubelet_volume_stats_*` (local-path
  volumes), cAdvisor network, throttling and OOM, Hubble HTTP, IPv6, the CNPG operator, KRaft raft-metrics and some
  broker metrics that the JMX Exporter rules of the stand do not export. Strimzi KRaft is not imported: without
  raft-metrics only its JVM panels remain, which Strimzi Kafka shows;
- names of the stand: counters with `_total`, `machine_*` and node memory and CPU from kube-state-metrics and the kubelet,
  broker metrics of the JMX Exporter rules of the stand, backups of the Barman Cloud plugin, `POLICY_DENIED` of Hubble,
  istiod and Cilium without the label selectors of their Helm charts. kube-state-metrics keeps the object labels
  (`honorLabels`), the Strimzi PodMonitor adds `strimzi_io_cluster`, `strimzi_io_name`, `kubernetes_pod_name`.
- every dashboard has `timezone: browser`;
- Strimzi Kafka Exporter: broker panels (partitions at and under minimum ISR) are filtered by `strimzi_io_cluster` instead of `topic` (the JMX metrics have no topic label), top-row counters end with `or vector(0)` to show 0 without events;
- CloudNativePG: Health utilisation is taken against container limits of `postgres` (requests of the stand are lower than the real usage, so the tile showed `Data Loss`); the Backups panel shows the recovery window (`time() - first_recoverability_point`) instead of the date, because a flat date series gets a 1970-2080 axis; the value mapping of the operator panel is removed (the axis label `No Ready pods` appeared at 0);
- Istio Mesh: HTTP/gRPC Workloads has no Service column (the label broke the merge of the queries) and hides workloads without requests (rows `unknown` with 0 req/s and a red success rate).
