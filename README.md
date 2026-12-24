# Shopping Wopping (شاپنگ ووپنگ) — Online Superstore & Marketplace

**Institution:** University of Chakwal — Department of Computer Science & IT  
**Programme:** BS IT (Evening), 3rd Semester  
**Course:** Software Engineering (Requirements Engineering / Full SRS Implementation)  
**Instructor / Supervisor:** Mr. Bilal Umar  
**Specification Document:** Version 2.0 (Final — November 2026)  
**Brand Identity:** **Shopping Wopping**  
**Theme:** Minimalist Sage, Off-White & Tomato Red, applied as a 60-30-10 palette (`#faf8f3` / `#5b6b4f` / `#d63f26`)  

### Group 5 Members & Roles
1. **Abdul Basit** (Enrolment ID: `UOC-ITEF2025-053`) — Team Lead
2. **Muhammad Hamza Shahid** (Enrolment ID: `UOC-ITEF2025-084`) — Project Manager
3. **M. Abdullah Janjua** (Enrolment ID: `UOC-ITEF2025-095`) — Business Analyst
4. **Muhammad Haseeb** (Enrolment ID: `UOC-ITEF2025-082`) — Developer 1
5. **Azlan Sajid** (Enrolment ID: `UOC-ITEF2025-066`) — Developer 2
6. **Musawar Fayyaz** (Enrolment ID: `UOC-ITEF2025-070`) — Quality Assurance

---

## 1. System Overview & Full SRS Compliance

**Shopping Wopping** delivers the complete, production-ready implementation of the **Online Marketplace / E-Commerce System** for the city of Chakwal, Punjab, Pakistan, adhering strictly to **Software Requirements Specification (SRS) Version 2.0 (November 2026)** across all three development phases:
- **Phase 1: Core COD Marketplace (`FR-1` to `FR-42`, `NFR-1` to `NFR-14`, `BR-1` to `BR-13`)**
- **Phase 2: Payments and Finance Engine (`FR-43` to `FR-55`, `NFR-15` to `NFR-16`, `BR-14` to `BR-21`, `BR-26` to `BR-29`)**
- **Phase 3: Growth and Experience (`FR-56` to `FR-78`, `NFR-17` to `NFR-26`, `BR-22` to `BR-25`, `UC-22` to `UC-24`, `UC-26`, `UC-28`, `UC-29`, `UC-31`, `UC-32`)**

### 🌟 Brand & User Experience Highlights (Shopping Wopping)
- **Authentic Real-Product Photography:** Products feature genuine, high-resolution photographs of real physical items on clean white and studio backgrounds (no cheap-looking AI pictures or doodles).
- **Top Sticky Search Bar with Live Suggestions:** Prominently positioned up front in the header with a magnifying glass button on the right edge. Real-time debounced AJAX autocomplete displays matching products with image thumbnails, categories, and direct links.
- **Clickable Product Cards:** Every product card in the catalog is clickable with a smooth hover elevation effect, taking customers directly to the product detail page with "Add to Cart" and "⚡ Buy Now (Instant Checkout)" options.
- **Multi-Source Image Upload for Sellers:** Sellers can upload JPG/PNG/WEBP photos directly or paste image URLs, with instant live image preview before saving.
- **Empty Catalog on a Fresh Install:** `npm run db:migrate` loads accounts, shops and the 10 categories only - **no products**. Sellers add their own products from the dashboard (single form or bulk CSV upload).
- **Clean Aesthetic:** Minimalist layout with the 60-30-10 rule: 60% off-white canvas, 30% sage containers/borders/headers, 10% tomato-red calls to action, with full bilingual English & Urdu RTL support.

---

## 2. Complete Phase-by-Phase Feature Breakdown

