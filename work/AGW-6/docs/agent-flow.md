# Agent Flow

This document outlines the end-to-end lifecycle and execution flow of the `agent-worker`.

## Overview Diagram

```mermaid
graph TD
    A[Ticket Assigned] --> B[Fetch Ticket Details]
    B --> C[Workspace Initialization]
    C --> D[Context Assembly & Prompting]
    D --> E[LLM Solution Generation]
    E --> F[Output Validation]
    F -->|Pass| G[Commit & Create PR / Branch]
    F -->|Fail| H[Error Handling & Retry]
    G --> I[Update Ticket Status]
```

## Execution Stages

### 1. Ingestion & Trigger
- Worker polls or receives Jira tickets assigned to the agent queue.
- Extracts ticket metadata: ticket key, title, description, acceptance criteria, and target repository.

### 2. Workspace Initialization
- Initializes or syncs target repository workspace.
- Creates dedicated working branch (e.g., `feature/<ticket-key>`).
- Loads repository context, guidelines, and project constraints.

### 3. Context Assembly & Prompting
- Constructs prompt combining ticket requirements, target codebase context, and agent guidelines.
- Defines strict constraints for output format, file naming, and modification scope.

### 4. Generation & Output Parsing
- Submits prompt to LLM to generate code changes or documentation.
- Parses response into structured file paths and file contents.

### 5. Validation
- Validates file paths against naming and security constraints.
- Ensures deliverables meet ticket acceptance criteria.
- Runs linting or test verification when applicable.

### 6. Delivery & Notification
- Writes generated files to target workspace.
- Commits changes referencing Jira ticket ID.
- Pushes branch or submits pull request.
- Updates Jira ticket with status transition and execution summary.
