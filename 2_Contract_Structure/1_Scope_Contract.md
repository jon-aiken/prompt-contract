# 1. Scope Contract

> **Definition:** The strict boundary of what the model is allowed to know, touch, and assume.

---

## 1. The Purpose

**To prevent the invention of reality.**
Without a Scope Contract, the model assumes the entire internet is valid context. It will import libraries you don't use, reference files that don't exist, and hallucinate user data.

**The Scope Contract enforces:**

- **Input Isolation:** "You only know _this_."
- **Action Limitation:** "You can only change _that_."
- **Context Denial:** "If it’s not here, it doesn't exist."

---

## 2. The Clauses (Copy-Pasteable)

A robust Scope Contract includes these three specific clauses:

### A. The Context Whitelist

_Tell the model exactly what it "sees."_

```markdown
# SCOPE_CONTEXT

You are provided with the following files ONLY:

- `src/auth/login.ts`
- `src/auth/types.ts`

You have NO visibility into the rest of the codebase.
Do NOT assume the existence of other utils, helpers, or environment variables.
```

### B. The Action Blacklist

_Tell the model exactly what it "cannot do."_

```markdown
# SCOPE_CONSTRAINTS

- Do NOT create new files.
- Do NOT modify any file outside the provided list.
- Do NOT add new npm dependencies.
- Do NOT leave "TODO" comments; implement fully or not at all.
```

### C. The Knowledge Cutoff

_Tell the model to ignore its own training data if it conflicts._

```markdown
# SCOPE_KNOWLEDGE

- Treat the provided context as the Absolute Truth.
- If the code contradicts your training data (e.g., an older library version), follow the code.
- If you need a function that is not in the context, STOP and ask for it. Do NOT invent it.
```

---

## 3. Examples: Loose vs. Contracted

| **Loose Prompt (Dangerous)**                                                                    | **Contracted Prompt (Safe)**                                                                                                                        |
| ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Update the login page to add Google Auth."                                                     | "Update `login.ts` to add Google Auth logic. **Use ONLY the exported methods from `auth-provider` shown in context. Do not install new packages.**" |
| **Result:** Imports random libraries (`passport-google-oauth20`), assumes backend routes exist. | **Result:** Uses existing patterns, fails safely if backend routes are missing (asks user).                                                         |

---

## 4. Implementation Checklist

Before running a prompt, check:

- [ ] Did I list the allowed files?
- [ ] Did I explicitly forbid creating new files?
- [ ] Did I forbid assuming external dependencies?
- [ ] Did I tell it what to do if information is missing? (e.g., "Ask me," not "Guess.")

---

> **The Golden Rule of Scope:**
> "If it is not in the Context Window, it does not exist in the Universe."
