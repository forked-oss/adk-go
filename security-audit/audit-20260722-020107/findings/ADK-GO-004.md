# Unauthenticated debug telemetry endpoints disclose sensitive execution data

## Summary
Debug trace endpoints return LLM prompts, tool arguments, and model responses without authentication.

## Evidence
- `adk-go@81a63d8:server/adkrest/internal/routers/debug.go:39,52`
- `adk-go@81a63d8:server/adkrest/controllers/debug.go:65,99`

## CWE and CVSS
- CWE-200 — CVSS 7.5 High (medium audit priority)

## Remediation
Disable debug routes in production or require authentication; redact sensitive span attributes.
