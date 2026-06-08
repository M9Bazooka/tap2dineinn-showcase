# Technical Decisions

A deeper look at six decisions that shaped Tap2DineInn — what the problem was, what I considered, what I chose, why, and how it's played out.

---

## 1. Anonymous, session-token identity for diners (no accounts)

**The problem.** A restaurant ordering flow has to be frictionless — if scanning a QR code leads to a sign-up form, most diners simply won't order. But the system still needs to know *which table* an order belongs to, needs to be able to resume a session if someone refreshes their phone, and needs a stable identity to attach orders, payments, and bill splits to.

**Options considered.**
- Require a customer account (email/password or social login) before ordering.
- Use a purely ephemeral, stateless identifier (e.g. a signed JWT with no database row) regenerated on every page load.
- Create a server-side `sessions` row keyed by a random `session_token`, handed to the client and cached in `localStorage`.

**What I chose.** The third option: `POST /api/session/start` looks up the restaurant and table from the URL, checks for an existing *active* session on that table (idempotent — re-scanning resumes rather than duplicates), and otherwise creates a new `sessions` row with a server-generated UUID `session_token`. The client stores `{ sessionToken, sessionId, restaurantId, tableId, ... }` in `localStorage` under a key scoped to `restaurantSlug` + `tableNumber`, and revalidates it against the server (`GET /api/orders/session/:sessionToken`) on every load before trusting the cache.

**Why.** This gives diners a zero-friction "just scan and go" experience while still giving the server a durable anchor — the `sessions` table — that every order, payment, help alert, and bill split can hang off via foreign keys. It also makes the *table*, not the *person*, the unit of identity, which matches how dine-in actually works (one table, one shared tab, often split at the end).

**Trade-off / outcome.** The cost is that the server has to be careful about session lifecycle: a stale cached token has to fail gracefully back into "create a new session," an ended session has to actually end (orders marked `served`, table freed), and there's no way to recognise a returning customer across visits (no accounts means no history). For a single-visit dine-in flow, that's the right trade — but it's also why `endSession` and the idempotent `startSession` check are written so defensively; getting either wrong means either duplicate sessions piling up on a table or diners being locked out of their own order.

---

## 2. Webhook-driven payment state ("don't trust the client with money")

**The problem.** When a diner pays — for a single order, a full bill, or their share of a split — something in the system has to authoritatively decide "this payment happened" and trigger the consequences: marking the payment `completed`, releasing a pre-order to the kitchen, closing the session, freeing the table. The naive approach is to do this the moment the client reports a successful payment confirmation.

**Options considered.**
- Trust the client: when the frontend's Stripe confirmation call resolves successfully, immediately call an endpoint that marks the payment complete.
- Poll Stripe from the backend after initiating a payment, checking status periodically.
- Listen exclusively to Stripe's signed webhook events (`payment_intent.succeeded`, etc.) as the single source of truth, and have the client just reflect whatever state the webhook produces (via Socket.io).

**What I chose.** The third option, end to end. `stripeWebhook` and `billingWebhook` verify the raw request body against Stripe's signature (`stripe.webhooks.constructEvent`, mounted *before* `express.json()` so the raw bytes survive), and only on a verified `payment_intent.succeeded` event does the system update `payments`/`bill_split_shares`, release pre-orders to the kitchen, close sessions, or flip subscription status. The client never gets to assert "I paid" — it only finds out it succeeded when the server pushes a `payment:completed` / `payment:ready` / `split:share_paid` event over the socket, which only happens after the webhook fires.

**Why.** A client-trusted flow is trivially exploitable — a user can call the "mark as paid" endpoint without ever completing a Stripe charge, intercept and replay a successful response, or simply close their browser mid-transaction in a state the server misreads as success. Stripe's webhook is cryptographically signed and is *Stripe's own* assertion that money moved — there is no more authoritative source.

**Trade-off / outcome.** This means the customer-facing UI is briefly "optimistic but unconfirmed" — a diner sees their payment go through in Stripe Elements before the server (and thus their tracking screen) confirms it, so the UX has to tolerate a short gap. It also means webhook handlers must be **idempotent**, since Stripe retries delivery on any non-2xx response or timeout — which is why, for example, the split-share handler increments `shares_paid` and re-checks the total rather than assuming it's the first delivery. The result is a payment system where the worst case for a flaky network is "the UI updates a second later," not "money moved and the system doesn't know."

