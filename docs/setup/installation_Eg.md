# installation_Eg.md — Quant Experience Project

## mac
1. Install Python 3.11 (brew install python@3.11)
2. Create virtual environment: python3 -m venv venv
3. Activate: source venv/bin/activate
4. Dependencies: pip install -r requirements.txt

## windows
1. Install Python 3.11 (https://www.python.org/downloads/)
2. Create virtual environment: python -m venv venv
3. Activate: venv\Scripts\activate
4. Dependencies: pip install -r requirements.txt

## Verify Operation
- uvicorn app.main:app --reload
- Access http://localhost:8000 in browser
- Success if "Hello, Quant!" is displayed
