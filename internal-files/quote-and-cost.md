# Cost — HandbookHub

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹35,000
- Total in paise for payment APIs: 3500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹7,000 | 700000 |
| Implement the approved pilot workflow | ₹19,250 | 1925000 |
| Acceptance tests and defect corrections | ₹5,250 | 525000 |
| Deployment instructions and handover | ₹3,500 | 350000 |
| **Total** | **₹35,000** | **3500000** |

## Payment schedule
- Advance, on accepted quote: ₹17,500 (1750000 paise)
- Final, on the agreed review gate: ₹17,500 (1750000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Chat answers, embeddings, OCR of scans, cross-company search, unlimited articles. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| HH-01 departments/editor/approver/staff assignments | Client HR owner | Open — blocker | M1; blocks access/search |
| HH-02 article format/allowlist/limits/20-article rule | Client HR owner + Studio lead | Open — blocker | M1; blocks articles/search |
| HH-03 ranking/excerpt/highlight escaping/tie-break | Studio lead + Client HR owner | Open — blocker | M1; blocks search acceptance |
| HH-04 revision approval/rejection/retirement/live revision | Client HR owner | Open — blocker | M1; blocks editorial workflow |
| HH-05 no-result fields/actor/retention/dedup/CSV fields | Client HR owner | Open — blocker | M1/M2; blocks gap report/export |
| HH-07 acceptance signatory and 20-article fixture | Client owner | Open — blocker | M2/M3; blocks acceptance |
| HH-06 editorial workflow and search-gap export included at ₹35,000 | Studio lead + Client owner | Resolved for this pilot | Added to PRD/SCOPE; chat/embeddings/OCR remain excluded |
| HH-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
