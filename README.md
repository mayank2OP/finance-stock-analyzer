<div align="center">

# StockPilot

### Evidence-grounded stock research with reproducible signals and constrained AI review

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)](https://neon.tech/)

[**Launch application**](https://frontend-1xp1sdk0g-mayank-rawats-projects-d0f398be.vercel.app) | [**Explore API**](https://finance-stock-analyzer.onrender.com/docs) | [**Check service health**](https://finance-stock-analyzer.onrender.com/health)

</div>

StockPilot combines reproducible quantitative rules with constrained AI agents in a unified full-stack monorepo. Yahoo Finance supplies the market evidence, the Python backend calculates indicators and locks the signal, CrewAI agents using Gemini select and summarize supplied evidence, and the Next.js frontend presents every metric, rule contribution, and source link clearly.

## Repository Structure

| Directory | Stack | Purpose | Docs |
|---|---|---|---|
| `backend/` | Python 3.11, FastAPI, CrewAI, SQLAlchemy | Quantitative engine, JWT auth, backtesting, persistence, and REST API | [Backend README](backend/README.md) |
| `frontend/` | Next.js 16, React 19, TypeScript | Evidence-first research workspace, watchlist, history, and backtest UI | [Frontend README](frontend/README.md) |

## Product Tour

### 1. Evidence-first sign-in experience

<p align="center">
  <img src="backend/docs/images/stockpilot-welcome.png" alt="StockPilot welcome and sign-in experience" width="100%" />
</p>

### 2. Inspectable research workspace

<p align="center">
  <img src="backend/docs/images/stockpilot-analysis.png" alt="StockPilot analysis workspace with calculation proof" width="100%" />
</p>

### 3. Documented FastAPI contract

<p align="center">
  <img src="backend/docs/images/stockpilot-api-docs.png" alt="StockPilot FastAPI Swagger documentation" width="100%" />
</p>

## Learning Handbooks

| Guide | Download |
|---|---|
| Backend learning and interview handbook | [Open PDF](backend/output/pdf/stockpilot-backend-learning-handbook.pdf) |
| Frontend learning and interview handbook | [Open PDF](backend/output/pdf/stockpilot-frontend-learning-handbook.pdf) |

## Architecture

```mermaid
flowchart LR
    U["User enters a ticker"] --> FE["Next.js Frontend (frontend/)"]
    FE --> API["FastAPI + JWT (backend/)"]
    API --> YF["Yahoo Finance prices, metadata, news"]
    YF --> QE["Quantitative engine"]
    QE --> LOCK["Locked signal, risk, and proof"]
    LOCK --> AG["CrewAI evidence review"]
    AG --> RES["Explainable API response"]
    API <--> DB["Neon PostgreSQL"]
    RES --> FE
```

## Run Locally

### 1. Start the Backend (`backend/`)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Add GEMINI_API_KEY and JWT_SECRET to backend/.env
uvicorn stock_crew:app --reload
```

Open `http://127.0.0.1:8000/docs`.

### 2. Start the Frontend (`frontend/`)

In a separate terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open `http://localhost:3000` (configured to connect to `http://127.0.0.1:8000` by default).

## Testing

- **Backend:** `cd backend && python -m unittest discover -s tests -v`
- **Frontend:** `cd frontend && npm run lint && npm test`

## Deployment

Because both services now live in a single monorepo:

### Backend on Render (`backend/`)

If the backend service is already deployed on Render from `mayank2OP/finance-stock-analyzer`:
1. Open your service in the **Render Dashboard** → **Settings** → **Build & Deploy**.
2. Set **Root Directory** to `backend` (this lets Render find `backend/Dockerfile` and `backend/requirements.txt`).
3. Keep **Docker** as the runtime (or use the included [`render.yaml`](render.yaml) Blueprint for a fresh setup).
4. Verify your environment variables (`GEMINI_API_KEY`, `JWT_SECRET`, `DATABASE_URL`, `CORS_ORIGINS=https://frontend-1xp1sdk0g-mayank-rawats-projects-d0f398be.vercel.app`) and trigger a manual deploy.

### Frontend on Vercel (`frontend/`)

1. Import `mayank2OP/finance-stock-analyzer` in **Vercel** (or update your existing Vercel project's Git connection).
2. Under **Settings** → **General** → **Root Directory**, set it to `frontend`.
3. Set the environment variable:
   ```env
   NEXT_PUBLIC_API_URL=https://finance-stock-analyzer.onrender.com
   ```
4. Deploy and ensure the Vercel domain is included in the backend's `CORS_ORIGINS`.

## Disclaimer

StockPilot is an educational research project. It does not provide personalized financial advice, and its signals or backtests should not be treated as recommendations or guarantees.

## Authors

Built by [Mayank Rawat](https://github.com/mayank2OP) and [Rishit Shrivastava](https://github.com/RishitShri).
