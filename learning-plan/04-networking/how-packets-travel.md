---
title: How Packets Travel (MAC vs IP, switching vs routing, ARP, TTL)
type: note
domain: networking
date: 2026-11-04
source: "Own notes + Kiro explanation; networking fundamentals (non-AWS-specific)"
tags:
  - networking
  - fundamentals
  - mac
  - ip
  - switching
  - routing
  - arp
  - ttl
---

# How Packets Travel

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/osi-model|The OSI 7-Layer Model]] (this is L2 + L3 in motion)
> · [[learning-plan/04-networking/ip-addresses-and-cidr|IP Addresses & CIDR]] (the local-vs-remote test)
> · [[learning-plan/04-networking/vpc-subnets|VPC Subnets]] (route tables = this routing logic)

## The key idea: two addresses, two scopes

- **IP address (Layer 3)** — the *logical, end-to-end* address. It's the final
  destination on the envelope and **stays the same the entire journey**,
  source → destination.
- **MAC address (Layer 2)** — the *physical* address burned into each NIC. It's only
  meaningful on the **local link**, and it **changes at every hop**.

> Analogy: the **IP** is the mailing address on the parcel (never changes). The
> **MAC** is "hand it to *this specific* next post office" — a new instruction each leg.

## Two devices, two jobs

| | **Switch (Layer 2)** | **Router (Layer 3)** |
|---|---|---|
| Forwards by | **MAC** address | **IP** address |
| Scope | within one LAN / subnet | **between** networks |
| Uses | MAC-address table (MAC ↔ port) | routing table (network ↔ next hop) |
| Touches | frames | packets; rewrites the frame + decrements TTL |

## The journey turns on one question: is the destination local or remote?

The host answers it with the **subnet mask / CIDR** (see
[[learning-plan/04-networking/ip-addresses-and-cidr|CIDR note]]): compare the network
portion of my IP and the destination IP.

**Case A — same subnet (local delivery):**
1. Dest IP is on my subnet → reach it directly.
2. Need its MAC → **ARP**: "Who has `10.0.1.5`? Tell me your MAC." The owner replies.
3. Build a frame (dst MAC = that host); the **switch** delivers it. **No router involved.**

**Case B — different subnet (remote delivery):**
1. Dest IP is *not* on my subnet → send to my **default gateway** (the router).
2. ARP for the **gateway's** MAC; frame it to the router.
3. The **router** consults its routing table, finds the next hop, **rewrites the L2
   frame** (new src MAC = its outgoing port, new dst MAC = next hop via ARP),
   **decrements TTL**, and forwards.
4. Repeat hop by hop across the internet.

**The punchline:**
> The destination **IP (L3) is constant end-to-end; the MAC addresses (L2) are
> rewritten at every hop.** That's encapsulation in motion — the packet (fixed IPs)
> rides inside a series of disposable frames.

## Two supporting players

- **ARP (Address Resolution Protocol)** — maps a known **IP → MAC** on the local link.
  It's how Layer 3 hands off to Layer 2.
- **TTL (Time To Live)** — each router decrements it; at 0 the packet is dropped (loop
  protection) and an ICMP "time exceeded" is returned. **`traceroute` sends packets
  with TTL 1, 2, 3…** and reads who reports back — that's how you see each hop.

## Ties to what you have

- **Local vs remote = subnetting** → [[learning-plan/04-networking/ip-addresses-and-cidr|CIDR note]].
- **Switch = L2, Router = L3** → the device mapping in [[learning-plan/04-networking/osi-model|OSI note]].
- In AWS: a VPC **route table** *is* this router logic; a **security group** filtering by
  IP + port is L3/L4 layered on top of this path
  ([[learning-plan/04-networking/vpc-subnets|VPC subnets]],
  [[learning-plan/04-networking/security-groups-vs-private-network|security groups]]).

## Exam-/interview-relevant notes

- **IP = end-to-end and constant; MAC = per-hop and rewritten.** The #1 thing to internalize.
- **ARP resolves IP → MAC** on the local segment.
- Host decides **local vs gateway** using the **subnet mask**.
- **Switch forwards by MAC (L2); router forwards by IP (L3).**
- **TTL** stops loops; **traceroute** exploits TTL expiry to map the path.
