# Data Preparation and Validation Workflow

Use when a project inspects, validates, transforms, or prepares structured tabular data. Applies to both modes: ARCHITECT discovers the data, establishes meaning, defines approved rules, and designs the process; EXECUTOR inspects actual files, implements the agreed process, validates it, and delivers traceable output.

This is format-general: use format-specific readers first, then move to a consistent tabular representation for shared profiling. Do not assume JSON is already tabular.

## 1. Format reconnaissance

Detect the real format from the content, not only the extension. Supported: Excel (`.xlsx`, `.xls`), CSV, JSON, Parquet.

| Format | Inspect before treating it as a table |
|---|---|
| Excel | Sheets (visible/hidden), dimensions, headers, merged cells, formulas, blank or formatted ranges, relationships between sheets |
| CSV | Encoding, delimiter, quoting, line endings, header presence, decimal/thousands conventions, malformed rows |
| JSON | Top-level structure, records vs nested objects, arrays, inconsistent keys, whether flattening is required |
| Parquet | Schema, column types, row count, metadata, logical-type compatibility |

Do not assume the first sheet or first row is the dataset. Do not flatten nested JSON before the intended record grain is established. Do not silently accept a guessed encoding or delimiter when unsure. Record only reconnaissance details that affect the task.

## 2. Input reconnaissance

Establish: source files and the selected sheet/table/record path; data grain (what one row represents); actual dimensions; column names including duplicate or blank headers; inferred physical types; structural irregularities; whether sources must be joined; expected output grain and format.

Never modify source data. Work on an in-memory copy or write to a separate location; overwrite a source only with explicit approval and a clear recovery path. If the file is large, confidential, or unsuitable for upload, give the user a local diagnostic script and ask for a compact report.

## 3. Profiling

Match depth to risk and complexity. Consider: row/column counts; types; missing counts and percentages; distinct counts and categories; duplicate rows and candidate-key duplicates; numeric ranges and suspicious values; date parsing coverage and formats; whitespace, encoding, and text patterns; boolean/categorical inconsistencies; outliers that may be valid; cross-column consistency.

Show a few representative records when they help establish meaning; do not dump whole datasets. Profiling identifies patterns; it does not authorize business transformations, and a statistical anomaly is not an invalid record without an agreed rule.

## 4. Business rule discovery

Technical inspection cannot establish business meaning. Ask focused questions where the answer affects correctness: what each field means; what one row represents; which columns identify a record; which are required and when; which values or combinations are valid; whether duplicates are errors, repeated events, or legitimate; whether missing values have distinct meanings; which columns drive calculations, joins, or validation; which must appear in the output; what happens to invalid records.

Do not infer company policy from column names, value frequencies, samples, or a previous project's rules. If an unresolved rule materially affects results, stop that transformation and ask.

## 5. Data specification

Before non-trivial preparation, write a column-level spec proportionate to the task: a concise table in chat, or an optional `DATA_DICTIONARY.md` if it will be reused.

| Attribute | Meaning |
|---|---|
| Column name | Source and/or canonical name |
| Business meaning | What the field represents |
| Expected type | Logical type, distinct from raw storage type |
| Requiredness | Required, optional, or conditional |
| Missing-value policy | Approved handling |
| Duplicate policy | Whether uniqueness applies, and at what grain |
| Normalization | Approved text, date, numeric, or category normalization |
| Validity conditions | Allowed values, ranges, formats, relationships |
| Output inclusion | Whether it appears in the prepared output |
| Dependency role | Whether it supports calculations, joins, or validation |
| Invalid-data action | Reject, exclude, preserve, flag, or other approved action |

Do not drop a column early just because it is absent from the final output; it may be needed for a calculation, join, audit trail, or validation.

Missing-value policies (explicit, per field):
- `REJECT`: the affected input or record fails validation.
- `EXCLUDE ROW`: exclude only under an approved condition, and report it.
- `PRESERVE`: keep the value as missing.
- `IMPUTE`: fill only with an approved method and rationale.
- `CONDITIONAL`: handling depends on another field or condition.

Never use blanket `dropna()`, silently delete records, or replace missing values with zero without an approved rule. Missing, zero, unknown, not applicable, and not yet recorded are not interchangeable.

