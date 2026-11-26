<div align="center">

# StockPilot

### Evidence-grounded stock research with reproducible signals and constrained AI review

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)](https://neon.tech/)

[**Launch application**](https://stockpilot-analyzer.vercel.app) | [**Explore API**](https://finance-stock-analyzer.onrender.com/docs) | [**Check service health**](https://finance-stock-analyzer.onrender.com/health)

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

## Deployment Notes

Because both services now live in a single repository:
- **Render (Backend):** Set **Root Directory** to `backend` (uses `backend/Dockerfile`).
- **Vercel (Frontend):** Set **Root Directory** to `frontend` and configure `NEXT_PUBLIC_API_URL`.

## Disclaimer

StockPilot is an educational research project. It does not provide personalized financial advice, and its signals or backtests should not be treated as recommendations or guarantees.

## Authors

Built by [Mayank Rawat](https://github.com/mayank2OP) and [Rishit Shrivastava](https://github.com/RishitShri).
