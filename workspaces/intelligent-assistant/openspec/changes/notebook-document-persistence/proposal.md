# Proposal: Notebook Document Persistence

Jira: RHIDP-18487 (parent epic RHIDP-17959, feature RHDHPLAN-1752)

## Why

Notebook document uploads today are parsed and uploaded to file storage inline before the API responds, then attached to the vector store in an untracked background promise. Documents are invisible in `listDocuments` until the background attach lands, failures are only logged (no error state, no retry), and the in-process promise dies on plugin restart. Users lose uploads with no feedback and no way to recover without re-uploading the file.

## What Changes

- Add a Knex table (`ia_notebook_documents`) persisting document metadata (id, session_id, user_id, title, file_type, status, error, created_at, updated_at) plus the raw file bytes as a `bytea` blob, with the existing 20MB cap enforced at persist time. Blob is cleared after successful vectorization and retained on failure for retry.
- Upload route (`PUT /v1/sessions/:sessionId/documents`) writes the DB row first, then returns HTTP 202 immediately; parse → Files API upload → vector-store upsert runs fully async with status transitions `uploading → processing → completed | failed`, failures persisted with error detail.
- `listDocuments` and the status endpoint (`GET .../documents/:documentId/status`) read from the DB table instead of the vector store, with additive `status`/`error` fields.
- New endpoint `POST /v1/sessions/:sessionId/documents/:documentId/retry` re-drives the pipeline from the stored bytes without re-uploading the file. Same permission/rate-limit posture as upload.
- Restart recovery: a boot-time sweep marks rows stuck in `uploading`/`processing` as `failed`; reads treat stale `processing` rows as failed (staleness-on-read).
- Document mutations stay consistent: rename (`PATCH`), delete (`DELETE`), and session deletion also update/remove DB rows.
- New/changed response types exposed via `intelligent-assistant-common` for FE consumption (additive only; `document_id` remains the title for API compatibility).
- External `document_id` stays title-based (current API contract); the table's UUID `id` is internal.

Out of scope (per ticket): frontend consumption of the new fields (sibling FE epic) and an object-storage backend (DB blob for v1; the store sits behind `DocumentService` so a storage backend can be swapped later).

## Capabilities

### New Capabilities

- `notebook-document-store`: Knex persistence for notebook document metadata and raw bytes — table schema, blob lifecycle (write at upload, clear on success, retain on failure), and title-keyed lookup semantics within a session.
- `notebook-document-pipeline`: The async upload/processing state machine — 202-after-DB-write upload flow, `uploading → processing → completed | failed` transitions with persisted errors, and the retry flow re-driving from stored bytes.
- `notebook-document-reads`: Document visibility — `listDocuments` and status reads sourced from the DB, including restart recovery (boot sweep) and staleness-on-read for stale `processing` rows.
- `notebook-document-api-types`: Shared response types in `intelligent-assistant-common` exposing document status, error detail, and retry responses for FE consumption.

### Modified Capabilities

(none — no existing specs in `openspec/specs/`)

## Impact

- **Code**: `plugins/intelligent-assistant-backend` (new migration + document store, `DocumentService`, `notebooksRouters.ts`, `plugin.ts` wiring of `database` into the notebooks router, `SessionService.deleteSession` cleanup), `plugins/intelligent-assistant-common` (new exported types).
- **APIs**: `PUT /v1/sessions/:sessionId/documents` response timing/semantics (202 now returned after DB write only — near-instant); `GET .../documents` and `GET .../documents/:documentId/status` gain `status`/`error` fields (additive); new `POST .../documents/:documentId/retry`.
- **Database**: new table in the plugin's migration set; PostgreSQL `bytea` blob (RHDH deployments are Postgres).
- **Dependencies**: none new.
- **Docs/release**: backend README (table, endpoint, status lifecycle, staleness config, blob retention), changesets for backend + common packages.
