# Project Overview

## Purpose

Knowledge Vault RAG is a private-first personal knowledge assistant built around an Obsidian Markdown vault.

The system is designed to make personal knowledge searchable and queryable without giving up ownership of the underlying source material.

The Markdown vault remains authoritative. Databases, embeddings, indexes, and generated answers are all derived artifacts that can be rebuilt.

## Core Goals

The project aims to:

- Preserve knowledge in portable, human-readable Markdown
- Use Obsidian for authoring, linking, and organization
- Maintain private version history through Git
- Synchronize a protected vault replica into homelab infrastructure
- Parse structured metadata and Markdown content
- Store documents, chunks, metadata, and vectors in PostgreSQL
- Use pgvector for semantic retrieval
- Enforce privacy policy before indexing or external AI use
- Expose retrieval through a lightweight API
- Return source references with generated answers
- Keep the implementation small enough to understand and operate directly

## What the System Is Not

The RAG database is not the source of truth.

It does not replace Obsidian, Markdown, or the private Git history.

If the database or vector index is lost, the intended recovery method is to rebuild it from the synchronized vault replica.

## Major Components

### Obsidian Vault

The private Markdown vault contains the actual knowledge base.

Content may include:

- Study notes
- Technical notes
- Project documentation
- Bookmarks and references
- Journals
- Research notes
- Personal knowledge

The real vault is never stored in the public project repository.

### Private Git Repository

The vault has its own private Git history.

This provides version history independently of the RAG database and application.

### Syncthing

Syncthing replicates the private vault into the homelab environment.

The RAG system reads from this replica instead of modifying the primary workstation copy.

### Markdown Ingestion

The Python ingestion pipeline:

1. Discovers Markdown files
2. Parses YAML frontmatter
3. Evaluates privacy policy
4. Extracts document metadata
5. Splits notes into heading-aware chunks
6. Persists documents and chunks into PostgreSQL

### PostgreSQL and pgvector

PostgreSQL stores:

- Document identity
- Vault-relative source paths
- Metadata
- Content hashes
- Privacy state
- Document chunks
- Embedding vectors

pgvector provides vector similarity operations for semantic retrieval.

### Embedding Layer

The application uses a provider abstraction for embeddings.

Current implementations include:

- Deterministic local embeddings for development and automated tests
- Optional OpenAI embedding adapter

External embedding providers are only permitted to receive content explicitly authorized by privacy policy.

### Semantic Retrieval

The retrieval layer can:

- Perform top-k vector similarity searches
- Return source metadata with retrieved chunks
- Filter by note type
- Filter by topic
- Preserve privacy state for downstream policy enforcement

### FastAPI

The next application milestone is a FastAPI query service.

It will provide a stable interface between retrieval, future answer generation, and other clients.

## Design Principles

### Private First

Local knowledge should not cross an external service boundary unless explicitly permitted.

### Markdown Is Canonical

The system derives from the vault rather than taking ownership of it.

### Rebuildable Infrastructure

Indexes and embeddings should be disposable and reproducible.

### Explicit Privacy

Privacy decisions are made through configuration and note metadata, not inferred by a model.

### Inspectable Retrieval

Retrieved content should retain enough source information to identify where an answer came from.

### Lightweight Components

The project favors understandable Python, PostgreSQL, pgvector, and FastAPI components over large AI orchestration frameworks.

## Current Development State

Completed milestones include:

- Vault and private Git foundation
- Homelab synchronization
- Dedicated RAG container
- PostgreSQL and pgvector deployment
- Markdown parsing and chunking
- Document persistence
- Privacy-aware indexing and retrieval controls
- Embedding pipeline
- Semantic retrieval and metadata filtering

The next milestone is the FastAPI query service.

## Public Project Boundary

The public repository exists to document and demonstrate the architecture safely.

It contains:

- Application source code
- Synthetic sample notes
- Sanitized configuration examples
- Architecture documentation
- Tests
- Deployment patterns

It does not contain the real vault, credentials, private infrastructure details, or private database contents.