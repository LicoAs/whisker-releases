# Interpreter Mode

Interpreter Mode is Whisker's primary professional workflow.

It is designed for interpreters who need a fast visual memory aid while listening, switching between participants, interpreting, and managing bilingual conversation in real time.

Whisker is not intended to replace the interpreter or act as a permanent conversation archive.

Its purpose is:

> **Keep useful spoken information visible without getting in the interpreter's way.**

For internal engine design, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

For the development path toward 1.0, see [`../ROADMAP.md`](../ROADMAP.md).

---

# 1. Workspace

Interpreter Mode is organized around two speaker channels:

- **Client**
- **LEP**

Each channel contains two panes:

- **Native**
- **Target**

Conceptually:

```text
┌─────────────────────────┬─────────────────────────┐
│         CLIENT          │           LEP           │
├─────────────────────────┼─────────────────────────┤
│         Native          │         Native          │
│                         │                         │
├─────────────────────────┼─────────────────────────┤
│         Target          │         Target          │
│                         │                         │
└─────────────────────────┴─────────────────────────┘
```

The current default language directions are:

| Channel | Native | Target |
| --- | --- | --- |
| Client | English | Spanish |
| LEP | Spanish | English |

Speaker ownership is controlled manually by the interpreter.

---

# 2. Interpreter-first interaction

Interpreter Mode is designed around a small number of frequent actions.

During a normal call, the interpreter mainly needs to:

- select Client
- select LEP
- clear the working content for the current side
- review earlier transcript content
- return immediately to the live bottom
- undo an accidental Clear
- start or end a call

The default keyboard workflow is therefore centered around the arrow keys.

The objective is to minimize hand movement and avoid unnecessary UI interaction during live interpreting.

---

# 3. Manual speaker routing

Whisker deliberately separates:

- **speaker identity**
- **detected language**

They are not the same thing.

A Client speaking primarily English may say:

- a Spanish name
- an address
- bilingual terminology
- a quoted Spanish phrase
- a medical term from another language

Likewise, an LEP speaking primarily Spanish may temporarily use English.

Whisker therefore does not automatically change Client / LEP ownership based on detected language.

The interpreter remains the source of truth for speaker identity.

---

# 4. Selecting Client and LEP

The default routing controls are:

```text
←  Client
→  LEP
```

If LEP is currently active:

```text
←
```

switches to Client.

If Client is currently active:

```text
→
```

switches to LEP.

The selected channel stays active until the interpreter explicitly changes it.

Whisker does not automatically switch channels after an utterance ends.

---

# 5. Repeating the active channel key

The same routing keys also define the normal channel Clear workflow.

If Client is already selected:

```text
←
```

again means:

> **Clear Client.**

If LEP is already selected:

```text
→
```

again means:

> **Clear LEP.**

Conceptually:

```text
LEP active
   │
   └── ← ──► Client active
                 │
                 └── ← again ──► Clear Client
```

and:

```text
Client active
   │
   └── → ──► LEP active
                 │
                 └── → again ──► Clear LEP
```

This keeps normal speaker routing and clearing inside the same two-key workflow.

---

# 6. Why Clear uses the routing key

The left and right keys represent the two conversational sides.

Pressing a direction once means:

> **Work on this side.**

Pressing the same direction while that side is already active means:

> **I am finished with the visible working content for this side.**

This avoids requiring another frequently used key.

The normal workflow can therefore remain centered around:

```text
← Client
→ LEP
```

---

# 7. Channel Clear

A normal keyboard Clear affects only the selected speaker channel.

For that channel it should remove:

- confirmed Native text
- provisional Native text
- Target translation
- transient translation state associated with that content
- in-flight results that belong to the cleared content

The opposite speaker channel remains untouched.

The cleared channel remains selected.

Before clearing, Whisker stores the state required for one Undo operation.

---

# 8. Clear is not a session boundary

Clearing a channel does not end the current call.

The interpreter may clear Client or LEP repeatedly throughout a session while the call remains active.

This is different from:

