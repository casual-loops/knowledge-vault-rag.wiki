# Operations

## Purpose

This page provides the practical operating model for Knowledge Vault RAG.

It focuses on recurring activities required to keep ingestion, indexing, retrieval, backups, and monitoring healthy.

## Routine Workflow

A normal content lifecycle looks like this:

```text
Edit note in Obsidian
  |
  v
Syncthing updates homelab replica
  |
  v
Ingestion discovers Markdown
  |
  v
Privacy policy is evaluated
  |
  v
Document and chunks are persisted
  |
  v
Eligible chunks receive embeddings
  |
  v
Semantic retrieval uses pgvector
```
## FastAPI Service

During development, the FastAPI service can be started from the repository root with the Python virtual environment active:

`uvicorn knowledge_rag.api.main:app --reload`

The development service listens on:

`http://127.0.0.1:8000`

Interactive API documentation is available at:

`http://127.0.0.1:8000/docs`

### Health Check

Use:

`GET /health`

Healthy service dependencies return HTTP `200`.

Database dependency failures return HTTP `503`.

### Query Service

Semantic retrieval is exposed through:

`POST /query`

Invalid request bodies return HTTP `422`.

Database, embedding-provider, or retrieval failures return HTTP `503` with sanitized error responses.

Detailed request fields and response metadata are documented in the repository README and architecture documentation.

## Ingestion

The ingestion process is responsible for discovering Markdown files, parsing frontmatter, enforcing privacy policy, chunking content, and persisting changes.

Operational expectations:

- New notes are indexed.
- Unchanged notes are skipped.
- Changed notes are reprocessed.
- Excluded notes do not enter the searchable database.
- `local-only` notes remain available locally.
- `allowed` notes may proceed to external embedding or generation providers when configured.

## Ingestion Status

The ingestion workflow reports one of three states:

```text
indexed
unchanged
excluded
```

These statuses help distinguish actual changes from privacy exclusions.

## Embedding Workflow

Embeddings are generated only for chunks that:

- belong to externally permitted notes
- do not already have an embedding

This avoids unnecessary provider calls and preserves existing vectors for unchanged content.

When a note changes, its prior chunks are replaced. The new chunks have no vector and are therefore picked up by the embedding workflow.

## Development Embeddings

The deterministic local embedding provider is intended for:

- automated tests
- development
- pgvector integration validation
- offline workflows

It produces repeatable vectors but does not provide meaningful semantic understanding.

## External Embeddings

An optional OpenAI adapter is implemented.

External embedding use requires:

- an API key stored outside version control
- an approved embedding model
- content with `ai_access: allowed`

The application must not send `local-only` content to external providers.

## Semantic Retrieval

Retrieval currently supports:

- top-k vector similarity search
- source paths
- titles
- note type
- topic metadata
- chunk headings
- privacy state

Retrieval results should always retain enough source information to trace content back to the original note.

## Metadata Filtering

Queries may filter by:

```text
type
topic
```

This allows semantic retrieval to be narrowed to specific classes of knowledge.

Future filters may include:

- project
- course
- system
- environment
- status
- created date

## Database Maintenance

PostgreSQL contains derived state and should remain recoverable.

Routine checks should include:

- database availability
- disk usage
- connection health
- schema migration status
- pgvector availability
- unexpected growth
- failed transactions

## Schema Changes

Database schema changes should be performed through versioned SQL migration files.

Recommended process:

1. Add a new migration file.
2. Update the schema application script.
3. Apply the migration to development.
4. Run the automated test suite.
5. Validate existing data.
6. Commit the migration with the related application change.

Avoid manually changing production tables without documenting the change in the repository.

## Backup Operations

The database can be rebuilt from the vault, but backups reduce recovery time.

Recommended backups include:

- Proxmox container backup
- PostgreSQL dump or database backup
- protected runtime configuration

Backup validation should include periodic restore testing.

## Monitoring

The RAG container should eventually be monitored through Checkmk.

Recommended service checks include:

- host availability
- CPU
- memory
- filesystem utilization
- PostgreSQL service
- database connectivity
- API health
- ingestion errors
- backup status

## Logging

Normal application logs should contain operational metadata rather than note contents.

Safe examples include:

- source path
- document UUID
- indexing status
- chunk count
- elapsed time
- exception type

Avoid logging:

- note bodies
- chunk content
- retrieved context
- secrets
- API credentials

## Troubleshooting Workflow

When a problem occurs:

1. Confirm the container is available.
2. Confirm PostgreSQL is running.
3. Confirm application connectivity.
4. Confirm the vault replica is current.
5. Run the relevant ingestion or retrieval script.
6. Review the specific error.
7. Run `pytest` if application behavior is suspect.
8. Check recent schema changes.
9. Confirm privacy policy is not intentionally excluding the content.
10. Document any permanent operational change.

## Validation Commands

Common development validation includes:

```powershell
pytest
```

```powershell
git diff --check
```

Sample ingestion:

```powershell
python scripts\ingest_sample_vault.py
```

Sample embedding:

```powershell
python scripts\embed_sample_vault.py
```

Sample semantic retrieval:

```powershell
python scripts\search_sample_vault.py
```

## Change Discipline

Application, schema, and operational changes should be:

- tested
- documented
- committed through Git
- reviewed through pull requests
- reflected in the Wiki when operational behavior changes

## Current Operational Gaps

Still planned:

- automated production ingestion scheduling
- FastAPI service operation
- Checkmk monitoring
- backup verification workflow
- restore testing
- production vault indexing
- certificate monitoring where applicable