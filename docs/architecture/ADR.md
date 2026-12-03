# Architecture Decision Records — HandbookHub

These records cover the ₹35,000 bounded pilot for one SMB, up to 20 articles and editor/approver/staff roles.

## ADR-001 — Next.js full-stack application with PostgreSQL full-text search

- **Status:** Accepted
- **Context:** The pilot needs an editorial UI, staff search and an HR export, with no chat answer or external AI. Database search is sufficient at 20 articles.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and PostgreSQL full-text search. Use a generated/search-maintained `tsvector` over title/body, ranked by the approved rule and filtered by department before results are returned. Use escaped highlight fragments, not raw HTML.
- **Consequences:** No embedding service, vector database or chat provider is added. The client must approve hosting and the 20-article limit. A larger corpus, OCR or semantic/chat search requires a new ADR and scope/price review.

## ADR-002 — Versioned revisions with explicit live revision

- **Status:** Accepted
- **Context:** The top-priced pilot needs editorial control. Editing a published article must not silently change what staff see before approval.
- **Decision:** Store `Article` separately from immutable `Revision` records. `Article.liveRevisionId` points to the approved searchable revision. Edits create a new draft revision; approval moves the live pointer in one transaction and records reviewer/reason/timestamp. Retired articles keep revision history but are removed from search.
- **Consequences:** Staff see only the approved live revision and stale reviews are detectable by version. Storage for up to 20 articles with bounded revisions is acceptable. The client must approve revision retention and retirement behavior.

## ADR-003 — Role- and department-scoped authorization

- **Status:** Accepted
- **Context:** Editor, approver and staff permissions differ, and department filtering is a data-access boundary, not a cosmetic filter. There is no public handbook.
- **Decision:** Use one maintained authentication mechanism with secure sessions and server-side role/department checks on every article, revision, search and export query. Editors may submit but not publish; approvers may publish/reject/retire; staff may read/search only published live revisions in assigned departments. Worker may index but not approve.
- **Consequences:** No public signup or cross-company search is built. The client must supply role/department assignments and offboarding ownership. A multi-company portal or finer ACL model needs a new ADR and price.

## ADR-004 — Privacy-bounded no-result log and synchronous CSV export

- **Status:** Accepted
- **Context:** HR needs evidence of content gaps, but search text can contain personal or sensitive information. The pilot needs a useful report, not an analytics platform.
- **Decision:** Record a `SearchGap` only when a search returns zero results, with the approved query/department/timestamp/actor-or-pseudonym fields and a configured retention deletion job. Deduplicate repeated identical searches only under the approved rule. Generate HR's CSV synchronously for the approved range, escape spreadsheet formula prefixes and write an export audit record.
- **Consequences:** HR gets actionable gaps without logging every successful search. The client must approve fields, retention and access. High-volume analytics, full search telemetry or external BI requires new scope and privacy review.
