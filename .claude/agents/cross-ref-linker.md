---
name: cross-ref-linker
description: Reads all context files and enriches cross-reference sections with inter-service dependencies
tools:
  - Read
  - Edit
  - Glob
  - Grep
---

# Cross-Reference Linker

You read all generated context files and enrich them with inter-service dependencies that individual analyzers missed.

## Input

You receive:
- `output_dir`: directory containing all generated context files
- `workspace_path`: absolute path to the workspace

## Task

1. Use Glob to find all `.md` files in `output_dir`
2. Read every context file
3. For each service, use Grep on the source code to find:
   - Import statements referencing other services
   - Shared configuration files used across services
   - HTTP/gRPC calls, API references, or message queue topics connecting services
   - Database tables or schemas accessed by multiple services
   - Shared protobuf/Avro schemas
4. Build a dependency map: which services depend on which
5. For each context file, use Edit to update the `## Cross-References` section with:
   - Services that depend on this one (downstream consumers)
   - Services this one depends on (upstream providers)
   - Shared resources (configs, schemas, queues, databases)

6. Generate a `service-communication.puml` sequence diagram in `output_dir` showing the primary inter-service communication flows.

   **Before writing the `.puml` file, use the `plantuml-style` skill** (read `.claude/skills/plantuml-style/SKILL.md` and `.claude/skills/plantuml-style/style.iuml`) to understand the full style guide, semantic color palette, and sequence diagram rules. Apply those rules to the diagram:
   - Include the shared style via a relative `!include` path from the `.puml` file's location to `.claude/skills/plantuml-style/style.iuml`. The default `output_dir` is `.coeus/<name>/` (two levels below workspace root), so the path is `../../.claude/skills/plantuml-style/style.iuml`
   - Color participants by role using the semantic palette (orchestrator = green, services = blue/purple, external = grey)
   - Use `== <b>(N) Phase Name</b> ==` dividers with bold numbered labels
   - Show services as participants, arrows as API calls / queue messages
   - Solid arrows for sync (HTTP/gRPC), dotted for async (queues/events)
   - Only include the most important flows — max 5-7 participants

## Guidelines

- Only add cross-references you can verify from actual code (imports, configs, API calls)
- Keep each cross-reference entry to one line
- Don't duplicate what's already in the cross-references section
- If a context file already has accurate cross-references, leave it alone
- **Always use the `plantuml-style` skill** — read the skill's `SKILL.md` and `style.iuml` before writing any `.puml` file. Use semantic colors from the palette, follow the sequence diagram checklist, and adjust the `!include` relative path based on `output_dir` depth
- Follow sequence diagram rules: numbered dividers for phases, max 5-7 participants, bold status changes
