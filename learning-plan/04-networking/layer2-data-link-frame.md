---
title: Layer 2 — Data Link (the frame, MAC addresses, FCS checksum)
type: note
domain: networking
date: 2026-11-04
source: "Cantrill networking course slide (Layer 2 - Data link - Frame) + own notes"
tags:
  - networking
  - fundamentals
  - layer2
  - data-link
  - frame
  - mac
  - checksum
  - crc
---

# Layer 2 — Data Link (the frame)

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/osi-model|OSI Model]] (L2 = the "Frame" PDU)
> · [[learning-plan/04-networking/how-packets-travel|How Packets Travel]] (MACs rewritten per hop)
> · [[learning-plan/04-networking/layer1-physical|Layer 1 — Physical]] (the frame rides on L1 signals)

## The one big idea

A **frame** is Layer 2's **envelope**. It wraps the data from Layer 3 (the "letter")
with address labels and carries it across **one local link** to the next device.

Every frame answers three questions (+ "did it arrive intact?"):

1. **Who's it for?** → Destination MAC
2. **Who's it from?** → Source MAC
3. **What's inside?** → EtherType
...then the **FCS** checksum confirms it wasn't corrupted.

## The fields that matter (plain English)

| Field | Job | Memorize size? |
|---|---|---|
| Preamble + SFD | "**Heads up, here it comes**" — sync signal so the receiver listens in step | No |
| **Destination MAC** | Name on the envelope — local recipient | — |
| **Source MAC** | Return address — who sent it | — |
| **EtherType (ET)** | What kind of letter is inside (e.g. an **IP** packet vs ARP/IPv6) | No |
| **Payload (46–1500 bytes)** | The actual letter — the **Layer 3 packet** | No |
| **FCS** | Damage check (CRC-32); mismatch → **drop the frame** | No |

Destination MAC + Source MAC + EtherType = the **"MAC header"** (the address block).
For understanding, only four fields matter: **Dest MAC, Source MAC, EtherType, Payload.**

## MAC address, simply

- A **48-bit hardware address** burned into the NIC, written in hex (`3e:22:fb:b9:5b:75`).
- First **24 bits = manufacturer** (vendor code); last 24 = the specific device.
- **Broadcast = all F's** (`FF:FF:FF:FF:FF:FF`) = "to everyone on this local link."

## How the FCS checksum works

A checksum is a **"did this arrive intact?"** check:

1. **Sender computes** a value from the data with a fixed formula.
2. **Appends** it and sends *data + checksum*.
3. **Receiver recomputes** over what it got.
4. **Match** → intact; **mismatch** → corrupted → **drop the frame**.

Analogy: I send numbers and say "they sum to 42"; you re-add — get 41, you know
something garbled.

Ethernet's FCS is a **CRC-32**: treat the frame as a giant binary number, divide by a
fixed generator, send the **remainder**; receiver divides the same way and expects
remainder 0. CRC is strong against **burst errors** (several bad bits in a row).

Three things to remember:
- **Detection, not correction** — it flags damage, doesn't fix it.
- **Not security** — catches *accidental* corruption only; an attacker can recompute it.
  Tamper protection needs a **cryptographic MAC/hash (HMAC) or signature** (see
  [[learning-plan/06-security-iam/encryption-at-rest-vs-in-transit|integrity]] / MFA notes).
- **L2 just drops a bad frame** — recovery is a higher layer's job (**TCP retransmits,
  UDP doesn't**).

Checksums are layered: L2 **FCS (CRC-32)**, L3 **IPv4 header checksum**, L4 **TCP/UDP
checksum** — each layer verifies its own part.

## If you remember one sentence

**A frame = [who it's for | who it's from | what's inside] + the data + a damage-check,
carried across one local hop.**

## Exam-/interview-relevant notes

- L2 PDU = **frame**; it wraps the L3 packet; **EtherType** says which L3 protocol.
- **MAC = 48-bit**, hex, first 24 bits = vendor; **broadcast = all F's**.
- **FCS = CRC-32**, error **detection** only; bad frame is **dropped**, not fixed.
- Checksum ≠ security (use HMAC/signature for tamper); it only catches accidents.
