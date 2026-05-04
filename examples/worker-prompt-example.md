# Worker Prompt — Example

A sanitized worker prompt showing every section of the template in use. Based on a real prompt that shipped in a knowledge-engineering project.

For the blank template, see `templates/WORKER_PROMPT.template.md`. For guidance on writing prompts, see `docs/WORKER_SESSIONS_GUIDE.md`.

---

# Feature X Phase 3 — Validation Scripts

**Work Item**: Feature X (Portfolio Project — sanitized work sample)
**Phase**: P3 of 8 (Validation Scripts)
**Goal**: Create 3 Python scripts that demonstrate the knowledge engineering pipeline's tooling layer — reference-doc generation, metadata tracking, and SQL validation.
**Session scope**: ~4-6 hours.
**Depends on**: None (can run in parallel with Phase 4 and Phase 6).
**Blocks**: Phase 5 (property tests import these scripts).

## Files to read FIRST (pre-flight)

1. `docs/FEATURE_X_UPDATE_PLAN.md` — the master plan. Read the Phase 3 section.
2. `framework/scripts/validate_steering.py` — the existing validation script. Match its style: argparse CLI, `--help` flag, docstrings, `ValidationResult` named tuple pattern, `print_results()` summary.
3. `docs/SANITIZATION_CHECKLIST.md` — run the automated check after every new file.
4. `domains/postgresql/reference/enhanced-docs/pg_stat_activity.md` — example reference-doc structure. Your scripts parse and generate this format.
5. `sql-generation/engine/sql_engine.py` — the existing SQL engine. The metadata validator integrates with this.
6. `.kiro/specs/portfolio-project/design.md` — the spec's "SQL Generation Engine Interface" section defines the `validate_sql()` and `get_view_columns()` methods.

## Existing Data Available (do NOT re-derive)

- `framework/templates/enhanced-doc.md` — the reference-doc template. Use it as the output format for Task 1; do not invent a new format.
- `domains/postgresql/reference/enhanced-docs/*.md` — 5 existing reference docs. Use them as positive examples and for integration testing in Task 3.
- `framework/scripts/validate_steering.py` — already provides a `ValidationResult` named tuple and a `print_results()` function. Import or copy the pattern; do not design a new one.

## Tasks

### Task 1: `framework/scripts/generate_enhanced_doc.py`

**Purpose**: Generates reference docs from source metadata. Demonstrates the bottom-up knowledge pipeline — the agent's knowledge is derived from the actual system, not from potentially outdated documentation.

**Interface**:

```
python generate_enhanced_doc.py --source pg_catalog --view pg_stat_activity --output domains/postgresql/reference/enhanced-docs/
python generate_enhanced_doc.py --source prometheus --metric inference_latency --output domains/mlops-serving/reference/enhanced-docs/
python generate_enhanced_doc.py --help
```

**Steps**:

1. Accept `--source` (pg_catalog, prometheus, ci_api), `--view` or `--metric` (name), `--output` (directory).
2. For `pg_catalog` source: read column metadata from a built-in JSON schema (hardcoded for the 5 PostgreSQL views documented in the project).
3. For `prometheus` source: read metric metadata from a built-in JSON schema (hardcoded for the 4 serving metrics).
4. Generate a reference doc following `framework/templates/enhanced-doc.md`.
5. Include: view/metric context, column definitions with `⏭️ GENERATED` validation status, placeholder troubleshooting scenarios, related views, glossary.
6. Print summary: "Generated reference doc for {name} with {n} columns".

**Expected output**: `framework/scripts/generate_enhanced_doc.py`.

### Task 2: `framework/scripts/track_metadata.py`

**Purpose**: Tracks documentation coverage per metric/view. Reports which metrics have reference docs, query catalogs, and their validation status.

**Interface**:

```
python track_metadata.py --domain postgresql
python track_metadata.py --domain mlops-serving --format json
python track_metadata.py --all
python track_metadata.py --help
```

**Steps**:

1. Accept `--domain` (postgresql, mlops-pipeline, mlops-serving) or `--all`, optional `--format` (table, json).
2. Scan the domain directory for:
   - Reference docs in `reference/enhanced-docs/` → extract view/metric names.
   - Query catalogs in `reference/query-catalogs/` → extract view/metric names.
   - Steering files in `steering/always/` → extract metric references.
   - Transformation models in `transformations/models/` → extract model names.
3. For each metric/view, report: `has_reference_doc`, `has_query_catalog`, `has_transformation_model`, `referenced_in_steering`, `validation_status` (extracted from the reference doc if it exists).
4. Print a coverage summary table and overall coverage percentage.
5. With `--format json`, output machine-readable JSON.

**Expected output**: `framework/scripts/track_metadata.py`.

### Task 3: `sql-generation/engine/metadata_validator.py`

**Purpose**: Validates generated SQL column references against reference-doc metadata. Prevents the SQL engine from generating queries that reference non-existent columns.

**Interface** (Python class, not CLI):

