# Session Management

How coordinator and worker sessions work in this methodology, when to use each, and how to keep them productive.

**Audience**: Anyone running sessions against this template. This doc covers the operational mechanics. For the rationale behind the coordinator/worker split, see `docs/METHODOLOGY.md` section 2.

---

## Two types of sessions

**Coordinator sessions** manage the project. They talk to you, make decisions, review worker outputs, update tracking files, and run the end-session protocol. A coordinator session tends to be long-lived (within a single conversation), broad in scope, and high-context: it carries the handoff guide, the deliverables index, the design log, and whatever feature-specific context the current work requires.

**Worker sessions** execute one task from a detailed prompt file. They receive everything they need up front, produce the specified outputs, report back with concrete numbers, and end. A worker session is short-lived, narrow in scope, and low-context: it carries only the files the prompt told it to read.

Both are AI sessions. The difference is in how you use them, not in what they are. The same underlying model runs either kind.

## When to use each

The decision tree:

**Is the task well-scoped with clear inputs and outputs?** → Worker.

A well-scoped task has:
- A list of files to read and a list of files to produce.
- Input data (specs, reference docs, existing code) that fits in the worker's context budget.
- Pass/fail completion criteria the worker can verify itself.
- No need for owner judgment calls mid-task.

Examples:
- "Create three Python scripts that parse X and emit Y. Here's the spec, here's the reference implementation, here are the completion criteria."
- "Generate 50 documentation files following the template at `<path>`, using data from `<path>`."
- "Run the property test suite, report pass/fail counts."

**Is the task exploratory, multi-step, or requires owner decisions?** → Coordinator.

A coordinator task has one or more of:
- Open questions that need owner input.
- Multiple viable approaches; picking one requires judgment.
- Cross-cutting concerns: updating tracking files, coordinating with other work items, checking dependencies.
- Need to audit work someone (or another session) already did.

Examples:
- "Evaluate three candidate designs for the caching layer and make a recommendation."
- "Review the worker output from task T3 and decide whether to accept, reject, or request changes."
- "Run the end-session protocol — confirm all tracking files are updated and the handoff guide is current."

**When in doubt**: start with a coordinator session. Worker sessions are a performance optimization. If you're not sure a task is well-scoped enough, a coordinator session can do the work and — if you notice the work is becoming mechanical — spin off a worker prompt partway through.

### Context budget as a shared resource

A concept worth internalizing: both session types share one resource — the per-session context budget. Every file read, every message, every tool result consumes budget. When budget runs out, the session's retrieval quality degrades.

Coordinator sessions spend budget on project state (handoff guide, deliverables index, design log, owner conversation). Worker sessions spend budget on task context (pre-flight files, task-specific data, implementation). If a worker session also had to carry project state, it would run out of budget before finishing the task. If a coordinator session also had to carry every worker's full context, it would run out of budget after reviewing two worker outputs.

The split is what keeps both budgets manageable. When you're deciding whether a task should go to a worker, ask: does this task need the project state a coordinator carries? If yes, coordinator. If no, worker — and the task will get a clean budget for its specific work.

## Coordinator session lifecycle

A coordinator session has four phases:

**Boot**: read the handoff guide, the deliverables index, and the design log. State your understanding of current state. Verify the understanding matches the owner's expectations before starting work.

**Work**: execute the current task. This might be making a design decision, reviewing worker output, writing a spec, updating a tracking file, or drafting a new worker prompt.

**Checkpoint**: run the end-session protocol. The protocol has 8 gates; each is a concrete check. See `templates/session-protocol/COORDINATOR_PROTOCOL.md` for the full reference. In brief:
1. Verify the work actually landed.
2. Sweep the tracking files.
3. Update owner-reference files in parallel.
4. Make sure the handoff guide is useful for the next session.
5. Capture documentation gaps and workflow improvements.
6. Self-audit against four standard questions.
7. Remind about uncommitted git state (non-blocking).
8. Confirm session complete with concrete language.

**Handoff**: the next session reads the handoff guide you just updated and boots from there.

### Boot sequence in detail

The steering file specifies a mandatory boot sequence. The coordinator reads these files before doing any work:

1. `{START_HERE}` — project overview and file index.
2. `{HANDOFF_GUIDE}` — what was just completed, what's next.
3. `{DELIVERABLES_INDEX}` — current state of every work item.
4. `{OWNER_INDEX}` if the project has one — master inventory of owner-facing reference files.

