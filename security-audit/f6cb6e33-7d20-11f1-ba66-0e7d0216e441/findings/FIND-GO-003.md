# Unauthenticated Debug Telemetry Information Disclosure

## Summary

Debug trace endpoints expose LLM prompts, tool inputs/outputs, and session metadata without authentication. Registered in prod launcher.

## Affected Repository and Revision

- Repository: forked-oss/adk-go @ `81a63d8`

## Entry Point and Evidence Trace

1. `adk-go@81a63d8:server/adkrest/controllers/debug.go:48` — `EventSpanHandler`
2. `adk-go@81a63d8:server/adkrest/controllers/debug.go:90` — `SessionSpansHandler` (session_id only, no user_id)
3. `adk-go@81a63d8:server/adkrest/handler.go:52` — debug router in prod launcher

## Impact

Sensitive prompt and tool data disclosure via guessed event/session IDs.

## CWE and CVSS

- CWE-200
- CVSS 4.0: **Medium (6.5)**

## Remediation

Disable debug routes in prod launcher or gate behind authentication.
