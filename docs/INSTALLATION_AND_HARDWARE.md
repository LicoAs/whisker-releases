# Installation and Hardware

This document describes Whisker's Windows runtime, model management, and
hardware compatibility strategy.

Whisker is still under active pre-1.0 development.

The repository supports both a packaged Windows runtime and a development
workflow. The packaged install contains code and runtimes; downloaded models
remain in per-user storage.

The intended 1.0 distribution will simplify this substantially.

For system architecture, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

For Interpreter Mode behavior, see [`INTERPRETER_MODE.md`](INTERPRETER_MODE.md).

For the path toward 1.0, see [`../ROADMAP.md`](../ROADMAP.md).

---

# 1. Current platform

Whisker currently targets:

> **Windows**

Windows 11 is the primary development and validation platform.

The current user interface is the Windows application. Its
WebView2 UI communicates with the local runtime through the direct native
bridge.

Other operating systems are not current release targets.

---

# 2. Current runtime architecture

The current Windows stack is:

```text id="6ffx4y"
Windows
   │
   ▼
WebView2 UI
   │
   ▼
window.whiskerNative / native Host
   │
   ▼
Whisker Engine
   │
   ├── Silero VAD
   │
   ├── whisper.cpp
   │     └── Vulkan
   │
   └── Confirmed Transcript
             │
             ▼
       Translator process
             │
             └── CTranslate2 CPU
```

The Whisker 1.0 Local ASR architecture is:

```text id="8osya8"
           whisper.cpp
               │
               ▼
             Vulkan
               │
               ▼
              GPU
```

CPU-only ASR is not a Whisker 1.0 fallback. If a machine cannot provide a suitable work-ready Vulkan path, Whisker should offer the explicitly selected Cloud transcription path instead.

The packaged Windows runtime and Local hardware qualification therefore remain centered on Vulkan.

---

# 3. Current installation status

The product bundle can be built by the Windows packaging scripts and installed
per-user. Development-only setup remains separate from the packaged runtime.

This includes some combination of:

- the Windows WebView2 runtime
- downloaded Whisper GGML models under `%LOCALAPPDATA%\Whisker\models`
- downloaded translation models under `%LOCALAPPDATA%\Whisker\models\translation`

Some legacy backend dependencies also remain in the repository and will be removed during final cleanup.

---

# 4. Python

The current Windows development workflow uses Python 3.12.

Several current scripts explicitly invoke:

```text id="48q8v5"
py -3.12
```

Python is currently used for:

- Whisker Engine
- native Host and backend processes
- launcher
- model management
- Translator process
- development tooling
- automated tests

The packaged distribution does not require ordinary users to install or manage
Python; Python remains a development/build dependency.

---

# 5. Current dependency state

The inherited Faster-Whisper, OpenVINO, alternate WhisperLive backend, Docker, and packaging dependencies have been removed from the active server stack.

The current development runtime is intentionally much smaller and centered on:

- native whisper.cpp
- Vulkan
- Silero VAD
- WebSockets
- supporting Python runtime libraries
- separate CTranslate2/SentencePiece translation infrastructure

The Windows bundle delivers the required native runtimes and frozen worker
executables; downloaded models remain user data managed by Model Manager.

The intended production responsibilities are:

```text id="5do6du"
Local ASR
└── whisper.cpp
    └── Vulkan

Optional Cloud ASR
├── Soniox
├── Deepgram Nova-3
└── Speechmatics Melia 1 Preview

VAD
└── Silero

Translation
└── CTranslate2
    └── CPU

UI
└── Windows application
```

The existing `requirements/server.txt` should therefore not be treated as the final production dependency manifest.

---

# 6. Native whisper.cpp runtime

Whisker's primary ASR path loads `whisper.dll` directly.

The current native binding is implemented in:

```text id="8zdf4j"
whisker_engine/transcription/whispercpp_native.py
```

The runtime expects:

- a compatible `whisper.dll`
- its required companion libraries
- a GGML Whisper model

The native binding is version-pinned because its `ctypes` structures depend on the matching `whisper.cpp` API layout.

A mismatched DLL should not be assumed to be safe.

---

# 7. Vulkan

