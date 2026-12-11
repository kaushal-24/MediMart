<div align="center">
  <img src="assets/banner.png" alt="MediMart Feature Banner" width="880" />
  <h1>MediMart</h1>
  A full-stack healthcare marketplace &amp; clinical care platform for medicines, medical equipment,<br>lab diagnostics, doctor consultations, and 14-role operations built with Django 6 &amp; MySQL 8.
  <br>
  <br>
  <a href="https://github.com/kaushal-24/MediMart"><img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.14"></a>
  <a href="https://github.com/kaushal-24/MediMart"><img src="https://img.shields.io/badge/Django-6.1.1-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django 6.1.1"></a>
  <a href="https://github.com/kaushal-24/MediMart"><img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL 8.0"></a>
  <a href="https://github.com/kaushal-24/MediMart"><img src="https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5.3.8"></a>
  <a href="https://github.com/kaushal-24/MediMart"><img src="https://img.shields.io/badge/Razorpay-2.0.1-0C2451?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay 2.0.1"></a>
  <br>
  <br>
  <a href="https://github.com/kaushal-24/MediMart/stargazers"><img src="https://img.shields.io/github/stars/kaushal-24/MediMart?style=flat-square" alt="GitHub Stars"></a>
  <a href="https://github.com/kaushal-24/MediMart/commits"><img src="https://img.shields.io/github/last-commit/kaushal-24/MediMart?style=flat-square" alt="Last Commit"></a>
  <a href="https://github.com/kaushal-24/MediMart/issues"><img src="https://img.shields.io/github/issues/kaushal-24/MediMart?style=flat-square" alt="GitHub Issues"></a>
  <img src="https://img.shields.io/badge/RBAC-14%20Roles-00a859?style=flat-square" alt="14 RBAC Roles">
  <img src="https://img.shields.io/badge/Test%20Suites-14%20Modules-0b5ed7?style=flat-square" alt="14 Test Modules">
  <img src="https://img.shields.io/badge/Redis-Not%20Required-667085?style=flat-square" alt="Zero Redis Dependency">

  <h4>Quick Navigation</h4>
  <a href="#features-%EF%B8%8F"><img src="https://img.shields.io/badge/Features-00a859?style=for-the-badge" alt="Features"></a>
  <a href="#screenshots"><img src="https://img.shields.io/badge/Screenshots-132b26?style=for-the-badge" alt="Screenshots"></a>
  <a href="#role-workspaces--capabilities"><img src="https://img.shields.io/badge/Role%20Workspaces-0b5ed7?style=for-the-badge" alt="Role Workspaces"></a>
  <a href="#quick-start--local-setup"><img src="https://img.shields.io/badge/Local%20Setup-e31837?style=for-the-badge" alt="Local Setup"></a>
  <a href="#showcase--architecture"><img src="https://img.shields.io/badge/Architecture-1f2933?style=for-the-badge" alt="Architecture"></a>
  <br>
  <br>
  <sub>Server-rendered Django 6.1 application with progressive AJAX, atomic MySQL inventory locking, private clinical media gates, and role-scoped Operations Center.</sub>
</div>

<br>

> **[MEDIMART_SYSTEM_GUIDE.md](MEDIMART_SYSTEM_GUIDE.md)** — full architecture reference, 14-role capability matrix, clinical review gates, and operational runbooks. Also see **[DEMO_CREDENTIALS.md](DEMO_CREDENTIALS.md)**, **[DEPLOYMENT.md](DEPLOYMENT.md)**, and **[OPERATIONS_RUNBOOK.md](OPERATIONS_RUNBOOK.md)**.

## Features ✨️