- **New Call**
- **End Call**

which are hard session boundaries.

---

# 9. Audio-time routing

Transcription does not always appear at exactly the same moment the speech occurs.

Inference, buffering, and UI interaction are asynchronous.

Whisker therefore does not simply route a transcript according to whichever channel happens to be selected when the result reaches the interface.

Channel changes are associated with the audio timeline.

Conceptually:

```text
Client speaking
      │
      ├── audio belongs to Client
      │
interpreter presses →
      │
      ▼
LEP becomes active
```

The Client speech already being processed should remain assigned to Client.

New LEP speech should belong to LEP.

---

# 10. Provisional channel locking

A provisional segment may evolve across multiple inference updates.

Whisker preserves that segment's speaker ownership while it evolves.

It should not jump between Client and LEP simply because the active channel changed after the speech occurred.

This makes manual routing predictable even when inference latency is present.

---

# 11. Native transcription

The **Native** pane contains Whisker's speech-recognition output.

Native text has two visible states:

- **gray**
- **white**

These states represent different levels of commitment.

---

# 12. Gray — provisional

Gray text is provisional.

It represents Whisker's current best hypothesis while additional evidence may still arrive.

Gray text may change because of:

- more audio
- repeated inference
- language resolution
- timestamp changes
- stability decisions
- short-tail recovery
- pre-white protection
- Boundary Arbiter correction

Gray should appear quickly.

It is useful immediately, but it is not yet permanent.

---

# 13. White — confirmed

White text represents confirmed Native transcription.

Once text becomes white:

> **Automatic ASR, boundary, and stability logic may not rewrite it.**

Later inference may change gray text that follows it.

Deliberate human correction is different: confirmed white Native text is directly editable by the interpreter, and that manual edit becomes the current canonical visible Native source.

This distinction is one of the most important guarantees in Interpreter Mode.

---

# 14. Why confirmed text is immutable

Interpreters often stop visually monitoring information once it has been read.

If previously confirmed content could silently change afterward, the interpreter could no longer trust what was already seen.

Whisker therefore forces automatic streaming correction to happen before confirmation whenever possible.

Once information becomes white, automatic ASR moves forward.

## Direct Native editing

Confirmed white Native text remains directly editable as an explicit human correction path.

In manual single-focus routing, the first click on an inactive Native pane only activates that Client / LEP channel; a second click can place the caret and edit. This preserves arrow-key routing instead of letting an accidental first click steal keyboard focus.

Provisional gray text is not directly editable.

Manual Native correction updates the source used by Target translation and is protected from stale delayed ASR / translation results.

---

# 15. Confirmation does not require a complete sentence

Whisker is a streaming interpreting tool rather than an offline document transcriber.

A speaker may pause:

- mid-sentence
- before a number
- while recalling information
- before answering
- while reading an address
- while thinking

Stable speech may therefore become confirmed even when the phrase is grammatically incomplete.

Confirmation is driven by speech and stability evidence rather than sentence completion.

The goal is:

> **Keep gray latency short without confirming unstable text unnecessarily.**

---

# 16. Boundary handling

Short pauses create difficult streaming boundaries.

Overlapping inference windows can produce:

- repeated words
- repeated phrases
- missing first words
- unstable boundaries
- incomplete short tails

Whisker contains dedicated boundary logic to reduce these problems.

The central restriction is:

> **Boundary correction may modify gray text only.**

Previously confirmed white text cannot be rewritten.

---

# 17. Client Native

The Client Native pane contains speech assigned to the Client channel.

The expected primary language is English.

Temporary Spanish speech does not automatically change channel ownership.

Speaker routing remains manual.

---

# 18. LEP Native

The LEP Native pane contains speech assigned to the LEP channel.

The expected primary language is Spanish.

Temporary English speech does not automatically change channel ownership.

---

# 19. Same-language speech

The two participants are not required to speak different languages at every moment.

If either speaker temporarily uses the other language:

- speech remains in the manually selected speaker channel
- Whisker does not automatically reroute it
- the interpreter decides whether interpretation is required

