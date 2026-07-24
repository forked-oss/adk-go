# Unauthenticated HTTP API Surface

## Summary
All ADK REST API endpoints including `/run`, sessions, artifacts, and A2A invoke lack authentication middleware.

## Affected Repository and Revision
forked-oss/adk-go @ `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Entry Point and Evidence Trace
- Router registration — `server/adkrest/handler.go:48-54`
- `/run`, `/run_sse` — `server/adkrest/internal/routers/runtime.go:37-52`
- A2A — `cmd/launcher/web/a2a/a2a.go:119-135`
- Documented as requiring deploy-time IAM; no in-app enforcement

## Impact
Full API access when server network-reachable without gateway auth.

## CWE and CVSS
CWE-306; CVSS 4.0 High 8.7

## Remediation
Add optional auth middleware; document mandatory gateway requirements.
