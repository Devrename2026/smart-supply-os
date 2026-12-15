# SmartSupply OS — Multi-Tenant B2B Warehouse & Supply Chain SaaS

**🌐 Live Portal:** [https://smartsupplyos.com](https://smartsupplyos.com)

[![Production](https://shields.io)](https://smartsupplyos.com)
[![Release](https://shields.io)](https://github.com)
[![Security Headers](https://shields.io)](https://securityheaders.com)
[![Telegram Support](https://shields.io)](https://t.me)

Enterprise-grade, multi-tenant **Warehouse Management, Order Processing, Team Coordination & Demand Forecasting SaaS Platform** built with **Django 5**, **PostgreSQL 18 (Row-Level Security)**, **Redis**, **Celery**, **Django Channels (WebSockets)**, and **Vanilla JS / Vite**.

---

## What's New (`v1.3-stable`)

### 1. Team Chat & Shift Status (`💬 Team Chat`)
- **Role-Based Channels & 1-on-1 Direct Messages:** Built-in `#General`, `#Admin`, `#Warehouse`, `#Sales`, `#Support`, and `#Courier` channels plus private direct messaging across all 5 company roles.
- **Live Shift Presence & Working Hours:** Real-time `ON / OFF` shift toggle, customizable working hours (`09:00 - 17:00`), cache-busted profile avatars, and one-click task acknowledgment (`Accept`) with audit logging.

### 2. Smart Data Hub & Camera OCR (`🧠 Smart Data Hub`)
- **Unstructured Data Ingestion:** Upload irregular Excel (`.xlsx`), `.csv`, or pasted text price lists/inventories with automatic column mapping, date/price normalization, staging preview, and 1-click mounting into **Products**, **Warehouse**, or **Orders**.
- **Receipt & Document OCR Scanner:** Capture photos directly from mobile/desktop cameras to extract item lines and stock quantities automatically.

### 3. Enterprise 2-Step Onboarding & TOTP 2FA Security
- **2-Step Company Registration:** Guided onboarding collecting Company Name, Owner Full Name, Phone/WhatsApp, Email, and real-time password strength enforcement (`A-Z`, `a-z`, `0-9`, min 8 chars).
- **Google Authenticator / Authy 2FA (TOTP):** Local CSP-compliant QR code setup (`pyotp` + `qrcode`) available for **all 5 tenant roles** (via `Settings` or `Team Chat` profile bar) as well as **Django Admin (`/admin/`)** superusers.
- **Self-Service Access Recovery:** Multilingual recovery guide on the login screen (`@SmartSupplySupportBot` & `support@smartsupplyos.com`) plus instant admin password/2FA reset.

### 4. QR & Barcode Printing, Public Storefront & Profitability Analytics
- **Bulk A4 QR Sticker Printing & Live Scanner:** Generate print-ready A4 QR label sheets and scan barcodes/QR codes via mobile or desktop cameras (`html5-qrcode`) for instant `+1 In / -1 Out` stock updates and warehouse bin transfers.
- **Shareable Public Price List & Online Catalog (`/?catalog=<slug>`):** 1-click public storefront link in 4 languages (`EN`, `FA`, `RU`, `DE`) where buyers view live stock and submit orders without creating an account.
- **Profitability & Margin Analytics + 4-Language PDFs:** Real-time Revenue, COGS, Net Profit, and Margin (%) reporting alongside localized PDF invoices (with Code128 barcodes), product sheets, warehouse tasks, and category reports.

---

## Key Architecture & Features

### 1. Strict Multi-Tenancy & Data Isolation (Defense-in-Depth)
- **PostgreSQL 18 Row-Level Security (RLS):** Every tenant (Company) operates inside an isolated data boundary enforced at the database engine level across RLS-protected tables.
- **Strict ORM & Superuser Scoping:** `TenantQuerySetMixin` and explicit `tenant=...` filters isolate all API views, dashboard KPIs, reports, and platform superuser workspaces from cross-tenant access.
- **Isolated Real-Time WebSockets & Celery Workers:** Live bell notifications, restock alerts, and shipping tasks broadcast strictly to per-tenant channels (`tenant_{id}_admins` and `user_{id}`).

### 2. Role-Based Access Control (5 Built-In Roles)
Tenant administrators manage their team (`Settings -> Team & Roles`) within their subscription plan limits (`max_users`), with strict frontend and API enforcement:
- **`admin` (Administrator):** Full access to all 15 modules (`Dashboard`, `Team Chat`, `Tasks`, `Orders`, `Products`, `Suppliers`, `Scan`, `Warehouse`, `Operations`, `Categories`, `Sales Report`, `Forecast`, `Alerts`, `Smart Data Hub`, `Settings`, `Payment`).
- **`warehouse` (Warehouse Staff):** `Dashboard`, `Team Chat`, `Tasks`, `Products`, `Suppliers`, `Scan`, `Warehouse`, `Operations`, `Categories`, `Alerts`.
- **`sales` (Sales Representative):** `Dashboard`, `Team Chat`, `Tasks`, `Orders`, `Products`, `Categories`, `Sales Report`, `Forecast`, `Alerts`.
- **`support` (Support Staff):** `Dashboard`, `Team Chat`, `Tasks`, `Orders`, `Products`, `Alerts`.
- **`courier` (Courier):** `Dashboard`, `Team Chat`, `Tasks`, `Orders`, `Alerts`.

### 3. Production Infrastructure, Security (Grade "A") & Live Health
- **Nginx Security Hardening (Grade A):** Enforced `Strict-Transport-Security` (HSTS), `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, strict `Content-Security-Policy` (`img-src 'self' data: blob:`), scoped `Permissions-Policy` (`camera=(self)`), and `404` dotfile blocking.
- **Perimeter & Host Hardening:** `ufw` firewall (ports `22`, `80`, `443` only), `fail2ban` SSH intrusion prevention, internal Docker DB/Redis ports bound strictly to `127.0.0.1`, HTTPS via Let's Encrypt, and DRF API rate limiting (`login: 5/min`).
- **Public Live Health & Security Proof (`GET /api/health/`):** Real-time endpoint verifying PostgreSQL 18 connectivity, active RLS-protected tables, last nightly backup timestamp, and Backblaze B2 cloud replication—accessible via the `🟢 System Status` modal in 4 languages (`EN`, `FA`, `RU`, `DE`).
- **One-Command Server Audit (`/usr/local/bin/check`):** Instant CLI health check verifying Docker containers, `DEBUG=False`, `.env` permissions (`600`), UFW, Fail2Ban, SSL expiry, disk usage, and `manage.py check --deploy`.
- **3-2-1 Automated Offsite Backups:** Daily `03:00` automated snapshots of PostgreSQL 18, `.env` secrets, SSL certificates, and `media/` synced off-server to Backblaze B2 via `rclone` with Healthchecks.io monitoring.

### 4. SaaS Billing, Data Ownership (ZIP / CSV), Audit Log & Multilingual UI
- **7-Day Free Trial & Flexible Plans:** New tenants start with a 7-day free trial (`Basic — $25/mo`, `Pro — $65/mo`, `Enterprise — $140/mo`) and automatic read-only enforcement (`402 Payment Required`) upon expiration.
- **Crypto QR (NOWPayments), USDT & WebMoney (WMZ) Checkout:** Multi-currency crypto checkout via NOWPayments IPN webhook, direct USDT (`TRC-20` / `BEP-20`) verifier, WebMoney Merchant callback, and automated Telegram payment alerts.
- **1-Click Full Data Ownership (`GET /api/reports/export-all/`):** Any tenant admin can download their entire isolated database (`products.csv`, `categories.csv`, `suppliers.csv`, `orders.csv`) as a single UTF-8 BOM ZIP archive ready for Excel and Google Sheets.
- **Enterprise Audit Log & `X-API-Key` Integrations:** Full employee activity log (`Settings -> Audit Log`) and self-service API key management (`Settings -> API Keys`) for external ERP/1C integrations.
- **24/7 Multilingual Telegram Support (`@SmartSupplySupportBot`):** Dedicated webhook-driven support bot responding in **English, فارسی, Русский, and Deutsch**.
- **Responsive Mobile & Desktop UI (LTR & RTL):** Adaptive navigation drawer (`< 768px`) supporting **English, فارسی (RTL), Русский, and Deutsch**.

---

## Tech Stack

- **Backend:** Python 3.11, Django 5, Django REST Framework, SimpleJWT, `pyotp`, `qrcode`, Pillow, Daphne (ASGI), Django Channels, Celery + Celery Beat, ReportLab / Code128 PDF.
- **Database & Broker:** PostgreSQL 18 (with RLS policies), Redis 7.
- **Frontend:** Vite, Vanilla JavaScript (ES Modules), Tailwind CSS, `html5-qrcode`, Multi-language i18n (`English`, `فارسی`, `Deutsch`, `Русский`).
- **Infrastructure:** Docker & Docker Compose, Nginx reverse proxy (Security Headers Grade A), Let's Encrypt SSL, `rclone` + Backblaze B2.

---

## Quick Local / Server Setup

1. **Clone & configure environment:**
   ```bash
   git clone https://github.com
   cd smart-supply
   cp backend/.env.example backend/.env
   ```

2. **Start stack & apply database migrations:**
   ```bash
   docker compose --env-file backend/.env up -d --build
   docker compose --env-file backend/.env exec app python manage.py migrate
   ```

3. **Run instant production security & health check:**
   ```bash
   check
   ```

See `USER_GUIDE.md` for the end-user onboarding manual and `PROJECT_HANDOVER.md` for full production architecture and deployment procedures.
