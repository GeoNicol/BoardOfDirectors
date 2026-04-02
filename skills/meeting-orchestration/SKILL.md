---
name: meeting-orchestration
description: Core meeting engine for Board of Directors. Orchestrates multi-phase deliberation with parallel agent dispatch, cross-examination, synthesis, voting, and recording.
---

# Meeting Orchestration

This skill drives the full board meeting lifecycle. It is the central engine of the Board of Directors plugin.

## Prerequisites

- `.claude/board/config.json` must exist (run `/board-setup` first)
- At least 2 active directors in the config

## Meeting Types

| Type | Attendees | When |
|------|-----------|------|
| `full-board` | All active directors + secretary | Major decisions, strategic direction |
| `committee` | Subset of directors + secretary | Domain-specific topics |
| `advisory` | Directors + specific advisers + secretary | Topics needing specialized expertise |
| `emergency` | All active directors + secretary | Urgent, time-sensitive decisions |

## Orchestration Protocol

### PHASE 1: CONVENE

1. **Load board state**:
   - Read `.claude/board/config.json` for board composition and preferences
   - For each active director, read `.claude/board/members/<role>.json`
   - Read `.claude/board/decisions/index.json` and load the last 5 decisions that are relevant to the topic
   - Read `.claude/board/context/project-vision.md` and `.claude/board/context/tech-stack.md` if they exist

2. **Determine attendees**:
   - `full-board`: All directors where `active: true`
   - `committee`: Select directors whose `expertise` array overlaps with the topic keywords
   - `advisory`: Committee + specific advisers
   - Default to `full-board` if meeting type not specified

3. **Assign meeting ID**: Increment `counters.meeting` in config and format as `MTG-<NNN>` (zero-padded to 3 digits)

4. **Present agenda to Chairman**:

```
## Board Meeting MTG-<NNN>

**Topic**: <from user input>
**Type**: <meeting type>
**Attendees**: <list of directors>

### Agenda
1. <parsed agenda items from topic>

Shall we proceed with this agenda, Chairman? You may add, modify, or remove items.
```

Use AskUserQuestion to let the Chairman approve or modify the agenda before proceeding.

### PHASE 2: DELIBERATION

For each agenda item:

#### Round 1 — Initial Positions (PARALLEL)

Dispatch ALL attending directors simultaneously using the Agent tool. Each agent receives:

**Prompt template for each director:**
```
You are the <TITLE> on the Board of Directors for <PROJECT_NAME>.

## Your Role
<Content from agents/<role>.md>

## Your Memory
<Content from .claude/board/members/<role>.json>

## Project Context
- Tech Stack: <from context/tech-stack.md>
- Vision: <from context/project-vision.md>

## Relevant Past Decisions
<Last 5 relevant decisions with their outcomes>

## Current Agenda Item
<The specific agenda item text>

## Your Task
Provide your position on this agenda item. Structure your response EXACTLY as:

### Technical/Financial/Product/Legal/Growth Assessment
<Your domain-specific analysis, 2-4 paragraphs with evidence>

### Key Concerns
- <Concern 1>
- <Concern 2>
- <Concern 3 if applicable>

### Recommendation
<SUPPORT / OPPOSE / MODIFY>
<If MODIFY, specify what changes you'd recommend>
<Conditions for your support, if any>

### Confidence
<HIGH / MEDIUM / LOW>
<What would change your assessment>

### Questions for Other Directors
<Optional: specific questions for other directors by role>

### Request Adviser Input
<Optional: if you need a specific adviser's input, name them and your question>
```

**CRITICAL**: Use `subagent_type` matching each director's agent name (e.g., `board-cto`, `board-cfo`). Dispatch ALL directors in a SINGLE message with multiple Agent tool calls for maximum parallelism.

Collect all responses and present them to the Chairman:

```
## Round 1 — Initial Positions

### CTO (Technical Director)
<Summarized position — 3-4 sentences>
**Recommendation**: <SUPPORT/OPPOSE/MODIFY>
**Confidence**: <HIGH/MEDIUM/LOW>

### CFO (Financial Director)
<Summarized position>
...

### Areas of Agreement
- <point 1>
- <point 2>

### Areas of Disagreement
- <CTO vs CFO on X>
- <CPO vs CLO on Y>
```

