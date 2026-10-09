---
title: "What Actually Happens During a TCP Connect Scan?"
description: "Understanding TCP connections, port states, Python sockets, and concurrency through building EndoScan."
date: "2026-10-09"
status: published
type: note
slug: tcp-connect-scan
category: security-concepts
tags:
  - networking
  - tcp
  - python
  - cybersecurity
---

# What Actually Happens During a TCP Connect Scan?

*Understanding TCP connections, port states, sockets, and concurrency through building EndoScan.*

## Why I Built EndoScan

I didn't start building EndoScan with some big plan in mind. I was looking for a Python cybersecurity project I could learn from and showcase on my portfolio. Building something practical also seemed like a good way to demonstrate my skills to potential employers.

I already knew the basics of the TCP three-way handshake from TryHackMe and videos, but I hadn't used Python's `socket` or `argparse` modules before. Building a scanner gave me a reason to understand how those concepts translate into code.

## TCP Ports and Listening Services

An IP address identifies a network destination. A TCP port helps the operating system distinguish one network endpoint from another on that destination. For example, a machine might have a web server listening on TCP port 80 and an SSH server listening on TCP port 22.

A listening TCP socket is created by a process, bound to a local address and port, and configured to accept incoming connections. The usual port assignments are conventions, not guarantees: a service can be configured to listen on a different port. So even if a scanner confirms port 22 is open, that alone doesn't prove SSH is running there.

## Creating a TCP Socket in Python

One of the first things I learned was how to create a socket:

```python
import socket

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```

`AF_INET` selects the IPv4 address family. `SOCK_STREAM`, together with the default protocol for this address family, gives us a TCP socket. Creating the socket doesn't establish a connection or send a SYN packet.

The connection attempt begins when the program calls `connect()`:

```python
sock.settimeout(2)
try:
    sock.connect(("127.0.0.1", 8080))
finally:
    sock.close()
```

Python asks the operating system to connect to that IP address and port. The operating system handles the underlying TCP packets and state transitions. The timeout prevents this blocking operation from waiting indefinitely; the `finally` block ensures the socket is closed whether the connection succeeds or fails.

## What Happens During `connect()`?

For a normal TCP connection, the operating system performs the three-way handshake:

```text
Client                         Server
   | -------- SYN ------------> |
   | <------- SYN-ACK ---------- |
   | -------- ACK ------------> |
   |     Connection established  |
```

The client starts by sending a SYN. If the destination is accepting TCP connections on that port, it normally responds with a SYN-ACK. The client sends the final ACK, and the connection is established.

A TCP Connect scanner relies on the outcome of this ordinary connection attempt. It doesn't have to manually craft packets or send an HTTP request to determine whether the connection succeeded.

This is different from a SYN scan, which observes responses without completing the same normal application-level connection process.

## Interpreting the Results

EndoScan v1.0.1 reports four outcomes: `OPEN`, `CLOSED`, `TIMEOUT`, and `ERROR`.

### `OPEN`

When `connect()` succeeds, the destination accepted a TCP connection. That supports reporting the port as open at the time of the scan. It does **not** identify the application protocol or prove that the service is healthy.

### `CLOSED`

When no process is listening on a reachable port, the destination will typically refuse the connection, often by responding to a SYN with a TCP reset. The operating system reports the refusal, which Python commonly exposes as `ConnectionRefusedError`.

```text
Client                         Server
   | -------- SYN ------------> |
   | <------- RST -------------- |
   |       Connection refused    |
```

A refusal is useful information: it suggests the destination responded, even though it wasn't accepting connections on that port.

### `TIMEOUT`

If the connection doesn't complete before the configured deadline, the attempt times out. A firewall silently dropping packets is one possible explanation, but packet loss, network problems, or an unresponsive host can produce the same observation.

That's why I think `TIMEOUT` is a more careful label than automatically calling every unanswered port `FILTERED`. The scanner knows it didn't establish a connection within the deadline; it doesn't necessarily know why.

### `ERROR`

Other socket or network failures don't always fit into `CLOSED` or `TIMEOUT`. EndoScan v1.0.1 uses a separate `ERROR` outcome for those cases rather than pretending every failure has the same meaning.

## Why Closing Sockets Matters

A scanner may create many sockets during a single run. Leaving them open can waste operating-system resources and interfere with later connection attempts. Using structured cleanup makes sure sockets are released after each attempt, including when exceptions occur.

## Making Scans Faster With Concurrency

Suppose I scan 100 ports sequentially with a two-second timeout. If each attempt consumes the entire timeout, that's roughly 200 seconds of waiting, excluding overhead.

With ten concurrent workers, those attempts can overlap. Under ideal conditions, the same workload might take closer to 20 seconds, although actual performance depends on the network and scheduling overhead.

This works well because connection attempts are mostly I/O-bound: the program spends much of its time waiting for the operating system and network, not doing intensive calculations.

EndoScan uses worker threads for concurrent attempts. In v1.0.1, it also limits worker count and bounds the amount of in-flight work, helping keep resource use more predictable. Results are sorted by port even if individual attempts finish out of order.

More workers aren't automatically better. Too much concurrency can increase resource pressure and make results less predictable.

## DNS and Scope

A hostname must be resolved to an IP address before a TCP connection can be attempted. DNS failures are different from a closed port: if the target name can't be resolved, the scanner doesn't have a usable destination for the connection attempts.

EndoScan currently focuses on IPv4 TCP connections. It doesn't scan UDP ports or automatically explore every address associated with a hostname.

## What a TCP Connect Scan Cannot Tell Me

A successful connection doesn't identify the service. A timeout doesn't reveal its exact cause. A TCP scan doesn't describe UDP behavior, and any result is only a snapshot of conditions at the time of the attempt.

EndoScan isn't designed to replace Nmap. It doesn't perform service detection, operating-system fingerprinting, raw-packet scanning, or subnet discovery. Its job is narrower: attempt TCP connections and report the outcomes.

## What I Learned

I started EndoScan because I wanted a practical Python project. I ended up learning more about the relationship between Python sockets and the operating system, how TCP connection results are interpreted, and why timeouts require careful wording.

I also learned to validate command-line input, clean up sockets, and use concurrency without creating unlimited work. Most importantly, implementing the scanner showed me gaps in my understanding that weren't obvious when I only knew the networking theory.

The project is deliberately small, but that's part of why it was useful to build.

**Project:** [EndoScan on GitHub](https://github.com/McEndo/endoscan)  
**Release:** [EndoScan v1.0.1](https://github.com/McEndo/endoscan/releases/tag/v1.0.1)
