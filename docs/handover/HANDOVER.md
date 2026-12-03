# Handover — HandbookHub

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹35,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for revisions, approval, search, no-result logging and HR export |
| Live/staging application | Not deployed | HTTPS URL, editor/approver/staff access and smoke result |
| Database/schema/search index and migrations | Proposed only | Migration files, index configuration, export and tested isolated restore |
| Private search-gap export | Not configured | CSV sample, access policy and retention |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no chat/embeddings provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named HR signatory and approval date |

## Product-specific artifacts to verify

- Up to 20 department/status articles with immutable revisions and editor submission.
- Approver publish/reject with reason and retirement; only the approved live revision is searchable.
- PostgreSQL full-text ranked results with escaped highlights, department filtering and hand-checked ranking/tie-breaks.
- Truthful empty result plus privacy-bounded no-result record with approved actor/retention/deduplication fields.
- HR CSV export with approved fields, formula escaping and export audit; unauthorized department/export access is denied.

## Open integration/compliance gates

- HH-01: departments, editor/approver/staff assignments and multi-department membership — Client HR owner — **Open — blocker**.
- HH-02: article format, rich-text allowlist, title/body limits and 20-article counting rule — Client HR owner + Studio lead — **Open — blocker**.
- HH-03: full-text ranking, excerpt length, highlight escaping and tie-break rule — Studio lead + Client HR owner — **Open — blocker**.
- HH-04: revision approval, rejection reason, retirement and live-revision behavior — Client HR owner — **Open — blocker**.
- HH-05: no-result fields, actor identification, retention/deletion, deduplication and CSV fields — Client HR owner — **Open — blocker**.
- HH-06: editorial workflow and search-gap export included — Studio lead + Client owner — **Resolved for this pilot**.
- HH-07: named acceptance signatory and representative 20-article fixture — Client owner — **Open — blocker**.
- HH-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, search/ranking configuration, article/revision versions, synthetic fixtures, search-gap CSV and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies editorial workflow, search, no-result report and restore. Confirm article/revision/query/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, fixture IDs, article/search/export versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed HandbookHub editorial/search-gap pilot for one organization**. Do not call it built, AI-answered or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed staff queries/articles, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm departments/roles, article/ranking/revision rules, no-result privacy/export, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
