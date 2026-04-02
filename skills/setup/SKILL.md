---
name: board-setup
description: Interactive installation wizard for Board of Directors. Detects project type, recommends board composition, and initializes persistence layer.
---

# Board Setup Wizard

This skill guides the user (Chairman/CEO) through setting up their Board of Directors for a project.

## Setup Flow

### Step 1: Project Detection

Read the following files from the current project directory (skip any that don't exist):
- `CLAUDE.md` — project vision, conventions, goals
- `package.json` / `Cargo.toml` / `pyproject.toml` / `go.mod` / `Gemfile` — language and dependencies
- `README.md` — project description
- `.git` directory presence — project maturity indicator

Extract:
- **Language**: JavaScript/TypeScript, Python, Rust, Go, Ruby, etc.
- **Framework**: Next.js, React, Django, FastAPI, Express, Rails, etc.
- **Domain signals**: auth libraries, payment processors, ML frameworks, database drivers
- **Maturity**: git log depth, file count, dependency count

### Step 2: Template Selection

Based on detection, select the closest template from `templates/board-configs/`:

| Signal | Template | Notes |
|--------|----------|-------|
| Web framework (Next.js, React, Vue, Svelte) | `web-app.json` | Full board with UX adviser |
| API framework (Express, FastAPI, Flask) | `api-service.json` | CTO + CLO focus |
| Early stage (< 50 files, < 10 commits) | `startup.json` | Lean: CTO + CPO only |
| No strong signal | `default.json` | Balanced default |

If template doesn't exist yet, use `default.json` and adjust.

### Step 3: Adjustments Based on Signals

Apply these adjustments to the template:

| Signal | Adjustment |
|--------|-----------|
| Auth libraries detected (passport, next-auth, clerk, auth0) | Activate CLO, add Security Adviser |
| Payment libraries (stripe, braintree, square) | Activate CFO with enhanced financial focus |
| ML/AI libraries (tensorflow, pytorch, langchain, openai) | Add AI Ethics Adviser |
| Many dependencies or complex build | Activate CTO with infra focus |
| UI-heavy (many component files) | Add UX Adviser |
| Open source project (LICENSE file present) | Activate CMO for community/adoption |
| Compliance keywords in README | Activate CLO |

### Step 4: Present Recommendation

Present the recommended board to the Chairman using this format:

```
## Recommended Board of Directors

Based on your project analysis:
- **Project**: <name> (<type>)
- **Stack**: <language> / <framework>
- **Maturity**: <early/growing/mature>

### Proposed Directors (Voting Members)

| Seat | Title | Why |
|------|-------|-----|
| CTO | Technical Director | <1-line reason> |
| CFO | Financial Director | <1-line reason> |
| ... | ... | ... |

### Proposed Advisers (Non-Voting)

| Role | Why |
|------|-----|
| Security Adviser | <1-line reason> |
| ... | ... |

### Board Preferences
- Chairman veto: Enabled
- Dissent recording: Enabled
- Max debate rounds: 2

Would you like to customize this board before we proceed?
```

Use AskUserQuestion to let the Chairman:
- Add or remove directors (minimum 2 required)
- Add advisers from the catalogue
- Set the project vision statement
- Adjust preferences

### Step 5: Initialize Persistence

Create the `.claude/board/` directory tree in the user's project:

1. Create directories: `members/`, `meetings/`, `decisions/`, `actions/`, `context/`
2. Write `config.json` with the finalized board composition
3. Write a `members/<role>.json` file for each active director
4. Write `decisions/index.json` as an empty array `[]`
5. Write `actions/action-items.json` as an empty array `[]`
6. If CLAUDE.md exists, copy key context to `context/project-vision.md`
7. Write detected tech stack to `context/tech-stack.md`

### Step 6: Confirmation

Present the final summary:

```
## Board of Directors — Initialized

Your board is ready. Here's your governance team:

**Directors**: <list with titles>
**Advisers**: <list>

### Available Commands
- `/board-meeting <topic>` — Convene a full board meeting
- `/board-decide <question>` — Quick decision with relevant directors
- `/board-vote <motion>` — Formal vote on a motion
- `/board-status` — View board dashboard
- `/board-review` — Multi-perspective code review
- `/board-minutes` — View past meeting records

Try it: `/board-decide What should our top priority be this week?`
```

## Error Handling

- If `.claude/board/` already exists, ask if the Chairman wants to reconfigure or keep existing data
- If no project files are found, use the default template and note that the board can be reconfigured later
- Minimum 2 directors required — if user tries to remove below 2, warn them
