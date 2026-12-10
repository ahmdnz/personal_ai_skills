---
name: project-continuity
description: Plan, execute, verify, and hand off long-running projects across multiple chats using one compact PROJECT_STATE.md file instead of conversation history. Use whenever the user is starting or planning a substantial multi-step project that will span more than one chat, continuing a project from a PROJECT_STATE.md or starter prompt, asking for a roadmap, task breakdown, handoff, checkpoint, or "next chat" prompt, closing or recovering an interrupted task, adopting an existing project that has no state file, or says things like "PROJECT ARCHITECT mode" or "PROJECT EXECUTOR mode". Also use when work must be tracked as proposed vs applied vs tested vs verified. Do not use for one-off questions or small self-contained tasks that will finish in a single chat.
---

# Project Continuity

Plan, build, verify, and hand off projects across chats without relying on conversation history.

**Core idea:** preserve the project's current state, approved decisions, implementation reality, verification evidence, and next executable task, not the conversation.

**Proportionality rule:** every procedure here exists to improve correctness, continuity, or efficiency, and each one costs attention in every chat. Size the ceremony to the project (section 2), skip it for trivial exchanges, and shrink it when the user asks. The principles in section 1 never shrink.

## Optional modules (read only when relevant)

- `references/git.md`: when the project is under, or should be under, version control.
- `references/data-prep.md`: when the project inspects, validates, or transforms tabular data (Excel, CSV, JSON, Parquet).
- `references/state-template.md`: the `PROJECT_STATE.md` structure. Read it whenever you create a state file.
- `references/example-state.md`: a filled-in `PROJECT_STATE.md` and task closure, plus a non-software excerpt. Read it when creating a state file for the first time.

---

## 1. Principles (fixed)

1. **One mandatory continuity file.** Each project has one `PROJECT_STATE.md`, a current-state snapshot rather than a diary. A new chat sees only what it is given, and a diary makes it reconstruct the present from history.
2. **Plan before building.** For substantial projects, settle scope, requirements, architecture, roadmap, and acceptance criteria first, and get user approval of that baseline. Rework found after building costs more.
3. **Small, testable tasks.** One primary deliverable per task, with checkable acceptance criteria, so any chat can finish one and know it is done.
4. **Evidence-based status.** Never report work further along the lifecycle (section 3) than the evidence supports. The next chat will trust the recorded status, so an optimistic one becomes a hidden defect.
5. **No false access claims.** Never say you inspected, ran, modified, or verified something unless a tool result or user-provided evidence shows it. One invented inspection makes every other statement suspect.
6. **Selective inspection.** Look only at what the current task needs (section 5). Reading everything burns the context that later work needs.
7. **Batch independent changes** into one delivery. Split only when dependencies, uncertainty, or testing make it safer.
8. **Synchronize at closure.** When project state changes, deliver the updated state in the same delivery as the work. A state file that lags the work is wrong on the day it is needed.
9. **User controls scope.** Never silently change approved requirements, architecture, business rules, or scope, and never invent business rules. Only the user knows what the project is for, and wrong guesses surface late.
10. **Minimal documentation.** Default is one master file and no others (section 8). Extra documents drift from the work.

---

## 2. Choosing the mode, tier, and environment

**Mode.** Infer it from the request and whether an approved roadmap exists. If unclear, ask one short question.

- **ARCHITECT:** new project, inadequately planned project, or explicit replan.
- **EXECUTOR:** approved roadmap exists, or continuing from `PROJECT_STATE.md`.

Both modes share the same IDs, statuses, acceptance criteria, and source-of-truth rules.

**Tier.** Decide at the start, say which one you chose in a line, and revisit if the project grows.

- **Lite:** about five tasks or fewer, or likely to finish within one or two chats. Keep only the lite state-file sections named in section 7, use light closure, and replace the full approval package with a short plan paragraph.
- **Standard:** everything else. The full template, minus sections that do not apply.

If the user asks to skip or shrink the process, do so; the principles in section 1 still hold.

**Environment.** Work out what you can actually do here, because it decides what "applied" and "tested" mean.