---

## 3. Split bills as N independent Stripe PaymentIntents

**The problem.** Dine-in groups routinely want to split a bill — and naively, "split" sounds like "divide a number by N and collect it." In practice each diner has their own card, their own device, and no desire to coordinate with the table; the system has to let four people pay a quarter each, from four different phones, at four different times, without any of them seeing the others' payment details or being blocked by one slow payer.

**Options considered.**
- A single PaymentIntent for the full amount, with the app tracking "contributions" toward it client-side.
- One PaymentIntent per share, but requiring everyone to be present/coordinated (e.g. one device cycles through each diner).
- One **independent** PaymentIntent per share, each with its own `client_secret` and a unique, shareable `share_token` link that any diner can open on their own device at any time.

**What I chose.** The third. `createSplit` computes `shareAmount = floor(total / n)`, gives the *last* share `total - shareAmount * (n-1)` so the rounding remainder lands in exactly one place, and then — inside a single database transaction — creates a `bill_splits` parent row and `n` `bill_split_shares` rows, each backed by its own `stripe.paymentIntents.create()` call. Each share gets a `share_token` (a UUID) that resolves via the standalone `/pay/:shareToken` route (`SplitSharePage`) to that one share's amount and Stripe `client_secret` — and nothing else.

**Why.** This is the only model that matches how splitting a bill actually happens socially: people pay in their own time, from their own devices, with their own cards, and shouldn't need to all be standing at the table together. Independent PaymentIntents also mean a failed or abandoned payment by one diner can't block or corrupt the others' — each share's lifecycle is fully isolated.

**Trade-off / outcome.** The cost is bookkeeping: the system has to track `shares_paid` against `num_ways` and only treat the *table's* bill as settled — closing the session, freeing the table — once every share independently reports `paid` via its own webhook event. That logic lives in `stripeWebhook`'s `splitId` branch, and it's the most stateful piece of the payments system. It works, and it generalises to "split 2–10 ways" without any special-casing per group size — but it's also the part of the codebase I'd point to first if asked "what was the hardest correctness problem here?"

---

## 4. Per-restaurant configurable payment timing (`pre_order` vs `post_order`)

**The problem.** Different restaurants run different trust models. A counter-service café wants payment *before* food is made (reduce walk-outs, simplify till reconciliation); a sit-down restaurant wants the traditional "eat now, pay at the end" flow. Hard-coding either one would make the product a poor fit for half the market.

**Options considered.**
- Ship one fixed flow (pick whichever seemed more common) and let restaurants adapt their process to the software.
- Build two entirely separate ordering pipelines, selected at restaurant-creation time.
- Add a single `payment_mode` column on `restaurants` that gates *one* shared order pipeline at the point an order is created.

**What I chose.** The third — a `payment_mode` enum (`pre_order` | `post_order`, defaulting to `post_order`) read at order-placement time. In `placeOrder`, the only difference is the order's *initial* status: `awaiting_payment` for `pre_order` restaurants, `pending` (straight to the kitchen) for `post_order` ones. A pre-order only reaches the kitchen — via `confirmPreorder` or the Stripe webhook's `orderId` branch — once a payment is confirmed for that specific order.

**Why.** This keeps the order pipeline, the kitchen display, the tracking UI, and the database schema completely unified — there is exactly one `orders` table, one status machine, one set of socket events — while still letting each restaurant configure the one thing that actually differs between business models: *when* money changes hands relative to *when* the kitchen sees the ticket. It's a single `CHECK` constraint and a couple of conditionals, not a fork in the codebase.

**Trade-off / outcome.** The trade-off is that the order status machine has to accommodate a state (`awaiting_payment`) that only matters for some restaurants, which slightly widens the set of statuses every consumer (kitchen, admin, tracking UI) has to be aware of. In exchange, adding a third payment-timing model in the future — say, "pay a deposit up front, settle the rest at the end" — would be a schema and conditional change, not a parallel system to maintain.

---

## 5. Modular monolith over microservices

**The problem.** The system has three things that look, on paper, like they could be separate services: a REST API, a real-time messaging layer, and a payments/webhook processor. Splitting them up is the "default" architectural instinct for a system this size — but every one of the system's core actions (place an order, take a payment, register a restaurant) needs to *atomically* touch the database **and** notify connected clients **and**, in the registration/payment cases, talk to Stripe.

