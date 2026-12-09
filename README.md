# Automotive OEM Validation Automation

[English](README.md) · [Español](README.es.md) · [Portfolio](https://matiasmaher78.github.io/automation/python/scraping/2026/01/21/validacion-oem.html)

I designed, implemented and operated an OEM reference screening workflow. I separated controlled browser acquisition from data processing, preserved traceable results and retained human review when evidence was insufficient.

I ran documented campaigns of **4,907 and 2,132 rows**. The second recorded **2,109 queries**, **549 cache hits**, **1,560 cache misses**, **43 references skipped for unsupported characters**, **zero recorded errors and zero recorded timeouts**, and approximately **4 h 51 min**, corresponding to the summary's **8.21 s per row**.

## Workflow I built

![Automotive OEM Validation Automation](assets/architecture/validation-original-en.svg)

**Stack:** Python · Pandas · Playwright · OpenPyXL · Excel Automation · Browser Automation · JSONL Logging · CLI · Batch Processing.

| Technology / capability | My responsibility |
|---|---|
| Python | I coordinated input adapters, the acquisition worker and output preparation. |
| Pandas | I read and prepare the local Excel data while preserving reference codes as text. |
| Playwright | I ran controlled catalog searches, scrolling, pagination and unique-link counting. |
| OpenPyXL | I wrote review columns, partial saves and final XLSX workbooks. |
| Excel Automation | I connected spreadsheet input, validation, autosave and review-ready output. |
| Browser Automation | I reused browser resources and control pagination, timeouts and request pacing. |
| JSONL Logging | I recorded row-level states, counts, timing and errors for traceability and recovery. |
| CLI | I exposed local batch, start, autosave, resume and connection parameters. |
| Batch Processing | I segmented inventory rows into controlled campaigns with recoverable progress. |

## Public demo and runnable scope

In this demo I publish local Excel processing and Playwright acquisition. I retain the public catalog provider identified in the source; I sanitized business data and omitted enterprise artifacts without fully anonymizing the connector. I retain the original installation and execution instructions for the local workflow.

I use Pandas, Playwright and OpenPyXL in the maintained package. `requests` supports the optional connection check; BeautifulSoup remains declared for legacy components, rather than as the maintained package's parser. I retain all existing dependencies and legacy files.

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
python -m verificacion_oem.cli --folder "C:\Users\<username>\OneDrive\Desktop\Verificacion OEM" --batch 500 --start 0 --autosave 50 --delay 0.5 --max-pages 20 --per-page 30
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
README.md / README.es.md # Project documentation
assets/architecture/     # Enterprise and acquisition diagrams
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