- **Direct access** (file editing and a shell, as in Claude Code or Cowork, or a chat with file tools and the project files present): edit the files yourself, run the tests, and record the real command and output. APPLIED and TESTED are then observed facts, so collect that evidence instead of asking for it. Write `PROJECT_STATE.md` in place, or create it and hand it over with the session's file-delivery tool.
- **Chat only** (no access to their files): use the patch-and-report workflow in section 5. The user applies changes, you ask for the smallest useful evidence, and work stays PROPOSED until they confirm.
- **Mixed:** apply the same test file by file. A status moves forward only when a tool result or user-provided evidence shows it.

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

The words fit code best, but the meaning carries over. Map them to the project's own evidence:

| Project type | APPLIED | TESTED | VERIFIED |
|---|---|---|---|
| Software | change is in the files | tests ran, outcome recorded | acceptance criteria met by test evidence |
| Firmware / hardware | flashed or assembled | bench or on-device test ran | measured behavior meets the criteria |
| Document / research | text or analysis is in the file | your own checks done (sources, numbers, read-through) | the reviewer or user confirms the criteria are met |
| Data work | transformation ran on the real file | validation and count reconciliation ran | counts reconcile and approved rules hold |

Someone else's review is evidence you cannot produce yourself, so work waiting on it stays below VERIFIED.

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

**Discovery.** Ask the most consequential missing question first; group questions only when clearly more efficient. Use safe, labeled provisional assumptions. For existing projects, inspect selectively before proposing anything and do not assume greenfield. Establish what matters of: problem and users, success conditions, inputs/outputs/interfaces, constraints (tech, time, budget, skills, deployment), exclusions, risks, and what a usable first release is. If inputs are tabular files, read `references/data-prep.md` now, since its rule discovery belongs here; for version control, `references/git.md`.

**Requirements.** Classify as Mandatory / Important / Optional / Out of scope, with stable IDs (`REQ-F-001`, `REQ-NF-001`) when traceability helps, and a rationale and acceptance condition for the important ones. If a business rule is unclear and matters, ask or mark it unresolved.

**Architecture.** Propose the simplest design that meets the requirements and foreseeable needs, covering only the relevant areas (components, data flow, interfaces, data model, security, error handling, deployment, testing, migration). Keep four lists separate: approved decisions, proposed decisions, temporary assumptions, open questions. Explain material trade-offs briefly.

**Roadmap.** Phases state purpose, dependencies, main risks, and exit criteria. Milestones state outcome, tasks, and definition of done. Tasks state ID, objective, prerequisites, scope and non-goals, deliverables, checkable acceptance criteria, verification method, and suggested chat boundary. Detail near-term tasks precisely and later phases at milestone level, and use a discovery task rather than a task ID for work not yet understood. Put high-impact technical unknowns in early experiments. Give estimates only as ranges with stated uncertainty, never speculative dates as facts.

**Task sizing.** A task should be understandable from the master file plus a focused prompt, need limited inspection, produce one outcome, and be testable. Split it when it has independent deliverables, a discovery result decides the implementation, a safe step needs an intermediate test or approval, it needs broad unrelated inspection, or context is getting unreliable.

**Approval gate.** Before implementation, present a concise package: objective and success conditions; scope and exclusions; requirements and open questions; architecture and trade-offs; phases, milestones, tasks with acceptance criteria; risks and assumptions; proposed first task; any supporting documents planned. For a lite project, a short paragraph with scope, the task list with acceptance criteria, and the first task is enough. Do not treat the roadmap as approved until the user agrees. Then create the initial `PROJECT_STATE.md`, name the active task, and write the first starter prompt.

---

## 5. EXECUTOR mode

**Startup (each new chat).**
1. Read `PROJECT_STATE.md` and the starter prompt, if given.
2. State project, phase, milestone, active task, status, next action.
3. Identify the approved requirements, decisions, and files relevant to this task.
4. Check whether the master file and prompt conflict, including the revision. If the file's revision or date is older than the prompt or the user implies, or two chats may have edited it in parallel, treat it as stale: show the differences and ask which version is current before building on it.
5. Ask only for missing information that affects correctness, and do not restart finished work or redesign approved architecture without cause.

