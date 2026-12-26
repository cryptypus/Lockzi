<div align="center">

<a href="https://lockzi.net">
  <img src="docs/assets/lockzi-banner.png" alt="Lockzi — Upload. Lock. Share. Earn." width="100%" />
</a>

<br /><br />

<h1>Lockzi</h1>

<p><strong>Upload. Lock. Share. Earn.</strong></p>

<p>
  An independently developed and maintained full-stack creator monetization platform for uploading, locking, selling, and securely sharing digital content through clean, customizable links — where creators keep <strong>90% of every sale</strong>, free forever.
</p>

<p>
  <a href="https://lockzi.net">
    <img src="https://img.shields.io/badge/Website-lockzi.net-00D632?style=for-the-badge&labelColor=0A2E14" alt="Website: lockzi.net" />
  </a>
  <a href="mailto:support@lockzi.net">
    <img src="https://img.shields.io/badge/Support-support%40lockzi.net-00D632?style=for-the-badge&labelColor=0D1117" alt="Support: support@lockzi.net" />
  </a>
  <img src="https://img.shields.io/badge/Creator_Share-90%25-00D632?style=for-the-badge&labelColor=0D1117" alt="90% Creator Revenue Share" />
  <img src="https://img.shields.io/badge/Plans-Free_Forever-00D632?style=for-the-badge&labelColor=0D1117" alt="Free Forever" />
</p>

<p>
  <a href="#overview">Overview</a> &middot;
  <a href="#product-showcase">Showcase</a> &middot;
  <a href="#features">Features</a> &middot;
  <a href="#technology-stack">Tech Stack</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="#project-structure">Project Structure</a> &middot;
  <a href="#roadmap">Roadmap</a> &middot;
  <a href="#contact">Contact</a>
</p>

</div>

---

## Overview

**Lockzi** is a solo-engineered, independently maintained full-stack creator monetization platform built for creators and developers who want a direct, uncluttered way to sell digital content online.

Instead of gating essential tools behind recurring monthly subscriptions or taking 20–50% of creator earnings, Lockzi lets creators upload files, text, protected links, or digital gift codes, configure pricing and blurred previews, and publish a shareable link or custom storefront in minutes. Buyers check out seamlessly through embedded **Stripe Elements**, receive immediate access to unlocked orders, and creators track analytics, earnings, and **Stripe Connect** payouts from a unified dark-first dashboard.

### Core Philosophy

| Principle | How Lockzi Delivers It |
| :--- | :--- |
| **90% Creator Revenue Share** | Creators keep **90%** of every paid sale, with a flat **10%** platform fee and transparent fee tracking. |
| **Free Forever** | No monthly subscriptions, no paid creator tiers, and no paywalled platform features. |
| **Protected Digital Distribution** | Files, links, text posts, and gift codes stay locked until purchase and ownership are verified. |
| **Simple Monetization** | Publish fixed-price, free, custom-priced, or pay-what-you-want listings in a single upload workflow. |
| **Independent Craft** | Designed, engineered, and operated end-to-end as an independent solo-developed software product. |

---

## Product Showcase

