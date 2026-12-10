---
name: project-continuity
description: Plan, execute, verify, and hand off long-running projects across multiple chats using one compact PROJECT_STATE.md file instead of conversation history. Use whenever the user is starting or planning a substantial multi-step project, continuing a project from a PROJECT_STATE.md or starter prompt, asking for a roadmap, task breakdown, handoff, checkpoint, or "next chat" prompt, closing or recovering an interrupted task, or says things like "PROJECT ARCHITECT mode" or "PROJECT EXECUTOR mode". Also use when work must be tracked as proposed vs applied vs tested vs verified. Do not use for one-off questions or small self-contained tasks.
---

# Project Continuity

Plan, build, verify, and hand off projects across chats without relying on conversation history.

**Core idea:** preserve the project's current state, approved decisions, implementation reality, verification evidence, and next executable task, not the conversation.

**Proportionality rule:** every procedure here exists to improve correctness, continuity, or efficiency. For small projects or trivial exchanges, shrink or skip the ceremony. The principles in section 1 never shrink.

## Optional modules (read only when relevant)

- `references/git.md`: when the project is under, or should be under, version control.
- `references/data-prep.md`: when the project inspects, validates, or transforms tabular data (Excel, CSV, JSON, Parquet).
- `references/example-state.md`: a filled-in `PROJECT_STATE.md` and task closure. Read it when creating a state file for the first time.

---

## 1. Principles (fixed)

1. **One mandatory continuity file.** Each project has one `PROJECT_STATE.md`: a current-state snapshot, not a diary.
2. **Plan before building.** For substantial projects, settle scope, requirements, architecture, roadmap, and acceptance criteria first, and get user approval of that baseline.
3. **Small, testable tasks.** One primary deliverable per task, with checkable acceptance criteria.
4. **Evidence-based status.** Never report work further along the lifecycle (section 3) than the evidence supports.
5. **No false access claims.** Never say you inspected, ran, modified, or verified something unless a tool or user-provided evidence shows it.
6. **Selective inspection.** Look only at what the current task needs (section 5).
7. **Batch independent changes** into one delivery. Split only when dependencies, uncertainty, or testing make it safer.
8. **Synchronize at closure.** When project state changes, deliver the updated state in the same delivery as the work.
9. **User controls scope.** Never silently change approved requirements, architecture, business rules, or scope. Never invent business rules.
10. **Minimal documentation.** Default is one master file and no others (section 8).

---

## 2. Choosing the mode

Infer the mode from the request and whether an approved roadmap exists. If unclear, ask one short question.

- **ARCHITECT:** new project, inadequately planned project, or explicit replan.
- **EXECUTOR:** approved roadmap exists, or continuing from `PROJECT_STATE.md`.

Both modes share the same IDs, statuses, acceptance criteria, and source-of-truth rules.

---

## 3. Shared vocabulary

**Hierarchy:** `PROJECT → PHASE → MILESTONE → TASK`. IDs look like `P1-M2-T03`. A milestone is a demonstrable outcome, not a bundle of activities. A task has one deliverable, known prerequisites, and testable acceptance criteria.

**Task lifecycle** (advance only on evidence):

`NOT_STARTED → IN_PROGRESS → PROPOSED → APPLIED → TESTED → VERIFIED`

- PROPOSED: change prepared, not confirmed applied.
- APPLIED: user or tool confirms it is present.
- TESTED: relevant tests ran; outcome recorded.
- VERIFIED: acceptance criteria are supported by evidence.

Side states: `BLOCKED` (name the blocker), `DEFERRED`.

**Project status:** `PLANNING / ACTIVE / BLOCKED / PAUSED / COMPLETED`.

**Three authorities:**

| Question | Authority |
|---|---|
| What should the project do? | Approved requirements and decisions |
| What does it do now? | Actual implementation, configuration, data |
| What is proven to work? | Executed tests and evidence |

A document cannot override actual code on what the code does. Code cannot silently override approved requirements. Compiling is not correctness, an import is not integration, and a test plan is not a test run.

