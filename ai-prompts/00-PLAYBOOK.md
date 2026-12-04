# 00 — Playbook (for the human) · HandbookHub

## 1. Product, stack, gates
- **HandbookHub** (`team-handbook`): editors submit controlled SOP/policy revisions, approvers publish the live revision, staff search department-safe ranked excerpts, HR exports no-result search gaps as CSV. No chat answer. One company, up to 20 articles. Price ₹35,000, bounded pilot.
- **Stack:** one Next.js full-stack app + PostgreSQL full-text search (ADR-001). Language, ORM, auth library and test runners are not fixed by the docs; they are approved in step 10/11.
- **Gates** (`docs/product/SCOPE.md`): **M1** scope feasibility (departments/roles, article format/limits, ranking/highlight, revision and retention/export fields confirmed) · **M2** reviewable pilot (F1–F5 on staging with unauthorised department, rejected revision, stale review, no-result logging, failed index, failed export evidence) · **M3** handover (acceptance tests, repository, deployment instructions, backup/restore evidence, export verification, named signatory accepts).

## 2. Run order
Run in numeric order, with one exception: **`16` runs before any `20+` feature prompt** (it already does numerically; it must not be skipped or reordered). Commit after each green stage. Each stage reads `_state/PROGRESS.md`.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan (read-only) | yes | all `docs/`, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the 7 questions? Approve every assumption you accept |
| 11 | plan | Plan | yes | SPEC-LOCK | `_state/PLAN.md` | Approve the slices and the named dependencies before 12 |
| 12 | scaffold | Agent | yes | PLAN | app skeleton, tooling, `AGENTS.md`, first commit | Do the real commands in the README all run? |
| 13 | ci-guardrails | Agent | no | 12 output | workflows, templates | Branch protection set by you (human-only)? |
| 14 | data-model | Agent | yes | SPEC-LOCK (HH-01/02/04/05, GAP-03) | schema, migrations, seed | Review constraints and migrations line by line |
| 15 | auth-permissions | Agent | yes | SPEC-LOCK (HH-01, GAP-01/04) | login, sessions, policy module | Is the login method the owner approved? |
| 16 | cross-cutting-foundations | Agent | yes | PLAN | env schema, logger, errors, health, helpers | Does logging redact query text? |
| 20 | feature-F1 | Plan then Agent | yes | PILOT_SPEC §F1 | F1 code + tests = **golden example** | Read this diff most carefully; later prompts copy it |
| 21–24 | feature-F2…F5 | Plan then Agent | yes, one each | F-section, golden example | feature + tests | Diff reviewed? |
| 35 | background-work | Agent | yes | PLAN, GAP-05 | index retry, retention job, scheduler | Who runs the scheduler in production? |
| 38 | ui-states-and-a11y | Agent | yes | PLAN | unified states, keyboard, mobile | Screens usable on a phone? |
| 39 | privacy-consent-retention | Agent | yes | SPEC-LOCK (HH-05, GAP-07) | notice (if approved), erasure script, data inventory draft | Counsel reviewed notice and retention? |
| 50 | unit-test-gap-pass | Agent | yes | coverage report | added unit tests | No test weakened? |
| 51 | integration-tests | Agent | yes | | integration suite on real DB | |
| 52 | e2e-acceptance | Agent | yes | | four journeys J1–J4 | |
| 53 | negative-security-privacy-tests | Agent | **fresh, from docs only** | docs, 02 — not the source | denial and leak tests | Human reviews every test |
| 54 | concurrency-idempotency-resilience | Agent | yes | | race/replay tests | |
| 55 | test-evidence-register | Agent | yes | | `docs/engineering/TEST_EVIDENCE.md` | Anything marked `NOT RUN` stays so |
| 56 | accessibility-and-responsive-checks | Agent | yes | | axe and keyboard evidence | |
| 57 | performance-smoke | Agent | yes | | `EXPLAIN`, p95, vitals numbers | |
| 60 | self-review-and-human-pass | Agent | no | the diff | cleanup commit | |
| 61 | security-review | Read-only then Agent | yes | | findings, fixes | Critical/high must be zero |
| 62 | independent-review | Read-only | **fresh** | repo, docs | findings only | Triage each finding |
| 63 | supply-chain-and-license-audit | Agent | yes | lockfile | audit report | Any licence blocking client handover? |
| 70 | deployment-staging | Agent (staging only) | yes | DEPLOYMENT.md | staging deploy + smoke | You hold the staging credentials |
| 71 | backup-restore-runbook | Agent | yes | | runbook + restore drill record | |
| 72 | handover-docs | Agent | yes | final code | `docs/as-built/*`, `CHANGELOG.md` | |
| 73 | release-gate-audit | Read-only | yes | everything | gate report | Signatory decides, not the agent |
| 90–93 | utilities | per prompt | yes | | | run on demand |

