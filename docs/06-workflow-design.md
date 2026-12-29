# Workflow Design

## 1. Overview

The Enterprise Project Management AI Assistant uses n8n to orchestrate interactions between the user, the AI agent and external project management services.

The implementation contains two workflows:

1. PM Assistant – Main Agent
2. PM Assistant – Knowledge Base Ingestion

The workflows have different responsibilities: the first supports project management conversations and operations, while the second is intended to prepare project documentation for knowledge retrieval.

## 2. Main Agent Workflow

### Purpose

The main workflow receives user messages through Telegram, processes requests using a Gemini-powered AI agent, retrieves relevant information and returns responses.

### Logical flow

```mermaid
flowchart TD
    A[Telegram Trigger] --> B[AI Agent]
    B <--> C[Gemini Chat Model]
    B <--> D[Conversation Memory]
    B <--> E[ClickUp Tools]
    B <--> F[Supabase Knowledge Retrieval]
    B --> G[Split Telegram Message]
    G --> H[Send Telegram Message]
    A -. Errors .-> I[Error Notification]
```

### Main components

| Component | Responsibility |
|---|---|
| Telegram Trigger | Receives incoming messages |
| AI Agent | Interprets requests and coordinates tools |
| Gemini Chat Model | Processes natural language |
| Conversation Memory | Maintains conversational context |
| ClickUp Tools | Retrieves and manages task information |
| Supabase Retrieval | Searches project knowledge |
| Telegram Output | Delivers the response |
| Error Handling | Reports workflow errors |

## 3. Information Retrieval

The assistant uses two complementary information sources.

**ClickUp — operational information**

- Tasks and task descriptions.
- Statuses and priorities.
- Due dates and other available task information.
- Task creation and updates after user confirmation.

**Supabase — project knowledge**

- Project documentation.
- Project plans and supporting information.
- Retrieved document content and text chunks.

The AI agent uses these sources to support project-related questions. Retrieval results may require validation, particularly when information is incomplete or inconsistent.

## 4. Human-in-the-Loop Controls

Task creation and modification are controlled through explicit user confirmation.

The intended interaction is:

```mermaid
sequenceDiagram
    actor User
    participant Agent as AI Agent
    participant ClickUp

    User->>Agent: Request task creation or update
    Agent->>User: Confirm task details and project
    User->>Agent: Approve operation
    Agent->>ClickUp: Execute authorised action
    ClickUp-->>Agent: Operation result
    Agent-->>User: Report result and available task reference
```

The assistant must not create or modify tasks before the required confirmation.

## 5. Knowledge Base Ingestion Workflow

### Intended purpose

The ingestion workflow is designed to transfer project documentation from Google Drive into Supabase for subsequent retrieval.

### Intended processing sequence

```mermaid
flowchart TD
    A[Google Drive Documents] --> B[Download Documents]
    B --> C[Extract Text]
    C --> D[Split into Chunks]
    D --> E[Generate Embeddings]
    E --> F[Store Chunks in Supabase]
```

The demonstrated configuration uses approximately 3,000 characters per chunk and 300 characters of overlap.

**Important implementation status:** The supplied workflow export contains a disabled document-registration/insertion component and has not been independently validated end-to-end. The diagram represents the intended processing sequence, not proof that every stage currently executes successfully.

## 6. Error Handling

The main workflow includes an error notification path.

Its purpose is to make workflow failures visible rather than silently treating unsuccessful executions as successful responses.

Error notifications do not replace reviewing execution details in n8n.

## 7. Workflow Design Principles

The implementation follows these principles:

- Keep workflow responsibilities understandable.
- Use ClickUp as the operational task source.
- Use Supabase for project knowledge retrieval.
- Require human confirmation for task modifications.
- Keep credentials in n8n's credential management.
- Avoid unnecessary custom fields and additional workflow complexity.
- Report limitations instead of inventing missing project information.

## 8. Current Limitations

- The ingestion workflow requires further configuration and validation.
- Combined retrieval can produce inconsistencies when source information is incomplete or conflicting.
- Some task field mappings have not been fully validated.
- The implementation is a learning proof of concept, not a production-certified platform.
