# deploy_Kr.md — 퀀트 체험 프로젝트

## 배포 환경
- 프론트: Vercel (Next.js 자동 감지)
- 백엔드: Render (FastAPI Python)
- DB: Render 영속 디스크 SQLite

## 환경변수
- DATABASE_URL  : SQLite 경로
- FRONT_ORIGIN  : 프론트 URL (CORS 용)

## 절차
1. main 브랜치에 push
2. Vercel · Render 자동 감지 → 빌드
3. 배포 URL 확인
4. test-checklist_Kr.md 다시 (배포 환경에서)
