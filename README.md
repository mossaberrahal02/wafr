# Wafr Take-Home Assessment

## What's in this folder
- `assessment.ipynb` - the solution notebook (Parts 1-3)
- `transactions.csv`, `agents.csv`, `merchants.csv`, `wafr_assessment.duckdb` - the provided data
- `requirements.txt` - Python dependencies

> Keep all of these in the **same folder**. The notebook reads the data with relative
> paths (e.g. `'transactions.csv'`), so it must be run from inside this folder.

## How to run

From inside this folder, create an isolated environment and install the dependencies:

```bash
python3 -m venv .venv

# activate it:
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows (PowerShell)

pip install -r requirements.txt
```

Then either:

- **Jupyter:** `jupyter notebook assessment.ipynb`, or
- **VS Code:** open `assessment.ipynb`, click *Select Kernel* -> the `.venv` you just created.

Finally, run everything top to bottom: **Kernel -> Restart & Run All**.

## Notes
- Tested end to end on Python 3.12; the version floors in `requirements.txt` also work on Python 3.9+.
- The DuckDB connection is read-only, so the notebook can stay open in an editor without file-lock errors.
