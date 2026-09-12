# Architecture

## Overview

Knowledge Vault RAG is designed as a private-first, rebuildable knowledge retrieval system.

The primary Obsidian vault remains the authoritative source. The homelab environment receives a synchronized replica, parses and indexes the content, and exposes retrieval services without modifying the source vault.

## Logical Flow

```text
Workstation
  |
  +--> Obsidian
  |      |
  |      v
  |   Private Markdown Vault
  |      |
  |      +--> Private Git History
  |      |
  |      +--> Syncthing
  |              |
  v              v
Development   Homelab Replica
Environment       |
                  v
           Markdown Discovery
                  |
                  v
           Frontmatter Parsing
                  |
                  v
            Privacy Policy
                  |
                  v
          Heading-aware Chunking
                  |
                  v
        PostgreSQL + pgvector
                  |
                  v
             Embeddings
                  |
                  v
          Semantic Retrieval
                  |
                  v
              FastAPI
                  |
                  v
       Future Answer Generation
```

## Query Service

A FastAPI service as the application boundary for semantic retrieval.

The current request flow is:

```text
Client
  |
  v
FastAPI
  |
  v
Request validation
  |
  v
Embedding provider
  |
  v
Semantic retrieval
  |
  v
PostgreSQL + pgvector
  |
  v
Source-aware results
```
The API currently exposes:

- `GET /health` for application and database dependency health
- `POST /query` for semantic retrieval

The query service supports bounded result counts and optional note-type and topic filtering.

Detailed endpoint contracts remain in the repository documentation.

## Source of Truth

The Markdown vault is canonical.

The following are derived artifacts:

- PostgreSQL document records
- Chunk records
- Embedding vectors
- Search indexes
- Retrieved context
- Generated answers

If those derived components are lost, they should be rebuilt from the synchronized vault replica.

## Core Layers

### Source Layer

The source layer consists of the private Obsidian vault and its private Git history.

This layer contains the authoritative human-readable knowledge.

### Synchronization Layer

Syncthing replicates the vault into the homelab environment.

The RAG application reads from the replica rather than depending directly on the workstation copy.

### Ingestion Layer

The ingestion pipeline is responsible for:

- discovering Markdown files
- parsing YAML frontmatter
- deriving stable document identity
- evaluating exclusions
- applying `ai_access` policy
- hashing content
- splitting notes into heading-aware chunks
- persisting document and chunk state

### Storage Layer

PostgreSQL stores document metadata and chunk content.

pgvector extends PostgreSQL with vector storage and similarity operations.

Key persisted data includes:

- document UUID
- vault-relative source path
- title
- note type
- created date
- status
- effective `ai_access`
- complete JSON metadata
- content hash
- chunk content
- embedding vectors

### Embedding Layer

The application exposes a provider abstraction for embeddings.

Current implementations include:

- deterministic local embeddings for development and tests
- optional OpenAI embeddings for externally permitted content

Only notes explicitly authorized for external AI use may be sent to an external embedding provider.

### Retrieval Layer

Semantic retrieval uses cosine similarity against pgvector.

Retrieval supports:

- top-k result limits
- source metadata
- note type filtering
- topic filtering

Local retrieval may include both `allowed` and `local-only` content.

Policy is checked again before any retrieved content is permitted to cross an external model boundary.

### API Layer

FastAPI is the next planned service layer.

It will provide a stable interface for:

- semantic queries
- retrieval options
- metadata filters
- health checks
- future grounded answer generation

## Trust Boundaries

### Private Vault Boundary

The real vault may contain sensitive personal or technical information.

It is never committed to the public repository or Wiki.

### Homelab Boundary

The synchronized vault replica, PostgreSQL data, and local retrieval results are treated as private system data.

### Public Development Boundary

The public project contains only:

- source code
- synthetic sample notes
- sanitized documentation
- configuration examples
- automated tests

### External AI Boundary

External AI services are considered a separate trust boundary.

Content may cross that boundary only when policy explicitly permits it.

`local-only` and `exclude` content must never be sent to external providers.

## Privacy Enforcement Points

Privacy is enforced at multiple stages.

### Before Indexing

The ingestion pipeline checks:

1. excluded paths
2. excluded note types
3. `ai_access`

Excluded notes do not enter the searchable database.

### Before External Embeddings

Only chunks associated with:

```yaml
ai_access: allowed
```

may be selected for an external embedding provider.

### Before External Generation

Retrieved content is checked again before being assembled into external generation context.

Only `allowed` content may leave the local environment.

## Failure and Recovery Model

The application is designed around rebuildability.

If PostgreSQL or pgvector data is lost:

1. Restore the application environment if needed.
2. Recreate the database schema.
3. Re-ingest the synchronized vault replica.
4. Regenerate embeddings.
5. Rebuild retrieval state.

The vault itself remains unaffected.

## Current State

Implemented:

- Markdown discovery and parsing
- Heading-aware chunking
- Stable document identity
- PostgreSQL persistence
- Privacy-aware indexing
- pgvector storage
- Deterministic embeddings
- Optional external embedding adapter
- Semantic retrieval
- Metadata filtering

Planned next:

- FastAPI query service
- Grounded answer generation
- Hybrid lexical and vector search
- Retrieval evaluation
- Production vault indexing