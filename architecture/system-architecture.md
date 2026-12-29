# System Architecture

## Enterprise Project Management AI Assistant

The architecture combines an AI agent, workflow orchestration, operational project data and a separate project knowledge repository.

```mermaid
flowchart TB
    U[Project Manager]

    subgraph Interface
        T[Telegram Bot]
    end

    subgraph Orchestration
        N[n8n Workflow]
        A[Gemini-Powered AI Agent]
        M[Conversation Memory]
    end

    subgraph Data Sources
        C[ClickUp<br/>Tasks and Project Execution]
        S[Supabase<br/>Project Knowledge and Vector Search]
        G[Google Drive<br/>Source Documents]
    end

    U <--> T
    T <--> N
    N --> A
    A <--> M
    A <--> C
    A <--> S
    G --> S
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| Telegram | User interaction |
| n8n | Workflow orchestration |
| Google Gemini | Natural-language understanding and analysis |
| Conversation Memory | Conversational context |
| ClickUp | Operational project and task information |
| Supabase | Project knowledge storage and retrieval |
| Google Drive | Source documentation |

## Supporting Infrastructure

The reference deployment uses Docker to run the application and Caddy as a reverse proxy providing HTTPS access.

## Architecture Notes

- ClickUp remains the authoritative source for current task execution data.
- Supabase provides a separate repository for project documentation.
- The AI agent coordinates information retrieval and authorised task operations.
- Human confirmation is required before task creation or modification.
- The architecture represents the intended logical design; it does not imply that every integration or ingestion component is fully validated.
