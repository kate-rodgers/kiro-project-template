# {WORK_ITEM_ID} — {Task Title}

**Work Item**: {WORK_ITEM_ID} ({Full work-item name})
**Goal**: {One-sentence description of what this worker session produces.}
**Session scope**: {Estimated duration or size — e.g., "~4-6 hours", "one session", "can split across two sessions".}

<!-- INSTRUCTION: The worker prompt is a self-contained handoff document. A worker session reads it and should be able to complete the task without asking clarifying questions of the coordinator. Aim for every piece of context the worker needs to live in the prompt file itself. Link to other files rather than paraphrasing them when the content is authoritative.

     Before writing this prompt, complete the Worker Session Prompt Pre-Flight Checklist from the project workflow (Step 1: identify related previous work; Step 2: verify data availability; Step 3: incorporate existing artifacts; Step 4: cross-reference). The #1 failure mode is asking the worker to re-derive data that already exists.
-->

## Files to read FIRST (pre-flight)

<!-- INSTRUCTION: List 5-10 files the worker must read before starting any task in this prompt. For each:
     - Give the full path
     - Explain in one clause why the worker needs to read it

     Common categories:
     - Handoff guide (current session context)
     - Relevant work-item log (what was done in prior sessions of this work item)
     - Relevant specs (requirements, design, tasks under .kiro/specs/)
     - Existing best-in-class examples (templates or reference outputs the worker should imitate)
     - Pre-computed data files (matching results, proposals, indexes) that the worker would otherwise re-derive

     Keep this section up front. It's the single most important piece of the prompt.
-->

1. `{file_path}` — {one-clause reason}.
2. `{file_path}` — {one-clause reason}.
3. `{file_path}` — {one-clause reason}.
4. `{file_path}` — {one-clause reason}.
5. `{file_path}` — {one-clause reason}.

## Existing Data Available (do NOT re-derive)

<!-- INSTRUCTION: List pre-computed data files the worker should USE rather than re-derive. For each:
     - File path
     - One-line description of what it contains
     - How the worker should consume it (e.g., "load as JSON", "grep for <pattern>", "first 10 rows as examples")

     If the worker's task includes generating data that a prior session already produced, the worker needs to know this up front.
-->

- `{file_path}` — {what it contains and how to use it}.
- `{file_path}` — {what it contains and how to use it}.

## Research Strategy (priority order)

