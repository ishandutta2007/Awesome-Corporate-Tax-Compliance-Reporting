<p align="center">
  <img src="assets/banner.svg" alt="Awesome Corporate Tax &amp; Compliance Reporting Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5665F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Corporate-Tax-Compliance-Reporting/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Corporate-Tax-Compliance-Reporting?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Corporate-Tax-Compliance-Reporting/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏛️ Awesome Corporate Tax & Compliance Reporting

> **Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
> *Focused on Corporate Tax Provision (ASC 740 / IAS 12), Global Indirect Tax (VAT / GST / Sales Tax), Country-by-Country Reporting (CbCR / OECD Pillar Two), E-Invoicing (PEPPOL / ZATCA / GSTN), and Statutory Audit Compliance*

**Last updated: December 2026**

This repository tracks leading **corporate tax compliance software**, **SaaS tax engines**, and **open-source accounting & e-invoicing projects** for **Corporate Tax & Compliance Reporting**. These platforms automate direct corporate tax provisioning and transfer pricing documentation, calculate real-time global indirect taxes (US Sales Tax, EU/UK VAT, Indian GST/TDS), validate digital e-invoices, and generate audit-ready statutory tax filings across multi-entity enterprises.

**Open-source emphasis**: Dedicated open-source enterprise tax-determination suites are uncommon due to continuous statutory rate updates across 14,000+ jurisdictions; therefore, this list highlights open-source multi-country ERP tax & localization engines (`Odoo`, `ERPNext`, `Akaunting`, `Dolibarr`, `iDempiere`, `Tryton`), open-source indirect tax & e-invoicing engines (`Invopop GOBL`, `phive`, `Invoice Ninja`, `Crater`), declarative legislative tax rules engines (`OpenFisca`, `Tax-Calculator`), and plain-text / BI / OCR tax audit workpapers (`Beancount`, `hledger`, `Apache Superset`, `Metabase`, `Paperless-ngx`, `OCRmyPDF`, `PaddleOCR`) needed to build transparent, self-hosted tax reporting architectures.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global corporate tax and tax compliance software market is valued at approximately **$22.5 billion to $26.5 billion in 2025** and projected to reach **~$28.8 billion in 2026**, growing at a **10.3%–12.9% CAGR** driven by real-time e-invoicing mandates, OECD Pillar Two, and cloud ERP adoption.
- **Market Structure:** The sector is **fragmented** rather than winner-take-all. While legacy enterprise leaders (Thomson Reuters, Wolters Kluwer, Oracle, Avalara, Vertex) command major multinational accounts, thousands of regional compliance specialists, localized e-invoicing adapters, and cloud-native SaaS startups compete across specific jurisdictions and verticals.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Cloud EPM Tax Reporting](https://oracle.com)** | Enterprise tax provision and reporting cloud automating ASC 740 / IAS 12 tax accounting, OECD Pillar Two / Country-by-Country Reporting (CbCR), and ERP general ledger integration. | ~$53B+ annual revenue (Oracle Corp., public) | **$250/user/month** (EPM Standard Edition); **$500/user/month** (EPM Enterprise Edition) | No self-service EPM free trial; OCI Free Tier offers $300 in cloud credits for 30 days, and EPM requires a sales-led Proof of Concept (PoC). |
| **[Bloomberg Tax Workpapers & Provision](https://bloombergtax.com)** | Enterprise tax research, automated tax workpapers, fixed-asset depreciation, and ASC 740 provision software backed by authoritative tax intelligence. | ~$12.5B+ annual revenue (Bloomberg L.P., private) | **$2,200/year** (Small CPA Firm bundle for <10 employees); enterprise modules custom-quoted | No self-service free trial for core provision/research suites; limited API sandbox evaluation available via sales demo. |
| **[Thomson Reuters ONESOURCE](https://thomsonreuters.com)** | Global corporate tax compliance suite uniting direct tax provision, indirect tax determination, transfer pricing, statutory reporting, and global e-invoicing. | ~$7.2B annual revenue (Thomson Reuters, public) | **$10,000+/year** (custom-quoted per module, transaction volume, and seats) | No free trial for core ONESOURCE suite; **30-day free trial** available for select Global Trade / Analyzer Suite tools. |
| **[Wolters Kluwer CCH Axcess Tax](https://cchaxcess.com)** | Cloud-native corporate tax preparation, compliance, and audit workpaper suite built for enterprise tax departments and accounting firms. | ~$6.9B annual revenue (€6.1B, Wolters Kluwer, public) | **$2,814/year** (Tax Essentials 100 package covering 100 tax return authorizations) | No free trial or free tier; requires direct eStore package purchase or sales contract. |
| **[Avalara](https://avalara.com)** | Cloud-native automated tax compliance suite covering real-time sales tax, VAT/GST calculation, cross-border customs duties, exemption certificates, and automated return filing. | **$8.4B** acquisition valuation (Vista Equity Partners; ~$789M+ ARR) | **$79/month per state** (Avalara Select Core Compliance, <$50M revenue); **$69/month per state** with SST ($0 in qualifying SST states) | **90-day developer trial** for AvaTax API (rate-limited, no credit card required, excludes managed filing). |
| **[Longview Tax (by insightsoftware)](https://insightsoftware.com)** | Connected corporate tax provision, transfer pricing, and operational tax analytics platform built on a unified multi-entity financial data model. | **~$4B** valuation (~$450M–$600M est. ARR, insightsoftware) | **$20,000+/year** (custom-quoted based on deployment, modules, and user seats) | No self-service free trial or free tier; custom sandbox preview available via sales demo. |
| **[Vertex](https://vertexinc.com)** | Enterprise indirect tax determination, exemption certificate management, and global VAT/GST/sales tax compliance platform for complex ERP and omnichannel commerce architectures. | ~$600M+ annual revenue (Vertex Inc., NASDAQ: VERX) | **$5,000/year** (baseline entry estimate for smaller implementations; scales with transaction volume) | No free trial or free tier; requires sales-led demonstration or Proof of Concept (PoC). |
| **[TaxJar (by Stripe)](https://taxjar.com)** | Automated sales tax calculation, economic nexus tracking, multi-channel transaction aggregation, and AutoFile return submission for e-commerce and cloud platforms. | **$850M–$900M** acquisition by Stripe (Stripe ~$70B+ valuation) | **$39/month** (Starter, up to 200 orders/month); **$99/month** (Professional, up to 200 orders/API calls) | **30-day free trial** (no credit card required; imports last 60 days of sales data for nexus insights). |
| **[Anrok](https://anrok.com)** | Global sales tax, VAT, and GST compliance platform purpose-built for SaaS, digital goods, and usage-based software companies tracking economic nexus worldwide. | **$525M** valuation (Series C, Oct 2025) | **$100/market/month** or **$499/month** (Starter for startups <$5M ARR) | No permanent free tier; early-stage exposure monitoring / demo available via sales. |
| **[Sovos](https://sovos.com)** | Global tax compliance and continuous transaction control (CTC) e-invoicing platform supporting real-time government mandates, VAT reporting, and 1099/withholding filings. | ~$350M–$500M+ est. ARR (private equity backed by Hg) | **$15,000–$25,000+/year** (standard business deployments; scales with jurisdictions and volume) | No free trial or freemium tier; evaluation via sales-led demo and custom PoC. |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Workflow automation engine for orchestrating economic nexus threshold alerts, VIES/GSTIN taxpayer verification webhooks, and automated ERP-to-workpaper syncs.

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** [![GitHub_Stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=social&color=white)](https://github.com/PaddlePaddle/PaddleOCR/stargazers)  
  Multilingual OCR toolkit for extracting tax registration IDs, HSN/SAC codes, and VAT/GST line-item amounts from scanned supplier invoices.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source BI workspace for building live nexus threshold trackers, effective tax rate (ETR) bridges, and multi-entity VAT/GST reconciliation dashboards.

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub_Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source relational spreadsheet-database workspace ideal for collaborative ASC 740 tax provision workpapers, transfer pricing matrices, and filing calendars.

- **[Odoo (Accounting & Global Fiscal Localizations)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite featuring 100+ country-specific fiscal localizations, automated tax grids, SAF-T/PEPPOL e-invoicing, and multi-entity consolidation.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Self-hosted BI and analytics platform for querying ERP tax ledgers, monitoring jurisdictional thresholds, and sharing audit-ready tax dashboards.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Self-hosted OCR document management system using Tesseract and ML auto-tagging to archive tax notices, exemption certificates, VAT invoices, and audit trails.

- **[ERPNext (Frappe Accounting & Regional Tax Localizations)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source ERP providing multi-company tax templates, automated Indian GST/TDS/TCS & e-waybill/e-invoice compliance, EU VAT MOSS, and auditable tax ledgers.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source identity and access management for enforcing strict SSO and role-based access control over sensitive corporate tax filings and legal entity data.

- **[OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF)** [![GitHub_Stars](https://img.shields.io/github/stars/ocrmypdf/OCRmyPDF?style=social&color=white)](https://github.com/ocrmypdf/OCRmyPDF/stargazers)  
  Adds searchable OCR text layers to scanned PDF tax returns, statutory notices, and exemption certificates for long-term compliance archiving.

- **[dbt (Data Build Tool)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Version-controlled, tested SQL transformation framework for reconciling ERP trial balances into auditable ASC 740 / IAS 12 tax provision workpapers.

- **[Grist](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Open-source relational spreadsheet-database combining Python formulas with granular permissions for structured tax provision and CbCR workpapers.

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers)  
  Open-source invoicing, expense, and tax-rate management platform supporting multi-tax-rate line items, client tax IDs, and automated recurring billing.

- **[Akaunting](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software supporting compound tax rates, VAT/GST summaries, multi-currency reporting, and localized tax compliance apps.

- **[Crater](https://github.com/crater-invoice/crater)** [![GitHub_Stars](https://img.shields.io/github/stars/crater-invoice/crater?style=social&color=white)](https://github.com/crater-invoice/crater/stargazers)  
  Self-hosted open-source invoicing and tax-reporting app with configurable compound taxes, multi-currency support, and detailed tax summary reports.

- **[Dolibarr ERP & CRM](https://github.com/Dolibarr/dolibarr)** [![GitHub_Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers)  
  Lightweight, modular open-source ERP with built-in multi-rate VAT/sales tax management, reverse-charge rules, tax payment tracking, and SAF-T/FEC audit exports.

- **[Beancount](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Plain-text, Git-versioned double-entry accounting system favored by technical controllers for deterministic, auditable tax workpapers and programmatic trial-balance verification.

- **[hledger](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Fast, plain-text double-entry accounting tool for generating reproducible balance sheets, income statements, and tax-lot audit trails.

- **[Bigcapital](https://github.com/bigcapitalhq/bigcapital)** [![GitHub_Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers)  
  Open-source core accounting and financial reporting software with automated tax rate tracking, general ledger audit trails, and multi-currency support.

- **[iDempiere](https://github.com/idempiere/idempiere)** [![GitHub_Stars](https://img.shields.io/github/stars/idempiere/idempiere?style=social&color=white)](https://github.com/idempiere/idempiere/stargazers)  
  Enterprise-grade open-source ERP/CRM/SCM suite supporting multi-organization tax hierarchies, withholding tax rules, landed cost duties, and auditable financial statements.

- **[Tax-Calculator (PSLmodels)](https://github.com/PSLmodels/Tax-Calculator)** [![GitHub_Stars](https://img.shields.io/github/stars/PSLmodels/Tax-Calculator?style=social&color=white)](https://github.com/PSLmodels/Tax-Calculator/stargazers)  
  Open-source Python tax simulation and modeling engine enabling quantitative tax scenario testing, effective tax rate (ETR) modeling, and policy impact analysis.

- **[Invopop (GOBL — Go Business Language)](https://github.com/invopop/gobl)** [![GitHub_Stars](https://img.shields.io/github/stars/invopop/gobl?style=social&color=white)](https://github.com/invopop/gobl/stargazers)  
  Open-source Go library and schema engine for building, validating, signing, and converting structured digital tax invoices across global e-invoicing regimes (PEPPOL, Facturae, CFDI, ZATCA).

- **[OpenFisca](https://github.com/openfisca/openfisca-core)** [![GitHub_Stars](https://img.shields.io/github/stars/openfisca/openfisca-core?style=social&color=white)](https://github.com/openfisca/openfisca-core/stargazers)  
  Versatile open-source rules engine allowing enterprises, researchers, and governments to model corporate and statutory tax legislation as version-controlled, testable Python code.

- **[Tryton](https://github.com/tryton/tryton)** [![GitHub_Stars](https://img.shields.io/github/stars/tryton/tryton?style=social&color=white)](https://github.com/tryton/tryton/stargazers)  
  Three-tier open-source enterprise platform offering strict double-entry general ledger accounting, multi-jurisdiction tax rules, reverse-charge VAT, and statutory tax reports.

- **[phive (Peppol & XRechnung Validators)](https://github.com/phax/phive)** [![GitHub_Stars](https://img.shields.io/github/stars/phax/phive?style=social&color=white)](https://github.com/phax/phive/stargazers)  
  Open-source Java validation engine verifying UBL, CII, PEPPOL BIS, and EN 16931 electronic tax invoices against official Schematron and XSD government rules.

**Frameworks for building custom systems**: Combine **ERPNext / Odoo** (multi-entity general ledger & indirect tax engine), **Invopop GOBL** (structured e-invoicing), **dbt + Grist** (reconciled ASC 740 / CbCR tax workpapers), **Paperless-ngx** (exemption certificate & audit vault), and **Apache Superset / Metabase** (nexus & ETR analytics) for a transparent, sovereign Corporate Tax & Compliance stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Corporate-Tax-Compliance-Reporting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Corporate-Tax-Compliance-Reporting&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Corporate Tax & Compliance Reporting**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own compliance stack
- 📢 **Share** it with your finance, tax, and engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, free trial terms, and company valuations are subject to change; always verify directly with the vendor.
