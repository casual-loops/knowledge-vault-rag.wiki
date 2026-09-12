# Troubleshooting

## Purpose

This page covers common development and operational problems for Knowledge Vault RAG.

Use it as a quick triage reference before deeper investigation.

## Application Cannot Connect to PostgreSQL

Check:

- PostgreSQL is running
- the configured database host is reachable
- the database name is correct
- the username and password are correct
- the database is listening on the expected interface
- PostgreSQL access rules allow the client
- the local `.env` contains the correct `DATABASE_URL`

A basic connection failure usually points to configuration, authentication, routing, or PostgreSQL listener settings.

## Schema Errors

If application code reports missing columns or tables:

1. Confirm the latest migration files exist locally.
2. Run the schema application script.
3. Confirm each migration reports as applied.
4. Re-run the failing operation.
5. Run the test suite.

Example:

```powershell
python scripts\apply_schema.py
```

## Pytest Permission Errors on Windows

Symptoms may include:

```text
PermissionError: [WinError 5] Access is denied
```

for `.pytest_cache` or the user temp directory.

Check ownership and permissions on the affected directory.

If necessary, from an elevated PowerShell session:

```powershell
takeown /F .pytest_cache /R /D Y
```

Grant the current user access, then remove the stale cache directory and run `pytest` again.

Avoid permanently working around the issue with alternate temp paths if the underlying Windows permissions can be corrected.

## Note Reports as Excluded

A note may be excluded because of:

- an excluded vault-relative path
- an excluded note type
- `ai_access: exclude`

Check configuration and frontmatter before assuming ingestion failed.

## Note Reports as Unchanged

`unchanged` means the stored content hash matches the current note.

No document or chunk rewrite is required.

This is expected behavior for repeated ingestion of unchanged content.

## Local-Only Note Has No Embedding

This is expected.

A note with:

```yaml
ai_access: local-only
```

may exist in the local searchable index but must not be sent to an external embedding provider.

The external embedding workflow intentionally skips it.

## Excluded Note Is Missing From PostgreSQL

This is expected.

A note with:

```yaml
ai_access: exclude
```

must not enter the searchable document or chunk tables.

## Embedding Script Returns Zero

If:

```powershell
python scripts\embed_sample_vault.py
```

returns:

```text
embedded chunks: 0
```

check whether all eligible chunks already have embeddings.

Repeated runs should normally return zero until new or changed eligible chunks appear.

## Changed Note Does Not Re-Embed

Check that ingestion ran after the note changed.

The expected lifecycle is:

```text
note changes
  |
  v
old chunks replaced
  |
  v
new chunks have NULL embeddings
  |
  v
embedding workflow detects them
  |
  v
new vectors are stored
```

If the note remains `unchanged`, confirm the file was actually saved and that the content differs.

## Semantic Search Returns Unexpected Ranking

The deterministic development provider does not understand semantics.

It produces repeatable vectors for testing infrastructure behavior only.

With the deterministic provider, validate:

- search executes successfully
- top-k works
- filters work
- results are reproducible

Do not evaluate semantic quality from deterministic-provider ranking.

## Semantic Search Returns No Results

Check:

- documents were ingested
- eligible chunks were embedded
- `document_chunks.embedding` is not `NULL`
- metadata filters are not too restrictive
- the query provider uses the same vector dimensions as stored embeddings

## Vector Dimension Error

pgvector requires matching vector dimensions.

The current schema expects 1536-dimensional vectors.

Ensure the embedding provider used for persisted vectors and search queries returns the same dimensionality.

## Topic Filter Returns Nothing

Check the note metadata format.

Topic data may be stored as a list:

```yaml
topic:
  - privacy-demo
```

or as a single value, depending on the note.

Confirm the stored metadata matches the expected filter value.

## OpenAI Provider Does Not Activate

The provider factory uses the OpenAI adapter only when an API key is configured.

If no key exists, the deterministic provider is used.

Check the local `.env` for:

```text
OPENAI_API_KEY=
```

A blank value means external OpenAI embeddings are disabled.

## OpenAI API Call Fails

Check:

- the API key is valid
- API billing is configured
- the selected model is available
- network connectivity exists
- the request is not blocked by local security controls

Do not place API keys in logs, screenshots, issues, or the public repository.

## Git Pull Creates Unexpected Merge History

If a pull request has already been merged remotely while the same commit still exists locally, a normal `git pull` can create redundant local history.

When the working tree is clean and remote `main` is authoritative:

```powershell
git fetch origin
git reset --hard origin/main
```

Use this only when you are certain there are no local changes that need to be preserved.

## Git Reports Untracked Diagnostic Scripts

Temporary verification scripts may remain after a branch reset because untracked files are not removed automatically.

Review them before deleting.

Keep reusable development tools, but remove one-off diagnostic scripts that are no longer needed.

## Whitespace Check Fails

Run:

```powershell
git diff --check
```

If it reports trailing whitespace, remove spaces from the affected blank lines and run the command again.

A clean result produces no output.

## General Validation

Before committing application changes:

```powershell
pytest
```

```powershell
git diff --check
```

```powershell
git status --short
```

The expected final state before commit is:

- all tests passing
- no whitespace errors
- only intentional files modified

## FastAPI Service Does Not Start

Confirm the Python virtual environment is active:

`.\.venv\Scripts\Activate.ps1`

Then start the service:

`uvicorn knowledge_rag.api.main:app --reload`

If Uvicorn cannot import the application, confirm the command is being run from the repository root.

## Health Endpoint Returns 503

A `503` response from `GET /health` means a required dependency is unavailable.

The current health check validates PostgreSQL connectivity.

Check:

- PostgreSQL is running
- The database host is reachable
- The local `.env` contains the correct connection string
- `pg_hba.conf` permits the client
- PostgreSQL authentication succeeds

The public API response intentionally does not expose the underlying connection error.

## Query Endpoint Returns 422

HTTP `422` indicates request validation failed.

Check:

- `query` is present
- `query` is not empty
- `top_k` is between `1` and `25`
- Optional filters are not empty strings

## Query Endpoint Returns 503

HTTP `503` from `POST /query` indicates an operational failure in the query pipeline.

Possible causes include:

- Database connectivity failure
- Embedding-provider failure
- Retrieval failure

The API intentionally returns a generic message rather than exposing database details, provider errors, note content, or internal exception text.

Review application logs and dependency health locally for the underlying cause.

## Escalation Path

If a problem is not explained here:

1. Capture the exact error.
2. Identify the failing layer.
3. Reproduce it using synthetic sample content when possible.
4. Check recent schema and application changes.
5. Confirm privacy policy is not causing the behavior intentionally.
6. Add an automated regression test when the issue is fixed.