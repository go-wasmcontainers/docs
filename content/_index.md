---
title: "go-wasmcontainers documentation"
linkTitle: "Home"
type: docs
cascade:
  type: docs
description: "A container engine whose containers are WASI modules, compatible with the Docker Engine API, in pure Go (CGO=0), with an in-browser playground for cloud and container training labs."
---

**go-wasmcontainers runs WASI modules as containers.** A container here is a
`wasip1/wasm` module: the image is an OCI image whose platform is `os=wasip1`,
`arch=wasm`, the `wctr` command line talks to the `wctrd` daemon over
`/var/run/wctr.sock`, and the module runs in [wazero](https://wazero.io), a
pure-Go WebAssembly runtime, instead of in a Linux kernel. `wctrd` serves a
subset of the Docker Engine API.

{{< callout type="info" >}}
**Engine v0.53.6 is released** (v0.53.6: a new `wctrd` started on the socket of a running v0.53.3 or older refuses to start and leaves that daemon's containers alone; v0.53.5: [published ports]({{< relref "networking" >}}#published-ports-engine-v0220-native) work for a container that is only on a relay network, and the engine waits up to 1 second for the bytes already sent when a process exits by itself; v0.53.4: [one `wctrd` per data root]({{< relref "commands" >}}#one-wctrd-per-data-root), read it before you upgrade; v0.53.3: a stopping `wctrd` leaves its successor's socket alone, and a second signal ends it at once; v0.53.2: closing the engine while a module compiles no longer crashes it; v0.53.1: joining a class follows no HTTP redirect; v0.53.0: stricter internal networks, and the relay's last refusal shown even without a host; v0.52.0: the relay's egress state in `wctr network inspect`; v0.51.0: internal networks; v0.40.0: `run --audio`; v0.37.0: `run --model`; v0.32.0: `run --gpu-memory`; v0.31.0: `lineedit`, a line editor module that `wctr` and the guest shell share). Up to v0.30.0: `run -i` and `-t`, `wctr attach` and `start -ai` (a container's own stdin and terminal, detach keys, resizes), health checks (`run --health-cmd`, `State.Health`, `health_status` events), restart policies (`run --restart`), published ports (`run -p`, `wctr port`), `wctr exec` (in the browser executor too, and `exec -t` follows window resizes), the WASIX process subset (`sh`,
pipelines, shell-form `RUN`), networks with aliases and several networks per
container, `wctr commit` and `tag`, `wctr build` and `wctr compose` built into
`wctr`, networking ([Networking]({{< relref "networking" >}})), `tar+zstd` layers,
named volumes, `wctr events` and `wctr stats`, containers that survive a restart,
and shell completion. **The playground is live** (v0.13.4, with sound, a Topology tab, networking, Join
class, wasi-nn, GPU surfaces, WASIX, a shell image, `run -it`, `-p` in a tab and a WebDAV file server, `fileshare`):
<https://go-wasmcontainers.github.io/playground/> runs a dashboard and `wctr` in
a browser tab, with no server, and works offline. A second origin for containers'
pages, <https://go-wasmcontainers-usercontent.github.io/>, serves the pages of published ports (`-p`
in a tab of its own, with no sockets): see
[Limitations]({{< relref "limitations" >}}). Everything on the
[roadmap]({{< relref "roadmap" >}}) under "Planned" is **planned**. These pages
describe engine v0.53.6.
{{< /callout >}}

## Why

Teaching containers usually means a Linux machine per learner. A WASI module
needs no kernel, so the same engine runs natively and in a browser tab — which
makes a training lab a web page. The learner types container commands the way
they will at work.

## Pages

- [Playground]({{< relref "playground" >}}): `wctr` in a browser tab
- [Dashboard]({{< relref "dashboard" >}}): a graphical dashboard for the engine (v0.17.7)
- [Getting started]({{< relref "getting-started" >}}): install, and a real session
- [Networking]({{< relref "networking" >}}): sockets, DNS by container name and networks
- [Build]({{< relref "build" >}}): `wctr build` from a Containerfile (build v0.4.1)
- [Compose]({{< relref "compose" >}}): multi-container applications, YAML, JSON or HCL2, with ports, restart policies and health checks (compose v0.7.0)
- [Shell]({{< relref "shell" >}}): a POSIX shell for WASI containers (shell v0.5.1, coreutils v0.6.0)
- [GPU]({{< relref "gpu" >}}): wasi-nn on the CPU and WebGPU, wasi:webgpu compute, rendering to surfaces and surface input (gpu v0.28.2)
- [Commands]({{< relref "commands" >}}): `wctr`, `wctrd`, exit codes and limits
- [Architecture]({{< relref "architecture" >}}): the engine, its API, the executors, the images
- [Performance]({{< relref "performance" >}}): what was measured
- [Limitations]({{< relref "limitations" >}}): what the engine does not do
- [Relay]({{< relref "relay" >}}): `wctr-relay`, the classroom relay and firewall (v0.4.11)
- [Design]({{< relref "design" >}}): design documents for planned parts, such as the [classroom network]({{< relref "design/classroom-network" >}})
- [Roadmap]({{< relref "roadmap" >}}): what is planned
- [FAQ]({{< relref "faq" >}}): why `wctr`, and not `docker` or `ctr`
- [References]({{< relref "references" >}}): the specifications the code is written against

## Repositories

| Repo | Status |
| --- | --- |
| [engine](https://github.com/go-wasmcontainers/engine) | v0.53.6 released (`cmd/wctr` v0.5.1; `lineedit/v0.2.0`) |
| [relay](https://github.com/go-wasmcontainers/relay) | v0.4.11 released |
| [build](https://github.com/go-wasmcontainers/build) | v0.4.1 released (`wctr` v0.5.1 has v0.4.0 built in) |
| [compose](https://github.com/go-wasmcontainers/compose) | v0.7.0 released (built into `wctr`; ports need engine v0.22.0 or later, restart policies v0.25.0, health checks v0.28.0) |
| [shell](https://github.com/go-wasmcontainers/shell) | v0.5.1 released (a line editor on a terminal, now the engine's shared `lineedit`, with Tab completion; `wasix/v0.1.1` with `wasix/exec`; runs on engine v0.17.0 or later; public base image `ghcr.io/go-wasmcontainers/shell:0.5.1` (`:0.5.0` stays published), with coreutils v0.6.0) |
| [gpu](https://github.com/go-wasmcontainers/gpu) | v0.28.2 released (wasi-nn, wasi:webgpu compute, rendering to surfaces, surface input, the batched command stream) |
| [playground](https://github.com/go-wasmcontainers/playground) | v0.13.4 released, live in the browser |
| [dashboard](https://github.com/go-wasmcontainers/dashboard) | v0.17.7 released (Topology tab, sound controls, Open shell; surface input for GPU panes); [live demo](https://go-wasmcontainers.github.io/dashboard/) |
| [docs](https://github.com/go-wasmcontainers/docs) | this site |
| [go-wasmcontainers.github.io](https://github.com/go-wasmcontainers/go-wasmcontainers.github.io) | the landing page |
| [brand](https://github.com/go-wasmcontainers/brand) | logo, icons and social images |
