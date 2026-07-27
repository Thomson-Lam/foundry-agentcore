# Foundry AgentCore - Architecture Decision Records 

This folder contains all of the architectural designs and choices made, along with the rationale for said choices. 

## Contents 

- `01-stack-choice/`: Language and framework chosen for the agent runtime.
- `02-agentcore-durable-architecture/`: How the agentcore runtime integrates with our system alongisde infrastructure decisions such as durable execution and cooperative updating. 
- `03-agent-telemetry/`: specifics extending upon 02 regarding how we serve and build telemetry for our agent runtime.
- `04-interactive-agents/`: Agent runtime features and approach to building interactive agents with widgets.
- `05-autonomous-harness-design/`: Long running workflow harness design, specifications and decisions.
- `06-[WIP]-agent-evals-tel-extensions/`: specifics on agent eval design for both interactive and long running agents, and extensions to telemetry built for our use case specifically.

If you are working on the Laravel backend, please refer to `../laravel-api/` for backend schema. For system and architecture, read `01` and `02`.