## 3. Traceability (acceptance case → prompt → level)
Cases `HH-F1-P`…`HH-F5-F` are in `docs/engineering/TESTING_STRATEGY.md`. `HH-ST-xx` and `HH-SO-xx` label the bullets in its "State and search checks" and "Security and operational checks" sections. 17 cases in total.

| Case | Prompts and level |
|---|---|
| HH-F1-P | 20 unit+integration · 52 e2e |
| HH-F1-F | 20 unit+integration · 53 integration · 54 integration |
| HH-F2-P | 21 unit+integration · 52 e2e |
| HH-F2-F | 21 unit+integration · 53 integration · 54 integration |
| HH-F3-P | 22 unit+integration · 52 e2e |
| HH-F3-F | 22 integration · 35 integration · 53 integration |
| HH-F4-P | 23 integration · 52 e2e |
| HH-F4-F | 23 unit+integration · 54 integration |
| HH-F5-P | 24 unit+integration · 52 e2e |
| HH-F5-F | 24 integration · 53 integration · 54 integration |
| HH-ST-01 | 21, 22 unit · 50 property tests |
| HH-ST-02 | 21, 22 integration · 52 e2e |
| HH-ST-03 | 22 unit+integration · 23 unit |
| HH-ST-04 | 20 integration · 54 integration |
| HH-SO-01 | 53 integration |
| HH-SO-02 | 23, 24, 35, 53 integration |
| HH-SO-03 | 70, 71 ops · 55 evidence |

The same table with statuses is in `_state/PROGRESS.md`.

## 4. Open-decision register
Run **10 first**. The owner must answer before the gated prompts run.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| HH-01 | Departments, role assignments, multi-department staff | Client HR owner | 14, 15, 20–24, 53 |
| HH-02 | Article format, rich-text allowlist, limits, 20-article counting rule | Client HR owner + Studio lead | 14, 20, 22, 38 |
| HH-03 | Ranking, excerpt length, highlight escaping, tie-break | Studio lead + Client HR owner | 22, 23 |
| HH-04 | Approval, rejection reason, retirement, live-revision behaviour | Client HR owner | 14, 20, 21 |
| HH-05 | No-result fields, actor identification, retention, dedup, CSV fields | Client HR owner | 14, 23, 24, 35, 39 |
| HH-07 | Acceptance signatory, representative 20-article fixture | Client owner | 52, 55, 73 (M2/M3) |
| HH-08 | Tax, revisions, warranty/support, IP terms (commercial gate) | Studio lead + Client owner | 63, 72, 73 |
| HH-06 | Editorial workflow and export included at ₹35,000 | Resolved | — |

Gaps found while reading the docs (local IDs used inside this suite; they are not in the planning pack):
- **GAP-01** login method, user provisioning/offboarding, session lifetime. Blocks 15.
- **GAP-02** TypeScript, ORM (Prisma is only proposed), full-text language configuration. Blocks 12, 14, 22.
- **GAP-03** status vocabulary and revision immutability. Blocks 14, 20, 21.
- **GAP-04** whether HR is its own role or an approver; whether approvers may start revisions; approver scope for export. Blocks 15, 21, 24.
- **GAP-05** indexing mechanism (database-generated vs. an app step), where retry and retention jobs run. Blocks 22, 35.
- **GAP-06** export delivery (streamed vs. stored file), idempotency key, storage location. Blocks 24.
- **GAP-07** staff notice/consent and rights hooks for logged queries. Blocks 39.
- **GAP-08** locale, device targets, availability numbers. Defaults in `02-STANDARDS.md §S12`.
- **GAP-09** `internal-files/delivery.md` M1 mentions "provider sandbox success" and SCOPE budgets "provider feasibility", yet there is no provider. M1 evidence for this repo is redefined in prompt 73.

