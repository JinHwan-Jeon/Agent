# rules_Eg.md — Quant Experience Project

## Code Rules
- Python 3.11
- 4 spaces indentation
- function names snake_case, class names PascalCase
- Comments in Korean are OK, variable/function names in English

## Library Restrictions
- Data collection: yfinance only
- DB: SQLite (sqlalchemy)
- API: FastAPI

## Folder Structure
- app/api/      : Endpoints
- app/services/ : Business logic
- app/models/   : DB models

## Writing Style
- One function does one thing
- Use try-except for external API calls
- Record important decisions in context_Eg.md
