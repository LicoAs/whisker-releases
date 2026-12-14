# Whisker

## A local-first platform for real-time human interpretation

**Product white paper**  
**September 2026**

## Abstract

Whisker is a Windows application for live bilingual interpretation. It turns
spoken conversation into two visible, editable layers: a **Native** transcript
that records what was said and a **Target** translation that helps the
interpreter communicate meaning across languages.

Whisker is built around a local-first principle. Speech recognition, transcript
stability, translation, editing, and session state remain on the user's machine
whenever the selected workflow allows it. Cloud providers are optional,
explicitly selected capabilities rather than invisible dependencies.

This architecture addresses a practical problem: live interpretation is not
just speech-to-text. It is a human-in-the-loop workflow that must expose
uncertainty, preserve speaker intent, support correction, recover from runtime
failures, and keep the interpreter in control of the conversation.

This paper presents Whisker's product principles, system architecture, runtime
boundaries, privacy model, reliability model, and commercial distribution model.

> This paper describes the Whisker product and its operating model. It is not a
> substitute for the End User License Agreement, privacy policy, or the terms
> of any third-party provider.

---

## 1. The problem

Most speech interfaces optimize for a single output: a transcript, a command,
or a translated sentence. Live interpretation is different. The interpreter
needs to see the original speech, understand how confidently the system has
resolved it, decide who is speaking to whom, and correct the displayed result
without losing the flow of the call.

Four constraints make this difficult:

1. **Latency:** useful text must appear while the conversation is still moving.
2. **Uncertainty:** partial speech must evolve without looking like confirmed
   speech.
3. **Human ownership:** the interpreter, not an automatic language guess,
   decides whether a turn belongs to the Client or the LEP channel.
4. **Operational continuity:** a provider reconnect, a temporary outage, or a
   configuration change must not destroy the active call.

Whisker treats these constraints as one product problem. Recognition,
translation, editing, routing, and recovery are designed as cooperating
boundaries rather than as a single opaque AI request.

---

## 2. The Whisker thesis

Whisker is built on five product principles.

### 2.1 Interpretation should be local by default

Audio and transcript data should remain on the user's machine whenever local
processing is sufficient. Local processing reduces dependency on connectivity,
keeps the primary workflow available offline, and gives the interpreter a
clearer understanding of where session data goes.

### 2.2 Cloud should be opt-in and capability-driven

Cloud transcription is valuable when a provider supplies a capability the user
needs, such as a particular language, diarization behavior, or operational
quality. Whisker therefore models Cloud as an explicit provider selection, not
as a hidden fallback that silently moves audio to a remote service.

### 2.3 A transcript is a working surface, not a sacred artifact

The interpreter must be able to correct Native text and Target text directly.
Corrections are part of the workflow: Native edits can become the canonical
source for subsequent Target regeneration, while Target edits remain visible
without changing who owns the underlying audio or transcript.

### 2.4 Boundaries are product features

Whisker makes important boundaries explicit:

- audio capture versus transcription;
- provisional recognition versus confirmed transcript;
- Native text versus Target translation;
- local processing versus Cloud processing;
- provider credentials versus live session content;
- commercial authorization versus realtime interpretation.

These boundaries make the system easier to reason about and safer to evolve.

### 2.5 The human remains the authority on meaning

Language detection and speaker diarization can provide evidence. They do not
automatically decide Client/LEP ownership, rewrite the interpreter's routing,
or turn a temporary recognition result into a final statement. Whisker gives
the interpreter the final operational controls.

---

## 3. Product workflow

The core workflow is organized around a call and two participants:

```text
                    ┌─────────────────────────┐
                    │       Live audio         │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │ Capture and source       │
                    │ selection                 │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────▼──────────────────┐
              │ Local ASR or explicitly selected     │
              │ Cloud provider                       │
              └──────────────────┬──────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │ Confirmed Native        │
                    │ transcript               │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │ Local or provider-owned  │
                    │ Target translation       │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────▼──────────────────┐
              │ Interpreter workspace               │
              │ Client / LEP × Native / Target      │
              └─────────────────────────────────────┘
```

The workspace separates two concepts that are often conflated:

- **Native** is the system's best representation of the spoken language.
- **Target** is the translation used to support the interpreting workflow.

Both panes are editable. A manual correction is not treated as an error to be
discarded; it is a deliberate human decision that the interface preserves.

