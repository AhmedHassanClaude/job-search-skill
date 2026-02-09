# CLAUDE.md

## Project Overview

This is a **Claude Code Skill** — a markdown-based automation that searches [hiring.cafe](https://hiring.cafe) for jobs matching a user's resume and preferences. It uses browser automation via the Claude in Chrome MCP extension, not traditional compiled/interpreted code.

## Repository Structure

```
job-search-skill/
├── SKILL.md                       # Skill definition (entry point, invoked via /job-search)
├── README.md                      # User-facing documentation
├── assets/
│   └── templates/
│       ├── job-entry.md           # Template for individual job history entries
│       ├── job-history-init.md    # Fresh job history file template
│       └── matching-rules.md      # Job preferences template
├── scripts/
│   └── evaluate-jobs.md           # Subagent prompt for scoring jobs
└── .gitignore
```

**Generated files (gitignored, user-specific):**
- `assets/resume/` — User's resume (PDF/DOCX/TXT)
- `assets/job-history.md` — Running log of all jobs found
- `assets/matching-rules.md` — User's personalized preferences
- `logs/cron.log` — Cron job output

## Tech Stack

- **No build system, package manager, tests, or linting** — this is pure markdown
- **Runtime**: Claude Code CLI (`/job-search` slash command)
- **Browser automation**: Claude in Chrome MCP
- **Configuration**: Structured markdown files (not JSON/YAML)
- **Data storage**: Markdown tables in `assets/job-history.md`

## Key Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill definition — contains the 6-step workflow, permissions, and all logic |
| `scripts/evaluate-jobs.md` | Subagent prompt spawned by the main skill to evaluate/score individual jobs |
| `assets/templates/matching-rules.md` | Template for user preferences (roles, salary, dealbreakers) |
| `assets/templates/job-history-init.md` | Template for initializing the job history file |
| `assets/templates/job-entry.md` | Template for a single job entry row |

## Workflow (6 Steps)

1. **Setup Check** — Verify resume, preferences, and optional cron exist
2. **Load Context** — Read resume, matching rules, and job history
3. **Browser Search** — Use Claude in Chrome to search hiring.cafe
4. **Evaluate Jobs** — Spawn subagent (`scripts/evaluate-jobs.md`) to score each job
5. **Save History** — Append results to `assets/job-history.md`
6. **Present & Learn** — Show results, update preferences from user feedback

## Conventions

- **Fit scoring**: High / Medium / Low / Skip (based on dealbreakers, must-haves, nice-to-haves)
- **Templates live in** `assets/templates/` — never modify templates directly; copy them to create user files
- **User data stays gitignored** — resume, job history, and matching rules are personal
- **Permissions are scoped** — the skill only requests access to its own directory, crontab, and Chrome MCP

## Making Changes

- Edit `SKILL.md` for workflow logic changes
- Edit `scripts/evaluate-jobs.md` for job scoring/evaluation changes
- Edit templates in `assets/templates/` for format changes
- Keep `README.md` in sync with any user-facing workflow changes
- The project roadmap (v0.2–v0.4) is tracked at the bottom of `README.md`

## Running

```bash
# Interactive use
claude -p '/job-search'
claude -p '/job-search setup'
claude -p '/job-search software engineer'

# Automated daily run (configured during setup)
0 9 * * * cd ~ && claude -p '/job-search' >> ~/.claude/skills/job-search/logs/cron.log 2>&1
```

## Prerequisites

1. Claude Code CLI installed
2. Claude in Chrome extension installed and Chrome running
3. Permissions configured in `~/.claude/settings.json` (the skill prompts for this during setup)
