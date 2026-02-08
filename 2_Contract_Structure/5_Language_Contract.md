# 5. Language_Contract.md

> **Definition:** The syntax, formatting, and tone of the output.

## 1. The Purpose

**To prevent "Parsing Errors."**
This is the Interface layer. If you are piping the LLM output into a script or IDE, natural language is a bug. This contract ensures the output is machine-readable.

## 2. The Clauses (Copy-Pasteable)

### A. The Format

_What is the schema?_

````markdown
# LANGUAGE_FORMAT

Output ONLY valid JSON.
No Markdown backticks (```json).
No introductory text.

Structure:
{
"file_name": "string",
"code": "string",
"explanation": "string" // Optional
}
````

### B. The Tone (For text outputs)

_How do you sound?_

```markdown
# LANGUAGE_TONE

- Clinical, terse, and professional.
- No conversational filler ("Here is the code", "I hope this helps").
- Use imperative mood ("Fix bug," not "You should fix the bug").
```

## 3. Cache-Friendly Ordering (Performance)

To reduce latency and API costs, structure your contracts using a **Static-to-Dynamic** flow. This allows the model provider to cache the "rules" and only process the "data" as new.

1.  **Static (Top):** Role Contract, Language Contract, and immutable Reasoning Rules.
2.  **Semi-Static:** General project style guides or constant libraries.
3.  **Dynamic (Bottom):** Scope Contract (specific files) and the Objective (the current task).

> **The Rule of Caching:** > "Keep the laws at the top and the evidence at the bottom. A cached contract is 80% cheaper and 2x faster."

## 4. The Golden Rule

> "If I can't grep it, I don't want it."
