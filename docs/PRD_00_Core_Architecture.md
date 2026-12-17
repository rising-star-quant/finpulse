# PRD_00_Core_Architecture.md
**Version:** 1.1  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**System Type:** Semi-Automated, Modular Personal Financial Intelligence System  
**Primary Language:** English (with Hebrew domain/context notes where helpful)

---

## 1. Objective & System Philosophy
Design and build a **modular, semi-automated personal financial intelligence system** backed by a private **Google Drive Data Lake** and a centralized **Master Financial Database** (Google Sheets or structured JSON store).

### Core Design Principles
1. **Strict Modularity & Open-Closed Principle (Zero-Touch Existing Code):**
   - Every capability phase (`Phase 0` through `Phase 5`, plus the future advanced personal planning layer) must be implemented as an isolated, self-contained module/plugin.
   - Adding a new phase or feature must **never** require modifying working logic in previously completed phases.
   - Modules must communicate strictly through standardized data contracts and shared storage tables—never via direct cross-module code imports or shared mutable state.
2. **Strict Boundary Between LLM and Deterministic Code:**
   - **LLM responsibility:** Parsing/extracting structured fields from unstructured or semi-structured documents (e.g., Hebrew payroll PDFs such as Hilan, bank/credit CSV exports, pension/insurance statements, employment contracts) into a strictly typed schema, and generating contextual explanations or scenario narratives over pre-computed, verified metrics.
   - **Deterministic code (Python) responsibility:** All financial math, tax/credit checks, threshold evaluations, accrual reconciliations, leverage break-even calculations, deduplication (`Idempotency`), database writes, and audit logging. The LLM must **never** perform arithmetic, tax calculations, or rule pass/fail decisions on its own.
   - *הערה בעברית:* המודל לא מחשב מספרים ולא קובע חריגות בעצמו—הוא מחלץ נתונים מובנים או מנסח תובנות על בסיס תוצאות שכבר חושבו ואומתו בקוד.
3. **Data Sovereignty & Read-Only Safety:**
   - The system operates exclusively on files explicitly placed by the user into designated Google Drive folders (`Read-Only` ingestion from source files; `Write` restricted to designated database sheets/tables, audit logs, and archiving processed files).
   - No direct bank credential storage, no automated funds transfers, and no external execution side effects.
4. **Idempotency & Fault Isolation:**
   - Re-running the pipeline over already-processed files must be safe and produce zero duplicate records.
   - A failure in one file or one module must be logged and isolated without aborting unrelated files or modules.

---

## 2. Google Drive Data Lake Structure
Define a configurable root folder in Google Drive (default: `Finance_Vault/`) with clear domain separation:

* `00_Contracts/` — Employment contracts and compensation annexes used to establish a contract baseline (הצלבת חוזה שכר מול תלוש).
* `01_Salary_PDF/` — Monthly payslips (e.g., Hilan PDFs).
* `02_Bank_CSV/` — Bank checking account exports, credit card statement exports, and loan/mortgage schedules.
* `03_Pension_Reports/` — Quarterly/annual pension, provident fund (*gemel*), and *hishtalmut* (study fund) reports, plus pension clearinghouse (*Misleka*) exports.
* `04_Investments_Debt/` — Private investment portfolio reports and debt/loan details (e.g., grace loans, *Shpitzer* loans).
* `05_Insurance_Benefits/` — Insurance hub (*Har HaBituach*), policies, *Har HaKesef*, and social security / benefit records.
* `90_Config/` — System configuration, annual tax/contribution ceilings, and `user_profile.json` (planning profile).
* `99_Processed/` — Archive destination for successfully processed input files.

---

## 3. Orchestration & Plugin Lifecycle Requirements (No Code in PRD)
Build a central **Orchestrator** responsible for lifecycle management without embedding domain-specific business rules inside it:

1. **Module Discovery & Registration:** Automatically discover and load independent phase modules in a deterministic order (`Phase 0` contract baseline -> `Phase 1` to `Phase 4` domain ingestors -> `Phase 5` cross-domain evaluator).
2. **File Hashing & Deduplication (`Idempotency`):**
   - Compute a content hash (e.g., SHA-256) for each candidate file before extraction.
   - Check `Audit_Log` to skip files already processed with a successful status unless a forced re-run flag is explicitly provided.
