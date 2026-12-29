# Enterprise Project Management AI Assistant
### A Practical AI Learning & Portfolio Project

An applied learning project exploring how AI agents, workflow automation, enterprise project management tools and retrieval-augmented generation (RAG) can work together to support project and programme management.

## 1. Project Overview

This project is part of a practical learning journey focused on understanding, designing and implementing AI-powered business solutions.

The objective is to gain hands-on experience in AI architecture, agentic AI, workflow orchestration, knowledge retrieval and enterprise technology integration through a realistic project management use case.

The showcase uses a fictional project: **University of AYLA Campus Network Infrastructure Modernisation**.

## 2. Learning Objectives

- Understand practical AI agent architecture and capabilities.
- Learn how to design and orchestrate AI-powered workflows.
- Explore integration between large language models and enterprise applications.
- Implement document-based knowledge retrieval using RAG.
- Understand vector databases, embeddings and document processing.
- Apply AI to project delivery monitoring and management analysis.
- Explore human-in-the-loop controls for AI-driven operations.
- Develop practical experience in designing and deploying an integrated AI solution.

## 3. Business Use Case

Project managers and programme managers frequently work with information distributed across task management platforms, project documentation and communication channels.

This project explores how an AI assistant can provide a unified conversational interface to retrieve, analyse and act on project information while maintaining human oversight of changes.

## 4. Key Capabilities

| Capability | Description |
|---|---|
| Task retrieval | Retrieve current task information from ClickUp. |
| Knowledge retrieval | Search project documentation using a Supabase vector store. |
| Project analysis | Analyse project execution information and documented plans. |
| Delivery intelligence | Support risk, dependency and milestone analysis. |
| Task creation | Create tasks following explicit user approval. |
| Task updates | Update approved task fields following explicit confirmation. |
| Conversational interface | Interact through Telegram using natural language. |

## 5. Solution Architecture

The solution explores the integration of five main components:

1. **Telegram** – conversational user interface.
2. **n8n** – workflow orchestration and integration layer.
3. **Google Gemini** – language model powering the AI agent.
4. **ClickUp** – source of truth for project execution and task information.
5. **Supabase** – project knowledge repository and vector search.

Google Drive is used as the document source for the knowledge ingestion process.

## 6. Technology Stack

| Technology | Learning / Implementation Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI reasoning and language processing |
| ClickUp | Project task management integration |
| Supabase | Knowledge storage and vector retrieval |
| Google Drive | Project document storage |
| Telegram Bot API | Conversational interface |
| Docker | Application deployment |
| Caddy | Reverse proxy and HTTPS |

## 7. Learning and Implementation Areas

The project provides practical exposure to:

- AI agent configuration and tool integration.
- Prompt and system instruction design.
- Workflow orchestration.
- API-based application integration.
- Conversation memory.
- Document processing and text chunking.
- Embedding generation and vector search.
- Retrieval-augmented generation (RAG).
- Human approval and controlled AI operations.
- Deployment of containerised applications.

## 8. Testing and Validation

The implementation has demonstrated:

- Retrieval of project tasks and statuses.
- Retrieval of project knowledge.
- Project information analysis.
- Human confirmation before task creation.
- Human confirmation before task updates.
- ClickUp status and priority operations.
- Telegram-based interaction.

Some task-field mappings and combined retrieval results remain subject to further validation.

## 9. Known Limitations

This is a practical learning project and portfolio proof of concept, not a production-certified enterprise platform.

Known limitations include:

- Knowledge Base content consistency affects retrieval accuracy.
- Some project dependencies are represented as documented references rather than native ClickUp dependency relationships.
- Some task-field mappings have not been fully validated.
- Combined analysis may expose inconsistencies between project documentation and task records.
- The ingestion workflow contains a disabled document-registration operation and requires configuration before independent execution.

## 10. Repository Structure

The repository contains:

- Project overview and business requirements.
- Solution architecture and technology stack.
- Implementation documentation.
- Sanitised n8n workflow exports.
- Knowledge Base information.
- Testing evidence and demonstration scenarios.

## 11. Security

- No API keys, passwords or access tokens should be committed.
- Credentials must be configured separately in each user's n8n instance.
- Private resource identifiers must be replaced with placeholders.
- Operational workflow exports must remain private.

## 12. Learning Project Status

**Version:** 1.0

**Project type:** Practical AI Learning & Portfolio Project

**Status:** Core functionality demonstrated; portfolio documentation and sanitised workflow examples published. End-to-end Knowledge Base ingestion validation remains outstanding.

**Learning focus:** Enterprise AI architecture, agentic AI, workflow automation, RAG and business application integration.

---

*Built as part of a practical journey into Enterprise AI Architecture and AI Transformation.*
