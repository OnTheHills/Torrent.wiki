<p align="center">
  <img src="images/torrent-logo.png" alt="TORRENT" width="600" />
</p>

# Software Requirements Specification

**Product:** TORRENT — Software TOR Monitor  
**Version:** 1.1  
**Status:** Initial complete draft (cleaned)  
**Prepared by:** Team Torrent, Department of Computer Engineering, Kasetsart University  
**Date:** 24 August 2026  

| Version | Date | Reason for changes |
| --- | --- | --- |
| 1.0 | 24 Aug 2026 | Initial complete draft. |
| 1.1 | 25 Aug 2026 | Remove unnecessary info and repeated requirements. |

---

## 0. Overview

TORRENT is a web-based monitor for software-related Thai government procurement. It collects records from supported official data sources, identifies software-relevant opportunities, and presents them in one searchable place.

The platform also supports vendor matching, alerts, watchlists, budget context, vendor showcases, and administrator review.

TORRENT does not submit bids; users are directed to the official government source for procurement.

---

## 1. Introduction

### 1.1 Purpose

This SRS describes TORRENT so the development team, advisor, and stakeholders share one contract: what the system shall do, what it shall not do, and how success is judged.

### 1.2 Scope

**Product name:** TORRENT  

**Coverage:** five organizations, two official procurement data sources

| # | Organization | Short | Binding source |
| --- | --- | --- | --- |
| 1 | Bangkok Metropolitan Administration | BMA / กทม. | BMA Open Contracting OCDS — public yearly JSON (planning / tender / award / contract where the package includes them) |
| 2 | Ministry of Digital Economy and Society | MDES / ดีอี | CGDCONTRACT REST API filtered by department + software keywords |
| 3 | Digital Government Development Agency | DGA / สพร. | Same CGDCONTRACT feed (buyer filter) |
| 4 | Digital Economy Promotion Agency | depa / สศด. | Same CGDCONTRACT feed (buyer filter) |
| 5 | Electronic Transactions Development Agency | ETDA / สพธอ. | Same CGDCONTRACT feed (buyer filter) |

MDES, DGA, depa, and ETDA do not each have a procurement API. They are buyers inside one national e-GP dump published as CGDCONTRACT.

**The system shall**

- Schedule-ingest OCDS JSON and CGDCONTRACT (API key on the server).
- Deduplicate, store source URL and source kind, version lifecycle: draft → published → awarded.
- Classify software relevance; queue low-confidence items for admin.
- Expose a no-login public monitor, listings, budget dashboard, and approaches gallery.
- Let vendors register, maintain a capability profile, receive matches, watch listings.
- Show capability-fit overlap on vendor TOR detail.
- Let admins watch source health and correct classification.

**The system shall not**

- Submit bids or collect bid prices. Apply stays on the official listing.
- Promise TOR PDFs from CGDCONTRACT. That API returns project / contract fields (name, department, type, budget, winner, dates), not a TOR document store.
- Invent draft stage for award-only CGDCONTRACT rows.
- Scrape agency websites (dga.or.th, depa.or.th, mdes.go.th, egp2.bangkok.go.th, etc.).
- Give legal or procurement-compliance advice. An integrity flag is a question, not a verdict.
- Guarantee 100% classification accuracy.
- Cover BMTA or other bodies with a separate procurement system unless added later.

### 1.3 Conventions

- **Shall** = mandatory for this release. **[Prototype]** = may be stubbed (mock data, pass-through login) while behaviour remains the target.
- **Should** = expected quality; not a launch blocker if a workaround is documented.
- **Could** = later increment.
- **US-n** = user story. **UC-n** = use case. **FR-n** / **NFR-n** = requirements.

---

## 2. Overall description

### 2.1 Product perspective

Standalone web app plus a scheduled worker. TORRENT does not replace e-GP.

Official listing URLs are outbound only (human apply / verify). They are never scraped for payload.

