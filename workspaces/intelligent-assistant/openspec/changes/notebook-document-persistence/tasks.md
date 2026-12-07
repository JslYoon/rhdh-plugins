# Tasks: Notebook Document Persistence

## 1. Database layer (notebook-document-store)

- [x] 1.1 Add migration `plugins/intelligent-assistant-backend/migrations/<timestamp>_add_notebook_documents.js` creating `ia_notebook_documents` (id UUID PK, session_id, user_id, title, file_type, status, error, file bytea, created_at, updated_at; unique (session_id, title); index on session_id; working `down`)
- [x] 1.2 Define the row type (`IaNotebookDocumentRow`) and status union in the backend
- [x] 1.3 Implement `DocumentStore` (Knex, modeled on `McpUserSettingsStore`) in `src/service/notebooks/documents/documentStore.ts` with insert, findBySessionAndTitle, listBySession, updateStatus, clearBlob, delete, deleteBySession, markStaleProcessingFailed
- [x] 1.4 Write unit tests for `DocumentStore` covering insert, uniqueness violation, listBySession, status update, blob clear, delete-by-session, and the sweep operation

## 2. Async upload pipeline (notebook-document-pipeline)

- [x] 2.1 Pass `database` from `plugin.ts` into `createNotebooksRouter` and construct the knex-backed `DocumentStore`
- [x] 2.2 Extract the shared pipeline method on `DocumentService` (set `processing` → convertToMarkdown → uploadFile → upsertDocument → `completed` + clear blob; on error → `failed` + persisted error) with the store injected
- [x] 2.3 Refactor `PUT /v1/sessions/:sessionId/documents` to validate, insert the row with raw bytes (re-checking the size cap), return 202 immediately, and fire the pipeline in the background
- [x] 2.4 Update `notebooksRouter.test.ts`: upload returns 202 after only the DB write (vector-store calls not awaited), document appears with `processing` status, invalid uploads rejected before persistence
- [x] 2.5 Write pipeline unit tests in `documentService.test.ts`: success path clears blob, failure path persists error and retains blob

## 3. Read paths and consistency (notebook-document-reads)

- [x] 3.1 Switch `listDocuments` to read from `DocumentStore`, preserving the `fileType` filter and `created_at` sort, adding `status`/`error` fields
- [x] 3.2 Switch the status endpoint (`GET .../documents/:documentId/status`) to read from `DocumentStore` (404 on unknown document)
- [x] 3.3 Implement staleness-on-read in list and status reads (TTL default 10 min, configurable via `intelligent-assistant.notebooks.documentStaleAfterMinutes`); reads do not rewrite rows
- [x] 3.4 Add the boot-time sweep call after `migrate()` in the notebooks-enabled branch of `plugin.ts`
- [x] 3.5 Update rename (`PATCH`) and delete (`DELETE`) document routes to update/remove DB rows (409 on title conflict), and `SessionService.deleteSession` to call `deleteBySession`
- [x] 3.6 Derive session `document_count` from the store instead of the vector store
- [x] 3.7 Write unit tests: immediate visibility, failed-with-error listing, staleness-on-read (no row rewrite), boot sweep, rename/delete consistency, document count

## 4. Retry endpoint (notebook-document-pipeline)

- [x] 4.1 Add `POST /v1/sessions/:sessionId/documents/:documentId/retry` with upload's middleware stack (expensiveRateLimiter, iaNotebooksPermission, requireSessionOwnership); 404 missing, 409 non-failed, 410 gone-blob, success re-drives the shared pipeline from stored bytes
- [x] 4.2 Write router unit tests for all retry states and permission gating

## 5. Shared types (notebook-document-api-types)

- [x] 5.1 Export the document status union, extended `SessionDocument` (additive `status`/`error`), and retry response type from `intelligent-assistant-common`
- [x] 5.2 Run `yarn build:api-reports:only --ci` from the workspace root and commit the updated API report

## 6. End-to-end and release

- [x] 6.1 e2e coverage: existing UI flows (upload → immediate sidebar visibility → persistence across close/reopen → rename → delete) run against the new backend; status-indicator and retry-button e2e lands with the FE sibling epic (UI surface does not exist yet). Note: local Playwright runs are blocked by a pre-existing app-load failure on main (verified identical on a clean tree); CI runs the suite.
- [x] 6.2 Update the backend README: new table, retry endpoint, status lifecycle, staleness config, blob retention and DB-sizing note
- [x] 6.3 Add changesets for `intelligent-assistant-backend` and `intelligent-assistant-common`
- [x] 6.4 Run workspace gates: `yarn tsc`, `yarn prettier:check`, filtered package tests; verify all tasks against specs before archiving
