---
title: SaaS Tenancy Models (single- vs multi-tenant; pool, bridge, silo)
type: note
domain: architecting
date: 2026-11-04
source: "Notes after an architecture review (Nov 2026); AWS SaaS guidance. Anonymized — no customer details."
tags:
  - aws
  - saas
  - multi-tenancy
  - architecture
  - isolation
  - account-structure
---

# SaaS Tenancy Models

> Part of [[learning-plan/10-architecting/10-architecting|Architecting & best practices]].
> Related: [[learning-plan/06-security-iam/aws-account-structure|AWS Account Structure]]
> (account-per-tenant, Customer tenancy OU) · [[learning-plan/10-architecting/service-selection-framework|Service-selection framework]]

A **single-tenant** design gives each customer (a "tenant") their own separate
copy of the parts that hold their data. In a **multi-tenant** design, all customers
share the same infrastructure, and the application keeps their data apart.

## The two models

| | Multi-tenant (shared) | Single-tenant (dedicated) |
|---|---|---|
| **What's shared** | Everything: one database, one bucket, one app | Nothing that holds data. Each customer gets their own database and storage, sometimes their own AWS account. |
| **How data is kept apart** | Application code — e.g. every query filters by `tenant_id` | Infrastructure walls: separate resources or separate AWS accounts |
| **Risk if a bug slips through** | One customer can see another's data | Customers stay separated by default — no shared store to leak from |
| **Cost per customer** | Low (resources shared) | Higher — every customer has a baseline cost even when idle |
| **Operations** | One stack to deploy, monitor, upgrade | N stacks → you need automation |
| **Typical buyer** | SMBs, self-serve SaaS | Enterprises, regulated industries, buyers with strict security reviews |

**Analogy.** Multi-tenant is an apartment building: shared walls, shared plumbing,
and your lock is the only thing keeping others out. Single-tenant is a row of
separate houses — costs more, but nothing is shared to break into.

## The spectrum in between

AWS's SaaS guidance names three patterns:

- **Pool** — everything shared (fully multi-tenant).
- **Bridge** — some layers shared, some dedicated. For example, shared compute with
  a separate database per customer.
- **Silo** — everything dedicated, often one AWS account per customer.

Most startups land on **bridge**: share the expensive, stateless parts and keep
data separate.

## Worked example — a bridge leaning toward silo (anonymized)

A pattern seen in a review of an R&D-focused SaaS startup selling to enterprises
with highly sensitive IP:

- **Dedicated per client:** an AWS account with its own **RDS** (client data) and
  **S3** (client files).
- **Shared:** the **compute** (an agent runtime + Lambda) stays in the main product
  account and reaches into each client account through **VPC peering and
  cross-account roles**.

Why it fits the business: enterprise buyers with sensitive IP accept "your data
lives in its own AWS account and nobody else's data touches it," which clears
security reviews. At ~10 clients, the extra baseline cost per client is affordable.
(See the account-per-tenant pattern and Customer-tenancy OU in
[[learning-plan/06-security-iam/aws-account-structure|AWS Account Structure]].)

## What makes it work (and what to watch)

- **Automate onboarding.** Each new client means a new account, VPC, database,
  bucket, roles and peering connection. Script it with **CDK, Terraform or
  CloudFormation** so client #10 is identical to client #1.
- **Plan networking early.** Peering needs **non-overlapping VPC CIDRs**, so assign
  each client a unique range from day one. At larger scale, **PrivateLink or
  Transit Gateway** scales better than one peering link per client.
- **The shared part is still shared.** The compute layer touches every client's
  data; a bug there (e.g. assuming the wrong client's role) can still cross the
  wall. Ensure **each request uses only that client's credentials**.
- **Upgrades multiply.** Schema changes and patches must roll out to every client
  stack — another reason to automate.

## The decision — two questions

1. **Who's buying?** Enterprise / regulated → single-tenant. Price-sensitive volume
   / self-serve → multi-tenant.
2. **What would a data leak cost them?** High-stakes data points to single-tenant's
   infrastructure isolation; lower-stakes points to multi-tenant's shared economics.

## Exam-/review-relevant notes

- "Strongest isolation / per-customer cost / clear 'who can reach our data' answer"
  → **silo** (account per tenant).
- "Cheapest at volume, one stack to run" → **pool** (shared, app-enforced `tenant_id`).
- "Share stateless compute, isolate the data store" → **bridge** (the common startup middle).
- Multi-tenant isolation is only as strong as the **application code**; single-tenant
  isolation is enforced by **infrastructure/account boundaries** (see
  [[learning-plan/06-security-iam/aws-account-structure|account structure]]).
