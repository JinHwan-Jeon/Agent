# deploy_Eg.md — Quant Experience Project

## Deployment Environment
- Frontend: Vercel (Next.js auto-detect)
- Backend: Render (FastAPI Python)
- DB: Render Persistent Disk SQLite

## Environment Variables
- DATABASE_URL  : SQLite path
- FRONT_ORIGIN  : Frontend URL (for CORS)

## Procedure
1. push to main branch
2. Vercel / Render auto-detect → build
3. Check deployment URL
4. Do test-checklist_Eg.md again (in deployment environment)
