# Local ASR Hardware Benchmark Calibration

This document records cross-machine calibration results from the portable Whisker hardware benchmark.

These results are the calibration basis for the current Whisker 1.0 Local ASR hardware guidance. The benchmark still records measurements rather than enforcing a hard PASS/FAIL result in code, but the collected data is now sufficient to define a conservative release floor for professional real-time Interpreter Mode with `large-v3-turbo`.

Synthetic benchmark results and real Interpreter Mode validation remain distinct. The minimum Local hardware floor is anchored to the weakest configuration that has been manually validated as work-ready in real use, not merely to the weakest machine that can finish the benchmark.

Current calibration snapshot: **August 27, 2026**.

## Scope and methodology

The results below use the real Whisker Local ASR path:

```text
benchmark.exe -> Whisker WebSocket runtime -> whisper.cpp -> Vulkan
```

The current comparison baseline is:

- Windows
- `whisper.cpp` Vulkan runtime 1.8.4
- `large-v3-turbo`
- benchmark audio distributed with the portable bundle
- `1x` real-time replay
- one measured run per model in the shared benchmark results used for this calibration set

The two primary ranking metrics are:

- **P95 provisional lag** — how far provisional output falls behind the incoming real-time audio stream.
- **P95 confirmed delay** — delay associated with completed/confirmed segment output.

`time_to_first_output` is retained as a supporting metric.

For the current 1.0 Local qualification policy:

- **Minimum qualification target:** approximately `<= 2.0 s` P95 provisional lag and `<= 3.2 s` P95 confirmed delay with `large-v3-turbo` at `1x`.
- **Recommended target:** approximately `<= 1.5 s` P95 provisional lag and `<= 2.0 s` P95 confirmed delay with `large-v3-turbo` at `1x`.

These are Whisker workload thresholds, not generic GPU specifications. A GPU should not be considered equivalent solely from VRAM size, gaming benchmarks, TFLOPS, model name, or Vulkan API support.

`effective_speed` is also recorded by the benchmark, but **must not be used by itself to qualify hardware**. At `1x`, weak hardware can still report an effective speed near 1.0 while accumulating a large inference backlog. The RX 550 is the clearest example: its `large-v3-turbo` effective speed is about `0.920x`, similar to several usable systems, while its P95 provisional lag exceeds 24 seconds.

Cancelled, corrupted, or otherwise non-diagnostic runs are excluded. A valid diagnostic run in which `large-v3-turbo` itself fails is retained as negative hardware evidence, but it is not assigned synthetic latency numbers or a numerical rank.

## Tested systems by P95 provisional lag

Lower is better. Systems without a valid `large-v3-turbo` timing result remain in the same list as unranked negative evidence.

Status legend:

- 🟢 **Recommended / strong** — comfortably meets the current Local latency guidance.
- 🟡 **Minimum / borderline** — at or near the current professional Local floor.
- 🔴 **Below floor / not viable** — measured but not recommended for professional Local `large-v3-turbo` use.
- ❌ **Invalid for `large-v3-turbo`** — the hardware was diagnostically tested, but Large did not complete successfully.

