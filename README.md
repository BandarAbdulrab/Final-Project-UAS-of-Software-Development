# Kedai Paradise — Point-of-Sale (POS) & Finance System

[![Live App](https://img.shields.io/badge/Live_Demo-kedaiparadise.my.id-1B4D3E?style=for-the-badge&logo=google-chrome&logoColor=white)](https://kedaiparadise.my.id)
[![Figma Prototype](https://img.shields.io/badge/Figma-26_Screen_Prototype-0ACF83?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/proto/pKPToOFvliQBiRkbhwtdYP/Untitled?node-id=2-2&p=f&t=BggxTe7vldWUSmHM-1&scaling=contain&content-scaling=responsive&page-id=0%3A1&starting-point-node-id=2%3A2)
[![PHP 8.2](https://img.shields.io/badge/PHP-8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)](08_Source_Code/kedai_paradise/)
[![MySQL / MariaDB](https://img.shields.io/badge/MySQL_InnoDB-11_Tables_3NF-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](05_Database/)
[![QA Status](https://img.shields.io/badge/QA_Verification-100%25_PASS-16A34A?style=for-the-badge)](07_Testing/)
[![Lighthouse Mobile](https://img.shields.io/badge/Lighthouse_Mobile-Perf_95_|_A11y_95_|_CLS_0-F59E0B?style=for-the-badge&logo=lighthouse&logoColor=white)](07_Testing/Proofs/Lighthouse_Mobile_Audit_Run2.pdf)

A compact, cloud-hosted web **Point-of-Sale (POS), Live Kitchen Queue, and Automated Financial Control System** built for **Kedai Paradise** (RT 01 RW 02, Kandang Gampang, Purbalingga, Central Java) as the Final Project (UAS) for **Software Development (Pengembangan Perangkat Lunak / PPL — 4 SKS)** by **Group 5 (Kelompok 5)**, Informatics Study Program, Faculty of Science and Technology, **UIN Prof. K.H. Saifuddin Zuhri Purwokerto (2026)**.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Live Application & Demo Credentials](#live-application--demo-credentials)
- [Key Features & Role-Based Access Control (RBAC)](#key-features--role-based-access-control-rbac)
- [Automatic 3-Pool Fund Allocation & Frozen Snapshots](#automatic-3-pool-fund-allocation--frozen-snapshots)
- [Live Application Previews](#live-application-previews)
- [System Architecture & Database Schema](#system-architecture--database-schema)
- [Security Architecture (Defense-in-Depth)](#security-architecture-defense-in-depth)
- [Quality Assurance, Traceability & NFR Benchmarks](#quality-assurance-traceability--nfr-benchmarks)
- [Repository Structure (SDLC 01–09)](#repository-structure-sdlc-0109)
- [Deployment & Local Staging Setup](#deployment--local-staging-setup)
- [Software Configuration Management (SCM)](#software-configuration-management-scm)
- [Team — Group 5 (Kelompok 5)](#team--group-5-kelompok-5)

---

## Project Overview

Direct field observation and interviews conducted on **23 September 2026** at Kedai Paradise (owned by **Bapak Fajar** and managed daily by **Ibu Fitri**, operating **08:00–22:00 WIB** with **10 dine-in tables + Take Away**) identified five operational pain points:

1. **Manual order calculations** during peak hours leading to slow checkout and arithmetic mistakes.
2. **Paper-book income recaps** disconnected from counter transactions and hard to summarize by period.
3. **Unrecorded static QRIS payments**, making mobile-banking transfers hard to reconcile per order.
4. **No structured order numbering, kitchen queue, processing duration, or menu variant/modifier tracking.**
5. **No visibility into per-order cost (HPP), net profit, expenses, or fund allocation** for ingredient restocking and operating bills.

**Design Philosophy:** Because Kedai Paradise operates as a family business, the system is deliberately kept **fast, compact, and 100% Bahasa Indonesia** in the staff UI (excluding heavy complexity such as raw-ingredient inventory, barcodes, discounts, taxes, and payment-gateway fees) while enforcing strict financial integrity, auditability, and cloud HTTPS security per **SRS Revision D.2 (`SRS-KP-2026-01`)**.

---

## Live Application & Demo Credentials

- **Production Cloud URL:** https://kedaiparadise.my.id *(HTTPS TLS 1.3 enforced)*
- **Automated QA Test Suite:** https://kedaiparadise.my.id/test_suite.php *(Admin demo login required)*
- **Interactive Figma Prototype (26 Screens):** [Open Figma Prototype](https://www.figma.com/proto/pKPToOFvliQBiRkbhwtdYP/Untitled?node-id=2-2&p=f&t=BggxTe7vldWUSmHM-1&scaling=contain&content-scaling=responsive&page-id=0%3A1&starting-point-node-id=2%3A2)

> **Dual-Database Isolation:** Logging in with the testing accounts below automatically routes your session to the isolated demo database (`kedr1182_kedaipar_test`, indicated by the yellow **`DEMO DB`** navbar badge) so the live production database (`kedr1182_kedaipar_live`) remains completely clean.

| Role | Username | Password | Display Profile | Accessible Modules |
| :--- | :--- | :--- | :--- | :--- |
| **Admin (Demo)** | `admin_test` | `Admin#12345` | Ibu Fitri (Admin Demo) | All **11 modules** + Automated QA Suite |
| **Cashier (Demo)** | `kasir_test` | `Admin#12345` | Dewi Lestari (Kasir Demo) | **5 operational modules** (no HPP, profit, finance, or Void) |

---

## Key Features & Role-Based Access Control (RBAC)

Implements all **15 Functional Requirements (`SRS-F01`–`SRS-F15`)** and **31 Business Rules (`BR-01`–`BR-31`)**:

| Module | SRS Ref | Cashier (`kasir`) | Admin / Owner (`admin`) |
| :--- | :---: | :---: | :---: |
| **Authentication, HTTPS & Rate Limiting (5 fails / 15 min)** | F01 | Yes | Yes |
| **Role-Based Dashboard** (2 operational counters vs. 6 financial KPIs + 7-day chart) | F11 | Compact View | Full Executive View |
| **Cashier POS, Dynamic Category Pills & Modifier Modal** (max 5 groups / 10 items) | F04 | Yes | Yes |
| **Cash (underpayment block + change) & Static QRIS** (mandatory m-banking check) | F05 | Yes | Yes |
| **Atomic Checkout, Frozen Modifier Snapshot & Thermal Receipt (58mm/80mm)** | F06, F07 | Yes | Yes |
| **Live Kitchen Queue** (15s AJAX refresh, elapsed timer, fulfillment duration) | F08 | Yes | Yes |
| **Transaction History, Sorting & Dual Export (CSV + Print/PDF A4)** | F09 | Today Only (No Cost/Profit) | All Periods + Full Audit |
| **Full-Order Void with Audit Trail** (mandatory 3–255 char reason, irreversible) | F09 | Blocked (`HTTP 403`) | Full Access |
| **End-of-Day Cash Closing (`Tutup Kasir`) & Stale Flag (`Perlu disimpan ulang`)** | F15 | Read-Only | Create / Overwrite |
| **Menu Catalog & Modifier Management** (margin warning, soft-deactivate, sold-out) | F03 | Toggle `Habis` Only | Full CRUD |
| **Manual Income & Expense Ledger** (tagged to Restock / Operating / Profit pool) | F14 | Blocked (`HTTP 403`) | Full CRUD + Export |
| **Sales, 3-Pool Reconciliation & Menu Performance Reports** | F10, F13 | Blocked (`HTTP 403`) | Full View + CSV/PDF |
| **User Management (`Akun Saya` self-password for all)** | F02 | Own Password Only | Full CRUD (Soft-Deactivate) |
| **Store Identity, Table Count, 3-Pool % & Static QRIS Upload** | F12 | Blocked (`HTTP 403`) | Full Access |

---

## Automatic 3-Pool Fund Allocation & Frozen Snapshots

Every saved checkout atomically computes cost, gross profit, and virtual fund allocation in whole Rupiah integers (`INT`, zero floating-point drift):

```text
Effective Unit Price = Base Price + SUM(Selected Modifier Extra Prices)
Total Cost (HPP)     = SUM( (Base Cost + SUM(Modifier Extra Costs)) × Quantity )
Gross Profit         = Total Revenue − Total Cost

Pool 01 — Restock (Belanja Bahan) = Total Cost
Pool 02 — Operating (Operasional) = ROUND( (operating_percent / 100) × Gross Profit )
Pool 03 — Net Profit (Laba Bersih) = Gross Profit − Operating

Strict Invariant:  alloc_restock + alloc_operating + alloc_profit === Total Revenue  (0 Rupiah delta)
```

- **Verified Example (`TC-D17`):** `Total = Rp61.000`, `Total Cost = Rp35.500`, `Operating = 50%` → `Gross Profit = Rp25.500`, `Restock = Rp35.500`, `Operating = Rp12.750`, `Profit = Rp12.750` (`Sum = Rp61.000`).
- **Anti Double-Counting (`BR-10`, `BR-11`):** Sales come strictly from `transactions WHERE status <> 'void'`, while `finance` records non-sales income and manual expenses only. In `reports.php`, `SUM(3 Pool Final Balances) === Net Cash Balance` (`✓ Saldo sesuai`).
- **Frozen Modifier Snapshots (`BR-05`, `BR-21`, `TC-D14`):** `order_item_modifiers` stores a frozen copy of chosen modifier names, extra prices, and extra costs with **no foreign key** to setup tables—future price edits or deletions never corrupt historical receipts or reports.

---

## Live Application Previews

| Admin Executive Dashboard (`dashboard.php`) | Cashier POS & Cart Merging (`pos.php`) |
| :---: | :---: |
| ![Admin Dashboard](07_Testing/Proofs/P1-02.png) | ![Cashier POS](07_Testing/Proofs/P3-06.png) |
| **3-Pool Financial Reconciliation (`reports.php`)** | **Automated QA Test Suite — 12/12 PASS (`test_suite.php`)** |
| ![Financial Summary](07_Testing/Proofs/P6-02.png) | ![Automated QA Suite](07_Testing/Proofs/P7-04.png) |

---

## System Architecture & Database Schema

- **3-Tier Hosted Cloud Architecture:**
  - **Presentation:** Semantic HTML5, Tailwind CSS (mobile-first, verified zero overflow at `360px`), Vanilla ES6 JavaScript (`fetch`/AJAX), CSS `@media print` (58mm/80mm thermal receipts & A4 Landscape reports).
  - **Application Logic:** Modular **PHP 8.2.36** (**52 source files / 10,049 lines of code**), centralized `includes/report_queries.php` ensuring **Screen = Print/PDF = CSV**, native streaming `fputcsv()`.
  - **Data & Backup Layer:** **MySQL / MariaDB InnoDB (`utf8mb4`, `Asia/Jakarta +07:00`)** with **11 tables in 3NF**, credentials stored outside `public_html` (`private/config.local.php`), and automated daily `mysqldump` cron script (`scripts/backup_db.sh`, 30-day retention).

<p align="center">
  <img src="03_Diagrams/ERD_Crows_Foot.png" alt="ERD Crow's Foot 11 Tables" width="85%">
  <br><em>Entity Relationship Diagram (Crow's Foot) — 11 Normalized InnoDB Tables</em>
</p>

**Key Database Safeguards:**
- `transactions.order_date` (`DATE GENERATED ALWAYS AS (DATE(date)) STORED`) + `UNIQUE KEY uq_order_no_per_day (order_date, order_no)` with 3× retry on duplicate-key race conditions (`BR-06`).
- `CHECK constraint chk_trx_void` enforcing `void_reason` (3–255 chars) and `voided_at` whenever `status = 'void'`.
- `cash_closings` (`UNIQUE closing_date`) audit-only drawer reconciliation decoupled from `finance` (`BR-28`) with live stale-closing detection (`BR-31`).
- `login_attempts` indexed on `(username, attempted_at)` and `(ip_address, attempted_at)` for 5-failure / 15-minute brute-force lockout (`BR-29`).

---

## Security Architecture (Defense-in-Depth)

All `SRS-NF07` security controls are verified **100% PASS** on live cloud hosting:

- **Transport & Headers:** Forced HTTP → HTTPS `301` redirect, **TLS 1.3** (valid YR2 cert), **HSTS** (1 year), `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, strict **CSP**, and removed `X-Powered-By` header.
- **Session & Auth:** `password_hash()` (**bcrypt**), sliding 30-minute idle timeout cookies (`Secure`, `HttpOnly`, `SameSite=Strict`), `HTTP 401 JSON` on expired API sessions, and **5-attempt / 15-minute Login Rate Limiting** (`TC-D27`).
- **Injection & CSRF Defense:** 100% **PDO Prepared Statements** (`ATTR_EMULATE_PREPARES = false`), server-side sort/delimiter whitelisting (`sort=1;DROP` → `HTTP 400`), `htmlspecialchars()` XSS escaping, case-insensitive HTTP/2 **CSRF tokens** (`HTTP 403` when missing), and single-use **`checkout_token`** (`HTTP 409` on replay).
- **Access & File Hardening:** Server-enforced RBAC (`HTTP 403` for Cashier on Admin pages, Void API, and Admin CSVs), `13/13` restricted paths (`/config/`, `/includes/`, `/lang/`, `/sql/`, `/scripts/`, `/uploads/`, `*.md`) returning `HTTP 403`, MIME/image validation (`finfo` + `getimagesize`), and PHP execution blocked in `/uploads/`.
- **CSV Export Safety:** **UTF-8 BOM (`EF BB BF`)**, **RFC 4180 CRLF**, comma & semicolon delimiters, and single-quote (`'`) prefixing against **CSV Formula Injection** (`=`, `+`, `-`, `@`, `TC-D04`).

---

## Quality Assurance, Traceability & NFR Benchmarks

Verified on `https://kedaiparadise.my.id` (`kedr1182_kedaipar_test`) across **20–23 November 2026** via internal cross-module peer-group testing by Group 5:

| Verification Stream | Result | Highlights & Evidence |
| :--- | :---: | :--- |
| **8-Phase Manual QA** | **54 / 54 PASS (100%)** | Full E2E functional, RBAC, void, 3-Pool DB audit, and post-patch smoke regression |
| **Internal Peer-Group Test Plan** | **48 / 48 PASS (100%)** | All 9 modules cross-tested by Group 5 teammates + 21 embedded live proof screenshots |
| **Automated QA Suite (`test_suite.php`)** | **12 / 12 PASS (100%)** | Unit, Integration & System assertions (`TC-D01`–`TC-D28`) |
| **Live Defects & Post-QA Patches** | **7 / 7 Fixed + 15 Patches** | Resolved across 19 files (`BUG-01`–`BUG-07`, incl. HTTP/2 CSRF & checkout token rotation); **0 blockers** |
| **SRS Traceability (Rev. D.2)** | **14/15 F • 30/31 BR • 28/30 TC-D** | Only 1 minor documented UX note (`NOTE-06`: remove & re-add cart modifiers) + Day 10 cutover tasks |
| **Live Cloud Latency (`NF01`/`NF02`)** | **100% Within Ceilings** | POS `0.37–1.24s` (≤3s), Checkout `0.40s` (≤4s), Report `0.82s` (≤6s), Sort `0.13s` (≤2s), CSV `0.11s` (≤5s) |
| **Lighthouse 13.5.0 Mobile (Slow 4G)** | **Perf 95 • A11y 95 • CLS 0** | FCP `2.3s`, LCP `2.3s`, TBT `0 ms`, first-party payload only `7.2 KiB` |
| **Responsiveness & Usability (`NF05`/`NF06`)** | **5/5 Views Zero Overflow** | Verified `360/360 px` across POS, modal, queue, history & reports; 4-item timed pilot **26.17s** (3.4× faster than 90s) |
| **CSV Parity Audit (`NF13`)** | **11 / 11 Exact Match** | Python/pandas byte-level audit confirmed UTF-8 BOM, 26 CRLF, and **0 Rupiah delta** |

---

## Repository Structure (SDLC 01–09)

```text
Final-Project-UAS-of-Software-Development/
├── 01_Case_Study/
│   └── Case_Study_Report_Kedai_Paradise_Group5.pdf             # Field observation & interview report (17 pages)
├── 02_SRS_SKPL/
│   └── SRS_Kedai_Paradise_Rev_D2_Group5.pdf                    # IEEE 830 / GL01A SRS Rev. D.2 (62 pages)
├── 03_Diagrams/
│   ├── Use_Case_Diagram.png                                    # Actors & system use cases
│   ├── DFD_Level_0_Context.png                                 # Context diagram
│   ├── DFD_Level_1.png                                         # 8 processes (P1–P8) & 11 data stores (D1–D11)
│   ├── Class_Diagram.png                                       # Domain & service structure
│   ├── ERD_Crows_Foot.png                                      # 11-table relational ERD (Crow's Foot)
│   └── ERD_Chen_Notation.png                                   # Conceptual ERD (Chen notation)
├── 04_UI_Design/
│   ├── UI_Mockup_Kedai_Paradise_Figma.pdf                      # 26-screen Figma mockup export
│   └── UI_Specification_Kedai_Paradise.md                      # Detailed component & interaction spec
├── 05_Database/
│   ├── production_live.sql                                     # Clean 11-table production DDL & seed
│   └── testing_demo.sql                                        # Isolated demo DB schema & 15-item seed
├── 06_Implementation_Plan/
│   └── Implementation_Plan_Kedai_Paradise_Rev_D2.md            # 10-day implementation playbook & conventions
├── 07_Testing/
│   ├── Test_Plan_Kedai_Paradise_POS_Kelompok5.pdf              # Original blank Test Plan specification (20 pages)
│   ├── Test_Plan_Hasil_Pengujian_Internal_Kedai_Paradise_POS_Kelompok5.pdf  # Completed Peer-Group Test Report (48/48 + 12/12 PASS)
│   ├── Internal_QA_Traceability_and_NFR_Report_Kelompok5.pdf   # Combined QA, Traceability & NFR Audit (12 pages)
│   ├── Tugas1_Test_Case_6_Skenario_Kelompok5.pdf               # 6-Scenario Unit/Integration/System assignment
│   └── Proofs/                                                 # 89 timestamped screenshots, Proofs.pdf & Lighthouse PDFs
├── 08_Source_Code/
│   ├── kedai_paradise/                                         # Live web root (52 files, 10,049 LOC, PROSEDUR.md)
│   └── private/                                                # External DB config template (outside public_html)
├── 09_Final_Deliverables/
│   ├── Laporan_Akhir_Lengkap_Kedai_Paradise_POS_Kelompok5.pdf  # Comprehensive 7-chapter Final UAS Report (Bahasa Indonesia)
│   └── Presentasi_UAS_Kedai_Paradise_POS_Kelompok5.pptx        # 16-slide Widescreen UAS Presentation Deck
├── Latihan_Identifikasi_Item_Konfigurasi_SCM_Kelompok5.pdf     # SCM: 10 CIs, 3 Baselines & 6 Change Control Records
└── README.md
```

---

## Deployment & Local Staging Setup

### 1. Local Staging (XAMPP / Laragon)
1. Copy `08_Source_Code/kedai_paradise/` into your web root (e.g., `htdocs/kedai_paradise` or Laragon `www/kedai_paradise`) and place `08_Source_Code/private/` **one level outside** the public web root.
2. Create two MySQL/MariaDB databases (`kedai_paradise` and `kedai_paradise_test`) with `utf8mb4_unicode_ci`.
3. Import `05_Database/production_live.sql` into `kedai_paradise` and `05_Database/testing_demo.sql` into `kedai_paradise_test`.
4. Update DB credentials and `'env' => 'development'` in `private/config.local.php`.
5. Open `http://localhost/kedai_paradise/login.php` and sign in with `admin_test` / `Admin#12345`.

### 2. Cloud Production Hosting (cPanel / Apache / HTTPS)
1. Upload `08_Source_Code/kedai_paradise/` into `public_html/` and place `private/config.local.php` + `private/.my.cnf` outside `public_html/`.
2. Import `05_Database/production_live.sql` via phpMyAdmin, set `'env' => 'production'` (`display_errors = Off`), and enable SSL/AutoSSL (HTTPS TLS 1.2+/1.3).
3. **Pre-Launch Cutover Checklist:** Schedule `scripts/backup_db.sh` via cPanel Cron Jobs at `23:30 WIB` daily (30-day retention), delete `test_suite.php` and `print_test.html` from `public_html/`, rotate default passwords, set `table_count = 10`, and upload the shop's real QRIS image. See [`08_Source_Code/kedai_paradise/PROSEDUR.md`](08_Source_Code/kedai_paradise/PROSEDUR.md) for backup restore (< 10 min) and >5-minute internet outage SOPs.

---

## Software Configuration Management (SCM)

Documented in [`Latihan_Identifikasi_Item_Konfigurasi_SCM_Kelompok5.pdf`](Latihan_Identifikasi_Item_Konfigurasi_SCM_Kelompok5.pdf):
- **10 Configuration Items (`CI-01`–`CI-10`)** across 5 categories: Documents, Data, Code, Testing, and Release.
- **3 Locked Baselines:** `Baseline 1` (Requirements & Design), `Baseline 2` (Code & Testing `v1.0.2`), and `Baseline 3` (Production Release `v1.0.0`), while `CI-05` (`testing_demo.sql`) remains version-controlled as a dynamic testing dataset.
- **6 Change Control Records (`CR-01`–`CR-06`)** tracing schema expansion (`9 → 11` tables), production bug fixes (e.g., HTTP/2 CSRF commit `bf69fc4`), Test Plan updates, and Day 10 cutover sanitization.

---

## Team — Group 5 (Kelompok 5)

**Program Studi Informatika — Fakultas Sains dan Teknologi**  
**UIN Prof. K.H. Saifuddin Zuhri Purwokerto (2026)**  
**Course:** Pengembangan Perangkat Lunak (PPL — 4 SKS) • **Lecturer:** Iif Alfiatun Mukaromah, M.Kom.

| No | Name | NIM | Role |
| :-: | :--- | :---: | :--- |
| 1 | **Bandar Qaid Ahmed Abdulrab** | `244110601013` | Group Leader / Lead Developer & QA Lead |
| 2 | **Rio Alwi Syahputra** | `244110601045` | Project Manager / Project Coordinator |
| 3 | **Abdulhamid Hilal Kabir** | `244110601001` | System Analyst |
| 4 | **Aziz Febriyanto** | `244110601011` | Lead Internal Tester & Requirements Analyst |
| 5 | **Ariqoh Nahdif Febrians** | `244110601008` | Database Engineer & Documentation |
| 6 | **Muhammad Faris Fadhilah** | `244110601035` | UI/UX Designer |