### Phase 1: Core COD Marketplace
- **Role-Based Access Control (RBAC):** Customer, Seller, and Platform Administrator.
- **Account & Credential Security (`FR-1`, `FR-28`, `FR-29`, `FR-39`, `FR-40`, `BR-6`, `BR-8`, `BR-11`):** Bcrypt hashing (`salt=10`), 30-minute idle session timeout, 15-minute account lockout after 5 consecutive failed logins, and secure one-time password reset tokens.
- **Vendor Onboarding & Shop Management (`FR-11`, `FR-12`, `FR-13`, `FR-17`, `BR-5`):** Shop application workflow with admin review/approval, product catalog management, and low-stock visual threshold badges.
- **Cart & Transactional Checkout (`FR-4`, `FR-5`, `FR-6`, `FR-42`, `NFR-7`, `BR-2`, `BR-3`, `BR-12`):** Persistent database cart, address selection, atomic stock validation inside MySQL transactions (`SELECT ... FOR UPDATE`), zero-overselling guarantee, and flat base delivery fee (Rs. 150).
- **Order Lifecycle & Fulfilment (`FR-7`, `FR-14`, `FR-15`, `FR-30`, `BR-1`, `BR-9`):** `Placed` → `Confirmed` → `Packed` → `In-Transit` → `Delivered`. Delivery is the seller's responsibility: the seller ships the parcel, marks it delivered (collecting cash for COD) or records a failed delivery. Cancellation and failed delivery restore stock.
- **Customer Returns & Admin Mediation (`FR-31`, `FR-32`, `BR-10`):** 3-day post-delivery return request window with photo proof and admin arbitration.

### Phase 2: Payments and Finance Engine
- **Omnichannel Payment Matrix (`FR-43`, `BR-21`, `BR-29`):** Admin toggle controls for 5 payment methods: Cash on Delivery (COD), Debit/Credit Card, Mobile Wallets (JazzCash / Easypaisa), Bank Transfer / Raast QR, and Customer Store Wallet.
- **High-Risk & COD Order Ceiling (`BR-21`):** Strict COD order limit (Rs. 25,000 max) and high-risk customer account flagging (requiring prepaid digital payment for users with $\ge 2$ rejected COD deliveries).
- **Secure Hosted Sandbox Checkout (`FR-44` to `FR-46`, `NFR-15`, `NFR-16`, `BR-14`, `BR-15`):**
  - **PCI DSS Zero-Data Principle (`BR-15`):** Card numbers, CVV, and MPINs are entered exclusively on the mock hosted gateway and are never logged or stored in the marketplace database.
  - **3-D Secure OTP Flow (`FR-45`):** 6-digit OTP verification simulation.
  - **HMAC-SHA256 Cryptographic Signatures (`NFR-15`):** Tamper-proof payload and webhook callback verification.
  - **Idempotency Keys (`NFR-16`):** Prevents duplicate charges from retries, browser refreshes, or delayed webhook callbacks.
  - **30-Minute Unpaid Order Auto-Expiry (`FR-47`, `BR-14`):** Background worker scans orders in `awaiting_payment` state; past 30 minutes, orders transition to `payment_expired` and reserved product quantities are automatically restored to inventory.
- **Customer Store Wallet (`FR-49`, `BR-20`):** In-app wallet ledger supporting top-ups, order checkout debit, instant refund credits, double-entry bookkeeping, and non-negative balance guarantee.
- **Refunds & Return Confirmations (`FR-48`, `BR-16`, `BR-27`):** Automatic refund processing; return refunds are unlocked only after physical receipt confirmation by the seller. Refund amounts never exceed original payment amount.
- **Platform Commission & Payout Statements (`FR-51`, `FR-52`, `BR-17`, `BR-18`, `BR-19`, `UC-25`):** Commission calculated strictly on merchandise total (excluding delivery fees). 3-day return hold window before payout eligibility. Net payout = Item Total $-$ Commission Deducted.
- **COD Settlement:** For COD orders the seller keeps the cash. When a payout statement is generated, cash already held is netted against the seller's earnings; if it exceeds them the statement shows the amount the seller owes the platform.
- **PDF Tax Invoices (`FR-54`):** Real-time server-side PDF invoice generation using `pdfkit` with Shopping Wopping branding, QR verification reference, and return disclaimers.

