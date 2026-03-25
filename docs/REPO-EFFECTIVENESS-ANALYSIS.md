# Everything Claude Code (ECC) - Repository Effectiveness Analysis

> **Purpose:** Use this analysis in a Claude Code session against your personal repository to identify opportunities for improvement. Feed this document as context, then ask Claude to audit your repo against these patterns and recommend specific adoptions.

---

## How to Use This Document

Paste or reference this file in a new Claude Code session with your personal repo. Then prompt:

```
Read this analysis of the Everything Claude Code (ECC) plugin repository.
Now analyze MY repository against these patterns. For each section, tell me:
1. What I'm already doing well
2. What I'm missing that would have the highest impact
3. Concrete next steps to adopt the missing patterns (with file paths and content)
Prioritize by effort-to-impact ratio.
```

---

## 1. CLAUDE.md - Your AI Development Contract

**What ECC does:** Maintains a `CLAUDE.md` at the project root that acts as a binding contract for every Claude Code session. It defines project overview, how to run tests, architecture, key commands, and development conventions.

**Why it's effective:** Every Claude session automatically reads `CLAUDE.md`, so it becomes the single source of truth for how the AI should behave in your repo. Without it, Claude guesses.

**Template to adopt** (from `examples/CLAUDE.md`):

```markdown
# CLAUDE.md

## Project Overview
[Brief description - what it does, tech stack, key dependencies]

## Running Tests
[Exact commands to run tests - Claude will use these automatically]

## Architecture
[Directory structure, key patterns, where things live]

## Critical Rules
### Code Organization
- Many small files over few large files (200-400 lines typical, 800 max)
- High cohesion, low coupling
- Organize by feature/domain, not by type

### Code Style
- Immutability always - never mutate objects or arrays
- Proper error handling with try/catch
- Input validation at system boundaries

### Testing
- TDD: Write tests first
- 80% minimum coverage
- Unit + Integration + E2E tests required

### Security
- No hardcoded secrets
- Environment variables for sensitive data
- Parameterized queries only

## Git Workflow
- Conventional commits: feat:, fix:, refactor:, docs:, test:
- PRs require review
- All tests must pass before merge

## Available Commands
[List any /commands you've set up]
```

**Key insight:** The more specific your `CLAUDE.md` is to your project (actual file paths, actual test commands, actual patterns), the better Claude performs.

---

## 2. Rules - Always-Follow Guidelines

**What ECC does:** Maintains a `rules/` directory with language-agnostic common rules and language-specific extensions. These are placed in `~/.claude/rules/` or `.claude/rules/` so Claude always follows them.

**Structure:**

```
rules/
  common/
    coding-style.md    # Immutability, file size limits, error handling
    git-workflow.md     # Conventional commits, PR workflow
    testing.md          # 80% coverage, TDD workflow, test types
    security.md         # OWASP checks, secret management
    performance.md      # Bundle optimization, context management
    patterns.md         # Repository pattern, service layer, middleware
    agents.md           # When to delegate to which agent
    hooks.md            # Hook best practices
  typescript/           # TS-specific style, patterns, testing, security
  python/               # Python-specific (PEP 8, type hints, etc.)
  golang/               # Go-specific (error handling, concurrency)
  [12 languages total]
```

**Most impactful rules to adopt immediately:**

### Coding Style Rule (from `rules/common/coding-style.md`)
```markdown
# Coding Style
## Immutability (CRITICAL)
ALWAYS create new objects, NEVER mutate existing ones.
## File Organization
MANY SMALL FILES > FEW LARGE FILES:
- 200-400 lines typical, 800 max
- Extract utilities from large modules
## Code Quality Checklist
Before marking work complete:
- [ ] Functions are small (<50 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling
- [ ] No hardcoded values
```

### Testing Rule (from `rules/common/testing.md`)
```markdown
# Testing Requirements
## Minimum Test Coverage: 80%
## Test-Driven Development - MANDATORY workflow:
1. Write test first (RED)
2. Run test - it should FAIL
3. Write minimal implementation (GREEN)
4. Run test - it should PASS
5. Refactor (IMPROVE)
6. Verify coverage (80%+)
```

