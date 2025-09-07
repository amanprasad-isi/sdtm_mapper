# sdtm_mapper
Convert a non standard medical data file into an standard SDTM file.

## Web/GUI (Streamlit)

A simple web UI is provided to upload your Standard/metadata CSV and non-standard CSV, run the mapping, and download results.

### Install dependencies

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Run the app

```bash
streamlit run streamlit_app.py
```

Then open the local URL shown in the terminal (typically `http://localhost:8501`). Use the sidebar to:
- Upload **Standard/Metadata file (CSV/Excel/JSON/Parquet/TSV/TXT)**
- Upload **Non-standard file (CSV/Excel/JSON/Parquet/TSV/TXT)**
- Set **Top-k candidates**, optional **Similarity threshold**, and **Strict domain filtering**
- Click **Run Mapping** and download the generated CSVs (matches, best, final)

Supported formats: `.csv`, `.tsv`/`.tab`, `.txt` (auto-delimited), `.xlsx`/`.xls`, `.json` (JSON or JSON Lines), `.parquet`.

Expected columns are the same as the CLI version. The app normalizes common header variants (e.g., `dataset`, `variable label`, `variable name`, `cdisc notes`).

### Default project metadata (no need to upload every time)

- Place your canonical metadata file at:
  - `metadata/default_metadata.csv` (next to `streamlit_app.py`)
- In the UI, check "Use project default metadata". The app will read and index this file automatically.
- You can still upload a one-off metadata file by unchecking that box.