This is important for real bilingual conversations.

---

# 20. Target translation

Each channel also contains a **Target** pane.

The current default directions are:

```text
Client Native
English
   │
   ▼
Spanish Target
```

and:

```text
LEP Native
Spanish
   │
   ▼
English Target
```

Target belongs to the Translator.

It is separate from Native transcription.

---

# 21. Translation uses confirmed Native text

Whisker's normal translation path starts from confirmed Native content.

Conceptually:

```text
Speech
  │
  ▼
Native gray
  │
  ▼
Native white
  │
  ▼
Translator
  │
  ▼
Target
```

Provisional gray hypotheses are not treated as permanent translation input.

---

# 22. Native and Target follow different rules

Native white and Target deliberately behave differently.

## Native white

Immutable.

## Target

Mutable.

As more confirmed Native context becomes available, Whisker may regenerate the translation and replace an earlier Target result.

This allows translation quality to improve as context grows.

## Direct Target editing

Target is directly editable during an active call and while the call is on Hold.

A deliberate Target edit updates the current visible Target state. Clicking or editing Target does not activate another Native channel and does not change ASR routing.

Because Target remains derived/revisable state, a later local or provider translation may replace the manual Target text when newer confirmed Native context produces a new Target result.

---

# 23. Context-aware translation

A short phrase may be ambiguous when translated alone.

Additional confirmed context may clarify:

- pronouns
- terminology
- grammatical role
- intent
- medical phrasing
- incomplete thoughts
- relationships between adjacent turns

Whisker can therefore retranslate accumulated confirmed Native content instead of permanently locking each small fragment independently.

---

# 24. Translation is asynchronous

Translation must never block speech recognition.

Conceptually:

```text
                   ┌──► Native
                   │
Audio ──► ASR ─────┤
                   │
                   └──► Confirmed Native
                              │
                              ▼
                          Translator
                              │
                              ▼
                            Target
```

If translation is slow:

> **Native continues.**

If translation fails:

> **Native continues.**

If a translation result becomes outdated:

> **It must not overwrite newer state.**

---

# 25. Translation refresh

Each Target pane can provide a manual refresh action.

Refresh regenerates the translation from the current confirmed Native source for that channel.

It can be useful when:

- more context has accumulated
- the interpreter wants another translation
- a previous translation was unsatisfactory

Refreshing Target never modifies Native transcription.

---

# 26. Hiding Target

Target can be collapsed independently for Client and LEP.

This gives the interpreter more screen space for Native text when translation is not needed.

Target visibility affects presentation only.

It does not change:

- speaker ownership
- Native content
- confirmed state
- translation ownership

Translation may continue independently from whether Target is currently visible.

---

# 27. Resizing Native and Target

The vertical space allocated to Native and Target can be adjusted independently in each column.

For example:

```text
Mostly Native
┌──────────────┐
│              │
│    Native    │
│              │
│              │
├──────────────┤
│    Target    │
└──────────────┘
```

or:

```text
Balanced
┌──────────────┐
│    Native    │
│              │
├──────────────┤
│    Target    │
│              │
└──────────────┘
```

Resizing never changes transcript state or speaker routing.

---

# 28. Auto-scroll

Interpreter Mode normally follows the live transcript automatically.

As new speech appears, the view should remain near the most recent content.

However, the interpreter may scroll upward to review something said earlier.

When this happens, Whisker should not immediately force the view back to the bottom.

Manual review temporarily suspends normal auto-scroll.

---

# 29. Return to live

The Down Arrow is reserved for returning to the live transcript.

```text
↓
```

It should:

1. jump to the bottom of the transcript
2. resume normal auto-scroll behavior

The Down Arrow does **not** clear text.

Its meaning is purely navigational:

> **Return to live.**

---

# 30. Why Down Arrow is navigation

The horizontal directions represent the two speakers.

The vertical direction represents movement through transcript history.

The resulting model is:

