# Delivery — HandbookHub

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed HandbookHub pilot for SMB with 20-200 employees

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, search-gap export and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Only the approved live revision is searchable; draft/review/rejected/retired content must not appear.
- Department scope is a server-side authorization boundary, not only a UI filter.
- Search shows article text and never generates an answer; no embedding service is used.
- No-result logging and export follow the approved privacy/retention fields.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/team-handbook-req.json` — create, attach the brief, submit
- `quotes/team-handbook-quote.json` — create and send the quote from the line items above
- `projects/team-handbook-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
