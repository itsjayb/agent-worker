# `agent-trial` Label Rules

This document defines the rules for using the `agent-trial` label on issues and pull requests in `itsjayb/agent-worker`.

## Purpose

The `agent-trial` label marks tickets or tasks selected for automated trial execution by the agent worker.

## When to Apply

Apply `agent-trial` only when a ticket meets all of the following criteria:

- **Clear scope:** The objective, acceptance criteria, and expected output are unambiguous.
- **Low risk:** Changes are isolated, reversible, and do not touch sensitive areas (credentials, production configs, billing, or destructive migrations).
- **Small footprint:** The work can be completed cleanly in a small set of focused changes.
- **Self-contained:** Required context is included in the ticket description or repository.

## When Not to Apply

Do not apply `agent-trial` if the ticket:

- Requires architectural decisions or external stakeholder input.
- Modifies security-sensitive paths, CI/CD secrets, or deployment pipelines.
- Lacks clear acceptance criteria or depends on unmerged external work.

## Lifecycle & Handling

1. **Triage:** A maintainer adds the `agent-trial` label to an eligible ticket.
2. **Execution:** The agent worker picks up the labeled ticket and creates a scoped change (e.g., under `work/<TICKET-KEY>/` or a dedicated branch/PR).
3. **Review:** A human reviewer verifies the output against the ticket requirements before merging.
4. **Completion / Removal:** Remove the `agent-trial` label once the trial work is merged, rejected, or reassigned to a human contributor.

## Constraints

- Keep generated changes minimal and strictly aligned with the ticket.
- Do not bypass code review or automated checks on `agent-trial` pull requests.
