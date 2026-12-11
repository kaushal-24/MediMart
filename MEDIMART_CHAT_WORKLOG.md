# MediMart Chat Worklog

This file records the MediMart requests, implementation decisions, fixes, and verification performed during the project conversation.

## Project Scope

MediMart is a Django healthcare marketplace with customer, vendor, manufacturer, pharmacy, doctor, delivery, support, compliance, catalogue, operations, warehouse, pharmacist, and phlebotomist workflows.

The project uses:

- Django with MySQL.
- Server-rendered templates with progressive JavaScript enhancements.
- Razorpay payment workflow and payment verification.
- Local private media storage for prescriptions, reports, proofs, and clinical files.
- OpenWA for WhatsApp OTP and notification delivery.
- Optional Google Places, Mapbox, and reverse-geocoding integrations.
- A custom Operations Center instead of relying on Django Admin for normal operations.

## Requests And Changes

### User interface and layout

- Removed unwanted divider lines between homepage sections.
- Matched the information/footer bands to the supplied reference images.
- Fixed sign-in and create-account navbar overflow.
- Fixed product-card button overflow and improved compact action layouts.
- Reduced oversized and overly bold homepage hero typography.
- Fixed theme-aware styling for the authentication panel.
- Added a dismissible close control to the navbar information strip.
- Fixed pagination so the last page is visible.
- Added an ellipsis page selector that opens a page-number dialog.
- Improved doctor, category, product, operations, payment, and admin-panel UI sections.
- Added required-field markers and hover help text for compulsory fields.
- Removed unnecessary arrows from management lists while preserving dropdown/list affordances.
- Improved payment button styling and checkout layout.
- Removed the visible “Any delivery time” wording where it created confusing search UI.
- Removed MediMart Care Plan references from the active product/documentation model.

### Accounts and authentication

- Added role-based account documentation.
- Added Indian test accounts with Gmail addresses for all requested roles.
- Corrected the administrator username spelling to `adamin.kaushal` as requested in the account data.
- Added account credential documentation in `ROLE_ACCOUNT_CREDENTIALS.md`.
- Added Google Authenticator-compatible TOTP QR provisioning.
- Added password visibility eye controls on password forms.
- Added WhatsApp OTP flows for signup and forgot-password recovery.
- Kept normal login separate from the requested signup and forgot-password OTP behavior.
- Added account and role redirects to the home page where requested.
- Added deactivated-account session protection and MFA session invalidation after password changes.

### Data and database

- Added and updated `MEDIMART_SYSTEM_GUIDE.md`.
- Added database backup guidance and MySQL commands.
- Preserved images in the `static/` directory when clearing or resetting data.
- Added MySQL migration support and applied project migrations.
- Removed S3/cloud-storage configuration from the current deployment profile.
- Kept private uploads in local `PRIVATE_MEDIA_ROOT`.
- Added database-owned checkout settings instead of relying on conflicting `.env` fee values.
- Added configurable delivery, tax/GST, handling, platform, cold-chain, COD, commission, invoice, and settlement settings in the custom Operations Center.

### Catalogue, search, and locations

- Added product/category/brand data management through the custom Operations Center.
- Improved catalogue filtering, sorting, pagination, offer summaries, and location-aware availability.
- Added search coverage for product names, descriptions, compositions, specifications, clinical metadata, brands, categories, and regulatory fields.
- Added healthcare search synonyms such as pharmacy/chemist, BP/blood pressure, sugar/diabetes, painkiller/pain relief, cough/cold, glucometer/glucose, and thermometer/fever.
- Added relevance ranking so direct product-name matches appear before broad metadata matches.
- Applied the same search behavior to the product page, AI search, suggestions, and public catalogue API.
- Added location selection, reverse geocoding, pincode-aware offer filtering, delivery-time filtering, and nearby pharmacy discovery hooks.
- Added optional Google Places pharmacy search without storing third-party place data as MediMart sellers.
- Documented optional Mapbox and Google integrations plus the no-key manual fallback.

### Chatbot and AI search

- Added local fallback answers for common MediMart workflows.
- Added account, prescription, order, support, consultation, lab, return, and catalogue guidance links.
- Added labelled product and lab links to chatbot responses.
- Restricted chatbot links to safe same-origin destinations.
- Added AI provider failover support.
- Added privacy-safe assistant feedback with helpful/not-helpful controls.
- Feedback stores the user, source, context, and rating, but not the original private message content.
- Added tests for local fallback, policy protection, support links, AI failover, and feedback recording.

### Orders, payments, finance, and GST

- Enforced that paid confirmation is required before an online order is considered placed.
- Added payment event and webhook handling protections.
- Added order charge breakdown snapshots.
- Added database-owned GST/tax, commission, handling, platform, delivery, and cold-chain calculations.
- Added payment reconciliation, settlement, chargeback, credit-note, refund, and COD data structures and workflows.
- Added bulk-order review before fulfilment when the configured threshold is reached.
- Added customer-facing order timelines and notification links.

### Delivery and returns

