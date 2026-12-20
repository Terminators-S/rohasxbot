# Engineering Methodology

This document explains the engineering decisions and design methodology behind **RohasX Mart**.

---

## 1. Dual-Mode Single-Surface Design
Most SMB inventory tools fail because owners must maintain one spreadsheet/POS for stock and a separate chat workflow for customers. RohasX Mart eliminates synchronization lag by unifying both views over **one live catalog state**:
- **Store Mode** optimizes for fast visual browsing, category chips, bilingual names, dual-currency clarity (`$12.50 · 51,250 ៛`), and 2-tap checkout.
- **Stock Mode** exposes cost price, profit/retail valuation, reorder levels, batch numbers, expiry countdowns, and a full movement ledger — gated strictly by Telegram cryptographic owner verification.

## 2. Ledger-First Inventory Accounting
We treat stock quantity as the materialization of an append-only movement journal (`stock_movements`) rather than a mutable number edited in place:
- Every change — `stock_in`, `stock_out`, `adjustment`, `return`, `damaged`, `order`, or `order_cancel` — records `stock_before`, `stock_after`, `quantity_delta`, optional `unit_cost`, `batch_no`, `expiry_date`, and `note`.
- This prevents "mystery shrinkage" and makes end-of-day reconciliation auditable down to individual orders.

## 3. Dual-Currency & Bilingual Localization (KM / EN)
Cambodian retail operates daily in both **USD** and **KHR (Riel)**. Instead of forcing one currency:
- Prices are stored canonically in USD (`real`) and converted live using the store's configurable `exchange_rate` (e.g. `4,100 KHR/USD`).
- Display mode supports `USD`, `KHR`, or `BOTH` across product cards, cart totals, and order summaries.
- All UI labels, preset categories, and alerts support seamless switching between **English** and **Khmer (`ខ្មែរ`)**.

## 4. Zero-Leakage Bot Delegation
When a merchant connects a secondary Storefront Bot (Bot 2):
- The BotFather token is accepted once over authenticated Mini App RPC, validated, and persisted solely in the backend database.
- API serialization explicitly strips `bot_token`, returning only safe metadata (`bot_username`, `bot_first_name`, `publish_url`, `published_at`).
- Buyers interacting with Bot 2 receive a scoped deep-link into the Mini App (`buyerOnly` mode) where management tabs, supplier cost fields, and admin mutations are disabled both in UI and server-side guards.

## 5. Graceful Demo & Preset Onboarding
New store owners often abandon empty software before adding their first 10 items. RohasX Mart ships curated vertical presets (**Pharmacy**, **Grocery**, **Electronics**) and a one-click resettable demo catalog so merchants can test live checkout, alerts, and Bot 2 publishing immediately before importing real SKUs.
