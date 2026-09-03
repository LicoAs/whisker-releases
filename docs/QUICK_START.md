# Whisker Quick Start

Whisker is a Windows application for live bilingual interpretation. This guide
gets a new user from installation to a first call.

## Before you begin

You need:

- a supported Windows PC;
- the official Whisker installer;
- a Vulkan-capable GPU for Local transcription, or credentials for a selected
  Cloud provider; and
- headphones or a reliable audio source when the call setup requires them.

Whisker does not require a local Whisker server for the normal Windows
application workflow. Local processing runs on the PC. Cloud processing uses
only the provider explicitly selected in the application.

## 1. Install and open Whisker

Run the official installer and launch **Whisker**. The application opens its
Interpreter workspace and keeps user settings and downloaded models in the
per-user Whisker data location.

## 2. Choose the audio source

Open Options and select the system or application audio source that contains
the conversation. Confirm that the selected source is active before starting a
call.

## 3. Choose transcription

Select one of the two transcription paths:

- **Local** for on-device speech recognition through whisper.cpp and Vulkan.
- **Cloud** for an explicitly selected provider such as Soniox, Deepgram, or
  Speechmatics.

For Local, install or select the required Whisper model. For Cloud, configure
the provider credentials in the protected settings flow and select the
provider-specific options you need.

## 4. Prepare the workspace

Interpreter Mode has two role channels:

- **Client**
- **LEP**

Each role has two panes:

- **Native** — what the selected transcription path heard.
- **Target** — the translation used to support the interpretation.

In Local mode, select the active Client or LEP channel manually. In Cloud mode,
speaker controls may be available when the provider supports diarization and it
has been enabled.

## 5. Start the first call

Select **New Call** and begin speaking or play the selected audio source.

- Gray text is provisional and may still change.
- White text is confirmed.
- Target translation follows confirmed Native text.

Use the workspace as a visual memory aid. Check names, numbers, terminology,
and meaning before relying on any generated text.

## 6. Pause or finish

- **Hold** pauses the current call while preserving confirmed text. Hold uses a
  confirmation step.
- **Resume** continues the same call.
- **End Call** closes the call.
- **Clear** removes the selected channel's visible working text according to
  the active UI action.
- **Undo** restores the most recent reversible editing or clearing action.

When Cloud is selected, Hold closes the provider session so streaming stops.
Resume creates a new provider session without creating a new Whisker call.

## A good first test

Before a real session, verify that you can:

1. see audio arriving in the selected source;
2. distinguish gray provisional text from white confirmed text;
3. route a turn to Client and another to LEP;
4. edit Native and Target text;
5. use Hold and Resume; and
6. end the call without losing the rest of the application.

For detailed behavior, see the [User Guide](USER_GUIDE.md). For provider setup,
see [Providers](PROVIDERS.md). For common questions, see [FAQ](FAQ.md).
