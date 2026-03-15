# Architecture

LOGOS consists of five tightly-coupled components that communicate via REST APIs, Redis pub/sub events, and a shared knowledge store.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Apollo                                      │
│                    (CLI / Web Dashboard)                                │
└────────────────────────────────┬────────────────────────────────────────┘
                                 ↕
┌────────────────────────────────┴────────────────────────────────────────┐
│                              Hermes                                      │
│                  (Language: STT/TTS, NLP, Embeddings)                   │
└────────────────────────────────┬────────────────────────────────────────┘
                                 ↕
┌────────────────────────────────┴────────────────────────────────────────┐
│                              Sophia                                      │
│              (Cognitive Core: Planning, Reasoning)                       │
└───────────────────────────────────────────────────┬─────────────────────┘
                                                    ↕
                                        ┌───────────┴───────────┐
                                        │        Talos          │
                                        │  (Hardware Abstraction)│
                                        └───────────────────────┘
                                                    ↕
┌───────────────────────────────────────────────────┴─────────────────────┐
│                         HCG (Neo4j + Milvus)                             │
│                    Hybrid Cognitive Graph                                │
└─────────────────────────────────────────────────────────────────────────┘
```

All communication between components is bidirectional via REST APIs. Services are started in dependency order: infrastructure (Neo4j, Milvus, Redis) → Sophia → Hermes → Apollo.

---

## Communication

### REST APIs (synchronous)

Each service exposes a FastAPI server on a fixed port:

| Service | Port | Purpose |
|---------|------|---------|
| Sophia | 47000 | Cognitive operations, proposals, queries |
| Hermes | 17000 | NLP, embeddings, STT/TTS |
| Apollo API | 27000 | Client gateway |
| Apollo Webapp | 3000 | React dashboard (Vite) |

Contracts are defined in `logos/contracts/` and shared via the `logos-foundry` package.

### Redis Pub/Sub (asynchronous)

As of foundry v0.7.0, services communicate asynchronously via `logos_events.EventBus` backed by Redis:

```
Sophia (proposal_processed) ──► Redis ──► Hermes (TypeRegistry update)
                                   │
                                   └──► Sophia (MaintenanceScheduler triggers)
```

| Channel | Publisher | Subscriber | Purpose |
|---------|-----------|------------|---------|
| `logos:sophia:proposal_processed` | Sophia | Hermes, Sophia | Notify that ontology types changed |

**Type Synchronization**: When Sophia processes proposals that modify the ontology, it publishes a `proposal_processed` event and writes a full type snapshot to `logos:ontology:types`. Hermes' `TypeRegistry` subscribes to these events and reloads its type cache for NER prompt injection.

**Maintenance Scheduling**: Sophia's `MaintenanceScheduler` listens for events that may trigger background graph maintenance jobs (e.g., consistency checks, garbage collection).

### Infrastructure

| Service | Port | Purpose |
|---------|------|---------|
| Neo4j | 7474 (HTTP), 7687 (Bolt) | Graph database |
| Milvus | 19530 (gRPC), 9091 (metrics) | Vector store |
| Redis | 6379 | Event bus, caches, queues |
| OTel Collector | 4317 (gRPC), 4318 (HTTP) | Telemetry ingestion |

---

## Shared Packages

All services depend on the `logos-foundry` package (currently v0.7.0) which provides:

| Package | Purpose |
|---------|---------|
| `logos_config` | Centralized configuration — Neo4jConfig, MilvusConfig, RedisConfig, OtelConfig, ports |
| `logos_contracts` | Shared data models and API contracts |
| `logos_events` | Redis pub/sub EventBus abstraction |
| `logos_observability` | OTel tracing and metrics setup |
| `logos_ontology` | Core ontology definitions (Cypher) and validation |

---

## Data Flow

See [Cognitive Loop](Cognitive-Loop) for the full perception → reasoning → planning → action cycle.

See [Ingestion](Ingestion) for how external data enters the CWM.

See [HCG & Ontology](HCG-Ontology) for the knowledge graph schema and type hierarchy.

See [Observability](Observability) for tracing, metrics, and dashboards.
