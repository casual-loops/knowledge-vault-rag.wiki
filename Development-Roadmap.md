# Development Roadmap

## Purpose

This roadmap tracks the major implementation phases for Knowledge Vault RAG.

The project is intentionally built in layers so storage, privacy, retrieval, and application behavior can be validated independently.

## Completed Milestones

### Phase 0: Vault Foundation

Completed:

- Private Obsidian vault
- Initial metadata templates
- Human-readable Markdown as the canonical format

### Phase 1: Private Version History and Synchronization

Completed:

- Private Git history for the vault
- Syncthing replication into the homelab
- Separation between authoring and RAG runtime copies

### Phase 2: Public Project Foundation

Completed:

- Sanitized public repository
- Architecture documentation
- Synthetic sample vault
- Public development boundary

### Phase 3: Markdown Parsing and Chunking

Completed:

- Markdown discovery
- YAML frontmatter parsing
- Heading-aware chunking
- Stable document identity

### Phase 4: Dedicated RAG Container

Completed:

- Dedicated Linux container
- Private network connectivity
- Python runtime foundation

### Phase 5: PostgreSQL and pgvector

Completed:

- PostgreSQL 17
- pgvector 0.8.0
- Application database connectivity

### Phase 6: Document Persistence

Completed:

- Document upserts
- Vault-relative source paths
- Content hashing
- Chunk persistence
- Changed-note detection
- Automated persistence tests

### Phase 7: Privacy-Aware Indexing

Completed:

- `allowed`
- `local-only`
- `exclude`
- Conservative policy defaults
- Path exclusions
- Note-type exclusions
- Ingestion policy gate
- External-generation policy gate
- Safe logging behavior
- Privacy documentation

### Phase 8: Embeddings and Semantic Retrieval

Completed:

- Embedding provider abstraction
- Deterministic development provider
- Optional OpenAI provider adapter
- pgvector embedding persistence
- Changed-chunk re-embedding behavior
- Top-k cosine similarity retrieval
- Note type filtering
- Topic filtering
- Deterministic retrieval tests

## Current Milestone

### Phase 9: FastAPI Query Service

Planned work:

- Define query request and response models
- Expose semantic retrieval through FastAPI
- Support top-k controls
- Support metadata filters
- Return source metadata
- Add API validation and error handling
- Add automated endpoint tests
- Preserve privacy policy through API responses

## Future Milestones

### Phase 10: Grounded Answer Generation

Planned:

- Build generation context from retrieved chunks
- Enforce external-generation privacy rules
- Integrate an optional LLM provider
- Return citations with answers
- Keep answer generation separate from retrieval

### Phase 11: Hybrid Search

Planned:

- Add lexical search
- Combine keyword and vector retrieval
- Evaluate weighting strategies
- Preserve metadata filtering

### Phase 12: Retrieval Evaluation

Planned:

- Build a representative synthetic evaluation corpus
- Define expected retrieval outcomes
- Measure ranking quality
- Add regression tests

### Phase 13: Production Vault Indexing

Planned:

- Review real-vault metadata
- Validate privacy exclusions
- Confirm local-only behavior
- Establish indexing workflow
- Perform first production ingestion
- Validate retrieval against real private content

### Phase 14: Web Interface and Operational Hardening

Planned:

- Lightweight web interface
- Authentication if required
- API service management
- Backup validation
- Monitoring
- Alerting
- Restore testing
- Certificate monitoring where applicable

## Infrastructure Work

Infrastructure work continues alongside software milestones.

Open operational items include:

- Configure backups for the RAG container
- Validate restore capability
- Add the RAG container to Checkmk
- Monitor PostgreSQL and API health
- Establish automated ingestion scheduling

## Development Principles

Each milestone should:

1. Remain independently testable.
2. Use synthetic content for public development.
3. Preserve the private vault as the source of truth.
4. Fail conservatively at privacy boundaries.
5. Keep credentials outside source control.
6. Include automated tests before merge.
7. Update repository documentation and Wiki pages when behavior changes.

## Current Position

The project has completed the core storage, privacy, embedding, and semantic retrieval foundation.

The next major step is exposing retrieval through FastAPI.