After reading, the coordinator states its understanding back to the owner. This is a sanity check: if the understanding is wrong, fix it before starting work, not after.

In practice, the owner opens the conversation with something like: "Load #project-workflow, then read the boot files and summarize. Once you've confirmed state, [task]." This gives the coordinator unambiguous instructions and catches misunderstandings early.

## Worker session lifecycle

A worker session has five phases:

**Read the prompt**: the worker prompt file is the primary input. It contains everything the worker needs — files to read, data available, tasks to execute, outputs expected, completion criteria.

**Pre-flight**: read the files listed in the prompt's "Files to Read FIRST" section before starting any task. Do not skip this. Many worker failures trace back to "started the task without reading the pre-flight files, re-derived something that already existed, produced output inconsistent with conventions elsewhere in the project."

**Execute**: work through the tasks in order. Most worker prompts have 2-5 tasks, each with numbered sub-steps. The prompt should tell the worker what file to produce at each step and how to verify correctness.

**Verify**: run the completion criteria checks. Run the test suite if one exists. Grep for any sanitization rules the prompt specified. Count output files. Record concrete numbers.

**Report back**: the worker's final message is a report: which files were created/modified, test pass counts, quantified results, any unresolved items, suggested next actions for the coordinator.

### Reading the worker prompt carefully

Worker prompts follow a consistent structure (see `docs/WORKER_SESSIONS_GUIDE.md` and `examples/worker-prompt-example.md`):

- Header with work item ID, goal, scope.
- "Files to Read FIRST" (pre-flight).
- "Existing Data Available (do NOT re-derive)".
- Tasks with detailed steps.
- Output files table.
- Completion criteria.
- "What NOT to do".
- "When done, report back with".

A good worker session reads every section before starting task 1. Reading as-you-go is a common failure mode: the worker finishes task 2 before realizing task 3 says "undo task 2's default behavior in case X."

## Context window management

AI sessions have finite context. Every file read, every message in the conversation history, every long command output consumes budget. When budget runs out, sessions degrade: the model starts forgetting earlier parts of the conversation, retrieval becomes less reliable, tool calls sometimes truncate.

Three practices help:

**Keep always-loaded content lean.** The steering file and whatever it loads get carried on every message. Keep always-loaded content to what's genuinely needed on most interactions. See `docs/METHODOLOGY.md` section 6 on three-tier knowledge architecture.

**Checkpoint before context pressure.** When a coordinator session has accumulated a lot of conversation history or read a lot of files, run the end-session protocol and start a fresh session. The fresh session reads the updated handoff guide and picks up with a clean context window. Checkpointing early is cheap; recovering from a degraded session is not.

**Avoid loading unnecessary context.** If a task doesn't need the codebase-wide context a coordinator session carries, spin off a worker session with a tight pre-flight list. Worker sessions start with a clean context budget.

### How compaction works

Some AI platforms automatically compact session history when context runs low. Compaction replaces verbatim history with a summary. This works but costs fidelity: specific quotes, exact file paths, and numeric details can get lost.

If your platform compacts automatically, plan for it:
- Don't assume a post-compaction session remembers specific details from early in the conversation. Store those details in files the session can re-read.
- After compaction, the coordinator should re-check its understanding of current state by reading the handoff guide (which is a file, and therefore survives compaction).
- Long coordinator sessions that span compactions benefit from checkpointing mid-way. A fresh session's context is always higher-fidelity than a compacted session's.

## Parallel sessions

Multiple worker sessions can run in parallel if their tasks are independent. Typical pattern:

1. Coordinator identifies three tasks that can run in parallel: T3 (validation scripts), T4 (export tool), T6 (LLM generation stub). Each is independent — no task reads a file another task is writing.
2. Coordinator drafts three worker prompts.
3. Owner runs each prompt in a separate Kiro conversation (or separate terminal, or separate machine).
4. Workers finish at different times; each reports back.
5. Coordinator ingests all three outputs. Runs verification on each. Updates tracking files to reflect all three completed.

**Dependency management.** Before launching parallel workers, verify independence:
- Each worker's inputs exist when it launches (no worker is waiting on another's output).
- Each worker's outputs live in different directories or files (no write-collision).
- No two workers depend on the same state that's in flux (e.g., a tracking file the coordinator is updating).

