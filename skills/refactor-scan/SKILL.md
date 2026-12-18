---
name: refactor-scan
description: Scan the codebase for refactoring opportunities with specialized agents and write a scored report
argument-hint: "[scope: full|quick|complexity|duplication|patterns|modernize|debt|extract]"
allowed-tools: Bash(ls *) Bash(cat *) Bash(find *) Read Glob Grep Edit Write Agent AskUserQuestion WebSearch
disable-model-invocation: true
---

# Refactoring Opportunity Scanner

Comprehensive code quality scan to identify refactoring opportunities, technical debt, and modernization possibilities across your codebase.

## Scan Scope

Parse `$ARGUMENTS` to determine scope:

| Argument | Description |
|----------|-------------|
| `full` (default) | All refactoring checks (complexity + duplication + patterns + smells + modernization + debt) |
| `quick` | High-priority issues only (critical complexity, obvious duplication, dead code) |
| `complexity` | Only code complexity analysis (cyclomatic, cognitive, nesting, length) |
| `duplication` | Only duplication detection (clone blocks, similar patterns) |
| `patterns` | Only design pattern opportunities |
| `modernize` | Only modernization suggestions (legacy to modern patterns) |
| `debt` | Only architecture debt analysis (coupling, dependencies, layers) |
| `extract` | Focus on extract method/class opportunities |

---

## Step 1: Tech Stack Detection

Automatically detect the project's technology stack:

### 1.1 Language Detection

**Search for primary language indicators:**

| Indicator | Language |
|-----------|----------|
| `tsconfig.json`, `*.ts` files | TypeScript |
| `package.json` without TS | JavaScript |
| `requirements.txt`, `pyproject.toml`, `*.py` | Python |
| `composer.json`, `*.php` | PHP |
| `*.csproj`, `*.sln` | C#/.NET |
| `go.mod`, `*.go` | Go |
| `pom.xml`, `build.gradle`, `*.java` | Java |
| `Cargo.toml`, `*.rs` | Rust |

### 1.2 Framework Detection

**Backend Frameworks:**
- `@nestjs/*` -> NestJS
- `express` -> Express.js
- `fastify` -> Fastify
- `django`, `flask`, `fastapi` -> Python web
- `laravel`, `symfony` -> PHP
- `gin`, `echo`, `fiber` -> Go web
- `spring` -> Spring Boot

**Frontend Frameworks:**
- `@angular/*` -> Angular
- `react` -> React
- `vue` -> Vue.js
- `svelte` -> Svelte
- `next` -> Next.js

### 1.3 Project Structure Analysis

- Monorepo detection (`apps/`, `packages/`, `libs/`)
- Test framework detection
- Build system detection
- Linting/formatting tools

### 1.4 Present to User

After detection, show:

```
=== Detected Tech Stack ===

Languages:
- Primary: [TypeScript / Python / etc.]
- Secondary: [JavaScript / etc.]

Frameworks:
- Backend: [NestJS / Express / Django / etc.]
- Frontend: [Angular / React / etc.]

Structure: [Monorepo / Single app]
Lines of Code: ~[estimate]

Is this correct? Provide any corrections or press Enter to continue.
```

Use `AskUserQuestion` to confirm or get corrections.

---

## Step 2: Run Refactoring Agents

Based on scope, spawn an Agent for each refactoring domain. Tell each spawned agent to read its prompt file at the path given in its entry below and follow it.

### Full Scan Agents (run sequentially)

#### Agent 1: Code Complexity (REF01)
- Focus: Cyclomatic complexity, cognitive complexity, nesting, length
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/complexity.md`
- Prompt: Include detected tech stack, check all complexity metrics

#### Agent 2: Duplication Detection (REF02)
- Focus: Clone blocks, similar patterns, DRY violations
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/duplication.md`
- Prompt: Find duplicate code and suggest consolidation

#### Agent 3: Design Patterns (REF03)
- Focus: Pattern opportunities, anti-patterns
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/patterns.md`
- Prompt: Identify where patterns would improve design

#### Agent 4: Code Smells (REF04)
- Focus: Martin Fowler's code smells catalog
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/code-smells.md`
- Prompt: Detect all classic code smells

