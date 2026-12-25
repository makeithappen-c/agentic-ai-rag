# Agentic AI RAG

An intelligent Retrieval-Augmented Generation (RAG) system designed to combine autonomous AI agents, semantic search, and multi-step reasoning to deliver accurate, context-aware, and source-grounded responses.

> Project status: In development. The following architecture and features describe the intended implementation.

## Overview

Unlike traditional RAG systems that follow a fixed retrieve-and-generate pipeline, Agentic AI RAG dynamically determines how to retrieve, evaluate, and synthesize information through agent-driven workflows.

## Key Features

- **Agentic Workflow** — Autonomous planning, decision-making, and tool execution.
- **Intelligent Retrieval** — Semantic search, keyword search, and hybrid retrieval.
- **Query Optimization** — Query decomposition, rewriting, and classification.
- **Adaptive RAG** — Dynamic retrieval strategies based on query complexity.
- **Self-Correction** — Document relevance grading, hallucination detection, and response validation.
- **Multi-Format Ingestion** — Support for PDF, DOCX, TXT, Markdown, and web content.
- **Conversational Memory** — Context-aware multi-turn conversations.
- **Source Attribution** — Traceable answers with document citations.
- **LLM Evaluation** — Retrieval quality, response accuracy, and latency monitoring.
- **Streaming Responses** — Real-time, token-level response generation.

## Architecture

```mermaid
flowchart TD
    A[User Query] --> B[Agent Orchestrator]
    B --> C[Query Analysis]
    C --> D{Retrieval Required?}
    D -->|Yes| E[Query Optimization]
    D -->|No| I[Response Generation]
    E --> F[Hybrid Retrieval]
    F --> G[Document Reranking]
    G --> H{Relevance Evaluation}
    H -->|Insufficient and retries remain| E
    H -->|Sufficient| I
    H -->|Retry limit reached| U[Insufficient Evidence Response]
    I --> J{Response Validation}
    J -->|Retry available| B
    J -->|Approved| K[Final Response]
    J -->|Retry limit reached| U

    L[Document Sources] --> M[Ingestion Pipeline]
    M --> N[Chunking and Embedding]
    N --> O[(Vector Database)]
    O --> F
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Agent Orchestration | LangGraph, LangChain |
| LLM | OpenAI, Anthropic |
| Embeddings | OpenAI, Sentence Transformers |
| Vector Database | Qdrant |
| Database | PostgreSQL |
| Cache | Redis |
| Evaluation | RAGAS, LangSmith |
| Infrastructure | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Testing | Pytest |

## Project Structure

```text
agentic-ai-rag/
├── frontend/
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   ├── api/
│   │   ├── core/
│   │   ├── ingestion/
│   │   ├── retrieval/
│   │   ├── embeddings/
│   │   ├── evaluation/
│   │   ├── memory/
│   │   ├── models/
│   │   ├── services/
│   │   └── main.py
│   └── tests/
├── infrastructure/
├── docs/
├── scripts/
├── .github/
│   └── workflows/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Getting Started

The following setup instructions apply once the application and Docker Compose configuration are implemented.

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker and Docker Compose
- LLM API key

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/agentic-ai-rag.git
cd agentic-ai-rag
```

Configure environment variables:

```bash
cp .env.example .env
```

Update the `.env` file with the required configuration:

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key

QDRANT_URL=http://qdrant:6333
DATABASE_URL=postgresql://user:password@postgres:5432/rag
REDIS_URL=redis://redis:6379
```

Do not commit API keys or the `.env` file.

### Running the Application

Start all services using Docker Compose:

```bash
docker compose up --build
```

Stop all services:

```bash
docker compose down
```

### Application Access

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| Swagger Documentation | http://localhost:8000/docs |
| Qdrant Dashboard | http://localhost:6333/dashboard |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/chat` | Execute agentic RAG queries |
| POST | `/api/v1/documents` | Upload and ingest documents |
| GET | `/api/v1/documents` | List indexed documents |
| DELETE | `/api/v1/documents/{id}` | Delete a document |
| GET | `/api/v1/conversations` | Retrieve conversation history |
| GET | `/health` | Service health check |

## Agentic RAG Workflow

1. Receive and analyze the user query.
2. Determine whether external knowledge retrieval is required.
3. Rewrite or decompose complex queries.
4. Retrieve relevant documents using hybrid search.
5. Rerank retrieved documents.
6. Evaluate document relevance and sufficiency.
7. Refine the retrieval strategy if necessary.
8. Generate a context-aware response.
9. Validate response accuracy and groundedness.
10. Return the final response with source citations when retrieval was used, or report insufficient evidence.

## Testing

Run backend tests after installing the project dependencies:

```bash
cd backend
pytest -v
```

Run tests with coverage:

```bash
pytest --cov=app --cov-report=term-missing
```

## Evaluation Metrics

| Metric | Description |
|---|---|
| Faithfulness | Measures whether answers are grounded in retrieved context |
| Answer Relevance | Evaluates response relevance to the user query |
| Context Precision | Measures the relevance of retrieved documents |
| Context Recall | Measures retrieval completeness |
| Retrieval Latency | Measures document retrieval response time |
| End-to-End Latency | Measures total response generation time |
| Inference Cost | Tracks token consumption and LLM usage costs |

## Roadmap

- [ ] Agentic RAG pipeline
- [ ] Hybrid search and document reranking
- [ ] Query decomposition and optimization
- [ ] Self-correcting retrieval workflows
- [ ] Multi-agent collaboration
- [ ] Graph-based RAG
- [ ] Multimodal document retrieval
- [ ] Conversational memory
- [ ] Human-in-the-loop workflows
- [ ] Role-based access control
- [ ] Advanced model routing
- [ ] LLM observability and evaluation
- [ ] Kubernetes deployment

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

```bash
git checkout -b feature/your-feature
git commit -m "Add new feature"
git push origin feature/your-feature
```

## License

Proposed license: MIT. Add a LICENSE file before publishing under this license.

