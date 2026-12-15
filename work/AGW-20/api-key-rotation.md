# How to Rotate API Keys Safely

This document describes a zero-downtime procedure for rotating API keys using an overlapping validity window.

## Core Principle

Never revoke an active API key before all running services have switched to the replacement key. Always keep both the old and new keys active during the transition window unless responding to an active compromise.

## Prerequisites

- Administrative access to the API provider or key management console
- Access to the target environment secret store or configuration manager
- Access to application logs or metrics to observe authentication failures

## Standard Rotation Procedure

1. **Prepare a new key**
   - Create a new API key in the provider console while leaving the current key enabled.
   - Apply least-privilege scopes and set an expiration or rotation reminder if supported.
   - Label the key with its service name and creation date (for example, `service-prod-YYYY-MM`).

2. **Store the new key**
   - Add the new key to the secret manager or environment configuration without deleting the previous key reference if dual-key fallback is supported.
   - Avoid placing keys in source code, commit messages, or ticket comments.

3. **Roll out the update**
   - Redeploy or reload all application instances and background workers that use the key.
   - Confirm that newly started instances use the new key and return successful responses.

4. **Observe the transition window**
   - Monitor authentication error rates (such as HTTP 401 or 403 responses) across all consumers.
   - Check provider usage logs to confirm traffic has shifted away from the old key.
   - Keep the old key active for a defined grace period (for example, 24 hours) to accommodate cached configurations or delayed jobs.

5. **Revoke the old key**
   - Disable the old key first if the provider supports disabling before permanent deletion.
   - Monitor briefly for unexpected errors, then permanently delete the old key.

6. **Record the rotation**
   - Log the rotation date, key identifier (never the secret value), owner, and next scheduled rotation date.

## Rollback Procedure

If services fail after deploying the new key and the old key is still active:

1. Restore the old key reference in the secret manager or configuration.
2. Redeploy or reload the affected services.
3. Investigate why the new key failed (permissions, typos, or propagation delay) before retrying.

## Emergency Rotation (Suspected Compromise)

If a key is exposed or compromised, skip the grace period:

1. Generate and deploy a replacement key as quickly as possible.
2. Immediately revoke the compromised key, even if brief downtime occurs.
3. Audit access logs for unauthorized activity during the exposure window.