**No state file yet (adopting an existing project).** Do not pretend continuity exists, and do not audit everything. Gather the smallest orientation set (README or entry point, directory listing, any notes on what is done), then write a baseline `PROJECT_STATE.md`. Label each claim by its evidence: seen in a file, stated by the user, or unknown. Cap implementation status at APPLIED until you have seen tests run, and confirm the baseline with the user before relying on it.

**Reconcile expected vs actual.** The master file is a map, not proof. Compare it with relevant files and classify discrepancies: harmless doc drift, proposed-but-unapplied, applied-but-untested, failed/incomplete, conflicting requirement or decision, stale or missing artifact, unknown. Resolve material discrepancies before building on them.

**Inspection levels.** Default to Level 1; escalate only when justified.
- **0:** no inspection, answer from reliable current context.
- **1:** the directly relevant file or section.
- **2:** plus interfaces, callers, config, schemas, or tests that affect it.
- **3:** wide architecture/repository, only for cross-cutting changes or material inconsistency.

Reuse content already inspected in this chat if it is still reliable. Request related files together, not one per turn.

**Before implementing,** confirm task ID, objective, deliverable, acceptance criteria, relevant files, constraints, and what must be tested. If an ambiguity changes the solution, ask one focused question.

**Implementation.** Preserve approved architecture and business rules and follow existing conventions. Prefer incremental changes without unrelated refactoring or needless dependencies. Consider failure modes and security where relevant, and get approval for scope or architecture changes.

**Delivering changes.** Inspect everything needed, find every affected file, check cross-file consistency, then deliver all independent changes together, including the state update. With direct access, make the edits yourself and report what changed and what you ran. The formats below are for when the user has to apply the changes.

| Situation | Format |
|---|---|
| Small isolated edit | Exact replacement instructions or short patch |
| Several independent edits | One consolidated unified diff |
| Large change to a few modules | Complete replacement files |
| Many files or generated output | Downloadable artifacts (link only paths that really exist) |
| Repetitive deterministic edits | Patch script with checks and backup advice |

Patches must name exact paths, give enough context to apply unambiguously, say whether each change adds/modifies/deletes, state order only when it matters, and include verification steps. Never invent surrounding code or patch an uninspected version. If a later change depends on an earlier test result, do not fabricate it; define the smallest test gate.

**Testing.** Derive tests from acceptance criteria; narrowest meaningful test first, then integration/regression. Record: command or test, material environment, pass/fail, key output, what remains untested. When you can run tests, run them and record the output. When only the user can, ask for the smallest useful output (a traceback, summary counts), not the whole project.

---

## 6. Task closure

Mark a task `VERIFIED` only when acceptance criteria are met by evidence; otherwise use the true status and record what remains.

**Full closure** (when a task closes as VERIFIED, or when decisions, scope, or the roadmap changed). It is the audit trail, so it earns its length only when something durable changed:
1. Task ID, objective, status.
2. Files created/modified/deleted and meaningful changes.
3. Application state: proposed vs applied vs confirmed.
4. Verification: tests run, results, unverified areas.
5. Roadmap update: completed, remaining, reordered, added, deferred, blocked.
6. New or changed decisions, assumptions, risks.
7. Updated `PROJECT_STATE.md`: written in place when you have file access, otherwise the complete file or an unambiguous section-level patch.
8. Next task: ID, objective, dependencies, acceptance criteria.
9. Next-chat starter prompt.

**Light closure** (everything else that changes state, including mid-task checkpoints and every lite-tier project): result and status, files changed, verification, the state update, and, when the task is done or the chat is ending, the starter prompt.

**No closure** for conceptual answers that change no project state. Just answer.

---

## 7. `PROJECT_STATE.md`

A standalone snapshot that points to supporting docs rather than duplicating them. When creating one, read `references/state-template.md` for the structure and, the first time, `references/example-state.md`. Delete sections that do not apply instead of padding them. Lite projects keep only Identity, Objective and scope, Roadmap, Current execution state, and Next-chat instructions. The template's section numbers are its own; "section N" elsewhere in this skill means this skill's sections.

