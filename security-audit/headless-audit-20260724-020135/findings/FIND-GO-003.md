# Unauthenticated Debug Telemetry Endpoints

## Summary
`/debug/trace/*` endpoints expose OpenTelemetry spans including tool inputs and model operations without authentication or session ownership checks.

## Affected Repository and Revision
forked-oss/adk-go @ `81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Entry Point and Evidence Trace
- `EventSpanHandler` — `server/adkrest/controllers/debug.go:48-69`
- `SessionSpansHandler` — `server/adkrest/controllers/debug.go:77+`
- Registered in prod-capable launchers

## Impact
Information disclosure of prompts, tool I/O, session metadata via guessed event/session IDs.

## CWE and CVSS
CWE-200; CVSS 4.0 Medium 6.5

## Remediation
Gate behind dev mode or auth; disable in prod launcher.
