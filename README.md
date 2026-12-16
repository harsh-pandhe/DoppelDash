<div align="center">
  <img src="docs/assets/hero_bento.png" alt="DoppelDash — Multi-Tenant Expense, Leave & Travel Platform" width="100%" />
</div>

<div align="center">

# DoppelDash — Multi-Tenant Enterprise Operations Platform (Web & Mobile)

**Role-aware global search, approval chains, audit trails, IMAP mail integration, and native Flutter Android client built for enterprise workflows.**

<p>
  <img src="https://img.shields.io/badge/Domain-Multi--Tenant_Enterprise_Operations-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Launch_Readiness_%281%2C071_Web_Tests_%2B_442_Mobile_Tests%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `DoppelDash`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `DoppelDash-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Enterprise operations teams frequently juggle disconnected spreadsheets and legacy tools for stakeholder CRM, leave management, travel itineraries, and itemised expense claims—creating audit blind spots, manual approval bottlenecks, and security gaps around private medical/HR attachments.

### The Solution
**DoppelDash** is a security-hardened, multi-tenant operations suite spanning a Next.js 16 / React 19 web console, a Node.js + MongoDB backend with strict `orgId` route scoping, and a native Flutter Android client with TOTP/email 2FA and Play Store entitlements.

### Key Capabilities
- **Multi-Tenant Enterprise Core**: Full `orgId` route scoping, organization self-signup, RBAC approval chains, and plain-English audit trails.
- **Integrated Operational Modules**: Stakeholder CRM, Leave Management (LMS) with purpose-bound private medical attachments, Travel itineraries, and itemised Expense Claims.
- **Security-Hardened Architecture**: SSRF policy on user-configured mail hosts, DB-outage fail-closed wrapper, lease-based cron claims, Bearer + refresh-token rotation, and TOTP/email 2FA.
- **Native Flutter Android Companion**: Full mobile parity (442 passing CI tests) with Play Store subscription entitlements alongside 1,071 passing web tests.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Web CI Test Gate** | `1,071 passing tests` | Covers CRM, LMS, RMS, auth, RBAC, and ~40 hardened validation routes |
| **Mobile CI Test Gate** | `442 passing tests` | Native Flutter Android client for leave, travel itineraries, and expense claims |
| **Security Hardening** | `Zero-trust multi-tenancy` | `orgId` scoping, SSRF mail-host policy, fail-closed DB outage wrapper, lease-locked crons |
| **Document Privacy** | `Purpose-bound reads` | Authenticated multi-file medical & itinerary attachments with audit trails |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Web["React / Next.js Web Console"] --> API["Node.js Multi-Tenant API (orgId RBAC + Audit)"]
  Mobile["Flutter Android App (TOTP 2FA)"] --> API
  API --> DB["MongoDB (Fail-Closed + Lease Locks)"]
  API --> Mail["IMAP / SMTP Policy Gateway"]
  API --> Docs["Purpose-Bound Private Document Store & PDF/Excel Exports"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Client as Web Console / Flutter Android
  participant Auth as Auth & 2FA Gate (Bearer + TOTP)
  participant API as Multi-Tenant API (orgId Scope)
  participant DB as MongoDB (Fail-Closed + Leases)
  participant Vault as Private Document & Audit Store
  Client->>Auth: Login + 2FA method (TOTP / Email)
  Auth-->>Client: Rotating Bearer + Refresh Token
  Client->>API: Submit Leave / Travel / Itemised Expense
  API->>DB: Scoped write within orgId boundary
  API->>Vault: Store purpose-bound attachment + plain-English audit entry
  API-->>Client: Approval chain update & branded PDF/Excel export
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> DraftClaim: Create Leave / Travel / Expense
  DraftClaim --> Submitted: Attach Purpose-Bound Docs
  Submitted --> ManagerReview: Route via orgId Approval Chain
  ManagerReview --> RevisionRequested: Per-Line Rejection
  RevisionRequested --> Submitted: Owner Edit & Resubmit
  ManagerReview --> Approved: Audit Entry Recorded
  Approved --> Exported: Branded PDF / Excel Settlement
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Multi-Tenant Core** | `orgId` Scoped API | Organization self-signup, RBAC approval chains, role-aware global search, and plain-English audit logs. |
| **CRM, LMS & Travel/Expense** | Unified Operations | Stakeholder CRM with Outlook/IMAP integration, leave workflows, travel itineraries, and per-line expense review. |
| **Auth & Mobile Parity** | Bearer + TOTP 2FA | Refresh-token rotation, explicit TOTP/email second factor, and Flutter Android Play-subscription entitlements. |
| **Resilience & Safety** | Fail-Closed Architecture | DB-outage fail-closed wrapper, lease-based cron claims, SSRF filtering on mail hosts, and branded PDF/Excel exports. |

### Technology Stack
`TypeScript` `React 19` `Next.js 16` `Node.js` `Express` `MongoDB` `Flutter` `Play Billing`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **Enterprise Security & 40-Route Hardening** | `Completed` | SSRF mail policy, DB fail-closed wrapper, and 1,071 web CI tests. |
| **Flutter Android Feature Parity** | `Completed` | Travel itineraries, itemised expense claims, private leave docs, and 442 mobile tests. |
| **Play Store & Production Cutover** | `In Progress` | Finalizing Play reviewer verification and production cutover checklists. |

### Recent Release Notes

### Security & Public Documentation Split (2026-12-09)
- Moved source code and confidential operational modules to private core repositories; launched public release & documentation portal.

### Launch Readiness & Mobile Parity (2026-10-25)
- Completed staged verification ledgers, SSRF mail-host hardening, ~40 route validation fixes, and 1,071 web CI tests.
- Shipped Flutter Android travel itineraries, itemised expense claims, private multi-file leave documents, and TOTP 2FA.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Are both web and mobile covered by this showcase?</strong></summary>

Yes — this public showcase covers both `DoppelDash-core` (web/API) and `DoppelDash-mobile` (Flutter Android).

</details>

<details>
<summary><strong>Where are security disclosures handled?</strong></summary>

Privately via harshpandhehome@gmail.com as outlined in `SECURITY.md`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

