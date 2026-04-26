# Coeus — Make Configuration

Interactive wizard that creates a `coeus.yaml` configuration file in the current working directory.

## Template

Use this as the base template for the generated file:

```yaml
name: <name>

services:
  - "<pattern>"

questions:
  - "What does this service do and what is its responsibility?"
  - "What are common modification patterns engineers use?"
  - "What non-obvious patterns cause build or runtime failures?"
  - "What inter-service dependencies exist that aren't obvious from imports or configs?"
  - "What tribal knowledge is buried in code comments, TODOs, or naming conventions?"

quality:
  critique_rounds: 3
  min_score: 4.0
  min_improvement: 0.1

output:
  dir: .coeus/
  max_lines: 64

include:
  - "**/*.py"
  - "**/*.scala"
  - "**/*.java"
  - "**/*.js"
  - "**/*.ts"
  - "**/*.go"
  - "**/*.proto"
  - "**/*.avro"
  - "**/*.yaml"
  - "**/*.conf"
  - "**/*.json"
  - "**/*.sql"

exclude:
  - "**/node_modules/**"
  - "**/__pycache__/**"
  - "**/venv/**"
  - "**/.venv/**"
  - "**/target/**"
  - "**/build/**"
  - "**/dist/**"
  - "**/.git/**"
```

## Steps

### 1. Check for existing config

If `coeus.yaml` already exists in the current directory, warn the user and ask whether to overwrite or abort.

### 2. Discover available services

List all immediate subdirectories of the current working directory that contain a `.git/` folder. These are the available services.

Display them to the user:

```
Found <count> services:
  auth-service/
  billing-service/
  gateway/
  reward-engine/
  ...
```

### 3. Ask for services

Use AskUserQuestion to ask which services to include. Offer these options:

- **All services (`*`)** — match every subdirectory with `.git/`
- **Select by prefix/pattern** — e.g. `reward-*`, `auth-*` (comma-separated glob patterns)
- **Pick specific services** — comma-separated exact names from the discovered list

If the user selects patterns or specific names, collect their input. Each entry becomes an item in the `services` list.

### 4. Suggest a project name

Based on the chosen services, suggest a project name using these heuristics:
- If `*` (all services): use the current directory name as the project name
- If a single glob pattern like `reward-*`: derive from the prefix, e.g. `reward`
- If specific services share a common prefix: use that prefix
- If mixed/no pattern: use the current directory name

Present the suggested name to the user with AskUserQuestion and let them accept or provide their own.

### 5. Write coeus.yaml

Fill in the template with:
- `name`: the confirmed project name
- `services`: the list from step 3

Write the file to `./coeus.yaml`.

### 6. Confirm

Print a summary:

```
Created coeus.yaml:
  name: <name>
  services: <patterns>
  output: .coeus/<name>/

Run /coeus/run to start the pipeline.
```
