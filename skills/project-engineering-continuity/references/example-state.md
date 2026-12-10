# Worked Example

A small, illustrative project showing a filled-in `PROJECT_STATE.md` and a light task closure. Adapt the depth to your own project; do not copy the content.

## Example `PROJECT_STATE.md`

```markdown
# PROJECT_STATE
## 1. Identity
- Project / ID: Sensor Log Cleaner / SLC
- Purpose: Turn raw CSV sensor exports into validated, analysis-ready files
- Status: ACTIVE
- State revision: 4   Last updated: 2026-03-02

## 2. Objective and scope
- Problem: exports have mixed date formats, duplicate rows, and unit inconsistencies
- Success: a CLI that reads a raw export and writes a clean CSV plus a count report with no silent row loss
- Included: CSV input, validation, cleaned CSV output, reconciliation report
- Excluded: GUI, database storage, real-time streaming

## 3. Requirements and constraints
- Mandatory: REQ-F-001 reject rows with unparseable timestamps (report them); REQ-F-002 never drop rows silently; REQ-NF-001 Python 3.11, pandas only
- Important: process 1M rows in under 60 s
- Optional/future: Parquet output

## 4. Architecture and implementation reality
- Approved: single package `slc/` with `reader.py`, `validate.py`, `report.py`, and a `cli.py` entry point
- Actual: `reader.py` and `validate.py` exist; `report.py` not started
- Known difference: none

## 5. Decisions
| ID | Decision | Rationale | Status |
|---|---|---|---|
| DEC-001 | Timestamps are UTC unless the file says otherwise | Matches the device spec supplied by the user | APPROVED |
| DEC-002 | Rows with missing `temp_c` are preserved and flagged, not dropped | User rule: missing is not zero | APPROVED |

## 6. Assumptions, open questions, risks
- Assumption to validate: exports are comma-delimited UTF-8
- Open question: should duplicate rows with identical timestamps but different values be kept?
| ID | Risk | Impact | Mitigation | Status |
|---|---|---|---|---|
| RISK-001 | Unknown export quirks in older firmware files | Parse failures | Ask the user for one older sample file in P1-M2 | OPEN |

## 7. Roadmap
### Phase 1: Core cleaning
#### P1-M1: Read and validate   (outcome: valid/invalid rows separated with reason codes)
| Task | Title | Depends on | Acceptance criteria | Status |
|---|---|---|---|---|
| P1-M1-T01 | CSV reader with delimiter/encoding check | none | Reads 3 sample files; malformed rows reported | VERIFIED |
| P1-M1-T02 | Timestamp and unit validation | T01 | Invalid rows carry reason codes; counts reconcile | TESTED |
#### P1-M2: Reporting   (outcome: reconciliation report)
| Task | Title | Depends on | Acceptance criteria | Status |
|---|---|---|---|---|
| P1-M2-T01 | Count reconciliation report | M1 | input = accepted + rejected, shown in report | NOT_STARTED |

## 8. Current execution state
- Active task: P1-M1-T02, TESTED
- Last verified checkpoint: P1-M1-T01 (3 sample files read correctly)
- Applied but not tested: none
- Tests run: 12 unit tests for validation, 12 pass; boundary case "24:00:00" not yet covered
- Blockers: open question on duplicates (section 6)
- Next action: user answers duplicate question; add the "24:00:00" test; then mark T02 VERIFIED

## 9. Artifacts
| Path | Purpose | Type | Notes |
|---|---|---|---|
| slc/validate.py | Validation rules | implementation | Rules follow DEC-001, DEC-002 |
| tests/test_validate.py | Validation tests | test | 12 tests |

## 10. Next-chat instructions
- Next: P1-M1-T02 (finish verification)
- Relevant files: slc/validate.py, tests/test_validate.py
- Acceptance: all invalid-row reason codes tested including 24:00:00; counts reconcile
```

## Example light closure

> **Task P1-M1-T02: TESTED** (not yet VERIFIED)
> **Changed:** `slc/validate.py` (modified), `tests/test_validate.py` (new). *Proposed only; I have not seen them applied.*
> **Verification:** you reported 12/12 tests passing locally. Not covered: the `24:00:00` timestamp and rows with timezone offsets.
> **State update:** patch to sections 7, 8, and 10 below; revision 4 → 5.
> **Next:** finish T02 after the duplicates question is answered. Starter prompt below.

Note how the closure separates proposed from applied, names what is untested, and refuses to mark the task `VERIFIED` early.

## Non-software excerpt (thesis chapter)

Same file, different evidence. Only the sections that differ are shown.

```markdown
## 7. Roadmap (lite)
| Task | Title | Acceptance criteria | Status |
|---|---|---|---|
| P1-M3-T01 | Rewrite chapter 3 (methods) | Every method step cites a source; figures numbered; supervisor's three comments addressed | APPLIED |

## 8. Current execution state (lite)
- Active task: P1-M3-T01, APPLIED. Text is in `thesis/ch3.tex`; my read-through and citation check are done, so it is ready for review.
- Waiting on: supervisor's review (sent 2026-03-10). Until she confirms, the task stays below VERIFIED.
- Next action: start P1-M4-T01 (results chapter) while waiting.
```
