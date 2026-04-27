# Coeus — Full Pipeline

Run the complete tribal knowledge extraction pipeline. Coeus runs from a workspace folder containing multiple microservices, each in its own subfolder that is an independent git repository.

```
workspace/           ← Coeus runs here
├── coeus.yaml
├── auth-service/    ← git repo
├── billing-service/ ← git repo
├── gateway/         ← git repo
└── ...
```

## Steps

### 1. Load Configuration

Read `coeus.yaml` from the current working directory. Extract:
- `name`: project name (required)
- `services`: glob patterns for service directories (default: `["*"]`)
- `include` / `exclude`: file glob patterns
- `output.dir`: base output directory (default: `.coeus/`)
- `output.max_lines`: max lines per context file (default: 64)
- `quality.critique_rounds`: max critique iterations (default: 3)
- `quality.min_score`: minimum quality score 0-5 (default: 4.0)
- `quality.min_improvement`: minimum score delta between rounds (default: 0.1)
- `questions`: list of tribal knowledge questions

Compute the effective output path: `{output.dir}/{name}/` (e.g. `.coeus/my-project/`).

If `coeus.yaml` doesn't exist, tell the user to run `/coeus/make-config` first.

### 2. Discover Services

List immediate subdirectories of the workspace folder. Each subdirectory that contains a `.git/` directory is a candidate service. Filter candidates against the `services` glob patterns from config — only include directories whose names match at least one pattern.

For each matched service, spawn a **service-scanner** agent **in parallel**:
- Pass the service directory path, `include`, and `exclude` patterns from config
- Each agent returns a structured overview of that service (file count, primary language, summary)

### 3. Analyze Services (Parallel)

For each discovered service, spawn a **service-analyzer** agent **in parallel**:
- Pass the service path, service name (folder name), and questions from config
- Each agent returns analysis text with answers to all questions

Wait for all analyzers to complete.

### 4. Generate Context Files (Parallel)

For each service analysis, spawn a **context-writer** agent **in parallel**:
- Pass service name, analysis text, output path (`{output.dir}/{name}/{service_name}.md`), and `max_lines`
- Each agent writes one context file

Wait for all writers to complete.

### 5. Critique and Fix (Parallel)

For each generated context file, spawn a **critic-fixer** agent **in parallel**:
- Pass the context file path (in `{output.dir}/{name}/`), source service path, `critique_rounds`, `min_score`, `min_improvement`, and `max_lines`
- Each agent runs its internal critique-fix loop

Wait for all critics to complete. Report which files passed and which remain below threshold.

### 6. Fill Gaps

Spawn a **gap-detector** agent:
- Pass the full service list, output directory (`{output.dir}/{name}/`), and workspace path
- The agent returns a list of missed services

For each gap found, spawn **service-analyzer** → **context-writer** → **critic-fixer** chains (parallel per gap).

### 7. Link Cross-References

Spawn a **cross-ref-linker** agent:
- Pass the output directory (`{output.dir}/{name}/`) and workspace path
- The agent reads all context files, enriches cross-reference sections, and generates `service-communication.puml` (sequence diagram of inter-service flows)

### 8. Synthesize Index

Spawn a **knowledge-synthesizer** agent:
- Pass the output directory (`{output.dir}/{name}/`) and workspace name
- The agent creates `INDEX.md` and `service-dependencies.puml` (component diagram of service topology)

All `.puml` diagrams must include the shared style from `.claude/skills/plantuml-style/style.iuml`.

### 9. Generate MkDocs Site

Spawn a **mkdocs-generator** agent:
- Pass the output directory (`{output.dir}/{name}/`) and workspace name
- The agent creates `mkdocs.yml` in the `mkdocs/` subdirectory and inlines PlantUML diagrams into INDEX.md

The site can be served locally with `mkdocs serve -f {output.dir}/{name}/mkdocs/mkdocs.yml`.

### 10. Report

Print a summary:
- Total services processed
- Context files generated
- Quality scores (pass/fail per file)
- Gaps found and filled
- Diagrams generated
- MkDocs site: `mkdocs serve -f {output.dir}/{name}/mkdocs/mkdocs.yml`
- Location of output: `{output.dir}/{name}/`
