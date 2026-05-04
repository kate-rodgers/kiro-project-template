---
inclusion: manual
description: "Master project workflow — boot sequence, operational rules, worker session pre-flight checklist, coordinator session end protocol (8 gates), and stable-ID schema. Type #project-workflow to load."
---

<!--
This is a TEMPLATE. Before using this file in a real project:

1. Replace every {PLACEHOLDER} with your project-specific file name or path. Each placeholder has an HTML comment explaining what goes there.
2. Review the "Operational Rules" section — the heredoc / python3 -c / fsWrite rules are Kiro-generic and should stay as-is, but the "known long-running scripts" list is a starting point you will fill in as your project accumulates such scripts.
3. Optional: add a project-specific "Domain Workflow" section below the generic operational rules if your project has a repeatable multi-step process that Kiro needs to follow (e.g., a validation workflow, a documentation authoring flow, a data processing pipeline). The template intentionally omits domain workflows — they vary by project.

Once customized, keep `inclusion: manual` so the workflow loads only when the coordinator types `#project-workflow`. This avoids spending context budget on operational protocol that isn't needed for every prompt.
-->

# Project Workflow — Mandatory Context

This file is the operational protocol that governs how the coordinator and worker sessions interact with the project. Kiro loads it when you type `#project-workflow` in chat (manual inclusion). When loaded, Kiro treats its contents as mandatory rules for the remainder of the session.

## CRITICAL: Before doing ANY work in a new conversation

1. Read `{START_HERE}` COMPLETELY — boot sequence, project overview, complete file index.
   <!-- {START_HERE}: Your project's top-level orientation file. Common names: START_HERE.md, README.md, PROJECT_START.md -->
2. Read `{HANDOFF_GUIDE}` — what was just completed, what's next, open decisions.
   <!-- {HANDOFF_GUIDE}: Your session-state handoff file. Common name: CONVERSATION_HANDOFF_GUIDE.md -->
3. Read `{DELIVERABLES_INDEX}` — current status of every work item in the project.
   <!-- {DELIVERABLES_INDEX}: Your work-item index. Common name: PROJECT_DELIVERABLES_INDEX.md -->
4. Read `{OWNER_INDEX}` if the project has one — master inventory of owner-facing reference files.
   <!-- {OWNER_INDEX}: Optional index of owner-reference docs. Common name: PROJECT_OWNER_INDEX.md -->
5. State your understanding to the owner before starting work.

## Operational Rules

These rules apply to every session regardless of work item. They come from hard-won experience with Kiro's shell and file-write tools.

- **Use fsWrite + fsAppend for file writes.** Write the first ~50 lines via `fsWrite`, then use `fsAppend` for the rest. Do NOT use shell heredocs (`cat > file << 'ENDOFFILE'`) — they fail or truncate in Kiro's shell. If a file is too large for a single `fsWrite`, break it into a Python script that writes the file and run with `python3 path/to/script.py`.

- **Never use `python3 -c` with complex multi-line scripts.** Kiro's shell can garble multi-line `-c` arguments, especially when they contain quotes, newlines, or special characters. Write the script to a `.py` file via `fsWrite` and run it with `python3 path/to/script.py` instead. Delete the file after use if it's a one-off diagnostic.

- **Long-running scripts (>30 seconds) — use the escalation ladder.** Kiro's `executeBash` tool has a timeout (~60-120 seconds). Scripts that process large files may exceed this timeout. When a command times out, the background process keeps running and corrupts subsequent shell commands in the session. Escalate in order:

  1. **Try `controlBashProcess`** with action `"start"` instead of `executeBash`. This runs the command as a background process with no timeout. Poll output with `getProcessOutput`. Use for any script expected to take >30 seconds.
  2. **If `controlBashProcess` fails or is unavailable**: ask the owner to run the command in their native terminal. Provide the exact command as a copy-pasteable block:
     ```
     I need you to run this in your terminal (outside Kiro) and paste the output back:

     cd {YOUR_PROJECT_ROOT}
     python3 scripts/{your_pipeline_script}.py {args}
     ```
     <!-- {YOUR_PROJECT_ROOT}: absolute path to the project on the owner's machine -->
     <!-- {your_pipeline_script}: the script file name -->
  3. **If a timeout already corrupted the shell**: do NOT attempt more shell commands in the same session. The shell is unrecoverable. Ask the owner to run remaining commands externally, then checkpoint and start a new session.

  **Known scripts that exceed Kiro's shell timeout** (always use escalation step 1 or 2):
  <!-- Fill this list in as your project accumulates long-running scripts. Replace the example with your own. -->
  - `scripts/{your_long_running_script}.py` — processes {what makes it slow}
  - `pytest tests/{your_slow_test_dir}/` — runs property-based tests with Hypothesis (can take 8-10+ seconds)

