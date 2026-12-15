# Agent Worker Onboarding Guide

Welcome to `agent-worker`. Follow these steps to get set up and run your first task.

## Prerequisites

- Git and SSH/HTTPS access to the target repositories
- Required runtime installed (e.g., Node.js, Python, or Docker per project setup)
- Valid API credentials/tokens configured for your agent and issue tracker

## Step 1: Clone the Repository

```bash
git clone https://github.com/itsjayb/agent-worker.git
cd agent-worker
```

## Step 2: Configure Environment Variables

1. Copy the example environment file if one exists (e.g., `.env.example` to `.env`).
2. Set your required credentials:
   - Issue tracker token/URL (e.g., Jira API credentials)
   - GitHub access token with repo permissions
   - Model/LLM API key

Keep secrets out of version control.

## Step 3: Install Dependencies

Install project dependencies using the repository's package manager and verify your local environment starts without errors.

## Step 4: Pick Up Your First Ticket

1. Select an assigned ticket (e.g., `AGW-XX`) and read all acceptance criteria.
2. Create or work in the designated ticket branch/directory as instructed.
3. Keep changes scoped strictly to what the ticket requests.

## Step 5: Verify and Submit

1. Run available linters or tests to validate your changes.
2. Review modified/added files to confirm no credentials or unrelated files are included.
3. Commit and push your changes, then update the ticket status for review.
