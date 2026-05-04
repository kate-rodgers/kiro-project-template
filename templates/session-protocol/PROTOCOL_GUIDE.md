# Coordinator Session Protocol Guide — Owner Reference

**Audience**: You (the project owner) and anyone onboarding to the project. This document explains the coordinator session end protocol in plain terms — why it exists, what decisions shaped it, what external research informed it, and how to evolve it.

**Not operational steering**. The operational checklist that the coordinator follows lives at `.kiro/steering/project-workflow.md` under "Coordinator Session End Protocol Checklist". This doc explains that checklist to you. A standalone reference version exists at `templates/session-protocol/COORDINATOR_PROTOCOL.md` for projects that want to include the gate-by-gate checklist in a non-steering location.

**Last Updated**: {DATE}

---

## 1. What problem the protocol solves

A coordinator session talks to you and to worker sessions. It produces file changes, spec updates, logs, and tracking-file updates across the project. When the session ends — either because you say "save our place" or because the context window fills — the next coordinator session has to pick up where this one left off. If the current session doesn't capture its state cleanly, the next session either rediscovers work already done (wasted time) or forgets decisions already made (wasted work + introduced inconsistency).

The protocol is a structured way for the coordinator to close a session without losing state.

## 2. Why we needed a formal protocol (not just habit)

Before this kind of protocol is codified, sessions tend to end on an ad-hoc basis. A typical pattern: the coordinator says "all done," and the owner has to ask four follow-up questions, each of which surfaces a real gap:

1. **"Do you need to double-check your work?"** — often finds that a claimed file update wasn't actually saved, or that tests hadn't been run.
2. **"Have you updated all project files?"** — often finds that one or two tracking files have been missed.
3. **"Have you ensured your updates preserve future-session detail?"** — often finds that important gotchas or follow-ups were documented in a log file but not surfaced in the handoff guide.
4. **"Are there documentation gaps this session should spawn?"** — often finds the session had discovered a bug or workflow flaw that needed to become a follow-up work item and wasn't captured.

Each question is effectively a validation gate that should have been run by the coordinator proactively before declaring the session done. The protocol is what makes those gates explicit and mandatory instead of owner-triggered.

## 3. External research that informed the design

Published best practices across multiple AI-coding-agent communities (Claude Code, Cursor, Codex, Kiro, and others) converge on a few patterns. The ones this protocol adopts:

