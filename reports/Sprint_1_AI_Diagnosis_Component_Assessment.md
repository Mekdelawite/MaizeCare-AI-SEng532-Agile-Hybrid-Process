# Sprint 1 -- AI Diagnosis Component Assessment

**GitHub Repository:** MaizeCare-AI-SEng532-Agile-Hybrid-Process\
**Issue:**
[#2](https://github.com/Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process/issues/2)
-- Inspect and document the existing AI diagnosis component\
**Assigned to:** reduyema21\
**Sprint:** Sprint 1\
**Component:** AI Diagnosis\
**Assessment type:** Inspection and documentation

## 1. Objective

The objective of this assessment was to inspect the existing MaizeCare
AI disease-diagnosis component and document its current implementation,
integration, testing status, limitations, and recommended improvements.

The inspection was performed on the original graduation project
repository:

<https://github.com/Mekdelawite/AI_MAIZE_DISEASE_SYSTEM>

This was a read-only assessment. No existing source code, database
records, or Git history were modified.

## 2. Assessment Findings

  -------------------------------------------------------------------------------------------------------------------------------
  Area              Status            Evidence / File Location                                              Problems Found
  ----------------- ----------------- --------------------------------------------------------------------- ---------------------
  Maize Validity    Implemented       `ml_model/validity_classifier/artifacts/maize_validity_best.keras`;   Sample checks worked,
  Classifier                          `ml_model/inference/validator.py`                                     but a larger
                                                                                                            independent
                                                                                                            evaluation is still
                                                                                                            needed.

  Disease           Implemented       `ml_model/models/best_model.h5`; `ml_model/inference/preprocess.py`   One Gray Leaf Spot
  Classifier                                                                                                sample was
                                                                                                            incorrectly predicted
                                                                                                            as Blight.

  Four Disease      Implemented       `ml_model/inference/labels.py`                                        All four classes are
  Classes                                                                                                   defined. A labeled
                                                                                                            Healthy sample was
                                                                                                            not available for
                                                                                                            independent testing.

  Backend           Partial /         `backend/app/routes/sync.py`;                                         Source code was
  Integration       Inspected         `backend/app/services/sync_image_validator.py`                        inspected, but live
                                                                                                            API integration was
                                                                                                            not tested.

  Frontend          Partial /         `frontend/src/pages/DiagnosisPage.tsx`;                               Upload and diagnosis
  Integration       Inspected         `frontend/src/services/diagnosisService.ts`                           flow exist, but
                                                                                                            complete live
                                                                                                            frontend-to-backend
                                                                                                            integration was not
                                                                                                            verified.

  Testing           Partial           `tests/test_image_validator.py`;                                      Five validator tests
                                      `ml_model/inference/test_model_reuse.py`                              passed. Some
                                                                                                            inference tests had
                                                                                                            import errors, and
                                                                                                            the focused test run
                                                                                                            was interrupted.
  -------------------------------------------------------------------------------------------------------------------------------

A labeled Healthy sample was not available for this sample evaluation.
Therefore, all four classes have not been independently verified with
labeled test images.

## 3. Maize Image Validity Classifier

The existing maize image validity classifier was inspected to determine
whether it can distinguish maize leaf images from unrelated images
before disease classification.

**Implementation evidence:**

-   Model file:
    `ml_model/validity_classifier/artifacts/maize_validity_best.keras`
-   Class mapping:
    `ml_model/validity_classifier/artifacts/class_mapping.json`
-   Inference implementation: `ml_model/inference/validator.py`
-   Model input size: 160 × 160 pixels
-   Classification threshold: 0.5

The classifier uses two categories:

-   `invalid_image` -- index 0
-   `valid_maize_leaf` -- index 1

**Sample testing results:**

The validity model was loaded successfully, and sample predictions were
checked. The tested maize leaf images were accepted, while unrelated
images, including the application icon and a maize farm illustration,
were rejected.

These results demonstrate that the validity-checking functionality
exists. However, the sample checks are not a complete accuracy
evaluation. A larger independent dataset is required to assess its
reliability.

## 4. Disease Classification Model

The existing disease classification model was inspected to verify its
model file, architecture, input requirements, supported classes, and
prediction behavior.

**Implementation evidence:**

-   Model file: `ml_model/models/best_model.h5`
-   Label mapping: `ml_model/inference/labels.py`
-   Preprocessing implementation: `ml_model/inference/preprocess.py`
-   Model architecture: MobileNetV2
-   Model input size: 224 × 224 pixels
-   Model output: Four disease classes

**Supported disease classes:**

1.  Blight (Northern Leaf Blight)
2.  Common Rust
3.  Gray Leaf Spot
4.  Healthy

The model loaded successfully using TensorFlow with `compile=False`.

**Sample prediction results:**

-   Blight sample: Correctly predicted as Blight (99.1619%).
-   Common Rust sample: Correctly predicted as Common Rust (99.9869%).
-   Gray Leaf Spot sample: Correctly predicted as Gray Leaf Spot
    (45.4949%).
-   Another Gray Leaf Spot sample: Incorrectly predicted as Blight
    (61.7680%).

A labeled Healthy sample was not available for independent testing.

**Assessment:**

The disease classification model and its four output classes are
implemented. However, the sample results show that classification errors
can occur. More labeled test images are needed to evaluate performance
across all four classes.

## 5. Frontend and Backend Integration

The frontend diagnosis-related files inspected included:

-   `frontend/src/pages/DiagnosisPage.tsx`
-   `frontend/src/services/diagnosisService.ts`
-   `frontend/src/services/api.ts`
-   `frontend/src/services/localDiagnosisService.ts`
-   `frontend/src/pages/DiagnosisResultPage.tsx`

The backend files inspected included:

-   `backend/app/routes/sync.py`
-   `backend/app/routes/complete_diagnosis.py`
-   `backend/app/services/sync_image_validator.py`
-   `backend/app/services/offline_sync_service.py`
-   `backend/app/services/diagnosis_advisory_service.py`
-   `backend/app/services/diagnosis_service.py`

The frontend contains image upload and diagnosis functionality,
including an online request through `POST /api/sync` and an offline
diagnosis path.

The backend source indicates that image validity checking is performed
before disease prediction.

However, a complete live browser-to-backend diagnosis test was not
performed because the process could create uploads and database records.
Therefore, full live integration remains unverified.

## 6. Testing and Evidence

### Test 1: Image validator

Command:

``` bash
python -B -m pytest -p no:cacheprovider tests/test_image_validator.py
```

Result: **5 tests passed.**

### Test 2: Broader inference test collection

The following test modules were inspected:

-   `ml_model/inference/test_validator.py`
-   `ml_model/inference/test_preprocess.py`
-   `ml_model/inference/test_labels.py`
-   `ml_model/inference/test_model_reuse.py`

Result: Pytest collected 9 items and reported 3 collection errors
because some local modules (`validator`, `preprocess`, and `labels`)
were unavailable on the import path.

### Test 3: Focused model reuse tests

The focused test run collected 9 tests but was interrupted before
completion. No complete pass result can be claimed.

### Test 4: Model loading

Both the validity model and disease classification model loaded
successfully using TensorFlow with `compile=False`.

## 7. Problems and Recommended Improvements

1.  Improve the disease classifier using additional labeled samples,
    especially Gray Leaf Spot.
2.  Evaluate the model using a larger independent test dataset and
    report accuracy, precision, recall, and confusion matrix.
3.  Resolve the inference test import-path issues.
4.  Complete the model reuse test run and record its final result.
5.  Perform safe end-to-end integration tests for frontend upload,
    backend validity checking, and disease prediction.
6.  Add a labeled Healthy image test case.
7.  Verify invalid-image rejection through the complete diagnosis flow.

## 8. Conclusion

The inspection confirms that the existing project contains both a maize
image validity classifier and a four-class disease classification model.

The models loaded successfully, and sample predictions demonstrated that
the validity classifier could distinguish the tested maize leaf images
from unrelated images. The disease classifier correctly classified three
of the four labeled disease samples, with one Gray Leaf Spot
misclassification.

Frontend and backend diagnosis functionality exists in the source code,
but complete live integration remains unverified.

The main follow-up work is to improve testing coverage, resolve test
collection errors, evaluate the disease classifier with a larger
dataset, and verify the complete diagnosis flow safely.

**Assessment completed by:** reduyema21\
**Sprint:** Sprint 1\
**Issue:**
[#2](https://github.com/Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process/issues/2)\
**Work performed:** Inspection, testing, evidence collection, and
documentation.

No existing project code or database records were changed during this
assessment.
