---
date: 2026-12-04T14:29:30+00:00
title: "Zero-TOTP — Cryptographic Whitepaper"
linkTitle: "Cryptographic Whitepaper"
description: 'How Zero-TOTP implements and use cryptography'
draft: false
cascade:
  type: docs
---


*Document revision: December 2026.*

---

## Table of contents

1. [Abstract](#1-abstract)
2. [Notation](#2-notation)
3. [Design goals and threat model](#3-design-goals-and-threat-model)
4. [Cryptographic primitives](#4-cryptographic-primitives)
5. [Key hierarchy](#5-key-hierarchy)
6. [Protocols](#6-protocols)
   1. [Registration](#61-registration)
   2. [Authentication](#62-authentication)
   3. [Vault unlock](#63-vault-unlock)
   4. [Encryption of TOTP entries](#64-encryption-of-totp-entries)
   5. [Passphrase change and key rotation](#65-passphrase-change-and-key-rotation)
   6. [Session management](#66-session-management)
7. [Vault export, backups and signatures](#7-vault-export-backups-and-signatures)
8. [Server-side encryption](#8-server-side-encryption)
9. [Platform-specific key storage (iOS, in development)](#9-platform-specific-key-storage-ios-in-development)
10. [Security analysis](#10-security-analysis)
11. [Post-quantum security](#11-post-quantum-security)
12. [Design trade-offs and roadmap](#12-design-trade-offs-and-roadmap)
13. [Parameter summary](#13-parameter-summary)
14. [Source code map](#14-source-code-map)
15. [References](#15-references)

---

## 1. Abstract

Zero-TOTP is an open-source TOTP (RFC 6238) authenticator available as a web application and an offline "rescue" application, with an iOS application in development. Its core property is **zero-knowledge encryption (ZKE)**: every TOTP secret and its metadata (name, URI, tags, color, …) is encrypted on the user's device before being sent to the server. The server stores only ciphertexts and never receives the material needed to decrypt them.

This is achieved with a two-level key hierarchy:

- A random 256-bit **ZKE key** encrypts every vault entry with AES-256-GCM.
- The ZKE key is itself wrapped with a **Key Encryption Key (KEK)** derived from the user's passphrase with PBKDF2-HMAC-SHA256 (700 000 iterations).

Authentication against the API uses a separate, independently salted value derived from the passphrase. The server stores it as a bcrypt hash.

This document describes every cryptographic mechanism in the system, the data formats, the security guarantees and the known limitations.

The zero-knowledge layer uses only symmetric cryptography and hash functions. Stored vaults are therefore not exposed to Shor's algorithm. The quantum-vulnerable parts (TLS key exchange, export signatures) and their impact are covered in §11.

---

## 2. Notation

| Symbol | Meaning |
|---|---|
| `P` | User passphrase (UTF-8 string) |
| `‖` | Byte concatenation |
| `B64(x)` / `B64⁻¹(x)` | Standard Base64 encoding / decoding |
| `RAND(n)` | `n` bytes from a CSPRNG (`crypto.getRandomValues` in clients, `os.urandom` on the server) |
| `SHA256(x)` | SHA-256 digest |
| `PBKDF2(H, P, salt, c, L)` | PBKDF2 with PRF HMAC-`H`, `c` iterations, output length `L` bytes |
| `AES-GCM-Enc(K, IV, m)` | AES-GCM encryption, 128-bit tag appended to the ciphertext (WebCrypto convention) |
| `Sign_sk(m)` / `Verify_pk(m, σ)` | RSASSA-PKCS1-v1_5 with SHA-256 |

---

## 3. Design goals and threat model

### 3.1 Security goals

| # | Goal |
|---|---|
| G1 | **Confidentiality of the vault.** Nobody but the passphrase holder can read TOTP secrets or their metadata, including the service operator, the database administrator and the backup provider (Google Drive). |
| G2 | **Resistance to offline attacks after a data breach.** A full database dump must not allow practical recovery of vault contents without brute-forcing a strong passphrase through a slow KDF. |
| G3 | **Authentication without passphrase disclosure.** The API authenticates users without ever receiving `P` in clear text. |
| G4 | **Availability and portability.** A user can decrypt their vault without the Zero-TOTP server (exported file, Google Drive backup, rescue app, self-hosted instance). |
| G5 | **Backup provenance.** A client can check that an exported vault was produced by a genuine Zero-TOTP API instance. |

### 3.2 Actors and trust assumptions

| Actor | Trust level | Notes |
|---|---|---|
| User device / client runtime | **Trusted** | Browser WebCrypto, iOS WKWebView and the iOS Keychain are assumed uncompromised. |
| Zero-TOTP API & database | **Honest-but-curious** for confidentiality | Assumed to follow the protocol, but must not learn vault contents. See §10.3 and §12 for what an *actively malicious* server could do. |
| Network | **Untrusted** | TLS is assumed for all traffic. Cookies are `Secure` and `HttpOnly`. |
| Google Drive | **Untrusted** for confidentiality | Stores only end-to-end encrypted exports. |
| Code delivery (web) | **Trusted** | As with any web-based E2EE application, the JavaScript served to the browser must be the genuine code (see §12, T1). |

### 3.3 Out of scope

- Malware or a compromised OS on the user's device.
- Coercion of the user, and users choosing weak passphrases despite client-side policy enforcement.
- Side channels in browser or OS crypto implementations.

---

## 4. Cryptographic primitives

| Purpose | Primitive | Parameters | Implementation |
|---|---|---|---|
| Passphrase → KEK | PBKDF2-HMAC-SHA256 | 700 000 iterations, 128-bit random salt, 256-bit output | WebCrypto `deriveKey` |
| Vault / ZKE-key encryption | AES-256-GCM | 96-bit random IV per message, 128-bit tag | WebCrypto `encrypt` / `decrypt` |
| ZKE key generation | CSPRNG | 256 bits | `crypto.getRandomValues` |
| Salt generation | CSPRNG | 128 bits | `crypto.getRandomValues` |
| Client-side passphrase pre-hash | SHA-256 | `SHA256(UTF8(P) ‖ salt)`, 128-bit salt | WebCrypto `digest` |
| Server-side verifier storage | bcrypt | Library default cost (12), per-hash random salt | Python `bcrypt` |
| Export signature | RSASSA-PKCS1-v1_5 / SHA-256 | RSA 4096-bit when generated by the API (`ServerRSAKeys.generate`) | PyCryptodome (sign), WebCrypto (verify) |
| Export checksum | SHA-256 | Over canonical JSON of the encrypted secrets | Python `hashlib` |
| Server-side encryption key | PBKDF2-HMAC-SHA512 | 2 000 000 iterations, 256-bit output, static salt | PyCryptodome |
| Server-side encryption | AES-256-EAX | 128-bit nonce, 128-bit tag | PyCryptodome |
| Session / refresh tokens | UUIDv4 | 122 random bits (`os.urandom`) | Python `uuid` |
| Node identity (health check) | HMAC-SHA256 | Secret from configuration | Python `hmac` |

---

## 5. Key hierarchy

```mermaid
graph TD
    P[User passphrase P]
    S1[derivedKeySalt - 16 random bytes]
    S2[passphraseSalt - 16 random bytes]
    KEK[KEK - AES-256 key, never leaves client]
    ZKE[ZKE key - 256 random bits, never leaves client in clear]
    ZKEenc[zke_key_enc - stored on server]
    E1[enc_secret 1 - stored on server]
    E2[enc_secret N - stored on server]
    H[Auth pre-hash H - sent to server]
    BC[bcrypt H - stored on server]

    P --> KEK
    S1 --> KEK
    KEK -->|AES-256-GCM wraps| ZKEenc
    ZKE --> ZKEenc
    ZKE -->|AES-256-GCM| E1
    ZKE -->|AES-256-GCM| E2
    P --> H
    S2 --> H
    H -->|bcrypt on server| BC
```

| Key / value | Generated by | Stored where | Server can read it? |
|---|---|---|---|
| `P` (passphrase) | User | User's memory only | No |
| `derivedKeySalt` | Client, `RAND(16)` | Server DB (`User.derivedKeySalt`), exports | Yes (public value) |
| `KEK` | Client, `PBKDF2(SHA-256, P, derivedKeySalt, 700000, 32)` | Client memory only (transient) | No |
| `ZKE` | Client, `RAND(32)` | Client memory; iOS Keychain (optional, biometric-protected) | No |
| `zke_key_enc` | Client, `AES-GCM-Enc(KEK, …)` | Server DB (`ZKE_encryption_key`), exports | Ciphertext only |
| `passphraseSalt` | Client, `RAND(16)` | Server DB (`User.passphraseSalt`) | Yes (public value) |
| `H` (auth pre-hash) | Client | Sent to server on each login and sensitive operation | Yes, transiently |
| `bcrypt(H)` | Server | Server DB (`User.password`) | Yes |

Separate salts make the KEK and the authentication value `H` independent. Knowing `H` or `bcrypt(H)` does not reveal the KEK without recovering `P`.

---

## 6. Protocols

### 6.1 Registration

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API
    Note over C: User picks P (12+ chars, upper, digit, special)
    C->>C: ZKE = RAND(32)
    C->>C: derivedKeySalt = RAND(16)
    C->>C: KEK = PBKDF2-SHA256(P, derivedKeySalt, 700000)
    C->>C: zke_key_enc = AES-GCM-Enc(KEK, B64(ZKE))
    C->>C: passphraseSalt = RAND(16)
    C->>C: H = B64(SHA256(UTF8(P) || passphraseSalt))
    C->>S: POST /signup {username, email, password=H, ZKE_key=zke_key_enc, derivedKeySalt, passphraseSalt}
    S->>S: store bcrypt(H), salts, zke_key_enc
    S-->>C: session-token + refresh-token cookies
```

Notes:

- The plaintext that gets wrapped is the **Base64 string** of the 32-byte ZKE key, encoded as UTF-8 (`signup.component.ts`, `crypto.ts`).
- The server rejects verifiers longer than 72 bytes (bcrypt limit). `H` is always 44 characters, so this check never triggers for legitimate clients.

### 6.2 Authentication

Login has two steps: the client first retrieves the user's `passphraseSalt`, then proves knowledge of `H`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API
    C->>S: GET /login/specs?username=email
    alt user exists
        S-->>C: passphrase_salt
    else unknown email
        S-->>C: random fake salt B64(RAND(16))
    end
    C->>C: H = B64(SHA256(UTF8(P) || passphrase_salt))
    C->>S: POST /login {email, password=H}
    S->>S: bcrypt.checkpw(H, stored) (dummy check if user unknown)
    S-->>C: derivedKeySalt + session cookies
```

Protections in the API (`controllers.py`):

- **Account enumeration mitigation:** an unknown email gets a fake salt, and a dummy bcrypt check still runs to reduce timing differences between known and unknown accounts.
- **Rate limiting:** failed attempts are counted per source IP. Defaults are 10 failures, then a 15-minute ban (`login_attempts_limit_per_ip`, `login_ban_time`). The client IP is taken from `X-Forwarded-For` only when the request comes from a configured trusted proxy.
- **Generic errors:** wrong password and unknown user return the same message.

Sensitive operations (passphrase change, account deletion) recompute `H` the same way and send it for bcrypt verification.

### 6.3 Vault unlock

After authentication:

1. The client gets `derivedKeySalt` (login response or `GET /user/derived-key-salt`) and `zke_key_enc` (`GET /zke_encrypted_key`).
2. `KEK = PBKDF2-SHA256(P, derivedKeySalt, 700000, 32)`.
3. `ZKE = B64⁻¹(AES-GCM-Dec(KEK, zke_key_enc))`. If the GCM tag check fails, the passphrase is reported as wrong.
4. `ZKE` is imported as a WebCrypto `AES-GCM` `CryptoKey` and kept in memory.
5. `GET /all_secrets` returns `[{uuid, enc_secret}]`, and each entry is decrypted with `ZKE`.

The vault auto-locks after a user-configurable idle delay (default 10 minutes). Locking clears the in-memory key.

### 6.4 Encryption of TOTP entries

Each vault entry is a JSON object:

```json
{ "name": "...", "uri": "...", "secret": "BASE32SECRET", "color": "info", "favicon": false, "tags": ["..."] }
```

It is serialized and encrypted as one unit:

```
IV          = RAND(12)
c ‖ tag     = AES-GCM-Enc(ZKE, IV, UTF8(JSON(entry)))
enc_secret  = B64(c ‖ tag) + "," + B64(IV)
```

The same envelope format (`<ciphertext+tag in Base64>,<IV in Base64>`) is used for `zke_key_enc`.

- The server assigns a random UUIDv4 to each entry and stores `(uuid, user_id, enc_secret)`.
- **All** metadata is inside the ciphertext, including name, issuer URI, tags and color. The server only sees the number of entries, their approximate sizes and their UUIDs.
- After decryption, `TOTPEntryFromJSON` checks every field's type and falls back to safe defaults. A tampered-but-authentic plaintext (for example one produced by a buggy client) cannot inject unexpected types into the UI.

### 6.5 Passphrase change and key rotation

A passphrase change **fully rotates the key hierarchy**. The ZKE key is not just re-wrapped (`account.component.ts`):

1. Decrypt the whole vault with the current `ZKE`.
2. Generate `derivedKeySalt' = RAND(16)` and derive `KEK' = PBKDF2(P', derivedKeySalt')`.
3. Generate a new `ZKE' = RAND(32)`.
4. Re-encrypt every entry with `ZKE'` (fresh IVs) and wrap `ZKE'` with `KEK'`.
5. **Verification step:** unwrap `ZKE'` with `KEK'`, decrypt every new ciphertext and compare the TOTP secret with the original. The upload is aborted if anything differs.
6. Compute `H' = B64(SHA256(P' ‖ passphraseSalt'))` with a new `passphraseSalt' = RAND(16)`.
7. `PUT /update/vault` with the old `H`, `H'`, the new salts, `zke_key_enc'` and the re-encrypted vault.

Server-side safeguards (`endpoints_controllers/user.py`):

- The old `H` must pass the bcrypt check.
- The submitted set of UUIDs must exactly match the stored set, so no entry can be lost, added or taken from another user.
- All changes are written in a single repository operation (`UpdatePassphraseRepo.updatePassphrase`).
- An information email is sent to the account owner.

The user can also delete all existing Google Drive backups, which are still encrypted under the old key hierarchy (see §12, T3).

### 6.6 Session management

Session handling is not part of the zero-knowledge layer. It controls access to ciphertexts and to account operations.

| Token | Format | Default lifetime | Transport |
|---|---|---|---|
| Session token | UUIDv4 | 10 min (`session_token_validity`) | Cookie `session-token` (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/api/`) or Bearer header (iOS) |
| Refresh token | UUIDv4 | 24 h (`refresh_token_validity`) | Cookie `refresh-token` (`Path=/api/v1/auth/refresh`) or request body (iOS) |
| Session | — | 7 days (`session_validity`), hard cap | — |

Refresh flow (`refresh_token.py`):

- Refresh tokens are **single-use and rotated**: each refresh issues a new session token and a new refresh token and revokes the old pair.
- A refresh token is bound to one session token and one user. If the pair does not match, **both sessions are revoked**, which detects and contains token replay.
- New tokens can never outlive their parent session's hard expiry.
- Failed refresh attempts count toward IP rate limiting.

Email verification codes are random, expire after 30 minutes and are rate-limited per user.

---

## 7. Vault export, backups and signatures

### 7.1 Export format (version 1)

`GET /vault/export` returns:

```
vault_file = B64(JSON(V)) + "," + B64(Sign_sk(ASCII(B64(JSON(V)))))
```

where `V` is:

```json
{
  "version": 1,
  "date": "<UTC timestamp>",
  "derived_key_salt": "<B64>",
  "zke_key_enc": "<B64(c||tag)>,<B64(IV)>",
  "secrets": [ { "uuid": "...", "enc_secret": "<B64(c||tag)>,<B64(IV)>" } ],
  "secrets_sha256sum": "<hex SHA256(JSON(secrets, sort_keys))>"
}
```

The export is **self-contained**: with `P` alone, any client can derive `KEK` from `derived_key_salt`, unwrap `zke_key_enc` and decrypt `secrets`. No server is needed. This is what makes the rescue application (`rescue.zero-totp.com`, a static site on GitHub Pages) and self-hosted imports possible (goal G4).

### 7.2 Signature

- The API signs the Base64 JSON payload with its RSA private key (RSASSA-PKCS1-v1_5, SHA-256).
- Clients verify with WebCrypto, using either:
  - the public key embedded at build time (`environment.API_public_key`, used by the rescue app), or
  - the key fetched from `GET /vault/signature/public-key` (import flow on a given instance, so that self-hosted instances work). The API checks that the file holds a public key only before serving it.
- If verification fails, the user sees an "unsecure vault" warning and can still choose to continue.

**What the signature does and does not provide.** It shows that the file was produced by an API instance holding the private key and was not modified afterwards. It does **not** add confidentiality (the payload is already end-to-end encrypted), and it does not protect against a malicious server, which holds the signing key.

### 7.3 Google Drive backups

- Scopes requested: `drive.file` and `drive.appdata`. The application can only access files it created.
- The API uploads the exact signed export (§7.1) to a `Zero-TOTP Backup` folder. Google receives only end-to-end encrypted data.
- To detect stale backups, the API compares `secrets_sha256sum` of the latest backup with the hash of the current ciphertexts. No decryption is involved.
- Retention (minimum number of backups and maximum age) is configurable per user.
- The OAuth credentials needed for this are encrypted at rest with server-side encryption (§8).

---

## 8. Server-side encryption

Some secrets must be usable by the server itself, so they **cannot** be zero-knowledge. They are encrypted at rest to protect against database-only leaks.

```
SSE_key        = PBKDF2(SHA-512, config.server_side_encryption_key, salt = "4ATK7mA8aKgT6768", c = 2 000 000, L = 32)
(c, tag)       = AES-256-EAX-Enc(SSE_key, nonce = RAND(16), m)
stored         = { ciphertext: B64(c), nonce: B64(nonce), tag: B64(tag) }
```

| Data | Protection |
|---|---|
| Google OAuth credentials (access/refresh tokens, client id/secret) | AES-256-EAX with `SSE_key` |
| RSA signing private key | File on disk, mode `0600` |
| Flask session secret (OAuth `state`) | Configuration file |
| Health-check node identity | `HMAC-SHA256(node_name_hmac_secret, node_name)`, so a load-balanced node can be identified without revealing its name |

The salt is a fixed constant, so `SSE_key` depends only on the operator's configured secret. The 2 000 000 iterations add cost against brute-forcing a weak configuration secret. They give no protection if the configuration secret itself leaks.

---

## 9. Platform-specific key storage (iOS, in development)

> **Note:** the iOS application has not been released yet. This section describes the current implementation, which may change before release.

The iOS application wraps the same Angular code base with Capacitor and adds a native Keychain plugin (`mobile/ios/App/App/secureStorage.swift`).

| Item | Keychain accessibility | Access control |
|---|---|---|
| Session/refresh tokens | `kSecAttrAccessibleWhenUnlocked` | None (readable whenever the device is unlocked) |
| ZKE key (optional, "biometric unlock") | `kSecAttrAccessibleWhenPasscodeSetThisDeviceOnly` | `.userPresence` (Face ID / Touch ID, falling back to device passcode) |

Properties of the biometric unlock option:

- What is stored is the **raw ZKE key** (Base64), not the passphrase.
- The `ThisDeviceOnly` class keeps the item out of iCloud Keychain and device backups. It is deleted if the device passcode is removed.
- Every read requires user presence, enforced by the Secure Enclave–backed Keychain.
- Turning this option on means a device-level authentication factor can stand in for the passphrase on that device. This is a deliberate usability trade-off that the user opts into.

---

## 10. Security analysis

### 10.1 What the server knows

| Known to the server | Not known to the server |
|---|---|
| Email, username, account dates | Passphrase `P` |
| `bcrypt(H)`, `passphraseSalt`, `derivedKeySalt` | KEK, ZKE key |
| `zke_key_enc`, all `enc_secret` ciphertexts | TOTP secrets, names, issuers, URIs, tags, colors |
| Number of entries, ciphertext sizes, modification times | Which services the user protects with TOTP |
| `H` transiently, during login and sensitive operations | |
| Session metadata (IP, timestamps), preferences | |
| Google OAuth tokens (server-side encrypted) | |

### 10.2 Database breach (passive attacker)

An attacker with a full database dump has two ways to attack the passphrase:

1. **Through the KEK:** for each guess, run PBKDF2-SHA256 with 700 000 iterations, then one AES-GCM tag check against `zke_key_enc`.
2. **Through the verifier:** for each guess, compute one SHA-256 and then bcrypt (cost 12) against `bcrypt(H)`.

Both paths need a slow function per guess, so goal G2 holds for strong passphrases. The client requires at least 12 characters mixing upper case, digits and special characters. Unique per-user salts rule out precomputation and batch attacks across users.

### 10.3 Compromised or malicious server (active attacker)

A server that actively deviates from the protocol is outside the honest-but-curious model:

- It can serve modified JavaScript to web clients (see §12, T1).
- Like any storage provider, it can delete or withhold ciphertexts. Independent backups (local export, Google Drive) and the rescue application mitigate this availability risk.

Users who want to minimise trust in the operator can use the rescue application or a self-hosted instance, and the native iOS application once it is released.

### 10.4 Network attacker

All traffic runs over TLS. Session cookies are `HttpOnly`, `Secure` and `SameSite=Lax` and scoped by path. The passphrase, the KEK and the ZKE key never cross the network, so the vault stays end-to-end encrypted even with respect to the transport layer.

### 10.5 Ciphertext integrity

AES-GCM authenticates each entry. Any bit flip in a ciphertext or IV is detected, and the entry is shown as a decryption error. IVs are 96-bit random values per message under a key that is rotated with every passphrase change. With vault sizes far below 2³² messages per key, the IV-collision probability is negligible.

---

## 11. Post-quantum security

This section assesses Zero-TOTP against an adversary with a **cryptographically relevant quantum computer (CRQC)**, meaning a quantum computer large and reliable enough to run Shor's algorithm against real-world key sizes. No such machine exists today. The analysis still matters now because of **harvest-now, decrypt-later (HNDL)** attacks: an adversary can record ciphertexts and network traffic today and decrypt them once a CRQC exists. TOTP secrets are long-lived (they usually stay valid for years), which makes them a relevant HNDL target.

### 11.1 Quantum threat model

Two quantum algorithms are relevant:

| Algorithm | Affects | Effect |
|---|---|---|
| **Shor** | RSA, finite-field and elliptic-curve Diffie-Hellman, ECDSA, EdDSA | Polynomial-time key recovery. These primitives are **broken** whatever the key size. |
| **Grover** | Exhaustive key search, hash preimages, passphrase guessing | At most a quadratic speed-up: a search over `2^n` candidates needs about `2^(n/2)` sequential quantum evaluations. Grover does not parallelize well: splitting the search across `M` machines only reduces the running time by a factor of `√M`. |

As a result, symmetric ciphers with 256-bit keys and hash functions with 256-bit outputs keep about 128 bits of security against quantum key search and preimage attacks. NIST defines its highest post-quantum security category (5) relative to AES-256 key search.

The adversary is assumed to make only **classical queries** to honest parties and to use quantum computation offline. Attacks that require superposition queries to an encryption or MAC oracle (for example the period-finding attacks of Kaplan et al. on several MAC and AEAD modes) do not apply. Every Zero-TOTP encryption runs on classical hardware that the attacker does not control.

### 11.2 Primitive-by-primitive assessment

| Mechanism | Primitive | Best known quantum attack | Post-quantum status |
|---|---|---|---|
| Vault entry encryption | AES-256-GCM, random 256-bit ZKE key | Grover key search, ~2¹²⁸ | **Secure** |
| ZKE key wrapping | AES-256-GCM under the KEK | Bounded by passphrase strength (§11.3) | **Secure for strong passphrases** |
| KEK derivation | PBKDF2-HMAC-SHA256, 700 000 iterations | Grover-accelerated passphrase guessing (§11.3) | **Secure for strong passphrases** |
| Authentication verifier | `SHA256(UTF8(P) ‖ salt)` then bcrypt | Grover-accelerated passphrase guessing (§11.3) | **Secure for strong passphrases** at rest; see §11.4 for `H` in transit |
| Key, salt and IV generation | CSPRNG | None | **Secure** |
| Session / refresh tokens | UUIDv4, 122 random bits | Online guessing only. Each guess must go through the API, so Grover gives no speed-up. | **Secure** |
| Server-side encryption | PBKDF2-HMAC-SHA512 + AES-256-EAX | Grover key search, ~2¹²⁸; otherwise bounded by the strength of the operator's secret | **Secure** with a high-entropy configuration secret |
| Node identity | HMAC-SHA256 | Grover key search | **Secure** |
| Export checksum | SHA-256 | Grover preimage search, ~2¹²⁸. Quantum collision search is not expected to beat classical parallel collision search in practice. | **Secure** |
| Export signature | RSA-4096, RSASSA-PKCS1-v1_5 | Shor recovers the private key from the public key | **Broken**, affects integrity only (§11.5) |
| Transport | TLS, key exchange chosen by the deployment | Shor on classical (EC)DHE enables HNDL decryption | **Depends on the deployment** (§11.4) |
| iOS Keychain storage | Apple platform | — | Trusted platform component (§3.2), not assessed here |

The zero-knowledge layer, meaning everything stored in the database, in exports and on Google Drive, is built **only from symmetric primitives and hash functions**. No public-key cryptography protects vault confidentiality at rest, so stored vaults cannot be decrypted with Shor's algorithm, today or later.

### 11.3 Passphrase-derived keys

Vault confidentiality ultimately depends on the passphrase. For a passphrase with `e` bits of entropy, Grover reduces offline guessing to about `2^(e/2)` sequential evaluations of the full derivation function. Each evaluation must run as a reversible quantum circuit: 700 000 HMAC-SHA256 iterations on the KEK path, or SHA-256 followed by bcrypt on the verifier path. Evaluating these functions on a fault-tolerant quantum computer is expected to be much slower and more expensive than on classical GPUs or ASICs. For the foreseeable future, classical hardware therefore remains the dominant threat to passphrases (§12, T4).

Consequences:

- A passphrase that resists classical guessing with a comfortable margin also resists Grover-based guessing.
- The planned migration to **Argon2id** (§12, T4) also helps against quantum attackers. A memory-hard function is expected to be especially costly in a quantum circuit, because its working memory would have to be held in qubits or quantum-accessible memory.

### 11.4 Transport security and harvest-now, decrypt-later

TLS with a classical key exchange (for example X25519 or P-256 ECDHE) is exposed to HNDL: traffic recorded today can be decrypted once a CRQC can recover the session keys. A recorded login and unlock session contains:

- `passphrase_salt` (`GET /login/specs`) and `H` (`POST /login`, and again in sensitive operations),
- `derivedKeySalt`, `zke_key_enc` and every `enc_secret`.

The vault ciphertexts are still protected by AES-256 inside the TLS tunnel. The weak point is `H`:

1. **Faster offline guessing.** Testing a passphrase guess against `H = B64(SHA256(UTF8(P) ‖ passphraseSalt))` costs one SHA-256, instead of 700 000 PBKDF2 iterations (KEK path) or a bcrypt evaluation (verifier path). A recovered passphrase then unlocks the recorded vault. For that recording, this bypasses the slow-KDF protection behind goal G2, and only the passphrase's entropy remains.
2. **API impersonation.** `H` is password-equivalent for the API. If the passphrase has not changed since the recording, the attacker can log in and pass the passphrase check of sensitive operations. This does not reveal the vault key.

Any party that can see decrypted TLS traffic is already exposed to the same issue today (§12, T7). HNDL extends this exposure to any passive network observer in the future. The roadmap items for this exposure are listed in §12, T8.

OPAQUE as specified in RFC 9807 (§12, T7) relies on an elliptic-curve OPRF and AKE, so it is not post-quantum secure by itself. A recorded OPAQUE transcript would still give a quantum adversary an offline dictionary attack, although each guess would cost a full run of OPAQUE's key-stretching function.

### 11.5 Export signatures

The export signature (§7.2) uses RSA-4096, which Shor's algorithm breaks regardless of key size. An adversary with a CRQC could derive the private key from the public key served at `GET /vault/signature/public-key` or embedded in the rescue application, and then forge "valid" exports.

The impact is limited to backup provenance (goal G5):

- **Confidentiality is not affected.** A forged signature gives no access to encrypted content.
- **Forgery is limited.** Without the ZKE key, an attacker cannot create entries that decrypt under the user's passphrase. With a forged signature, they could only drop entries, roll entries back to older ciphertexts made under the same ZKE key, or substitute a whole vault that the user's passphrase cannot unlock.
- **No HNDL risk.** Past signatures reveal nothing when RSA is broken. Only signatures verified after a CRQC exists are at risk.
- As noted in §12, T2, this signature never protected against a malicious server, which holds the signing key.

### 11.6 Summary

| Asset | Exposure to a quantum adversary |
|---|---|
| Vault contents at rest (database, exports, Google Drive) | Grover-accelerated passphrase guessing only. Secure for strong passphrases. |
| Vault ciphertexts in transit | Protected by AES-256 even if TLS is broken. |
| `H` in transit | Exposed to HNDL if TLS uses a classical key exchange (T8). |
| Export signatures | Forgeable once a CRQC exists. Provenance only, no confidentiality impact (T9). |
| Session tokens, server-side encryption, HMAC | Grover only, with a margin of 128 bits or more. |

---

## 12. Design trade-offs and roadmap

This section lists inherent properties of the design and planned improvements. None of them affects the confidentiality of a vault protected by a strong passphrase.

| ID | Property | Consequence | Mitigation / roadmap |
|---|---|---|---|
| **T1** | The web client is delivered by the same server that stores the ciphertexts. | A malicious operator could serve modified JavaScript. This is inherent to every browser-based end-to-end encrypted application. | Existing mitigations: open source code, self-hosting and a static rescue app hosted on GitHub Pages. A native iOS app is in development. Possible additions: Subresource Integrity, reproducible builds with published hashes, and a strict Content Security Policy. |
| **T2** | The export signature is produced by the API. | It proves that a file comes from a Zero-TOTP instance and was not modified afterwards. It is not a user-held integrity proof (§7.2). | Treat an invalid signature as a strong warning. End-to-end authenticated exports are being considered. |
| **T3** | Exports and backups made before a passphrase change can still be decrypted with the **previous** passphrase. | If a previous passphrase was compromised, older backups still expose the vault as it was at that time. | Zero-TOTP offers to delete Google Drive backups during a passphrase change. Users should also delete old local exports. |
| **T4** | The passphrase KDF is PBKDF2-HMAC-SHA256, which is not memory-hard. | GPU and ASIC brute-force attacks are cheaper than against a memory-hard function. 700 000 iterations is above the OWASP recommendation for PBKDF2-HMAC-SHA256. | Roadmap: versioned KDF parameters in user records and exports, and migration to **Argon2id** (RFC 9106). |
| **T5** | Passphrases are encoded as UTF-8 without Unicode normalization. | A passphrase with non-ASCII characters typed in a different normalization form (NFC vs NFD) on another platform may be rejected. | Roadmap: normalize passphrases before derivation, with a migration path for existing users. |
| **T6** | Server-side encryption (§8) protects data the server must be able to use, such as Google OAuth tokens. | That data is protected against database-only leaks, not against a compromised application server. This is expected by design, and it does not involve vault contents. | Production deployments may keep the server-side encryption secret in a KMS or HSM. |
| **T7** | Authentication relies on a passphrase-derived verifier that the server checks with bcrypt (§6.2). | The server never receives the passphrase or any encryption key, but it does receive a value derived from the passphrase at login. | Roadmap: migrate authentication to **OPAQUE** (RFC 9807), an augmented PAKE in which the server never receives any passphrase-derived value, even during login. Vault key derivation stays separate. OPAQUE is not post-quantum secure by itself (§11.4). |
| **T8** | TLS key exchange is quantum-vulnerable unless the deployment negotiates a hybrid post-quantum group, and `H` crosses the network at login. | A session recorded today could be decrypted once a CRQC exists. That would expose `H` and allow fast offline passphrase guessing and API login (§11.4). Vault ciphertexts stay protected by AES-256. | Roadmap: hybrid post-quantum key exchange (ML-KEM, FIPS 203). |
| **T9** | Export signatures use RSA-4096. | A CRQC could forge export signatures. Only provenance (G5) is affected, not confidentiality (§11.5). | Roadmap: post-quantum export signatures (ML-DSA, FIPS 204). |

Security researchers are welcome to report findings through the process described in [`SECURITY.md`](https://github.com/SeaweedbrainCY/zero-totp/blob/main/SECURITY.md).

---

## 13. Parameter summary

| Parameter | Value | Location |
|---|---|---|
| KEK derivation | PBKDF2-HMAC-SHA256, 700 000 iterations | `frontend/src/shared/Crypto/crypto.ts` |
| KEK / ZKE key size | 256 bits | `crypto.ts` |
| Salt size (`derivedKeySalt`, `passphraseSalt`) | 128 bits | `crypto.ts` |
| AES-GCM IV / tag | 96 bits / 128 bits | `crypto.ts` |
| Auth pre-hash | `SHA256(UTF8(P) ‖ salt)` | `crypto.ts` |
| Verifier hash | bcrypt, default cost 12 | `api/CryptoClasses/hash_func.py` |
| Export signature | RSASSA-PKCS1-v1_5 + SHA-256, RSA-4096 (auto-generated) | `api/CryptoClasses/sign_func.py`, `serverRSAKeys.py` |
| SSE key derivation | PBKDF2-HMAC-SHA512, 2 000 000 iterations | `api/environment.py` |
| SSE cipher | AES-256-EAX, 128-bit nonce and tag | `api/CryptoClasses/encryption.py` |
| Session token lifetime | 600 s (configurable) | `api/environment.py` |
| Refresh token lifetime | 86 400 s (configurable) | `api/environment.py` |
| Session hard lifetime | 604 800 s (configurable) | `api/environment.py` |
| Login rate limit | 10 failures / IP, 15 min window (configurable) | `api/environment.py`, `rate_limiting_repo.py` |
| Auto-lock | 10 min default (user-configurable) | Preferences |
| Passphrase policy | ≥ 12 chars, upper case, digit, special character | `signup.component.ts` |

---

## 14. Source code map

| Component | Path |
|---|---|
| Client cryptography (KDF, AES-GCM, hashing, signature verification) | `frontend/src/shared/Crypto/crypto.ts` |
| Registration | `frontend/src/apps/zero-totp/signup/signup.component.ts` |
| Login and vault unlock | `frontend/src/apps/zero-totp/login/login.component.ts`, `frontend/src/shared/Services/User/user.service.ts` |
| Vault decryption | `frontend/src/shared/Services/VaultService/vault.service.ts` |
| Entry schema and validation | `frontend/src/shared/models/totp-entry.ts` |
| Passphrase change / key rotation | `frontend/src/apps/zero-totp/account/account.component.ts`, `api/endpoints_controllers/user.py` |
| Export parsing and signature verification | `frontend/src/shared/Services/upload-vault/LocalVaultv1Service.service.ts` |
| Rescue application | `frontend/src/apps/rescue/` |
| iOS Keychain storage | `mobile/ios/App/App/secureStorage.swift`, `frontend/src/apps/zero-totp/services/Capacitor/ProtectedKeychainStorage/` |
| Server crypto classes | `api/CryptoClasses/` |
| Signup, login, export, Google Drive, token refresh | `api/controllers.py` |
| Google Drive integration | `api/Oauth/` |

---

## 15. References

- RFC 6238 — *TOTP: Time-Based One-Time Password Algorithm*
- RFC 8018 — *PKCS #5: Password-Based Cryptography Specification v2.1* (PBKDF2)
- NIST SP 800-38D — *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM)*
- NIST SP 800-132 — *Recommendation for Password-Based Key Derivation*
- RFC 8017 — *PKCS #1: RSA Cryptography Specifications v2.2*
- Bellare, Rogaway, Wagner — *The EAX Mode of Operation* (2004)
- Provos, Mazières — *A Future-Adaptable Password Scheme* (bcrypt, 1999)
- RFC 9106 — *Argon2 Memory-Hard Function for Password Hashing*
- RFC 9807 — *The OPAQUE Augmented PAKE Protocol*
- P. W. Shor — *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer* (1994, SIAM J. Comput. 1997)
- L. K. Grover — *A Fast Quantum Mechanical Algorithm for Database Search* (1996)
- C. Zalka — *Grover's Quantum Searching Algorithm is Optimal* (1999)
- Kaplan, Leurent, Leverrier, Naya-Plasencia — *Breaking Symmetric Cryptosystems Using Quantum Period Finding* (CRYPTO 2016)
- NIST FIPS 203 — *Module-Lattice-Based Key-Encapsulation Mechanism Standard* (ML-KEM)
- NIST FIPS 204 — *Module-Lattice-Based Digital Signature Standard* (ML-DSA)
- OWASP — *Password Storage Cheat Sheet*
- W3C — *Web Cryptography API*
- Apple — *Keychain Services* and *LocalAuthentication* documentation