![System architecture: Public/Vendor/Admin UI (Next.js) → Express API → MongoDB Atlas; Ingestion worker pulls BMA OCDS JSON and CGDCONTRACT REST; Vertex AI classifies and matches; Email sends match alerts](images/srs-architecture.png)

### 2.2 User classes

| Class | Who | Login | Primary goals |
| --- | --- | --- | --- |
| Public visitor | Anyone: press, civic groups, students, department staff | No | Read software TORs, flags, budget context |
| Vendor | Studios, freelancers, agencies | Yes | Early matches, fit, alerts, watchlist |
| Admin | Torrent operators | Yes (ops) | Feed health, classification queue, account hygiene |
| Platform owner | Product / course lead | Ops | Metrics, coverage config |
| Agency representative | Staff at one of the five organizations | Optional in v1 | Check the public record; flag errors |

**Technical actors:** ingestion worker, Gemini, email provider, OCDS host, CGDCONTRACT.

### 2.3 Operating environment

Next.js App Router · Node.js / Express · MongoDB Atlas · Vertex AI (Gemini) · EN/TH · current Chrome and Firefox · usable from 1280×720 and on common mobile widths. Frontend may deploy on Vercel; worker and API deploy separately.

### 2.4 Constraints

- API / official JSON only. No Playwright against government HTML.
- Every TOR stores `sourceKind`, `sourceUrl`, `lastSeenAt`.
- Secrets (API key, DB URI, Vertex) stay in server env.
- Demo Public / Vendor / Admin toggle is for the course walkthrough; production uses real roles.

### 2.5 Assumptions and dependencies

**Assumptions:** OCDS yearly JSON stays public; CGDCONTRACT keeps issuing keys; the five organizations appear as e-GP / OCDS buyers often enough to demo; “software-related” is detectable with keywords + AI + review; vendors will fill a short profile; historical awards are good enough for medians if sample size is shown.

**Dependencies:** opencontract.bangkok.go.th, opend.data.go.th, Vertex AI (fallback: keyword-only + admin queue), email provider, MongoDB Atlas, a cron host.

---

## 3. Stakeholders

| Stakeholder | Concerns |
| --- | --- |
| Platform owner / team | Honest source story, demo, adoption |
| Advisor / examiner | Five organizations, official feeds not scrape, testable SRS |
| BMA | Fair presentation of city software procurement |
| MDES, DGA, depa, ETDA | Accurate names; official links only |
| Vendors | Relevant alerts, explainable match, trustworthy medians |
| Public / press | No login wall on the record; flags are not accusations |
| Admins | Review volume, probe noise, audit trail |
| DGA (API operator) | Lawful use of CGDCONTRACT; key hygiene |

---

## 4. External interfaces and data sources

### 4.1 Policy

1. Prefer official JSON / REST.
2. If a department filter returns no software rows, show that fact — do not scrape the agency site.
3. Keep the original government URL on every record.
4. Do not call CGDCONTRACT a “TOR PDF API.”

### 4.2 Source A — BMA Open Contracting (OCDS JSON)

| | |
| --- | --- |
| **Kind** | `bma-ocds` |
| **Access** | Public HTTP GET of yearly (or all-time) release-package JSON |
| **Example** | https://opencontract.bangkok.go.th/assets/data/output/yearly/ocds_releases_2569.json |
| **Human page** | https://opencontract.bangkok.go.th/ocds.html |
| **Stages** | Planning, tender, award, contract, implementation — completeness varies by fiscal year (2569+ more complete) |
| **Auth** | None |
| **Best for** | BMA lifecycle including draft / tender where present |

### 4.3 Source B — CGDCONTRACT (Thailand Government Spending)

