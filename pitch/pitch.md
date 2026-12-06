# SalonQueue — A Nationwide Salon & Spa Booking Platform for Bangladesh

## 1. Executive Summary

SalonQueue is a software-as-a-service (SaaS) platform that digitizes how salons and barber shops across Bangladesh manage bookings, queues, and customer loyalty. Customers discover nearby salons and book a time slot from a mobile web page in under thirty seconds — no app installation required. Shop owners run their entire business from a dedicated cross-platform app, managing bookings, staff, queues, and monthly sales reports with one tap.

The business rides a decisive national tailwind: Bangladesh Bank made the interoperable **Bangla QR** payment standard mandatory for all merchants on 1 July 2026. This single policy removes the single biggest barrier to digital commerce in the country — fragmented, wallet-by-wallet payments — at precisely the moment SalonQueue is ready to capture the shift. We are building the digital backbone for an industry of hundreds of thousands of small shops that today still runs on paper, phone calls, and WhatsApp.

We are seeking seed investment to build the shop-owner application, the customer web experience, and the payment integration, and to launch in the Chattogram pilot corridor (Chandgaon and Khaja Road) before scaling nationwide.

---

## 2. The Problem

Salon and barber shops are the highest-frequency personal-care retail business in Bangladesh, yet almost none of them operate digitally. Three problems persist for every shop:

1. **Queues are invisible and painful.** Customers arrive, wait an hour, and leave frustrated. Shops lose customers during rush hours and sit empty during idle hours.
2. **Bookings run on phone calls and WhatsApp.** The front desk misses calls, double-books the same barber, and has no record of who is coming when.
3. **Customer relationships are locked in the owner's memory.** No membership, no loyalty, no way to bring a customer back — so revenue depends entirely on walk-ins.

For the customer, the experience is no better: they cannot see which nearby shop is free, cannot book ahead, and have no way to know their queue position without physically waiting in the shop.

---

## 3. The Solution

SalonQueue replaces this chaos with one platform, delivered through two interfaces matched to each user's needs.

**For customers — a website, not an app.** Booking a haircut is a thirty-second, one-off task. No one installs an app for that. Customers open a link, see salons near them with live "crowded / empty" status, pick a service, a barber, and a time, and book instantly. Before their slot, an optional automatic alarm and a push reminder ensure they show up on time.

**For shop owners — a dedicated app.** This is their business, run all day, every day. The app gives them a live queue, booking management, staff and chair control, and a one-tap monthly sales report as a shareable sheet. It is a tool they will use constantly — which is precisely why they will pay for it.

**Under the hood, one backend.** A single Laravel API with a Node.js real-time layer serves both interfaces, so the customer's booking and the shop's dashboard are always in sync.

---

## 4. The Market Opportunity

Bangladesh is undergoing a structural shift to digital payments, and SalonQueue is positioned at the center of it.

- **Bangla QR is now mandatory.** Since 1 July 2026, every merchant must accept the single interoperable QR code that works across bKash, Nagad, Rocket, and more than 46 banks — replacing the old clutter of five or six separate codes per shop.
- **The digital payment base is enormous.** Mobile financial services processed **Tk 21.83 trillion** in 2025, up 25.6% year on year. bKash alone serves over 80 million users. Merchant payments grew 15.9% to **Tk 960 billion**.
- **963,000 merchants** were already onboarded to Bangla QR by the end of 2025, and banks are adding thousands daily. Bangladesh Bank targets 80% digital transactions within a decade.
- **The salon sector is vast and untouched.** Beauty and personal-care services are high-frequency, high-loyalty purchases — the ideal profile for a booking-and-membership platform. No dominant digital player yet serves them.

The insight is timing: the government is building the payment rails and forcing merchants onto them. SalonQueue layers the business logic — booking, queueing, and loyalty — on top of rails that are being built for us.

---

## 5. Business Model

SalonQueue earns through three recurring revenue streams, all aligned with the growth of its shop network.

| Stream | Description |
|--------|-------------|
| **Shop subscription** | Shop owners pay a monthly or yearly fee for the app and dashboard. |
| **Commission** | A percentage of each booking value (default 10%). |
| **Customer memberships** | Optional 1-year and 2-year "saver" plans give customers a flat discount on every service, generating prepaid recurring revenue. |

The model is a classic SaaS flywheel: each new shop brings both a subscription and a stream of customer transactions, and each customer booking deepens the shop's dependence on the platform.

---

## 6. Competitive Advantage

Three moats protect SalonQueue as the market matures.

1. **The two-interface design.** Customers get friction-free web booking; shops get a dedicated app. Most competitors force one app on everyone, which neither side actually wants.
2. **Concurrency-safe booking.** Our slot engine uses three layers of protection — distributed locks, row-level database locks, and a unique constraint — so two customers can never double-book the same chair or barber, even under load.
3. **Loyalty built in.** Membership plans, saving tokens, and a recall system (reaching customers ~25 days after their last visit) turn one-time walk-ins into repeat revenue — the proven engine of the Chinese salon model, adapted for Bangladesh.

---

## 7. Product Roadmap

| Phase | Focus | Deliverable |
|-------|-------|-------------|
| **V1 (now)** | Core booking + queue + check-in + reports | Laravel backend, Flutter app, customer web |
| **V2** | Payments via Bangla QR / bKash / Nagad | One-tap digital checkout for shops and customers |
| **V3** | Membership depth | Prepaid cards, session cards, package deals, referral |
| **V4** | National scale | Multi-city rollout, partner onboarding, analytics |

---

## 8. The Ask

We are raising seed funding to complete V1, integrate payments, and launch in the Chattogram pilot corridor. The funds will cover development, server infrastructure, and initial merchant onboarding.

With the payment rails now mandatory and merchant onboarding accelerating daily, the window to become the default digital layer for Bangladesh's salon industry is open now — and it will not stay open long.

---

## 9. Sources

Market figures are drawn from Bangladesh Bank and public reporting (2025–2026): MFS transaction value of Tk 21.83 trillion; merchant payment growth to Tk 960 billion; 963,000 Bangla QR merchants by end-2025; the 1 July 2026 nationwide Bangla QR mandate; and the Merchant Discount Rate discussion reported by The Daily Star and United News of Bangladesh.
