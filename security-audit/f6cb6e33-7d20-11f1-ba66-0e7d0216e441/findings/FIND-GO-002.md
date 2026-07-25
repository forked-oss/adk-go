# REST/A2A/Agent Engine API Lacks Authentication and Enables IDOR

## Summary

All production HTTP surfaces (REST API, A2A JSON-RPC, Agent Engine) lack application-layer authentication. Session and artifact access is controlled only by client-supplied URL path parameters.

## Affected Repository and Revision

- Repository: forked-oss/adk-go
- Revision: `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Affected Feature

`server/adkrest`, A2A handlers, Agent Engine controllers.

## Threat Scenario

An unauthenticated network client executes agents, reads/writes sessions and artifacts for arbitrary `user_id`/`session_id` values.

## Root Cause

No auth middleware in router setup. `SessionIDFromHTTPParameters` extracts identifiers from URL without ownership verification.

## Entry Point and Evidence Trace

1. `adk-go@81a63d8:server/adkrest/handler.go:48` — routers registered without auth
2. `adk-go@81a63d8:server/adkrest/internal/models/session.go:47` — session ID from URL params only
3. `adk-go@81a63d8:cmd/launcher/web/a2a/a2a.go:132` — A2A JSON-RPC without auth
4. `adk-go@81a63d8:server/agentengine/controllers/agent_engine.go:52` — Agent Engine query without auth

## Failed or Missing Protection

No API key, OIDC, or mutual TLS validation. CORS is not access control.

## Impact

Full read/write of sessions, artifacts, agent execution, cross-tenant data access via IDOR.

## CWE and CVSS

- CWE-306, CWE-639
- CVSS 4.0: `CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:L/SC:N/SI:N/SA:N` — **High (8.7)**

## Audit Priority

High

## Remediation

Add optional auth middleware; enforce session ownership; document Cloud Run IAM as required external control.

## Structured Evidence Record

```json
{
  "id": "FIND-GO-002",
  "truth": "confirmed",
  "severity": "high",
  "cwe": ["CWE-306", "CWE-639"]
}
```
