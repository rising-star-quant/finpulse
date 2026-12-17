# PRD_05_Cross_Domain_Engine.md
**Version:** 1.0  
**Date:** December 2026  
**Target Builder:** Antigravity (Autonomous Coding Environment)  
**Module Name:** `phase_05_cross_domain`  
**Watched Drive Folder:** None directly (`Read-Only` over `Master_Finance_DB` tables and `90_Config/`)  
**Target Table/Sheet:** `Master_Finance_DB.Cross_Domain_Alerts` (Single-Writer)  
**Read-Only Source Tables:** `Contract_Baseline`, `Salary_Monthly`, `Cashflow_Monthly`, `Assets_And_Debt`, `Insurance_Benefits`, `User_Profile`, `90_Config/`  
**Primary Language:** English (with Hebrew cross-domain financial terminology notes)

---

## 1. Objective & Scope
Build the **Cross-Domain Rules Engine module (`phase_05_cross_domain`)** to connect outputs across all prior phases (`Phase 0` through `Phase 4`) and `User_Profile` into unified, prioritized cross-domain findings, tax/cashflow/debt/insurance trade-offs, and action items—persisted to `Cross_Domain_Alerts` without modifying `Orchestrator` or any data-ingestion module (`Phase 0`–`Phase 4`).

### In Scope
* Reading latest verified records (strictly `Read-Only`) from `Contract_Baseline`, `Salary_Monthly`, `Cashflow_Monthly`, `Assets_And_Debt`, `Insurance_Benefits`, `User_Profile`, and `90_Config/`.
* Executing deterministic cross-domain rules that evaluate interactions across salary, tax, cash flow, debt, investments/savings, and insurance/benefits.
* Optionally generating structured, non-numeric narrative explanations or prioritized trade-off summaries via LLM strictly over deterministically evaluated rules and verified numbers.
* Writing structured, deduplicated/versioned alerts and recommendations to `Cross_Domain_Alerts`.

### Out of Scope
* Writing to or mutating `Salary_Monthly`, `Cashflow_Monthly`, `Assets_And_Debt`, `Insurance_Benefits`, or `Contract_Baseline`.
* Direct bank transfers, portfolio trades, tax filings, or licensed financial/pension/tax advice.
* Full multi-scenario life/retirement simulation (belongs to the Advanced Personal Planning Layer).

---

## 2. Input Contract & Preconditions
* **Inputs:** Existing rows in `Master_Finance_DB` (`Contract_Baseline`, `Salary_Monthly`, `Cashflow_Monthly`, `Assets_And_Debt`, `Insurance_Benefits`, `User_Profile`) plus annual ceilings/parameters in `90_Config/`.
* **Graceful Partial Data Handling:** The engine must run cleanly even when some upstream tables are partially populated or empty (e.g., right after `Phase 1` is active before `Phase 3` or `Phase 4` data is loaded), evaluating applicable cross-domain rules and marking rules that depend on missing upstream data as `INSUFFICIENT_DATA` rather than failing the entire run.

---

## 3. Cross-Domain Rule Categories (Deterministic Logic First)
All rule triggers, thresholds, and numerical comparisons must be evaluated deterministically in Python:

1. **Salary ↔ Pension ↔ Tax Optimization:**
   * Connect uninsured salary gaps, marginal tax rate, year-end timing (e.g., remaining weeks/months in the tax year), and recommended independent pension/provident contributions (such as Section 45A / *סעיף 45א*) to surface actionable year-end tax-saving opportunities and deadline reminders.
   * Cross-check pension fund provider changes (e.g., switching funds) against survivor (*she'erim*) and disability coverage in `Insurance_Benefits` and `Assets_And_Debt`.
2. **Cash Flow ↔ Debt ↔ Investment Leverage:**
   * Compare monthly free cash flow (`Cashflow_Monthly`) and liquidity buckets against debt servicing costs (`Cashflow_Monthly` / `Assets_And_Debt`) and leverage spread (`net_after_tax_return_pct - effective_loan_cost_pct`).
   * Surface structured trade-offs when surplus cash flow exists alongside high-cost debt, narrow/negative leverage spread, or approaching year-end tax-advantaged contribution windows.
3. **Insurance & Benefits ↔ Income & Family Context:**
   * Cross-check disability (*אובדן כושר עבודה*) and survivor (*שאירים*) coverages against household income and family/dependent indicators (`Salary_Monthly`, `Insurance_Benefits`, `User_Profile`), highlighting overlaps, gaps, or benefit/tax-credit review items.
4. **Contract Baseline ↔ Actual Execution:**
   * Surface unresolved variances between `Contract_Baseline` and `Salary_Monthly` (such as un-reimbursed allowances, reduced insured bases after leave deductions, or contribution rate mismatches).

---

## 4. Output Contract (`Master_Finance_DB.Cross_Domain_Alerts` & `Audit_Log`)
* **Primary Output Table:** `Cross_Domain_Alerts` with standardized fields:
  * `alert_id`, `generated_at`, `rule_id`, `domains_involved` (e.g., `["SALARY", "TAX", "PENSION"]`), `severity` (`INFO`, `WARNING`, `HIGH_PRIORITY`), `status` (`OPEN`, `RESOLVED`, `INSUFFICIENT_DATA`), `quantified_impact_ils` (when deterministically computable), `summary_text`, and `recommended_action`.
* **Idempotency / Deduplication:** Avoid flooding `Cross_Domain_Alerts` with identical open alerts for the same underlying condition/period on every re-run; update timestamps or keep a clean active alert state.
* **Audit Trail:** `Orchestrator` records evaluation run status, active alert counts by severity, and any missing-data notices in `Audit_Log`.

---

## 5. Acceptance Criteria (`Phase 5` Done)
* Running `phase_05_cross_domain` reads upstream `Master_Finance_DB` tables in `Read-Only` mode and populates `Cross_Domain_Alerts` without modifying any upstream data table or existing module code.
* Rules execute deterministically across available tables and gracefully handle partial/missing upstream datasets (`INSUFFICIENT_DATA`).
* Each alert clearly identifies the connected domains, quantified impact (where applicable), and concrete next step without altering `Orchestrator` or `Phase 0`–`Phase 4` code.