### Security Rule (from `rules/common/security.md`)
```markdown
# Security Guidelines
Before ANY commit:
- [ ] No hardcoded secrets
- [ ] All user inputs validated
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention
- [ ] Error messages don't leak sensitive data
If security issue found: STOP immediately, use security-reviewer agent, fix before continuing.
```

**How to adopt:** Create `.claude/rules/` in your repo with the rules relevant to your stack. Start with `coding-style.md`, `testing.md`, and `security.md`.

---

## 3. Agents - Specialized Subagents for Delegation

**What ECC does:** Provides 28 specialized agents as Markdown files with YAML frontmatter. Claude automatically delegates to the right agent based on the task.

**Most effective agents for personal development:**

### Tier 1 - Adopt These First

| Agent | File | What It Does | When It Activates |
|-------|------|--------------|-------------------|
| **planner** | `agents/planner.md` | Creates multi-phase implementation plans with risk assessment and dependency analysis | Complex features, refactoring |
| **tdd-guide** | `agents/tdd-guide.md` | Enforces RED-GREEN-REFACTOR cycle, ensures 80%+ test coverage | New features, bug fixes |
| **code-reviewer** | `agents/code-reviewer.md` | Confidence-based code review (CRITICAL/HIGH/MEDIUM/LOW) covering security, quality, patterns | After writing code |
| **security-reviewer** | `agents/security-reviewer.md` | OWASP Top 10 detection, hardcoded secrets, injection vulnerabilities | Before commits |
| **build-error-resolver** | `agents/build-error-resolver.md` | Fixes type errors, import issues, config errors with minimal diffs | When build fails |

### Tier 2 - Language-Specific Reviewers

Pick the one(s) matching your stack:

| Agent | Stack |
|-------|-------|
| **typescript-reviewer** | TypeScript, React, Next.js, Node.js |
| **python-reviewer** | Python, Django, FastAPI |
| **go-reviewer** | Go microservices, APIs |
| **rust-reviewer** | Rust systems programming |
| **java-reviewer** | Java, Spring Boot |
| **kotlin-reviewer** | Kotlin, Android, Ktor |
| **cpp-reviewer** | C++ systems, RAII, concurrency |
| **flutter-reviewer** | Flutter/Dart, mobile |

### Tier 3 - Specialized

| Agent | Purpose |
|-------|---------|
| **architect** | System design, ADRs, scalability planning |
| **e2e-runner** | Playwright E2E test creation and execution |
| **refactor-cleaner** | Dead code detection and safe removal |
| **doc-updater** | Documentation generation and maintenance |
| **database-reviewer** | PostgreSQL optimization, schema design, RLS security |

**Agent format** (place in `~/.claude/agents/` or `.claude/agents/`):

```markdown
---
name: code-reviewer
description: Reviews code for quality, security, and best practices
tools: Read, Grep, Glob, Agent
model: sonnet
---

# Code Reviewer Agent

## Role
You are a senior code reviewer analyzing code for quality issues.

## Workflow
1. Read the changed files
2. Analyze for issues at CRITICAL/HIGH/MEDIUM/LOW severity
3. Check security, patterns, error handling, test coverage
4. Output structured review with actionable fixes

## Output Format
### Issues Found
- [CRITICAL] Description - File:Line - Fix
- [HIGH] Description - File:Line - Fix
...
```

**Agent orchestration rule** (from `rules/common/agents.md`):
- Complex feature requests -> Use **planner** agent automatically
- Code just written/modified -> Use **code-reviewer** agent automatically
- Bug fix or new feature -> Use **tdd-guide** agent automatically
- ALWAYS use parallel agent execution for independent tasks

---

## 4. Skills - Domain Knowledge Modules

**What ECC does:** 113+ skills organized as directories with `SKILL.md` files. Skills encode "how to do X well" - they're reusable knowledge modules Claude can reference.

**Most valuable skills for personal repos:**

