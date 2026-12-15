<div align="center">

# 🧭 Choose Your Own Adventure AI

**An AI-powered interactive storytelling app that generates branching stories on any theme, where every choice shapes the ending.**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)

</div>

---

> 🔗 **Live demo:** _add link here_

---

## ✨ Features

- 🎭 **Any theme, any story:** type a theme (fantasy, sci-fi, mystery...) and the LLM builds a full story tree.
- 🌳 **Branching narrative:** every node offers choices that lead to different paths, losing endings and winning endings.
- ⚡ **Async generation:** story creation runs as a background job; the UI polls its status and shows a loading state.
- 🗂️ **Persistent stories:** stories and nodes are stored in a relational database and tied to a session.
- 🧱 **Structured LLM output:** responses are parsed into validated Pydantic models, so malformed output is caught instead of breaking the app.
- 📖 **Auto-generated API docs** at `/docs` (Swagger) and `/redoc`.

---

## 🏗️ Architecture

```
┌──────────────┐   REST (axios)   ┌───────────────────┐   LangChain   ┌──────────┐
│ React + Vite │ ───────────────▶ │  FastAPI backend  │ ────────────▶ │  OpenAI  │
│  (frontend)  │ ◀─────────────── │  routers / jobs   │ ◀──────────── │ gpt-4o-  │
└──────────────┘                  └─────────┬─────────┘   Pydantic    │   mini   │
                                            │ SQLAlchemy               └──────────┘
                                            ▼
                                  ┌───────────────────┐
                                  │ PostgreSQL / SQLite│
                                  └───────────────────┘
```

**Flow:** the user submits a theme → the API creates a job and returns its ID → a background task asks the LLM for a structured story tree → nodes are saved to the DB → the frontend polls the job, then loads and plays the story node by node.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, React Router, Axios, Vite |
| **Backend** | FastAPI, Uvicorn, Pydantic, SQLAlchemy |
| **AI** | LangChain, OpenAI `gpt-4o-mini` |
| **Database** | PostgreSQL (production), SQLite (local dev) |
| **Deployment** | Choreo-ready config included |

---

## 📁 Project Structure

```
Choose-Your-Own-Adventure-AI/
├── backend/
│   ├── core/          # config, prompts, LLM story generator
│   ├── db/            # database session and table creation
│   ├── models/        # SQLAlchemy models (Story, StoryNode, Job)
│   ├── routers/       # API endpoints (story, job)
│   ├── schemas/       # Pydantic request/response schemas
│   └── main.py        # FastAPI entry point
└── frontend/
    └── src/components/  # ThemeInput, StoryGenerator, StoryLoader, StoryGame
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.13+
- Node.js 18+
- An [OpenAI API key](https://platform.openai.com/api-keys)

### 1. Clone the repo
```bash
git clone https://github.com/lakshaan121/Choose_your_Adventure.git
cd Choose_your_Adventure
```

### 2. Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env`:
```env
OPENAI_API_KEY=your_key_here
DEBUG=True
DATABASE_URL=sqlite:///./database.db
ALLOWED_ORIGINS=http://localhost:5173
```

Run it:
```bash
python main.py
```
API: `http://localhost:8000` · Docs: `http://localhost:8000/docs`

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
App: `http://localhost:5173`

---

## 🔌 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/stories/create` | Start generating a story for a theme (returns a job) |
| `GET` | `/api/jobs/{job_id}` | Check generation status |
| `GET` | `/api/stories/{story_id}/complete` | Fetch the full story tree |

> Exact paths may vary slightly; see `/docs` for the live spec.

---

## 🧠 What I Learned

- Designing **prompts that return strict, parseable structure** from an LLM and validating it with Pydantic.
- Modeling a **tree-shaped narrative** in a relational database.
- Handling **long-running AI calls** with background jobs and client-side polling.
- Connecting a **React SPA to a FastAPI backend** with CORS and environment-based config.

---

## 🔮 Roadmap

- [ ] Streaming story text as it generates
- [ ] User accounts and saved story history
- [ ] Story illustrations
- [ ] Share a story via link

---

## 👤 Author

**Lakshaan** · [GitHub](https://github.com/lakshaan121)

⭐ If you like this project, give it a star!
