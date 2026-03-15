# LOGOS

LOGOS is a cognitive architecture for embodied AI agents. It combines symbolic reasoning (knowledge graphs), learned world models (JEPA), and emotional/social context to enable robots and virtual agents to plan, learn, and adapt.

## Quick Links

- **[Specification](Specification)** - System specification and contracts
- **[Getting Started](Getting-Started)** - Installation and setup
- **[Architecture](Architecture)** - System components and data flow

## Components

| Component | Purpose | Repository |
|-----------|---------|------------|
| **[Sophia](Architecture-Sophia)** | Cognitive core - planning, reasoning, orchestration | [sophia](https://github.com/c-daly/sophia) |
| **[Hermes](Architecture-Hermes)** | Language services - embeddings, NLP, STT/TTS | [hermes](https://github.com/c-daly/hermes) |
| **[Talos](Architecture-Talos)** | Hardware abstraction - sensors, actuators, capabilities | [talos](https://github.com/c-daly/talos) |
| **[Apollo](Architecture-Apollo)** | User interface - CLI, web dashboard | [apollo](https://github.com/c-daly/apollo) |
| **[LOGOS](https://github.com/c-daly/logos)** | Foundry - contracts, ontology, shared tooling | [logos](https://github.com/c-daly/logos) |

## Shared Infrastructure

| Service | Purpose |
|---------|---------|
| **Neo4j** | Graph database for the Hybrid Cognitive Graph |
| **Milvus** | Vector store for semantic similarity |
| **Redis** | Event bus ([`logos_events`](Architecture)), caches, job queues |
| **OTel Stack** | [Observability](Observability) — traces, metrics, logs, dashboards |

## Knowledge Layer

- **[HCG & Ontology](HCG-Ontology)** - Hybrid Cognitive Graph, Neo4j schema, type hierarchy
- **[CWM Layers](CWM-Layers)** - Causal World Model (Abstract, Grounded, Emotional)
- **[CWMState Contract](CWMState-Contract)** - Unified state envelope for all world model emissions

## Cognition

- **[Memory & Planning](Memory-and-Planning)** - Ephemeral vs persistent memory, planning model
- **[Cognitive Loop](Cognitive-Loop)** - Perception → reasoning → planning → action cycle
- **[Ingestion](Ingestion)** - How data enters the CWM

## Development

- **[Getting Started](Getting-Started)** - Environment setup
- **[Testing Standards](Testing-Standards)** - Test conventions and running tests
- **[Git Workflow](Git-Workflow)** - Branching, PRs, labels
- **[Observability](Observability)** - OTel stack, dashboards, troubleshooting
- **[Templates](Templates)** - Issue and PR templates

## Reference

- **[Open Questions](Open-Questions)** - Unresolved design decisions
- **[Research](Research)** - Academic papers and references

## Current State

The foundry is at **v0.7.0** with centralized Redis infrastructure, event bus pub/sub, and live ontology type synchronization between Sophia and Hermes. See the [Architecture](Architecture) page for the full communication model.
