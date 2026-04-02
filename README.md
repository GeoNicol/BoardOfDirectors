# Board of Directors

A Claude Code plugin that creates a circular AI governance system for your projects.

## What is this?

Board of Directors brings structured decision-making to your development workflow. Specialized AI agents serve as directors on your board — each with domain expertise (technology, finance, product, legal, growth). They deliberate on your decisions, present evidence-based arguments, vote on motions, and record everything for institutional memory.

**You are the CEO and Chairman of the Board.** You set the agenda, approve or veto decisions, and have final say on everything. The board works for you.

## Philosophy

This is a **circular organization** — not a top-down hierarchy:

- All directors have equal voting weight
- Any director can raise concerns across domains
- Decisions are evidence-based, not authority-based
- Dissenting opinions are recorded and valued
- The Chairman (you) has veto power but the board pushes back when warranted

## Quick Start

### Installation

Install the plugin in Claude Code:

```
/install-plugin /path/to/BoardOfDirectors
```

### Setup

```
/board-setup
```

The setup wizard will:
1. Analyze your project (language, framework, dependencies)
2. Recommend a board composition tailored to your project
3. Let you customize directors and advisers
4. Initialize the board's persistent memory

### Your First Meeting

```
/board-meeting Should we migrate from JavaScript to TypeScript?
```

The board will:
1. Convene with your agenda
2. Each director presents their position with evidence
3. Directors debate disagreements
4. A motion is formulated and voted on
5. You approve, veto, or defer
6. Minutes are recorded

## Commands

| Command | Description |
|---------|-------------|
| `/board-setup` | Initialize the board for your project |
| `/board-meeting <topic>` | Full board meeting with deliberation and voting |
| `/board-decide <question>` | Quick decision with 2-3 relevant directors |
| `/board-vote <motion>` | Formal vote on a pre-written motion |
| `/board-status` | Dashboard: composition, recent decisions, actions |
| `/board-review` | Multi-perspective code review by directors |
| `/board-minutes` | View past meeting records |
| `/board` | Main router (or ask any question) |

## Board Members

### Directors (Voting)

| Role | Domain | Default |
|------|--------|---------|
| CTO | Architecture, scalability, code quality | Active |
| CFO | Costs, ROI, resource allocation | Active |
| CPO | User experience, product strategy | Active |
| CLO | Legal, compliance, licensing, privacy | Varies |
| CMO | Growth, adoption, developer experience | Varies |

### Secretary (Non-Voting)
Records minutes, manages persistence, tracks action items.

### Advisers (Non-Voting, On-Demand)
- Security Adviser
- Performance Adviser
- UX Research Adviser
- DevOps Adviser
- Data & Analytics Adviser
- AI Ethics Adviser

## How Decisions Work

1. **Motion raised** — by you or any director
2. **Deliberation** — directors present positions with evidence (parallel for speed)
3. **Cross-examination** — directors rebut disagreements (only if needed)
4. **Synthesis** — Secretary compiles and formulates motion
5. **Vote** — FOR / AGAINST / ABSTAIN with rationale
6. **Chairman decides** — APPROVE / VETO / DEFER / AMEND

Every decision is recorded with full rationale, vote breakdown, and dissenting opinions.

## Persistence

Board state is stored in your project at `.claude/board/`:

```
.claude/board/
├── config.json          # Board composition
├── members/             # Director memories and positions
├── meetings/            # Full meeting records
├── decisions/           # Decision records with rationale
└── actions/             # Action item tracking
```

All JSON, all git-diffable, zero external dependencies.

## Project Templates

The setup wizard detects your project type and applies a template:

- **Web App** — Full board with UX adviser (React, Next.js, Vue, etc.)
- **API Service** — CTO + CLO focus with security adviser (Express, FastAPI, etc.)
- **Startup** — Lean board: CTO + CPO only (early-stage projects)
- **Default** — Balanced composition for any project

## License

MIT