- **Full-Spectrum Healthcare Catalog:** Browse medicines, surgical instruments, diagnostic devices, orthopedic supports, supplements, personal care, and first-aid products across **41 categories** and **1,011+ seeded products** with variants, clinical profiles, and drug interactions
- **Multi-Seller Marketplace & Price Comparison:** Compare offers from approved **Vendors**, **Manufacturers**, and **Pharmacies** on every product page with lowest-seller matching, delivery promises, and stock visibility
- **Clinical Prescription Gate:** Upload private prescriptions (`PDF`/images) with scan metadata, pharmacist clinical review, partial approvals, clarification requests, product-to-item mapping, fulfilment limits, and batch dispensing traceability
- **Regulatory & Cold-Chain Safety:** Enforce OTC, Prescription, Controlled, Schedule H/H1/NDPS, and state-restricted rules, auto-block Schedule X/prohibited items, track batch expiry/minimum shelf life, and quarantine temperature-excursion or recalled batches
- **Guarded MediMart AI Assistant & AI Search (NEW):** Conversational support drawer and natural-language catalogue planner powered by Groq (`openai/gpt-oss-120b`), with strict PII/credential redaction, signed-in order lookup, and deterministic local fallback `(*)`
- **Diagnostic Lab Partners & Home Collection:** Search **103+ lab tests & health packages**, lock capacity-controlled collection slots inside database transactions, assign phlebotomists with collection OTP/accession barcodes, and download protected lab reports
- **Verified Doctors & Family Care Hub:** Browse verified doctor profiles, book clinic or chat consultations, manage family dependents, store private health records, and schedule medication reminders
- **Cart, Coupons & Razorpay Checkout:** Server-authoritative cart/coupon validation, atomic batch stock reservation, Razorpay Standard Checkout with HMAC signature verification, idempotent webhooks (`PaymentEvent`), and automated **ReportLab PDF** tax invoices
- **Last-Mile Delivery & Returns:** Assign delivery staff from the Operations Center, verify customer delivery OTP and private proof-of-delivery photos, handle 7-day post-delivery returns, inspection quarantine, and queued refunds
- **14-Role Custom Operations Center:** Purpose-built staff portal at `/admin-dashboard/` covering users, catalog, compliance, licences, warehouses, batches, prescriptions, labs, doctors, finance reports, coupons, blog, support tickets, and audit logs
- **WhatsApp-First OTP & Notifications (NEW):** Customer/professional registration OTP, password recovery, and retried notification deliveries powered by self-hosted **OpenWA** (port `2785`) alongside persistent in-app notification toasts `(**)`
- **Geolocation & Nearby Pharmacies:** Consent-based browser coordinates reverse-geocoded via **Google Maps Platform** (Geocoding + Places API New), nearby pharmacy discovery, and no-key manual pincode fallback
- **TOTP Two-Factor Authentication & Encryption:** Google/Microsoft Authenticator enrollment via inline SVG QR codes (`PyOTP` + `qrcode`) and **Fernet-encrypted** seller bank details and MFA secrets
- **Site-Wide Light & Dark Themes:** Instant light/dark mode toggle (`localStorage` + system preference) and responsive mobile layout with a dedicated mobile bottom navigation bar
- **Zero Redis Required:** Runs cleanly on **MySQL 8.0** + Django local-memory cache with optional Task Scheduler / `ops/*.ps1` automation scripts

> `(*)` The AI assistant uses `CHATBOT_API_URL` (`https://api.groq.com/openai/v1` with `openai/gpt-oss-120b` by default) purely as a search/support layer — it never diagnoses, prescribes, or accesses raw database credentials.  
> `(**)` In-app notifications work out of the box without external services; live WhatsApp OTP/message delivery requires pairing the included OpenWA runtime (`OPENWA/OpenWA`).

> **Note**  
> MediMart is a complete local/staging healthcare marketplace implementation. Razorpay runs in **test mode** (`RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET`), licence verification is intentionally a **manual compliance officer review workflow**, and legal, pharmacy, DPDP, telemedicine, and tax sign-off remain mandatory gates before commercial launch. See [ONE_MG_GAP_ANALYSIS.md](ONE_MG_GAP_ANALYSIS.md) and [PRODUCTION_ROADMAP.md](PRODUCTION_ROADMAP.md).

