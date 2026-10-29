# System Architecture & Design Principles

The **FatturaFacile** platform is engineered using modern enterprise software patterns designed to maximize testability, maintain strict domain boundaries, and guarantee multi-tenant data isolation across divergent operating platforms.

---

## 🏛 Core Architectural Principles

```mermaid
graph TD
    subgraph DomainLayer ["Domain Layer (Zero External Dependencies)"]
        E[Entities & Aggregate Roots]
        VO[Value Objects: Money, VatNumber, FiscalCode, QrIban]
        DE[Domain Events]
        IR[Repository Interfaces & Specifications]
    end

    subgraph ApplicationLayer ["Application Layer (CQRS Orchestration)"]
        CMD[Commands & Handlers]
        QRY[Queries & Projections]
        MED[MediatR / Command Bus Pipelines]
        BEH[Cross-Cutting: Logging, Tenancy, Validation, Transaction]
    end

    subgraph InfrastructureLayer ["Infrastructure & Persistence Layer"]
        EF[EF Core / Eloquent ORM]
        DB[(SQLite / PostgreSQL / MySQL)]
        EX[Fiscal Exporters: SDI XML, Swiss QR-Bill, ISO 20022]
        SEC[Auth, PBKDF2/SHA-512, Tenant Filters]
    end

    subgraph PresentationLayer ["Presentation & API Layer"]
        WPF[WPF Shell & DevExpress Modules]
        API[Laravel REST API Controllers]
        ANG[Angular 22 Client Views & Signals]
        FLT[Flutter Mobile Widgets]
    end

    PresentationLayer --> ApplicationLayer
    ApplicationLayer --> DomainLayer
    InfrastructureLayer --> ApplicationLayer
    InfrastructureLayer --> DomainLayer
```

### 1. Clean Architecture (Hexagonal / Onion)
* **Domain Layer**: The innermost nucleus of the system. Contains core enterprise business logic, rich entities, invariants, and Value Objects. Completely devoid of frameworks, UI references, or external IO libraries.
* **Application Layer**: Contains application-specific business rules, command/query handlers, DTO definitions, and interface contracts. It coordinates domain operations without direct knowledge of storage mechanisms.
* **Infrastructure Layer**: Implements technical details: EF Core / Eloquent database persistence, external banking integrations (ISO 20022 `pain.001`, `camt.053`), file storage, PDF generation, and mail services.
* **Presentation Layer**: UI hosts and endpoints (WPF desktop, Angular frontend, Flutter mobile, Laravel HTTP controllers) translating user gestures and network requests into application commands.

### 2. CQRS (Command Query Responsibility Segregation)
Read and write paths are decoupled to enforce predictable state transitions and enable high-speed data querying:
* **Commands**: Represent intent to alter state (`CreateInvoiceCommand`, `RecordTimeAttendanceCommand`). Dispatched via strict mediator pipelines; executed within atomic database transactions with validation rules (FluentValidation / Laravel FormRequests).
* **Queries**: Specialized queries returning tailor-made DTOs or projections (`GetClientLedgerSummaryQuery`, `GetSwissQrBillViewQuery`) bypassing aggregate overhead for fast read performance.

### 3. SOLID & Domain-Driven Design (DDD)
* **Ubiquitous Language**: Standardized cross-border terminology throughout codebases (e.g., `PartitaIVA`, `CodiceDestinatario`, `QrIban`, `ScorReference`, `Ddt`, `Frontaliere`).
* **Aggregate Roots & Value Objects**: Immutable structures encapsulating validation logic (`Money` handling Swiss 0.05 CHF rounding, `VatNumber` enforcing IT checksums / CH UID format).
* **Dependency Inversion**: Core components depend exclusively on abstract contracts, allowing easy replacement of infrastructure providers (e.g. swapping SQLite for PostgreSQL, or Mock printers for hardware POS registers).

---

## 🌐 Cross-Border Fiscal & Regulatory Engines

FatturaFacile bridges the gap between Italian and Swiss legal accounting requirements within unified domain models:

```mermaid
flowchart LR
    Inv[Invoice Entity] --> Engine{Fiscal Rule Engine}
    
    subgraph Italy ["Italian Jurisdiction (IT)"]
        Engine -->|IT Jurisdiction| IT_SDI[SDI FatturaPA 1.2.x XML]
        Engine -->|IT Tax| IT_VAT[Split Payment / Reverse Charge N6.x]
        Engine -->|IT Logistics| IT_DDT[DDT Documento di Trasporto]
        Engine -->|IT Labor| IT_LBR[D.Lgs. 66/2003 Rest Monitoring]
    end

    subgraph Switzerland ["Swiss Jurisdiction (CH)"]
        Engine -->|CH Jurisdiction| CH_QR[SIX Swiss QR-Bill Generator]
        Engine -->|CH Ref| CH_SCOR[27-Digit Modulo 10 SCOR Reference]
        Engine -->|CH Cash| CH_RND[0.05 CHF Cash Rounding Rule]
        Engine -->|CH Labor| CH_LBR[ArG / OLL 1 Weekly Limits 45h/50h]
    end
```

