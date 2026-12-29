# 04 — Technology Stack

## 1. Overview

The Enterprise Project Management AI Assistant uses a combination of low-code workflow automation, generative AI, enterprise applications, vector search and containerised deployment.

The technology choices support the project's main learning objectives: understanding AI architecture, agentic workflows, RAG and enterprise application integration.

## 2. Technology Summary

| Technology | Category | Role |
|---|---|---|
| n8n | Workflow automation | Orchestration and integrations |
| Google Gemini | Generative AI | Language model and embeddings |
| ClickUp | Project management | Task execution data |
| Supabase | Database and vector store | Project knowledge retrieval |
| Google Drive | Document storage | Source project documentation |
| Telegram | Communication | Conversational user interface |
| Docker | Containerisation | Application deployment |
| Caddy | Web infrastructure | Reverse proxy and HTTPS |

## 3. Core Technologies

### 3.1 n8n

**Category:** Workflow automation and orchestration

n8n connects the different services and manages the execution of the assistant's workflows.

Implementation uses:
- Telegram Trigger.
- AI Agent.
- Gemini Chat Model.
- Conversation Memory.
- ClickUp tools.
- Supabase vector store.
- Code node for Telegram message splitting.
- Telegram response and error handling.

**Learning areas:**
- Workflow design.
- Node configuration.
- API integration.
- AI tool connections.
- Error handling.
- Workflow execution and debugging.

### 3.2 Google Gemini

**Category:** Generative AI

Google Gemini powers the AI agent.

The implementation uses:
- Gemini Chat Model: `models/gemini-3.5-flash-lite`
- Gemini Embedding Model: `gemini-embedding-001`

The language model processes user requests, interprets project information and generates responses.

The embedding model converts document content and user queries into vector representations for semantic retrieval.

**Learning areas:**
- Large language models.
- Prompt engineering.
- AI agent configuration.
- Tool calling.
- Embeddings.
- Semantic search.

### 3.3 ClickUp

**Category:** Project management platform

ClickUp provides the execution data source for the assistant.

Integrated capabilities:
- Task retrieval.
- Task creation.
- Task updates.
- Status and priority retrieval.
- Date retrieval.
- Available dependency information.

**Learning areas:**
- Enterprise application integration.
- API-based operations.
- Data mapping.
- Controlled automation.
- Data verification.

### 3.4 Supabase

**Category:** Database and vector search

Supabase stores project knowledge in a structure that supports semantic retrieval.

The implementation uses:
- `documents` table for document registration.
- `document_chunks` table for document content chunks and embeddings.
- PostgreSQL with vector search capabilities.
- Supabase vector store integration in n8n.

**Learning areas:**
- Relational data storage.
- Vector databases.
- Embedding storage.
- Similarity-based retrieval.
- RAG architecture.

### 3.5 Google Drive

**Category:** Document management

Google Drive acts as the source for project documentation.

The ingestion workflow discovers and processes Markdown documents before preparing their content for knowledge retrieval.

**Learning areas:**
- Document ingestion.
- File processing.
- Knowledge management.
- Integration with external storage.

### 3.6 Telegram

**Category:** Messaging platform

Telegram provides the user-facing interface.

The Telegram bot enables users to interact with the AI assistant without accessing the n8n environment directly.

**Learning areas:**
- Bot integration.
- Webhooks and message handling.
- Conversational interfaces.
- Response formatting.

## 4. Infrastructure Technologies

### 4.1 Docker

Docker runs the application in containers.

It provides a consistent deployment environment for n8n and its supporting services.

### 4.2 Caddy

Caddy acts as the reverse proxy for the n8n application.

It provides HTTPS access and forwards incoming requests to the n8n service.

## 5. Integration Architecture

The technologies interact as follows:

| Integration | Purpose |
|---|---|
| Telegram → n8n | Receive user messages |
| n8n → Gemini | AI processing |
| Gemini Agent → ClickUp | Retrieve and modify approved task data |
| Gemini Agent → Supabase | Retrieve project knowledge |
| Google Drive → Ingestion workflow | Supply source documents |
| Ingestion workflow → Supabase | Store document chunks and embeddings |
| n8n → Telegram | Return assistant responses |

## 6. Technology Selection Rationale

The stack was selected to explore practical enterprise AI implementation without requiring development of every component from scratch.

Key considerations:

- Low-code workflow orchestration.
- Availability of existing enterprise applications.
- Integration capabilities.
- Support for AI agents and tool calling.
- Support for vector-based knowledge retrieval.
- Manageable deployment requirements.
- Opportunities for practical experimentation.

## 7. Technical Limitations

- AI-generated responses require validation.
- Vector retrieval depends on document quality and embedding relevance.
- ClickUp field mappings require careful validation.
- The supplied ingestion workflow is not fully ready for independent execution.
- The implementation has not undergone formal enterprise security or performance testing.

## 8. Conclusion

The technology stack demonstrates how generative AI, workflow automation, project management applications and vector databases can be integrated into a practical business solution.

The implementation provides hands-on exposure to the technologies and architectural patterns used in enterprise AI transformation.
