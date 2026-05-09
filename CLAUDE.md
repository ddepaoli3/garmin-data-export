# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project does

`garmin_export.py` downloads all health and fitness data from a Garmin Connect account and writes it as a plain text file with raw JSON data blocks. Output is designed for LLM consumption (NotebookLM, ChatGPT, Claude). The .NET project (`Program.cs`) is a thin wrapper that locates Python and invokes the script.

## Running the tool

```bash
# Create venv and install dependencies
uv sync

# First-time login (caches tokens in ~/.garminconnect/)
uv run garmin_export.py --login

# Default export (last 30 days, up to 100 activities)
uv run garmin_export.py

# Full history export, split for NotebookLM upload limits
uv run garmin_export.py --all --split

# Incremental update since last export
uv run garmin_export.py --update

# Via .NET wrapper
dotnet run
dotnet run -- --all --split
```

Credentials can be set via `.env` file or `GARMIN_EMAIL`/`GARMIN_PASSWORD` environment variables.

## Architecture

The entire tool is a single file: `garmin_export.py`. It has three classes:

- **`RateLimiter`** — Thread-safe adaptive pacer. Starts at 0.15s delay, doubles on HTTP 429 (max 10s), decays on success streaks. Forces a 2s pause every 250 calls.
- **`ExportCache`** — Persistent JSON file cache under `export/.cache/`. Three namespaces: `daily/` (per-day health), `activities/` (per-activity), `sections/` (whole-section blobs). Cache never invalidates; use `--no-cache` or delete `.cache/` to force re-fetch.
- **`GarminExporter`** — Orchestrator. Authenticates via `garth`/`python-garminconnect` SSO, iterates sections, writes plain text output, handles Ctrl-C gracefully (partial exports are saved).

## Concurrency model

Daily health and hydration/nutrition endpoints use `ThreadPoolExecutor(max_workers=4)`. All threads share one `RateLimiter` with a `threading.Lock`. Activities are fetched sequentially (~8 detail calls each).

## Key design decisions

**Plain `.txt` with raw JSON** — not markdown. NotebookLM has known RAG indexer bugs with `.md` files and skips content inside code fences. All section headers are plain text; no markdown formatting is used anywhere in the output.

**Permanent cache** — historical health data does not change. Cache is never invalidated automatically, making interrupted `--all` exports fully resumable.

**Chunked date ranges** — several Garmin endpoints return HTTP 400 for date ranges longer than ~1 year. The `_chunked_date_call()` helper splits ranges into 365-day segments and merges results.

**Compact mode** — `--compact` strips null/empty/zero fields, uses single-line JSON, drops activity time-series, and downsamples high-frequency daily data (heart rate, stress, sleep, etc.) to hourly averages. Garmin returns time-series in two formats: list-of-dicts `[{"timestamp": ..., "value": ...}]` and list-of-lists `[[timestamp, value], ...]` — `_downsample_timeseries()` handles both.

**`--split` implies `--compact`**. **`--update` implies `--compact`**.

## Output location

- Standard: `export/garmin_export_YYYY-MM-DD_HHMMSS.txt`
- Compact: `...._compact.txt`
- Split: `..._split_part1ofN.txt`, `..._split_part2ofN.txt`, etc.
- Update: `..._compact_update.txt`
- Cache: `export/.cache/`

## .NET wrapper

`Program.cs` (top-level statements, .NET 11) locates `python`/`python3`, falls back to common Windows install paths, and optionally installs Python via `winget` on Windows. It copies `garmin_export.py` to the build output directory so `dotnet run` works from any location.
