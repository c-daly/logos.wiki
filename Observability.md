# Observability

LOGOS uses OpenTelemetry (OTel) for distributed tracing, metrics, and logs across all services. The stack lives in the standalone [`logos-otel`](https://github.com/c-daly/logos-otel) repo, cloned to `~/.claude/infra/otel/`.

The stack also collects Claude Code session telemetry (API requests, tool calls, token usage) for development observability.

---

## Architecture

```
LOGOS services (sophia, hermes, apollo)
Claude Code (native OTEL export)
        │
        ▼ OTLP (gRPC :4317 / HTTP :4318)
┌───────────────────┐
│   OTel Collector   │
└───────┬───────────┘
        │
        ├──► Prometheus (metrics)       :9090
        ├──► Loki (logs)                :3100
        ├──► Tempo (traces)             :3200
        └──► Grafana Cloud (metrics + logs, all machines)
                │
                ▼
           Grafana (local dashboards)   :3000
```

| Component | Purpose | UI |
|-----------|---------|-----|
| OTel Collector | Receives OTLP, scrapes exporters, forwards to backends | -- |
| Prometheus | Metrics storage and querying | http://localhost:9090 |
| Loki | Log aggregation and querying | http://localhost:3100 |
| Tempo | Distributed trace storage | http://localhost:3200 |
| Grafana | Dashboards and visualization | http://localhost:3000 |
| Grafana Cloud | Multi-machine aggregation (optional) | grafana.com |

### Custom Exporters

| Exporter | Purpose | Port |
|----------|---------|------|
| agent-swarm-exporter | Scrapes Claude agent-swarm SQLite DBs, exposes token/tool/session metrics | :8098 |
| tool-sequence-miner | Mines tool call sequences from logs, exposes pattern metrics | :8099 |

---

## Quick Start

```bash
cd ~/.claude/infra/otel
cp .env.example .env
# Edit .env — add Grafana Cloud credentials (optional)
./start.sh
```

Grafana will be available at http://localhost:3000 (anonymous access enabled by default).

**Stop (preserves data):**
```bash
./stop.sh
```

**Stop and wipe all data:**
```bash
docker compose down -v
```

---

## Service Configuration

LOGOS services connect to the OTel Collector using standard environment variables:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_SERVICE_NAME=sophia   # or hermes, apollo
OTEL_CONSOLE_EXPORT=false
```

Each repo's `.env.example` has these values preconfigured.

**Claude Code telemetry** is enabled via `start.sh`, which exports:

```bash
CLAUDE_CODE_ENABLE_TELEMETRY=1
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
```

For these to persist across shell sessions, `source start.sh` instead of `./start.sh`.

---

## Dashboards

Dashboards are auto-provisioned into Grafana on startup:

| Dashboard | What it shows |
|-----------|--------------|
| **claude-code** | Claude Code session metrics — cost, tokens, tool usage, cache efficiency |
| **claude-code-cloud** | Same metrics aggregated across machines (requires Grafana Cloud) |
| **agent-swarm** | Agent swarm task metrics, subagent stats, token breakdown |
| **logos-key-signals** | Top-level health across all LOGOS services |
| **sophia-otel** | Sophia traces and metrics |
| **hermes-otel** | Hermes traces and metrics |
| **apollo-otel** | Apollo traces and metrics |

---

## What Gets Traced

OTel instrumentation is implemented across all repos (logos PR #486). Services emit:
- **Traces**: HTTP requests (FastAPI auto-instrumentation), inter-service calls, database operations (Neo4j, Milvus)
- **Metrics**: Service health, request rates, error rates
- **Logs**: Structured log events via OTLP

Claude Code emits:
- **Metrics**: Token usage, cost, active time, session counts
- **Logs**: API requests, tool decisions, tool results (with tool name, duration, success/failure)

---

## Historical Data Backfill

The agent-swarm plugin stores historical tool call data in SQLite (`~/.claude/plugins/agent-swarm/dashboard/data/dashboard.db`). To backfill this into Loki for historical dashboard visibility:

```bash
cd ~/.claude/infra/otel
python3 backfill_loki.py              # Dry run
python3 backfill_loki.py --push       # Push all historical data
python3 backfill_loki.py --push --since 7d  # Last 7 days only
```

The script deduplicates entries, computes token deltas from cumulative values, and pushes to Loki with original timestamps. It auto-flushes the Loki ingester so data is immediately queryable.

---

## Multi-Machine Setup

All machines point `OTEL_EXPORTER_OTLP_ENDPOINT` at their local collector. Each collector forwards to the same Grafana Cloud endpoint. Data is tagged with `host.name` so you can filter per machine in Grafana Cloud dashboards.

---

## Troubleshooting

**No data in Grafana dashboards?**
- Check that the OTEL env vars are set: `env | grep OTEL`
- Verify the collector is running: `docker ps | grep otel`
- Check collector logs: `docker logs otel-collector --tail 20`

**Grafana Cloud 401 errors?**
- The `.env` needs a valid `GRAFANA_CLOUD_AUTH_TOKEN` (Cloud Access Policy token, starts with `glc_`)
- The endpoint region must match your stack (check via Grafana Cloud portal)
- Service account tokens (`glsa_`) do NOT work for OTLP ingestion

**Historical data not showing?**
- After backfilling, Loki needs a flush for data older than 3 hours: `curl -X POST http://localhost:3100/flush`
- The backfill script handles this automatically

---

## History

The observability stack was originally defined in `logos/infra/docker-compose.otel.yml` with Jaeger for traces. It was moved to the standalone `logos-otel` repo (logos [PR #520](https://github.com/c-daly/logos/pull/520)) because it serves both LOGOS services and Claude Code telemetry across machines.
