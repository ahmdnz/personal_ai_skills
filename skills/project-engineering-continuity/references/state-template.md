# PROJECT_STATE.md template

Read this when creating a state file. Delete sections that do not apply; do not fill them with boilerplate. Lite projects keep only the sections marked (lite). Pair it with `example-state.md`, which shows a filled-in file.

```markdown
# PROJECT_STATE
## 1. Identity (lite)
- Project / ID / purpose:
- Status: PLANNING | ACTIVE | BLOCKED | PAUSED | COMPLETED
- State revision: N   Last updated: YYYY-MM-DD

## 2. Objective and scope (lite)
- Problem, users, desired outcome, measurable success conditions:
- Included:
- Excluded:

## 3. Requirements and constraints
- Mandatory / Important / Optional-future:
- Technical and operational constraints:

## 4. Architecture and implementation reality
- Approved architecture and main components:
- Technology and versions:
- Actual implementation status, and known differences from the approved design:

## 5. Decisions
| ID | Decision | Rationale | Status |
|---|---|---|---|
| DEC-001 | ... | ... | APPROVED / PROPOSED / SUPERSEDED |

## 6. Assumptions, open questions, risks
- Assumptions to validate:
- Open questions / decisions awaiting approval:
| ID | Risk or issue | Impact | Mitigation / next action | Status |
|---|---|---|---|---|

## 7. Roadmap (lite)
### Phase 1: <name>   (outcome, exit criteria, status)
#### P1-M1: <name>   (outcome, dependencies, status)
| Task | Title | Depends on | Acceptance criteria | Status |
|---|---|---|---|---|
| P1-M1-T01 | ... | ... | ... | NOT_STARTED |
(Near-term tasks detailed; later phases at milestone level.)

## 8. Current execution state (lite)
- Active task and status:
- Last verified checkpoint:
- Proposed but not applied / applied but not tested:
- Tests run and results:
- Blockers:
- Next action:

## 9. Artifacts and supporting docs
| Path | Purpose | Type (implementation / spec / test / data / deliverable) | Notes |
|---|---|---|---|
Only important files. Supporting docs: path, purpose, when to read. Or "None".

## 10. Next-chat instructions (lite)
- Next task ID and title, objective, relevant files, prerequisites, constraints, acceptance criteria, expected deliverables:
```
