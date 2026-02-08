# Prompt Contracts Across the SDLC

## Purpose

Prompt Contracts are not universal reasoning constraints. They are **phase-bound intelligence governance frameworks** applied across the Software Development Life Cycle (SDLC).

Their role is to calibrate how much freedom or restriction an AI system operates under, depending on the nature of the engineering task. Just as software delivery moves from exploration → precision, AI reasoning must transition from expansive → bounded.

> **Core Principle:** Intelligence must be governed relative to delivery phase risk. The cost of hallucination rises as we move closer to production.

---

## 1. Why Phase-Bound Contracts Matter

One-size-fits-all prompting fails because different engineering phases have opposing goals:

- **Over-restriction in Design** kills creativity and option discovery.
- **Under-restriction in Build** increases hallucination risk and introduces "vibe coding" errors.
- **Loose Constraints in Review** allow the model to invent context that doesn't exist in the diff.

To solve this, we treat the Prompt Contract as a dynamic aperture that tightens as we move right on the SDLC board.

---

## 2. The SDLC Intelligence Matrix

This matrix aligns **Cognitive Archetypes** with the specific **Logic Postures** required at each stage of development.

| SDLC Phase         | Logic Posture   | Reasoning Mode | Contract Strictness | Recommended Archetype                                                       |
| :----------------- | :-------------- | :------------- | :------------------ | :-------------------------------------------------------------------------- |
| **Discovery**      | **Generative**  | Exploratory    | Low                 | [The Architect (Type A)](../4_Model_Mapping/2_Role_Assignment_Framework.md) |
| **Design/Spec**    | **Deductive**   | Architectural  | High                | [The Architect (Type A)](../4_Model_Mapping/2_Role_Assignment_Framework.md) |
| **Implementation** | **Literal**     | Deterministic  | High                | [The Engineer (Type B)](../4_Model_Mapping/2_Role_Assignment_Framework.md)  |
| **Review / Audit** | **Adversarial** | Forensic       | Very High           | [The Auditor (Type A)](../4_Model_Mapping/2_Role_Assignment_Framework.md)   |
| **Debugging**      | **Diagnostic**  | Deductive      | **High**            | [The Engineer (Type B)](../4_Model_Mapping/2_Role_Assignment_Framework.md)  |
| **Maintenance**    | **Summarized**  | Transformative | **Medium**          | [The Processor (Type C)](../4_Model_Mapping/2_Role_Assignment_Framework.md) |

> **The Golden Rule of SDLC AI:** > "As code moves closer to production, the Contract must move closer to zero-ambiguity."

---

## 3. Phase Interpretation

### 3.1 Discovery / Ideation

- **Objective:** Explore possibilities, approaches, and innovation space.
- **Contract Posture:** **Sandbox Intelligence.**
- **Allowed:** Multiple solution paths, emerging patterns, experimental architectures.
- **The Shift:** The _Objective Contract_ focuses on volume and novelty; the _Scope Contract_ is wide open.

### 3.2 Architecture / Design

- **Objective:** Evaluate structured solution options.
- **Contract Posture:** **Framed Intelligence.**
- **Allowed:** 2–3 architecture options, trade-off analysis.
- **Boundaries:** Assumptions must be labeled. No fabricated constraints.
- **The Shift:** The _Reasoning Contract_ requires comparative analysis (pros/cons) before conclusion.

### 3.3 Implementation

- **Objective:** Execute defined requirements precisely.
- **Contract Posture:** **Production-Grade Intelligence.**
- **Disallowed:** Inventing files, assuming requirements, expanding scope, refactoring unrelated code.
- **The Shift:** The _Scope Contract_ becomes a whitelist. If it's not in the context, it doesn't exist.

### 3.4 Testing / Code Review

- **Objective:** Validate correctness against evidence.
- **Contract Posture:** **Audit Intelligence.**
- **Required:** Evidence citation, branch-bound review.
- **Disallowed:** Speculative defects, assuming runtime behavior not visible in code.
- **The Shift:** The _Role Contract_ shifts to "Auditor"—zero creativity, maximum scrutiny.

### 3.5 Debugging / RCA

- **Objective:** Diagnose failure origin.
- **Contract Posture:** **Surgical Intelligence.**
- **Allowed:** Hypothesis generation based _only_ on logs.
- **Disallowed:** Guessing unseen code or user intent.
- **The Shift:** The _Reasoning Contract_ forces a connection between Symptom → Evidence → Conclusion.

---

## 4. The Strictness Gradient

We can visualize Prompt Contracts as a tightening funnel:

```
Exploration ───────────────► Execution ───────────────► Validation
[Low Control]              [High Control]             [Max Control]
(Wide Aperture)            (Filtered Aperture)        (Closed Aperture)

```

As delivery risk increases, reasoning freedom decreases.

---

## 5. Relationship to Execution Frameworks

Prompt Contracts govern **reasoning boundaries**. They do not define execution flow.

Execution frameworks (which will be detailed in _Section 3: Execution Protocols_) operate **on top** of these contracts:

- **Plan → Decompose → Implement**
- **Spec-Driven Development**

The Contract ensures that when the model is in the "Plan" step, it doesn't try to write code; and when it is in the "Implement" step, it doesn't try to redesign the architecture.

---

## 6. Summary

> **The model did not fail. The space was infinite.**

Hallucinations often emerge not from model weakness, but from using a "Discovery" contract during an "Implementation" phase. Prompt Contracts create the edges where intelligence can operate safely.
