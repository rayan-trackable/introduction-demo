# Flypost Delivery Platform

A delivery management platform I build and maintain as founding full-stack developer. It covers the whole journey of an order: merchant request, pickup, warehouse, driver, cash collection and merchant payout.

It has been in daily production use since September 2025.

| Orders | Merchants that placed orders | Staff users |
|---|---|---|
| 43,000+ | 590+ | 80+, mostly drivers |

*Figures from December 2026. The source code is private, so this repository describes the architecture and the main engineering decisions.*

## Architecture

```mermaid
flowchart TB
  staff["Staff web app<br/>Nuxt 3"] --> nginx
  merchant["Merchant web app<br/>Nuxt 3"] --> nginx
  partner["Partner systems<br/>and Shopify stores"] --> nginx
  nginx["Nginx reverse proxy"] --> access
  nginx --> ops
  nginx --> money
  nginx --> connect
  subgraph services["14 Dockerized Node.js services"]
    access["Access<br/>auth"]
    ops["Operations<br/>base, merchant, client, inventory, pricing, file"]
    money["Money<br/>wallet, invoice, expenses"]
    connect["Connections<br/>integration, notification, shopify"]
    backup["Maintenance<br/>backup"]
  end
  services --> mongo[("MongoDB")]
  services --> redis[("Redis")]
```

Each service owns one domain. Services call each other over HTTP, and BullMQ queues on Redis handle background work such as webhook delivery.

## Screenshots

*Real screens from the live system. Personal and financial details are hidden.*

**Staff app: orders**

![Orders table in the staff app](screenshots/staff-orders.png)

**Staff app: wallets**

![Wallet management in the staff app](screenshots/wallets.png)

**Merchant app: dashboard**

![Dashboard in the merchant app](screenshots/merchant-dashboard.png)

**On mobile: staff orders and merchant dashboard**

<img src="screenshots/staff-orders-mobile.png" alt="Staff orders on mobile" width="300"> <img src="screenshots/merchant-dashboard-mobile.png" alt="Merchant dashboard on mobile" width="300">

## Tech stack

- **Backend:** Node.js, TypeScript, Express, NestJS, BullMQ, WebSockets
- **Frontend:** Vue 3, Nuxt 3, Pinia, Element Plus, TailwindCSS, AG Grid
- **Shopify app:** React, React Router
- **Data:** MongoDB, Redis
- **Infrastructure:** Docker, Nginx, CI/CD, Linux, Huawei Cloud

## Services

| Service | Responsibility |
|---|---|
| auth | Login, JWT, sessions, live online users over WebSockets |
| base | Orders, drivers, branches, returns, schedules, reports |
| merchant | Merchants, their team members and order requests |
| client | Customers, contacts and addresses |
| pricing | Delivery fees and pricing rules |
| inventory | Stock receiving, reservations and movements |
| wallet | Double-entry ledger for all cash and balances |
| invoice | Merchant invoices and payouts |
| expenses | Expenses, payroll, vehicles and alerts |
| integration | External API access, keys and webhook settings |
| notification | Inbox, WhatsApp, email, SMS and signed webhooks |
| shopify | Sends Shopify orders in and delivery status back |
| file | File and image uploads |
| backup | Scheduled database backups |

## Engineering highlights

### Cash on delivery that always balances

**Problem:** drivers collect cash for many merchants, and the money passes through several hands before payout. A repeated request must never count the same cash twice.

**Solution:** a double-entry ledger, where every movement debits one account and credits another. Each entry carries an idempotency key protected by a unique database index, so a retry is rejected instead of being recorded again. It supports multiple currencies.

### Webhooks merchants can trust

**Problem:** merchant servers go offline, and they need proof that a call is really from us.

**Solution:** each webhook is signed with HMAC-SHA256 over the timestamp and body. Failed deliveries are retried up to 6 times over about 38 hours, with a stable ID so merchants can ignore duplicates. During a secret rotation, both the old and new signatures are sent. Secrets are encrypted at rest.

### Shopify in both directions

**Problem:** merchants who sell on Shopify should not have to retype their orders.

**Solution:** a private Shopify app sends new and updated orders to the platform through a queue. Delivery status comes back to the Shopify order as fulfillment and tracking events.

### Scanning on any phone

**Problem:** warehouse staff scan many parcels, on different devices.

**Solution:** a shared npm package that uses the browser's native barcode detector, falls back to WebAssembly, and also supports handheld scanners. Both web apps use it.

## About me

Rayan Nassar, full-stack developer based in Lebanon, available on-site or remote.

[LinkedIn](https://www.linkedin.com/in/rayan-nassar-552063299) | rayannassar2004@gmail.com
