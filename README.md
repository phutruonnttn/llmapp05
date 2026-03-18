# llmapp05 — Multi-route LLM API + UI + evaluation tests

This repo contains:

- **`llm-multiroute/`**: A FastAPI backend that exposes 4 NLP endpoints (`classify`, `sentiment`, `summarize`, `intent`) and **routes each task to a different Ollama model** via environment variables.
- **`llm-frontend-python/`**: A Flask UI + a simple proxy for `/api/ai/*` to the backend (avoids CORS issues).
- **`promptfoo-tests/`**: PromptFoo integration evaluations (Node.js) that call the running backend.
- **`deepeval-tests/`**: DeepEval LLM evaluations (Python) that call the running backend.

## API (Backend) — `llm-multiroute`

### Endpoints

Base path: `http://localhost:8080/api/ai`

- **`POST /classify`**: `{ "text": "..." }` → labels + primaryCategory + confidence
- **`POST /sentiment`**: `{ "text": "..." }` → overallSentiment + emotions + confidence
- **`POST /summarize`**: `{ "text": "..." }` → summary + keyPoints + wordCount
- **`POST /intent`**: `{ "text": "..." }` → primaryIntent + intentCategory + confidence
- **`GET /routes`**: view the current routing table (task → model)

Swagger UI: `http://localhost:8080/swagger-ui.html`

### Configuration (env vars)

Example file: `llm-multiroute/.env.example`

- **Ollama Cloud**
  - **`OLLAMA_BASE_URL`** (default: `https://ollama.com`)
  - **`OLLAMA_API_KEY`** (required when using Ollama Cloud)
  - **`OLLAMA_TEMPERATURE`**
- **Per-route model**
  - **`OLLAMA_MODEL_CLASSIFY`** (default: `gemma3:4b`)
  - **`OLLAMA_MODEL_SENTIMENT`** (default: `ministral-3:3b`)
  - **`OLLAMA_MODEL_SUMMARIZE`** (default: `ministral-3:8b`)
  - **`OLLAMA_MODEL_INTENT`** (default: `gemma3:12b`)
- **Server**
  - **`SERVER_PORT`** (backend)

## UI (Frontend) — `llm-frontend-python`

The UI runs at: `http://localhost:5000`

The frontend proxies the backend via env vars:

- **`BACKEND_URL`** (default: `http://localhost:8080`)
- **`FLASK_PORT`** (default: `5000`)
- **`FLASK_DEBUG`** (`true/false`)

## Run locally (no Docker)

### 1) Backend

```bash
cd llm-multiroute
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# export env vars (or create a `.env` and export before running)
export OLLAMA_API_KEY="..."
export OLLAMA_BASE_URL="https://ollama.com"

python -m uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

Quick test:

```bash
curl -s http://localhost:8080/api/ai/routes
```

### 2) Frontend

```bash
cd llm-frontend-python
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export BACKEND_URL="http://localhost:8080"
python app.py
```

## Run with Docker Compose (recommended)

This repo includes `docker-compose.yml` at the root:

```bash
# (optional) set secrets via env vars or create a `.env` file at repo root
export OLLAMA_API_KEY="..."
export OLLAMA_BASE_URL="https://ollama.com"

docker compose up --build
```

- Backend: `http://localhost:8080`
- Frontend: `http://localhost:5000`

Stop:

```bash
docker compose down
```

## Tests & Evaluations

### Unit tests (backend)

```bash
cd llm-multiroute
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -v --tb=short
```

### PromptFoo (integration eval)

Requirement: the backend is running at `http://localhost:8080`.

```bash
cd promptfoo-tests
npm install
npm run eval
```

Or run each suite:

```bash
npm run eval:classify
npm run eval:sentiment
npm run eval:summarize
npm run eval:intent
```

View reports:

```bash
npm run view
```

### DeepEval (LLM evaluation)

Requirements:

- the backend is running at `http://localhost:8080`
- **`OPENAI_API_KEY`** is set (DeepEval uses a judge LLM)

```bash
cd deepeval-tests
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export OPENAI_API_KEY="..."
deepeval test run test_classify.py -v
```

Run all 4 suites:

```bash
deepeval test run test_classify.py -v
deepeval test run test_sentiment.py -v
deepeval test run test_summarize.py -v
deepeval test run test_intent.py -v
```

## CI (GitHub Actions)

Workflows in `.github/workflows/`:

- **`llm-multiroute-ci.yml`**: ruff → pytest → docker build → trivy scan → push (push only on non-PR events)
- **`llm-frontend-python-ci.yml`**: ruff → docker build → trivy scan → push (push only on non-PR events)
- **`promptfoo-tests-ci.yml`**: `docker compose up llm-multiroute` → run 4 PromptFoo configs → `docker compose down`
- **`deepeval-tests-ci.yml`**: `docker compose up llm-multiroute` → run 4 DeepEval suites → `docker compose down`

### Secrets/Variables to configure on GitHub

Repo → **Settings → Secrets and variables → Actions**

- **Secrets**
  - **`OLLAMA_API_KEY`** (PromptFoo + DeepEval)
  - **`OLLAMA_BASE_URL`** (PromptFoo + DeepEval)
  - **`OPENAI_API_KEY`** (DeepEval)
  - **`DOCKERHUB_TOKEN`** (if workflows push to Docker Hub)
- **Variables**
  - **`DOCKERHUB_USERNAME`** (if workflows push to Docker Hub)

## Troubleshooting

- **`docker compose up` fails due to missing `OLLAMA_API_KEY`**: export env vars or create a `.env` file at the repo root.
- **Timeouts when calling the LLM**: the backend uses a long timeout (120s), but models/endpoints can still be slow; try shorter inputs or change model/temperature.
- **Flaky eval failures**: LLM output is stochastic; try lowering `OLLAMA_TEMPERATURE` (e.g. `0.2`) for more stability.

