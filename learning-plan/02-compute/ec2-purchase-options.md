---
title: EC2 Purchase Options (On-Demand, Spot, … — cost optimization)
type: note
domain: compute
date: 2026-12-08
source: "Cantrill networking/compute course slides (EC2 Purchase Options) + own notes"
tags:
  - aws
  - ec2
  - compute
  - purchase-options
  - spot
  - on-demand
  - cost-optimization
---

# EC2 Purchase Options

> Part of [[learning-plan/02-compute/02-compute|Compute]].
> Related: [[learning-plan/02-compute/scaling-strategies|Scaling strategies]]
> · [[learning-plan/10-architecting/service-selection-framework|Service-selection framework]]
> · [[learning-plan/09-containers/containers-ecs-eks-fargate|Containers (ECS/EKS/Fargate)]]

Purchase options are **the main EC2 cost-optimization lever**. Same hardware, same
performance — you're choosing a **cost ↔ commitment ↔ reliability** trade. This note
grows as the course covers each option.

## Comparison (building up)

| Option | Discount vs on-demand | Commitment | Interruptible? | Best for |
|---|---|---|---|---|
| **On-Demand** | 0% (full price) | None | **No** | Short-term / unknown / spiky / can't-interrupt |
| **Spot** | up to **~90%** | None | **Yes** (2-min warning) | Non-critical, re-runnable, stateless, bursty |
| **Reserved Instances** | up to **~72%** (3yr) | **1 or 3 yr** | No | Steady, predictable, always-on baseline |
| **Savings Plans** | ~66% (Compute) / ~72% (EC2 Instance) | **1 or 3 yr** ($/hr) | No | Steady baseline across EC2 + Fargate + Lambda; flexible |
| **Dedicated Host** | n/a (pay per *host*) | Optional (On-Demand or reserved host) | No | BYOL per-socket/core licensing; placement control |
| **Dedicated Instances** | n/a (per-instance + fee) | None | No | Single-tenant hardware for compliance, minimal overhead |

## On-Demand

**Pay-as-you-go, full price, zero commitment — the default.**

- **No upfront cost, no commitment, no discount**; **predictable** published rate.
- **No interruption** once running; but **no capacity reservation** either — a launch can
  rarely fail if an AZ is out of that instance type (that's what **On-Demand Capacity
  Reservations** are for — separate from any discount).
- **Shared hardware, isolated instances** — different customers/sizes share a host, each
  with a defined allocation.
- **Billing:** per-second while running (60s min; Linux — some OSes per-hour). **Gotcha:**
  associated resources (**EBS, Elastic IPs**) keep billing even when the instance is
  **stopped** — stopping saves compute, not storage. Terminate to stop all charges.
- **Use for:** short-term, unknown/unpredictable, spiky/intermittent, or can't-be-interrupted
  work that doesn't run steadily enough to justify a commitment.

## Spot

**AWS renting out spare capacity at a steep discount — on the condition it can take it back.**

- **Up to ~90% off** on-demand. The **spot price floats** with available spare capacity.
- **The catch — interruption:** AWS can reclaim the instance when it needs the capacity
  back (or if the spot price exceeds your max). You get a **2-minute warning** to save/drain.
- **Use for:** non-time-critical, **re-runnable**, **bursty**, cost-sensitive, **stateless**,
  fault-tolerant work — batch, CI/CD, EMR/big-data, rendering, checkpointed ML training,
  stateless ASG workers.
- **Never use for:** anything that **can't tolerate interruption** — databases, stateful
  single instances, guaranteed-uptime apps.
- **Make it robust:** pair with an **ASG / mixed-instances policy** (small on-demand
  baseline + Spot for scale-out), and **diversify across instance types + AZs**
  (capacity-optimized) so one type being reclaimed doesn't sink the fleet. Works great with
  **ECS/EKS/Batch/EMR** and **Fargate Spot**.
- Rule of thumb: *losing the instance mid-run = annoyance → Spot; = disaster → not Spot.*

