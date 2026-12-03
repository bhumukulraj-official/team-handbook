# Deployment, integrations and operations — HandbookHub

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database or production URL exists yet. Runtime: one Next.js full-stack application with PostgreSQL full-text search and server-side editorial/reporting modules. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database with full-text search support and private search-gap export storage.
- Client HR owner supplies departments and editor/approver/staff assignments (HH-01), article body format/rich-text allowlist/title/body limits and 20-article counting rule (HH-02), ranking/excerpt/highlight/tie-break rules (HH-03), revision approval/rejection/retirement/live-revision behavior (HH-04), no-result fields/actor identification/retention/deduplication/CSV fields (HH-05), representative 20-article fixture and acceptance signatory.
- No chat, embeddings, OCR or external search/provider account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify department-scoped editorial workflow, full-text ranking/highlight escaping, no-result logging and CSV export with synthetic articles/staff. Confirm only published revisions are searchable and a rejected/stale revision cannot become live. Any future AI answer, embeddings or external search service needs a new ADR, privacy review, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production departments, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and staff/editor/approver sessions.
- `ARTICLE_LIMIT=20`, `ARTICLE_TITLE_MAX_CHARS`, `ARTICLE_BODY_MAX_CHARS`, `RICH_TEXT_ALLOWLIST` — approved content bounds.
- `SEARCH_RANKING_CONFIG`, `SEARCH_EXCERPT_MAX_CHARS`, `SEARCH_TIE_BREAK` — reproducible search behavior.
- `NO_RESULT_RETENTION_DAYS`, `NO_RESULT_ACTOR_MODE`, `NO_RESULT_DEDUP_WINDOW` — privacy-bounded gap logging.
- `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_FIELDS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private HR export, retention and sanitized logging.

Never commit real staff queries, article drafts, credentials or session secrets. Use synthetic articles/staff until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL with the approved full-text configuration and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F5 smoke and failure cases: unauthorized department access, rejected revision, stale approval, empty search/no-result logging and failed export.
4. Verify hand-checked ranking/excerpts/highlight escaping, department filtering before results, immutable revisions, publish/reject/retire behavior and HR CSV fields/formula escaping. Replay no-result/export requests and confirm deduplication/idempotency.
5. Deploy production only after client approval. Record version, migration, article/search/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client HR owner/technical contact owns database/export backups and staff/article/query retention. Proposed baseline until HH-05/HH-07 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Article/revision/no-result/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe editorial conflicts, search errors, no-result volume, export failures, database/full-text health and backup age. Alert through one client-approved channel without staff query payloads or secrets. No external per-search provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect search/revision exposure:** unpublish/retire the affected revision, preserve revision/index evidence, correct department/ranking rules and reindex; verify unauthorized content is absent.
- **Staff/query data exposure:** revoke affected sessions/exports, stop public sharing, preserve sanitized evidence and notify the HR owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Database/search outage:** keep articles unpublished/unexported, preserve retryable state and reconcile revision/index/export versions after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
