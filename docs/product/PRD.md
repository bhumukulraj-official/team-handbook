# Product requirements — HandbookHub

Status: proposed for client confirmation. Budget envelope: ₹35,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Staff cannot find the current SOP or policy, so they ask HR the same questions. The pilot must provide controlled publishing, department-safe search and evidence of what staff could not find. It must not generate an answer.

## Users and intended result

- **Editor:** creates and submits article revisions for assigned departments; cannot publish.
- **Approver/HR:** reviews/publishes/rejects/retires revisions and exports the search-gap report.
- **Staff searcher:** searches only published live articles in assigned departments and sees ranked excerpts.
- **Worker/service:** maintains the search index and no-result log; cannot approve content.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Let editors create and submit up to 20 department/status articles with immutable revisions.
2. **F2:** Let approvers publish or reject a submitted revision with a reason, and retire published articles; only the approved live revision is searchable.
3. **F3:** Index published title/body with PostgreSQL full-text search and return department-filtered ranked articles with escaped highlighted excerpts and links.
4. **F4:** Show a truthful empty result when nothing matches, without writing an answer, and record a privacy-bounded no-result search-gap event.
5. **F5:** Let HR export the search-gap report to CSV with an audit record and retention-approved fields.

## Main user journey

An editor drafts an article and submits it for review. The approver publishes or rejects it with a reason; only the approved live revision becomes searchable. Staff search within their departments and open ranked excerpts. A no-result search shows an honest empty state and creates a privacy-bounded gap record. HR exports the gap report to decide what to write or revise. A failed save/index/export stays visible for retry, and a rejected revision never becomes searchable.

Domain lifecycle proposal: `draft → review → published → searchable → retired`.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove unauthorized department access, rejected revision visibility, stale review, no-result logging, failed index and unauthorized/failed export before go-live.
- Prove only the approved live revision is searchable after multiple edits and that retirement removes it.
- No unsupported claims of answer accuracy, semantic search, reduced HR tickets or compliance. Agree numeric targets using a client-approved representative article set before acceptance.

## Dependencies and launch constraints

- The client supplies departments, role assignments, article format/limits, ranking/highlight rules, revision ownership, no-result retention/privacy and export fields (`PILOT_SPEC.md` §3).
- Search uses the application database only. Chat answers, embeddings, OCR of scans, cross-company search and unlimited articles are excluded.
- Search shows article text; it does not produce a written answer.

## Non-functional baseline

Use HTTPS, server-side secrets, secure sessions, role/department-scoped authorization, input limits, safe rich-text handling and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable search screens. Baseline workload is one business and 20 articles, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. HH-01 through HH-05 and HH-07 are unresolved build/acceptance blockers; HH-08 is a commercial gate. HH-06 records the resolved decision to include the editorial workflow and search-gap export at ₹35,000.
