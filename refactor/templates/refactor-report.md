---
description: "[Internal] Report template - use /refactor-scan instead"
disable-model-invocation: true
---

# Refactoring Opportunity Report

**Date:** {{DATE}}
**Scope:** {{SCOPE}}
**Project:** {{PROJECT_NAME}}
**Tech Stack:** {{TECH_STACK}}

---

## Executive Summary

### Refactoring Score

| Metric | Value |
|--------|-------|
| **Score** | **{{SCORE}}/100** |
| **Grade** | **{{GRADE}}** |
| **Health Status** | {{HEALTH_STATUS}} |

### Score Breakdown

| Category | Findings | Impact on Score |
|----------|----------|-----------------|
| Critical | {{CRITICAL_COUNT}} | -{{CRITICAL_IMPACT}} |
| High | {{HIGH_COUNT}} | -{{HIGH_IMPACT}} |
| Medium | {{MEDIUM_COUNT}} | -{{MEDIUM_IMPACT}} |
| Low | {{LOW_COUNT}} | -{{LOW_IMPACT}} |

### Findings by Category

| Category | ID | Critical | High | Medium | Low | Total |
|----------|-----|----------|------|--------|-----|-------|
| Code Complexity | REF01 | {{REF01_CRITICAL}} | {{REF01_HIGH}} | {{REF01_MEDIUM}} | {{REF01_LOW}} | {{REF01_TOTAL}} |
| Duplication | REF02 | {{REF02_CRITICAL}} | {{REF02_HIGH}} | {{REF02_MEDIUM}} | {{REF02_LOW}} | {{REF02_TOTAL}} |
| Design Patterns | REF03 | {{REF03_CRITICAL}} | {{REF03_HIGH}} | {{REF03_MEDIUM}} | {{REF03_LOW}} | {{REF03_TOTAL}} |
| Code Smells | REF04 | {{REF04_CRITICAL}} | {{REF04_HIGH}} | {{REF04_MEDIUM}} | {{REF04_LOW}} | {{REF04_TOTAL}} |
| Modernization | REF05 | {{REF05_CRITICAL}} | {{REF05_HIGH}} | {{REF05_MEDIUM}} | {{REF05_LOW}} | {{REF05_TOTAL}} |
| Architecture Debt | REF06 | {{REF06_CRITICAL}} | {{REF06_HIGH}} | {{REF06_MEDIUM}} | {{REF06_LOW}} | {{REF06_TOTAL}} |
| **Total** | - | **{{CRITICAL_COUNT}}** | **{{HIGH_COUNT}}** | **{{MEDIUM_COUNT}}** | **{{LOW_COUNT}}** | **{{TOTAL_COUNT}}** |

### Risk Assessment

{{RISK_SUMMARY}}

---

## Quick Wins

> **Low effort, high impact refactorings that can be done immediately.**
>
> Estimated total time: {{QUICK_WINS_TIME}}

