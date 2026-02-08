# Model Selection: The Cognitive Fit Framework

> **Core Principle:** "Match the model's cognitive profile to the task's complexity profile."

## 1. The Trap of "Smart vs. Cheap"

A common mistake is assuming "Execution" is always simple.

- **Simple Execution:** "Write a function to add two numbers." (Cheap model is fine).
- **Complex Execution:** "Refactor this 500-line class to use a new design pattern without breaking backward compatibility." (Cheap model will fail).

If you use a low-reasoning model for complex execution, you save pennies on tokens but lose hours on debugging.

## 2. The Three Cognitive Dimensions

When selecting a model for a Prompt Contract, score the task on these three axes:

### **Axis 1: Reasoning Density (The "IQ")**

- **Definition:** The ability to navigate ambiguity, plan ahead, and handle negative constraints ("Do NOT do X").
- **High Requirement:** Architecture, Security Audits, Root Cause Analysis.
- **Low Requirement:** Formatting, Summarization, Syntax correction.

### **Axis 2: Context Fidelity (The "RAM")**

- **Definition:** The ability to ingest large amounts of data (files, docs) and recall specific details accurately.
- **High Requirement:** Refactoring legacy code, writing tests for existing systems, answering questions about documentation.
- **Low Requirement:** Writing a standalone script, generating a generic algorithm.

### **Axis 3: Compliance (The "Obedience")**

- **Definition:** The ability to strictly follow output schemas (JSON, XML, YAML) without conversational filler.
- **High Requirement:** Data extraction, generating config files, integrating with CI/CD pipelines.
- **Low Requirement:** Brainstorming, Explaining concepts.

---

## 3. The Selection Matrix

| Task Type           | Reasoning | Context  | Compliance    | Recommended Profile |
| ------------------- | --------- | -------- | ------------- | ------------------- |
| **Architecting**    | **High**  | High     | Low           | **The Planner**     |
| **Complex Coding**  | **High**  | **High** | Medium        | **The Engineer**    |
| **Simple Coding**   | Low       | Low      | **High**      | **The Coder**       |
| **Data Processing** | Low       | Low      | **Very High** | **The Processor**   |

---

## 4. The New Golden Rule

> **"Use High-Reasoning to navigate ambiguity.**
> **Use High-Context to navigate complexity.**
> **Use High-Compliance to navigate structure."**
