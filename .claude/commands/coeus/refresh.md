# Coeus — Refresh

Incremental update — only re-analyze services with files changed since the last run.

## Steps

### 1. Load Configuration

Read `coeus.yaml` from the repository root. Extract all config values including `name`.

Compute the effective output path: `{output.dir}/{name}/`.

### 2. Determine Changed Files

Check for `{output.dir}/{name}/last-run` timestamp file.

- If it exists, read the timestamp and run:
  `git diff --name-only --since="<timestamp>" HEAD`
  to get the list of changed files.
- If it doesn't exist, treat all files as changed (equivalent to a full run).

### 3. Map Changes to Services

Group changed files by their top-level directory (service). Filter to only include files matching `include` patterns and not matching `exclude` patterns.

If no services are affected, report "Everything is up to date" and exit.

### 4. Re-analyze Affected Services (Parallel)

For each affected service, run the same pipeline as `/coeus/run` steps 3-5:
1. Spawn **service-analyzer** agent
2. Spawn **context-writer** agent
3. Spawn **critic-fixer** agent

Run all affected services in parallel.

### 5. Update Cross-References

Spawn a **cross-ref-linker** agent to update cross-references across ALL context files (not just changed ones — a change in one service may affect references in others).

### 6. Update Index

Spawn a **knowledge-synthesizer** agent to regenerate `INDEX.md`.

### 7. Update Timestamp

Write the current timestamp to `{output.dir}/{name}/last-run`.

### 8. Report

Print which services were refreshed and their quality scores.
