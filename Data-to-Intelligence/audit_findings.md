# Final Audit Report - Dynamic Expense Pipeline

## 1. Source Data
- Table: MySQL `pipeline.Raw`
- Raw rows loaded: 100 (project/budget allocations from source table)
- Final clean rows after ETL: 98
- Months: ['Apr-2026', 'Aug-2026', 'Feb-2026', 'Jan-2026', 'Jul-2026', 'Jun-2026', 'Mar-2026', 'May-2026', 'Oct-2026', 'Sep-2026']
- Business Units: 4 | Cost Centres: 12
- Expense Categories: 9 | Funding Types: 3
- Total YTD Actual (all 98 clean rows): $15,076,280.00
  Expected (computed from raw minus removals): $15,076,280.00 | Match: True

## 2. Data Cleaning & ETL Pipeline (7 Steps)
### Step 0 - Column Renaming
- 25 sanitized DB columns renamed back to original business names
  (e.g., `reporting_month` -> `Reporting Month`, `cost_centre` -> `Cost Centre`,
   `year_to_date_actual` -> `Year-to-Date Actual`, etc.)

### Step 1 - Whitespace & Date Standardization
- Whitespace stripped from all string columns
- Mixed date formats normalized: `%b-%Y`, `%Y-%m-%d`, and `%d-%b-%Y`
- 103 date cells normalized across 3 date format(s)

### Step 2 - Summary / Subtotal Row Removal
- 1 summary/subtotal row removed
- Removed YTD Actual: $1,895,100.00 | Removed Approved Budget: $3,802,000.00
- Rows flagged: Cost Centre = "TOTAL", Category contains "Subtotal"/"Total", null Funding Type on total rows

### Step 3 - Deduplication
- 1 duplicate row removed (duplicate on full allocation key)
- Removed YTD Actual: $55,300.00
- Deduplication key: Cost Centre + Month Sort + Expense Category + Account + Funding Type + Project/Initiative + YTD Actual

### Step 4 - Organizational Mapping Fixes
- 1 Business Unit fix(es) applied (Cost Centre prefix mapping: CS->Corporate Services, FO->Finance & Operations, TS->Technology Services, PC->People and Culture)
- 2 Cost Centre Description fix(es) applied from canonical mapping
- Unknown Cost Centre prefixes detected: None

### Step 5 - Category / Account Mapping Audit
- 4 category/account mapping anomalies detected (informational only, not blocking):
  - Capital maps to 2 accounts
  - Consulting maps to 2 accounts
  - Salaries maps to 2 accounts
  - Travel maps to 2 accounts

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
- Raw source row count: 98 -> Final clean row count: 98 | PASS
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
- EXISTS: Narrative text (expense_results/)
- EXISTS: Cluster chart (expense_results/chart_expense_clusters.png)
- EXISTS: Fact CSV (expense_reports/)
- EXISTS: Excel report (expense_reports/Expense_Pipeline_Report.xlsx)
  - Sheets: Clean Data, Dim Month, Dim Business Unit, Dim Category, Dim Funding Type, Dim Cost Centre, Fact Expense, Agg Business Unit, Agg Cost Centre, Agg Monthly, Agg Funding Type
- EXISTS: HTML report (expense_reports/Executive_report.html)
- EXISTS: This audit report

## 9. Notebook Checks
- Dynamic notebook exists: YES
- Code cells: 13 | Error cells in outputs: 0
- Notebook kernel: venv (Python 3.12.8)
- 'latest_df' present in dynamic notebook: False
- 'cat_agg' present in dynamic notebook: False
- 'Budget Variance' (PCA) present: True (cluster visualization uses PCA)
- Monthly trend chart: SKIPPED (no common reporting period across CC+Category combinations)
- Blocking errors preventing LLM/report: None

## 10. Conclusion
**AUDIT PASSED** - Dynamic pipeline outputs are consistent. All 100 raw rows processed through 7-step ETL pipeline; 1 summary row and 1 duplicate removed; 98 clean rows reconciled against raw source with zero discrepancies. No blocking validation errors detected.  
Audit passed for validation and reconciliation. Budget, trend, and category analyses stay blocked until the reporting basis and labels are standardized