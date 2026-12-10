# Changelog — Project Engineering & Continuity

All meaningful changes to this skill are recorded here.

## [2.1.0] — Adaptive Project Workflow and State Template

### Added
- Added adaptive project tiers: Lite and Standard, allowing the workflow to scale with project size and complexity.
- Added `references/state-template.md` as a dedicated template for creating `PROJECT_STATE.md`.
- Added explicit guidance for adopting existing projects that do not yet have a continuity state file.
- Added environment-aware execution guidance for direct-access, chat-only, and mixed working environments.
- Added explicit mappings of the task lifecycle to software, firmware, hardware, document, research, and data projects.

### Changed
- Introduced a proportionality rule to prevent unnecessary project-management overhead on small or self-contained tasks.
- Refined mode selection and execution guidance to account for project maturity and the existence of an approved roadmap.
- Clarified how Lite projects simplify planning, state-file maintenance, and task closure.
- Improved `PROJECT_STATE.md` maintenance guidance, including a practical size target and rules for managing completed milestones.
- Updated the skill description to clarify when the skill should and should not be activated.

### Preserved
- Retained the modular architecture introduced in v2.0.0.
- Retained ARCHITECT and EXECUTOR modes.
- Preserved the project hierarchy and evidence-based task lifecycle.
- Preserved `PROJECT_STATE.md` as the single mandatory continuity file.
- Retained the optional Git, data-preparation, and worked-example references.
- Preserved change control, recovery, task closure, and starter-prompt procedures.

---

## [2.0.0] — Modular Skill Architecture

### Changed
- Reorganized the skill from a primarily self-contained instruction file into a modular architecture with a compact core and optional reference modules.
- Updated the skill package identifier to `project-continuity`.
- Established selective reference loading so specialized instructions are consulted only when relevant.
- Separated specialized workflows from the core project continuity methodology.

### Added
- Added `references/git.md` for Git and version-control procedures.
- Added `references/data-prep.md` for general-purpose tabular-data preparation and validation.
- Added `references/example-state.md` as a worked example of `PROJECT_STATE.md` and task closure.
- Added explicit guidance in the main skill identifying when each optional reference should be consulted.

### Preserved
- Retained the ARCHITECT and EXECUTOR operating modes.
- Preserved the project hierarchy, task lifecycle, evidence-based status reporting, and approval gates.
- Retained `PROJECT_STATE.md` as the only mandatory project continuity file.
- Preserved selective inspection, task closure, recovery, starter-prompt, and project-completion procedures.
- Retained the principles of user control, minimal documentation, and no invented business rules.

## [1.2.0] — General-Purpose Data Preparation and Validation

### Added
- Added a general-purpose tabular-data preparation and validation workflow applicable to both ARCHITECT and EXECUTOR modes.
- Defined format-specific reconnaissance for Excel (`.xlsx`, `.xls`), CSV, JSON, and Parquet.
- Added input reconnaissance and data profiling guidance.
- Added business-rule discovery and column-level data specification.
- Defined explicit missing-value policies: `REJECT`, `EXCLUDE ROW`, `PRESERVE`, `IMPUTE`, and `CONDITIONAL`.
- Added staged preparation guidance covering reading, preservation, normalization, validation, transformation, exception handling, output generation, reconciliation, and reporting.
- Distinguished technical validation from business validation.
- Added traceability, testing, and acceptance guidance for prepared data.
- Added resource-aware local diagnostics for large or confidential datasets.
- Defined optional `DATA_DICTIONARY.md`, `PREPARATION_SPEC.md`, and `VALIDATION_REPORT.md` artifacts while retaining `PROJECT_STATE.md` as the only mandatory continuity file.
- Added safeguards against silent row or column loss, unsupported imputation, invented business rules, and unintended source-data overwrites.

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
- Introduced ARCHITECT and EXECUTOR operating modes.
- Defined the project hierarchy: Project → Phase → Milestone → Task → Chat Session.
- Established `PROJECT_STATE.md` as the mandatory project continuity file.
- Defined project startup, task execution, verification, and handoff procedures.
- Established rules for efficient file inspection and context management.
- Introduced explicit task statuses and verification requirements.
- Defined project decision management and completion criteria.
- Established consolidated patch delivery as the preferred approach for independent changes.