```text
← / →   speaker routing and channel Clear

↓       return to live / resume auto-scroll

Alt + ↑ deliberate Undo
```

This keeps transcript navigation and destructive operations conceptually distinct.

---

# 31. Undo

Undo exists specifically to recover from the most recent Clear.

The default shortcut is:

```text
Alt + ↑
```

Undo is intentionally different from normal routing.

Routing and clearing are frequent workflow actions.

Undo is a recovery operation and should require a deliberate gesture.

---

# 32. Undo ergonomics

`Alt + ↑` is intentionally a two-handed action.

The intended gesture uses:

- left Alt with the left hand
- Up Arrow with the right hand

This deliberately breaks the normal routing / Clear rhythm.

Undo should not be something the interpreter can trigger accidentally while operating the normal one-handed speaker controls.

---

# 33. Undo semantics

Whisker stores one in-memory Clear snapshot.

If the interpreter clears a channel, new speech appears, and Undo is then used:

> **The post-Clear state is discarded and the saved pre-Clear state is restored.**

Whisker does not merge both states.

Conceptually:

```text
Before Clear
     │
     ▼
 snapshot
     │
   Clear
     │
     ▼
new speech appears
     │
  Alt + ↑
     │
     ▼
restore snapshot
```

The result is deterministic.

---

# 34. One-level Undo

Whisker does not maintain a full edit history.

Only the most recent Clear snapshot is retained.

A later Clear replaces the previous snapshot.

New Call and End Call destroy the previous recovery state.

Undo is intended as immediate recovery from an accidental Clear rather than as document editing history.

---

# 35. Default keyboard workflow

The intended default controls are:

| Action | Default control |
| --- | --- |
| Select Client | `←` |
| Clear Client when already active | `←` again |
| Select LEP | `→` |
| Clear LEP when already active | `→` again |
| Return to live / resume auto-scroll | `↓` |
| Undo most recent Clear | `Alt + ↑` |

These defaults are designed for fast interpreter use with minimal interruption.

---

# 36. Configurable controls

The default workflow should remain simple, but it should not become a permanent hardcoded restriction.

Future configuration may allow users to customize:

- Client routing
- LEP routing
- channel Clear
- Undo
- return-to-live
- session controls
- mouse alternatives
- optional global hotkeys

The default arrow-key workflow should remain available without requiring configuration.

---

# 37. Current keyboard implementation

The current development build supports:

```text
←        Select Client
← again  Clear Client when Client is active

→        Select LEP
→ again  Clear LEP when LEP is active

Alt + ↑  Undo
```

Channel Clear affects only the active speaker side.

The opposite channel remains untouched, and one channel-scoped Undo snapshot is retained for recovery.

The current interface also supports speaker selection by clicking the corresponding column.

The current development build also supports:

```text
↓
    └── Jump the selected channel's Native and Target panes to the live bottom
```

`↓` affects only the currently selected channel.

The opposite channel keeps its existing scroll position so the interpreter can leave older text visible there for reference.

Auto-follow is derived from each pane's actual scroll position. Scrolling upward pauses follow for that pane; returning to the live edge manually, or pressing `↓` while its channel is selected, resumes live following without a separate persistent scroll mode.

---

# 38. Mouse controls

The current interface also provides mouse interaction for:

- Client selection
- LEP selection
- New Call
- Clear
- End Call
- Target collapse / expansion
- translation refresh
- Native / Target resizing

Mouse controls provide an alternative to the keyboard.

The keyboard workflow is intended to remain the fastest normal operating path.

## Tools, Script, and Presets

Interpreter Mode also exposes a **Tools** menu.

Current Tools behavior includes:

- transcript display font and size
- an ephemeral per-call **Script** popup
- persistent user-editable **Presets**

Script text is stored only for the current call/session and is reset at hard call boundaries. It is a visual reference surface, not an ASR routing destination, and it does not automatically enter Native or Target.

Presets are persistent visual aids. Default entries include Opening, Closing, and Hold time policy; users can create, edit, delete, open, and reposition additional preset windows. Presets do not become transcript content or translation input automatically.

