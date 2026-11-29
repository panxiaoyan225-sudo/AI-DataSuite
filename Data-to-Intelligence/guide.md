# Autonomous Expense Pipeline Guide

This guide explains the reusable prompts that make up the Compute-then-Communicate workflow. Each prompt is a self-contained unit you can copy and adapt to a new data source with minimal changes.

## Workflow Diagram

```
┌─────────────┐
│   Source    │
│  (MySQL/CSV)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  1. Ingest  │  Read data into a DataFrame
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  2. Clean   │  Parse dates, fill text, set dtypes
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  3. Validate│  Check duplicates, types, completeness
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  4. Aggregate│ Summarize by business unit, category, etc.
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  5. Summary │  Build structured text summary
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  6. Narrate │  Send summary to LLM, get narrative
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  7. Report  │  Save Excel and HTML outputs
└─────────────┘
```

## Prompt 1: Ingest Data

**Purpose:** Load raw data from the source (MySQL table or CSV file) into a pandas DataFrame.

**Example:**
```python
import pandas as pd
import pymysql

conn = pymysql.connect(host=DB_HOST, port=DB_PORT, user=DB_USER,
                       password=DB_PASS, database=DB_NAME, charset="utf8mb4")
df = pd.read_sql("SELECT * FROM Expense", conn)
conn.close()
print(f"Loaded {len(df):,} rows from MySQL pipeline.Expense")
```

**Adapting to a new source:**
- Replace `pd.read_sql` with `pd.read_csv` for CSV files.
- Change the SQL query to match your table name.
- Update connection credentials in `.env`.

## Prompt 2: Clean Data

**Purpose:** Parse dates, convert numeric fields, fill missing text values, and prepare the DataFrame for analysis.

**Example:**
```python
df["Month Date"] = pd.to_datetime(df["Reporting Month"], format="%b-%Y")
df["Project or Initiative"] = df["Project or Initiative"].fillna("Unassigned")
df["Year-to-Date Actual"] = pd.to_numeric(df["Year-to-Date Actual"], errors="coerce")
```

**Adapting to a new source:**
- Change column names to match your data.
- Update date format string (`%b-%Y`, `%Y-%m-%d`, etc.) to match your date format.
- Add or remove numeric columns as needed.

## Prompt 3: Validate Data

**Purpose:** Check for duplicates, missing values, and reconciliation errors before computing aggregations.

**Example:**
```python
dup_check = df.duplicated(subset=["Cost Centre", "Expense Category",
                                 "Account", "Funding Type"], keep=False)
if dup_check.any():
    validation_warnings.append(f"{dup_check.sum()} duplicate rows found")

total_by_bu = df.groupby("Business Unit")["Year-to-Date Actual"].sum()
total_by_cat = df.groupby("Expense Category")["Year-to-Date Actual"].sum()
assert total_by_bu.sum() == total_by_cat.sum(), "Totals do not reconcile"
```

**Adapting to a new source:**
- Change `subset=` to match your unique record key columns.
- Change groupby keys to match your dimensions.
- Add or remove checks based on your data quality needs.

## Prompt 4: Aggregate Data

**Purpose:** Group cleaned data by dimension and compute totals.

**Example:**
```python
bu_agg = df.groupby("Business Unit").agg(
    YTD_Actual=("Year-to-Date Actual", "sum"),
    Approved_Budget=("Approved Budget", "sum"),
    Total_Expense=("Year-to-Date Actual", "sum"),
).reset_index()
```

**Adapting to a new source:**
- Change groupby column to your primary dimension (e.g., "Region", "Department").
- Add or remove aggregation columns as needed.
## Prompt 5: Build Structured Summary

**Purpose:** Convert aggregated DataFrames into a plain-text structured summary for the LLM.

**Example:**
```python
lines = []
lines.append("1. OVERALL SPEND SUMMARY")
lines.append(f"  YTD Actual: ${total_actual:,.0f}")
lines.append(f"  Approved Budget: ${total_budget:,.0f}")

lines.append("2. SPEND BY BUSINESS UNIT")
for _, r in bu_agg.iterrows():
    lines.append(f"  {r['Business Unit']}: ${r['YTD_Actual']:,.0f}")

summary_text = "\n".join(lines)
print(summary_text)
```

**Adapting to a new source:**
- Change section headings to match your dimensions.
- Add or remove sections (e.g., "SPEND BY REGION").

## Prompt 6: Generate LLM Narrative

**Purpose:** Send the structured summary to a local LLM (Ollama) and receive a written narrative.

**Example:**
```python
prompt_text = """You are an expert financial analyst writing an expense analysis narrative.
Use ONLY the structured summary below. Do not independently calculate amounts.
Distinguish observed facts from possible explanations.

{summary_text}
"""

payload = {
    "model": "llama3.1:latest",
    "messages": [{"role": "user", "content": prompt_text.format(summary_text=summary_text)}],
    "stream": False,
}
```

**Adapting to a new source:**
- Change `model` to your installed Ollama model.
- Keep the instruction to use only the structured summary—do not add raw data.
- Adjust the summary text section names if you changed them in Prompt 5.

## Prompt 7: Save Reports

**Purpose:** Write the narrative, Excel workbook, and HTML report to disk.

**Example:**
```python
import os
import pandas as pd

os.makedirs("expense_results", exist_ok=True)
os.makedirs("expense_reports", exist_ok=True)

with open("expense_results/expense_narrative.txt", "w") as f:
    f.write(narrative)

with pd.ExcelWriter("expense_reports/Expense_Pipeline_Report.xlsx") as writer:
    df.to_excel(writer, sheet_name="Clean Data", index=False)
    bu_agg.to_excel(writer, sheet_name="Agg Business Unit", index=False)
```

**Adapting to a new source:**
- Change sheet names to match your aggregation names.
- Add or remove output formats as needed.

## Quick-Start Checklist

- [ ] Install Python 3.10+
- [ ] Install required packages: `pip install -r requirements.txt`
- [ ] Set up `.env` with database credentials and output paths
- [ ] Verify MySQL table or CSV file is accessible
- [ ] Run Cell 0 (Setup) to confirm configuration loads
- [ ] Run Cell 4 (Load & Clean) to confirm data loads
- [ ] Run Cell 6 (Validation) to confirm no data quality errors
- [ ] Run Cell 8 (Aggregation) to confirm totals reconcile
- [ ] Run Cell 20 (Structured Summary) to confirm summary text prints
- [ ] Run Cell 22 (Communicate) to confirm Ollama narrative generates
- [ ] Run Cell 24 and 26 (Excel and HTML reports) to confirm files save

## Adapting to a New Data Source

1. Update `.env` with new database credentials or CSV path.
2. Update Cell 4 SQL query or `read_csv` path to match your source.
3. Update column names in Cells 4-8 to match your schema.
4. Update summary section headings in Cell 20 to match your dimensions.
5. Run the pipeline cell by cell and fix any errors before proceeding.