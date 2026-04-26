# Coeus — Analyze Service

Deep-dive analysis of a single service. Interactive — the user can ask follow-up questions.

## Arguments

$ARGUMENTS should be a path to the service directory (relative or absolute). If empty, ask the user which service to analyze.

## Steps

### 1. Load Configuration

Read `coeus.yaml` from the repository root. Extract `questions`.
If `coeus.yaml` doesn't exist, use default questions.

### 2. Validate

Check that the service path exists. If it doesn't, list available top-level directories and ask the user to pick one.

### 3. Analyze

This runs inline (no agent) for interactivity.

1. Use Glob to list source files in the service
2. Use Grep to find key patterns: entry points, configs, TODOs, error handling, API contracts, message queue bindings
3. Read the most important files
4. Answer each question from config with specific file:line citations

### 4. Present

Print the analysis. Then tell the user they can ask follow-up questions about this service's tribal knowledge.

Do NOT write any files unless the user explicitly asks to save the analysis.
