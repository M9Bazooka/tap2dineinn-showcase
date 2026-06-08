# Tap2DineInn

**A QR-based restaurant ordering platform — diners scan, browse, order, track, and pay, all from their table, while restaurants run the floor from a real-time admin and kitchen system.**

🔗 [tap2dineinn.com](https://tap2dineinn.com) · Solo-built, in active development

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Socket.io Client](https://img.shields.io/badge/WebSockets-Realtime-25D366?style=for-the-badge&logo=socketdotio&logoColor=white)

![Project Screenshot](screenshots/hero.png)
*Add a hero screenshot — see [screenshots/SCREENSHOTS_NEEDED.md](screenshots/SCREENSHOTS_NEEDED.md) for the full shot list.*

---

## Overview

Tap2DineInn is a multi-tenant SaaS platform that replaces the "wait to be served" restaurant experience with a QR-driven flow: a diner scans the code on their table, lands directly on that table's live session, browses the menu, places an order, watches it move through the kitchen in real time, and pays — solo or split with the table — without ever flagging down a server. On the other side, restaurant staff get a kitchen display that receives orders the instant they're placed, and owners get a dashboard to manage tables, menus, staff, and revenue.

It's built for independent restaurants and small chains that want a modern ordering experience without committing to expensive POS hardware — the entire customer journey runs in the browser, the entire staff journey runs in the browser, and the only physical artifact is a printed QR code per table.

What makes it technically interesting is that it's not just a CRUD app with a chat bolted on: it's three different real-time surfaces (customer, kitchen, admin) that all need to agree on the state of a table at every instant, a payments layer that has to be correct under concurrent, partial, and failed payments (including splitting one bill across multiple independent Stripe PaymentIntents), and a SaaS billing layer sitting on top of all of it — trial periods, plan upgrades, suspension on failed payment — driven entirely by Stripe webhooks rather than client-side trust.

## Key Features

### For diners (no app, no account)
- **QR table sessions** — scanning a table's QR code creates (or resumes) a live session tied to that table; no login, no app download, just a URL
- **Live menu browsing** — categorised menu with pricing, prep times, and dietary metadata (vegetarian/vegan flags, allergens, ingredients)
- **Cart & customisation** — per-item customisation notes and order-level special instructions
- **Real-time order tracking** — a visual pipeline (*Received → Confirmed → Preparing → Ready → Served*) that updates live via WebSockets as kitchen staff change order/item status, plus a running elapsed-time clock and estimated wait time computed from each item's prep time
- **In-session help requests** — a one-tap "call for help" that pings the kitchen instantly with the table's location
- **Flexible payment** — pay by cash, card, or Stripe; pay the full bill or **split it 2–10 ways**, where each diner gets their own shareable link and their own independent Stripe PaymentIntent to pay from their own phone
- **Two restaurant-configurable payment models** — *pre-order* (pay before the kitchen sees the order) or *post-order* (pay at the end), set per restaurant

### For kitchen staff
- **Live order queue** — new orders and item-level updates land on the kitchen display the instant they're placed, pushed over WebSockets — no polling
- **One-tap status transitions** — move an order (and its items) through *confirmed → preparing → ready → served*, automatically syncing item-level and order-level state and freeing the table when the order is served
- **Help-alert inbox** — see and acknowledge table assistance requests in real time
- **Audio cues** — sound notifications for new orders and alerts so staff don't have to watch the screen

### For restaurant owners/managers (admin dashboard)
- **Live operations dashboard** — active tables, active orders, today's revenue, recent orders, and open help alerts at a glance
- **Table management** — create/edit/delete tables and **generate + download printable QR codes** per table on demand
- **Menu management** — categories and items with pricing, prep times, dietary tags, and one-click availability toggling (instantly reflected on customer menus via `menu:updated`)
- **Staff management** — role-based accounts (`owner` / `manager` / `kitchen` / `waiter`) with activate/deactivate controls
- **Order management** — full order history with detail views and the ability to cancel
- **Configurable settings** — payment mode (pre-order vs post-order), restaurant profile details
- **Subscription billing** — view plan/trial status, subscribe to Basic or Pro, and manage billing through a Stripe customer portal

### For the platform operator (super-admin)
- **Cross-tenant console** — a separate authentication layer (`super_admins`, its own JWT) for managing every restaurant on the platform: stats, account status, suspension, and deletion — completely isolated from restaurant staff accounts

### Marketing & onboarding
- **Self-serve registration** — a restaurant owner signs up, and the platform auto-provisions a restaurant record, an owner staff account, a Stripe customer, a default table, and a 14-day trial in one transaction
- **Animated marketing site** — an interactive landing page with a live phone-mockup demo, scroll-triggered reveals, animated counters, and a typewriter hero — built from scratch with `IntersectionObserver` and CSS transitions rather than an animation library

## Architecture Overview

```mermaid
graph TB
    subgraph Clients["Browser Clients"]
        Customer["Customer<br/>(scans table QR)"]
        KitchenUI["Kitchen Display"]
        AdminUI["Admin Dashboard"]
        SuperUI["Super-Admin Console"]
        Marketing["Marketing Site<br/>+ Self-serve Signup"]
    end

    subgraph Frontend["Frontend — React + Vite SPA (Vercel)"]
        SPA["Single-page app<br/>React Router · Tailwind · Socket.io-client"]
    end

    subgraph Backend["Backend — Node / Express (Railway)"]
        REST["REST API<br/>(Express routes + controllers)"]
        AuthMW["JWT Auth · RBAC · Subscription Guard · Rate Limiting"]
        IO["Socket.io server<br/>(rooms: session / kitchen / admin)"]
    end

    DB[("PostgreSQL<br/>restaurants · staff · menu · orders ·<br/>sessions · payments · bill splits")]

    subgraph Stripe["Stripe"]
        PI["Payment Intents<br/>(orders + split shares)"]
        Sub["Subscriptions & Billing Portal"]
        WH["Webhooks"]
    end

    Customer --> SPA
    KitchenUI --> SPA
    AdminUI --> SPA
    SuperUI --> SPA
    Marketing --> SPA

    SPA -- "HTTPS / REST" --> REST
    SPA <-- "WebSocket (live updates)" --> IO

    REST --> AuthMW
    REST --> DB
    IO --> DB

    REST -- "create intents / subscriptions" --> PI
    REST -- "manage plans" --> Sub
    PI -. "payment_intent.succeeded" .-> WH
    Sub -. "invoice / subscription events" .-> WH
    WH -- "raw-body signed webhook" --> REST
```

The system is a single Express API plus a Socket.io server sharing one HTTP server and one PostgreSQL database — deliberately a modular monolith rather than microservices, since the real-time layer, the REST layer, and the payments layer all need to read and write the same session/order/table state transactionally. Real-time fan-out is handled by scoping Socket.io into per-restaurant and per-session **rooms** (`session:{id}`, `restaurant:{id}:kitchen`, `restaurant:{id}:admin`) so that an event only reaches the clients that actually care about it, rather than broadcasting globally. Stripe is the system of record for payment state — the API never marks a payment "complete" on the strength of a client response; it waits for a signed webhook event, which keeps the money side of the system honest even if a customer's browser closes mid-payment.

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Backend runtime** | Node.js + Express | Lightweight, unopinionated REST layer that shares a single HTTP server with Socket.io — no need for a separate real-time service |
| **Database** | PostgreSQL (`pg`) | Relational integrity matters here — orders, payments, and sessions all reference each other with foreign keys and `ON DELETE CASCADE`, and split-bill accounting needs transactional guarantees |
| **Real-time layer** | Socket.io | Room-based pub/sub with automatic reconnection and a WebSocket-first transport — chosen so kitchen/admin/customer screens update instantly without polling |
| **Auth** | JSON Web Tokens (`jsonwebtoken`) + `bcryptjs` | Stateless auth that scales horizontally without a session store; `bcryptjs` specifically over `bcrypt` to avoid native-module build issues in the dev environment |
| **Payments & billing** | Stripe (PaymentIntents, Billing, Webhooks, Connect fields) | Industry-standard PCI-compliant payment processing; PaymentIntents support the "automatic payment methods" flow needed for card/Apple Pay/Google Pay, and Stripe Billing handles the SaaS subscription lifecycle (trials, invoices, suspension) |
| **Security middleware** | Helmet, CORS, `express-rate-limit` | Sensible HTTP security headers by default, explicit CORS for the SPA origin, and rate limiting on every public-facing customer endpoint to blunt abuse of unauthenticated routes |
| **QR generation** | `qrcode` | Server-generates a scannable, downloadable, print-ready PNG per table on demand — no third-party QR service or stored image assets |
| **Frontend framework** | React 18 + Vite | Fast dev server and build, component model fits the four distinct UIs (customer/kitchen/admin/super-admin) sharing common primitives |
| **Routing** | React Router v6 | Nested routes model the app naturally — `/r/:restaurantSlug/table/:tableNumber/*` for the customer journey, layout routes for staff areas with role-gated guards |
| **Styling** | Tailwind CSS | Two distinct visual languages — a warm serif "hospitality" palette (Playfair Display + Inter, stone/gold) for diners, and a cooler dark "ops" palette (Karla, slate/ink) for staff — expressed entirely through a shared Tailwind theme |
| **Real-time client** | `socket.io-client` | Mirrors the server's room model; reconnection-safe re-joins so a phone that drops signal in a restaurant rejoins its session automatically |
| **Payments UI** | `@stripe/react-stripe-js` + `@stripe/stripe-js` | Stripe Elements for PCI-compliant card capture without ever touching raw card data |
| **HTTP client** | Axios | Centralised API instance with interceptors for auth tokens and error handling |
| **Icons** | `lucide-react` | Consistent, tree-shakeable icon set across all four UI surfaces |

## Database Schema

```mermaid
erDiagram
    RESTAURANTS ||--o{ RESTAURANT_TABLES : owns
    RESTAURANTS ||--o{ STAFF : employs
    RESTAURANTS ||--o{ MENU_CATEGORIES : defines
    RESTAURANTS ||--o{ MENU_ITEMS : sells
    RESTAURANTS ||--o{ ORDERS : receives
    RESTAURANTS ||--o{ HELP_ALERTS : receives
    RESTAURANTS ||--o{ PAYMENTS : collects

    RESTAURANT_TABLES ||--o{ SESSIONS : hosts
    MENU_CATEGORIES ||--o{ MENU_ITEMS : groups

    SESSIONS ||--o{ ORDERS : contains
    SESSIONS ||--o{ PAYMENTS : settles
    SESSIONS ||--o{ BILL_SPLITS : "splits into"

    ORDERS ||--o{ ORDER_ITEMS : "made up of"
    MENU_ITEMS ||--o{ ORDER_ITEMS : "ordered as"

    BILL_SPLITS ||--o{ BILL_SPLIT_SHARES : "divided into"

    RESTAURANTS {
        uuid id PK
        varchar slug UK
        varchar plan "basic | pro"
        varchar subscription_status "trial|active|suspended|cancelled"
        varchar payment_mode "pre_order | post_order"
        timestamptz trial_ends_at
        varchar stripe_customer_id
        varchar stripe_subscription_id
        varchar stripe_connect_status
    }
    RESTAURANT_TABLES {
        uuid id PK
        uuid restaurant_id FK
        int table_number
        varchar label
        varchar status "free | occupied"
    }
    STAFF {
        uuid id PK
        uuid restaurant_id FK
        varchar email UK
        varchar password_hash
        varchar role "owner|manager|kitchen|waiter"
        boolean is_active
    }
    MENU_ITEMS {
        uuid id PK
        uuid category_id FK
        varchar name
        int price
        int preparation_time_mins
        boolean is_vegetarian
        boolean is_vegan
        boolean is_available
    }
    SESSIONS {
        uuid id PK
        uuid table_id FK
        uuid session_token UK
        boolean is_active
        timestamptz ended_at
    }
    ORDERS {
        uuid id PK
        uuid session_id FK
        varchar status "awaiting_payment…served"
        int subtotal
        int total_amount
    }
    ORDER_ITEMS {
        uuid id PK
        uuid order_id FK
        uuid menu_item_id FK
        varchar item_name
        int quantity
        varchar status
    }
    PAYMENTS {
        uuid id PK
        uuid session_id FK
        int amount
        varchar method "cash|card|stripe|apple_pay|google_pay"
        varchar status "pending | completed"
        varchar stripe_payment_intent_id
    }
    BILL_SPLITS {
        uuid id PK
        uuid session_id FK
        int total_amount
        int num_ways
        int share_amount
        int shares_paid
    }
    BILL_SPLIT_SHARES {
        uuid id PK
        uuid split_id FK
        uuid share_token UK
        varchar status "pending | paid"
        varchar stripe_payment_intent_id
    }
    HELP_ALERTS {
        uuid id PK
        uuid table_id FK
        varchar table_label
        varchar status "active | acknowledged"
    }
```

Every tenant-scoped table carries a `restaurant_id` foreign key with `ON DELETE CASCADE`, which is what makes the multi-tenant model work — deleting a restaurant cleanly tears down every table, menu item, order, and staff account that belongs to it. `sessions` is the hinge of the whole schema: it's the thing that ties an anonymous diner, a physical table, an order, a payment, and (optionally) a bill split together for the lifetime of one visit.

## API Design

All public/customer routes are additionally rate-limited (100 req / 15 min per IP); all kitchen/admin/billing routes require a JWT and role check; super-admin routes use a fully separate auth scheme.

**Auth & Registration**
- `POST /api/auth/login` — staff login, returns JWT
- `POST /api/auth/register` — self-serve sign-up: provisions restaurant + owner account + Stripe customer + trial in one transaction
- `GET /api/auth/me` — current authenticated staff profile
- `POST /api/auth/logout`

**Customer / Public**
- `POST /api/session/start` — start (or resume) a table session from a QR scan
- `GET /api/menu/:restaurantSlug` — categorised menu for a restaurant
- `POST /api/orders` — place an order against an active session
- `GET /api/orders/session/:sessionToken` — all orders + running total + estimated wait for a session
- `GET /api/orders/:orderId` — single order detail (session-scoped)
- `POST /api/help-alert` — raise a help request from the table
- `POST /api/bill/request` — request the bill (cash/card)
- `POST /api/bill/confirm-preorder` — confirm a pre-order payment and release it to the kitchen
- `POST /api/bill/end-session` — close out a session and free the table

**Kitchen**
- `GET /api/kitchen/orders` — active order queue for the restaurant
- `PATCH /api/kitchen/orders/:id/status` — advance an order's status (syncs item statuses + frees the table on `served`)
- `PATCH /api/kitchen/items/:id/status` — update a single item's status
- `GET /api/kitchen/alerts` / `PATCH /api/kitchen/alerts/:id/ack` — view and acknowledge help alerts
- `PATCH /api/kitchen/bill/:paymentId/complete` — mark a cash/card bill as settled

**Admin (owner / manager)**
- `GET /api/admin/dashboard` — live operational metrics
- `GET/POST/PATCH/DELETE /api/admin/tables` + `GET /api/admin/tables/:id/qr` — table CRUD and QR code generation/download
- `GET/POST/PATCH/DELETE /api/admin/menu/categories` and `/menu/items` (+ `PATCH .../toggle`) — full menu management
- `GET/POST/PATCH/DELETE /api/admin/staff` — staff account management with role assignment
- `GET /api/admin/orders`, `GET /api/admin/orders/:id`, `PATCH /api/admin/orders/:id/cancel`
- `GET/PATCH /api/admin/settings` — payment mode and restaurant profile

**Payments**
- `POST /api/payment/create-intent` — create a Stripe PaymentIntent for the full session bill
- `POST /api/payment/split` — divide the bill 2–10 ways, generating one PaymentIntent + shareable link per share
- `GET /api/payment/split/:shareToken` — fetch a single share's payment details (for the standalone `/pay/:shareToken` page)

**Billing (subscriptions)**
- `GET /api/billing/status` — plan, trial countdown, subscription status
- `POST /api/billing/subscribe` — create/switch a Stripe subscription
- `POST /api/billing/create-portal` — generate a Stripe customer-portal session

**Super-admin (platform)**
- `POST /api/superadmin/login`
- `GET /api/superadmin/stats` — platform-wide metrics
- `GET/PATCH/DELETE /api/superadmin/restaurants[/:id]` — cross-tenant account management

## Real-time Architecture

Socket.io connections join scoped **rooms** rather than receiving a global broadcast — a customer's phone joins `session:{sessionId}`, a kitchen screen joins `restaurant:{id}:kitchen`, and an admin dashboard joins `restaurant:{id}:admin`. Every state change the server makes is paired with an emit into exactly the rooms that need to know about it.

```mermaid
sequenceDiagram
    actor Diner
    participant API as Express API
    participant DB as PostgreSQL
    participant IO as Socket.io
    actor Kitchen
    actor Admin

    Diner->>API: POST /api/orders (place order)
    API->>DB: INSERT order + order_items (transaction)
    API->>IO: emit "order:new" → restaurant:{id}:kitchen
    API->>IO: emit "table:status_update" → restaurant:{id}:admin
    IO-->>Kitchen: order:new (new ticket appears instantly)
    IO-->>Admin: table:status_update (table flips to "occupied")
    API-->>Diner: 201 Created { orderId, estimatedWaitMins }

    Kitchen->>API: PATCH /api/kitchen/orders/:id/status ("preparing")
    API->>DB: UPDATE orders + order_items, sync item statuses
    API->>IO: emit "order:status_update" + "order:item_status_update" → session:{id}
    API->>IO: emit "order:status_update" → restaurant:{id}:kitchen & :admin
    IO-->>Diner: live tracking screen advances to "Preparing"

    Kitchen->>API: PATCH .../status ("served")
    API->>DB: free the table
    API->>IO: emit "table:status_update" (free) → restaurant:{id}:admin
    API->>IO: emit "payment:ready" → session:{id}
    IO-->>Diner: prompt to view/split the bill
```

## Key Technical Decisions

> See [TECHNICAL_DECISIONS.md](TECHNICAL_DECISIONS.md) for the full write-up. Highlights:

1. **Anonymous, session-token identity for diners** — rather than requiring an account, each table session is a UUID stored client-side in `localStorage` and re-validated against the server on load. This removes all friction from the diner's side (scan → order, no sign-up) at the cost of needing careful idempotency (re-scanning resumes the existing session rather than creating a duplicate).
2. **Webhook-driven payment state** — the API never trusts a client's "I paid" signal. Every payment and subscription transition is written only on receipt of a signed Stripe webhook (`payment_intent.succeeded`, `invoice.payment_succeeded`, `customer.subscription.updated`, …), which closes the door on a whole class of payment-spoofing bugs.
3. **Split bills as N independent PaymentIntents** — rather than one payment with a "split" flag, each share is its own Stripe PaymentIntent with its own `client_secret` and its own shareable `share_token` link, so each diner can pay from their own device without ever seeing anyone else's payment details, and the session only closes once every share reports `paid`.
4. **Per-restaurant configurable payment timing** — `payment_mode` (`pre_order` vs `post_order`) lets a restaurant decide whether food only reaches the kitchen after payment clears (useful for high-volume/low-trust settings) or payment happens at the end (the traditional dine-in flow) — same order pipeline, different entry gate.
5. **Modular monolith over microservices** — the REST API, the Socket.io server, and the payment webhooks all share one process and one database connection pool, because they all need to participate in the same transactions (e.g. "create the order *and* notify the kitchen *and* flip the table to occupied" has to be atomic from the diner's perspective).
6. **Subscription state enforced by middleware, not by the frontend** — `subscriptionGuard` checks `subscription_status` server-side on every protected request and auto-expires trials, so a restaurant can't bypass billing by simply not refreshing their dashboard.

## Performance & Scale Considerations

- **Connection pooling** — all database access goes through a shared `pg` `Pool`, with explicit transactional `client.query('BEGIN'/'COMMIT'/'ROLLBACK')` blocks for multi-step writes (placing an order, creating a split, registering a restaurant)
- **Targeted indexes** — indexes on `stripe_payment_intent_id`, `share_token`, `subscription_status`, and `stripe_customer_id` keep the hottest lookup paths (webhook handling, share-link resolution, billing queries) off full table scans
- **Scoped real-time fan-out** — Socket.io rooms mean an event for one restaurant's kitchen never reaches another restaurant's clients, and a customer only ever receives events for their own session
- **Idempotent session creation** — re-scanning a table's QR code returns the existing active session instead of creating a new one, preventing duplicate-session/duplicate-order bugs from a diner refreshing the page
- **Rate limiting on public surfaces** — every unauthenticated, customer-facing endpoint (`/session`, `/menu`, `/orders`, `/help-alert`, `/bill`) sits behind a 100-requests-per-15-minutes limiter, since these are the only routes an anonymous user can hit directly

## What I Learned

- **Coordinating three live UIs around one source of truth is harder than it looks.** A single order placement has to simultaneously update a customer's tracking screen, push a new ticket to the kitchen, and flip a table's status on the admin dashboard — getting the room/event design right up front (rather than broadcasting everything everywhere) was the difference between a system that scales and one that doesn't.
- **Never trust the client with money.** Early payment flows are tempting to "just mark as paid" when the frontend gets a success response — moving everything to webhook-driven state changes (and writing idempotent handlers, since Stripe *will* retry webhooks) was the single biggest correctness improvement in the project.
- **Splitting a bill is a much harder problem than it sounds.** Dividing an amount evenly, handling the remainder (the last share absorbs the rounding), generating independent payment intents, and only closing the session when *every* share clears — each step has its own edge cases that only show up once you actually try to pay a real bill four ways.
- **SaaS billing is its own product.** Layering trials, plan changes, suspension, and a customer portal on top of an already-real-time, already-payments-heavy app meant the `subscriptionGuard` middleware had to be airtight — it's the one thing standing between "free forever" and a sustainable business model.

## Status & Roadmap

**Status:** Active development — the core ordering, kitchen, admin, payments, and SaaS billing flows are live and running against a deployed demo restaurant (`grand-table`).

**Recently shipped:** an animated marketing/landing page with a live interactive phone-mockup demo, refined CORS/WebSocket configuration for production hosting (Railway + Vercel), and post-payment session cleanup with auto-redirect.

**Planned next:**
- Stripe Connect payouts so restaurants receive customer payments directly (the schema already carries `stripe_account_id` / `stripe_connect_status` for this)
- Analytics views for owners (busiest tables, top-selling items, peak hours) on top of the existing order/payment history
- Expanded staff roles (e.g. `waiter`-specific views) — the role already exists in the schema and is ready to be built out in the UI