---

## 4. System architecture

Whisker is a Windows desktop application built around cooperating local runtime
components.

### 4.1 Windows shell and Native Host

The desktop shell is a Windows Forms application using WebView2 for the
interface. A dedicated Native Host owns product capabilities that should not be
exposed as ordinary browser state, including local process control, capture,
settings, model management, update behavior, and licensing boundaries.

The UI communicates through an explicit native bridge. This keeps the visual
workspace flexible while preserving a controlled boundary to the operating
system and local runtimes.

### 4.2 Audio capture

Whisker supports system and application audio sources through Windows capture
paths, including loopback scenarios. Capture is isolated from the transcription
provider so that a session can preserve its product identity while changing
the selected processing capability.

The capture layer supplies normalized audio frames to the selected ASR path.
It does not decide how text is routed between Client and LEP, and it does not
own translation state.

### 4.3 Local ASR

The Local path uses a native whisper.cpp runtime with Vulkan acceleration where
the qualified hardware path is available. Silero VAD and Whisker-specific
stability logic help determine when speech is active, when a boundary is
credible, and when a provisional result can become confirmed.

The Local path is designed to keep the realtime call usable without a live
Whisker server. Models can be installed and managed locally, subject to the
model's own license and provenance.

### 4.4 Cloud ASR

Cloud is represented by a provider-neutral registry and session contract. The
The product supports Soniox, Deepgram, and Speechmatics, with capability
differences kept behind the provider boundary.

Cloud sessions are explicitly created and destroyed. Hold can close a
provider session so that paid streaming stops; Resume can create a fresh
provider session without creating a new Whisker call. This preserves the
product-level call lifecycle while acknowledging that provider-session state
may not survive reconnection.

### 4.5 Confirmed Transcript

The Confirmed Transcript boundary separates evolving recognition from text that
the rest of the workflow may treat as stable. It prevents downstream
translation and presentation logic from depending on every transient ASR
update.

This boundary also gives Whisker a place to express the difference between:

- audio that is currently being recognized;
- provisional text that may still change;
- confirmed text that can be edited and translated;
- human corrections that become part of the working record.

### 4.6 Local translation

The default local Target path uses an asynchronous CTranslate2 worker. It is
architecturally separate from ASR: translation must never block recognition,
rewrite Native text, or change speaker ownership.

The product supports English → Spanish for Client and Spanish → English for
LEP. Translation uses accumulated context when rebuilding Target output, while
stale asynchronous results are rejected so an older result cannot overwrite a
newer edit.

### 4.7 Provider-native translation

Some Cloud providers can own Target translation for a specific Cloud session.
Whisker allows this only when the capability is explicitly selected and keeps
the ownership visible. Provider-native translation does not change Native
ownership or silently replace the local translator for unrelated sessions.

### 4.8 Scripts and Presets

The Tools surface provides an ephemeral Script window and persistent visual-aid
Presets. These features support the interpreter's preparation and presentation
workflow without becoming a second source of ASR or routing truth.

---

## 5. Reliability and recovery

Realtime interpretation fails in recognizable ways: speech may end with a
short tail, a provider may send a partial update, a call may be held, a device
may disappear, or a translation result may arrive late. Whisker addresses
these cases with explicit state and recovery rules.

### 5.1 Boundary-aware recognition

Voice activity, trailing silence, stability, and transcript boundaries are
handled as separate signals. No single signal is assumed to perfectly describe
the end of a turn.

### 5.2 Confirm-before-propagate

The system does not treat every live update as a final sentence. Confirmed text
is the stable handoff point to translation and downstream presentation.

### 5.3 Session continuity

Hold, Resume, and End Call are call-level lifecycle operations. A provider
reconnection does not create a new Whisker call, while a new provider session
is allowed to rediscover provider-specific state such as diarization identity.

### 5.4 Safe asynchronous work

Local translation runs asynchronously and rejects stale results. A slower
worker cannot overwrite a newer Native edit or a more recent Target state.

### 5.5 Active-call safety

Update checks and licensing changes must not interrupt an already-running call.
Authorization is enforced at the next appropriate call boundary rather than
turning a mid-call network event into a sudden loss of conversation state.

---

## 6. Privacy model

Whisker separates processing location from product authorization.

### Local path

When Local transcription and translation are selected, the primary audio,
transcript, and translation workflow stays on the Windows machine. The local
runtime does not require a Whisker-hosted interpretation session.

