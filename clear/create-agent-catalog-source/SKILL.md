---
name: create-agent-catalog-source
description: >
  Use this skill when the user asks to "create an agent catalog", "generate agent catalog source",
  "build agent catalog from repo", "catalog my agents", or wants to scan a repository containing
  agent templates and/or agent metadata to produce a custom agent catalog source YAML for the
  RHOAI model-registry. Trigger phrases include: "create agent catalog source",
  "generate agent catalog", "catalog agents from repo", "agent catalog from repository",
  "custom agent catalog".
allowed-tools: Bash Read Grep Glob Write AskUserQuestion WebFetch
---

# Create Agent Catalog Source

Scan a repository for agent templates and metadata, then generate a custom agent catalog source
compatible with the RHOAI model-registry catalog consumer.

**Usage:**
- `/create-agent-catalog-source` — scan the current working directory
- `/create-agent-catalog-source /path/to/repo` — scan a local repository
- `/create-agent-catalog-source https://github.com/org/repo` — clone and scan a remote repository

---

## Step 1: Resolve Input

Parse the argument passed by the user to determine the target repository path.

**If the argument looks like a GitHub URL** (starts with `https://github.com/` or `git@github.com:`):
1. Generate a temporary directory path:
   ```bash
   TMPDIR=$(mktemp -d /tmp/agent-catalog-XXXXXX)
   ```
2. Clone the repository (shallow):
   ```bash
   git clone --depth 1 <url> "$TMPDIR"
   ```
3. If the clone fails, report the error and suggest the user clone manually and pass the local path instead. Stop.
4. Use `$TMPDIR` as the scan target. Remember to clean up at the end.

**If the argument is a local path:**
1. Verify the path exists:
   ```bash
   test -d <path>
   ```
2. If it does not exist, report the error and stop.
3. Use the provided path as the scan target.

**If no argument is provided:**
1. Use the current working directory as the scan target.

**After resolving the target path**, detect git metadata for `repositoryUrl` generation:
```bash
cd <target-path>
REMOTE_URL=$(git remote get-url origin 2>/dev/null || echo "")
BRANCH=$(git branch --show-current 2>/dev/null || echo "")
```
If the directory is not a git repo, warn the user that `repositoryUrl` fields will be empty but continue.

Convert the git remote URL to an HTTPS base URL:
- `git@github.com:org/repo.git` → `https://github.com/org/repo`
- `https://github.com/org/repo.git` → `https://github.com/org/repo`
- Strip any trailing `.git` suffix.
- Store the converted HTTPS URL and branch name for later use when building `repositoryUrl` per agent.
- If the branch is empty, default to `"main"`.

**Check the output directory:**
```bash
test -d <original-cwd>/.agent-catalog
```
If `.agent-catalog/` already exists, ask the user whether to overwrite or choose a different output path using `AskUserQuestion`.

---

## Step 2: Discover Agents — Convention Scan

Search the target repository for directories containing an `agent.yaml` file. This is the
preferred agent metadata format.

**Find all agent.yaml files:**
```bash
find <target-path> -name "agent.yaml" \
  -not -path "*/.git/*" \
  -not -path "*/.github/*" \
  -not -path "*/node_modules/*" \
  -not -path "*/vendor/*" \
  -not -path "*/build/*" \
  -not -path "*/dist/*" \
  -not -path "*/__pycache__/*"
```

**For each `agent.yaml` found:**

1. Read the file content.
2. Extract known fields:
   - `name` (string, required)
   - `displayName` (string, optional)
   - `framework` (string, required)
   - `description` (string, required)
   - `labels` (string array, optional, default `[]`)
   - `logo` (string, optional, default `""`)
   - `env` (object with `required` and `optional` string arrays, optional)
3. Note any additional top-level fields not in the known set (`name`, `displayName`, `framework`, `description`, `labels`, `logo`, `env`) — these will become `customProperties`.
4. Check for a companion README.md in the same directory:
   ```bash
   test -f <agent-dir>/README.md
   ```
5. If README.md exists, read its full content for the `readme` field.
6. Compute the agent's relative path from the repo root (for `repositoryUrl`).