### Jurisdiction Matrix

| Feature | Italian Jurisdiction (IT) | Swiss Jurisdiction (CH) |
| :--- | :--- | :--- |
| **Tax ID / Identification** | Partita IVA (11 digits, Luhn check), Codice Fiscale (16 chars) | Enterprise Identification Number (UID/IDI: `CHE-xxx.xxx.xxx`) |
| **E-Invoicing Delivery** | Sistema di Interscambio (SDI) XML format (`FPR12` / `FPA12`) | Swiss QR-Bill (QR-Rechnung) with embedded Swiss QR Code |
| **Banking / Structured Ref** | Ri.Ba., SEPA direct debit, Italian CBI formats | QR-IBAN (IID 30000–31999) + 27-digit SCOR Modulo 10 reference |
| **Treasury & Statements** | Italian CBI statement parsing, ISO 20022 `camt.053` | ISO 20022 `pain.001` credit transfer, `camt.053` / `camt.054` |
| **Currency & Rounding** | EUR (€), standard mathematical rounding (2 decimals) | CHF, standard 2 decimals with **0.05 CHF deterministic cash rounding** |
| **Transport & Logistics** | Transport Document (*DDT / Documento di Trasporto*) | Waybill, International CMR, HS / TARIC Customs Declarations |
| **Labor Standards** | Legislative Decree **D.Lgs. 66/2003** (min 11h consecutive rest) | Swiss Labour Act **ArG / OLL 1** (45h/50h weekly limits, break rules) |

---

## 🔒 Multi-Tenancy & Data Isolation

The architecture enforces strict data isolation between companies and cross-border subsidiaries:

1. **Database-Level Query Scoping**:
   - In **.NET / EF Core (Desktop)**: Entity configurations leverage `HasQueryFilter(e => e.TenantId == _currentTenantId)`.
   - In **Laravel (Web API)**: Global scope `TenantScope` applied automatically via the `BelongsToTenant` trait.
2. **Context Resolution**:
   - Web API resolves tenancy through the `X-Tenant-ID` header combined with authenticated user access token grants.
   - Desktop application manages tenant context via `IUserStateService` tied to local session settings.
3. **Auditability & Privacy**:
   - Audit trail tracking model mutations, logins, and permission changes compliant with EU GDPR (EU 2016/679) and Swiss revised FADP / nLPD.

---

## 📡 Cross-Module Communication Patterns

```mermaid
sequenceDiagram
    autonumber
    actor User as Field Worker
    participant Mobile as Mobile / Desktop App
    participant WebAPI as Web API (Laravel)
    participant DB as Cloud DB (PostgreSQL)
    participant Worker as Background Queue / Jobs
    participant Bank as Banking / SDI External Systems

    User->>Mobile: Record On-Site Work Order (Rapportino)
    Mobile->>Mobile: Validate Client, Signature & GPS locally
    alt Offline Mode
        Mobile->>Mobile: Persist to local SQLite / Cache
    else Online Mode
        Mobile->>WebAPI: POST /api/v1/field-service/tickets/{id}/work-orders (JWT + Tenant)
        WebAPI->>WebAPI: Verify RBAC & Tenant Scope
        WebAPI->>DB: Atomic INSERT inside Transaction
        WebAPI->>Worker: Dispatch InvoiceGenerationJob
        WebAPI-->>Mobile: 201 Created (WorkOrder DTO)
        Worker->>DB: Query Aggregates & Items
        Worker->>Worker: Compile SDI FatturaPA XML & Swiss QR-Bill SVG
        Worker->>Bank: Queue ISO 20022 pain.001 payment instructions
    end
```

* **Client to API**: RESTful JSON endpoints secured via Bearer tokens (Laravel Sanctum). Every request enforces tenant context and role permissions.
* **Offline-First Synchronization**: Desktop and Mobile modules operate autonomously against local SQLite storage, synchronizing with the central API when network connectivity is established.
* **Asynchronous Jobs**: Heavy operations (XML schema validation, PDF generation, mass ISO 20022 parsing, external notification webhooks) are offloaded to asynchronous background queues.

---

*Related Documentation:*
* [Home Overview](file:///C:/dev/fattura-facile/wiki/Home.md)
* [Ecosystem & Repositories](file:///C:/dev/fattura-facile/wiki/Ecosystem.md)
* [Workflows & CI/CD Pipelines](file:///C:/dev/fattura-facile/wiki/Workflows-And-CI-CD.md)
