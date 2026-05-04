# Methodology

**Audience**: Anyone adopting this template. This is the "why" behind the pieces — what the methodology is, where it came from, and how the parts fit together. Each component has a separate operational or reference doc; this file explains how they connect.

**Last Updated**: {DATE}

---

## Overview

This methodology was developed over several months of managing a large knowledge-engineering project with an AI coding assistant in the Kiro IDE. The project spanned 120+ steering files, 650+ reference documents, and 50+ tracked work items, with most of the day-to-day work done in conversation with the AI. It addresses the core challenge of AI-assisted development: **sessions are ephemeral but projects are persistent**.

The pieces you'll see below — the coordinator/worker model, the handoff protocol, spec-driven development, the design decision log, the stable-ID schema, three-tier knowledge architecture, property-based testing — are not independent ideas. They all exist to solve variants of the same problem: keep project state recoverable across session boundaries, and keep human decisions from being forgotten or re-litigated.

## 1. The core problem

AI coding assistants have no memory between sessions. Every new conversation starts from zero: no knowledge of what was decided yesterday, no memory of why a file looks the way it does, no awareness of the half-finished refactor a previous session paused on.

In a short-lived task ("write me a function that does X"), this doesn't matter. The work fits in a single session and the output is self-contained.

In a long-lived project, it becomes the dominant cost. Without a structured way to hand off, each session spends the first 15-30 minutes rediscovering what the last session already knew. If the rediscovery is incomplete — and it usually is — the new session either duplicates work ("let me analyze this problem from scratch") or contradicts previous decisions ("I notice this design has a flaw; let me redesign it") that the owner had already sign-off on.The symptoms compound:
- **Wasted time**: sessions repeatedly derive the same data, read the same files to form the same conclusions.
- **Contradictory work**: session N undoes a decision session N-1 made, because session N has no way to know the decision existed.
- **Decision erosion**: the rationale behind a non-obvious choice is in the head of the session that made it; when that session ends, the rationale evaporates.
- **Trust erosion**: the owner stops trusting the AI to "just continue" and has to re-brief every session.

The methodology in this template is a set of practices designed to push back against all four symptoms. None of the pieces are individually novel. The value is in how they fit together.

### Why existing habits aren't enough

Every experienced developer has habits for keeping state across work breaks: commit messages, TODO comments, PR descriptions, a notes file open in a scratch buffer. Those habits work when the state is small, the breaks are short, and the same developer is on both sides of the gap.

AI sessions break all three assumptions:

- **State is large.** A coordinator session has accumulated context about the codebase, the spec, the owner's preferences, mid-session decisions, open questions, and work-in-progress. A PR description doesn't capture enough of that.
- **Breaks are long or nondeterministic.** A session ends because of context limits, a platform restart, or simply the end of a conversation. The next session might be tomorrow or next month.
- **The "same developer" assumption fails.** The next session doesn't remember yesterday. It's a fresh AI instance. It knows only what it can read in files.

The methodology's practices are what existing habits become when those assumptions break. Specs replace the habit of "I'll remember this design in my head." Design decision logs replace "I'll mention this in the PR description." The handoff guide replaces "I'll leave a TODO and remember what it means." Each piece is the file-backed version of a habit that humans handle in their heads.

## 2. The coordinator/worker model

Two session types, with different responsibilities:

- **Coordinator sessions** talk to the owner, make decisions, manage project state, and hand out well-scoped work to worker sessions.
- **Worker sessions** execute a specific task defined in a detailed prompt file, report back with concrete outputs, and end.

Coordinator sessions are long-lived (within a single session) and broad in scope. They read the handoff guide, review worker outputs, update tracking files, and run the end-session protocol. They make judgment calls: "does this deliverable meet the spec?", "should we defer this to a follow-up?", "the owner needs to see these three alternatives before we pick one."

Worker sessions are narrow in scope. They receive a prompt file with everything they need to execute one task: files to read, data to consume, tasks to perform, outputs to produce, and completion criteria to check. The prompt file is the contract between the coordinator and the worker.

### A concrete example

