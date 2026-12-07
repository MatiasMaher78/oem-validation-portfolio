# Automotive OEM Validation Automation

[English](README.md) · [Español](README.es.md)

[Portfolio](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html)

## Implemented workflow and documented architecture

I designed, implemented and operated an OEM reference screening workflow. I separated controlled browser acquisition from data processing, preserved traceable results and retained human review when evidence was insufficient.

I processed manufacturer-segmented campaigns, with documented batches of **4,907 and 2,132 rows**; I do not attribute complete inventory coverage to those runs.

### Pipeline and technical decisions

I read Excel inventories with Pandas and evaluated original and aftermarket references separately. I built queries from the part description and OEM reference; Playwright navigated results through scrolling and pagination, deduplicated links and produced a count for each query. I wrote results with OpenPyXL and logged each row in JSONL alongside an aggregate run summary.

```text
Azure Data Factory → Excel/Pandas → ADLS Gen2
→ Azure Databricks / PySpark / Apache Spark: unique queries
→ Azure Batch / Python / Playwright → observations in ADLS Gen2
→ PySpark + SQL → Delta Lake → OpenPyXL: review Excel
→ JSONL logs, local CLI and recoverable batches → human decisions
```

I reused the browser, context and page, adding per-run in-memory caching, timeouts, delays between rows and a configurable stopping threshold. I added autosave and JSONL-based recovery to resume interrupted batches. I segmented campaigns by manufacturer to keep long executions manageable.

I treat result presence as a screening signal; it does not establish mechanical or semantic compatibility. Zero-result cases require review. Unqueryable inputs and failures must remain distinct from completed searches with no matches.

### Results and operational scope

The documentation records runs of **4,907 and 2,132 rows**. The second recorded **2,109 queries**, **549 cache hits**, **1,560 cache misses**, **43 references skipped for unsupported characters**, **zero recorded errors and zero recorded timeouts**, and approximately **4 h 51 min**, corresponding to the summary's **8.21 s per row**.

Cache hits are not OEM matches; rows, references and queries are different units. Manual work was estimated at about five minutes per reference, a different unit from automated time per row; I do not derive a speedup from those values. I supported campaign continuity through autosave, recovery and row-level logs.

### Controlled acquisition and distributed processing

I documented the responsibilities of the implemented local automation and the distributed architecture within the same campaign workflow:

| Technology / capability | Responsibility |
|---|---|
| Python | Coordinate input adapters, the acquisition worker and output preparation. |
| SQL | Query and reconcile Delta tables on Databricks using batch-level counts and statuses. |
| Pandas | Read and prepare the local Excel data while preserving reference codes as text. |
| Playwright | Run controlled catalogue searches, scrolling, pagination and unique-link counting. |
| OpenPyXL | Write review columns, partial saves and final XLSX workbooks. |
| PySpark | Express normalization, deduplication and joins as Python DataFrame transformations. |
| Apache Spark | Provide the distributed execution engine used by PySpark. |
| Azure Databricks | Run the preparation and reconciliation workloads against the stored data. |
| Delta Lake | Persist observations and evaluations as versioned transactional tables. |
| Azure Data Factory | Coordinate campaign parameters, notebooks, the acquisition worker and checks. |
| Azure Batch | Host the Python/Playwright worker invoked through an ADF Custom Activity. |
| ADLS Gen2 | Store inputs, observations, manifests, Delta tables and exports. |
| Excel Automation | Connect spreadsheet input, validation, autosave and review-ready output. |
| Browser Automation | Reuse browser resources and control pagination, timeouts and request pacing. |
| JSONL Logging | Record row-level states, counts, timing and errors for traceability and recovery. |
| CLI | Expose local batch, start, autosave, resume and connection parameters. |
| Batch Processing | Segment inventory rows into controlled campaigns with recoverable progress. |

The documented distributed flow preserves the mapping between each query and its source rows. PySpark, the Python API for Apache Spark, handles normalization and left joins; query status, count and human decision remain separate. ADF coordinates notebooks and the Azure Batch worker, keeping browser requests outside Spark executors. Delta Lake on ADLS Gen2 stores observations and evaluations.