#### Round 2 — Cross-Examination (CONDITIONAL)

**Skip this round if**: All directors agree on the same recommendation.

**If disagreements exist**:

1. Identify disagreement pairs (e.g., CTO opposes but CFO supports)
2. For each pair, dispatch focused rebuttal agents:
   - Give Director A the full text of Director B's position
   - Ask them to address the counterarguments specifically
   - Limit to 2 paragraphs per rebuttal
3. Maximum 2 exchanges per pair

**If adviser input was requested**:
- Dispatch the requested adviser agent with the question and full context
- Present adviser's analysis to the board

Present Round 2 results to Chairman.

#### Round 3 — Synthesis

Dispatch the Secretary agent with ALL Round 1 and Round 2 proceedings. The Secretary:

1. Summarizes areas of consensus
2. Highlights remaining disagreements with each side's strongest argument
3. Formulates one or more clear motions for voting
4. Flags any issues that need Chairman input before voting

Present the synthesis and proposed motion(s) to the Chairman:

```
## Synthesis

### Consensus
<What the board agrees on>

### Remaining Disagreements
<Who disagrees and why — strongest argument from each side>

### Proposed Motion
"<Clear, actionable motion text>"

Chairman, shall we proceed to vote on this motion? You may amend the motion text.
```

Use AskUserQuestion to get Chairman approval on the motion text.

### PHASE 3: VOTING

For each approved motion, dispatch ALL directors in parallel with:

**Vote prompt:**
```
You are the <TITLE>. The board has deliberated on the following motion:

"<Motion text>"

Summary of discussion:
<Key arguments for and against>

Your position from deliberation:
<Their Round 1/2 position>

Cast your vote: FOR, AGAINST, or ABSTAIN
Provide a 1-sentence rationale.

Respond in EXACTLY this format:
VOTE: <FOR|AGAINST|ABSTAIN>
RATIONALE: <1 sentence>
```

Collect votes and present to Chairman:

```
## Vote Results

**Motion**: "<motion text>"

| Director | Vote | Rationale |
|----------|------|-----------|
| CTO | FOR | <rationale> |
| CFO | AGAINST | <rationale> |
| ... | ... | ... |

**Tally**: <X> FOR, <Y> AGAINST, <Z> ABSTAIN
**Result**: <PASSED / FAILED / TIED>

Chairman, your decision:
- **APPROVE** — Accept the board's vote
- **VETO** — Override (please provide your reason)
- **DEFER** — Table for a future meeting
- **AMEND** — Modify the motion and re-vote
```

Use AskUserQuestion for Chairman's decision. If VETO, ask for the reason.

### PHASE 4: RECORD AND CLOSE

Dispatch the Secretary agent with the complete meeting proceedings to:

1. Write the meeting record to `.claude/board/meetings/MTG-<NNN>.json`
2. Write decision record(s) to `.claude/board/decisions/DEC-<NNN>.json`
3. Update `.claude/board/decisions/index.json`
4. Update each director's memory file in `.claude/board/members/`
5. Update `.claude/board/actions/action-items.json` with any new items
6. Update counters in `.claude/board/config.json`
7. Compile and return formatted markdown minutes

Present the final minutes to the Chairman:

```
## Meeting Adjourned

<Formatted minutes from Secretary>

### Summary
- **Decisions made**: <count>
- **Action items**: <count>
- **Next steps**: <key items>

Minutes have been recorded. Use `/board-minutes` to review past meetings.
```

## Efficiency Guidelines

- Use `model: opus` only for the CTO agent (complex reasoning). All others use `sonnet`.
- Parallel dispatch in Round 1 and Voting phases gives ~5x speedup.
- If only 2-3 directors are active, the meeting runs much faster — recommend lean boards for small projects.
- `/board-decide` is the lightweight alternative for quick questions that don't need full deliberation.
