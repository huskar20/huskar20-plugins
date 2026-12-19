---
name: sea-multilingual-health-navigator
description: Use when the user wants to browse Health Vietnam's 28 clinical specialties, 131 sub-specialties, or 961 A-Z health topics across Vietnamese, English, Chinese, Thai, Indonesian, Lao, Khmer, or Burmese, or compare bilingual medical terminology.
---

# Southeast Asia 8-Language Health & Clinical Navigator

## Prerequisites
- Requires the `health-vietnam` Remote MCP server (`https://healthvietnam.com/mcp`) from `.mcp.json`.

## Instructions
1. **Map specialties in the target language.** Call `list_health_topics` with `lang` set to `vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, or `my` to retrieve live specialty counts and localized canonical URLs without guessing slugs.
2. **Retrieve bilingual equivalents when comparing languages.** Run `list_health_topics` or `search_medical_guides` + `get_medical_knowledge_graph` in both languages (e.g., `en` + `vi` or `th`) to build a side-by-side bilingual comparison table with canonical `https://healthvietnam.com` links.
3. **Surface A-Z directories and interactive tools.** Reference localized A-Z hubs (`/health-a-z`, `/conditions-a-z`, `/nutrition-a-z`, `/en/tools`, etc.) as returned by the tools, plus an educational non-diagnostic disclaimer.
