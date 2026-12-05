# Sprint 1 Report: Baseline Integration and Testing Evidence

**Project:** MaizeCare AI — SEng 532 Hybrid Agile Project  
**Group:** Group 9 — Agile at Scale and Hybrid Software Processes  
**Sprint:** Sprint 1  
**Issue:** [#5 — Establish Baseline Integration and Testing Evidence](https://github.com/Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process/issues/5)  
**Status:** Baseline investigation and selected integration testing completed.

## 1. Objective

The objective of this task was to establish a baseline of the existing AI Maize Disease Detection System before making further improvements. The work focused on identifying available tests, executing safe tests, checking the frontend/backend connection, verifying the AI diagnosis integration, and documenting existing limitations and dependencies.

## 2. Test Inventory

The following testing structure was identified:

- The root `tests/` directory contains 27 test files.
- Additional tests exist under `backend/tests/` and `ml_model/`.
- The frontend currently has no identified test or specification files.
- The frontend lint command runs TypeScript checking (`tsc --noEmit`); it is not a frontend automated test suite.
- The project uses `pytest.ini` to configure the root test discovery.

**Testing safety:** The existing test fixtures include database operations such as `drop_all()` and `create_all()`. Therefore, running the entire test suite against an existing development database could risk data loss. Testing was restricted to selected safe tests and an isolated test database.

## 3. Automated Test Results

Three selected low-risk test modules were executed:

- `tests/test_registration_otp_security.py`
- `tests/test_advisory_disclaimer.py`
- `tests/test_password_hashing.py`

| Measure | Result |
|---|---:|
| Tests passed | 12 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Execution time | Approximately 2.47 seconds |

The advisor integration test was also executed directly using:

```bash
python -X utf8 -m backend.tests.test_advisor_integration
```

It passed and verified advisor initialization, readiness, English and Amharic advisory generation, source information, validation metadata, diagnosis-to-advisory mapping, and invalid input handling.

## 4. AI Model Baseline

The existing disease classification model was tested using:

- **Model:** `ml_model/models/best_model.h5`
- **Sample image:** `ml_model/inference/test_images/sample.jpg`

| Disease class | Confidence |
|---|---:|
| Blight | 89.4749% |
| Common Rust | 0.1091% |
| Gray Leaf Spot | 10.4160% |
| Healthy | 0% |

The model successfully loaded and processed the sample image. This was a direct model inference test. It did not independently test the complete Flask API or the image validity classifier.

## 5. Frontend and Backend Integration

The frontend development server was started at [http://localhost:3000](http://localhost:3000), and the backend was checked through its health endpoint.

- Frontend development server started successfully.
- Backend health endpoint returned HTTP 200.
- Browser network inspection confirmed a successful health response.

The browser-based diagnosis submission was not performed because the live submission path can create database records, store uploaded images, and trigger additional processing. Instead, the actual backend diagnosis synchronization route was tested separately using an isolated Flask test-client harness and a dedicated test database.

## 6. Isolated Diagnosis Integration Test

A standalone test harness was prepared outside the project repository. It used the dedicated PostgreSQL database `ai_maize_disease_test`, rather than either existing development database. The harness exercised the actual Flask `/api/sync` route with a sample image and verified the resulting diagnosis and advisory.

| Check | Actual result |
|---|---|
| HTTP response | 200 |
| Sync status | Completed |
| Image validity probability | 0.999999 |
| Validity threshold | 0.500000 |
| Disease prediction | Blight |
| Disease confidence | 89.47% |
| Advisory generation | Successful |
| Offline sync records | 1 |
| Diagnosis records | 1 |
| Advisory records | 1 |
| Outbreak jobs | Suppressed |
| External notification attempts | 0 |
| Explainability | Disabled |

The database record counts were independently verified using a read-only SQLAlchemy query. The test confirmed that the backend could process the sample image, perform validity checking and disease classification, generate an advisory, and persist the resulting records in the isolated test database.

**Safety measures:**

- A dedicated test database and restricted database role were used.
- Existing development databases were not used for this integration test.
- Outbreak processing and external notification delivery were suppressed.
- Explainability was disabled for this run.
- The standalone harness was kept outside the project repository.

## 7. Main System Dependencies

The baseline investigation identified these important dependencies:

1. **AI diagnosis:** Image validity classification and the disease classification model.
2. **Backend API:** Flask routes, especially `/api/sync`, for processing diagnosis requests.
3. **Database:** PostgreSQL for storing synchronization, diagnosis, and advisory records.
4. **Advisory generation:** The advisory integration component depends on diagnosis results and supported language inputs.
5. **Farmer PWA:** Online diagnosis submission uses authentication and communicates with the backend synchronization endpoint.
6. **Additional services:** Outbreak processing, notification delivery, and explainability are additional integration points that require separate testing.

## 8. Identified Limitations and Baseline Issues

- The frontend does not currently have an identified automated test suite.
- The frontend lint command checks TypeScript compilation but does not replace component or end-to-end testing.
- The complete diagnosis workflow was not submitted through the browser because it can produce persistent side effects.
- The isolated integration test deliberately suppressed outbreak processing and external notifications.
- Explainability was disabled during the isolated integration test.
- Direct model inference alone does not verify all API, database, and frontend integration behavior.
- External notification delivery and production deployment behavior remain unverified.

## 9. Follow-up Tasks

The following tasks are recommended for future sprints:

1. Establish a frontend automated testing framework and add tests for important React components.
2. Add safe end-to-end tests for the farmer diagnosis workflow.
3. Test the online and offline synchronization paths.
4. Add separate tests for outbreak processing and notification delivery using controlled test services.
5. Test explainability independently.
6. Improve automated test database isolation and document safe test execution procedures.
7. Verify the complete frontend-to-backend diagnosis workflow in a controlled environment.

## 10. Conclusion

The Sprint 1 baseline investigation established that selected backend security and advisory tests pass, the disease classification model successfully processes a sample image, and the backend diagnosis synchronization route completes successfully in an isolated test environment.

The isolated integration test also verified successful advisory generation and database persistence. However, frontend automated testing, full browser-based diagnosis submission, explainability, external notification delivery, and production behavior still require additional verification.

These results provide an initial evidence-based baseline for identifying dependencies, existing limitations, and improvement tasks in subsequent sprints.

## 11. Group Contributors

- **Rediet Tsega Lemma** — Lead ML Engineer; AI model and dataset responsibilities.
- **Nigusu Tigabu Gelaw** — Backend Specialist; Flask API and backend responsibilities.
- **Samuel Admasu Begashaw** — Frontend & UX Lead; React frontend and PWA responsibilities.
