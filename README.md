# Personal AI Skills Repository

A centralized collection of reusable AI skills, workflows, and operating methodologies.

This repository maintains, organizes, improves, and version-controls multiple skills independently while keeping them accessible from one place.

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
    │       └── example-state.md
    │
    ├── python-data-analysis/
    │   ├── SKILL.md
    │   └── CHANGELOG.md
    │
    └── ...
```

Each skill has its own directory and independent version history.

A skill may contain additional reference files when its architecture requires modular instructions. These files belong to that skill and are versioned together with it.

## Available Skills

| Skill | Description | Current Version |
|---|---|---|
| Project Engineering & Continuity | A methodology for planning, executing, verifying, and maintaining continuity across long-running projects and multiple AI conversations. Uses a modular core with optional references for Git, data preparation, and worked examples. | 2.0.0 |

The current version of each skill is maintained through its `SKILL.md`, `CHANGELOG.md`, and corresponding Git release tag.

## Versioning Strategy

This repository uses independent Semantic Versioning for each skill.

A change to one skill does not require changing the version number of another skill.

Each released skill version is identified by a Git tag using this naming convention:

```text
<skill-name>-v<major>.<minor>.<patch>
```

Examples:

```text
project-engineering-continuity-v1.0.0
project-engineering-continuity-v1.1.0
project-engineering-continuity-v1.2.0
project-engineering-continuity-v2.0.0
python-data-analysis-v1.0.0
excel-data-validation-v1.0.0
```

### Version Numbering

This repository follows Semantic Versioning:

- **Major:** Significant architectural, structural, or behavioral changes that may affect compatibility or how a skill is installed or used.
- **Minor:** New capabilities or substantial improvements that remain compatible with the existing approach.
- **Patch:** Corrections, clarifications, and small improvements that do not materially change the skill's behavior.

### Version History

Git tags preserve the exact repository snapshot associated with each skill release.

A skill's previous versions can be accessed independently using its release tags.

For example:

- `project-engineering-continuity-v1.0.0`
- `project-engineering-continuity-v1.1.0`
- `project-engineering-continuity-v1.2.0`
- `project-engineering-continuity-v2.0.0`

The version of another skill does not need to change when Project Engineering & Continuity is updated.

Never move or overwrite a published version tag. Create a new version tag for every subsequent release.

## How to Use a Skill

1. Open the relevant skill directory.
2. Read its `SKILL.md` file.
3. Follow its instructions in the appropriate AI environment.
4. Read additional reference files when the main skill instructs you to do so.
5. Refer to its `CHANGELOG.md` to understand changes between versions.

**Important for modular skills:** Keep the complete skill directory together when installing, distributing, or attaching it. Do not separate the main `SKILL.md` from its required reference files.

For Project Engineering & Continuity:

- `SKILL.md` contains the core operating methodology.
- `references/git.md` contains optional Git and version-control guidance.
- `references/data-prep.md` contains optional data preparation and validation guidance.
- `references/example-state.md` provides a worked example of project continuity documentation.

If the AI environment supports custom skill installation, use its supported installation mechanism with the complete skill package. Otherwise, provide the complete directory or package rather than only the main file.

## Updating a Skill

When improving an existing skill:

1. Inspect the current skill files and its `CHANGELOG.md`.
2. Understand the requested change and determine the appropriate version increment.
3. Modify only the relevant skill unless another skill is explicitly affected.
4. Update its `CHANGELOG.md`.
5. Update the root `README.md` when the skill's current version, description, or structure changes.
6. Review the complete diff and run appropriate checks.
7. Commit the changes to Git.
8. Create a new skill-specific annotated version tag.
9. Push the commit and tag to GitHub only after explicit authorization.

Do not increment the version of unrelated skills.

## Design Principles

- One central repository for reusable AI skills.
- Independent versioning for every skill.
- Clear separation between different skills.
- Modular instructions when they improve relevance and reduce unnecessary context.
- Complete skill packages with their required references.
- Historical versions preserved through Git.
- Meaningful change records.
- No unnecessary documentation or duplicated historical files.
- Published versions should remain identifiable and reproducible.

## Repository

GitHub: [personal_ai_skills](https://github.com/ahmdnz/personal_ai_skills)