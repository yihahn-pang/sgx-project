# SGX Derivatives Data Downloader CLI

Automated SGX derivatives data retrieval with a Python CLI featuring retries, logging, and scheduling.

**Tech:** Python · CLI · Scheduling · Logging

## Overview

A command-line tool that downloads SGX derivatives tick data and trade cancellation files, either for a date range or automatically every day. It handles missing trading days, retries failed downloads, and logs everything so gaps can be recovered.

Files downloaded per trading day:

- `WEBPXTICK_DT-YYYYMMDD.zip`
- `TickData_structure.dat`
- `TC_YYYYMMDD.txt`
- `TC_structure.dat`

## Key Features

- **Range mode:** downloads every trading day between two dates (inclusive).
- **Daily mode:** runs on a schedule (default 21:00 UTC, which is 05:00 SGT the next morning, so the previous trading day is always available).
- **Skip and force:** skips files already downloaded unless `--force` is used.
- **Automatic retries:** each file is retried up to 3 times with increasing delays (5s × attempt).
- **Recovery log:** dates with final failures are written to `logs/failed_dates.txt` for manual retry.
- **Two-level logging:** `INFO` and above to the console, `DEBUG` and above to `logs/app.log`.

## Repository Structure

```
├─ main.py               # CLI entry point
├─ utils.py              # Shared helpers
├─ download_range.py     # 'range' mode logic
├─ download_daily.py     # 'daily' mode logic
├─ data/YYYYMMDD/        # Downloaded files
├─ logs/
│  ├─ app.log
│  └─ failed_dates.txt
└─ assets/               # Endpoint source screenshots
```

## Getting Started

1. Download a date range:
   ```bash
   python main.py --mode range --start 2024-01-01 --end 2024-01-31
   ```
2. Download daily on a schedule (UTC):
   ```bash
   python main.py --mode daily --time 21:00
   ```
3. Force a re-download:
   ```bash
   python main.py --mode range --start 2024-01-01 --end 2024-01-31 --force
   ```

Notes: data is available from 1 January 2021 onwards, and all times are in UTC.

## Test Scenarios

| Scenario | Command | Expected Outcome |
|---|---|---|
| Range mode, valid range | `python main.py --mode range --start 2024-01-02 --end 2024-01-05` | Creates `data/20240102` … `data/20240105` with 4 files each; logs successful downloads |
| Range mode, pre-2021 date | `python main.py --mode range --start 2020-12-30 --end 2020-12-31` | Logs *"Date is before 2021... Skipping."* for each date; no folders created |
| Range mode, weekend | `python main.py --mode range --start 2025-10-12 --end 2025-10-13` | Logs *"Could not determine SGX ID... Skipping."*; records dates in `failed_dates.txt` |
| Range mode, start after end | `python main.py --mode range --start 2024-01-31 --end 2024-01-01` | Prints *"Start date cannot be after end date."*; no files downloaded |
| Range mode, existing files | `python main.py --mode range --start 2024-01-02 --end 2024-01-03` | Logs *"Skipping existing file..."*; no duplicates unless `--force` is added |
| Daily mode, manual trigger | `python main.py --mode daily --time 13:07` | Logs scheduler start, waits until the time, runs once and downloads today's folder |
| Daily mode, invalid time | `python main.py --mode daily --time 25:99` | Prints *"Invalid time format. Use HH:MM."* and exits |
| Forced re-download | `python main.py --mode range --start 2024-01-02 --end 2024-01-02 --force` | Re-downloads all files regardless of whether they exist |
| Network failure | Disable internet or edit the URL to an invalid one | Logs retry attempts and records the date in `failed_dates.txt` |

## Context

Possible extensions: run on a cloud server for persistent daily downloads, store files in cloud object storage, and orchestrate with Airflow.
