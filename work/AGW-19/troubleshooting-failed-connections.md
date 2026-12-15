# Troubleshooting Failed Connections

Use this guide to diagnose and resolve connection failures between the agent worker and upstream services or control-plane endpoints.

## Quick Checklist

1. Verify the target URL, host, and port in your worker configuration.
2. Confirm the upstream service is running and reachable from the worker network.
3. Check authentication credentials, API tokens, and TLS certificates.
4. Inspect worker logs for the exact error code and stack trace.

## Common Error Scenarios

### Connection Refused (`ECONNREFUSED`)

- **Cause:** No process is listening on the configured host and port, or a local firewall is blocking the port.
- **Fix:**
  - Confirm the target service is running.
  - Verify the host and port match the service listener.
  - Check security groups, network policies, or host firewall rules.

### DNS Resolution Failure (`ENOTFOUND` / `EAI_AGAIN`)

- **Cause:** The worker cannot resolve the target hostname.
- **Fix:**
  - Check for typos in the hostname.
  - Test resolution from the worker environment (`nslookup <host>` or `dig <host>`).
  - Verify cluster DNS or `/etc/resolv.conf` configuration.

### Connection Timed Out (`ETIMEDOUT`)

- **Cause:** Packets are dropped in transit due to routing issues, firewall rules, or an overloaded endpoint.
- **Fix:**
  - Test TCP connectivity (`nc -zv <host> <port>` or `curl -v <url>`).
  - Verify VPC routing, NAT gateways, and egress rules.
  - Increase the connection timeout if the network path has high latency.

### TLS / Certificate Errors (`CERT_HAS_EXPIRED`, `UNABLE_TO_VERIFY_LEAF_SIGNATURE`)

- **Cause:** Expired certificate, hostname mismatch, or untrusted Certificate Authority (CA).
- **Fix:**
  - Inspect the server certificate chain (`openssl s_client -connect <host>:<port>`).
  - Renew expired certificates.
  - Configure the worker trust store with the required custom CA bundle.

### Authentication / Authorization Failures (`401` / `403`)

- **Cause:** Missing, expired, or invalid credentials.
- **Fix:**
  - Confirm API keys, bearer tokens, or mTLS client certificates are present and not expired.
  - Verify the worker identity has permissions for the requested endpoint.

## Gathering Diagnostic Info

When escalating a connection issue, collect:

- Worker version and deployment environment
- Target endpoint URL (with secrets redacted)
- Relevant log lines including timestamps and error codes
- Output of basic connectivity checks (`curl -v`, `nc -zv`, DNS lookup)
