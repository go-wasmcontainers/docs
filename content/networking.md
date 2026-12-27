---
title: "Networking"
weight: 22
description: "Sockets for guests, built-in DNS, networks with aliases and several networks per container, published ports, and a class network through the relay. Live in the playground since v0.3.0."
tags: [networking]
---

Containers have a network (engine v0.10.0, extended in v0.14.0). **Networking is
live in the [playground]({{< relref "playground" >}}) since playground v0.3.0**
(engine v0.10.0 there), and joining a teacher's class from the page works.

```console
$ wctr network create lab
$ wctr run -d --name labweb --network lab netprobe serve 80
$ wctr run --rm --network lab netprobe get http://labweb/class
```

The second container reaches `labweb` by its name, through the network's DNS.

`netprobe`, used in the examples of this page, is a small test program from the
engine's repository, not a published image. Build it once, with Go and a running
`wctrd` (see [Getting started]({{< relref "getting-started" >}})):

```sh
git clone --depth 1 --branch v0.53.6 https://github.com/go-wasmcontainers/engine
cd engine/testdata/wasm/netprobe
GOOS=wasip1 GOARCH=wasm go build -o netprobe.wasm .
printf 'FROM scratch\nCOPY netprobe.wasm /netprobe.wasm\nENTRYPOINT ["/netprobe.wasm"]\n' \
  > Dockerfile
wctr build -t netprobe .
```

`wctrd` stops any container after 10 minutes, a server too. Start it with
`--run-timeout 0` to remove that limit.

## Sockets for guests

A guest opens sockets with the WasmEdge socket extension of
`wasi_snapshot_preview1` (its V2 form, as stealthrocket/wasi-go serves it) and
preview 1's `sock_*` calls. A stock Go program that uses
`github.com/stealthrocket/net` v0.2.1 runs unchanged: HTTP and UDP between
containers, by container name.

## DNS by container name

Every network has a DNS server inside the engine, on UDP port 53, answering on
`127.0.0.11`, `127.0.0.1` and `::1`. It answers A and AAAA for the names on the
network and NXDOMAIN for anything else; **nothing is forwarded outside**. Guests
built with `-tags getaddrinfo` resolve through `sock_getaddrinfo` instead.

## Networks

- The default network is `bridge` (`10.88.0.0/16`); the other is `none`, which
  gives no sockets.
- `wctr network create|ls|inspect|rm|connect|disconnect|prune`, and `wctr run
  --network NAME`; the container's address is shown by `inspect`. The API has
  `/networks`.
- **Since v0.14.0**: `wctr run --network-alias NAME` gives a container more names
  on a user-defined network (replicas may share one); `wctr network connect
  [--alias NAME] NETWORK CONTAINER` attaches a running container at once, so a
  container can be on **several networks**; `disconnect [-f]` detaches it; and
  `prune [-f] [--filter label=K[=V]]` removes unused networks. Lists can be
  filtered by label, and `wctr events` has network events (`create`, `connect`,
  `disconnect`, `destroy`, `prune`).

## Internal networks (engine v0.51.0)