## Reserved Instances (RIs)

**Commit to a 1- or 3-year term for a big discount — you pay for the whole term either way.**

- **Term:** 1-year or 3-year; **longer = bigger discount** (3yr up to ~72% off). You pay
  for the **entire term regardless of usage** — an **unused reservation is still billed**.
- **It's a billing discount applied to a *matching* running instance** — matched on
  instance type/family, region (or AZ), platform, tenancy. No match → the reservation
  just sits there, still charged.
- **Size flexibility (partial coverage):** within a family, reservations normalize by
  size, so one reservation can **partially cover a larger instance** or several smaller
  ones (regional, Linux, default tenancy).
- **Payment options (more upfront → more discount):**
  - **No Upfront** — nothing down, reduced per-second fee (smallest discount)
  - **Partial Upfront** — some upfront + reduced per-second fee (common sweet spot)
  - **All Upfront** — pay it all up front → **no per-second fee** (biggest discount)
- **Scope:** *Regional* RI = flexible across AZs + size-flexible, no capacity guarantee;
  *Zonal* RI = locked to one AZ but also **reserves capacity** there.
- **Use for:** the steady, predictable, always-on **baseline** you know you'll run for
  1–3 years. Not for unpredictable (→ on-demand) or interruptible (→ Spot).
- **Startup caution:** the commitment is real (you pay even if you pivot/shrink). Prefer
  **1-year No/Partial-Upfront** or **Savings Plans** (more flexible) over a **3-year
  All-Upfront** lock-in, and don't over-commit while on Activate credits. **Savings Plans**
  (next) are the modern, more-flexible alternative to RIs.

### Reserved Instance variants

The RI family has three flavors. The first two differ on **how flexible** the
reservation is; the third differs on **when** the instance runs.

- **Standard RI** — biggest discount, **least flexible**. Locked to an instance
  family/attributes for the term; you can change AZ/size within the family but **not the
  family** itself.
- **Convertible RI** — slightly smaller discount, **more flexible**: you can **exchange**
  it for a different family/OS/tenancy mid-term (e.g. pivot from compute- to
  memory-optimized). The trade for the flexibility is a lower discount.
- **Scheduled RI** — a reservation for a **recurring time window**, not 24/7.

**Scheduled Reserved Instances** — for a workload that runs on a **known, repeating
schedule but not around the clock**. You reserve a recurring window and get discount +
guaranteed capacity *only in that window*.

- Fills the gap between a standard RI (wasteful if you only run a few hours) and
  On-Demand (risk of no capacity the moment a *critical* recurring job needs it).
- **Patterns / examples:** daily batch for 5 h starting 23:00 · weekly analysis every
  Friday for 24 h · ~100 h of EC2 per month.
- **Constraints:** doesn't support all instance types or regions · **1,200 hours/year
  minimum** · **1-year term minimum**.
- **Note the math:** 1,200 h/yr ÷ 12 = **100 h/month** — that's the floor. Below ~100
  h/month it isn't worth it; use On-Demand or Spot.
- ⚠️ **Legacy / not in the field** (not on the slide — real-world callout): AWS **no
  longer offers Scheduled RIs for new purchases**. Today the same need = **On-Demand
  Capacity Reservations** (guaranteed-capacity window) **+ a Savings Plan** (discount),
  or just On-Demand/Spot for non-critical batch. Worth *knowing* for the exam; **don't
  recommend it to a customer today**.

### Capacity reservations (discount vs guarantee)

The single most important idea: **a billing discount and a guaranteed capacity slot
are two separate things.** "Reservation" gets used for both, so people assume a discount
also guarantees they can launch — it usually doesn't. Two independent axes:

|  | **No capacity guarantee** | **Capacity guaranteed** |
|---|---|---|
| **No discount** | plain **On-Demand** | **On-Demand Capacity Reservation** |
| **Discount** | **Regional RI** / Savings Plan | **Zonal RI** |

- **Regional RI** — billing discount for matching instances in **any AZ in the region**.
  Flexible, **but reserves no capacity**. You get the lower price, not a guaranteed slot.
