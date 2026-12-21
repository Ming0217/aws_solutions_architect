---
title: Bootstrapping & AMI Baking — getting an EC2 instance ready for service
type: note
domain: compute
date: 2026-12-08
source: "Cantrill compute course slides (Bootstrapping, AMI Baking, Combination) + own notes"
tags:
  - aws
  - ec2
  - compute
  - bootstrapping
  - user-data
  - ami
  - golden-ami
  - automation
---

# Bootstrapping & AMI Baking

> Part of [[learning-plan/02-compute/02-compute|Compute]].
> Related: [[learning-plan/02-compute/scaling-strategies|Scaling strategies]]
> · [[learning-plan/02-compute/ec2-key-pairs|EC2 key pairs]]
> · [[learning-plan/08-automation-iac/08-automation-iac|Automation & IaC]]
> · [[learning-plan/06-security-iam/secrets-manager|Secrets Manager]]

Two ways to get an instance from a **fresh launch** to **ready for service** — the trade is
**speed vs flexibility**. Real-world best practice **combines** them.

## Trade-off at a glance

| | Bootstrapping only | AMI baking only | Combination |
|---|---|---|---|
| Time to "ready" | **Slow** (installs every launch) | **Fast** (pre-installed) | **Fast** |
| Flexibility | **High** (edit script anytime) | **Low** (re-bake to change) | **High** |
| Best for | small installs, changing config | large stable installs | both |

## Bootstrapping (configure *at launch*)

**The instance configures itself on boot by running a script you hand it.**

- Script is attached via **User Data** at launch. On Linux, **cloud-init** runs it
  **once, as root, on first boot**.
- "Can contain anything" — install packages, pull app code, fetch config, register with
  other services.
- **Flexible but slow:** the slide's "20+5" — a 25-min install **re-runs on every single
  instance, every launch**, before it's ready.

**User Data facts:**
- Part of instance **metadata** → readable at `http://169.254.169.254/latest/user-data`.
- **AWS does not validate it.** If the script fails, the instance **still shows "running"**
  — EC2 has no idea the app didn't come up. **Bootstrap failures are silent.**
- **~16 KB raw limit.** For more, have user data download a larger script.
- **Not secret** — anyone on the instance can read it via metadata. **Don't put long-term
  credentials in User Data**; pull secrets at boot from [[learning-plan/06-security-iam/secrets-manager|Secrets Manager]].

## AMI Baking ("golden AMI" — configure *ahead of time*)

**Do the slow install once, then freeze it into a custom image.**

1. Launch a **master instance**; perform the time-consuming install tasks.
2. **Create an AMI** from it.
3. Launch **many instances from that AMI** — each is **already configured, ready immediately**.

- **Fast but inflexible:** config is **frozen at bake time**. To change anything (patch,
  new app version) you must **re-bake a new AMI**.
- **AMIs are region-specific** — copy to other regions to use them there.

## The combination (best practice)

**Split the work by how often it changes:**

- **Bake** the **slow + stable** parts into an AMI → OS hardening, large runtimes /
  dependencies, the heavy part of the app install. *(Saves that time on every launch.)*
- **Bootstrap** the **fast + changing** parts via User Data at launch → latest app version,
  environment-specific config, secrets pulled at boot.

→ **Fast launch** (heavy lifting pre-baked) **and** flexibility (per-launch customization
without re-baking).

## Why it matters for scaling

With Auto Scaling, a **slow bootstrap = slow scale-out** — new instances take ~25 min to
help with a spike that may be over by then. A **golden AMI makes scale-out near-instant**;
the **combination** keeps scale-out fast while each instance still picks up the latest
config. See [[learning-plan/02-compute/scaling-strategies|Scaling strategies]].

## Tooling

- **Baking:** **EC2 Image Builder** (AWS) or **Packer** (HashiCorp) automate the master →
  AMI pipeline.
- **Bootstrapping:** **cloud-init** (Linux default) or CloudFormation's **cfn-init**.

## Exam-/advisory-relevant notes

- **User Data** runs once at first boot, as root; **AWS doesn't validate it → silent
  failures**; **16 KB** limit; **not secret**.
- **Golden AMI** = fast launch, stale/inflexible; **bootstrap** = flexible, slow.
- **Combination** (bake stable + bootstrap changing) is the standard pattern, especially
  with Auto Scaling + launch templates.
