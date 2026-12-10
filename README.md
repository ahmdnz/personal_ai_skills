# Personal AI Skills Repository

A centralized collection of reusable AI skills designed to provide structured, consistent, and repeatable workflows across different projects and conversations.

Each skill is maintained independently, with its own instructions, version history, and optional reference materials.

**Repository:** [personal_ai_skills](https://github.com/ahmdnz/personal_ai_skills)

## Repository Structure

```text
personal_ai_skills/
│
├── README.md
│
└── skills/
    ├── project-engineering-continuity/
    │   ├── SKILL.md
    │   ├── CHANGELOG.md
    │   └── references/
    │       ├── git.md
    │       ├── data-prep.md
    │       ├── state-template.md
    │       └── example-state.md
    │
    ├── python-data-analysis/
    │   ├── SKILL.md
    │   └── CHANGELOG.md
    │
    └── ...
```

A skill may be a single instruction file or a modular package containing additional references. All files belonging to a skill are maintained and versioned together.

## Available Skills

| Skill | Description | Current Version |
|---|---|---:|
| **Project Engineering & Continuity** | A methodology for planning, executing, verifying, and maintaining continuity across long-running projects and multiple AI conversations. Includes ARCHITECT and EXECUTOR modes, adaptive project tiers, state management, and optional Git and data-preparation workflows. | **2.1.0** |

## Skill Architecture

Each skill has its own directory under `skills/`.

A skill may contain:

- `SKILL.md` — the primary instructions and operating methodology.
- `CHANGELOG.md` — the version history of that skill.
- `references/` — supplementary instructions, templates, examples, and specialized workflows.

Reference files are loaded when relevant rather than being treated as mandatory reading for every task.

**Important:** For modular skills, the complete directory is the distributable source package. Do not separate the main `SKILL.md` from the reference files it depends on.

## Versioning

Each skill follows Semantic Versioning:

`MAJOR.MINOR.PATCH`

- **MAJOR:** Incompatible changes to the skill's architecture, interface, core methodology, or usage contract.
- **MINOR:** Backward-compatible capabilities, workflows, modules, or significant improvements.
- **PATCH:** Backward-compatible corrections, clarifications, and minor refinements.

Skills are versioned independently. Updating one skill does not require changing the versions of other skills.

### Git Tags

Use the following convention for releases:

```text
<skill-directory-name>-v<major>.<minor>.<patch>
```

For example:

```text
project-engineering-continuity-v2.0.0
project-engineering-continuity-v2.1.0
python-data-analysis-v1.0.0
```

Tags identify releases of individual skills, not the entire repository.

Existing release tags must never be moved or overwritten.

## Using a Skill

1. Open the required skill directory.
2. Read its `SKILL.md`.
3. Follow the main instructions.
4. Read optional reference files when the main instructions direct you to them or when their subject is relevant.
5. Consult the skill's `CHANGELOG.md` to understand changes between versions.

For modular skills, keep the complete directory structure together when installing or distributing the skill.

## Updating a Skill

When modifying an existing skill:

1. Inspect its current `SKILL.md`, `CHANGELOG.md`, and relevant reference files.
2. Identify the scope and compatibility impact of the changes.
3. Update only the affected skill files.
4. Update that skill's `CHANGELOG.md`.
5. Update this root README when the skill's version, description, or repository structure changes.
6. Review the complete diff and validate the package structure.
7. Commit the changes with a clear, descriptive message.
8. Create an annotated tag for the skill release.
9. Push commits and tags only after the changes have been reviewed and authorized.

## Release and Distribution

The GitHub repository is the authoritative, readable source for each skill.

Packaged skill archives (such as `.skill` files) are distribution artifacts. They should be generated from the complete skill directory and can be attached to the corresponding GitHub Release.

Do not use a binary `.skill` archive as a replacement for the readable source files in the repository.

## Design Principles

- Independent versioning for each skill.
- Modular instructions where they improve maintainability and selective loading.
- Complete and reproducible skill packages.
- Clear separation between core instructions and optional references.
- Traceable changes through Git history and release tags.
- Minimal documentation without unnecessary duplication.
- Preserve existing repository conventions and release history.