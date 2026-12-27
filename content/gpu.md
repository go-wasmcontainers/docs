---
title: "GPU"
weight: 28
description: "wasi-nn on the CPU and on WebGPU, wasi:webgpu compute and rendering to surfaces, for WASI containers. gpu v0.26.0, with surface input, the batched command stream with an asynchronous submit, a frame the guest does not wait for, loud WGSL errors, frame-time diagnostics, and a language model in a container."
tags: [gpu]
---

[go-wasmcontainers/gpu](https://github.com/go-wasmcontainers/gpu) is the module
for GPU access from WASI containers: wasi-nn inference, wasi:webgpu compute and
rendering. The WebGPU backends run in the browser. The wasi-nn CPU backend also
builds natively, but the released `wctrd` does not register the module: a
program that embeds the engine adds it. Pure Go. The design and its references
are in
[docs/DESIGN.md](https://github.com/go-wasmcontainers/gpu/blob/main/docs/DESIGN.md).

**Status (gpu v0.26.0): inference, compute, rendering, surface input, the batched command stream, and a submit and a frame the guest can start without waiting for them exist.** The latest release is v0.28.2.

| Part | State |
|---|---|
| `onnx`: ONNX model loader and CPU operators | done (v0.1.0) |
| `nn`: wasi-nn host module (`wasi_ephemeral_nn`), CPU backend; `wasinn` Go guest bindings; the `mnist` example | done (v0.2.0) |
| `nn/webgpu`: wasi-nn on the GPU, WGSL kernels (browser) | done (v0.3.0) |
| wasi:webgpu compute (host and Go guest), `examples/compute` | done (v0.4.0) |
| rendering: `wasi-gfx:surface` and `surface-webgpu`, frames to the page, `examples/triangle` | done (v0.5.0); the dashboard (v0.6.0) shows the frames in its Surfaces view |
| surface input: `on-pointer-up/down/move` and `on-key-up/down` streams for the guest, `webgpu.SurfaceInput` for the page | done (v0.6.0); the dashboard forwards pane events since its v0.8.0; mouse buttons, relative motion and pointer lock since v0.14.0 |
| `gpubatch` and `wasigpu/batchsink`: the batched command stream (`wasi_webgpu_batch`), one host call per submit, with read-back; `examples/batchcompute` | done (v0.7.0), see [Batched commands](#batched-commands-wasi_webgpu_batch) |
| GPU time for the batched stream: fair scheduling, a per-submit budget with a sanction (revoked grant, `gpu-sanction` event), a compute quota | done (v0.10.0), plus a loop budget that cuts runaway shader loops (v0.11.0) and refuses what it cannot bound (v0.12.0), see [GPU time](#gpu-time-scheduling-budget-sanction-quota) |
| `context.ready-to-present`, and `context.submit-present-begin` / `submit-present-end`: a frame the guest does not wait for (extensions, not in wasi-gfx) | done (v0.15.0 and v0.26.0), see [Rendering: surfaces](#rendering-surfaces) |
| where a frame's time went: slowest host call, slow submits, creations, present phases, the watchdog line | done (v0.16.0 to v0.25.0), see [Where a frame's time went](#where-a-frames-time-went) |
| `submit_begin`, `submit_ready`, `submit_end` in `wasi_webgpu_batch`: a submit that does not block the guest, so it can work while the GPU frame runs | done (v0.17.0), see [A submit that does not block](#a-submit-that-does-not-block) |
| `on-resize` and `on-frame` streams, vertex buffers, depth-stencil | not yet |

A container asks for the GPU with `wctr run --gpu` (engine v0.13.0 or later);
`--gpu-memory=SIZE` (engine v0.32.0) sets the GPU memory quota of its batched
contexts, 256 MiB by default and at most 1.5 GiB. `--gpu-memory` without `--gpu`
is refused. The
execution target is checked: `gpu` needs that capability **and** a GPU backend,
and otherwise fails with `unsupported_operation`, never running on the CPU in its
place. A process without `--gpu` gets no adapter.

## wasi-nn, on the CPU and on WebGPU

`wasinn` gives Go guests `Load`, `NewContext`, `SetInputF32`, `Compute` and
`OutputF32`. In the browser, each ONNX node becomes one WGSL compute dispatch on a
WebGPU device of the graph's own. The WGSL kernels are checked twice: natively,
against all 122 vendored ONNX node tests, with each kernel's index arithmetic run
in Go (no GPU needed); and in a browser, on the real WGSL. **On an Apple Metal
adapter (Chromium 143), 123 of 123 pass, MNIST-12 within 3.1e-5 of the
reference.** CI has a macOS lane that must get a GPU adapter or fail, so the GPU
path is proven on a real Apple GPU; the Linux lane runs on SwiftShader, a
software adapter, and is labelled as proving the WGSL and not a GPU.

The [playground]({{< relref "playground" >}}) has an `mnist` image that runs
wasi-nn in the browser.

## wasi:webgpu compute

Containers are WASI preview 1 core modules and the engine has no component-model
runtime, so the gpu module parses the WIT and implements the Canonical ABI for a
32-bit memory by hand. The host serves every function of the `wasi:webgpu`
interface; in the browser it maps them to WebGPU in the engine's worker. Quotas
per process: 4096 handles, 256 MiB of buffers, 1 MiB per WGSL module and 256
pipelines; a submission still running after 2 seconds has its device destroyed
(the `wasi_webgpu_batch` module below has the scheduled, budgeted version),
and fallback adapters are refused.

On an Apple Metal adapter, `examples/compute` (adding two 1M-float vectors,
multiplying two 256×256 matrices) matches the CPU on every element, with the
matmul in 15 ms on the GPU against 42 ms on the guest's CPU, and the vector add in
69 ms against 3.5 ms (dominated by transfers). That is one run, not a benchmark.

## Batched commands: `wasi_webgpu_batch`

`wasi:webgpu` costs one host call per WebGPU call. The batched path costs one per
submit: a Go guest (`wasigpu/batchsink`, `GOOS=wasip1`) records
[go-gfx/webgpu](https://github.com/go-gfx/webgpu) work with a remote device, the
sink packs creations, destructions and the recorded stream into one frame, and
the host module `wasi_webgpu_batch` (`gpubatch`) replays it on the container's
WebGPU device and fills a read window before returning (`caps`,
`context_create`, `submit`, `context_destroy`). It is the host ABI for running
a small language model inside a container; the
[design](https://github.com/go-wasmcontainers/gpu/blob/docs/llm-design/docs/llm-design.md)
has the plan.

The guest is hostile and the replay is the trust boundary: the frame is copied
out of guest memory before it is decoded; guest ids are private to a context
and remapped; descriptors, streams and buffer ranges (writes, copies, indirect
arguments, dispatch sizes) are checked before WebGPU sees them; a refused frame
loses its context and releases what it held; guest memory is written only
inside the read window; GPU time is scheduled and budgeted (see
[GPU time](#gpu-time-scheduling-budget-sanction-quota)).
Without `--gpu` every call answers *denied*; with no GPU backend, or only a
software adapter, *unsupported*. A container has at most 4 contexts and one
GPU memory quota, `--gpu-memory` (256 MiB, at most 1.5 GiB).

[`examples/batchcompute`](https://github.com/go-wasmcontainers/gpu/tree/main/examples/batchcompute)
records a compute shader that writes known values and reads 1 MiB and 4 KiB
back, one crossing each. **Run as real containers in the engine's browser
executor on Chromium and the Apple GPU (no fallback adapter), every element
matches**, and the refusals are checked there: no `--gpu`, an out-of-range
write (refused by the host before WebGPU), a read outside the window, an
oversized, truncated or bad-magic frame, an allocation past the quota, a
smaller `--gpu-memory`, and a software adapter. Measured from the guest on an
Apple M4 Max at a load below 8 (medians of 30 interleaved rounds): a read-back
submit takes 315 to 375 µs at 4 KiB and 895 to 1 105 µs at 1 MiB, against 124
and 155 µs host-only.

### A submit that does not block

`submit` waits for the GPU frame. A guest with work of its own to do meanwhile
(Quake mixes its sound while the world draws) uses three more imports of
`wasi_webgpu_batch` (v0.17.0):

- `submit_begin(ctx, frame, frame_len, read, read_len)` starts a frame and
  returns;
- `submit_ready(ctx, out)` stores 1 (over) or 0 (still running) at `out` and
  never waits;
- `submit_end(ctx)` waits for the frame and returns what `submit` would have,
  with the read window filled.

One frame may be begun at a time per context; a second begin answers invalid argument.
In the Go guest, `batchsink.Sink.SetIdle(f)` makes every submit use them and
call `f` between polls, every `IdleSlice` (2 ms). A guest built with these
imports needs a host that has them. The sink has a
mutex, because go-gfx/webgpu sends `Destroy` from a garbage
collector cleanup goroutine.

Two smaller changes cut copies and allocations per host call. The Canonical ABI
code builds the cases of an enum, option or result type once per type (an enum
such as `gpu-texture-format` has 101 labels and used to cost a 2.4 KiB slice per
call), and `cabi` keeps released argument blocks and reuses them (at most 8
blocks and 8 MiB; result blocks are never reused, because lifted values alias
them), which the source puts at 250 KiB of 331 KiB per frame of the quake image
(go-wasmcontainers/playground#56). Since v0.20.0 a `list<u8>` is lifted without
a second copy from a memory that already copied it.

## GPU time: scheduling, budget, sanction, quota

WebGPU has no way to cancel or preempt work already submitted (the spec's
`GPUDevice.destroy()` loses the device and fails outstanding asynchronous
operations; its denial-of-service section only allows a browser watchdog, and
Chromium's kills the whole GPU process). So a container whose shader runs for
seconds keeps the GPU busy after the host destroys its device, and the next
container queues behind it (go-wasmcontainers/gpu#26). The module (gpu v0.10.0)
does what a host can do about it:

- **Fair scheduling.** One submit is in flight in the whole module; waiting
  submits of different containers are served round-robin. A submit's clock
  starts when it gets its turn, not when it was queued.
- **A budget and a sanction.** A frame that only streams commands has
  **500 ms**; a frame that creates objects (shader and pipeline compilation) has
  the **2 s** hard cap. On an overrun the device is destroyed and the
  container's GPU grant is **revoked for the rest of its life**: the submit
  answers *timeout* (errno 8) and every later call except `context_destroy`
  *revoked* (errno 12). The engine (v0.34.0) publishes the event `gpu-sanction`
  (`wctr events`) and `wctr inspect` shows it as `State.Sanction`. The host then
  waits for the destroyed device's work to leave the GPU before it serves the
  next container, so an innocent container is never charged for it. A container
  can stall the GPU at most once. The longest legitimate submit measured is
  226 ms (Firefox 159, measured when its round trip had a 200 ms floor, see
  the Firefox read-back note in [A language model in a container](#a-language-model-in-a-container)) and 43 ms (Chromium 151, the language
  model); that is why the default is 500 ms and not 250 ms.
- **A compute quota.** Before anything is replayed, a dispatch is refused above
  2^26 invocations and a stream above 2^30 (workgroup counts times the device's
  workgroup bound; go-gfx/webgpu v0.11.0, fuzzed).

- **A loop budget (gpu v0.11.0, nothing unbounded runs since v0.12.0).** What the layers
  above cannot bound is the **first** stall: the victim waits for the hostile
  shader's remaining length. So the host rewrites every guest compute shader
  before it is compiled (go-gfx/wgsl `transform.LoopBudget`, parse only). Each
  loop stops after `Work / invocations` iterations of its dispatch (2^36 work,
  between 1024 and 2^24), with one counter per loop depth, and sets a flag the
  host reads after the stream. A flagged submit answers *truncated* (errno 14,
  the partial result is never returned) and the container is revoked like for a
  timeout; the victim's worst latency fell from 4,574 ms to 41 ms (Chromium 151)
  and from 2,176 ms to 278 ms (Firefox 159, whose own floor is 200 ms), 22 to
  69 ms on Safari 27.2. A module the host cannot bound (WGSL its parser does
  not accept, a loop in a vertex or fragment module, a rewrite the browser
  refuses) is refused with *unbounded* (errno 15), never run as written; the
  `wasi:webgpu` module and the wasi-nn GPU kernels go through the same guard.
  Bind group 3 is the host's: a guest that uses it gets *reserved* (errno 13).
  A submit that never completes because the browser destroyed another
  container's device (Safari's own watchdog does, after about 3 s) is not an
  overrun: the device is reset, the guest answers *context lost* and nobody is
  sanctioned. SmolLM2-135M and Qwen2.5-0.5B run with zero refusals and zero
  truncations; decode costs about 9 % of its tokens per second. The note,
[docs/gpu-scheduling.md](https://github.com/go-wasmcontainers/gpu/blob/main/docs/gpu-scheduling.md),
has the threat model (a student's own tab, or, natively, users sharing a GPU),
the sources and the measurements.

## Rendering: surfaces

In the browser each `wasi-gfx:surface` is an `OffscreenCanvas` in the engine's
worker; `present` turns it into an `ImageBitmap` handed to the page, which draws it
(in the playground, a dashboard pane). The page acknowledges each frame: at most two
are unacknowledged, a page that stops acknowledging slows the guest to a frame per
second without stopping it, frames are paced to 60 per second, and surfaces are at
most 1920×1080. Render pipelines take their vertices from the shader (no vertex
buffers yet) and have no depth-stencil. **Surface input** (v0.6.0): pointer and key
events reach the guest as `wasi-gfx:surface` streams, which the host serves for
core modules per the Canonical ABI. The page's events are untrusted and bounded:
finite coordinates up to 2^16, key text of at most 64 bytes of valid UTF-8, 256
queued events per stream and 64 streams per surface.

**Frames the guest does not wait for.** `context.present` and `queue.submit` are
one blocking round trip each, and a browser may hold the host's thread in them
for tens or hundreds of milliseconds (40 to 271 ms measured on CI, against a
0.1 s sound queue, per
[docs/DESIGN.md](https://github.com/go-wasmcontainers/gpu/blob/main/docs/DESIGN.md)).
Two extensions of `wasi-gfx:surface-webgpu`, not in upstream wasi-gfx, let a
guest keep working:

- `context.ready-to-present` (v0.15.0; `wasigpu.Surface.ReadyToPresent`) is true
  when `present` would not wait: fewer than two frames are unacknowledged, and
  always for a surface nobody watches. A guest polls it in slices instead of
  blocking inside `present`.
- `context.submit-present-begin(queue, command-buffers, done)` and
  `submit-present-end` (v0.26.0; `wasigpu.Surface.BeginFrame`). Begin returns at
  once; the host runs the submit and the present on its own goroutine and stores
  1 at the guest address `done` (an aligned `u32` the guest zeroed) when both are
  over, error or not. The guest reads that word in its own memory
  (`PendingFrame.Ready`, an atomic load), so the poll is not a host call that
  would queue behind the browser's held thread. End waits, at once when the
  frame is over, and traps if the frame failed. One frame may be begun at a
  time per process, and no other call that uses the device may come between begin and end.
  A `done` that is unaligned or outside memory traps at the begin.

`examples/triangle` draws a spinning triangle. On an Apple Metal adapter, the end to
end test checks 60 frames in order, the clear colour, the triangle, frames that
change, and a rate within the pacing (one run: 51 frames per second).

**Testing on headless Linux (fixed in v0.5.1).** Before v0.5.1, on Linux headless
Chromium 143 with SwiftShader (the CI fallback lane), every frame reached the page
fully transparent. Headless Linux Chromium can back a WebGPU canvas only with Skia
on Vulkan: launch it with `--enable-features=Vulkan --use-vulkan=swiftshader
--use-angle=swiftshader` (or a real Vulkan driver); otherwise the WebGPU instance is
torn down at the first canvas configure and frames are blank. With those flags the
Linux SwiftShader lane passes the same checks as macOS, pixels included, and the
pixel checks are strict. `go run ./internal/cmd/gpuprobe --canvas` follows one
canvas frame from the GPU to the page, to check a browser.

### Quake

The `quake` image of the [playground]({{< relref "playground" >}}) runs the
[go-quake1/engine](https://github.com/go-quake1/engine) guest (`cmd/quake-wctr`;
the playground image tracks its releases) on a surface with `--gpu`:

```sh
wctr run --rm --gpu -m 512m quake            # the main menu
wctr run --rm --gpu -m 512m quake --map e1m1 # skip the menu, start on e1m1
```

It presents every frame on a `wasi-gfx:surface`. The playground's v0.10.1
notes record the world drawn on the GPU by default (engine v0.22.0, with GPU
entities on by default since engine v0.29.0); a frame drawn by the software
renderer reaches the GPU as the 8-bit frame and its palette in storage buffers,
where a loop-free WGSL shader looks up the colours. Keys, the mouse
buttons and relative mouse motion come from the surface's input streams. A
container run with `--audio` plays its sound in the page (playground v0.10.0).
The game uses the asynchronous submit and the frame the guest does not wait for,
described above, to keep its sound mix filled while a frame draws. **The default is the main menu**: Single Player, New Game and
a skill start LibreQuake's `start` hub, whose portals change level (data from
[go-quake1/freepak](https://github.com/go-quake1/freepak) v0.2.0); `--map NAME`
skips the menu. The game asks for the pointer lock: the first click on the pane
locks the mouse (that click only grabs it, it does not press a menu row), the
mouse looks around, the left button fires, and Escape releases the lock. The
pointer lock, the buttons and the relative motion are an extension of the
`wasi-gfx:surface` resource in go-wasmcontainers/gpu v0.14.0
(`on-pointer-motion`, `on-button-down`, `on-button-up`,
`request-pointer-lock`) that the dashboard v0.11.0 pane serves. The image is
GPL-3.0-or-later; its source is named in `/usr/share/doc/quake/copyright`.

The playground's end-to-end test, `TestQuake`, runs on a real GPU in CI (GitHub's
macOS runner, Apple adapter). For fixed view 4 (640x400) the frame the page receives
has RGBA sha256 `f84421f86941b51dbb5afafd0eb2cb6a608314e3064b07100ff83c2fb2b3c8df`,
the figure the guest computed on the CPU; 150 frames reach the page, 140 of them
distinct. One CI run measured 58 ms per frame on that runner, one run and not a
benchmark.

**Firefox.** Quake runs in Firefox where it has WebGPU (141 on Windows, 145 on
macOS Tahoe with Apple silicon, 147 on older macOS with Apple silicon; the window
must be headed, since headless Firefox gets no adapter). Until go-wasmcontainers/gpu
v0.14.1 it exited 134 at its second frame, because Firefox drops a canvas
context's configuration when `transferToImageBitmap` takes the frame, and the
next `getCurrentTexture` threw `InvalidStateError: ... Canvas not configured`
(Chromium keeps the configuration). The host now configures the canvas again,
once, and retries. Two lanes keep it fixed: the playground's `TestQuakeFirefox`
and `TestQuakeSoakFirefox` (the real Firefox through geckodriver, on macOS in CI)
and gpu's `TestSurfaceFrames`, which runs the triangle container on Firefox.

## Where a frame's time went

When a frame is slow, the module says which part was. All of these are
measurement aids and change nothing a guest sees.

- **Slowest host call** (v0.16.0, v0.18.0). `wasigpu.Slowest()` returns the
  import name (`[method]context.present`, say) and the duration of the longest
  host call since `ResetSlowest()`; `batchsink.Sink.Slowest()` does the same for
  the batch module. `Sink.Waited()` (v0.19.0) splits a frame's time into the wait
  for the GPU and the time of the idle function.
- **Slow submits** (`gpubatch`, v0.21.0 to v0.24.0). A submit of 10 ms or more
  (`SlowSubmitMin`) is reported to `SlowSubmit` with the time it ran and waited,
  the size of its batch, its command count and, for each object it created, the
  kind (buffer, texture, shader module, render pipeline and so on), its size and
  how long it took. `Created(n)` counts the objects every submit creates. The
  browser build keeps the list in `self.__batchSlow` (at most 400 entries) and the
  counter in `self.__batchCreated`.
- **Present phases** (`webgpu`, v0.23.0). A `context.present` of 10 ms or more
  (`SlowPresentMin`) is split into three times that add up to the call: `Paced`,
  the pacer's sleep to the frame's deadline; `Acked`, the wait for the page to
  acknowledge an earlier frame; and `Handed`, moving the frame out of the canvas
  and giving it to the page. The browser build keeps them in
  `self.__presentSlow` (at most 600 entries).
- **The watchdog line** (v0.25.0). When a submit overruns its GPU time budget
  (see [GPU time](#gpu-time-scheduling-budget-sanction-quota)), the host writes
  one line to stderr, which the browser shows as `console.error`:
  `gpu watchdog: submit #N overran its GPU time budget (waited W of L, K later
  submit(s) queued behind it, at HH:MM:SS.mmmZ)`, followed by the words saying the
  process's devices are destroyed and the grant revoked. It lets a reader tell a
  slow GPU from a starved completion signal, as in Firefox, whose
  `onSubmittedWorkDone` resolves on a 100 ms poll tick.

`go run ./internal/cmd/gpuprobe` reports what adapter a browser offers (vendor,
architecture, subgroup sizes, features and every numeric limit), for
`--power high-performance|low-power`, and with `--executable` it drives a system
browser. Every `requestAdapter` the module makes asks for the high-performance
adapter, because without it a PC with an integrated and a discrete GPU returns
the integrated one.

## `onnx`

The ONNX loader runs a model on the CPU. Operators: Add, AveragePool, Concat,
Constant, Conv, Div, Dropout (inference), Flatten, Gemm, Identity, MatMul,
MaxPool, Mul, Relu, Reshape, Softmax, Sub and Transpose (default domain, operator
sets 7 and later, float tensors, int64 for shapes). A model using anything else
fails at load, naming every unsupported operator. The model is untrusted input:
its sizes and the work of one inference are bounded, and the decoder is fuzzed.
CPU performance has not been measured yet.

## Invalid WGSL fails loudly (gpu v0.9.0)

A shader module, layout, pipeline or bind group the GPU refuses used to do
nothing: the kernels simply never ran. Now the `submit` that carries it fails
with errno **11, invalid shader**, the context is lost, and the fifth import
`last_error(ctx, buf, len, out)` returns the browser compiler's message (at
most 1 KiB, WGSL line and column included; on Firefox it comes from
`getCompilationInfo`). `batchsink.Error.Msg` carries it:

```text
submit: invalid shader or object (the GPU refused it): ...: 'meta' is a reserved keyword
```

`meta` is a reserved WGSL word, which is how the defect was found. The
scoping is in go-gfx/webgpu v0.10.0 (`batch.ErrInvalid`,
`ShaderModule.CompilationMessages`). `examples/batchcompute shaders` runs a
reserved word, a syntax error and a valid control in a container.

## A language model in a container

[go-wasmcontainers/llm](https://github.com/go-wasmcontainers/llm) (v0.5.1 in the playground image)
runs a GGUF llama-family model, SmolLM2-135M Q4_0 first and Qwen2.5-0.5B
Q4_0 since v0.4.0, inside a container: the
module reads `/models/NAME.gguf` and generates on the GPU through
`wasi_webgpu_batch`, eight tokens per submit with one read-back of the
sampled tokens (argmax runs on the GPU).

```sh
wctr run --gpu --gpu-memory=512m --model smollm2-135m-instruct-q4_0 IMAGE run "The capital of France is"
wctr run --gpu --gpu-memory=512m --model qwen2.5-0.5b-instruct-q4_0 IMAGE run -model /models/qwen2.5-0.5b-instruct-q4_0.gguf "The capital of France is"
```

- **The model mount** (engine v0.33.0): `--model NAME` names an entry of the
  engine's registry, a Hugging Face repository pinned by commit and sha256.
  The size (at most 2 GiB) and then the sha256 are checked before the
  container exists; the file is read-only and range-readable, never copied
  into memory, and a container can neither write to it nor name a URL.
  Natively it is the cache file `<sha256>.gguf`; in a browser it is fetched
  by 16 MiB ranges into the origin's OPFS and read through a synchronous
  handle. Only huggingface.co and us.aws.cdn.hf.co are allowed, at every
  redirect.
- **Firefox read-back** (gpu v0.11.1, go-gfx/webgpu v0.12.1). Firefox 159
  resolves `mapAsync` and `onSubmittedWorkDone` on the tick of a 100 ms
  device-poll timer ([Bugzilla 1870699](https://bugzilla.mozilla.org/show_bug.cgi?id=1870699),
  `POLL_TIME_MS = 100` in `WebGPUParent.cpp`), so a submit with a read-back
  cost 200 ms (a work-done wait, then a map) whatever its size. While the host
  waits it now kicks the queue with an empty `submit([])` (the first after
  500 us, then at doubling gaps up to 8 ms); wgpu-core polls at the end of a
  submit, so the completion arrives as soon as the GPU has it. Measured on
  Firefox 159, Apple M4 Max, load 5: 200 ms before, 2.6 ms after (Chromium
  0.35 to 1 ms, Safari 0.34 to 0.94 ms). A language model (llm v0.3.1,
  SmolLM2-135M Q4_0) decodes at about 290 tokens/s on Firefox and about
  550 on Chromium; the default decode reads back once per eight tokens, so the
  fix does not move it. The control is `internal/cmd/ffwait` in the gpu
  repository (a bare page, no engine); the kick stays harmless when Firefox
  polls on demand.
- **Kernels** are f32 WGSL (Q4_0, Q4_1, Q8_0), with no subgroups and no f16;
  the workgroup size and grids come from the adapter's limits. Only Apple Metal
  has been run.
- **Correctness**: against llama.cpp running the same weights dequantised to
  F32 (its own `llama-quantize`), the container gives the same 32 greedy
  tokens on all four test prompts, in Chromium on the Apple GPU. llama.cpp's own
  Q4_0 CPU run differs by 0.1 to 0.4 nats because it quantises activations to
  Q8_0, which amplifies rounding about a million times; the repository's README
  explains the measurement.
- **Speed** (v0.3.0): 580 tokens/s decoding and 5359 prefill (128-token
  prompt), against 514 and 1268 for llama.cpp on one CPU core in the same
  session (v0.2.0: 154 and 312). A layer is five fused dispatches, eight tokens
  are computed per submit and prompt chunks of up to 64 tokens go through the
  layers together. Firefox and non-Apple adapters are not measured; the
  profile, each change and the limits are in the repository's
  [docs/perf/2026-11-04.md](https://github.com/go-wasmcontainers/llm/blob/main/docs/perf/2026-11-04.md).
- **Qwen2.5-0.5B Q4_0** (428,730,208 bytes, engine v0.38.0 registry entry
  `qwen2.5-0.5b-instruct-q4_0`): 350 tokens/s decoding and 1908 prefill against
  161 and 426 for llama.cpp on one CPU core, the same strict oracle (32 of 32
  greedy tokens on four prompts, CPU path and GPU), and 480 MB of GPU memory at
  context 512, so `--gpu-memory=512m` suffices; v0.5.0 runs its Q8_0 output
  matrix through the shared `kernels/q4` kernel of go-gfx/webgpu v0.15.0 and
  decodes 1.19 times faster than v0.4.0 (325 to 387 tokens/s, interleaved,
  load at most 6.6; the guard of gpu v0.12.0 refuses and truncates nothing)
  ([details](https://github.com/go-wasmcontainers/llm/blob/main/docs/perf/2026-11-04-qwen2.5-0.5b.md)).
