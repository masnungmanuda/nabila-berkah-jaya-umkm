# Nabila Berkah Jaya — Digital Storefront, Catalog & WhatsApp Commerce Platform

**Built a production e-commerce storefront for a local textile & convection UMKM in Banyumas — Next.js + Laravel, SEO-optimized, WhatsApp-first checkout, single VPS deployment.**

**Live Website:** [https://www.nabilaberkahjaya.my.id/](https://www.nabilaberkahjaya.my.id/)  
**Role:** Sole Full-Stack Developer (Discovery, UI/UX Design, Development, Deployment & Maintenance)  
**Client Sector:** Indonesian MSME (UMKM) — Retail & Semi-Wholesale Sewing Thread & Garment/Convection Supplies  
**Location:** Kalitapen, Purwojati, Banyumas, Central Java, Indonesia  
**Project Status:** Production (Live — Ongoing Physical-to-Digital Catalog Onboarding)

> **Portfolio Case Study Notice:** The production source code and client operational database are proprietary and remain private. This repository documents the business problem, product decisions, system architecture, and engineering playbook behind the live platform.

---

## Overview

**Nabila Berkah Jaya** is a local Indonesian UMKM based in **Kalitapen, Purwojati, Banyumas**, supplying sewing threads, garment accessories, and convection equipment for retail buyers and local garment workshops (`konveksi`).

This project was built to transition a conventional counter-based store into a credible, mobile-first digital storefront—giving buyers an official online catalog connected directly to WhatsApp for fast ordering, while enabling non-technical store staff to digitize physical shelf inventory gradually from a smartphone or tablet.

---

## The Problem

Before having an official website, the store faced the classic growth bottlenecks common to local Indonesian UMKM businesses:

- **Invisible on Google:** Prospective buyers and garment workshops searching online for sewing and convection suppliers around Purwojati / Banyumas could not find the business.
- **Informal Selling Channels:** Promotion relied heavily on word-of-mouth, WhatsApp Status updates, and manually resending product photos in chat.
- **No Official Catalog:** New buyers hesitated to trust or place semi-wholesale orders because there was no centralized catalog displaying available categories, unit options, or up-to-date pricing.
- **Repetitive Admin Bottleneck:** Store staff repeatedly answered the same manual inquiries (*"Is this item in stock?"*, *"What colors are available?"*, *"What is the wholesale price per pack?"*) before a transaction even began.
- **Zero-PC Store Reality:** Daily operations run strictly on **Android phones and tablets** rather than desktop cashier computers—meaning any catalog update workflow had to work effortlessly on mobile screens.

---

## The Solution

Instead of forcing an over-engineered marketplace with payment gateway friction, I designed a **mobile-first official catalog + WhatsApp conversion engine** backed by a lightweight, mobile-friendly admin workflow:

1. **Searchable Official Digital Storefront:** Serves as the store's 24/7 digital showroom with real-time stock status, retail & wholesale unit options, and color/specification variant selection.
2. **Frictionless WhatsApp Order Engine:** Buyers add items to an on-site order cart or tap directly from a product card to generate a pre-formatted WhatsApp message containing exact SKU, selected unit, variant specification, and quantity—eliminating slow back-and-forth clarification.
3. **No-Code Mobile Digitization Workflow:** Because migrating a physical store's full inventory into digital form takes time, I built both a responsive web Admin Dashboard and a dedicated **PIN-authenticated Mobile Quick Input** screen so the owner and staff can photograph and publish products directly from the shop floor using their phones.

---

## Key Features

| Feature | Business Value |
| :--- | :--- |
| **Trust-First Homepage** | Communicates the store's core value propositions (fast delivery, guaranteed industrial quality, competitive retail & wholesale pricing) immediately above the fold to earn new buyer confidence. |
| **Live Product Catalog & Multi-Unit Pricing** | Displays product photos, categories, SKUs, retail prices, wholesale unit tiers, and color/specification variants so buyers self-serve product details before messaging the admin. |
| **Structured WhatsApp Order & Cart CTA** | Converts high-intent visitors into pre-qualified WhatsApp orders by automatically formatting item details, variants, and quantities—matching how Indonesian UMKM buyers prefer to transact. |
| **Store Identity & Wholesale Procurement CTA** | Positions the business as a dependable supply partner for local garment workshops rather than an informal social-media seller. |
| **Direct Store Contact & Address** | Displays verified store contact details and physical address (Kalitapen, Purwojati, Banyumas) managed dynamically via settings so buyers can verify store legitimacy or arrange pickup. *(Note: Interactive map embed is intentionally deferred to a future iteration.)* |
| **Local SEO & Structured Data** | Implements Server-Side Rendering (SSR), dynamic meta tags, `sitemap.xml`, `robots.txt`, and `Schema.org` JSON-LD (`Store` & `Product`) to strengthen discoverability on Google Search. |
| **Mobile-First UX & Bottom Navigation** | Engineered specifically for the ~90% of UMKM buyers browsing on smartphones, featuring fast load times, thumb-friendly bottom navigation, and zero desktop clutter. |
| **Zero-Coding Admin & Mobile Quick Input** | Empowers the owner and staff to gradually migrate physical inventory online—uploading photos from a phone camera and adjusting prices in seconds without touching code. |

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript 5 | SSR storefront for SEO, fast client interactivity, and type-safe UI components |
| **Styling & UI** | Tailwind CSS v4, Lucide React, Recharts | Mobile-first responsive design system and lightweight dashboard analytics |
| **Backend API** | Laravel 12 (PHP 8.3), Laravel Sanctum 4 | RESTful API, token authentication, rate limiting, and Role-Based Access Control (RBAC) |
| **Database** | MySQL 8 | Relational storage for catalog, multi-unit pricing, incoming orders, inventory, and store settings |
| **Web Server & Runtime** | Nginx, PHP 8.3-FPM, PM2 | Reverse proxy routing, static media caching, Gzip compression, and Node.js process management |
| **Hosting & Security** | Ubuntu 24.04 LTS VPS, Let's Encrypt (Certbot), UFW | Cost-effective single-VPS hosting with automated HTTPS/SSL on `.my.id` domain |

---

## My Role

As the **Sole Developer**, I owned the entire lifecycle end-to-end:

- **Product & Business Discovery:** Mapped real counter workflows (retail vs. semi-wholesale pricing, phone/tablet-only operations, WhatsApp ordering habits, and incremental physical-to-digital catalog onboarding).
- **UI/UX & Frontend Engineering:** Designed and implemented the mobile-first public storefront, variant/unit selector modal, WhatsApp cart generator, and mobile-friendly admin UI.
- **Backend & Data Modeling:** Architected the Laravel REST API, multi-unit & variant schema, role permissions (`Owner`, `Admin`, `Cashier`), PIN quick-input auth, and rate-limited public order endpoints.
- **DevOps, SEO & Maintenance:** Provisioned the Ubuntu VPS, configured Nginx reverse proxy + SSL, implemented technical SEO (`JSON-LD`, dynamic metadata, sitemap), and established a monthly backup and maintenance routine.

---

## Current Rollout & Business Impact

- **Official Digital Address:** The store now operates on a credible `.my.id` domain (`nabilaberkahjaya.my.id`) ready to be shared via WhatsApp profiles, packaging, and Google Search.
- **Self-Service Product Discovery:** Prospective customers can inspect product specs, retail/wholesale tiers, and stock availability before initiating chat, reducing repetitive manual explanations.
- **Incremental Real-to-Digital Migration (In Progress):** Transitioning a physical sewing and textile store's full SKU catalog into digital format is an ongoing operational process. Designing a **zero-code mobile Quick Input flow** allows the store team to photograph and add physical products incrementally at their own pace without halting daily counter sales or relying on a developer.
- **Next Planned Enhancements:** Continuing full physical SKU digitization and adding external location discovery (Google Business Profile / Maps link) once the core catalog migration reaches target coverage.

---

## Documentation Index

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System architecture diagram, stack rationale for UMKM budgets, sanitized WhatsApp order & admin workflows, SEO/performance strategy, and deployment topology.
- **[docs/UMKM-PLAYBOOK.md](./docs/UMKM-PLAYBOOK.md)** — My repeatable engineering and business checklist for building high-converting websites for local Indonesian UMKM clients.

---

## Disclaimer

This repository is published strictly as a **technical portfolio and architectural case study**.
- All production source code is proprietary to the client and excluded from this repository.
- No real customer records, sales figures, revenue numbers, private credentials, or internal product pricing sheets are included.
- Code snippets in `ARCHITECTURE.md` are **sanitized pseudo-implementations** written purely to illustrate architectural patterns.
