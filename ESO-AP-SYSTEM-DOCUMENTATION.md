# ESO AP Invoice Automation System

> **Rich Products Corporation** | Accounts Payable Automation Platform
>
> Autonomous multi-agent system that processes invoice emails from the WHQ AP mailbox,
> extracts structured data using Azure OpenAI Vision, and routes invoices through
> a tiered approval pipeline with SLA enforcement.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture](#2-architecture)
3. [Pipeline Flow](#3-pipeline-flow)
4. [Agent Deep-Dives](#4-agent-deep-dives)
   - [Intake Agent](#41-intake-agent)
   - [Extraction Agent](#42-extraction-agent)
   - [Validation Agent](#43-validation-agent)
   - [Deduplication Agent](#44-deduplication-agent)
   - [Routing Agent](#45-routing-agent)
   - [Escalation Agent](#46-escalation-agent)
5. [Email Processing Rules (WHQ AP Mailbox Rules)](#5-email-processing-rules)
6. [Database Schema](#6-database-schema)
7. [Frontend UI](#7-frontend-ui)
8. [External Integrations](#8-external-integrations)
9. [Configuration & Deployment](#9-configuration--deployment)
10. [Error Handling & Recovery](#10-error-handling--recovery)

---

## 1. System Overview

The ESO AP system is a **Databricks App** that automates the end-to-end accounts payable invoice lifecycle:

```
Email Arrives → Classify → Extract → Validate → Deduplicate → Route → Approve/Reject
     ↓              ↓          ↓          ↓            ↓          ↓          ↓
  Graph API    Rules Engine  GPT-5    8 Checks    4-Layer    7-Step     SLA Timer
               (6 skip rules)          Parallel   Detection  Priority     (24/48/72h)
```

**Key metrics:**
- Polls the AP mailbox every **30 seconds**
- Processes emails with **10 parallel workers** (4 for attachments)
- Validates invoices with **8 parallel workers**
- Supports **3 autonomy tiers**: Full Auto, Review 24H, Manual Queue

---

## 2. Architecture

### Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | FastAPI (Python), uvicorn |
| **Frontend** | React + TypeScript, Vite, Recharts |
| **Database** | Databricks Lakebase Provisioned (managed PostgreSQL) |
| **Storage** | Azure Data Lake Storage Gen2 (ADLS) |
| **AI** | Azure OpenAI GPT-5 Vision (deployment-5) |
| **Email** | Microsoft Graph API (OAuth2 client credentials) |
| **Auth** | Azure AD via MSAL |
| **Platform** | Databricks Apps |

### Project Structure

```
eso-ap-v4-vs/
├── app.py                          # Databricks App entrypoint
├── app.yaml                        # Environment config + secrets
├── requirements.txt                # Python dependencies
├── backend/
│   ├── main.py                     # FastAPI app, poller lifecycle, routes
│   ├── requirements.txt            # Backend-specific deps
│   └── src/
│       ├── config.py               # Environment variable loader
│       ├── database.py             # Lakebase connection, schema DDL (10 tables)
│       ├── vendor_allowlist.py     # Known vendor ID mapping
│       ├── agents/
│       │   ├── intake.py           # Intake Agent — orchestrates full pipeline
│       │   ├── extraction.py       # Extraction Agent — Azure OpenAI Vision
│       │   ├── validation.py       # Validation Agent — 8 compliance checks
│       │   ├── deduplication.py    # Dedup Agent — 4-layer detection
│       │   ├── routing.py          # Routing Agent — 7-step approver resolution
│       │   ├── escalation.py       # Escalation Agent — SLA enforcement
│       │   ├── graph_client.py     # Microsoft Graph API client
│       │   └── adls_client.py      # Azure Data Lake Storage client
│       └── api/
│           ├── emails.py           # /api/emails — CRUD, sync, reprocess
│           ├── invoices.py         # /api/invoices — CRUD, approve/reject
│           ├── agents.py           # /api/agents — manual trigger endpoints
│           ├── stats.py            # /api/stats — aggregated dashboard stats
│           ├── audit.py            # /api/audit — pipeline logs, audit trail
│           ├── attachments.py      # /api/attachments — PDF page images
│           ├── me.py               # /api/me — current user, approval queue
│           └── assignments.py      # /api/assignments — approver assignments
└── frontend/
    ├── src/
    │   ├── App.tsx                 # Root — auth, tab navigation, personas
    │   ├── lib/api.ts              # API client with full TypeScript types
    │   ├── lib/formatters.ts       # Currency, date, count formatters
    │   ├── lib/StatsContext.tsx     # Shared stats polling (single source of truth)
    │   ├── config/personas.ts      # Role-based tab visibility
    │   ├── pages/
    │   │   ├── Dashboard.tsx       # KPIs, pipeline funnel, activity feed
    │   │   ├── EmailIntakeTab.tsx   # Email list, classification details
    │   │   ├── ExtractionTab.tsx    # Invoice cards + Issues sub-view
    │   │   ├── IssuesTab.tsx        # Standalone issues view (legacy)
    │   │   ├── MyApprovalsTab.tsx   # Personal approval queue
    │   │   ├── DecisionsTab.tsx     # Admin: all decisions log
    │   │   ├── LoginScreen.tsx      # OAuth login
    │   │   └── OtherTabs.tsx        # Validation, Pipeline, System Health
    │   ├── components/
    │   │   ├── Header.tsx           # Top nav, persona selector
    │   │   ├── TabNav.tsx           # Horizontal tab bar with badges
    │   │   ├── KPICard.tsx          # Metric card with trend indicators
    │   │   ├── InvoiceCard.tsx      # Invoice summary card
    │   │   ├── InvoiceModal.tsx     # Invoice detail modal
    │   │   ├── StatusBadge.tsx      # Colored status pills
    │   │   ├── AttentionBanner.tsx  # Red/amber alert banners
    │   │   └── RefreshButton.tsx    # Manual refresh trigger
    │   └── hooks/
    │       ├── usePolling.ts        # Auto-refresh hook (configurable interval)
    │       └── useRefresh.ts        # Manual refresh with loading state
    └── dist/                        # Built production assets
```

### Poller Pipeline (every 30 seconds)

```
main.py:_poll_mailbox()
│
├── Phase 1 (sequential): Intake Agent
│   └── Fetches emails → classifies → extracts → stores invoices
│
├── Phase 2 (parallel): Deduplication + Validation
│   ├── DuplicateDetectionAgent.run_deduplication()
│   └── ValidationAgent.run_validation()
│
└── Phase 3 (parallel): Routing + Escalation
    ├── RoutingAgent.run_routing()
    └── EscalationAgent.run_escalation()
```

---

## 3. Pipeline Flow

### End-to-End for a Single Email

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PHASE 1: INTAKE                                     │
│                                                                             │
│  ┌─────────┐    ┌───────────┐    ┌──────────┐    ┌───────────┐    ┌──────┐ │
│  │ Graph   │───>│ Hard-Skip │───>│ Classify │───>│ Fetch PDF │───>│Vision│ │
│  │ Fetch   │    │ Rules 1-9 │    │ Keywords │    │Attachments│    │ AI   │ │
│  │ (4 dirs)│    │ (6 rules) │    │ + vendor │    │ (parallel)│    │GPT-5V│ │
│  └─────────┘    └─────┬─────┘    └──────────┘    └───────────┘    └──┬───┘ │
│                       │ skip                                         │      │
│                       ▼                                         ┌────▼────┐ │
│                   (dropped)                                     │ Inline  │ │
│                                                                 │ Dedup   │ │
│                                                                 │(3-layer)│ │
│                                                                 └────┬────┘ │
│                                                                      │      │
│                                                               ┌──────▼─────┐│
│                                                               │ ap_invoices ││
│                                                               │  INSERT    ││
│                                                               └────────────┘│
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHASE 2: DEDUP + VALIDATION (parallel)                   │
│                                                                             │
│  ┌──────────────────────┐         ┌─────────────────────────┐               │
│  │ Duplicate Detection  │         │ Validation              │               │
│  │ ┌─ Exact match       │         │ ┌─ Required fields      │               │
│  │ ├─ Fuzzy match (88%) │         │ ├─ Amount > 0           │               │
│  │ ├─ Fingerprint       │         │ ├─ Date valid           │               │
│  │ └─ Thread match      │         │ ├─ PO # present (if PO) │               │
│  └──────────────────────┘         │ ├─ Currency valid       │               │
│                                   │ ├─ Confidence check     │               │
│                                   │ └─ Routing readiness    │               │
│                                   └─────────────────────────┘               │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                   PHASE 3: ROUTING + ESCALATION (parallel)                  │
│                                                                             │
│  ┌──────────────────────────────────┐    ┌────────────────────────────────┐ │
│  │ Routing — 7-step priority chain  │    │ Escalation — SLA enforcement   │ │
│  │ 1. attention_to name on invoice  │    │                                │ │
│  │ 2. CC @rich.com recipients       │    │  24h → Nudge approver         │ │
│  │ 3. Sender if @rich.com           │    │  48h → Escalate to manager    │ │
│  │ 4. PO number history             │    │  72h → SLA BREACH alert       │ │
│  │ 5. Vendor history                │    │                                │ │
│  │ 6. GL account owner              │    │                                │ │
│  │ 7. Amount threshold (<$500)      │    │                                │ │
│  │                                  │    │                                │ │
│  │ → FULL_AUTO / REVIEW_24H /      │    │                                │ │
│  │   MANUAL_QUEUE                   │    │                                │ │
│  └──────────────────────────────────┘    └────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Status Lifecycle

```
Email:    classified → extracted → (or extraction_failed / no_pdf_attachments / no_attachments / error)
Invoice:  extracted → validated → duplicate_flagged → routed → approved/rejected → sla_breach
```

---

## 4. Agent Deep-Dives

### 4.1 Intake Agent

**File:** `backend/src/agents/intake.py`

The orchestrator that drives the entire pipeline. Each 30-second cycle:

1. **Fetches emails** from 4 Graph API folders (Source → Working → Processed → Inbox)
2. **Deduplicates** across folders by email ID (`seen_ids` set)
3. **Hard-skip check** — Rules 1/5/6/7/8/9 silently drop non-invoice emails
4. **DB idempotency check** — Skips already-processed emails; retries failed ones
5. **Classifies** — Keyword analysis + vendor domain matching + attachment detection
6. **Extracts** — Sends PDF/image attachments to Vision AI (parallel)
7. **Stores** — Inserts invoices with inline 3-layer dedup check
8. **Auto-runs** downstream pipeline (dedup → validation → routing)

**Parallelism:**
- 10 email workers (`ThreadPoolExecutor`)
- 4 attachment workers per email
- Single-attachment emails skip thread overhead

**Classification logic:**
- Invoice keywords: `invoice`, `inv#`, `bill`, `billing`, `payment due`, `remittance`, `purchase order`, etc.
- Noise keywords: `meeting`, `newsletter`, `password reset`, etc.
- Known vendor domains (FedEx, UPS, Staples, etc.) get benefit of the doubt
- Source folder emails with attachments default to "possible invoice"

**Reprocessable statuses:** `extraction_failed`, `no_attachments`, `no_pdf_attachments`, `error` — these are automatically retried on the next cycle.

---

### 4.2 Extraction Agent

**File:** `backend/src/agents/extraction.py`

Converts PDF/image attachments into structured invoice JSON using Azure OpenAI GPT-5 Vision.

**PDF rendering:**
1. Primary: **PyMuPDF** (`fitz`) — no external binaries needed, 120 DPI, JPEG output
2. Fallback: **pdf2image** + Poppler — 150 DPI, PNG output
3. Max 6 pages per PDF

**Extracted fields (per invoice):**

| Field | Type | Notes |
|-------|------|-------|
| `invoice_number` | string | |
| `po_number` | string/null | |
| `vendor_name` | string | |
| `vendor_email` | string/null | |
| `bill_to` | string/null | |
| `attention_to` | string/null | Critical for Non-PO routing |
| `invoice_date` | YYYY-MM-DD | |
| `due_date` | YYYY-MM-DD | |
| `total_amount` | number | No currency symbols |
| `currency` | ISO 4217 | Default: USD |
| `tax_amount` | number/null | |
| `is_po_invoice` | boolean | True if PO number present |
| `company_code` | string/null | |
| `line_items` | array | `{description, quantity, unit_price, amount}` |
| `field_confidences` | object | Per-field 0.0-1.0 scores |
| `overall_confidence` | float | 0.0-1.0 aggregate |

**Multi-invoice support:** A single PDF can contain multiple invoices — the prompt instructs GPT-5V to detect and extract all of them.

---

### 4.3 Validation Agent

**File:** `backend/src/agents/validation.py`

Runs **8 compliance checks** on each extracted invoice using 8 parallel workers:

| # | Check | Pass | Warning | Fail |
|---|-------|------|---------|------|
| 1 | Required fields | All present | — | Missing invoice_number, vendor_name, amount, or date |
| 2 | Amount validity | $0 < amount < $10M | Amount > $10M | Amount <= 0 |
| 3 | Invoice date | Valid, < 365 days old | Future date, > 365 days old | Invalid format |
| 4 | Due date | Valid, > 7 days out | Overdue or due within 7 days | Invalid format |
| 5 | PO number | Present (if PO invoice) | PO invoice without PO# | — |
| 6 | Currency | Valid ISO (USD, EUR, GBP, CAD, MXN, BRL, AUD) | Unknown currency | — |
| 7 | Confidence | >= 90% | < 70% | — |
| 8 | Routing readiness | attention_to or CC/sender available | Non-PO, no routing signal | — |

**Output:** `validation_status` = `passed` | `warning` | `failed`, plus JSON detail with all checks.

---

### 4.4 Deduplication Agent

**File:** `backend/src/agents/deduplication.py`

**4-layer duplicate detection** (runs post-extraction, before routing):

| Layer | Method | Threshold | What it catches |
|-------|--------|-----------|-----------------|
| **1. Exact** | `invoice_number` + `vendor_name` exact match | 100% | Identical resubmissions |
| **2. Fuzzy** | SequenceMatcher on invoice numbers + same vendor + amount within $0.01 | >= 88% | OCR typos: `INV-2024-001` vs `INV-2024-0O1` |
| **3. Fingerprint** | Same vendor + amount within $0.01 + invoice_date within 7 days | 85% | Different invoice numbers, same financial fingerprint |
| **4. Thread** | Same email_id + same invoice_number | 99% | Email reprocessed twice |

**Additional inline dedup** runs during extraction (in `_extract_att`):
- Exact match before INSERT
- Fuzzy match before INSERT
- Unique constraint catch (race condition guard via DB unique index on `invoice_number + vendor_name`)

---

### 4.5 Routing Agent

**File:** `backend/src/agents/routing.py`

Determines **who approves** and **how much automation** to apply.

#### Autonomy Tiers

| Tier | Conditions | Destination | Human action |
|------|-----------|-------------|-------------|
| **FULL_AUTO** | Confidence >= 85% + PO invoice + approver found | `SAP_POSTING` | None (straight-through) |
| **REVIEW_24H** | Confidence >= 70% + approver found | `APPROVER:{email}` | Must approve within 24h |
| **MANUAL_QUEUE** | Low confidence or no approver resolved | `MANUAL_REVIEW` | AP team manually handles |

#### 7-Step Approver Resolution (priority chain)

```
1. attention_to    → Name on the invoice ("Attn: John Smith")
                     Resolved to first.last@rich.com pattern
                     (production: Azure AD lookup)
   │
   ▼ (not found)
2. CC recipients   → Any @rich.com address CC'd on the email
                     Vendor's known Rich Products contact
   │
   ▼ (not found)
3. Sender          → If sender is @rich.com
                     Internal forward from Rich associate
   │
   ▼ (not found)
4. PO history      → Previous approver for same PO number
                     SELECT routing_destination FROM ap_invoices
                     WHERE po_number = ? AND routing_destination LIKE 'APPROVER:%'
   │
   ▼ (not found)
5. Vendor history  → Most common approver for this vendor
                     GROUP BY routing_destination ORDER BY COUNT(*) DESC
   │
   ▼ (not found)
6. GL account      → Cost center owner from GL_OWNER_MAP
                     6000→facilities, 6100→IT, 6200→HR, etc.
   │
   ▼ (not found)
7. Amount default  → Invoices < $500 → ap-team@rich.com
                     Otherwise → unresolved (MANUAL_QUEUE)
```

#### Approval Limits

| Role | Limit |
|------|-------|
| All Rich employees | Up to $25,000 |
| Directors/VPs/CFO | Up to $100,000 |
| Above $100K | Manual review required |

---

### 4.6 Escalation Agent

**File:** `backend/src/agents/escalation.py`

Monitors all `REVIEW_24H` and `MANUAL_QUEUE` invoices and enforces SLA:

| Hours Pending | Action | Effect |
|--------------|--------|--------|
| **24h** | Nudge | Log reminder to approver |
| **48h** | Escalate | Route to manager, update destination to `ESCALATED:{approver}` |
| **72h** | SLA Breach | Set status to `sla_breach`, log critical alert |

---

## 5. Email Processing Rules

### WHQ AP Mailbox Rules (Section 3.3)

Six hard-skip rules filter emails **before any database storage**. Matching emails are silently dropped.

#### Rule 1 — Bounce-backs, Undeliverables, Out-of-Office

**Subject keywords:** `undeliverable`, `automatic reply`, `auto-reply`, `autoreply`, `out of office`, `delivery status notification`, `mail delivery subsystem`, `mail delivery failed`, `postmaster`, `message undeliverable`

**Sender prefixes:** `mailer-daemon@`, `postmaster@`, `noreply@outlook.com`, `no-reply@outlook.com`

#### Rule 5 — Statements & Inquiries

**Subject keywords:** `past due`, `statement`, `reminder`, `skipped`, `inquiry`, `outstanding`, `status`, `overdue`, `coming due`

**Exception vendors** (Rule 5 does NOT apply if sender/subject contains):
Fastenal, Veritiv, Johnson, Matheson, Mobile Mini, Linde, Vanguard, Aramark, Giordonos, Wenrich, 3M, Giordano, Airgas, Automation, Oracle, Pacific Spice, Spokane Testing Solutions, Vertex, APG

#### Rule 6 — Blocklist Senders (53 addresses)

System-generated/automated senders that are NOT invoices:
- Amazon: `no-reply@amazon.com`, `auto-confirm@amazon.com`, `ship-confirm@amazon.com`, `order-update@amazon.com`
- QuickBooks: `quickbooks-email@intuit.com`, `quickbooks@notification.intuit.com`
- Plus 47 more specific sender addresses (Lineage Logistics, RRD, Iron Mountain, Dell, Cargill, etc.)

#### Rule 7 — "Late" in Subject

The word `late` as a standalone word in the subject line. These are follow-up inquiries, not new invoices.

#### Rule 8 — Internal Replies from @rich.com

Subject starts with `RE:`, `FW:`, or `FWD:` AND sender is any `@rich.com` address. Internal forwards/replies are not new invoices.

#### Rule 9 — AP Enquiries Traffic

`apenquiries@rich.com` appears anywhere in subject, sender email, or email body. These are statement/inquiry traffic.

---

### Attachment Processing

**PDF detection:** File extension `.pdf` OR content types `application/pdf`, `application/x-pdf`, `application/vnd.ms-pdf`, `application/acrobat`

**Image detection:** Extensions `.jpg`, `.jpeg`, `.png`, `.tiff`, `.tif`, `.bmp`, `.gif`, `.webp` OR matching content types

**Inline signature filtering:** Skips Outlook-embedded signature images:
- `isInline=True` + small size (< 100KB)
- Known patterns: `Outlook-*`, `*logo*`, `*banner*`, `*icon*`, `*signature*`

**Item attachments:** Forwarded emails containing PDFs are detected and their nested attachments are extracted.

**Fallback:** If no PDF/image is found but attachments exist, unknown-type attachments are tried as potential PDFs.

---

## 6. Database Schema

**Database:** Databricks Lakebase Provisioned (managed PostgreSQL)
**Instance:** `edp-dev-postgres`
**Catalog:** `dev_lakebase_postgres_001`
**Schema:** `eso_ap`

### 10 Tables

| Table | Purpose | Key Fields |
|-------|---------|-----------|
| `ap_emails` | Every email from AP mailbox | id (Graph msg ID), subject, sender, status, classification |
| `ap_invoices` | Extracted invoice records | id (UUID), email_id, vendor, amount, confidence, routing |
| `ap_audit_log` | Immutable event log | email_id, invoice_id, event, detail, actor |
| `ap_agent_actions` | Agent pipeline actions | agent, action, intake_id, status, duration_ms |
| `ap_duplicate_flags` | Duplicate pairs detected | invoice_id_a, invoice_id_b, match_type, similarity |
| `ap_decisions` | Human approve/reject/escalate | invoice_id, decision, decided_by, decision_note |
| `ap_notifications` | Outbound nudges to approvers | invoice_id, recipient_email, notification_type |
| `ap_sla_log` | SLA breach tracking | invoice_id, hours_pending, breach_level |
| `ap_approver_assignments` | Who reviews which invoice | invoice_id, assignee_email, status, due_by |
| `ap_user_preferences` | Per-user settings | user_email, role, notification preferences |

### Key Indexes

- **Unique:** `(invoice_number, LOWER(vendor_name))` on `ap_invoices` — race condition guard for parallel dedup

### Authentication

- OAuth token via Databricks SDK (`WorkspaceClient`)
- Token cached for 50 minutes (1-hour expiry)
- Each thread gets its own `psycopg` connection

---

## 7. Frontend UI

### Tabs (8 total, role-filtered)

| Tab | Purpose | Key Features |
|-----|---------|-------------|
| **Dashboard** | KPIs, pipeline funnel, activity feed | Pie charts, vendor breakdown, persona-aware views |
| **Email Intake** | All emails with classification details | Filter by status, search by sender/subject |
| **Extraction** | Extracted invoices + Issues sub-view | Invoice cards, re-extract, duplicates management, progress bar |
| **Validation** | Validation results | Passed/warning/failed breakdown |
| **My Approvals** | Personal approval queue | Approve/reject/escalate with notes, overdue alerts |
| **Admin** | All decisions log | Full audit trail of approve/reject/escalate actions |
| **Pipeline** | Pipeline activity log | Agent actions, timing, error details |
| **System Health** | Agent health metrics | Last run, total actions, error rates |

### Personas (role-based tab visibility)

Defined in `frontend/src/config/personas.ts` — controls which tabs each role can see.

### Real-time Updates

- All tabs poll every **10 seconds** (`usePolling` hook)
- Shared stats via `StatsContext` (single API call, shared across all tabs)
- URL hash navigation (`#extraction`, `#dashboard`, etc.)

---

## 8. External Integrations

### Microsoft Graph API

| Operation | Endpoint | Purpose |
|-----------|----------|---------|
| Fetch emails | `/users/{mailbox}/mailFolders/{id}/messages` | Read AP mailbox |
| Get attachments | `/users/{mailbox}/messages/{id}/attachments` | Download PDFs |
| Move email | `/users/{mailbox}/messages/{id}/move` | Move to Processed folder |
| Mark read | `PATCH /users/{mailbox}/messages/{id}` | Mark as read |
| Folder resolution | `/users/{mailbox}/mailFolders?$filter=displayName eq '{name}'` | Navigate folder tree |

**Auth:** MSAL `ConfidentialClientApplication` with client credentials flow.
**Mailbox:** `accountspayable@rich.com`

### Azure OpenAI (GPT-5 Vision)

| Setting | Value |
|---------|-------|
| Base URL | `https://azoai-edp-d009.openai.azure.com/` |
| Deployment | `deployment-5` |
| API Version | `2025-01-01-preview` |
| Max tokens | 4,096 |
| Timeout | 120 seconds |

### Azure Data Lake Storage Gen2

| Setting | Value |
|---------|-------|
| Storage Account | `stgsandd001` |
| Container | `eso-ap-agents` |
| Structure | `raw/{YYYY}/{MM}/{intake_id}_*` |

**Stored artifacts:**
- Email metadata JSON
- Raw PDF attachments
- Rendered page images (PNG, 150 DPI)
- Extraction result JSON
- Error reports

---

## 9. Configuration & Deployment

### Environment Variables (via `app.yaml`)

| Variable | Purpose |
|----------|---------|
| `AP_MAILBOX` | Target mailbox address |
| `AP_MAILBOX_FETCH_LIMIT` | Emails per Graph API page (default: 20) |
| `AZURE_TENANT_ID` | Azure AD tenant |
| `AZURE_CLIENT_ID` | App registration client ID |
| `AZURE_CLIENT_SECRET` | App registration secret |
| `OPENAI_API_KEY` | Azure OpenAI key |
| `OPENAI_API_BASE` | Azure OpenAI endpoint |
| `OPENAI_DEPLOYMENT` | GPT-5V deployment name |
| `DATABRICKS_HOST` | Workspace URL |
| `DATABRICKS_TOKEN` | PAT for workspace access |
| `LAKEBASE_INSTANCE_NAME` | Lakebase PostgreSQL instance |
| `CATALOG` / `SCHEMA` | Database location |
| `ADLS_STORAGE_ACCOUNT` | ADLS account name |
| `ADLS_CONTAINER` | ADLS container name |

### Deployment

```bash
# Build frontend
cd frontend && npm run build

# Deploy as Databricks App
databricks apps deploy eso-ap-v4-vs --source-code-path .
```

The app runs as `uvicorn app:app --host 0.0.0.0 --port 8000`.

---

## 10. Error Handling & Recovery

### Email Processing Errors

| Status | Meaning | Recovery |
|--------|---------|---------|
| `extraction_failed` | Vision AI returned 0 invoices or API error | Auto-retried next cycle + manual "Re-process" button |
| `no_pdf_attachments` | Email has attachments but none are PDF/image | Auto-retried next cycle (with improved detection) |
| `no_attachments` | Classified as invoice but no attachments at all | Manual review needed |
| `error` | System error (Graph API timeout, DB error) | Auto-retried next cycle |

### Inline Signature Filtering

Outlook embeds signature logos as inline attachments (e.g., `Outlook-TWP_Knoxvi.png`). These are filtered by:
- `isInline=True` flag from Graph API
- File size < 100KB
- Known name patterns (`Outlook-*`, `*logo*`, `*banner*`)

### Reprocessing

- **Single email:** POST `/api/emails/{id}/process`
- **Bulk reprocess:** POST `/api/emails/reprocess-all?status={status}` — runs 5 parallel workers with progress tracking
- **Progress:** GET `/api/emails/reprocess-progress` — polled by frontend every 2 seconds, displays animated progress bar

### Database Resilience

- Auto-reconnect on token expiry (50-minute token cache)
- Each thread gets its own connection (no shared state)
- Schema migrations run on startup (`ADD COLUMN IF NOT EXISTS`)
- Unique index prevents duplicate invoice insertion from parallel workers

### Startup Data Fixes

On every app start, `init_db()` runs:
1. Create all 10 tables (idempotent)
2. Run column migrations
3. Backfill `vendor_id`, `suggested_approver`, `approver_method`
4. Reset stale `MANUAL_REVIEW` invoices back to `extracted` for re-routing
5. Reset `vendor_filtered` emails back to `classified`
