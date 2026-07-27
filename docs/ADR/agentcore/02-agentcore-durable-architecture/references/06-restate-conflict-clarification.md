Correct. There is no architectural conflict.

The Node service can expose two independent HTTP surfaces:

```text
Autonomous workflow

Frontend → Laravel → Restate ingress → Node Restate handler
                                      → Laravel cooperative updates
```

```text
Interactive chat

Frontend → Laravel
         ← short-lived signed turn JWT

Frontend → Node interactive endpoint
         ← SSE response stream

Node → Laravel cooperative updates/business actions
```

Restate only controls the handlers explicitly registered behind its ingress. It does not intercept every endpoint exposed by the Node process. An ordinary interactive endpoint can bypass Restate entirely.

Recommended route separation:

```text
Internal:
POST /restate/*                         Restate → Node only

Public through reverse proxy:
POST /agent/chat/turns/{turnId}/stream  Browser → Node with JWT
```

Keep these properties separate:

| Concern | Autonomous workflow | Interactive chat |
|---|---|---|
| Invocation | Restate | Direct HTTP |
| Authentication | Internal Restate endpoint security | Laravel-issued short-lived JWT |
| Streaming | Workflow progress/status | Direct SSE |
| Durability | Restate workflow and bounded activations | Completed-turn persistence |
| Cancellation | Restate cancellation plus Laravel state | HTTP abort plus Laravel state |
| Agent lifecycle | Disposable bounded activation | Request-scoped interactive turn |

Important implementation boundaries:

- Do not share one mutable `AgentHarness` instance between concurrent requests.
- Restrict the Restate endpoint to Restate/internal traffic.
- Validate JWT signature, expiry, audience, turn ID, conversation ID, tenant/user, and permitted scope at the interactive endpoint.
- Keep business actions going through Laravel for both surfaces.
- Configure proxy timeouts and buffering correctly for SSE.
- If sending a bearer JWT in an `Authorization` header, use streaming `fetch()` with SSE framing; native `EventSource` does not support arbitrary authorization headers.

Interactive turns only need Restate if a particular chat operation becomes long-running or must survive disconnection. That operation can be promoted into a workflow while ordinary chat remains direct.
