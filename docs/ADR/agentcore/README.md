# Foundry AgentCore - Architecture Decision Records 

This folder contains all of the architectural designs and choices made, along with the rationale for said choices. 

## Contents 

- `01-stack-choice/`: Language and framework chosen for the agent runtime.
- `02-agentcore-durable-architecture/`: How the agentcore runtime integrates with our system alongisde infrastructure decisions such as durable execution and cooperative updating. 
- `03-agent-telemetry/`: specifics extending upon 02 regarding how we serve and build telemetry for our agent runtime.
- `04-interactive-agents/`: Agent runtime features and approach to building interactive agents with widgets.
- `05-interactive-agent-tools-and-context/`: Minimal model-callable tools, bounded context resources, authority rules, and explicit non-tools for interactive section agents.
- `06-autonomous-harness-design/`: Proposed MVP autonomous customer-preparation workflow, bounded agent profiles and tools, deterministic gates, durability, failure handling, and approval boundary.
- `07-[deferred]-agent-evals-tel-extensions/`: Deferred agent evaluation design and extensions to runtime telemetry.
- `08-[deferred]-backend-agentcore-auth-correspondence/`: Deferred backend/runtime authentication correspondence.

If you are working on the Laravel backend, please refer to `../laravel-api/` for backend schema. For system and architecture, read `01` and `02`.
