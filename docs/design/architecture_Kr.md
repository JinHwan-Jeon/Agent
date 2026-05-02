# architecture_Kr.md — 퀀트 체험 프로젝트

## 폴더 구조
project-name/
├── app/
│   ├── api/         (엔드포인트)
│   ├── services/    (비즈니스 로직)
│   ├── models/      (DB 모델)
│   └── main.py      (FastAPI 진입점)
├── frontend/        (Next.js)
└── docs/

## 모듈별 역할
- app/api/       : HTTP 요청 받아 service 호출, 응답 JSON 반환
- app/services/  : yfinance 호출, 데이터 가공
- app/models/    : SQLite 테이블 모델

## 데이터 흐름
브라우저 → /api/stocks/{code} → service → yfinance → SQLite → JSON → 차트

## 외부 의존성
- yfinance       : 주가 데이터
- fastapi        : 웹 서버
- sqlalchemy     : DB ORM
- chart.js       : 프론트 차트
