---
description: Quick decision with a subset of relevant directors. Lightweight alternative to a full board meeting.
argument-hint: <question or decision topic>
---

Get a quick board recommendation on a topic without a full meeting.

## Prerequisites
- Board must be initialized (`.claude/board/config.json` must exist)

## Execution

This is the lightweight path — dispatch 2-3 relevant directors, synthesize, present.

### Step 1: Load Board State
- Read `.claude/board/config.json`
- Read `.claude/board/decisions/index.json` for recent decisions

### Step 2: Select Relevant Directors

Parse `$ARGUMENTS` for keywords and match against each director's `expertise` array in config.

**Keyword matching**:
- Extract nouns and technical terms from the question
- Score each active director by counting expertise matches
- Select the top 2-3 directors (minimum 2)
- Always include the CTO for technical questions

If no clear match, default to CTO + CPO (technical + product perspective).

### Step 3: Parallel Dispatch

Dispatch selected directors simultaneously. Each receives:
- The question
- Their role definition and memory
- Last 3 relevant decisions for context
- Project context (tech stack)

Each returns a concise response (2-3 paragraphs max):
- Their assessment
- Their recommendation
- Key considerations

### Step 4: Synthesize and Present

```
## Quick Board Decision

**Question**: <the question>
**Consulted**: <directors consulted>

### Recommendations

**CTO**: <1-2 sentence summary>
**CPO**: <1-2 sentence summary>

### Board Recommendation
<Synthesized recommendation based on director input>

### Key Considerations
- <point 1>
- <point 2>

---
*This is a quick recommendation, not a formal board decision.*
*Use `/board-vote "<motion>"` to formalize, or `/board-meeting` for full deliberation.*
```

### Step 5: Optional Escalation

If the Chairman wants to formalize, offer:
- `/board-vote` — to vote on a motion derived from the recommendation
- `/board-meeting` — for full deliberation with all directors

Quick decisions are NOT recorded as formal decisions. They are logged as brief notes in a committee-type meeting record for institutional memory.