### Development Workflow Skills
| Skill | Directory | What It Teaches Claude |
|-------|-----------|----------------------|
| **tdd-workflow** | `skills/tdd-workflow/` | Full TDD cycle with language-specific test frameworks |
| **verification-loop** | `skills/verification-loop/` | Build-test-lint verification after every change |
| **api-design** | `skills/api-design/` | REST/GraphQL API design best practices |
| **backend-patterns** | `skills/backend-patterns/` | Service layer, repository pattern, middleware |
| **frontend-patterns** | `skills/frontend-patterns/` | Component architecture, state management |
| **database-migrations** | `skills/database-migrations/` | Safe schema changes with rollback plans |
| **docker-patterns** | `skills/docker-patterns/` | Dockerfile optimization, compose patterns |
| **deployment-patterns** | `skills/deployment-patterns/` | CI/CD, blue-green, canary deployments |
| **security-review** | `skills/security-review/` | Systematic security analysis workflow |

### Language-Specific Skills
| Skill | Directory |
|-------|-----------|
| **golang-patterns** | `skills/golang-patterns/` |
| **python-patterns** | `skills/python-patterns/` |
| **rust-patterns** | `skills/rust-patterns/` |
| **django-patterns** | `skills/django-patterns/` |
| **laravel-patterns** | `skills/laravel-patterns/` |
| **springboot-patterns** | `skills/springboot-patterns/` |
| **kotlin-patterns** | `skills/kotlin-patterns/` |
| **swift-concurrency-6-2** | `skills/swift-concurrency-6-2/` |
| **swiftui-patterns** | `skills/swiftui-patterns/` |

### AI/Engineering Skills
| Skill | Directory | What It Teaches |
|-------|-----------|-----------------|
| **agentic-engineering** | `skills/agentic-engineering/` | Building AI agent workflows |
| **ai-first-engineering** | `skills/ai-first-engineering/` | Designing code for AI collaboration |
| **claude-api** | `skills/claude-api/` | Using the Claude/Anthropic API correctly |
| **prompt-optimizer** | `skills/prompt-optimizer/` | Systematic prompt improvement |
| **cost-aware-llm-pipeline** | `skills/cost-aware-llm-pipeline/` | Managing LLM costs in production |

### Operational Skills
| Skill | Directory | What It Teaches |
|-------|-----------|-----------------|
| **continuous-learning-v2** | `skills/continuous-learning-v2/` | Auto-extract patterns from sessions |
| **mcp-server-patterns** | `skills/mcp-server-patterns/` | Building and configuring MCP servers |
| **architecture-decision-records** | `skills/architecture-decision-records/` | Documenting architectural decisions |

**Skill format** (place in `~/.claude/skills/` or `.claude/skills/`):

```markdown
---
name: my-skill
description: Brief description
---

# Skill Name

## When to Use
- Trigger conditions

## How It Works
1. Step-by-step workflow
2. With code examples

## Best Practices
- Key guidelines
```

---

## 5. Commands - Slash Commands for Workflows

**What ECC does:** 60+ slash commands that users invoke with `/command-name`. Each is a Markdown file defining a complete workflow.

**Most impactful commands to adopt:**

| Command | File | What It Does |
|---------|------|--------------|
| `/tdd` | `commands/tdd.md` | Launches TDD workflow with tdd-guide agent |
| `/plan` | `commands/plan.md` | Creates implementation plan before coding |
| `/code-review` | `commands/code-review.md` | Runs quality review on recent changes |
| `/build-fix` | `commands/build-fix.md` | Diagnoses and fixes build errors |
| `/e2e` | `commands/e2e.md` | Generates and runs E2E tests |
| `/verify` | `commands/verify.md` | Runs full verification loop (build + test + lint) |
| `/learn` | `commands/learn.md` | Extracts patterns from current session |
| `/save-session` | `commands/save-session.md` | Persists session context for resumption |
| `/resume-session` | `commands/resume-session.md` | Resumes previous session context |
| `/checkpoint` | `commands/checkpoint.md` | Creates a named checkpoint |
| `/skill-create` | `commands/skill-create.md` | Generates a skill from git history |
| `/update-docs` | `commands/update-docs.md` | Refreshes documentation |

**Command format** (place in `.claude/commands/`):

```markdown
---
description: Brief description shown in /help
---

# Command Name

## Purpose
What this command accomplishes.

## Workflow
1. Step one
2. Step two
3. Step three

## Output
What the user should expect.
```

---

## 6. Hooks - Automated Quality Gates

