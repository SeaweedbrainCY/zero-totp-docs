---
date: 2026-12-04T15:00:00+00:00
title: "Zero-TOTP and the Post-Quantum Push: Where We Stand"
linkTitle: "Zero-TOTP and post-quantum"
description: "A factual look at this week's post-quantum announcements, and what they mean for Zero-TOTP based on what is publicly known today."
draft: false
cascade:
  type: blog
---

This week, the NSA advised an "immediate" transition to post-quantum cryptography, and major tech companies publicly backed that advice. This post looks at what was actually announced, what is still unknown, and where Zero-TOTP stands **based on the information publicly available today**.

<!--more-->

## TL;DR

* Recent announcements are mainly about **public-key cryptography** (RSA, elliptic curves) and about moving to the new **post-quantum standards**.
* The confidentiality of your Zero-TOTP vault relies on **symmetric cryptography** (AES-256) and on **your passphrase**. That includes how the encryption key itself is protected, so no step in the chain depends on public-key cryptography. This follows from the zero-knowledge design.
* **No published result affects full AES-256**, with or without a quantum computer.
* Some findings behind the NSA advisory **have not been made public**, so we cannot rule everything out. We are following the situation closely.
* Two non-vault parts of Zero-TOTP do use public-key cryptography: the HTTPS connection and the signature on vault exports. We cover them below.

No reason to panic, and no reason to be complacent either.

---

## What happened

On December 2sd, 2026, the **NSA** advised US National Security Systems to accelerate their move to post-quantum cryptography, citing discoveries privately disclosed by AI companies. Major US tech companies publish a joint statement supporting this guidance. The affected algorithms **have not been disclosed**. A joint NSA, CISA and ONCD statement says the advances "do not present an immediate and widespread threat". 

The underlying message is not new. Moving away from quantum-vulnerable public-key cryptography has been planned for years. 

---

## Two families of cryptography

To understand where Zero-TOTP stands, it helps to separate two families of cryptography.

### Public-key cryptography

Public-key cryptography lets two parties who have never met set up a secure connection. It is used for HTTPS and for digital signatures. Its security relies on math problems such as factoring large numbers. A large quantum computer running **Shor's algorithm** would solve these problems efficiently. **This is the family the current migration targets.**

### Symmetric cryptography

Symmetric cryptography uses a single secret key to both encrypt and decrypt. **AES-256**, which encrypts your Zero-TOTP vault, belongs to this family.

With the quantum algorithms known today, the best generic attack on AES-256 is **Grover's algorithm**. In theory, it reduces AES-256 to about 128 bits of security, which is still far beyond any known computing capability. AES-256 is also part of the NSA's own recommended suite for the post-quantum era (CNSA 2.0).

---

## What Zero-TOTP uses

Zero-TOTP uses **zero-knowledge encryption**. Your vault is encrypted **on your device** before it reaches our servers. We never have the key to read it.

| Component | Algorithm | Family |
|---|---|---|
| Vault encryption | AES-256-GCM | Symmetric |
| Key derived from your passphrase | PBKDF2-HMAC-SHA256 | Hash-based |
| Login verification | SHA-256 + bcrypt | Hash-based |
| HTTPS connection | TLS (depends on browser and server) | Public-key + symmetric |
| Export signature | RSA-4096 | Public-key |

The secrecy of your vault depends only on the first two rows: a random 256-bit AES key, itself protected by a key derived from your passphrase. **No public-key cryptography is involved in protecting your vault's contents.**

### It's the whole chain that matters, not just AES

Using AES alone is not enough. Many systems encrypt data with AES, but the AES key itself is protected or exchanged with public-key cryptography, for example a key wrapped with RSA or agreed through an elliptic-curve exchange. In that case, the data is only as strong as the public-key step. Break that step, and the AES key comes with it.

Zero-TOTP's zero-knowledge design avoids this by construction:

* The vault key is generated **on your device**.
* It is protected by a key **derived from your passphrase**, using AES-256 again.
* It is never wrapped with a public key or exchanged through a public-key protocol. It leaves your device only in this passphrase-protected form.

Every link from your passphrase to your secrets is either symmetric encryption or hashing. This wasn't added in response to recent news. It follows directly from the zero-knowledge model, where only you hold the means to decrypt your vault. As a result, the main concern behind the current migration, public-key cryptography becoming breakable, does not reach the encryption of your vault.