#### Agent 5: Modernization (REF05)
- Focus: Legacy patterns, deprecated APIs, outdated syntax
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/modernization.md`
- Prompt: Find modernization opportunities specific to detected stack

#### Agent 6: Architecture Debt (REF06)
- Focus: Dependencies, coupling, layer violations
- Prompt file: `${CLAUDE_SKILL_DIR}/agents/architecture-debt.md`
- Prompt: Analyze architectural issues and debt

### Quick Scan Agents

Only run Agents 1 and 2 with high-priority filters:
- Complexity > 15 only
- Obvious clone blocks only
- Dead code detection

### Complexity-Only Scan

Only run Agent 1 (Code Complexity).

### Duplication-Only Scan

Only run Agent 2 (Duplication Detection).

### Patterns-Only Scan

Only run Agent 3 (Design Patterns).

### Modernize-Only Scan

Only run Agent 5 (Modernization).

### Debt-Only Scan

Only run Agent 6 (Architecture Debt).

### Extract-Focus Scan

Run Agents 1 and 4 with focus on:
- Long methods -> Extract Method
- Large classes -> Extract Class
- Feature Envy -> Move Method

---

## Step 3: Collect Findings

Each agent returns findings in this format:

```
FINDING: [REF-ID] Title
PRIORITY: Critical|High|Medium|Low
EFFORT: XS|S|M|L|XL
FILE: path/to/file.ts:lineNumber
DESCRIPTION: What the refactoring opportunity is
CODE:
```[language]
// Current code snippet
```
SUGGESTION: How to refactor
REFACTORED:
```[language]
// Suggested refactored code
```
IMPACT: Benefits of this refactoring
```

Aggregate all findings and:
1. Deduplicate similar findings
2. Sort by priority and effort (quick wins first)
3. Group by category (REF01-REF06)
4. Calculate overall refactoring score

### Refactoring Score Calculation

```
Score = 100 - (Critical * 15) - (High * 8) - (Medium * 3) - (Low * 1)
Minimum score: 0
```

| Score Range | Grade | Description |
|-------------|-------|-------------|
| 90-100 | A | Excellent - minimal refactoring needed |
| 75-89 | B | Good - some improvements possible |
| 60-74 | C | Fair - notable technical debt |
| 40-59 | D | Poor - significant refactoring needed |
| 0-39 | F | Critical - major refactoring required |

---

## Step 4: Generate Report

Create report at: `refactor-reports/YYYY-MM-DD-HHmm-scan.md`

Use the template from `${CLAUDE_SKILL_DIR}/templates/refactor-report.md`

Report structure:
1. **Executive Summary** - Score, grade, priority counts
2. **Quick Wins** - Low effort, high impact (do first)
3. **Major Refactors** - High effort, prioritized by impact
4. **Technical Debt Register** - Cataloged by category
5. **Prioritized Refactoring Plan** - Sprint-sized chunks
6. **Estimated Effort** - Time estimates
7. **Risk Assessment** - Refactoring risks
8. **Before/After Examples** - Code comparisons

---

## Step 5: Refactor Mode

After generating the report:

```
=== Refactoring Scan Complete ===

Report saved to: refactor-reports/YYYY-MM-DD-HHmm-scan.md

Refactoring Score: XX/100 (Grade: X)

Summary:
- Critical: X
- High: X
- Medium: X
- Low: X

Quick Wins Found: X (estimated: Xh total)

Would you like to review and apply Quick Wins?
```

If user confirms, for each Quick Win:

1. Show the finding details
2. Display current code with context
3. Show proposed refactored code
4. Explain the benefits
5. Ask for confirmation before applying
6. Apply refactoring using Edit tool
7. Run type-check/lint after refactoring
8. Move to next finding

---

## Refactoring Categories Reference

### Code Quality Agents

| ID | Name | Agent | Focus |
|----|------|-------|-------|
| REF01 | Code Complexity | complexity | Cyclomatic, cognitive, nesting, length |
| REF02 | Duplication | duplication | Clones, similar patterns, DRY |
| REF03 | Design Patterns | patterns | Pattern opportunities |
| REF04 | Code Smells | code-smells | Fowler's catalog |
| REF05 | Modernization | modernization | Legacy to modern |
| REF06 | Architecture Debt | architecture-debt | Dependencies, coupling |

### Priority Levels

| Priority | Description | Action |
|----------|-------------|--------|
| Critical | Blocking issues, major risk | Immediate attention |
| High | Significant impact | Current sprint |
| Medium | Notable improvement | Next sprint |
| Low | Nice to have | Backlog |

### Effort Estimates

| Effort | Time Range | Description |
|--------|------------|-------------|
| XS | < 15 min | Quick fix, single location |
| S | 15-60 min | Simple refactoring, few files |
| M | 1-4 hours | Moderate refactoring |
| L | 4-16 hours | Large refactoring, many files |
| XL | > 16 hours | Major refactoring, architecture changes |

---

## Customization Points

To adapt it, install it with the manual copy (a plugin install is overwritten on update) and modify:

1. **Tech stack detection** (Step 1) - Add patterns for your frameworks
2. **Complexity thresholds** - Adjust in complexity.md agent
3. **Duplication sensitivity** - Adjust minimum lines in duplication.md
4. **Report path** - Change `refactor-reports/` if needed
5. **Scoring weights** - Modify score calculation formula
