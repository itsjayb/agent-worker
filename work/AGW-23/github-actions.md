# GitHub Actions and Operations Supported by the Agent

This document lists the GitHub Actions and GitHub-related operations supported by the agent worker.

## 1. Supported GitHub Platform Actions

The agent interacts with GitHub repositories to perform automated tasks, including:

- **Branch Management**:
  - Reading default and feature branches.
  - Creating feature or ticket-specific branches.

- **File and Commit Operations**:
  - Generating new files strictly under designated work directories (`work/<TICKET-KEY>/`).
  - Creating commits with structured commit messages tied to Jira tickets.
  - Pushing changes to remote branches.

- **Pull Requests**:
  - Opening pull requests targeted at `main` or designated target branches.
  - Formatting pull request descriptions with ticket summaries and change manifests.
  - Adding labels or references linking back to issue trackers.

- **Issue & Comment Integration**:
  - Reading issue/ticket context from automated triggers.
  - Posting status comments or execution summaries when configured.

## 2. Supported GitHub Actions CI/CD Workflows

The agent is designed to run within standard GitHub Actions workflows. Compatible workflow events and actions include:

- **Triggers**:
  - `workflow_dispatch`: Manual execution with ticket parameters.
  - `repository_dispatch`: Webhook-based invocation from external ticket tracking systems.
  - `pull_request`: Automated validation and processing upon PR creation.

- **Standard Actions Used in Workflows**:
  - `actions/checkout`: Checking out repository contents at target ref.
  - `actions/setup-node`: Setting up Node.js runtime environments.
  - `actions/setup-python`: Setting up Python execution environments.
  - `actions/github-script`: Interacting directly with the GitHub Octokit API.

## 3. Constraints

- Agent creates only new files within ticket-scoped paths.
- Agent does not modify existing workflow configurations unless explicitly tasked.
- Authentication is handled via standard repository secrets (`GITHUB_TOKEN` or personal access tokens).
