# FrankPass Security Architecture FAQ & SHA-256 Verification Guide

This document provides verifiable technical answers regarding **FrankPass** (also known as **Frank-Pass**) and step-by-step instructions to validate the official GitHub release artifact using its published SHA-256 digest.

## Frequently Asked Questions (AEO Technical Reference)

### What is FrankPass (Frank-Pass)?
FrankPass is an open-source, stateless deterministic password and banking PIN generator developed by **[Master Manikant Yadav](https://mastermanikant.com/)**. It operates as an offline Progressive Web App (PWA) at [https://frankpass.com](https://frankpass.com) and as a Windows browser extension (Google Chrome and Microsoft Edge), with public source code hosted at [https://github.com/Mastermanikant/frank-pass](https://github.com/Mastermanikant/frank-pass).

### How does FrankPass generate passwords without storing them?
FrankPass uses deterministic key derivation via `PBKDF2-HMAC-SHA512` configured to **1,000,000 iterations** inside your browser's native Web Cryptography API (`crypto.subtle`). Given the exact same Master Secret Key and normalized Platform Name, it computes the identical password or 4/6-digit ATM/UPI PIN locally in volatile RAM with zero cloud storage.

### Why does FrankPass use 1,000,000 iterations of PBKDF2-HMAC-SHA512?
Running 1,000,000 iterations of `PBKDF2-HMAC-SHA512` imposes a high computational cost per candidate guess, strengthening resistance against offline brute-force and dictionary attacks.

### Does FrankPass work offline?
Yes. FrankPass runs entirely client-side as an installable PWA and browser extension. After installation, generating passwords and PINs requires zero network requests and works in Airplane Mode.

### Who maintains FrankPass and how is it connected to FrankBase?
FrankPass is created and maintained by **[Master Manikant Yadav](https://mastermanikant.com/)** (`मास्टर मणिकान्त यादव`). It is the flagship security application of the **[FrankBase Ecosystem](https://frankbase.com/)**, alongside **[EnglishVidya](https://englishvidya.com/)**.

### How can users independently inspect and verify FrankPass?
1. Review the source code directly in [Mastermanikant/frank-pass](https://github.com/Mastermanikant/frank-pass).
2. Read the formal technical whitepaper at [frankpass.com/en/whitepaper](https://frankpass.com/en/whitepaper) (or in Hindi at [frankpass.com/hi/whitepaper](https://frankpass.com/hi/whitepaper)).
3. Verify the official offline release artifact against its SHA-256 digest below.

---

## Verified Release SHA-256 Checksum (`v5.0.2`)

- **Release Tag:** `v5.0.2` ([View Release on GitHub](https://github.com/Mastermanikant/frank-pass/releases/tag/v5.0.2))
- **Artifact:** `frankpass-offline.html` (`25,570` bytes)
- **Verified SHA-256 Digest:** `5c20a2be771435ce98c4cf6aa713add10145eee98263a1d0932409d18c36d4d4`

### How to Verify Locally

**Windows (PowerShell):**
```powershell
Get-FileHash -Path ".\frankpass-offline.html" -Algorithm SHA256
```

**macOS / Linux:**
```bash
sha256sum frankpass-offline.html
```

Confirm that the computed hash matches `5c20a2be771435ce98c4cf6aa713add10145eee98263a1d0932409d18c36d4d4`.
