# AgentInsight AI

AgentInsight AI is a full-stack multi-agent business intelligence platform. Upload a CSV or Excel dataset to run automated data auditing, exploratory analysis, machine learning anomaly detection, natural-language SQL querying, and executive reporting. Each user gets an isolated workspace with persistent run history.

![AgentInsight AI Architecture Overview](docs/screenshots/landing-page.png)

## Who It Is For

- **Data Analysts and Business Teams:** Inspect messy spreadsheets, detect anomalies, and generate charts without manual scripting.
- **Developers:** Extend a modular LangGraph, FastAPI, and React multi-agent pipeline with strict validation boundaries.

## Features

- **Data Quality:** Audits `.csv`, `.xlsx`, and `.xls` files (up to 20 MB, 100,000 rows, 200 columns), parses currencies/dates, protects IDs, and logs row issues without dropping data.
- **EDA:** Computes summary statistics, Pearson correlations, categorical counts, and monthly trends.
- **ML and Model Builder:** Runs Isolation Forest anomaly detection, linear trend forecasting, workspace model training, and Colab ZIP exports.
- **SQL and RAG Assistant:** Converts natural language to read-only SQLite `SELECT` queries (validated via SQLGlot) and searches audit logs using TF-IDF.
- **Workspaces and Exports:** Supports user accounts (`/signup`, `/login`), run history restore, and CSV, JSON, and HTML exports.

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, LangGraph, pandas, NumPy, scikit-learn, SQLAlchemy, SQLite, SQLGlot, Groq API
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Recharts, Three.js

## Setup Steps

### 1. Clone the repository
```bash
git clone https://github.com/umesh-dev31/MultiAgentBI.git
cd MultiAgentBI
```

### 2. Backend setup
```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows PowerShell (macOS/Linux: source .venv/bin/activate)
pip install -r backend/requirements.txt
copy backend\.env.example backend\.env
```
Optionally set `GROQ_API_KEY` in `backend/.env` for LLM-powered SQL and summaries.

### 3. Frontend setup
```bash
cd frontend
npm install
cd ..
```

### 4. Start the application
On Windows, launch both servers from the root:
```bat
dev.bat
```
Or run them in separate terminals:
```bash
# Terminal 1 (Backend)
cd backend
.\run.bat

# Terminal 2 (Frontend)
cd frontend
npm run dev
```

## How to Use

1. Open `http://localhost:5173` in your browser.
2. Click **Launch**, create an account at `/signup` (or sign in at `/login`), and enter `/workspace`.
3. Go to the **Upload** tab and drop a `.csv`, `.xlsx`, or `.xls` file.
4. Wait for the background job pipeline to finish.
5. Open **Data Quality**, **EDA**, **Ask** (SQL and RAG), **ML Insights**, **Insights**, or **History** to inspect results or export reports.

| Data Quality | Exploratory Data Analysis |
|---|---|
| ![Data Quality](docs/screenshots/data-quality.png) | ![EDA](docs/screenshots/eda-dashboard.png) |

| SQL and RAG Assistant | Business Insights |
|---|---|
| ![SQL Assistant](docs/screenshots/sql-rag-assistant.png) | ![Business Insights](docs/screenshots/business-insights.png) |

## Folder Structure

```text
insight/
├── backend/
│   ├── agents/        # Data, EDA, ML, SQL, Visualization, Insight, Knowledge agents
│   ├── db/            # SQLAlchemy engine and ORM models
│   ├── orchestrator/  # LangGraph workflow and state definitions
│   ├── tests/         # Pytest unit and integration tests
│   ├── jobs.py        # Supervised background job queue
│   └── main.py        # FastAPI routes and server lifecycle
├── frontend/
│   └── src/
│       ├── components/ # Dashboard, Upload, EDA, ML, SQL, History, Auth UI
│       ├── context/    # Theme switcher context
│       └── App.tsx     # Routing and workspace state
├── docs/screenshots/  # UI screenshots
└── dev.bat            # Starts backend and frontend together
```

## Troubleshooting

- **Backend offline or proxy errors:** Confirm the backend runs on `http://127.0.0.1:8000` (Vite proxies `/api` and `/health` there).
- **Missing Python environment:** Run `setup_backend.bat` or create `.venv` and install `backend/requirements.txt`.
- **Upload rejected:** Default limits in `backend/config.py` are 20 MB, 100,000 rows, and 200 columns.
- **Only basic SQL works:** Add `GROQ_API_KEY` in `backend/.env` and restart the backend.