- **Break long work into response cycles.** If you are about to produce 3+ major artifacts in a single response (e.g., write a large doc + update tracking files + regenerate outputs), split them into separate responses. Long single responses stall and can lose state mid-stream. A good default: ≤2 large file writes per response, with a brief "about to do X next" between cycles.

- **Pause between major units of work** — after completing a well-defined unit (one deliverable, one table, one work-item phase), pause and let the owner confirm before starting the next unit.

## Worker Session Prompt Pre-Flight Checklist

**MANDATORY: Complete this checklist BEFORE writing any worker session prompt.**

The purpose is to prevent worker sessions from re-deriving data that already exists in the project, or from using approaches that conflict with established patterns.

### Step 1: Identify Related Previous Work

Before writing the prompt, search for existing artifacts that relate to the task:

- Check `{DELIVERABLES_INDEX}` for related work items (any ID prefix used by your project).
- Check your project's `OutputFiles/` (or equivalent outputs directory) for existing data files, reports, or intermediate artifacts.
- Check your project's `scripts/` (or equivalent) for existing scripts that do similar work.
- Check `{PROJECT_LOGS_DIR}` for activity logs that describe how previous work was done.
  <!-- {PROJECT_LOGS_DIR}: directory holding per-work-item activity logs. Common name: Project_Logs/ -->

### Step 2: Verify Data Availability

For any task that involves data processing or matching:

- Does the data already exist in a processed form? (CSV, JSON, report)
- Was a script already written that does this?
- Is there a repetitive workflow doc that covers this type of work?
- Are there reference docs, query catalogs, or intermediate outputs that contain the needed information?

### Step 3: Incorporate Into the Prompt

The worker prompt MUST include:

- **"Files to Read FIRST"** section listing every existing artifact the worker should consume before starting work.
- **"Existing Data Available"** section describing pre-computed data the worker should USE rather than re-derive.
- **"Do NOT Re-Derive"** section explicitly listing what data already exists and should not be recomputed.
- References to the specific file paths where existing data lives.

### Step 4: Cross-Reference the Prompt

Before finalizing, verify:

- Every file path referenced in the prompt actually exists.
- The prompt doesn't ask the worker to build something that already exists.
- The prompt references the correct column names / field names from existing data files.
- The prompt's approach is consistent with how similar work was done previously in the project.

### Example of What Goes Wrong Without This Checklist

A worker prompt asked the session to build a record-matching script from scratch. The project already had a pre-computed matches file with the same data (overlap percentages, exclusions already applied). The worker session spent 20+ minutes writing and debugging a script to re-derive data that was already available. The fix was a one-line grep. Running the 4-step pre-flight would have caught this.

## Coordinator Session End Protocol Checklist

**MANDATORY: Complete every gate below BEFORE declaring a coordinator session complete or saying "all done."**

The purpose is to prevent the coordinator from omitting tracking updates, leaving validation gaps for the next session, or under-documenting work that future sessions need to reconstruct. Each gate is a concrete check, not a hand-wave. Skipping a gate = the protocol is not complete.

This checklist is a peer of the Worker Session Prompt Pre-Flight Checklist above. The pre-flight prevents starting the wrong work; this one prevents finishing incorrectly.

### When to trigger the protocol

Run the protocol on any of these signals — do not wait for the owner to ask:

1. **Owner says "save our place" / "run the end protocol" / "save and close"** — standard trigger.
2. **A defined work item completes** — any task's status changes to Completed, a spec phase ends, a worker-session deliverable lands.
3. **Accumulated ≥5 file edits in this coordinator session** — time to checkpoint. Pause and ask the owner whether to run Gate 1-6 now, then continue.
4. **Context window approaches capacity** — when any always-loaded file or conversation state starts showing signs of pressure (long compacted histories, slow retrieval, truncated diffs). Pause and ask.
5. **An owner-level decision is captured** — when the owner picks from an enumerated list, confirms a spec change, or answers a design question that will inform future work.
6. **Error state or blocker** — coordinator hits something it cannot resolve (failed test, contradicting specs, unresolvable ambiguity). Checkpoint before asking for help.

On triggers 2-6, the coordinator's language is "I'd like to checkpoint the handoff now — Gate 1-6 take ~5 minutes. OK to proceed?"

### Stable-ID schema for mid-session findings


