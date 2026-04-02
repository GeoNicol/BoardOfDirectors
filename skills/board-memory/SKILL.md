---
name: board-memory
description: Persistence layer for Board of Directors. Handles reading and writing board state including config, member memories, meetings, decisions, and action items.
---

# Board Memory Management

This skill provides the persistence protocol for all Board of Directors operations. The Secretary agent is the primary writer, but any skill can read board state.

## Data Location

All board data lives in the user's project at `.claude/board/`.

## Reading Board State

### Load Board Config
```
Read .claude/board/config.json
```
Returns: board composition, preferences, counters.

### Load Member Memory
```
Read .claude/board/members/<role>.json
```
Returns: member's past positions, knowledge, action items.

### Load Recent Decisions
```
Read .claude/board/decisions/index.json
```
Returns: array of `{id, motion, result, timestamp}` for quick lookup. Read individual `DEC-<NNN>.json` for full details.

### Load Meeting Record
```
Read .claude/board/meetings/<id>.json
```
Returns: full meeting record with proceedings, decisions, and minutes.

### Load Action Items
```
Read .claude/board/actions/action-items.json
```
Returns: all tracked action items with status.

## Writing Board State

**IMPORTANT**: Only the Secretary agent should write to board files during meetings to prevent race conditions. Outside of meetings, the setup skill and status commands may also write.

### Initialize Board (setup only)

Create the directory tree and initial files:

```
.claude/board/
├── config.json              # From setup skill
├── members/
│   └── <role>.json          # One per active director
├── meetings/                # Empty initially
├── decisions/
│   └── index.json           # Empty array initially
├── actions/
│   └── action-items.json    # Empty array initially
└── context/                 # Project context (optional)
    ├── project-vision.md    # From CLAUDE.md or user input
    └── tech-stack.md        # Auto-detected tech stack
```

### Initial Member File Schema

```json
{
  "role": "<role>",
  "title": "<title>",
  "positions": [],
  "actionItems": [],
  "recentDecisions": [],
  "knowledgeBase": [],
  "joinedAt": "<ISO timestamp>"
}
```

### Decision Record Schema

```json
{
  "id": "DEC-<NNN>",
  "meetingId": "MTG-<NNN>",
  "motion": "<motion text>",
  "raisedBy": "<role or chairman>",
  "category": "<architecture|technology|process|resource|security|product|strategic|emergency>",
  "discussion": [
    {
      "speaker": "<role>",
      "position": "<for|against|neutral>",
      "argument": "<text>",
      "evidence": "<data or references>"
    }
  ],
  "vote": {
    "for": ["<role>", ...],
    "against": ["<role>", ...],
    "abstain": ["<role>", ...],
    "result": "<passed|failed|tied>"
  },
  "chairmanAction": "<approved|vetoed|deferred|amended|null>",
  "vetoReason": "<text or null>",
  "dissent": [
    {
      "speaker": "<role>",
      "opinion": "<text>"
    }
  ],
  "rationale": "<final rationale for the record>",
  "status": "<active|superseded|reversed>",
  "supersededBy": "<DEC-NNN or null>",
  "timestamp": "<ISO timestamp>"
}
```

### Meeting Record Schema

```json
{
  "id": "MTG-<NNN>",
  "type": "<full-board|committee|advisory|emergency>",
  "convener": "<chairman or role>",
  "attendees": ["<role>", ...],
  "agenda": [
    {
      "item": "<description>",
      "raisedBy": "<role or chairman>",
      "type": "<discussion|decision|information|review>"
    }
  ],
  "proceedings": [
    {
      "agendaItem": 0,
      "round": 1,
      "speaker": "<role>",
      "type": "<position|rebuttal|question|response|synthesis>",
      "content": "<text>",
      "evidence": "<data or null>"
    }
  ],
  "decisions": ["DEC-<NNN>", ...],
  "actionItems": [
    {
      "id": "ACT-<NNN>",
      "assignee": "<role or chairman>",
      "description": "<text>",
      "deadline": "<date or null>",
      "status": "pending"
    }
  ],
  "minutes": "<formatted markdown minutes>",
  "timestamps": {
    "convened": "<ISO>",
    "adjourned": "<ISO>"
  }
}
```

### Config Schema

```json
{
  "version": "0.1.0",
  "projectName": "<name>",
  "projectType": "<detected type>",
  "directors": [
    {
      "role": "<role id>",
      "title": "<display title>",
      "name": "<display name>",
      "model": "<opus|sonnet|haiku>",
      "active": true,
      "expertise": ["<area>", ...],
      "personality": "<description>"
    }
  ],
  "advisers": [
    {
      "role": "<role id>",
      "name": "<display name>",
      "expertise": ["<area>", ...]
    }
  ],
  "preferences": {
    "chairmanVetoEnabled": true,
    "requireUnanimity": false,
    "defaultMeetingType": "full-board",
    "recordDissent": true,
    "maxDebateRounds": 2
  },
  "counters": {
    "decision": 0,
    "meeting": 0,
    "action": 0
  },
  "createdAt": "<ISO>",
  "lastMeetingAt": "<ISO or null>"
}
```

## Updating Member Memory After Meetings

After each meeting, the Secretary updates each participating member's file:

1. Add new positions to their `positions` array
2. Add new action items to their `actionItems` array
3. Add decision references to their `recentDecisions` array (keep last 20)
4. Add any new domain knowledge to `knowledgeBase`

This ensures directors maintain continuity across sessions.
