---
title: AWS CLI Profiles (what they map to, and best practices)
type: note
domain: automation-iac
date: 2026-11-04
source: "Own notes + Kiro discussion"
tags:
  - aws
  - cli
  - profiles
  - credentials
  - sso
  - identity-center
  - security
---

# AWS CLI Profiles

> Part of [[learning-plan/08-automation-iac/08-automation-iac|Automation & IaC]].
> Related: [[learning-plan/06-security-iam/federation|IAM Federation]]
> · [[learning-plan/06-security-iam/aws-account-structure|AWS Account Structure]]
> · [[learning-plan/06-security-iam/iam-users-groups-roles-policies|IAM Users, Groups, Roles & Policies]]

## A profile is not one-to-one with an AWS account

A CLI **profile = a named (identity/role + settings) you authenticate *with***. The
**account is a consequence of that identity**, not of the profile name. The
relationship is **one account ↔ many profiles**:

- **One account, many profiles.** `prod-readonly` and `prod-admin` can point at the
  *same* account via different roles; add more that differ only by region/output.
- **A profile resolves to one account *when used*** — determined by its credentials/role.
- **A profile can even target a *different* account than its own credentials**, via
  role chaining (`source_profile` + `role_arn` assuming into another account).
- **IAM Identity Center** generates **one profile per (account × permission set)** — an
  account with three permission sets you can use = three profiles. Definitely not 1:1.

**Check what a profile really resolves to:**
```bash
aws sts get-caller-identity --profile <name>   # returns the Account + assumed identity
```
Two different profiles can return the same `Account`.

### Profile types (in `~/.aws/config` and `~/.aws/credentials`)

- **Static keys** — access key + secret (avoid; long-lived).
- **Assume-role** — `source_profile` + `role_arn` (cross-account / role switching).
- **SSO / Identity Center** — `sso_session` + `sso_account_id` + `sso_role_name` (temporary, auto-refresh).
- **credential_process** — an external helper vends temporary creds (e.g. an enterprise/Midway tool).

## Best practices

1. **Prefer short-lived, federated credentials over static keys.** Best: **IAM
   Identity Center** (`aws configure sso`). Also good: **assume-role** and
   **`credential_process`**. For CI/CD use **OIDC federation** (e.g. GitHub Actions →
   IAM role), not keys in a profile.
2. **Keep `default` empty or harmless.** One forgotten `--profile` shouldn't hit prod.
   Always pass `--profile` or set `AWS_PROFILE` explicitly.
3. **Name profiles consistently: `<account-or-alias>-<role>`** (e.g. `acme-prod-readonly`).
   Since profiles aren't 1:1 with accounts, the name is your main defense against
   acting in the wrong account.
4. **Least privilege per profile.** Separate read-only and admin profiles for the same
   account; live in read-only, switch to admin only when needed.
5. **Use a shared `sso-session` block** so many Identity Center profiles don't repeat settings.
6. **Make the current profile visible and verify before risky commands** — show
   `$AWS_PROFILE` in your shell prompt; run `aws sts get-caller-identity` first.
7. **Protect the files.** `chmod 600 ~/.aws/credentials`, never commit `~/.aws/` or keys,
   prefer `credential_process`/SSO so there's nothing long-lived to leak.
8. **Set `region`/`output` per profile** rather than leaning on a surprising global default.

## Example `~/.aws/config`

```ini
[sso-session acme]
sso_start_url = https://acme.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile acme-prod-readonly]
sso_session = acme
sso_account_id = 111122223333
sso_role_name = ReadOnly
region = us-east-1
output = json

[profile acme-prod-admin]
sso_session = acme
sso_account_id = 111122223333
sso_role_name = Admin
region = us-east-1

[profile cross-deploy]                 # assume into another account
source_profile = acme-dev-admin
role_arn = arn:aws:iam::444455556666:role/Deploy
mfa_serial = arn:aws:iam::...:mfa/alias
```

## Exam-/review-relevant notes

- A profile maps to an **identity + settings**, not an account; **one account can back
  many profiles**, and role chaining lets one profile target a different account.
- Identity Center = **one profile per (account × permission set)**.
- Prefer **SSO / assume-role / credential_process** over static keys; CI/CD → **OIDC**.
- Keep **`default`** harmless; name profiles clearly; verify with
  `aws sts get-caller-identity` before anything destructive.
