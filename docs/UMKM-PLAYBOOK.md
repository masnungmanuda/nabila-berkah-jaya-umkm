# The Indonesian UMKM Website Engineering Playbook

A practical, business-first checklist I follow when building digital storefronts for local Indonesian MSME (UMKM) clients—refined through real production work including **Nabila Berkah Jaya** (Kalitapen, Purwojati, Banyumas).

> **Core Philosophy:** An UMKM website is not an art gallery. Its job is simple: **earn buyer trust in 5 seconds, answer 80% of repetitive product questions automatically, and push high-intent buyers straight into WhatsApp.**

---

## Phase 1: Business & Buyer Discovery (Before Writing Code)

- [ ] **Identify the Core Conversion Goal:** Determine whether the client needs direct WhatsApp orders, walk-in store visits, semi-wholesale B2B inquiries, or a hybrid.
- [ ] **Audit Current Sales Friction:** Ask the owner for the *top 5 questions customers repeatedly ask on WhatsApp* (price, minimum wholesale qty, color/size variants, stock, delivery options). Every one of these must be answered on the site.
- [ ] **Map the Real Operating Devices:** Verify what hardware the shop actually uses. Most Indonesian UMKM shops operate exclusively on **Android smartphones/tablets**—never design an admin panel that requires a laptop to use.
- [ ] **Define Pricing & Unit Reality:** Clarify if the business sells in single retail units, packs/dozens, or custom variants, and how often prices change.
- [ ] **Avoid Over-Engineering:** Skip payment gateways, mandatory buyer accounts, and heavy third-party map widgets in v1 unless truly needed. Every extra second of load time or form friction kills mobile conversion.

---

## Phase 2: Content & Incremental Product Digitization

- [ ] **Store Identity Kit:** Collect official business name, short tagline, logo (clean PNG/SVG), physical address, and active WhatsApp Business number.
- [ ] **Trust Signals (Authentic Only):** Gather real business strengths (e.g., retail & wholesale availability, genuine industrial stock, responsive local service). *Never invent fake testimonials or inflated sales numbers.*
- [ ] **Plan for Incremental Catalog Migration:** Physical UMKM shops often carry hundreds of SKUs and color variants—do **not** delay launch waiting for 100% of shelves to be photographed. Launch with core categories first and give staff a fast mobile tool to upload remaining items progressively.
- [ ] **Product Photo Guidelines:** Coach the owner to shoot consistent, well-lit photos using a smartphone (clean background, clear angle, square/4:3 framing).
- [ ] **Image Optimization:** Compress and cache uploaded product photos so mobile catalog pages load quickly even on rural/suburban cellular networks.

---

## Phase 3: Designing the WhatsApp Conversion Funnel

- [ ] **Visible Primary CTAs:** Place clear WhatsApp CTAs in three strategic spots: Hero section (general consultation), Product cards/modal (specific item inquiry), and Floating/Bottom-nav quick action.
- [ ] **Pre-Filled Structured Messages:** Never link to a blank WhatsApp chat. Always pre-populate the `wa.me` URL with:
  - Product name & SKU
  - Selected unit (retail vs. wholesale) & quantity
  - Selected color/specification variant
  - Clear closing question (*"Is this item available for pickup/delivery today?"*)
- [ ] **Phone Number Normalization:** Sanitize stored phone numbers cleanly into international format (`628...`) so `wa.me` links work reliably across Android and iOS.
- [ ] **Test the Full Loop:** Tap every CTA on a real phone and verify the message opens cleanly inside WhatsApp with readable line breaks.

---

## Phase 4: Catalog Information Architecture

- [ ] **Scannable Categories:** Keep top-level categories short, familiar, and aligned with how local buyers actually search—not internal warehouse jargon.
- [ ] **Instant Search & Filtering:** Ensure buyers can search by common product names or filter by category in 1–2 taps.
- [ ] **Clear Stock & Pricing Indicators:** Show price, unit label (e.g., `/ Pcs`, `/ Pack`), and stock availability clearly so buyers do not have to guess.
- [ ] **Wholesale & Variant Clarity:** Expose color options or bulk unit tiers in a clean mobile-friendly modal before checkout/WhatsApp handoff.

---

## Phase 5: Zero-Coding Handover & Admin Workflow

- [ ] **Self-Service Product Updates:** Provide a dead-simple mobile interface (Admin Dashboard + PIN-protected Quick Input) so store staff can upload new product photos and update prices from the counter without calling a developer.
- [ ] **Dynamic Store Settings:** Store editable copy (hero headline, tagline, phone number, address) in the database so routine store changes never require a code redeploy.
- [ ] **Role Separation:** Separate `Owner` permissions (settings, reports) from `Staff/Admin` permissions (catalog, incoming orders) to prevent accidental changes.
- [ ] **15-Minute Practical Training:** Walk the owner/staff through adding 1 real product and updating 1 price on their own phone before handover.

---

## Phase 6: Real-Device Mobile Testing

> *~90% of local UMKM traffic comes from smartphones—desktop-only testing guarantees missed UX bugs.*

- [ ] **Test on Mid/Low-End Android Phones:** Verify smooth scrolling, readable typography, and zero horizontal overflow on 360px–412px viewports.
- [ ] **Thumb-Zone Ergonomics:** Ensure navigation, search, cart drawer, and WhatsApp buttons are comfortably reachable with one hand.
- [ ] **Slow-Network Simulation:** Test page load under throttled 3G/4G conditions; verify image fallbacks, Gzip compression, and static asset caching headers.
- [ ] **In-App Browser Testing:** Verify rendering across Android Chrome, Safari iOS, and WhatsApp's in-app browser (critical when the store link is shared in WhatsApp chats and statuses).

---

## Phase 7: Local SEO & Google Indexing

- [ ] **Keyword-Aligned Titles & Meta Descriptions:** Include the exact business name, main product category, and local area naturally in `<title>` and `<meta name="description">`.
- [ ] **Structured Data (`JSON-LD`):** Add `Store` / `LocalBusiness` and `Product` schema so Google understands the business entity, location, and catalog items.
- [ ] **Technical Crawlability:** Verify `https://`, canonical URLs, `robots.txt`, and `sitemap.xml` return HTTP 200 without redirect loops.
- [ ] **OpenGraph Preview Check:** Share the live URL in WhatsApp to confirm the link preview renders the right title, description, and thumbnail image.
- [ ] **Google Search Console:** Verify domain ownership, submit `sitemap.xml`, and request initial indexing for the homepage.
- [ ] **Optional Local Discovery Expansion:** Pair the website with a verified Google Business Profile (Google Maps listing) as a next step once the core catalog is populated to capture local "near me" searches.

---

## Phase 8: Launch & Post-Launch Maintenance

- [ ] **SSL & Security Check:** Confirm valid HTTPS certificate (auto-renew enabled), UFW firewall rules active, and rate limiting enabled on public forms and auth routes.
- [ ] **Scheduled Backups:** Run regular database (`mysqldump`) and product media backups—at minimum on a **monthly (every 1 month)** schedule—and verify backups are restorable.
- [ ] **Health Check Monitoring:** Keep a lightweight `/api/health` endpoint to quickly verify backend availability.
- [ ] **Post-Launch Review:** Check in with the client after launch to monitor physical-to-digital catalog onboarding progress, review Google Search Console indexing, and refine categories based on real buyer inquiries.
