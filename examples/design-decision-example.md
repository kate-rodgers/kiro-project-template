# Design Decision Log — Examples

Four sanitized SDL entries from a real project that used this methodology. They cover four different kinds of decisions:

1. **SDL-001** — a foundational architecture decision with clear alternatives and rationale.
2. **SDL-005** — an iterative decision with version history and a documented known limitation.
3. **SDL-009** — a performance optimization with quantified observed effect.
4. **SDL-012** — a small optimization whose observed effect included a bonus discovery worth more than the optimization itself.

Each entry follows the SDL format described in `docs/DESIGN_DECISIONS_GUIDE.md`.

---

## SDL-001: Three-Tier Knowledge Architecture

**Date**: Week 3
**Change**: Introduced Tier 1 / Tier 2 / Tier 3 classification for all knowledge items.
**Driver**: Content validation identified 200+ knowledge gaps. Adding everything to always-loaded steering files would dilute the agent's focus on the most critical troubleshooting content.

### Decision

Three tiers based on real-time troubleshooting relevance:

- **Tier 1 (Always-loaded steering)**: Content the agent always has in context. Must directly help interpret dashboard metrics and troubleshooting patterns.
- **Tier 2 (On-demand reference)**: Content the agent can pull into context when an engineer asks a follow-up. Agent offers: "I have a deeper reference on [topic] — want me to pull that in?"
- **Tier 3 (Link only)**: Content too deep or niche to include. Agent provides a URL + summary.

### Alternatives Considered

- Load everything into Tier 1 — rejected: context dilution degrades pattern detection accuracy.
- Use RAG search across all content — rejected: pattern-matched retrieval is more predictable than search-based retrieval for structured troubleshooting workflows.
- Two tiers only (loaded vs not loaded) — rejected: loses the "agent offers deeper content" interaction pattern that Tier 2 enables.

### Observed Effect

Content validation classified 200+ items: ~40% Tier 1, ~20% Tier 2, ~7% Tier 3, ~33% already covered. The "already covered" rate validated that the bottom-up source metadata work was thorough — a third of the reference material was already captured from source.

### Future Considerations

If the agent's context window becomes a bottleneck, Tier 1 content may need to be reduced or moved to an on-demand retrieval mechanism.

---

## SDL-005: Hook Behavior Iteration (v1.0 → v4.0)

**Date**: Weeks 2-5 (iterative)
**Change**: Evolved the promptSubmit hook from simple persona activation to a comprehensive multi-point instruction set.
**Driver**: Each version addressed observed agent behavior gaps from smoke testing.

### Version History

| Version | Instructions | Driver |
|---------|-------------|--------|
| v1.0 | "Follow core-instructions.md" | Initial setup |
| v2.0 | + "Consult troubleshooting-patterns.md" | Agent wasn't checking patterns proactively |
| v3.0 | + "Check deep-reference-index before saying I don't know" + telemetry guard | Agent was refusing topics covered in Tier 2/3 |
| v4.0 | + "Consult diagnostic command index for real-time data needs" | Real-time diagnostic tool integration |

### Decision

Each hook version was driven by observed behavior, not speculative design. The hook only gets new instructions when smoke testing reveals a gap.

### Known Limitation (Partially Effective)

The "check deep-reference-index before saying I don't know" instruction (v3.0) is not consistently followed. The agent still refuses some topics without checking the index. This appears to be a model context attention issue — when the model's training data says "I don't know about [topic]," the hook instruction doesn't always override. Works better for specific requests that match index entry triggers than for abstract requests.

### Future Considerations

If the hook instruction count grows beyond 6-7 points, consider consolidating into a "meta-instruction" that references a separate instruction file rather than embedding all instructions in the hook JSON.

---

## SDL-009: Data Processing Pipeline Optimization — Pre-Computed Summaries

