# Ecosystem & Repository Breakdown

The **FatturaFacile** multi-module workspace consists of decoupled, specialized projects targeting specific deployment tiers and customer use cases. Below is the technical breakdown of each repository and folder within the workspace root.

---

## 🗺 System Repository Map

```mermaid
graph LR
    subgraph Core ["Core Domain Standards"]
        FF[FatturaFacile<br/><i>Parent Repo & Shared Standards</i>]
    end

    subgraph Clients ["Frontends & Clients"]
        DT[desktop<br/><i>.NET 11 / WPF Desktop ERP</i>]
        MB[mobile<br/><i>Flutter / Dart Mobile App</i>]
        WF[web-frontend<br/><i>Angular 22 Cloud Client</i>]
        WS[website<br/><i>Astro / Static Institutional Portal</i>]
    end

    subgraph Backend ["Backend & APIs"]
        WA[web-api<br/><i>Laravel 11+ / Filament Cloud API</i>]
    end

    FF -.->|Enforces Standards| DT
    FF -.->|Enforces Standards| MB
    FF -.->|Enforces Standards| WA
    FF -.->|Enforces Standards| WF
    FF -.->|Enforces Standards| WS

    DT -.->|Optional Sync| WA
    MB -->|RESTful Consumption| WA
    WF -->|RESTful Consumption| WA
    WS -.->|Links / Showcase| WF
```

---

## 1. `desktop` — Windows Desktop ERP Suite

* **Path**: `/desktop`
* **Technology Stack**: C# 13, .NET 11, WPF, DevExpress MVVM, Entity Framework Core 9/11, SQLite.
* **Architecture**: Clean Architecture + DDD with 8 source projects:
  - `FatturaFacile`: WinExe shell, generic host (`AppHost`), JIT compilation profile, dock layout management (`DXSerializer`).
  - `FatturaFacile.Domain`: Pure domain models, Aggregate Roots, Value Objects (`Money`, `FiscalCode`, `QrIban`, `Address`), zero external references.
  - `FatturaFacile.Application`: CQRS pipeline using MediatR (`Logging` -> `Tenant` -> `Validation` -> `Transaction`), AutoMapper profiles.
  - `FatturaFacile.Infrastructure`: EF Core SQLite persistence, tenant query filters, PBKDF2/SHA-512 authentication, FatturaPA XML builder, Swiss QR-Bill SVG generation, ISO 20022 (`pain.001`, `camt.053`).
  - `FatturaFacile.Wpf.Common`: Dynamic `{loc:Translate Key}` extensions, DevExpress theme engine, navigation interfaces.
  - `FatturaFacile.Wpf.Modules`: User interfaces for 17 business domains (CRM, Sales, Tire Hotel, Time Tracking, etc.).
  - `FatturaFacile.Wpf.Reporting`: DevExpress XtraReports designer and viewer for invoices, transport documents, and QR-Bill slips.
  - `FatturaFacile.Wpf.AI`: AI integration using Semantic Kernel & Azure OpenAI for DevExpress Chat and smart document parsing.
* **Core Responsibilities**:
  - Offline-first desktop ERP engineered for high throughput, local USB stick execution, and hardware interfacing (label printers, barcode scanners, card readers).

---

## 2. `web-api` — Enterprise Cloud API & Backoffice

* **Path**: `/web-api`
* **Technology Stack**: PHP 8.3 / 8.5, Laravel 11+ / 12+, Filament Admin Panel, SQLite / PostgreSQL / MySQL.
* **Architecture**: Multi-tenant RESTful API and backoffice administration:
  - Global tenant scoping (`TenantScope` via `BelongsToTenant` trait).
  - Cross-border fiscal engine:
    - **Italy**: SDI FatturaPA XML v1.2.x builder supporting B2B/B2G (`FPR12`/`FPA12`), Split Payment, and Reverse Charge.
    - **Switzerland**: QR-Bill generator compliant with SIX Swiss Payment Standards v2.2, 27-digit SCOR reference calculator, and 0.05 CHF cash rounding.
  - Treasury & Banking: ISO 20022 SEPA/Swiss `pain.001` credit transfer generation, `camt.053` bank statement parsing, Italian CBI reconciliation.
  - Labor Compliance: D.Lgs. 66/2003 rest tracking and Swiss ArG/OLL 1 weekly work limit enforcement.
* **Core Responsibilities**:
  - Central data store, multi-tenant authentication, automated background queue processing, webhooks, and REST endpoints consumed by client applications.

---

## 3. `web-frontend` — Angular Enterprise Web ERP