| Source | Key pattern we adopted |
|--------|------------------------|
| [Augment session-end spec update](https://www.augmentcode.com/guides/session-end-spec-update-ai-agents) | Stable-ID schema (DEC-NNN / CONSTRAINT-NNN / Q-NNN) for mid-session findings that aren't yet work items. Annotation-over-rewrite rule. Target context files small enough to read fully. |
| [Fast.io agent handoff protocol](https://fast.io/resources/ai-agent-handoff-protocol/) | Four trigger types: confidence threshold, critical action, error state, completion. "Context package" concept: handoff includes prompt history + files + errors + action summary. |
| [Lobehub agent handoff skill](https://lobehub.com/skills/suyashb734-cliagents-agent-handoff) | Structured checklist: work summary, decision rationale, exact files/locations modified, outstanding issues, prioritized next steps. |
| [Blackdog Labs handoff protocol](https://blackdoglabs.io/blog/claude-code-decoded-handoff-protocol) | Quantified cost: unstructured handoffs consume 10K+ tokens on re-explanation; structured cuts to <2K. |
| [session-handoff skill (davila7)](https://playbooks.com/skills/davila7/claude-code-templates/session-handoff) | Six proactive triggers including "context window approaches capacity" and "major task milestone completed." |
| Gen AI developer docs | Session-end protocols are reusable Agent SOPs — a capability type for repeatable workflows. Triggers matter. |

Content rephrased for compliance with licensing restrictions.

The common thread: handoffs are too important to leave to memory. Every community that has worked on this problem at scale ends up with a written checklist.

## 4. The design principles we chose

When writing the protocol, these principles were picked over alternatives:

**Gates, not guidelines.** A gate is a concrete check with a pass/fail answer. A guideline is advice. Gates were picked because guidelines degrade under time pressure; gates can be audited.

**Specific files, not "tracking files."** The Gate 2 table names every file and what to check in each. This was picked over "update the relevant tracking files" because the latter is how files get missed.

**Independent verification over self-report.** The coordinator audits worker-session output. The coordinator verifies its own claims by grepping for new content it just wrote. Trust but verify applies to the coordinator itself. Picked this because worker self-reports can be inaccurate; independent verification catches the drift.

**Annotation, not rewrite.** Log entries, SDL entries, CHANGELOG entries are append-only. New entries never modify old ones. Picked this because rewriting introduces silent drift and breaks grep-ability.

**Owner decides, coordinator prompts.** Version bumps, VCS commits, archival decisions — the coordinator surfaces the need but doesn't act. Picked this because the owner has project context the coordinator doesn't (e.g., "don't push yet, I'm iterating on the demo").

**Stable IDs for everything future-dated.** Open questions, known constraints, follow-ups get IDs like Q-018, CONSTRAINT-005, FOLLOWUP-003. These IDs never change or disappear. Picked over "note it in the log" because grep-ability across sessions is the point.

**Archive by status, not age.** A session block with open work items stays in the primary handoff guide regardless of age. A session block with all terminal work items archives out even if recent. Picked this over a fixed age cutoff because age doesn't correlate with relevance.

## 5. What the protocol does, at a glance

The coordinator runs 8 gates before declaring a session complete:

| Gate | Purpose | What it catches |
|------|---------|-----------------|
| 1 | Verify the work actually landed | Unsaved edits, unrun tests, worker-report inaccuracies, leftover diagnostic scripts |
| 2 | Tracking-file update sweep | Missed updates to tracking files (deliverables index, dependency map, work-item log, changelog, version, handoff guide, design log, spec files, directory guide, start-here, owner index, worker-prompt archive) |
| 3 | Owner-reference files | Parallel updates across the owner-reference directory so external view is coherent |
| 4 | Next-session readability + archive management | Handoff guide is useful to a fresh coordinator; old session blocks with only terminal work items move to monthly archive files |
| 5 | Documentation gaps + workflow improvements | Lessons learned this session are captured so they don't have to be rediscovered |
| 6 | Self-audit (the 4 recurring questions) | The same questions the owner used to ask become gates the coordinator runs proactively |
| 7 | Version-control safety net | Reminder-only: uncommitted coordinator work gets flagged, owner decides whether to push |
| 8 | Final confirmation in concrete language | Coordinator says "67/67 tests pass, 4 tracking files updated, SDL-003 logged" not "all done" |

All 8 must pass before the coordinator confirms the session is complete.

## 6. When the protocol fires

The coordinator runs the protocol on any of these triggers, not just when you ask:

1. You say "save our place" / "run the end protocol" / "save and close" (the standard trigger)
2. A defined work item completes (any task status change to Completed, a spec phase ends, a worker-session deliverable lands)
3. ≥5 file edits in the current coordinator session (ask whether to checkpoint)
4. Context window shows signs of pressure (ask whether to checkpoint before it degrades)
5. An owner-level decision is captured (good moment to checkpoint the decision rationale)
6. Error/blocker the coordinator can't resolve (checkpoint before asking for help)

On triggers 2-6, the coordinator asks "I'd like to checkpoint the handoff now — Gate 1-6 take ~5 minutes. OK to proceed?" rather than running the protocol silently. You can say yes, defer, or override.

## 7. The stable-ID schema

Most projects start with just one kind of stable ID (typically SDL-NNN for design decisions, plus work-item IDs). Everything else lives in bullet lists and gets lost across sessions.

This protocol introduces four more ID schemes for mid-session findings:

| Prefix | Use | Grep-test you can run |
|--------|-----|------------------------|
| `DEC-NNN` | A coordinator decision between alternatives you picked from. | `grep -rn "^DEC-" .kiro/ {OWNER_REFERENCE_DIR}/ {HANDOFF_GUIDE}` |
| `CONSTRAINT-NNN` | A real-world limit discovered mid-work. | `grep -rn "^CONSTRAINT-" .kiro/ {OWNER_REFERENCE_DIR}/ {PROJECT_LOGS_DIR}/` |
| `Q-NNN` | An open question awaiting input from you or an SME. | `grep -rn "^Q-" {HANDOFF_GUIDE} {OWNER_REFERENCE_DIR}/` |
| `FOLLOWUP-NNN` | Known future work not yet a full work item. | `grep -rn "^FOLLOWUP-" .` |

IDs are declared in the session block of `{HANDOFF_GUIDE}` (or, for SDLs, in `{DESIGN_LOG}`). Once declared, they're never modified or deleted. When a DEC is superseded, a new DEC entry says "supersedes DEC-012." When a Q is answered, the answer lands as a new entry in the handoff ("Q-018 resolved: answer is X; see design note").

**Why this matters for you**: when you want to know "what open questions does this project have?" you can grep for `^Q-` across the project and get a complete list. Without a stable ID schema, you'd have to read every log file.

## 8. Archive rule for the handoff guide

**Rule**: Move a "Previous Session" block from `{HANDOFF_GUIDE}` to `{HANDOFF_ARCHIVE_PATTERN}` when **both** of these are true:

1. Every work item referenced in the block has terminal status (Completed / Superseded / Retired / Archived).
2. The block is older than the current session.

A session block that references any active work item stays in the primary handoff guide regardless of age. A block with all terminal items moves to archive even if recent.

**Why work-item status instead of just age**: a 6-week-old session documenting a still-blocking dependency is more relevant than a 1-day-old session where everything completed. Status is the right relevance signal; age is a proxy that sometimes misleads.

**Target primary-guide size**: under 500 lines. Larger guides cost more context budget every session; the archive rule is what keeps the guide navigable.

**What stays in the primary guide regardless of archive**:
- Every DEC / Q / CONSTRAINT / FOLLOWUP ID declared in the last ~30 days (until resolved)
- Anything the current "What To Do Next" list depends on
- Most recent SDL references

## 9. What each coordinator session touches

Any session that does real work will touch some subset of these files. The protocol ensures none are missed:

**Always** (every session):
- `{HANDOFF_GUIDE}` — current-session block added
- `{START_HERE}` — updated if hook version, steering count, or project status changed

**If a work item changed status**:
- `{DELIVERABLES_INDEX}`
- `{DEPENDENCY_MAP}`
- `{PROJECT_LOGS_DIR}/<WORK_ITEM>_Log.md`

**If a user-visible change landed**:
- `{CHANGELOG}` — new entry
- `{VERSION_FILE}` — owner decides whether to bump (coordinator prompts)

**If a spec or steering file changed**:
- `{DESIGN_LOG}` — new SDL entry
- `.kiro/specs/<feature>/{requirements,design,tasks}.md` — updated
- `{DIRECTORY_GUIDE}` — if file structure changed

**If an owner-facing doc was added or reorganized**:
- `{OWNER_INDEX}` — indexed

**Always, if worker prompts completed**:
- Move completed prompts from the active worker-prompt directory to `{WORKER_PROMPTS_ARCHIVE}`

## 10. What the protocol explicitly does NOT do

- **Does not auto-push to VCS.** Gate 7 reminds; you decide.
- **Does not auto-bump VERSION.** Gate 2 prompts; you decide.
- **Does not auto-archive the handoff guide.** The coordinator identifies candidates for archive and proposes them; you can approve or defer.
- **Does not block on any gate.** If a gate fails, the coordinator surfaces the failure and asks how to proceed. No silent abort.
- **Does not assume session-level context is preserved.** The protocol produces file state; memory evaporates when the session ends. File state is all that survives.

## 11. How this will evolve

Every coordinator session has a Gate 5 question: "did this session teach us something the protocol should encode?" Expect to add gates or refine existing ones as real operational experience surfaces gaps.

The initial version of any project's protocol tends to be a response to recurring follow-up questions. The next version tends to incorporate external-research best practices plus the next round of questions. Versions after that come when several sessions running the protocol surface new patterns.

**How you can drive the next version faster**: when you notice yourself asking the coordinator the same question twice across different sessions, that's a signal that the current version is missing a gate. Say so — "this is the third time I've asked you to check X; make it a gate" — and add it in a new SDL entry.

## 12. Where to find everything

| What you want | Where it is |
|---------------|-------------|
| The operational checklist the coordinator follows | `.kiro/steering/project-workflow.md` (section: Coordinator Session End Protocol Checklist) |
| Standalone reference version of the 8 gates (for non-Kiro contexts) | `templates/session-protocol/COORDINATOR_PROTOCOL.md` |
| The version history of this protocol | `{DESIGN_LOG}` SDL entries tagged with protocol changes |
| This guide (rationale + philosophy) | `templates/session-protocol/PROTOCOL_GUIDE.md` (the file you're reading) |
| Every mid-session finding ever declared | Grep: `grep -rn "^DEC-\|^CONSTRAINT-\|^Q-\|^FOLLOWUP-\|^SDL-" .` |
| What to read at the start of a new coordinator session | `{START_HERE}` + `{HANDOFF_GUIDE}` + `.kiro/steering/project-workflow.md` |

## 13. If you want to change something

Want a new gate? Amend `.kiro/steering/project-workflow.md` and append a new SDL entry explaining why.

Want to drop a gate? Same process. SDLs are append-only, so the removal is logged (new SDL explicitly supersedes the one that established the gate).

Want a different ID scheme? Propose it. The four we have (DEC/CONSTRAINT/Q/FOLLOWUP) came from external-research best practices — if those don't fit your mental model, swap them.

Want to archive this guide or rewrite it? Both are fine. The guide is yours.

---

## Customization

The protocol generalizes across project types, but a few parts benefit from per-project adjustment:

**Choosing which gates apply.** Small projects (one-person, single workstream) can often collapse Gate 3 into Gate 2 if there's no separate owner-reference directory. Large projects (multiple workstreams, multiple owners) may want to split Gate 2 into sub-gates per workstream. Keep the gate *count* meaningful — if a gate never catches anything, consider folding it in or dropping it, but log the change as an SDL so the reasoning survives.

**Adapting the tracking-file table.** The Gate 2 table is a starting point, not a definitive list. Your project may not have every file listed there, or it may have additional tracking files (board-updates, metric dashboards, release notes) that belong in the update pass. Replace placeholders with your real files, delete rows that don't apply, and add rows for files unique to your context.

**Setting the handoff-guide size target.** The "500 lines" target assumes a moderately complex project with ~20-40 active work items and a context budget of ~100K tokens. For smaller projects, a stricter target (300 lines) keeps handoffs fast. For larger projects with longer decision histories, a looser target (750 lines) may be necessary before the archive sweep pays off.

**Deciding which stable-ID prefixes to use.** Five prefixes (SDL / DEC / CONSTRAINT / Q / FOLLOWUP) is the full set; most projects can start with just SDL and Q and add the others as needed. Don't introduce all five on day one if you won't use them all — unused prefixes are noise.

**Trigger thresholds.** The "≥5 file edits" threshold in trigger #3 is a starting point. Some projects run shorter/longer coordinator sessions and adjust this accordingly. Whatever threshold you pick, it should be small enough that the checkpoint still feels useful and large enough that you're not checkpointing every other prompt.

**VCS specifics in Gate 7.** If your project uses a VCS other than git (Mercurial, a monorepo tool, etc.), rewrite the `git status` step to the equivalent command. Keep the "reminder-only, non-blocking" principle.

---

**Companion documents**:
- `.kiro/steering/project-workflow.md` — operational protocol (what the coordinator does)
- `templates/session-protocol/COORDINATOR_PROTOCOL.md` — standalone 8-gate reference
- `{DESIGN_LOG}` — design-decision history for steering/spec files

---

## Placeholder guide

Replace these with your project-specific paths before using:

| Placeholder | What it represents |
|-------------|--------------------|
| `{HANDOFF_GUIDE}` | Session-state handoff file (e.g., `CONVERSATION_HANDOFF_GUIDE.md`) |
| `{DELIVERABLES_INDEX}` | Work-item index (e.g., `PROJECT_DELIVERABLES_INDEX.md`) |
| `{DESIGN_LOG}` | Design-decision log (e.g., `STEERING_DESIGN_LOG.md`) |
| `{CHANGELOG}` | Project changelog (e.g., `CHANGELOG.md`) |
| `{VERSION_FILE}` | Semver version holder (e.g., `VERSION`) |
| `{START_HERE}` | Top-level orientation (e.g., `START_HERE.md` or `README.md`) |
| `{DIRECTORY_GUIDE}` | Directory inventory (optional — e.g., `PROJECT_DIRECTORY_GUIDE.md`) |
| `{OWNER_INDEX}` | Owner-reference doc index (optional) |
| `{DEPENDENCY_MAP}` | Work-item dependency map (optional) |
| `{OWNER_REFERENCE_DIR}` | Owner-facing reference directory (e.g., `ProjectDocs/OwnerReference/`) |
| `{PROJECT_LOGS_DIR}` | Per-work-item activity logs directory (e.g., `Project_Logs/`) |
| `{WORKER_PROMPTS_ARCHIVE}` | Completed worker-prompt archive (e.g., `OutputFiles/WorkerPrompts/Archive/`) |
| `{HANDOFF_ARCHIVE_PATTERN}` | Monthly handoff archive file pattern (e.g., `CONVERSATION_HANDOFF_ARCHIVE_YYYY-MM.md`) |