Vulkan is Whisker's preferred GPU acceleration path.

The objective is to use one cross-vendor GPU backend where practical instead of maintaining independent production ASR implementations for:

- AMD
- NVIDIA
- Intel

Conceptually:

```text id="mnc1pi"
             whisper.cpp
                 │
                 ▼
              Vulkan
                 │
       ┌─────────┼─────────┐
       ▼         ▼         ▼
      AMD      NVIDIA     Intel
```

Actual usability depends on the hardware and driver.

Vulkan API support alone does not guarantee that a particular GPU is fast enough for professional real-time transcription.

---

# 8. Compatibility versus work-ready performance

Whisker distinguishes two different questions.

## Compatible

Can Whisker start and run inference correctly on the hardware?

## Work-ready

Can it run the required model with sufficiently low latency and stability for actual interpreting work?

A device may be technically compatible but too slow for the desired model.

Whisker hardware recommendations will therefore be based on measured real-time performance rather than only API compatibility.

---

# 9. GPU vendors

The intended Vulkan path should be tested across multiple GPU classes.

## AMD dedicated GPUs

A major development and validation target.

## NVIDIA dedicated GPUs

Whisker intends to use Vulkan rather than requiring a separate CUDA ASR architecture.

A compatible NVIDIA GPU should therefore not inherently require Faster-Whisper or CUDA-specific speech-recognition code.

## AMD integrated graphics

Important for lower-cost laptops and desktops.

Performance must be validated by model size and hardware generation.

## Intel integrated graphics

Also an important target for common interpreter laptops.

Compatibility and practical model limits must be measured.

## Intel dedicated graphics

Should be evaluated when suitable test hardware is available.

---

# 10. Systems without a work-ready Vulkan path

Whisker 1.0 does not plan to ship CPU-only ASR as a fallback.

If Vulkan is unavailable, unsupported, or too slow for a useful Local model, the supported fallback is to select a Cloud transcription provider. This keeps the Local quality bar explicit instead of silently dropping to a CPU path that does not meet the current work-ready target.

The removed Faster-Whisper path will not be reintroduced merely because GPU acceleration is unavailable. CPU-only `whisper.cpp` may be revisited after 1.0 if future hardware and benchmarks demonstrate a genuinely work-ready profile.

---

# 11. Model selection

Whisker uses GGML Whisper models for the native `whisper.cpp` path.

The current model catalog includes:

- Tiny
- Base
- Small
- Medium
- Large v2
- Large v3
- Large v3 Turbo

English-only variants also exist for some model sizes.

Interpreter Mode is bilingual English ↔ Spanish, so multilingual models are the relevant normal choice.

English-only `.en` models are not appropriate for the standard bilingual Interpreter Mode workflow.

---

# 12. Model size is not the only objective

Whisker does not select models solely to maximize benchmark speed.

The project principle is:

> **Use as much model quality as the hardware can sustain comfortably in real-time work.**

A smaller model may run faster but produce transcription quality that is less useful to an interpreter.

A larger model may be more accurate but unsuitable if latency becomes disruptive.

Hardware recommendations therefore need to consider both:

- transcription quality
- real-time latency

---

# 13. Local hardware requirements

Whisker 1.0 Local Interpreter Mode uses multilingual **Large v3 Turbo** through native `whisper.cpp` with Vulkan.

The current professional Local hardware floor is based on measured Whisker latency and real Interpreter Mode validation rather than generic GPU specifications.

| Profile | Current guidance | Status |
| --- | --- | --- |
| CPU-only ASR | Use a supported Cloud provider | Local ASR unsupported for 1.0 |
| GPU below Local floor | Use a supported Cloud provider | Not recommended for professional Local Interpreter Mode |
| Minimum Local | RX 6700 XT / RTX 3060 Whisker-performance class or better | Current 1.0 floor |
| Recommended Local | Hardware meeting roughly `<= 1.5 s` P95 provisional and `<= 2.0 s` P95 confirmed | Preferred for additional latency headroom |

The minimum named GPU anchors are:

- AMD Radeon RX 6700 XT or better
- NVIDIA GeForce RTX 3060 or better based on measured Whisker performance

