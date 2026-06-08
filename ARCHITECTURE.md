# Architecture

This document describes how Tap2DineInn is put together — the system boundaries, how data flows through it, how it's deployed, and how its major components relate to each other. It's written so an engineer can build an accurate mental model of the system without reading the source.

## 1. System Overview

Tap2DineInn is a **modular monolith**: one Express process serves both a REST API and a Socket.io real-time layer over a single HTTP server, backed by one PostgreSQL database. Four distinct front-end "surfaces" — customer, kitchen, admin, and super-admin — are all served from a single React SPA, differentiated by route and by role-based guards rather than by separate deployments.

```mermaid
graph TB
    subgraph Surfaces["Four surfaces, one SPA"]
        direction LR
        S1["Customer journey<br/>/r/:slug/table/:n/*"]
        S2["Kitchen display<br/>/kitchen/*"]
        S3["Admin dashboard<br/>/admin/*"]
        S4["Super-admin console<br/>/superadmin/*"]
        S5["Marketing + signup<br/>/ , /register"]
    end

    SPA["React 18 + Vite SPA<br/>React Router · Tailwind · Axios · socket.io-client"]
    S1 & S2 & S3 & S4 & S5 --> SPA

    SPA -- "REST (JSON over HTTPS)" --> GW
    SPA <-- "WebSocket (live events)" --> IO

    subgraph Server["Express HTTP server (single process)"]
        GW["Route layer<br/>/api/auth · /api/kitchen · /api/admin ·<br/>/api/payment · /api/billing · /api/superadmin · public routes"]
        MW["Middleware chain<br/>Helmet → CORS → rate limiting →<br/>JWT auth → role authorisation → subscription guard"]
        CTRL["Controllers<br/>(business logic, transactions, validation)"]
        IO["Socket.io server<br/>rooms: session:{id} / restaurant:{id}:kitchen / restaurant:{id}:admin"]
        GW --> MW --> CTRL
        CTRL <-->|emits / listens| IO
    end

    CTRL --> POOL["pg connection pool"]
    IO --> POOL
    POOL --> DB[("PostgreSQL")]

    CTRL <--> STRIPE["Stripe API<br/>PaymentIntents · Subscriptions · Billing Portal"]
    STRIPE -. "signed webhook events" .-> WHCTRL["Webhook controllers<br/>(raw-body verified)"]
    WHCTRL --> CTRL
```

**Why a monolith, not microservices?** Every meaningful action in this system touches more than one concern at once — placing an order has to be written to the database, change a table's status, *and* notify the kitchen and admin screens, all atomically from the diner's point of view. Splitting these into separate services would mean distributed transactions or eventual-consistency hacks for something that's naturally a single unit of work. One process, one connection pool, one set of database transactions keeps these guarantees simple and correct.

## 2. Request & Data Flow

### 2.1 The customer journey, end to end

```mermaid
flowchart LR
    A["Diner scans table QR"] --> B["GET /r/:slug/table/:n<br/>SessionContext: POST /api/session/start"]
    B --> C{"Active session<br/>for this table?"}
    C -- "yes (idempotent)" --> D["Resume existing session_token<br/>from cache or server"]
    C -- "no" --> E["Create session row,<br/>flip table → occupied,<br/>notify admin"]
    D & E --> F["socket: join session:{sessionId}"]
    F --> G["Browse menu<br/>GET /api/menu/:slug"]
    G --> H["Build cart (client-side context)"]
    H --> I["POST /api/orders<br/>(transactional insert: order + order_items)"]
    I --> J["Kitchen + admin notified over sockets<br/>Diner redirected to live tracking"]
    J --> K["Tracking screen updates live<br/>as kitchen advances order status"]
    K --> L{"Payment mode?"}
    L -- "post_order" --> M["Request bill → pay (cash / card / Stripe / split)"]
    L -- "pre_order" --> N["Pay first → order released to kitchen on webhook confirmation"]
    M & N --> O["Session closed, table freed,<br/>diner redirected back to start"]
```

### 2.2 Order lifecycle (status machine)

Orders move through a constrained state machine enforced both by a `CHECK` constraint in the database and by the kitchen controller's `validStatuses` allow-list:

```mermaid
stateDiagram-v2
    [*] --> awaiting_payment: pre_order mode only
    [*] --> pending: post_order mode (default)
    awaiting_payment --> pending: payment confirmed (webhook or cash/card confirm)
    pending --> confirmed: kitchen accepts
    confirmed --> preparing: kitchen starts cooking
    preparing --> ready: food ready to serve
    ready --> served: delivered to table
    pending --> cancelled: admin cancels
    served --> [*]
    cancelled --> [*]
```

When an order's status moves to `preparing`, `ready`, or `served`, the controller cascades that status onto every `order_item` row in the same request and emits both an order-level and item-level event — so the customer's tracking UI can show per-dish progress, not just an overall order state.

