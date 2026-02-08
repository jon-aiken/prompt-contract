# Task Decomposition

_The Atomic Unit of Reasoning_

> **Definition:** The strategic breaking of a "Feature" into "Functions" to prevent cognitive overload.

---

## 1. The Problem: Context Drift

LLMs do not have infinite attention.
As a conversation grows longer:

1. **Recall Degrades:** The model "forgets" instructions from the start of the chat.
2. **Reasoning Dilutes:** The model tries to balance too many constraints at once.
3. **Hallucination Spikes:** The model invents details to fill the gaps in its memory.

If you ask for a "Full Chat App" in one prompt, you get a prototype.
If you ask for 50 small prompts, you get a production system.

---

## 2. The Solution: Atomic Prompts

We treat every prompt as a **Stateless Function Call**.
We do not rely on "chat history." We rely on **Fresh Context**.

**The Pattern:**

1. **The Master Plan:** Define the high-level architecture (The Map).
2. **The Atomic Task:** Pick _one_ small component.
3. **The Execution:** Create a _new_ chat session (or cleared context) for that task.
4. **The Integration:** Paste the result back into the codebase.

---

## 3. The Decomposition Hierarchy

| Level     | Example                          | Prompt Strategy                                   |
| --------- | -------------------------------- | ------------------------------------------------- |
| **Epic**  | "Build a User Auth System"       | **DO NOT PROMPT.** Break this down.               |
| **Story** | "Create the Login API Route"     | **Design Prompt:** "Define the interface/schema." |
| **Task**  | "Implement the validation logic" | **Code Prompt:** "Write this specific function."  |

---

## 4. The "Rule of 3"

> **If a prompt asks for more than 3 distinct logical steps, it is too big.**

**Bad Prompt (Too Big):**

> "Read the user table, creating a migration if it doesn't exist, then create a login route that hashes passwords, and finally write a frontend form to test it."

**Good Decomposition:**

1. **Task A:** "Generate the SQL migration for the User table." (Execute & Apply)
2. **Task B:** "Write the `hashPassword` utility function." (Execute & Save)
3. **Task C:** "Write the `POST /login` route using the `hashPassword` util."

---

## 5. The "Context Shedding" Technique

To maintain high intelligence, you must aggressively "shed" context.

- **Start of Task:** Load _only_ the relevant files (e.g., `User.ts`).
- **End of Task:** Copy the code to your IDE.
- **Next Task:** **CLEAR CONTEXT.** Start fresh. Do not let the history of Task A pollute the reasoning of Task B.

---

## 6. The Golden Rule

> **"A complex system that works is invariably found to have evolved from a simple system that worked."**
> — _Gall's Law_

**Do not build complex prompts. Chain simple ones.**