The minimum AMD anchor is intentionally conservative: the RX 6700 XT configuration has been manually validated in real Interpreter Mode and is already treated as the lower edge of the desired professional experience.

GPUs below this performance level may still initialize Vulkan and finish some workloads. That does not make them supported professional Local hardware.

Current system-memory guidance is:

- **16 GB RAM minimum**
- **32 GB RAM recommended for additional system and multitasking headroom**

A modern six-core CPU is the current conservative CPU baseline. The GPU remains the better-calibrated qualification boundary in the existing data; exact CPU-only equivalence classes have not been isolated sufficiently to publish a tighter CPU ranking.

Named GPU requirements are Whisker-specific workload anchors. They should not be interpreted as generic gaming-performance equivalence.

See [`HARDWARE_BENCHMARKS.md`](HARDWARE_BENCHMARKS.md) for the measured calibration table and methodology.

---

# 14. Current development model focus

The current professional Interpreter Mode Local reference is multilingual **Large v3 Turbo** through native `whisper.cpp` with Vulkan.

Other models remain useful for:

- hardware compatibility testing
- performance comparison
- low-end systems
- high-end systems
- future recommendation profiles

Model choice should remain configurable.

---

# 15. Model downloader

Whisker includes its own model downloader:

```text id="s8s5jn"
runtime/whisker_model_downloader.py
```

The downloader is designed to support reliable local model installation.

It includes:

- resumable downloads
- partial-file handling
- retry behavior
- disk-space checks
- expected file-size validation
- SHA-256 verification
- atomic finalization
- download progress state

A partially downloaded or incorrect model should not silently become the active Whisker model.

---

# 16. Model storage

Whisker's model utilities can resolve known models from a configured model directory through:

```text id="u56y0k"
vulkan_models_dir
```

However, the current development launcher still reads:

```text id="ph0meb"
vulkan_model
```

directly during startup.

Therefore `vulkan_model` is still required by the current launcher, and `vulkan_models_dir` should not yet be treated as a complete replacement for it.

The long-term installation process should manage model storage automatically rather than requiring users to manually edit paths.

---

# 17. Current model catalog

The current downloader recognizes the following multilingual models:

```text id="9u4s8d"
tiny
base
small
medium
large-v2
large-v3
large-v3-turbo
```

It also recognizes English-only variants for:

```text id="xjdzdy"
tiny.en
base.en
small.en
medium.en
```

The downloader uses fixed expected sizes and SHA-256 hashes for known model files.

This reduces the chance of launching Whisker against:

- incomplete downloads
- unexpected files
- corrupted models

---

# 18. Translator runtime

Translation is separate from speech recognition.

The Translator uses:

- Python
- CTranslate2
- SentencePiece
- local translation models
- CPU inference

It runs in a separate process from the main Whisker runtime.

This process isolation is intentional.

---

# 19. Translation models

Interpreter Mode currently requires two translation directions:

```text id="o09t1a"
English → Spanish
Spanish → English
```

The packaged Translator keeps local translation models under Whisker's
per-user directory.

Conceptually:

```text id="8kq4vm"
 %LOCALAPPDATA%\\Whisker\\models\\translation\\
            ├── opus-mt-en-es-int8/
            └── opus-mt-es-en-int8/
```

The Translator remains isolated in its own `WhiskerTranslator.exe` process.

A missing Translator must not prevent Native transcription from functioning.

---

# 20. Translator configuration

The Windows native runtime can resolve Translator configuration from:

- environment variables
- `whisker_config.json`
- managed runtime default paths

Relevant configuration keys include:

```text id="ym8k8c"
translator_python
translator_en_es_model
translator_es_en_model
```

Equivalent environment overrides exist for development use.

The packaged runtime resolves the worker relative to the product root and the
models relative to `%LOCALAPPDATA%\Whisker\models\translation`.

---

# 21. Windows WebView2 UI

The current user interface source is located in:

```text
ui/
```

The Windows shell loads this directory through WebView2.

The Windows application handles:

- audio capture
- Interpreter Mode
- Native / Target presentation
- speaker routing
- session controls
- runtime startup
- model configuration
- native bridge communication

---

# 22. Windows native runtime

