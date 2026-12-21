# Ahan Mart — আহান মার্ট

A bilingual (বাংলা / English) single-page ordering app for **Ahan Mart**: homemade food, frozen items, everyday groceries, spices and toiletries.

Everything lives in one self-contained `index.html` — all 55 product photos are embedded as optimised WebP (1200×900) with no external image requests, so the site can be opened directly from disk or hosted anywhere.

## Highlights

- **Food / Mart toggle** with real photo cards for every product across all 7 categories (Combos, Ready food, Frozen, Rice & dal, Oil & ghee, Spices & pickles, Toiletries).
- **Product photos** on cards, detail sheet, cart lines, planner, categories, banners and hero. Combo photos are collages of their real components.
- **Product detail sheet** with quantity stepper, special request note and favourites.
- **Cart & checkout** — delivery or pickup, cash / bKash / Nagad, coupon `AHAN10` (10% off), free delivery over ৳500, delivery fee ৳40.
- **Monthly bazaar planner** for 2, 4 or 6 people (rice, dal, atta, sugar, salt, soybean oil, turmeric, chilli).
- **Favourites, orders and reorder**, saved locally in `localStorage`.
- **WhatsApp checkout** to `8801939994578` with a full order summary; call button to `01939994578`.
- **Smart shopping hub** — budget planner, smart suggestions, recipe-to-cart baskets, household shopping lists, demo order tracker, substitution preferences and recently-viewed/upsell suggestions.
- **Built-in management ERP** (header `ERP` button or footer link) — 16 modules: dashboard, POS, orders & fulfilment, sales/invoices, products & categories, inventory, purchasing, recipes, kitchen production, delivery, customers & loyalty, suppliers, expenses & cashbook, staff & shifts, reports, settings/backup. It reuses the 55 embedded photos, keeps zero-priced items as “Call for price”, syncs catalogue price/stock/visibility with the storefront, and receives storefront WhatsApp orders in its Orders queue. ERP data stays local in the browser (`localStorage`).
- **ERP demo sign-in & roles** — the ERP opens with a staff sign-in gate and four demo users. Use `owner` / `Owner@2026` (all modules), `manager` / `Manager@2026` (all modules), `cashier` / `Cashier@2026` (dashboard, POS, orders, sales, customers) or `storekeeper` / `Store@2026` (dashboard, products, inventory, purchasing, suppliers, delivery). Email addresses (`owner@ahanmart.demo`, etc.) also work as usernames. Credentials are shown on the sign-in screen, in the guide, and on the Customers page; sign out from the top-bar avatar to switch users.
- **Guided ERP from Customers** — the Customers module includes an ERP guide card and a role-aware guided tour starting at Customers → Orders → Delivery → POS → Products → Inventory → Reports. The full guide is also available from the top-bar `? Guide` button, the sign-in screen and Settings.
- **Bengali / English** switch, light / dark theme, keyboard support and accessible dialogs with focus trapping.
- **Final polish** — persisted Food/Mart preference, active navigation states and localized labels, minimum-digit phone validation, order date/slot/payment details, and ERP refinements (global product search, Asia/Dhaka local dates, unique SKU checks, role-aware guide numbering, failed-delivery handling, unavailable POS tiles, clean state after reset/restore/logout).
- Unpriced grocery items show **“Call for price”** — no prices are invented.

## Links

- Live site: https://deskamarx.github.io/ahan-mart/
- WhatsApp orders: https://wa.me/8801939994578

## Demo ERP credentials

| Role | Username | Email | Password | Access |
| --- | --- | --- | --- | --- |
| Owner | `owner` | `owner@ahanmart.demo` | `Owner@2026` | All 16 modules |
| Manager | `manager` | `manager@ahanmart.demo` | `Manager@2026` | All 16 modules |
| Cashier | `cashier` | `cashier@ahanmart.demo` | `Cashier@2026` | Dashboard, POS, Orders, Sales, Customers |
| Storekeeper | `storekeeper` | `storekeeper@ahanmart.demo` | `Store@2026` | Dashboard, Products, Inventory, Purchasing, Suppliers, Delivery |

These are local demo accounts for preview/training only; the ERP has no server authentication.

## Photo credits

Product photos are sourced from the **WordPress Photo Directory** (CC0) and **Wikimedia Commons** (various free licences) and embedded after cropping and re-encoding. The two-line photo credit is shown in the app footer. If you replace a photo with your own product shot, keep the same key in the `RAW` image map inside `index.html`.

## Development

There is no build step. Edit `index.html` directly (styles, translations `T`, product list `D`, and logic are all in the single file). `ahan-mart.html` is an identical copy of `index.html`.
