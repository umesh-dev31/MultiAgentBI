# How to Build a Non-Destructive Data Cleaning and Validation Agent in Python with pandas

Raw business spreadsheets are rarely ready for analysis. Currency symbols break numeric columns, leading zeros disappear from IDs, and bad rows silently skew charts. Worse, many scripts drop or overwrite broken rows without telling anyone.

This tutorial shows backend and data developers how to build a **non-destructive data cleaning and validation pipeline** in Python using `pandas` and `numpy`, based on the real implementation in [AgentInsight AI (`MultiAgentBI`)](https://github.com/umesh-dev31/MultiAgentBI).

## Prerequisites

- Python 3.10+
- `pandas` and `numpy`
- Familiarity with CSV/Excel files and basic `pandas` DataFrames

You can inspect the full files in `backend/agents/data_agent.py` and `backend/agents/validation.py` in the repository.

---

## Step 1: Load CSV and Excel Files Safely

Before parsing any data, `DataAgent.process` checks file size and format limits. It loads every column as a string (`dtype=str`) and preserves blank lines in CSVs.

```python
if path.stat().st_size > settings.max_upload_bytes:
    raise ValueError('Upload exceeds byte limit')

if path.suffix.lower() == '.csv':
    with path.open(encoding='utf-8-sig', newline='') as stream:
        if len(next(csv.reader(stream), [])) > settings.max_columns:
            raise ValueError('Dataset column limit exceeded')
    frame = pd.read_csv(
        path, dtype=str, keep_default_na=False,
        skip_blank_lines=False, nrows=settings.max_rows + 1
    )
elif path.suffix.lower() in {'.xls', '.xlsx'}:
    if path.suffix.lower() == '.xlsx':
        with zipfile.ZipFile(path) as archive:
            if sum(i.file_size for i in archive.infolist()) > settings.max_excel_bytes:
                raise ValueError('Excel decompression limit exceeded')
    frame = pd.read_excel(path, dtype=str, keep_default_na=False, nrows=settings.max_rows + 1)
```

**Why this is done this way:**
- Reading with `dtype=str` and `keep_default_na=False` prevents `pandas` from guessing types too early and turning IDs like `00123` into `123` or strings like `"NA"` into `NaN`.
- `encoding='utf-8-sig'` handles Excel-exported CSVs that include a UTF-8 BOM.
- Checking uncompressed `.xlsx` size inside `zipfile.ZipFile` protects the server from zip-bomb uploads.

---

## Step 2: Track Original Spreadsheet Line Numbers

Right after loading, `DataAgent.process` maps each row to its original line number and creates an `audit` helper:

```python
source = list(range(2, len(frame) + 2))
issues, changes = [], []

def audit(i, col, raw, reason, change=False):
    """Record a data issue or transformation in the audit log."""
    (changes if change else issues).append({
        'row_index': source[i],
        'column': col,
        'original_value': raw,
        'reason': reason
    })
```

**Why this is done this way:**
In a CSV or Excel file, row `1` is the header, so the first data row is line `2`. Storing `source` early means that even if rows are filtered later, every reported issue still points back to the exact line number in the user's original file.

---

## Step 3: Protect Identifiers and Parse Multi-Currency Numbers

`data_agent.py` uses a regex to recognize identifier columns and a dedicated `number()` helper for financial values:

```python
IDENTIFIER = re.compile(
    r'^(id|uuid|guid|sku|zip|zipcode|postal_code|phone|.*_id|.*_code)$', re.I
)

def number(value):
    """Strip currency symbols, commas, and spaces before parsing a float."""
    if value is None or pd.isna(value):
        return np.nan
    text = re.sub(r'[$€£¥₹\s,]', '', str(value))
    try:
        parsed = float(text)
        return parsed if np.isfinite(parsed) else np.nan
    except ValueError:
        return np.nan
```

**Why this is done this way:**
- Columns matching `IDENTIFIER` (such as `order_id`, `sku`, or `postal_code`) stay strings so numeric cleaning never strips formatting from IDs.
- `number()` cleans symbols like `$`, `€`, `£`, `¥`, `₹`, spaces, and commas before converting to `float`, and returns `np.nan` instead of crashing on bad text.

---

## Step 4: Isolate Eligible Rows Without Mutating the Source

When downstream agents (like EDA or ML) run an analysis, `validation.py` filters rows using `eligible_subset`:

```python
def eligible_subset(df, columns=(), date_column=None):
    data = df.copy()
    source = list(df.attrs.get('source_rows', range(2, len(df) + 2)))
    keep = pd.Series(True, index=data.index)
    reasons, reason_counts = [], {}

    for col in columns:
        values = pd.to_numeric(data[col], errors='coerce')
        valid = values.notna() & np.isfinite(values)

        rule = df.attrs.get('numeric_constraints', {}).get(col, {})
        if rule.get('minimum') is not None:
            valid &= values >= rule['minimum']
        if rule.get('maximum') is not None:
            valid &= values <= rule['maximum']

        data[col] = values
        bad = np.flatnonzero(~valid.to_numpy())
        reason_counts[col] = len(bad)
        keep &= valid
```

**Why this is done this way:**
Copying the DataFrame (`df.copy()`) keeps the original dataset untouched. Invalid or out-of-bounds rows (like negative prices when `minimum: 0` is set) are excluded only for that specific calculation, while `reasons` and `reason_counts` explain exactly how many rows were skipped and why.

---

## Common Errors and Fixes

- **`ValueError: Only CSV, XLSX and XLS files are supported`**
  Check the file extension before calling `DataAgent.process`. Other formats like `.json` or `.parquet` are rejected by design.
- **`ValueError: Dataset has no data rows`**
  Your file only has a header row or is empty. Add at least one data row below the header.
- **`ValueError: Import options refer to unknown columns`**
  A column name passed in `ImportOptions.column_roles` or `numeric_constraints` does not match the file's header. Verify exact column spelling.
- **`ValueError: Upload exceeds byte limit` or `Excel decompression limit exceeded`**
  The file is larger than `Settings.max_upload_bytes` or `Settings.max_excel_bytes`. Split the dataset or raise those limits in `Settings`.

---

## Conclusion

By loading raw files as strings, preserving line numbers from the start, protecting identifier columns, and isolating invalid rows per analysis, you avoid silent data corruption while keeping a clear audit trail.

Explore the full implementation in the repository: [umesh-dev31/MultiAgentBI](https://github.com/umesh-dev31/MultiAgentBI).
