# ECCP v7.1 — Canonical Architecture Specification

**EpoCanvas Communication Protocol — Complete System Reference**

| Field              | Value                                                         |
|--------------------|---------------------------------------------------------------|
| Version            | v7.1 — Canonical Edition                                      |
| Status             | **AUTHORITATIVE** — supersedes all prior versions             |
| Date               | 2026-06-30                                                    |
| Base Version       | v7.0 Canonical Edition (2026-06-16)                           |
| Supersedes         | V4 / V5 / V6 / V7.0 and all intermediate supplements         |
| Authority          | Highest constraint document. Conflicts resolved in favor of this file. |
| Language           | English (normative spec text). Inline Chinese clauses appended after `[V7.1-FIX]`/`[V7.1-NEW]` tags are non-normative review annotations from the v7.1 hardening process; candidates for translation or removal in the next documentation pass. |

---

## ◈ DOCUMENT NOTICE

This document is **fully self-contained**. No prior document is required to understand the ECCP v7.1 architecture. All concepts, protocols, algorithms, and acceptance criteria are defined herein from first principles. V7.1 iterates on v7.0; sections unchanged from v7.0 are marked `[INHERITED]`.

**Diagram notation**: ASCII diagrams precede each section. Text following each diagram provides the binding specification.

**Modification markers** (relative to v7.0):
- `[V7.1-NEW]` — introduced for the first time in v7.1
- `[V7.1-CHANGE]` — modified from v7.0; rationale documented inline
- `[V7.1-FIX]` — corrects an ambiguity, inconsistency, or gap identified in v7.0
- `[INHERITED]` — unchanged from v7.0; carried forward as-is

Historical markers `[V7-NEW]`, `[V7-CHANGE]`, `[V7-FIX]` from v7.0 (documenting changes from V4–V6) are preserved inline where they appear. These markers are historical context only; the `[INHERITED]` marker applies unless a v7.1 marker is also present.

**Canonical terminology enforcement** — This document uses ONLY the following identifiers. All alternative naming conventions from upstream or prior projects are deprecated and prohibited across all codebases, comments, UI text, logs, and documentation:
- Protocol layer: `EpoCanvas` (or specific: Public Room, Sovereign Room)
- Client application / SDK: `Exine`
- Server runtime engine: `Syncelium`

---

## § 0 — Glossary of Canonical Terms

> Read this section first. All subsequent sections use only these terms.

| Term | Full Form | Definition | Status |
|------|-----------|------------|--------|
| **ECCP** | EpoCanvas Communication Protocol | The full protocol stack defined in this document | [INHERITED] |
| **EpoCanvas** | — | The protocol ecosystem and trust alliance root authority | [INHERITED] |
| **Syncelium** | — | The server-side runtime engine | [INHERITED] |
| **Exine** | — | The client application and client-side SDK | [INHERITED] |
| **ECAS** | EpoCanvas Auth Service | Authentication and authorization service, part of Syncelium | [INHERITED] |
| **ChronoSpect** | — | The governance, observability, and admin control plane embedded in Syncelium | [INHERITED] |
| **Primer** | — | The room administration and AI moderation bot (`!primer`) | [INHERITED] |
| **EpoCryptoMachine** | ECM | The client-side Wasm cryptographic execution engine running in a Web Worker pool inside Exine | [INHERITED] |
| **Recovery Key (RK)** | — | The user's root identity credential — a randomly generated Ed25519 key pair (256-bit private key). Represents the user's identity independent of any server | [INHERITED] |
| **DID** | Decentralized Identifier | The user's Recovery Key public key (`RK.public`), usable as a cross-server identity anchor | [INHERITED] |
| **Local KEK** | Key Encryption Key | AES-256 key derived from Recovery Key; wraps all local Implicit Keys | [INHERITED] |
| **BEK** | Backup Encryption Key | AES-256-GCM key derived from Recovery Key; encrypts `.epbak` backup files | [INHERITED] |
| **IK_conv** | Implicit Conversation Key | Per-conversation symmetric key, auto-managed by Exine | [INHERITED] |
| **SEK_conv** | Search Escrow Key | Optional server-held derivative of IK_conv enabling server-assisted search without exposing plaintext | [INHERITED] |
| **TOTP** | Time-based One-Time Password | RFC 6238 second-factor authentication code (30-second rolling, HMAC-SHA256, 6-digit) | [INHERITED] |
| **CRL** | Certificate Revocation List | Daily-polled list of revoked Trust Certificates, signed by the trust root authority key | [INHERITED] |
| **OC** | Official Certificate | Trust certificate for EpoCanvas-operated Syncelium instances | [INHERITED] |
| **DTC** | Delegated Trust Certificate | Trust certificate for authorized partner/community Syncelium instances | [INHERITED] |
| **AC** | Affiliate Certificate | Purchased trust certificate for third-party Syncelium operators (max 1 year) | [INHERITED] |
| **Migration Tombstone** | — | A signed declaration (Ed25519) broadcasting a user's server migration to contacts | [INHERITED] |
| **Public Room** | — | A room/group with a public ID. Syncelium builds a DAG state tree. Default: symmetric encryption or plaintext. Admins may force asymmetric E2EE (performance penalty accepted) | [INHERITED] |
| **Sovereign Room** | — | A private room/direct chat with no public ID. Zero-knowledge blind routing via Linear Silo. Mandatory asymmetric Double Ratchet E2EE | [INHERITED] |
| **Linear Silo** | — | The blind routing store for Sovereign Rooms. Syncelium cannot index or read content; it routes opaque ciphertext blobs | [INHERITED] |
| **Read-Only Exile** | — | Compliance enforcement state: a user who refuses mandated Escrow Key submission can receive messages and contact Primer, but cannot send new messages | [INHERITED] |
| **Dual-Trust** | — | The core design philosophy: public spaces trade privacy for performance; sovereign spaces guarantee zero-knowledge content routing | [V7.1-CHANGE: "absolute privacy" → "zero-knowledge content routing"] |
| **X3DH** | Extended Triple Diffie–Hellman | Signal Protocol initial key exchange for Sovereign Room session establishment | [INHERITED] |
| **Double Ratchet** | — | Signal Protocol message-level key derivation ensuring forward secrecy and break-in recovery | [INHERITED] |
| **`.epbak`** | EpoCanvas Backup File | Encrypted backup file format (AES-256-GCM + GZIP) | [INHERITED] |
| **`.epork`** | EpoCanvas Recovery Key | Encrypted export format for the Recovery Key private key | [INHERITED] |
| **EpoSync** | — | SSE (Server-Sent Events) adapter replacing long-polling for real-time message delivery | [INHERITED] |
| **SRI** | Subresource Integrity | Browser/runtime mechanism for verifying Wasm binary hash before execution | [INHERITED] |
| **Exine-JDK** | — | Syncelium server-side base library providing Trust Certificate validation, ECAS integration, and federation security | [INHERITED] |
| **governance_profile** | — | ChronoSpect audit chain execution mode. One of three orthogonal configuration axes (§12.4). Values: `zero_audit` / `lightweight_batch` / `full_compliance` | [V7.1-NEW] |
| **zero_audit** _(clarification)_ | — | `governance_profile` 取值之一。『zero』特指逐消息/逐请求级别的审计写入开销为零；§12.4.1 所列 5 类高风险管理事件（GOVERNANCE_PROFILE_CHANGE / ADMIN_FORCE_E2EE / DEVICE_REVOCATION / ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT / ADMIN_TCR_CIRCUITBREAKER_OVERRIDE）的最小取证记录是已知且文档化的例外，不计入此处的『zero』承诺，详见 AC-GP-03。 | [V7.1-FIX] |
| **security_posture** | — | Protocol behavior hardening level controlling Chaff pushes, key rotation density, and blind-routing DoS thresholds. Values: `standard` / `elevated` | [V7.1-NEW] |
| **hardware_profile** | — | Resource budget and degradation tier controlling Wasm Worker count, backup scheduling, and temperature-aware throttling. Values: `constrained` / `standard` / `performance` | [V7.1-NEW] |
| **custom_trust_roots.json** | — | Client-side configuration file enabling Exine to verify Trust Certificates against community-operated root authorities instead of (or in addition to) the EpoCanvas root key (§3.5) | [V7.1-NEW] |
| **token_version** | — | Monotonic integer in the ECAS user account record; embedded in Access Tokens at issuance. Incremented on password change, credential rotation, or global logout. Mismatched versions cause immediate token rejection (§4.3) | [V7.1-NEW] |
| **SRH** | Standard Reference Hardware | The reference hardware baseline against which §18 SLA targets are defined: 4-core ≥2.0 GHz (x86_64 or ARM64), ≥4 GB RAM, SSD storage, ≥100 Mbps LAN. Status: 待实测验证 | [V7.1-NEW] |
| **Trusted Contact** | TC | A user-designated Exine identity (existing DID / Recovery Key public key) who can co-vouch for an account recovery request. Configured opt-in by the account owner while their account is in a healthy, authenticated state | `[V7.1-NEW]` |
| **Trusted Contact Recovery (TCR)** | — | An optional, opt-in Layer 2 recovery aid: M-of-N designated Trusted Contacts vouch for a recovery request, subject to a mandatory cooling-off window and owner-veto channel, after which a NEW Recovery Key is issued for the account. Does NOT reconstruct the lost Recovery Key; distinct from the Shamir-based approach in OI-01 | `[V7.1-NEW]` |
| **Recovery Vouch** | — | A Trusted Contact's Ed25519-signed assertion (using their own existing Recovery Key) approving a specific pending TCR request, scoped to a single request ID and expiring with that request | `[V7.1-NEW]` |
| **exine_variant** | — | Client/config profile axis distinguishing which recovery-adjacent features a build exposes. Values: `standard` / `hardened` / `universal` (§4.7) | `[V7.1-NEW]` |
| **contact_established** | — | A durable, tamper-resistant timestamp marking when two Exine accounts became mutual contacts, used to gate the §4.7 TCR 15-day waiting period. Derived from the dual-signed Contact Establishment Record (§4.7) | `[V7.1-NEW]` |
| **2nd-Tier Password** | — | A credential separate from the account login password, required to designate or accept a Trusted Contact relationship (§4.7). Has no reset flow, only a ≥30-day cancellation cooling-off | `[V7.1-NEW]` |
| **Vouching Cooldown** | — | A period (30/90/180 days, server-configured) during which an account that just completed a TCR recovery is ineligible to vouch for any other account's TCR request (§4.7) | `[V7.1-NEW]` |

---

## § 1 — Core Design Philosophy

### 1.1 Dual-Trust Architecture

ECCP v7.1 rejects binary zero-trust absolutism. The system operates two fundamentally different trust regimes side-by-side:

```
┌─────────────────────────────────────────────────────────────────────┐
│  DUAL-TRUST DESIGN PRINCIPLE                                        │
│                                                                     │
│  Public Layer           │  Sovereign Layer                          │
│  ─────────────────────  │  ─────────────────────────────────────── │
│  Identity: Public ID    │  Identity: No public ID (invite-only)    │
│  Routing:  DAG state    │  Routing:  Linear Silo (blind)           │
│  Encrypt:  Symmetric    │  Encrypt:  Mandatory X3DH + Dbl Ratchet  │
│            or plaintext │                                           │
│  Admin:    Full access  │  Syncelium: Cannot read content           │
│  Goal:     Performance  │  Goal:     Zero-knowledge content         │
│                         │            routing (see §17.2)            │
└─────────────────────────────────────────────────────────────────────┘
```

`[V7.1-FIX]` **Sovereign Layer goal clarification**: The Sovereign Layer guarantees that Syncelium cannot read, index, or infer message content — this is a verifiable architectural property of Linear Silo blind routing. This does NOT constitute a guarantee against all metadata analysis vectors. Push notification channel metadata (§26), connection timing patterns, and device wakeup frequency remain observable by network intermediaries and platform vendors (Apple APNs, Google FCM). These residual exposure surfaces are documented in §17.2 and addressed — with honest trade-off disclosures — in §26. Prior versions described this goal as "absolute privacy"; v7.1 narrows the claim to what the architecture can verifiably deliver.

### 1.2 Five Governing Principles `[V7.1-CHANGE: expanded from three to five]`

**Principle 1 — Identity ≠ Account** `[INHERITED]`

A user's cryptographic identity is their Recovery Key (`RK`), not their account on any Syncelium instance. An account is merely a "name tag" on a specific server. Changing servers does not change who you are.

```
V7 world:   You = RK.private         (accounts are interchangeable labels)
```

**Principle 2 — Layer Isolation** `[INHERITED]`

Four independent trust questions are answered by four independent mechanisms. No layer is permitted to depend on a higher layer. Lower layers may assist higher layers (one-way aid only).

```
Layer 0: "Is this Syncelium instance trustworthy?"       → Trust Certificate (JWT)
Layer 1: "Is this login attempt by the account owner?"   → TOTP (RFC 6238)
Layer 2: "Is this person the rightful owner of the data?"→ Recovery Key (Ed25519)
Layer 3: "Can Exine access this external storage?"       → WebDAV / OAuth2
```

**Principle 3 — Data Sovereignty** `[INHERITED]`

User data is lost **only** in the intersection of: (a) Recovery Key permanently forgotten, AND (b) all backup ciphertext physically destroyed. Every other failure mode is recoverable.

```
Server shutdown    → Data is in your encrypted backup
Account suspended  → Local data unaffected
Server migration   → Migration Tombstone preserves social graph
Device loss        → Recovery Key (24-word mnemonic) restores everything
```

**Principle 4 — Honest Boundary Declaration** `[V7.1-NEW]`

ECCP provides the strongest available privacy protection within the constraints of physical reality, deployed infrastructure, and platform dependencies. The architecture is designed to clearly communicate what it can and cannot protect against.

```
Enforceable rules derived from this principle:

1. SCOPE PRECISION: Security guarantees in this document are stated as precisely
   scoped, falsifiable assertions with explicit coverage boundaries. Terms such
   as "absolute", "unbreakable", "untraceable", or "zero leakage" are prohibited
   when modifying entire layers or the system as a whole. They may ONLY modify
   specific, verifiable technical properties (e.g., "Syncelium has zero knowledge
   of Sovereign Room content" — verifiable by Linear Silo architecture).

2. RESIDUAL DISCLOSURE: Every security claim in §1–§17 must have a corresponding
   entry in the §17 Threat Model identifying its residual exposure surfaces.
   A claim without a matching threat model entry is considered under-specified.

3. NO SILENT DEGRADATION: When the system falls back to a reduced security
   posture (e.g., stale CRL cache, offline Double Ratchet gap), the user
   interface must communicate the degradation honestly and offer an actionable
   path. Silently operating at reduced security without user awareness is
   prohibited.
```

> Design intent: This principle is informed by the observation that the greatest threat to a privacy system's credibility is not a cryptographic weakness, but an overstated guarantee that users rely on and then discover was imprecise. Honesty about boundaries builds more durable trust than maximalist claims.

**Principle 5 — Operational Sovereignty** `[V7.1-NEW]`

Self-hosted node operators have autonomous control over audit intensity, security posture, and hardware resource budgets. The three orthogonal configuration axes defined in §12.4 (`governance_profile`, `security_posture`, `hardware_profile`) are the concrete implementation of this principle.

```
Enforceable rules derived from this principle:

1. NO FORCED OVERHEAD: A home NAS operator running a single-user Syncelium
   instance must not be compelled to bear enterprise-grade audit chain write
   amplification. Configuration axes allow operators to trade compliance
   depth for hardware efficiency — without weakening core encryption (§12.4
   Cryptographic Floor Guarantee).

2. FORK FREEDOM: Open-source distributions of Exine may configure custom
   trust root authorities without requiring upstream approval (§3.5).

3. AXIS INDEPENDENCE: The three configuration axes and the Trust Certificate
   tier (OC/DTC/AC/Custom/None) are orthogonal. An OC server may run
   zero_audit; a community server with no certificate may run full_compliance.
   No coupling between operational configuration and identity trust level
   is permitted.
```

---

## § 2 — System Architecture Overview `[V7.1-CHANGE]`

### 2.1 Top-Level Architecture Diagram `[V7.1-CHANGE]`

```
╔════════════════════════════════════════════════════════════════════════════════╗
║                    ECCP v7.1 — Full System Architecture                        ║
╚════════════════════════════════════════════════════════════════════════════════╝

                    ┌──────────────────────────────────┐
                    │      EpoCanvas Trust Alliance      │
                    │         epocanvas.com              │
                    │   Root Ed25519 Key Pair            │
                    │   (Private key: air-gapped offline)│
                    └─────────────┬────────────────────┘
                                  │ Issues Trust Certificate JWTs (offline signed)
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                     ▼
       ┌──────────┐       ┌──────────────┐      ┌────────────┐
       │  OC       │       │  DTC          │      │  AC        │
       │ (Official)│       │ (Delegated)   │      │ (Affiliate)│
       └──────────┘       └──────────────┘      └────────────┘
             │                    │                     │
             └──────────────────────────────────────────┘
                              Each Syncelium instance stores
                           its Trust Certificate JWT locally
                                          │
                    ┌─────────────────────▼──────────────────────┐
                    │              Syncelium                       │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  ECAS (Auth Service)                 │   │
                    │  │   • Password (Argon2id) + TOTP       │   │
                    │  │   • Device registration & revocation  │   │
                    │  │   • Trust Cert JWT endpoint           │   │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  EpoSync Adapter (SSE)               │   │
                    │  │   • Wraps long-poll with SSE stream   │   │
                    │  │   • Real-time event push to Exine     │   │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Public Room DAG Store               │   │
                    │  │   • Syncelium builds state tree       │   │
                    │  │   • Symmetric-encrypted or plaintext  │   │
                    │  │   • Admin: force E2EE / history hide  │   │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Sovereign Linear Silo               │   │
                    │  │   • Blind routing (zero-knowledge)    │   │
                    │  │   • No content indexing               │   │
                    │  │   • Routes opaque ciphertext blobs    │   │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  ChronoSpect (Governance)            │   │
                    │  │   • Read-Only Exile enforcement       │   │
                    │  │   • Tamper-evident audit chain        │   │
                    │  │   • Federated search proxy            │   │
                    │  └─────────────────────────────────────┘   │
                    └──────────────────┬─────────────────────────┘
                                       │ TLS 1.3
                    ┌──────────────────▼─────────────────────────┐
                    │              Exine (Client)                  │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Layer 0: Trust Certificate UI       │   │
                    │  │   • Offline JWT verification          │   │
                    │  │   • CRL cache (24h poll, graduated TTL — §3.4)   │
                    │  │   • OC/DTC/AC/Custom Root/Warning badge         │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Layer 1: TOTP (Account Access)      │   │
                    │  │   • RFC 6238, HMAC-SHA256, 30s, 6-digit│  │
                    │  │   • TOTP Secret: encrypted by Local KEK│  │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Layer 2: Recovery Key (Data Owner)  │   │
                    │  │   • Ed25519 key pair (256-bit)       │   │
                    │  │   • User's DID (RK.public)           │   │
                    │  │   • 24-word BIP39-compatible mnemonic│   │
                    │  │   • EpoCryptoMachine V3 (Wasm Pool)  │   │
                    │  │     ┌─────────────────────────────┐  │   │
                    │  │     │  Worker-0: P0 (realtime)    │  │   │
                    │  │     │  Worker-1: P0 overflow + P1 │  │   │
                    │  │     │  Worker-2: P1 overflow + P2 │  │   │
                    │  │     └─────────────────────────────┘  │   │
                    │  └─────────────────────────────────────┘   │
                    │  ┌─────────────────────────────────────┐   │
                    │  │  Layer 3: Data Storage Rights        │   │
                    │  │   • WebDAV (NAS / NextCloud)         │   │
                    │  │   • Google Drive / OneDrive (OAuth2) │   │
                    │  │   • Backup encrypted with BEK        │   │
                    │  └─────────────────────────────────────┘   │
                    └─────────────────────────────────────────────┘
```

### 2.2 Message Flow Diagrams `[INHERITED]`

#### 2.2.1 Sovereign Room (Zero-Knowledge Path)

```
Sender Exine                Syncelium              Recipient Exine
    │                       (Linear Silo)                │
    │                                                     │
    │  [Plaintext message]                                │
    │        │                                            │
    │  EpoCryptoMachine                                   │
    │  Double Ratchet encrypt                             │
    │        │                                            │
    │        ▼                                            │
    │  [Ciphertext blob]                                  │
    │                                                     │
    ├──── POST /_epocanvas/sovereign/send ──────────────→ │
    │         {opaque ciphertext blob}                    │
    │                                                     │
    │              Syncelium routes blind               │
    │              (cannot read content)                │
    │                                                     │
    │                              ←── SSE push event ───┤
    │                                  {ciphertext blob} │
    │                                                     │
    │                                   EpoCryptoMachine  │
    │                                   Double Ratchet decrypt
    │                                                     │
    │                              [Plaintext displayed]  │

Key property: Syncelium sees only opaque bytes. Zero-knowledge routing.
```

#### 2.2.2 Public Room (DAG Path)

```
Sender Exine                Syncelium (DAG Store)    Recipient Exine
    │                                                     │
    │  [Plaintext or symmetric-encrypted message]         │
    ├──── POST /_epocanvas/public/send ─────────────────→ │
    │                                                     │
    │              Syncelium appends to DAG               │
    │              (sees content if not E2EE)             │
    │                                                     │
    │                              ←── SSE push event ───┤
    │                                  (plaintext or sym) │

Admin override: ChronoSpect can force asymmetric E2EE on any Public Room.
Performance penalty: accepted by admin with explicit consent.
New member view: pre-join messages appear as "encrypted bubble" (no key)
                or fully hidden (History Invisible mode).
```

### 2.3 UI Latency Decoupling Model `[V7.1-NEW]`

Exine client UI MUST decouple user-perceived responsiveness from network/crypto latency. All user-initiated actions produce immediate visual feedback; underlying cryptographic and network operations proceed asynchronously in background threads.

```
┌──────────────────┬───────────────────────────────┬──────────────────────────────────┐
│  User Action     │  Immediate UI Response         │  Background Operation            │
├──────────────────┼───────────────────────────────┼──────────────────────────────────┤
│  Send message    │  Message appears in chat with  │  EpoCryptoMachine encrypts →     │
│                  │  "sending" indicator (spinner   │  POST to Syncelium → on ACK,     │
│                  │  or clock icon). Scrolls into   │  indicator changes to "sent" ✓   │
│                  │  view immediately.              │                                  │
├──────────────────┼───────────────────────────────┼──────────────────────────────────┤
│  Scroll history  │  Skeleton placeholder rows     │  P1 Worker batch-decrypts        │
│                  │  appear instantly at scroll     │  ciphertext → replaces skeletons │
│                  │  boundary. No blank screen.     │  with plaintext as available.    │
├──────────────────┼───────────────────────────────┼──────────────────────────────────┤
│  Open app        │  Cached conversation list and  │  EpoSync SSE reconnect →         │
│                  │  last-known message previews    │  incremental sync → decrypt new  │
│                  │  render from local store.       │  messages → update UI in-place.  │
├──────────────────┼───────────────────────────────┼──────────────────────────────────┤
│  Key rotation    │  No visible interruption.       │  P2 Worker derives new key →     │
│                  │  Messages continue to send      │  broadcasts rotation event →     │
│                  │  and receive seamlessly.        │  old key retained during 60s     │
│                  │                                 │  transition window (§6.1).       │
└──────────────────┴───────────────────────────────┴──────────────────────────────────┘
```

**Design rule**: No cryptographic or network operation may block the UI thread. All EpoCryptoMachine tasks execute in Web Worker pool threads (§7.1). All network I/O uses async fetch / SSE. The main thread is reserved exclusively for rendering, input handling, and task dispatch.

**Failure indication rule**: If a background operation fails (e.g., message encryption error, network timeout, key rotation failure), the UI MUST update the optimistic element to show a failure state — per Principle 4 (Honest Boundary Declaration). Examples:
- Send failure: "sending" indicator → red "⚠️ Failed to send — tap to retry"
- Decrypt failure: skeleton → "🔒 This message could not be decrypted"
- Sync failure: stale preview badge → "⚠️ Sync interrupted — reconnecting..."

No optimistic UI element may remain in its optimistic state indefinitely. Maximum optimistic display duration: 30 seconds, after which the element MUST transition to a failure or timeout state.

---

## § 3 — Trust Alliance Certificate System

### 3.1 Three-Tier Certificate Hierarchy `[INHERITED]`

