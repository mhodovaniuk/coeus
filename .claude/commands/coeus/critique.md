# Coeus — Critique

Score and optionally fix existing context files.

## Steps

### 1. Load Configuration

Read `coeus.yaml` from the repository root. Extract:
- `name`: project name
- `output.dir`: base output directory
- `quality.critique_rounds`, `quality.min_score`, and `quality.min_improvement`
- `output.max_lines`

Compute the effective output path: `{output.dir}/{name}/`.

### 2. Find Context Files

Use Glob to find all `.md` files in `{output.dir}/{name}/`. Exclude `INDEX.md`.

If no context files exist, tell the user to run `/coeus/run` first.

### 3. Critique (Parallel)

For each context file, spawn a **critic-fixer** agent **in parallel**:
- Pass context file path, corresponding service path, `critique_rounds`, `min_score`, `min_improvement`, and `max_lines`
- Each agent scores and optionally fixes the file

### 4. Report

Print a scorecard:

```
Context File Quality Report
============================
  auth-service.md      — 4.5/5 PASS
  billing-service.md   — 3.2/5 FAIL → fixed → 4.1/5 PASS
  database-service.md  — 4.8/5 PASS
  payments-service.md  — 2.9/5 FAIL → fixed → 3.8/5 FAIL (below threshold after 3 rounds)

Summary: 3/4 passed, 1 needs manual review
```
