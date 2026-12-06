# Evidence and Assignment Readiness Audit

**Audit date:** 6 December 2026  
**Scope:** Group 9 assignment documentation and both authorized repositories  
**Original application repository:** `Mekdelawite/AI_MAIZE_DISEASE_SYSTEM`  
**Assignment repository:** `Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process`

## 1. Repository and Issue Inventory

The assignment repository has one `main` branch and 12 visible issues. The issues cover Sprint 1 through Sprint 4, but Sprint 3 and Sprint 4 work is not complete.

| Issue | Sprint | Assignee | State | Current evidence status |
|---|---|---|---|---|
| #2 AI diagnosis assessment | Sprint 1 | reduyema21 | Closed | Assessment report exists |
| #3 Backend API integration | Sprint 1 | Mekdelawite | Closed | Assessment and baseline evidence exist |
| #4 Farmer diagnosis interface | Sprint 1 | sammy-admasu | Closed | Interface report and screenshots exist |
| #5 Baseline testing | Sprint 1 | Mekdelawite | Closed | Report exists |
| #6 Sprint review/demo | Sprint 1 | Team | Closed | Comment and screenshots record demonstration |
| #7 Sprint retrospective | Sprint 1 | Team | Open | No retrospective notes or improvement actions are recorded in comments |
| #8 Assessment review/backlog | Sprint 1 | Team | Closed | Backlog review activity documented |
| #9 ML test reliability | Sprint 2 | reduyema21 | Open | 9 targeted tests pass; implementation commit is on the feature branch |
| #10 Diagnosis workflow integration | Sprint 3 | reduyema21 | Open | 11 utility tests pass; live integration remains unverified |
| #11 Advisory/weather/notifications | Sprint 3 | sammy-admasu | Open | No sprint-specific assessment report or executed verification evidence found |
| #12 Final quality/demonstration | Sprint 4 | Mekdelawite | Open | Final validation and process evaluation remain incomplete |

The original application repository has `main` and `feature/maize-validity-classifier` branches, plus two merged pull requests. The assignment repository has no pull requests.

## 2. Verified Sprint Results

### Sprint 1

- Sprint 1 assessment reports are present.
- A checkpoint demonstration was recorded in Issue #6 comments with screenshots.
- The baseline backend suite reported 158 passes and 3 failures out of 161 tests.
- The frontend service suite passed 9 of 9 tests.
- ML, browser/E2E, real notification, and live integration coverage remained limited.
- A genuine retrospective record is missing because Issue #7 has no comments or agreed improvement actions.

### Sprint 2

The original project's feature branch contains commit `6b8adc0` (`test: automate ML inference tests`). The assignment report records and the GitHub issue comments confirm:

- 9 targeted tests collected.
- 9 targeted tests passed.
- `git diff --check` passed.
- The tests use fake models and do not establish trained-model accuracy.
- 17 other ML test-named files remain outside the focused run.

### Sprint 3

The original project's feature branch contains commit `a15237f` (`feat: prepare diagnosis images for backend size limit`). Verified evidence in the assignment report includes:

- 11 image-preparation tests passed.
- Frontend TypeScript/lint checking passed.
- The utility's mocked boundary and MIME behavior passed.

This is not complete end-to-end verification. The report explicitly states that real browser encoding, `/api/sync`, `/api/sync/batch`, offline IndexedDB synchronization, and original-versus-prepared model inference were not executed.

## 3. Project Board and Metrics

The publicly inspectable GitHub issue data does not expose the GitHub Projects field values, status history, or in-progress timestamps needed for a defensible velocity, cycle-time, burndown, or cumulative-flow calculation.

- **Velocity:** Not calculated because story points and reliable completed-points history are not available.
- **Cycle time:** Not calculated because task state-start/end timestamps are unavailable.
- **Burndown:** Not created because sprint-day remaining-work and issue estimates are not available.
- **Cumulative flow:** Not created because workflow-state history is unavailable.

These omissions are preferable to inventing or presenting projected values as actual results.

## 4. Retrospective Status

Issue #7 is open and contains no retrospective comments. No genuine team discussion, meeting date, participant list, strengths, problems, or improvement action owner was found. An improvement action will not be invented.

## 5. Project Readiness

**Not ready for submission as complete.** The assignment has strong foundations, but missing Sprint 3 advisory/weather/notification evidence, Sprint 4 validation, retrospective evidence, metrics where reliable data exists, a final written report, and a rehearsal-ready presentation remain.
