# MediMart Chat History

## Record notes

This file is a chronological project record reconstructed from the MediMart conversation. It captures the requests, decisions, implementation work, verification results, and remaining setup boundaries through 17 October 2026.

Passwords, API keys, session identifiers, database secrets, and private prescription details are intentionally redacted. Image attachments are referenced by their original temporary filenames where useful; the binary files are not embedded here.

## 1. Initial UI and workflow requests

- Remove unwanted lines between homepage sections and make the information strip/footer consistent with the supplied screenshots.
- Check why delivery functionality was not working.
- Scan the project for incomplete or confusing functionality and make workflows logical and consistent.
- Add Google Authenticator-compatible QR-code setup for two-factor authentication.
- Fix signup CSS, navbar account/create-account overflow, product-card button overflow, pagination, hero typography, and the doctor/health-guide section.
- Add an ellipsis pagination control that opens a page-number prompt.
- Update MEDIMART_SYSTEM_GUIDE.md.

## 2. Database and account setup

- Take database backups and create a SQL clone.
- Clear the database when requested without deleting files from static/.
- Update the system guide with the full role model and workflows.
- Create Indian and Gujarati role accounts for customers, vendors, manufacturers, pharmacies, doctors, delivery staff, support staff, compliance officers, catalog managers, operations managers, warehouse managers, and one administrator.
- Add pharmacist and phlebotomist accounts.
- Maintain ROLE_ACCOUNT_CREDENTIALS.md with usernames and credentials. Password values are intentionally not copied into this history file.
- Use Gmail-style addresses, correct the administrator username spelling, and remove unwanted surname patterns from usernames and email addresses.
- Explain how to add data manually using the role accounts.

## 3. Data and content

- Seed large amounts of catalogue, healthcare, seller, doctor, lab, delivery, and operational data according to ROLE_ACCOUNT_CREDENTIALS.md and MEDIMART_SYSTEM_GUIDE.md.
- Avoid external accounts when listing data in MediMart.
- Remove old data before reseeding when requested.
- Use online references for realistic catalogue information and images without directly copying whole third-party datasets.
- Clarify that seeded/demo content is synthetic or reference-based and is not verified production data.
- Fix duplicate-looking products such as many variants of Gentle Face Wash and improve catalogue quality.

## 4. Authentication, theme, and navigation

- Fix the theme toggle so the complete page, including the login welcome panel, changes with the selected theme.
- Undo an earlier theme change when requested, then fix the specific login panel theme behavior.
- Add a dismiss/cross control to the navbar trust strip.
- Redirect users to the home page after login for all roles.
- Fix the administrator spelling in the database.
- Add password eye/show controls to the set-new-password form.
- Use WhatsApp OTP for signup and forgot-password flows; later remove OTP from normal login while retaining it for signup and recovery.
- Forgot-password uses only the saved phone number and does not use email reset links.

## 5. Prescriptions and care plans

- Replace prescription placeholder images with the supplied prescription images where appropriate.
- Remove MediMart Care Plan completely from the product and documentation surface.
- Keep prescription files private and access-controlled.
- Add prescription, pharmacist, dispensing, original-prescription-at-delivery, and compliance controls.

## 6. Location, maps, search, and pharmacy discovery

- Add location-aware behavior for users and delivery addresses.
- Show nearby pharmacies and map navigation links.
- Add location and delivery-time context to search and AI search.
- Support a free/manual student-friendly fallback when map credentials are missing.
- Use Google Places only as optional general discovery, not verified MediMart seller data.
- Keep manual address and pincode workflows available.
- Improve AI search and keyword matching across names, descriptions, categories, brands, clinical metadata, and specifications.
- Add healthcare synonyms such as BP/blood pressure, pharmacy/chemist, sugar/diabetes, painkiller/pain relief, glucometer/blood glucose, and fever/thermometer.
- Rank exact product and direct name/brand/category matches above broad metadata matches.
- Improve chatbot results with understandable labelled links.

## 7. Chatbot and notifications

