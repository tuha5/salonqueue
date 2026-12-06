# SalonQueue — System Design

The technical architecture and the key engineering decisions behind SalonQueue.

## High-level architecture

```
Customer (web)  ─┐
                 ├──>  Laravel REST API  ──>  MySQL (relational data)
Shop owner (app)┘         │                 Redis (locks, cache)
                          │                 Firebase (FCM, optional auth)
                          └──>  Node.js Socket.io  ──>  live crowd broadcasts
```

- **Laravel** is the primary REST API — auth, booking, pricing, subscriptions, reports.
- **Node.js** handles real-time concerns — live headcount, queue events, push via Socket.io.
- **MySQL** stores everything relational; **Redis** provides distributed locks; **Firebase** delivers push notifications.

See [system-architecture.svg](../diagrams/system-architecture.svg) for the full diagram.

---

## Key engineering decisions

### 1. Concurrency-safe booking (double-booking prevention)

Two customers trying to book the same chair at the same time must never both succeed. SalonQueue uses three layers, in the style of international ticket-booking systems:

1. **Distributed lock** (Redis) — serializes the critical section across servers, with a 10-second auto-expiry.
2. **Row-level lock** (`SELECT ... FOR UPDATE`) — serializes database inserts on the chair inside an atomic transaction.
3. **Unique constraint** on the 5-minute slot cells — the database itself rejects any overlap.

If all three are bypassed (they can't be), the database unique constraint is the absolute final guard.

### 2. Variable-length slots via 5-minute cells

A booking is not a fixed 30 minutes. Each shop has a base cut length (20 or 25 minutes), and each extra service adds 5–10 minutes. Time is resolved into **5-minute cells**, and a booking claims the cells it needs. A unique key on `(chair, date, cell)` guarantees no overlap, no matter how the durations combine.

### 3. Real-time crowding status

Each shop's "crowded / empty" state is denormalized on the shop record and recomputed on every booking and check-in. When a customer scans a QR and checks in, the shop's headcount updates, and the Node.js layer broadcasts the change to everyone viewing that shop or area — so the whole platform sees live, accurate crowding.

### 4. The discount engine

Discounts apply in a single atomic transaction to prevent double-spend:

1. **Subscription discount** — a flat percentage off (from the 1-year/2-year plan).
2. **Saving-token discount** — the customer's points redeemed as cash, debited with a row lock.

The final price is computed and the tokens debited atomically, so a token can never be spent twice.

### 5. Two clients, one backend

Customer endpoints and shop endpoints live behind the same API, separated by role-based access control (RBAC). The customer never sees shop-management data, and the shop never sees other shops' data — each shop's rows are scoped by `shop_id`.

---

## Database

![Database schema](../diagrams/database-schema.svg)

**Geography:** `divisions → districts → areas → shops` — the nationwide hierarchy (pilot: Chandgaon and Khaja Road, Chattogram).

**Core:** `services`, `stylists`, `chairs` belong to a `shop`; `bookings` reference them and their `slot_cells` (the concurrency cells) and `booking_services` (the multi-service pivot).

**Loyalty:** `plans → subscriptions` and `saving_tokens → token_transactions` power the discount engine.

**Presence:** `checkins` record each QR scan with the serial number and live headcount.

---

## Tech stack

| Concern | Choice | Why |
|---|---|---|
| Mobile | Flutter + Dart | One codebase → Android + iOS |
| State | Riverpod | Predictable, testable state |
| Navigation | GoRouter | Declarative, deep-link friendly |
| API client | Dio | Interceptors for auth + retries |
| Backend | Laravel + Sanctum | Mature REST, auth, migrations |
| Realtime | Node.js + Socket.io | Lightweight fan-out for live status |
| Payments | Bangla QR / bKash / Nagad | What Bangladesh actually uses |