The Windows shell starts `WhiskerHost.exe` from the product bundle and exposes
the native operations through `window.whiskerNative`. No Chrome extension ID,
registry entry, or Native Messaging installation is required.

---

# 25. Current configuration file

Current development configuration uses:

```text id="vszslh"
whisker_config.json
```

An example file is provided as:

```text id="li18ln"
whisker_config.example.json
```

The example now reflects the cleaned development runtime rather than the retired multi-backend configuration.

It is still a development file, not the desired final customer configuration format.

---

# 26. Current backend configuration

The current launcher exposes only the validated whisper.cpp/Vulkan path.

The retired Faster-Whisper CPU/CUDA/ROCm and alternate legacy backend choices have been removed.

The intended Local model is:

```text id="xst8w0"
Whisker
   │
   ▼
whisper.cpp
   │
   └── Vulkan
```

When Local Vulkan is not suitable, Whisker uses the separate provider-neutral Cloud path rather than a hidden alternate Local ASR engine.

---

# 27. Retired ASR cleanup

The Faster-Whisper, ROCm-specific ASR, CUDA-specific ASR, OpenVINO, TensorRT, and obsolete backend-selection paths have been removed from the active codebase.

CTranslate2 remains because it is independently used by the Translator.

---

# 28. Current development reference

Whisker's main current development system uses:

- Windows 11
- Intel Core i5-11400F
- 32 GB RAM
- AMD Radeon RX 6700 XT 12 GB
- NVMe storage
- native `whisper.cpp`
- Vulkan
- multilingual `large-v3-turbo` reference model

This system is both the primary development reference and the current **minimum AMD Local qualification anchor** for `large-v3-turbo`.

Its benchmark result is approximately `2.000 s` P95 provisional lag and `3.160 s` P95 confirmed delay, and the configuration has been manually validated in real Interpreter Mode use.

This does not imply that every RX 6700 XT system will produce identical latency. Drivers, CPU, memory, background load, and system configuration still matter. The portable benchmark remains the preferred qualification tool when a configuration is uncertain.

---

# 29. Hardware validation status and remaining gaps

The initial Local hardware calibration campaign is now sufficient to define a conservative 1.0 minimum and recommended latency band.

The collected set spans hardware from low-end RX 550 / RX 580 systems through RX 6600 / RX 6700 XT, GTX 1650 SUPER, RTX 3060, RTX 3070 Ti, RTX 4080 Laptop, RTX 4070 Ti, RTX 4090, RTX 5060, and additional tested configurations.

Remaining samples are useful for refining the compatibility matrix, but are no longer required to establish the initial Local floor.

High-value remaining targets include:

- RTX 20-series cards around the lower supported region
- mainstream Radeon 760M / 780M laptop iGPUs
- controlled same-GPU/different-CPU comparisons
- controlled same-CPU/different-GPU comparisons
- repeat samples of identical GPU models in different systems

The objective is now to refine confidence and coverage rather than to search indefinitely for the weakest machine that can technically run the model.

---

# 30. Hardware validation questions

Each hardware test should answer:

1. Does Whisker launch correctly?
2. Does Vulkan initialize correctly?
3. Does the model fit in available memory?
4. How long does inference take?
5. Does gray text appear quickly enough?
6. Does white confirmation remain practical?
7. Does long-session behavior remain stable?
8. Does Translator CPU load interfere with ASR?
9. Which model is realistically usable?
10. Would an interpreter reasonably work with this configuration?

The final question matters more than raw benchmark throughput.

---

# 31. GPU memory

Larger Whisper models require more memory.

Available VRAM or shared graphics memory therefore affects which models are practical.

However, Whisker should not publish simplistic VRAM-only requirements.

Performance also depends on:

- GPU compute performance
- memory bandwidth
- driver quality
- Vulkan implementation
- CPU
- system memory
- model size
- concurrent Translator load

Final recommendations should be empirical.

---

# 32. System memory

Whisker needs memory for more than the ASR model.

A running session may include:

- Whisker Engine
- selected audio application (for example, Chrome)
- Interpreter Mode
- Whisper model
- VAD
- Translator process
- translation models
- operating-system processes

