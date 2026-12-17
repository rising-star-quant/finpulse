# PRD_03_Assets_Debt.md
**Version:** 1.0  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**Module Name:** `phase_03_assets_debt`  
**Watched Drive Folders:** `Finance_Vault/03_Pension_Reports/`, `Finance_Vault/04_Investments_Debt/`  
**Target Table/Sheet:** `Master_Finance_DB.Assets_And_Debt` (Single-Writer)  
**Read-Only Reference Tables:** `Master_Finance_DB.Cashflow_Monthly`, `90_Config/` (tax & leverage parameters)  
**Primary Language:** English (with Hebrew retirement/investment/debt terminology notes)

---

## 1. Objective & Scope
Build the **Investments, Savings & Leverage module (`phase_03_assets_debt`)** to ingest pension, provident fund (*gemel*), *hishtalmut* (study fund), private investment portfolio, and debt/loan statements from `Finance_Vault/03_Pension_Reports/` and `Finance_Vault/04_Investments_Debt/`, separate assets by tax/liquidity treatment, compute net financial worth and leverage break-even metrics, and persist results to `Assets_And_Debt` without modifying `Orchestrator`, `Phase 0`, `Phase 1`, or `Phase 2` code.

### In Scope
* Parsing quarterly/annual pension, *gemel*, and *hishtalmut* statements (including pension clearinghouse / *Misleka* exports if placed in `03_Pension_Reports/`).
* Parsing private brokerage/investment portfolio reports and loan/grace-loan/mortgage/credit-facility statements from `04_Investments_Debt/`.
* Deterministic classification of assets into distinct buckets (tax-deferred/annuity pension vs. tax-exempt *hishtalmut* vs. taxable private investments vs. liquid cash/money-market equivalents) and separation of financial net worth from real estate unless explicitly configured.
* Deterministic calculation of debt burden, weighted/effective interest rates, and **leverage break-even** (comparing borrowing cost against expected net after-tax investment return).

### Out of Scope
* Live brokerage API order execution or automated bank/loan transfers.
* Modifying `Salary_Monthly`, `Cashflow_Monthly`, or `Audit_Log` directly (except through standard `Orchestrator` audit hooks).
* Full multi-scenario life/retirement planning narratives (belongs to the Advanced Personal Planning Layer).

---

## 2. Input Contract & Preconditions
* **Source Folders:**
  * `Finance_Vault/03_Pension_Reports/`
  * `Finance_Vault/04_Investments_Debt/`
  * Files are moved to `Finance_Vault/99_Processed/` only after successful persistence and audit logging.
* **Supported Formats:** PDF statements, CSV/Excel exports, and structured XML/tabular clearinghouse exports where applicable.
* **Reference & Configuration Inputs:**
  * Tax and return assumptions in `90_Config/` (e.g., capital gains tax rate such as 25% real on taxable investments, *hishtalmut* tax-exempt status, annuity/pension tax assumptions, and policy on whether real estate equity is included or excluded from financial net worth).
  * Optional `Cashflow_Monthly` summary rows (read-only) to contextualize debt repayments against monthly cash flow.

---

## 3. Structured Extraction Schema (LLM -> Typed Payload, No Code)
Because pension funds, investment platforms, and lenders use heterogeneous statement layouts and Hebrew labels (e.g., *קצבה*, *פיצויים*, *קרן השתלמות*, *קופת גמל*, *הלוואת גרייס*, *שעבוד*, *דמי ניהול מצבירה/מהפקדה*), an LLM-assisted extractor may normalize raw statement contents into a strictly typed payload validated before any deterministic calculation runs. Missing or ambiguous fields must be surfaced explicitly rather than guessed.

### Required Extracted Fields per Asset / Debt Item
* **Account & Reporting Metadata:**
  * `institution_or_provider`, `account_id_masked`, `report_as_of_date` (YYYY-MM-DD), `currency` (default `ILS` or noted foreign currency).
  * `instrument_category` (`PENSION_ANNUITY`, `SEVERANCE_POOL`, `HISHTALMUT`, `GEMEL_INVESTMENT`, `TAXABLE_PORTFOLIO`, `CASH_EQUIVALENT`, `GRACE_LOAN`, `TERM_LOAN`, `MORTGAGE`, `OTHER_DEBT`).
* **Asset Valuation, Fees & Encumbrance Fields (For Asset Records):**
  * `current_balance_ils` (and original currency amount + FX rate if applicable).
  * `management_fee_balance_pct` (דמי ניהול מצבירה) and `management_fee_deposit_pct` (דמי ניהול מהפקדה), if reported.
  * `investment_track_name` (מסלול השקעה) and `reported_period_return_pct` (if reported).
  * `is_pledged_or_locked_flag` (שעבוד / נעילה בגין הלוואה או ותק) and `pledge_notes`.
* **Debt & Financing Fields (For Liability / Loan Records):**
  * `principal_remaining_ils`, `interest_rate_annual_pct`, `rate_type` (`FIXED`, `VARIABLE_PRIME`, `CPI_LINKED`, `OTHER`), `repayment_structure` (`GRACE_INTEREST_ONLY`, `SHPITZER`, `BALLOON`, `OTHER`).
  * `monthly_payment_ils`, `maturity_or_reset_date` (if present), and `linked_collateral_account_id` (e.g., loan taken against a *hishtalmut* or *gemel* account).

---

## 4. Deterministic Calculation & Validation Rules (Python Only)
All arithmetic, tax adjustments, net worth totals, and leverage evaluations must execute deterministically in Python after schema validation:

1. **Bucketed Asset Aggregation & Financial Net Worth:**
   * Deduplicate overlapping snapshots for the same account/date and group balances into explicit buckets:
     * `pension_and_annuity_ils`
     * `hishtalmut_exempt_ils`
     * `taxable_investments_ils`
     * `liquid_cash_ils`
   * Compute `total_financial_assets_ils` and `total_debt_ils`, and derive `net_financial_worth_ils = total_financial_assets_ils - total_debt_ils` (keeping real estate separate unless explicitly enabled in config).
2. **After-Tax Return & Leverage Break-Even Analysis:**
   * For each debt/loan item (especially grace loans or loans secured against savings/portfolios), compute estimated annualized debt cost and compare it against net after-tax investment return:
     * For taxable investments, apply configured tax drag (e.g., 25% real capital gains tax on real gains above inflation) to derive `net_after_tax_return_pct`.
     * For tax-exempt *hishtalmut* or tax-advantaged pension buckets, apply applicable bucket tax rules from config.
     * Compute `leverage_spread_pct = net_after_tax_return_pct - effective_loan_cost_pct` and flag positions where borrowing cost meets or exceeds net after-tax expected return (negative/thin spread).
3. **Fee, Lock-Up & Concentration Checks:**
   * Flag management fees above configurable benchmark thresholds or duplicate/fragmented accounts within the same fund category.
   * Flag pledged/encumbered accounts (*is_pledged_or_locked_flag = true*) so downstream modules know those balances cannot be freely withdrawn or reallocated without clearing the underlying debt/lien.

---

## 5. Output Contract (`Master_Finance_DB.Assets_And_Debt` & `Audit_Log`)
* **Primary Output Table:** `Assets_And_Debt` (canonical snapshot records per account/instrument + summary/derived metrics keyed by account, instrument category, and valuation date for idempotent upserts).
* **Leverage