Explore the live platform at **[lockzi.net](https://lockzi.net)**.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/dashboard.png" alt="Lockzi — Upload Content" width="100%" />
      <br />
      <strong>Upload Content</strong>
      <br />
      <sub>Multi-format uploader (Files, Text, Link, Gift Cards) with live preview.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/analytics.png" alt="Lockzi — Creator Analytics" width="100%" />
      <br />
      <strong>Analytics</strong>
      <br />
      <sub>Views, sales, growth metrics, 7-day trend charts, and top-performing content.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/content.png" alt="Lockzi — My Content" width="100%" />
      <br />
      <strong>My Content</strong>
      <br />
      <sub>Manage locked, unlocked, and draft listings with views, sales, and pricing.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/orders.png" alt="Lockzi — My Orders" width="100%" />
      <br />
      <strong>My Orders</strong>
      <br />
      <sub>Access purchased content, manage downloads, and leave buyer reviews.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/disputes.png" alt="Lockzi — Disputes" width="100%" />
      <br />
      <strong>Disputes</strong>
      <br />
      <sub>Track and resolve buyer disputes, chargebacks, and refund requests.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="docs/screenshots/support.png" alt="Lockzi — Support" width="100%" />
      <br />
      <strong>Support</strong>
      <br />
      <sub>Built-in ticket management, appeals, FAQs, and direct support access.</sub>
    </td>
  </tr>
</table>

---

## Features

### Content Management
- **Multi-Format Uploads** — Sell files (PDFs, videos, images, bundles up to 50 files / 800 MB), locked text, protected links, and gift codes with stock tracking.
- **Links & Storefronts** — Shareable product links and customizable creator storefronts with banners, accent colors, announcements, and popups.
- **Blurred Previews** — Configurable thumbnails and blurred preview galleries before purchase.
- **Flexible Pricing** — Fixed-price, free, *Set Your Own Price* (with minimums), and *Pay What You Want*.

### Creator Monetization
- **90 / 10 Split** — Creators keep 90% of every paid sale with zero subscriptions.
- **Stripe Connect Payouts** — Express onboarding, automated splits, balance tracking, and withdrawals.
- **Earnings & Analytics** — Views, sales, growth trends, revenue summaries, and transaction history.
- **Coupons & Verification** — Platform coupons, creator verification, and custom badges.

### Platform
- **Email OTP Sign-In** — Passwordless 6-digit email verification with persistent sessions.
- **Cart & Checkout** — Multi-item cart drawer, embedded Stripe Elements checkout, saved cards, receipts, and invoices.
- **Reviews & Access** — Buyer reviews and ratings, order history, in-app file viewer, and instant unlocks.
- **Disputes & Support** — Threaded dispute resolution, refund/chargeback sync, support tickets, appeals, and moderation tools.

### Security
- **Rate-Limited OTP** — Sliding-window per-email and per-IP rate limiting on OTP requests and verification.
- **JWT + Active Sessions** — `HS256` tokens validated against live database sessions with instant revocation and moderation enforcement.
- **Purchase-Gated Content** — Server-side authorization verifying ownership before unlocking files, links, text, or codes.
- **Stripe & Edge Protection** — Client-side Stripe Elements card handling, `stripe-signature` webhook verification, CORS allowlisting, Cloudflare HTTPS routing, and admin audit logs.

---

## Technology Stack

### Frontend
![Next.js 16](https://img.shields.io/badge/Next.js_16-0D1117?style=flat-square&logo=nextdotjs&logoColor=ffffff)
![React 19](https://img.shields.io/badge/React_19-0D1117?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-0D1117?style=flat-square&logo=shadcnui&logoColor=ffffff)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0D1117?style=flat-square&logo=framer&logoColor=ffffff)
![Recharts](https://img.shields.io/badge/Recharts-0A2E14?style=flat-square)
![Zod](https://img.shields.io/badge/Zod-0D1117?style=flat-square&logo=zod&logoColor=3E67B1)

### Backend & Data
![Python](https://img.shields.io/badge/Python_3.11+-0D1117?style=flat-square&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=009688)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0_Async-0D1117?style=flat-square&logo=sqlalchemy&logoColor=D71F00)
![Alembic](https://img.shields.io/badge/Alembic-0A2E14?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic_v2-0D1117?style=flat-square&logo=pydantic&logoColor=E92063)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Production_Target-0A2E14?style=flat-square&logo=postgresql&logoColor=4169E1&labelColor=0D1117)
![SQLite](https://img.shields.io/badge/SQLite_aiosqlite-Local_Dev-0A2E14?style=flat-square&logo=sqlite&logoColor=003B57&labelColor=0D1117)

### Payments, Infrastructure & Mobile
![Stripe Connect](https://img.shields.io/badge/Stripe_Connect-0D1117?style=flat-square&logo=stripe&logoColor=635BFF)
![Stripe Elements](https://img.shields.io/badge/Stripe_Elements-0D1117?style=flat-square&logo=stripe&logoColor=635BFF)
![Cloudflare](https://img.shields.io/badge/Cloudflare-0D1117?style=flat-square&logo=cloudflare&logoColor=F38020)
![Netlify](https://img.shields.io/badge/Netlify-0D1117?style=flat-square&logo=netlify&logoColor=00C7B7)
![Expo](https://img.shields.io/badge/Expo-0D1117?style=flat-square&logo=expo&logoColor=ffffff)
![React Native](https://img.shields.io/badge/React_Native-0D1117?style=flat-square&logo=react&logoColor=61DAFB)

---

## Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Layer"]
        WEB["Next.js 16 Web App<br/>(TypeScript · Tailwind · shadcn/ui · Stripe Elements)"]
        MOB["Expo / React Native<br/>(Companion Mobile Workspace)"]
    end

    EDGE["Cloudflare<br/>(HTTPS Edge & Tunnel Routing)"]

    subgraph Backend["FastAPI Backend (Python · Async)"]
        AUTH["Authentication<br/>(Email OTP · Rate Limiter · JWT Sessions)"]
        CORE["Platform Services<br/>(Content · Storefronts · Orders · Reviews · Disputes · Admin)"]
        PAY["Payment Service<br/>(Stripe Connect · PaymentIntents · Webhook Verifier)"]
    end

    subgraph Storage["Persistence & Content Storage"]
        DB["SQLAlchemy Async ORM<br/>(SQLite Local / PostgreSQL Production)"]
        FILES["Content & Media Storage<br/>(Files · Thumbnails · Blurred Previews)"]
    end

    subgraph External["External Providers"]
        STRIPE["Stripe<br/>(Elements · Connect Express · Webhooks)"]
        SMTP["SMTP Relay<br/>(OTP Codes & Purchase Receipts)"]
    end

    WEB --> EDGE
    MOB --> EDGE
    EDGE --> AUTH
    EDGE --> CORE
    EDGE --> PAY

    WEB -.->|"Client-Side Card Input"| STRIPE
    AUTH --> DB
    AUTH --> SMTP
    CORE --> DB
    CORE --> FILES
    CORE --> SMTP
    PAY --> DB
    PAY <-->|"Charges · Splits · Refunds · Events"| STRIPE
```

---

## Project Structure

```text
Lockzi/
├── Backend/
│   ├── run.py                  # Uvicorn development server entry point
│   ├── requirements.txt        # Python dependencies
│   └── app/
│       ├── main.py             # FastAPI app initialization, CORS, and lifespan hooks
│       ├── config.py           # Application configuration (auth, uploads, fees, Stripe, SMTP)
│       ├── database.py         # Async SQLAlchemy engine, sessions, and schema initialization
│       ├── dependencies.py     # JWT validation, active session checks, and moderation guards
│       ├── api/                # Domain route handlers (auth, content, storefronts, payments, payouts, disputes, admin)
│       ├── models/             # SQLAlchemy ORM models (users, content, transactions, reviews, disputes, admin)
│       ├── schemas/            # Pydantic v2 request and response schemas
│       └── services/           # Business logic (auth/JWT, Stripe Connect & Elements, email, rate limiting, admin)
│
├── Frontend/
│   ├── next.config.js          # Next.js configuration
│   ├── tailwind.config.ts      # Tailwind CSS design tokens and theme config
│   ├── netlify.toml            # Netlify Next.js deployment config
│   ├── components.json         # shadcn/ui component configuration
│   ├── app/                    # Next.js App Router pages
│   │   ├── page.tsx            # Marketing homepage
│   │   ├── auth/               # Passwordless email OTP sign-in
│   │   ├── dashboard/          # Creator dashboard (upload, content, orders, earnings, analytics, payouts, disputes)
│   │   ├── u/[username]/       # Public creator storefronts, reviews, and shareable content pages (/l/[slug])
│   │   ├── checkout/           # Embedded Stripe Elements checkout
│   │   ├── orders/             # Buyer order history, unlocked content access, and invoices
│   │   ├── settings/           # Profile, storefront customization, verification, and saved payment methods
│   │   └── admin/              # Moderation console, verification, coupons, badges, disputes, and audit logs
│   ├── components/             # UI components, shadcn/ui primitives, cart drawer, and dashboard modules
│   ├── lib/                    # Typed client utilities, cart state, animations, and helpers
│   └── public/                 # Public static icons and payment marks
│
├── Mobile/                     # Expo / React Native companion mobile workspace
│   ├── app/                    # Expo Router screens and creator/buyer tabs
│   ├── assets/                 # Official app icons and splash assets
│   └── app.json                # Expo configuration
│
└── docs/
    └── assets/                 # Public brand assets used in documentation
```

---

## Roadmap

Planned work aligned with Lockzi's active product roadmap:

- [ ] **Cryptocurrency & Blockchain Payments** — On-chain cryptocurrency payment and creator payout rails across supported blockchain networks.
- [ ] **Multi-Currency Conversion** — Automatic currency conversion and localized pricing for global buyers and creators.
- [ ] **Companion Mobile App** — Ship the Expo / React Native creator and buyer mobile experience for iOS and Android.

---

## Feedback & Bug Reports

Lockzi is a closed-source, independently developed platform, and community feedback directly shapes what ships next.

- **Bug Reports** — Open an issue with clear steps to reproduce, expected behavior, and browser/device details.
- **Feature Requests** — Share ideas or creator workflow improvements through GitHub Issues.
- **Security Disclosures** — Please report any security concerns privately to **[support@lockzi.net](mailto:support@lockzi.net)** rather than opening a public issue.

---

## License

**Proprietary — All Rights Reserved.**

No open-source license is granted for Lockzi. All source code, branding, and visual assets remain the proprietary property of Lockzi unless explicitly stated otherwise. For licensing or commercial inquiries, reach out to **[support@lockzi.net](mailto:support@lockzi.net)**.

---

## Contact

- **Website:** [https://lockzi.net](https://lockzi.net)
- **Support:** [support@lockzi.net](mailto:support@lockzi.net)

<br />

<div align="center">
  <a href="https://lockzi.net">
    <img src="docs/assets/lockzi-icon.svg" alt="Lockzi" width="28" />
  </a>
  <br />
  <sub><strong>Lockzi</strong> &mdash; Upload. Lock. Share. Earn.<br />Independently developed and maintained for creators.</sub>
</div>
