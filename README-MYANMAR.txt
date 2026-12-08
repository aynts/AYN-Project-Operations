AYN PROJECT OPERATIONS SYSTEM
=============================

Standalone PWA starter for Aye Yeik Nyo Co., Ltd.
This project is separate from AYN Quotation & Invoice.

Included modules
- Project Register and contract value
- Multiple Payment Receipt records and project paid/balance calculation
- Material Delivery Note with ordered, delivered, remaining quantities and serial numbers
- Installation Report with panel/inverter/battery serial fields and technical checklist fields
- QA/QC checklist and customer handover
- Printable A4-style PDF output through browser Print > Save as PDF
- Local browser storage and JSON backup/import
- PWA manifest and service worker

Important current limitations
- This build stores records locally in the browser. Use Export JSON Backup regularly.
- Settings include API connection fields, but cloud write/sync is NOT yet implemented. The existing AYNQI API should not be connected until an authenticated OPS-specific adapter and CORS policy are implemented and tested.
- No multi-user roles, approval workflow, immutable audit trail, file/photo upload, or digital signature pad yet.
- Delivery item balances are tracked within each delivery record; cross-delivery BOQ reconciliation is not yet implemented.
- Receipt balance is calculated from the project contract value and receipt records entered in this app. It is not automatically linked to AYNQI quotation/invoice data.

Deploy to Cloudflare Pages
1. Create a separate GitHub repository for this project.
2. Upload all files in this ZIP to repository root.
3. Create a NEW Cloudflare Pages project connected to that repository.
4. Framework preset: None. Build command: blank. Output directory: /
5. Deploy. Open the HTTPS URL in Chrome and choose Install app / Add to Home Screen.

Do not replace or overwrite the AYN Quotation & Invoice repository with this project.


Version 0.3 branding update:
- Printable documents now use the AYNQI corporate logo and letterhead.
- Company details: Aye Yeik Nyo Co., Ltd.; D6-403, 1(A) street, Mingalar Yankin Housing, Patheingyi Township, Mandalay, Myanmar; 09752749102; hello@aynts.onmicrosoft.com.
- New project, receipt, delivery, installation and handover forms receive date-based AYN document numbers where supported.
- Selecting a project in related forms can prefill matching customer/site/team/warehouse fields.