## 5. Human-only tasks
Client accounts and hosting billing · production and staging credentials · DNS and domains · branch protection and required reviewers · reviewer assignment (CODEOWNERS owners) · answering HH-01…HH-08 · the representative 20-article fixture · naming the acceptance signatory · counsel review (§10) · tax, warranty and IP terms · production deploy approval · recording payments · final client acceptance. Agents never do these or mark them done.

## 6. Operating the agent safely
Use a sandbox or dev container. No auto-accept for destructive commands (`curl | sh`, force-push, dropping a non-test database, deleting outside the repo). No production credentials or real staff data in any session. Keep `.env*` out of agent context (`.cursorignore`). Read every changed file before committing. Record the AI tool and model in each PR description, never in code.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Plan mode for 10, 11, 91 and the review prompts. Run **53 and 62 in fresh chats**; 53 is written from the docs, not from the code. If an agent drifts, revert and refine the prompt instead of patching with follow-ups. After F1 (20), review it hard: it is the golden example.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| 30-integration-* | No external provider and no `INTEGRATION_CONTRACT*.md`; search uses the application database only |
| 32-payments | `PAYMENTS = NO` |
| 33-files-and-storage | `FILE_UPLOAD = NO`, `PDF_OR_DOCX_EXPORT = NO`. CSV export storage, path safety and formula escaping are covered in 24 |
| 34-llm-features | `LLM = NO`; no chat answer, no embeddings (ADR-001) |
| 36-realtime-or-live-updates | `REALTIME = NO`; stale review screens are handled by the 409 reload rule in 21 |

Risk flags: PAYMENTS NO · LLM NO · FILE_UPLOAD NO · EXTERNAL_FETCH NO · INBOUND_WEBHOOK NO · PERSONAL_DATA YES · SENSITIVE_DATA YES (query text can reveal it) · MINORS NO · MULTI_TENANT YES in the narrow sense that every row carries `businessId` and cross-company access must be denied, while the product serves one company · SCHEDULER YES (retention deletion, index retry) · REALTIME NO · PDF_OR_DOCX_EXPORT NO · PUBLIC_UI NO (login-only app; UI prompt 38 still runs) · EXTERNAL_API_EXPOSED NO.

## 9. Known doc gaps and doc-versus-standards conflicts
- Doc gaps: GAP-01…GAP-09 above. Also: `PILOT_SPEC.md` says revisions are immutable yet a rejected revision "returns to `draft`" and also "a new revision is required for resubmission"; `ARCHITECTURE.md` says approvers "cannot silently edit another's draft" while `PILOT_SPEC.md` lets them create a new revision. Both handled as assumptions in `10` (GAP-03, GAP-04).
- Standards stricter than docs (standards win): login rate limits, CSRF, Argon2id and session rotation (docs say only "secure sessions"); an erasure/rights path for staff (docs have no such feature, so it is an operator script, not a UI); a one-year security-log retention versus the owner's shorter query retention (security logs hold no query text, so the two do not collide); backup copies keep deleted gap rows for up to seven days; breach steps with the 72-hour report are added to the runbook (DEPLOYMENT.md has none).
- Docs exclude, standards do not force: no feature is added to satisfy a standard. A notice screen and a retention job are the only privacy additions, and the notice needs owner approval (GAP-07).

## 10. For the client's counsel
Whether staff search text is personal data and the lawful basis for logging it · notice wording and where it appears · retention periods for gap rows, audit rows, exports and backups · breach notification roles and timings · dates the DPDP obligations apply · hosting location and processor terms · IP, licence, tax and warranty (HH-08). The pilot makes no compliance claim.
