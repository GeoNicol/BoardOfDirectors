---
description: View the board dashboard — composition, recent decisions, pending action items, and board health.
argument-hint: (no arguments needed)
---

Display the Board of Directors dashboard.

## Prerequisites
- Board must be initialized (`.claude/board/config.json` must exist)

## Execution

This is a read-only command. No agents are dispatched.

### Step 1: Load Board State

Read these files:
- `.claude/board/config.json` — board composition
- `.claude/board/decisions/index.json` — decision history
- `.claude/board/actions/action-items.json` — pending actions
- `.claude/board/meetings/` — list meeting files for last meeting date

### Step 2: Present Dashboard

```
## Board of Directors — Status Dashboard

### Board Composition

| Seat | Title | Status | Model |
|------|-------|--------|-------|
| CTO | Technical Director | Active | opus |
| CFO | Financial Director | Active | sonnet |
| CPO | Product Director | Active | sonnet |
| CLO | Legal & Compliance Director | Inactive | sonnet |
| CMO | Growth Director | Inactive | sonnet |

**Advisers**: Security Adviser, Performance Adviser

### Recent Decisions (Last 5)

| ID | Motion | Result | Chairman | Date |
|----|--------|--------|----------|------|
| DEC-005 | Adopt Vitest for testing | PASSED | APPROVED | 2026-04-02 |
| DEC-004 | Migrate to TypeScript | PASSED | APPROVED | 2026-04-01 |
| ... | ... | ... | ... | ... |

### Pending Action Items

- [ ] ACT-012: Set up Vitest configuration — Assigned: CTO — Due: 2026-04-05
- [ ] ACT-011: Document TypeScript migration plan — Assigned: Secretary — Due: 2026-04-03
- [x] ACT-010: Review auth module licenses — Assigned: CLO — Completed

### Board Health

- **Total meetings**: <count>
- **Total decisions**: <count>
- **Last meeting**: <date or "No meetings yet">
- **Pending actions**: <count>
- **Board since**: <creation date>

### Available Commands
- `/board-meeting <topic>` — Full board meeting
- `/board-decide <question>` — Quick decision
- `/board-vote <motion>` — Formal vote
- `/board-review` — Code review by board
- `/board-minutes` — View past meetings
```

If the board hasn't been set up yet, show:
```
Board of Directors has not been initialized for this project.
Run `/board-setup` to get started.
```
