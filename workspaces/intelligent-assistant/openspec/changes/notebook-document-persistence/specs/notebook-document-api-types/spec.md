# Spec Delta: notebook-document-api-types

## ADDED Requirements

### Requirement: Shared document status and response types

The `intelligent-assistant-common` package SHALL export the document status union (`uploading | processing | completed | failed`), a `SessionDocument` type extended with additive `status` and `error` fields, and a retry response type for FE consumption. Changes to existing response shapes MUST be additive only; `document_id` SHALL remain the document title.

#### Scenario: Common package exports the new types

- **WHEN** a consumer imports the document status union, extended `SessionDocument`, or retry response type from `@red-hat-developer-hub/backstage-plugin-intelligent-assistant-common`
- **THEN** the types are available and typecheck

#### Scenario: Existing response fields preserved

- **WHEN** the FE reads document list or upload responses
- **THEN** all previously available fields (`document_id`, `source_type`, `created_at`, `updated_at`, `session_id`, `message`) are still present with their prior meanings
