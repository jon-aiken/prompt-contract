# Spec-Driven Development (SDD)

> **Core Principle:** "If you cannot define the logic in clear Natural Language, the model cannot define it in Code."

## 1. The Problem: The "Vibe Coding" Loop

Most developers use LLMs like this:

1. **Prompt:** "Make a login page."
2. **Output:** Generates generic code.
3. **Correction:** "No, use NextAuth."
4. **Correction:** "Wait, add a loading state."
5. **Result:** Spaghetti code with mismatched patterns.

This is **"Vibe Coding"**—iterating on code to find the requirements. It is slow, expensive, and error-prone.

## 2. The Solution: The SDD Workflow

Spec-Driven Development reverses the loop. We use the LLM to write the **Specification** first. We do not generate a single line of code until the Spec is approved.

### Phase 1: The Spec Generation

**Prompt:**

> "I need a login page. Ask me 5 questions to clarify the requirements before generating a Spec."

**Output (The Contract):**
A markdown file defining:

- [ ] User Stories
- [ ] Edge Cases (Wrong password, network error)
- [ ] Tech Stack Constraints (NextAuth v5, Tailwind)
- [ ] Data Model Changes

### Phase 2: The Approval

**User:** "The spec looks good, but remove the 'Forgot Password' flow for now."
**Model:** Updates Spec.

### Phase 3: The Execution

**Prompt:**

> "Implement the 'Login Functionality' exactly as defined in Section 2 of the Spec. Do not deviate."

## 3. Why SDD Wins

| Feature           | Vibe Coding               | Spec-Driven Development       |
| ----------------- | ------------------------- | ----------------------------- |
| **Context**       | Fragmented (Chat history) | Unified (The Spec file)       |
| **Changes**       | Costly (Rewriting code)   | Cheap (Rewriting text)        |
| **Review**        | Reviewing Code (Hard)     | Reviewing Requirements (Easy) |
| **Hallucination** | High (Guessing intent)    | Zero (Intent is defined)      |

## 4. The Golden Rule

> **"Code is the easy part. Deciding what to code is the hard part. Use the AI to solve the hard part first."**
