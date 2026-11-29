# Claud AI

**A personal cognitive intelligence project — local-first, hybrid-ready, and under active development.**

Claud AI is an experimental personal AI system intended to extend and amplify human thinking. The goal is to move beyond a conventional chatbot toward a system that can organize context, reason across information, learn through controlled development workflows, and use tools under explicit safety constraints.

This repository is a curated engineering portfolio snapshot. It is separate from the active development environment.

## Project status

Claud AI is an ongoing prototype. Its architecture and individual components are evolving. The presence of a module in this repository does not mean that the corresponding end-to-end capability is complete, production-ready, or autonomous.

## Architecture areas

| Area | Repository location | Scope |
|---|---|---|
| Cognitive orchestration | `core/orchestrator/` | Intent, complexity, risk, and strategy components |
| Context management | `core/context/` | Conversation, memory, and knowledge adapters |
| Knowledge intelligence | `core/knowledge/` | Grounding and semantic/hybrid retrieval components |
| Reasoning | `core/reasoning/` | Reasoning and self-critique components |
| Goal fulfillment | `core/goal_fulfillment/` | Goal execution models, tools, and safety components |
| Development engine | `core/development/` | Planning, policies, orchestration, and experimental self-development |
| Communication | `core/communication/` | MCP communication and mentor-related tools |
| User interface | `dashboard/` | Web interface components |
| Automated tests | `tests/` | Component-level test suite |

## Technology direction

The current development direction includes:

- Python-based application and orchestration components.
- Ollama with a local Llama 3.2 model for local language-model inference.
- SQLite-based local persistence.
- A hybrid architecture direction, with local-first operation as the initial priority.

The production readiness and compatibility of the complete stack have not yet been established.

## Five foundational pillars

1. Cognitive Intelligence.
2. Autonomous Learning & Evolution.
3. Computer Control Engine in Hybrid Mode.
4. Economic Intelligence with High Autonomy.
5. Multi-Mentor Intelligence.

These are long-term architectural pillars, not claims that all five capabilities are currently complete. See `docs/FIVE_PILLARS.md`.

## Security and privacy

This portfolio intentionally excludes personal databases, local model weights, virtual environments, runtime logs, backups, workspace data, and local settings.

No claim is made that a pattern-based security scan proves the absence of every possible secret. Review is required before every public release.

See `docs/SECURITY_MODEL.md`.

## Evaluation

The repository contains an automated test suite. Test results, reproducible benchmarks, and quantified performance outcomes must be established against this isolated portfolio snapshot before any reliability or performance claims are made.

See `docs/EVALUATION.md`.

## Development status

Claud AI is actively being developed. Some capabilities are experimental, some are foundational components, and some remain roadmap objectives.

This repository is intended to communicate the engineering direction and implementation honestly, including limitations and unfinished work.

<!-- CLAUD_AI_DEVELOPMENT_START -->

## 🚀 Latest Development Update — Qwen 3.5 9B

Claud AI is a **Local-First Personal Cognitive Intelligence System** designed to combine AI intelligence, persistent memory, tool integration, and controlled development workflows.

The latest milestone introduces **Qwen 3.5 9B**, running locally through Ollama.

### Key Capabilities

**1. Contextual Intelligence**

Configured with an 8,192-token context window and a 4,096-token output limit to support more detailed instructions and technical tasks.

**2. Claud Core Engine (CCE)**

The core instruction-processing and task coordination engine connecting user objectives with available system capabilities.

**3. Native Tools Integration**

Connects AI instructions with available computer functions, including supported script execution and file operations, subject to permissions and safety controls.

**4. Technical Coding Assistance**

Context7 integration retrieves relevant technical documentation, API references, and coding examples.

**5. Persistent Memory**

SQLite provides persistent storage for contextual information across interactions.

**6. Controlled Development**

Development infrastructure supports structured changes, testing, and validation.

### Real-World Use Cases

| Capability | Example |
|---|---|
| Code Analysis | Analyze Python code and investigate errors |
| Tool Usage | Execute prepared scripts and manage files |
| Technical Research | Retrieve API and library documentation |
| Contextual Assistance | Process code, logs, and requirements together |
| Development Validation | Run regression tests after changes |

### Technology Stack

| Technology | Purpose |
|---|---|
| Qwen 3.5 9B | Local AI model |
| Ollama | Model runtime |
| Python | Core development |
| SQLite | Persistent memory |
| Native Tools | Tool integration |
| Context7 | Technical documentation |
| Docker | Supporting infrastructure |
| n8n | Workflow automation |

### Engineering Validation

Latest recorded component test results:

| Component | Result |
|---|---:|
| Claud Core Engine | 8/8 passed |
| Native Tools | 17/17 passed |
| Context7 Integration | 10/10 passed |
| Development Regression | 139/139 passed |

Remote Context7 connectivity was also verified using five code snippets and two information snippets from Search API v3.

### Development Status

**Validated:**
- Qwen 3.5 9B integration.
- Local Ollama connectivity.
- Claud Core Engine component tests.
- Native Tools tests.
- Context7 integration tests.
- Development regression tests.

**In Progress:**
- Finalization of the CCE task workflow.
- Independent verification of the latest task output.
- Standard output (stdout) validation.
- Full end-to-end execution verification.

Component test results do not imply that full autonomous execution has been completed.

### Five Development Pillars

1. Cognitive Intelligence
2. Autonomous Learning & Evolution
3. Computer Control Engine — Hybrid Mode
4. Economic Intelligence
5. Multi-Mentor Intelligence

These represent the long-term architecture and development direction.

### Next Priorities

- Complete Claud Core Engine workflow.
- Strengthen controlled computer interaction.
- Expand end-to-end validation.
- Advance multi-mentor capabilities.
- Develop Economic Intelligence.

### My Vision

My vision is to develop Claud AI into a personal cognitive intelligence system that can understand, learn, evolve, coordinate tools, and deliver meaningful results.

The objective is to engineer an intelligent system around the AI model, rather than simply integrate another model.

**Claud AI — Intelligence Beyond Conversation.**

### Detailed Development Documentation

[Read the Qwen 3.5 Development Update](docs/DEVELOPMENT_UPDATE_QWEN35_2026-11-29.md)

<!-- CLAUD_AI_DEVELOPMENT_END -->

