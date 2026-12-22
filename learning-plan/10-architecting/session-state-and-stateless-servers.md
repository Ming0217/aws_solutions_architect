---
title: User Session State & Stateless Servers (why it matters to ELB)
type: note
domain: architecting
date: 2026-12-08
source: "Cantrill compute course slide (What is User Session State) + own notes"
tags:
  - aws
  - architecting
  - session-state
  - stateless
  - elb
  - load-balancing
  - high-availability
---

# User Session State & Stateless Servers

> Part of [[learning-plan/10-architecting/10-architecting|Architecting & Best Practices]].
> Related: [[learning-plan/10-architecting/stateless-compute-shared-state|Stateless compute + shared state (persistent data)]]
> · [[learning-plan/04-networking/elb-architecture|ELB architecture]]
> · [[learning-plan/04-networking/load-balancers|Load balancers (ALB vs NLB)]]
> · [[learning-plan/02-compute/scaling-strategies|Scaling strategies]]
> · [[learning-plan/02-compute/ec2-purchase-options|EC2 purchase options (Spot)]]

> **Scope:** this note is about **transient session state** (per-visit data). For
> **persistent** shared state (RDS for relational data, EFS for files) see the sibling
> note [[learning-plan/10-architecting/stateless-compute-shared-state|Stateless compute + shared state]].
> Together they cover "keep *all* state off the servers."

## What session state is

**The server-side info an app remembers about *your current session* while you use it** —
specific to you, changing as you interact, discarded when you leave. Examples:

- **Shopping cart** — what you've added so far
- **Workflow position** — step 3 of 5 in a multi-step process
- **Login state** — the fact that you're authenticated

**Session state loss = UX issues:** cart empties, you get logged out, you're bounced back
to step 1. Users hate it.

## Why it matters to ELB (the real reason it's a load-balancing topic)

A load balancer **spreads your requests across multiple instances**. If session state
lives **on the instance** (local memory):

> Request 1 hits **instance A** (has your cart). The LB sends request 2 to **instance B**,
> which has **never heard of you** → cart looks empty, you appear logged out.

It also breaks everything this module is about:
- **Scale-in** (ASG terminates an instance) → sessions on it are **lost**.
- **Instance failure** / **Spot reclaim** → same.

So **stateful instances fight against load balancing, Auto Scaling, and Spot.** That's the
core tension.

## The two fixes ("stored on a server **or externally**")

**1. Keep it on the instance — add stickiness.**
The LB uses **session stickiness / session affinity**: a cookie pins each user to the
**same instance** for their session, so they return to the box that holds their state.
- *Downside:* load becomes **uneven** (a heavy user is stuck on one instance), and if that
  instance **dies or scales in, the session is still lost**. Stickiness is a patch, not a cure.

**2. Store it externally — the real fix.**
Move session state **off the instances** into a **shared external store**:
- **ElastiCache (Redis / Memcached)** — the common choice; fast in-memory.
- **DynamoDB** — serverless, durable.

Every instance reads/writes the same store, so **any instance can serve any request**.
This makes the instances **stateless**.

## The principle: stateless servers

> **Externalize session state so instances hold no user data.** Then any instance handles
> any request, and you can add, remove, or lose instances freely without a user noticing.

This is what makes **load balancing, Auto Scaling, and Spot** work cleanly.
**A stateful server is a pet; a stateless server is cattle.**

**Where state goes once it's off the servers:**

| State type | Lives in |
|---|---|
| **Transient** session (cart, login, workflow) | **ElastiCache** / **DynamoDB** |
| **Persistent** relational data | **RDS** |
| **Persistent** files / uploads | **EFS / S3** |

(The right column's persistent half is the sibling note's subject.)

## Exam-/advisory-relevant notes

- Session state on the instance + a load balancer = **broken UX** unless you use
  **stickiness** (fragile) or **externalize** it (correct).
- **Externalize session state → stateless instances → free scaling, failure tolerance, Spot.**
- Common session stores: **ElastiCache (Redis/Memcached)**, **DynamoDB**.
- Stickiness = cookie pins user to one node; still loses the session if that node dies.
