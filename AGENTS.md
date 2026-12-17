# FinPulse — Agent Rules

1. **Plan First:** Always propose a concise plan (files to create/edit) and wait for explicit approval before writing code.
2. **Strict Modularity:** Each phase lives in its own isolated module under `src/modules/phase_XX_*/`. Never modify completed phase modules or `orchestrator.py` when adding a new phase.
3. **LLM vs. Python Boundary:** LLM is used ONLY for extracting structured JSON from unstructured documents (PDF/CSV) and drafting narrative explanations. All math, tax rules, thresholds, reconciliation, and idempotency MUST be deterministic Python.
4. **Data Safety:** Never read, commit, or log raw personal financial data files (`*.pdf`, `*.csv`, `*.xlsx`, `Finance_Vault/`).
5. **Quota Hygiene:** Work on one module/file per task. Stop and summarize if stuck on an error rather than entering retry loops.
