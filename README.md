# Orchestra Jobs Catalogue

The single source of truth for all pre-built job templates in Orchestra.

## Structure

```
schema/
  job-template.schema.json    # JSON Schema for job templates

jobs/
  research/                   # Research & Intelligence
  reports/                    # Reports & Documents
  content/                    # Content & Drafting
  data/                       # Data & Tracking
  notifications/              # Notifications & Alerts
  productivity/               # Personal Productivity
```

Each template is a single JSON file inside its category folder, named after its `id` (e.g., `daily-news-digest.json`).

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

## How it works

- **Portal**: fetches all templates from this repo via the API, displays in the Jobs Catalogue
- **CLI tool** (`orch-jobs`): fetches templates for agent-driven job creation
- **Output instructions** (database, files) are NOT in the `message` — they're injected automatically based on what the user enables in the portal
- **Delivery** (Telegram, email) is configured per-job by the user, not in the template