Consider a project phase that needs three independent pieces of work: (1) a set of validation scripts, (2) a data export tool, and (3) a query-engine stub. In a coordinator-only model, all three get built sequentially in the same long session. The coordinator's context fills up: the session is carrying the handoff guide, the design spec, three separate implementations' context, three separate test runs' output, plus the owner conversation history. By the end, the session is compacted once or twice and the final work quality is noticeably worse than the first piece.

Split into worker sessions, each piece gets its own fresh context window. The coordinator writes three prompt files in about 30 minutes, the owner launches three parallel worker conversations, each worker runs in 1-2 hours, and the coordinator ingests all three outputs in a new session afterward. Total wall-clock time drops; quality consistency goes up.

### Why this separation matters

**Context budget.** A coordinator session carries a lot of context: the handoff guide, multiple tracking files, the conversation history with the owner. Giving a coordinator the additional context needed to execute a specific feature implementation (spec, design, existing code, related tests) often pushes the session over its context limit. A worker session starts fresh with only the context it needs.

**Quality.** A coordinator's attention is split across many concerns: state, decisions, the next N steps, the end-session protocol. A worker can focus on one task end-to-end. Worker output tends to be more consistent because the worker is never interrupted by "wait, let me also update the tracking file."

**Parallelism.** Multiple worker sessions can run in parallel if the tasks are independent. The coordinator queues the prompts, the owner runs them (either sequentially or across parallel conversations), and the coordinator ingests the outputs. A 6-hour coordinator-only sequence can collapse to 2 hours when the four parallelizable tasks in the middle run concurrently.

Parallelism requires planning: workers can run in parallel only when their tasks don't share state that's in flux. Two workers both updating `PROJECT_DELIVERABLES_INDEX.md` will collide. The pattern that works is workers produce output files, coordinators update tracking files. When that rule is respected, four workers can run simultaneously without stepping on each other.

**Auditability.** Worker prompts are files. They get archived. A year from now, "why does this script handle X that way?" has an answer: the prompt that produced it is in `OutputFiles/WorkerPrompts/Archive/`.

**Reproducibility.** Because the worker prompt is a file, the same task can be re-run if the first output is lost or rejected. Send the same prompt to a fresh worker session and you get equivalent output — plus the freedom to iterate on the prompt itself ("last time the output was missing X; the updated prompt makes X explicit").

See `docs/SESSION_MANAGEMENT.md` for the operational details of each session type.

## 3. Spec-driven development

Every non-trivial feature gets a spec before implementation. A spec has three files under `.kiro/specs/<feature>/`:

- **`requirements.md`** — user stories plus acceptance criteria in SHALL/WHEN/IF-THEN format. This is *what* the feature has to do.
- **`design.md`** — architecture, data models, interfaces, and a list of correctness properties the implementation has to preserve. This is *how* the feature is built.
- **`tasks.md`** — a checklist of implementation tasks with requirements traceability. This is *what still has to happen*.

Specs serve as a shared contract between the owner and the AI. The owner signs off on the requirements and design before any code is written. Implementation tasks can then be executed (often by worker sessions) against a stable target.

### Why specs matter with AI assistants

Without a spec, the AI's behavior is "interpret the owner's verbal request and produce code." The interpretation step is where quality varies session-to-session. One session reads the request generously and produces a well-architected implementation; another session reads it narrowly and produces a one-off script.

With a spec, the interpretation step happens once — when the spec is written and approved. After that, every implementation session works from the same target. This is how you get consistent output across sessions without having to re-brief each one.

Specs also survive compaction. The spec is a file; even if a session's conversation history gets compacted and loses fidelity, re-reading the spec restores the shared target. Without a spec, the lossy compacted summary of "what the owner wants" becomes the session's only record — and lossy summaries tend to drift.

### Correctness properties bridge specs and tests

The design doc's **Correctness Properties** section enumerates invariants the implementation must satisfy ("for any input with property P, the output has property Q"). These properties become property-based tests — pytest + Hypothesis tests that generate many inputs matching P and verify Q holds.

This gives you a round trip: spec says "X must always hold", tests enforce "X always holds on generated inputs", implementation changes that break X fail tests immediately. You don't have to remember to write tests for each invariant — the properties become the test file's section headers.

### What a spec catches that code review doesn't