<!-- INSTRUCTION: When the task requires research (new content, gap-filling, SME-level knowledge), layer the strategy so the worker exhausts cheap sources before going external. A good structure:

     Tier 1: Project-internal materials (always check first)
       - Existing reference docs
       - Query catalogs or data indexes
       - Archived materials
       - Sibling outputs to imitate

     Tier 2: External sources (only when Tier 1 has gaps)
       - Documentation sites
       - Source code (if available via internal tools)
       - Wiki / Q&A archives

     Tier 3: Flag for SME review (when even Tier 2 can't resolve)
       - Mark the gap with a specific tag or placeholder
       - Do not fabricate — explicit "unknown" is always better

     Customize for your project. Remove this section entirely if the task is purely mechanical and requires no research.
-->

### Tier 1 — Project-internal (always check)

- {Source}: {what to look for and where}.
- {Source}: {what to look for and where}.

### Tier 2 — External (use when Tier 1 leaves gaps)

- {Tool or URL pattern}: {what to search for}.
- {Tool or URL pattern}: {what to search for}.

### Tier 3 — Flag for SME review

- Mark unresolved items with `{tag or convention}` and leave a `{placeholder text}` note. Do not fabricate content.

## Tasks

<!-- INSTRUCTION: Break the work into numbered tasks, each with concrete steps. For larger tasks, sub-step to 2-3 levels. Pattern:

     ### Task 1: {Title}
     1. {Concrete action}.
     2. {Concrete action}.
     3. {Concrete action, with file paths}.

     ### Task 2: {Title}
     ...

     For each step that produces an output: name the output file. For each step that consumes an input: name the input file. The worker should never have to guess a path.
-->

### Task 1: {Task Title}

{1-2 sentence description of what this task accomplishes and its output.}

**Steps:**

1. {Concrete action, with file paths}.
2. {Concrete action, with file paths}.
3. {Concrete action, with file paths}.

**Expected output**: `{file_path}` containing {what}.

### Task 2: {Task Title}

{Description.}

**Steps:**

1. {Concrete action}.
2. {Concrete action}.

**Expected output**: `{file_path}`.

### Task 3: Verify and report

<!-- INSTRUCTION: The last task in every worker prompt should be self-verification. The worker runs diagnostics, counts rows, runs tests, and reports concrete numbers back. Prefer specific commands over "verify the output" hand-waves. -->

1. Run `{verification command}` and record the result.
2. Count `{specific thing}` in `{output file}` and confirm it matches the expected range.
3. Run any relevant test suite: `{test command}`. Record pass count.

## Output Files

<!-- INSTRUCTION: Table summarizing every file the worker creates or updates, with the action type. Helps the coordinator verify completeness when ingesting the worker's output. -->

| File | Action |
|---|---|
| `{file_path}` | Create |
| `{file_path}` | Update |
| `{file_path}` | Update |

## Completion Criteria

<!-- INSTRUCTION: The concrete pass/fail checks the worker uses to decide "I am done." Each item is a boolean the worker can mark [x] or leave [ ]. The coordinator will verify these independently when ingesting the output.

     Good criteria are specific and measurable:
     - [ ] All N tables have ENHANCED docs under <path>
     - [ ] <test command> passes with N/M tests
     - [ ] Diff of <file> shows only the expected changes
     - [ ] Every entry in <output> has a corresponding row in <log>

     Bad criteria are vague:
     - [ ] Tasks complete
     - [ ] Output looks good
-->

- [ ] {Specific, verifiable criterion 1}.
- [ ] {Specific, verifiable criterion 2}.
- [ ] {Specific, verifiable criterion 3}.
- [ ] Diagnostics clean on all modified code files (`getDiagnostics`).
- [ ] Relevant test suite passes: `{test command}`.

## What NOT to do

<!-- INSTRUCTION: Explicit guardrails. Capture the common pitfalls specific to this task plus the generic ones that apply to every worker session.

     Generic guardrails (keep these):
     - No shell heredocs
     - No python3 -c with multi-line scripts
     - No long-running scripts via executeBash (use controlBashProcess or owner's native terminal)
     - No re-deriving pre-computed data

     Task-specific guardrails: whatever patterns would go wrong given this task's shape. Examples:
     - Do NOT rename symbols the prompt does not ask to rename.
     - Do NOT regenerate <file> mid-task — it contains owner-reviewed decisions.
     - Do NOT add new dependencies without calling out the addition.
-->

- Do NOT {common pitfall 1 specific to this task}.
- Do NOT {common pitfall 2 specific to this task}.
- Do NOT use shell heredocs (`cat > file << 'EOF'`) — use `fsWrite` + `fsAppend` instead.
- Do NOT run long scripts via `executeBash` — use `controlBashProcess` with action `"start"`, or ask the owner to run in their native terminal.
- Do NOT re-derive data already available in `{existing data file}`.

## When done, report back with

<!-- INSTRUCTION: Specify exactly what the worker should include in its completion report. The coordinator uses this report to independently verify the work and decide whether to accept it.

     Good report items:
     - File paths created or modified
     - Test pass counts
     - Quantified results (rows, columns, size of output)
     - Any unresolved items or questions
     - Suggested next steps
-->

1. List of files created / modified with line counts or size.
2. Test suite pass count.
3. Quantified results for each task's output (counts, ranges, distributions).
4. Any unresolved items tagged for SME or coordinator follow-up.
5. Suggested next action for the coordinator.
