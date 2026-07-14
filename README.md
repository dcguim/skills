# Claude Code Skills: Design & Deliver

A minimal two-skill pipeline for solo development and prototyping with [Claude Code](https://claude.ai/code).

**Plan → Design → Deliver**

## Skills

### `/design`

Grills you on every aspect of your plan, one question at a time. Reads your project's `CONTEXT.md` and `CODE-STANDARDS.md` so the conversation stays grounded in your domain language and coding standards. Resolved decisions go back into the plan — no separate spec files.

### `/deliver`

Implements work using TDD, informed by the same `CONTEXT.md` and `CODE-STANDARDS.md`. Agrees on test seams before writing any tests, runs the red-green loop in vertical slices, reviews the result, and commits.

## Dependencies

Both skills delegate to Matt Pocock's Claude Code skills:

- **`/tdd`** — red → green loop, seam-based testing, anti-pattern guardrails. Used by `/deliver` during implementation.
- **`/code-review`** — two-axis review (standards conformance + spec fidelity). Used by `/deliver` after implementation.
- **`/grill-me`** — relentless one-question-at-a-time interview. Used by `/design` for the grilling loop.
- **`/domain-modeling`** — glossary maintenance, term sharpening, ADR authoring. Used by `/design` to keep `CONTEXT.md` current.

Install them from [mattpocock/claude-code-skills](https://github.com/mattpocock/claude-code-skills) or ensure they're available in your `~/.claude/skills/` directory.

## Setup

### Install the skills

Copy `design/` and `deliver/` into your Claude Code skills directory:

```bash
cp -r design/ deliver/ ~/.claude/skills/
```

### Create `CONTEXT.md`

A domain glossary at your repo root. Defines the canonical terms for your project so code, tests, and conversations use the same language.

```markdown
# My Project Domain

One or two sentences describing what this context is.

## Language

**Order**:
A request from a customer for one or more products, tracked from placement through fulfillment.
_Avoid_: purchase, transaction

**Customer**:
A person or organization that places orders.
_Avoid_: client, buyer, account
```

Rules:
- **Be opinionated** — pick one term per concept, list alternatives under `_Avoid_`
- **Keep definitions tight** — one or two sentences, define what it IS, not what it does
- **Only domain terms** — general programming concepts don't belong

### Create `CODE-STANDARDS.md`

Your project's coding standards at the repo root. These are the rules `/deliver` enforces during implementation and `/code-review` checks against.

```markdown
# Coding Standards

## 1. Deep Modules Over Shallow Ones

Prefer few methods that each do a lot over many methods that each do little.
A service with 3 general-purpose methods beats one with 12 special-purpose methods.

## 2. Push Specialization Upward

Lower modules should be general-purpose. Specialization belongs in routes and UI.

    Routes (specialized) → Services (general-purpose) → Models (general-purpose)

## 3. Comments: Capture What Code Cannot

Interface comments describe *what* and *why*. Don't repeat code.
```

Write whatever standards matter to your project. The skills read the file as-is — there's no required format beyond being readable markdown.

## Workflow

```
1. Enter plan mode          →  sketch an approach
2. /design                  →  get grilled, refine the plan
3. Exit plan mode           →  approve the plan
4. /deliver                 →  TDD implementation, review, commit
```