Every coordinator session produces findings that aren't yet full work items but must survive to the next session. Use these stable ID schemes:

| Prefix | Use | Scope | Example |
|--------|-----|-------|---------|
| `SDL-NNN` | Steering-file design decisions | Steering files only | `SDL-003: two-group partition split` |
| `DEC-NNN` | Coordinator decisions between enumerated alternatives | Any design question | `DEC-012: mapping format chose list-of-objects over per-column-groups` |
| `CONSTRAINT-NNN` | Mid-session discoveries about real-world limits | Anywhere | `CONSTRAINT-005: parser regex only recognizes one tag form` |
| `Q-NNN` | Open questions waiting for owner or SME input | Anywhere | `Q-018: does any source column map to target attribute X?` |
| `FOLLOWUP-NNN` | Known future work that isn't yet a full work item | Anywhere | `FOLLOWUP-003: compiler should reject type-mismatched accepts without override` |

IDs are globally unique, monotonically increasing, and **never modified or deleted**. When a DEC is superseded, create a new DEC that explicitly supersedes the old one. When a Q gets answered, move it to the handoff guide's "Resolved This Session" block and reference the new state (e.g., "Q-018 resolved; see design note X").

IDs are declared in the session block of `{HANDOFF_GUIDE}` or (for SDLs) in `{DESIGN_LOG}`. Grep-ability across the project is the point: `grep -rn "^Q-018" .kiro/ {OWNER_REFERENCE_DIR}/` returns every reference.
<!-- {DESIGN_LOG}: your design decision log. Common name: STEERING_DESIGN_LOG.md or DESIGN_DECISIONS.md -->
<!-- {OWNER_REFERENCE_DIR}: directory holding owner-facing reference docs. Common name: ProjectDocs/OwnerReference/ -->

### Gate 1: Verify the work actually landed

**For every artifact you claim was produced or updated in this session:**

- Run `getDiagnostics` on any code file you edited. Expect no new diagnostics.
- Run the test suite for the affected area. Record the pass count in the session log — do not just say "tests pass."
- For any file you wrote via `fsWrite` or `strReplace`: read it back or grep for the specific text you added to confirm it's on disk. Trust-but-verify.
- For any worker-session output you ingested: independently verify the top-line claims (file counts, test counts, distributions) by running a diagnostic script. Worker self-reports can be wrong; coordinator is the auditor.
- If you ran a diagnostic script during the session, confirm it was cleaned up (either deleted or moved to a permanent location if it has ongoing value).

**If any check fails: fix before proceeding to Gate 2.**

### Gate 2: Tracking-file update sweep

**Every work-item state change in this session MUST touch these files:**

| File | When required | What to check |
|------|---------------|---------------|
| `{DELIVERABLES_INDEX}` | Any new/changed work-item status | New row for new items; status column updated; description reflects current state |
| `{DEPENDENCY_MAP}` | Any new/changed work-item status | "Status" column updated; "Blocks/Depends On" updated if dependencies changed |
| `{PROJECT_LOGS_DIR}/<WORK_ITEM>_Log.md` | Any work done on a work item | New activity row with date, description, concrete artifacts produced/changed |
| `{CHANGELOG}` | Any user-visible change | Entry under the current version; named artifacts and decisions |
| `{VERSION_FILE}` | Any user-visible change (prompt for owner confirmation) | Semver bump: patch for bug fix, minor for new capability, major for breaking change. **Do NOT auto-bump — prompt owner: "This session made user-visible change X. Consider bumping VERSION from A.B.C to A.B.D? (owner decision)."** |
| `{HANDOFF_GUIDE}` | Always | "Last Updated" bumped; new current-session block; prior session demoted to "Previous"; "What To Do Next" refreshed; new standing "Deferred / Not Attempted This Session" block populated; any DEC/Q/CONSTRAINT/FOLLOWUP IDs declared |
| `{DESIGN_LOG}` | Any spec or steering-file change | New SDL entry if the change is a design decision (not just bug fix) |
| `.kiro/specs/<feature>/{requirements,design,tasks}.md` | Any spec change | Requirements updated; design updated; tasks.md precondition notes added if a dependency now blocks a later task |
| `{DIRECTORY_GUIDE}` | Folder/file structure changed | New folder or file documented |
| `{START_HERE}` | Hook version change, steering-file count change, major capability added, version bump | "Last Updated" bumped; project-status summary reflects current state |
| `{OWNER_INDEX}` | New owner-reference doc created or reorganized | Index row added; path verified; link resolves |
| `{WORKER_PROMPTS_ARCHIVE}` | Any worker prompt whose work has fully landed | Move completed prompts from the active worker-prompt directory to the archive. Check the active dir for stale completed prompts at every session end — not just the one that completed this session. |

