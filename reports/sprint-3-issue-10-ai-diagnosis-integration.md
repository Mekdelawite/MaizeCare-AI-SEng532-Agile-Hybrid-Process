# Sprint 3 – Integrate and Validate the AI Diagnosis Workflow

**GitHub Repository:** MaizeCare-AI-SEng532-Agile-Hybrid-Process  
**Issue:** [#10 – Sprint 3: Integrate and Validate the AI Diagnosis Workflow](https://github.com/Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process/issues/10)  
**Branch:** `feature/maize-validity-classifier`  
**Sprint:** Sprint 3

## 1. Objective

The objective of this task was to improve and validate the integration between the AI diagnosis component, backend API, and farmer-facing interface.

The work focused on addressing the image-size mismatch between the frontend and backend, preparing images consistently for diagnosis, and checking the online and offline diagnosis workflows.

## 2. Problem Identified

The frontend originally accepted images up to 5 MiB (5,242,880 bytes), while the backend image validator enforced a maximum individual image size of 512,000 bytes.

This created an integration problem: an image could pass frontend file-size validation but still be rejected by the backend during diagnosis.

The previous offline synchronization compression logic also used a larger target size, which did not guarantee compliance with the backend's individual image limit.

## 3. Changes Implemented

A shared image-preparation utility was introduced to prepare images for diagnosis.

The following files were changed or added:

| File | Change |
|---|---|
| `frontend/src/services/imagePreparation.ts` | Added shared image preparation with a maximum output size of 512,000 bytes. |
| `frontend/src/services/imagePreparation.test.mjs` | Added automated tests for image preparation, size limits, MIME handling, and error cases. |
| `frontend/src/pages/DiagnosisPage.tsx` | Integrated image preparation before browser-side validity checking and online or offline diagnosis. |
| `frontend/src/services/offlineDiagnosisSyncService.ts` | Updated offline synchronization to prepare queued images using the shared utility. |
| `frontend/src/i18n/translations.ts` | Updated English and Amharic image privacy messages to explain that a smaller copy may be prepared while the original remains available for preview. |

### 3.1 Image Preparation

The new utility enforces the backend's 512,000-byte per-image limit.

Its behavior includes:

- Images at or below 512,000 bytes pass through without changing their image bytes.
- Larger images are decoded and converted to JPEG.
- Image dimensions are reduced when necessary.
- JPEG quality does not go below 0.8.
- The prepared image must remain at least 200 × 200 pixels.
- The resulting JPEG must have the correct MIME type and `.jpg` filename.
- Preparation fails with a clear error if the browser cannot decode or encode the image or cannot meet the required limits.

The original selected image remains available for preview and result display. The prepared image is used for diagnosis.

### 3.2 Online Diagnosis Workflow

Source-code inspection confirmed the following intended workflow:

1. The farmer selects an image.
2. The frontend retains the original image.
3. The frontend prepares the image using `prepareDiagnosisImage()`.
4. Browser-side maize validity checking uses the prepared image.
5. If online diagnosis proceeds, the same prepared image is passed to `runCompleteDiagnosis()`.
6. The diagnosis service sends the image through the multipart `image` field to `POST /api/sync`.

The original image is retained for the preview and passed to the result page.

### 3.3 Offline Synchronization

The offline synchronization service was updated to use the shared preparation utility.

For existing queued records, the service passes the image, filename, and stored MIME type to the preparation utility before constructing the batch request.

The prepared image's filename is used in the multipart request.

Source-code inspection also confirmed that preparation failures and unsuccessful synchronization responses are recorded as failures without silently deleting the unsynchronized queue records. Successful records are marked as synchronized according to the existing implementation.

No IndexedDB schema changes were introduced.

## 4. Testing and Verification

The following checks were performed:

| Test or verification | Actual result |
|---|---|
| Image preparation automated tests | 11 passed, 0 failed |
| Frontend TypeScript check (`npm run lint`) | Passed |
| Git whitespace check (`git diff --check`) | Exit code 0 |
| 512,000-byte image boundary | Tested |
| JPEG MIME-type verification | Tested using mocked browser APIs |
| Image preparation failure handling | Tested |
| Offline queue workflow | Inspected in source code |
| Online diagnosis workflow | Inspected in source code |
| Protected Issue #9 files | All five unchanged |

### 4.1 Automated Test Command

```bash
node --import tsx --test src/services/imagePreparation.test.mjs
```

**Result:** 11 passed, 0 failed.

The tests used mocked image decoding and canvas APIs. They verified the utility's behavior but did not test real browser image encoding.

### 4.2 TypeScript Check

```bash
npm run lint
```

**Result:** Passed (`tsc --noEmit`).

### 4.3 Git Whitespace Check

```bash
git diff --check
```

**Result:** Exit code 0. Git displayed line-ending notices for `translations.ts` and `DiagnosisPage.tsx`, but no whitespace errors were reported.

## 5. Integration Validation Findings

### 5.1 Online Integration

Source inspection confirmed that the same prepared image is passed to browser-side validity checking and the online diagnosis service.

The diagnosis service constructs the multipart request for `/api/sync`.

However, no live browser submission or real backend request was performed. Therefore, the complete browser-to-backend workflow has not been verified through execution.

### 5.2 Offline Integration

Source inspection confirmed that queued images are prepared before the `/api/sync/batch` request.

The existing queue implementation retains records after preparation or synchronization failures. Successful records are marked as synchronized rather than silently deleted.

No live IndexedDB queue operation or actual batch synchronization request was performed.

### 5.3 Model Comparison

No actual original-versus-prepared image model comparison was performed.

Although the repository contains the validity and disease model artifacts and sample images, the available test environment did not provide the browser image-decoding and canvas-encoding capabilities required to produce a real prepared image.

Consequently, changes in validity scores, acceptance decisions, predicted disease classes, and confidence scores after compression remain unverified.

## 6. Remaining Limitations

The following work remains outstanding:

1. Test image preparation in a real browser using actual image files.
2. Verify the online `/api/sync` workflow through a safe integration environment.
3. Verify offline `/api/sync/batch` synchronization and queue retention through isolated browser tests.
4. Compare original and prepared images using the actual validity and disease models.
5. Investigate whether image compression changes model confidence or disease predictions.
6. Further verify legacy offline records whose image bytes and stored MIME metadata may disagree.

Transparent PNG images are converted to JPEG with transparent areas rendered white because JPEG does not support transparency.

The current MIME-type fallback uses the Blob's declared type first, then the filename, and finally stored metadata. This cannot guarantee the actual format when all available metadata is incorrect.

## 7. Protection of Previous Sprint Work

The five files changed during Issue #9 were checked using SHA-256 comparisons against their recorded pre-implementation hashes.

All five remained byte-for-byte unchanged:

- `ml_model/inference/test_model_reuse.py`
- `ml_model/inference/test_predictor.py`
- `ml_model/inference/test_preprocess.py`
- `ml_model/inference/test_validator.py`
- `pytest.ini`

No backend files or database configuration files were changed during this Issue #10 implementation.

The changes were committed as a15237f (feat: prepare diagnosis images for backend size limit) and successfully pushed to the original project's feature/maize-validity-classifier branch.

## 8. Conclusion

Sprint 3 addressed the frontend/backend image-size mismatch by introducing a shared image-preparation utility for online diagnosis and offline synchronization.

The implementation passed 11 automated utility tests and the frontend TypeScript check. Source-code inspection also confirmed the intended online and offline image-handling workflows and the existing queue-retention behavior.

However, actual browser-to-backend integration, live offline synchronization, and original-versus-prepared model inference comparisons were not performed.

**Therefore, the AI diagnosis workflow is partially validated.** The implemented changes address the identified image-size mismatch, but further integration and model comparison testing is required before claiming complete end-to-end validation.
