# Iteration Log

<!-- INSTRUCTION: The iteration log captures the timeline of the project at a phase granularity. It complements the per-work-item logs (which are fine-grained, per-session) by showing the arc of the project across weeks and months.

     Structure:
     - One ## section per phase
     - Each phase has: Goals, an Activity table, and Phase Totals
     - Phases are numbered sequentially; add new phases at the bottom as the project evolves

     When to update:
     - End of each phase (roll up totals, mark phase complete)
     - Weekly or bi-weekly during an active phase (add activity rows for significant milestones)

     This file is intended for an outside observer or a future coordinator to understand what happened when. It is NOT the per-work-item log — each work item has its own log under {PROJECT_LOGS_DIR}/.
-->

## Phase 1: {Phase Name} ({Timeframe})

<!-- INSTRUCTION: Phase names should reflect what the phase delivers, not just its order.
     Good: "Foundation", "Domain Depth", "Consumer Wiring", "Polish and Publish"
     Bad: "Phase 1", "Initial Work", "Setup"

     Timeframe: Week 1, Sprint 1, Dates (YYYY-MM-DD to YYYY-MM-DD) — whatever unit your project uses.
-->

### Goals

<!-- INSTRUCTION: 3-5 bullets naming what this phase aims to deliver. Specific: "5 domain skeletons with ENHANCED doc + pattern + dbt model each" is better than "build the core".

     Use this section to set expectations. If the phase ends and some goals are unmet, call that out in the Phase Totals section.
-->

- {Goal 1 — specific, measurable, with a deliverable}.
- {Goal 2 — specific, measurable, with a deliverable}.
- {Goal 3 — specific, measurable, with a deliverable}.

### Activities

<!-- INSTRUCTION: Tabular log of what was done within the phase, when, and the measurable outcome.

     Columns:
     - Date: YYYY-MM-DD or a phase unit ("Day 1", "Week 2")
     - Activity: short verb-first description of the work
     - Quantified Output: the measurable result (counts, sizes, pass rates)

     Update this table every few days during an active phase. Prefer quantified outputs over qualitative ("all tests passing" → "67/67 tests pass").
-->

| Date | Activity | Quantified Output |
|------|----------|-------------------|
| {YYYY-MM-DD} | {Verb-first description of what was done} | {Concrete measurable result} |
| {YYYY-MM-DD} | {Verb-first description} | {Measurable result} |
| {YYYY-MM-DD} | {Verb-first description} | {Measurable result} |

### Phase Validation Criteria

<!-- INSTRUCTION: Checklist that the phase is complete. Each item is a boolean that can be marked [x] when the phase closes.

     Good validation criteria:
     - All deliverables from the Goals section produced
     - Quality gates passed (tests, sanitization, cross-reference consistency)
     - Tracking files updated

     Unmet criteria at phase close are a signal: either the scope was too ambitious, the phase should extend, or the unmet criterion should carry to the next phase with a note.
-->

- [ ] {Criterion 1 — tied to a Goal}.
- [ ] {Criterion 2 — tied to a Goal}.
- [ ] {Criterion 3 — tied to a Goal}.
- [ ] All tracking files updated for the phase's completions.

### Phase Totals

<!-- INSTRUCTION: Summary of what was delivered in the phase. Pattern:
     - Quantities (files created, work items completed, tests added)
     - Notable outcomes (unexpected findings, scope changes, deferred work)
     - Link to any retrospective document if the phase ran one

     Use this section to create a one-paragraph "in this phase we did X, learned Y, and deferred Z" that an outside reader can absorb in 30 seconds.
-->

- {Quantified output, e.g., "12 ENHANCED docs created (8 original + 4 backfill)"}.
- {Quantified output}.
- {Quantified output}.
- **Deferred to Phase N**: {items that didn't land this phase with a reason}.

---

## Phase 2: {Phase Name} ({Timeframe})

### Goals

- {Goal 1}.
- {Goal 2}.

### Activities

| Date | Activity | Quantified Output |
|------|----------|-------------------|
| {YYYY-MM-DD} | {Description} | {Result} |

### Phase Validation Criteria

- [ ] {Criterion 1}.
- [ ] {Criterion 2}.

### Phase Totals

- {Summary}.

---

## Phase 3: {Phase Name} ({Timeframe})

### Goals

- {Goal 1}.

### Activities

| Date | Activity | Quantified Output |
|------|----------|-------------------|
| {YYYY-MM-DD} | {Description} | {Result} |

### Phase Validation Criteria

- [ ] {Criterion 1}.

### Phase Totals

- {Summary}.

<!-- INSTRUCTION: Add phases as the project progresses. Keep completed phases — they're the project's timeline. -->