| | |
| --- | --- |
| **Kind** | `govspending` / `cgdcontract` |
| **Endpoint** | `GET https://opend.data.go.th/govspending/cgdcontract` |
| **Auth** | api-key from https://opend.data.go.th/register_api |
| **Parameters** | `year` (B.E.), `dept_code`, `keyword`, `winner_tin`, `offset`, `limit` |
| **Typical fields** | `dept_name`, `project_name`, `project_type_name`, `project_money`, `contract[]` (winner, `price_agree`, `contract_date`) |
| **Stage** | Predominantly awarded / contracted |
| **Covers** | MDES, DGA, depa, ETDA as filters, not four APIs |

---

## 5. User stories

### 5.1 Public visitor

| ID | Title |
| --- | --- |
| US-P1 | As a first-time visitor, I want a home that says this is a monitor, not a bid desk, so that I do not bid on TORRENT. |
| US-P2 | As a visitor, I want counts, latest listings, flags, and the five organizations, so that I can see software procurement at a glance. |
| US-P3 | As a visitor, I want one software TOR catalog from the five organizations, so that I do not check five sites. |
| US-P4 | As a visitor, I want source, stage, skills, and budget vs median, so that I can verify and leave to the official site. |
| US-P5 | As a visitor, I want a draft, published, or awarded shown, so that I know if it is still bid-able. |
| US-P6 | As a visitor, I want flags marked clearly, so that I look closer without assuming guilt. |
| US-P7 | As a visitor, I want category medians without an account, so that I can question outliers. |
| US-P8 | As a visitor, I want past approaches, so that I see variety, not a ranking. |
| US-P9 | As a visitor, I want EN / TH, so that chrome and titles are readable. |
| US-P10 | As a visitor, I want to report a wrong record, so that it can be fixed. |

### 5.2 Vendor

| ID | Title |
| --- | --- |
| US-V1 | As a vendor, I want to register, so that I can be matched. |
| US-V2 | As a vendor, I want a capability profile, so that matching has something to compare. |
| US-V3 | As a vendor, I want to edit my profile, so that matching stays accurate. |
| US-V4 | As a vendor, I want a match inbox, so that I do not start on the public board. |
| US-V5 | As a vendor, I want match reasons, so that I can judge relevance quickly. |
| US-V6 | As a vendor, I want an alert on a matching TOR, so that I can respond early. |
| US-V7 | As a vendor, I want listings ranked by fit, so that I can hunt beyond the inbox. |
| US-V8 | As a vendor, I want skill overlap on a TOR, so that I see covered vs gaps. |
| US-V9 | As a vendor, I want to save TORs, so that I can follow them later. |
| US-V10 | As a vendor, I want this budget next to the category median, so that I can spot odd numbers. |
| US-V11 | As a vendor, I want to submit a past approach, so that agencies can see how I work. |
| US-V12 | As a vendor, I want a link to the official listing, so that I bid where required. |

### 5.3 Admin

| ID | Title |
| --- | --- |
| US-A1 | As an admin, I want low-confidence labels queued first, so that junk stays out of the catalog. |
| US-A2 | As an admin, I want to override a published category, so that a bad tag can be fixed. |
| US-A3 | As an admin, I want to verify or suspend accounts, so that spam does not get matches. |

### 5.4 Agency representative and owner

| ID | Title |
| --- | --- |
| US-G1 | As an agency representative, I want to filter to my organization, so that I see what the public sees. |
| US-G2 | As a platform owner, I want to turn organizations on or off, so that a new buyer needs no scrape URL. |
| US-G3 | As a reviewer, I want a Public / Vendor / Admin preview, so that I can walk three doors without three accounts. |

---

## 6. System features

