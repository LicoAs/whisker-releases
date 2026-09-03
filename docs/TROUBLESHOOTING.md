# Troubleshooting

This document covers common Whisker development and runtime failures.

Whisker is a pre-1.0 Windows application. Some troubleshooting steps still
distinguish packaged runtime behavior from development-only Python configuration.

The final installer should eliminate many of these manual steps.

For installation details, see [`INSTALLATION_AND_HARDWARE.md`](INSTALLATION_AND_HARDWARE.md).

For architecture, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

# 1. Start with the failure layer

Before changing configuration, identify which layer is failing.

```text
Whisker.exe / WebView2 Interpreter Mode
        │
        ▼
window.whiskerNative / native Host
        │
        ▼
Whisker launcher
        │
        ▼
Whisker Engine
        │
        ├── whisper.cpp / Vulkan
        │
        └── Translator
```

Fix the first broken layer rather than changing unrelated ASR parameters.

---

# 2. Whisker does not open or respond

First verify:

- Whisker.exe is running from the intended product or development root
- the WebView2 UI assets are present
- WhiskerHost.exe is available at the resolved product root
- `whisker_config.json` exists
- required runtime paths are valid

For current development builds, restart `Whisker.exe` after changing UI source
files.

---

# 3. Windows native runtime unavailable

Verify that the current `Whisker.exe` has `WhiskerHost.exe` and the required
backend/runtime files beside it in the product bundle. The shell uses the
direct `window.whiskerNative` bridge; Chrome Native Messaging registration is
not part of the Windows runtime.

---

# 4. Configuration missing

Current development builds use:

```text
whisker_config.json
```

If it does not exist, create it from:

```text
whisker_config.example.json
```

After creation, review machine-specific paths before launching the engine.

---

# 8. Configuration paths invalid

Current development configuration may contain paths for:

- Python runtime
- Vulkan model

A copied configuration from another computer is unlikely to work unchanged.

Verify that every required path exists on the current machine.

---

# 9. Whisker Engine does not start

Check the problem in this order:

1. configuration
2. runtime availability
3. model existence
4. whisper.cpp DLLs
5. Vulkan initialization
6. port/startup conflicts

Do not immediately change transcription parameters.

An engine that cannot initialize is an installation/runtime problem, not a transcript-tuning problem.

---

# 10. Model missing

The selected Whisper model must exist locally.

If the model path is invalid, Whisker cannot create the whisper.cpp context.

Verify:

- selected model
- model path
- file size
- download completion

Whisker's model downloader should be preferred over manually placing unknown model files.

---

# 11. Partial model download

Whisker's downloader uses partial files while downloading.

A partial file should not be treated as an installed model.

If a download was interrupted, resume or restart it through Whisker's model-management path rather than renaming a partial file manually.

---

# 12. Model verification failure

Whisker verifies known model files using expected metadata including SHA-256 where available.

If verification fails:

- do not use the file
- delete or redownload the corrupted model
- verify sufficient disk space
- check whether the download was interrupted

A model that merely has the correct filename is not necessarily valid.

---

# 13. Wrong whisper.cpp DLL

Whisker's current native binding is pinned to:

```text
whisper.cpp 1.8.4
```

The DLL reports its runtime version.

If the version differs, Whisker intentionally refuses to continue.

A typical conceptual failure is:

```text
Binding pinned to 1.8.4;
DLL reports another version
```

Use the matching Whisker whisper.cpp runtime rather than bypassing the version check.

---

# 14. `whisper.dll` missing

The native binding requires the expected whisper.cpp DLL and its runtime dependencies.

If `whisper.dll` is missing, verify the configured/build runtime directory.

Do not copy a random `whisper.dll` from another whisper.cpp release because ABI mismatches can cause crashes or silent corruption.

---

# 15. Dependent DLL missing

Loading `whisper.dll` may also fail if one of its required runtime DLLs is absent.

When this happens:

- verify the complete whisper.cpp build directory
- keep required runtime DLLs together
- verify architecture matches the Python/runtime architecture
- avoid mixing DLLs from different builds

---

# 16. Model exists but cannot load

A model may exist but still fail initialization because of:

- corrupted file
- incompatible file
- insufficient memory
- Vulkan failure
- wrong runtime DLL combination

First verify the model through Whisker's known model catalog.

Then isolate Vulkan/runtime issues separately.

---

# 17. Vulkan does not initialize

If the Vulkan backend fails, verify:

- current GPU driver
- Vulkan support
- correct whisper.cpp Vulkan build
- model availability
- runtime DLLs
- sufficient GPU memory

The fact that a GPU supports Vulkan does not guarantee that a particular Whisker model will be work-ready on that hardware.

---

# 18. Vulkan works elsewhere but not on this PC

Compare:

- GPU model
- driver version
- Windows version
- whisper.cpp build
- model
- runtime files

Do not assume identical behavior merely because both GPUs are from the same vendor.

---

# 19. Out of GPU memory

If a model is too large for available VRAM:

