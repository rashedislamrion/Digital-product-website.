# AI-Ready Project Analysis: Digital Storefront & Software Licensing Platform

> **Purpose:** This document is a self-contained technical brief designed so any AI coding assistant can immediately understand the codebase architecture, conventions, domain boundaries, data models, routes, security controls, and local runtime setup without scanning the entire repository.

---

## 1. High-Level Overview

- **Project Name:** Digital Storefront (`APP_NAME="Digital Storefront"`)
- **Domain:** Digital product marketplace & software licensing platform supporting local Bangladesh payments (**SSLCOMMERZ** / BDT) and international Merchant-of-Record payments (**Paddle** / USD).
- **Tech Stack:**
  - **Backend:** PHP `^8.3`, **Laravel `^13.17`**
  - **Admin Panel:** **Filament `^5.0`** (`/admin`)
  - **RBAC:** `spatie/laravel-permission` `^8.0`
  - **Auth Scaffolding:** `laravel/breeze` `^2.4` + custom passwordless Magic Link (`MagicLinkController`)
  - **Payments:** `laravel/cashier-paddle` `^2.8` + custom `SslcommerzService`
  - **Search:** `laravel/scout` `^11.0` (`database` driver)
  - **PDF & Media:** `barryvdh/laravel-dompdf` `^3.1` (invoices), `setasign/fpdf` `^1.9` + `setasign/fpdi` `^2.6` (PDF watermarking), `intervention/image-laravel` `^4.0`, `league/flysystem-aws-s3-v3` `^3.0`
  - **Frontend:** Blade templates, **Tailwind CSS `^3.1.0`**, **Alpine.js `^3.4.2`**, **Vite `^8.0.0`**
  - **Testing:** **Pest `^5.2`** (`pestphp/pest-plugin-laravel` `^5.0`), configured to run against in-memory SQLite (`phpunit.xml`)

---

## 2. Architecture & Directory Map

The application follows a **modular Domain-Driven Design (DDD)-inspired structure** inside `app/Domain/` alongside standard Laravel MVC and Filament resources:

```text
app/
├── Console/Commands/
│   └── RevokeOrderAccessCommand.php
├── Domain/
│   ├── Catalog/Services/CatalogService.php
│   ├── Commerce/
│   │   ├── Actions/GrantOrderEntitlements.php
│   │   └── Services/{CartService, CommerceService, RevokeOrderAccess, SslcommerzService}.php
│   ├── Delivery/Services/{DeliveryService, PdfWatermarker}.php
│   └── Licensing/Services/LicenseService.php
├── Enums/ (LicenseStatus, OrderStatus, ProductType, ProductVersionStatus, ProductVisibility, ReviewStatus, SupportTicketStatus, WebhookEventStatus)
├── Filament/
│   ├── Pages/StoreSettings.php
│   ├── Resources/ (Affiliates, AuditLogs, Categories, Coupons, Customers, DownloadGrants, Invoices, LicenseActivations, Licenses, Orders, ProductVersions, Products, Reviews, SupportTickets, Users, WebhookEvents)
│   └── Widgets/ (6 dashboard widgets)
├── Http/
│   ├── Controllers/
│   │   ├── Api/LicenseApiController.php
│   │   ├── Auth/ (Breeze + MagicLinkController)
│   │   ├── Payment/{PaddleWebhookController, SslcommerzCallbackController}.php
│   │   ├── Storefront/{CartController, CheckoutController, DownloadController, HomeController, OrderConfirmationController, ProductCatalogController}.php
│   │   ├── CustomerOrderAccessController.php
│   │   ├── ProfileController.php
│   │   └── ReviewController.php
│   ├── Middleware/SecurityHeadersMiddleware.php
│   └── Requests/ (CheckoutRequest, MagicLinkRequest, ProfileUpdateRequest, StoreReviewRequest, StoreSupportTicketRequest, Auth/LoginRequest)
├── Jobs/ (FulfillOrderJob, ScanProductFileJob, WatermarkPdfProductJob)
├── Mail/OrderConfirmationMail.php
├── Models/ (22 Eloquent models)
├── Notifications/MagicLoginLinkNotification.php
├── Policies/ (AuditLogPolicy, CategoryPolicy, LicensePolicy, OrderPolicy, ProductPolicy, ProductVersionPolicy, ReviewPolicy)
└── Providers/{AppServiceProvider, Filament/AdminPanelProvider}.php
```

---

## 3. Core Bounded Contexts & Business Logic

### A. Catalog (`app/Domain/Catalog`)
- **Models:** `Category`, `Product`, `ProductVersion`, `ProductFile`, `ProductMedia`, `Price`
- **Features:** Multi-tier pricing (`Price` with seat limits), versioned releases (`Published`, `Quarantined`), file scanning (`ScanProductFileJob`), and Scout search indexing.

### B. Commerce & Payments (`app/Domain/Commerce`)
- **Models:** `Order`, `OrderItem`, `Customer`, `Coupon`, `Affiliate`, `WebhookEvent`
- **Cart & Checkout:** Session/service-backed cart (`CartService`), coupon validation, single-page checkout (`CheckoutController`) with rate limiting (`throttle:checkout`, 10 req/min).
- **Payment Gateways:**
  - **SSLCOMMERZ:** `SslcommerzService` + `SslcommerzCallbackController` (`/payment/sslcommerz/{success,fail,cancel,ipn}`).
  - **Paddle:** `PaddleWebhookController` (`/payment/paddle/webhook`).
  - Both webhook/callback prefixes are CSRF-exempt in `bootstrap/app.php`.
