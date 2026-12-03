# Request — HandbookHub

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `team-handbook`
- Source pack: `nestlancer-documentation/projects/04-documind`
- Request category: `webDevelopment`
- Intended buyer: SMB with 20-200 employees

## Title
HandbookHub - Company Handbook Search

## What was asked
Staff cannot find the current SOP or policy, so they ask HR the same questions. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
editors submit controlled SOP/policy revisions, approvers publish the live version, staff search department-safe ranked excerpts, and HR exports no-result search gaps. No chat answer.

## Requirements
- **F1:** Editor creation/submission of up to 20 department/status articles with immutable revisions.
- **F2:** Approver publish/reject with reason and retirement; only the approved live revision is searchable.
- **F3:** PostgreSQL full-text indexing of published title/body, department-filtered ranked results with escaped highlighted excerpts and links.
- **F4:** Truthful empty result without a generated answer, plus a privacy-bounded no-result search-gap record.
- **F5:** HR CSV export of search gaps with approved fields and an export audit record.

## Budget the request would carry
- Proposed: ₹35,000
- Same amount in paise for `POST /requests`: 3500000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