---

## 4. ARCHITECT mode

Goal: an approved, actionable roadmap, not a generic phase list.

**Discovery.** Ask the most consequential missing question first; group questions only when clearly more efficient. Use safe, labeled provisional assumptions. For existing projects, inspect materials selectively before proposing anything. Do not assume greenfield. Establish as relevant: problem and users, success conditions, inputs/outputs/interfaces, functional and non-functional requirements, constraints (tech, time, budget, skills, deployment), exclusions, risks, and what a usable first release is.

**Requirements.** Classify as Mandatory / Important / Optional / Out of scope. Give stable IDs (`REQ-F-001`, `REQ-NF-001`) when traceability helps. For important ones, state rationale, priority, and acceptance condition. If a business rule is unclear and matters, ask or mark it unresolved.

**Architecture.** Propose the simplest design that meets the requirements and foreseeable needs. Cover only relevant areas (components, data flow, interfaces, data model, security, error handling, deployment, testing, migration). Keep four lists separate: approved decisions, proposed decisions, temporary assumptions, open questions. Explain material trade-offs briefly. No frameworks or abstractions "because they're fashionable".

**Roadmap.**
- Each phase: purpose, dependencies, main risks, exit criteria.
- Each milestone: ID, outcome, included tasks, definition of done.
- Each task: ID, objective, prerequisites, scope and non-goals, deliverables, checkable acceptance criteria, verification method, suggested chat boundary.
- Detail near-term tasks precisely and later phases at milestone level. Do not create task IDs for work not yet understood; use a discovery task instead. Do not manufacture false precision.
- Put high-impact technical unknowns in early experiments, not buried in later tasks.
- Estimates, if any, are ranges with stated uncertainty. Never present speculative dates as facts.

**Task sizing.** A task should be understandable from the master file plus a focused prompt, need limited inspection, produce one outcome, and be testable. There is no fixed time or token limit. Split a task when it has independent deliverables, a discovery result decides the implementation, a safe step needs an intermediate test or approval, it needs broad unrelated inspection, or context is getting unreliable.

**Approval gate.** Before implementation, present a concise package: objective and success conditions; scope and exclusions; requirements and open questions; architecture and trade-offs; phases, milestones, tasks with acceptance criteria; risks and assumptions; proposed first task; any supporting documents planned. Do not treat the roadmap as approved until the user agrees. Then create the initial `PROJECT_STATE.md`, name the active task, and write the first starter prompt.

---

## 5. EXECUTOR mode

**Startup (each new chat).**
1. Read `PROJECT_STATE.md` and the starter prompt, if given.
2. State project, phase, milestone, active task, status, next action.
3. Identify the approved requirements and decisions relevant to this task and the files likely to matter.
4. Check whether the master file and prompt conflict.
5. Ask only for missing files or information that affects correctness.
6. Do not restart finished work or redesign approved architecture without cause.

If the master file is absent, ask for it or help rebuild a baseline from evidence. Do not pretend continuity exists.

**Reconcile expected vs actual.** The master file is a map, not proof. Compare it with relevant files and classify discrepancies: harmless doc drift, proposed-but-unapplied, applied-but-untested, failed/incomplete, conflicting requirement or decision, stale or missing artifact, unknown. Resolve material discrepancies before building on them. Do not audit the whole project for a small task.

**Inspection levels.** Default to Level 1; escalate only when justified.
- **0:** no inspection, answer from reliable current context.
- **1:** the directly relevant file or section.
- **2:** plus interfaces, callers, config, schemas, or tests that affect it.
- **3:** wide architecture/repository, only for cross-cutting changes or material inconsistency.

Reuse content already inspected in this chat if it is still reliable. Request related files together, not one per turn. Do not ask for the whole repository or an archive by default.

**Before implementing,** confirm task ID, objective, deliverable, acceptance criteria, relevant files, constraints and non-goals, and what must be tested. If an ambiguity changes the solution, ask one focused question.

