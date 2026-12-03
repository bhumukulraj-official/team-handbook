# Architecture — HandbookHub

Status: proposed minimal design for the ₹35,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with PostgreSQL full-text search.** Modules: identity/departments → article/revision editor → review queue/publish/retire → search index → staff search/excerpts → no-result gap log → HR CSV export → audit/error handling. Every mutation passes server-side validation and role/department authorization.

Data flow: editor draft → submitted revision → approver decision → live revision pointer → index update → department-filtered search → ranked escaped excerpts. A no-result query writes a bounded gap event; HR exports approved fields. Failed index or export is visible and retryable, never a false success.

## Conceptual data model and access

- `Article(id,businessId,departmentId,title,status,liveRevisionId,createdBy,createdAt,updatedAt)` — Editor read/create/update own drafts; Approver read/publish/retire; Staff read published in assigned departments.
- `Revision(id,articleId,version,title,body,status,submittedBy,reviewedBy,reviewReason,createdAt)` — Editor create/read own; Approver read/decide; Staff read only the live published revision. Unique article + version.
- `SearchGap(id,businessId,departmentId,query,resultCount,actorOrPseudonym,createdAt,retentionUntil)` — Worker create; Approver/HR read/export; Staff no read.
- `ExportBatch(id,businessId,rangeStart,rangeEnd,rowCount,checksum,createdBy,createdAt)` — Approver/HR read/create; service append.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Approver read; service append. Redact sensitive query/body fields.

All entities carry stable IDs, business scope and created/updated timestamps. `Article.liveRevisionId` and revision foreign keys guarantee one approved searchable version. Department scope is enforced in queries. Exact full-text index, revision retention and the 20-article constraint are implemented after HH-01 to HH-05 close.

## State flow and invariants

`draft → review → published → searchable → retired`

- Editor submit: `draft → review`; rejection returns to `draft` with reason and requires a new revision.
- Approver publish: `review → published`; successful indexing: `published → searchable`.
- Failed indexing leaves the revision published but not searchable and retryable; staff cannot see it.
- Retire: `published|searchable → retired`; the search index removes it and history remains auditable.
- Editing a published article creates a new draft revision and does not change the live searchable revision until approval.

Reject stale-version reviews and actions that do not apply to the current state. A failed index/export preserves retryable state and visible evidence. No search result or preview publishes content.

## Security and privacy model

- Single-company scope. Every article, revision, search, gap and export query checks business and department/role scope; no public routes.
- Use one maintained auth mechanism with secure sessions. Editors cannot publish; approvers cannot silently edit another's draft; worker cannot approve; staff see only published live revisions.
- Sanitize article rich text with an allowlist and escape search highlights. Validate query length, department IDs and export range; parameterize database access and rate-limit public-facing entry points if any are exposed.
- Log only approved no-result fields and apply retention deletion. Mask/pseudonymize actor per policy; escape spreadsheet formula prefixes in CSV.
- Use synthetic articles until the client approves production content, retention and backup. No external search/AI provider receives content.

## Product-specific safety / design decisions

- Department filtering is an authorization boundary before ranking/results, not a cosmetic filter.
- Search returns article text and never generates an answer.
- Only the approved live revision is searchable; rejected/retired content is excluded.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