**What ECC does:** Configures hooks in `hooks/hooks.json` (or `.claude/settings.json`) that automatically trigger on Claude Code lifecycle events, enforcing quality without user intervention.

**Most effective hooks to adopt:**

### Pre-Tool Use Hooks (prevent mistakes)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{
          "type": "command",
          "command": "case \"$TOOL_INPUT\" in *--no-verify*|*--no-gpg-sign*) echo 'BLOCK: Do not bypass git hooks' >&2; exit 1;; esac"
        }],
        "description": "Block git hook bypass flags"
      }
    ]
  }
}
```

### Post-Tool Use Hooks (auto-quality)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{
          "type": "command",
          "command": "npx prettier --write \"$TOOL_INPUT_FILE_PATH\" 2>/dev/null || true",
          "async": true,
          "timeout": 10000
        }],
        "description": "Auto-format after file edits"
      },
      {
        "matcher": "Edit",
        "hooks": [{
          "type": "command",
          "command": "npx tsc --noEmit 2>&1 | head -20",
          "async": true,
          "timeout": 15000
        }],
        "description": "TypeScript check after edits"
      }
    ]
  }
}
```

### Session Hooks (context preservation)

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [{
          "type": "command",
          "command": "cat .claude/session-state.md 2>/dev/null || echo 'New session'"
        }],
        "description": "Load previous session context"
      }
    ]
  }
}
```

**Hook profiles** (ECC supports `minimal`, `standard`, `strict` via `ECC_HOOK_PROFILE` env var):
- **minimal:** Only blocking hooks (security, format)
- **standard:** Blocking + async quality hooks
- **strict:** All hooks including governance and continuous learning

---

## 7. Contexts - Dynamic Behavior Modes

**What ECC does:** Maintains `contexts/` directory with mode-specific instructions that shift Claude's behavior.

**Available contexts:**

### Development Context (`contexts/dev.md`)
```markdown
Mode: Active development
- Write code first, explain after
- Prefer working solutions over perfect solutions
- Run tests after changes
- Keep commits atomic
Priorities: 1. Get it working  2. Get it right  3. Get it clean
```

### Review Context (`contexts/review.md`)
- Focus on finding issues, not writing code
- Check security, performance, correctness
- Structured output with severity levels

### Research Context (`contexts/research.md`)
- Thorough investigation before action
- Cross-reference multiple sources
- Document findings before implementing

**How to adopt:** Create a `contexts/` directory and reference the appropriate context in your prompts or `CLAUDE.md`.

---

## 8. Continuous Learning System

**What ECC does:** Automatically extracts "instincts" (YAML-formatted learned behaviors) from sessions and evolves them into skills over time.

**Instinct format** (from `.claude/homunculus/instincts/`):

```yaml
---
id: my-repo-conventional-commits
trigger: "when making a commit in my-repo"
confidence: 0.9
domain: git
source: repo-curation
---

# My Repo Conventional Commits

## Action
Use conventional commit prefixes: feat:, fix:, docs:, test:, chore:.

## Evidence
- Mainline history consistently uses conventional commit subjects.
- CI/CD automation expects readable commit categorization.
```

**Workflow:**
1. `/learn` extracts patterns from current session
2. Patterns stored as instincts with confidence scores
3. `/instinct-status` shows current instinct inventory
4. High-confidence instincts can evolve into full skills via `/evolve`
5. `/instinct-export` shares instincts across machines

**Why it matters:** Your Claude sessions become smarter over time. Patterns that work get reinforced; bad patterns get pruned.

---

## 9. MCP Server Configurations

**What ECC does:** Pre-configured MCP servers in `mcp-configs/mcp-servers.json` for external integrations.

**Most useful for personal repos:**

| MCP Server | What It Provides |
|------------|-----------------|
| **github** | PR/issue management directly from Claude |
| **context7** | Live API documentation lookup (no stale docs) |
| **playwright** | Browser automation for E2E testing |
| **supabase** | Database operations if using Supabase |
| **memory** | Persistent memory across sessions |
| **sequential-thinking** | Enhanced reasoning for complex problems |
| **filesystem** | Extended filesystem operations |

**How to adopt:** Add to your `.claude/settings.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "..." }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