```
╔════════════════════════════════════════════════════════════════╗
║           EpoCanvas Trust Alliance — Certificate Hierarchy      ║
╚════════════════════════════════════════════════════════════════╝

┌────────────────────────────────────────────────────────────────┐
│  ROOT TRUST AUTHORITY                                           │
│  epocanvas.com                                                  │
│  Root Ed25519 private key: air-gapped, never networked         │
│  Root Ed25519 public key:  hard-coded in Exine client binary   │
│  (Overridable via custom_trust_roots.json — see §3.5)          │
└────────────────────────────┬───────────────────────────────────┘
                             │ Issues signed JWT certificates
              ┌──────────────┼─────────────────┐
              ▼              ▼                  ▼
┌─────────────────┐ ┌──────────────────┐ ┌──────────────────────┐
│  OC             │ │  DTC             │ │  AC                  │
│  Official Cert  │ │  Delegated Trust │ │  Affiliate Cert      │
│                 │ │  Certificate     │ │                      │
│  Target:        │ │  Target:         │ │  Target:             │
│  EpoCanvas-     │ │  Authorized      │ │  Any applicant       │
│  operated       │ │  partner /       │ │                      │
│  Syncelium      │ │  community       │ │  Acquisition:        │
│                 │ │  instances       │ │  Paid purchase       │
│  Quantity: few  │ │                  │ │                      │
│                 │ │  Form: single    │ │  Binding:            │
│  Validity:      │ │  server or       │ │  Specific domain     │
│  Permanent      │ │  sub-list URL    │ │  or IP allowlist     │
│  (revocable)    │ │                  │ │                      │
│                 │ │  Validity:       │ │  Validity:           │
│  UI badge:      │ │  Permanent       │ │  Max 1 year          │
│  ✅ Official    │ │  (revocable)     │ │  Non-renewal: auto-  │
│                 │ │                  │ │  expire              │
│                 │ │  UI badge:       │ │                      │
│                 │ │  🔵 Authorized   │ │  UI badge:           │
│                 │ │                  │ │  🔘 Affiliate        │
└─────────────────┘ └──────────────────┘ └──────────────────────┘

No Certificate:
  → Exine displays ⚠️ warning dialog:
    "This server is self-hosted using open-source software
     and has no affiliation with EpoCanvas.
     Connection to this server is entirely at your own risk.
     Continue?"
  → User may accept and connect (not blocked).
  → Connection is NEVER blocked, only informed consent is required.
```

### 3.2 Trust Certificate JWT Structure `[INHERITED]`

```json
{
  "header": {
    "alg": "EdDSA",
    "kid": "epocanvas-root-v1",
    "typ": "JWT"
  },
  "payload": {
    "iss": "https://epocanvas.com",
    "sub": "trust-certificate",
    "iat": 1700000000,
    "exp": 1731536000,
    "jti": "cert-uuid-v4-globally-unique",

    "cert_type": "AC",
    "cert_id":   "AC-2024-001234",

    "server": {
      "domain":        "chat.example.com",
      "ip_allowlist":  ["1.2.3.4"],
      "operator_name": "Example Corp",
      "country":       "MY"
    },

    "tier": {
      "type":          "affiliate",
      "purchased_at":  "2024-01-01T00:00:00Z",
      "valid_until":   "2025-01-01T00:00:00Z"
    },

    "capabilities": [
      "eposync",
      "federation_search",
      "chronospec_governance"
    ],

    "crl_endpoint":             "https://epocanvas.com/trust/crl/v1.json",
    "crl_check_interval_hours": 24
  },
  "signature": "EdDSA_signature_by_EpoCanvas_Root_Private_Key"
}
```

**Field notes**:
- `cert_type`: `OC` | `DTC` | `AC`
- `cert_id`: globally unique; used as the CRL revocation reference
- `ip_allowlist`: AC certificates are IP-bound to prevent certificate reuse on unauthorized servers
- `crl_endpoint`: where Exine polls for revocations. Overridden when `custom_trust_roots.json` is active (§3.5)

### 3.3 Offline Verification Flow (Exine Client) `[INHERITED]`

```
Exine client                          Syncelium ECAS
     │                                      │
     │─── GET /ecas/v1/trust_certificate ──→│
     │←── Trust Certificate JWT ────────────│
     │                                      │
     │  [Offline verification, no network call to epocanvas.com]
     │
     │  Step 1: Verify JWT signature
     │          using hard-coded EpoCanvas Root public key
     │          OR custom root key from custom_trust_roots.json (§3.5)
     │
     │  Step 2: Verify expiry (exp field)
     │          For AC: also verify valid_until
     │
     │  Step 3: Verify domain field matches
     │          the server Exine is currently connected to
     │
     │  Step 4: Verify cert_id NOT present in
     │          local CRL cache
     │
     │  Result → Display badge:
     │    OC  → ✅ Green  "Official Server"
     │    DTC → 🔵 Blue   "Authorized Server"
     │    AC  → 🔘 Gray   "Affiliate Server — expires in N days"
     │    Custom Root verified → 🔷 Purple  "Verified by [root_name]"  [V7.1-NEW]
     │    AC expired    → ⚠️ Yellow "Certificate Expired" (dialog)
     │    Revoked       → 🔴 Red    "Certificate Revoked" (dialog)
     │    No cert/null  → ⚠️ Gray   "Community Server" (dialog)
     │    Domain mismatch → 🚫 Red  "Certificate Mismatch" (hard warn)

Key privacy property: epocanvas.com never learns which server the user
connected to, or when. All verification is purely local.
When custom_trust_roots.json is active in exclusive mode (§3.5),
no traffic is sent to epocanvas.com at all.
```

### 3.4 Certificate Revocation List (CRL) `[V7.1-FIX: graduated cache TTL]`

```
CRL endpoint: GET https://epocanvas.com/trust/crl/v1.json
              (or custom CRL endpoint when custom_trust_roots.json is active — §3.5)

Response format:
{
  "version": 1,
  "issued_at":   "2024-06-01T00:00:00Z",
  "valid_until": "2024-06-03T00:00:00Z",
  "revoked_certs": [
    {
      "cert_id":               "AC-2024-001234",
      "revoked_at":            "2024-06-01T12:00:00Z",
      "reason":                "operator_violation",
      "effective_immediately": true
    }
  ],
  "signature": "EdDSA_by_trust_root_key"
}

Update policy:
  ┌──────────────────────────────────────────────────────────────────────┐
  │ Poll interval:     Every 24 hours (async background, non-blocking)   │
  │ First launch:      Immediate poll                                     │
  │ CRL verification:  CRL itself is signed by trust root key (verified) │
  │                                                                      │
  │ Graduated cache degradation [V7.1-FIX]:                              │
  │ ┌──────────────────────────────────────────────────────────────────┐ │
  │ │ 0–48h since last successful poll:                                │ │
  │ │   Normal operation. Badges display as-is.                        │ │
  │ │                                                                  │ │
  │ │ 48h–7d (stale but recent):                                       │ │
  │ │   ⚠️ Amber indicator appended: "Certificate status cached;       │ │
  │ │   pending refresh". Connection NOT blocked.                      │ │
  │ │                                                                  │ │
  │ │ 7d–30d (stale, optimistic fallback):                             │ │
  │ │   Last known valid CRL used for trust decisions.                 │ │
  │ │   Log: CRL_STALE_BUT_OPTIMISTIC.                                │ │
  │ │   ⚠️ Amber indicator: "Certificate status cached; CRL endpoint  │ │
  │ │   unreachable for N days". Connection NOT blocked.               │ │
  │ │                                                                  │ │
  │ │ >30d (expired):                                                  │ │
  │ │   Badge shows "Certificate status unknown".                      │ │
  │ │   Do NOT display "certificate valid" for expired CRL.            │ │
  │ └──────────────────────────────────────────────────────────────────┘ │
  └──────────────────────────────────────────────────────────────────────┘

  V7.1-FIX rationale: v7.0 specified a hard 48-hour cache TTL, after which
  all certificates showed "status unknown". If epocanvas.com experienced
  DDoS downtime exceeding 48 hours, all global Exine clients would
  simultaneously display trust warnings — causing community-wide panic
  disproportionate to the actual risk. The graduated model provides
  30 days of operational continuity while honestly communicating staleness
  to users at each degradation step.

DTC subtree revocation: [INHERITED]
  CRL entry may include "revoke_subtree": "DTC-2024-0001"
  → All servers whose certificate chains through that DTC are revoked
  → Exine checks the full certificate chain for any revoked DTC ancestor

Emergency Revocation Channel [INHERITED, OPTIONAL]:
  For certificates with effective_immediately: true,
  Syncelium instances with OC/DTC certificates MAY subscribe to:
    wss://crl.epocanvas.com/emergency
  and propagate revocation events to connected Exine instances
  via existing EpoSync SSE. This reduces the worst-case TOCTOU
  window from 24 hours to near-instant for connected instances.
  Note: Connection to this channel does NOT compromise user privacy
  (epocanvas.com only learns that a Syncelium instance subscribed,
  not which users are online).
  When custom_trust_roots.json is active, the emergency WebSocket
  endpoint is configured per trust root (§3.5). [V7.1-NEW addition]
```

### 3.5 Fork Freedom Guarantee `[V7.1-NEW]`

**Problem solved**: v7.0 hard-codes the EpoCanvas root public key in the Exine client binary and fixes all CRL endpoints to `epocanvas.com`. Open-source forks that establish independent trust domains cannot replace the root authority without modifying and rebuilding the client binary — and even after doing so, have no mechanism to operate their own certificate revocation infrastructure. This creates de facto dependence on the EpoCanvas central authority even for communities that have forked the codebase.

**Mechanism**: Exine client builds MUST support a client-side configuration file (`custom_trust_roots.json`) that allows community distributions and independent node networks to configure their own root verification authorities, CRL endpoints, and emergency revocation channels.

```
custom_trust_roots.json — Complete specification:

Location: Exine client configuration directory
  Desktop:  ~/.config/exine/custom_trust_roots.json
  Mobile:   App sandbox configuration directory
  Web:      Served from /config/custom_trust_roots.json
            (relative to Exine web deployment root)

Schema:
{
  "schema_version": 1,

  "trust_roots": [
    {
      "root_id":         "community-network-alpha",
      "display_name":    "Alpha Community Alliance",
      "public_key":      "ed25519:BASE64URL_OF_COMMUNITY_ROOT_PUBLIC_KEY",
      "crl_endpoint":    "https://crl.alpha-community.org/v1.json",
      "crl_emergency_ws": "wss://crl.alpha-community.org/emergency"
    }
  ],

  "mode": "exclusive",
  "sri_policy": "build_time_only"
}
```

**Field definitions**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `schema_version` | integer | Yes | Schema version for forward compatibility. Current: `1` |
| `trust_roots` | array | Yes | One or more root authority definitions. At least one entry required |
| `trust_roots[].root_id` | string | Yes | Unique identifier for this root (used in log messages, CRL cache keys) |
| `trust_roots[].display_name` | string | Yes | Human-readable name displayed in the UI badge (§4.2): "Verified by [display_name]" |
| `trust_roots[].public_key` | string | Yes | Ed25519 public key in `ed25519:BASE64URL` format. Used for JWT signature verification |
| `trust_roots[].crl_endpoint` | string | **Yes** | HTTPS URL for CRL polling, OR the literal string `"none"`. **REQUIRED** — omitting this field causes schema validation failure. See CRL endpoint semantics below |
| `trust_roots[].crl_emergency_ws` | string | No | Optional WebSocket URL for near-instant emergency revocation propagation |
| `mode` | string | Yes | `"exclusive"` or `"additive"`. See mode definitions below |
| `sri_policy` | string | No | `"build_time_only"` or `"network_required"`. Controls Wasm SRI verification strategy (§7.4). **Default resolution**: `mode="exclusive"` without explicit `sri_policy` defaults to `"build_time_only"`; `mode="additive"` or official OC/AC nodes default to `"network_required"` (behavior unchanged). See §7.4 for enforcement semantics `[V7.1-FIX]` |

**Mode definitions**:

```
┌──────────────────────────────────────────────────────────────────────────┐
│  MODE: exclusive (DEFAULT)                                               │
│                                                                          │
│  Behavior:                                                               │
│   • Exine trusts ONLY the roots listed in custom_trust_roots.json       │
│   • The hard-coded EpoCanvas root key is NOT used for verification       │
│   • CRL queries go ONLY to endpoints specified per root                  │
│   • No traffic is sent to epocanvas.com                                  │
│   • OC / DTC / AC certificates issued by EpoCanvas are NOT recognized   │
│                                                                          │
│  Use case: Independent community networks with no need for               │
│            interoperability with the EpoCanvas federation                 │
│                                                                          │
│  Default rationale: Using custom_trust_roots.json signals intent to      │
│  establish an independent trust domain. Defaulting to "additive" would   │
│  cause every independent fork to silently phone home to epocanvas.com    │
│  for CRL updates — leaking the fork's existence and violating the        │
│  independence intent.                                                    │
└──────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────┐
│  MODE: additive                                                          │
│                                                                          │
│  Behavior:                                                               │
│   • Exine trusts BOTH the custom roots AND the EpoCanvas root key       │
│   • CRL queries are issued to EACH root's endpoint independently         │
│     (custom root CRL endpoint + epocanvas.com CRL endpoint)             │
│   • Certificates from either trust domain are recognized                 │
│                                                                          │
│  Use case: Community networks that want their own identity but also      │
│            participate in the broader EpoCanvas federation                │
│                                                                          │
│  Badge precedence when a server holds certificates from multiple roots:  │
│    OC > DTC > AC > Custom Root verified                                  │
│  (Official certificates carry broader public trust signal)               │
└──────────────────────────────────────────────────────────────────────────┘
```

**CRL endpoint requirement rationale**: A trust root without a CRL endpoint is a trust root that can never revoke a compromised certificate. In `exclusive` mode, an empty CRL cache does not mean "nothing is revoked" — it means "revocation status is unknown because no CRL infrastructure exists." This is a security semantic gap, not a missing feature. Therefore `crl_endpoint` is REQUIRED for every trust root entry.

**NO_REVOCATION_INFRASTRUCTURE mode** `[V7.1-FIX]`:

When `crl_endpoint` is set to the literal string `"none"`:

1. **No CRL polling** for this trust root. No network requests are issued for revocation data.
2. **Certificates accepted without revocation check**. Trust decision relies solely on JWT signature verification and expiry.
3. **Persistent session-level warning**: UI MUST display the following warning at least once per session. The warning can be temporarily dismissed for the current session but CANNOT be permanently suppressed:
   > "This trust root has no revocation infrastructure. Certificates signed by this root, once issued, cannot be remotely revoked."
4. **Badge supplementary indicator**: The trust badge appends a warning suffix:
   - 🔷⚠️ "Verified by [display_name] (no revocation capability)"
5. **Startup log**: `CRL_MODE_NONE` logged at startup for each trust root configured with `crl_endpoint: "none"`.

**Rationale**: Small community forks may lack HTTPS uptime for CRL infrastructure. Blocking them entirely violates Principle 5 (Operational Sovereignty). The trade-off is communicated honestly via the per-session warning and badge indicator, consistent with Principle 4 (Honest Boundary Declaration).

