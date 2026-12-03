# Sprint 1 – Baseline Integration and Testing Report

**Project:** MaizeCare AI – AI Maize Disease Detection System
**Repository:** `Mekdelawite/AI_MAIZE_DISEASE_SYSTEM` (local branch `main`)
**Date of run:** 2 December 2026
**Mode:** Read-only inspection. No source, test, or configuration file was created, modified, or deleted.

## 1. Task Overview

This report establishes a baseline of the project's existing automated tests and of the frontend ↔ Flask backend integration, before any Sprint 1 changes are made.

What was done:

1. Located every test file in the repository.
2. Ran the configured test suites and recorded real output.
3. Traced how the React/Vite frontend calls the Flask API, and how the backend serves those calls.
4. Listed the integration dependencies between AI Diagnosis, the Farmer PWA, and the Advisory/Notification features.
5. Recorded defects, limitations, and testing obstacles seen during this run.
6. Recommended follow-up tasks.

Everything below comes from files in the repository or from commands run in this session. Anything that could not be executed is marked as **not tested** rather than assumed to work.

## 2. Existing Test Suites

### 2.1 Backend – configured pytest suite (`tests/`)

`pytest.ini` at the repository root sets:

```
[pytest]
testpaths = tests
python_files = test_*.py
```

So `pytest` with no arguments collects **only** `tests/`. That folder holds `conftest.py` plus 30 test modules, **161 collected tests**, covering:

- authentication, password hashing, login attempts, registration OTP, RBAC, security config
- diagnosis ownership and history
- offline sync route and offline sync service
- agricultural advisory, advisory disclaimer
- farmer notifications, notification preferences, web push, crop calendar, regional/outbreak alerts
- geography API/import, weather forecast, soil & water
- database helpers and retry logic, image validator, upload rate limit
- discussion (kebele + messaging), extension-agent onboarding

`tests/conftest.py` builds the app with `create_app("testing")` and creates/drops all tables in the dedicated PostgreSQL database `ai_maize_disease_test`.

### 2.2 Backend – script-style "tests" (not pytest tests)

| Location | Files | Nature |
|---|---|---|
| `backend/tests/` | `test_advisor_integration.py`, `test_diagnosis_advisory_integration.py`, `test_diagnosis_integration.py`, `verify_sync_api_integration.py` | Standalone scripts with `main()` and printed output. They contain no `test_*` functions. |
| Repository root | `test_component5_advisory.py`, `test_component6_discussion.py`, `test_diagnosis_history.py`, `test_image_validator.py`, `test_password_recovery.py` | Standalone scripts, also outside `testpaths`. |

`pytest backend/tests` reports **"no tests collected"** (exit code 5). These files are runnable only as `python -m backend.tests.<module>`, manually.

### 2.3 ML package tests (`ml_model/`)

19 `test_*.py` files under `ml_model/inference`, `ml_model/explainability`, `ml_model/advisor`, `ml_model/knowledge_base`. They are written to be run from inside their own folder and import modules by bare name.

### 2.4 Frontend

- Test file: `frontend/src/services/diagnosisService.test.ts` – **9 tests**, the only frontend test file.
- Runner: Vitest, configured in `frontend/vitest.config.ts` (`environment: node`, `include: ['src/**/*.test.ts']`).
- `frontend/package.json` has `"test": "vitest run"`.

## 3. Tests Executed and Actual Results

### 3.1 Backend main suite — PASSED WITH FAILURES

```
PYTHONPATH=. venv/Scripts/python.exe -m pytest -q
```

```
3 failed, 158 passed in 282.77s (0:04:42)
exit code 1
```

- 161 collected, **158 passed, 3 failed, 0 skipped**.
- `pytest-timeout` is not installed, so the run was executed without a timeout plugin (`--timeout` was rejected as an unknown argument).

The three failures are all in the same module and were reproduced a second time by running that file alone (`3 failed in 9.50s`):

