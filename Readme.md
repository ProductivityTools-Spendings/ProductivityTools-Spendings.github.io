# ProductivityTools Spendings (Family Expenses)

**ProductivityTools Spendings** is a personal and family expense tracking platform that automatically ingests bank and e-commerce e-mail notifications, reconciles bank statements, enriches and categorizes transactions, and presents desktop and mobile financial reports.

---

## High-Level Architecture

```mermaid
flowchart LR
    subgraph Sources["External Data Sources"]
        GmailMBank["Gmail (mBank notifications)"]
        GmailAllegro["Gmail (Allegro notifications)"]
        Statements["mBank HTML Statements"]
        NBP["NBP Exchange Rates API"]
    end

    subgraph Ingestion["Ingestion Layer (Google Apps Script)"]
        MBankScript["ProductivityTools.Spendings.mBank<br/>(scheduled trigger + manual Web App)"]
        AllegroScript["ProductivityTools.Spendings.Allegro<br/>(scheduled trigger + manual Web App)"]
    end

    subgraph Backend["Backend & Storage"]
        API["ProductivityTools.Spendings.WebApi<br/>(Java 21 / Spring Boot 4)"]
        DB[("PostgreSQL<br/>(Flyway-managed schema)")]
    end

    subgraph Auth["Identity"]
        FirebaseAuth["Firebase Authentication<br/>(Google Sign-In / JWT)"]
    end

    subgraph Frontend["Frontend"]
        WebApp["ProductivityTools.Spendings.WebApp<br/>(Angular 21 on Firebase Hosting)"]
    end

    GmailMBank --> MBankScript
    GmailAllegro --> AllegroScript

    MBankScript -->|"POST /api/emails/raw<br/>(ISO-8859-2 → UTF-8)"| API
    AllegroScript -->|"POST /api/allegro/emails/raw"| API
    Statements -->|"Upload via WebApp"| API
    NBP -->|"D-1 FX rates"| API

    API <--> DB
    WebApp <-->|"HTTPS + Bearer JWT"| API
    WebApp <--> FirebaseAuth
    API -.->|"JWT verification"| FirebaseAuth
    WebApp -.->|"Manual trigger (doGet)"| MBankScript
    WebApp -.->|"Manual trigger (doGet)"| AllegroScript
```

---

## Repositories

| Repository | Role | Tech Stack | Status |
|---|---|---|---|
| [ProductivityTools.Spendings.WebApp](https://github.com/ProductivityTools-Spendings/ProductivityTools.Spendings.WebApp) | Desktop & mobile UI for transactions, reports, statement reconciliation, and configuration | Angular 21, TypeScript, Vitest, Firebase Hosting | Active |
| [ProductivityTools.Spendings.WebApi](https://github.com/ProductivityTools-Spendings/ProductivityTools.Spendings.WebApi) | Core REST API, HTML parsers, enrichment pipelines, statement reconciliation, and reporting | Java 21, Spring Boot 4, PostgreSQL, Flyway, Jsoup | Active |
| [ProductivityTools.Spendings.mBank](https://github.com/ProductivityTools-Spendings/ProductivityTools.Spendings.mBank) | Gmail → WebApi importer for mBank HTML notification attachments | Google Apps Script (`clasp`) | Active |
| [ProductivityTools.Spendings.Allegro](https://github.com/ProductivityTools-Spendings/ProductivityTools.Spendings.Allegro) | Gmail → WebApi importer for Allegro purchase, refund, and withdrawal e-mails | Google Apps Script (`clasp`) | Active |
| [ProductivityTools.Spendings.AllTransactions](https://github.com/ProductivityTools-Spendings/ProductivityTools.Spendings.AllTransactions) | Legacy Google Sheets aggregation script | Google Apps Script | Deprecated / Archived |

---

## End-to-End Data Flow

### 1. E-mail Ingestion (Gmail → WebApi)
- **mBank notifications** (`ProductivityTools.Spendings.mBank`) and **Allegro notifications** (`ProductivityTools.Spendings.Allegro`) run as Google Apps Script projects on time-driven triggers and can also be triggered on demand via owner-only Apps Script Web App endpoints (`doGet`) from the frontend.
- Messages are forwarded **chronologically (oldest first)** and fail-fast on errors to preserve ordering. Once accepted by the API, threads are labelled and archived in Gmail.
- mBank attachments are decoded using their declared HTML charset (`ISO-8859-2` → UTF-8) before submission.
- Raw HTML payloads are stored idempotently (deduplicated by `message_id`), and individual mBank raw e-mails can be deleted from the UI (cascading derived records) if a clean re-import is ever needed.

### 2. Parsing & Normalization
- **mBank parser** extracts three distinct record types from each notification attachment:
  - Bank transactions (`spendings` + `spending_details`)
  - Account balance snapshots (`account_balances`)
  - Card pre-authorizations (`card_authorizations`)
- **Allegro parser** extracts orders, individual purchased items, refunds, and contract withdrawals.

### 3. Enrichment & Categorization
- **Currency conversion:** Foreign-currency transactions are converted to PLN using NBP D-1 exchange rates.
- **Account & category mapping:** Transactions are matched against user-configured account dictionaries, name-to-category mappings, and account-based category rules. Categories can be organized into colored category groups.
- **Cross-linking:**
  - Card pre-authorizations are matched to settled card bookings.
  - Allegro orders are linked to corresponding bank charges so individual purchased items are visible directly on a transaction.
  - Duplicate transactions and expense/refund pairs can be detected and linked.

### 4. Bank Statement Reconciliation
- Monthly mBank HTML statements can be uploaded through the WebApp to cross-check e-mail-derived transactions.
- A multi-pass reconciliation engine matches operations by exact/shifted dates, amounts, accounts, and titles, surfacing unmatched or candidate operations so the user can link, import, or ignore them.

### 5. Analytics & Reporting
- **Desktop (`/reports`):** Cumulative daily spending vs. previous month with linear end-of-month forecast, data hygiene counters, category × month pivot table and stacked bar chart (by category or group), category share donut, 12-month moving annual total (MAT), and recurring payment detection.
- **Mobile (`/m/reports`, lazy-loaded):** Phone-optimized monthly cumulative spending donut with legend, plus a sliding 3-month stacked bar chart by category/group with swipe/button navigation and interactive category filter chips.

---

## Authentication & Security Model

- **User-facing API endpoints** require a valid **Firebase Authentication ID token** (`Authorization: Bearer <token>`), validated by Spring Security's OAuth2 Resource Server against the configured Firebase project and an allow-list of verified user e-mails.
- **Manual Apps Script triggers** are deployed as owner-only Google Apps Script Web Apps.
- **Secrets and environment configuration** (database credentials, Firebase settings, allowed e-mails, CORS origins) are injected exclusively via environment variables / CI secrets and are not stored in source control.

---

## Deployment & Multi-Environment Setup

- **Frontend:** Built and deployed automatically to **Firebase Hosting** via GitHub Actions on pushes to `main` (running unit tests and a production Angular build first).
- **Backend:** Built with Gradle and deployed via GitHub Actions across primary cloud infrastructure and self-hosted backup Linux nodes running behind a reverse proxy, each backed by PostgreSQL with automated Flyway migrations and scheduled database backups.
- **Runtime Environment Switching:** The WebApp status bar allows switching between configured backend environments at runtime (persisted per browser) for quick verification and failover testing.
