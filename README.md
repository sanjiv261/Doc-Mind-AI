# DocMind: RAG-Based Document Q&A

DocMind lets you upload your own documents (PDF, DOCX, TXT, MD, CSV) and chat with them. It uses **Retrieval-Augmented Generation (RAG)**: the document is split into chunks, converted to embeddings and stored in a vector database. When you ask a question, the most relevant chunks are retrieved and given to the LLM, so answers are grounded in *your* documents instead of the model's general knowledge.

---

## Features

- JWT-based authentication (register / login) with user roles (`USER`, `ADMIN`)
- Upload documents: **PDF, DOCX, TXT, MD, CSV** (up to 25 MB)
- Automatic text extraction, chunking and embedding into **PostgreSQL + pgvector**
- Document status tracking: `UPLOADING` -> `PROCESSING` -> `INDEXED` / `FAILED`
- Chat with your documents, with **streaming responses**
- Persistent **conversation history and chat memory** (stored in PostgreSQL)
- Per-user data isolation (each user sees only their own documents and chats)
- Interactive API docs with **Swagger UI**
- Dockerized database for one-command setup

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Java 21, Spring Boot 4.1, Spring Web MVC, Spring Data JPA, Spring Security |
| AI | Spring AI 2.0 (ChatClient, VectorStore, advisors), Google Gemini (chat + embeddings) |
| Vector DB | PostgreSQL 16 + pgvector (HNSW index, cosine distance, 1536 dimensions) |
| Document parsing | Apache Tika, Spring AI PDF reader |
| Auth | JWT (jjwt), BCrypt |
| API docs | springdoc-openapi (Swagger UI) |
| Frontend | Vite-based web app (`frontend/docmind-frontend`) |
| DevOps | Docker Compose, Maven Wrapper |

---

## How It Works (RAG Pipeline)

```
            INGESTION                                   QUERY
  ┌──────────────────────────┐          ┌──────────────────────────────────┐
  │ Upload file              │          │ User question                    │
  │        │                 │          │        │                         │
  │ Extract text (Tika/PDF)  │          │ Embed the question               │
  │        │                 │          │        │                         │
  │ Split into chunks (~700) │          │ Similarity search in pgvector    │
  │        │                 │          │ (top-k = 5)                      │
  │ Generate embeddings      │          │        │                         │
  │        │                 │          │ Retrieved chunks + chat history  │
  │ Store in pgvector        │          │        │                         │
  └──────────────────────────┘          │ LLM generates grounded answer    │
                                        │        │                         │
                                        │ Stream response to the UI        │
                                        └──────────────────────────────────┘
```

1. **Ingestion:** the file is parsed, split into chunks, embedded, and saved in the `vector_store` table. Metadata (filename, size, pages, chunks, status) is kept in `document_metadata`.
2. **Retrieval:** the question is embedded and the top-k most similar chunks are fetched using cosine similarity.
3. **Generation:** the chunks and the conversation history are sent to the LLM, which answers using that context.

---

## Project Structure

```
docmind-rag-based-project/
├── src/main/java/com/substring/docmind/
│   ├── config/        # Security, JWT filter, AI / CORS configuration
│   ├── controller/    # REST controllers (auth, documents, chat)
│   ├── service/       # Ingestion, RAG, chat memory, user services
│   ├── entity/        # JPA entities (User, Conversation, ChatMessage, DocumentMetadata)
│   ├── repository/    # Spring Data repositories
│   └── exception/     # Global exception handling
├── src/main/resources/
│   ├── application.yaml        # Profile, app name, port
│   └── application-dev.yml     # DB, AI, RAG, JWT configuration
├── frontend/docmind-frontend/  # Web UI
├── docker-compose.yml          # PostgreSQL + pgvector
├── init.sql                    # DB initialization (pgvector extension)
└── pom.xml
```

---

## Getting Started

### Prerequisites

