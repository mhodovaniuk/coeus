# Coeus

AI-powered tribal knowledge mapper for microservices.

Coeus extracts institutional knowledge — non-obvious patterns, inter-service dependencies, configuration gotchas — from your codebases and produces concise, actionable context files. It turns the kind of knowledge that lives in senior engineers' heads into browsable documentation.

Named after the Greek Titan of intellect and wisdom.

## Background

In April 2026, Meta's engineering team published [How Meta used AI to map tribal knowledge in large-scale data pipelines](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/) — describing how they orchestrated 50+ specialized AI agents to extract undocumented context from a 4,100+ file data pipeline. The results were striking: AI context coverage went from ~5% to 100%, documented 50+ non-obvious patterns, reduced tool calls per task by 40%, and turned complex workflows that previously took two days into ~30-minute tasks.

Their core insight was the **"compass, not encyclopedia"** principle — context files should be ~64 lines containing just quick commands, key files, non-obvious patterns, and cross-references. Not exhaustive documentation, but enough to point an engineer (or AI agent) in the right direction.

**Coeus is an open-source implementation of this approach.** Built entirely as [Claude Code](https://claude.ai/code) commands and agents, it applies Meta's multi-phase pipeline — scan, analyze, critique, cross-reference — to any microservice workspace. No build system, no runtime dependencies.

## How It Works

Coeus orchestrates a pipeline of specialized AI agents that run in parallel across your services:

```
 1. Load configuration (coeus.yaml)
 2. Discover services (subdirs with .git/, filtered by services patterns)
 3. Scan file structures (parallel per service)
 4. Analyze tribal knowledge (parallel per service)
 5. Generate context files (parallel per service)
 6. Critique & improve (iterative, up to N rounds)
 7. Detect & fill gaps
 8. Cross-reference inter-service dependencies
 9. Synthesize index & dependency diagrams
10. Generate browsable MkDocs site
```

Each service gets analyzed against five tribal knowledge questions:
- What does this service do and what is its responsibility?
- What are common modification patterns engineers use?
- What non-obvious patterns cause build or runtime failures?
- What inter-service dependencies exist that aren't obvious from imports or configs?
- What tribal knowledge is buried in code comments, TODOs, or naming conventions?

## Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed
- Python 3.8+ (for MkDocs browsable site)

### MkDocs Setup (optional)

Install MkDocs and the required plugins to browse the generated documentation as a local site:

```bash
pip install mkdocs-material plantuml-markdown pymdown-extensions
```

This installs:
- **mkdocs-material** — Material theme (includes MkDocs itself)
- **plantuml-markdown** — renders PlantUML diagrams inline using the public PlantUML server
- **pymdown-extensions** — admonition, details, superfences, tabbed blocks

## Quick Start

1. Clone this repo and install the commands:

```bash
git clone https://github.com/mhodovaniuk/coeus.git
# Copy .claude/commands/coeus/ and .claude/agents/ into your workspace's .claude/ directory
```

2. Create a `coeus.yaml` in your workspace root using the interactive wizard:

```bash
claude
# then type:
/coeus/make-config
```

This will discover your services, let you pick which ones to analyze (all, by pattern, or specific names), and suggest a project name.

3. Run from your workspace root (the directory containing your service repos):

```bash
claude
# then type:
/coeus/run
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

## Workspace Layout

Coeus expects a workspace directory containing multiple service repositories:

```
workspace/
├── coeus.yaml                    <- configuration (name: my-project)
├── .coeus/my-project/            <- generated output under project name
│   ├── INDEX.md                  <- service map & onboarding guide
│   ├── auth-service.md           <- tribal knowledge context
│   ├── billing.md                <- tribal knowledge context
│   ├── gateway.md                <- tribal knowledge context
│   ├── service-dependencies.puml <- component diagram
│   ├── service-communication.puml <- sequence diagram
│   ├── mkdocs/                   <- MkDocs config directory
│   │   └── mkdocs.yml
│   └── last-run                  <- timestamp for incremental refresh
├── auth-service/                 <- git repo
├── billing-service/              <- git repo
└── gateway/                      <- git repo
```

Each immediate subdirectory with a `.git/` folder is treated as an independent service.

## Output

Following Meta's "compass, not encyclopedia" principle, each context file is capped at ~64 lines and contains:

- **Quick commands** — copy-paste recipes for common tasks
- **Key files** — the 3-5 files you actually need to know about
- **Non-obvious patterns** — the gotchas that cause build or runtime failures
- **Cross-references** — dependencies on other services that aren't obvious from imports

Additional output:
- **Index** (`.coeus/<name>/INDEX.md`) — service map, dependency graph, onboarding guide
- **Diagrams** (`.coeus/<name>/*.puml`) — PlantUML service dependency and communication diagrams
- **Browsable site** — MkDocs site you can serve locally (requires [MkDocs setup](#mkdocs-setup-optional)):

```bash
mkdocs serve -f .coeus/<name>/mkdocs/mkdocs.yml
```

Open `http://127.0.0.1:8000` to browse the generated documentation.

## Configuration

All settings live in `coeus.yaml`:

| Field | Default | Description |
|---|---|---|
| `name` | — | Project name; output goes to `<output.dir>/<name>/` |
| `services` | `["*"]` | Glob patterns matched against subdirectories with `.git/` |
| `include` | common source patterns | Glob patterns for files to analyze |
| `exclude` | build artifacts, deps | Glob patterns to skip |
| `output.dir` | `.coeus/` | Base output directory |
| `output.max_lines` | `64` | Context file length cap |
| `quality.critique_rounds` | `3` | Max critique-fix iterations |
| `quality.min_score` | `4.0` | Quality threshold (0-5) |
| `quality.min_improvement` | `0.1` | Minimum score delta between critique rounds |
| `questions` | 5 default questions | Tribal knowledge questions asked per service |

## Acknowledgments

This project is inspired by and based on Meta's engineering blog post: [How Meta used AI to map tribal knowledge in large-scale data pipelines](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/).

## License

MIT
