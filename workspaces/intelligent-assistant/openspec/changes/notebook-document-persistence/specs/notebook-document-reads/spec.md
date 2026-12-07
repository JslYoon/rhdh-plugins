# Spec Delta: notebook-document-reads

## ADDED Requirements

### Requirement: listDocuments reads from the database

`GET /v1/sessions/:sessionId/documents` SHALL return documents from the `ia_notebook_documents` table, not the vector store. Each returned document SHALL include `document_id` (the title), `source_type`, `created_at`, `updated_at`, and the additive fields `status` and `error`. The existing `fileType` query filter and `created_at` sort behavior SHALL be preserved.

#### Scenario: Document visible immediately after upload

- **WHEN** a document was just uploaded and its async processing has not finished
- **THEN** `listDocuments` already includes it with `status: processing` (or `uploading`)

#### Scenario: Failed document shows error state

- **WHEN** a document's processing failed
- **THEN** `listDocuments` includes it with `status: failed` and the persisted `error` detail

#### Scenario: File type filter

- **WHEN** `listDocuments` is called with a `fileType` query parameter
- **THEN** only documents whose `file_type` matches are returned

### Requirement: Status endpoint reads from the database

`GET /v1/sessions/:sessionId/documents/:documentId/status` SHALL read the document's state from the `ia_notebook_documents` table and return the status and, when present, the error detail.

#### Scenario: Status of a processing document

- **WHEN** the status endpoint is called while the pipeline is running
- **THEN** the response reflects the current persisted status

#### Scenario: Status of an unknown document

- **WHEN** the status endpoint is called for a document that does not exist in the session
- **THEN** the request fails with 404

### Requirement: Restart recovery sweep

At plugin startup, the system SHALL mark every document row still in `uploading` or `processing` as `failed` with an error indicating interruption.

#### Scenario: Interrupted processing marked failed on boot

- **WHEN** the plugin starts and a row is in `processing` (left over from a previous process)
- **THEN** the row becomes `failed` with an interrupted error and is retryable

### Requirement: Staleness-on-read

Status and list reads SHALL treat a `processing` row whose `updated_at` is older than the configured staleness TTL (default 10 minutes, configurable via `intelligent-assistant.notebooks.documentStaleAfterMinutes`) as `failed`. Reads MUST NOT rewrite the row.

#### Scenario: Stale processing reported as failed

- **WHEN** a `processing` row's `updated_at` exceeds the TTL
- **THEN** list and status reads report it as `failed` without modifying the row

### Requirement: Mutations keep the database consistent

Rename (`PATCH .../documents/:documentId`), document deletion (`DELETE .../documents/:documentId`), and session deletion SHALL update or remove the corresponding `ia_notebook_documents` rows alongside the existing vector-store effects.

#### Scenario: Rename updates the row

- **WHEN** a document is renamed
- **THEN** the row's `title` is updated and a conflicting title in the same session fails with 409

#### Scenario: Document deletion removes the row

- **WHEN** a document is deleted from a session
- **THEN** its DB row is removed along with the vector-store entry

### Requirement: Document count from the database

Session `document_count` SHALL be derived from the `ia_notebook_documents` table.

#### Scenario: Count reflects persisted documents

- **WHEN** a session has 3 document rows
- **THEN** the session's `document_count` is 3