Code review catches bugs in how you implemented the thing. A spec catches whether you should have implemented the thing. When a worker session is about to spend four hours building feature X, the spec is the last opportunity to ask "wait, does this feature actually achieve what we want?" If the spec's acceptance criteria don't match the owner's mental model, that mismatch surfaces before the implementation burns time. If the design doc's architecture has a hole, the hole surfaces before the implementation has to work around it.

Specs also give worker sessions a target they can verify against. Without a spec, the worker has to infer success criteria from the prompt and its own understanding. With a spec, the worker's completion criteria include "acceptance criteria AC-5.3 through AC-5.9 pass", and verification is a matter of running the relevant tests.

## 4. Design decision logging

Every non-trivial decision gets a **Steering Design Log (SDL)** entry. The log is append-only: new entries land below old ones, and old entries are never modified. When a decision is superseded, a new entry explicitly references and supersedes the old one.

The SDL format: Date, Change, Driver, Decision, Alternatives Considered, Observed Effect, Future Considerations. See `docs/DESIGN_DECISIONS_GUIDE.md` for the full format and examples.

### Why log decisions

Two reasons.

First, **human decisions evaporate without a trail**. When the owner says "use format A instead of format B," that decision lives in the conversation until the conversation ends. Six months later, when a new session asks "why are we using format A? format B looks simpler," nobody remembers that format B was already rejected. With an SDL entry, the rejection reason is one grep away.

Second, **decisions often have downstream consequences**. Picking format A might have been the right call under the constraints at decision time. Three months later, when the constraints change, someone asks "can we switch to format B now?" The SDL tells you what the original constraint was and whether it still applies. Without the log, you have to re-derive the whole decision.

The log becomes an auditable trail: for any design choice in the project, there's a file you can read that says when it was made, what drove it, what was rejected, and what actually happened afterward.

### What makes a useful log entry

The format is simple; the judgment about what to log is where the value lives. A noise entry says "changed X to Y" and nothing else. A useful entry captures four things: what constraint drove the choice, what alternatives were evaluated, what was picked and why, and what happened afterward.

The "what happened afterward" section is the most underrated piece. It's the feedback loop: a year into the project, you can walk through the SDL log and see which decisions paid off, which ones didn't, and why. Some decisions that looked clever at the time turn out to have had known limitations the original entry captured in "Observed Effect". That honest record is what makes the log trustworthy.

### The supersession pattern

Decisions get superseded. The log handles this without rewriting history: when SDL-020 replaces SDL-012, SDL-020 explicitly says "supersedes SDL-012" and explains why. SDL-012 stays in place, unchanged. If you need to find out why the project used to do X and now does Y, both entries are grep-able and the trail is visible. Overwriting SDL-012 in place would break the trail — future readers would see only the current decision, without knowing the project had been somewhere else.

See `docs/DESIGN_DECISIONS_GUIDE.md` for the format in depth and `examples/design-decision-example.md` for four illustrative entries.

## 5. Session handoff protocol

When a coordinator session ends, it runs an 8-gate protocol before declaring itself complete. The gates are, in brief:

1. Verify the work actually landed (tests pass, files saved, diagnostics clean).
2. Tracking-file update sweep (every tracking file gets checked).
3. Owner-reference files updated in parallel.
4. Handoff guide is useful for the next session, archived where appropriate.
5. Documentation gaps and workflow improvements captured.
6. Self-audit against four standard questions.
7. Version-control reminder (non-blocking).
8. Final confirmation in concrete language.

All eight must pass before the session is declared complete. See `templates/session-protocol/COORDINATOR_PROTOCOL.md` for the gate-by-gate reference and `templates/session-protocol/PROTOCOL_GUIDE.md` for the design rationale.

### Why gates beat guidelines

A guideline is advice: "remember to update the tracking files at end-of-session." It works right up until the session is under time pressure, or the owner is waiting, or the coordinator's attention is elsewhere. At that point, guidelines quietly degrade.

A gate is a concrete check with a pass/fail answer: "for each of these 13 files, has it been updated? If not, why not?" Gates are auditable — you can ask the coordinator to show its work on each gate. Guidelines you can't audit.

The protocol exists because after enough sessions where the owner asked "did you update X?" and the answer was "oh, I should have," it became clear that the answer wasn't "remind me better" — it was "make the check mandatory."

### Why the protocol has 8 gates and not 3

Early versions of the protocol had fewer gates and looked cleaner. Each expansion was driven by a specific failure pattern:

- Gate 1 (verify work landed) was added after multiple sessions where the coordinator said "all done" and the owner later discovered a file hadn't been saved or a test hadn't been run.
- Gate 2 (tracking-file sweep) was added after patterns of "one or two tracking files got missed" across different sessions.
- Gate 5 (documentation gaps) was added after noticing that lessons learned in one session were not being codified, so future sessions re-hit the same gaps.
- Gate 7 (VCS reminder) was added after a session of work stayed local-only and got lost when the machine restarted.

Each gate earned its place. Trimming the protocol back to 3-4 gates would drop catches for failure modes that actually happened. The 8-gate shape is dense but the right size for what it's catching.

See `templates/session-protocol/PROTOCOL_GUIDE.md` for the version history and evolution plan.

### Stable-ID schema for mid-session findings

Within a session, the coordinator often captures findings that aren't yet work items but need to survive to future sessions:

- **`DEC-NNN`** — a decision between enumerated alternatives.
- **`CONSTRAINT-NNN`** — a real-world limit discovered mid-work.
- **`Q-NNN`** — an open question awaiting owner or SME input.
- **`FOLLOWUP-NNN`** — known future work not yet a full work item.
- **`SDL-NNN`** — a formal design decision (lives in the design log).

IDs are globally unique, monotonically increasing, and never modified or deleted. When a DEC is superseded, a new DEC says "supersedes DEC-012." When a Q gets answered, the answer lands as a new entry ("Q-018 resolved; see design note X"), but Q-018 itself stays declared.

The point is grep-ability. Six months into the project, "what open questions do we have?" has a concrete answer: `grep -rn "^Q-" .`. Without stable IDs, the same question requires reading every log file and hoping the question was captured somewhere.

### Why the handoff guide is load-bearing

The handoff guide is the single file that a new coordinator session reads to understand project state. Everything else is supporting reference material; the handoff guide is the index to what matters right now.

Three properties make it useful:

- **Specific, not hand-wavy.** "Completed work on the validation scripts" is hand-wavy. "Completed 3 validation scripts (generate_enhanced_doc.py, track_metadata.py, metadata_validator.py), all CLIs verified, 2 known issues documented as FOLLOWUP-018 and FOLLOWUP-019" is specific. The next session can act on the specific version; the hand-wavy version needs follow-up questions to be actionable.
- **Current at end of session, not beginning.** The handoff guide is updated at end-of-session, not start-of-session. This is deliberate: start-of-session updates would be based on what you planned to do; end-of-session updates are based on what actually happened. The latter is always more accurate and more useful.
- **Lean.** Previous-session blocks that only reference completed work get archived out. The primary guide rarely exceeds 500 lines. Above that size, the next session spends its context budget reading history instead of doing work.

The handoff guide is updated by Gate 4 of the end-session protocol. Gate 4 also runs the archive pass. Skipping Gate 4 is the fastest way to let the guide degrade.

## 6. Three-tier knowledge architecture

When the project has a lot of reference content, not all of it belongs in the AI's always-loaded context. Always-loaded content consumes context budget on every message. Beyond a certain volume, adding more always-loaded content degrades rather than improves behavior — the AI's attention dilutes across too many files.

The methodology uses three tiers:

- **Tier 1 — Always-loaded**: content the AI always has in context. Reserved for the highest-frequency, highest-value material — things the AI uses on nearly every interaction. For a troubleshooting-agent project this was ~10 files, ~4000 lines total.
- **Tier 2 — On-demand**: content the AI can pull into context when the conversation signals it's relevant. Typically loaded via conditional steering (file-pattern match) or explicit request. Agent behavior pattern: "I have a deeper reference on [topic] — want me to pull that in?"
- **Tier 3 — Link only**: content too deep or niche to load at all. AI knows the reference exists and provides a URL or file path.

Classification is driven by real-time troubleshooting relevance (or whatever the per-interaction value criterion is for your project), not by topic importance. A document can be deeply important and still belong in Tier 3 if it's rarely needed during live interaction.

### Why this matters

Context budget is the scarcest resource an AI session has. Treating it as infinite ("just add the file to always-loaded") leads to the degradation pattern above: each additional file costs a little attention on every other file. The tier system makes the trade-off explicit: is this content valuable enough, *per interaction*, to justify spending that attention budget?

