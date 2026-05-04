# Implementation Plan — {Feature Name}

<!-- INSTRUCTION: tasks.md breaks the design into executable work items. Each task is a checklist item with:
     - A number and title
     - A concrete output (file path or observable effect)
     - A reference to the requirement(s) or AC(s) it delivers
     - Optional sub-tasks

     Checkbox syntax:
     - [ ] Not started
     - [x] Completed
     - [-] In progress (useful for long-running tasks)
     - [ ]* Optional or multi-week (the asterisk flags it)

     Kiro's spec execution uses this file directly: marking a task [ ] → [x] signals the coordinator that the step is done.
-->

## Overview

<!-- INSTRUCTION: 1-2 paragraphs covering:
     - Phasing strategy (sprint vs. multi-week vs. phased-rollout)
     - Output root (where all generated artifacts land)
     - Grouping conventions (how tasks are organized — by phase, by component, by deliverable)

     If the plan has "sprint" and "deep-dive" tasks, distinguish them here. If it has mandatory vs. optional tasks, explain the convention (e.g., asterisk marks optional).
-->

{Overview paragraph: what this plan accomplishes, what the phasing looks like, where outputs land.}

{Conventions paragraph: how tasks are grouped, numbered, and marked. Explain any special markers (asterisks, emoji, labels).}

## Tasks

<!-- INSTRUCTION: Tasks are numbered hierarchically. Typical structure:
     - 1. {Task group} — {descriptive title}
       - 1.1 {Sub-task}
       - 1.2 {Sub-task}
     - 2. {Next task group}
       - 2.1 {Sub-task}

     For each leaf task (the actual work):
     - Name the output file(s): "Output: `<path>`"
     - Reference the requirement(s) it delivers: "_Requirements: R1 AC 1.3, R2 AC 2.1_"

     Checkpoints are no-code tasks where the coordinator verifies the prior block of work. Use them between major phases.
-->

- [ ] 1. {Task Group Title} — {One-line description}

  - [ ] 1.1 {Sub-task description — concrete action with output}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}_

  - [ ] 1.2 {Sub-task description}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}, AC {R.N.M}_

  - [ ] 1.3 {Sub-task description}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}_

- [ ] 2. Checkpoint — {Review title}

  <!-- INSTRUCTION: Checkpoints are non-coding verification steps. Typical uses:
       - Verify a prior block of work before starting the next block
       - Confirm cross-references are consistent
       - Run the sanitization check
       - Validate against requirements

       Keep checkpoints short — 1-3 bullets describing what to verify.
  -->

  - {What to verify before proceeding to the next task group}.
  - {Additional verification step}.
  - Ask the owner if questions arise.

- [ ] 3. {Next Task Group Title} — {One-line description}

  - [ ] 3.1 {Sub-task}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}_

  - [ ] 3.2 {Sub-task}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}_

- [ ]* 4. {Optional Task Group} (Multi-Week)

  <!-- INSTRUCTION: The `* `after `[ ]` marks this task as optional. Common use: multi-week tasks, stretch goals, or tasks dependent on decisions not yet made. The coordinator treats these as "nice-to-have" rather than "must-do". -->

  - [ ]* 4.1 {Sub-task}
    - Output: `{file_path}`
    - _Requirements: AC {R.N.M}_

- [ ] 5. {Final Task Group — commonly "Polish and Publish" or "Validation"} 

  - [ ] 5.1 {Sub-task — final sanitization or validation}
    - Output: {observable effect, e.g., "sanitization check returns 0 matches"}
    - _Requirements: AC {R.N.M}_

  - [ ] 5.2 Update `{DELIVERABLES_INDEX}` to mark this work item Completed
    - Output: `{DELIVERABLES_INDEX}` row updated
    - _Requirements: Operational (Gate 2 of end-session protocol)_

  - [ ] 5.3 Update `{HANDOFF_GUIDE}` with the completion entry
    - Output: `{HANDOFF_GUIDE}` current-session block updated
    - _Requirements: Operational (Gate 2)_

<!-- INSTRUCTION: Common patterns for the final section:
     - A checkpoint verifying all sub-tasks completed
     - Tracking-file updates (deliverables index, handoff guide, design log if spec changed)
     - Final quality gates (all tests pass, sanitization clean, diagnostics clean)

     This ensures the spec's implementation doesn't drift from its tracking.
-->
