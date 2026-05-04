# Design Decision Log

**Purpose**: Append-only record of every design decision made about how the project's steering files, specs, and structural conventions direct behavior. Each entry documents what changed, why, what the alternatives were, and what happened after the change.

**Last Updated**: {DATE}

<!-- INSTRUCTION: Entries are append-only and never modified after they land. When a decision is superseded, add a new entry that explicitly references and supersedes the old one. Do not rewrite history in place — that breaks the audit trail.

     Use this log for:
     - Steering-file design decisions (always + conditional + manual inclusion choices, context-budget tradeoffs, etc.)
     - Spec-level decisions between enumerated alternatives
     - Structural conventions (directory layout, naming schemes, tag taxonomies)

     Do NOT use this log for:
     - Bug fixes (those go in CHANGELOG.md and the relevant work-item log)
     - Operational protocol changes (those generate an entry but also update the live protocol file)
     - Pure documentation touch-ups
-->

---

## SDL-001: {Decision Title}
<!-- INSTRUCTION: Titles should be specific enough to grep for. Examples:
     - "Three-Tier Knowledge Architecture"
     - "Conditional Steering for Section Guides (fileMatch patterns)"
     - "Two-Group Partition-Column Split"
     Not specific enough:
     - "Steering Files Update"
     - "Refactor"
-->

**Date**: {YYYY-MM-DD or phase label}
**Change**: {One-sentence description of what changed.}
**Driver**: {Why it changed. Evidence, constraint, or requirement that triggered the decision.}

### Decision

<!-- INSTRUCTION: What was decided. Spell it out concretely. If the decision introduces new rules, list them. If it picks one option from several, name the chosen option and (optionally) reference the Alternatives Considered section. -->

{The specific decision, in prose or bullet form. Be concrete — "tier classification based on real-time troubleshooting relevance: Tier 1 always-loaded, Tier 2 on-demand, Tier 3 link-only" is better than "adopted a tiered knowledge architecture".}

### Alternatives Considered

<!-- INSTRUCTION: List what else was evaluated and why each was rejected. A single "rejected: <reason>" per alternative is enough — don't write paragraphs. The purpose is to preserve the reasoning so future sessions can see whether the decision should be revisited.

     If only one option was considered (rare), state that explicitly: "No alternatives considered — single option fit the constraints." This makes the sparsity visible and invites future sessions to reconsider.
-->

- {Alternative A} — rejected: {one-line reason}.
- {Alternative B} — rejected: {one-line reason}.
- {Alternative C} — rejected: {one-line reason}.

### Observed Effect

<!-- INSTRUCTION: What actually happened after the change. Concrete: test counts, file counts, latency numbers, user feedback, downstream changes triggered. If the decision was recent and no effect is yet observable, say so ("Effect: to be measured after N users go through the workflow").

     Partial success is fine and valuable. If the decision worked for 80% of cases and failed for 20%, say that. The log is more useful when it records actual outcomes, including imperfect ones, than when it pretends every decision was perfect.
-->

{Prose describing the observed effect. Include metrics where possible. Call out any unintended consequences, limitations, or cases where the decision did not behave as expected.}

### Future Considerations

<!-- INSTRUCTION: What would trigger revisiting this decision? Common patterns:
     - "If metric X exceeds threshold Y"
     - "If user count scales past N"
     - "If we add support for [new platform / new use case]"
     - "If we observe [specific failure mode]"

     If nothing would obviously trigger revisiting, write "Revisit only if [specific condition] arises" so future sessions know the decision is intended to be durable.
-->

{The condition or signal that would warrant re-evaluating this decision. A sentence or two is plenty.}

---

## SDL-002: {Decision Title}

**Date**: {YYYY-MM-DD}
**Change**: {Summary}
**Driver**: {Trigger}

### Decision

{Description}

### Alternatives Considered

- {Alternative} — rejected: {reason}.

### Observed Effect

{Outcome}

### Future Considerations

{Trigger for re-evaluation}

---

<!-- Example entry below — delete or replace when starting a real log. -->

## SDL-EXAMPLE: Always-Loaded Steering File Budget

**Date**: 2026-01-15 (example entry — replace when using this template)
**Change**: Set a soft budget of 10 always-included steering files for the knowledge agent project.
**Driver**: Context validation during smoke-testing showed that adding an 11th always-loaded file degraded pattern-detection accuracy on the benchmark prompt set by 8%. Investigation showed the 11th file was pushing less-critical content into the top of context and crowding out the troubleshooting patterns.

### Decision

Cap always-loaded steering files at 10. New content candidates for always-loading must either (a) displace an existing file (with a migration plan for the displaced file), or (b) earn Tier 2 (conditional or manual) classification. The cap is soft — it can be exceeded when the benefit is demonstrable via benchmark prompts — but the default is to find a Tier 2 home for new content.

### Alternatives Considered

- Move to Tier 2 (conditional / on-demand inclusion) — accepted as the default path for new content.
- Load everything (no budget) — rejected: context dilution degrades pattern detection accuracy.
- Use RAG search across all content — rejected: pattern-matched retrieval is more predictable than search-based retrieval for structured troubleshooting workflows. Kiro's steering mechanism already provides the right primitive.
- Hard cap at 10 with no override — rejected: would block legitimately beneficial expansions.

### Observed Effect

Budget has held for 6 months. Two proposals to add an 11th file were redirected to Tier 2 during design review. One Tier 1 file was replaced when a superior consolidated version of its content displaced it (the displaced file moved to the manual-inclusion set).

### Future Considerations

Revisit if the project adds a new domain (e.g., a second product line) that genuinely requires persistent context. A domain-specific always-loaded file might justify growth to 11 or 12. Also revisit if the underlying platform changes its context-handling characteristics (larger windows, different loading mechanics).
