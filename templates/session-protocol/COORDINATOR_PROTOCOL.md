# Coordinator Session End Protocol — Standalone Reference

**Audience**: Human readers (project owner, reviewers, onboarding engineers). This document describes the 8-gate protocol that a coordinator session runs before declaring itself complete. It is a human-readable companion to the operational version embedded in `.kiro/steering/project-workflow.md`.

**Not operational steering**. The live version the coordinator follows lives at `.kiro/steering/project-workflow.md` under "Coordinator Session End Protocol Checklist". This file exists so that owners, reviewers, and new contributors can read the protocol end-to-end without wading through boot-sequence rules.

---

## Why a formal protocol

A coordinator session produces file changes, spec updates, logs, and tracking-file updates across the project. When the session ends — either because the owner says "save our place" or because the context window fills — the next coordinator session has to pick up where this one left off. If the current session doesn't capture its state cleanly, the next session either rediscovers work already done (wasted time) or forgets decisions already made (wasted work + introduced inconsistency).

The protocol is a structured way for the coordinator to close a session without losing state.

## When to trigger the protocol

Run the protocol on any of these signals — do not wait for the owner to ask:

1. **Owner says "save our place" / "run the end protocol" / "save and close"** — standard trigger.
2. **A defined work item completes** — any task's status changes to Completed, a spec phase ends, a worker-session deliverable lands.
3. **Accumulated ≥5 file edits in this coordinator session** — time to checkpoint. Pause and ask the owner whether to run Gate 1-6 now, then continue.
4. **Context window approaches capacity** — when always-loaded files or conversation state start showing signs of pressure (long compacted histories, slow retrieval, truncated diffs). Pause and ask.
5. **An owner-level decision is captured** — when the owner picks from an enumerated list, confirms a spec change, or answers a design question that will inform future work.
6. **Error state or blocker** — coordinator hits something it cannot resolve (failed test, contradicting specs, unresolvable ambiguity). Checkpoint before asking for help.

On triggers 2-6, the coordinator's language is "I'd like to checkpoint the handoff now — Gate 1-6 take ~5 minutes. OK to proceed?"

## Stable-ID schema for mid-session findings

Every coordinator session produces findings that aren't yet full work items but must survive to the next session. Use these stable ID schemes:

| Prefix | Use | Scope | Example |
|--------|-----|-------|---------|
| `SDL-NNN` | Steering-file design decisions | Steering files only | `SDL-003: two-group partition split` |
| `DEC-NNN` | Coordinator decisions between enumerated alternatives | Any design question | `DEC-012: mapping format chose list-of-objects over per-column-groups` |
| `CONSTRAINT-NNN` | Mid-session discoveries about real-world limits | Anywhere | `CONSTRAINT-005: parser regex only recognizes one tag form` |
| `Q-NNN` | Open questions waiting for owner or SME input | Anywhere | `Q-018: does any source column map to target attribute X?` |
| `FOLLOWUP-NNN` | Known future work that isn't yet a full work item | Anywhere | `FOLLOWUP-003: compiler should reject type-mismatched accepts without override` |

IDs are globally unique, monotonically increasing, and **never modified or deleted**. When a DEC is superseded, create a new DEC that explicitly supersedes the old one. When a Q gets answered, move it to the handoff guide's "Resolved This Session" block. IDs are declared in the session block of `{HANDOFF_GUIDE}` (or, for SDLs, in `{DESIGN_LOG}`). Grep-ability across the project is the point.

---

## Gate 1: Verify the work actually landed

**For every artifact you claim was produced or updated in this session:**

- Run `getDiagnostics` on any code file you edited. Expect no new diagnostics.
- Run the test suite for the affected area. Record the pass count in the session log — do not just say "tests pass."
- For any file you wrote via `fsWrite` or `strReplace`: read it back or grep for the specific text you added to confirm it's on disk. Trust-but-verify.
- For any worker-session output you ingested: independently verify the top-line claims (file counts, test counts, distributions) by running a diagnostic script. Worker self-reports can be wrong; coordinator is the auditor.
- If you ran a diagnostic script during the session, confirm it was cleaned up (either deleted or moved to a permanent location if it has ongoing value).

**If any check fails: fix before proceeding to Gate 2.**

## Gate 2: Tracking-file update sweep

**Every work-item state change in this session MUST touch these files:**

