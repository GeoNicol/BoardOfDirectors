---
description: Initialize the Board of Directors for your project. Detects your project type and recommends a tailored board composition.
argument-hint: (no arguments needed)
---

Set up the Board of Directors governance system for this project.

Invoke the `board-setup` skill to run the interactive setup wizard. This will:

1. Analyze the current project (language, framework, dependencies, maturity)
2. Recommend a board composition tailored to this project
3. Let the Chairman (user) customize the board
4. Initialize the `.claude/board/` persistence layer
5. Present available commands

This command should be run once per project. If `.claude/board/config.json` already exists, ask the Chairman if they want to reconfigure.
