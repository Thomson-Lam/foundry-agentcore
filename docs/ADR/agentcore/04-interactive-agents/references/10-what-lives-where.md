Yes—the **Voice Harness lives on Node**.

“Standalone” means independent from the Pi harness, not a separate technology stack.

```text
Node agent service
├── Pi Interactive Harness
│   ├── Pi Agent Core
│   ├── text turns
│   └── SSE widget delivery
│
└── Vapi Voice Harness
    ├── Vapi configuration/client
    ├── section-context adapter
    ├── Vapi tool handlers
    ├── widget JSON validation
    ├── session-artifact persistence
    └── Vapi callback endpoints
```

The actual voice agent/model runs in Vapi’s infrastructure. The Node Voice Harness configures and integrates it.

Recommended MVP deployment:

- Same Node repository and service deployment.
- Separate coordinator, routes, session adapter, and tool registry.
- No Pi Agent Core inside the Voice Harness.
- No shared mutable agent instance.
- It can become a separate service later if scaling or security requires it.

Resulting flow:

```text
Frontend → Laravel
           authorize voice session

Laravel → Node Voice Harness
          obtain Vapi setup/configuration

Frontend ⇄ Vapi
           direct WebRTC conversation

Vapi → Node Voice Harness
       tool calls and callbacks

Frontend → Laravel
           widget business submission

Frontend → Vapi
           inject Laravel result and continue
```

So the distinction is:

- **Voice agent:** runs on Vapi.
- **Voice Harness:** runs on Node.
- **Business logic:** runs on Laravel.
- **Rendering and draft state:** live in the frontend.
