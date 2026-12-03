# Testing and acceptance — HandbookHub

Status: **cases defined; execution not yet recorded**. Use client-approved synthetic articles and role/department fixtures. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| HH-F1-P / HH-F1-F | Create/submit articles | **Pass:** an assigned editor saves a valid draft and submits it to `review`; the article is not searchable before approval. | **Fail:** missing title/body, disallowed HTML, unassigned department or article 21 is rejected without losing the draft; staff cannot create/edit; editor cannot publish. |
| HH-F2-P / HH-F2-F | Review/approve/reject/retire | **Pass:** approver publishes a submitted revision, search uses that live revision, rejection records a reason and retirement removes search visibility. | **Fail:** stale/concurrent review, editor/staff approval or cross-department approval is denied; editing a published article creates a new draft and leaves the live revision unchanged until approval. |
| HH-F3-P / HH-F3-F | Index/search published content | **Pass:** a published article is ranked by the approved rule and returned with escaped highlighted excerpt and link; department filter applies before results. | **Fail:** draft/review/rejected/retired content never appears; index failure is retryable and does not expose stale content; anonymous/cross-company/cross-department access is denied. |
| HH-F4-P / HH-F4-F | Ranked excerpts and search-gap log | **Pass:** a matching query returns ranked links/excerpts and logs no gap; a no-result query shows a truthful empty state and creates one approved `SearchGap`. | **Fail:** no generated answer appears; logging failure does not fabricate results or duplicate events; staff cannot read the gap report; query limits and escaped highlights hold. |
| HH-F5-P / HH-F5-F | Export search-gap CSV | **Pass:** approver/HR exports the approved range/fields with an audit record; formula-like cells are escaped. | **Fail:** empty range is a true empty state; failed export is retryable and leaves records unchanged; editor/staff/worker/cross-company export is denied. |

## State and search checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including rejected revision, failed indexing, retirement and edit-after-publish versioning.
- Confirm only the live published revision is searchable after multiple edits/approvals; old revisions remain auditable but not searchable.
- Test ranking ties, excerpt boundaries, query length, HTML/script in article/query and department filters with no matching department.
- Verify the 20-article boundary and the approved counting rule; a failed save cannot consume a slot silently.

## Security and operational checks

- Staff cannot access another department's draft/search/gap data; approver cannot approve another department; worker cannot publish.
- Search logs contain only approved fields and follow the retention/deletion rule; exports contain no hidden article body or personal fields.
- Staging smoke, backup restore and one representative article/search/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security or data-loss defect is accepted. The business owner approves F1–F5, role/department policy, ranking/highlight rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Editorial evidence | Revision ID, reviewer, decision/reason, live revision and sanitized search result |
| Search-gap evidence | Query fixture, result count, retention-approved fields and export audit record |
| Handover | Accepted limitations, retention owner and client signatory |
