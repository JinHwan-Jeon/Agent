# installation_Kr.md — 퀀트 체험 프로젝트

## mac
1. Python 3.11 설치 (brew install python@3.11)
2. 가상환경 생성: python3 -m venv venv
3. 활성화: source venv/bin/activate
4. 의존성: pip install -r requirements.txt

## windows
1. Python 3.11 설치 (https://www.python.org/downloads/)
2. 가상환경 생성: python -m venv venv
3. 활성화: venv\Scripts\activate
4. 의존성: pip install -r requirements.txt

## 동작 확인
- uvicorn app.main:app --reload
- 브라우저에서 http://localhost:8000 접속
- "Hello, Quant!" 표시되면 성공
