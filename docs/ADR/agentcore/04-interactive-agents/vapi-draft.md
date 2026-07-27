# [Deferred] voice AI integration using Vapi

This is a ditched attempt on trying to use Vapi with the existing harness.

## Integrating Voice AI Rationale 

3 options were considered:

| Option | Verdict |
|---|---|
| Vapi Assistant owns prompts, model, tools and memory | Reject: creates a second agent harness |
| Vapi handles audio/telephony; Pi remains the custom LLM | Best initial approach |
| Own transport, STT, endpointing, interruptions and TTS | Maximum control, but substantial non-agent work |

We should use one single harness instead of another custom harness just for voice AI, which will cause confounds and likely performance and behavior drifts in addition to difficulties on maintaining 2 harnesses for the same tasks.

Proposed flow:

```text
Client audio
    ↓
Vapi transcribes audio and decides the user finished speaking
    ↓
Vapi sends an OpenAI-compatible chat-completion request to Node
    ↓
Node runs your Pi harness, model, tools, and guardrails
    ↓
Node streams the assistant’s text response back to Vapi
    ↓
Vapi converts the text to speech
    ↓
Client receives audio
```

Vapi sends the transcribed user input and conversation context as an LLM request to our Node endpoint, and returns the response. This gives us the smallest time to feature while keeping conversation AI and Vapi without trying to set up our own TTS and STT pipelines.

### Voice AI integration details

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

**This is essentially Vapi as TTS/STT**, but we are using Vapi as a voice shell, where Vapi owns additionally:

- Browser/telephone audio transport.
- End-of-turn detection.
- Interruption and barge-in detection.
- Audio buffering and playback.
- Calling your Node endpoint at the appropriate time.
- Cancelling or discarding speech when interrupted.

> NOTE: Phone calls are not considered.

Vapi therefore acts as a **voice pipeline orchestrator**, not merely two independent STT/TTS API calls. We should not use the following on Vapi, because we are using the same harness:

- Vapi’s model/provider directly.
- Vapi knowledge bases.
- Vapi workflows or squads.
- Vapi conversation logic.
- Vapi structured extraction.
- Duplicate system prompts and business tools.
- Vapi-side tools, except unavoidable call-control operations such as transfer or hangup.

Eventually if we move to our own pipeline, we should keepn the following outside of the Pi harness:

```text
VoiceSessionCoordinator
├── transport
├── STT
├── endpointing
├── interruption
├── Pi InteractiveAgentRuntime
└── TTS
```

Removing Vapi introduces a lot of voice AI technicalities we have to self manage and deal with, which is out of scope for MVP.


