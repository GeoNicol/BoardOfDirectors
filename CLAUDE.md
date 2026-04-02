# Board of Directors Plugin

This is a Claude Code plugin that implements a circular AI governance system.

## Overview

The Board of Directors consists of specialized AI agents (directors) who deliberate on project decisions. The user serves as CEO and Chairman of the Board with veto power over all decisions. Advisers provide specialized expertise on demand.

## Governance Model

- **Circular organization**: All directors have equal voting weight. No hierarchy among directors.
- **Chairman (user)**: Sets agenda, approves/vetoes decisions, can override process.
- **Directors**: Domain experts who deliberate, present evidence, and vote on motions.
- **Advisers**: Non-voting specialists called in when the board needs deep expertise.
- **Secretary**: Non-voting agent that records minutes, manages persistence, tracks action items.

## Persistence

All board state is stored in the user's project at `.claude/board/` as JSON files:
- `config.json` — Board composition and preferences
- `members/<role>.json` — Per-member memory and positions
- `meetings/<id>.json` — Meeting records with full minutes
- `decisions/DEC-<NNN>.json` — Decision records with rationale and votes
- `actions/action-items.json` — Tracked action items

## Commands

- `/board-setup` — Initialize the board for a project
- `/board-meeting <topic>` — Convene a full board meeting
- `/board-decide <question>` — Quick decision with relevant directors
- `/board-vote <motion>` — Formal vote on a motion
- `/board-status` — View board dashboard
- `/board-review` — Multi-perspective code review
- `/board-minutes` — View past meeting records
- `/board` — Main router

## Decision Protocol

1. Motion raised with evidence
2. Directors deliberate (parallel initial positions, then rebuttals if disagreements)
3. Secretary synthesizes and formulates motion
4. Directors vote (FOR / AGAINST / ABSTAIN)
5. Chairman approves, vetoes, defers, or amends
6. Decision recorded with full rationale and dissenting opinions
