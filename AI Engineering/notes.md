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

# Multimodal AI Systems vs. Multi-Model AI Systems

In AI Engineering, two important concepts are **Multimodal AI Systems** and **Multi-Model AI Systems**. Although their names are similar, they have different meanings.

### 1. Multimodal AI System

A Multimodal AI System is an AI system that can process and understand multiple types of data (modalities), such as:

- Text
- Images
- Audio
- Video

**Example:**

Imagine an AI system that receives:
- An image of a blood test report.
- A text prompt asking it to extract all test results.

The AI processes both the image and the text together to generate an answer.

This is a Multimodal AI System because it works with multiple types of input data.

### 2. Multi-Model AI System

A Multi-Model AI System is an AI system that uses multiple different AI models to perform different tasks within the same application or workflow.

**Example:**

Imagine an AI-powered application with three models:

1. Model A: Classifies the user's request.
2. Model B: Analyzes uploaded images.
3. Model C: Generates the final response.

These models work together, and each model has a specific responsibility.

This is a Multi-Model AI System because it uses multiple AI models.

### Key Differences

| Concept | Meaning |
|---|---|
| Multimodal AI | Works with multiple types of data. |
| Multi-Model AI | Uses multiple AI models. |

**Remember:**

- Multimodal = Multiple Data Modalities.
- Multi-Model = Multiple AI Models.

A system can also be both Multimodal and Multi-Model if it processes different types of data using multiple AI models.

---

### Deterministic vs. Probabilistic Systems

**1. Deterministic Systems**

A deterministic system produces the same output for the same input under the same conditions.

Example:
- Input: 2 + 3
- Output: 5

The output is predictable and consistent.

Traditional software systems are often deterministic, making them relatively straightforward to evaluate using predefined expected outputs.

**2. Probabilistic Systems**

A probabilistic system produces outputs based on probabilities rather than always following a single fixed outcome.

For example, an LLM may generate different answers for the same prompt, even if all generated answers are correct.

This happens because language models predict the next token based on probability distributions.

**3. Why Is Evaluation More Challenging for AI Systems?**

In traditional software, we can often compare the actual output with a predefined expected output.

However, in AI systems, multiple different outputs may be valid for the same input.

Therefore, AI evaluation requires more flexible evaluation methods, such as:
- Correctness
- Relevance
- Completeness
- Faithfulness
- Quality of the generated response

**4. Important Considerations**

- Not all traditional software systems are completely deterministic. Some may involve randomness, concurrency, or external factors.
- Not all AI systems are necessarily probabilistic. Some AI systems can behave deterministically under specific conditions.
- LLMs can produce more consistent outputs by setting the temperature to 0. However, this does not guarantee identical outputs in every situation, as other factors, such as model implementations and infrastructure, may introduce variations.

**Key Takeaway:**

Traditional software is often evaluated by checking whether the output matches the expected result.

AI systems are often evaluated by measuring the quality and correctness of their outputs, rather than requiring an exact match.

---

# AI Agent Evaluation – Key Concepts

### 1. pass@k vs. pass^k

- **pass@k:** At least one of k attempts is successful. Measures whether the model can solve a task.
- **pass^k:** All k attempts are successful. Measures reliability and consistency.

**Key idea:** Capability vs. Reliability.

### 2. Capability vs. Regression

- **Capability Evaluation:** Tests whether the agent can handle harder or new tasks. *Did we get better?*
- **Regression Evaluation:** Tests whether existing features still work after changes. *Did we break anything?*

### 3. Key Takeaway

A good evaluation suite needs both:

- Capability tests to measure progress.
- Regression tests to prevent breaking existing functionality.

**Remember:** A model should not only become more capable; it should also remain reliable.

---

# Heuristics in AI Engineering

**Definition:**
A heuristic is a practical rule of thumb used to make decisions,
solve problems, or approximate results without guaranteeing
correctness or optimality.

## Key Characteristics

- Often based on experience, observations, or experiments.
- Usually simple and computationally inexpensive.
- Does not guarantee correct or optimal results.
- Useful when exact evaluation is difficult or expensive.

## Heuristic-Based Code Quality Rules

Rules that use measurable indicators to estimate code quality.

Examples:
- Maximum function length of 50 lines.
- Maximum nesting depth of 3.
- Maximum cyclomatic complexity of 10.
- Maximum number of parameters per function.

These rules estimate code quality but do not guarantee it.

## Heuristic vs. Deterministic

- Deterministic refers to the repeatability of a result.
- Heuristic refers to the use of an approximate rule of thumb.

A heuristic can be implemented using deterministic code.

## Applications in AI Engineering

- Agent evaluation
- Retrieval filtering in RAG
- Agent routing
- Retry and stopping strategies
- Context management
- Code quality assessment

---

