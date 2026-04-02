---
name: decision-framework
description: Voting and decision protocol for the Board of Directors. Defines how motions are raised, voted on, and recorded. Includes Chairman veto power.
---

# Decision Framework

This skill defines the formal decision-making protocol for the Board of Directors.

## Decision Categories

| Category | Description | Voting Threshold |
|----------|-------------|-----------------|
| `architecture` | System design, tech stack, infrastructure | Simple majority |
| `technology` | Libraries, tools, frameworks | Simple majority |
| `process` | Workflows, coding standards, review process | Simple majority |
| `resource` | Budget, team allocation, vendor selection | Simple majority |
| `security` | Security architecture, access control, data protection | Simple majority |
| `product` | Features, UX, product direction | Simple majority |
| `strategic` | Major direction changes, pivots, partnerships | Supermajority (2/3) |
| `emergency` | Urgent fixes, incident response | Any single director + Chairman |

## Motion Protocol

### Raising a Motion

A motion can be raised by:
- **The Chairman** (user) — at any time, on any topic
- **Any director** — during a board meeting, on agenda items
- **The Secretary** — to formalize consensus from discussion into an actionable motion

A well-formed motion must:
1. Be a clear, actionable statement (not a question)
2. Specify what will change if approved
3. Include scope (what is and isn't covered)

**Good**: "Adopt TypeScript as the primary language for all new backend services, with a 3-month migration window for existing JavaScript services."

**Bad**: "Should we use TypeScript?" (This is a discussion topic, not a motion.)

### Voting

Each active director casts one of:
- **FOR**: Supports the motion as written
- **AGAINST**: Opposes the motion (must provide rationale)
- **ABSTAIN**: Declines to vote (appropriate when outside expertise or conflict of interest)

**Simple majority**: More FOR than AGAINST votes (abstentions don't count toward threshold).
**Supermajority**: At least 2/3 of non-abstaining votes are FOR.

### Chairman Powers

The Chairman (user) has these exclusive powers:

| Power | Description |
|-------|-------------|
| **APPROVE** | Accept the board's vote result. The motion becomes an active decision. |
| **VETO** | Override the board's vote. Must provide a reason. The veto and reason are recorded. |
| **DEFER** | Table the motion for a future meeting. No decision is recorded. |
| **AMEND** | Modify the motion text and trigger a re-vote. |
| **OVERRIDE PROCESS** | Skip discussion or voting entirely and make a unilateral decision. Recorded as "Chairman's Prerogative." |

### Dissent

When the `recordDissent` preference is enabled (default: true):
- Any director who voted AGAINST a motion that passes can file a formal dissent
- The dissent includes their full reasoning and any conditions they believe should be monitored
- Dissents are recorded in the decision record and meeting minutes
- Dissents are not negative — they create a record that may prove valuable if the decision needs to be revisited

## Decision Lifecycle

```
PROPOSED → DISCUSSED → VOTED → APPROVED/VETOED/DEFERRED
                                    ↓
                                 ACTIVE
                                    ↓
                          SUPERSEDED (by new decision)
                               or
                          REVERSED (explicitly undone)
```

### Superseding a Decision

When a new decision contradicts or replaces an existing one:
1. The new decision's record includes `supersedes: "DEC-<NNN>"`
2. The old decision's status changes to `superseded` with `supersededBy: "DEC-<NNN>"`
3. Both records reference each other for traceability

### Reversing a Decision

A previously approved decision can be reversed:
1. A new motion must be raised: "Reverse DEC-<NNN>: <original motion>"
2. The reversal requires the same voting threshold as the original
3. The Chairman can also reverse unilaterally via veto power

## Quick Decision Protocol

For `/board-decide` (lightweight mode):

1. Parse the question for domain keywords
2. Match keywords against director `expertise` arrays in config
3. Select the 2-3 most relevant directors
4. Dispatch them in parallel for quick assessment (no formal deliberation rounds)
5. Synthesize their recommendations
6. Present to Chairman as a recommendation (not a formal decision)
7. If Chairman wants to formalize: escalate to `/board-vote`

Quick decisions are logged in meeting records as type `committee` but do NOT create formal decision records unless escalated.

## Evidence Requirements

Directors are expected to support their positions with evidence. Acceptable evidence:

| Type | Example |
|------|---------|
| **Code analysis** | "The current auth module at `src/auth/` uses JWT with no refresh token rotation" |
| **Metrics** | "Bundle size is 450KB, above the 300KB target" |
| **Precedent** | "In DEC-012, we decided to prioritize type safety" |
| **Industry standard** | "OWASP recommends rate limiting on auth endpoints" |
| **Cost data** | "This service costs $50/mo at current scale, estimated $500/mo at 10x" |
| **User data** | "README has 500 stars, suggesting strong community interest" |

Arguments without evidence carry less weight. The Secretary notes when positions lack supporting evidence.
