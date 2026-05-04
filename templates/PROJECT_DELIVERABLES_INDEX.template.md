# Project Deliverables Index

**Purpose**: Comprehensive index of all project deliverables, organized by type. Updated whenever a work item is added, changes status, or completes.

**Last Updated**: {DATE}

**Statuses**: Not Started | In Progress | Blocked | Completed | Superseded | Retired

<!-- INSTRUCTION: This file is the single source of truth for "what has been done, what is in flight, what is blocked". Gate 2 of the coordinator end-session protocol checks it on every status change. Keep it concise — each work item gets one row, with details living in the corresponding log file. -->

---

## Deliverable Types

<!-- INSTRUCTION: Define 3-6 deliverable types for your project. Each type has:
     - An abbreviation (2-4 letters) used as the work-item ID prefix
     - A human-readable name
     - A short description explaining what falls under this type

     Pick types that are stable — you'll be assigning IDs from them for the life of the project. Renaming a type after work items exist requires touching every log and every reference.

     Common type patterns:
     - FRM: Foundational Reference Material (reference data, mappings, taxonomies)
     - KM: Knowledge Migration (moving content between platforms)
     - ED: External Deliverable (outputs shared outside the team)
     - PM: Project Maintenance (tooling, workflows, documentation)
     - CAF / CAT: Agent Feature / Agent Testing
     - Domain-specific prefixes (PG, MLO, etc.) if your project has distinct domains
-->

| Abbreviation | Type | Description |
|---|---|---|
| {PREFIX} | {Type Name} | {One-line description of what falls under this type} |
| {PREFIX} | {Type Name} | {One-line description of what falls under this type} |
| {PREFIX} | {Type Name} | {One-line description of what falls under this type} |

---

## {PREFIX} — {Deliverable Type Name}

<!-- INSTRUCTION: One section per deliverable type. Each section holds a table of work items.

     Column guidance:
     - ID: {PREFIX}-T001, {PREFIX}-T002, ... (zero-padded to 3 digits for sort order)
     - Name: short human-readable label
     - Description: 1-2 sentence summary of scope. When a work item is mid-flight, update this with the current state (e.g., "Phase 2 of 3 complete, Phase 3 in flight").
     - Output Location: where the deliverable's artifacts live on disk (may be a directory or a file pattern).
     - Status: one of the 6 values from the legend above.
     - Log File: path to the per-work-item activity log (Gate 2 requires logs to have a row for each work session).

     The row should be updated in the same coordinator session that changed the status. Do not rely on a later cleanup pass to catch drift.
-->

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| {PREFIX}-T001 | {Work item name} | {What it delivers, and current state if in flight} | {path/to/output/} | Not Started | `{PROJECT_LOGS_DIR}/{PREFIX}-T001_Log.md` |
| {PREFIX}-T002 | {Work item name} | {What it delivers} | {path/to/output/} | In Progress | `{PROJECT_LOGS_DIR}/{PREFIX}-T002_Log.md` |
| {PREFIX}-T003 | {Work item name} | {What it delivers} | {path/to/output/} | Completed | `{PROJECT_LOGS_DIR}/{PREFIX}-T003_Log.md` |

### Summary

<!-- INSTRUCTION: Optional per-type summary table. Good place to show roll-up counts, progress percentages, or milestone indicators.

     Example patterns:
     - Counts by status (Not Started: N, In Progress: N, Blocked: N, Completed: N)
     - Category totals if the type has sub-categories (e.g., "ENHANCED Docs: 105 / 105 complete, Query Catalogs: 86 / 96 complete")
     - Dependency or blocker summary

     Remove this section entirely if it doesn't add value for this type.
-->

| Category | Count | Status |
|---|---|---|
| {sub-category} | {N / Total} | {Complete / In Progress / etc.} |

---

## {PREFIX} — {Second Deliverable Type Name}

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| {PREFIX}-T001 | {Work item name} | {What it delivers} | {path/to/output/} | Not Started | `{PROJECT_LOGS_DIR}/{PREFIX}-T001_Log.md` |

---

## {PREFIX} — {Third Deliverable Type Name}

| ID | Name | Description | Output Location | Status | Log File |
|---|---|---|---|---|---|
| {PREFIX}-T001 | {Work item name} | {What it delivers} | {path/to/output/} | Not Started | `{PROJECT_LOGS_DIR}/{PREFIX}-T001_Log.md` |

<!-- INSTRUCTION: Repeat the ## {PREFIX} — {Type Name} block once per deliverable type. -->
