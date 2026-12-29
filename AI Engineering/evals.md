دادهٔ واقعی (production data)\
دادهٔ مصنوعی (synthetic data)

---

#### axial coding: 
defining failure mode categories

---

# Single-turn vs. Multi-turn Evaluations

## 1. Single-turn Evaluations

- A single-turn evaluation consists of:
  - A prompt (input)
  - A response (output)
  - Grading logic to evaluate the response.

- The AI receives one input and generates one response.
- The response is evaluated independently.
- It is commonly used for evaluating non-agentic LLM systems.
- It is suitable for tasks with a clear input and expected output.

**Example:**
- Input: "What is the capital of France?"
- Output: "Paris"
- Evaluation: Check whether the answer is correct.

## 2. Multi-turn Evaluations

- Multi-turn evaluations involve multiple consecutive interactions between a user and an AI system.
- The system must maintain context across multiple turns.
- Evaluation focuses on the overall performance across the interaction, not just an individual response.
- They are increasingly common for evaluating AI agents.
- They can assess:
  - Context retention
  - Decision-making
  - Tool usage
  - Task completion
  - Consistency across multiple turns

**Example:**

A hotel-booking AI agent:

1. User: "I want to book a hotel in Tehran."
2. Agent: "What are your check-in and check-out dates?"
3. User: "January 1st to January 3rd."
4. Agent: "How many guests?"
5. User: "Two people."
6. Agent: Searches for suitable hotels and presents the results.

The evaluation checks whether the agent successfully completes the task while maintaining context throughout the conversation.

## Key Difference

- **Single-turn evaluation:** Evaluates one input-response interaction.
- **Multi-turn evaluation:** Evaluates the system's performance across multiple interactions and the overall task completion.

---

# Agentic Behavior vs. Autonomy

## 1. Agentic Behavior

**Definition:**

Agentic behavior refers to an AI system's ability to pursue a goal by making decisions, selecting appropriate actions, executing them, observing the results, and adapting its subsequent actions based on the feedback it receives.

An agentic system does not simply generate a response to a given input. It can determine what steps are necessary to achieve a goal and iteratively execute those steps.

**Key characteristics:**
- Goal-oriented behavior: Works toward achieving a specific goal.
- Decision-making: Determines what actions should be taken.
- Planning: Breaks down complex tasks into smaller steps.
- Action selection: Chooses appropriate tools or actions to accomplish a task.
- Tool usage: Interacts with external tools, APIs, or systems when needed.
- Feedback loop: Observes the results of its actions and adjusts its next steps accordingly.
- Iterative execution: Repeats the decision-action-observation cycle until the goal is achieved or it determines that it cannot proceed.

## 2. Autonomy

**Definition:**

Autonomy refers to the degree to which an AI system can independently make decisions and take actions without requiring continuous human intervention or explicit instructions for every step.

An autonomous system can operate independently within a given scope of responsibility, making decisions and executing actions based on its goals, available information, and constraints.

**Key characteristics:**
- Independent decision-making.
- Ability to act without continuous human supervision.
- Ability to determine when and how to perform certain actions.
- Operating within predefined goals, permissions, and constraints.

## 3. Relationship Between Agentic Behavior and Autonomy

**Autonomy is an important characteristic of agentic behavior, but the two concepts are not equivalent.**

- Agentic behavior describes *how an AI system pursues and accomplishes a goal* through decision-making, planning, and action.
- Autonomy describes *how independently the system can make decisions and execute those actions* without human intervention.

In other words:
- Agentic behavior is about goal-directed reasoning and acting.
- Autonomy is about the degree of independence in that process.

**Important distinctions:**

1. An AI system can exhibit agentic behavior without being fully autonomous.
2. An agent does not necessarily operate without human supervision.
3. Some agents require human approval before performing certain actions (Human-in-the-loop).
4. Tool calling alone does not necessarily make a system agentic. The system must demonstrate some degree of goal-directed decision-making and action selection.

### Example

Consider an AI agent responsible for booking a flight.

- **Agentic behavior:** The agent identifies the required steps, searches for flights, compares prices, and selects a suitable option.
- **Autonomy:** The degree to which the agent can perform these steps independently without asking the user for approval.

For example, an agent might search and compare flights autonomously but require explicit user approval before purchasing a ticket.

It exhibits agentic behavior even though its autonomy is limited.

---

## Agent Loop

**Definition:**

