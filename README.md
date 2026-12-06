# SalonQueue

**A nationwide salon & spa booking platform for Bangladesh** — built for the Bangla QR digital-payments era.

> This repository is a **project portfolio**, not the source code. It documents the product vision, system design, and business case so you can understand the idea, the architecture, and the market opportunity at a glance.

---

## What is SalonQueue?

SalonQueue digitizes how salons and barber shops across Bangladesh manage bookings, queues, and customer loyalty.

- **Customers** book a slot from a mobile web page in under 30 seconds — no app to install.
- **Shop owners** run their business from a dedicated cross-platform app — live queue, bookings, staff, and one-tap monthly reports.

It turns an industry that still runs on phone calls, WhatsApp, and paper into a connected, real-time, cashless experience.

---

## Why now?

Bangladesh Bank made the interoperable **Bangla QR** payment standard **mandatory for all merchants on 1 July 2026** — replacing the old clutter of five or six wallet-specific codes per shop with a single code that works across bKash, Nagad, Rocket, and 46+ banks.

Mobile financial services processed **Tk 21.83 trillion** in 2025 (+25.6% YoY), and **963,000 merchants** were already onboarded by the end of 2025. The payment rails are being built for us — SalonQueue layers booking, queueing, and loyalty on top.

---

## The product

| | Customer | Shop owner |
|---|---|---|
| **Surface** | Mobile web (no app) | Dedicated app (Android + iOS) |
| **Why** | Booking is a 30-second, one-off task | It's their business, used all day |
| **Does** | Discover salons, book, check queue, QR check-in | Live queue, bookings, staff, reports |

---

## System design

### Architecture

![System architecture](images/system-architecture.png)

Three tiers — Flutter client → Laravel + Node.js services → MySQL / Redis / Firebase — with a three-layer concurrency guard (Redis lock → row lock → unique constraint) and an atomic discount engine.

### Two-client SaaS model

![Two-client SaaS](images/two-client-saas.png)

One backend serves both the customer web experience and the shop-owner app through role-based access.

### Database schema

![Database schema](images/database-schema.png)

Nationwide geography (divisions → districts → areas → shops) feeds services, stylists, chairs, and cell-based bookings, with plans, subscriptions, and saving tokens powering the loyalty engine.

### Feature map

![Feature map](images/feature-map.png)

---

## Business model

Three recurring revenue streams:

1. **Shop subscription** — monthly/yearly fee for the app and dashboard.
2. **Commission** — a percentage of each booking (default 10%).
3. **Customer memberships** — 1-year and 2-year saver plans with flat discounts.

---

## Documents

- 📄 **[Investor pitch](pitch/SalonQueue-Investor-Pitch.docx)** — the full business case, market data, and roadmap.
- 📖 **[Product & architecture overview](docs/product-overview.md)** — how the product works end to end.
- 🧭 **[System design](docs/system-design.md)** — the technical architecture and engineering decisions.

---

## Tech stack

| Layer | Technology |
|---|---|
| Mobile | Flutter · Dart (Riverpod, GoRouter, Dio) |
| Backend | Laravel (REST) + Node.js (realtime) |
| Data | MySQL · Redis · Firebase |
| Payments | Bangla QR · bKash · Nagad |

---

## Status

**Version 1** — core booking, live queue, QR check-in, and reporting are designed and prototyped. Payments, deep loyalty (prepaid/session cards), and the shop dashboard are the next milestones.

---

*This is a concept and portfolio repository. No source code is included.*
