# API Documentation

Tap2DineInn exposes a single REST API (JSON over HTTPS) plus a Socket.io real-time channel. This document covers the REST surface, grouped by resource. All responses follow a consistent envelope:

```json
{ "success": true,  "data": { ... } }
{ "success": false, "message": "Human-readable error", "code": "OPTIONAL_MACHINE_CODE" }
```

**Auth model at a glance**
| Surface | How it authenticates |
|---|---|
| Customer / public endpoints | No account — identified by an opaque `sessionToken` issued at `session/start` |
| Kitchen & Admin | `Authorization: Bearer <JWT>`, issued at login, tied to a `staff` row and role (`owner`/`manager`/`kitchen`/`waiter`) |
| Super-admin | Separate `Authorization: Bearer <JWT>` issued by its own login, signed with a distinct secret and carrying `role: "super_admin"` |
| Stripe webhooks | Verified via Stripe's signed-payload scheme (`Stripe-Signature` header), not bearer tokens |

Public customer-facing endpoints (`/session`, `/menu`, `/orders`, `/help-alert`, `/bill`) are additionally rate-limited to 100 requests per 15 minutes per client.

---

## Auth & Registration — `/api/auth`

### `POST /api/auth/login`
Staff login (kitchen, manager, owner).
- **Request:** `{ email, password }`
- **Response:** `{ token, staff: { id, name, email, role, restaurantId } }`

### `POST /api/auth/register`
Self-serve sign-up — provisions a brand-new tenant in one call: creates the restaurant, the owner's staff account, a Stripe customer, a default table, and a 14-day trial.
- **Request:** `{ restaurantName, ownerName, email, password, plan }` (`plan` is `basic` or `pro`)
- **Response:** `{ token, staff, restaurant: { id, name, slug }, subscription: { status: "trial", plan, trialEndsAt } }`
- **Notes:** generates a unique URL `slug` from the restaurant name (e.g. "The Grand Table" → `the-grand-table`), rejects duplicate emails with `409`

### `GET /api/auth/me` 🔒
Returns the authenticated staff member's profile (resolved from the JWT).

### `POST /api/auth/logout`
Clears the client-side auth state (stateless JWT — no server-side session to invalidate).

---

## Customer / Public — `/api/session`, `/api/menu`, `/api/orders`, `/api/help-alert`, `/api/bill`

These are the only endpoints an anonymous diner's browser calls directly.

### `POST /api/session/start`
Starts (or idempotently resumes) a dining session for a table. Called automatically on landing on `/r/:slug/table/:n`.
- **Request:** `{ restaurantSlug, tableNumber }`
- **Response:** `{ sessionToken, sessionId, restaurantId, restaurantName, tableId, tableLabel, paymentMode }`
- **Notes:** if an active session already exists for the table, returns it unchanged; otherwise creates one, marks the table `occupied`, and notifies the admin dashboard live

### `GET /api/menu/:restaurantSlug`
Returns the full categorised menu for a restaurant.
- **Response:** `{ restaurantId, restaurantName, restaurantLogo, categories: [{ id, name, items: [{ id, name, description, price, imageUrl, isAvailable, isVegetarian, isVegan, allergens, ingredients, preparationTimeMins }] }] }`

### `POST /api/orders`
Places an order against an active session.
- **Request:** `{ sessionToken, items: [{ menuItemId, quantity, customisationNotes? }], specialInstructions? }`
- **Response:** `{ orderId, status, paymentMode, totalAmount, estimatedWaitMins, items }`
- **Notes:** validates every item belongs to the session's restaurant, computes the subtotal server-side (never trusts client-sent prices), and — for `post_order` restaurants — immediately notifies the kitchen and flips the table to `occupied`. For `pre_order` restaurants the order is created as `awaiting_payment` and only reaches the kitchen once payment is confirmed.