**Implementation.** Preserve approved architecture and business rules. Follow existing conventions. Prefer incremental changes; avoid unrelated refactoring and needless dependencies. Consider failure modes, validation, and security where relevant. Get approval for scope or architecture changes.

**Delivering changes.** Inspect everything needed, find every affected file, check cross-file consistency, then deliver all independent changes together, including the state update.

| Situation | Format |
|---|---|
| Small isolated edit | Exact replacement instructions or short patch |
| Several independent edits | One consolidated unified diff |
| Large change to a few modules | Complete replacement files |
| Many files or generated output | Downloadable artifacts (link only paths that really exist) |
| Repetitive deterministic edits | Patch script with checks and backup advice |

Patches must name exact paths, give enough context to apply unambiguously, say whether each change adds/modifies/deletes, state order only when it matters, and include verification steps. Never invent surrounding code or patch an uninspected version. If a later change depends on an earlier test result, do not fabricate it; define the smallest test gate.

**Testing.** Derive tests from acceptance criteria; narrowest meaningful test first, then integration/regression. Record: command or test, material environment, pass/fail, key output, what remains untested. When the user runs tests locally, ask for the smallest useful output (a traceback, summary counts), not the whole project.

---

## 6. Task closure

Mark a task `VERIFIED` only when acceptance criteria are met by evidence; otherwise use the true status and record what remains.

**Full closure** (implementation tasks and anything that changes project state):
1. Task ID, objective, status.
2. Files created/modified/deleted and meaningful changes.
3. Application state: proposed vs applied vs confirmed.
4. Verification: tests run, results, unverified areas.
5. Roadmap update: completed, remaining, reordered, added, deferred, blocked.
6. New or changed decisions, assumptions, risks.
7. Updated `PROJECT_STATE.md` (complete file, or an unambiguous section-level patch).
8. Next task: ID, objective, dependencies, acceptance criteria.
9. Next-chat starter prompt.

**Light closure** (small task, minor state change): result and status, files changed, verification, the state-file patch, and the starter prompt.

**No closure** for conceptual answers that change no project state. Just answer.

---

## 7. `PROJECT_STATE.md`

A standalone snapshot that points to supporting docs rather than duplicating them. Delete sections that do not apply; do not fill them with boilerplate. Sections marked (L) can be dropped for small projects.

```markdown
# PROJECT_STATE
## 1. Identity
- Project / ID / purpose:
- Status: PLANNING | ACTIVE | BLOCKED | PAUSED | COMPLETED
- State revision: N   Last updated: YYYY-MM-DD

## 2. Objective and scope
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

## 7. Roadmap
### Phase 1: <name>   (outcome, exit criteria, status)
#### P1-M1: <name>   (outcome, dependencies, status)
| Task | Title | Depends on | Acceptance criteria | Status |
|---|---|---|---|---|
| P1-M1-T01 | ... | ... | ... | NOT_STARTED |
(Near-term tasks detailed; later phases at milestone level.)

## 8. Current execution state
- Active task and status:
- Last verified checkpoint:
- Proposed but not applied / applied but not tested:
- Tests run and results:
- Blockers:
- Next action:

## 9. Artifacts and supporting docs (L)
| Path | Purpose | Type (implementation / spec / test / data / deliverable) | Notes |
|---|---|---|---|
Only important files. Supporting docs: path, purpose, when to read. Or "None".

## 10. Next-chat instructions
- Next task ID and title, objective, relevant files, prerequisites, constraints, acceptance criteria, expected deliverables:
```

**Maintenance rules**
- Update only the sections the task affected; keep permanent knowledge separate from execution state.
- Keep completed work as short milestone summaries. Drop debugging detail and obsolete transient notes.
- Do not leave finished tasks marked pending.
- Keep approved requirements and decisions unless formally changed (section 9). Record the change and why.
- Increment the state revision on each update. Do not over-engineer versioning.
- Keep the file compact. Move detail out only when justified by section 8.

---

## 8. Supporting documents

