---
name: lab-result-interpreter
description: Use when the user shares lab values such as HbA1c, fasting glucose, lipids, cholesterol, creatinine/eGFR, AST/ALT/FIB-4, or insulin resistance and wants SI mmol/L vs mg/dL unit verification and Health Vietnam clinical score calculations.
---

# Clinical Lab Result Interpreter (SI & Conventional Units)

## Prerequisites
- Requires the `health-vietnam` Remote MCP server (`https://healthvietnam.com/mcp`) from `.mcp.json`.

## Instructions
1. **Confirm exact lab units before calculating.** Check whether the user's lab sheet reports SI (`mmol/L`, `µmol/L`, `mmol/mol`) or conventional US (`mg/dL`, `%`) units. Call `get_clinical_methodology` for the target `tool` slug if you need to verify schema inputs or ranges.
2. **Compute deterministic metrics via `calculate_health_metric`.** Invoke `tool` values such as `hba1c`, `lipid`, `egfr` (CKD-EPI 2021), `fib4`, or `homa-ir` with anonymized inputs and the user's `lang` (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`). Never pass names or identifiable PHI.
3. **Pair results with condition guides.** Call `search_medical_guides` for 2-3 matching educational guides (e.g., CKD follow-up, fatty liver diet, HbA1c confounders).
4. **Present table, limitations, and citations.** Show a summary table with `clinicalStandard`, `formulaVersion`, and `lastMedicalReview`; note key exceptions (e.g., Friedewald LDL limits when triglycerides >= 400 mg/dL, persistent eGFR >= 3 months for CKD, HbA1c anemia/thalassemia caveats, lab-printed reference ranges taking precedence); and include the returned `canonicalUrl` and `methodologyUrl`.