- Improve the chatbot so it answers customer questions, provides support, explains internal website workflows, and links users to relevant pages.
- Replace raw tables and long URLs with readable chatbot formatting.
- Add notification links that open the related order, consultation, prescription, support ticket, or other destination.
- Keep in-app notifications in the notification center and mark them read when opened.
- Send new notifications through WhatsApp as well as the website notification center.
- Highlight OTPs, order IDs, reference numbers, and important values in WhatsApp messages.
- Explain that WhatsApp text messages cannot reliably contain arbitrary HTML buttons; use labelled links or provider-supported interactive messages.
- Add automatic notification retries.
- Add privacy-conscious chatbot feedback with helpful/not-helpful controls without storing the original message content.

## 8. OpenWA and WhatsApp

- Use OpenWA on port 2785.
- Fix environment whitespace such as a trailing space after the port.
- Fix browser-lock errors caused by an already running OpenWA session.
- Explain how to stop an existing OpenWA process and start it manually.
- Support npm run dev while keeping OpenWA on the requested port.
- Diagnose Node.js/OpenWA spawn and EINVAL errors and use Node.js 22 LTS for compatibility.
- Keep the OpenWA API key server-side.
- Add a guarded retry worker with backoff and configure local development to autostart it by default.
- Keep official Meta WhatsApp Cloud API or a compliant BSP as the preferred production boundary.

## 9. Checkout, payment, finance, and GST

- Ensure an order is placed only after payment confirmation for online payments.
- Keep COD eligibility and cash-collection references for COD orders.
- Make delivery, tax/GST, handling, platform, cold-chain, commission, COD, settlement, invoice, and finance-test settings customizable from the custom Operations Center instead of conflicting environment values.
- Remove obsolete fee values from environment configuration where database-owned checkout settings are used.
- Show cold-chain fees correctly in cart and order totals.
- Add finance and GST fields, immutable order charge breakdowns, tax splits, commission snapshots, settlement fields, reconciliation fields, refunds, credit notes, and chargeback foundations.
- Keep test mode available until real credentials and approved tax rules are supplied.
- Fix payment-page button styling and hierarchy.

## 10. Orders, delivery, returns, and fulfillment

- Explain who records order status and who owns each next step.
- Keep manual courier and delivery workflows inside the website.
- Support assignment, tracking number, location, delivery attempts, ETA/promise fields, NDR/RTO states, COD cash references, delivery OTP, private proof upload, and allowed status transitions.
- Require original prescription confirmation for applicable deliveries.
- Add return request, review, pickup, receipt, inspection, quarantine, restock, refund-pending, and completed states.
- Protect inventory reservation and restoration during cancellation and returns.
- Add replacement and reverse-pickup foundations while retaining manual operational ownership.
- Improve fulfillment screens when only a limited number of orders are shown.

## 11. Doctors, consultations, and laboratories

- Add doctor images, varied seeded doctor images, and doctor profile image upload/change support.
- Add doctor verification, clinic details, availability, appointment scheduling, messaging, consultation transitions, payment/refund-pending states, no-show handling, follow-ups, and private e-prescription foundations.
- Use in-clinic consultation mode as the current local workflow; external video/audio is optional.
- Notify both customer and doctor when a consultation is requested or updated.
- Add local lab partners, branches, tests, collection slots, sample events, accession numbers, report files, report values, reference ranges, invoices, refunds, disputes, recollection, and manual operations transitions.
- Keep partner API ingestion optional until a real lab provider is configured.

## 12. Admin and Operations Center

- Use the custom Operations Center, not Django Admin, as the primary staff workflow.
- Add custom CRUD and management views across users, catalogue, sellers, products, inventory, orders, payments, refunds, returns, labs, consultations, prescriptions, notifications, support, warehouses, and audits.
- Remove unnecessary arrows from normal management cards while retaining arrows where a real dropdown/list affordance needs one.
- Fix Operations Center header and management-button layout.
- Make admin management role-aware with capability-scoped sections.
- Protect workflow-owned records from unsafe generic CRUD. Orders, payments, refunds, returns, inventory batches, shipments, lab bookings, consultations, and notifications now route through state-aware Operations Center forms instead of direct generic save/delete actions.
- Keep generic data management available for safe reference data.
- Record audit events for management actions.

