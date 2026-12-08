AYN PROJECT OPERATIONS SYSTEM - PWA MVP
======================================

Project type:
- Separate PWA project from the existing AYNQI Quotation & Invoice project.
- Shared Cloudflare Pages API / D1 / R2 resources.
- Operations records use docInfo.type values prefixed with OPS_ so they are distinguishable from quotation/invoice documents.

CURRENT MVP MODULES
- Project Register (Job No., customer, site, system size, dates, leader, warehouse, status)
- Payment Receipt
- Material Delivery Note
- Daily Installation Report
- QA/QC & Handover record
- Dashboard and shared record listing
- PWA manifest + service worker shell cache

SHARED API REQUIREMENTS
The existing AYNQI API is expected at the same origin under /api:
- GET /api/health
- GET /api/docs
- POST /api/docs with JSON {"document": {...}}
Header: X-AYN-Key: <the same AYN_SHARED_KEY secret>

The API stores document.docInfo.id and document.docInfo.type. This app uses:
- OPS_PROJECT
- OPS_RECEIPT
- OPS_DELIVERY
- OPS_INSTALLATION
- OPS_QAQC_HANDOVER

IMPORTANT SHARED DATA BEHAVIOUR
- This app reads the shared /api/docs collection and filters OPS_ records.
- Existing quotation/invoice records are left unchanged.
- Do not add delete operations to this app unless role-based authorization is implemented.
- Current API has a single shared access key, not per-user permissions.
- Current app saves a local copy and syncs to D1 when connected. Conflict resolution and multi-user audit trails are not implemented yet.
- Offline shell is cached. Offline record creation can be held locally but needs a later sync enhancement before relying on it for production-critical transactions.

DEPLOYMENT
The client is configured to call the existing API at https://aynqi.pages.dev/api. Because this is a separate Pages project/domain, the existing AYNQI Pages Function MUST be updated to allow CORS from the new production origin (recommended project name: ayn-ops, origin: https://ayn-ops.pages.dev). Also allow the existing AYNQI origin if needed. Do not deploy the separate PWA and expect shared sync to work until this CORS allowlist and OPTIONS preflight handling are added to the existing API.

Create a NEW Cloudflare Pages project from a NEW GitHub repository and upload these files to repository root. Set output directory to "." and leave build command blank. Keep the API origin configured in index.html or change it to the final AYNQI API URL if your domain differs.

PWA install requires HTTPS. After deployment, open the site in Chrome and use Install app / Add to Home screen.

NEXT DEVELOPMENT ITEMS BEFORE PRODUCTION
- Separate API base URL + CORS allowlist for separate Pages domain
- Reliable offline outbox and retry queue
- Unique ID generation and collision prevention for all record types
- Role-based permissions and per-user identity (shared key alone is not enough)
- Receipt PDF, Delivery Note PDF, Installation Report PDF
- Item-level delivery rows and partial delivery balance
- Payment balance reconciliation against quotation/invoice records
- Serial number capture, photo attachments via R2, QA checklist templates
- Audit log, approvals and signatures