## Screenshots

### Storefront, Dark Theme & AI Assistant
<p align="center">
  <img src="assets/screenshots/01_home_light.png" width="420" alt="MediMart Home Light Theme" />
  <img src="assets/screenshots/02_home_dark.png" width="420" alt="MediMart Home Dark Theme" />
</p>
<p align="center">
  <img src="assets/screenshots/03_catalog.png" width="420" alt="Medicine & Equipment Catalog" />
  <img src="assets/screenshots/04_product_detail.png" width="420" alt="Product Detail & Multi-Seller Offers" />
</p>
<p align="center">
  <img src="assets/screenshots/05_ai_assistant.png" width="845" alt="MediMart Guarded AI Assistant" />
</p>

### Customer Care, Prescriptions, Diagnostics & Doctors
<p align="center">
  <img src="assets/screenshots/06_customer_dashboard.png" width="420" alt="Customer Account Dashboard" />
  <img src="assets/screenshots/09_prescriptions.png" width="420" alt="Prescription Upload & Review Status" />
</p>
<p align="center">
  <img src="assets/screenshots/07_diagnostic_labs.png" width="420" alt="Diagnostic Lab Tests & Home Collection" />
  <img src="assets/screenshots/08_verified_doctors.png" width="420" alt="Verified Doctors Directory" />
</p>
<p align="center">
  <img src="assets/screenshots/10_healthcare_hub.png" width="845" alt="Personal Health Workspace" />
</p>

### Role Workspaces & Operations Center
<p align="center">
  <img src="assets/screenshots/11_vendor_dashboard.png" width="420" alt="Seller / Vendor / Manufacturer Workspace" />
  <img src="assets/screenshots/13_delivery_dashboard.png" width="420" alt="Last-Mile Delivery Dashboard" />
</p>
<p align="center">
  <img src="assets/screenshots/12_operations_center.png" width="845" alt="MediMart Operations Center" />
</p>

### Mobile Responsive UI
<p align="center">
  <img src="assets/screenshots/14_mobile_home.png" width="240" alt="Mobile Home Storefront" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/screenshots/15_mobile_catalog.png" width="240" alt="Mobile Product Catalog" />
</p>

## Role Workspaces & Capabilities

MediMart enforces role-based access control (`accounts/permissions.py`) at both URL boundaries (`role_required()`) and business actions (`has_capability()`), with audited per-user `UserCapabilityOverride` support.

| Role(s) | Workspace URL | Core Capabilities | Approval / Gate |
|---|---|---|---|
| **Customer** | `/dashboard/`, `/healthcare/` | Shop, upload prescriptions, book labs & doctors, manage dependents & reminders, track orders, returns & tickets | WhatsApp OTP signup; optional TOTP 2FA |
| **Vendor / Manufacturer / Pharmacy** | `/vendor-dashboard/` | Register business, upload regulatory licences, submit catalogue products/offers, manage stock & fulfilment | Compliance licence verification + catalog approval |
| **Pharmacist** | `/admin-dashboard/` | Clinical prescription review, partial approval, clarification notes, medicine mapping & batch dispensing | Verified pharmacist profile (`clinical.prescription_review`) |
| **Phlebotomist** | `/admin-dashboard/` | Lab sample collection assignments, identity/OTP checks, accession barcodes & chain-of-custody events | `clinical.lab_operations` capability |
| **Doctor** | `/doctor-dashboard/` | Manage verified specialty profile, clinic details, availability slots & private consultation chat | Clinical/admin credential verification |
| **Delivery Staff** | `/delivery-dashboard/` | View assigned active orders, launch maps/contact, verify delivery OTP & upload private delivery proof | Restricted to assigned orders & valid transitions |
| **Compliance Officer** | `/admin-dashboard/` | Review sellers, inspect private licence documents, manage recalls & bulk-order compliance checks | `seller.manage`, `compliance.review`, `bulk.review` |
| **Catalog Manager** | `/admin-dashboard/` | Govern products, categories, brands, seller offers, health guides & publication quality | `catalog.manage` |
| **Warehouse Manager** | `/admin-dashboard/` | Manage warehouses, inventory batches, cold-chain temperature logs, quarantine & shipments | `fulfillment.manage`, `dashboard.delivery` |
| **Support Staff** | `/admin-dashboard/` | Resolve customer support tickets, quality complaints & return inspections | `support.manage` |
| **Operations Manager / Admin** | `/admin-dashboard/` (plus `/admin/` for superusers) | Cross-functional operations, finance & GST settings, user capability overrides & immutable audit trail | Full `dashboard.operations` + optional `STAFF_MFA_REQUIRED` |