<!-- Placeholder guide for the table above:
    {DEPENDENCY_MAP}: optional dependency map. Common name: PROJECT_DEPENDENCY_MAP.md
    {CHANGELOG}: your project changelog. Common name: CHANGELOG.md
    {VERSION_FILE}: file holding the semver version. Common name: VERSION
    {DIRECTORY_GUIDE}: optional directory inventory. Common name: PROJECT_DIRECTORY_GUIDE.md
    {WORKER_PROMPTS_ARCHIVE}: archive directory for completed worker prompts. Example: OutputFiles/WorkerPrompts/Archive/
-->

**Procedure**: for each file above, use `grepSearch` or `readFile` to confirm the expected content is present. Example: after claiming you added an SDL entry, grep for the new SDL number in `{DESIGN_LOG}` and confirm it exists with the expected date and title. Do not rely on memory of what you wrote.

### Gate 3: Owner-reference files

**Files under `{OWNER_REFERENCE_DIR}` are the canonical external view of the project. They need parallel updates for any coordinator-level change.**

- `{DELIVERABLES_INDEX}` — cross-check with Gate 2
- `{DEPENDENCY_MAP}` — cross-check with Gate 2
- `{DIRECTORY_GUIDE}` — any new folder/file at a tracked level
- `{RESOURCES_INDEX}` — any new master-inventory entry
  <!-- {RESOURCES_INDEX}: optional master inventory of files and resources. Common name: PROJECT_RESOURCES.md -->
- `{DESIGN_LOG}` — new SDL entries
- `{CONTEXT_DOC}` — any new terminology or concept worth preserving
  <!-- {CONTEXT_DOC}: optional glossary / concept file. Common name: PROJECT_CONTEXT.md -->
- `{OWNER_INDEX}` — any new owner-facing doc added to the project
- `{ADR}` — non-steering structural decisions (e.g., "move from flat to nested data format")
  <!-- {ADR}: architecture decision record. Common name: ARCHITECTURE_DECISION_RECORD.md -->

**Verify the Owner Reference files tell a coherent story**: a new reader opening only `{OWNER_REFERENCE_DIR}/` should be able to understand what just changed and why.

### Gate 4: Next-session readability + handoff-guide archive management

**The next coordinator session reads `{HANDOFF_GUIDE}` first. Everything critical must be there, and the guide must stay lean.**

Content checks:
- Is the current-session block specific? (Not "worked on WORK-ITEM-A" but "fixed resolver bug in Stage 1.5, 67/67 tests passing, 36 type-mismatched pairs catalogued at `<path>`.")
- Are decisions with future consequences captured? (e.g., "SDL-003 seed rules are DEFINED but not yet CONSUMED by the resolver — wiring lives in Phase 2 Step 5.")
- Are "gotchas" and pitfalls preserved? (e.g., "Do NOT regenerate the review workspace mid-review — overwrites owner decisions.")
- Is the "What To Do Next" list ordered by realistic dependency, not wishful parallelism?
- Are all open follow-up items listed in the carryover backlog (with FOLLOWUP-NNN IDs if they're real)?
- Is the new "**Deferred / Not Attempted This Session**" block populated? (Even if the answer is "nothing deferred" — that should be explicit.)
- Are DEC/Q/CONSTRAINT IDs introduced this session declared in the session block?
- If this session discovered a bug, gap, or design flaw that deferred to a follow-up: is the follow-up captured as a work item or FOLLOWUP-NNN with a name and (if appropriate) prompt file?

Archive management (size control — the handoff guide must stay navigable):
- Walk the "Previous Session" blocks in the guide from oldest to newest.
- For each block: does it reference any **active, non-terminal** work item (status = Not Started / In Progress / Blocked)?
  - If YES: keep the block in the primary handoff guide.
  - If NO (every work item the block mentions is Completed / Superseded / Retired / Archived) **AND** the block is older than the current session's date: move the block to `{HANDOFF_ARCHIVE_PATTERN}` (create the archive file for the appropriate month if it doesn't exist; append the block chronologically).
    <!-- {HANDOFF_ARCHIVE_PATTERN}: monthly archive file pattern. Example: CONVERSATION_HANDOFF_ARCHIVE_YYYY-MM.md -->
- After archival: grep the primary guide for every work-item ID still referenced. Confirm each is still active. If a Completed item only has a passing reference ("blocked on X, which is done"), that reference can be pruned to a one-line summary.
- The primary handoff guide should rarely exceed ~500 lines. If it does, the archive sweep was too conservative.

