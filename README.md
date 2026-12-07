<div align="center">

# AI Response Quality Evaluator Agent
### Development of AI Response Validation System with Hallucination Detection Assistance

[![Live Demo](https://img.shields.io/badge/Live%20Demo-responsevalidation.vercel.app-0F766E?style=for-the-badge&logo=vercel&logoColor=white)](https://responsevalidation.vercel.app/)
[![Author](https://img.shields.io/badge/Author-Dhanish%20Ladwani-2563EB?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dhanish0711)
[![Program](https://img.shields.io/badge/Infosys%20Springboard-7.0-1E293B?style=for-the-badge)](https://github.com/dhanish0711/Development-of-AI-Response-Validation-System-with-Hallucination-Detection-Assistance)
[![License: MIT](https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge)](LICENSE)

An automated, explainable **Multi-Agent AI Response Validation & Hallucination Auditing Platform** built by **Dhanish Ladwani** using **FastAPI**, **React (Vite)**, **RAG (ChromaDB + Sentence-Transformers)**, **Fine-Tuned DistilBERT**, **LangChain**, and **Google Gemini**.

[Live Application](https://responsevalidation.vercel.app/) • [System Architecture](#architecture) • [Quick Start](#getting-started) • [API Reference](#api-reference) • [Demo Video](assets/demo_video.mp4)

</div>

---

## Problem Statement & Vision

As AI-powered applications—chatbots, RAG pipelines, virtual assistants, and coding helpers—scale across industries, manual evaluation of AI outputs becomes too slow, subjective, and inconsistent. Organizations need automated, reliable, and explainable ways to audit response quality continuously before hallucinations or factual errors reach end users.

**AI Response Quality Evaluator Agent** addresses this challenge with a **multi-agent LLM-as-a-Judge + RAG grounding architecture**. Given a user question, an AI-generated response, and an optional reference answer or knowledge base corpus, the platform evaluates quality across four independent dimensions, detects unsupported or contradicted claims, and produces a transparent verdict with actionable reasoning.

---

## Key Outcomes & Implemented Modules

- **Single & Batch Evaluation Input (`SingleEvaluator`, `BatchEvaluator`):** Evaluate individual Q&A pairs interactively or upload CSV datasets with automatic column normalization (`question`/`prompt`, `response`/`answer`, `reference`/`reference_answer`).
- **RAG Knowledge Base & Vector Retrieval (`backend/src/rag/`):** Ingests `.pdf`, `.txt`, and `.md` documents, splits them into overlapping chunks, embeds via `all-MiniLM-L6-v2` (384-dim), and indexes in **ChromaDB** with an automatic pure-Python cosine-similarity fallback for serverless environments.
- **Concurrent Multi-Agent Judging Pipeline (`backend/src/agents/`):** Executes four specialized judges in parallel (`asyncio.gather`) followed by a deterministic + LLM-assisted **Verdict Agent**.
- **Fine-Tuned DistilBERT Hallucination Detection:** Decomposes responses into atomic claims and classifies them against retrieved evidence as **Supported**, **Contradicted**, or **Ungrounded**, enforcing an automatic safety veto on high-risk hallucinations.
- **MultiAgent ResearchMind (`backend/src/research/`):** A 4-stage autonomous research pipeline (`Search` → `Reader` → `Writer` → `Critic`) with 1-click cross-auditing through the Hallucination Detector.
- **Analytics Dashboard & Compliance Exports:** Interactive Recharts visualizations, filterable evaluation history, optional HS256 JWT authentication (plus instant **Guest Mode**), Light/Dark themes, and downloadable **PDF**, **JSON**, and **CSV** audit reports.

---

## Multi-Agent Pipeline

| Agent | Responsibility | Weight / Role |
| :--- | :--- | :--- |
| **Relevance Judge Agent** | Scores how directly and appropriately the response addresses the submitted prompt without topical drift. | `20%` |
| **Accuracy Judge Agent** | Verifies factual correctness against the supplied reference answer and retrieved RAG evidence. | `30%` |
| **Hallucination Detection Agent** | Cross-references atomic claims using DistilBERT NLI + LLM reasoning to flag unsupported or contradicted claims. | `25%` + Safety Veto |
| **Completeness Judge Agent** | Checks whether all essential aspects and constraints of the question are covered without omission. | `25%` |
| **Verdict Agent** | Aggregates dimension scores into a normalized `0–100` score, assigns `PASS` / `NEEDS IMPROVEMENT` / `FAIL`, and synthesizes strengths and recommendations. | Aggregator |

---

## Architecture

![System Architecture](assets/architecture_diagram.jpeg)

```text
User / Client (React 19 + Vite — https://responsevalidation.vercel.app/)
   │
   ▼  /api/* (Vite Dev Proxy / Vercel Multi-Service Rewrite)
FastAPI Backend (backend/src/main.py)
   ├──► RAG Retriever ──► Chunker ──► all-MiniLM-L6-v2 ──► ChromaDB / In-Memory Store
   ├──► Parallel Judges (Relevance │ Accuracy │ Hallucination + DistilBERT │ Completeness)
   ├──► Verdict Aggregator ──► Composite Score + Safety Veto
   ├──► ResearchMind ──► Search (Tavily/DDG) ─► Reader ─► Writer ─► Critic
   └──► Persistence & Export ──► SQLite / MySQL / MongoDB │ ReportLab PDF, JSON & CSV
```

---

## Tech Stack

- **Frontend:** React 19, Vite 8, Recharts, Axios, Lucide React, Responsive CSS (Light/Dark Mode)
- **Backend:** Python 3.12, FastAPI, Uvicorn, Pydantic, ReportLab, PyPDF
- **AI & NLP:** Google Gemini, OpenAI-compatible APIs, LangChain, Fine-Tuned DistilBERT (`transformers`, `torch`), Sentence-Transformers (`all-MiniLM-L6-v2`)
- **Vector & Relational Storage:** ChromaDB, FAISS (benchmark index), SQLite, MySQL (`pymysql`), MongoDB (`pymongo`)
- **Auth & Deployment:** HS256 JWT + PBKDF2-HMAC-SHA256, Vercel (`vercel.json`), Docker & Docker Compose, Render (`render.yaml`)

---

## Project Layout

```text
├── assets/                  # Architecture diagrams & walkthrough demo video
├── backend/
│   ├── data/                # Benchmark sample CSVs (SQuAD, TruthfulQA) & upload staging
│   ├── hallucination_model/ # Fine-tuned DistilBERT config & tokenizer
│   ├── src/
│   │   ├── agents/          # Relevance, Accuracy, Hallucination, Completeness & Verdict agents
│   │   ├── pipeline/        # Single & batch evaluation orchestrators
│   │   ├── rag/             # Document chunker, embedder & ChromaDB/memory vector store
│   │   ├── research/        # 4-stage MultiAgent ResearchMind workflow
│   │   ├── schema/          # Pydantic request/response models
│   │   ├── storage/         # Multi-DB manager (SQLite / MySQL / MongoDB)
│   │   ├── utils/           # ReportLab PDF & JSON exporter
│   │   ├── auth.py          # Optional JWT auth & password hashing
│   │   ├── config.py        # App, LLM, DB & serverless configuration
│   │   └── main.py          # FastAPI routes
│   ├── tests/               # End-to-end verification suite (run_tests.py)
│   ├── Dockerfile
│   ├── requirements.txt     # Lightweight serverless dependencies
│   └── requirements-full.txt# Full local/Docker ML dependencies
├── datasets/                # SQuAD 2.0, HaluEval & HotpotQA subsets + FAISS index & scripts
├── docs/                    # Project report, PPTX deck, guidelines & Agile tracker (docs/agile/)
├── frontend/                # React + Vite application
├── tasks/                   # Python & SQL practice notebooks
├── docker-compose.yml
├── render.yaml
└── vercel.json
```

---

## Getting Started

### Prerequisites
- **Python 3.12+**
- **Node.js 20+** and **npm**

### 1. Clone the Repository
```bash
git clone https://github.com/dhanish0711/Development-of-AI-Response-Validation-System-with-Hallucination-Detection-Assistance.git
cd Development-of-AI-Response-Validation-System-with-Hallucination-Detection-Assistance
```

### 2. Run the Backend
```bash
cd backend
cp .env.example .env
# Optional: set GEMINI_API_KEY / LLM_API_KEY / TAVILY_API_KEY (heuristic fallbacks work without keys)

# Full ML stack (PyTorch, DistilBERT, Sentence-Transformers, ChromaDB):
pip install -r requirements-full.txt

# Or lightweight API mode:
# pip install -r requirements.txt

uvicorn main:app --reload --host 127.0.0.1 --port 8000
```
Interactive API docs: `http://127.0.0.1:8000/docs`

### 3. Run the Frontend
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` (Vite automatically proxies `/api/*` to `http://127.0.0.1:8000`).

### 4. Docker Compose (Full Stack)
```bash
docker compose up --build
```
- **Frontend:** `http://localhost:3000`
- **Backend API:** `http://localhost:8000`

---

## Verification & Tests

```bash
# Run end-to-end backend tests (RAG, parallel judges, single/batch pipelines, DB, JWT auth)
python backend/tests/run_tests.py

# Build production frontend bundle
npm --prefix frontend run build
```

---

## API Reference

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service status, active judges, DB backend, and indexed chunk count |
| `POST` | `/api/evaluate` | Evaluate a single question-response pair with RAG grounding |
| `GET` | `/api/evaluation/{eval_id}` | Retrieve detailed evaluation breakdown by ID |
| `GET` | `/api/evaluations/latest` | Retrieve most recent evaluation record |
| `GET` | `/api/history` | Filterable evaluation history (`search`, `verdict`, `score_tier`, `hallucination_status`) |
| `GET` | `/api/evaluations/export/csv` | Export evaluation history as CSV |
| `POST` | `/api/batch/upload` | Upload CSV dataset and run concurrent batch validation |
| `GET` | `/api/documents` | List indexed knowledge base documents and vector statistics |
| `POST` | `/api/documents/upload` | Upload, chunk, and embed PDF/TXT/MD reference documents |
| `POST` | `/api/documents/query` | Run semantic retrieval query in the Knowledge Base playground |
| `DELETE` | `/api/documents/{doc_id}` | Delete a document from the vector store |
| `GET` | `/api/dashboard/summary` | Fetch dashboard KPI metrics, trend series, and verdict distribution |
| `GET` | `/api/report/{report_id}/{format}` | Download evaluation report (`pdf` or `json`) |
| `GET` | `/api/research/models` | List supported Gemini models for ResearchMind |
| `POST` | `/api/research/run` | Execute the 4-stage ResearchMind pipeline |
| `POST` | `/api/research/validate` | Cross-audit a ResearchMind output via the Hallucination Detector |
| `POST` | `/api/auth/register` | Register user and issue HS256 Bearer JWT |
| `POST` | `/api/auth/login` | Sign in and issue HS256 Bearer JWT |
| `GET` | `/api/auth/me` | Inspect active session or Guest Mode state |

---

## Author

- **Dhanish Ladwani** — Infosys Springboard 7.0
- **GitHub:** [@dhanish0711](https://github.com/dhanish0711)
- **Live Deployment:** [https://responsevalidation.vercel.app/](https://responsevalidation.vercel.app/)
- **License:** [MIT License](LICENSE)