- Added manual shipment assignment and status transitions.
- Added tracking number, carrier, location, promised time, delivery attempts, NDR, RTO, COD cash reference, delivery OTP, and private proof upload fields.
- Added original-prescription confirmation before completing deliveries that require it.
- Added return request, inspection, quarantine, restock, refund-pending, refund completion, and customer cancellation flows.
- Added inventory restoration and duplicate-restock protection for accepted returns.
- Added return and refund notifications with links back to the relevant page.
- Courier APIs and live courier GPS tracking remain intentionally outside the local manual workflow.

### Doctors, consultations, and labs

- Added doctor profile images, credential review, specialties, clinic details, availability, and profile management.
- Added in-clinic consultation mode with clinic name, address, phone, and private website messaging.
- Added consultation booking, payment, cancellation, no-show, refund-pending, follow-up, and notification flows.
- Added signed/private e-prescription upload fields.
- Added lab partners, branches, tests, collection slots, phlebotomists, sample events, accession numbers, reports, report values, reference ranges, invoices, refunds, settlements, and disputes.
- Added manual lab booking and status workflows inside the website.
- External video/audio consultation providers and partner lab APIs remain optional integrations.

### Prescriptions and compliance

- Added private prescription storage and owner/reviewer access controls.
- Added prescription scan metadata and manual review states.
- Added prescriber registration, patient identity, date, alteration, dosage, quantity, validity, and fulfilment checks.
- Added Schedule H/H1, NDPS, habit-forming, licence, recall, quarantine, cold-chain, shelf-life, quantity-limit, and pharmacist-review foundations.
- Added dispensing records with batch traceability and original-prescription checks.
- Added inventory temperature excursion quarantine.

### Notifications and WhatsApp

- Removed new email notification creation from the normal flow.
- Kept in-app notifications as the source of truth.
- Added WhatsApp delivery records with pending, processing, sent, and failed states.
- Added important-reference formatting for OTPs, order numbers, shipment numbers, prescription references, and links.
- Added immediate delivery attempts after commit.
- Added retry backoff through the notification queue.
- Enabled the guarded local retry worker by default with `NOTIFICATION_WORKER_AUTOSTART=true`.
- Added the `process_notification_queue` command for manual or scheduled processing.
- Documented OpenWA port `2785`, session pairing, API key handling, and connection requirements.
- OpenWA must be paired and connected before real WhatsApp messages can be delivered.

### Custom Operations Center

- Added capability-controlled sections for users, products, offers, vendors, licences, doctors, pharmacists, prescriptions, dispensing, labs, consultations, orders, shipments, inventory, payments, refunds, returns, support, notifications, and audits.
- Added custom CRUD forms and management tables.
- Added audit events for management decisions.
- Protected workflow-owned records from unsafe generic CRUD.
- Orders, payments, refunds, returns, inventory batches, shipments, lab bookings, lab slots, consultations, and notifications now route through state-aware Operations Center workflows.
- Safe reference data remains available through the custom data manager.
- Django Admin is not required for normal MediMart operations.

### Documentation and project guidance

- Updated `MEDIMART_SYSTEM_GUIDE.md` with architecture, roles, workflows, data dependencies, setup, local deployment, WhatsApp, maps, payments, GST, backups, monitoring, and known boundaries.
- Updated documentation to remove Care Plan references and outdated email/S3 assumptions.
- Documented that external provider credentials, legal review, tax review, pharmacy compliance, clinical policy, malware scanning, monitoring, and backup scheduling are deployment responsibilities.
- Updated the project documentation to distinguish implemented local workflows from optional production integrations.

## Verification

The following verification was completed:

- Python compilation completed successfully for the changed Django modules.
- JavaScript syntax validation completed for the chatbot script.
- Django migration check reported no model changes pending before the new migration was applied.
- Migration `extras.0011_assistantfeedback` was applied successfully to MySQL.
- Full Django test suite passed: **128 tests, 0 failures**.
- Django system checks passed with no issues.
- `git diff --check` reported no whitespace errors.

## Current External Setup Still Required

The application code is prepared, but these items cannot be completed without real service accounts or operational decisions:

1. Pair and keep the OpenWA WhatsApp session connected, then configure its server-side API key.
2. Add production Google Places or Mapbox credentials if managed map search, routing, and ETA are required.
3. Configure live Razorpay credentials, webhook secrets, settlement access, and merchant policies.
4. Schedule recurring MySQL and private-media backups and perform restore drills.
5. Add production monitoring, alerting, malware scanning, log retention, and worker supervision.
6. Obtain legal, GST, pharmacy, clinical, privacy, prescription, and consumer-policy approval before real use.

## Useful Commands

```powershell
cd C:\xampp\htdocs\MediMart
.venv\Scripts\python.exe manage.py runserver 8000
.venv\Scripts\python.exe manage.py migrate
.venv\Scripts\python.exe manage.py check
.venv\Scripts\python.exe manage.py test --noinput
.venv\Scripts\python.exe manage.py process_notification_queue --limit 100
```

For OpenWA, use the project instructions in `MEDIMART_SYSTEM_GUIDE.md` and keep the gateway on port `2785`.