| File | When required | What to check |
|------|---------------|---------------|
| `{DELIVERABLES_INDEX}` | Any new/changed work-item status | New row for new items; status column updated; description reflects current state |
| `{DEPENDENCY_MAP}` | Any new/changed work-item status | "Status" column updated; "Blocks/Depends On" updated if dependencies changed |
| `{PROJECT_LOGS_DIR}/<WORK_ITEM>_Log.md` | Any work done on a work item | New activity row with date, description, concrete artifacts produced/changed |
| `{CHANGELOG}` | Any user-visible change | Entry under the current version; named artifacts and decisions |
| `{VERSION_FILE}` | Any user-visible change (prompt for owner confirmation) | Semver bump. Do NOT auto-bump — prompt the owner. |
| `{HANDOFF_GUIDE}` | Always | "Last Updated" bumped; new current-session block; prior session demoted; "What To Do Next" refreshed; "Deferred / Not Attempted This Session" populated; any DEC/Q/CONSTRAINT/FOLLOWUP IDs declared |
| `{DESIGN_LOG}` | Any spec or steering-file change | New SDL entry if the change is a design decision |
| `.kiro/specs/<feature>/{requirements,design,tasks}.md` | Any spec change | Requirements / design / tasks kept consistent; preconditions added if a dependency now blocks a later task |
| `{DIRECTORY_GUIDE}` | Folder/file structure changed | New folder or file documented |
| `{START_HERE}` | Hook version change, major capability added, version bump | "Last Updated" bumped; project-status summary reflects current state |
| `{OWNER_INDEX}` | New owner-reference doc created or reorganized | Index row added; path verified; link resolves |
| `{WORKER_PROMPTS_ARCHIVE}` | Any worker prompt whose work has fully landed | Move completed prompts from the active directory to the archive |

**Procedure**: for each file above, use `grepSearch` or `readFile` to confirm the expected content is present. Do not rely on memory of what you wrote.

## Gate 3: Owner-reference files

**Files under `{OWNER_REFERENCE_DIR}` are the canonical external view of the project. They need parallel updates for any coordinator-level change.**

- `{DELIVERABLES_INDEX}` — cross-check with Gate 2
- `{DEPENDENCY_MAP}` — cross-check with Gate 2
- `{DIRECTORY_GUIDE}` — any new folder/file at a tracked level
- `{RESOURCES_INDEX}` — any new master-inventory entry
- `{DESIGN_LOG}` — new SDL entries
- `{CONTEXT_DOC}` — any new terminology or concept worth preserving
- `{OWNER_INDEX}` — any new owner-facing doc added to the project
- `{ADR}` — non-steering structural decisions

**Verify the Owner Reference files tell a coherent story**: a new reader opening only `{OWNER_REFERENCE_DIR}/` should be able to understand what just changed and why.

## Gate 4: Next-session readability + handoff-guide archive management

**The next coordinator session reads `{HANDOFF_GUIDE}` first. Everything critical must be there, and the guide must stay lean.**

Content checks:
- Is the current-session block specific, with file paths and quantities?
- Are decisions with future consequences captured?
- Are "gotchas" and pitfalls preserved?
- Is the "What To Do Next" list ordered by realistic dependency, not wishful parallelism?
- Are all open follow-up items listed in the carryover backlog (with FOLLOWUP-NNN IDs if real)?
- Is the "Deferred / Not Attempted This Session" block populated? Even "nothing deferred" must be explicit.
- Are DEC/Q/CONSTRAINT IDs introduced this session declared in the session block?

Archive management (size control):
- Walk the "Previous Session" blocks oldest to newest.
- Move a block to `{HANDOFF_ARCHIVE_PATTERN}` when **both** are true: (a) every work item it references is terminal (Completed / Superseded / Retired / Archived), and (b) the block is older than the current session.
- After archival: grep the primary guide for every work-item ID still referenced. Confirm each is still active.
- The primary handoff guide should rarely exceed ~500 lines.

## Gate 5: Documentation gaps and workflow improvements

**This session taught us something. Capture it.**

Ask:
- Did a bug, gap, or mistake happen in this session? What would have prevented it? Is that preventative now codified?
- Did the session need to re-derive data that already exists? If so, update the pre-flight checklist with a new "do not re-derive" example.
- Did a spec-vs-implementation inconsistency surface? Flag as a follow-up work item.
- Did a coordinator decision require enumerating alternatives the owner hadn't seen before? Consider whether the owner-reference docs need a new section.
- Did the session end with "run the end-session protocol and I'll follow up"? The follow-up questions the owner asks post-protocol indicate gaps in the protocol itself — add them as gates.

## Gate 6: Self-audit before declaring complete

**Run these four questions against yourself — do not wait for the owner to ask them.**

1. Have I double-checked my work? Re-read updated files; run diagnostics; grep for new content.
2. Have I updated all project files, including owner-reference files? Walk Gate 2 and Gate 3 file-by-file.
3. Have I ensured my updates preserve the detail a future session needs? Read `{HANDOFF_GUIDE}` as if you were a new session.
4. Are there documentation gaps or workflow updates this session should spawn? Walk Gate 5.

## Gate 7: Version-control safety net (reminder-only, non-blocking)

**Before declaring the session complete, check git status and remind the owner.**

- Run `git status` (or equivalent) and count files modified since the last push.
- If ≥3 files are modified OR any of {`{HANDOFF_GUIDE}`, `{DESIGN_LOG}`, `{DELIVERABLES_INDEX}`, any `{PROJECT_LOGS_DIR}/*.md`, any `.kiro/specs/*/` file} is modified: remind the owner.
- Suggested language: "Session complete. `git status` shows N files modified since last push (including handoff guide + design log + logs). Consider `git add` + `git commit` + `git push` to preserve this session's work remotely — or acknowledge that work stays local for now."
- **Reminder-only. Owner decides. Coordinator does not block or auto-commit.**