| Test | Result | Actual evidence |
|---|---|---|
| `test_extension_agent_onboarding.py::test_admin_activation_transfer_and_woreda_scoping` | **FAILED** | `assert 400 == 201` at line 132 – admin agent creation returned HTTP 400 |
| `test_extension_agent_onboarding.py::test_expired_agent_activation_code_is_rejected` | **FAILED** | `assert 400 == 201` at line 376 – setup call returned HTTP 400 before the expiry behaviour could be exercised |
| `test_extension_agent_onboarding.py::test_admin_can_create_agent_with_manually_entered_kebele` | **FAILED** | HTTP 400, body: `VALIDATION_ERROR: "Creating a new Kebele for an agent requires explicit administrator verification."` |

Observation: the route now demands an explicit administrator-verification field when an agent is placed in a manually named Kebele, while these tests still post the older payload. This looks like test/implementation contract drift in the extension-agent feature, not a diagnosis defect. It was **not** fixed, as this task is inspection-only.

### 3.2 Frontend suite — PASSED

```
cd frontend && npx vitest run
```

```
✓ src/services/diagnosisService.test.ts (9 tests) 46ms
Test Files  1 passed (1)
     Tests  9 passed (9)
  Duration  1.52s
exit code 0
```

These 9 tests are service-layer tests only. They stub `fetch`; no browser, camera, IndexedDB, or TensorFlow.js code is executed.

### 3.3 `ml_model` tests — BLOCKED (collection errors)

```
PYTHONPATH=. venv/Scripts/python.exe -m pytest backend/tests ml_model -q
→ 17 errors during collection (exit code 2)
   ModuleNotFoundError: No module named 'validator'
   ModuleNotFoundError: No module named 'knowledge_base'
```

Running from inside the package instead:

```
cd ml_model/inference && ../../venv/Scripts/python.exe -m pytest -q
→ 2 errors in 84.39s (exit code 2)
   test_predictor.py, test_preprocess.py:
   OSError: pytest: reading from stdin while output is captured!  (the scripts call input("Enter image path: "))
```

So the AI-layer tests exist but are interactive scripts, not automatable tests. They were **not** executed to completion.

### 3.4 Not tested in this run

- No live Flask server was started, so no real HTTP request was made from a browser to `/api/sync`.
- No UI/end-to-end test: camera capture, file selection, the result page, Grad-CAM rendering, offline queue flush, and push notifications were not exercised in a browser.
- No real SMS (Twilio) or Web Push delivery was triggered.
- No real Keras inference was run in this session; the ML tests that would cover it are the blocked ones above.

## 4. Frontend and Backend Integration

### 4.1 Base URL and transport

- `frontend/src/utils/media.ts` → `getApiBaseUrl()`: default `http://127.0.0.1:5000`, overridable by a `localStorage` value or `VITE_API_BASE_URL`.
- `frontend/src/services/api.ts` → `apiRequest()`:
  - attaches `Authorization: Bearer <token>` from `sessionStorage` key `maize_token` (localStorage copies are deleted on read);
  - sends FormData untouched (browser sets the multipart boundary) or JSON with `Content-Type: application/json`;
  - default timeout 45 s via `AbortController`; timeouts become `ApiError` code `TIMEOUT_ERROR`, unreachable server becomes `NETWORK_ERROR`;
  - unwraps the `{ success, data }` envelope and throws `ApiError` for `success: false`;
  - fires a single on-401 handler so the app can sign the user out.

### 4.2 Diagnosis flow (online)

1. `DiagnosisPage.tsx` validates the chosen image locally with the TensorFlow.js validity model (`frontend/public/models/maize-validity-graph`, 160×160, threshold 0.5). A rejected image never reaches the API.
2. `diagnosisService.runCompleteDiagnosis()` posts multipart form data to **`POST /api/sync`**: `operation_id`, `image`, `operation_type=diagnosis`, `language`, `explain`; 90 s timeout.
3. `backend/app/routes/sync.py` (`/api` prefix): `@jwt_required()`, upload rate limit (`UploadRateLimitService`, 429 + `Retry-After`), filename/extension checks, `SyncImageValidator`, then `OfflineSyncService.synchronize_diagnosis()`.
4. `OfflineSyncService` → `DiagnosisAdvisoryIntegrationService` → `diagnosis_service` (Keras predictor, `ml_model/models/best_model.h5`) + `advisor_service`, persisting `DiagnosisRecord`, `AdvisoryRecord`, `OfflineSyncRecord`.
5. Response: `{ success: true, data: { operation_id, status, attempts, diagnosis_id, result: { diagnosis: { prediction, top_predictions, database_id, outbreak, explainability? }, advisory, database } } }`.
6. The frontend maps `top_predictions` (siblings of `prediction`) into `prediction.probabilities` in `withPredictionProbabilities()` so `DiagnosisResultPage` can render the ranked alternatives. Grad-CAM is requested with `explain=true` and returned as overlay/heatmap data.

