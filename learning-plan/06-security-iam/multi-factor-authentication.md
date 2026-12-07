---
title: Multi-Factor Authentication (factors, strength, and post-quantum implications)
type: note
domain: security-iam
date: 2026-11-04
source: "Own notes + Kiro discussion; NIST PQC standards (2024); AWS MFA docs."
tags:
  - aws
  - security
  - mfa
  - authentication
  - fido2
  - passkeys
  - post-quantum
  - cryptography
---

# Multi-Factor Authentication (MFA)

> Part of [[learning-plan/06-security-iam/06-security-iam|Security, Identity & IAM]].
> Related: [[learning-plan/06-security-iam/aws-account-structure|AWS Account Structure]] (root MFA, break-glass)
> · [[learning-plan/06-security-iam/federation|IAM Federation]] (Identity Center enforces MFA)
> · [[learning-plan/06-security-iam/iam-users-groups-roles-policies|IAM Users, Groups, Roles & Policies]]
> · [[learning-plan/06-security-iam/oauth2-oidc-authentication-authorization|OAuth2 / OIDC — AuthN vs AuthZ]]

A password alone is one secret: if it leaks, **anyone can be you**. MFA requires
**two or more factors from *different* categories**, so a single leak isn't enough.

## The factor categories ("something you ___")

| Category | "Something you…" | Examples |
|---|---|---|
| **Knowledge** | …know | password, PIN, passphrase, security-question answer |
| **Possession** | …have | authenticator app (TOTP), **FIDO2 security key / passkey**, bank card, hardware token, SMS code |
| **Inherence** | …are | fingerprint, face, voice, iris/retina (biometrics) |
| **Location** | …are (where) | GPS/geofence, corporate network vs. public wifi, source IP |
| **Behavior** *(5th, less common)* | …do | typing rhythm, gait, usage patterns (behavioral biometrics) |

## The rule that makes it "multi-factor"

The factors must come from **different categories**. Two passwords aren't MFA (both
Knowledge). Password **+** TOTP **is** MFA (Knowledge + Possession). More factors,
and factors from more categories, are harder to fake.

## Not all factors are equally strong

- **SMS codes** — weakest possession factor (SIM-swap, interceptable).
- **TOTP apps** (Google Authenticator, Authy) — better, but **phishable** (you can be
  tricked into typing the code into a fake site).
- **FIDO2 security keys / passkeys** — **phishing-resistant**: the credential is
  cryptographically bound to the real site's origin, so a fake site can't use it. The
  gold standard for privileged access (root, admins, break-glass).

## MFA on AWS

- Supported on the **root user**, IAM users, and via **IAM Identity Center**, using
  **virtual authenticator apps (TOTP)**, **FIDO2 security keys / passkeys**, or
  **hardware TOTP tokens**.
- AWS now **requires MFA on the root user** of management/standalone accounts — the
  "hardware MFA on every root" point in [[learning-plan/06-security-iam/aws-account-structure|AWS Account Structure]].
- Prefer **phishing-resistant (FIDO2)** MFA for root, admins, and break-glass access.

## Post-quantum implications

Quantum computing threatens MFA, but **not where the hype points**. The key split:

- **Shor's algorithm** (on a future large fault-tolerant quantum computer — a
  "cryptographically-relevant quantum computer," CRQC, which does **not** exist yet)
  breaks **public-key** crypto: **RSA, Diffie-Hellman, elliptic-curve (ECC)**.
- **Grover's algorithm** gives only a **quadratic** speedup against symmetric crypto,
  so **AES-256 and SHA-256/384 stay safe** (use 256-bit keys).

That split decides which factors are exposed:

| Factor | Crypto underneath | Quantum-exposed? |
|---|---|---|
| Password / PIN | hashing (symmetric) | **No** — weakness is guessing/phishing |
| TOTP app | HMAC + shared secret (symmetric) | **No** — symmetric; quantum-safe |
| **FIDO2 / passkey** | **public-key signatures (ECDSA/EdDSA/RSA)** | **Yes** — the real exposure |
| Biometric / Location | not RSA/ECC-style crypto | Not the crypto target |

> The irony: the **strongest** factor (FIDO2/passkeys) is the one with genuine quantum
> exposure, because it's **signature-based**. The weaker-in-practice TOTP is
> cryptographically quantum-safe. "Quantum breaks MFA" really means *a CRQC could
> eventually forge the signatures behind passkeys and certificate auth.*

### The three defensive approaches (e.g. Andrew Yao's framing), assessed

- **Post-quantum cryptography (PQC) — the real, deployable fix.** Classical algorithms
  immune to Shor. NIST standardized it Aug 2024: **ML-KEM** (FIPS 203, key exchange),
  **ML-DSA** (FIPS 204, signatures), **SLH-DSA** (FIPS 205, hash-based signatures). The
  actionable MFA step is migrating signature-based authenticators to **ML-DSA** — work
  in progress in the **FIDO Alliance / W3C WebAuthn**.
- **Quantum Key Distribution (QKD) — niche.** Shares keys via quantum physics, but needs
  special hardware/fiber, is range-limited and point-to-point, and **doesn't solve
  authentication**. NSA and many cryptographers recommend PQC over QKD for general use.
  Not an MFA mechanism.
- **Quantum Position Verification (QPV) — research-stage, and fundamentally limited.**
  Proves a user is physically at a claimed location (e.g. via signal timing). Maps to
  the *Location* factor, but a known impossibility result (Buhrman et al., 2011) shows
  general position-based quantum crypto is **breakable by adversaries who pre-share
  enough quantum entanglement**; security only holds if you can *bound* the attacker's
  entanglement. **Not a deployable MFA factor today.**

### Practical takeaways

- "Quantum → use location/QPV for MFA" **overstates QPV**. The real path is the
  opposite: keep strong factors and make the **public-key** ones **post-quantum**
  (ML-DSA in passkeys/FIDO2, PQ TLS for the channel).
- The nearer-term worry isn't the login event (short-lived) but **"harvest now, decrypt
  later"** — capturing today's encrypted data/secrets to decrypt once a CRQC exists.
  That's a *confidentiality* concern driving PQC migration **now**, before any CRQC.
- **AWS** already ships **hybrid post-quantum TLS** (ML-KEM/Kyber key exchange) on
  **KMS, ACM, Secrets Manager**, via **s2n-tls** and **AWS-LC**.

## Exam-/review-relevant notes

- MFA = factors from **different categories**; two of the same category isn't MFA.
- "Phishing-resistant MFA" → **FIDO2 / WebAuthn security keys / passkeys**.
- "Protect the root user" → hardware/FIDO2 MFA, no root access keys (see account-structure note).
- Quantum: **Shor breaks public-key (RSA/ECC); Grover only dents symmetric (AES-256/SHA-256 stay safe).**
- The post-quantum fix that matters is **PQC signatures (ML-DSA)** for FIDO2/certs — **not** QKD or QPV, which are niche/research-stage.
