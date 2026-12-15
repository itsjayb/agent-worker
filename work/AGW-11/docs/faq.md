# Agent Permissions FAQ

## What permissions does the agent require?

By default, the agent only needs permission to read repository files and write outputs within its configured working scope. External API tokens are only required for integrations you explicitly enable (such as GitHub or Jira).

## How should agent permissions be scoped?

Permissions should follow the principle of least privilege:

- **Repository access**: Grant access only to the specific repositories the agent works on rather than organization-wide access.
- **Branch protection**: Restrict writes to dedicated task branches or directories and prevent direct pushes to protected branches like `main`.
- **Execution environment**: Run the agent in an isolated or sandboxed environment with minimal filesystem and network access.

## Can the agent run with read-only access?

Yes. If you only want the agent to inspect code, summarize changes, or generate patches for manual review, omit write and push permissions from its credentials.

## Why did the agent fail with a permission error?

Common causes include:

1. **Missing or expired credentials**: Verify that the configured API or Git tokens are valid and exported in the environment.
2. **Insufficient token scopes**: Confirm the token has the scopes needed to read contents, create branches, or submit pull requests.
3. **Branch protection rules**: Protected branches block direct commits; configure the agent to work on a separate branch and open a pull request.

## How should credentials be managed?

Provide tokens through environment variables or a secret manager. Never hardcode credentials or commit secret files to the repository.