`wctr network create --internal NAME` makes a network with no route out of the
engine; `inspect` reports `"Internal": true`, and the API's `POST
/networks/create` accepts `Internal`. This is what Compose sends for `internal:
true` under a network (Compose Specification, "Networks top-level element",
`internal`: "an externally isolated network"), so a Compose file that uses it now
starts instead of failing.

```console
$ wctr network create --internal backend
$ wctr run -d --name db --network backend netprobe serve 5432
```

- **In-engine networks have no route out**: a test asserts that a dial from an internal network to a public address
  fails. Containers on the same internal network still reach each other by name.
- A container on an internal network **and** another network keeps the other
  network's routes, as in Docker.
- **It fails closed.** An internal network accepts only a driver that positively
  declares it has no egress; a driver that says nothing is refused. A relay
  (remote endpoint) network cannot be internal: it is refused.
- **It stays closed** (engine v0.53.0). A driver that turns out to be a remote
  one after a container joined is refused from the next operation on, and the
  container's open sockets on that network are closed then. With nothing else
  happening, a waiting `Read` or `Accept` keeps waiting until that next
  operation; a connection that an `Accept` then receives is refused.
- **No published ports.** A container whose networks are all internal publishes
  no port (`-p` is silently inert, as in Docker), on start and as networks are
  connected and disconnected while it runs.
- A name that was internal stays internal across a restart and when it is
  re-added.

## A class network

`wctrd --relay URL --relay-join-code-file FILE [--relay-ca CA] [--relay-network
class]` joins a class of the [relay]({{< relref "relay" >}}) and adds a network
on which containers get the class's addresses and names, under the teacher's
firewall. The join code is read from a file, which is refused if other users can
read it; the session token is kept with mode 0600 and refreshed. Since engine
v0.11.0 a host can also add and remove such a network at run time, which is what
the playground's "Join class" does.

The teacher [starts the class]({{< relref "relay" >}}#start-a-class-teacher) and
gives each student two things:

- the join code printed by `wctr-relay class create`, which the student saves as
  `code.txt`;
- the file `ca.pem`, made with `wctr-relay ca export > ca.pem`. It is not needed
  when the relay has a publicly trusted certificate: leave out `--relay-ca` then.

The student first stops the `wctrd` that is already running: two daemons cannot
share a socket, nor a data root. In the terminal that started it as in Getting
started, `kill %wctrd` stops it, whatever its job number is, and `wait %wctrd`
waits until it has exited; if the shell answers `no such job` (bash) or `job not
found` (zsh), it has already stopped (see
[Stopping `wctrd`]({{< relref "commands" >}}#stopping-wctrd)).
Its images are kept, `netprobe` included. Its containers are kept too, but
`labweb` and `db` from the examples above are now `exited`. The student then
joins and starts a server:

```console
$ chmod 600 code.txt
$ export WCTR_HOST=unix://$HOME/wctr.sock
$ wctrd -H "$WCTR_HOST" --relay https://relay.local:8443 \
    --relay-join-code-file code.txt --relay-ca ca.pem &
wctrd: joined the class network "class" through https://relay.local:8443 (session s-3)
$ wctr run -d --name web --network class netprobe serve 80
```

**A new class is isolated.** Nothing reaches a student's containers, not even
another container of the same student. They may send to the teacher's subnet, but
the teacher's containers accept nothing either until a rule allows it. So this
request fails:

```console
$ wctr run --rm --network class netprobe get http://web/class
netprobe: Get "http://web/class": dial tcp 10.42.1.2:80: connect: Connection refused
```

The teacher opens port 80. `<class>` is the class id, and `wctr-relay port list
--class <class>` shows each container as `<container>.<student>.class`. The
student's name comes from the host name of the student's machine, here `laptop`:

```sh
wctr-relay sg create web --class <class>
wctr-relay rule add web --class <class> --ingress --proto tcp --port 80
wctr-relay rule add default --class <class> --egress --proto tcp --port 80
wctr-relay port set laptop/web --class <class> --sg default,web
```

The same request now works:

```console
$ wctr run --rm --network class netprobe get http://web/class
hello class from 10.42.1.3:49152
```

**Give the relay's final address** (engine v0.53.1). The engine follows no HTTP
redirect to a relay, so that the join code and the session token go only to the
address you wrote. When that address redirects, `wctrd` does not start, and says:

```text
the relay answered with a redirect; redirects are refused: give the relay's final address with --relay
```

- Write `https://…` yourself; do not rely on a redirect from `http://`.
- If `wctrd` then asks for a join code after a restart, keep the `relay-session`
  file in its data root, give the final address, and restart.
- For whoever runs the relay behind a proxy: do not redirect the relay's API paths
  either. A student may then join, but the session cannot be refreshed: it ends
  when its token expires, and no message says so.

## Outbound egress (relay v0.4.0, engine v0.52.0)

A class can let its containers reach a short list of public hosts. **The relay
is the only gateway**: nothing else in the class has a route out, and a public
gateway is refused (threat-model decision D1). The engine adds no route and no
switch; it reports what the relay enforces.

