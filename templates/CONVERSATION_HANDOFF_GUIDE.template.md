# Conversation Handoff Guide

**Last Updated**: {DATE}
<!-- INSTRUCTION: ISO-8601 date (YYYY-MM-DD). Bump every time the file is updated at end-of-session. -->

**Purpose**: Lightweight session state file. At the start of each new conversation, the coordinator reads this file to understand current state and next steps. Single source of truth for handoff between sessions.

<!-- INSTRUCTION: Keep this file under 500 lines. When it grows beyond that, the archive sweep (Gate 4 of the end-session protocol) is probably too conservative — previous session blocks that reference only terminal (Completed / Superseded) work items should move to CONVERSATION_HANDOFF_ARCHIVE_YYYY-MM.md. -->

---

## Current Session: {DATE} — {SESSION_TITLE}
<!-- INSTRUCTION: One-line session title. Example: "2026-04-28 — WORK-ITEM-T005 Phase 2 session-end protocol complete + WORK-ITEM-T007 Phase 1 walkthrough". Reference work-item IDs so the session is grep-able. -->

### What Was Completed (this coordinator session)
<!-- INSTRUCTION: List every artifact produced or updated, with concrete details. For each:
     - Name the file(s) touched.
     - Name what changed (new row added, stage Complete, status bumped, test count, version bumped).
     - Include quantified results wherever possible (67/67 tests pass, 23 rows vs baseline 7, 15 files migrated of 17 total).

     Prefer groups of bullets under bold labels matching the work item (e.g., "**WORK-ITEM-T005 Task 14 — Phase 2 session-end protocol (complete):**"). Do not just write "worked on X"; say what landed.
-->

**{WORK_ITEM_ID} {TASK_LABEL}:**

- `{file_path}`: {what changed — specific}.
- `{file_path}`: {what changed — specific}.

**{ANOTHER_WORK_ITEM_ID}:**

- `{file_path}`: {what changed — specific}.

### Stable IDs declared this session
<!-- INSTRUCTION: List any DEC-NNN, CONSTRAINT-NNN, Q-NNN, FOLLOWUP-NNN IDs newly declared this session. One bullet per ID with:
     - The ID and a short name
     - The alternatives considered (for DEC)
     - The decision made and why
     - Who signed off (if applicable) and the date

     SDL entries go in the DESIGN_DECISION_LOG, not here; only mention SDLs here if they're referenced by a decision in this session.

     If no IDs were declared, state "No new IDs declared this session."
-->

- **DEC-NNN** — {Short name}. Alternatives: (a) {option A}, (b) {option B}, (c) {option C}. Chose (X) because {rationale}. Owner signed off {YYYY-MM-DD}.
- **Q-NNN** — {Open question awaiting input from owner or SME}.
- **FOLLOWUP-NNN** — {Known future work not yet a full work item}. Context: {why it was deferred}.

### Deferred / Not Attempted This Session
<!-- INSTRUCTION: Even if nothing was deferred, state it explicitly ("No deferrals this session").

     Typical things that end up here:
     - Tracking file updates that were skipped for time (e.g., "VERSION bump not taken — pending owner decision")
     - Archive sweeps not run
     - Follow-up work that a completed session should have triggered but didn't
     - VCS pushes deferred

     This block exists because "we remembered not to do X" is its own kind of state; future sessions should know why something was left undone.
-->

- **{Item not attempted}** — {Reason}. {Next action / who decides}.

### Current state snapshot
<!-- INSTRUCTION: Key metrics, test counts, version numbers, file counts, what's currently landed vs. what's in flight. Fresh every session — does not accumulate history. This is "where are we right now".

     Typical entries:
     - Test pass counts with how to verify (pytest command, test-id range)
     - Current VERSION number
     - Status of any pipeline: "proposals file at X items (Y AUTO / Z REVIEW / W MANUAL)"
     - Which spec phases / work-item phases are Complete, In Progress, Blocked

     Keep it to 5-10 bullets. If it grows past that, it's probably duplicating content from DELIVERABLES_INDEX.
-->

- **Tests**: {N/M passing} (verified via `{command}`).
- **{Work item name}**: {current phase / status}.
- **{Pipeline or artifact}**: {current size / stage / quality}.
- **VERSION**: {current version} ({next action — e.g., "bump to 1.8.0 pending owner decision" / "stable at 1.7.1"}).

### What To Do Next (in order)
<!-- INSTRUCTION: Ordered by realistic dependency. The first item is what the next coordinator session should do first. Group by actor (Owner / Coordinator / Blocked-on-worker) when multiple parties are involved.

     Two-level format works well:
     - Group headers describe who acts
     - Numbered items list concrete next actions

     Each item should name the file or command, not just the intent.
-->

**Owner action:**

1. {What the owner needs to do, with file paths and URLs where relevant}.

**Next work items (coordinator):**

2. {Work item / task, with dependencies noted}.
3. {Work item / task}.

**Housekeeping:**

4. {Tracking-file update, archive sweep, VCS action, etc.}.

**Carryover backlog:**
<!-- INSTRUCTION: Bucket of items that were not actionable this session but need to remain visible. Pattern: "Name — (FOLLOWUP-NNN / brief reason it's waiting)". -->

- {Work item name} ({reason / waiting-on})
- FOLLOWUP-NNN ({short reminder})

---

## Previous Session: {DATE} — {TITLE}
<!-- INSTRUCTION: Demote the current session block here when a new session starts. Keep the same sub-structure (What Was Completed / Stable IDs / Deferred / Current state / What To Do Next) so the archive format is uniform.

     Archive rule (per Gate 4 of the end-session protocol): when every work item this block references is terminal (Completed / Superseded / Retired / Archived) AND the block is older than the current session's date, move the block to CONVERSATION_HANDOFF_ARCHIVE_YYYY-MM.md. A block with any active work item stays in this file regardless of age.

     Preserve in this file regardless of age:
     - Every DEC / Q / CONSTRAINT / FOLLOWUP ID declared in the last ~30 days (until resolved)
     - Anything the current "What To Do Next" list depends on
     - Most recent SDL references (date + SDL-NNN), even if the underlying session is archived
-->

### What Was Completed
{...content from when this was the current session...}

### Stable IDs declared this session
{...}

### Deferred / Not Attempted This Session
{...}

### Current state snapshot
{...}

### What To Do Next (in order)
{...}
