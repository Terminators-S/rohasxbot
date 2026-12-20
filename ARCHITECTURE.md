# Architecture Overview

RohasX Mart uses a **multi-tenant serverless V8 isolate architecture** paired with a **Dual-Bot Hub & Spoke** pattern so a single platform hosts both merchant operations and customer-facing branded bots without spinning up per-tenant servers.

---

## System Topology

```mermaid
flowchart TB
  subgraph TG["Telegram Ecosystem"]
    OWNER["Store Owner"]
    HUBBOT["Hub Bot (@rohasxbot)"]
    CUST["Shoppers"]
    BOT2["Merchant Storefront Bot (Bot 2)"]
  end

  subgraph CORE["Serverless Runtime (V8 Isolate)"]
    UI["React 19 + TanStack Query Mini App"]
    EP["Authenticated Mini App Endpoints"]
    BRIDGE["Bot Bridge & Scheduler (pollStoreBots)"]
    DB[("Multi-Tenant Cloud SQLite")]
  end

  OWNER <--> HUBBOT
  OWNER <--> UI
  UI <--> EP
  EP <--> DB
  HUBBOT <--> DB
  BRIDGE <-->|"Sync Menu, Webhook/Poll & Deep Links"| BOT2
  CUST <--> BOT2
  BOT2 -->|"Buyer-Locked WebApp Launch"| UI
```

---

## Core Architectural Pillars

### 1. Multi-Tenant Store Isolation (`store_id` & `slug`)
Every store record (`stores`) owns isolated `categories`, `products`, `stock_movements`, `orders`, and `order_items` keyed by `store_id`.
- Owners authenticated via Telegram `initData` HMAC see only stores matching their `owner_tg_id`.
- Buyer sessions launched via `?store=<slug>&buyer=1` or `/start store_<slug>` are strictly pinned to that store's public storefront slice — administrative endpoints and cost prices are never exposed.

### 2. Dual-Bot Hub & Spoke Publishing
Instead of forcing merchants to host code:
1. Merchant creates a bot in `@BotFather` and pastes the token into **Settings → Connect Storefront Bot**.
2. The serverless `publishStoreBot` endpoint validates the token format, verifies bot identity via Telegram `getMe`, configures commands + WebApp launch button, and stores the token **server-side only** (never returned to frontend responses).
3. Background schedule `pollStoreBots` keeps connected storefront bots responsive and routes `/start` deep links cleanly into the buyer storefront.

### 3. Atomic Stock & Order Consistency
- Every order placement validates live shelf quantities, computes dual-currency totals, inserts `orders` + `order_items`, decrements `products.stock`, and writes an immutable `stock_movements` audit entry (`stock_before`, `stock_after`, `quantity_delta`, `reference_code`).
- Cancelling an order performs the exact inverse transaction, guaranteeing inventory never silently drifts.

### 4. Dynamic Category Schemas (`custom_fields_schema`)
Rather than hardcoding columns for every retail niche, each category defines a JSON schema of custom attributes (e.g., `Dosage`, `Form`, `Prescription` for medicine; `Warranty`, `Storage`, `Model` for electronics) rendered dynamically in the storefront and product editor.
