---
title: "Playground"
weight: 5
description: "A dashboard of WASI containers with a wctr terminal, in a browser tab, with no server. Playground v0.13.5: sound, a Topology tab, a WebDAV file server in the tab (fileshare, explore :PORT), published ports (-p) in a tab of their own, run -it, GPU surfaces, a shell, WASIX, networking, Join class, wasi-nn."
tags: [playground]
---

**<https://go-wasmcontainers.github.io/playground/>** is a dashboard of WASI
containers, images and volumes with a terminal running `wctr`, in a web page.
There is no server: the engine runs in the page (the browser executor,
`runtime/browser`, new in engine v0.2.0). The live page is **playground v0.13.5**
(see [What is new in v0.12.0](#what-is-new-in-v0120); the releases since are
fixes and dependency updates, with a bound on the audio voices buffer in v0.12.2,
a choice of theme, kept between visits, from dashboard v0.17.0 in v0.12.6, and
a handshake between a port's tab and the usercontent origin in v0.13.0, see
[Published ports](#published-ports--p), fixes to updates in v0.13.1 and
v0.13.2, see [Offline and updates](#offline-and-updates), messages for
refused compose file drops in v0.13.3 to v0.13.5, see
[Compose import](#compose-import-and-export-in-the-topology-tab), and a cleaner
stop of the GPU when another tab takes over in v0.13.5).
It is built on engine v0.52.3, dashboard v0.17.4, compose v0.7.0 and gpu v0.28.2. The
notes headed "What is new in" or "What was new in" say what one release added;
the sections from "Published ports" on (published ports, the file server,
completion and editing, what you can type, images and the rest) describe the page
as it is now.

## What is new in v0.12.0

This section describes v0.12.0; the live playground is v0.13.5.

### Quake plays sound, and the Sound panel's mute covers it

`wctr run --rm --gpu --audio -m 512m quake` now plays Quake's sound in the page:
the game sends its voices through `wctr_audio_out` and the page mixes them
(go-quake1/engine v0.56.0, see [Quake with sound]({{< relref "audio" >}}#quake-with-sound)).
The per-container volume and mute of the *Sound* panel apply to it like to any other
container's stream. Sound stays opt-in (`--audio`).

## What is new in v0.11.0

This section describes v0.11.0, on dashboard v0.15.0 and compose v0.7.0; the live playground is v0.13.5.

### Compose import and export in the Topology tab

The **Topology** tab (Alt+5, see [Dashboard]({{< relref "dashboard" >}})) now has the
import control that v0.4.0 lacked:

- **Import compose…** (the button, or dropping files on the page) fills the page's
  in-memory directory. Before it replaces files already held, the page asks you to
  confirm. A **`compose config` preview** shows what the files resolve to.
  Since v0.13.3, when the page refuses a dropped file (too many files, a file that
  is too large, the dashboard not ready, or `?ui=terminal`), its header says why.
  Since v0.13.4 it also does so for a folder or a file the browser cannot read,
  and drops made one after the other are imported in that order: a later one waits
  for the earlier one. Since v0.13.5 the "waiting" line of an earlier drop no
  longer replaces the message about a refused one. If a file never finishes loading, reload the page, then
  import your files again: a reload empties the in-memory directory.
  Ctrl+Shift+X dismisses the message.
- **Export compose** saves a project's resolved compose text as
  `<project>.compose.yaml`. It exports the imported project only; nothing is
  persisted.
- The bounds of the directory are unchanged (at most 64 files, 4 MiB each), and
  expansion has its own budget: **16 MiB** in all across YAML anchors and aliases,
  `extends`, `include`, `.env` interpolation and HCL, so a small document that
  expands into a huge one is refused. compose v0.7.0 makes `Limits.MaxExpanded` one
  budget per `Load`, and accepts a caller-supplied `Meter`.

### Sound on or off, per container and for all

A speaker toggle on each container in the Topology tab, **Mute project** and
**Mute all** turn sound on or off; the *Sound* strip keeps *mute all* and
*unlock audio*. See [Sound]({{< relref "audio" >}}).

## What is new in v0.7.0

- **Engine v0.30.1**: piped standard input, output and error are no longer
  reported to a guest as a terminal, and a guest's exit codes 0 to 255 are kept
  (see [Commands]({{< relref "commands" >}})).
- **`[checked]` or `[mirrored]`** next to each image in `wctr images` and in
  completion, read from `catalog.json`: `[checked]` when the build ran the image
  under the engine and under wasmtime and nothing differed.
- A stale `yq` expectation is removed (it now matches wasmtime byte for byte);
  `gnostic` stays a named difference.

## What was new in v0.6.0

- **A file server in the tab**: the `fileshare` image, then **explore :8080** in
  the ports bar (see [A file server in the tab](#a-file-server-in-the-tab-the-fileshare-image)).
- **The `-p` route relays WebDAV's methods** (`PROPFIND`, `PROPPATCH`, `MKCOL`,
  `COPY`, `MOVE`, `LOCK`, `UNLOCK`; RFC 4918) as well as HTTP's.
- **GPU surface input**: click a surface's pane under **Surfaces** to give it the
  focus, and its pointer presses and keys reach the guest (gpu v0.6.0, dashboard
  v0.8.0). `wctr run --rm --gpu triangle [frames [input]]` with `input` prints what the guest receives,
  such as `pointer-down 80,80` and `key-down key-a "A" shift=true`; the end-to-end
  test `TestGPUSurfaceInput` checks the coordinates and Shift+A.

## What was new in v0.5.0

- **`-p` in the browser**: `wctr run -d -p 8080:80 net serve`, then **open :8080**
  in the bar above the terminal. The container's pages open in a tab of their own,
  on the usercontent origin (see [Published ports](#published-ports--p)).
- **Every pkgx image comes from the signed catalogue**, and Pages rebuilds daily, so
  new pkgx bottles appear without a release.

## What was new in v0.4.1

- **Engine v0.30.0**: `run -i/-t`, `attach` and `start -ai` in the page. A line
  whose own `wctr` flags say `-i` (`run`, `start`, `exec`; also `-dit`) gets what
  you type; the end-to-end test runs `wctr run --rm -it shell` and `exec -it c sh`
  and checks the exit status.
- **The usercontent shell forgets requests the playground never answers**
  (`shell.js` and `sw.js`): a pending-request leak fixed.

## What was new in v0.4.0

- **GPU surfaces and compute**: the `compute` and `triangle` images (copies of
  [gpu]({{< relref "gpu" >}}) v0.5.1's examples) run with `--gpu`; a surface is a
  pane under the dashboard's **Surfaces** view. A container without `--gpu`, or a
  browser without WebGPU, gets no adapter: these images print `no GPU adapter` and
  exit 2.
- **WASIX**: programs started by a shell run as WASIX processes in the page.
- **The `shell` image**, `ghcr.io/go-wasmcontainers/shell:0.5.0`, mirrored verbatim
  and pinned by its digest (`sha256:d122bdb7…df433ed`): `wctr run --rm shell sh -c 'echo a | cat'` and
  `wctr exec -it CONTAINER sh` work in the page, and `sh` completes with Tab
  (`ec` Tab gives `echo`).
- **Typing into `exec -i`**: a line whose own `wctr` flags say `-i` gets what you
  type, Ctrl-C and Ctrl-D included.
- **`wctr build` and `wctr compose`** are wired into the page's `wctr`, as in
  `cmd/wctr`.
- **`wctr compose` reads a directory in memory.** A page has no working directory,
  so compose's native loader cannot run there, and `wctr compose config` used to
  fail with `getwd: not implemented on js`. The page now gives compose a flat,
  in-memory directory of its own. It is empty until files are imported into it, and
  bounded: **at most 64 files, 4 MiB each and 16 MiB in all**, with plain names (no
  path separator, no `..`). An import that breaks a bound is refused whole and
  leaves the previous files untouched; the host's own files are never read. With the
  directory empty, compose answers `no Compose file found`. **The import control
  arrived in v0.11.0** (see the Topology tab, above).
- **The shell of a second origin** for containers' pages
  (<https://go-wasmcontainers-usercontent.github.io/>) and the route policy: the
  first half of `-p` in the browser. The second half came in v0.5.0.

## What was new in v0.3.0

- **The dashboard is the main UI**: the [dashboard]({{< relref "dashboard" >}})
  (Containers, Images, Volumes, Networks, Terminal) runs on the persistent engine
  worker. The terminal alone, on xterm.js, stays at `?ui=terminal`.
- **Networking in the browser**: containers talk over TCP and UDP, by name (see
  [Networking]({{< relref "networking" >}})). The `net` image has `serve`, `get`,
  `bench`, `udp-echo`, `udp`, `lookup` and `dial`.
- **Join class**: with a teacher's [relay]({{< relref "relay" >}}), the page joins
  the class network (the dashboard's Networks view, **Join class…**). The relay
  must run with `--cors-origin https://go-wasmcontainers.github.io` (relay v0.3.0 or
  later). The join code is typed in a password field, posted once to the engine
  worker, and never stored.
- **wasi-nn in the browser**: the `mnist` image reads a handwritten digit (see
  [GPU]({{< relref "gpu" >}})).
- **A language model in the tab** (playground v0.9.0, needs WebGPU): the
  `llm` image generates text with SmolLM2-135M (Apache-2.0, 92 MB):

  ```sh
  wctr run --rm --gpu --gpu-memory 512m --model smollm2-135m-instruct-q4_0 llm "Once upon a time"
  ```

  The first run downloads the weights from Hugging Face with progress,
  checks the size and then the sha256 against the engine's pinned registry
  before the container exists, and keeps them in the browser's OPFS; later
  runs, after a reload or offline, fetch nothing. A refused or failed
  download leaves no file. `models` lists the registry and what is cached,
  `models rm NAME` frees the storage. Only the engine worker's CSP names
  `https://huggingface.co` and `https://us.aws.cdn.hf.co` (the weights are
  never part of the site). See [GPU]({{< relref "gpu" >}}) for the model
  itself.
- It still works offline and keeps its images and containers across a reload.

## Published ports (`-p`)

```console
$ wctr run -d -p 8080:80 net serve
```

The bar above the terminal then shows **open :8080**, which opens the
container's web pages in a tab of their own. They are served on another site,
<https://go-wasmcontainers-usercontent.github.io/>, never on the playground's
origin: a container's page there could otherwise read the playground's storage and
script it.

- The engine publishes the port in memory, and gives each opened port a
  **session**: a random id that names its pages (`/s/<session>/8080/`), bound to
  that one port.
- The view tab relays each request of the container's page to the playground tab,
  which runs the engine, and the answer back. Nothing leaves the browser.
- **Cookies work, but not as you might expect.** The engine keeps one cookie jar
  per session. The container's `Set-Cookie` never reaches the browser, and
  `document.cookie` in its page does not see them.
- **Closing the view tab ends the session.** The playground tab must stay open, as
  it runs the engine.
- **The two origins check each other** (playground v0.13.0). The view tab gives the
  usercontent page a one-time number in the URL's fragment, which that page removes
  from its URL at once. The page says nothing until the view tab sends the number
  back, and then answers the playground's origin only. The view tab itself refuses
  to run in a frame.
- **If a port's tab stays empty, then says to update the playground** (after 10 s),
  the browser still holds an older copy of that tab's script: the two origins are
  updated separately. Wait ten minutes and open the port again. If it stays empty,
  close every playground tab, then open the playground again.

Measured in Chromium: 8 MiB from a container to its page, through every hop, in
32 ms (about 265 MB/s).

### A file server in the tab: the `fileshare` image

```console
$ wctr run -d -p 8080:80 --name files fileshare
```

The image is [go-fileshare/fileshare](https://github.com/go-fileshare/fileshare)
v0.32.0, built for `wasip1` and serving WebDAV only (6.5 MB gzip):

- one share, `files`, with a README in it;
- one person: user `alice`, password `playground`. The password is a demo,
  written into the image on purpose, since nothing the share holds belongs to
  anybody;
- plaintext WebDAV, because TLS ends at the browser's origin and the hop to the
  container is the engine's, in memory.

**open :8080** shows the server's page. The route relays WebDAV's methods
(`PROPFIND`, `PROPPATCH`, `MKCOL`, `COPY`, `MOVE`, `LOCK`, `UNLOCK`; RFC 4918) as
well as HTTP's, so a WebDAV client in the page works. WebDAV through
**open :8080** works on the live playground: the usercontent origin
(<https://go-wasmcontainers-usercontent.github.io/>) is rendered from playground
v0.13.0 and relays these methods (since v0.6.0). The end-to-end test `TestFileshare` checks, from inside the container's page:

- without credentials: 401 with a `Basic` challenge;
- with a wrong password: 401;
- with alice's: a PROPFIND of the share (207) lists `README.txt`, which reads;
- a PUT lands (201) and reads back.

**explore :8080** opens the [go-fileshare explorer](https://github.com/go-fileshare/explorer)
(v0.4.0, built into the site as `explorer.wasm`, fetched only when used) as a
browser client of the server:

- It asks for a user and a password first. They are sent as HTTP Basic with
  each request, and they stay in the page's memory. They are dropped when the
  explorer closes; nothing is stored.
- The explorer runs in a frame of the playground, in its bridge mode. Its
  requests go straight to the engine, on a relay session of its own, with no
  view tab and no usercontent origin.
- The explorer is the site's own code, not the container's, and it draws on a
  canvas. Nothing the container answers becomes HTML in the playground.
- `explorer.html` is the only page that may be framed, and only by the
  playground (`frame-ancestors 'self'`; everything else keeps `'none'`).
- The session's credentials replace any `Authorization` header the frame sends.
- A download is read whole, up to the route's 256 MiB bound, and saved under a
  sanitised name.

`TestFileshareExplorer` checks that a wrong password gives 401 and the explorer
says the server refused the login, that alice's lists the share, that a PUT
through the bridge (201) reads back, that a frame-supplied `Authorization` is
replaced, and that after close the bridge refuses.

## Completion and editing

The terminal completes with Tab, as a shell does: subcommands, flags, `-m`
sizes, local images (for `run` and `rmi`), the catalogue of images to pull,
container names and IDs (`logs`, `rm`, `inspect`, and only running containers
for `kill`) and image arguments. Editing is bash-style: Up and Down for the
history, Ctrl-R to search it, Ctrl-A, Ctrl-E, Ctrl-B and Ctrl-F to move,
Ctrl-U, Ctrl-K and Ctrl-W to cut, Ctrl-D, and Ctrl-L to clear. The history is
kept per tab (in `sessionStorage`). From a keypress to the line on screen took
7 to 14 ms in Chromium and 23 ms in Firefox, measured in CI.

The line editor and its completion are the package `cli/lineedit` of the
engine: pure Go, usable by anyone who embeds the engine's CLI. Since engine
v0.31.0, `cli/lineedit` is a thin adapter over a line-editor module of its own that the
guest shell uses too; at engine v0.52.0 that module is
`github.com/go-widgets/lineedit` v0.1.1. The playground (v0.13.5) is built on
engine v0.52.3 (dashboard v0.17.4, compose v0.7.0, gpu v0.28.2).

## What you can type

`wctr pull`, `run`, `ps`, `logs`, `rm`, `rmi`, `images`, `inspect` and `kill`,
`start`, `stop`, `restart`, `diff`, `stats`, `events`, `volume`, `network`,
`port`, `version`, `commit`, `tag` and `system df|prune`, plus `help` and
`clear`. (The page's `help` text does not list `port`, `version`, `commit` and
`tag`; they are in the engine's `cli` package that the page runs, v0.52.3.) `exec`, `attach`, `build`,
`compose` are there too, and so is `models`, typed on its own like `help`
(see the notes above). `run` takes `--rm`, `-d`, `--name`,
`-e`, `-w`, `-m`, `--entrypoint`, `-v NAME:/path[:ro]`, `--network NAME`,
`-p HOST:CONTAINER` (see [Published ports](#published-ports--p)), `-i`/`-t`,
`--gpu` with `--gpu-memory`, `--model` and `--audio`. Exit
codes are the native engine's: the container's own, or 125, 126, 127, 134 and 137;
see [Commands]({{< relref "commands" >}}).

```console
$ wctr run --rm hello
$ wctr run --rm -e NAME=you greet
```

## Images

| Image | What it is |
|---|---|
| `hello`, `greet` | the small demonstration modules |
| `lab` | a module with subcommands: `echo`, `env`, `pwd`, `ls`, `cat`, `write`, `count`, `sleep`, `spin`, `hog`, `bench`, `fs`, `exit`, `esc` |
| `net` | a networking probe: `serve`, `get`, `bench`, `udp-echo`, `udp`, `lookup`, `dial` |
| `fileshare` | a WebDAV file server ([go-fileshare](https://github.com/go-fileshare/fileshare) v0.32.0, 6.5 MB gzip): share `files`, user `alice`, password `playground` (a demo) |
| `compute` | wasi:webgpu compute (`--gpu`): a 1M-float vector add and a 256x256 matrix product on the GPU, checked against the CPU |
| `triangle` | wasi-gfx:surface (`--gpu`): a spinning triangle on a surface, shown in the dashboard's **Surfaces** pane |
| `tone` | sound (`--audio`): a 440 Hz sine through `wctr_audio_out`; click the page once so the browser lets it play |
| `quake` | Quake level 1 in a container (`--gpu -m 512m`; sound is opt-in: add `--audio`) |
| `shell` | `sh` with Tab completion and the shared line editor, plus 42 coreutils (`wctr run --rm -it shell`) |
| `mnist` | classifies a handwritten digit with wasi-nn |
| `llm` | generates text with SmolLM2-135M on the page's WebGPU; weights (92 MB) downloaded once with `--model`, see above |
| every [pkgx](https://github.com/go-pkgx) `wasip1/wasm` bottle (`yq`, `gojq`, `jj`, `shfmt`, `actionlint`, `age`, `lua`, `luac`, `sqlite3`, `zstd`, `simdjson-minify` and more; `wctr images` lists them all) | derived from pkgx's signed catalogue at build time, see below |

### pkgx images are derived, not listed

The site build (`cmd/site build --pkgx`) reads pkgx's signed `wasip1/wasm`
catalogue (`go-pkgx.dev/catalog`; the signature is verified) and mirrors the
newest version of every project that has one published. No list is typed in the
playground: a bottle published tomorrow is an image after the next build, and
`wctr images` and the dashboard's Images view show whatever `catalog.json`
holds, each entry with its project, version and layer size.

- **Version**: the highest by numeric components, then rebuild counter, then
  raw string; the catalogue's order is not trusted.
- **Names**: one image per `bin/<name>.wasm` in the bottle (`lua` gives `lua`
  and `luac`), at most 8 per bottle; all of a bottle's images share its layer.
  The catalogue's `provides` is only a hint (on wasip1/wasm it is copied from
  the host recipe and wrong both ways): a name without a module and a module it
  does not list are reported as findings. The image's entrypoint is the bare
  binary name, so argv[0] is `lua`. A name taken by two projects goes to the one
  whose last path segment equals it, else the smallest project name; the other is
  published as `<project-with-dashes>-<name>`.
- **Dependencies are ignored**: a `wasip1` module is statically linked.
- **Limits**: 400 projects, 900 images, 8 images per bottle, 100 MiB per
  compressed layer, 512 MiB and 20 000 entries unpacked, 3 minutes for the
  catalogue and 30 in all. An unverifiable or empty catalogue stops the build;
  there is no built-in list. A bottle over a limit, or whose tar has an absolute
  path, a `..` or a link leaving the root, is refused and listed in
  `findings.json`.
- **Checked**: each `catalog.json` entry has `checked`: `true` when the build ran
  the image under the engine and under wasmtime (probes with real input for
  `yq`, `gojq`, `jj`, `tomljson` and others) and nothing failed or differed
  (against wasmtime), `false` when it is
  only mirrored.
- **Site size**: GitHub Pages refuses a site over 1 GB. The mirror
  cost about 2.6 MB per image, each image stored separately (measured on
  2026-10-31 with 43 images: 112 MB of layers, 167 MB for the whole site, as the
  [playground README](https://github.com/go-wasmcontainers/playground#readme)
  records under "Site size"). The build stops if the layers exceed 700 MiB; the plan beyond that
  is to drop the largest, then to shard across a second Pages site.
- **Page cost**: one `catalog.json` of about 330 bytes per image, read once;
  an image's blobs are fetched only when a command uses it.
- **Smoke test**: CI runs every derived image with `--version` and `--help` (or a
  named probe such as `lua -v`) under the engine and under wasmtime and compares
  exit status, stdout and stderr byte for byte; a failure or difference that is
  not named, with its reason, fails the job.

Lua's errors, which use WebAssembly exception handling, work in Chromium,
Firefox and natively. The first `lua` run took 69–108 ms in Chromium and 170 ms
in Firefox, measured in CI.

Images and pulls survive a reload: they are kept in the browser's IndexedDB.
So do the containers (engine v0.4.0): state, exit code, logs and written files.
A container that was running comes back exited with code 137, and a `--rm` one
is removed.

## Offline and updates

The playground works offline (`dashboard.wasm` is in the service-worker cache). A
new version installs in the background and applies when you choose "Reload to
update". Since playground v0.13.1 that notice stays on screen until you take it:
other notices, such as "Restored N container(s)" on the dashboard, no longer
replace or hide it. When another tab has already taken the update, the button in
the remaining tabs reloads the page onto the new build. Since v0.13.2, a
deployment that lands while an earlier update is still being installed no longer
deletes the files stored for the newer version, which could keep the playground
from opening offline. Only one tab runs the engine at a time; another tab can take over with
"Use it here". Since v0.13.5 this also stops the GPU worker of the tab that gives
the engine up. The engine was ready in 130–190 ms on a first visit in Chromium,
80–115 ms after a reload, and 75 ms offline.

## Limits per container

256 MiB of memory by default (`-m` sets another size: the `quake` image runs
with `-m 512m`), a 5-minute run, 64 MiB of writes, 4 MiB of logs, and 64
containers at once.

## Not yet

One `wctr` command per line (pipes need the `shell` image's `sh`); vertex buffers and
depth-stencil are not served to GPU guests; published ports are HTTP and WebDAV only, shown
in a tab, with no UDP and no raw TCP from outside the page. Containers' networks stay inside the page, with no route to the
Internet; once the page joins a class, the containers run on the class network
(`--network class`), and only those, reach it. Ctrl-C
stops waiting for a container but leaves it running. See
[Limitations]({{< relref "limitations" >}}) and the [roadmap]({{< relref "roadmap" >}}).

## Speed

Measured in one CI run, the page is ready in 0.46 s in Chromium and 1.0 s in
Firefox, and the first `hello` runs in 81 ms and 291 ms. **Cold start is slower
than wasmtime** (23 ms natively). The table is on
[Performance]({{< relref "performance" >}}).
