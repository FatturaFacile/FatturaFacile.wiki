# FatturaFacile Documentation Wiki

Welcome to the official technical architecture and engineering wiki for **FatturaFacile** — an enterprise-grade, multi-platform invoicing, ERP, and business management ecosystem engineered for cross-border operations between **Italy (IT)** and **Switzerland (CH)**.

---

## 🧭 Navigation & Overview

This wiki provides high-level architectural blueprints, module breakdowns, development workflows, and contribution standards for software engineers, DevOps practitioners, and systems architects working across the FatturaFacile repository ecosystem.

| Section | Document | Description |
| :--- | :--- | :--- |
| **01. Master Overview** | [Home](file:///C:/dev/fattura-facile/wiki/Home.md) | Ecosystem vision, core pillars, tech stack summary, and licensing model. |
| **02. System Architecture** | [Architecture](file:///C:/dev/fattura-facile/wiki/Architecture.md) | Clean Architecture, CQRS, SOLID, cross-border fiscal engines, and distributed communication patterns. |
| **03. Ecosystem & Repositories** | [Ecosystem](file:///C:/dev/fattura-facile/wiki/Ecosystem.md) | In-depth breakdown of `desktop`, `mobile`, `web-api`, `web-frontend`, `website`, and `FatturaFacile` core. |
| **04. Workflows & CI/CD** | [Workflows-And-CI-CD](file:///C:/dev/fattura-facile/wiki/Workflows-And-CI-CD.md) | Branching models, Git workflows, PR review gates, automated test execution, and deployment pipelines. |
| **05. Contribution Guidelines** | [Contributing](file:///C:/dev/fattura-facile/wiki/Contributing.md) | Engineering standards, issue filing protocols, PR submission checklists, and community norms. |
| **06. Configuration & Environments** | [Configuration-And-Environments](Configuration-And-Environments) | Environments (prod/demo, dev, local), release by tags, pipelines, images, secret names, server layout. |

---

## 🎯 Project Goals & Vision

1. **Dual-Jurisdiction Native Compliance**:
   - **Italy (IT)**: Full compatibility with Agenzia delle Entrate **SDI FatturaPA v1.2.x** electronic invoicing (B2B, B2G, Split Payment, Reverse Charge), Italian fiscal registers (*Registratore Telematico*), Transport Documents (*DDT*), and D.Lgs. 66/2003 labor rest compliance.
   - **Switzerland (CH)**: Full implementation of **SIX Group Swiss QR-Bill (QR-Rechnung)** standards, recursive Modulo 10 check digit algorithms for 27-digit SCOR structured references, Swiss QR-IBAN validations, 0.05 CHF deterministic cash rounding, and Swiss Labour Act (*ArG / OLL 1*) compliance.

2. **Decoupled Multi-Platform Coexistence**:
   - Providing native offline-first Windows desktop capabilities via .NET 11 and WPF.
   - Delivering responsive, modern, multi-user web ERP portals powered by Laravel 11/12 and Filament / Angular.
   - Enabling field service mobility and on-the-go billing via cross-platform Flutter/Dart apps.
   - Maintaining high-visibility public portals and zero-build static showcase hubs.

3. **Data Sovereignty & Local-First Philosophy**:
   - Zero-server, zero-lock-in standalone operational mode using SQLite for portable USB deployment and air-gapped workstations.
   - Seamless scale-out to cloud environments backed by PostgreSQL, MySQL, and distributed caching infrastructures.

---

## 💻 Technology Stack Matrix

```mermaid
graph TD
    classDef client fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0369a1;
    classDef service fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#92400e;
    classDef data fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#166534;

    subgraph Presentation ["Presentation & Client Applications"]
        D[Desktop: .NET 11 / WPF / DevExpress]:::client
        M[Mobile: Flutter / Dart]:::client
        WF[Web Frontend: Angular 22 / NG-ZORRO]:::client
        WS[Website: Astro / Tailwind / Static]:::client
    end

    subgraph ServiceLayer ["Application & API Services"]
        WA[Web API: Laravel 11/12, Filament, PHP 8.3/8.5]:::service
        MS[Message & Notification Services: Telegram / Webhooks]:::service
    end

    subgraph Storage ["Persistence & Data Isolation"]
        DB1[(SQLite: Desktop Local-First)]:::data
        DB2[(PostgreSQL / MySQL: Multi-Tenant Cloud)]:::data
    end

    D --> DB1
    D -.->|Sync / API| WA
    M -->|REST API| WA
    WF -->|REST API| WA
    WA --> DB2
    WA --> MS
```

| Layer / Component | Technology | Version / Spec | Primary Architectural Responsibility |
| :--- | :--- | :--- | :--- |
| **Desktop Client** | C# / WPF / DevExpress | .NET 11 | Rich client ERP, offline-first USB execution, hardware integrations. |
| **Mobile App** | Dart / Flutter | Flutter 3.13+ / Dart 3.x | Field operations, digital receipt capture, technician work orders (*Rapportini*). |
| **Web API & Admin** | PHP / Laravel / Filament | PHP 8.3/8.5, Laravel 11/12 | Multi-tenant RESTful backend, Filament admin panels, background queues. |
| **Web Frontend** | Angular / TypeScript | Angular 22, NG-ZORRO | Cloud enterprise web ERP client, state management via NgRx signals. |
| **Showcase Website** | Astro / HTML5 / Tailwind | Node 20+, Astro / Tailwind CSS | Public documentation, multilingual institutional portal (`fatturafacile.eu`). |
| **Persistence** | SQLite / PostgreSQL / MySQL | Relational SQL | Dual persistence: Local embedded database & isolated cloud multi-tenancy. |

---

## 📜 Licensing & Open Governance

All repositories and packages in the FatturaFacile ecosystem are published and maintained under the **MIT License**.

```text
MIT License

Copyright (c) 2026 FatturaFacile Project Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

- **Open Source Guarantee**: No proprietary lock-in, open API specifications, community-driven governance.
- **Enterprise Friendly**: Fully usable for internal commercial deployments, customizations, and white-label distributions subject to MIT attribution.
