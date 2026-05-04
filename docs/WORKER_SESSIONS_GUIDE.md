# Worker Sessions Guide

How to write effective worker session prompts. The prompt file is the contract between the coordinator and the worker — its quality determines whether the worker succeeds.

**Audience**: Coordinators drafting worker prompts. For background on when to use worker sessions at all, see `docs/SESSION_MANAGEMENT.md`.

---

## Why worker prompts matter

A worker session has no context outside the prompt. It doesn't know what the project is, what the coordinator decided last week, or which conventions the codebase follows. Everything it needs to do the task successfully has to be in the prompt file.

This is by design. It's what makes worker sessions independent of the coordinator's long conversation history and ingestion-heavy context. But it means that any detail the prompt leaves out is a detail the worker will either guess at (often wrong) or ask about (slow).

Good worker prompts take longer to write than you'd expect. A 20-minute prompt-writing session can save hours of review, rework, and relaunch cycles. The coordinator should treat prompt writing as the critical path, not an afterthought.

## The pre-flight checklist

Before writing any worker prompt, complete this 4-step checklist. The purpose is to catch prompts that would send the worker to re-derive existing data or to duplicate prior work.

### Step 1: Identify related previous work

Search for existing artifacts that relate to the task:

- Check the deliverables index for related work items (any ID prefix used by the project).
- Check the project's output directories for existing data files, reports, or intermediate artifacts.
- Check the project's script directories for existing scripts that do similar work.
- Check the project logs for activity descriptions that document how previous work was done.

### Step 2: Verify data availability

For any task that involves data processing or matching:

- Does the data already exist in a processed form? (CSV, JSON, report.)
- Was a script already written that does this?
- Is there a repetitive workflow doc that covers this type of work?
- Are there reference docs or catalogs that contain the needed information?

### Step 3: Incorporate existing artifacts into the prompt

The worker prompt MUST include:

- **"Files to Read FIRST"** — every existing artifact the worker should consume before starting work.
- **"Existing Data Available"** — pre-computed data the worker should USE rather than re-derive.
- **"Do NOT Re-Derive"** — explicit list of what already exists.

### Step 4: Cross-reference the prompt

Before finalizing:

- Every file path in the prompt actually exists (grep for it).
- The prompt doesn't ask the worker to build something that already exists.
- The prompt references the correct column names / field names from existing data files.
- The prompt's approach is consistent with how similar work was done previously.

### Why "do not re-derive" is the most important rule

The most common worker-session failure is re-deriving data that already exists. Example pattern: the prompt asks the worker to build a record-matching script from scratch. The project already has a pre-computed matches CSV with overlap percentages and exclusions applied. The worker spends 20+ minutes writing and debugging a script to reproduce data that was available as a one-line grep.

The fix is always to run the pre-flight before writing the prompt. When the pre-flight surfaces existing data, the prompt changes from "build X from scratch" to "load the pre-computed X from `<path>` and use it." Workers that don't have to re-derive finish much faster and with higher consistency.

See `.kiro/steering/project-workflow.md` for the operational version of this checklist.

## Prompt structure

Worker prompts follow a consistent structure. Deviating from it is usually a mistake — the structure exists because each section addresses a specific failure mode.

### Header

Identifies the work item, goal, and scope in 4-6 lines:

```
# {WORK_ITEM_ID} — {Task Title}

**Work Item**: {WORK_ITEM_ID} ({Full work-item name})
**Goal**: {One-sentence description of what this worker session produces.}
**Session scope**: {Estimated duration, e.g., "~4-6 hours", "one session"}
**Depends on**: {Other work items that must be complete first}
**Blocks**: {Other work items that can't start until this finishes}
```

The dependencies and blocking information belong here, not buried in the tasks. The coordinator uses this info when deciding whether to launch the worker in parallel with other work.

### Files to Read FIRST (pre-flight)

List 5-10 files the worker must read before starting any task. For each, give the full path and explain in one clause why the worker needs it.

Why 5-10 and not more: context budget. If the worker reads 20 files before starting work, half its budget is already spent on reading. Aim for the critical 5-10 — the spec, the most relevant existing examples, the pre-computed data files.

Why 5-10 and not fewer: workers that start without sufficient pre-flight produce output that contradicts existing conventions. The template's worker prompts show prompts with 5-6 pre-flight files succeeding consistently; prompts with 1-2 pre-flight files producing output the coordinator has to rework.

Common categories:
- Handoff guide (current session context).
- Relevant work-item log (prior work).
- Specs (requirements, design, tasks under `.kiro/specs/`).
- Existing best-in-class examples (templates or reference outputs the worker should imitate).
- Pre-computed data files (matching results, proposals, indexes) that the worker would otherwise re-derive.