* **Path**: `/web-frontend`
* **Technology Stack**: Angular 22, TypeScript, NG-ZORRO (Ant Design UI), FontAwesome 6 Free, `@ngrx/signals`.
* **Architecture**: Clean Architecture with modular domain separation:
  - Modular enterprise layout: Multi-level collapsible sidebar, header with instantaneous entity/jurisdiction switching (IT vs. CH), dual-currency selector (EUR / CHF), and quad-lingual support (`IT`, `DE`, `FR`, `EN`).
  - Implements rich interfaces across all 17 ERP domains:
    - `/dashboard`: Real-time KPI summaries.
    - `/sales/qr-bill`: Interactive Swiss QR-Bill generator with deterministic 0.05 CHF cash rounding, 27-digit SCOR validator, and Swiss Cross payment slip renderer.
    - `/time-attendance`: Virtual clock-in/out terminal, Swiss ArG 45h/50h statutory limit gauge, and Italian D.Lgs. 66/2003 rest monitoring.
    - `/automotive/tire-hotel`: Tire storage management, rack locations, and tread depth tracking.
  - Autonomous offline Demo Mock Engine allowing instant execution without requiring live API servers.
* **Core Responsibilities**:
  - Cloud-accessible web ERP interface enabling cross-border teams to collaborate in real time from any modern browser.

---

## 4. `mobile` — Flutter Cross-Platform Companion

* **Path**: `/mobile`
* **Technology Stack**: Flutter (SDK `>=3.13.5`), Dart 3.x, Material Design 3, iOS Cupertino styling.
* **Architecture**: Clean Architecture & Feature-Driven Design:
  - Presentation Layer: Responsive widgets adapting to iOS and Android design guidelines.
  - Reactive State Management: Isolated domain rules and decoupled platform view rendering.
  - Data & Domain Abstraction: Decoupled repository patterns and service layers facilitating API communication, persistent caching, and offline support.
* **Core Responsibilities**:
  - Mobile companion app for on-site technicians, delivery drivers, and travelling professionals:
    - Receipt & expense photo scanning.
    - Field service work orders (*Rapportini*) with digital customer signatures.
    - On-the-spot Swiss QR-Bill and invoice creation.
    - GPS geofenced clock-in/out for time & attendance tracking.

---

## 5. `website` — Official Showcase & Documentation

* **Path**: `/website`
* **Technology Stack**: Astro, HTML5, Tailwind CSS, TypeScript, Vanilla JavaScript.
* **Architecture**: Zero-build static architecture delivering sub-second page loads and near-perfect Lighthouse scores:
  - Reactive client-side internationalization (`EN`, `IT`, `FR`, `DE`).
  - Adaptive Dark/Light theme switching synchronized with system color schemes.
  - Complete SEO and schema tags (`SoftwareApplication` JSON-LD), Open Graph metadata, and canonical links.
  - Interactive compliance modal detailing EU GDPR (EU 2016/679) and Swiss revised FADP/nLPD privacy principles.
* **Core Responsibilities**:
  - Official public landing page and documentation portal ([fatturafacile.eu](https://fatturafacile.eu)).

---

## 6. `FatturaFacile` — Core Organization & Governance

* **Path**: `/FatturaFacile`
* **Technology Stack**: GitHub configuration, Markdown specifications, Dependabot, Telegram webhooks.
* **Core Responsibilities**:
  - Master organization anchor containing project-wide governance policies, global security disclosures (`SECURITY.md`), issue templates, Copilot guidelines, and shared community notification pipelines.

---

## 📊 Cross-Repository Feature & Tech Matrix

| Repository | Primary Language | Framework | Target Runtime | Offline-First | Multi-Tenant | Primary Use Case |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **`desktop`** | C# 13 | .NET 11, WPF | Windows 10/11 | ✅ Yes (SQLite) | ✅ Yes | Heavy ERP, high volume, local hardware, USB portability. |
| **`web-api`** | PHP 8.3/8.5 | Laravel 11/12 | Linux / Cloud / Docker | ❌ No | ✅ Yes | Central cloud backend, multi-tenant API, queues. |
| **`web-frontend`** | TypeScript | Angular 22 | Browser / Cloud | ✅ Demo Mode | ✅ Yes | Multi-user cloud web ERP client. |
| **`mobile`** | Dart | Flutter 3.x | iOS & Android | ✅ Yes (Local Cache) | ✅ Yes | Mobile field operations, quick billing, rapportini. |
| **`website`** | TypeScript / JS | Astro / Tailwind | Static Web / CDN | ✅ Yes (PWA/Static) | ❌ N/A | Public marketing, showcase, and documentation. |
| **`FatturaFacile`**| Markdown / YAML| N/A | GitHub Org | ❌ N/A | ❌ N/A | Global policies, release coordination, governance. |

---

*Related Documentation:*
* [Home Overview](file:///C:/dev/fattura-facile/wiki/Home.md)
* [System Architecture](file:///C:/dev/fattura-facile/wiki/Architecture.md)
* [Workflows & CI/CD Pipelines](file:///C:/dev/fattura-facile/wiki/Workflows-And-CI-CD.md)
