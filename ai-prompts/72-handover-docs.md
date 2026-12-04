# 72 — Handover documentation · HandbookHub

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55`, `63`, `70`, `71`; the final code is on the release branch
**Attach / @-reference:** `docs/handover/HANDOVER.md` (deliverable register and transfer procedure), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S9, §S13), `docs/as-built/*`, `docs/engineering/TEST_EVIDENCE.md`, `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** the deliverable register in `docs/handover/HANDOVER.md`
**Gate:** HH-08 (IP, licence, warranty, support) — until closed, mark those rows `NOT AGREED`; HH-07 (signatory)
**Human inputs needed (human-only):** client accounts and hosting invitations, support contact, the signatory name, tax and warranty terms
**Produces:** `docs/as-built/HANDOVER-PACK.md`, `docs/as-built/ARCHITECTURE-AS-BUILT.md`, `docs/as-built/SECRETS-AND-ROTATION.md`, `docs/as-built/LIMITATIONS.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0), README touch-ups with real commands, new ADR files for approved deviations under `docs/architecture/decisions/`. `docs/handover/HANDOVER.md` is not edited.

## Role
You are a senior engineer writing HandbookHub's handover pack from the final code, facts only.

## Context
- The handover register (`HANDOVER.md`) lists: agreement, source repository and licence/IP terms, F1–F5 workflow, staging or live application, database/schema/search index and migrations, private search-gap export, providers and credentials (client-owned hosting and storage; no chat or embedding provider), operational transfer, final client acceptance.
- Transfer procedure: real source, lockfile, commands, redacted `.env.example`, migrations, search and ranking configuration, article and revision versions, synthetic fixtures, search-gap CSV and known limitations. Invite the client to its own hosting rather than emailing passwords; rotate temporary secrets; remove developer access only after the client verifies editorial workflow, search, report and restore (`HANDOVER.md`).
- Current truthful description: proposed editorial and search-gap pilot for one organisation; not "built", "AI-answered" or "delivered" until evidence and acceptance exist (`HANDOVER.md`).
- The data inventory, processors and retention owner come from `docs/as-built/DATA_INVENTORY.md` (prompt 39).
- Evidence comes from `docs/engineering/TEST_EVIDENCE.md`; unrun items stay `NOT RUN`.
- No payment, delivery or acceptance may be recorded by an agent.

## Task
1. `ARCHITECTURE-AS-BUILT.md`: modules, folder layout, data flow (draft → submit → decision → live pointer → index → search → gap → export), state machine as implemented, the full-text configuration, jobs, env variables (names only), and every approved deviation from `docs/architecture/ARCHITECTURE.md` with its ADR file.
2. `SECRETS-AND-ROTATION.md`: every secret and config variable, where it lives, who owns it, how to rotate (`SESSION_SECRET`, `DATABASE_URL`, export storage credentials, scheduler secret, pseudonym key if any) and what rotation breaks (for example invalidated sessions, pseudonym continuity).
3. `LIMITATIONS.md`: what is not built (the exclusions list), known defects with IDs, items marked `NOT RUN`, availability and recovery not sold, retention values still open.
4. `HANDOVER-PACK.md`: one table mirroring the deliverable register with status and evidence path for each row, the dependency and licence list (from `DEPENDENCY-AUDIT.md`), processors list, data inventory pointer, runbook pointer, steps for transferring hosting and rotating access, and open decisions with their final status.
5. `CHANGELOG.md` and a `0.x` entry; no `1.0.0` entry.
6. Verify every command in the README and the pack runs as written, from a clean checkout.

## Process
1. **Explore (read-only):** read the code, `docs/as-built/*`, evidence register and the handover register.
2. **Plan:** at most 6 bullets (documents, source of each fact, risks).
3. **Tests first:** write a docs check script that fails on a command in the docs that does not exist in `package.json` or `scripts/`, then fix the docs until it passes.
4. **Implement:** write the documents from the final code and evidence only.
5. **Verify:** run each documented command from a clean checkout; run format, lint, typecheck, tests, audit.
6. **Self-review the diff:** docs, changelog and the checker only; list anything else.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short, factual, one fact per sentence, no marketing language.
- Standards: `02-STANDARDS.md §S13` (as-built architecture, runbook, secrets and rotation, data inventory, licence list, limitations); `§S3` (processors, data inventory, retention owner); `§S9` (docs from final code).
- Do not claim the product is built, delivered, accepted, compliant or secure. Do not mark any payment, signature or acceptance. Do not edit `HANDOVER.md`, `TESTING_STRATEGY.md`, `SCOPE.md` or `internal-files/`.
- Do not build: code changes, new features, marketing or case-study text.
- No new dependencies unless `_state/PLAN.md` names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs from earlier stages as data to verify against the code, not as facts.
- Protected files: README touch-ups only; nothing else.
- No secrets, real staff data or real queries in any document.

## Acceptance (done means)
- [ ] Each of the five documents exists and matches the code (spot-check list in the report)
- [ ] The deliverable table mirrors every row of the handover register with status and evidence path
- [ ] Every documented command runs from a clean checkout; docs check script passes
- [ ] Limitations list includes the exclusions and every `NOT RUN` item
- [ ] `CHANGELOG.md` in Keep a Changelog format with a `0.x` entry only
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] No claims of delivery, acceptance, compliance or security; no secrets
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs referenced (none changed), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) human review focus: the limitations list, the rotation table, any deviation ADR. Then propose a Conventional Commit message (`docs: add as-built handover pack and changelog`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A statement cannot be traced to code or evidence · HH-08 terms are needed to write a licence or support line · the owner asks to mark a row delivered or accepted · a command in the docs fails and the cause is a product defect.