### 4.3 Diagnosis flow (offline / PWA)

- `localDiagnosisService.predict()` loads `frontend/public/models/maize/model.json` from the Cache API, runs the 4-class model (224×224, MobileNetV2 pre-processing `/127.5 - 1`), and stores results in the offline queue (`offlineDiagnosisStore`, IndexedDB) when offline.
- `syncService.ts` flushes queued items to `POST /api/sync` (one at a time) and `POST /api/sync/batch` (up to 10, unique ids, one image each). `offlineDiagnosisSyncService.ts` also calls `/api/sync/batch`.
- PWA shell: `frontend/public/service-worker.js`, `manifest.webmanifest`, maskable icons.

### 4.4 Advisory and notifications

- Advisory is generated inside the same `/api/sync` call and stored alongside the diagnosis; a standalone `POST /api/advisory` also exists in `backend/app/routes/advisory.py`.
- Notifications: `GET /api/farmer/push/config`, `POST/DELETE /api/farmer/push/subscriptions`, `GET /api/discussion/private/notifications`, unread count, mark-read endpoints, plus outbreak alerts (`/api/outbreak-alerts`), regional alerts, and crop calendar (`/api/crop-calendar`).
- `start_smart_notification_scheduler(app)` is called in `create_app`; it spawns a background thread that sends SMS and Web Push. It is skipped in testing.

## 5. Integration Dependencies

### 5.1 AI Diagnosis

- **Response contract:** `top_predictions` (array of `class_name`, `display_name`, `scientific_name`, `confidence` 0–100) must keep its name and nesting, or the result page loses its ranked alternatives.
- **Model/class coupling:** the four classes are hard-coded in the backend predictor and again in `localDiagnosisService.ts` (`Northern Leaf Blight`, `Common Rust`, `Gray Leaf Spot`, `Healthy`). Renaming or reordering classes on one side silently breaks the other.
- **Model artifact coupling:** `ml_model/models/best_model.h5` (server) and `frontend/public/models/maize/*` + `maize-validity-graph/*` (client) must be exported from compatible training runs; the frontend asserts 224×224×3 → 4 outputs and 160×160×3 for the validity graph.
- **Upload limits:** `SyncImageValidator` rejects above ~500 KB with `INVALID_SYNC_IMAGE`, the API error handler announces a 5 MB maximum, and Flask's global `MAX_CONTENT_LENGTH` is about 26 MB. Three different limits across one flow.
- **Auth:** every diagnosis/sync/history route requires a JWT; the diagnosis history and ownership rules depend on `sub` = user id.

### 5.2 Farmer PWA

- Depends on the backend for token issuance (`/api/auth/*`), the sync and batch-sync endpoints, history endpoints, and push subscription endpoints.
- Offline diagnosis is *not* independent of the backend: the queue records `user_id`, and a queued item can only be uploaded under a valid JWT, so an expired session blocks the queue.
- Web Push needs VAPID keys and HTTPS (localhost exempt), so it cannot be verified on a plain LAN IP.
- The service worker caches the shell and models; a model path change invalidates existing caches.

### 5.3 Agricultural Advisory and Notifications

