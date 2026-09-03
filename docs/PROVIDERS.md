# Whisker Providers

Whisker keeps transcription provider details behind a common product boundary.
The selected provider affects where audio is processed, which capabilities are
available, and how the session behaves during Hold and Resume.

## Capability overview

| Path | Processing | Credentials | Diarization | Target translation |
| --- | --- | --- | --- | --- |
| Local | whisper.cpp + Vulkan on Windows | None for ASR | Manual routing | Local CTranslate2 |
| Soniox | Soniox realtime Cloud | Soniox API key / session credential | Supported | Local by default; optional Soniox translation |
| Deepgram | Deepgram Nova-3 realtime Cloud | Deepgram API key / session credential | Not used for current role routing | Local CTranslate2 |
| Speechmatics | Speechmatics Melia 1 realtime Cloud | Speechmatics API key / session credential | Provider-dependent | Local CTranslate2 |

Cloud availability, pricing, retention, regional processing, and service terms
belong to each provider and can change independently of Whisker.

## Local

Local is the privacy-first path when a suitable Vulkan device and model are
available. Audio is processed on the Windows machine through whisper.cpp.

The Local path uses:

- a compatible whisper.cpp runtime;
- a compatible GGML Whisper model;
- Vulkan GPU acceleration;
- Silero VAD for speech detection; and
- Whisker's boundary and stability logic.

Local does not require a Cloud ASR API key. Translation remains local through
the CTranslate2 worker.

## Soniox

Soniox provides realtime Cloud transcription with:

- provisional and final results;
- timestamps;
- automatic language identification and language hints;
- context and terms configuration;
- endpoint and regional endpoint controls;
- optional speaker diarization;
- dynamic speaker routing controls; and
- optional provider-native English ↔ Spanish Target translation.

Whisker keeps the permanent provider credential behind the Native Host and uses
the appropriate temporary/session credential for realtime Cloud transcription.
Configure Soniox from the application's protected settings flow. Do not paste
keys into Script, Presets, public issues, or repository files.

## Deepgram

Whisker's Deepgram adapter is focused on Nova-3 realtime transcription. It
supports the product settings exposed by Whisker, including language,
endpointing, Numerals, and keyterms. Smart Format is enabled by the product
integration.

Deepgram's provider messages are normalized before they reach Interpreter Mode.
Deepgram `is_final` is used for completed Native text, while `speech_final` is
treated as an utterance boundary rather than a second text-finality signal.

The current integration uses local CTranslate2 translation for Target.

## Speechmatics

Whisker's Speechmatics adapter uses the Melia 1 realtime preview with
multilingual input and code-switching support. It is labeled BETA in the
product because it is a preview service and its behavior, availability, and
latency can change.

Speechmatics uses provider-specific packetization and response handling behind
the common Cloud boundary. Target translation remains local through CTranslate2
in the current integration.

## Choosing a provider

Choose Local when on-device processing, offline continuity, and control of the
processing boundary are the priority. Choose Cloud when a provider supplies a
capability or language behavior that the session requires.

Before starting a Cloud call:

1. read the selected provider's current service and privacy terms;
2. confirm that the provider accepts the audio and use case;
3. configure the credential through Whisker's protected settings flow;
4. verify the language, endpoint, region, and optional capability settings; and
5. start a short test call before a real session.

## Provider switching and Hold

Whisker does not silently switch Cloud providers. Changing providers is an
explicit action and should be treated as a new processing choice for the next
call or session boundary.

Hold closes the active Cloud provider session so paid streaming stops. Resume
creates a fresh session for the same Whisker call. Provider-specific state, such
as diarization identity, may be rediscovered after Resume.

## Costs and responsibility

Cloud provider usage may incur separate provider charges, quotas, or rate
limits. Whisker does not convert a provider's pricing, retention, or service
guarantees into a Whisker guarantee. Review each provider's current terms before
using Cloud in a professional workflow.

## Credential and privacy rules

- Keep permanent API keys in the application's protected credential flow.
- Never commit keys to the repository.
- Never include keys in screenshots, issue reports, logs, or support messages.
- Local mode must not send live audio to a Cloud ASR provider.
- Cloud mode sends audio only to the provider explicitly selected for that
  session.
- The Whisker Licensing Service is separate from Cloud ASR and does not require
  live call audio or transcript content.
