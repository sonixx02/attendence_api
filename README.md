# Attendance Analytics API

A Python and FastAPI service for employee attendance tracking, shift-aware time calculations and workforce analytics backed by MongoDB.

## Features

- Employee records, punch-in and punch-out workflows, attendance regularization and history.
- Time-zone-aware attendance calculations, including overnight shifts, grace periods and overtime.
- Department summaries, attendance trends and late-arrival leaderboards with consistent ranking.
- Database-side filtering, sorting and pagination.
- Compound and unique indexes, duplicate-key handling and atomic updates to protect against concurrent requests.
- Query execution plan inspection and integration tests.

## Technology

Python, FastAPI, Pydantic, MongoDB.

## Local setup

```bash
git clone https://github.com/sonixx02/attendence_api.git
cd attendence_api
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

Create a local `.env` with `MONGO_URI` and `MONGO_DB` pointing to your development database. MongoDB 6.0 or newer is required.

```bash
python sample_seed.py
uvicorn app.main:app --port 8000 --reload
```

Interactive API documentation: http://localhost:8000/docs

## Testing

```bash
python -m unittest discover -s tests -v
```

The engineering review documents 12 passing integration tests and fixes for 24 starter defects or missing implementations. Use a development database for tests and sample data.

## Design and documentation

- [API contract](openapi.yaml): endpoints and attendance business rules.
- [Data model](DATA_MODEL.md): employee and attendance document structure.
- [Engineering review](REVIEW.md): defect analysis, fixes and test evidence.
- [Design decisions](DECISIONS.md): indexing, concurrency, ranking and reporting trade-offs.
- `sample_data/`: nine sample documents in MongoDB Extended JSON.

This is a locally runnable engineering project; no production deployment is claimed.