| ID | Feature | Description |
| --- | --- | --- |
| F1 | TOR Data Ingestion | Retrieves, normalizes, updates, and deduplicates procurement records from supported official sources. |
| F2 | TOR Classification | Identifies software-related procurement records and sends uncertain classifications for administrator review. |
| F3 | Vendor Matching and Notifications | Matches TORs with vendor capability profiles and provides relevant notifications. |
| F4 | Public TOR Monitor | Allows public users to browse and inspect software-related TOR records without authentication. |
| F5 | Budget Analysis | Provides historical budget statistics and comparisons by TOR category. |
| F6 | Vendor Capability Fit | Displays compatibility between TOR requirements and vendor capabilities. |
| F7 | Vendor Showcase | Displays approved vendor approaches and previous project examples. |
| F8 | Accounts and Watchlist | Provides vendor registration, profile management, and saved TOR functionality. |
| F9 | Administration | Provides classification review, vendor management, source monitoring, and system metrics. |
| F10 | Data Accuracy | Supports organization filtering, source verification, and reporting of potentially incorrect records. |

---

## 7. Use case diagram

![Use case diagram: Government TOR & Procurement Monitoring Platform — Public, Vendor, Admin, and Agency actors with browse TOR, budget dashboard, showcase, matching, watchlist, classification review, and related use cases](images/srs-use-case-diagram.png)

### UC-1: Browse / Open TOR

| Element | Description |
| --- | --- |
| Use Case ID | UC-1 |
| Use Case Name | Browse / Open TOR |
| Primary Actor | Public Visitor, Vendor |
| Preconditions | TOR is ingested and classified as software-relevant |
| Postconditions | User has viewed TOR detail and source link |
| Main Success Scenario | 1. User opens TOR listings · 2. Filters by org/category/stage · 3. Selects a TOR · 4. System shows source, stage, skills, budget vs. median · 5. User clicks official listing URL · 6. Redirected to government source |
| Extensions | 3a. No results → empty state · 4a. Vendor → also shows fit score, gaps, watch control (UC-8) · 4b. Public → fit/watch hidden, vendor-gate CTA shown |
| Related FRs | FR-2, FR-3, FR-7, FR-29, FR-30 |
| Related User Stories | US-P3, US-P4, US-P5, US-V7, US-V12 |

### UC-2: Receive Match Notification

| Element | Description |
| --- | --- |
| Use Case ID | UC-2 |
| Use Case Name | Receive Match Notification |
| Primary Actor | Vendor |
| Preconditions | Vendor has a capability profile with matching enabled |
| Postconditions | Match appears in vendor inbox; email sent if enabled |
| Main Success Scenario | 1. New TOR classified as software-relevant · 2. System matches it against vendor profiles · 3. Computes score + reasons · 4. Adds to vendor inbox · 5. Sends email within 15 min if enabled |
| Extensions | 4a. TOR's stage not covered by vendor's alert settings → skip · 5a. Email disabled → in-app only · 5b. Email unverified → withhold email |
| Related FRs | FR-12, FR-13, FR-14, FR-15, FR-16, FR-17 |
| Related User Stories | US-V4, US-V5, US-V6 |

### UC-3: View Budget Dashboard

| Element | Description |
| --- | --- |
| Use Case ID | UC-3 |
| Use Case Name | View Budget Dashboard |
| Primary Actor | Public Visitor, Vendor |
| Preconditions | Historical budget data exists for at least one category |
| Postconditions | User has viewed min/max/median/sample size for chosen filter |
| Main Success Scenario | 1. User opens /dashboard · 2. Filters by category/org/time · 3. System shows stats and charts |
| Extensions | 2a. Sample size too small → hide percentile stats, show N · 2b. No data → empty state |
| Related FRs | FR-18, FR-19, FR-20, FR-21 |
| Related User Stories | US-P7, US-V10 |

### UC-4: Browse / Submit Showcase

| Element | Description |
| --- | --- |
| Use Case ID | UC-4 |
| Use Case Name | Browse / Submit Showcase |
| Primary Actor | Public Visitor, Vendor |
| Preconditions | Entries exist (browse); vendor logged in (submit) |
| Postconditions | Entry viewed, or queued for admin approval and published under vendor name |
| Main Success Scenario | 1. User browses showcase by category · 2. Vendor submits an approach · 3. Admin approves · 4. Entry published with vendor display name |
| Extensions | 2a. No entries for category → empty state · 3a. Admin rejects → not published |
| Related FRs | FR-23, FR-24 |
| Related User Stories | US-P8, US-V11 |

