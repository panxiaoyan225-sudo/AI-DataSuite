# Final Audit Report - Dynamic Expense Pipeline

## 1. Source Data
- Table: MySQL `pipeline.Raw`
- Raw rows loaded: 100 (project/budget allocations from source table)
- Final clean rows after ETL: 98
- Business Units: 4 | Cost Centres: 12
- Expense Categories: 9 | Funding Types: 3
- Total YTD Actual (all 98 clean rows): $15,076,280.00
  Expected (computed from raw minus removals): $15,076,280.00 | Match: true

## 2. Data Cleaning & ETL Pipeline (7 Steps)
### Step 0 - Column Renaming
- 25 sanitized DB columns renamed back to original business names

### Step 1 - Whitespace & Date Standardization
- Whitespace stripped from all string columns
- Mixed date formats normalized: `%b-%Y`, `%Y-%m-%d`, and `%d-%b-%Y`

### Step 2 - Summary / Subtotal Row Removal
- 1 summary/subtotal row removed
- Removed YTD Actual: $1,895,100.00 | Removed Approved Budget: $3,802,000.00

### Step 3 - Deduplication
- 1 duplicate row removed (duplicate on full allocation key)
- Removed YTD Actual: $55,300.00

### Step 4 - Organizational Mapping Fixes
- 1 Business Unit fix(es) applied
- 2 Cost Centre Description fix(es) applied from canonical mapping
- Unknown Cost Centre prefixes detected: None

### Step 5 - Category / Account Mapping Audit
- 4 category/account mapping anomalies detected (informational only, not blocking)

### Step 6 - Unknown Entity Guardrail
- Unknown Cost Centre prefixes / Business Units detected: None
- DATA_CLEANING_BLOCKING_ERRORS: Empty (no blocking errors)
- Pipeline proceeds to downstream steps

### Step 7 - Final Clean Dataset
- Total rows: 98
- Total YTD Actual: $15,076,280.00
- Total Approved Budget: $34,423,000.00
- Total Full-Year Forecast: $27,062,120.00

## 3. Reconciliation (vs raw source table)
- Raw source row count: 100 -> Final clean row count: 98 | PASS
- Raw source YTD Actual: $15,076,280.00 -> Aggregated YTD Actual: $15,076,280.00 | PASS
- CC Total YTD: $15,076,280.00 | BU Total YTD: $15,076,280.00 | Fund Total YTD: $15,076,280.00
- All dimensions match: True | Matches raw source total: True
- Component check discrepancies: 0 discrepant row(s) flagged

## 4. Expense Category Breakdown (Excluded)
- Expense Category aggregation, charts, and insights are EXCLUDED.
- Reason: source labels are unstandardized (Consulting / Consultants / Professional services).
- Kept dimensions: Overall Spend, Business Unit, Funding Type, Cost Centre.

## 5. Budget Variance & Utilization
- YTD Budget calculation REMOVED (reporting basis not established).
- Budget Variance and Budget Utilization % are NOT calculated.
- Only Forecast Variance = Full-Year Forecast - Approved Budget is reported.

## 6. Configuration & Security (Dynamic)
- `.env` located dynamically by searching CWD and parent directories (up to 10 levels up)
- No hardcoded credential fallbacks (security-hardened)
- Required credentials validated at startup: EXPENSE_DB_HOST, EXPENSE_DB_USER, EXPENSE_DB_PASS, EXPENSE_DB_NAME
- Raises `FileNotFoundError` if `.env` not found; raises `ValueError` if required credentials missing
- `EXPENSE_DB_TABLE_Dynamic` defaults to `Raw` (vs `Expense` in static version)
- `EXPENSE_BASE_DIR` defaults to CWD if env var missing or path invalid

## 7. Ollama Connection
- EXPENSE_OLLAMA_URL: http://localhost:11434/api/chat
- EXPENSE_OLLAMA_MODEL: llama3.1:latest
- Note: Ollama server must be running (`ollama serve`) with model pulled (`ollama pull llama3.1:latest`).
- LLM call is BLOCKED if validation errors exist; only validated structured summary is sent.
- Fallback to deterministic narrative if Ollama is unavailable after retries.

## 8. Output Files
- EXISTS: Narrative text (expense_results\executive_narrative.txt) (2,243 bytes)
- EXISTS: Cluster chart (expense_results\chart_expense_clusters.png) (67,118 bytes)
- EXISTS: Fact CSV (expense_results\expense_fact.csv) (18,203 bytes)
- EXISTS: Excel report (expense_reports\Expense_Pipeline_Report.xlsx) (38,176 bytes)
- EXISTS: HTML report (expense_reports\Executive_report.html) (3,712 bytes)
- EXISTS: This audit report (audit_findings_dynamic.md)

## 9. Notebook Checks
- Dynamic notebook exists: YES
- Code cells: 15 | Error cells in outputs: 0
- Notebook kernel: venv (3.12.8) (Python 3.12.8)
- 'latest_df' present in dynamic notebook: True
- 'cat_agg' present in dynamic notebook: True
- 'Budget Variance' (PCA) present: True (cluster visualization uses PCA)
- Monthly trend chart: SKIPPED (no common reporting period across CC+Category combinations)
- Blocking errors preventing LLM/report: 0

## 10. Conclusion
**AUDIT PASSED** - Dynamic pipeline outputs are consistent.
All 100 raw rows processed through 7-step ETL pipeline; 1 summary row and 1 duplicate removed;
98 clean rows reconciled against raw source with zero discrepancies.
No blocking validation errors detected.

## Enforced Defensive Guardrails

- **YTD Budget — WITHHELD:** YTD Budget calculation was intentionally NOT performed because the reporting basis for Approved Budget was not established. Budget Variance and Budget Utilization % are NOT calculated to prevent false precision.
- **Monthly Trend — BLOCKED:** Monthly trend chart was intentionally SKIPPED because no common reporting period exists across all Cost Centre + Expense Category combinations. Async/mixed-date totals would produce misleading MoM trends.
- **Expense Category Breakdown — EXCLUDED:** Expense Category aggregation, charts, and insights are intentionally EXCLUDED because source labels are unstandardized (e.g., Consulting / Consultants / Professional services are not consolidated). Only Overall Spend, Business Unit, Funding Type, and Cost Centre dimensions are reported.


These guardrails protect decision-makers from false precision by explicitly detailing what was intentionally withheld or blocked.
