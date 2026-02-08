# Prompt Contracts: Cognitive Architecture for LLMs

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Stars](https://img.shields.io/badge/stargazers-welcome-yellow)

> **"Intelligence isn't controlled by making it weaker. It's controlled by giving it boundaries."**

## Contract Coding.

Most developers interact with LLMs by "casting spells"—tweaking words, adding "please," and hoping for a good result. It is fragile, non-deterministic, and impossible to scale.

**Prompt Contracts** treat LLM interactions as **System Architecture**.
We do not ask the model to "be smart." We define a **Contract** that governs:

1. **Who** it is (Role).
2. **What** it knows (Scope).
3. **How** it thinks (Reasoning).
4. **What** it delivers (Objective).
5. **How** it speaks (Language).

This repository is a collection of **governance protocols** and **contract templates** to turn stochastic models into reliable software components.

---

## Repository Structure

### 1. [Foundation]

_The Philosophy._
Understand **why** models hallucinate and how "Intelligence Containment Theory" fixes it.

- `1_What_is_Prompt_Contract.md` - The shift from "Prompt Engineering" to "Cognitive Architecture."
- `2_Why_Models_Hallucinate.md` - The "Infinite Space" theory.
- `3_Intelligence_Containment_Theory.md` - The physics of containment.

### 2. [Contract Structure]

_The Syntax._
The 5 immutable layers of a valid prompt contract.

- `Scope_Contract.md` - **Safety:** Defining the "Context Window" and "Negative Constraints."
- `Role_Contract.md` - **Identity:** Defining the expertise and authority.
- `Objective_Contract.md` - **Goal:** Defining the "Definition of Done."
- `Reasoning_Contract.md` - **Logic:** Defining the step-by-step thought process.
- `Language_Contract.md` - **Interface:** Defining the output schema (JSON/XML).

### 3. [Execution Protocols]

_The Workflow._
How to orchestrate the AI across the Software Development Life Cycle (SDLC).

- `Spec_Driven_Development.md` - **Architecture:** Write the Spec before the Code.
- `Task_Decomposition.md` - **Planning:** Break big features into atomic prompts.
- `Test_Driven_Protocol.md` - **Verification:** The "Red-Green-Refactor" loop.
- `Review_Before_Act.md` - **Safety:** Force the model to audit itself.
- `Context_Reset_Protocol.md` - **Maintenance:** When and how to kill the context.

### 4. [Model Mapping]

_The Team._
How to assign the right **Cognitive Profile** to the right task.

- `Role_Assignment_Framework.md` - The "Planner" (High-IQ), "Engineer" (High-Context), and "Processor" (High-Speed) archetypes.
- `Model_Selection_Matrix.md` - A guide to choosing models based on reasoning density.

### 5. [Examples (Templates)]

_The Tools._
Copy-pasteable templates for daily engineering tasks.

- `Spec_Generation.md` - Create a rigorous RFC from a vague idea.
- `Feature_Development.md` - The Master Template for writing code.
- `Debugging.md` - A forensic protocol for Root Cause Analysis (RCA).
- `PR_Review.md` - A strict security and logic auditor.
- `Task_Decomposition.md` - A prompt to break large specs into small tasks.

---

## 🚀 Getting Started

### The "Contract" Workflow

1. **Select a Template:** Go to `/5_Examples` and pick the contract that matches your task (e.g., `Feature_Development.md`).
2. **Fill the Brackets:** Replace the `[ ]` placeholders with your specific context (file paths, requirements).
3. **Select the Model:** Refer to `/4_Model_Mapping` to choose the right Archetype (e.g., use _The Planner_ for Specs, _The Engineer_ for Code).
4. **Execute:** Paste the contract into the chat.
5. **Audit:** Use the `Review_Before_Act` protocol to verify the output.

### The Golden Rule

> **"The model did not fail. The space was infinite."**

If you get a bad result, do not blame the model. blame the contract.

- Did you define the **Scope**? (Or did it hallucinate files?)
- Did you define the **Role**? (Or did it act like a junior dev?)
- Did you define the **Reasoning**? (Or did it guess the answer?)

---

### 🛠️ Quick Optimization Tip

Always place your **Role** and **Language** contracts at the very top of your prompt. This ensures they are prioritized by the model's attention mechanism and allows for **Prompt Caching**, significantly reducing your per-task cost.

---

## ✍️ Author & Vision

**Suhail T**

This framework was born from a simple realization: as AI models grow in complexity, our methods for governing them must evolve from "casting spells" to "engineering systems." My goal is to provide a standardized map for the infinite space of LLM reasoning.

Connect with me on [LinkedIn](https://www.linkedin.com/in/suhail-tahir/) to follow the evolution of **Context Engineering**.

---

## 📄 License

This framework is MIT License. Use it, fork it, and build reliable systems.