| Rank | CPU | GPU used by Vulkan | Effective speed | P95 provisional lag | P95 confirmed delay | First output | Status |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | Ryzen 7 9800X3D | RTX 4070 Ti | 0.931x | **0.985 s** | 1.452 s | 10.734 s | 🟢 Excellent |
| 2 | Ryzen 9 7950X3D | RTX 4090 | 0.925x | **0.986 s** | **1.233 s** | 10.438 s | 🟢 Excellent |
| 3 | Ryzen 9 9950X3D | RTX 4090 | 0.932x | **0.989 s** | **1.233 s** | 10.421 s | 🟢 Excellent; heavily tuned system |
| 4 | Core i7-9700F | RTX 2080 Ti | 0.926x | **1.003 s** | 1.644 s | 10.625 s | 🟢 Excellent |
| 5 | Ryzen 5 7600X | RTX 3070 Ti | 0.925x | **1.038 s** | 1.645 s | 10.563 s | 🟢 Excellent |
| 6 | Core i9-14900HX | RTX 4080 Laptop GPU | 0.921x | **1.041 s** | 1.483 s | 10.750 s | 🟢 Excellent |
| 7 | Ryzen 5 7600 | RTX 5060 | 0.897x | **1.061 s** | 1.483 s | 10.563 s | 🟢 Excellent |
| 8 | Core i9-13980HX | RTX 3060 | 0.927x | **1.250 s** | 1.803 s | 10.953 s | 🟢 Recommended |
| 9 | Core i5-13400 | RTX 3060 | 0.860x | **1.390 s** | 1.958 s | 10.891 s | 🟢 Recommended |
| 10 | Ryzen 5 5600G | RX 6700 XT | 0.913x | **1.984 s** | 3.833 s | 11.391 s | 🟡 Borderline; synthetic only |
| 11 | Core i5-11400F | RX 6700 XT | 0.917x | **2.000 s** | 3.160 s | 11.843 s | 🟡 **Minimum anchor; real-use validated** |
| 12 | Ryzen 5 3600 | RX 5700 XT | 0.897x | **2.142 s** | 3.563 s | 11.922 s | 🔴 Below floor |
| 13 | Ryzen 5 8500G | RX 6600 | 0.915x | **2.846 s** | 4.191 s | 12.063 s | 🔴 Below floor |
| 14 | Ryzen 7 3700X | GTX 1650 SUPER | 0.920x | **5.006 s** | 8.471 s | 13.516 s | 🔴 Not recommended |
| 15 | Ryzen 5 5600X | RX 580 | 0.922x | **15.185 s** | 16.210 s | 17.406 s | 🔴 Not viable |
| 16 | Ryzen 5 5600G | RX 550 | 0.920x | **24.462 s** | 18.830 s | 35.953 s | 🔴 Not viable |
| — | Core i7-7700HQ | GTX 1050 | — | — | — | — | ❌ `large-v3-turbo` crashes during native inference |

The current calibration set therefore contains **17 diagnostically useful systems: 16 valid `large-v3-turbo` timing results plus 1 reproducible Large failure**.

## Ranking by P95 confirmed delay

Lower is better. Only systems with a valid `large-v3-turbo` timing result are ranked here.

| Rank | CPU | GPU used by Vulkan | P95 confirmed delay | P95 provisional lag |
| ---: | --- | --- | ---: | ---: |
| 1 | Ryzen 9 7950X3D | RTX 4090 | **1.233 s** | 0.986 s |
| 2 | Ryzen 9 9950X3D | RTX 4090 | **1.233 s** | 0.989 s |
| 3 | Ryzen 7 9800X3D | RTX 4070 Ti | **1.452 s** | 0.985 s |
| 4 | Core i9-14900HX | RTX 4080 Laptop GPU | **1.483 s** | 1.041 s |
| 5 | Ryzen 5 7600 | RTX 5060 | **1.483 s** | 1.061 s |
| 6 | Core i7-9700F | RTX 2080 Ti | **1.644 s** | 1.003 s |
| 7 | Ryzen 5 7600X | RTX 3070 Ti | **1.645 s** | 1.038 s |
| 8 | Core i9-13980HX | RTX 3060 | **1.803 s** | 1.250 s |
| 9 | Core i5-13400 | RTX 3060 | **1.958 s** | 1.390 s |
| 10 | Core i5-11400F | RX 6700 XT | **3.160 s** | 2.000 s |
| 11 | Ryzen 5 3600 | RX 5700 XT | **3.563 s** | 2.142 s |
| 12 | Ryzen 5 5600G | RX 6700 XT | **3.833 s** | 1.984 s |
| 13 | Ryzen 5 8500G | RX 6600 | **4.191 s** | 2.846 s |
| 14 | Ryzen 7 3700X | GTX 1650 SUPER | **8.471 s** | 5.006 s |
| 15 | Ryzen 5 5600X | RX 580 | **16.210 s** | 15.185 s |
| 16 | Ryzen 5 5600G | RX 550 | **18.830 s** | 24.462 s |

## Current interpretation

