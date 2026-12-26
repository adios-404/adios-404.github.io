---
title: Downloads that froze for minutes now finish
description: How freezing downloads in Pangolin and Tailscale were reproduced, measured and stopped, what the fix costs and what is still open.
layer: 4
share: freezing-downloads
shareAlt: Downloads that froze for minutes now finish. Pangolin and Tailscale, released.
---
## What people saw

In October 2026 a Tailscale user [reported](https://github.com/tailscale/tailscale/issues/21946) that large transfers sometimes stalled for 5–28 s. The same transfers through Linux’s own network code never did.

Tailscale and Pangolin both use network code from gVisor instead.

## What went wrong

Data travels in small packets, and a lost packet has to be sent again. gVisor finds lost packets with a rule called RACK. When everything on its way was lost at once, the rule kept cutting the recovery short: the sender repeated about two packets, waited, and repeated two more.

## How it was tested

Aditya wrote [a simulator](https://github.com/adios-404/netstack-rack-repro) that runs gVisor’s real code. It loses part of a 2.8 MB download on purpose. Only the rule changes.

| In the simulator: 3 ms round trip, eight downloads each | Time |
|---|---|
| gVisor, rule on | 3.54–6.03 s |
| gVisor, rule off | 0.52–0.55 s |
| Linux’s own network code | 0.60–0.65 s |

A separate test ran Pangolin’s real client on an emulated network ([results](https://github.com/fosrl/newt/pull/476)).

| With Pangolin’s client: 30 ms round trip | Rule on | Rule off |
|---|---|---|
| 2.8 MB, a burst of loss | 4 of 5 stuck at 120 s | 0.9–1.0 s |
| 20 MB, 100 Mbit/s, 1000-packet buffer, no other loss | 6.4–44.8 s | 2.5–2.7 s |
| 20 MB, 50 Mbit/s, 256-packet buffer | 4.1–19.7 s | 4.2–4.3 s |
| 20 MB, 50 Mbit/s, 16-packet buffer | 38.1–39.8 s | 40.5–43.0 s |
| 20 MB, 0.5% random loss | 27.4–29.4 s | 25.1–31.2 s |

## The fix

Pangolin’s client now leaves the rule off. Its maintainer asked for a way to turn it back on, so there is a setting. It shipped in [newt 1.20.1](https://github.com/fosrl/newt/releases/tag/1.20.1).

Tailscale accepted [an off switch](https://github.com/tailscale/tailscale/commit/949adb0f6c6fe05b47f778a56a2ba96351cf1ce1) from Aditya. A Tailscale engineer then [made “off” the default](https://github.com/tailscale/tailscale/pull/22092). Both came in [v1.104.5](https://github.com/tailscale/tailscale/releases/tag/v1.104.5).

## What it costs

Without the rule, packets that arrive in the wrong order look lost. In a simulator, 1% of packets arriving 1 ms late nearly doubled the time of a 20 MB download ([source](https://github.com/fosrl/newt/pull/476)).

## What is still open

The fault itself is in gVisor. Two repairs by other people, [#15432](https://github.com/gvisor/gvisor/pull/15432) and [#16081](https://github.com/gvisor/gvisor/pull/16081), are waiting there. So are two related ones by Aditya, [#16659](https://github.com/gvisor/gvisor/pull/16659) and [#16660](https://github.com/gvisor/gvisor/pull/16660).
