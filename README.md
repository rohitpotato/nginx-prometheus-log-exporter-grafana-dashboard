# Nginx Log Exporter Grafana Dashboard

Grafana dashboard for [`martin-helmich/prometheus-nginxlog-exporter`](https://github.com/martin-helmich/prometheus-nginxlog-exporter), focused on traffic, latency, reliability, route-level insights, and parser health.

## Dashboard ID

- Grafana.com dashboard ID: `TBD` (placeholder, update after publishing)

## What This Dashboard Covers

This dashboard is built for metrics emitted by `prometheus-nginxlog-exporter` and includes:

- High-level traffic and reliability overview (`RPS`, error rate, p95, parse error rate)
- Time-series traffic by method and status
- Latency deep-dive with percentiles and histogram heatmap
- Error analysis (4xx/5xx trends, top status codes, top failing routes, top 404 routes)
- Route distribution and per-route request/error tables
- Payload/debug section (request size and parser error diagnostics)

## Data Source Compatibility

The dashboard uses a Grafana datasource variable named `datasource` with type `prometheus`.

That means it works with:

- Prometheus
- Mimir (through Grafana's Prometheus-compatible datasource)
- Other PromQL-compatible backends exposed via Grafana as Prometheus datasource type

## Metrics Used in Panels

The current dashboard queries these exporter metrics:

- `nginx_http_response_count_total`
- `nginx_http_response_time_seconds_hist_bucket`
- `nginx_http_response_time_seconds_sum`
- `nginx_http_response_time_seconds_count`
- `nginx_http_request_size_bytes`
- `nginx_parse_errors_total`

## Exporter Metrics Reference (Full Set)

`prometheus-nginxlog-exporter` can expose additional metrics depending on your log format and exporter config. Common metrics include:

- `<namespace>_http_response_count_total`
- `<namespace>_http_response_size_bytes`
- `<namespace>_http_request_size_bytes` (requires request length in logs)
- `<namespace>_http_response_time_seconds` and `_hist`
- `<namespace>_http_upstream_time_seconds` and `_hist` (requires upstream timing in logs)
- `<namespace>_parse_errors_total`

In this dashboard, the namespace/prefix is expected to resolve to `nginx_*`.

## Prerequisites

1. NGINX access logs include fields needed by exporter (especially request/response timing and request size if you want all panels populated).
2. `prometheus-nginxlog-exporter` is running and exposing metrics.
3. Prometheus (or Prometheus Agent) is scraping the exporter endpoint.
4. Grafana has at least one Prometheus-type datasource pointing to your query backend (Prometheus, Mimir, etc.).

## Typical Pipeline

- `NGINX logs` -> `prometheus-nginxlog-exporter` -> `Prometheus scrape`
- Optional long-term storage: Prometheus remote-write -> `Mimir`
- Grafana queries backend via PromQL datasource

> Note: Mimir commonly stores/query metrics; scrape is often done by Prometheus/Agent.

## Import and Use

1. Open Grafana -> **Dashboards** -> **New** -> **Import**.
2. Upload `dashboard.json`.
3. During import, select your Prometheus-compatible datasource.
4. Open dashboard and confirm:
   - `datasource` variable points to intended backend
   - `job` variable selection is correct (`All` or one/more jobs)
5. Set time range and explore sections.

## Recommended Prometheus Scrape Example

```yaml
scrape_configs:
  - job_name: nginxlog-exporter
    static_configs:
      - targets: ["<exporter-host>:4040"]
```

Ensure this `job_name` is visible in the `job` template variable.

## Troubleshooting

- **No data in panels**
  - Verify exporter `/metrics` endpoint has `nginx_*` series.
  - Check selected `datasource` and `job` variables.
  - Confirm Prometheus target is `UP`.

- **Latency panels empty**
  - Ensure your NGINX log format/exporter config includes request timing fields needed for `*_response_time_seconds_*` metrics.

- **Request size panels empty**
  - Ensure request length is present in logs/config so `nginx_http_request_size_bytes` is emitted.

- **Parse error panels high**
  - Check exporter config format string against actual NGINX log format.
  - Inspect parse errors to identify malformed or unmatched lines.

## Screenshots

### Overview + Traffic

![Overview + Traffic](screenshots/over+traffic.png)

### Latency + Errors

![Latency + Errors](screenshots/latency+errors.png)

### Route Traffic

![Route Traffic](screenshots/route-traffic.png)

### Route Distribution

![Route Distribution](screenshots/route-distribution.png)

### Payload + Debug

![Payload + Debug](screenshots/payload+debug.png)

## Notes for Publishing

- Keep `dashboard.json` with:
  - `"id": null`
  - `"uid": null` (or let Grafana assign on import)
  - datasource references using `"$datasource"` variable
- After publishing to Grafana.com, replace `TBD` dashboard ID above.

