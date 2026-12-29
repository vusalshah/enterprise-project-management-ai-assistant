# 03 — Solution Architecture

## 1. Architecture Overview

The Enterprise Project Management AI Assistant uses a modular, integration-based architecture.

It combines a conversational interface, AI agent, workflow orchestration, project execution platform and project knowledge repository.

The architecture is designed to demonstrate how existing business applications can be connected through an AI-powered orchestration layer without developing a complete project management platform from scratch.

## 2. High-Level Architecture

```mermaid
flowchart TB
    U[Project Manager]
    TG[Telegram Bot]
    N8N[n8n Workflow Orchestration]
    AI[Google Gemini AI Agent]
    MEM[Conversation Memory]
    CU[ClickUp Task Management]
    SB[Supabase Vector Store]
    GD[Google Drive Project Documents]

    U <--> TG
    TG <--> N8N
    N8N <--> AI
    AI <--> MEM
    AI <--> CU
    AI <--> SB
    GD --> SB
```

## 3. Architecture Components

### 3.1 User Interface — Telegram

Telegram provides the conversational interface.

Responsibilities:
- Receive user messages.
- Forward requests to the n8n workflow.
- Display AI-generated responses.
- Support multi-step conversations.

### 3.2 Workflow Orchestration — n8n

n8n acts as the central integration and orchestration layer.

Responsibilities:
- Receive Telegram messages.
- Invoke the AI agent.
- Connect the AI agent to external tools.
- Manage conversation memory.
- Route responses and errors.
- Execute connected application operations.

### 3.3 AI Processing — Google Gemini

Google Gemini provides the language model used by the AI agent.

Responsibilities:
- Understand natural-language requests.
- Interpret user instructions.
- Select appropriate connected tools.
- Analyse retrieved project information.
- Generate structured responses.

The AI agent operates through tools connected within the n8n workflow.

### 3.4 Task Management — ClickUp

ClickUp provides the task execution data source.

Responsibilities:
- Store project tasks.
- Maintain task statuses and priorities.
- Store available task dates.
- Support task retrieval.
- Execute approved task creation and updates.

ClickUp remains authoritative for current task execution information.

### 3.5 Project Knowledge — Supabase

Supabase provides the project knowledge repository and vector search capability.

Responsibilities:
- Store document chunks.
- Store document embeddings.
- Support similarity-based document retrieval.
- Provide relevant project knowledge to the AI agent.

The knowledge retrieval component uses Google Gemini embeddings and a Supabase vector store.

### 3.6 Document Source — Google Drive

Google Drive provides the source documents used by the Knowledge Base ingestion workflow.

The ingestion workflow discovers documents, extracts their contents, divides text into chunks and prepares embeddings for storage and retrieval.

## 4. Main Agent Workflow

The Main Agent Workflow processes user requests.

Its principal components are:

1. Telegram Trigger.
2. Gemini Chat Model.
3. AI Agent.
4. Conversation Memory.
5. ClickUp retrieval tool.
6. ClickUp task creation tool.
7. ClickUp task update tool.
8. Supabase knowledge retrieval tool.
9. Gemini query embeddings.
10. Telegram response and error handling.

### Logical Processing Sequence

```mermaid
flowchart TD
    A[User sends Telegram message]
    B[Telegram Trigger]
    C[AI Agent]
    D{Information or operation required?}
    E[Retrieve ClickUp tasks]
    F[Retrieve project knowledge]
    G[Analyse information]
    H[Present task change proposal]
    I{User approval?}
    J[Execute ClickUp operation]
    K[Verify operation]
    L[Send Telegram response]

    A --> B --> C --> D
    D -->|Task information| E
    D -->|Project documentation| F
    D -->|Combined analysis| E
    E --> G
    F --> G
    G --> L
    D -->|Task creation or update| H
    H --> I
    I -->|Approved| J
    I -->|Not approved| L
    J --> K --> L
```

## 5. Knowledge Base Ingestion Workflow

The separate ingestion workflow prepares project documentation for retrieval.

Its logical stages are:

1. Discover project documents in Google Drive.
2. Filter Markdown documents.
3. Download and extract document content.
4. Divide extracted text into overlapping chunks.
5. Associate chunks with registered documents.
6. Generate embeddings using Google Gemini.
7. Integrate document chunks and embeddings with Supabase.

**Implementation note:** The supplied workflow export contains a disabled document-registration operation. The complete ingestion process should therefore not be assumed to be independently executable without further configuration.

## 6. Data Architecture

The solution separates two categories of project information.

| Data category | Source | Purpose |
|---|---|---|
| Execution data | ClickUp | Current tasks, statuses, priorities and dates |
| Documented knowledge | Supabase | Scope, milestones, assumptions, governance and plans |

This separation is important because documented plans and current execution records may differ.

The assistant should identify these differences rather than silently treating one source as a replacement for the other.

## 7. Human-in-the-Loop Architecture

Task modifications use a human approval process.

```mermaid
flowchart TD
    A[User requests task operation]
    B[AI identifies target and proposed changes]
    C[Present proposal]
    D{Explicit approval?}
    E[Execute ClickUp operation]
    F[Verify result]
    G[Report outcome]
    H[Do not execute]

    A --> B --> C --> D
    D -->|Yes| E --> F --> G
    D -->|No| H
```

This approach provides human oversight of AI-initiated project-data operations.

## 8. Architecture Principles

- Modular integration of existing applications.
- Clear separation of execution data and documented knowledge.
- Human approval for task modifications.
- Centralised workflow orchestration.
- Reuse of existing AI and database services.
- Transparency about retrieval limitations.
- Incremental implementation and learning.

## 9. Architecture Limitations

The architecture represents the implemented showcase, not a fully validated production enterprise architecture.

Current limitations include:

- No independent reporting agent in version 1.0.
- No custom frontend application.
- Limited validation of combined retrieval accuracy.
- Some project dependencies are documented references rather than native ClickUp relationships.
- Knowledge Base ingestion requires additional configuration.

## 10. Conclusion

The architecture demonstrates a practical approach to integrating agentic AI with enterprise project management applications.

It provides a foundation for further learning in AI architecture, workflow orchestration, RAG and enterprise application integration.
