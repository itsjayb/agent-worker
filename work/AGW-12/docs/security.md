# Security Notes

## Secrets and Credentials
- Never commit API keys, GitHub tokens, or LLM credentials to the repository.
- Provide secrets at runtime via environment variables or a secrets manager.
- Scope tokens (GitHub, Jira, cloud APIs) to the minimum permissions required.
- Rotate credentials regularly and revoke unused tokens.

## Untrusted Input and Execution
- Treat ticket descriptions, repository contents, and external prompts as untrusted input.
- Validate and sanitize file paths before reading or writing to prevent path traversal.
- Run worker tasks in isolated, ephemeral environments (containers or sandboxes) with minimal host access.
- Avoid executing arbitrary shell commands constructed from unvalidated input.

## Network and Data Exposure
- Restrict outbound network access from worker sandboxes to required endpoints only.
- Redact tokens and sensitive environment variables from logs, error messages, and generated outputs.
- Review generated patches before merging into protected branches.

## Dependency and Vulnerability Management
- Pin dependencies and regularly update packages to address known vulnerabilities.
- Report suspected security issues privately to the repository maintainers rather than opening public issues.
