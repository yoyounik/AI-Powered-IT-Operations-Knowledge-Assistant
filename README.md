# AI-Powered IT Operations Knowledge Assistant

A Spring Boot + Spring AI application that ingests IT operations runbooks and troubleshooting documents, indexes their content in PostgreSQL/PGVector, and answers questions using Retrieval-Augmented Generation (RAG).

> **Project status:** Backend MVP starter. It contains document ingestion, chunking, vector indexing, semantic retrieval, and LLM-backed Q&A. Authentication, multi-tenant access control, frontend UI, persistent chat history, and production hardening are not included yet.

## Features in this starter

- Upload PDF, TXT, and Markdown (`.md`) runbooks through a REST API.
- Extract PDF text page-by-page and split source documents into smaller chunks.
- Generate embeddings through Spring AI's OpenAI integration.
- Store document vectors and metadata in PostgreSQL with the PGVector extension.
- Retrieve the five most relevant chunks for a question using similarity search.
- Generate an answer grounded in retrieved context and return source filenames/excerpts.
- Validate uploaded file types and enforce a 10 MB upload limit.
- Include Docker Compose for the database, a Dockerfile, unit tests, a Postman collection, and GitHub Actions CI.

## Technology stack

| Area | Technology |
|---|---|
| Language | Java 21 |
| Backend | Spring Boot 4.2.0, Spring MVC |
| AI integration | Spring AI 2.1.0, ChatClient |
| RAG | Embeddings, TokenTextSplitter, vector similarity search |
| Vector database | PostgreSQL + PGVector |
| Model provider | OpenAI-compatible Spring AI starter |
| Document parsing | Spring AI PDF Document Reader |
| Build | Maven |
| Containerization | Docker, Docker Compose |
| CI | GitHub Actions |

## Architecture

```mermaid
flowchart TD
    U[User / API Client] --> API[Spring Boot REST API]
    API --> ING[Document Ingestion Service]
    ING --> PARSE[PDF / TXT / Markdown Parser]
    PARSE --> SPLIT[Token Text Splitter]
    SPLIT --> EMB[Spring AI Embedding Model]
    EMB --> DB[(PostgreSQL + PGVector)]
    U --> ASK[Ask Endpoint]
    ASK --> RET[Similarity Search]
    RET --> DB
    RET --> CTX[Retrieved Context]
    CTX --> LLM[Spring AI ChatClient / LLM]
    LLM --> RESP[Answer + Source References]
```

## Prerequisites

- JDK 21
- Maven 3.9+
- Docker Desktop or Docker Engine with Docker Compose
- An OpenAI API key with access to a chat model and `text-embedding-3-small`

## Run locally

1. Clone the repository and enter the project directory.

   ```bash
   git clone <your-github-repository-url>
   cd ai-ops-knowledge-assistant
   ```

2. Start PostgreSQL with PGVector.

   ```bash
   docker compose up -d postgres
   ```

3. Set your API key as an environment variable. Do not commit the key to Git.

   **PowerShell:**

   ```powershell
   $env:OPENAI_API_KEY="your-api-key"
   ```

   **macOS / Linux:**

   ```bash
   export OPENAI_API_KEY="your-api-key"
   ```

4. Build and run the service.

   ```bash
   mvn clean verify
   mvn spring-boot:run
   ```

The API starts at `http://localhost:8080`.

## API endpoints

### 1. Upload a knowledge document

`POST /api/v1/documents`

Content type: `multipart/form-data`

Form field: `file` (PDF, TXT, or MD; maximum 10 MB)

Example:

```bash
curl -X POST http://localhost:8080/api/v1/documents \
  -F "file=@docs/sample-knowledge/sms-file-generation-runbook.md"
```

### 2. Ask a question

`POST /api/v1/assistant/ask`

Content type: `application/json`

```bash
curl -X POST http://localhost:8080/api/v1/assistant/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"What should I check if the SMS output file was not generated?"}'
```

The response contains an AI-generated answer, the number of retrieved chunks, and the source filenames/excerpts. The actual response depends on indexed documents and the configured model.

## Configuration

The defaults are in `src/main/resources/application.yml`. You can override them with environment variables:

| Variable | Purpose | Default |
|---|---|---|
| `OPENAI_API_KEY` | Provider API key | Empty (required for AI calls) |
| `OPENAI_CHAT_MODEL` | Chat model | `gpt-4.1-mini` |
| `OPENAI_EMBEDDING_MODEL` | Embedding model | `text-embedding-3-small` |
| `SPRING_DATASOURCE_URL` | JDBC URL | `jdbc:postgresql://localhost:5432/aiops` |
| `SPRING_DATASOURCE_USERNAME` | Database user | `aiops` |
| `SPRING_DATASOURCE_PASSWORD` | Database password | `aiops` |

Copy `.env.example` to `.env` for a local reference. The application launched with Maven reads environment variables from your shell; Docker Compose reads `.env` automatically for Compose variable substitution.

## Suggested next milestones

1. Add ticket classification with Spring AI structured output (category, severity, probable cause, and recommended next action).
2. Add conversation/session memory with user-scoped history.
3. Add source deletion and re-indexing so updated runbooks do not leave stale chunks behind.
4. Add Spring Security, authentication, authorization, and tenant-aware metadata filters before exposing the service to multiple users.
5. Add integration tests with Testcontainers for PostgreSQL/PGVector and mock AI responses for deterministic tests.
6. Add a React dashboard for document management, chat, source previews, and ticket triage.
7. Add observability, rate limiting, prompt-injection defenses, audit logging, and secrets management before production use.

## Repository structure

```text
src/main/java/com/example/aiops
├── AiOpsKnowledgeAssistantApplication.java
├── controller
│   ├── AssistantController.java
│   └── DocumentController.java
├── dto
│   ├── ApiError.java
│   ├── AskRequest.java
│   ├── AskResponse.java
│   ├── DocumentUploadResponse.java
│   └── SourceReference.java
├── exception
│   └── GlobalExceptionHandler.java
├── service
│   ├── AssistantService.java
│   └── KnowledgeBaseService.java
└── validation
    └── UploadFileValidator.java
```

## Important notes

- Use only synthetic, public, or otherwise authorized documents. Never upload employer/client runbooks, customer data, credentials, or production logs to a personal AI project.
- This starter does not include authentication or tenant isolation. Do not expose it publicly with real operational data.
- LLM output can be incorrect. Treat generated troubleshooting guidance as a suggestion and validate operational actions against approved procedures.
- The project uses Spring AI 2.1.x with Spring Boot 4.2.x. Refer to the official Spring AI documentation when upgrading dependencies.
