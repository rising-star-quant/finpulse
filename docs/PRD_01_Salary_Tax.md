# PRD_01_Salary_Tax.md
**Version:** 1.0  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**Module Name:** `phase_01_salary_tax`  
**Watched Drive Folder:** `Finance_Vault/01_Salary_PDF/`  
**Target Table/Sheet:** `Master_Finance_DB.Salary_Monthly` (Single-Writer)  
**Primary Language:** English (with Hebrew domain/payslip terminology notes)

---

## 1. Objective & Scope
Build the **Salary, Pension & Tax MVP module (`phase_01_salary_tax`)** to ingest monthly payroll PDFs (specifically designed around Hilan payroll slips, while remaining adaptable to similar structured payslips), extract verified fields into a strict schema, compute deterministic payroll/pension/tax/leave metrics, detect anomalies or missed tax opportunities, and persist results to `Salary_Monthly` without modifying `Orchestrator` or `Phase 0` code.

### In Scope
* Parsing monthly payslip PDFs from `Finance_Vault/01_Salary_PDF/`.
* Extracting gross earnings, pensionable/insured bases, employer/employee contributions (pension/provident and *hishtalmut* / study fund), leave (*hofesha*) and sick (*mahala*) balances/accruals/usage, tax credits (*nekudot zikuy*), marginal tax rate, and payroll-recommended independent pension contribution (e.g., Section 45A / *se'if 45a*).
* Deterministic validation, month-over-month continuity checks, optional reconciliation against `Contract_Baseline` (from `Phase 0`), and anomaly/tax-opportunity flagging.

### Out of Scope
* Bank account or credit card transaction matching (belongs to `Phase 2`).
* Full investment portfolio balances, loan amortization, or multi-year retirement cash-flow projections (belongs to `Phase 3` and the Advanced Personal Planning Layer).
* Direct tax filing or automated fund transfers.

---

## 2. Input Contract & Preconditions
* **Source Folder:** `Finance_Vault/01_Salary_PDF/` (files moved to `Finance_Vault/99_Processed/` only after successful persistence and audit logging).
* **Supported Format:** PDF payslips (single-page or multi-page, including summary/employee-notice pages such as *"הודעה לעובד"*).
* **Optional Reference Data:**
  * Active `Contract_Baseline` row(s) from `Master_Finance_DB` (if present from `Phase 0`).
  * Annual tax/ceiling configuration from `90_Config/` (e.g., tax year 2026 ceilings, maximum negative leave threshold such as `-5.0` days).
  * Prior month(s) records in `Salary_Monthly` for continuity and cumulative reconciliation.

---

## 3. Structured Extraction Schema (LLM -> Typed Payload, No Code)
The LLM extraction step must parse raw PDF text/layout into a strictly typed structured record (validated by schema rules before any calculation runs). Any required numeric or date field that cannot be reliably parsed must be surfaced explicitly as null/missing rather than guessed.

### Required Extracted Fields per Payslip
* **Identification & Period:**
  * `employee_id`, `employer_name`, `pay_period_month` (1–12), `pay_period_year` (YYYY), `pay_date` (if present), `document_page_count`.
* **Earnings & Bases (Monthly & Cumulative YTD):**
  * `base_salary` (משכורת בסיס)
  * `additional_salary` (שכר נוסף)
  * `overtime_pay` (שעות נוספות / תשלום מיוחד)
  * `expense_reimbursements` (הוצאות — נסיעות, כלכלה, etc.)
  * `leave_deduction_amount` (קיזוז חופשה in ILS, if negative/deducted)
  * `gross_taxable_monthly` and `gross_taxable_ytd` (ברוטו למס הכנסה)
  * `gross_ni_monthly` and `gross_ni_ytd` (ברוטו לביטוח לאומי)
  * `pension_insured_base_monthly` and `pension_insured_base_ytd` (שכר מבוטח לקצבה/פנסיה)
  * `hishtalmut_insured_base_monthly` and `hishtalmut_insured_base_ytd` (שכר מבוטח לקרן השתלמות)
  * `net_pay_monthly` (נטו לתשלום)
* **Taxes, Tax Credits & Deductions:**
  * `income_tax_monthly` and `income_tax_ytd` (מס הכנסה)
  * `ni_monthly` and `ni_ytd` (ביטוח לאומי)
  * `health_tax_monthly` and `health_tax_ytd` (ביטוח בריאות)
  * `marginal_tax_rate_pct` (אחוז מס שולי)
  * `tax_credit_points_total` (סה"כ נקודות זיכוי)
  * `reserve_duty_credit_points` (נ.ז. מילואים, if listed separately)
  * `has_child_under_19_flag` / dependent child indicator (ילדים עד גיל 19)
* **Pension & Study Fund (*Hishtalmut*) Contributions (Monthly & YTD):**
  * Active pension/provident provider name(s) & account/fund code(s) (e.g., tracking fund switches such as Menora to Infinity).
  * `pension_employee_monthly`, `pension_employer_monthly`, `severance_employer_monthly` (פיצויים), and corresponding YTD totals.
  * `hishtalmut_provider_name`, `hishtalmut_employee_monthly`, `hishtalmut_employer_monthly`, and corresponding YTD totals.
* **Leave & Sick Accruals and Balances:**
  * Leave (*חופשה*): `annual_quota_days`, `prev_balance_days`, `monthly_accrual_days`, `monthly_used_days`, `ytd_used_days`, `current_balance_days`.
  * Sick (*מחלה*): `annual_quota_days`, `prev_balance_days`, `monthly_accrual_days`, `monthly_used_days`, `ytd_used_days`, `current_balance_days`.
* **Payslip Tax / Savings Recommendations (e.g., *"הודעה לעובד"*):**
  * `recommended_independent_savings_annual` (המלצה לחסכון עצמאי משוער שנתי)
  * `recommended_tax_savings_annual` (חסכון במס משוער)

---

## 4. Deterministic Calculation & Validation Rules (Python Only)
All arithmetic, comparisons, and rule evaluations must run deterministically in Python after schema validation:

1. **Uninsured Earnings Gap Calculation:**
   * Compute monthly and YTD uninsured earnings gaps (`gross_taxable - pension_insured_base` and `gross_taxable - hishtalmut_insured_base`), tracking non-pensionable components (such as *שכר נוסף*, overtime, travel/meal allowances, or *havra'a* / convalescence pay).
2. **Contribution Rate & Base Verification:**
   * Verify effective employee and employer contribution percentages against insured bases (e.g., pension employee/employer/severance rates and *hishtalmut* employee/employer rates).
   * Flag any month where the pensionable base drops below standard base salary (e.g., due to leave deduction / *קיזוז חופשה*) and quantify the resulting contribution impact.
   * Detect fund provider or account changes across months (e.g., switch from one pension fund to another) and emit an informational/verification flag to check continuity of balances and survivor (*she'erim*) coverage.
3. **Leave & Sick Balance Reconciliation:**
   * Reconcile `current_balance_days` against `prev_balance_days + monthly_accrual_days - monthly_used_days` (accounting for explicit pay deductions in days if applicable) and flag any discrepancy between reported balance and expected balance.
   * Flag negative leave balances and trigger a warning when leave balance approaches or hits configured negative limits (e.g., worse than `-4.0` days or hitting `-5.0` days).
   * Track sick days used in the period and verify sick balance ceiling behavior (e.g., cap at `90.0` days).
4. **Tax Credit & Year-End Independent Contribution Tracking:**
   * Flag tax credit points for review when dependent child indicators exist or when reserve duty credits appear/change mid-year, prompting verification of eligible credits (including special-needs / incapable-child tax credits under Section 45 if applicable and not yet claimed by either spouse).
   * Surface the latest recommended independent pension contribution amount (e.g., Section 45A) and estimated tax credit savings for year-end action before December 31, clearly noting that contributions apply to the current tax year (with retroactive refund claims applying only to prior years where contributions were already made without claiming credit).
5. **Contract Baseline Reconciliation (When Available):**
   * If a `Contract_Baseline` exists for the period, compare contracted base salary, insured bases, contribution percentages, and annual leave/sick quotas against actual payslip values and log every variance.

---

## 5. Output Contract (`Master_Finance_DB.Salary_Monthly` & `Audit_Log`)
* **Primary Output Table:** `Salary_Monthly` (one canonical record per employee/year/month, supporting safe upsert/idempotency by unique period + source hash).
* **Derived Flags / Alerts List:** Structured list of warnings, variances, and tax opportunities attached to each processed record for downstream reporting and `Phase 5` cross-domain rules.
* **Audit Trail:** `Orchestrator` records run status, file hash, extracted record count, and any validation/extraction warnings in `Audit_Log`.

---

## 6. Acceptance Criteria (`Phase 1` Done)
* Processing a multi-month set of payslips (such as Jan–Nov 2026 Hilan PDFs) populates `Salary_Monthly` accurately with zero duplicate rows on re-run.
* Uninsured earnings gaps, contribution rates, fund switches (e.g., Menora to Infinity), leave balance math/negative-balance warnings (including October's leave deduction and `-4.96` November balance), tax credit points, and year-end independent contribution recommendations are computed deterministically by Python.
* All unit tests pass without modifying `Orchestrator` or `Phase 0` modules.
