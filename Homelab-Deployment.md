# Homelab Deployment

## Purpose

The homelab deployment provides the private runtime environment for Knowledge Vault RAG.

It hosts the synchronized vault replica, PostgreSQL, pgvector, ingestion pipeline, and future API services while keeping private knowledge outside the public development repository.

## Deployment Model

The active deployment uses a dedicated Linux container hosted on Proxmox.

The container runs the core RAG services directly rather than relying on Docker for the production-oriented homelab instance.

## Core Components

### Proxmox

Proxmox provides the virtualization platform for the RAG environment.

The RAG workload runs in a dedicated Linux container with its own compute, storage, and network configuration.

### RAG Container

The dedicated container hosts:

- PostgreSQL 17
- pgvector
- Python runtime
- ingestion code
- retrieval code
- future FastAPI service

The container is treated as application infrastructure, not as the authoritative owner of the vault.

### Vault Replica

The private Obsidian vault is synchronized into the homelab using Syncthing.

The application reads from the synchronized replica.

The workstation copy remains the primary authoring location.

## Data Flow

```text
Workstation
  |
  +--> Obsidian Vault
          |
          v
      Syncthing
          |
          v
Homelab Vault Replica
          |
          v
RAG Container
  |
  +--> Markdown Ingestion
  |
  +--> PostgreSQL
  |
  +--> pgvector
  |
  +--> Retrieval
  |
  +--> Future FastAPI
```

## Database

PostgreSQL stores the derived knowledge index.

The database includes:

- document metadata
- vault-relative paths
- content hashes
- privacy state
- chunks
- embedding vectors

pgvector provides vector similarity operations for semantic retrieval.

## Development Connectivity

Application development occurs from a workstation checkout of the public repository.

The development environment connects to PostgreSQL over the private LAN.

The public repository contains no credentials or identifying infrastructure details.

Connection details belong in local protected configuration such as `.env`.

## Configuration Separation

The public repository documents configuration variable names and expected behavior.

Environment-specific values are stored outside version control.

Examples include:

- database credentials
- database host information
- API keys
- private vault paths
- external provider credentials

## Backup Considerations

The Markdown vault remains the authoritative knowledge source.

The database is derived and can be rebuilt from the vault replica.

Even so, infrastructure backups are still useful because they reduce recovery time.

Recommended protection includes:

- container backups
- PostgreSQL backups
- validation of restore procedures
- backup monitoring
- periodic restore testing

The system should never rely on the vector database as the only copy of knowledge.

## Monitoring

The RAG container should be monitored like any other production-oriented homelab service.

Useful monitoring targets include:

- container availability
- CPU and memory utilization
- filesystem usage
- PostgreSQL availability
- database connectivity
- ingestion failures
- API health
- certificate expiration when applicable
- backup success

Checkmk is the planned monitoring platform for the RAG container.

## Security Boundary

The homelab environment contains private data and should not be treated like the public development environment.

Private runtime data includes:

- the synchronized vault
- PostgreSQL contents
- retrieved note content
- generated embeddings
- runtime secrets
- operational logs

Access should be limited to trusted systems and administrators.

## Failure Recovery

If the RAG container is lost:

1. Restore or recreate the Linux container.
2. Restore PostgreSQL if a recent backup is available.
3. Reinstall required application dependencies.
4. Restore protected runtime configuration.
5. Reconnect the synchronized vault replica.
6. Rebuild documents and chunks if needed.
7. Regenerate embeddings.
8. Validate semantic retrieval.
9. Restore API and monitoring services.

Because the Markdown vault remains canonical, complete database reconstruction is always possible.

## Current State

Implemented:

- dedicated RAG container
- PostgreSQL 17
- pgvector
- workstation-to-database connectivity
- Markdown persistence
- privacy-aware indexing
- embedding persistence
- semantic retrieval

Still planned:

- FastAPI query service
- backup validation
- Checkmk monitoring
- production vault indexing
- operational hardening