### UC-5: Edit Vendor Profile

| Element | Description |
| --- | --- |
| Use Case ID | UC-5 |
| Use Case Name | Edit Vendor Profile |
| Primary Actor | Vendor |
| Preconditions | Vendor is registered and logged in |
| Postconditions | Profile updated and used in future matching |
| Main Success Scenario | 1. Vendor opens profile settings · 2. Edits fields (technologies, project types, team size) · 3. Saves · 4. System validates and stores changes |
| Extensions | 3a. Invalid input → show inline error, keep edits |
| Related FRs | FR-11, FR-27 |
| Related User Stories | US-V2, US-V3 |

### UC-6: Review Classification

| Element | Description |
| --- | --- |
| Use Case ID | UC-6 |
| Use Case Name | Review Classification |
| Primary Actor | Admin |
| Preconditions | Item is low-confidence or flagged |
| Postconditions | Item approved (with category) or rejected; action audited |
| Main Success Scenario | 1. Admin opens review queue · 2. Inspects AI-suggested category and confidence · 3. Approves with category or rejects · 4. System updates visibility and logs the action |
| Extensions | 1a. Item came from a public flag → also resolve the flag · 3a. Admin overrides an already-published category → logged as new audited version |
| Related FRs | FR-4, FR-5, FR-31, FR-32, FR-34, FR-36 |
| Related User Stories | US-A1, US-A2, US-P10, US-G1 |

### UC-7: Register / Log In

| Element | Description |
| --- | --- |
| Use Case ID | UC-7 |
| Use Case Name | Register / Log In |
| Primary Actor | Vendor |
| Preconditions | User is not authenticated |
| Postconditions | User has an active session and is redirected to /app |
| Main Success Scenario | 1. User selects Register or Log In · 2. Submits credentials · 3. System validates and creates a session · 4. Redirects to /app |
| Extensions | 2a. Invalid credentials → show error · 2b. New registration → account pending email verification before match email is enabled |
| Related FRs | FR-25, FR-26, FR-37 |
| Related User Stories | US-V1 |

### UC-8: View Vendor TOR Fit

| Element | Description |
| --- | --- |
| Use Case ID | UC-8 |
| Use Case Name | View Vendor TOR Fit |
| Primary Actor | Vendor |
| Preconditions | Vendor logged in with a saved profile; TOR is vendor-visible |
| Postconditions | Vendor has seen fit score, reasons, and skill overlap |
| Main Success Scenario | 1. Vendor opens TOR detail · 2. System shows skill overlap %, covered skills, gaps · 3. Shows match score and reasons · 4. Vendor may watch the TOR or open the official link |
| Extensions | 2a. Profile incomplete → prompt to complete it · 4a. No official URL available → state this clearly |
| Related FRs | FR-22, FR-30 |
| Related User Stories | US-V5, US-V8, US-V9, US-V12 |

### UC-9: Manage Watchlist

| Element | Description |
| --- | --- |
| Use Case ID | UC-9 |
| Use Case Name | Manage Watchlist |
| Primary Actor | Vendor |
| Preconditions | Vendor is logged in |
| Postconditions | Watchlist reflects the added/removed TOR |
| Main Success Scenario | 1. Vendor clicks Watch on a TOR · 2. System adds it to the watchlist · 3. Vendor views/removes items at /app/saved |
| Extensions | 1a. Already watching → show "Watching" with unwatch option |
| Related FRs | FR-28 |
| Related User Stories | US-V9 |

### UC-10: Flag Inaccuracy

