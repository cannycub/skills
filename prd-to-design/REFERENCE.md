# Document templates

## docs/technical-design.md

**No code anywhere in this file.** Describe shapes and contracts in prose.

```md
# Technical Design: <feature name>

> Derived from: <PRD link / issue number>

## Overview

A few sentences on what the system does and how the components fit together,
in the domain's own vocabulary (per CONTEXT.md).

## Components

For each component:

### <Component name>

- **Responsibility**: the one job this component owns.
- **Domain role**: bounded context / aggregate / domain service / repository /
  application service — and which one, in DDD terms.
- **Interface**: the operations it exposes, their inputs and outputs, and what
  complexity it hides. (Shape only — no code. Chosen via /design-an-interface.)
- **Dependencies**: which other components it collaborates with.
- **Seam**: where this component is tested, and whether the seam is existing or new.

## Data & contracts

Key domain entities, value objects, and the contracts between components —
described, not coded.

## Open questions

Anything still unresolved that affects the design.
```

## docs/tech-stack.md

```md
# Tech Stack: <feature or project name>

## Overall

| Component | Technology |
| --------- | ---------- |
| <component> | <technology + version if relevant> |

## Reasoning

### <Component> → <Technology>

Why this technology was chosen. If it follows a previous choice for a similar
component, say so explicitly (e.g. "Same as the Billing service — keeping all
internal services on C# for consistency, confirmed with the user").
```

Keep the **Overall** table complete and scannable — every component in the
technical design should appear. The **Reasoning** section carries the "why",
including consistency decisions where one component's tech was reused for another.