### Existing Data Available (do NOT re-derive)

A separate section from the pre-flight list, specifically for data files the worker should consume rather than reconstruct. For each:

- File path.
- One-line description of what it contains.
- How to consume it ("load as JSON", "grep for <pattern>", "use the first 10 rows as examples").

This section is what protects against the "re-derived data that already exists" failure mode. Make it visible.

### Research Strategy (when applicable)

When the task requires research (filling content gaps, finding SME-level knowledge), layer the strategy so the worker exhausts cheap sources before going external:

- **Tier 1 — Project-internal**: existing reference docs, query catalogs, data indexes, archived materials, sibling outputs to imitate.
- **Tier 2 — External**: documentation sites, source code (if available via internal tools), wiki / Q&A archives.
- **Tier 3 — Flag for SME review**: mark unresolved items with a specific tag and leave a placeholder. Do not fabricate.

Customize for the task. Remove this section entirely if the task is purely mechanical.

### Tasks

Break the work into numbered tasks. Each task has a title, a 1-2 sentence description, and a list of concrete steps.

For every step that produces an output, name the output file. For every step that consumes an input, name the input file. The worker should never have to guess a path.

Good step wording:
> 1. Read `framework/templates/enhanced-doc.md` to see the expected format.
> 2. For each metric in `data/metrics.json`, generate a doc at `domains/postgresql/reference/enhanced-docs/<metric>.md` following the template.
> 3. Run `python framework/scripts/validate_enhanced_docs.py --domain postgresql` and record the output count.

Bad step wording:
> 1. Look at the template.
> 2. Generate docs for all the metrics.
> 3. Validate them.

The difference: the good version names files and commands. The bad version requires the worker to discover those details, which is both slow and error-prone.

**Expected output**: under each task, name the file (or files) the task produces. This makes it trivial for the coordinator to verify the output exists after the worker finishes.

### Task: Verify and Report

The last task in every worker prompt should be self-verification. The worker runs diagnostics, counts rows, runs tests, and reports concrete numbers back.

```
### Task N: Verify and report

1. Run `{verification command}` and record the result.
2. Count `{specific thing}` in `{output file}` and confirm it matches the expected range.
3. Run any relevant test suite: `{test command}`. Record pass count.
4. Run the sanitization check: `{grep command}`. Confirm zero matches.
```

Prefer specific commands over "verify the output" hand-waves. The worker should have nothing to interpret.

### Output Files

A table summarizing every file the worker creates or updates:

```
| File | Action |
|---|---|
| `{path}` | Create |
| `{path}` | Update |
| `{path}` | Update |
```

This helps the coordinator verify completeness when ingesting output. It's also a sanity check for the worker: if the output files table is empty, the prompt is probably incomplete.

### Completion Criteria

Pass/fail checks the worker uses to decide "I am done." Each item is a boolean the worker can mark `[x]` or leave `[ ]`. The coordinator verifies these independently when ingesting output.

Good criteria are specific and measurable:
- `[ ]` All N tables have ENHANCED docs under `<path>`.
- `[ ]` `pytest tests/<path>/` passes with N/M tests.
- `[ ]` Diff of `<file>` shows only the expected changes.
- `[ ]` Every entry in `<output>` has a corresponding row in `<log>`.

Bad criteria are vague:
- `[ ]` Tasks complete.
- `[ ]` Output looks good.
- `[ ]` Everything works.

### What NOT to do

Explicit guardrails. Capture the common pitfalls specific to this task plus the generic ones that apply to every worker session.

Generic guardrails (include in every prompt):
- Do NOT use shell heredocs (`cat > file << 'EOF'`) — use `fsWrite` + `fsAppend` instead.
- Do NOT use `python3 -c` with multi-line scripts — write a `.py` file and run it.
- Do NOT run long scripts via `executeBash` — use `controlBashProcess` with action `"start"`, or ask the owner to run in their native terminal.
- Do NOT re-derive data already available in `<existing data file>`.

Task-specific guardrails: whatever patterns would go wrong given the task's shape. Examples:
- Do NOT rename symbols the prompt does not ask to rename.
- Do NOT regenerate `<file>` mid-task — it contains owner-reviewed decisions.
- Do NOT add new dependencies without calling out the addition.

### When done, report back with

Specify exactly what the worker should include in its completion report:

- Files created / modified with line counts or size.
- Test suite pass count.
- Quantified results for each task's output (counts, ranges, distributions).
- Any unresolved items tagged for SME or coordinator follow-up.
- Suggested next action for the coordinator.

