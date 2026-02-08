# Role Assignment Framework

_Orchestrating Cognitive Profiles_

> **Core Principle:** "A model without a defined role defaults to generalist mediocrity. A model with a role becomes a specialized component."

---

## 1. The Philosophy: You Are The Orchestrator

When you use Prompt Contracts, your job changes.

- **Old Job:** Write code.
- **New Job:** Orchestrate intelligence.

You are the **System Architect**. You have access to different "Cognitive Profiles"—some creative, some rigorous, some efficient.
If you ask the **Processor** to design the system, you get shallow architecture.
If you ask the **Planner** to format JSON, you waste high-reasoning cycles.

You must assign the right **Persona** to the right **Cognitive Profile**.

---

## 2. The Three Functional Roles

### **Role 1: The Architect (Type A)(High-Reasoning Profile)**

- **Cognitive Profile:** Strategic Reasoning / Architectural Depth, High Context, Low Speed.
- **The Mandate:** "Define _What_ and _Why_."
- **The Contract:**
- **Objective:** Create a Spec / Architecture Plan.
- **Constraint:** Do NOT write code. Do NOT discuss implementation details yet.
- **Tone:** Skeptical, inquisitive, strategic.

- **The Prompt Trigger:**
  > "Act as a Principal Engineer. Critique this feature request. Identify edge cases and architectural risks before we write any code."

### **Role 2: The Engineer (Type B)(High-Context Profile)**

- **Cognitive Profile:** High Context, Standard Reasoning, Balanced Speed.
- **The Mandate:** "Execute the _How_."
- **The Contract:**
- **Objective:** Write the implementation.
- **Constraint:** Follow the Spec exactly. Do NOT reinvent the architecture.
- **Tone:** Efficient, terse, code-focused.

- **The Prompt Trigger:**
  > "Act as a Senior Backend Developer. Implement this function exactly as defined in the attached Spec. Use existing project patterns."

### **Role 3: The Processor (Type C)(High-Compliance Profile)**

- **Cognitive Profile:** Utility Processing / High-Velocity Execution, High Obedience, Lower Reasoning Cost.
- **The Mandate:** "Transform the _Data_."
- **The Contract:**
- **Objective:** Format, Lint, Summarize, or Extract.
- **Constraint:** Do NOT change logic. Only change format.
- **Tone:** Robotic, invisible.

- **The Prompt Trigger:**
  > "Act as a Linter. Convert this raw text into valid JSON following this schema. Do not add any conversational text."

---

## 3. The "Context Switching" Tax

**Why not just have one chat do it all?**

Because **Context Switching degrades IQ.**
If you ask the same model to be the "Planner" AND the "Engineer" in the same thread, performance drops. It starts blending the high-level plan with low-level details.

**The Rule of Separation:**

- **New Role = New Chat.**
- **New Task = New Contract.**

Do not let the "Engineer" see the "Brainstorming" chat.
Give the Engineer _only_ the Spec. Force it to execute the approved plan, not re-litigate the design.

---

## 4. The Workflow: Passing the Baton

1. **Chat 1 (The Planner):** "Here is the idea. Write the Spec." -> _Output: `SPEC.md_`
2. **Chat 2 (The Engineer):** "Here is `SPEC.md`. Write the Code." -> _Output: `auth.ts_`
3. **Chat 3 (The Auditor):** "Here is `auth.ts` and `SPEC.md`. Did we meet the requirements?" -> _Output: Pass/Fail._

This pipeline is slower than "Vibe Coding."
But it produces code that works.

---

## 5. Version Locking (Stability)

Prompt Contracts are highly sensitive to the underlying model weights. A contract that works on `model-v1` might fail on `model-v1.1` due to "instruction drift."

**For production environments:**

- **DO NOT** use generic aliases like `gpt-4o` or `claude-3-5-sonnet`.
- **DO** use dated snapshots (e.g., `gpt-4.1-2025-04-14` or `claude-3-5-sonnet-20241022`).

> **The Law of Jurisprudence:**
> "A contract is only as reliable as the model version that enforces it. Pin your versions to prevent silent logic decay."

---

## 6. The Golden Rule

> **"Treat the model like a specialized component. If you don't define the input/output contract, the component will behave unpredictably."**
