---
description: Convene a full board meeting with deliberation, cross-examination, voting, and recorded minutes.
argument-hint: <topic or agenda items>
---

Convene a Board of Directors meeting on the given topic.

## Prerequisites
- Board must be initialized (run `/board-setup` first)
- Check that `.claude/board/config.json` exists. If not, inform the user to run `/board-setup`.

## Execution

Invoke the `meeting-orchestration` skill with the user's topic as the agenda.

The meeting follows this protocol:

1. **CONVENE**: Load board state, determine attendees, present agenda to Chairman for approval
2. **DELIBERATE**:
   - Round 1: All directors give initial positions (dispatched in parallel)
   - Round 2: Cross-examination if disagreements exist (conditional)
   - Round 3: Secretary synthesizes and formulates motion(s)
3. **VOTE**: Each director votes on the motion(s), results presented to Chairman
4. **RECORD**: Secretary writes meeting minutes, decision records, updates member memories

The Chairman (user) has control at every gate:
- Approves/modifies agenda before deliberation
- Approves/amends motion text before voting
- Approves/vetoes/defers/amends after vote results

## Arguments

The `$ARGUMENTS` contains the meeting topic. Parse it as:
- A single topic: "Should we migrate to TypeScript?"
- Multiple agenda items separated by semicolons: "TypeScript migration; Test framework selection; CI/CD pipeline"
- A reference to code: "Review the auth module architecture"

If no arguments provided, ask the Chairman what topic they'd like to discuss.
