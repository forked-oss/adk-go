# Unauthenticated Debug Telemetry Endpoints

## Summary
Debug trace endpoints expose OTel spans including LLM prompts and tool I/O without authentication. Registered in `prod` launcher.

## Affected Repository and Revision
- adk-go@`81a63d8feb7d713b1731f0c740d95574eb64dafa`

## Entry Point and Evidence Trace
1. `adk-go@81a63d8:server/adkrest/controllers/debug.go:49-69` — event spans
2. `adk-go@81a63d8:server/adkrest/controllers/debug.go:91-99` — session spans
3. `adk-go@81a63d8:server/adkrest/internal/routers/debug.go:37-54` — route registration

## Impact
Information disclosure of prompts, tool I/O, model metadata.

## CWE and CVSS
- CWE-200; CVSS 4.0: 5.3 Medium

## Remediation
Auth-gate debug routes; disable in production profile.
