# Spec Delta: notebook-document-pipeline

## ADDED Requirements

### Requirement: Upload persists to DB then returns 202 immediately

The `PUT /v1/sessions/:sessionId/documents` route SHALL validate the request (title, file type, size, session ownership), insert the document row with the raw bytes, and return HTTP 202 with the document id. The route MUST NOT await file parsing, Files API upload, or vector-store attachment before responding.

#### Scenario: Upload response is near-instant

- **WHEN** a valid document is uploaded
- **THEN** the response is 202 and returns after the DB insert only, with parse/upload/vectorize still pending

#### Scenario: Invalid upload rejected before persistence

- **WHEN** the upload is missing a title, has an unsupported file type, exceeds the size cap, or the session is not owned by the user
- **THEN** the request fails with a client error and no document row is created

### Requirement: Async processing state machine

After the 202 response, the system SHALL process the document asynchronously through the states `uploading → processing → completed` on success or `failed` on error, persisting each transition. On failure the system MUST persist the error detail in the `error` column. The pipeline (parse → Files API upload → vector-store upsert) SHALL be a single shared code path used by both upload and retry.

#### Scenario: Successful processing

- **WHEN** parse, upload, and vector-store attach all succeed
- **THEN** the row ends as `completed` with the blob cleared and no error

#### Scenario: Failed processing persists the error

- **WHEN** any pipeline step throws
- **THEN** the row ends as `failed` with the error message persisted in `error` and the blob retained

### Requirement: Retry without re-upload

The system SHALL expose `POST /v1/sessions/:sessionId/documents/:documentId/retry` that re-drives the shared pipeline from the stored bytes. It MUST use the same permission (`iaNotebooksPermission`), rate-limit tier (`expensive`), and session-ownership checks as the upload route.

#### Scenario: Successful retry

- **WHEN** the retry endpoint is called for a `failed` document with retained bytes
- **THEN** the pipeline re-runs from the stored bytes without any client file upload and the row transitions to `processing` then `completed`

#### Scenario: Retry of a non-failed document

- **WHEN** the retry endpoint is called for a document in `completed` or `processing` state
- **THEN** the request fails with 409 and no processing starts

#### Scenario: Retry of a missing document

- **WHEN** the retry endpoint is called for a document id that does not exist in the session
- **THEN** the request fails with 404

#### Scenario: Retry when bytes are gone

- **WHEN** the retry endpoint is called for a `failed` document whose blob is NULL
- **THEN** the request fails with a client error indicating the file must be re-uploaded

#### Scenario: Retry is permission-gated

- **WHEN** a user without the notebooks permission calls the retry endpoint
- **THEN** the request is denied like other notebook routes