## 13. Documentation

- Update MEDIMART_SYSTEM_GUIDE.md as features change.
- Remove outdated Care Plan and email-delivery references.
- Document roles, architecture, workflows, database ownership, local deployment, OpenWA, maps, finance/GST, manual courier/lab operations, backups, monitoring, privacy, and production boundaries.
- Fill the UDP documentation Word document through section 4.5 without filling section 5 data dictionary unless required.
- Improve references for use-case, class, interaction, and activity diagrams.

## 14. Major implementation outcomes

The project now includes or documents:

- MySQL-backed Django configuration.
- Custom role-aware Operations Center.
- Prescription review and medicine compliance foundations.
- Manual delivery and fulfillment workflow.
- Local lab and in-clinic consultation workflows.
- Razorpay payment and refund foundations.
- Database-owned checkout settings and immutable charge snapshots.
- WhatsApp-first notification records with OpenWA adapter and retry queue.
- Location session/address support with optional Google Places and Mapbox integrations.
- Nominatim reverse-geocoding fallback.
- AI search planning, local catalogue fallback, synonym expansion, relevance ranking, and chatbot links.
- Private media delivery for regulated uploads.
- Doctor and vendor image upload support.
- Notification-center redirect behavior.
- Assistant feedback model and endpoint.
- Operations Center safeguards for workflow records.

## 15. Verification performed

The following checks were run:

- Python compileall passed.
- JavaScript syntax check for static/js/chatbot.js passed.
- Migration check found no pending model changes from the source tree.
- Focused tests: 2 passed.
- Full Django test suite: 128 tests passed with 0 failures.
- Django system checks during the full suite: no issues.
- extras.0011_assistantfeedback was applied to local MySQL.
- git diff --check passed.

Expected test-only warnings included simulated AI quota fallback, permission-denied security checks, and intentional bad-request/not-found workflow checks. They did not cause failures.

## 16. Remaining external setup

The code is locally implemented and tested, but these items require real accounts, credentials, infrastructure, or approval:

- Pair and keep a connected OpenWA/WhatsApp sender session, or configure official Meta/BSP credentials.
- Configure a production map provider such as Google Places or Mapbox if live map search/routing is required.
- Configure Razorpay live keys, webhooks, settlement reports, and merchant policies.
- Schedule recurring MySQL and private-media backups and perform restore drills.
- Add production monitoring, error tracking, uptime alerts, and worker monitoring.
- Operate malware scanning and retention/deletion policies for regulated uploads.
- Complete pharmacy, clinical, GST/tax, privacy/DPDP, consumer-protection, telemedicine, and medical-device legal review.
- Validate all seeded or imported catalogue images, product claims, prices, licences, and descriptions before production use.

## 17. Current status

The local MediMart implementation pass is complete and verified. Remaining work is external provider setup, operational deployment, data verification, and legal/clinical approval rather than unimplemented local Django functionality.

## 18. Google Maps consolidation request

- Remove all other location APIs and use Google Maps Platform for location features.
- The implementation now uses one server-side `GOOGLE_MAPS_API_KEY` for Google Geocoding and Google Places API (New).
- Nominatim, Mapbox, and their environment settings were removed from runtime configuration and examples.
- Nearby pharmacy discovery continues through Google Places, reverse geocoding now uses Google Geocoding, and map navigation uses Google Maps URLs.
- Manual city/state/pincode entry remains available as a fallback when the Google key is not configured.
- Legacy database columns named for the former geocoder remain only for migration compatibility; new application code no longer calls or populates a non-Google provider.

## 19. Google key diagnostic fix

- Location detection was returning a vague address-service warning even though coordinates were saved.
- A live check showed that the configured Google key is reaching Google but receiving `REQUEST_DENIED`.
- The application now reports the actionable cause: enable Geocoding API and billing, then allow the MediMart server to use the key.
- Google error cases for rejected keys, quota/billing limits, zero results, and unexpected responses now have separate messages.
- The Google parsing, rejected-key diagnostics, and existing location persistence tests pass. The marketplace test module passes all 46 tests.