3. **Standardized 4-Stage Module Pipeline:**
   - **Detect:** Determine whether a file matches the module's domain and supported format.
   - **Extract (LLM-assisted):** Convert document contents into a validated, schema-conformant structured payload; reject or flag malformed/incomplete extractions before calculation.
   - **Validate & Calculate (Deterministic Python):** Apply domain rules, cross-check against prior periods or baselines, compute derived metrics, and generate structured flags/warnings.
   - **Persist:** Write resulting records strictly to the module's own table/sheet and record execution status in `Audit_Log`.
4. **Archiving:** Move source files to `99_Processed/` only after persistence and audit logging succeed.

---

## 4. Centralized Database & Ownership Boundaries
Maintain a single logical database (`Master_Finance_DB`) with strict **single-writer ownership** per table/sheet:

* `Audit_Log` (Owner: `Orchestrator`) — Tracks every run and file: timestamp, module, file name, file hash, status (`SUCCESS`, `SKIPPED`, `FAILED`), error details, and summary counts.
* `Contract_Baseline` (Owner: `Phase 0`) — Expected compensation terms extracted from employment contracts (e.g., expected pensionable base, *hishtalmut* base, employer/employee contribution rates, annual leave/sick quotas) with explicit user-approval support before enforcement.
* `Salary_Monthly` (Owner: `Phase 1`) — Monthly payslip metrics, insured vs. non-insured earnings, employer/employee contributions, leave/sick accruals and usage, tax credits, and independent contribution recommendations.
* `Cashflow_Monthly` (Owner: `Phase 2`) — Actual bank/credit inflows and outflows, net pay reconciliation against payslips, debt repayments/interest, and monthly free cash flow.
* `Assets_And_Debt` (Owner: `Phase 3`) — Pension/provident/*hishtalmut* balances, private investment holdings, loan balances/rates, net financial worth (excluding real estate unless explicitly modeled), and leverage cost vs. after-tax return metrics.
* `Insurance_Benefits` (Owner: `Phase 4`) — Disability (*Ovdan Kosher Avoda*), survivor (*She'erim*), health/long-term care coverages, overlap detection, and benefit/allowance tracking.
* `Cross_Domain_Alerts` (Owner: `Phase 5`, `Read-Only` on prior tables) — Consolidated cross-domain findings, tax/cashflow/debt/insurance trade-offs, and prioritized action items.
* `User_Profile` (Owner: Manual config in `90_Config/`) — User goals, time horizons, risk tolerance, leverage stance, household context, and real estate/mortgage parameters.

---

## 5. Phased Roadmap Overview (Each Phase = Separate PRD & Module)
* **Phase 0 (Core & Contract Baseline):** Drive folder setup, orchestrator, idempotency, `Audit_Log`, and contract-to-baseline extraction/reconciliation.
* **Phase 1 (Salary, Pension & Tax MVP):** Monthly payslips (`01_Salary_PDF`), contribution verification, leave/sick accrual & negative-balance alerts, tax credit checks, and year-end independent pension contribution tracking (e.g., Section 45A).
* **Phase 2 (Bank, Cashflow & Debt):** Bank/credit CSV ingestion (`02_Bank_CSV`), net salary reconciliation, expense categorization, and monthly cash flow calculation.
* **Phase 3 (Investments, Savings & Leverage):** Pension/portfolio/loan ingestion (`03_Pension_Reports`, `04_Investments_Debt`), account/tax-bucket separation, and leverage break-even evaluation (loan interest vs. net after-tax return).
* **Phase 4 (Insurance & Benefits):** Insurance/benefit ingestion (`05_Insurance_Benefits`), coverage overlap checks, and family/special-needs benefit tracking.
* **Phase 5 (Cross-Domain Engine):** Multi-table rule evaluation connecting salary, tax, cashflow, debt, investments, and insurance.
* **Advanced Personal Planning Layer (Future Phase):** Consumes verified outputs plus expanded `User_Profile` data (retirement horizon, risk budget, spouse/family context, real estate & mortgage details) and uses an LLM planning engine for multi-scenario trade-off analysis while keeping all math deterministic and clearly separating planning analysis from licensed financial/tax/pension advice.

---

## 6. Acceptance Criteria (`Phase 0` Done)
* All `Finance_Vault/` directories and `Master_Finance_DB` schemas/tabs are defined and documented.
* Orchestrator dynamically loads modules, enforces SHA-256 idempotency, isolates per-file errors, and writes to `Audit_Log`.
* Adding a new phase module requires zero changes to `Orchestrator` or existing phase modules.
