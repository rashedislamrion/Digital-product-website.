# Digital Storefront & Software Licensing Platform

A production-ready digital product marketplace and software licensing platform built with **Laravel 13**, **Filament 5**, **Tailwind CSS**, and **Alpine.js**.

Designed for developers, creators, and software vendors selling digital tools, themes, plugins, SaaS starter kits, and technical ebooks with dual payment support for local Bangladesh payments (**SSLCOMMERZ / BDT**) and international Merchant-of-Record payments (**Paddle / USD**).

---

## Tech Stack

- **Backend:** PHP 8.3+, Laravel 13 (`laravel/framework` ^13.17)
- **Admin Panel:** Filament 5 (`/admin`)
- **Authorization & RBAC:** Spatie Laravel Permission (`spatie/laravel-permission` ^8.0)
- **Authentication:** Laravel Breeze + Passwordless Magic Link (`MagicLinkController`)
- **Payments:** Laravel Cashier Paddle (`laravel/cashier-paddle` ^2.8) + Custom SSLCOMMERZ Gateway (`SslcommerzService`)
- **Search:** Laravel Scout (`laravel/scout` ^11.0, `database` driver)
- **PDF & Media:** Barryvdh DomPDF (branded invoices), Setasign FPDF + FPDI (buyer PDF watermarking), Intervention Image, Flysystem AWS S3 v3
- **Frontend:** Blade, Tailwind CSS 3, Alpine.js 3, Vite 8
- **Testing:** Pest 5 (`pestphp/pest` ^5.2)

---

## Domain-Driven Architecture (`app/Domain/`)

The core business logic is organized into four bounded contexts under `app/Domain/`:

1. **Catalog (`app/Domain/Catalog/`):**
   Manages categories, products, multi-tier seat-based pricing (`Price`), versioned releases (`ProductVersion`), product media, quarantined file scanning (`ScanProductFileJob`), and Scout search indexing.
2. **Commerce (`app/Domain/Commerce/`):**
   Handles shopping carts (`CartService`), coupons, orders (`Order`, `OrderItem`), affiliates, webhook audit logs (`WebhookEvent`), payment gateway integrations (`SslcommerzService`, `PaddleWebhookController`), entitlement fulfillment (`GrantOrderEntitlements`, `FulfillOrderJob`), and refund/revocation workflows (`RevokeOrderAccess`).
3. **Delivery (`app/Domain/Delivery/`):**
   Manages private `s3_secure` storage, temporary signed download URLs (`files.secure_serve` in local/dev), download attempt quotas (`DownloadGrant`, `DownloadEvent`), and automated buyer PDF watermarking (`PdfWatermarker`, `WatermarkPdfProductJob`).
4. **Licensing (`app/Domain/Licensing/`):**
   Cryptographic key generation (`PROD-XXXX-XXXX-XXXX-XXXX` via `random_bytes`), seat-limit enforcement (`LicenseActivation`), and lifecycle state management (`Issued`, `Active`, `Suspended`, `Revoked`, `Expired`).

### Security Highlights

- **Zero Plaintext Key Storage:** Only SHA-256 hashes (`license_key_hash`) and masked keys (`PROD-XXXX-XXXX-XXXX-88E0`) are persisted in the database.
- **Signed Secure Delivery:** Time-limited signed URLs with atomic download quota enforcement.
- **PDF Buyer Watermarking:** Background job stamps buyer email, order number, and timestamp onto PDF downloads.
- **Security Headers Middleware:** `SecurityHeadersMiddleware` sets `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy`, and a Content Security Policy (CSP).
- **Rate Limiters:** `licenses` (60 req/min), `checkout` (10 req/min), and `login` (5 req/min) per IP.

---

## REST API & Routes Overview

| Area | Key Endpoints | Handler |
| :--- | :--- | :--- |
| **Storefront** | `/`, `/search`, `/products`, `/products/{slug}`, `/categories/{slug}` | `HomeController`, `ProductCatalogController` |
| **Cart & Checkout** | `/cart/{add,remove,coupon,data}`, `/checkout`, `/orders/{order_number}/confirmation` | `CartController`, `CheckoutController`, `OrderConfirmationController` |
| **Customer Portal** | `/library`, `/customer/library`, `/customer/orders`, `/customer/orders/{order}/invoice`, `/customer/deactivate/{activation}`, `/customer/support-tickets`, `/customer/set-password` | `CustomerOrderAccessController` |
| **Secure Downloads** | `/library/download/{download_grant}`, `/files/secure-serve/{path}` | `DownloadController`, signed route |
| **Payment Webhooks** | `/payment/sslcommerz/{success,fail,cancel,ipn}`, `/payment/paddle/webhook` | `SslcommerzCallbackController`, `PaddleWebhookController` |
| **License REST API** | `POST /api/v1/licenses/activate`, `POST /api/v1/licenses/validate`, `POST /api/v1/licenses/deactivate` | `LicenseApiController` (`throttle:licenses`) |
| **Admin Panel** | `/admin` | Filament 5 (`AdminPanelProvider`) |

---

## Local Setup & Installation Guide

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/rashedislamrion/Digital-product-website..git
cd Digital-product-website
composer install
npm install && npm run build
```

### 2. Environment Configuration
```bash
cp .env.example .env
php artisan key:generate
```
Update `.env` with your local database credentials (MySQL 8+ or SQLite for quick local runs), mail settings, S3 keys, and sandbox credentials for SSLCOMMERZ / Paddle.

### 3. Migrate & Seed Database
```bash
php artisan migrate:fresh --seed
```

### 4. Run Local Server & Tests
```bash
php artisan serve
```
Visit `http://127.0.0.1:8000` (Storefront) or `http://127.0.0.1:8000/admin` (Filament Admin).

Run the Pest test suite:
```bash
php artisan test
```

---

## Seeded Demo Staff Accounts

All seeded staff accounts use the password: **`password`**

| Role | Email | Access Scope |
| :--- | :--- | :--- |
| **Super Admin** | `admin@example.com` | Full Filament Admin Panel (`/admin`) |
| **Finance Manager** | `finance@example.com` | Orders, Financials & Refunds |
| **Catalog Editor** | `catalog@example.com` | Products & Version Publishing |
| **Support Agent** | `support@example.com` | Licenses, Download Quotas & Support Tickets |
| **Review Moderator** | `reviewer@example.com` | Customer Review Moderation |

---

## License

This project is open-sourced under the [MIT License](LICENSE).
