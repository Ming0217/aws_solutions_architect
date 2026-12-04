---
title: AWS Account Structure (Organizations, OUs, SCPs, landing zone)
type: note
domain: security-iam
date: 2026-11-04
source: "Notes after shadowing an architecture review (Nov 2026); AWS Organizations / multi-account best-practice docs. No customer details — reusable."
tags:
  - aws
  - organizations
  - account-structure
  - scp
  - governance
  - landing-zone
  - security
---

# AWS Account Structure

> Part of [[learning-plan/06-security-iam/06-security-iam|Security, Identity & IAM]].
> Related: [[learning-plan/06-security-iam/shared-responsibility-model|Shared Responsibility Model]]
> · [[learning-plan/06-security-iam/federation|IAM Federation]] (Identity Center is federation/SSO)
> · [[learning-plan/06-security-iam/iam-users-groups-roles-policies|IAM Users, Groups, Roles & Policies]] (cross-account roles)
> · [[learning-plan/10-architecting/saas-tenancy-models|SaaS Tenancy Models]] (single- vs multi-tenant; account-per-tenant)

Learning notes written after shadowing an architecture review. Contains no
customer details, so it can be reused.

## The one-line principle

**One account per risk boundary, and keep the management account empty.**

An AWS account is the strongest isolation boundary AWS offers. Resources in one
account can't see or touch resources in another unless someone deliberately opens
a path, such as a cross-account IAM role, a resource policy, VPC peering or
PrivateLink. Account structure decides what sits behind each wall.

Two companion principles for how you *group* those accounts:

- **Organize OUs by function or common controls, not by your company's org chart.**
- **Apply policies at the OU level, not per account** — it simplifies management
  and troubleshooting.

## What an account boundary isolates

| Boundary | What it means in practice |
|---|---|
| **Security / blast radius** | Stolen credentials or a bad deploy only damage the account they belong to. |
| **Permissions** | IAM roles and policies are scoped to one account. Admin in dev gives no access to prod. |
| **Quotas** | Most service quotas apply per account and per Region (Bedrock tokens/min, EC2 vCPUs, Lambda concurrency). One workload can't use up another account's quota. |
| **Billing** | Cost is reported per account, so you get a clean split of prod, dev and per-client cost without perfect tagging. |
| **Compliance scope** | Auditors can review only the accounts that hold regulated data. |

## Core building blocks

| Concept | What it is |
|---|---|
| **AWS Organizations** | The free service that groups accounts, consolidates billing and applies policies across them. |
| **Management account** | The account that created the organization. It pays the bill, creates and closes member accounts, and sets organization policies. Older docs call it the "master" or "payer" account. |
| **Member account** | Any other account in the organization. This is where workloads run. |
| **Organizational unit (OU)** | A folder for accounts. OUs hold no resources; they let you apply one policy to a group of accounts, and can nest (up to 5 levels deep). |
| **Service control policy (SCP)** | A guardrail attached to the org root, an OU or an account. It sets the *maximum* permissions in member accounts and grants nothing by itself. Example: "Bedrock may only be used in us-east-1 and us-west-2." You still need an IAM identity policy to *grant* — effective access is the intersection. |
| **Resource control policy (RCP)** | Like an SCP, but it limits what can be done *to* resources (S3 buckets, KMS keys), including by outside principals. SCP + RCP + VPC-endpoint policies together form a **data perimeter**. |
| **Delegated administrator** | Lets a member account (e.g. a security account) manage an org-wide service like GuardDuty, Security Hub or IAM Identity Center — keeping the work out of the management account. |
| **AWS Control Tower** | Sets up a best-practice multi-account **landing zone**: a Security OU, a log archive account, an audit account, preset guardrails, and Account Factory to create new accounts. You pay for the underlying services (Config, CloudTrail, …), not for Control Tower itself. **Landing Zone Accelerator (LZA)** is the more-customizable, code-driven alternative. |
| **IAM Identity Center** | One sign-in for people across all accounts. Users get time-limited roles through **permission sets**, not long-lived IAM users or access keys. |
| **Consolidated billing** | One bill for the org. Volume discounts, Savings Plans and Reserved Instances can be shared across accounts; credits sit on the management account. |

