---
title: "Dashboard"
weight: 6
description: "A graphical dashboard for the engine, built with go-widgets, running in the browser. Dashboard v0.15.2, with the Topology tab, surface input, Open shell and a Surfaces view for GPU frames."
tags: [dashboard]
---

**A graphical dashboard for the engine — containers, images, volumes, networks
and a `wctr` terminal — built with [go-widgets](https://github.com/go-widgets),
running in the browser on the same engine and API as `wctr`. Every action
shows the `wctr` command it stands for.** This page describes dashboard
v0.15.2. The latest release is v0.17.7, and the playground ships v0.17.4; the
main addition since is a choice of theme, kept between visits (v0.17.0). From
v0.17.6, a sound change made from a Surfaces pane that the page refuses is shown
on the error line; from v0.17.7, that error goes away once a level takes. Also
from v0.17.7, a Surfaces pane shows its container's name even when the search box
hides that container's row, and an audio key of more than 256 UTF-16 units is not
kept: the pane reads `no sound control`, and pressing its controls says why.

## Keyboard

F6 moves between the navigation and the view's main widget, Tab and Shift-Tab
between controls, the arrows inside lists and tables, and Alt+1…7 switch views.
While the terminal has focus it gets every key it uses (Ctrl-C, Ctrl-D, Ctrl-L,
Ctrl-R, arrows, Tab, Alt+key) before any of these shortcuts; F6 leaves it.
Browsers reserve a few chords that no page can take (see [Limitations](#limitations)).

## The Topology tab (dashboard v0.14.0; icons from v0.15.0)

**Topology** (Alt+5) draws the containers, networks and published ports of the
engine as a graph you can zoom (Zoom out, Zoom in, Fit):

- a network is a hub, and a container sits on every network it is attached to,
  grouped by compose project (standalone containers last);
- two gateways stand for **This tab** and the **Internet**; the Internet gateway
  shows each network's egress policy and its allowed ports, and an engine that
  reports no policy shows `no egress reported`;
- select a node or an edge for its detail in the right pane. What a relay reports
  (its operator, the last denied host) is text from a third party: it is cleaned
  and the denied host is labelled *unverified text*. From v0.17.6, on engine
  v0.53.0 or later, a refusal the relay reports without a host is shown with its reason, as `unnamed host`;
- a container with a sound stream shows a speaker toggle (on, or crossed out when
  muted) and its level; **Mute**, **Mute project** and **Mute all** use the gain
  nodes of the Surfaces panes (see [Sound]({{< relref "audio" >}}));
- the glyphs are [Iconoir](https://github.com/go-icons/iconoir) icons, and the graph
  has an accessibility tree (a tree item per node, a switch per speaker);
- a privacy line says whether the relay logs the destinations it is asked to reach;
- keyboard focus follows a change of view.

On a page that offers `window.__wctrCompose` (the playground), the tab also has
**Import compose…** and **Export compose**: see
[the playground]({{< relref "playground#compose-import-and-export-in-the-topology-tab" >}}).

## What it does

- The Start, Stop and Restart buttons use the engine's `/start`, `/stop` and
  `/restart`, and show the matching `wctr start|stop|restart NAME` line in the
  footer and in the terminal. Stop returns once the container has exited.
- **Several rows at once** (v0.10.0): Remove, Start, Stop and Restart act on
  every selected row (Shift- or Ctrl-click selects several). Start acts on the
  stopped containers and Stop on the running ones, Restart on every selected
  container (it stops a running one first); Open shell takes one. A row
  that fails is reported and the others still run, and a button's hover text
  shows each command, or the count and the first three. Remove on images,
  volumes and networks acts on the selection too.
- The status bar shows the storage, from `GET /system/df` (for example
  `IndexedDB 2MB of 1GB (persistent)`).
- It follows `GET /events` instead of polling. When the stream drops, it
  refreshes and reconnects from the last event.
- The Volumes view shows each volume's size and use count, and can create,
  inspect, remove (with force) and prune; each action shows its
  `wctr volume …` line.
- A container's detail shows its mounts and a Stats tab: a memory gauge against
  the limit, a sparkline of recent readings, bytes written, log size and pids.
  CPU is shown as `--` because it is not measured.
- The run dialog accepts `-v NAME:/path[:ro]`.
- **Networks view and Join class** (v0.5.0): the networks, the networks of each
  container, and a **Join class…** dialog for a teacher's
  [relay]({{< relref "relay" >}}).
- **Surfaces view** (v0.6.0): one pane per GPU surface a container opens
  (`wasi-gfx:surface`, rendered by the [gpu]({{< relref "gpu" >}}) module in the
  engine's worker), titled with the container and the surface number, with its
  size and frame rate. A closed surface keeps its last frame, greyed, until you
  dismiss it.
- **Surface input** (v0.8.0): a pane forwards pointer events (down, up, move, in
  surface pixels, scaled from the letterboxed frame; events outside the frame are
  dropped) and key events (the `KeyboardEvent.code`, the text when it is one
  character, the modifiers) to the guest, through gpu v0.6.0's
  `webgpu.SurfaceInput`. A press on a pane's frame gives it the focus (drawn in the
  accent colour); only the focused pane sends keys, and it takes every key except
  F6, which leaves it. Pointer moves are coalesced to one per surface per frame. A
  closed surface takes no input. The playground used dashboard v0.8.0 from playground v0.6.0; it now uses v0.17.4.
- **Mouse buttons and pointer lock** (v0.11.0, gpu v0.14.0): a pane also sends
  `button-down` and `button-up` (0 left, 1 middle, 2 right; the left button also
  as a pointer down and up). A guest that asks for the pointer lock is reported to
  the page, and the next press on its pane locks the pointer to the canvas (a
  browser needs a user gesture). That press only grabs the mouse and is not sent
  to the guest, so it does not also press a menu row. While locked the pane sends
  relative motion (`dx`, `dy` in surface pixels, summed per frame) and no
  absolute moves; buttons go to the frame's centre, and a guest that stops asking
  releases the lock. The browser releases the lock on Escape; the guest's wish stays,
  so the next press locks again, and a pane that closes releases it.
- **Sound per container** (v0.12.0): each live pane has a sound line, **Vol -**,
  **Vol +** (steps of 10) and **Mute**, for the sound of its container (`wctr run
  --audio`). The level belongs to the container, so two panes of one container
  agree. It reaches the page through `window.wctrAudio.setContainer(container,
  volume 0..1, muted)`, which the playground provides, and a page without it
  ignores the controls. See [Sound]({{< relref "audio" >}}).
- **Open shell** (v0.7.0): an "Open shell" toolbar action and a Shell tab in a
  container's detail, the equivalent of `wctr exec -it CONTAINER sh`. It starts a
  TTY exec of `/bin/sh` at the terminal's size, sends the keys as raw bytes,
  follows resizes, and shows the exit code when the shell ends. Request bodies of
  unknown length are streamed over the bridge, which carries the shell's stdin.
  The container's image needs a `/bin/sh`.
- It was tested live in Chromium and Firefox.

Live demo: **<https://go-wasmcontainers.github.io/dashboard/>**. Source:
[go-wasmcontainers/dashboard](https://github.com/go-wasmcontainers/dashboard).

## The terminal widget

The terminal in the dashboard is the `Terminal` widget that go-widgets/toolkit
v0.342.0 adds: a subset of xterm, safe for untrusted output. It has no reply
channel (nothing the output prints is ever sent back), and OSC, DCS and APC
sequences are dropped. Since v0.9.0 its session is
[go-widgets/shellterm](https://github.com/go-widgets/shellterm), the
line-oriented terminal shared with wasmdesk: history, Ctrl-R, Ctrl-C, Ctrl-L,
and Tab completion of commands, flags and container names.

## Limitations

- The standalone demo keeps its state in memory: nothing persists across a
  reload. In the [playground]({{< relref "playground" >}}) the dashboard runs
  on the persistent engine worker instead.
- Browsers keep Ctrl-W, Ctrl-T and Ctrl-N, so the terminal cannot use them.
- `dashboard.wasm` (`-trimpath -ldflags="-s -w"`) was 19.41 MB raw and 4.93 MB
  gzipped at v0.4.2 (go-widgets toolkit v0.345.1; 22.12 MB and 5.53 MB with
  toolkit v0.344.0). **No newer figure has been measured.**

## Performance

The dashboard repaints only what changed. Since v0.13.0 the scene is a
go-widgets/webcanvas `DamageDrawer`: a label, a list, the terminal's output, the
status bar and the stats gauge each report their own place and only that is
painted and put on the canvas. A frame whose only news is a guest's image in the
Surfaces view paints and puts no scene at all. On the test engine's scene
(1280×800, native, from the v0.15.2 README), a whole draw is 0.30 ms, a frame
with one label changed 0.026 ms and a frame with nothing changed 5 ns; an input
event costs 0.44 ms. In the browser the saved copy and `putImageData` of the
whole canvas come on top. Since v0.12.1 the scene's background is filled with
doubling copies instead of a pixel loop that cost 4.4 ms of every frame: at
1280×800 under `GOOS=js` (node) the fill went from 6.27 ms to 0.11 ms.

## In the playground

The dashboard is the [playground]({{< relref "playground" >}})'s default UI since
playground v0.3.0 (Containers, Images, Volumes, Networks, Terminal). The
terminal-only page stays at `?ui=terminal`.
