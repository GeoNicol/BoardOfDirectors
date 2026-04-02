---
description: Multi-perspective code review by board directors. Each director reviews through their domain lens.
argument-hint: [file paths or "recent changes"]
---

Request a board-level code review from multiple directors, each reviewing through their expertise lens.

## Prerequisites
- Board must be initialized (`.claude/board/config.json` must exist)

## Execution

### Step 1: Determine Scope

Parse `$ARGUMENTS`:
- **Specific files**: Review those files
- **"recent changes"** or no argument: Use `git diff HEAD~1` or `git diff --staged` to find changed files
- **PR reference**: Use `git diff main...HEAD` for all changes on the branch

### Step 2: Select Reviewers

Based on the files being reviewed, select relevant directors:

| File Type | Reviewers |
|-----------|-----------|
| Source code (*.ts, *.py, etc.) | CTO (always), plus domain-specific |
| Configuration (*.json, *.yaml) | CTO |
| Dependencies (package.json, etc.) | CTO + CFO (cost) + CLO (licensing) |
| Auth/security code | CTO + CLO + Security Adviser |
| UI components | CTO + CPO + UX Adviser (if available) |
| Documentation | CPO + CMO |
| CI/CD pipelines | CTO |
| Database migrations | CTO + CLO (data privacy) |

### Step 3: Parallel Dispatch

Dispatch selected reviewers simultaneously. Each receives:
- The diff or file contents
- Their role definition and memory
- Project context (tech stack, conventions)
- Instruction to review through their domain lens

Each returns a structured review:
```
### <Role> Review

**Overall**: <APPROVE / REQUEST CHANGES / COMMENT>

**Findings**:
1. [<SEVERITY>] <file:line> — <finding>
2. [<SEVERITY>] <file:line> — <finding>

**Commendations** (optional):
- <What's done well>
```

Severity levels: CRITICAL, HIGH, MEDIUM, LOW, NIT

### Step 4: Compile Review

```
## Board Code Review

**Scope**: <files or description>
**Reviewers**: <who reviewed>

### Summary
- **Critical issues**: <count>
- **High issues**: <count>
- **Medium issues**: <count>
- **Approvals**: <count> / <total reviewers>

### CTO (Technical Director)
<Their review>

### CLO (Legal & Compliance)
<Their review>

### <Other reviewers>
<Their reviews>

### Consolidated Action Items
1. [CRITICAL] <description> — needs immediate attention
2. [HIGH] <description>
...

---
*Board review complete. Address critical and high issues before merging.*
```

This command does NOT create a formal decision record. It's advisory. If the review reveals a significant concern, the reviewer may recommend escalating to `/board-meeting`.
