# platform-demo-observability

<div class="pd-hero" markdown>
<span class="pd-kicker">platform · observability</span>

The Grafana LGTM stack as a docker compose project, the Alloy pipeline, the provisioned datasources and the ten service dashboards. On the EKS cluster the stack comes from the charts of <code>platform-demo-helm</code> (<code>observability</code>, <code>node-collector</code>, <code>grafana</code>), and Grafana there shows the same dashboards; this compose project runs it all on one machine.
</div>

<div class="pd-facts" markdown>
<div><span>Metrics</span><strong>Mimir</strong><small>remote_write :9009</small></div>
<div><span>Logs</span><strong>Loki</strong><small>native OTLP :3100</small></div>
<div><span>Traces</span><strong>Tempo</strong><small>OTLP :4317, query :3200</small></div>
<div><span>Profiles</span><strong>Pyroscope</strong><small>via Alloy :4040</small></div>
</div>

## Telemetry path

```mermaid
flowchart LR
  svc["10 services"] -->|"OTLP/gRPC :4317"| alloy["Alloy"]
  svc -->|"profiles :4040"| alloy
  alloy --> mimir[("Mimir")]
  alloy --> loki[("Loki")]
  alloy --> tempo[("Tempo")]
  alloy --> pyro[("Pyroscope")]
  grafana["Grafana"] -.queries.-> mimir
  grafana -.-> loki
  grafana -.-> tempo
  grafana -.-> pyro
```

Services push everything; nothing is scraped. `service.name` becomes the Prometheus `job` and Loki `service_name`, which is
what every dashboard filters on. The contract is described in the
[master reference](https://github.com/platform-boutique/platform-demo-docs) (observability contract).

## What is in this repository

| Path | Purpose |
|---|---|
| `docker-compose.yaml` | Whole system plus the LGTM stack on one bridge network (original, pre-OTLP digests) |
| `docker-compose.otlp.yaml` | Overlay for the OTLP/gRPC contract; uses the `1.0.0` release images |
| `alloy/config.otlp.alloy` | OTLP receivers, batch processor, exporters to Mimir/Loki/Tempo, Pyroscope receiver |
| `grafana/provisioning/` | Datasources (`local-mimir`, `local-loki`, `local-tempo`, `local-pyroscope`), the ten dashboards and the alert rules (`alerting/`, see [Alert rules](alerts.md)) |
| `grafana/kustomization.yaml` | Builds the dashboards into the ConfigMap that the Grafana on the EKS cluster reads |
| `mimir/`, `loki/`, `tempo/`, `pyroscope/` | Single-binary configurations for local use |
