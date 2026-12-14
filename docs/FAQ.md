# Whisker FAQ

## What is Whisker?

Whisker is a Windows application for live bilingual interpretation. It shows
Native transcription and Target translation as a visual memory aid while the
interpreter remains in control of routing and correction.

## Is Whisker a meeting recorder?

No. Whisker is designed for live interpreting, not as a conversation archive.
It presents working text during a call and does not make recording or long-term
transcript storage the center of the product.

## Does my audio leave my computer?

Not when Local transcription and local translation are selected. When Cloud is
selected, captured audio is sent to the provider you explicitly choose and is
handled under that provider's terms and privacy policy.

## Do I need a Whisker server running locally?

No. The normal Windows application can run its Local processing on the PC.
Cloud transcription requires the selected provider's service, and commercial
authorization may use the separate Whisker Licensing Service.

## What is the difference between Local and Cloud?

Local uses whisper.cpp with a compatible Vulkan path and keeps the primary
processing on the Windows machine. Cloud uses a selected provider for realtime
transcription and can expose provider-specific capabilities such as
diarization.

## What hardware does Local require?

Local ASR requires a compatible Vulkan-capable GPU and a compatible Whisper
model. Vulkan support alone does not guarantee useful realtime performance. If
the Local path is unavailable or unsuitable, select a Cloud provider instead.

## Does Whisker fall back to CPU-only ASR?

CPU-only ASR is not the supported Local path. Whisker should fail clearly when
the qualified Vulkan path is unavailable and let you choose Cloud explicitly.

## What are Client and LEP?

They are the two role channels in Interpreter Mode. They are not automatic
assumptions about a person's identity or language. The interpreter controls
manual routing, while supported Cloud diarization can provide additional
speaker evidence.

## Why is some text gray and some text white?

Gray text is provisional and may change. White text is confirmed and is not
rewritten by automatic recognition or boundary logic. This gives the
interpreter a visual distinction between live inference and stable text.

## Can I edit the transcript?

Yes. Native and Target text are designed to be editable. Native corrections can
become the source for Target regeneration. Target corrections remain visible,
although later confirmed Native context may cause a new translation.

## Why did Target change after I edited it?

Target remains revisable. When new confirmed Native context arrives, Whisker may
regenerate translation using accumulated context. Review important edits after
the current turn settles.

## What does Hold do?

Hold pauses the same call. Confirmed text remains visible, provisional gray text
is discarded at the boundary, and Native editing is paused while capture and
ASR are paused. In Cloud mode, Hold closes the provider session so streaming
stops. Resume creates a fresh provider session without creating a new Whisker
call.

## Which providers are supported?

The product supports Local whisper.cpp ASR and Cloud adapters for Soniox,
Deepgram Nova-3, and Speechmatics Melia 1 Preview. See [Providers](PROVIDERS.md)
for capability differences and setup guidance.

## Does Cloud diarization automatically decide Client and LEP?

No. Diarization supplies speaker IDs and routing evidence. The interpreter can
assign, reassign, or unassign speaker IDs. Confirmed text is never moved
retroactively.

## Can I use Cloud ASR with local translation?

Yes. Confirmed Cloud Native text can be translated locally through CTranslate2.
Provider-native translation is an explicit option only when the selected
provider supports it.

## Where are settings and models stored?

User settings and downloaded models live in the per-user Whisker data location,
normally under `%LOCALAPPDATA%\Whisker`. The exact contents can change with
the installed product version.

## Can I use Whisker offline?

Local transcription and local translation can operate without Cloud ASR
connectivity when the required runtime, model, and hardware are available. A
paid product entitlement may use a signed offline authorization lease; the
current paid lease window is 72 hours.

## How does the paid license work?

Pricing for the perpetual Regular license and the Founders Edition is TBA; the
Founders Edition is limited to the first 50 licenses. The offer includes a
seven-day trial and one active Windows PC per paid entitlement. Device transfer
is support-driven with a normal seven-day cooldown. See the [EULA](../EULA.md).

## Does buying Whisker give me the source code?

No. Official binaries are licensed under the EULA. Whisker-original source is
proprietary. Inherited and third-party components remain under their own
licenses.

## Is Whisker medical, legal, or emergency software?

No. Whisker is an assistive interpretation tool. Generated transcription and
translation can be wrong and must not replace professional judgment or required
verification in high-consequence settings.

## How do I report a problem?

See [Support](../SUPPORT.md). Do not include API keys, license keys, device
tokens, private transcripts, or recordings in a public issue.