The current Whisker 1.0 guidance is **16 GB RAM minimum** and **32 GB recommended for additional multitasking and system headroom**. RAM capacity alone does not qualify a system for Local ASR; GPU latency remains the primary measured hardware boundary.

---

# 33. Storage

Local storage is required for:

- Whisker
- Python environments during current development
- `whisper.cpp` runtime
- Whisper GGML models
- Translator models
- temporary model download files

Large models can require multiple gigabytes.

The model downloader checks available space before completing a download.

The final installer should expose required disk space clearly before model installation begins.

---

# 34. Internet requirements

Whisker's normal transcription and translation are designed to run locally.

Internet access is not inherently required for active speech processing once all required components and models are installed.

Internet access may currently be required for tasks such as:

- initial installation
- dependency installation
- downloading Whisper models
- downloading Translator models
- updates

A live interpreting session should not depend on a cloud transcription or translation service.

---

# 35. Audio requirements

Whisker's current Windows workflow can process system output or audio isolated
from a selected application.

The production objective is to keep audio handling local.

Microphone-specific product support is not currently a 1.0 priority.

Hardware compatibility testing should therefore focus on the actual audio-capture path Whisker intends to distribute.

---

# 36. Drivers

GPU acceleration depends on a functional Vulkan driver.

Users should not be expected to install experimental compute stacks such as ROCm merely to run the final Vulkan ASR path.

The desired production requirement is:

> **a working Vulkan-capable graphics driver**

where GPU acceleration is used.

Exact tested driver ranges should be recorded during hardware validation.

---

# 37. AMD

The current primary Vulkan development system uses AMD hardware.

This establishes that Whisker's native Vulkan path is being actively exercised on AMD.

It does not establish that every Vulkan-capable AMD GPU is work-ready.

Older and integrated AMD GPUs require separate validation.

---

# 38. NVIDIA

NVIDIA hardware is intended to use the same `whisper.cpp` Vulkan ASR path.

Whisker should not require a separate Faster-Whisper CUDA implementation solely because the system contains an NVIDIA GPU.

Performance must still be validated across NVIDIA hardware classes.

---

# 39. Intel

Integrated Intel graphics are relevant because many ordinary laptops do not contain a dedicated GPU.

For Whisker 1.0, these systems should be evaluated only through the supported Vulkan Local path. CPU-only ASR is not a 1.0 fallback.

A technically functional Intel iGPU must not be described as supported professional Local hardware until it meets the same Whisker real-time qualification criteria used for other GPUs.

If the available Local path does not meet the qualification floor, the supported alternative is a Cloud transcription provider.

---

# 40. Systems below the Local floor

Whisker distinguishes Vulkan compatibility from professional Local usability.

For 1.0, the goal is not to make `large-v3-turbo` run on every computer. Hardware materially below the RX 6700 XT / RTX 3060 Whisker-performance floor should not be recommended for professional Local Interpreter Mode.

Smaller Local models may remain useful for experimentation, compatibility work, or future product profiles, but they must not be used to weaken the published 1.0 quality target for professional Interpreter Mode.

On systems below the Local floor, Whisker should direct the user toward a supported Cloud transcription provider rather than silently presenting a degraded Local configuration as work-ready.

---

# 41. High-end systems

Higher-performance hardware may allow larger Whisper models while preserving low latency.

Testing should determine whether the additional model quality provides meaningful benefit for interpreting workloads.

Large-model support should therefore be evaluated by both:

- speed
- transcript quality

not by model size alone.

---

# 42. Diagnostic hardware testing

Whisker's separate Diagnostic Tool can be used to compare systems with standardized prerecorded audio.

Hardware diagnostic runs should record relevant information such as:

- Whisker version or commit
- operating system
- CPU
- GPU
- RAM
- graphics driver
- backend
- model
- runtime configuration
- inference timing
- transcript output
- relevant engine events

This makes results from different computers meaningfully comparable.

The Diagnostic Tool operates on prerecorded audio and is separate from live Interpreter Mode.

---

# 43. No live diagnostic requirement

The distributable Interpreter Mode should not require full diagnostic capture.

Hardware benchmarking and regression testing belong to the separate prerecorded-audio Diagnostic Tool.

