Updated `docs/ADR/laravel-api/README.md` to remove:

- Admin runtime telemetry endpoints.
- `POST /internal/v1/telemetry/events`.
- Telemetry calls from product flows.
- `agent_runs` and `agent_runtime_events` candidate tables.
- Related custom-telemetry references.

## Why retain cooperative updates?

Not because Langfuse needs them. They serve a different responsibility.

| Owner | Responsibility |
|---|---|
| **Langfuse** | Detailed runtime observability: traces, generations, tool calls, latency, tokens, costs, errors. |
| **Laravel cooperative updates** | Authoritative product/execution state: running/completed/failed, cancellation, budgets, checkpoints, authorization, and idempotent effects. |
| **Restate** | Durable autonomous workflow cursor, retries, waiting, and signals. |
| **Blob storage** | Complete agent sessions and conversation content. |

Langfuse is asynchronous and eventually consistent. It cannot safely determine:

- whether an interactive turn has already been claimed;
- whether a workflow has been cancelled;
- whether an action may still execute;
- which session checkpoint is authoritative;
- whether an effect was already committed;
- which workflow task should run next;
- whether the application should expose a result to the user.

A trace may also be delayed or missing after a hard process failure. Consequently, Langfuse should not drive application state.

## How the three telemetry categories fit

Yes, your proposed interpretation is appropriate:

### 1. Runtime execution telemetry — Langfuse

Detailed Pi lifecycle:

- agent/turn execution;
- generations;
- tools;
- latency;
- errors;
- token and model costs.

### 2. Runtime guardrails — Laravel cooperative control

Authoritative controls:

- cancellation;
- budgets;
- permitted actions;
- active-turn claims;
- failure and interruption state;
- checkpoint validity.

Guardrail decisions can additionally appear in Langfuse for debugging, but Laravel owns their enforcement.

### 3. Domain-specific telemetry/actions — Laravel domain records

Product outcomes:

- claims proposed or confirmed;
- evidence recorded;
- widgets created;
- sections completed;
- approvals requested;
- business actions performed.

These are product truth, not merely observations. They should remain transactional and queryable in Laravel. Their IDs can be attached to Langfuse observations for correlation.

## Recommended admin-dashboard model

Laravel should retain only a small execution summary on records such as `agent_activations`:

- status;
- profile and requested model;
- start/end timestamps;
- failure class;
- current or final checkpoint;
- budget consumption when needed for enforcement;
- `langfuse_trace_id`;
- `langfuse_session_id`.

The dashboard can then show:

```text
Laravel
  workflow/turn status
  current task
  cancellation and checkpoint state
  domain outcomes
  Langfuse trace link
        │
        ▼
Langfuse
  detailed generations
  tool timeline
  tokens/cost
  latency
  runtime errors
```

Avoid copying turn, generation, and tool counts into Laravel solely for analytics. Query Langfuse when those details are needed. Store a summary only when Laravel needs it to enforce a rule or render authoritative product state.

## Endpoint simplification

The cooperative **capabilities** should remain, but they do not necessarily need the current number of endpoints. They could later be consolidated into:

- Interactive `claim` — combines projection loading and execution claim.
- Interactive `settle` — records completed, interrupted, failed, or aborted outcomes plus checkpoint.
- Autonomous activation `claim`.
- Autonomous activation `outcome`.
- Shared execution `control`.
- Shared business `agent-actions`.

The important separation is: **cooperative endpoints carry state transitions, never Langfuse event payloads.**
