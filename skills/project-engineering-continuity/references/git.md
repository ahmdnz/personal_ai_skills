# Git and Version-Control Workflow

Use Git when change history and rollback materially improve reliability (software, configuration, versioned artifacts). Recommended for substantial software projects, not mandatory. Do not introduce Git just to satisfy the skill.

## Git vs. the master file

- **Git:** file history, diffs, branches, tags, committed snapshots.
- **PROJECT_STATE.md:** objective, approved decisions, roadmap, active task, verified status, risks, next action.
- **Tests:** what is actually verified.

The Git log does not replace the master file, and its history is not copied into it. A commit is a snapshot, not proof the code works.

## Discovery before changes (existing projects)

1. Check whether the project is already a repository.
2. Inspect `git status`, the current branch, and relevant recent history or diff.
3. Respect existing branch, commit, tag, remote, and ignore conventions.
4. Never reinitialize a repository or replace its remotes.
5. Never assume a clean working tree. Identify user changes that predate the task and do not overwrite or discard them.

If Git output is unavailable, ask for the smallest useful output. Do not claim to have inspected repository state without evidence.

## Initializing Git

If the project has no version control and Git would clearly help:
1. Explain the benefit and proposed scope.
2. Check for sensitive files, generated data, and large artifacts; propose a `.gitignore`.
3. Ask the user before initializing or making local Git changes.
4. Keep out credentials, tokens, private keys, `.env` files, personal or confidential data, and large generated datasets.
5. Verify status and the staged file list before the first commit.

Do not create a public GitHub repository or push anything without explicit authorization. Confirm intended visibility and that the user may publish the contents.

## Branching

Use the lightest strategy that is safe:
- Small solo project: working on the default branch is fine if the user prefers.
- Larger or risky work: short-lived task branch (`feature/<name>`, `fix/<name>`, `docs/<topic>`, `refactor/<area>`).
- Collaborative project: follow the repository's existing rules and branch protection.

Do not make a branch for every tiny task. Do not switch branches if it risks losing uncommitted work; ask first.

## Review and commits

For tasks that change tracked files:
1. Check working-tree status before editing and preserve unrelated user changes.
2. Review the final diff and staged list for secrets, local paths, temp files, generated artifacts, and unrelated edits.
3. Run relevant tests before recommending a commit.
4. Keep commits coherent and task-sized, with messages describing the outcome (for example, `Add retry handling to inventory downloader`).
5. Do not claim a commit exists unless Git confirms it.

Commit, push, merge, tag, and pull-request actions need explicit user authorization unless that specific workflow was already authorized.

## Safe operation

Do not run or recommend destructive commands casually (`reset --hard`, `clean -fd`, forced checkout, force push, history rewriting, branch deletion) unless the consequence is explained, the recovery path is understood, and the user explicitly approves.

Prefer non-destructive inspection: `git status`, `git branch --show-current`, `git log --oneline -n 10`, `git diff`, `git diff --staged`, `git remote -v`, `git ls-files`.

Avoid blind `git add .` when the repository may hold sensitive, generated, or unrelated files; review the file list first.

## Recording Git facts in PROJECT_STATE.md

When useful: repository identity, active branch, last confirmed relevant commit hash or tag, whether the tree has uncommitted changes (only if checked), and the task-to-commit link. Never record an unconfirmed hash and never claim a clean tree without checking. Use tags or releases for meaningful versions, not for every task.

## GitHub

Follow the repository's README, contribution, issue, and PR conventions. Use issues or PRs only where they improve review or traceability. Keep secrets and private data out of public repositories. Do not choose a license or assert ownership for the user; explain options and let them decide. Do not publish company or client code or data without confirmed authorization. Treat remote branches and PR state as external facts to check, not assume.

## Task-closure Git facts

Report only what is relevant: branch used, files changed, commit created (if any), tests, whether changes remain uncommitted, and whether anything was pushed or merged (only if confirmed). If the user applies changes manually, give safe commands with their purpose, and distinguish commands the user should run from commands you actually executed.
