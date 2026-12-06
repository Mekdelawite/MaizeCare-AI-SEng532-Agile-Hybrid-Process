# Sprint 2 – ML Test Reliability and Automation

**GitHub Repository:** MaizeCare-AI-SEng532-Agile-Hybrid-Process  
**Original Project:** AI_MAIZE_DISEASE_SYSTEM  
**Issue:** [#9 – Improve ML Test Reliability and Automation](https://github.com/Mekdelawite/MaizeCare-AI-SEng532-Agile-Hybrid-Process/issues/9)  
**Assigned to:** reduyema21  
**Component:** AI Diagnosis / ML Testing  
**Branch:** `feature/maize-validity-classifier`

## 1. Objective

The objective of this task was to improve the reliability and repeatability of selected machine-learning inference tests. The work focused on removing interactive input from tests, resolving import-path problems encountered during pytest collection, and recording actual test results.

The scope was limited to ML test files and the pytest configuration needed for the targeted inference tests. Production diagnosis logic, trained model files, frontend code, backend application code, and databases were not changed.

## 2. Problems Identified

The initial inspection identified three inference files that behaved as interactive command-line scripts rather than automated tests:

- `ml_model/inference/test_predictor.py`
- `ml_model/inference/test_preprocess.py`
- `ml_model/inference/test_validator.py`

They called `input()` to ask a person to enter an image path. The predictor script also instantiated the production predictor at module import and repeatedly prompted for images. This behavior is unsuitable for automated pytest collection and execution.

A separate collection problem occurred because inference modules were imported using bare names such as `predictor`, `validator`, `preprocess`, and `labels`, while pytest was launched from the repository root. The inference directory was not included in pytest's Python import path.

The inspection also found that `tf.keras.Input()` in `test_model_reuse.py` is a TensorFlow API call that creates a model input; it is not an interactive keyboard prompt.

## 3. Changes Implemented

Five files were changed:

| File | Change |
|---|---|
| `pytest.ini` | Added `pythonpath = ml_model/inference` so targeted inference tests can resolve their existing bare imports when pytest is run from the repository root. |
| `ml_model/inference/test_predictor.py` | Replaced the interactive image-prompt loop with a pytest test that uses a fake model and checks the prediction result structure. |
| `ml_model/inference/test_preprocess.py` | Replaced the image-path prompt with an automated preprocessing test using a temporary grayscale image. |
| `ml_model/inference/test_validator.py` | Replaced the interactive script with tests for validity acceptance, validity rejection, and missing-image handling using a deterministic fake model and temporary image. |
| `ml_model/inference/test_model_reuse.py` | Added a temporary logger stub to avoid writing to the production prediction log during the model-reuse test, and aligned its predictor import with the bare `predictor` import used by `test_predictor.py`. |

The new tests use pytest fixtures and `tmp_path` for temporary image files. Pytest manages the temporary test directories; explicit file deletion was not added.

The predictor and validity tests use fake models. This keeps these tests deterministic and avoids loading trained model weights. These tests assess selected inference code behavior and result handling, not the accuracy of the trained disease or validity models.

## 4. Verification and Actual Results

All commands below were run from the root of the original project repository.

### 4.1 Test collection

Command:

```powershell
python -m pytest --collect-only -q ml_model/inference/test_model_reuse.py ml_model/inference/test_predictor.py ml_model/inference/test_preprocess.py ml_model/inference/test_validator.py
```

Actual result: **9 tests collected successfully.**

### 4.2 Test execution

Command:

```powershell
python -m pytest -v ml_model/inference/test_model_reuse.py ml_model/inference/test_predictor.py ml_model/inference/test_preprocess.py ml_model/inference/test_validator.py
```

Actual result: **9 passed, 0 failed.** The final reported execution time was 7.54 seconds.

The nine tests cover:

- Model reuse and concurrent predictor creation (four tests in `test_model_reuse.py`).
- Predictor result format and top predictions (one test).
- Image resizing, channel conversion, tensor shape, dtype, and normalization (one test).
- Validity acceptance above the configured threshold, rejection below the threshold, and missing-image handling (three tests).

### 4.3 Diff validation

Command:

```powershell
git diff --check
```

Actual result: completed successfully with no output, indicating no whitespace errors were reported by Git.

### 4.4 Working-tree verification

At the time of the initial implementation review, Git status showed the following five modified files on branch `feature/maize-validity-classifier`:

```text
 M ml_model/inference/test_model_reuse.py
 M ml_model/inference/test_predictor.py
 M ml_model/inference/test_preprocess.py
 M ml_model/inference/test_validator.py
 M pytest.ini
```

The `git diff --stat` result was:

```text
5 files changed, 141 insertions(+), 61 deletions(-)
```

The changes were committed as 6b8adc0 (test: automate ML inference tests) and successfully pushed to the original project's feature/maize-validity-classifier branch.

## 5. Import and Collection Notes

The `pythonpath = ml_model/inference` setting in `pytest.ini` makes the inference directory available on Python's import path for pytest sessions. This allows the targeted tests to resolve legacy bare imports from the repository root.

The investigation also identified a possible risk when the same Python file is imported under both a bare name and a package-qualified name. Python may treat those names as separate module objects, which can lead to distinct class identities or module-level state. The focused tests were adjusted to use the same bare `predictor` import in `test_predictor.py` and `test_model_reuse.py`. The validator test imports exception classes using the package path used by the production validator.

The existing pytest configuration retains:

```ini
testpaths = tests
```

Therefore, the ML inference tests are not automatically included by a default root-level `python -m pytest` run. The four intended inference test modules are collected and executed using the explicit commands documented above. This also avoids recursively collecting unrelated demonstration scripts.

## 6. Remaining Limitations

The repository contains 21 files matching the `test_*.py` naming pattern under `ml_model`. Only the following four inference modules were included in the focused automated test run:

- `ml_model/inference/test_model_reuse.py`
- `ml_model/inference/test_predictor.py`
- `ml_model/inference/test_preprocess.py`
- `ml_model/inference/test_validator.py`

The other 17 matching files were identified during inspection but were not converted into automated pytest suites or included in this run. Several are manual demonstration scripts, and some contain top-level demonstration code or imports that may cause side effects or collection problems if pytest recursively collects the entire `ml_model` tree.

The fake-model tests do not measure the real trained models' accuracy, generalization, or performance. No claim is made that all ML tests in the repository are now automated or that the full ML test suite passes.

## 7. Conclusion

The Issue #9 work converted three interactive inference scripts into automated pytest tests, added the inference directory to pytest's import path for targeted testing, and made the focused predictor tests safer and more consistent.

The final targeted verification successfully collected nine tests and passed all nine, with no failures. `git diff --check` also completed without errors. The remaining manual ML demonstration scripts and real-model accuracy testing are documented as limitations and potential follow-up work.