If dependencies exist, run sequentially instead. Debugging a parallel-worker collision is always more expensive than the time saved by parallelism.

**Conflict avoidance.** If two workers both update, say, `PROJECT_DELIVERABLES_INDEX.md`, their edits will collide. The rule: workers produce output files; coordinators update tracking files. A worker's completion report tells the coordinator what changed, and the coordinator updates the tracking file once.

## Handling session failures

Things go wrong. A worker gets stuck, runs out of context, produces incorrect output, or interprets the prompt differently than intended. How to recover depends on the failure mode.

**Worker session stuck on a step.** Rare but possible. Usually means the prompt was ambiguous or missing a pre-flight file. The worker should say so: "I cannot complete step 3 because file X referenced in the prompt does not exist." The coordinator's job is to answer the question ("X was renamed to Y last week — use Y") or update the prompt and relaunch.

**Worker session ran out of context.** The worker got close to its context limit and produced truncated or incomplete output. The fix is to split the prompt: "the prompt was too big for one session; split into two smaller prompts." Common cause: a prompt that asks the worker to read 15+ files in pre-flight. Trim to 5-10 critical files.

**Worker produced incorrect output.** The coordinator's verification caught a problem — files don't match the spec, test count doesn't match the claim, sanitization failed. The coordinator has three options:
1. Fix the worker's output directly (if the fix is small and the worker got 90% right).
2. Send the worker a follow-up: "your output has issue X, please fix and report back."
3. Relaunch the worker with a corrected prompt (if the original prompt caused the issue).

**Ask for help.** When a coordinator or worker can't make progress, the right move is usually to pause and ask the owner. The pattern is "explain what you tried, what went wrong, and what you'd like to do next." This beats "keep trying variants until something works," which burns time and context.

**After any session failure: update the pre-flight or steering file.** Gate 5 of the end-session protocol is for exactly this. If a failure mode is likely to recur, codify the prevention so future sessions don't repeat it.

## Anti-patterns

Patterns that look reasonable in the moment but cause problems downstream:

**Too-broad worker prompts.** A prompt that says "implement the feature" without specifying files to produce, data to consume, or completion criteria. The worker fills in the gaps with guesses, most of which are wrong. Keep worker prompts specific. See `docs/WORKER_SESSIONS_GUIDE.md` for the structure.

**Skipping pre-flight.** Starting task 1 without reading the pre-flight files. Leads to duplicating existing work, using outdated conventions, or producing output inconsistent with the rest of the project.

**Trusting worker self-reports without verification.** The worker says "all tests pass" — the coordinator updates tracking files accordingly. An hour later, the coordinator runs the tests and finds 3 failures. The self-report was wrong. Gate 1 of the end-session protocol exists specifically for this: verify claims before acting on them.

**Letting the handoff guide go stale.** The coordinator finishes work but skips the handoff guide update. The next session boots with outdated state, repeats work, or makes decisions inconsistent with what was already decided. Gate 2 of the end-session protocol catches this — but only if you actually run Gate 2.

**Running parallel workers without verifying independence.** Two workers start, both need to update the same tracking file, one's edits overwrite the other's. The fix is always to keep tracking-file updates in the coordinator (Gate 2) and give workers output files instead.

**Doing coordinator work in worker sessions.** "While you're implementing the feature, also update the deliverables index and the design log." This sounds efficient but couples the worker's output to the coordinator's state. If the worker's output gets rejected, the tracking files need to be reverted. Keep state changes in the coordinator.

**Skipping the end-session protocol on "short" sessions.** "I just added one entry to the design log; no need to run the full protocol." Short sessions are where drift accumulates. The protocol takes 5 minutes; running it every session is cheaper than debugging inconsistent state later.

**Treating session memory as reliable.** The coordinator says "I remember updating X earlier in the session." Don't trust memory; verify via `grepSearch` or `readFile`. This is why Gate 1 requires reading updated files back rather than relying on "I remember writing that."

## Two patterns that are worth practicing

**Verify independently.** After any worker session, before accepting the output: run the tests yourself, count the files yourself, grep for the sanitization rules yourself. Worker self-reports are often right, but "often" isn't "always", and verification is cheap.

**Checkpoint proactively.** When the current session has produced 5+ file edits or the context feels heavy, don't wait for the end of the task — pause, run Gate 1-6, update the handoff guide, and start a fresh session. You pay a small setup cost on the new session; you avoid the larger cost of a degraded session later.
