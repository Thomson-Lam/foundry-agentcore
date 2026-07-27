**Vapi is a middleman, but it is not another LLM when using your custom endpoint.** It is a voice gateway and turn controller sitting outside Pi.

## Exact flow

```text
┌───────────────┐
│ Browser/phone │
└───────┬───────┘
        │ continuous audio
        ▼
┌─────────────────────────────────────┐
│ Vapi                                │
│                                     │
│ 1. Runs streaming STT               │
│ 2. Receives partial transcripts     │
│ 3. Detects pauses/end of speech     │
│ 4. Decides when the user turn ends  │
│ 5. Maintains its conversation view  │
└──────────────────┬──────────────────┘
                   │ once Vapi decides the user finished
                   ▼
┌───────────────────────────────────────────┐
│ POST your Node /chat/completions endpoint │
│                                           │
│ OpenAI-compatible request containing:     │
│ • Conversation messages                   │
│ • Latest transcribed user message         │
│ • Available tools/configuration           │
│ • Call/request metadata                   │
└──────────────────┬────────────────────────┘
                   ▼
┌─────────────────────────────────────┐
│ Your Node adapter                   │
│                                     │
│ Converts request into a Pi turn     │
│ Pi owns reasoning and tool calls    │
└──────────────────┬──────────────────┘
                   │ streamed assistant text
                   ▼
┌─────────────────────────────────────┐
│ Vapi                                │
│                                     │
│ 1. Receives streamed text           │
│ 2. Chunks text for TTS              │
│ 3. Generates and schedules audio    │
│ 4. Handles interruptions/playback   │
└──────────────────┬──────────────────┘
                   │ audio
                   ▼
            Browser/phone
```

## Does Vapi create agent turns?

It creates **voice turn boundaries**, not Pi’s internal ReAct turns.

For example, you say:

> “We operate three locations ... one in Miami ... and, uh ... another in Tampa.”

Vapi decides whether each pause means:

- You are still speaking, so it should wait.
- Your utterance is finished, so it should call Node.
- You are interrupting the assistant.
- You are merely saying “uh-huh” while the assistant continues.

Only after Vapi decides that the utterance is complete does Pi receive a user message.

Pi still controls what happens after that:

```text
Final user utterance
    ↓
Pi model request
    ↓
Pi tool calls
    ↓
Pi guardrails
    ↓
Pi follow-up model requests
    ↓
Final assistant text
```

## Does Vapi send the full conversation?

Typically, yes: the custom LLM request uses an OpenAI-compatible `messages` array containing Vapi’s current view of the conversation, not merely raw audio.

It does this on every completed user turn:

```text
Request 1:
[user: "Hello"]

Request 2:
[user: "Hello"]
[assistant: "How can I help?"]
[user: "I need to answer Item 2"]

Request 3:
[user: "Hello"]
[assistant: "How can I help?"]
[user: "I need to answer Item 2"]
[assistant: "What is the legal entity name?"]
[user: "Sunrise Bowls LLC"]
```

That introduces a design question because Pi already has its own session.

### Option A: Use Vapi’s messages as Pi context

```text
Vapi conversation → Pi request context
```

This is simpler, but Vapi effectively owns the voice conversation transcript. Your Pi session becomes secondary or must copy Vapi’s state.

I would not choose this for your architecture.

### Option B: Keep the Pi session authoritative

```text
Vapi request
    ↓
Extract latest completed user utterance
    ↓
Load Pi session using call/session identity
    ↓
Add only the new utterance
    ↓
Run Pi
```

Vapi still sends its message history, but Node does not blindly use it as agent context. It uses Vapi’s transcript to obtain the latest voice input and uses your Pi session for actual conversation state.

This preserves one reasoning/session system, but you now have two views that must be correlated:

```text
Vapi’s call transcript
Pi’s agent session
```

## Where drift can occur

Suppose Pi returns:

> “Your legal entity is Sunrise Bowls LLC, incorporated in Florida on—”

The caller interrupts after “LLC.”

Vapi knows playback was interrupted and stops the audio. But Pi may already have persisted the entire generated sentence.

Now:

```text
What Pi thinks it said:
"Your legal entity is Sunrise Bowls LLC, incorporated in Florida on March 14..."

What the caller heard:
"Your legal entity is Sunrise Bowls LLC..."
```

Similarly, Vapi may produce backchannels or fillers independently:

```text
Caller hears: "Uh-huh."
Pi generated: nothing
```

This is why Vapi is not merely an STT and TTS API. It participates in the actual conversational experience even though it does not own the reasoning model.

## The precise distinction

```text
Vapi custom LLM approach:

Vapi owns:
• Audio transport
• STT
• User-turn boundaries
• Interruptions
• Spoken-output scheduling
• TTS
• A mirrored conversation view

Pi owns:
• Reasoning
• Tools
• Guardrails
• Business context
• Agent session
```

A fully owned voice coordinator would instead be:

```text
Your Node runtime owns:
• STT stream
• User-turn boundaries
• Interruptions
• Pi reasoning
• Tools
• Session
• TTS stream

Telephony/browser provider owns:
• Raw audio transport
```

So your interpretation is close:

> Vapi does not create a second reasoning agent, but it does create an outer voice-conversation loop around your Pi agent.

If your requirement is merely “one LLM/tool/guardrail harness,” custom LLM works. If your requirement is “Pi and my infrastructure own the entire meaning and lifecycle of every conversation turn,” Vapi’s custom LLM integration still leaves too much control in Vapi.