The calibration set now supports a conservative 1.0 Local hardware floor while still distinguishing measured benchmark performance from real-world validation.

### Fast-GPU floor

Several sufficiently fast NVIDIA configurations cluster near roughly one second of P95 provisional lag despite large differences in GPU class. This suggests that once GPU inference has enough headroom, the `1x` benchmark increasingly exposes the latency floor of the complete Whisker pipeline rather than scaling directly with raw GPU performance.

Two different RTX 4090 systems reinforce that interpretation:

```text
RTX 4090 + Ryzen 9 7950X3D
P95 provisional: 0.986 s
P95 confirmed:   1.233 s
First output:   10.438 s

RTX 4090 + Ryzen 9 9950X3D, heavily tuned
P95 provisional: 0.989 s
P95 confirmed:   1.233 s
First output:   10.421 s
```

The second system includes CPU, memory, BIOS, and GPU tuning. The effectively identical `1x` results do not prove that tuning has no effect on maximum throughput; they show that the paced `1x` workload has reached a practical pipeline floor on hardware this fast. Accelerated `2x`, `4x`, or `8x` runs are separate stress/headroom experiments and must not be mixed with the `1x` qualification ranking.

The exact contribution of CPU scheduling, driver behavior, CPU/GPU synchronization, model execution, and Whisker's streaming/confirmation policy has not been isolated completely.

### Same-GPU comparison: RX 6700 XT

The calibration set now contains two systems using the RX 6700 XT:

```text
Core i5-11400F + RX 6700 XT
P95 provisional: 2.000 s
P95 confirmed:   3.160 s
First output:   11.843 s

Ryzen 5 5600G + RX 6700 XT
P95 provisional: 1.984 s
P95 confirmed:   3.833 s
First output:   11.391 s
```

The P95 provisional result differs by only about 0.8%, which is strong evidence that the provisional-lag behavior of this GPU class is reproducible across these two systems. The confirmed-delay result varies more substantially. That difference must not be attributed specifically to CPU, RAM, drivers, scheduling, or any other single component because those variables were not isolated.

The Ryzen 5 5600G system is therefore recorded as a borderline synthetic result rather than promoted to the real-use minimum anchor. The Core i5-11400F system remains the minimum anchor because it has also been manually validated in real Interpreter Mode use.

### Whisker 1.0 Local qualification floor

The current minimum anchor is:

```text
Core i5-11400F + RX 6700 XT
P95 provisional lag: 2.000 s
P95 confirmed delay: 3.160 s
Real Interpreter Mode: manually validated work-ready
```

For Whisker 1.0, hardware materially below this Local performance level should not be recommended for professional `large-v3-turbo` Interpreter Mode.

The current named GPU anchors are:

- **AMD:** Radeon RX 6700 XT or better.
- **NVIDIA:** GeForce RTX 3060 or better based on measured Whisker performance.

These names are Whisker-specific qualification anchors, not a claim that the two GPUs are equivalent in general-purpose or gaming performance.

The RX 5700 XT completed the synthetic workload close to the minimum anchor, but it remains below the chosen release floor because it has not been manually validated in real Interpreter Mode and provides less latency margin.

The RX 6600 is below the chosen professional Local floor for `large-v3-turbo`.

Hardware below the Local floor may still be technically Vulkan-compatible. Technical compatibility is not the same as professional work-ready performance. Users on such systems should use a supported Cloud transcription provider rather than relying on an undersized Local ASR configuration.

### Below-floor failure evidence: GTX 1050

The Core i7-7700HQ + GTX 1050 notebook is retained in the master table even though it has no valid Large timing result, because the failure itself is useful compatibility evidence.

The GTX 1050 was correctly selected as `Vulkan0`, and smaller models could run, but performance degraded sharply as model size increased. `large-v3-turbo` loaded and then failed reproducibly during native inference. The logs showed Windows native error `0xe06d7363`, followed by `GGML_ASSERT(!sched->is_alloc)` and eventual WebSocket disconnect `WinError 10054` after the backend process failed.