**Date**: Week 7
**Change**: Redesigned the agent's data processing workflow from "read raw files first" to "pre-computed summaries first."
**Driver**: Agent sessions took 17+ minutes. Root cause analysis identified three problems: (1) the agent read large raw export files (8K+ lines) on every session, (2) no caching — the same files were re-parsed on every interaction, (3) the agent created throwaway analysis scripts instead of using pre-computed results.

### Decision

Introduce a pre-computed narrative architecture:

1. A summary script runs when data files are added (triggered by a `fileCreated` hook).
2. The script generates 3-5 narrative summaries (e.g., "query comparison", "cluster events", "workload trends") that the agent presents directly.
3. The agent is banned from reading raw export files — it works from summaries only.
4. The summary script includes an mtime-based cache so re-runs are near-instant.

### Alternatives Considered

- **Optimize the agent's file reading** (smaller chunks, selective reads) — tried first, marginal improvement. The fundamental problem was reading 8K-line files at all.
- **Pre-filter data at export time** — rejected: loses analytical flexibility. The raw data should be available for edge cases.
- **Wrapper scripts for common analyses** — partially adopted: the summary script IS a wrapper, but the key insight was making it the ONLY path to the data, not an optional shortcut.
- **postToolUse output guard** — adopted as a complement: a hook checks shell command output size and warns the agent if it's processing too much data.

### Observed Effect

Session time dropped from 17 minutes to 2 minutes (88% reduction). Follow-up interactions are near-instant because summaries are cached. The agent's analysis quality improved because it works from structured narratives rather than trying to parse raw data.

### Key Insight

The optimization wasn't about making the agent faster at reading files — it was about removing file reading from the agent's workflow entirely. Pre-computed summaries are both faster AND more reliable than agent-driven analysis of raw data.

### Future Considerations

If new data types are added, the summary script needs a new narrative generator for each type. The hook-triggered architecture makes this extensible — add a new narrative function, and it runs automatically when the corresponding data file appears.

---

## SDL-012: Token Optimization — Strip Formatting from Agent-Consumed Files

**Date**: Week 9
**Change**: Stripped Markdown formatting (bold markers, heading syntax, pipe-table formatting, emoji, backtick code formatting) from all always-loaded steering files.
**Driver**: Markdown formatting characters are tokenized and consume context budget on every message without adding informational value for the AI agent. The agent doesn't render Markdown — it processes text.

### Decision

Strip formatting from agent-consumed files (steering files, reference docs, reference data). Keep Markdown only for human-facing documentation (README, docs/, guides).

Transformations applied:

- `**bold text**` → `bold text`
- `## Section Name` → `SECTION: Section Name`
- `| Col1 | Col2 |` → plain-text indented format
- `✅` → `[OK]`, `⚠️` → `[WARN]`, `❌` → `[NO]`
- `` `code` `` → `code`

### Alternatives Considered

- **Keep Markdown, increase context window** — rejected: context window size is a platform constraint, not something we control. Reducing token waste is always beneficial regardless of window size.
- **Use YAML or JSON for steering files** — considered but rejected for this iteration: YAML/JSON would save more tokens but would make steering files harder for humans to author and review. Plain text is the sweet spot — readable by both humans and agents.
- **Compress content** (shorter descriptions, abbreviations) — rejected: content quality matters more than token count. Formatting is pure overhead; content is not.

### Observed Effect

~5% token savings across 13 always-loaded files (~5,160 tokens saved per context-window load). All files smaller — zero regressions. Bonus discovery: the formatting strip eliminated a data pipeline bug where `**bold**` markers in reference docs were leaking into a machine-consumed column-matching pipeline and corrupting 75% of proposals.

### Key Insight

The bug discovery was more valuable than the token savings. Markdown formatting in machine-consumed files is not just wasteful — it's a source of subtle data corruption. Plain text eliminates an entire class of parsing bugs.

### Future Considerations

Phase 2 will strip formatting from reference docs and reference data (larger corpus, bigger savings). Consider whether conditional steering files (section guides) should also be stripped — they contain interpretation instructions where formatting structure may carry meaning for the agent.
