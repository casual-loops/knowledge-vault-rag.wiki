# Knowledge Vault RAG

A private-first personal knowledge assistant built around an Obsidian vault, PostgreSQL, pgvector, Python, and retrieval-augmented generation.

The project is designed around one core rule:

> The Markdown vault is the source of truth. Everything else is derived and rebuildable.

## Current Status

The project currently supports:

- Private Obsidian knowledge storage
- Private Git history for the source vault
- Syncthing replication to homelab infrastructure
- PostgreSQL 17 with pgvector
- Markdown and YAML frontmatter parsing
- Heading-aware chunking
- Persistent document and chunk storage
- Privacy-aware indexing policies
- Local-only and excluded content controls
- Deterministic development embeddings
- pgvector semantic retrieval
- Filtering by note type and topic
- Optional OpenAI embedding provider support

The next software milestone is the FastAPI query service.

## Project Guide

### [Project Overview](Project-Overview)

Purpose, design goals, major components, and how the system fits together.

### [Architecture](Architecture)

Logical architecture, data flow, trust boundaries, and major system components.

### [Privacy Model](Privacy-Model)

How content is classified, excluded, indexed locally, and prevented from crossing external AI boundaries.

### [Homelab Deployment](Homelab-Deployment)

High-level description of the production-oriented homelab environment and deployment model.

### [Operations](Operations)

Ongoing ingestion, embedding, indexing, backup, monitoring, and maintenance workflows.

### [Development Roadmap](Development-Roadmap)

Current implementation phases, completed milestones, and planned work.

### [Troubleshooting](Troubleshooting)

Common development, database, indexing, and retrieval issues.

## Repository Documentation

Detailed technical documentation remains version-controlled with the source code under [`docs/`](../tree/main/docs).

The repository documentation is authoritative for implementation details. The Wiki provides a higher-level operational and project-oriented view.

## Privacy Boundary

The public repository and Wiki contain only sanitized architecture, source code, configuration examples, and synthetic sample content.

The real Obsidian vault, private notes, credentials, internal infrastructure details, and private database contents are never committed publicly.