**Collect all discovered agents into a list.** Track for each:
- Relative path within the repo
- Parsed `agent.yaml` fields
- Full raw content of `agent.yaml` (for the `templates` artifact)
- Whether README.md was found (and its content)
- Any extra fields for customProperties
- Discovery source: `"convention"`

**Validation per agent:**
- If `name` is missing, derive it from the directory name (kebab-case).
- If `framework` is missing, flag it as needing user input.
- If `description` is missing, try to extract the first paragraph from README.md if available.

**Always proceed to Step 3 (Flexible Fallback).** Both scans run unconditionally — their
results are merged before user confirmation. Convention-scanned agents take precedence
if a fallback candidate describes the same agent (same directory or overlapping name).

---

## Step 3: Discover Agents — Flexible Fallback

This step always runs alongside the convention scan (Step 2). Results from both scans
are merged before user confirmation — convention-scanned agents take precedence over
fallback candidates for the same directory.

If the convention scan already found agents, inform the user:
> "Convention scan found N agents. Running fallback scan for additional candidates..."

If the convention scan found zero agents, inform the user:
> "No `agent.yaml` files found. Falling back to heuristic scanning of YAML and Markdown files."

### 3a: YAML Heuristic Scan

Search for YAML files that look like they describe an agent:

```bash
find <target-path> -type f \( -name "*.yaml" -o -name "*.yml" \) \
  -not -path "*/.git/*" \
  -not -path "*/node_modules/*" \
  -not -path "*/vendor/*" \
  -not -name "docker-compose*" \
  -not -name "*lock*" \
  -not -name ".pre-commit*"
```

**For each YAML file**, read it and check if it is "agent-like":
- It must contain a `name` field (string)
- It must contain at least one of: `framework`, `description`, or `env`
- Exclude files that look like CI configs, Dockerfiles, Kubernetes manifests (check for
  `apiVersion`, `kind`, `services`, `jobs`, `steps` top-level keys — these are not agents)

For qualifying files:
- Extract the same known fields as the convention scan
- Set discovery source to `"yaml-heuristic"`
- Note the file path

### 3b: Markdown Scan

Search for Markdown files that describe agents:

```bash
find <target-path> -type f -name "*.md" \
  -not -path "*/.git/*" \
  -not -path "*/node_modules/*" \
  -not -name "CHANGELOG*" \
  -not -name "LICENSE*"
```

**For each Markdown file**, scan for agent-relevant signals:

1. **Framework mentions** — search (case-insensitive) for:
   `langgraph`, `crewai`, `autogen`, `llamaindex`, `llama-index`, `haystack`,
   `semantic-kernel`, `langflow`, `langchain`, `openai-agents`, `openai-responses`,
   `google-adk`, `a2a`

2. **Agent keywords** — search for:
   `agent`, `tool-calling`, `ReAct`, `chain-of-thought`, `orchestrator`, `agentic`,
   `function calling`, `tool use`

3. **Environment variable documentation** — look for sections with headers like
   "Environment Variables", "Configuration", "Setup", ".env" that list variable names

4. **Description extraction** — extract the first paragraph after the top-level heading
   as a candidate description

A Markdown file is a candidate if it has at least one framework mention AND at least one
agent keyword.

For qualifying Markdown files:
- Infer `name` from the filename or first heading (kebab-cased)
- Infer `framework` from the framework mention found
- Infer `description` from the first paragraph
- Set `readme` to the full file content
- Set discovery source to `"markdown-inference"`
- Flag all fields as **draft** — the user must confirm/edit

### Merge Results

Combine convention-scanned, YAML-heuristic, and markdown-inference candidates:
- If a fallback candidate shares a directory with a convention-scanned agent, drop the
  fallback candidate (convention takes precedence).
- If a YAML-heuristic candidate and a markdown-inference candidate describe the same
  agent (same directory or similar name), merge them — prefer YAML fields, supplement
  with Markdown-extracted description/readme.
- All surviving candidates are included in the merged list with their discovery source.

**Proceed to Step 4 (User Confirmation) with all candidates.**
If zero candidates total across both scans, tell the user:
> "No agents found. To use this skill, organize your agents with an `agent.yaml` file
> per agent directory. See the convention format below."