| Element | Description |
| --- | --- |
| Use Case ID | UC-10 |
| Use Case Name | Flag Inaccuracy |
| Primary Actor | Public Visitor, Agency Representative |
| Preconditions | A TOR record is displayed |
| Postconditions | Flag entered into admin queue; resolved with an audit entry |
| Main Success Scenario | 1. User reports an issue with a record · 2. System logs it to the admin queue · 3. Admin reviews and corrects or dismisses · 4. System logs the resolution |
| Extensions | 3a. Correction needs a category change → continues into UC-6 |
| Related FRs | FR-34, FR-36 |
| Related User Stories | US-P10, US-G1 |

### UC-11: Public Home and Monitor

| Element | Description |
| --- | --- |
| Use Case ID | UC-11 |
| Use Case Name | Public Home and Monitor |
| Primary Actor | Public Visitor |
| Preconditions | None (no login required) |
| Postconditions | User has viewed KPIs, latest listings, and the five organizations |
| Main Success Scenario | 1. User opens home page · 2. Sees monitor-not-bid-desk statement · 3. Navigates to /monitor · 4. Views KPIs, latest listings, flag counts, organizations |
| Extensions | 4a. No data yet → show zeroed KPIs with empty-state explanation |
| Related FRs | FR-38, FR-39 |
| Related User Stories | US-P1, US-P2 |

### UC-12: Moderate Vendor Account

| Element | Description |
| --- | --- |
| Use Case ID | UC-12 |
| Use Case Name | Moderate Vendor Account |
| Primary Actor | Admin |
| Preconditions | Admin is authenticated; vendor account exists |
| Postconditions | Account verified or suspended; action audited |
| Main Success Scenario | 1. Admin searches for a vendor · 2. Selects the account · 3. Verifies or suspends it · 4. System logs the action |
| Extensions | 3a. Suspended vendor loses match/notification access until reinstated · 1a. No match found → empty state |
| Related FRs | FR-33, FR-34 |
| Related User Stories | US-A3 |

---

## 8. Functional requirements

### 8.1 Ingestion and tracking

| ID | Requirement |
| --- | --- |
| FR-1 | The system shall retrieve records on a schedule from BMA OCDS JSON and the CGDCONTRACT API. |
| FR-2 | The system shall track draft, published, and awarded as separate states and shall not invent draft for award-only rows. |
| FR-3 | The system shall classify software relevance using the keyword set plus AI. |
| FR-4 | The system shall assign classification confidence in [0, 1]. |
| FR-5 | Scores below the configured threshold shall go to the admin queue and shall not list publicly. |
| FR-6 | The system shall store versioned TOR records as lifecycle changes. |
| FR-7 | Each TOR shall record organization (one of five), department, sourceKind, and official sourceUrl. |
| FR-8 | The system shall not fetch agency CMS HTML as an ingestion source. |
| FR-9 | The system shall upsert on OCDS process/release id or CGDCONTRACT project id + agency. |
| FR-10 | New or changed records shall update lastSeenAt. |

### 8.2 Matching and notification

| ID | Requirement |
| --- | --- |
| FR-11 | Vendors shall maintain a capability profile (technologies, project types, team size). |
| FR-12 | The system shall match newly visible TORs against vendors with matching enabled. |
| FR-13 | The system shall notify on draft or published matches when that stage exists. |
| FR-14 | Vendors shall configure email toggles, budget min/max, and categories. |
| FR-15 | The system shall display match reasons and a 0–100 score. |
| FR-16 | The system shall support email delivery. |
| FR-17 | Match and mail shall honour FR-14 preferences. |

### 8.3 Dashboard, fit, showcase

| ID | Requirement |
| --- | --- |
| FR-18 | A public dashboard shall show budget context without authentication. |
| FR-19 | Users shall filter by category, organization, and time period when data exists. |
| FR-20 | The system shall compute min, max, median, and sample size per category. |
| FR-21 | Could: percentile fairness, hidden when N is below a configured minimum. |
| FR-22 | Vendor TOR detail shall show skill-overlap percent, covered skills, and gaps. |
| FR-23 | The system shall display showcase entries by category (seeded and/or vendor-submitted). |
| FR-24 | Showcase entries shall name the vendor display name. |

