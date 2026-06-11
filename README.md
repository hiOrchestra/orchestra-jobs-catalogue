# Orchestra Catalogue

The single source of truth for all pre-built **job** and **workflow** templates in Orchestra.

- A **job** is a single scheduled task (one agent prompt). See `jobs/`.
- A **workflow** is a multi-step process — an ordered list of agent steps and human approval gates. See `workflows/`.

## Structure

```
schema/
  job-template.schema.json        # JSON Schema for job templates
  workflow-template.schema.json   # JSON Schema for workflow templates

categories.json                   # Job categories
workflows-categories.json         # Workflow categories (domains)

jobs/
  research/  reports/  content/  data/  notifications/  productivity/

workflows/
  real-estate/  marketing/  paid-media/  project-management/  support/
```

Each template is a single JSON file inside its category/domain folder, named after the last segment of its `id` (e.g., `daily-news-digest.json`, `lead-capture-portals.json`).

## Adding a new template

1. Pick the category folder
2. Create a new `.json` file named `<your-template-id>.json`
3. Follow the schema at `schema/job-template.schema.json`
4. Commit and push — the portal and CLI will pick it up automatically

## Schema overview

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique ID, lowercase with hyphens |
| `name` | Yes | Display name (max 60 chars) |
| `description` | Yes | What it does, plain language (max 200 chars) |
| `category` | Yes | One of: research, reports, content, data, notifications, productivity |
| `features` | Yes | Capabilities used: web-search, database, files, channels, design, voice |
| `message` | Yes | The prompt with `{placeholders}` — what the agent executes |
| `placeholders` | Yes | Parameters the user configures (key, label, example, required) |
| `suggestedSchedule` | Yes | Default schedule (daily, weekly, interval, manual) |
| `suggestedOutputs` | Yes | Suggested database table and/or document type (optional, user toggles) |
| `tags` | Yes | 1-5 keywords for search |
| `popular` | No | Featured in the Popular section |

## Workflow templates

A workflow template is a full multi-step definition. Steps are **natural language** — describe the intent, never shell commands.

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | `<domain>/<name>`, lowercase with hyphens (e.g. `real-estate/lead-capture-portals`) |
| `name` | Yes | Display name (max 60 chars) |
| `description` | Yes | What it does, plain language (max 240 chars) |
| `domain` | Yes | One of: real-estate, marketing, paid-media, project-management, support |
| `icon` | No | Emoji shown on the card |
| `tags` / `requiredSkills` | No | Search keywords / skills that must be installed |
| `difficulty` / `estimatedMinutes` | No | beginner/intermediate/advanced; rough run time |
| `hasGates` | No | True if any step is an approval gate |
| `args` | No | Parameters (`name`, `description`, `default`). Reference in tasks as `{{argName}}` |
| `steps` | Yes | Ordered list. `{type:"delegate", task}` = an agent does a task; `{type:"gate", gateType:"review", prompt}` = pause for human approval |

Every `{{argName}}` used in a step's `task` must be defined in `args[]`. Full schema: `schema/workflow-template.schema.json`.

To add one: drop a `.json` in the right `workflows/<domain>/` folder, follow the schema, commit and push.

## How it works

- **Portal**: fetches templates from this repo via the instance API (`/api/jobs/catalogue`, `/api/workflows/catalogue`), displays them in the catalogue. Choosing a workflow template clones its steps into a pre-filled create form.
- **CLI tool** (`orch-jobs`): fetches job templates for agent-driven creation.
- **Output / delivery** (database, files, Telegram, email) are configured per-instance, not in the template.
- The instance also bundles a small fallback set in its image; on `id` conflict the bundled copy wins.