- Java 21 (JDK 21)
- Docker Desktop
- Node.js (LTS) and npm
- A Google Gemini API key (free tier works): https://aistudio.google.com/apikey

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Start PostgreSQL (pgvector)

```bash
docker compose up -d
docker ps        # doc-mind-postgres should be "Up (healthy)"
```

The database runs on **localhost:5434** (`docmind` / `postgres` / `postgres`).

### 3. Set environment variables and run the backend

**Windows (cmd):**
```bat
set GEMINI_API_KEY=your_api_key_here
mvnw.cmd spring-boot:run
```

**Linux / macOS:**
```bash
export GEMINI_API_KEY=your_api_key_here
./mvnw spring-boot:run
```

The backend starts on **http://localhost:8081**.

### 4. Run the frontend

```bash
cd frontend/docmind-frontend
npm install
npm run dev
```

Open the URL shown in the terminal (usually **http://localhost:5173**).

### 5. API documentation

Swagger UI: **http://localhost:8081/swagger-ui.html**

---

## Configuration

All settings live in `src/main/resources/application-dev.yml` and can be overridden with environment variables.

| Variable | Purpose | Default |
|---|---|---|
| `GEMINI_API_KEY` | API key for the AI provider | `demo-key` (will not work) |
| `GEMINI_CHAT_MODEL` | Chat model name | see `application-dev.yml` |
| `GEMINI_EMBEDDING_MODEL` | Embedding model name | `gemini-embedding-001` |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | Database connection | `localhost`, `5434`, `docmind` |
| `DB_USER`, `DB_PASSWORD` | Database credentials | `postgres` / `postgres` |
| `JWT_SECRET` | Secret used to sign JWTs | **change this for any real deployment** |

RAG tuning (`app.rag.*`): `chunk-size` (700), `top-k` (5), `similarity-threshold` (0.0).

> **Note:** the embedding dimension (`1536`) must match the pgvector table. If you change the embedding model or dimension, drop the table so it is recreated:
> `docker exec -it doc-mind-postgres psql -U postgres -d docmind -c "DROP TABLE IF EXISTS vector_store;"`

---

## Key Design Decisions

- **pgvector instead of a separate vector DB:** one PostgreSQL instance stores users, chats, metadata *and* embeddings, which keeps the setup simple and transactional.
- **HNSW index with cosine distance:** fast approximate nearest-neighbour search that works well for text embeddings.
- **Chunking (~700) with top-k retrieval:** balances context quality against token cost.
- **Stateless JWT auth:** no server-side sessions, so the API scales horizontally.
- **Provider-agnostic AI layer (Spring AI):** the chat and embedding models can be swapped by configuration.
- **Status tracking for ingestion:** the UI can show whether a document is processing, indexed or failed.

---

## Possible Improvements

- Hybrid search (keyword + vector) and re-ranking
- Show source citations (file and page) with every answer
- Async/background ingestion for large files
- Refresh tokens and rate limiting
- Automated tests and CI pipeline (GitHub Actions)
- Dockerize the backend and frontend as well

---

## Interview Talking Points

**What is RAG and why use it?**
RAG retrieves relevant document chunks at query time and passes them to the LLM as context. It reduces hallucination, lets the model answer from private data, and avoids retraining.

**What are embeddings?**
Vectors that represent the meaning of text. Similar meanings produce vectors that are close together, so semantic search becomes a nearest-neighbour search.

**Why chunk documents?**
Embedding models and LLM context windows have size limits, and smaller chunks give more precise retrieval.

**Cosine distance vs. Euclidean?**
Cosine compares direction (meaning) rather than magnitude, which suits text embeddings.

**How do you keep each user's data private?**
Documents and conversations are linked to a user ID and every query is filtered by the authenticated user.

**Challenges faced**
- Embedding dimension must match the vector table
- Provider response-format differences between SDKs
- Timezone mismatch between JVM and PostgreSQL
- Model deprecations (configurable model names make this a config change, not a code change)

---
