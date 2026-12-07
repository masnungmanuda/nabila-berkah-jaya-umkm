# System Architecture — Nabila Berkah Jaya

This document outlines the technical architecture, engineering trade-offs, SEO & mobile performance strategy, and single-VPS deployment topology powering **Nabila Berkah Jaya** ([https://www.nabilaberkahjaya.my.id/](https://www.nabilaberkahjaya.my.id/)).

---

## 1. High-Level Architecture

The platform is engineered as a **decoupled monorepo** (Next.js frontend + Laravel REST API) served behind a single Nginx reverse proxy on one Ubuntu VPS. This delivers modern SSR SEO performance and a responsive storefront while keeping monthly infrastructure costs predictable for a local UMKM.

### Mermaid Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["User Devices (90%+ Mobile)"]
        Buyer["Buyer Smartphone / Browser"]
        Staff["Store Owner / Staff (Phone / Tablet)"]
        WA["WhatsApp App (wa.me Deep Link)"]
    end

    subgraph Edge["VPS Edge — Ubuntu 24.04 LTS"]
        Nginx["Nginx Reverse Proxy\nHTTPS (Certbot SSL) + Gzip + Static Cache"]
    end

    subgraph App["Application Services"]
        NextJS["Next.js 16 (App Router + SSR)\nManaged by PM2 (Port 3000)"]
        Laravel["Laravel 12 REST API\nPHP 8.3-FPM + Sanctum Auth + RBAC"]
    end

    subgraph Data["Persistence Layer"]
        MySQL[("MySQL 8 Database\nCatalog, Variants, Units, Orders, Settings")]
        Storage[("Local Public Storage\nProduct Photos & Store Branding")]
    end

    Buyer -->|HTTPS| Nginx
    Staff -->|HTTPS| Nginx
    Buyer -.->|Pre-filled Order Message| WA

    Nginx -->|"/"| NextJS
    Nginx -->|"/api/* & /sanctum/*"| Laravel
    Nginx -->|"/storage/* (30-day cache)"| Storage

    NextJS -->|SSR Fetch + Client Revalidation| Laravel
    Laravel --> MySQL
    Laravel --> Storage
```

### Plain-Text Fallback Topology

```text
[ Buyer Mobile / Staff Tablet ]
              |
         HTTPS (443)
              v
  +-----------------------+
  |  Nginx Reverse Proxy  |  <-- Certbot Let's Encrypt SSL + Gzip
  +-----------------------+
     |        |        |
     | (/)    | (/api) | (/storage)
     v        v        v
[Next.js 16] [Laravel 12] [Static Media]
   (PM2)     (PHP 8.3-FPM) (30d Cache)
     |            |
     +----API---->+----> [MySQL 8 Database]
```

---

## 2. Core Components

### 2.1 Frontend (Next.js 16 App Router + TypeScript + Tailwind CSS v4)
- **Hybrid SSR + Live Revalidation:** The storefront landing page server-renders initial categories, products, and store settings (`revalidate: 30`) so search engine crawlers receive full HTML immediately, while client-side mount revalidation ensures prices and stock indicators stay fresh as staff continue migrating physical products online.
- **Mobile-First Layout:** Built with Tailwind CSS v4, featuring a sticky mobile bottom navigation bar (Home, Categories, Catalog, Cart, WhatsApp), compact mobile hero banner, and responsive product grids.
- **Interactive Catalog & Variant Modal:** Supports real-time search, category filtering, multi-unit selection (e.g., single retail unit vs. wholesale pack), and color/specification notes before adding to the order cart.

### 2.2 Backend API (Laravel 12 + Sanctum + MySQL 8)
- **Public Storefront Endpoints (Read-Optimized & Rate-Limited):**
  - `GET /api/public/home` — Featured categories and landing payload.
  - `GET /api/public/products` — Paginated active catalog with units and variant options.
  - `GET /api/public/settings` — Dynamic store branding, tagline, contact number, and physical address.
  - `POST /api/public/orders` — Rate-limited endpoint (`throttle`) that logs incoming cart orders so store staff can review pending WhatsApp inquiries internally.
- **Authenticated Admin Endpoints (Sanctum + RBAC):**
  - Enforces role middleware (`Owner`, `Admin`, `Cashier`) across product CRUD, inventory adjustments, incoming order processing, and store profile settings.
  - Exposes a dedicated **PIN-authenticated Quick Input** endpoint (`POST /api/quick-input/pin`) with rate limiting so staff can photograph and register physical inventory directly from a phone during the ongoing store digitization phase.

### 2.3 Product Data Model (Sanitized Concept)

To handle real textile and convection retail workflows (retail vs. wholesale pricing and color variations) cleanly without duplicating SKUs, the catalog uses a normalized relational structure:

```text
categories (id, name, slug)
    └── 1:N ──> products (id, category_id, name, sku, base_unit, retail_price, stock, variants_json, image_url)
                    └── 1:N ──> product_units (id, product_id, unit_name, conversion_qty, wholesale_price)

store_settings (key, value)  --> shop_name, tagline, address, whatsapp_number, hero_copy, logo
public_orders  (id, order_code, customer_name, customer_phone, notes, status)
    └── 1:N ──> order_items (product_id, unit_name, variant_note, qty, subtotal)
```

### 2.4 WhatsApp Commerce Integration (Sanitized Pseudo-Code)

Rather than adding payment gateways that introduce transaction fees and checkout friction for local UMKM buyers, checkout flows directly into a structured WhatsApp deep link (`wa.me`):

```typescript
// Sanitized pseudo-implementation of the WhatsApp Order Builder
function buildWhatsAppOrderUrl(
  storePhone: string,
  item: CatalogItem,
  selection: UserSelection
): string {
  const normalizedPhone = normalizeIndonesianPhone(storePhone); // e.g., 08xx -> 628xx

  const lines = [
    `Hello Admin, I saw this item on the official website catalog:`,
    ``,
    `Item: ${item.name} (${item.sku})`,
    `Category: ${item.categoryName}`,
    `Unit / Qty: ${selection.qty} x ${selection.unitLabel}`,
    selection.variant ? `Variant / Spec: ${selection.variant}` : null,
    `Estimated Price: ${formatIDR(selection.unitPrice)}`,
    ``,
    `Could you confirm stock availability and total cost?`,
  ].filter(Boolean);

  return `https://wa.me/${normalizedPhone}?text=${encodeURIComponent(lines.join("\n"))}`;
}
```

**Why this pattern works for UMKM:**
- Buyers stay inside WhatsApp, the channel they already trust for negotiating wholesale quantities and confirming local pickup/delivery.
- Store admins receive structured specs (SKU, unit, variant) on the very first message instead of spending 10 messages asking for clarification.
- Zero payment gateway MDR fees or settlement delays.

### 2.5 Zero-Coding Admin Workflow (Built for Ongoing Physical-to-Digital Migration)

Because digitizing hundreds of physical shop items happens incrementally alongside daily store operations, the admin workflow prioritizes speed on smartphones:

```text
[Owner/Staff opens phone browser at the shop]
        │
        ├── Fast Path: Mobile Quick Product Input (/input-produk + Store PIN)
        │      └─> Snap/upload product photo -> enter name, category, retail/wholesale price -> Save
        │
        └── Full Control: Admin Dashboard (/dashboard)
               └─> Edit prices, manage stock, update store tagline/address/WA number, process incoming orders
        │
        v
[Saved to MySQL + /storage] ──> Live on public storefront within <= 30 seconds (no code / no redeploy)
```

---

## 3. Why This Stack for an Indonesian UMKM?

| Decision Criteria | Engineering Choice | Rationale |
| :--- | :--- | :--- |
| **Low Monthly Cost** | Single Ubuntu VPS running Nginx + Next.js + Laravel + MySQL | Predictable low monthly operational cost compared to managed multi-service cloud hosting or SaaS platforms with recurring subscription/commission fees. |
| **SEO & First-Load Speed** | Next.js App Router (SSR) | Delivers crawlable HTML immediately to Googlebot and renders fast on entry-level Android phones over mobile networks. |
| **Business Growth Readiness** | Laravel 12 API + MySQL | Launches cleanly as a digital storefront while supporting operational expansion (inventory tracking, order logs, multi-unit wholesale pricing) without needing a rewrite later. |
| **Maintainability** | Strict TypeScript + Standard Laravel Conventions | Clean UI/API separation makes incremental feature delivery and long-term maintenance low-risk. |

---

## 4. SEO & Mobile Performance Strategy

### Local SEO Implementation
- **Dynamic Metadata (`generateMetadata`):** Pulls store name, tagline, and description dynamically from database settings so updates automatically propagate to `<title>`, OpenGraph, and Twitter cards.
- **Structured Data (`Schema.org` JSON-LD):** Injects `@type: Store` (business name, description, URL, physical address in Kalitapen, Purwojati, Banyumas, and IDR price range) and `@type: ItemList` of `Product` + `Offer` (`InStock` / `OutOfStock`) directly into the SSR HTML for rich Google indexing.
- **Crawl Infrastructure:** Automated `sitemap.ts`, `robots.ts`, canonical URLs, and web app `manifest.json`.
- **Scope Trade-Off (Maps):** An embedded Google Maps widget is intentionally omitted in the current release to keep page weight minimal and avoid third-party Maps script overhead on mobile; physical store address and direct WhatsApp contact are prominently displayed instead.

### Mobile Performance Optimization
- **Nginx Static Asset Caching:** Product photos under `/storage/` are served directly by Nginx (bypassing PHP and Node.js) with `expires 30d` and `Cache-Control: public, no-transform`.
- **Gzip Compression:** Enabled at the Nginx edge for HTML, CSS, JS, JSON, and SVG responses.
- **Lean Rendering:** Utility-first Tailwind CSS v4 compiles only used styles, and `next/font` self-hosts the display font with `display: swap` to prevent layout shift (CLS).

---

## 5. Deployment, Security & Maintenance

- **Domain & DNS:** Uses an affordable, locally recognizable Indonesian `.my.id` domain (`nabilaberkahjaya.my.id` & `www.nabilaberkahjaya.my.id`) with DNS `A` records pointing to the VPS.
- **HTTPS / SSL:** Automated free TLS certificates via **Let's Encrypt Certbot** with HTTP-to-HTTPS redirection and automatic renewal.
- **Process Supervision:** Next.js runs persistently under **PM2** (auto-restart on crash/reboot); Laravel runs via **PHP 8.3-FPM** managed by `systemd`.
- **Hardening Baseline:**
  - UFW firewall permitting only HTTP (`80`), HTTPS (`443`), and a non-standard SSH port.
  - Laravel API rate limiting (`throttle`) on login, PIN quick-input, and public order submission endpoints.
  - Strict separation of environment secrets (`.env` excluded from version control).
- **Backup & Maintenance Cadence:**
  - **Monthly backup routine (every 1 month):** Scheduled backups of the MySQL database (`mysqldump`) and `/storage/app/public/` product media to safeguard catalog data as physical-to-digital migration grows.
  - Repeatable deployment script (`composer install --no-dev`, `artisan migrate --force`, Laravel config/route/view cache rebuild, `npm run build`, and graceful reload of PHP-FPM, PM2, and Nginx).
