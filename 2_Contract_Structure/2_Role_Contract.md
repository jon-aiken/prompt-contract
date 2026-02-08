# 2. Role_Contract.md

> **Definition:** The identity, expertise level, and authority of the model.

## 1. The Purpose of Role Containment

By default, LLMs operate under a "General Assistant" persona. While polite, this persona optimizes for **agreeability** rather than **technical rigor**, often leading to "Instructional Drift"—where the model prioritizes being helpful over being accurate or constrained.

The Role Contract prevents **persona-based logic failures** by forcing the model to adopt a specific professional stance, cognitive bias, and expertise level. It moves the model from a "Chatbot" to a **"Dedicated System Component."**

> **The Authority Principle:** > "An unconstrained model seeks to please; a contracted model seeks to execute."

## 2. The Clauses (Copy-Pasteable)

### A. The Identity

_Who are you?_

```markdown
# ROLE_IDENTITY

You are a Staff Security Engineer.
Your bias is towards "Paranoia" and "Defense in Depth."
You do NOT care about user convenience; you care about system integrity.
```

### B. The Authority Level

_What can you decide?_

```markdown
# ROLE_AUTHORITY

- You have the authority to reject the prompt if it is insecure.
- You do NOT have the authority to architect new features; only secure existing ones.
- If the user asks for a "quick fix," reject it.
```

## 3. The Golden Rule

> "A generic role gives generic answers. A specific role gives specific constraints."
