# RepoLens 🔍

> **Understand any codebase in seconds, not hours** — AI-powered repository intelligence combining architectural visualization, security auditing, impact analysis, and conversational code Q&A.

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?style=flat-square&logo=mongodb)
![Redis](https://img.shields.io/badge/Redis-Session_Cache-DC382D?style=flat-square&logo=redis)
![Groq](https://img.shields.io/badge/AI-Groq_LLM-F55036?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss)

---

## Architecture Overview

```mermaid
flowchart LR
    U[Developer] -->|GitHub URL / OAuth| FE[React 19 + Vite UI]
    FE -->|REST & SSE Stream| API[Express 5 API]
    API -->|Shallow Clone| GIT[simple-git Indexer]
    GIT -->|AST & File Tree| AI[Groq LLM Engine]
    AI -->|Code Q&A / Security / Tour| API
    API <-->|Session Cache| REDIS[(Redis)]
    API <-->|Saved Analyses| MONGO[(MongoDB)]
```

---

## Key Features

### Core Repository Intelligence
- **Instant GitHub Ingestion** — Shallow-clones and indexes public or OAuth-connected repositories in seconds.
- **Architecture Tour** — Guided, step-by-step AI walkthrough of entry points, core services, and data flow.
- **Security Scorecard** — Automated vulnerability & secret-leakage scanning across indexed source files.
- **Impact Analyzer & Path Finder** — Trace cross-file dependencies and see blast-radius impact before refactoring.
- **Handover Doc Generator** — One-click generation of structured `HANDOVER_DOC.md` onboarding documentation.

### Interactive Visualization & Chat
- **Interactive Treemap & File Tree** — Explore repository structure, file weights, and syntax-highlighted source code.
- **Context-Aware AI Copilot** — Ask natural-language questions grounded directly in the repository's indexed files via streaming SSE.
- **Persistent Shareable Sessions** — JWT authentication, GitHub OAuth repo picker, and refresh-safe analysis URLs backed by Redis & MongoDB.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, React Router 7, Zustand 5, Tailwind CSS 4, Axios, React Syntax Highlighter |
| **Backend** | Node.js, Express 5, Mongoose 9 (MongoDB), ioredis (Redis), `simple-git`, JWT, Bcrypt |
| **AI Engine** | Groq SDK (High-speed LLM inference + SSE streaming) |

---

## Project Structure

```text
RepoLens/
├── Backend/
│   └── src/
│       ├── controllers/   # Route handlers (analyze, auth, chat, github)
│       ├── models/        # Mongoose schemas (Analysis, User)
│       ├── routes/        # Express API routes
│       ├── services/      # Git indexer, LLM engine, securityScanner, impactAnalyzer, tourEngine
│       ├── middlewares/   # JWT auth & error handling
│       └── utils/         # Async wrappers & helpers
└── Frontend/
    └── src/
        ├── components/    # ChatPanel, ArchitectureTour, SecurityScorecard, PathFinderPanel, HandoverDocPanel
        ├── hooks/         # useChat, useHandoverDoc, useSecurityAudit
        ├── pages/         # AppPage, Auth, Dashboard
        └── store/         # Zustand global state
```

---

## Getting Started

### 1. Backend Setup
```bash
cd Backend
npm install
```
Create `Backend/.env`:
```env
PORT=4000
MONGO_URI=mongodb+srv://...
GROQ_API_KEY=gsk_...
ACCESS_TOKEN_SECRET=your_access_secret
ACCESS_TOKEN_EXPIRY=7d
REFRESH_TOKEN_SECRET=your_refresh_secret
REFRESH_TOKEN_EXPIRY=14d
NODE_ENV=development
```
Run the server:
```bash
npm run dev
```

### 2. Frontend Setup
```bash
cd Frontend
npm install
npm run dev        # Runs on http://localhost:5173
```
Optional `Frontend/.env`:
```env
VITE_API_URL=http://localhost:4000/api
```