Temporary live-session debug instrumentation used during current manual development is scheduled for removal from the distributable Interpreter Mode.

---

# 44. Current installation workflow

At the current development stage, installation conceptually involves:

```text id="98zccm"
Build or install Whisker
     │
     ▼
Launch Whisker.exe
     │
     ▼
Select a source and model in Options / Model Manager
     │
     ▼
Start a session
     │
     ▼
Use Local or an explicitly selected Cloud provider
     │
     ▼
Manage models and settings from the Windows UI
     │
     ▼
Use the native Windows bridge
     │
     ▼
No Chrome installation is required
     │
     ▼
Run / validate Whisker
```

This workflow is not intended to remain the normal end-user installation experience.

---

# 45. Target installation experience

The final Windows distribution should automate or simplify:

- runtime installation
- dependency management
- `whisper.cpp` deployment
- Vulkan capability detection
- model installation
- model verification
- Translator setup
- default model selection
- configuration
- startup
- upgrades
- uninstall

The user should not need to understand Whisker's internal backend architecture just to install the application.

---

# 46. First-run behavior

A production first-run experience should eventually be able to:

1. verify required runtime components
2. detect available graphics hardware
3. check Vulkan availability
4. identify available memory
5. offer an appropriate starting model
6. download and verify the model
7. verify Translator components
8. confirm that Whisker can start
9. provide a clear error when something fails

Automatic hardware recommendations should be based on validated data.

---

# 47. Error handling

Installation and startup errors should be specific and actionable.

Examples include:

```text id="m3syhb"
Vulkan driver unavailable
```

```text id="1t4a1z"
Whisper model missing
```

```text id="t4fvrf"
Whisper model failed verification
```

```text id="27t97y"
Translator model missing
```

```text id="gjqq8x"
Native Host unavailable
```

The user should not need to inspect Python tracebacks to understand ordinary setup failures.

---

# 48. Distribution principles

The final Whisker distribution should follow several rules.

1. Prefer one ASR engine.
2. Use Vulkan when appropriate.
3. Require a supported Vulkan path for Local ASR; use an explicitly selected
   Cloud provider when Local cannot initialize.
4. Keep Translator isolated.
5. Do not require obsolete Faster-Whisper environments.
6. Do not require ROCm for normal AMD operation.
7. Do not require CUDA-specific ASR for normal NVIDIA operation.
8. Verify downloaded models.
9. Keep user configuration minimal.
10. Produce understandable startup failures.

---

# 49. What is not yet final

The following should **not** currently be treated as finalized release requirements:

- minimum CPU
- minimum GPU
- minimum VRAM
- minimum RAM
- recommended GPU
- recommended model by hardware class
- final CPU fallback performance
- final dependency list
- final installer format
- final model packaging
- final Windows application requirements

These values will be established through actual hardware validation.

---

# 50. Hardware support policy

The eventual compatibility documentation should distinguish at least three levels:

## Tested and recommended

Whisker has been manually validated and performs well enough for professional use.

## Tested and functional

Whisker works correctly but may require a smaller model or have meaningful performance limitations.

## Untested

Whisker may work based on its APIs and architecture, but no recommendation has been established.

This is more useful than simply listing hardware as "supported."

---

# 51. Path to release requirements

The current sequence is:

```text id="zgbpxn"
Work-ready Interpreter Mode
          │
          ▼
Translator validation
          │
          ▼
Final ASR cleanup
          │
          ▼
whisper.cpp CPU fallback
          │
          ▼
Hardware validation
          │
          ▼
Measured model profiles
          │
          ▼
Final installation requirements
          │
          ▼
Windows distribution
```

Hardware requirements should be finalized only after the actual production architecture is stable.

---

# 52. Release objective

By Whisker 1.0, installation documentation should be able to answer clearly:

- Will Whisker run on this computer?
- Which model should I use?
- Will GPU acceleration work?
- What happens if it does not?
- How much storage is required?
- How do I install Whisker?
- How do I update it?
- How do I uninstall it?
- What should I do if startup fails?

The current development documentation is the foundation for that future release guide, not a substitute for the hardware validation still required.
