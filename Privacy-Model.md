# Privacy Model

## Purpose

Knowledge Vault RAG is designed around explicit privacy controls.

The system does not assume that all locally stored knowledge may be sent to external AI services. A note can be searchable locally while still being prohibited from leaving the homelab.

## Privacy States

Notes may define an `ai_access` frontmatter property.

Supported values are:

| Value | Local Indexing | External Embeddings | External Generation |
| --- | --- | --- | --- |
| `allowed` | Yes | Yes | Yes |
| `local-only` | Yes | No | No |
| `exclude` | No | No | No |

## Conservative Default

If `ai_access` is:

- missing
- malformed
- unsupported

the effective policy becomes:

```yaml
ai_access: local-only
```

This means external use must be explicitly authorized.

## Example Policies

### Allowed

```yaml
---
type: reference
ai_access: allowed
---
```

Use this when the note may be indexed locally and may also be sent to approved external embedding or generation providers.

### Local Only

```yaml
---
type: journal
ai_access: local-only
---
```

Use this when the note should remain searchable inside the local environment but must not be sent to external AI services.

### Excluded

```yaml
---
type: private-reference
ai_access: exclude
---
```

Use this when the note should not enter the searchable index at all.

## Configuration-Level Exclusions

Privacy can also be enforced globally through configuration.

The application supports exclusions based on:

- vault-relative path
- note type

Examples might include:

```text
10 Journal/
Private/
Sensitive/
```

or note types such as:

```text
journal
credential
private-reference
```

Configuration-level exclusions take precedence over `ai_access: allowed`.

## Ingestion Gate

Before a note is persisted, the application checks:

1. whether its path is excluded
2. whether its note type is excluded
3. its effective `ai_access` policy

If any of these checks prohibit indexing, the note does not enter the searchable document or chunk tables.

## Embedding Gate

Locally indexed content may include:

```text
allowed
local-only
```

External embedding providers may receive only:

```text
allowed
```

The database selection logic filters out `local-only` content before it reaches an external embedding provider.

## Generation Gate

Semantic retrieval may return local-only material for local use.

Before retrieved content is assembled into context for an external generation model, policy is checked again.

Only `allowed` content may cross the external generation boundary.

This creates defense in depth:

```text
Vault
  |
  v
Ingestion Policy
  |
  v
Local Index
  |
  v
Retrieval
  |
  v
External Generation Policy
  |
  v
External Model
```

## Logging Policy

Normal application logs may include:

- vault-relative source path
- document UUID
- indexing result
- chunk count
- timing data
- error type

Normal logs should not include:

- note bodies
- chunk bodies
- retrieved generation context
- credentials
- API keys
- sensitive frontmatter content

This prevents logs from becoming an accidental secondary copy of the vault.

## Public Repository Boundary

The public repository and Wiki must never contain:

- real private notes
- journal entries
- employer documentation
- credentials
- private hostnames
- private IP addresses
- private database dumps
- real Syncthing identifiers
- private repository URLs
- API keys or tokens

Only synthetic or deliberately sanitized content belongs in the public project.

## Operator Workflow

When adding or importing content:

1. Decide whether the note may be indexed.
2. Decide whether its contents may leave the local environment.
3. Set `ai_access` explicitly when needed.
4. Use path or note-type exclusions for broad categories of sensitive content.
5. Treat missing `ai_access` as local-only.
6. Validate policies before indexing a real vault.
7. Review external-provider configuration before enabling external embeddings or generation.

## Defense in Depth

Privacy does not depend on a single control.

The project combines:

- private source storage
- public repository hygiene
- secret separation
- path exclusions
- note-type exclusions
- note-level privacy metadata
- ingestion-time checks
- persisted policy state
- embedding-time checks
- generation-time checks
- safe logging practices

A failure at one layer should not automatically authorize disclosure at another.

## Guiding Principle

Local search permission is not the same as permission to disclose content externally.

The system should always preserve that distinction.