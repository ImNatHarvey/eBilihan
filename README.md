<div align="center">
<img width="640.5" height="156.5" alt="eBilihan_Logo" src="https://github.com/user-attachments/assets/3e84729a-a7e1-4497-9b27-c93411f9bff3" />


# eBilihan

**Intelligent point of sale and digital ledger for Philippine sari-sari stores**

[Repository](https://github.com/ImNatHarvey/eBilihan) · [Setup](SETUP.md) · [Deployment](DEPLOY_RUNBOOK.md)

</div>

## Overview

**Where every sari-sari store grows smarter.** eBilihan brings checkout, inventory, digital ledger and identity-gated lending into a mobile-friendly application. It integrates six DICT eGov APIs through a separate Express backend.

## 👥 Collaborators

<!-- Before publishing: replace each MEMBER placeholder everywhere with the correct GitHub username (without @). -->
<div align="center">

<table>
  <tr>
    <td align="center"><a href="https://github.com/ImNatHarvey"><img src="https://github.com/ImNatHarvey.png" width="76" alt="@ImNatHarvey"/><br/><sub><b>@ImNatHarvey</b></sub></a></td>
    <td align="center"><a href="https://github.com/rewisPage"><img src="https://github.com/rewisPage.png" width="76" alt="@rewisPage"/><br/><sub><b>@rewisPage</b></sub></a></td>
    <td align="center"><a href="https://github.com/Lamar101214"><img src="https://github.com/Lamar101214.png" width="76" alt="@Lamar101214"/><br/><sub><b>@Lamar101214</b></sub></a></td>
    <td align="center"><a href="https://github.com/xtyannn"><img src="https://github.com/xtyannn.png" width="76" alt="@xtyannn"/><br/><sub><b>@xtyannn</b></sub></a></td>
    <td align="center"><a href="https://github.com/n4viii"><img src="https://github.com/n4viii.png" width="76" alt="@n4viii"/><br/><sub><b>@n4viii</b></sub></a></td>
  </tr>
</table>

Developed by a five-member hackathon team.

</div>

## 🏆 Recognition

**Top 30 Finalist — eGovPH Hackathon 2026**, selected from 150+ teams nationwide (July 2026). This is a team achievement.

<img width="2339" height="1653" alt="eGovPH Team Certificate" src="https://github.com/user-attachments/assets/ff27097d-d949-4025-87ad-beca0a61bb6e" />

## Project Overview

<!-- INSERT PROJECT COVER HERE: eBilihan banner. Drag the image onto a blank line below this comment in the GitHub editor. -->
<img width="1653" height="930" alt="eBilihan_Banner" src="https://github.com/user-attachments/assets/fbddf19c-c4d2-4fb7-90c6-f54f749cdbe2" />

<!-- ADD OR REPLACE GALLERY IMAGES: eBilihan logo; eGovPH team certificate. Keep only distinct, privacy-cleared images. -->

## Features

| Module | Capabilities |
| --- | --- |
| Point of sale | Barcode/QR scanning, cart, checkout and thermal-style PDF receipts |
| Inventory | Product catalogue, stock monitoring and low-stock thresholds |
| Wallet and lending | Ledger, borrower verification workflow, OTP-gated loan creation and PDF agreements |
| Identity | eGov SSO, NationalID eVerify and Face Liveness workflows |
| Civic reporting | eReport categories and location data; submission implemented but not exercised |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS v4, Zustand, TanStack Query, Radix UI, Recharts |
| Mobile | Capacitor 8, ML Kit barcode scanning, ZXing fallback |
| Backend | Express 5, TypeScript, axios, jsonwebtoken |
| Documents | jsPDF, html2canvas |
| Authentication | eGov SSO and application-issued JWT sessions |

## Architecture

```mermaid
flowchart LR
    A[React and Capacitor client] --> B[Express API]
    B --> C[Server-authoritative ledger]
    B --> D[DICT eGov APIs]
```

The backend holds integration credentials, validates requests and owns financial state. The client contains no government API secrets. The lending policy rejects under-18 borrowers and requires the store owner's own liveness check at or above the configured threshold (default PHP 1,000).

## Integration Status

These are the repository's documented test results, not a claim of production certification.

| API | Verification status |
| --- | --- |
| eGov SSO | End-to-end verified in testing; production URL registration pending DICT administrator |
| eReport | Live read endpoints verified; write implemented but deliberately not exercised because it would file a real complaint |
| eMessage | API accepted the SMS request; real handset delivery not verified |
| NationalID eVerify | Authentication and endpoint validation verified; real card identity match not tested |
| Face Liveness | Hosted session creation verified; physical capture and result threshold not tested |
| eGovPAY | Merchant authentication and request fields validated; payment creation blocked by unresolved digest specification |

The local `egovchain.ts` module is a hash-chained in-memory stand-in, not a live eGovchain integration. The backend's in-memory store is not durable across restarts. The original technical write-up documents the HMAC attempts, API credit considerations and security decisions in more detail: [integration and architecture notes](https://github.com/ImNatHarvey/eBilihan/blob/3385bc5d00ae527462873d371baf90d956d9a971/README.md).

## Getting Started

**Requirements:** Node.js 20.19+ or 22.12+ (compatible with Vite 8), npm 10+, Git. Android development additionally requires Android Studio and JDK 17+.

```bash
git clone https://github.com/ImNatHarvey/eBilihan.git
cd eBilihan
npm --prefix eBilihan-app install
npm --prefix eBilihan-app/server install
```

Create separate `.env` files from the example files in `eBilihan-app/` and `eBilihan-app/server/`. Follow the [credential guide](eBilihanReference/CREDENTIALS_GUIDE.md). Keep all secret values server-side and out of Git.

Start two terminals from the repository root, backend first:

```bash
# Terminal 1
cd eBilihan-app/server
npm run dev
```

```bash
# Terminal 2
cd eBilihan-app
npm run dev
```

Open `http://localhost:5173`. The backend defaults to port 4000; `/health` provides a basic health check. See [SETUP.md](SETUP.md) for the full verification and Android build instructions.

## Deployment and Documentation

- Frontend: Vercel; backend: Render. See [deployment runbook](DEPLOY_RUNBOOK.md).
- [Setup and run](SETUP.md)
- [Credential configuration](eBilihanReference/CREDENTIALS_GUIDE.md)
- [Outstanding DICT questions](eBilihanReference/PORTAL_QUESTIONS.md)

This is a hackathon prototype. Use test identities and approved test environments; never submit fictitious complaints or expose actual citizen records.
