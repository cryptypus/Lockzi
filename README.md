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

> **Notice:** Official application screenshots have not yet been committed to this repository. Visit **[lockzi.net](https://lockzi.net)** to explore the live platform directly.

| Screen | What It Covers | Asset Slot |
| :--- | :--- | :--- |
| **Homepage** | Dark-first landing experience, platform comparison, supported payment providers, and creator onboarding entry points. | `docs/screenshots/homepage.png` *(placeholder)* |
| **Creator Dashboard** | Unified workspace for content management, order tracking, revenue summaries, analytics charts, payouts, disputes, and support. | `docs/screenshots/dashboard.png` *(placeholder)* |
| **Content Upload Interface** | Multi-format uploader supporting file bundles, locked text, protected links, gift codes, pricing modes, thumbnails, and blurred preview galleries. | `docs/screenshots/upload.png` *(placeholder)* |
| **Content Viewing Page** | Shareable product pages (`/u/@username/l/<slug>`) with configurable blurred previews, pricing selectors, ratings, reviews, and unlocked file viewing. | `docs/screenshots/content-view.png` *(placeholder)* |
| **Storefronts & Marketplace Discovery** | Public creator storefronts (`/u/@username`) with custom banners, accent themes, announcements, verified creator badges, and featured listings. | `docs/screenshots/storefront.png` *(placeholder)* |
| **Checkout Interface** | Slide-out multi-item cart drawer and embedded **Stripe Elements** checkout with saved payment methods, instant order unlock, and invoices. | `docs/screenshots/checkout.png` *(placeholder)* |

---

## Features

### Content Management
- **Multi-Format Digital Products** — Publish downloadable files (PDFs, videos, images, and multi-file bundles up to 50 files / 800 MB for paid items, or 100 MB for free items), locked text posts, protected links, and digital gift codes with automated inventory tracking.
- **Shareable Content Links & Storefronts** — Every listing receives a dedicated share link (`/u/@username/l/<slug>`) alongside a customizable creator storefront (`/u/@username`) featuring custom banners, accent colors, bios, announcements, and store popups.
- **Configurable Blurred Previews** — Upload cover thumbnails and preview image galleries with adjustable blur levels so buyers can preview listings before unlocking.
- **Flexible Pricing Models** — Support for fixed-price paid content, free downloads, *Set Your Own Price* with creator-defined minimums, and *Pay What You Want* voluntary contributions on free items.

### Creator Monetization
- **90 / 10 Revenue Split** — Creators keep 90% of every paid sale with zero recurring subscription fees.
- **Stripe Connect Payouts** — Creators onboard through Stripe Connect Express for destination-charge splits, balance tracking, configurable payout thresholds, and withdrawals.
- **Earnings & Analytics Dashboard** — Track views, sales volume, cumulative earnings, daily performance trends, and itemized transaction histories.
- **Promotions & Creator Trust** — Platform coupon support, creator identity verification workflows, and custom creator badges.

### Platform
- **Passwordless Email OTP Authentication** — Frictionless 6-digit email verification sign-in backed by persistent server-side sessions.
- **Shopping Cart & Embedded Checkout** — Multi-item cart drawer and embedded Stripe Elements checkout supporting saved cards (via SetupIntents), automatic receipts, and printable order invoices.
- **Reviews & Ratings** — Verified buyer reviews and ratings displayed across product pages and creator storefronts.
- **Content Access & Order Management** — Dedicated buyer order history with an in-app file viewer modal, direct downloads, unlocked links/text, and redeemed gift code preservation.
- **Disputes, Support & Moderation** — Threaded buyer/seller dispute resolution, refund and chargeback synchronization, support tickets with appeals, and a full admin moderation console.
- **Responsive Dark-First Interface** — Crafted for desktop and mobile browsers, complemented by an Expo / React Native companion mobile workspace.

### Security
- **Rate-Limited OTP Authentication** — Sliding-window per-email and per-IP rate limiting protects OTP generation and verification against brute-force and abuse.
- **JWT & Active Session Validation** — Signed `HS256` JWT tokens are validated against active database sessions on authenticated requests, supporting immediate session revocation and account status enforcement (bans, suspensions, and locks).
- **Purchase-Gated Access Control** — Locked files, text, links, and gift codes are protected behind server-side authorization and verified purchase checks.
- **PCI-Scoped Payment Processing** — Card details are collected client-side through Stripe Elements and processed by Stripe; incoming Stripe webhooks are cryptographically verified via `stripe-signature`.
- **Edge & Operational Safeguards** — Strict CORS origin allowlisting, HTTPS edge routing through Cloudflare, and admin audit logging for moderation actions.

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
- [ ] **Production Database & Infrastructure Scaling** — Full PostgreSQL production deployment with Alembic migrations, Redis-backed distributed rate limiting, and cloud object storage.
- [ ] **Verified Product Screenshots** — Capture and publish high-resolution screenshots of the live homepage, creator dashboard, uploader, storefronts, content viewer, and checkout flow.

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
