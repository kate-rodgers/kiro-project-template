# Design Decisions Guide

How to write entries in the Steering Design Log (SDL). When to log a decision, what the format looks like, and what separates a useful entry from a noise entry.

**Audience**: Coordinators and project owners. The SDL format is simple; the judgment about what to log and how much detail to include is where the value lives.

---

## When to log a decision

Not every choice is a design decision. An SDL entry should exist when at least one of the following is true:

**You chose between alternatives.** Multiple options were on the table; you picked one. The rejection reasons for the others are worth preserving because the same alternatives are likely to resurface later.

**The choice has future consequences.** Picking format A instead of format B will constrain downstream work. Even if the decision is obvious now, a future session might wonder why and need the context.

**You want to remember why you did something non-obvious.** The code or config reads naturally once you know the reason, but opaquely without it. Someone reading the file in six months will ask "why this?" — the SDL is your answer.

**The decision was made under specific constraints that might change.** "We chose X because Y was unavailable." When Y becomes available, the decision may warrant revisiting.

**A decision was superseded.** Both the new decision and the supersession deserve entries, so the trail from old to new is visible.

### When not to log

- **Bug fixes**. Those belong in the changelog and the work-item log. An SDL entry documents a choice about design; a bug fix is correcting an unintended behavior.
- **Operational conventions everyone agrees on.** "We write markdown with ATX-style headings" doesn't need an SDL — it's a style rule, not a decision between alternatives.
- **Documentation touch-ups.** If the decision already exists in an earlier SDL and the current change is just clarifying the wording, update the relevant file but don't create a new SDL.
- **Reversible micro-decisions.** Picking a variable name, deciding on indentation, choosing whether to use list comprehensions — these don't have future consequences worth tracing.

If you're unsure: err toward logging. A log entry costs five minutes; re-deriving a forgotten decision costs much more.

## The SDL format

Every entry follows the same structure. The sections are few and the format is rigid on purpose — it's faster to grep through many entries when they share a layout.

```
## SDL-NNN: {Decision title}

**Date**: {YYYY-MM-DD or phase label}
**Change**: {One-sentence description of what changed}
**Driver**: {Why it changed}

### Decision
{The specific choice, spelled out concretely}

### Alternatives Considered
- {Alternative} — rejected: {reason}
- {Alternative} — rejected: {reason}

### Observed Effect
{What happened after the change}

### Future Considerations
{What would trigger revisiting this decision}
```

Each section is briefly described below with examples.

### Title and number

Titles should be specific enough to grep for six months later. Good:

- "Three-Tier Knowledge Architecture"
- "Always-Loaded Steering File Budget of 10 Files"
- "Conditional Steering via fileMatch Patterns"

Not specific enough:

- "Steering Files Update"
- "Refactor"
- "Structural Change"

Numbering is sequential starting at SDL-001. Never reuse a number, never skip numbers, never re-order. If SDL-012 gets superseded, SDL-050 or wherever you are now says "supersedes SDL-012" — SDL-012 itself stays in place.

### Date

ISO-8601 `YYYY-MM-DD` is ideal. If the decision was made across several sessions spanning weeks, a phase label ("Week 3" or "Phase 2") is acceptable. The date is only used to order entries visually — stable ID numbering carries the precedence information.

### Change and Driver

Two one-sentence statements:

- **Change**: what changed. Describes the action, not the rationale.
- **Driver**: why it changed. Names the evidence, constraint, or requirement that triggered the decision.

Good pairing:
> **Change**: Introduced Tier 1 / Tier 2 / Tier 3 classification for all knowledge items.
> **Driver**: Content validation identified 200+ knowledge gaps. Adding everything to always-loaded steering files would dilute the agent's focus on the most critical troubleshooting content.

Bad pairing:
> **Change**: Updated the steering files.
> **Driver**: Needed to improve.

The difference: the good version names a specific change and a specific driver; the bad version is abstract enough to describe almost any session.

### Decision

The specific thing you decided. Be concrete. If the decision introduces rules, list them. If it picks one option among several, name the chosen option and (optionally) point at the Alternatives Considered section.

Good:
> Three tiers based on real-time troubleshooting relevance:
> - **Tier 1 (Always-loaded)**: content the agent always has in context.
> - **Tier 2 (On-demand)**: content the agent can pull in when the conversation signals relevance.
> - **Tier 3 (Link only)**: content too deep or niche to include.

Bad:
> Adopted a tiered knowledge architecture.

The good version tells a later reader exactly what the tiers are and how classification works. The bad version requires the later reader to reconstruct the decision from context, which defeats the point of logging.

### Alternatives Considered

Every alternative that was actually on the table. For each, give a one-line reason for rejection.

