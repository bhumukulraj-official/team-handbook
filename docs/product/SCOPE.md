# Scope and commercial plan — HandbookHub

**Proposed bounded pilot, pending client acceptance.** Price: **₹35,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Editor creation/submission of up to 20 department/status articles with immutable revisions.
2. **F2:** Approver publish/reject with reason and retirement; only the approved live revision is searchable.
3. **F3:** PostgreSQL full-text indexing of published title/body, department-filtered ranked results with escaped highlighted excerpts and links.
4. **F4:** Truthful empty result without a generated answer, plus a privacy-bounded no-result search-gap record.
5. **F5:** HR CSV export of search gaps with approved fields and an export audit record.

One company, editor/approver/staff roles, department-scoped access, 20 articles and one production environment. No external search/AI provider is required.

## Explicitly excluded / later phase

Chat answers, embeddings, semantic/vector search, OCR of scans, cross-company search and unlimited articles. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹7,000 |
| Implement the approved pilot workflow | ₹19,250 |
| Acceptance tests and defect corrections | ₹5,250 |
| Deployment instructions and handover | ₹3,500 |
| **Total** | **₹35,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Departments/roles, article format/limits, ranking/highlight, revision and retention/export fields confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with unauthorized department, rejected revision, stale review, no-result logging, failed index and failed export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and search-gap export verification | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹17,500 on accepted quote/agreement; 50% ₹17,500 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms roles, departments and samples. Estimate duration after M1. Chat/semantic search, OCR, extra companies/articles, new roles or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Only the approved live revision is searchable. Draft, review, rejected and retired content must not appear.
- Department scope is a server-side authorization boundary, not only a UI filter.
- Search shows article text; it does not produce a written answer.
- No-result logging and export follow the approved privacy/retention fields; no full search telemetry is implied.