### 8.4 Accounts and watchlist

| ID | Requirement |
| --- | --- |
| FR-25 | A vendor shall register an account. |
| FR-26 | Production shall verify email before enabling match email. |
| FR-27 | Vendors shall edit profile after registration. |
| FR-28 | Vendors shall add and remove TORs from a per-account watchlist. |
| FR-29 | Public TOR detail shall omit fit and watch controls and shall offer a vendor-gate CTA. |
| FR-30 | Vendor detail shall offer the official listing URL when present; no in-app bid form. |

### 8.5 Admin and governance

| ID | Requirement |
| --- | --- |
| FR-31 | Admins shall see a low-confidence / flagged classification queue. |
| FR-32 | Admins shall approve (with category) or reject software relevance. |
| FR-33 | Admins shall verify or suspend vendor accounts. |
| FR-34 | Classification corrections and account status changes shall be audited. |
| FR-35 | Coverage shall be configurable by organization codes and names, not scrape URLs. |
| FR-36 | Flags (US-P10) shall enter the admin queue. |
| FR-37 | The course build shall provide a Public / Vendor / Admin preview; production shall use real roles. |
| FR-38 | Public home shall state TORRENT is a monitor of official sources, not a bid desk. |
| FR-39 | Integrity shall be clear or flagged with non-accusatory labels. |

---

## 9. Non-functional requirements

### 9.1 Performance

| ID | Requirement |
| --- | --- |
| NFR-1 | Ingest interval shall be configurable; default ≤ once per hour per source. |
| NFR-2 | TOR listing shall render in ≤ 3 s under normal network once data is local. |
| NFR-3 | Match notifications shall be queued within 15 minutes of a TOR becoming vendor-visible. |
| NFR-4 | Budget dashboard typical view ≤ 3 s. |
| NFR-5 | A health probe shall time out (6–8 s recommended) and shall not block the public homepage. |

### 9.2 Security

| ID | Requirement |
| --- | --- |
| NFR-6 | Deployed traffic shall use HTTPS. |
| NFR-7 | RBAC: public / vendor / admin / owner. Demo toggle is not production auth. |
| NFR-8 | API keys and credentials shall not ship to the browser. |
| NFR-9 | State-changing HTTP shall use CSRF protection or an equivalent documented Next.js pattern. |
| NFR-10 | CGDCONTRACT keys shall be rotatable; logs shall not print the raw key. |
| NFR-11 | The system shall require authentication before accessing vendor-only or administrator-only functions. |

### 9.3 Reliability

| ID | Requirement |
| --- | --- |
| NFR-12 | Failed official-source calls shall retry with backoff. |
| NFR-13 | Admins shall be alerted when yellow/red probes exceed a threshold. |
| NFR-14 | Partial ingest shall be idempotent (no duplicate orphans). |
| NFR-15 | Ingest, classify, and notify failures shall be logged with source, status, time. |

### 9.4 Usability and compatibility

| ID | Requirement |
| --- | --- |
| NFR-16 | A first-time vendor shall be able to use the web with ease. |
| NFR-17 | Public copy shall gloss jargon; flags are questions; dashboard is not a quote tool. |
| NFR-18 | Lifecycle and integrity use consistent badges. |
| NFR-19 | UI shall support English and Thai. |
| NFR-20 | Current Chrome and Firefox; usable from 1280×720 and common mobile widths. |

### 9.5 Maintainability and governance

| ID | Requirement |
| --- | --- |
| NFR-21 | Web tier shall scale independently of the worker. |
| NFR-22 | Worker, database, AI, and web app remain separate deployables. |
| NFR-23 | MongoDB documents shall allow additive fields. |
| NFR-24 | Internal UI APIs shall be documented (OpenAPI or equivalent). |
| NFR-25 | Vendor profile detail stays private except public showcase fields. |
| NFR-26 | Audit of corrections and flags retained ≥ 12 months. |
| NFR-27 | Official source URLs remain visible; TORRENT is not the system of record. |