The coordinator uses this report to verify the work and decide whether to accept it.

## Writing good tasks

Specific beats vague:

| Vague | Specific |
|---|---|
| "Implement the feature." | "Create `X.py` with class `FeatureRunner` that exposes `run(input_path: str) -> Result`, matching the interface in `specs/design.md` section 4.2." |
| "Generate the docs." | "For each metric in `metrics.json`, create a file at `docs/metrics/<name>.md` following the template at `templates/metric-doc.md`. Include: description, unit, range, diagnostic queries, related metrics, glossary." |
| "Fix the tests." | "The test suite at `tests/validation/` currently has 3 failures (listed at the bottom of this prompt). Fix each failure without modifying test expectations unless explicitly called out. All 3 fixes should be in the implementation files, not the tests." |

Include the expected output format. If you want a specific file structure, show an example. If you want particular JSON keys, list them. If you want tests to match a specific pattern, reference an existing test the worker should imitate.

## The "Files to Read FIRST" sweet spot

Five to ten files is the typical right answer. Reasoning:

- **Fewer than 5**: usually means the worker is starting without the context to produce consistent output. Look for missing pieces: a spec, an example, a pre-computed data file.
- **More than 10**: burns context before the worker starts work. Likely symptoms: the pre-flight list includes files the worker only needs for reference, not for the main task. Move those to an "If you need more context, see X" section at the end.

How to choose which files:
1. **The spec** — requirements, design, or tasks file if the work has one.
2. **One or two examples** — an existing file the worker is producing more of, so the output matches conventions.
3. **Pre-computed data** — anything the worker would otherwise re-derive.
4. **Related work-item logs** — if prior sessions did similar work, the log captures what worked and what didn't.
5. **The template** — if the output follows a template, the worker needs it.

Skip:
- README and project-overview files, unless the task is itself about the project overview.
- Files the worker will only read if a specific branch of the task is triggered. Mention these in the task steps.
- Files the worker will read mechanically as part of its work (iterating through inputs). Those get named inside the task, not in pre-flight.

## Common pitfalls

Besides the generic guardrails (heredocs, `python3 -c`, long scripts), a few pitfalls are specific to prompt writing:

**Over-broad prompts.** The worker prompt is the place to be narrow. A prompt that tries to cover "implement the feature end-to-end" is harder to verify than three separate prompts for three sub-tasks. The coordinator's instinct to "bundle everything into one prompt so I only launch one worker" is usually wrong — the time saved on launch is lost on review.

**Missing pre-flight files.** The worker starts, discovers it needs a file the prompt didn't list, either asks or guesses. Guessing produces inconsistent output; asking slows everyone down. Err toward listing one or two more files than you think necessary.

**Ambiguous completion criteria.** "Tests pass" is ambiguous — which tests? How many? Run in what environment? Pin it down: "`pytest tests/validation/` passes with 30/30 tests in the default environment."

**Assuming the worker knows the project conventions.** It doesn't. If the project uses specific formatting, naming, or structural conventions, the prompt needs to say so or reference an example file that demonstrates them.

**Not specifying the error handling style.** "Handle errors appropriately" lets the worker pick an approach, which may not match the rest of the codebase. Better: "Use try/except with logging at WARNING level for recoverable errors; raise for unrecoverable errors. Match the pattern in `existing_module.py`."

## Reviewing worker output

After the worker reports completion, the coordinator verifies the work independently. Trust but verify.

Key checks:

**Did the files get created?** `ls` or equivalent for each file in the output files table. "The worker said it created X" — confirm by looking.

**Do the test counts match?** Run the test suite yourself. "The worker said 30/30 pass" — run pytest and confirm.

**Does the output match the spec?** Spot-check at least one file for structure, naming, and content conventions.

**Are the completion criteria actually met?** Walk through each `[ ]` and verify.

**Did the sanitization checks pass?** Run the grep commands from the prompt yourself.

Independent verification is cheap — a few minutes per worker session — and catches issues that would be much more expensive to fix later. Verification is also what builds trust over time: after many sessions where the worker's report matches the independent check, the coordinator can lean more heavily on the reports. Before that track record is established, verify everything.

## Examples

See `examples/worker-prompt-example.md` for a full sanitized worker prompt. It demonstrates:

- Header with work item ID, goal, scope, dependencies, and blockers.
- "Files to Read FIRST" with 6 entries, each with a reason.
- Three numbered tasks with detailed steps and expected output files.
- A verify-and-report task as the final step.
- Output files table.
- Completion criteria.
- Sanitization rules specific to the task.

Use it as a starting point when writing your first few prompts. Once the structure is familiar, adapting it to new tasks becomes mechanical.
