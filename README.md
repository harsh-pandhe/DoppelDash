<div align="center">

# DoppelDash — Multi-Tenant Enterprise Operations Platform (Web & Mobile)

**Role-aware global search, approval chains, audit trails, IMAP mail integration, and native Flutter Android client built for enterprise workflows.**

<p>
  <img src="https://img.shields.io/badge/Status-Launch_Readiness_%281%2C071_Web_Tests_%2B_442_Mobile_Tests%29-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `DoppelDash`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `DoppelDash-core`.

## Overview

DoppelDash: multi-tenant enterprise operations suite (CRM, LMS, RMS, travel & expense claims) with React web app, Node.js API, and Flutter Android client with TOTP 2FA. Public docs & changelog.

## Key Capabilities

- **Multi-Tenant Enterprise Core**: Full `orgId` route scoping, organization self-signup, RBAC approval chains, and plain-English audit trails.
- **Integrated Operational Modules**: Stakeholder CRM, Leave Management (LMS) with purpose-bound private medical attachments, Travel itineraries, and itemised Expense Claims.
- **Security-Hardened Architecture**: SSRF policy on user-configured mail hosts, DB-outage fail-closed wrapper, lease-based cron claims, Bearer + refresh-token rotation, and TOTP/email 2FA.
- **Native Flutter Android Companion**: Full mobile parity (442 passing CI tests) with Play Store subscription entitlements alongside 1,071 passing web tests.

## High-Level Architecture

```mermaid
flowchart LR
  Web["React / Next.js Web Console"] --> API["Node.js Multi-Tenant API (orgId RBAC + Audit)"]
  Mobile["Flutter Android App (TOTP 2FA)"] --> API
  API --> DB["MongoDB (Fail-Closed + Lease Locks)"]
  API --> Mail["IMAP / SMTP Policy Gateway"]
  API --> Docs["Purpose-Bound Private Document Store & PDF/Excel Exports"]
```

## Technology Stack

| Component / Technology |
|---|
| `TypeScript` |
| `React 19` |
| `Next.js 16` |
| `Node.js` |
| `Express` |
| `MongoDB` |
| `Flutter` |
| `Play Billing` |

## Latest Updates

### Launch Readiness & Mobile Parity (2026-10-25)
- Completed staged verification ledgers, SSRF mail-host hardening, ~40 route validation fixes, and 1,071 web CI tests.
- Shipped Flutter Android travel itineraries, itemised expense claims, private multi-file leave documents, and TOTP 2FA.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