### Phase 3: Growth and Experience
- **Multi-Shop Cart & Sub-Order Splitting (`FR-58`, `BR-23`):** Single unified checkout allowing products from multiple local shops. Automatically splits into 1 Master Order and independent child Sub-Orders (`ORD-YYYYMMDD-XXXXX-S1`, `ORD-YYYYMMDD-XXXXX-S2`), each with individual shop tracking, status lifecycle, and vendor payout.
- **Delivery Zones & Delivery Options (`FR-58`, `BR-12`):** Chakwal zone selection (Satellite Town, Bhaun Chowk, Talagang Road, Dhudial Road, Saddar), delivery speed options (Standard, Express 45-min, Store Pickup), and scheduled delivery time slots (Morning, Afternoon, Evening, Anytime).
- **Coupons & Promo Codes Engine (`FR-56`, `BR-22`):** Percentage or fixed discounts, minimum spend thresholds, usage limits per user/total, maximum discount caps, platform-wide or shop-specific coupons, and guaranteed non-negative total guard.
- **Wishlist & Back-in-Stock Alerts (`FR-57`):** Customer wishlist bookmarking, 1-click add-to-cart, and email notification subscription for back-in-stock items.
- **Product Variants (`FR-59`):** Multiple variant options per product (e.g. Size: Small/Medium/Large, Color: Black/White, Weight: 500g/1kg) with individual SKUs, stock counts, and price adjustments. Interactive selection chips on product page.
- **Bulk CSV Product Upload & Export (`FR-60`, `FR-67`):** Seller CSV bulk product import with row-level error validation and reporting, sample CSV template download, and complete shop catalog CSV export.
- **Verified Buyer Reviews with Photo Proof (`FR-61`, `BR-24`):** Rating (1–5 stars) and review submission strictly restricted to verified buyers who received the delivered order (`BR-24`), supporting photo proof uploads.
- **Loyalty Points Engine (`FR-62`, `BR-22`):** Automatically accrues 1 loyalty point per Rs. 100 spent on delivered orders. Redeemable at checkout (1 pt = Rs. 1) with an automatic 20% order subtotal discount ceiling (`BR-22`).
- **In-App Buyer–Seller Chat & Dispute Threads (`FR-63`, `FR-64`):** Order-linked messaging between customers and shopkeepers. Admin dispute mediation portal for contested orders with evidence attachments.
- **Seller Sales & Inventory Analytics (`FR-66`):** Interactive analytics dashboard powered by **Chart.js**. Displays 7-day revenue trend line chart, inventory health doughnut chart, top-selling products, and low-stock replenishment tables.
- **Bilingual Localization — English & Urdu RTL (`FR-68`, `FR-69`, `FR-75`, `NFR-21`):** Seamless language switcher (`🌐 اردو / English`) persisting customer choice across sessions with full Right-to-Left (`dir="rtl"`, `rtl.css`) typography and layout support for Urdu.
- **Progressive Web App (PWA) (`FR-70`, `FR-71`, `FR-76`):** Complete `manifest.json` and service worker (`sw.js`) with cache-first static assets, offline catalog browsing, and mobile install banner.
- **Two-Factor Authentication (TOTP 2FA) & Google OAuth (`FR-72`, `FR-73`, `FR-77`):** RFC 6238 Time-based One-Time Password (TOTP) generator and validator using native Node.js `crypto` with QR setup and verification. Google Sign-In adapter with local development mock consent fallback.
- **GDPR Privacy, Data Export & Account Deletion (`FR-74`, `FR-78`, `BR-25`):** Customer profile privacy controls, complete personal data JSON export, and permanent account anonymization with active in-flight order safety guard (`BR-25`).

---

## 3. Technology Stack & Rs. 0 Cost Guarantee (`NFR-10`)

- **Backend:** Node.js (v20+ / v26) + Express.js layered architecture (Controllers, Services, Models, Adapters).
- **Database:** MariaDB 10.4+ / MySQL 8.0+ with InnoDB storage engine, ACID transactions, parameterized queries, and connection pooling (`mysql2/promise`).
- **PDF Generation:** Pure Node.js streaming `pdfkit` (zero external system dependencies).
- **Maps & Location Tracking:** **Leaflet.js** + **OpenStreetMap** tiles (100% free, no paid API keys required).
- **Data Visualizations:** **Chart.js** (open-source, responsive HTML5 canvas charts).
- **2FA & Cryptography:** Native Node.js `crypto` module (HMAC-SHA256, RFC 6238 TOTP).
- **Design & UI Palette:** Clean White and Olive Green (`#4e6328` / `#ffffff`) aesthetic with accessible contrast, soft pale accents, and full Urdu RTL compatibility (`NFR-2`, `NFR-3`, `NFR-21`).
- **Frontend & Templates:** Semantic HTML5, CSS3 with flexbox/grid, RTL stylesheet, EJS templating, and Vanilla JavaScript.
- **Total Development & Software License Cost:** **Rs. 0** (`NFR-10`).

---

## 4. Quick Start & Installation Guide