The "rejected because X" phrasing is important. "Not chosen" is uninformative — it doesn't tell the future reader whether the alternative is still viable under changed conditions. "Rejected because X" answers: when X is no longer true, the alternative may be worth revisiting.

Example (from a real decision about how to retrieve knowledge):

- RAG platform — Rejected: requires data classification approval (6-8 week blocker), loss of local IDE flexibility, higher latency.
- Vector database + semantic search — Rejected: 4-6 week implementation, infrastructure to maintain, marginal improvement over in-context approach for targeted queries.
- Local validation server (MCP) — Accepted as Phase 2 addition, not Phase 1 primary.

Each rejection names a specific reason. If the data classification constraint is lifted later, "RAG platform" can be re-evaluated — the SDL tells you what to check.

If only one option was considered (rare), say so explicitly: "No alternatives considered — single option fit the constraints." This makes the sparsity visible and invites a future session to think about whether alternatives now exist.

### Observed Effect

What actually happened after the decision landed. Be specific:

- Test counts, file counts, latency numbers.
- User feedback (if applicable).
- Downstream changes triggered by the decision.
- Surprises, good or bad.

Honest partial-success is more useful than polished claims. If the decision worked for 80% of cases and failed for the remaining 20%, write that. Logs are more useful when they record actual outcomes, including imperfect ones, than when they present everything as working perfectly.

Good:
> Session time dropped from 17 minutes to 2 minutes (88% reduction). Follow-up interactions are near-instant because summaries are cached. The agent's analysis quality improved because it works from structured narratives rather than parsing raw data. Known limitation: the "check deep-reference-index before saying I don't know" instruction (v3.0) is not consistently followed; appears to be a model context attention issue.

Bad:
> The change worked well. Users are happy.

"Users are happy" is unverifiable. "Session time dropped from 17 minutes to 2 minutes" can be validated or challenged.

### Future Considerations

What would trigger revisiting this decision? Common patterns:

- "If metric X exceeds threshold Y."
- "If user count scales past N."
- "If we add support for [new platform / new use case]."
- "If we observe [specific failure mode]."

If the decision is intended to be durable, write something like: "Revisit only if [specific condition] arises." This signals that the decision is stable and shouldn't be re-litigated in every design review.

## Documenting known limitations

At least one SDL entry in a healthy project should be about a decision that was only partially effective. This signals honest engineering assessment and gives future sessions permission to document imperfect outcomes too.

Example pattern:

> ### Known Limitation (Partially Effective)
> The "check deep-reference-index before saying I don't know" instruction (v3.0) is not consistently followed. The agent still refuses some topics without checking the index. This appears to be a model context attention issue — when the model's training data says "I don't know about [topic]," the hook instruction doesn't always override. Works better for specific requests that match index entry triggers than for abstract requests.

Why this matters: the alternative is pretending the decision worked perfectly, which creates two problems. First, a future session that observes the limitation will waste time trying to diagnose whether something broke. Second, other decisions that depend on this one will be built on a false belief about its reliability.

Naming the limitation up front is cheap and prevents both.

## Numbering and cross-referencing

**Never reuse a number.** If SDL-012 is superseded, the new decision is a fresh SDL-NNN that references SDL-012. Do not overwrite SDL-012 in place.

**Never skip a number.** Sequential numbering makes it trivial to verify no entries are missing.

**Cross-reference from other docs.** When a code comment, spec, or README references a design decision, use the SDL ID. "See SDL-012 for the rationale." This makes the link stable even if the SDL title changes.

**Supersession pattern**. When SDL-020 supersedes SDL-012:

```
## SDL-020: Revised caching strategy

**Supersedes**: SDL-012

**Date**: 2026-04-15
**Change**: Replaced in-memory cache with mtime-based file cache.
**Driver**: SDL-012's in-memory approach didn't survive session restarts; mtime-based caching persists across sessions and matches the pre-computed-summary architecture from SDL-009.

...
```

Then, optionally, add a short note to SDL-012 — but do not modify its content:

```
## SDL-012: Original caching strategy

> **Note**: Superseded by SDL-020 on 2026-04-15.

**Date**: ...
**Change**: ...
(Original content preserved verbatim below.)
...
```

The note is the only exception to "never modify an entry." Everything else in SDL-012 stays untouched.

## Examples

See `examples/design-decision-example.md` for four sanitized SDL entries covering:

1. A foundational decision (three-tier knowledge architecture).
2. An iterative decision with version history and a documented known limitation.
3. A performance optimization decision with quantified observed effect.
4. A decision with a bonus discovery captured in the Observed Effect section.

Each illustrates a different aspect of the format in practice. Use them as templates when writing your first few SDL entries.