- **Zonal RI** — locked to **one specific AZ**; gives **both** the discount **and** a
  reserved capacity slot in that AZ. Trades flexibility for a guaranteed seat.
- **On-Demand Capacity Reservation (ODCR)** — books a **guaranteed slot in a specific AZ**
  at **full on-demand price (no discount)**. **No term commitment** (unlike RIs), but you
  **pay for the slot whether or not you use it**. Can be combined with a Savings Plan so
  the held capacity also gets a discount.

**Why "no capacity guarantee" is risky (the slide's main warning):** if an AZ fails,
everyone evacuates into the surviving AZ and tries to launch at once — AWS can **run out**
of that instance type there. A Regional RI gives you a discount but **won't get you a
slot** in that scramble. For anything that *must* be launchable in a specific AZ (stateful
primary, DR capacity), use a **Zonal RI** or an **ODCR**, not a regional discount.

**Advisory shortcut:**
- Cheaper steady compute, don't care which AZ → **Regional RI / Savings Plan**.
- Guaranteed slot in a specific AZ, willing to commit 1–3 yr + want the discount → **Zonal RI**.
- Guaranteed slot, no term lock, fine paying full price → **ODCR** (+ Savings Plan for the discount).

## Savings Plans

**The modern, more flexible alternative to Reserved Instances: commit to a *spend rate*,
not to a specific instance.**

- **What you commit to:** an **hourly dollar amount** ($/hour) for a **1- or 3-year**
  term — e.g. "$20/hour for 3 years." You're reserving a *spend rate*, not a particular
  family/AZ. Like an RI, it's a real commitment: **you pay the hourly amount whether or
  not you use it.**
- **Covers more than EC2:** applies to **EC2, Fargate, and Lambda** — one commitment can
  discount your VMs, containers, and serverless. (RIs are EC2-only — a big reason SPs have
  largely superseded them.)

### Two flavors (same flexibility ↔ discount trade as RIs)

| | Commit to | Flexibility | Discount |
|---|---|---|---|
| **Compute SP** | general compute $/hour | **Max** — any region/family, across EC2 + Fargate + Lambda; change freely, discount follows | up to ~66% |
| **EC2 Instance SP** | $/hour in **one family + one region** | size & OS **within that family/region** only | up to ~72% (≈ Standard RI) |

### How the billing mechanic works

Every eligible product has an **on-demand rate** and a lower **savings-plan rate**. The
commitment is measured in **SP-rate dollars per hour**, applied **fresh each hour**.

Worked example — on-demand $1.20/hr, SP rate $0.80/hr, commit **$8/hr**
(so $8 ÷ $0.80 = **10 instance-hours** covered at the discount per hour):

| Usage that hour | What happens | You pay | Note |
|---|---|---|---|
| **10 instances** (= commit) | 10 × $0.80 = $8 fills the commitment exactly | **$8** | ideal — saved $4 vs $12 on-demand |
| **15 instances** (> commit) | first 10 at SP rate fill $8; extra 5 at **on-demand** = $6 | **$14** | overflow = full price |
| **4 instances** (< commit) | $3.20 used but floor is $8 | **$8** | **overpaid $3.20** — don't over-commit |

Three rules:
1. Usage billed at the **discounted rate**, drawn against the commitment **up to** your $/hr.
2. **Overflow** above the commitment = **full on-demand**.
3. **Unused** commitment is **paid anyway** and **doesn't roll over** (each hour resets).

AWS auto-applies a Compute SP to your **highest-rate eligible usage first** to maximize
savings — you don't choose where it lands.

### Gotchas & advice

- **Discount only — no capacity guarantee** (same as a Regional RI). Need a guaranteed
  launch slot? Pair with an **On-Demand Capacity Reservation**.
- **Size the commitment to your steady baseline, not your peak** — let spiky overflow
  spill to on-demand rather than paying for idle commitment.
- **Startup default:** a **1-year Compute Savings Plan** sized to the baseline — survives a
  pivot or instance-family change, covers Fargate/Lambda, and far safer than a 3-year
  instance-specific RI lock-in.

## Tenancy: Dedicated Hosts & Dedicated Instances

These are a **different axis** from the options above. On-Demand/Spot/Reserved/Savings
Plans are all about **price**; tenancy is about **who else's instances share your physical
server**. Three levels:

| | Hardware shared with others? | You manage the host? | See physical sockets/cores? | Billing |
|---|---|---|---|---|
| **Default / Shared** | **Yes** (other AWS customers) | No | No | per instance (cheapest) |
| **Dedicated Host** | No | **Yes** (you pack it) | **Yes** | pay for the **host** |
| **Dedicated Instances** | No | No | No | per instance **+ dedicated fee** |

### Dedicated Hosts

**You rent a whole physical server; you can see and control its hardware.**

- **The reason it exists — per-socket/per-core licensing.** Some enterprise software
  (Oracle DB, SQL Server, Windows Server, SAP) is licensed **per physical socket or core**,
  often **Bring Your Own License (BYOL)**. That model needs a **known, fixed, visible**
  core count to license against and prove to an auditor.
- Normal EC2 hides the physical host and moves instances around, so a per-socket/core
  license has nothing stable to attach to. A **Dedicated Host exposes the physical spec**
  (e.g. an **R5 host = 2 sockets, 48 cores**) — you license **once against those cores**,
  then run **as many instances as physically fit** with **no extra per-instance licensing**.
- **Billing:** you **pay for the host**, not per instance. *You* manage capacity (pack
  instances onto the cores you're paying for). Can be bought On-Demand or as a reservation.
- **Host affinity:** pins an instance to a **specific physical host**, so after a stop/start
  it returns to the **same box** — keeping it on the hardware your license is tied to.

### Dedicated Instances

**Single-tenant hardware without the overhead of running a host.**

- Your instances run on hardware **no other customer shares** — but you **don't own/rent
  the whole host** and **don't manage it**.
- **Billing:** **per-instance charge + a dedicated-hardware fee.**
- You **don't** get physical socket/core visibility or placement control — so it's **not**
  for BYOL licensing. It's for **"no other customer on my hardware"** compliance/regulatory
  needs with minimal operational overhead.

### Choosing

- Per-socket/core **license visibility** or pin-to-hardware → **Dedicated Host**.
- Just need **single-tenant isolation** for a compliance rule, low overhead → **Dedicated Instances**.
- Neither applies → **Default/Shared** (cheaper, simpler) — what almost every startup should use.

## Cost-optimization framing (how to advise a startup)

On-Demand is **step 1, not the destination**:

1. **Start on-demand** to learn the real usage pattern without locking in.
2. Move the **steady 24/7 baseline** to **Savings Plans / Reserved Instances** (commitment discount).
3. Put **interruptible, fault-tolerant** work on **Spot** (up to ~90% off).
4. Keep only the **unpredictable / can't-commit / can't-interrupt** parts on on-demand.

> Classic startup overspend: a steady always-on fleet left on **on-demand** for a year.
> On-demand's value is *flexibility while figuring it out*, not a long-term home for predictable load.

## Exam-/advisory-relevant notes

- **On-Demand** = default, no commitment, no discount, no interruption; billed per-second while running (storage still bills when stopped).
- **Spot** = up to ~90% off spare capacity, **can be interrupted (2-min notice)**; only for interruption-tolerant / stateless / re-runnable work.
- **Capacity reservation ≠ discount** — two separate axes (see *Capacity reservations* above).
  Regional RI / Savings Plan = **discount, no guaranteed slot**; Zonal RI = **discount + slot
  in one AZ**; On-Demand Capacity Reservation = **slot at full price, no term**. A regional
  discount **won't get you a launch slot** when an AZ fails and everyone piles into the survivor.
- Match the **workload shape** to the option: steady → commitment; interruptible → Spot; unknown/short/critical → on-demand.
