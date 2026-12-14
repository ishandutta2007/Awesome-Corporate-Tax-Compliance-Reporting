# Awesome-Corporate-Tax-Compliance-Reporting

# Top Corporate Tax & Compliance Reporting Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Corporate Tax Provision (ASC 740 / IAS 12), Global Indirect Tax (VAT/GST/Sales Tax), Country-by-Country Reporting (CbCR/Pillar Two), E-Invoicing & Statutory Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Corporate Tax & Compliance Reporting**. These tools automate direct corporate tax provisioning and transfer pricing documentation, calculate real-time global indirect taxes (US Sales Tax, EU/UK VAT, Indian GST/TDS), validate digital e-invoices (PEPPOL, ZATCA, GSTN), and generate audit-ready statutory tax filings across multi-entity enterprises.

**Examples** include Oracle Cloud EPM Tax Reporting, Thomson Reuters ONESOURCE, Vertex, Avalara, Sovos, Wolters Kluwer CCH Axcess, Longview Tax (insightsoftware), Bloomberg Tax, Anrok, and TaxJar (the category leaders). 

**Open-source emphasis**: Dedicated open-source enterprise tax-determination suites are uncommon due to continuous statutory rate updates across 14,000+ jurisdictions; therefore, this section is heavily expanded with open-source multi-country ERP tax & localization engines (`ERPNext`, `Odoo`, `iDempiere`, `Tryton`), open-source indirect tax & e-invoicing engines (`Invopop`, `Peppol / phive`, `Taxomate / Saleor Tax`), declarative legislative tax rules engines (`OpenFisca`, `PolicyEngine`), and plain-text / BI tax audit workpapers (`Beancount`, `hledger`, `Apache Superset`, `Metabase`) needed to build transparent, self-hosted tax reporting architectures.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud EPM Tax Reporting](https://oracle.com)**  
  Enterprise tax provision and reporting cloud automating ASC 740 / IAS 12 tax accounting, OECD Pillar Two / Country-by-Country Reporting (CbCR), and ERP general ledger integration.

- **[Thomson Reuters ONESOURCE](https://thomsonreuters.com)**  
  Global corporate tax compliance suite uniting direct tax provision, indirect tax determination, transfer pricing, statutory reporting, and global e-invoicing.

- **[Vertex](https://vertexinc.com)**  
  Enterprise indirect tax determination, exemption certificate management, and global VAT/GST/sales tax compliance platform for complex ERP and omnichannel commerce architectures.

- **[Avalara](https://avalara.com)**  
  Cloud-native automated tax compliance suite covering real-time sales tax, VAT/GST calculation, cross-border customs duties, exemption certificates, and automated return filing.

- **[Sovos](https://sovos.com)**  
  Global tax compliance and continuous transaction control (CTC) e-invoicing platform supporting real-time government mandates, VAT reporting, and 1099/withholding filings.

- **[Wolters Kluwer CCH Axcess Tax](https://cchaxcess.com)**  
  Cloud-native corporate tax preparation, compliance, and audit workpaper suite built for enterprise tax departments and accounting firms.

- **[Longview Tax (by insightsoftware)](https://insightsoftware.com)**  
  Connected corporate tax provision, transfer pricing, and operational tax analytics platform built on a unified multi-entity financial data model.

- **[Bloomberg Tax Workpapers & Provision](https://bloombergtax.com)**  
  Enterprise tax research, automated tax workpapers, fixed-asset depreciation, and ASC 740 provision software backed by authoritative tax intelligence.

- **[Anrok](https://anrok.com)**  
  Global sales tax, VAT, and GST compliance platform purpose-built for SaaS, digital goods, and usage-based software companies tracking economic nexus worldwide.

- **[TaxJar (by Stripe)](https://taxjar.com)**  
  Automated sales tax calculation, economic nexus tracking, multi-channel transaction aggregation, and AutoFile return submission for e-commerce and cloud platforms.

## Open-Source GitHub Projects

- **[ERPNext (Frappe Accounting & Regional Tax Localizations)](https://github.com)**  
  Full-featured open-source ERP providing multi-company tax templates, automated Indian GST/TDS/TCS & e-waybill/e-invoice compliance, EU VAT MOSS, and auditable tax ledgers.

- **[Odoo (Accounting & Global Fiscal Localizations)](https://github.com)**  
  Modular open-source business suite featuring 100+ country-specific fiscal localizations, automated tax grids, SAF-T/PEPPOL e-invoicing, and multi-entity consolidation.

- **[Invopop (GOBL — Go Business Language)](https://github.com)**  
  Open-source Go library and schema engine for building, validating, signing, and converting structured digital tax invoices across global e-invoicing regimes (PEPPOL, Facturae, CFDI, ZATCA).

- **[OpenFisca](https://github.com)**  
  Versatile open-source rules engine allowing enterprises, researchers, and governments to model corporate and statutory tax legislation as version-controlled, testable Python code.

- **[Tryton](https://github.com)**  
  Three-tier open-source enterprise platform offering strict double-entry general ledger accounting, multi-jurisdiction tax rules, reverse-charge VAT, and statutory tax reports.

- **[iDempiere](https://github.com)**  
  Enterprise-grade open-source ERP/CRM/SCM suite supporting multi-organization tax hierarchies, withholding tax rules, landed cost duties, and auditable financial statements.

- **[Akaunting](https://github.com)**  
  Free, open-source online accounting software supporting compound tax rates, VAT/GST summaries, multi-currency reporting, and localized tax compliance apps.

- **[Dolibarr ERP & CRM](https://github.com)**  
  Lightweight, modular open-source ERP with built-in multi-rate VAT/sales tax management, reverse-charge rules, tax payment tracking, and SAF-T/FEC audit exports.

- **[phive / Peppol & XRechnung Validators](https://github.com)**  
  Open-source Java validation engine verifying UBL, CII, PEPPOL BIS, and EN 16931 electronic tax invoices against official Schematron and XSD government rules.

- **[vat-check / pyvat & node-vat](https://github.com)**  
  Open-source utilities for real-time EU VIES and UK HMRC VAT number validation, reverse-charge eligibility checks, and country tax-rate lookups.

- **[SalesTax / Tax-Calculator (PSLmodels)](https://github.com)**  
  Open-source Python tax simulation and modeling engine enabling quantitative tax scenario testing, effective tax rate (ETR) modeling, and policy impact analysis.

- **[Beancount](https://github.com)** & **[hledger](https://github.com)**  
  Plain-text, Git-versioned double-entry accounting systems favored by technical controllers for deterministic, auditable tax workpapers and programmatic trial-balance verification.

- **[Paperless-ngx](https://github.com)**  
  Self-hosted OCR document management system using Tesseract and ML auto-tagging to archive tax notices, exemption certificates, VAT invoices, and audit trails.

- **[Apache Superset](https://github.com)** & **[Metabase](https://github.com)**  
  Enterprise-ready open-source BI workspaces for building live nexus threshold trackers, effective tax rate (ETR) bridges, and multi-entity VAT/GST reconciliation dashboards.

- **[NocoDB](https://github.com)** & **[Grist](https://github.com)**  
  Open-source relational spreadsheet-database workspaces ideal for collaborative ASC 740 tax provision workpapers, transfer pricing matrices, and filing calendars.

- **[n8n](https://github.com)**  
  Workflow automation engine for orchestrating economic nexus threshold alerts, VIES/GSTIN taxpayer verification webhooks, and automated ERP-to-workpaper syncs.

### Additional Strong Open-Source Options

- **[OpenBooks](https://github.com)** for open-source EU-compliant accounting and automated VAT reporting workflows.
- **[OCRmyPDF](https://github.com)** and **[PaddleOCR](https://github.com)** for extracting tax registration IDs, HSN/SAC codes, and tax amounts from scanned supplier invoices.
- **[dbt (Data Build Tool)](https://github.com)** for building version-controlled, tested SQL transformations that reconcile ERP trial balances into tax provision workpapers.
- **[Keycloak](https://github.com)** for enforcing strict SSO and role-based access control over sensitive corporate tax filings and legal entity data.
- Many community **SAF-T / XBRL / iXBRL** open-source parsers for validating statutory financial and corporate tax disclosures.

**Frameworks for building custom systems**: Combine **ERPNext / Odoo** (multi-entity general ledger & indirect tax engine), **Invopop GOBL** (structured e-invoicing), **dbt + Grist** (reconciled ASC 740 / CbCR tax workpapers), **Paperless-ngx** (exemption certificate & audit vault), and **Apache Superset / Metabase** (nexus & ETR analytics) for a transparent, sovereign Corporate Tax & Compliance stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