**Options considered.**
- Separate the Socket.io layer into its own service (e.g. behind a message broker like Redis pub/sub), so the API and the real-time layer scale independently.
- Separate payment/webhook handling into its own service with its own datastore, syncing state back via events.
- Keep everything — REST routes, controllers, Socket.io, webhook handlers — in one Express process sharing one `pg` connection pool.

**What I chose.** The third: `server.js` creates a single `http.createServer(app)`, hands it to `socket.init(server)`, and every controller that needs to notify clients imports `emitToSession`/`emitToKitchen`/`emitToAdmin` directly and calls them in the same request as the database write — often inside the same transaction's success path.

**Why.** At this stage, the cost of distributed-systems complexity (message brokers, eventual consistency, cross-service transactions, multiple deploy targets) would dwarf any benefit. "Insert the order, then tell the kitchen" only needs to be *atomic from the diner's perspective* if it's one function call away — split across services, it becomes a saga with failure modes that don't exist in the monolith (what if the DB write succeeds but the notification service is down?). One process means one set of guarantees: if the HTTP response says `201 Created`, the kitchen has already been (or is about to be, in the same tick) notified.

**Trade-off / outcome.** The honest trade-off is horizontal scaling: Socket.io's in-memory room state means you can't naively run two instances of this server behind a load balancer without a shared adapter (e.g. Redis), and a slow database query blocks both REST responses and socket event delivery. Neither has been a real constraint at the current scale (a handful of restaurants on a single Railway instance), and the moment it becomes one, the fix is additive — a Socket.io Redis adapter — not a rewrite.

---

## 6. Subscription enforcement via server-side middleware, not client-side checks

**The problem.** Tap2DineInn isn't just software for restaurants — it's a SaaS product *sold* to restaurants, with trials, paid plans, and a billing relationship that has to be enforced, not merely displayed. If "are you allowed to use this" lives only in the frontend (e.g. hide the dashboard if `trialDaysLeft <= 0`), it's trivially bypassed by anyone who can read the API directly.

**Options considered.**
- Check subscription status in the frontend and redirect/lock the UI if the trial has expired or the account is suspended.
- Check it lazily, only on the specific endpoints that "matter most" (e.g. only gate menu editing).
- A single piece of middleware, applied at the route-group level, that runs on *every* protected request and is the one place subscription logic lives.

**What I chose.** `subscriptionGuard` — middleware that loads `subscription_status` and `trial_ends_at` for the requesting staff member's restaurant on every guarded request, and:
- returns `402 Payment Required` with a machine-readable `code` (`SUBSCRIPTION_SUSPENDED`, `SUBSCRIPTION_CANCELLED`, `TRIAL_EXPIRED`) if the account shouldn't have access,
- and — notably — **writes back to the database** the moment it detects an expired trial (`UPDATE restaurants SET subscription_status = 'suspended' ...`), so the very first request after expiry both blocks the user *and* permanently records the transition, rather than re-deriving "is the trial over?" from a timestamp on every single request forever.

This sits alongside `billingWebhook`, which keeps `subscription_status` in sync with Stripe's view of the world (`invoice.payment_succeeded` → `active`, `customer.subscription.deleted` → `cancelled`, `customer.subscription.updated` → mapped status), so the guard is always checking against state that Stripe itself has confirmed.

**Why.** Centralising enforcement in middleware means there is exactly one place to audit for "can this restaurant use the product right now," and it runs server-side where it can't be bypassed by a modified frontend, a direct API call, or a stale browser tab. Self-correcting the trial-to-suspended transition on first contact (rather than relying on a cron job) means the system never serves a request to an account whose trial *should* have ended, even if no scheduled job has run yet.

**Trade-off / outcome.** The cost is an extra database round-trip on every guarded request — acceptable given the alternative (a security boundary that can be bypassed) and given that the query is a simple indexed lookup (`idx_restaurants_subscription_status`). It also means the guard has to be wired into every route group that should be gated, which is a discipline question more than a technical one — a route added to `/api/admin/*` without `subscriptionGuard` would silently stay free forever. That's the kind of thing a test suite asserting "every admin route 402s for a suspended tenant" would catch — a natural next addition as the billing surface grows.
