# Design: Notebook Document Persistence

## Context

The notebooks feature (`plugins/intelligent-assistant-backend/src/service/notebooks/`) stores sessions and documents entirely in lightspeed-core vector stores via `VectorStoresOperator`. The plugin's only DB table today is `lightspeed_mcp_user_settings` (migrations in `plugins/intelligent-assistant-backend/migrations/`, Knex client obtained via `DatabaseService` in `plugin.ts`; see `McpUserSettingsStore` for the established store pattern).

Current upload flow (`notebooksRouters.ts`, `PUT /v1/sessions/:sessionId/documents`): validate title/fileType → `fetchSession` (ownership) → `convertToMarkdown` (unpdf for PDFs, synchronous and slow) → `documentService.uploadFile` (Files API) → respond 202 → background promise calls `upsertDocument` (vector-store attach). `listDocuments`/`getFileStatus` read the vector store. Failures in the background promise are logged only.

Key constraint: `document_id` is the document title throughout the external API (upload, list, rename, delete, status). The FE is a sibling epic and depends on the current response shape.

## Goals / Non-Goals

**Goals:**

- Upload response is near-instant (202 after the DB write only)
- Document appears in `listDocuments` immediately after upload with a `processing` status
- Document survives navigation away/return and plugin restart (completed stays completed; interrupted becomes failed + retryable)
- Failed uploads show an error state and are retryable via `POST .../documents/:documentId/retry` without re-uploading the file
- All new endpoints permission-gated like existing notebook routes

**Non-Goals:**

- Frontend consumption of status/retry (sibling FE epic)
- Object-storage backend (DB blob for v1; swappable behind the `DocumentService` seam later)
- Distributed/queued processing across plugin replicas
- Migration of already-uploaded historical documents (they live only in vector stores; the DB table starts empty)

## Decisions

### D1: Table schema and document identity

Table `ia_notebook_documents`: `id` (UUID PK, internal), `session_id` (indexed), `user_id`, `title`, `file_name` (original upload filename, nullable — needed because `convertToMarkdown` validates the filename's extension against `file_type`, so the pipeline can only be re-driven on retry if the original name is retained), `file_type`, `status` (`uploading|processing|completed|failed`), `error` (nullable text), `file` (`bytea`, nullable), `created_at`, `updated_at`. Unique on `(session_id, title)` to preserve today's title-keyed semantics; rename updates the row's title. Re-uploading an existing title replaces the row's content (preserving id and `created_at`) to keep the previous replace-on-upload API semantics.

- External `document_id` remains the title for API compatibility (additive fields only: `status`, `error`). The UUID `id` is internal.
- Alternative considered: expose the UUID as `document_id`. Rejected — breaking change to every FE flow and sibling mutations for no functional gain in v1.

### D2: Blob lifecycle

Raw bytes written at upload time (after the existing multer 20MB cap; size re-checked before the DB write). Blob cleared on successful vectorization to bound DB growth; retained on failure so retry needs no re-upload. A `completed` row therefore has `file = NULL`; a `failed` row may also have `file = NULL` (e.g. failure after a partial cleanup) — retry of such a row returns a client error telling the user to re-upload.

- Alternative considered: always retain bytes. Rejected — unbounded DB growth proportional to notebook usage.

### D3: Async pipeline and state machine

Upload route: validate → ownership check → insert row (`status: uploading`, blob) → respond 202 → fire-and-forget pipeline. Pipeline (one shared method on `DocumentService`, used by both upload and retry): set `processing` → `convertToMarkdown` → `uploadFile` (Files API) → `upsertDocument` (vector-store attach, which already handles delete-then-recreate + rollback) → `completed` + clear blob; any failure → `failed` with the error string persisted.

- The pipeline remains an in-process promise; the DB status machine is what makes interruption _survivable_ (D5), not distributed.

### D4: Read paths from the DB

`listDocuments` and `getFileStatus` read `ia_notebook_documents` instead of `vectorStores.files.list`. The `fileType` query filter and `created_at` sort are preserved. Staleness-on-read: a `processing` row whose `updated_at` is older than a TTL (default 10 minutes, configurable via `intelligent-assistant.notebooks.documentStaleAfterMinutes`) is reported as `failed` with a stale error message; the row is not rewritten on read (the sweep or a retry does that).

- `document_count` in `SessionService` also switches to a DB count.

### D5: Restart recovery

Boot-time sweep (after `migrate()`, inside the notebooks-enabled branch of `plugin.ts`): any row still in `uploading` or `processing` is marked `failed` with an interrupted-by-restart error. Combined with D4's staleness-on-read, a crashed replica's rows surface as failed + retryable either at the next boot or on first read.

### D6: Retry endpoint

`POST /v1/sessions/:sessionId/documents/:documentId/retry`, middleware stack identical to upload (`expensiveRateLimiter`, `requirePermission(iaNotebooksPermission)`, `requireSessionOwnership`). Loads the row by `(session_id, title)`: 404 if missing; 409 if not in a failed (or stale-failed) state; 410 if the blob is gone. Resets to `processing` and re-runs the shared pipeline from the stored bytes. Idempotency comes from `upsertDocument`'s existing replace-by-title behavior.

### D7: Store seam

New `DocumentStore` (Knex, modeled on `McpUserSettingsStore`) owns all table access; `DocumentService` gains the store plus the pipeline and keeps its vector-store responsibilities. Object storage can later replace the blob columns behind the store interface.

### D8: Shared types

`intelligent-assistant-common` gains the document status union, extended `SessionDocument` (additive `status`, `error`), and the retry response type. New export surface → API report update required.

## Risks / Trade-offs

- [PostgreSQL-only `bytea`] → Acceptable: RHDH deployments are Postgres. Documented in the migration.
- [DB growth from failed-but-never-retried blobs] → Blob only retained for `failed` rows; document retention behavior in README. Possible future cleanup job is out of scope.
- [Fire-and-forget pipeline lost on crash mid-processing] → Boot sweep + staleness-on-read mark those rows failed + retryable (the file bytes survive, so retry is lossless).
- [Two sources of truth (DB row + vector-store entry) can drift] → DB is authoritative for listing/status; vector store is the index. Rename/delete/session-delete all update both, and retry's upsert replaces by title. Drift degrades gracefully: a vector-store entry without a DB row is invisible (consistent with "not uploaded"); the reverse shows failed + retryable.
- [Race: concurrent upload and rename/delete of the same title] → Unique `(session_id, title)` constraint plus `upsertDocument`'s existing replace semantics; worst case is a failed pipeline marking the row `failed`, recoverable via retry.
- [Staleness TTL too aggressive marks slow-but-healthy processing as failed] → Default 10 min is generous vs. observed parse/attach times; configurable; a false negative is self-healing (retry re-drives the same bytes).

## Migration Plan

1. Additive migration (new table only) — safe to deploy ahead of code; rollback is `dropTableIfExists`.
2. Deploy backend code; existing vector-store documents remain functional for queries but will not appear in `listDocuments` until re-uploaded (accepted gap — notebooks is a tech-preview feature and the ticket scopes v1 to the new table; noted as an open question if backfill is wanted).
3. Follow-up FE epic consumes the new fields.

## Open Questions

- Backfill: should a one-time sync create DB rows for documents already in existing vector stores (title/file_type/completed, no blob)? Ticket says v1 table starts empty; flag for the FE epic if users complain about disappearing documents.
- Should the boot sweep also auto-retry interrupted rows instead of marking them failed? Current decision: no — explicit user retry keeps the expensive rate limiter meaningful.
