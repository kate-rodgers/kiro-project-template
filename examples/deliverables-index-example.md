# Project Deliverables Index — Example

A filled-in deliverables index excerpt showing two deliverable types with 5-6 work items each. Based on a real project that used this methodology; sanitized for the template.

For the blank template, see `templates/PROJECT_DELIVERABLES_INDEX.template.md`.

---

**Last Updated**: 2026-04-30

**Statuses**: Not Started | In Progress | Blocked | Completed | Superseded | Retired

---

## Deliverable Types

| Abbreviation | Type | Description |
|---|---|---|
| FW | Framework | Template repo scaffolding, steering files, hooks, validation scripts, shared conventions. |
| KB | Knowledge Base | Reference docs for individual system components (one doc per component). |
| VT | Validation & Testing | Validation scripts, property-based tests, sanitization checks, CI workflows. |

---

## FW — Framework

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| FW-001 | Repository Setup | README, LICENSE, .gitignore, base directory structure. | `README.md`, `LICENSE`, `.gitignore` | Completed | `Project_Logs/FW-001_Log.md` |
| FW-002 | Core Documentation | Methodology, quick start, session management, design decisions guide, worker sessions guide. | `docs/` | Completed | `Project_Logs/FW-002_Log.md` |
| FW-003 | Steering Files | `project-workflow.md` at the steering root; conditional and manual steering as needed. | `.kiro/steering/` | Completed | `Project_Logs/FW-003_Log.md` |
| FW-004 | Hooks | Session logger, file-read tracker, request classifier. | `.kiro/hooks/` | In Progress | `Project_Logs/FW-004_Log.md` |
| FW-005 | Validation Scripts | Steering validation, metadata tracking, reference-doc linter. | `framework/scripts/` | In Progress | `Project_Logs/FW-005_Log.md` |
| FW-006 | Templates | Handoff guide, deliverables index, design decision log, worker prompt, spec templates. | `templates/` | Completed | `Project_Logs/FW-006_Log.md` |

### Summary

| Category | Count | Status |
|---|---|---|
| Root files | 3 / 3 | Complete |
| Docs | 6 / 6 | Complete |
| Steering | 1 / 1 | Complete |
| Hooks | 2 / 3 | In progress (1 remaining) |
| Scripts | 1 / 3 | In progress (2 remaining) |
| Templates | 8 / 8 | Complete |

---

## KB — Knowledge Base

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| KB-001 | Reference Doc: Component A | Full depth with 12 columns, diagnostic queries, related components, glossary. | `domains/postgresql/reference/enhanced-docs/component_a.md` | Completed | `Project_Logs/KB-001_Log.md` |
| KB-002 | Reference Doc: Component B | Full depth with 15 columns, diagnostic queries, related components, glossary. | `domains/postgresql/reference/enhanced-docs/component_b.md` | Completed | `Project_Logs/KB-002_Log.md` |
| KB-003 | Reference Doc: Component C | Skeleton only (metadata + placeholder sections). Needs SME review before full depth. | `domains/postgresql/reference/enhanced-docs/component_c.md` | Blocked | `Project_Logs/KB-003_Log.md` |
| KB-004 | Reference Doc: Metric D | Full depth with 8 labels, threshold bands, diagnostic panels, related metrics. | `domains/mlops-serving/reference/enhanced-docs/metric_d.md` | Completed | `Project_Logs/KB-004_Log.md` |
| KB-005 | Reference Doc: Metric E | In progress. Draft exists; pending validation against live metric names. | `domains/mlops-serving/reference/enhanced-docs/metric_e.md` | In Progress | `Project_Logs/KB-005_Log.md` |

### Summary

| Category | Count | Status |
|---|---|---|
| Full-depth docs | 3 / 5 | In progress |
| Skeleton docs | 1 / 5 | Needs SME review before promotion |
| Draft docs | 1 / 5 | In progress |

---

## VT — Validation & Testing

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| VT-001 | Sanitization Check Script | Greps the repo for prohibited terms. Runs on every commit via pre-commit hook. | `framework/scripts/sanitization_check.py` | Completed | `Project_Logs/VT-001_Log.md` |
| VT-002 | Property-Based Tests | pytest + Hypothesis tests covering the 11 correctness properties from the design doc. | `tests/property_tests/` | Completed | `Project_Logs/VT-002_Log.md` |
| VT-003 | Reference-Doc Linter | Enforces section structure, validation-status tags, and cross-reference integrity. | `framework/scripts/lint_reference_docs.py` | Not Started | `Project_Logs/VT-003_Log.md` |
| VT-004 | Link Resolver | Scans internal markdown links and flags broken ones. Runs in CI. | `framework/scripts/check_links.py` | Not Started | `Project_Logs/VT-004_Log.md` |

### Summary

| Category | Count | Status |
|---|---|---|
| Scripts | 1 / 3 | In progress |
| Test suites | 1 / 1 | Complete |
| CI jobs wired | 2 / 4 | In progress |