- try a smaller validated model
- close unnecessary GPU-heavy applications
- verify actual GPU memory availability
- try a smaller validated Local model if it still meets the work-ready requirement
- use Cloud transcription when the machine cannot provide a suitable Local Vulkan profile

Do not describe a model as supported on hardware that only launches inconsistently.

---

# 20. High GPU usage

High GPU utilization during whisper.cpp Vulkan inference is not automatically a problem.

It may indicate that acceleration is functioning as intended.

Investigate when high usage is accompanied by:

- UI instability
- extreme latency
- driver resets
- inference failures
- unacceptable system responsiveness

---

# 21. No transcription appears

Check:

- Whisker Engine is running
- Interpreter Mode is in an active call
- audio source is selected
- selected source is producing audio
- expected channel is active
- audio capture permission was granted

A running UI does not prove that audio is reaching the engine.

---

# 22. Interpreter Mode says Standby

Standby is intentional.

Start a:

```text
New Call
```

before expecting live transcription.

Standby should not consume the previous session as if it were still active.

---

# 23. Wrong channel receives text

Client / LEP routing is manual.

Verify which channel was selected when the speech occurred.

Because Whisker associates in-flight transcription with the audio timeline, changing channel while inference is still completing should not automatically move already-spoken audio to the new channel.

If routing appears wrong consistently, treat it as an Interpreter Mode routing regression.

---

# 24. Gray text keeps changing

Gray text is provisional by design.

It may change while Whisker receives more speech or resolves a boundary.

The problem is not that gray can change.

Investigate when:

- gray remains unresolved excessively long
- text oscillates severely
- obvious speech never confirms
- later output repeatedly destroys useful provisional content

---

# 25. White text changes

Confirmed Native white text is intended to be immutable.

If already-confirmed white text changes because of later inference:

> **Treat this as a serious regression.**

Capture the reproducible scenario through prerecorded Diagnostic Tool input if possible.

---

# 26. Duplicate words

Some repeated words are genuine speech.

Others may result from overlapping streaming inference.

When investigating duplication, identify whether it occurs:

- at a short pause
- between adjacent windows
- after a boundary correction
- after Voice Empty recovery
- after channel changes

Use reproducible diagnostic audio when possible.

Do not add phrase-specific exceptions.

---

# 27. Missing first words

Start omissions are often boundary/context problems rather than a generic Whisper failure.

Record:

- preceding silence length
- previous confirmed boundary
- whether voice was detected
- whether the segment initially appeared gray
- model/backend

Reproduce using the Diagnostic Tool before changing buffering behavior.

---

# 28. Word cut in the middle

Whisker's whisper.cpp configuration uses word-boundary-aware segmentation to reduce mid-word cuts.

If they reappear, verify:

- current whisper.cpp parameters
- whether the problem occurred in provisional or confirmed text
- whether a refactor bypassed word-boundary logic

Do not compensate with phrase-specific joins.

---

# 29. Hallucination after silence

Investigate:

- whether Silero VAD detected speech
- whether Whisper produced output during silence
- previous pending gray state
- tail finalization
- model behavior

A silence hallucination may involve both model output and streaming state.

Use controlled prerecorded silence around the failure when possible.

---

# 30. Unexpected language

Whisker currently prioritizes useful English / Spanish Interpreter Mode behavior while preserving uncertainty when language evidence is weak.

Unexpected language output should be classified as:

- actual code-switching
- uncertain detection
- wrong confident detection
- unsupported-language speech
- model hallucination

Do not force English or Spanish merely because the output looks inconvenient.

---

# 31. Translator does not appear

First verify that Native transcription is becoming confirmed.

Target translation uses confirmed Native content.

If all Native text remains provisional, Target may not update as expected.

---

# 32. Native works but Target does not

This is a Translator-layer failure.

Check:

- managed Translator Python exists
- EN→ES model exists
- ES→EN model exists
- Translator worker starts
- requested translation direction is supported

Native transcription should continue working.

Do not restart or modify ASR merely because Target failed.

---

# 33. Translator Python missing

The development managed-runtime defaults may expect:

```text
%USERPROFILE%\Whisker\Runtime\python\Scripts\python.exe
```

or a configured equivalent.

If the isolated Python runtime is missing, the Translator cannot start.

The final installer should provision this automatically.

---

# 34. Translation model missing

The packaged runtime expects:

```text
%LOCALAPPDATA%\Whisker\models\translation\opus-mt-en-es-int8
```

and:

```text
%LOCALAPPDATA%\Whisker\models\translation\opus-mt-es-en-int8
```

Both translation directions should be installed for the complete Interpreter Mode workflow.

---

# 35. Translator worker crashes

Whisker isolates the Translator in a separate process.

If the worker dies:

- the current translation request may fail
- Native should continue
- the failed Translator backend is discarded
- a later request may start a new worker

If ASR also stops, the failure is broader than the intended Translator isolation contract.

---

# 36. Translation timed out

Current Interpreter Mode uses a finite request timeout.

A timeout means Target generation failed for that request.

It should not:

- remove Native
- block further transcription
- corrupt channel state

Investigate CPU load, model startup, worker availability, and unusually long source input.