```python
class MetadataValidator:
    def __init__(self, reference_docs_path: str):
        """Load column metadata from reference docs."""

    def validate_sql(self, sql: str, target_view: str) -> ValidationResult:
        """Validate that all column references in SQL exist in the target view's reference doc."""

    def get_view_columns(self, view_name: str, view_type: str = "all") -> list[ColumnDef]:
        """Return column definitions from reference docs.
        view_type: 'all' (default), 'internal' (detailed), 'external' (public subset)
        """

    def suggest_alternatives(self, invalid_column: str, view_name: str) -> list[str]:
        """Suggest valid column names similar to an invalid reference."""
```

**Steps**:

1. `__init__`: parse all reference docs in the given path. Build a column index: `{view_name: {column_name: ColumnDef}}`.
2. `validate_sql`: extract column references from SQL (simple regex: word after SELECT, WHERE, ORDER BY, GROUP BY, JOIN ON). Check each against the column index. Return `ValidationResult` with status (VALID/INVALID), invalid columns list, and suggestions.
3. `get_view_columns`: return columns for a view. If `view_type="external"`, return only columns marked as public/external in the reference doc. If `view_type="internal"`, return all columns.
4. `suggest_alternatives`: use `difflib.SequenceMatcher` to suggest valid column names when an invalid one is referenced.

**Data classes**:

```python
@dataclass
class ColumnDef:
    name: str
    data_type: str
    description: str
    validation_status: str  # "validated", "pending", "generated"
    is_external: bool

@dataclass
class ValidationResult:
    status: str  # "VALID" or "INVALID"
    sql: str
    target_view: str
    invalid_columns: list[str]
    suggestions: dict[str, list[str]]
    valid_columns_used: list[str]
```

**Reference-doc parsing**: parse the column definitions section of each reference doc. Look for the table or list of columns with name, type, description, and validation status. The parser should be tolerant of minor formatting variations.

**Expected output**: `sql-generation/engine/metadata_validator.py`.

### Task 4: Verify and report

1. Run `python framework/scripts/generate_enhanced_doc.py --help` and confirm it prints help text.
2. Run `python framework/scripts/generate_enhanced_doc.py --source pg_catalog --view pg_stat_activity --output /tmp/` and confirm a valid reference doc is produced.
3. Run `python framework/scripts/track_metadata.py --domain postgresql` and record the coverage percentage.
4. Write a small ad-hoc test for `MetadataValidator` that validates one good SQL string (returns VALID) and one SQL string with an invalid column (returns INVALID with a suggestion).
5. Run the sanitization check:
   ```
   grep -rn -i -e "{prohibited-term-1}" -e "{prohibited-term-2}" -e "{prohibited-term-3}" --include="*.py" framework/ sql-generation/
   ```
   Confirm zero matches. (The `{prohibited-term-N}` tokens are placeholders — in a real worker prompt, the coordinator fills in the list of project-specific prohibited terms, e.g., internal codenames, private URLs, proprietary service names. Left as placeholders here because the specific terms are project-specific and would leak source-project detail if named.)

## Output Files

| File | Action |
|------|--------|
| `framework/scripts/generate_enhanced_doc.py` | Create |
| `framework/scripts/track_metadata.py` | Create |
| `sql-generation/engine/metadata_validator.py` | Create |

## Completion Criteria

- [ ] All 3 scripts created with docstrings and type hints.
- [ ] `generate_enhanced_doc.py` runs with `--help` and generates a valid reference doc for `pg_stat_activity`.
- [ ] `track_metadata.py` runs with `--help` and produces a coverage report for the `postgresql` domain.
- [ ] `metadata_validator.py` correctly validates SQL against `pg_stat_activity` columns.
- [ ] `metadata_validator.py` correctly rejects SQL with non-existent columns and suggests alternatives.
- [ ] Sanitization check passes (zero prohibited terms).
- [ ] No external dependencies beyond the Python standard library.

## What NOT to do

- Do NOT invent a new reference-doc format. Use `framework/templates/enhanced-doc.md` as the exact template.
- Do NOT introduce external dependencies. Standard library only (argparse, json, pathlib, dataclasses, difflib, re).
- Do NOT use shell heredocs (`cat > file << 'EOF'`) — use `fsWrite` and `fsAppend` instead.
- Do NOT use `python3 -c` with multi-line scripts — write a `.py` file and run it.
- Do NOT run long scripts via `executeBash` — use `controlBashProcess` with action `"start"`, or ask the owner to run in their native terminal.

## When done, report back with

1. List of files created with line counts.
2. Sample output from each script's `--help` (for the two CLI scripts).
3. Sample output from `generate_enhanced_doc.py --source pg_catalog --view pg_stat_activity` (first 30 lines of the generated doc).
4. The result of the sanitization check (grep output, expected to be empty).
5. Any unresolved items or design questions for the coordinator.
6. Suggested next action (likely: "Phase 5 property tests can now use these scripts").