## Integrations & Data Sources

- **Payments (`razorpay==2.0.1`):** Server-created Razorpay orders, Standard Checkout modal, HMAC signature verification, and idempotent `PaymentEvent` webhook reconciliation
- **WhatsApp OTP & Notifications (`OPENWA/OpenWA`):** Local NestJS/Baileys OpenWA runtime on port `2785` for OTP signup/recovery and queued WhatsApp notification retries
- **AI Assistant & Search Planner (`Groq`):** OpenAI-compatible Chat Completions endpoint (`openai/gpt-oss-120b`) with response caching, deduplication, PII redaction, and local keyword fallback
- **Location & Pharmacy Discovery (`Google Maps Platform`):** Server-side Geocoding & Places API (New) with optional browser Maps JS and manual city/state/pincode fallback
- **PDF Invoices & 2FA (`reportlab==5.0.1`, `PyOTP==2.10.0`, `qrcode==8.2`):** Programmatic GST-ready invoice PDFs and standards-compliant `otpauth://totp/MediMart/...` QR enrollment
- **Demo Media Assets:** Seeded product and blog photography sourced from Wikimedia Commons and curated local assets under `static/images/`

## Security & Privacy

- **Private Media Isolation:** Prescriptions, business licences, doctor credentials, lab reports, health records, delivery proofs, and support attachments are stored outside public `media/` under `PRIVATE_MEDIA_ROOT` (`private_media/`) and served exclusively via permission-checked `/secure/...` views (`core/private_media.py`)
- **Field-Level Encryption:** Seller bank account numbers and TOTP secrets are encrypted at rest using `cryptography` (`FIELD_ENCRYPTION_KEY`)
- **Server-Authoritative Commerce:** Cart totals, coupon rules, GST/handling/cold-chain fees (`CheckoutSettings`), stock reservations (`transaction.atomic()`), and order state transitions are always computed and locked on the server
- **Hardened Sessions & Headers:** Rate-limited login & OTP endpoints (`core/throttling.py`), CSRF protection, Content Security Policy & security headers (`core/middleware.py`), non-root MySQL production check, and immutable `AuditEvent` logging

## Quick Start & Local Setup

### Prerequisites
- **Python 3.14+**
- **MySQL Server 8.x** (SQLite is intentionally not supported)
- **Node.js 20+** *(optional, only needed if running the local OpenWA WhatsApp server)*

### 1. Create the MySQL Database
```sql
CREATE DATABASE IF NOT EXISTS medimart CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 2. Install & Run MediMart (Windows PowerShell)
```powershell
git clone https://github.com/kaushal-24/MediMart.git
cd MediMart

python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

copy .env.example .env
# Edit .env with your MySQL credentials, SECRET_KEY, and optional API keys

python manage.py migrate
python manage.py runserver
```
Open **`http://127.0.0.1:8000/`**.

### 3. Seed Demo Data & Role Accounts
To populate a complete local demo environment (development only — blocked when `DEBUG=False`):
```powershell
# Minimal 12-role demo dataset (password: MediMart@2026)
python manage.py reset_demo_data --confirm-reset

# Or full multi-role QA dataset (137 accounts across all 14 roles, 1,011 products, 1,207 orders)
python manage.py seed_role_accounts
python manage.py seed_large_demo_data
```
See [DEMO_CREDENTIALS.md](DEMO_CREDENTIALS.md) for demo logins and quick test URLs.

