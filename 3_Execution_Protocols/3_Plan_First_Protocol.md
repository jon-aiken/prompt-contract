# Plan-First Protocol

> **Core Principle:** "If the plan is wrong, the code is useless."

## 1. The Problem: Premature Execution

LLMs are eager to please. When you ask for code, they start typing immediately.

- They write imports before checking if the library exists.
- They write function signatures before knowing the return type.
- They write logic before handling edge cases.

This results in **"Backtracking Code"**—code that changes direction halfway through, leading to bugs and spaghetti logic.

## 2. The Solution: The Two-Step Output

We force the model to output a **Thinking Block** before the **Code Block**.
This makes the "hidden state" visible.

### The Prompt Pattern

```markdown
# INSTRUCTIONS

1. **PHASE 1: PLAN**
   - Restate the requirements to ensure understanding.
   - List the files you will modify.
   - Describe the logic changes in pseudo-code.
   - STOP and wait for approval (optional) or proceed if confident.

2. **PHASE 2: EXECUTE**
   - Write the actual code based _only_ on the plan above.
```

## 3. The "Thinking Block" Structure

A robust plan must answer three questions:

1. **Context:** "What do I know?" (Files, variables, state).
2. **Strategy:** "How will I solve this?" (Algorithm, pattern).
3. **Risk:** "What could go wrong?" (Breaking changes, missing deps).

**Example Output:**

```markdown
## PLAN

- **Goal:** Add rate limiting to the login route.
- **Files:** `src/server.ts`, `src/middleware/rateLimit.ts`.
- **Strategy:** Use `express-rate-limit`. Import in server, apply globally.
- **Risk:** Might block valid users behind a proxy.
- **Mitigation:** Enable `trust proxy` setting.

## CODE

(The actual implementation follows...)
```

## 4. Why Plan-First Wins

| Feature           | Direct Execution          | Plan-First Execution     |
| ----------------- | ------------------------- | ------------------------ |
| **Logic Errors**  | Hidden until runtime.     | Visible in the plan.     |
| **Hallucination** | High (inventing imports). | Low (checked in plan).   |
| **Review**        | Hard (must read code).    | Easy (read the bullets). |

## 5. The Golden Rule

> **"You cannot debug code that doesn't exist yet. But you can debug a plan."**
