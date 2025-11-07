# kc_to_sqlite.py  
iOS KnowledgeC.db Parser for Digital Forensics

A lightweight Python tool for parsing and normalizing iOS `KnowledgeC.db` files used in user activity analysis and digital forensic research.  
This script was developed as part of a forensic study on *mobile app-switching artifacts for user behavior reconstruction* and is publicly released to ensure reproducibility and transparency.

---

## Overview

`kc_to_sqlite.py` automatically detects schema differences across iOS versions and converts raw timestamps (Mac Absolute Time) into human-readable UTC and KST ISO8601 formats.  
The output is a normalized SQLite database designed for quick filtering, timeline reconstruction, and cross-artifact comparison.

### Key Features
- Auto-detection of KnowledgeC.db schema (`ZOBJECT`, `ZSTREAMNAME`, `ZSTRUCTUREDMETADATA`)
- Converts **Mac Absolute Time → UTC / KST (ISO8601)**  
- Calculates **event duration (seconds)**  
- Exports to a new SQLite DB with three structured tables:
  - `events` — parsed activity log  
  - `metadata` — conversion info and context  
  - `events_preview` — sample 50 records for quick inspection  
- Indexed output for efficient queries by time, stream, or bundle ID

---

## Script Structure

| Function | Description |
|-----------|--------------|
| `mac_to_dt()` | Converts Mac Absolute Time (seconds since 2001-01-01 UTC) to Python datetime |
| `build_query()` | Dynamically builds SELECT query to adapt to schema differences |
| `convert_and_write()` | Executes query, normalizes timestamps, calculates duration, writes to SQLite |
| `main()` | Command-line entry point that handles arguments and I/O paths |

---

## Usage

### Requirements
```bash
pip install pandas
```

### Run Example
```bash
python kc_to_sqlite.py --in "D:\KnowledgeC.db" --out "D:\KnowledgeC_parsed.sqlite"
```

This command converts the original KnowledgeC.db into a new SQLite file (KnowledgeC_parsed.sqlite)
with normalized timestamps (UTC/KST) and event duration information.
