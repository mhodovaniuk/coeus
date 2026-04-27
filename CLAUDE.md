# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is Coeus

Coeus is an AI-powered tribal knowledge mapper for microservices. It extracts institutional knowledge — non-obvious patterns, inter-service dependencies, configuration gotchas — from codebases and produces concise, actionable context files.

Implemented entirely as Claude Code commands and agents. No build system, no runtime dependencies.

## Workspace Model

Coeus runs from a workspace folder containing multiple microservices. Each immediate subdirectory with a `.git/` folder is treated as an independent service:

```
workspace/              ← run /coeus/run here
├── coeus.yaml          ← configuration (name: my-project)
├── .coeus/my-project/  ← generated output under name
├── auth-service/       ← git repo
├── billing-service/    ← git repo
└── gateway/            ← git repo
```

## Commands

| Command | Purpose |
|---|---|
| `/coeus/make-config` | Interactive wizard — creates `coeus.yaml` with service selection and project name |
| `/coeus/run` | Full pipeline — scan, analyze, generate, critique, fix, link, synthesize |
| `/coeus/explore` | Quick service map — read-only, no files written |
| `/coeus/analyze <path>` | Interactive deep-dive on a single service |
| `/coeus/critique` | Score and fix existing context files |
| `/coeus/refresh` | Incremental update — only re-analyze changed services |

## Architecture

### Pipeline Flow

```
/coeus/run
  1. Discover services (subdirs with .git/)
  2. service-scanner agents (parallel per service)
  3. service-analyzer agents (parallel per service)
  4. context-writer agents (parallel per service)
  5. critic-fixer agents (parallel per file, loops up to critique_rounds)
  6. gap-detector → fills gaps with analyzer+writer+critic chains
  7. cross-ref-linker (enriches cross-references, generates service-communication.puml)
  8. knowledge-synthesizer (creates INDEX.md, generates service-dependencies.puml)
  9. mkdocs-generator (creates MkDocs site from all output)
```

### Agents

Defined in `.claude/agents/`. Each agent is a self-contained markdown file with a frontmatter block declaring its name, tools, and description.

- **service-scanner** — discovers file structure within a service (Glob-only, no file reads)
- **service-analyzer** — answers tribal knowledge questions with file:line citations
- **context-writer** — distills analysis into a concise context file (max_lines cap)
- **critic-fixer** — scores context files 0-5, rewrites if below min_score, loops up to critique_rounds
- **gap-detector** — compares generated files against discovered services to find gaps
- **cross-ref-linker** — reads ALL context files to find inter-service dependencies individual analyzers missed
- **knowledge-synthesizer** — creates INDEX.md with service map, dependency graph, onboarding guide
- **mkdocs-generator** — generates MkDocs site (mkdocs.yml) from all context files and diagrams

### Configuration

All settings in `coeus.yaml` at workspace root. Key fields:
- `name` — project name; output is stored under `output.dir/name/` (e.g. `.coeus/my-project/`)
- `services` — glob patterns matched against subdirectories with `.git/` (default `["*"]` = all services; e.g. `["reward-*", "auth-*"]`)
- `include`/`exclude` — glob patterns for files to analyze
- `output.dir` — output location (default `.coeus/`)
- `output.max_lines` — context file length cap (default 64)
- `quality.critique_rounds` — max critique-fix iterations (default 3)
- `quality.min_score` — quality threshold 0-5 (default 4.0)
- `quality.min_improvement` — minimum score delta between critique rounds (default 0.1)
- `questions` — tribal knowledge questions asked per service

### Output Structure

- `.coeus/<name>/<service_name>.md` — one per service (Quick Commands, Key Files, Non-Obvious Patterns, Cross-References)
- `.coeus/<name>/INDEX.md` — top-level summary with service map and onboarding guide
- `.coeus/<name>/service-dependencies.puml` — component diagram of service topology
- `.coeus/<name>/service-communication.puml` — sequence diagram of inter-service flows
- `.coeus/<name>/mkdocs/mkdocs.yml` — MkDocs configuration for browsable site
- `.coeus/<name>/last-run` — timestamp for incremental refresh

### Viewing Output

```bash
mkdocs serve -f .coeus/<name>/mkdocs/mkdocs.yml
```

### PlantUML Diagrams

All `.puml` diagrams use the shared style from `.claude/skills/plantuml-style/style.iuml`. Include it via relative path:
```plantuml
!include ../../.claude/skills/plantuml-style/style.iuml
```
