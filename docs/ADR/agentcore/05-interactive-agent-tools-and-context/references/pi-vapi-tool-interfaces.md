Yes. The **domain-level tool contracts are shared**, but each harness exposes them through its native mechanism.

### Pi mode

Registered as native Pi `AgentTool` implementations inside Node:

```text
Pi model
→ in-process Pi tool call
→ shared validation/execution service
→ Laravel persistence/action
→ Pi tool result
→ SSE widget payload when applicable
```

### Vapi mode

Registered as Vapi server tools whose URLs point to the Node voice endpoint:

```text
Vapi model
→ HTTP request to /agent/v1/voice/tool-calls
→ provider authentication and payload normalization
→ same shared validation/execution service
→ Laravel persistence/action
→ HTTP tool result returned to Vapi
→ widget payload delivered through Vapi Web SDK when applicable
```

So these should be shared:

- Tool names
- Argument and result schemas
- Allowlist checks
- Business execution logic
- Laravel action/persistence clients
- Frontend widget envelope

These remain separate adapters:

- Pi `AgentTool` registration and `terminate` behavior
- Vapi tool configuration and HTTP request handling
- Authentication
- Provider-specific request/result formatting
- Widget delivery transport
- Blocking behavior

Conceptually:

```text
request_structured_input contract ─┬→ Pi AgentTool adapter
                                   └→ Vapi server-tool adapter
                                             ↓
                                  shared tool application service
                                             ↓
                                          Laravel
```

You would not expose the Pi tool implementation itself as an HTTP endpoint. Both adapters should call the same underlying typed handler to avoid implementing the tool behavior twice.
