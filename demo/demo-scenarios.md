# Demo Scenarios

This document defines practical demonstration scenarios for the Enterprise Project Management AI Assistant.

## Scenario 1 — Task Retrieval

**Objective:** Demonstrate retrieval of current project execution data.

**Example request:**
> Show me the open tasks for the University of AYLA project.

**Expected demonstration:**
- Retrieve tasks from ClickUp.
- Display task names and current statuses.
- Present relevant priorities and due dates where available.

## Scenario 2 — Project Status Overview

**Objective:** Demonstrate project information analysis.

**Example request:**
> Give me an overview of the project's current task status.

**Expected demonstration:**
- Retrieve current task information.
- Summarise task statuses.
- Highlight relevant delivery observations.
- Distinguish retrieved facts from AI-generated analysis.

## Scenario 3 — Project Knowledge Retrieval

**Objective:** Demonstrate the intended use of the project Knowledge Base.

**Example request:**
> What does the project documentation say about the infrastructure modernisation scope?

**Expected demonstration:**
- Retrieve relevant knowledge-base content where available.
- Summarise the retrieved information.
- Avoid presenting unsupported assumptions as documented facts.

**Note:** Knowledge Base ingestion and retrieval have known validation limitations.

## Scenario 4 — Controlled Task Creation

**Objective:** Demonstrate human-in-the-loop control.

**Example request:**
> Create a task called Prepare network testing plan.

**Expected demonstration:**
- Confirm the intended project and task details.
- Request explicit user confirmation before creation.
- Create the task only after confirmation.
- Report the result and task ID.

## Scenario 5 — Controlled Task Update

**Objective:** Demonstrate controlled modification of project data.

**Example request:**
> Update the status of Prepare network testing plan.

**Expected demonstration:**
- Identify the intended task.
- Confirm the requested change.
- Request explicit user confirmation.
- Apply the update only after confirmation.
- Report the result.

## Demonstration Principles

- ClickUp remains the source of truth for current task execution data.
- AI-generated analysis must be distinguishable from retrieved facts.
- Task creation and modification require explicit user confirmation.
- Known technical limitations must be disclosed.
- The project is a practical learning proof of concept, not a production-certified enterprise platform.
