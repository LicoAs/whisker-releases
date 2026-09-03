# Whisker User Guide

Whisker is a visual memory aid for consecutive interpretation. It provides
low-latency Native transcription and Target translation while leaving the
interpreter in control of routing, correction, and meaning.

## The workspace

Interpreter Mode is organized as a two-by-two workspace:

| Role | Native | Target |
| --- | --- | --- |
| Client | Client's spoken language | Client-facing translation |
| LEP | LEP's spoken language | LEP-facing translation |

**Client** and **LEP** are operational roles. They are not automatic judgments
about a person's identity, language, or status.

### Native

Native is the best available representation of the spoken audio. It may come
from Local whisper.cpp ASR or from the selected Cloud provider.

### Target

Target is the translation associated with confirmed Native text. Local
CTranslate2 translation is the default path. A supported Cloud provider may
own Target when provider-native translation is explicitly enabled.

## Reading transcript state

Whisker uses visible state to separate live recognition from stable text.

### Gray text — provisional

Gray text is still evolving. It may change when more audio arrives, a speech
boundary is resolved, or a Cloud provider revises its provisional attribution.

Do not treat gray text as the final record of a turn.

### White text — confirmed

White text is confirmed. Automatic ASR and boundary logic do not rewrite it.
The interpreter can still make deliberate edits where the workflow allows it.

This distinction lets the interpreter glance at live speech without losing the
stability of what has already been confirmed.

## Starting a call

1. Open Options and select the correct audio source.
2. Choose Local or Cloud transcription.
3. Select a Local model or configure the selected Cloud provider.
4. Choose the Client or LEP channel when using manual routing.
5. Select **New Call**.
6. Confirm that text is arriving in the expected role and pane.

Only start a real interpreting session after checking the audio source and the
selected processing path.

## Routing speech

### Manual routing

Manual routing is the standard Local workflow. Select Client or LEP before the
turn you want Whisker to associate with that role. The selection remains active
until you change it.

Manual routing is intentional. Conversations can contain code-switching, names,
acronyms, interruptions, medical terminology, and incomplete phrases. A
temporary language signal is not enough to decide who owns a turn.

### Speaker routing with Cloud diarization

When a selected Cloud provider supplies speaker diarization and it is enabled,
Whisker can show speaker controls in the Native headers.

- Speaker IDs can be assigned to Client or LEP.
- Multiple speaker IDs can belong to the same role.
- A speaker ID can be moved or unassigned during the session.
- New speaker IDs appear when the provider reports them.
- Confirmed text is never moved retroactively.
- Provisional text may follow changing realtime attribution.

After Cloud Hold and Resume, the provider session may expose new speaker IDs.
Whisker discards the previous provider mapping rather than pretending that the
old provider identity survived the reconnection.

## Editing Native and Target

Editing is part of the interpretation workflow, not an error state.

### Native editing

Correct Native text when a name, number, term, or phrase needs human attention.
A deliberate Native correction becomes the working source for subsequent Target
regeneration.

Automatic recognition may continue to update provisional text, but it does not
rewrite confirmed text behind the interpreter's back.

### Target editing

Target text is directly editable. A correction remains visible and synchronized
with the interpreter workspace. Later confirmed Native context may trigger a
new translation, so review the result after a substantial edit or new turn.

Target editing does not change Native text, speaker ownership, or Client/LEP
routing.

## Translation behavior

The default local directions are:

- Client: English → Spanish
- LEP: Spanish → English

The local Translator runs independently from ASR. A slow or failed translation
does not stop transcription.

Only confirmed Native text enters the normal translation path. This prevents a
rapid sequence of provisional recognition updates from constantly destabilizing
the Target pane.

When provider-native translation is enabled for a supported Cloud provider,
that provider owns the live Target stream for the session. Whisker keeps this
ownership explicit and does not let provider translation change Native text or
role ownership.

## Call controls

### New Call

Starts a new interpreting call after the required product authorization and
runtime checks succeed. A new call is the authorization boundary after an
expired local trial or paid authorization.

### Hold

Hold pauses the current call without ending it. Confirmed Native and Target
text remain visible. Provisional gray text is discarded at the Hold boundary,
and Native editing is paused while capture and ASR are paused.

For Local, audio stops flowing to local ASR. For Cloud, the current provider
session closes so paid streaming stops.

### Resume

Resume continues the same Whisker call. In Cloud mode it creates a fresh
provider session; provider-specific state such as diarization identity may be
rediscovered.

### End Call

Ends the current call and releases its active session state. Use End Call before
switching to a new interpreting context.

### Clear and Undo

Clear is channel-scoped according to the active interface action. Undo provides
one-level recovery for supported editing and clearing actions. Neither action
should be treated as a substitute for saving a transcript archive: Whisker is
designed as an ephemeral working aid.

## Tools, Script, and Presets

The Tools surface contains:

- display controls;
- an ephemeral Script window for call-specific notes; and
- persistent, user-editable Presets for reusable visual aids such as opening,
  closing, or hold-policy text.

Script and Presets are visual aids. They do not become Native transcript
content, participate in Client/LEP routing, or feed the Translator
automatically.

## Choosing Local or Cloud

| Need | Recommended path |
| --- | --- |
| Keep session processing on the PC | Local |
| Use a provider-specific language or capability | Cloud |
| Work without Cloud ASR connectivity | Local, with a compatible Vulkan path |
| Use provider diarization | Cloud provider that supports it |
| Keep Target translation local | Local CTranslate2 path |

Cloud is never a silent fallback. Choose it deliberately and review the
provider's terms before sending live audio.

## Models and settings

Whisker stores user settings and downloaded models in the per-user Whisker data
location, normally under `%LOCALAPPDATA%\Whisker`. Do not place API keys,
license keys, or private machine configuration in the source repository.

Use the application's model controls when available. A model filename alone
does not prove that the file is authentic, compatible, or licensed for your
intended use.

## Privacy and licensing

Local transcription and local translation can keep the primary live workflow on
the Windows machine. Cloud transcription sends captured audio to the selected
provider under that provider's terms. The Whisker Licensing Service handles
commercial authorization and does not receive call audio or transcript content
as part of the normal licensing flow.

Official binaries are licensed under the [Whisker EULA](../EULA.md). Whisker-
original source code is proprietary; inherited and third-party components keep
their own licenses.

## Accuracy and professional judgment

Whisker is an assistive visual memory aid. It can misrecognize speech,
mis-handle names and numbers, or produce an unsuitable translation. Always
review generated text and preserve professional judgment, especially in legal,
medical, emergency, financial, or other high-consequence conversations.

## If something goes wrong

1. Check the selected audio source.
2. Confirm that the selected Local model or Cloud credentials are available.
3. If Local cannot initialize a suitable Vulkan path, use an explicitly selected
   Cloud provider.
4. End and restart the call if the current provider session is unrecoverable.
5. Review the [FAQ](FAQ.md).
6. If the problem persists, follow [Support](../SUPPORT.md) and remove any
   secrets or sensitive transcript content from the report.