### 4. Optional: Start Local OpenWA WhatsApp Server
```powershell
cd OPENWA\OpenWA
npm install
npm run dev
```

### 5. Verification & Test Suite
```powershell
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test tests -v 2
python manage.py smoke_check --use-existing
```

<details>
<summary><strong>Environment Variables & Scheduled Ops Reference</strong></summary>

#### Core `.env` Variables
| Group | Variables | Purpose |
|---|---|---|
| **Core & Security** | `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `FIELD_ENCRYPTION_KEY`, `STAFF_MFA_REQUIRED`, `MAKER_CHECKER_REQUIRED` | Django runtime, host checks, Fernet encryption, staff MFA & maker-checker gates |
| **Database** | `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | MySQL 8 connection (non-root user enforced when `DEBUG=False`) |
| **Payments** | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `RAZORPAY_CURRENCY`, `PAYMENT_RESERVATION_MINUTES` | Razorpay Standard Checkout, signature check, webhooks & stock hold TTL |
| **AI Assistant** | `CHATBOT_PROVIDER`, `CHATBOT_API_URL`, `CHATBOT_API_KEY`, `CHATBOT_MODEL`, `CHATBOT_MODELS` | Groq OpenAI-compatible or Gemini endpoint + response cache settings |
| **WhatsApp & Queue** | `WHATSAPP_PROVIDER`, `WHATSAPP_API_URL`, `WHATSAPP_API_KEY`, `WHATSAPP_SESSION_ID`, `NOTIFICATION_WORKER_AUTOSTART` | OpenWA OTP & retried WhatsApp notification queue |
| **Location** | `GOOGLE_MAPS_API_KEY`, `GOOGLE_MAPS_BROWSER_API_KEY` | Server-side Geocoding, Places API (New) & optional browser Maps JS |

#### Scheduled Management Commands & PowerShell Ops (`ops/`)
```powershell
python manage.py release_expired_reservations
python manage.py process_notification_queue --limit 200
python manage.py process_refunds --limit 50
python manage.py escalate_sla
python manage.py monitor_health
python manage.py backup_database
```
Production VPS guides (Gunicorn + Nginx + Certbot) are in [DEPLOYMENT.md](DEPLOYMENT.md) and `deployment/`.

</details>

## FAQ

#### 1. Does MediMart support SQLite?
No. MediMart relies on MySQL `utf8mb4` constraints, custom indexes, and transactional row locking (`select_for_update()`) across checkout, lab slot booking, and batch inventory reservations.

#### 2. Is Redis required for caching or background notifications?
No. Caching uses Django's local-memory cache (`LocMemCache`), and queued WhatsApp notifications, expired reservation releases, refunds, and SLA escalations run via Django management commands and `ops/*.ps1` scripts (with an optional dev autostart worker).

#### 3. How are business licences and prescriptions verified?
MediMart does not auto-approve regulated items or call external government licence-scraping APIs. Applicants upload private evidence documents, and authorized **Compliance Officers** or **Pharmacists** record manual, audited review decisions.

#### 4. Why are there both `/admin-dashboard/` and `/admin/`?
`/admin-dashboard/` is MediMart's custom, capability-scoped **Operations Center** with domain workflows, confirmations, and audit logging for all staff roles. `/admin/` is Django's built-in framework surface reserved strictly for superusers.

## Showcase & Architecture

MediMart is organized into **12 domain-driven Django apps** enforcing strict ownership boundaries, atomic transactions, and server-authoritative state machines.

### Platform Architecture & App Map
<p align="center">
  <img src="assets/architecture.png" width="845" alt="MediMart Platform Architecture and App Map" />
</p>

<details>
<summary><strong>View 12-App Directory & Responsibility Breakdown</strong></summary>

