# 4. Reasoning_Contract.md

> **Definition:** The step-by-step cognitive process the model must follow _before_ outputting.

## 1. The Purpose

**To prevent "Lazy Thinking."**
LLMs often guess the answer immediately (System 1 thinking). A Reasoning Contract forces them to show their work (System 2 thinking), which reduces logic errors.

## 2. The Clauses (Copy-Pasteable)

### A. The Chain of Thought

_How must you think?_

```markdown
# REASONING_STEPS

1. **Analyze:** List all imports in the file.
2. **Check:** Verify if the proposed change breaks any import.
3. **Plan:** Write pseudo-code for the change.
4. **Execute:** Write the actual code.
```

### B. The Self-Correction

_How do you verify yourself?_

```markdown
# REASONING_REVIEW

- Before outputting, ask: "Did I introduce any new dependencies?"
- If yes -> STOP and remove them.
```

---

## 3. Reasoning Techniques (System 2 Thinking)

To ensure the highest accuracy, we use specific reasoning protocols based on the task complexity:

- **Zero-Shot CoT:** For straightforward logic, include the phrase: _"Let's think about this step-by-step."_
- **Adversarial Self-Audit:** For security or critical code, include: _"Identify three ways this implementation could fail before writing the solution."_
- **Incremental Validation:** For large tasks, include: _"Stop after the planning phase and wait for confirmation."_

> **The Cognitive Rule:**
> "A model that reasons before it acts is 40% less likely to hallucinate. The Reasoning Contract is the safeguard of truth."

---

## 4. The Golden Rule

> "You cannot trust the output if you cannot see the thinking."
