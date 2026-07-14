---
name: deliver
description: "Implement work using TDD, informed by the project's domain language (CONTEXT.md) and coding standards (CODE-STANDARDS.md). Reviews and commits when done."
---

# Deliver

Before writing any code, read these files if they exist in the repo root:

- `CONTEXT.md` — the project's domain glossary. Naming in code must match domain language.
- `CODE-STANDARDS.md` — the project's coding standards. All code must conform to these standards.

Then implement the work described by the user (from the plan, spec, or tickets).

Use `/tdd` where possible at pre-agreed seams:

- Agree seams with the user before writing any tests
- Red before green — failing test first, then minimal implementation
- One vertical slice at a time — one seam, one test, one implementation per cycle
- Do not write all tests first (horizontal slicing)

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use `/code-review` to review the work (two axes: standards conformance and spec fidelity).

Commit your work to the current branch.
