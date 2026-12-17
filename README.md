# Agentic Support System

An agentic customer-support application built with FastAPI, LangGraph, LangChain,
Google Gemini, and an in-memory retrieval index. The web UI, REST API, and
health endpoint are served from one FastAPI process.

## Features

- **LangGraph workflow**: classifier -> retriever -> responder
- **Rule-based classification**: billing, technical, or general
- **RAG retrieval**: Google embeddings with an in-memory vector store
- **Gemini responses**: configurable through `GOOGLE_API_KEY`
- **Web chat UI**: static interface served at `/`
- **REST API**: chat, legacy query, and health endpoints
- **Docker deployment**: Docker and Docker Compose support
- **Evaluation utilities**: similarity metrics and an evaluation dataset
- **Monitoring helpers**: JSON-backed analytics and event logging

## Technology and Version Information

The application is pinned for the dependencies in `requirements.txt`:

| Component | Version |
| --- | --- |
| Python (Docker) | 3.11 |
| FastAPI | 0.111.0 |
| Uvicorn | 0.30.6 |
| Starlette | 0.37.2 |
| LangChain | 0.3.0 |
| LangChain Community | 0.3.0 |
| LangChain Google GenAI | 2.0.4 |
| LangGraph | 0.2.60 |
| Google Generative AI | 0.8.3 |
| Pydantic | 2.8.2 |
| Docker Compose format | optional legacy `version` removed; use current Compose |

The actual embedding model is `text-embedding-004`. The response model is
`gemini-1.5-flash`, as configured in `services/responder/agent.py`.

## Project Structure

```
agentic-support-system/
├── api/main.py                 # FastAPI application and routes
├── data/docs/faq.txt           # FAQ source used for RAG
├── evaluation/
│   ├── dataset.json            # Evaluation prompts and expected answers
│   ├── evaluator.py            # Dataset runner
│   └── metrics.py              # Response similarity metrics
├── monitoring/
│   ├── analytics.py            # JSON analytics summary
│   ├── logger.py               # JSON event logger
│   └── storage.json            # Stored monitoring entries
├── orchestrator/graph.py        # LangGraph workflow
├── services/
│   ├── classifier/agent.py     # Rule-based intent classification
│   ├── retriever/rag.py        # Embeddings and in-memory vector search
│   └── responder/agent.py      # Gemini response generation
├── shared/
│   ├── logger.py               # Shared logger
│   └── memory.py               # In-process session memory
├── static/index.html           # Chat web UI
├── Dockerfile
├── docker-compose.yml
├── render.yaml
├── requirements.txt
├── .env.example
├── train.py                    # Placeholder training script
└── template.py
```

## Local Setup

### Prerequisites

- Python 3.11
- A Google AI API key with access to Gemini and embeddings
- Docker and Docker Compose for containerized setup

### Configure Environment

Copy the example environment file and add your key:

```bash
copy .env.example .env
```

PowerShell or Command Prompt uses `copy .env.example .env`. On macOS or Linux:

```bash
cp .env.example .env
```

Set `GOOGLE_API_KEY` in `.env`. Never commit `.env` or the real API key.

### Create a Python Environment

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On macOS or Linux, activate with `source .venv/bin/activate`.

### Start the Application

```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

- Web UI: `http://localhost:8000/`
- API docs: `http://localhost:8000/docs`
- Health: `http://localhost:8000/health`

## Docker

```bash
docker compose up --build
```

Stop the containers with `docker compose down`.

Docker Compose reads `GOOGLE_API_KEY` from the shell or `.env`. The container
exposes port `8000`.

## API

### Chat

`POST /chat`

```bash
curl -X POST http://localhost:8000/chat ^
  -H "Content-Type: application/json" ^
  -d "{\"message\":\"How do I cancel an order?\"}"
```

Example response:

```json
{
  "response": "The generated support answer.",
  "intent": "billing"
}
```

### Legacy Query

`POST /query?q=How+do+I+cancel+an+order%3F`

### Health

`GET /health`

```json
{
  "status": "ok"
}
```

## Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `GOOGLE_API_KEY` | Yes, for retrieval and response generation | Authenticates Google embeddings and Gemini |
| `PORT` | No | Container/server port override; defaults to `8000` |

## Monitoring

- `monitoring/analytics.py` summarizes `monitoring/storage.json`
- `monitoring/logger.py` appends timestamped JSON events
- `evaluation/evaluator.py` runs the FAQ evaluation dataset

The API currently does not automatically log every chat request. `train.py`
is a placeholder and does not implement model training.

## Evaluation

```bash
python evaluation/evaluator.py
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
# Contact