---
name: plantuml-style
description: >
  Coding standards and visual style guide for PlantUML diagrams (.puml files). Use this skill whenever
  creating, modifying, or reviewing PlantUML diagrams in any HRZN project — including state machines,
  sequence diagrams, component/C4 diagrams, and activity flows. Triggers on: writing .puml files,
  "create a diagram", "draw a flow", "add a state machine", architecture diagrams, or any task that
  produces PlantUML output. Always consult this skill before writing any .puml file to ensure visual
  consistency across the project.
---

# PlantUML Style Guide

Every `.puml` diagram in the project must look like it belongs to the same family — consistent colors,
typography, spacing, and level of detail. This skill defines the visual language.

## Core Principles

1. **Clarity over completeness.** A diagram that communicates one idea well beats one that shows
   everything. If a viewer needs more than 10 seconds to grasp the main flow, the diagram is too busy.
2. **Semantic color.** Colors encode meaning (active, terminal, warning), not decoration. Same meaning
   → same color across all diagrams.
3. **Numbered steps for processes.** Any flow with sequential steps uses explicit `(1)`, `(2)`, `(3)`
   numbering so readers can follow the order without tracing arrows.
4. **One diagram, one concern.** Don't combine a state machine with a sequence diagram. Split them.
5. **Consistent vocabulary.** Labels use the same terms as the domain glossary.

## Shared Style Include

All diagrams import `style.iuml` from the skill folder. The style file is located at:
`.claude/skills/plantuml-style/style.iuml`

Use a relative path from your `.puml` file's location:

```plantuml
!include ../../.claude/skills/plantuml-style/style.iuml   ' adjust ../depth to match your file location
```

Before writing any diagram, read `.claude/skills/plantuml-style/style.iuml` to understand the current palette and skinparams.
The file includes a semantic color palette comment block — use those colors for per-element overrides:

```plantuml
' State diagrams — color by lifecycle phase:
state ACTIVE    as "ACTIVE"    #C8E6C9 : Gameplay in progress
state CANCELLED as "CANCELLED" #EF9A9A : Cancelled by operator

' Component diagrams — color rectangles by domain concern:
rectangle "<b>Active Bonus</b>" as active #E8F5E9 {
  component "Casino Engine" as spin #E8F5E9
}

' Sequence diagrams — color participants by role:
participant "Lifecycle" as lc #E8F5E9
participant "Casino"    as sp #BBDEFB
```

Don't override arrow colors per-arrow, fonts per-element, or the diagram background (`#FEFEFE`).

## Diagram Types

The project uses four diagram types. Each has specific rules. Read `references/diagram-types.md`
for complete templates and examples for each type.

### State Machine (`@startuml`)

Use for lifecycle and status transitions (bonus states, order states, etc.).

- Every state gets a **color** from the semantic palette and a **one-line description** (`:` syntax)
- Group states visually: initial → active → transitional → terminal
- Terminal states connect to `[*]`
- Include a **legend** mapping colors to meaning
- Use `<<choice>>` pseudostates for conditional branching
- Use `[hidden]` arrows only for layout nudges, never to hide real transitions

### Sequence Diagram

Use for request flows, multi-service coordination, and API interactions.

- Participants colored by role (orchestrator = green, service A = blue, service B = purple, external = grey)
- Use `==` dividers with **bold numbered labels**: `== <b>(1) Activation</b> ==`
- Notes for async/background work — colored to match their participant
- Bold status changes: `status = **ACTIVE**`
- Keep to 5-7 participants max. If more are needed, split into sub-diagrams
- Show the happy path. Error/edge paths get their own diagram

### Component / C4 Diagram

Use for high-level architecture, service topology, and data flow.

- Use `rectangle` for bounded contexts, `component` for internal parts
- `cloud` for external systems, `queue` for message brokers, `database` for stores
- Color rectangles by domain concern (config = blue, active = green, terminal = red, reporting = purple)
- Solid arrows (`-->`) for synchronous calls, dotted arrows (`..>`) for events/async
- Label every arrow with protocol and purpose: `gRPC: start bonus`, `Kafka: status event`
- Maximum 12 elements per diagram. Beyond that, create a zoomed-in sub-diagram

### Activity / Flow Diagram

Use for decision trees, business process flows, and algorithm visualization.

- Number every step: `:(1) Validate input;`, `:(2) Check eligibility;`
- Use `if/else` for decisions — keep conditions short (< 40 chars)
- Swimlanes (`|Service|`) for cross-service flows
- Color partitions by service/actor
- Max 15 steps. If longer, decompose into sub-activities

## Anti-Patterns

Avoid these common mistakes:

| Don't | Do instead |
|-------|-----------|
| Default PlantUML colors (grey boxes) | Apply semantic palette from `style.iuml` |
| Unnamed arrows | Label every arrow with action or protocol |
| > 12 elements in one diagram | Split into overview + detail diagrams |
| ASCII art or text-based diagrams | Always use PlantUML `.puml` files |
| Mixing concerns (states + sequences) | One diagram type per file |
| Walls of text in notes | 2-3 lines max per note, use bullet dashes |
| Generic titles ("Flow Diagram") | Domain-specific: "Bonus Lifecycle — State Transitions" |
| Repeating skinparams in every file | Import root `style.iuml` via relative path |

## File Naming

```
{subject}-{diagram-type}.puml
```

Examples:
- `bonus-lifecycle-states.puml` (state machine)
- `dual-service-completion.puml` (sequence)
- `high-level-flow.puml` (component)
- `bonus-assignment-flow.puml` (component/activity)
- `balance-engine-states.puml` (state machine)

## Checklist Before Committing a Diagram

1. Does it import root `style.iuml` (via relative path)?
2. Is the title descriptive with bold domain name? `<size:16><b>Domain</b> — Specific Topic</size>`
3. Are all states/participants colored from the semantic palette?
4. Are sequential steps numbered?
5. Is there a legend for state diagrams?
6. Are arrows labeled?
7. Does it render cleanly at default zoom (no overlapping labels)?
8. Is the element count within limits (≤12 components, ≤7 participants, ≤15 activity steps)?