### Prerequisites
- Node.js (v18.0 or newer)
- MySQL 8.0+ or MariaDB 10.4+ (default local port `3307` or `3306`)

### Step 1: Install Dependencies
```powershell
npm.cmd install
```

### Step 2: Configure Environment
Copy `.env.example` to `.env`:
```powershell
Copy-Item .env.example .env
```
Default `.env` settings:
```ini
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=3307
DB_USER=root
DB_PASSWORD=
DB_NAME=uoc_marketplace
SESSION_SECRET=uoc_super_secure_session_key_2026
PAYMENT_GATEWAY_SECRET=chakwal_secure_gateway_hmac_secret_2026
```

### Step 3: Run Database Migrations & Seed Data
Executes `database/schema.sql`, applies `database/phase2_migration.sql`, executes `database/phase3_migration.sql`, and populates test shops, categories, products, delivery zones, coupons, test users, and settings:
```powershell
npm.cmd run db:migrate
```

### Step 3b: Catalog of 1,000 products (new)
- **Fresh database:** `npm run db:migrate` already loads the 1,000 products (they are appended to the end of `database/seed.sql`).
- **Existing database (keeps your users/orders):** run `npm run db:seed:products`. It only inserts/updates product ids 1001-2000 plus two extra shops, and is safe to run repeatedly.
- Layout: 100 products per category. Apparel & Footwear and Home & Hardware had no approved shop, so two approved shops were added (`sana.fashion@uocmarketplace.pk` and `rana.hardware@uocmarketplace.pk`, password `Password@123`). Shop 4 (Malik Cloth House) is still `pending` for the approval demo.
- Images follow the existing `/images/products/<name>.<ext>` convention and reuse the photos already in the project; Apparel and Hardware use new flat illustrations (`database/generate_apparel_hardware_svgs.js`). To use real photos, drop a file with the same name into `public/images/products/` and update the extension in `image_url`.
- The data is generated by `database/generate_1000_products.js` (deterministic, re-runnable).

### Step 4: Start the Marketplace Server
```powershell
npm.cmd start
```
The application will launch with active 30-minute auto-expiry worker at:
👉 **http://localhost:3000**

---

## 5. Pre-Configured Test Accounts (Evaluation Matrix)

All test accounts use the password: **`Password@123`**  
*(The login page at `/auth/login` features 1-click credential buttons for rapid grading)*

| Role | Name | Email Address | Purpose / Testing Features |
|---|---|---|---|
| **Admin** | Bilal Umar | `admin@uocmarketplace.pk` | Full dashboard, vendor approvals, payout settlements, COD reconciliation, payment method toggles, dispute arbitration, fraud detection flags |
| **Seller 1** | Haji Pehlwan | `pehlwan@uocmarketplace.pk` | Approved shop (*Chakwal Asli Rewri Pehlwan House*), 7-day sales analytics, bulk CSV upload/export, variant manager |
| **Seller 2** | Tariq Mehmood | `almadina@uocmarketplace.pk` | Approved shop (*Al-Madina Mobile & Accessories*), multi-shop order fulfillment |
| **Seller 3** | Kamran Malik | `kamran@uocmarketplace.pk` | Pending shop (*Malik Cloth House*) for testing vendor approval workflow (`FR-17`, `BR-5`) |
| **Customer 1** | Ali Ahmed | `customer1@uocmarketplace.pk` | Store wallet balance, multi-shop cart, coupons, loyalty points, live tracking, order chat, PDF invoices, GDPR export |
| **Customer 2** | Ayesha Bibi | `customer2@uocmarketplace.pk` | Product reviews with photo proof, wishlists, stock alerts |

---

## 6. Automated Verification Test Battery (`NFR-26`)

Execute the complete 10-suite automated test suite with a single command:
```powershell
npm.cmd test
```

### Test Suite Summary

