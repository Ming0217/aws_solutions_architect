---
title: Layer 2 Switching (MAC table, learn & forward, collision domains)
type: note
domain: networking
date: 2026-11-04
source: "Cantrill networking course slide (Layer 2 using a Switch) + own notes"
tags:
  - networking
  - fundamentals
  - layer2
  - switch
  - mac-address-table
  - collision-domain
---

# Layer 2 Switching

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/layer1-physical|Layer 1 — Physical]] (the dumb hub this replaces)
> · [[learning-plan/04-networking/layer2-data-link-frame|Layer 2 — Data Link (frame)]] (reads dest/src MAC, checks FCS)
> · [[learning-plan/04-networking/csma-cd|CSMA/CD]] (made unnecessary by per-port collision domains)
> · [[learning-plan/04-networking/how-packets-travel|How Packets Travel]] (switch forwards by MAC)

## The big idea

A **hub** was a megaphone: shout, everyone hears, collisions everywhere. A **switch**
is a **receptionist who reads the envelope and hands it only to the right office.** It
understands **frames and MAC addresses** (Layer 2), not just raw signals.

## Its directory: the MAC address table

The switch keeps a table of **MAC address → port** (e.g. `…5b:75 → eth0`). It **starts
empty** and fills itself in automatically.

## The two things a switch does

**1. LEARN (fill the directory).** Every frame carries a **source MAC**. When a frame
arrives on a port, the switch records "*this MAC is on this port*." Over a few frames
it learns where every device lives — no config needed.

**2. FORWARD (deliver by destination MAC).**

| Destination MAC | Switch does |
|---|---|
| **In the table** (known) | Send out **only that one port** (unicast) — precise, private |
| **Not in the table** (unknown) | **Flood** out all other ports; the reply then teaches it the port |
| **Broadcast (all F's)** | Always **flood** to all ports |

## Two consequences that matter

- **Store-and-forward.** The switch receives the **whole frame**, checks the **FCS**,
  and forwards only **valid** frames — it doesn't blindly repeat errors/collisions
  like a hub.
- **One collision domain *per port*.** A collision on one port is **isolated** there —
  "an X-port switch = X collision domains." With **full-duplex**, that means **no
  collisions at all**, so **CSMA/CD isn't needed**. This is why switches replaced hubs
  and let networks scale (and be chained together).

## One sentence

**A switch learns which MAC is on which port (from source MACs), then forwards each
frame only to the destination's port — known → one port, unknown or broadcast → flood —
checking each frame and isolating collisions per port.**

## Ties to what you have

- Direct upgrade from the **hub** ([[learning-plan/04-networking/layer1-physical|L1 note]]): dumb repeat → smart forward.
- Reads **dest/source MAC** and checks **FCS** ([[learning-plan/04-networking/layer2-data-link-frame|L2 frame note]]).
- The **"switch forwards by MAC"** of [[learning-plan/04-networking/how-packets-travel|how packets travel]], now with the *learning* mechanism filled in.
- **No collisions** via per-port collision domains → [[learning-plan/04-networking/csma-cd|CSMA/CD]] unnecessary.

## Exam-/interview-relevant notes

- Switch = **L2**, forwards by **MAC**; builds its **MAC table** by learning **source MACs**.
- **Known dest → one port; unknown dest or broadcast → flood** all other ports.
- **Store-and-forward** + FCS check → bad frames dropped, not repeated.
- **One collision domain per port** (vs a hub's single shared domain); full-duplex → no collisions.
