---
title: The OSI 7-Layer Model
type: note
domain: networking
date: 2026-11-04
source: "Own notes + Kiro explanation; OSI model fundamentals (non-AWS-specific)"
tags:
  - networking
  - osi
  - tcp-ip
  - fundamentals
  - encapsulation
  - layers
---

# The OSI 7-Layer Model

> Part of [[learning-plan/04-networking/04-networking|Networking & Content Delivery]].
> Related: [[learning-plan/04-networking/load-balancers|Load balancers]] (NLB = L4, ALB = L7)
> · [[learning-plan/04-networking/security-groups-vs-private-network|Security Groups vs Private Network]] (filter at L3/L4)
> · [[learning-plan/04-networking/ip-addresses-and-cidr|IP Addresses & CIDR]] (L3 addressing)

## What it is (and isn't)

A **conceptual 7-layer reference model** for how data moves across a network. Each
layer has one job and talks only to the layers directly above/below it, so different
vendors' hardware and software interoperate. It is a **teaching/troubleshooting
framework**, not literally how stacks are built — the **TCP/IP model** is what's
actually implemented (see the mapping below). Its biggest day-to-day use is
answering *"which layer is the problem?"*

## The 7 layers (top → bottom)

| # | Layer | Its one job | Example protocols | PDU (data unit) | Device |
|---|---|---|---|---|---|
| 7 | **Application** | Network services *to the app* | HTTP(S), DNS, SSH, SMTP, FTP | Data | — |
| 6 | **Presentation** | Translate/format: encoding, **encryption (TLS)**, compression | TLS/SSL, ASCII/Unicode, JPEG | Data | — |
| 5 | **Session** | Set up / manage / tear down conversations | RPC, NetBIOS, sockets | Data | — |
| 4 | **Transport** | End-to-end delivery between **processes**; **ports** | **TCP** (reliable), **UDP** (fast) | **Segment** / Datagram | firewall, **NLB** |
| 3 | **Network** | Logical addressing (**IP**) + **routing** between networks | IP, ICMP, (BGP/OSPF) | **Packet** | **router** |
| 2 | **Data Link** | Node-to-node on the **same local link**; **MAC** addresses; framing | Ethernet, Wi-Fi (802.11), ARP | **Frame** | **switch** |
| 1 | **Physical** | Actual bits as signals on wire/fiber/radio | cables, RJ45, voltages | **Bits** | hub, NIC, cable |

## Host vs Media layers

- **Host layers (7–4)** run on the end devices and care about the *data and the
  application* — your browser, TLS, the TCP connection.
- **Media layers (3–1)** care about *moving data across the network* — addressing,
  routing, and the physical medium (routers, switches, cables).

## How data flows: encapsulation

Going **down** the stack on the sender, each layer wraps the data in its own header
(L2 also adds a trailer). Going **up** on the receiver, each layer strips its header.
That's why the data unit is named differently per layer:

```
Sender (down)                              Receiver (up)
L7–5  Data     ─ add TCP/UDP header   →    Segment  (L4)
L4    Segment  ─ add IP header        →    Packet   (L3)
L3    Packet   ─ wrap in MAC frame    →    Frame    (L2)
L2    Frame    ─ send as signals      →    Bits     (L1) ─► wire ─► unwrapped back up
```

PDU mnemonic (L7→L1): **D**ata, **S**egment, **P**acket, **F**rame, **B**its.

## Mnemonics for the layer order

- Top-down (7→1): **"All People Seem To Need Data Processing"**
- Bottom-up (1→7): **"Please Do Not Throw Sausage Pizza Away"**

## Reality check: OSI vs TCP/IP

OSI is the *reference*; the **TCP/IP model** is what runs the internet:

| OSI | TCP/IP |
|---|---|
| 7, 6, 5 — Application / Presentation / Session | **Application** |
| 4 — Transport | **Transport** |
| 3 — Network | **Internet** |
| 2, 1 — Data Link / Physical | **Link (Network Access)** |

So "a Layer 7 problem" = the application protocol (HTTP); "Layer 4" = TCP/UDP/ports;
"Layer 3" = IP/routing.

## Why it matters in practice

- **Troubleshoot by layer:** cable/NIC (L1) → switch/MAC (L2) → IP/routing (L3) →
  port/firewall (L4) → app/HTTP (L7). Isolate the layer, isolate the bug.
- **Devices map to layers:** hub = L1, switch = L2, router = L3, firewall = L3/L4.
- **Connects to the AWS notes:** security groups / NACLs filter at **L3/L4** (IP +
  port, see [[learning-plan/04-networking/security-groups-vs-private-network|SG note]]);
  **NLB = Layer 4** and **ALB = Layer 7** (see [[learning-plan/04-networking/load-balancers|load balancers]]);
  IP addressing is **Layer 3** (see [[learning-plan/04-networking/ip-addresses-and-cidr|CIDR note]]).

## Exam-/interview-relevant notes

- Know the **order** (both mnemonics) and the **one-job** per layer.
- **Ports → L4; IP → L3; MAC → L2.** A classic trap: MAC is L2 (local link), IP is
  L3 (across networks).
- **PDUs:** segment (L4) → packet (L3) → frame (L2) → bits (L1).
- **Switch = L2, Router = L3.** **NLB = L4, ALB = L7.**
- OSI is conceptual; **TCP/IP** is the implemented model.
