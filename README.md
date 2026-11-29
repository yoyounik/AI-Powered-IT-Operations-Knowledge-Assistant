# AI-Powered IT Operations Knowledge Assistant

An enterprise-oriented Generative AI application designed to help IT support engineers troubleshoot technical issues, retrieve relevant information from internal documentation, and automate support-related workflows using Retrieval-Augmented Generation (RAG).

## Overview

IT support teams frequently deal with large volumes of technical documentation, incident reports, troubleshooting guides, and operational knowledge.

Finding the right information manually can be time-consuming.

The AI-Powered IT Operations Knowledge Assistant aims to simplify this process by leveraging Large Language Models (LLMs), semantic search, and Retrieval-Augmented Generation (RAG) to provide contextual answers based on an organization's technical knowledge base.

## Key Features

- **Document Ingestion:** Upload and process PDF, TXT, and Markdown documents.
- **Intelligent Document Processing:** Extract text, split documents into chunks, and generate vector embeddings.
- **Retrieval-Augmented Generation (RAG):** Retrieve relevant document context before generating AI responses.
- **AI-Powered Question Answering:** Ask technical questions in natural language and receive contextual answers.
- **Semantic Search:** Identify relevant documentation based on meaning rather than exact keyword matching.
- **Source Attribution:** Display relevant document references used to generate responses.
- **IT Incident Classification:** Categorize support incidents based on their descriptions and severity.
- **Conversational AI:** Maintain contextual conversations for follow-up troubleshooting queries.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Java 21, Spring Boot |
| AI Integration | Spring AI |
| LLM | OpenAI / Ollama |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Embeddings | Spring AI Embedding API |
| Vector Database | PostgreSQL + PGVector |
| Database | PostgreSQL |
| API Development | REST APIs |
| Build Tool | Maven |
| Containerization | Docker |
| Testing | JUnit 5, Mockito |
| Version Control | Git, GitHub |

## High-Level Architecture

1. **Client Layer:** Users interact with the application through REST APIs.
2. **Document Processing Layer:** Uploaded documents are parsed, cleaned, and divided into smaller chunks.
3. **Embedding Layer:** Text chunks are converted into vector embeddings.
4. **Vector Storage Layer:** Embeddings and associated document metadata are stored in PGVector.
5. **Retrieval Layer:** Relevant document chunks are retrieved using semantic similarity search.
6. **AI Generation Layer:** Spring AI ChatClient sends the retrieved context and user query to the LLM.
7. **Response Layer:** Context-aware answers are returned with supporting document references.

## Example Use Case

**User Query:**

"Why is the scheduled file generation process failing?"

**Expected AI Workflow:**

- Understand the user's question.
- Search relevant troubleshooting documents.
- Retrieve matching operational procedures.
- Generate a contextual explanation using the LLM.
- Provide possible causes and recommended troubleshooting steps.
- Reference the relevant source documentation.

## Project Structure

```text
src/main/java/com/aiops/
├── controller/
│   ├── AssistantController.java
│   └── DocumentController.java
├── service/
│   ├── AssistantService.java
│   └── KnowledgeBaseService.java
├── config/
│   └── AiConfiguration.java
├── dto/
├── entity/
├── repository/
├── exception/
└── AiOpsApplication.java
```

## Future Enhancements

- Automated root cause analysis of application logs.
- AI-powered incident prioritization.
- Integration with monitoring and alerting platforms.
- Tool Calling for executing approved operational actions.
- Integration with CI/CD pipelines.
- Authentication and role-based access control.
- Docker-based deployment and Kubernetes orchestration.

## Learning Objectives

- Enterprise GenAI application development using Spring AI.
- Understanding RAG pipelines and vector databases.
- Integrating LLMs into Java backend applications.
- Designing scalable REST APIs.
- Building AI-assisted IT operations workflows.

---

**Note:** This repository currently represents a project in development. Features listed above describe the intended design and roadmap; implementation status should be updated as each feature is completed.