Then print an example `agent.yaml`:
```yaml
name: my-agent
displayName: My Agent
framework: langgraph
description: A custom agent that does X
labels:
  - tool-calling
  - rag
env:
  required:
    - API_KEY
    - MODEL_ENDPOINT
  optional:
    - DEBUG
```
And stop.

---

## Step 4: User Confirmation

Present all discovered agents to the user in a summary table. Format:

```
Discovered N agents:

  #  Name                     Framework    Source         Path
  1. langgraph-react-agent    langgraph    convention     agents/react_agent/
  2. crewai-rag-agent         crewai       convention     agents/rag/
  3. my-custom-agent          autogen      yaml-heuristic tools/agent.yaml
  4. search-bot               langgraph    markdown       bots/search/README.md
```

For `markdown-inference` sourced agents, also show the draft metadata:
```
  Agent #4 (search-bot) — inferred from Markdown, please review:
    name: search-bot
    framework: langgraph (inferred from README mention)
    description: "A search bot that uses LangGraph to orchestrate web search tools"
    [Edit any field? y/N]
```

**Use `AskUserQuestion` to ask:**

1. "Include all discovered agents, or select which to include?"
   - Options: "Include all (Recommended)", "Let me select", "Add agents manually"
   - If "Let me select": ask which numbers to include (comma-separated)
   - If "Add agents manually": ask for the path to an agent directory, read its files,
     and add it to the list. Repeat until the user is done.

2. For any agent with missing required fields (`name`, `framework`, or `description`),
   ask the user to provide the missing values.

3. For `markdown-inference` agents, present each one's draft metadata and ask if the
   user wants to edit any fields. Let them type corrections inline.

4. "What should the catalog source be named?"
   - Default: the repository name (from git remote or directory name)
   - The user can accept or type a custom name

5. "Would you like to add labels to this catalog source? (e.g., 'Custom', 'Internal')"
   - Default: no labels (empty array)
   - If yes, ask for comma-separated label strings

Store the confirmed agents list, source name, and source labels for output generation.

---

## Step 5: Generate Catalog YAML

Create the output directory:
```bash
mkdir -p <original-cwd>/.agent-catalog
```

**Build the catalog YAML content.** The output must match the `AgentsCatalog` schema
from `pkg/types/agent.go` in model-metadata-collection — this is what the model-registry
`yamlAgentCatalog` consumer parses:

```yaml
source: <confirmed-source-name>
agents:
    - name: <kebab-case-name>
      displayName: <display-name>
      description: <description>
      readme: |
        <full README.md content, or empty string>
      repositoryUrl: <git-remote-https-url>/tree/<branch>/<agent-relative-path>
      framework: <framework>
      labels:
        - <label1>
        - <label2>
      logo: "<logo-string-or-empty>"
      env:
        - name: <var-name>
          required: true
        - name: <var-name>
          required: false
      templates:
        - name: agent.yaml
          content: '<full-agent-yaml-as-json-string>'
      customProperties:
        <extra-field-name>:
            metadataType: MetadataStringValue
            string_value: "<value>"
```

**Field assembly per agent:**

| Field | How to build |
|-------|-------------|
| `name` | From confirmed metadata. Must be kebab-case and unique within the catalog. |
| `displayName` | From confirmed metadata. If empty, title-case the name. |
| `description` | From confirmed metadata. |
| `readme` | Full content of the agent's README.md. Use YAML literal block scalar (`\|`). Empty string if no README. |
| `repositoryUrl` | `<git-remote-https-url>/tree/<branch>/<agent-relative-path>`. Empty string if no git remote. |
| `framework` | From confirmed metadata. |
| `labels` | From agent.yaml `labels` field. Default `[]`. |
| `logo` | From agent.yaml `logo` field. Default `""`. |
| `env` | Transform from `{required: [...], optional: [...]}` to flat list: each required var gets `{name: X, required: true}`, each optional var gets `{name: X, required: false}`. Omit the `env` key entirely if no env vars defined. |
| `templates` | JSON-encode the full agent.yaml content (all fields, not just known ones) as a single template entry: `{name: "agent.yaml", content: "<json>"}`. Omit if agent was discovered via markdown-inference (no agent.yaml file). |
| `customProperties` | For each top-level field in agent.yaml NOT in the known set (`name`, `displayName`, `framework`, `description`, `labels`, `logo`, `env`), create an entry: `{metadataType: "MetadataStringValue", string_value: "<value-as-string>"}`. Omit the key entirely if none. |

