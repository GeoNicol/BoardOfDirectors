---
description: View past board meeting minutes. Shows recent meetings or a specific meeting by ID.
argument-hint: [meeting ID or number of recent meetings]
---

View past board meeting records and minutes.

## Prerequisites
- Board must be initialized (`.claude/board/config.json` must exist)

## Execution

### Parse Arguments

- **No arguments**: Show the last 5 meetings (summary view)
- **Meeting ID** (e.g., `MTG-003`): Show full minutes for that meeting
- **Number** (e.g., `10`): Show the last N meetings (summary view)
- **"all"**: Show all meetings (summary view)

### Summary View

Read all meeting files from `.claude/board/meetings/` and present:

```
## Board Meeting History

| ID | Date | Type | Topic | Decisions | Actions |
|----|------|------|-------|-----------|---------|
| MTG-005 | 2026-04-02 | full-board | TypeScript migration | DEC-008, DEC-009 | 3 |
| MTG-004 | 2026-04-01 | committee | Auth module review | DEC-007 | 1 |
| MTG-003 | 2026-03-31 | full-board | Q2 priorities | DEC-005, DEC-006 | 5 |
| ... | ... | ... | ... | ... | ... |

**Total meetings**: <count>
**Total decisions**: <count>

View full minutes: `/board-minutes MTG-005`
```

### Detailed View

Read the specific meeting file and present the full `minutes` field (markdown format compiled by the Secretary).

If the meeting file includes a `minutes` field, display it directly. Otherwise, reconstruct from the meeting record data.

### Error Handling

- If no meetings exist: "No board meetings have been held yet. Use `/board-meeting <topic>` to convene your first meeting."
- If meeting ID not found: "Meeting <ID> not found. Use `/board-minutes` to see available meetings."
