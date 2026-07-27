You’re right. Drop Vapi entirely. It adds an unwanted conversation controller when you only need audio conversion and transport.

## Direct architecture

```text
Browser microphone
        │ audio frames
        ▼
┌─────────────────────────────┐
│ Node VoiceSessionCoordinator│
│                             │
│ • Audio transport           │
│ • STT connection            │
│ • Turn detection            │
│ • TTS connection            │
│ • Playback cancellation     │
└──────────────┬──────────────┘
               │ final transcript
               ▼
┌─────────────────────────────┐
│ Existing Pi agent runtime   │
│                             │
│ • Same prompt               │
│ • Same session              │
│ • Same tools                │
│ • Same guardrails           │
│ • Same Laravel boundary     │
└──────────────┬──────────────┘
               │ text deltas
               ├──────────────────────► Chat UI
               │
               ▼
┌─────────────────────────────┐
│ TTS provider                │
│                             │
│ Exact same assistant text   │
│ displayed in the chat       │
└──────────────┬──────────────┘
               │ audio frames
               ▼
         Browser playback
```

There is one assistant response. The exact text displayed in the UI is sent to TTS. No separate voice prompt, model, memory, fillers, or backchannels.

## Browser implementation

### 1. Audio transport

Use one authenticated WebSocket between the browser and Node.

The browser:

- Captures microphone audio with `getUserMedia`.
- Processes it with `AudioWorklet`.
- Sends PCM or Opus frames to Node.
- Receives synthesized audio frames from Node.
- Plays them through Web Audio.

The WebSocket also carries small control events:

- Listening started/stopped.
- Partial/final transcript.
- Assistant speaking.
- Interrupt.
- Turn completed.
- Errors.

Do not put STT or TTS API keys in the browser.

### 2. Streaming STT

Node opens one streaming STT connection per active voice session and forwards microphone frames to it.

Possible providers:

| Provider | Reason to consider |
|---|---|
| Deepgram | Mature streaming STT and endpointing |
| AssemblyAI | Streaming transcription and turn detection |
| Speechmatics | Strong multilingual transcription |
| OpenAI transcription | Fewer vendors if already using OpenAI |
| Self-hosted Whisper/faster-whisper | Maximum ownership, more operations and usually worse realtime simplicity |

Start with provider endpointing plus a basic silence timeout. Do not build semantic turn detection initially.

```text
Audio
  → partial transcript events for UI
  → provider reports final/speech-end
  → finalized utterance sent to Pi
```

Only finalized user speech enters the Pi session. Partial transcripts are temporary UI data.

### 3. Run the existing Pi agent

The finalized transcript becomes a normal user message:

```text
STT final transcript
    → agent.prompt(...)
    → same interactive ReAct loop
```

Voice does not receive its own agent implementation. A voice session is simply another transport for the existing interactive runtime.

A small channel hint can tell the existing agent to:

- Prefer concise, speakable answers.
- Avoid Markdown that sounds unnatural.
- Read numbers or abbreviations clearly.

That is context configuration, not another harness.

### 4. Streaming TTS

Subscribe to Pi’s text deltas. Accumulate them into short speakable chunks and send each chunk to the TTS provider.

Do not send one token at a time. Flush on:

- Sentence-ending punctuation.
- A suitable phrase boundary.
- A small maximum buffering delay.

Possible TTS providers:

| Provider | Reason to consider |
|---|---|
| Cartesia | Low-latency streaming voice |
| ElevenLabs | Strong voice quality and voice selection |
| Deepgram Aura | One vendor for STT and TTS |
| OpenAI TTS | Simpler vendor consolidation |
| Piper/Kokoro or another self-hosted model | Full ownership, additional infrastructure |

The frontend displays the same accumulated text that Node sends to TTS.

## Interruption handling

This is the only genuinely tricky part that cannot be skipped.

When the user begins speaking while audio is playing:

```text
Browser detects microphone activity
    ↓
Send interrupt to Node immediately
    ↓
Clear browser playback queue
    ↓
Abort current TTS request
    ↓
Abort Pi generation with AbortController
    ↓
Begin transcribing the new utterance
```

Start with simple voice-activity detection. It does not need to understand whether the user said “uh-huh.” Treat speech during assistant playback as an interruption until actual use shows that this is too aggressive.

Track which audio chunks the browser has started playing. This lets the session distinguish a completed response from an interrupted response. Do not pretend the user heard the unplayed tail.

## Session persistence

Use the same Pi conversation session as text chat:

```text
User transcript
Assistant generated text
Interruption marker, when applicable
Next user transcript
```

Audio does not need to be part of model context. Recordings are optional and separate.

The transcript is the shared representation between text and voice, so users can switch channels without changing agents.

## Phone calls

Add telephone support later through a media transport provider:

```text
Telephone
    ↓
Twilio Media Streams / Telnyx media streaming
    ↓
Codec adapter
    ↓
Same Node VoiceSessionCoordinator
    ↓
Same STT → Pi → TTS pipeline
```

Only the transport and codec differ:

```text
Browser: WebSocket + browser audio
Phone: telephony media stream + μ-law/PCM conversion
```

Everything after audio normalization is shared.

## Recommended starting stack

For the shortest implementation:

```text
Browser AudioWorklet
→ Node WebSocket
→ Deepgram streaming STT
→ existing Pi runtime
→ Cartesia or Deepgram streaming TTS
→ Node WebSocket
→ browser playback
```

Use Deepgram for both STT and TTS if reducing integrations matters more than selecting the ideal voice. Use Cartesia or ElevenLabs if TTS quality or latency proves materially better.

Skip for now:

- Vapi.
- Speech-to-speech models.
- Semantic endpointing models.
- Generated backchannels and fillers.
- Recording.
- Self-hosted speech models.
- Telephone support until browser voice is working.

Add each only after the basic pipeline exposes a real deficiency.