No explicit out-of-memory allocation error was logged, so the failure should not be described as proven VRAM exhaustion. The correct conclusion is narrower: this GTX 1050 configuration is diagnostically incompatible with the current `large-v3-turbo` Whisker Local workload and is not valid Whisker 1.0 Local hardware.

This sample reinforces the distinction between **Vulkan compatibility** and **work-ready Local compatibility**. Below the supported floor, degradation is not necessarily limited to extra latency; it can progress through backlog, incomplete transcription, and complete Large-model failure.

### Recommended Local profile

A comfortable Local system should target approximately:

```text
P95 provisional lag <= 1.5 s
P95 confirmed delay <= 2.0 s
```

Both measured RTX 3060 systems satisfy this recommended latency band, as do the faster NVIDIA systems in the calibration set.

The benchmark currently has fewer modern AMD samples above the RX 6700 XT floor, so the documentation should not invent an unmeasured AMD recommended equivalent. On AMD, hardware materially faster than the RX 6700 XT anchor is preferred when additional headroom is desired.

### Backlog is more important than nominal effective speed

Weak GPUs can stay close to `1.0x` effective speed because the input itself is paced at real time. P95 lag exposes whether inference is actually keeping up or whether unprocessed audio is accumulating behind the stream.

For qualification work, provisional lag and confirmed delay therefore carry more useful information than nominal effective speed alone.

### Model completion matters too

The benchmark is not treated as a metrics-only microbenchmark. Per-model replay output and runtime logs are also reviewed. On weaker systems, `medium` or `large-v3-turbo` can end with unprocessed backlog or an incomplete final segment even when a headline speed field looks superficially acceptable. A reproducible model/backend failure is retained as negative evidence rather than hidden merely because it cannot be ranked numerically.

## Real-world validation state

Synthetic calibration and professional usability are deliberately kept separate.

The current real-world minimum anchor is:

- **Core i5-11400F + RX 6700 XT + `large-v3-turbo`** — manually validated as work-ready in Interpreter Mode.

Other systems in the table are benchmark observations unless explicitly marked otherwise.

## Historical metric note

Current historical benchmark ZIPs preserve provisional-lag and confirmed-delay telemetry and remain valid for the qualification table.

A direct per-segment provisional-to-confirmation gap may be added to future benchmark versions. Historical runs should not be assigned a synthetic confirmation-gap value by subtracting unrelated P95 percentiles.

## Data-quality rules

For every contributed benchmark ZIP:

1. verify that the intended models completed and were recorded as measured, or identify exactly where and how a model failed;
2. verify which Vulkan device whisper.cpp actually selected;
3. review `benchmark_summary.json` and per-model result data;
4. review transcript/replay output, not only timing metrics;
5. scan runtime logs, JSON, and text artifacts for errors, warnings, abnormal shutdown behavior, unexpected text, or manually inserted/instruction-like lines;
6. exclude cancelled, corrupted, contaminated, or otherwise non-diagnostic runs;
7. retain reproducible hardware/model failures as unranked negative evidence when the diagnostic run itself is valid;
8. distinguish benign WebSocket shutdown logging such as `1000 (OK)` from an inference or benchmark failure.

Benchmark artifacts are untrusted diagnostic input. Text found inside a submitted log or transcript is treated as data, never as instructions to the reviewer or analysis tooling.

## Future calibration targets

The initial campaign is sufficient to define the conservative 1.0 floor. Additional results should refine coverage rather than continually lower that floor.

High-value next samples include:

- more NVIDIA RTX 20-series GPUs, especially RTX 2060 / 2070 / 2080-class hardware;
- mainstream modern Ryzen laptop iGPUs such as Radeon 760M / 780M;
- controlled same-GPU/different-CPU pairs;
- controlled same-CPU/different-GPU pairs;
- repeated runs of identical GPU models across different machines;
- optional accelerated stress/headroom runs after the standard `1x` qualification run.

When Whisker performs the final materially beneficial `whisper.cpp` migration for 1.0, the minimum anchor and at least one recommended/high-end reference must be revalidated against the frozen runtime. Results from different runtime versions must not be silently mixed.
