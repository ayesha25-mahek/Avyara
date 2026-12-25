# Avyara

An AI-powered, multi-format content transformation and generation engine built with **FastAPI**, **React (TypeScript + Vite)**, **Supabase pgvector RAG**, and resilient multi-provider AI fallback pools.

> Repository: [https://github.com/ayesha25-mahek/Avyara](https://github.com/ayesha25-mahek/Avyara)

Avyara transforms source documents (`.pdf`, `.docx`, `.pptx`, `.txt`) and text prompts into publication-ready marketing, executive, and multimedia assets—streaming progress in real time over Server-Sent Events (SSE).

---

## Key Features

### 1. Multi-Format Content Generation (`/api/generate`)
Upload documents or provide a prompt to generate any combination of the following outputs with real-time SSE progress streaming:
- **LinkedIn Post** (`linkedin`) — Professional, publication-ready LinkedIn posts.
- **Twitter/X Post** (`twitter`) — Platform-optimized single tweets or threads.
- **Executive Summary** (`executive_summary`) — Concise C-suite briefing documents.
- **Presentation** (`presentation`) — Downloadable `.pptx` slide decks with speaker notes.
- **Advisory Document** (`advisory`) — Structured advisory reports with actionable recommendations.
- **Infographic** (`infographic`) — Key messaging and visual layout guides.
- **Article** (`article`) — Full-length articles or blog posts.
- **AI Video Package** (`video`) — End-to-end video pipeline producing scripts, storyboards, AI-generated scenes, voice-over narration, subtitles, and a composed `.mp4` video.

### 2. Resilient Multi-Provider AI Pools
Each modality uses sequential multi-key fallback pools so generation continues even if a key or provider hits rate limits:
- **LLM (`services/llm_pool.py`)**: Google Gemini (`GEMINI_API_KEY_1..5`) → Groq (`GROQ_API_KEY_1..5`).
- **Image (`services/image_pool.py`)**: Hugging Face Inference (`FLUX.1-schnell`, `HF_TOKEN_1..5`) → Cloudflare Workers AI (`CLOUDFLARE_ACCOUNT_ID_1..5` + `CLOUDFLARE_API_TOKEN_1..5`) → Pollinations.ai (free fallback).
- **Voice / TTS (`services/voice_pool.py`)**: ElevenLabs (`ELEVENLABS_API_KEY_1..5`) → Microsoft `edge-tts` (free fallback).
- **Video (`services/video_pool.py`)**: Interleaved Runway (`RUNWAY_API_KEY_1..5`) and Luma (`LUMA_API_KEY_1..5`) with per-scene checkpointing, falling back to image-to-video and static PIL clips.

### 3. Supabase `pgvector` RAG Pipeline (`/api/rag/*`)
- Ingest raw text or documents into PostgreSQL with `pgvector` HNSW indexing (`schema.sql`).
- Supports local `sentence-transformers` (`BAAI/bge-small-en-v1.5`, 384-dim) or OpenAI embeddings (`OPENAI_API_KEY`).
- Semantic similarity retrieval and RAG-grounded executive summary generation.

### 4. Enterprise Authentication & RBAC (`/api/*`)
- Salted `PBKDF2-HMAC-SHA256` password hashing and signed session tokens (`AUTH_TOKEN_SECRET`).
- Role-Based Access Control supporting `super_admin`, `technical_lead`, `pr_lead`, `technical_team`, and `pr_team` roles with activity logging and admin telemetry.

---

## Project Structure

```text
Avyara/
├── main.py                          # FastAPI entry point, static file mounts & unified SPA serving
├── api/
│   ├── routes.py                    # Core SSE generation, health, outputs & file download endpoints
│   ├── rag_routes.py                # pgvector RAG ingestion, retrieval & grounded summary endpoints
│   └── auth_routes.py               # Authentication, RBAC & session management
├── services/
│   ├── document_reader.py           # PDF, DOCX, PPTX, TXT extraction
│   ├── content_intelligence.py      # Content analysis & structuring
│   ├── output_router.py             # Routes requests to output-specific generators
│   ├── *_generator.py               # LinkedIn, Twitter, Exec Summary, PPTX, Advisory, Infographic, Article
│   ├── scene_planner.py             # Video storyboard & scene planning
│   ├── video_composer.py            # FFmpeg/ImageIO video, audio & subtitle assembly
│   ├── llm_pool.py                  # Multi-key Gemini + Groq LLM fallback pool
│   ├── image_pool.py                # Multi-key HF + Cloudflare + Pollinations image pool
│   ├── voice_pool.py                # Multi-key ElevenLabs + edge-tts voice pool
│   ├── video_pool.py                # Checkpointed Runway + Luma video pool
│   ├── embeddings_provider.py       # BGE / OpenAI embedding generation
│   ├── rag_db.py                    # PostgreSQL + pgvector database layer
│   └── rag_service.py               # Chunking, ingestion & retrieval orchestration
├── frontend/                        # React 18 + TypeScript + Vite + Tailwind CSS + Radix UI
├── tests/                           # Unit & integration tests
├── schema.sql                       # Supabase pgvector tables, HNSW index & match RPC
├── supabase_auth_roles_schema.sql   # Auth & RBAC database schema
├── build.sh                         # Production build script (Python + Vite frontend)
├── render.yaml                      # Render deployment configuration
└── requirements.txt                 # Python dependencies
```

---

## Prerequisites

- **Python** 3.11+
- **Node.js** 18+ and `npm` (for building/running the frontend)
- **PostgreSQL with `pgvector`** (e.g., Supabase) if using the RAG pipeline

---

## Environment Variables

Create a `.env` file in the project root. Depending on which providers and features you use, configure:

```env
# LLM Providers (multi-key fallback supported: _1 through _5)
GEMINI_API_KEY=
GEMINI_API_KEY_1=
GROQ_API_KEY=
GROQ_API_KEY_1=

# Image Generation Pools (multi-key fallback: _1 through _5)
HF_TOKEN_1=
CLOUDFLARE_ACCOUNT_ID_1=
CLOUDFLARE_API_TOKEN_1=

# Voice / TTS (multi-key fallback: _1 through _5; falls back to edge-tts)
ELEVENLABS_API_KEY_1=

# Video Generation (multi-key fallback: _1 through _5)
RUNWAY_API_KEY_1=
LUMA_API_KEY_1=

# RAG & Embeddings
SUPABASE_DB_URL=postgresql://postgres:<password>@<host>:5432/postgres
EMBEDDING_MODEL=bge-small-en-v1.5
EMBEDDING_DIMENSION=384
OPENAI_API_KEY=

# Auth & Storage
AUTH_TOKEN_SECRET=your-secret-key
OUTPUT_DIR=output
```

---

## Local Setup & Running

### 1. Backend Setup

```bash
# Clone the repository
git clone https://github.com/ayesha25-mahek/Avyara.git
cd Avyara

# Create and activate a virtual environment
python -m venv venv

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Start the FastAPI server
python main.py
```

The API will be available at `http://localhost:8000` (interactive docs at `http://localhost:8000/docs`).

### 2. Frontend Setup (Development)

```bash
cd frontend
npm install
npm run dev
```

For production, build the frontend so FastAPI serves it directly at `http://localhost:8000/`:

```bash
cd frontend
npm run build
```

---

## API Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check |
| `GET` | `/api/outputs` | List supported output formats and metadata |
| `POST` | `/api/generate` | Upload files/prompt and stream generated outputs via SSE |
| `GET` | `/api/download/{filepath}` | Download generated files from `output/` |
| `POST` | `/api/rag/init-db` | Initialize `pgvector` schema (`schema.sql`) |
| `POST` | `/api/rag/ingest-text` | Chunk, embed, and store raw text |
| `POST` | `/api/rag/ingest-files` | Ingest uploaded documents into `pgvector` |
| `POST` | `/api/rag/retrieve` | Semantic similarity search across stored chunks |
| `POST` | `/api/rag/generate-summary` | Generate a RAG-grounded Executive Summary |
| `GET` | `/api/rag/documents` | List indexed documents and chunk counts |
| `DELETE` | `/api/rag/documents/{doc_id}` | Delete a document and its chunks |

---

## Deployment (Render)

The repository includes `render.yaml` and `build.sh` for single-service deployment on Render:
- **Build Command**: `./build.sh` (installs Python packages and builds `frontend/dist`)
- **Start Command**: `python -m uvicorn main:app --host 0.0.0.0 --port $PORT`
