# Cognitive Load Prediction System — Manual QA & UI Validation

Black-box functional, boundary value, and UI validation artifacts for a web-based Employee Cognitive Load Prediction interface accepting 8 workplace input parameters.

## Testing Scope
- **Boundary Value & Input Validation:** Tested all 8 numeric and categorical input fields across minimum/maximum limits, negative values, blank inputs, decimal inputs, and extreme outliers.
- **Output Verification:** Validated Low vs. High cognitive load prediction outputs and dynamic result updates across repeated submissions.
- **UI & Cross-Browser Checks:** Verified label alignment, input layout responsiveness across viewport sizes, and consistent behavior on Google Chrome and Microsoft Edge.

## Artifacts Included
- `Cognitive_Load_Prediction_QA_Validation.xlsx`:
  - **Summary:** Execution metrics and test status chart.
  - **Test Cases:** 15 structured test cases (`TC_CLP_001` – `TC_CLP_015`) covering positive, negative, boundary, and UI scenarios.
  - **Defect Report:** 3 documented defects (`CLP-BUG-01` – `CLP-BUG-03`) with reproduction steps, expected vs. actual results, severity, and priority.
