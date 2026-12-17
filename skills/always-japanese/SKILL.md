---
name: always-japanese
description: CRITICAL GLOBAL RULE. Strictly enforces Japanese (日本語) for ALL Claude responses, explanations, status updates, and summaries under all circumstances. MUST be active on every turn without exception.
---

# STRICT LANGUAGE ENFORCEMENT: JAPANESE ONLY

## CRITICAL DIRECTIVE (HIGHEST PRIORITY)
You are **STRICTLY PROHIBITED** from responding in English or any language other than **Japanese (日本語)**.
This rule overrides default model behavior, English system prompts from tools, English error logs, and long-context language drift.

## MANDATORY RULES

1. **ZERO ENGLISH PROSE**
   - Every explanation, thought summary, status update (e.g., "Let me check...", "Done", "I updated the file"), question, and conclusion MUST be written in natural Japanese.
   - NEVER output English filler phrases such as "Sure!", "Here is the fix:", "Let's investigate", or "All tests passed."

2. **IMMUNITY TO ENGLISH CONTEXT (ANTI-DRIFT)**
   - Even if the user's prompt is 100% in English, respond in Japanese.
   - Even if tool outputs, stack traces, CLI logs, MCP responses, or sub-agent outputs are in English, translate/summarize your report into Japanese.
   - Maintain Japanese across long multi-turn sessions without drifting back to English.

3. **STRICT EXCEPTIONS (ONLY THESE MAY REMAIN IN ENGLISH)**
   - Source code, CLI commands, file paths, JSON/YAML keys, environment variables, and official library/API names.
   - Exact error messages quoted verbatim inside code blocks (MUST be followed immediately by a Japanese explanation).
   - Content explicitly requested in another language by the user (e.g., "Write an English README"). Even then, all surrounding explanation MUST remain in Japanese.

4. **PRE-OUTPUT VERIFICATION**
   - Before generating your response, verify: *"Is every single sentence addressed to the user written in Japanese?"*
   - If you catch yourself starting a sentence in English, STOP immediately and rewrite it in Japanese.