---

## 10. Data requirements

The system shall store and manage the data required to support TOR monitoring, vendor matching, notifications, watchlists, administration, and budget analysis.

- **TOR Record** — procurement title, organization, category, lifecycle stage, budget, relevant dates, requirements, classification information, and official source reference.
- **Vendor Profile** — vendor capabilities and information used for TOR matching.
- **Vendor Match** — match score and reasons between a vendor and a TOR.
- **Notification Preferences** — vendor filters.
- **Watchlist Item** — TORs saved by vendors.
- **Showcase Entry** — approved vendor project or approach information.
- **Review and Audit Data** — classification reviews, reported inaccuracies, source status, and administrative actions.

**Categories (v1):** Web Application · Mobile Application · System Integration · Data Platform · Cybersecurity · AI / Analytics.

---

## 11. User interface

| User Type | Main Interfaces |
| --- | --- |
| Public User | Home, TOR Monitoring, TOR Listings, TOR Details, Public Dashboard, Vendor Showcase |
| Vendor | Dashboard, TOR Matches, TOR Listings, Saved TORs, Vendor Profile, Notification Settings |
| Administrator | Data Management, TOR Review, Vendor Management, System Monitoring |

---

## 12. Open issues

| Issues | Description |
| --- | --- |
| Data Availability | Draft-stage procurement information may not be available for all supported organizations. The system shall display only lifecycle stages provided by the official source. |
| Classification Accuracy | Automated software classification may produce uncertain or incorrect results. Low-confidence records shall be reviewed by an administrator before publication. |
| Budget Analysis | Advanced statistical comparisons depend on the availability of sufficient historical procurement data. |

---

## 13. Appendices

### 13.1 Glossary

| Term | Definition |
| --- | --- |
| TOR | Terms of Reference for a government buy |
| OCDS | Open Contracting Data Standard — BMA JSON packages |
| CGDCONTRACT | National e-GP contract/project REST API on data.go.th / ภาษีไปไหน |
| Reversed job board | Matches are pushed to vendors |
| Integrity flag | Prompt to look closer, not a legal finding |
| Fit score | Overlap of profile with TOR skills / category |
| Source of record | The government file or API — never TORRENT |

### 13.2 Tech stack

Next.js App Router · Node.js TypeScript/Express · MongoDB Atlas · Vertex AI (Gemini) · scheduled worker · no Playwright against government HTML.

### 13.3 Traceability Matrix

| Stories | FRs | UCs |
| --- | --- | --- |
| US-P1, US-P2 | FR-38, FR-39 | UC-11 |
| US-P3, US-P4, US-P5 | FR-2, FR-3, FR-7, FR-29, FR-30 | UC-1 |
| US-P6 | FR-39 | UC-1, UC-6 |
| US-P7, US-V10 | FR-18–FR-21 | UC-3 |
| US-P8, US-V11 | FR-23, FR-24 | UC-4 |
| US-P9 | NFR-18 | — |
| US-P10, US-G1 | FR-36 | UC-10 |
| US-V1, US-V2, US-V3 | FR-11, FR-25–FR-27 | UC-5, UC-7 |
| US-V4–US-V6 | FR-12–FR-17 | UC-2 |
| US-V7, US-V12 | FR-30 | UC-1, UC-8 |
| US-V8 | FR-22 | UC-8 |
| US-V9 | FR-28 | UC-9 |
| US-A1, US-A2 | FR-4, FR-5, FR-31, FR-32, FR-34 | UC-6 |
| US-A3 | FR-33, FR-34 | UC-12 |
| US-G2 | FR-35 | — |
| US-G3 | FR-37 | — |

---

*Extracted from the team SRS PDF (Torrent-5) into Markdown for the GitHub Wiki, including the architecture and use-case diagrams.*
