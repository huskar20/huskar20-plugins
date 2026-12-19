# Health Vietnam

Multilingual health knowledge and clinical calculator plugin connected to Health Vietnam's zero-auth Streamable HTTP Remote MCP server (`https://healthvietnam.com/mcp`). Includes 5 clinical/nutrition Agent Skills backed by 5 read-only MCP tools, 16 core (41 total) calculators & screeners (WHO Asia-Pacific cutoffs, SI `mmol/L` & conventional `mg/dL`), and cited medical guides across 8 live site editions (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`) + 7 global language gateways (`ru`, `pt`, `fr`, `de`, `ja`, `ko`, `hi`).

## What's inside

| Skill | Invoke with | What it does |
|---|---|---|
| **medical-qa-research** | "what does this symptom mean" / medical condition questions | Screens red flags first, retrieves cited evidence-based guides via `search_medical_guides`, and expands context via `get_medical_knowledge_graph`. |
| **lab-result-interpreter** | "interpret my HbA1c / lipids / eGFR / FIB-4" | Confirms SI (`mmol/L`, `µmol/L`) vs US (`mg/dL`) units and runs deterministic calculations (`hba1c`, `lipid`, `egfr`, `fib4`, `homa-ir`) with clinical exceptions. |
| **nutrition-and-diet-planner** | "calculate my WHO Asia-Pacific BMI / TDEE / protein" | Computes WHO Asia-Pacific BMI (>= 23 overweight, >= 25 obesity), BMR/TDEE, waist-to-height ratio, and ISSN protein/macro splits paired with therapeutic diets. |
| **maternal-and-family-wellness** | "due date / blood pressure / sleep / exercise calories" | Runs pregnancy dating (`due-date`), VNHA/ESC blood pressure & MAP staging, 90-minute sleep/hydration plans, and 2024 Compendium MET exercise zones. |
| **sea-multilingual-health-navigator** | "find health guides in Vietnamese / Thai / Indonesian..." | Maps 28 specialties and 961 A-Z hubs across 8 Southeast Asian & international languages for bilingual reference and patient education. |

## Requirements & Safety Notice

- Uses the public zero-auth Remote MCP endpoint (`https://healthvietnam.com/mcp`) configured in `.mcp.json`; no API key or user account is required.
- **Privacy:** Parameters sent to `calculate_health_metric`, `search_medical_guides`, and other MCP tools traverse HTTPS to `healthvietnam.com`. Strip names, IDs, dates of birth, and other identifiable PHI before invoking remote tools; only pass anonymized numbers.
- **Educational Scope:** All outputs are for health education and methodology reference only (`CC BY 4.0`) and do not replace evaluation, diagnosis, or treatment by a licensed clinician.
