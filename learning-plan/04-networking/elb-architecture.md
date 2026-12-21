---
title: ELB Architecture — nodes, listeners, targets, internet-facing vs internal
type: note
domain: networking
date: 2026-12-08
source: "Cantrill networking course slide (ELB Architecture) + own notes"
tags:
  - aws
  - networking
  - elb
  - load-balancing
  - vpc
  - high-availability
---

# ELB Architecture

> Part of [[learning-plan/04-networking/04-networking|Networking]].
> Related: [[learning-plan/04-networking/load-balancers|Load balancers (ALB vs NLB)]]
> · [[learning-plan/04-networking/security-groups-vs-private-network|Security groups]]
> · [[learning-plan/04-networking/vpc-subnets|VPC subnets]]
> · [[learning-plan/02-compute/scaling-strategies|Scaling strategies]]

**The one idea:** an ELB is **not a single device** — it's a **scalable fleet of nodes**
spread across AZs. You never touch the nodes; you get a **DNS name** that points at
whichever nodes currently exist. This architecture is the same under **ALB and NLB** (the
L7 vs L4 split lives in [[learning-plan/04-networking/load-balancers|load-balancers]]).

## The five pieces

1. **Nodes** — the actual load-balancing engines. AWS places **1+ per AZ**, in a subnet in
   **each AZ you enable**, and they **scale out automatically with load**. HA by design:
   lose an AZ, the other AZs' nodes keep serving. Requires **2+ AZs**.
2. **DNS A-record** — the ELB's **stable address**. Resolves to the **current node IPs**.
   Always connect to the **DNS name**; nodes come and go, so **never hardcode a node IP**.
3. **Listeners** — the rule: *"accept traffic on this **port + protocol**, forward to
   **targets** on that **port + protocol**."*
4. **Targets** — the backend **EC2 instances** (or other target types) the nodes forward to.
5. **Subnet sizing** — each subnet the ELB uses needs **≥ 8 free IPs**, and AWS wants a
   **/27 or larger** subnet, so nodes have room to **scale out** (more nodes = more IPs).

## Internet-facing vs internal

| | Node IPs | Reachable from | Lives in |
|---|---|---|---|
| **Internet-facing** | **public + private** | the internet | **public** subnets |
| **Internal** | **private only** | inside the VPC only | private subnets |

Internal ELBs front **tier-to-tier** traffic (e.g. web tier → app tier) that should never
be exposed publicly.

## Key insight: targets don't need public IPs

An internet-facing ELB can forward to targets in **public OR private** subnets, and those
targets **never need public IPs**. It works because there are **two separate connections**:

1. **Client → LB node** — over the node's **public IP**, from the internet.
2. **LB node → target** — over the target's **private IP**, inside the VPC.

The client never talks to the instance directly. So the standard, secure pattern is:

> **Internet-facing ELB in public subnets → web/app servers in private subnets with no
> public IPs.** The ELB is the **only** thing exposed to the internet.

This two-connection model is also why **security groups chain cleanly**: the instance's SG
allows traffic **from the ELB's SG**, not from the whole internet.
See [[learning-plan/04-networking/security-groups-vs-private-network|security groups]].

## Decoupling tiers: independent scaling (N-tier pattern)

**Put a load balancer *between* every tier, not just in front of the app.** That's what
turns a brittle, hardcoded chain into **loosely-coupled layers** that scale on their own.

Classic three-tier flow, each tier its own **Auto Scaling Group** behind its own LB:

1. **User → internet-facing ELB → WEB** tier (web ASG, public subnets)
2. **WEB → internal ELB → APP** tier (app ASG, private subnets)
3. **APP → DB** tier (private subnets)

**Why it works — the LB is a decoupling layer.** Each tier talks to the next tier **only
through its LB's DNS name**, never to its instance IPs. So the web tier has **no idea** how
many app instances exist or where — it just hits the app LB's DNS name. You can **add,
remove, replace, or scale** one tier **without touching the others**.

**Independent scaling (the payoff):** tiers have different load profiles — web may scale on
**request count**, app on **CPU/queue depth** — at different sizes and counts. Because each
is its own ASG behind its own LB, each scales on its **own metric, at its own rate**, with
no coordination. A rigid chain (web → fixed app IPs) loses all of that.

**Bonus you get for free:**
- **Resilience** — if an app instance fails, the app LB's **health checks route around it**;
  the web tier never notices.
- **Independent deployment** — roll a new app version (replace instances) without the web
  tier being aware.
- **Blast-radius containment** — each tier is insulated from churn in the others.

**Detail:** the **DB tier is usually *not* behind an ELB** — databases are reached via their
own endpoint (e.g. an RDS endpoint with primary/replica), not a general-purpose LB.
See [[learning-plan/02-compute/scaling-strategies|Scaling strategies]].

## Exam-/advisory-relevant notes

- ELB = **fleet of nodes** across **2+ AZs**, auto-scaling; reached via a **DNS A-record**,
  never a node IP.
- **Listeners** define accept port/protocol → target port/protocol.
- Subnets need **≥ 8 free IPs** / **/27 or larger**.
- **Internet-facing** nodes = public+private IPs in public subnets; **internal** = private
  only. Either way, **targets can be private with no public IP** (two-connection model).
