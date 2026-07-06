# Contract LLM

A local RAG chat built with **Spring AI** and **Ollama**. The app answers questions using an indexed knowledge base, stores conversation history in PostgreSQL, and serves responses through a web UI or SSE streaming.

## Features

- **RAG** — retrieves relevant chunks from a vector store (pgvector) and injects them into the prompt
- **Query expansion** — enriches the user query before retrieval (`ExpansionQueryAdvisor`)
- **BM25 rerank** — re-ranks retrieved chunks after vector search
- **Chat memory** — keeps the latest messages in PostgreSQL (`PostgresChatMemory`)
- **Automatic document indexing** — `.txt` files from `src/main/resources/knowledgebase/` are indexed on startup
- **Web chat** — Thymeleaf UI with multiple chat sessions
- **Streaming** — token-by-token responses via Server-Sent Events

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | Java 21, Spring Boot 3.4, Spring AI 1.0 |
| LLM | Ollama — `gemma3:4b-it-q4_K_M` |
| Embeddings | Ollama — `mxbai-embed-large` |
| Database | PostgreSQL + pgvector |
| UI | Thymeleaf, CSS, JavaScript |
| Infrastructure | Docker Compose |

## Architecture

```mermaid
flowchart LR
    User([User]) --> UI[Web UI / SSE]
    UI --> ChatService
    ChatService --> ChatClient

    subgraph advisors [Advisor Chain]
        direction TB
        A1[ExpansionQueryAdvisor]
        A2[MessageChatMemoryAdvisor]
        A3[RagAdvisor + BM25]
        A1 --> A2 --> A3
    end

    ChatClient --> advisors
    A3 --> VectorStore[(pgvector)]
    A2 --> Postgres[(PostgreSQL)]
    advisors --> Ollama[Ollama LLM]

    Startup[Application startup] --> DocLoader[DocumentLoaderService]
    DocLoader --> KnowledgeBase[knowledgebase/*.txt]
    DocLoader --> VectorStore
```

### Request Processing Pipeline

1. **ExpansionQueryAdvisor** — the LLM expands the search query with key terms
2. **MessageChatMemoryAdvisor** — adds the current chat history to context (up to 8 messages)
3. **RagAdvisor** — vector search → BM25 rerank → inject `CONTEXT` into the prompt
4. **Ollama** — generates a response using the system prompt and retrieved context

## Project Structure

```
.
├── docker-compose.yml          # Postgres, pgAdmin, Ollama
├── postgres/scripts/           # SQL schema initialization
├── servers.json                # pgAdmin configuration
├── pom.xml
└── src/
    ├── main/java/org/contract/llm/
    │   ├── advisors/
    │   │   ├── expension/      # Query expansion
    │   │   └── rag/            # RAG + BM25 rerank
    │   ├── controller/         # Web and SSE endpoints
    │   ├── model/              # Chat, ChatEntry, LoadedDocument
    │   ├── repo/               # Spring Data JPA
    │   └── services/           # ChatService, DocumentLoaderService
    └── main/resources/
        ├── application.properties
        ├── knowledgebase/      # RAG documents (*.txt)
        ├── templates/          # chat.html
        └── static/             # CSS, JS, images
```

## Quick Start

### Prerequisites

- Java 21
- Maven 3.9+
- Docker and Docker Compose

### 1. Start infrastructure

```bash
docker compose up -d
```

On first run, Ollama automatically pulls the models:
- `gemma3:4b-it-q4_K_M` — chat
- `mxbai-embed-large` — embeddings

> The first startup may take several minutes while models are downloaded (~3–4 GB).

### 2. Run the application

```bash
mvn spring-boot:run
```

### 3. Open the chat

| Service | URL |
|---------|-----|
| Application | http://localhost:8080 |
| pgAdmin | http://localhost:5050 (`pgadmin4@pgadmin.org` / `admin`) |
| Ollama API | http://localhost:11431 |

## Configuration

Main settings are in `src/main/resources/application.properties`:

```properties
spring.ai.ollama.base-url=http://localhost:11431
spring.ai.ollama.chat.model=gemma3:4b-it-q4_K_M

spring.datasource.url=jdbc:postgresql://localhost:5432/ragdb
spring.datasource.username=postgres
spring.datasource.password=postgres
```

### Adding documents to the knowledge base

Place `.txt` files in `src/main/resources/knowledgebase/`. On the next application startup, `DocumentLoaderService` will automatically:

1. Check content hashes (skip already indexed files)
2. Split text into chunks (`TokenTextSplitter`)
3. Store embeddings in the `vector_store` table

## API

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Chat list |
| `GET` | `/chat/{chatId}` | Chat page |
| `POST` | `/chat/new` | Create a chat (`title`) |
| `POST` | `/chat/{chatId}/entry` | Send a message (`prompt`) |
| `POST` | `/chat/{chatId}/delete` | Delete a chat |
| `GET` | `/chat-stream/{chatId}?userPrompt=...` | SSE response streaming |

## Development

```bash
# Build and run tests
mvn test

# Build JAR
mvn package -DskipTests
```

### Not committed to git

Runtime data is excluded via `.gitignore`:

- `ollama/` — downloaded models (created by Docker Compose)
- `postgres/data/` — PostgreSQL data
- `target/` — Maven build artifacts

## License

Educational / pet project.
