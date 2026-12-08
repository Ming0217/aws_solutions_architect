---
title: CSMA/CD — sharing one wire & handling collisions (Layer 2)
type: note
domain: networking
date: 2026-11-04
source: "Cantrill networking course slide (Layer 2 - Data link - CSMA/CD) + own notes"
tags:
  - networking
  - fundamentals
  - layer2
  - csma-cd
  - collisions
  - ethernet
  - backoff
---

# CSMA/CD — sharing one wire

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/layer1-physical|Layer 1 — Physical]] (the hub = shared collision domain)
> · [[learning-plan/04-networking/layer2-data-link-frame|Layer 2 — Data Link (frame)]]
> · [[learning-plan/04-networking/how-packets-travel|How Packets Travel]] (switches remove the need for this)

The rulebook for devices **politely sharing one wire** (the hub / shared-medium era).
The scary acronym is three plain ideas:

- **CS — Carrier Sense:** *listen before you talk* — is anyone already transmitting?
- **MA — Multiple Access:** *many devices share one medium.*
- **CD — Collision Detection:** *if two talk at once, notice it and retry.*

**Analogy:** a group call with no moderator. Listen for a gap, then talk. If you and
someone start at the same instant, you both hear garble (collision), both stop, and
each waits a **random** time before retrying — random so you don't restart together.
Clash again → wait a longer random spell: **exponential backoff**.

## The flow

1. **Sender builds a frame** (L2) for the destination MAC.
2. **Carrier sense** — listen: is the wire busy?
3. **Quiet? Transmit.** L1 converts the frame to signals and sends.
4. The far side's **L1 receives** and passes the frame **up to its L2**.
5. If another device wants to send but **senses the wire busy → it waits.**
6. **If two transmit at once → collision.** Both **back off** a random time; the random
   window **doubles** on repeated collisions (binary exponential backoff) until one gets through.

## Peer-layer idea (the dashed L2↔L2 line)

Layers are independent: each layer *logically* converses with the **same layer** on the
other device (L2↔L2, L3↔L3), even though data physically goes **down** the sender's
stack, across L1, and **up** the receiver's stack.

## Mostly historical now

CSMA/CD is a **half-duplex, shared-medium** mechanism — it mattered with **hubs** (one
shared collision domain). Modern **switched, full-duplex Ethernet has no collisions**
(each port is its own collision domain, separate send/receive paths), so **CSMA/CD is
effectively disabled** there. It's the reason switches were such an upgrade.

- **WiFi** can't easily detect collisions on radio, so it uses **CSMA/CA** —
  Collision *Avoidance* (listen, and avoid rather than detect).

## Ties to what you have

- **Why it exists** = the shared collision domain of a **hub** ([[learning-plan/04-networking/layer1-physical|L1 note]]);
  **switches** ([[learning-plan/04-networking/how-packets-travel|how packets travel]]) remove the need.
- **Exponential backoff** is the same idea as **AWS SDK/SQS retries with jitter** —
  collide/fail, wait a random and growing amount, retry.

## One sentence

**CSMA/CD = "listen before you talk; if two talk at once, both stop and retry after a
random, growing wait" — how devices shared a single Ethernet wire before switches made
collisions go away.**

## Exam-/interview-relevant notes

- **C**arrier **S**ense / **M**ultiple **A**ccess / **C**ollision **D**etection.
- Collisions happen only on **half-duplex / shared media** (hubs); **full-duplex switched
  Ethernet = no collisions** → CSMA/CD not used.
- **WiFi uses CSMA/CA** (avoidance), not CD.
- Recovery after collision = **random exponential backoff**.