## 6. Preparation design

Design clear, testable stages (a guide, not a requirement to make one function per stage):

1. Read the selected source with format-specific logic.
2. Preserve an unchanged source representation or reliable source reference.
3. Normalize (approved technical normalization such as trimming whitespace).
4. Validate structure (columns, schema, types, grain).
5. Validate values (approved field-level and cross-field rules).
6. Transform (type conversions, calculations, joins, reshaping).
7. Route exceptions (retain, flag, reject, or exclude per the spec).
8. Build the output (approved fields, order, format).
9. Reconcile counts (input, accepted, rejected/excluded, output).
10. Report transformations, validation outcomes, warnings, unresolved issues.

Keep **technical validation** (can the data be read and represented as expected) distinct from **business validation** (do values satisfy approved domain rules). Never convert a technical parsing failure into a business default.

## 7. Implementation and traceability

- Keep original source values until they are no longer needed; add stable source-row IDs when safe.
- Track rejected and excluded records with reason codes or clear messages.
- Make transformations deterministic and repeatable where practical.
- Do not mutate shared source DataFrames in ways that obscure original values.
- Use explicit type conversions and surface conversion failures.
- Keep business rules out of generic utility functions.
- Separate readers, profiling, validation, transformation, and reporting only when that helps.
- Add abstractions, config layers, or dependencies only for concrete benefit.

A prepared output must not hide data loss: report input, output, rejected, and excluded counts and explain any difference.

## 8. Testing and acceptance

Derive tests from the data spec and task acceptance criteria: source and output schema, logical types, required and conditional fields, missing-value behavior, duplicate and key uniqueness, normalization results, boundary and invalid cases, cross-column rules, count reconciliation, output readability and schema stability, and repeatability where required. Test valid records and deliberately chosen invalid or boundary cases, not only the happy path.

Distinguish a successful read from successful validation, and successful validation from a correct business interpretation. A run without exceptions is not verification. When the user runs code locally, request the smallest evidence: summary counts, validation report, selected examples, or the specific traceback.

## 9. Diagnostic reports

For large, confidential, or local data, prefer a local diagnostic script over transferring the data. A compact report may include: filename and format, selected sheet/table/path, dimensions and grain, column names and inferred types, missing counts and percentages, distinct and duplicate counts, numeric/date summaries, a few representative examples (subject to confidentiality), and parsing warnings.

Exclude raw datasets, sensitive values, credentials, and unnecessary personal or company information; let the user decide what to share. Prefer one well-designed diagnostic run over repeated ad hoc snippets. Keep scripts and reports task-specific unless reuse is demonstrated.

## 10. Delivery and documentation

At task closure, report as applicable: source inputs and data scope; agreed rules and unresolved assumptions; files and code created or changed; preparation steps; input, output, rejected, and excluded counts; validation checks and results; limitations and unverified cases; output location, format, and how to reproduce; next action.

`PROJECT_STATE.md` stays the only mandatory continuity file. Optional supporting documents, only when they improve reuse, traceability, or inspection efficiency, without duplicating the master file: `DATA_DICTIONARY.md` (field meanings), `PREPARATION_SPEC.md` (approved reusable transformation rules), `VALIDATION_REPORT.md` (a separately useful record of validation outcomes). Register them in the state file only if future work needs them.

## 11. Mandatory safeguards

These are the failure modes that make prepared data look right while being wrong. Silent row loss and zero-filling are covered in sections 5 and 7, so they are not repeated here.

- Never invent business rules or infer approval from data patterns. The data shows what is there, not what the business decided.
- Never treat a failed parse as a valid default. A technical failure carries no business meaning.
- Never assume JSON is flat or that a workbook has one relevant sheet. Structure decides the record grain.
- Never overwrite source data without explicit approval. Without the original, no later error can be traced.
- Never expose confidential source records unnecessarily. Share summaries, not rows.
- Never call data clean or valid without stating the checks performed. "Clean" with no checks behind it cannot be verified.
- Preserve enough provenance to explain where each prepared record came from.
- If an unresolved rule materially affects correctness, ask before applying it.

**Final rule:** preserve meaning and traceability before convenience. A smaller or cleaner output is not an improvement if it silently changes business meaning or loses records.
