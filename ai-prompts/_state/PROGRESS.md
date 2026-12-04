# Progress ledger · HandbookHub

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case statuses: `NOT RUN`, `PASS`, `FAIL`.

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED |
| 11-plan | Start | NOT STARTED |
| 12-scaffold | Start | NOT STARTED |
| 13-ci-guardrails | Start | NOT STARTED |
| 14-data-model | Start | NOT STARTED |
| 15-auth-permissions | Start | NOT STARTED |
| 16-cross-cutting-foundations | Start | NOT STARTED |
| 20-feature-F1 | Build | NOT STARTED |
| 21-feature-F2 | Build | NOT STARTED |
| 22-feature-F3 | Build | NOT STARTED |
| 23-feature-F4 | Build | NOT STARTED |
| 24-feature-F5 | Build | NOT STARTED |
| 35-background-work | Build | NOT STARTED |
| 38-ui-states-and-a11y | Build | NOT STARTED |
| 39-privacy-consent-retention | Build | NOT STARTED |
| 50-unit-test-gap-pass | Test | NOT STARTED |
| 51-integration-tests | Test | NOT STARTED |
| 52-e2e-acceptance | Test | NOT STARTED |
| 53-negative-security-privacy-tests | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED |
| 55-test-evidence-register | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED |
| 57-performance-smoke | Test | NOT STARTED |
| 60-self-review-and-human-pass | Review | NOT STARTED |
| 61-security-review | Review | NOT STARTED |
| 62-independent-review | Review | NOT STARTED |
| 63-supply-chain-and-license-audit | Review | NOT STARTED |
| 70-deployment-staging | Ship | NOT STARTED |
| 71-backup-restore-runbook | Ship | NOT STARTED |
| 72-handover-docs | Ship | NOT STARTED |
| 73-release-gate-audit | Ship | NOT STARTED |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | NOT STARTED (run on demand) |

## Acceptance cases

Case IDs HH-F1-P … HH-F5-F come from `docs/engineering/TESTING_STRATEGY.md`. IDs `HH-ST-xx` and `HH-SO-xx` label the bullets under "State and search checks" and "Security and operational checks" in the same file.

| Case ID | What it proves | Owning prompts (level) | Status |
|---|---|---|---|
| HH-F1-P | Assigned editor saves a valid draft and submits to `review`; not searchable before approval | 20 (unit validators, integration save/submit) · 52 (e2e J1) | NOT RUN |
| HH-F1-F | Missing title/body, disallowed HTML, unassigned department, article 21 rejected with draft kept; staff cannot create/edit; editor cannot publish | 20 (unit, integration) · 53 (integration denial) · 54 (integration race on article 21) | NOT RUN |
| HH-F2-P | Approver publishes; search uses live revision; rejection stores reason; retirement removes from search | 21 (unit transitions, integration) · 52 (e2e J1, J2, J4) | NOT RUN |
| HH-F2-F | Stale/concurrent review, editor/staff/cross-department approval denied; edit after publish makes a new draft, live revision unchanged | 21 (unit, integration) · 53 (integration) · 54 (integration race) | NOT RUN |
| HH-F3-P | Published article ranked by approved rule, escaped highlighted excerpt and link, department filter before results | 22 (unit ranking/excerpt/escape, integration full-text) · 52 (e2e J1) | NOT RUN |
| HH-F3-F | Draft/review/rejected/retired never appear; index failure retryable and not stale-exposing; anonymous/cross-company/cross-department denied | 22 (integration) · 35 (integration retry) · 53 (integration) | NOT RUN |
| HH-F4-P | Matching query returns ranked excerpts and no gap; zero results shows truthful empty state and one `SearchGap` | 23 (integration) · 52 (e2e J3) | NOT RUN |
| HH-F4-F | No generated answer; logging failure neither fabricates results nor duplicates events; staff cannot read gaps; query limits and escaping hold | 23 (unit, integration) · 54 (integration replay) | NOT RUN |
| HH-F5-P | Approver/HR exports approved range and fields with audit record; formula cells escaped | 24 (unit CSV escape, integration) · 52 (e2e J3) | NOT RUN |
| HH-F5-F | Empty range is a true empty state; failed export retryable, records unchanged; editor/staff/worker/cross-company denied | 24 (integration) · 53 (integration) · 54 (integration replay) | NOT RUN |
| HH-ST-01 | Every transition in the state rules, incl. rejected, failed indexing, retire, edit-after-publish | 21, 22 (unit) · 50 (property tests) | NOT RUN |
| HH-ST-02 | Only the live published revision is searchable after multiple edits/approvals; old revisions auditable, not searchable | 21, 22 (integration) · 52 (e2e J4) | NOT RUN |
| HH-ST-03 | Ranking ties, excerpt boundaries, query length, HTML/script in article and query, department with no match | 22 (unit, integration) · 23 (unit) | NOT RUN |
| HH-ST-04 | 20-article boundary and counting rule; failed save does not consume a slot | 20 (integration) · 54 (integration) | NOT RUN |
| HH-SO-01 | Staff cannot reach another department's draft/search/gap data; approver cannot approve another department; worker cannot publish | 53 (integration) | NOT RUN |
| HH-SO-02 | Gap logs hold only approved fields and follow retention; exports hold no article body or hidden personal fields | 23, 24 (integration) · 35 (integration retention) · 53 (integration log redaction) | NOT RUN |
| HH-SO-03 | Staging smoke, restore drill and one article/search/export verification recorded before M3 | 70, 71 (manual/ops) · 55 (evidence) | NOT RUN |

E2E journeys (prompt 52): **J1** draft → submit → publish → staff finds it. **J2** rejected revision never searchable. **J3** zero-result search → gap recorded → HR exports CSV. **J4** edit after publish keeps the old live revision, then retire removes it.

## Standards checks

| Check | Prompt | Status |
|---|---|---|
| axe-core on every key screen, keyboard-only pass, 320 px / 200% zoom | 56 | NOT RUN |
| `EXPLAIN` on search/gap/export queries, p95 smoke, web vitals on throttled mobile | 57 | NOT RUN |
| Dependency audit, licence check, pinned actions | 63 | NOT RUN |
| Backup restore drill | 71 | NOT RUN |

## Decisions and deviations

(empty — add one line per approved decision, assumption or deviation, with date and approver)
