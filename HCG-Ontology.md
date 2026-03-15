# HCG & Ontology

The Hybrid Cognitive Graph (HCG) combines Neo4j (graph) and Milvus (vectors) for knowledge representation.

---

## Components

| Component | Purpose | Status |
|-----------|---------|--------|
| **Neo4j** | Graph database - entities, relationships, structure | **Implemented** |
| **Milvus** | Vector store - semantic similarity search | **Implemented** |
| **SHACL** | Schema validation | **Implemented** |

---

## Type Hierarchy

The ontology hierarchy (defined in `logos/ontology/core_ontology.cypher`) uses `node` as the root type with intermediate grouping types. Type relationships use reified `IS_A` edges managed by the seeder.

```
node (root)
├── entity          — concrete objects in the world
│   ├── object      — physical or virtual things
│   └── location    — places
├── concept         — abstract categories and ideas
├── cognition       — internal cognitive constructs
│   ├── state       — temporal snapshots
│   ├── process     — causal transformations
│   └── capability  — available actions
└── reserved_node   — system-managed types
    ├── reserved_relationship
    └── reserved_property
```

Types are seeder-managed: the HCG seeder creates the hierarchy on initialization and maintains it via reified IS_A edges.

---

## Core Node Types

| Type | UUID Format | Description |
|------|-------------|-------------|
| Entity | `entity_<uuid>` | Concrete objects/agents |
| Concept | `concept_<uuid>` | Abstract categories |
| State | `state_<uuid>` | Temporal snapshots |
| Process | `process_<uuid>` | Causal transformations |
| Capability | `capability_<uuid>` | Available actions |

---

## Entity Schema

```cypher
(:Entity {
  entity_id: 'entity_abc123',
  name: 'RedBlock',
  type: 'Block',
  created_at: datetime(),
  updated_at: datetime(),
  embedding_id: 'milvus_xyz',
  embedding_model: 'sentence-transformers/all-MiniLM-L6-v2',
  last_sync: datetime()
})
```

---

## Key Relationships

### Structural

```cypher
(:Entity)-[:IS_A]->(:Concept)
(:Entity)-[:PART_OF]->(:Entity)
(:Concept)-[:IS_A]->(:Concept)  // hierarchy
```

### Temporal

```cypher
(:Entity)-[:HAS_STATE]->(:State)
(:State)-[:PRECEDES]->(:State)
```

### Causal

```cypher
(:Process)-[:CAUSES]->(:State)
(:Process)-[:PRECEDES]->(:Process)
(:Process)-[:USES_TOOL]->(:Entity)
```

### Planning

```cypher
(:Process)-[:HAS_PRECONDITION]->(:State)
(:Process)-[:HAS_EFFECT]->(:State)
(:Capability)-[:ENABLES]->(:Process)
```

---

## Vector Integration

Nodes participating in semantic search store:

| Property | Description |
|----------|-------------|
| `embedding_id` | Milvus vector ID |
| `embedding_model` | Model used for embedding |
| `last_sync` | When embedding was last updated |

Milvus collections mirror Neo4j node types. Embedding sync is handled by the ingestion pipeline.

---

## Live Type Synchronization

When Sophia processes ontology proposals, the type system is distributed to downstream services via Redis pub/sub:

1. **Sophia** processes proposals and publishes `proposal_processed` events
2. **Sophia** writes the full type snapshot to Redis key `logos:ontology:types`
3. **Hermes** `TypeRegistry` subscribes and reloads its type cache
4. NER and embedding pipelines use the updated types for prompt injection

See [Architecture](Architecture) for the full pub/sub flow.

---

## Ontology Management

| Tool | Purpose |
|------|---------|
| `logos/ontology/core_ontology.cypher` | Core type definitions |
| `logos/ontology/validate_ontology.py` | Offline syntax validation |
| HCG Seeder | Runtime hierarchy creation and maintenance |
| `infra/load_ontology.sh` | Load ontology into Neo4j |

The hierarchy was restructured in logos [PR #510](https://github.com/c-daly/logos/pull/510) — `root` was renamed to `node`, intermediate types (`entity`, `concept`, `cognition`, `reserved_node`) were added, and domain types were reparented.
