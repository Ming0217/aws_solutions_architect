---
title: Layer 1 — Physical (bits, signals, media, and the hub)
type: note
domain: networking
date: 2026-11-04
source: "Cantrill networking course slides (Layer 1 - Physical; Layer 1 - Physical - HUB) + own notes"
tags:
  - networking
  - fundamentals
  - layer1
  - physical
  - hub
  - collision-domain
---

# Layer 1 — Physical

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/osi-model|The OSI 7-Layer Model]] (L1 = the "Bits" layer)
> · [[learning-plan/04-networking/how-packets-travel|How Packets Travel]] (L2 switches fix L1's problems)

## What Layer 1 does

Layer 1 defines the **transmission and reception of RAW BIT STREAMS** between a
device and a **shared physical medium**. Just 1s and 0s as physical signals — **no
addressing, no frames, no intelligence**. It specifies the "rules of the wire" so
both ends agree on what a bit is:

- **voltage levels, timing, data rates, distances, modulation, connectors.**

## Bits become signals

A bit is encoded as a physical signal on the medium. Example (from the slide):

| Logical bit | Signal |
|---|---|
| Binary **1** | **+1 Volt** |
| (baseline) | 0 Volt |
| Binary **0** | **−1 Volt** |

That encoding (modulation / line coding) is what turns logical 1s/0s into something
a wire, fibre, or radio can carry. The data unit at this layer is literally **bits**.

## The medium can be three things

| Medium | Carries bits as |
|---|---|
| **Copper** | electrical signals |
| **Fibre** | pulses of light |
| **WiFi** | radio frequency (RF) |

Same job — carry bits — different physics. The medium is typically **shared**, which
is what makes collisions possible (below).

## The hub — the classic Layer 1 device

A **hub** is a dumb multi-port **repeater**. It has zero intelligence:

- **No device addressing** → it can't read MAC addresses (that's L2), so **all data is
  processed by all devices**; every NIC must decide "is this for me?" Nothing is private.
- **Repeats everything on every other port** — anything received on one port is blasted
  out all other ports, **including errors and collisions**.
- **No media access control, no collision detection** — the hub does nothing to manage
  who transmits or to catch problems.
- **One shared collision domain** → if two devices transmit at once, the signals corrupt
  each other: a **collision**.

Mental model: a hub is **one big shared wire with multiple ports**.

## Why switches (L2) replaced hubs

A **switch (Layer 2)** fixes all four hub problems: it reads **MAC addresses**,
forwards a frame **only to the correct port**, and gives **each port its own collision
domain** (full-duplex, no collisions, traffic not blasted to everyone). The hub is the
L1 "before" picture; the switch is the L2 fix — see
[[learning-plan/04-networking/how-packets-travel|How Packets Travel]].

## Exam-/interview-relevant notes

- L1 = **bits ⇄ signals** on a shared medium; specs = volts, timing, rates, distances,
  modulation, connectors. PDU = **bits**.
- Media: **copper (electrical), fibre (light), WiFi (RF)**.
- **Hub = L1**, dumb repeater, **one collision domain**, no addressing, repeats to all ports.
- **Switch = L2**, forwards by MAC, **one collision domain per port** → no collisions.
