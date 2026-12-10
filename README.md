# Personal AI Skills Repository

A centralized collection of reusable AI skills, workflows, and operating methodologies.

This repository is intended to maintain, organize, improve, and version-control skills independently, while keeping them accessible from one place.

## Repository Structure

```text
project-engineering-continuity/
│
├── README.md
│
└── skills/
    ├── project-engineering-continuity/
    │   ├── SKILL.md
    │   └── CHANGELOG.md
    │
    ├── python-data-analysis/
    │   ├── SKILL.md
    │   └── CHANGELOG.md
    │
    └── ...
```

Each skill has its own directory and its own version history.

## Available Skills

| Skill | Description | Current Version |
|---|---|---|
| Project Engineering & Continuity | A methodology for planning, executing, verifying, and maintaining continuity across long-running projects and multiple AI conversations, with a general-purpose workflow for tabular-data reconnaissance, profiling, specification, preparation, and validation. | 1.2.0 |

The current version of each skill is maintained in its respective `SKILL.md` file.

## Versioning Strategy

This repository uses independent versioning for each skill.

A change to one skill does not require changing the version number of another skill.

Each released skill version is identified by a Git tag using this naming convention:

```text
<skill-name>-v<major>.<minor>.<patch>
```

For example:

```text
project-engineering-continuity-v1.0.0
project-engineering-continuity-v1.1.0
python-data-analysis-v1.0.0
excel-data-validation-v1.0.0
```

### Version Numbering

This repository follows Semantic Versioning:

- **Major:** Significant changes that may break compatibility with previous versions.
- **Minor:** New capabilities or substantial improvements that remain compatible with the existing approach.
- **Patch:** Corrections, clarifications, and small improvements that do not materially change the skill's behavior.

### Version History

Git tags preserve the exact repository snapshot associated with each skill release.

A skill's previous versions can be accessed independently using its release tags.

For example:

- `project-engineering-continuity-v1.0.0`
- `project-engineering-continuity-v1.1.0`
- `project-engineering-continuity-v1.2.0`

The version of another skill does not need to change when Project Engineering & Continuity is updated.

Never move or overwrite a published version tag. Create a new version tag for every subsequent release.

## How to Use a Skill

1. Open the relevant skill directory.
2. Read its `SKILL.md` file.
3. Use the skill instructions in the appropriate AI environment.
4. Refer to its `CHANGELOG.md` when you need to understand what changed between versions.

If the AI environment supports custom skill installation, the skill can be installed through that mechanism. Otherwise, its file can be attached or its instructions can be provided directly in a conversation.

## Updating a Skill

When improving an existing skill:

1. Inspect the relevant skill's `SKILL.md`, its `CHANGELOG.md`, and the root `README.md`.
2. Modify only the relevant skill's `SKILL.md` unless another file is explicitly affected.
3. Update that skill's `CHANGELOG.md` and update the root `README.md` when its current version or description changes.
4. Review the complete diff and run appropriate checks.
5. Commit the changes to Git.
6. Create a new skill-specific annotated version tag.
7. Push the commit and tag to GitHub only after explicit authorization.

Do not increment the version of unrelated skills.

## Design Principles

- One central repository for reusable AI skills.
- Independent versioning for every skill.
- Clear separation between different skills.
- Historical versions preserved through Git.
- Meaningful change records.
- No unnecessary documentation or duplicated historical files.
- Published versions should remain identifiable and reproducible.

## Repository

GitHub: [https://github.com/ahmdnz/project-engineering-continuity](https://github.com/ahmdnz/personal_ai_skills)
