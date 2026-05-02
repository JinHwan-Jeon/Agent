# incident_Eg.md — Quant Experience Project

## 2026-05-13 · ModuleNotFoundError: No module named 'yfinance'
- Cause: Executed without activating the virtual environment.
- Solution: Run again after 'source venv/bin/activate'.
- Note: Activation is required every time a new VSCode terminal is opened.

## 2026-05-15 · CORS Error (Frontend → Backend)
- Cause: CORS middleware not attached to FastAPI.
- Solution: Add 'from fastapi.middleware.cors import CORSMiddleware'.
- Code Reference: add_middleware(...) in app/main.py.
