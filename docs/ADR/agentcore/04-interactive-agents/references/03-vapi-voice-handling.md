Your instinct is mostly right:

> There should be one reasoning harness, one tool system, one session model, and one guardrail boundary. Voice should be an input/output adapter—not another agent.

But I would not immediately build the entire voice pipeline yourself.

## Three options

| Option | Verdict |
|---|---|
| Vapi Assistant owns prompts, model, tools and memory | Reject: creates a second agent harness |
| Vapi handles audio/telephony; Pi remains the custom LLM | Best initial approach |
| Own transport, STT, endpointing, interruptions and TTS | Maximum control, but substantial non-agent work |

Vapi officially supports a [custom OpenAI-compatible LLM endpoint](https://docs.vapi.ai/customization/custom-llm/using-your-server). That endpoint can be an adapter over your Pi runtime.

## Recommended boundary

```text
Browser microphone / telephone
              │
              ▼
┌──────────────────────────────┐
│ Vapi voice pipeline          │
│                              │
│ • WebRTC / telephony         │
│ • Audio codecs               │
│ • STT                        │
│ • Endpointing                │
│ • Barge-in detection         │
│ • TTS and audio playback     │
└──────────────┬───────────────┘
               │ final user utterance
               ▼
┌──────────────────────────────┐
│ Custom LLM adapter           │
│ OpenAI-compatible streaming  │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│ Your Pi interactive runtime  │
│                              │
│ • Your session               │
│ • Your prompts               │
│ • Your model selection       │
│ • Your tools                 │
│ • Your guardrails            │
│ • Laravel action boundary    │
│ • Your telemetry             │
└──────────────┬───────────────┘
               │ streamed text
               ▼
       Vapi TTS → caller
```

This gives you **one agent** without forcing you to build telephony and realtime audio orchestration.

## What Vapi should not own

If you take this route, avoid using:

- Vapi’s model/provider directly.
- Vapi knowledge bases.
- Vapi workflows or squads.
- Vapi conversation logic.
- Vapi structured extraction.
- Duplicate system prompts and business tools.
- Vapi-side tools, except unavoidable call-control operations such as transfer or hangup.

Your custom LLM endpoint should run Pi and stream its result in the format Vapi expects. Internal Pi tool calls should execute inside your runtime rather than being delegated back to Vapi.

Your Pi session should remain the conversation source of truth. Treat Vapi’s messages and transcripts as channel input and call artifacts—not as authoritative agent memory.

## The remaining Vapi confounding

Using a custom LLM does not turn Vapi into a dumb audio pipe.

Its documentation states that Vapi still owns a proprietary orchestration layer covering:

- Endpointing.
- Interruption detection.
- Noise and background-voice filtering.
- Backchanneling.
- Emotion detection.
- Filler injection.

Some behavior is configurable, especially timing and interruption thresholds, but the orchestration implementation is not replaceable within Vapi. See its [data-flow documentation](https://docs.vapi.ai/security-and-privacy/data-flow) and [voice pipeline configuration](https://docs.vapi.ai/customization/voice-pipeline-configuration).

That means Vapi can still affect:

- Whether a pause becomes a completed user turn.
- Whether “uh-huh” interrupts the assistant.
- Which transcript is sent to Pi.
- When TTS begins.
- How quickly generated speech is cancelled.
- What the caller actually hears.

So your concern about hidden behavior is valid. The question is whether those are behaviors worth owning now.

## Why direct STT and TTS are not sufficient

If you remove Vapi, you also inherit:

- Browser and phone audio transport.
- WebRTC/WebSocket lifecycle.
- Audio resampling and codecs.
- Streaming STT connections.
- Voice activity detection.
- End-of-turn detection.
- Barge-in and TTS cancellation.
- Jitter and reconnect handling.
- TTS chunking and playback queues.
- Echo/noise handling.
- Telephone call control.
- Correlating generated text with speech actually played.

That is a voice pipeline, not merely two API integrations.

Therefore, I would keep these concerns outside the Pi harness even if you eventually own them:

```text
VoiceSessionCoordinator
├── transport
├── STT
├── endpointing
├── interruption
├── Pi InteractiveAgentRuntime
└── TTS
```

The coordinator is not a second agent harness. It is the voice equivalent of your SSE HTTP adapter.

## The hardest correctness issue: interruptions

Suppose Pi generates:

> “Your company was incorporated in Florida on March 14, 2022, and its registered—”

The caller interrupts after “Florida,” but Pi has already persisted the entire answer.

Now the model believes the user heard information they did not hear. This is real conversational drift.

Your voice adapter needs to:

1. Abort the Pi run when the active voice turn is interrupted.
2. Cancel pending TTS.
3. Mark the assistant turn as interrupted.
4. Avoid treating the unheard tail as normal delivered conversation context.

Pi already provides `AbortController` propagation. Vapi provides `user-interrupted`, model-output turn IDs, speech events and some playback timing, although exact spoken-word tracking varies by TTS provider.

This interruption test should be part of any Vapi custom-LLM spike.

## Recommended next step

Build the smallest spike:

1. Configure Vapi with your Node service as its custom LLM.
2. Map each final utterance to the same Pi interactive runtime used by text chat.
3. Keep all prompts, tools, guardrails and sessions in Pi.
4. Stream Pi text back to Vapi for TTS.
5. Test:
   - Normal multi-turn conversation.
   - Pi tool execution.
   - User interruption during generation and speech.
   - Session restoration.
   - Phone and browser using the same session semantics.
   - Stage latency: endpointing, STT, Pi first token, TTS first audio.

If that works, Vapi is just a replaceable voice infrastructure adapter. If it fails specifically around interruption correctness, hidden transcript mutation, latency, or observability, then you have concrete justification to own the voice pipeline.

**My recommendation:** reject Vapi as an agent harness, but test it as the managed voice shell around Pi before building STT/TTS and telephony yourself.
