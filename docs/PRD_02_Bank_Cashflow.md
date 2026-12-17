# PRD_02_Bank_Cashflow.md
**Version:** 1.0  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**Module Name:** `phase_02_bank_cashflow`  
**Watched Drive Folder:** `Finance_Vault/02_Bank_CSV/`  
**Target Table/Sheet:** `Master_Finance_DB.Cashflow_Monthly` (Single-Writer)  
**Read-Only Reference Tables:** `Master_Finance_DB.Salary_Monthly` (for net pay reconciliation)  
**Primary Language:** English (with Hebrew banking/cashflow terminology notes)

---

## 1. Objective & Scope
Build the **Bank, Cashflow & Debt module (`phase_02_bank_cashflow`)** to ingest bank checking account exports, credit card statement exports, and loan/mortgage repayment schedules/transactions from `Finance_Vault/02_Bank_CSV/`, reconcile actual net salary deposits against payslips, classify inflows/outflows and debt servicing costs, compute monthly free cash flow, and persist results to `Cashflow_Monthly` without modifying `Orchestrator`, `Phase 0`, or `Phase 1` code.

### In Scope
* Parsing CSV/Excel/tabular exports from Israeli banks and credit card issuers located in `Finance_Vault/02_Bank_CSV/`.
* Normalizing transaction dates, descriptions, amounts, currencies, and account/card identifiers into a strict typed schema.
* Deterministic categorization of cash inflows (salary net deposits, transfers, refunds, other credits) and cash outflows (fixed living expenses, variable/discretionary spending, credit card totals, mortgage/loan principal & interest payments, fees).
* Reconciling actual salary bank deposits against `Salary_Monthly.net_pay_monthly` and computing monthly net cash flow / free cash flow (*תזרים פנוי חודשי*).

### Out of Scope
* Live bank scraping, credential management, or automated bank transfers/payments.
* Full long-term investment portfolio valuation or leverage break-even modeling (belongs to `Phase 3` and the Advanced Personal Planning Layer).
* Modifying `Salary_Monthly` or `Audit_Log` directly (except through standard `Orchestrator` audit hooks).

---

## 2. Input Contract & Preconditions
* **Source Folder:** `Finance_Vault/02_Bank_CSV/` (files moved to `Finance_Vault/99_Processed/` only after successful persistence and audit logging).
* **Supported Formats:** CSV, TSV, or Excel (`.csv`, `.tsv`, `.xlsx`, `.xls`) exports representing checking accounts (*עו"ש*), credit card statements (*כרטיסי אשראי*), or loan/mortgage activity.
* **Reference & Configuration Inputs:**
  * Existing rows in `Master_Finance_DB.Salary_Monthly` (read-only) to cross-check net salary payouts for the corresponding pay period/month.
  * Category rules and merchant/keyword mappings in `90_Config/` (e.g., *משכנתא*, *הלוואה*, *גרייס*, recurring utilities, groceries/dining, insurance/fees) so categorization rules can be updated without changing code.

---

## 3. Structured Extraction Schema (LLM -> Typed Payload, No Code)
Because bank and credit card CSV exports vary in column headers, Hebrew encodings/labels, date formats, and sign conventions (debit/credit columns vs. signed amounts), an LLM-assisted parser may map raw rows/headers into a standardized, schema-validated payload before deterministic processing runs. Any ambiguous or unparseable row/field must be flagged explicitly rather than silently dropped or guessed.

### Required Extracted Fields per Normalized Transaction
* **Account & Period Metadata:**
  * `institution_name`, `account_or_card_id` (masked/last 4 digits preferred), `statement_source_type` (`CHECKING`, `CREDIT_CARD`, `LOAN_MORTGAGE`, `OTHER`), `currency` (default `ILS`).
  * `transaction_date` (YYYY-MM-DD), `posting_or_billing_date` (if present), `billing_month` (YYYY-MM).
* **Transaction Core Fields:**
  * `description_raw` (תיאור תנועה / בית עסק), `reference_id` (if present), `amount_signed` (positive for inflow, negative for outflow after sign normalization) or `debit_amount` and `credit_amount`, `running_balance` (יתרה לאחר תנועה, if reported).
* **Derived / Suggested Classification Hints (Subject to Deterministic Override):**
  * `suggested_category` (e.g., `SALARY_NET`, `HOUSING_MORTGAGE`, `LOAN_PAYMENT`, `FIXED_EXPENSE`, `VARIABLE_EXPENSE`, `CREDIT_CARD_SETTLEMENT`, `TRANSFER_INTERNAL`, `FEE_INTEREST`, `OTHER`).

---

## 4. Deterministic Calculation & Validation Rules (Python Only)
All arithmetic, reconciliation, categorization, and anomaly checks must execute deterministically in Python after schema validation:

1. **Duplicate / Double-Counting Prevention Within Cashflow:**
   * Flag or exclude internal transfers (*העברות בין חשבונות*) and credit card lump-sum settlements (*חיוב כרטיס אשראי*) when computing true net cash flow if underlying card transactions are already ingested, preventing double-counting of expenses.
2. **Net Salary Reconciliation (`Bank` vs. `Salary_Monthly`):**
   * Match detected net salary deposits in the checking account against `net_pay_monthly` from `Salary_Monthly` for the corresponding month/period.
   * Flag any discrepancy (e.g., missing deposit, partial deposit, split deposit, or timing shift across month-end) and record the exact variance in ILS.
3. **Monthly Cash Flow & Debt Service Aggregation:**
   * Group normalized cash flows by month (`YYYY-MM`) and compute:
     * `total_inflows_ils` (excluding pure internal transfers).
     * `total_outflows_ils` (excluding double-counted card settlements/internal transfers).
     * `debt_service_total_ils` (mortgage repayments, loan installments, and interest/fee charges where identifiable).
     * `net_cash_flow_ils` (`total_inflows_ils - total_outflows_ils`) and `free_cash_flow_ils` (cash surplus/deficit remaining after mandatory living & debt obligations).
4. **Anomaly & Spike Detection:**
   * Flag months with negative net cash flow, unusual spikes in fees/interest charges, or large uncategorized transactions above a configurable ILS threshold.
   * Verify `running_balance` continuity where consecutive balances are available in a statement and flag gaps/mismatches.

---

## 5. Output Contract (`Master_Finance_DB.Cashflow_Monthly` & `Audit_Log`)
* **Primary Output Table:** `Cashflow_Monthly` (one canonical summary record per month/account or consolidated monthly cash flow row, plus optional normalized transaction detail storage if configured, keyed deterministically for idempotent upserts).
* **Reconciliation & Variance Fields:** Explicit columns/fields storing matched payslip net pay, actual bank net deposit, variance amount, and variance/anomaly flags for downstream `Phase 5` cross-domain rules.
* **Audit Trail:** `Orchestrator` records run status, file hash, row/transaction counts, and any parsing/reconciliation warnings in `Audit_Log`.

---

## 6. Acceptance Criteria (`Phase 2` Done)
* Ingesting sample checking and credit card CSV/Excel exports from `Finance_Vault/02_Bank_CSV/` populates `Cashflow_Monthly` accurately without duplicate rows on re-run.
* Internal transfers and credit card billing settlements are handled deterministically without inflating inflows or outflows.
* Net salary deposits are cross-checked against `Salary_Monthly` with clear variance reporting and zero changes to `Orchestrator`, `Phase 0`, or `Phase 1` code.