### Migrating between tiers

A piece of content is not locked to its initial tier. Observed usage shifts tiers over time:

- Tier 2 content that turns out to be useful on most interactions gets promoted to Tier 1.
- Tier 1 content that turns out to be rarely consulted gets demoted to Tier 2.
- Tier 2 content that never gets loaded in practice gets demoted to Tier 3.

Each re-tiering is an SDL entry: what changed, why, and what was observed afterward.

### A typical classification exercise

A new reference doc is being considered for the agent's context. The classification question is "which tier?". The three-tier model makes the question concrete:

1. **Does the agent use this on most interactions?** If yes — Tier 1. If no — skip to question 2.
2. **Does the agent need this often enough that loading it on-demand via conditional steering is worth the latency cost?** If yes — Tier 2. If no — skip to question 3.
3. **Is the content valuable for the cases where the agent does need it?** If yes — Tier 3 (link with summary). If no — don't include.

Answering requires real data: observe the agent working without the new content, measure how often the content would have helped, and decide. Classification without data tends to promote content to Tier 1 because "it seems important" — and Tier 1 is the only tier where context-budget cost compounds across all other interactions.

## 7. Property-based testing

Tests matter more than usual in AI-assisted projects, because the AI can introduce regressions more easily than a human. One session makes a "small" change; another session trusts the change is small and doesn't re-verify; a third session finds a bug that's been silently present for weeks.

The methodology uses property-based testing (pytest + Hypothesis) alongside conventional unit tests. Properties are invariants the implementation must preserve — "round-tripping preserves content", "confidence bands are exclusive", "sort order is deterministic". Hypothesis generates hundreds of inputs matching each property's preconditions and verifies the invariant holds.

### Why property-based tests fit AI-assisted projects

Unit tests verify specific examples the author thought of. Property-based tests verify the invariant across many generated examples. When the AI makes a change to a data pipeline, unit tests cover the cases the AI thought to add; property tests catch the cases the AI didn't think to add.

In practice, property tests have caught:

- Off-by-one errors in sort algorithms.
- Inconsistent behavior between first-pass and round-tripped inputs.
- Confidence-band overlap that only manifests on specific input distributions.
- Parser behavior on inputs with mixed whitespace.
- Tie-breaking regressions where two records with equal scores ended up in a different order than the previous implementation produced.

These are bugs the author didn't write tests for because they didn't think of them. Hypothesis found them by generating the uncomfortable inputs automatically.

### Why property tests reward spec-driven development

Property tests live next to the spec's correctness properties. When you add a new feature, you add a new correctness property to the design doc, which becomes a new property test. The spec drives the test, the test enforces the spec.

Projects without specs don't usually write property tests, because there's no systematic source for the properties — the author has to invent them ad hoc. Once a project has specs, property tests become the easy default because the properties are already enumerated.

### Practical setup

- `tests/conftest.py` defines Hypothesis strategies for the project's data types.
- Each correctness property from the design doc becomes one or more test functions decorated with `@given(...)`.
- Test run time is typically a few seconds; property tests are fast enough to run on every commit.

### What property tests don't do

Property tests catch invariant violations; they don't catch requirement gaps. If the design doc's correctness properties are themselves incomplete, property tests won't surface the gap — they'll cheerfully pass on all generated inputs and miss the case the spec didn't anticipate.

The mitigation is in the spec review: when the design doc is written, the correctness-properties section deserves particular scrutiny. Walk through each known edge case and ask "is this invariant captured?" If an edge case isn't covered by any property, either the property needs broadening or a new one needs adding. Property tests are only as good as the properties they enforce.

## 8. How the pieces fit together

The components interconnect:

```
Owner decision
      |
      v
  Spec (requirements + design + tasks)
      |
      +--> Design decisions logged (SDL-NNN)
      |
      +--> Correctness properties defined
      |
      v
  Implementation
      |
      +--> Worker sessions (one task per prompt)
      |
      +--> Property-based tests enforce correctness
      |
      v
  Session ends
      |
      +--> End-session protocol (8 gates)
      |
      +--> Handoff guide updated
      |
      +--> Stable IDs (DEC/CONSTRAINT/Q/FOLLOWUP) declared
      |
      v
  Next session
      |
      +--> Reads handoff guide + design log + deliverables index
      |
      +--> Resumes work with full context
```