### `GET /api/orders/session/:sessionToken`
Returns every order placed in the current session, the running total, and an estimated remaining wait time (sum of unserved items' prep times). Powers the live tracking screen.

### `GET /api/orders/:orderId?sessionToken=...`
Returns a single order's detail — scoped so a session can only ever read its own orders.

### `POST /api/help-alert`
Raises a "call for assistance" request from the table.
- **Request:** `{ sessionToken, message? }`
- **Notes:** notified to kitchen staff in real time with the table's label

### `POST /api/bill/request`
Requests the bill for cash or card payment (the traditional "ask the waiter for the cheque" flow).
- **Request:** `{ sessionToken, paymentMethod }` (`cash` | `card`)
- **Response:** `{ paymentId, total, paymentMethod, message }`
- **Notes:** creates a `pending` payment record and notifies the kitchen/floor staff with the table and amount due

### `POST /api/bill/confirm-preorder`
Confirms a cash/card payment for a `pre_order`-mode order, releasing it to the kitchen.
- **Request:** `{ sessionToken, orderId, paymentMethod }`
- **Notes:** transitions the order from `awaiting_payment` → `pending`, records the payment, and pushes it to the kitchen exactly like a normal new order

### `POST /api/bill/end-session`
Closes out the dining session: marks remaining orders `served`, deactivates the session, and frees the table.

---

## Kitchen — `/api/kitchen` 🔒 *(authenticated staff)*

### `GET /api/kitchen/orders`
Returns all active (not `served`/`cancelled`) orders for the restaurant, oldest first, with full item detail. Powers the kitchen display's live queue.

### `PATCH /api/kitchen/orders/:id/status`
Advances an order's status.
- **Request:** `{ status }` — one of `confirmed`, `preparing`, `ready`, `served`
- **Notes:** for `preparing`/`ready`/`served`, cascades the same status onto every item in the order; emits live updates to the diner's tracking screen, the kitchen, and the admin dashboard; frees the table automatically when an order reaches `served`

### `PATCH /api/kitchen/items/:id/status`
Updates a single order item's status independently (for partial-readiness scenarios — e.g. starters ready before mains).

### `GET /api/kitchen/alerts` / `PATCH /api/kitchen/alerts/:id/ack`
Lists active help requests and acknowledges one — pushes a confirmation back to the requesting table in real time.

### `PATCH /api/kitchen/bill/:paymentId/complete`
Marks a cash/card bill payment as settled by staff (the counterpart to Stripe's webhook-driven completion for digital payments).

---

## Admin — `/api/admin` 🔒 *(role: `owner` or `manager`)*

### `GET /api/admin/dashboard`
Live operational snapshot for the restaurant.
- **Response:** `{ activeTables, activeOrders, revenueToday, recentOrders: [...], activeAlerts }`

### Tables — `/api/admin/tables`
| Method & Path | Description |
|---|---|
| `GET /tables` | List all tables with live status and active-order counts |
| `POST /tables` | Create a table (`tableNumber`, `label`, `capacity`) — rejects duplicate numbers |
| `PATCH /tables/:id` | Update a table's label/capacity |
| `DELETE /tables/:id` | Remove a table |
| `PATCH /tables/:id/reset` | Force a table back to `free` (e.g. after a walkout) |
| `GET /tables/:id/qr` | Generate and download a printable QR-code PNG that deep-links straight to that table's ordering session |

### Menu — `/api/admin/menu`
| Method & Path | Description |
|---|---|
| `GET/POST/PATCH/DELETE /menu/categories[/:id]` | Manage menu categories and their display order |
| `GET/POST/PATCH/DELETE /menu/items[/:id]` | Manage menu items — name, description, price, prep time, dietary tags, allergens |
| `PATCH /menu/items/:id/toggle` | Instantly toggle an item's availability — reflected on customer menus live via the `menu:updated` socket event |

### Staff — `/api/admin/staff`
Full CRUD plus `PATCH /staff/:id/role` (reassign role) and `PATCH /staff/:id/toggle` (activate/deactivate an account without deleting it).

### Orders — `/api/admin/orders`
`GET /orders`, `GET /orders/:id`, and `PATCH /orders/:id/cancel` — order history, detail, and cancellation from the management side.

### Settings — `/api/admin/settings`
`GET`/`PATCH` — restaurant profile (name, address, phone) and `payment_mode` (`pre_order` | `post_order`).

---

## Payments — `/api/payment`

### `POST /api/payment/create-intent`
Creates a Stripe PaymentIntent for the full outstanding balance of a session.
- **Request:** `{ sessionToken, receiptEmail?, orderId? }`
- **Response:** `{ clientSecret, paymentId, amount }`
- **Notes:** computes the amount **server-side** from non-cancelled order items (never trusts a client-supplied total); `orderId` is included for pre-order flows so the webhook knows which specific order to release

### `POST /api/payment/split`
Splits the session's total bill evenly across 2–10 diners, generating one independent Stripe PaymentIntent and one shareable link per share.
- **Request:** `{ sessionToken, numWays }`
- **Response:** `{ splitId, total, numWays, shareAmount, shares: [{ shareIndex, shareId, shareToken, amount, clientSecret }] }`
- **Notes:** divides evenly with `floor(total / n)`, and the *final* share absorbs the rounding remainder so the shares always sum exactly to the total

### `GET /api/payment/split/:shareToken`
Resolves a single share-link to its payment details — powers the standalone `/pay/:shareToken` page that any diner can open on their own device.
- **Response:** `{ status, clientSecret (if still pending), shareAmount, totalAmount, numWays, restaurantName, tableLabel }`

### `POST /api/stripe/webhook` *(Stripe → server, signature-verified)*
Receives `payment_intent.succeeded` events and is the **sole authority** for marking any payment complete — handles three cases by inspecting the intent's metadata: a confirmed pre-order (release to kitchen), a paid split share (update share + check if the whole bill is now settled), or a standard full-bill payment (close the session, free the table).

---

## Billing (Subscriptions) — `/api/billing` 🔒 *(authenticated staff)*

### `GET /api/billing/status`
Returns the restaurant's current plan, subscription status, and trial countdown.
- **Response:** `{ plan, status, trialEndsAt, trialDaysLeft, stripeCustomerId, stripeSubscriptionId, connectStatus }`

### `POST /api/billing/subscribe`
Creates (or switches) a Stripe subscription for the restaurant.
- **Request:** `{ plan }` (`basic` | `pro`)
- **Response:** `{ subscriptionId, clientSecret, status }`
- **Notes:** cancels any existing subscription before creating the new one when switching plans; uses `payment_behavior: "default_incomplete"` so the client can confirm the first payment via Stripe Elements

### `POST /api/billing/create-portal`
Generates a one-time link to the Stripe-hosted billing portal (update card, view invoices, cancel) and returns the user to `/admin/billing` afterwards.

### `POST /api/stripe/billing-webhook` *(Stripe → server, signature-verified)*
Keeps `subscription_status` in sync with Stripe's view of reality: `invoice.payment_succeeded` → `active`, `customer.subscription.deleted` → `cancelled`, `customer.subscription.updated` → mapped to `active`/`suspended`/`cancelled` based on Stripe's subscription status.

---

## Super-Admin (Platform) — `/api/superadmin`

A fully separate authentication scheme from restaurant staff — its own login, its own JWT secret, and a `role: "super_admin"` claim checked by dedicated middleware.

| Method & Path | Description |
|---|---|
| `POST /login` | Platform-operator login |
| `GET /stats` 🔒 | Platform-wide metrics (restaurants, plans, revenue, etc.) |
| `GET /restaurants` 🔒 | List every tenant on the platform |
| `GET /restaurants/:id` 🔒 | Single tenant detail |
| `PATCH /restaurants/:id` 🔒 | Update a tenant's account (e.g. status, plan overrides) |
| `DELETE /restaurants/:id` 🔒 | Remove a tenant and cascade-delete all of its data |

---

## Real-Time Events (Socket.io)

Not REST, but part of the public contract — the frontend listens for these to drive live UI updates. See [ARCHITECTURE.md](ARCHITECTURE.md#3-real-time-layer--rooms--events) for the full room/event map.

**Client → Server:** `join:session`, `join:kitchen`, `join:admin`

**Server → Client (selected):** `order:new`, `order:status_update`, `order:item_status_update`, `help:alert`, `help:acknowledged`, `table:status_update`, `bill:requested`, `payment:completed`, `payment:ready`, `preorder:confirmed`, `split:share_paid`, `menu:updated`
