# incident_Kr.md — 퀀트 체험 프로젝트

## 2026-05-13 · ModuleNotFoundError: No module named 'yfinance'
- 원인: 가상환경 활성화 안 한 상태로 실행.
- 해결: source venv/bin/activate 후 다시 실행.
- 메모: VSCode 터미널 새로 열 때마다 활성화 필요.

## 2026-05-15 · CORS 에러 (프론트 → 백엔드)
- 원인: FastAPI 에 CORS 미들웨어 안 붙임.
- 해결: from fastapi.middleware.cors import CORSMiddleware 추가.
- 코드 참고: app/main.py 의 add_middleware(...).
