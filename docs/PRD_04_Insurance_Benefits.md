# PRD_04_Insurance_Benefits.md
**Version:** 1.0  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**Module Name:** `phase_04_insurance`  
**Watched Drive Folder:** `Finance_Vault/05_Insurance_Benefits/`  
**Target Table/Sheet:** `Master_Finance_DB.Insurance_Benefits` (Single-Writer)  
**Read-Only Reference Tables:** `Master_Finance_DB.Salary_Monthly`, `Master_Finance_DB.Assets_And_Debt`, `90_Config/`  
**Primary Language:** English (with Hebrew insurance/benefit/social-security terminology notes)

---

## 1. Objective & Scope
Build the **Insurance & Benefits module (`phase_04_insurance`)** to ingest insurance hub (*Har HaBituach* / הר הביטוח), policy summaries, *Har HaKesef* (הר הכסף) records, and social security / allowance / benefit statements (*Bituach Leumi* / ביטוח לאומי) from `Finance_Vault/05_Insurance_Benefits/`, detect coverage overlaps or gaps, track family/special-needs benefit statuses, and persist results to `Insurance_Benefits` without modifying `Orchestrator` or `Phase 0`–`Phase 3` code.

### In Scope
* Parsing insurance reports, policy schedules, *Har HaBituach* / *Har HaKesef* exports, and social security / benefit documents from `Finance_Vault/05_Insurance_Benefits/`.
* Classifying coverages and benefits across key categories: disability / loss of working capacity (*Ovdan Kosher Avoda* / אובדן כושר עבודה), survivor (*She'erim* / שאירים), health/surgical/critical illness (*בריאות / ניתוחים / מחלות קשות*), long-term care (*סיעוד*), and public/family allowances (*קצבאות / ביטוח לאומי*).
* Deterministic detection of potential duplicate coverages across policies/funds, waiting-period or occupational-definition caveats, and benefit/eligibility tracking (including special-needs / dependent child benefit or tax-credit eligibility flags).

### Out of Scope
* Modifying `Salary_Monthly`, `Cashflow_Monthly`, `Assets_And_Debt`, or `Audit_Log` directly (except through standard `Orchestrator` audit hooks).
* Automated insurance policy cancellation, switching, or legal/tax benefit filing.
* Multi-domain cross-prioritization across all financial tables (belongs to `Phase 5` and the Advanced Personal Planning Layer).

---

## 2. Input Contract & Preconditions
* **Source Folder:** `Finance_Vault/05_Insurance_Benefits/` (files moved to `Finance_Vault/99_Processed/` only after successful persistence and audit logging).
* **Supported Formats:** PDF reports/policies, CSV/Excel exports, and structured text/tabular summaries.
* **Reference & Configuration Inputs:**
  * Read-only summaries from `Salary_Monthly` (e.g., insured salary / gross pay context) and `Assets_And_Debt` (e.g., pension/provident coverages) to flag overlaps or gaps against active payroll/pension records.
  * Configurable thresholds and rules in `90_Config/` (e.g., target coverage ratios, overlap alert rules, and family/special-needs benefit review reminders).

---

## 3. Structured Extraction Schema (LLM -> Typed Payload, No Code)
Because insurance reports (*הר הביטוח*), carrier policies, and social security documents vary in layout and terminology, an LLM-assisted extractor may parse documents into a strictly typed payload validated before any deterministic calculation runs. Missing or conditional policy clauses must be surfaced explicitly rather than guessed.

### Required Extracted Fields per Policy / Benefit Record
* **Record & Coverage Metadata:**
  * `insurer_or_agency_name`, `policy_or_claim_id_masked`, `document_date` or `effective_as_of_date` (YYYY-MM-DD), `status` (`ACTIVE`, `LAPSED`, `PAID_UP`, `PENDING`, `OTHER`).
  * `coverage_or_benefit_type` (`DISABILITY_AKA`, `SURVIVOR_SHEERIM`, `HEALTH_MEDICAL`, `LONG_TERM_CARE_SIUD`, `PUBLIC_BENEFIT_ALLOWANCE`, `OTHER`).
* **Financial & Terms Fields:**
  * `monthly_premium_ils` (for insurance policies) or `monthly_benefit_amount_ils` (for allowances/benefits).
  * `sum_insured_or_monthly_payout_ils` (סכום ביטוח / קצבה חודשית מבוטחת).
  * `waiting_period_days` (תקופת המתנה) and `occupational_definition_summary` (הגדרה עיסוקית / מקצועית, if stated).
  * `beneficiary_or_dependent_notes` (שאירים / מוטבים / זכאות משפחתית או ילד עם מוגבלות, if stated).

---

## 4. Deterministic Calculation & Validation Rules (Python Only)
All arithmetic, overlap checks, and status evaluations must execute deterministically in Python after schema validation:

1. **Premium & Benefit Aggregation:**
   * Deduplicate overlapping reports for the same policy/benefit and compute total active monthly insurance premiums (`total_monthly_premiums_ils`) and active monthly benefits (`total_monthly_benefits_ils`) by category.
2. **Duplicate Coverage & Gap Detection:**
   * Flag multiple active policies covering the same risk category (e.g., overlapping disability / *אובדן כושר עבודה* or *בריאות* policies) for manual review of potential over-insurance or redundant premiums.
   * Flag policies with missing key terms (`waiting_period_days` or `occupational_definition_summary` unparsed) or status anomalies (`LAPSED` / `PENDING` on an expected active policy).
3. **Family & Special-Needs Benefit Tracking:**
   * Track active benefit/allowance records and flag required periodic reviews or status transitions (such as dependent/special-needs benefit or tax-credit status tracking) so nothing is overlooked when family circumstances or ages change.

---

## 5. Output Contract (`Master_Finance_DB.Insurance_Benefits` & `Audit_Log`)
* **Primary Output Table:** `Insurance_Benefits` (canonical records per policy/benefit + summary metrics keyed by insurer/agency, policy/claim ID, coverage type, and effective date for idempotent upserts).
* **Audit & Risk Flags:** Structured overlap warnings, missing-clause flags, and benefit review alerts for consumption by `Phase 5` and the Advanced Personal Planning Layer.
* **Audit Trail:** `Orchestrator` records run status, file hash, parsed record count, and any validation/extraction warnings in `Audit_Log`.

---

## 6. Acceptance Criteria (`Phase 4` Done)
* Ingesting sample insurance (*Har HaBituach* / policy) and benefit (*Bituach Leumi*) files from `05_Insurance_Benefits/` populates `Insurance_Benefits` accurately without duplicate rows on re-run.
* Monthly premiums, active benefits, duplicate coverage flags, and missing-term/status warnings are computed deterministically in Python.
* All existing modules (`Orchestrator`, `Phase 0`–`Phase 3`) remain completely untouched.
