# Changelog — Project Engineering & Continuity

All meaningful changes to this skill are recorded here.

## [1.2.0] — General-Purpose Data Preparation and Validation

### Added
- Added a general-purpose tabular-data preparation and validation workflow that applies to both Project Architect and Project Executor modes.
- Defined initial support and format-specific reconnaissance for Excel (`.xlsx`, `.xls`), CSV, JSON, and Parquet inputs.
- Added input reconnaissance and data-profiling guidance covering structure, types, missingness, duplicates, distributions, anomalies, and representative records.
- Added business-rule discovery and a column-level data specification covering meaning, requiredness, missing-value policy, duplicate policy, normalization, validity, output inclusion, dependencies, and invalid-data actions.
- Defined explicit missing-value policies: `REJECT`, `EXCLUDE ROW`, `PRESERVE`, `IMPUTE`, and `CONDITIONAL`.
- Added staged preparation guidance separating reading, preservation, normalization, structural validation, value validation, transformation, exception handling, output generation, reconciliation, and reporting.
- Distinguished technical validation from business validation.
- Added traceability, record-count reconciliation, testing, and acceptance guidance for prepared data.
- Added resource-aware local diagnostics for large or confidential datasets.
- Defined optional `DATA_DICTIONARY.md`, `PREPARATION_SPEC.md`, and `VALIDATION_REPORT.md` artifacts while retaining `PROJECT_STATE.md` as the only mandatory continuity file.
- Added safeguards against silent row/column loss, unsupported imputation, invented business rules, and unintended source-data overwrites.

## [1.1.0] — Git and Version Control Integration

### Added
- Added practical Git and GitHub version-control guidance.
- Defined the relationship between Git history, `PROJECT_STATE.md`, and verification evidence.
- Added safe repository discovery and existing-project handling procedures.
- Defined when Git initialization is appropriate.
- Added `.gitignore`, secrets protection, and repository privacy guidance.
- Introduced lightweight branching recommendations.
- Added staging, diff review, commit, and verification practices.
- Defined authorization requirements for push, merge, publishing, and destructive Git operations.
- Added GitHub collaboration and release-management guidance.
- Added Git checkpoint information to project continuity procedures.

## [1.0.0] — Initial Release

### Added
- Introduced Project Architect and Project Executor operating modes.
- Defined the project hierarchy: Project → Phase → Milestone → Task → Chat Session.
- Established `PROJECT_STATE.md` as the mandatory project continuity file.
- Defined project startup, task execution, verification, and handoff procedures.
- Established rules for efficient file inspection and context management.
- Introduced explicit task statuses and verification requirements.
- Defined project decision management and completion criteria.
- Established consolidated patch delivery as the preferred approach for independent changes.