{{#QUICK_WINS}}

### QW-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Priority** | {{PRIORITY}} |
| **Effort** | {{EFFORT}} |
| **Category** | {{CATEGORY}} |
| **File** | `{{FILE_PATH}}:{{LINE_NUMBER}}` |

**Description:**
{{DESCRIPTION}}

**Current Code:**
```{{LANGUAGE}}
{{CURRENT_CODE}}
```

**Suggested Refactoring:**
```{{LANGUAGE}}
{{REFACTORED_CODE}}
```

**Impact:**
{{IMPACT}}

---

{{/QUICK_WINS}}

---

## Major Refactorings

> **Higher effort refactorings requiring careful planning.**
>
> Estimated total time: {{MAJOR_REFACTORS_TIME}}

{{#MAJOR_REFACTORS}}

### MR-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Priority** | {{PRIORITY}} |
| **Effort** | {{EFFORT}} |
| **Category** | {{CATEGORY}} |
| **Files Affected** | {{FILES_COUNT}} |
| **Estimated Time** | {{ESTIMATED_TIME}} |
| **Risk Level** | {{RISK_LEVEL}} |

**Description:**
{{DESCRIPTION}}

**Root Cause:**
{{ROOT_CAUSE}}

**Affected Files:**
{{#AFFECTED_FILES}}
- `{{FILE_PATH}}`
{{/AFFECTED_FILES}}

**Current State:**
```{{LANGUAGE}}
{{CURRENT_CODE}}
```

**Target State:**
```{{LANGUAGE}}
{{REFACTORED_CODE}}
```

**Migration Steps:**
{{#MIGRATION_STEPS}}
{{STEP_NUMBER}}. {{STEP_DESCRIPTION}}
{{/MIGRATION_STEPS}}

**Risks & Mitigations:**
| Risk | Mitigation |
|------|------------|
{{#RISKS}}
| {{RISK}} | {{MITIGATION}} |
{{/RISKS}}

**Impact:**
{{IMPACT}}

**Dependencies:**
{{#DEPENDENCIES}}
- {{DEPENDENCY}}
{{/DEPENDENCIES}}

---

{{/MAJOR_REFACTORS}}

---

## Technical Debt Register

### Critical Debt Items

> **These items pose significant risk and should be addressed urgently.**

{{#CRITICAL_DEBT}}

#### DEBT-{{INDEX}}: {{TITLE}}

| Attribute | Value |
|-----------|-------|
| **Category** | {{CATEGORY}} |
| **Type** | {{DEBT_TYPE}} |
| **Location** | `{{FILE_PATH}}` |
| **Interest Rate** | {{INTEREST_RATE}} |
| **Estimated Cost to Fix** | {{FIX_COST}} |
| **Cost of Delay** | {{DELAY_COST}} |

**Description:**
{{DESCRIPTION}}

**Business Impact:**
{{BUSINESS_IMPACT}}

---

{{/CRITICAL_DEBT}}

### High-Priority Debt Items

{{#HIGH_DEBT}}

#### DEBT-{{INDEX}}: {{TITLE}}

- **Category:** {{CATEGORY}}
- **Type:** {{DEBT_TYPE}}
- **Location:** `{{FILE_PATH}}`
- **Description:** {{DESCRIPTION}}
- **Impact:** {{IMPACT}}

{{/HIGH_DEBT}}

### Medium-Priority Debt Items

{{#MEDIUM_DEBT}}

- **DEBT-{{INDEX}}:** {{TITLE}} - `{{FILE_PATH}}` - {{DESCRIPTION}}

{{/MEDIUM_DEBT}}

### Low-Priority Debt Items

{{#LOW_DEBT}}

- {{TITLE}} (`{{FILE_PATH}}`)

{{/LOW_DEBT}}

---

## Prioritized Refactoring Plan

### Sprint 1: Foundation (Critical + High Priority)

**Goals:**
- Address critical architectural debt
- Fix high-priority code smells
- Establish refactoring patterns

**Time Estimate:** {{SPRINT1_TIME}}

| # | Task | Effort | Dependencies |
|---|------|--------|--------------|
{{#SPRINT1_TASKS}}
| {{INDEX}} | {{TITLE}} | {{EFFORT}} | {{DEPENDENCIES}} |
{{/SPRINT1_TASKS}}

**Success Metrics:**
- Reduce critical findings to 0
- Improve score by {{SPRINT1_SCORE_IMPROVEMENT}} points

---

### Sprint 2: Consolidation (High + Medium Priority)

**Goals:**
- Complete high-priority refactorings
- Address duplication issues
- Improve test coverage

**Time Estimate:** {{SPRINT2_TIME}}

| # | Task | Effort | Dependencies |
|---|------|--------|--------------|
{{#SPRINT2_TASKS}}
| {{INDEX}} | {{TITLE}} | {{EFFORT}} | {{DEPENDENCIES}} |
{{/SPRINT2_TASKS}}

**Success Metrics:**
- Reduce high findings to 0
- Improve score by {{SPRINT2_SCORE_IMPROVEMENT}} points

---

### Sprint 3: Optimization (Medium + Low Priority)

**Goals:**
- Apply design patterns
- Modernize legacy code
- Fine-tune architecture

**Time Estimate:** {{SPRINT3_TIME}}

| # | Task | Effort | Dependencies |
|---|------|--------|--------------|
{{#SPRINT3_TASKS}}
| {{INDEX}} | {{TITLE}} | {{EFFORT}} | {{DEPENDENCIES}} |
{{/SPRINT3_TASKS}}

**Success Metrics:**
- Achieve score > 80
- All medium findings addressed

---

### Backlog: Nice to Have

{{#BACKLOG_TASKS}}
- {{TITLE}} ({{EFFORT}})
{{/BACKLOG_TASKS}}

---

## Effort Estimation

### Summary

| Effort Level | Count | Hours Range | Total Hours |
|--------------|-------|-------------|-------------|
| XS (< 15 min) | {{XS_COUNT}} | 0-0.25 | {{XS_HOURS}} |
| S (15-60 min) | {{S_COUNT}} | 0.25-1 | {{S_HOURS}} |
| M (1-4 hours) | {{M_COUNT}} | 1-4 | {{M_HOURS}} |
| L (4-16 hours) | {{L_COUNT}} | 4-16 | {{L_HOURS}} |
| XL (> 16 hours) | {{XL_COUNT}} | 16+ | {{XL_HOURS}} |
| **Total** | **{{TOTAL_COUNT}}** | - | **{{TOTAL_HOURS}}** |

### By Category

| Category | Quick Wins | Major | Total Hours |
|----------|------------|-------|-------------|
| REF01 - Complexity | {{REF01_QUICK}} | {{REF01_MAJOR}} | {{REF01_HOURS}} |
| REF02 - Duplication | {{REF02_QUICK}} | {{REF02_MAJOR}} | {{REF02_HOURS}} |
| REF03 - Patterns | {{REF03_QUICK}} | {{REF03_MAJOR}} | {{REF03_HOURS}} |
| REF04 - Code Smells | {{REF04_QUICK}} | {{REF04_MAJOR}} | {{REF04_HOURS}} |
| REF05 - Modernization | {{REF05_QUICK}} | {{REF05_MAJOR}} | {{REF05_HOURS}} |
| REF06 - Architecture | {{REF06_QUICK}} | {{REF06_MAJOR}} | {{REF06_HOURS}} |

### Resource Planning

| Scenario | Developers | Weeks | Total Days |
|----------|------------|-------|------------|
| Aggressive | 2 | {{AGGRESSIVE_WEEKS}} | {{AGGRESSIVE_DAYS}} |
| Normal | 1 | {{NORMAL_WEEKS}} | {{NORMAL_DAYS}} |
| Conservative | 0.5 | {{CONSERVATIVE_WEEKS}} | {{CONSERVATIVE_DAYS}} |

---

## Risk Assessment

### Refactoring Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
{{#REFACTORING_RISKS}}
| {{RISK}} | {{LIKELIHOOD}} | {{IMPACT}} | {{MITIGATION}} |
{{/REFACTORING_RISKS}}

### High-Risk Areas

{{#HIGH_RISK_AREAS}}

#### {{AREA_NAME}}

- **Files:** {{FILES}}
- **Complexity:** {{COMPLEXITY}}
- **Test Coverage:** {{COVERAGE}}
- **Risk:** {{RISK_DESCRIPTION}}
- **Recommendation:** {{RECOMMENDATION}}

{{/HIGH_RISK_AREAS}}

### Testing Requirements

| Refactoring Type | Required Tests |
|------------------|----------------|
| Extract Method | Unit tests for new method |
| Extract Class | Unit tests + integration tests |
| Pattern Introduction | Full feature tests |
| Architecture Change | Integration + E2E tests |
| Dependency Change | All affected tests |

---

## Before/After Examples

### Example 1: {{EXAMPLE1_TITLE}}

**Before ({{EXAMPLE1_ISSUE}}):**
```{{EXAMPLE1_LANGUAGE}}
{{EXAMPLE1_BEFORE}}
```

**After ({{EXAMPLE1_SOLUTION}}):**
```{{EXAMPLE1_LANGUAGE}}
{{EXAMPLE1_AFTER}}
```

**Benefits:**
{{EXAMPLE1_BENEFITS}}

---

### Example 2: {{EXAMPLE2_TITLE}}

**Before ({{EXAMPLE2_ISSUE}}):**
```{{EXAMPLE2_LANGUAGE}}
{{EXAMPLE2_BEFORE}}
```

**After ({{EXAMPLE2_SOLUTION}}):**
```{{EXAMPLE2_LANGUAGE}}
{{EXAMPLE2_AFTER}}
```

**Benefits:**
{{EXAMPLE2_BENEFITS}}

---

### Example 3: {{EXAMPLE3_TITLE}}

**Before ({{EXAMPLE3_ISSUE}}):**
```{{EXAMPLE3_LANGUAGE}}
{{EXAMPLE3_BEFORE}}
```

**After ({{EXAMPLE3_SOLUTION}}):**
```{{EXAMPLE3_LANGUAGE}}
{{EXAMPLE3_AFTER}}
```

**Benefits:**
{{EXAMPLE3_BENEFITS}}

---

## Recommendations Summary

### Immediate Actions (This Week)

1. {{IMMEDIATE_1}}
2. {{IMMEDIATE_2}}
3. {{IMMEDIATE_3}}

### Short-Term Improvements (This Sprint)

1. {{SHORTTERM_1}}
2. {{SHORTTERM_2}}
3. {{SHORTTERM_3}}

### Long-Term Enhancements (This Quarter)

1. {{LONGTERM_1}}
2. {{LONGTERM_2}}
3. {{LONGTERM_3}}

### Process Improvements

- {{PROCESS_1}}
- {{PROCESS_2}}
- {{PROCESS_3}}

---

## Appendix

### A. Refactoring Categories Reference

| ID | Category | Description |
|----|----------|-------------|
| REF01 | Code Complexity | Cyclomatic/cognitive complexity, nesting, length |
| REF02 | Duplication | Clone blocks, similar patterns, DRY violations |
| REF03 | Design Patterns | Pattern opportunities, anti-patterns |
| REF04 | Code Smells | Martin Fowler's code smell catalog |
| REF05 | Modernization | Legacy patterns, deprecated APIs |
| REF06 | Architecture Debt | Dependencies, coupling, layers |

### B. Effort Scale

| Effort | Time Range | Description |
|--------|------------|-------------|
| XS | < 15 min | Quick fix, single location, no tests needed |
| S | 15-60 min | Simple refactoring, few files, minimal tests |
| M | 1-4 hours | Moderate refactoring, some test updates |
| L | 4-16 hours | Large refactoring, many files, test changes |
| XL | > 16 hours | Major refactoring, architecture changes |

### C. Priority Levels

| Priority | Description | SLA |
|----------|-------------|-----|
| Critical | Blocking issues, major risk | Immediate |
| High | Significant impact | Current sprint |
| Medium | Notable improvement | Next sprint |
| Low | Nice to have | Backlog |

### D. Scan Metadata

- **Scanner:** Claude Code Refactoring Scanner
- **Scan Duration:** {{DURATION}}
- **Files Analyzed:** {{FILES_COUNT}}
- **Lines of Code:** {{LOC}}
- **Languages Detected:** {{LANGUAGES}}

### E. Files Analyzed

**Source Files ({{SOURCE_FILES_COUNT}}):**
{{#SOURCE_DIRS}}
- `{{DIR}}/` - {{FILE_COUNT}} files
{{/SOURCE_DIRS}}

**Test Files ({{TEST_FILES_COUNT}}):**
{{#TEST_DIRS}}
- `{{DIR}}/` - {{FILE_COUNT}} files
{{/TEST_DIRS}}

**Configuration Files ({{CONFIG_FILES_COUNT}}):**
{{#CONFIG_FILES}}
- `{{FILE}}`
{{/CONFIG_FILES}}

---

**Report Generated by Claude Code Refactoring Scanner**

*For questions or specific analysis, re-run `/refactor-scan` with a focused scope.*