```console
$ wctr-relay class create lab --require-identity --allow group:students \
    --egress api.example.org:443 --egress pypi.org:443
```

- **Identity is required.** `--egress` is refused unless the class has
  `--require-identity` and a non-empty `--allow`; no flag waives this.
- **TCP 443 only.** The allowlist holds exact `host:443` entries: no wildcard, no
  IP, no CIDR, no other port, and an empty list is an error, not "everything".
- **The TLS name is checked.** The server name in the first TLS record must equal
  the allowlisted name; Encrypted ClientHello is refused, because the relay cannot
  read the name it hides.
- **No IPv6 and no UDP** (QUIC included) in v1: datagrams are dropped and counted.
- **The default `bridge` network has no egress.** A container opts in by joining
  the class network.
- **Logged, and disclosed.** Destinations are written to the flow log and kept for
  the audit retention, 30 days by default (decision D9); each student's Welcome
  names the operator and says that destinations are logged.
- **A denied refresh ends it.** A refresh that finds the identity no longer
  allowed, or that fails, closes the live egress streams, and that connection's
  lookups and connects stay refused until a refresh succeeds (see relay#26 below).

`wctr network inspect` shows the relay's state as an `Egress` object (an engine
extension; Docker has none): `Policy` (`none`, `internal`, `gateway` or
`unknown`), `Gateway` (the relay's origin, the operator, `up` or `down`, and that
destinations are logged), `Allowlist`, `Limits` and `Counters`. **`Limits`,
`Counters` and `Allowlist` are as of join**: the relay states its egress once, in
its Welcome, and has no message to refresh it. `GET /networks` carries the same
object.

**The last refusal** is `Counters.LastDenied`: a `Host`, a `Reason` and a time.
Since engine v0.53.0, `Host` is a host name, an IP address or empty, and a
refusal the relay reports with a reason but no host is shown with an empty
`Host`; before, it was not shown at all. The relay names only allowlisted host
names and IP addresses: a refused name outside the allowlist is shown with an
empty `Host`, a refused address is shown as it is. The names and reasons come
from the relay and stay untrusted text: the engine removes characters that could
disguise them, but a program that displays them must still escape them.

**A relay network is never internal** (engine v0.52.0): a relay driver is refused
on an internal network when the network is created, when the driver is added and
at every attach, even for a class whose relay says `policy: none`.

**The class firewall refuses unreachable addresses too** (relay v0.4.7). An
address that belongs to no container of the class, and that the gateway would
never dial (private, loopback, link-local or reserved, an unassigned address of
the class network, or one under `--egress-deny`), is refused by the firewall
itself, even when the class rules allow the flow. Such a flow is counted in
`denied_private_range`; one that the class rules already refuse is counted in
`denied_not_allowlisted`. Traffic between containers of the class is not
affected: it follows the class rules.

**Known limits.** Open follow-ups, to be read before relying on egress:
[relay#26](https://github.com/go-wasmcontainers/relay/issues/26) (the cut waits
for a guest refresh and is lost on a relay restart) and
[engine#96](https://github.com/go-wasmcontainers/engine/issues/96) (the state is
as of join, a relay's refusal has no state of its own, and the port of the last
refusal is not reported). Write `--egress-deny` prefixes in
plain IPv4 form: an IPv4-mapped one (`::ffff:93.184.216.0/120`) is accepted but
denies nothing. Run relay v0.4.11 or later: earlier versions have other
defects, fixed since. The relay's
[README](https://github.com/go-wasmcontainers/relay/blob/v0.4.12/README.md#outbound-egress)
describes the design limits.

## The WASI host

`wctrd --wasi engine` is the default, because sockets need it. `wctrd --wasi
wazero` gives no network.

## Published ports (engine v0.22.0, native)

```console
$ wctr run -d --name pubweb -p 8080:80 netprobe serve 80
$ wctr port pubweb
80/tcp -> 127.0.0.1:8080
```

A container has no socket on the host, so a published port is a listener that
`wctrd` opens on the host and proxies into the container (the way Docker's
userland proxy does, not iptables). UDP keeps one session per client, ended after
90 seconds of silence. The API shapes are Docker's (`HostConfig.PortBindings`,
`PublishAllPorts`, `Config.ExposedPorts`, `NetworkSettings.Ports`).