**Disambiguation**: `"none"` is a specific literal string sentinel value. It is NOT:
- A `file://` path (which would fake "configured" status, violating Principle 4's prohibition on silent degradation)
- An empty string `""` (which is a schema validation error — the field is required and must have a non-empty value)

> **Interaction with governance_profile**: The `governance_profile` axis (§12.4) controls ChronoSpect audit chain write intensity. It does NOT control whether CRL infrastructure exists. A `zero_audit` node still polls CRL endpoints — audit chain depth and certificate revocation are independent concerns.

**Verification flow when custom_trust_roots.json is active**:

```
Exine client (custom_trust_roots.json loaded)

  Step 0: Load custom_trust_roots.json at startup
          Validate schema_version, required fields
          If file is malformed → log CONFIG_PARSE_ERROR → fall back to
          built-in EpoCanvas root key with user-visible warning

  Step 1: Receive Trust Certificate JWT from Syncelium ECAS
          → Attempt verification against EACH configured root public key
          → If mode="exclusive": try only custom roots
          → If mode="additive": try custom roots THEN EpoCanvas root

  Step 2: First matching root → extract root_id and display_name

  Step 3: CRL check:
          → If matching root has crl_endpoint = "none":
            Skip CRL check entirely. Apply NO_REVOCATION_INFRASTRUCTURE
            badge and session warning rules (see above).
          → Otherwise: use the crl_endpoint of the MATCHING root
            (not the endpoint embedded in the JWT payload — the JWT
             may have been issued by a different root than the one
             configured in custom_trust_roots.json)

  Step 4: Display badge:
          Custom root match (with CRL) → 🔷 Purple "Verified by [display_name]"
          Custom root match (no CRL)   → 🔷⚠️ Purple "Verified by [display_name] (no revocation capability)"
          EpoCanvas root match (additive mode) → standard OC/DTC/AC badge
          No match → ⚠️ Gray "Community Server" warning dialog
```

---

## § 4 — Four-Layer Identity and Trust Model

### 4.1 Layer Architecture `[INHERITED]`

```
╔═══════════════════════════════════════════════════════════════════════╗
║              ECCP v7.1 — Four-Layer Identity & Trust Model             ║
╚═══════════════════════════════════════════════════════════════════════╝

"Is this Syncelium instance trustworthy?"
╔══════════════════════════════════════════════════════════════════════╗
║  LAYER 0: Server Trust Certificate                                    ║
║  Relationship: Exine client ↔ Trust root authority (§3)               ║
║  Mechanism:    Trust Certificate JWT + CRL (offline verification)     ║
║  Outcome:      UI badge: Official / Authorized / Affiliate /          ║
║                Community Verified / Warning                            ║
╚══════════════════════════════════════════════════════════════════════╝
                          ↓ (once server trust is established)

"Is this login attempt authorized by the account holder?"
╔══════════════════════════════════════════════════════════════════════╗
║  LAYER 1: TOTP (Account Access Control)                               ║
║  Relationship: New Exine device ↔ ECAS (specific Syncelium account)  ║
║  Mechanism:    Password + TOTP 6-digit code (RFC 6238, 30s, SHA-256) ║
║  Outcome:      Device allowed to log in; receives ECAS Access Token   ║
║                (with embedded token_version — §4.3)                   ║
╚══════════════════════════════════════════════════════════════════════╝
                          ↓ (once account access is granted)

"Is this person the rightful owner of this local data?"
╔══════════════════════════════════════════════════════════════════════╗
║  LAYER 2: Recovery Key (Data Ownership)                               ║
║  Relationship: Human ↔ Exine client (server-independent)             ║
║  Mechanism:    Ed25519 key pair; private key = identity               ║
║  Outcome:      Unlocks local encrypted data; signs Migration Tombstone║
║                Recovers TOTP if Layer 1 is lost (one-way assistance) ║
╚══════════════════════════════════════════════════════════════════════╝
                          ↓ (once identity is confirmed)

"Does the external storage allow Exine to access it?"
╔══════════════════════════════════════════════════════════════════════╗
║  LAYER 3: Data Storage Rights                                         ║
║  Relationship: Human ↔ Third-party storage (NAS / cloud)             ║
║  Mechanism:    WebDAV credentials / OAuth2 access tokens              ║
║  Outcome:      Exine can upload/download encrypted `.epbak` backups   ║
╚══════════════════════════════════════════════════════════════════════╝

Isolation rules: [INHERITED]
  ✓ Each layer operates independently; no inter-layer dependencies
    except the one-way aid: Layer 2 can assist Layer 1 recovery
  ✓ Loss of Layer 3 does not affect Layer 2 (local data is intact)
  ✓ Loss of Layer 1 does not affect Layer 2 (data ownership unchanged)
  ✓ Loss of Layer 0 does not affect Layers 1-3 (only badge changes)
  ✓ ECAS account (Layer 1 scope) is completely separate from
    local data encryption (Layer 2 scope)
```

### 4.2 Layer 0 — Server Trust Certificate `[V7.1-NEW: Custom Root badge]`

**Problem solved**: Users cannot assess whether a Syncelium server is trustworthy from its domain name alone.

**Implementation**: Trust Certificate JWT (see § 3 for full specification).

**Client UI behavior matrix**:

| Certificate State | Display | Connection blocked? | Status |
|---|---|---|---|
| OC (Official) | ✅ Green badge "Official Server" | No | [INHERITED] |
| DTC (Authorized) | 🔵 Blue badge "Authorized Server" | No | [INHERITED] |
| AC (Affiliate, valid) | 🔘 Gray badge "Affiliate — expires in N days" | No | [INHERITED] |
| Custom Root verified | 🔷 Purple badge "Verified by [display_name]" | No | [V7.1-NEW] |
| AC (expired) | ⚠️ Yellow "Certificate Expired" | Dialog confirm | [INHERITED] |
| AC or DTC (revoked) | 🔴 Red "Certificate Revoked" | Dialog confirm | [INHERITED] |
| Custom Root cert (revoked) | 🔴 Red "Certificate Revoked by [display_name]" | Dialog confirm | [V7.1-NEW] |
| No certificate | ⚠️ Gray "Community Server — unaffiliated" | Dialog confirm | [INHERITED] |
| Domain mismatch | 🚫 Red "Certificate Does Not Match Server" | Strong warning | [INHERITED] |

`[V7.1-NEW]` **Custom Root badge specification**:
- Badge color: Purple (🔷) — visually distinct from official green/blue/gray, signaling "verified, but by a different root authority"
- Badge text: Dynamic — includes the `display_name` from the matching `custom_trust_roots.json` entry (e.g., "Verified by Alpha Community Alliance")
- CRL degradation behavior: Identical to official certificates — expired CRL → amber indicator; revoked → red badge. Custom root certificates are not treated as second-class
- `additive` mode precedence: When a server holds certificates from both the EpoCanvas root and a custom root, display the EpoCanvas badge (OC > DTC > AC > Custom Root). Rationale: `additive` mode signals participation in the broader federation where official badges carry established public trust

### 4.3 Layer 1 — TOTP (Account Access) `[V7.1-FIX + V7.1-NEW]`

> **V7-FIX rationale** [INHERITED from v7.0]: Prior versions (V4/V5) conflated "account login credential" and "data encryption key" into a single Explicit Key derived from a user passphrase. V7 formally separates these: TOTP controls account access (Layer 1); Recovery Key controls data ownership (Layer 2).

```
TOTP Lifecycle: [INHERITED]

Account creation:
  ┌─────────────────────────────────────────────────────────┐
  │  1. ECAS generates TOTP secret (160-bit secure random)  │
  │  2. Displays QR code in otpauth:// format               │
  │  3. User scans with any RFC 6238-compatible OTP app     │
  │  4. ECAS stores TOTP secret server-side                 │
  │  5. Exine stores TOTP secret locally,                   │
  │     encrypted with Local KEK (derived from Recovery Key)│
  └─────────────────────────────────────────────────────────┘

New device login flow:
  ┌─────────────────────────────────────────────────────────┐
  │  Step 1: Enter username + password                       │
  │  Step 2: ECAS verifies password (Argon2id)              │
  │          Password correct → prompts for TOTP code       │
  │  Step 3: User opens OTP app → enters current 6 digits  │
  │  Step 4: ECAS validates TOTP (± 1 time-window tolerance)│
  │          Validation passes → issues ECAS Access Token   │
  │          (Access Token embeds current token_version)     │
  └─────────────────────────────────────────────────────────┘

TOTP loss recovery (Layer 2 assists Layer 1): [INHERITED]
  ┌─────────────────────────────────────────────────────────┐
  │  User cannot access OTP app                             │
  │  ↓                                                      │
  │  Exine prompts: "Recover TOTP using Recovery Key"       │
  │  ↓                                                      │
  │  User provides 24-word mnemonic                         │
  │  ↓                                                      │
  │  Exine derives Recovery Key → decrypts local TOTP secret│
  │  → Re-registers TOTP in a new OTP app                   │
  │  OR                                                     │
  │  → Generates TOTP Recovery Credential (HKDF-derived)   │
  │  → Submits to ECAS to prove Recovery Key ownership      │
  │  → ECAS allows TOTP reset without old secret           │
  └─────────────────────────────────────────────────────────┘

TOTP Recovery Credential Verification [V7.1-FIX: nonce + single-use burn]:
  During initial TOTP setup, Exine computes:
    totp_recovery_cred = HKDF(RK.private, info="epo:totp-recovery:v1")
    totp_recovery_verifier = SHA-256(totp_recovery_cred)
  Exine uploads ONLY totp_recovery_verifier (hash) to ECAS.
  ECAS stores the verifier — never the raw credential.

  During TOTP recovery [V7.1-FIX]:
    1. Exine requests a one-time challenge nonce from ECAS:
       GET /ecas/v1/totp_recovery_challenge
       → ECAS returns { "nonce": "<256-bit-random>", "expires_in": 300 }

    2. Exine computes the bound credential:
       bound_cred = HMAC-SHA256(totp_recovery_cred, nonce)

    3. Exine submits bound_cred + nonce to ECAS:
       POST /ecas/v1/totp_recovery_submit
       { "bound_cred": "<hex>", "nonce": "<hex>" }

    4. ECAS verifies:
       a. Nonce is valid and not expired (300s TTL)
       b. Nonce has not been previously consumed
       c. HMAC-SHA256(stored_totp_recovery_cred_candidate, nonce)
          matches bound_cred
          (ECAS derives the candidate from the stored verifier — see note)
       d. Verification passes → TOTP reset allowed

    5. SINGLE-USE BURN [V7.1-NEW]:
       Upon first successful verification, ECAS immediately invalidates
       the stored totp_recovery_verifier. Exine MUST re-derive and
       re-upload a fresh verifier after TOTP reset completes.
       This prevents captured credentials from being replayed.

  Note on step 4c: ECAS cannot recompute the HMAC directly from the
  stored verifier (which is SHA-256 of the credential, not the
  credential itself). Instead, ECAS requires the user to submit the
  raw totp_recovery_cred alongside the bound_cred. ECAS:
    a. Verifies SHA-256(submitted_cred) == stored_verifier
    b. Verifies HMAC-SHA256(submitted_cred, nonce) == bound_cred
    c. Both checks pass → TOTP reset allowed
  The nonce binding prevents replay even if submitted_cred is
  intercepted, because each submission requires a fresh nonce.

  V7.1-FIX rationale: v7.0 specified a static totp_recovery_cred
  without nonce binding or consumption tracking. A man-in-the-middle
  intercepting the credential could replay it indefinitely to reset
  the victim's TOTP, bypassing multi-factor authentication.

Technical parameters: [INHERITED]
  Algorithm:      TOTP (RFC 6238)
  Secret length:  160 bits
  Time step:      30 seconds
  Code length:    6 digits
  Hash:           HMAC-SHA256
  Tolerance:      ± 1 time window (allows ±30s clock drift)
  Lock policy:    5 consecutive failures → account locked for 15 minutes
```

#### 4.3.1 ECAS Access Token Immediate Revocation `[V7.1-NEW]`

**Problem solved**: v7.0 issued stateless or long-lived Access Tokens without defining real-time revocation upon password reset or session termination. Self-contained JWT tokens remain mathematically valid until expiration, creating a security window where compromised devices retain access after password changes.

```
token_version mechanism:

  ECAS maintains:
    user_account.token_version: integer (default: 1, monotonically increasing)

  Increment triggers:
    • Password change
    • Credential rotation (TOTP re-setup)
    • Global logout ("sign out all devices")
    • Administrative forced session termination

  Token issuance:
    ECAS Access Token JWT payload includes:
      "token_version": <current user_account.token_version at issuance>

  Request validation (every authenticated API call):
    ┌─────────────────────────────────────────────────────────┐
    │ 1. Verify JWT signature (standard)                      │
    │ 2. Verify JWT expiry (standard)                         │
    │ 3. Read token_version from JWT payload                  │
    │ 4. Read token_version from live user account record     │
    │    (database lookup — REQUIRED, not cached)             │
    │ 5. If JWT.token_version < account.token_version:        │
    │    → HTTP 403 { "errcode": "EC_TOKEN_OBSOLETE" }        │
    │    → Client MUST re-authenticate (full login flow)      │
    │ 6. If JWT.token_version == account.token_version:       │
    │    → Request proceeds normally                          │
    └─────────────────────────────────────────────────────────┘

  Caching semantics for token_version (Step 4) [V7.1-FIX]:

    a. PREFERRED: Direct database read OR event-driven cache with
       immediate invalidation (Redis pub/sub on token_version increment
       events). Zero staleness window. This is the canonical implementation
       and provides the security property (immediate revocation) without
       compromise.

    b. ALLOWED DEGRADATION: TTL-based cache via `token_version_cache_ttl_ms`
       configuration parameter (default: 0, meaning no TTL cache — use
       direct read). Setting a non-zero value introduces a staleness window
       during which a revoked token may still be accepted.
       Constraints:
         • Non-zero value requires a WARNING log at startup:
           TOKEN_VERSION_CACHE_ENABLED { ttl_ms: <value> }
         • Maximum permitted value: 30000 (30 seconds). Values exceeding
           this limit are clamped to 30000 with an additional WARNING log.
         • Rationale: Operators with high request volume may accept a
           bounded staleness window to reduce database load. The 30-second
           cap limits the worst-case revocation delay to a known bound.

    c. LOCKED OVERRIDE: When security_posture="elevated" (§12.4.2),
       `token_version_cache_ttl_ms` is forced to 0 regardless of
       configured value. If a non-zero value is configured, it is
       silently overridden with a WARNING log:
       TOKEN_VERSION_CACHE_OVERRIDE { configured: <value>, effective: 0,
       reason: "elevated security posture" }
```

### 4.4 Layer 2 — Recovery Key (Data Ownership) `[INHERITED]`

```
V7 Recovery Key:
  Recovery Key = Randomly generated Ed25519 key pair (256 bits)
  Advantage 1: Strength from cryptographic random number generator
               (independent of user behavior)
  Advantage 2: 24-word mnemonic enables guaranteed backup
  Advantage 3: RK.public serves as DID; enables Migration Tombstone
  Advantage 4: Layer 2 can assist Layer 1 (TOTP recovery)
```

**Four uses of Recovery Key**: [INHERITED]

| Use | Derivation | Purpose |
|-----|-----------|---------| 
| Local data root | `HKDF(RK.private, info="epo:local-kek:v1")` → Local KEK | Wraps all local Implicit Keys and TOTP secret |
| Backup encryption | `HKDF(RK.private, info="epo:backup-key:v1")` → BEK | AES-256-GCM encrypts `.epbak` backup files |
| Decentralized identity | `RK.public` = DID | Contacts verify Migration Tombstone signatures |
| TOTP recovery aid | `HKDF(RK.private, info="epo:totp-recovery:v1")` | Proves RK ownership to ECAS; enables TOTP reset |

**Recovery Key generation and storage**: [INHERITED]

```
First Exine install (or after account reset):
  1. Generate Ed25519 key pair (crypto.getRandomValues, 256-bit private key)
  2. Convert private key to 24-word mnemonic (BIP39-compatible format)
  3. Force user to acknowledge mnemonic (write down / screenshot)
  4. Store private key locally: AES-256-GCM encrypted by PIN or biometrics
  5. Optionally: export encrypted .epork file to Layer 3 storage

Physical backup forms:
  Form A: 24-word mnemonic — paper copy (highest security)
  Form B: Encrypted .epork file — AES-256-GCM(PIN-derived-key, RK.private)
           Stored on WebDAV / cloud drive
  Form C: QR code — printed, locked in a safe

Critical: RK.private MUST NEVER be transmitted over any network.
          All RK operations execute inside the EpoCryptoMachine Wasm Worker (P2).
```

### 4.5 Layer 3 — Data Storage Rights `[INHERITED]`

Storage rights are an agreement between the user and a third-party storage service. Exine acts only as an agent. Because backups are encrypted with BEK (derived from Recovery Key), Exine itself cannot decrypt backup contents.

| Protocol | Scope | Use Case |
|----------|-------|----------|
| WebDAV (Basic Auth / Bearer) | `PUT/GET /exine-backup/{device_id}/{timestamp}.epbak` | Self-hosted NAS, Nextcloud, Synology |
| Google Drive (OAuth2, scope: `drive.appdata`) | App-specific hidden folder | Google Drive cloud backup |
| OneDrive (OAuth2, scope: `Files.ReadWrite.AppFolder`) | App-specific folder | OneDrive cloud backup |

OAuth2 token storage: tokens are wrapped by Local KEK (AES-256-GCM) before local persistence.

### 4.6 Emergency Recovery Matrix `[INHERITED]`

```
Loss Scenario Analysis (severity left → right):

                    Lost Layer 0      Lost Layer 1      Lost Layer 2      Lost Layer 3
                    (Trust Cert)      (TOTP App)        (Recovery Key)    (Storage Creds)
Impact:             No data impact    Cannot log in on  Local encrypted   Cannot backup
                    Server badge      new devices;      data inaccessible / restore;
                    becomes warning   old device still  if no backup      local data
                                      works             available         unaffected

Recovery:           Wait for server   Use Layer 2       24-word mnemonic  Re-bind storage
                    cert renewal      (Recovery Key)    → rebuild all     service
                                      to recover TOTP   keys

Worst case:         Server shows      Register on new   RK permanently    Uploaded backups
                    warning badge;    server, run       forgotten AND     inaccessible
                    user accepts      Migration         all backups       → local data
                    risk & continues  Tombstone flow    destroyed         still intact

Layer aid:          Layer 0 is        Layer 2 aids      No aid;           Layer 2 encrypted
                    independent       Layer 1 (one-way) RK is the root    the credentials
```

> **v7.1 update**: An optional Trusted Contact Recovery aid (§4.7) now partially mitigates the "Lost Layer 2" worst case for ACCOUNT ACCESS only — see §4.7 for scope and limitations. Historical data recovery is unaffected by TCR; the matrix above reflects the Recovery-Key-only baseline.

### 4.7 Trusted Contact Recovery (TCR) — Optional Layer 2 Aid `[V7.1-NEW]`

**Problem solved**: §4.6 documents that Recovery Key loss combined with backup
destruction is unrecoverable by design — this is the correct default for users
who prioritize maximum security. However, for non-technical users this is a
high-friction failure mode with no aid (24-word mnemonic, no second chance).
TCR provides an OPT-IN, lower-assurance alternative that trades some security
guarantees for a realistic recovery path, consistent with Principle 5
(Operational Sovereignty — the user chooses their own risk posture).

**What TCR is NOT**: TCR does not reconstruct the lost Recovery Key and does
not use Shamir Secret Sharing (see OI-01 for that distinct, deferred,
higher-assurance approach). TCR issues a NEW Recovery Key via the EXISTING
Recovery Key rotation + Migration Tombstone mechanism (§4.4, §17.2 "Migration
Tombstone forgery" mitigation reused as-is). Data encrypted exclusively under
the OLD Recovery Key's derived keys, and not already present in an active
session or local cache, is NOT recovered by TCR. This is an explicit,
disclosed trade-off (Principle 4).

**Build Variant Interoperability** `[V7.1-NEW]`:

v7.1 provisionally distinguishes three Exine build/config variants via a new
`exine_variant` setting: `standard` (general-purpose UX; TCR self-enrollment
available), `hardened` (no TCR self-enrollment UI; the Layer 2 Recovery Key
— the 24-word mnemonic — is the ONLY recovery path for this account),
`universal` (all features present; user may toggle at runtime). This
taxonomy is provisional and has not been integrated elsewhere in this
document.

TCR participation is split into two independent capabilities:
  • TCR-as-requester (can THIS account be recovered via Trusted Contacts):
    gated by `exine_variant`. `hardened` builds do not expose TC enrollment
    for the local account and do not register any TC relationship where
    this account is the recoverable subject.
  • TCR-as-voucher (can this account help a friend recover theirs): NOT
    gated by `exine_variant`. A Recovery Vouch only uses the voucher's
    existing Recovery Key to sign an attestation about someone else's
    request; it introduces no new recovery path for the voucher's own
    account. `hardened`-build accounts MAY vouch for others, subject to
    the same Vouching Cooldown and OOB Challenge requirements as any
    other account.

Cross-server Trusted Contacts (a TC on a different Syncelium instance than
the requester) are OUT OF SCOPE for v7.1. Recovery Vouch delivery currently
assumes the requester and all configured Trusted Contacts share the same
Syncelium instance. Federated TCR requires a new federation message type
and independent threat modeling of malicious or compromised federation
partners forging or suppressing vouch requests; this is deferred (see
§27 OI-15).

Toggling `exine_variant` away from a state where TC enrollment existed
(e.g. `universal` → `hardened`, or disabling TC while in `universal` mode)
freezes existing TC enrollment records — no new votes are accepted and
existing designees remain listed but inert — rather than deleting them.
Toggling back does not require repeating the 15-day waiting period (see
Setup below) if the underlying `contact_established` timestamp is still
present and valid.

**Setup (requires a healthy, already-authenticated account)**:
```
  1. Account owner may only designate an existing Exine contact as a
     Trusted Contact if that contact relationship has a `contact_established`
     timestamp at least 15 days old, per the dual-signed Contact
     Establishment Record defined below. `[V7.1-NEW]`
  2. Before designating a Trusted Contact, the account owner must have a
     2nd-Tier Password configured (see "2nd-Tier Password" below) and must
     re-enter it to confirm the designation.
  3. Account owner designates 1–5 Trusted Contacts, each identified by an
     existing Exine DID (Recovery Key public key) — no new identity primitive
     is introduced for the DID itself.
  4. Owner sets the approval threshold M (default M=2 when N≥2 contacts
     configured; M=1 only permitted with an explicit "this is weaker"
     in-app warning when N=1).
  5. Each designated contact must ACCEPT the designation from their own
     device, using their own 2nd-Tier Password to confirm (prevents silent
     enrollment of unaware contacts).
  6. Enrollment itself is logged (see §12.4.1 Minimal Forensic Log update).
```

**Contact Establishment Record** `[V7.1-NEW]`:

The `contact_established` timestamp gating TCR's 15-day waiting period
(Setup step 1) is derived from a dual-signed record produced the moment
two Exine accounts become mutual contacts through Exine's existing
contact-add flow (DID exchange / QR / invite — the contact-add mechanism
itself is unchanged from pre-v7.1 behavior; only this signed record is
new).

At the moment mutual contact status is confirmed on both devices, each
client signs {requester_DID, acceptor_DID, established_at} — an Ed25519
signature using its own Recovery Key, the same key already used for
Migration Tombstones (§4.4) and Recovery Vouches (above). No new key
material is introduced. `established_at` is an ISO 8601 UTC timestamp set
by the ACCEPTING device's clock at the moment of signing.

Syncelium stores both signatures and `established_at` on the
contact-relationship record. This field set is immutable once written —
any later change is treated as a data-integrity error, not a legitimate
update. The record is stored and honored REGARDLESS of `governance_profile`;
it is independent of the ChronoSpect audit chain and the Minimal Forensic
Log, because TCR must function on `zero_audit` servers too.

Tamper resistance: neither party alone, nor the server, can produce a
valid record without both Recovery Keys' signatures. A malicious server
can delete or refuse to honor a record, but cannot forge an artificially
old `established_at` without also forging a signature it does not hold
the private key for — the earliest a valid record can exist is the real
moment both devices signed it. This satisfies the durable, tamper-resistant
timestamp requirement without introducing any cryptographic primitive
beyond the Ed25519 signing already used elsewhere in this document.

**2nd-Tier Password** `[V7.1-NEW]`:

A 2nd-Tier Password is a credential separate from the account login
password, required before designating or accepting a Trusted Contact
relationship (see Setup above). Its purpose is to introduce a deliberate
delay and tripwire around TC-related account changes, independent of
whether the login password has been compromised.

Client-side:
  • The 2nd-Tier Password MUST differ from the login password. At setup
    time, Exine locally computes Argon2id(password, salt=FIXED_LOCAL_COMPARE_SALT,
    m=65536, t=3, p=4) for both the candidate 2nd-Tier Password and the
    freshly re-entered login password, using a fixed, public, non-secret
    comparison salt (`FIXED_LOCAL_COMPARE_SALT`, an Exine-JDK constant —
    NOT the per-account ECAS password salt). If the two outputs match, the
    client rejects the candidate locally, before anything is transmitted.
    This comparison never leaves the device and is unrelated to the
    per-account salted verifier hash described under Server-side below.
  • The 2nd-Tier Password has NO recovery/reset flow. It can only be
    CANCELLED — all TC enrollment gated by it is disabled once cancellation
    completes — never reset to a new value while a prior one is forgotten.
  • Initiating cancellation ("Forgot 2nd-Tier Password") starts a mandatory
    cooling-off window, default 30 days, server-configurable to any value
    ≥ 30 days.
  • During the cooling-off window, every new device login to the account
    displays a persistent, non-dismissible warning requiring explicit
    confirmation that the login is genuinely the account owner.
  • The account owner may cancel the pending cancellation at any point
    during the cooling-off window. Re-initiating "Forgot 2nd-Tier Password"
    afterward restarts the full cooling-off window from zero.
  • On cooling-off completion, the 2nd-Tier Password is cleared and all TC
    relationships gated by it are frozen (existing TC list preserved but
    inert; see Build Variant Interoperability above). The owner must set a
    new 2nd-Tier Password before designating any new Trusted Contacts.

Server-side:
  • The server tracks per-account 2nd-Tier Password cancellation state
    (pending/inactive, remaining cooling-off duration) in order to drive
    the new-device-login warning above.
  • The server does not need to learn the 2nd-Tier Password's plaintext.
    Verifier storage reuses the same Argon2id parameters as the ECAS
    password hash (§5.2): `Argon2id(second_tier_password,
    per_account_random_salt, m=65536, t=3, p=4, tagLen=32)`, stored in a
    dedicated field on the account record, independently salted from and
    unrelated to the ECAS password hash. No new KDF or storage scheme is
    introduced beyond this.

**Recovery flow (triggered from a new, unauthenticated device)**:
```
  1. Requester provides the account identifier (server username / DID claim).
     Request throttling: the server allows at most ONE pending TCR request
     per account at a time. If a request is denied via owner veto or expires
     without reaching quorum, the account enters a Request Cooldown (server-
     configurable, default 24 hours) during which no new TCR request may be
     opened for that account. This bounds repeated-request harassment of the
     account owner and their Trusted Contacts.
  2. Server notifies all configured Trusted Contacts of a pending recovery
     request, including requester-supplied context (e.g., a free-text note).
  3. Mandatory cooling-off window: 72 hours (待实测验证 — exact duration is a
     security/usability tuning parameter, configurable per-server within a
     [24h, 168h] bound; MUST NOT be disabled or set below 24h).
  4. During the cooling-off window, if ANY currently-authenticated session of
     the account owner exists, that session receives a persistent,
     non-dismissible high-priority alert: "Someone is attempting Trusted
     Contact Recovery on your account." A single tap from any existing
     session immediately and irrevocably cancels the pending request
     (owner-veto channel).
  5. Each Trusted Contact independently reviews the request. Before a vouch
     is accepted, TWO conditions must hold:
       a. Mandatory OOB Challenge: the requester's device displays a
          one-time challenge code (QR code or short hash), generated
          locally and NOT included in the TCR notification payload sent to
          the Trusted Contact. The Trusted Contact must obtain this code
          through a channel independent of the TCR notification itself
          (e.g., a phone call, an in-person QR scan, a separate messaging
          app) and enter it before the client permits submitting a vouch.
          A vouch submitted without a valid, matching challenge code is
          rejected by the server.
       b. Voucher Eligibility: the Trusted Contact's own account must not
          currently be within its post-recovery Vouching Cooldown (see
          below). An account that itself completed a TCR recovery within
          the cooldown period is ineligible to vouch for any other
          account's recovery during that period.
     If both conditions hold, the Trusted Contact submits a Recovery Vouch:
     an Ed25519 signature over {request_id, contact_DID, challenge_code_hash,
     timestamp} using the contact's OWN existing Recovery Key.
  6. Once M valid, non-expired vouches are collected AND the cooling-off
     window has elapsed without an owner veto, the server allows the
     requesting device to complete account recovery: a NEW Recovery Key pair
     is generated, the OLD Recovery Key is revoked, a Migration Tombstone is
     issued (reusing the existing §4.4/§17.2 mechanism unchanged), and the
     new DID is distributed to contacts per the standard migration flow.
  7. The recovering account enters its own Vouching Cooldown (see below),
     during which it may not vouch for any other account's TCR request.
  8. Completion of a TCR recovery is recorded as ACCOUNT_RECOVERY_VIA_
     TRUSTED_CONTACT in the Minimal Forensic Log (§12.4.1) REGARDLESS of
     governance_profile, including under zero_audit.
```

**Vouching Cooldown** `[V7.1-NEW]`:
Any account that completes a TCR recovery (Recovery flow step 6) automatically
loses eligibility to vouch for any OTHER account's TCR request for a
server-configured duration, chosen from exactly three allowed values: 30, 90,
or 180 days (`tcr_vouching_cooldown_days` in Configuration below). This bounds
the length of a recovery-chain attack (A recovers → A vouches for B → B
recovers → B vouches for C → …) by forcing a minimum time gap at every link
in the chain. It does NOT mitigate an attacker who compromises multiple
accounts directly (e.g., via device compromise) without going through
sequential TCR recoveries — see the mutual-TC disclosure in §17.2.

**Known security trade-off disclosure (Principle 4)**:
```
  • TCR's security rests on (a) the honesty/availability of M-of-N Trusted
    Contacts and (b) the owner noticing the veto alert during the cooling-off
    window. A user with no active session anywhere during the cooling-off
    window, whose contacts are compromised or socially engineered, can have
    their account recovered by an attacker. This is a strictly WEAKER
    guarantee than Recovery-Key-only access and is why TCR is opt-in and
    OFF by default.
  • TCR is a recovery mechanism for ACCOUNT ACCESS, not a backup mechanism
    for HISTORICAL DATA. See "What TCR is NOT" above.
  • Server operators MAY disable TCR account-wide
    (trusted_contact_recovery: disabled in syncelium.yaml); this does not
    affect any other recovery layer.
```

**Server-Side Abuse Detection** `[V7.1-NEW]`:

Heterogeneous M-of-N risk flag (default: DISABLED):
  If enabled by the server operator, the server monitors the network
  origin (e.g., IP subnet or coarse geographic region) of incoming Recovery
  Vouches. If M or more vouches for the same pending TCR request originate
  from the same network origin within a 24-hour window, the request is
  marked HIGH RISK and the mandatory cooling-off window (Recovery flow
  step 3) is extended to a flat 168 hours (the maximum bound allowed by
  `tcr_cooling_off_hours`) for that specific pending request. A fixed
  extension is used instead of a tunable multiplier so the policy is safe
  by construction: the worst case for a false positive (family/roommate
  network) is a longer wait, not a security gap. This is a heuristic, not
  a hard block, and is OFF by default because shared-network scenarios
  (family, roommates, coworkers) can trigger false positives.

Recovery-chain circuit breaker (default: ENABLED):
  The server maintains a graph of TCR recovery events (edges: which
  accounts vouched for which recovered account, with timestamps). If a
  linear or branching chain of TCR recoveries of length ≥ 3 is detected
  within a 48-hour window (e.g., A recovers → A vouches for B → B recovers
  → B vouches for C → C recovers), the server immediately:
    a. Freezes TCR (both as requester and as voucher) for every account in
       the detected chain.
    b. Pushes a maximum-priority alert to every historically active device
       of each affected account.
    c. Requires the original Layer 2 Recovery Key (the 24-word mnemonic)
       to lift the freeze — TCR itself cannot be used to undo a circuit-
       breaker freeze.
  Known trade-off (Principle 4): an account owner who configured TCR
  specifically because they could not reliably retain their 24-word
  mnemonic may be left without ANY recovery path if their account is
  swept into a circuit-breaker freeze, whether correctly flagged or by
  false positive. This is a deliberate anti-abuse trade-off, bounded by
  the Operator Appeal Path below.

  Operator Appeal Path `[V7.1-NEW]`: A server operator MAY manually lift a
  circuit-breaker freeze for a specific account without that account's
  24-word mnemonic. This requires ALL of:
    a. The operator's own Identity Key signs an
       `ADMIN_TCR_CIRCUITBREAKER_OVERRIDE` event naming the affected
       account and a free-text justification.
    b. A mandatory 7-day cooling-off window during which the SAME
       owner-veto channel as ordinary TCR recovery (Recovery flow step 4)
       applies: any existing authenticated session of the account owner
       can cancel the override with one tap.
    c. The override event is recorded in the standard audit trail (§12.3)
       AND, like the other high-risk events, in `minimal_forensic_log.jsonl`
       regardless of `governance_profile` (see updated §12.4.1 list).
  This does not introduce a new trust party: it extends the same operator
  authority the rest of this document already assumes for other
  irreversible admin actions (ADMIN_FORCE_E2EE, ADMIN_ESCROW_DEMAND,
  DEVICE_REVOCATION). Known trade-off: a malicious or coerced operator
  could abuse this path exactly as they could abuse those other admin
  powers; this is the same operator-trust boundary already documented in
  §17.1, not a new one.
  Scope caveat: this graph is scoped to a single Syncelium instance. An
  attacker deliberately routing a recovery chain across multiple federated
  instances (see Build Variant Interoperability above) would not be
  detected by a single-instance graph. Extending this to a federated graph
  is deferred (see §27 OI-15).

**Configuration**:
```yaml
# syncelium.yaml
recovery:
  trusted_contact_recovery: enabled   # enabled | disabled (server-wide capability gate)
  tcr_cooling_off_hours: 72           # bound: [24, 168]
  tcr_request_cooldown_hours: 24      # min gap between TCR requests for the same account after denial/expiry
  tcr_vouching_cooldown_days: 30      # one of: 30 | 90 | 180 — post-recovery voucher ineligibility period
  tcr_heterogeneous_risk_flag: disabled  # enabled | disabled — default disabled, see Server-Side Abuse Detection
  tcr_circuit_breaker: enabled        # enabled | disabled — default enabled, see Server-Side Abuse Detection
  second_tier_password_min_cooloff_days: 30   # server floor; owner may set higher, never lower
```

---

## § 5 — Key Hierarchy Tree V3 `[INHERITED]`

### 5.1 Complete Key Tree

```
╔════════════════════════════════════════════════════════════════════════════╗
║                    ECCP v7.1 — Key Hierarchy Tree V3                       ║
╚════════════════════════════════════════════════════════════════════════════╝

 ┌──────────────────────────────────────────────────────────────────────────┐
 │  Recovery Key (RK)  ← Absolute root. Represents "you as a person."      │
 │  Type:   Ed25519 key pair                                                │
 │          Private key (256-bit) — generated by crypto.getRandomValues    │
 │          Public key  (256-bit) — your DID, shared with contacts         │
 │  Storage: AES-256-GCM encrypted (PIN / biometric) on local device       │
 │           + 24-word mnemonic paper backup                                │
 │                                                                          │
 │  RK.private = ONLY you know this. Never transmitted over any network.   │
 │  RK.public  = Your DID. Contacts use this to verify Migration Tombstone.│
 └──────────────────────────────────────────────────────────────────────────┘
       │
       │  HKDF-SHA256(RK.private, salt=∅, info="epo:local-kek:v1")
       ▼
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Local KEK (Key Encryption Key, 256-bit)                              │
 │  Purpose: Wrap (encrypt) all locally stored secret material           │
 └───────────────────────────────────────────────────────────────────────┘
       │
       ├── AES-256-KW(Local KEK) → wraps IK_conv (per-conversation key)
       │   Each conversation has one IK_conv:
       │   IK_conv = HKDF(Local KEK,
       │                  salt = SHA-256(conversation_id_utf8),
       │                  info = "epo:implicit-chat:v1")
       │   Used for: Public Room symmetric encryption OR
       │             Sovereign Room Double Ratchet seed
       │
       ├── AES-256-KW(Local KEK) → wraps TOTP Secret
       │   Enables TOTP recovery without network access
       │
       └── AES-256-KW(Local KEK) → wraps OAuth2 tokens
             (Google Drive / OneDrive AccessToken + RefreshToken)

       │
       │  HKDF-SHA256(RK.private, salt=∅, info="epo:backup-key:v1")
       ▼
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Backup Encryption Key (BEK, AES-256-GCM key)                        │
 │  Purpose: Encrypt .epbak backup files                                 │
 │  Critical: Completely independent of ECAS password.                   │
 │            ECAS server compromise does NOT expose backups.            │
 └───────────────────────────────────────────────────────────────────────┘

       │
       │  HKDF-SHA256(RK.private, salt=∅, info="epo:totp-recovery:v1")
       ▼
 ┌───────────────────────────────────────────────────────────────────────┐
 │  TOTP Recovery Credential                                             │
 │  Purpose: Prove Recovery Key ownership to ECAS to trigger TOTP reset │
 │           Prevents permanent account lockout when TOTP app is lost    │
 └───────────────────────────────────────────────────────────────────────┘

       │
       │  RK.private used directly for Ed25519 signing
       ▼
 ┌───────────────────────────────────────────────────────────────────────┐
 │  Migration Tombstone Signature                                        │
 │  Purpose: Sign server migration announcements                         │
 │           Contacts verify with RK.public to confirm "still me"       │
 └───────────────────────────────────────────────────────────────────────┘

─────────── Server Account Credentials (Layer 1 scope; no derivation from RK) ───────────

 ┌───────────────────────────────────────────────────────────────────────┐
 │  ECAS Account Password (user-chosen passphrase)                       │
 │  → Argon2id(password, server_salt, m=65536, t=3, p=4) → stored hash  │
 │  → Used only for ECAS server-side login verification                  │
 │  → Has ZERO cryptographic relationship with Recovery Key              │
 └───────────────────────────────────────────────────────────────────────┘

 ┌───────────────────────────────────────────────────────────────────────┐
 │  TOTP Secret (server side)                                            │
 │  → Stored in ECAS for TOTP code validation                            │
 │  → Has ZERO cryptographic relationship with Recovery Key              │
 │    (Exine also stores a local copy, encrypted by Local KEK,          │
 │     for self-service TOTP app re-registration)                        │
 └───────────────────────────────────────────────────────────────────────┘

─────────── Sovereign Room Encryption (Double Ratchet, signal protocol) ───────────

 ┌───────────────────────────────────────────────────────────────────────┐
 │  Device Identity Key (Ed25519)                                        │
 │  Source: HKDF(IK_conv, info="epo:identity-sign:v1") OR generated     │
 │  Purpose: X3DH initial handshake; Double Ratchet ongoing              │
 │  Scope:   Per-device, revocable                                       │
 └───────────────────────────────────────────────────────────────────────┘
       │
       └── X3DH(initiator Identity Key, responder Identity Key)
               → Session Root Key
                     → Double Ratchet (per-message unique key derivation)

─────────── Search Escrow Key (optional, user-controlled consent) ─────────────────

 SEK_conv = HKDF(IK_conv, salt=ServerEscrowSalt, info="epo:escrow:v1")
 Uploaded to Syncelium only with explicit user consent.
 Syncelium holding SEK_conv can match search queries, but
 CANNOT independently decrypt messages — only ciphertext blobs
 are returned; final decryption always occurs in Exine Wasm.
```

### 5.2 Cryptographic Algorithm Parameter Table

| Use Case | Algorithm | Mandatory Parameters | Status |
|----------|-----------|---------------------|--------|
| Recovery Key generation | Ed25519 | 256-bit random private key | **V7 REQUIRED** |
| ECAS password hash | Argon2id | m=65536, t=3, p=4, tagLen=32 | Inherited |
| 2nd-Tier Password verifier | Argon2id | m=65536, t=3, p=4, tagLen=32 (independent per-account salt, separate from ECAS password hash) | **V7.1 NEW** |
| Sub-key derivation | HKDF-SHA256 | RFC 5869; domain-separated `info` strings mandatory | Inherited |
| Local symmetric encryption | AES-256-GCM | 96-bit random nonce, 128-bit auth tag | Inherited |
| Key wrapping | AES-256-KW | RFC 3394 | Inherited |
| Sovereign initial handshake | X3DH (Curve25519) | Signal Protocol specification | Inherited |
| Ongoing message encryption | Double Ratchet | HKDF-SHA256 as KDF-Chain | Inherited |
| Signing (Migration, Revocation) | Ed25519 | RFC 8032 | **V7 REQUIRED** |
| Integrity hashing | SHA-256 / SHA-384 | Context-appropriate | Inherited |
| TOTP | RFC 6238 TOTP | HMAC-SHA256, 30s, 6-digit | **V7 REQUIRED** |
| Backup file encryption | AES-256-GCM | 96-bit nonce + 32-byte random salt | **V7 REQUIRED** |
| Backup compression | GZIP | Level 6 | **V7 REQUIRED** |
| Trust Certificate signing | EdDSA JWT | RFC 8037 | **V7 REQUIRED** |

**Hard prohibitions**:
- ❌ `PBKDF2` — insufficient memory hardness; never substitute for Argon2id
- ❌ `bcrypt` — inadequate memory hardness for modern threat models
- ❌ `SHA-256(passphrase)` — direct hashing without KDF
- ❌ HKDF calls without `info` parameter — causes key usage confusion
- ❌ Raw key material crossing the Wasm Worker ↔ Main Thread boundary

### 5.3 HKDF Domain Separation Constants `[V7-NEW]`

The following `info` strings are the **ONLY** valid HKDF domain separators in ECCP V7. All implementations MUST use these exact byte sequences. Any deviation causes key derivation mismatch and **permanent data loss**.

| `info` string | Purpose | Defined in |
|---|---|---|
| `"epo:local-kek:v1"` | Local Key Encryption Key (wraps all local IK_conv) | §5.1 |
| `"epo:backup-key:v1"` | Backup Encryption Key (BEK) for `.epbak` files | §5.1 |
| `"epo:totp-recovery:v1"` | TOTP Recovery Credential (Layer 2 aids Layer 1) | §4.3 |
| `"epo:implicit-chat:v1"` | Per-conversation Implicit Key (IK_conv) | §5.1 |
| `"epo:escrow:v1"` | Search Escrow Key (SEK_conv) | §5.1 |
| `"epo:identity-sign:v1"` | Device Identity Signing Key | §5.1 |
| `"epo:device-seal:v1"` | Device Seal Key (local data-at-rest encryption) | §7.1 |
| `"epo:key-healing:v1"` | Key Healing post-device-revocation | §9.1 |
| `"epo:keystore-transfer:v1"` | ECDH Keystore Bundle encryption (device-to-device) | §16 |

> **Hard prohibition**: No HKDF call without an `info` parameter from this table. Any new `info` string requires a V7.x amendment.

---

## § 6 — Key Lifecycle and Rotation Policy `[INHERITED]`

### 6.1 Key Lifecycle Table

| Key Type | Normal Rotation | Emergency Trigger | Rotation Mechanism |
|----------|----------------|-------------------|-------------------|
| Recovery Key | User-initiated | Suspected compromise | Generate new Ed25519 pair; distribute new DID; issue Migration Tombstone |
| Local KEK | With Recovery Key | — | Re-derive via HKDF; re-wrap all IK_conv |
| ECAS Password | User-initiated | Suspected breach | Argon2id re-hash; notify all active devices |
| Device Identity Key | At device deregistration | Device revocation event | Revoke old public key; Syncelium updates revocation list |
| IK_conv | Every 30 days | Related device revocation | New IK derived; old IK **retained** for historical ciphertext decryption |
| SEK_conv | With IK_conv | User revokes escrow consent | Stop uploading new SEK; Syncelium marks old SEK expired |
| Public Room Key (PRK) | None (event-driven) | Member leaves / admin force | New PRK generated and distributed to all online members |

**Rotation window protocol**: After a rotation event is published, the old key remains valid until Syncelium confirms all online members have received the new key. Maximum window: 60 seconds. After window expiry, old key is invalidated. During window, EpoCryptoMachine attempts decryption with both old and new keys.

**Rotation window confirmation strategy** `[V7-NEW]`:
- After broadcast, Syncelium tracks per-member acknowledgment via `ec.key_rotation_ack`.
- 60-second hard deadline: old key invalidated regardless of ack count.
- Members who missed the new key during window → on next message receive `DECRYPTION_KEY_MISSING` → send `ec.key_request` → receive new IK_conv. This is the graceful degradation path, not a failure.

### 6.2 Rotation Mutual Exclusion Protocol `[V7-NEW]`

All key rotation operations on a given `conversation_id` MUST be serialized using a distributed lock:

```
Lock key:    "ecas:rotation_lock:{conversation_id}"
Lock TTL:    300 seconds (5 minutes)
Lock holder: "healing:{revocation_epoch}" or "scheduled:{timestamp}"

Acquisition priority:
  1. Key Healing (emergency) → priority OVERRIDE
     If lock held by scheduler → scheduler's in-progress rotation
     is ABORTED and RE-QUEUED for next cycle.
  2. Key Rotation Scheduler (periodic) → priority NORMAL
     If lock held by healing → SKIP this conversation in current cycle.

After lock acquisition, the holder MUST:
  a. Re-read the current IK_conv from database (prevent stale state)
  b. Perform derivation based on current state
  c. Broadcast ec.key_rotation
  d. Release lock ONLY after all online members confirm OR 60s window expires
```

---

## § 7 — EpoCryptoMachine V3

### 7.1 Architecture `[INHERITED]`

```
EpoCryptoMachine V3 — Wasm Worker Pool Architecture

Main Thread
│
└── CryptoProxy V3 (TypeScript shim)
    │   Receives task requests from UI layer
    │   Routes tasks by priority
    │   Returns results via Promise resolution
    │
    ├── Priority Queue P0  [Target latency: < 50ms]
    │   Tasks: Send/receive message encrypt/decrypt,
    │          TOTP code generation,
    │          Trust Certificate JWT verification,
    │          Wasm integrity self-check
    │   Assigned: Worker-0 (EXCLUSIVE — no P1/P2 spillover)
    │
    ├── Priority Queue P1  [Target latency: < 500ms per 100 messages]
    │   Tasks: Historical message batch decryption,
    │          Backup file integrity verification,
    │          Scroll-triggered history load
    │   Assigned: Worker-1 (P0 overflow + P1)
    │
    └── Priority Queue P2  [No hard latency requirement]
        Tasks: Recovery Key generation,
               BEK / TOTP Recovery Credential derivation,
               Backup file encrypt / decrypt,
               Migration Tombstone sign,
               Escrow Key upload,
               CRL signature verification,
               Offline index construction
        Assigned: Worker-2 (P1 overflow + P2)

SharedArrayBuffer Ring Buffer (lock-free SPSC per Worker)

[V7.1-FIX] 任务分发架构声明：
  P0/P1/P2 三个优先级队列分别静态绑定至 Worker-0/Worker-1/Worker-2，
  每个 Worker 使用独立的 SharedArrayBuffer SPSC 无锁环形缓冲区
  （Single-Producer = 主线程，Single-Consumer = 该 Worker），
  Worker 之间无共享可变状态，无跨 Worker 争用的同步原语。

Critical security constraints:
  ✓ Recovery Key private key NEVER crosses Worker boundaries
  ✓ All Recovery Key operations execute exclusively in P2 Worker
  ✓ Intermediate key material cleared from Worker memory immediately after use
  ✓ Main thread receives ONLY operation results (encrypted blobs),
    never raw key material
```

### 7.2 Task Message Interface `[INHERITED]`

```typescript
// Tasks are dispatched via CryptoProxy. Raw key bytes are NEVER in the payload.
interface CryptoTask {
  id:             string;             // UUID — links Promise resolve/reject
  priority:       0 | 1 | 2;         // Maps to P0/P1/P2 queue
  type:
    | 'encrypt'
    | 'decrypt'
    | 'sign'
    | 'verify'
    | 'derive_implicit_key'
    | 'wrap_keystore'
    | 'unwrap_keystore'
    | 'ratchet_encrypt'
    | 'ratchet_decrypt'
    | 'integrity_check'
    | 'generate_recovery_key'         // V7 addition
    | 'derive_backup_key'             // V7 addition
    | 'sign_migration_tombstone'      // V7 addition
    | 'verify_trust_cert'             // V7 addition
    | 'generate_totp'                 // V7 addition
    | 'encrypt_backup'                // V7 addition
    | 'decrypt_backup';               // V7 addition
  payload:        ArrayBuffer;
  keyRef:         string;             // ID into local Keystore — NEVER raw key bytes
  roomId?:        string;
  conversationId?: string;
  nonce?:         Uint8Array;         // AES-GCM nonce when applicable
}

interface CryptoResult {
  id:         string;
  success:    boolean;
  output?:    ArrayBuffer;
  error?:     CryptoErrorCode;
  latencyMs?: number;                 // For performance telemetry
}
```

### 7.3 Worker Health and Recovery `[V7.1-CHANGE]`

```
Health check: Ping/pong every 10 seconds per Worker.
  If Worker fails to respond within 5 seconds:
    1. Immediately transfer all P0 tasks from failed Worker to spare
    2. Terminate the unresponsive Worker
    3. Spawn replacement Worker
    4. Log WORKER_CRASH event to ChronoSpect audit chain

If ALL Workers fail simultaneously:
  → Block all cryptographic operations
  → Display full-screen: "Crypto engine unavailable — please refresh"
  → Attempt auto-restart (max 2 attempts)
```

**Memory Pressure Probe** `[V7.1-NEW]`:

Under `hardware_profile: constrained`, P2 memory-intensive tasks MUST pre-flight check available memory before proceeding. This complements §12.4.3's 128 MB mandatory Wasm Worker heap cap by preemptively detecting memory pressure before allocation failure.

```
Pre-flight memory probe protocol:

  Trigger: Before any P2 task that allocates a contiguous buffer
           ≥ chunk_size (see §12.4.3 restore chunk sizes):
             constrained:  5 MB
             standard:     10 MB
             performance:  25 MB

  Probe procedure:
    1. Attempt: probe_buffer = new ArrayBuffer(chunk_size)
    2. Timeout: 500ms maximum for allocation to succeed
    3. On success:
       → Release probe_buffer immediately (set to null, allow GC)
       → Proceed with the P2 task using the validated chunk_size
    4. On failure (allocation throws or exceeds 500ms timeout):
       → Log: MEMORY_PRESSURE_DEGRADED { hardware_profile, chunk_size,
              task_type }
       → Degrade to chunked streaming mode:
         • Use the same chunk sizes from §12.4.3 restore parameters
           (constrained: 5 MB, standard: 10 MB, performance: 25 MB)
         • Apply the same idle pauses between chunks
           (constrained: 500ms, standard: 200ms, performance: 50ms)
         • Process data in sequential chunks instead of loading
           the full buffer into memory

  Rationale: Mobile Safari (WebKit) enforces rigid per-tab Wasm memory
  limits. Exceeding them triggers silent OS page eviction with no
  catchable JavaScript exception. The probe detects impending pressure
  at a safe buffer size and degrades gracefully instead of crashing.
  This is a complementary defense to the §12.4.3 128 MB mandatory cap —
  the cap prevents over-allocation at configuration time; the probe
  detects runtime pressure from competing memory consumers (other tabs,
  OS background tasks).
```

### 7.4 Wasm Binary Integrity Protection `[INHERITED]`

`[V7.1-FIX]` 若 `custom_trust_roots.json` 不存在，或文件存在但未定义 `sri_policy` 字段，默认值为 `network_required`。仅当 `mode` 解析为 `exclusive` 且 `sri_policy` 被显式设置为 `build_time_only` 时，跳过网络哈希校验。

```
Build phase (CI):
  WASM_HASH=$(openssl dgst -sha384 -binary epo-crypto.wasm | openssl base64 -A)
  echo "sha384-${WASM_HASH}" > epo-crypto.wasm.sri
  # Inject into index.html and CSP headers
  # CI gate: Wasm file changes without .sri update → blocked merge

Deployment (HTML + CSP):
  <script
    type="module"
    src="/assets/epo-crypto.wasm.js"
    integrity="sha384-<BUILD_TIME_HASH>"
    crossorigin="anonymous">
  </script>

  Content-Security-Policy:
    default-src 'self';
    script-src 'self' 'sha384-<HASH>';
    wasm-src 'self';
    require-sri-for script wasm;
    object-src 'none';
    base-uri 'self';

[V7.1-FIX] sri_policy 默认值规则（权威定义在 §3.5 sri_policy 字段）：
  若 custom_trust_roots.json 不存在，或文件存在但未定义 sri_policy 字段，
  默认值为 network_required。仅当 mode 解析为 exclusive 且 sri_policy
  被显式设置为 build_time_only 时，跳过网络哈希校验（即不调用 /api/wasm-hash）。

Runtime (EpoCryptoMachine init — first operation executed):
  async function initEpoCryptoMachine(): Promise<void> {
    const wasmBuffer = await fetchWasmBinary('/assets/epo-crypto.wasm');
    const sriPolicy  = resolveSriPolicy(); // §3.5 sri_policy resolution

    // Step 1: HTML inline SRI check (always executed, protected by CSP)
    //         Build-time hash is embedded in <script integrity="sha384-..."> tag;
    //         the browser enforces this before wasmBuffer is available.

    // Step 2: Runtime network verification — conditional on sri_policy [V7.1-FIX]
    if (sriPolicy === 'network_required') {
      // Defense against CSP bypass: fetch expected hash from independent origin
      const actualHash   = await crypto.subtle.digest('SHA-256', wasmBuffer);
      const expectedHash = await fetchExpectedHash('/api/wasm-hash');
      // Note: /api/wasm-hash MUST be served from a different origin than
      //       the Wasm file itself (independent CDN preferred)

      if (!bufferEqual(actualHash, hexToBuffer(expectedHash))) {
        throw new CryptoError('WASM_INTEGRITY_FAIL');
        // → Full-screen non-dismissible block
        // → Audit event logged to ChronoSpect
      }
    }
    // sri_policy === 'build_time_only':
    //   No /api/wasm-hash network request. Integrity relies solely on
    //   HTML inline SRI + CSP require-sri-for. This is sufficient for
    //   exclusive-mode forks that cannot or choose not to operate an
    //   independent hash verification endpoint. See §3.5 for policy
    //   resolution rules.

    await spawnWorkerPool(3);
  }
```

### 7.5 Error Code and Handling Matrix `[INHERITED]`

| Error Code | Meaning | UI Behavior | Background Action |
|------------|---------|-------------|-------------------|
| `DECRYPTION_KEY_MISSING` | Key not present locally | "🔒 This message is encrypted — key unavailable" | Send `ec.key_request`; retry max 3 times with 60s timeout |
| `DECRYPTION_KEY_MISMATCH` | Key mismatch (corrupted / revoked device) | "⚠️ Message corrupted or from a revoked device" | Mark as `QUARANTINED`; no retry |
| `WORKER_TIMEOUT` | Worker unresponsive > 5s | Message bubble in loading state (max 10s) | Restart Worker; re-queue task |
| `RATCHET_OUT_OF_SYNC` | Double Ratchet state diverged | "🔄 Encryption handshake failed — re-syncing..." | Initiate `ec.ratchet_reset` |
| `WASM_INTEGRITY_FAIL` | Wasm hash mismatch | ❗ **Full-screen non-dismissible block** | Block all crypto; log security event; require manual refresh |
| `CRYPTO_ENGINE_UNAVAILABLE` | All Workers failed | Full-screen: "Crypto engine unavailable — refresh" | Auto-restart engine (max 2 attempts) |
| `KEY_ROTATION_IN_PROGRESS` | Active key rotation underway | Send button: loading state | Queue task for retry after rotation completes |

---

## § 8 — Sync Protocol: EpoSync SSE Adapter `[INHERITED]`

### 8.1 Architecture Rationale `[V7-FIX: clarifying the V5 design]`

> **V7-FIX**: The 30–60 second synchronization delay observed in earlier phases is an **architectural** issue, not a configuration issue. Long-polling (`/v3/sync`) degrades under high message volume, large state events, and network instability. No Syncelium configuration change can permanently resolve this. The correct architectural fix is to introduce an SSE (Server-Sent Events) adapter layer.

```
Exine SSE Client
      ↕ SSE (persistent HTTP, text/event-stream)
EpoSync Adapter (Nginx extension or independent microservice)
      ↕ Long-poll (server-to-server; internal network latency acceptable)
Syncelium Core
```

**How it works**:
1. EpoSync Adapter maintains a persistent long-poll connection to Syncelium (server-to-server; high internal latency acceptable)
2. When sync results arrive, EpoSync splits `events[]` into individual SSE `data:` pushes
3. Exine client maintains a single SSE connection — no repeated TCP/TLS handshakes
4. Heartbeat: server sends `: ping` comment line every 15s to keep connection alive

### 8.2 Exine SSE Client Specification `[INHERITED]`

```typescript
// Reconnection: exponential backoff with jitter
const BACKOFF = {
  initialMs:    500,
  maxMs:        30_000,
  multiplier:   2,
  jitterFactor: 0.3
};

// State recovery: reconnect with since_token
const eventSource = new EventSource(
  `/eposync/v1/stream?since=${lastSinceToken}`,
  { withCredentials: true }
);

// Heartbeat watchdog: 30s without any event → force disconnect + reconnect
```

### 8.3 Event Filter Specification `[INHERITED]`

```json
{
  "room": {
    "timeline": {
      "limit": 50,
      "types": [
        "m.room.message",
        "m.room.encrypted",
        "ec.key_rotation",
        "ec.device_verify",
        "ec.ratchet_reset"
      ]
    },
    "state": {
      "types": [
        "m.room.member",
        "m.room.create",
        "m.room.power_levels",
        "ec.room_tier",
        "ec.compliance_status"
      ],
      "lazy_load_members": true
    },
    "ephemeral": {
      "types": ["m.typing"]
    }
  },
  "presence":     { "not_types": ["*"] },
  "account_data": { "not_types": ["*"] }
}
```

> `lazy_load_members: true` is the single highest-impact optimization for large Public Rooms (1000+ members): reduces State event payload by 70–90%. Can be deployed immediately without any architecture change.

---

## § 9 — Device Revocation Protocol `[INHERITED]`

### 9.1 Revocation Flow

```
Trusted Device A revokes Device B:

Step 1: POST /ecas/v1/revoke_device
  {
    "target_device_id": "<device_B_id>",
    "signed_by_device": "<device_A_id>",
    "signature": "<Ed25519 sign by Device A Identity Key>"
  }

Step 2: ECAS adds Device B Identity Key to server revocation list
  → Immediate local effect
  → Async broadcast to all federated allowlist servers (30s timeout)

Step 3: Key Healing
  → Re-derive all IK_conv that involved Device B
     (new salt = SHA-256(old_salt || revocation_epoch))
  → Broadcast ec.key_rotation to all Sovereign Rooms
  → Public Rooms: rotate PRK if Device B participated

Step 4: Device B attempts next /sync
  → ECAS returns HTTP 401: { "errcode": "EC_DEVICE_REVOKED" }
  → Device B Exine enters read-only mode
    (user can decrypt old messages; cannot send new messages)
```

**Important**: After revocation, Device B retains its previously received Double Ratchet session state and can still read already-received messages. This is **intentional design**, not a bug — consistent with ECCP's core principle that data is only lost if the ciphertext is physically destroyed or the key is permanently forgotten. Device B's revocation prevents new message reception and sending only.

---

## § 10 — Federation Trust Model `[INHERITED]`

### 10.1 Server Identity Key

Each Syncelium instance generates an Ed25519 server identity key pair at initialization:
- **Private key**: Environment variable only; never transmitted; rotated annually
- **Public key**: Published at `GET /.well-known/epo-federation` (JWK Set format)

```json
{
  "federation_version": "1.0",
  "server_name": "server.example.com",
  "keys": {
    "ed25519:server-identity-v1": {
      "key": "base64url_public_key"
    }
  },
  "capabilities": ["federation_search"],
  "rate_limits": { "federation_search": 100 }
}
```

### 10.2 Federation Request JWT `[INHERITED]`

Every federated search request must carry a server-signed JWT:

```json
{
  "header": { "alg": "EdDSA", "kid": "ed25519:server-identity-v1" },
  "payload": {
    "iss":        "https://server-b.example.com",
    "aud":        "https://server-a.example.com",
    "iat":        1700000000,
    "exp":        1700000060,     // max: iat + 60s
    "jti":        "uuid-v4",      // unique request ID; prevents replay
    "epo_claim":  "federation_search_proxy",
    "query_hash": "sha256_hex_of_search_query"
  }
}
```

**Server-side validation checklist** (all 6 must pass; any failure → reject):
1. JWT signature valid (use public key from requester's `.well-known/epo-federation`)
2. `exp - iat ≤ 60` seconds
3. `jti` NOT in the past-60s consumed-nonce list (replay prevention)
4. `iss` in this server's federation allowlist
5. `aud` matches this server's `server_name`
6. Actual query SHA-256 matches `query_hash` (prevents JWT reuse for different queries)

### 10.3 Federation Allowlist Configuration `[INHERITED]`

```yaml
# federation_allowlist.yaml
policy:
  default: "deny"  # All unlisted servers are denied

servers:
  - domain: "partner.example.com"
    fingerprint: "sha256:base64_of_public_key"   # Prevents MITM
    permissions:
      - "federation_search"
    rate_limit_per_minute: 100
    suspended: false
```

Rate limit exceeded: `HTTP 429 Too Many Requests` + `Retry-After` header.
Three consecutive rate limit violations → 1-hour auto-ban → ChronoSpect audit event logged.

### 10.4 Federated Escrow Search Flow `[INHERITED]`

```
User B on Server-2 searches for conversation with User A on Server-1

Server-2                                         Server-1
    │                                                │
    │── Federated search JWT (signed) ──────────────→│
    │                                                │
    │                          Server-1 uses SEK_conv
    │                          to match search query
    │                          against encrypted index
    │                                                │
    │←── ONLY: ciphertext blob of matching messages ─│
    │   (Server-1 NEVER returns plaintext)           │
    │                                                │
    │ Delivers ciphertext blob to User B             │
    │                                                │
    User B's Exine Wasm decrypts locally
    with User B's own IK_conv

Key property: Server-1 never sees User B's plaintext.
              Server-2 never sees the decrypted result of its own search.
               Plaintext is only reconstructed inside the requesting user's Wasm.

 Escrow key state check [V7-NEW]:
   Before executing search with SEK_conv, Syncelium MUST verify:
     SEK_conv.status != "expired"
   If expired → HTTP 410 Gone:
     { "errcode": "EC_ESCROW_REVOKED", "message": "Escrow consent revoked" }
   Log: FEDERATION_SEARCH_DENIED with deny_reason: "escrow_revoked"
```

---

## § 11 — Invitation Link Security `[INHERITED]`

### 11.1 Invitation JWT Structure

```json
{
  "header": {
    "alg": "EdDSA",
    "kid": "room-admin-identity-key"
  },
  "payload": {
    "iss":          "admin_identity_key_fingerprint",
    "aud":          "https://server.example.com/sovereign/join",
    "sub":          "!roomId:server.example.com",
    "iat":          1700000000,
    "exp":          1700086400,     // Default 24h; admin-configurable (1h–7d)
    "jti":          "uuid-v4",      // Single-use nonce; server consumes on use
    "max_uses":     1,              // Configurable 1–50 for group invites
    "invitee_hint": "user@domain"   // Optional: restrict to matching MXID prefix
  }
}
```

### 11.2 Server Validation (Atomic) `[INHERITED]`

```
1. Verify JWT signature (admin's Identity Key)
2. Verify exp not expired
3. Verify jti NOT in consumed-nonce table
4. Verify max_uses counter > 0
5. If invitee_hint present: verify requesting user MXID matches
   ↓
   Atomic database transaction:
   - Add jti to consumed-nonce table
   - Decrement max_uses counter
   - Issue JOIN event to Linear Silo
```

**Link compromise mitigations**:
- Default validity ≤ 24 hours
- Admin can revoke any `jti` via ChronoSpect panel
- `max_uses=1` links cannot be replayed after first use (first-come, first-served)
- High-security option: link carries a one-time ECDH pre-key for Keystore Bundle encryption during join

---

## § 12 — ChronoSpect Governance

### 12.1 Compliance Mechanisms `[INHERITED]`

```
Read-Only Exile flow:
  ChronoSpect admin mandates SEK_conv submission
        │
        ▼ (user refuses)
  Syncelium interceptor blocks POST to Sovereign send endpoint
        │
        ├── User CAN still:
        │     • Receive and read existing messages
        │     • Pull historical ciphertext
        │     • Interact with Primer (!primer) bot
        │     • Interact with designated AI hub
        │
        └── User CANNOT:
              • Send new messages to any channel
              • Join new Sovereign Rooms

Design intent: Exile is a compliance tool, not a data confiscation mechanism.
The user's right to their own historical ciphertext is never revoked.
```

### 12.2 Tamper-Evident Audit Chain `[INHERITED]`

```typescript
interface AuditEvent {
  seq:        number;             // Monotonically increasing; never reset
  timestamp:  string;             // ISO 8601 UTC
  event_type: AuditEventType;
  actor:      string;             // Executor Identity Key fingerprint
  subject:    string;             // Affected entity (user / room / device ID)
  metadata:   Record<string, unknown>; // Event-specific fields
  prev_hash:  string;             // SHA-256(JSON.stringify(previous_event))
                                  // Genesis event: prev_hash = "genesis"
  signature:  string;             // Ed25519 sign by actor key (signs all above fields)
}
```

**Storage requirements**:
- Append-only database table (no UPDATE or DELETE permissions for audit role)
- Integrity verification: re-compute the full `prev_hash` chain at any time
- Optional: publish periodic chain anchor hashes to a public transparency log

### 12.2A Hourly Merkle Anchor Checkpoint `[V7.1-NEW]`

> Used by `governance_profile: lightweight_batch` (§12.4.1) as the integrity mechanism replacing per-row `prev_hash` chaining.

```
A background worker runs once per hour (configurable via batch_interval_seconds):

1. Collect all buffered audit events since last checkpoint
2. Compute a Merkle tree over the batch:
     leaf_i = SHA-256(JSON.stringify(event_i))
     root   = MerkleRoot(leaf_0, leaf_1, ..., leaf_N)
3. Sign the anchor:
     anchor = {
       "checkpoint_seq":  <monotonic checkpoint counter>,
       "event_count":     N,
       "merkle_root":     "<hex>",
       "prev_anchor_hash": "<SHA-256 of previous anchor>",
       "timestamp":       "<ISO 8601 UTC>",
       "signature":       "<Ed25519 by Syncelium server identity key>"
     }
4. Write anchor to audit database (same table, event_type = MERKLE_ANCHOR)
5. Persist rolling_hash = SHA-256(anchor) to 32-byte anchor file
   (used for chain continuity across restarts and profile transitions)
```

### 12.3 Audit Event Catalogue `[V7.1-CHANGE: added GOVERNANCE_PROFILE_CHANGE, MERKLE_ANCHOR, ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT, ADMIN_TCR_CIRCUITBREAKER_OVERRIDE]`

| Event Type | Trigger | Recorded Fields |
|-----------|---------|-----------------|
| `ADMIN_EXILE` | User exiled | actor, subject_user, room_id |
| `ADMIN_EXILE_LIFT` | Exile lifted | actor, subject_user |
| `ADMIN_FORCE_E2EE` | Force E2EE on Public Room | actor, room_id |
| `ADMIN_HISTORY_INVISIBLE` | Toggle history visibility | actor, room_id, new_state |
| `ADMIN_ESCROW_DEMAND` | Escrow key demanded | actor, subject_user, deadline |
| `ADMIN_ESCROW_REVOKE` | Escrow access revoked | actor, subject_user |
| `DEVICE_REVOCATION` | Device revoked | actor_device, revoked_device_id |
| `KEY_ROTATION_BROADCAST` | Recovery Key reset broadcast | subject_user, rooms_affected_count |
| `FEDERATION_SEARCH_EXEC` | Federated search executed | requester_server, query_hash, result_count |
| `FEDERATION_SEARCH_DENIED` | Federated search rejected | requester_server, deny_reason |
| `ROOM_MIGRATION_INITIATED` | Public→Sovereign migration | actor, old_room_id, new_room_id |
| `WASM_INTEGRITY_FAIL` | Client Wasm hash mismatch | device_id, reported_hash, expected_hash |
| `GOVERNANCE_PROFILE_CHANGE` | governance_profile value changed | old_profile, new_profile, actor | `[V7.1-NEW]` |
| `MERKLE_ANCHOR` | Hourly checkpoint (lightweight_batch mode) | checkpoint_seq, event_count, merkle_root | `[V7.1-NEW]` |
| `ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT` | Completion of a §4.7 TCR recovery | subject_user, new_DID, vouching_contact_DIDs, request_id | `[V7.1-NEW]` |
| `ADMIN_TCR_CIRCUITBREAKER_OVERRIDE` | Operator manually lifts a §4.7 recovery-chain circuit-breaker freeze | actor, subject_user, chain_id, justification_note | `[V7.1-NEW]` |


### 12.4 Orthogonal Configuration Axes `[V7.1-NEW]`

ECCP v7.1 introduces a three-axis configuration framework that allows node operators and client users to independently tune governance overhead, security posture, and hardware resource budgets. These axes implement Principle 5 (Operational Sovereignty, §1.2).

```
╔══════════════════════════════════════════════════════════════════════════╗
║        ECCP v7.1 — Orthogonal Configuration Axes                        ║
╚══════════════════════════════════════════════════════════════════════════╝

  Axis A                  Axis B                  Axis C
  governance_profile      security_posture        hardware_profile
  ────────────────        ────────────────        ────────────────
  What it controls:       What it controls:       What it controls:
  ChronoSpect audit       Protocol behavior       Resource budgets
  chain write method,     hardening — Chaff       and degradation
  compliance record       push frequency,         thresholds — Wasm
  depth                   key rotation            Worker count,
                          density, pairing        backup scheduling,
                          confirmation            thermal throttling
                          strength

  Values:                 Values:                 Values:
  zero_audit              standard                constrained
  lightweight_batch       elevated                standard
  full_compliance                                 performance

  Scope:                  Scope:                  Scope:
  Server-side             Both client             Both client
  (syncelium.yaml)        and server              and server
```

#### 12.4.1 Axis A — Governance Profile (`governance_profile`)

Controls ChronoSpect audit chain write behavior. Configured in `syncelium.yaml`.

```yaml
# syncelium.yaml
chronospect:
  governance_profile: "lightweight_batch"    # zero_audit | lightweight_batch | full_compliance
  batch_interval_seconds: 3600              # only used in lightweight_batch mode
```

| Profile | Audit Chain Behavior | Write IOPS | Target Environment |
|---------|---------------------|------------|-------------------|
| `zero_audit` | 逐消息/逐请求审计日志写入完全禁用。五类高风险管理事件（GOVERNANCE_PROFILE_CHANGE / ADMIN_FORCE_E2EE / DEVICE_REVOCATION / ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT / ADMIN_TCR_CIRCUITBREAKER_OVERRIDE）通过独立的最小取证日志文件记录，不计入此处的『zero』承诺，详见下文最小取证日志小节与 AC-GP-03。`[V7.1-FIX]` | Near-zero (5 event types only) | Private personal NAS, single-user instances |
| `lightweight_batch` | Per-row `prev_hash` chaining disabled. Events buffered in memory; committed via standard async inserts. Background worker generates **Hourly Merkle Anchor Checkpoint** (§12.2A). On shutdown, current rolling hash is persisted in a 32-byte anchor file for chain continuity on restart. | ~85% reduction vs full_compliance (待实测验证) | Community servers, small-to-medium organizations |
| `full_compliance` | Full canonical enforcement. Strict `INSERT ONLY` database permissions, immediate per-row `prev_hash` chaining, synchronous cryptographic verification per event. | Highest | Financial institutions, enterprise deployments, official EpoCanvas nodes |

**Minimal Forensic Log (`zero_audit` mode)** `[V7.1-NEW]`:

Even under `zero_audit`, the following five event types MUST be recorded:

```
File: minimal_forensic_log.jsonl (append-only, local filesystem)
Location: Syncelium data directory (configurable)

Recorded events:
  1. GOVERNANCE_PROFILE_CHANGE — profile transition traceability
  2. ADMIN_FORCE_E2EE — privacy-escalating administrative action
  3. DEVICE_REVOCATION — security-critical credential invalidation
  4. ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT — completion of a §4.7 TCR
     recovery
  5. ADMIN_TCR_CIRCUITBREAKER_OVERRIDE — operator manually lifts a §4.7
     recovery-chain circuit-breaker freeze

Each entry format:
{
  "timestamp":   "<ISO 8601 UTC>",
  "event_type":  "<one of the five above>",
  "actor":       "<actor Identity Key fingerprint>",
  "subject":     "<affected entity>",
  "metadata":    { <event-specific fields> },
  "actor_sig":   "<Ed25519 by the triggering actor's Identity Key — an
                    admin for GOVERNANCE_PROFILE_CHANGE / ADMIN_FORCE_E2EE
                    / DEVICE_REVOCATION / ADMIN_TCR_CIRCUITBREAKER_OVERRIDE;
                    the account owner (on the newly issued key) for
                    ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT>",
  "server_sig":  "<Ed25519 by Syncelium server Identity Key — file-level countersignature>"
}

Signature scheme [V7.1-FIX]:
  Event-level signature (actor_sig):
    由触发该事件的操作者身份密钥签名，确保可归因到具体人（管理员或账号所有者，视事件类型而定，见下）。
    与 full_compliance 模式下审计事件的签名主体保持一致。
    五类事件的操作者定义：
      GOVERNANCE_PROFILE_CHANGE → 发起变更的管理员
      ADMIN_FORCE_E2EE          → 发起强制操作的管理员
      DEVICE_REVOCATION          → 执行吊销操作的管理员（非被吊销设备本身）
      ADMIN_TCR_CIRCUITBREAKER_OVERRIDE → 发起断路器解冻的管理员
      ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT → the account owner identity on
       the NEWLY issued Recovery Key (i.e., the recovering party themselves,
       post-recovery)
  File-level signature (server_sig):
    Syncelium 服务器身份密钥额外对整个日志文件做防篡改封装签名。
    每次 append 新条目后重新计算文件级签名。
    server_sig 提供文件级完整性保护，可检测任意篡改但无法定位篡改位置；如需
    定位篡改位置，需配合外部备份或镜像对比。此设计权衡是为保持 zero_audit
    模式的极低实现复杂度。

Properties:
  ✓ Append-only (no UPDATE/DELETE)
  ✓ Each entry signed by the triggering actor's Identity Key (actor_sig)
    — admin for GOVERNANCE_PROFILE_CHANGE / ADMIN_FORCE_E2EE /
    DEVICE_REVOCATION / ADMIN_TCR_CIRCUITBREAKER_OVERRIDE, account owner
    (new key) for ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT — accountable to
    person in all cases
  ✓ Entire file countersigned by Syncelium server Identity Key (server_sig) — tamper-evident
  ✗ No prev_hash chaining (not connected to the ChronoSpect audit chain)
  ✗ No Merkle anchoring
  → Overhead: negligible (5 event types, all rare operational events)

Rationale: These five events represent irreversible administrative actions
with security or privacy implications. A zero_audit operator who changes
governance profile, forces E2EE on a room, revokes a device, completes a
Trusted Contact Recovery, or manually overrides a TCR circuit-breaker
freeze should have a minimum forensic trail — even if they choose not to
bear the cost of per-message audit logging.
```

> **Open issue**: The legal compliance standing of `minimal_forensic_log.jsonl` as admissible evidence has not been reviewed. See §27 (Open Issues).

**Chain continuity across profile transitions**: When upgrading from `lightweight_batch` to `full_compliance`, the engine reads the persisted 32-byte anchor hash and uses it as the `prev_hash` of the first full-compliance event. This guarantees that the audit chain is cryptographically continuous across profile transitions — the integrity gap is bounded to the checkpoint interval of the prior mode, not the entire lightweight period.

**Audit event for profile changes**: Changing `governance_profile` emits a `GOVERNANCE_PROFILE_CHANGE` audit event (recorded in the appropriate destination per the active profile). This event is signed by the actor's Identity Key, consistent with the §12.2 AuditEvent signature scheme. Under `zero_audit`, this event is additionally captured in `minimal_forensic_log.jsonl` using the actor-signed + server-file-wrapped scheme defined above. `[V7.1-FIX]` Records `old_profile`, `new_profile`, and `timestamp`.

#### 12.4.2 Axis B — Security Posture (`security_posture`)

Controls protocol behavior hardening. Configured per-server in `syncelium.yaml` and per-client in Exine settings.

```yaml
# syncelium.yaml
security:
  security_posture: "standard"    # standard | elevated
```

| Behavior Parameter | `standard` (default) | `elevated` |
|---|---|---|
| Chaff push notifications (§26) | Disabled | Enabled (Poisson λ=0.1/min; 待实测验证 — optimal λ requires A/B testing) |
| IK_conv rotation interval (§6) | 30 days | 7 days |
| New device pairing confirmation (§16) | 6-digit out-of-band code | 6-digit out-of-band code + `.epbak` header `recovery_pubkey_print` verification |
| Sovereign Room daily inbound blind traffic cap (§23) | 50 MB/day per recipient | 20 MB/day per recipient |
| Sovereign Room max encrypted payload size (§23) | 64 KB | 32 KB |
| `token_version_cache_ttl_ms` (§4.3.1) | Configurable (default 0) | **Locked to 0** — non-zero values silently overridden with WARNING log | `[V7.1-NEW]` |
| *Reserved: Hashcash PoW federation handshakes* | *N/A (§27 future work)* | *N/A (§27 future work)* |
| *Reserved: ZKP diagnostic beacons* | *N/A (§27 future work)* | *N/A (§27 future work)* |

**`elevated` posture rationale**: The `elevated` posture increases protocol behavior overhead to raise the economic cost of traffic analysis and abuse attacks. It does NOT use stronger cryptographic algorithms — the Cryptographic Floor Guarantee (§12.4.4) ensures all core primitives are at identical strength regardless of posture. What changes is the frequency, strictness, and redundancy of protocol-level defensive behaviors.

> All numeric values in the `elevated` column are design baselines labeled "待实测验证". Final values require threat model quantification and operational A/B testing.

#### 12.4.3 Axis C — Hardware Profile (`hardware_profile`)

Controls resource budgets and degradation thresholds. Configured per-server and per-client.

```yaml
# syncelium.yaml
hardware:
  hardware_profile: "standard"    # constrained | standard | performance
```

| Resource Parameter | `constrained` | `standard` (default) | `performance` |
|---|---|---|---|
| Wasm Worker pool size (§7) | 2 Workers | 3 Workers | 4 Workers（v7.1 暂定目标值；`spawnWorkerPool()` 硬编码为 3，扩展机制待 v7.2 设计，见下方说明）`[V7.1-FIX]` |
| Wasm Worker heap ceiling (§7) | 128 MB (mandatory cap) | 256 MB (recommended; configurable) | 512 MB (configurable) |
| Backup scheduling (§15) | Weekly full + daily WAL delta; only on WiFi + charging | Weekly full + daily WAL delta | Weekly full + hourly WAL delta |
| Restore chunk size (§7.3, §15) | 5 MB chunks, 500ms idle pauses | 10 MB chunks, 200ms idle pauses | 25 MB chunks, 50ms idle pauses |
| Thermal throttle threshold | 38°C (aggressive) | 42°C | Disabled (server hardware) |
| DAG sliding window default (§13) | 14 days | 30 days | 90 days |
| SLA multiplier (§18) | ×3.0 | ×1.0 (baseline) | ×0.7 |

**`constrained` profile mandatory cap**: The 128 MB Wasm Worker heap ceiling under `constrained` is a **mandatory hard cap**, not a recommendation. Mobile Safari (WebKit) enforces rigid per-tab Wasm memory limits; exceeding them triggers silent OS page eviction with no catchable JavaScript exception. The 128 MB cap is set conservatively below observed WebKit thresholds to prevent unrecoverable silent crashes. See §7.3 for the complementary Memory Pressure Probe defense.

**`performance` profile sanity note**: The `performance` tier assumes desktop-class or server-class hardware significantly exceeding the SRH baseline (§18). Specifically, 4 Workers × 512 MB heap ceiling implies ≥2 GB of Wasm-addressable memory, which requires a machine with ≥8 GB total RAM (accounting for OS, browser, and application overhead). The SRH baseline (≥4 GB RAM) is sized for `standard` profile, not `performance`. Operators configuring `performance` profile on SRH-baseline hardware will experience memory contention; this is not a specification defect.

**Worker 数量锁定说明** `[V7.1-FIX]`: `performance` 档位的 Worker 数量上限暂定为 4，这是基于消费级硬件实践经验（缓存行竞争、内存带宽、移动端散热与电量约束）设定的目标值，而非锁竞争限制——§7.1 的每 Worker 独立 SPSC 无锁队列设计已消除了跨 Worker 争用的同步瓶颈。但当前 §7.4 的 `spawnWorkerPool()` 调用硬编码为 3，尚未读取 `hardware_profile`；2 / 4 Worker 配置下 §7.1 的静态角色绑定方案（P0 专属 Worker-0）应如何扩展尚未定义。具体扩展性上限与调度方案均『待实测验证 / 待 v7.2 设计』，本节不做确定性陈述。

#### 12.4.4 Cryptographic Floor Guarantee `[V7.1-NEW]`

> **This is the inviolable red line of the three-axis framework.**

The following core cryptographic primitives operate at **identical strength** under ALL axis combinations. No axis value, profile preset, or hardware tier is permitted to weaken, substitute, skip, or conditionally downgrade any of these:

| Primitive | Specification | Protected Property |
|-----------|--------------|-------------------|
| X3DH (Curve25519) | Signal Protocol specification | Sovereign Room session establishment |
| Double Ratchet (HKDF-SHA256 KDF-Chain) | Signal Protocol specification | Per-message key derivation, forward secrecy |
| AES-256-GCM (96-bit nonce, 128-bit tag) | NIST SP 800-38D | Symmetric encryption (messages, backups, local keys) |
| Ed25519 (RFC 8032) | — | Signing (Migration Tombstone, Trust Certificate, Audit Chain) |
| Argon2id (m=65536, t=3, p=4) | RFC 9106 | ECAS password hashing |
| HKDF-SHA256 (RFC 5869) | Domain-separated info strings (§5.3) | All sub-key derivation |

**What the axes control is protocol behavior overhead** — audit granularity, Chaff push frequency, backup scheduling cadence, key rotation interval, resource budgets, and degradation thresholds. These are operational parameters that trade resource consumption for defense-in-depth.

**What the axes never control is the mathematical strength of the encryption itself.** A `constrained` hardware profile does not receive weaker encryption; it receives fewer concurrent Workers and less frequent background tasks. An `elevated` security posture does not use "stronger AES" — there is no such thing as "AES-256-GCM but more" — it uses the same AES-256-GCM with more frequent key rotation and additional traffic obfuscation behaviors.

```
Verification rule (CI-enforceable):
  For any combination of (governance_profile, security_posture, hardware_profile):
    → Sovereign Room message encrypted with X3DH + Double Ratchet    ✓ MUST HOLD
    → AES-256-GCM key length = 256 bits                              ✓ MUST HOLD
    → Argon2id parameters ≥ (m=65536, t=3, p=4)                      ✓ MUST HOLD
    → Ed25519 signature on all audit events (if audit is enabled)     ✓ MUST HOLD
    → HKDF info strings from §5.3 table only                         ✓ MUST HOLD

  If any combination causes a crypto primitive to be absent, weakened,
  or substituted → that combination is INVALID and MUST be rejected
  at startup with a fatal configuration error.
```

#### 12.4.5 Orthogonality Matrix

The three axes are pairwise independent. Every combination is valid. No combination implies or requires another axis value.

```
                         governance_profile
                      zero    light    full
                     ┌───────┬────────┬───────┐
  security  standard │  ✓    │   ✓    │  ✓    │
  _posture  elevated │  ✓    │   ✓    │  ✓    │
                     └───────┴────────┴───────┘

  Each cell is valid under any hardware_profile value (constrained / standard / performance).
  Total valid combinations: 3 × 2 × 3 = 18.

  Independence from other system dimensions:
  ┌────────────────────────────────────────────────────────────────────────┐
  │ Trust Certificate tier (OC / DTC / AC / Custom Root / None):          │
  │   Completely independent. An OC server may run zero_audit.            │
  │   A community server with no certificate may run full_compliance.     │
  │                                                                       │
  │ Room routing tier (Public / Sovereign):                                │
  │   Completely independent. Room encryption is determined by room tier,  │
  │   not by configuration axes.                                          │
  │                                                                       │
  │ All three independence relationships are by design, not by accident.  │
  │ Any feature proposal that would create a coupling between an axis     │
  │ value and a trust tier or room tier MUST be rejected or reformulated  │
  │ to preserve orthogonality.                                            │
  └────────────────────────────────────────────────────────────────────────┘

  Cross-axis interaction (not coupling):
  ┌────────────────────────────────────────────────────────────────────────┐
  │ security_posture: elevated locks token_version_cache_ttl_ms to 0.    │
  │ This is an axis controlling a protocol behavior parameter within      │
  │ its defined scope — not a coupling violation. The governance_profile  │
  │ and hardware_profile axes have no influence on this parameter.        │
  └────────────────────────────────────────────────────────────────────────┘
```

#### 12.4.6 Illustrative Presets (Non-Normative)

> **Scope of v7.1**: This version defines the orthogonal axis framework, axis semantics, value ranges, the Cryptographic Floor Guarantee, and the interaction rules between axes. Specific distribution presets that package axis values into turnkey configurations are **out of scope for v7.1** and will be defined as non-normative profiles in v7.2+. The presets below are illustrative examples only and carry no normative weight.

| Preset Name | governance | security | hardware | Typical Scenario |
|-------------|-----------|----------|----------|-----------------|
| Home NAS Personal | `zero_audit` | `standard` | `constrained` | Single-user or family instance on ARM SBC or NAS. Privacy comes from E2EE itself; no audit overhead needed |
| Community Mid-Size | `lightweight_batch` | `standard` | `standard` | 50–500 user community server on a VPS or dedicated host |
| Enterprise Compliance | `full_compliance` | `elevated` | `performance` | Regulated-industry deployment (finance, healthcare) with full audit trail and maximum protocol hardening. This high-intensity combination is colloquially referred to as "deterrence-grade" (`deterrence-grade`) configuration in deployment documentation, but its concrete meaning is defined entirely by the axis values in this table — not by the informal label itself |

---

## § 13 — Room Tier System `[V7.1-CHANGE]`

### 13.1 Public Room `[INHERITED]`

```
Public Room properties:
  Identity:    Public ID
  Routing:     DAG state tree (Syncelium builds and maintains)
  Encryption:  Default: symmetric encryption OR plaintext
               Admin override: force asymmetric E2EE (performance warning required)
  Admin access: Full content visibility (symmetric/plaintext mode)

New member view options (admin-controlled):
  Default:           Pre-join messages show as "encrypted bubble" (key unavailable)
  History Invisible: Pre-join messages entirely hidden at API level
```

### 13.2 Sovereign Room `[INHERITED]`

```
Sovereign Room properties:
  Identity:    No public ID (invite-link only, JWT-secured)
  Routing:     Linear Silo (blind routing; Syncelium cannot index or read)
  Encryption:  Mandatory X3DH initial handshake + Double Ratchet per-message
  Syncelium:   Routes opaque ciphertext blobs only; zero-knowledge

Key guarantee: Even if Syncelium is fully compromised, Sovereign Room
               message content remains inaccessible to the attacker.
```

### 13.3 Public → Sovereign Migration `[V7.1-CHANGE: DAG sliding window + progress UI]`

```
Phase 1: Admin initiates (Day 0)
  Create new empty Sovereign Room (Linear Silo)
  Broadcast ec.migration_notice to old Public Room:
  {
    "new_room_invite_link": "<JWT invite>",
    "deadline":             "ISO 8601 timestamp (default: +7 days)",
    "old_room_fate":        "archive" | "purge"
  }

Phase 2: Member migration window (Days 1–7)
  Members join new Sovereign Room via invite link
  Old Public Room enters read-only archive mode
  (readable; POST returns HTTP 403)
  Progress banner: "N of M members migrated"

  DAG Sliding Window [V7.1-NEW]:
    During migration, the old room's DAG state is retained for the
    sliding window period defined by hardware_profile (§12.4.3):
      constrained: 14 days
      standard:    30 days
      performance: 90 days
    After the window expires, DAG state outside the window may be
    garbage-collected unless explicitly archived by the admin.

Phase 3: Historical data handling (admin choice at initiation)
  Option A [Recommended]: Retain as encrypted archive
    Old history remains readable for members holding old PRK
    New members cannot access old history (History Invisible semantics)
  Option B: Admin exports plaintext offline → re-imports to Sovereign Room (E2EE)
    Trade-off: historical timestamps may shift
  Option C: History purge (irreversible; requires admin confirmation passphrase)

Phase 4: Old room termination
  On deadline OR when all members migrate:
  Old room marked ARCHIVED; no new joins accepted
  Data retained per DAG sliding window then disposed per Option A/B/C

EXPLICITLY PROHIBITED: Sovereign → Public downgrade migration.
  Rationale: This would irreversibly downgrade user privacy guarantees.
             No technical or administrative path for this direction exists.
   Technical enforcement [V7-NEW]:
     Syncelium MUST reject any API call attempting tier downgrade.
     POST /ecas/v1/admin/room/set_tier with tier:"public" on a Sovereign room:
       → HTTP 400 { "errcode": "EC_TIER_DOWNGRADE_FORBIDDEN" }
     DB constraint: CHECK NOT (old_tier = 'sovereign' AND new_tier = 'public')

 Phase 2 Security Constraints [V7-NEW]:
   1. Migration Admin Lock: The admin who initiates migration MUST NOT
      have their device revoked during the migration window. If admin
      device is revoked → migration is automatically SUSPENDED →
      new admin must resume → ROOM_MIGRATION_SUSPENDED audit event logged.
   2. Option B Safeguard: If admin selects Option B (plaintext export
      + re-import), the entire pipeline MUST occur within EpoCryptoMachine
      P2 Worker. Plaintext MUST NOT touch disk unencrypted. Pipeline:
      Decrypt in Worker → Re-encrypt with Sovereign IK_conv → Upload.
      Admin never holds plaintext in memory outside Wasm Worker.
```

---

## § 14 — Server Migration Architecture `[V7.1-FIX: Tombstone race condition]`

### 14.1 Concept: "I'm still me, on a different server" `[INHERITED]`

```
Problem: Traditional communication software ties identity to server account.
         Changing servers = losing your identity (contacts don't recognize you).

ECCP v7 solution:
  Identity = Recovery Key (RK.public as DID) — server-independent
  Account  = "Name tag" on a specific Syncelium instance — interchangeable

Via Migration Tombstone:
  "I (DID: RK.public) have moved from @alice:serverA.com
   to @alice:serverB.com"
  Signed with RK.private; verified by contacts using RK.public.
```

### 14.2 Migration Tombstone Format `[INHERITED]`

```json
{
  "type":    "epo.migration.tombstone.v1",
  "version": 1,

  "identity": {
    "recovery_pubkey": "ed25519:BASE64URL_OF_RK_PUBLIC",
    "display_name":    "Alice",
    "avatar_hash":     "SHA256_of_avatar_bytes"
  },

  "migration": {
    "from": {
      "server":              "serverA.example.com",
      "account_id":          "@alice:serverA.example.com",
      "account_created":     "2023-01-01T00:00:00Z",
      "account_last_active": "2024-06-01T00:00:00Z"
    },
    "to": {
      "server":          "serverB.example.com",
      "account_id":      "@alice:serverB.example.com",
      "account_created": "2024-06-01T12:00:00Z"
    }
  },

  "timestamp": "2024-06-01T12:00:00Z",

  "contacts_snapshot": {
    "count":     47,
    "list_hash": "SHA256_of_contact_list_sorted_by_account_id"
  },

  "signed_by": "ed25519:BASE64URL_OF_RK_PUBLIC",
  "signature": "BASE64URL_OF_ED25519_SIGNATURE_OVER_ALL_ABOVE_FIELDS"
}
```

**Signature content**: Ed25519 sign over SHA-256 of the JSON serialization of all fields excluding the `signature` field itself.

### 14.3 Complete Migration Flow `[V7.1-FIX: race condition guard]`

```
User Alice migrating Server A → Server B

Phase 1: Preparation
  1.1 Register new ECAS account on Server B (@alice:serverB)
  1.2 Complete TOTP setup on Server B
  1.3 Input 24-word mnemonic → Recovery Key rebuilt in Exine on Server B
      → Local Keystore re-established under new Server B account
  1.4 (Optional) Restore historical data from backup to Server B environment

Phase 2: Sign Migration Tombstone
  Exine generates Migration Tombstone JSON locally
  Signs with RK.private (EpoCryptoMachine P2 Worker)
  Stores Tombstone in:
    a. Server A account (POST to contacts' existing shared rooms)
    b. Server B account (as new account metadata)
    c. Local Exine database

  Tombstone Race Guard [V7.1-FIX]:
    Before broadcasting, Exine queries Server A for any existing
    Migration Tombstone with a newer timestamp signed by the same RK.
    If found → abort migration; display warning:
      "A more recent migration announcement from this identity already
       exists. If you did not initiate it, your Recovery Key may be
       compromised. Change your Recovery Key immediately."
    This prevents a stolen Recovery Key from overwriting a legitimate
    migration with an attacker-controlled destination.

Phase 3: Broadcast to contacts
  Exine sends direct message to each contact via Server A:
    "I have migrated to a new server. See attached Migration Tombstone."
  Also posts Tombstone on Server B so contacts discover it
  on next interaction

Phase 4: Server A account fate (user's choice)
  Option A: Keep read-only (no new messages sent from Server A)
  Option B: Deregister (Server A account data deleted)
  Option C: Dual-active during transition (temporary)
  Note: All options leave local historical data intact
```

### 14.4 Contact-Side Tombstone Verification `[INHERITED]`

```
Contact Bob receives Alice's Migration Tombstone:

Step 1: Verify signature
  Use Alice's known RK.public to verify Ed25519 signature
  If Alice is a new contact (no prior RK.public):
    → Trust this as Alice's first-use RK
    → Display: "First migration announcement from Alice — please verify directly"
  If signature fails:
    → Display: "Migration announcement appears forged — contact Alice directly"

Step 2: Merge contact records
  Old: @alice:serverA → labeled [MIGRATED]
  New: @alice:serverB
  UI: Merged contact shows "Alice (migrated)"
      Old history still accessible via old contact record
      Exine may optionally merge chat history view

Step 3: Route future messages
  Bob → Alice: auto-routed to @alice:serverB
  Old conversation history: preserved and viewable
```

---

## § 15 — Backup Architecture `[V7.1-CHANGE]`

### 15.1 Backup File Format (.epbak) `[INHERITED]`

```
.epbak file layout:

┌───────────────────────────────────────────────────────────────┐
│  HEADER (plaintext, fixed 128 bytes)                          │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ magic:                  0x45504F42 ("EPOB")             │  │
│  │ version:                1                               │  │
│  │ backup_timestamp:       Unix timestamp (8 bytes)        │  │
│  │ recovery_pubkey_print:  SHA-256(RK.public) (32 bytes)   │  │
│  │ encryption_scheme:      "AES-256-GCM"    (16 bytes)     │  │
│  │ kdf_scheme:             "HKDF-SHA256"    (16 bytes)     │  │
│  │ salt:                   random 32 bytes                 │  │
│  │ nonce:                  random 12 bytes (AES-GCM nonce) │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  ENCRYPTED PAYLOAD                                            │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ AES-256-GCM(                                            │  │
│  │   key   = HKDF(RK.private, salt=header.salt,           │  │
│  │                info="epo:backup-key:v1"),               │  │
│  │   nonce = header.nonce,                                 │  │
│  │   aad   = header (128 bytes),                          │  │
│  │   plaintext = GZIP(SQLite_dump OR IndexedDB_export)     │  │
│  │ )                                                        │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  GCM AUTH TAG (16 bytes)                                      │
│  → Any tampering causes authentication failure                │
└───────────────────────────────────────────────────────────────┘

Design properties:
  ✓ BEK derives from Recovery Key (independent of ECAS password)
    → ECAS server compromise does NOT expose backup contents
  ✓ Header contains recovery_pubkey_print
    → Allows verification that the correct Recovery Key is being used
  ✓ Salt is random per backup
    → Identical data produces different ciphertext (prevents pattern analysis)
  ✓ GZIP compressed before encryption (efficiency + hides plaintext size patterns)
  ✓ GCM auth tag prevents any undetected tampering
  ⚠ Privacy note: The .epbak header is intentionally plaintext for
    operational reasons (enabling Recovery Key matching without trial
    decryption). recovery_pubkey_print allows correlation of multiple
    backup files belonging to the same user. Users concerned about
    metadata correlation SHOULD use different Layer 3 storage locations
    for different backup sets, or apply an additional encryption layer.
```

### 15.2 New Device Complete Restoration Flow `[INHERITED]`

```
Worst case: Old device destroyed. Only 24-word mnemonic available.

Step 1: Install Exine → select "Restore from Backup"

Step 2: Enter 24-word mnemonic
  → Recovery Key (Ed25519 private key) rebuilt
  → Local KEK derived
  → BEK derived

Step 3: Configure backup storage
  (WebDAV credentials OR OAuth2 cloud login)
  → Exine lists available .epbak files
  → Exine verifies each file's recovery_pubkey_print matches current RK

Step 4: Select most recent backup → "Restore"
  → Download .epbak file
  → AES-256-GCM decrypt with BEK
  → GZIP decompress
  → Restore SQLite / IndexedDB data

Step 5: Re-bind ECAS account
  → Enter account ID
  → TOTP secret was in backup → re-scan QR to new OTP app
  → OR: use TOTP Recovery Credential to request TOTP reset from ECAS

Step 6: Complete
  → All chat history restored
  → Contact list restored
  → Sovereign Room sessions will re-establish on next contact
    (Double Ratchet re-handshake required per contact)
```

### 15.3 Incremental WAL Backup `[V7.1-NEW]`

```
Between full backups, Exine generates write-ahead log (WAL) delta files:

File format: .epwal
  Same encryption scheme as .epbak (AES-256-GCM with BEK)
  Smaller payload: only database changes since last full backup
  Contains: new messages, updated contacts, new keys, settings changes

  Header fields [V7.1-FIX]:
    expected_state_hash:  SHA-256 of database state BEFORE this WAL's
                          mutations are applied (captures the precondition)
    result_state_hash:    SHA-256 of database state AFTER this WAL's
                          mutations are applied (captures the postcondition)
    → These two fields enable atomic per-WAL integrity verification
      during the restore flow (see Restoration order below)

Scheduling (governed by hardware_profile — §12.4.3):
  constrained:   daily WAL, only on WiFi + charging
  standard:      daily WAL
  performance:   hourly WAL

Restoration order [V7.1-FIX]:
  1. Restore most recent .epbak (full baseline)
  2. For each .epwal file in timestamp order:
     a. Verify expected_state_hash matches current database state
        → mismatch: skip this WAL, emit WAL_CORRUPTED_AT_{timestamp},
          fall back to most recent full snapshot and re-derive from there
     b. Apply WAL mutations
     c. Verify result_state_hash matches post-apply database state
        → mismatch: rollback this WAL's mutations, emit
          WAL_CORRUPTED_AT_{timestamp}, fall back to most recent full
          snapshot and re-derive this segment
     d. Continue to next WAL — a single corrupted WAL does NOT abort
        the entire restore sequence
  3. After all WALs processed: verify final state hash matches
     last successfully-applied WAL's result_state_hash

WAL compaction:
  After a successful full backup, all prior .epwal files
  for that device are eligible for deletion from Layer 3 storage.
  Exine prompts: "Delete N old incremental backups? (M MB)"
```

### 15.4 Chunked Restore for Memory-Constrained Devices `[V7.1-NEW]`

```
On hardware_profile: constrained, the §15.2 restore flow is modified:

Instead of loading the entire .epbak into memory:
  1. Stream-decrypt in chunks (chunk size per §12.4.3: 5 MB)
  2. Decompress each chunk independently
  3. Insert into local database in batch transactions
  4. Idle pause between chunks (500ms per §12.4.3)
  5. Memory pressure probe (§7.3) before each chunk

This prevents the restore operation from exceeding the 128 MB
mandatory Wasm heap cap under constrained profile.

Progress indication:
  "Restoring: chunk N of M (X% complete)"
  Estimated time remaining based on per-chunk timing
```

---

## § 16 — New Device Login Flows `[INHERITED]`

```
Scenario: User Kevin logs into Exine on a new device.

┌──────────────────────────────────────────────────────────────────────┐
│  Path A: Old device available (optimal — no mnemonic required)       │
│                                                                      │
│  New device              ECAS              Old device                 │
│       │                    │                   │                     │
│       │─── username+pwd ──→│                   │                     │
│       │ ←── TOTP prompt ───│                   │                     │
│       │ (Kevin opens OTP app on old device)    │                     │
│       │─── TOTP code ─────→│                   │                     │
│       │ ←── Access Token ──│                   │                     │
│       │                    │                   │                     │
│       │─── Request Keystore transfer ─────────→│                     │
│       │                              Old device prompts authorization│
│       │                              Kevin taps "Authorize"         │
│       │ ←── ECDH-encrypted Keystore Bundle ──────────────────────── │
│       │                                                              │
│       │ Decrypt with local Recovery Key derivation                   │
│       │ All history, contacts, settings: restored                    │
│       │ Login complete ✓                                             │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  Path B: No old device; backup available                             │
│                                                                      │
│  New device              ECAS                                         │
│       │─── username+pwd+TOTP ──→│                                    │
│       │ ←── Access Token ───────│                                    │
│       │                                                              │
│       │ Enter 24-word mnemonic → Recovery Key rebuilt                │
│       │ → Connect backup storage → download .epbak                   │
│       │ → Decrypt and restore                                        │
│       │ Login complete ✓                                             │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  Path C: No old device, no backup, but have 24-word mnemonic        │
│                                                                      │
│  New device              ECAS                                         │
│       │─── username+pwd ──→│                                         │
│       │ (No TOTP app) → select "Recover TOTP"                       │
│       │─── TOTP Recovery Credential ──→│                             │
│       │ ←── ECAS allows TOTP reset ────│                             │
│       │ Set up new TOTP on new OTP app                               │
│       │                                                              │
│       │ Enter 24-word mnemonic → Recovery Key rebuilt                │
│       │ Local Keystore: empty (no backup)                            │
│       │ Future messages: encrypted normally                           │
│       │ Login complete (historical data unavailable — no backup)     │
└──────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  Path D: Server migration (switching to a new Syncelium instance)   │
│                                                                      │
│  New device (Server B)   Server B ECAS                               │
│       │─── Register new account on Server B ──→│                    │
│       │─── Complete TOTP setup ────────────────→│                   │
│       │                                                              │
│       │ Enter 24-word mnemonic → Recovery Key rebuilt                │
│       │ Restore history from Server A backup or local data           │
│       │                                                              │
│       │ Sign Migration Tombstone with RK.private                     │
│       │ → Broadcast to all contacts                                  │
│       │ → Contacts' Exine auto-merges contact records               │
│       │                                                              │
│       │ Login complete ✓    Identity preserved ✓                    │
└──────────────────────────────────────────────────────────────────────┘
```

---

## § 17 — Security Threat Model `[V7.1-CHANGE]`

### 17.1 Trust Boundary Definitions `[INHERITED]`

```
Trust Level      Entity                         Rationale
────────────────────────────────────────────────────────────────────────
Full Trust       User's Recovery Key             Never crosses any network;
                                                 absolute private key

Full Trust       Exine Wasm (after SRI verify)   Cryptographic execution env;
                                                 must pass integrity check first

Conditional      Syncelium OC/DTC instance        Valid Trust Certificate;
Trust                                             compliant server

Conditional      Syncelium AC instance            Valid Trust Certificate;
Trust                                             limited scope trust

Low Trust        Syncelium (no certificate)       User accepted informed risk;
                                                 use for non-sensitive contexts only

Zero Trust       Federated Syncelium servers      Returns only ciphertext blobs;
                                                 never granted plaintext access

Zero Trust       Third-party storage             Stores only pre-encrypted files;
                 (WebDAV / cloud)                cannot decrypt anything

Zero Trust       epocanvas.com itself            Only CRL and certificate authority;
                                                 cannot read any user messages;
                                                 cannot decrypt any backup;
                                                 does not know which server
                                                 the user connects to or when
```

### 17.2 Threat Matrix `[V7.1-CHANGE: 6 new rows]`

| Threat | Attack Vector | Mitigation | Status |
|--------|--------------|------------|--------|
| Forged EpoCanvas server | Server claims official status | Trust Certificate JWT verification | [INHERITED] |
| Certificate theft | Attacker copies another server's cert | AC cert is IP-bound; domain mismatch detected | [INHERITED] |
| Root CA private key compromise | Attack on epocanvas.com | Root key is air-gapped; incident response: rotate Root Key + force client update | [INHERITED] |
| Account password breach | Password stolen; attacker tries to log in | TOTP second factor blocks login | [INHERITED] |
| Recovery Key device theft | Device stolen | Local encryption (PIN/biometric); 24-word mnemonic on paper | [INHERITED] |
| Backup file exfiltration | Third-party storage attacked | Backup encrypted with BEK (derived from RK); attacker gets only ciphertext | [INHERITED] |
| Migration Tombstone forgery | Attacker impersonates migration | Contact verifies with known RK.public; signature mismatch → warning | [INHERITED] |
| Wasm binary substitution | Compromised Syncelium replaces Wasm | SRI hash verification + runtime self-check (WASM_INTEGRITY_FAIL blocks all crypto) | [INHERITED] |
| Revoked device retains Keystore | Device revoked but held locally | Key Healing re-derives all IK_conv; revoked device cannot send or receive new messages | [INHERITED] |
| Federated search plaintext leakage | Malicious federation partner | Federation JWT + allowlist; server returns only ciphertext blobs | [INHERITED] |
| Replay attack (federation JWT) | Capture and re-submit JWT | `jti` consumed-nonce list; `exp - iat ≤ 60s` | [INHERITED] |
| Prompt injection (Exile state) | Exiled user crafts malicious AI input | All AI actions limited to structured JSON Schema API; no natural-language-to-system-command mapping | [INHERITED] |
| Stale CRL bypass | CRL update delayed; revoked cert appears valid | Graduated CRL cache degradation (§3.4): 48h normal → 7d amber → 30d stale-but-optimistic → expired. Badge honestly communicates staleness at each step | [V7.1-FIX] |
| Weak KDF implementation | Implementer uses SHA-256 directly | Argon2id mandated in § 5.2; hard prohibition documented | [INHERITED] |
| Key material leakage to main thread | Worker messages intercepted | Raw key material never crosses Worker boundary; only encrypted blobs returned | [INHERITED] |
| Blind routing DoS (Sovereign Room) | Attacker floods Linear Silo with large ciphertext blobs | Per-recipient daily traffic cap (§23): standard 50 MB, elevated 20 MB. Per-message payload size cap: standard 64 KB, elevated 32 KB. Exceeding → HTTP 429 | [V7.1-NEW] |
| NTP manipulation for TOTP bypass | Attacker manipulates device clock to extend TOTP window | ±1 time-window tolerance limits exposure; ECAS server uses its own NTP-synced clock for validation, not client-supplied timestamp | [V7.1-NEW] |
| Token revocation race (stale token) | Compromised device uses token after password change | `token_version` monotonic counter (§4.3.1) embedded in Access Token; stale versions rejected on every request | [V7.1-NEW] |
| QR Tombstone social engineering | Attacker creates fake QR code pointing to attacker's server | Migration Tombstone signature verification with known RK.public; first-use warnings; race condition guard (§14.3) | [V7.1-NEW] |
| Push notification timing analysis | APNs/FCM platform vendor or network intermediary observes device wakeup patterns | Zero-metadata push payload (§26): push body contains no content; Chaff pushes (§26, elevated posture) add noise. **Residual exposure**: Platform vendors (Apple, Google) inherently retain visibility into device wakeup timestamps — this cannot be architecturally eliminated. Chaff pushes confuse third-party network observers but do not defeat the platform vendor itself. This is an honest boundary of the architecture per Principle 4 | [V7.1-NEW] |
| Trusted Contact collusion / social engineering | Attacker convinces or compromises M designated contacts | M-of-N threshold (configurable, default-conservative); mandatory cooling-off window with owner-veto channel; TCR opt-in and OFF by default; completion logged in Minimal Forensic Log even under zero_audit; Vouching Cooldown (30/90/180d, §4.7) limits recovery-chain amplification; recovery-chain circuit breaker (default ON, §4.7) detects and freezes chained recoveries. Known limitation: if two accounts are mutual Trusted Contacts of each other, effective collusion strength degrades to compromising ONE shared trust set rather than M independent ones — this is disclosed, not architecturally prevented. | `[V7.1-NEW]` |


---

## § 18 — Performance SLA Targets `[V7.1-CHANGE: three-category methodology + hardware_profile multipliers]`

### 18.0 Standard Reference Hardware (SRH) `[V7.1-NEW]`

All performance targets in §18 are measured against the Standard Reference Hardware baseline:

```
Standard Reference Hardware (SRH):
  CPU:     4-core ≥2.0 GHz (x86_64 or ARM64)
  RAM:     ≥4 GB
  Storage: SSD (SATA or NVMe)
  Network: ≥100 Mbps LAN, ≤20ms RTT to test target (same-region)

  Status: 待实测验证 — these parameters are design targets.
  Actual SLA validation requires benchmark runs on representative hardware.
```

**hardware_profile SLA relationship**: SRH is the baseline for `hardware_profile: standard` (SLA multiplier ×1.0). CPU/memory-bound metrics scale by the SLA multiplier defined in §12.4.3: `constrained` = ×3.0, `performance` = ×0.7. Network-bound metrics are hardware-independent and use a separate methodology (see §18.2).

### 18.1 CPU/Memory-Bound Metrics (Subject to SLA Multiplier)

These metrics are dominated by local computation. The SLA multiplier from §12.4.3 applies.

| Metric | P50 (standard) | P95 (standard) | P99 (standard) | Status |
|--------|----------------|----------------|----------------|--------|
| Wasm single message encrypt/decrypt | < 5ms | < 15ms | < 30ms | 待实测验证 |
| Wasm batch decrypt (100 messages) | < 200ms | < 500ms | < 1s | 待实测验证 |
| Backup encrypt (50MB data) | < 3s | < 8s | — | 待实测验证 |
| Backup decrypt (50MB data) | < 3s | < 8s | — | 待实测验证 |
| Recovery Key generation (first time) | < 500ms | < 1s | — | 待实测验证 |
| TOTP code generation | < 5ms | < 10ms | — | 待实测验证 |
| Trust Certificate JWT verification | < 5ms | < 20ms | — | 待实测验证 |
| Wasm integrity self-check | < 80ms | < 200ms | — | 待实测验证 |
| Migration Tombstone sign | < 10ms | < 30ms | — | 待实测验证 |

**Reading the table**: Under `hardware_profile: constrained`, multiply the P50/P95/P99 columns by ×3.0. Under `performance`, multiply by ×0.7. Example: "Wasm single message encrypt/decrypt P95 < 15ms (standard)" becomes "< 45ms (constrained)" and "< 10.5ms (performance)".

### 18.2 Network-Bound Metrics (Hardware-Independent)

These metrics are dominated by network round-trip time. Hardware profile multipliers do NOT apply — a faster CPU does not reduce network latency. Targets assume same-region LAN (≤20ms RTT) as the baseline.

| Metric | P50 (same-region) | P95 (same-region) | P99 (same-region) | Scaling Notes | Status |
|--------|-------------------|-------------------|-------------------|--------------|--------|
| Cross-server federated delivery | < 300ms | < 600ms | < 1.5s | Add ~RTT per federation hop. For cross-continent: add ~150-300ms | 待实测验证 |
| CRL poll (full round-trip) | < 500ms | < 1s | — | Proportional to CRL payload size + endpoint RTT | 待实测验证 |
| WebDAV upload (50MB @ 10Mbps) | < 45s | < 60s | — | Dominated by upload bandwidth, not CPU. Scale linearly with file size / bandwidth | 待实测验证 |

### 18.3 Mixed Metrics (Local Computation + Network, Decomposed)

These metrics have both a local computation component and a network component. They are decomposed into segments for accurate hardware-profile scaling.

| Metric | Local Component (subject to SLA multiplier) | Network Component (hardware-independent) | Combined Target P50/P95/P99 (standard, same-region) | Status |
|--------|----------------------------------------------|------------------------------------------|-----------------------------------------------------|--------|
| Same-server message delivery | Encrypt: < 5ms | POST + SSE push: < 70ms | < 80ms / < 150ms / < 300ms | 待实测验证 |
| Incremental sync (msg → UI) | Decrypt + render: < 30ms | SSE event delivery: < 50ms | < 80ms / < 200ms / < 500ms | 待实测验证 |
| Cold-start full sync | Local DB hydrate: < 500ms | Bulk sync download: < 1s | < 1.5s / < 3s / < 5s | 待实测验证 |
| Auth page initial load | Wasm init + SRI check: < 300ms | Asset download: < 700ms | < 1s / < 2s / < 3s | 待实测验证 |
| Call channel setup | Crypto handshake: < 200ms | Signaling + TURN: < 1.3s | < 1.5s / < 3s / < 5s | 待实测验证 |
| Federated search (hit → blob) | Index query: < 50ms | Federation JWT + transfer: < 100ms | < 150ms / < 400ms / < 1s | 待实测验证 |
| Invitation link validation | JWT verify: < 5ms | DB atomic transaction: < 25ms | < 30ms / < 80ms / < 200ms | 待实测验证 |

**Reading the decomposed table**: Under `hardware_profile: constrained`, multiply ONLY the "Local Component" column by ×3.0. The "Network Component" is unchanged. Recompute the combined target as the sum. Example: "Same-server message delivery" under constrained = Encrypt(< 15ms) + Network(< 70ms) = < 85ms P50.

### 18.4 CI Gate Rules `[V7.1-CHANGE]`

```
CI gate rule (updated for hardware_profile awareness):

  1. Each PR that modifies performance-sensitive code paths MUST declare
     the hardware_profile under which benchmarks were run.

  2. CI validates against the SLA targets for the DECLARED profile:
     - If declared profile = standard: compare against §18.1/18.3 standard targets
     - If declared profile = constrained: compare against ×3.0 adjusted targets
     - If declared profile = performance: compare against ×0.7 adjusted targets

  3. Block condition: Any P95 metric exceeds 200% of the profile-adjusted
     target → merge is blocked.

  4. Network-bound metrics (§18.2): CI MAY skip these if the test
     environment does not provide a same-region network baseline.
     CI MUST log: "Network SLA metrics skipped: no baseline available."

  5. Mixed metrics (§18.3): CI applies the multiplier ONLY to the local
     component. If the test environment cannot isolate local vs network
     components, CI uses the combined target with a 50% tolerance buffer.
```

---

## § 19 — Acceptance Criteria (Complete Checklist) `[V7.1-CHANGE: 25 new criteria]`

### 19.1 Trust Alliance (Layer 0)

```
□ TA-01: Server with valid OC cert → Exine shows green "Official Server" badge on login [INHERITED]
□ TA-02: Server with valid AC cert → Exine shows gray "Affiliate" badge with days until expiry [INHERITED]
□ TA-03: Server with no cert → Exine shows risk warning dialog (user may continue) [INHERITED]
□ TA-04: Server with expired AC cert → Exine shows yellow "Certificate Expired" dialog [INHERITED]
□ TA-05: Server with revoked cert → Exine shows red "Certificate Revoked" dialog [INHERITED]
□ TA-06: Cert domain mismatches connected domain → Exine shows red "Certificate Mismatch" warning [INHERITED]
□ TA-07: After cert added to CRL → Exine shows revoked status within 48 hours [INHERITED]
□ TA-08: ECAS starts without cert → logs WARNING, continues in community mode (not fatal) [INHERITED]
□ TA-09: CRL poll runs every 24 hours without blocking UI or login flow [INHERITED]
□ TA-10: CRL cache graduated degradation: 48h normal → 7d amber → 30d stale → expired shows "status unknown" [V7.1-FIX]
□ TA-11: Trust Certificate JWT signature verified using hard-coded Root public key (no network call) [INHERITED]
□ TA-12: Single bit flip in Trust Certificate JWT → signature verification fails → warning displayed [INHERITED]
□ TA-13: AC cert ip_allowlist enforcement: cert rejected if server IP not in list [INHERITED]
□ TA-14: custom_trust_roots.json with valid config → Exine uses custom root for JWT verification [V7.1-NEW]
□ TA-15: custom_trust_roots.json with crl_endpoint="none" → per-session UI warning displayed → badge shows "(no revocation capability)" [V7.1-NEW]
□ TA-16: custom_trust_roots.json mode="exclusive" → no traffic to epocanvas.com [V7.1-NEW]
□ TA-17: Custom root verified server → purple badge "Verified by [display_name]" [V7.1-NEW]
```

### 19.2 TOTP — Layer 1

```
□ L1-01: Account creation displays TOTP QR code in otpauth:// format [INHERITED]
□ L1-02: RFC 6238-compatible OTP app scan → Exine and app generate identical 6-digit codes [INHERITED]
□ L1-03: New device login: correct TOTP passes; 5 consecutive failures → account lock 15 minutes [INHERITED]
□ L1-04: TOTP recovery: enter 24-word mnemonic → TOTP re-registered in new OTP app [INHERITED]
□ L1-05: TOTP secret stored locally encrypted with Local KEK (not plaintext in storage) [INHERITED]
□ L1-06: TOTP recovery credential nonce-bound: replayed credential rejected (nonce consumed) [V7.1-FIX]
□ L1-07: TOTP recovery credential single-use: after successful verification, stored verifier invalidated; fresh verifier required [V7.1-NEW]
```

### 19.3 Recovery Key — Layer 2 `[INHERITED]`

```
□ L2-01: First Exine install → 24-word mnemonic generation screen with acknowledgment required
□ L2-02: Correct 24-word mnemonic input → Recovery Key rebuilt → local data decrypts
□ L2-03: Incorrect 24-word mnemonic → decryption fails (cannot open old data)
□ L2-04: Recovery Key private key never appears in any network request (validated by proxy log)
□ L2-05: All Recovery Key derivations are deterministic (same RK → same output always)
□ L2-06: RK.private never transmitted across Wasm Worker boundary; only results returned
```

### 19.4 Backup and Storage — Layer 3 `[INHERITED]`

```
□ L3-01: WebDAV PROPFIND returns success with correct credentials
□ L3-02: Incorrect WebDAV credentials → "Connection failed" error (no crash)
□ L3-03: Google Drive OAuth2 auth → backup appears in drive.appdata directory
□ L3-04: .epbak file header contains magic bytes 0x45504F42
□ L3-05: Download .epbak + correct Recovery Key → original data successfully restored
□ L3-06: Download .epbak + incorrect Recovery Key → AES-GCM auth tag failure (clear error)
□ L3-07: OAuth2 AccessToken stored encrypted with Local KEK (not plaintext)
```

### 19.5 Server Migration `[INHERITED]`

```
□ MG-01: Migration Tombstone signed with Recovery Key Ed25519 private key
□ MG-02: Contact receives Tombstone → verifies signature with known RK.public → passes
□ MG-03: Signature verified → contact's old account entry marked [MIGRATED]
□ MG-04: Contact sends message → automatically routed to new account ID
□ MG-05: Old account chat history viewable (not deleted by migration)
□ MG-06: Forged Migration Tombstone (bad signature) → warning displayed, no merge executed
□ MG-07: Migration completable using only 24-word mnemonic (no old device required)
```

### 19.6 EpoCryptoMachine and Wasm Security

```
□ WS-01: All Wasm binaries served with SHA-384 SRI integrity hash in HTML [INHERITED]
□ WS-02: CSP header enforces require-sri-for script wasm [INHERITED]
□ WS-03: EpoCryptoMachine passes Wasm hash self-check on every cold init [INHERITED]
□ WS-04: Wasm hash mismatch → WASM_INTEGRITY_FAIL → full-screen non-dismissible block [INHERITED]
□ WS-05: P0 tasks (send/receive) complete < 50ms P95 on target hardware [INHERITED]
□ WS-06: Worker-0 is exclusively dedicated to P0; no P1/P2 tasks assigned under any load [INHERITED]
□ WS-07: Worker crash → automatic restart within 500ms; in-flight P0 tasks rerouted [INHERITED]
□ WS-08: All Wasm code change PRs require synchronized .sri file update or CI blocks merge [INHERITED]
□ WS-09: Under constrained profile, P2 memory-intensive tasks execute memory pressure probe before allocation; probe failure → chunked streaming degradation (§7.3) [V7.1-NEW]
```

### 19.7 Federation Security `[INHERITED]`

```
□ FD-01: Federated search request without valid JWT → HTTP 401 rejected
□ FD-02: JWT exp > iat + 60s → rejected
□ FD-03: Replayed jti within 60s window → rejected
□ FD-04: Requester server not in allowlist → rejected
□ FD-05: Federation response contains only ciphertext blobs (no plaintext under any circumstance)
□ FD-06: 3 consecutive rate limit violations → 1-hour auto-ban + ChronoSpect audit event
□ FD-07: Device revocation propagates to all allowlist-federated servers within 30s
```

### 19.8 Device Revocation `[INHERITED]`

```
□ DR-01: POST /ecas/v1/revoke_device with valid Device A signature → Device B revoked
□ DR-02: Revoked Device B next /sync → HTTP 401 EC_DEVICE_REVOKED
□ DR-03: After revocation → Exine enters read-only mode (receive OK, send blocked)
□ DR-04: Key Healing completes: new IK_conv derived; ec.key_rotation broadcast to Sovereign Rooms
□ DR-05: Pre-revocation messages on Device B still decryptable (intentional design)
```

### 19.9 ChronoSpect Governance

```
□ CG-01: Read-Only Exile blocks POST to send endpoint; user can still receive and read [INHERITED]
□ CG-02: Exiled user can still interact with Primer (!primer bot) [INHERITED]
□ CG-03: All 16 audit event types produce signed, chained AuditEvent records [V7.1-CHANGE: 12→16]
□ CG-04: Audit chain tamper-evidence verification passes (full prev_hash re-computation) [INHERITED]
□ CG-05: Audit table role: INSERT only (UPDATE and DELETE operations rejected at DB level) [INHERITED]
□ CG-06: Public Room admin force-E2EE produces ADMIN_FORCE_E2EE audit event [INHERITED]
□ CG-07: AI (Primer/hub) actions constrained to JSON Schema API; natural language → command mapping is prohibited [INHERITED]
```

### 19.10 Cryptographic Compliance `[INHERITED]`

```
□ CC-01: ECAS password derivation uses Argon2id(m=65536, t=3, p=4) — no exceptions
□ CC-02: All Implicit Keys derived via HKDF-SHA256 with domain-separated info strings
□ CC-03: Sovereign Rooms exclusively use X3DH initial handshake + Double Ratchet ongoing
□ CC-04: Key rotation (all types) completes full propagation within 60s of trigger event
□ CC-05: Old Implicit Keys retained (not deleted) after rotation for historical ciphertext decryption
□ CC-06: TOTP implementation uses HMAC-SHA256 (not SHA-1)
□ CC-07: .epbak file uses fresh random salt per backup (same data → different ciphertext)
□ CC-08: Raw key material never transmitted across Wasm Worker ↔ Main Thread boundary
```

### 19.11 Configuration Axes `[V7.1-NEW]`

```
□ AC-GP-01: governance_profile: full_compliance → per-row prev_hash chaining active; chain re-computation passes
□ AC-GP-02: governance_profile: lightweight_batch → Hourly Merkle Anchor Checkpoints produced; rolling hash persisted on shutdown
□ AC-GP-03: governance_profile: zero_audit → per-message/per-request audit overhead is zero; 5 high-risk management events (GOVERNANCE_PROFILE_CHANGE, ADMIN_FORCE_E2EE, DEVICE_REVOCATION, ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT, ADMIN_TCR_CIRCUITBREAKER_OVERRIDE) recorded in minimal_forensic_log.jsonl; each event signed by the triggering actor's Identity Key — admin for GOVERNANCE_PROFILE_CHANGE / ADMIN_FORCE_E2EE / DEVICE_REVOCATION / ADMIN_TCR_CIRCUITBREAKER_OVERRIDE, account owner (new key) for ACCOUNT_RECOVERY_VIA_TRUSTED_CONTACT — (可归因到具体操作者), file countersigned by server Identity Key `[V7.1-FIX]`
□ AC-GP-04: Profile transition lightweight→full: audit chain cryptographically continuous (anchor hash bridges gap)
□ AC-SP-01: security_posture: elevated → Chaff push notifications enabled; IK_conv rotation interval = 7 days
□ AC-SP-02: security_posture: elevated → token_version_cache_ttl_ms locked to 0 regardless of configuration
□ AC-HP-01: hardware_profile: constrained → Wasm heap ceiling = 128 MB mandatory cap
□ AC-HP-02: hardware_profile: constrained → memory pressure probe executes before P2 memory-intensive tasks
□ AC-AX-01: All 18 axis combinations (3×2×3) produce valid startup without configuration error
□ AC-AX-02: Cryptographic Floor Guarantee: Sovereign Room encrypted with X3DH + Double Ratchet under ALL axis combinations
□ AC-TCR-01: trusted_contact_recovery: disabled（服务端整体关闭）→ TCR 注册与恢复请求均被拒绝
□ AC-TCR-02: TCR 注册要求被指定联系人从自己已认证设备显式 ACCEPT
□ AC-TCR-03: 恢复请求触发冷静期 ≥ 配置值（默认 72h）；即使已凑齐 M 票，冷静期未满前完成动作被阻止
□ AC-TCR-04: 账号所有者的任意现存活跃会话均可否决待处理 TCR 请求；否决立即生效且不可逆
□ AC-TCR-05: TCR 成功完成后通过既有 §4.4 轮换流程签发新 Recovery Key + Migration Tombstone；旧 Recovery Key 被吊销
□ AC-TCR-06: TCR 完成事件在所有 governance_profile 取值下（含 zero_audit）均被记录到 minimal_forensic_log.jsonl
□ AC-TCR-07: 同一账号同时最多允许 1 个 pending TCR 请求；请求被否决或过期后，该账号在服务器配置的请求冷却窗口（默认 24 小时）内不可再次被发起新请求
□ AC-TCR-08: TC 关系建立要求 contact_established 时间戳 ≥ 15 天，且双方均需以各自 2nd-Tier Password 确认设计/接受
□ AC-TCR-09: 2nd-Tier Password 无重置流程，仅能取消；取消触发 ≥30 天冷却期，期间所有新设备登录均显示强制确认提示；冷却期内任意时刻可撤销取消，撤销后再次取消需重新计时
□ AC-TCR-10: Recovery Vouch 必须携带有效的带外挑战码（未包含在服务器发送给 TC 的通知负载中）方可被服务器接受
□ AC-TCR-11: 刚完成 TCR 恢复的账号，在服务器配置的担保人冷却期（30/90/180 天三选一）内不得为任何其他账号投票
□ AC-TCR-12: 异构 M-of-N 风险标记默认关闭；启用后同源网络在 24 小时内集中投票会触发高风险标记并延长冷却期
□ AC-TCR-13: 恢复链断路器默认开启；检测到 48 小时内长度 ≥3 的链式恢复时冻结相关账号 TCR 能力（含请求方与担保方角色），且仅能用 24 词助记词解除
□ AC-TCR-14: 断路器冻结存在运营方申诉解除路径（Operator Appeal Path，§4.7）：需运营方管理员身份密钥签名 + 强制 7 天冷静期 + 账号所有者现存活跃会话一键否决 + 事件计入标准审计目录与 minimal_forensic_log.jsonl（含 zero_audit）四重约束，缺一不可
```

---

## § 20 — Changes from Prior Versions (V4 → V7.1) `[V7.1-CHANGE]`

> This section documents every deliberate change from prior versions. Items marked `[V7-FIX]` correct a V4–V6 specification error. Items marked `[V7.1-*]` document V7.0→V7.1 changes.

### 20.1 V4/V5/V6 → V7.0 Changes `[INHERITED]`

| Design Item | V4/V5 Specification | V7.0 Change | Rationale |
|------------|---------------------|-------------|-----------|
| **Root identity credential** | Explicit Key (Argon2id-derived from passphrase) | Recovery Key (random Ed25519 key pair) | [V7-CHANGE] Strength independent of user passphrase; supports DID and Migration Tombstone |
| **Account vs identity** | Account = identity | Account = label; Recovery Key = identity | [V7-CHANGE] Enables cross-server migration |
| **Server trust** | No mechanism | Trust Certificate three-tier + CRL | [V7-NEW] Users need server trust assessment |
| **Login second factor** | Password only | Password + TOTP mandatory on new device | [V7-CHANGE] Prevents account takeover |
| **Data backup** | Undefined | Encrypted .epbak to WebDAV/OAuth2 | [V7-NEW] Data sovereignty |
| **Backup encryption** | Undefined | HKDF(Recovery Key) → BEK | [V7-NEW] ECAS-independent |
| **Cross-server migration** | Account reset (data loss) | Migration Tombstone (data preserved) | [V7-CHANGE] Social graph preserved |
| **Argon2id usage** | Derives Explicit Key | Only for ECAS password hash | [V7-FIX] Layer separation |
| **TOTP hash** | Not specified | HMAC-SHA256 mandated | [V7-FIX] SHA-1 deprecated |
| **EpoCryptoMachine** | V2 (3 Workers) | V3 (7 new V7 task types) | [V7-CHANGE] New capabilities |
| **Federation PKI** | Partially addressed | Full JWT + allowlist + ciphertext-only | [V7-FIX] GAP-005 |
| **Wasm integrity** | SRI mentioned | SRI + CSP + runtime self-check + block | [V7-FIX] GAP-006 |
| **Terminology** | Upstream project names | Canonical: EpoCanvas / Exine / Syncelium | [V7-FIX] Brand alignment |
| **Sync protocol** | Long-poll (30–60s) | EpoSync SSE Adapter | [V7-FIX] Architectural fix |
| **Exile rights** | Vague | Ciphertext access + Primer retained | [V7-FIX] Clarification |
| **No-certificate policy** | Vague | Connection NEVER blocked; informed consent | [V7-FIX] Clarification |

### 20.2 V7.0 → V7.1 Changes

| Design Item | V7.0 Specification | V7.1 Change | Rationale |
|------------|-------------------|-------------|-----------|
| **§1.1 Sovereign Layer goal** | "Absolute privacy" | "Zero-knowledge content routing" with residual exposure disclosure | [V7.1-FIX] Claim precision; §17.2 push timing row documents residual surface |
| **§1.2 Governing principles** | 3 principles | 5 principles (added Honest Boundary Declaration, Operational Sovereignty) | [V7.1-CHANGE] Foundation for configuration axes and transparency rules |
| **§3.4 CRL cache TTL** | Hard 48-hour TTL; then "status unknown" | Graduated: 48h→7d amber→30d optimistic→expired | [V7.1-FIX] Prevents community-wide panic from 48h epocanvas.com downtime |
| **§3.5 Fork Freedom** | Root key hard-coded; no override | custom_trust_roots.json with exclusive/additive modes | [V7.1-NEW] Enables independent trust domains for open-source forks |
| **§3.5 CRL "none" mode** | N/A | crl_endpoint="none" with NO_REVOCATION_INFRASTRUCTURE warning | [V7.1-NEW] Small community forks without CRL infrastructure |
| **§4.2 Custom Root badge** | 3 badge types | 4 badge types (added 🔷 Purple for custom root) | [V7.1-NEW] Visual distinction for community-verified servers |
| **§4.3 TOTP recovery** | Static credential submission | Nonce-bound + single-use burn | [V7.1-FIX] Prevents replay attack on TOTP recovery |
| **§4.3.1 Token revocation** | Not specified | token_version monotonic counter with per-request check | [V7.1-NEW] Immediate session invalidation on credential change |
| **§7.3 Memory management** | Worker crash/restart only | Memory pressure probe + chunked streaming degradation | [V7.1-NEW] Prevents silent WebKit memory eviction |
| **§12.2A Merkle Anchor** | N/A | Hourly Merkle Anchor Checkpoint for lightweight_batch | [V7.1-NEW] Integrity mechanism for reduced audit mode |
| **§12.4 Configuration axes** | Monolithic configuration | Three orthogonal axes + Cryptographic Floor Guarantee | [V7.1-NEW] Operational sovereignty for node operators |
| **§13.3 Migration window** | Fixed data retention | DAG sliding window per hardware_profile | [V7.1-CHANGE] Resource-appropriate retention |
| **§14.3 Tombstone race** | Not addressed | Pre-broadcast race condition check | [V7.1-FIX] Prevents stolen RK from overwriting legitimate migration |
| **§15.3 Incremental backup** | Full backup only | WAL delta files between full backups | [V7.1-NEW] Reduced data loss window |
| **§17.2 Threat matrix** | 15 rows | 21 rows (added DoS, NTP, token race, QR social eng, push timing, TCR collusion) | [V7.1-CHANGE] Expanded threat coverage |
| **§18 SLA methodology** | Single flat table | Three categories (CPU, network, mixed) with per-category scaling | [V7.1-CHANGE] Physically accurate hardware scaling |
| **§23–§26 New sections** | N/A | Sovereign Room Resilience, Client Storage, Network Partition, Push Privacy | [V7.1-NEW] Operational completeness |

---

## § 21 — Implementation Priority Order `[V7.1-CHANGE]`

This section establishes the correct dependency ordering for implementation. Lower phases MUST be complete before higher phases begin.

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 0 — CRITICAL FOUNDATION  (blocking; all Phase 1 depends on these)    ║
╚══════════════════════════════════════════════════════════════════════════════╝

P0-1: Cryptographic KDF specification implementation (§ 5)
  • Implement derive_explicit_key (Argon2id: m=65536, t=3, p=4)
  • Implement derive_subkey (HKDF-SHA256 with domain-separated info strings)
  • Implement derive_conversation_key (IK_conv per conversation)
  • All 9 HKDF info constants centralized in kdf_spec module
  • wasm_bindgen exports verified

P0-2: EpoCryptoMachine V3 Worker Pool (§ 7)
  • 3-Worker pool with P0/P1/P2 priority queues
  • SharedArrayBuffer ring buffers
  • Worker-0 exclusive P0 assignment
  • Health check + auto-restart
  • Memory pressure probe (§7.3) [V7.1-NEW]
  • All 7 new V7 task types registered

P0-3: Wasm Binary Integrity (§ 7.4)
  • SRI hash generation in CI build script
  • CSP header with require-sri-for
  • Runtime self-check on EpoCryptoMachine init
  • WASM_INTEGRITY_FAIL full-screen block

╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 1 — HIGH PRIORITY INFRASTRUCTURE                                      ║
╚══════════════════════════════════════════════════════════════════════════════╝

P1-1: EpoSync SSE Adapter (§ 8)
  • Target: P95 incremental sync latency < 200ms
  • Immediately applicable: lazy_load_members filter optimization

P1-2: Device Revocation Protocol (§ 9)
  • /ecas/v1/revoke_device endpoint
  • Key Healing procedure
  • /sync revocation interception

P1-3: ChronoSpect Tamper-Evident Audit Chain (§ 12)
  • Append-only table schema
  • prev_hash chain structure
  • All 16 event types emitting signed records [V7.1-CHANGE: 12→16]
  • governance_profile axis implementation (§12.4.1) [V7.1-NEW]
  • Hourly Merkle Anchor Checkpoint for lightweight_batch [V7.1-NEW]
  • Minimal forensic log for zero_audit [V7.1-NEW]

P1-4: Federation PKI Infrastructure (§ 10)
  • .well-known/epo-federation endpoint
  • Federation JWT issuance and validation
  • Federation allowlist configuration

P1-5: ECAS token_version mechanism (§4.3.1) [V7.1-NEW]
  • token_version field in user account records
  • Per-request version check with event-driven cache
  • token_version_cache_ttl_ms configuration support

╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 2 — ROUTING AND KEY MATRIX                                            ║
╚══════════════════════════════════════════════════════════════════════════════╝

P2-1: Room tier routing isolation (Public vs Sovereign)
P2-2: Public → Sovereign one-way migration channel (§ 13.3)
P2-3: Sovereign blind routing + invitation link security (§ 11)
P2-4: Device Keystore transfer (§ 16 Path A — ECDH Keystore Bundle)
P2-5: Escrow Key derivation and secure upload
P2-6: Key rotation scheduler (§ 6)
P2-7: Sovereign Room resilience controls (§23) [V7.1-NEW]

╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 3 — STATE AND FEDERATED SEARCH                                        ║
╚══════════════════════════════════════════════════════════════════════════════╝

P3-1: Account reset state-slicing logic (§ 16 Path C — preserves ciphertext)
P3-2: Recovery Key historical data recovery view
P3-3: Federation search JWT issuance and proxy implementation
P3-4: Client-side federation search + 300ms local fallback
P3-5: Client storage management and GC (§24) [V7.1-NEW]

╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 4 — GOVERNANCE AND V7.1 FEATURES                                      ║
╚══════════════════════════════════════════════════════════════════════════════╝

P4-1: Trust Alliance certificate verification in Exine client (§ 3)
P4-2: custom_trust_roots.json support (§3.5) [V7.1-NEW]
P4-3: TOTP full integration with nonce-bound recovery (§ 4.3) [V7.1-FIX]
P4-4: Recovery Key generation + 24-word mnemonic UI (§ 4.4)
P4-5: Migration Tombstone generation, signing, broadcast (§ 14)
  • Includes race condition guard (§14.3) [V7.1-FIX]
P4-6: Backup architecture (.epbak + .epwal incremental) (§ 15) [V7.1-CHANGE]
P4-7: Read-Only Exile enforcement (§ 12.1)
P4-8: Error state UI — all 8 scenarios (§ 7.5)
P4-9: Network partition handling (§25) [V7.1-NEW]
P4-10: Push notification privacy (§26) [V7.1-NEW]
P4-11: Trusted Contact Recovery (§4.7) [V7.1-NEW]
  • Contact Establishment Record — dual-signed contact_established primitive
  • 2nd-Tier Password — Argon2id verifier (§5.2), cancellation-only, cooling-off
  • TCR Setup + Recovery flow — M-of-N vouching, OOB challenge, owner-veto
  • Vouching Cooldown + Server-Side Abuse Detection — heterogeneous risk
    flag, recovery-chain circuit breaker, Operator Appeal Path
  • syncelium.yaml TCR configuration keys (§4.7 Configuration)

╔══════════════════════════════════════════════════════════════════════════════╗
║  PHASE 5 — PERFORMANCE AND FINAL AUDIT                                       ║
╚══════════════════════════════════════════════════════════════════════════════╝

P5-1: All SLA metrics verified in CI per three-category methodology (§ 18) [V7.1-CHANGE]
P5-2: Full acceptance criteria checklist (§ 19) — all boxes checked [V7.1-CHANGE: expanded]
P5-3: Final security audit (48-item checklist from prior audit report)
P5-4: Configuration axes validation: all 18 combinations tested (§12.4.5) [V7.1-NEW]
```

---

## § 22 — Exine-JDK Syncelium Integration Points `[V7.1-CHANGE]`

Exine-JDK is the Syncelium server-side base library responsible for:

```
Startup:
  1. Load /etc/ecas/trust_certificate.jwt
  2. Verify JWT signature with internal EpoCanvas Root public key copy
     OR custom root keys from custom_trust_roots.json (§3.5) [V7.1-NEW]
  3. Verify exp not past
  4. Verify domain matches server configuration
  If verification fails:
    → Log: "WARNING: Running without valid Trust Certificate"
    → Continue (community mode; not fatal)
    → GET /ecas/v1/trust_certificate returns null
      (Exine client displays community server warning dialog)

Runtime:
  • Provide GET /ecas/v1/trust_certificate endpoint (returns stored JWT)
  • Enforce Read-Only Exile: intercept POST to send endpoints for exiled users
  • Execute device revocation on POST /ecas/v1/revoke_device
  • Emit ChronoSpect audit events for all governance actions
  • Enforce federation allowlist and JWT validation
  • Validate token_version on every authenticated request (§4.3.1) [V7.1-NEW]
  • Apply governance_profile to audit chain write behavior [V7.1-NEW]
  • Enforce security_posture parameter overrides (§12.4.2) [V7.1-NEW]
```

---

## § 23 — Sovereign Room Resilience `[V7.1-NEW]`

### 23.1 Blind Routing DoS Protection

```
Problem: The Linear Silo blind routing model means Syncelium cannot inspect
message content for abuse. An attacker can flood a Sovereign Room recipient
with large ciphertext blobs, consuming storage and bandwidth without
Syncelium's ability to distinguish legitimate traffic from abuse.

Defense layers:

1. Per-recipient daily inbound traffic cap:
     standard posture:  50 MB/day per recipient
     elevated posture:  20 MB/day per recipient

   Enforcement: Syncelium tracks aggregate inbound blind traffic volume
   per recipient per UTC day. Exceeding the cap → HTTP 429:
     { "errcode": "EC_BLIND_TRAFFIC_EXCEEDED", "retry_after": <seconds_until_UTC_midnight> }

2. Per-message payload size cap:
     standard posture:  64 KB
     elevated posture:  32 KB

   Exceeding → HTTP 413:
     { "errcode": "EC_PAYLOAD_TOO_LARGE", "max_bytes": <limit> }

3. Sender reputation signal (future — see §27):
   Currently, rate limits are per-recipient (not per-sender) because
   blind routing prevents sender identification at the Syncelium level.
   Per-sender rate limiting requires protocol extension and is deferred.
```

### 23.2 Blind Routing Operational Observability

```
Syncelium operators running Sovereign Rooms need operational visibility
without compromising blind routing's zero-knowledge property.

Observable (content-blind) metrics:
  • Total blind traffic volume (bytes/day)
  • Per-recipient daily volume (identifies abuse targets, not content)
  • Blob count per recipient per hour
  • Average blob size distribution (histogram, no content inspection)
  • Rate limit trigger count per UTC day

NOT observable (zero-knowledge preserved):
  • Message content (opaque ciphertext)
  • Sender identity (blind routing)
  • Conversation structure (which blobs belong to which conversation)
  • Message frequency patterns per conversation

ChronoSpect dashboard: These metrics are available in ChronoSpect
under all governance_profile values (including zero_audit) because
they are transport-layer statistics, not content-layer audit events.
```

### 23.3 Double Ratchet Offline Gap Recovery

```
Problem: When a Sovereign Room participant goes offline for an extended
period, the Double Ratchet may advance many steps on the sending side.
The recipient needs to catch up ("skip" ratchet steps) upon reconnection.

Recovery protocol:

1. Sender advances ratchet normally during recipient's offline period
   Each message carries:
     { "ratchet_step": N, "prev_chain_length": M }

2. Recipient reconnects and receives queued messages
   Gap detected: recipient's local ratchet is at step X, first
   queued message is at step X + K (where K = number of missed steps)

3. If K ≤ 1000 (configurable via max_skip parameter):
     → Recipient performs K ratchet step-forward operations
     → All queued messages decryptable
     → Normal operation resumes

4. If K > 1000:
     → Recipient cannot efficiently catch up
     → Initiate ec.ratchet_reset (new X3DH handshake)
     → Messages from the gap period: displayed as
       "🔒 Messages from [date] to [date] require re-sync.
        Tap to request re-delivery."
     → Sender's Exine re-encrypts gap messages with new session
       (if sender still has plaintext in local DB)
     → If sender has already deleted local copy:
       "⚠️ N messages from offline period are unrecoverable.
        Both parties no longer hold the required keys."

5. max_skip is NOT configurable per security_posture —
   it is a protocol correctness parameter, not a security parameter.
   Default: 1000 (sufficient for ~7 days of high-volume chat).
   Status: 待实测验证
```

---

## § 24 — Client Storage Management `[V7.1-NEW]`

### 24.1 IndexedDB Water Level System

```
Exine client monitors local storage consumption against
tiered water-level thresholds:

┌────────────────────────────────────────────────────────────────────┐
│  Water Level    Threshold         Action                           │
│  ──────────    ──────────        ──────────                       │
│  GREEN         < 60% of quota    Normal operation                 │
│  YELLOW        60–80% of quota   Background GC eligible;          │
│                                  user notification: "Storage      │
│                                  usage is high. Consider          │
│                                  archiving old conversations."    │
│  RED           > 80% of quota    Aggressive GC; force-archive     │
│                                  oldest conversations beyond      │
│                                  sliding window                   │
│  CRITICAL      > 95% of quota    Block new message local storage; │
│                                  messages still received via SSE  │
│                                  but NOT persisted locally.       │
│                                  Full-screen: "Local storage      │
│                                  full. Purge or expand storage."  │
└────────────────────────────────────────────────────────────────────┘

Quota detection: navigator.storage.estimate() where available;
fallback to conservative 50 MB default.
```

### 24.2 Sliding Window Garbage Collection

```
Conversations older than the DAG sliding window (§12.4.3:
constrained=14d, standard=30d, performance=90d) are eligible
for cold storage offload:

1. Messages outside the window are encrypted and exported
   to a local .epwal archive chunk
2. Local IndexedDB entries are replaced with tombstone pointers:
   { "archived_at": "<timestamp>", "chunk_ref": "<local path>" }
3. User scrolls past window → Exine loads archived chunk on-demand
4. If archived chunk is deleted by user → messages show as
   "📦 Archived messages removed from this device.
    Restore from backup to view."

GC scheduling:
  YELLOW level: GC runs during idle periods (requestIdleCallback)
  RED level:    GC runs immediately, blocks new message persistence
                until storage drops below 80%
```

### 24.3 Cold Storage Offload to Layer 3

```
When local storage reaches RED level and sliding window GC is
insufficient, Exine offers to offload archived chunks to Layer 3
(WebDAV / cloud storage):

1. Archive chunks encrypted with BEK (same as .epbak)
2. Uploaded to Layer 3 storage under:
   /exine-archive/{device_id}/{conversation_id}/{chunk_timestamp}.eparch
3. Local tombstone updated with Layer 3 reference
4. On-demand retrieval: download + decrypt when user scrolls to archived range
5. If Layer 3 is unavailable: "Archived messages stored remotely.
   Connect to [storage_name] to view."
```

---

## § 25 — Network Partition Handling `[V7.1-NEW]`

### 25.1 Partition Detection and Thresholds

```
Exine detects network partition via EpoSync SSE health:

1. SSE heartbeat missed (30s without any event):
     → Force disconnect + reconnect with exponential backoff

2. Reconnection fails for > 5 minutes:
     → UI banner: "Connection to server lost. Messages will sync
       when connection is restored."
     → Local-only mode: messages composed but not sent;
       queued for delivery on reconnection

3. Partition duration > 24 hours:
     → Split-Brain Fork Event risk assessment (see §25.2)
     → UI escalation: "Extended disconnection. Some messages may
       require re-synchronization when connection is restored."
```

### 25.2 Split-Brain Fork Event

```
Problem: If a Public Room has members on multiple Syncelium instances
(via federation), and network partition splits the federation:

  Instance A members continue chatting → DAG branch A
  Instance B members continue chatting → DAG branch B

On partition heal, the DAG has two divergent branches.

Resolution protocol:
  1. On federation reconnection, Syncelium instances exchange
     missing events from both branches
  2. DAG merge: events are ordered by (timestamp, event_id)
     deterministic sort — both instances arrive at the same
     merged state
  3. Conflicting state events (e.g., two admins changed room name):
     → Latest-timestamp wins (consistent with existing DAG resolution)
     → Losing state event preserved in DAG but marked superseded
  4. Member notification: "Some messages were reordered due to
     network partition recovery."

Sovereign Rooms: Not affected by split-brain — Linear Silo
routes point-to-point; there is no shared state to fork.
```

### 25.3 NTP Drift and Clock Skew Protection

```
Threat: If a device's clock is significantly skewed:
  • TOTP codes may be out of sync (mitigated by ±1 window tolerance)
  • Event timestamps in DAG may cause incorrect ordering
  • JWT expiry checks may produce false positives/negatives

Mitigations:
  1. ECAS server uses server-side NTP-synced clock for:
     • TOTP validation (server clock is authoritative, not client)
     • JWT exp/iat validation (server clock is authoritative)
     • Audit event timestamps (server clock)

  2. Client-side: Exine compares local clock to server-reported
     timestamp on each /sync response:
     If |local_time - server_time| > 120 seconds:
       → UI warning: "Your device clock appears incorrect.
         TOTP codes may not work. Please sync your clock."
       → Log: CLOCK_SKEW_DETECTED with delta_seconds

  3. DAG timestamps: Events carry both client-reported and
     server-received timestamps. DAG ordering uses
     server-received timestamp as the tiebreaker.
```

---

## § 26 — Mobile Push Notification Privacy `[V7.1-NEW]`

### 26.1 Zero-Metadata Push Payload

```
Problem: Traditional push notifications carry message content or metadata
in the push payload, which is visible to the push platform vendor
(Apple APNs, Google FCM) and potentially to network intermediaries.

ECCP push architecture:

1. Push payload contains NO message content and NO metadata:
   {
     "aps": {                          // APNs format
       "content-available": 1,         // Silent push — no user-visible notification
       "mutable-content": 1
     },
     "epo": {
       "signal": "sync"               // Only instruction: "call /sync"
     }
   }

2. Upon receiving the push, Exine Notification Service Extension
   (iOS) or FCM service (Android):
     a. Connects to Syncelium via EpoSync
     b. Fetches new events via /sync
     c. Decrypts message content locally (EpoCryptoMachine)
     d. THEN displays the user notification with decrypted content

3. Result: The push platform sees only:
     • That a push was delivered to a device
     • The push timestamp
     • The payload: {"signal": "sync"} — no content, no sender, no room

Residual exposure (Principle 4 — Honest Boundary Declaration):
  The push platform vendor ALWAYS knows:
    • That this device has Exine installed
    • That a sync-triggering event occurred at time T
    • Device wakeup frequency (a proxy for message frequency)
  This information cannot be eliminated without abandoning push
  notifications entirely (which would make the app impractical for
  mobile use). The trade-off is: convenience of timely notifications
  vs. push platform metadata visibility. Users who require maximum
  metadata privacy should disable push notifications and rely on
  foreground polling only.
```

### 26.2 Chaff Push Notifications

```
Purpose: Confuse third-party network observers (NOT the push platform
itself — the platform can distinguish real from Chaff pushes by
examining whether the device subsequently connects to the server,
but network observers cannot).

Mechanism:
  When security_posture = "elevated" (§12.4.2):
    Syncelium sends Chaff push notifications at Poisson-distributed
    intervals (default λ = 0.1/min; 待实测验证):
      {
        "aps": { "content-available": 1 },
        "epo": { "signal": "chaff" }
      }

  Exine client behavior on receiving Chaff [V7.1-FIX]:
    • Do NOT connect to server
    • Do NOT wake EpoCryptoMachine
    • Do NOT send a dedicated ACK response
    • Instead, piggyback a 1-byte chaff_consumed flag on the NEXT
      real outbound request to Syncelium (any authenticated API call
      or EpoSync heartbeat qualifies)
    • Log: CHAFF_PUSH_RECEIVED (debug level only)

  Server-side Chaff liveness tracking [V7.1-FIX]:
    • Syncelium maintains a per-device chaff_last_ack timestamp,
      updated whenever a chaff_consumed flag is observed in any
      inbound request from that device
    • If no chaff_consumed flag is received within a randomized
      window of 20–28 hours (uniform jitter), the device is
      automatically removed from the Chaff push roster
    • The device can re-enable Chaff by explicitly requesting it
      (via settings API or next session negotiation)
    • Rationale: avoids accumulating push overhead for devices that
      are offline or have uninstalled the client

  Known privacy trade-off disclosure (Principle 4) [V7.1-FIX]:
    The chaff_consumed piggyback mechanism introduces a coarse-grained
    "device is periodically online" signal visible to the Syncelium
    operator. This is a KNOWN and DISCLOSED trade-off:
      • Chaff has NEVER claimed to hide device liveness from the
        operating server — the server already knows when devices
        connect for real messages
      • Chaff's threat model targets THIRD-PARTY NETWORK OBSERVERS
        who cannot distinguish real push traffic from Chaff traffic
      • The 20–28h jitter window prevents the operator from inferring
        precise online schedules; it reveals only "alive within the
        last ~24h" — information the server already possesses from
        normal authenticated sessions
      • Explicit boundary statement [V7.1-FIX]: 在 Chaff 已启用的设备子集内，
        服务器可区分已产生真实请求的活跃设备与尚未产生真实请求的设备，但这
        不构成新的信息暴露——服务器本身在每次收到真实请求时就已知道设备活跃。
        若用户关闭 Chaff，此区分机制完全不生效——服务器不向该设备发送 Chaff，
        因此也无从区分。Chaff 机制从未承诺向运营方隐藏设备的在线/请求时序，
        其防御对象始终是第三方网络观察者

Defaults:
  standard posture:  Chaff pushes DISABLED (no unnecessary overhead)
  elevated posture:  Chaff pushes ENABLED (default)

User override:
  Users may manually enable/disable Chaff pushes regardless of
  security_posture. The configuration UI must display:
    "Chaff pushes add fake push notifications to obscure your
     message timing from network observers. This increases
     battery usage slightly. Platform vendors (Apple, Google)
     can still distinguish real from fake pushes."

Battery impact estimate: ~1-3% additional daily drain at λ=0.1/min
(待实测验证 — requires device-specific benchmarking).
```

---

## § 27 — Open Issues and Future Work `[V7.1-NEW]`

> Items in this section are acknowledged gaps, deferred features, or areas requiring further research. They are NOT part of the v7.1 specification and carry no normative weight. They are listed here to prevent future rediscovery and to guide v7.2+ planning.

| # | Topic | Description | Blocking? | Target |
|---|-------|-------------|-----------|--------|
| OI-01 | Shamir Secret Sharing for Recovery Key | Split 24-word mnemonic into M-of-N shares for social recovery. Requires key ceremony UX design and share distribution protocol. 与 §4.7 已落地的轻量级 Trusted Contact Recovery（仅恢复账号访问层，不重建历史数据密钥）为互补而非替代关系；OI-01 仍代表未来更高保证强度（含历史数据可恢复性）的社交恢复路径。 | No | v7.3+ |
| OI-02 | Zero-Knowledge Proof diagnostic beacons | ZKP-based server health attestation without revealing operational details. Requires zkSNARK or Bulletproof library integration. | No | v7.3+ |
| OI-03 | Hashcash Proof-of-Work for federation | CPU cost per federation handshake to prevent automated spam. Requires calibration against mobile CPU budgets. | No | v7.2+ |
| OI-04 | Semantic macro mapping layer | Mapping between EpoCanvas protocol events and upstream specification events for client interoperability. Requires formal protocol gap analysis. | No | v7.2+ |
| OI-05 | Per-sender Sovereign Room rate limiting | Current DoS defense (§23) is per-recipient because blind routing hides sender identity. Per-sender limits require protocol extension (e.g., sender-committed hash in ciphertext header). | No | v7.2+ |
| OI-06 | Distribution presets (normative) | Turnkey configuration packages combining axis values, trust certificate requirements, and deployment scripts. §12.4.6 provides non-normative examples; normative presets are v7.2+ scope. | No | v7.2 |
| OI-07 | Mobile Wasm memory model validation | The 128 MB cap (§12.4.3) and memory pressure probe (§7.3) are based on observed WebKit behavior. Formal validation across iOS versions, Android WebView variants, and emerging Wasm runtimes is needed. | No | Ongoing |
| OI-08 | SLA benchmark suite | §18 targets are all labeled "待实测验证". A reproducible benchmark suite on SRH-class hardware is needed to convert these from design targets to validated baselines. | Yes (for P5-1) | v7.1 implementation phase |
| OI-09 | custom_trust_roots.json "none" mode security boundary | The NO_REVOCATION_INFRASTRUCTURE mode (§3.5) trades revocation capability for operational sovereignty. The security boundary of this trade-off — specifically, the attack surface of permanently-valid certificates in small community networks — requires community operational experience to validate. | No | Community review |
| OI-10 | token_version event-driven cache throughput | The event-driven cache invalidation approach (§4.3.1) has not been load-tested at scale. The maximum sustainable request rate with per-request token_version validation (even with Redis pub/sub invalidation) needs empirical measurement under realistic concurrent session counts. | No | v7.1 implementation phase |
| OI-11 | Minimal forensic log legal standing | The `minimal_forensic_log.jsonl` produced by `zero_audit` mode (§12.4.1) records 5 event types with Ed25519 signatures but without hash-chain integrity. Its admissibility as evidence in regulatory or legal proceedings has not been reviewed by legal counsel. | No | Legal review |
| OI-12 | §18 mixed-metric decomposition validation | The local/network component split for mixed metrics (§18.3) is based on architectural analysis, not empirical measurement. A test methodology that isolates local computation time from network round-trip time under controlled conditions is needed to validate the decomposition. | No | v7.1 implementation phase |
| OI-13 | Worker pool 扩展性与静态绑定扩展方案 `[V7.1-FIX]` | Worker 池规模由 `hardware_profile` 决定（`constrained`=2 / `standard`=3 / `performance`=4），但当前 `spawnWorkerPool()` 硬编码为 3 且 §7.1 的静态角色绑定方案（P0→Worker-0 EXCLUSIVE / P1→Worker-1 / P2→Worker-2）未定义如何扩展到 2 或 4 个 Worker；该扩展机制与无锁工作窃取队列方案一并延后至 v7.2 评估。 | No | v7.2+ |
| OI-15 | Federated Trusted Contact Recovery | v7.1 TCR assumes requester and all Trusted Contacts share one Syncelium instance. Cross-instance TCR requires a new federation message type and independent threat modeling of malicious/compromised federation partners forging or suppressing vouch requests. | No | v7.2+ |

> OI-14 (`contact_established` primitive) and OI-16 (circuit breaker appeal path) from the prior draft are RESOLVED as of this revision — see §4.7 "Contact Establishment Record" and "Operator Appeal Path" respectively. Historical reference only; no longer open.

---

*Document Version: ECCP v7.1 — Canonical Edition*
*Status: Authoritative — supersedes V4, V5, V6, V7.0 and all supplemental documents*
*Date: 2026-06-30*
*This document is self-contained. No prior version is required for understanding.*
*Authority: Conflicts with any other document are resolved in favor of this document.*
*Next version trigger: Any architectural layer decision change, new protocol support, or critical security audit finding.*
