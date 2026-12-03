# Pilot specification — HandbookHub

Status: **Proposed for client confirmation**. Price: **₹35,000**. Buyer: SMB with 20–200 employees. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Staff cannot find the current SOP or policy, so they ask HR the same questions. The buyer is the HR/owner at one SMB. The buyer pays the studio **₹35,000**; tax treatment is unconfirmed. The client pays hosting and other provider fees directly.

### Current workflow and cost baseline

Today staff ask HR for the same SOP/policy answers, HR searches shared drives or paper folders, and there is no reliable record of searches that fail. Cost sits in repeated HR interruptions, staff search time and outdated or uncontrolled copies. Before M1, confirm article count, searches and repeated HR requests per week, HR/admin minutes and current document-tool spend. No numeric time saving or answer-deflection rate is claimed.

### Jobs to be done

1. Let editors create and submit up to 20 department/status articles with revisions.
2. Let approvers publish or reject a revision with a reason; only published revisions are searchable.
3. Let staff search title/body with database full-text search and see ranked, department-filtered excerpts.
4. Let HR see and export no-result searches so content gaps become actionable.

### Client-showable outcome

The client can show a controlled handbook: a staff member sees only published articles for their departments, a rejected revision never becomes searchable, and HR can export a privacy-bounded list of searches that returned nothing. The search does not invent an answer.

### Constraints and assumptions

- One company, up to 20 articles, editor/approver/staff roles, department-scoped access and one production environment. No chat answers, embeddings, OCR of scans, cross-company search or unlimited articles.
- Search uses the application database only. No external search, AI or embedding provider is required.
- The client supplies departments, role assignments, sample articles, ranking/highlight expectations and the no-result retention/privacy rule.
- Success means F1–F5 pass, unpublished/unauthorized content never appears in search, rejected revisions are not searchable, no-result logging works and HR can export the report.

## 2. FRD-level behavior

### Roles and permissions

- **Editor:** creates articles/revisions and submits them for review; may read own drafts and published articles in assigned departments. Cannot publish directly.
- **Approver:** reviews submitted revisions, approves/publishes or rejects with a reason, retires published articles and exports the search-gap report. Cannot edit another editor's draft without creating a new revision.
- **Staff searcher:** reads/searches only published articles for assigned departments; may submit a no-result query through the search form. No editorial access.
- **Worker/service:** maintains the search index and records no-result events; cannot approve or publish.
- **Anonymous/public:** no access.

### F1 — Create and submit articles/revisions

- **Actor:** Editor.
- **Input:** title, body, department and optional revision note; submit action.
- **Output:** `Article` with a `Revision` in `draft`, then `review` after submission.
- **Validation:** title/body required and length-limited; department must be assigned; safe rich-text/HTML allowlist; at most 20 non-retired articles.
- **Empty state:** no articles shows a create action to editors and a truthful empty search to staff.
- **Error state:** validation or save failure preserves the draft and shows field errors; the article is not searchable until published.
- **Permission failure:** staff cannot create/edit; an editor cannot access another department's draft or publish.

### F2 — Review, approve/reject and retire revisions

- **Actor:** Approver.
- **Input:** submitted revision, approve/publish or reject with reason, optional retirement action.
- **Output:** published revision and searchable article, or rejected revision with reason; retired article removed from search.
- **Validation:** only a `review` revision can be approved/rejected; approval uses the submitted version, not a stale screen; retirement requires a reason.
- **Empty state:** no pending revisions shows an empty review queue.
- **Error state:** stale version or concurrent review is rejected and reloaded; a failed index update leaves the article non-searchable until retried.
- **Permission failure:** editor/staff/worker cannot approve, reject or retire; cross-department approval is denied.

### F3 — Index published title/body with database full-text search

- **Actor:** worker/service after approval.
- **Input:** published revision title/body/department and a search query.
- **Output:** ranked article IDs/excerpts for the caller's departments.
- **Validation:** only `published` revisions are indexed; department filter is applied before ranking/return; query length/syntax is bounded; highlights are escaped.
- **Empty state:** no published articles or no matches returns an empty result and no generated answer.
- **Error state:** index failure is visible to the approver and retryable; stale/unpublished content is not returned.
- **Permission failure:** search cannot bypass department scope; anonymous and cross-company queries are denied.

### F4 — Return ranked excerpts and record search gaps

- **Actor:** staff searcher; worker records the event.
- **Input:** query, optional department filter and result count.
- **Output:** ranked links with escaped highlighted excerpts; when result count is zero, a privacy-bounded `SearchGap` record.
- **Validation:** query is trimmed/length-limited; logging excludes user free text beyond the approved query field and stores actor or pseudonymous ID only per policy.
- **Empty state:** no results shows a truthful empty state and logs one gap event.
- **Error state:** logging failure does not fabricate results or block a retry; repeated identical searches follow the approved deduplication/retention rule.
- **Permission failure:** staff cannot read another department's gap report; only approver/HR can read/export it.

### F5 — Export search-gap report

- **Actor:** Approver/HR.
- **Input:** date range and optional department filter; CSV export.
- **Output:** CSV with query, result count, department, timestamp/pseudonymous actor and retention-approved fields, plus an export audit record.
- **Validation:** range/filters are bounded; only approved fields are exported; formula-like spreadsheet cells are escaped.
- **Empty state:** no gaps in range produces a true empty report state.
- **Error state:** export failure is visible and retryable and does not alter articles or gap records.
- **Permission failure:** editor/staff/worker and cross-company export are denied.

### State and action rules

`draft → review → published → searchable → retired`

- Editor submit: `draft → review`; rejected revision returns to `draft` with reason and a new revision is required for resubmission.
- Approver publish: `review → published`; successful index: `published → searchable`.
- Failed indexing leaves the revision published but not searchable and retryable; staff cannot see it.
- Retire: `published|searchable → retired`; search index removes it and prior revisions remain auditable.
- Editing a published article creates a new draft revision; it does not change the live searchable revision until approved.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| HH-01 | Departments, editor/approver/staff assignments and whether staff can belong to multiple departments | Client HR owner | **Open — blocker** | Blocks F1/F3 and M1 |
| HH-02 | Article body format, rich-text allowlist, title/body limits and 20-article counting rule | Client HR owner + Studio lead | **Open — blocker** | Blocks F1/F3 |
| HH-03 | Full-text ranking, excerpt length, highlight escaping and tie-break rule | Studio lead + Client HR owner | **Open — blocker** | Blocks F3 acceptance |
| HH-04 | Revision approval, rejection reason, retirement and live-revision behavior | Client HR owner | **Open — blocker** | Blocks F2 |
| HH-05 | No-result query fields, actor identification, retention/deletion, deduplication and CSV fields | Client HR owner | **Open — blocker** | Blocks F4/F5 privacy acceptance |
| HH-06 | Editorial workflow and search-gap export are included at ₹35,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; chat/embeddings/OCR remain excluded |
| HH-07 | Named acceptance signatory and representative 20-article fixture | Client owner | **Open — blocker** | Blocks M2/M3 |
| HH-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved role, department, ranking, revision, retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