- **A binding without an address listens on `127.0.0.1`, not on every address as
  Docker does.** `-p 8080:80` makes the container reachable from this machine only;
  `-p 0.0.0.0:8080:80` makes it reachable from the network.
- A host port someone holds refuses the start (`Bind for 127.0.0.1:8080 failed:
  port is already allocated`), and nothing of that container is left listening.
  A container on `--network none` cannot publish.
- Bounds: each binding proxies at most 128 connections and 256 UDP clients at a
  time, and at most 1024 bindings per container; the parsers are fuzzed.
- No SCTP, and the guest never sees the client's address: it sees its own as the
  source, or a link-local one when it is only on a relay network (next point).
- **A container that is only on a relay network** answers on its published ports,
  and reaches its own `localhost`, since engine v0.53.5. That traffic stays
  inside the engine. A published connection arrives from a link-local
  `169.254.127.x` address. If a program in the container filters on client
  addresses, allow `169.254.127.0/30` there; every published client comes from
  that range, so such a filter cannot tell them apart.

**In the browser, `-p` works in the playground since v0.5.0**, with no sockets: the
host is the page, not a machine. The engine keeps the published ports in
`portmap.Virtual` (engine v0.24.0), and a second origin serves the container's
pages in a tab of their own; see
[Published ports in the playground]({{< relref "playground" >}}#published-ports--p).

### Bytes sent just before an exit

Since engine v0.53.5:

- **A process that exits by itself**: the engine waits up to 1 second in all for
  what its sockets and published TCP replies had already sent. The container
  shows as running meanwhile.
- **A forced end** (`stop`, `kill`, `restart`, `rm -f`, the run timeout, daemon
  shutdown) waits for nothing. `wctr stop` kills at once, whatever `-t` says.
- **A program that keeps running and closes a socket** has up to 10 seconds to
  send what is left, for at most 128 such sockets per container.

Bytes can still be lost: those of sockets closed beyond that number, those not
yet sent when the wait ends, and a UDP reply still inside a published port's
proxy. On a relay network, the container's own connections, to other members or
outside, are cut when it is detached, so the 1-second wait does not protect them.
If the data matters, have the program wait for the other side to confirm that it
has everything before it exits. Before you run `wctr stop`, let the program
finish what it is sending.

## In the browser

In the playground, containers' traffic stays inside the page: they have no route
to the Internet or to the machine. Once the page joins a class, only containers
started with `--network class` reach it, through the
[relay]({{< relref "relay" >}}) and within the rules the teacher sets.
Within those same rules, the other members of the class can reach these containers
too. The page itself does make requests of its own:
for one, it downloads a language model's weights from Hugging Face the first time
a container asks for them with `--model` (see
[Playground]({{< relref "playground" >}})). Measured by `net bench` (200 sequential GETs, then one 8 MiB GET,
between two containers on the bridge) on an Apple M4 Max, under a load of 16 to
19, so **indicative only**:

| | latency p50 / p90 | throughput |
|---|---|---|
| Chromium (the page) | 1.1 / 1.4 ms | 106–112 MB/s |
| native: the same engine on wazero | 0.33 / 0.39 ms | 1.2 GB/s |
| native: Go `net/http` over loopback TCP (upper bound) | 0.05 / 0.07 ms | 3.8 GB/s |

The browser is about 3 times slower in latency and 11 times in throughput than the
same engine natively, because every socket read or write is a WASI call that
crosses from the container's worker to the engine's. Larger reads per call are an
open item.

## Limitations

- **In the browser, a port published with `-p` is reachable from that browser only**,
  through the playground's second origin; no socket is opened on the machine.
- A container on several networks binds to its primary address or to all of them
  (`0.0.0.0`), not to a secondary address alone.
- Aliases work on in-engine networks only; no IPv6 on in-engine networks; no
  `AF_UNIX`.
- The DNS shadows a container's own UDP server on port 53 at those resolver
  addresses, and an unconnected UDP `sendto` to the resolver is not answered.
