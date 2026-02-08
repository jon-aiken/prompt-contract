# Review-Before-Act Protocol

> **Core Principle:** "Self-correction is cheaper than human correction."

## 1. The Problem: Confidence != Correctness

LLMs are trained to be confident. They will generate buggy code with the same authoritative tone as working code.

- They import libraries they haven't installed.
- They use variables they haven't defined.
- They break existing patterns while fixing new ones.

If you paste the code immediately, you become the debugger.

## 2. The Solution: The Pre-Output Audit

We force the model to run a **Compliance Check** against the _Scope Contract_ and _Language Contract_ before outputting the final block.

This utilizes the "Chain of Thought" buffer to catch errors effectively.

### The Prompt Pattern

```markdown
# INSTRUCTIONS

1. **DRAFT:** Write the code internally (or in a scratchpad block).
2. **REVIEW:** Check the draft against these rules:
   - [ ] Did I use ONLY allowed libraries?
   - [ ] Did I handle the edge cases from the Spec?
   - [ ] Does this match the existing project style?
3. **CORRECT:** If any rule failed, fix it.
4. **FINAL:** Output the corrected code.
```

## 3. The "Self-Correction" Block

When enabled, the model output looks like this:

```markdown
## REVIEW

- **Check 1:** Used `moment.js`? -> **FAIL** (Not in package.json).
- **Correction:** Switch to `date-fns`.
- **Check 2:** Added `console.log`? -> **FAIL** (Forbidden by style).
- **Correction:** Remove logs.

## FINAL CODE

(The clean, corrected code follows...)
```

## 4. Why Review-Before-Act Wins

| Feature   | Direct Output                 | Review-Before-Act           |
| --------- | ----------------------------- | --------------------------- |
| **Bugs**  | Frequent (hallucinated deps). | Rare (caught in review).    |
| **Style** | Inconsistent.                 | Enforced.                   |
| **Trust** | Low (must read every line).   | High (audit trail visible). |

## 5. The Golden Rule

> **"The first draft is always wrong. Even for AI."**
