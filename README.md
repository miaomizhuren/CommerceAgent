
# CommerceAgent

## Project Overview

CommerceAgent is an AI-powered customer service agent designed for e-commerce scenarios. It provides product and policy Q&A, order and shipment tracking, after-sales support, and a human-in-the-loop review workflow.

The project uses LangGraph to orchestrate conversational workflows, integrating business tools, MCP services, and a RAG-based knowledge base. The frontend is built with vanilla HTML, CSS, and JavaScript.

## Key Features

- **Multi-turn Conversations**: Streaming responses, session switching, conversation summarization, intent recognition, and contextual reference resolution.
- **Business Tool Calling**: Order, product, and shipment queries. Support tickets are previewed and require user confirmation before submission. Refund requests are evaluated based on order details and refund policies.
- **Knowledge Base Q&A**: Hybrid retrieval, reranking, evidence confidence assessment, source citations, and abstention when sufficient evidence is unavailable.
- **Admin Dashboard**: Knowledge base management, RAG evaluation, low-confidence query review, and cost and quality monitoring.
- **Traceability**: Tool call logging, user feedback, evaluation records, and optional Langfuse integration.

Orders `1001` and `2002`, along with their shipment tracking records, are demonstration data. The "Transfer to Human Agent" feature is currently a frontend demonstration and is not connected to a live customer service system.

## Tech Stack

| Component | Technologies |
| --- | --- |
| API & Streaming | Python 3.12, FastAPI, SSE |
| Agent Orchestration | LangGraph, LangChain, OpenAI-compatible Model APIs |
| Retrieval & Knowledge Base | Milvus, Vector Search, BM25 Hybrid Retrieval, Reranking Models |
| Data Persistence | MySQL, SQLAlchemy, SQLite Checkpointing |
| Tool Integration | Built-in Tools, MCP Logistics and After-sales Services |
| Frontend & Deployment | Vanilla HTML/CSS/JavaScript, Docker Compose, `uv`, Make |
| Observability & Testing | Optional Langfuse Integration, pytest, Retrieval and LLM-as-a-Judge Evaluation Scripts |

## System Architecture

```mermaid
flowchart LR
    UI[Chat & Admin Interfaces] --> API[FastAPI / SSE]
    API --> GRAPH[LangGraph Customer Service Workflow]
    GRAPH --> TOOLS[Built-in Tools & MCP Services]
    GRAPH --> RAG[Knowledge Retrieval & Quality Checks]
    TOOLS --> MYSQL[(MySQL)]
    RAG --> MILVUS[(Milvus)]
    API --> MYSQL
    GRAPH -.Optional.-> LF[Langfuse]
```

`app/api/` provides API endpoints, while `app/graph/` manages agent state and conditional routing. `app/core/` contains model integration, memory, retrieval, and evaluation components. `app/tools/` and `mcp_servers/` handle business operations, while `app/kb/` manages knowledge ingestion and vector synchronization.

## Agent Workflow

1. Receive the user message and session ID, then load conversation history and summaries.
2. Resolve contextual references and identify the user's current intent.
3. Route the request to the appropriate workflow: knowledge Q&A, order and shipment queries, refunds and after-sales support, complaints, or fallback handling.
4. The knowledge-based workflow retrieves relevant documents and validates supporting evidence. Business workflows invoke tools as needed. Tool execution is subject to a step limit, and support ticket creation requires user confirmation.
5. Return streaming responses, source citations, and available actions, while recording conversation history and user feedback.

## RAG Pipeline

Documents in `data/kb/` are split into chunks based on headings and paragraphs, stored in MySQL, marked as pending vectorization, and subsequently synchronized to Milvus.

During retrieval, user queries are normalized and expanded with additional search terms. Vector search and BM25 are used for hybrid retrieval, followed by result fusion and reranking to identify relevant evidence.

The system evaluates retrieval confidence and evidence sufficiency before generating an answer. Verified conclusions must include references to their supporting evidence. When sufficient evidence is unavailable, the system explicitly communicates this limitation and adds the query to a review queue.

To update an existing knowledge base, run `make kb-repatch`, followed by `make kb-vectorize`. These commands perform incremental updates using existing chunk IDs. Avoid running `make kb-reset` for simple content updates, as it clears the existing knowledge base.

## Project Structure

```text
app/
  api/          HTTP and SSE endpoints
  core/         Prompts, retrieval, memory, evaluation, and observability
  db/           Database models and repositories
  graph/        Agent state, nodes, routing, and execution entry points
  kb/           Document chunking and MySQL/Milvus synchronization
  static/       Chat and admin interfaces
  tools/        Built-in tools and MCP clients
data/kb/        Knowledge base source documents
mcp_servers/    Logistics and after-sales MCP services
scripts/        Knowledge ingestion, evaluation, and maintenance scripts
sql/            Database initialization and migration scripts
tests/          Automated tests and evaluation datasets
```

## Deployment

### Prerequisites

- Python 3.12
- `uv`
- Docker Compose
- Available chat, embedding, and reranking model services

The current deployment uses Docker Compose to run MySQL, etcd, MinIO, and Milvus. The application and two MCP servers run on the host machine or within WSL.

### Quick Start

```bash
cd /path/to/CommerceAgent
cp .env.example .env

# Configure CHAT_*, EMBED_*, and RERANK_* environment variables locally
uv sync
docker compose up -d

make kb-build       # Initial knowledge base setup only
make kb-vectorize   # Initial setup or pending chunk synchronization
make dev
```

Open `http://localhost:8000` to access the application.

Existing databases and persistent volumes can be reused directly. Do not rerun seed scripts or database reset commands unnecessarily.

To stop the MCP services:

```bash
make mcp-down
```

To stop the infrastructure containers:

```bash
docker compose stop
```

For local verification procedures and dependency checks, see [DEPLOY.md](DEPLOY.md).

## Application Demo

| Endpoint | Description |
| --- | --- |
| `/` | Customer service chat, citations, feedback, and support ticket interactions |
| `/admin` | Admin dashboard overview |
| `/kb` | Knowledge base management and retrieval testing |
| `/rag-eval` | RAG evaluation results |
| `/review` | Pending query review and knowledge base enrichment |
| `/observability` | Quality trends and cost monitoring |

Example queries:

- "Where is my shipment for order 1001?"
- "What is your return and exchange policy?"
- "Help me submit an after-sales support ticket."

These queries demonstrate different agent workflows. Model responses and external service functionality depend on the local configuration and service availability.