**Stack:** Python · SQL · Pandas · Playwright · OpenPyXL · PySpark · Apache Spark · Azure Databricks · Delta Lake · Azure Data Factory · Azure Batch · ADLS Gen2 · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing.

The verified implementation is the local Python, Pandas, Playwright and OpenPyXL workflow, with Excel/browser automation, JSONL logging, CLI operation and batch processing. SQL, PySpark, Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch and ADLS Gen2 describe the documented architecture; the public demo does not include or deploy those components.

### Public evidence

The [sanitized repository](https://github.com/MatiasMaher78/oem-validation-portfolio) documents row processing, counts, autosave and JSONL recovery. I describe outcomes by their functional meaning without automatically equating legacy `OK`/`EMPTY` labels with technical validity. The public code does not supply private logs from historical campaigns.

![Enterprise workflow; infrastructure is not included in the demo.](assets/architecture/validation-pipeline-en.svg)

## Public demo and runnable scope

This repository runs local Excel processing and Playwright acquisition. Its declared dependencies include Playwright, Pandas, OpenPyXL, pytest, tqdm, BeautifulSoup and requests. It does not include a deployed SQL, PySpark, Apache Spark, Azure Databricks, Delta Lake, Azure Data Factory, Azure Batch or ADLS Gen2 implementation. The enterprise workflow above is context; it is not installed by the local CLI instructions.

## Install

```powershell
python -m venv .venv
& ".\.venv\Scripts\Activate.ps1"
pip install -r verificacion_oem/requirements.txt
playwright install chromium
```

## Usage

Run the CLI against a folder containing a single input `.xlsx` (columns: `Pieza`, `Ref. Original (Concesionarios)`, `Ref. Paralelo (Recambistas)`):

```powershell
python -m verificacion_oem.cli --folder "C:\Users\<usuario>\OneDrive\Desktop\Verificacion OEM" --batch 500 --start 0 --autosave 50 --delay 0.5 --max-pages 20 --per-page 30
```

If `--folder` is omitted, the CLI looks for a `Verificacion OEM` folder on the Desktop (including OneDrive) before falling back to the current directory.

Key flags:

- `--batch` / `--start` — how many rows to process and where to start (0-indexed).
- `--autosave` — writes a partial `.xlsx` every N rows (`0` disables it).
- `--resume` — replays `run_artifacts/run_log.jsonl` to skip already-processed rows and continue where the last run left off (JSONL-based resume).
- `--headful` — shows the browser window (headless by default).
- `--max-pages` / `--per-page` — pagination limits per search; the scraper also stops early once a row's match count crosses the configured early-stop threshold (`max_count` in `CounterConfig`), since only the count relative to that threshold matters, not the exact total.
- `--proxy`, `--timeout`, `--require-country` — network and connection controls.

Run the test suite:

```powershell
python -m pytest -q
```

### Output

- Partial saves: `<input>_validated_partial_<start>_<end>.xlsx`.
- Final result: `<input>_validated.xlsx`, with `Validacion Original` / `Validacion Paralelo` columns filled in.
- Per-row structured logging: `run_artifacts/run_log.jsonl` (one JSON object per row — status, counts, timing, cache hits, errors).
- Run summary: `run_artifacts/summary.json` (totals, throughput, error/timeout counts).

## Project structure

```
verificacion_oem/       # Maintained package
  cli.py                 # Argument parsing and CLI entry point
  config.py               # AppConfig / CounterConfig (columns, batch size, early-stop threshold, etc.)
  excel_handler.py         # Excel discovery, reading, validation, saving
  query_builder.py         # Search-query construction and filtering rules
  scraper.py                # Playwright browser automation against the catalog site
  processor.py               # Orchestrates rows -> queries -> counts -> logging -> autosave
  logger.py                   # JSONL structured logging, resume, and run summaries
tests/                   # pytest test suite
archive/                # Superseded scraper implementations, kept for reference only
oem_verifier/, oem_verify_OK.py  # Legacy pre-refactor scripts, no longer maintained
```

## Public demo stack

Python · Pandas · Playwright · OpenPyXL · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing

## Note

This is a portfolio version of the project. It contains no real inventory data, no production `.xlsx` files, and no `run_artifacts/` output — those are excluded via `.gitignore` and generated locally when the tool is run.