**Timestamp fields** (`createTimeSinceEpoch`, `lastUpdateTimeSinceEpoch`) should be omitted — the catalog consumer handles defaults.

**Write the catalog file:**

Write the assembled YAML to `<original-cwd>/.agent-catalog/catalog.yaml`.

Ensure the file ends with a newline character.

**Validate:** Read back the written file and confirm:
- It is valid YAML (parse it with a quick `python3 -c 'import yaml; yaml.safe_load(open("..."))'` or equivalent check)
- It has a `source:` key
- It has an `agents:` array with the expected number of entries
- Each agent has `name`, `description`, and `framework` set

Report to the user: "Catalog written to `.agent-catalog/catalog.yaml` with N agents."

---

## Step 6: Generate Deployment Artifacts

### 6a: Sources Config Snippet

Derive the source ID from the confirmed source name:
- Lowercase the name
- Replace spaces with underscores
- Remove any characters that are not alphanumeric or underscores

Write `<original-cwd>/.agent-catalog/sources-snippet.yaml`:

```yaml
- name: "<confirmed-source-name>"
  id: <derived-source-id>
  type: yaml
  enabled: true
  properties:
      yamlCatalogPath: /data/custom-agents/catalog.yaml
  labels:
    - <label1>
```

Note: `yamlCatalogPath` uses the placeholder `/data/custom-agents/catalog.yaml` —
the user will update this to match the actual mount path in their deployment.

If the user chose no labels, the `labels` key should be an empty array: `labels: []`.

### 6b: Deploy Script

Write `<original-cwd>/.agent-catalog/deploy.sh`:

```bash
#!/bin/bash
# Deploy custom agent catalog source to OpenShift
# Generated by /create-agent-catalog-source
#
# Prerequisites:
#   - oc CLI logged into the target OpenShift cluster
#   - Appropriate permissions to create ConfigMaps in the target namespace
#
# Usage:
#   cd <project-root>
#   NAMESPACE=my-namespace ./.agent-catalog/deploy.sh

set -euo pipefail

NAMESPACE="${NAMESPACE:-redhat-ods-applications}"
CONFIGMAP_NAME="<derived-source-id>-catalog"

echo "Creating ConfigMap '$CONFIGMAP_NAME' in namespace '$NAMESPACE'..."

oc create configmap "$CONFIGMAP_NAME" \
    --from-file=catalog.yaml=.agent-catalog/catalog.yaml \
    -n "$NAMESPACE" --dry-run=client -o yaml | oc apply -f -

echo ""
echo "ConfigMap created successfully."
echo ""
echo "Next steps:"
echo "  1. Mount the ConfigMap into the model-registry catalog deployment"
echo "  2. Edit the existing catalog sources ConfigMap to add this agent source:"
echo "     oc edit configmap <sources-configmap-name> -n $NAMESPACE"
echo ""
echo "  Add the following under the 'agent_catalogs' section:"
echo ""
cat .agent-catalog/sources-snippet.yaml
echo ""
echo "  3. Update the yamlCatalogPath to match the mount path in your deployment."
echo "  4. The catalog service will hot-reload the new source automatically."
```

Make the script executable:
```bash
chmod +x <original-cwd>/.agent-catalog/deploy.sh
```

### 6c: Cleanup

If a temporary clone was created in Step 1:
```bash
rm -rf "$TMPDIR"
```

### 6d: Final Summary

Print to the user:

```
Agent catalog source generated successfully!

Output directory: .agent-catalog/
  catalog.yaml          — Agent catalog data (N agents)
  sources-snippet.yaml  — Sources config snippet (paste into existing sources ConfigMap)
  deploy.sh             — Deployment script for OpenShift

To deploy:
  1. Run: ./.agent-catalog/deploy.sh
  2. Edit the existing sources ConfigMap to add the snippet from sources-snippet.yaml
  3. The catalog service will hot-reload automatically — no restart needed.

Source name: <confirmed-source-name>
Source ID:   <derived-source-id>

Note: Source IDs must be unique across all catalog types (models, MCP servers, agents)
in your model-registry deployment. If you have an existing source with ID
'<derived-source-id>', choose a different name.
```
