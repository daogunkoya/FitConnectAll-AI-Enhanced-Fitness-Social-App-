# FitConnectAll on Railway — Deployment Guide

This guide standardizes Railway as the single platform for Web, API, PostgreSQL, Redis, and Realtime (WebSockets).

## Prerequisites
- Railway account and project
- Railway CLI installed (`npm i -g @railway/cli`)
- GitHub repo connected to Railway (recommended)
- Node.js 20+ locally

## Services Overview
- API: NestJS + Fastify (Node 20), Socket.io
- Web: React + Vite, served as static via Node (serve) or Nginx
- DB: PostgreSQL (Railway plugin)
- Cache/Queue: Redis (Railway plugin) + BullMQ
- Storage: Cloudinary or S3 (external)

## 1) Project Setup
```bash
railway login
railway init # or railway project create
railway link    # in repo root once project exists
```

## 2) Provision Databases
In Railway dashboard (or CLI):
- Add PostgreSQL plugin → note `DATABASE_URL`
- Add Redis plugin → note `REDIS_URL`

## 3) API Service (NestJS + Fastify)
- Path: `packages/api` (adjust if different)
- Important env vars:
  - `PORT` (Railway provides; Nest should listen on it)
  - `DATABASE_URL` (from Railway Postgres)
  - `REDIS_URL` (from Railway Redis)
  - `JWT_SECRET`, `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY` (as needed)

Nixpacks detects Node and installs dependencies. Ensure `package.json` has scripts:
```json
{
  "scripts": {
    "build": "nest build",
    "start": "node dist/main.js",
    "start:prod": "node dist/main.js",
    "prestart": "npm run build"
  }
}
```
NestJS should bind: `app.listen(process.env.PORT || 3000, '0.0.0.0')`.

Sockets: Socket.io on Railway works out of the box on the API service (no serverless limits).

## 4) Web Service (React + Vite)
- Path: `packages/web`
- Build: `npm run build` → outputs `dist/`
- Serve options:
  1) Simple Node static server:
     - Add dependency: `serve`
     - `"start": "serve -s dist -l $PORT"`
     - Nixpacks will run `prestart` build then `start`.
  2) Nginx:
     - Provide a Dockerfile or Nginx config to serve `dist/` on `$PORT`.

Example `package.json` (web):
```json
{
  "scripts": {
    "build": "vite build",
    "prestart": "npm run build",
    "start": "serve -s dist -l $PORT"
  }
}
```

## 5) Environment Variables
Set in Railway for each service:
- API:
  - `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`
  - `SUPABASE_URL`, `SUPABASE_ANON_KEY` (if used)
  - `OPENAI_API_KEY` (if AI features enabled)
- Web:
  - `VITE_API_BASE_URL` (points to API service public URL)

## 6) Prisma Migrations
Run with Railway CLI from repo root:
```bash
railway run npx prisma migrate deploy --schema packages/api/prisma/schema.prisma
```
For local dev against Railway DB:
```bash
railway connect # exposes local port; then use psql/Prisma locally
```

## 7) CI/CD (GitHub Actions)
Add a workflow using Railway’s CLI to deploy on pushes to `main`:
```yaml
name: Deploy to Railway
on:
  push:
    branches: [main]

jobs:
  deploy-api:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - name: Install Railway CLI
        run: npm i -g @railway/cli
      - name: Link Railway Project
        run: railway link --project ${{ secrets.RAILWAY_PROJECT_ID }}
      - name: Set API Service
        run: railway service ${{ secrets.RAILWAY_API_SERVICE_ID }}
      - name: Deploy API
        run: railway up --service ${{ secrets.RAILWAY_API_SERVICE_ID }}

  deploy-web:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: cd packages/web && npm ci && npm run build
      - run: npm i -g @railway/cli serve
      - name: Link Railway Project
        run: railway link --project ${{ secrets.RAILWAY_PROJECT_ID }}
      - name: Set Web Service
        run: railway service ${{ secrets.RAILWAY_WEB_SERVICE_ID }}
      - name: Deploy Web
        run: railway up --service ${{ secrets.RAILWAY_WEB_SERVICE_ID }}
```
Set secrets in GitHub:
- `RAILWAY_TOKEN` (if you use auth via token)
- `RAILWAY_PROJECT_ID`, `RAILWAY_API_SERVICE_ID`, `RAILWAY_WEB_SERVICE_ID`

## 8) Domains & SSL
- Assign custom domains per service in Railway dashboard
- Ensure web `VITE_API_BASE_URL` matches API domain

## 9) Logging & Monitoring
- View logs in Railway (UI or `railway logs -f`)
- Add Sentry DSN for API and Web
- Expose `/health` and `/ready` on API for uptime checks

## 10) Rollbacks
- Railway keeps deployment history per service → rollback from UI if needed

## Troubleshooting
- API not reachable: confirm service is listening on `0.0.0.0:$PORT`
- CORS: configure allowed origins to web domain
- Prisma: ensure `DATABASE_URL` is set at deploy time before `migrate deploy`
- Sockets: if behind proxies, enable `trust proxy` and proper CORS for Socket.io

---

Links:
- Technical Architecture: ./TECHNICAL_ARCHITECTURE.md
- Development Workflow: ./DEVELOPMENT_WORKFLOW.md