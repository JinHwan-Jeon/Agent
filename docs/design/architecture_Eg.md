# architecture_Eg.md — Quant Experience Project

## Folder Structure
project-name/
├── app/
│   ├── api/         (Endpoints)
│   ├── services/    (Business Logic)
│   ├── models/      (DB Models)
│   └── main.py      (FastAPI Entry Point)
├── frontend/        (Next.js)
└── docs/

## Role by Module
- app/api/       : Receives HTTP requests, calls service, returns JSON response
- app/services/  : Calls yfinance, processes data
- app/models/    : SQLite table models

## Data Flow
Browser → /api/stocks/{code} → service → yfinance → SQLite → JSON → Chart

## External Dependencies
- yfinance       : Stock price data
- fastapi        : Web server
- sqlalchemy     : DB ORM
- chart.js       : Frontend chart