Each arrow is a place where state has to survive a session boundary. Each component of the methodology exists to make one of those arrows reliable.

**Decision arrow** (owner decision → spec → implementation): specs are the durable form of owner decisions.

**Rationale arrow** (design → future sessions): the design decision log preserves *why* a design looks the way it does.

**Task arrow** (coordinator → worker): the worker prompt template captures everything a worker needs to execute independently.

**Correctness arrow** (implementation → tests → future changes): property tests catch regressions the AI wouldn't think to test for.

**State arrow** (session N → session N+1): the handoff guide plus the end-session protocol keep enough state in files to let a fresh session resume.

**Finding arrow** (mid-session findings → later work): the stable-ID schema keeps decisions, questions, constraints, and follow-ups from disappearing when a session ends.

Skip any one of these and the chain breaks at that point. The methodology isn't useful piece-by-piece — the value comes from the full loop being reliable.

### A worked scenario

Consider a day in the life of a real project using this methodology:

**Monday morning.** Owner opens a Kiro conversation: "Load `#project-workflow`. Read the boot files and summarize." The coordinator reads `START_HERE.md`, `CONVERSATION_HANDOFF_GUIDE.md`, and `PROJECT_DELIVERABLES_INDEX.md`. It summarizes: "Last session completed Phase 3 validation scripts, 3 known follow-ups (FOLLOWUP-018, 019, and Q-032 awaiting your input). Next is Phase 4 export tool. OK to proceed?"

**Midday.** Phase 4 turns out to be well-scoped. The coordinator drafts a worker prompt using `templates/WORKER_PROMPT.template.md`, runs the 4-step pre-flight to confirm no existing data will be re-derived, and saves the prompt at `OutputFiles/WorkerPrompts/ED-P4-export-tool.md`. The owner opens a second Kiro conversation in a new window and pastes the prompt.

**Afternoon.** The worker session reports back: 3 files created, 2 test suites passing, one open question about sample-data row counts. The owner pastes the worker's report into the coordinator conversation. The coordinator runs independent verification — reads the files, runs the tests, checks row counts. The verification matches the worker's report; the open question is answered by the owner.

**End of day.** The coordinator runs the end-session protocol. Gate 1: verify work landed — passes. Gate 2: tracking-file sweep — `PROJECT_DELIVERABLES_INDEX.md` gets Phase 4 marked complete, `Project_Logs/ED-T007_Log.md` gets a new activity row, `CHANGELOG.md` gets an entry under the current version. Gate 3: owner-reference files — all clear. Gate 4: handoff guide updated with the day's work, one stable ID declared (DEC-045 for the sample-data row-count decision), no archive sweep needed. Gate 5: one lesson learned — the pre-flight caught a would-have-been-re-derived dataset, which is already codified. Gate 6: self-audit passes. Gate 7: git status reminder. Gate 8: concrete confirmation: "Phase 4 complete: 3 files, 15/15 tests pass, 1 stable ID declared. Ready to end session."

**Tuesday morning.** A fresh Kiro conversation starts. The new coordinator reads the handoff guide, sees Monday's work captured with enough detail to pick up from, and proceeds to Phase 5. Monday's context is gone from conversation memory but preserved in files.

Every arrow in the diagram above happens at least once in that scenario. Miss any one of them and Tuesday morning's session starts from a weaker position.

## 9. Where to go next

For setup: see `docs/QUICK_START.md`.

For the mechanics of running sessions: `docs/SESSION_MANAGEMENT.md`.

For the SDL format: `docs/DESIGN_DECISIONS_GUIDE.md` and `examples/design-decision-example.md`.

For worker prompts: `docs/WORKER_SESSIONS_GUIDE.md` and `examples/worker-prompt-example.md`.

For the end-session protocol: `templates/session-protocol/COORDINATOR_PROTOCOL.md` (the gate-by-gate reference) and `templates/session-protocol/PROTOCOL_GUIDE.md` (the design rationale).

For the steering file that encodes the operational rules: `.kiro/steering/project-workflow.md`.

All of these are templates — they generalize cleanly across project types, but expect to customize placeholders and trim sections that don't fit your project.

