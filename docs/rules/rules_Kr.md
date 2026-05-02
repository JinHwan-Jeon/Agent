# rules_Kr.md — 퀀트 체험 프로젝트

## 코드 규칙
- Python 3.11
- 들여쓰기 4 space
- 함수명 snake_case, 클래스명 PascalCase
- 주석은 한국어 OK, 변수·함수명은 영어

## 라이브러리 제한
- 데이터 수집: yfinance 만
- DB: SQLite (sqlalchemy)
- API: FastAPI

## 폴더 구조
- app/api/      : 엔드포인트
- app/services/ : 비즈니스 로직
- app/models/   : DB 모델

## 작성 방식
- 한 함수는 한 가지만
- 외부 API 호출은 try-except
- 중요한 결정은 context_Kr.md 에 기록