### Cloud path

When Cloud is explicitly selected, captured audio is sent to the selected
provider according to that provider's service and privacy terms. Provider
credentials are isolated from the ordinary WebView UI and stored using the
appropriate local protection boundaries.

### Licensing path

The separate Whisker Licensing Service exists to authorize commercial use. It
does not need call audio, Native transcript, Target translation, Script
content, Preset content, or Cloud ASR credentials. Its commercial state is
limited to what is needed for entitlement, device authorization, signed leases,
purchase lifecycle, support transfers, and related audit records.

This separation is central to the product design: a commercial licensing
service should not become an accidental telemetry or interpretation backend.

---

## 7. Commercial distribution model

Whisker is distributed as a commercial Windows product.

### Product entitlement

The commercial product offer is:

| Item | Product offer |
| --- | --- |
| Regular license | Price TBA; perpetual |
| Founders Edition | Price TBA for the first 50 licenses |
| Trial | 7 days |
| Active devices | One Windows PC per paid entitlement |
| Offline paid authorization | 72-hour signed lease |
| Device transfer | Support-driven; normal 7-day cooldown |

Creem is the Merchant of Record and upstream purchase/license-key source.
Whisker Licensing Service owns entitlement, device, transfer, refund, and
signed-lease authority. The Native Host is the customer-side boundary that
integrates this authorization into the application.

### Source and binary licensing

Whisker-original source code is proprietary and remains private. Official
Windows binaries are licensed under a separate EULA. Code inherited from
WhisperLive and other third-party components retain their respective upstream
licenses and notices.

This split is necessary because a source license and a product entitlement are
different things:

- the source terms define what may be done with Whisker-original code;
- the EULA defines how an official binary may be used;
- the licensing service enforces the purchased entitlement and device state;
- upstream licenses define rights for components Whisker did not create.

---

## 8. Product capabilities

Whisker brings together the capabilities required for a complete interpreting
workflow:

- real-time local speech recognition with Vulkan-accelerated whisper.cpp;
- optional Cloud transcription through a provider-neutral session model;
- live Native transcript and Target translation in one workspace;
- explicit Client and LEP routing controlled by the interpreter;
- editable Native and Target text with context-aware regeneration;
- local English ↔ Spanish translation through CTranslate2;
- optional provider-native translation when a selected Cloud provider supports
  it;
- speaker diarization and dynamic speaker controls where supported;
- Script and Preset tools for interpreter preparation and visual aids;
- Hold, Resume, End Call, Clear, Undo, and call-safe recovery behavior; and
- local model management, diagnostics, updates, and commercial authorization
  integrated into the Windows application.

These capabilities are presented as one product surface rather than as a set
of disconnected model demos. The interpreter can move from audio to confirmed
text, translation, correction, and delivery without changing tools or losing
ownership of the conversation.

---

## 9. Product operating model

Whisker is designed to be understandable at the moment it matters. The
interpreter can identify:

- where audio is being processed;
- which provider owns the current transcription session;
- which text is provisional, confirmed, or manually corrected;
- who owns the Client and LEP channels;
- whether Target translation is local or provider-native; and
- which product authorization state applies to the next call.

The application keeps live interpretation, Cloud-provider sessions, updates,
and commercial authorization as separate operational concerns. A change in one
boundary should not silently rewrite the others.

---

## 10. Conclusion

Whisker is a local-first interpretation system designed around the reality of
human work. Its architecture treats recognition as provisional, confirmation
as a meaningful boundary, translation as an independent asynchronous service,
and editing as a first-class part of interpretation.

The result is a workflow in which the interpreter can see what the system heard,
correct what it got wrong, decide who owns the turn, and continue a call when a
provider or network path changes. Local processing protects control and
privacy; Cloud capabilities remain explicit options; the licensing control
plane remains separate from live content.

Whisker's central promise is therefore architectural rather than cosmetic:

> **The system assists the interpreter without taking ownership of the
> conversation.**

---

## Further reading

- [`QUICK_START.md`](QUICK_START.md)
- [`USER_GUIDE.md`](USER_GUIDE.md)
- [`FAQ.md`](FAQ.md)
- [`PROVIDERS.md`](PROVIDERS.md)
- [`Privacy Policy`](../PRIVACY_POLICY.md)
- [`End User License Agreement`](../EULA.md)