---

# 39. Session lifecycle

Interpreter Mode has two main session states:

```text
STANDBY
   │
   │ New Call
   ▼
 ACTIVE
   │
   │ End Call
   ▼
STANDBY
```

Whisker starts in Standby.

---

# 40. Standby

Standby means:

> **There is no active interpreting call.**

The interface should make this state visually obvious.

Session content should not be mistaken for live information while Whisker is in Standby.

---

# 41. New Call

**New Call** creates a clean interpreting session.

It is a hard session boundary.

New Call should:

- enter Active mode
- clear Client Native
- clear Client Target
- clear LEP Native
- clear LEP Target
- clear transient ASR state
- clear translation context
- clear Undo state
- invalidate stale asynchronous results
- reset routing to Client
- begin the new call from a clean state

From Standby, the large New Call control starts a session immediately.

While a call is already active, the top-bar New Call control is the fast path for back-to-back calls:

```text
ACTIVE CALL A
     │
     │ New Call twice
     ▼
ACTIVE CALL B
```

It resets the current session and immediately begins a clean new one without forcing an intermediate Standby step.

Because that action destroys the current working session, active-session New Call uses the same deliberate two-click confirmation pattern as End Call.

Its armed state uses the normal Whisker accent rather than the destructive End Call color so the two actions remain visually distinct.

Arming New Call disarms End Call, and arming End Call disarms New Call. Only one destructive session action can be waiting for confirmation at a time.

No browser confirmation dialog is used.

## Hold / Resume

Hold pauses the current Whisker call without turning it into a new call.

While held:

- confirmed Native and Target remain visible
- provisional Native tail is intentionally discarded at the Hold boundary
- Native editing is disabled
- the Hold button becomes Resume
- elapsed hold time is shown

Local Hold stops ASR delivery. Cloud Hold closes the current provider session so billable streaming stops. Resume preserves the Whisker call state and opens a fresh provider session when Cloud transcription is selected.

Late provider tail after Hold is not required to be recovered into the visible transcript; Hold is intentionally a hard ASR/provider boundary.

---

# 42. Active session

While a call is active:

- Client or LEP may be selected
- Native transcription may arrive
- Target translation may run
- channels may be cleared
- Undo may be used
- transcript history may be reviewed
- the interpreter may return to live with `↓`
- End Call is available

The UI should clearly indicate:

- that the session is live
- which speaker channel is active

---

# 43. End Call

**End Call** is a hard destructive session boundary.

It should:

- end the current session
- clear Client content
- clear LEP content
- clear Target state
- clear transient context
- clear Undo state
- invalidate stale asynchronous work
- reset routing
- return Whisker to Standby

Because this action destroys the active working session, the button uses a deliberate two-click confirmation instead of a modal dialog.

On the first click:

- End Call becomes visibly armed
- the button changes to its armed visual state
- a short confirmation window begins

A second click while the button is armed ends the call.

If the second click does not happen within the confirmation window, the button automatically returns to its normal state and the session remains active.

No browser confirmation dialog is used.

---

# 44. Why session boundaries are destructive

Whisker is designed as an ephemeral interpreting aid.

It is not intended to preserve conversation history between calls.

Hard boundaries help prevent:

- previous-client information appearing in a new call
- stale translations appearing later
- old context influencing new speech
- accidental carry-over of sensitive information

---

# 45. Paragraph separation

When confirmed turns occur across different speaker ownership periods, Whisker preserves visible separation between them.

This makes conversational structure easier to scan.

Translation should preserve meaningful turn boundaries when regenerating Target.

---

# 46. Window lifecycle

The Interpreter Mode window and Whisker Engine are separate responsibilities.

Closing the visible Interpreter Mode window does not inherently mean:

> **Shut down Whisker Engine.**

The interface may be reopened while the local runtime remains available.

When reopened, it should reflect the actual current runtime and session state rather than creating a duplicate independent session.

