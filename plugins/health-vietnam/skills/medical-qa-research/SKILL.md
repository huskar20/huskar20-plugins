---
name: medical-qa-research
description: Use when the user asks medical, symptom, condition, medication, supplement, or preventive care questions in English, Vietnamese, Chinese, Thai, Indonesian, Lao, Khmer, or Burmese and needs cited Health Vietnam guides with red-flag safety screening.
---

# Evidence-Based Medical Q&A & Symptom Reference

## Prerequisites
- Requires the `health-vietnam` Remote MCP server (`https://healthvietnam.com/mcp`) from `.mcp.json`.

## Instructions
1. **Detect language and screen for medical red flags first.** Identify the user's language (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my`; default to `en`). If acute emergency signs appear (chest pain, FAST stroke signs, severe dyspnea, uncontrolled bleeding, anaphylaxis, suicidal crisis, or BP >= 180/120 mmHg with symptoms), lead with urgent emergency care guidance before educational content.
2. **Search curated medical guides.** Call `search_medical_guides` with focused clinical terms, the matched `lang`, and `limit: 6`.
3. **Expand related clinical context.** For follow-ups on related conditions, medications, or diets, call `get_medical_knowledge_graph` with the returned `slug` or specialty `topic` slug and the same `lang`.
4. **Respond with BLUF + canonical citations.** Present a concise direct takeaway, scannable clinical bullets, exact canonical `https://healthvietnam.com/...` URLs returned by the tools (never invent URLs), related interactive tool links when relevant, and an educational non-diagnostic disclaimer.
5. **Enforce clinical guardrails.** Never diagnose a patient, invent dosages, advise stopping prescribed medications, or send identifiable PHI over Remote MCP calls.
