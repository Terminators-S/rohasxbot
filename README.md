<div align="center">

# 🛍️ RohasX Mart (`@rohasxbot`)

### Universal Inventory & Multi-Storefront Operating System Inside Telegram

**Every shelf, one live store — manage medicine, grocery, electronics, and custom catalogs in real time, then launch your own branded Telegram Storefront Bot in 60 seconds.**

[![Live Interactive Demo](https://img.shields.io/badge/Live%20Demo-Try%20Now%20(No%20Login)-b6523f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://terminators-s.github.io/rohasxbot/)
[![Telegram Mini App](https://img.shields.io/badge/Platform-Telegram%20Hub%20%2B%20Storefront%20Bot-0088cc?style=for-the-badge&logo=telegram&logoColor=white)](https://terminators-s.github.io/rohasxbot/)
[![Languages](https://img.shields.io/badge/Language-ខ្មែរ%20%7C%20English-10b981?style=for-the-badge)](https://terminators-s.github.io/rohasxbot/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> **Want to run your store on RohasX Mart?** [Request Access](../../issues/new?template=request_access.md) · [Launch Interactive Demo](https://terminators-s.github.io/rohasxbot/)

</div>

---

> [!NOTE]
> This public repository is the **official product showcase, architecture & methodology guide, and interactive demo** for RohasX Mart. Production serverless backend and bot source code remain private; showcase docs and the interactive demo are released under the [MIT License](LICENSE).

---

## Why Merchants Switch to RohasX Mart

Small pharmacies, grocery marts, and electronics shops using Telegram usually split inventory across paper notebooks, static price photos, and manual chat replies — leading to oversold items, expired batches, and messy order tracking.

| Before (Manual Chat & Spreadsheets) | With RohasX Mart |
|---|---|
| Customers ask *"Is this still in stock?"* | **Live stock badges** synchronized directly with every shelf |
| Separate apps for POS, stock, and Telegram | **Dual-mode Mini App**: Buyer Storefront + Stock Control Center in one place |
| Fixed rigid fields that break across industries | **Dynamic category custom-field schemas** (e.g., dosage/expiry for pharmacy, warranty/specs for tech) |
| Manual stock math with silent mistakes | **Immutable Stock Movement Ledger** (`Stock In`, `Stock Out`, `Exact Count`, `Return`, `Damaged`, `Order`) |
| Single hardcoded bot per deployment | **1-Click Storefront Bot Builder**: paste a `@BotFather` token to launch your own branded Bot 2 |
| USD vs. KHR confusion | **Dual-currency USD + KHR engine** with configurable live exchange rate |

---

## Standout Features

### 🏪 Dual-Bot Hub & Spoke Commerce
- **Control Center Hub (`@rohasxbot`)** — Owners manage multiple isolated stores, products, categories, stock adjustments, expiry alerts, and orders from one unified Mini App or Telegram commands (`/stock`, `/alerts`, `/orders`).
- **Branded Storefront Bot (Bot 2)** — Paste any `@BotFather` token in **Settings → Connect Storefront Bot** to automatically register commands, configure the Mini App menu button, and route buyers via deep-link (`/start store_<slug>`) straight into a **buyer-locked storefront** with zero admin controls exposed.

### 📦 Real-Time Inventory & Ledger Engineering
- **Industry-Agnostic Presets + Custom Schemas** — Ready-to-use templates for **Pharmacy / Medicine**, **Grocery / Mart**, **Electronics**, or custom verticals with per-category custom metadata fields.
- **Batch & Expiry Tracking** — Automatic monitoring for *Expired*, *Expiring Soon* (configurable alert window), *Low Stock*, and *Out of Stock* SKUs.
- **Atomic Order Deduction & Restore** — Placing an order atomically deducts shelf stock and records a `stock_movements` audit row; cancelling an order restores stock cleanly with a reversal entry.
- **Bilingual Khmer (`ខ្មែរ`) & English + Auto Light/Dark Theme** — Crisp Khmer typography (`Noto Sans Khmer`), USD/KHR dual display, and instant theme switching.

---

## How It Works

```mermaid
flowchart LR
  O["Store Owner"] -->|"Stock Control Center (Mini App)"| HUB["Serverless Core & Isolated Cloud DB"]
  HUB -->|"Publish Bot Token"| B2["Merchant's Branded Bot 2 (@BotFather)"]
  C["Shoppers"] -->|"/start store_<slug>"| B2
  B2 -->|"Buyer-Locked Storefront URL"| HUB
  HUB -->|"Atomic Checkout"| LEDGER["Orders + Stock Movement Ledger + Alerts"]
```

Deep dive: [ARCHITECTURE.md](ARCHITECTURE.md) · [METHODOLOGY.md](METHODOLOGY.md) · [FEATURES.md](FEATURES.md)

---

## Try the Interactive Demo

No install, no login, 100% browser-local state:

**[👉 Launch RohasX Mart Interactive Demo](https://terminators-s.github.io/rohasxbot/)**

Switch between **Customer Storefront** and **Stock Control Center**, toggle **ខ្មែរ / EN** and **Light / Dark**, place a simulated KHQR/Cash order to watch stock deduct and ledger rows appear, test **Stock In / Exact Count**, and preview the **Storefront Bot Builder**.

---

## License & Disclaimers

- **MIT License** — applies to this showcase repository's documentation, diagrams, and interactive demo ([LICENSE](LICENSE)).
- **Independent Product** — Not affiliated with or endorsed by Telegram. All trademarks belong to their respective owners.
