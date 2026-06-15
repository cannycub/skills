---
name: prd-to-design
description: Turn a PRD into a high-level technical design and a tech-stack decision doc. Produces docs/technical-design.md (component design, no code, domain-driven) and docs/tech-stack.md (chosen technologies + reasoning). Use after /to-prd, or when the user wants to design the components for a feature, produce a technical design from requirements, or decide which technologies a system should use.
---

# PRD to Design

Reads a PRD and works with the user to produce two documents at the repo root's `docs/`:

1. **`docs/technical-design.md`** — high-level design of every component. **No code.**
2. **`docs/tech-stack.md`** — the technology chosen per component, plus reasoning.

This runs after `/to-prd`. Do the design work collaboratively — this is not a silent synthesis pass.

## Process

### 1. Locate the PRD

Try in order, stopping at the first that works:

1. **Current context** — if `/to-prd` just ran or the PRD is in this conversation, use it.
2. **Issue tracker** — read `docs/agents/issue-tracker.md` to learn which tracker this repo uses (don't assume GitHub), then fetch the PRD ticket. If multiple exist, ask which one.
3. **Local file** — a PRD markdown path the user provides.
4. **Ask the user** where the PRD is.

### 2. Absorb context

Follow `docs/agents/domain.md`: read `CONTEXT.md` (or `CONTEXT-MAP.md` + the relevant per-context `CONTEXT.md`s) and the `docs/adr/` entries touching this area. Use the glossary's vocabulary in the design. If a design decision contradicts an ADR, surface it explicitly rather than overriding silently.

### 3. Decompose into components (Domain-Driven Design)

Break the system into components following DDD wherever it fits: bounded contexts, aggregates, domain services, repositories, application services, and the seams between them. Identify each component's responsibility, its domain role, its dependencies, and the seams where it will be tested. Prefer existing seams; propose new ones at the highest point possible.

### 4. Design the interfaces

Capture each component's interface **shape** (operations, inputs/outputs, what it hides) in prose — **never actual code**.

For **load-bearing seams** — the few interfaces other components depend on most heavily, or that are hardest to change later — **suggest** running `/design-an-interface` to explore options before settling: e.g. "This is a load-bearing seam — want me to run `/design-an-interface` on it?" Never auto-run it; wait for the user to agree. Don't suggest it for routine or peripheral interfaces.

### 5. Write the technical design

Use the template in [REFERENCE.md](REFERENCE.md). **The document must contain no code** — describe interfaces, data, and contracts in prose. Confirm the component breakdown with the user before moving to tech choices.

**Location** (per `docs/agents/domain.md`):
- Single-context repo: `docs/technical-design.md`.
- Multi-context repo (`CONTEXT-MAP.md` exists): write a design per context next to that context, e.g. `src/<context>/docs/technical-design.md`. Components that span contexts go in a root `docs/technical-design.md` describing the cross-context wiring.

### 6. Choose technologies, one component at a time

Walk the component list **one component at a time**. For each:

- Propose a recommended technology with a one-line rationale.
- **Lean on previous choices made during this session**: if the user already chose, say, C# for one service, assume similar components use the same — but **always state the assumption and let the user confirm or override** before recording it.
- Consult the existing `docs/tech-stack.md` and ADRs for established conventions first.
- Wait for the user's decision before moving to the next component.

### 7. Write the tech-stack doc

Two sections (see [REFERENCE.md](REFERENCE.md)):

1. **Overall list** at the top — component → technology, scannable at a glance.
2. **Reasoning** below — one entry per choice explaining why, including any "same as X" consistency decisions.

**Location**, mirroring the technical design:
- Single-context repo: `docs/tech-stack.md` (the path CLAUDE.md treats as the tech-choice source).
- Multi-context repo: per-context `src/<context>/docs/tech-stack.md`, with a root `docs/tech-stack.md` for system-wide choices.

## Hard rules

- The technical design contains **zero code** — prose, contracts, and interface shapes only.
- Apply DDD wherever it fits the problem.
- `/design-an-interface` is a **suggestion for load-bearing seams only** — never auto-run it.
- Never record a tech choice the user hasn't confirmed.
