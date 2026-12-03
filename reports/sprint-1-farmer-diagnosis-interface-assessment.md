MaizeCare AI – Sprint 1 Assessment (Condensed)
Objective: Assess the existing farmer-facing maize disease diagnosis interface for SEng 532 Sprint 1. Inspection was read-only; no project files were modified.
1. Scope
Inspected:
- Diagnosis and diagnosis-result pages.
- App layout, routing and authentication.
- Diagnosis API and offline TensorFlow.js services.
- English and Amharic translations.
- CSS and existing frontend tests.
Backend and browser behaviour were not tested.
2. Main findings
Desktop
- Two-column layout at screens ≥1024px.
- Main section handles image upload and diagnosis.
- Sidebar contains photo tips and offline-sync information.
- Results include confidence, probabilities, image and Grad-CAM overlay.
Mobile
- Single-column layout.
- Five-item bottom navigation.
- Camera and upload controls have touch-friendly sizing.
- Real-device responsiveness remains untested.
Image handling
- Supports JPEG, PNG and WEBP.
- Maximum image size: 5 MB.
- Supports gallery upload, drag-and-drop and live camera.
- Uses a separate AI model to validate maize-leaf images.
- Offline validation requires the validity model to be cached.
Diagnosis
- Supports online API diagnosis and offline TensorFlow.js diagnosis.
- Displays loading stages, errors and diagnosis results.
- Offline results are stored in a synchronization queue.
- Supports four classes:
  1. Northern Leaf Blight
  2. Common Rust
  3. Gray Leaf Spot
  4. Healthy
3. Identified problems
Issue	Severity
Online result displays Common_Rust instead of Common Rust	Medium
Results disappear after refreshing the result page	Medium
Duplicate upload hint	Low
Some interface text remains English-only	Medium
First offline diagnosis may fail without cached validation model	Medium
Error messages do not update when language changes	Low
Camera requires HTTPS or localhost	Low

4. Testing results
9/9 tests passed
- One existing frontend test file.
- All nine tests passed using Vitest.
- Tests cover API requests, authentication, response mapping and error handling.
- No component, responsive-layout, camera or image-validation tests exist.
Important: No browser testing, real-device testing or backend integration testing was performed.
5. Recommended improvements
1. Standardize disease labels between online and offline results.
2. Allow result pages to reload saved diagnoses.
3. Translate all remaining English-only text into Amharic.
4. Remove duplicated upload instructions.
5. Fix language switching for error messages.
6. Add React component tests.
7. Test desktop, tablet and mobile layouts.
8. Test camera, offline diagnosis and synchronization.
9. Consider caching the validation model during installation.
6. Conclusion
MaizeCare AI already has a substantial diagnosis interface featuring image upload, camera capture, AI validation, online/offline diagnosis, synchronization and Grad-CAM explanations.

However, several UI inconsistencies and testing gaps remain.

The most important priorities are consistent disease labels, persistent diagnosis results, complete Amharic translation and frontend component testing.

All nine existing tests passed, but actual visual and interactive behaviour still needs verification.