Preserve in the primary guide regardless of age:
- Every ID declared in the last ~30 days (DEC/Q/CONSTRAINT/FOLLOWUP) — their initial declaration block stays until every ID is resolved and archived.
- The most recent SDL references even if the underlying session block is archived.
- Anything the current "What To Do Next" list depends on.

### Gate 5: Documentation gaps and workflow improvements

**This session taught us something. Capture it.**

Ask explicitly:
- **Did a bug, gap, or mistake happen in this session?** If yes, what would have prevented it? Is that preventative now codified in a checklist, steering file, or workflow doc? If not, add it before closing.
- **Did the worker session or coordinator session need to re-derive data that already exists?** If yes, update the pre-flight checklist in this file with a new "do not re-derive" example.
- **Did a spec-vs-implementation inconsistency surface?** If yes, flag as a follow-up work item (even if minor) so it doesn't keep surprising future sessions.
- **Did a coordinator decision require enumerating alternatives the owner hadn't seen before?** If yes, consider whether the owner-reference docs need a new section documenting the decision tree.
- **Did the session end with "run the end-session protocol and I'll follow up"?** The follow-up questions the owner tends to ask post-protocol indicate gaps in the protocol itself — add them as gates here.
- **Did this session surface new FOLLOWUP or CONSTRAINT IDs?** Declare them in Gate 4's content checklist. Do not let them live as comments inside other docs.

### Gate 6: Self-audit before declaring complete

**Run these four questions against yourself — do not wait for the owner to ask them.**

1. **Have I double-checked my work?** — Re-read any file you claim was updated. Run diagnostics on any code you edited. Grep for new content to confirm it exists.
2. **Have I updated all project files, including project owner files?** — Walk through Gate 2 and Gate 3 tables file-by-file. Mark each "done" or "N/A for this session." No "probably already there."
3. **Have I ensured my updates have not omitted detail a future session could need?** — Read `{HANDOFF_GUIDE}` as if you were a new session. Does it tell you everything you need? If "I'd ask a question to the previous session at this point," that question's answer belongs in the handoff.
4. **Are there documentation gaps or workflow updates this session should spawn?** — Walk through Gate 5. Be honest: if a fix-after-the-fact cost you 30+ minutes this session that wouldn't have cost time with better docs, that's a gap.

### Gate 7: Version-control safety net (reminder-only, non-blocking)

**Before declaring the session complete, check the git status and remind the owner.**

- Run `git status` (or equivalent) and count files modified since the last push.
- If ≥3 files are modified OR any of {`{HANDOFF_GUIDE}`, `{DESIGN_LOG}`, `{DELIVERABLES_INDEX}`, any `{PROJECT_LOGS_DIR}/*.md`, any `.kiro/specs/*/` file} is modified: remind the owner that uncommitted coordinator-session work is local-only.
- Suggested language: "Session complete. `git status` shows N files modified since last push (including handoff guide + design log + logs). Consider `git add` + `git commit` + `git push` to preserve this session's work remotely — or acknowledge that work stays local for now."
- **This gate is reminder-only. Owner decides whether to push. Coordinator does not block or auto-commit.**

### Gate 8: Final confirmation

**Only after all seven gates pass: confirm to the owner that the session is complete. Use concrete language ("67/67 tests pass, 4 tracking files updated, SDL-003 logged, 3 worker prompts queued with dependency notes") not hand-wavy language ("all done, everything updated").**

### What NOT to do during the end-session protocol

- Do NOT say "all done" or "session complete" until every gate passes.
- Do NOT assume a file was updated because you "remember" updating it — verify.
- Do NOT leave resolved follow-ups undocumented. If the session surfaced and fixed a bug, the fix belongs in a log, the bug's origin belongs in an SDL entry (if design-level), and any downstream cleanup belongs on the carryover backlog.
- Do NOT omit validation claims that the next session can't independently verify. Say "67/67 tests pass (verified via `pytest tests/<path>/`)" not "tests pass."
- Do NOT skip gates because the session was short or "just" tracking updates. Tracking updates are where drift accumulates; they need the same rigor as code changes.
- Do NOT auto-bump `{VERSION_FILE}` or auto-push to git. Both are owner decisions; coordinator prompts but doesn't act.
- Do NOT let the handoff guide grow unbounded. If Gate 4's archive sweep didn't move anything and the guide is >700 lines, the sweep was too conservative — revisit which "Previous Session" blocks reference only terminal work items.