An Agent Loop is an iterative execution cycle in which an AI agent alternates between reasoning and taking actions (such as tool calls) to achieve a specific goal.

**Main steps:**
1. Reasoning: Analyzes the current state and decides what to do next.
2. Action / Tool Call: Executes an action using an available tool.
3. Observation: Receives and evaluates the result of that action.
4. Iteration: Repeats the cycle until the goal is achieved or the agent determines it cannot proceed.

**Key idea:**

An agent does not necessarily complete a task in a single LLM call. It can perform multiple reasoning and tool-calling iterations before producing its final response.

---


### Assertion

An **assertion** is a specific, testable condition that checks whether an AI system's output or behavior meets an expected requirement.

Assertions are also sometimes called **checks**.

### Grader vs. Assertion

- **Grader:** Evaluates a particular aspect of an agent's performance.
- **Assertion:** A specific condition or check used by a grader to determine whether an expected requirement is satisfied.

A single task can have multiple graders, and each grader can contain multiple assertions.

---

## Evaluation Harness

**Definition:**

An evaluation harness is the infrastructure that runs AI evaluations end-to-end. It coordinates the execution of evaluation tasks, manages the agent's execution environment, collects outputs and traces, runs graders, and gathers evaluation results.

### Common Components

- **Evaluation Dataset:** Contains test cases, inputs, and tasks used to evaluate the AI system.
- **Evaluation Runner:** Orchestrates and executes evaluation tasks.
- **Agent Execution Environment:** Provides the environment and tools required for agent execution.
- **Graders:** Evaluate specific aspects of the agent's performance.
- **Assertions / Checks:** Verify specific expected conditions.
- **Result Collection:** Collects scores, metrics, and pass/fail results.

### Key Responsibilities

1. Prepare and execute evaluation tasks.
2. Manage agent execution.
3. Collect outputs and execution traces.
4. Apply grading logic.
5. Aggregate and report evaluation results.

**Key Idea:**

The evaluation harness is the infrastructure that brings evaluation components together and makes end-to-end evaluation repeatable and systematic.

---

# Agent Harness vs. Evaluation Harness

## 1. Agent Harness (Scaffold)

**Definition:**

An agent harness is the system that enables an LLM to act as an AI agent by providing the infrastructure required for tool interaction, action execution, and managing the agent's execution loop.

**Common Responsibilities:**
- Tool Integration: Connects the model to external tools and APIs.
- Tool Execution: Executes tool calls requested by the model.
- Agent Loop: Manages the reasoning, action, and observation cycle.
- State Management: Maintains the agent's execution state.
- Context Management: Manages the context provided to the model.
- Execution Control: Controls the agent's execution, iterations, and errors.

## 2. Evaluation Harness

**Definition:**

An evaluation harness is the infrastructure that runs AI evaluations end-to-end. It executes evaluation tasks, collects outputs and traces, applies graders, and gathers evaluation results.

**Common Responsibilities:**
- Loading evaluation datasets.
- Executing evaluation tasks.
- Collecting agent outputs and execution traces.
- Running graders and assertions.
- Aggregating and reporting evaluation results.

## 3. Key Differences

| Agent Harness | Evaluation Harness |
|---|---|
| Enables the model to act. | Evaluates the agent's performance. |
| Manages agent execution. | Manages evaluation execution. |
| Handles tool calls and the agent loop. | Handles graders and assertions. |
| Focuses on performing tasks. | Focuses on measuring task performance. |

**Key Idea:**

The Agent Harness enables an AI agent to perform tasks, while the Evaluation Harness measures how successfully the agent performs those tasks.

---

When we evaluate “an agent,” we’re evaluating the harness and the model working together. 

---

# Long-running Agent Harness

**Definition:**

A long-running agent harness is an agent execution infrastructure designed to support complex tasks that require extended execution time, multiple iterations, and persistent state management.

It extends the capabilities of a standard agent harness to maintain context, preserve progress, recover from failures, and continue executing tasks over longer periods.

### Common Capabilities

- **Persistent State:** Preserves the agent's state and progress across execution cycles.
- **Context Management:** Manages context as the conversation and execution history grow.
- **Long-running Execution:** Supports tasks that require extended execution time.
- **Error Recovery:** Enables the agent to recover from failures and resume execution.
- **Progress Tracking:** Tracks completed and remaining tasks.
- **Verification:** Checks intermediate results and verifies task completion.

### Key Difference