## Gate 8: Final confirmation

**Only after all seven gates pass: confirm to the owner that the session is complete. Use concrete language ("67/67 tests pass, 4 tracking files updated, SDL-003 logged, 3 worker prompts queued with dependency notes") not hand-wavy language ("all done, everything updated").**

---

## What NOT to do

- Do NOT say "all done" or "session complete" until every gate passes.
- Do NOT assume a file was updated because you "remember" updating it — verify.
- Do NOT leave resolved follow-ups undocumented.
- Do NOT omit validation claims that the next session can't independently verify. Say "67/67 tests pass (verified via `pytest tests/<path>/`)" not "tests pass."
- Do NOT skip gates because the session was short or "just" tracking updates.
- Do NOT auto-bump `{VERSION_FILE}` or auto-push to git. Both are owner decisions.
- Do NOT let the handoff guide grow unbounded.

---

## Customization

This protocol generalizes cleanly across project types, but a few parts benefit from per-project adjustment:

**Gate 2 file table.** Replace every `{PLACEHOLDER}` with your project's actual file name. If your project doesn't have a given file (for example, no `{DEPENDENCY_MAP}` because dependency information lives in `{DELIVERABLES_INDEX}`), delete that row. Do not keep placeholder rows that point at files that don't exist.

**Gate 3 owner-reference set.** If your project does not use an `{OWNER_REFERENCE_DIR}` pattern (all docs live flat at the root, for example), fold the Gate 3 content checks into Gate 2 and delete Gate 3.

**Gate 5 language.** The reflection prompts should feel natural to your team. If you prefer more concise questions, trim them. The principle — "this session taught us something; capture it" — is the part that matters.

**Gate 7 VCS specifics.** If your project uses a VCS other than git (Mercurial, a monorepo tool, etc.), rewrite the "Run `git status`" step to the equivalent command. Keep the "reminder-only, non-blocking" principle.

**Trigger threshold in Gate 3 of "When to trigger".** The "≥5 file edits" threshold is a starting point. Some projects run shorter/longer coordinator sessions and adjust this accordingly.

**Stable-ID prefixes.** The five prefixes (SDL / DEC / CONSTRAINT / Q / FOLLOWUP) come from a mix of external research and project experience. If your team already uses different prefixes (ADR-NNN for architecture decisions, RFC-NNN for proposals, etc.), keep yours and drop overlapping placeholders. Don't introduce three similar prefixes where one would do.

**The 500-line handoff-guide target.** That number comes from experience with projects whose always-loaded set approaches 100K tokens. If your project's always-loaded set is smaller, you can tolerate a longer handoff guide before archival pressure kicks in.

---

## Placeholder guide

Replace these with your project-specific paths before using:

| Placeholder | What it represents | Common name |
|-------------|--------------------|-------------|
| `{HANDOFF_GUIDE}` | Session-state handoff file | `CONVERSATION_HANDOFF_GUIDE.md` |
| `{DELIVERABLES_INDEX}` | Work-item index | `PROJECT_DELIVERABLES_INDEX.md` |
| `{DESIGN_LOG}` | Design-decision log | `STEERING_DESIGN_LOG.md` or `DESIGN_DECISIONS.md` |
| `{CHANGELOG}` | Project changelog | `CHANGELOG.md` |
| `{VERSION_FILE}` | Semver version holder | `VERSION` |
| `{START_HERE}` | Top-level orientation | `START_HERE.md` or `README.md` |
| `{DIRECTORY_GUIDE}` | Directory inventory (optional) | `PROJECT_DIRECTORY_GUIDE.md` |
| `{OWNER_INDEX}` | Owner-reference doc index (optional) | `PROJECT_OWNER_INDEX.md` |
| `{DEPENDENCY_MAP}` | Work-item dependency map (optional) | `PROJECT_DEPENDENCY_MAP.md` |
| `{RESOURCES_INDEX}` | Master inventory of resources (optional) | `PROJECT_RESOURCES.md` |
| `{CONTEXT_DOC}` | Glossary / concept file (optional) | `PROJECT_CONTEXT.md` |
| `{ADR}` | Architecture decision record (optional) | `ARCHITECTURE_DECISION_RECORD.md` |
| `{OWNER_REFERENCE_DIR}` | Directory for owner-facing reference docs | `ProjectDocs/OwnerReference/` |
| `{PROJECT_LOGS_DIR}` | Directory for per-work-item activity logs | `Project_Logs/` |
| `{WORKER_PROMPTS_ARCHIVE}` | Archive destination for completed worker prompts | `OutputFiles/WorkerPrompts/Archive/` |
| `{HANDOFF_ARCHIVE_PATTERN}` | Monthly archive file pattern | `CONVERSATION_HANDOFF_ARCHIVE_YYYY-MM.md` |
