---
name: design
description: "Grill the user on a plan or design, informed by the project's domain language (CONTEXT.md) and coding standards (CODE-STANDARDS.md). Refines the current plan with resolved decisions."
---

# Design

Before asking any questions, read these files if they exist in the repo root:

- `CONTEXT.md` — the project's domain glossary. Use its vocabulary throughout the session. Challenge the user when their language conflicts with it.
- `CODE-STANDARDS.md` — the project's coding standards. Constrain design decisions to align with these standards.

Then run a grilling session using the `/grill-me` skill, combined with the `/domain-modeling` skill:

- Interview relentlessly, one question at a time, recommending an answer for each
- If a question can be answered by exploring the codebase, explore the codebase instead of asking
- Challenge terms against the glossary in `CONTEXT.md`
- Sharpen fuzzy or overloaded language — propose precise canonical terms
- Cross-reference claims with code to surface contradictions
- Update `CONTEXT.md` inline when a term is resolved
- Offer ADRs sparingly (only when hard to reverse, surprising without context, and the result of a real trade-off)

When decisions are resolved, update the current plan file with them. Do not produce a separate spec file.
