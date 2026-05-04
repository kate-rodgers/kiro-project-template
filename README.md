# Kiro Project Template

A reusable project management framework for AI-agent-assisted development in Kiro IDE.

---

## The problem

AI coding assistants have no memory between sessions. Every new conversation starts from zero — no knowledge of yesterday's decisions, no memory of why a file looks the way it does, no awareness of a half-finished refactor. In short tasks this doesn't matter. In long-lived projects, it becomes the dominant cost: sessions rediscover work already done, forget decisions already made, or contradict each other because nobody captured the trail.

This template is a set of practices that push back against that. It's not a framework or a library — it's a directory layout, a handful of templates, and a steering file that together give you:

- A **coordinator/worker session model** that separates state management from task execution, so a worker session can focus on one well-scoped task while a coordinator session manages the project's bigger picture.
- A **handoff guide + end-session protocol** that ensures no session ends with state stuck in conversation history — it always lands in files the next session can read.
- A **design decision log** so that the "why" behind non-obvious choices doesn't evaporate when a session ends.
- **Worker prompt templates** that make it easy to spin off independent, well-scoped tasks without re-explaining the project.
- **Spec templates** (requirements, design, tasks) for spec-driven development, with a correctness-properties section that bridges specs and tests.
- **Kiro-specific hooks** for session logging and file-read tracking that help you measure how the agent is behaving without capturing sensitive content.

## What this template provides

| Area | Files |
|---|---|
| Documentation guides | `docs/METHODOLOGY.md`, `docs/QUICK_START.md`, `docs/SESSION_MANAGEMENT.md`, `docs/DESIGN_DECISIONS_GUIDE.md`, `docs/WORKER_SESSIONS_GUIDE.md`, `docs/EXAMPLES.md` |
| Templates (placeholder-filled) | `templates/CONVERSATION_HANDOFF_GUIDE.template.md`, `templates/PROJECT_DELIVERABLES_INDEX.template.md`, `templates/DESIGN_DECISION_LOG.template.md`, `templates/ITERATION_LOG.template.md`, `templates/WORKER_PROMPT.template.md` |
| Spec templates | `templates/spec/requirements.template.md`, `templates/spec/design.template.md`, `templates/spec/tasks.template.md` |
| Session protocol | `templates/session-protocol/COORDINATOR_PROTOCOL.md`, `templates/session-protocol/PROTOCOL_GUIDE.md` |
| Steering file | `.kiro/steering/project-workflow.md` |
| Hooks | `.kiro/hooks/session-logger.json`, `.kiro/hooks/file-read-tracker.json` |
| Sanitized examples | `examples/handoff-guide-example.md`, `examples/design-decision-example.md`, `examples/worker-prompt-example.md`, `examples/deliverables-index-example.md` |

## Quick start

Three steps to get a new project running on this methodology:

1. Clone this template, rename the root directory, and reinitialize git.
2. Fill in placeholders in `.kiro/steering/project-workflow.md`, `CONVERSATION_HANDOFF_GUIDE.md`, `PROJECT_DELIVERABLES_INDEX.md`, and `DESIGN_DECISIONS.md`. Each placeholder has an inline comment explaining what goes there.
3. Open a new Kiro conversation, type `#project-workflow` to load the steering file, ask Kiro to read the boot files and summarize, then start your first task.

See [docs/QUICK_START.md](docs/QUICK_START.md) for the full 5-step setup with common issues and fixes.

## Methodology overview

The full methodology is described in [docs/METHODOLOGY.md](docs/METHODOLOGY.md). In brief, it rests on seven connected practices:

- **Coordinator/worker sessions** — coordinators make decisions and manage state; workers execute well-scoped tasks from detailed prompts. Keeps context budgets focused and makes parallel work possible.
- **Spec-driven development** — every non-trivial feature gets a requirements + design + tasks spec before implementation.
- **Design decision logging** — every non-trivial decision gets an SDL entry (Date / Change / Driver / Decision / Alternatives Considered / Observed Effect / Future Considerations). Append-only; never modified.
- **8-gate session end protocol** — the coordinator runs 8 concrete checks before declaring a session complete. Catches missed tracking-file updates, missing verifications, and documentation gaps.
- **Stable-ID schema** — mid-session findings get stable IDs (DEC / CONSTRAINT / Q / FOLLOWUP / SDL) that survive session boundaries. Grep-able; never reused.
- **Three-tier knowledge architecture** — reference content classified by per-interaction relevance (always-loaded / on-demand / link-only). Keeps always-loaded context lean.
- **Property-based testing** — correctness properties from the design doc become pytest + Hypothesis tests that catch regressions the author wouldn't think to test for.

Each practice has a separate doc in `docs/`. The methodology document shows how they connect.

## File inventory

Top-level layout after cloning:

```
kiro-project-template/
├── README.md                         # This file
├── .gitignore
├── .kiro/
│   ├── hooks/
│   │   ├── session-logger.json       # agentStop hook for de-identified session metadata
│   │   └── file-read-tracker.json    # postToolUse hook for file-read counts
│   └── steering/
│       └── project-workflow.md       # Operational protocol (manual inclusion)
├── docs/
│   ├── METHODOLOGY.md                # Why behind the methodology, end-to-end
│   ├── QUICK_START.md                # 5-minute setup guide
│   ├── SESSION_MANAGEMENT.md         # Coordinator/worker lifecycle, context, parallelism
│   ├── DESIGN_DECISIONS_GUIDE.md     # When and how to write SDL entries
│   ├── WORKER_SESSIONS_GUIDE.md      # How to write effective worker prompts
│   └── EXAMPLES.md                   # Index of example files
├── examples/
│   ├── handoff-guide-example.md      # Filled-in session block
│   ├── design-decision-example.md    # 4 sanitized SDL entries
│   ├── worker-prompt-example.md      # Full worker prompt walkthrough
│   └── deliverables-index-example.md # Filled-in deliverables index
└── templates/
    ├── CONVERSATION_HANDOFF_GUIDE.template.md
    ├── DESIGN_DECISION_LOG.template.md
    ├── ITERATION_LOG.template.md
    ├── PROJECT_DELIVERABLES_INDEX.template.md
    ├── WORKER_PROMPT.template.md
    ├── session-protocol/
    │   ├── COORDINATOR_PROTOCOL.md   # Standalone gate-by-gate reference
    │   └── PROTOCOL_GUIDE.md         # Design rationale for the protocol
    └── spec/
        ├── requirements.template.md
        ├── design.template.md
        └── tasks.template.md
```

Every file under `templates/` is a placeholder-filled version intended to be copied to its real location and customized. Every file under `docs/` and `examples/` is educational content you read to understand the methodology.

## What a session feels like

To make the methodology concrete: a typical Monday-morning session using this template looks like this.

You open a fresh Kiro conversation and paste "Load `#project-workflow`. Read the boot files and summarize." Kiro reads `README.md`, `CONVERSATION_HANDOFF_GUIDE.md`, and `PROJECT_DELIVERABLES_INDEX.md` and reports back: "Last session completed Phase 3 validation scripts, 3 open follow-ups (FOLLOWUP-018, FOLLOWUP-019, and Q-032 awaiting your input). Next up is Phase 4. OK to proceed?" You confirm, or correct the summary, before any real work starts.

Mid-session, Phase 4 turns out to be well-scoped. The coordinator drafts a worker prompt using `templates/WORKER_PROMPT.template.md`, runs the 4-step pre-flight checklist to confirm no existing data will be re-derived, and saves the prompt under `OutputFiles/WorkerPrompts/`. You open a second Kiro conversation and paste the prompt. The worker runs in parallel while the coordinator handles other work.

End of day: you say "run the end-session protocol." The coordinator walks the 8 gates — verifies files landed, sweeps tracking files, updates the handoff guide with the day's work and any stable IDs, flags anything that warrants a git push. It closes with a concrete summary: "Phase 4 complete: 3 files, 15/15 tests pass, 1 SDL entry logged, ready to end session." Tomorrow's session boots from the updated handoff guide with full context.

No magic. Just files that capture what a human notebook would capture, in formats a fresh AI session can read.

## When NOT to use this template

This methodology has overhead. A few situations where that overhead isn't worth it:

- **Single-session tasks.** If the work fits in one conversation and doesn't need to resume, the state-preservation machinery is pure cost. Write the thing and move on.
- **Exploratory prototyping.** While you're still figuring out what the project even is, a handoff guide and decision log slow you down. Adopt the template once the shape stabilizes.
- **Teams with existing workflow tooling.** If you already have a well-functioning combination of Jira + ADRs + team docs + code review that your humans and AI sessions actually use, adopting this template's overlapping pieces will cause friction. Cherry-pick what's missing (most commonly: the worker-prompt template and the handoff guide) rather than adopting the whole set.
- **Non-AI-assisted work.** The methodology solves a specific problem — state loss between ephemeral AI sessions. If your project is entirely human, conventional project-management tooling covers the same ground with less ceremony.
- **Very short projects (days, not weeks).** The payoff from structured handoff comes around the third or fourth session. A project that completes in 1-2 sessions will never see the payoff curve turn positive.

The break-even point for the full methodology is roughly one week of sustained AI-assisted work on the same project. Below that, use individual pieces (worker prompt template, design log) rather than the whole template.

## Origin

This methodology was developed over several months of managing a knowledge-engineering project with an AI coding assistant in Kiro IDE. The source project had 120+ steering files, 650+ reference documents, and 50+ tracked work items, most of the work done in conversation with the AI.

The patterns here were not designed up front. They were extracted from what actually worked: the handoff-guide structure evolved after too many sessions started with the coordinator and owner re-deriving state; the 8-gate end protocol was codified after the same four follow-up questions got asked across five consecutive sessions; the worker prompt template was refined after the first three worker sessions produced output that had to be reworked because the prompts left too much implicit.

What survived the extract-and-sanitize pass is what's in this template. The domain-specific content (the source project was about database troubleshooting knowledge) has been stripped. The structural patterns remain.

Use what helps. Trim what doesn't fit. The methodology is meant to be adapted, not followed verbatim.

## License

MIT. See `LICENSE`.
