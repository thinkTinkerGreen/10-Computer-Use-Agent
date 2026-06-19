## Demo Video
https://youtu.be/tLesMq-YYPA

# S9-BrowserAgentAutonomousWeb (Cognitive AI Orchestrator)

This repository contains the codebase for a state-of-the-art **Cognitive AI Orchestrator** developed for Sessions 8 and 9. It features a dynamic, growing-graph orchestrator powered by `NetworkX` that routes complex queries across parallel skills, dynamically validates intermediate outputs via an auto-inserted `critic` check, and executes robust failover policies (including a Playwright-based multi-layered `browser` skill cascade).

---

## 🏗️ Architecture & Core Features

### 1. Growing-Graph Orchestrator (`flow.py`)
Rather than relying on linear execution pipelines, the system models the cognitive loop as a Directed Acyclic Graph (DAG) in `NetworkX`. 
* **Dynamic Splicing**: Nodes represent specialized cognitive skills (e.g., `planner`, `researcher`, `distiller`, `formatter`). The graph grows dynamically at runtime as skills emit successors.
* **Tool-Blindness (Perception)**: The planner decides which high-level *skills* to execute next, decoupled from the concrete tool specifications.

### 2. Critic Auto-Insertion & Verdict Failover
* **Auto-Insertion**: Any skill configured with `critic: true` (e.g., `distiller`) automatically gets a `critic` node spliced into all its outgoing edges by the orchestrator.
* **Critic-Fail Recovery**: If a `critic` returns a `fail` verdict, the orchestrator automatically halts the downstream path, marks it as skipped, and schedules a recovery planner node to adjust the plan.

### 3. Failure Classification & Amnesia-Free Recovery (`recovery.py`)
When a node encounters a runtime error (e.g., network failure, rate limit, selector error), the failure is classified into one of three categories:
* `transient` (e.g., gateway `503`, timeout) $\rightarrow$ Skipped (assumes retries were exhausted).
* `validation_error` (e.g., malformed schema/prompts) $\rightarrow$ Skipped (prompt bugs aren't recoverable at runtime).
* `upstream_failure` (e.g., anti-bot captcha blocker) $\rightarrow$ **Replan**. The orchestrator schedules a recovery planner node.
* **Amnesia-Free Recovery**: To avoid duplicating expensive research steps, the recovery planner receives the outputs of all previously completed nodes as context, allowing it to seamlessly route around the failure.

### 4. Playwright Browser Cascade (Session 9 Integration)
The `browser` skill is a multi-layered cascade designed to solve web retrieval tasks at the lowest possible cost:
* **Layer 1: Extract (Fast & Free)**: Pulls static reader-friendly HTML using local library `trafilatura`.
* **Layer 2b: Accessibility (A11y)**: Launches a Playwright browser, parses the accessibility tree, and drives interactions (clicks, inputs, crawls) using LLM-generated selectors.
* **Layer 3: Vision**: Sells canvas-only apps or complex pixels by sending annotated screenshots to a vision-language model (`/v1/vision`) to determine coordinates.
* **WAF/Captcha Detection**: Specifically detects Cloudflare, Redfin, or Amazon captcha blockers (`error_code="gateway_blocked"`), signaling the orchestrator to route around the block.

---

## 📂 Repository Structure

```
S9-BrowserAgentAutonomousWeb/
├── code/
│   ├── browser/                   # Playwright browser cascade skill
│   │   ├── driver.py              # A11y & Interactive Playwright driver
│   │   ├── dom.py                 # DOM traversal & parsing utilities
│   │   ├── skill.py               # Layered cascade implementation
│   │   └── client.py              # LLM gateway client adapter
│   ├── prompts/                   # System prompt markdowns for each skill
│   ├── tests/                     # Pytest suite (recovery, critic checks)
│   ├── agent_config.yaml          # YAML catalogue of skills & tool lists
│   ├── flow.py                    # Graph orchestrator executor loop
│   ├── recovery.py                # Failure classifier & recovery policies
│   ├── memory.py                  # Short/long-term memory & vector hits
│   └── persistence.py             # Session state disk store (state/sessions/)
├── logs/                          # Cached console logs from demo runs
├── run_demo.sh                    # Orchestrated demo runner script
└── README.md                      # This file
```

---

## 🚀 Getting Started

### Prerequisites
1. Ensure you have the LLM Gateway running on port `8109`.
   ```bash
   cd ../llm_gatewayV9 && uv run main.py
   ```
2. Ensure you have Python virtual environment configured.

### Using the Demo Runner (`run_demo.sh`)
You can use `run_demo.sh` to run the test suite and explore various pre-packaged orchestration scenarios:

```bash
# Run pytest + all standard queries
./run_demo.sh

# Run only pytest unit-tests
./run_demo.sh tests

# Run hello (minimal DAG: planner -> formatter)
./run_demo.sh hello

# Run shannon (single-item query)
./run_demo.sh shannon

# Run populations (parallel fan-out)
./run_demo.sh populations

# Run compare3 (multi-item laptop comparison with distiller + critic)
./run_demo.sh compare3

# Run structured (forces distiller -> auto-critic chain)
./run_demo.sh structured

# Run fail (graceful failure by planning on nonexistent paths)
./run_demo.sh fail

# Run browser (Session 9 Browser skill end-to-end cascade)
./run_demo.sh browser

# Wipe state, session files, FAISS vector index, and logs
./run_demo.sh wipe
```

Each run outputs execution statistics and saves the full execution log into the `logs/` directory.

---

## 🧪 Verification & Testing
To run the automated recovery and critic validation tests:
```bash
cd code && uv run pytest tests/ -v
```
These tests cover graph recovery logic, amnesia prevention, and auto-inserted critics.