The reopened window may reset its UI routing selection to Client by default; that UI default must not alter ownership of audio or transcript content that already belongs to the active session.

---

# 47. Startup behavior

Whisker opens in Standby rather than immediately behaving as though a call were active.

This creates an explicit distinction between:

- application running
- interpreting session running

A call begins through **New Call**.

---

# 48. Interpreter Mode and translation ownership

Native and Target remain strictly separated.

```text
Whisker Engine
     │
     ▼
   Native
     │
     ▼
confirmed source
     │
     ▼
 Translator
     │
     ▼
   Target
```

Target cannot feed back into Native.

A translation error remains a translation error.

It must never become an ASR correction signal.

---

# 49. Failure isolation

Interpreter Mode should continue functioning if an optional downstream component fails.

Examples:

### Translator unavailable

Native continues.

### Translation request fails

Native continues.

### Translation result is stale

The result is discarded.

### Target is hidden

Native continues.

### Boundary is uncertain

Gray may be held or corrected.

### White is already confirmed

White remains untouched.

---

# 50. Information Whisker is intended to support

Interpreter Mode is especially useful for information that is difficult to retain perfectly while simultaneously listening and interpreting.

Examples include:

- names
- symptoms
- medication names
- terminology
- addresses
- instructions
- dates
- long enumerations
- procedural information
- unfamiliar proper nouns
- contextual details from longer utterances

Whisker acts as a visual memory aid.

---

# 51. Critical information

Speech recognition can still make mistakes.

Critical details should be verified by the interpreter.

Examples include:

- phone numbers
- account numbers
- identification numbers
- confirmation codes
- postal codes
- exact addresses
- exact numeric values

Whisker may help keep these details visible, but it should not be treated as an infallible source.

---

# 52. Privacy

Whisker is designed around local processing.

Core transcription and translation do not require hosted transcription or translation services.

Interpreter Mode is designed around temporary session state rather than permanent conversation storage.

The distributable version of Interpreter Mode is not intended to capture or retain diagnostic session data.

---

# 53. Diagnostic Tool separation

Whisker's Diagnostic Tool is separate from Interpreter Mode.

It is an offline development and validation workflow intended to operate on **prerecorded audio only**.

Conceptually:

```text
Prerecorded test audio
        │
        ▼
Diagnostic runner
        │
        ▼
Whisker test runtime
        │
        ▼
diagnostic output
```

The Diagnostic Tool may collect detailed information required for:

- regression testing
- parameter comparison
- hardware comparison
- timing analysis
- boundary analysis
- standardized test runs

It is not part of a live interpreting session.

---

# 54. No live diagnostics in the distributable Interpreter Mode

The distributable Interpreter Mode must not expose or depend on the full diagnostic instrumentation used during development.

Development builds may temporarily contain additional instrumentation required to evaluate manual tests.

This instrumentation may include information such as:

- detailed UI-state events
- audio-timeline diagnostics
- channel-routing diagnostics
- internal session identifiers
- runtime timing data
- detailed transcription decision logs

That instrumentation exists to develop and validate Whisker.

It is not part of the intended end-user Interpreter Mode.

---

# 55. Pre-distribution debug cleanup

Before the distributable build is prepared, temporary live-session debug instrumentation should be removed from Interpreter Mode.

This cleanup must preserve the separate offline Diagnostic Tool.

The intended final separation is:

```text
                    Whisker
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
 Interpreter Mode              Diagnostic Tool
      live use                 prerecorded only
          │                         │
          ▼                         ▼
 no full diagnostic           detailed diagnostics
 session capture              allowed for testing
```

In other words:

> **Live Interpreter Mode and offline diagnostics are separate workflows.**

The Diagnostic Tool remains useful for development and validation without being embedded into normal interpreting sessions.

---

# 56. Interpreter Mode invariants

The following rules define the intended behavior of Interpreter Mode.

## Operational workflow assumptions

The lifecycle rules below are evaluated in the context of Whisker's real interpreting workflow, not as generic streaming-service behavior.