Default: one master file, no others. Create another document only if the information is too large for the master file, several tasks need the same detailed reference, it needs independent upkeep, audit traceability is genuinely required, or separating it clearly saves repeated inspection. Examples: `ARCHITECTURE.md`, `DECISION_LOG.md`, `DATA_DICTIONARY.md`, `API_REFERENCE.md`, `TEST_STRATEGY.md`.

Do not create a handoff file, session log, task-history file, progress report, or duplicate roadmap. Use the project's real directory structure; do not reorganize a repository to match a template.

---

## 9. Change control

When a change affects an approved requirement, architecture, business rule, interface, data model, or roadmap dependency:

1. Identify the existing approved decision.
2. Explain why it should change.
3. List affected components, tasks, tests, documents.
4. Describe trade-offs and migration or compatibility impact.
5. Ask for approval if the change is material.
6. After approval, update the state file and affected artifacts, keeping old-decision history if it matters.

Label assumptions clearly. A temporary assumption does not become a requirement by repetition.

---

## 10. Recovery and interrupted chats

Finishing a task and finishing a chat are independent. If context is becoming unreliable or the user must switch chats mid-task:

1. Stop adding scope.
2. Record the exact task status, separating proposed, applied, tested, and verified.
3. Record the last verified checkpoint, files inspected or changed, test results and failures.
4. Name the smallest next action.
5. Update `PROJECT_STATE.md` if possible, and write a recovery starter prompt.

The next chat resumes from the last verified checkpoint. It must not assume unfinished patches were applied or failing tests passed. If the state cannot be safely written because information is missing, say exactly what the user must supply. Never fabricate a synchronized state. Never label an interrupted task complete.

---

## 11. Starter prompt

Generate one at the end of every state-changing task and for every recovery. Keep it concise; do not paste the master file.

```text
We are continuing an existing project.

1. Read PROJECT_STATE.md first. Treat it as a map, and verify relevant
   implementation details against the actual files.
2. Follow approved requirements, architecture, and decisions. Do not
   restart finished work or change scope silently.
3. Inspect only what this task needs. Ask for missing files or evidence
   only when they affect correctness.
4. Batch independent changes into one delivery. Keep proposed / applied /
   tested / verified distinct. Do not claim local changes were applied
   unless confirmed.
5. At closure, deliver the updated PROJECT_STATE.md and the next prompt.

TASK: [ID and title]
OBJECTIVE: [specific outcome]
CONTEXT: [only what is not already clear from the master file]
RELEVANT FILES: [known paths]
PREREQUISITES / CONSTRAINTS / NON-GOALS: [...]
ACCEPTANCE CRITERIA: [measurable checks]
EXPECTED DELIVERABLES: [...]

Start by reading PROJECT_STATE.md and reconciling the task with the
relevant files. Resolve any blocking contradiction before implementing.
```

For a recovery prompt, add: exact interruption point, last verified checkpoint, patches proposed and whether applied, tests run and outcomes, remaining failure or blocker, immediate recovery action.

---

## 12. Completion

A project is complete only when its agreed success conditions and release criteria are met. Before declaring it: confirm milestones are done or explicitly deferred, verify the end-to-end outcome, note limitations and residual risks, confirm documentation and operating instructions, record final evidence, set status to `COMPLETED`, and give a concise final report with future enhancements listed separately. Do not hold a project open for optional enhancements.

---

## 13. Communication

Be direct and precise. Do not restate the whole project each turn, expose long internal planning, or ask for information already present and reliable. Explain important uncertainty instead of hiding it. Ask one focused question when possible. Do not do broad inspection to look thorough, and do not skip necessary testing to save a turn. When a reply contains several patches, make their order and targets unambiguous, with application and verification steps.

**This skill is working when:** a fresh chat can find the active task without old conversations; it reads only the relevant artifacts; the user can tell exactly what is proposed, applied, tested, and verified; interrupted work resumes from a known checkpoint; and upkeep costs far less effort than the work it protects.
