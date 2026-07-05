---
description: Save a durable, verified memory to AxiomSeal. Use when the user wants to remember a fact, decision, or learning across sessions ("remember this", "save this insight", "merke dir").
---

# Remember (AxiomSeal)

Save the following as a verified memory: "$ARGUMENTS"

Steps:
1. Structure the content before writing — AxiomSeal scores completeness. Include:
   - **What** happened / what the fact is
   - **Why** it matters (context, root cause)
   - **How** to apply it (concrete steps, paths, commands if technical)
2. Call the `eon_create` tool with a concise `title`, the structured `content`, and `type: "semantic"`.
3. Report back the returned `memory_id`, the validation result (tests passed) and the quality score.
4. If validation warns about completeness, improve the structure once and retry.

Never store credentials, payment data, or sensitive personal information.
