# Requirements Document — {Feature Name}

<!-- INSTRUCTION: This template follows the EARS (Easy Approach to Requirements Syntax) pattern as adapted in Kiro specs. Requirements are grouped by capability, each with a User Story and one or more Acceptance Criteria. Acceptance criteria use SHALL / WHEN / IF-THEN / WHERE constructions so they're directly testable.

     This file is one of three in a .kiro/specs/<feature>/ directory, alongside design.md and tasks.md. Requirements establish WHAT the system must do; design establishes HOW; tasks break the design into executable work.

     Write requirements before design. Revise requirements as design surfaces gaps, but keep them at the "what / why" level — never let "how" leak into requirements.
-->

## Introduction

<!-- INSTRUCTION: 2-3 paragraphs. Cover:
     - Problem statement: what's broken / missing / inefficient without this feature
     - Context: why this matters now, what existing work this builds on
     - Scope boundary: what is included in this spec, what is deferred
     - Delivery phases if the work is multi-phase (naming each phase and what lands when)

     Be specific about file paths, data sources, downstream consumers. A reader should be able to tell, from the introduction alone, which files this feature will touch and which components will read its output.
-->

{Problem statement paragraph: describe the gap this feature addresses and why it matters. Reference specific files, data sources, or workflow points where the gap manifests.}

{Context paragraph: what existing work does this build on? What other work depends on this? Reference specific work items, files, or prior decisions.}

{Scope and phasing paragraph: what's included in this spec vs. deferred to follow-up work? If the delivery is multi-phase, name each phase and describe what lands when.}

## Glossary

<!-- INSTRUCTION: Define every term that is used specifically in these requirements with a non-obvious meaning. Good terms to include:
     - Domain-specific concepts (e.g., "Rename Pair", "Confidence Band")
     - Actors (who or what performs an action — e.g., "Inference Pipeline", "SME Reviewer")
     - Artifacts (what files or structures the system produces — e.g., "Canonical Dictionary", "Proposals File")
     - Thresholds or categorizations used in acceptance criteria

     Skip terms that are universally understood. Glossary bloat makes the spec harder to read.
-->

| Term | Definition |
|---|---|
| {Term} | {Definition. Be specific about scope — e.g., "the file at <path>" rather than "the data".} |
| {Term} | {Definition.} |
| {Term} | {Definition.} |
| {Term} | {Definition.} |

## Requirements

<!-- INSTRUCTION: Each requirement has:
     - A number and short title
     - A User Story: "As a {actor}, I want {capability}, so that {benefit}."
     - One or more Acceptance Criteria, numbered, using EARS forms:
       - THE {System} SHALL {behavior}. (unconditional)
       - WHEN {trigger}, THE {System} SHALL {behavior}. (event-driven)
       - IF {precondition} THEN THE {System} SHALL {behavior}. (state-driven)
       - WHERE {context}, THE {System} SHALL {behavior}. (scoped)

     Naming: use the Glossary terms exactly (including capitalization) — acceptance criteria should be grep-able against the glossary.

     Atomicity: each AC tests one thing. If you're writing "and" in an AC, split it into two.
-->

### Requirement 1: {Short Title}

**User Story:** As a {actor}, I want {capability}, so that {benefit}.

#### Acceptance Criteria

1. THE {System} SHALL {behavior}.
2. WHEN {condition}, THE {System} SHALL {behavior}.
3. IF {precondition}, THEN THE {System} SHALL {behavior}.
4. WHERE {context}, THE {System} SHALL {behavior}.

### Requirement 2: {Short Title}

**User Story:** As a {actor}, I want {capability}, so that {benefit}.

#### Acceptance Criteria

1. THE {System} SHALL {behavior}.
2. WHEN {condition}, THE {System} SHALL {behavior}.

### Requirement 3: {Short Title}

**User Story:** As a {actor}, I want {capability}, so that {benefit}.

#### Acceptance Criteria

1. THE {System} SHALL {behavior}.
2. WHEN {condition}, THE {System} SHALL {behavior}.

<!-- INSTRUCTION: Add as many requirements as needed. Typical specs have 5-10 top-level requirements. If you have more than 15, consider whether some should split into a separate spec, or whether they're over-specifying and would be better captured in design rather than requirements.

     Numbering: requirements are numbered sequentially and stable. Once R1 lands, do not renumber — insert R1a / R1b / R12 / etc. if you need to add requirements later. The same stability applies to Acceptance Criteria within a requirement: AC 1.3 should always refer to the same criterion.
-->
