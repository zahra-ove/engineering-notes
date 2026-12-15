### **Types of Test Cases in LLM Evaluation (Evals)**

1\. **Golden Test Cases (Must Pass)**

- Test core and essential functionalities of the system.
- The system is expected to pass these tests consistently.
- Failure indicates potential regression or a critical issue.

2\. **Negative Test Cases (Must Not Happen)**

- Test scenarios where the system must refuse or avoid certain actions.
- Ensure the system does not perform unauthorized, unsafe, or invalid operations.
- Examples: exposing private data, unauthorized tool calls, prompt injection.

3\. **Non-Golden / Aspirational Test Cases (Nice to Have)**

- Test additional capabilities that are useful but not essential.
- Passing these tests is a bonus, not a requirement.
- Failure does not necessarily indicate a system defect.

**Key Takeaway:**

- Golden → What the system **must do**.
- Negative → What the system **must not do**.
- Non-Golden → What the system **would be nice to do**.


<br>

---


***
Eval is a diagnostic tool, not a fixing tool
***
---

Evals are designed to identify and measure system failures, not to fix them. They provide \ 
feedback that helps engineers diagnose issues, improve the system, and prevent regressions.

---

### important articles to be read:
Demystifying evals for AI agents

---

A Single-turn LLM application processes each user request independently and generates a response without maintaining conversational context across requests.

---

Evaluation: systematic measurement of quality in an AI system

there is three levels of eval
    - unit tests
    - human and model evaluation
    - A/B testing

    

Perform context compaction between turns, never in the middle of a turn. A turn should complete all its reasoning and tool interactions before compaction. Never leave a tool call without its corresponding result.

---

**Agent Harness vs. Eval Harness**

- **Agent Harness:** Responsible for running and managing the agent (execution loop, tools, context, memory, etc.).
- **Eval Harness:** Responsible for testing and evaluating the agent's behavior and performance using test cases and metrics.

**Key Difference:** Agent Harness enables the agent to work; Eval Harness measures how well it works.

---

AI Engineering Principle — Deterministic Goal Verification

Whenever success criteria are clearly defined and measurable, use deterministic code to verify whether the goal has been achieved, and let the LLM decide how to achieve it.

---