| # | Test File | Key SRS Requirements Verified | Description |
|---|---|---|---|
| 1 | `tests/order-stock.test.js` | `NFR-7`, `BR-2`, `FR-30`, `BR-9` | High-concurrency atomic stock locking (`SELECT ... FOR UPDATE`), overselling prevention, and cancellation inventory restoration. |
| 3 | `tests/auth-security.test.js` | `FR-40`, `BR-11` | Account lockout security: blocks access for 15 minutes after 5 consecutive failed login attempts, rejecting even valid credentials during lockout. |
| 4 | `tests/payment-idempotency.test.js` | `NFR-15`, `NFR-16`, `FR-46` | HMAC-SHA256 signature verification, tampered payload rejection, and duplicate webhook callback replay protection. |
| 5 | `tests/payment-expiry.test.js` | `FR-47`, `BR-14` | 30-minute unpaid online order timeout, automatic transition to `payment_expired`, and atomic inventory restoration. |
| 6 | `tests/wallet-integrity.test.js` | `FR-49`, `BR-20` | Customer store wallet ledger, top-up, atomic checkout debit, instant refund credits, and strict non-negative balance guard. |
| 7 | `tests/commission-payout.test.js` | `BR-17`, `BR-18`, `BR-19`, `BR-26` | Platform commission on merchandise subtotal, 3-day return hold window, net payout math, and seller-held COD cash settlement. |
| 8 | `tests/coupon-loyalty.test.js` | `FR-56`, `FR-62`, `BR-19`, `BR-22` | Coupon minimum spend validation, percentage/fixed discounts, max discount capping, loyalty point accrual (1 pt/Rs. 100), and 20% checkout discount ceiling. |
| 9 | `tests/multishop-suborder.test.js` | `FR-58`, `BR-23` | Multi-shop cart checkout splitting into independent child sub-orders with distinct delivery fees, per-shop stock tracking, and cascading cancellation rollback. |
| 10 | `tests/privacy-security-pwa.test.js` | `FR-60`, `FR-77`, `FR-78`, `BR-25` | RFC 6238 TOTP 2FA secret generation and code verification, CSV bulk product import row-level error reporting, and active order deletion guard. |

---

## 7. Database Backup Utility (`NFR-12`)

Create an instant timestamped JSON snapshot of all 38 database tables:
```powershell
npm.cmd run db:backup
```
Backups are saved to `database/backups/backup-<timestamp>.json`.

---

## 8. Project Architecture & Directory Structure

```
├── config/
│   └── database.js               # MySQL connection pool & transactional query helper
├── database/
│   ├── schema.sql                # Phase 1 master schema (tables, foreign keys, triggers)
│   ├── phase2_migration.sql      # Phase 2 tables (payments, wallets, payouts, COD deposits)
│   ├── phase3_migration.sql      # Phase 3 tables (zones, coupons, variants, loyalty, chat, disputes)
│   ├── seed.sql                  # Initial Chakwal shops, products, users, delivery zones & settings
│   ├── migrate.js                # Migration runner script
│   └── backup.js                 # Database backup snapshot script
├── public/
│   ├── css/
│   │   ├── style.css             # Main responsive stylesheet
│   │   └── rtl.css               # Right-to-Left (Urdu) layout stylesheet
│   ├── js/                       # Client-side scripts
│   ├── manifest.json             # PWA web app manifest
│   └── sw.js                     # PWA offline service worker
├── src/
│   ├── adapters/
│   │   ├── notification/         # Notification adapters (Email, extensible to SMS/Push)
│   │   ├── payment/              # Payment gateway adapters (COD, Card, Wallet, Bank QR, Store Wallet)
│   │   └── pdf/                  # PDF invoice generator using pdfkit
│   ├── controllers/              # MVC route controllers for all 4 roles + payments + chat + API
│   ├── locales/                  # Bilingual translation dictionaries (en.json, ur.json)
│   ├── middleware/               # Auth, RBAC, i18n, upload (multer), and login security middleware
│   ├── models/                   # Active Record data models (38 tables encapsulated)
│   ├── routes/                   # Express routers (admin, seller, customer, payment, chat, auth, api)
│   └── services/                 # Business logic services (Orders, Dispatch, Reconcile, Loyalty, Coupons, 2FA)
├── tests/                        # 10 automated test suites
├── views/                        # EJS dynamic views categorized by role & feature
├── .env.example                  # Environment configuration template
├── package.json                  # Dependencies & npm scripts
└── server.js                     # Application entry point & background worker initializers
```

---

## 9. Academic Declaration & Acknowledgements

This project represents the cumulative work of **Group 5** for the **Software Engineering** course in the **BS IT (Evening)** programme at the **University of Chakwal**. All software requirements, architectural constraints, business rules, and security guidelines specified in the **Version 2.0 SRS** document have been implemented, tested, and validated.

*Special thanks to our course instructor and supervisor, **Mr. Bilal Umar**, for guidance and support throughout the design and development lifecycle.*
