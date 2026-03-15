# Open Questions

This page aggregates unresolved design decisions across the LOGOS system. Each question links to the relevant documentation page for context.

## Memory & Planning

See [Memory and Planning](Memory-and-Planning) for context.

- **Salience scoring mechanism**: How exactly is salience calculated? What triggers promotion from ephemeral to persistent memory?
- **Session boundaries**: What defines a "session"? Start/end conditions, persistence scope. *(Still open -- tracked in sophia [#101](https://github.com/c-daly/sophia/issues/101))*
- **Abstraction granularity**: How does Sophia decide "this strategy is generalizable"? What level of abstraction for tags? *(Partially addressed -- ontology hierarchy restructured in logos [PR #510](https://github.com/c-daly/logos/pull/510), intermediate types `entity`/`concept`/`cognition` now provide clearer abstraction boundaries)*
- **Tag vocabulary**: Are tags predefined or emergent? How to prevent tag proliferation?

## CWM & State

See [CWM Layers](CWM-Layers) and [CWMState Contract](CWMState-Contract) for context.

- **CWMState + ephemeral memory**: Should ephemeral state use the CWMState envelope, or is it only for persistent notifications?
- **PersonaEntry schema**: Is the `trigger` field optional or required? Relationship between `entry_type` and `trigger`?
- **Reflection triggers**: Which events should trigger reflection? *(Partially addressed -- sophia [PR #137](https://github.com/c-daly/sophia/pull/137) added MaintenanceScheduler with 4 configurable trigger types: post-ingestion, periodic, event-driven, and threshold-based. The scheduler dispatches jobs to a Redis-backed MaintenanceQueue.)*

## Planning

See [Memory and Planning](Memory-and-Planning) for context.

- **Prereq format**: How are prerequisites expressed? Cypher patterns? Predicate logic? Domain-specific DSL?
- **Subplan discovery**: How does Sophia find subplans to satisfy unmet prerequisites?
- **Plan failure handling**: What happens when a plan fails? Retry? Alternative? Escalate?

## Type System

See [HCG & Ontology](HCG-Ontology) for context.

- **Type creation criteria**: When does Sophia create a new type vs. reuse existing ones? *(Partially addressed -- hierarchy restructured with clearer intermediate types, and TypeRegistry in Hermes provides live type visibility)*
- **Type hierarchy depth**: How deep should the IS_A hierarchy go? What's the practical limit? *(Partially addressed -- current hierarchy is 3 levels deep: `node` → intermediate → domain type)*
- **Type versioning**: How to handle ontology migrations when type definitions change?
- ~~**Cross-service type sync**: How do downstream services stay in sync with ontology changes?~~  *(Resolved -- logos_events.EventBus + Hermes TypeRegistry provide live pub/sub sync, see logos [PR #512](https://github.com/c-daly/logos/pull/512), hermes [PR #95](https://github.com/c-daly/hermes/pull/95))*

## Entity Resolution

- **Alias detection**: How does Sophia detect that two entities might be the same? *(Design doc at `docs/plans/2026-03-06-entity-resolution-design.md` -- cosine similarity for triage, hypothesis edges with confidence accumulation, geometric pattern detection as long-term goal)*
- **Merge strategy**: When aliases are confirmed, how are entity graphs merged?
- **Non-linguistic approach**: Sophia is non-linguistic — no string similarity. Structure is the information.

## Embeddings

- **Universal embedding space**: How to unify JEPA, CLIP, and text embeddings? *(Design doc at `docs/plans/2026-03-06-universal-embedding-layer-design.md` -- multi-head autoencoder approach, trunk's internal representation IS the universal space)*
- **Embedding versioning**: What happens when embedding models are updated? Re-embed everything?