- Calls are not expected to transition directly from the last meaningful audio of one call into meaningful audio from the next. The normal flow is: end the call, complete any post-call review/reporting, return to the lobby, accept the next call, and perform the introduction before useful conversation begins. This is an operational separation, not a fixed time-based guarantee.
- **Hold** intentionally creates a hard ASR/provider boundary. Late provider tail that arrives after Hold is not required to be preserved; the interpreter has already handled the material before entering Hold. Resume preserves the Interpreter call state while opening a fresh ASR/provider session.
- In **Soniox Dual Focus**, the initial diarization bootstrap intentionally treats the first diarized speaker as Client and the second as LEP because the Client initiates the interpreted interaction. This is a Whisker workflow convention, not a semantic guarantee made by Soniox. The interpreter remains able to correct speaker assignments manually.
- **Start Capture** may be triggered again while the Interpreter window remains open in order to restore/re-establish capture for that existing Interpreter workflow. A repeated Start is therefore not an error by itself. It is only a defect if replacement fails and leaves concurrent live capture/transcription resources behind.

These assumptions are part of the product contract. Reviews and audits should not classify them as defects merely because a generic realtime transcription architecture might choose different semantics.

## Speaker ownership

1. Client / LEP routing is manual.
2. Language detection does not automatically change speaker ownership.
3. Provisional text retains its intended channel while it evolves.

## Native

4. Gray Native text is provisional.
5. White Native text is confirmed.
6. White Native text is immutable to automatic ASR / boundary logic; deliberate human correction is allowed.
7. Boundary correction may change gray only.

## Target

8. Target is derived from confirmed Native content.
9. Target remains mutable.
10. Translation cannot modify Native.
11. Translation cannot block ASR.

## Channel workflow

12. `←` selects Client.
13. Repeating `←` while Client is active clears Client.
14. `→` selects LEP.
15. Repeating `→` while LEP is active clears LEP.
16. Channel Clear does not clear the opposite channel.

## Navigation

17. Manual transcript review may suspend auto-scroll.
18. `↓` returns to live content.
19. `↓` resumes auto-scroll.
20. `↓` never performs Clear.

## Recovery

21. `Alt + ↑` performs Undo.
22. Undo restores one Clear snapshot.
23. Post-Clear content is discarded when that snapshot is restored.
24. Undo remains a deliberate recovery action.

## Sessions

25. Whisker starts in Standby.
26. New Call creates a clean session.
27. End Call destroys the active session.
28. Stale asynchronous results cannot cross destructive state boundaries.

## Presentation

29. Target may be hidden.
30. Native / Target sizing may change.
31. Presentation changes do not change transcript ownership.

## Diagnostics

32. Full diagnostics are not part of normal live Interpreter Mode.
33. Diagnostic tooling operates separately on prerecorded audio.
34. Temporary live-debug instrumentation used during development must not become part of the distributable Interpreter Mode.

---

# 57. Current status

Interpreter Mode is already implemented and is Whisker's primary workflow.

The core model is established:

```text
Standby
   │
   ▼
New Call
   │
   ▼
Client / LEP routing
   │
   ▼
Native gray
   │
   ▼
Native white
   │
   ├──────────────► Translator
   │                    │
   │                    ▼
   │                  Target
   │
   ├── channel Clear
   ├── Undo
   ├── history review
   └── return to live
   │
   ▼
End Call
   │
   ▼
Standby
```

Current work is focused on completing and validating this workflow rather than replacing its fundamental design.

The remaining path toward 1.0 includes:

- preservation of the current work-ready Interpreter Mode transcription baseline
- completion of the intended keyboard workflow
- Translator workflow validation
- removal of temporary live-session debug instrumentation from the distributable Interpreter Mode
- preservation of the separate prerecorded-audio Diagnostic Tool
- native whisper.cpp CPU fallback
- remaining repository and development-interface cleanup
- hardware validation
- installation and distribution work
- Windows application migration

The Interpreter Mode interaction model itself is intended to remain stable through that process.
