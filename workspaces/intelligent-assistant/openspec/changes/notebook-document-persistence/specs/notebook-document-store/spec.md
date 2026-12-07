# Spec Delta: notebook-document-store

## ADDED Requirements

### Requirement: Document metadata persistence table

The system SHALL persist notebook document metadata in a Knex table `ia_notebook_documents` with columns: `id` (UUID primary key), `session_id`, `user_id`, `title`, `file_name` (original upload filename, nullable), `file_type`, `status`, `error` (nullable), `file` (nullable `bytea`), `created_at`, `updated_at`. The table SHALL enforce uniqueness of `(session_id, title)` and index `session_id`. The migration SHALL live in `plugins/intelligent-assistant-backend/migrations/` with a working `down`. Re-uploading a document with an existing title SHALL replace that row's content (preserving its id and `created_at`).

#### Scenario: Migration up and down

- **WHEN** the plugin runs `migrate()` against a database without the table
- **THEN** the table is created with the columns, unique constraint, and index above, and a subsequent `down` drops it

#### Scenario: Duplicate title within a session is rejected

- **WHEN** a row is inserted with a `(session_id, title)` pair that already exists
- **THEN** the insert fails with a uniqueness violation

### Requirement: Raw bytes stored at upload with size cap

The system SHALL store the raw uploaded file bytes in the `file` column at upload time, and MUST reject persistence of bytes exceeding the configured maximum file size (default 20MB).

#### Scenario: Bytes persisted on upload

- **WHEN** a document is uploaded with a valid file under the size cap
- **THEN** the inserted row contains the raw bytes and `status: uploading`

#### Scenario: Oversized file rejected before DB write

- **WHEN** the uploaded file exceeds the maximum size
- **THEN** no row is persisted and the upload fails with a client error

### Requirement: Blob cleared after successful vectorization

The system SHALL clear the `file` blob of a document row when its processing completes successfully, and SHALL retain the blob when processing fails.

#### Scenario: Success clears the blob

- **WHEN** a document row transitions to `completed`
- **THEN** its `file` column is NULL

#### Scenario: Failure retains the blob

- **WHEN** a document row transitions to `failed`
- **THEN** its `file` column still contains the raw bytes (unless cleanup already removed them)

### Requirement: Store API

The system SHALL expose a `DocumentStore` (Knex-backed, following the `McpUserSettingsStore` pattern) owning all access to `ia_notebook_documents`, including insert, lookup by `(session_id, title)`, list by session, status/error update, blob clear, delete, delete-by-session, and a stale-processing sweep operation. All document access SHALL go through this store.

#### Scenario: List by session

- **WHEN** documents exist for a session and `listBySession` is called
- **THEN** all rows for that `session_id` are returned

#### Scenario: Session deletion removes document rows

- **WHEN** a session is deleted
- **THEN** all document rows for that `session_id` are removed
