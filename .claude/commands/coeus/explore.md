# Coeus — Explore

Quick scan to map the service structure of the current repository. No files are written.

## Steps

### 1. Load Configuration

Read `coeus.yaml` from the repository root. Extract `include` and `exclude` patterns.
If `coeus.yaml` doesn't exist, use defaults for a polyglot microservices repo.

### 2. Scan

Spawn a **service-scanner** agent:
- Pass the repo root path, `include`, and `exclude` patterns
- The agent returns a structured service list

### 3. Display

Print the service map in a readable format:

```
Repository: <repo_name>
Services found: <count>

  <service_name> — <file_count> files (<primary_language>)
    <one-line summary>

  <service_name> — <file_count> files (<primary_language>)
    <one-line summary>
  ...
```

Do NOT write any files. This is a read-only exploration command.