- **Fulfillment & Revocation:** `GrantOrderEntitlements` / `FulfillOrderJob` provisions `License` and `DownloadGrant` records; `RevokeOrderAccess` & `RevokeOrderAccessCommand` revoke access on refunds/chargebacks.

### C. Software Licensing (`app/Domain/Licensing`)
- **Service:** `LicenseService`
- **Key Format:** `PROD-XXXX-XXXX-XXXX-XXXX` (cryptographically generated via `random_bytes`).
- **Security Design:** Raw keys are **never persisted in plaintext**. Only `license_key_hash` (SHA-256) and `license_key_masked` (`PROD-XXXX-XXXX-XXXX-88E0`) are stored in `licenses`.
- **Seat Enforcement:** Tracks `max_activations` vs `current_activations_count` via `LicenseActivation` (`instance_fingerprint`, `hostname`, `ip_address`, `is_active`).
- **REST API (`routes/api.php`):**
  - `POST /api/v1/licenses/activate`
  - `POST /api/v1/licenses/validate`
  - `POST /api/v1/licenses/deactivate`
  - Protected by `throttle:licenses` (60 req/min per IP).

### D. Secure Digital Delivery (`app/Domain/Delivery`)
- **Models:** `DownloadGrant`, `DownloadEvent`
- **Signed URLs:** Uses `s3_secure` disk. In local/test environments (`config('filesystems.disks.s3_secure.driver') === 'local'`), `AppServiceProvider` registers a temporary signed route (`files.secure_serve`) so downloads work without S3.
- **PDF Watermarking:** `WatermarkPdfProductJob` + `PdfWatermarker` (FPDF/FPDI) stamps buyer details onto PDFs.

---

## 4. Routing Summary

| Area | Key Routes | Controller / Handler |
| :--- | :--- | :--- |
| **Storefront** | `/`, `/search`, `/products`, `/products/{slug}`, `/categories/{slug}` | `HomeController`, `ProductCatalogController` |
| **Cart & Checkout** | `/cart/{add,remove,coupon,data}`, `/checkout`, `/orders/{order_number}/confirmation` | `CartController`, `CheckoutController`, `OrderConfirmationController` |
| **Downloads** | `/library/download/{download_grant}`, `/files/secure-serve/{path}` | `DownloadController`, signed closure |
| **Customer Portal** | `/library`, `/customer/library`, `/customer/orders`, `/customer/orders/{order}/invoice`, `/customer/deactivate/{activation}`, `/customer/support-tickets`, `/customer/set-password` | `CustomerOrderAccessController` |
| **Payments** | `/payment/sslcommerz/{success,fail,cancel,ipn}`, `/payment/paddle/webhook` | `SslcommerzCallbackController`, `PaddleWebhookController` |
| **License API** | `/api/v1/licenses/{activate,validate,deactivate}` | `LicenseApiController` |
| **Admin Panel** | `/admin` | Filament (`AdminPanelProvider`) |

---

## 5. Security, Middleware & RBAC

- **Security Headers (`SecurityHeadersMiddleware`):** Applied to all `web` routes; sets `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy`, `Permissions-Policy`, and a Content Security Policy (CSP).
- **Rate Limiters (`AppServiceProvider`):**
  - `licenses`: 60/min per IP
  - `checkout`: 10/min per IP
  - `login`: 5/min per IP
- **Roles & Permissions (`RolePermissionSeeder`):**
  - `Super Admin` (also `super_admin`, bypassed via `Gate::before`)
  - `Finance Manager` (`orders.view_financials`, `orders.issue_refund`)
  - `Catalog Editor` (`catalog.create_update`, `catalog.publish_version`)
  - `Support Agent` (`licenses.view_keys`, `licenses.reset_revoke`, `downloads.reset_limit`, `support.manage_tickets`)
  - `Review Moderator` (`reviews.moderate_publish`)
- **Seeded Demo Accounts (password: `password`):**
  - `admin@example.com`, `finance@example.com`, `catalog@example.com`, `support@example.com`, `reviewer@example.com`

---

## 6. Database Schema (26 Migrations)

Migrations in `database/migrations/` cover:
- Laravel core: `users`, `cache`, `jobs`
- Spatie RBAC: `permission_tables`
- Catalog: `categories`, `products`, `product_versions`, `product_files`, `product_media`, `prices`
- Commerce: `customers`, `orders` (+ coupon columns), `order_items`, `coupons`, `affiliates`, `webhook_events`
- Delivery & Licensing: `download_grants`, `download_events`, `licenses`, `license_activations`
- Support & Governance: `reviews`, `support_tickets`, `support_ticket_replies`, `audit_logs`, `settings`

---

## 7. Local Development & Runtime Notes

- **Assets:** Vite 8 + Tailwind CSS 3 + Alpine.js 3 (`npm install && npm run build`).
- **Database:** Configured for MySQL in `.env.example`, and all migrations/seeders are also compatible with SQLite (`phpunit.xml` uses `:memory:` SQLite).
- **Commands:**
  - `php artisan migrate:fresh --seed` — Reset DB and seed roles, permissions, categories, products, prices, versions, and staff users.
  - `php artisan serve` — Start local server.
  - `php artisan test` — Run Pest test suite.
