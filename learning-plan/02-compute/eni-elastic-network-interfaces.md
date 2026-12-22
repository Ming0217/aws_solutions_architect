---
title: Elastic Network Interfaces (ENIs) — advanced EC2 networking
type: note
domain: compute
date: 2026-12-08
source: "Cantrill compute course slides (Advanced EC2 Networking) + own notes"
tags:
  - aws
  - ec2
  - compute
  - networking
  - eni
  - vpc
---

# Elastic Network Interfaces (ENIs)

> Part of [[learning-plan/02-compute/02-compute|Compute]].
> Related: [[learning-plan/04-networking/elastic-ip-addresses|Elastic IP addresses]]
> · [[learning-plan/04-networking/security-groups-vs-private-network|Security groups]]
> · [[learning-plan/04-networking/vpc-subnets|VPC subnets]]
> · [[learning-plan/04-networking/ip-addresses-and-cidr|IP addresses & CIDR]]

An **ENI is the virtual network card** of an EC2 instance. The instance itself has no
networking — its **ENIs** do. Everything about the instance's network identity lives on
the ENI, not the instance.

## What an ENI carries

- **Primary private IPv4** (from its subnet's range) + optional **secondary private IPs**
- **Public IPv4 / Elastic IP(s)**, **IPv6** addresses
- A **MAC address** (fixed for the life of the ENI)
- **Security groups** — ⚠️ security groups attach to the **ENI**, not the instance
- The **source/destination check** flag

## Primary vs secondary ENIs

| | Primary ENI (eth0) | Secondary ENI |
|---|---|---|
| Created | **automatically with the instance** | manually, any time |
| Subnet | the instance's subnet | **any subnet in the same AZ** |
| Removable? | **No** — lives & dies with the instance | **Yes** — attach/detach freely, even move to another instance |
| Effect | the instance's base networking | makes the instance **multi-homed** (on >1 network) |

## The one hard rule: all ENIs must be in the instance's AZ

You can attach extra ENIs from **other subnets**, but **every ENI must be in the same AZ
as the instance**. You cannot attach an ENI from a subnet in a *different* AZ.

The *why* is a simple chain:
- A **subnet** lives in exactly **one AZ**.
- An **instance** lives in exactly **one AZ**.
- An **ENI** is created **inside a subnet**, so it inherits that subnet's AZ.

→ You can span **subnets within the AZ** (multi-homed), but never across AZs.

## Why use secondary ENIs (multi-homing)

Uncommon for a basic app, but the classic reasons:

1. **Different security groups per interface** — since SGs live on the ENI, one instance
   can present a locked-down posture on one interface and a looser one on another
   (e.g. a **management** interface vs a **data** interface).
2. **Separate management & production networks** — one ENI on a management subnet, one on
   the app subnet.
3. **MAC-address licensing** (classic exam point) — some legacy software is licensed to a
   **MAC address**. An ENI has a **fixed MAC**, so you can detach the ENI and move it —
   with its **MAC, IPs, and SGs** — to another instance, **carrying the license with it**.
4. **Cheap HA / failover** — detach a secondary ENI (and its IP/MAC/SGs) from a failed
   instance and attach it to a standby, moving the identity across.

## Gotchas

- **SGs are on the ENI, not the instance** — an instance's "security groups" are really
  its primary ENI's. A multi-homed instance can have different SGs per interface.
- **IPs, EIPs, MAC, and SGs travel with the ENI** when you move it between instances.
- **OS-level routing:** the OS only auto-configures the **primary** ENI's default route.
  Secondary ENIs appear as extra NICs but usually need **manual OS routing** before
  traffic actually uses them.

## Exam-/advisory-relevant notes

- ENI = virtual NIC; holds all network identity. **Primary ENI can't be detached**;
  secondary ENIs can be attached/detached and moved.
- **All of an instance's ENIs must be in the same AZ** (span subnets, not AZs).
- **Security groups attach to ENIs.** MAC address is fixed per ENI → **MAC-based licensing**
  and identity move with the ENI.