---

# 37. Old Target suddenly appears

Whisker uses session and translation revisions to reject stale results.

If translation from:

- before Clear
- before Undo
- a previous New Call
- a previous completed source state

appears later and overwrites the current Target, treat it as a stale-result regression.

---

# 38. Clear behaves unexpectedly

Per-channel Clear is implemented through repeated channel arrows.

In manual single-focus mode, repeating the already-active channel arrow clears that channel. In diarization dual-focus mode, `←` / `→` clear the physical left / right columns and respect column inversion.

If Clear affects the opposite channel, restores stale Target work, or changes speaker assignment, treat it as an Interpreter workflow regression rather than an ASR problem.

---

# 39. Undo does not restore expected content

Undo is intentionally limited to one Clear snapshot.

Expected behavior:

- latest Clear only
- one-shot restore
- content produced after Clear is discarded when restoring
- New Call / End Call invalidate old Undo

Undo is not a general history stack.

---

# 40. Auto-scroll does not return to live

`↓` is implemented as the return-to-live control.

In manual routing mode it returns the selected channel's Native and Target panes to the live edge. In diarization dual-focus mode it returns both columns.

If `↓` no longer resumes live following, treat it as an Interpreter UI regression rather than an unfinished feature.

---

# 41. Audio source unavailable

For Windows audio, verify the selected source:

- confirm the correct source was selected
- confirm the source is producing audio

---

# 42. Backend already running

If Whisker cannot start because a service/port is already occupied:

- verify whether an older Whisker process is still running
- close stale development instances
- retry startup

Avoid running several backend launchers against the same local endpoint during ordinary testing unless deliberately testing concurrency.

---

# 43. Diagnostic runner cannot connect

For `tools/whisker_test.py`, check:

- correct host
- correct port
- backend startup
- server readiness
- model availability

If the runner started the backend itself, inspect the captured server output for the first startup failure.

---

# 44. Diagnostic run returns no text

Confirm:

- input contains audible speech
- input conversion succeeded
- backend reached ready state
- audio packets were sent
- VAD did not reject everything
- no receiver error occurred

An empty transcript should be reported as a failed diagnostic result rather than silently accepted as success.

---

# 45. Diagnostic results differ between runs

Some variation may occur.

Investigate large differences in:

- transcript text
- language
- segment count
- confirmation timing
- empty results

Multiple runs exist specifically to reveal unstable behavior.

Do not choose only the best-looking run.

---

# 46. Development debug logs

Current development builds can produce detailed debug-session output.

These logs may contain sensitive transcript-related information.

Use them only with appropriate prerecorded or controlled material where possible.

Temporary live-session debug persistence is scheduled for removal before distribution.

---

# 47. Do not solve everything with parameter changes

When something fails, classify it first.

Examples:

```text
Host cannot connect
→ native bridge or Host problem
```

```text
DLL wrong version
→ runtime packaging problem
```

```text
Target missing, Native healthy
→ Translator problem
```

```text
duplicate boundary phrase
→ streaming ASR problem
```

Changing Whisper temperature will not fix a broken native bridge or runtime path.

---

# 48. Reproduce before patching

For ASR behavior bugs:

1. identify the failure
2. reproduce it with controlled audio
3. determine the failure class
4. add or update an automated guard when appropriate
5. make one general change
6. replay the same audio
7. manually verify the workflow

This avoids accumulating fixes whose original purpose becomes impossible to understand.

---

# 49. Information to collect for a bug

Useful information includes:

- Whisker version / commit
- Windows version
- CPU
- GPU
- GPU driver
- backend
- model
- reproduction steps
- whether failure is consistent
- whether Native or Target is affected
- relevant Diagnostic Tool result

Do not automatically attach confidential live-session material.

---

# 50. Before reporting an ASR regression

Verify that the comparison used:

- same audio
- same model
- same backend
- same replay speed
- same major configuration
- known baseline commit

Otherwise the apparent regression may be caused by the test environment changing.

---

# 51. Clean-machine failures

A release may work on the development PC because of hidden installed dependencies.

Clean-machine validation should catch:

- missing runtime DLL
- unregistered host
- missing Python
- missing models
- path assumptions
- environment variables
- driver prerequisites

These are release blockers even when the development workstation works perfectly.

---

# 52. Do not hide errors

Whisker should prefer explicit errors such as:

```text
Whisper model not found.
```

over silently falling back to unrelated behavior.

Likewise:

```text
Translator unavailable.
```

should not masquerade as successful translation.

Clear failures are easier to diagnose and safer for professional use.

---

# 53. Current versus final troubleshooting

Many current troubleshooting steps exist because Whisker is still a development repository.

The 1.0 target should eliminate the need for users to manually understand:

- Python environments
- legacy Chrome Native Messaging registry entries
- DLL directories
- model paths
- backend-specific configuration

Those should become installer/runtime responsibilities.

---

# 54. Final principle

Troubleshooting should follow the architecture.

> **Find the broken layer first. Fix the cause at that layer. Do not compensate for infrastructure problems with transcription heuristics.**
