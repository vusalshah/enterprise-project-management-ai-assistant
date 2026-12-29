# 02 — Business Requirements

## 1. Introduction

This document defines the business requirements for the Enterprise Project Management AI Assistant.

The requirements describe the intended business capabilities, user interactions, operational controls and expected outcomes of the practical AI learning project.

## 2. Business Problem

Project managers frequently need to retrieve and analyse information from multiple systems.

Typical challenges include:

- Project information distributed across different platforms.
- Time spent locating relevant project documents.
- Difficulty comparing planned activities with current task information.
- Manual preparation of project status updates.
- Risk of inconsistent information across project records.
- Repetitive task management operations.

The project explores how an AI assistant can help address these challenges through integrated information retrieval and controlled automation.

## 3. Business Objectives

| ID | Objective |
|---|---|
| BO-01 | Provide a conversational interface for project information. |
| BO-02 | Improve access to current project task information. |
| BO-03 | Enable retrieval of relevant project documentation. |
| BO-04 | Support analysis of project execution and documented plans. |
| BO-05 | Assist with identifying delivery risks and inconsistencies. |
| BO-06 | Reduce manual effort in selected project management activities. |
| BO-07 | Maintain human approval for project-data modifications. |

## 4. Stakeholders and Users

The primary intended user is the Project Manager or Programme Manager.

The showcase implementation has one primary user role:

**Project Lead / Project Manager**

The project does not introduce fictional stakeholder names or additional user identities.

## 5. Functional Requirements

### FR-01 — Conversational Interaction

The system shall allow users to submit project-related questions and requests through Telegram.

### FR-02 — Task Information Retrieval

The system shall retrieve current task information from ClickUp.

Relevant information includes:

- Task name.
- ClickUp internal task ID.
- Status.
- Priority.
- Start date.
- Due date.
- Available dependency information.

### FR-03 — Project Knowledge Retrieval

The system shall retrieve relevant project information from the Supabase Knowledge Base.

Information may include:

- Project scope.
- Workstream definitions.
- Deliverables.
- Milestones.
- Project schedules.
- Assumptions.
- Governance arrangements.
- Documented risks and issues.

### FR-04 — Combined Information Analysis

The system shall support analysis that requires information from both ClickUp and the Knowledge Base.

The assistant should distinguish current execution information from documented project plans and assumptions.

### FR-05 — Project Monitoring Support

The assistant shall support questions concerning:

- Task status.
- Task priorities.
- Upcoming milestones.
- Missing information.
- Dependencies.
- Potential delivery risks.
- Project progress indicators.

### FR-06 — Task Creation

The assistant shall support creation of ClickUp tasks following an explicit user request and approval.

### FR-07 — Task Updates

The assistant shall support updates to existing ClickUp tasks following explicit user approval.

### FR-08 — Human Approval

The system shall present proposed task changes before execution.

No task creation or update shall be executed without clear user approval.

### FR-09 — Execution Verification

Following a task operation, the assistant shall report the result based on the response returned by ClickUp.

### FR-10 — Conversation Memory

The system shall use conversation memory to maintain relevant interaction context and support multi-step conversations.

## 6. Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR-01 | Reliability | Workflow execution should handle errors and communicate failures. |
| NFR-02 | Data integrity | The assistant must not invent or silently modify source information. |
| NFR-03 | Security | Credentials must be managed separately from workflow exports. |
| NFR-04 | Usability | Interaction should use natural language and concise responses. |
| NFR-05 | Maintainability | Workflow components should have meaningful names and clear responsibilities. |
| NFR-06 | Transparency | Limitations and uncertainties should be communicated. |
| NFR-07 | Human oversight | Project-data modifications require explicit approval. |

## 7. Business Rules

1. ClickUp is authoritative for current task execution information.
2. Supabase is the repository for documented project knowledge.
3. Missing information must not be invented.
4. Documented assumptions must not be presented as confirmed facts.
5. Task creation requires explicit approval.
6. Task updates require explicit approval.
7. Only approved changes may be executed.
8. Task operation results must be verified before success is reported.
9. ClickUp internal task IDs must not be confused with project task references.
10. Synthetic showcase data must not be represented as actual project delivery performance.

## 8. Acceptance Criteria

| ID | Acceptance Criterion | Validation |
|---|---|---|
| AC-01 | User can interact through Telegram. | Demonstrated |
| AC-02 | Assistant retrieves ClickUp task information. | Demonstrated |
| AC-03 | Assistant retrieves project documentation. | Demonstrated |
| AC-04 | Assistant supports project information analysis. | Demonstrated, with known limitations |
| AC-05 | Task creation requires explicit approval. | Demonstrated |
| AC-06 | Task updates require explicit approval. | Demonstrated |
| AC-07 | ClickUp status and priority operations work in tested scenarios. | Demonstrated |
| AC-08 | Assistant reports known limitations and uncertainties. | Partially validated |

## 9. Requirements Limitations

The acceptance results represent observed showcase tests, not independent certification.

Some task-field mappings and combined information retrieval results remain imperfect. These limitations are documented separately and are not represented as fully resolved.

## 10. Business Requirements Conclusion

The requirements establish the functional and operational boundaries of the Enterprise Project Management AI Assistant.

They provide the basis for documenting its architecture, implementation and validation as a practical Enterprise AI learning project.
