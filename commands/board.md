---
description: Board of Directors — main command router. Routes to sub-commands or starts a quick decision.
argument-hint: <sub-command or question>
---

Main entry point for the Board of Directors.

## Routing

Parse `$ARGUMENTS` and route to the appropriate sub-command:

| Input | Routes to |
|-------|-----------|
| `setup` | `/board-setup` — Initialize the board |
| `meeting <topic>` | `/board-meeting <topic>` — Full board meeting |
| `decide <question>` | `/board-decide <question>` — Quick decision |
| `vote <motion>` | `/board-vote <motion>` — Formal vote |
| `status` | `/board-status` — Dashboard |
| `review [files]` | `/board-review [files]` — Code review |
| `minutes [id]` | `/board-minutes [id]` — View past meetings |
| No arguments | `/board-status` — Show dashboard |
| Unstructured question | `/board-decide <question>` — Quick decision |

## Detection Logic

1. If `$ARGUMENTS` starts with a known sub-command keyword (setup, meeting, decide, vote, status, review, minutes), route to that command.
2. If `$ARGUMENTS` is empty, show the status dashboard.
3. If `$ARGUMENTS` is an unstructured question or topic, treat it as a quick decision and route to `/board-decide`.

## First-Time Check

Before routing, check if `.claude/board/config.json` exists. If not:

```
The Board of Directors hasn't been set up for this project yet.

Run `/board-setup` to initialize your board with directors tailored to your project.
```