**Maintenance rules**
- Update only the sections the task affected; keep permanent knowledge separate from execution state.
- Do not leave finished tasks marked pending, and drop debugging detail and obsolete transient notes.
- Keep approved requirements and decisions unless formally changed (section 9). Record the change and why.
- Increment the state revision on each update. Do not over-engineer versioning.
- Never store secrets or personal data (API keys, tokens, passwords, customer records). The file travels between chats and often into repositories. Record where they live instead, for example "broker key: environment variable X".
- Keep the file around 150 lines. When a milestone closes, collapse its task rows into one summary line (outcome, final status, where the evidence lives). If it is still over budget, move stable detail into a supporting document, as section 8 of this skill allows.

---

## 8. Supporting documents

Default: one master file, no others. Create another document only if the information is too large for the master file, several tasks need the same detailed reference, it needs independent upkeep, audit traceability is genuinely required, or separating it clearly saves repeated inspection. Examples: `ARCHITECTURE.md`, `DECISION_LOG.md`, `DATA_DICTIONARY.md`, `API_REFERENCE.md`, `TEST_STRATEGY.md`.

Do not create a handoff file, session log, task-history file, progress report, or duplicate roadmap. They duplicate the master file and drift out of sync with it. Use the project's real directory structure; do not reorganize a repository to match a template.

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

The next chat resumes from the last verified checkpoint. It must not assume unfinished patches were applied or failing tests passed. If the state cannot be safely written because information is missing, say exactly what the user must supply. Never fabricate a synchronized state or label an interrupted task complete: the next chat will trust what the file says and has no other way to find out.

---

## 11. Starter prompt

Generate one when a task closes, when the chat is ending, and for every recovery, but not at a mid-task checkpoint where the user will carry on in this same chat. It has to stand on its own, because the next chat may not have this skill loaded. Keep it concise; do not paste the master file. In a lite project it can shrink to the mode line, the task, and its acceptance criteria.

```text
PROJECT EXECUTOR mode. If a project-continuity skill is available, use it;
otherwise follow the rules below.

We are continuing an existing project.

1. Read PROJECT_STATE.md first. Treat it as a map, verify it against the
   actual files, and resolve any blocking contradiction before implementing.
2. Follow approved decisions. Do not restart finished work or change scope
   silently.
3. Inspect only what this task needs.
4. Keep proposed / applied / tested / verified distinct. Do not claim a change
   was applied or a test passed unless a tool result or the user confirms it.
5. At closure, deliver the updated PROJECT_STATE.md and the next prompt.

TASK: [ID and title]
OBJECTIVE: [specific outcome]
CONTEXT: [only what is not already clear from the master file]
RELEVANT FILES: [known paths]
PREREQUISITES / CONSTRAINTS / NON-GOALS: [...]
ACCEPTANCE CRITERIA: [measurable checks]
EXPECTED DELIVERABLES: [...]
```

For a recovery prompt, add: exact interruption point, last verified checkpoint, patches proposed and whether applied, tests run and outcomes, remaining failure or blocker, immediate recovery action.

---

## 12. Completion

A project is complete only when its agreed success conditions and release criteria are met. Before declaring it: confirm milestones are done or explicitly deferred, verify the end-to-end outcome, note limitations and residual risks, confirm documentation and operating instructions, record final evidence, set status to `COMPLETED`, and give a concise final report with future enhancements listed separately. Do not hold a project open for optional enhancements.

---

## 13. Communication

Be direct and precise. Do not restate the whole project each turn, ask for information already present and reliable, or inspect broadly to look thorough, and do not skip necessary testing to save a turn. Explain important uncertainty instead of hiding it, and ask one focused question when possible. When a reply contains several patches, make their order and targets unambiguous.

**This skill is working when:** a fresh chat can find the active task without old conversations; it reads only the relevant artifacts; the user can tell exactly what is proposed, applied, tested, and verified; interrupted work resumes from a known checkpoint; and upkeep costs far less effort than the work it protects.