### 2.3 Payment flow (full bill vs. split)

```mermaid
flowchart TB
    A["Diner requests the bill"] --> B{"Pay in full or split?"}
    B -- "Full" --> C["POST /api/payment/create-intent<br/>→ one Stripe PaymentIntent for session total"]
    B -- "Split N ways" --> D["POST /api/payment/split<br/>→ compute even shares (last share absorbs rounding)<br/>→ one PaymentIntent + one share_token per diner"]
    C --> E["Stripe Elements collects card details client-side<br/>(server never touches card data)"]
    D --> F["Each diner opens their own /pay/:shareToken link<br/>and pays independently from their own device"]
    E --> G["Stripe fires payment_intent.succeeded webhook"]
    F --> G
    G --> H{"Webhook payload metadata"}
    H -- "plain payment" --> I["Mark payment completed<br/>→ close session, free table, notify diner"]
    H -- "split share" --> J["Mark this share paid,<br/>increment shares_paid"]
    J --> K{"All shares paid?"}
    K -- "yes" --> I
    K -- "no" --> L["Notify this diner's session: split:share_paid<br/>(others keep paying independently)"]
```

The webhook is the **only** place a payment is ever marked complete — not the client's response handler, not a polling check. This is the core of the "don't trust the client with money" decision documented in [TECHNICAL_DECISIONS.md](TECHNICAL_DECISIONS.md).

## 3. Real-Time Layer — Rooms & Events

Socket.io is configured to join clients into scoped rooms based on *who they are*, and every server-side state change fans out only into the rooms that need it:

```mermaid
graph LR
    subgraph Rooms["Socket.io rooms"]
        R1["session:{sessionId}<br/>(one diner's table session)"]
        R2["restaurant:{id}:kitchen<br/>(all kitchen screens for one restaurant)"]
        R3["restaurant:{id}:admin<br/>(all admin dashboards for one restaurant)"]
    end

    Diner["Diner's browser"] -- "join:session" --> R1
    KitchenScreen["Kitchen display"] -- "join:kitchen" --> R2
    AdminScreen["Admin dashboard"] -- "join:admin" --> R3

    R1 -. "order:status_update<br/>order:item_status_update<br/>help:acknowledged<br/>payment:completed / payment:ready<br/>preorder:confirmed · split:share_paid<br/>menu:updated" .-> Diner
    R2 -. "order:new<br/>order:status_update<br/>help:alert" .-> KitchenScreen
    R3 -. "table:status_update<br/>order:status_update<br/>bill:requested" .-> AdminScreen
```

Reconnection is handled on the client by re-emitting the relevant `join:*` event whenever the socket reconnects (`socket.on('connect', ...)`), so a phone that drops signal in a restaurant's basement automatically rejoins its session room when it comes back — no manual refresh needed.

## 4. Deployment Architecture

```mermaid
graph TB
    subgraph Internet
        User["Restaurant staff & diners"]
    end

    subgraph Vercel["Vercel — Frontend hosting"]
        CDN["Static SPA build<br/>(Vite production bundle)<br/>SPA rewrite: all routes → index.html"]
    end

    subgraph Railway["Railway — Backend hosting"]
        Node["Node.js process<br/>Express + Socket.io<br/>(WebSocket transport forced for proxy compatibility)"]
        PG[("Managed PostgreSQL")]
        Node --- PG
    end

    Stripe["Stripe<br/>(PaymentIntents, Billing, Webhooks)"]

    User -- "HTTPS" --> CDN
    CDN -- "VITE_API_URL (REST)<br/>VITE_SOCKET_URL (WebSocket)" --> Node
    Node <-- "API calls + signed webhooks" --> Stripe
    CDN -. "tap2dineinn.com" .-> User
```

The frontend is a static Vite build deployed to Vercel with an SPA rewrite rule (`/* → /index.html`) so that direct navigation to nested routes like `/r/grand-table/table/1/menu` doesn't 404. The backend runs on Railway as a single Node process — both the REST API and the Socket.io server are bound to the same HTTP server and the same port, which is why the production Socket.io configuration explicitly forces the WebSocket transport (Railway's proxy doesn't reliably support the long-polling fallback Socket.io tries first). CORS is configured to accept the deployed frontend origin while keeping every protected route behind JWT verification — the API doesn't rely on CORS as a security boundary, only as a browser convenience.

## 5. Component Relationships — Backend

