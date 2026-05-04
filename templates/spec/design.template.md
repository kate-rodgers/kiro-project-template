# Design Document — {Feature Name}

<!-- INSTRUCTION: Design describes HOW the system meets the requirements established in requirements.md. The design names components, interfaces, data models, and correctness properties. Every correctness property maps back to at least one Acceptance Criterion from requirements.md.

     Structure:
     - Overview: what this design covers, boundaries, non-goals
     - Architecture: component map, data flow, key diagrams
     - Components and Interfaces: each component's purpose, inputs/outputs, behavior
     - Data Models: file formats, schemas, data structures
     - Correctness Properties: testable invariants that encode the design's commitments

     Write design after requirements are stable. If design reveals a requirements gap, go back and update requirements.md — don't patch it in design.
-->

## Overview

<!-- INSTRUCTION: 2-3 paragraphs covering:
     - What this design describes (which requirements it addresses)
     - What the system does at a high level (one-paragraph narrative)
     - What the system explicitly does NOT do (non-goals)

     The non-goals paragraph is as important as the goals paragraph — it prevents scope creep and documents deliberate boundaries.
-->

{Paragraph 1: what this design covers, which requirement set it addresses.}

{Paragraph 2: what the system does, end-to-end, in one narrative paragraph. A reader should understand the system's shape from this alone.}

{Paragraph 3: non-goals. What this design explicitly does NOT do, and why. Reference deferred phases or future work where appropriate.}

## Architecture

<!-- INSTRUCTION: Include one or more diagrams. Mermaid is the default for Kiro specs — it renders inline in the IDE and in GitHub. Reserve ASCII diagrams for layouts Mermaid can't easily express (e.g., hardware topology, nested boxes with labels on both axes).

     Typical diagrams:
     - Component / module map (which components talk to which)
     - Data flow (how data moves through the system)
     - Sequence diagram for a key interaction (who calls whom in what order)
     - State machine for stateful components

     Keep diagrams focused. One diagram per concept is better than one diagram that tries to show everything.
-->

### High-Level Component Map

```mermaid
graph TD
    A[{Component A}] -->|{interaction}| B[{Component B}]
    B -->|{interaction}| C[{Component C}]
    C -->|{interaction}| D[{Output}]
```

### Data Flow

<!-- INSTRUCTION: Either another Mermaid diagram showing how data moves through the system, or a numbered prose description.

     For data pipelines, name the intermediate artifacts explicitly. The data flow diagram is often the reader's fastest path to understanding the system, so invest effort here.
-->

```mermaid
graph LR
    S[{Source}] --> ST[{Staging}] --> I[{Intermediate}] --> M[{Output}]
```

## Components and Interfaces

<!-- INSTRUCTION: One sub-section per component. For each:
     - Purpose: one paragraph explaining what this component is responsible for
     - Interface: the functions, classes, files, or endpoints this component exposes
     - Behavior: rules the component follows (the invariants, error handling, ordering constraints)
     - Dependencies: what this component depends on (upstream) and what depends on it (downstream)

     Be precise about types and formats. "Takes a list of strings and returns a dict" is better than "processes input". If an interface will be stable (used by external code), document it fully. If it's internal and might change, mark it as internal.
-->

### Component 1: {Name}

**Purpose**: {One paragraph. What this component is responsible for.}

**Interface**:

```python
def {function_name}({args}) -> {return_type}:
    """{One-sentence docstring describing behavior.}"""
```

<!-- Alternatively, describe the interface as a file format, an API endpoint, a CLI command, etc. Use whatever representation matches the component's shape. -->

**Behavior**:

- {Rule the component enforces}.
- {Rule the component enforces}.
- {Error handling: what happens on {failure mode X}}.

**Dependencies**:

- Upstream: {what this reads from}.
- Downstream: {what reads from this}.

### Component 2: {Name}

**Purpose**: {Description.}

**Interface**: {Signature or description.}

**Behavior**:

- {Rule}.
- {Rule}.

**Dependencies**:

- Upstream: {source}.
- Downstream: {consumer}.

## Data Models

<!-- INSTRUCTION: Formal descriptions of every persistent data structure the system uses. For each:
     - Name and location (file path, schema name, etc.)
     - Format (JSON schema, dataclass definition, SQL DDL, etc.)
     - Field-by-field semantics
     - Versioning strategy if the format may evolve

     If multiple formats are in play (e.g., a wire format and an internal in-memory representation), document each separately and describe the mapping between them.
-->

### {Data Model Name}

**Location**: `{file_path_or_schema}`
**Format**: {JSON / CSV / dataclass / SQL / etc.}

```{language}
{Schema or example structure}
```

**Fields**:

| Field | Type | Description |
|---|---|---|
| {field_name} | {type} | {what it represents, any constraints} |
| {field_name} | {type} | {what it represents} |

**Versioning**: {How breaking changes to this format are handled. "Field additions are backwards-compatible; removals or type changes bump the major version."}

### {Second Data Model Name}

**Location**: `{file_path}`
**Format**: {format}

```{language}
{Example}
```

**Fields**:

| Field | Type | Description |
|---|---|---|
| {field} | {type} | {description} |

## Correctness Properties

<!-- INSTRUCTION: Correctness properties are testable invariants the design commits to. Each property:
     - Has a name
     - Quantifies over something ("For any input X", "For every configuration Y")
     - States an expectation ("the system should Z")
     - Maps back to a requirement

     Property-based tests (Hypothesis, QuickCheck, etc.) encode these properties directly. Unit tests check specific cases; property tests check the underlying invariant across generated inputs.

     Good properties:
     - Idempotency: running X twice yields the same result
     - Round-trip: encode(decode(x)) == x
     - Conservation: total input count == total output count (preserve)
     - Ordering: output is sorted by criterion C
     - Dependency: every <output type A> references a valid <input type B>

     Aim for 5-15 correctness properties per spec. More than 15 suggests you're encoding test cases as properties; fewer than 5 suggests the design hasn't identified its key invariants yet.
-->

### Property 1: {Name}

*For any* {domain of inputs}, *the system should* {expected behavior}.

**Validates**: Requirement {R.N}, AC {R.N.M}

{Optional: a sentence or two of detail. Examples that should hold, examples that violate the property, edge cases.}

### Property 2: {Name}

*For any* {domain}, *the system should* {invariant}.

**Validates**: Requirement {R.N}, AC {R.N.M}

### Property 3: {Name}

*For any* {domain}, *the system should* {invariant}.

**Validates**: Requirement {R.N}, AC {R.N.M}

<!-- INSTRUCTION: Add as many properties as needed to cover the spec's correctness commitments. Each property should map to at least one AC; if you have ACs with no corresponding property, that's a signal the design is under-specifying. -->
