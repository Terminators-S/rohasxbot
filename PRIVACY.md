# Privacy Policy (Summary)

RohasX Mart processes only the minimum data needed to operate store catalogs, inventory ledgers, and buyer orders inside Telegram:

- **Telegram Identity** — Verified `user.id`, display name, and `@username` provided by Telegram WebApp `initData` are used strictly for store ownership authorization and linking buyer orders.
- **Store & Order Data** — Merchant inventory, category schemas, stock movements, and buyer order details are isolated per store (`store_id`).
- **Bot Tokens** — Connected Storefront Bot tokens provided by store owners are stored server-side only to bridge storefront updates and are never returned to client browsers or Mini App API responses.
- **Interactive Demo** — The public GitHub Pages demo runs 100% locally in your browser using `localStorage` and sample catalog data; no personal data is transmitted to any server.