## 10. What this methodology doesn't solve

Honesty about limitations matters. A few things the methodology doesn't solve, either by design or because the problem is out of scope:

- **Model quality.** The methodology helps you coordinate sessions and preserve state; it doesn't make the AI model better at the actual work. If the underlying model struggles with a language, framework, or domain, that struggle persists.
- **Owner attention.** Coordinator sessions still need owner input for design decisions. The methodology reduces the number of times the owner is re-briefing the AI, but it doesn't remove the owner from the loop. For owner-free automation, you need different tools than this template.
- **Cross-project knowledge.** Everything in this template lives inside one project. Lessons learned in project A don't automatically propagate to project B. The methodology could be adapted to share content across projects, but that adaptation is out of scope here.
- **Very short tasks.** If your task fits in one session and never needs to resume, the methodology's state-preservation practices are overhead. Use only the parts that are useful for short work — probably just the worker prompt template.
- **Non-Kiro platforms.** The hooks and steering mechanism are Kiro-specific. The methodology (session model, handoff protocol, design log, specs, property tests) transfers to other AI coding platforms; the Kiro-specific pieces don't.

None of these are deal-breakers. They're just the boundaries of what the methodology is for.

## 11. How this compares to other approaches

A few approaches adjacent to this one, and how they compare:

**Pure conversational AI work** (no templates, no protocol). Works well for one-off tasks but degrades fast on long-lived projects. The failure modes this methodology prevents — rediscovery, contradiction, decision erosion — show up quickly without a structured handoff mechanism. The break-even point is usually around a week of sustained work on the same project.

**Agile or Scrum artifacts** (backlog, sprint board, standups). Covers similar ground for humans: keeping state across days, handing off between people, making decisions visible. The methodology here is related but scoped to the specific constraints of AI assistants: the "handoff" is between AI sessions, not humans; the "state" is in files the AI reads, not meeting notes; the "standup" doesn't happen — a fresh session boots from the handoff guide instead.

**Prompt engineering libraries** (reusable prompt templates, prompt version control). Solves a piece of this problem — reusable prompts — but not the state-across-sessions piece. You can use a prompt engineering library alongside this methodology; the worker prompt template would live in that library, the handoff guide and the design log would not.

**Agentic workflow orchestrators** (tools that run multi-step AI workflows automatically). Different problem space. Those tools are for "run this sequence of AI steps end-to-end"; this methodology is for "the owner and the AI work together across many sessions, with humans making decisions at key points". The two can coexist: a worker session might use an agentic orchestrator internally, and the coordinator still manages handoff, decision logging, and tracking files.

**Wiki or knowledge-base approaches** (Confluence, Notion). Similar in spirit — capture decisions and state in durable artifacts. Differ in that this methodology keeps artifacts in the same repo as the code, under the same version control, so the AI can read them alongside the code. Wiki approaches tend to drift from the codebase because the two are on different systems.

None of these are wrong. Each is aimed at a slightly different problem. Pick based on what's actually breaking for your team — if state loss between AI sessions is the main pain, this methodology addresses it directly.

## 12. A few closing notes on adopting this

**Start minimal.** The full set of templates, hooks, and docs is a lot. For a new project, you can get meaningful value from just three files: the steering file (`project-workflow.md`), a handoff guide, and a design decision log. Add the rest as the project needs it.

**Don't follow the template verbatim.** Every project has its own shape. The handoff-guide block structure, the deliverable-type taxonomy, the set of tracking files, the end-session gates — all of these are starting points. If your project doesn't need Gate 3 (owner-reference files) because all your docs live flat at the root, drop Gate 3. If your project uses different stable-ID prefixes than DEC/CONSTRAINT/Q/FOLLOWUP, use yours.

**Be patient with the learning curve.** The first few sessions using the methodology feel slower than ad-hoc work. You're writing down things you'd normally keep in your head. The payoff comes two or three sessions later, when a new coordinator boots from the handoff guide and is productive in five minutes instead of twenty.

**Iterate on the practices themselves.** Every gate in the end-session protocol came from a specific failure pattern. Your project will have its own failure patterns. When the same mistake happens twice, codify the prevention — add a gate, update the pre-flight checklist, amend the worker prompt template. The methodology is meant to evolve.