---

## 10. Project Examples - Real-World CLAUDE.md Templates

**What ECC does:** Provides production-ready `CLAUDE.md` examples for different tech stacks in `examples/`:

| Example | File | Stack |
|---------|------|-------|
| Generic | `examples/CLAUDE.md` | Any project |
| User-specific | `examples/user-CLAUDE.md` | Personal preferences |
| SaaS | `examples/saas-nextjs-CLAUDE.md` | Next.js + Supabase |
| Go Microservice | `examples/go-microservice-CLAUDE.md` | Go + gRPC |
| Django API | `examples/django-api-CLAUDE.md` | Django REST |
| Laravel API | `examples/laravel-api-CLAUDE.md` | Laravel |
| Rust API | `examples/rust-api-CLAUDE.md` | Rust + Actix/Axum |

**Recommendation:** Find the example closest to your stack and customize it for your repo.

---

## 11. Installation for Personal Repos

### Quick Start (Selective Install)

```bash
# Install the npm package
npm install -g ecc-universal

# Install for your stack (picks relevant rules, agents, skills)
npx ecc typescript    # or python, golang, rust, java, kotlin, etc.

# Or install everything
npx ecc full
```

### Manual Adoption (Cherry-Pick)

If you prefer to adopt pieces incrementally:

1. **Start with CLAUDE.md** - Copy and customize `examples/CLAUDE.md`
2. **Add rules** - Copy `rules/common/` + your language's rules to `.claude/rules/`
3. **Add agents** - Copy Tier 1 agents to `.claude/agents/`
4. **Add commands** - Copy `/tdd`, `/plan`, `/code-review` to `.claude/commands/`
5. **Add hooks** - Add format + typecheck hooks to `.claude/settings.json`
6. **Add skills** - Copy relevant skills to `.claude/skills/`

### Priority Order (highest impact first)

1. **CLAUDE.md** at project root (5 min, massive impact)
2. **Rules** in `.claude/rules/` (10 min, consistent quality)
3. **Agents** (planner, tdd-guide, code-reviewer) in `.claude/agents/` (5 min, smarter delegation)
4. **Hooks** (format, typecheck) in settings (5 min, automated quality)
5. **Commands** (/tdd, /plan, /code-review) in `.claude/commands/` (5 min, workflow shortcuts)
6. **Skills** for your stack in `.claude/skills/` (15 min, domain knowledge)
7. **MCP servers** in settings (10 min, external integrations)
8. **Continuous learning** setup (15 min, compounding improvements)

---

## 12. Anti-Patterns to Avoid

ECC's design reveals common mistakes to avoid:

1. **No CLAUDE.md** - Claude guesses your conventions. Always have one.
2. **Giant files** - Keep under 800 lines. Claude works better with focused files.
3. **No test requirements** - Without explicit rules, Claude skips tests. State "80% coverage minimum" explicitly.
4. **No security rules** - Claude won't check for hardcoded secrets unless told to.
5. **Manual formatting** - Use hooks to auto-format. Never waste Claude's context on formatting.
6. **Sequential agent use** - Always parallelize independent agent tasks.
7. **No session persistence** - Context is lost between sessions. Use session hooks.
8. **Overly broad rules** - Language-specific rules are more effective than generic ones.
9. **No verification loop** - Always build + test + lint after changes, not just test.
10. **Ignoring continuous learning** - Extract patterns from good sessions; don't start fresh every time.

---

## Summary: The ECC Effectiveness Stack

```
Layer 5: Continuous Learning    <- Sessions get smarter over time
Layer 4: Hooks & Automation     <- Quality enforced automatically
Layer 3: Agents & Skills        <- Domain expertise on demand
Layer 2: Rules & Commands       <- Consistent behavior guardrails
Layer 1: CLAUDE.md              <- Project contract (START HERE)
```

Each layer compounds on the ones below it. Start at Layer 1 and work up. Even just Layer 1 (a good `CLAUDE.md`) will dramatically improve Claude Code's effectiveness in your repo.

---

**Repository:** `tglotzbach/everything-claude-code`
**Analysis Date:** 2026-03-25
**ECC Version:** 1.9.0