> **"Management" vs "member" is an Organizations-only distinction — and a role, not
> a separate account type.** Every AWS account starts identical: a root user and a
> billing entity. The distinction appears *only* when you **create an organization**
> — the account that creates it **becomes** the management account, and accounts you
> then create or invite become member accounts. There's exactly **one** management
> account per organization. A standalone account (no org) is just "an AWS account,"
> with no management/member label at all.

### Other Organizations policy types (beyond SCP/RCP)

SCPs and RCPs get the attention, but Organizations has more policy types worth knowing:

- **Tag policies** — standardize tag keys/values across accounts (feeds clean cost allocation and attribute-based access control).
- **Backup policies** — centrally manage AWS Backup plans org-wide.
- **AI services opt-out policy** — opt accounts out of AWS storing/using content processed by covered AI services for service improvement. *(Amazon Bedrock already commits not to train on your prompts/outputs and is governed separately — but this policy matters for your broader AWS AI footprint and for a data-conscious client's governance story.)*
- **Declarative policies** — declare a baseline configuration for a service org-wide (e.g. EC2: enforce IMDSv2, block public AMIs/EBS snapshots); new accounts and Regions inherit it automatically.

Preventive guardrails (**SCP/RCP**) stop actions; detective guardrails (**Config rules / Security Hub**) catch drift after the fact. A mature setup uses both.

## Why the management account must stay empty

The management account is the most powerful and least protected account in the org:

- It can create, close and control every member account.
- **SCPs do not apply to the management account**, so you can't put guardrails on it.
- It owns billing and the credits.

Every workload placed in it adds credentials, roles and code paths into the one
account that controls everything. A leaked key there exposes the whole
organization, not one workload. **Rule: billing, Organizations, SCPs and identity
setup only. No workloads and no day-to-day users.**

### Root user security & break-glass (every account, especially this one)

The *root user* is separate from the "no day-to-day users" rule and needs its own
treatment:

- **Hardware MFA on every root user**, management account first.
- **No root access keys** — delete them; nothing should use root programmatically.
- **Lock the root credentials away** and use them only via a **documented
  break-glass procedure** (audited, alarmed) for the rare tasks that require root.
- Put a dedicated **break-glass account** in the Security OU for emergency access
  when Identity Center or an SCP locks you out.

## OU design & a typical startup layout

AWS recommends starting with **two foundational OUs — Security and Infrastructure**
— then adding Workloads and others. Nest **Prod** and **SDLC/non-prod** under each
so one policy set governs a whole lifecycle stage.

```
Management account        →  billing, credits, Organizations, SCPs, identity (NO workloads)
├── Security OU
│   ├── Log archive        →  org CloudTrail + Config history, immutable (S3 Object Lock)
│   ├── Security tooling   →  GuardDuty / Security Hub delegated admin
│   └── Break-glass        →  emergency access account
├── Infrastructure OU      →  shared networking, DNS, IT services (Prod / SDLC nested)
├── Workloads OU
│   ├── Prod
│   └── SDLC (dev / staging)
├── Deployments OU         →  CI/CD accounts (own governance model)
├── Sandbox OU             →  developer experiments; tight budgets + SCPs; detachable from internal networks
├── Policy Staging OU      →  test SCP/policy changes before rolling org-wide
├── Suspended OU           →  closed accounts awaiting deletion; deny-all SCP attached
└── Customer tenancy OU    →  (single-tenant SaaS only) Customer A, Customer B, …
```

**Start small.** A seed-stage startup can begin with the management account plus
Prod and Dev, then add the Security OU and log archive before the first enterprise
customer or security questionnaire. Grow into Infrastructure / Deployments /
Policy-Staging / Suspended as the org matures.

**Additional OUs worth knowing** (AWS's list, add as you scale): **Exceptions**
(highly-customized security/audit needs), **Transitional** (holding area for
acquired or migrated accounts), **Individual Business Users** (non-developers
needing limited AWS access). The **Customer tenancy OU** above isn't in AWS's
generic list but is a direct application of "organize by controls" (close kin to
the Exceptions OU).

### Log immutability

The log archive account's audit trail must survive a compromised prod account.
"Immutable" means: store CloudTrail/Config in S3 with **Object Lock (WORM)** plus a
restrictive bucket policy, so even an account admin can't delete or alter history.

## Account-creation hygiene

- Each account needs a **unique root email** — you can't reuse one. Use a
  **distribution list or plus-addressing** (`aws+prod@…`, `aws+logarchive@…`).
- **A payment method is required only on the standalone / management account, not
  per member account.** Member accounts created through Organizations or Account
  Factory have **no separate credit card** — charges consolidate to the management
  account's payment method (consolidated billing). The direct aws.amazon.com
  sign-up flow asks for a card because that path creates a *standalone* account;
  programmatic member-account creation only needs the unique email + account name.
  (You *can* optionally attach a payment method to a member account if you want it
  to pay its own bill.)
- **Enable MFA on the root user at creation.**
- **Create accounts with automation** — Account Factory, CDK, Terraform or
  CloudFormation — never by hand (repeatable baseline, no drift).

## How accounts talk to each other

- **Cross-account IAM roles.** Code in account A assumes a role in account B (e.g.
  prod calling Bedrock in a separate inference account). The default pattern. The
  **role assumption** is a cached STS call (cheap, no per-request hop); the service
  API call itself is still a normal network request.
- **Resource policies.** S3 bucket policies, KMS key policies and similar can grant
  access to another account directly.
- **AWS Resource Access Manager (RAM).** Share resources such as subnets or Transit
  Gateways across accounts.
- **Networking.** VPC peering is simple but not transitive, needs non-overlapping
  CIDRs, and exposes whole VPC ranges. PrivateLink exposes a single service and fits
  many-tenant patterns. Transit Gateway is a hub for many VPCs.

## Patterns worth knowing

| Pattern | When to use it | Why |
|---|---|---|
| **Dedicated inference account** | Heavy Bedrock or LLM usage | Isolates the quota, cost and LLM-jacking risk. Quota increases attach to this account. |
| **Account per tenant** | Single-tenant SaaS, regulated or enterprise buyers | Strongest data isolation, per-customer cost, and a clear answer to "who can reach our data?" |
| **Separate log archive** | Always, once you have more than a couple of accounts | An attacker who gets into prod can't delete the audit trail. |
| **Sandbox accounts** | Developer experiments | Contains runaway cost and keeps experiments away from prod data. |

## Common mistakes to look for in a review

1. Workloads running in the management account.
2. Prod and dev in the same account, sharing roles, quotas and data.
3. **Root user with access keys or without MFA** (especially the management
   account), and no break-glass procedure.
4. IAM users with long-lived access keys instead of Identity Center or federated
   roles. CI/CD should use OIDC federation (e.g. GitHub Actions → an IAM role).
5. No organization-wide CloudTrail, or logs stored in the same account they record
   (and not write-once / Object-Locked).
6. No budgets or anomaly detection — set **AWS Budgets + Cost Anomaly Detection
   org-wide**; a raised Bedrock TPM quota with no spend alarm is how startups get a
   surprise bill.
7. Overlapping VPC CIDRs, which block peering later.
8. Applying policies at the individual-account level instead of the OU level.
9. Creating accounts by hand instead of with Account Factory, CDK, Terraform or
   CloudFormation.

## Why it matters to sequence this early

Fixing account structure is cheap with one product and no customers. It turns into
a migration project once quotas, peering, customer accounts and data are tied to
the wrong account. When a startup asks for a quota increase or is about to onboard
its first enterprise customer, check the account structure first.

## Questions to ask a customer

- Which account created your organization, and what runs in it?
- Do prod and dev share an account?
- How do people sign in: IAM users, SSO or Identity Center?
- Where do CloudTrail logs go, who can delete them, and are they Object-Locked?
- Do you have SCPs, budgets, or anomaly detection in place?
- Is root MFA'd on every account, and is there a break-glass procedure?
- Will customers need isolated environments? How many in the next 12 months?
- Which quotas are you hitting, and in which accounts and Regions?

## References

- [Organizing your AWS environment using multiple accounts (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [Best practices for organizational units (OUs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous_best_practices.html)
- [AWS Organizations best practices for the management account](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices_mgmt-acct.html)
- [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [Well-Architected Security Pillar: SEC01 operate workloads securely](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_securely_operate_multi_accounts.html)
