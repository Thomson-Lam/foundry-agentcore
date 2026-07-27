Yes, that is correct.

- **Ordinary interactive turns:** Keep execution ephemeral and bounded. Laravel persists the user message, completed assistant response, widget submissions, and business actions. Restarting an interrupted short response is cheaper than introducing durable orchestration and reconnectable streaming.
- **Important side effects:** Protect these through Laravel’s idempotent `ActionExecutor` and ledger, regardless of whether the chat turn itself is durable.
- **Long-running or valuable work:** Extract it into a dedicated Restate workflow. The chat agent starts that workflow and returns a progress/status widget instead of remaining active until completion.
- **Do not make the whole chat agent durable by default.** Make the important workload it invokes durable.

```text
Chat turn
  ├── answer/question/widget → complete normally
  └── expensive or critical task
        → start Restate workflow
        → return workflow/progress widget
        → persist result in Laravel
        → expose result to subsequent chat turns
```

Only make an entire interactive turn Restate-backed when the turn itself must survive disconnection or process failure and cannot reasonably be restarted.
