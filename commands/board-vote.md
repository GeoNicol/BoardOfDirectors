---
description: Call a formal vote on a specific motion. Skips discussion — goes straight to voting.
argument-hint: <motion text>
---

Call a formal board vote on the given motion.

## Prerequisites
- Board must be initialized (`.claude/board/config.json` must exist)

## Execution

This is the fast path — no deliberation, just voting.

1. **Load board state**: Read config and active directors
2. **Present motion to Chairman**: Confirm the motion text before proceeding
3. **Dispatch all active directors in parallel** for votes:
   - Each receives the motion text and their memory
   - Each returns: VOTE (FOR/AGAINST/ABSTAIN) + 1-sentence rationale
4. **Tally and present results** to Chairman
5. **Chairman decides**: APPROVE / VETO / DEFER / AMEND
6. **Record**: Secretary writes decision record and updates state

## Arguments

`$ARGUMENTS` is the motion text. It should be a clear, actionable statement:
- Good: "Adopt Vitest as our test framework for all new test files"
- Bad: "What test framework should we use?" (This is a question — suggest `/board-meeting` instead)

If the argument looks like a question rather than a motion, suggest using `/board-meeting` for full deliberation instead.
