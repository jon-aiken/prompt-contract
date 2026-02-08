# 3. Objective_Contract.md

> **Definition:** The specific task and the "Definition of Done."

## 1. The Purpose

**To prevent "Goal Drift."**
Models love to do _more_ than asked (e.g., explaining the code they just wrote). The Objective Contract defines the exact target and forbids "bonus" content.

## 2. The Clauses (Copy-Pasteable)

### A. The Definition of Done

_What exactly do I want?_

```markdown
# OBJECTIVE_TASK

1. Refactor `auth.ts` to use async/await.
2. Add error handling for 500 errors.
3. Return the full file content.
```

### B. The Anti-Goals (Crucial)

_What do I NOT want?_

```markdown
# OBJECTIVE_ANTI_GOALS

- Do NOT explain the refactor.
- Do NOT provide a summary.
- Do NOT add comments explaining "Why".
- Just the code.
```

## 3. The Golden Rule

> "If you don't define 'Done', the model will keep talking until it hallucinates."