| App | Responsibility | Key Models / Modules |
|---|---|---|
| `accounts` | Users, 14 roles, RBAC permissions, addresses, TOTP 2FA | `UserProfile`, `Address`, `UserCapabilityOverride`, `permissions.py` |
| `products` | Master catalog, categories, brands, variants, clinical & safety metadata | `Product`, `ProductVariant`, `ProductClinicalProfile`, `ProductSubstitute` |
| `vendors` | Multi-seller onboarding, business licences, seller offers & inventory tools | `Vendor`, `BusinessLicense`, `VendorProduct` |
| `cart` | Shopping cart, saved-for-later wishlist, coupon validation | `Cart`, `CartItem`, `Wishlist`, `WishlistItem` |
| `prescriptions` | Private prescription uploads, scan flags, pharmacist clinical mapping | `Prescription`, `PrescriptionItem`, `PrescriptionReview` |
| `orders` | Checkout, atomic batch reservations, Razorpay, PDF invoices, returns & refunds | `Order`, `Payment`, `PaymentEvent`, `InventoryBatch`, `Shipment`, `ReturnRequest`, `Refund` |
| `healthcare` | Family dependents, health records, lab partners/tests/slots, consultations & reminders | `Dependent`, `HealthRecord`, `LabTest`, `LabBooking`, `Consultation`, `MedicationReminder` |
| `extras` | Doctors, pharmacists, WhatsApp delivery queue, support tickets, blog & complaints | `DoctorProfile`, `PharmacistProfile`, `Notification`, `SupportTicket`, `BlogPost` |
| `dashboards` | Role-scoped Operations Center, approval queues, custom data manager & delivery portal | `dashboards/views.py`, `dashboards/urls.py` |
| `assistant` | Guarded AI chat endpoint, catalogue search planner, PII redaction & fallback | `assistant/services.py`, `assistant/views.py` |
| `reviews` | Verified product & order reviews, seller replies, helpfulness votes & moderation | `Review`, `ReviewHelpfulVote`, `ReviewReport` |
| `core` | Homepage, Google Maps geolocation, `/secure/` private media, audit trail & health probes | `AuditEvent`, `CheckoutSettings`, `private_media.py`, `monitoring.py` |

</details>

## Contributing

Contributions, bug reports, and security feedback are welcome!

1. **Fork the repository** and create a feature branch from `main`.
2. **Keep clinical & security gates intact:** preserve RBAC checks (`accounts/permissions.py`), private media isolation, and server-authoritative pricing/inventory transactions.
3. **Run the verification suite** (`python manage.py check`, `makemigrations --check --dry-run`, and `python manage.py test tests`) before opening a pull request.
4. **Never commit secrets or real patient data:** keep `.env`, `private_media/`, and production backups out of version control.

<a href="https://github.com/kaushal-24/MediMart/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=kaushal-24/MediMart" alt="MediMart Contributors" />
</a>

## Disclaimer & Compliance

### 1. Development & Demonstration Platform
MediMart is an open-source healthcare marketplace project built for engineering demonstration, portfolio showcase, and staged workflow validation. Demo credentials and seeded records in `reset_demo_data` / `seed_role_accounts` are synthetic and must never be used in production.

### 2. Mandatory Legal, Clinical & Regulatory Review
Application code alone does not substitute for licensed pharmacy operations or legal compliance. Before any commercial or public deployment, qualified counsel and domain owners must approve pharmacy & drug-sale licences, pharmacist registrations, medical-device compliance, DPDP privacy & retention policies, GST invoicing, and telemedicine workflows.

### 3. Non-Diagnostic AI Policy
MediMart's AI assistant and AI search planner are strictly discovery and order-status helpers. They must not be used for medical diagnosis, treatment advice, or automated prescription approval.

---

<div align="center">
  <sub>Built with Django &amp; MySQL by <a href="https://github.com/kaushal-24">kaushal-24</a> and <a href="https://github.com/hamzavora17">Hamzavora17</a> &bull; Inspired by 1mg and modern full-stack healthcare commerce</sub>
</div>