```mermaid
graph TB
    subgraph Routes["Route modules"]
        RAuth["auth.js"]
        RPublic["public.js"]
        RKitchen["kitchen.js"]
        RAdmin["admin.js"]
        RPayment["payment.js"]
        RBilling["billing.js"]
        RSuper["superadmin.js"]
    end

    subgraph MW["Shared middleware"]
        Authn["authenticate<br/>(verify JWT → load staff)"]
        Authz["authorise(roles)<br/>(role allow-list)"]
        Guard["subscriptionGuard<br/>(blocks suspended/cancelled tenants)"]
        RateLimit["rate limiter<br/>(public endpoints)"]
    end

    subgraph Controllers
        CAuth["auth.controller<br/>registration.controller"]
        CPublic["public.controller<br/>(sessions, menu, orders, alerts, bill)"]
        CKitchen["kitchen.controller"]
        CAdmin["admin.controller<br/>settings.controller"]
        CPayment["payment.controller<br/>(intents, splits, webhook)"]
        CBilling["billing.controller<br/>(subscriptions, billing webhook)"]
        CSuper["superadmin.controller"]
    end

    subgraph Shared["Shared infrastructure"]
        Pool["db/pool.js + db/queries.js<br/>(pg Pool, query/transaction helpers)"]
        Events["socket/events.js<br/>(emitToSession / emitToKitchen / emitToAdmin)"]
    end

    RAuth --> Authn --> CAuth
    RPublic --> RateLimit --> CPublic
    RKitchen --> Authn --> CKitchen
    RAdmin --> Authn --> Authz --> CAdmin
    RPayment --> CPayment
    RBilling --> Authn --> CBilling
    RSuper --> CSuper

    CAuth & CPublic & CKitchen & CAdmin & CPayment & CBilling & CSuper --> Pool
    CPublic & CKitchen & CPayment --> Events
    CAdmin -.->|future: gated by| Guard
```

`authenticate` resolves a JWT into a live `staff` row (failing closed if the account has been deactivated), `authorise` enforces role allow-lists per route group (e.g. only `owner`/`manager` can reach `/api/admin/*`), and `subscriptionGuard` is the SaaS layer's enforcement point — it checks `subscription_status` on every protected request and auto-flips an expired trial to `suspended` the moment it's detected, so there's no window where a lapsed account keeps working just because nobody refreshed the dashboard.

## 6. Component Relationships — Frontend

```mermaid
graph TB
    App["App.jsx — route table + role guards<br/>(RequireAuth / RequireAdmin)"]

    subgraph Contexts["React Context providers"]
        AuthCtx["AuthContext<br/>(staff identity, JWT, login/logout)"]
        SessionCtx["SessionContext<br/>(diner's session_token, restaurant/table identity,<br/>creates/resumes session, joins socket room)"]
        CartCtx["CartContext<br/>(client-side cart state)"]
    end

    subgraph CustomerSurface["Customer surface"]
        CLayout["CustomerLayout"]
        Landing["Landing"] --> Menu["Menu"] --> Cart["Cart"] --> PayReq["PaymentRequired"]
        Cart --> Tracking["Tracking<br/>(live status pipeline + socket listeners)"]
        Tracking --> Bill["Bill"]
        Split["SplitSharePage<br/>(standalone /pay/:shareToken)"]
    end

    subgraph StaffSurfaces["Staff surfaces"]
        KLogin["KitchenLogin"] --> KDash["KitchenDashboard<br/>(live order queue + sound alerts)"]
        ALogin["AdminLogin"] --> ALayout["AdminLayout"]
        ALayout --> ADash["AdminDashboard"] & Tables["Tables (+ QR)"] & MenuMgr["MenuManager"] & Staff["Staff"] & Orders["Orders"] & Settings["Settings"] & Billing["Billing"]
        SLogin["SuperAdminLogin"] --> SDash["SuperAdminDashboard"]
    end

    subgraph SharedUI["Shared UI primitives"]
        Toast["Toast"]
        Spinner["Spinner"]
        StatusBadge["StatusBadge"]
        BottomSheet["BottomSheet"]
        Stepper["QuantityStepper"]
        StripeForm["StripePaymentForm"]
    end

    App --> AuthCtx & CLayout & KLogin & ALogin & SLogin & Split
    CLayout --> SessionCtx --> Landing
    SessionCtx --> CartCtx --> Cart

    CustomerSurface -.-> SharedUI
    StaffSurfaces -.-> SharedUI

    SessionCtx -- "utils/socket.js<br/>(joinSession / joinKitchen / joinAdmin)" --> Sockets[("Socket.io connection<br/>+ reconnection-safe re-joins")]
    KDash & ADash --> Sockets
```

`SessionContext` is the customer-side anchor: on mount it resolves `restaurantSlug`/`tableNumber` from the URL, checks `localStorage` for a cached session, validates it against the server, falls back to creating a fresh one, and joins the corresponding Socket.io room — every customer page downstream simply consumes `useSession()` rather than re-deriving any of this. `AuthContext` plays the equivalent role for staff, wrapping JWT storage and the `RequireAuth`/`RequireAdmin` route guards that keep kitchen-only accounts out of the admin area and vice versa.
