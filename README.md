# Sentinel – File Integrity Monitoring System

Sentinel is a modular Python application for monitoring user-selected folders,
recording file integrity metadata, detecting changes, and presenting security
events through a Streamlit dashboard.

## Status

Phase 1 – Project Setup. The repository currently contains the project
scaffolding only; application features will be implemented incrementally.

## Technology

- Python
- Watchdog
- SQLite
- Streamlit
- Pytest

## Setup

PowerShell:

```powershell
& .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run

The Streamlit entry point will be implemented in a later phase. Once available,
run it with:

```powershell
streamlit run app.py
```

Run tests with:

```powershell
pytest
```

## Safety boundary

Sentinel is designed to observe monitored files and must never modify or delete
them. SHA-256 is used for change detection; it does not alone prove file
authenticity.