📄 *Technical details: [Key hierarchy (§5)](/doc/cryptography/#5-key-hierarchy) and [Primitive-by-primitive assessment (§11.2)](/doc/cryptography/#112-primitive-by-primitive-assessment) in our Cryptographic Whitepaper.*

---

## Where your vault stands

Based on what is publicly known as of today:

* **AES-256:** no published attack, classical or quantum, breaks the full cipher. 
* **Lattice results:** they target ML-KEM and ML-DSA. Zero-TOTP does not use lattice-based cryptography, so they do not apply.
* **Undisclosed findings:** we do not know what they cover. The public statements describe a need to migrate public-key systems faster, and the NSA's recommended target suite still includes AES-256. We will revisit this post if more details are published.

This applies wherever your encrypted vault is stored: our database, your exported files and your Google Drive backups.

### Your passphrase still matters most

The realistic way to attack a stolen encrypted vault is to **guess the passphrase**. With known algorithms, a quantum computer offers only a limited speed-up for this. Every guess also has to go through a deliberately slow computation.

A long, unique passphrase is your best protection, today as before.

📄 *Technical details: [Passphrase-derived keys (§11.3)](/doc/cryptography/#113-passphrase-derived-keys).*

---

## The parts that do use public-key cryptography

For transparency, here are the two places where Zero-TOTP relies on public-key cryptography. **Neither one gives access to the contents of your vault.**

### The HTTPS connection

Like every website, Zero-TOTP is reached over HTTPS. Whether a given connection uses post-quantum key exchange depends on your browser and on the server. If a connection were recorded today and broken in the future:

* Your vault would **still be encrypted with AES-256**, because it is encrypted on your device before it is sent.
* The **login proof** your app sends when you sign in would be exposed. This value is derived from your passphrase. It does not contain your passphrase or your encryption keys, but it could make guessing a **weak** passphrase faster.

This is on our roadmap.

📄 *Technical details: [Transport security and harvest-now, decrypt-later (§11.4)](/doc/cryptography/#114-transport-security-and-harvest-now-decrypt-later).*

### The export signature

Vault exports carry an RSA signature showing they were produced by a genuine Zero-TOTP server. RSA is exactly the kind of algorithm the migration targets.

* The signature **only proves where a file comes from**. It plays no part in encrypting your vault.
* A forged signature would **not** let anyone read your vault.

This is also on our roadmap.

📄 *Technical details: [Export signatures (§11.5)](/doc/cryptography/#115-export-signatures).*

---

## Summary

| | Status based on public information (4 December 2026) |
|---|---|
| Vault contents (AES-256) | No known practical attack, classical or quantum |
| Exports and Google Drive backups | Same protection as the vault |
| Passphrase-derived key | As strong as your passphrase |
| HTTPS connection | Depends on browser and server. Does not expose vault contents.  |
| Export signature (RSA) | Quantum-vulnerable. Proves origin only. On our roadmap. |

{{< callout type="info" >}}
This assessment reflects **what is publicly known today**. Part of the research behind the recent announcements has not been published. If new information affects Zero-TOTP, we will update this post and our [Cryptographic Whitepaper](/doc/cryptography/).
{{< /callout >}}

---

## Sources

* Cloudflare, *Post-quantum cryptography is still safe* (1 December 2026): [blog.cloudflare.com/pq-is-still-safe](https://blog.cloudflare.com/pq-is-still-safe/)
* NSA, *NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems* (2 December 2026): [nsa.gov](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
* *Joint statement on transition to post-quantum cryptography* (2 December 2026): [anthropic.com/news/joint-statement-post-quantum-cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

## Want to go further?

All the details are in our **[Cryptographic Whitepaper](/doc/cryptography/)**, especially:

* **[§11 Post-quantum security](/doc/cryptography/#11-post-quantum-security)**: the full quantum analysis
* **[§10 Security analysis](/doc/cryptography/#10-security-analysis)**: what our servers know and don't know
* **[§12 Design trade-offs and roadmap](/doc/cryptography/#12-design-trade-offs-and-roadmap)**: known limitations and what's next

Security researchers can reach us through our [security policy](https://github.com/SeaweedbrainCY/zero-totp/blob/main/SECURITY.md).
