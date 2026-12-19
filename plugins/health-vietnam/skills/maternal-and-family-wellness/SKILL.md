---
name: maternal-and-family-wellness
description: Use when the user wants pregnancy due-date milestones, blood pressure or MAP classification, 90-minute sleep cycle and hydration planning, or MET exercise heart-rate zones across 8 languages.
---

# Maternal, Cardiovascular, Sleep & Fitness Wellness Coach

## Prerequisites
- Requires the `health-vietnam` Remote MCP server (`https://healthvietnam.com/mcp`) from `.mcp.json`.

## Instructions
1. **Verify schema & compute via `calculate_health_metric`.** Call `get_clinical_methodology` if input names need verification, then invoke `due-date`, `blood-pressure` (VNHA/ESC/AHA classification + MAP), `sleep` (hydration + 90-minute cycles), or `exercise-calories` (2024 Compendium MET + Karvonen/Tanaka HR zones) using the user's `lang` and anonymized inputs.
2. **Enrich with relevant wellness guides.** Call `search_medical_guides` for 2-4 matched educational articles (prenatal screening, home BP measurement, CBT-I sleep hygiene, safe cardio).
3. **Apply clinical safety flags.** Treat BP >= 180/120 mmHg with chest pain, dyspnea, neurological deficits, or visual changes as urgent emergencies; note first-trimester CRL ultrasound priority for pregnancy dating, non-contraceptive status of calendar tracking, fluid-restriction caveats in heart failure/CKD, and medication effects (e.g., beta-blockers) on target heart rates.
4. **Cite canonical URLs.** Include returned `canonicalUrl` and `methodologyUrl` links on `https://healthvietnam.com`.
