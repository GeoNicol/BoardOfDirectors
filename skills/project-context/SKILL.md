---
name: project-context
description: Project detection and context loading for Board of Directors. Analyzes the user's project to determine tech stack, domain, and maturity.
---

# Project Context Detection

This skill detects and loads project context for board meetings and setup.

## Detection Protocol

### Step 1: Identify Language and Framework

Read these files (in order of priority, skip if not found):

| File | Detects |
|------|---------|
| `package.json` | Node.js/JavaScript/TypeScript, framework (next, react, vue, express, etc.) |
| `Cargo.toml` | Rust, framework (actix, axum, rocket, etc.) |
| `pyproject.toml` / `setup.py` / `requirements.txt` | Python, framework (django, fastapi, flask, etc.) |
| `go.mod` | Go, framework (gin, echo, fiber, etc.) |
| `Gemfile` | Ruby, framework (rails, sinatra, etc.) |
| `pom.xml` / `build.gradle` | Java/Kotlin, framework (spring, etc.) |
| `*.csproj` | C#/.NET |
| `pubspec.yaml` | Dart/Flutter |
| `composer.json` | PHP, framework (laravel, symfony, etc.) |

### Step 2: Detect Domain Signals

Scan dependencies and file structure for domain signals:

| Signal | Files/Dependencies | Implication |
|--------|-------------------|-------------|
| Authentication | passport, next-auth, clerk, auth0, bcrypt, jsonwebtoken | Security-sensitive, activate CLO |
| Payments | stripe, braintree, square, paypal | Financial operations, enhance CFO |
| Database | prisma, drizzle, typeorm, sequelize, mongoose | Data modeling concerns |
| AI/ML | openai, anthropic, langchain, tensorflow, pytorch | AI ethics considerations |
| Real-time | socket.io, ws, pusher, ably | Scalability concerns |
| File storage | aws-sdk, @google-cloud/storage, multer | Data handling/privacy |
| Email | nodemailer, sendgrid, mailgun | Communication/spam concerns |
| Testing | jest, vitest, pytest, rspec | Quality maturity signal |
| CI/CD | .github/workflows, .gitlab-ci.yml, Jenkinsfile | Process maturity signal |

### Step 3: Assess Maturity

| Indicator | Early Stage | Growing | Mature |
|-----------|-------------|---------|--------|
| Files | < 50 | 50-500 | > 500 |
| Git commits | < 50 | 50-500 | > 500 |
| Contributors | 1-2 | 3-10 | > 10 |
| Test coverage | None/minimal | Some tests | Comprehensive |
| CI/CD | None | Basic | Full pipeline |
| Documentation | README only | Some docs | Full docs site |

### Step 4: Determine Project Type

| Type | Signals |
|------|---------|
| `web-app` | React/Vue/Svelte + Next.js/Nuxt/SvelteKit, component directories |
| `api-service` | Express/FastAPI/Flask, route directories, no frontend |
| `mobile-app` | React Native, Flutter, Swift, Kotlin |
| `cli-tool` | commander, yargs, clap, argparse, bin directory |
| `library` | main/module in package.json, lib directory, no app entry |
| `data-platform` | ETL scripts, data directories, analytics dependencies |
| `ai-ml` | Model files, training scripts, ML framework dependencies |
| `monorepo` | packages/ or apps/ directory, workspaces in package.json |
| `startup` | Early stage + any type above |
| `unknown` | No clear signals |

## Context Files

After detection, write context to `.claude/board/context/`:

### tech-stack.md
```markdown
# Tech Stack

- **Language**: <detected>
- **Framework**: <detected>
- **Runtime**: <Node.js X.X / Python X.X / etc.>
- **Package Manager**: <npm / yarn / pnpm / pip / cargo / etc.>
- **Database**: <detected or "none detected">
- **Testing**: <detected or "none detected">
- **CI/CD**: <detected or "none detected">
- **Key Dependencies**: <top 5-10 significant dependencies>
```

### project-vision.md
```markdown
# Project Vision

<Extracted from CLAUDE.md or README, or user-provided during setup>

## Goals
<Key project goals>

## Constraints
<Any stated constraints or non-goals>
```

## Usage

This skill is used by:
- `/board-setup` — during initial board creation
- `/board-meeting` — to load project context for director agents
- `/board-review` — to understand what's being reviewed in context
