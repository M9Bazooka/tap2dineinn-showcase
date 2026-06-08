# Screenshots Needed

This folder is currently a placeholder. Below is the shot list that will make the showcase land — each one maps to a feature actually described in the README, so a viewer can go from "I read about it" to "I can see it" in one scroll. File names match what the README already references (`hero.png`).

## ⭐ Hero image (used at the top of README.md)
**`hero.png`** — Screenshot of the **customer live order-tracking screen** (`Tracking.jsx`) showing the visual status pipeline (*Received → Confirmed → Preparing → Ready → Served*) mid-flow, with the elapsed-time counter and estimated wait visible. This is the single most "wow, that's a real product" image in the app — it's real-time, it's polished, and it's the screen a diner spends the most time looking at.

## Customer journey
1. **`customer-menu.png`** — The categorised menu (`Menu.jsx`) showing item cards with pricing, dietary badges (vegetarian/vegan), and the warm serif "hospitality" theme (Playfair Display + gold accents on the dark stone palette).
2. **`customer-cart-order.png`** — The cart/checkout screen (`Cart.jsx`) with item customisation notes and the order confirmation moment — captures the "no waiter needed" value proposition directly.
3. **GIF: split-the-bill flow** — Screen-record opening `/pay/:shareToken` on a phone (`SplitSharePage.jsx`), entering card details via Stripe Elements, and the share flipping to "paid." This is the single most technically impressive *user-facing* flow in the product — show it in motion, not as a static frame.

## Kitchen & operations
4. **`kitchen-dashboard.png`** — The live kitchen display (`KitchenDashboard.jsx`) with several active order tickets visible at different status stages — this sells "real-time" better than any description can.
5. **GIF: order appearing live** — Two windows side by side: a customer placing an order on the left, the kitchen ticket appearing instantly on the right with no refresh. This single clip demonstrates the entire WebSocket architecture in five seconds.

## Admin / restaurant-owner experience
6. **`admin-dashboard.png`** — The owner's operations dashboard (`AdminDashboard.jsx`) showing live metrics (active tables, active orders, today's revenue, recent orders).
7. **`admin-tables-qr.png`** — The Tables management screen (`Tables.jsx`) with the QR-code generation/download modal open — a great "this is a real, deployable product" image since it shows the physical artifact a restaurant actually prints and places on tables.
8. **`admin-menu-manager.png`** — The Menu Manager (`MenuManager.jsx`) mid-edit, ideally with the availability-toggle interaction visible — shows the CRUD depth without looking like "just a CRUD app."

## Mobile / responsive
9. **`mobile-customer-flow.png`** — A phone-frame screenshot (or the site's own `AnimatedPhoneMockup` component, which already renders a phone-style preview) of the customer ordering flow — since diners exclusively use this on their phones, a mobile shot is more representative of real usage than a desktop one.

## Marketing site
10. **`landing-page.png`** — The marketing landing page hero section, including the typewriter headline and animated phone-mockup demo — shows design sensibility beyond pure engineering.

---

### Recommended hero
Use **`hero.png`** (the live order-tracking screen) as the README hero — it's animated, real-time, customer-facing, and instantly communicates "this isn't a mockup, it actually works." A close second would be the kitchen-ticket GIF (#5), if you'd rather lead with the real-time engineering story over the consumer-facing polish.

### Capture tips
- Use the seeded demo restaurant (`grand-table`) so screenshots are consistent and reproducible
- For any GIF, keep it under ~10 seconds and under a few MB — GitHub READMEs render them inline, but large files slow the page
- Prefer real data over placeholder/lorem-ipsum content wherever the demo seed data allows it — it reads as more credible
