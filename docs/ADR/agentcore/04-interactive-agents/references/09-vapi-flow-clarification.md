## User 

confirm this: frontend --> change to voice mode --> Node runtime instantiates context for voice agent --> starts Vapi voice agent to converse directly to frontend --> Vapi agent calls
 tool --> tool runs on Node agent runtime --> returns JSON to frontend --> frontend gets JSON --> renders widget --> user completes widget --> Laravel --> Vapi gets feedback to
 continue.

## Agent 

Yes, with two precise clarifications:

```text
1. Frontend requests voice mode
2. Standalone Node Voice Harness builds the Vapi context
   from the section’s normalized Pi/domain context
3. Harness returns safe Vapi configuration to the frontend
4. Frontend starts the Vapi Web SDK call
5. Vapi converses directly with the frontend over WebRTC

6. Vapi agent decides a widget is needed
7. Vapi invokes the widget tool on the Node Voice Harness
8. Harness validates and persists the tool call/result
9. Harness returns the model-facing tool result to Vapi
10. Vapi emits widget JSON to the frontend as a
    client tool-calls-result message
11. Frontend validates and renders the registered widget

12. User completes the widget
13. Frontend submits it to the type-specific Laravel endpoint
14. Laravel validates, commits domain data, and returns its result
15. Frontend injects Laravel’s result into the active Vapi call
16. Vapi continues the conversation
```

Important qualifications:

- The standalone Voice Harness—not the Pi runtime—hosts Vapi tools and context adaptation.
- Audio travels directly between frontend and Vapi; Node does not proxy audio.
- Laravel never creates or manages the widget.
- Vapi cannot hard-pause after returning the tool result. It enters a soft waiting state and must not advance until the frontend injects Laravel’s response.
