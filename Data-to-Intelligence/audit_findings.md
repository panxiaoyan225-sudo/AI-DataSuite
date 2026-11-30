# Final Audit Report - Corrected Expense Pipeline

## 1. Source Data
- Table: MySQL `pipeline.Expense`
- Rows: 98 (all project/budget allocations - no deduplication)
- Months: ['Apr-2026', 'Aug-2026', 'Feb-2026', 'Jan-2026', 'Jul-2026', 'Jun-2026', 'Mar-2026', 'May-2026', 'Oct-2026', 'Sep-2026']
- Business Units: 4 | Cost Centres: 12
- Expense Categories: 9 | Funding Types: 3
- Total YTD Actual (all 98 rows): $15,076,280.00
  Expected: $15,076,280.00 | Match: True

## 2. Deduplication Check (Removed)
- The corrected pipeline uses ALL 98 rows; no `latest_df` / 81-row deduplication.
- Every row is a distinct project/budget allocation.

## 3. Reconciliation (vs raw source table)
- Row count: 98 (expected 98) -> PASS
- YTD Actual: $15,076,280.00 (expected $15,076,280.00) -> PASS
- Component check where applicable: 0 discrepant row(s) flagged as warnings

## 4. Expense Category Breakdown (Excluded)
- Expense Category aggregation, charts, and insights are EXCLUDED.
- Reason: source labels are unstandardized (Consulting / Consultants / Professional services).
- Kept dimensions: Overall Spend, Business Unit, Funding Type, Cost Centre.

## 5. Budget Variance & Utilization
- YTD Budget calculation REMOVED (reporting basis not established).
- Budget Variance and Budget Utilization % are NOT calculated.
- Only Forecast Variance = Full-Year Forecast - Approved Budget is reported.

## 6. Ollama Connection
- EXPENSE_OLLAMA_URL: http://localhost:11434/api/chat
- EXPENSE_OLLAMA_MODEL: llama3.1:latest
- Note: Ollama server must be running (`ollama serve`) with model pulled (`ollama pull llama3.1:latest`).

## 7. Output Files
- EXISTS: Narrative text (2,959 bytes)
- EXISTS: Fact CSV (20,342 bytes)
- EXISTS: Cluster chart (67,118 bytes)
- EXISTS: Excel report (39,830 bytes)
- EXISTS: HTML report (3,712 bytes)
- EXISTS: This audit report (2,221 bytes)

## 8. Notebook Checks
- Corrected notebook exists: YES
- Code cells: 13 | Error cells in outputs: 0
- 'latest_df' present in corrected notebook: False
- 'cat_agg' present in corrected notebook: False
- 'Budget Variance' (PCA) present: True

## 9. Conclusion
**AUDIT PASSED** - Corrected pipeline outputs are consistent.