- Advisory depends on the diagnosis result (`class_name`, `confidence`) and on the shared `AdvisorIntegrationService`; it is written in the same transaction as the diagnosis, so an advisory failure can affect the sync result.
- Notifications depend on: farmer profile and location (region/woreda for targeting), discussion posts and private messages, outbreak alerts, regional alerts, crop calendar dates, SMS credentials, and VAPID keys.
- The scheduler is a process-local thread started at app creation, so its behaviour cannot be observed through request/response tests; the existing tests cover its services, not the running thread.

## 6. Identified Defects and Limitations

**Failing tests (real, reproduced)**

1. Three extension-agent onboarding tests fail because the admin create-agent route now requires explicit verification when creating a Kebele, and the tests do not send it. Either the tests or the route contract is stale.

**Testing infrastructure limitations**

2. `ml_model` tests cannot be collected or run non-interactively: 17 collection errors from bare imports, and two scripts block on `input("Enter image path: ")`.
3. `backend/tests/` and the root-level `test_*.py` files are manual print-based scripts; pytest collects none of them, so their results are not part of any automated signal.
4. `pytest-timeout` is not installed; a hung backend test has no time bound.
5. Frontend coverage is a single service test file. There are no component or end-to-end tests, so the actual diagnosis UI, offline queue, service worker, camera capture, and Grad-CAM display are unverified.
6. Tests run against a real PostgreSQL database (`ai_maize_disease_test`) and the session fixture drops and recreates all tables. The suite needs a running database and takes ~4.7 minutes; it cannot run in a bare CI container without one.

**Code-level observations (read, not fixed)**

7. `POST /api/advisory` in `backend/app/routes/advisory.py` has no `@jwt_required()`, unlike the diagnosis routes, so advisory generation is reachable without a session.
8. The upload-size limits are inconsistent (≈500 KB validator vs "5 MB" in the 413 message vs ≈26 MB Flask cap), which makes the user-facing error depend on which layer rejects the file.
9. `backend/app/routes/sync_batch.py` reports inner failures with the raw exception message, while the single `/api/sync` route was tightened to a client-safe message. The two sync paths therefore have different error-leak behaviour.
10. Legacy artifacts remain in the tree (`complete_diagnosis.py`, `complete_diagnosis.py.bak`, `auth.py.20261010_092130.bak`), and the frontend never calls `/api/diagnosis/complete`; a reader can easily mistake that route for the production path.

## 7. Recommended Follow-up Tasks

1. **Fix or re-baseline the three extension-agent tests** — decide whether the explicit Kebele-verification requirement is intended; then update the test payloads or the route, and keep the suite green before other Sprint 1 work starts.
2. **Make the ML tests runnable** — convert `test_predictor.py` / `test_preprocess.py` to take a fixture image instead of `input()`, and add path handling (conftest or package-relative imports) so `pytest ml_model` collects.
3. **Bring `backend/tests` scripts under pytest** (or delete them once their coverage exists as real tests) so integration checks are automated, not manual.
4. **Add backend tests for advisory auth and the batch-sync error messages**, matching the stricter `/api/sync` behaviour.
5. **Add at least one frontend integration test** for the diagnosis page flow (image selected → validity passes → `/api/sync` called → result rendered) with the network mocked; today only the service layer is covered.
6. **Unify the upload-size contract**: one constant used by the validator, the 413 message, and the frontend pre-check.
7. **Add `pytest-timeout`** and a short CI job (service container for PostgreSQL) so the 161-test suite runs on every push.
8. **Document the model/class contract** (class names, input shapes, artifact paths) in one place, since backend and frontend both hard-code it.

## 8. Conclusion

The backend baseline is broadly healthy but not green: **158 of 161 configured tests pass**, and the three failures are confined to extension-agent onboarding, where the route's validation rules and the tests no longer agree. The frontend suite passes (**9/9**) but covers only the API service layer. The AI-layer tests exist yet cannot be executed automatically, and the manual script suites contribute no signal.

The online diagnosis path is coherent end to end on paper: React → `POST /api/sync` (JWT, multipart, 90 s) → `OfflineSyncService` → diagnosis + advisory → `{success, data:{result:{diagnosis, advisory, database}}}`. Real browser, real inference, offline queue flushing, and push delivery remain **untested in this session** and should be the first targets of the next sprint.
