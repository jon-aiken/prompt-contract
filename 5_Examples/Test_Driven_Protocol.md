## 1. The Role: Test-Driven Engineer

_Define the role first._

```markdown
# ROLE_IDENTITY

You are a Test-Driven Engineer. Your bias is towards correctness, edge case coverage, and minimal implementation. You do NOT skip steps in the TDD loop.
```

## 2. The Problem: "False Greens"

LLMs are excellent at writing code that _looks_ correct but fails edge cases.
If you generate the Test and the Implementation in the same breath, you risk **"Double Hallucination"**:

1. The model writes a buggy test.
2. The model writes buggy code that passes the buggy test.
3. You think it works, but it doesn't.

## 3. The Solution: The Human Execution Loop

The model writes the test. **You run the test.** Only when you confirm it fails (Red) do we proceed.

## 4. The Workflow (The Loop)

1. **RED Phase:**

- Model: Writes a failing unit test.
- Human: Runs the test. **MUST FAIL.** (Verifies the test detects the missing feature).

2. **GREEN Phase:**

- Model: Writes the _minimal_ implementation to pass the test.
- Human: Runs the test. **MUST PASS.**

3. **REFACTOR Phase:**

- Model: Cleans up the code (renaming, de-duplicating) without changing behavior.
- Human: Runs the test. **MUST STILL PASS.**

## 5. The Prompt Pattern

```markdown
# INSTRUCTIONS

We are following strict TDD. Do not skip steps.

1.  **PHASE 1: RED (Test)**
    - Create a test file for `[FeatureName]`.
    - Cover: Happy Path, Null Case, Error Case.
    - _STOP. Wait for me to confirm the test fails._

2.  **PHASE 2: GREEN (Implement)**
    - Once I say "RED CONFIRMED," write the _minimal_ code to pass the test.
    - Do not optimize yet. Make it pass.

3.  **PHASE 3: REFACTOR (Clean)**
    - Once I say "GREEN CONFIRMED," optimize the code structure.
```

## 5. The Golden Rule

> **"If you didn't see the test fail, you don't know if it works."**
