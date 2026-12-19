---
name: nutrition-and-diet-planner
description: Use when the user asks to calculate WHO Asia-Pacific BMI, BMR/TDEE calories, waist-to-height visceral fat risk, GLP-1 or fitness protein targets, or daily macro and fiber splits with multilingual diet guidance.
---

# Nutrition, Weight & Body-Composition Planner (WHO Asia-Pacific)

## Prerequisites
- Requires the `health-vietnam` Remote MCP server (`https://healthvietnam.com/mcp`) from `.mcp.json`.

## Instructions
1. **Gather anonymized metrics.** Collect adult age (>= 18), sex, height (cm), weight (kg), activity level, and goal; call `get_clinical_methodology` if you need to confirm input fields.
2. **Run exact calculations via `calculate_health_metric`.** Call `bmi` first (applying WHO Asia-Pacific cutoffs: >= 23.0 overweight, >= 25.0 obesity alongside Global reference), then run `protein`, `macro`, and/or `waist-body-fat` as appropriate.
3. **Fetch condition-matched diet guides.** Call `search_medical_guides` in the user's `lang` for sustainable meal patterns (DASH, low-GI diabetes, fatty liver, high-fiber).
4. **Output metrics, caveats, and canonical links.** Summarize BMI, BMR, TDEE, calorie targets, and macro/fiber grams; explain WHO Asia-Pacific cardiometabolic risk cutoffs; note exclusions (pediatrics, pregnancy, non-dialysis CKD protein restrictions); and link returned `canonicalUrl` pages on `https://healthvietnam.com`.