- **Standard Agent Harness:** Provides the infrastructure for an LLM to act as an agent and execute tasks.
- **Long-running Agent Harness:** Extends this infrastructure to support complex, long-duration tasks while maintaining state, context, and execution continuity.

**Key Idea:**

A long-running agent harness is not a fundamentally different concept from an agent harness. It is an agent harness designed to handle longer and more complex execution workflows.

---

Types of graders for agents
Agent evaluations typically combine three types of graders: code-based, model-based, and human. Each grader evaluates some portion of either the transcript or the outcome. An essential component of effective evaluation design is to choose the right graders for the job.

---

Transcript vs. Outcome in Agent Evaluation

- Transcript (Trace / Trajectory): The complete record of an Agent's execution, including messages, tool calls, tool inputs and outputs, and intermediate steps.

- Outcome: The final result of an Agent's execution, including the deliverable or changes made to the system.

Key Difference:
- Transcript evaluates HOW the Agent reached the result.
- Outcome evaluates WHAT the Agent achieved.

Example: Flight Booking Agent
- Transcript: Did the Agent call the correct booking tools and follow the right steps?
- Outcome: Was the flight reservation actually recorded in the database?

Important Note:
Two Agents may achieve the same Outcome but have different Transcripts. For example, one may complete a task with 3 tool calls, while another requires 15.

In Agent Evaluation:
Graders can evaluate the Transcript, the Outcome, or both.


---


# Scoring Methods in Agent Evaluation

For each task, multiple Grader scores can be combined using three different approaches:

### 1. Weighted Scoring
- Each Grader contributes a score with a specific weight.
- The weighted scores are combined into an overall score.
- The task passes if the final score reaches a predefined threshold.

**Example:** A minimum score of 80/100 is required to pass.

### 2. Binary Scoring
- Each Grader must pass its evaluation.
- If even one Grader fails, the entire task fails.
- All requirements are mandatory.

**Example:** If 4 out of 5 Graders pass, the task still fails.

### 3. Hybrid Scoring
- Combines Weighted and Binary Scoring.
- Some Graders must pass mandatory checks.
- The remaining Graders contribute to a weighted overall score.
- The task passes only if all mandatory checks pass and the overall score reaches the required threshold.

### Key Difference
- **Weighted:** Focuses on the overall score.
- **Binary:** Requires every Grader to pass.
- **Hybrid:** Combines mandatory checks with weighted scoring.

---

# Capability vs. Regression Evals

### 1. Capability Evals
- Measure what an agent can do well.
- Focus on difficult tasks where the agent currently struggles.
- Usually start with a low pass rate.
- Help teams identify weaknesses and improve agent capabilities.

### 2. Regression Evals
- Ensure the agent can still perform tasks it previously handled successfully.
- Should have a nearly 100% pass rate.
- Prevent new changes from breaking existing capabilities.
- Detect performance degradation (regressions).

### Key Concept: Graduation
- When capability evals reach a high pass rate, they can become part of the regression suite.
- These tests are then run continuously to ensure the agent maintains its performance.

### Key Difference
- **Capability Evals:** Can the agent do this?
- **Regression Evals:** Can the agent still do this reliably?

---

# Coding Agent Benchmarks

### 1. SWE-bench Verified
- A benchmark designed to evaluate an AI agent's ability to solve real-world software engineering issues.
- Agents receive GitHub issues from Python repositories and must modify the codebase to fix them.
- Solutions are evaluated by running the repository's test suite.
- A solution passes only if it fixes the failing tests without breaking existing functionality.
- Verified contains 500 tasks reviewed by software engineers to ensure they are solvable.

### 2. Terminal-Bench
- A benchmark designed to evaluate an AI agent's ability to perform complex, end-to-end tasks through a terminal.
- Tasks include building a Linux kernel, training ML models, and configuring networks.
- Agents work in sandboxed environments and are evaluated using automated tests.

### Key Difference
- **SWE-bench:** Focuses on solving real-world software issues in existing codebases.
- **Terminal-Bench:** Focuses on completing broader technical tasks using terminal commands.

### Key Idea: Deterministic Grading
Both benchmarks use automated tests to evaluate task completion objectively, producing measurable Pass/Fail results rather than relying entirely on subjective judgments.

---

### pass@k and pass^k

Both metrics are useful, and which to use depends on product requirements: pass@k for tools where one success matters, pass^k for agents where consistency is essential.

---

An evaluation (“eval”) is a test for an AI system.

---



